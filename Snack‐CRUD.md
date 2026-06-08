# Snack CRUD

Snack는 본 프로젝트의 기준 CRUD 도메인입니다.

이 프로젝트의 Query, Form, Search, Auth, State 패턴은 모두 Snack 기능을 기준으로 설명합니다.

---

# 목표

Snack 기능을 완성하면 다음 기능을 구현할 수 있습니다.

* 목록 조회
* 검색
* 정렬
* 페이징
* 상세 조회
* 등록
* 수정
* 삭제

이후 Board, Member, Product 등의 기능은 Snack 구조를 복사하여 확장합니다.

---

# 학습 순서

프로젝트를 처음 보는 경우 아래 순서대로 진행합니다.

1. [[Project]]
2. [[Architecture]]
3. [[Query]]
4. [[Search]]
5. [[Form]]
6. [[Auth]]
7. Snack CRUD

---

# 기술 스택

## Frontend

* Next.js App Router
* TypeScript
* TanStack Query
* RHF
* Zod
* shadcn/ui
* nuqs
* qs

## Backend

현재

* json-server

예정

* Prisma
* NestJS
* Spring Boot

---

# 페이지 구조

```txt
/snack
/snack/new
/snack/[id]
/snack/[id]/edit
```

---

# 폴더 구조

```txt
features/snack

├─ actions
├─ components
├─ hooks
├─ prefetch
├─ queries
├─ repositories
├─ schema
├─ services
├─ types
└─ utils
```

---

# 목록 조회 흐름

```txt
Browser
 ↓
/snack
 ↓
page.tsx
 ↓
prefetchSnackList()
 ↓
HydrationBoundary
 ↓
SnackList
 ↓
useSuspenseQuery
 ↓
Route Handler
 ↓
Service
 ↓
Repository
 ↓
json-server
```

---

# 검색 흐름

```txt
Search Form
 ↓
nuqs
 ↓
URL Query String
 ↓
searchParams
 ↓
queryKey
 ↓
React Query
 ↓
List Refresh
```

---

# 등록 흐름

```txt
SnackForm
 ↓
React Hook Form
 ↓
Zod
 ↓
useMutation
 ↓
Server Action
 ↓
Service
 ↓
Repository
 ↓
DB
```

---

# 수정 흐름

```txt
/snack/[id]/edit
 ↓
prefetchSnackDetail
 ↓
HydrationBoundary
 ↓
defaultValues
 ↓
RHF
 ↓
useMutation
 ↓
updateSnack
```

---

# 삭제 흐름

```txt
Delete Button
 ↓
AlertDialog
 ↓
useMutation
 ↓
deleteSnack
 ↓
invalidateQueries
 ↓
List Refresh
```

---

# 공통 컴포넌트

```txt
Search
Sort
Pagination

EmptyState
LoadingState
ErrorState

FormInput
FormSelect
FormTextarea

ConfirmDialog
Toast
```

---

# Query 사용 기준

조회

* useSuspenseQuery

변경

* useMutation

초기 데이터

* prefetchQuery

Hydration

* HydrationBoundary

---

# Form 사용 기준

단순 검색

* form
* Next/Form

CRUD

* RHF

검증

* Zod

서버

* Zod 재검증

---

# 확장

Snack CRUD가 완성되면 다음 기능을 구현합니다.

## Board CRUD

* 게시판
* 댓글
* 작성자 권한

## Member

* 로그인
* 회원가입
* 마이페이지

## Prisma

* json-server 제거
* 실제 DB 연결

## NestJS

* API 서버 분리

## Spring Boot

* Java Backend 버전

```
```
