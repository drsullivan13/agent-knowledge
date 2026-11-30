## Verify the empty status on the Harbor office reply form
**Date:** 2026-11-30
**Context:** Harbor browser checks with Playwright
**Tags:** Playwright, accessibility, Harbor, office reply

### Problem / Observation

The office reply page hides its empty status until there is feedback to announce. A default role lookup excludes the element and times out on an emptiness assertion.

### Resolution / Insight

Include hidden elements for the initial lookup. Assert both emptiness and hidden state so the test catches missing markup and premature visible feedback.

### Commands / Code

```ts
const status = page.getByRole("status", { includeHidden: true });
await expect(status).toBeEmpty();
await expect(status).toBeHidden();
```
