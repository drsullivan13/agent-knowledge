## Distinguish mixed home-care experience rankings from family ratings
**Date:** 2026-11-15
**Context:** Harbor home-care directory and review sources
**Tags:** Activated Insights, program award, rank, source population

### Problem / Observation
One publisher's Top 100 Leader in Experience home-care list combines employee and client feedback. A different program from the same publisher recognizes senior living communities based on resident and family feedback. A nursing subunit and a Medicare-certified facility can also have different identities.

### Resolution / Insight
Read the criteria for the exact named program and award year. Bind each office independently to the publisher page and the licensed catalog location; retain the department or care setting when relevant. Display qualifying mixed ranks on Reviews with the employee and client population and field year. Keep ranks out of consumer rating aggregates.

### Commands / Code
From the Harbor checkout:
```sh
node --import tsx --test tests/community-feedback.test.ts
```
The office match and exclusion trail is in research/north-jersey/review-catalog-editorial/home-care-mixed-survey-ranks.json.
