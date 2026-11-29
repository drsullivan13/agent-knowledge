## Verify the public Harbor consultation reply route
**Date:** 2026-11-29
**Context:** Harbor website MCP and first-week-agent
**Tags:** MCP, office-reply, routing, Supabase, Vercel

### Problem / Observation

Public find_care and prepare_consultation run in the website repository. Phone app and Edge discovery changes alone do not update these tools. Consultation submission and private status use the mobile repository's Edge function.

### Resolution / Insight

Verify public search through the website MCP. For office replies, verify the website route and the deployed Edge runtime path independently. The recipient's capability stays in the URL fragment until explicit submission. Use an all-zero synthetic value to check routing without touching any real request.

### Commands / Code

```sh
curl -sS https://eldercare-concierge-one.vercel.app/api/mcp -H 'Accept: application/json, text/event-stream' -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_care","arguments":{"zip":"07928"}}}'
cd HarborMobile
deno test --no-lock --allow-net=127.0.0.1 --allow-read scripts/first-week-qa/consultation_send_test.ts
```
