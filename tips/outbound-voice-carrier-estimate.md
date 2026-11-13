## Calculate an outbound voice estimate by transport
**Date:** 2026-11-13
**Context:** Harbor voice pilot and carrier pricing
**Tags:** voice, openai, live-api, twilio, sip, cost

### Problem / Observation

Older Realtime examples use a carrier media bridge. Applying those carrier and streaming prices to the native Live SIP route double-counts parts of the estimate.

### Resolution / Insight

Look up the actual destination's outbound SIP termination rate. Estimate active GPT-Live session seconds and billable PSTN minutes separately, then add the DID rental, backend reasoning and tools, any other legs, fees and operating costs. Check the current Live SIP guide and carrier prices before each pilot. November 2026 primary sources: https://developers.openai.com/api/docs/guides/voice-sip and https://www.twilio.com/en-us/sip-trunking/pricing/us .

### Commands / Code

```sh
python3 -c 'assert round(25*(5*.05+5*.0100)+1.15,2)==8.65'
```

The example uses 25 five-minute calls, US Zone 1, and one month's DID. USD 8.65 covers voice, SIP termination and number rental only.
