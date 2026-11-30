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
