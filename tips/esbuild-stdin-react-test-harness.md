## Compile browser hook harnesses with the project's JSX settings
**Date:** 2026-11-13
**Context:** Harbor, React 19, tsx, esbuild stdin, Playwright
**Tags:** react, esbuild, tsx, playwright, jsx, hooks, testing

### Problem / Observation

An esbuild `stdin` browser harness containing JSX timed out while waiting for a real React hook to mount. The browser error was `React is not defined`. The input imported `useState`, not the default React namespace. The project's `jsx: "react-jsx"` setting was not applied to stdin until the config path was explicit.

### Resolution / Insight

Pass the project tsconfig explicitly to esbuild. Observe browser `pageerror` events when diagnosing mount timeouts before investigating hook lifecycle logic. This fixed the import harness without changing production code.

### Commands / Code

```ts
import { resolve } from "node:path";

const result = await build({
  stdin: {
    resolveDir: process.cwd(),
    loader: "tsx",
    contents: harnessSource,
  },
  bundle: true,
  platform: "browser",
  write: false,
  tsconfig: resolve("tsconfig.json"),
});
```

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
npx tsx --test tests/use-workspace-import.test.ts tests/use-workspace-persistence.test.ts
```
