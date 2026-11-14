## Verify both directions of browser voice in production
**Date:** 2026-11-13
**Context:** Harbor private voice lab, Playwright, WebRTC
**Tags:** harbor, voice, qa, webrtc, audio

### Problem / Observation

An HTTP 200 from session negotiation does not demonstrate that a caller hears the receptionist or generates audible output.

### Resolution / Insight

Use an isolated signed-in Chrome context with a synthetic receptionist recording. In the lab page, override getUserMedia to return a Web Audio MediaStreamDestination stream. Start a decoded speech fixture after the greeting. Verify the resulting receptionist turn and the agent's answer in the transcript, then check inbound WebRTC audio bytes. Exercise archive reload and export before deleting only the retained test session.

### Commands / Code

Capture the peer in the test with a subclass of RTCPeerConnection, then run this inside the page after the synthetic reply:

```js
const stats = await window.testPeer.getStats();
const received = [...stats.values()].find(s => s.type === "inbound-rtp" && s.kind === "audio");
if (!(received?.bytesReceived > 0)) throw Error("No inbound audio");
```
