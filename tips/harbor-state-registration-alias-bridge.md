## Resolve New Jersey home-care office names from exact state registrations
**Date:** 2026-11-14
**Context:** Harbor home-care research, North Jersey Consumer Affairs workbook and production roster
**Tags:** harbor, nj, registration, tradenames, dba, review-matching

### Problem / Observation

Statewide supply outputs and the live dashboard can have different membership. Four retained registrations have a PO box or city/ZIP conflict. Their regulatory identities remain resolvable. State-published trade names can link a brand to a legal entity, but a name alone does not identify its branch. Some rows show Active together with an expiration preceding capture.

### Resolution / Insight

Start from the published regional market and join the exact registration suffix to the state ledger's current primary source row. Read business names, DBA, phone and printed expiration directly from that row. Treat address conflicts and stale expirations separately from agency identity. Keep DBA strings intact; commas are common within corporate names.

### Commands / Code

From the Harbor repository root:

```sh
PYTHONPATH=scripts/regions python3 - <<'PYTHON'
from pathlib import Path
import json
from nj_collect import workbook_rows
base = Path("research/north-jersey/home-care-supply")
rows = {row["source_row"]:row for row in workbook_rows(base/"source/firms.xlsx")}
registrations = {r["registrationId"]:r for r in json.loads((base/"registrations.json").read_text())}
market = next(m for m in json.load(open("src/data/regional-markets.json")) if m["id"] == "north-jersey")
for office in market["providers"]:
    if office["category"] != "home-care":
        continue
    reg_id = office["id"].rsplit("-",1)[1].upper()
    row = rows[registrations[reg_id]["primaryRow"]]
    assert row["License/Registration"].strip().upper() == reg_id
    print(office["id"], row["Business Name"], row["DBAs"], row["Business Phone"])
PYTHON
```
