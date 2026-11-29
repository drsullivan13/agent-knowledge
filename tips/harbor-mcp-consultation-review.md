## Pair MCP office discovery with the Harbor consultation review
**Date:** 2026-11-29
**Context:** Harbor web, SwiftUI and Streamable HTTP MCP
**Tags:** personal agents, find_care, login return, consultation

### Problem / Observation
An assistant could find an office but lost its selection on the website's sign-in redirect. First-week start schedules shift outreach and is inappropriate for an initial consultation.

### Resolution / Insight
Carry only the public registry ID and service ZIP in a Harbor dashboard link. Resolve them against the current catalogue on the server, preserve the same path through authentication, and open the existing family review surface. Do not contact an office on navigation. Validate the live signed-out redirect as well as MCP response fields.

### Commands / Code
```sh
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' 'https://eldercare-concierge-one.vercel.app/dashboard?office=north-jersey-hp-hp0045700&zip=07928'
deno test --no-lock --allow-env --allow-net=127.0.0.1 --filter 'public Find Care' supabase/tests/agent_integration_test.ts
```
