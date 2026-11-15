## Verify a Harbor office accreditation release
**Date:** 2026-11-15
**Context:** Harbor, North Jersey, Next.js, ACHC and CHAP
**Tags:** accreditation, CHAP, ACHC, exact branch, offline replay, isolated API tests

### Problem / Observation

A home-care directory may list several addresses under the same organization identifier. Its detail panel can also include an expired program cycle. The Harbor API integration harness copies src/data and src/lib into isolated temporary apps. An import from the research tree can therefore pass a production build while failing realistic integration tests.

### Resolution / Insight

Join each directory location to the state registration by full address and legal name or registered trade name. For CHAP corroborate the displayed office phone. Bind dated scope to the matching location and explicitly distinguish directory-only listings. Keep receipts and the replay under research. Write the single public runtime projection into src/data.

### Commands / Code

Run from the Harbor dashboard checkout.

```sh
python3 -B research/north-jersey/home-care-accreditation-extension/replay.py --check
node_modules/.bin/tsx --test tests/office-directory.test.ts tests/home-care-reviews*.test.ts
node research/north-jersey/home-care-coverage/audit.cjs --self-test
```

### Updating the regional catalog

When the county evidence normalizer changes the regional catalog, two other releases track its file digest even when the provider IDs, scores and staffing metrics stay identical. Regenerate both and inspect their diffs.

```sh
python3 -B scripts/regions/normalize-nj.py
python3 -B scripts/regions/build-region.py
python3 -B scripts/regions/home-care-reviews.py
python3 -B scripts/prepare-nursing-staffing.py
python3 -B scripts/regions/home-care-reviews.py --check
python3 -B scripts/prepare-nursing-staffing.py --check
```
