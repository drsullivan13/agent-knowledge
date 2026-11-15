## Stage a nursing identity bridge without migrating saved provider IDs
**Date:** 2026-11-15
**Context:** Harbor NJ offline normalization and official review release
**Tags:** harbor, nursing, identity, crosswalk, saved-profiles, review-release

### Problem / Observation

Sinai Newark has retained NJ DOH NJ60713 and CMS 315236 records for one nursing unit. The normalizer requires exact normalized names as well as a unique street and ZIP, so its differing AND and ampersand spellings retain two IDs. `createMarketRegistry` requires nursing clinical evidence to stay on its `cms-CCN` ID. `useSavedProviders` filters resolved profiles by exact saved ID. A direct merge therefore needs a separate stored-ID and caller migration.

### Resolution / Insight

`stage_sinai_identity_bridge` adds evidence-backed `verifiedIdentityBridge` metadata to the two crosswalk rows without modifying providers, source-only address baselines, existing `cmsCcn` fields, review evidence or gate statuses. `reviewRecipient` names `north-jersey-doh-nj60713` with official ID `NJ60713`. CMS 315236 remains `included_cms_only` and fails the existing official review gate. Previously CMS-bound observations cannot silently be relabeled because `validate_identity` rejects an observed provider ID that differs from the approval.

The evidence input pins exact retained source facts and the canonical JSON fingerprint of the selected `identityEvidence` object in `experience-acquisition/wave-two/residential-location-holds.json`. Unrelated hold entries can change without changing that selected fingerprint. Normalization still records the consumed full file hash for reproducibility.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH python3 -B scripts/regions/normalize-nj-identity-test.py
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH python3 -B scripts/regions/normalize-nj-test.py
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH python3 -B scripts/regions/release-reviews-test.py
```

These tests normalize in memory and validate temporary artifacts, not shared runtime outputs.
