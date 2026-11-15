## Verify CoreQ vintage when the current nursing facility has no score
**Date:** 2026-11-15
**Context:** Harbor, New Jersey nursing facility resident/family surveys
**Tags:** NJ DHS, CoreQ, state surveys, reporting year, historical fallback

### Problem / Observation
A later Medicaid rate workbook can display NS or NA where a prior year had a valid numeric long-stay satisfaction composite. A facility may have several payment rows, including specialty units. A same-name join can incorrectly transfer a specialty unit score.

### Resolution / Insight
Use the visible final worksheet in each pinned NJ DHS workbook. Match the general nursing facility row using its Medicaid Gainwell ID, NPI and CCN, and keep the fiscal/payment year and source cell with the percentage. Display the later suppression as a separate fact. For Troy Hills Center (315138) the FY26 AZ306 composite is 72% while FY27 AZ307 is NS. The fiscal year is the payment/reporting year; the underlying survey dates and sample size are unknown.

### Commands / Code
From the Harbor checkout, replay both inputs and verify the UI projection:
```sh
python3 scripts/regions/nj-coreq.py --workbook /tmp/harbor-nj-coreq.xlsx --historical-workbook /tmp/harbor-nj-coreq-fy26.xlsx --cost-report /tmp/harbor-nj-costreport.xlsx --check
node --import tsx --test tests/nj-coreq.test.ts
```
