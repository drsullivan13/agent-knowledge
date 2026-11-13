## Verify Harbor supplements without rebuilding shared snapshots
**Date:** 2026-11-13
**Context:** Harbor North Jersey supplemental research integration
**Tags:** harbor, provenance, normalization, api, tsx, public-replay

### Problem / Observation

Source collectors, description work, and runtime publication have separate owners. A supplemental release can be schema-correct but disappear from the research API or accidentally alter experience data. Source-specific provider totals overlap.

### Resolution / Insight

Keep supplemental records keyed by exact catalog ID and merge them through `normalizer.released_research`. Count the union by provider category. Keep new research rows separate from newly reviewed details and newly published amounts.

`nj-supplemental-test.py` imports the actual API handler using Node's `--import tsx`. It supplies generated market records in memory, checks every supplemental fact and source, and compares experience data before and after the merge. This proves handler behavior without writing shared runtime files. It does not prove live HTTP publication.

The parent's `public-snapshot.json` pins the release manifest. Public normalization replays reviewed outputs without reading private collector bodies. Collector regeneration still requires retained source inputs. Changed generated outputs require a newly reviewed public pin.

### Commands / Code

Run from the Harbor repository root.

```sh
python3 -B scripts/regions/nj_supplemental.py --check
python3 -B scripts/regions/nj-supplemental-test.py
python3 -B scripts/regions/nj-supplemental-load-test.py
python3 -B scripts/regions/normalize-nj-test.py
```

The integration's `ready.json` records hashes, coverage, test commands, and publication ownership. Do not treat its readiness status as proof of deployment.
