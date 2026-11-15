## Run Harbor locally on this Mac
**Date:** 2026-11-12
**Context:** Harbor Next.js local setup
**Tags:** harbor, node, npm, local-development

### Problem / Observation

Harbor lives at /Users/dansullivan/Workspace/eldercare-concierge-poc and requires Node 24. Escalated shells can resolve a different Node version from sandboxed shells.

### Resolution / Insight

Use the existing Node 24 installation explicitly when starting the server. No environment secrets are required for the default demo dashboard. npm ci reported seven moderate advisories during setup.

### Commands / Code

```sh
cd /Users/dansullivan/Workspace/eldercare-concierge-poc
npm ci
env PATH=/Users/dansullivan/.nvm/versions/node/v24.20.0/bin:/opt/homebrew/bin:/usr/bin:/bin npm run dev -- --hostname 127.0.0.1
curl -L -s -o /dev/null -w '%{http_code}' http://127.0.0.1:3000/dashboard
curl -s -o /dev/null -w '%{http_code}' 'http://127.0.0.1:3000/api/search?zip=02116&radius=25'
```

Both checks returned 200. The dashboard redirects to /dashboard?demo=1.

## Coordinate Harbor coding work with Droid
**Date:** 2026-11-12
**Context:** Harbor project instructions
**Tags:** harbor, factory, droid, orchestration

Use available local Droids for coding tasks of any size. Start each task with `/poteto-mode`, partition independent edits, inspect the combined diff, and verify behavior in the coordinator. See the Harbor checkout's AGENTS.md.

```sh
cd ~/Workspace/eldercare-concierge-poc
droid exec --auto medium --cwd "$PWD" "/poteto-mode <bounded task and verification>"
```

## Verify a North Jersey collection before publishing a market

**Date:** 2026-11-12
**Context:** Harbor regional data collection on macOS
**Tags:** cms, new-jersey, geography, verification

### Problem / Observation
State licensed-unit IDs, campus identities and CMS certification numbers refer to different entities. The state's health-care service firm register can report Active together with a past expiration date. In the 2026-11-12 snapshot, 148 six-county records had that combination. Retain both fields. A registered address or a service ZIP is insufficient to infer admission availability or county-wide home care.

### Resolution / Insight
Verify geography, the state registry and the two CMS sources independently before consuming generated artifacts. County overlap counts for ZIPs cannot be summed as unique postal locations. For the NJ source snapshot, 270 unique origins included 224 Census points and 46 GeoNames fallbacks. The CMS certification supplement resolves office geography separately from the list of service ZIPs.

### Commands / Code

```sh
cd ~/Workspace/eldercare-concierge-poc
python3 scripts/regions/zip-build.py --check
python3 scripts/regions/nj_test.py
python3 scripts/regions/cms_collect.py verify
python3 scripts/regions/cms_pos.py verify
```

The state tests rebuild retained products and require write access to the checkout. The manifest-based runtime builder checks content hashes. If a concurrent collector expands a snapshot during verification, wait for its artifacts to settle and repeat the build and check together.

For research-only delegations, use Droid directly. Dan reserves `/poteto-mode` for coding tasks.

```sh
droid exec --model auto --auto medium --cwd "$PWD" "Research the following question. Return sources and findings. Do not edit files."
```
