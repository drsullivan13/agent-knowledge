## Check Harbor observation counts by run and provider
**Date:** 2026-11-15
**Context:** Harbor staged research import validation
**Tags:** harbor, research, import, coverage, performance

### Problem / Observation

Each coverage row declares an observation count. Unresolved observations can explain a gap for a provider only within the same research run. Repeated filtering across the whole batch makes validation quadratic at scale.

### Resolution / Insight

Index counts by run and provider, including the null provider bucket. For each coverage row the legal interval is the exact count through the exact count plus that run's unresolved count. Count staged observations, including duplicates according to existing validation semantics. Compare complete results, including diagnostics and ordering, when changing this path.

### Commands / Code

```sh
cd ~/workspace/eldercare-concierge-poc
node --import tsx --test tests/research-import.test.ts
```
