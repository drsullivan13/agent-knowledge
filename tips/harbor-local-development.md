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
