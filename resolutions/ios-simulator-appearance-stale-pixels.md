## Simulator reports dark mode while the application renders light pixels

**Date:** 2026-11-29  
**Context:** Xcode 27.2, iOS 27.0 headless CoreSimulator, SwiftUI and XCUITest  
**Tags:** ios, xctest, simulator, appearance, screenshot, dark-mode

### Problem / Observation

A screenshot attachment labeled dark had the same cream page surface as its daylight counterpart. Both XCUIDevice appearance and simctl reported dark. A native framebuffer capture after reinstalling and relaunching the app still showed exact daylight canvas RGB values. Toggling the appearance twice while booted failed to propagate the setting.

### Resolution / Insight

Set appearance, shut down that exact simulator, and boot it again. Its persisted dark preference propagated on restart. Harbor’s raw framebuffer then contained its expected dark canvas (19,31,37) and card (32,49,56). Measure solid surface pixels in the actual image, and signal a setup skip if the host fails to apply the requested appearance. Re-run that skipped case on the preconfigured simulator.

### Commands / Code

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcrun simctl ui "$target_udid" appearance dark
xcrun simctl shutdown "$target_udid"
xcrun simctl bootstatus "$target_udid" -b
xcrun simctl launch "$target_udid" "$app_bundle"
# After the first real screen has loaded
xcrun simctl io "$target_udid" screenshot /tmp/rendered-appearance.png
python3 -c 'from PIL import Image; from collections import Counter; print(Counter(Image.open("/tmp/rendered-appearance.png").convert("RGB").resize((100,200)).get_flattened_data()).most_common(3))'
```
