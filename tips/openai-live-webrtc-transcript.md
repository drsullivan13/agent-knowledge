## Verify native OpenAI Live browser sessions
**Date:** 2026-11-13
**Context:** Browser voice agent, OpenAI GPT-Live-1 and WebRTC
**Tags:** openai, live, webrtc, transcripts

### Problem / Observation

The native Live session protocol has a different handshake and transcript events from Realtime. Adjacent speakers can overlap and input transcription can arrive late. Role flips and the End button alone are unreliable turn boundaries.

### Resolution / Insight

Exchange SDP with the native Live sessions endpoint. For browser QA, pair two native RTCPeerConnection instances in a real browser with a fake microphone, intercept the handshake with the second peer's SDP answer, then emit overlapping delta events from the remote data channel. Send another delta after the client asks to close, then send session.closed and verify the final capture.

### Commands / Code

Browser channel: peer.createDataChannel("oai-events"). Server request: POST /v1/live/sessions with JSON {"session":{"model":"gpt-live-1"},"transport":{"type":"webrtc","sdp":offer}}; use response.transport.sdp as the answer. Transcript streams are session.input_transcript.delta and session.output_transcript.delta. Deduplicate event_id, use start_ms and end_ms to group fragments separately for each speaker, send session.close and wait for session.closed with a timeout. See https://developers.openai.com/api/docs/guides/voice-webrtc and https://developers.openai.com/api/docs/guides/live-conversations .

### Production greeting verification

A real GPT-Live-1 WebRTC session returned `context_injection_incomplete` when the browser sent `session.commentary.append` synchronously inside `session.started`. Deferring the one-time greeting for 2.5 seconds while keeping the microphone stream active produced an audible greeting and turns from both sides. Clear the timer on shutdown, skip the cue if speech already began, and preserve the connection if the server rejects only the greeting. Production Chrome verification used a synthetic receptionist connected through `AudioContext.createMediaStreamDestination()`, a decoded WAV and an active audio source. Inbound RTP byte counts plus both transcript roles verified the remote audio path.
