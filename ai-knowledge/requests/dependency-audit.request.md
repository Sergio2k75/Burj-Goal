---
id: dependency-audit
title: Audit dependencies and toolchain
description: Report dependency health, overlaps, and script/config consistency without upgrading.
output: ai-knowledge/reports/dependency-audit.md
writes:
  - ai-knowledge/reports/dependency-audit.md
  - ai-knowledge/requests/README.md
cadence: monthly and before release
triggers:
  - package.json or lockfile changes
  - release
watch:
  - package.json
  - package-lock.json
  - next.config.ts
  - playwright.config.ts
  - eslint.config.mjs
  - tsconfig.json
---

# Request: audit dependencies and toolchain

Report the repository's dependency and toolchain health. Do not upgrade,
install, or remove anything. Write only the paths in the `writes` frontmatter
(the report and its catalog row).

## Steps

1. Read `package.json` and the top-level entries in `package-lock.json`.
2. Run `npm ls --depth=0`. If it fails, record the exact error; do not repair it.
3. Try `npm outdated --json` and `npm audit --json`. Network access may be
   unavailable; record failures as findings and never substitute guesses.
4. Check that declared packages are actually used (`rg` imports/configs) and that
   packages with overlapping roles are not duplicated.
5. Check scripts against configs: ports, test commands, lint/typecheck coverage.

## Required output structure

1. **Header** — verified commit (`git rev-parse --short HEAD`), date, and which
   commands succeeded or failed.
2. **Direct dependencies** — table:
   `Package | Declared | Type | Role | Used by | Notes`.
   `Type` is runtime or dev. `Used by` cites the importing/config file.
3. **Duplicates and overlaps** — packages providing the same capability, or the
   same capability declared in both runtime and dev.
4. **Outdated and advisories** — only from command output. Include the command,
   exit status, and timestamp; omit this section if the checks could not run.
5. **Script and config consistency** — mismatches between `package.json` and
   Playwright/Next/TypeScript/ESLint config (ports, file globs, ignored paths).
6. **Risks and recommendations** — smallest corrective step per item, marked
   `do-not-auto-apply`. No version numbers invented.

## Rules

- Do not run `npm install`, `npm update`, `npm audit fix`, or edit the lockfile.
- Never invent vulnerability, version, or network data.
- Distinguish "declared" from "actually imported".
- Treat command failures and unavailable network as reportable findings.
- No generic dependency hygiene advice.

## Definition of done

- Every package in `package.json` appears in the dependency table.
- Every claim cites `package.json`, the lockfile, a command output, or a source
  file.
- No dependency, lockfile, or config file was modified.
