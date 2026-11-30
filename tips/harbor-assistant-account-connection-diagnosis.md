## Diagnose Harbor account setup from the actual assistant
**Date:** 2026-11-29
**Context:** Claude personal plugins, ChatGPT personal MCP server, Harbor OAuth
**Tags:** harbor, claude, chatgpt, mcp, oauth, pkce

### Problem / Observation

Claude can retain a Harbor connector under **Not active** and still describe a stale set of tools. ChatGPT can install a private plugin before connecting the underlying OAuth app. A redirect back to the plugin directory may conceal an OAuth error.

### Resolution / Insight

In Claude's Plugins → Your plugins, choose Connect on the inactive Harbor entry. Grant the requested read scope. In a new chat, ask for harbor_check_connection and allow the read. Match the provider's real reply to a new server receipt.

In ChatGPT use Plugins → Add → Add custom MCP server. Choose OAuth, advanced settings, User-Defined OAuth Client, client ID harbor-chatgpt, token endpoint authentication none, and base scope harbor:workspace:read. When diagnosing a failed redirect, inspect only the error and error_description from the observed ChatGPT callback. Never copy state, authorization codes, or grant values into logs. RFC 6749 section 3.1 requires ignoring unknown authorization parameters while retaining strict duplicate rejection and validation of security-relevant parameters.

### Commands / Code

Run the real PostgreSQL-backed OAuth suite in the web checkout:

```sh
npx tsx --test tests/mcp-oauth.test.ts
```

Compare a no-family-data receipt timestamp to the actual assistant test:

```sql
select client_id, max(last_verified_at)
from harbor_mcp_oauth.connection_receipts
group by client_id;
```

For subsequent status questions, verify the protected action after the initial
workspace-only check. Claude's inline Connect requested harbor:bookings:read.
ChatGPT resumed the original question after consent to workspace and booking
reads. Include the per-tool OAuth scopes in the tool descriptor's
`_meta.securitySchemes` and enforce the same scope independently at the server.
A booking via a web form does not establish that an email reply link was issued.

Meta distinguishes user-created custom connectors
(https://www.meta.com/en-gb/help/superintelligence/1687253048996149/)
from discovery in its reviewed directory. Testing personal setup requires
authorized Muse access. Public directory availability does not verify a
signed-in Harbor connection.

For expressly authorized native iPhone QA, Muse's bundle identifier is
`com.facebook.hatch`. The composer is the text view `lobster-chat-input` and
the send button is `hch-send-button`. A generic accessible Send tap returned
success while the complete test prompt was still in the composer. If the
editor still equals the exact pending QA draft, the following app-specific
interaction worked:

```swift
muse.buttons["hch-send-button"]
    .coordinate(withNormalizedOffset: CGVector(dx: 0.5, dy: 0.5)).tap()
```

Verify the editor clears and the outgoing message appears in the thread.
Wait for the assistant's actual reply before reporting an MCP invocation.
Never replace an unrelated pending draft or resubmit a delivered test.

A November 29 live ChatGPT check distinguished a stale tool catalog from expired consent. The original plugin remained attached but had no harbor_get_first_weeks tool; its Reconnect screen offered only ten older scopes. Adding a fresh custom MCP plugin against the same production URL discovered all thirteen scopes (including first-week read and draft). In ChatGPT Plugins → Add → Add custom MCP server, choose User-Defined OAuth Client, enter harbor-chatgpt, token endpoint auth method none, and base scope harbor:workspace:read. Choose only needed permissions at consent, then explicitly mention the fresh plugin in the composer. A production draft receipt and the matching PostgreSQL row verified actual discovery and signed execution. Reconnecting an old account is not proof its installed tool catalog was refreshed.

### Check a signed action without acting on a case

On the Harbor website MCP, use the current signed connection to call `harbor_check_connection` with `{"account_action":"harbor_stop_first_week_search"}`. A denied result names the consent option for that action. A granted result establishes the account permission. Check local tool discovery separately if the action is missing in the consumer app. Passing an empty object keeps the existing identity-and-time receipt. The check writes the assistant verification time and does not read a care case.
