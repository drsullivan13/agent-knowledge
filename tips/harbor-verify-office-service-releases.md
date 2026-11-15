## Verify home-care service releases against the dashboard
**Date:** 2026-11-15
**Context:** Harbor NJ home-care evidence
**Tags:** office identity, source provenance, production API

### Problem / Observation
An operator can list several registered branches under one intake number. A family may also find an adult day center at the same street address as an in-home care office. Neither a shared phone nor a building identifies which service the family can ask for.

### Resolution / Insight
Match the named service division and exact office against the operator's own directory. Keep the registered phone in the identity fields and describe central intake as such. Check the exact public fact and its cited URL on each published profile, and compare experience scores before and after.

### Commands / Code
Run this after deployment and substitute the release provider ID.
```sh
curl -fsS 'https://eldercare-concierge-one.vercel.app/api/research?id=north-jersey-hp-hp0261504' | jq '{facts: [.facts[].text], sources: [.sources[].url], score: .experience.value}'
node research/north-jersey/home-care-coverage/audit.cjs --self-test
```
