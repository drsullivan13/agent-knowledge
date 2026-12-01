## Verify changes to the private Harbor plan library
**Date:** 2026-12-01
**Context:** HarborMobile, SwiftUI, first-week draft persistence
**Tags:** Harbor, drafts, migration, identity, sign-in, regression tests

### Problem / Observation

An iPhone can hold several independent care plans, including guest drafts left behind after one is claimed at sign-in. Editing or completing an asynchronous save against whichever draft is currently selected can change the wrong family's plan.

### Resolution / Insight

Use a draft-bound editor with a stable scope and request UUID. Check compatibility with the legacy current and setAside files as well as retrying an interrupted guest-to-account transfer. The standalone proof exercises 300 extra drafts without a simulator or real family data.

### Commands / Code

From HarborMobile:

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
checks=$(mktemp -d)
xcrun swiftc Harbor/CalmWelcomeDraft.swift scripts/first-week-qa/verify-draft-isolation.swift -o "$checks/isolation"
"$checks/isolation"
```
