## Authenticate stateful Twilio form callbacks without trusting the request URL
**Date:** 2026-11-29
**Context:** Deno/TypeScript Twilio outbound voice webhooks
**Tags:** twilio, voice, webhook, hmac, sha1, idempotency, deno

### Problem / Observation

Twilio signs the complete configured callback URL plus sorted form field names and decoded values. A handler that signs `request.url` trusts proxy-controlled host or scheme data. Multi-step TwiML also needs state, but accepting an unsigned `step` or price from the query lets URL data choose the next action. Duplicate form fields can make application parsing disagree with signature parsing.

### Resolution / Insight

Construct the URL used for SHA1 verification from the configured public callback URL, not the incoming origin. Reject duplicate form fields and duplicate or unknown query fields. Carry the office job in a separately signed, expiring token. MAC each continuation state against that job token, then derive every next action only from verified state and token claims. Atomically bind the first valid `CallSid` to the job and require the same SID on replay.

Use a stable receipt such as SHA256 of `jobId`, `CallSid`, and normalized terminal result. Store it with insert-on-conflict semantics. Treat transport exceptions, rate limits, and 5xx responses as unknown and do not blindly place another call.

### Commands / Code

```ts
let signed = configuredCallbackUrl;
for (const name of [...fields.keys()].sort()) {
  signed += name + fields.get(name);
}
const key = await crypto.subtle.importKey(
  "raw",
  new TextEncoder().encode(twilioAuthToken),
  { name: "HMAC", hash: "SHA-1" },
  false,
  ["verify"],
);
const valid = await crypto.subtle.verify("HMAC", key, suppliedSignature, new TextEncoder().encode(signed));
```

```sh
deno check first-week-voice.ts first-week-voice_test.ts
deno test first-week-voice_test.ts
```
