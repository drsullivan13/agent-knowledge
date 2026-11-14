## Verify Harbor outreach merge work without a timing claim
**Date:** 2026-11-14
**Context:** Harbor, TypeScript outreach persistence
**Tags:** harbor, outreach, polling, serialization, equivalence, security

### Problem / Observation

An unchanged outreach response reached `mergeOutreach` on each successful poll. The merge serialized both immutable briefs before checking whether the incoming state and timestamp could replace the saved record.

### Resolution / Insight

Check transition eligibility first, then retain strict serialized brief equality before updating an existing record. Keep completed records terminal, earlier-clock state advancement, strictly newer failed recovery, and same-state timestamp rules. Do not replace credential checks with reference equality or cache account-scoped state.

Count work rather than claiming a latency improvement. A fixture with 100 unchanged opened records required 200 brief serializations before the reorder and zero afterward. Five repeats agreed. An old-versus-new comparison covered 600 combinations of states, timestamps and changed brief fields with identical outputs.

### Commands / Code

Run from the Harbor repository:

```sh
node_modules/.bin/tsx --test tests/outreach.test.ts tests/use-outreach.test.ts
node_modules/.bin/tsx --test tests/account-workspace-api.test.ts tests/use-workspace-persistence.test.ts tests/use-workspace-import.test.ts tests/outreach-result.test.ts
node_modules/.bin/eslint src/lib/outreach.ts tests/outreach.test.ts
node_modules/.bin/tsc --noEmit --incremental false
```

Save the original module before editing with `git show HEAD:src/lib/outreach.ts`. Compare returned records against that original on identical inputs. Restore any `JSON.stringify` instrumentation in `finally`.
