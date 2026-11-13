## Keep Harbor amenity labels separate from source wording
**Date:** 2026-11-12
**Context:** Harbor profile visual integration
**Tags:** harbor, amenities, provenance, accessibility, playwright

### Problem / Observation

Repeating publisher names and confirmation boilerplate in each amenity makes the mobile profile difficult to scan. The daily-life selector excludes `room` facts, so accommodations need an explicit source-linked group in the compact Overview. The full Costs pane already has its own room section.

Native superscripts expose their text to assistive technology but do not support an accessible name from `aria-label`. Playwright correctly returned an empty accessible name even when that attribute existed.

### Resolution / Insight

Use `amenityPoints` as the only display formatter. Keep unrecognized prose intact. Parse only the known generated directory list wrapper. Keep original facts and numbered source links in the shared native disclosure. Show search-only status in the visible reference text, not only in an attribute.

For superscripts, verify their accessibility-tree text rather than an unsupported accessible name.

### Commands / Code

```ts
await expect(reference).toMatchAriaSnapshot(
  '- superscript: "[1, search only]"',
);
```

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4318 \
node_modules/.bin/playwright test tests/e2e/daily-life.spec.ts tests/e2e/overview-catalog.spec.ts \
  --output=/tmp/harbor-final-visual-e2e --reporter=list
```
