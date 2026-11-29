## Verify the Harbor MCP identity and two-turn send
**Date:** 2026-11-29
**Context:** Harbor website, native handoff, remote MCP and transactional delivery
**Tags:** mcp, harbor, oauth, qa, branding

### Problem / Observation

A custom connector can display the registered host even if a backend tool identifies its product by name. A preparation receipt or fallback web URL does not establish that the assistant called the send tool.

### Resolution / Insight

Check production MCP initialize serverInfo, tools/list, the hosted PNG and the origin favicon. A private workspace read without a credential should challenge with Harbor protected-resource metadata. The controlled send test uses a loopback-only carrier and the actual SQL. A second real Codex turn can use the same conversation and a synthetic matching token: after preparing, reply “Just do it.” Check the tool receipt and carrier count independently. Release the carrier fixture's deliberate concurrency gate before testing with an external model.

### Commands / Code

In the website checkout:

```sh
node_modules/.bin/tsx --test --test-concurrency=2 tests/mcp-*.test.ts
node_modules/.bin/tsc --noEmit --incremental false
```

In HarborMobile:

```sh
deno test --no-lock --allow-read --allow-net=127.0.0.1 scripts/first-week-qa/consultation_send_test.ts
```
