## Preserve field provenance through partial snapshot merges
**Date:** 2026-11-14
**Context:** Harbor outreach audit records, TypeScript, React
**Tags:** harbor, outreach, audit, provenance, concurrency, reload, react

### Problem / Observation

Retaining an optional field while advancing its enclosing snapshot timestamp can falsely make old data look new. A proposal at T1 merged with a legacy snapshot at T4 can overwrite a cancellation at T3 after serialization and cross-tab merging. A hook can also lose same-task account edits if its save callback ignores the latest workspace supplied by the updater.

### Resolution / Insight

Persist a field's source timestamp when retaining its data across newer snapshots that omit it. Compare that source timestamp, not the enclosing snapshot timestamp, when replacing the field. Keep internal provenance out of wire-result parsers and explicitly allowlist proxy fields.

Merge outreach into the latest workspace passed to the update callback. Test multiple edits in one browser evaluation, before React has committed its next render.

Separate manual refresh intent from automatic polling. A manual request during an automatic pass must queue a deduplicated follow-up rather than silently return the automatic pass's promise.

### Commands / Code

Run existing outreach and browser-backed hook tests on Node 24:

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
export PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH
node_modules/.bin/tsx --test --test-concurrency=1 tests/outreach.test.ts tests/outreach-result.test.ts tests/use-outreach.test.ts
```

The provenance regression must serialize and reload the intermediate T1-plus-T4 record before merging it into T3. Testing only consecutive wire responses misses the bug.
