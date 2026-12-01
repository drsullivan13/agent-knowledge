## Rehearse the phone handoff from the family’s quote receipt
**Date:** 2026-12-01
**Context:** Harbor iPhone, Supabase first-week-quotes, Twilio SIP
**Tags:** harbor, quote, first-week, voice, SIP, readiness

### Problem / Observation

A deployed Edge Function and a scheduled cron job can coexist with an offline calling service. The app checks for a recent successful worker heartbeat. A positive family authorization is separate from a carrier acknowledgment or an office price.

### Resolution / Insight

Run the integrated disposable-database rehearsal, including concurrent delivery of a single reviewed plan with a flexible visit. Verify the office answer and list readback. Check hosted readiness by timestamp without invoking a real tick.

### Commands / Code

From HarborMobile:

    deno test --no-lock --allow-read --allow-net=127.0.0.1 supabase/functions/first-week-quotes/{voice_test,conversation_test}.ts scripts/first-week-qa/quote_only_test.ts

    select exists(select from harbor_first_week.quote_phone_worker where last_seen > now() - interval '5 minutes') as ready;
    select active from cron.job where jobname = 'first-week-quote-calls';
