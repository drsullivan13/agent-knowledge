## Check new-session navigation against delayed archive responses
**Date:** 2026-11-13
**Context:** Harbor Voice Lab browser UI
**Tags:** harbor, voice, browser, archive, navigation, consent, concurrency

### Problem / Observation

The original history action cleared transcript capture consent and only selected an empty draft. A pending archive GET then selected an older transcript because `selected === null` also meant initial startup. Archive PUT acknowledgments use the same callback, so they can trigger the same navigation error.

### Resolution / Insight

Distinguish explicit draft navigation from startup auto-selection. Apply remote records to history without interpreting an explicit empty selection as permission to navigate. Reuse the existing capture checkbox consent for a new practice. Keep the active-session guard before clearing the selection so a repeated click cannot hide a live connection.

### Commands / Code

The installed browser automation runtime is in the sibling Harbor checkout, not Factory's bin directory. Use installed Chrome without downloading a browser.

```js
import { chromium } from '/Users/dansullivan/workspace/eldercare-concierge-poc/node_modules/playwright/index.mjs';
const browser = await chromium.launch({channel: 'chrome', headless: true});
await page.route('**/api/status', route => route.fulfill({
  json: {authenticated: true, voiceReady: true, storageReady: true}
}));
let release;
await page.route('**/api/sessions', async route => {
  await new Promise(resolve => { release = resolve; });
  await route.fulfill({json: {sessions: fictionalRecords}});
});
```

Open the real `public/index.html` and `public/app.js` through a loopback static server. Select a new draft before calling `release()`. Assert the draft remains selected and capture retains focus. Repeat with a delayed PUT acknowledgment and with a new active call. Stub only voice transport to avoid paid calls or microphone use.
