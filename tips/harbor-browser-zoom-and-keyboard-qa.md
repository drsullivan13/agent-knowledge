## Verify actual browser zoom and keyboard focus in Harbor
**Date:** 2026-12-01
**Context:** Harbor concierge website, Playwright 1.65, macOS, WebKit and Chromium
**Tags:** harbor, playwright, webkit, safari, keyboard, focus, browser zoom, chromium, reflow

### Problem / Observation

A smaller viewport proves reflow at the new CSS width. It does not prove 200% browser zoom. Playwright WebKit on macOS can tab through only fields in its default keyboard mode, while the same page's links and controls have a complete focus sequence in the alternate mode.

### Resolution / Insight

Use WebKit with `Alt+Tab` for the full keyboard sequence when plain Tab follows default Safari settings. Check the active element, `:focus-visible`, rendered focus indicator and visibility after each meaningful navigation. Use Chromium's browser extension API for independent true zoom verification. Keep distinct the Playwright WebKit build, the iPhone layout descriptor and the installed Safari app. If WebDriver says remote automation is disabled, record it and do not modify the user's settings.

### Commands / Code

Start the real local Next production build with a placeholder publishable key for guest-only verification. Gate Playwright requests to the local origin and require zero other network calls. For the WebKit run:

```js
const browser = await webkit.launch();
const page = await browser.newPage({
  ...devices['iPhone 13'],
  viewport: { width: 320, height: 700 },
  colorScheme: 'dark',
  reducedMotion: 'reduce',
});
await page.goto(localURL);
await page.keyboard.press('Alt+Tab');
await expect(page.getByRole('link', { name: 'Skip to main content' })).toBeFocused();
```

For zoom, make a local Manifest V3 extension with `"background":{"service_worker":"worker.js"}`; register `chrome.runtime.onInstalled.addListener(() => {});` in the worker. Launch Playwright's bundled Chromium in a fresh disposable profile:

```js
const context = await chromium.launchPersistentContext(profileDir, {
  channel: 'chromium',
  viewport: { width: 1280, height: 900 },
  args: [`--disable-extensions-except=${extensionDir}`, `--load-extension=${extensionDir}`],
});
const page = context.pages()[0];
await page.goto(localURL);
const worker = context.serviceWorkers()[0] ?? await context.waitForEvent('serviceworker');
const zoom = await worker.evaluate(async () => {
  const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
  await chrome.tabs.setZoom(tab.id, 2);
  return chrome.tabs.getZoom(tab.id);
});
await page.waitForFunction(() => innerWidth === 640);
assert.equal(zoom, 2);
assert.equal(await page.evaluate(() => devicePixelRatio), 2);
```

Check both width measurements and the ability to work through the meaningful controls after zoom. Close the context and remove its disposable profile. A Next route announcer also has `role="alert"`, so scope app validation alert assertions by text or form.
