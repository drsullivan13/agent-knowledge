## Evidence rules for Harbor home-care office publication decisions
**Date:** 2026-11-25
**Context:** Harbor editorial pipeline; North Jersey HP office description audits (decision-5/6.json batches)
**Tags:** harbor, editorial, publication, evidence, NJ, HCSF, provenance, decisions

### Problem / Observation

Deciding publish-vs-hold for 78 registered NJ home-care offices required reconciling registry rows (often shared suites, DBAs, attention lines, duplicate HP IDs) against operator web evidence. Naive approaches fail: search snippets strip footers, franchises share team pages across legal entities, and NPI taxonomy looks like service evidence but is not.

### Resolution / Insight

Publication requires all four: exact HTTPS operator page, confident name/DBA, address or unit bridge, and concrete patient-facing service copy. Working rules that resolved real cases:

- **Footers carry the address.** Markdown extractors drop many site footers; pull raw HTML (`urllib`/curl) and grep for the street to find "Visit Our Office" blocks (resolved Angel's Care, Towne Kids, Millies).
- **Privacy policies / terms bridge registered addresses** when the marketing page omits them: Springpoint's policy gave 4814 Outlook Dr Suite 201 bridging the Oaks at Denville DBA; VIPrivate's NJ-vs-NY terms distinguished VIP Helpers of NJ LLC.
- **Operator-authored intake forms count as service evidence**: Millies' official Client Intake DOCX listed Meal Prep/Housekeeping/Bath/Dress under "Patient Needs" (extract DOCX via `zipfile` + `word/document.xml`).
- **LinkedIn operator profiles** can bridge an address when the official site omits it (Bridgeway Care at Home: profile links domain + 270 Route 28).
- **Hold, never substitute**, when: same-suite competitors exist (Compassionate vs Caring Connections), franchise locator pages print a *different* HP registration number (Amada South), the locator lists a shared team across two legal entities (VOLSMED vs NOAMED), the current site moved without a reconciliation bridge (Priority Group, Manicare, Live Easy 202 vs 2B), or the candidate domain is parked/hijacked (iSmart, Nebula gambling redirects).
- **NPI/directory records are not service evidence**; third-party profiles (Tebra, longtermcarelink) are not publication proof even when the address matches.
- A retained indexed first-party document can support narrowly-scoped copy even when the live URL later 404s, if the reason states that explicitly (Elite HomeCare 2019 brochure PDF).
- Hold reasons must name the specific unresolved bridge (entity, unit, registration), never "no info found".

- **Shared multi-office sites can still bridge one branch**: when the operator's contact page names the exact trade name at the exact registered street (Nova Home Care & Staffing, "Red Bank NJ Office", 821 Broad Street, Shrewsbury) on the same site that describes the services, the operator+address bridge is met even though services are site-wide; the contact page text ("contact us to discuss our services") ties them. This overturned an earlier stricter hold that demanded a branch-distinct program.
- **TLS cert mismatch or live 503/DNS failure does not force a hold** when fresh indexed first-party content (same assignment's research fetch) gives the exact address and concrete tasks; publish with the reason explicitly stating live verification failed (bethjaneheart.com TLS mismatch, tendrilhealthcareservices.com 503). Extends the retained-PDF rule to unreachable live sites.
### Commands / Code

```sh
# Raw HTML footer hunt (markdown extraction hides these)
python3 - <<'PY'
import urllib.request
h = urllib.request.urlopen("https://example.com/", timeout=25).read().decode("utf-8", "ignore")
import re; print(re.findall(r".{80}(?:Street|Avenue|Road|Suite).{80}", h)[:10])
PY

# Extract text from an operator-hosted DOCX intake form
python3 - <<'PY'
import urllib.request, io, zipfile, xml.etree.ElementTree as ET
b = urllib.request.urlopen(url, timeout=25).read()
z = zipfile.ZipFile(io.BytesIO(b))
root = ET.fromstring(z.read("word/document.xml"))
ns = {"w": "http://schemas.openxmlformats.org/wordprocessingml/2006/main"}
print("\n".join("".join(p.itertext()) for p in root.findall(".//w:p", ns)))
PY

# Validate a decisions file against its input registry
python3 - <<'PY'
import json
inp = json.load(open("input-N.json")); d = json.load(open("decision-N.json"))
assert len(d) == len(inp) and {x["id"] for x in d} == {x["id"] for x in inp}
assert all(sorted(x) == ["id","reason","source","text"] for x in d)
assert all(x["source"].startswith("https://") for x in d if x["text"])
assert all(x["source"] == "" for x in d if not x["text"])
PY
```
