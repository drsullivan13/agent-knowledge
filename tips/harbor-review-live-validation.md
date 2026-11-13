## Validate fresh Harbor review releases and grouped links
**Date:** 2026-11-13
**Context:** Harbor review catalog, browser verification and Playwright
**Tags:** harbor, reviews, cache, playwright, provenance

### Problem / Observation

The review API sends `Cache-Control: public, max-age=300`. A browser used for the baseline can keep serving old review JSON after the catalog is regenerated, even when current search cards show the new readable count.

A Playwright locator for `details:not([open]) > summary` changes its membership after each click. Iterating `.all()` gives positional locators that can skip entries or wait for a vanished position.

### Resolution / Insight

Check the regenerated review API with `cache: "no-store"` and verify the normal application flow in a fresh browser context. Do not treat a cached baseline response as evidence that the new catalog failed.

Open grouped-link disclosures with a stable selector or repeatedly click the first remaining closed disclosure. Preserve the test's assertions for every acquired account and original URL.

Reviews initially show retained research accounts while `/api/reviews` loads. A synthetic catalog test must wait for that request to settle before leaving the tab. Prepare its API fixture with the Playwright `request` context before routing; an in-flight `route.fetch()` can outlive a fast fallback assertion and fail with `apiResponse.json: Response has been disposed` during teardown. Match the specific loading text, not every status in `.location-research`; Facebook findings and pagination also use persistent status elements.

### Commands / Code

```js
fetch("/api/reviews?id=cms-315120", { cache: "no-store" })
  .then((response) => response.json());

const closed = dialog.locator(".public-reviews details:not([open]) > summary");
while (await closed.count()) await closed.first().click();

const response = await request.get("/api/reviews", {
  params: { id: "lifeplan-brooksby-village" },
});
const catalog = await response.json();
await page.route("**/api/reviews?**", (route) =>
  route.fulfill({ json: catalog }),
);
await dialog.getByRole("tab", { name: "Reviews", exact: true }).click();
await expect(
  dialog.getByText("Checking for additional individual records…", {
    exact: true,
  }),
).toHaveCount(0);
```
