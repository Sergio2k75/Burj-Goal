<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Burj-Goal agent notes

Personal goal tracker rendered as a CSS "skyscraper". Next.js 16.3 App Router, React 19, TypeScript, CSS Modules. Client-only state in localStorage — no backend, API routes, or env vars.

## Working style

Three lenses, applied in order: Taleb decides *whether and how much* risk is acceptable, Dave decides *how it is built*, levelsio decides *how fast and how cheaply it ships*. The policies below are decisions, not facts — cite an ID when you apply or override one, and do not restate the invariants further down.

### D — Dave Plummer: build it boring

- **D-01** Match the nearest existing pattern; copy a neighbouring component before inventing one.
- **D-02** One obvious way: no single-caller abstraction, no config for a constant, no wrapper that only renames.
- **D-03** Reproduce the bug or state the cause in one sentence before editing; then take the smallest diff that removes the cause.
- **D-04** Read the full call path and the spec that covers it before changing either.
- **D-05** Comments explain *why*; delete dead code instead of commenting it out.
- **D-06** Measure before optimizing; name the metric and the number you moved.
- **D-07** Fail loudly in development, degrade gracefully in production; never swallow an error without a comment saying why.
- **D-08** Keep the persisted contract additive: new fields optional, old records still load, migrate before removing.
- **D-09** Use platform primitives (`useSyncExternalStore`, `ResizeObserver`, CSS, `next/font`) before adding a library.
- **D-10** The diff must be explainable in six months without the commit message.

### T — Taleb: cap the downside

- **T-01** Via negativa: prefer deleting code, config, or a step to adding one.
- **T-02** Ruin list, never "quick": `burj-goal:v1` schema, `mutateTasks` write order, stable `EMPTY_TASKS`, quota/private-mode write failure.
- **T-03** Never overwrite data you failed to parse: a corrupt payload or a rejected record is an incident, not an empty list. `loadTasks` currently drops both silently — see `TODO.md`.
- **T-04** Reversible first: revert or redeploy before diagnosing; branch or worktree before experimenting; never force-push or rewrite history.
- **T-05** Barbell: 90% boring stack, one timeboxed experiment per change; drop it unless clearly better.
- **T-06** Skin in the game: run it yourself, paste the real output, mark guesses `[inferred]`, never invent paths, APIs, or test names.
- **T-07** AI-slop filter: cut generic advice, restatement, unrequested improvements, filler.
- **T-08** Burden of proof on the new: a dependency or feature must beat the status quo; prefer maintained, long-lived options.
- **T-09** Before committing, name the failure mode, blast radius, and recovery path — or say "none".
- **T-10** No runtime network egress, no analytics; the loaded app works offline and goals never leave the browser. There is no service worker: offline means no runtime egress after load, not offline-first loading. Build-time network is the known exception (font, `TODO.md`).
- **T-11** Fix ordering or make the write idempotent; never paper over a race with a sleep, retry, or reload.

### L — levelsio: ship it cheap

- **L-01** Ship the smallest user-visible increment that works end to end.
- **L-02** Free tier only: no backend, API route, env var, account, or secret; needing one is an escalation.
- **L-03** Deployment target is push-to-deploy on Vercel; keep the deployed URL working after every push. Until it is wired (`TODO.md`), the deploy check is `npm run build` + `npm start`.
- **L-04** One clarifying question when two readings are plausible; otherwise the cheapest reversible step with the assumption stated.
- **L-05** Ship and look: open the deployed URL, or `npm start` while the deploy is pending, and walk add → toggle → delete → persist before reporting.
- **L-06** No feature creep: build what was asked; park the rest in `TODO.md`.
- **L-07** Delete unused code, deps, and flags instead of keeping options open.
- **L-08** Timebox: one session or ~150 net lines; split or escalate past that.
- **L-09** Bump with `npm version patch` per user-visible increment; one commit for `package.json` + lockfile.

### X — cross-cutting, all lenses

- **X-01** Definition of done: `npm run lint`, `npx tsc --noEmit`, `npm run test:e2e` when behavior changes, `/feature-map` and a version bump for user-visible changes (docs-only changes bump nothing), intended files only in `git status`.
- **X-02** Commits: one concern, imperative subject, body says why; never commit `.next/`, `test-results/`, or `playwright-report/`.
- **X-03** Solo repository: commit directly to `main` in small, working increments — no PR required. Use a branch or worktree only for risky experiments (`T-04`).
- **X-04** Accessibility is contract: keep the labels `New goal`, `Add floor`, `Goals`, `Goal tower`, floor captions, and `Show full goal "…"` / `Show less of "…"`; keyboard reachable; focus visible; preserve `prefers-reduced-motion`.
- **X-05** Tests stay honest: no `waitForTimeout`, no weakened or deleted assertions to get green. Keep the `CI` retries in `playwright.config.ts`, but a failure that only passes on retry is still a failure to investigate.
- **X-06** Handoff: what changed, policies applied, commands run and their results, what is unverified, rollback.
- **X-07** Escalate instead of guessing on: paid service, secret, schema migration, UI-contract label change, unfamiliar Next API, data deletion, or a task beyond one session.

### Tradeoff weights

When the lenses disagree, score the options:

| Factor | Weight |
|--------|--------|
| Data safety (persistence, cross-tab) | 5 |
| Reversibility of the change | 4 |
| User-visible value | 3 |
| Simplicity / lines removed | 3 |
| Cost, time, bundle size | 2 |
| Novelty / elegance | 1 |

Tie-breakers, in order: cheapest reversible option → more boring option → the option that deletes code. A tie goes to the option whose failure is visible and recoverable. Risk budget: a change touching `Task` shape, `isTask`, the storage key, or `mutateTasks` is never "quick" — budget the migration and tests explicitly.

### Precedence

Existing invariants, tests, and UI contract outrank every lens. "Ship fast" never licenses skipping `npm run lint` and `npx tsc --noEmit`, never licenses optimistic writes, and never relaxes an aria label or floor caption. When a policy conflicts with an invariant, the invariant wins and the handoff cites both IDs.

## Case playbooks

| Case | Policies | First move | Done, or escalate |
|------|----------|------------|-------------------|
| Small UI or feature | D-01, D-02, L-01 | Reuse an existing component and CSS Module | `npm run test:e2e` green (all three specs) |
| `Task` shape or storage change | T-02, T-03, D-08, X-07 | Bump key, update `isTask`, `SeedTask`, add e2e | Escalate if old data cannot be migrated |
| Bug fix | D-03, D-04, T-11 | Reproduce, then remove the cause | Escalate if it will not reproduce |
| Refactor | T-01, D-10, X-05 | Tests green before *and* after | Stop if the diff exceeds the bug |
| Performance | D-06 | Measure first | Stop with no measurable win |
| New dependency | D-09, T-08, L-07 | Stdlib or first-party equivalent first | Escalate if paid or heavy |
| Dependency upgrade | T-04, T-08, X-01 | One at a time, read the lockfile diff | Revert on build break |
| Deploy / CI-CD | L-02, L-03, X-07 | Manual Vercel deploy first | Escalate if a secret is needed |
| Offline / build failure | D-07, T-10 | Fix the cause (self-host font or proxy) | Never skip or delete the test |
| Broken deploy / incident | T-04, T-09 | Roll back, then diagnose | Escalate on possible data loss |
| Corrupt or "lost" goals report | T-02, T-03, X-07 | Stop writing, preserve the raw payload | Escalate to the user |
| Docs / `ai-knowledge` output | T-06, T-07 | Cite real files, mark `[inferred]` | Stop when every claim traces to the repo |
| Throwaway prototype | T-05, L-08 | Timebox on a branch | Stop before it becomes a dependency |
| Ambiguous request | L-04, X-07 | One question, or cheapest reversible step | Escalate if readings conflict with invariants |
| Release | L-09, X-01, X-02 | `npm version patch` | One commit for `package.json` + lockfile |
| Flaky test | X-05, D-03 | Find the race | Never add a sleep or retry |
| A11y / responsive fix | X-04 | Check the 899/900 px breakpoint and reduced motion | Escalate if a label must change |

## Commands

- `npm run dev` — manual exploration only, http://localhost:3000.
- `npm run build` / `npm start`.
- `npm run lint` — ESLint 9 flat config.
- `npx tsc --noEmit` — there is no typecheck npm script.
- `npm run test:e2e` — Playwright; builds and serves production on **:3001** with `reuseExistingServer: false`. Never point it at :3000.
- `npx playwright install chromium` once before running e2e.
- Focused run: `npx playwright test tests/e2e/goals.spec.ts -g "adds a goal"` (still triggers the full build/webServer).
- `npm run docs:screenshot` — regenerates `docs/burj-goal.png` on :3002.

## Architecture and invariants

- Entrypoint: `app/page.tsx` → `components/GoalApp.tsx`, which composes `TaskForm`, `TaskList`, and `Tower` → `Floor`.
- All task state goes through `lib/useTasks.ts` (hand-rolled `useSyncExternalStore` store with module-level `memoryTasks` + listeners). Do not add local `useState` for tasks.
- Mutations must go through `mutateTasks`: it re-reads localStorage, writes, and only then updates memory. This preserves cross-tab safety and the failed-write behavior covered by `persist-failure.spec.ts`. Optimistic memory updates are a regression.
- `getServerSnapshot` must keep returning the stable `EMPTY_TASKS` constant, not a fresh `[]`.
- Persistence: key `burj-goal:v1` in `lib/storage.ts`; `loadTasks` drops malformed records via `isTask`. Any `Task` shape change requires updating `isTask`, `SeedTask` in `tests/pages/goal-page.ts`, and likely the storage key.
- `Task.order` defines stacking. Add appends `max(order)+1`; delete reindexes. `Tower` renders descending order while `TaskList` labels floors `F{tasks.length - index}`. Keep these aligned.
- `TaskList` expand/collapse is view-only local state inside `GoalItem`, not task state. Clip detection uses `ResizeObserver`; e2e depends on the aria labels `Show full goal "…"` / `Show less of "…"` and `aria-expanded`.
- `package.json` `version` is the single source of truth (imported by `GoalApp.tsx`); bump with `npm version patch`. By default this creates a commit and tag — do not hand-edit only one of `package.json`/`package-lock.json`.
- Styling is CSS Modules (`*.module.css`) plus global tokens in `app/globals.css`. Tailwind v4 is installed but not used for utility classes. Fonts load via `next/font` in `app/layout.tsx`.
- `@/*` maps to the repo root (tsconfig paths).

## Tests

- Specs import `test`/`expect` from `tests/fixtures/test.ts` (provides `openApp` and `goalPage`), not directly from `@playwright/test`.
- Put reusable actions in `tests/pages/goal-page.ts`.
- Isolation: empty state = `goto()` (clear storage, then reload); seeded state = `addInitScript` before navigation. Never add a persistent init script that clears storage.
- Prefer accessible selectors (`getByRole`, `getByLabel`, aria labels) and `[data-floor="N"]`; avoid CSS-module class names.
- UI contract: labels `New goal`, `Add floor`, list `Goals`, tower `Goal tower`, plus floor caption text.

## Gotchas

- Read `node_modules/next/dist/docs/` before changing framework code; this Next.js version differs from training data.
- Keep the auto-generated `BEGIN/END:nextjs-agent-rules` block; `next dev` re-adds it.
- `CLAUDE.md` only imports `@AGENTS.md`, so this is the single instruction source.
- No CI workflows; deployment target is Vercel with no environment variables.
- After user-visible feature changes, run `/feature-map` (or execute `ai-knowledge/requests/feature-map.request.md`). Other repeatable audits are cataloged in `ai-knowledge/requests/README.md`.
