## Release original Harbor review summaries against exact source receipts
**Date:** 2026-11-13
**Context:** Harbor review catalog, MyLivingChoice, React grouped source links
**Tags:** harbor, reviews, provenance, rights, original-summary, pagination, playwright

### Problem / Observation

The Chatham Hills MyLivingChoice page reports 224 Google ratings but exposes five individual records. The fifth writer explicitly identifies as both staff and family. Public access and a submission license to MyLivingChoice do not grant Harbor rights to copy the reviews. Existing receipt metadata did not identify that staff conflict.

### Resolution / Insight

Check the exact public property page and current terms and robots policy through FetchUrl. Publish short original descriptions of what individual accounts report, not copied quotations or the site's automated summary. Keep original-summary separate from excerpt representations. Bind the release to exact provider, source, receipt hash, native review IDs, dates and care-unit identity. Retain the staff-linked record as staff, not independent family evidence.

Group only records without text by exact source after filtering and six-record slicing. Keep stable per-account DOM IDs inside the disclosures and open a targeted disclosure before focusing it. For Playwright, do not enumerate locators with a mutable `:not([open])` predicate and then click each indexed locator. Each click changes the remaining match indexes.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
python3 -B scripts/regions/review-catalog.py build
python3 -B scripts/regions/review-catalog.py check
python3 -B scripts/regions/review-catalog-integration-test.py
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4318 \
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
./node_modules/.bin/playwright test tests/e2e/readreviews-ui.spec.ts tests/e2e/review-pagination.spec.ts --workers=1 --reporter=line
```

```ts
const closed = dialog.locator(".public-reviews details:not([open]) > summary");
while (await closed.count()) await closed.first().click();
```
