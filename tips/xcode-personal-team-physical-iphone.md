## Install a Personal Team build on a connected iPhone
**Date:** 2026-11-29
**Context:** Native iOS development while Apple Developer enrollment is pending
**Tags:** Xcode, Personal Team, devicectl, iPhone, provisioning, bundle ID, Developer Mode

### Problem / Observation

A paired iPhone was ready for development but the app's distribution team was unavailable in Xcode. The existing bundle ID could not be registered by the signed-in Personal Team. Under the command sandbox, `devicectl` timed out initializing CoreDevice and `codesign --verify` returned `CSSMERR_TP_NOT_TRUSTED`. Both commands worked with access to the corresponding macOS services.

### Resolution / Insight

Confirm the physical device is paired and has Developer Mode enabled. Xcode's `IDEProvisioningTeamByIdentifier` preference lists `teamID`, `teamName`, and `isFreeProvisioningTeam`; output only the team fields needed. Build with command-line team and bundle-ID overrides, using a separate local bundle ID when Apple rejects the existing one. Confirm the signed app's identifier and the connected iPhone in the embedded profile. Install and verify with `devicectl`. If installation succeeds and launch returns a security denial mentioning explicit trust, have the device owner trust the Developer App profile in iPhone Settings → General → VPN & Device Management. A Personal Team profile expires after seven days.

### Commands / Code

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcrun devicectl --timeout 12 list devices
xcrun devicectl --timeout 15 device info details --device "$device_udid"
# Run from the app repository. Set device_udid, team_id, and local_bundle_id first.
local_project=$(mktemp -d "${TMPDIR:-/tmp}/harbor-device.XXXXXXXX")
git archive HEAD | tar -x -C "$local_project"
xcodebuild -project "$local_project/Harbor.xcodeproj" -scheme Harbor \
  -configuration Debug -destination "platform=iOS,id=$device_udid" \
  -derivedDataPath "$local_project/Build" -allowProvisioningUpdates \
  -allowProvisioningDeviceRegistration DEVELOPMENT_TEAM="$team_id" \
  PRODUCT_BUNDLE_IDENTIFIER="$local_bundle_id" build
app="$local_project/Build/Build/Products/Debug-iphoneos/Harbor.app"
codesign --verify --deep --strict "$app"
xcrun devicectl device install app --device "$device_udid" "$app"
xcrun devicectl device info apps --device "$device_udid" --bundle-id "$local_bundle_id"
xcrun devicectl device process launch --device "$device_udid" "$local_bundle_id"
```
