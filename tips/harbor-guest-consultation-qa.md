## Verify public and managed consultation entry separately
**Date:** 2026-11-29
**Context:** Harbor dashboard, signed-out Chatham consultation
**Tags:** consultation, mobile, branch, QA

### Problem / Observation
The same office review URL serves two different purposes. An unconnected Chatham office has public intake information. A managed scheduler uses private account bookings and approval.

### Resolution / Insight
Verify production guest navigation without credentials. A covered direct branch should render its reviewed phone on the initial response and show its source. A no-ZIP pilot should carry its chosen office through the login redirect. Test an uncovered ZIP before reporting coverage.

### Commands / Code
```sh
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' 'https://eldercare-concierge-one.vercel.app/dashboard?office=north-jersey-hp-hp0104400&zip=07928'
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' 'https://eldercare-concierge-one.vercel.app/dashboard?office=north-jersey-hp-hp0054400'
```
