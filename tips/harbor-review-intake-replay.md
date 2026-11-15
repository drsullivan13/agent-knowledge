## Preserve reviewed office evidence when staging new public reviews
**Date:** 2026-11-14
**Context:** Harbor HCSF office review publication
**Tags:** harbor, review, registry, replay, provenance

### Problem / Observation

A later unapproved collector intake once replaced an already-reviewed release with an empty supplement. The old crosswalk also stored ZIP+4 while public search displays the five-digit ZIP. Fresh HCSF crosswalk entries point directly to the source XLSX.

### Resolution / Insight

Write pending input to its own hash-pinned intake record. Keep the released supplement and manifest active until an independently reviewed batch is ready. For HCSFs, honor the exact workbook vintage and source row with the registration ID; compare five-digit ZIPs alongside the legal office identity, registered address and city.

### Commands / Code

From the Harbor dashboard checkout, check real publication then test pending ingestion and previously published content:

```sh
python3 -B scripts/regions/home-care-reviews.py --check
python3 -B scripts/regions/home-care-reviews-test.py
node --import tsx --test tests/home-care-reviews.test.ts
```
