## Schedule a local-time digest from accepted evidence
**Date:** 2026-11-29
**Context:** Harbor first-week PostgreSQL family updates
**Tags:** digest, postgres, timezone, outbox, duplicate notification

### Problem / Observation
Creating a digest during an inbox read leaves a closed iPhone without a scheduled email. Independently inserting alerts from a visit sweeper and an evidence trigger duplicates the same family notification.

### Resolution / Insight
Write the inbox from the append-only evidence record in its original transaction. Key each recap by case and local publication day. Put its future publication timestamp on both inbox and delivery job. The read query and send claim can honor the same timestamp without waking the application. Maintain one path for urgent alerts.

### Commands / Code
```sql
digest_date := (new.created_at at time zone 'America/New_York')::date;
if (new.created_at at time zone 'America/New_York')::time >= time '18:00' then
    digest_date := digest_date + 1;
end if;
due := (digest_date + time '18:00') at time zone 'America/New_York';
```
Exercise the SQL suite in a disposable Harbor database and run the local transport tests:
```sh
psql -X -v ON_ERROR_STOP=1 -f supabase/tests/first_week_updates.sql
psql -X -v ON_ERROR_STOP=1 -f supabase/tests/first_week_email.sql
deno test supabase/tests/first_week_email_test.ts
```
