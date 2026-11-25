## Verify reviewed Harbor copy on compact search cards
**Date:** 2026-11-25
**Context:** Harbor Next.js listing publication
**Tags:** Harbor, editorial, search projection, discovery, verification

### Problem / Observation

A profile showed new text in both detail tabs, but the ZIP search card silently omitted it. The compact search response projects a separate allowlist of fields, so changing the full Provider record alone did not update family-facing cards.

### Resolution / Insight

Include only the reviewed summary on compact cards, retain full provenance on detail records, and verify the normal ZIP search flow plus an office without approved copy. Check the deployed alias after Vercel promotes the commit.

### Commands / Code

```sh
curl -fsS 'https://eldercare-concierge-one.vercel.app/api/location-description?id=north-jersey-hp-hp0374000'
npx tsx --test tests/search-card-location-description.test.ts
```
