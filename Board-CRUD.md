> Snack CRUD를 확장한 게시판 예제입니다.
>
> 작성자, 권한, 댓글 기능이 추가됩니다.

---

# 목차

- [1. 한눈에 보기](#1-한눈에-보기)
- [2. 구현 기능](#2-구현-기능)
- [3. 폴더 구조](#3-폴더-구조)
- [4. 조회 흐름](#4-조회-흐름)
- [5. 변경 흐름](#5-변경-흐름)
- [6. 권한 처리](#6-권한-처리)
- [7. 페이지 구성](#7-페이지-구성)
- [8. Best Practice](#8-best-practice)
- [9. 요약](#9-요약)

---

# 1. 한눈에 보기

Board는 Snack CRUD를 기반으로 작성자 기능을 추가한 예제입니다.

```txt
List
Search
Sort
Pagination

Detail

Create
Edit
Delete

Comment
Author
Permission
```

---

# 2. 구현 기능

| 기능 | 설명 |
|--------|--------|
| List | 게시글 목록 |
| Search | 검색 |
| Detail | 상세 |
| Create | 작성 |
| Edit | 수정 |
| Delete | 삭제 |
| Comment | 댓글 |
| Author | 작성자 |
| Permission | 권한 |

---

# 3. 폴더 구조

```txt
features/board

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

---

# 6. 권한 처리

```txt
auth()
 ↓
Session
 ↓
Author Check
 ↓
Edit/Delete
```

작성자 또는 관리자만 수정 및 삭제 가능합니다.

---

# 7. 페이지 구성

```txt
/board
/board/new
/board/[id]
/board/[id]/edit
```

| 페이지 | 역할 |
|----------|----------|
| /board | 목록 |
| /new | 작성 |
| /[id] | 상세 |
| /edit | 수정 |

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

권한

```txt
auth()
```

검증

```txt
Zod
```

---

# 9. 요약

Board는 Snack CRUD를 확장한 게시판 예제입니다.

```txt
Snack CRUD
 ↓
Board CRUD
```

작성자 및 권한 기능을 추가합니다.