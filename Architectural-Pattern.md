# Architecture Specification

**Project Title:** JU Forum

**Selected Architecture:** Traditional 3-Layered Architecture (UI, BLL, DAL)

**Tech Stack:** Next.js, TypeScript, Prisma ORM, PostgreSQL

---

## 1. Executive Summary & Context

This document outlines the architectural specification for the **JU Forum** application. The project requires a clean separation of concerns to enable parallel development across team members with varying experience levels..

We have selected a **3-Layered Architecture**. This pattern provides clear boundary separation, and direct alignment with modern full-stack web environments.

---

## 2. Framework-Independent 3-Layered Pattern

The 3-Layered Architecture organizes a software system into three distinct horizontal tiers. Each tier has a single, strictly defined responsibility within the system lifecycle.

```mermaid
graph TD
    A[Presentation Layer<br><i>User Interface, Input, Display</i>] --> B[Business Logic Layer<br><i>Domain Rules, Validations, Orchestration</i>]
    B --> C[Data Access Layer<br><i>Data Persistence, Storage, Retrieval</i>]

```

### 2.1 Layer Responsibilities

1. **Presentation Layer (UI):**
Responsible strictly for capturing user interaction, formatting data for presentation, and delivering display output. It possesses zero knowledge of underlying database schemas or business processing rules.
2. **Business Logic Layer (BLL):**
The core engine of the system. Enforces domain invariants, input constraints, calculations, authorization, and workflow rules. It acts as the mediator between user intent (Presentation) and persistent storage (DAL).
3. **Data Access Layer (DAL):**
Handles raw read and write operations against the system's storage mechanism (databases, memory stores, or external file systems). It executes data mutations and returns structured data models back to the BLL.

### 2.2 Data Flow & Dependency Rules

> **Strict Top-Down Dependency Constraint:**
> Dependencies flow in a single direction:
> $$\text{Presentation Layer} \longrightarrow \text{Business Logic Layer} \longrightarrow \text{Data Access Layer}$$
> 
> 

* The **Presentation Layer** depends on functions exposed by the **BLL**.
* The **BLL** depends on persistence operations exposed by the **DAL**.
* Lower layers (DAL) have **zero knowledge** of upper layers (BLL or UI) and do not contain HTTP concepts, UI state, or request structures.

---

## 3. Mapping 3-Layered Architecture to Next.js & Prisma

While the 3-Layered pattern is framework-agnostic, we map its layers directly into the Next.js and Prisma environment:

| Architectural Layer | Next.js / Prisma Implementation Unit | Responsibility |
| --- | --- | --- |
| **Presentation Layer** | React Server Components, Client Views, Forms | Captures form data, renders UI layouts |
| **Business Logic Layer** | Next.js Server Actions, Domain Service Functions | Validates input, calculates rules, checks auth |
| **Data Access Layer** | Prisma Client Queries, ORM Repositories | Executes SQL operations via Prisma |

---

## 4. Example Folder Layout

The project structure enforces explicit boundary separation at the root directory level:

```text
ju-forum/
├── prisma/
│   └── schema.prisma         # Database schema definition
├── src/
│   ├── app/                  # 1. PRESENTATION LAYER
│   │   ├── (auth)/           # Authentication route group
│   │   ├── threads/          # Forum thread views
│   │   ├── layout.tsx        # Base UI layout
│   │   └── page.tsx          # Homepage view
│   ├── components/           # Reusable UI components (buttons, cards)
│   │
│   ├── bll/                  # 2. BUSINESS LOGIC LAYER
│   │   ├── thread.service.ts # Thread validation, moderation, upvote rules
│   │   ├── user.service.ts   # User reputation calculations, profile logic
│   │   └── auth.service.ts   # Auth authorization and permission checks
│   │
│   └── dal/                  # 3. DATA ACCESS LAYER
│       ├── thread.dal.ts     # Direct Prisma queries for posts & comments
│       ├── user.dal.ts       # Direct Prisma queries for user records
│       └── db.ts             # Prisma client singleton instance
└── package.json

```

### Folder Structural Rules:

* Files inside `src/app/` (Presentation) can only import modules from `src/bll/` or `src/components/`. They must **never** import directly from `src/dal/`.
* Files inside `src/bll/` (Business Logic) handle domain validation and orchestration, importing data operations strictly from `src/dal/`.
* Files inside `src/dal/` (Data Access) contain pure database queries and have zero imports from `src/app/` or `src/bll/`.
