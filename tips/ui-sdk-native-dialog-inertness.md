## Check native modal inertness before adopting SDK overlays
**Date:** 2026-11-12
**Context:** Harbor, UI SDK 0.1.0-beta.1, native HTML dialog
**Tags:** harbor, ui-sdk, toast, dialog, accessibility, portals, strict-mode

### Problem / Observation

Harbor's `Modal` calls `HTMLDialogElement.showModal()`. A sibling manual popover can paint above that dialog while its controls remain inert.

A Chrome probe confirmed that a popover button outside a native modal could not receive focus. Moving its existing host inside the dialog made the same button focusable.

The SDK's native-dialog behavior must be checked separately from its SDK-managed dialog behavior. Its announcer implementation appends live regions to `document.body`. A visible toast inside a native dialog does not establish that its announcement is accessible.

### Resolution / Insight

Use one stable portal target when a notification must follow native dialogs. Moving the host preserves the portal target identity. Changing React's portal target remounts its children. Re-show a manual popover after moving its host if the move closes it.

Inspect `@ui-sdk/core/dist/foundation/platform/announce.js` and `layers.js` when assessing announcements and modal exemptions. DOM assertions do not establish what VoiceOver speaks.

For repeated notification events, assign a fresh event ID. The SDK updates an existing ID, increments its version, and restarts its timer. Calling the toaster again after dismissal recreates that ID. Guard effect delivery separately, including React Strict Mode replay.

When removal disconnects a dialog opener, return focus to a surviving control or heading and allow the browser to scroll that fallback into view. `getClientRects()` and Playwright `toBeVisible()` both accept off-screen controls. A mobile shortlist probe restored focus to a button at `top: -207px` while `scrollY` remained 485. Include `toBeInViewport()` in fallback-focus checks, and do not use `preventScroll: true` blindly for replacement targets.

After the final toast closes, check pointer hit testing as well as the missing region role. A padded, empty toast list can leave a transparent top-layer hitbox. In Harbor the empty list measured 400 by 6 pixels and still captured `elementFromPoint()` until its pointer behavior was handled.

### Commands / Code

This browser probe distinguishes paint order from focus access:

```js
dialog.showModal();
region.showPopover();
undo.focus();
console.assert(document.activeElement !== undo);
region.hidePopover();
dialog.append(host);
region.showPopover();
undo.focus();
console.assert(document.activeElement === undo);
```

Run Harbor's browser checks with the installed Chrome and the existing development server. Do not rebuild shared `.next` output:

```sh
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4329 \
npx playwright test tests/e2e/harbor.spec.ts --grep 'browser storage failure' \
	--reporter=list --output=/tmp/harbor-toast-e2e
```
