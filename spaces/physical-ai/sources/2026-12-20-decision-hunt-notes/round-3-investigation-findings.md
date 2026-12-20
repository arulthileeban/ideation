# Round 3 — Recurring findings from investigation boards (decision hunt notes)

- Date: 2026-12-20
- Lens: patterns where an investigation body (accident board, auditor, inspector general, coroner, inquiry) found that the information was already in someone's records and nobody judged it, repeated across at least 5 investigations or several years.
- Status: working notes, not a report. Rankings and verdicts are opinion. Shortlist / park / reject calls are the user's.
- Effort: about 45 web searches and 3 page fetches (one PDF read in full, one magazine article read, one fetch failed). No personal information was used in any query.
- Source marks: `[F]` page or PDF opened and read; `[S]` seen only as a search-result summary (snippet); `[K]` own knowledge, not checked in this round. Most sources are `[S]`.
- Exclusions respected: all items in the brief, and round 1–2 kills (downed-wire, relay screening, cycle counts, OSHA recordability, TCPA, HCBS, SIF tagging, shift logs, technician notes, inspection-comment-to-work-order, multifamily hazard triage, bridge repeat recommendations, nuclear CAP).

## Headline (opinion)

1. **One clear survivor: a cabin fume-event gate for airlines** (`physical-ai`). Air accident boards in the UK, Australia and Germany have investigated oil-fume events on A319/A320s for about 20 years. The same unmade per-item judgment keeps coming back. Was this crew or tech-log report an oil or hydraulic contamination event? Is it tied to a component, which makes a Service Difficulty Report (SDR) mandatory? Is it a repeat on the same tail, APU or engine? Reported rates differ about 25-fold between FAA (33 per million departures), WSJ (108) and IATA (~800). Lawsuits seeking US$30–40M each were filed in 2025–26. No product was found that makes this call.
2. **Two weak survivors, both `physical-ai`.**
   - A gate that treats public and crew reports as safety signals for passenger-transport operators. The evidence is NTSB Chattanooga, RAIB Sandilands, RAIB rough-ride derailments and the FTA's MBTA inspection.
   - A priority check on every wildfire-district inspection tag at electric utilities. The evidence is about eight CPUC enforcement files, 2017–2026.
   - Both are threatened by sensors and images that see the underlying condition directly, and by evidence that the failure was capacity or process rather than judgment.
3. **Most patterns die for the round-1/2 reasons.**
   - An incumbent already decides: repeat aircraft defects (Lufthansa Technik AVIATAR, Veryon); housing work orders (Yardi); nonconformance reports (ComplianceQuest).
   - The firm knew and deferred: refinery inspection recommendations.
   - Nobody enforces the duty: hospital device reporting.
   - Volume is too low to need a cheap model: pilot records.
   - The data is locked in a vendor and the fines are tiny: UK patient-safety incident grading.
4. **What this lens adds (opinion).** Investigation boards are strongest where the "sensor" is a person's report of a smell, a sound or a ride: fumes, rough track, a speeding tram. Those are exactly the cases where no device sees the condition and a text verdict is the only measurement. Where a camera, data recorder or track-recording car exists, the boards' fix is the sensor, not the text.

## 1. Recurring patterns (24)

Columns: bodies and number of reports; years; missed per-item judgment; owner of the text; buyer; typed decision; volume; documented cost. Evidence ids refer to section 4.

| # | Pattern | Bodies, reports | Years | Missed judgment | Text owner | Buyer | Typed decision | Volume | Documented cost |
|---|---|---|---|---|---|---|---|---|---|
| 1 | **Cabin fume events not classified, linked or reported** | UK AAIB ≥12 A319/A320 fume investigations; one notes "numerous other similar fume events" reported [E1–E3]. ATSB AO-2023-026 plus a 2025 operator concern [E4–E5]. BFU study [E6]. Swiss FOCA ASR24 analysis [E7]. CASA AC 91-34 (Feb 2026) [E8]. FAA-funded study [E9] | 2005–2026 | Is this crew or tech-log report an oil or hydraulic contamination event? Is it tied to a component, so an SDR is due? Is it a repeat on this tail, APU or engine? | Airline (tech log, cabin reports, safety reports) | Airline engineering and reliability; safety (SMS) | Air-quality event: yes / no / abstain, plus suspected source, SDR-reportable flag and repeat link | 33–108 per million departures reported in the US (FAA, WSJ) vs ~800 (IATA internal) [E10–E11]; ~1k–8k events a year in the US *(estimate)* | Suits seeking US$30–40M each (2025–26); workers' comp ruling against JetBlue/AIG (2020); diversions; APU removals [E12–E14] |
| 2 | **Public and crew reports of unsafe operation or track condition not centrally judged** (passenger transport) | NTSB SIR-18/02 (Chattanooga: 10 complaints, no central system) [E20]. RAIB 18/2017 Sandilands (passenger complaint 10 days earlier) [E21–E22]. Croydon PFD ×4 (2021) [E23]. RAIB 07/2007 and 27/2014; Network Rail Donington lessons (rough-ride reports) [E24–E26]. RAIB freight-derailment learning summary (May 2026) [E27]. FTA MBTA inspection (2022) [E28–E29] | 2006–2026 | Does this complaint, crew report or control-log entry describe a safety occurrence (overspeed, rough ride, door, defect, driver behaviour) needing escalation? | Operator CRM, control logs, contractor complaint files | Transit agencies, rail and tram operators, school-bus contractors | Safety-relevant: yes / no / abstain, plus category, vehicle and location | Large agencies 10^4–10^5 contacts a year *(estimate)* | Sandilands: 7 dead, 61 injured; Chattanooga: 6 children dead [E20–E21] |
| 3 | **Wildfire-district inspection tags misprioritised, mis-dated or left past due** | CPUC enforcement (SED) files: Camp (incorrect priority on Tower :27/221), Mule (wrong due date; US$1.074M), Brewer, Sulphur, Edgewood (US$7.149M), Mosquito, Owens, Old [E30–E34]. Texas House Smokehouse Creek report [E35] | 2017–2026 | Is the tag's priority and due date consistent with the condition text, the asset and the fire-threat tier? Can it be deferred? | Utility (SAP or Maximo notifications, inspection images) | Utility wildfire mitigation and asset management | Priority consistent: yes / no / abstain; deferral defensible: yes / no | PG&E alone carried a backlog of ~170k repairs [E36] | Camp Fire: 85 dead, 18,804 structures [F, E30]; penalties US$1–7M per citation |
| 4 | **Housing work orders mis-prioritised or falsely closed** (military privatised; public housing) | GAO-20-281 (data from all 14 partners unreliable) [E40]; Balfour Beatty guilty plea (2021) [E41]; Senate PSI report (2022) [E42]; GAO-23-105377 [E43]; NYCHA federal monitor `[K]` | 2018–2024 | Was this work order categorised at the right priority (mould, lead, gas), and is its closure supported? | Housing partner (Yardi) | DoD housing offices (incentive fees); partners | Priority correct: yes / no; closure supported: yes / no / abstain | ~200k homes `[K]`; ~1M work orders a year *(estimate)* | US$65M fine and restitution [E41] |
| 5 | **Pilot training-history signals missed at hiring** | NTSB Colgan 3407 (2010) `[K]`; NTSB Atlas 3591 (2020) [E50]; FAA Pilot Records Database (PRD) rule (2021, amended 2025) [E51–E52] | 2009–2025 | Does this pilot's record of failures, disapprovals and terminations show a pattern needing expert review? | FAA PRD and prior employers | Hiring operators (Parts 121, 135, 91K, 125, 91.147) | Pattern: yes / no / abstain | ~10k–20k hires a year *(estimate)* | Colgan 50 dead `[K]`; Atlas 3 dead [E50] |
| 6 | Repeat aircraft defects not linked | KNKT JT610 `[K]`; NTSB AS1282 (three prior AUTO FAIL write-ups; no link found) [E60]; CASA concern [E5] | 2018–2025 | Are these differently worded write-ups the same fault? | Airline | Airline reliability | Same fault: yes / no | Huge | Lion Air 189 dead `[K]` |
| 7 | Inspection recommendations deferred or not implemented | CSB: Chevron Richmond (6 recommendations over 10 years), Tesoro Anacortes; CSB says mechanical integrity is a recurring root cause [E70–E72] | 2010–2019 | Is this deferral defensible? | Refinery inspection database (GE APM / Meridium etc.) | Refinery inspection manager | Defensible: yes / no | Hundreds a year per site *(estimate)* | Chevron Richmond fire; ~15,000 sought treatment `[K]` |
| 8 | Hospital device incidents not reported to FDA | FDA inspections of 15 hospitals (2016); FDA admits it had not enforced [E80–E81] | 2016–2026 | Did a device cause or contribute to death or serious injury? | Hospital (clinical engineering, incident system) | Hospital risk management | MDR-reportable: yes / no | Large | No enforcement found since 2016 [E80] |
| 9 | Suspect counterfeit or critical nonconformance not reported to GIDEP | GAO-10-389, GAO-16-236 [E90–E91]; FAR 52.246-26 (2019; Aug 2024 version) [E92]; Senate 2012 investigation and AOG Technics `[K]` | 2010–2025 | Is this nonconformance a reportable suspect counterfeit or a critical nonconformance in a common item? | Contractor QMS | Defence and aerospace contractors | Reportable: yes / no | Large at primes | Rework of counterfeits is unallowable cost `[K]` |
| 10 | Pipeline records not traceable, verifiable and complete | NTSB San Bruno (2011) `[K]`; PHMSA MAOP rule (2019) `[K]` | 2010–2035 | Does this record substantiate this attribute? | Gas transmission operator | Integrity engineering | TVC: yes / no | One-off project | San Bruno 8 dead `[K]` |
| 11 | Utility ignitions missing from regulator data | California State Auditor 2021-117 (Camp Fire omitted) [E37]; Energy Safety notes data limits [E38] | 2014–2025 | Is this outage or claim a reportable ignition? | Utility | Utility | Reportable: yes / no | Low | — |
| 12 | Gas-storage well casing failures not analysed | Aliso Canyon root-cause analysis (Blade, 2019) `[K]` | 2015–2019 | Does this workover record show a failure trend? | Storage operator | Operator | Escalate: yes / no | Low | Largest US methane leak `[K]` |
| 13 | Lead service-line material buried in tap cards | EPA OIG Flint (2018, 2021) `[K]`; LCRR inventory deadline Oct 2024 `[K]` | 2016–2037 | What is this line made of? | Water utility | Utility | Lead / GRR / non-lead / unknown | ~9M lead lines `[K]` | Flint `[K]` |
| 14 | Process-safety near misses not recognised | CSB BP Texas City and others `[K]` | 2005–2025 | Could this event have caused a catastrophic release? | Facility EHS system | EHS | PSM-investigable: yes / no | Large | Texas City 15 dead `[K]` |
| 15 | Patient-safety incidents under-graded; duty of candour missed | Kirkup East Kent (2022); HSIB East Kent (2020); CQC prosecutions (2020) [E100–E104] | 2015–2026 | Is this a notifiable safety incident (moderate harm or worse)? | NHS trust (RLDatix and others) | Trust governance | Notifiable: yes / no / abstain | ~3M incidents a year in England `[K]` | Fines £1,250–£5,000 per case [E102–E104] |
| 16 | US hospital adverse events not captured | HHS OIG 2012 (~14% captured) and 2022 `[K]` | 2010–2022 | Did harm occur? | Hospital EHR | Quality | Harm: yes / no | Huge | — |
| 17 | Child-safeguarding concerns not pieced together | National Panel annual reviews `[K]` | 2018–2026 | Threshold for referral met? | Local authority, schools | Local authority | Refer: yes / no | ~600k referrals a year `[K]` | — |
| 18 | Abuse disclosures in GP records not acted on (domestic homicide reviews) | DHR overview reports `[K]` | 2011–2026 | Disclosure present? | GP practice | NHS | Refer: yes / no | Large | — |
| 19 | Nursing-home complaints triaged late by state agencies | HHS OIG `[K]` | 2017–2024 | Immediate-jeopardy priority? | State survey agency | State | Priority class | ~70k a year `[K]` | — |
| 20 | Vehicle-owner complaints screened poorly by the regulator | DOT OIG on NHTSA (2015, 2018) `[K]` | 2014–2018 | Defect signal? | NHTSA | NHTSA | Investigate: yes / no | ~50k a year `[K]` | GM ignition switch `[K]` |
| 21 | Complaints against police officers not linked | DOJ findings, Minneapolis and Louisville (2023) `[K]` | 2015–2025 | Pattern for intervention? | Police department | Police | Intervene: yes / no | Large | — |
| 22 | Commercial drivers' medical unfitness | NTSB Hoboken, Atlantic Avenue, Baltimore school bus (SIR-18/02) [E20] `[K]` | 2016–2018 | Disqualifying condition in history? | Medical examiner | Carriers | Fit: yes / no | Large | Multiple deaths |
| 23 | Military ship and aircraft material discrepancies | Navy Bonhomme Richard investigation; National Commission on Military Aviation Safety (2020) `[K]` | 2017–2021 | Safety-critical discrepancy? | Service | DoD | Escalate: yes / no | Large | Ship lost `[K]` |
| 24 | Freeze-related generator outages | FERC/NERC cold-weather reports 1989, 2011, 2018, 2021 (Uri), 2023 (Elliott); NERC EOP-012 `[K]` | 1989–2024 | Was this outage freeze-related? | Generator owner (outage records, logs) | Generator owner | Freeze event: yes / no | Low per owner | Uri blackout `[K]` |

## 2. Pre-screen log (10 patterns, 2–8 searches each)

| # | Pattern | Searches | Result | Why |
|---|---|---|---|---|
| 1 | Cabin fume-event gate | 8 + 1 fetch | **Survives** | **Duty:** airlines must file SDRs for smoke or noxious fumes, but in practice file only when they tie the event to a component, and "many times" decide it is not [E10, E15]. **Inconsistency:** the 25-fold spread in reported rates points to an unmade, inconsistent judgment, not only to will [E10–E11]. **Diagnosis is hard:** TAP found no leak in 75% of A320-family cases; APU oil was 11% [E16]. **Recurrence:** ≥12 AAIB investigations on one fleet type [E1–E3]. **Rising pressure:** suits seeking US$30–40M; class or mass filings expected; insurers compare it to asbestos [E12–E14]. **Duties:** the FAA's 2024 voluntary employee reporting system (Sec. 362) [E17]; CASA AC 91-34 [E8]. **No product found:** WSJ-related reporting and an FAA-funded study classified reports by hand or with custom models [E9, E18]. Portugal's regulator *suggests* LLMs could classify narratives [E16]. Repeat-defect tools (AVIATAR TRE, Veryon AIRE, SIAEC Cognitive Advisor) cluster write-ups generically [E61–E63]. |
| 2 | Public and crew reports in passenger transport | 7 | **Survives weakly** | Recurrence across NTSB, RAIB, coroners and FTA, 2006–2026 [E20–E29]. FTA found MBTA relied on "corporate memory" rather than analysis of safety information [E29]. The only transit complaint model found is WMATA/MIT research, MetRoBERTa, 2023, with routing proposed, not deployed [E44]. An APTA survey shows safety AI pilots are mostly video [E45]. **But** cameras, speed data, data recorders and track-recording cars now see most of the same conditions [E46–E47]; the Chattanooga fix was a central complaint log (process); and many buyers are public. |
| 3 | Wildfire inspection-tag priority check | 6 + 1 PDF read | **Survives weakly** | Rule 18 violations recur across about eight SED files; one Camp Fire finding is an incorrect priority [E30–E34]. Utilities sample their inspections for QA/QC with pass-rate targets [E39], so a 100% second opinion beats a sample. **But** PG&E already routes field findings through a central review team (CIRT) before tags are logged [E38a]. Image-AI vendors (Sharper Shape, Buzz, Noteworthy, Overstory) detect and rank defects from images [E48–E49]. Most violations are late work (capacity), and Smokehouse Creek's pole already had a "priority one" tag (knew) [E35]. |
| 4 | Housing work-order verdict | 3 | **Killed: incumbent; knew** | Yardi, Balfour Beatty's system, ships AI work-order triage that categorises and prioritises (08/04/26), and is building public-housing AI in 2026 [E43a–E43b]. The fraud was deliberate data manipulation [E41], not unseen information. Repeats the round-2 multifamily kill and overlaps Awaab's Law (being vetted). The government verifier buyer is small. |
| 5 | Pilot records review at hiring | 2 | **Killed: volume** | Board recurrence is real [E50], and the PRD now delivers the records [E51–E52]. But hiring volume is ~10k–20k a year, NTSB says flight-operations experts should review, and the Atlas failure was concealment. No cheap per-item model is needed. |
| 6 | Repeat aircraft defects | 2 | **Killed: incumbent** | Lufthansa Technik AVIATAR Technical Repetitives Examination (co-built with TUI, 2025), Veryon AIRE Defect Analysis and SIAEC/A*STAR Cognitive Advisor already cluster repeat write-ups [E61–E63]. |
| 7 | Deferred inspection recommendations | 2 | **Killed: knew; low volume** | The CSB cases are management declining known recommendations [E70–E71]. API 510 already requires a documented risk-based deferral with approvals [E73]. Volume is low per site. |
| 8 | Hospital device incidents (MDR) | 2 | **Killed: nobody enforces** | Only the 2016 inspection wave was found, with FDA's admission that it had not enforced. No 2022–26 action found [E80–E81]. |
| 9 | Nonconformance → GIDEP | 3 | **Killed: incumbent; rule** | ComplianceQuest markets automated NCR classification; agentic NCR work exists (SAE 2026) [E93–E94]. Reportability under FAR 52.246-26 is close to a rule once severity is coded [E92]. GAO's latest finding is from 2016 [E91]. |
| 10 | UK incident harm grading and duty of candour | 3 | **Killed: inputs locked; tiny fines** | Fines are £1,250–£5,000 [E102–E104]. Incidents sit in RLDatix and similar systems, which market AI [E105]. NHS budgets. |

Also checked with one search each and killed: pipeline TVC records (one-off project; Irth already imputes with ML [E95]); utility ignition reporting (rule; three reporting utilities [E37]); Smokehouse Creek (the information was known, not unseen [E35]); FAA SMS hazard reports for Part 135 operators (low volume per operator; buyers small; NTSB Most Wanted List context [E96]). Patterns 10–24 not listed above were killed on reasoning in the table.

## 3. Top 5

Ranked by my opinion of problem, decision, buyer and gap. Model accuracy was not judged. Only #1 clears the bar as written; #2–3 survive weakly; #4–5 are the nearest misses and are shown so the ranking is honest.

### 1. Cabin fume-event gate for airlines — `physical-ai` (survives)

- **Pitch.** Read every tech-log entry, cabin-crew report and safety report that mentions a smell, haze or symptoms. Decide whether it is a probable oil or hydraulic contamination event and which source is likely (APU, left or right engine, packs, external). Flag whether it meets the SDR duty, and link it to earlier events on the same tail, APU serial or engine. Abstain to an engineer.
- **Buyer.** Director of reliability or engineering at Part 121 and EU or UK airlines, especially A320-family operators (80% of reported US events [E19]). Secondary buyers: safety (SMS) teams; workers' comp insurers; pilot and cabin-crew unions, as a neutral record.
- **Decision.** Event type (oil / hydraulic / de-icing / exhaust / galley-electrical / unrelated / abstain); SDR-reportable yes / no; repeat-on-component yes / no.
- **Why not done today.** Airlines decide case by case whether an event is "component-related". Crew narratives are inconsistent, and the same smell is written up as "dirty socks", "acrid" or "oil" across different systems. Root cause is found in only a quarter of A320 cases [E16], so links across events are the main evidence, and nobody draws them per item.
- **Evidence.**
  - ≥12 AAIB investigations, 2005–2021 [E1–E3]; ATSB AO-2023-026 and a 2025 operator concern about ignoring the tech history [E4–E5]; BFU [E6]; Swiss FOCA [E7]; CASA AC 91-34, Feb 2026 [E8].
  - Reported rates of 33 (FAA, 2015), 108 (WSJ, 2024) and ~800 (IATA internal) per million departures [E10–E11].
  - FAA-funded study finds far more events than the FAA reports [E9]; FAA 2024 voluntary reporting system [E17]; Congress letter, Sept 2025 [E17a]; National Academies study under way [E17b].
  - Suits seeking US$30–40M each, and a JetBlue concealment suit (Feb 2026) [E12–E14].
- **Incumbents checked.**
  - Repeat-defect tools that are generic, not fume-specific: Lufthansa Technik AVIATAR TRE; Veryon AIRE; SIAEC/A*STAR Cognitive Advisor [E61–E63].
  - Airbus: FAST guidance on APU-sourced events [E16a]; Honeywell APU seal upgrades [E16b].
  - TAP and Portugal's regulator are piloting sensors plus LLM classification, as a research and regulator project [E16].
  - Not checked by name: Airbus Skywise reliability modules, Boeing AnalytX, AMOS/TRAX AI add-ons, Pall Aerospace and other cabin-air sensor makers.
- **D-003 fit.** Good for a text-first product; better with sensor fusion. The interpreted object is an aircraft system, and the next step is a cabin-air sensor that the verdict interprets (TAP is moving there [E16]), which is the D-003 "AI-interpreted sensing" shape.
- **Market size (estimate, opinion).** US Part 121 fleet ~7,000 aircraft `[K]` × US$1k–3k per aircraft a year = US$7–21M. Bleed-air jets worldwide ~25,000 `[K]` × the same price = US$25–75M ceiling.
- **Biggest doubt.** Airlines may not want a per-item record that turns more events into reportable, discoverable ones while concealment suits are pending [E12–E14]. This is the same "legal may not want the record" risk that killed the PSIRT gate. Workers' comp payers have mostly won, which removes pressure. Second doubt: AVIATAR or Skywise could add a fume cluster within a year.

### 2. Public and crew reports as safety signals for passenger-transport operators — `physical-ai` (arguable; survives weakly)

- **Pitch.** Read every rider complaint, "How's my driving" call, crew rough-ride report and control-log note. Decide whether it describes a safety occurrence, and attach it to a vehicle, run or location so it reaches the safety team rather than customer service.
- **Buyer.** Chief safety officer at US transit agencies (PTASP plans; the 2024 rule strengthened safety committees [E28a]), UK train and tram operators, and large school-bus contractors.
- **Decision.** Safety-relevant yes / no / abstain; category (overspeed, rough ride, door, driver behaviour, defect, near miss); linkable vehicle or location.
- **Evidence.**
  - Chattanooga: 10 complaints and no central system, 6 dead (NTSB SIR-18/02, 2018) [E20].
  - Sandilands: a passenger's overspeed complaint 10 days before 7 deaths (RAIB 18/2017) [E21–E22], followed by Croydon PFD reports in 2021 [E23].
  - Rough-ride reports not acted on before derailments (RAIB 07/2007, 27/2014; Network Rail Donington lessons; May 2026 learning summary) [E24–E27].
  - MBTA relied on corporate memory, with 4,195 open and 12,423 pending defects (FTA, 2022) [E28–E29].
- **Incumbents checked.** WMATA/MIT MetRoBERTa (research, 2023) [E44]; APTA survey and video pilots [E45]; Spare's vendor claim [E45a]; fleet telematics and video (Samsara, Lytx, Geotab, Netradyne) for driver behaviour [E46–E47]. No deployed safety-routing product found.
- **Market size (estimate).** About 50 large US agencies × US$50k–200k + ~800 smaller × US$5k–20k + ~40 UK operators + 3 large school-bus contractors ≈ US$10–35M.
- **Biggest doubt.** In most board cases the condition was also visible to a sensor (tram data recorder, telematics, track-recording car). The boards' fix was speed supervision or a central log, not a judgment model. The share of safety-relevant contacts is small, and many buyers are public.

### 3. Second-opinion priority check on every wildfire-district inspection tag — `physical-ai` (survives weakly)

- **Pitch.** For every new or deferred inspection finding, compare the condition text, the asset, the fire-threat tier and the tag history against the assigned priority and due date. Flag misprioritised, mis-dated or undefended deferrals, replacing the regulator-required QA/QC sample with a 100% check.
- **Buyer.** Wildfire mitigation or asset-inspection QA lead at investor-owned utilities and large cooperatives with wildfire mitigation plans; strongest outside PG&E, which already has central review.
- **Decision.** Priority consistent yes / no / abstain; due date matches the rule yes / no; deferral defensible yes / no / abstain.
- **Evidence.**
  - Camp Fire: incorrect priority on Tower :27/221 [E30, F].
  - Mule: due date 12 instead of 6 months, US$1.074M [E30, F]; Edgewood: US$7.149M [E31].
  - Mosquito and Owens violations, 2026 [E32–E33].
  - ~170k repair backlog fine [E36]; Smokehouse Creek [E35].
- **Incumbents checked.** PG&E CIRT (in-house central review) [E38a]; Sharper Shape Asset Insights; Buzz Solutions; Noteworthy AI; Overstory; TRC [E48–E49]. None found that checks tag text against priority rules.
- **Market size (estimate).** 6 California IOUs plus ~40 western IOUs and large public or cooperative utilities with wildfire plans `[K]` × US$25k–1M ≈ US$10–30M.
- **Biggest doubt.** The inputs are really images and field reassessment, which is perception, and most violations are late work, which is capacity. The text check catches only the minority of misjudged tags, and the largest buyer already pays humans to do it.

### 4. Housing work-order verdict for the verifying party (DoD, housing authorities) — `outside` (nearest miss; killed as pitched)

- **Pitch.** Re-check every partner work order: priority right for mould, lead or gas, and closure supported. This replaces sampled incentive-fee checks.
- **Evidence.** GAO-20-281: data from all 14 partners was unreliable [E40]. Balfour Beatty paid US$65M for manipulating Yardi data [E41]. Senate PSI report, 2022 [E42]. GAO-23-105377 [E43].
- **Incumbents.** Yardi AI work-order triage (08/04/26) and public-housing AI in 2026 [E43a–E43b]; RealPage not confirmed.
- **Market size (estimate).** US$5–20M.
- **Biggest doubt.** The harm was deliberate manipulation, not unseen information. The data sits in Yardi, and the buyer is government. A neutral-verdict framing might suit the round-3 counterparty hunter better.

### 5. Pilot-records pattern check at hiring — `outside` (nearest miss; killed on volume)

- **Pitch.** Read every PRD and prior-employer record; flag patterns of training failure for flight-operations expert review.
- **Evidence.** Atlas 3591: concealed history, and records reviewed by designated agents, which the NTSB called inappropriate [E50]. PRD rule 2021, amended Sept 2025 [E51–E52]. Colgan 3407 `[K]`.
- **Incumbents.** None found (one search).
- **Market size (estimate).** US$2–6M.
- **Biggest doubt.** Volume is too low to need a cheap model, and NTSB wants a human expert to review.

## 4. Evidence

All access dates are 2026-12-20. Marks: F = opened and read; S = snippet only.

| Id | Claim | Source | Source date | Mark |
|---|---|---|---|---|
| E1 | AAIB A319 G-EZDD fumes event; oil contamination of the air conditioning; serious incident | [AAIB bulletin 4/2021](https://www.gov.uk/aaib-reports/aaib-investigation-to-airbus-a319-111-g-ezdd) | Mar 2021 | S |
| E2 | AAIB A320 G-EUYB: "numerous other similar fume events" reported to AAIB and CAA | [AAIB bulletin 9/2020](https://assets.publishing.service.gov.uk/media/5f16a2ab3a6f405c00b4456c/Airbus_A320-232_G-EUYB_09-20.pdf) | 2020 | S |
| E3 | Further AAIB A319/A320 fume investigations (G-EZEG 2005, G-EZWX 2016, G-EZIM, G-EZOI, G-EUYE, G-DBCB, G-EZFX, G-EUUT, G-EZNM, G-EZTK, G-EZBD, EI-DEO) | [G-EZWX](https://www.gov.uk/aaib-reports/aaib-investigation-to-airbus-a320-214-g-ezwx-28-november-2016); [G-EZEG](https://www.gov.uk/aaib-reports/airbus-a319-111-g-ezeg-30-december-2005); others listed in search results | 2005–2021 | S (titles only for most) |
| E4 | ATSB AO-2023-026 (B717, Hobart): operator's procedure focused on recording odours and crew care; maintenance programme changed | [ATSB safety issue](https://www.atsb.gov.au/safety-issues/AO-2023-026-SI-01) | 2023–24 | S |
| E5 | ATSB-published concern RA2025-00189: investigation ignored two APU replacements and five events (unverified concern, not a finding) | [ATSB](https://www.atsb.gov.au/node/2843) | 2025–26 | S (fetch failed) |
| E6 | BFU study could not verify toxic contamination in the events it investigated | via [search summary](https://www.atsb.gov.au/taxonomy/term/333) and press | ~2014 | S |
| E7 | Swiss FOCA analysis of smoke, smell and fume incidents | [BAZL ASR24](https://www.bazl.admin.ch/en/asr24-incidents-due-to-smoke-smells-fumes-fire) | 2024–25 | S |
| E8 | CASA AC 91-34, Management of smoke and fume events (v1.0) | [CASA](https://www.casa.gov.au/management-smoke-and-fume-events) | Feb 2026 | S |
| E9 | FAA-funded study (Harrison): events more frequent than FAA reports | [CBS SF](https://cbsnews.com/amp/sanfrancisco/news/study-shows-toxic-air-events-happening-on-more-flights-than-faa-reports) | ~2021 | S |
| E10 | FAA: <33 events per million departures (2015 review); airlines must file SDRs for smoke, vapour or noxious odours | [FAA cabin air quality](https://www.faa.gov/newsroom/cabin-air-quality-0) | undated | S |
| E11 | WSJ: 108 per million flights in 2024; IATA internal ~800 per million (secondary) | [Business Standard on WSJ](https://www.business-standard.com/health/toxic-fumes-aircraft-cabin-wsj-brain-fog-crew-illness-125091600220_1.html); [ALPA](https://www.alpa.org/articles/2026/11/cabin-fume-events-continue-to-take-their-toll-on-passengers-and-flight-crews) | Sept 2025; Nov 2026 | S |
| E12 | Pending suits: Harris v. Boeing (US$40M); JetBlue concealment suit (Feb 2026); 2020 Oregon workers' comp ruling against JetBlue/AIG; insurer comparison to asbestos | [Insurance Journal](https://www.insurancejournal.com/magazines/mag-features/2026/04/13/865244.htm) | 13 Apr 2026 | F |
| E13 | American Airlines flight attendant sues Airbus for US$30M | [AOL](https://www.aol.com/articles/american-airlines-flight-attendant-sues-203713594.html); [Law360](https://www.law360.com/mealeys/articles/2435255) | Jan 2026 | S |
| E14 | Litigation overview | [Shook Hardy](https://www.shb.com/intelligence/publications/2025/q4/arber-airplane-cabin-fume-incidents) | Q4 2025 | S |
| E15 | SDRs filed only when the airline ties the event to a component; "many times" it decides not | [AOL syndication](https://www.aol.com/articles/toxic-jet-engine-fumes-sickening-160522992.html) | 2025 | S |
| E16 | TAP: no leak found in 75% of A320-family cases, APU oil 11%; Portugal's ANAC suggests LLM classification; TAP seeks in-flight cabin-air monitoring | [Aerospace Global News](https://aerospaceglobalnews.com/news/portugal-ai-sensors-aircraft-fume-events/) | 2026 | S |
| E16a | Airbus: APU a recurring source of A320-family smell events | [Airbus FAST 52](https://aircraft.airbus.com/sites/g/files/jlcbta126/files/2022-04/FAST52.pdf) | Apr 2022 (file date) | S |
| E16b | Honeywell APU seal upgrades (from a leaked Airbus presentation; secondary) | search summary | 2019–20 | S |
| E17 | 2024 Act: FAA to build a voluntary employee reporting system for fume events (Sec. 362) | [Public Law 118-63](https://www.govinfo.gov/content/pkg/PLAW-118publ63/html/PLAW-118publ63.htm) | May 2024 | S |
| E17a | Congress letter to FAA on fume events | [Pappas letter](https://pappas.house.gov/sites/evo-subsites/pappas.house.gov/files/evo-media-document/09.25.2025-letter-to-faa-on-toxic-fume-events.pdf) | 25 Sept 2025 | S |
| E17b | National Academies committee study under way | [NASEM](https://www.nationalacademies.org/projects/DELS-BEST-25-01/event/47295) | 2025–26 | S |
| E18 | News investigation built custom software (statistical model plus LLM check) because events are not tagged | [Journalism award entry](https://awards.journalists.org/entries/toxic-fumes-are-leaking-into-airplanes/) | 2025–26 | S |
| E19 | A320 family 20% of the US fleet, 80% of reported events; FAA maintenance reports 2018–23 classified by hand | [MDPI 2021](https://mdpi.com/2226-4310/8/5/122); [MDPI 2025](https://mdpi.com/2226-4310/12/5/437) | 2021; 2025 | S |
| E20 | NTSB: 10 complaints about the Chattanooga driver; no centralised complaint system; Baltimore case in same report | [NTSB SIR-18/02](https://www.ntsb.gov:443/safety/safety-studies/Documents/SIR1802.pdf); [School Bus Fleet](https://www.schoolbusfleet.com/news/ntsb-cites-driver-oversight-issues-in-2-fatal-school-bus-crashes) | 2018 | S |
| E21 | RAIB 18/2017 Sandilands: 7 dead, 61 injured; overturning risk not understood | [RAIB](https://www.gov.uk/raib-reports/overturning-of-a-tram-at-sandilands-junction-croydon) | 7 Dec 2017 | S |
| E22 | Passenger complaint about a speeding tram at the same curve 10 days earlier; driver did not report | [Inside Croydon](https://insidecroydon.com/2017/12/07/tram-crash-report-finds-systemic-problems-with-operators/amp/) | 7 Dec 2017 | S |
| E23 | Croydon tram PFD reports ×4 | [Judiciary](https://www.judiciary.uk/wp-content/uploads/2021/10/Croydon-tram-incident-Prevention-of-Future-Deaths-Reports-x4-2021-0337_Published.pdf) | Oct 2021 | S |
| E24 | RAIB 07/2007: lack of timely action on known rough track; review fault reporting (attribution from snippet) | [ERA copy](https://www.era.europa.eu/system/files/2023-08/20070327_R072007_RER_29052006.pdf) | 2007 | S |
| E25 | Liverpool Street derailment: passengers reported a rough ride | [RAIB 27/2014](https://www.gov.uk/raib-reports/derailment-at-liverpool-street-station-london) | Dec 2014 | S |
| E26 | Donington: no process to respond to a rough-ride report; known poor track not inspected | [Network Rail lessons](https://safety.networkrail.co.uk/tools-resources/safety-bulletins/lessons-learnt-donington-derailment-10-jan-2013v3) | 2013–14 | S |
| E27 | RAIB summary of learning on freight derailments | [RAIB](https://www.gov.uk/government/publications/summary-of-learning-5-freight-train-derailments-v6-may-2026/summary-of-learning-5-freight-train-derailments) | May 2026 | S |
| E28 | FTA MBTA inspection: 20 findings; 4,195 open, 12,423 pending defects | [FTA SMI report](https://www.transit.dot.gov/sites/fta.dot.gov/files/2022-08/FTA-Safety-Management-Inspection-Report-for-MBTA-and-DPU_0.pdf) | 31 Aug 2022 | S |
| E28a | PTASP final rule (safety committees; effective 13 May 2024) | [Federal Register](https://www.govinfo.gov/content/pkg/FR-2024-04-11/html/2024-07514.htm) | 11 Apr 2024 | S |
| E29 | MBTA relied on corporate memory rather than analysis of safety information | [FTA SD 22-10](https://www.transit.dot.gov/sites/fta.dot.gov/files/2022-08/FTA-Special-Directive-22-10.pdf) | Aug 2022 | S |
| E30 | Mule Fire citation: 8 violations, US$1.074M; wrong due date (12 vs 6 months); lists Camp Fire "incorrect priority" (Tower :27/221), Brewer and Sulphur findings | [CPUC citation](https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/investigations-wildfires/mule-fire-citation-8-29-2023.pdf) | 29 Aug 2023 | F |
| E31 | Edgewood citation US$7.149M (GO 95 Rules 18, 31.1, 37, 38) | [CPUC](https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/investigations-wildfires/conf---edgewood-final-citation--signed.pdf) | undated | S |
| E32 | Mosquito Fire NOV: three Rule 18 deadline misses in a Tier 3 fire-threat area | [CPUC](https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/acos-and-aeos/mosquito-fire-aco-07102026/mosquito-fire-nov.pdf) | ACO 10 Jul 2026 | S |
| E33 | Owens Fire report: Rule 18 violations over FSR delays | [CPUC](https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/investigations-wildfires/owens-fire/owens-fire-investigation-report.pdf) | 9 Jul 2026 | S |
| E34 | Old Fire SED report (FSR used to delay maintenance) | [CPUC](https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/investigations-wildfires/old-fire-investigation-reportpgeredacted.pdf) | undated | S |
| E35 | Smokehouse Creek: decayed pole; Osmose gave "priority one" in January; Xcel notified 9 Feb; failed 26 Feb | [Texas Tribune](https://www.texastribune.org/2024/05/01/texas-panhandle-wildfires-report/) | 1 May 2024 | S |
| E36 | PG&E fined for mishandling a 170k repair backlog | [NBC Bay Area](https://www.nbcbayarea.com/investigations/regulators-pge-backlogged-maintenance/3604728/?amp=1) | date unclear | S |
| E37 | CPUC ignition data omitted the Camp Fire | [CA State Auditor 2021-117](https://information.auditor.ca.gov/reports/2021-117/supplemental-fire-incident.html) | 2022 | S |
| E38 | Energy Safety notes data limits in utility ignition data | [Energy Safety](https://energysafety.ca.gov/wp-content/uploads/2025/06//recommendations-to-energy-safety-2025-adopted-1.pdf) | Jun 2025 | S |
| E38a | PG&E central inspection review team (CIRT) reviews field findings before tags are logged | [CPUC RDMF report](https://webproda.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-policy-division/reports/risk-baseddecision-makingframeworkrdmf_report_pge_20250925_final.pdf) | 25 Sept 2025 | S |
| E39 | Utility asset-inspection QA/QC sampling and pass-rate tables | [PG&E 2026–28 WMP errata](https://www.pge.com/assets/pge/docs/outages-and-safety/outage-preparedness-and-support/2026-2028-base-wmp-errata-r1.pdf); [Liberty data response](https://california.libertyutilities.com/uploads/Liberty%20Response%20to%20DR%20No.%20OEIS-P-WMP_2025-Liberty-004.pdf) | 2025 | S |
| E40 | GAO: work order data from all 14 partners unreliable for monitoring | [GAO-20-281](https://www.gao.gov/products/gao-20-281) | Mar 2020 | S |
| E41 | Balfour Beatty Communities guilty plea; Yardi data altered 2013–19; >US$65M | [DOJ](https://www.justice.gov/usao-sdga/pr/justice-department-announces-global-resolution-criminal-and-civil-investigations); [Construction Dive](https://www.constructiondive.com/news/balfour-beatty-communities-housing-pleads-guilty-fined-65-million-defraud-military/616876/) | Dec 2021 | S |
| E42 | Senate PSI staff report on privatised housing | [HSGAC](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/2022-04-26%20PSI%20Staff%20Report%20-%20Mistreatment%20of%20Military%20Families%20in%20Privatized%20Housing.pdf) | 26 Apr 2022 | S |
| E43 | GAO-23-105377 privatised housing oversight | [GAO](https://www.gao.gov/products/gao-23-105377) | Apr 2023 | S |
| E43a | Yardi work-order triage: AI categorises, prioritises, creates work order | [Yardi infographic](https://www.yardi.com/resources/the-fastest-path-from-resident-to-tech-infographic/pdf/) | 4 Aug 2026 | S |
| E43b | Yardi AI agents for multifamily; public-housing AI in 2026 | [Yardi press release](https://www.yardi.com/news/press-releases/yardi-delivers-ai-agents-for-every-multifamily-role-and-workflow/) | 15 Jun 2026 | S |
| E44 | MetRoBERTa: transit-topic model on WMATA CRM data; routing proposed | [arXiv 2308.05012](https://arxiv.org/pdf/2308.05012.pdf) | 2023 | S |
| E45 | Transit agencies testing AI; safety pilots mostly video | [ASCE](https://www.asce.org/publications-and-news/civil-engineering-source/article/2026/10/21/transit-agencies-are-testing-ais-potential-report-finds-with-broader-adoption-likely) | 21 Oct 2026 | S |
| E45a | Vendor claims AI flags rider complaints | [Spare](https://spare.com/blog/ai-agents-transit-operations) | 22 Sept 2025 | S |
| E46 | ~56% of commercial transport vendors deploy AI; video analytics common | [S&P Global](https://www.spglobal.com/market-intelligence/en/news-insights/research/2025/10/ai-driven-fleet-management-platforms-aim-to-advance-safety-across-fleets) | Sept 2025 | S |
| E47 | "How's My Driving" described as passive legacy feedback | [Bouncie](https://blog.bouncie.com/blog/how-ai-and-machine-learning-are-transforming-driver-behavior-monitoring) | Nov 2025 | S |
| E48 | Sharper Shape Asset Insights: automated defect detection | [Geo Week News](https://www.geoweeknews.com/news/sharper-shape-bolsters-utility-inspection-offering-with-ai-powered-asset-insights-for-automated-component-identification-and-defect-detection) | Oct 2024 | S |
| E49 | Buzz Solutions deployments; Overstory risk prioritisation; TRC on slow finding-to-work-order | [Buzz](https://lifestyle.kbew98country.com/story/14068/buzz-solutions-reports-continued-momentum-as-utilities-invest-in-scalable-ai-to-modernize-grid-inspections/); [Overstory](https://www.tdworld.com/wildfire/news/55417846/overstory-launches-integrated-ai-platform-to-deliver-first-living-model-of-grid-risk); [TRC](https://www.trccompanies.com/?p=32512) | 2025–26 | S |
| E50 | NTSB Atlas 3591: first officer concealed history; reliance on designated agents inappropriate; PRD delay contributed | [NTSB press release](https://ntsb.gov/news/press-releases/Pages/NR20200714.aspx) | 14 Jul 2020 | S |
| E51 | PRD final rule; operators must evaluate records before a pilot begins service | [Federal Register](https://www.federalregister.gov/documents/2021/06/10/2021-11424/pilot-records-database) | 10 Jun 2021 | S |
| E52 | Part 111 amended (90 FR 42526); PRD page updated | [FAA PRD](https://www.faa.gov/regulations_policies/pilot_records_database/) | Sept 2025; Mar 2026 | S |
| E60 | AS1282: three prior AUTO FAIL warnings; NTSB found no link to the plug | [NTSB](https://www.ntsb.gov/investigations/Pages/DCA24MA063.aspx); [press release](https://www.ntsb.gov/news/press-releases/pages/nr20250624.aspx) | 24 Jun 2025 | S |
| E61 | Lufthansa Technik AVIATAR Technical Repetitives Examination; TUI co-creation | [DOM](https://dommagazine.com/node/304194); [Aircraft IT](https://www.aircraftit.com/articles/case-study-transforming-repetitive-defect-detection-at-tui-airline-with-artificial-intelligence) | Q2 2025 | S |
| E62 | Veryon AIRE repeat-defect clustering | [Veryon](https://www.veryon.com/chronicx) | undated | S |
| E63 | SIAEC/A*STAR Cognitive Advisor | [A*STAR](https://www.a-star.edu.sg/ihpc/success-stories/from-logs-to-insights) | undated | S |
| E70 | CSB: Chevron did not act on six recommendations over 10 years | [Claims Journal](https://amp.claimsjournal.com/news/national/2013/04/16/227131.htm) | 16 Apr 2013 | S |
| E71 | CSB investigations with mechanical integrity findings | [CSB](https://www.csb.gov/recommendations/preventive-maintenance-investigations/) | undated | S |
| E72 | CSB: mechanical integrity a recurring root cause | [CSB fact sheet](https://www.csb.gov/assets/1/6/CSB_2018_FactSheet_Prev_Maint_04.pdf) | 2018 | S |
| E73 | API 510: risk-based deferral procedure with approvals | [Inspectioneering](https://inspectioneering.com/blog/2015-06-08/4637/overdue-equipment-and-inspecti) | 8 Jun 2015 | S |
| E80 | FDA 483s to 15 hospitals; FDA had not enforced user-facility reporting | [King & Spalding](https://www.kslaw.com/attachments/000/004/765/original/ca121216a-2.pdf); [RAPS](https://www.raps.org/resource/fda-targets-15-hospitals-over-significant-deviatio.html) | Oct–Dec 2016 | S |
| E81 | User-facility MDR inspections as an emerging signal | [FDA Law Blog](https://www.thefdalawblog.com/2016/01/user-facility-mdr-inspections-emerging-signal-of-an-fda-compliance-concern/) | Jan 2016 | S |
| E90 | GAO-10-389 defence supplier base | [GAO](https://www.gao.gov/assets/gao-10-389.pdf) | Mar 2010 | S |
| E91 | GAO-16-236: DoD not overseeing GIDEP reporting; no standard evidence threshold | [GAO](https://www.gao.gov/products/gao-16-236) | Feb 2016 | S |
| E92 | FAR 52.246-26: report counterfeit and critical nonconformances to GIDEP within 60 days | [Acquisition.gov](https://www.acquisition.gov/far/52.246-26); [Federal Register](https://www.govinfo.gov/content/pkg/FR-2019-11-22/html/2019-24960.htm) | Nov 2019; Aug 2024 version | S |
| E93 | ComplianceQuest automated nonconformance classification | [ComplianceQuest](https://www.compliancequest.com/nonconformance-management-software-for-aerospace-and-defense/) | undated | S |
| E94 | Agentic digital thread for aerospace nonconformities | [SAE](https://saemobilus.sae.org/papers/agentic-digital-thread-managing-non-conformities-manufacturing-aerospace-products-2026-26-0763) | 2026 | S |
| E95 | Irth uses ML to impute missing pipeline attributes for TVC gaps | [Irth](https://irthsolutions.com/blog/using-machine-learning-to-impute-data) | undated | S |
| E96 | NTSB Most Wanted: Part 135 operators lack SMS | [NTSB MWL](https://www.ntsb.gov/Advocacy/mwl/Pages/mwlfs-19-20/mwl3-fsa.aspx) | 2019–20 | S |
| E100 | Kirkup, Reading the signals (East Kent) | [GOV.UK](https://www.gov.uk/government/publications/maternity-and-neonatal-services-in-east-kent-reading-the-signals-report) | Oct 2022 | S |
| E101 | HSIB East Kent summary | [GOV.UK](https://www.gov.uk/government/publications/east-kent-hospitals-maternity-services-hsib-summary-report) | 2020 | S |
| E102 | CQC prosecutes Plymouth trust: £1,600 fine plus costs | [CQC](https://cqc.org.uk/news/releases/care-quality-commission-prosecutes-university-hospitals-plymouth-nhs-trust-breaching) | Sept 2020 | S |
| E103 | Spire Healthcare fined £5,000 | [CQC](https://cqc.org.uk/news/releases/care-quality-commission-prosecutes-spire-healthcare-limited) | 2020 | S |
| E104 | Royal Cornwall: 13 fixed penalties of £1,250 | [CQC](https://cqc.org.uk/news/releases/trust-fined-failures-complying-duty-candour-regulation) | undated | S |
| E105 | RLDatix on AI in patient safety; NHS harm-grading guidance | [RLDatix](https://www.rldatix.com/en-uki/resources/ai-and-patient-safety-the-risks-the-opportunities-and-what-needs-to-change/); [NHS England](https://www.england.nhs.uk/long-read/policy-guidance-on-recording-patient-safety-events-and-levels-of-harm/) | 2023–26 | S |
| E106 | PFD analysis: hospital deaths 44% (n=1,772) of PFDs 2013–22; LLMs can replicate thematic review of PFDs | [medRxiv 2023](https://medrxiv.org/content/medrxiv/early/2023/05/19/2023.05.19.23290187.full.pdf); [arXiv 2025](https://arxiv.org/pdf/2507.20786.pdf) | 2023; 2025 | S |

## 5. Not verified / open

- **14 CFR 121.703 wording.** The exact text on smoke and fumes was not read; the FAA page summary [E10] was used instead. The FAA InFO on fumes that appeared in results (InFO 24013) returned HTTP 403 and was not read.
- **WSJ (Sept 2025).** The article itself was not read; its figures come from secondary coverage [E11]. The IATA ~800 per million figure is single-source and secondary.
- **ATSB RA2025-00189.** This is a reporter's concern, not an ATSB finding [E5].
- **AAIB coverage.** Most AAIB items were seen as titles only. The count "≥12" is of distinct registrations in the search results, not of reports read.
- **RAIB 07/2007.** Its attribution to Millwood Bank comes from a search summary; the ERA file name does not confirm the title [E24].
- **Fume incumbents not checked by name:** Airbus Skywise reliability, Boeing AnalytX, AMOS/TRAX AI add-ons, cabin-air sensor makers.
- **Market sizes are estimates,** built from fleet and utility counts that are own knowledge `[K]`.
- **Overlaps to check before vetting.**
  - Pick #2 sits close to the round-2 "transit rider complaints" line, which was killed on reasoning without a search.
  - Pick #4 overlaps Awaab's Law (being vetted) and the round-2 multifamily kill.
  - Pick #1 sits near the excluded aviation MEL idea, but it is a different decision (fume classification and SDR duty, not deferral).
