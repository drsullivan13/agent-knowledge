## Verify the JavaScript emitted by Harbor's consent page
**Date:** 2026-11-29
**Context:** HarborMobile / Deno / browser consent
**Tags:** template-literal, browser, mcp, regression

### Problem / Observation

The TypeScript handler and MCP RPC tests passed, yet the family could not approve a grant through the served HTML page. A newline escape inside a server template literal became a literal line break inside a quoted JavaScript string.

### Resolution / Insight

Escape the backslash at the server-template layer. Compile the emitted inline script with node:vm Script and check that its nonce matches the response CSP. Exercise sign-in, the displayed ZIP, approval and revocation in a real browser using a disposable family.

### Commands / Code

From HarborMobile:

```sh
deno test scripts/first-week-qa/approval_test.ts
```
