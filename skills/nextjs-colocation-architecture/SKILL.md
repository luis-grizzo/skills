---
name: nextjs-colocation-architecture
license: MIT
description: >-
  Organize, build, refactor, or document fullstack React and Next.js App Router
  projects with src-level app and shared folders, feature Route Groups,
  private folders, services, repositories, guards, colocated tests, and naming
  conventions. Activate for structural changes or architecture guides.
---

# Next.js Colocation Architecture

Apply to fullstack React and Next.js App Router projects. Place `app/` and
shared folders in `src/`; do not introduce a separate `shared/` folder.

## Feature Structure
- Group related pages in `src/app/(feature)/`; Route Groups do not change URLs.
- Create private or shared folders only when their first real file is needed;
  never create empty folders or preventive boilerplate. The tree is illustrative.
- Use `_components/` for UI and `_actions/` for Server Actions orchestrating
  Zod validation, guards, repository/service calls, and `revalidatePath`.
- Use `_repositories/` for ORM/database reads and writes. Export only async
  functions; do not use classes.
- Use `_services/` for external HTTP API calls and complex orchestration shared
  by Server Actions and API Routes.
- Never fetch internal `/api/...` routes from server code; call the service or repository directly.
- Add `import 'server-only'` as the first line of implementation modules in
  private or shared repositories, guards, and services, including those without
  secrets. Exclude tests and type-only files from this import requirement.
- Use `_schemas/` for Zod schemas and `z.infer` types; `_guards/` for server
  access checks; `_types/` for interfaces/types; `_enums/` for enums/constants;
  and `_hooks/` for feature-exclusive client hooks.
- Put simple hooks in `use-something.ts`. Put hooks with Context/Provider in
  `something-context/` with `something-provider.tsx`, `use-something.ts`, and
  `index.ts`. Apply the same structure to shared `hooks/`.
- Keep Next.js entry files in route segments; focus pages and layouts on parameters, server access checks, and component composition.
- Avoid `layout.tsx` at a Route Group root unless all routes in the group share
  exactly the same visual layout. Avoid separate root layouts between groups:
  navigation between different root layouts causes a full page load.

```text
project-root/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── (commerce)/
│   │   │   ├── _services/payment.service.ts
│   │   │   ├── _hooks/cart-context/
│   │   │   │   ├── cart-provider.tsx
│   │   │   │   ├── use-cart.ts
│   │   │   │   └── index.ts
│   │   │   ├── orders/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── _components/order-summary.tsx
│   │   │   │   └── _repositories/
│   │   │   │       ├── order.repository.ts
│   │   │   │       └── order.repository.test.ts
│   │   │   ├── checkout/page.tsx
│   │   │   └── api/payments/route.ts
│   │   └── (account)/profile/page.tsx
│   ├── components/submit-button.tsx
│   └── lib/database.ts
└── tests/
    ├── e2e/orders.spec.ts
    └── setup.ts
```

## Scope Hierarchy and Dependencies
- Start each artifact in the smallest scope containing its consumers; promote
  only for actual reuse, to their nearest common ancestor:
  1. Route or nested segment: `src/app/(feature)/<route>/_<folder>/`, including
     code shared by that segment's layout, page, or descendant routes.
  2. Feature: `src/app/(feature)/_<folder>/` when the common ancestor of its
     consumers is the Route Group, including its pages and API Routes.
  3. Global: `src/<folder>/` when used by 2+ distinct features.
- Keep code exclusive to `src/app/layout.tsx` in `src/app/_<folder>/`.
- Global folders under `src/` are `components/`, `actions/`, `repositories/`,
  `services/`, `schemas/`, `guards/`, `types/`, `enums/`, and `hooks/`. On
  promotion, update imports and remove private dependencies.
- Reserve `src/lib/` for instantiating and exporting infrastructure or
  third-party clients/singletons (database/ORM, auth, payment, email, storage).
  Never place business rules or queries there.
- A wider scope must never import from a narrower scope: shared `src/*` modules
  must not import `src/app/**/_*`, nor may ancestor-private modules import
  descendant-private modules. Never import another feature's private modules.
- Put feature-exclusive API Routes in `src/app/(feature)/api/.../route.ts`;
  import services from their nearest common ancestor.

## Server and Client Guards
- Put server guards in private `_guards/` or `src/guards/` as `*.guard.ts`.
  Check access in pages, layouts, actions, and API Routes as appropriate; use
  `redirect()` or authorization errors and return suitable HTTP errors for APIs.
- Put visual JSX wrappers such as `role-guard.tsx` in `_components/` or
  `src/components/`. They control presentation, not server-side authorization.
- Never import server guards or server-only dependencies into client components;
  keep `next/headers` out of client bundles.

## Tests and Naming
- Colocate unit and component tests as `*.test.ts` or `*.test.tsx` beside the
  tested file. Put E2E specs in root `tests/e2e/*.spec.ts` and global setup in
  `tests/setup.ts`. Configure the runner for `server-only` imports if needed.
- Use `UPPER_SNAKE_CASE` only for immutable config/domain constants such as
  `MAX_UPLOAD_SIZE` and enum members/keys.
- Use `PascalCase` for React components, types, interfaces, and enum names:
  `enum PaymentStatus { PENDING = 'PENDING' }`.
- Use `camelCase` for variables, functions, hooks (`useCamelCase`), and Zod
  schemas ending in `Schema`, such as `createOrderSchema`.
- Use `kebab-case` for filenames; add semantic suffixes to non-component modules
  except hooks and entry files, e.g. `order.repository.ts`, `create-order.action.ts`,
  `payment.service.ts`, `order.schema.ts`, and `auth.guard.ts`.
- Preserve `index.ts`, Next.js entry filenames, and the test filename conventions above.

## Operating Modes
### Mode 1 — Build and refactor (automatic)
- Apply these rules whenever creating, moving, or refactoring project code.
- Enforce scope, promotion, dependency boundaries, guard separation, and names.

### Mode 2 — Generate a repository guide (on request)
Activate on “gerar documentação de arquitetura”, “inicializar guia do projeto”, or equivalent requests. Do not update a guide otherwise.

- Create or update `.github/copilot-instructions.md` or root `ARCHITECTURE.md`
  according to the project's preference. If none exists, use the former when
  `.github/` exists; otherwise use `ARCHITECTURE.md`.
- Include the root folder tree and a practical summary of these rules.
