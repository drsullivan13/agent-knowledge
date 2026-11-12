## Preserve Harbor review focus and count meaning
**Date:** 2026-11-12
**Context:** Harbor React provider dialogs and individual review catalogs
**Tags:** harbor, reviews, accessibility, focus, provenance, pagination

### Problem / Observation

Native dialog removal did not reliably return focus to the provider-card review button on desktop or touch-emulated mobile. Published rating populations also differ from retained individual accounts and cannot supply an account-list count.

### Resolution / Insight

Capture the actual review button from event.currentTarget when opening the provider. After clearing the selected provider, restore focus in requestAnimationFrame only if that button is still connected. Keep the return target in a ref instead of looking up a card by text after closing.

Use one shared pure merge for lazy /api/reviews payloads and compact search counts. Preserve retained review IDs, excerpts, concern aspects and notes. Only upgrade text when provider identity and original receipt match. A validated retainedReview { id, url } alias can resolve an old syndicated link to its original account. Ordinary equal IDs on different receipts must not transfer text. Count nonblank excerpts or summaries separately from link-only records and source rating totals.

### Commands / Code

```tsx
onReviews={(trigger) => openProvider(provider, "reviews", trigger)}

close={() => {
  setSelected(null);
  requestAnimationFrame(() => {
    if (providerReturnFocus.current?.isConnected)
      providerReturnFocus.current.focus({ preventScroll: true });
  });
}}
```

Focused browser checks use the current-source preview, not the older production server on port 3000.

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4318 \
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
./node_modules/.bin/playwright test tests/e2e/readreviews-ui.spec.ts \
  --workers=1 --reporter=line --output=/tmp/harbor-readreviews-e2e
```
