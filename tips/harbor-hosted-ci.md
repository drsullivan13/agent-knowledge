## Use Vercel and Supabase for Harbor hosted delivery
**Date:** 2026-11-30
**Context:** Harbor web, Voice Lab, and iOS repositories
**Tags:** Harbor, Vercel, Supabase, CI, GitHub Actions

### Problem / Observation

Routine branches generated preview builds and hosted Actions checks. CLI deployments sometimes ran alongside the Vercel Git deployment. The owner requested Vercel and Supabase as the hosted services.

### Resolution / Insight

GitHub Actions is disabled for eldercare-concierge, harbor-voice-lab and harbor-ios. Run relevant tests locally. Vercel Git handles production from main and intentional previews from preview/* on web and voice. Inspect the Git deployment after pushing. An extra CLI production deployment duplicates work. Deploy Supabase migrations or functions through the backend release process when needed. No Supabase preview branch is required for an ordinary frontend change.

### Commands / Code

To request a hosted preview of the current commit:

```sh
git push origin HEAD:refs/heads/preview/my-change
```

Ordinary working branches skip Vercel builds under this committed rule:

```json
{"git":{"deploymentEnabled":{"**":false,"main":true,"preview/**":true}}}
```
