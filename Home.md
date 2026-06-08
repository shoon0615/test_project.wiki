# 🏠 Project Wiki

> Next.js App Router 기반 CRUD 서비스 프로젝트 문서

---

# 📖 Overview

본 프로젝트는 단순 CRUD 구현이 아닌, 실무에서 자주 사용하는 프론트엔드 및 백엔드 기술 스택을 학습하고 정리하기 위한 프로젝트입니다.

주요 목표

* Next.js App Router
* React Query
* RHF (React Hook Form)
* Zod Validation
* Auth.js Authentication
* Prisma ORM
* NestJS
* Spring Boot
* Docker / DevContainer
* Playwright

---

# 🏗️ Architecture

프로젝트 전체 구조 및 요청 흐름

### 문서

* Request Flow
* SSR & Hydration
* Project Structure
* Layer Architecture
* ADR

### 목적

* 데이터 흐름 이해
* 계층 구조 이해
* 기술 의사결정 기록

---

# 🖥️ Frontend

프론트엔드 기술 문서

### Next.js

* App Router
* Routing
* Server Component
* Client Component
* Server Action
* Route Handler

### React Query

* Prefetch
* Query
* Mutation
* Hydration
* Cache

### Form

* RHF
* Zod
* Validation

### State

* Zustand

### Search Params

* searchParams
* qs
* nuqs

### UI

* Shadcn UI
* Radix UI

---

# 📦 Backend

백엔드 기술 문서

## Common

공통 규칙

* API Convention
* Error Handling
* Authentication
* Authorization
* Validation
* Pagination

## Json Server

Mock API

* CRUD
* Pagination
* Relations
* Expand

## Prisma

ORM

* Schema
* Migration
* Seed
* Transaction
* Repository Pattern

## NestJS

Node.js Backend

* Controller
* Service
* Module
* Guard
* Pipe
* Exception Filter

## Spring Boot

Java Backend

* Controller
* Service
* Repository
* Security
* JWT
* ProblemDetail
* Multi Module

---

# 📋 Features

실제 구현 기능

## Snack

* List
* Detail
* Create
* Update
* Delete

## Board

게시판 기능

## User

사용자 기능

## Auth

* Signin
* Signup
* Session
* Authorization

---

# 🛠 Development

개발 환경 및 운영

## Environment

* Node.js
* Docker
* DevContainer

## Testing

* Playwright
* Cypress
* Vitest

## Deployment

* Docker
* CI/CD

---

# 🚨 Troubleshooting

개발 중 발생한 문제 해결 기록

예시

* Hydration Error
* Radix Select
* Server Action Not Found
* Missing Secret
* Path To Regexp
* React Query
* Auth.js
* Prisma

---

# 📚 ADR

Architecture Decision Record

프로젝트에서 내린 기술적 의사결정 기록

예시

* ADR-001 Why React Query
* ADR-002 Why RHF + Zod
* ADR-003 Why Zustand
* ADR-004 Why App Router
* ADR-005 Why Auth.js
* ADR-006 Why Prisma
* ADR-007 Why Route Handler
* ADR-008 Why Server Action

---

# 📌 Reading Order

프로젝트를 처음 보는 경우 아래 순서대로 읽는 것을 권장합니다.

1. Architecture
2. Project Structure
3. Next.js
4. React Query
5. Authentication
6. Form
7. Backend
8. Features
9. Troubleshooting
10. ADR
