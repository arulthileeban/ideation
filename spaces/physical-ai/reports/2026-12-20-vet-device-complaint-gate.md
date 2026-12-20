# The device service-record-to-complaint gate does not survive as proposed: the pain is real and FDA keeps citing it, but QMS vendors and integrators already sell the same decision

- **Space:** Physical AI (scope fit assessed in section 8; it does not fit)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: do not add as proposed (opinion).** The problem and the buyer hold up. The gap does not: at least four vendors already market the complaint-or-not and reportability decision.
- **The pain is documented.**
  - Complaint files were alleged in 25 of 59 device warning letters in 2025, and reporting failures in 23 [E07].
  - Letters name the exact failure: service reports "were not processed as complaints" [E10], and 13 of 15 "inquiries" were really complaints [E12].
- **Incumbents already make the decision.**
  - ComplianceQuest has marketed "Intelligent triage to automate Cases to Complaints" and "Automated determination of health authority reportability" since at least July 2024 [E15].
  - Honeywell TrackWise AI, Tata Elxsi ComplaintIQ and Tech Mahindra with 3Analytics claim the same ground [E16–E18].
- **The hunters' "no packaged product" claim is corrected.** What stays unverified is narrower: whether any of these reads field-service work orders, and how many makers have switched it on [E15, E16].
- **The idea is outside D-002 and D-003.** It reads text and perceives nothing physical. Adding it in any form needs a scope entry in `DECISIONS.md`.

## Question

Does a cheap, typed, per-record decision model have a buyer and a gap against incumbents? The model would read every service, repair, call-centre and field report a device maker receives and decide: complaint, possible reportable event, or abstain. Does the idea fit the repo's active scope?

- The idea is item 4 in the [hunter notes](../sources/2026-12-20-decision-hunt-notes/round-1-failed-automation.md).
- Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-device-complaint-gate-notes/notes.md).
- Model accuracy is out of scope by instruction.
- No buyers were interviewed, no vendor demo was taken and no model was run.

## Findings

### 1. The rule: the duty survives QMSR, but the explicit sentence moved into the ISO standard

- **Old rule (to 2026-02-01).**
  - 21 CFR 820.198 required complaint files, and an evaluation of each complaint for reportability under part 803.
  - 21 CFR 820.200(c) said a service report that represents a reportable event is automatically a complaint. FDA quoted this in a 2025 letter [E10].
  - FDA's inspection guide says "every service report is not necessarily a complaint", and tells investigators to check service records for reportable events (search snippet) [E03].
- **QMSR (from 2026-02-02).**
  - Part 820 now incorporates ISO 13485:2016. Complaint handling sits in clause 8.2.2 and servicing in clause 7.5.4 [E01].
  - 21 CFR 820.35(a) adds FDA's own complaint-record fields. 820.35(b) adds servicing-record fields: device, identifier, date, servicer, service performed, and test data [E01].
  - The "automatically consider the report a complaint" sentence is not in 820.35 [E01].
  - Clause 7.5.4 carries the duty instead. It requires the maker to analyse servicing records to decide whether the information is to be handled as a complaint. I could not open the standard; this rests on my recollection and one secondary paraphrase [E02].
- **Must every service record be screened?** In effect, yes (opinion). Under the old rule the trigger was a service report that represents a reportable event, and a firm cannot know that without reading the report. Under clause 7.5.4 the analysis duty covers servicing records in general [E02, E03].
- **Part 803.** Makers report deaths, serious injuries and certain malfunctions within 30 calendar days of becoming aware, and must keep written reporting procedures. Sections 803.50, 803.17 and 803.3 are the ones FDA cites [E04]. I did not open part 803 today.
- **Enforcement lag.** Letters issued in 2026 still cite 820.198, because the inspections predate QMSR [E12, E13]. No letter citing clause 7.5.4 for unscreened service records was found.
- **Third parties.** FDA declined to bring third-party servicers under QMSR [E05]. Their records create no direct duty for them, and reach the maker only by contract.

### 2. Enforcement: frequent, specific, and occasionally severe

| Measure | Figure | Source |
|---|---|---|
| Device warning letters, 2025 against 2024 | 59 against 45 | E07 |
| 2025 letters alleging complaint-file violations | 25 | E07 |
| 2025 letters alleging reporting (MDR) violations | 23 | E07 |
| Rank of complaint handling in the first ~100 QMSR inspections | Third | E08 |
| Share of FY2021–FY2025 device 483 citations in the post-market loop | About 36% of 10,181 | E09 |
| FY2025 483 observations for 820.198(a) | 211, 243 or 286, depending on the secondary source | E06 |

- FDA's own FY2025 spreadsheet was not opened. The three secondary counts disagree, so treat the row as "roughly 200 to 300" [E06].
- **Letters that match the idea's failure mode:**

| Firm and date | What FDA found | Source |
|---|---|---|
| Uscom Kft, 2025-07-30 | Three service reports for repaired spirometers "were not processed as complaints". No complaint record for 19 returned devices that FDA says were reportable | E10 |
| Avertix Medical, 2025-09-03 | "Issues" and nonconforming-product reports "were not evaluated for MDR reportability ... since they were not considered complaints" | E11 |
| 3B Medical, 2026-05-20 | "Thirteen (13) out of fifteen (15) inquiries reviewed met the definition of a complaint." No report filed for three complaints describing choking or breathlessness | E12 |
| Olympus Medical Systems, 2026-10-07 | A field engineer's event log after a death "was not reviewed". Two reports filed four and eight months late | E13 |

- **These are mostly small and mid-size firms.** Uscom, Avertix and 3B are not makers with 10^5 service records a year. Olympus is large, but its letter is about investigation and lateness, not about complaints hidden in service records [E10–E13].
- **Consequences.**
  - Standard letter threats: seizure, injunction, civil money penalties, withheld approvals and export certificates; refusal of admission for foreign sites [E10, E13].
  - Magellan Diagnostics pleaded guilty in 2024 and paid about US$42 million; the charge included failing to file a timely malfunction report (search snippet) [E14].
  - Philips Respironics entered a consent decree in 2024 after its sleep-device recall. Reporting says the firm held thousands of complaints for years (search snippet) [E14].
  - FDA asked Meridian Bioscience for annual expert-audit certifications reviewed by its CEO [E07].

### 3. Incumbents: the decision is already on sale

| Vendor | What it claims, in its own words | Reads service records? | Source |
|---|---|---|---|
| ComplianceQuest (QMS on Salesforce) | "Intelligent triage to automate Cases to Complaints"; "Automated determination of health authority reportability" | Service Cloud cases, yes. Field-service work orders not confirmed | E15 |
| Honeywell TrackWise AI | "Automatically categorize incoming complaints and prioritize cases based on potential risk, severity, and reportability" | Not mentioned | E16 |
| Tata Elxsi ComplaintIQ | "Automated MDR flagging"; real-time classification; field-service capture; connects to Salesforce, ServiceNow, TrackWise and Veeva | Yes, by its own claim | E17 |
| Tech Mahindra with 3Analytics (2026-12-10) | Agents "separate complaints from other reports" and apply procedures to reporting decisions. Sold as professional services | Email, CRM and portals | E18 |
| Veeva Product Surveillance | "Global Reportability Decision Tree"; automated FDA submission; AI agents in general terms. A demo titled "AI-Enabled Complaint Intake, Triage, and Disposition" exists | Not stated | E19 |
| IQVIA SmartSolve (formerly Pilgrim) | Reportability decision trees; white paper says AI can map "technical service reports" to complaint categories | Described as capability, not as a shipped feature | E20 |
| Smarteeva (on Salesforce) | Fine-tuned LLM and retrieval; extraction, similar records, populating reports | Not mentioned | E21 |
| MakerChecker (open source) | Complaint triage agent with an "append-only, hash-chained ledger"; reportability stays a human gate | Not mentioned | E22 |
| USDM (custom build, 2024) | Model mirrors the client's decision tree: potential complaint, patient impact, reportability. Fed from service systems and third-party partners into TrackWise. Manual effort cut 75% | Yes | E23 |
| Flinn, Ketryx | "AI-Driven Complaint Data Handling"; "complaint intake" automation (search snippets) | Unknown | E24 |

- **Nothing found** for MasterControl, Greenlight Guru, ETQ, Qualio, Arena, ArisGlobal, Complion or any Y Combinator company. That is one search each, not proof of absence.
- **Medtronic.** The published pilot used generative AI and rules for "data entry, summarization, and process recommendations". The page does not say the tool makes the complaint or reportability call [E25].
- **What is left for an entrant (opinion).**
  - Not the decision itself; four vendors claim it.
  - Not the signed record; MakerChecker and every validated QMS already keep an audit trail [E17, E22].
  - Possibly the upstream corpus: free-text work orders in field-service systems that never become a case. Only USDM and Tata Elxsi clearly claim it [E17, E23].
  - Possibly a look-back: re-reading years of closed service records after a 483. The USDM case began exactly that way [E23].
- **All vendor rows are marketing claims.** No demo or customer confirmed that any of them works, or is deployed widely.

### 4. Is the decision really a rule?

- **Reportability is mostly a rule.** Every vendor ships a decision tree for it [E15, E19, E20]. The USDM model "mirrors" the client's tree [E23].
- **Complaint-or-not is a judgement over free text.** FDA's examples turn on reading a narrative: a pulsating pressure report filed as an "inquiry", a flow-tube replacement filed as a repair [E10, E12].
- **The risk is one-sided (opinion).** A missed complaint is the violation; a false alarm only costs review time. A model that clears records without a human needs a validated miss rate, and the buyer carries that validation under the quality-system rule.

### 5. Buyer

- **Who signs (opinion).** The head of post-market quality or complaint handling, with regulatory affairs and quality IT. No source names the signer.
- **How many.**
  - 3,028 manufacturers filed at least one initial report between September 2019 and December 2022 (search snippet) [E26]. That is the ceiling of firms with any reportable volume.
  - **Estimate (mine, unsourced):** 100 to 300 makers worldwide run their own field-service fleets on capital equipment and receive enough service records to need a machine screen.
- **Budget and labour cost.** Not found. The only figures are vendor claims: 40% lower operating cost from offshoring, and 75% or 80% less manual effort from AI [E17, E23, E27].
- **Purchase path.** Makers already buy this work three ways: a QMS module, an integrator project, or an outsourced complaint-handling centre [E18, E23, E27]. A fourth, standalone vendor has to displace one of them.

### 6. Inputs

- **Maker-serviced devices.** Records sit in the maker's own field-service, CRM and call-centre systems. Access is the maker's to give [E23].
- **Third-party and hospital servicing.** Between 16,520 and 20,830 firms service devices in the US (search snippet), and FDA keeps them outside the quality-system rule [E05, E28]. Their records are out of reach unless the maker has a contract. The USDM client did pull "third-party partners" data [E23].
- **Fragmentation.** BCG found complaint data in "ten or more disparate legacy systems" at most of the 16 largest firms [E29]. Integration, not the model, is the work (opinion).

### 7. Labels

- **They exist.** Every service record already carries the maker's complaint decision, and every complaint carries a reportability decision that the rule requires the firm to keep [E01].
- **They are biased where it matters (opinion).** The records a firm wrongly left as "not a complaint" are labelled negative. FDA found 13 of 15 sampled "inquiries" mislabelled at one firm [E12]. A model trained on those labels learns the firm's blind spot.
- **Public labels are partial.** 3Analytics says it pre-trains on FDA's public report database (search snippet) [E18]. That database holds only reported events, so it has no examples of "not a complaint".

### 8. Scope fit

- D-002 keeps two spaces active: AI-based security for applications, and Physical AI. D-003 widens Physical AI to gadgets that "perceive and interpret the physical world" [E30].
- This idea is a text classifier inside a quality system. It senses nothing and acts on nothing physical. The buyer makes physical devices, but that is not the test in D-003.
- **It does not fit either active space.** Pursuing it needs a new scope entry in [DECISIONS.md](../../../DECISIONS.md). That call is the user's.

### 9. Scorecard

Per [FRAMEWORK.md](../../../FRAMEWORK.md): `U` is unknown; scores are not summed.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 4 — repeated, cited by FDA every year, with named failures. Cost of the manual workaround is documented only by vendors | E06–E14 | Medium: primary letters and one law-firm tally; no buyer account |
| Buyer and budget | 3 — clear function and three existing purchase paths; budget size and signer not found | E18, E23, E26, E27 | Low: buyer count is my estimate |
| Product advantage | 2 — four vendors claim the same decision; the residual gap is narrow and unverified | E15–E23 | Medium: claims read on vendor pages, none seen working |
| Acquisition and distribution | 2 — accounts are held by QMS vendors and integrators; no channel found for a standalone gate | E15–E18, E23 | Low: inferred from who sells today |
| Economics | U — no price, cost or willingness-to-pay evidence | — | — |
| Feasibility and delivery | 2 — needs integration into fragmented service and quality systems, plus validation by the buyer; third-party records are out of reach | E05, E23, E29 | Low: no technical test |
| Repeat demand and expansion | U — a continuous record flow suggests recurring use, but no renewal evidence exists | — | — |
| Founder advantage | U | — | — |

### 10. Critical risk

**The system of record already makes the call.** ComplianceQuest, TrackWise and the integrators put the classifier inside the validated quality system the buyer already owns [E15–E18]. A standalone gate must be validated and integrated separately, and then feed that same system.

### 11. Next test

- **Step 1, desk, about one week.** Take demos of ComplianceQuest and TrackWise AI. Ask one question: does the triage read free-text field-service work orders that nobody opened as a case?
- **Step 2, ten calls** with post-market quality leads at makers that run field-service fleets.
- **Pass:** neither demo covers unopened work orders, **and** at least 4 of 10 leads say service records are screened only by a technician flag or keywords with no vendor AI planned within 12 months, **and** at least 2 offer a de-identified sample with past decisions.
- **Kill:** either demo covers work orders, **or** 6 or more of 10 leads already use or have scheduled vendor or integrator AI triage, **or** no lead will share records.

### 12. Recommendation (opinion)

- **Do not add as proposed.** It repeats the pattern of earlier failed ideas: an incumbent product already makes the decision.
- **If the user wants to keep it alive, reshape it exactly this way:** a one-off look-back audit of closed service records for makers that have just received a 483 or warning letter on complaint handling, sold through remediation consultancies. The public warning-letter list is the lead list. This is closer to a service than a product, and the USDM case shows integrators already do it [E23].
- **Either form needs a scope decision first.** I am not proposing a `DECISIONS.md` entry; the idea does not clear the bar to justify widening scope.

### 13. Check of the hunters' claims

| Claim | Result | Basis |
|---|---|---|
| A technician checkbox and keyword rules decide what becomes a complaint | **Unverifiable.** Consistent with a long-standing manual flag in Oracle's service software (search snippet) and with FDA's letters, but no source describes current practice at large makers | E12, E31 |
| FDA keeps citing complaint-handling and MDR failures | **Confirmed** | E06–E13 |
| The rule has required it since 1996 | **Confirmed, with a correction.** The explicit service-report sentence left the CFR in February 2026; the duty now rests on ISO 13485 clause 7.5.4 | E01, E02 |
| Medtronic built its own tool in-house | **Corrected.** A pilot with FDA from September 2023 for data entry, summaries and recommendations. Not shown to make the complaint decision | E25 |
| USDM and TCS sell services, not a packaged product | **Confirmed for USDM.** TCS page not opened | E23 |
| No packaged product for the service-record gate | **Corrected.** ComplianceQuest and Tata Elxsi market it as product; TrackWise AI markets complaint triage | E15–E17 |
| QMS vendors may be one feature away | **Corrected.** Several are already there | E15, E16, E19 |
| Avertix letter (September 2025) cites 820.198 | **Confirmed** | E11 |
| 10^5–10^6 service records a year at large makers | **Unverifiable.** No volume figure found | — |

## Evidence

All sources checked 2026-12-20. "Snippet" means the page was not opened and the claim rests on a search-result summary.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| E01. QMSR incorporates ISO 13485; 820.35(a) adds complaint-record fields and 820.35(b) lists servicing-record fields; no "automatically a complaint" sentence | [21 CFR 820.35, Cornell LII](https://www.law.cornell.edu/cfr/text/21/820.35); [Federal Register final rule](https://www.govinfo.gov/content/pkg/FR-2024-02-02/html/2024-01709.htm) | Rule published 2024-02-02, effective 2026-02-02 / 2026-12-20 | Primary. LII read through a summariser; rule text read directly. eCFR itself refused the fetch |
| E02. ISO 13485 clause 7.5.4 requires servicing records to be analysed to decide whether to handle them as complaints | [Advisera article](https://advisera.com/13485academy/wp-json/wp/v2/posts/10111) | Undated / 2026-12-20 | Snippet, secondary paraphrase. The standard is paywalled and was not opened; wording is the reviewer's recollection |
| E03. FDA inspection guide: not every service report is a complaint; check service records for reportable events | [FDA inspection guide](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/inspection-guides/page-6) | Old guidance, date not seen / 2026-12-20 | Snippet. Written for the pre-2026 rule |
| E04. Part 803 sections cited by FDA: 803.50 (30-day reports), 803.17 (procedures), 803.3 (definitions) | [21 CFR part 803](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-803), as cited in E11 and E13 | Current / 2026-12-20 | Primary text not opened (fetch refused); section roles taken from the warning letters |
| E05. FDA declined to bring third-party servicers and refurbishers under QMSR | [Federal Register final rule](https://www.govinfo.gov/content/pkg/FR-2024-02-02/html/2024-01709.htm) | 2024-02-02 / 2026-12-20 | Primary, read directly |
| E06. FY2025 device 483 observations for 820.198(a): 211 (7.9%); 803.17: 63. Other tallies give 243 or 286 for complaint handling | [GMP Insiders](https://gmpinsiders.com/fy-2025-fda-inspection-observations/); [Pure Global](https://www.pureglobal.com/blog-posts/fda-21-cfr-part-820-to-iso-13485-qmsr-crosswalk-guide) | 2026 / 2026-12-20 | Secondary and conflicting. GMP Insiders is a snippet; Pure Global opened. FDA's spreadsheet not opened |
| E07. 59 device warning letters in 2025 against 45 in 2024; complaint files in 25, reporting in 23; Meridian certification request | [Covington annual summary](https://www.cov.com/-/media/files/corporate/publications/2026/02/quarterly-medical-device-warning-letters-update-october--december-2025-and-2025-annual-summary.pdf) | 2026-02-19 / 2026-12-20 | Law-firm tally of public letters; PDF text read |
| E08. Complaint handling ranked third among observations in about 100 QMSR inspections, February to mid-April 2026 | [RAPS](https://www.raps.org/resource/fda-official-details-top-observations-from-qmsr-inspections.html) | 2026-05 / 2026-12-20 | Trade press report of an FDA official's talk; no counts |
| E09. 10,181 device 483 citations in FY2021–FY2025; about 36% in the post-market loop | [Greenlight Guru blog](https://www.greenlight.guru/blog/fda-483-data-post-market-handoff) | Updated 2026-12-18 / 2026-12-20 | Vendor analysis of FDA data; grouping is the vendor's |
| E10. Uscom: service reports "were not processed as complaints"; 19 returned devices with no complaint record; penalties threatened | [FDA warning letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/uscom-kft-708491-07302025) | 2025-07-30 / 2026-12-20 | Primary. Small foreign maker |
| E11. Avertix: issues and nonconformance reports not evaluated for reportability "since they were not considered complaints" | [FDA warning letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/avertix-medical-inc-711080-09032025) | 2025-09-03 / 2026-12-20 | Primary. Not about service records |
| E12. 3B Medical: 13 of 15 inquiries met the complaint definition; three complaints with no report; cites 820.198 | [FDA warning letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/3b-medical-inc-dba-reach-health-inc-725108-05202026) | 2026-05-20 / 2026-12-20 | Primary. Call and support records, not field service |
| E13. Olympus: field engineer's event log not reviewed; two late reports; refusal of admission threatened | [FDA warning letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/olympus-medical-systems-corporation-729208-10072026) | 2026-10-07 / 2026-12-20 | Primary. Does not allege complaints hidden in service records |
| E14. Magellan plea and payments (2024); Philips Respironics consent decree (2024) and withheld foam complaints | [Ropes & Gray](https://www.ropesgray.com/en/insights/alerts/2024/06/medical-device-enforcement-update-two-recent-settlements-pack-a-punch); [FDA](https://www.fda.gov/news-events/press-announcements/federal-court-enters-consent-decree-against-philips-respironics-following-recall-certain-sleep); [ProPublica](https://www.propublica.org/article/after-recall-philips-must-launch-new-safeguards-in-doj-agreement) | 2024 / 2026-12-20 | Snippets. Neither case turned on service-record screening |
| E15. ComplianceQuest: case-to-complaint triage and automated reportability determination | [ComplianceQuest deck, Quality Digest](https://www.qualitydigest.com/static/magazine/pdfs/ComplianceQuest-7-31-24.pdf) | 2024-07-31 / 2026-12-20 | Vendor slides, PDF text read. Vendor site refused the fetch; deployment not verified |
| E16. TrackWise AI: AI-assisted complaint triage by risk, severity and reportability | [Honeywell TrackWise page](https://www.honeywell.com/us/en/process-automation-technology/solutions/trackwise/complaint-management-software) | Undated / 2026-12-20 | Vendor marketing, opened. No service-record claim |
| E17. Tata Elxsi ComplaintIQ: automated reportability flagging, field-service capture, audit trails, integrations; 80% less manual effort | [Tata Elxsi](https://www.tataelxsi.com/platforms/complaintiq-ai-complaint-management-platform) | © 2026 / 2026-12-20 | Vendor marketing, opened. No named customer |
| E18. Tech Mahindra with 3Analytics: agents separate complaints from other reports; sold as services. 3Analytics pre-trains on FDA's public database | [Unite.AI](https://www.unite.ai/tech-mahindra-brings-agentic-ai-to-medical-device-safety-monitoring/); [AssurX](https://www.assurx.com/overcoming-the-challenges-of-medical-device-complaint-handling-with-ai-how-3analytics-leads-the-way/) | 2026-12-10; 2024-12-18 / 2026-12-20 | Trade press, opened; AssurX is a snippet. No customer results |
| E19. Veeva Product Surveillance: reportability decision tree, automated submission; AI complaint-intake demo exists | [Veeva features brief](https://www.veeva.com/medtech/wp-content/uploads/2026/01/MedTech_Veeva-Product-Surveillance_Features-Briefs-1.pdf); [Veeva demo centre](https://www.veeva.com/products/demo-center/?area=ai) | 2026-01 / 2026-12-20 | Vendor brief, PDF text read. Demo known by title only (snippet) |
| E20. IQVIA: AI can map technical service reports to complaint categories; SmartSolve reportability trees | [IQVIA white paper](https://www.iqvia.com/-/media/iqvia/pdfs/library/white-papers/2026/redefining-post-market-surveillance.pdf) | 2026 / 2026-12-20 | Vendor white paper, PDF text read. Capability language, not a release note. Pilgrim origin is reviewer knowledge |
| E21. SmarteevaAI: fine-tuned LLM and retrieval on Salesforce for complaints and reports | [Press release copy](https://rcnamericaca.blogspot.com/2025/03/introducing-smarteevaai-platform.html?m=0) | 2025-03-14 / 2026-12-20 | Press release on a third-party blog, opened |
| E22. MakerChecker: complaint triage agent with hash-chained ledger and human reportability gate | [MakerChecker](https://www.makerchecker.ai/insights/medical-device-complaint-handling-ai-agents/) | 2026-06-13 / 2026-12-20 | Vendor article, opened. Stage unknown |
| E23. USDM: custom model sorts service records into potential complaints, patient impact and reportability; 75% less manual effort; fed TrackWise | [USDM case study](https://www.usdm.com/resources/case-studies/complaint-processing-enhanced-by-ai-in-medical-device-manufacturing) | 2024-02-08 / 2026-12-20 | Vendor case study, opened. Client unnamed |
| E24. Flinn and Ketryx list complaint handling or intake automation | [tech.eu on Flinn](https://tech.eu/2026/02/19/flinn-secures-20m-to-develop-ai-tools-for-product-lifecycle-management-in-medtech-and-pharma/); [MedTech Dive on Ketryx](https://www.medtechdive.com/news/ai-ketryx-raises-39m-funding/759375/) | 2026-02; 2025-09 / 2026-12-20 | Snippets; product pages not opened |
| E25. Medtronic pilot with FDA from September 2023: generative AI and rules for data entry, summaries and recommendations | [MDIC case study](https://mdic.org/resources/case-study-advanced-complaint-handling-automation-at-medtronic/) | 2026-02-10 / 2026-12-20 | Consortium page, opened. No metrics |
| E26. 3,028 manufacturers filed about 4.4 million initial reports, September 2019 to December 2022; FDA receives over two million reports a year | [RAPS on the BMJ study](https://www.raps.org/resource/study-nearly-one-third-of-device-adverse-event-rep.html); [FDA report data files](https://www.fda.gov/medical-devices/medical-device-reporting-mdr-how-report-medical-device-problems/mdr-data-files) | 2025 / 2026-12-20 | Snippets |
| E27. Wipro: 40% lower complaint-handling operating cost for a large class III maker | [Wipro case study](https://wipro.com/business-process/end-to-end-multilingual-complaint-handling-and-regulatory-reporting-for-a-large-class-III-medical-device-manufacturer-for-its-global-supply) | Undated / 2026-12-20 | Snippet, vendor claim |
| E28. Between 16,520 and 20,830 firms service medical devices in the US | [FDA servicing report](https://www.fda.gov/media/113431/download) | 2018-05 / 2026-12-20 | Snippet. Eight years old |
| E29. Complaint data sat in ten or more legacy systems at most of the 16 largest firms; automation gains of 15–30% | [BCG](https://www.bcg.com/publications/2023/managing-complaints-in-healthcare) | 2023 / 2026-12-20 | Consultancy article, opened. Covers drugs and devices together |
| E30. Active scope: AI AppSec and Physical AI; Physical AI covers things that perceive and interpret the physical world | [DECISIONS.md](../../../DECISIONS.md) (D-002, D-003) | 2026-12-16 / 2026-12-20 | Repo record |
| E31. Oracle service software lets a user mark a service request as a potential adverse event or complaint | [Oracle Siebel documentation](https://docs.oracle.com/cd/F14158_13/books/LSSIA/capturing-adverse-events-and-complaints.html) | Undated / 2026-12-20 | Snippet. Shows the manual flag exists, not how widely it is used |

## Implications

- The idea joins the earlier failures on the same ground: an incumbent product already makes the decision.
- The hunt's "incumbent risk medium" for this item should read "high".
- The only untested residue is unopened field-service work orders, and the look-back after an inspection. Both are narrow, and both sit outside the active scope.
- If the user wants one cheap check before dropping it, the two vendor demos in section 11 settle most of the question.

## Open questions

- Does any incumbent read field-service work orders that never became a case?
- How many device makers have actually switched on vendor AI triage, as opposed to seeing it in a deck?
- What do large makers spend on complaint handling, and what share of service records become complaints?
- Will FDA cite ISO 13485 clause 7.5.4 for unscreened service records once QMSR-era letters appear?
- Will a maker accept a model that clears records with no human, or only one that escalates?
