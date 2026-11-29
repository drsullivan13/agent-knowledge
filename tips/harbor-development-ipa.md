## Package Harbor's signed device build for an offline phone
**Date:** 2026-11-29
**Context:** iOS, Xcode personal development signing
**Tags:** iOS, IPA, codesign, distribution

### Problem / Observation
Xcode cannot install to a disconnected phone. The generic iOS destination can still produce a signed development build. Signature validation inside the restricted shell can report CSSMERR_TP_NOT_TRUSTED when it cannot use the Mac's trust services.

### Resolution / Insight
Build with the phone's existing team and registered bundle identifier. Verify the copied application with macOS trust services, then create a development IPA. Preserve the Payload directory as the archive root. A successful archive check does not establish installation.

### Commands / Code
```sh
mkdir -p /tmp/harbor-profile-ipa/Payload
ditto /tmp/HarborDevice/Build/Products/Release-iphoneos/Harbor.app /tmp/harbor-profile-ipa/Payload/Harbor.app
codesign --verify --strict /tmp/harbor-profile-ipa/Payload/Harbor.app
ditto -c -k --keepParent /tmp/harbor-profile-ipa/Payload output/Harbor-iPhone-development.ipa
unzip -tq output/Harbor-iPhone-development.ipa
```
