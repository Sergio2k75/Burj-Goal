---
id: feature-map
title: Refresh the feature map
description: Regenerate ai-knowledge/feature-map.md from code, tests, and config.
output: ai-knowledge/feature-map.md
writes:
  - ai-knowledge/feature-map.md
  - ai-knowledge/requests/README.md
cadence: after user-visible features, new specs, or structural refactors
triggers:
  - new component or lib module
  - new Playwright spec
  - release
watch:
  - app/**
  - components/**
  - lib/**
  - tests/**
  - package.json
---

# Request: generate or refresh the Burj-Goal feature map

You are analyzing the Burj-Goal repository at the current repo root. Produce a
factual, agent-oriented feature map at `ai-knowledge/feature-map.md`. This is a
read-only investigation: do not modify application code, tests, configs, or
`AGENTS.md`. Write only the paths in the `writes` frontmatter (the feature map
and its catalog row).

## Project snapshot (verify before relying on any line)

Burj-Goal is a small single-page Next.js app that turns personal goals into a
visual skyscraper. Each goal is a floor; completed goals light that floor's
windows. State is client-only and persisted in `localStorage`.

- Stack: Next.js 16.3 App Router, React 19, TypeScript, CSS Modules; no backend,
  API routes, database, or environment variables.
- Entrypoint: `app/page.tsx` renders `components/GoalApp.tsx`, which composes
  `TaskForm`, `TaskList`, and `Tower` → `Floor`.
- State: `lib/useTasks.ts` (hand-rolled `useSyncExternalStore` store backed by
  `lib/storage.ts`). Storage key is `burj-goal:v1`.
- Tests: Playwright e2e only (`tests/e2e`), running a production build on port
  3001; README screenshot capture runs on port 3002.

Correct this snapshot if the code disagrees.

## Read first

- `README.md`, `docs/architecture.md`, `tests/README.md`, `AGENTS.md`
- `package.json`, `tsconfig.json`, `next.config.ts`, `eslint.config.mjs`,
  `playwright.config.ts`, `playwright.screenshot.config.ts`
- `app/page.tsx`, `app/layout.tsx`, `app/globals.css`
- `components/*.tsx` and each matching `components/*.module.css`
- `lib/*.ts`
- `tests/e2e/*.spec.ts`, `tests/pages/goal-page.ts`, `tests/fixtures/test.ts`,
  `tests/screenshots/readme.spec.ts`

## Required output structure

1. **Header** — one-line product description, verified commit
   (`git rev-parse --short HEAD`), date, and scope of the map.
2. **System overview** — ≤10 bullets on runtime shape, entrypoints, and data
   flow, plus a short text flow diagram.
3. **User journeys** — numbered journeys with steps, UI entrypoints, and the
   resulting state/persistence change.
4. **Feature inventory** — a table with columns:
   `ID | Feature | User-visible behavior | Implementation | State/persistence impact | Tests`.
   Use stable `F-xx` IDs. Cover every item in the checklist below.
5. **Data and state contracts** — `Task` schema, `order`/floor semantics,
   storage key and validation, `mutateTasks` guarantees, cross-tab sync,
   failed-write behavior, and the stable server snapshot.
6. **UI and visual system** — tower-to-goal mapping, facade taper, deterministic
   pane lighting, empty/foundation state, caption counts, responsive behavior,
   reduced-motion handling, and accessibility semantics/selectors.
7. **Test coverage map** — spec file → covered feature IDs; list behavior that
   has no test.
8. **Gaps and risks** — only verified gaps (for example: no unit tests, no CI,
   stale docs). Give impact, not generic advice.
9. **Extension points** — where to add a new mutation, visual state, or e2e test,
   with the files to touch and invariants to preserve.
10. **Glossary** — short definitions for domain terms (floor, order, lit, open,
    done, crown, podium, foundation).

## Coverage checklist (each must appear in the feature table)

- Goal creation: trim, blank rejection, 120-character input limit, disabled submit
- Goal completion toggle and reopen (`aria-pressed`)
- Goal deletion and `order` reindexing
- Persistence across reload; storage wipe resets to empty state
- Cross-tab synchronization without clobbering concurrent writes
- Failed persistence (quota/private mode): unsaved input kept, saved goals intact
- Clipped long-title detection and expand/collapse (`Show more` / `Show less`,
  `aria-expanded`, `aria-controls`)
- Floor ordering and numbering (list `F{n}` vs tower stacking)
- Tower rendering: width taper, pane lighting, open vs done floors, crown/spire,
  lantern, podium, skyline, empty foundation stubs
- Caption counts: `N of M floors lit` and foundation copy
- Responsive layout and `prefers-reduced-motion`
- Version badge sourced from `package.json`
- Accessibility: labels, list semantics, `data-floor`, floor `title`
- SSR/hydration behavior of the client store

## Rules

- Evidence over prose: cite a path for every feature, and line numbers where useful.
- Mark unverified deductions `[inferred]`. Omit anything you cannot verify.
- Distinguish implemented behavior from missing/planned behavior; never imply a
  feature exists because the README mentions it.
- If `ai-knowledge/feature-map.md` already exists, preserve existing feature IDs,
  refresh stale facts, and append new IDs.
- Prefer tables and bullets. Target 120–250 lines; no tutorials or generic advice.
- Follow repo conventions from `AGENTS.md`; do not run `next dev`.

## Definition of done

- Every checklist item appears in the feature table and names its implementation.
- Every component, lib file, and spec is referenced at least once.
- Storage key, selectors, aria labels, and state guarantees match the code exactly.
- Header commit/date is current, and the file states that no app code was changed.
