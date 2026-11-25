## Match NJMMIS Provider_Notification licenses to NJ HCSF registrations
**Date:** 2026-11-15
**Context:** Harbor, NJMMIS Provider_Notification.pdf (as of 11/09/2026), NJ health care service firm (HP) registrations, NPPES
**Tags:** njmmis, medicaid, hcsf, nppes, license, pdf, harbor

### Problem / Observation
The statewide NJMMIS notification (1,993 pages, 75,699 NPI rows) has only NPI, truncated name, license and expiry. Some HP licenses are typed with letter O for zero (HPOO22400, HPO327200), so exact string matching undercounts. Some registrations appear with two NPIs (HP0178600, HP0300000). The repo NPPES contract (`scripts/regions/homecare-nppes.py` `assess`) misses alias pairs such as TERRACE/TER, MT/MOUNT, HIGHWAY/RT/ROUTE, `985 A`/`985A`, `Ste102A`.

### Resolution / Insight
`pdftotext -layout` re-extraction is byte-identical to the retained text. Every NPI line parses with `^(\d{10})\s+(.*?)\s+(\S+)\s+(\d{1,2}/\d{1,2}/\d{4})\s*$`. Report exact matches separately from O->0 variants. Against the 1,074 app HP offices: 26 exact (28 rows, 24 single-NPI, 2 repeats), plus 5 variants. A row is only an NPI/license pairing on file, not an enrollment or acceptance claim. Load the repo assessor with importlib, because the filename has a hyphen.

### Commands / Code
```python
spec=importlib.util.spec_from_file_location('hn',R+'scripts/regions/homecare-nppes.py'); hn=importlib.util.module_from_spec(spec); spec.loader.exec_module(hn)
hn.assess(roster_office, hn.candidate(nppes_api_result, []))
```
Output example: /tmp/harbor-njmmis-office-audit.json
