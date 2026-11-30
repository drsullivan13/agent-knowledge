## Check Harbor coverage reminders with the app closed
**Date:** 2026-11-30
**Context:** Hosted PostgreSQL, pg_cron, first-week family inbox
**Tags:** scheduler, attendance, coverage, family updates

### Problem / Observation

The dispatch installation script contains two independent jobs. Checking only HTTP dispatch cannot establish whether clock-driven visit updates run.

### Resolution / Insight

Use the named SQL-only job for internal coverage and attendance checks. Compare a successful scheduled run with the shift evidence and family inbox. The job can operate while external delivery is disabled.

### Commands / Code

```sql
select cron.schedule('first-week-visit-checks','* * * * *','select public.first_week_sweep_visits(20)');
select j.active,r.start_time,r.end_time,r.status
from cron.job j join cron.job_run_details r on r.jobid=j.jobid
where j.jobname='first-week-visit-checks'
order by r.start_time desc limit 3;
```
