## Check dated ownership when matching franchise reviews
**Date:** 2026-11-15
**Context:** Harbor North Jersey office research
**Tags:** reviews, provenance, ownership, NPI, franchise

### Problem / Observation
An office can keep its brand, suite and phone across a sale. Assisting Hands of Central NJ had separate NPIs for MJR and Cocoren. The same phone and office were also printed on historical directories. A public rating spanning the change does not establish the experience under either individual operator.

### Resolution / Insight
Cross-check the current service brochure's license, the business profile's ownership date and both federal records. Check the review window independently before attributing an aggregate to a registration. Federal enumeration dates alone do not date a transfer.

### Commands / Code
From the Harbor repository read the reviewed evidence with:
```sh
python3 -m json.tool research/north-jersey/home-care-reviews/office-expansion/edison-ownership-and-sources.json
```
