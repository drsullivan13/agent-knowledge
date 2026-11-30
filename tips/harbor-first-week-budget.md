## Verify the remaining budget after visit recovery
**Date:** 2026-11-30
**Context:** Harbor first-week database, iOS Plan and signed MCP readback
**Tags:** budget, recovery, first-week, MCP, SwiftUI

### Problem / Observation

A missed visit can clear the booking and retain an independently resolved cost. Adding the current shift prices misses that cost.

### Resolution / Insight

Use remaining_budget_cents from the case detail. For a breakdown preserve the independent booked_total_cents and incurred_total_cents. Missing values mean the source did not supply a total. Zero is a valid value.

### Commands / Code

In harbor-ios, replay the controlled phone booking and recovery:

```sh
deno test --no-lock --allow-read --allow-net=127.0.0.1 --filter='open-market ZIP' scripts/first-week-qa/open_market_test.ts
```

In eldercare-concierge check that the detail projection preserves all three totals:

```sh
node_modules/.bin/tsx --test tests/mcp-first-week-readback.test.ts
```
