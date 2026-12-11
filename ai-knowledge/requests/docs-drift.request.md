---
id: docs-drift
title: Audit documentation drift
description: Compare README, architecture, test, and agent docs against executable sources.
output: ai-knowledge/reports/docs-drift.md
writes:
  - ai-knowledge/reports/docs-drift.md
  - ai-knowledge/requests/README.md
cadence: after docs edits and before release
triggers:
  - README or docs changes
  - script, port, or test-layout changes
  - release
watch:
  - README.md
  - docs/**
  - tests/README.md
  - AGENTS.md
  - ai-knowledge/README.md
  - ai-knowledge/feature-map.md
  - ai-knowledge/requests/*.request.md
  - package.json
  - playwright.config.ts
  - playwright.screenshot.config.ts
---

# Request: audit documentation drift

Audit the repository's documentation against executable sources of truth.
Report drift only; do not rewrite docs. Write only the paths in the `writes`
frontmatter (the report and its catalog row).

## Scope

Documents under review:

- `README.md`
- `docs/architecture.md`
- `tests/README.md`
- `AGENTS.md`
- `ai-knowledge/README.md`, `ai-knowledge/feature-map.md`, and request files

Executable sources of truth (higher priority than prose):

- `package.json` scripts and versions
- `playwright.config.ts`, `playwright.screenshot.config.ts`
- `tsconfig.json`, `next.config.ts`, `eslint.config.mjs`
- `app/`, `components/`, `lib/`, `tests/`

## Read first

Read every document above, then the configs and the representative code needed
to verify each claim. Use `rg` to find stale paths, renamed files, removed
exports, and outdated commands.

## Required output structure

1. **Header** — verified commit (`git rev-parse --short HEAD`), date, and scope.
2. **Summary table** — columns:
   `Doc:line | Claim | Code evidence | Drift type | Severity`.
   Drift types: `stale-fact`, `missing`, `contradiction`, `dead-path`,
   `outdated-command`.
3. **Details per finding** — what the doc says, what the code does, and the
   smallest correct fix. Keep each finding short.
4. **Verified omissions** — important implemented behavior absent from docs
   (for example scripts, ports, state guarantees, test files).
5. **No-drift list** — claims you checked and confirmed, so future runs can
   avoid re-checking blindly.

Check at minimum:

- install/dev/build/lint/test commands and port roles (3000/3001/3002)
- storage key, state flow, and failure-handling claims
- component and lib file paths
- version workflow (`npm version patch`, single source in `package.json`)
- test suite map (expand/collapse, `persist-failure.spec.ts`, multitab)
- `AGENTS.md` invariants against current code

## Rules

- Report only; do not edit the documents or any code.
- Ignore marketing copy and tone; focus on facts an agent could act on.
- Verify every claim against a file or command; mark anything unverifiable
  `[inferred]`.
- If a doc claim is intentionally aspirational, label it and do not count it as
  drift.
- No generic documentation advice.

## Definition of done

- Every reviewed document appears in the summary table or the no-drift list.
- Every finding cites both the doc location and the code/config evidence.
- No application, test, or config file was modified.
