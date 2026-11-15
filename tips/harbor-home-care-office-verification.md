## Verify agency reach and actual family actions independently
**Date:** 2026-11-14
**Context:** Harbor North Jersey agency research and mobile QA
**Tags:** home-care, service-area, ZIP, outreach, reviews, Eastern-time

### Problem / Observation

A state-registered office pin and a family's ZIP answer different questions. The same office complex can contain competing firms in different suites. A dial link or a proposed home introduction also cannot establish that the agency accepted it.

### Resolution / Insight

Check both a one-mile search with an explicitly served ZIP and a nearby office with unknown reach. In East Brunswick, distinguish HP0436900 at A2 Suite 3 from the historical Building C registrations. Preserve office identity, source and verification date separately from direct service territory. On a remote family device, read the proposed invitation in New Jersey Eastern time. Verify it survives a reload as proposed until a separate family confirmation. Use the agency’s official branch contact for a family-initiated interview. Link-only third-party pages add no extra score or firsthand accounts.

### Commands / Code

```sh
curl -fsS 'https://eldercare-concierge-one.vercel.app/api/search?zip=08817&radius=1&category=home-care&evidence=service-area' | jq '.providers[] | {id, distanceMiles, serviceAreaMatch}'
curl -fsS 'https://eldercare-concierge-one.vercel.app/api/reviews?id=north-jersey-hp-hp0413400' | jq '{providerId, count:(.accounts | length)}'
python3 research/north-jersey/home-care-review-links/validate.py
```
