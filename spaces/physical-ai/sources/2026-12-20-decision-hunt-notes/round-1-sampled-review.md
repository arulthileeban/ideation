# Round 1 — Sampled-review lens (decision hunt notes)

- Date: 2026-12-20
- Lens: work where only a sample is reviewed today, and a cheap typed decision model would make 100% review feasible.
- Status: working notes, not a report. Rankings are opinion. Shortlist / park / reject calls are the user's.
- **Source caveat: every source below is snippet-only.** I ran web searches and read result summaries; I opened no page. Dates come from URLs or snippets. Claims marked *(own knowledge)* had no search support.
- **Scope result: no survivor fits `physical-ai` or `ai-appsec`.** All five top picks are `outside`. The closest physical-adjacent candidates (pre-task plans, inspection comments, operator logs, fire-system reports) died on incumbents.

## 1. Brainstorm (32 candidates)

Abbreviations: S = sampled today; N = not done at all; D = crude default.

| # | Candidate | Buyer | Typed decision | Volume | Today | Inputs / owner | Why cheap typed model | Tag |
|---|---|---|---|---|---|---|---|---|
| 1 | Product-safety incident gate on customer contacts | Consumer brands, importers, retailers' private label | Does this ticket / review / return note describe a safety incident? (yes/no + hazard class) | Millions of contacts a year per large brand | N/S: agents tag by hand; reviews unread | Tickets, reviews, return reasons / the brand | Volume; every item must be scored | outside |
| 2 | Medicare Advantage call-log classification | MA and Part D plans | Is this call a grievance, coverage request, appeal or inquiry? | Millions of calls per plan a year | Agent picks; QA samples | Call notes, transcripts / the plan | Volume; PHI | outside |
| 3 | VA disability exam sufficiency gate | 4 exam contractors; VBA | Is this exam report sufficient for rating? (yes/no + defect type) | >3M exams in FY2024 | S: quality reviews on samples | Exam forms / contractor and VA | Federal data residency | outside |
| 4 | Police stop-report legal-sufficiency screen | Departments under court oversight; monitors | Does the narrative articulate reasonable suspicion? | Tens to hundreds of thousands a year per large city | S: audit unit samples per command | Stop reports / the department | CJIS data; on-prem | outside |
| 5 | Guardianship annual report red-flag screen | State courts, court audit programmes | Does this annual accounting / wellbeing report need audit? | ~1.3M adults under guardianship *(own knowledge)* | N/S: many approved unread | Court filings / the court | Court data; low budgets need low cost | outside |
| 6 | UI work-search log audit | State workforce agencies | Is this work-search entry valid? | Millions of weekly certifications | S: ~8 payments a week per state (BAM); 50 a week in NM pilot | Claimant logs / the state | Volume; state residency | outside |
| 7 | Credit-dispute substance gate | Furnishers: banks, auto lenders, servicers | Does this dispute contain new evidence needing human investigation? | Millions of disputes a year | D: "verified" if records match | ACDV + attachments / furnisher | Volume | outside |
| 8 | Medical device service record → complaint gate | Device makers | Is this service record a complaint / reportable? | 100Ks a year at large firms | S or keyword rules | Service tickets / maker | Validation of pinned weights | outside |
| 9 | Pre-task plan / JHA quality check | Contractors, utilities | Does this plan address the task's hazards? | >1M plans in one research set | N | Forms / contractor | Volume; field offline | physical-adjacent |
| 10 | Safety observation → SIF precursor | Large industrials | Does this card have serious-injury potential? | 10Ks a year per firm | S | EHS system / employer | Volume | physical-adjacent |
| 11 | Insurance claim-file QA | P&C carriers, TPAs | Did handling meet fair-claims rules? | Millions of files | S: 1–2% | Claim system / carrier | Volume | outside |
| 12 | Medicaid personal-care visit notes vs billed service | Home-care agencies; states; MCOs | Does the note support the billed units? | Hundreds of millions of visits | S | Notes / provider | Volume | outside |
| 13 | Fire-system inspection report deficiency triage | Fire departments; portfolio owners | Is this deficiency critical? | Millions of reports | Third-party portal staff | Contractor reports / Brycer | — | physical-adjacent |
| 14 | Certified payroll classification vs daily log | Primes, public agencies | Does the classification match the work described? | Weekly per worker | S | Payroll + logs / contractor | Volume | outside |
| 15 | Aviation maintenance record audit (not MEL) | Operators, repair stations | Is this sign-off complete and consistent? | 100Ks of task cards | S (CASS audits) | Records / operator | Hangar offline | physical-adjacent |
| 16 | Gas utility work-order record QA | Gas utilities | Is this record traceable, verifiable, complete? | 100Ks a year | S | Work packages / utility | On-prem | physical-adjacent |
| 17 | Dealer warranty claim pre-audit | Dealer groups; OEMs | Does the technician story support the claim? | Millions of claims | S: post-pay audits | Repair orders / dealer | Volume | outside |
| 18 | Construction daily logs → notice trigger | General and specialty contractors | Does today's log contain a notice-triggering event? | Daily per project | N | Logs / contractor | Contract privacy | physical-adjacent |
| 19 | Operator shift logs → unreported process-safety event | Refineries, chemicals | Should this entry be an incident report? | 100s a day per site | N | eLogbook / plant | OT network | physical-adjacent |
| 20 | Inspection "pass" comments → corrective work order | Utilities, rail, facilities | Does this comment need a work order? | Millions of forms | N | Inspection forms / owner | Volume | physical-adjacent |
| 21 | EMS patient-care report QA | EMS agencies | Does the chart meet protocol and medical-necessity documentation? | ~Tens of millions of runs | S | ePCR / agency | Volume | outside |
| 22 | Child-welfare case-note review | State agencies | Does the note document a quality visit? | Millions of notes | S: federal reviews sample ~65 cases a state *(own knowledge)* | Case system / state | Privacy | outside |
| 23 | Mortgage post-closing QC | Lenders | Does this file have a defect? | Millions of loans | S: 10% random | Loan file / lender | Volume | outside |
| 24 | Special-inspection report discrepancy screen | Building departments, owners | Is there an unresolved nonconformance? | Many per project | N | Third-party reports / city | — | physical-adjacent |
| 25 | Contact-centre call QA | Any | Did the agent comply? | Huge | S | Recordings | Volume | outside |
| 26 | Trade and e-comms surveillance | Broker-dealers | Is this message a conduct risk? | Huge | Lexicons + sample | Archives | Volume | outside |
| 27 | Behavioural / ABA session-note audit | Providers | Does the note support the billed unit? | Millions | S | EHR | PHI | outside |
| 28 | Privileged session review | Enterprises | Did the session stay within the ticket? | 100Ks | S | PAM vendor | Privacy | ai-appsec-adjacent |
| 29 | PR security-review gate | Software firms | Does this change need security review? | Millions | S | Code host | Code privacy | ai-appsec |
| 30 | EHR access snooping audit | Hospitals | Was this access appropriate? | Billions | S | Audit logs | Volume | outside |
| 31 | Prison call monitoring | Corrections | Does this call contain a threat? | Millions | S: <5% heard | Phone vendor | — | outside |
| 32 | Radiology follow-up recommendation capture | Hospitals | Does this report contain an actionable follow-up? | Millions | N | Reports | PHI | outside |

## 2. Pre-screen log

Searches ran 2026-12-20. "Kill n" refers to the bar in the task brief (1 incumbent, 2 rule, 3 inputs locked, 4 payer fine / pain thin, 5 hosted LLM as good, 6 buyer too small).

| # | Candidate | Verdict | Why | Sources (all snippet-only) |
|---|---|---|---|---|
| 1 | Product-safety incident gate | **Survives** | Three searches found no vendor selling this to consumer brands. Penalties are current and large. Nearest: Axion Ray (automotive field quality), generic review analytics | See top 5 |
| 2 | MA call-log classification | **Survives, weak incumbent check** | No named product for grievance detection found; speech-analytics vendors pitch MA marketing compliance instead | See top 5 |
| 3 | VA exam sufficiency | **Survives** | No AI sufficiency check found at contractors or VA; Maximus AI covers records intake, not exam quality | See top 5 |
| 4 | Police stop-report sufficiency | **Survives** | Vendors work on body-camera audio or on drafting reports; none found reviewing narratives for legal basis | See top 5 |
| 5 | Guardianship report screen | **Survives, weak buyer** | No AI vendor found; pain documented; courts have little budget | See top 5 |
| 6 | UI work-search audit | Weak; not top 5 | No AI found and sampling is tiny, but validity needs employer confirmation (kill 3) and much of the rest is lookup or duplicate rules (kill 2) | [NM pilot](https://www.dws.state.nm.us/en-us/News/Latest-News/nmdws-launches-work-search-verification-pilot-project); [DOL OIG 2021, $878M](https://oig.dol.gov/public/reports/oa/2021/04-21-001-03-315.pdf); [MA audit 2026](https://www.mass.gov/info-details/department-of-unemployment-assistance-other-matters-2); [SHRM 2026-11](https://www.shrm.org/topics-tools/news/dol-proposes-five-weekly-job-searches-for-unemployment-benefits) |
| 7 | Credit-dispute substance gate | Kill 1 (emerging) | sei and Digiqt market furnisher dispute agents; Bridgeforce automates disputes. Pain is real: courts fault "match the record and confirm" | [sei blog 2026](https://seiright.com/blog/fcra-furnisher-accuracy-ai-decisioning-servicing); [Digiqt](https://digiqt.com/ai-agent/financial-services/credit-operations/credit-bureau-dispute-resolution-ai-agent-for-credit-operations-in-financial-services/); [Bridgeforce on AWS](https://aws.amazon.com/blogs/smb/how-bridgeforce-data-solutions-automates-credit-reporting-and-disputes-on-aws/); [Orrick 2026-03-20](https://infobytes.orrick.com/2026-03-20/district-court-rules-furnishers-investigation-unreasonable-in-fcra-case/) |
| 8 | Device service record gate | Kill 1 | USDM case study does exactly this; ComplianceQuest, Tata Elxsi ComplaintIQ and TCS sell complaint triage. Also close to Gemini #7 | [USDM](https://www.usdm.com/resources/case-studies/complaint-processing-enhanced-by-ai-in-medical-device-manufacturing); [Tata Elxsi](https://www.tataelxsi.com/platforms/complaintiq-ai-complaint-management-platform); [Avertix letter 2025-09-03](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/avertix-medical-inc-711080-09032025) |
| 9 | Pre-task plan quality | Kill 1 | Urbint sells AI tailboards that flag missed hazards; contractors pilot AI-generated plans. Research says the value is in the conversation, not the form | [Urbint](https://urbint.com/worker-safety); [PPI journal](https://projectproduction.org/journal/leveraging-ai-for-language-analytics-in-daily-planning-conversations-a-novel-approach-to-enhance-project-success/); [DJC](https://www.djc.com/news/co/12167980.html) |
| 10 | SIF precursor | Kill 1 | Benchmark Gensuite holds a patent on a PSI AI Advisor; Intelex shipped SIF classification in Q3 2025 | [Intelex 2025-10-07](https://blog.intelex.com/2025/10/07/q3-updates-ai-sif-classification-and-more/); [Benchmark 2025-02-26](https://www.businesswire.com/news/home/20250226061000/en) |
| 11 | Claim-file QA | Kill 1 | Athenium AI QA pitches 1–2% to 100%; Nomad Data sells claim-audit agents | [Athenium](https://www.athenium.com/quality/ai-quality-assurance/); [Nomad Data](https://www.nomad-data.com/blog/claims-audit) |
| 12 | Personal-care visit notes | Kill 1 and 3 | ShiftCare says its AI reads every visit note; HHAeXchange adds AI. For states and MCOs the notes sit with providers | [ShiftCare AI](https://shiftcare.com/us/platform/ai); [HHAeXchange](https://www.hhaexchange.com/blog/applying-ai-to-solve-real-world-problems-in-homecare); [KFF](https://www.kff.org/medicaid/issue-brief/states-use-of-program-integrity-tools-in-medicaid-home-care/) |
| 13 | Fire-system reports | Kill 1 and 6 | Brycer staff already review every report; fire departments are fragmented | [Brycer](https://www.thecomplianceengine.com/fire) |
| 14 | Certified payroll | Kill 1 | Dili (AI audit engine), WageCompass (classification agent), LumberFi | [Dili](https://www.beri.net/tools/dili); [WageCompass](https://wagecompass-pitchdeck.pages.dev/); [LumberFi](https://www.lumberfi.com/prevailing-wage-agent) |
| 15 | Aviation records audit | Kill 1 | Bluetail (30M records, 2026); Zymbly (YC W2026) shows a work-order audit feature | [AIN 2026-08-27](https://backend.ainonline.com/aviation-news/business-aviation/2026-08-27/bluetails-ai-platform-tops-30-million-aircraft-records); [Aviation Week on Zymbly](https://aviationweek.com/mro/emerging-technologies/zymbly-ai-tool-enable-aviation-maintenance-workforce-productivity) |
| 16 | Gas work-order QA | Kill 2 | Completeness checks are attribute rules; Esri and CartoPac cover the workflow | [Esri as-built review](https://doc.arcgis.com/en/arcgis-solutions/reference/use-gas-as-builting.htm) |
| 17 | Dealer warranty pre-audit | Kill 1 | Tavant Warranty AI, WickedFile, Pencilwrench; pre-submission validation is the stock pitch | [Tavant](https://tavant.com/products/warranty-ai/); [WickedFile](https://www.wickedfile.com/blogs/automotive-warranty-software/) |
| 18 | Daily logs → notice | Kill 1 | Constructable captures delay events; Datagrid (Procore) and Nomic do claims evidence. Also near Gemini #12 | [Constructable](https://constructable.ai/blog/construction-delay-types); [Datagrid](https://datagrid.com/blog/automate-delay-claim-documentation-claims-consultants); [Newsweek](https://www.newsweek.com/ai-bot-spot-construction-claims-before-costly-disputes-12412792) |
| 19 | Operator shift logs | Kill 1 and 4 | iFactory sells AI shift logs; Honeywell has a logbook-analysis patent; pain figures are unsourced vendor claims | [iFactory](https://ifactoryapp.com/shift-logbook/ai-shift-logbooks-risk-mitigation); [Honeywell](https://process.honeywell.com/content/dam/forge/en/documents/gated/Honeywell-Operations-Logbooks.pdf) |
| 20 | Inspection comments → work order | Kill 1 and 4 | Oxmaint, iFactory, Facilio sell finding-to-work-order AI; no independent loss evidence | [Facilio](https://facilio.com/blog/ai-agents-for-automated-compliance-work-orders); [Oxmaint](https://oxmaint.com/industries/facility-management/inspection-to-work-order-auto-create) |
| 21 | EMS report QA | Kill 1 | ImageTrend CQI Check (2026); First Due and Henderson Fire check 100% of charts | [ImageTrend](https://www.imagetrend.com/?p=15702); [FireRescue1](https://www.firerescue1.com/artificial-intelligence/turning-data-into-decisions-how-henderson-fire-is-scaling-qa-qi-with-ai) |
| 22 | Child-welfare notes | Kill 1 (unverified) | Academic work with local models (CHI '26, Michigan). Augintel *(own knowledge; search did not confirm)* | [arXiv 2601.15163](https://arxiv.org/html/2601.15163) |
| 23 | Mortgage QC | Kill 1 and 2 | 10% sample rule confirmed. ACES, LoanLogics *(own knowledge; search did not confirm)*; most defects are rules on extracted data | [Fannie Mae D1-3-01, 2026-04-01](https://selling-guide.fanniemae.com/sel/d1-3-01/lender-post-closing-quality-control-review-process) |
| 24 | Special-inspection reports | Kill 6 | Pain documented (DC auditor; NYC, Chicago, Toronto audits) but the buyer is city departments; Datagrid markets to contractors | [WJLA on DC audit](https://wjla.com/news/local/dc-auditor-homeowner-building-oversight-washington-risk-gaps-inspectors-third-party-private-companies-protest-high-risk-budget) |
| 25–32 | Call QA, surveillance, session notes, privileged sessions, PR review, EHR access, prison calls, radiology follow-up | Kill 1, not searched | Well-known incumbents *(own knowledge)*: Observe.AI, CallMiner; Behavox, Smarsh; CentralReach, Eleos; CyberArk, Teleport; Semgrep, Snyk; Protenus, Imprivata; LEO, Securus; Rad AI, Nuance | — |

## 3. Top 5 (ranked; opinion)

### 1. Product-safety incident gate for consumer brands — `outside` (physical products, but text-only)

- **Buyer:** product-safety and legal heads at consumer brands, importers and retailers with private labels.
- **Decision:** for each support ticket, review, return reason or chat: "does this describe a safety incident?" → yes / no / abstain, plus hazard class (fire, burn, laceration, choking, fall, chemical).
- **Why not done today:** safety teams see only what agents escalate. Reviews on retailer sites and return notes go unread. The reporting clock is 24 hours once the firm holds the information.
- **Evidence:**
  - Daikin paid $8.5M for late reporting of a fire hazard — [CPSC, 2026-06](https://www.cpsc.gov/Newsroom/News-Releases/2026/Daikin-Agrees-to-Pay-8-5-Million-Civil-Penalty-for-Failure-to-Immediately-Report-PTACs-that-Posed-a-Fire-Hazard).
  - Johnson Health Tech paid $16.875M after hundreds of incidents — [CPSC statement, 2026-08](https://www.cpsc.gov/About-CPSC/Chairman/Peter-A-Feldman/Statement/Statement-of-Acting-Chairman-Peter-A-Feldman-on-16875-Million-Civil-Penalty-Settlement-with-US-Subsidiaries-of-Taiwan-Based-Johnson-Health-Tech-Co-Ltd).
  - Shimano $11.5M — [Arnold & Porter, 2026-03](https://www.arnoldporter.com/en/perspectives/blogs/consumer-products-and-retail-navigator/2026/03/shimano-agrees-to-settle-cpsc-late-reporting-charges).
  - Royal Sovereign pleaded guilty; it knew from consumer complaints — [DOJ, 2025-08](https://www.justice.gov/opa/pr/new-jersey-company-pleads-guilty-and-agrees-restitution-and-civil-penalty-failing-report).
  - A 2026 bill would remove the penalty cap — [CAP Act one-pager, 2026-08-04](https://www.welch.senate.gov/wp-content/uploads/2026/08/20260804-CAP-Act-One-Pager-2.pdf).
  - CPSC itself plans to mine reviews and social media — [MoFo, 2025-10-23](https://www.mofo.com/resources/insights/251023-cpsc-modernizes-with-ai-raising-new-compliance-risks).
- **Incumbents checked:** none found for consumer brands in three searches. Adjacent: [Axion Ray](https://techcrunch.com/2024/03/12/axion-rays-ai-attempts-to-detect-product-flaws-to-prevent-recalls/amp) (automotive and industrial field quality, 2024); review-analytics tools; support suites that can add a "safety" tag. Not checked by name: Zendesk, Medallia, Sprinklr, Sedgwick.
- **Biggest doubt:** counsel may not want a system that creates dated knowledge of every incident, and a support suite can ship a safety intent as a feature. Bar 5 is also only half met: volume is high, but a hosted LLM under enterprise terms would work.

### 2. Medicare Advantage call-log classification — `outside`

- **Buyer:** compliance and grievance-and-appeals heads at Medicare Advantage and Part D plans.
- **Decision:** for each member call: grievance / coverage request / appeal / inquiry / abstain.
- **Why not done today:** agents choose the category during the call; QA listens to a sample. A missed grievance or coverage request never enters the regulated timeline.
- **Evidence:**
  - CMS requires plans to log all Part C calls for audit universes — [CMS audit FAQ, 2018](https://www.cms.gov/Outreach-and-Education/Training/CTEO/Downloads/2018-MA-and-PDP-Conference/CTEO_2018_Audit_Conference_FAQ_Effective_060718_V6-06262018__508.pdf).
  - CMS publishes yearly audit and enforcement results — [CY2025 report](https://www.cms.gov/files/document/2025-part-c-part-d-program-audit-enforcement-report.pdf). **Not verified:** that misclassified calls are a cited finding or penalty basis *(own knowledge)*.
  - Vendor-cited: ~95% of recordings go unreviewed — [agenttech blog, 2026-03-04](https://agenttech.io/blog/speech-analytics-insurance-call-centers).
- **Incumbents checked:** no named grievance-detection product found. [Uniphore](https://uniphore.com/?p=35092) and others pitch MA marketing compliance. CallMiner, NICE, Verint not checked by name.
- **Biggest doubt:** the incumbent check is thin. Any speech-analytics suite a plan already owns can add this category, and the pain evidence here is the weakest of the five.

### 3. VA disability exam sufficiency gate — `outside`

- **Buyer:** the four exam contractors (Leidos QTC, Maximus VES, Optum Serve, Loyal Source); or VBA's exam office.
- **Decision:** before an exam report is returned: "is it sufficient for rating?" → yes / no / abstain, plus defect type (unanswered item, missing rationale, internal contradiction).
- **Why not done today:** quality review is sample-based; errors surface at the claims processor and trigger rework.
- **Evidence:**
  - >3M exams and >$5B in FY2024; payment incentives for quality were miscalculated — [GAO-25-107483, 2025-08](https://www.gao.gov/products/gao-25-107483).
  - Errors went uncorrected in ~35% of potentially insufficient exams — [VA OIG 21-01237-127, 2022](https://www.oversight.gov/sites/default/files/oig-reports/VA/VAOIG-21-01237-127.pdf).
  - Five GAO recommendations still open in 2025-11 — [GAO-26-108783](https://www.gao.gov/products/gao-26-108783).
  - Contracts end 2026-12-31 and are being rebid — [contract summary, 2026-04-10](https://www.veteransdisabilityinfo.com/wp-content/uploads/Department-of-Veterans-Administration-Contractors-2026-04-10-As-Veteran-Disability-Exam-Contracts-Approach-Rebidding79.pdf).
- **Incumbents checked:** none found. [Maximus AI](https://maximus.com/case-studies/ai-powered-disability-benefits-processing-for-veterans) covers records processing, not exam quality.
- **Biggest doubt:** four buyers, all large integrators that can build this in-house, selling into one agency. Much of the form check may be a completeness rule (bar 2); only rationale adequacy needs judgment.

### 4. Police stop-report legal-sufficiency screen — `outside`

- **Buyer:** audit and risk units in departments under court oversight; monitors; city inspectors general.
- **Decision:** for each stop / frisk / search report: "does the narrative articulate a sufficient legal basis?" → yes / no / abstain, per action.
- **Why not done today:** supervisors approve nearly everything; the audit unit samples reports per command; monitors review a few hundred videos out of millions.
- **Evidence:**
  - NYPD's audit unit samples stop reports from every command; officers filed no report in 18% of stops in Q4 2025 — [33rd Monitor Report, 2026-09](https://legalaidnyc.org/wp-content/uploads/2026/09/33rd-Monitor-Report-.pdf).
  - Stanford / Michigan / UC Davis study proposes AI screening for the monitor — [Stanford Law, 2026-04-29](https://law.stanford.edu/2026/04/29/what-can-ai-tell-us-about-nypd-street-stops/).
  - An Arizona court refused to find probable cause on an AI-drafted report — [NYU brief, 2026-11](https://www.law.nyu.edu/documents/who-wrote-police-report).
- **Incumbents checked:** Truleo and Axon Draft One work from body-camera audio and draft reports; no narrative sufficiency check found — [EFF, 2025-07](https://www.eff.org/deeplinks/2025/07/axons-draft-one-designed-defy-transparency). Polis not confirmed.
- **Biggest doubt:** the buyer set is a few dozen departments, and the larger failure is stops with no report at all, which needs audio or video (bar 3) and is Truleo's ground.

### 5. Guardianship and conservatorship annual-report screen — `outside`

- **Buyer:** state court administrations and court audit programmes (Texas, Minnesota models).
- **Decision:** for each annual accounting or wellbeing report: "refer for audit?" → yes / no / abstain, plus reason class.
- **Why not done today:** many courts log filings without examination; audit teams reach a fraction.
- **Evidence:**
  - Courts approve accountings without examination — [Senate Aging testimony, 2018-11-28](https://www.aging.senate.gov/download/sca_boyko_11_28_18?download=1).
  - Texas runs targeted reviews to pick cases for full audit — [Texas programme report, FY25](https://txcourts.gov/media/1461836/gafedp-annual-report-fy-25.pdf).
  - Minnesota requires transaction-level e-filing and has a complaint backlog — [MN legislative report, 2025](https://www.lrl.mn.gov/docs/2025/Other/250799.pdf).
  - Oregon calls its monitoring a patchwork — [Oregon review](https://www.courts.Oregon.gov/programs/family/guardianship-conservatorship/Documents/ComprehensiveReviewOfMonitoringReport-Finalized.pdf).
- **Incumbents checked:** no AI vendor found. Filing software exists ([Carahsoft / Societal Systems](https://www.carahsoft.com/societal-systems)).
- **Biggest doubt:** courts have little money and buy slowly (bar 6), volume per court is low so a hosted LLM would do (bar 5), and half the signal is arithmetic on accounts (bar 2).

## 4. Notes for the next round

- The lens is crowded. Of 24 candidates searched, 17 died on incumbents that shipped AI in 2025–2026. "Sample → 100%" is now the stock pitch of vertical AI vendors.
- Survivors share a shape: the reviewer is a compliance or oversight function with no revenue upside, and the items arrive through a channel another team owns.
- No survivor needs offline or laptop-CPU inference. Only #1, #2 and #6 have volume where per-decision cost matters.
- Unverified items to check before any write-up: named speech-analytics vendors for #2; Zendesk / Medallia / Sedgwick for #1; whether VA contractors already run automated checks for #3.
- A side finding, not pursued: AI-drafted police reports create a new verdict ("does the draft agree with the transcript?") with no audit trail today.
