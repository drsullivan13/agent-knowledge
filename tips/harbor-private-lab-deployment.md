## Provision private Vercel Blob for a Harbor lab
**Date:** 2026-11-13
**Context:** Vercel production, private transcript store
**Tags:** harbor, vercel, private-blob, project-linking

### Problem / Observation

The installed Vercel CLI 48.8.2 exposes an older store command. A browser voice lab needs private project-scoped storage and a verified origin.

### Resolution / Insight

Use a current scoped CLI for private store provisioning. The creation operation can append `.env*` to .gitignore after an existing `!.env.example` exception. Check tracking of the non-secret template after provisioning.

### Commands / Code

```sh
npx --yes vercel@65.15.0 project inspect harbor-voice-lab --scope drsullivan13s-projects
npx --yes vercel@65.15.0 blob create-store harbor-voice-lab-transcripts --access private --region iad1 --environment production --yes --scope drsullivan13s-projects
npx --yes vercel@65.15.0 api /v9/projects/harbor-voice-lab/domains --scope drsullivan13s-projects | jq -r '.domains[]|.name'
git check-ignore .env.local .vercel/project.json
git check-ignore -v .env.example
```
