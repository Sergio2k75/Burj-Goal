---
description: Map Playwright coverage and list missing tests
agent: build
---

Read and execute `ai-knowledge/requests/test-coverage.request.md` exactly as written.

- Treat its `writes` list as the only permitted file changes.
- Do not add or modify tests or application code.
- When finished, update the `test-coverage.request.md` row in
  `ai-knowledge/requests/README.md` with the current short commit and date, and
  recompute its status using the freshness rule in that catalog.
- Report the files changed and the count of untested behaviors.
