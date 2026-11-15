## Keep Harbor workspace saves bound to an account and revision
**Date:** 2026-11-13
**Context:** Harbor Next.js workspace API and React hook
**Tags:** harbor, workspace, supabase, concurrency, accounts, react, timestamps

### Problem / Observation

RLS alone does not prevent a stale tab from saving A's workspace under B's new cookie. A raw owner-scoped upsert also lets two stale clients silently overwrite each other. Both behaviors reproduced through the original exported route handlers.

### Resolution / Insight

GET must return the authenticated owner and the exact `updated_at` token. Every PUT carries `expectedOwner` and `expectedRevision`. Compare the owner against the authenticated ID, never use it to select ownership. A null revision permits an ordinary unique insert. Existing rows require one conditional update on authenticated ID and revision. Return a conflict for duplicate inserts or zero updated rows.

Preserve PostgreSQL microseconds in the expected token. JavaScript Date truncation changes `.123456` to `.123`, which no longer compares equal. Advance new tokens beyond the prior token even under a frozen or backward clock.

Keep pending optimistic edits after a network failure. Retry against the last acknowledged revision, never GET and silently rebase the pending snapshot. Explicit load-latest may discard pending edits only after a successful same-owner read. Do not abort a running PUT and immediately GET, because abort does not undo a server commit.

Bind hook commands to the originating session. A callback retained across cloud-to-demo-to-cloud navigation must not acquire a newly authenticated owner's live session.

Do not assign a mode ref during render to gate commands or publications. React can render a demo transition that suspends without committing it. The ref then contains the speculative mode while the account view remains on screen. A later save completion can be dropped permanently. Store the lifecycle alongside the published view, capture that lifecycle in commands, and check its identity against the active lifecycle. Test with `startTransition`, `Suspense`, and a deliberately unresolved promise, while publishing the test harness API only from `useLayoutEffect`.

Treat `getUser()` returning `AuthRetryableFetchError` as failed initialization, not proof of sign-out. Throw it into the initialization error path before handling invalid or absent users.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
npx tsx --test tests/account-workspace-api.test.ts tests/use-workspace-persistence.test.ts tests/workspace.test.ts
npx tsc --noEmit
npx eslint src/app/api/workspace/route.ts src/hooks/use-workspace.ts src/lib/account-workspace.ts src/lib/account-workspace-session.ts tests/account-workspace-api.test.ts tests/use-workspace-persistence.test.ts
```

The API regression bundles the actual route with a test auth adapter and executes its writes against PGlite. Hook regressions bundle the actual React hook and drive deferred responses in Chromium without enabling real accounts or contacting Supabase.
