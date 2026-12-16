---
title: '스프링 시큐리티를 활용한 세션 기반 인증'
description: '세션 기반 인증의 동작 원리와 Spring Security를 활용한 인증 및 보안 처리 과정을 정리해봤습니다.'
pubDate: '2026-12-16'
category: 'study'
tags: ['Spring Security', 'Session', 'Cookie', 'CSRF']
author: 'hogyun-lee'
draft: false
---

## 1. HTTP의 무상태성(Stateless)

HTTP 프로토콜은 기본적으로 **무상태성(Stateless)** 을 갖기 때문에 이전 요청의 상태가 무엇이었는지 기억하지 못한다.

따라서 사용자가 로그인에 성공하더라도 로그인 상태를 유지할 수 있는 방법이 없다면 이후 요청에서 서버는 로그인한 사용자인지 판단할 수 없다.

![](../images/leehk-week07/image1.png)

이를 해결하기 위해선 클라이언트가 서버에게 로그인 상태에 대한 정보도 함께 전달해야 한다.

![](../images/leehk-week07/image2.png)

이를 구현하는 방법으로는 JWT, 세션 등이 있고 이번 글에서는 세션 기반 인증에 대해 알아보고자 한다.

---

## 2. 세션 기반 인증 과정

세션 기반 인증에서는 서버가 세션(세션 ID + 인증 정보) 생성 후 Response 헤더(`Set-Cookie`)를 통해 세션 ID가 담긴 쿠키를 전달한다.

클라이언트는 이를 저장하고, 다음번 요청 때 쿠키의 전송 조건을 만족하면 Request 헤더(`Cookie`)를 통해 서버로 전달한다.

그 후 서버는 전달받은 세션 ID와 일치하는 세션을 찾아 **해당 세션에 저장된 인증 정보를 확인**한 후 응답한다.

![](../images/leehk-week07/image3.png)

### - 로그인 성공 후 Response 헤더(Set-Cookie)를 통해 세션 ID를 발급받은 모습

![](../images/leehk-week07/image4.png)

### - 이후 내 정보 조회 시 Request 헤더(Cookie)를 통해 서버로 세션 ID를 전달하는 모습

![](../images/leehk-week07/image5.png)

---

## 3. 스프링 시큐리티

### (1) Spring Security란?

스프링에서 인증, 인가, 각종 보안 기능을 사용할 수 있게 해주는 프레임워크이다.

- **인증(Authentication)**: 사용자가 누구인지 확인하는 과정
- **인가(Authorization)**: 사용자에게 해당 기능을 이용할 권한이 있는지 확인하는 과정

### (2) SecurityFilterChain이란?

스프링 시큐리티 필터 체인은 **HTTP 요청이 컨트롤러에 도달하기 전에 보안 작업을 수행**하는 역할을 한다.

따라서 만약 외부 요청이 필터를 통과하지 못하면 오류 응답이 반환된다.

![](../images/leehk-week07/image6.png)

---

## 4. 스프링 시큐리티를 활용한 보안 처리

### (1) BCrypt를 활용한 비밀번호 해시

비밀번호를 DB에 평문 그대로 저장하면 DB가 해킹당했을 때 그대로 노출될 수 있으므로 **BCrypt 방식으로 비밀번호를 해시하여 저장**했다.

#### - SecurityConfig.java

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

#### - 회원가입 시 비밀번호 해시 처리

```java
String rawPassword = request.getPassword();
String hashedPassword = passwordEncoder.encode(rawPassword);
```

#### - 로그인 시 비밀번호 일치 여부 검증

```java
boolean passwordMatches = passwordEncoder.matches(request.getPassword(), member.getPassword());
```

### (2) 세션 고정 공격(Session Fixation) 방어

세션 고정 공격은 공격자가 기존 세션 ID를 사용하도록 유도한 뒤 사용자가 로그인하면 그 인증을 가로채는 공격이다.

이를 막기 위해 **로그인 성공 후 기존 세션 ID를 새로운 값으로 변경**했다.

#### - MemberServiceImpl.java의 login 메서드 내부

```java
// 로그인 성공 시 기존 세션 ID 변경
if (httpRequest.getSession(false) != null) {
    httpRequest.changeSessionId();
}
```

### (3) CSRF 공격 방어

CSRF 공격은 사용자의 로그인 상태를 악용하여 사용자가 의도하지 않은 요청을 서버에 보내는 공격이다. ex) 강제 회원 탈퇴

이것이 가능한 이유는 클라이언트가 요청을 보낼 때 쿠키의 전송 조건을 만족하면 세션 ID가 포함된 `Cookie` 헤더도 자동으로 함께 전송하기 때문이다.

세션 ID만으로 사용자를 인증한다면, 예를들어 악성 사이트에서 정상 사이트의 회원 탈퇴 API를 호출하도록 유도했을 때 악성 사이트의 '이벤트 참여하기' 버튼을 클릭하는 순간 실제로는 정상 사이트의 회원 탈퇴 요청이 처리될 수 있다.

이를 막기 위해 기존 세션 ID 쿠키(JSESSIONID)와 별도로 CSRF 토큰 쿠키(XSRF-TOKEN)를 추가했다.

**CSRF 토큰**은 요청 시 `Cookie` 헤더뿐만 아니라 `X-XSRF-TOKEN` 헤더에도 포함되어 전달되는데, `Cookie` 헤더와는 달리 **`X-XSRF-TOKEN` 헤더는 자동으로 전달되지 않으므로** 프론트에서 쿠키에 저장된 CSRF 토큰 값을 읽어 별도로 추가해야 한다.

이를 통해 서버는 `Cookie` 헤더에 포함된 CSRF 토큰과 `X-XSRF-TOKEN` 헤더의 CSRF 토큰이 일치하는지 검증한다.

그러나 브라우저는 쿠키의 도메인 등을 기반으로 접근할 수 있는 범위를 제한하므로 **악성 사이트는 정상 사이트 쿠키의 CSRF 토큰 값을 읽을 수 없다.** 따라서 세션 ID가 전달되더라도 `X-XSRF-TOKEN` 헤더에 올바른 CSRF 토큰 값을 담아 보낼 수 없기 때문에 CSRF 토큰 검증에 실패하여 회원 탈퇴 API 요청이 거부된다.

#### - SecurityConfig.java

```java
@Bean
public CookieCsrfTokenRepository cookieCsrfTokenRepository() {

    // 프론트에서 CSRF 토큰 쿠키 값을 읽을 수 있도록 HttpOnly 비활성화
    return CookieCsrfTokenRepository.withHttpOnlyFalse();
}
```

```java
.csrf(csrf -> csrf.spa()
                  .csrfTokenRepository(csrfTokenRepository))
```

`CookieCsrfTokenRepository`를 사용하면 CSRF 토큰을 `XSRF-TOKEN`이라는 이름의 쿠키로 관리할 수 있다.

또한 프론트에서 CSRF 토큰 쿠키를 읽어 `X-XSRF-TOKEN` 헤더에 담아 전달해야 하므로 `withHttpOnlyFalse()`를 사용하여 HttpOnly를 비활성화했다.

반면 세션 ID 쿠키는 JS에서 직접 읽으면 안되므로 HttpOnly를 활성화했다.

```properties
# JavaScript를 통한 세션 ID 쿠키 접근 제한
server.servlet.session.cookie.http-only=true
```

CSRF 토큰 쿠키의 HttpOnly를 비활성화하더라도 브라우저의 쿠키 접근 제한으로 인해 다른 도메인의 악성 사이트에서는 정상 사이트의 CSRF 토큰 값을 읽을 수 없다.

#### - Cookie 헤더와 X-XSRF-TOKEN 헤더에 정상적으로 CSRF 토큰 전달

![](../images/leehk-week07/image7.png)

#### => 로그인 후 게시글 작성 성공

#### - CSRF 토큰 누락으로 인한 요청 거부 (403)

![](../images/leehk-week07/image8.png)

#### => 로그인은 성공했지만 `X-XSRF-TOKEN` 헤더에 CSRF 토큰이 존재하지 않아 게시글 작성이 실패하는 모습

#### - same-site 설정을 통해서 CSRF 공격을 막을 수 있었지만 CSRF 토큰도 함께 사용한 이유

현재 프로젝트에서는 CSRF 토큰 검증뿐만 아니라 세션 쿠키의 same-site 속성을 lax로 설정하여 CSRF 공격을 방어하고 있다.

```properties
server.servlet.session.cookie.same-site=lax
```

same-site를 lax로 설정하면 다른 사이트에서 보낸 POST, PATCH, DELETE 요청에는 쿠키가 전달되지 않으므로 CSRF 공격을 방어할 수 있다.

다만 same-site는 출처(Origin)가 아닌 사이트(Site)를 기준으로 판단한다.

- 출처(Origin): 프로토콜 + 호스트 + 포트 번호
- 사이트(Site): 프로토콜 + 도메인

예를 들어 정상 사이트가 `https://board.example.com`이고 악성 사이트가 `https://event.example.com`라면 서로 다른 출처이지만 동일한 사이트이므로 쿠키가 전달될 수 있다.

따라서 **same-site 설정만으로는 모든 CSRF 공격을 막을 수 없으므로 CSRF 토큰을 함께 사용했다.**