# Typecheck Harbor iOS sources without a simulator build

When `xcode-select` points at Command Line Tools, `xcrun swiftc` has no iOS SDK and
`xcodebuild` needs a destination. To typecheck app sources anyway:

```sh
SWIFTC=/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/swiftc
SDK=$(DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun --sdk iphonesimulator --show-sdk-path)
"$SWIFTC" -typecheck -sdk "$SDK" -target arm64-apple-ios18.0-simulator Harbor/*.swift
```

- The bare `-target arm64-apple-ios17.0` form fails with "unable to load standard library";
  use the `-simulator` triple and a version the installed SDK still ships.
- The project's `Harbor.xcodeproj` uses `PBXFileSystemSynchronizedRootGroup` (objectVersion 77),
  so new `.swift` files dropped into `Harbor/` join the target with no project edits.
- `CareStore` is `@MainActor`. Code that touches it from inside a `View` inherits isolation,
  but a helper moved into a plain struct does not: annotate the factory `@MainActor` or the
  typecheck fails with actor-isolation errors (seen when extracting `AgentRequestBrief.make`
  out of `PersonalAgentHandoffView`).EOF
