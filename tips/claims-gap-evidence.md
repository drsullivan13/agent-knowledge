## Separating claims errors from an unserved expertise gap
**Date:** 2026-11-06
**Context:** Freedom insurance opportunity research
**Tags:** insurance, research, causal-inference, claims, audits

### Problem / Observation

Claims audits quantify payment errors but rarely establish expertise loss as the cause. Combining an expertise mechanism from one country with payment dollars from another creates an unsupported business case. Correcting underpayment is not automatically a carrier saving.

### Resolution / Insight

Require the same population to establish error, financial consequence, expertise attribution, existing controls and residual failure. Keep claims, payments, recommendations and overpayment cases as separate denominators. Check follow-up remediation before calling a gap current. ASIC 2025 specialist-report oversight findings include an insurer already outsourcing report QA; CGC subsequent eight-insurer follow-up reports improved controls. CA 2024 audit reports $440,713.69 due in 271/2,676 random files but no causal expertise breakdown.

### Commands / Code

```sh
rg -n 'caus|denominator|remedi|existing|counterevidence' /Users/dansullivan/Documents/ChatGPT/Freedom/expertise-gap-*.md
```

Primary starting points:
- https://www.dir.ca.gov/dwc/AuditUnit/Audit-Annual-Report2024.pdf
- https://www.asic.gov.au/about-asic/news-centre/articles/home-insurance-claims-handling-improvements-need-to-go-further-asic-says
- https://insurancecode.org.au/resources/oversight-of-external-experts-follow-up/

Full synthesis: /Users/dansullivan/Documents/ChatGPT/Freedom/claims-expertise-gap-evidence.md

### U.S. specialist-report follow-up (2026-11-06)

Distinguish report authorship, internal peer review, independent review of another firm, and coverage decisions. AREHNA explicitly offers other-firm engineering report validation; Trident describes its own two-expert QA; WPIRS advertises impairment review at $995/case (separate software is $995/year). Do not label the category unserved. NY AG Murky Waters pp23–24 documents historical specialty mismatch; Sandy court sanctions cover misconduct, not a clean technical-error loss. ECAB14-0252 establishes $6,616.87 overpayment from a medical-adviser rating error despite specialist access. Later differing opinions do not automatically prove error: ECAB21-0836 reverses debt for unresolved medical conflict.

```sh
rg -n 'actual|sanction|independent|denominator|Limits' /Users/dansullivan/Documents/ChatGPT/Freedom/us-specialist-*.md
```

Full synthesis: /Users/dansullivan/Documents/ChatGPT/Freedom/us-specialist-report-review.md

### Review-access evidence boundary

CA State Auditor2019-106 observed 4/32 selected StateFund claims denied pending unavailable medical examinations, accepted average4months later. This is examination access, not records-only report-review scarcity. 2019-102 fee/supply findings predate2021 fee reform. Texas2026 designated-doctor report measures appointment-to-narrative receipt, not appointment queue or independent-review availability. Do not infer carrier unwillingness to buy review from public price or contracted deadline alone. Details: Freedom/specialist-review-cost-time.md.

### Engineering-auditor data and label constraints (2026-11-06)

FEMA public appeal summaries are selected dispositions, not full report/photo packets or engineering truth labels. ASCE https://www.asce.org/about-asce/terms-conditions/ expressly restricts licensed content/derived material in AI inputs, training and datasets; retrieval is not an automatic workaround. Need permissioned reference sources plus distinct rights for file review, evaluation, training and cross-client reuse. Label findings against source evidence with independent qualified reviewers; retain reasonable disagreement and insufficient evidence. Missing upload attachment does not establish a deficient inspection. Rule metadata must distinguish mandates, recommendations, assignment requirements and heuristics. Detailed design: /Users/dansullivan/Documents/ChatGPT/Freedom/auditor-first-version-design.md.

## Trace a claims mistake to the actual payment in the court record
**Date:** 2026-11-08
**Context:** U.S. structural flood claims and engineering-review pitch research
**Tags:** insurance, flood, evidence, primary-sources, pitch

### Problem / Observation

Sanctions and policy limits can obscure the actual claim-handling consequence. The November 7, 2014 Sandy court order describes both the unsupported report revision and a subsequent reinspection payment in the same primary record.

### Resolution / Insight

Read pp. 11–12 for the deleted sand/access limitation and p. 14 for reinspection after sand removal. The insurer paid approximately $11,000 for foundation damage found upon reinspection. Keep this distinct from the later $1.1m litigation-cost sanctions and the gross policy-limit settlement. This payment is one observed claim consequence, not prospective audit savings or a prevalence estimate.

### Commands / Code

Use web.find on the government-hosted November 7, 2014 order for `sand` and `approximately $11,000`. Verify the physical pagination in the returned lines. Original: https://www.govinfo.gov/content/pkg/USCOURTS-nyed-2_14-cv-00469/pdf/USCOURTS-nyed-2_14-cv-00469-0.pdf .

## Use executed unit prices and separate claim-frequency denominators
**Date:** 2026-11-08
**Context:** US claims-engineering buyer validation
**Tags:** insurance, procurement, peer-review, pricing, denominators

### Problem / Observation

A vendor’s offering, an approved spending ceiling, an executed per-review fee and actual purchased review counts answer different questions. Engineering expenses on a claim can include the initial investigation.

### Resolution / Insight

Citizens’ executed Florida sinkhole agreements effective February 12, 2026 define disputed-report peer review in section 1.17 and give base fees of $888 or $935 in Exhibit A. The service may include fieldwork. Its public assignment totals do not isolate actual peer reviews. FEMA’s April 2, 2015 bulletin records 15,841 of 144,473 Hurricane Sandy claims with engineering expense, or 10.96%. Use that as an event-specific engineering-expense rate. Do not transfer the rate to paid independent audits or the sinkhole fee to residential flood pricing.

### Commands / Code

```sh
pdftotext -layout /private/tmp/citizens-sinkhole-executed-sdii.pdf - | rg -ni -C 4 'Peer Review|Per Review|Effective Date'
```

Source: https://www.citizensfla.com/documents/20702/40110606/Contract%20Sdii-Holdco%20LLC%20dba%20Sdii%20Global%20LLC.pdf and https://www.co.monmouth.nj.us/documents/24/Sandy_NFIP_Reform_04022015.pdf . Page 2 of the bulletin contains the original denominator. FEMA A1, A6 and C13 illustrate how to check whether crucial evidence was available prior to a denial or arrived during appeal. See research-engineering-assignment-volume.md and research-engineering-appeals.md in the Freedom workspace.

## Freedom claims business is review software with customer-owned human review
**Date:** 2026-11-08
**Context:** Freedom insurance startup product definition, corrected by user
**Tags:** insurance, software, consumer-channel, technical-reports, business-model

### Problem / Observation

An earlier presentation treated the company as a provider of a signed engineer opinion. The founder specifically clarified that the company supplies technology that automates review work. Human users make the final review. Residential floods are the initial domain; nationwide expansion across narrow technical report categories is the longer-term ambition.

### Resolution / Insight

Use output/pitch/claims-report-review-software.pdf and its PPTX as the current model. Design around cross-document evidence links, version comparisons, reasoning questions and review prioritization. Customer staff or their specialists own file-specific judgments. Domain experts may design rubrics and evaluate the system without becoming a deliverable on each claim. Distinguish a homeowner identifying a discrepancy, an adviser using software on the homeowner's behalf, a carrier sponsoring a portal, and a homeowner paying for a one-time product. Price software on value actually captured. Do not use the Citizens human-review fee as software willingness to pay. Keep carrier and policyholder data isolated and qualify each report category and jurisdiction separately.

### Commands / Code

```sh
rg -n 'What the computer|homeowners contact|national business|make money' /Users/dansullivan/Documents/ChatGPT/Freedom/tmp/pitch/software/slides.json
```

## Qualify WYO data uses and claims QA software pilot denominators
**Date:** 2026-11-08
**Context:** Freedom software build plan and claims-file pilot acquisition
**Tags:** insurance, WYO, data-rights, evaluation, pricing, claims-quality

### Problem / Observation

Possession of NFIP engineering records and a willing claims sponsor do not establish broad evaluation or model-training rights. Existing carrier audit infrastructure also changes the actual comparator and potential budget owner.

### Resolution / Insight

Review the participating insurer’s executed arrangement for the actual dates. The published FY2026 and FY2027 WYO arrangements restrict use of nonpublic arrangement data outside its scope (Art III.F.2.b); Art XII.C.1 restricts disclosure of qualifying FEMA confidential material. The FY2027 start was corrected to December 1, 2026. Separate service processing, internal evaluation, reusable benchmarks, commercial training and cross-client use. Citizens' March/April 2024 procurement record reports Inpoint SaaS assisted 54,188 end-to-end claim audits since 2021 across claim categories. Do not count these as engineering reports. Keep attempted cases, billable files, blinded reference reads and operational comparator reviews separate. Reserve held-out files before calibration. A sponsor or adviser owns its review note; the insurer owns the claim decision.

### Commands / Code

```sh
rg -n 'first data request|Where to get|Who to speak|What one paid file' /Users/dansullivan/Documents/ChatGPT/Freedom/output/claims-review-software-build-plan.md
```

Primary sources: https://agents.floodsmart.gov/sites/default/files/media/document/2025-07/FY-2026-financial-assistance-subsidy-arrangement.pdf ; https://public-inspection.federalregister.gov/2026-08728.pdf ; https://public-inspection.federalregister.gov/2026-09957.pdf . Citizens board procurement https://www.citizensfla.com/documents/20702/30488971/20240410%2B04Ba%2BClaims%2BQuality%2BAssurance%2BSoftware%2BAI.pdf/3704a9a5-499c-d61c-0972-e3312ef2bfb4?t=1711469965651 .
