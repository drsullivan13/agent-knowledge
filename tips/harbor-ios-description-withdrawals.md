## Verify agency description withdrawals on iOS
**Date:** 2026-11-24
**Context:** Harbor SwiftUI directory and Supabase
**Tags:** Harbor, iOS, editorial review, offline, App Intents

### Problem / Observation

A saved directory snapshot can outlive an editorial withdrawal. Even an older bundled office can bring back retired prose after a restart. The family journal and the public ZIP API are contact sources, not editorial approval records.

### Resolution / Insight

Persist the last successful reviewed-office result separately from the family journal. An empty result is a valid withdrawal of all descriptions. Consult the same snapshot in App Intents. Treat the bundled snapshot as first-install evidence only when no successful remote snapshot has been recorded.

### Commands / Code

From the Harbor iOS repository run:

```sh
sh DirectoryTests/run.sh --live
python3 scripts/listing_gaps.py --catalog /path/to/eldercare-concierge-poc --check
```
