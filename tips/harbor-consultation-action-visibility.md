## Check that consultation remains visible after a ZIP search
**Date:** 2026-11-29
**Context:** Harbor native Today, XCTest
**Tags:** iOS, UX, accessibility, QA

### Problem / Observation
An initial test scrolled before selecting the consultation action. It passed even though several office cards pushed the action below the screen.

### Resolution / Insight
Check that the button is hittable immediately after search and that its entire frame ends above the native tab bar. Use the actual tab bar frame so the check adapts to simulator size.

### Commands / Code
```swift
let chooser = app.buttons["todayConsultation"]
XCTAssertTrue(chooser.isHittable)
XCTAssertLessThan(chooser.frame.maxY, app.tabBars.firstMatch.frame.minY)
chooser.tap()
```
