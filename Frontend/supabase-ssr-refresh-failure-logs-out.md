# Supabase SSR: 토큰 갱신이 잠깐 실패해도 로그아웃된다

Next.js 미들웨어(proxy)에서 `@supabase/ssr` 로 세션을 갱신하는 구조라면, 인증 서버가 **잠깐** 오류를 내도 사용자가 로그아웃될 수 있다. 라이브러리가 일부 오류에 세션을 지우고, 흔한 미들웨어 코드가 남은 오류까지 "세션 없음"으로 읽기 때문이다.

> 확인 버전: `@supabase/auth-js` 2.105.x

## 라이브러리가 갱신 실패를 나누는 방식

access token 이 만료되면 `getSession()` 이 refresh token 으로 갱신을 시도한다. 실패하면 오류 종류에 따라 처리가 갈린다.

| 갱신 응답 | 오류 타입 | 라이브러리 동작 |
|---|---|---|
| 네트워크 오류 · 502 · 503 · 504 · 52x | `AuthRetryableFetchError` | 세션 유지 · 백오프 재시도 |
| 429 · 500 | `AuthApiError` | 세션 삭제 |
| 본문이 JSON 이 아닌 응답 (앞단 프록시의 HTML 오류 화면 등) | `AuthUnknownError` | 세션 삭제 |
| 400 (refresh token 무효) | `AuthApiError` | 세션 삭제 — 이건 맞는 동작 |

서버 클라이언트에서 "세션 삭제"는 `cookies.setAll` 을 거쳐 **빈 값 쿠키로 응답에 실린다.** 일시적인 429 · 500 에도 브라우저 쿠키가 지워진다.

## 흔한 미들웨어 코드가 한 겹 더 지운다

```ts
const { data: { session }, error } = await supabase.auth.getSession();
if (error || !session) return redirectToSignin();
```

이렇게 쓰면 라이브러리가 세션을 남긴 재시도성 오류(503 · 네트워크)까지 로그아웃 처리된다. 결국 갱신이 어떤 이유로 실패하든 로그아웃이 된다.

## 고치는 방향

- **일시 실패를 따로 판정한다** — `AuthRetryableFetchError` · 429 · 5xx · `AuthUnknownError` 는 "세션 없음"이 아니라 "지금 확인할 수 없음"이다. 로그인 화면으로 보내지 말고 503 같은 일시 오류로 응답한다
- **라이브러리가 지운 쿠키를 되돌린다** — `getSession()` 전에 요청 쿠키를 복사해 두고, 일시 실패면 응답을 새로 만들어 삭제 `Set-Cookie` 를 싣지 않는다
- **만료 토큰으로 페이지를 렌더하게 두지 않는다** — 서버 컴포넌트는 쿠키를 쓸 수 없어서, 거기서 다시 갱신이 일어나면 새로 받은 토큰을 저장하지 못한다
- **"일시 실패"의 범위는 좁게 본다** — refresh token 이 무효라는 응답(400)까지 넓히면 끝난 세션이 계속 살아 있는 것처럼 보인다
