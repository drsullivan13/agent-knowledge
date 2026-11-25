## Integrate the native Harbor public directory with exact ZIP evidence
**Date:** 2026-11-24
**Context:** Harbor iOS, URLSession, public web directory
**Tags:** harbor, swift, ios, directory, canonical-ids, service-area, pagination, concurrency

### Problem / Observation

The public search normally returns nearby offices, not confirmed ZIP coverage.
Legacy native shortlist IDs use HP0303100 while the public directory and account
shortlist use north-jersey-hp-hp0303100. Concurrent browse and hydration requests
can otherwise overwrite newer results or emit stale errors.

### Resolution / Insight

Use explicit user-entered ZIP with category=home-care, evidence=service-area and
response=compact. Independently require exact serviceAreaZips membership and
first-party serviceArea evidence. Never infer coverage from office town, county
text, or distance. Unknown coverage is not a match.

Public source records include kind, supports, checkedAt and URL. Use neutral
office facts or supported agency-reported services, not guessed quality or
availability. Resolve canonical IDs through the public /api/providers endpoint
in batches of at most 100. No credentials are needed.

Normalize only legacy HP + seven digits to north-jersey-hp- plus lowercase HP ID.
Union account IDs through CareStore.addSavedCanonicalIDs(Set<String>), persist
public snapshots, and retain unresolved selections. Ignore stale search results
and failures with a generation token. Coalesce identical saved hydration
requests so an explicit refresh awaits the same in-flight operation.

When driving the simulator through AXe, verify the save button actually changes
to Remove from saved before terminating the app. A successful tap receipt during
navigation animation is not proof of a save.

### Commands / Code

```sh
# Public GET contracts, base https://eldercare-concierge-one.vercel.app
# /api/search?zip=07042&category=home-care&evidence=service-area&response=compact&page=1&pageSize=18
# /api/providers?ids=north-jersey-hp-hp0058900,north-jersey-hp-hp0065000

cd /Users/dansullivan/Documents/ChatGPT/Elder/HarborMobile
/bin/sh DirectoryTests/run.sh --live
HARBOR_RESOURCE_BUNDLE=/tmp/HarborDirectoryDerivedData/Build/Products/Debug-iphonesimulator/Harbor.app \
  /bin/sh DirectoryTests/run.sh --live
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
  xcodebuild -project Harbor.xcodeproj -scheme Harbor \
  -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath /tmp/HarborDirectoryDerivedData \
  build-for-testing CODE_SIGNING_ALLOWED=NO
```
