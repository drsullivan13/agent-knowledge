## Test a Harbor voice handshake
**Date:** 2026-11-13
**Context:** Harbor Voice Lab, browser WebRTC, Node
**Tags:** openai, voice, webrtc, testing

### Problem / Observation

A mocked SDP response can conceal an incompatibility between the browser's GPT-Live events and the server's upstream API.

### Resolution / Insight

Assert the provider URL and payload in the server test. GPT-Live takes JSON at POST /v1/live/sessions and returns the answer in transport.sdp inside a 201 JSON response. Test the actual browser peer independently, including a transcript delta arriving during graceful close. Credentialed provider verification is a separate test.

### Commands / Code

```sh
cd ~/workspace/harbor-voice-lab
node --test server/live.test.js server/api.test.js
```
