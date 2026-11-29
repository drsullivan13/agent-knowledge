## Observe Wix Bookings after CREATED
**Date:** 2026-11-19
**Context:** Public booking form, browser-driven Wix checkout and receipt
**Tags:** wix, playwright, booking, confirmation, hydration

### Problem / Observation
A verified Wix Bookings bulk-create response can report a successful item with status CREATED, while the same site's thank-you page is still blank or says “request received.” A genuine confirmation email may already have arrived. The browser can also paint its confirmation before Playwright has finished reading the response body.

### Resolution / Insight
Keep the scoped service/slot-matched creation reference as provisional evidence and keep sampling the visible receipt after navigation. Promote only a matching affirmative receipt or a confirmed provider booking. On deadline return pending with its original reference. Await an in-flight matching response body with a short timeout before returning an affirmative DOM receipt. Never resubmit just to clarify the outcome.

### Commands / Code
Run the offline transition fixtures from Harbor: `node --import tsx --test --test-name-pattern='CREATED' tests/public-form-worker.test.ts`. They cover both the late affirmative receipt without an on-page reference and the permanently pending shell.

### Pending page deadline

A pending DOM result can reach its last poll while Playwright is still reading the matched response body. Wait once using the observer's bounded `reference()` before returning fallback pending evidence, then recheck the page origin. Without that wait the browser can close with a valid receipt still in flight. To reproduce against the synthetic route only:

```sh
for i in {1..12}; do node --test --test-name-pattern='CREATED' scripts/public-form/wellcare.test.mjs || break; done
```

When the pending receipt screen is already visible, Playwright may still be reading the matching booking-create response. Before returning pending, await the adapter's bounded network.reference() once if no verified network evidence is ready, then recheck the page origin. Preserve the pending status for a CREATED receipt. To reproduce on a synthetic provider page:

```sh
node --test --test-name-pattern='a CREATED Wix booking retains' scripts/public-form/wellcare.test.mjs
```
