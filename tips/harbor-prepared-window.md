## Keep a prepared consultation window exact
**Date:** 2026-11-29
**Context:** Harbor public-form booking, personal assistants, React
**Tags:** consultation, MCP, DST, prefill

### Problem / Observation
An HTML datetime-local input loses the offset during the repeated fall-back hour. Re-parsing the displayed local time can silently shift an assistant-prepared request by one hour.

### Resolution / Insight
For an unchanged wall-clock field, submit its validated original UTC instant. For edits, run the regular local-time validation. A prepared window takes precedence over previous booking defaults and always requires fresh consent.

### Commands / Code
Generate the URL with URLSearchParams to preserve exact redirect matching.
```ts
const path = "/dashboard?" + new URLSearchParams({ office, start, end });
const from = startInput === localTime(start) ? Date.parse(start) : localInstant(startInput);
```
