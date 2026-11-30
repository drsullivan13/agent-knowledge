## Verify a palette generator refactor preserves the exported design
**Date:** 2026-11-30
**Context:** Harbor iOS design review, Python token generator
**Tags:** design-tokens, OKLCH, reproducibility, refactoring

### Problem / Observation

Numerical tolerances alone can miss reordered CSS declarations or changed examples in the standalone preview.

### Resolution / Insight

Rebuild all three artifacts and check both the independent color assertions and the tracked output bytes. The following verified the refactor that consolidated candidate theme mappings and cached sRGB luminance.

### Commands / Code

From the Harbor iOS checkout, with a clean baseline for the generated files:

```sh
cd 'docs/design-review/Palette proposal'
python3 build_palette.py
python3 verify_palette.py
git diff --exit-code -- palette.css palette-tokens.json index.html
```
