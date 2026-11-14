## Remove a verified outreach QA object from the private lab store
**Date:** 2026-11-13
**Context:** Harbor Voice Lab, Vercel Blob, private outreach result QA
**Tags:** harbor, vercel, blob, outreach, qa

### Problem / Observation

The development OIDC file alone may not grant private production Blob access. The installed CLI env-run command can misinterpret an inline Node -e script as a Vercel option.

### Resolution / Insight

Use a bounded Node file and run it with the linked project's production environment. The script should have only the exact request ID produced by the QA run. Check the stored pathname and pass its current object ETag when deleting. No credential output or file is needed.

### Commands / Code

```sh
npx --yes vercel@65.15.0 env run -e production --scope drsullivan13s-projects -- /usr/bin/env node /tmp/harbor-clean-own-outreach.cjs
```

```js
const { del, head } = require('/Users/dansullivan/workspace/harbor-voice-lab/node_modules/@vercel/blob');
async function removeExactQA(requestId) {
  const pathname = 'harbor-voice-lab/v1/outreach/' + requestId + '.json';
  const object = await head(pathname);
  if (object.pathname !== pathname) throw new Error('QA path mismatch');
  await del(pathname, { ifMatch: object.etag });
}
```
