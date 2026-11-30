## Keep SwiftUI field titles accessible with persistent labels and custom prompts
**Date:** 2026-11-29
**Context:** HarborMobile first-week intake, SwiftUI Form, XCTest, iOS 27 simulator
**Tags:** swiftui, accessibility, voiceover, forms, prompts, dynamic-type, xctest

### Problem / Observation

After replacing placeholder-only fields with persistent captions and examples, the draft town field visually had a title, but the accessibility-size XCTest could no longer locate it by name. Hiding the duplicate caption from accessibility while relying on the control initializer's title left the accessibility tree exposing the example prompt instead.

### Resolution / Insight

Keep the visible caption above the field and explicitly set the accessible title on the actual TextField. For repeated fields, use a contextual label containing the shift number. Verify the name on an actual simulator at an accessibility size.

### Commands / Code

```swift
VStack(alignment: .leading) {
    Text("New Jersey town").accessibilityHidden(true)
    TextField("New Jersey town", text: $town, prompt: Text("e.g. Montclair"))
        .accessibilityLabel("New Jersey town")
}
```

```swift
app.launchArguments = ["-UIPreferredContentSizeCategoryName", "UICTContentSizeCategoryAccessibilityXL"]
app.launch()
XCTAssertTrue(app.textFields["New Jersey town"].waitForExistence(timeout: 5))
```

In HarborMobile, the full navigation and add/remove shift check is `DesignReviewTests/testAccessibleDraftIntake`.
