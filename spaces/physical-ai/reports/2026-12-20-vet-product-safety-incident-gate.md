# Product-safety incident gate survives vetting, but weakly: the duty covers unread complaints and no established vendor serves consumer brands, yet every recent penalty punished a firm that already knew, and a small rival already showed the product in February 2026

- **Space:** Physical AI (scope fit assessed in section 9; it does not fit without a new decision)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: survives, add reshaped (opinion).** The decision is real, the inputs are mostly the buyer's own, and no established vendor sells it to consumer-product brands. The pitch's proof of pain does not hold, so the idea is weaker than the hunters scored it.
- **The law wants the gate.** Consumer complaints are named as information a firm must evaluate. Knowledge is imputed after 5 days and includes what a reasonable firm would have known. No counsel commentary advising firms to avoid knowing was found; every firm read advises monitoring [Q01–Q06, Q20–Q23].
- **The penalties are real but punish something else.** In the six 2025–2026 cases opened, the firm already held warranty claims, fire reports, lab findings or its own design changes, and then did not report. None was fined because a complaint sat unread [Q07–Q15].
- **The gap is narrower than "no vendor".** Stethy, a roughly six-person pharma-safety firm, presented exactly this product at the main product-safety conference in February 2026. Zalando has run an in-house version since 2022. Zendesk lets a customer define its own intent. No large help-desk, review-analytics or recall vendor was found selling it [Q24–Q34].
- **Scope decision needed.** The idea is text-only and sits outside Physical AI under D-003. Adding it needs a DECISIONS.md entry first [Q41].

## Question

Does a cheap per-item decision model that scores every ticket, review, return note and social mention for a safety incident have a real buyer, a legal reason to exist, and a gap against incumbents? Does it fit the repo's active scope?

The idea was surfaced by three of four hunters in the [decision hunt notes](../sources/2026-12-20-decision-hunt-notes/). Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-product-safety-incident-gate-notes/notes.md). Model accuracy was out of scope by instruction. No buyers were interviewed, no vendor demo was taken and no model was run.

## Findings

### 1. What the rule requires

- **Duty.** A manufacturer, importer, distributor or retailer must report "immediately" when it obtains information that reasonably supports the conclusion that a product has a defect that could create a substantial product hazard, or creates an unreasonable risk of serious injury or death [Q01, Q04].
- **Timing.** The regulation sets three clocks [Q01]:
  - "Immediately" means within 24 hours after the firm has information that reasonably supports the conclusion.
  - A firm unsure whether information is reportable may investigate, but for no more than 10 days unless it can show a longer period is reasonable.
  - Information is imputed to the firm when it reaches an official who can appreciate its significance; "5 days should be the maximum reasonable time" for that.
- **So the hunters' "24 hours" needs a correction.** The 24 hours run from a reasonably supported conclusion, not from the arrival of one ticket. The worst-case path from a ticket to a report is about 5 + 10 + 1 days (my arithmetic from the regulation).
- **Complaints count.** The list of information a firm "should study and evaluate" names "Complaints from a consumer or consumer group". The duty may arise "upon receipt ... of the first information" [Q01, Q02].
- **Unread complaints do not protect the firm.** A civil penalty needs a "knowing" violation, and "knowingly" includes "the presumed having of knowledge deemed to be possessed by a reasonable man who acts in the circumstances, including knowledge obtainable upon the exercise of due care" [Q03]. A complaint sitting unread in the firm's own help desk is knowledge a careful firm would have had (opinion; no case on unread tickets was opened).
- **No injury is needed**, and CPSC staff advise "when in doubt, report" [Q04].
- **The decision the gate makes is not the reporting decision.** Reportability turns on a defect and a pattern, judged by people. The gate decides only which items those people see (opinion).

### 2. What the penalty cases were about

| Case | Date | Amount | What the firm held before reporting | Source |
|---|---|---|---|---|
| Clorox (Pine-Sol) | 2026-01-27 | US$14.15M | Its own microbiologists documented contamination in early 2019; report came in September 2022 | Q07 (search summary) |
| Shimano (cranksets) | 2026-03-11 | US$11.5M | "Thousands of warranty claims", "dozens of reports" of injuries from 2013 to 2022, and nine rounds of design changes | Q08 |
| Daikin (air conditioners) | 2026-06-16 | US$8.5M | Multiple warranty claims, over a dozen fire reports and one injury report, 2017 to 2023 | Q09 |
| Johnson Health Tech (treadmills) | 2026-08-04 | US$16.875M | "Hundreds of incidents and dozens of injuries"; third penalty for the same failure | Q10 |
| Royal Sovereign (air conditioners) | 2025-08-05 | US$16.025M civil, all but US$100,000 suspended; later US$8M criminal fine | Knew of about 16 fires in 2010 and told CPSC it knew of 2; admitted knowledge "from consumer complaints and lawsuits" | Q11, Q12 |
| Gree executives | 2025-06-16 | 38 and 40 months in prison | Convicted of conspiracy and failure to report; more than 450 fires linked to the products | Q13 (search summary) |

- **Pattern.** In every case the information had already reached the firm's warranty, legal, lab or engineering functions. The failure was the decision not to report. Venable describes the usual sequence: internal data shows a pattern, the firm investigates and changes the design, and the report lags [Q14].
- **What this means for the idea (opinion).** A gate that surfaces unseen items does not address the failure these firms were fined for. It addresses a different exposure: imputed knowledge of items nobody read. That exposure is legally real (section 1) but no penalty found rests on it.
- **Counts.** Fiscal 2025 had two penalty settlements. Fiscal 2026 had at least four of US$8.5M or more [Q08, Q07, Q09, Q10]. Fiscal 2023 had four penalised firms and over US$52M (search summary) [Q15]. This is a handful of firms a year.
- **Settlement terms create a standing buyer need.** Shimano must keep a procedure for tracking and reviewing claims from inside or outside the US. Daikin must appoint an internal compliance monitor. Johnson Health Tech must create a permanent product-safety post. All must file annual compliance reports and internal audits [Q08–Q10].
- **Recalls.** CPSC reports 542 recalls and warnings in calendar 2025, which it calls a record; PIRG counts 420 recall announcements (search summary) [Q16].
- **Recall cost.** The often-quoted US$10M direct cost comes from a 2010 Deloitte survey of food and consumer-product firms; an insurer report from 2017 puts the average significant claim near US$9.5M (search summary; old and not specific to CPSC products) [Q17].

### 3. Equivalents elsewhere

- **EU.** Under the General Product Safety Regulation, a manufacturer must notify an accident through the Safety Business Gateway "without undue delay from the moment it knows about the accident"; the importer or responsible person carries the duty when the manufacturer is outside the EU (Commission guidance, search summary) [Q18]. Article 9 also requires manufacturers to investigate complaints and keep an internal register of them. That wording is from my memory of the regulation; EUR-Lex returned no readable text in three attempts, so treat it as unverified [Q18].
- **Canada.** A firm must report within two days of becoming aware of an incident, and manufacturers and importers must follow up within ten days (search summary) [Q19]. Health Canada inspected six firms in 2018–2019 and found industry "is sometimes failing to assess complaints and report incidents appropriately" and some firms do not train the staff who process complaints [Q19].
- **Effect (opinion).** Canada and the EU start the clock at awareness of a single incident or accident. That is closer to a per-item decision than the US rule, and makes the per-item gate easier to justify for firms selling in all three markets.

### 4. Do brands prefer not to know?

- **No commentary advising ignorance was found.** Two targeted searches returned none. The firms read all advise the opposite:
  - Morrison Foerster: use "data analytics to track incidents, complaints, and returns", and firms violate the Act if they knowingly fail to report "actual or presumed knowledge" [Q20].
  - Venable: "Warranty returns and consumer complaints are not just operational metrics—they are regulatory signals"; "Siloed information can lead to delayed reporting" [Q14].
  - Foley and Venable's toolkit: review online reviews, social media and call-centre reports (search summary) [Q21].
  - Husch Blackwell: AI is "rapidly analyzing consumer complaints, reviews, call logs, and CRM data in real-time" [Q22].
- **The record does cut both ways.** Internal incident lists have been held discoverable in product litigation (Davis v. Ryobi, search summary), and there is no self-critical-analysis shield [Q23]. Each "yes" from the gate is a dated record that starts the 5-day imputation. A queue of flagged items that nobody works is worse than no queue (opinion).
- **Conclusion (opinion).** The disincentive is not a kill. It shifts the product requirement: the buyer needs the gate plus proof that every flag was reviewed in time, and counsel will want a say in what the record says. Whether in-house counsel actually block such tools is unknown and is part of the next test.

### 5. Incumbents

| Vendor or system | What it does | Does it score every contact for a safety incident? | Source |
|---|---|---|---|
| **Stethy** (Sydney; about 6 staff per a third-party profile; pharma adverse-event AI with Roche as a named customer) | Poster at the ICPHSO 2026 symposium: monitors Zendesk and Salesforce, processes "100% of inbound communications", labels items "SPH Identified" or "Quality Issue", claims 149 of 150 hazards found against 138 for five human reviewers | **Yes**, as shown. Its own site does not list consumer products; no consumer-brand customer is named | Q24, Q25 |
| **Zalando** (in-house) | Multilingual BERT classifier on customer claims, live in 23 markets; flags five times more cases than agent escalation with ten times fewer irrelevant ones | **Yes**, for its own use; not sold | Q26 |
| **Zendesk** intelligent triage | Classifies every ticket by intent; customers can define custom intents (early access from January 2025). Covers tickets only; quality "depends on" the examples the customer supplies; AI agents cannot detect custom intents | **Possible as a do-it-yourself setting**, not a safety product | Q27 |
| Dafety | Dashboard over CPSC, hospital injury and recall data; US$775 a month or US$8,000 a year | No. External data only, not the firm's own contacts | Q28 |
| OmniAI | Solutions page: flags choking, fire and battery risks in marketplace seller listings, descriptions and reviews | Marketplace side, listings first; not the brand's contacts | Q29 |
| Hear.ai | Flags "severe issues" in call recordings for an unnamed food manufacturer | Calls only, food; not safety-specific | Q30 |
| IQVIA Vigilance Detect | Finds adverse events and quality complaints in call audio, CRM logs, emails and social media | Yes, but for drugs only | Q31 (search summary) |
| Revuze Alerts | Email alerts on reviews by keyword, star rating or negative text | No. Keyword and rating filters | Q32 (search summary) |
| Sedgwick brand protection | Runs recalls; says it can mobilise within 24 hours of a complaint | No monitoring product found | Q33 (search summary) |
| Amazon | Says it monitors its store with machine learning and experts, and listens to customer feedback | For its own store; nothing found that passes signals to brands | Q34 |

- **Nothing found** for Salesforce, Sprinklr, Medallia, Qualtrics, Emplifi, Yogi, Bazaarvoice, Recall InfoLink, Stericycle, Compliance & Risks, Sphera or Assent on safety-incident scoring of customer contacts. Each was covered by one or two searches, so this is absence after a light search, not proof.
- **Start-ups.** One extended search for funded 2025–2026 start-ups in this niche returned none.
- **Reading (opinion).**
  - The hunters' "no vendor" is wrong by one small firm. Stethy proves the product is buildable and that the conference audience is being pitched, and shows no evidence of traction.
  - The stronger threat is the help desk. A firm on Zendesk can add a "safety incident" intent today. That leaves reviews, return notes, warranty notes and social mentions uncovered, along with the hazard class, the severity score and the signed record.
  - The pharma version is a mature product category. That supports the buyer logic and also shows who could enter.

### 6. Buyer

- **Who signs (opinion from settlement terms).** The head of product safety or compliance, with the general counsel. Settlements now require a named product-safety post or compliance monitor, internal controls and annual audits [Q08–Q10]. That gives a titled owner at penalised firms.
- **Budget.** No budget line for this tool was found. The only price anchor is Dafety at US$8,000 a year [Q28]. Outside counsel fees and compliance-programme audits are the nearest existing spend (opinion).
- **How many buyers (my estimate, unsourced).** Roughly 1,500 to 3,000 US brands, importers and private-label retailers have enough contact volume to need a machine, taking that to mean about 50,000 contacts a year or more. The lower figure assumes mainly firms above about US$100M in durable consumer-product sales. No count was found; the Federal Register notice on the Section 15(b) portal, which should state yearly reports, blocked fetching [Q35].
- **Reach.** ICPHSO is the venue where the one direct rival presented [Q24]. Product-safety counsel at the firms cited here write the advice buyers read.

### 7. Inputs and labels

- **Tickets, chats, emails, warranty and return notes.** These sit in the brand's own help desk and are reachable through its interfaces; Stethy's poster shows Zendesk and Salesforce feeds [Q24].
- **Marketplace reviews.** Amazon's Customer Feedback interface gives review insights with "customer snippets" at product level, refreshed weekly, not the full review text. Walmart was not checked [Q36]. Full coverage of marketplace reviews would need scraping or a review-syndication vendor (opinion).
- **Labels.** Zalando trained on about 12,700 agent-escalated comments [Q26]. Public CPSC incident reports and hospital injury narratives exist as outside labels [Q28]. A 2018 study trained on Amazon baby-product reviews against CPSC data and flagged hazards before the recall date for 45% of recalled products [Q37].
- **Base rate.** Stethy's test set had 150 hazards in 10,000 complaints, or 1.5%; that figure is a constructed test set, not a measured rate [Q24].

### 8. The lessons from earlier vettings

| Test | Result | Why |
|---|---|---|
| No incumbent already makes the decision | **Pass, narrowly** | No established consumer-product vendor; one small rival and one do-it-yourself help-desk setting [Q24–Q34] |
| The decision is not a rule | Pass | Keyword lists are the rule in use; the gap is paraphrase and flat language (opinion; no measured miss rate found) |
| Inputs are available to a third party | Pass for own contacts; **partial fail** for marketplace reviews | Help-desk data is the brand's; Amazon gives snippets only [Q36] |
| The payer is losing with the tools it has | **Not shown** | Penalised firms already had the information [Q07–Q14] |
| The buyer is large enough | Unknown | No count found; my estimate is 1,500–3,000 firms |

### 9. Scope fit and overlap

- **Scope.** The idea reads text. It involves no device that senses or acts on the physical world, so it falls outside Physical AI as widened by D-003, and it is not AI application security. D-002 limits active work to those two spaces [Q41]. Adding it needs a new DECISIONS.md scope entry. The hunters marked it "outside" for the same reason [Q40].
- **Idea 1 (loss evidence).** Same shape: a dated record that cuts both ways. POTENTIAL-IDEAS already lists that risk for idea 1. No shared buyer; idea 1 sells to insurers.
- **Idea 2 (counter verdict).** A returns desk verdict could produce the return note that this gate reads. That is a possible data link, not an overlap in buyer or product.

### 10. Scorecard

Assessed against the anchors in [FRAMEWORK.md](../../../FRAMEWORK.md). Scores are not summed. All evidence is desk research dated 2026-12-20.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 3. The duty is continuous and covers every complaint; penalties reach US$16.9M and prison. But only a handful of firms a year are penalised, and none found was penalised for unread items | Q01–Q03, Q07–Q16 | Medium: primary regulation and press releases read; no buyer account of a missed item |
| Buyer and budget | 2. A titled owner exists and settlements force compliance programmes, but no purchase of this kind of tool was found and the only price anchor is US$8,000 a year | Q08–Q10, Q28 | Low: no buyer calls |
| Product advantage | 3. Per-item scoring beats agent escalation in the two reports found, but both are self-reported, and a help-desk custom intent covers the ticket channel | Q24, Q26, Q27 | Low: vendor poster and one company paper |
| Acquisition and distribution | U. One conference and a small circle of product-safety counsel are visible; no conversion or sales-cycle evidence | Q24 | Low |
| Economics | U. No willingness-to-pay evidence; anchors are US$775 a month and a help-desk add-on | Q27, Q28 | Low |
| Feasibility and delivery | 3. Own-contact data is reachable and labels exist; marketplace reviews are only partly reachable; counsel sign-off on the record is an open constraint | Q24, Q26, Q36, Q37 | Medium for tickets, low for reviews |
| Repeat demand and expansion | U. Monitoring is continuous by nature and Canada and the EU add clocks (opinion), but nothing is known about renewal | Q18, Q19 | Low |
| Founder advantage | U. No founder evidence in the repo | — | — |

### 11. Critical risk and next test

**Critical risk:** buyers may not have the problem the gate solves. Every penalised firm found already held the information, so there is no evidence yet that safety teams lose money or sleep over items they never saw, and those who do can switch on a help-desk intent.

**Next test:** ten calls with heads of product safety, compliance or product-liability counsel at US consumer-product brands, importers or private-label retailers with at least 50,000 contacts a year. Ask about the last 24 months:

- an incident found late because it sat in tickets, reviews, returns or warranty notes;
- how items reach the safety team today (agent tag, keyword list, help-desk AI, in-house classifier);
- whether counsel would allow a tool that timestamps every flagged item, and on what conditions;
- who would pay and from which budget.

Offer two of them a back-test on 12 months of exported tickets. Limit: three weeks.

- **Pass:** at least 4 of 10 name a late-found incident, **and** no more than 2 of those already have a tool that scores every contact, **and** at least 1 agrees to the back-test.
- **Kill:** 1 or fewer name a late-found incident, **or** 5 or more say their help desk or an in-house classifier already does it, **or** 3 or more say counsel would block the record.
- **Inconclusive:** anything between; do not extend without a back-test partner.

### 12. Recommendation (opinion; the owner decides)

**Add reshaped, after a scope decision.** Three changes to the pitch:

1. **Sell the reviewed record, not the score.** The product is the gate plus a register showing each flag, who reviewed it and when, against the 5-day, 10-day and 24-hour clocks. That is what settlements require firms to audit each year and what answers the discoverability worry [Q01, Q08–Q10, Q23].
2. **Start with channels the help desk does not cover.** Return reasons, warranty notes, retailer-forwarded complaints and reviews are where a Zendesk intent does not reach [Q27].
3. **Drop the penalty story as the proof of pain.** Lead with the knowledge standard and the multi-country clocks (US 24 hours, Canada two days, EU without undue delay) [Q03, Q18, Q19].

A DECISIONS.md entry widening scope beyond D-002 and D-003 would have to come first. This report does not draft one; the call on whether a text-only compliance idea belongs in the active set is the owner's. If the owner prefers not to widen scope, the idea should not be added however it is reshaped.

### 13. Check of the hunters' claims

| Claim | Result |
|---|---|
| Only items an agent escalates reach the safety team | **Partly confirmed.** Zalando and Stethy both describe agent escalation as the baseline [Q24, Q26]. Not shown to be the cause of any penalty [Q07–Q14] |
| Keyword lists miss paraphrases | **Unverifiable.** No measured miss rate found. Stethy's own poster describes scanning for "keywords and patterns" [Q24] |
| Section 15(b) requires a report within 24 hours of obtaining reportable information | **Confirmed with a correction.** 24 hours run from a reasonably supported conclusion; up to 10 days to investigate; 5 days for information to reach the right official [Q01, Q04] |
| Late-reporting penalties of US$8.5M–16.9M in 2026 | **Confirmed.** Daikin 8.5, Shimano 11.5, Clorox 14.15, Johnson Health Tech 16.875 [Q07–Q10] |
| Royal Sovereign US$16.025M listed among 2026 penalties | **Corrected.** August 2025, and all but US$100,000 was suspended [Q11, Q12] |
| First prison sentences for executives in 2025 | **Confirmed.** 2025-06-16; 38 and 40 months [Q13] |
| Shimano held 150+ reports before filing | **Not confirmed.** The source says "thousands of warranty claims" and "dozens of reports" of injuries [Q08] |
| BJ's paid US$9M as a retailer | **Confirmed** [Q11] |
| No vendor sells this to consumer brands | **Corrected.** Stethy showed it in February 2026; Zalando runs one in-house [Q24, Q26] |
| OmniAI sells review-based hazard flagging to e-commerce | **Partly confirmed.** A solutions page for marketplaces, centred on seller listings [Q29] |
| CPSC plans to mine reviews and social media | **Confirmed for the 2025 plan** [Q38]. The staff use-case list of 2026-09-30 names a "National Product Safety Intelligence System" but not reviews or social media [Q39] |
| A 2026 bill would remove the penalty cap | **Not checked** |
| Millions of contacts a year per large brand | **Unverifiable.** No source found |

## Evidence

All sources checked 2026-12-20. "Search summary" means only the search tool's summary of the page was seen, not the page itself.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| Q01. Knowledge is imputed; 5 days is the maximum reasonable time for information to reach the right official; duty may arise on the first information; investigation should not exceed 10 days; "immediately" means within 24 hours | [16 CFR 1115.14](https://www.law.cornell.edu/cfr/text/16/1115.14) | Current regulation / 2026-12-20 | Primary; read through a fetch tool that returned quoted segments |
| Q02. Information to evaluate includes "Complaints from a consumer or consumer group"; firms should not delay to reach certainty | [16 CFR 1115.12](https://www.law.cornell.edu/cfr/text/16/1115.12) | Current regulation / 2026-12-20 | Primary; quoted segments |
| Q03. "Knowingly" includes presumed knowledge of a reasonable man, including knowledge obtainable with due care; base penalty US$100,000 per violation and US$15M per related series, inflation-adjusted | [15 U.S.C. 2069](https://www.law.cornell.edu/uscode/text/15/2069) | Current statute / 2026-12-20 | Primary; current adjusted cap not verified |
| Q04. Report within 24 hours of obtaining reportable information; investigation not over 10 working days; "when in doubt, report"; no injury needed | [CPSC, Duty to Report](https://www.cpsc.gov/Business--Manufacturing/Recall-Guidance/Duty-to-Report-to-the-CPSC-Your-Rights-and-Responsibilities) | Undated / 2026-12-20 | Agency guidance; says nothing on complaint systems |
| Q05. CPSC Recall Handbook | [CPSC Recall Handbook, August 2021](https://www.cpsc.gov/s3fs-public/CPSCRecallHandbookAugust2021.pdf) | 2021-08 / 2026-12-20 | **Not read**: server returned 403. Listed so the gap is visible |
| Q06. Reporting failures now carry criminal exposure; firms should review internal reporting procedures | [Buchalter](https://www.buchalter.com/blogs/cpsc-escalates-enforcement-in-2026-expanded-market-oversight-civil-penalties-and-criminal-exposure/) | 2026-05-12 / 2026-12-20 | Law-firm commentary; names no firms. It does not list the five penalties the hunter attributed to it |
| Q07. Clorox US$14.15M; microbiologists documented contamination in early 2019; report in September 2022; provisional settlement | [CPSC release](https://www.cpsc.gov/Newsroom/News-Releases/2026/Clorox-Agrees-to-Pay-14-15-Million-Civil-Penalty-for-Failure-to-Immediately-Report-Bacterial-Hazard-with-Pine-Sol-Scented-Multi-Surface-Cleaning-Products) | 2026-01-27 / 2026-12-20 | Search summary; allegations, no admission |
| Q08. Shimano US$11.5M; thousands of warranty claims and dozens of injury reports 2013–2022; nine rounds of changes; must track and review claims worldwide; fiscal 2025 had two penalty settlements | [Arnold & Porter](https://www.arnoldporter.com/en/perspectives/blogs/consumer-products-and-retail-navigator/2026/03/shimano-agrees-to-settle-cpsc-late-reporting-charges) | 2026-03 / 2026-12-20 | Law-firm summary of staff allegations; page read |
| Q09. Daikin US$8.5M; warranty claims, over a dozen fire reports, one injury, 2017–2023; internal compliance monitor and annual reports | [CPSC release 26-560](https://www.cpsc.gov/Newsroom/News-Releases/2026/Daikin-Agrees-to-Pay-8-5-Million-Civil-Penalty-for-Failure-to-Immediately-Report-PTACs-that-Posed-a-Fire-Hazard) | 2026-06-16 / 2026-12-20 | Primary; allegations; page read |
| Q10. Johnson Health Tech US$16.875M; "hundreds of incidents and dozens of injuries"; repeat violator; permanent product-safety post, annual audits, sworn reports for three years | [CPSC Acting Chairman statement](https://www.cpsc.gov/About-CPSC/Chairman/Peter-A-Feldman/Statement/Statement-of-Acting-Chairman-Peter-A-Feldman-on-16875-Million-Civil-Penalty-Settlement-with-US-Subsidiaries-of-Taiwan-Based-Johnson-Health-Tech-Co-Ltd) | 2026-08-04 / 2026-12-20 | Primary statement; page read; linked PDF not read |
| Q11. Royal Sovereign knew of about 16 fires in July 2010 and reported 2; plea 2025-08-05; BJ's paid US$9M as retailer after issuing a stop-use notice | [Crowell](https://www.crowell.com/en/insights/client-alerts/when-silence-speaks-how-saying-nothing-led-to-a-defunct-new-jersey-importer-pleading-guilty-to-criminal-charges-for-failing-to-report-to-the-cpsc) | 2025-08 / 2026-12-20 | Law-firm alert; page read; BJ's information sources not stated |
| Q12. Royal Sovereign admitted knowledge "from consumer complaints and lawsuits"; US$16.025M civil penalty with all but US$100,000 suspended; later US$8M criminal fine and US$395,786 restitution | [Morrison Foerster](https://www.mofo.com/resources/insights/250910-air-conditioner-recall); [DOJ sentencing release](https://www.justice.gov/opa/pr/new-jersey-company-sentenced-failing-report-dangerously-defective-air-conditioners-consumer) | 2025-09-10; date not seen / 2026-12-20 | First page read; DOJ release is search summary |
| Q13. Gree executives sentenced 2025-06-16 to 38 and 40 months; first criminal conviction of executives for failure to report; over 450 fires | [Cooley](https://investigations.cooley.com/2025/06/25/first-ever-sentencing-of-corporate-executives-for-failure-to-report-under-consumer-product-safety-act/); [DOJ](https://www.justice.gov/usao-cdca/pr/corporate-executives-sentenced-federal-prison-failing-report-defective-dehumidifiers) | 2025-06 / 2026-12-20 | Search summary |
| Q14. Internal data shows a pattern, the firm fixes, reporting lags; complaints and warranty returns are "regulatory signals"; siloed information delays reporting | [Venable](https://www.venable.com/insights/publications/chalk-talk/major-bicycle-component-recall-highlights-growing) | 2026-06-04 / 2026-12-20 | Law-firm commentary; page read |
| Q15. Fiscal 2023: four firms penalised, over US$52M; fiscal 2024: two | [Morrison Foerster 2024 review](https://www.mofo.com/resources/insights/250218-cpsc-s-2024-year-in-review); [Statista](https://statista.com/statistics/619595/number-of-companies-fined-with-civil-penalties-by-us-cpsc-since-2006) | 2025-02 / 2026-12-20 | Search summary; figures from mixed sources |
| Q16. 542 recalls and warnings in 2025 (CPSC); 420 recall announcements (PIRG) | [CPSC release](https://www.cpsc.gov/Newsroom/News-Releases/2026/President-Trumps-CPSC-Highlights-Key-2025-Safety-Accomplishments); [PIRG](https://pirg.org/colorado/foundation/?p=5504) | 2026 / 2026-12-20 | Search summary; calendar year |
| Q17. Direct recall cost about US$10M (Deloitte survey, 2010); average significant claim about US$9.5M (insurer report, 2017) | [Food Dive](https://www.fooddive.com/news/more-than-money-what-a-recall-truly-costs/426855/); [Insurance Journal](https://www.insurancejournal.com/news/national/2017/12/06/473309.htm) | 2016; 2017-12-06 / 2026-12-20 | Search summary; old, food-weighted |
| Q18. EU: accidents notified through the Safety Business Gateway without undue delay from knowledge; importer or responsible person where the manufacturer is outside the EU. Article 9 complaint register is from memory | [Commission guidance C/2025/6238](https://eur-lex.europa.eu/eli/C/2025/6238/oj/eng); [Regulation (EU) 2023/988](https://eur-lex.europa.eu/eli/reg/2023/988/oj/eng) | 2025; 2023 / 2026-12-20 | Search summary for the guidance; regulation text **not readable** in three fetches |
| Q19. Canada: report within two days of awareness, follow-up in ten; six firms inspected 2018–2019, industry "sometimes failing to assess complaints" | [Health Canada enforcement report](https://www.canada.ca/en/health-canada/services/consumer-product-safety/reports-publications/industry-professionals/enforcement-summary-report/mandatory-reporting-2018-2019.html); [CCPSA s.14](https://laws-lois.justice.gc.ca/eng/acts/C-1.68/section-14.html) | 2019 / 2026-12-20 | Enforcement report read; statute timing from search summary; non-random sample of six |
| Q20. Use analytics to track incidents, complaints and returns; firms liable for "actual or presumed knowledge" | [Morrison Foerster](https://www.mofo.com/resources/insights/250528-proactivity-in-product-safety-best-practices-for-compliance) | 2025-05-28 / 2026-12-20 | Law-firm commentary; page read |
| Q21. Review online reviews, social media and call-centre reports | [Foley presentation](https://www.foley.com/wp-content/uploads/2024/01/Consumer-Product-Safety-Act-Swanholt-McGaver-Sikora.pdf); [Venable toolkit 2026](https://books.venable.com/advertising-law-tool-kit/2026/66-67) | 2024-01; 2026 / 2026-12-20 | Search summary |
| Q22. AI is analysing complaints, reviews, call logs and CRM data in real time; names no vendor; no warning about created knowledge | [Husch Blackwell](https://www.productlawperspective.com/2026/03/how-ai-is-revolutionizing-product-safety-essential-insights-for-navigating-risks-recalls-and-regulations/) | 2026-03-26 / 2026-12-20 | Law-firm commentary; page read |
| Q23. Internal incident list held discoverable; no self-critical-analysis shield; investigations should be run to preserve privilege | [Davis v. Ryobi](https://law.justia.com/cases/federal/district-courts/new-york/nyedce/2:2016cv06882/396278/38/); [Snell & Wilmer](https://www.swlaw.com/assets/pdf/news/2014/07/24/Self-CriticalAnalysisPrivilege_McOmber.pdf); [Covington](https://www.cov.com/-/media/files/corporate/publications/2016/06/internal_investigations_involving_product_safety_issues.pdf) | 2018; 2014; 2016 / 2026-12-20 | Cases are search summary; Covington PDF read in part. No source addresses AI flags |
| Q24. Stethy poster: Zendesk and Salesforce feeds, 100% of inbound, 150 hazards in 10,000 complaints, 149 found against 138 by five reviewers, 28 hours to 11 seconds | [ICPHSO 2026 poster](https://cdn.ymaws.com/icphso.org/resource/resmgr/2026_annual/am26_presentations/ai_triage_for_substantial_pr.pdf) | 2026-02-23 to 26 / 2026-12-20 | Vendor poster, PDF read; unaudited; no customer named; an author is also affiliated with Roche |
| Q25. Stethy sells life-science AI automation with adverse-event detection; Roche named; consumer products not listed; about 6 staff, founded 2018 | [stethy.co](https://stethy.co/); [BounceWatch](https://bouncewatch.com/company/stethy) | Undated / 2026-12-20 | Vendor site read; headcount from third-party profile, search summary |
| Q26. Zalando classifier live in 23 markets; trained on about 12,700 comments; five times more cases, ten times fewer irrelevant | [arXiv 2210.14363](https://ar5iv.labs.arxiv.org/html/2210.14363) | 2022-10 (inferred from identifier) / 2026-12-20 | Company paper; self-reported; page read |
| Q27. Zendesk classifies every ticket by intent; custom intents in early access from January 2025; quality depends on examples; AI agents cannot detect them | [Zendesk custom intents](https://support.zendesk.com/hc/en-us/articles/9882930657050-Announcing-custom-intent-categories-for-intelligent-triage); [About intelligent triage](https://support.zendesk.com/hc/en-us/articles/4964463770650-About-intelligent-triage) | 2025 / 2026-12-20 | Search summary; general availability not confirmed |
| Q28. Dafety: dashboard on CPSC, hospital injury and recall data; US$775 a month or US$8,000 a year | [dafety.com](https://www.dafety.com/) | 2026 / 2026-12-20 | Vendor site read |
| Q29. OmniAI: models flag choking, fire and battery risks in seller listings, descriptions and reviews | [OmniAI solutions page](https://getomni.ai/solutions/product-safety-and-compliance) | Undated / 2026-12-20 | Search summary; vendor claim |
| Q30. Hear.ai flags "severe issues" in calls for a food manufacturer; 50% faster resolution | [Case study](https://www.casestudies.com/company/hear/case-study/leading-consumer-food-manufacturer-customer-case-study) | Undated / 2026-12-20 | Vendor case study read; customer unnamed |
| Q31. IQVIA Vigilance Detect finds adverse events in call audio, CRM logs, emails and social media | [IQVIA](https://www.iqvia.com/en-gb/solutions/safety-regulatory-compliance/safety-and-pharmacovigilance/iqvia-vigilance-platform/iqvia-vigilance-detect) | Undated / 2026-12-20 | Search summary; pharma only |
| Q32. Revuze Alerts: review alerts by keyword, rating or negative text | [Revuze](https://www.revuze.it/ecommerce-alerts/) | Undated / 2026-12-20 | Search summary |
| Q33. Sedgwick runs recalls and can mobilise within 24 hours; no monitoring product found | [Sedgwick](https://www.sedgwick.com/product-recall/consumer-product/) | Undated / 2026-12-20 | Search summary; absence after one search |
| Q34. Amazon monitors its store with machine learning and experts and listens to customer feedback | [About Amazon UK](https://aboutamazon.co.uk/news/policy-news-views/how-amazon-is-improving-product-safety) | 2024-02-15 / 2026-12-20 | Company post read; no detail on reviews or on passing signals to brands |
| Q35. Section 15(b) reporting portal information-collection notice | [Federal Register 2026-25812](https://www.federalregister.gov/documents/2026/12/18/2026-25812/agency-information-collection-activities-proposed-collection-comment-request-consumer-product-safety) | 2026-12-18 / 2026-12-20 | **Not read**: blocked. Should hold yearly report counts |
| Q36. Amazon Customer Feedback interface gives review insights with snippets at product level, weekly | [Amazon SP-API docs](https://developer-docs.amazon.com/sp-api/docs/customer-feedback-api) | 2024 / 2026-12-20 | Search summary; Walmart not checked |
| Q37. Classifier on Amazon baby-product reviews: 66% precision in top 50; flagged hazards before recall for 45% of recalled products | [arXiv 1805.09772](https://arxiv.org/abs/1805.09772) | 2018 / 2026-12-20 | Search summary; academic |
| Q38. CPSC plans to draw on social media, online reviews and import records; firms may "face scrutiny sooner" | [Morrison Foerster](https://www.mofo.com/resources/insights/251023-cpsc-modernizes-with-ai-raising-new-compliance-risks) | 2025-10-23 / 2026-12-20 | Law-firm commentary; page read; gives no advice to monitor own reviews |
| Q39. CPSC staff AI use cases include a "National Product Safety Intelligence System"; reviews and social media not named | [CPSC AI use cases](https://www.cpsc.gov/s3fs-public/CPSC-AI-Use-Cases_FINAL.pdf) | 2026-09-30 / 2026-12-20 | Staff document, PDF read by keyword; not Commission-approved |
| Q40. Hunters' entries and claims for this idea | [Sampled review](../sources/2026-12-20-decision-hunt-notes/round-1-sampled-review.md); [failed automation](../sources/2026-12-20-decision-hunt-notes/round-1-failed-automation.md); [thresholds at volume](../sources/2026-12-20-decision-hunt-notes/round-1-thresholds-at-volume.md) | 2026-12-20 | Internal notes; largely snippet-based |
| Q41. Active scope and existing ideas | [DECISIONS.md](../../../DECISIONS.md); [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md) | 2026-12-16 to 19 / 2026-12-20 | Internal |

## Implications

- The idea is the first of the decision-hunt candidates here to pass the incumbent test, though narrowly. It should not be carried forward on the penalty story.
- Whether to add it depends first on a scope decision, then on the ten-call test.
- If pursued, the first design question is the reviewed-record register and what counsel will accept in it, not the classifier.

## Open questions

- How many flagged items would a brand see per week, and can a safety team work that queue inside five days?
- Do in-house counsel block or sponsor a timestamped flag record?
- Has any firm been penalised where the only knowledge was unread customer contacts? The Costco case with 60 complaints and the Spectrum Brands court ruling surfaced in search but were not opened.
- What does the Recall Handbook say on monitoring, and how many Section 15(b) reports arrive each year? Both sources blocked fetching.
- Does Stethy have any consumer-product customer?
- Can marketplace review text be obtained lawfully at full coverage?
