## Expand Harbor office reviews without double-counting location evidence
**Date:** 2026-11-14
**Context:** Harbor / North Jersey office discovery and scoring
**Tags:** harbor, reviews, office identity, discovery, deduplication

### Problem / Observation
Public city directory pages can redirect even when the publisher has exact office review pages elsewhere in its property sitemap. Initial registry searches also miss companies operating under state-listed trade names.

### Resolution / Insight
Compare the entire registry legal-name and DBA table to the publisher's sitemap, then corroborate candidates by street, suite, municipality and care entity. Inspect the complete visible review window, including critiques and employee or training accounts. Combine approved rows with the existing immutable input by canonical page before publishing. The publisher writes a replacement release, so submitting a delta alone drops prior office reviews.

### Commands / Code
```sh
python3 -B scripts/regions/home-care-reviews.py --input /tmp/combined-reviewed-office-batch.json
python3 -B scripts/regions/home-care-reviews.py --check
node --import tsx --test tests/home-care-reviews.test.ts
```
The previous input path is in `research/north-jersey/home-care-reviews/manifest.json` at `inputs.reviewedInput.path`. Verify the actual branch experience, denominators and account count through `/api/research?id=...` and `/api/reviews?id=...`.
