## Keep office intake routes independent of first-visit editorial sources
**Date:** 2026-11-29
**Context:** Harbor care directory, public office evidence, MCP consultation preview
**Tags:** harbor, directory, evidence, contact-form, freshness

### Problem / Observation

Changing Madison’s first-visit source from its contact page to its FAQ removed the form from consultation routes. The old resolver required the editorial source URL and the form URL to match.

### Resolution / Insight

Keep the exact reviewed callback URL and its own callbackFormCheckedAt in the branch contact record. Keep the assessment FAQ in firstVisit. The shared office evidence resolver applies its normal intake expiry to the form review. The family detail, public search and chosen-office preview should agree on the first visit; only the reviewed contact page is a form destination.

### Commands / Code

From the website checkout, run:

```sh
npx tsx --test tests/mcp-public-consultation.test.ts tests/nj-home-care-first-visit.test.ts tests/consultation-review.test.ts tests/public-office-evidence.test.ts
```
