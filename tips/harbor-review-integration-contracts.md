## Preserve Harbor evidence identity across acquisition and UI
**Date:** 2026-11-12
**Context:** Harbor typed research readers, review catalog and concurrent acquisition
**Tags:** harbor, reviews, provenance, registry, aliases, clean-clone, integration-tests

### Problem / Observation

New catalog text can be discarded when the UI deduplicates by stable ID before upgrading an old link-only row. ID-only upgrades can also copy text to a contradictory original receipt. Search counts then disagree with the lazy review list. Global acquisition snapshots must not leak into caller-supplied market registries that reuse published IDs.

### Resolution / Insight

Use the same pure individualReviews merge and reviewAccountCounts functions for lazy /api/reviews and compact search counts. Count only trimmed excerpt or summary text. Require exact provider and original receipt identity. Permit a changed provisional link only through the reviewed retainedReview { id, url } alias emitted by the offline catalog builder. Keep the original stable ID, excerpt and concern flags while resolving the original link/date/source.

Attach dailyLife and nursingStaffing only when registry === markets. Custom registries use their own retained location records without inheriting the global account catalog. Cache compact counts per immutable published provider/record identity, not full cloned narratives on every search. Return copies of cached scalar counts.

Separate daily-life-display.ts from acquisition daily-life.ts. Explicit acquisition kinds preserve transport versus trips and nurse coverage hours versus ratios. Client components import data-independent types only.

Default catalog replay validates the editorial overlay using validate_public_release against safe source receipts, decisions and an independent release fingerprint. Private raw-page audits remain explicit. Never make ordinary public rebuilds depend on full review HTML that must not be committed.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH npx tsx --test tests/evidence-integration.test.ts tests/individual-review-integration.test.ts
python3 -B scripts/regions/review-catalog-integration-test.py
python3 -B scripts/regions/review-catalog.py check
python3 -B research/north-jersey/review-catalog-editorial/build.py --check
python3 -B research/north-jersey/review-catalog-editorial/build.py --check --audit-private-captures
```

The actual North Hill listing reports 38 mixed campus ratings but yields only four explicitly identified Pines Edge nursing accounts. Keep that scopeNote visible and never add its mixed-scope aggregate to the nursing-unit score.
