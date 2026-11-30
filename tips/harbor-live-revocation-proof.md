## Distinguish early assistant revocation from a ten-minute grant expiring
**Date:** 2026-11-29
**Context:** Harbor MCP, family permissions, live consumer QA
**Tags:** OAuth, revocation, QA, Harbor

### Problem / Observation
A consumer asking to reconnect does not by itself prove a family revoked access. The normal ten-minute expiry leads to the same prompt, and a chat may still retain a previous answer.

### Resolution / Insight
Use a synthetic case: first obtain a fresh private tool result in the consumer. Immediately before ending access, count its live grants and record seconds remaining. End access for that assistant through the family account, then request a fresh lookup inside the same chat. Check the grant count and the case separately, without logging any credentials. Test sibling-grant isolation with a local database.

### Commands / Code
From the Harbor website checkout:
```sh
node_modules/.bin/tsx --test tests/family-assistant-access.test.ts tests/mcp-broker-store.test.ts tests/mcp-oauth.test.ts
curl -fsS https://eldercare-concierge-one.vercel.app/.well-known/oauth-authorization-server/api/mcp-auth | jq -r .revocation_endpoint
```
For a known synthetic case, use a bound UUID:
```sql
select g.client_id, count(*), min(g.expires_at - extract(epoch from now())::bigint) as seconds_left
from harbor_mcp_oauth.grants g join public.first_week_cases c on c.user_id=g.owner_id
where c.id=$1 and g.expires_at>extract(epoch from now())
group by g.client_id;
```
