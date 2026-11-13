## Keep Harbor care setting separate from location precision
**Date:** 2026-11-13
**Context:** Harbor provider profile tabs and directions
**Tags:** harbor, location, geography, provenance, profiles, directions

### Problem / Observation

`Provider.locationKind === "zip"` describes coordinate precision, not a care setting. Published examples include the Brooksby residential campus and Visiting Health Services of New Jersey's office. Some ZIP-estimated home-care listings have a PO box rather than a street address.

### Resolution / Insight

Do not use `locationKind !== "facility"` to infer an office, or `locationKind !== "office"` to infer a residential community. Use the care category to distinguish home-care, home-health and staffing services from residential care. Describe ZIP estimates without inventing a campus. Preserve the published address but do not offer directions to a PO box.

`isServiceProvider(provider)` in `src/lib/providers.ts` owns this category rule. Use it in `PropertyOverview`, `dailyLife()` and every office-copy branch in `LocationResearch`. `dailyLife()` returns office-specific headings and evidence gaps, so testing only directions will miss residential ZIP listings incorrectly labeled as services.

Location facts come from `Provider`. Moving the street address out of the persistent header must not make it depend on `/api/research` succeeding. Check loading, failed and wrong-provider responses through the actual profile.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
node --import tsx -e 'const {markets}=require("./src/lib/markets"); console.log(markets.flatMap(m=>m.providers.filter(p=>p.locationKind==="zip").map(p=>({id:p.id,category:p.category,address:p.address}))))'
```

Real counterexamples include `lifeplan-brooksby-village`, `cms-317058` and the PO-box listing `north-jersey-hp-hp0144800`. Keep these meanings distinct when updating Overview, Costs & perks and Details.

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
node --import tsx --test tests/daily-life.test.ts
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4318 \
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' \
npx playwright test tests/e2e/overview-catalog.spec.ts \
  --grep='ZIP precision preserves' --reporter=list --output="$(mktemp -d /tmp/harbor-setting.XXXXXX)"
```
