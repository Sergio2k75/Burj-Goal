<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Burj-Goal agent notes

Personal goal tracker rendered as a CSS "skyscraper". Next.js 16.3 App Router, React 19, TypeScript, CSS Modules. Client-only state in localStorage — no backend, API routes, or env vars.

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
