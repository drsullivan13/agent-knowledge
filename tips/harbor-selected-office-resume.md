## Verify a saved office choice without giving ChatGPT its name
**Date:** 2026-11-30
**Context:** Harbor care-week MCP, ChatGPT
**Tags:** Harbor, MCP, QA

### Problem / Observation

A draft can have selected offices before an inquiry exists. Names on pending replies and booked shifts cannot identify that choice.

### Resolution / Insight

Keep every selected office ID. Resolve display names by exact catalog ID in the original selection order. To verify the consumer path, start a fresh ChatGPT conversation with Harbor First Week, grant only care-week read, find the pilot by town and date, then ask which office was picked and whether anyone agreed to come. Compare the answer with preferred_provider_ids, outreach job count and booked shift count.

### Commands / Code

From the web repository:
```sh
node_modules/.bin/tsx --test tests/mcp-first-week-readback.test.ts tests/mcp-account-tools.test.ts
```

For a saved ID missing from the catalog, signed detail includes `unresolved_preferred_provider_ids`. Only an empty raw `preferred_provider_ids` selection permits directory search, which also needs a saved service ZIP. Test both the unknown-only and mixed cases in the readback suite above.
