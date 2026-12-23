---
name: nextjs-colocation-migration
license: MIT
description: >-
  Plan or perform an explicitly requested migration of an existing fullstack
  Next.js App Router project, including features or integrations trees, to the
  nextjs-colocation-architecture conventions. Use for multi-module or
  project-wide architecture migrations; not for new features, routine UI work,
  or isolated refactoring.
---

# Next.js Colocation Migration

Use this skill when the user explicitly requests an architecture migration of
an existing project. Use `nextjs-colocation-architecture` as the source of
truth for the destination categories, scope hierarchy, dependency boundaries,
and naming. Load that skill alongside this one; if it is unavailable, ask the
user to install it before choosing or applying destination conventions. Do not
duplicate or invent a competing destination architecture.

## Inventory and plan
- Inspect the source root, existing project guidance, routes, import aliases,
  dependency graph, tests, and build configuration. Identify consumers and
  runtime environments before proposing moves.
- Inventory existing `features/`, `integrations/`, and other in-scope trees
  by responsibility rather than assuming a folder maps to one destination.
  Identify UI, hooks, actions, persistence, server services, browser HTTP
  clients, shared schemas/types, and infrastructure separately. Split mixed
  modules only when necessary to maintain their runtime boundaries.
- Map each artifact to the smallest supported destination scope containing its
  actual consumers, using the architecture skill. Identify dependencies that
  must be promoted or decoupled; do not make a shared module depend on a private
  descendant or sibling. Preserve the existing source-root and shared-folder
  choices unless the requested migration explicitly changes them.
- Do not translate each `features/` directory into a Route Group. Use groups
  for meaningful application contexts, and place route-specific code in the
  appropriate route segments. Preserve existing route locations unless moving
  them is explicitly requested or approved.
- Inventory public routes and API contracts before touching route handlers.
  Include URL and method, request/response shapes, status codes, headers,
  authentication and authorization, cache behavior, and relevant middleware,
  rewrites, and runtime configuration.
- Present the proposed mapping, dependency order, compatibility risks, and
  validation strategy. If only a plan is requested, stop before changing code.
  Clarify the intended scope or any proposed breaking contract change with the
  user instead of assuming approval.

## Migrate and validate
- Move in small coherent stages within the requested scope. Preserve existing
  API Route locations and project conventions unless the user explicitly
  requests or consents to their migration. A route move alone does not authorize
  breaking its contract: explain any proposed impact and obtain explicit
  authorization for the specific change. Route Groups alone do not change URLs,
  but moving across ordinary segments or changing middleware and runtime context
  can.
- Preserve existing route URLs and API behavior, including the inventoried
  contract, except for explicitly authorized changes. Keep authorization and
  validation on the server. Server code calls services or repositories
  directly, not the application's internal API Routes. Browser clients may
  call internal routes or public APIs; do not move secrets into browser code or
  assume Client Component rendering happens only there.
- Update imports, aliases and tests as needed; check for forbidden cross-scope
  imports and server-only dependencies in client code. Remove old modules only
  after their consumers have moved, and do not remove unrelated files or behavior.
- Validate each affected stage with focused tests and the project's relevant
  type-check/build. Exercise affected API contracts and routes, including
  middleware and rewrites where relevant; compare against the pre-migration
  baseline. Report any unverified behavior, incompatibility, and follow-up
  rather than claiming compatibility without evidence.
- Summarize the moves, preserved contracts, validation performed, and any
  remaining migration work or architectural conflicts.
