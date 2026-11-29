## Distinguish fallback buttons inside a SwiftUI stack
**Date:** 2026-11-29
**Context:** Harbor iOS, XCUITest, personal agent handoff
**Tags:** SwiftUI, accessibility, navigation, UI tests

### Problem / Observation
The consultation and share controls appeared with the same identifier in the live accessibility tree. A VStack-level accessibilityIdentifier overrode both child button identifiers. A failed query did not mean the visual control was missing.

### Resolution / Insight
Use a SwiftUI view id as the ScrollViewReader target. Put accessibility identifiers on the individual actionable controls, then test existence and hittability after a failed native link. Confirm the ZIP-specific and no-ZIP destinations separately.

### Commands / Code
```swift
VStack {
    NavigationLink("Continue this consultation in Harbor") { IntroConsultationsView() }
        .accessibilityIdentifier("agent.fallback.consultation")
}
.id("agent.launch.fallback")
```
