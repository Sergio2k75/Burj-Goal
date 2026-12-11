---
id: test-coverage
title: Map test coverage and gaps
description: Map implemented behavior to Playwright specs and propose missing tests.
output: ai-knowledge/test-coverage.md
writes:
  - ai-knowledge/test-coverage.md
  - ai-knowledge/requests/README.md
cadence: after behavior or spec changes
triggers:
  - new or changed Playwright spec
  - new user-visible behavior
  - release
watch:
  - app/**
  - components/**
  - lib/**
  - tests/**
  - ai-knowledge/feature-map.md
---

# Request: map test coverage and gaps

Map implemented behavior to the Playwright suite, identify untested behavior, and
propose concrete missing tests. This is a read-only audit: do not add or modify
tests. Write only the paths in the `writes` frontmatter (the coverage map and
its catalog row).

## Read first

- `tests/e2e/*.spec.ts`, `tests/pages/goal-page.ts`, `tests/fixtures/test.ts`,
  `tests/screenshots/readme.spec.ts`
- `playwright.config.ts`, `playwright.screenshot.config.ts`, `tests/README.md`
- `ai-knowledge/feature-map.md` (use its `F-xx` IDs when it exists)
- `app/`, `components/`, `lib/` for the behavior being mapped

## Required output structure

1. **Header** — verified commit (`git rev-parse --short HEAD`), date, scope.
2. **Coverage matrix** — columns:
   `Behavior | Feature ID | Spec | Coverage | Evidence`.
   Coverage values: `direct`, `indirect`, `none`.
3. **Risk-ranked gaps** — highest user/data impact first. For each gap include:
   - what is untested and why it matters
   - a suggested test title
   - preconditions and steps
   - assertions, using accessible selectors or `[data-floor="N"]`
4. **Suite mechanics** — how fixtures, page objects, storage seeding, and port
   isolation work; note anything that makes tests brittle or expensive.
5. **Deliberately untested** — visual-only or low-value behavior, with a one-line
   reason. Do not pad the gap list with these.

Cover at minimum (add more from the feature map if present):

- blank/whitespace submission and the 120-character limit
- malformed or partial localStorage records
- cross-tab toggle, delete, and `Storage.clear()`
- `order` reindexing and `F{n}` numbering after deletion
- failed-write retry behavior
- expand/collapse of clipped titles
- version badge and empty-state caption
- responsive breakpoints and reduced motion (note if only visual)

## Rules

- `direct` only when a spec asserts the behavior; navigating to a page is not
  coverage.
- Cite the spec file and line for every `direct` or `indirect` claim.
- Do not claim a requirement is tested because the feature exists.
- Mark deductions `[inferred]`.
- Do not edit tests, app code, or config.
- No generic testing advice; every proposed test must name exact selectors and
  expected values.

## Definition of done

- Every behavior in `tests/e2e` is represented in the matrix.
- Every gap has a risk rationale and a runnable test proposal.
- Feature IDs match `ai-knowledge/feature-map.md` when that file exists.
- No test or application file was modified.
