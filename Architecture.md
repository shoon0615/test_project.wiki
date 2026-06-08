# 🏗️ Request Flow

> 프로젝트 전체 요청 흐름을 설명합니다.

---

# 목적

본 문서는 다음 내용을 설명합니다.

* 조회(Query) 흐름
* 변경(Mutation) 흐름
* React Query 역할
* Route Handler 역할
* Server Action 역할
* Service / Repository 계층 역할

---

# 전체 구조

```text
Browser
 ↓
Next.js
 ↓
Server Component
 ↓
React Query Prefetch
 ↓
HydrationBoundary
 ↓
Client Component
 ↓
React Query
 ↓
Route Handler / Server Action
 ↓
Service
 ↓
Repository
 ↓
Database
```

---

# Query Flow

조회 요청 흐름

```text
Browser
 ↓

URL

 ↓

Page.tsx (Server)

 ↓

searchParams

 ↓

prefetchQuery

 ↓

HydrationBoundary

 ↓

Client Component

 ↓

useSuspenseQuery

 ↓

Route Handler

 ↓

Service

 ↓

Repository

 ↓

Database
```

---

# Query Example

사용자가 목록 페이지 진입

```text
/snack?page=1
```

---

## 1. Browser Request

```text
GET /snack?page=1
```

---

## 2. Page(Server)

```tsx
export default async function Page({
  searchParams
}) {
  ...
}
```

Server Component

---

## 3. Prefetch

```tsx
await queryClient.prefetchQuery(
  snackListQueryOptions(params)
)
```

서버에서 데이터 확보

---

## 4. HydrationBoundary

```tsx
<HydrationBoundary
  state={dehydrate(queryClient)}
>
  <SnackList />
</HydrationBoundary>
```

서버 캐시를 브라우저에 전달

---

## 5. Client Component

```tsx
const { data } =
  useSuspenseQuery(
    snackListQueryOptions(params)
  )
```

추가 요청 없이 즉시 사용

---

## 6. Route Handler

```text
GET /api/snack
```

조회 API

---

## 7. Service

비즈니스 로직 처리

예시

```text
검색 조건

정렬 조건

페이징 계산
```

---

## 8. Repository

DB 접근

예시

```text
Json Server

Prisma

NestJS API

Spring API
```

---

## 9. Database

최종 데이터 조회

---

# Why Query Uses Route Handler

조회는 URL 기반 상태를 사용합니다.

예시

```text
검색

정렬

필터

페이징
```

---

## URL 예시

```text
/snack?page=2

/snack?brand=lotte

/snack?category=cookie

/snack?sort=price
```

---

이러한 상태는

```text
공유

새로고침

뒤로가기

북마크
```

가 가능해야 합니다.

---

따라서

```text
GET
```

기반 Route Handler가 적합합니다.

---

# Mutation Flow

변경 요청 흐름

```text
Browser
 ↓

RHF

 ↓

useMutation

 ↓

Server Action

 ↓

Service

 ↓

Repository

 ↓

Database
```

---

# Create Flow

생성

```text
new/page.tsx

 ↓

Form

 ↓

handleSubmit

 ↓

mutateAsync

 ↓

createSnackAction

 ↓

Service

 ↓

Repository

 ↓

Database
```

---

# Update Flow

수정

```text
edit/page.tsx

 ↓

Prefetch

 ↓

defaultValues

 ↓

mutateAsync

 ↓

updateSnackAction

 ↓

Database
```

---

# Delete Flow

삭제

```text
List

 ↓

Delete Button

 ↓

mutateAsync

 ↓

deleteSnackAction

 ↓

Database
```

---

# Why Mutation Uses Server Action

Server Action은 변경 작업에 최적화되어 있습니다.

---

## 특징

```text
POST 기반

자동 RPC

private env 접근 가능

DB 직접 접근 가능

revalidatePath 지원
```

---

## 장점

```text
URL 작성 불필요

API Endpoint 작성 불필요

보안성 향상

코드량 감소
```

---

# Layer Responsibility

계층별 책임

---

## Page

```text
Routing

Prefetch

HydrationBoundary
```

비즈니스 로직 금지

---

## Component

```text
UI

Interaction
```

---

## Hook

```text
React Query

Client State
```

---

## Route Handler

```text
조회 진입점
```

---

## Server Action

```text
변경 진입점
```

---

## Service

```text
비즈니스 로직
```

---

## Repository

```text
DB

외부 API
```

---

# Backend Branch Strategy

프로젝트는 Repository 계층만 변경하여
다양한 백엔드를 연결할 수 있습니다.

---

## Json Server

```text
Repository

 ↓

Json Server
```

---

## Prisma

```text
Repository

 ↓

Prisma

 ↓

Database
```

---

## NestJS

```text
Repository

 ↓

NestJS API

 ↓

Database
```

---

## Spring Boot

```text
Repository

 ↓

Spring API

 ↓

Database
```

---

# Summary

## Query

```text
Browser
 ↓
URL
 ↓
Route Handler
 ↓
Service
 ↓
Repository
 ↓
Database
```

---

## Mutation

```text
Browser
 ↓
Server Action
 ↓
Service
 ↓
Repository
 ↓
Database
```

---

## Current Project Rules

조회

```text
Route Handler
```

변경

```text
Server Action
```

상태 관리

```text
React Query
```

폼

```text
RHF + Zod
```

데이터 접근

```text
Repository Pattern
```
