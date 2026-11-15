## Identify location-specific resident interview programs
**Date:** 2026-11-15
**Context:** Harbor NJ, assisted-living residence evidence
**Tags:** Lilisity, Juniper, Mira Vie, selection, NJ DOH

### Problem / Observation
Lilisity indexes both paid interview-program members and ordinary public registry profiles. Statewide price ranges and topic counts on either page can be mistaken for unit-specific measurements. Some NJ licenses lose a leading zero in their Harbor identifier.

### Resolution / Insight
Use the publisher's canonical community URL. Inspect street, municipality, published license, interview dates and methodology. Confirm the membership disclosure and that there are actual resident or family interviews. Display a link and disclose paid participation; never derive a satisfaction percentage from how often a topic is mentioned. Exact catalog address and provider ID bind the portal link.

### Commands / Code
From the Harbor checkout:
```sh
node --import tsx --test tests/community-feedback.test.ts
```
The retained profiles include source URLs, license and page hashes in research/north-jersey/review-catalog-editorial/resident-interview-profiles.json.
