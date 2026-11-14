## Keep the Live greeting aligned with the selected family
**Date:** 2026-11-13
**Context:** Harbor Voice Lab, GPT-Live browser rehearsals
**Tags:** harbor, voice, scenarios, prompts, transcripts

### Problem / Observation

A caller has two sources of opening instructions. Updating the server persona without updating the browser's post-start greeting can reintroduce the old concierge role.

### Resolution / Insight

Keep the opening directive in the catalog in public/scenarios.js. Resolve the caller by its allowlisted ID on the server before charging the session budget. Pass the same catalog opening in the initial developer message and session.commentary.append. Persist the scenario ID on creation, and keep next practice selection independent of the reviewed transcript.

### Commands / Code

```sh
cd ~/workspace/harbor-voice-lab
node --test server/live.test.js server/api.test.js
```
