# JU Forum TypeScript Coding Standard

This document defines the official **TypeScript Coding Standard** for the **JU Forum** project. It outlines coding conventions, naming guidelines, formatting rules, type safety practices, and development standards to ensure code consistency, readability, and maintainability across the team.

---

## Table of Contents

- [Introduction](#introduction)
- [1. Naming Conventions](#1-naming-conventions)
  - [1.1 Variables and Functions](#11-variables-and-functions)
  - [1.2 Constants](#12-constants)
  - [1.3 Types, Interfaces, and Enums](#13-types-interfaces-and-enums)
  - [1.4 Boolean Variables](#14-boolean-variables)
  - [1.5 File and Directory Names](#15-file-and-directory-names)
- [2. Type Safety](#2-type-safety)
  - [2.1 Explicit Typing and Prohibiting `any`](#21-explicit-typing-and-prohibiting-any)
- [3. Variable Declarations](#3-variable-declarations)
- [4. Layout and Formatting Conventions](#4-layout-and-formatting-conventions)
  - [4.1 Indentation](#41-indentation)
  - [4.2 Line Length](#42-line-length)
  - [4.3 Semicolons](#43-semicolons)
  - [4.4 Braces](#44-braces)
  - [4.5 Spacing](#45-spacing)
  - [4.6 Blank Lines](#46-blank-lines)
  - [4.7 Quotes and Template Literals](#47-quotes-and-template-literals)
- [5. Comments and Documentation](#5-comments-and-documentation)
  - [5.1 Single-line Comments](#51-single-line-comments)
  - [5.2 Multi-line Comments](#52-multi-line-comments)
  - [5.3 TSDoc Comments](#53-tsdoc-comments)
- [6. Function Design](#6-function-design)
  - [6.1 Small and Focused Functions](#61-small-and-focused-functions)
  - [6.2 Arrow Functions for Callbacks](#62-arrow-functions-for-callbacks)
- [7. Error Handling](#7-error-handling)
- [8. Equality](#8-equality)
- [9. Imports and Module Management](#9-imports-and-module-management)
  - [9.1 Import Organization](#91-import-organization)
  - [9.2 Path Aliases](#92-path-aliases)
- [Standard-to-Reference Mapping](#standard-to-reference-mapping)
- [References](#references)

---

## Introduction

This document provides a unified reference for writing TypeScript code in the JU Forum project. All contributors must follow these rules to ensure that the codebase remains clean, predictable, and easy to maintain. Code formatting and linting rules are enforced via **Biome**.

---

## 1. Naming Conventions

### 1.1 Variables and Functions

Use `camelCase` for all variable and function names. Function names must start with an active verb to clearly indicate the action being performed.

✅ **Do**
```typescript
let userName = "JohnDoe";
let itemCount = 0;

function getUserData(id: string) {
  // function body
}

function calculateTotal(price: number, quantity: number): number {
  return price * quantity;
}
```

❌ **Don't**
```typescript
let UserName = "JohnDoe";       // Starts with uppercase
let item_count = 0;             // Uses snake_case

function get_user_data() {      // Uses snake_case
}

function Data() {               // Missing active verb and uses PascalCase
}
```

### 1.2 Constants

Use `UPPER_SNAKE_CASE` for global, module-level, or application-wide constant values. Use standard `camelCase` for local immutable block variables.

✅ **Do**
```typescript
const MAX_LOGIN_ATTEMPTS = 5;
const DEFAULT_PAGE_SIZE = 20;
const SESSION_COOKIE = "ju_forum_session";
```

❌ **Don't**
```typescript
const maxLoginAttempts = 5;     // Global constant not uppercase
const Max_Limit = 100;          // Mixed casing
```

### 1.3 Types, Interfaces, and Enums

All type aliases, interface names, and enum declarations must use `PascalCase`. Do not prefix interface names with `I`.

✅ **Do**
```typescript
interface UserProfile {
  id: string;
  name: string;
}

type AuthResult = {
  success: boolean;
  message?: string;
};

enum UserRole {
  STUDENT,
  FACULTY,
  STAFF,
}
```

❌ **Don't**
```typescript
interface IUserProfile {}       // Hungarian notation ('I' prefix)
type auth_result = {};          // Uses snake_case
enum userRole {}                // Uses camelCase
```

### 1.4 Boolean Variables

Boolean variables and properties must begin with a descriptive prefix such as `is`, `has`, `should`, or `can` so they read naturally as a true/false condition.

✅ **Do**
```typescript
let isActive = true;
let hasPermission = false;
let shouldRedirect = true;
let canEdit = false;
```

❌ **Don't**
```typescript
let active = true;              // Missing boolean prefix
let permission = false;         // Ambiguous
let flag = true;                // Meaningless name
```

### 1.5 File and Directory Names

Files and directories must follow uniform naming patterns based on their role in the project:
- **React Components:** `PascalCase.tsx`
- **Server Actions:** `[feature].actions.ts`
- **Domain Services:** `[feature].service.ts`
- **Repositories:** `[model].repository.ts`
- **General Utilities / Types:** `camelCase.ts` or `kebab-case.ts`
- **Route Folders:** `kebab-case/`

✅ **Do**
```
src/components/auth/LoginForm.tsx
src/actions/auth.actions.ts
src/services/auth.service.ts
src/repositories/user.repository.ts
src/app/(auth)/verify-otp/page.tsx
```

❌ **Don't**
```
src/components/auth/login_form.tsx       // Components must use PascalCase
src/services/AuthService.ts             // Services must use [feature].service.ts
src/repositories/user_repository.ts     // Avoid snake_case
```

---

## 2. Type Safety

### 2.1 Explicit Typing and Prohibiting `any`

Specify types for function parameters, return values, and complex objects. **The use of `any` is strictly prohibited.** Use `unknown` when handling untrusted data and narrow the type before use.

✅ **Do**
```typescript
function calculateDiscount(price: number, percentage: number): number {
  return price - (price * percentage) / 100;
}

function parseInput(value: unknown): string {
  if (typeof value === "string") {
    return value.trim();
  }
  return "";
}
```

❌ **Don't**
```typescript
function calculateDiscount(price: any, percentage: any): any {
  return price - (price * percentage) / 100;
}

let data: any;                  // Avoid any
```

---

## 3. Variable Declarations

Use `const` by default for all variable declarations. Use `let` only when the variable's value needs to be reassigned. Never use `var`.

✅ **Do**
```typescript
const taxRate = 0.15;           // Immutable value
let attemptCount = 0;           // Will be reassigned
attemptCount++;
```

❌ **Don't**
```typescript
var taxRate = 0.15;             // Function-scoped var
var count = 0;                  // Never use var
```

---

## 4. Layout and Formatting Conventions

### 4.1 Indentation

Use exactly **2 spaces** for indentation. Never use tabs.

✅ **Do**
```typescript
function processItems(items: string[]) {
  if (items.length > 0) {
    console.log("Items found");
  }
}
```

❌ **Don't**
```typescript
function processItems(items: string[]) {
    if (items.length > 0) {
        console.log("4 spaces used");
    }
}
```

### 4.2 Line Length

Limit lines to a maximum of **100 characters**. Break long statements or argument lists across multiple lines at logical points.

✅ **Do**
```typescript
const userRecord = await findUserRecord(
  userId,
  includeProfile,
  includePermissions
);
```

❌ **Don't**
```typescript
const userRecord = await findUserRecord(userId, includeProfile, includePermissions, additionalFilterOptions);
```

### 4.3 Semicolons

Always end statements with semicolons. This prevents Automatic Semicolon Insertion (ASI) issues.

✅ **Do**
```typescript
const total = 100;

function reset(): void {
  // body
}
```

❌ **Don't**
```typescript
const total = 100              // Missing semicolon

function reset(): void {
  // body
}                              // Missing semicolon
```

### 4.4 Braces

Place the opening brace on the same line as the statement. Always use curly braces for code blocks, including single-line statements.

✅ **Do**
```typescript
if (isValid) {
  proceed();
} else {
  halt();
}
```

❌ **Don't**
```typescript
if (isValid)
{
  proceed();
}

if (isValid) proceed();         // Omitted curly braces
```

### 4.5 Spacing

Place spaces around all operators (`+`, `-`, `=`, `===`, `=>`) and after commas in parameter lists and arrays.

✅ **Do**
```typescript
const sum = a + b;

function multiply(x: number, y: number) {
  return x * y;
}
```

❌ **Don't**
```typescript
const sum=a+b;                  // No spaces around operator

function multiply(x:number,y:number){ // Missing spacing after commas
  return x*y;
}
```

### 4.6 Blank Lines

Add a single blank line between function declarations and logical blocks of code. Do not use multiple consecutive blank lines.

✅ **Do**
```typescript
function initialize() {
  // init logic
}

function start() {
  // start logic
}
```

❌ **Don't**
```typescript
function initialize() {
  // init logic
}
function start() {              // Missing blank line between functions
  // start logic
}
```

### 4.7 Quotes and Template Literals

Use **double quotes (`"`)** for standard strings and JSX attributes. Use template literals (backticks) for string interpolation.

✅ **Do**
```typescript
const name = "Alice";
const greeting = `Hello, ${name}!`;
```

❌ **Don't**
```typescript
const name = 'Alice';           // Single quotes
const msg = "Hello, " + name;   // String concatenation instead of template literal
```

---

## 5. Comments and Documentation

### 5.1 Single-line Comments

Use `//` for short notes. Always place a space after `//` and place the comment above the referenced code.

✅ **Do**
```typescript
// Verify that the user exists before proceeding
const user = await findUser(id);
```

❌ **Don't**
```typescript
//Verify user existence        // Missing space after //
const user = await findUser(id); // Inline comment
```

### 5.2 Multi-line Comments

Use `/* ... */` for explanatory paragraphs or non-TSDoc block comments. Align asterisks on each line.

✅ **Do**
```typescript
/*
 * This helper calculates exponential backoff retry delays
 * based on the number of previously failed attempts.
 */
```

### 5.3 TSDoc Comments

Use TSDoc block comments (`/** ... */`) on all exported functions, types, and components. Document parameters, return values, and exceptions using `@param`, `@returns`, and `@throws`. Do not include type annotations inside tags.

✅ **Do**
```typescript
/**
 * Calculates the total cost for an order item.
 *
 * @param unitPrice - Price per item.
 * @param quantity - Number of items ordered.
 * @returns The total calculated price.
 * @throws If quantity is less than one.
 */
function calculateCost(unitPrice: number, quantity: number): number {
  if (quantity < 1) {
    throw new Error("Quantity must be at least 1.");
  }
  return unitPrice * quantity;
}
```

❌ **Don't**
```typescript
/**
 * Calculates cost.
 * @param {number} unitPrice   // Do not include types in TSDoc tags
 */
function calculateCost(unitPrice: number, quantity: number): number {
  return unitPrice * quantity;
}
```

---

## 6. Function Design

### 6.1 Small and Focused Functions

Keep functions small and focused on a single responsibility.

✅ **Do**
```typescript
function formatUserName(user: User): string {
  return `${user.firstName} ${user.lastName}`;
}

function validateEmail(email: string): boolean {
  return email.endsWith("@juniv.edu");
}
```

❌ **Don't**
```typescript
function processUserData(user: User) {
  // Validates, computes tax, saves to DB, sends email, updates logs
  // Doing too many unrelated things in one function!
}
```

### 6.2 Arrow Functions for Callbacks

Use arrow functions for inline callbacks and higher-order array methods.

✅ **Do**
```typescript
const activeUsers = users.filter((user) => user.isActive);
const names = users.map((user) => user.name);
```

❌ **Don't**
```typescript
const activeUsers = users.filter(function (user) {
  return user.isActive;
});
```

---

## 7. Error Handling

Handle or rethrow errors appropriately. Never silently swallow errors in empty catch blocks.

✅ **Do**
```typescript
try {
  const result = await fetchData();
  processResult(result);
} catch (error: unknown) {
  console.error("Failed to fetch data:", error);
  throw error;
}
```

❌ **Don't**
```typescript
try {
  const result = await fetchData();
  processResult(result);
} catch {
  // Silently swallowed error
}
```

---

## 8. Equality

Always use strict equality operators (`===` and `!==`). Never use loose equality operators (`==` and `!=`) to avoid unexpected type coercion.

✅ **Do**
```typescript
if (status === "ACTIVE") {
  // proceed
}

if (count !== 0) {
  // proceed
}
```

❌ **Don't**
```typescript
if (status == "ACTIVE") {       // Loose equality
}

if (count != 0) {               // Loose inequality
}
```

---

## 9. Imports and Module Management

### 9.1 Import Organization

Organize imports into distinct logical groups:
1. External libraries and packages (`react`, `next/navigation`)
2. Internal modules and services (`@/lib/...`, `@/services/...`, `@/components/...`)
3. Type-only imports using `import type { ... }`

✅ **Do**
```typescript
import { useState } from "react";
import { redirect } from "next/navigation";

import { prisma } from "@/lib/prisma";
import { createPost } from "@/services/post.service";

import type { UserProfile } from "@/types/auth";
```

❌ **Don't**
```typescript
import { createPost } from "@/services/post.service";
import { useState } from "react";        // Mixed group order
import { unusedHelper } from "@/lib/utils"; // Unused import
```

### 9.2 Path Aliases

Always use the `@/*` path alias defined in `tsconfig.json` to import modules from `src/`. Avoid deep relative path traversals (`../../`).

✅ **Do**
```typescript
import { prisma } from "@/lib/prisma";
import { findUserById } from "@/repositories/user.repository";
```

❌ **Don't**
```typescript
import { prisma } from "../../../lib/prisma";
```

---

## Standard-to-Reference Mapping

The table below maps each rule in this standard to its primary source reference:

| Standard Item | Primary Reference |
|---|---|
| `camelCase` naming | Microsoft TypeScript Handbook & Google Style Guide |
| `PascalCase` (Types, Interfaces, Enums) | Microsoft TypeScript Handbook |
| `UPPER_SNAKE_CASE` constants | Google TypeScript Style Guide |
| Boolean prefix (`is`, `has`, `should`, `can`) | Google TypeScript Style Guide |
| Layered file naming conventions | JU Forum Architecture Guidelines |
| Explicit typing & No `any` | Microsoft TypeScript Handbook |
| `const` over `let`, never `var` | Airbnb JavaScript Style Guide |
| 2-space indentation | Google Style Guide & Biome Formatter |
| Max 100 character line length | Google Style Guide |
| Mandatory semicolons | Microsoft TypeScript Coding Guidelines |
| Same-line opening braces | Google Style Guide |
| Spaces around operators | Google Style Guide & Biome Formatter |
| Double quotes for strings | Biome Formatter Default |
| Single-line & Multi-line comments | Google Style Guide |
| TSDoc comment blocks | TSDoc Standard & TypeDoc |
| Single responsibility functions | Clean Code Principles |
| Arrow functions for callbacks | Airbnb JavaScript Style Guide |
| Error handling (No silent catch) | Microsoft TypeScript Handbook |
| Strict equality (`===`, `!==`) | JavaScript Standard Style |
| Import organization & Path aliases | Biome Assist & Next.js Guidelines |

---

## References

1. **Microsoft TypeScript Handbook:** https://www.typescriptlang.org/docs/handbook/
2. **Microsoft TypeScript Coding Guidelines:** https://github.com/microsoft/TypeScript/wiki/Coding-guidelines
3. **Google TypeScript Style Guide:** https://google.github.io/styleguide/tsguide.html
4. **Biome Formatter & Linter:** https://biomejs.dev/
5. **TSDoc Documentation Standard:** https://tsdoc.org/
6. **Airbnb JavaScript Style Guide:** https://github.com/airbnb/javascript
