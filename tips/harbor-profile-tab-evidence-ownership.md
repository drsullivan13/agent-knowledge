## Keep Harbor profile evidence owned by one tab
**Date:** 2026-11-13
**Context:** Harbor provider profile, daily-life evidence, Playwright
**Tags:** harbor, profiles, tabs, staffing, provenance, playwright

### Problem / Observation

The daily-life projection contains both amenity groups and care/staffing groups. Rendering it unchanged in Overview and Costs repeats facts and CMS staffing, while dropping its care groups loses provider-reported roles and their numeric scope.

### Resolution / Insight

Require a `section: "amenities" | "care"` prop on `DailyLife`. Costs owns dining, activities and amenities. Details owns care, staffing, their source/full-wording disclosures and CMS staffing hours. Keep room and cost facts in their existing source-linked Costs renderer. Keep the research request component mounted while tab content changes.

Deduplicate catalog services against both legacy offering facts and acquired daily-life facts. A service represented by a care fact remains visible in Details, not only in Costs.

When testing group exclusivity, do not count every `.daily-life-group` as a provider-reported group. The CMS staffing section also uses that class. Assert absent opposite-tab headings and exact original source wording instead.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4318 \
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' \
npx playwright test tests/e2e/daily-life.spec.ts tests/e2e/overview-catalog.spec.ts \
  tests/e2e/provider-profile-scroll.spec.ts tests/e2e/location-research.spec.ts \
  --workers=2 --reporter=list --output=/tmp/provider-tabs-results
```
