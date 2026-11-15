## Match registered offices to Overture Places

**Date:** 2026-11-15
**Context:** Regional business identity research with GeoParquet
**Tags:** overture, parquet, office-identity, discovery

### Problem / Observation

Large Places shards cover far more than the research area. Business directories can also associate a building with a different tenant or route franchise websites to headquarters.

### Resolution / Insight

Pin the dated Overture Places STAC collection and select shards by bounding box. Read Parquet footer statistics to select intersecting row groups, then fetch just the required identity columns using HTTP byte ranges. Validate HTTP 206 and Content-Range, cache by asset and byte range, and count bytes before retries. For Harbor's nine-county roster this transferred 71,163,399 bytes for 83 groups. Preserve the provider ID and Overture ID as a candidate crosswalk. Independently confirm branch, suite, phone and service on the operator page before publishing.

### Commands / Code

Inspect Harbor's saved query scope and exact numeric denominator from the project root:

```sh
jq '{source,bounds,officeDenominator,completedGroups,networkBytesForRegionalRead,registryOnlyByPriority}' research/north-jersey/home-care-pay-services/office-map-discovery.json
```
