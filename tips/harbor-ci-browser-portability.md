## Reproduce Harbor browser tests outside macOS
**Date:** 2026-11-16
**Context:** Harbor, Node 24, Playwright 1.65, GitHub Actions
**Tags:** harbor, ci, linux, playwright, clean-checkout, docker

### Problem / Observation

Main CI at `2b20f6f` failed only in the canonical demo synchronization test. The test hardcoded `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`. A tracked-only clone passed on macOS, but Linux reproduced the missing-executable error.

### Resolution / Insight

Reuse `launchWorkspaceBrowser` from `tests/helpers/workspace-browser.ts`. It selects installed macOS Chrome when present and otherwise uses the existing Chromium configuration. Preserve the test's synchronization, isolation, write-count, and backoff assertions.

The Linux image provides `python3`, not `python`. Three invocations across `tests/home-health-rebuild.test.ts` and `tests/home-health.test.ts` required the alias. Replacing those invocations with `python3` passed all 13 home-health tests without changing their assertions.

The mobile BAYADA discovery test can click Apply filters while the autocomplete popup covers the button. The failure trace records the suggestions message intercepting pointer events. Wait for the Provider or town combobox to report `aria-expanded="true"`, then press Escape before clicking Apply filters. That sequence passed three consecutive runs in each viewport. Do not wait on an unqualified listbox locator: the SDK temporarily exposes two matching listboxes while loading.

The public Playwright image contains Node 26, so install Node 24 explicitly for a matching reproduction. The image lacks `patch`; mount the candidate test and copy it over the tracked baseline instead.

Docker's credential helper can hang during a public image pull. An empty Docker configuration avoids that helper, but also removes the configured daemon context. Supply both the empty configuration and the explicit local socket.

### Commands / Code

```sh
mkdir -p /tmp/harbor-ci-docker-config
docker --host unix:///Users/dansullivan/.docker/run/docker.sock \
  --config /tmp/harbor-ci-docker-config \
  pull mcr.microsoft.com/playwright:v1.65.0-noble
```

Inside the Linux image:

```sh
npm install --prefix /runtime --no-audit --no-fund node@24.20.0
export PATH=/runtime/node_modules/node/bin:$PATH
node --import tsx --test --test-name-pattern="canonical demo sync" tests/outreach.test.ts
```
