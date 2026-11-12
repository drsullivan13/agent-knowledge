## Run Harbor browser checks with installed Chrome
**Date:** 2026-11-12
**Context:** Harbor Playwright on macOS
**Tags:** harbor, playwright, chromium, chrome, macos, testing

### Problem / Observation

Playwright 1.65 expected a missing `chromium_headless_shell-1254` executable. The installed Google Chrome worked for independent dashboard inspection. The project already supports an executable override in `scripts/lib/chromium.mjs`.

An isolated Next.js build also type-checks the test imports. Copying only application code and dependencies fails when tests import retained `research/` JSON and `supabase/` TypeScript.

### Resolution / Insight

Use the existing executable override instead of changing configuration or downloading another browser. Include `research/` and `supabase/` in an isolated validation checkout. Keep its build directory separate from a shared running server.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4317 \
npm run test:e2e -- --reporter=list --output=/tmp/harbor-owned-e2e-results
```

Use an agent-owned output directory to avoid replacing existing user test artifacts. Start the matching production build on the selected loopback port first.
