---
description: Audit documentation drift against code and config
agent: build
---

Read and execute `ai-knowledge/requests/docs-drift.request.md` exactly as written.

- Treat its `writes` list as the only permitted file changes.
- Do not edit the documents under review or any application code, except for
  the catalog row.
- When finished, update the `docs-drift.request.md` row in
  `ai-knowledge/requests/README.md` with the current short commit and date, and
  recompute its status using the freshness rule in that catalog.
- Report the files changed and the highest-severity finding.
