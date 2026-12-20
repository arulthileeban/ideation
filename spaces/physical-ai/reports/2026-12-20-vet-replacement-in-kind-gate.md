# The replacement-in-kind gate has no incumbent, but nobody owns the pain: the worst documented misses are physical mix-ups a text model cannot see, and OSHA asks for no record of the call

- **Space:** physical-ai (scope fit assessed: outside D-003 as written)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

**Desk research only; no customer contact. Scores, estimates and the recommendation are opinion and are labelled. Add, reshape and reject calls belong to the repo owner. Working notes: [notes](../sources/2026-12-20-vet-replacement-in-kind-gate-notes/notes.md). Hunter's entry: [round 1, failed automation](../sources/2026-12-20-decision-hunt-notes/round-1-failed-automation.md).**

## Summary

- **Verdict (opinion): do not add as pitched.** The gap is real and no product fills it, but the evidence for a paying buyer is thin and two structural problems stand against it.
- **The incumbent check holds.** No MOC, CMMS or start-up product was found that reads work orders and decides in-kind versus change [W14–W20]. Existing tools offer forms and decision trees that a person fills in [W15, W16].
- **The worst misses are not in the text.** The clearest incident, a US$30M refinery fire, came from two look-alike elbows swapped during reassembly [W09]. The practitioner case was a wrong gasket in the right storeroom bin [W10]. Neither would appear in a work order.
- **No rule asks for the record.** OSHA says an employer need not keep a file showing a change was in kind, and need not keep an MOC log [W03]. MOC is the fifth most-cited PSM element, at 9.0% of refinery programme citations [W05].
- **Largest unknown:** whether any process-safety manager has an audit finding or incident traced to a mislabelled work order, and would pay to find more. Eight calls would settle it.

## Question

Does a per-item decision model that labels each work order, part substitution, requisition and temporary repair as replacement in kind, change needing MOC, or abstain, hold up against the rule text, enforcement record, incident record, incumbents and buying process at PSM/RMP-covered plants?

## Findings

### 1. What the rule requires

- **The exemption.** OSHA requires written procedures to manage changes to process chemicals, technology, equipment and procedures, "except for 'replacements in kind'" [W01]. EPA's wording is the same [W02].
- **The test.** A replacement in kind is one that "satisfies the design specification" [W01, W02]. The test is a comparison against a specification, not a judgement about risk.
- **Scope on the EPA side.** Section 68.75 belongs to the Program 3 prevention programme. Program 2 facilities are not required to run MOC [W02, W21].
- **No record of the in-kind call.** Asked whether an employer must keep a file proving a change was in kind, OSHA answered no. It also said it does not require an MOC log, though it recommends a tracking database [W03].
- **Low threshold on the change side.** A 1996 letter says even minor modifications that leave process safety information unchanged fall under MOC, unless they are in kind [W04].
- **Spare parts have their own clause.** Paragraph (j)(6)(iii) requires that maintenance materials and spare parts suit the process application [W01]. Wrong-part failures can be cited there, without touching MOC.
- **Guidance on recognising change.**
  - CSB's 2001 bulletin says field staff must know which deviations should trigger review. It names a "not in kind" replacement once, as a case MOC is already "sometimes applied to" [W08].
  - A practitioner series lists four tests: same specification, same service, same storage and handling, no procedure change. It adds that a new vendor with the same specification may still be not in kind [W11].
  - An AIChE article recommends a signed screening form and specialist input (search snippet) [W12].
  - CCPS's MOC guideline book was not opened. The phrases "change by stealth" and "unrecognised change" were not found in any opened source.

### 2. Enforcement

- **Share of citations.** Under the refinery emphasis programme (2007–2011), MOC drew 92 citations, 9.0% of the total and fifth among elements. Mechanical integrity led with 198 [W05]. That implies about 1,015 PSM citations in all (estimate).
- **The sub-paragraph that matters.** "(l)(1) MOC not established or implemented" drew 39 citations, 3.8% [W05]. No source splits out how many concerned an in-kind label.
- **Chemical plants.** Under the chemical emphasis programme MOC was 5.5% of PSM citations [W05].
- **Penalty size.** Refinery inspections averaged 11.2 citations and US$76,800 in penalties each. Chemical inspections with citations averaged US$31,587 [W05].
- **Inspection method.** The current directive uses question lists kept on OSHA's intranet. Its public text never mentions MOC, replacement in kind or work orders [W06].
- **Gap.** No 2025–2026 MOC citation or penalty data was found.

### 3. Incidents

| Incident | What failed | Cost | Would a work-order gate see it? (opinion) |
|---|---|---|---|
| BP Texas City resid hydrotreater, 2005 [W09] | Contractor swapped a carbon steel elbow with a dimensionally identical alloy elbow during reassembly | US$30M property damage, one minor injury | No. The job was a like-for-like overhaul on paper. |
| Storeroom gasket, undated [W10] | Wrong gasket stored in the correct bin | Fire, weeks of partial shutdown | No. The requisition named the right part. |
| Equilon Anacortes, 1998 [W08] | Unreviewed deviation in operating procedure | Six deaths | No. Not a maintenance job. |
| CONDEA Vista, 1998 [W08] | Catalyst change | US$13M property damage | No. A declared process change. |
| Flixborough, 1974 [W13] | Temporary bypass built without design review | 28 deaths | Possibly. It fits the temporary-repair leg. Search snippet only. |

- **CSB's own remedy for the elbow case was physical:** positive material identification testing and configuration control [W09].
- **No CSB report was found** that blames a work order wrongly labelled in kind. Two searches were run; the CSB site search was not used by hand.
- **Not checked:** Philadelphia Energy Solutions 2019, Husky Superior 2018 and Williams Geismar 2013 were not opened. Analyst recollection (unverified, opinion) is that none turned on an in-kind label.
- **Softer evidence that the miss happens.**
  - A vendor whitepaper says procurement substitutions of inferior material are "a common theme" where MOC and the CMMS are not linked [W14].
  - A vendor page says field staff "often default to RIK because it is faster" [W15].
  - Two AIChE items describe a transmitter and a valve actuator wrongly treated as in kind (search snippets) [W12].

### 4. EPA's 2024 rule and its rollback

- The 2024 Safer Communities rule added safer-technology analysis, third-party audits and other items. It did not rewrite section 68.75 [W21].
- EPA proposed on 2026-02-24 to rescind or narrow most of those additions. The proposal leaves 68.75 alone [W21].
- No final rule was found as of 2026-12-20; a law-firm note expected one in late 2026 (search snippet) [W22].
- **Reading (opinion):** regulation gives this idea no new push. The direction of travel is fewer duties.

### 5. Incumbents

No product was found that makes the proposed decision. What exists sits on either side of it:

| Vendor or product | What it does | Makes the in-kind call from work orders? |
|---|---|---|
| OESuite (Operational Sustainability) [W14] | eMOC that handles in-kind and not-in-kind records and links MOCs to work orders | No. A person starts the record. |
| Kissflow and digital MOC forms in general [W15] | Decision trees in the form guide the initiator | No. A rule the initiator walks through. |
| Frontline Data Solutions [W16] | Free in-kind evaluation form; sells Frontline MOC | No. A template. |
| iFactory [W17] | AI reads each submitted MOC against safety information and drawings; shows a spec comparison on an in-kind record | No. Works on submitted records. Marketing page, no named customer. |
| Sphera [W18] | AI Dynamic Risk Management; AI agent for MRO data governance (2026-11) | No. But it now has an agent on the same parts data. |
| Verdantis MRO360 [W19] | Matches equivalent parts across sites; humans approve | No. Inventory purpose. |
| IBM Maximo [W20] | Alternate Items table; MOC application shares the work-order status list | No. A like-for-like assessment feature is an open customer request. |
| Enablon, Intelex, Cority, VelocityEHS, Benchmark Gensuite, Ideagen [W23] | Verdantix leaders; AI aimed at incidents, risk assessment, corrective actions | Not found. Release notes not read. |
| SAP MOC, Hexagon j5, AVEVA, Cognite, Aspen Mtell, Uptake | Not found in four searches | Unknown. Pages blocked or absent. |

- **Reading (opinion):** the first lesson from earlier vettings does not kill this idea. The risk is second-order. Sphera and IBM already hold the parts and work-order data and are shipping agents on it.

### 6. Is the decision really a rule?

- **Where the specification is data, yes.** The legal test is "satisfies the design specification" [W01]. If the equipment tag carries a specification and the part carries one, the comparison is a lookup. Approved alternates already exist as a table in Maximo [W20]. One vendor claims operators cut misclassification by 60% with a five-question checklist in the work-order system (unsourced marketing) [W15].
- **Where it is not data, the model lacks the input.** Design specifications live in data sheets, drawings and safety files. The work order does not contain them. iFactory's example needs the valve's spec sheet and the original safety information side by side [W17].
- **What is left for a model (opinion):** free-text jobs where a change hides in the wording, such as "installed temporary clamp", "used spare from unit 2" or "upgraded seal". That is a real but narrower band than "every work order".

### 7. Buyer

- **Count.**
  - 11,510 registered RMP facilities in 2023, down from 12,396 in 2014 [W21]. The 12,000 figure is close but dated.
  - MOC applies only to Program 3 and PSM-covered processes [W21]. The Program 3 count was not found.
  - 130 operable US refineries on 2026-01-01 (search snippet) [W24].
  - OSHA counted 11,114 PSM respondents in a 2016 filing (search snippet) [W24].
  - EPA counts 662 facilities under the 2024 safer-technology provisions, which target refining and chemical manufacturing [W21]. Whether that is the full Program 3 set in those sectors was not resolved.
  - **Estimate:** plants with thousands of work orders a month and a dedicated process-safety manager number in the high hundreds to low thousands in the US. Ammonia refrigeration and water treatment make up much of the rest and are small.
- **Who signs.** Not found. The whitepaper says the engineering group usually owns MOC [W20], and process safety owns compliance. Work orders belong to maintenance and requisitions to supply chain. The gate cuts across four owners (opinion).
- **Budget.** PSM software is a real line: US$1.45B worldwide in 2024, forecast US$3.07B by 2030 [W23]. One MOC product lists at US$5,000 a year per concurrent user (search snippet) [W24]. No budget for in-kind screening was found.
- **Sales cycle.** Not found.
- **Incentive problem (opinion).** The gate's output is more MOCs. Refineries already run hundreds a year [W15]. Without an audit finding or an incident, the buyer is asked to pay for extra workload and a written trail of calls OSHA does not require [W03].

### 8. Inputs and labels

- **Access.** Work orders, requisitions and the item master sit in the plant's own SAP or Maximo. Nothing found says another vendor locks them. API access was not verified in this session.
- **Missing input.** The design specification per equipment tag is the comparison target and is often in documents, not fields (section 6).
- **Labels.**
  - Past MOCs linked to work orders give positive examples where the systems are integrated [W14, W20].
  - Auditors already review work orders to check whether required MOCs were done [W14]. Their findings are the only labelled misses, and they are few.
  - Unlabelled work orders are not clean negatives, because the default is in kind [W15].
  - OSHA requires no record of in-kind calls, so most were never written down [W03].

### 9. Scope fit

- D-002 keeps two spaces active: Physical AI and AI AppSec. D-003 defines Physical AI as physical action or AI-interpreted sensing ([DECISIONS.md](../../../DECISIONS.md)).
- This idea classifies maintenance text. It has no sensing and no physical action. The hunter tagged it `outside` too.
- **It would need a DECISIONS.md scope entry** before it could be added to a space.

## Scorecard

Per [FRAMEWORK.md](../../../FRAMEWORK.md): `U` is unknown, scores are not summed, and all scores are opinion.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 2 | W05, W08, W09, W10, W14, W15 | Medium. Primary enforcement and incident sources agree the miss is real but small, and the costly cases are physical. No practitioner account of cost. |
| Buyer and budget | 2 | W03, W21, W23, W24 | Low. A PSM software budget exists, but no owner, budget line or mandate for this decision was found. |
| Product advantage | 2 | W01, W15, W16, W17, W20 | Medium. No incumbent makes the call, yet the working alternative is a checklist or an alternates table, and the key input is outside the work order. |
| Acquisition and distribution | U | none | Low. No evidence on channel or sales cycle. |
| Economics | U | W24 | Low. One list price for an MOC tool; no willingness-to-pay evidence. |
| Feasibility and delivery | 2 | W14, W17, W20 | Low. Data is plant-owned, but each site needs its specifications joined to tags, and labels are sparse. |
| Repeat demand and expansion | U | none | Low. No evidence. |
| Founder advantage | U | none | Not assessed. |

## Critical risk

**Nobody is paid to find more changes.** The in-kind label is the cheap path for the planner, the buyer and the plant. OSHA requires no record of it [W03]. Enforcement on MOC is under a tenth of PSM citations [W05]. The incidents with a price tag came from physical mix-ups that a text gate would miss [W09, W10]. If no process-safety manager can point to a finding or loss traced to a mislabelled work order, there is no budget.

## Next test

- **Method:** eight calls with process-safety managers, MOC coordinators or PSM compliance auditors at Program 3 refineries and chemical plants. Ask about the last compliance audit and the last three incident investigations. Ask what happened, not what they would buy.
- **Questions:**
  - How many work orders were found to be unmanaged changes, and who found them?
  - What was done afterwards: checklist, alternates list, training, or nothing?
  - Would they export three years of work orders for a retrospective sweep?
- **Pass:** at least 4 of 8 describe a specific audit finding or incident in the last three years traced to an in-kind label on a work order or requisition, and at least 2 offer an export.
- **Kill:** 1 or fewer can cite one; or most say the alternates list, material master or planner checklist settles it; or legal counsel objects to keeping a record of the calls.
- **Limit:** two weeks, no build.

## Recommendation (opinion)

- **Do not add as pitched.** The live gate on every work order asks a buyer to pay for more MOCs with no mandate behind it.
- **If the owner wants to keep it alive, reshape it exactly as follows:**
  - **Product:** a retrospective sweep of one to three years of closed work orders and requisitions, flagging likely unmanaged changes for review.
  - **Moment:** before the three-yearly PSM compliance audit, where auditors already sample work orders by hand [W14].
  - **Buyer:** the PSM manager preparing for the audit, or the audit firm.
  - **Scope of flags:** free-text signs of change (temporary repairs, borrowed spares, upgrades, new vendors). Leave part-number equivalence to the item master.
  - **Why this shape:** it needs no live integration, creates no new duty per job, and reuses a step that already has a budget. This is untested.
- **Scope decision needed either way.** The idea sits outside D-003. Adding it, in either shape, requires a new DECISIONS.md entry from the owner. None is proposed here because the recommendation is not to add.

## Check of the hunter's claims

| Hunter's claim | Result | Evidence |
|---|---|---|
| The PSM rule exempts only "replacement in kind" | Confirmed | W01, W02 |
| MOC software starts only after a person declares a change | Confirmed for every product checked | W14–W17, W20 |
| The planner's tick-box defaults to "in kind" | Partly. One vendor page says staff default to RIK. No source shows a standard tick-box in SAP or Maximo. | W15 |
| No incumbent among Sphera, Enablon, Intelex, Maximo and CMMS AI tools | Holds on search evidence. Sphera shipped an MRO data agent in 2026-11 that the hunter did not list. | W18, W20, W23 |
| CSB's 2001 bulletin names "not in kind" replacement as an MOC trigger | Overstated. The phrase appears once, as an example of what MOC already covers. Both cases in the bulletin are something else. | W08 |
| The storeroom case shows an MOC failure the gate would address | Not supported. The wrong part was in the right bin; the paperwork was correct. | W10 |
| CSB lists MOC deficiencies at Williams Geismar and Honeywell Geismar | Not checked. Neither report was opened. | none |
| More than 10,000 US facilities | Count confirmed at 11,510, but MOC applies only to Program 3 and PSM processes, so the buyer base is smaller. | W21 |
| OSHA citation frequency for MOC not found | Now found: 9.0% of refinery and 5.5% of chemical programme citations. | W05 |
| Doubt: misses are rare and surface only after accidents | Supported, and sharper than stated: OSHA asks for no record of the call. | W03, W05 |
| Doubt: part of the call becomes a rule with a clean material master | Supported by the rule text. | W01, W20 |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| W01. OSHA requires MOC procedures "except for 'replacements in kind'"; defines the term as a replacement that "satisfies the design specification"; (j)(6)(iii) requires suitable spare parts. | [29 CFR 1910.119, Cornell LII](https://www.law.cornell.edu/cfr/text/29/1910.119) | Current text / 2026-12-20 | Regulation text, opened. Read through a mirror, not osha.gov. |
| W02. EPA 68.75(a) uses the same wording; 68.3 defines replacement in kind the same way; the section sits in the Program 3 prevention programme. | [40 CFR 68.75](https://www.govinfo.gov/content/pkg/CFR-2024-title40-vol17/xml/CFR-2024-title40-vol17-sec68-75.xml); [40 CFR 68.3](https://www.govinfo.gov/content/pkg/CFR-2024-title40-vol17/xml/CFR-2024-title40-vol17-sec68-3.xml) | 2024-07-01 edition / 2026-12-20 | Regulation text, opened. 2024 annual edition, not the live eCFR. |
| W03. OSHA: no file is required to prove a change was in kind; no MOC log is required; a tracking database is recommended. | [OSHA interpretation letter](https://www.osha.gov/laws-regs/standardinterpretations/2006-07-12-0) | 2006-07-12 / 2026-12-20 | Agency letter, opened. Twenty years old; not checked for withdrawal. |
| W04. MOC applies when facilities are modified by more than replacement in kind, including minor modifications. | [OSHA interpretation letter](https://www.osha.gov/laws-regs/standardinterpretations/1996-01-11) | 1996-01-11 / 2026-12-20 | Agency letter, opened. Cites an older paragraph number. |
| W05. Refinery NEP: MOC 92 citations (9.0%), fifth; (l)(1) 39 citations (3.8%); 11.2 citations and US$76,800 per inspection. Chem NEP: MOC 5.5%; US$31,587 per inspection with citations. | [OSHA slides, J. Barab, hosted by CSB](https://www.csb.gov/UserFiles/file/Barab%20%28OSHA%29%20PowerPoint.pdf) | 2012-07-20 / 2026-12-20 | Agency presentation, PDF text read. Data ends 2011; no in-kind split; newer data not found. |
| W06. The current PSM NEP uses intranet-only question lists; its public text has no mention of MOC, replacement in kind or work orders. | [OSHA CPL 03-00-021](https://www.osha.gov/sites/default/files/enforcement/directives/CPL_03-00-021.pdf) | 2017-01-17 / 2026-12-20 | Agency directive, PDF text searched. Absence of words in a directive; the question lists themselves are not public. |
| W07. Refinery NEP inspections took about 1,000 hours against 25 for an average inspection. | [OSHA slides, J. Barab](https://www.csb.gov/UserFiles/file/Barab%20%28OSHA%29%20PowerPoint.pdf) | 2012-07-20 / 2026-12-20 | Agency presentation, opened. Context only. |
| W08. CSB bulletin covers Equilon Anacortes (six deaths) and CONDEA Vista (US$13M); says staff must recognise deviations; names "not in kind" once as something MOC is sometimes applied to. | [CSB Safety Bulletin 2001-04-SB](https://www.csb.gov/assets/1/20/moc082801.pdf) | 2001-08 / 2026-12-20 | Agency bulletin, PDF text read. Neither case is a part replacement. |
| W09. BP Texas City RHU fire: US$30M reported damage; contractor switched look-alike carbon and alloy steel elbows; CSB recommends positive material identification. | [CSB Safety Bulletin 2005-04-B](https://www.csb.gov/assets/1/20/RHUBulletin.pdf) | 2006-10-12 / 2026-12-20 | Agency bulletin, PDF text read (first pages). Damage figure is "reported". |
| W10. Wrong gasket installed because the wrong part was stored in that location; fire and weeks of partial shutdown. | [The Process Safety Report](https://psmreport.substack.com/p/management-of-change-replacement) | 2024-09-03 / 2026-12-20 | Practitioner newsletter, opened. One anecdote; plant and date not given. |
| W11. Four tests for in kind; a new vendor with the same specification may be not in kind. | [The Process Safety Report](https://psmreport.substack.com/p/management-of-change-further-thoughts) | 2024-09-04 / 2026-12-20 | Practitioner opinion, opened. |
| W12. The in-kind call may need a specialist; a transmitter and a valve actuator were wrongly treated as in kind; a signed screening form is recommended. | [AIChE CEP](https://www.aiche.org/resources/publications/cep/2022/december/management-change-reviews-small-modifications); [AIChE 2009 paper 78q](https://aiche.org/conferences/aiche-spring-meeting-and-global-congress-on-process-safety/2009/proceeding/paper/78q-when-rik-not-rik) | 2022-12 and 2009-04-28 / 2026-12-20 | **Snippet only.** First page returned HTTP 403; second is paywalled. |
| W13. Flixborough: 28 deaths; temporary bypass designed without reference to standards. | [IChemE incident summary](https://www.icheme.org/media/14091/flixborough-incident-summary-01-jun-74.pdf) | 1974 event / 2026-12-20 | **Snippet only.** Cause is disputed in later studies. |
| W14. Auditing MOC health includes reviewing work orders for missed MOCs; procurement substitutions are "a common theme" without CMMS integration; eMOC should handle in-kind and not-in-kind and link to work orders. | [Operational Sustainability whitepaper, Purdue P2SAC](https://engineering.purdue.edu/P2SAC/presentations/documents/4MOCwhitepaper021921Drerup.pdf) | Rev. 2021-02-19 / 2026-12-20 | Vendor whitepaper, PDF text read. Self-interested; no data behind "common". |
| W15. Field staff "often default to RIK because it is faster"; a five-question checklist cut misclassification 60% at "some operators"; digital forms use decision trees; refineries run hundreds of MOCs a year. | [Kissflow](https://kissflow.com/solutions/energy/management-of-change-oil-and-gas/) | Updated 2026-12-12 / 2026-12-20 | Vendor marketing, opened. Figures unsourced. |
| W16. A free in-kind evaluation form with four steps; vendor sells Frontline MOC. | [Frontline Data Solutions](https://www.fldata.com/replacement-in-kind-form/) | Undated, © 2026 / 2026-12-20 | Vendor page, opened. |
| W17. AI reads each submitted MOC against safety information and drawings; lists misclassified in-kind as a risk; no claim to read work orders. | [iFactory](https://ifactoryapp.com/industries/oil-and-gas/ai-management-of-change-moc-risk-assessment-oil-gas) | 2026-08-18 / 2026-12-20 | Vendor marketing, opened. Illustrative scenario, no named customer. |
| W18. Sphera launched AI Dynamic Risk Management and an AI agent for MRO data governance; no MOC or work-order screening mentioned. | [IT Brief UK](https://itbrief.co.uk/story/sphera-launches-ai-tools-after-survey-flags-safety-delays) | 2026-11-04 / 2026-12-20 | Trade press on a vendor release, opened. Sphera's own notes not read. |
| W19. MRO360 matches the same part under different codes and surfaces equivalents; humans approve; no PSM claim. | [Verdantis case study](https://www.verdantis.com/?p=45128) | Undated, about 2026-08 / 2026-12-20 | Vendor case study, opened. Customer unnamed. |
| W20. Maximo has limited like-for-like support through Alternate Items; fuller support is a customer request. Maximo MOC shares the work-order status list; engineering usually owns MOC. | [IBM ideas portal attachment](https://ibm-ai-apps.ideas.ibm.com/attachments/7338564522957161476/token/d216f305d88426880ef5fdf79e828ebbb4da059cefcd5b0c9eac54e486339fd4); [BPD Zenith MaxTECH slides](https://www.bpdzenith.com/hubfs/Bpd_Zenith_October2022/pdf/MaxTECH-Maximo-Management-of-Change-MOC-Implementation-Best-Practices-and-Recommendations.pdf?hsLang=en) | Undated; about 2022-10 / 2026-12-20 | Customer request and partner slides, PDF text read. Life-sciences context; current Maximo release not checked. |
| W21. 11,510 registered RMP facilities in 2023 (12,396 in 2014); Program 2 does not require MOC; 662 facilities under the 2024 safer-technology provisions; the proposal narrows 2024 additions and does not amend 68.75. | [EPA proposed rule, Federal Register](https://www.govinfo.gov/content/pkg/FR-2026-02-24/pdf/2026-03633.pdf) | 2026-02-24 / 2026-12-20 | Agency proposal, PDF text searched, not read end to end. "Does not amend 68.75" rests on keyword search. |
| W22. No final rule found; one was expected in late 2026. | [Spencer Fane](https://www.spencerfane.com/?p=42828); [EPA RMP page](https://www.epa.gov/rmp) | 2026-08-07 / 2026-12-20 | **Snippet only.** A final rule may exist and not be indexed. |
| W23. PSM software market US$1.45B (2024), forecast US$3.07B (2030); seven leaders named; AI aimed at incidents, risk and corrective actions. | [Verdantix press release](https://www.verdantix.com/expertise/press/new-verdantix-benchmark-shows-ai-and-unified-platforms-advancing-the-shift-to-proactive-process-safety-management) | 2026-06-25 / 2026-12-20 | Analyst press release, opened. Forecast; global, not US; full report not read. |
| W24. 130 operable US refineries on 2026-01-01; 11,114 PSM respondents in 2016; one MOC tool at US$5,000 a year per concurrent user. | [EIA Refinery Capacity Report](https://www.eia.gov/petroleum/refinerycapacity/); [OSHA PSM information collection](https://omb.report/icr/200911-1218-005); [Kenexis store](https://store.kenexis.com/products/kenexis%c2%ae-moc-software-12-month-license.oembed) | 2026-06-26; 2016; undated / 2026-12-20 | **Snippet only**, all three. |

## Implications

- The hunter's pattern holds in part: this decision sits between systems, and no suite owner makes it. That alone did not produce a buyer.
- A gap with no incumbent can also mean no one is paid to close it. Future hunts should ask who currently bears a cost when the decision is wrong, before checking incumbents.
- Text gates over maintenance records miss physical mix-ups. Any idea in this family should state which failures are visible in the record.

## Open questions

- Do PSM compliance audits commonly produce findings on work orders that bypassed MOC, and how many per audit?
- How many Program 3 facilities are there, by sector?
- Do SAP PM or Maximo sites in refining carry a standard "MOC required" field, and what is its default?
- Did EPA finalise the 2026 proposal?
- Do Enablon, Intelex, Cority, VelocityEHS, Hexagon j5, AVEVA or SAP MOC ship any in-kind screening? Release notes were not read.
- What did the CSB find on MOC at Williams Geismar, Honeywell Geismar and Philadelphia Energy Solutions?
