## Check a hosted Harbor email redirect
**Date:** 2026-11-13
**Context:** Harbor, Next.js, Supabase Auth, Vercel
**Tags:** supabase, auth, redirect, vercel

### Problem / Observation

The hosted signup email arrived, but verification redirected to localhost. Signing in with an already confirmed account and testing RLS both succeeded. Neither test exercises the hosted email redirect.

### Resolution / Insight

Check the Harbor project's Site URL and Redirect URLs in Supabase Auth. Test with a newly issued email on the same browser as the initiating PKCE request. The database SQL connector cannot update these project-level settings. Check redirect destinations without printing the verification token, code or fragment.

### Commands / Code

```js
const destination = new URL(response.headers.get("location"));
console.log(destination.origin, destination.pathname);
```

The expected production origin is https://eldercare-concierge-one.vercel.app and the callback path is /auth/callback. Keep controlled-account workspace persistence tests separate from this mail check.
