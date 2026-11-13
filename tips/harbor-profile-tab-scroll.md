## Reset Harbor profile scrolling after the pane commits
**Date:** 2026-11-12
**Context:** Harbor, React layout effects, UI SDK Tabs, Playwright
**Tags:** harbor, ui-sdk, tabs, scrolling, sticky, playwright

### Problem / Observation

Calling `profile.scrollIntoView()` immediately after `setNavigation()` uses the previous pane's layout. Switching through Overview, Costs, Reviews and Details left the Details heading above the sticky header on both mobile and desktop.

Playwright's `locator.click()` can itself scroll a sticky tab's ancestor. An exact same-pane scroll-preservation check changed from 600 to 543 before the click handler, but clicking its current bounding-box center with `page.mouse.click()` preserved 600. Do not alter the app to compensate for browser automation's preparatory scrolling.

### Resolution / Insight

Use a layout effect keyed by the committed pane and target ID. Track the previous pane with a ref, then reset only the nearest dialog when the pane actually changes without an explicit target. Do not focus anything, reset on ordinary renders, or replace the SDK tabs. Keep existing explicit-target focus and scrolling in the research components.

### Commands / Code

```tsx
const previousPane = useRef(initialPane);
useLayoutEffect(() => {
  const paneChanged = previousPane.current !== navigation.pane;
  previousPane.current = navigation.pane;
  if (paneChanged && !navigation.targetId) {
    profile.current?.closest("dialog")?.scrollTo({ top: 0 });
  }
}, [navigation.pane, navigation.targetId]);
```

```sh
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4329 \
npx playwright test tests/e2e/provider-profile-scroll.spec.ts --workers=1 --reporter=list
```
