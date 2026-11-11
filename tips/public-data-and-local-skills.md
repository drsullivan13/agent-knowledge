## Verify the unit and access path in public flood-data research
**Date:** 2026-11-11
**Context:** Source verification for U.S. flood claim report review
**Tags:** openfema, nfip, public-data, pagination, engineering-reports

### Problem / Observation

Claims API rows, appeal memos, research inspections and engineering reports are different units. A public catalog link can fail while the data API works. Equal memo titles can belong to different decisions. A joined court docket can contain more than one order about the same claim.

### Resolution / Insight

Query the current public v3 OpenFEMA claims count and its field dictionary before interpreting counts. To inventory FloodSmart decisions, deduplicate by official memo URL and cross-check the results across page sizes if the total is short. In November 2026 the 36-per-page results had an overlap; the 24-per-page view recovered the missing distinct HVAC URL. Check the original memo when an index omits a decision tag. Identify claim-specific court passages by the underlying dispute, not the docket hosting an order. Keep permissions for each attached report or photo separate from a right to read a judgment or research database.

### Commands / Code

```sh
curl -qfsSL 'https://www.fema.gov/api/open/v3/NfipClaims?%24count=true&%24top=1&%24select=asOfDate'
curl -qfsSL 'https://www.fema.gov/api/open/v1/OpenFemaDataSetFields?%24filter=openFemaDataSet%20eq%20%27NfipClaims%27%20and%20datasetVersion%20eq%203&%24select=name%2Ctype&%24top=150'
```

## Install a Markdown-only skill in one workspace after a GitHub archive 404
**Date:** 2026-11-11
**Context:** Codex desktop project-local Humanizer skill install
**Tags:** codex, skills, github, workspace, humanizer

### Problem / Observation

The official installer downloading the blader/humanizer repo-root zip returned 404 although the linked upstream SKILL.md and MIT license were public. Installing the full repository was unnecessary for this Markdown-only skill.

### Resolution / Insight

Download the two exact upstream text files to temporary paths, inspect the frontmatter and license, and install only those files in the workspace's .agents/skills/humanizer folder. Obtain normal write permission when .agents is protected. Verify the local file matches the downloaded bytes.

### Commands / Code

```sh
curl -qfsSL https://raw.githubusercontent.com/blader/humanizer/main/SKILL.md -o /private/tmp/freedom-humanizer-skill-20261111.md
curl -qfsSL https://raw.githubusercontent.com/blader/humanizer/main/LICENSE -o /private/tmp/freedom-humanizer-license-20261111.txt
mkdir -p .agents/skills/humanizer
install -m 644 /private/tmp/freedom-humanizer-skill-20261111.md .agents/skills/humanizer/SKILL.md
install -m 644 /private/tmp/freedom-humanizer-license-20261111.txt .agents/skills/humanizer/LICENSE
cmp .agents/skills/humanizer/SKILL.md /private/tmp/freedom-humanizer-skill-20261111.md
```
