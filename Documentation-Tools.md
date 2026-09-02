# TypeScript Documentation Tools

This document outlines the evaluation of automated documentation tools for the **JU Forum** project, details the rationale for selecting **TypeDoc**, and defines the **TSDoc** commenting standard to be followed across the codebase.

---

## Contents

- [1. Overview](#1-overview)
- [2. Evaluated Documentation Tools](#2-evaluated-documentation-tools)
  - [2.1 TypeDoc (Selected Tool)](#21-typedoc-selected-tool)
  - [2.2 JSDoc (Alternative Evaluated)](#22-jsdoc-alternative-evaluated)
- [3. Comparison: TypeDoc vs. JSDoc](#3-comparison-typedoc-vs-jsdoc)
- [4. Decision Rationale](#4-decision-rationale)
- [5. Project Documentation Standard: TSDoc](#5-project-documentation-standard-tsdoc)
  - [5.1 Tag Specifications](#51-tag-specifications)
  - [5.2 Code Examples](#52-code-examples)
- [6. Generating Documentation](#6-generating-documentation)
- [7. Documentation Rules for Contributors](#7-documentation-rules-for-contributors)

---

## 1. Overview

Before starting development on **JU Forum**, we evaluated documentation tooling options to establish how API references, domain services, repositories, and UI components would be documented and published.

The goal was to choose a tool that integrates natively with TypeScript, eliminates duplicate type maintenance in comments, and automates structured documentation generation.

---

## 2. Evaluated Documentation Tools

### 2.1 TypeDoc (Selected Tool)

**TypeDoc** is a documentation generator built specifically for TypeScript projects.

- **How it works:** TypeDoc runs the TypeScript compiler, analyzes the Abstract Syntax Tree (AST), and extracts exact types, interfaces, union types, and generics directly from source code. It pairs this type information with inline TSDoc comments (`/** ... */`) to produce structured HTML/Markdown documentation.
- **Key Characteristics:**
  - Understands TypeScript-specific constructs (generics, type aliases, union types, interfaces).
  - Requires no manual type annotations in comment tags.
  - Automatically stays in sync with code refactors and signature updates.

### 2.2 JSDoc (Alternative Evaluated)

**JSDoc** is the long-standing documentation standard originally built for JavaScript.

- **How it works:** JSDoc parses structured comments and relies on developers manually annotating data types inside curly braces (e.g., `@param {string} email`, `@returns {Promise<User>}`).
- **Key Characteristics:**
  - Requires duplicate typing: types must be written once in TypeScript code and again inside comment blocks.
  - Higher risk of documentation drifting out of sync when function signatures change.
  - Limited native support for advanced TypeScript features like complex generics or conditional types.

---

## 3. Comparison: TypeDoc vs. JSDoc

| Evaluation Criteria | TypeDoc (Selected) | JSDoc (Alternative) |
|---|---|---|
| **Target Ecosystem** | TypeScript (`.ts`, `.tsx`) | JavaScript (`.js`) / Mixed |
| **Type Source** | Extracted automatically from TypeScript AST | Manually written in comment tags (`{type}`) |
| **Type Redundancy** | Zero redundancy (compiler-driven) | High (types duplicated in comments) |
| **Generics Support** | Native support via `@typeParam` and inference | Limited / verbose syntax |
| **Maintenance Effort** | Low (updates automatically with type changes) | High (comments must be updated manually) |
| **Accuracy** | 100% type-accurate at build time | Prone to human error and comment drift |

---

## 4. Decision Rationale

Based on the evaluation, **TypeDoc** was selected as the sole documentation tool for JU Forum.

Since JU Forum is built entirely in strict TypeScript, using JSDoc would introduce unnecessary boilerplate and maintenance overhead. TypeDoc provides compiler-verified accuracy and allows developers to write clean **TSDoc** comments focused exclusively on behavioral descriptions, constraints, and error scenarios.

---

## 5. Project Documentation Standard: TSDoc

All TypeScript files in JU Forum must use the **TSDoc** standard for inline documentation.

### 5.1 Tag Specifications

Do **not** include type declarations in TSDoc tags. Types are handled natively by TypeScript.

| Tag | Purpose | Syntax |
|---|---|---|
| `@param` | Describes a function parameter | `@param paramName - Description` |
| `@returns` | Explains the return value or result object | `@returns Description of return payload` |
| `@throws` | Documents conditions under which an error is thrown | `@throws Description of error conditions` |
| `@typeParam` | Explains a generic type parameter | `@typeParam T - Description of generic type` |

---

### 5.2 Code Examples

#### 1. Repository Function (Data Access Layer)
```typescript
/**
 * Retrieves a single record by its unique identifier.
 *
 * @param id - The unique record identifier.
 * @returns The matching entity record, or `null` if not found.
 * @throws If the database query fails.
 */
export const findById = (id: string) =>
  prisma.item.findUnique({ where: { id } });
```

#### 2. Service Function (Business Logic Layer)
```typescript
/**
 * Validates and processes a new submission.
 *
 * @param input - The payload containing item details and creator ID.
 * @returns An ActionResult containing the created record ID on success, or a validation error message.
 * @throws If an unrecoverable database or infrastructure error occurs.
 */
export async function createItem(input: {
  title: string;
  content: string;
  authorId: string;
}): Promise<ActionResult<{ id: string }>> {
  // Business logic implementation
}
```

#### 3. Server Action (Presentation Layer)
```typescript
/**
 * Server Action that handles form submission for user registration.
 *
 * @param _ - The previous form state supplied by React useActionState (unused).
 * @param formData - The incoming form submission data.
 * @returns The action result if validation fails.
 * @throws A redirect exception upon successful registration.
 */
export async function registerAction(_: unknown, formData: FormData) {
  // Action implementation
}
```

#### 4. Generic Type Definition
```typescript
/**
 * Standard serializable response envelope returned by services and actions.
 *
 * @typeParam T - The optional success payload data type.
 */
export type ActionResult<T = undefined> =
  | { success: true; data?: T; message?: string }
  | { success?: false; message: string };
```

#### 5. React Component
```typescript
/**
 * Renders an input form with validation feedback and submission pending state.
 *
 * @param props - Component properties including the action handler and submit label.
 * @returns The rendered form element.
 */
export function FormContainer({ action, label }: FormContainerProps) {
  // Component implementation
}
```

---

## 6. Generating Documentation

To build the static HTML documentation site locally, run:

```bash
pnpm docs
```

TypeDoc will parse all TypeScript files in `src/`, extract the TSDoc comments, and output the generated documentation website to `./docs`.

---

## 7. Documentation Rules for Contributors

1. **Document All Exported Symbols:** Every exported function, service, repository query, Server Action, type alias, and reusable React component must have a TSDoc block.
2. **No Curly-Brace Types:** Never use JSDoc-style type tags (e.g. `@param {string} name`). Write `@param name - description` instead.
3. **Describe Intent & Edge Cases:** Focus on what the function accomplishes, input preconditions, and unexpected side effects rather than restating the code.
4. **Document Exceptions & Results:** Always specify when a function throws (`@throws`) or returns a failure envelope (`@returns`).
5. **Keep Comments Synchronized:** When updating a function signature or logic, update its TSDoc comment in the same commit.