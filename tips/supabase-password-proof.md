## Verify Supabase password changes and recovery sessions
**Date:** 2026-11-13
**Context:** Harbor Next.js and Supabase Auth SSR
**Tags:** supabase, auth, pkce, recovery

### Problem / Observation

Supabase ignores current_password on an ordinary password update when the hosted current-password requirement is disabled. A successful update alone does not prove the user entered their current password.

### Resolution / Insight

Reauthenticate with signInWithPassword against the verified user's email and compare the returned user ID before updating. The PKCE recovery flow has a separate verified JWT AMR entry with method recovery. Open the recovery email in the browser that initiated the request so the SDK can exchange the verifier.

### Commands / Code

    const { data, error } = await client.auth.signInWithPassword({email: user.email, password: currentPassword});
    if (error || data.user?.id !== user.id) throw Error("Current password required");
    await client.auth.updateUser({password, current_password: currentPassword});

For a server-rendered PKCE recovery form verify auth.getUser() and auth.getClaims(), match claims.sub to the verified user, and check claims.amr for recovery. Test login and recovery sessions separately.
