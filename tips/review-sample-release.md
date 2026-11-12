## Preserve the visible population when publishing review highlights
**Date:** 2026-11-12
**Context:** Harbor / Next.js and Python regional releases
**Tags:** scoring, provenance, dates, reproducibility

### Problem / Observation

Selecting one consumer quotation per sentiment changes the apparent balance. Calculating a majority from those highlights can hide a real disagreement or create an artificial one.

### Resolution / Insight

Construct the scoring input before picking excerpts. Join it to the same exact provider and underlying publisher. Keep the number of visible rows and each eligible observation's source ID, sentiment and original date precision. Apply recency at evaluation time. Label the denominator as the visible sample, and keep the publisher's aggregate count separate.

### Commands / Code

Run from the Harbor checkout with its supported Node version active.

```sh
python3 -B scripts/regions/review-excerpts-test.py
python3 -B scripts/regions/release-reviews.py --check
python3 -B scripts/regions/normalize-nj.py --check
python3 -B scripts/regions/build-region.py --check
```
