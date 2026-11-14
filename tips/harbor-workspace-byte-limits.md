## Check workspace bytes before PostgreSQL expands the revision
**Date:** 2026-11-14
**Context:** Harbor account workspace and JSONB storage
**Tags:** harbor, supabase, postgres, jsonb, workspace, payload, timestamps

### Problem / Observation

A valid near-limit workspace can grow after the API replaces an incoming timestamp with the database revision. JSONB text also adds spaces absent from compact JSON. A write can succeed while subsequent receipt validation rejects the saved row.

### Resolution / Insight

Check the size with the next revision represented using six fractional digits and its UTC offset before writing. Keep enough database headroom for JSONB formatting. Verify a near-limit write through PUT and GET, then reject the next oversized write without changing the saved revision.

### Commands / Code

```sh
node --import tsx --test tests/account-workspace-api.test.ts tests/workspace-capacity.test.ts tests/rls.test.ts
```
