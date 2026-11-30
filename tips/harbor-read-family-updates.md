## Check the family inbox and current care week in one signed read
**Date:** 2026-11-30
**Context:** Harbor personal assistant connector, first-week care
**Tags:** MCP, inbox, family updates, first week

### Problem / Observation

A current shift status cannot establish whether a historical notice exists. Conversely, a past notice about a booking cannot establish that it remains active.

### Resolution / Insight

A single validated care week includes recent notices by default, including when a consumer caches the previous tool schema. Explicit include_updates=false skips the inbox; list calls always skip it. A successful empty list is distinct from family_updates.status = unavailable. Both the inbox and the current plan use the signed family's own account. Reading does not mark notices as read.

### Commands / Code

Example arguments to harbor_get_first_weeks for the read-only rehearsal:

```json
{"town":"Chatham","starts_on":"2026-12-05"}
```

From the web repository:

```sh
node_modules/.bin/tsx --test tests/mcp-server.test.ts
```
