# Agent Guidelines Template

## Context Window Management

> **IMPORTANT**: Monitor context window usage. If the conversation approaches the context limit, prefer compacting/cleaning up the history before continuing.

---

## Project Overview (to customize per repo)

- **Name**: _update per project_
- **Framework**: _React / Vue 3 / Nuxt / Svelte / other_
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS v4 (recommended)
- **Backend**: _HTTP API, GraphQL API or other backend — project-specific_
- **Architecture**: _Monolith / BFF / microservices / etc. — document here_

Update this section in each project to reflect the real tech stack and architecture.

---

## Essential Code Rules

These rules apply to ALL code. Non‑negotiable unless explicitly overridden in a project.

### TypeScript

- Strict mode enabled, no `any`
- Prefer `unknown` + type guards over `any` when needed
- `type` for plain data shapes
- `interface` only when extension/implementation is required
- Use `Readonly<>` (or `readonly` properties) for component props and configuration objects

### Zod

- Import as `import { z } from "zod"` or `zod/v3` depending on project setup
- Prefer `safeParse()` over `parse()` to avoid unhandled exceptions
- Centralize API schemas in a single module (for example `lib/schemas/api.ts`)
- Always export:
  - The schema: `export const userSchema = z.object({ ... })`
  - The inferred type: `export type User = z.infer<typeof userSchema>`
- Never use `z.any()` for production code — use explicit shapes or unions

### Styling (Tailwind)

- Prefer Tailwind CSS v4 utilities for layout and visual styling
- Use a `cn()` helper for conditional class names (instead of template literals with many conditions)
- Keep reusable visual patterns in components or utilities instead of duplicating long className strings

### Naming

- Files: kebab-case (`edit-employee-dialog.ts`, `user-profile-card.vue`)
- Components: PascalCase (`EditEmployeeDialog`, `UserProfileCard`)
- Functions and variables: camelCase (`fetchUser`, `userId`)
- Types and interfaces: PascalCase (`User`, `UserPayload`, `ApiError`)
- Keep names descriptive and domain-oriented (avoid `data1`, `result2`, etc.)

### Accessibility (a11y)

- Follow WCAG 2.2 Level AA guidelines
- Every interactive element MUST have an accessible name
  - Icon-only buttons must have `aria-label`
  - Inputs/selects/textareas must have associated labels (or `aria-label` / `aria-labelledby`)
  - Links must have meaningful text (avoid "click here" / "ver más")
- Never use `div`/`span` as interactive elements without proper role + keyboard handling
- Focus states must be visible on all interactive elements
- Avoid `tabindex` > 0
- Prefer semantic HTML elements (`<button>`, `<a>`, `<main>`, `<nav>`, `<header>`, `<footer>`, `<section>`, `<ul>`, `<ol>`, `<li>`) over generic containers with ARIA roles
- Forms:
  - Mark required fields with `aria-required="true"`
  - Use `aria-invalid="true"` and `aria-describedby` for error messages
  - Announce errors using `role="alert"` or `aria-live`
- Dynamic content:
  - Use `aria-live` regions for async updates (loading states, toasts, search results)
  - Critical updates should use `aria-live="assertive"` or `role="alert"`

---

## Testing

Every new feature MUST include at least basic test planning. When adding or changing behavior, plan tests from the start, not at the end.

- **Test tiers (recommended)**:
  - Unit tests for pure functions and utilities
  - Unit tests for Zod schemas (valid and invalid cases)
  - Component tests for UI behavior (in React, Vue, Nuxt, etc.)
  - Accessibility tests (where possible) using testing-library queries:
    - Prefer `getByRole`, `getByLabelText`, `getByText` with semantic roles
    - If the query is hard to write, the component may have an a11y problem
- Place tests near the code:
  - Either in `__tests__/` directories
  - Or in `*.test.ts` / `*.spec.ts` files colocated with the implementation
- Use `vitest`, `jest` or the project’s preferred test runner; keep tests fast and deterministic.

Before major changes are merged, run:

- `pnpm test` (or equivalent) for automated tests
- `pnpm lint` for static analysis and style
- `pnpm build` (or framework-specific build) to catch integration issues

---

## Import Conventions

Adapt this section per project, but as a starting point:

- Prefer path aliases (for example `@/`) instead of deep relative imports (`../../../`)
- Keep a consistent order:
  - Standard library / framework imports
  - External libraries
  - Internal modules (using aliases)
  - Icons or assets
- Use `import type { ... }` for type-only imports in TypeScript

---

## Git Workflow (to adapt per team)

- Keep commits focused and meaningful
- Do not commit `.env` or secrets
- Prefer running tests and lint before committing
- Follow your team’s convention for commit messages (e.g. Conventional Commits)

---

## Project-Specific Skills and Subagents

- Define project-specific skills (for conventions, auth, API, architecture, accessibility) in a `skills` or `.agents` directory, and reference them here.
- Define subagents (for example `api-integrator`, `ui-builder`, `reviewer`) in `.opencode/agents/` and keep them framework‑agnostic where possible so they can be reused across projects.
