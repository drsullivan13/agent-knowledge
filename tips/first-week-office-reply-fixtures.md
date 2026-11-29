## Bind a multi-shift office reply fixture to the leased shift

**Date:** 2026-11-29
**Context:** Harbor First Week, PostgreSQL worker, Deno loopback QA
**Tags:** harbor, postgres, idempotency, leases, office-replies, regression

### Problem / Observation

Multiple shifts for the same provider can share a ready timestamp. The allocator may claim either one. A fixture which sends the returned job ID with the first shift from the family projection can randomly exercise a stale-reply denial.

### Resolution / Insight

Take the shift ID from the leased job. Test an intentionally mismatched shift in a separate negative fixture. Keep the stale callback check under the case lock, after exact idempotency replay and before writes.

### Commands / Code

```sql
v_claim := public.first_week_worker('claim_jobs', jsonb_build_object('worker_id','fixture','limit',1));
-- Supply both values from this same lease when composing the reply.
-- v_claim -> 'jobs' -> 0 ->> 'job_id'
-- v_claim -> 'jobs' -> 0 ->> 'shift_id'
```

```sh
cd /Users/dansullivan/Documents/ChatGPT/Elder/HarborMobile
deno test --no-lock --allow-read --allow-net=127.0.0.1 scripts/first-week-qa/open_market_test.ts
```
