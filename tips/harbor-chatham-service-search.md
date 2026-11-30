## Diagnose a single office in Harbor ZIP search
**Date:** 2026-11-29
**Context:** Harbor iOS and the public New Jersey directory
**Tags:** Chatham, service area, ZIP, first-party evidence, iOS

### Problem / Observation
The signed-out exact-coverage endpoint for 07928 originally returned one provider. A radius query returned many registered office points, including records with no first-party contact. The Parsippany Home Instead registry phone belonged to a different branch.

### Resolution / Insight
Verify the operator’s local service-area list and match the branch to its registration before adding ZIP coverage. Correct the directory used by both clients. For nearby alternatives, require an office-level point, numeric distance, and a sourced website or phone. Keep this distinct from published coverage. The API can return a ZIP centroid for an exact match, which is valid for coverage but insufficient evidence of office distance.

### Commands / Code
```sh
curl -fsS 'https://eldercare-concierge-one.vercel.app/api/search?zip=07928&category=home-care&evidence=service-area&response=compact' | jq '.providers[] | [.id,.phone,.serviceAreaMatch]'
curl -fsS 'https://eldercare-concierge-one.vercel.app/api/research?id=north-jersey-hp-hp0397500' | jq '.firstVisit'
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer sh DirectoryTests/run.sh --live
```

For public MCP release QA, call find_care on the production /api/mcp with zip 07928. Check each exact office's published_services.services, source_url and checked_at alongside its own first_visit source. Use the registration-keyed nj-home-care-first-visit.json for reviewed branch services. The Morris County Home Instead branch page verifies both the local intake number and transitional care. An office service list supplies no evidence of a particular shift being staffed.
