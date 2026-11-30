## Check the care week follow-up time in both views
**Date:** 2026-11-30
**Context:** Harbor PostgreSQL and first-week MCP readback
**Tags:** Harbor, QA, Postgres, MCP

### Problem / Observation

A quote can bring the family's next update forward from the stored case reminder. Reading the stored timestamp in a list while displaying the derived reminder on the detail page produced different promises for the same case. The MCP account tool uses the same family RPC as Plan.

### Resolution / Insight

Project next_action and next_update_at together from the case detail for active and needs-attention list items. In a disposable case set the stored reminder later than the calculated quote review. Assert overview/detail equality before and after carrier acceptance, plus an empty list for another owner.

### Commands / Code

Run in the Harbor iOS checkout:

```sh
deno test --no-lock --allow-net=127.0.0.1 --allow-read scripts/first-week-qa/workflow_test.ts
```
