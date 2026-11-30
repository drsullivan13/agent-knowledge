## Keep persistent form labels discoverable at accessibility sizes
**Date:** 2026-11-29
**Context:** Harbor, SwiftUI Form, Xcode UI testing, iOS 27 iPhone 17e simulator
**Tags:** swiftui, accessibility, dynamic-type, xctest, form, voiceover

### Problem / Observation

The first-week intake rendered a heading above each text field and used a custom example prompt. With the repeated visual heading hidden from accessibility, the town input was visible in an AX XL screenshot, but XCUI could not locate a text field named “New Jersey town”.

### Resolution / Insight

Set the actual field's accessibility label explicitly. Keep the example short and separate from the field name. After the change the same screenshot flow could retrieve the town field by name and interact with the rest of the form.

### Commands / Code

```swift
TextField("New Jersey town", text: $town, prompt: Text("e.g. Montclair"))
    .accessibilityLabel("New Jersey town")
```

Use the app launch preference to exercise large text without changing the entire simulator. Verify the setting visually in an attached screenshot, then check the field by semantic name:

```swift
app.launchArguments = ["-UIPreferredContentSizeCategoryName", "UICTContentSizeCategoryAccessibilityXL"]
app.launch()
// Navigate to the intake form.
XCTAssertTrue(app.textFields["New Jersey town"].isHittable)
```
