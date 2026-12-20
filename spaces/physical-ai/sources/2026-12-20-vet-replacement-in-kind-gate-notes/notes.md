# Working notes: vetting the replacement-in-kind (RIK) versus MOC gate

- **Date:** 2026-12-20
- **Report:** [The replacement-in-kind gate has no incumbent, but also no owner of the pain](../../reports/2026-12-20-vet-replacement-in-kind-gate.md)
- **Method:** desk research only. About 30 web searches and 25 page opens. PDFs were downloaded to a scratch directory and read with `pdftotext`. No customer contact.
- **Marking:** *opened* means the page or PDF text was read. *snippet* means only a search-result summary was seen.

## 1. Sources opened

| Source | Date | What it gave |
|---|---|---|
| [29 CFR 1910.119 (Cornell LII)](https://www.law.cornell.edu/cfr/text/29/1910.119) | current text | (b): "Replacement in kind means a replacement which satisfies the design specification." (l)(1): written procedures to manage changes "(except for 'replacements in kind')". (j)(6)(iii): employer shall assure maintenance materials and spare parts are suitable for the process application. |
| [40 CFR 68.75 and 68.3 (govinfo, 2024 edition)](https://www.govinfo.gov/content/pkg/CFR-2024-title40-vol17/xml/CFR-2024-title40-vol17-sec68-75.xml) | 2024-07-01 | Same wording as OSHA. 68.3: "Replacement in kind means a replacement that satisfies the design specifications." Section sits under "Program 3 Prevention Program". |
| [OSHA interpretation letter](https://www.osha.gov/laws-regs/standardinterpretations/2006-07-12-0) | 2006-07-12 | Q3: must the employer keep a file proving a change was RIK? "No — not with respect to 1910.119(l)." OSHA "does not require an 'MOC log.'" MOC records for equipment changes are kept for the life of the process. |
| [OSHA interpretation letter (Chevron)](https://www.osha.gov/laws-regs/standardinterpretations/1996-01-11) | 1996-01-11 | MOC applies when facilities are modified by more than RIK; even minor modifications that do not change process safety information fall under MOC. |
| [OSHA slides, J. Barab, via CSB](https://www.csb.gov/UserFiles/file/Barab%20%28OSHA%29%20PowerPoint.pdf) | 2012-07-20 | Refinery NEP (2007–2011): MOC 92 citations, 9.0%, fifth after mechanical integrity (198, 19.5%), PSI (177), operating procedures (174), PHA (168). (l)(1) "MOC not established/implemented": 39, 3.8%. 11.2 citations and US$76,800 per inspection. Chem NEP: MOC 5.5% of PSM citations; 8.4 citations and US$31,587 per inspection with citations; 891 PSM citations. A refinery NEP inspection took about 1,000 hours. |
| [OSHA CPL 03-00-021](https://www.osha.gov/sites/default/files/enforcement/directives/CPL_03-00-021.pdf) | 2017-01-17 | Current PSM NEP. Inspectors use "dynamic list" questions posted only on OSHA's intranet. Text search found zero uses of "management of change", "replacement in kind" or "work order" in the directive. |
| [CSB Safety Bulletin 2001-04-SB, Management of Change](https://www.csb.gov/assets/1/20/moc082801.pdf) | 2001-08 | Two 1998 cases: Equilon Anacortes (six deaths) and CONDEA Vista (US$13M property damage). Both are operating deviations and a catalyst change, not part replacements. "Not in kind" appears once, in a list of physical alterations that MOC is "sometimes applied to". |
| [CSB Safety Bulletin 2005-04-B, BP Texas City RHU](https://www.csb.gov/assets/1/20/RHUBulletin.pdf) | 2006-10-12 | 2005-07-28 fire, reported US$30M property damage. A contractor switched a carbon steel elbow with a dimensionally identical alloy elbow during a February 2005 exchanger overhaul. CSB's remedy: positive material identification (PMI) testing and configuration control. |
| [The Process Safety Report (Ian Sutton), RIK](https://psmreport.substack.com/p/management-of-change-replacement) | 2024-09-03 | Wrong gasket installed because the wrong part sat in the storeroom bin. Fire, weeks of partial shutdown. No two parts are identical, so a strict reading makes everything not-in-kind. No numbers, no tools. |
| [The Process Safety Report, further thoughts](https://psmreport.substack.com/p/management-of-change-further-thoughts) | 2024-09-04 | Criteria: same specification, same service, same storage and handling, no procedure change. A new vendor with an identical specification "may be" not-in-kind. |
| [Operational Sustainability (OESuite) MOC whitepaper, hosted by Purdue P2SAC](https://engineering.purdue.edu/P2SAC/presentations/documents/4MOCwhitepaper021921Drerup.pdf) | rev. 2021-02-19 | Vendor paper. Benchmarking "include[s] reviewing work orders to audit if required MOCs for changes were completed". Lack of CMMS integration is "a common theme where procurement allows substitutions". Says an eMOC tool should handle both RIK and not-in-kind and link MOCs to work orders. |
| [Kissflow, MOC in oil and gas](https://kissflow.com/solutions/energy/management-of-change-oil-and-gas/) | updated 2026-12-12 | Vendor marketing. Field staff "often default to RIK because it is faster". Claims "some operators" cut misclassification 60% with a five-question checklist in the work-order system (unsourced). Digital MOC forms use decision trees for the RIK call. Refineries process "hundreds" of MOCs a year. |
| [iFactory, AI for MOC risk assessment](https://ifactoryapp.com/industries/oil-and-gas/ai-management-of-change-moc-risk-assessment-oil-gas) | 2026-08-18 | Vendor marketing, illustrative scenario, no named customer. Reads each *submitted* MOC proposal against PSI and P&IDs. Lists "Misclassified 'Replacement in Kind'" as a risk and shows a spec-sheet comparison on a submitted record. Does not claim to read work orders. |
| [Sphera AI launch (IT Brief UK)](https://itbrief.co.uk/story/sphera-launches-ai-tools-after-survey-flags-safety-delays) | 2026-11-04 | Sphera AI Dynamic Risk Management; Sphera AI Agent for MRO Data Governance (maintenance data quality for mechanical integrity). No mention of MOC or work-order screening. |
| [Verdantix Green Quadrant press release, PSM software](https://www.verdantix.com/expertise/press/new-verdantix-benchmark-shows-ai-and-unified-platforms-advancing-the-shift-to-proactive-process-safety-management) | 2026-06-25 | PSM software market US$1.45B (2024) to US$3.07B (2030), forecast. Leaders: Benchmark Gensuite, Cority, Ideagen, Intelex, Sphera, VelocityEHS, Wolters Kluwer Enablon. AI goes into incidents, risk assessment and corrective actions. MOC named only as a silo to integrate. |
| [Verdantis MRO360 case study](https://www.verdantis.com/?p=45128) | undated, about 2026-08 | Matches the same part under different codes across sites and surfaces equivalents and OEM successors; humans approve. No PSM or substitution-failure claim on the page (the search snippet overstated it). |
| [IBM ideas portal, like-for-like item replacement](https://ibm-ai-apps.ideas.ibm.com/attachments/7338564522957161476/token/d216f305d88426880ef5fdf79e828ebbb4da059cefcd5b0c9eac54e486339fd4) | undated | Feature request from life sciences. Out-of-box Maximo "provides limited functionality" for like-for-like via the Alternate Items table in Item Master. Asks for assessments and approvals on work orders. |
| [BPD Zenith MaxTECH, Maximo MOC best practices](https://www.bpdzenith.com/hubfs/Bpd_Zenith_October2022/pdf/MaxTECH-Maximo-Management-of-Change-MOC-Implementation-Best-Practices-and-Recommendations.pdf?hsLang=en) | about 2022-10 (from URL path) | Maximo MOC and work orders share one status list; MOC workflows can create work orders. No screening step from work order to MOC. |
| [Vinkey, RIK vs MOC](https://vinkey-website.pages.dev/en/knowledge/change/replacement-in-kind-vs-management-of-change) | 2026-04-15 | Describes the judgement; offers no screening, checklist or AI. |
| [Frontline Data Solutions, RIK form](https://www.fldata.com/replacement-in-kind-form/) | undated, © 2026 | Free Word template: evaluation, MOC requirements, conclusion, approvals. Vendor sells Frontline MOC. |
| [EPA proposed rule, 91 FR (2026-03633)](https://www.govinfo.gov/content/pkg/FR-2026-02-24/pdf/2026-03633.pdf) | 2026-02-24 | 11,510 registered RMP facilities in 2023 (12,396 in 2014). Program 2 "does not require" MOC; Program 3 is "fundamentally identical" to OSHA PSM. 662 facilities counted as subject to the 2024 STAA provisions. 43 refineries with HF alkylation. Proposal rolls back 2024 additions; 68.75 itself is not amended. Comments closed 2026-04-10. |

## 2. Snippet-only sources (not opened or blocked)

- [AIChE CEP, "Management of change reviews for small modifications"](https://www.aiche.org/resources/publications/cep/2022/december/management-change-reviews-small-modifications), 2022-12. HTTP 403. Snippet: the RIK call "may require input from a discipline specialist"; a transmitter swap stopped being in-kind because its pressure rating changed; recommends a signed screening form.
- [AIChE 2009, paper 78q "When Is a RIK Not a RIK?"](https://aiche.org/conferences/aiche-spring-meeting-and-global-congress-on-process-safety/2009/proceeding/paper/78q-when-rik-not-rik). Abstract paywalled. Snippet: control-valve actuator change classed as RIK.
- [ABS Group root cause map, node 99 "Change identification issue"](https://www.abs-group.com/RCA-Handbook-Resources/Root-Cause-Map/1/2/7/94/98/99/). Page opened but showed only navigation. Snippet: a site defined RIK as "similar or better", so a "superior" gasket skipped review.
- [AXA XL PRC guideline on RIK](https://qac-cms.axaxl.com/-/media/axaxl/files/pdfs/prc-guidelines/prc-1/prc1021replacementinkindv1.pdf). Download returned HTML. Snippet: rising-stem valve example.
- [Wolters Kluwer, "AI in PSM"](https://www.wolterskluwer.com/en/expert-insights/ai-in-psm-lets-organizations-dig-deeper-into-hazards-and-risks), 2026-07-07. HTTP 403.
- [SAP Management of Change product page](https://www.sap.com/products/scm/management-of-change-moc.html). HTTP 403. Snippet: checklists and rules, automated identification of approvers; on-premise within S/4HANA.
- [EIA Refinery Capacity Report](https://www.eia.gov/petroleum/refinerycapacity/), released 2026-06-26. Snippet: 130 operable US refineries on 2026-01-01.
- [OSHA PSM information collection, 2016](https://omb.report/icr/200911-1218-005). Snippet: 11,114 respondents.
- [Kenexis MOC licence](https://store.kenexis.com/products/kenexis%c2%ae-moc-software-12-month-license.oembed). Snippet: US$5,000 a year per concurrent user, one database per site.
- [Spencer Fane on the RMP proposal](https://www.spencerfane.com/?p=42828), 2026-08-07. Snippet: final rule expected late 2026.
- [IChemE Flixborough summary](https://www.icheme.org/media/14091/flixborough-incident-summary-01-jun-74.pdf). Snippet: 28 deaths; temporary bypass designed without reference to standards.
- [OSHA 3918, refinery PSM lessons](https://www.osha.gov/Publications/OSHA3918.pdf), 2017. Download returned HTML. Snippet: MOC is one of five most-cited areas.

## 3. Searches that returned nothing useful

- AI or LLM product that classifies work orders as RIK or change: three phrasings, no product.
- CSB final report using "replacement in kind" as a finding: two phrasings, none surfaced. The csb.gov site search was not run by hand.
- Sphera, Enablon, Intelex, Cority, VelocityEHS, Hexagon j5, AVEVA, Cognite, Aspen: no RIK or work-order screening feature surfaced in four searches. Absence in search is weak evidence; vendor release notes were not read.
- SAP PM or Maximo standard "MOC required" field on work orders: not found.
- OSHA citations of 1910.119(l) in 2025–2026 with penalty amounts: not found.
- EPA final "Common Sense Approach" rule: not found as of 2026-12-20; EPA's page still shows a proposal (snippet).
- Program 3 facility count by sector: not found.
- Sales cycle and budget owner for PSM software at a plant: not found.

## 4. Candidate incidents named in the brief

| Incident | Status in this session | Note |
|---|---|---|
| BP Texas City RHU, 2005 | Opened | Closest real case. Physical mix-up of look-alike elbows. Not visible in work-order text. |
| Storeroom gasket (Sutton) | Opened | Wrong part in the right bin. Not visible in work-order text. |
| Flixborough, 1974 | Snippet | Temporary modification, not a part replacement. Fits the "temporary repair" leg of the idea. |
| Philadelphia Energy Solutions 2019, Husky Superior 2018, Williams Geismar 2013 | Not opened | Analyst recollection (unverified, opinion): none turned on a replacement being labelled in-kind. Treat as unknown. |

## 5. Reasoning notes (opinion)

- The legal test is a comparison against the design specification. Where the specification is structured data, the comparison is a rule. Where it is not, the model lacks the one input the test needs.
- The two opened incident accounts are failures of physical material control. The applicable clause is (j)(6)(iii) and the remedy is PMI, not a text gate.
- The 2006 letter means a signed RIK record satisfies no OSHA requirement. It would be voluntary evidence.
- Refinery NEP totals imply about 1,015 PSM citations (198 ÷ 19.5%). MOC is under a tenth.
- The gate's direct output is more MOCs. No source shows a buyer asking for that.
- Scope: this is text classification over maintenance records. It has no perception and no physical action, so it is outside D-003 as written. The hunter also tagged it `outside`.
