## Verify Harbor experience scores in a mobile directory export
**Date:** 2026-12-01
**Context:** HarborMobile and HarborSeriesMCP office directory
**Tags:** mobile, office research, consumer experience, verification

### Problem / Observation
Most office registrations have no published Harbor experience score. A review average or a listing in a state's register cannot establish that score or prove service at an address.

### Resolution / Insight
Match office registration identities to the source directory. Compare each exported score to the public experience value in HarborSeriesMCP. Retain location-specific sources for both explicitly listed ZIPs and separately documented service towns.

### Commands / Code
From HarborMobile, inspect which locations expose a published score:

```sh
node -e "global.window={}; require('./Preview/ConciergeStoryboard/listings.js'); console.table(window.HarborListings.all('care').filter(o=>o.scoreLabel).map(o=>[o.registration,o.name,o.scoreLabel]))"
```

Compare to `getResearchSummary(provider.id)?.experience?.value` in `HarborSeriesMCP/src/lib/location-research.ts`. Use the public projection from the same revision as the source registry.
