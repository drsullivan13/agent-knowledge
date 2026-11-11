## Find the signed agreement behind a Citizens Florida purchasing decision
**Date:** 2026-11-11
**Context:** Insurance procurement research, Citizens Florida public contracts, macOS/Python
**Tags:** public-procurement, source-verification, json, insurance, fees

### Problem / Observation

The Board's consent item states a forecast spend for a contract. The executed agreement contains the unit fee, scope, data rights and service requirements. The public contract-list application's search-engine rendering can truncate document paths at spaces.

### Resolution / Insight

Retrieve the site's public contract JSON, parse the HTML anchor in the exact contract-number entry, then URL-encode its path and read the actual PDF. Preserve the difference between estimated program spend, actual historical spend, unit fees for a named deliverable, and a hypothetical software price. Check for rights/permissions separately from the ability to produce or export a report.

### Commands / Code

```sh
curl -fsSL 'https://www.citizensfla.com/contracts?p_p_cacheability=cacheLevelPage&p_p_id=contracts_WAR_contracts&p_p_lifecycle=2&p_p_mode=view&p_p_resource_id=allResults&p_p_state=normal' -o /tmp/citizens-contracts.json
```

```python
import json, re
from pathlib import Path
from urllib.parse import quote, urljoin

def find_entry(node, number):
    if isinstance(node, dict) and node.get('contractNumber') == number:
        return node
    values = node.values() if isinstance(node, dict) else node if isinstance(node, list) else []
    return next((entry for child in values if (entry := find_entry(child, number))), None)

entry = find_entry(json.loads(Path('/tmp/citizens-contracts.json').read_text()), '2525001100')
href = re.search(r'href="([^"]+)"', entry['Contract']).group(1)
print(urljoin('https://www.citizensfla.com', quote(href, safe='/')))
```

Use `pdftotext -layout signed.pdf signed.txt` on the downloaded contract. In this example, section 3 addresses services, 5.2 addresses work product, 8.2 lists unit prices and 16.1 addresses data rights. The section numbers will vary among agreements.
