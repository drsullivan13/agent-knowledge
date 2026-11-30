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

For a family/agent parity check in that same replay, read status first through first_week as the family, then through first_week_agent with an approved read grant. Compare pending_office_reply (owner, office, shift and review time) before commitment and shifts after commitment. Revoke the grant and verify the next agent read returns HTTP 403. The dispatch worker closes a sent reply at the earlier of its 18-hour window and the shift cutoff. The status field describes Harbor’s review deadline, not an office promise.

The same workflow test now exercises a Saturday office commitment above the family’s approved cap. Check budget_choice on the family status after the first reply, submit change at the current revision, and verify the earlier signed reply returns 409. Only a fresh commitment on the updated inquiry can book the shift. The iOS terms editor must default to the current approved limit. The quote-specific review action can prefill the suggested limit.

To reproduce a withdrawal during staggered outreach in the disposable workflow test, start a Saturday case with two authorized offices, reserve one job with first_week_worker('claim_jobs') using limit 1, then run the normal tick to deliver the other inquiry. Withdraw through the family RPC, restart the handler, retry the delivered office's signed offer and heartbeat the reserved job. Expect reply window closed (409), stale_or_inactive_claim, no backup carrier request, and a withdrawn shift.
