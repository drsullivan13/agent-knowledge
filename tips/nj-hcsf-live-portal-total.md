## Verify the live New Jersey health care service firm export
**Date:** 2026-11-14
**Context:** Harbor, NJ Consumer Affairs registry, Playwright
**Tags:** new-jersey, hcsf, registry, playwright, data-retrieval

### Problem / Observation
While a new search is running the portal can already display a previous HP row alongside “Updating results”. A prefix check on the first result alone did not establish how many registrations the portal returned.

### Resolution / Insight
Search for HP*, wait for both the displayed total and an HP result, download the XLSX, then compare displayed and parsed row counts. A registration result has no source effective date. Preserve the retrieval timestamp, original workbook and SHA-256. On November 14 ET the official displayed/exported counts both equaled 3,628.

### Commands / Code
Run in a Playwright Chrome page with downloads enabled. Launch from the repo with const { chromium } = require("playwright") and chromium.launch({channel:"chrome"}).

```js
await page.goto("https://rgbportal.dca.njoag.gov/public-view/");
await page.locator('input[name="0"]').fill("HP*");
await page.locator(".btn-entitylist-filter-submit").click();
await page.waitForFunction(() =>
  /[0-9,]+ records found/i.test(document.querySelector(".view-grid")?.previousElementSibling?.innerText || "") &&
  document.querySelector(".view-grid tbody tr td:nth-child(2)")?.innerText.toUpperCase().startsWith("HP")
);
const total = await page.locator(".view-grid").evaluate(grid => grid.previousElementSibling.innerText);
const [download] = await Promise.all([page.waitForEvent("download"), page.locator(".entitylist-download").click()]);
await download.saveAs("/tmp/nj-live-hcsf.xlsx");
```

In Harbor, scripts/regions/nj_collect.py provides workbook_rows(Path(...)) for reconciling the exported row count.
