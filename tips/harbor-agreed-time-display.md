## Display an office-agreed visit for a traveling family
**Date:** 2026-11-29
**Context:** Harbor, Swift Foundation, first-week case readback
**Tags:** harbor, timezone, booked, first-week, swift

### Problem / Observation

A first-week shift can have a broad requested window and separately recorded agreed_start_at and agreed_end_at. A Saturday evening visit in New Jersey may have both UTC timestamps on Sunday.

### Resolution / Insight

Use the agreed pair only for a booked shift and a valid increasing interval. Format both endpoints in the care market's time zone, even if the phone is elsewhere. Keep the original window when there is no agreement. The supported North Jersey market uses America/New_York.

### Commands / Code

On macOS, try this with the device timezone set to Los Angeles:

```sh
TZ=America/Los_Angeles swift -e 'import Foundation
let f = DateIntervalFormatter()
f.timeZone = TimeZone(identifier: "America/New_York")!
f.dateTemplate = "MMMdjm"
let parse = ISO8601DateFormatter()
print(f.string(from: parse.date(from: "2030-01-06T03:00:00Z")!, to: parse.date(from: "2030-01-06T11:00:00Z")!))'
```

In US English the local interval spans January 5 at 10 pm to January 6 at 6 am.
