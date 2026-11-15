## Verify historical home-care client awards by office
**Date:** 2026-11-15
**Context:** Harbor, New Jersey registered home-care offices
**Tags:** survey, annual awards, branch identity, BAYADA

### Problem / Observation
Annual recipient lists sometimes identify a team by code, while several separately registered divisions share a city. Direct publisher profiles may omit an address suffix or repeat the suite.

### Resolution / Insight
For a BAYADA team, bridge both the team mnemonic and office number to the operator’s personal-and-companion-care branch before comparing its street and unit to the registration. For a direct profile with ambiguous formatting preserve the literal publisher address and a separate operator address witness. An annual award only establishes that office and year; counts and numeric means require separate publication.

### Commands / Code
From the Harbor repository, rebuild and verify the public projection and office/year counts:
```sh
node --import tsx scripts/release-activated-insights-office-directory.ts --check
python3 -B research/north-jersey/home-care-pulse/validate.py
node research/north-jersey/home-care-coverage/audit.cjs --self-test
```
