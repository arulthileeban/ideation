# Round 1 — decades-old automation failures ("long needed")

- Date: 2026-12-20
- Lens: judgment decisions that expert systems, rules engines, keyword filters or classic ML tried and failed to automate over 10–40 years.
- Assumption given by the brief: model accuracy is ignored. Only the problem, the exact decision, the buyer and the incumbents are judged.
- Status: working notes, not a report. Nothing here is a shortlist decision.
- Source quality: **every web source below is snippet-only** (read through search-result summaries, not the full page), except the one marked *fetched*. Verify before citing in a dated report.
- Kill codes (from the brief): K1 incumbent already decides; K2 really a rule or threshold; K3 inputs are perception or locked in another vendor's system; K4 payer already wins or pain is rare/undocumented; K5 a hosted LLM does equally well; K6 buyer too small or fragmented.

## 1. Brainstorm (40 candidates)

"Pre" = result of a first pass from prior knowledge (estimate, unsourced unless section 2 covers it). **S** = taken into the searched pre-screen in section 2.

| # | Domain | Buyer | Exact typed decision | History of failed automation | Volume (estimate) | Who decides today | Inputs / owner | Pre |
|---|---|---|---|---|---|---|---|---|
| 1 | Process safety (change control) | Refineries, chemical plants under OSHA PSM / EPA RMP | Per work order, purchase substitution or storeroom issue: replacement-in-kind, or a change that needs MOC? (yes / no / abstain) | PSM rule since 1992 exempts "replacement in kind"; MOC software only tracks changes someone already declared; CSB bulletin 2001 on unrecognised change | Thousands of work orders per site per month | Planner ticks a box; default "in kind" | Work-order text, part specs, MOC log; all the plant's own CMMS/ERP | **S** |
| 2 | Credit reporting | Large furnishers (banks, auto lenders, servicers, debt buyers), bureaus | Per indirect dispute (ACDV): auto-verify, auto-correct, frivolous, or needs a human investigation | e-OSCAR dispute codes since the 1990s; "parroting" criticised by NCLC ("Automated Injustice", 2009 and redux) and CFPB for 15 years | Millions per year industry-wide; surging with AI-written disputes | Offshore agents matching fields; batch auto-verify | ACDV code, free text, attachments, account notes; furnisher-owned, received via e-OSCAR | **S** |
| 3 | AppSec / product security | PSIRTs of software and device makers selling in the EU | Per support ticket, bug report or crash report: is this a security vulnerability or exploitation report? (yes / no / score) | Security-bug-report classifiers studied since ~2010; Microsoft published its own in 2020; never a product | All tickets and issues, 10^4–10^7 per year per firm | Whoever triages the queue; security reports mislabelled as ordinary bugs | Ticket and issue text; the firm's own Jira/Zendesk | **S** |
| 4 | Medical-device quality | Device makers with field service fleets | Per service record: is this a complaint, and a potential reportable event? | 21 CFR 820.198 requires it since 1996; keyword and decision-tree screens; recurring FDA 483 item | 10^5–10^6 service records per year at large makers | Technician checkbox or regional quality staff | Service notes in the maker's own FSM/CRM | **S** |
| 5 | Product safety | Consumer-product brands, retailers, marketplaces | Per review, return reason or support contact: does it describe a safety incident (fire, burn, injury, choking)? | "Smoke word" lists and review-mining research since 2012–2019; firms still use keyword lists | Millions of contacts per year per large brand | Call-centre agent or nobody | Support tickets (own), reviews (partly on retailer sites) | **S** |
| 6 | Aviation briefing | Airlines, EFB and dispatch vendors | Per NOTAM per flight: relevant or not | Q-code rule filters; ICAO digital NOTAM stalled for 15+ years; NTSB criticism 2018 | Tens of NOTAMs per flight, every flight | Pilot skims the pack | NOTAM feed (public) plus flight plan | **S** |
| 7 | Field safety | Contractors, utilities | Per pre-task hazard form: adequate for the task described? | "Pencil-whipping" complaint for decades; checklists | Millions of forms per year | Supervisor signs without reading | Form text, own EHS system | **S** |
| 8 | Safety reporting | Large industrial employers | Per near-miss narrative: serious-injury-or-fatality potential? | Decision trees since ~2010 (DEKRA, Mercer ORC); manual tagging | 10^3–10^5 reports per year per firm | Safety analyst, inconsistently | Incident text in EHS suite | **S** |
| 9 | Nuclear | Nuclear plant operators | Per condition report: significance and routing | Daily screening committees since the 1980s; INL research | 5,000–10,000 per unit per year | Screening committee | CAP database, operator-owned | **S** |
| 10 | Government records | Agencies holding classified records | Per page: release, exempt or refer | PIDB has asked for automation since ~2012; expert-system pilots | ~140M-page DoD backlog | Human reviewers | Classified records on closed networks | **S** |
| 11 | Ocean cargo | Container lines | Per booking description: undeclared dangerous goods? | Keyword libraries since ~2011 | Millions of bookings | Rules plus analysts | Booking text, carrier-owned | **S** |
| 12 | Maintenance data | Asset-heavy plants | Per work order: failure / problem code | CMMS failure codes unusable for decades; NIST Technical Language Processing | 10^4–10^6 per year | Technician picks "other" | CMMS text | **S** |
| 13 | Identity security | Enterprises with PAM | Per admin command in a privileged session: risky or not | Sessions recorded, never reviewed; regex rules | Millions of commands | Nobody | PAM vendor's recordings | **S** |
| 14 | Process operations | Refineries, power plants | Per shift-log entry: unresolved abnormal state not carried forward? | Texas City 2005, Buncefield; ASM Consortium guidance 2011 | Hundreds of entries per day per site | Nobody | Logbook vendor system | **S** |
| 15 | Tax | Manufacturers' tax departments | Per AP invoice line: accrue use tax or exempt? | Tax decision matrices by GL code; reverse audits | Millions of lines | Matrix default | ERP data | **S** |
| 16 | Building permits | City building departments | Per plan sheet: code-compliant? | Fenves decision tables 1966; CORENET 1995 | High | Plan reviewers | Drawings (perception) | Kill K1, K3: many 2023–26 start-ups (plan-check AI); drawings are perception |
| 17 | Trade finance | Banks | Per letter-of-credit presentation: discrepant? | Expert systems for UCP checking since the 1980s | Millions | Document checkers | Trade documents | Kill K1: several funded vendors do exactly this |
| 18 | E-discovery | Law firms | Privileged or not | Keywords, then TAR | Huge | Contract reviewers | Review platform | Kill K1 |
| 19 | E-comms surveillance | Broker-dealers | Per message: conduct risk? | Lexicons since ~2003 with very high false-positive rates | Huge | Compliance analysts | Archive vendor | Kill K1: crowded, plus LLM start-ups |
| 20 | Access reviews | SOX-regulated firms | Per entitlement: appropriate? | Rubber-stamping since 2002 | Huge | Managers | IGA vendor | Kill K1: IGA suites ship recommendations |
| 21 | Static analysis | Embedded and safety-critical software teams | Per finding: true positive or justified deviation? | False-positive complaint since the 2000s | Huge | Developers | Analyzer output | Kill K1: analyzer vendors and many 2024–26 start-ups ship auto-triage |
| 22 | DLP | Enterprises | Does this text contain sensitive data? | Regex DLP false positives for 20 years | Huge | Rules | Content streams | Kill K1 |
| 23 | Clinical coding / cancer registry / death certificates | Hospitals, registries | Code assignment or reportability | Computer-assisted coding since the 1990s; ACME/MICAR since 1968 | Huge | Coders | EHR | Kill K1, K3, K6 |
| 24 | Drug-interaction alerts | Hospitals | Suppress or show alert | CDS alert fatigue since the 1990s | Huge | Overridden by default | EHR vendor | Kill K3: logic sits inside the EHR; near a ruled-out area |
| 25 | Records retention (email) | Agencies, corporations | Per item: record of lasting value? | Auto-classification failed for 20 years; NARA Capstone is the crude role-based default | Huge | Role-based default | Mail platform | Kill K1 (unsearched, from prior knowledge): platform trainable classifiers and retention auto-labelling |
| 26 | Archival sensitivity review | Departments transferring born-digital records | Per document: sensitive? | Research since ~2012 | Large | Close everything by default | Closed networks | Near-variant of Gemini #4 (FOIA exemptions); government buyer builds in-house (see #10) |
| 27 | Opioid suspicious orders | Drug distributors | Per order: suspicious? | Thresholds since 1971 | Millions | Threshold plus investigator | Structured orders | Kill K2 |
| 28 | Insurance subrogation | P&C carriers | Per claim: recovery potential? | Missed-subrogation rules | Millions | Adjuster | Claim notes | Kill K1 |
| 29 | Commercial underwriting appetite | Carriers, MGAs | In appetite? | 1980s underwriting expert systems | Millions | Underwriter | Submissions | Kill K1: crowded since 2020 |
| 30 | Bank complaint identification | Banks | Is this contact a regulatory complaint? | Keyword spotting | Huge | Agent | Speech/chat vendor | Kill K1 |
| 31 | OSHA recordability | Employers | Recordable or first aid? | Wizard decision trees | Millions | Safety clerk | EHS suite | Kill K2 |
| 32 | Hospital recall matching | Hospitals | Does this recall hit our inventory? | Manual matching | Thousands | Materials staff | Recall services | Kill K1, K2 |
| 33 | Warranty claims | Auto OEMs, dealers | Claim narrative valid? | Text mining since TREAD Act 2000 | Millions | Claim analysts | DMS vendors | Kill K1, K3 |
| 34 | Court e-filing | Courts | Accept or reject filing | Clerk review | Millions | Clerks | Court vendor | Kill K1 |
| 35 | Engineering change classification | Device, pharma, aerospace makers | Major or minor change; new submission needed? | Flowcharts | Hundreds–thousands per firm per year | Regulatory staff | PLM | Kill K5: low volume, a hosted LLM suffices |
| 36 | Fire-system inspection deficiencies | Fire contractors, AHJ portals | Per deficiency line: impairment, critical or non-critical | NFPA tables applied by hand | Millions | Technician | Reporting portals | Kill K6, K2: fragmented buyers, table lookup once structured |
| 37 | Driver vehicle inspection reports | Truck fleets | Out-of-service defect? | Paper DVIRs | Millions | Mechanic | Telematics vendor | Kill K3; same shape as the failed MEL idea |
| 38 | Export red flags | Electronics distributors | Per order: diversion red flags? | BIS red-flag list since the 1990s; only name screening is automated | Millions | Rarely done | Needs outside ownership data | Kill K3; near Gemini #3, #13, #17 |
| 39 | Work-request gatekeeping | Plants | True priority of a work request | Priority inflation complaint | Large | Daily meeting | CMMS | Kill K1 (CMMS vendors' AI; see #12) |
| 40 | Library copyright status | Research libraries | Public domain or not | Manual review programmes since 2008 | 10^5 volumes | Trained reviewers | Catalogues | Kill K6 |

## 2. Pre-screen log (15 searched)

| # | Candidate | Searches run | What turned up | Verdict |
|---|---|---|---|---|
| 1 | MOC replacement-in-kind gate | 4 | No product found that decides in-kind vs change on work orders. CMMS AI (Tractian, Fiix, MaintainX, UpKeep, ServiceChannel) targets equipment health and work-order handling. Oracle's Component Replacement Assistant is PLM, not plant MOC. Vinkey (article dated 2026-04-15, *fetched*) calls it a human judgment and says the label becomes "a shortcut label instead of a real decision". CSB's 2001 bulletin names "not in kind" replacement as an MOC trigger; a practitioner newsletter describes a near-fatal wrong-part-in-storeroom case. OSHA citation frequency for MOC was **not found**. | **Survives** |
| 2 | Credit-dispute (ACDV) gate | 5 | Pain is heavy and current: CFPB orders against Equifax ($15M, Jan 2025), American Honda Finance (Jan 2025), TD Bank (Sep 2024); a 2023 order faulted a collector for closing ~30% of indirect disputes with no human. CFPB complaints about credit reporting reached ~5.8M in 2025; CFPB says credit-repair firms flood the system with AI-written disputes; FCRA suits up 37.4% Jan–Nov 2025 (WebRecon). Incumbents: PMG Case Central (workflow), a vendor blog from "sei", Digiqt marketing page with target-only benchmarks, e-OSCAR's own API. No funded start-up found that makes the investigate-or-not call. Annual ACDV volume **not found**. | **Survives** |
| 3 | Security-report intake gate (CRA) | 2 | CRA Article 14 reporting went live 2026-09-11: 24-hour early warning after "becoming aware" of an actively exploited vulnerability. A law-firm note gives the Friday-afternoon support-ticket example. Search surfaced only research classifiers (2019–2025 papers; Microsoft's own study), no product. HackerOne and similar cover the disclosure channel, not ordinary support and bug queues. | **Survives**, weaker |
| 4 | Device service record → complaint gate | 2 | Medtronic ran a pilot with FDA and MDIC from Sep 2023 (in-house). USDM case study: a patient-monitor maker built a model mirroring its decision tree to sort service records into potential complaints. TCS and Tata Elxsi sell agentic complaint handling as services. FDA warning letter to Avertix (Sep 2025) cites 820.198. No packaged product for the service-record gate was surfaced; named QMS vendors were not confirmed either way. | **Survives**, incumbent risk medium |
| 5 | Product-safety incident signal | 4 | Enforcement is sharp: first prison sentences for executives (Gree, 2025); Royal Sovereign guilty plea admitting it knew from consumer complaints (Aug 2025); BJ's $9M as a retailer; Daikin $8.5M. One vendor, OmniAI, sells review-based hazard flagging to e-commerce. No brand-side tool for support contacts found. CPSC itself is building AI hazard detection (FY26 use cases). | **Survives**, weakest |
| 6 | NOTAM relevance | 1 | The Weather Company Smart NOTAMs (Sep 2025), ForeFlight ClearNOTAMs (2026), Jeppesen rule filters, skybook, EUROCONTROL AI prioritisation project. | Kill K1 |
| 7 | Pre-task hazard form adequacy | 1 | VelocityEHS AI Hazard Analyzer (Oct 2025) scores JSA quality; NSC Safe Work Plan app; Sitemate, HammerTech, SafetyCulture. | Kill K1 |
| 8 | SIF-potential tagging | 1 | VelocityEHS "AI PSIF Insights" (2025-07-01) does exactly this; DEKRA expert system. | Kill K1 |
| 9 | Nuclear condition-report screening | 1 | Nuclearn (patent US11853915, on-premise), INL MIRACLE, NEI CAP Intelligent Advisor (2023), 60+ AI deployments across the US fleet per ScottMadden. | Kill K1 |
| 10 | Declassification review | 1 | State Department's machine-learning declassification programme (pilot Oct 2022, now permanent); Pentagon AI pilot (Oct 2026); PIDB CY2025 report. Agencies build in-house. | Kill K1, K6 |
| 11 | Undeclared dangerous goods | 1 | World Shipping Council Cargo Safety Program (Sep 2025) with National Cargo Bureau AI screening, >70% of TEU capacity; ZIMGuard; Hapag-Lloyd. | Kill K1 |
| 12 | Work-order failure coding | 1 | IBM Maximo Work Order Intelligence (MAS 9.0) recommends failure codes; IBM Work Order Advisor. | Kill K1, K3 |
| 13 | Privileged-session command review | 1 | KeeperAI, Teleport session analysis, Border0, 12Port, Delinea all ship it. | Kill K1 |
| 14 | Shift-log follow-up | 1 | iFactory and Tulip market AI log analysis; Honeywell and Enablon own the logbooks. The decision itself is fuzzy. | Kill K1, K3 |
| 15 | Use-tax accrual | 1 | Avalara AvaTax for Accounts Payable with an AI agent; Vertex; Dynamics 365 option. | Kill K1 |

Pattern (opinion): wherever the text lives inside a suite that one vendor owns (EHS, CMMS, PAM, EFB), that vendor shipped the classifier in 2025–2026. The survivors are decisions that sit *between* systems or that no suite owner is paid to make.

## 3. Top 5, ranked

### 1. Replacement-in-kind gate for plant maintenance and purchasing — `outside` (physical-adjacent)

- **Pitch:** flag the work orders, part substitutions and storeroom issues that are really unreviewed changes, before the work is done.
- **Buyer:** process-safety and reliability managers at refineries and chemical plants covered by OSHA PSM and EPA RMP (estimate: more than 10,000 US facilities; unsourced here).
- **Typed decision:** per work order or substitute part → `in-kind` / `change, needs MOC` / `abstain`, with a score.
- **Why not done today:** MOC software starts only after a person declares a change. The in-kind call is a tick-box by a planner or buyer on every job, and it defaults to "in kind". Reading every work order against the equipment spec was never affordable.
- **Inputs:** work-order text, material master, equipment data sheets, past MOC records. All belong to the plant.
- **Why a cheap typed model matters:** every work order and requisition is scored; plants often keep CMMS data on-premise; a pinned model with an abstain path suits an audited PSM element.
- **Evidence:**
  - OSHA 1910.119(l) exempts only "replacement in kind"; practitioner account of a wrong part in a storeroom causing a near-fatal MOC failure — [PSM Report](https://psmreport.substack.com/p/management-of-change-replacement) (undated in snippet; captured 2026-12-20).
  - CSB safety bulletin lists "not in kind" replacement as a change that must be managed — [CSB bulletin](https://www.csb.gov/assets/1/20/moc082801.pdf) (2001-08).
  - Vendor article says the in-kind label becomes "a shortcut label instead of a real decision" — [Vinkey](https://vinkey-website.pages.dev/en/knowledge/change/replacement-in-kind-vs-management-of-change) (2026-04-15, *fetched*).
  - CSB lists MOC deficiencies in Williams Geismar and Honeywell Geismar investigations — [CSB MOC page](https://www.csb.gov/management-of-change/) (captured 2026-12-20).
- **Incumbents checked:** Sphera, Enablon, Intelex (no AI change-detection surfaced); Tractian, Fiix, MaintainX, UpKeep, ServiceChannel, IBM Maximo (work-order AI, not MOC); Oracle Component Replacement Assistant (PLM only); Vinkey (no automation claimed).
- **Biggest doubt:** the miss is rare and shows up only after an accident or audit, so the payer may not feel it (K4). A second doubt: part of the call is a spec comparison that becomes a rule once the material master is clean (K2).

### 2. Investigate-or-verify gate for credit-report disputes — `outside`

- **Pitch:** decide, for each dispute a lender receives from the bureaus, whether it can be answered from records, is a frivolous repeat, or needs a real investigation.
- **Buyer:** large data furnishers (card issuers, auto lenders, mortgage servicers, debt buyers); second, the three bureaus.
- **Typed decision:** per ACDV → `auto-verify` / `auto-correct` / `frivolous or duplicate` / `human investigation`, with a score and abstain.
- **Why not done today:** disputes arrive as a two-digit code plus free text and attachments. Volume forced a crude default: match fields against the system of record and reply "verified". Regulators have called that unreasonable for over a decade, and AI-written disputes are now multiplying the load.
- **Inputs:** ACDV record, attachments, account history and notes. Furnisher-owned; delivered through e-OSCAR, which now has an API.
- **Why a cheap typed model matters:** very high volume at cents-per-item budgets; consumer financial data that many furnishers will not send out; a pinned, auditable model helps show a "reasonable investigation" policy.
- **Evidence:**
  - CFPB fined Equifax $15M; process described as almost entirely automated — [CFPB action](https://www.consumerfinance.gov/enforcement/actions/equifax-inc-and-equifax-information-services-llc/) (2025-01).
  - Orders against American Honda Finance and TD Bank — [Honda order](https://files.consumerfinance.gov/f/documents/cfpb_american-honda-finance-corp-consent-order_2025-01.pdf) (2025-01); [TD order](https://files.consumerfinance.gov/f/documents/cfpb_td-bank-na-consent-order_2024-09.pdf) (2024-09).
  - A collector closed ~30% of indirect disputes with no human involvement — [JD Supra](https://www.jdsupra.com/legalnews/cfpb-orders-medical-debt-collection-2034594/) (2023).
  - ~5.8M credit-reporting complaints in 2025, about double 2024 — [Orrick](https://infobytes.orrick.com/2026-04-10/cfpb-reports-complaint-volume-doubled-in-2025-citing-surge-in-credit-reporting-disputes/) (2026-04-10).
  - CFPB cites mass AI-generated disputes from credit-repair firms — [ABA Banking Journal](https://bankingjournal.aba.com/2026/12/cfpb-reports-sharp-rise-in-credit-reporting-complaints-outlines-changes/) (2026-12).
  - FCRA filings up 37.4% Jan–Nov 2025 — [American Banker](https://www.americanbanker.com/news/surge-in-credit-report-lawsuits-has-banks-credit-agencies-scrambling) (date not in snippet).
  - Furnisher survey (129 respondents): most want better technology before relying on AI — [PMG](https://pmg.net/wp-content/uploads/PMG-FF-Dispute-Mgmt-02-10-25.pdf) (2025-02-10).
- **Incumbents checked:** PMG Case Central (case workflow); e-OSCAR API; sei (blog only); Digiqt (marketing page, targets not results); consumer-side tools (Kikoff, DisputeAI) sit on the other side. No funded start-up found making this call.
- **Biggest doubt:** auto-verifying is the very practice the CFPB punishes, so buyers may only accept a model that routes *to* humans, which adds cost instead of removing it. Also, enforcement appetite in 2026 is unclear, and big furnishers or their outsourcers may build this in-house.

### 3. Security-report intake gate across support and bug queues — `ai-appsec`

- **Pitch:** catch the vulnerability or exploitation report that arrives as an ordinary support ticket or bug, and start the reporting clock on purpose.
- **Buyer:** product-security teams (PSIRTs) at software, IoT and industrial-equipment makers that sell in the EU.
- **Typed decision:** per ticket, issue or crash report → `security-relevant` yes / no / score; second label `evidence of active exploitation` yes / no / abstain.
- **Why not done today:** security teams watch the disclosure inbox and bounty platform. The other queues are triaged by support staff and developers, who mislabel security reports. Research classifiers have existed since about 2010 and Microsoft built one internally, but nobody productised it.
- **Inputs:** ticket and issue text in the maker's own Zendesk, Jira, GitHub or similar.
- **Why a cheap typed model matters:** every ticket is scored; tickets hold customer data and unreleased vulnerability detail; it can run inside the firm's network.
- **Evidence:**
  - CRA reporting live from 2026-09-11; 24-hour early warning after becoming aware — [European Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) (captured 2026-12-20).
  - Law-firm example of a Friday support report making a Monday notification late — [CMS](https://cms.law/en/aut/legal-updates/cra-reporting-obligations-the-24-hour-clock-is-ticking-but-when-does-it-start) (2026).
  - Security reports are often misclassified as ordinary bugs — [arXiv 2504.21037](https://arxiv.org/html/2504.21037v1) (2025-04).
  - Microsoft's own classifier on bug titles with noisy labels — [Microsoft Learn](https://learn.microsoft.com/en-us/security/engineering/identifying-security-bug-reports) (date not confirmed).
- **Incumbents checked:** HackerOne (disclosure channel and CRA guidance), ManageEngine (CRA content), help-desk "intent" features (generic; not checked in depth). No dedicated product surfaced.
- **Biggest doubt:** K5. A hosted LLM, or the help desk's own custom-intent classifier, can do this; volume and privacy are only a modest reason for a cheap local model. The legal trigger (actively exploited) is also narrow, and small firms are exempt from fines on the 24-hour deadline.

### 4. Service-record-to-complaint gate for medical-device makers — `outside`

- **Pitch:** read every field-service record and decide whether it is a complaint and a possible reportable event.
- **Buyer:** quality and post-market heads at device makers with large installed bases (imaging, monitoring, lab, infusion).
- **Typed decision:** per service record → `complaint` yes / no; `potential reportable event` yes / no / abstain.
- **Why not done today:** the rule has required it since 1996. Service volume dwarfs complaint staff, so firms rely on a technician checkbox or keyword screens, and FDA keeps citing the gap.
- **Inputs:** service notes and parts used, in the maker's own service system.
- **Why a cheap typed model matters:** pinned weights are easier to validate under quality-system rules; records can hold patient data; hundreds of thousands of records a year.
- **Evidence:**
  - 21 CFR 820.198 text — [Cornell LII](https://www.law.cornell.edu/cfr/text/21/820.198).
  - Maker built a model mirroring its decision tree to sort service records into potential complaints — [USDM case study](https://www.usdm.com/resources/case-studies/complaint-processing-enhanced-by-ai-in-medical-device-manufacturing) (date not in snippet; vendor claim).
  - Medtronic complaint-automation pilot with FDA from Sep 2023 — [MDIC](https://mdic.org/resources/case-study-advanced-complaint-handling-automation-at-medtronic/).
  - Warning letter citing 820.198 — [FDA, Avertix](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/avertix-medical-inc-711080-09032025) (2025-09-03).
- **Incumbents checked:** Medtronic (in-house), USDM and TCS and Tata Elxsi (services), ComplianceQuest (content). Veeva, IQVIA, Pega and Salesforce were searched by name but nothing was confirmed either way.
- **Biggest doubt:** K1. The largest makers already build this with integrators, and it is one feature away for the QMS vendors. It also sits close to Gemini's pick #7, though the decision differs (intake gate, not write-up check).

### 5. Safety-incident signal gate for consumer-product contacts — `outside` (physical-adjacent)

- **Pitch:** flag every customer contact, return reason or review that describes a fire, burn, injury or similar, so the firm knows what it "knew" and when.
- **Buyer:** product-safety and legal teams at consumer-product makers, importers and large retailers.
- **Typed decision:** per contact → `safety incident` yes / no / score, plus hazard type.
- **Why not done today:** agents work from keyword lists, and reviews on retailer sites are rarely read at all. Late-report cases show firms held the complaints for months without connecting them.
- **Inputs:** support tickets and returns (own); reviews (partly on third-party sites).
- **Why a cheap typed model matters:** millions of contacts and reviews per year. Otherwise the case is weak.
- **Evidence:**
  - Guilty plea: firm knew from consumer complaints and did not report — [DOJ](https://www.justice.gov/opa/pr/new-jersey-company-pleads-guilty-and-agrees-restitution-and-civil-penalty-failing-report) (2025-08).
  - First prison sentences for executives under the CPSA — [Jones Day](https://www.jonesday.com/ja/insights/2025/07/landmark-enforcement-under-us-cpsa-leads-to-sentencing-of-corporate-executives-for-failure-to-report-product-hazards) (2025-07).
  - Retailer penalty of $9M — [Morrison Foerster](https://www.mofo.com/resources/insights/250910-air-conditioner-recall) (2025-09-10).
  - CPSC plans AI hazard detection of its own — [Morrison Foerster](https://www.mofo.com/resources/insights/251023-cpsc-modernizes-with-ai-raising-new-compliance-risks) (2025-10-23).
  - Review-mining research — [BU School of Public Health](https://www.bu.edu/sph/2019/08/05/ai-can-predict-product-recalls-from-customer-reviews) (2019-08-05).
- **Incumbents checked:** OmniAI (hazard flagging from reviews for e-commerce); help-desk AI intents (generic). No brand-side compliance product found.
- **Biggest doubt:** K5 and K1 together. Any help-desk AI or hosted LLM can tag "safety incident"; and flagging more incidents creates legal knowledge that some firms would prefer not to have.

## 4. Notes for the next round

- Not found and worth a primary source: annual ACDV volume; how often OSHA cites 1910.119(l); whether any QMS vendor ships a service-record complaint gate.
- Scope: only #3 fits an active space (`ai-appsec`). #1 and #5 are physical-adjacent text decisions, not perception. #2 and #4 are outside both spaces.
- No candidate in this lens is clean. #1 and #2 are the only two where no one was found making the decision at all.
