## Verify Harbor market contracts end to end
**Date:** 2026-11-12
**Context:** Harbor regional Next.js runtime and offline publication
**Tags:** harbor, new-jersey, massachusetts, evidence, schemas, testing

### Problem / Observation

Independent builder and runtime tests can pass while their data contracts disagree. A New Jersey home-health fixture initially required nursing-home `Provider.cms` metrics, and its state comparator used a key the runtime ignored. A builder-to-runtime roundtrip exposed both defects.

Do not guess invalid ZIPs from their appearance. The retained North Jersey postal data contains `07999` as a valid ZIP.

### Resolution / Insight

Test the JSON emitted by the actual builder with `createMarketRegistry` and the evidence getters. For regional home health, use the stable `cms-CCN` provider ID and exact agency CCN rather than a nursing-home ratings object. Keep Massachusetts's existing organization-to-CCN allowlist unchanged.

An absent optional evidence snapshot is not a failed source retrieval or a zero score. Known catalog IDs can return an explicit unknown research response with no checked date, sources, reviews, or numeric score.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:$PATH npm test
python3 scripts/regions/build-region.py --check
python3 scripts/regions/zip-build.py --check
```

Run a production build in an isolated checkout when another worker owns the current `.next` server. A copied dependency tree made with `shutil.copytree(..., copy_function=os.link, symlinks=True)` avoids a dependency download and keeps Turbopack's dependency paths inside the isolated project.
