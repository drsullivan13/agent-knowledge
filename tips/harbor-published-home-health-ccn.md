## Match clinical home-health review pages by published Medicare identifier
**Date:** 2026-11-15
**Context:** Harbor / regulated office identity and review scoring
**Tags:** CCN, home health, Google, MyLivingChoice, review population

### Problem / Observation
Several pages discovered while researching nonmedical home care describe Medicare-certified home-health offices. A street can be missing its suite even when the page directly prints the exact clinical office CCN. The clinical stars, patient survey and public Google average on the page measure different outcomes.

### Resolution / Insight
Capture the printed CCN and ZIP from the original page with the separate Google mean, denominator and visible review window. Verify the location and operating unit against the operator and official roster. Use the immutable acquisition compiler and normal reviewed score path. The suite exception accepts only a missing suffix with matching clinical ID and ZIP; a conflicting suite or other office still fails.

### Commands / Code
From the Harbor checkout:
```sh
python3 -B scripts/regions/approve-experience-acquisition.py --check
python3 -B scripts/regions/release-reviews-test.py ReleaseTests.test_published_clinical_ccn_resolves_only_an_omitted_suite
node --import tsx -e "console.log(require('./src/lib/location-research').getLocationResearch('cms-317009').experience.value)"
```
