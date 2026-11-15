## Match health-service firms against NJMMIS license records

**Date:** 2026-11-15
**Context:** NJ Medicaid / public HCSF office research
**Tags:** NJMMIS, PDF, HP registration, NPI

### Problem / Observation

The NJMMIS home page can show its browser requirements in a text client. In supported Chrome the announcement about claims edits points to the license roster and Medicaid Alert MA-2026-03. The roster date is printed on the first page. Some registrations appear on multiple rows.

### Resolution / Insight

Download the public source documents, preserve the dates and page references, and match the full HP registration number. Check the paired NPI separately against the organization and practice address. A roster entry establishes which license is on file. Check the separate provider directory and the member's plan to investigate coverage.

### Commands / Code

```sh
curl -fsSL 'https://www.njmmis.com/documentDownload.aspx?document=Provider_Notification.pdf' -o /tmp/nj-license-roster.pdf
pdftotext -layout /tmp/nj-license-roster.pdf /tmp/nj-license-roster.txt
rg -n 'HP0300000|AS OF' /tmp/nj-license-roster.txt | head
```
