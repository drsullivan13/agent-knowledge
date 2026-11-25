## Verify CoreQ card identity and navigation
**Date:** 2026-11-15
**Context:** Harbor provider cards and NJ nursing survey detail
**Tags:** harbor, CoreQ, CCN, cards, client-bundle, reviews, provenance

### Problem / Observation

The provider card is an eager dashboard import. Provider detail is lazy-loaded and imports the reviewed `src/data/nj-coreq.json` snapshot. Sharing a snapshot-backed survey lookup with the card moves that data into the eager client dependency graph. Mapping the imported JSON to fewer fields at module initialization does not create a slim bundle.

### Resolution / Insight

Check the import graph before adding survey fallbacks. No separate slim CoreQ search projection existed at this investigation. A true server projection would need both search and saved-provider paths, not just one card caller. Avoid a manually copied value map.

Use the existing `onReviews` card callback for survey detail. `dashboard.tsx` calls `openProvider(provider, "reviews", trigger)`, and `provider-detail.tsx` places `NjCoreqSurvey` only in the Reviews pane. Match only official NJ nursing-home facility records with `provider.id === "cms-" + provider.cms.ccn` and an own current-result key. Never infer a campus or sister-unit match from a name.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
node --import tsx --test tests/nj-coreq.test.ts
PLAYWRIGHT_BASE_URL=http://127.0.0.1:3074 npx playwright test tests/e2e/nj-coreq.spec.ts --reporter=list --output=/tmp/coreq-owned-e2e
```

Replace the preview URL with the current existing development server. Do not stop another agent's server or rebuild its shared `.next` directory.
