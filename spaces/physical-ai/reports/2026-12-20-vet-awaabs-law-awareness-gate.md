# The Awaab's Law awareness gate does not survive as pitched: vendors already read tenants' emails, calls, complaints, social posts and repair-job notes for hazards; only staff-written notes are left, a feature-sized gap for about 390 landlords

- **Space:** Physical AI (scope fit assessed: outside D-003)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: does not survive as pitched. A narrow slice survives weakly as a feature-sized gap. Recommendation: do not add (opinion).** The legal hook is the strongest of the 27 vettings:
  - the regulations start every clock when the landlord "becomes aware" and do not define the phrase;
  - the guidance names visits by housing officers and support staff, and maintenance staff on other jobs, as ways a landlord becomes aware;
  - the Ombudsman's first 55 Awaab determinations put "failure to identify Awaab's Law applied" at the top of its failure chart [B01–B05, B11].
- **Most of the "other routes" are already read.** Wordnerds markets a system that "scans every free-text field for hazard language" across emails, call notes, chat, social media and complaints, with Awaab's Law frameworks and named housing customers. Infinity's housing system reads every inbound email, form and social message and tags damp and mould. Netcall starts "the right statutory clock" automatically. Mobysoft lists natural-language processing of repairs job logs and notes, with Awaab tracking, at 150+ landlords. Puzzel at L&Q is moving from calls to email [B28–B33].
- **What is left is notes written by staff:** housing-officer visit notes, tenancy-sustainment and antisocial-behaviour (ASB) case notes, and third-party letters sent to non-repairs teams. No vendor was found reading these. But the Ombudsman's missed-awareness cases are mostly the resident's own repeat contacts and complaints. In the two non-repairs-route decisions checked, the information was captured. Awaab Ishak's death was not an awareness failure [B12, B19, B20].
- **The buyer is real but small.** There are 228 housing associations with 1,000+ homes and about 160 stock-holding councils, so roughly 390 buyers. Price anchors are £72k–130k contracts and an older £5-per-home damp module. My UK ceiling for a staff-notes gate is about £2–10M a year (estimate). The private rented sector extension is only at consultation; one sector source (snippet) points to 2028–2030 [B09, B10, B42, B43].
- **Hunters settled.** Hunter A reached the right conclusion with the wrong evidence: Askporter is front-door intake, and Cotality and AI-DOMP do not read text. Hunter B placed the gap correctly but drew it too wide. Pairing the gate with damp sensors does not bring it inside D-003 in any useful way: sensor alerts are not awareness in themselves, and HomeLINK and Switchee own that side [B05, B35, B36, B41].

## Question

Hunter B ranked the Awaab's Law hazard-awareness gate first in its round; Hunter A killed it as crowded. The idea reads every non-repairs text item (officer visit notes, operative notes on unrelated jobs, complaint emails, caseworker notes, councillor and MP enquiries, social posts, ASB reports). For each item it decides emergency / significant / out of scope / abstain and writes an awareness register with the time the clock started.

Is the problem real and enforced? Is the decision a judgment or a rule? Who pays? Does an incumbent already do it? Which hunter is right?

Model accuracy was out of scope by instruction. No buyer was interviewed and no vendor demo was taken. Raw notes, URLs and reasoning are in the [working notes](../sources/2026-12-20-vet-awaabs-law-awareness-gate-notes/notes.md). The hunter notes are [round 2, physical-hazard text](../sources/2026-12-20-decision-hunt-notes/round-2-physical-hazard-text.md) and [round 2, imputed knowledge](../sources/2026-12-20-decision-hunt-notes/round-2-imputed-knowledge.md).

## Findings

### 1. The law

**Text.** The Hazards in Social Housing (Prescribed Requirements) (England) Regulations 2025, SI 2025/1042, were made under Landlord and Tenant Act 1985 ss.10A–10B and came into force on 27 October 2025. GOV.UK publishes a consolidated text as amended from 30 November 2026 [B01].

**The trigger is "becomes aware of an issue of concern", and the regulations do not define "becomes aware".** An issue of concern is either:
- a matter that "is or may be" a significant or emergency hazard; or
- "a material change relating to a relevant matter of which a lessor is already aware" [B01].

**The two hazard tests are judgments.**
- A hazard is significant if "a reasonable lessor with the relevant knowledge" would make it safe within 15 working days, and emergency if within 24 hours.
- "Relevant knowledge" is what the landlord "has, or reasonably ought to have" about the occupier's health and circumstances [B02].

**The clocks** [B03]:

| Step | Clock | Regulation |
|---|---|---|
| Emergency: investigate and complete safety work | 24 hours from when the landlord becomes aware and has reasonable grounds to believe there is an emergency hazard | 5 |
| Standard investigation | 10 working days from the day after awareness. Must take into account information from "the lessee or any third party" | 6 |
| Written summary to the tenant | 3 working days after the investigation | 9 |
| Make a significant hazard safe | 5 working days after the investigation | 11 |
| Supplementary preventative work | Begin within 5 working days, or within 12 weeks if not practicable | 13 |

**Hazards covered** [B03, B04, B09]:

| Phase | Date | Hazards |
|---|---|---|
| 1 | 27 Oct 2025 | Damp and mould, plus all emergency hazards except crowding |
| 2 | 30 Nov 2026 | Adds excess cold and heat; falls on the level, on stairs and between levels; structural collapse; fire and explosions; electrical; domestic, personal and food hygiene |
| 3 | 2027 (press release; the guidance gives no date) | All remaining HHSRS hazards except overcrowding |

**What counts as "becomes aware".** The Phase 2 guidance lists the routes [B05]:
- "a routine inspection or visit (for example, by housing officers or support staff)";
- "an investigation into a different or related hazard … (for example, by maintenance staff)";
- "being notified by a third party, including contractors";
- a regulator or other body;
- "someone raising an issue on behalf of a tenant".

On who counts, the guidance says [B05]:
- A third-party report usually fixes awareness "on the date they are notified".
- A managing agent or another council department is "likely to establish the landlord's awareness".
- Whether a contractor's knowledge counts "is likely to depend on whether the contractor is, legally, acting as an agent". Landlords are told to take legal advice.
- When a maintenance officer who is an employee hears a report, that is awareness. "It is the landlord's responsibility to have internal procedures established for reporting and escalation."
- Sensor notifications "do not, in themselves, necessarily" create awareness.

Landlords "must use all available information" at triage. The guidance recommends "robust knowledge and information management processes" [B06]. The triage guidance gives call-handler prompts but says nothing about IT or about who triages [B08]. **Staff and agent notes count; independent contractors' notes may not.**

**Enforcement routes** [B07]:
- Tenants can sue for breach of the term implied by s.10A. Remedies are specific performance (regulation 19), damages and costs. "Awaab's Law does not provide for fines."
- The Housing Ombudsman adjudicates disputes.
- The Regulator of Social Housing does not take individual complaints; it judges landlords against the Safety and Quality Standard.
- Landlords have a defence of all reasonable endeavours (s.10A(5)).

**Private rented sector.**
- On 8 October 2026 the government opened a consultation, closing 18 December 2026, on extending the law to private renters, temporary accommodation, care leavers' accommodation and supported housing. Its outcome "will set the timescale". Coverage could rise from about 4M to about 9M homes [B09].
- Trowers ties the extension to the Renters' Rights Act 2025 but gives no date. Homeless Link (snippet) says the consultation assumes phases in 2028, 2029 and 2030 [B10].

### 2. Enforcement and pain

**The Ombudsman's first Awaab's Law Insight Report (2 December 2026) is the best evidence for the idea's thesis** [B11, B12]:
- **Coverage:** 55 determinations up to 31 July 2026.
- **Compliance:** in 78% of cases the landlord showed it met none of the requirements; only 7% met all.
- **Where it failed:** "Things most often went wrong from initial triage … Both service delivery and complaint handling teams failed to recognise a potential Awaab's Law case."
- **Triage:** in 65% of cases landlords "had not linked the information they received to the potential for an Awaab's Law hazard". In 45% they missed a possible material change.
- **Vulnerability:** in 21 cases with a vulnerable household, "the information was documented but not used".
- **Non-repairs routes the landlord ignored:**
  - a councillor's request and an MP's letter, at a landlord that "thought the Awaab's Law requirements might only apply after it had raised a damp and mould repair";
  - a hospital letter on file;
  - an operative's inspection report noting three dehumidifiers, visible mould and humidity "which needed urgent investigation", with "no evidence that the operative or landlord's other staff acted".

**But the same report weakens the "other routes" framing** [B13]:
- Most recognition failures it describes are the resident's own repeat contacts and complaints.
- 80% of its damp and mould cases were first reported before the law took effect.
- The remedies it proposes are triage, records, ownership and training, not technology.

**The Ombudsman will check recognition.** Its expectations page says it will look at "whether it recognised Awaab's Law might apply". A hazard raised in a complaint runs on both clocks "concurrently". It asks for "call and email records" and "system notes" as evidence [B14]. Its 2025-26 annual review asks landlords to audit whether complaints teams can identify Awaab cases [B15].

**The money per case is small.**
- 2025-26: compensation of £4.8M across 8,783 determinations, averaging £703 per upheld case. Severe maladministration findings fell from 714 to 470 [B15].
- 2024-25: £5.4M, over 40% of it for leaks, damp and mould [B16].

**Information failures are chronic.**
- The Ombudsman's 2023 knowledge-and-information report found two in three maladministration findings had information failings, and 93% of 315 complaint handlers had data problems.
- Repair logs record "an operative's visit but not what they did".
- In one case, all the records sat on a contractor's database [B17].

**Cases where a non-repairs route was tested** [B18, B19, B20]:

| Case | Route | Result |
|---|---|---|
| Sanctuary 202427340 (Aug 2025, pre-Awaab) | Resident raised damp at a 2022 visit; the operative took photos | No steps taken; severe maladministration, £2,464 |
| Hull 202537227 (Mar 2026) | Tenancy officer's routine visit | **Captured**; inspection three weeks later; failures came afterwards |
| Sanctuary 202519852 (Jan 2026) | Reported while attending another repair | **Captured**; inspection raised, but late |
| Awaab Ishak (Prevention of Future Deaths report, 2022) | Health visitor letter, 9 Jul 2020 | RBH inspected on 14 Jul 2020 and confirmed mould; the failure was its policy of waiting on the disrepair claim. None of the coroner's five concerns is about routing |
| Severe-maladministration learning report (Oct 2025) | GP letters (Stoke, Ealing) | Landlords mostly already knew; the failure was acting |

**Regulator.**
- Haringey received a C4 consumer grade on 28 October 2026, with a repairs backlog that includes damp and mould cases.
- Kirklees and Kingston received C3 on 14 October 2026; both had stock-condition data gaps.
- An LGC analysis (snippet) found 48 of 54 landlords failing after a first inspection are councils [B21].
- I did not get a full count of judgments that cite damp.

**Disrepair claims.**
- The FCA's interim review found about 61,000 claims handled by professional representatives in 2025, up 88% since 2022. Tenants kept only 56% of a typical £2,000 award [B22].
- A claimant firm's survey of 81 councils found claims up 392% and legal costs up 427% in five years [B23].
- Lambeth's disrepair bill was £35.1M in 2025/26 on draft accounts, per a partisan source [B23].
- Clyde & Co expects claims to test procedural compliance from "notification or discovery" [B24].
- **No housing-association disrepair provision was found.**

**The binding constraint looks downstream of awareness.**
- Government test-and-learn research (35 landlords) found clock starts "subjective or insufficiently defined", limited IT interoperability, surveyor and trade shortages, and some landlords over-categorising cases as emergencies [B25].
- Housemark: a median 17 emergency hazards per 1,000 homes, ranging from 0 to over 150. The share resolved within 24 hours fell from 71% to 56%. Only about 57% of landlords say their IT can report Awaab data [B26].
- The Phase 2 impact assessment counts 11.2M non-emergency repairs a year and leaves IT costs unmonetised [B27].

### 3. Incumbents: who reads which route

| Route in the pitch | Who already reads it for damp, mould or hazards | Evidence |
|---|---|---|
| Repairs calls | Xdroid (also catches mould mentioned on a rent call), Puzzel at L&Q, Netcall speech-to-text | B31, B33, B34 |
| Tenant emails, web forms, chat, WhatsApp | Infinity BRIKHousing AI assistant, Netcall intake ("the right statutory clock starts automatically"), askporter, Converse360 | B29, B31, B35, B39 |
| Complaint text | Wordnerds (complaints within its Awaab's Law framework), Leading AI (splits multi-issue complaints, including damp; no Awaab flag), partly Infinity | B28, B29, B39 |
| Social media | Wordnerds, Infinity | B28, B29 |
| Operative and repairs job notes | Mobysoft PropertySense: "Natural language processing of unstructured repairs job logs and notes" plus "Hazard tracking against Awaab's Law statutory timescales". It works at property level, not as a per-note awareness decision | B30 |
| Housing-officer visit notes; tenancy-sustainment and ASB case notes; councillor, MP and health letters to non-repairs teams | **Nobody found.** NEC wrote in November 2026 that free-text vulnerability information is "buried in the case history where no system can flag it"; its proposed fix is training and codes | B37, B40 |
| The register itself (emergency / significant / out of scope plus clocks) | Made Tech Hazard Case Management (auto-categorises from report data and household health information), Netcall, Active Housing at Southern Housing | B31, B32, B39 |

**Closest threats:**
- **Wordnerds** states the idea's thesis in its own words: the clock "starts the moment a hazard is raised on any channel", the system "scans every free-text field for hazard language", and it keeps "audit-ready metadata". It has Sovereign Network Group and Guinness as housing customers. It sells this as a diagnostic, then a 90-day pilot on historic data. It names no staff notes [B28].
- **Mobysoft** already pulls housing-system data through connectors for MIDAS, Dataverse, Salesforce and Aareon. It runs language processing over notes at 150+ landlords covering about a million homes. Housing-officer notes sit in the same systems, so adding them is a small step (opinion) [B30].

**Hunter A's three named vendors are not threats on this decision.**
- Askporter is tenant-facing intake.
- Cotality (snippet) has only an Awaab's Law guide for lenders and surveyors.
- AI-DOMP predicts from building and sensor data, in beta [B35, B36].

**Absences.** Nothing relevant was found for MRI, Orchard, Capita, Kirona, Civica (beyond a brochure case module), Salesforce Agentforce, Genesys, NICE, Granicus, Content Guru or Voicescape. This is absence after a light search. Kerv, Hitachi Solutions, Housemark tools, Mears, Wates, Vericon and Wondrwall were not checked [B40].

### 4. Settling the hunters' disagreement

| Claim | Hunter | Finding | Evidence |
|---|---|---|---|
| Askporter, Cotality and AI-DOMP pitch triage, so it is crowded | A | **Wrong on the evidence.** Askporter reads only tenant-initiated channels. No Cotality product was found. AI-DOMP uses building data and has no text | B35, B36 |
| New duties attract a vendor feature within about a year | A | **Borne out.** Since the law began: Made Tech (Dec 2025), Wordnerds (Mar 2026), Infinity (2025–26), Puzzel moving to email (Jul 2026), Mobysoft on G-Cloud 15 (Oct 2026) | B28–B33 |
| Xdroid and Puzzel classify calls only | B | Xdroid: yes. Puzzel: no longer. L&Q is extending it to email and digital channels | B33, B34 |
| NEC scores structured data | B | True. NEC itself says free-text notes go unflagged | B37 |
| Nobody watches the non-repairs routes | B | **Too wide.** Complaints, emails, call notes, chat and social posts are watched (Wordnerds, Infinity, Netcall). Repair job notes are partly watched (Mobysoft). Only staff-written case notes and third-party letters to non-repairs teams are not | B28–B31 |
| Awareness through "another route" is law | B | **True**, and stronger than B showed: the guidance names officer and support-staff visits and maintenance staff on other jobs | B05 |

**Settlement (opinion).** A was right that the pitch as written is crowded, but for reasons it did not find. B was right that a gap exists, but it is one slice of B's list: notes written by the landlord's own non-repairs staff. That slice is unsold today. It is also the slice whose text already sits in systems that Mobysoft and the housing-system vendors process.

### 5. Buyer and money

**Count** [B42]:
- 228 private registered providers own 1,000 or more homes: 17% of providers, holding 96% of the sector's 3.34M units.
- 162 councils hold a housing revenue account (snippet).
- So there are about 390 realistic buyers holding about 4.8M homes, not 1,600. The impact assessment's 1,581 stock-holding providers include about 1,100 small ones [B27].

**Price anchors** [B43]:
- Salix Homes paid Switchee £130k for 12 months of damp monitoring (PfH direct award, May 2026).
- A damp-and-mould reporting app from SafetyCulture: £72k over two years (snippet).
- An older Mobysoft damp module: £5 per home a year (snippet).

**Ceiling (my estimate).** At £0.50–2 per home a year for a staff-notes gate, a 20,000-home association pays £10k–40k a year. The UK ceiling is roughly £2–10M a year. This is a profitable-niche size, not venture scale.

**Who signs** (thin evidence) [B45]:
- Case studies name a head of digital delivery (CHP), a repairs manager (Greatwell, a Mobysoft customer), a chief information officer (Notting Hill Genesis) and a customer-insight manager (Guinness, a Wordnerds customer; snippet).
- My inference: the budget sits with the director of property or repairs, or of customer services, with digital or IT approving.
- The Ombudsman addresses its assurance message to "landlord executives" [B11].

**Procurement** [B44]:
- Housing associations are generally contracting authorities under the Procurement Act 2023. The threshold for sub-central bodies is £207,720 from January 2026.
- Comparable products sell through G-Cloud 15 (Mobysoft, Made Tech, askporter) and PfH direct awards.
- A small contract can fall under the threshold, but buyers default to frameworks. Sales-cycle length was not found.

### 6. Inputs

**The text is the landlord's own.**
- Housing-officer notes, contact history and complaints sit in the housing management system or CRM: NEC (135 customers, 3M homes), Aareon, Civica, MRI, Orchard, Dynamics 365 or Salesforce [B37, B38].
- Mobysoft's connectors show a third party can extract job notes from these systems [B30].

**Friction** [B17, B13, B26, B46]:
- Operative notes may sit in contractors' job systems. The 2023 Ombudsman report found a case where every record was on the contractor's database, and the Insight Report cites poor contractor information sharing.
- Notes carry health data, so each landlord will want a data-protection impact assessment (opinion).
- Only about 57% of landlords say their IT can report Awaab data.
- The government and HACT data standard records how a request was raised, but is not described as holding an awareness date or route.

### 7. The physical-AI angle (D-003)

**Fit is weak.** D-003 covers "gadgets and retrofits that perceive and interpret the physical world". A text model over human-written notes is neither. The space README lets a sensing gadget in when "its value is interpreting the physical world"; here the person writing the note is the sensor.

**Pairing with sensors does not rescue it (opinion).**
- The guidance says sensor risk notifications do not "in themselves" create awareness, though consistent readings should prompt investigation [B05].
- Aico HomeLINK shows 146,449 live gateways and 821,043 devices, and its case-management tool already stores tenant correspondence. Switchee serves 130+ providers and integrates with Plentific [B41].
- No vendor combining sensor and text was found. But the natural owner of that fusion is HomeLINK or Switchee, who hold the hardware, the customers and the workflow. A newcomer would sell sensors into an incumbent's estate or bolt text onto theirs. Pairing would bring the idea nominally into D-003 while making it more crowded.

### 8. Against the lessons from 27 vettings

| Pattern that killed earlier ideas | Applies here? |
|---|---|
| An incumbent already makes the decision as a 2025–2026 AI feature | **Partly.** Yes for tenant text and repair notes (Wordnerds, Infinity, Netcall, Mobysoft). Not yet for officer and caseworker notes [B28–B31] |
| The decision is really a rule | **No.** The "reasonable landlord with relevant knowledge" test and material-change detection need case history and judgment. Spotting a hazard word in one note is close to a keyword task (opinion) [B02, B11] |
| Inputs are perception, or locked in another vendor's system | **Mostly no.** The text is the landlord's own and can be extracted. Operative notes may be held by contractors [B17, B30] |
| The payer already won | Not applicable |
| Nobody is obliged or paid to look | **No.** The duty is explicit and the Ombudsman checks recognition [B05, B14] |
| The buyer is too small | **Partly.** About 390 buyers and a £2–10M ceiling (estimate) [B42, B43] |

### 9. Scorecard

Unsummed. Evidence is desk research checked on 2026-12-20; no customer accounts.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | **3.** Ombudsman primary data puts missed recognition first, and an operative's note was ignored. But most misses are tenant contacts and complaints that vendors already read, average compensation is £703, and how often misses occur in staff-written notes is unmeasured | B11–B15, B19, B20, B22, B26 | Medium: primary Ombudsman data; the residual slice is not quantified anywhere |
| Buyer and budget | **3.** About 390 buyers with a named legal duty. Adjacent products sell through G-Cloud and PfH. The budget owner is unclear, and councils (the worst performers) have the tightest budgets | B21, B42–B45 | Low: no procurement notice for a text product; signer inferred from case studies |
| Product advantage | **2.** The unsold slice is narrow. Mobysoft already processes notes with Awaab tracking, Wordnerds sells "every free-text field", housing-system vendors own the notes, and the register is commodity (Made Tech, Netcall) | B28–B32, B37 | Medium: vendor pages read; none of them demoed |
| Acquisition and distribution | **2.** The G-Cloud shelf is open, but a newcomer needs integrations across about six housing systems and must displace vendors already in the account | B30, B32, B35, B44 | Low: no evidence of a newcomer converting |
| Economics | **2.** Price anchors are £72k–130k contracts and £5 per home a year. My estimate is £10k–40k per large customer and a £2–10M UK ceiling | B42, B43 | Low: two anchors are snippets; the price band is my assumption |
| Feasibility and delivery | **3.** The landlord owns the text and extraction is proven. Contractor-held operative notes and health data add friction | B13, B17, B30, B46 | Medium: Mobysoft's connectors are evidence; contractor data location unverified |
| Repeat demand and expansion | **3.** The duty is continuous. Phase 3 (2027) and the private rented sector (consultation; 2028–30 per one snippet) widen it. Private-sector incumbents were not checked | B04, B09, B10 | Low: expansion dates not fixed |
| Founder advantage | U | None | No founder information |

### 10. Critical risk

**Absorption of the only unsold slice.** Officer and caseworker notes sit in the same housing systems that Mobysoft already runs language processing over for Awaab tracking, and that NEC, Aareon and Infinity own. Wordnerds already sells the "every free-text field" pitch. A standalone gate would have to win in the gap before one of them adds officer notes as a field. It also has to show that misses in staff notes are frequent enough to need a machine, which no source measures.

### 11. Next test

**A staff-notes back-test at 3–5 landlords with at least 10,000 homes each, limited to six weeks.**
- **Method:** export 12 months of housing-officer visit notes, tenancy-sustainment and ASB case notes, and operative job notes. Flag items that indicate a potential emergency or significant hazard, or a material change. The landlord's compliance lead then checks each flag against its Awaab case log and repairs system.
- **Before starting:** ask each landlord what its current vendor (Mobysoft, Wordnerds, its housing system) flags today and has on a dated roadmap.

**Pass, all of:**
- at least 3 of 5 landlords release the notes within six weeks;
- the median landlord shows **at least 1 confirmed missed-awareness item per 1,000 homes per year**, meaning a note with no Awaab case or repair opened within 10 working days;
- at least 2 landlords say they would pay at least £1 per home a year;
- none reports an existing or roadmapped vendor feature that reads staff notes before the end of 2027.

**Kill, any of:**
- fewer than 2 of 5 release the notes;
- the median is below 0.2 confirmed misses per 1,000 homes a year (under 2 a year at a 10,000-home landlord, which a person reading a keyword queue can handle);
- at least 2 landlords show that a current vendor already flags these notes.

Thresholds are my opinion, set before any result.

### 12. Recommendation (opinion)

**Do not add.**
- The idea as pitched is mostly sold.
- The unsold slice is a feature for vendors that already hold or process the same text.
- The market is UK social housing only, at about 390 buyers.
- It sits outside D-003, and pairing it with sensors does not change that.

If the team still wants exposure to Awaab's Law, the only version worth a test is the reshaped one in section 11: a staff-notes back-test sold as assurance to executives. It would be framed as "find the awareness you already have", because a clock that started when the officer saw the mould has already started whether or not anyone reads the note (opinion, not legal advice). Shortlist, park and reject calls are the user's; no DECISIONS.md entry is proposed here.

## Evidence

All sources checked 2026-12-20. "Read" means the page or PDF text was fetched and read. "Read (agent)" means a research agent working on this vetting read it. "Snippet" means only a search summary was seen. Vendor pages are claims, not proof of deployment.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| B01. SI 2025/1042 in force 27 Oct 2025, made under LTA 1985 ss.10A–10B. "Issue of concern" includes a matter that "is or may be" a hazard, or a "material change". "Becomes aware" is not defined | [GOV.UK consolidated regulations (from 30 Nov 2026)](https://assets.publishing.service.gov.uk/media/6a54d0862467584757371e07/Awaab_s_Law_Regulations_as_they_apply_from_30_November_2026.pdf); [legislation.gov.uk](https://www.legislation.gov.uk/uksi/2025/1042/made) | 2025-09-23 (made); 2026 consolidation / 2026-12-20 | Primary; read (PDF text extracted). Consolidation is an unofficial GOV.UK print |
| B02. Significant = a reasonable lessor with relevant knowledge would make safe within 15 working days; emergency = 24 hours; "relevant knowledge" is what the lessor "has, or reasonably ought to have" | Same as B01, regulation 3 | Same / 2026-12-20 | Primary; read |
| B03. Clocks: 24-hour emergency period from Condition 1; 10 working days to investigate, taking account of third-party information; 3-day written summary; 5-day make safe; 5-day or 12-week preventative work; specific performance; transitional "relevant time" 27 Oct 2025 or 30 Nov 2026 | Same as B01, regulations 5–13, 19, 21 | Same / 2026-12-20 | Primary; read |
| B04. Phase 2 hazards from 30 Nov 2026 (excess cold and heat, falls, structural collapse, fire and explosions, electrical, hygiene); Phase 3 covers the remaining HHSRS hazards except overcrowding, with no date in the guidance | [GOV.UK Phase 2 guidance](https://www.gov.uk/government/publications/awaabs-law-phase-2-guidance-for-social-housing-landlords/awaabs-law-phase-2-guidance-for-social-landlords) | Updated 2026-11-30 / 2026-12-20 | Primary, non-statutory; read in three passes; quotes limited by the fetch tool |
| B05. Awareness routes include visits "by housing officers or support staff", "maintenance staff" on another hazard, third parties "including contractors", and someone acting for a tenant. Third-party report usually sets awareness on the date notified. Contractor knowledge depends on agency. An employee maintenance officer hearing a report is awareness. Sensor notifications are not "in themselves" awareness | Same as B04, section 4 | Same / 2026-12-20 | Primary, non-statutory; read. Councillors, MPs, complaints and social media not named as routes |
| B06. Landlords "must use all available information" at triage; guidance recommends "robust knowledge and information management processes" and clear records | Same as B04, sections 1.4 and 4 | Same / 2026-12-20 | Primary; read |
| B07. Enforcement: court action for breach of the implied term (specific performance, damages, costs; "does not provide for fines"); Ombudsman adjudicates; the Regulator does not take individual complaints; s.10A(5) reasonable-endeavours defence; Pre-Action Protocol applies | Same as B04, later sections | Same / 2026-12-20 | Primary; read |
| B08. Triage guidance: reasonable-landlord test of 24 hours or 15 working days; prompt questions per hazard; take vulnerabilities "at face value"; no IT or routes mentioned | [GOV.UK triage guidance](https://www.gov.uk/government/publications/awaabs-law-phase-2-hazards-guidance-for-social-landlords/awaabs-law-phase-2-guidance-to-support-triaging-of-hazards) | Updated 2026-11-30 / 2026-12-20 | Primary, non-statutory; read |
| B09. Private-sector consultation to 18 Dec 2026, also covering temporary, care-leaver and supported housing; outcome sets the timescale; about 4M to 9M homes; Phase 3 due 2027; Renters' Rights Act fines up to £7,000 | [GOV.UK press release](https://www.gov.uk/government/news/clampdown-on-dangerous-homes-to-protect-more-tenants-and-families) | 2026-10-08 / 2026-12-20 | Primary; read. Press release, not legislation |
| B10. Consultation 9 Oct to 18 Dec 2026, "as part of the Renters' Rights Act 2025", no date. Homeless Link: the consultation assumes private-sector phases in 2028, 2029 and 2030 | [Trowers](https://www.trowers.com/insights/awaabs-law-in-the-private-rented-sector-the-governments-consultation); [Homeless Link](https://homeless.org.uk/areas-of-expertise/improving-homelessness-services/regulation-of-homelessness-services/awaabs-law/) | 2026-10-26; undated / 2026-12-20 | Law-firm commentary, read; Homeless Link is a snippet |
| B11. Ombudsman Insight Report: 55 determinations to 31 Jul 2026; 78% met no requirement and 7% met all; triage failed to link information in 65%; missed material change in 45%; information "documented but not used" in 21 vulnerable cases; "can come from any source"; failure to identify Awaab's Law tops the failure chart | [Housing Ombudsman Insight Report, Issue 20](https://www.housing-ombudsman.org.uk/app/uploads/2026/11/Awaabs-Law-Insight-Report-December-2026.pdf) | 2026-12-02 / 2026-12-20 | Primary; read (agent extraction, key passages re-read by me). Higher-risk cases only; the Ombudsman calls its chart "indicative" |
| B12. Case examples: councillor (2 Dec 2025) and MP letters ignored by a landlord that thought the law applied only after a repair was raised; hospital letter not considered; operative report of 3 dehumidifiers and urgent humidity with no action | Same as B11, case studies 1 and 2 and the ownership section | Same / 2026-12-20 | Primary; read. Single cases, anonymised |
| B13. 80% of damp and mould cases first reported before the law; councils had 47% of determinations against 35% of stock, and 88% of council cases met no requirement; poor contractor information sharing; records missing in 55% of cases; remedies proposed are triage, records, ownership and training | Same as B11 | Same / 2026-12-20 | Primary; read |
| B14. Ombudsman expectations: a complaint can raise a hazard or material change; concurrent timescales; it checks "whether it recognised Awaab's Law might apply"; evidence includes call and email records and system notes | [Housing Ombudsman expectations page](https://www.housing-ombudsman.org.uk/centre-for-learning/key-topics/awaabs-law/expectations/) | Undated (© 2026) / 2026-12-20 | Primary; read |
| B15. 2025-26: 8,783 determinations; 470 severe maladministration findings (down from 714); £4.8M compensation, averaging £703 per upheld case; damp and mould 34% of repairs complaints; landlords asked to audit Awaab identification in complaints teams | [Local Government Lawyer on the annual review](https://localgovernmentlawyer.co.uk/housing-law/397-housing-news/101683-housing-ombudsman-hails-real-progress-as-annual-review-reveals-lower-proportion-of-complaints-being-upheld) | 2026-09-15 / 2026-12-20 | Trade press on a primary report; read (agent). The review itself was seen only as a snippet |
| B16. 2024-25: £5.4M compensation, over 40% for leaks, damp and mould; 418 information-management findings | [Annual Complaints Review 2024-25](https://www.housing-ombudsman.org.uk/annual-complaint-review-reports/annual-complaints-review-2024-25/) | 2025-09 / 2026-12-20 | Primary; read (agent) |
| B17. Two in three maladministration findings had information failings; 93% of 315 complaint handlers had data problems; repair logs omit what the operative did; one case had all records on a contractor's database | [Ombudsman KIM Spotlight "On the record"](https://housing-ombudsman.org.uk/wp-content/uploads/2023/05/KIM-report-v2-100523.pdf) | 2023-05 / 2026-12-20 | Primary; read (agent). Pre-Awaab; the 2025 follow-up was a snippet only |
| B18. Severe-maladministration cases: landlords mostly already knew; GP letters in the Stoke (202416992) and Ealing (202411436) cases | [Learning from Severe Maladministration](https://www.housing-ombudsman.org.uk/app/uploads/2025/10/Severe-maladministration-publication-October-2025.pdf) | 2025-10 / 2026-12-20 | Primary; read (agent) |
| B19. Sanctuary 202427340: damp raised at a 2022 visit, no steps taken, severe maladministration, £2,464.22. Hull 202537227: tenancy-officer visit captured, inspection followed. Sanctuary 202519852: report made during another repair captured | [Sanctuary 202427340](https://www.housing-ombudsman.org.uk/decisions/sanctuary-housing-association-202427340/); [Hull 202537227](https://www.housing-ombudsman.org.uk/decisions/kingston-upon-hull-city-council-202537227/); [Sanctuary 202519852](https://www.housing-ombudsman.org.uk/decisions/sanctuary-housing-association-202519852/) | 2025-08-07; 2026-03-26; 2026-01-29 / 2026-12-20 | Primary; read (agent). Three cases found by search, not a sample |
| B20. Awaab Ishak: health visitor letter 9 Jul 2020; RBH inspected 14 Jul 2020 and confirmed mould; the failure was its disrepair-claim policy; none of the five concerns is about routing | [Prevention of Future Deaths report](https://www.judiciary.uk/wp-content/uploads/2022/11/Awaab-Ishak-Prevention-of-future-deaths-report-2022-0365_Published.pdf) | 2022-11 / 2026-12-20 | Primary; read (agent) |
| B21. Haringey C4 (repairs backlog including damp and mould); Kirklees and Kingston C3 with condition-data gaps; 48 of 54 failing landlords are councils | [Local Government Lawyer on Haringey](https://www.localgovernmentlawyer.co.uk/housing-law/397-housing-news/102077-regulator-of-social-housing-hands-london-borough-lowest-possible-consumer-grade-after-catalogue-of-serious-failings); [GOV.UK C3 release](https://www.gov.uk/government/news/rsh-gives-two-local-authorities-a-c3-consumer-grade); [LGC](https://www.lgcplus.com/services/housing/why-some-councils-have-missed-housing-standards-02-09-2026/) | 2026-10-28; 2026-10-14; 2026-09 / 2026-12-20 | Read (agent); LGC is a snippet. No complete count of damp-citing judgments |
| B22. About 61,000 disrepair claims handled by professional representatives in 2025, up 88% since 2022; tenants kept only 56% of a typical £2,000 award; final report May 2027 | [Inside Housing Management on the FCA interim report](https://management.insidehousing.co.uk/home/interim-fca-report-finds-firms-handling-housing-disrepair-claims-may-have-financial-incentive-to-prolong-disputes-100066) | 2026-12-15 / 2026-12-20 | Trade press on an FCA interim report; read. I corrected the agent's summary, which had said representatives kept the 56% |
| B23. Councils: claims up 392% and legal costs up 427% over five years (81 FOI responses). Lambeth: £35.1M disrepair costs in 2025/26 | [Local Government Lawyer on the Pabla + Pabla study](https://localgovernmentlawyer.co.uk/housing-law/397-housing-news/98988-housing-condition-claims-against-councils-rise-nearly-400-in-five-years-report); [Lambeth Lib Dems](https://www.lambethlibdems.org.uk/news/article/lib-dems-reveal-shocking-cost-of-housing-disrepair-in-lambeth) | 2025-11-10; 2026-08-14 / 2026-12-20 | Read (agent). Claimant-firm study; partisan source using draft accounts. No housing-association figures found |
| B24. Clyde & Co expects a rise in claims testing procedural compliance; records of when reports were received matter | [Clyde & Co](https://www.clydeco.com/en/insights/2026/08/awaab-s-law-phase-2-the-next-compliance-challenge) | 2026-08-27 / 2026-12-20 | Law-firm commentary; read (agent); no statistics |
| B25. Test and Learn (35 landlords): clock starts "subjective or insufficiently defined"; IT interoperability limits; surveyor and trade shortages; over-categorising as emergencies | [GOV.UK Test and Learn executive summary](https://www.gov.uk/government/publications/awaabs-law-phase-1-test-and-learn-research-report/awaabs-law-test-and-learn-research-report-executive-summary-accessible-version) | 2026-07-13 / 2026-12-20 | Government-commissioned qualitative research; read (agent). Executive summary only |
| B26. Housemark: 154 landlords; median 17 emergency hazards per 1,000 homes (range 0 to over 150); 24-hour resolution fell from 71% to 56%; about 57% say their IT can report Awaab data | [Inside Housing Management on Housemark](https://management.insidehousing.co.uk/news/landlords-complying-with-awaabs-law-but-facing-challenges-in-consistency-and-capacity-survey-finds-95896); [HCR Law](https://www.hcrlaw.com/news-and-insights/navigating-the-reality-of-awaabs-law-year-one-in-social-housing/) | 2026-02-12; 2026-09-29 / 2026-12-20 | Trade press and law firm reporting a benchmarking body; read (agent) |
| B27. Phase 2 impact assessment: £190.2M present-value cost; IT costs not monetised; 11.2M non-emergency repairs a year; 1,581 stock-holding providers (1,353 private, 228 councils) | [Phase 2 final impact assessment](https://assets.publishing.service.gov.uk/media/6a68b3caa5debd9e92d5c2c3/Awaabs_Law_phase_2_final_stage_impact_assessment.pdf) | 2026 / 2026-12-20 | Primary; read (agent extraction) |
| B28. Wordnerds: "Pre-built frameworks for TSM, Awaab's Law…"; housing customers SNG and Guinness; sources include complaints, calls and social. Blog: a system that "scans every free-text field for hazard language"; "the clock starts the moment a hazard is raised on any channel"; "audit-ready metadata"; channels are surveys, emails, call notes, live chat and social; no staff notes named; offered as a diagnostic and 90-day pilot | [wordnerds.ai](https://wordnerds.ai/); [Wordnerds blog](https://wordnerds.ai/blog/benchmark-series-4/) | Undated; 2026-03-23 (updated 2026-06-22) / 2026-12-20 | Vendor site; read by me. Blog describes a concept and pilot, not a shipped feature with customers |
| B29. Infinity BRIKHousing (Dynamics 365): the AI assistant "reads and understands every inbound message, whether it's email, survey, web form or a social media message", categorises damp and mould, no Awaab mention. Its damp and mould module "spots damp and mould mentions automatically" but quotes old draft timescales | [AI Smart Assistant](https://www.infinitygroup.co.uk/housing-management-system/ai-smart-assistant); [Damp and mould module](https://www.infinitygroup.co.uk/housing-management-system/damp-and-mould/); [module landing page](https://info.infinitygroup.co.uk/-brikhousing-damp-and-mould-module) | Undated (© 2026); landing page written before Oct 2025 / 2026-12-20 | Vendor site; read by me. No named customer for the damp feature |
| B30. Mobysoft PropertySense: "Natural language processing of unstructured repairs job logs and notes"; "Hazard tracking against Awaab's Law statutory timescales"; "Identifies hidden risk in homes with little tenant contact"; connectors for MIDAS, Dataverse, Salesforce and Aareon; chargeable proof of value. Homepage: 150+ providers, about 1M homes | [G-Cloud 15 listing](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/782269837224420); [mobysoft.com](https://www.mobysoft.com/) | Service definition 2026-10-16 (file name) / 2026-12-20 | G-Cloud listing read by me; homepage read (agent). It does not say the NLP labels each note or starts a clock |
| B31. Netcall Liberty: reads incoming tenant correspondence from any channel; "The right statutory clock starts automatically" (24 hours and 10 working days); checks the housing system; claims 100+ councils and 40+ housing associations | [Triage page](https://www.netcall.com/presentations/from-first-report-to-full-compliance/the-triage/); [Intake page](https://www.netcall.com/presentations/from-first-report-to-full-compliance/the-intake/); [Tenant Hub](https://www.netcall.com/industries/housing/tenant-hub/) | Undated / 2026-12-20 | Vendor site; triage page read by me, others read (agent). Named housing customers are Scottish |
| B32. Made Tech Hazard Case Management: auto-assigns emergency, significant or out of scope "based on report data and household health information"; SLA dashboard; cases from the portal, the repairs system or manual entry; AI summaries of operative notes; Barking & Dagenham | [G-Cloud 15 service definition](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/700063/798472290864771-service-definition-document-2026-01-26-0939.pdf) | 2026-01-26 / 2026-12-20 | Vendor document; read (agent). Customer is a snippet only |
| B33. Puzzel at L&Q: trackers flag damp and mould on every call; L&Q "is now extending Conversational Intelligence to email and digital channels" | [Puzzel](https://www.puzzel.com/blog/lq-conversational-intelligence) | Updated 2026-07-07 / 2026-12-20 | Vendor case study; read (agent) |
| B34. Xdroid: analyses every call, including mould mentioned on non-repairs calls; Thirteen, Barking & Dagenham; no Awaab labels or clock | [Avoira Xdroid brochure](https://avoira.com/wp-content/uploads/2025/09/Xdroid-Social-Housing-1.pdf) | 2025-09 / 2026-12-20 | Vendor brochure; read (agent) |
| B35. askporter: tenant-facing intake only (WhatsApp, SMS, email, webchat, voice) and a Mould Agent; L&G Affordable Homes | [Mould Agent](https://www.askporter.com/mould-agent); [G-Cloud listing](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/753344928232650); [Property Week](https://www.propertyweek.com/insight/askporters-till-eichenauer-asks-if-ai-can-stop-the-menace-of-mould/5128650.article) | Undated (cites Oct 2026); 2024-02-13 / 2026-12-20 | Vendor pages and trade press; read (agent) |
| B36. Cotality: only an Awaab's Law guide for lenders and surveyors. AI-DOMP: building and sensor data, in beta, no text, no named landlords | [Cotality guide](https://www.cotality.com/uk/resources/awaabs-law-a-guide-for-lenders-and-surveyors); [Housing Today on AI-DOMP](https://www.housingtoday.co.uk/buildings-design-and-specification/ai-domp-moves-into-beta-leeds-becketts-ai-platform-for-mould-prevention-enters-real-world-trials/5137589.article) | 2026; 2025-08-13 / 2026-12-20 | Cotality is a snippet; AI-DOMP read (agent) |
| B37. NEC: 135 customers, 3M homes; Wolverhampton damp model uses structured data; NEC wrote in 2023 that missed signals are likelier in "note pad entries", and in Nov 2026 that vulnerability information is "buried in the case history where no system can flag it" | [NEC housing page](https://www.necsws.com/solutions/housing-management-solution/); [Government Transformation](https://www.government-transformation.com/data/ai-enables-early-response-to-damp-and-mould-risk-at-wolverhampton-homes); [Housing Technology, Jan 2023](https://www.housing-technology.com/the-silences-in-the-system-predicting-and-preventing-damp-and-mould); [Inside Housing Management, Nov 2026](https://management.insidehousing.co.uk/home/awaabs-law-phase-2-is-a-data-challenge-not-a-logistics-one-99325) | 2023-01; 2025-05-19; 2026-11-09 / 2026-12-20 | Vendor and vendor-authored trade pieces; read (agent) |
| B38. Aareon: Aidenn Repairs and Compliance and Aareon AI read repair reports, video and certificates, not notes; its article says the clock should start "from a system event you can evidence rather than a note someone meant" | [Aareon AI](https://www.aareon.co.uk/solutions/aareon-ai); [Housing Technology](https://www.housing-technology.com/the-statutory-clock-is-ticking/) | 2026; 2026-09 / 2026-12-20 | Vendor pages; read (agent) |
| B39. Other tools: Active Housing (Southern) decides emergency or significant at app intake and "starts the clock"; Stonewater uses Spotr photos to make staff "hazard-spotters"; Leading AI splits complaints, damp included, with no Awaab flag; Converse360 front-door intake; CHP built a Salesforce case system; Cambridge PRISM proof of concept uses tenant-contact logs | [Inside Housing Management](https://management.insidehousing.co.uk/insight/ai-triage-and-fault-spotting-drones-social-landlords-race-to-innovate-ahead-of-awaabs-law-phase-2-99545); [Leading AI](https://www.leadingai.co.uk/blog/complaints-handling/); [Housing Technology on Converse360](https://www.housing-technology.com/regulatory-compliance-via-intelligent-automation/); [Housing Technology on CHP](https://www.housing-technology.com/chps-salesforce-solution-for-awaabs-law/); [Cambridge](https://www.cam.ac.uk/research/news/ai-system-could-predict-safety-problems-in-social-housing-before-they-happen) | 2026-11-10; undated; 2025-09; 2025-11; 2026-06-22 / 2026-12-20 | Trade press and vendor pages; read (agent) |
| B40. Nothing relevant found for MRI, Orchard, Capita, Kirona, Civica (beyond a brochure), Salesforce Agentforce, Genesys, NICE, Granicus, Content Guru, Voicescape. Kerv, Hitachi Solutions, Housemark tools, Mears, Wates, Vericon, Wondrwall not checked | Searches by research agents; see the [working notes](../sources/2026-12-20-vet-awaabs-law-awareness-gate-notes/notes.md) | 2026-12-20 | Absence after one or two searches each; the shared search quota ran out |
| B41. HomeLINK: 146,449 live gateways and 821,043 devices; its case management stores tenant correspondence but does not classify it. Switchee: 130+ providers; Plentific integration Apr 2026. No combined sensor-and-text product found | [Aico HomeLINK](https://aico.co.uk/homelink); [HomeLINK Case Management leaflet](https://www.aico.co.uk/homelink/wp-content/uploads/2025/06/HCM-Leaflet-DIGITAL.pdf); [Switchee](https://switchee.com/); [Housing Technology on Plentific](https://www.housing-technology.com/iot-based-damp-mould-monitoring-from-plentific/) | Fetched 2026-12-20; leaflet 2025-04; 2026-04 / 2026-12-20 | Vendor pages; read (agent). Gateway count is a proxy for homes |
| B42. 228 private providers own 1,000+ homes: 17% of providers, 96% of stock, 3,339,425 units. 162 councils hold a housing revenue account. About 4.6M social homes | [GOV.UK registered-provider stock key facts](https://www.gov.uk/government/statistics/private-registered-provider-social-housing-stock-and-rents-in-england-2025-to-2026/private-registered-providers-stock-and-rents-in-england-summary-key-facts) | Updated 2026-10-30 / 2026-12-20 | Official statistics; read by me. Council count is a snippet; the 390-buyer figure is my estimate |
| B43. Salix Homes / Switchee £130k for 12 months (PfH direct award). SafetyCulture damp and mould software £72k over 2 years. Older Mobysoft damp module £5 per home a year | [Locarla contract awards](https://www.locarla.com/insight/awards/thursday-21-05-2026-awards/) | 2026-05-21 / 2026-12-20 | Salix read (agent); SafetyCulture and Mobysoft prices are snippets only (pages 403 or 404) |
| B44. Housing associations generally contracting authorities under the Procurement Act 2023; sub-central threshold £207,720 from 1 Jan 2026; comparable products listed on G-Cloud 15 | [PfH](https://www.procurementforhousing.co.uk/article/is-your-housing-association-subject-to-the-procurement-act-2023); [PPN 023](https://www.gov.uk/government/publications/ppn-023-2026-threshold-amounts/ppn-023-2026-threshold-amounts-html) | Undated; 2025-11-27 / 2026-12-20 | Framework operator article and government notice; read (agent) |
| B45. Case-study leads: CHP head of digital delivery; Greatwell repairs manager (Mobysoft); Notting Hill Genesis chief information officer (trial of Gemini and OpenAI on photos) | [Housing Technology Issue 108](https://www.housing-technology.com/wp-content/uploads/HT-Issue-108-November-2025.pdf); [Inside Housing Management](https://management.insidehousing.co.uk/learning-and-development/tackling-damp-and-mould-using-ai-91286) | 2025-11; 2025-05-20 / 2026-12-20 | Read (agent). Case-study authors, not proven budget holders |
| B46. Government and HACT data standard records how a request is raised; not described as holding an awareness date or route. Ashfords: awareness is "quite broad" (housing officers on visits, maintenance staff, contractors, fire service, support workers, neighbours) | [MHCLG digital blog](https://mhclgdigital.blog.gov.uk/2025/08/20/delivering-a-data-standard-to-support-awaabs-law-in-social-housing/); [Ashfords](https://www.ashfords.co.uk/insights/articles/seven-top-tips-for-compliance-with-awaabs-law) | 2025-08-20; 2026-01-23 / 2026-12-20 | Government blog and law-firm commentary; read (agent). The standard itself was not opened |
| B47. The hunters' positions: B ranked the gate first ("nothing found that reads operative notes, emails and complaints"); A killed it as crowded (Askporter, Cotality, AI-DOMP) | [Round 2, physical-hazard text](../sources/2026-12-20-decision-hunt-notes/round-2-physical-hazard-text.md); [Round 2, imputed knowledge](../sources/2026-12-20-decision-hunt-notes/round-2-imputed-knowledge.md) | 2026-12-20 / 2026-12-20 | Internal notes built from search snippets |

## Implications

- **The pattern holds again: platform position beats the decision.** The text that makes a landlord "aware" sits in systems whose vendors (Mobysoft, Infinity, NEC, Aareon) or analytics partners (Wordnerds) were already adding hazard detection in 2025–2026. The unread slice is the one nearest their data.
- **This is the clearest legal "awareness" hook found so far:** undefined "becomes aware", named staff routes, and an Ombudsman that checks recognition. That makes it a useful reference shape for later hunts. Prefer regimes where the text sits outside any system-of-record vendor's reach.
- **Physical AI scope.** Nothing here needs a device. If the team wants Awaab's Law exposure inside D-003, the sensor side belongs to HomeLINK and Switchee.
- **Next step if the user disagrees with "do not add":** run the section 11 back-test. First, a desk check: ask Mobysoft and Wordnerds, as a prospect, whether they read housing-officer and caseworker notes today. Contacting vendors is an outward-facing step, so it is left to the user.

## Open questions

- How often do staff-written notes contain a potential hazard or material change that never became an Awaab case? No source measures this.
- Does Mobysoft's language processing already read housing-officer contact notes held in the same housing systems, or only repairs job logs?
- Where do operative job notes sit at landlords that outsource repairs, and can they be exported?
- Disrepair provisions in large housing associations' accounts (not found).
- Who holds the budget: property and repairs, customer services, or compliance? No procurement notice confirmed it.
- Timing and buyers of the private-sector extension, and whether letting-agent software (Fixflo, Goodlord, Arthur) already reads tenant messages for hazards (not checked).
- Phase 3 hazards and date in the regulations (only a press release says 2027).
