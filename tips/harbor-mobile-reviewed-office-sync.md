## Keep Harbor mobile profiles intact during public directory refresh
**Date:** 2026-11-24
**Context:** Harbor iOS, Supabase private workspace and published New Jersey directory
**Tags:** harbor, ios, supabase, directory, registration, profiles, tests

### Problem / Observation

The state-office publication can use a legal name and omit the website for an office whose curated branch profile has a consumer-facing name, website and phone. A naive last-writer-wins merge can remove the usable contact route as soon as the Saved screen refreshes. The research catalog contains a mix of care settings and is separate from the published home-care search API.

### Resolution / Insight

Use the canonical state registration ID as identity. Keep first-party reviewed contact fields when refreshing a registry record; merge separately supported ZIP coverage and source metadata. Initialize that precedence from bundled evidence as well as Supabase profiles so it works when the live reviewed table is unavailable. Check the real search and hydration responses, then run the on-device persistence and first-save account contracts.

### Commands / Code

```sh
cd /Users/dansullivan/Documents/ChatGPT/Elder/HarborMobile
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
sh DirectoryTests/run.sh --live
./scripts/check-accounts.sh
curl -fsS 'https://eldercare-concierge-one.vercel.app/api/providers?ids=north-jersey-hp-hp0303100' | jq '.providers[] | {id,name,website}'
```

The production quality-audit SQL lives in `supabase/audits/office_quality.sql`. Account transfer uses unique insert for first save and an exact owner/revision conditional update for subsequent saves.
