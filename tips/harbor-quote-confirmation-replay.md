## Replay Harbor office quote confirmation
**Date:** 2026-11-29
**Context:** Harbor first-week dispatch and mobile office reply
**Tags:** Harbor, QA, signed-reply, Deno

### Problem / Observation

A price-only reply leaves the shift open. A queued confirmation request and a carrier-accepted request have distinct family-visible states.

### Resolution / Insight

Use the signed source offer ID to recover the verified office, shift, revision and price. Inspect the family next action before and after carrier acceptance. Check the office form for an editable prefilled total and two unchecked confirmations. Verify a second price-only reply cannot start another follow-up.

### Commands / Code

From the iOS repository with agent-browser on PATH, run the controlled workflow test:

```sh
deno test --no-lock --allow-read --allow-net=127.0.0.1 --allow-run=agent-browser scripts/first-week-qa/workflow_test.ts
```
