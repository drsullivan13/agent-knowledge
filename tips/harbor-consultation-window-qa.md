## Test an agent-prepared consultation window
**Date:** 2026-11-29
**Context:** Harbor public MCP and pilot booking form
**Tags:** MCP, QA, datetime-local, consultation

### Problem / Observation
A valid agent link can lose the window during signup, or saved form defaults can override it. An identical edit in a browser test can accidentally pass when edits are ignored.

### Resolution / Insight
Capture the returned public review path from prepare_consultation. Open it through a clean browser context and a loopback PKCE signup fixture. Compare the two displayed local datetime values against the original UTC instants. Enter a visibly different start and end and assert that a single intercepted POST after consent contains those edited instants. For a ZIP-specific nonpilot check coverage and direct scheduling separately.

### Commands / Code
```js
const next = new URL(loginRedirect, reviewURL).searchParams.get("next");
assert.equal(next, reviewURL.pathname + reviewURL.search);
assert.notEqual(editedStartISO, reviewURL.searchParams.get("start"));
assert.equal(interceptedPOST.windowStart, editedStartISO);
```
