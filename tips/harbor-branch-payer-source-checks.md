## Verify office and county in NJ home-care sources
**Date:** 2026-11-14
**Context:** Harbor, New Jersey in-home care office research
**Tags:** home care, source identity, payer directories, client surveys, CAHC

### Problem / Observation

The UnitedHealthcare NJ MLTSS directory from June 2026 repeats the same office for multiple servicing counties. In the PDF text view a line spanning two physical pages can end with a ZIP followed immediately by the next page header. The CAHC directory uses the same phone and city across some unrelated or co-located registrations. Activated Insights displays a random sample of customer surveys, which can include multiple interviews with one person.

### Resolution / Insight

Retain the UHC page, service category and servicing county per office. Match on normalized legal name or documented trade name and the full office address. Check an independently linked phone when duplicates exist. Disclose the plan and directory month. For CAHC, compare source city, ZIP, phone, name/DBA and named accreditation scope individually. For Activated Insights, never infer the denominator of an agency average from the displayed subset, dates of awards or threshold for an award.

### Commands / Code

From the Harbor project:

```sh
python3 research/north-jersey/home-care-pulse/cahc-generate.py --check
python3 research/north-jersey/home-care-pulse/validate.py
```

UHC indexed PDF lines expose the page as `L1857@P24-25`, where physical page 25 is the source of the continued address. Both the index and the page range can be retained with `^L(\d+)@P(\d+)(?:-(\d+))?:[ \t]*(.*)$`. For reproducible inspection, start from UHC’s [official MLTSS page](https://www.uhc.com/communityplan/new-jersey/plans/medicaid/familycare/mltss), CAHC’s [provider index](https://www.cahcusa.org/archives/) and the [Activated Insights FAQ](https://awards.activatedinsights.com/faq/).
