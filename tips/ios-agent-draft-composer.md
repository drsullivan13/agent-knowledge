## Verify a personal agent's editable composer
**Date:** 2026-11-29
**Context:** Harbor iOS, SwiftUI, universal links
**Tags:** ios, agent, deep-link, draft, QA

### Problem / Observation

An accepted universal link proves app routing only. A vendor may ignore a query argument, require authentication, or treat a different argument as an immediate submission.

### Resolution / Insight

On a physical iPhone 14 Pro Max, ChatGPT 1.2026.321 opened the root link with a prompt parameter but did not expose the neutral sample in an editable field. Use native open and an expiring local pasteboard for that route. Claude 1.261123.51 accepted the /new?q= sample in an editable composer on the same device. Claude Academy builds /new?q= links and Anthropic documents editable drafts for its desktop counterpart. Check the installed iOS composer independently with a neutral sample and use an expiring local clipboard fallback. The XCUITest runner on a physical device can require on-device authentication even when installing an app already works. Respect a canceled authentication challenge.

### Commands / Code

```swift
components.queryItems = [URLQueryItem(name: parameter, value: draft)]
components.percentEncodedQuery = components.percentEncodedQuery?.replacingOccurrences(of: "+", with: "%2B")
UIApplication.shared.open(url, options: [.universalLinksOnly: true])
```

For native QA use XCUIApplication(bundleIdentifier:) and assert the neutral sample appears as the value of a textView or textField. Keep fallback browser URLs free of message contents.
