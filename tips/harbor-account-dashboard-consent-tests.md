## Verify Harbor dashboard account consent with the real hook
**Date:** 2026-11-13
**Context:** Harbor, Next.js, React, account workspace UI
**Tags:** harbor, accounts, consent, demo-import, browser, esbuild, playwright

### Problem / Observation

An automatic blank-profile dialog can prevent optional demo import. Saving the profile creates the first cloud row, after which import must be unavailable. Account initialization must not inspect private browser-local demo data.

The workspace hook clears import eligibility as soon as import starts. Treating that change as a conflict makes the confirmation dialog show an incorrect blocked state during a normal save. A failed import leaves pending workspace data, so retry the save rather than launching another import.

### Resolution / Insight

Keep profile editing explicit. Offer a deliberate local-demo check before revealing an import action. Require a separate checkbox confirmation naming private plan and rehearsal history. On a failed import, close the confirmation so the dashboard exposes Retry saving or Reload latest from the hook's actual state. Key view state by the hook's authoritative owner. Remount drafts only after a successful explicit reload.

Use the real Dashboard and useWorkspace hook in a browser bundle. Stub only Next navigation and the external Supabase identity boundary, then route the actual workspace GET/PUT contract. Count demo storage reads and observe PUT payloads. Keep UI-only tests for controlled pending, conflict, failed reload and owner-switch states.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
npx tsx --test tests/dashboard-account.test.ts
```

The browser harness bundles with the esbuild already provided by tsx. Dashboard dependencies include Leaflet CSS and browser compile-time environment constants, so use these options.

```ts
loader: { ".png": "dataurl" },
define: {
  "process.env.NODE_ENV": '"production"',
  "process.env": "{}",
},
```

On this Mac, launch Playwright with the installed Chrome executable when the Playwright browser cache is absent.

```ts
executablePath: "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
```
