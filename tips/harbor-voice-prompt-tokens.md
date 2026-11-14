## Measure the rendered Harbor Realtime prompt
**Date:** 2026-11-14
**Context:** Harbor Voice Lab, OpenAI tiktoken
**Tags:** realtime, tokenizer, o200k_base, prompts

### Problem / Observation
File size includes JavaScript syntax and omits expanded scenario fields. The Live request sends a session instruction and a separate opening message.

### Resolution / Insight
Render each persona in both modes with the same outreach fixture on both revisions. Count each field separately and add. Report o200k_base as a text-token estimate until the provider confirms its exact billing tokenizer.

### Commands / Code
```js
const instructions = instructionsFor(scenario, brief);
const opening = outreachOpening(brief, scenario);
console.log(JSON.stringify({instructions, opening}));
```
```python
import json, sys, tiktoken
r = json.load(sys.stdin)
enc = tiktoken.get_encoding("o200k_base")
print(sum(len(enc.encode(r[field])) for field in ("instructions", "opening")))
```
