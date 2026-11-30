## Verify the public Harbor consultation reply route
**Date:** 2026-11-29
**Context:** Harbor website MCP and first-week-agent
**Tags:** MCP, office-reply, routing, Supabase, Vercel

### Problem / Observation

Public find_care and prepare_consultation run in the website repository. Phone app and Edge discovery changes alone do not update these tools. Consultation submission and private status use the mobile repository's Edge function.

### Resolution / Insight

Verify public search through the website MCP. For office replies, verify the website route and the deployed Edge runtime path independently. The recipient's capability stays in the URL fragment until explicit submission. Use an all-zero synthetic value to check routing without touching any real request.

### Commands / Code

```sh
curl -sS https://eldercare-concierge-one.vercel.app/api/mcp -H 'Accept: application/json, text/event-stream' -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_care","arguments":{"zip":"07928"}}}'
cd HarborMobile
deno test --no-lock --allow-net=127.0.0.1 --allow-read scripts/first-week-qa/consultation_send_test.ts
```

### Fresh-chat history

With a verified booking-read grant, `harbor_get_office_updates` reads `public.consultation_updates` using the owner's database session. The request's winning handoff is needed for send authority, not for account history. In the original schema, unanswered requests lack a send timestamp. The latest-20 ordering uses the winning ticket's issue time and then a stable request ID tie-breaker. A visible office response takes precedence for ordering. Run `deno test --no-lock --allow-net=127.0.0.1 --allow-read scripts/first-week-qa/consultation_send_test.ts` in HarborMobile to check access and expiry together.

### Distinguish an empty history from no office reply

The SQL visibility check uses the private link's issuance deadline, including for an already recorded reply. A direct email to the family bypasses that link. Verify the owner-scoped MCP response retains reply_visibility for both populated and empty results:

```sh
node_modules/.bin/tsx --test tests/mcp-server.test.ts
```

The advertised duration follows the 168-hour interval in the consultation_office_reply migration, measured from link issue, never from the response timestamp.

### Returning families across booking channels

Use harbor_consultation_summary with bookings read access when the family does not remember the office or channel. The existing outreachBookingState projection determines confirmed managed times and callback-window status. For the North Jersey public forms the worker's timezone is America/New_York. Verify empty, non-applicable, partial, and all-source failures through the MCP transport:

```sh
node_modules/.bin/tsx --test tests/mcp-server.test.ts tests/mcp-account-tools.test.ts
```

The office update RPC uses the authenticated owner's session. The scheduler ledger must filter by user_id, while the form ledger must filter by owner_id. Fetch 21 to return at most 20 with truthful has_more per channel.

### Export confirmed consultations for personal calendars

Read harbor_consultation_summary, then pass exactly one bookingId (managed) or publicFormJobId (form) to harbor_get_consultation_calendar. The form export requires an upcoming confirmed owned row with a receipt and a supported office. Repeated exports preserve the UID; compare office and time as well when an agency issued a separate invitation. Test both ledger namespaces and download-vs-delivery behavior locally:

```sh
node_modules/.bin/tsx --test tests/consultation-invite.test.ts tests/mcp-account-tools.test.ts
```

### Family reports of an office callback

A personal scheduler can use callback_follow_up.preferred_window_ends_at as a check-in point. A direct call to the family is known to Harbor only if the family reports it. Record the report through harbor_record_callback_report using the callback_revision from the same booking in the latest owner-authorized summary. A correction increments the revision, so a delayed earlier write cannot restore a cleared report. The phone booking ledger retains the office evidence and the family report in separate columns; a reported call never establishes an appointment.

```sh
node_modules/.bin/tsx --test tests/consultation-callback-report.test.ts tests/consultation-office-callback.test.ts tests/mcp-server.test.ts
```
