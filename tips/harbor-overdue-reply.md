## Verify the interval between the office review time and worker reconciliation
**Date:** 2026-11-30
**Context:** Harbor first-week status and office reply handling
**Tags:** deadline, reconciliation, office reply, MCP

### Problem / Observation

A sent office inquiry can remain pending after its review time and before the dispatch worker processes it. Inferring a decline or a new outreach attempt from the clock makes the family-facing status inaccurate.

### Resolution / Insight

Inspect pending_office_reply.review_due on signed detail reads. Capture the same case before aging the sent job, after aging it, and after a worker tick. Expect false, true, then no pending reply when the only approved office has timed out. A later office response is rejected in the controlled test.

### Commands / Code

From the iOS repository:

```sh
deno test --no-lock --allow-net=127.0.0.1 --allow-read scripts/first-week-qa/workflow_test.ts
```
