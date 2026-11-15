## Verify a review month across time zones
**Date:** 2026-11-15
**Context:** Harbor, MyLivingChoice review acquisition
**Tags:** source dates, UTC, America/New_York, provenance

### Problem / Observation

The same original review ID appeared as May in server-rendered HTML and April in a hydrated browser. The source response hash was unchanged.

### Resolution / Insight

Match the original row ID and inspect the displayed month and the published timestamp from the same public page. Check both UTC and the facility time zone before concluding two reviews or two source versions exist. Record the basis when retaining the HTML month; retain year-only precision if the output specifically requires a zone-independent calendar date. A mirror timestamp does not establish the original posting date.

### Commands / Code

```python
from datetime import datetime
from zoneinfo import ZoneInfo
timestamp = datetime.fromisoformat("2026-05-01T00:11:10+00:00")
assert timestamp.strftime("%Y-%m") == "2026-05"
assert timestamp.astimezone(ZoneInfo("America/New_York")).strftime("%Y-%m") == "2026-04"
```
