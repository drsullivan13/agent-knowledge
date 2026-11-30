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

### Returning with a town and an exact week start

Call the signed `harbor_get_first_weeks` tool with `{"town":"Chatham","starts_on":"2026-12-05"}` when the family identifies the first day of its saved week. With one match the existing care detail includes the selected office and shift status. With multiple matches, only matching summaries are returned and the family can distinguish them. If an older assistant instead lists weeks and asks for a second tool approval to fetch the case ID, inspect its installed schema. A current catalog lists case_id, town, starts_on and offset. Treat a shift date alone as distinct from the plan start date.

### Separate readback and start fixtures

The hosted Chatham December 5, 2026 pilot draft has draft-only terms. Use it to verify selected-office identity, the requested Saturday window, and a read-only handoff. For start or backup-office rehearsals use a separate disposable case whose terms authorize the intended activity. Verify public directory research via `find_care({"zip":"07928","limit":10})` and compare provider_id `north-jersey-hp-hp0104400`, its coverage_source and first_visit.source_url with Muse's answer. A stale installed connector can require reauthentication even when the deployed public tool serves that same query anonymously.
