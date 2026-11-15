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

### Dedicated residence proof and exact runtime deltas

On 2026-11-15, `careUnitCorroboration` added a narrow way to prove that an observed dedicated memory-care residence is the identical sole state-licensed assisted-living residence. It does not change `compatible_unit` for memory care or respite. Bind the proof and both operator and regulatory witnesses through the immutable batch and compiler receipts. Check all included and CMS-only runtime siblings at the address, including non-nursing categories. Mutation tests must rebind hashes to prove semantic rejection, not just checksum rejection.

The actual runtime snapshot has `runtimeProviders` and `inputHashes`, not `catalogProviders`. Invoke it with `node --import tsx tests/nj-experience-acquisition.test.ts --snapshot 2026-11-15`. Compare every provider record, not only aggregate score counts. Preserve separate registry duplicates and assert the exact sole aggregate recipient.

Changing the release validator invalidates `research/north-jersey/review-catalog-editorial/overlay.json` and `release-fingerprint.json`. Before `python3 -B research/north-jersey/review-catalog-editorial/build.py --write-public-receipts`, compare an in-memory `build()` with the current overlay and require unchanged page decisions, rows, text, and source receipts. Register manually imported dataclass modules in `sys.modules` before `exec_module`.

### Avoid testing a different agent's server

Fixed ports collide in a shared workspace. A failed server launch followed by a passing HTTP request can hit another checkout. Use Next.js 16.4.6's OS-assigned port and verify the actual `Local` URL and `Ready` output before running Playwright:

```sh
cd /tmp/harbor-acquisition-validation.tvvtaO
export PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH
exec ./node_modules/.bin/next start --hostname 127.0.0.1 --port 0
```

Launch through the managed background command interface. `exec` keeps the returned PID attached to the listener, so stopping that PID does not leave an orphaned child serving stale in-memory bundles. Before rebuilding `.next`, stop that owned listener. Never stop an unrelated listener merely because it occupies the desired port.

Pass the assigned URL as `PLAYWRIGHT_BASE_URL`. Use `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"` when the bundled browser is unavailable. Compare the tested snapshot's data and scorer hashes with the final checkout. Source-review annotations can change hashes without changing score values, so numeric agreement alone is not exact snapshot verification.
