## Verify first-week status across the office and assistant
**Date:** 2026-11-29
**Context:** Harbor iOS workflow and first-party website MCP
**Tags:** harbor, mcp, attendance, postgres, first-week

### Problem / Observation

A recovering shift can retain proposed clock times and independent evidence while Harbor searches for replacement care. A booked shift can also have an agency attendance report without family or independent confirmation.

### Resolution / Insight

Interpret booking status, visit status and evidence source together. Only calculate the booked interval from two ordered, offset-qualified recorded instants on a booked shift. The coverage cutoff belongs to the shift and differs from the outstanding office's review deadline. For cross-repository QA, replay the signed phone fixture's pending and booked status snapshots through the registered MCP tool. Preserve synthetic provider IDs when the catalog has no matching office name.

### Commands / Code

In HarborMobile, exercise the transactional path locally:

```sh
deno test --no-lock --allow-read --allow-net=127.0.0.1 --filter 'signed office date proposal' scripts/first-week-qa/open_market_test.ts
```

In the website repository, exercise time interpretation and the account-scoped MCP registration:

```sh
node_modules/.bin/tsx --test tests/mcp-first-week-readback.test.ts tests/mcp-account-tools.test.ts tests/account-workspace-api.test.ts
```
