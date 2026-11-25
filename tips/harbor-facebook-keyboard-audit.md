## Verify a Facebook keyboard-test consolidation
**Date:** 2026-11-16
**Context:** Harbor Playwright evidence tests at base 5c18ea9
**Tags:** harbor, facebook, tests, keyboard, regression, performance

### Problem / Observation

The Facebook browser helper opens eleven providers per viewport. Three have positive family counts. It repeated the same native selection disclosure's Space-close and Enter-reopen sequence for all three. Those repeated transitions are different from provider-specific count, provenance, and coverage proof.

### Resolution / Insight

Keep provider visits and initial disclosure expansion. The existing curated-findings scenario can own the close/reopen sequence on both configured viewports without changing the expanded state at later accessibility and overflow checkpoints.

Verify retained keyboard proof with a temporary browser init script that prevents only Space activation on the selection summary. Both viewport tests must fail at the hidden-state assertion after Space. Remove the script before normal proof. This simulates a user-visible keyboard regression without modifying production files or sensitive evidence.

### Commands / Code

The following temporary code caught the regression on both projects. It belongs only in the deliberate-regression run, before navigation.

```ts
await page.addInitScript(() => {
  document.addEventListener("keydown", (event) => {
    if (
      event.code === "Space" &&
      event.target instanceof HTMLElement &&
      event.target.tagName === "SUMMARY" &&
      event.target.textContent?.trim() === "How these accounts were selected"
    )
      event.preventDefault();
  });
});
```

Run the unchanged real browser entry point against an isolated server.

```sh
cd /tmp/harbor-ci-test-audit
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
CI=1 PLAYWRIGHT_BASE_URL=http://127.0.0.1:4397 \
node_modules/.bin/playwright test tests/e2e/facebook-research.spec.ts \
  --grep='actual curated Facebook findings' --reporter=list
```

A separate alternating five-run timing comparison passed all 100 cases but had overlapping ranges of 38 to 113 seconds on a contended host. Removing duplicate keyboard work did not establish a runtime improvement. A production build stalled in TypeScript, so those measurements used one warmed isolated development server and did not establish hosted-CI performance.
