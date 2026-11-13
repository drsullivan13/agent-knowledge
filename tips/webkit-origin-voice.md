## WebKit can serialize Origin as null on same-origin voice setup
**Date:** 2026-11-13
**Context:** Harbor, browser WebRTC, Safari/WebKit
**Tags:** safari, webkit, fetch, origin, webrtc

### Problem / Observation

On a document using no-referrer, WebKit's POST with explicit same-origin request mode sent Origin: null to the lab. The signed-in iPhone could load transcripts, but voice setup returned HTTP 403 before contacting OpenAI. Chromium alone missed this case.

### Resolution / Insight

Keep the relative same-site URL, same-origin credentials, strict server origin comparison and redirect rejection. Use the default CORS fetch mode for the voice setup POST. In WebKit, POST a deliberately invalid offer while signed in. HTTP 400 invalid_sdp proves the origin check passed without starting a billed session.

### Commands / Code

```js
await fetch('/api/connect', {
  method: 'POST', mode: 'cors', redirect: 'error',
  headers: { 'Content-Type': 'application/sdp' }, body: 'invalid SDP'
});
```
