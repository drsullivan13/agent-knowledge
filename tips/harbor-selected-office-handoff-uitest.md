## Prove a native iOS copy action byte-for-byte with a fixture-backed XCUITest
**Date:** 2026-11-29
**Context:** Harbor iOS (SwiftUI, Xcode 27, iPhone 17 simulator), selected-office personal-agent handoff
**Tags:** harbor, swiftui, xcuitest, fixtures, urlprotocol, pasteboard, xcresult, accessibility

### Problem / Observation
Live directory tests were skipped by default and could not prove that the exact copied text carried one office ID. In addition, `.accessibilityIdentifier` on a `DisclosureGroup` replaced the identifier of the `Text` inside it, so XCUITest could not find the child.

### Resolution / Insight
- Pass the captured API JSON (about 64 KB) to the app in `launchEnvironment`. In a DEBUG build, serve it through a `URLProtocol` on the production `HarborDirectoryClient(session:)`, so the real decoding path runs. Clear a dedicated `UserDefaults` suite for the test store.
- Files in a `PBXFileSystemSynchronizedRootGroup` test folder are bundled automatically. Load them with `Bundle(for: Self.self)`.
- Read the exact text from a `Text`'s accessibility label, then attach it with `XCTAttachment(string:)`. A runner environment variable such as `TEST_RUNNER_HARBOR_EXPORT_DIR` arrives as `HARBOR_EXPORT_DIR`, and the simulator runner can write to that host `/tmp` path.
- To check the copy independently, run `simctl pbpaste <udid>` after the test and `cmp` the result with the exported file.
- Put identifiers on the inner element only. Tap the DisclosureGroup by its label.

### Commands / Code
```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
TEST_RUNNER_HARBOR_EXPORT_DIR=/tmp/out xcodebuild -scheme Harbor -destination id=$UDID -derivedDataPath /tmp/dd \
  -resultBundlePath /tmp/out/r.xcresult test-without-building -only-testing:HarborUITests/HarborUITests/<test>
/Library/Developer/PrivateFrameworks/CoreSimulator.framework/Versions/A/Resources/bin/simctl pbpaste $UDID > /tmp/out/pb.txt
xcrun xcresulttool export attachments --path /tmp/out/r.xcresult --output-path /tmp/out/att   # manifest.json maps names
```
