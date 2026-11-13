## Replay Harbor experience additions from immutable batches
**Date:** 2026-11-13
**Context:** Harbor / regional review acquisition
**Tags:** harbor, review-release, immutable-inputs, provenance, scoring, reproducibility

### Problem / Observation

A collector can replace its proposals while a reviewer compiles an earlier release. Reading that mutable file again loses previously approved providers. An aggregate-only acquisition contract also bypasses the visible-review conflict guard.

### Resolution / Insight

Freeze each batch's proposals, independently authored decisions, access assessment, sanitized source checks and care-unit identity witnesses. Bind every file through the batch index under `research/north-jersey/experience-acquisition/wave-two/`. Compile deterministic, batch-local receipts into the single existing release boundary.

Keep `reviewSample` metadata on both collector receipt and independent check. Require identical complete windows, unique row IDs, original date precision and every mixed or negative row. Bind the published source ID in the release transformer. Let the real TypeScript scorer withhold conflicting headlines. Do not infer new averages from sentiment.

Mutable collector projections are not releases. Validate current counts through the application inventory and frozen-baseline comparison after every shared rebuild.

### Commands / Code

Run from the Harbor checkout with Node 24 on PATH.

```sh
python3 -B scripts/regions/approve-experience-acquisition.py --check
python3 -B scripts/regions/approve-experience-acquisition-test.py
python3 -B scripts/regions/release-reviews.py --check
python3 -B scripts/regions/normalize-nj.py --check
python3 -B scripts/regions/build-region.py --check
python3 -B scripts/regions/experience-acquisition.py inventory
python3 -B scripts/regions/experience-acquisition.py compare
```

The workflow wrapper can reject the release transformer's scorer subprocess with `offline child process blocked`. Do not disable its network guard. Invoke the canonical owners directly in dependency order, including the offerings metadata refresh, then run each owner's `--check`.

Changing `src/data/regional-markets.json` also invalidates the input checksum in `src/data/nursing-staffing.json`. Before rebuilding that dependent artifact, compare `prepare-nursing-staffing.py`'s result against the current artifact and require that only `inputs` changes. Clinical provider records must remain identical.
