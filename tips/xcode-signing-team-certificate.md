## Compare an Xcode project team with the development certificate
**Date:** 2026-11-29
**Context:** Xcode automatic signing and TestFlight
**Tags:** Apple Development, provisioning, signing, xcodebuild

### Problem / Observation
An archive reported No Account for Team even though the Mac held a valid Apple Development identity. The string in parentheses in the certificate display name differed from the team.

### Resolution / Insight
Compare the certificate subject organizational unit (OU) with DEVELOPMENT_TEAM. A matching OU establishes that the certificate belongs to the configured team. It does not establish current Xcode account access, paid enrollment, or an available provisioning profile.

### Commands / Code
```sh
security find-identity -v -p codesigning
security find-certificate -c 'Apple Development:' -p | openssl x509 -noout -subject -enddate
rg 'DEVELOPMENT_TEAM' Harbor.xcodeproj/project.pbxproj
```
Use a more specific certificate name if the keychain contains multiple development identities.
