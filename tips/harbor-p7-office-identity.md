## Compare a P7 operator lead to the original NJ business registration
**Date:** 2026-11-24
**Context:** HarborMobile editorial research, NJ health care service firm XLSX
**Tags:** NJ, HCSF, first-party, evidence, registry, XLSX, P7

### Problem / Observation

A current business page may omit the floor or give a different ZIP even when its agency name and street match. The November 15 export has inline-string cells, a nonstandard worksheet filename and styles that some Excel libraries reject. Previously retained operator service facts can include third-party identity bridges.

### Resolution / Insight

Look up the registration’s primary workbook row in the catalog reconciliation. Read sparse cells by column letter. Columns A, B, F, H, I, J, K and L contain legal name, registration, DBAs, street, town, domestic state, alternate state/province and ZIP. Retain location-specific qualification when an operator page lists the exact HP number but omits a street or prints another suite. Keep indexed excerpts identifiable when the direct source is unavailable.

### Commands / Code

From the pinned Harbor catalog checkout:

```sh
python3 - <<'PY'
import json, re, zipfile
from pathlib import Path
from xml.etree import ElementTree
base = Path('research/north-jersey/home-care-supply')
registration = 'HP0286200'
record = next(r for r in json.loads((base / 'registrations.json').read_text())
              if r['registrationId'] == registration)
with zipfile.ZipFile(base / 'source/firms.xlsx') as workbook:
    sheet = ElementTree.fromstring(workbook.read('xl/worksheets/sheet.xml'))
row = sheet.find(f".//{{*}}row[@r='{record['primaryRow']}']")
fields = {re.sub(r'\d', '', cell.get('r')): ''.join(cell.itertext()).strip()
          for cell in row}
print({col: fields.get(col) for col in 'ABFHIJKL'})
PY
```
