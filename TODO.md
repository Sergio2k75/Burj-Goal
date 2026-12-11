# TODO list

- [ ] Make the npm Playwright tests work offline
  - Problem: running `npm run test:e2e` fails when the environment is offline.
  - Error:
    ```text
    [WebServer] Error: next/font: error:
    [WebServer] Failed to fetch Outfit from Google Fonts.
    [WebServer] If you are offline or behind a proxy, self-host the font with next/font/local, or set HTTP_PROXY/HTTPS_PROXY so Next.js can reach fonts.googleapis.com.
    [WebServer]
    [WebServer] Import trace:
    [WebServer]   Server Component:
    [WebServer]     [next]/internal/font/google/outfit_ffcb2779.module.css
    [WebServer]     [next]/internal/font/google/outfit_ffcb2779.js
    [WebServer]     ./app/layout.tsx

    [WebServer]     at ignore-listed frames

    Error: Process from config.webServer was not able to start. Exit code: 1
    ```
  - Goal: self-host the font with `next/font/local` or configure the required proxy variables so the tests can run without external network access.

- [ ] Preserve goals that `loadTasks` drops
  - Problem: `loadTasks` (`lib/storage.ts`) returns `[]` when the payload fails to parse or is not an array, and silently drops individual records that fail `isTask`. Either way the next `mutateTasks` write persists only what survived, so one bad payload or one outdated record can erase floors.
  - Goal: before returning, copy the raw payload to a backup key (for example `burj-goal:v1:corrupt`) whenever parsing fails **or** any record is filtered out; still return the valid records, with a recoverable notice naming how many goals were skipped; cover both cases with seeded e2e specs.
  - Policy: T-03, T-02, D-08.

- [ ] Deploy to Vercel via CI/CD
  - First step: deploy manually to understand the process.
  - Next: automate the deployment workflow and validate the CI/CD flow.