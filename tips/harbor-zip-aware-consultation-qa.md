## Check the consultation chooser after a ZIP search
**Date:** 2026-11-29
**Context:** HarborMobile, SwiftUI, hosted public directory
**Tags:** Chatham, consultation, iOS, QA

### Problem / Observation
A direct office review from search can work while Today's separate consultation button opens the no-ZIP pilots. Test both navigation paths. XCTest can scroll to an offscreen element on tap, masking friction.

### Resolution / Insight
Validate a fresh launch and then a sourced ZIP search independently. On the ZIP path, check the consultation action's frame against the viewport before tapping, check the branch and exclude unrelated pilots. Inspect the auth heading for the same office on the published web route.

### Commands / Code
```sh
curl -fsSL 'https://eldercare-concierge-one.vercel.app/api/search?zip=07928&category=home-care&evidence=service-area&response=compact' | jq '.providers[] | [.id,.name]'
```
