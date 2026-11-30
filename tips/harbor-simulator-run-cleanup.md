## Clean Harbor’s simulator workspace throughout QA

**Date:** 2026-11-29  
**Context:** Harbor iOS, local Xcode testing and Factory Droid orchestration  
**Tags:** harbor, simulator, xcodebuild, disk, cleanup, droid, user-preference

### Problem / Observation

Dan expects agents to clean their workspace continuously, including simulator testing. Concurrent iPhone test runs on the 8 GB Mac timed out waiting for apps to launch or terminate. Failed xcresults, duplicated screenshots and separate DerivedData folders consumed scarce disk.

### Resolution / Insight

Use one simulator at a time. Reuse a run-scoped build directory, give each test run its own result path, export named evidence, then remove superseded bundles and duplicate exports. Shut down each simulator at handoff. Remove the run's generated builds and logs at the end. Preserve user documents, archives and pre-existing device data. If a requested Droid returns a quota reset time, arrange an actual retry when it resets while independent verification continues.

### Commands / Code

From HarborMobile, inspect device state and disk before and after each suite. Use the UDID of the device owned by that suite.

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcrun simctl list devices booted
df -h /private/tmp
xcrun xcresulttool get test-results summary --path "$harborResult"
xcrun xcresulttool export attachments --filter '*.png' --path "$harborResult" --output-path "$harborExport"
xcrun simctl shutdown "$harborDevice"
```

Use the attachment manifest to identify human-readable screenshot names. Preserve the chosen images and test counts before deleting the temporary run directory.
