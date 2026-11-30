## Replay a changed Harbor care-week tool in consumer Claude

**Date:** 2026-11-30
**Context:** Harbor MCP and Claude desktop web
**Tags:** MCP, Claude, care-week, OAuth, QA

### Problem / Observation

Claude displayed a changed-tool approval even though the same read had previously been allowed. After that approval the expired ten-minute Harbor read grant also needed renewal. These are distinct interruptions. The question resumed without supplying the case or care details again.

### Resolution / Insight

Verify the production initialize instructions and the tools/list description first. Replay the same neutral question with the synthetic saved case reference in a fresh consumer chat. Count Claude tool approval and OAuth renewal separately. Compare the entire final answer with the fixture's terms, including offered alternatives. An assistant can correctly report that booking is prohibited and still offer a different channel that the saved terms also prohibit.

### Commands / Code

From the website checkout run `node_modules/.bin/tsx --test tests/mcp*.test.ts`. For the live read use the saved read-only pilot case and the exact iOS question: `Catch me up on my Harbor draft. Any Family updates, and what do I need to decide?` followed by a blank line and `Harbor case: <case UUID>`. Check that the tool reads the same case, including family updates, and no write tool is invoked.
