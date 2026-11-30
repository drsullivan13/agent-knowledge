## Verify a Harbor tool response in the Claude iOS client
**Date:** 2026-11-29
**Context:** Harbor native app to Claude public consultation connector
**Tags:** ios, mcp, claude, xcuitest, harbor

### Problem / Observation

The user message already contains the fallback review URL. Finding that URL after sending does not establish that Claude used Harbor. Reactivating the Claude app from another XCTest can open an empty composer even when the previous conversation was saved.

### Resolution / Insight

Submit the authorized synthetic request once. If interrupted, open the existing office conversation from the Claude sidebar. Verify the assistant's response includes the prepared subject, office, ZIP and canonical review link. Keep the signed-in consumer client test separate from Codex's structured MCP event check and any approved delivery test.

### Commands / Code

From the iOS checkout, replay the exported synthetic native brief against Codex. The test checks both live MCP calls, the returned draft and the hosted review destination.

```sh
python3 scripts/first-week-qa/live_agent_consultation.py --brief /tmp/harbor-model-qa/phone-brief.txt --provider-id north-jersey-hp-hp0104400 --zip 07928 --synthetic-public-case
```

The matching Claude Code check runs with isolated tools and the same public
brief. A connected MCP server at initialization followed by an Anthropic 401
means model authentication failed before invocation. Reauthenticate Claude
Code independently of Harbor consent and rerun:

```sh
python3 scripts/first-week-qa/live_claude_consultation.py --brief scripts/first-week-qa/fixtures/madison-consultation.txt --synthetic-public-case
```

For a signed-in connection check, ask the assistant to verify its Harbor account
connection. The provider calls `harbor_check_connection({})`. Read the family’s
records using `POST /rest/v1/rpc/harbor_mcp_connection_history` with its normal
account session and an empty JSON object. A real check records only the canonical
registered client and timestamp. Anonymous calls return HTTP 401. A prior
receipt survives grant expiry and is evidence of the last check, not current
installation. The static ChatGPT client requires its exact assigned callback
in the deployment; an iPhone ChatGPT launch or Codex CLI run cannot establish
that client registration.

For ChatGPT workspaces using the standard issuer-qualified redirect, confirm
`authorization_response_iss_parameter_supported` in authorization-server
metadata and matching `iss` on success and error redirects. Set the exact URI
with `printf %s 'https://chatgpt.com/connector_platform_oauth_redirect' | vercel env add HARBOR_MCP_CHATGPT_REDIRECT_URI production`
and redeploy production. An accepted authorize request verifies registration;
only an authenticated account tool call demonstrates actual account use.
See https://developers.openai.com/plugins/build/auth.
