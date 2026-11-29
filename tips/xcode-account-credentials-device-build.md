## Isolate an Xcode account failure from a device build
**Date:** 2026-11-29
**Context:** Native iOS TestFlight archive on macOS
**Tags:** Xcode, TestFlight, signing, keychain, Xcode-Username, unsigned build, DEVELOPER_DIR

### Problem / Observation

A signed archive failed with `No Accounts` and `No profiles` even though `security find-identity -v -p codesigning` listed a valid development identity. Earlier Xcode output identified the account failure as `Invalid credentials in keychain`, with `missing Xcode-Username`. The system developer directory also pointed to `/Library/Developer/CommandLineTools`.

### Resolution / Insight

Use `DEVELOPER_DIR` on the build command to select full Xcode without modifying the machine-wide setting. Build the Release target for a generic iOS device with signing disabled in separate Derived Data to check compilation and linking. Harbor emitted a benign-looking compiler diagnostic that included `exit code 0` on a quiet successful build. Confirm the `BUILD SUCCEEDED` footer with a non-quiet run and inspect the ARM64 executable. The unsigned product cannot be uploaded. For account repair, have the account holder sign in again in Xcode Settings → Accounts. The certificate CN records the identity at issuance and can show a different email from the current Apple Account. The OU identifies the issuing team. Verify current team access in Xcode or in Apple Developer → Membership details after sign-in. Rerun the signed archive after reauthentication.

On Xcode 27, open Settings → Apple Accounts → the signed-in account and inspect its Teams list. If the only entry is Personal Team, Xcode can provision the account for direct device testing. Apple Developer Program membership is required for TestFlight. A signed-in Personal Team can yield `No Account for Team` when the project is pinned to another team. Check membership and the App Store Connect app owner before changing signing settings or the bundle ID. See https://developer.apple.com/help/account/basics/about-your-developer-account/.

### Commands / Code

From the HarborMobile project root:

```sh
./scripts/testflight.sh
security find-identity -v -p codesigning
security find-certificate -c 'Apple Development:' -p | openssl x509 -noout -subject -enddate
harbor_device_check=$(mktemp -d "${TMPDIR:-/tmp}/harbor-device-check.XXXXXXXX")
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild \
  -project Harbor.xcodeproj -scheme Harbor -configuration Release \
  -destination 'generic/platform=iOS' -derivedDataPath "$harbor_device_check" \
  CODE_SIGNING_ALLOWED=NO build
file "$harbor_device_check/Build/Products/Release-iphoneos/Harbor.app/Harbor"
```
