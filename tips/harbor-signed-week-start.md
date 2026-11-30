## Verify a signed-account care week start
**Date:** 2026-11-30
**Context:** Harbor MCP, OAuth, PostgreSQL
**Tags:** first-week, retries, consent, QA

### Problem / Observation

The care workflow returns the current case on an exact start retry, including after withdrawal. A successful receipt alone cannot establish delivery or a booking. Advertising a fourteenth account scope also required updating the OAuth pending-request SQL bound.

### Resolution / Insight

Run both consent and workflow suites. Exercise an older grant after applying the migration, concurrent retries with the same request ID, and replay after withdrawal. The synthetic office queue should contain a single job after start and replay. Use the signed-in family client for the workflow call.

### Commands / Code

From the website checkout:

```sh
node_modules/.bin/tsx --test tests/mcp-oauth.test.ts tests/mcp-server.test.ts tests/mcp-broker-store.test.ts
```

Inspect the live public account permissions without taking action:

```sh
curl -fsS https://eldercare-concierge-one.vercel.app/.well-known/oauth-authorization-server/api/mcp-auth | jq '.scopes_supported | index("harbor:first-week:start") != null'
```

Updating an existing ChatGPT private plugin only requires Settings → Plugins → Harbor First Week → Manage app → Refresh tools. Check BOTH surfaces: Try in chat can name the tool and its input fields, and the fresh Connect another account consent page can request its new scope. A previously authorized token keeps its original permissions. For a discovery-only check leave all scopes unchecked and exit at consent.

### Verifying whole-week withdrawal

Use a disposable database with one queued inquiry for the selected office. Call harbor_withdraw_first_week with the same saved case_id, reviewed revision, request_id and confirmed=true twice. Assert that the signed read now says withdrawn and the query below returns one cancelled inquiry. Test the same call with a start-only grant first. Reject it before the workflow RPC. The withdrawal receipt establishes the case state. A separate office acknowledgment is needed to establish a booked visit’s cancellation.

```sql
select provider_id, job_type, status from public.first_week_outreach_jobs where case_id = $1;
```

Run the OAuth migration sequence to verify a previously issued 14-scope grant gains no withdrawal access when the broker begins accepting 15 scopes.

```sh
node_modules/.bin/tsx --test tests/mcp-oauth.test.ts tests/mcp-server.test.ts
```
