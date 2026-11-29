## Test actual office actions after the consultation panel opens
**Date:** 2026-11-29
**Context:** Harbor iOS and web
**Tags:** consultation, QA, booking, callback, MCP

### Problem / Observation
A signed-in test can find the correct agency and an expanded contact panel while the scheduling component still renders nothing for an office without a connected scheduler. Reaching a panel is weaker evidence than verifying an actionable control.

### Resolution / Insight
For a ZIP-specific office, assert the reviewed callback URL or tel target in the loaded panel. For a supported booking pilot without a ZIP, assert its exact office-specific authorization, one POST after consent, the pending receipt, then confirmed only after a matching synthetic office response. Record time to authorization independently from the office response. Omitted ZIP is allowed only for the registered booking pilots.

### Commands / Code
```sh
node_modules/.bin/tsx --test tests/consultation-review.test.ts tests/dashboard-account.test.ts
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' 'https://eldercare-concierge-one.vercel.app/dashboard?office=north-jersey-hp-hp0054400'
```
