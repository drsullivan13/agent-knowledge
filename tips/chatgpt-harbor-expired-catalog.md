## Check ChatGPT’s expired-connection message after Harbor consent
**Date:** 2026-11-30
**Context:** ChatGPT consumer website, Harbor First Week development plugin
**Tags:** ChatGPT, MCP, OAuth, reconnect, catalog

### Problem / Observation

After signing back into the installed plugin with care-week read access, both the original conversation and a fresh chat continued to show “connection has expired.”

### Resolution / Insight

With a live read grant, Settings → Plugins → Harbor First Week → Manage app → Refresh tools followed by Try in chat succeeded on the same Chatham question. This recovery was observed once and does not diagnose every expired-connection warning.

### Commands / Code

An operator can check grant state without exposing tokens or identities. Aggregates alone cannot attribute the grant to one browser when multiple accounts are active.

```sql
select count(*) as active_read_grants,
       max(expires_at-extract(epoch from now())::bigint) as seconds_remaining
from harbor_mcp_oauth.grants
where client_id='harbor-chatgpt' and redeemed
  and scopes=array['harbor:first-week:read']
  and expires_at>extract(epoch from now());
```
