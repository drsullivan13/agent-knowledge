## Replay Harbor original review catalogs without private narratives
**Date:** 2026-11-12
**Context:** Harbor / Python offline review catalog and Next server reader
**Tags:** harbor, reviews, pagination, provenance, dedup, privacy, clean-clone

### Problem / Observation

MyLivingChoice public property pages can report dozens of Google ratings while exposing five original review articles and no next control. Google permalink wrappers and place IDs can differ for the same original review. A default replay that opens local raw HTML cannot run from a clean clone.

### Resolution / Insight

Keep reported counts separate from acquired accounts. Deduplicate exact provider plus the original `!1sCi...` or `!1sCh...` review token rather than the whole Maps wrapper. Preserve native report IDs for editorial joins. Follow only explicit same-location public pagination, with repeated URL/content/ID and page/byte bounds.

Use public privacy-safe receipts and hashed editorial release fingerprints for ordinary replay. Keep original bodies and author identities outside shared data. Audit private originals only through an explicit source-generator mode. Preserve an old provisional source link in an explicit verified alias when resolving its original permalink.

### Commands / Code

From `/Users/dansullivan/workspace/eldercare-concierge-poc`:

```sh
python3 -B scripts/regions/review-catalog.py plan
python3 -B scripts/regions/review-catalog.py build
python3 -B scripts/regions/review-catalog.py check
python3 -B scripts/regions/review-catalog-test.py
python3 -B scripts/regions/review-catalog-integration-test.py
npx tsx --test tests/review-catalog.test.ts
```

The shared reader is `src/lib/review-catalog.ts`. Its artifact is `src/data/review-catalog.json`. `research/review-catalog/manifest.json` records counts and hashes. Access decisions remain source-specific; public visibility is not a redistribution license.
