## Finalize Artifact Tool decks with explicit runtime paths; use bundled soffice for PDF fallback
**Date:** 2026-11-06
**Context:** Codex desktop presentation export on macOS
**Tags:** presentations, artifact-tool, pdf, runtime, soffice, finalization

### Problem / Observation

Local Artifact Tool PPTX/PNG exports succeeded, but PDF export failed with `Cannot find module #standard-fonts/Helvetica`. The presentation finalizer also failed its first-party reimport subprocess until RUNTIME_NODE_MODULES was supplied. Neither failure required editing bundled dependencies. Factory Droid delegation was attempted but unavailable due to authentication; do not change credentials to work around that.

### Resolution / Insight

Use load_workspace_dependencies to get current bundled paths. Export PPTX with native objects and render slides through Artifact Tool. Run finalizePresentation with explicit runtime environment and preserve its validation receipt. Convert the validated-equivalent PPTX with bundled soffice, then inspect every PDF page and verify selectable text and source-link annotations with pypdf. Fontconfig cache warnings did not prevent successful conversion. Live artifact-session imports accept absolute .mjs paths; data URLs and cache-busting query suffixes were rejected. Use a new module filename for revised code in a persistent kernel.

### Commands / Code

```sh
env RUNTIME_NODE_MODULES=/Users/dansullivan/.cache/codex-runtimes/codex-primary-runtime/dependencies/node/node_modules RUNTIME_NODE=/Users/dansullivan/.cache/codex-runtimes/codex-primary-runtime/dependencies/node/bin/node /Users/dansullivan/.cache/codex-runtimes/codex-primary-runtime/dependencies/node/bin/node tmp/pitch/finalize-deck.mjs
soffice --headless '-env:UserInstallation=file:///private/tmp/claims-pitch-lo' --convert-to pdf --outdir /Users/dansullivan/Documents/ChatGPT/Freedom/tmp/pitch /Users/dansullivan/Documents/ChatGPT/Freedom/tmp/pitch/candidate.pptx
pdftoppm -scale-to 1280 -png tmp/pitch/candidate.pdf tmp/pitch/pdf-check
```

Verified example: 20 slides, 10 native editable tables, 19 PDF source hyperlinks, full selectable PDF text. The builder/finalizer examples are in /Users/dansullivan/Documents/ChatGPT/Freedom/tmp/pitch. Renderer geometry uses CSS pixels, with 1280x720 corresponding to 12192000x6858000 EMU. Visual inspection remains necessary: a text-overlap issue was caught visually even though structural checks passed.
