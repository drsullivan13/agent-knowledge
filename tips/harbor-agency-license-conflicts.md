## Check published license numbers before accepting an address match
**Date:** 2026-11-24
**Context:** Harbor NJ home-care editorial research
**Tags:** Harbor, branch identity, NJ HCSF, franchise, expired license

### Problem / Observation

An official franchise page can show the correct street and suite but display an expired license belonging to another operator. The Old Bridge Right at Home contact page listed HP0043700 while the active office in the pinned registry was HP0052100.

### Resolution / Insight

Look up both exact numbers in the original NJ firms workbook. Preserve both identities, dates/statuses and sources. Hold service attribution when the operator is ambiguous; a website match or a trade name does not resolve it.

### Commands / Code

From the catalog checkout, locate the retained records and original workbook:

```sh
rg -il 'hp0052100|hp0043700' research/north-jersey/home-care-supply | head
rg --files | rg -i 'firms.*xlsx'
```
