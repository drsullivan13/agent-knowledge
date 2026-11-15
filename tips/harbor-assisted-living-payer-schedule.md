## Verify named NJ assisted-living Medicaid schedule listings
**Date:** 2026-11-15
**Context:** Harbor North Jersey regional evidence
**Tags:** NJMMIS, NJ DOH, assisted living, facility identity, Medicaid

### Problem / Observation
The state publishes a five-page Medicaid reimbursement schedule with names and amounts, no street address or license number, and default rates for facilities absent from its named rows. A campus may also contain separately licensed nursing and assisted-living units.

### Resolution / Insight
Use the NJMMIS download wrapper and retain the original PDF. Require statewide uniqueness of the exact normalized licensed name and a literal municipality token in the schedule label. Verify the assisted-living or comprehensive-personal-care license and current catalog street. Compare co-located state licenses. Associate the effective date and state schedule page with the resolved unit. A listed facility is a lead for asking about Medicaid admissions; reimbursement rates do not establish family prices or whether any bed is available.
 
### Commands / Code
```sh
curl -fsSL 'https://www.njmmis.com/documentDownload.aspx?document=SFY_2027_Assisted_Living_Rates.pdf' -o /tmp/fy2027-al.pdf
pdftotext -layout /tmp/fy2027-al.pdf /tmp/fy2027-al.txt
python3 -B scripts/regions/normalize-nj-test.py ActualSourceTests.test_medicaid_schedule_matches_only_the_named_city_and_licensed_unit
```
