## Match office organizations to HHS Medicaid history

**Date:** 2026-11-15
**Context:** Harbor source acquisition and federal data
**Tags:** hhs, medicaid, parquet, enrollment, npi

### Problem / Observation

The 2018–2024 enrollment file is an 11 GB uncompressed national CSV in a roughly 307 MB ZIP. Of 100 qualifying enrollment segments in Harbor's crosswalk, 97 had blank end dates. A check requiring a nonblank end date silently drops nearly all eligible organizations. An initial 8 MiB sample of spending found eight organizations, while scanning the complete Parquet found 41.

### Resolution / Insight

The HHS enrollment schema explicitly says a blank end date indicates an open-ended segment. Clip segments at the reporting cutoff. Match verified organization NPIs, reporting state, group, Medicaid plan and explicit active status. The billing dataset lacks the site of care. Match the same NPI on both billing and servicing plus a documented personal-care code. Neither dataset tests current eligibility or family experience.

### Commands / Code

From Harbor's checkout, with the official input files present:

```sh
nppes=research/north-jersey/home-care-nppes/verified-branch-facts.json
python3 scripts/regions/audit-medicaid-personal-care.py --parquet /tmp/harbor-hhs-medicaid-2026-02-09.parquet --nppes "$nppes" --output /tmp/claims.json
python3 scripts/regions/build-medicaid-history.py /tmp/harbor-hhs-enrollment-check.zip /tmp/claims.json "$nppes" /tmp/replayed-history.json --checked-at 2026-11-15
```

HHS enrollment source schema: https://opendata.hhs.gov/data/page-exports/medicaid-provider-enrollment-segments/2026-07-24/page.md
