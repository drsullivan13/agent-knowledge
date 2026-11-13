## Check Harbor comparison columns on mobile
**Date:** 2026-11-13
**Context:** Harbor comparison dialog, Next.js and Playwright
**Tags:** harbor, comparison, mobile, playwright, reviews

### Problem / Observation

The dialog and document can both pass a horizontal overflow assertion while an introductory paragraph beside the comparison in the flex container squeezes its two provider columns down to unusable widths. A location can also have readable accounts in the reviews endpoint even when its location research contains no retained review excerpt.

### Resolution / Insight

Use the same dialog body for a sample pair and a manually selected pair. Measure actual provider column widths, inspect the screenshot, and verify identity alignment after scrolling. Exercise Chatham Hills as a catalog-only fallback through a manually selected pair.

### Commands / Code

```js
const region = page.getByRole("region", { name: "Places comparison" });
const left = await region.getByRole("button", { name: "ARBOR TERRACE MORRIS PLAINS", exact: true }).boundingBox();
const right = await region.getByRole("button", { name: "BRIGHTON GARDENS OF FLORHAM PARK", exact: true }).boundingBox();
expect(left.width).toBeGreaterThan(100);
expect(right.x).toBeGreaterThan(left.x + left.width - 1);
await page.screenshot({ path: "/tmp/harbor-compare-phone.png" });
```
