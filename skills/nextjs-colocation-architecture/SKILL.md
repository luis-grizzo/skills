---
name: nextjs-colocation-architecture
license: MIT
description: >-
  Organize, build, refactor, or document fullstack React and Next.js App Router
  projects with app and shared folders in either src/ or the project root,
  flexible Route Groups, private folders, services, repositories, guards,
  colocated tests, and naming conventions. Activate for structural changes or
  architecture guides. Do not activate for isolated styling or routine UI changes
  that do not affect project structure.
---

# Next.js Colocation Architecture

Apply to fullstack React and Next.js App Router projects. Place `app/` and
shared source folders in the project's existing source root: `src/` when the
app already lives there, or the project root when it does not. For new
projects, either layout is valid; choose one and use it consistently. Do not
move an existing app just to change layouts or introduce a separate `shared/`
folder.

In the rules below, `<source-root>` means `src/` or the project root, whichever
contains `app/`.

## Operating Workflow
Before changing a project:
- Inspect the existing source root, App Router structure, import aliases,
  architecture instructions, and test conventions.
- Preserve existing layouts and source-root choices unless the task explicitly
  requires a migration or refactor.
- Prefer existing project conventions when they do not conflict with these
  rules; surface conflicts instead of silently replacing them.

When producing a proposal or implementation:
- Determine the smallest scope that contains every current consumer.
- Create private and shared folders only when a real file needs to be added.
- Update imports and remove private dependencies when promoting shared code.
- Separate server authorization, persistence, external services, and visual
  presentation.
- Preserve Next.js entry filenames and existing public route URLs.
- Validate the scope boundaries, names, imports, and test placement for the
  affected files.

Before completing the task, report the files or folders created or moved,
scope decisions, dependencies updated, and any architectural discrepancy left
for the user. Keep the implementation summary concise.

## Route and Feature Structure
- Use Route Groups to organize routes by feature, access level, or another
  meaningful shared concern. Nest groups as needed; they do not change URLs.
  Avoid groups whose routes resolve to the same URL.
- A group such as `(private)` is organizational, not an authorization boundary;
  enforce access on the server at the appropriate entry points.
- Create private or shared folders only when their first real file is needed;
  never create empty folders or preventive boilerplate.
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
  `_utils/` for small, general-purpose utility functions specific to the
  current scope; and `_hooks/` for feature-exclusive client hooks.
- Keep a simple custom hook in a single `use-something.ts` file directly in
  `_hooks/` or `hooks/`. Put hooks with Context/Provider in
  `something-context/` with `something-provider.tsx`, `use-something.ts`, and
  `index.ts`. Apply the same structure to shared `hooks/`.
- Keep Next.js entry files in route segments; focus pages and layouts on parameters, server access checks, and component composition.
- Avoid `layout.tsx` at a Route Group root unless all routes in the group share
  exactly the same visual layout. Avoid separate root layouts between groups:
  navigation between different root layouts causes a full page load.

The tree is illustrative and shows the `src/` layout; for a root-level app,
omit `src/` and keep its contents at the project root.

```text
project-root/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── (public)/login/page.tsx
│   │   └── (private)/
│   │       ├── _guards/auth.ts
│   │       ├── (commerce)/
│   │       │   ├── _services/payment.ts
│   │       │   ├── _hooks/
│   │       │   │   ├── use-cart-total.ts
│   │       │   │   └── cart-context/
│   │       │   │       ├── cart-provider.tsx
│   │       │   │       ├── use-cart.ts
│   │       │   │       └── index.ts
│   │       │   ├── orders/
│   │       │   │   ├── page.tsx
│   │       │   │   ├── _components/order-summary.tsx
│   │       │   │   └── _repositories/
│   │       │   │       ├── order.ts
│   │       │   │       └── order.test.ts
│   │       │   ├── checkout/page.tsx
│   │       │   └── api/payments/route.ts
│   │       └── (account)/profile/page.tsx
│   ├── components/submit-button.tsx
│   └── lib/database.ts
└── tests/
    ├── e2e/orders.spec.ts
    └── setup.ts
```

## Scope Hierarchy and Dependencies
- Start each artifact in the smallest scope containing its consumers; promote
  only for actual reuse, to their nearest common ancestor. Depending on the
  nesting, that scope may be:
  - Route or nested segment:
    `<source-root>/app/.../<route>/_<folder>/`, including code shared by that
    segment's layout, page, or descendant routes.
  - Route Group: `<source-root>/app/.../(group)/_<folder>/` when the group is
    the common ancestor of its consumers, including nested groups and API Routes.
  - App: `<source-root>/app/_<folder>/` when `app/` is the common ancestor, or
    when code is exclusive to `<source-root>/app/layout.tsx`.
  - Global: `<source-root>/<folder>/` when consumers span `app/` and other
    source scopes, or otherwise share the source root as their nearest common
    ancestor.
- Global folders under `<source-root>/` are `components/`, `actions/`,
  `repositories/`, `services/`, `schemas/`, `guards/`, `types/`, `enums/`,
  `utils/`, and `hooks/`. On promotion, update imports and remove private
  dependencies.
- Reserve `<source-root>/lib/` for instantiating and exporting infrastructure or
  third-party clients/singletons (database/ORM, auth, payment, email, storage).
  Never place business rules or queries there.
- A wider scope must never import from a narrower scope: shared
  `<source-root>/*` modules must not import `<source-root>/app/**/_*`, nor may
  ancestor-private modules import descendant-private modules. Do not import
  private modules from a sibling group or segment; promote shared code to the
  nearest common ancestor.
- Place API Routes in the appropriate group, e.g.
  `<source-root>/app/.../(feature)/api/.../route.ts`; import services from their
  nearest common ancestor.

## Server and Client Guards
- Put server guards in private `_guards/` or `<source-root>/guards/`. Use a
  `.guard.ts` suffix when it adds useful context or distinguishes the file from
  another module with the same base name.
  Check access in pages, layouts, actions, and API Routes as appropriate; use
  `redirect()` or authorization errors and return suitable HTTP errors for APIs.
- Put visual JSX wrappers such as `role-guard.tsx` in `_components/` or
  `<source-root>/components/`. They control presentation, not server-side
  authorization.
- Never import server guards or server-only dependencies into client components;
  keep `next/headers` out of client bundles.

## Contracts and Documentation
- Document behavior that callers cannot infer from a function's signature or
  implementation, especially preconditions, meaningful errors, side effects,
  and invariants.
- Use JSDoc for exported or shared functions when it helps consumers understand
  the contract, including through IDE hover. Avoid comments that merely repeat
  function names or declared types.
- Prefer types and tests to express contracts where possible. Add comments to
  internal code only when they clarify non-obvious behavior or a rationale or
  invariant that should be preserved.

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
- Use `kebab-case` for filenames. Omit a semantic suffix when the containing
  folder already identifies the module category, such as `payment.ts` in
  `_services/`, `waitlist.ts` in `_schemas/`, or `format-birth-date.ts` in
  `_utils/`. Add suffixes such as `.service.ts`, `.schema.ts`, `.repository.ts`,
  `.action.ts`, or `.guard.ts` when they add useful context or distinguish
  modules with the same base name, especially in folders that contain different
  kinds of modules. Hooks and Next.js entry files follow their specific naming
  conventions.
- Preserve `index.ts`, Next.js entry filenames, and the test filename conventions above.

## Operating Modes
### Mode 1 — Build and refactor (automatic)
Use this mode for implementation or refactoring tasks that change project code
or structure.
- Apply these rules whenever creating, moving, or refactoring project code.
- Enforce scope, promotion, dependency boundaries, guard separation, and names.
- When a task changes project structure or establishes architectural
  decisions, check whether the project has `.github/copilot-instructions.md`
  or a root `ARCHITECTURE.md`. Respect the project's preference; if neither
  exists, use the former when `.github/` exists, otherwise create
  `ARCHITECTURE.md`.
- During routine build/refactor tasks, leave an existing marked section
  unchanged. Update architecture documentation only when explicitly asked to
  generate or refresh the guide.
- Preserve all content outside the marked section. If existing guidance
  conflicts with these rules, surface the discrepancy instead of silently
  replacing it.

### Mode 2 — Generate or refresh the repository guide (explicit)
Use this mode only when the user explicitly requests an architecture guide,
initialization, or refresh.
- Create or update `.github/copilot-instructions.md` or root `ARCHITECTURE.md`
  according to the project's preference. If neither exists, use the former
  when `.github/` exists; otherwise use `ARCHITECTURE.md`.
- Include a concise root folder tree and a practical summary of these rules
  inside markers:

  ```md
  <!-- BEGIN: nextjs-colocation-architecture -->
  <!-- END: nextjs-colocation-architecture -->
  ```
- If the marked section is absent, append it without changing existing
  instructions.
- Create or update only the content inside this skill's marked section.
