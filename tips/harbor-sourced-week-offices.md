## Test a saved office against its public intake evidence
**Date:** 2026-11-30
**Context:** Harbor care-week MCP
**Tags:** Harbor, MCP, catalog

### Problem / Observation

A family can select an office even if its published service area does not establish coverage for the case ZIP. Using a sibling branch or attaching brand-wide information would change what the family actually selected.

### Resolution / Insight

Resolve each exact selected ID. Apply coveredOffice to that catalog record and the saved ZIP before returning branch-specific coverage, services and first-visit evidence. Preserve the selected office identity even when evidence is missing. Compare the private and public shapes in a test using the real directory and include an uncovered ZIP for a sibling franchise.

### Commands / Code

In the web repository:
```sh
node_modules/.bin/tsx --test tests/mcp-first-week-readback.test.ts
```
