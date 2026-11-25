## Keep outreach test frames live while controlling periodic polls
**Date:** 2026-11-16
**Context:** Harbor, Node 24, React 19.3, Playwright 1.65, two-tab hook integration
**Tags:** harbor, outreach, playwright, clock, raf, render, storage, backoff

### Problem / Observation

A globally installed and paused Playwright clock stops application `requestAnimationFrame` callbacks while native browser messages still arrive. A React render held until a frame reproduced `page.waitForFunction: Timeout 30000ms exceeded` in the two-tab outreach integration. Simply starting the existing wait before the remote refresh passed locally, so that alone did not reproduce the reported hosted failure.

Playwright 1.65's installed `waitForFunctionExpression` uses native `injected.utils.builtins.requestAnimationFrame`. Do not claim its polling itself froze without direct evidence.

### Resolution / Insight

In `tests/outreach.test.ts`, fix only wall time with `context.clock.setFixedTime`, suppress only the hook's 15,000 ms periodic interval inside the fixture, and leave frames, messages, storage events, initial polling, and explicit refresh calls live.

Publish committed hook state from an effect after `useOutreach` and notify subscribed predicates. Track saved workspace state separately. Hold the second tab's render while it receives a note or result, then release the render through a real frame. Launching while the rendered note is stale must preserve the canonical note. Check both tabs' saved-write histories for regressions.

Keep the exact 13 requests and 12/1 tab split. Compare request-body multiplicities without imposing ordering on the hook's two parallel workers.

### Commands / Code

```sh
cd /private/tmp/harbor-ci-parallel-jobs
node --import tsx --test tests/outreach.test.ts
```

To exercise the installed Playwright headless shell on macOS without changing the helper that prefers system Chrome:

```sh
node --import 'data:text/javascript,import fs from "node:fs";import {syncBuiltinESMExports} from "node:module";const exists=fs.existsSync;fs.existsSync=path=>path==="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"?false:exists(path);syncBuiltinESMExports();' --import tsx --test tests/outreach.test.ts
```

Both configurations passed all 23 outreach tests. This browser-selection check remains macOS and is not evidence of a Linux pass.
