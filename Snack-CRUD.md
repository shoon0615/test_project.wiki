# Snack CRUD

> 본 프로젝트의 기준 CRUD 예제입니다.
>
> Query, Form, Search, Auth 문서에서 설명한 패턴을 실제 기능으로 연결합니다.

---

# 목차

- [1. 한눈에 보기](#1-한눈에-보기)
- [2. 구현 기능](#2-구현-기능)
- [3. 폴더 구조](#3-폴더-구조)
- [4. 조회 흐름](#4-조회-흐름)
- [5. 변경 흐름](#5-변경-흐름)
- [6. 페이지 구성](#6-페이지-구성)
- [7. 공통 컴포넌트](#7-공통-컴포넌트)
- [8. Best Practice](#8-best-practice)
- [9. 요약](#9-요약)

---

# 1. 한눈에 보기

Snack는 CRUD 기능 구현을 위한 기준 도메인입니다.

```txt
List
Search
Sort
Pagination

Detail

Create
Edit
Delete
```

Board, Product, Member 기능은 동일한 구조를 사용합니다.

---

# 2. 구현 기능

| 기능 | 설명 |
|--------|--------|
| List | 목록 조회 |
| Search | 검색 |
| Sort | 정렬 |
| Pagination | 페이지 이동 |
| Detail | 상세 조회 |
| Create | 등록 |
| Edit | 수정 |
| Delete | 삭제 |

---

# 3. 폴더 구조

```txt
features/snack

├─ actions
├─ components
├─ prefetch
├─ queries
├─ repositories
├─ schema
├─ services
└─ types
```

---

# 4. 조회 흐름

```txt
page.tsx
 ↓
prefetchQuery
 ↓
HydrationBoundary
 ↓
useSuspenseQuery
 ↓
Repository
 ↓
API
```

조회는 React Query를 사용합니다.

---

# 5. 변경 흐름

```txt
Form
 ↓
RHF
 ↓
Zod
 ↓
useMutation
 ↓
Repository
 ↓
API
```

생성, 수정, 삭제는 Mutation을 사용합니다.

---

# 6. 페이지 구성

```txt
/snack
/snack/new
/snack/[id]
/snack/[id]/edit
```

| 페이지 | 역할 |
|----------|----------|
| /snack | 목록 |
| /new | 등록 |
| /[id] | 상세 |
| /edit | 수정 |

---

# 7. 공통 컴포넌트

```txt
Search
Sort
Pagination

EmptyState
LoadingState
ErrorState

ConfirmDialog
```

재사용 가능한 경우 shared 영역으로 이동합니다.

---

# 8. Best Practice

조회

```txt
prefetchQuery
+
useSuspenseQuery
```

변경

```txt
useMutation
```

검색 상태

```txt
nuqs
```

검증

```txt
Zod
```

폼

```txt
React Hook Form
```

---

# 9. 요약

Snack는 프로젝트의 기준 CRUD 예제입니다.

```txt
Architecture
 ↓
Query
 ↓
Search
 ↓
Form
 ↓
Snack CRUD
```

순서로 학습하는 것을 권장합니다.