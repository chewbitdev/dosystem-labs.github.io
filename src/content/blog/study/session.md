---
title: '세션 로그인과 권한 처리, 조회수 쿠키'
description: '게시판에 세션 로그인을 붙이면서 프론트에서 로그인 상태를 Context로 전달한 방법, 서버와 화면에서 나눈 권한 처리, 쿠키로 조회수 중복을 막은 이유를 정리합니다.'
pubDate: '2026-12-18'
category: 'study'
tags: ['세션', '쿠키', 'Context', 'React Query', '권한', '7주 차']
author: 'hyunmin-choo'
draft: false
---

이 글에서는 프론트에서 로그인 상태를 다룬 방법, 권한 처리, 조회수 중복 방지 설명합니다.

## 로그인 상태 유지: 세션

| | 세션 | JWT |
|---|---|---|
| 저장위치 | 서버(브라우저는 세션 id 쿠키만) | 클라이언트(로컬스토리지 또는 쿠키) |
| 로그아웃 | 서버에서 세션을 지움 | 토큰 만료 전까지는 유효 (막으려면 추가 장치 필요) |
| 프론트 할 일 | 쿠키가 자동으로 감 | 토큰 저장, 요청마다 헤더에 붙이기 |
| 성능 | 서버 메모리 사용량 증가 | 부하 낮음 |

### Spring Security 없이 구현

세션은 서블릿에 원래 있는 기능(`HttpSession`)이라 Spring Security 없이도 쓸 수 있습니다. 이번에 필요한 건 로그인 유지와 로그인한 회원 id를 꺼내는 것이라, 직접 다루는 쪽이 단순합니다.

Spring Security는 의존성만 추가해도 모든 URL을 막고 POST 요청에 CSRF 토큰을 요구합니다. 그래서 도입하려면 설정 클래스(`SecurityFilterChain`)를 따로 작성해야 합니다. 
관리자 권한처럼 별도의 권한이 있어야 하거나, 소셜로그인 기능이 있거나, CSRF 토큰 방어를 해야할 때 도입하면 좋지만 직접 처리로 대부분 해결되어 없이 구현하였습니다.

Spring Security가 해 주는 일을 대신해 직접 처리한 것:

| 할 일 | 직접 한 방법 | 위치 |
|---|---|---|
| 로그인 시 세션 생성 | `getSession(true)`로 만들고 `setAttribute`로 회원 id 저장 | `MemberController.login` |
| 세션 고정 공격 방지 | 로그인 전 세션을 `invalidate()`하고 새로 만듦 | `MemberController.login` |
| 로그인한 회원 id 꺼내기 | `@SessionAttribute(Session.LOGIN_MEMBER_ID)`, 비회원도 되는 API는 `required = false` | 각 컨트롤러 |
| 로그인 안 했을 때 401 | `ServletRequestBindingException`을 `LOGIN_REQUIRED`로 바꿈 | `GlobalExceptionHandler` |
| 로그아웃 | `session.invalidate()` (탈퇴할 때도 같이 호출) | `MemberController.logout`, `withdraw` |
| 작성자 확인 (권한) | 글·댓글 작성자 id와 로그인 회원 id를 비교해 다르면 403 `WRITER_MISMATCH` | 서비스 |

따로 설정하지 않고 Spring Boot 기본값을 쓴 것:

| 항목 | 기본값 | 바꾸려면 |
|---|---|---|
| 쿠키 이름 | `JSESSIONID` | `server.servlet.session.cookie.name` |
| 쿠키 Path | context-path (`/api`) | `server.servlet.session.cookie.path` |
| HttpOnly | 켜짐 | `server.servlet.session.cookie.http-only` |
| 세션 유지 시간 | 마지막 요청 후 30분 | `server.servlet.session.timeout` |
| CORS | 설정 없음 (Vite 프록시로 같은 주소라 필요 없음) | 화면과 API 주소가 다르면 CORS 설정 필요 |

배포시 설정 할 것:

- CSRF: SameSite는 크롬계열 브라우저 기본 `lax`값이고 `server.servlet.session.cookie.same-site`로 직접 지정하면 대부분의 CSRF를 방지할 수 있습니다.
(POST, PATCH, DELETE에만 쿠키를 붙이지 않고 GET으로 데이터를 바꾸는 요청이 있는 경우는 해당 되지 않음)
- Secure: HTTPS에서만 쿠키를 보내는 설정입니다. 운영에서는 `server.servlet.session.cookie.secure=true`로 켭니다.

### 로그인: 세션 새로 만들기

로그인하면 기존 세션을 버리고 새로 만듭니다.

```java
public LoginResponse login(@Valid @RequestBody LoginRequest request, HttpServletRequest httpRequest) {
    LoginResponse response = memberService.login(request);

    //로그인 전 세션이 있으면 버리고 새로 만듦 (로그인 전 세션 id를 그대로 쓰지 않도록)
    HttpSession oldSession = httpRequest.getSession(false);
    if (oldSession != null) {
        oldSession.invalidate();
    }
    HttpSession session = httpRequest.getSession(true);
    session.setAttribute(Session.LOGIN_MEMBER_ID, response.id());

    return response;
}
```

로그인 전에 받은 세션 id를 그대로 쓰면, 공격자가 미리 알고 있는 세션 id로 피해자를 로그인시키는 세션 고정 공격이 가능합니다. 로그인할 때 세션 id를 새로 받으면 이 공격을 막을 수 있습니다.

로그인 응답 헤더에는 이렇게 쿠키가 옵니다.

```http
set-cookie: JSESSIONID=4D86...; Path=/api; HttpOnly
```

`HttpOnly`라서 JavaScript로 읽을 수 없고, 백엔드 context-path가 `/api`라서 `/api`로 시작하는 요청에만 붙습니다. 화면(localhost:5173)과 API를 Vite 프록시로 같은 주소처럼 쓰고 있어서 CORS 설정 없이 쿠키가 오갑니다.

컨트롤러에서는 세션에 넣어 둔 회원 id를 `@SessionAttribute`로 꺼냅니다. 세션이 없으면 Spring이 `ServletRequestBindingException`을 던지고, 이걸 공통 예외 처리에서 401로 바꿉니다.

```java
public PostResponse create(
    @SessionAttribute(Session.LOGIN_MEMBER_ID) Long memberId,
    @Valid @RequestBody PostRequest request
) { ... }
```

```java
@ExceptionHandler(ServletRequestBindingException.class)
public ResponseEntity<ErrorResponse> handleNotLoggedIn(ServletRequestBindingException e) {
    return toResponse(ErrorCode.LOGIN_REQUIRED); // 401 "로그인이 필요합니다."
}
```

## 프론트의 로그인 상태: Context

### 로그인 정보는 서버에 물어본다

로그인 상태는 서버 세션에 있습니다. 그래서 프론트는 로그인 여부를 따로 저장하지 않고, 내 정보 API(`GET /members`)로 서버에 물어본 결과를 씁니다. 이 결과는 다른 서버 데이터와 똑같이 React Query 캐시(`['me']`)에 들어갑니다.

```tsx
export default function AuthProvider({ children }: { children: ReactNode }) {
  const { data, isPending } = useMyInfo()

  return (
    <AuthContext.Provider value={{ user: data ?? null, isLoading: isPending }}>
      {children}
    </AuthContext.Provider>
  )
}
```

Context는 이 값을 `user`, `isLoading`으로 꺼내 쓰기 쉽게 앱 전체에 전달하는 통로 역할만 합니다.

```ts
export const AuthContext = createContext<AuthValue | null>(null)

export function useAuth() {
  const value = useContext(AuthContext)
  if (!value) {
    throw new Error('useAuth는 AuthProvider 안에서만 쓸 수 있습니다.')
  }
  return value
}

export function useLoginMemberId() {
  return useAuth().user?.id
}
```

`useAuth`를 쓰는 곳은 이렇습니다.

| 사용처 | 하는 일 |
|---|---|
| 헤더 | 로그인 전: 로그인·회원가입 / 로그인 후: 닉네임, 마이페이지, 로그아웃 |
| 메인, 목록 | 로그인했을 때만 글쓰기 버튼 |
| 댓글 영역 | 로그인했으면 입력창, 아니면 로그인 안내 |
| `RequireAuth` | 글쓰기·수정·마이페이지는 로그인 안 했으면 로그인 화면으로 |
| 상세, 댓글 | `writerId === user.id`로 내 글·내 댓글인지 확인 |

### 401을 에러가 아니라 null로

처음에는 로그아웃하고 나서 화면을 새로고침(`window.location.reload()`)해야 헤더가 비로그인으로 바뀌었습니다. 원인은 React Query가 실패한 요청을 다루는 방식에 있었습니다.

```
로그인 상태    ['me'] data = { id: 1, nickname: '추현민' }
로그아웃       ['me'] 다시 받기 → 401 → status: error, data는 그대로 { id: 1, ... }
AuthProvider   user = data ?? null → 여전히 로그인한 사람
```

다시 받기가 실패하면 status는 error가 되지만, data는 마지막으로 성공한 값을 그대로 남겨 둡니다. 화면이 잠깐 실패해도 기존 데이터를 보여 주려는 동작인데, 로그인 정보에서는 이게 "로그아웃했는데 로그인한 사람"으로 보이는 문제가 됐습니다. 새로고침하면 캐시가 통째로 사라져서 맞게 보였던 것입니다.

내 정보 API의 401은 에러가 아니라 "로그인 안 함"이라는 정상 상태입니다. 그래서 401일 때는 null을 돌려주게 바꿨고, 새로고침을 지웠습니다.

```ts
export async function fetchMyInfo() {
  try {
    const { data } = await apiClient.get<MemberInfo>('/members')
    return data
  } catch (error) {
    //401은 로그인 안 한 정상 상태라 에러 대신 null
    if (isAxiosError(error) && error.response?.status === 401) {
      return null
    }
    throw error
  }
}
```

### Context로 전달하는 이유

게시판의 상태를 서버 상태, 주소 상태, 화면 상태, 전역 상태로 나눴고, 전역 상태로 남는 건 로그인한 사용자 하나였습니다. 그런데 로그인 정보도 원본은 서버에 있는 서버 상태라서, 저장하고 다시 받는 일은 이미 React Query가 합니다. 전역으로 필요한 건 "꺼내 쓰는 통로"뿐이고 값이 바뀌는 때도 로그인, 로그아웃, 닉네임 변경 정도로 드뭅니다. 그래서 라이브러리를 더하지 않고 React 기본 기능인 Context로 충분하다고 판단했습니다.

#### 중앙 상태관리(Redux, Zustand)와 비교

| | Context | Redux (Toolkit) | Zustand |
|---|---|---|---|
| 정체 | React 기본 기능, 값을 아래로 전달하는 통로 | 앱 전체 상태를 한 저장소(store)에 모아 관리 | Redux보다 가벼운 저장소 라이브러리 |
| 값이 바뀔 때 다시 그려지는 범위 | 그 Context를 쓰는 컴포넌트 전부 | 선택(selector)한 값이 바뀐 컴포넌트만 | 선택한 값이 바뀐 컴포넌트만 |
| 어울리는 상태 | 드물게 바뀌는 값 (로그인 정보, 테마) | 자주 바뀌고 여러 화면이 함께 고치는 복잡한 화면 상태 | 위와 같은 상태를 더 적은 코드로 |

중앙 상태관리를 쓰지 않은 이유:

- **관리할 화면 상태가 없음:** Redux와 Zustand는 서버와 상관없는 화면 상태(장바구니, 여러 단계 입력 폼, 편집기 상태 등)를 여러 화면이 함께 읽고 고칠 때 힘을 발휘합니다. 이 게시판에는 그런 상태가 없습니다. 검색어와 페이지는 주소(URL)에, 입력 값은 각 화면의 state에 있습니다.
- **로그인 정보를 store에 넣으면 같은 값을 두 곳에서 관리하게 됨:** 로그인 정보는 React Query 캐시(`['me']`)에 이미 있습니다. store에 따로 복사하면 로그아웃, 세션 만료, 닉네임 변경 때마다 두 곳을 맞춰야 하고, 하나를 빠뜨리면 화면과 서버가 어긋납니다.
- **다시 그리는 범위가 문제 되지 않음:** Context는 값이 바뀌면 쓰는 컴포넌트가 전부 다시 그려지는 게 단점입니다. 하지만 로그인 정보는 바뀌는 일이 드물고, 쓰는 곳도 헤더, RequireAuth, 본인 글 버튼 정도라 성능 차이가 없습니다.

중앙 상태관리를 고려할 때:

- 서버와 상관없는 화면 상태가 여러 화면에서 공유되며 늘어날 때
- 자주 바뀌는 값을 Context로 전달해서, 상관없는 컴포넌트까지 다시 그려지는 게 문제 될 때
- 상태가 언제 왜 바뀌었는지 기록을 보며 디버깅해야 할 만큼 흐름이 복잡해질 때

## 권한 처리

권한은 서버, 라우트, 화면 세 곳에서 처리합니다.

| 위치 | 무엇을 | 어떻게 |
|---|---|---|
| 서버: 로그인 | 글·댓글 작성, 수정, 삭제, 내 정보 | 세션이 없으면 401 |
| 서버: 본인 | 글·댓글 수정, 삭제, 노출 변경 | 작성자가 아니면 403 |
| 서버: 비노출 글 | 상세 | 작성자가 아니면 없는 글과 같은 404 |
| 서버: 비노출 글 | 목록, 검색 | 노출 글 + 내 비노출 글만 |
| 라우트 | 글쓰기, 수정, 마이페이지 | `RequireAuth`가 로그인 화면으로 보냄 |
| 화면 | 글쓰기 버튼, 댓글 입력창, 수정·삭제 버튼 | 로그인 여부, 내 글 여부로 숨김 |


화면 쪽은 로그인이 필요한 화면을 `RequireAuth`로 감쌌습니다.

```tsx
export default function RequireAuth() {
  const { user, isLoading } = useAuth()

  if (isLoading) {
    return <p>불러오는 중...</p>
  }
  if (!user) {
    return <Navigate to="/login" replace></Navigate>
  }
  return <Outlet />
}
```

여기서 중요한 건 역할 구분입니다. 버튼을 숨기는 건 사용자가 못 쓸 기능을 보지 않게 하는 편의이고, `RequireAuth`는 주소를 직접 쳐서 들어오는 경우를 막는 편의입니다. 화면을 거치지 않고 API를 직접 부르는 요청은 프론트가 막을 수 없습니다. 실제로 막는 건 서버의 401, 403, 404입니다. 로그인 없이 글쓰기 API를 직접 부르면 401이 옵니다.

## 조회수 중복 방지

상세 화면에 들어가면 조회수가 1 늘어나는데, 새로고침할 때마다 늘지 않게 하는 게 선택 요구사항이었습니다. "같은 사람을 어떤 기준으로 판단할지 직접 정하라"는 조건이 붙어 있었습니다.

### 방식 비교

| 방식 | 같은 사람 판단 | 장점 | 단점 |
|---|---|---|---|
| DB 조회 기록 테이블 | 회원 id | 기기를 바꿔도 정확 | 조회마다 insert, 기록이 계속 쌓임, 비회원은 못 막음 |
| 세션 | 세션 | 서버에서만 처리 | 비회원도 세션을 만들어야 함, 서버 메모리 사용 |
| 쿠키 | 브라우저 | DB 작업 없음, 회원·비회원 같은 방식 | 다른 브라우저나 쿠키 삭제 시 다시 셈 |
| IP | IP 주소 | 쿠키를 지워도 유지 | 같은 IP를 쓰는 여러 사람을 한 명으로 셈 |
| Redis + 만료 시간 | 회원 id나 IP | 빠르고 자동 만료 | 서버 구성 추가 |

처음에는 회원만 DB 테이블(`post_view`)에 (글, 회원)을 기록해서 한 번만 셌고, 비회원은 막지 않았습니다. 이걸 쿠키 하나로 바꿨습니다.

### 쿠키를 고른 이유

- 회원과 비회원을 같은 방식으로 처리할 수 있습니다. 테이블 방식은 비회원을 막지 못했습니다.
- 조회할 때마다 DB에 기록하지 않아도 됩니다. 회원 수 × 글 수만큼 쌓이는 조회 기록 테이블도 없어집니다.

### 구현

본 글 번호를 `viewedPosts` 쿠키 하나에 `2.3.12`처럼 모읍니다.

```
첫 조회     요청: 쿠키 없음                → 조회수 +1, 응답 Set-Cookie: viewedPosts=2
새로고침    요청: Cookie: viewedPosts=2    → 이미 봄, 조회수 그대로
다른 글     요청: Cookie: viewedPosts=2    → 3번 처음 봄 → +1, Set-Cookie: viewedPosts=2.3
```

쿠키는 HTTP 요청과 응답의 일이라 컨트롤러에서 다루고, 서비스는 "이미 본 글인지"만 받습니다.

```java
public PostDetailResponse detail(
    @SessionAttribute(name = Session.LOGIN_MEMBER_ID, required = false) Long memberId,
    @PathVariable Long postId,
    @CookieValue(name = ViewedPostsCookie.VIEWED_POSTS, required = false)
        String viewedPosts,
        HttpServletRequest request,
        HttpServletResponse response
    ) {
        boolean viewed = viewedPostsCookie.hasViewed(viewedPosts, postId);
        PostDetailResponse detail = postService.detail(postId, memberId, viewed);
        //처음 본 글이면 쿠키에 글 번호를 추가 (회원, 비회원 구분 없음 조회에 성공했을 때만)
        if (!viewed) {
            ResponseCookie cookie = viewedPostsCookie.add(viewedPosts, postId, request.getContextPath());
            response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
        }
        return detail;
    }    

//쿠키에 이 글 번호가 있는지
public boolean hasViewed(String value, Long postId) {
    if (value == null || value.isBlank()) {
        return false;
    }
    return Arrays.asList(value.split("\\.")).contains(String.valueOf(postId));
}

//기존 값 뒤에 글 번호를 붙인 새 쿠키
public ResponseCookie add(String value, Long postId, String contextPath) {
    String newValue = (value == null || value.isBlank())
        ? String.valueOf(postId)
        : value + "." + postId;

    return ResponseCookie.from(VIEWED_POSTS, newValue)
        .path(contextPath + "/posts") //게시글 요청에만 전송 (/api/posts)
        .maxAge(Duration.ofDays(1)) //24시간 동안 같은 글들은 다시 세지 않음 (글번호가 추가되면 갱신됨)
        .httpOnly(true) //JavaScript에서 읽거나 바꿀 수 없게
        .sameSite("Lax")
        .build();
}
```

- 서비스를 먼저 부르고 쿠키를 붙입니다. 없는 글이나 비노출 글이면 예외가 나서 쿠키가 붙지 않으므로, 실제로 본 글만 쿠키에 남습니다.
- `HttpOnly`로 스크립트가 쿠키 값을 바꿔 조회수를 조작하지 못하게 했습니다.
- 쿠키 값에는 쉼표를 쓸 수 없어서 점으로 구분했습니다.

### 프론트도 상세를 다시 부르지 않게

중복조회수 증가는 막았지만, 쿠키가 만료됐거나 없으면 상세를 부를 때마다 조회수가 늘어나므로, 프론트에서도 불필요한 재요청을 줄였습니다.

- 상세는 `refetchOnWindowFocus: false`로, 다른 탭에 갔다 와도 다시 받지 않습니다.
- 노출·비노출을 바꿀 때는 상세를 다시 받지 않고 `setQueryData`로 캐시의 `visible` 값만 바꿉니다.
- 닉네임을 바꿨을 때 상세 캐시는 `refetchType: 'none'`으로 "오래됐다"고 표시만 하고 지금 바로 다시 받지 않습니다.

## 정리

- 로그인은 세션으로 유지하고, 로그인할 때 세션을 새로 만들어 세션 고정 공격을 막았습니다.
- 프론트는 로그인 상태를 따로 저장하지 않고 서버에 물어본 결과(React Query `['me']`)를 Context로 전달했습니다. 내 정보의 401은 에러가 아니라 null로 처리해야 로그아웃이 바로 반영됩니다.
- 권한은 서버(401, 403, 404)가 실제로 막고, 라우트와 화면은 사용자 편의로 나눴습니다.
- 조회수 중복은 쿠키 하나로 회원과 비회원을 같은 기준(같은 브라우저)으로 막았고, 프론트도 상세를 불필요하게 다시 부르지 않게 했습니다.
