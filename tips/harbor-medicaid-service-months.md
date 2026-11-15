## Medicaid history by service and organization
**Date:** 2026-11-15
**Context:** Harbor North Jersey office evidence
**Tags:** Medicaid, HCPCS, NPI, Factory Droid

### Problem / Observation
A single last claim month per organization can mask earlier evidence of a different service.

### Resolution / Insight
Require equal organization identifiers for billing and servicing, then select the last published month separately per service and NPI. Retain only codes observed in that month. The practice address identifies the organization. Claims cannot establish where a patient received care. For read-only public-source research, use automatic Droid model selection with a plain prompt.

### Commands / Code
```sh
droid exec --model auto --cwd "$PWD" "Review the public source for office-level survey coverage."
python3 scripts/regions/audit-medicaid-personal-care.py --parquet /tmp/spending.parquet --nppes research/north-jersey/home-care-nppes/verified-branch-facts.json --output /tmp/claims.json
```
