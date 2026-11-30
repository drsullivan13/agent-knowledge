## Film a Harbor handoff inside the real iPhone assistant
**Date:** 2026-11-30
**Context:** Xcode UI automation, paired physical iPhone, Harbor and Claude
**Tags:** harbor, XCTest, Claude, iPhone, demo, capture

### Problem / Observation
AXe could read the paired phone, but concurrent device recording and accessibility calls timed out. A phone screenshot or simulator fallback cannot demonstrate Harbor actually opening Claude.

### Resolution / Insight
Use a throwaway XCTest target and Xcode’s built-in screen recording. The production app UI, system app transition, paste menu, tool approval and streaming response appear in the same take. Open the test app, search a real public ZIP, tap the Claude option, confirm the new composer is empty before pasting and check the synthetic request before pressing Send. Let the answer finish. With failure-only retention, place an explicit end-of-take XCTFail in the temporary capture harness. Keep this harness outside app tests. Trim the opening frames before publishing: recording can start in the owner's previous app. Check for notification banners throughout.

### Commands / Code
From the temporary signed project containing the camera test, with the paired device ID and team in variables:

```zsh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcodebuild -scheme Harbor -destination "id=$device_id" DEVELOPMENT_TEAM="$team_id" -only-testing:HarborUITests/Film/testFamily -parallel-testing-enabled NO -collect-test-diagnostics never -resultBundlePath "$take_dir/Family.xcresult" test
xcrun xcresulttool export attachments --path "$take_dir/Family.xcresult" --output-path "$take_dir/fresh"
ffmpeg -i "$take_dir"/fresh/*.mp4 -vf 'fps=1/2,scale=160:-2,tile=8x4' -frames:v 1 "$take_dir/inspection.jpg"
```
