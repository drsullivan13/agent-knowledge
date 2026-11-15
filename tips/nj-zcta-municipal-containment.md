## Verify NJ ZCTA municipal containment without mailing-name inference
**Date:** 2026-11-14
**Context:** Harbor Python regional research
**Tags:** nj, census, zcta, zip, geography, service-area, provenance

### Problem / Observation

A ZIP mailing name and positive county overlap do not prove whole-ZCTA
containment. Edison township overlaps 08817, 08820, 08837, and 08854, but contains
none of those ZCTAs completely. Bridgewater contains 08807 and 08836, not every
ZIP overlapping Bridgewater.

### Resolution / Insight

Use the official Census county-subdivision relationship. Preserve every row for
each candidate ZCTA, including water-only and undefined subdivision parts.
Both land and water part sums must equal the published ZCTA totals exactly.

NJ municipality rows use T1/A and C5/F for CLASSFP/FUNCSTAT. Do not reject all
functional-status F rows. C5 is an active incorporated place serving as a
county-subdivision equivalent. Z9 is undefined and cannot prove service in a
named municipality.

Source and retained hashes and the compact state extract live in
`research/north-jersey/home-care-supply/service-geography/`.
The original URL is
https://www2.census.gov/geo/docs/maps-data/data/rel2020/zcta520/tab20_zcta520_cousub20_natl.txt.
The original SHA-256 is
`406d2f1b11692a185e930e53f63a68951e5b64dbb7b0cf201a934a8e54aee27b`.
The extract has 1,340 rows, 598 ZCTAs, and 24 blank-ZCTA rows.

### Commands / Code

From the Harbor checkout, load the verified relationship through the helper.

```python
import sys
sys.path.insert(0, "scripts/regions")
from homecare_service_zips import Geography, SourceArea, resolve_service_zips

geography = Geography.load()
result = resolve_service_zips(
    [SourceArea("Bridgewater", "municipality", "full",
                "https://example.org/service-area",
                "We serve all of Bridgewater.")],
    geography,
)
assert result["serviceAreaZips"] == ["08807", "08836"]
```
