## Verify a composable First Week Status Shortcut

**Date:** 2026-11-30
**Context:** Harbor iOS App Intents
**Tags:** Swift, Shortcuts, simulator, MCP

### Problem / Observation

A successful SwiftUI snippet can show the right care week while returning no value for the next Shortcuts action. Opening a chat app is a separate path and does not prove that either shortcut chaining or private case retrieval works.

### Resolution / Insight

Return both the status string and the snippet. Test the actual IntentResult.value using a fixture account and a URLProtocol that can change the signed-in owner before completing the RPC. Verify a real consumer assistant can use the question and case reference alone in a separate synthetic read. Record the physical Shortcuts chain as a separate test.

### Commands / Code

From the iOS checkout run `bash DirectoryTests/run.sh`. Look for `PASS: actual first-week Shortcut values`. The status action uses `.result(value: shared.statusText, view: FirstWeekShortcutHandoff(...))`. Verify requested windows remain distinct from agreed start and end timestamps, particularly for overnight visits.
