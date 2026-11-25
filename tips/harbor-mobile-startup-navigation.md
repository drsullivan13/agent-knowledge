## Reproduce Harbor mobile navigation startup races
**Date:** 2026-11-16
**Context:** Harbor, production Next.js, Playwright 1.65
**Tags:** harbor, mobile, navigation, startup, hydration, inert, playwright

### Problem / Observation

At `5c18ea9`, `care-search-drawer.spec.ts` immediately checked whether "Open navigation" was visible after `page.goto`. The dashboard initially renders a loading screen. `locator.isVisible()` does not wait for the workspace to initialize. A false result skipped opening mobile navigation, and the next sidebar click timed out because the correctly closed sidebar was inert.

### Resolution / Insight

Use the configured `isMobile` fixture in these retry tests. `if (isMobile) await menu.click()` waits for the actual menu control instead of treating its temporary absence as desktop mode. Keep application inertness, request assertions, zero retries and existing timeouts unchanged.

Pausing React's MessageChannel dispatch until after the visibility check reproduced the hosted 60-second inert click exactly. With the same pause, fixture-based navigation passed HTTP and network failure recovery in both configured viewports. A separate probe confirmed no modal was open and ordinary menu navigation worked.

### Commands / Code

Temporary browser instrumentation, removed after diagnosis:

```ts
await page.addInitScript(() => {
  const send = MessagePort.prototype.postMessage;
  const pending: (() => void)[] = [];
  MessagePort.prototype.postMessage = function (...args: Parameters<typeof send>) {
    pending.push(() => send.apply(this, args));
  };
  Object.assign(window, {
    releaseStartup() {
      MessagePort.prototype.postMessage = send;
      pending.splice(0).forEach((dispatch) => dispatch());
    },
  });
});
await page.goto("/dashboard?demo=1");
const visible = await menu.isVisible();
await page.evaluate(() =>
  (window as unknown as { releaseStartup(): void }).releaseStartup(),
);
```

The old `if (visible)` branch skipped the menu. The replacement `if (isMobile)` branch passed with the same instrumentation.

```sh
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4347 npm run test:e2e -- \
  tests/e2e/care-search-drawer.spec.ts --grep 'same search retries' \
  --reporter=list --output=/tmp/harbor-mobile-race-green
```
