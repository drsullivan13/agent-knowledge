## Verify a mailing-only registry record through the saved shortlist
**Date:** 2026-11-14
**Context:** Harbor New Jersey registry and Playwright
**Tags:** harbor, home-care, PO box, radius, shortlist, location description, playwright

### Problem / Observation

Garden State Home Care Services LLC (HP0144800) has a published Englewood Cliffs PO box, no coordinates and no established reach to the searched ZIP. The entry remains accessible by ID. Attempting to open the listing from a nearby-office search times out.

### Resolution / Insight

Assert that a real named radius search excludes the ID. Seed the existing demo workspace with the ID in savedProviderIds, open Your shortlist and inspect the real provider dialog. Check the complete mailing address, the mailing-only warning and the absence of a directions link. For the separate test of ZIP-estimated office distance, use A-1 Health Care Services (HP0021600, ZIP 07601), which actually has representative coordinates.

### Commands / Code

```sh
curl -fsSG http://127.0.0.1:4398/api/search --data-urlencode zip=07632 --data-urlencode radius=50 --data-urlencode 'q=GARDEN STATE HOME CARE SERVICES LLC' | jq '.providers | map(.id)'
curl -fsSG http://127.0.0.1:4398/api/providers --data-urlencode ids=north-jersey-hp-hp0144800 | jq '.providers[] | {name,address,zip,lat,lng}'
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4398 npx playwright test overview-catalog.spec.ts location-descriptions.spec.ts --grep='PO box|hp0144800|hp0021600'
```
