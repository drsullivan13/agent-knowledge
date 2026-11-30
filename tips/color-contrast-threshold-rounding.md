## Compare contrast before rounding
**Date:** 2026-11-29
**Context:** Harbor semantic color review
**Tags:** WCAG, contrast, sRGB, design tokens

### Problem / Observation

A label can display 4.50 to two decimals and still fall below WCAG AA for normal text. Harbor’s candidate Indigo 600 on Stone 200 is one such pair.

### Resolution / Insight

Linearize the exact sRGB HEX values, compare the unrounded ratio with the criterion, then round for display. For translucent ink first composite against the actual surface. Give both the foreground and background token names in reports.

### Commands / Code

```python
def luminance(hex_color):
    srgb = [int(hex_color[i:i + 2], 16) / 255 for i in (0, 2, 4)]
    linear = [x / 12.92 if x <= 0.04045 else ((x + 0.055) / 1.055) ** 2.4 for x in srgb]
    return sum(c * w for c, w in zip(linear, (0.2126, 0.7152, 0.0722)))

lo, hi = sorted(map(luminance, ('3A4FD1', 'DAD6CD')))
ratio = (hi + 0.05) / (lo + 0.05)
assert round(ratio, 2) == 4.50 and ratio < 4.5
```
