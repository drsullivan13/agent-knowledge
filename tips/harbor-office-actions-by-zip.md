## Recheck office email by service ZIP
**Date:** 2026-12-01
**Context:** Harbor iOS office profiles, consultation chooser and guest pricing
**Tags:** Harbor, office identity, email readiness, SwiftUI

### Problem / Observation

A directory listing can serve a ZIP and publish a phone number while Harbor has no email delivery route for that exact office and ZIP. Inferring email from the listing led from the Chatham profile to a dead end.

### Resolution / Insight

Use OfficeEmailAvailability for email entry points. It scopes the readiness result to office, service ZIP and household. Offer the verified public phone or inquiry link while email is unknown. Keep the readiness check in the composer for restored navigation and stale routes.

### Commands / Code

From HarborMobile, locate the shared controls and the two complementary fixture tests before changing a contact entry point.

```sh
rg -n 'OfficeEmailAvailability|OfficeContactActions|OfficePublicContactLink' Harbor
rg -n 'testChathamWrongZIPReadiness|testChathamExactReady' HarborUITests
```
