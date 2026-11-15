## Audit Harbor HCSF reviews against published offices
**Date:** 2026-11-14
**Context:** Harbor home-care review publication
**Tags:** harbor, hcsf, reviews, coverage, provenance, publication

### Problem / Observation

The all-status HCSF research roster, active county registrations, unresolved-county registrations and published runtime offices are different denominators. A missing runtime review record does not prove that a review search occurred.

### Resolution / Insight

Derive the published denominator from `markets` and the included `runtime/crosswalk.json` rows with `source: "NJ HP registry"`. On November 14, the published snapshot has 673 offices. The six county files contain 674 distinct active registration IDs. `HP0389400` is withheld with `office_address_or_zip_missing`. The unresolved-county file contains additional active registrations and must not enter a six-county published total.

Read scores through `getLocationResearch` and accounts through `individualReviews(research, getReviewCatalog(id))`. The baseline has zero scored HCSF offices, one eligible six-rating Google aggregate and two link-only accounts at BAYADA Morristown. These are published snapshot counts, not live-web coverage.

Historical catalog replay can fail independently of runtime tests. Both commands below reported `Official identity validator changed` before implementation in this session. The old editorial release pins the complete `release-reviews.py` hash. Do not refresh that pin merely to make a new importer pass. Revalidation and release approval are separate work.

### Commands / Code

Run from the Harbor checkout with Node 24 on PATH.

```sh
./node_modules/.bin/tsx tests/nj-experience-acquisition.test.ts --snapshot 2026-11-14 > /private/tmp/harbor-review-baseline.json
python3 -B scripts/regions/review-catalog.py check
python3 -B research/north-jersey/review-catalog-editorial/build.py --check
```

The snapshot command exercises the existing scorer and coverage functions. The historical replay commands validate release provenance, not just the already bundled runtime JSON.
