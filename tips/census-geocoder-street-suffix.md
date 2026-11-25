# Census Geocoder Street-Suffix Reconciliation

## Reconcile NJ registry street suffix with Census geocoder (2026-06)

When an operator's own site and the NJ HP registry disagree only on a street suffix
(e.g. site says "711 Main Street, Passaic", registry says "711 Main Ave"), query the
free Census geocoder before treating it as a conflicting address:

```
https://geocoding.geo.census.gov/geocoder/locations/onelineaddress?address=711%20Main%20Street%2C%20Passaic%2C%20NJ%2007055&benchmark=Public_AR_Current&format=json
```

If addressMatches[0].matchedAddress equals the registry spelling, the two spellings are
the same delivery point and the record can be published with the reconciliation noted in
the reason. An empty addressMatches array means the spelling is NOT a real delivery
address; do not reconcile on name similarity alone.

Contrast: a ZIP-code move (07950 vs 07960) that the geocoder confirms as a real matched
address is a genuine location change and stays a hold absent a first-party relocation
statement.
