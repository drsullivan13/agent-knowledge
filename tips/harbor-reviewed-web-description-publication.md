## Verify reviewed Harbor web office description publication
**Date:** 2026-11-25
**Context:** Harbor Next.js family-facing home-care profiles
**Tags:** harbor, descriptions, publication, provenance, cards, tests

### Problem / Observation

North Jersey home-care prose had two independent public paths: catalog `provider.description` in full search/saved-ID resolution and generated `/api/location-description` summaries in the profile Overview. Fixing only Overview leaves Details able to display registry boilerplate.

### Resolution / Insight

The server market assembly projects `src/data/reviewed-home-care-descriptions.json` records keyed by canonical provider ID into the existing location-description response. Missing reviewed records clear only prose, not office/contact facts. Overview and Details share the sourced content renderer. Cards carry at most `{summary}`; map markers carry no descriptions. Do not import either the publication map or market catalog into client components.

Tests can inject reviewed JSON with esbuild `onLoad` to cover present and missing records without ever rewriting editorial data. Treat concurrent editorial file updates as user work.

### Commands / Code

```sh
npx tsx --test --test-concurrency=1 tests/reviewed-home-care-descriptions.test.ts tests/location-descriptions.test.ts tests/home-care-reviews.test.ts
PLAYWRIGHT_BASE_URL=http://127.0.0.1:3000 npx playwright test tests/e2e/location-descriptions.spec.ts tests/e2e/reviewed-home-care-descriptions.spec.ts
```

The focused unit command passed all 21 checks during implementation. The production QA paths are `/dashboard?demo=1`, `/api/search?zip=07087&radius=50&category=home-care&response=cards`, and `/api/location-description?id=north-jersey-hp-hp0015318`.
