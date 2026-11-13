## Use the official UI SDK Tabs without remounting Harbor research
**Date:** 2026-11-12
**Context:** Harbor, React 19, UI SDK beta Tabs pilot
**Tags:** harbor, ui-sdk, tabs, react, accessibility, bundle-size, strict-mode

### Problem / Observation

The public official packages are `@ui-sdk/react@0.1.0-beta.1` and `@ui-sdk/core@0.1.0-beta.1`. React exposes component subpaths, not a root barrel. Version-matched docs ship inside the packages. Replacing each provider pane with a separate unmounting panel would remount `LocationResearch` and refetch its evidence.

### Resolution / Insight

Import `Tabs`, `TabsList`, `TabsPanel`, and `TabsTab` from `@ui-sdk/react/tabs`. Control Tabs with the existing `ProfileNavigation.pane`. A single `TabsPanel value={navigation.pane}` updates SDK-owned panel IDs and tab relationships while preserving its child research instance. Render the Details-only subtree conditionally, not in a hidden div. Existing CSS using `aria-selected` works unchanged.

Verify both directions of the ARIA relationship, one actual mounted panel, one roving tab stop, arrow wrapping, Home/End/Escape, and source-target focus from overview actions. Count research requests immediately after opening and assert tab switches do not increase that count. Do not require exactly one initial request in Next development mode, where Strict Mode can replay the effect.

The adapter adds roughly 19 KB gzip to an isolated minified dashboard esbuild bundle with React and Next external. This is a meaningful size cost, not a measured Next production chunk delta. Compare old and new provider implementations against the same surrounding source when other tasks are editing the checkout.

### Commands / Code

```sh
npm install --save-exact @ui-sdk/react@0.1.0-beta.1 @ui-sdk/core@0.1.0-beta.1
```

Read `node_modules/@ui-sdk/react/docs/components/tabs.md` and `node_modules/@ui-sdk/core/dist/components/tabs/tabs.js` for the installed contract. Use the existing Chrome for browser tests:

```sh
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4329 \
npx playwright test tests/e2e/location-research.spec.ts --grep 'profile tabs expose' --reporter=list
```
