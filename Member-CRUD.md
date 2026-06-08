> Auth.js 기반 회원 기능 예제입니다.
>
> Auth 문서에서 설명한 인증 구조를 실제 기능으로 연결합니다.

---

# 목차

- [1. 한눈에 보기](#1-한눈에-보기)
- [2. 구현 기능](#2-구현-기능)
- [3. 폴더 구조](#3-폴더-구조)
- [4. 인증 흐름](#4-인증-흐름)
- [5. 회원가입 흐름](#5-회원가입-흐름)
- [6. 로그인 흐름](#6-로그인-흐름)
- [7. 세션 흐름](#7-세션-흐름)
- [8. 페이지 구성](#8-페이지-구성)
- [9. Best Practice](#9-best-practice)
- [10. 요약](#10-요약)

---

# 1. 한눈에 보기

Member는 인증 및 회원 기능을 담당합니다.

```txt
Signup
Signin
Signout

Session

My Page

Role
Permission
```

---

# 2. 구현 기능

| 기능 | 설명 |
|--------|--------|
| Signup | 회원가입 |
| Signin | 로그인 |
| Signout | 로그아웃 |
| Session | 로그인 상태 유지 |
| My Page | 회원 정보 조회 |
| Update Profile | 회원 정보 수정 |
| Change Password | 비밀번호 변경 |
| Authorization | 권한 처리 |

---

# 3. 폴더 구조

```txt
features/auth

├─ actions
├─ components
├─ hooks
├─ providers
├─ queries
├─ repositories
├─ schema
├─ services
└─ types
```

---

# 4. 인증 흐름

```txt
Signin Form
 ↓
signIn()
 ↓
Auth.js
 ↓
Credentials Provider
 ↓
authorize()
 ↓
User 조회
 ↓
JWT
 ↓
Session
```

---

# 5. 회원가입 흐름

```txt
Signup Form
 ↓
RHF
 ↓
Zod
 ↓
Server Action
 ↓
Repository
 ↓
DB
```

회원가입 시 비밀번호는 반드시 해시 처리합니다.

---

# 6. 로그인 흐름

```txt
Signin Form
 ↓
RHF
 ↓
Zod
 ↓
signIn()
 ↓
Session 생성
 ↓
Redirect
```

로그인 실패 시 에러 메시지를 표시합니다.

---

# 7. 세션 흐름

```txt
Browser
 ↓
Cookie
 ↓
Auth.js
 ↓
auth()
 ↓
Session
```

Server Component에서는 `auth()`를 사용합니다.

---

# 8. 페이지 구성

```txt
/signin
/signup
/mypage
```

| 페이지 | 역할 |
|----------|----------|
| /signin | 로그인 |
| /signup | 회원가입 |
| /mypage | 내 정보 |

---

# 9. Best Practice

인증

```txt
Auth.js
```

검증

```txt
Zod
```

폼

```txt
React Hook Form
```

비밀번호

```txt
bcrypt
```

세션 조회

```txt
auth()
```

권한 처리

```txt
Server
```

---

# 10. 요약

Member는 프로젝트의 인증 예제입니다.

```txt
Auth
 ↓
Member CRUD
```

순서로 학습하는 것을 권장합니다.