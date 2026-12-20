# Round 2 — Physical-hazard text lens (decision hunt notes)

- Date: 2026-12-20
- Lens: human-written text about physical-world conditions, where an item-by-item decision is long overdue.
- Status: working notes, not a report. Rankings are opinion. Shortlist / park / reject calls are the user's.
- **Source caveat: every source is snippet-only `[S]`** (search-result summaries; page not opened) except one GOV.UK landing page that was fetched `[F]` and held only dates. Claims marked *(own knowledge)* had no search support and need checking.
- 33 searches and 1 fetch were run. No personal information was used in any query.
- Candidates already killed in round 1 were not repeated: SIF-potential tagging, pre-task hazard forms, DVIR defect notes, technician completion notes, shift-log follow-up, daily logs → notice, fire-system deficiency reports, work-request priority, dig tickets, downed-wire reports, nuclear condition reports, aviation safety reports.

## 1. Candidates (36)

Today: N = not decided at all; Q = queue order; K = keyword or configured rule; S = sampled; H = a human decides each one.

| # | Candidate | Buyer | Text and owner | Typed decision | Volume | Today | Documented loss |
|---|---|---|---|---|---|---|---|
| 1 | Awaab's Law hazard-awareness gate | English social landlords (councils, housing associations); later private landlords and agents | Repair requests, call notes, emails, complaints, operative visit notes / landlord | Does this item make us "aware" of a potential emergency or significant hazard? emergency / significant / out of scope / abstain | ~4M social homes; several contacts per home a year (estimate) | H at the repairs desk only; K on calls; N on operative notes, complaints, emails | Awaab Ishak death; Ombudsman severe maladministration findings; disrepair claims up 392% in five years [E1–E6] |
| 2 | US multifamily maintenance hazard gate | Property managers | Resident requests / manager | Emergency yes/no; hazard class | Millions a year | K (operator-configured rules in AI agents) | Flower Branch explosion 2016: residents' gas-smell reports not passed on [E9] |
| 3 | Condo critical-repair review | Mortgage lenders | HOA minutes, engineer reports, questionnaires / HOA, obtained by lender | Critical repairs or unsafe conditions: yes / no | Every condo loan | H; vendors | Surfside collapse 2021 *(own knowledge)*; Fannie Mae ineligibility rule [E10] |
| 4 | Hospital work order → life-safety deficiency gate | Hospital facilities directors | Maintenance work orders and rounding notes in the CMMS / hospital | Is this a Life Safety Code deficiency needing an ILSM assessment? yes / no / abstain | 50k–150k work orders a year per large hospital *(own knowledge)* | Tick box by the technician; N for most | Joint Commission: assessment needed for any deficiency "when it becomes apparent"; barrier and door findings top survey lists [E11–E12] |
| 5 | Home-builder warranty request → defect gate | Production home builders | Homeowner warranty requests / builder | Systemic or structural defect: yes / no | Tens of thousands a year per large builder | AI triage shipped | Construction-defect litigation *(own knowledge)* |
| 6 | Loss-control recommendation triage | Commercial P&C carriers | Risk-engineer survey narratives / carrier | Critical recommendation: yes / no | 100Ks of surveys | Vendor AI | — |
| 7 | 311 request hazard priority | Cities | Service-request text / city (often public) | Life-safety hazard: yes / no; priority | Millions a year in large cities | K per division; Q | Tree-fall and building-collapse suits *(own knowledge)* |
| 8 | Inspection report → un-acted recommendation gate | Bridge owners (cities, counties), state DOT oversight units | Inspection report narratives and repeat recommendations / owner and state | Is this a repeated, un-actioned recommendation on a load-path element? yes / no | ~620k US bridges, inspected every 12–24 months *(own knowledge)* | N: ratings are tracked, narrative recommendations are not | Fern Hollow collapse 2022; NTSB cites "lack of action on repeated recommendations" [E13] |
| 9 | Mine workplace-exam record gate | Mine operators | Exam books / operator | Hazard recorded without correction: yes / no | Every shift | Supervisor countersign | MSHA cites hazards "identified on workplace examinations" and not corrected [E14] |
| 10 | School work orders → asbestos / lead hazard | School districts | Work orders, custodial reports / district | Possible damaged asbestos or lead: yes / no | 10Ks a year per large district | N | Philadelphia: first district criminally charged under AHERA (June 2025) [E15] |
| 11 | Water-utility complaint surveillance | Water utilities | Customer complaints / utility | Water-quality anomaly: yes / no | Low thousands a year | K, thresholds | Flint *(own knowledge)* |
| 12 | Special-inspection discrepancy gate | General contractors, owners | Third-party inspection daily reports / owner | Unresolved nonconformance: yes / no | Daily per project | H, patchy | Hard Rock New Orleans, FIU bridge *(own knowledge)* |
| 13 | Claim notes → underwriting hazard referral | P&C carriers (personal and small commercial property) | Adjuster file notes, contractor reports / carrier | Does this note reveal a physical condition underwriting should know before renewal? yes / no + hazard class | Millions of claim files a year per large carrier | N or rare manual referral | No public loss case found; long-noted industry gap [E16] |
| 14 | Driver–dispatch message safety flag | Motor carriers | In-cab and text messages / carrier (inside telematics vendor) | Fatigue, illness or defect statement: yes / no | Millions of messages | N | Nuclear verdicts $3.4B across 12 cases in 2025; fatigue cases [E17] |
| 15 | Short-term rental guest message / review hazard gate | Platforms, large managers | Guest messages, reviews / platform or manager | Life-safety hazard: yes / no | Millions | AI task creation shipped | 19 CO deaths claimed by plaintiffs since 2013 [E18] |
| 16 | Food-plant insanitary-condition escalation gate | Corporate food-safety heads at multi-plant meat, poultry and ready-to-eat firms | FSIS noncompliance records, pre-op sanitation notes, pest-contractor reports / firm | Does this record, with the plant's history, signal a systemic insanitary condition needing corporate escalation? yes / no | 69 noncompliance records in a year at one plant; hundreds of pre-op notes a week per plant (estimate) | Plant closes each record locally; N at corporate | Boar's Head 2024: 69 records, deadly listeria outbreak, plant closed, DOJ inquiry [E19] |
| 17 | Building Safety Act occurrence gate | Accountable persons for English higher-risk buildings | Resident reports, contractor notes / landlord | Is this a reportable "safety occurrence"? yes / no | Low per building | H | Grenfell *(own knowledge)*; 10-day reporting duty [E7] |
| 18 | Fire-risk-assessment action extraction | UK landlords | Assessor PDFs / landlord | Action severity and due date | 10Ks of reports | Vendor AI | — |
| 19 | Gas-odour mentions in non-emergency utility channels | Gas utilities | Billing chats, emails / utility | Leak report: yes / no | Large | K works ("smell gas") | NTSB cases [E9] |
| 20 | Elevator callback notes | Building owners, elevator contractors | Service logs / contractor | Safety hazard: yes / no | Moderate | H | — |
| 21 | Tree service requests | City parks departments | 311 text / city | Imminent failure risk: high / low | 100k+ a year in one large city *(own knowledge)* | Category menus, Q | Tree-fall settlements *(own knowledge)* |
| 22 | Pest-contractor report recommendations | Food retailers, plants | Service reports / client | Open recommendation needing action: yes / no | Weekly per site | Portal checklists | Family Dollar $41.675M (2024) *(own knowledge)* |
| 23 | Home-care aide notes → unsafe home | Home-care agencies | Visit notes / agency | Change in condition or hazard: yes / no | Hundreds of millions of visits | S | — |
| 24 | Rental-car and equipment-rental return notes | Rental firms | Customer return comments / firm | Safety defect reported: hold yes / no | Millions, short text | N | — |
| 25 | Stormwater inspection narratives | Builders, developers | Site inspection reports / builder | Corrective action needed: yes / no | Weekly per site | Structured forms | Clean Water Act consent decrees *(own knowledge)* |
| 26 | Appraiser comments → safety / soundness | Lenders | Appraisal text / lender | Repair condition: yes / no | Millions | Appraisal QC AI | — |
| 27 | Public inspection text → restaurant fire risk | Restaurant insurers | Health and fire inspection narratives / public | Hood, grease or suppression hazard: yes / no | Millions of reports | Data vendors *(own knowledge)* | — |
| 28 | Drilling daily reports → well-control precursor | Oil and gas operators | Daily drilling reports / operator | Precursor: yes / no | Daily per rig | Real-time sensors lead | Macondo *(own knowledge)* |
| 29 | Hotline reports → imminent physical hazard | Employers | Ethics-hotline narratives / employer | Imminent hazard: yes / no | Low | Vendor triage | — |
| 30 | Highway defect reports from the public | UK councils | Web reports / council | Category 1 defect: yes / no | 100Ks | Inspector visit | Highways Act claims *(own knowledge)* |
| 31 | Dam and tailings inspection logs | Dam owners, miners | Inspection narratives / owner | Un-actioned concern: yes / no | Low | Engineer review | Edenville, Brumadinho *(own knowledge)* |
| 32 | Kitchen-hood cleaning reports | Restaurant chains | Contractor reports / chain | Uncleaned or inaccessible duct: yes / no | Quarterly per site | N | Duct fires *(own knowledge)* |
| 33 | Transit rider complaints → safety defect | Transit agencies | Complaints / agency | Safety defect: yes / no | 10Ks | Category menus | — |
| 34 | Manufactured-home complaint → class defect | Home manufacturers | Complaints / maker | Possible class defect (24 CFR 3282 Subpart I): yes / no | Low | H | — |
| 35 | Scooter and bike-share rider reports | Operators | In-app reports / operator | Pull from service: yes / no | Millions | Rule: any report pulls | Brake-failure suits *(own knowledge)* |
| 36 | Crane and lift thorough-examination reports | Plant owners | Examiner reports / owner | Defect needing immediate action: yes / no | Moderate | Coded by examiner | — |

## 2. Pre-screen (15 screened)

| # | Candidate | Searches | Result | Why |
|---|---|---|---|---|
| 1 | Awaab's Law awareness gate | 7 + 1 fetch | **Survives, with a partial incumbent** | Duty starts when the landlord "becomes aware", including "through another route" than a tenant report [E2]. Guidance requires triage into emergency / significant / out of scope [E1]. Phase 2 (30 Nov 2026) added hazards such as excess cold, electrical and falls [E1, E3]; a private-rented extension has an impact assessment [E5]. Incumbents read only part of the text: Xdroid (Avoira) and Puzzel classify damp-and-mould **calls**; NEC scores homes from structured data; Fixflo reads fire-risk reports [E6, E8]. Nothing found that reads operative notes, emails and complaints. |
| 2 | US multifamily hazard gate | 2 | **Killed: incumbent** | AppFolio Realm-X Maintenance Performer (June 2025) and EliseAI triage emergencies on operator-configured rules, with photo review [E20]. |
| 3 | Condo critical-repair review | 1 | **Killed: incumbent** | Rexera (ex-InspectHOA) sells an AI Fannie/Freddie condo review in under four hours [E10]. |
| 4 | Hospital life-safety gate | 3 | **Survives, pain weakly evidenced** | Joint Commission FAQ: an ILSM assessment "must be made for any deficiency when it becomes apparent" [E11]. Barrier penetrations, non-latching fire doors and documentation lead 2025 surveyor findings [E12]. CMMS vendors market ILSM permits and tracking, none a text gate [E12]. No citation count or money figure found. |
| 5 | Builder warranty gate | 1 | **Killed: incumbent** | ECI AvidWarranty AI categorises and routes requests (Feb 2025); HIRAM AI checks coverage [E21]. |
| 6 | Loss-control triage | 1 | **Killed: incumbent** | Insurity loss-control AI assigns recommendations; Duck Creek "Loss Control Survey AI"; Munich Re mines survey data [E22]. |
| 7 | 311 hazard priority | 1 | **Killed: buyer and rules** | Toronto sets priority by division rules; Philadelphia's app categorises with AI; New Orleans and Kansas City are adding AI intake [E23]. Fragmented public buyers. |
| 8 | Un-acted inspection recommendation | 2 | **Survives, weak buyer** | NTSB names inaction on repeated report recommendations as a cause at Fern Hollow and tells FHWA to teach it [E13]. Only research found: Illinois, Iowa, Indiana/Purdue, Transport for NSW proof of concept [E24]. No product. |
| 9 | Mine exam records | 1 | **Killed: buyer incentive** | The record is the enforcement evidence; operators are advised to record correction dates, which is a form fix [E14]. |
| 10 | School asbestos work orders | 1 | **Killed: buyer** | Pain is strong [E15] but the failure was skipped inspections and unfunded repairs; the district's fix was tracking software and budget. |
| 12 | Special-inspection discrepancies | 1 | **Killed: incumbents nearby, no loss evidence** | Nomic and InspectMind AI (YC) market inspection-report tracking and QA [E25]. |
| 13 | Claim notes → underwriting referral | 2 | **Survives, pain unquantified** | No product or documented workflow found; closest are claim-side alerts and text mining for pricing models [E16]. |
| 14 | Driver–dispatch messages | 1 | **Killed: no evidence** | No case found that turned on a dispatch message; data sits in the telematics vendor [E17]. |
| 15 | Short-term rental hazard gate | 2 | **Killed: incumbent** | Guesty ReplyAI Autopilot, Hostaway AI and Breezeway turn guest messages into ranked tasks [E26]. |
| 16 | Food-plant escalation gate | 2 | **Survives, incumbents emerging** | FSIS review says repeated findings can "collectively signal a broader systemic failure" [E19]. Vendors market generic trend detection; Trustwell shipped an AI documentation tool (July 2026); Hygiena bought KLEANZ [E27]. No record-level escalation gate found. |

Not searched, killed on reasoning: 11 (low volume, thresholds work), 17 (low volume; fold into 1), 18 (Fixflo Aidenn, Property Actions [E8]), 19 (a keyword works), 20, 24, 33, 34 (thin text or tiny market), 21, 30, 31 (public buyers, low budgets), 22 (portals already structure open recommendations), 23 (outside the space), 25, 35, 36 (rules), 26, 27, 29 (incumbents, *own knowledge*), 28 (sensors lead), 32 (niche).

## 3. Top 5

Ranked by my opinion of problem, decision, buyer and gap. Model accuracy was not judged.

### 1. Awaab's Law hazard-awareness gate (candidate 1)

- **Pitch.** Read every repair request, call note, email, complaint and operative visit note; decide whether it puts the landlord on notice of an emergency or significant hazard; start the statutory clock and keep the triage record.
- **Buyer.** Director of repairs or compliance at English social landlords. The private rented sector follows if the extension is made.
- **Decision.** Emergency / significant / out of scope / abstain to a surveyor, per item, with the hazard type.
- **Why not done today.** Triage happens only where a tenant rings the repairs line. An operative who notes mould while fixing a boiler, or a complaint letter that mentions cold, starts the same clock, and nobody reads those item by item.
- **Evidence.** Triage duty and "another route" awareness [E1, E2]; Phase 2 in force 30 Nov 2026 [E3]; Ombudsman findings through 2026, with records back to 2019 in one case [E4]; claims up 392% and legal costs up 427% in five years, and Clyde & Co expects claims on procedural compliance [E5]; a director says AI "will be the only thing that really makes Awaab's Law effective" [E6].
- **Incumbents checked.** Xdroid (Avoira), Puzzel, Genesys (call classification); NEC Housing (risk index from structured data); Switchee (sensors); Leeds Beckett AI-DOMP; Fixflo Aidenn (fire-risk reports); Unify (deadline chasing). Not checked by name: Mobysoft, Housemark, Plentific, Voicescape, Civica, MRI, Aareon [E6, E8].
- **D-003 fit.** Arguable. For: the model interprets damp, cold, electrical and structural conditions in homes for a payer who is liable. Against: no device or sensor; D-003 says "gadgets and retrofits that perceive". It pairs naturally with home sensors (Switchee, Aico) as a second evidence stream.
- **Biggest doubt.** A landlord may not want more clocks started than it can meet; the binding constraint is surveyors and repairs, not triage. Contact-centre AI vendors can extend from calls to notes.

### 2. Claim notes → underwriting hazard referral (candidate 13)

- **Pitch.** Read every adjuster note and contractor report on property claims; flag physical conditions the underwriter never saw (old wiring, roof at end of life, vacancy, unrepaired prior damage) before renewal.
- **Buyer.** Head of property underwriting or portfolio management at personal-lines and small-commercial carriers and MGAs.
- **Decision.** Refer to underwriting: yes / no, with hazard class; abstain when the note is ambiguous.
- **Why not done today.** Claims and underwriting sit in separate systems and teams; referral depends on an adjuster choosing to send an email.
- **Evidence.** Thin. No documented workflow or product found; text mining is used for pricing and claim alerts [E16]. No public loss figure.
- **Incumbents checked.** Cotality, Nearmap/Betterview, CAPE (imagery scores); Sedgwick, CLARA-type claim alerts; Decerto referral logic. None reads claim notes for underwriting [E16]. Shift, Guidewire and Duck Creek not checked by name.
- **D-003 fit.** Weak to arguable. The adjuster is the sensor; the model interprets a building's condition for a payer. It sits beside our idea 1 (insurer loss evidence), so check overlap.
- **Biggest doubt.** Non-renewing on claim-file findings draws regulatory and fairness scrutiny (regulators are already watching property-condition AI [E16]), and carriers may already do this in-house without publishing it.

### 3. Food-plant insanitary-condition escalation gate (candidate 16)

- **Pitch.** Read every FSIS noncompliance record, pre-op sanitation note and pest-contractor report across plants; decide which ones, with history, signal a systemic problem that corporate must own.
- **Buyer.** Corporate vice-president of food safety at multi-plant meat, poultry and ready-to-eat producers.
- **Decision.** Escalate to corporate: yes / no, with a repeat-condition link; abstain.
- **Why not done today.** Each record is closed at the plant with a corrective action; nobody judges the series.
- **Evidence.** Boar's Head: 69 noncompliance records in a year, mould, insects, dripping condensation; outbreak, closure, DOJ inquiry; a second plant drew dozens more in 2025 [E19].
- **Incumbents checked.** Trustwell/FoodLogiQ (AI documentation, July 2026), SafetyChain, Hygiena KLEANZ + SureTrend, IONI (audit AI) [E27]. Redzone and Corvium returned nothing.
- **D-003 fit.** Arguable, same reasoning as pick 1: physical plant conditions read through inspector text. No sensing device.
- **Biggest doubt.** The firm already knew, as in the product-safety vetting; the failure may be will, not detection. A written escalation record is also discoverable.

### 4. Hospital work order → life-safety deficiency gate (candidate 4)

- **Pitch.** Read every facilities work order and rounding note; decide whether it describes a Life Safety Code deficiency so the required interim-measures assessment is opened and documented.
- **Buyer.** Hospital facilities or safety director; health-system compliance.
- **Decision.** Life-safety deficiency: yes / no / abstain, with the element (barrier, door, egress, suppression, alarm).
- **Why not done today.** The technician ticks a box; a ceiling-tile or door-latch ticket is rarely recognised as a barrier or egress deficiency.
- **Evidence.** Joint Commission FAQ on immediate assessment; 2025 surveyor findings on barriers, doors and documentation [E11, E12]. No fine or citation count found.
- **Incumbents checked.** Brightly/Siemens, FSI, Facilio, UpKeep, OxMaint, mPulse: ILSM permits and tracking, no text gate found [E12]. Nuvolo and TMA not checked.
- **D-003 fit.** Arguable to weak. Physical building conditions, interpreted for the owner; no device.
- **Biggest doubt.** A missed assessment costs a survey finding, not money. Budget and urgency are unproven.

### 5. Inspection report → un-acted recommendation gate (candidate 8)

- **Pitch.** Read each bridge inspection report against its predecessors; flag recommendations on load-path elements that repeat without action.
- **Buyer.** State DOT bridge-programme oversight units; large city and county owners; their inspection consultants.
- **Decision.** Repeated and un-actioned on a critical element: yes / no; priority.
- **Why not done today.** Condition ratings are tracked in bridge-management software; narrative recommendations are not.
- **Evidence.** NTSB on Fern Hollow: "lack of action on repeated recommendations from bridge inspection reports"; the collapse "could have been prevented" [E13].
- **Incumbents checked.** No product. Research only: Illinois, Iowa, Indiana/Purdue, Texas plan, Transport for NSW [E24]. AASHTOWare BrM AI not found.
- **D-003 fit.** Closest to "autonomous inspection" in the space scope, and it pairs with drone and vision inspection output. Still text, not sensing.
- **Biggest doubt.** Public buyer, long procurement, and the cause was unfunded repairs: a flag does not buy steel.

## 4. What this round adds

- The pattern holds: **a duty that starts on "awareness", plus text that makes the firm aware without anyone reading it.** Awaab's Law states this in terms and adds dated clocks, which the product-safety gate lacked.
- Incumbent AI in this lens stops at the front door (calls and tenant chat). Notes written by the firm's own operatives, inspectors and adjusters are the unread text in picks 1, 2, 3 and 5.
- D-003 fit is weak across the lens. None of the five involves a device. The honest framing is "interprets the physical world through human reports"; whether that belongs in Physical AI is the user's call.
- Every surviving pick shares one doubt from round 1: the buyer may prefer not to know.

## 5. Evidence

All `[S]` unless marked.

| ID | Claim | Source | Date |
|---|---|---|---|
| E1 | Landlords should triage a potential hazard into emergency, significant or out of scope; Phase 1 from 27 Oct 2025, further hazards from 30 Nov 2026 | [Shelter](https://england.shelter.org.uk/professional_resources/legal/housing_conditions/responsibility_for_repairs/hazards_in_social_housing_under_awaabs_law/); [GOV.UK triage guidance](https://www.gov.uk/government/publications/awaabs-law-phase-2-hazards-guidance-for-social-landlords/awaabs-law-phase-2-guidance-to-support-triaging-of-hazards) | 2026 |
| E2 | Duty applies when the "landlord becomes aware of a potential hazard through another route"; first awareness is Day Zero; 10 working days to investigate, 24 hours for emergencies | [GOV.UK tenant guidance](https://www.gov.uk/government/publications/awaabs-law-guidance-for-tenants-in-social-housing/awaabs-law-guidance-for-tenants-in-social-housing); [GOV.UK draft landlord guidance](https://www.gov.uk/government/publications/awaabs-law-draft-guidance-for-social-landlords/awaabs-law-draft-guidance-for-social-landlords) | 2025-06 (draft); final wording not verified |
| E3 | "Phase 2 of Awaab's Law came into force on 30 November 2026"; page updated the same day | [GOV.UK landlord guidance](https://www.gov.uk/government/publications/awaabs-law-guidance-for-social-landlords/awaabs-law-guidance-for-social-landlords-timeframes-for-repairs-in-the-social-rented-sector) `[F]` landing page only | 2026-11-30 |
| E4 | Ombudsman findings: Citizen (severe maladministration, Dec 2025), Connexus (Feb 2026), Two Rivers (Mar 2026, reports since 2019), Town and Country (Apr 2026), Paragon Asra (Apr 2026); £40,000 award against a London borough | [Citizen](https://www.housing-ombudsman.org.uk/decisions/citizen-housing-group-limited-202431874/); [Two Rivers](https://www.housing-ombudsman.org.uk/decisions/two-rivers-housing-202526719/); [Paragon Asra](https://www.housing-ombudsman.org.uk/decisions/paragon-asra-housing-limited-202522884/); [Local Government Lawyer](https://localgovernmentlawyer.co.uk/housing-law/397-housing-news/56727-ombudsman-awards-40-000-in-compensation-to-residents-of-london-borough-after-council-failings-in-damp-and-mould-complaints) | 2025-12 to 2026-04 |
| E5 | Disrepair claims up 392% and legal spend up 427% in five years (report undated in snippet); Phase 2 claims expected on procedural compliance; private-rented extension impact assessment; over 80% of landlords say they invested in capacity (May 2026) | [Local Government Lawyer](https://localgovernmentlawyer.co.uk/housing-law/397-housing-news/98988-housing-condition-claims-against-councils-rise-nearly-400-in-five-years-report); [Clyde & Co](https://www.clydeco.com/en/insights/2026/08/awaab-s-law-phase-2-the-next-compliance-challenge); [PRS impact assessment](https://assets.publishing.service.gov.uk/media/6ac79567a57ddfe32196a92e/Extending_Awaab_s_Law_to_private_rented_tenancies_and_to_licences_-_impact_assessment.pdf); [Test and Learn report](https://www.gov.uk/government/publications/awaabs-law-phase-1-test-and-learn-research-report/awaabs-law-test-and-learn-research-report-executive-summary-accessible-version) | 2026 |
| E6 | Wolverhampton Homes / NEC AI pilot on ~100 homes; Xdroid and Puzzel classify damp-and-mould calls; "AI will be the only thing" quote; Switchee warns of baking in reactivity | [Big Issue](https://www.bigissue.com/news/housing/awaabs-law-damp-mould-social-housing-ai); [Avoira Xdroid](https://avoira.com/wp-content/uploads/2025/09/Xdroid-Social-Housing-1.pdf); [Puzzel](https://www.puzzel.com/blog/lq-conversational-intelligence); [Inside Housing](https://www.insidehousing.co.uk/news/concern-about-incorrect-charges-for-repairs-comes-amid-belief-that-ai-is-only-thing-that-will-make-awaabs-law-effective-92507) | 2025-07 to 2026 |
| E7 | Principal accountable person must run an occurrence reporting system; report within 10 days | [GOV.UK](https://www.gov.uk/guidance/operating-a-mandatory-occurrence-reporting-system) | undated |
| E8 | Fixflo Aidenn AI Remedials (fire-risk reports only); Property Actions "launching soon"; Unify compliance chasing | [Fixflo](https://help.fixflo.com/support/solutions/articles/61000316640-aidenn-compliance-ai-remedials); [Property Actions](https://propertyactions.pages.dev/); [Unify](https://unify.ai/solutions/social-housing/compliance-monitoring) | 2026 |
| E9 | Flower Branch: the utility "wasn't notified of residents who had reported smelling gas"; NTSB PAR-19/01 | [Maryland testimony](https://mgaleg.maryland.gov/cmte_testimony/2021/ecm/477_01132021_16810-557.pdf); [NTSB](https://www.ntsb.gov:443/investigations/AccidentReports/Reports/PAR1901.pdf) | 2019; 2021 |
| E10 | Fannie Mae: projects needing critical repairs are ineligible; Rexera AI condo review | [Fannie Mae FAQ](https://singlefamily.fanniemae.com/media/document/pdf/faqs-project-standards-requirements); [Rexera](https://rexera.com/?p=1494) | 2026; undated |
| E11 | ILSM assessment "must be made for any deficiency when it becomes apparent (immediately)" | [Joint Commission FAQ](https://jointcommission.org/standards/standard-faqs/home-care/life-safety-ls/000001318) | undated |
| E12 | 2025 surveyor findings: barrier integrity, fire doors, documentation; vendors list ILSM permits and deficiency tracking; new Physical Environment chapter from 2026-01-01 | [Surveyor Newsletter 2025](https://online.flippingbook.com/view/1026811495/44-45); [HFM](https://www.hfmmagazine.com/top-five-findings-care-environments); [ASHE](https://www.ashe.org/joint-commission-standards-receive-significant-updates); [Brightly/Siemens](https://www.assetmanagement.siemens.com/en-gb/blog/four-ways-a-healthcare-cmms-can-improve-hospital-operations-and-patient-care) | 2025–2026 |
| E13 | Fern Hollow: "lack of action on repeated recommendations from bridge inspection reports"; recommendations H-24-001 to -011 | [NTSB release](https://www.ntsb.gov/news/press-releases/pages/nr20240221.aspx); [NTSB letters](https://www.ntsb.gov/safety/safety-recs/recletters/H-24-001-011.pdf) | 2024-02-21 |
| E14 | MSHA cites hazards "identified on workplace examinations" and not corrected; 215,000 of 706,000 violations not verified corrected by the due date | [DOL](https://www.dol.gov/newsroom/releases/msha/msha20230328); [DOL OIG](https://oig.dol.gov/public/reports/oa/2021/05-21-002-06-001.pdf) | 2023-03-28; 2021 |
| E15 | Philadelphia school district criminally charged under AHERA; deferred prosecution; budget $21M → $61M | [Chalkbeat](https://www.chalkbeat.org/philadelphia/2025/06/26/federal-government-criminally-charges-philly-school-district-for-asbestos); [WHYY](https://whyy.org/articles/philadelphia-schools-asbestos-inspection-failures/) | 2025-06-26 |
| E16 | Claim-note text used for pricing models and claim alerts, no underwriting referral loop found; regulators watching property-condition AI | [Carrier Management](https://www.carriermanagement.com/features/2021/07/28/224035.htm); [CAS](https://casact.org/sites/default/files/2021-08/PI1-Mining_for_Gold_Text_Analytics_in_Insurance.pdf); [Risk & Insurance](https://riskandinsurance.com/rethinking-claims-intelligence-with-early-intervention-tools/); [Property Insurance Coverage Law](https://www.propertyinsurancecoveragelaw.com/blog/artificial-intelligence-is-inspecting-your-roof-and-deciding-your-insurance-future-insurance-regulators-are-paying-attention/) | 2021–2026 |
| E17 | Nuclear verdicts $3.4B across 12 cases in 2025; $104M fatigue verdict | [TT News](https://www.ttnews.com/articles/nuclear-trucking-2025); [FreightWaves](https://www.freightwaves.com/news/jury-awards-104m-in-wrongful-death-verdict-against-major-us-carrier) | 2025–2026 |
| E18 | 19 CO deaths in Airbnb rentals since 2013 (plaintiffs' figure) | [NBC New York](https://www.nbcnewyork.com/news/national-international/airbnbs-silent-killer-19-carbon-monoxide-deaths-in-10-years-but-detectors-still-not-required/4908278/) | 2023 |
| E19 | Boar's Head: 69 noncompliance records in a year; FSIS says repeated findings can "collectively signal a broader systemic failure"; DOJ and inspector-general inquiries; more records at a second plant in 2025 | [PBS](https://www.pbs.org/newshour/nation/records-show-boars-head-plant-linked-to-deadly-outbreak-broke-food-safety-rules-dozens-of-times); [NBC](https://www.nbcnews.com/business/business-news/usda-documented-insects-slime-boars-head-plants-records-show-rcna187652); [Food Safety News](https://www.foodsafetynews.com/2026/06/publishers-platform-where-did-the-boars-head-investigations-go-hello-doj-and-usda-inspector-general.md) (opinion) | 2024–2026 |
| E20 | AppFolio Realm-X Maintenance Performer and EliseAI emergency triage on configured rules | [AppFolio](https://www.appfolio.com/product-demos/realm-x-performers); [EliseAI](https://eliseai.com/maintenance) | 2025–2026 |
| E21 | ECI AvidWarranty AI triage; HIRAM AI | [ECI](https://ecisolutions.com/products/avidwarranty/features/ai-powered-warranty-management); [HIRAM](https://hiramis-ai.pages.dev/) | 2025 |
| E22 | Insurity loss-control AI; Duck Creek session; Munich Re | [Insurity](https://insurity.com/platform/loss-control); [Duck Creek](https://events.duckcreek.com/formation26/session/3897116/loss-control-survey-ai-faster-smarter-risk-findings); [Munich Re](https://www.munichre.com/specialty/north-america/en/insights/risk-management-and-claims/the-new-blueprint-for-loss-control.en.html) | 2026 |
| E23 | 311: Toronto division rules; Philly311 AI categorisation; New Orleans and Kansas City AI | [Toronto](https://www.toronto.ca/legdocs/mmis/2026/ex/bgrd/backgroundfile-287175.pdf); [GovTech](https://govtech.com/gov-experience/philadelphia-relaunches-its-philly311-app-upgrading-ux); [Axios](https://www.axios.com/local/kansas-city/2025/07/31/kansas-city-311-ai-data-bloomberg) | 2025–2026 |
| E24 | Bridge-report AI is research: Illinois, Iowa, Indiana, Texas plan, Transport for NSW | [TRB](https://rip.trb.org/View/2703687); [Iowa](https://publications.iowa.gov/53343); [Austroads](https://austroads.gov.au/publications/bridges/abc2025-091-25); [ASCE](https://www.asce.org/publications-and-news/civil-engineering-source/article/2025/09/18/texas-dot-works-to-leverage-power-of-ai) | 2025 |
| E25 | Nomic and InspectMind AI market inspection and QA review | [Nomic](https://www.nomic.ai/glossary/ai-for-test-and-inspection); [YC launch](https://www.ycombinator.com/launches/OtS-inspectmind-ai-the-ai-checker-agent-for-construction) | undated |
| E26 | Guesty ReplyAI Autopilot, Hostaway AI: messages to ranked tasks | [Guesty](https://www.guesty.com/blog/your-inbox-just-learned-how-to-operate-itself/); [Hostaway](https://www.hostaway.com/hostaway-ai/) | 2026 |
| E27 | Food-safety software AI: Trustwell (July 2026), Hygiena–KLEANZ, IONI | [Food Safety Magazine](https://www.food-safety.com/articles/keyword/178-software); [IONI](https://ioni.ai/post/ioni-how-ai-is-transforming-food-safety-audit-software); [IFT](https://www.ift.org/food-technology-magazine/can-ai-improve-food-safety) | 2026 |

## 6. Not verified

- Final Awaab's Law regulation and guidance wording on "awareness" via contractors or third parties (E2 rests on draft and tenant guidance snippets).
- Volumes for picks 1, 2 and 4 are estimates or own knowledge.
- Named incumbents not checked: Mobysoft, Housemark, Plentific, Voicescape, Civica, MRI, Aareon (pick 1); Shift, Guidewire, Duck Creek claims (pick 2); Redzone, Corvium (pick 3); Nuvolo, TMA (pick 4); AASHTOWare (pick 5).
- No money figure was found for picks 2 and 4.
