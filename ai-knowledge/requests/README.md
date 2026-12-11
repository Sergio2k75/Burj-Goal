# AI requests

Reusable, repo-specific prompts that agents can run from time to time. Each
request is the source of truth; generated docs live outside this folder.

## How to run

- Preferred: run the matching slash command, e.g. `/feature-map`. The wrappers
  in `.opencode/commands/` are thin and only point at these files.
- Manual: ask the agent to execute `ai-knowledge/requests/<name>.request.md`.
- Scheduled: point OpenCode automation at the same slash command after the
  manual runs are stable. Scheduled runs must not commit.

After a run, update the request's row in the catalog below.

## Catalog

| Request | Command | Output | Run when | Last run | Status |
|---------|---------|--------|----------|----------|--------|
| `feature-map.request.md` | `/feature-map` | `ai-knowledge/feature-map.md` | user-visible feature, spec, or structural change | `ff5a5f7` · 2026-12-11 | fresh |
| `docs-drift.request.md` | `/docs-drift` | `ai-knowledge/reports/docs-drift.md` | docs edits, before release | — | never run |
| `test-coverage.request.md` | `/test-coverage` | `ai-knowledge/test-coverage.md` | after spec changes | — | never run |
| `dependency-audit.request.md` | `/dependency-audit` | `ai-knowledge/reports/dependency-audit.md` | monthly, before release | — | never run |

**Status:** `stale` when either the committed range or the working tree differs:
`git diff --name-only <last-commit>..HEAD -- <watch>` is non-empty, or
`git status --porcelain -- <watch>` is non-empty. Otherwise `fresh`. Never run
requests are `never run`. Recompute status after every run with the same rule.

## Request file contract

Name files `<kebab-case>.request.md`. Use YAML frontmatter:

```yaml
---
id: unique-id
title: Short human title
description: One line describing the output.
output: path/to/generated.md
writes:
  - path/to/generated.md
cadence: when to run this
triggers:
  - events that make the output stale
watch:
  - globs used to compute freshness
---
```

Recommended body sections:

1. `# Request: ...`
2. Scope and read-only/write boundary.
3. Project snapshot (tell the agent to correct it from code).
4. `## Read first` — exact files and globs.
5. `## Required output structure` — sections, tables, ID schemes, length.
6. `## Rules` — evidence, `[inferred]` marking, no code edits, no generic advice.
7. `## Definition of done`.

Requests may add domain-specific sections (`## Steps`, `## Coverage checklist`,
etc.) where they improve the output.

## Conventions

- A request may write **only** the paths in its `writes` list. Read-only
  requests use `writes: []`. Requests that update this catalog include
  `ai-knowledge/requests/README.md` in `writes`.
- Never modify application code, tests, config, or `AGENTS.md` to make an
  output easier to produce.
- Include the verified commit (`git rev-parse --short HEAD`) and run date in
  every generated doc.
- Keep stable IDs (`F-xx` for features) across reruns; append new IDs.
- Put living docs at the `ai-knowledge/` root; put point-in-time reports in
  `ai-knowledge/reports/`.
- Do not store run history in the prompt body; keep it in the catalog table.
- Prefer one output per request. Avoid "audit everything" prompts.
