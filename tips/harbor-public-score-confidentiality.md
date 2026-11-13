## Keep Harbor scoring diagnostics out of public responses
**Date:** 2026-11-13
**Context:** Harbor, Next.js, public research projections
**Tags:** harbor, scoring, confidentiality, provenance, nextjs, testing

### Problem / Observation

Hiding the calculation component did not protect scoring diagnostics in API responses, CSV downloads, or browser code. Retained notes also mixed scoring instructions with care-unit warnings and Medicare eligibility facts.

### Resolution / Insight

Keep `getLocationResearch()` and `getResearchCoverage()` internal. Use `publicLocationResearch()`, `publicExperience()`, and `publicResearchCoverage()` at public response boundaries. Keep `researchCoverageCsv()` for founder review and use `publicResearchCoverageCsv()` for the public download.

Remove private scoring clauses without deleting factual clauses in the same note. Preserve ordinary Medicare eligibility, unresolved mixed care-unit populations, source access limits, and distinctions between original averages and third-party proprietary scores.

The client-import regression follows static imports, dynamic imports, and `require()` calls. Check compiled JavaScript too. A TypeScript-only import does not ship the scorer.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
  ./node_modules/.bin/tsx --test tests/public-score-confidentiality.test.ts
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
  PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  PLAYWRIGHT_BASE_URL=http://127.0.0.1:4337 \
  ./node_modules/.bin/playwright test tests/e2e/score-confidentiality.spec.ts --reporter=list
```

Use a production build you own for port 4337. Do not rebuild `.next` beneath another agent's running server. Next.js 16.4 supports `experimental.turbopackAdditionalRoots` for resolving a symlinked dependency directory in an isolated validation copy.
