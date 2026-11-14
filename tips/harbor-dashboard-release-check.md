## Verify a Harbor dashboard release while the local dev server stays open
**Date:** 2026-11-13
**Context:** Next.js 16 on macOS, GitHub-triggered Vercel production builds
**Tags:** harbor, nextjs, playwright, vercel, deployment

### Problem / Observation

The checkout serves a long-running local dashboard. Verifying a production build in that checkout also uses `.next`. Vercel may still be serving the previous commit after a successful push.

### Resolution / Insight

Create a temporary checkout of tracked files, copy dependencies with APFS clone support, and overlay the edited sources and tests. Run the production build and Playwright there. Filter Vercel deployments by the published commit SHA, wait on the matching URL, and check its production alias.

### Commands / Code

```sh
verify_dir=$(mktemp -d /tmp/harbor-dashboard-verify.XXXXXX)
git archive HEAD | tar -x -C "$verify_dir"
cp -cR node_modules "$verify_dir/node_modules"
rsync -a src/ "$verify_dir/src/"
rsync -a tests/ "$verify_dir/tests/"
(cd "$verify_dir" && npm run build && PLAYWRIGHT_START_SERVER=1 npm run test:e2e)
vercel ls eldercare-concierge --scope drsullivan13s-projects --meta "githubCommitSha=$(git rev-parse HEAD)"
vercel inspect "$deployment_url" --wait --timeout 120s
```
