# Round 2 — Imputed-knowledge and reporting-clock duties

Date: 2026-12-20. Lens: regimes where an organisation is deemed to know what sits in its own unstructured text, a clock runs from that knowledge, and missing it costs money. Model accuracy is out of scope.

**Source marks.** `[F]` = page fetched and read. `[S]` = search-result snippet only; the page itself was not opened. `[M]` = from memory, not checked this round; treat as an estimate. All searches ran on 2026-12-20. Several primary pages (nhtsa.gov PDF, ecfr.gov, forconstructionpros.com) refused automated fetches, so most regulatory text here is `[S]` or `[M]`.

## Headline (opinion)

- The lens produces many regimes, but most are already served. Killed by a shipped product: TCPA opt-outs, HCBS/IDD shift notes, mortgage notices of error, insurer time-limit demands, OSHA recordability, Awaab's Law triage, DSA, pharmacovigilance, bank complaints.
- Two regimes survive with a stated deemed-knowledge rule, a live clock, real loss, and no established vendor found: **construction contract notice clauses** (contractual, not regulatory) and **NHTSA's crash-reporting order for driver-assistance and automated driving**.
- A third survives on law but not yet on buyer: **employer leave and accommodation notice** (FMLA, ADA, PWFA).
- Picks 4 and 5 (schools, campuses) are weak. They are listed because the brief asks for five, not because they clear the bar.
- New regimes that looked promising are not ready: EU AI Act Article 73 is postponed to December 2027 or later; UK Building Safety Act occurrence reporting shows no enforcement.

## 1. Regimes (30)

Counts of covered organisations are `[M]` estimates unless marked.

| # | Regime | Deemed-knowledge rule | Clock | Penalty | Where the text lives | Typed decision | Covered orgs |
|---|---|---|---|---|---|---|---|
| 1 | Construction contract notice clauses (AIA A201 §15.1.3; ConsensusDocs; FIDIC 2017 cl. 20) | Contractual: claim notice runs from when the contractor "became aware, or should have become aware" of the event (FIDIC) `[S]` | 21 days (AIA) `[M]`; 28 days (FIDIC) `[S]` | Claim waived; most US states enforce the bar `[S]` | Daily logs, RFIs, emails, meeting minutes, superintendent texts | Does this entry describe an event that triggers a notice duty under this contract? (yes / no / abstain, plus clause) | US: ~10k+ contractors above $10M revenue; many more subs |
| 2 | NHTSA Standing General Order 2021-01 (ADAS L2 and ADS crashes), third amendment June 2025 | "Notice" is information from "any internal or external source and in any form", including customer complaints and media `[S]` | 5 calendar days from notice `[S]` | Civil penalties per violation per day `[M]`; Cruise paid $1.5M `[S]` | Customer contacts, claims, lawsuits, dealer notes, media, telematics | Does this item allege a crash with the system engaged that meets the severity criteria? | ~100+ named makers and operators `[M]` |
| 3 | FMLA employer notice (29 CFR 825.300(b)); ADA and PWFA accommodation requests | Employee need not name the law; supervisor's knowledge can be enough `[S]` | 5 business days to give eligibility notice `[S]` | Interference suits; back pay, liquidated damages, fees | Call-off texts, emails to supervisors, absence-line notes | Does this message put the employer on notice of a possibly protected absence or accommodation need? | ~400k+ US employers with 50+ staff |
| 4 | Title IX in K-12 (34 CFR 106.30, 2020 rule) | District has notice if "any employee" is aware (OCR letter, July 2026) `[S]` | "Promptly"; no fixed days | Private damages suits; funding conditions | Parent and student emails to staff, school messaging apps | Does this message report sex-based harassment or staff misconduct? | ~13k districts plus charters |
| 5 | IDEA child find and evaluation requests (34 CFR 300.111, 300.534(b)) | District deemed to know when a parent writes concern to staff `[M]`; emailed request counts as written `[S]` | State clocks, e.g. 15 school days `[M]` | Due-process orders, compensatory education, fees | Parent emails to teachers and principals | Is this a request for, or a concern that should trigger, an evaluation? | ~13k districts |
| 6 | Clery Act, with Stop Campus Hazing Act (Dec 2024) | Crimes and hazing "reported to campus security authorities" count, whoever the authority is `[S]` | Timely warning; daily log within 2 business days `[M]`; annual report | Per-violation fines (≈$59k in 2021, indexed) `[S]`; $4.5M Michigan State 2019 `[S]` | Conduct, housing, athletics, Greek-life reports; tips | Is this a Clery crime or hazing incident, in Clery geography? | ~6,000 institutions |
| 7 | Nursing homes: Elder Justice Act §1150B and 42 CFR 483.12 | Any covered individual's reasonable suspicion | 2 hours (serious injury) / 24 hours `[M]` | Civil money penalties; F609 citations | Nursing progress notes, grievance logs | Does this note describe an allegation that must be reported? | ~15k facilities |
| 8 | Medicaid HCBS critical incidents (state waiver rules; 2024 Access Rule) | Provider duty on staff knowledge; OIG finds unreported incidents by claims match `[S]` | State clocks, often 24 hours | Corrective action; payment recoupment | Direct-support daily notes | Does this note describe a reportable incident with no incident report filed? | Tens of thousands of providers |
| 9 | HIPAA breach notification (45 CFR 164.404(a)(2)) | Breach "discovered" when any workforce member knew or should have known `[S]` | 60 days | Presence Health $475k (2017) `[S]` | Help-desk tickets, patient complaints, misdirected-mail reports | Does this contact describe an impermissible disclosure? | ~700k covered entities |
| 10 | MoCRA cosmetics serious adverse events (FD&C §605) | Report runs from "receiving the information" `[S]` | 15 business days `[S]` | Prohibited act; no warning letters found | Reviews, support tickets, social | Is this a serious adverse event (incl. burns, hair loss, persistent rash)? | Thousands of responsible persons |
| 11 | Dietary supplement serious adverse events (21 USC 379aa-1) | Receipt by the responsible person | 15 business days `[M]` | Warning letters | Same as 10 | Same as 10 | Thousands |
| 12 | NHTSA early warning reporting and defect reports (49 CFR 579, 573) | "Knew or should have known" of defect | 5 business days (573) `[M]` | Large consent orders | Warranty, field reports, complaints | Does this claim involve a listed system and injury? | Hundreds |
| 13 | EU GPSR Art. 20 accident notification | "From the moment it knows" | Without undue delay | Member-state fines | Customer contacts | Is this an accident caused by the product? | Very many |
| 14 | EU AI Act Art. 73 serious incidents | Provider "became aware" | 15 days; 10 (death); 2 (widespread) `[S]` | Up to €15M / 3% | Deployer reports, complaints | Is this a serious incident linked to the AI system? | High-risk providers |
| 15 | TCPA consent revocation (FCC rule, 11 Apr 2025) | Revocation by "any reasonable means" `[S]` | 10 business days `[S]` | $500–$1,500 per message, class actions | Text replies, call utterances | Is this a revocation? | Very many |
| 16 | RESPA Reg X notices of error (12 CFR 1024.35) | No label needed; servicer must classify `[S]` | 5 days acknowledge / 30 days resolve `[M]` | Private action; exams | Borrower letters | Notice of error, information request, both, neither | Hundreds of servicers |
| 17 | Reg E error notices (12 CFR 1005.11) | Oral or written notice, no magic words `[M]` | 10 business days | Exams, restitution | Calls, chats | Is this an error notice? | Thousands of banks |
| 18 | FINRA 4530 / 4513 written complaints | "Knows or should have known" `[M]` | 30 days / quarterly | Fines | Emails, chats | Is this a customer complaint? | ~3,300 firms |
| 19 | UK FCA DISP and Consumer Duty | Any expression of dissatisfaction | 8 weeks | Redress, fines | Calls, emails | Complaint / vulnerability | Thousands |
| 20 | Insurer time-limit demands and state prompt-pay rules | Receipt by any part of the insurer | Demand's own deadline (often 30 days) | Excess verdict, bad faith | Claims mail | Is this a time-limit policy-limits demand? | ~2,500 carriers |
| 21 | OSHA recordkeeping (29 CFR 1904) | Employer knowledge of case | 7 days; 8/24 hours severe | Citations | First-aid and incident narratives | Recordable or first aid? | Millions |
| 22 | UK Awaab's Law (27 Oct 2025; more hazards 2026–27) | Landlord "becomes aware" of potential hazard `[S]` | 24 hours emergency; 10 working days investigate | Court orders, Ombudsman | Repair reports, tenant contacts | Emergency / significant / out of scope | ~1,600 social landlords |
| 23 | UK Building Safety Act s.87 occurrence reporting | Accountable person "identifying" the occurrence `[S]` | Notice ASAP; report in 10 days `[S]` | Criminal offence | Resident reports, contractor notes | Is this a safety occurrence? | ~12k+ buildings |
| 24 | DSA Art. 16 notice-and-action | Notice gives actual knowledge | Timely | 6% turnover | User notices | Illegal content? | Platforms |
| 25 | GDPR / CCPA data-subject requests | Valid by any channel | 1 month / 45 days | Fines | Support tickets | Is this a rights request? | Very many |
| 26 | FIFRA 6(a)(2) adverse-effects information (40 CFR 159) | Knowledge of any employee able to appreciate it `[M]` | 15 / 30 days `[M]` | ≤ ~$25k per violation `[S]` | Customer complaints | Reportable adverse effect? | ~2,000 registrants |
| 27 | TSCA 8(e) substantial-risk information | Imputed through capable employees `[M]` | 30 days | Large historic penalties | Studies, complaints | Substantial risk? | Thousands |
| 28 | Hospital grievances (42 CFR 482.13) | Written dissatisfaction, incl. email, is a grievance (secondary source) `[S]` | Written response, ~7 days `[M]` | Survey citations | Portal messages, emails | Grievance or complaint? | ~6,000 hospitals |
| 29 | Animal drug adverse events (21 CFR 514.80) | Applicant receipt | 15 working days `[M]` | Warning letters | Vet and owner contacts | Serious unexpected event? | Hundreds |
| 30 | Pharmacovigilance, small firms | Day 0 at any employee or agent | 15 days | Inspections | Patient programmes, social | Adverse event? | Thousands |

Also considered and dropped without search: FAA service difficulty reports and Part 21.3, FRA Part 225, MSHA Part 50, SafeSport, NCMEC reporting, FAR mandatory disclosure, GIDEP counterfeit reporting, claims-made insurance notice (inputs are all company email; no reachable deployer).

## 2. Pre-screen log (17 searched)

| Regime | Incumbent check | Enforcement check | Result |
|---|---|---|---|
| 1 Construction notice | **Claims Intelligence** (Contract Dispute Analytics, Florida) scans project emails for claim language and drafts notices; $49–$999 a month; no named paying customer `[F]`. **Document Crunch** (now a Trimble company) has Notice Builder (Oct 2024) that drafts a notice once a user starts it, and Project Assist (June 2026) that analyses contract document sets; no evidence it watches daily logs or email for trigger events `[S]`. Procore's daily-log agent drafts logs, not notice flags `[S]`. Datagrid (a Procore company) and Nomic market claims reconstruction after the fact `[S]`. | Courts dismiss claims for missed notice; actual knowledge by the owner often does not excuse it `[S]`. | **Survives.** One tiny start-up; one strong adjacent incumbent. |
| 2 NHTSA crash order | No vendor found selling notice detection `[S]`. | Cruise consent order, $1.5M, 30 Sep 2024 `[S]`. Tesla audit query AQ25002 opened Aug 2025 for reports filed months late; Tesla blamed data collection `[S]`. | **Survives.** Few buyers. |
| 3 FMLA / ADA / PWFA | AbsenceSoft, Sedgwick and HR Cloud market AI in leave administration; HR Cloud says it checks each absence against FMLA status `[S]`. Nothing found that reads call-off texts or manager email for trigger language. | 2025 cases: missing the 5-day notice supported interference claims; a court found a fact dispute where the employee never asked for leave `[S]`. EEOC PWFA settlements $50k–$160k, 2025–26 `[S]`. | **Survives weakly.** |
| 4 Title IX K-12 | ParentSquare moderates inappropriate messages, not compliance categories; no tool found that flags staff-inbox reports `[S]`. | OCR letter July 2026: "any employee" notice `[S]`. OCR reached no K-12 sexual-harassment resolution agreements in 2025 `[S]`. Private suits continue (Calderaio, E.D. Pa., Feb 2026) `[S]`. | **Survives weakly.** |
| 5 IDEA child find | None found `[S]`. | State complaint orders 2024–26 (Oregon, Colorado) `[S]`. | **Merged with 4.** |
| 6 Clery and hazing | Vendors sell training and reporting toolsets (Husch Blackwell toolset, Vector, Noggin); no classifier found `[S]`. | Record fines; Berkeley review opened with a demand for an audit trail of incidents 2022–24 `[S]`. | **Survives weakly.** |
| 7 Nursing homes | ShiftCare (Australia) ships "Care Signals" over shift notes `[S]`. US vendors unverified. | OIG: Florida facilities did not always report; falls under-reported `[S]`. | **Parked.** Same decision as 8, where the incumbent ships. |
| 8 HCBS / IDD | **Therap QA Assistant** flags daily notes that likely need an incident report `[S]`. | OIG audits in many states `[S]`. | **Killed: incumbent.** |
| 9 HIPAA | Not checked beyond one search. | Only 2017-era timeliness settlements found `[S]`. | **Killed: thin enforcement on small breaches.** |
| 10 MoCRA | No AI vendor found in one search `[S]`. | No warning letter for failure to report found `[S]`. | **Deferred** to the round-2 red team, which covers it. |
| 14 EU AI Act Art. 73 | Not checked. | Digital Omnibus adopted July 2026: standalone high-risk duties move to 2 Dec 2027, product-embedded to 2 Aug 2028 `[S]`. Draft guidance narrows Art. 73 where other regimes apply `[S]`. | **Killed for now: no duty in force.** |
| 15 TCPA | Telnyx, Ushur, TrueDialog, Recart ship AI opt-out detection; Genesys announced `[S]`. | — | **Killed: incumbents.** |
| 16 Reg X | Sei Software markets AI for notice-of-error classification (July 2026) `[S]`. | — | **Killed: incumbent.** |
| 20 Time-limit demands | Nomad Data Doc Chat flags time-limit demands; CLARA Analytics added legal demand analytics (4 Jun 2025) `[S]`. | — | **Killed: incumbents.** |
| 21 OSHA | Aclaimant keyword recordability; iFactory flags borderline cases `[S]`. | — | **Killed: incumbents; mostly a rule.** |
| 22 Awaab's Law | Askporter, Cotality, AI-DOMP and others pitch triage `[S]`. | — | **Killed: crowded.** |
| 23 UK Building Safety Act | None found `[S]`. | No enforcement found `[S]`. | **Killed: enforcement nil.** |
| 25 Data-subject requests | eesel and general help-desk intent models `[S]`. | — | **Killed: generic intent models cover it.** |
| 26 FIFRA 6(a)(2) | — | No 6(a)(2) settlement found in 2023–26 roundups `[S]`. | **Killed: enforcement nil.** |
| 28 Hospital grievances | Not found in one search. | No citation evidence found. | **Unresolved; not ranked.** |

## 3. Top 5 (ranked; opinion)

### 1. Notice-trigger gate for construction field records — `outside` (physical industry, text only)

- **Pitch.** Read every daily log, RFI and project email against the signed contract and flag the entries that start a notice clock before the claim is waived.
- **Buyer.** Project executives and risk or legal leads at general contractors and large subcontractors.
- **Typed decision.** Per entry: notice-triggering event, yes / no / abstain; which clause; days left.
- **Deemed knowledge and clock.** Contractual. FIDIC 2017: 28 days from when the contractor became aware or should have become aware `[S]`. AIA A201: 21 days `[M]`. The firm's own daily log is the proof of when it knew.
- **Loss.** Claim barred. Vendor-cited figure, unverified: 60% of change events unidentified, nearly half miss notice `[S]`.
- **Incumbents checked.** Claims Intelligence (tiny, email only, no named customer) `[F]`; Document Crunch/Trimble (drafts notices, analyses contracts; no field-record watching found) `[S]`; Procore daily-log agent; Datagrid; Nomic.
- **Biggest doubt.** Document Crunch already holds the contract and sits inside Procore. Watching daily logs is one release away. Second doubt: is it judgment or a keyword list ("delay", "extra", "unforeseen")?
- **Why it fits the round-1 lessons.** The firm is the only party hurt, so it wants to look. Inputs are its own text. No regulator is needed.

### 2. Crash-notice gate for driver-assistance and automated-driving makers — `physical-ai`

- **Pitch.** Screen every complaint, claim, lawsuit, dealer note and media item for a reportable crash under NHTSA's order, and timestamp the notice.
- **Buyer.** Vehicle safety compliance offices at carmakers, truck makers and robotaxi operators.
- **Typed decision.** Alleged crash with system engaged within 30 seconds and a severity criterion met: yes / no / abstain.
- **Deemed knowledge and clock.** Notice from any internal or external source in any form `[S]`; report within 5 calendar days (since 16 June 2025) `[S]`.
- **Enforcement.** Cruise $1.5M (2024); Tesla audit query on late reports (2025) `[S]`.
- **Incumbents checked.** None found `[S]`. Not checked: in-house tools at large carmakers.
- **Biggest doubt.** About 100 buyers, the largest with telemetry and in-house teams. NHTSA loosened the order in 2025 and could loosen it again. Scope tag is a stretch: the product reads text for physical-AI makers; it does not perceive anything.

### 3. Leave and accommodation notice gate — `outside`

- **Pitch.** Read call-off texts and messages to supervisors and flag the ones that put the employer on notice under FMLA, ADA or PWFA, so HR starts the 5-day clock instead of counting an attendance point.
- **Buyer.** HR compliance and leave teams at hourly-workforce employers (retail, logistics, healthcare, manufacturing).
- **Typed decision.** Possibly protected absence or accommodation request: yes / no / abstain.
- **Deemed knowledge and clock.** No magic words; a supervisor's knowledge can bind the employer `[S]`. Eligibility notice within 5 business days `[S]`.
- **Enforcement.** Private interference suits in 2025; EEOC PWFA settlements `[S]`.
- **Incumbents checked.** AbsenceSoft, Sedgwick, HR Cloud: administer and track leave; HR Cloud claims a status check on each absence `[S]`. No reader of free-text call-offs found. TeamSense, Cocoon, Sorbet and Tilt not confirmed either way.
- **Biggest doubt.** The messages sit in supervisors' personal phones. Where they sit in a call-off tool, that vendor can add the flag. Employers may also not want a record that they knew.

### 4. Staff-inbox notice gate for school districts — `outside` (weak)

- **Pitch.** Flag parent and student messages to any staff member that report sexual harassment or staff misconduct, or that ask for a special-education evaluation, and route them to the coordinator.
- **Buyer.** District Title IX coordinator, special-education director, general counsel.
- **Typed decision.** Title IX report / evaluation request or concern / neither / abstain.
- **Deemed knowledge and clock.** "Any employee" notice (OCR, July 2026) `[S]`; emailed evaluation request counts as written `[S]`; state clocks of about 15 school days `[M]`.
- **Incumbents checked.** ParentSquare (moderation only); none found for staff inboxes `[S]`.
- **Biggest doubt.** Nobody is paid to find more. Federal harassment enforcement was near nil in 2025. Reading staff email raises privacy and union objections. Budgets are small.

### 5. Campus security authority report gate (Clery and hazing) — `outside` (weak)

- **Pitch.** Classify every conduct, housing, athletics and Greek-life report as a Clery crime or hazing incident so nothing reported to a campus authority is left out of the log and the count.
- **Buyer.** Clery compliance officer, campus police records, general counsel.
- **Typed decision.** Clery category or hazing: yes / no / abstain, plus geography flag.
- **Deemed knowledge and clock.** Anything reported to any campus security authority counts `[S]`; hazing statistics from 1 Jan 2025; transparency report from 23 Dec 2025 `[S]`.
- **Enforcement.** Per-violation fines; Berkeley review asks for an incident audit trail `[S]`.
- **Incumbents checked.** Training and toolset vendors; no classifier found `[S]`. Maxient and Symplicity Guardian not confirmed either way.
- **Biggest doubt.** Low volume per campus; a trained officer can read every report. Geography is a rule. Case-management vendors can add it.

## 4. Evidence

All accessed 2026-12-20. `[S]` rows rest on search snippets.

| Claim | Source | Source date | Mark |
|---|---|---|---|
| Claims Intelligence scans project communications, drafts notices; pricing; no named customers | [Newsweek](https://www.newsweek.com/ai-bot-spot-construction-claims-before-costly-disputes-12412792) | ~Sep 2026 (inferred) | F |
| Document Crunch Notice Builder drafts notices | [Document Crunch](https://www.documentcrunch.com/?p=2564) | 21 Oct 2024 | S |
| Document Crunch (a Trimble company) launches Project Assist | [Trimble news](https://news.trimble.com/2026-06-09-Document-Crunch-Launches-Constructions-First-Project-Level-AI-Risk-Intelligence-Platform) | 9 Jun 2026 | S |
| Procore daily-log agent drafts logs | [Procore](https://www.procore.com/en-ae/ai/agents/daily-log) | undated | S |
| FIDIC 28-day time bar; AI weak on exact notice periods | [Talkory](https://www.talkory.ai/blog/ai-construction-contract-review-catch-the-time-bars) | undated | S |
| Most states enforce notice bars; Kentucky dismissal | [Levelset](https://www.levelset.com/news/differing-site-conditions-change-order-notice/) | undated | S |
| Owner's actual knowledge does not always excuse notice | [ConsensusDocs](https://www.consensusdocs.org/news/you-are-on-notice/) | undated | S |
| SGO notice definition (commentary) | [Hogan Lovells](https://www.hoganlovells.com/~/media/hogan-lovells/pdf/2021-pdfs/2021_07_01_nhtsa_issues_standing_general_order_requiring_incident_reporting_for_ads_and_adas.pdf) | 1 Jul 2021 | S |
| Third amended SGO: 5 days, effective 16 Jun 2025 | [Sedgwick](https://www.sedgwick.com/?p=25574); [NHTSA](https://www.nhtsa.gov/SGOCrashReporting) | 25 Jul 2025 | S |
| Cruise consent order, $1.5M | [NHTSA](https://www.nhtsa.gov/press-releases/consent-order-cruise-crash-reporting) | 30 Sep 2024 | S |
| Tesla audit query AQ25002 on late reports | [NHTSA ODI](https://static.nhtsa.gov/odi/inv/2025/INIM-AQ25002-21153.pdf); [Claims Journal](https://www.claimsjournal.com/news/national/2025/08/22/332548.htm) | Aug 2025 | S |
| FMLA: 5-day notice supported 2025 interference claims | [Shipman & Goodwin](https://www.shipmangoodwin.com/insights/fmla-trends-from-2025-what-employers-need-to-know.html) | 2025–26 | S |
| FMLA notice by Facebook Messenger survived | [SHRM](https://www.shrm.org/in/topics-tools/employment-law-compliance/fmla-claims-survive-based-facebook-messenger-leave-notices) | Oct 2022 | S |
| Supervisor knowledge may trigger duties (Blue Cube) | [SHRM](https://www.shrm.org/mena/topics-tools/employment-law-compliance/employee-fmla-notice-duties) | undated | S |
| EEOC PWFA settlements | [EEOC](https://www.eeoc.gov/newsroom/prairie-green-fays-point-pay-160000-pregnancy-discrimination) | 2025–26 | S |
| HR Cloud absence flagging claim | [HR Cloud](https://www.hrcloud.com/resources/glossary/ai-absence-management-software) | undated | S |
| OCR letter: "any employee" notice | [NatLawReview](https://natlawreview.com/article/new-ocr-dear-colleague-letter-employee-sexual-misconduct-implications-k-12-schools) | Jul 2026 | S |
| No K-12 harassment resolutions in 2025 | [K-12 Dive](https://www.k12dive.com/news/trumps-ocr-resolved-no-k-12-sexual-harassment-assault-complaints-in-2025/811763/) | 2026 | S |
| Emailed evaluation request counts as written | [Washington OSPI](https://ospi.k12.wa.us/student-success/special-education/family-engagement-and-guidance/making-referral-special-education) | undated | S |
| ParentSquare moderation scope | [ParentSquare](https://www.parentsquare.com/platform/parentsquare-intelligence/) | undated | S |
| Stop Campus Hazing Act duties and dates | [CRS IF12597](https://www.everycrsreport.com/files/2026-10-20_IF12597_63a9e7d4435bc7d661b35bd43c3a92d22b5c4062.html); [FSA GEN-26-05](https://fsapartners.ed.gov/knowledge-center/library/dear-colleague-letters/2026-10-09/changes-campus-security-requirements-related-stop-campus-hazing-act) | 20 Oct 2026; 9 Oct 2026 | S |
| Berkeley Clery review | [ed.gov](https://www.ed.gov/about/news/press-release/us-department-of-education-initiates-review-of-university-of-california-berkeley-potential-clery-act-violations) | 2025 | S |
| Therap QA Assistant flags notes needing incident reports | [Therap](https://www.therapservices.net/blog/ai-in-human-hands-five-ways-ai-can-help-i-dd-providers/) | undated | S |
| ShiftCare Care Signals | [ShiftCare](https://shiftcare.com/blog/ai-as-intelligence-layer-feature-bolt-on-what-care-interactions-tell-us) | undated | S |
| TCPA rule and AI opt-out vendors | [BCLP](https://www.bclplaw.com/en-us/events-insights-news/the-tcpas-new-opt-out-rules-take-effect-on-april-11-2025-what-does-this-mean-for-businesses.html); [Telnyx](https://telnyx.com/release-notes/ai-based-sms-opt-out); [Ushur](https://ushur.ai/blog/staying-ahead-of-tcpa-2025) | 2025 | S |
| Sei Software Reg X classifier | [Sei](https://www.seiright.com/blog/reg-x-1024-35-notice-of-error-request-for-information-ai-mortgage-servicing) | Jul 2026 | S |
| Time-limit demand tools | [Nomad Data](https://www.nomad-data.com/doc-chat/ai-for-real-time-compliance-monitoring-of-claims-communications-auto-property-homeowners-workers-compensation); [CLARA](https://insurancenewsnet.com/oarticle/clara-analytics-expands-ai-platform-to-combat-bad-faith-claims-and-social-inflation) | 4 Jun 2025 (CLARA) | S |
| OSHA recordability tools | [Aclaimant](https://www.aclaimant.com/blog/osha-recordability) | undated | S |
| AI Act high-risk dates postponed | [Orrick](https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes); [Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement) | Jul 2026 | S |
| Art. 73 draft guidance | [Latham](https://www.lw.com/en/insights/2025/10/european-commission-publishes-draft-guidance-reporting-serious-ai-incidents) | Oct 2025 | S |
| Awaab's Law dates and vendors | [GOV.UK](https://www.gov.uk/government/publications/awaabs-law-phase-2-hazards-guidance-for-social-landlords/awaabs-law-phase-2-guidance-to-support-triaging-of-hazards); [Property Week](https://www.propertyweek.com/insight/askporters-till-eichenauer-asks-if-ai-can-stop-the-menace-of-mould/5128650.article) | 2025–26 | S |
| Building Safety Act occurrence reporting | [GOV.UK](https://www.gov.uk/guidance/submit-a-mandatory-occurrence-notice-and-report) | undated | S |
| HIPAA discovery rule; Presence Health | [HHS](https://www.hhs.gov/hipaa/for-professionals/compliance-enforcement/agreements/presence) | Jan 2017 | S |
| MoCRA 15 business days | [FDA](https://www.fda.gov/cosmetics/cosmetics-laws-regulations/modernization-cosmetics-regulation-act-2022-mocra) | undated | S |
| FIFRA enforcement roundups show no 6(a)(2) case | [Beveridge & Diamond](https://www.bdlaw.com/publications/fifra-enforcement-2026-year-in-review-and-outlook-for-2027/) | 2026 | S |

## 5. Not verified

- The text of the NHTSA order (notice definition, penalty amounts, count of named entities, any expiry). The NHTSA PDF refused the fetch.
- 29 CFR 825.300 wording; AIA A201 clause numbers and days.
- Whether Document Crunch, Procore or Trunk Tools watch field records for notice events. Marketing pages were not opened.
- Whether any call-off vendor (TeamSense, AbsenceSoft) reads free text for leave triggers.
- US nursing-home vendors (PointClickCare and add-ons) for unreported-incident flags.
- Hospital grievance recognition: incumbents and citations.
- All covered-organisation counts.
- Buyer willingness to pay for any pick. No pricing or budget evidence was gathered.

## 6. Notes for the next round

- **Contractual time bars beat regulatory clocks on the "obliged to look" test.** The firm loses its own money, so no regulator is needed and legal does not fear the record. Other contract families to test: subcontract flow-down notices, supplier force-majeure notices, warranty claim windows, commercial lease notices.
- **New regulatory duties attract a vendor feature within about a year** (TCPA April 2025, Awaab October 2025, Reg X). A gap found in a new regime is likely short-lived.
- **Platform position matters more than the decision.** In every killed regime the system of record (Therap, SMS platform, servicing software) added the flag. Picks 1 and 3 share that risk.
