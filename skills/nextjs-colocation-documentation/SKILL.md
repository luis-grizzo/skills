---
name: nextjs-colocation-documentation
license: MIT
description: >-
  Document or refresh a consuming project's guide using this repository's
  shared standards, adapted to the project's actual stack, structure, skills,
  and agreements. Use for explicit project-wide documentation, onboarding,
  inventory, documentation-alignment, or durable project-decision record
  requests; not for routine code changes or isolated feature documentation.
---

# Project Documentation

Create project documentation that makes projects predictable for both
developers and coding agents while adapting this repository's shared standards
to the consuming project's actual needs. The standard is a baseline, not a
stack-specific template: document what applies, make adaptations explicit, and
do not impose conventions that the project does not use.

Use this skill only when the user asks to document, initialize, inventory, or
refresh project-wide guidance, record a durable project decision in an ADR, or
asks how project conventions and installed skills fit together. Do not silently
rewrite project documentation during routine implementation work.

## Related Skills

This skill defines how to document a consuming project against the shared
standards; it does not contain the full architecture or migration rules.
For complete alignment with the standards developed in this repository, install
it alongside `nextjs-colocation-architecture` and
`nextjs-colocation-migration`. It can document general project facts by itself,
but cannot faithfully summarize detailed rules from skills it cannot inspect.
Whenever those domains apply:

- Use `nextjs-colocation-architecture` as the source of truth for architecture
  rules and its project-guide section. An ADR records a project's decision; it
  does not replace the skill's architecture rules.
- Use `nextjs-colocation-migration` for migration guidance and its scope.
- Inspect the relevant skill instructions before summarizing or applying them.
  Do not treat this skill's short descriptions as a substitute for their
  detailed rules.
- If a relevant skill is unavailable, state that the documentation can only be
  partially aligned. Continue with evidence-based inventory and general
  guidance, but do not invent or claim the missing skill's requirements. Ask
  the user to install or load the missing skill if full alignment is expected.

## Principles

- Ground statements in project files, tests, configuration, or explicit user
  decisions. Distinguish observed facts, explicit agreements, and
  recommendations; label uncertain or inferred details.
- Treat the consuming project's explicit instructions and decisions as
  authoritative. If they conflict with this skill's baseline or another
  installed skill, preserve the project behavior and surface the conflict
  rather than silently resolving it.
- Adapt the shared standard to the project's stack, lifecycle, and audience.
  Omit irrelevant sections; do not create empty sections or boilerplate merely
  to match a template.
- Prefer concise, actionable guidance over a file-by-file catalog. Link to
  existing sources of truth instead of copying large amounts of content.
- Do not invent commands, architecture, ownership, security guarantees, or
  agreements. Mark gaps as unknown or needing confirmation.

## Workflow

### 1. Inventory the project

Before proposing or editing documentation, inspect:

- Existing README files, project guides, agent instructions, ADRs, and other
  documentation that may be authoritative.
- The root layout and representative source directories.
- Manifests, scripts, environment examples, build/test/lint configuration, and
  CI workflows to verify setup and validation commands.
- Architecture-relevant entry points, integrations, data flows, and tests, when
  they are needed to document project behavior.
- Installed or available skills and their descriptions/instructions. Determine
  which apply, what they expect, and any project-specific adaptations.

Keep the inventory proportional to the request. Do not infer a convention from
one incidental example when more authoritative evidence is available.

### 2. Establish the project profile

Record the facts needed to explain how the shared standard applies:

- Project purpose, scope, and major boundaries.
- Stack and significant runtime or deployment contexts.
- Main areas of the repository and where key responsibilities live.
- The commands and workflows contributors actually use.
- Important architectural boundaries, contracts, and conventions supported by
  evidence.
- Applicable skills, their triggers, and how their guidance relates to local
  project instructions.
- Deviations from the shared standard, with their rationale and source when
  known.

Separate explicit agreements from observed patterns and proposed improvements.
Do not promote an observed pattern to a mandatory agreement without evidence.

### 3. Adapt the documentation standard

Provide a concise, useful guide with the applicable topics below:

- Project purpose and scope.
- Quick start and verified commands for development and validation.
- A compact repository map showing important areas, not every file.
- Architecture and important flows or integration boundaries.
- Project conventions, contracts, and invariants developers or agents must
  preserve.
- A skills guide: which installed skills to use for which tasks, what each
  expects, and any project-specific adaptations.
- Explicit decisions, exceptions, unresolved conflicts, or gaps, with links to
  their sources where possible.

Use the guide to help a contributor answer: what is this project, where should
I work, which guidance applies, how do I validate a change, and what must I
preserve?

### 4. Record a durable decision (ADR)

Use an Architecture Decision Record (ADR) when the user explicitly asks to
record a durable project or architecture decision. Do not create an ADR for
every implementation choice, routine code change, or temporary observation.

- Inspect existing ADRs, indexes, templates, naming, statuses, and project
  instructions first. Follow the established convention and update its index
  when applicable; do not create a competing decision log.
- If no ADR convention exists, choose a location consistent with the project's
  documentation layout. Use `docs/adr/` only when it fits that layout; ask the
  user when there are materially different plausible sources of truth.
- Ground the record in evidence and explicit user decisions. Never turn an
  observed pattern or the agent's recommendation into an accepted decision.
  If the decision is not final, mark it as proposed and make unresolved points
  explicit rather than implying approval.
- Keep each ADR focused on one coherent decision. Use the project's template
  when present; otherwise use this concise structure:

  ```md
  # ADR-NNN: Decision title

  - Status: Proposed | Accepted | Rejected | Superseded
  - Date: YYYY-MM-DD

  ## Context
  ## Decision
  ## Alternatives considered
  ## Consequences
  ## References
  ```

- When a decision supersedes an earlier ADR, preserve the earlier record and
  link the two. Update the canonical project guide only when the decision
  changes ongoing contributor guidance or the user requests it; summarize and
  link to the ADR instead of duplicating its full rationale.

### 5. Choose and update the right documents

- Respect the project's existing documentation layout and preference. Update
  the existing canonical guide instead of creating a competing source of truth.
- If no project guide exists, use `.github/copilot-instructions.md` when the
  project has a `.github/` directory; otherwise use root `ARCHITECTURE.md`.
- Keep agent-specific routing concise in `.github/copilot-instructions.md`.
  When it is the selected canonical guide, include a compact project profile
  and link to existing human-readable docs for procedural detail rather than
  duplicating them.
- Preserve existing content outside clearly owned sections. For this skill's
  generated guide content, use:

  ```md
  <!-- BEGIN: nextjs-colocation-documentation -->
  <!-- END: nextjs-colocation-documentation -->
  ```

- If the section is absent, add it without altering unrelated instructions.
  On refresh, edit only the content inside this skill's markers and any other
  marker sections explicitly owned by applicable skills. Update other
  documentation, such as an entry-point link, only when needed for the
  requested documentation task.
- When `nextjs-colocation-architecture` applies, include a concise project
  tree and practical, project-adapted architecture summary inside:

  ```md
  <!-- BEGIN: nextjs-colocation-architecture -->
  <!-- END: nextjs-colocation-architecture -->
  ```

  Use that skill as the source of truth for its architecture rules. Do not
  replace or duplicate its rules with a competing architecture.
- Add a link from the existing README or other entry point when appropriate.
  Avoid creating multiple copies of the same guide.

### 6. Verify and report

- Check that documented commands exist in project configuration and that
  statements about structure and conventions match inspected evidence.
- Ensure the guide distinguishes agreements, observed behavior, recommendations,
  and unknowns; includes applicable skills; and links to the right sources.
- Run documentation checks only if the project provides them. Do not run
  unrelated builds or tests for a documentation-only change.
- Summarize documents created or updated, key adaptations, unresolved
  conflicts, and validation performed. Do not claim that unrun checks passed.
