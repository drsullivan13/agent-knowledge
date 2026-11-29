## Verify first-time consultation continuity
**Date:** 2026-11-29
**Context:** Harbor consultation booking, Next.js, Supabase PKCE
**Tags:** signup, consultation, QA

### Problem / Observation
A returning account skips the signup callback where the selected office can be lost.

### Resolution / Insight
Run a fresh browser context against the app with a loopback mail and auth fixture. Start at a specific office, switch between sign-in and signup, open the confirmation using the same browser context, then verify the browser returns to the same office. Count requests before and after consent and simulate the office response separately. Record fixture timing separately from family time.

### Commands / Code
Check the public production sign-in context without creating an account:
```sh
curl -fsSL 'https://eldercare-concierge-one.vercel.app/login?next=%2Fdashboard%3Foffice%3Dnorth-jersey-hp-hp0054400' | rg -o 'WellCare Nurses and Staffing Inc\.' | head -1
```
