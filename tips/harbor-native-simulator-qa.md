## Run native Harbor QA across a CoreSimulator version mismatch
**Date:** 2026-11-24
**Context:** Harbor iOS scaffold, Xcode 27.2, installed iOS 27.0 runtime
**Tags:** harbor, swiftui, ios, xcodebuild, simctl, axe

### Problem / Observation
Xcode could compile against its SDK but rejected a specific simulator destination because the installed CoreSimulator framework was 1171.7 and Xcode expected 1174.21. The xcrun simctl wrapper started first-launch setup. The installed framework still supported the installed simulator runtime.

### Resolution / Insight
Build with the generic simulator destination and install the resulting app with the installed framework's simctl. This allows live interaction and screenshots without changing the system-wide developer directory. Building the XCTest bundle alone does not run the test suite.

### Commands / Code
From HarborMobile, after selecting the device UDID from the list:
```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
sim=/Library/Developer/PrivateFrameworks/CoreSimulator.framework/Versions/A/Resources/bin/simctl
"$sim" list devices available
"$sim" boot "$harborDevice"
"$sim" bootstatus "$harborDevice" -b
xcodebuild -scheme Harbor -destination 'generic/platform=iOS Simulator' -derivedDataPath /tmp/HarborGeneric build-for-testing
"$sim" install "$harborDevice" /tmp/HarborGeneric/Build/Products/Debug-iphonesimulator/Harbor.app
"$sim" launch "$harborDevice" com.harbor.mobile
axe describe-ui --udid "$harborDevice"
"$sim" io "$harborDevice" screenshot /tmp/harbor.png
```
