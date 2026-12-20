# A Gemini Deep Research run moves Kev's best openings from sensor verdicts to document judgment in regulated workflows, but most of its 18 picks sit outside our two active spaces and its incumbent checks are thin

- **Space:** physical-ai (cross-space with ai-appsec)
- **Date:** 2026-12-20
- **Type:** market scan
- **Status:** draft

**This is an imported second opinion. Gemini Deep Research ran on 2026-12-19 and its output was filed without re-verification. Its rankings are opinion, and most of its figures come from vendor or secondary sources, which Gemini flagged itself. Five picks are being vetted separately; see Implications. Shortlist, park and reject calls belong to the repo owner.**

## Summary

- **Gemini's answer:** Kev's strongest openings are vertical workflow tools that judge documents where data cannot leave, such as patient data, export-controlled data, state benefits data or trade secrets. A model that can be fine-tuned for about $1 on a buyer's own labels, with pinned weights, gives an audit trail. Undercutting hosted decision APIs on price is not a business: Jev 1.16 costs about $0.042 per million input tokens [G01, G02].
- **This fits Kev better than our sensor ideas did (opinion).** Kev reads only text, and these inputs are already text owned by the buyer. All six sensor-verdict picks failed vetting on input ownership or incumbents ([decision model opportunities](2026-12-19-decision-model-opportunities.md)).
- **The 18 picks**, ranked by Gemini:
  - Gemini's top four: prior-authorisation appeal triage, FSMA 204 supplier certificate checks, a customs pre-entry discrepancy gate, and FOIA/DSAR redaction triage.
  - The rest cover AppSec, quality, public-sector, finance, telecom, construction, aviation, maritime, defence and email.
- **Scope problem.** Only four picks touch the physical world: food certificates, customs, aircraft defect deferrals and ship inspections. One more (SBOM/VEX triage) fits AI AppSec. The rest would need a `DECISIONS.md` scope entry under D-002.
- **Gemini's own cautions match our vetting:**
  - Kev's calibration can regress after fine-tuning; one team's wrong accepts rose 4× [G05].
  - Date maths and long context are weak [G04].
  - Hosted Jev should be benchmarked first [G01].

## Question

Where do Kev decision models create a real startup opportunity as of December 2026? The question excluded the six ideas already vetted and rejected, and required each pick to pass three tests:
1. The decision needs judgment no incumbent makes well.
2. Its inputs are available to a third party.
3. A payer is losing money or failing audits today.

## Findings

### 1. Method

- **Run:** one Gemini Deep Research run in Chrome on 2026-12-19, using the prompt in the [raw output](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md).
- **Sources:** Gemini listed about 90. Its in-text links are captured in the raw output. The source list kept titles only, so claims without a captured URL cite the raw output.
- **Not done here:**
  - no source was opened;
  - no buyer was contacted;
  - no Kev benchmark was run.
- **Settings:** Gemini's "Personal Intelligence" setting was on. The output shows no personal data.

### 2. Kev facts and conflicts with our earlier reports

| Topic | Gemini says | Our earlier reports | Status |
|---|---|---|---|
| Release | `kev-4b` checkpoint published 2026-09-24; repo pushes to 2026-10-27 [G03] | GitHub release `kev-1.0` dated 2026-10-01 | Consistent: checkpoints came before the tagged release |
| Repo size | 9,755 stars and 668 forks on 2026-11-02 [G03] | 10,905–10,906 stars on 2026-12-18 | Consistent with growth |
| Coverage at ≤5% error | Kev-4B 0.620 vs Jev 0.70 on development data; an earlier Kev-9B snapshot scored 0.45–0.57 [G04] | 0.14, cited in the decision model opportunities report | **Conflict.** It may be a different benchmark or split. Resolve before either figure is cited |
| Self-hosted cost | $3.54 per million requests for Kev-0.8B on an L4; OpenRouter `kev-4b` at $0.042 per million input tokens [G02] | Not measured | New |
| Competitors | Cloudflare Clef-2, Perplexity pplx-decider, OpenAI Decisions, Microsoft-Decision-1.1, Gemini Decision 2, Mica-4B, Laya-421M [G01] | Partly covered (Laya, Clef) | New entrants to check |

### 3. Known Kev limits, according to Gemini

- **Calibration.** A single fitted temperature cannot reorder confidences. A Reddit team that fine-tuned Kev-4B beat Jev on accuracy (96% vs 89%), but its wrong accepts rose 4× in production until the threshold was re-tuned [G04, G05].
- **Dates.** Kev-4B scores 0.65 against Jev's 0.95 on deadline questions [G04].
- **Option order** can flip answers [G04].
- **Long context.** Accuracy is unvalidated beyond 8,192 tokens [G04].
- **Knowledge.** Kev-4B scores 0.565 on MMLU-Pro against Jev's 0.840 [G04].
- **Design rule Gemini draws:** put dates, money and thresholds in ordinary code, re-tune thresholds after every fine-tune, and split documents into pieces under 8k tokens.

### 4. Who is building with decision models

- **Most public building uses hosted Jev** in agent tooling:
  - Stagehand browser primitives;
  - Box incident triage;
  - Dify's question classifier;
  - LangChain judges;
  - the Vercel AI Gateway [G06].
- **Kev-specific activity:**
  - local prompt-injection detection over web fetches, on r/LocalLLaMA [G07];
  - vLLM validation of Kev checkpoints;
  - game and trading demos [G06].
- **No YC company built mainly on Kev was found** [G06].

### 5. Gemini's 18 ranked opportunities

Rank, viability and pain levels are Gemini's opinion. Scope fit is ours (D-002, D-003).

| # | Opportunity | Buyer | Kev reason Gemini gives | Pain cited | Scope fit |
|---|---|---|---|---|---|
| 1 | Prior-authorisation appeal and medical-necessity triage | Hospital revenue-cycle teams, billing firms | Patient data stays in place; fine-tuned on payer denial patterns | 80.7% of Medicare Advantage appeals overturned, but 11.5% appealed [G08] | Outside |
| 2 | FSMA 204 data extraction and supplier certificate checks | QA heads at mid-market food firms | Supplier and formula privacy; high volume | 24-hour traceability rule, now due 2028-07-20; a 2026-10-28 warning letter on unverified supplier certificates [G09] | Physical-adjacent |
| 3 | Customs tariff and pre-entry document discrepancy gate | Customs brokers, importers | Trade secrets; pinned weights as "reasonable care" record | Penalties of 0.5–8× the duty loss [G10] | Physical-adjacent |
| 4 | FOIA and GDPR access-request exemption and redaction triage | Agency FOIA offices, privacy teams | Sovereignty; fixed-cost batch work | 267,056 federal requests backlogged; 47% of EU access requests answered on time [G11] | Outside |
| 5 | On-device prompt-injection screen for agent inputs | Enterprise IT, developer-tool vendors | Runs on a CPU; nothing leaves the device | Not quantified [G07] | AI AppSec, but listed out of scope |
| 6 | SBOM and VEX exploitability triage | AppSec leads in regulated software | Code privacy; volume | 324 exploited vulnerabilities added to CISA's catalogue in 2026 [G12] | AI AppSec |
| 7 | FDA inspection-finding, corrective-action and non-conformance write-up checks | Pharma and device quality heads | Pinned weights are easier to validate | CDER warning letters up 50%; first AI-misuse warning letter in April 2026 [G13] | Outside |
| 8 | SNAP case-file error check before payment | State human-services agencies | State data residency | Federal cost-sharing from FY2028 tied to error rates ≥13.34% [G14] | Outside |
| 9 | Retailer deduction and return-abuse triage | Wholesale brands, retailers | Volume at thin margins | Suppliers lose 5–7% of revenue to retailer chargebacks [G15] | Outside |
| 10 | Card-dispute evidence completeness gate | Merchants, payment providers | Card data minimisation | $128 per dispute; Visa's 1.5% threshold [G16] | Outside |
| 11 | Robocall-database and carrier vetting gate | Voice carriers | Auditability, volume | $10,000 per false filing from 2026-02-05 [G17] | Outside |
| 12 | Construction RFI and change-order exposure check | General contractors | Contract privacy, fixed cost | Median RFI response 9.7 days; 22% never answered [G18] | Physical-adjacent, weak |
| 13 | Bank adverse-media and sanctions false-positive triage | Bank compliance teams | Residency, model governance | Not quantified; crowded [G19] | Outside |
| 14 | Special-education plan compliance pre-audit | School districts | Student privacy | Not quantified [G20] | Outside |
| 15 | Aircraft defect write-up to MEL deferral matching | Regional and charter operators, maintenance shops | Offline hangars; audit trail | Aircraft on ground costs $10K–150K/hour; vendor claim of $1.2M/year per 40 aircraft [G21] | Physical-adjacent |
| 16 | Ship port-state inspection readiness triage | Ship managers | Offline at sea | Vendor claims: detentions up 70%, $80K–150K each [G22] | Physical-adjacent |
| 17 | Defence CUI and export-controlled data classification | Defence subcontractors | Air gap | Not quantified [G23] | Outside |
| 18 | Local email sorting for regulated professionals | Law and accounting firms | On-device privacy | Low willingness to pay [G24] | Outside |

Gemini dropped four areas for lack of evidence: mining shift handovers, game chat moderation, contract and e-discovery review, and consumer embedded devices.

### 6. Gaps in Gemini's work (opinion)

- **Thin incumbent checks.** Several picks look crowded with AI vendors that Gemini did not list. Examples are prior-authorisation and denial AI, card-dispute automation, bank screening and AppSec triage. This is unverified here, and the vetting reports test it for five picks.
- **Vendor figures.** Many pain figures come from vendor blogs, and Gemini labels them as such. Examples are the ship-detention costs, the MEL loss figure, the food recall cost and the customs exam-trigger shares.
- **Hosted versus local.** Gemini assumes buyers refuse hosted LLM APIs, but OpenAI Decisions offers HIPAA terms and EU residency [G01]. This assumption decides whether Kev matters at all.

## Evidence

All rows come from the Gemini output captured on 2026-12-19. No source was opened for this report. Where Gemini gave no URL, the source is the raw output.

| Claim | Source | Source / checked date | Evidence type / limitations |
|---|---|---|---|
| G01. Jev 1.16 costs $0.042 per million input tokens ($0.021 promotional to 2026-12-31), output tokens are free, and there is 24-month support; competitors include OpenAI Decisions with HIPAA and EU residency, Cloudflare Clef, Perplexity pplx-decider, Microsoft and Gemini decision APIs, Mica and Laya | [Gemini output §Kev 1.0 reality check](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md) | Gemini cited Rezolve.ai, TypeSafe docs and others, 2026 / captured 2026-12-19 | Secondary, via Gemini; URLs not captured; not opened |
| G02. Self-hosted Kev-0.8B costs about $3.54 per million requests on an L4 at 63 req/s; OpenRouter lists `kev-4b` at $0.042 per million input tokens | [Gemini output](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md); [OpenRouter Kev 4B](https://openrouter.ai/jaredpalmer/kev-4b) | Gemini cites Palmer's launch post / captured 2026-12-19 | Author and marketplace figures via Gemini; OpenRouter URL inferred from the title, not opened |
| G03. The `kev-4b` checkpoint was published 2026-09-24 (revision 139fdd94); repo pushes ran to 2026-10-27; the repo had 9,755 stars and 668 forks on 2026-11-02 | [Hugging Face kev-4b](https://huggingface.co/jaredpalmer/kev-4b); [GitHub repo](https://github.com/jaredpalmer/kev) | Captured 2026-12-19 | Hub metadata via Gemini; not re-checked |
| G04. Kev-4B coverage at ≤5% error on development data is 0.620 against Jev's 0.70; an earlier Kev-9B scored 0.45–0.57; deadline questions score 0.65 against 0.95; accuracy beyond 8,192 tokens is unvalidated; MMLU-Pro is 0.565 against 0.840; option order can flip answers | [Gemini output §Kev 1.0 reality check](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md) | Gemini cites the Kev repo and model card / captured 2026-12-19 | Author benchmarks via Gemini; **conflicts** with the 0.14 coverage figure in the decision model opportunities report |
| G05. A team fine-tuned Kev-4B to 96% first-choice accuracy against Jev's 89%, but wrong accepts rose 4× in production without re-tuning the threshold | [Gemini output §Kev 1.0 reality check](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md) | Reddit r/LLMDevs, December 2026, via Gemini / captured 2026-12-19 | Self-report; one team |
| G06. Builders use Jev in Stagehand, Box, Dify, LangChain and Vercel AI Gateway, where about 13% of paid teams tried it within 24 hours; Kev tooling includes vLLM validation; no YC company is built mainly on Kev | [Gemini output §Who is already building](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md); [awesome-jev](https://github.com/daftai2026/awesome-jev) | 2026 / captured 2026-12-19 | Ecosystem trackers and vendor claims via Gemini |
| G07. Developers add Kev-4B as a local prompt-injection detector over web-fetch results; the Opper benchmark compared Kev-4B and Jev 1.13 on 362 items | [r/LocalLLaMA thread](https://www.reddit.com/r/LocalLLaMA/comments/1wq2hfc/jev_vs_kev_opensource_jev_alternative_tested_side/) | 2026 / captured 2026-12-19 | Community posts; not opened |
| G08. Medicare Advantage plans denied 7.7% of 52.8M prior-authorisation requests in 2024; 11.5% of denials were appealed and 80.7% of appeals succeeded; hospitals spent $43B chasing payments in 2025; an appeal costs $57.23 | [BilNow billing statistics](https://bilnow.com/medical-billing-statistics/); [Docsumo](https://www.docsumo.com/blog/medical-billing-statistics); [HHS OIG 2026](https://oig.hhs.gov/reports/all/2026/) | 2026 / captured 2026-12-19 | Secondary compilations of KFF, AHA and Premier data; primaries not opened |
| G09. FSMA 204 requires traceability records within 24 hours of an FDA request, with compliance extended to 2028-07-20; a 2026-10-28 warning letter cited reliance on unverified supplier COAs; a $10M average recall cost is vendor-cited | [Waystation FSMA 204](https://www.waystationai.com/blog/fsma-204-24-hour-test-supplier-data-inbox/); [GMP news](https://www.gmp-compliance.org/gmp-news/latest-gmp-news); [Ioni readiness](https://ioni.ai/post/food-safety-compliance-readiness-report) | 2026, 2026-10-28 / captured 2026-12-19 | Vendor and trade press; under vetting (F-report) |
| G10. Customs negligence penalties run 0.5–2× the duty loss, rising to 5–8× for fraud; CBP stopped 3,138 shipments in Q1–Q3 FY2026; the UFLPA entity list reached 187 | [Gaia Dynamics](https://www.gaiadynamics.ai/blog/penalties-for-wrong-hts-codes-cbp-fines-audit-risk-and-how-to-fix-misclassification); [Spinise](https://spinise.com/fr/tools/trade-risk) | 2026, 2026-10-20 / captured 2026-12-19 | Vendor blogs citing statute and CBP; under vetting (K-report) |
| G11. 1.5M federal FOIA requests; 267,056 backlogged; 47% of EU DSARs met the deadline | [Logikcull](https://www.logikcull.com/blog/how-foia-teams-are-fighting-ai-with-ai) | 2025/2026 / captured 2026-12-19 | Vendor blog; primary DOJ and EDPB figures not checked |
| G12. CISA added 324 exploited vulnerabilities between 2026-01-01 and 2026-11-27, against 245 in all of 2025; 79% of 300 leaders had an incident from a known vulnerability | [Vicarius](https://www.vicarius.io/articles/what-is-vulnerability-management); [Minimus](https://www.minimus.io/post/vulnerability-management-engineering-teams-2026) | 2026-12 / captured 2026-12-19 | Vendor survey and blog; under vetting (V-report) |
| G13. CDER warning letters rose 50% in FY2025; FDA issued its first warning letter citing AI misuse in documentation in April 2026; the first QMSR letters followed | [AskDona](https://askdona.com/en/content/learning/fda-warning-letter/); [FDA inspection trends](https://fdainspections.com/fda-pharmaceutical-cgmp-inspection-trends-2025-2026/) | 2026, 2026-02-22 / captured 2026-12-19 | Secondary legal summaries |
| G14. FY2028 SNAP cost-sharing hits states with error rates ≥13.34% hardest; New Jersey cut its rate from 14.33% to 6.86% | [NYC Comptroller](https://comptroller.nyc.gov/reports/annual-state-of-the-citys-economy-and-finances-2025/); [Maryland JCR 2026](https://dls.maryland.gov/pubs/prod/RecurRpt/Joint-Chairmens-Report_Vol-I_2026.pdf) | 2025–2026 / captured 2026-12-19 | Government reports via Gemini |
| G15. US retail returns were about $849.9B in 2025 (Appriss: $706B); suppliers lose 5–7% of revenue to retailer chargebacks | [Chargeflow](https://www.chargeflow.io/blog/refund-abuse); [Sellarix](https://sellarix.ai/de/resources/blog/returns-build-vs-buy) | 2026, 2026-07-22 / captured 2026-12-19 | Vendor blogs citing NRF |
| G16. A chargeback costs a merchant $128; Visa's VAMP threshold has been 1.5% since 2026-04-01 | [Chargeblast](https://www.chargeblast.com/blog/chargeback-statistics-every-merchant-should-know); [Signifyd](https://www.signifyd.com/blog/chargeback-rate-calculation/) | 2026 / captured 2026-12-19 | Vendor blogs |
| G17. FCC fines for false robocall-database filings rose to $10,000 from 2026-02-05; over 1,200 providers were removed in August 2025 | [Mintz](https://www.mintz.com/insights-center/viewpoints/2776/2026-07-01-robocall-enforcement-continues-shift-upstream-fcc-pushes); [Regulatory Oversight](https://www.regulatoryoversight.com/2026/11/49-state-ags-tell-fcc-vet-every-robocall-mitigation-database-filing-before-a-provider-can-carry-calls/) | 2026-07-01, 2026-11 / captured 2026-12-19 | Law-firm summaries |
| G18. Median RFI response is 9.7 days and about 22% of RFIs are never answered | [Bluebeam](https://blog.bluebeam.com/construction-and-the-economy/); [Ingenious.build](https://www.ingenious.build/blog-case-studies) | 2026, 2026-12-13 / captured 2026-12-19 | Vendor blogs citing Navigant |
| G19. Adverse-media and sanctions screening produces heavy false positives; the vendor field is crowded | [Sigma360](https://www.sigma360.com/cost-of-financial-crime-compliance/); [KYC2020](https://www.kyc2020.com/blog/aml-vendor-pricing-comparison-2026/) | 2026 / captured 2026-12-19 | Vendor marketing; no independent figure |
| G20. IEP and 504 paperwork is a leading teacher workload complaint | [Share My Lesson](https://sharemylesson.com/system/files/document/2026-09/ai-in-education-year-ahead.pdf) | 2026-09 / captured 2026-12-19 | Union publication; no dollar figure |
| G21. Aircraft on ground costs $10K–150K/hour (IATA via secondary); expired MEL deferrals cost about $1.2M/year per 40-aircraft fleet (vendor claim) | [Oxmaint MEL guide](https://oxmaint.com/industries/aviation-management/mel-deferred-defect-expiry-tracking-cmms-guide-2026); [OBC One](https://obc-one.com/industries/aog-aircraft-on-ground/) | 2026-07-27 / captured 2026-12-19 | Vendor claims; under vetting (L-report) |
| G22. Detentions rose 70% over five years and cost $80K–150K each (vendor claims); a WMU/MACN study on 2026-12-09 covered inspection dispute costs | [marineinspection.app](https://marineinspection.app/blog/cost-of-psc-detention-software-roi-justification); [ShipUniverse](https://www.shipuniverse.com/news/new-maritime-study-reveals-hidden-costs-and-corruption-risks-in-ship-inspections/) | 2026-08-11, 2026-12-10 / captured 2026-12-19 | Vendor ROI blog and trade press; under vetting (P-report) |
| G23. CMMC 2.0 rule; ITAR USML revisions of 2025-09-15; GSA CUI mandate in January 2026 | [Federal Register CMMC](https://www.federalregister.gov/documents/2024/10/15/2024-22905/cybersecurity-maturity-model-certification-cmmc-program); [GovConFeed](https://govconfeed.com/credits) | 2024-10-15, 2026 / captured 2026-12-19 | Primary rule plus a secondary feed |
| G24. Kev runs in Docker on M1 Linux; local email-triage tools start at about $49 a month | [Classmethod](https://dev.classmethod.jp/en/articles/kev-oss-jev-compatible-docker/); [agnt.gg](https://agnt.gg/articles/agents/best-local-ai-agents) | 2026 / captured 2026-12-19 | Developer blog and listicle |

## Implications

Opinion unless cited.

- **Kev fits documents better than sensors.** The six sensor-verdict ideas failed partly because a text-only model could not see what the incumbents' systems saw. Document workflows remove that handicap.
- **All five vetted picks fail (opinion; vetted 2026-12-20, desk research only).** The same three tests applied:
  - [Customs pre-entry gate (#3)](2026-12-20-vet-customs-pre-entry-gate.md): incumbents already audit entries before filing, the checks are rules or need knowledge Kev lacks, and penalties are rare.
  - [FSMA 204 certificate triage (#2)](2026-12-20-vet-fsma-coa-triage.md): the check is a rule once values are extracted, and TraceGains and Waystation already do it on hosted models. The 2026-10-28 warning letter in G09 was not found.
  - [Aircraft MEL deferral matching (#15)](2026-12-20-vet-aviation-mel-triage.md): Zymbly (YC W26) went live at JetBlue on 2026-12-10, and two of the three decisions are written rules.
  - [Ship inspection readiness (#16)](2026-12-20-vet-maritime-psc-readiness.md): detentions come from equipment that fails on test, not from text logs. Offline PSC checklists already ship, and the "+70%" in G22 is a pandemic-baseline artefact.
  - [SBOM/VEX triage (#6)](../../ai-appsec/reports/2026-12-20-vet-sbom-vex-triage.md): call graphs and shipped agents already decide it, for example Red Hat Exploit Intelligence.
- **Gemini's evidence was weaker than it looked.** Vetting corrected or failed to find several of its key claims (G09, G10, G22), so the unvetted picks should be read with the same caution.
- **If the owner wants document-judgment ideas outside the two spaces, for example #1, #4, #7 or #8,** that needs a `DECISIONS.md` entry widening D-002. This report does not propose one.
- **Before any idea cites Kev accuracy,** settle the coverage conflict between 0.62 [G04] and 0.14 (decision model opportunities report) by reading the model card directly.

## Open questions

- Which coverage figure is right for Kev-4B, and on which benchmark?
- Do buyers in regulated document workflows actually refuse hosted decision APIs that come with HIPAA terms and EU residency, as OpenAI Decisions offers [G01]?
- Which incumbents did Gemini miss in prior-authorisation appeals, FOIA redaction and FDA quality records?
- Are the new hosted and open competitors real and current: Clef-2, pplx-decider, Mica-4B, OpenAI Decisions?
