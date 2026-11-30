## Launch installed personal agents from Harbor
**Date:** 2026-11-29
**Context:** SwiftUI, iOS, personal agent handoff
**Tags:** universal links, iPhone, ChatGPT, Claude, Meta Muse

### Problem / Observation
Opening a vendor homepage can land in Safari even with the agent installed. A successful general URL open alone cannot prove native delivery.

### Resolution / Insight
Match a route in the vendor’s Apple app association file. Use universalLinksOnly and offer the web destination as an explicit fallback. The live device accepted ChatGPT /#native, Claude /new, and Muse /chat. Keep the request in a device-local expiring pasteboard. Recheck associations if routing changes.

### Commands / Code
```sh
curl -fsSL https://app-site-association.cdn-apple.com/a/v1/muse.ai
```
```swift
UIApplication.shared.open(url, options: [.universalLinksOnly: true]) { opened in
    // Present the web option if delivery to an associated app failed.
}
```

On the physical iPhone, Claude's editable accessibility tree may expose a wrapper called chat-input whose value is nil after a paste. Tap the composer, send Command-V, and if the native Paste item appears, select it via app.descendants(matching: .any).matching(NSPredicate(format: "label ==[c] %@", "Paste")).firstMatch. Inspect textViews.allElementsBoundByIndex values for the exact synthetic draft before claiming success. This verified the saved-week status handoff on 2026-11-29.
