## Verify SF Symbols without interrupting a UI test
**Date:** 2026-11-29
**Context:** HarborMobile, Xcode, iOS 27.0 Simulator build 24A434 on Apple silicon
**Tags:** ios, swiftui, symbols, accessibility, UIKit, xcrun, CoreGlyphs, design-review

### Problem / Observation

Searching only symbol_order.plist produces false failures for supported legacy names such as doc.on.doc. The mounted runtime may be under the Cryptex mount directory even when /Library/Developer/CoreSimulator/Volumes is empty.

### Resolution / Insight

Read runtimeRoot from simctl, inspect CoreGlyphs’ public aliases and name availability, then ask UIImage to load every name. A small Simulator executable launched with simctl spawn can run this check while XCTest owns the foreground app. No Simulator preferences or installed app state change.

### Commands / Code

From the SwiftUI repository in zsh, select the ID of the booted iOS 27 simulator you intend to verify. Include literal call-site arguments of custom icon wrappers and both branches of computed icon names.

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcrun simctl list devices booted
symbol_runtime=$(xcrun simctl list runtimes --json | jq -r '.runtimes[] | select(.version=="27.0") | .runtimeRoot')
glyph_bundle="$symbol_runtime/System/Library/CoreServices/CoreGlyphs.bundle"
plutil -extract 'doc.on.doc' raw "$glyph_bundle/name_aliases.strings" 2>/dev/null || python3 - "$glyph_bundle" <<'PY'
from pathlib import Path
import plistlib, sys
bundle = Path(sys.argv[1])
print(plistlib.loads((bundle/"name_aliases.strings").read_bytes())["doc.on.doc"])
PY
cat >/tmp/check-harbor-glyphs.swift <<'SWIFT'
import UIKit
let names = ["doc.on.doc", "hands.sparkles", "sun.horizon"]
let missing = names.filter { UIImage(systemName: $0) == nil }
print("Resolved", names.count - missing.count, "of", names.count, missing)
exit(missing.isEmpty ? 0 : 1)
SWIFT
xcrun --sdk iphonesimulator swiftc -target arm64-apple-ios17.0-simulator /tmp/check-harbor-glyphs.swift -o /tmp/check-harbor-glyphs
codesign -f -s - /tmp/check-harbor-glyphs
xcrun simctl spawn "$symbol_simulator_id" /tmp/check-harbor-glyphs
```

The complete Harbor run returned `Resolved 38 of 38 []`. The public metadata maps doc.on.doc to document.on.document. Its original name is available on iOS 13.
