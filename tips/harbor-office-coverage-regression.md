## Verify Harbor office coverage when the service area is unknown
**Date:** 2026-11-13
**Context:** Harbor provider Overview and GitHub Actions
**Tags:** harbor, office, coverage, playwright, github-actions

### Problem / Observation

The restored New Jersey ZIP browser test expected an old inline notice. The profile still reported that a location was an office, but its coverage caveat was conditional on a populated service-area field. The synthetic Hoboken office had no published service area and exercised the real missing case.

### Resolution / Insight

Keep the service-area value conditional on provider.serviceArea. Show the existing office coverage caveat when office || provider.serviceArea. Assert the address and caveat inside the named Overview panel in both browser projects. Verify against an isolated production build to avoid confusing Next development bundle loading with a coverage failure.

### Commands / Code

```sh
env -u GH_TOKEN -u GITHUB_TOKEN gh run view 43428730961 --repo drsullivan13/eldercare-concierge --log-failed
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4396 \
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
npx playwright test tests/e2e/regional-search.spec.ts --grep='restored NJ' --reporter=list
```

### Verify regional MCP leads

The find_care tool keeps exact ZIP matches in offices and fills unused capacity with regional_leads. Use 07928 for combined results, 07009 for regional-only results, and 07999 for postal-point-only geography. County overlap alone cannot establish an office serves an address. Check the exact service area statement and its source in published_service_area.

```sh
node_modules/.bin/tsx --test tests/mcp-public-consultation.test.ts
```
