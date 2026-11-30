## Replay an office offering a different day
**Date:** 2026-11-29
**Context:** Harbor first-week office replies
**Tags:** harbor, first-week, counteroffer, retry, qa

### Problem / Observation

The worker's quote operation assumes the office has acknowledged the requested shift. Recording a different day as a quote would misrepresent its availability.

### Resolution / Insight

Use the signed reply operation with outcome alternate_day. The worker records terms_mismatch through the existing record_response RPC, preserving requested_day and alternate_day. Duplicate identical replies return the recorded result. In a disposable two-office case, assert that the family's Saturday shift remains searching until the other office explicitly commits, then compare each job to the fixture delivery ledger.

### Commands / Code

From HarborMobile run:

```sh
deno test --no-lock --allow-net=127.0.0.1 --allow-read scripts/first-week-qa/workflow_test.ts
```
