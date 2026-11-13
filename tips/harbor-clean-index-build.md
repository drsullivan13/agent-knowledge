## Verify a staged Next.js build with local cloned dependencies
**Date:** 2026-11-13
**Context:** Harbor production release on macOS APFS
**Tags:** git-index, macos, turbopack, clean-checkout, tests

### Problem / Observation

A source checkout can pass because it contains untracked collection receipts. An index export catches these dependencies, but a node_modules symlink to the active workspace crosses Turbopack's project root.

### Resolution / Insight

Export the index to a fresh directory. Clone the dependency tree with the macOS APFS copy-on-write flag. This keeps dependencies inside the project and uses the normal production compiler. Refresh any paths staged after the export, and rerun affected checks.

### Commands / Code

```sh
verify_dir=$(mktemp -d /private/tmp/harbor-index.XXXXXX)
git checkout-index --all --prefix="$verify_dir/"
cp -cR node_modules "$verify_dir/node_modules"
(cd "$verify_dir" && npm run build && npm test)
```
