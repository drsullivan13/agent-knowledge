## Match Harbor mobile's native editorial style
**Date:** 2026-11-29
**Context:** HarborMobile SwiftUI views, no shared theme file beyond `HarborStyle`
**Tags:** harbor, swiftui, ios, design, style, serif, coastline

### Problem / Observation
Harbor mobile screens share an editorial look but there is no style guide; the tokens live in `Harbor/HarborApp.swift` and usage conventions are only visible in existing views (`CareViews.swift`, `TodayView`).

### Resolution / Insight
Reuse these exact tokens and patterns for any new Harbor iOS screen:
- Colors: `HarborStyle.ivory` (screen background), `.paper` (card fill), `.navy` (primary ink / preferred-state fill), `.teal` (accent, also app-wide `.tint`), `.secondaryInk` (supporting text).
- Editorial serif: `.font(.system(.largeTitle, design: .serif).weight(.medium))` for headlines; add `.accessibilityAddTraits(.isHeader)`.
- Coastline art: `Image("HarborCoast")` in `Assets.xcassets`, used resizable + scaledToFill at height 112, clipped to `RoundedRectangle(cornerRadius: 16)`, `.accessibilityHidden(true)`.
- Layout: `ScrollView` → `VStack(alignment: .leading, spacing: 20)`, `.frame(maxWidth: 620, alignment: .leading)`, `.padding(24)`, `.frame(maxWidth: .infinity)`, `.background(HarborStyle.ivory)`, inline nav title.
- Cards: `RoundedRectangle(cornerRadius: 16–18)` on `HarborStyle.paper`; tinted bordered buttons with `.foregroundStyle(HarborStyle.navy)`.
- Clipboard convention: `UIPasteboard.general.setItems(..., options: [.localOnly: true, .expirationDate: Date().addingTimeInterval(600)])` and a footnote that copy expires after 10 minutes.

### Commands / Code
Reference views: `Harbor/CareViews.swift` (TodayView, ProviderDetailView, BriefReviewView) and `Harbor/PersonalAgentHandoffView.swift` (three-tap agent rows with preferred-state navy fill, accessibilityIdentifier `agent.launch.<name>`).
