## Distinguish GitHub runner admission failures from Vercel build failures
**Date:** 2026-11-30
**Context:** Harbor iOS and web deployment triage
**Tags:** GitHub Actions, billing, Vercel, CI

### Problem / Observation

A failed Actions job can have an empty steps array and no log archive. Vercel and GitHub can also report different outcomes for the same web commit.

### Resolution / Insight

Read the GitHub check-run annotations before retrying an empty job. In Harbor iOS they identified a payment or spending-limit block before runner startup. For suspected duplicate Vercel builds, inspect each deployment's source. A close timestamp alone does not prove the artifacts match.

### Commands / Code

```sh
gh api repos/drsullivan13/harbor-ios/actions/runs/46414367178/jobs --jq '.jobs[] | [.name,.id,.conclusion,.steps]'
gh api repos/drsullivan13/harbor-ios/check-runs/141833193896/annotations --jq '.[].message'
```
