---
title: 'React 컴포넌트, props'
description: '게시판 화면을 예로 컴포넌트와 props를 설명합니다.'
pubDate: '2026-12-04'
category: 'study'
tags: ['React', '컴포넌트', 'props', '5주 차']
author: 'hyunmin-choo'
draft: false
---

정적 화면을 만들면서 사용한 컴포넌트와 props를 게시판 코드로 정리합니다.

## 컴포넌트

### 컴포넌트란

컴포넌트는 화면의 한 조각을 돌려주는 함수로, 여러 곳에서 다시 쓸 수 있는 UI 단위입니다. HTML처럼 보이는 JSX를 반환합니다. JSX는 빌드할 때 `jsx('main', ...)` 같은 함수 호출로 바뀌는 문법이라, 중괄호 `{}` 안에 자바스크립트 값과 식을 넣을 수 있습니다.

```tsx
// 모든 화면 공통 틀: 헤더 + 본문
export default function Layout() {
  return (
    <>
      <Header />
      <main className={styles.main}>
        <Outlet />
      </main>
    </>
  )
}
```

`<Header />`처럼 다른 컴포넌트를 태그처럼 넣어 조립합니다. `<>...</>`는 여러 요소를 감싸기만 하는 빈 태그(Fragment)로, 컴포넌트는 텍스트나 배열, 널값도 반환할 수 있는데 jsx가 함수 호출이므로 최상위 요소를 하나만 반환해야 해서 씁니다. `<Outlet />`은 React Router가 주소에 맞는 화면을 넣는 자리입니다.

### 게시판 화면을 컴포넌트로 나누기

같은 모양이 두 곳 이상에서 나오거나, 하는 일이 분명한 묶음이면 컴포넌트로 나눴습니다.

| 컴포넌트 | 쓰는 곳 | 나눈 이유 |
|---|---|---|
| `Layout`, `Header` | 모든 화면 | 헤더를 화면마다 넣지 않기 위해 |
| `PostTable` | 메인 최신·인기, 게시판 목록 | 같은 표가 세 번 나옴 |
| `Button`, `LinkButton` | 거의 모든 화면 | 버튼 모양을 한 곳에서 관리 |
| `TextField`, `TextAreaField` | 로그인, 회원가입, 글쓰기, 내 정보, 댓글 | 라벨, 입력칸, 안내 문구 묶음이 반복됨 |
| `Pagination` | 게시판 목록 | 페이지 번호 버튼 묶음이라는 역할이 분명함 |

폴더는 여러 기능이 같이 쓰는 것은 `shared/components`, 한 기능에서만 쓰는 것은 `features/post/components`처럼 기능 폴더에 두었습니다. 

## props

### props로 데이터 넘기기

props는 부모 컴포넌트가 자식 컴포넌트에 넘기는 값입니다. HTML 속성처럼 쓰고, 자식은 함수의 매개변수로 받습니다.

```tsx
// 받는 쪽: PostTable
type Props = {
  posts: PostListItems[]
}

export default function PostTable({ posts }: Props) {
  return (
    <tbody>
      {posts.map((post) => (
        <tr key={post.id}>
          <td>{post.title}</td>
          ...
        </tr>
      ))}
    </tbody>
  )
}
```

```tsx
// 넘기는 쪽: MainPage
<PostTable posts={dummyPosts} />
```

`PostTable`은 게시글 목록이 어디서 왔는지 모릅니다. 지금은 화면 안의 더미 데이터를 받고, 6주 차에는 API 응답을 받습니다. 넘기는 값만 바뀌고 표 코드는 그대로입니다. 목록을 `map`으로 그릴 때는 각 줄에 `key`를 줘야 React가 어떤 줄이 바뀌었는지 구분합니다.

`Props` 타입을 정해 두면, 필요한 값을 빠뜨리거나 다른 모양의 값을 넘겼을 때 TypeScript가 바로 에러를 냅니다.

### 받은 값에 따라 그리기

받은 값을 보고 그릴지 말지 정할 수도 있습니다. `{조건 && <태그>}`는 조건이 참일 때만 그립니다. 댓글 수를 제목 옆에 `[2]`처럼 표시할 때 이렇게 썼습니다.

```tsx
{post.commentCount > 0 && <span>[{post.commentCount}]</span>}
```


### props로 모양 바꾸기

같은 컴포넌트라도 props로 조금씩 다르게 보이게 할 수 있습니다. 버튼은 화면마다 색과 크기가 달라야 해서, 버튼을 여러 개 만들지 않고 `Button` 하나에 `variant`(색)와 `small`(크기) 옵션을 두었습니다.

```tsx
type Variant = 'primary' | 'secondary' | 'danger'

type StyleProps = {
  variant?: Variant // 색: 파란 버튼, 테두리 버튼, 빨간 버튼
  small?: boolean // 작은 버튼
}

function classNames({ variant = 'secondary', small = false }: StyleProps) {
  return [styles.button, styles[variant], small ? styles.small : ''].join(' ')
}
```

```tsx
<Button>중복 확인</Button>                                  // 기본: 테두리 버튼
<Button type="submit" variant="primary">가입하기</Button>   // 파란 버튼
<Button variant="danger">삭제</Button>                      // 빨간 버튼
<LinkButton small variant="primary" to="/signup">회원가입</LinkButton>  // 헤더: 작은 파란 버튼
```

`?`는 넘기지 않아도 되는 값이고, `variant = 'secondary'`처럼 기본값을 정해 두면 넘기지 않았을 때 그 값이 쓰입니다. 그래서 아무 옵션 없이 쓴 `<Button>`은 테두리 버튼이 됩니다.

`variant`의 타입을 `string`이 아니라 `'primary' | 'secondary' | 'danger'`로 정해 두어서, `variant="blue"`처럼 없는 값을 넣으면 에디터와 `npm run typecheck`에서 바로 오류가 납니다. 받은 값은 `styles[variant]`로 같은 이름의 CSS 클래스(`.primary`, `.danger`)에 연결됩니다.

`true`/`false` 값은 이름만 적으면 `true`가 넘어갑니다. `<Button small>`은 `<Button small={true}>`와 같습니다.

### 나머지 props 그대로 넘기기

`Button`은 모양을 정하는 `variant`, `small`만 직접 쓰고, 나머지는 그대로 `<button>`에 넘깁니다.

```tsx
export function Button({
  variant,
  small,
  type = 'button',
  ...props
}: StyleProps & ButtonHTMLAttributes<HTMLButtonElement>) {
  return <button type={type} className={classNames({ variant, small })} {...props} />
}
```

`...props`는 앞에서 꺼낸 값을 뺀 나머지 전부를 모은 객체이고, `{...props}`는 그 값들을 속성으로 펼칩니다. 그래서 `onClick`, `disabled`, `children`(버튼 안의 글자) 같은 값을 `Button`에 하나하나 정의하지 않아도 일반 `<button>`처럼 쓸 수 있습니다. 타입에 `ButtonHTMLAttributes`를 합쳐 두어서 `<button>`이 받는 속성은 모두 타입 검사도 됩니다.

`type = 'button'`으로 기본값을 바꾼 이유도 있습니다. `<form>` 안의 `<button>`은 `type`을 적지 않으면 `submit`이 기본이라, 회원가입 화면의 "중복 확인" 버튼을 눌러도 폼 전체가 제출됩니다. 그래서 기본은 일반 버튼으로 두고, 제출 버튼에만 `type="submit"`을 적었습니다.

### props는 읽기 전용

props는 받은 컴포넌트에서 바꿀 수 없는 값입니다. 값을 바꾸려면 그 값을 가진 부모가 바꾸고 다시 내려 줘야 합니다. 데이터는 항상 부모에서 자식으로, 위에서 아래로만 흐릅니다.

자식이 부모에게 무언가를 알려야 할 때는, 부모가 함수를 props로 내려 주고 자식이 그 함수를 호출합니다.

```tsx
// 받는 쪽: Pagination
type Props = {
  page: number // 현재 페이지 (1부터)
  totalPages: number
  onChange: (page: number) => void
}

export default function Pagination({ page, totalPages, onChange }: Props) {
  return (
    <nav>
      ...
      <button disabled={page === totalPages} onClick={() => onChange(page + 1)}>
        다음
      </button>
    </nav>
  )
}
```

```tsx
// 넘기는 쪽: PostListPage
<Pagination page={1} totalPages={3} onChange={() => {}} />
```

`Pagination`은 현재 페이지를 직접 바꾸지 않고 "이 페이지로 바꿔 달라"고 `onChange`로 알리기만 합니다. 실제로 페이지 값을 들고 바꾸는 것은 부모인 게시판 목록 화면이고, 값을 들고 바꾸는 것은 props가 아니라 state(`useState`)의 역할입니다. 지금은 정적 화면이라 `onChange={() => {}}`로 비워 두었고, 6주 차에 목록 화면이 페이지 state를 갖게 됩니다.

| | props | state |
|---|---|---|
| 누가 정하나 | 부모 | 컴포넌트 자신 |
| 바꿀 수 있나 | 받은 쪽은 못 바꿈 (읽기 전용) | `useState`의 setter로 바꿈 |
| 예 | `PostTable`의 `posts`, `Pagination`의 `page` | 목록 화면의 현재 페이지, 입력칸의 값 |

표의 `Pagination`의 `page`와 목록 화면의 현재 페이지는 사실 같은 값입니다. 목록 화면에서는 자기가 들고 바꾸는 state이고, 그 값을 받은 `Pagination`에서는 읽기만 하는 props입니다. 같은 값이라도 어느 컴포넌트에서 보느냐에 따라 state가 되기도 하고 props가 되기도 합니다.

### 자바스크립트로 바꿀 수 있는 경우

앞에서 props는 바꿀 수 없다고 했지만, 자바스크립트 문법으로 바꿀 수 있는 경우가 있습니다.

```tsx
export default function PostTable({ posts }: Props) {
  posts.sort((a, b) => b.viewCount - a.viewCount) // 받은 배열을 조회수순으로 정렬
  ...
}
```

- **props 객체 자체** (`props.page = 2`): 개발 모드에서는 React가 props 객체를 얼려 두어(`Object.freeze`) 에러가 납니다. 여기는 정말로 못 바꿉니다.
- **구조 분해한 변수** (`page = 2`): 함수 안의 지역 변수만 바뀝니다. 다음에 다시 그릴 때는 부모가 준 값으로 돌아갑니다.
- **배열, 객체의 안쪽** (`posts.sort()`, `post.title = '...'`): 얼려 둔 것은 props 객체 바깥 한 겹뿐이라 에러 없이 바뀝니다. 그리고 부모가 가진 원본 배열까지 함께 바뀝니다.

세 번째가 문제입니다. 값은 바뀌었지만 React는 이를 알아채지 못합니다. React는 state의 setter가 호출될 때 다시 그리는데, 직접 고친 값에는 그런 신호가 없습니다. 그래서 화면은 예전 값 그대로이거나, 다른 이유로 다시 그려지는 순간 갑자기 바뀝니다.
그래서 받은 값을 다르게 보여 주고 싶으면 원본을 고치지 않고 새 값을 만듭니다.

```tsx
const sorted = [...posts].sort((a, b) => b.viewCount - a.viewCount) // 복사본을 정렬
```

정리하면, props는 "바꿀 수 없는 값"이라기보다 "바꾸면 React가 모르는 값"입니다. 바꿔야 하는 값은 부모의 state로 둡니다.

## 정리

- 컴포넌트는 화면 조각을 돌려주는 함수이고, 반복되거나 역할이 분명한 모양을 컴포넌트로 나눴습니다.
- props는 부모가 자식에게 넘기는 읽기 전용 값입니다. 데이터를 넘기고, 받은 값에 따라 그리거나 모양을 바꾸고, 함수를 넘겨 자식이 부모에게 알리게 할 수 있습니다.
- props의 배열, 객체는 문법상 고칠 수 있지만 React가 변경을 알아채지 못하므로 고치지 않고, 필요하면 복사본을 만듭니다.
- 6주 차에는 API 응답을 넣고, 페이지 번호나 입력값처럼 바뀌는 값은 state로 관리합니다.
