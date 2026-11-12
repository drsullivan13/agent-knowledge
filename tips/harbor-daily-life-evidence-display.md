## Preserve typed daily-life evidence in Harbor's display
**Date:** 2026-11-12
**Context:** Harbor daily-life and CMS staffing UI
**Tags:** harbor, provenance, daily-life, staffing, transport, testing

### Problem / Observation

Projecting an acquired `trip` fact into an activity group loses the distinction needed for transport coverage. The Bristal at Waldwick (`north-jersey-doh-nj13a021`) publishes scheduled trips, but its display text does not repeat the word transportation. Text-only gap detection incorrectly claimed transport arrangements were unknown.

CMS evidence's `retrievedAt` can also be an ISO timestamp, whereas `evidenceDate` accepts date-only strings and otherwise preserves the raw value.

### Resolution / Insight

Keep the acquired kind in the display projection. Use its typed meaning alongside legacy text matching when deciding evidence gaps. Do not promote transport-only facts into recreational trips. Preserve exact source URLs and the original fact wording.

Show CMS hours with role, period and suppression status. The CMS processing date is distinct from the staffing measurement period. Do not calculate a simultaneous ratio from daily hours.

### Commands / Code

```ts
acquiredKind: fact.kind

const publishedTransport = [...groups.values()].flat().some(({ fact }) =>
  fact.acquiredKind === "trip" || fact.acquiredKind === "transport",
);

evidenceDate(staffing.retrievedAt.slice(0, 10))
```

The relevant modules are `src/lib/daily-life-display.ts` and `src/components/daily-life.tsx`. The real-profile browser regression lives in `tests/e2e/daily-life.spec.ts`.

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4318 \
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' \
npx playwright test tests/e2e/daily-life.spec.ts --workers=1 --reporter=list
```
