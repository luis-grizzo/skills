---
name: nextjs-colocation-architecture
license: MIT
description: >-
  Organize, build, refactor, or document fullstack React and Next.js App Router
  projects with app in src/ or the project root and shared folders directly
  in that source root or under shared/, context-oriented Route Groups, private
  folders, HTTP clients, services, repositories, guards, colocated tests, and
  naming conventions. Activate for construction, targeted refactoring, or
  architecture guides. For an explicit multi-module or project-wide migration,
  also use nextjs-colocation-migration. Do not activate for isolated styling or
  routine UI changes that do not affect project structure.
---

# Next.js Colocation Architecture

Apply to fullstack React and Next.js App Router projects. Place `app/` in the
project's existing source root: `src/` when the app already lives there, or the
project root when it does not. Place global shared folders either directly in
that source root or together under its `shared/` folder. Both choices are valid
with or without `src/`; prefer `shared/` when there is no `src/` to distinguish
shared code from project configuration. For new projects, choose one layout and
use it consistently. Preserve an existing project's source root and shared
folder convention; do not move files just to change layouts unless explicitly
requested.

In the rules below, `<source-root>` means `src/` or the project root, whichever
contains `app/`, and `<shared-root>` means either `<source-root>` or
`<source-root>/shared`. Keep Next.js entry files in their framework-defined
locations, not inside `shared/` merely because shared code lives there.

## Operating Workflow
Before changing a project:
- Inspect the existing source root, App Router structure, import aliases,
  architecture instructions (including `.github/copilot-instructions.md` and
  root `ARCHITECTURE.md` when present), and test conventions. Apply these rules
  in accordance with existing project conventions; surface conflicts rather
  than silently replacing them.

When producing a proposal or implementation:
- Determine the smallest supported scope that contains every current consumer.
- Update imports and remove private dependencies when promoting shared code.
- Separate server authorization, persistence, external services, and visual
  presentation.
- Validate the scope boundaries, names, imports, and test placement for the
  affected files.

Before completing the task, report the files or folders created or moved,
scope decisions, dependencies updated, and any architectural discrepancy left
for the user. Keep the implementation summary concise.

## Route and Context Structure
- Use Route Groups to express meaningful application contexts, such as public
  and private access. Do not create groups merely to organize features or
  domains; use route segments and colocated folders for route-specific code.
  Nest groups only when each expresses a meaningful context. Route Groups do
  not change URLs; avoid groups whose routes resolve to the same URL.
- A group such as `(private)` is organizational, not an authorization boundary;
  enforce access on the server at the appropriate entry points.
- Create private or shared folders only when their first real file is needed;
  never create empty folders or preventive boilerplate.
- Use `_components/` for UI and `_actions/` for Server Actions orchestrating
  Zod validation, guards, repository/service calls, and `revalidatePath`.
- Use `_repositories/` for ORM/database reads and writes. Export only async
  functions; do not use classes.
- Use a scope-local `_lib/` for infrastructure or third-party clients and
  singletons used only within that private scope. Use `<shared-root>/lib/`
  when their smallest supported scope is global.
- Use `_services/` for server-side external HTTP API calls and complex
  orchestration shared by Server Actions and API Routes.
- Use `_clients/` for HTTP wrappers executed in the browser, whether they call
  internal API Routes or public external APIs. Place them in the smallest scope
  containing their consumers; promote to `clients/` when globally shared.
  `_clients/` means wrappers that are called by browser code. Do not use
  `.client.ts` as a convention for infrastructure or third-party clients:
  those belong in the appropriate `_lib/` or `lib/` under names that describe
  their role, such as `database.ts`, `stripe.ts`, or `auth.ts`.
- Never fetch internal `/api/...` routes from server code; call the service or
  repository directly. Browser code may call internal API Routes; those routes
  must enforce server-side validation, authentication, and authorization as
  appropriate.
- Client Components may render on the server: importing a client wrapper does
  not ensure browser execution. Run browser-only calls in an event or effect,
  not during rendering. Keep secrets and server-only dependencies out of client
  code; check CORS and exposure of data for direct external calls. Where supported
  by the project, `client-only` can guard imports but does not guarantee runtime
  execution in the browser.
- Add `import 'server-only'` as the first line of implementation modules in
  private or shared repositories, guards, and services, including those without
  secrets. Exclude tests and type-only files from this import requirement.
- Use `_schemas/` for Zod schemas and `z.infer` types; `_guards/` for server
  access checks; `_types/` for interfaces/types; `_enums/` for enums/constants;
  `_utils/` for small, general-purpose utility functions specific to the
  current scope; and `_hooks/` for scope-specific client hooks.
- Put schemas and types used by both browser clients and server handlers in
  `_schemas/` and `_types/` at their nearest supported common scope, or in
  `<shared-root>/schemas/` and `<shared-root>/types/` at global scope. Keep
  shared runtime schemas free of server-only dependencies.
- Keep a simple custom hook in a single `use-something.ts` file directly in
  `_hooks/` or `hooks/`. Put hooks with Context/Provider in
  `something-context/` with `something-provider.tsx`, `use-something.ts`, and
  `index.ts`. Apply the same structure to shared `hooks/`.
- Keep Next.js entry files in their framework-defined locations and use each
  UI entry as its own composition point. Keep one-off structural JSX inline in
  `page.tsx`, `layout.tsx`, `template.tsx`,
  `loading.tsx`, `error.tsx`, `global-error.tsx`, `not-found.tsx`,
  `default.tsx`, and other UI entries supported by the project's Next.js
  version. Compose meaningful UI units there rather than moving most or all
  markup into a file-specific component merely to shorten the entry.
- Apply the same principle to ordinary parent components: keep their own
  one-off structure in the parent and introduce only components that provide a
  concrete benefit. Reuse, meaningful complexity, a necessary client/server
  boundary, or a genuine need for isolated testing can justify extraction.
  Being a visually separate or cohesive section alone is not sufficient.
  Prefer the fewest useful abstractions; avoid components that only mirror JSX
  structure or pass props through without encapsulating meaningful behavior or
  presentation.
- Preserve the framework contract of each entry, including layout `children`
  and slots, loading and error boundaries, error recovery, and not-found
  behavior. `error.tsx` and `global-error.tsx` are Client Components; a global
  error must provide its own document structure. Do not convert a server entry
  to a Client Component merely to keep interactive JSX inline: extract the
  smallest necessary client boundary instead. Respect the project's Next.js
  version and any feature flags for optional or experimental entries.
- Keep `route.ts` as the HTTP entry point rather than treating it as a UI
  component: preserve its methods, validation, authorization, responses, and
  other API contracts while delegating persistence or shared business logic to
  appropriate repositories or services. Preserve existing route locations by
  default; move a route only when explicitly requested or approved. For new
  routes, follow existing project conventions or, if absent, choose an
  appropriate application context. A route move alone does not authorize an API
  contract change.
- Avoid `layout.tsx` at a Route Group root unless all routes in the group share
  exactly the same visual layout. Avoid separate root layouts between groups:
  navigation between different root layouts causes a full page load.

The tree is illustrative and shows `src/` with shared folders directly inside
it. For a root-level app, omit `src/`; in either layout, global folders may
instead be grouped under `<source-root>/shared/`.

```text
project-root/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── (public)/login/page.tsx
│   │   └── (private)/
│   │       ├── _guards/auth.ts
│   │       ├── _services/payment.ts
│   │       ├── _hooks/
│   │       │   ├── use-cart-total.ts
│   │       │   └── cart-context/
│   │       │       ├── cart-provider.tsx
│   │       │       ├── use-cart.ts
│   │       │       └── index.ts
│   │       ├── orders/
│   │       │   ├── page.tsx
│   │       │   ├── _clients/orders.ts
│   │       │   ├── _components/order-summary.tsx
│   │       │   └── _repositories/
│   │       │       ├── order.ts
│   │       │       └── order.test.ts
│   │       ├── checkout/page.tsx
│   │       ├── api/payments/route.ts
│   │       └── profile/page.tsx
│   ├── components/submit-button.tsx
│   └── lib/database.ts
└── tests/
    ├── e2e/orders.spec.ts
    └── setup.ts
```

## Scope Hierarchy and Dependencies
- Start each artifact in the smallest supported scope containing its consumers;
  promote only for actual reuse, to their nearest supported common scope.
  Depending on the nesting, that scope may be:
  - Route or nested segment:
    `<source-root>/app/.../<route>/_<folder>/`, including code shared by that
    segment's layout, page, or descendant routes.
  - Route Group: `<source-root>/app/.../(group)/_<folder>/` when the group is
    the common ancestor of its consumers, including nested groups and API Routes.
  - Global: `<shared-root>/<folder>/` when there is no common route or group
    scope below `app/`, including code used only by
    `<source-root>/app/layout.tsx`.
- Do not create private category folders directly under `app/`; promote code
  that would otherwise belong there directly to global shared folders.
- Use global folders under `<shared-root>/`—such as `components/`, `actions/`,
  `repositories/`, `services/`, `clients/`, `schemas/`, `guards/`, `types/`,
  `enums/`, `utils/`, and `hooks/`—when the smallest supported scope is global,
  even if all consumers are in `app/`. Keep these folders together in the
  chosen shared root rather than splitting them between both layouts. On
  promotion, update imports and remove private dependencies.
- Treat infrastructure clients like other artifacts for scope: use a private
  `_lib/` at the smallest scope containing their consumers, or
  `<shared-root>/lib/` when their smallest supported scope is global, including
  when consumers span `app/` and source-root modules such as `proxy.ts` or
  `instrumentation.ts`. Keep `lib/` limited to instantiating
  and exporting infrastructure or third-party clients/singletons
  (database/ORM, auth, payment, email, storage); never put business rules or
  queries there.
- A wider scope must never import from a narrower scope: global
  `<shared-root>/*` modules must not import `<source-root>/app/**/_*`, nor may
  ancestor-private modules import descendant-private modules. Do not import
  private modules from a sibling group or segment; promote shared code to the
  nearest supported common scope.
- Place shared services in the nearest supported common scope of their
  consumers. Treat API Routes as compatibility boundaries: preserve URLs,
  methods, request and response shapes, status codes, headers, authentication,
  authorization, caching, and relevant middleware and rewrite behavior unless
  the user explicitly authorizes the specific contract change after its impact
  is explained. Route Groups do not themselves change URLs, but moving across
  ordinary segments can.

## Server and Client Guards
- Put server guards in private `_guards/` or `<shared-root>/guards/`.
  Check access in pages, layouts, actions, and API Routes as appropriate; use
  `redirect()` or authorization errors and return suitable HTTP errors for APIs.
- Put visual JSX wrappers such as `role-guard.tsx` in `_components/` or
  `<shared-root>/components/`. They control presentation, not server-side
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
- Use `kebab-case` for filenames. Name modules by their responsibility; let the
  containing folder indicate the category, for example `payment.ts` in
  `_services/`, `waitlist.ts` in `_schemas/`, and `format-birth-date.ts` in
  `_utils/`. When a responsibility is ambiguous, make the name more descriptive
  instead of adding a standardized semantic suffix. Do not use `.client.ts` for
  infrastructure or third-party clients in `_lib/` or `lib/`; use a name such
  as `database.ts`, `stripe.ts`, or `auth.ts`.
- Preserve the explicit exceptions: `index.ts`, Next.js entry filenames, hooks'
  specific naming conventions, and the test filename conventions above.

## Build and Refactor

Apply these rules whenever creating, moving, or refactoring project code.
- Enforce scope, promotion, dependency boundaries, guard separation, and names.
- When a task changes project structure or establishes architectural
  decisions, use existing project guidance inspected in the workflow above.
  Respect its preference and surface conflicts with these rules.
- Do not create or update project guides during routine implementation work.
  When the user explicitly requests project documentation, use the
  `nextjs-colocation-documentation` skill to create or refresh the guide and its
  architecture section. If that skill is unavailable, ask the user to install
  or load it before changing project guides. This skill remains the source of
  truth for the architecture rules summarized there.
- When the user explicitly asks to record a durable architecture decision, use
  `nextjs-colocation-documentation` for the ADR workflow. Do not create ADRs
  during routine implementation or treat an unapproved recommendation as a
  recorded decision.
- If existing guidance conflicts with these rules, surface the discrepancy
  instead of silently replacing it.
