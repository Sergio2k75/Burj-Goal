---
description: Refresh the Burj-Goal feature map
agent: build
---

Read and execute `ai-knowledge/requests/feature-map.request.md` exactly as written.

- Treat its `writes` list as the only permitted file changes.
- Do not modify application code, tests, config, or docs other than the
  catalog row.
- When finished, update the `feature-map.request.md` row in
  `ai-knowledge/requests/README.md` with the current short commit and date, and
  recompute its status using the freshness rule in that catalog.
- Report the files changed and a one-line freshness summary.
