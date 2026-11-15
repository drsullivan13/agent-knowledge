## Check the collection channel on local franchise reviews
**Date:** 2026-11-15
**Context:** NJ home-care reviews, Home Instead and Griswold
**Tags:** franchise, review-counts, deduplication

### Problem / Observation

An exact office address can coexist with a franchise-wide homepage testimonial, or a Birdeye total combining provider-collected reviews, Google and Birdeye. Indexed snippets can disagree with an opened branch page by the one review needed to produce a score.

### Resolution / Insight

For Home Instead, compare an introductory testimonial across two distinct franchise pages before attributing it to an office. For Griswold Red Bank, open the actual Birdeye office page and find its collection-channel breakdown. A count for a channel plus an overall mean is insufficient to derive that channel's mean.

### Commands / Code

Run this in Harbor to inspect the retained publication decision before considering an update:

```sh
node --require tsx/cjs -e "const d=require('./src/lib/location-research.ts').getLocationResearch('north-jersey-hp-hp0172800'); console.log(d.experience.includedSources, d.experience.reason)"
```
