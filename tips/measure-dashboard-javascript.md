## Measure dashboard JavaScript in a fresh browser
**Date:** 2026-11-12
**Context:** Harbor, Next.js production build, Playwright
**Tags:** nextjs, performance, playwright, bundle-size

### Problem / Observation

The built static directory includes on-demand chunks. Its total size does not measure the JavaScript actually fetched by a visitor. Harbor's local dashboard eagerly fetched the cloud account SDK even when accounts were disabled.

### Resolution / Insight

Move the browser SDK import into the async account-client constructor and await each caller. Compare the production dashboard in fresh Chrome contexts before and after rebuilding. Record decoded bytes and transferred bytes separately and keep the same route and browser executable.

### Commands / Code

From the Harbor directory with the production server running:

```sh
node --input-type=module <<'JS'
import { chromium } from '@playwright/test';
const browser = await chromium.launch({executablePath:'/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'});
try {
  const page = await browser.newPage();
  await page.goto('http://127.0.0.1:3000/dashboard?demo=1');
  await page.locator('form.quick-search').waitFor();
  await page.waitForLoadState('networkidle');
  console.table(await page.evaluate(() => performance.getEntriesByType('resource')
    .filter(entry => new URL(entry.name).pathname.endsWith('.js'))
    .map(({name, transferSize, decodedBodySize}) => ({name, transferSize, decodedBodySize}))));
} finally {
  await browser.close();
}
JS
```
