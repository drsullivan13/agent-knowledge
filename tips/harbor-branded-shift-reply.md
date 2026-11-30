## Replay the office price through the signed first-week form
**Date:** 2026-11-29
**Context:** Harbor iOS repository, website reply route, Supabase Edge dispatch
**Tags:** harbor, office, price, browser, signed-reply

### Problem / Observation

The default Supabase Edge host rewrites HTML content types. A loopback browser run on an Edge handler alone cannot prove the hosted office page renders. A separate error can arise if an office enters dollars on a form that expects integer cents.

### Resolution / Insight

Use the Harbor web origin for the office's first-week email fragment and keep the Twilio callback on the configured dispatch origin. Keep the signed reply body on the server-to-server POST. Exercise the browser branch with run permission and compare the exact stored cents before API replay.

### Commands / Code

With agent-browser on PATH and Chrome installed, run from the iOS checkout:

```sh
AGENT_BROWSER_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' \
deno test --no-lock --allow-read --allow-net=127.0.0.1 --allow-run=agent-browser scripts/first-week-qa/workflow_test.ts
```

A normal USD 180.25 commitment should yield 18025 cents and the same receipt on replay. Use a public token-free GET for hosted HTML headers. A disabled dispatcher returns 503 for a preview; do not interpret that as an office acknowledgment.
