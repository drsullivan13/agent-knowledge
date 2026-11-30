## Test the consultation context before provider contact

**Date:** 2026-11-30
**Context:** Harbor website MCP
**Tags:** first week, MCP, consultation, routing

### Problem / Observation

A standalone consultation ticket binds a family, office, ZIP and optional message, but carries no saved-week ID or revision. A public preview or a booking-only grant cannot establish what a saved care week permits. A private case must not be looked up using the standalone booking permission.

### Resolution / Insight

Require an explicit consultation context on the website MCP actions that can issue an email ticket, claim a ticket, or contact an office through scheduling, phone, or a form. With omitted context return context_required. With saved_week return the case reference and route to the signed read without using a delivery transport. Only a declared standalone request continues. A self-declared context does not independently prove a caller’s intent. This gate is separate from future support for a true case-bound inquiry.

### Commands / Code

Run `node_modules/.bin/tsx --test tests/mcp*.test.ts` in the web checkout and `node_modules/.bin/tsc --noEmit --incremental false`. For a controlled protocol check, call send_consultation with a synthetic unusable handoff token, confirmed=true, and context={kind:"saved_week",case_id:"<synthetic case UUID>"}. Check for saved_week_context, the same case UUID and harbor_get_first_weeks. The standalone happy-path test checks that context is removed before the existing Edge transport receives the original payload.
