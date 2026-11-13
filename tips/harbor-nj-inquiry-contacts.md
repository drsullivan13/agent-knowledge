## Verify a North Jersey contact point before routing a family inquiry
**Date:** 2026-11-13
**Context:** Harbor provider contacts, NJ licensed-unit records and CMS
**Tags:** harbor, outreach, nj, phone, email, licensed-unit

### Problem / Observation

The runtime snapshot can omit a phone supplied by the CMS Provider Information roster. A catalog phone may be for current residents. NJ DOH FACEMAIL identifies a facility correspondence address with no stated admissions purpose. A web form with a required email field does not reveal the receiving address.

### Resolution / Insight

Join nursing facilities by CMS CCN, verify exact care-unit IDs and state source rows, retain contact purpose and URL, and track direct inquiry email, administrative email, and web form separately. Follow the operator’s care-specific sales line when selecting an endpoint. For example, Brighton Gardens of Florham Park publishes separate new-family and current-resident phone numbers on its exact community page.

### Commands / Code

From the Harbor checkout, inspect the nursing contact by CCN:

```sh
jq -r '.[] | select(.cms_certification_number_ccn == "315120") | [.provider_name,.telephone_number] | @tsv' research/north-jersey/cms/nursing_roster.json
```

The exact facility-page source is https://www.sunriseseniorliving.com/communities/nj/brighton-gardens-of-florham-park .
