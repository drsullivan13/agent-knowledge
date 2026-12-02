## Check hosted Harbor receipt continuity after a lost browser response
**Date:** 2026-12-01
**Context:** Harbor concierge, protected Vercel preview, Playwright WebKit
**Tags:** harbor, playwright, webkit, vercel, lost response, receipt, account isolation, browser back

### Problem / Observation

Blocking all outbound preview requests can report a scope failure before account sign-in. Vercel's optional feedback script is a third-party GET. A permitted same-origin GET can also be abandoned by the browser during navigation.

### Resolution / Insight

Continue to abort the known non-navigation `GET https://vercel.live/_next-live/` feedback resources. Record those as nonfatal. Treat an approved same-origin GET as cancelled only when the request failure or the first error line identifies cancellation, an already handled route, or a disposed request context. Keep other scope violations and transport failures fatal. Log bounded static route category and assertion IDs rather than errors, URLs, bodies, or credentials.

### Commands / Code

Inject the short-lived Vercel trusted OIDC header only for the explicitly pinned preview origin. Deliver redirects to the browser instead of following them with the added header.

```js
const response = await route.fetch({
  headers: {
    ...await request.allHeaders(),
    'x-vercel-trusted-oidc-idp-token': process.env.VERCEL_OIDC_TOKEN,
  },
  maxRedirects: 0,
  maxRetries: 0,
  timeout: 20_000,
});
await route.fulfill({ response });
```

With fresh dedicated QA accounts, intercept only the first validated explicit inbox submit. Use `route.fetch({ maxRedirects: 0, maxRetries: 0 })` to send its unchanged request. Record the successful receipt in memory, then `route.abort('failed')` without delivering the response to the browser. Confirm that the pending state survives reload and only the explicit Check or retry action reconciles the same receipt and submission. Check the owner-scoped list for exactly one row. Use ordinary sign-out and browser Back in guest and second-account states. Assert the second account's successful list and exact old-receipt 404. Use dedicated fixtures because ordinary Supabase global sign-out may end an account's other sessions.
