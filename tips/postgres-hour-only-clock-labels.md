## Normalize hour-only AM/PM before PostgreSQL time casts
**Date:** 2026-11-29
**Context:** Harbor first-week care, PostgreSQL 16
**Tags:** postgres, time, am-pm, timezone, dst, scheduling

### Problem / Observation

A recognized human clock endpoint such as `9 AM` is not valid PostgreSQL `time` input. The start of `9 AM–noon` raised an error while computing a care deadline.

### Resolution / Insight

After validating the endpoint syntax, insert explicit minutes for hour-only AM/PM endpoints, and translate `noon` and `midnight` separately. For a New Jersey date, convert the resulting local timestamp using `AT TIME ZONE 'America/New_York'`. Check the round trip to reject nonexistent local times and the neighboring one-hour instants to detect ambiguous fall-back times. Ask for agreed timestamps with offsets when no unique instant exists.

### Commands / Code

```sql
select regexp_replace('9 AM', '^([0-9]{1,2}) ?([ap]m)$', '\1:00 \2', 'i')::time;
-- 09:00:00
```
