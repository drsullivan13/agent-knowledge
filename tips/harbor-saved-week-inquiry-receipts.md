## Verify an office inquiry against the saved care week
**Date:** 2026-11-30
**Context:** Harbor iOS, MCP, PostgreSQL and Edge
**Tags:** Harbor, inquiry, delivery, idempotency, QA

### Problem / Observation
A family can authorize a single office inquiry while their care week is still a draft. A read of the plan alone cannot establish whether Harbor contacted the selected office. In particular, an old receipt may refer to a different office and revision.

### Resolution / Insight
Read the latest owner-scoped receipt for the same case. Match case, office and revision before attributing an outcome. Only the affirmative empty result for an owned case establishes that Harbor recorded no inquiry. Preserve an unavailable result on errors. Retry the original request ID after a lost response. Exercise the actual claim, carrier and finalization handlers against a controlled local recipient.

### Commands / Code
From the harbor-ios checkout:

```sh
deno test --cached-only --no-lock --allow-read --allow-net=127.0.0.1 supabase/tests/first_week_inquiry_test.ts scripts/first-week-qa/first_week_inquiry_integration_test.ts
```
