## Replay Harbor NPPES office identity from registry input
**Date:** 2026-11-29
**Context:** Harbor North Jersey NPPES release replay
**Tags:** NPPES, registry, SHA-256, intake phone

### Problem / Observation

Chatham's fingerprint failed when the release hashed the customer-facing catalog. Its reviewed intake overlay reformatted a phone number without changing the registered office.

### Resolution / Insight

The offline NPPES verifier fingerprints the identity fields of src/data/regional-markets.json. Use the same snapshot before applying reviewed contact or description overlays. Preserve the full hash comparison. Check the retained exact NPI lookup, registration address and phone if any identity field differs. For a changed registration, reverify the office rather than accepting a new hash without evidence.

### Commands / Code

```sh
node --import tsx scripts/release-home-care-office-identifiers.ts --check
node --import tsx --test tests/home-care-office-identifiers.test.ts tests/home-care-reviews.test.ts
```
