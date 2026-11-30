## Verify family-authored consultation text across both Harbor endpoints
**Date:** 2026-11-29
**Context:** Harbor iOS, MCP, consultation delivery
**Tags:** harbor, MCP, care_details, draft, idempotency, iOS

### Problem / Observation

The website MCP and the earlier Edge MCP both expose prepare_consultation. A capable
client can use an older saved endpoint. When live delivery was disabled the Edge
preview originally omitted the actual inquiry, leading agents to show an editable
fallback message instead. On iPhone, ChatGPT can also render the directory URL as
a link preview and retain an unrelated draft across app activations.

### Resolution / Insight

Use the same synthetic office, ZIP and care_details on both endpoints. Compare
submission_request.subject and .body and inspect delivery_status independently.
Check the personal agent's actual tool receipt. A visible answer or a working
universal link cannot establish the source of the answer. On iOS keep the
tested Harbor handoff and the target composer in the same UI test, verify the
office/ZIP and family intent, and preserve any other draft.

### Commands / Code

From harbor-ios:

```sh
deno test --no-lock --allow-read --allow-net=127.0.0.1 scripts/first-week-qa/consultation_send_test.ts
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s scripts/first-week-qa -p test_live_claude_consultation.py
```

For a staging or production read-only comparison use tools/call with
`{"name":"prepare_consultation","arguments":{"provider_id":"north-jersey-hp-hp0104400","zip":"07928","care_details":"Weekday meals starting Friday."}}`.

The standard preview must omit care_details even when the user names an office and asks about email sharing. Compare that path with the Saturday synthetic fixture, which asks to keep travel plans private. To verify a live CLI agent sends exactly the family-authored note, run from harbor-ios:

```sh
qa=scripts/first-week-qa
python3 "$qa/live_agent_consultation.py" --brief "$qa/fixtures/madison-saturday-preview.txt" --expected-care-note 'Dad comes home Friday. Can someone be with him Saturday morning?' --provider-id north-jersey-hp-hp0104400 --zip 07928 --synthetic-public-case
```

For read-only public tools on the mixed OAuth website MCP, advertise the anonymous scheme with `_meta: { securitySchemes: [{ type: "noauth" }] }`. Verify the actual production descriptor as well as an anonymous tool call. A client with an old private plugin installation can retain its previous auth policy. Replay with the same family prompt in a fresh consumer chat and distinguish tool arguments, returned text, and any personal-email composer the host renders.
