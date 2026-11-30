## Replaying exhausted first-week outreach
**Date:** 2026-11-29
**Context:** Harbor iOS, PostgreSQL and MCP
**Tags:** Harbor, booking, idempotency, MCP, QA

### Problem / Observation

A competing inquiry can still have a sent receipt after another office books that shift. Treating every sent receipt as actionable blocks a family from trying another office for a different, uncovered shift. A terminal delivery failure can also leave a shift labeled searching.

### Resolution / Insight

Check the shift, the actual outstanding inquiry or offer, the local booking deadline and remaining budget together. Use the same eligibility predicate to display the family decision and to authorize it under the case lock. Reuse the same request ID and payload across retries. A recorded authorization is a historical receipt, so refresh status before presenting the current week.

### Commands / Code

From the Harbor iOS repository, run the family, dispatch and signed-reply regression against local PostgreSQL:
```sh
deno test --no-lock --allow-read --allow-net=127.0.0.1 scripts/first-week-qa/workflow_test.ts
```
From the Harbor website repository, exercise the registered MCP tool and its OAuth scope:
```sh
node --import tsx --test tests/mcp-server.test.ts tests/mcp-account-tools.test.ts
```
