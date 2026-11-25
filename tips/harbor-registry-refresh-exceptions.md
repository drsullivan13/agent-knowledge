## Compare NJ registration currency across statewide exports

**Date:** 2026-11-24  
**Context:** Harbor mobile home-care editorial queue, NJ Health Care Services XLSX  
**Tags:** Harbor, NJ HCSF, registry, expiry, duplicates, editorial

### Problem / Observation

A refreshed statewide workbook can add raw rows, change expiry, and move offices. A raw row count is neither a unique-registration count nor an updated market denominator. For example, HP0365500 has an older Expired Glen Rock row followed by an Active Somerset row. A first-row join would attach the wrong office.

### Resolution / Insight

Read the sparse workbook cells by column letter as in [the identity check](harbor-p7-office-identity.md). Scope the comparison to the frozen queue plus approved IDs. Group every workbook row by the registration, identify Active rows and check whether their name, DBA, street/unit, city, state and postal code agree before choosing a row. Keep other-status rows as historical receipts. Compare Active status and the printed expiry independently. An Active row with a past date leaves currency unresolved.

### Commands / Code

With parsed row dictionaries keyed by workbook column letter, apply the following checks before attaching evidence:

```python
from collections import Counter
from datetime import date, timedelta

active = [r for r in records_by_registration[registration] if r['D'] == 'Active']
assert active
assert len({tuple(r.get(c, '') for c in 'AFHIJKLDE') for r in active}) == 1
expiry = date(1899, 12, 30) + timedelta(days=int(float(active[0]['E'])))
currency_hold = expiry < check_date
old_counts = Counter(r['B'] for r in old_rows)
live_counts = Counter(r['B'] for r in live_rows)
print(live_counts - old_counts, old_counts - live_counts)
```
