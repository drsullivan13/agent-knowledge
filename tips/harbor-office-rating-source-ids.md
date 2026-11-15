## Resolve a scored or near-threshold Harbor office’s review source
**Date:** 2026-11-15
**Context:** Harbor North Jersey agency audits
**Tags:** review aggregates, source IDs, runtime projection

### Problem / Observation
Some eligible agency aggregates came from the original regional release. Looking up all source IDs in the subsequent home-care import's decisions misses those older rows.

### Resolution / Insight
Use the coverage report's actual included aggregate source IDs. Join the home-care decisions by sourceId, or, for original regional releases, the exact office’s runtime sources by id. Both paths may represent the same underlying Google family.

### Commands / Code
Run from the Harbor checkout for the original BAYADA Morristown aggregate:
```sh
python3 - <<'PY'
import json
from pathlib import Path
base = Path('research/north-jersey')
def read(path):
    return json.loads((base / path).read_text())
pid = 'north-jersey-hp-hp0015347'
sid = read('home-care-coverage/report.json')['providers'][pid]['aggregates'][0]['sourceId']
decisions = {r['sourceId']: r['canonicalUrl'] for r in read('home-care-reviews/decisions.json') if r.get('aggregateRetained')}
print(decisions[sid] if sid in decisions else next(s['url'] for s in read('runtime/locationResearch.json')[pid]['sources'] if s['id'] == sid))
PY
```
