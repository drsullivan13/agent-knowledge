## Reconcile Harbor Facebook counts before claiming new evidence
**Date:** 2026-11-13
**Context:** Harbor North Jersey Facebook release and profile UI
**Tags:** harbor, facebook, provenance, privacy, reconciliation, playwright

### Problem / Observation

The latest Facebook research branch can already be included in production. A source refresh is not necessarily new information. The North Jersey release contains 84 audited rows but only 65 exactly linked rows. Eight published observations form two findings.

The public `withheldCount` means all unpublished exactly linked candidate rows. Its total of 57 includes excluded promotions and other unsuitable material. The private audit disposition `withheld` has only two rows. These counts are different populations.

An excerpt-bearing finding used to hide its neutral summary inside a closed disclosure. Showing the summary beside the excerpt improves access without creating new evidence.

### Resolution / Insight

Compare each production `facebookResearch` location against `research/north-jersey/facebook/reconciliation/reviewed-coverage.json`. Reconcile every remote observation ID against `release-audit.json`. Count original threads separately from observation rows.

Keep personal-profile accounts, index-only comments, promotional material, unknown identity, and unknown coverage separate. Source visibility does not authenticate a relationship or make an aggregate eligible.

Test the actual summary's visibility before opening “Context and limits.” Open the separate provenance disclosure with the keyboard. Assert original thread links, source observation IDs, post dates, limitations, and desktop/mobile overflow.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
python3 -B scripts/regions/facebook-release.py --check
python3 -B scripts/regions/facebook-release-test.py
node_modules/.bin/tsx --test tests/facebook-research.test.ts
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4318 \
node_modules/.bin/playwright test tests/e2e/facebook-research.spec.ts \
  --workers=1 --reporter=list --output=/tmp/harbor-facebook-owned-e2e
```
