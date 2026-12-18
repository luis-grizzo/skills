# Agent Skills

Reusable instructions for AI coding agents:

| Skill | Focus |
| --- | --- |
| [`nextjs-colocation-architecture`](skills/nextjs-colocation-architecture/SKILL.md) | Structure fullstack React and Next.js App Router projects using scope-aware colocation, clear server/client boundaries, and consistent naming. |
| [`nextjs-colocation-migration`](skills/nextjs-colocation-migration/SKILL.md) | Plan and perform explicit migrations to the architecture while preserving routes and API contracts. |

## Install

Install the architecture skill with the [`skills` CLI](https://skills.sh/docs):

```bash
npx skills add luis-grizzo/skills --skill nextjs-colocation-architecture
```

Use it when creating, refactoring, or documenting the architecture of a
fullstack Next.js App Router project. It is not intended for routine UI or
styling changes that do not affect project structure.

For an explicit multi-module or project-wide migration, also install the
migration skill. It uses the architecture skill as its source of truth:

```bash
npx skills add luis-grizzo/skills --skill nextjs-colocation-migration
```

## Validate

Validate every skill with the [Agent Skills reference validator](https://github.com/agentskills/agentskills/tree/main/skills-ref)
(requires Python 3.11+):

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install "git+https://github.com/agentskills/agentskills.git@83021e2be457a9b6679148719c1f6074f0ad975e#subdirectory=skills-ref"
.venv/bin/skills-ref validate skills/nextjs-colocation-architecture
.venv/bin/skills-ref validate skills/nextjs-colocation-migration
```

Pull requests and pushes to `main` run the same validation in GitHub Actions.

## Evaluate

Representative prompts and expected outcomes are in
[`architecture evals`](skills/nextjs-colocation-architecture/evals/evals.json)
and [`migration evals`](skills/nextjs-colocation-migration/evals/evals.json).
Use them to review both whether the skill activates for relevant work and
whether it stays out of unrelated tasks.

## License

The repository is licensed under the [MIT License](LICENSE).
