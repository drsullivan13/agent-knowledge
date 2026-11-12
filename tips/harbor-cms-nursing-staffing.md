## Preserve CMS nursing staffing periods and suppression
**Date:** 2026-11-12
**Context:** Harbor staffing enrichment for published MA and NJ nursing homes
**Tags:** harbor, cms, staffing, ccn, periods, suppression, provenance

### Problem / Observation

Provider Information dataset `4pq5-n9py` reports staffing hours, turnover and MDS census, but its processing date is not the measurement period. Catalog category `nursing-home` also includes state-only NJ records with no published CMS CCN. A name match would attach clinical evidence without verified identity.

### Resolution / Insight

Join only a published provider's exact `cms.ccn` and verify the state. The November 12, 2026 catalog has 280 MA and 139 NJ exact nursing CCNs, plus 21 state-only NJ nursing listings without CCNs. All 280 MA CCNs already have full role/weekend fields and footnotes in `src/data/inputs/boston-region-providers.json`; additional acquisition is unnecessary for that snapshot.

Dataset `qmdc-9999` supplies `STAFFING_LEVELS` and `STAFFING_TURNOVER`. Match its `processing_date` with each provider's processing date. October 2026 staffing covers April-June 2026, while turnover covers April 2025-March 2026.

The weekend-total API column is truncated to `total_number_of_nurse_staff_hours_per_resident_per_day_on_t_4a14`. Do not substitute the adjusted/case-mix field. `reported_staffing_footnote` applies to reported role and weekend staffing. Footnote 25 means CMS could not validate staffing accuracy. Suppress numbers even if a numeric value remains in the input. Codes 26 and 27 qualify turnover, not staffing hours. Rating note 24 reports days without an RN onsite and must remain visible without erasing otherwise valid RN-hour values.

The CMS nursing dictionary is retained at `research/north-jersey/cms/raw/reference/dictionary-1.payload`. Table 15 on page 25 defines these codes. Its October 2026 SHA-256 is `e768b80e2a0d4e4738c1178d838bc741d645f1c5e30e9c783439d2be80d0a860`.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
python3 scripts/prepare-nursing-staffing.py --check
npx tsx --test tests/nursing-staffing.test.ts
```

The rebuild is offline. The official current endpoint is `https://data.cms.gov/provider-data/api/1/datastore/query/4pq5-n9py/0?limit=1`. Source metadata is at `https://data.cms.gov/provider-data/api/1/metastore/schemas/dataset/items/4pq5-n9py`.
