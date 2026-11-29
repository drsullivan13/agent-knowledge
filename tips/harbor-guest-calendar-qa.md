## Verify Harbor guest access to a live care consultation
**Date:** 2026-11-29
**Context:** Harbor iOS, public agency scheduling
**Tags:** iOS, Harbor, onboarding, XCUITest, WellCare

### Problem / Observation

An HTTP 200 on the office booking page proves that the page loaded. It does not establish that a family can reach a selectable time. Simulator call actions should also be tested without calling a real office.

### Resolution / Insight

Run the signed-out live-directory UI test with the test-runner environment prefix. It measures launch to an actionable intake number. Separately run the existing WellCare read-only calendar adapter for an upcoming date. Inspect the returned starts without invoking the submission adapter.

### Commands / Code

From HarborMobile with a booted iPhone simulator:
```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer TEST_RUNNER_HARBOR_LIVE_DIRECTORY_QA=1 xcodebuild -scheme Harbor -destination "id=$SIMULATOR_UDID" -parallel-testing-enabled NO CODE_SIGNING_ALLOWED=NO -only-testing:HarborUITests/HarborUITests/testMontclairGuestCanReachIntakeAndInspectEvidence test
```

From the eldercare-concierge checkout:
```js
import { chromium } from "playwright";
import { readSlots } from "./scripts/public-form/wellcare.mjs";
const browser = await chromium.launch({ channel: "chrome", headless: true });
try {
  const page = await browser.newPage({ timezoneId: "America/New_York", locale: "en-US" });
  console.log(await readSlots(page, process.argv[2]));
} finally {
  await browser.close();
}
```

### Mobile weekly calendar

A mobile viewport shows week navigation. The desktop adapter expects month navigation. In mobile Playwright QA, choose an available date using its gridcell, then tap the visible time text. Tapping the radio input directly can time out because its label overlays the input. Assert the checked radio, the booking form heading and the final action. The read-only test ends before entering family details.

```js
await main.getByRole("gridcell", { name: /December 1, 2026 Available Spots/ }).tap();
const day = main.getByRole("group", { name: /Availability for Tuesday/ });
await day.getByText("8:30 am", { exact: true }).tap();
await main.getByRole("radio", { name: "8:30 am", checked: true }).waitFor();
await main.getByRole("button", { name: "Next", exact: true }).tap();
await main.getByRole("heading", { name: "Client Details", exact: true }).waitFor();
```

Select the date and time from the current live grid when repeating this check.
