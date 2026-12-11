---
description: Audit dependencies and toolchain consistency
agent: build
---

Read and execute `ai-knowledge/requests/dependency-audit.request.md` exactly as written.

- Treat its `writes` list as the only permitted file changes.
- Do not install, upgrade, remove, or edit dependency files.
- When finished, update the `dependency-audit.request.md` row in
  `ai-knowledge/requests/README.md` with the current short commit and date, and
  recompute its status using the freshness rule in that catalog.
- Report the files changed and the top risk.
