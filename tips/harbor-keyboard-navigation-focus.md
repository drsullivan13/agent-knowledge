## Synchronize keyboard activation with dashboard navigation focus
**Date:** 2026-11-15
**Context:** Harbor, Playwright, dashboard navigation
**Tags:** harbor, keyboard, focus, playwright, requestAnimationFrame

### Problem / Observation

The comparison demo keyboard test sometimes timed out waiting for `/api/providers` on desktop and mobile. Dashboard navigation schedules heading focus in `requestAnimationFrame`. Playwright can focus the demo link before that frame runs, then send Enter after the frame moves focus to the heading.

### Resolution / Insight

Wait for the destination heading to receive navigation focus before focusing the demo link. Assert link focus before Enter. This preserves keyboard activation and all request, storage, selection and focus-restoration checks without changing the dashboard or adding a sleep. A browser probe confirmed that a frame between link focus and Enter sends Enter to the heading on both viewports.

### Commands / Code

```ts
await navigate(page, "Overview");
await expect(page.getByRole("heading", { level: 1 })).toBeFocused();
// Register the existing request observer before activation.
await entry.focus();
await expect(entry).toBeFocused();
await page.keyboard.press("Enter");
```

```sh
PORT=4333 PLAYWRIGHT_BASE_URL=http://127.0.0.1:4333 PLAYWRIGHT_START_SERVER=1 npm run test:e2e -- tests/e2e/comparison-demo.spec.ts --grep 'the keyboard demo' --repeat-each=5 --reporter=list --output=/tmp/harbor-keyboard-fixed-4333
```

Use an existing production build and an unused port. The fixed keyboard test passed five runs per viewport, and the complete comparison spec passed all 14 cases.
