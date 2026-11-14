## Keep Harbor submitted search identity local
**Date:** 2026-11-14
**Context:** Harbor dashboard, React search hook, Next production browser checks
**Tags:** harbor, react, search, performance, cancellation

### Problem / Observation

The dashboard's eager search also supplies the sidebar market and shortlist origin. Removing it changes existing behavior. Submitting the overview's unchanged defaults previously started a second identical request.

### Resolution / Insight

Keep the initial request. In useCareSearch, retain one hook-local submitted record with normalized fields and pending/succeeded/failed status. Set it synchronously when accepting work, compare all six fields before clearing results, and allow failed requests to retry. Gate completions on both abort status and submitted fields-object identity so a superseded completion cannot win before effect cleanup.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH \
npx tsx --test tests/use-care-search.test.ts tests/dashboard-search-loading.test.ts
```

Measure both initial JavaScript and cumulative bytes through search/detail. Splitting CareSearchView reduced initial decoded bytes but added one later chunk and a small total-byte overhead. Count actual API requests separately from browser transfer bytes. Keep source changes from concurrent work out of the comparison by building only the owned diff over the named baseline.
