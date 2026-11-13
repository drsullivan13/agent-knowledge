## Reuse Next.js 16.4's existing development server
**Date:** 2026-11-12
**Context:** Harbor local visual verification
**Tags:** harbor, nextjs, dev-server, browser, concurrency

### Problem / Observation

Starting `next dev` on a different port does not isolate a second development server in the same checkout. Next.js 16.4.6 prints a ready message, then exits when another development server owns the checkout. A production server can also show an older build than the current source.

### Resolution / Insight

Use the development-server URL printed in the singleton error for current-source browser checks. Do not stop another agent's server or rebuild its shared output. Keep browser sessions separate. Check the process result, not just the initial ready message.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
npm run dev -- --hostname 127.0.0.1 --port 4319
```

In this run, the command reported an existing server at `http://127.0.0.1:4318`. Browser checks against that URL exercised the current source, while port 3000 still showed the previous production build.
