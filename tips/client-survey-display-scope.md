## Check the population behind a public survey average
**Date:** 2026-11-15
**Context:** Local home-care office research
**Tags:** listen360, reviews, coverage, deduplication

### Problem / Observation
An independent survey can display an exact office, headline average, and many responses without disclosing which responses enter the headline. A questionnaire alone cannot establish any results.

### Resolution / Insight
Listen360 allows offices to publish only promoters (9 or 10) or all feedback. The public documentation defines testimonial settings but does not establish how undisplayed answers enter the headline. Treat a verified office URL as a navigation aid. A rating requires evidence of the headline population and reuse rights. An identical street, suite, franchise name and phone can still correspond to two active legal operators (Somerset). Keep that profile unassigned until the survey provider identifies the respondent cohort's operator.

### Commands / Code
From the Harbor repository, verify that accepted links remain traceable and the disputed office is held:

```sh
python3 -B research/north-jersey/home-care-review-links/validate.py
jq '.[] | select(.url | endswith("senior-helpers-of-somerset"))' research/north-jersey/home-care-reviews/office-expansion/listen360-office-matches.json
```

Publisher reference: https://support.listen360.com/hc/en-us/articles/115001135203-Public-Disclosure-Settings
