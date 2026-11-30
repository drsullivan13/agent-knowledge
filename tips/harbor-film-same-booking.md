## Film the same booking in Harbor and a personal assistant
**Date:** 2026-11-30
**Context:** Harbor mobile confirmation, local MCP rehearsals, video capture
**Tags:** Harbor, MCP, receipts, iOS, demo

### Problem / Observation
The seeded mobile saved-week scenario uses a different visit from a completed assistant rehearsal. Matching price and office alone does not establish that the two scenes describe one booking.

### Resolution / Insight
In the isolated capture project, return the recorded owner-scoped case for the saved-week list and get fixture responses. Match the booked shift’s offer ID to the agent’s receipt before filming the app. Preserve absent agreed-time fields. Harbor displays the requested window and indicates when no separate agreed time was recorded.

### Commands / Code
```python
records = (event.get("data") for event in evidence["events"])
cases = (row.get("result") for row in records if isinstance(row, dict))
case = next(c for c in cases if isinstance(c, dict)
            and any(s.get("status") == "booked" and s.get("offer_id") == evidence["result"]["receipt"]
                    for s in c.get("shifts", [])))
```
