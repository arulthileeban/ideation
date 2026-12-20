# Working notes: vetting the Medicare Advantage grievance and coverage-request misclassification gate

- **Date:** 2026-12-20
- **Report:** [The MA grievance gate does not survive vetting](../../reports/2026-12-20-vet-ma-grievance-gate.md)
- **Method:** desk research only. No plan, vendor or regulator was contacted. Model accuracy was out of scope by instruction.

## How sources were read

- **Opened and read as text (CMS PDFs converted locally with `pdftotext`):**
  - CY 2025, 2024 and 2023 Part C and Part D Program Audit and Enforcement Reports.
  - Civil money penalty notices: California Physicians' Service (2024-03-21), UCare Minnesota (2023-12-06), CVS Health (2026-05-01), Group 1001 (2026-05-01).
  - Parts C & D Enrollee Grievances, Organization/Coverage Determinations, and Appeals Guidance, effective 2026-07-06 (§§ 30.1, 30.2, 40.13 and timeframe passages).
  - CMS 2021 ODAG audit training deck (universe list and "classification of requests" element).
- **Opened as web pages:** Authenticx (two pages), CallMiner health insurance page, Orvera (blog post and healthcare page), Mizzeto, Spearfish, Advantage Sentinel, Quisitive, Cognizant case study, CGI Federal blog, Reed Smith on the CY 2027 rule, CMS press release of 2026-04-02, CMS Program Audits page.
- **Snippet only (search result text, page not opened or blocked):** WilmerHale, BluePeak (404), Becker's (403), MedPAC March 2026, KFF, Sagility, Pega, ServiceNow, Newgen, ZeOmega, Beryl Institute listing for Authenticx, Observe.AI case studies, CallMiner/ResultsCX story, Aetna/University of Chicago project, eCFR and Federal Register (blocked by redirect), omb.report copies of the CMS-10717 protocols (403).
- **Not opened:** the current CMS-10717 protocol ZIP (a file download); the agenttech blog the hunter cited.

## Queries run (no personal information used)

1. CMS program audit enforcement report 2025 CDAG ODAG misclassified grievances
2. AI auto-detect grievances Medicare Advantage call transcripts vendor 2025 2026
3. CMS civil money penalty grievance coverage determination misclassified 2024 2025
4. Authenticx grievance detection Medicare Advantage
5. grievance call center AI classify coverage determination; Beacon, Inovaare, Convey, Pega, CallMiner
6. CallMiner / Verint / NICE / Observe.AI health plan grievances case study
7. start-up AI appeals and grievances health plans 2025 2026
8. CMS audit protocol ODAG CDAG call logs universe
9. "missed grievances" Medicare Advantage "100% of calls" (extended search; this one found Orvera, Mizzeto, Spearfish, Advantage Sentinel)
10. Inovaare / Beacon / Convey / HealthEdge / Pega auto-classify grievance appeal
11. Medicare Advantage contracts and parent organisations 2026
12. 2027 Star Ratings measures removed, complaints, appeals
13. Orvera grievance appeal intake classification
14. Guidance text on inquiry versus grievance classification
15. CMS-10717 protocol call logs removed
16. MA member-services call centre outsourcing, BPO, recordings ownership
17. Part C reporting requirements grievance counts
18. Advantage Sentinel, Claro, Level AI, Cresta, Observe.AI grievance detection
19. Observe.AI health plan grievances
20. Sagility, Firstsource, Cognizant, Conduent grievance identification
21. Pega, Beacon, Inovaare AI appeals grievances 2026
22. CMS monthly contract summary 2026 parent organisations

## Raw findings

### Rules

- Guidance § 30.1 (effective 2026-07-06): "Any communication from an enrollee must be reviewed on a case-by-case basis to determine how it should be categorized. The enrollee is not required to use any specific language". Plans "must determine whether the matter or the issue is a grievance, coverage request, appeal, or combination". Each issue is processed separately. "Plans should ensure that customer service representatives are trained to distinguish".
- § 30.1 note: a grievance misclassified as an appeal that reaches the independent review entity is dismissed and returned; the plan must tell the enrollee in writing.
- § 40.13: for a coverage request misclassified as a grievance, "The timeframe for processing the request begins on the date the request is received by the plan, not the date the plan discovers its error". "Plans are expected to audit their own coverage and grievance processes for the presence of errors".
- § 30.1 inquiry example: enrollee asks if something is covered, is told no, "does not complain", does not request it.
- § 30.1 coverage request example: enrollee "Calls requesting or indicating they want a drug, service, or item".
- Timeframes read in the guidance: grievance investigation "no later than 30 days of receipt of the request, or within 24 hours for expedited grievances"; MA standard prior organisation determination example "no later than 14 calendar days"; Part D standard redetermination 7 calendar days; Part D coverage determinations 72 hours standard and 24 hours expedited.
- § 30.2: plans must be "able to log or capture enrollees' grievances in a centralized location".

### Enforcement

- CY 2023 report: audits of 25 parent organisations. CDAG finding: "Coverage requests were misclassified and processed only as grievances. Staff did not recognize complaints about access to, or cost of, medications as coverage requests." CMP table: 2 of 19 violations in 15 CMPs were "Misclassification of Part D coverage requests".
- CY 2024 report: 39 audits of 36 parent organisations, 494 contracts, 87.6% of the Part C population. CDAG finding: "Coverage requests were misclassified or inappropriately dismissed". Causes listed: ePA configuration logic; internal processes "insufficient and/or not followed"; misread guidance. Tip: recognise coverage requests "that come in through electronic systems and/or the call center". CMPs: 14 actions, 18 violations, US$2,922,432 total; 2 violations were misclassification of Part D coverage requests. Seven program-audit CMPs ranged US$5,800 to US$285,476. The US$2,000,000 Centene penalty came from a financial audit.
- CY 2025 report: fewer audits because "A bid protest impacted CMS' program audit season". 14 CMPs, 18 violations, US$1.54 million. Violation types: cost sharing and provider payments (9), maximum out-of-pocket (6), low-income subsidy (2), Part D rejections from eligibility errors (1). No misclassification violation. Lesson 3 examples: "Appeals submitted by different prescribers were processed as second coverage determinations instead of redeterminations" and "Duplicate logic failures". Lesson 6: CMS weighs "whether a Sponsor's monitoring and auditing identified the failure". Largest CMP: CVS US$753,805 (cost sharing, financial audit).
- California Physicians' Service notice, 2024-03-21: US$30,160 total for two violations, one of them classification. "workflow document did not clearly require call center agents to initiate a coverage determination or appeal on behalf of an enrollee when received as part of a grievance". Second part: requests within 60 days of a denial processed as second coverage determinations.
- UCare notice, 2023-12-06: US$13,224. "front line staff failed to follow UCare's standard processes for identifying coverage determination or redetermination requests that were part of complaints or grievances". Found by a validation audit after a 2022 program audit.
- 2021 ODAG training deck: universes are Tables 1–5 (organisation determinations, reconsiderations, payment, effectuations, grievances) plus Table 6 for some dual plans. No call-log table. Classification element: up to 10 dismissed cases and up to 20 grievances, "Targeting quality of care, involve multiple issues, do not appear in organization determination and reconsideration universes, misclassified requests".
- The hunter's 2018 FAQ described a Part C call-log universe. That table is not in the 2021 list.

### Star Ratings

- Reed Smith, 2026-04-15, table of the CY 2027 final rule: removed for the 2029 Star Ratings are C28 Complaints about Health Plan, D02 Complaints about Drug Plan, C31 Plan Makes Timely Decisions about Appeals, C32 Reviewing Appeals Decisions, C24 Customer Service and others. Call-centre interpreter and TTY measures go for 2028.
- CMS press release, 2026-04-02: "Certain measures will be removed that focused on administrative processes and measures where plans perform similarly."
- My inference: the complaints measure counts complaints made to Medicare, and the appeals measures use independent-review data. Neither counts a grievance the plan never logged. No source checked says otherwise.

### Incumbents

- Orvera (CallBotics, LLC), blog 2026-08-15: its AI "reviews every conversation, applying consistent criteria to identify grievance language that reps may not flag", including "appeals language buried in longer calls". Says plans moving to 100% monitoring "find a measurable increase in documented grievances". No named customers. Healthcare page lists a post on classifying written grievance and appeal cases the same day.
- Spearfish (Columbus, Ohio): scores 100% of MA member calls; "warns on complaint patterns before they become formal CMS filings"; tracks "pre-grievance & pre-appeal patterns". No named customers.
- Mizzeto, Claro, blog 2026-06-12 titled "Most grievances start as calls that never got reviewed": "analyzes 100 percent of member interactions across languages"; scores CMS guideline compliance; "Call data stays with the plan". Does not explicitly claim grievance classification.
- Authenticx: "Monitor 100% of member interactions to surface compliance risk"; tunable "for Medicare Advantage, Medicaid, or commercial plans". Says MA plans using it saved 300 agent hours a month. A Beryl Institute listing (snippet) names a compliance use case covering "product quality complaints, appeals, and grievances".
- CallMiner health insurance page: no mention of grievances or Medicare. A CallMiner/ResultsCX story (snippet) describes separating real grievances from other complaint calls for a health insurer.
- Advantage Sentinel: sales and broker-side call compliance; grievances not named.
- Cognizant: generative "appeals & grievances categorization assistant" for a large not-for-profit insurer in New York, New Jersey and Connecticut; category, subcategory, priority; triage team from 20 to 5 FTEs; 90% accuracy; about US$1.4M saved over three years. Inputs are documents, emails and forms, not calls.
- Quisitive: appeal intake classification agent on Dynamics 365; "true appeal vs. non-appeal + type"; "Low-confidence items route to human review"; about 85% accuracy. Email and PDF only.
- Snippets: ServiceNow store app that classifies appeal or grievance submissions; Newgen appeals solution with case-type prediction; ZeOmega Jiva rules-driven A&G; Pega appeals and grievances with CMS universe reporting, Molina as a customer; Sagility SensAI automated call audits on a plan with more than 5 million members.
- Payers building in house (snippets): Aetna predictive Medicare grievance model with the University of Chicago; SCAN's AI call-centre revamp.
- CGI Federal, 2025-09-30: building for CMS an AI pilot that "aggregates, categorizes, and analyzes beneficiary complaints" inside HPMS.
- Not found by name: NICE, Verint, Cresta, Level AI, Balto, Uniphore, Inovalon, Gainwell, HealthEdge, TriZetto, Salesforce Health Cloud, Zelis, Availity, Convey, Inovaare, Beacon with a grievance-detection feature for calls. Absence in search is not proof of absence.

### Buyer and market

- MedPAC, March 2026 (snippet): in 2025, 5,492 plan options from 164 organisations, about 34.9 million enrollees.
- CMS 2024 report: 36 audited parent organisations held 87.6% of Part C enrolment.
- KFF (snippet): UnitedHealth and Humana together hold nearly half of enrolment.
- Budget for this specific control: not found.
- Call-centre outsourcing share: not found. Vendor pages show Conduent, Helpware, Fusion CX and Liveops sell MA member-services outsourcing. CMS 2025 report: "Delegation Does Not Transfer Accountability".

### Things I could not establish

- How many audited sponsors received a misclassification condition in each year (the reports list themes, not counts).
- Which 2024 CMP notices carried the two misclassification violations and their amounts.
- Whether the current CMS-10717 protocol differs from the 2021 training deck.
- Whether plans keep QA-corrected classifications in a usable form.
- The share of member calls handled by outsourcers and who holds the transcripts.
- Any named plan that bought a grievance-detection product.

## Housekeeping

- The shared scratch folder was also used by other vetting runs. One extracted file was overwritten by another run mid-task; I re-extracted the CMS guidance into a separate folder and re-read it before quoting.
