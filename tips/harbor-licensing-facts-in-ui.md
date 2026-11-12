## Separate Harbor licensing facts from perks
**Date:** 2026-11-12
**Context:** Harbor provider Overview and Costs & perks presentation
**Tags:** harbor, provenance, licensing, reviews, ui

### Problem / Observation

North Jersey location research represents state licensing categories as OfferingFact records with kind "care". Selecting a care fact, or falling back to provider.services, can present a legal category as an everyday perk.

### Resolution / Insight

Use the existing source provenance to distinguish regulator facts from provider offerings. Keep regulator facts, their exact wording, dates and original source links in Details. Do not alter the research snapshots to solve a presentation issue. Avoid a provider.services fallback in the Overview perk preview.

### Commands / Code

```ts
const licensingFacts = careFacts.filter(
  (fact) =>
    data.sources.find((source) => source.id === fact.sourceId)?.kind ===
    "regulator",
);
```

The real Arbor Terrace Morris Plains record is north-jersey-doh-nj13a012. Its care fact "State-licensed setting: ASSISTED LIVING RESIDENCE." links to the New Jersey Department of Health. The source is evidence of the licensed setting, not a claim about amenities.
