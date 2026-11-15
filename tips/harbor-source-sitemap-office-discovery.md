## Locate missing home-care review profiles in a public publisher sitemap
**Date:** 2026-11-14
**Context:** Harbor NJ home-care review acquisition
**Tags:** harbor, home-care, sitemap, evidence, research

### Problem / Observation

Some exact registered offices have published reviews but are missing from their municipality's public care-type listing. A generic property slug can hide a locally branded office. The publisher’s sitemap is geographically clustered in its November 2026 snapshot.

### Resolution / Insight

Read the public sitemap index and the property partitions at a low rate. Compare slugs offline to the state register’s trade and legal names. Look near already confirmed office URLs in sitemap order to discover unlisted offices. Neighboring rows are discovery leads only. Verify address, unit, source family, denominator, every displayed account, and identity against the current register. In this run, Parsippany’s branch used the generic slug home-instead-home-care and Union's HomeWell used homewell-care-services-union. Never hardcode sitemap offsets in a matching or scoring rule.

### Commands / Code

After checking the current publisher terms and public robots rules, this snippet shows the XML parsing for sitemap entries and a neighboring set of discovery URLs from a locally captured URL list.

```python
from pathlib import Path
from xml.etree import ElementTree as ET

parts = [node[0].text for node in ET.parse("sitemap.xml").getroot()
         if "/properties-" in node[0].text]
urls = [node[0].text for part in parts
        for node in ET.parse(Path(part.rsplit("/", 1)[-1])).getroot()]
anchor = urls.index("https://www.mylivingchoice.com/property/home-instead-home-care")
print(urls[max(0, anchor-15):anchor+16])
```
