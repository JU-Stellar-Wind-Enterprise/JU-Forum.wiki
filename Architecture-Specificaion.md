# 3-Layered Architecture Specification

## 1. Introduction

This document defines the architectural specification for the **JU Forum** application. The system is designed to provide a centralized discussion and announcement platform for the Jahangirnagar University community.

To ensure modularity, maintainability, type safety, and clear separation of concerns, the system is built using a **3-Layered Architecture** (Presentation, Business Logic, and Data Access).

---

## 2. 3-Layered Architecture Overview

The 3-Layered Architecture divides the application into three horizontal tiers, each with a single, strictly defined responsibility.

```mermaid
graph TD
    A["<b>Presentation Layer (UI & Actions)</b><br>Next.js App Router Pages, React Components, Server Actions<br><i>Captures user input, handles form state, renders UI</i>"]
    B["<b>Business Logic Layer (BLL - Services)</b><br>Domain Services, Validations, Authorization Rules<br><i>Enforces domain rules, hashes passwords, orchestrates workflows</i>"]
    C["<b>Data Access Layer (DAL - Repositories)</b><br>Prisma Repositories, Prisma Client Singleton, PostgreSQL<br><i>Executes database CRUD queries and transactions</i>"]

    A -->|Invokes| B
    B -->|Queries| C
```

### 2.1 Layer Responsibilities

1. **Presentation Layer (UI):**
   - Renders server-side and client-side user interfaces using Next.js App Router pages and React components.
   - Captures user interactions, form submissions, and query parameters.
   - Utilizes Next.js **Server Actions** (`src/actions/`) as controllers that extract form payloads, verify authentication, invoke domain services, and trigger page redirects.
   - Has zero knowledge of database schemas, SQL operations, or direct persistence logic.

2. **Business Logic Layer (BLL):**
   - Serves as the core engine of the system (`src/services/`).
   - Enforces business rules, input validation, role-based authorization checks, credential hashing (bcryptjs), and transaction workflows (e.g., OTP email generation).
   - Encapsulates error handling by returning standardized, serializable `ActionResult<T>` response envelopes rather than leaking internal errors.
   - Interacts with the Data Access Layer to retrieve and persist data.

3. **Data Access Layer (DAL):**
   - Handles raw read and write operations against the PostgreSQL database via **Prisma ORM** (`src/repositories/`).
   - Exports focused, modular CRUD query functions (e.g., `findByEmail`, `createPost`, `listAnnouncements`).
   - Has zero knowledge of HTTP requests, cookies, UI state, or presentation logic.

---

### 2.2 Data Flow and Dependency Rules

> **Strict Unidirectional Dependency Rule:**
> $$\text{Presentation Layer (UI / Actions)} \longrightarrow \text{Business Logic Layer (Services)} \longrightarrow \text{Data Access Layer (Repositories)}$$

- **Presentation** can only call functions exposed by the **BLL** (Services) and internal UI helpers. It must **never** import directly from the DAL (Repositories).
- **Business Logic Layer (BLL)** processes domain rules and calls persistence operations exposed by the **DAL** (Repositories).
- **Data Access Layer (DAL)** interacts solely with Prisma Client and PostgreSQL, having zero dependencies on upper layers.

---

## 3. Mapping to Next.js 16 & Prisma ORM

| Architectural Layer | Implementation Unit | Location | Primary Responsibilities |
|---|---|---|---|
| **Presentation Layer** | Next.js App Router Pages | `src/app/` | Page routing, layout composition, server-side data fetching |
| **Presentation Layer** | React UI Components | `src/components/` | Form UI, pending states with `useActionState`, visual display |
| **Presentation Layer** | Next.js Server Actions | `src/actions/` | Form action handlers, input extraction, navigation (`redirect`) |
| **Business Logic Layer** | Domain Services | `src/services/` | Input validation, auth logic, password hashing, domain rules |
| **Business Logic Layer** | Core Utilities & Security | `src/lib/` | Session management (`session.ts`), email dispatch (`mailer.ts`) |
| **Data Access Layer** | Database Repositories | `src/repositories/` | Direct Prisma queries (`findUnique`, `create`, `update`, `delete`) |
| **Data Access Layer** | Database ORM & Client | `src/lib/prisma.ts`, `prisma/` | Prisma schema (`schema.prisma`), Prisma adapter singleton |

---

## 4. Codebase Directory Structure

The project implements explicit layer boundaries through the following directory organization:

```text
ju-forum/
├── prisma/
│   └── schema.prisma             # Prisma schema & relation definitions
│
├── src/
│   ├── actions/                  # 1. PRESENTATION (Controllers)
│   │   ├── announcement.actions.ts
│   │   ├── auth.actions.ts
│   │   ├── post.actions.ts
│   │   ├── subforum.actions.ts
│   │   └── vote.actions.ts
│   │
│   ├── app/                      # 1. PRESENTATION (Routes & Layouts)
│   │   ├── announcement/         # Campus announcement views
│   │   ├── (auth)/               # Authentication route group
│   │   │   ├── login/            # User login route
│   │   │   ├── signup/           # Account registration route
│   │   │   └── verify-otp/       # Email OTP verification route
│   │   ├── post/                 # Post creation & details
│   │   ├── profile/              # User profile view
│   │   ├── subforum/             # Subforum browsing & creation
│   │   ├── globals.css           # Global Tailwind CSS styling
│   │   ├── layout.tsx            # Root HTML layout
│   │   └── page.tsx              # Authenticated home dashboard
│   │
│   ├── components/               # 1. PRESENTATION (Reusable UI)
│   │   ├── announcement/         # Announcement UI components
│   │   ├── auth/                 # Auth & OTP forms
│   │   ├── layout/               # Page shells & navigation
│   │   ├── post/                 # Post forms & voting buttons
│   │   ├── profile/              # Profile cards & user details
│   │   └── subforum/             # Subforum form controls
│   │
│   ├── services/                 # 2. BUSINESS LOGIC LAYER (Domain Rules)
│   │   ├── announcement.service.ts
│   │   ├── auth.service.ts
│   │   ├── post.service.ts
│   │   ├── profile.service.ts
│   │   ├── subforum.service.ts
│   │   └── vote.service.ts
│   │
│   ├── repositories/             # 3. DATA ACCESS LAYER (Prisma Queries)
│   │   ├── announcement.repository.ts
│   │   ├── post.repository.ts
│   │   ├── profile.repository.ts
│   │   ├── subforum.repository.ts
│   │   ├── user.repository.ts
│   │   └── vote.repository.ts
│   │
│   ├── lib/                      # Infrastructure & Core Singletons
│   │   ├── mailer.ts             # Nodemailer SMTP transport
│   │   ├── prisma.ts             # Prisma Client singleton with PG adapter
│   │   └── session.ts            # HMAC SHA-256 signed session cookie manager
│   │
│   └── types/                    # Shared Domain Contracts & Types
│       ├── auth.ts               # User roles, safe user projections, auth actions
│       └── result.ts             # Standard ActionResult<T> response envelope
│
├── package.json
└── tsconfig.json
```

---

## 5. Architectural Invariants and Rules

1. **No DAL in Presentation:** Components and Server Actions in `src/app/`, `src/components/`, or `src/actions/` must never import from `src/repositories/` or `src/lib/prisma.ts`.
2. **Encapsulated Domain Errors:** Services must catch domain/validation failures and return a typed `ActionResult<T>`:
   ```typescript
   export type ActionResult<T = undefined> =
     | { success: true; data?: T; message?: string }
     | { success?: false; message: string };
   ```
3. **Stateless Authentication:** User sessions are maintained via secure, HTTP-only, HMAC SHA-256 signed cookies parsed by `src/lib/session.ts`.
4. **Single Database Gateway:** Database queries are executed strictly through repository functions utilizing the singleton Prisma Client instance.
