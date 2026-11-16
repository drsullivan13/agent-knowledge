## Compare Harbor CI timings without changing the workload
**Date:** 2026-11-16
**Context:** Harbor unit tests, GitHub Actions, affected-selection study
**Tags:** harbor, ci, performance, test-selection, coreq, sql, provenance

### Problem / Observation

A clean local checkout can run more work than hosted CI. CoreQ tests default to existing files outside the repository at `/tmp/harbor-nj-coreq.xlsx`, `/tmp/harbor-nj-costreport.xlsx`, and `/tmp/harbor-nj-coreq-fy26.xlsx`. These activate workbook regeneration checks and additional Python checks. In one study, local discovery yielded 578 passes and 4 skips, whereas hosted CI yielded 576 passes and 6 skips.

An import-only reverse dependency graph also missed `tests/rls.test.ts` reading `supabase/schema.sql` with `readFileSync`. An isolated read-policy mutation passed selected smoke tests but failed three existing RLS cases in the full suite. Treat SQL, scripts, data, helpers, and unknown files as full-suite changes until non-import edges are accounted for.

### Resolution / Insight

Measure default local work and hosted-like source availability separately. Do not remove or rename the existing workbooks. Override their supported paths to known nonexistent files in an owned temporary directory. Compare pass and skip counts, not just wall time.

Keep selection advisory until same-revision full checks independently test its omissions. A complete import graph is not a complete runtime dependency graph.

### Commands / Code

```sh
CI=1 \
HARBOR_COREQ_WORKBOOK=/tmp/owned-study/not-present-fy27.xlsx \
HARBOR_NJ_COST_REPORT=/tmp/owned-study/not-present-cost-report.xlsx \
HARBOR_COREQ_FY26_WORKBOOK=/tmp/owned-study/not-present-fy26.xlsx \
/usr/bin/time -lp npm test
```

Place runner reporter flags before test file arguments. Appending them after the npm script's expanded file glob did not produce the requested JUnit file in the study.

```sh
./node_modules/.bin/tsx --test \
  --test-reporter=spec --test-reporter=junit \
  --test-reporter-destination=stdout \
  --test-reporter-destination=/tmp/owned-study/rls.xml \
  tests/rls.test.ts
```
