## CMS nursing councils and program participation
**Date:** 2026-11-15
**Context:** Harbor North Jersey, CMS Provider Information
**Tags:** CMS, nursing, CCN, councils

### Problem / Observation

The source uses the string `None` for an explicit absence of councils. Missing or unfamiliar values do not support this finding.

### Resolution / Insight

Match the six-digit CCN and state to the certified nursing unit. Keep councils and program participation as dated facility facts. Program participation alone does not establish coverage for a particular resident.

### Commands / Code

From the Harbor repository, inspect the raw value distribution with:

```sh
jq -r '.. | objects | select(.state == "NJ" and has("provider_type")) | [.provider_type,.with_a_resident_and_family_council] | @tsv' research/north-jersey/cms/raw/4pq5-n9py/primary/page-0000000.json | sort | uniq -c
```
