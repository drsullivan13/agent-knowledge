## Distinguish Harbor public directory health from client authorization
**Date:** 2026-11-29
**Context:** Harbor MCP consumer integration
**Tags:** Harbor, MCP, OAuth, QA

### Problem / Observation
An installed agent connector returned UNAUTHORIZED before a public find_care call. This error alone does not establish whether Harbor's published directory works or whether a signed care-week call works in that consumer.

### Resolution / Insight
Replay the identical read-only request at Harbor's published endpoint and record both observations. If direct JSON-RPC succeeds, investigate the saved connector session separately. Actual private acceptance requires a signed read inside the relevant consumer.

### Commands / Code
```sh
curl -fsS 'https://eldercare-concierge-one.vercel.app/api/mcp' \
  -H 'Content-Type: application/json' -H 'Accept: application/json,text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_care","arguments":{"zip":"07928","limit":5}}}' |
  jq '.result.structuredContent.offices[] | {name,coverage_source}'
```
