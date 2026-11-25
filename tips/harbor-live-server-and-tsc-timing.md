## Find the live Harbor dev server and give full tsc minutes
**Date:** 2026-11-25
**Context:** Harbor local verification (Next.js 16.4.6, TypeScript 5)
**Tags:** harbor, nextjs, dev-server, tsc, typecheck, agent-browser, verification

### Problem / Observation

During live QA the checkout's dev server moved ports across runs (3000, then 3317, then 4319). A stale dev server left the dashboard stuck on "Opening your care workspace…" forever (no console errors) while a concurrent `next build` ran in the same checkout; a newer server instance on another port rendered fine. Separately, `./node_modules/.bin/tsc --noEmit` exceeded 120s and 180s timeouts (killed as TIMEOUT), but the same command with a generous timeout finished cleanly in about 4 minutes, exit 0.

### Resolution / Insight

Never assume the port. Discover the live listener and target it. A stuck "Opening your care workspace…" loading screen means the dev server is unhealthy mid-rebuild, not that the app regressed; find the newer server instance instead of debugging the page. Treat full Harbor type checks as a multi-minute job: use the direct binary (npm wrappers add overhead) and a timeout of 240-300s, and don't mistake a silent long run for a hang.

### Commands / Code

```sh
# Find the current app server for the checkout
lsof -nP -iTCP -sTCP:LISTEN | grep -iE 'node|next'
lsof -a -p <pid> -d cwd   # confirm it serves this checkout

# Full type check (expect ~4 min on 8 GB Mac under concurrent load)
cd <checkout> && ./node_modules/.bin/tsc --noEmit   # allow 300s; exit 0 with no output

# Live UI verification without Playwright server management
AGENT_BROWSER_SESSION=harbor-qa agent-browser open 'http://127.0.0.1:<port>/dashboard?demo=1'
agent-browser wait --text 'Find in-home care'
agent-browser snapshot -i
# Request-mode e2e against the live server (no build/start needed)
PLAYWRIGHT_BASE_URL=http://127.0.0.1:<port> ./node_modules/.bin/playwright test tests/e2e/<spec> --grep '<name>' --output=/private/tmp/<owned-dir>
```
