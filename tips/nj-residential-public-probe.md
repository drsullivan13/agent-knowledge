## Bound NJ residential discovery by host and exact licensed unit
**Date:** 2026-11-13
**Context:** NJ Outreach Python residential_probe.py
**Tags:** nj, doh, facid, outreach, ssrf, privacy, corporate-domains

### Problem / Observation

The regional catalog has 262 included crosswalk rows whose source is `NJ DOH All_LTC`. That is not the statewide workbook denominator. FACEMAIL describes correspondence, not family inquiry purpose. Corporate homepages and location-directory cards can mention many licensed units without establishing a contact for any particular one.

### Resolution / Insight

Join `runtime/crosswalk.json` to raw `state/raw/ltc.xlsx` by exact `officialId == FacID` and `sourceRow`, checking `sourceSha256` against the raw workbook and its receipt. Keep only FACEMAIL's domain as a discovery hint. Match a facility name in a primary title or h1 with city/street evidence. Directory h2 cards are insufficient. Check collocated catalog units and campuses for distinct primary unit names.

Use one normalized-host queue and five GETs per host, counting redirects. Cache exact URLs, reject generic third parties and free mailbox domains, and pin vetted public DNS addresses with curl `--resolve` and `--noproxy '*'`. Follow no unverified cross-host redirects. Persist hashes, anchor selectors, purpose matches, request counts and failures, not raw HTML or rejected mailbox values. Keep every candidate pending manual.

### Commands / Code

```sh
cd "/Users/dansullivan/Documents/ChatGPT/Elder/Research/NJ Outreach"
python3 -B residential_probe.py --self-test
python3 -B -m unittest -v test_residential_probe
```

`python3 -B residential_probe.py` runs the live GET probe with a 210-second deadline. It refuses to overwrite existing `residential-observations.jsonl` or `residential-candidates.csv`. An explicitly chosen fresh existing output directory can be supplied with `--output /absolute/path`. Artifact tests validate the default output directory.
