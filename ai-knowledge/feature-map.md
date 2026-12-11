# Burj-Goal feature map

A single-page Next.js app that turns personal goals into a visual skyscraper: each goal is a floor, and completing a goal lights that floor's windows.

- **Verified commit:** `ff5a5f7` (`0.0.5`)
- **Date:** 2026-12-11
- **Scope:** implemented behavior only, traced to code/tests/config. No application code was modified to produce this map.

## System overview

- `app/page.tsx:1` renders the client-only `components/GoalApp.tsx`.
- `app/layout.tsx:1` defines metadata and loads the display/body fonts via `next/font`.
- `GoalApp` composes `TaskForm`, `TaskList`, and `Tower`; `Tower` renders `Floor` per goal (`components/GoalApp.tsx:14`).
- All goal state lives in `lib/useTasks.ts`, a hand-rolled external store built on `useSyncExternalStore` (`lib/useTasks.ts:79`).
- Persistence is browser-only: `lib/storage.ts:3` defines the `burj-goal:v1` localStorage key.
- There is no backend, API route, database, auth, or environment configuration (`next.config.ts`, `package.json`).
- Mutations re-read persisted data, write, and only then update the in-memory cache (`lib/useTasks.ts:51`).
- A cross-tab `storage` listener refreshes state when another tab writes or clears storage (`lib/useTasks.ts:22`).
- The server snapshot is a stable empty array to keep hydration consistent (`lib/useTasks.ts:62`).
- Playwright is the only test framework; e2e runs against a production build on port 3001 (`playwright.config.ts`).

```text
TaskForm / TaskList --mutations--> useTasks --read/write--> localStorage (burj-goal:v1)
                                      |  storage event
                                      +<------------------ other tabs
                                      |
                                      +--tasks--> Tower --> Floor (data-floor)
```

## User journeys

1. **First visit / empty tower** — `GoalApp` reads an empty list; `TaskList` shows onboarding copy, `Tower` shows foundation stubs, caption reads `Foundation ready — add your first goal` (`components/TaskList.tsx:18`, `components/Tower.tsx:123`).
2. **Add a goal** — type in `New goal`, submit `Add floor`; the title is trimmed, rejected if blank, persisted, and the input clears. The new goal appears in the list and as the top floor (`components/TaskForm.tsx:19`, `lib/useTasks.ts:82`).
3. **Complete / reopen** — toggling the goal button flips `status`, which lights or darkens the floor and updates the `N of M floors lit` caption (`components/TaskList.tsx:83`, `lib/useTasks.ts:103`, `components/Tower.tsx:123`).
4. **Delete a goal** — `Remove` deletes and reindexes remaining `order` values; deleting the last goal returns to the empty state (`components/TaskList.tsx:116`, `lib/useTasks.ts:113`).
5. **Reload** — goals and statuses reload from localStorage; wiping storage returns to empty (`tests/e2e/goals.spec.ts:108`).
6. **Multiple tabs** — writes in one tab are picked up by other tabs; a mutation re-reads storage so concurrent adds do not clobber each other (`lib/useTasks.ts:22`, `tests/e2e/multitab.spec.ts:5`).
7. **Storage failure** — if `setItem` throws, the mutation reports failure, memory is not updated, and `TaskForm` keeps the unsaved input (`lib/storage.ts:22`, `components/TaskForm.tsx:22`, `tests/e2e/persist-failure.spec.ts:5`).
8. **Long title** — a clipped title reveals `Show more`; expanding shows the full title and changes the control to `Show less` (`components/TaskList.tsx:60`, `tests/e2e/goals.spec.ts:29`).

## Feature inventory

| ID | Feature | User-visible behavior | Implementation | State/persistence impact | Tests |
|----|---------|-----------------------|----------------|--------------------------|-------|
| F-01 | Goal creation and validation | Add a trimmed, non-blank goal; input capped at 120 chars; submit disabled while blank; input clears only on success | `components/TaskForm.tsx:19`, `components/TaskForm.tsx:40`, `lib/useTasks.ts:82` | Writes new `Task` with `status: "open"`, `createdAt`, next `order` | `goals.spec.ts:17`, `goals.spec.ts:4` |
| F-02 | Complete / reopen goal | Clicking the goal toggles open ↔ done; strikethrough and lamp state follow; `aria-pressed` reflects done | `components/TaskList.tsx:83`, `lib/useTasks.ts:103` | Rewrites matching task `status`; persisted | `goals.spec.ts:64` |
| F-03 | Delete goal and reindex | `Remove` deletes the floor; remaining floors keep contiguous numbering; last delete returns to empty | `components/TaskList.tsx:116`, `lib/useTasks.ts:113` | Filters, sorts by `order`, rewrites `order` to `0..n-1`; persisted | `goals.spec.ts:86` |
| F-04 | Persistence across reload | Goals and statuses survive reload; storage wipe resets the tower | `lib/storage.ts:5`, `lib/storage.ts:22`, `lib/useTasks.ts:39` | Reads/writes `burj-goal:v1`; malformed records dropped | `goals.spec.ts:108` (reload only; validation untested) |
| F-05 | Cross-tab synchronization | Adding in one tab appears in another; concurrent adds are merged | `lib/useTasks.ts:22`, `lib/useTasks.ts:28`, `lib/useTasks.ts:51` | Re-reads storage on `storage` events and before mutations | `multitab.spec.ts:5` |
| F-06 | Failed-write resilience | When persistence fails, the unsaved goal is not shown and prior goals remain; the input is kept for retry | `lib/storage.ts:28`, `lib/useTasks.ts:54`, `components/TaskForm.tsx:23` | Memory cache updated only after a successful save | `persist-failure.spec.ts:5` |
| F-07 | Long-title expand / collapse | Clipped titles show `Show more`; expanding reveals the full title and offers `Show less` | `components/TaskList.tsx:53`, `components/TaskList.tsx:64`, `components/TaskList.tsx:99` | View-only local state; no task/persistence change | `goals.spec.ts:29` |
| F-08 | Floor ordering and numbering | List shows newest/highest order first as `F{n}`; tower stacks highest order at the top; lower floors are broader | `lib/useTasks.ts:122`, `components/TaskList.tsx:26`, `components/Tower.tsx:30`, `components/Tower.tsx:93` | Derived from `Task.order`; no extra storage | `goals.spec.ts:86` (partial) |
| F-09 | Tower geometry | Facade tapers from full width at the base to ~50% at the crown; crown height clamped; empty tower uses three stubs | `components/Floor.tsx:17`, `components/Floor.tsx:53`, `components/Tower.tsx:33`, `components/Tower.tsx:75` | Pure render from task count/order | None |
| F-10 | Deterministic window lighting | Done floors light most panes with warm/bright/curtained variation; open floors are mostly dark with occasional embers | `components/Floor.tsx:26`, `components/Floor.tsx:39`, `components/Floor.tsx:76` | Derived from `status`, `index`, pane index; no storage | None |
| F-11 | Empty / foundation state | Empty list shows onboarding copy, three foundation stubs, and a foundation caption | `components/TaskList.tsx:18`, `components/Tower.tsx:23`, `components/Tower.tsx:123` | None | `goals.spec.ts:4` |
| F-12 | Lit-floor summary caption | Caption reads `N of M floors lit`, or the foundation message when empty | `components/Tower.tsx:32`, `components/Tower.tsx:123` | Derived; no storage | `goals.spec.ts:17`, `goals.spec.ts:64` |
| F-13 | Responsive layout | Single column below 900px; two columns with a taller tower at ≥900px; floor heights and tower scale adjust | `components/GoalApp.module.css:159`, `components/Tower.module.css:369`, `components/Floor.module.css:201` | None | None |
| F-14 | Reduced-motion support | Sky, beacon, floor-grow, and pane-light animations stop under `prefers-reduced-motion` | `components/GoalApp.module.css:177`, `components/Tower.module.css:402`, `components/Floor.module.css:212` | None | `readme.spec.ts:39` emulates it |
| F-15 | Version badge | Bottom-corner badge shows `v{package.json.version}` | `components/GoalApp.tsx:7`, `components/GoalApp.tsx:48` | Read-only from `package.json` | None |
| F-16 | Accessibility and test contract | Landmarks, labels, list semantics, toggle/delete/expand aria labels, `data-floor`, floor `title` | `components/TaskForm.tsx:29`, `components/TaskList.tsx:29`, `components/TaskList.tsx:87`, `components/Floor.tsx:69` | None | Used throughout e2e |
| F-17 | Atmosphere and city scene | Night sky, drifting stars/haze, eight skyline blocks, spire/lantern, podium/lobby/plaza, contact shadow | `components/GoalApp.tsx:19`, `components/Tower.tsx:12`, `components/Tower.tsx:61`, `components/Tower.tsx:99` | Decorative, `aria-hidden` | None |
| F-18 | Client boot and hydration | Server renders an empty snapshot; the client adopts localStorage after hydration | `lib/useTasks.ts:62`, `lib/useTasks.ts:80`, `app/page.tsx:1` | Stable empty server snapshot avoids hydration mismatch | Indirectly all e2e |

## Data and state contracts

- **Task schema** (`lib/types.ts:3`): `{ id: string; title: string; status: "open" | "done"; createdAt: number; order: number }`.
- **Storage key** (`lib/storage.ts:3`): `burj-goal:v1`. Changing the shape should be treated as a schema change; `loadTasks` validates every record via `isTask` (`lib/storage.ts:34`).
- **Read behavior**: missing key, invalid JSON, non-array data, or failed parse returns `[]`; individual invalid records are filtered out (`lib/storage.ts:5`).
- **Write behavior**: `saveTasks` returns `false` on quota/private-mode failures instead of throwing (`lib/storage.ts:22`).
- **Mutation contract** (`lib/useTasks.ts:51`): re-read latest storage → apply recipe → save → update `memoryTasks` → notify listeners. A failed save leaves memory unchanged and returns `false`.
- **Add** (`lib/useTasks.ts:82`): trims, rejects blank, assigns `order = 0` or `max(order) + 1`, `createdAt = Date.now()`, and a UUID with a timestamp/random fallback.
- **Toggle** (`lib/useTasks.ts:103`): flips `status` for the matching id; unknown ids are a no-op write.
- **Delete** (`lib/useTasks.ts:113`): removes the id, sorts by `order`, then renumbers `0..n-1`.
- **Cross-tab** (`lib/useTasks.ts:22`): the listener ignores other storage areas and unrelated keys; `key === null` (another tab calling `clear()`) resyncs.
- **Server snapshot** (`lib/useTasks.ts:62`): `EMPTY_TASKS` is a module constant and must stay stable; returning a fresh `[]` would break `useSyncExternalStore`.
- **Derived ordering**: `useTasks` returns ascending `order`; `TaskList` and `Tower` sort descending for display. `Floor` receives `index = total - 1 - visualIndex`, so `data-floor=1` is the widest base floor.

## UI and visual system

- **Tower mapping**: one `Floor` per task, ordered by `order` descending (`components/Tower.tsx:30`, `components/Tower.tsx:89`).
- **Facade taper**: `facadeWidth(index, total) = (1 - (index/(total-1))^1.65 * 0.5) * 100`, full width for a single floor (`components/Floor.tsx:17`).
- **Pane grid**: columns clamp to 5–12 based on width; rows are 3 up to 6 floors, 2 up to 10, then 1 (`components/Floor.tsx:54`).
- **Pane lighting**: deterministic hash `(index*17 + pane*5) % 13` selects curated pane classes; done floors get curtained/dark/bright/warm/lit, open floors get mostly dark plus ember panes (`components/Floor.tsx:26`).
- **Animation**: floors grow in with a 45 ms per-floor delay; panes stagger by 40 ms; all visual animations are disabled for reduced motion (`components/Floor.tsx:60`, `components/Floor.module.css:1`, `components/Floor.module.css:212`).
- **Empty state**: `--stories: 3` and three stub floors at 60/76/92% width; crown defaults to 24% (`components/Tower.tsx:23`, `components/Tower.tsx:33`).
- **Caption**: `0 of 0` is never shown; empty uses the foundation copy (`components/Tower.tsx:123`).
- **Layout**: goal panel and tower share a max-width grid that becomes two columns at 900px (`components/GoalApp.module.css:159`).
- **Accessibility**: `h1` brand, labeled form and list, `aria-pressed` toggles, per-goal `aria-label`s, `aria-expanded`/`aria-controls` on the expand control, `aria-label="Goal tower"`, and `data-floor` hooks (`components/TaskList.tsx:87`, `components/TaskList.tsx:104`, `components/Tower.tsx:44`, `components/Floor.tsx:70`).

## Test coverage map

| Spec | Covers |
|------|--------|
| `tests/e2e/goals.spec.ts` | F-01, F-02, F-03, F-04, F-07, F-11, F-12, parts of F-08 and F-16 |
| `tests/e2e/multitab.spec.ts` | F-05 (concurrent adds only) |
| `tests/e2e/persist-failure.spec.ts` | F-06 |
| `tests/screenshots/readme.spec.ts` | Seeded demo render, caption, README image; emulates reduced motion (F-14 indirectly) |

**Not directly tested:** 120-character limit, malformed-record filtering, cross-tab toggle/delete/clear, `order` reindexing values, `F{n}` labels, facade taper/geometry, pane-light determinism, responsive breakpoints, reduced-motion CSS beyond emulation, version badge, hydration behavior.

## Gaps and risks

- **No unit/component tests.** All verification is browser e2e; pure functions (`facadeWidth`, `paneKind`, `isTask`) have no direct tests.
- **No CI workflows.** `.github/` does not exist, so lint/typecheck/e2e are manual.
- **No typecheck script.** `npx tsc --noEmit` is the only path; `next build` is the effective type gate.
- **Docs drift.** `tests/README.md` and `docs/architecture.md` do not mention expand/collapse or `persist-failure.spec.ts`.
- **Duplicate Playwright package.** `package.json` lists `playwright` under dependencies and `@playwright/test` under devDependencies; only `@playwright/test` is used by tests.
- **Local-only by design.** Each browser profile has its own tower; no account, export, or cross-device sync. Clearing site data deletes goals.
- **Exact version coupling.** The UI imports `package.json`; use `npm version patch` rather than hand-editing one file.

## Extension points

- **New goal mutation** — extend `useTasks` in `lib/useTasks.ts`, update `isTask` in `lib/storage.ts:34`, and add the field to `SeedTask` in `tests/pages/goal-page.ts`.
- **New task field** — update `lib/types.ts`, the storage validator, seeded test data, and any display in `TaskList`/`Tower`.
- **New visual floor state** — extend `PaneKind`/`PANE_CLASS` and `paneKind` in `components/Floor.tsx`, add CSS in `components/Floor.module.css`, and assert via `[data-floor="N"]`.
- **New summary metric** — derive it in `components/Tower.tsx` (caption) or `GoalApp` and add a page-object accessor in `tests/pages/goal-page.ts`.
- **New page-level UI** — compose it in `components/GoalApp.tsx`; keep persistence out of components.
- **New e2e coverage** — add specs under `tests/e2e/` using `openApp` from `tests/fixtures/test.ts`; seed via `gotoWithTasks` and avoid persistent storage-clearing init scripts.

## Glossary

- **Floor** — one goal rendered as a tower level; `data-floor` is its 1-based position from the base.
- **Order** — numeric stacking key; ascending in state, descending in the list/tower display.
- **Open / done** — task status values; done floors light their windows and are struck through in the list.
- **Lit** — a done goal, counted in the `N of M floors lit` caption.
- **Crown** — tapered top section above the highest floor, sized from the top floor's facade width.
- **Podium** — lobby/terrace/plaza rendering below the shaft; decorative only.
- **Foundation** — empty-tower state with three stubs and the onboarding caption.
