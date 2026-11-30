## Record the saved inquiry receipt for a Harbor demo
**Date:** 2026-11-30
**Context:** Harbor debug app, iPhone Simulator, simctl, AXe, FFmpeg
**Tags:** harbor, demo, recording, inquiry, simulator, video

### Problem / Observation
A passing XCTest result may retain assertions and text attachments without any video of the family opening the receipt. The Chatham saved-week fixture can render this interaction locally with synthetic data.

### Resolution / Insight
Launch the installed debug app with the captured directory and a saved draft containing an older sent inquiry. Record the transition from Plan into Week details. The detail page names Senior Helpers Madison and explains where the office can reply. Label the footage as a rehearsal. Use the current simulator UI to locate the week row.

### Commands / Code
From the HarborMobile checkout, using a booted test simulator with the debug build installed:

```zsh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
export SIMCTL_CHILD_HARBOR_UI_DIRECTORY_FIXTURE="$(cat HarborUITests/Fixtures/directory-07928.json)"
export SIMCTL_CHILD_HARBOR_UI_HANDOFF_FIXTURE=saved-week
export SIMCTL_CHILD_HARBOR_UI_SAVED_WEEK_DRAFT=1
export SIMCTL_CHILD_HARBOR_UI_SAVED_WEEK_OFFICE=known
export SIMCTL_CHILD_HARBOR_UI_SAVED_WEEK_INQUIRY=sent
xcrun simctl launch --terminate-running-process booted com.harbor.mobile
xcrun simctl io booted recordVideo --codec=h264 /tmp/harbor-inquiry-demo.mp4 &
capture_pid=$!
# Open the Chatham row in Plan. Stop recording after the receipt appears.
kill -INT "$capture_pid"
wait "$capture_pid"
ffprobe -v error -show_entries stream=codec_name,width,height,duration /tmp/harbor-inquiry-demo.mp4
```
