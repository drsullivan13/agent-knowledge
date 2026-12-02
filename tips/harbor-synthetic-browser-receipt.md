## Replay a private Harbor receipt in WebKit with fixture-only auth and data
**Date:** 2026-12-01
**Context:** Harbor concierge Next.js receipt, Playwright WebKit, Supabase SSR
**Tags:** harbor, playwright, webkit, supabase, synthetic, inbox, receipt, isolation

### Problem / Observation

A static receipt mock skips the real inbox route, contract validation, list to detail navigation, heading focus and reload behavior. Installing a synthetic Supabase cookie through the browser's cookie jar sends it to Next middleware, whose auth client could make a real network call.

### Resolution / Insight

In a disposable Playwright context only, present the synthetic cookie in the page's JavaScript view of `document.cookie`. Use the actual local Next production build and its normal `/inbox` route. Assert no local HTTP request carried the synthetic cookie. Use Playwright routing to fulfill the synthetic project's allowlisted auth and read endpoints and abort everything else. Never run this initialization in the product application.

### Commands / Code

Using a preview-enabled local build with a fake publishable key, construct the encoded synthetic session and install the init script before opening the route:

```js
const encode = value => Buffer.from(JSON.stringify(value)).toString('base64url');
const expires_at = Math.floor(Date.now() / 1000) + 7200;
const access_token = `${encode({alg:'HS256',typ:'JWT'})}.${encode({sub:user.id,exp:expires_at,aud:'authenticated'})}.synthetic`;
const cookie = `sb-${projectRef}-auth-token=base64-${encode({
  user, access_token, refresh_token:'synthetic', token_type:'bearer', expires_at,
})}`;
await context.addInitScript(value => {
  Object.defineProperty(document, 'cookie', { get: () => value, set: () => {} });
}, cookie);
```

Fulfill `GET /auth/v1/user` with the dummy user. Fulfill `POST /rest/v1/rpc/list_requests` with `{ items, hasMore: false }`, and `POST /rest/v1/rpc/read_request` with a version 1 receipt matching the requested UUID. Populate its request from `docs/concierge-inbox/fixtures.v1.json`. Confirm no `sb-` cookie in `await route.request().allHeaders()` on the local host. Hold the first mocked read response long enough to verify Loading requests and absence of the confirmation. Release it, verify heading focus and a single receipt message, expand the original wording, and reload to verify a new mock read. Reject all unrecognized routes and assert none were requested. A separate untouched context can verify the guest sees Sign in.
