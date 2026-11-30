## Keep Harbor agent grants on the canonical owner-scoped RPC
**Date:** 2026-11-29
**Context:** Harbor / PostgreSQL / Supabase / MCP
**Tags:** harbor, supabase, mcp, grants, revisions, security-definer, integration-tests

### Problem / Observation

An agent grant migration duplicated the first-week case table and state machine. That let family and agent calls drift, and a draft grant could claim start authority before the family had seen its terms. A `STABLE` case JSON function called directly from an `UPDATE ... RETURNING` also read the pre-update pending proposal.

### Resolution / Insight

Keep one revoked, `SECURITY DEFINER` owner-scoped core such as `first_week_owner(owner_id, operation, input, draft_case_id)`. The authenticated family wrapper supplies `auth.uid()`, while the grant wrapper supplies the approved owner after locking and validating the grant. Never impersonate a JWT.

For start grants, return the current case revision during inspection, require the approval client to echo that revision, persist it as `approved_revision`, and require the start argument to match. Leave `approved_revision` null for grants approved before a new draft exists, so unseen draft terms can never be started.

Store agent proposals separately from active terms. After updating a pending proposal, run case JSON as a separate SQL statement, not inside `UPDATE ... RETURNING`, because a `STABLE` function can see the command-start snapshot.

### Commands / Code

```sql
update public.first_week_cases
set pending_proposal = jsonb_build_object(...)
where id = grant_case_id and revision = presented_revision;
if not found then
  raise sqlstate 'PT409' using message = 'Case revision changed.';
end if;
result := public.first_week_case_json(grant_case_id);
```

Exercise the real MCP transport against migrations loaded in order, not a parallel test schema:

```bash
deno test --allow-net --allow-env --allow-read supabase/tests/agent_integration_test.ts
```

For OAuth account resumption, harbor_get_first_weeks uses the verified family client with first_week(list/status), separate from case-grant mutations. When adding a scope, compare the length of scopeDescriptions with the cardinality guard in public.harbor_mcp_start. The consent test must start a transaction requesting every advertised scope through the real PostgreSQL migrations. Checking discovery alone misses a broker scope-count mismatch.
