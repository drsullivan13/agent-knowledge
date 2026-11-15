## Crosswalk New Jersey nursing satisfaction survey results
**Date:** 2026-11-15
**Context:** Harbor, New Jersey nursing facilities
**Tags:** CoreQ, Medicaid, Medicare, NPI, CCN

### Problem / Observation

The FY2027 nursing facility QIPP workbook publishes CoreQ by Medicaid provider ID. Public Medicare home profiles use a different ID. Older operator names and campus names often differ.

### Resolution / Insight

On the NJ Division of Aging Services nursing facilities resources page, download the FY27 rate workbook and the CY2024 Medicaid cost report workbook. In the FY27 workbook use the NF row and the CoreQ Composite Score column (AZ), not the adjacent benchmark flag or dollars. The CY2024 Data Summary sheet maps Medicaid ID to NPI. Schedule A-8 maps NPI to CCN. Filter bed type, verify unique IDs and exclude nonnumeric state sentinels. Normalize Medicaid leading zeros. Treat the fiscal year as a reporting period and expose the composite independently of a consumer review score.

### Commands / Code

```sh
curl -fsSL 'https://www.nj.gov/humanservices/doas/provider/nursing-facilities/' | rg -oi 'href="[^"]+"' | rg 'FY27.*xlsx|CY-2024.*xlsx'
```
