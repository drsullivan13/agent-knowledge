## Use bundled Python for local PDF authoring
**Date:** 2026-11-06
**Context:** Codex desktop PDF skill on macOS
**Tags:** pdf, reportlab, python, runtime, macos

### Problem / Observation

The default pyenv python3 lacked reportlab. Codex workspace dependencies supplied a working Python with reportlab and pypdf. System pdftoppm rendered pages successfully despite fontconfig cache warnings under the filesystem sandbox.

### Resolution / Insight

Call load_workspace_dependencies to discover the current bundled paths; use that Python directly. Read the PDF skill and run its artifact-start marker before authoring. Render every final page and inspect images, not just extracted text. Do not assume a fontconfig cache warning means rendering failed: check exit status and inspect actual PNG output.

### Commands / Code

```sh
/Users/dansullivan/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/bin/python3 tmp/pdfs/build_specialty_memo.py
pdftoppm -scale-to 1200 -png output/pdf/specialty-claims-review-opportunity-memo.pdf tmp/pdfs/specialty-memo
```

The example script lives in /Users/dansullivan/Documents/ChatGPT/Freedom/tmp/pdfs/build_specialty_memo.py. It produces two letter-size pages with linked sources and checks the final page count and link annotations with pypdf.
