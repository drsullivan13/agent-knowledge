## Exercise Harbor's first-week fulfillment without calling real offices
**Date:** 2026-11-29
**Context:** HarborMobile, Deno, PostgreSQL, iOS
**Tags:** harbor, dispatch, attendance, qa, postgres

### Problem / Observation

A test that stops when the agency accepts a booking misses failures in the subsequent attendance call. The family and agent may also have different views if only one client is exercised.

### Resolution / Insight

Use the open-market transport fixture to exercise two distinct calls. Verify the booking readback, the later office attendance report, duplicate callbacks, and the family's independent report. Use a loopback PostgREST and the SDK test for cross-family isolation and immediate revocation.

### Commands / Code

From the HarborMobile checkout:

```sh
deno test --allow-read --allow-env --allow-net=127.0.0.1,localhost scripts/first-week-qa/open_market_test.ts
# With a local Supabase stack and its SUPABASE_ANON_KEY:
deno test --allow-read --allow-env --allow-net=127.0.0.1,localhost supabase/tests/agent_integration_test.ts
```
