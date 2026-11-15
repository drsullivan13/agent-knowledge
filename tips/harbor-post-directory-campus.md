## Add a campus opened after the NJ CCRC consumer guide
**Date:** 2026-11-15
**Context:** Harbor NJ campus identity and experience coverage
**Tags:** New Jersey, CCRC, Holleran, historical roster, address points

### Problem / Observation
A current operator may report a valid independent-living survey at a CCRC missing from the 2018 state guide because the campus opened later. Neighboring assisted living and nursing units retain separate evidence identities. Extending the current catalog changes the active description inventory even when the original roster is frozen.

### Resolution / Insight
Verify operating entity, apartments and regulatory scope in audited financial statements. Verify a separate front door with the campus map and state geocoder. Add the new campus in the published extension after historical address replay. Include the campus in the current description and offerings inventories; retain the original historical fingerprints. Distinguish the engagement index from both overall satisfaction and the response rate.

### Commands / Code
From the Harbor checkout:
```sh
python3 -B scripts/regions/normalize-nj-test.py
python3 -B scripts/regions/provider-offerings-test.py
node --import tsx --test tests/location-descriptions-build.test.ts tests/location-descriptions.test.ts tests/nj-experience-acquisition.test.ts tests/community-feedback.test.ts
```
