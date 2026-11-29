## Verify Harbor consultation previews
**Date:** 2026-11-29
**Context:** Harbor website and MCP consultation tools
**Tags:** harbor, mcp, booking, preview

### Problem / Observation

The public office preview, private scheduler availability and confirmed booking have different evidence and input requirements. An office's statewide marketing statement does not establish address-level coverage.

### Resolution / Insight

Check the public planner's routes first. Only a reviewed office and ZIP receive actionable booking routes. For connected schedulers, a signed-in family can preview a time window with providerId, startTime and endTime. Use ISO timestamps with offsets. POST /api/consultations?preview=1 is the read path. An unrecognized or repeated query parameter must fail before scheduling.

### Commands / Code

From the web checkout, run:

```sh
node_modules/.bin/tsx --test tests/mcp-public-consultation.test.ts tests/consultation-ledger.test.ts tests/linked-consultations-ui.test.ts tests/mcp-account-tools.test.ts
```
