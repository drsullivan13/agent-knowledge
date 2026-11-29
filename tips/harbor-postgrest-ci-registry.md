## Run the pinned PostgREST release in Harbor CI
**Date:** 2026-11-29
**Context:** Harbor hosted fulfillment integration tests
**Tags:** PostgREST, Docker, GitHub Actions

### Problem / Observation

The public ECR pull for the Supabase PostgREST v16.6 image returned “Data limit exceeded” before the tests started.

### Resolution / Insight

The upstream PostgREST Docker Hub repository published the same release tag. Switching the image reference in the workflow preserved the tested release version. Both hosted fulfillment jobs then passed.

### Commands / Code

```sh
docker manifest inspect postgrest/postgrest:v16.6
gh pr checks 1
```
