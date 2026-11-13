## Scope description replay hashes to provider identity
**Date:** 2026-11-13
**Context:** Harbor, Next.js, offline source acquisition
**Tags:** harbor, provenance, replay, identity, playwright

### Problem / Observation

A residential description replay hashed the entire regional catalog. Unrelated review changes invalidated the replay even when every provider identity and accepted source remained unchanged. Catalog names also repeat across agency branches and licensed care settings, so browser tests selected multiple cards by name alone.

### Resolution / Insight

Hash sorted identity projections rather than review or score fields. Include the exact ID, name, address, city, ZIP, category and location precision. Keep the original source receipts and their separate hashes unchanged.

Select profile cards by name, care-category label and ZIP. Harbor's profile close button is named `Close dialog`.

### Commands / Code

```sh
LOCATION_DESCRIPTIONS_PRIVATE_SOURCES=1 npx tsx --test tests/location-descriptions.test.ts tests/location-descriptions-build.test.ts
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4321 npx playwright test tests/e2e/location-descriptions.spec.ts
```

The description API imports its JSON only in the server module. The browser imports the response validator and requests one ID. Verify the production `.next/static/**/*.js` files contain neither the main snapshot summaries nor supplemental office statements.
