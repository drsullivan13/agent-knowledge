## Verify HHCAHPS cards and contact enrichment
**Date:** 2026-11-15
**Context:** Harbor North Jersey catalog
**Tags:** CMS, HHCAHPS, provider phones, source replay

### Problem / Observation
A Medicare-certified agency may have a publishable patient survey despite insufficient commercial reviews. A nursing unit without a state crosswalk may still have a CMS telephone. A change in the source-only normalizer also changes its archived address capture baseline.

### Resolution / Insight
Match survey and nursing records on exact certification number. Use the CMS patient survey summary star, completed count (minimum 40), and published small-sample footnote. Preserve consumer-score precedence. Apply contact enrichment only in the runtime path and verify the source-only baseline byte-for-byte.

### Commands / Code
Run from the Harbor checkout:
```sh
node --import tsx --test tests/home-health-survey-cards.test.ts
python3 -B scripts/regions/normalize-nj-test.py
```
