## Replay a researched-provider request in the Harbor storyboard
**Date:** 2026-12-01
**Context:** HarborMobile storyboard, mobile WebKit
**Tags:** shortlist, family choice, offline, office research

### Problem / Observation
A fixture can pass with a provider name in review while dropping the family preference before the desk prepares its offer.

### Resolution / Insight
Exercise review, reload, simulated acceptance and offer as one case. The dedicated QA cases also distinguish the current service area from a previous draft location. Include listings.js in both browser precache and native bundle when updating the provider catalog.

### Commands / Code
From HarborMobile, with a local Playwright installation:
```sh
QA_BROWSER=webkit QA_CASE=shortlist-choose-alternative PLAYWRIGHT_MODULE=/tmp/harbor-chatham-directory-source/node_modules/playwright node Preview/ConciergeStoryboard/QA.cjs
```
