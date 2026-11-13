## Keep Harbor autocomplete scrolling and Escape inside the popup
**Date:** 2026-11-12
**Context:** Harbor, UI SDK 0.1.0-beta.1, axe 4.14
**Tags:** harbor, ui-sdk, autocomplete, accessibility, keyboard, playwright

### Problem / Observation

A scrolling `AutocompleteContent` produced an axe `scrollable-region-focusable` violation because the scrolling element had presentation semantics, not the controlled listbox. Escape from the input also reached the desktop filter handler and closed the entire filter form.

### Resolution / Insight

Keep the bounded popup a flex column with hidden overflow. Put vertical scrolling on `AutocompleteList`, which is the listbox controlled by the combobox. Stop Escape propagation only while the autocomplete popup is eligible and open. Leave the SDK's own Escape handling intact so it closes the popup and keeps focus in the input. The next Escape can reach the surrounding drawer or filter form.

### Commands / Code

```css
.content {
  display: flex;
  flex-direction: column;
  max-height: min(340px, var(--available-height, 340px));
  overflow: hidden;
}
.list {
  min-height: 0;
  overflow-y: auto;
  overscroll-behavior: contain;
}
```

```tsx
<AutocompleteInput
  onKeyDown={(event) => {
    if (event.key === "Escape" && open && eligible)
      event.stopPropagation();
  }}
/>
```

Verify keyboard selection, touch selection, free-text Enter submission, delayed stale requests, ZIP changes and axe checks through the integrated filter form.

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4318 \
./node_modules/.bin/playwright test tests/e2e/provider-town-autocomplete.spec.ts --reporter=list --output=test-results/autocomplete-final
```
