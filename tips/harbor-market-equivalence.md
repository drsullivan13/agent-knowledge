## Compare Harbor market outputs before and after a refactor
**Date:** 2026-11-15
**Context:** Harbor market registry and review supplements
**Tags:** Harbor, refactor, equivalence

### Problem / Observation
A provider lookup refactor can change ordering, deduplication or market ownership while leaving the number of records unchanged.

### Resolution / Insight
Hash the complete assembled markets and published review catalogs on each revision, with the same Node version and data. Compare search responses and rendered HTML separately because the market hash covers data assembly only.

### Commands / Code
From the Harbor checkout, run before and after the change:
```sh
node --require tsx/cjs -e 'const m=require("./src/lib/markets.ts"); console.log(require("node:crypto").createHash("sha256").update(JSON.stringify([m.markets,m.publishedReviewCatalogs])).digest("hex"))'
```
