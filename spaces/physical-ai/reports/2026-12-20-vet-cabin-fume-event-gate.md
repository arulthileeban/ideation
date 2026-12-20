# The cabin fume-event gate does not survive vetting: reporting is close to a written rule, the source cannot be read from records for most events, repeat linking is already sold, and the costly failures come from known APU faults and no-fault-found releases

- **Space:** Physical AI (scope fit assessed in this report)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict (opinion): do not add to the potential-ideas list.** The pain is real and growing, but the idea fails three earlier lessons. The decision is mostly a rule. The key input is diagnosis that records do not contain. And the harm comes from faults people already knew about [Z09, Z16–Z18, Z15].
- **Reportability is mostly a written rule.** EU and UK lists make "any ... smoke, fumes" reportable, and the FAA says SDRs are required "when smoke, vapor or noxious odors enter" [Z09, Z02]. The gap is airline will: internal-to-FAA reporting ran from 13% to 78% at two airlines, and no FAA enforcement was found [Z16, Z41].
- **The source cannot be read from the records.** A UK operator found a definitive cause in about 5% of post-event inspections. 52% of US fume SDRs give no clear source; the Swiss figure is 57% and TAP found no leak in 75% [Z16–Z20]. A text model can only guess what engineers could not find. This is the MEL triage failure again.
- **Repeats are logged and seen, and generic repeat tools already shipped in 2025–2026.** AVIATAR TRE, Collins Ascentia Repeaters, Veryon Chronic Detection and Skywise's apps cluster repeat write-ups [Z26–Z29]. Crews read earlier fume events in the log [Z17]. Airlines' fixes are hardware: Delta is replacing APUs on more than 300 jets [Z15, Z33, Z34].
- **The money goes to hardware and lawyers, not classification.** Suits seek US$30–40M each, and a shareholder probe has started [Z22, Z23]. A per-event "likely oil, repeat on this APU" record is what plaintiffs want and airline counsel has reason to avoid (opinion). As pitched, the idea is outside D-003.

## Question

Can a third party sell a cheap, typed decision model to airline reliability and engineering teams, mainly A320-family operators? The model would read every tech-log entry, crew report and maintenance write-up that mentions a smell, haze, smoke or fumes, adding engine and APU data where available. It would return three answers:

- the likely source;
- whether the event is reportable to the FAA, EASA or UK CAA;
- whether it repeats an earlier event on the same tail, engine or APU.

The brief was adversarial: try to kill the idea with evidence gathered today. The idea is pick #1 of the [round-3 investigation-findings hunt](../sources/2026-12-20-decision-hunt-notes/round-3-investigation-findings.md). Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md). The related [aviation MEL triage vetting](2026-12-20-vet-aviation-mel-triage.md) failed because the costly errors were in fault diagnosis and incumbents existed; this report checks for the same traps. Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-cabin-fume-event-gate-notes/notes.md).

## Findings

### 1. Method and limits

- Desk research only, one day, about 53 searches and 26 pages or documents opened. No airline, vendor, union, insurer or regulator was contacted.
- I downloaded and read the primary rule texts: 14 CFR 121.703, Public Law 118-63 §362, FAA InFO 24013 and 21002, H.R. 10267, UK CAA SN-2025/008 and the UK copy of Regulation 2015/1018. I also read three AAIB bulletins.
- Other pages were read through a summarising tool. Items seen only in a search summary are marked "snippet".
- The WSJ article on Delta was read from a copy on a third-party host. ALPA, ATSB and Business Wire blocked access, and the 2026 EU annex text could not be read.
- "Not found" means not found in this search. Regulatory readings are mine, not legal advice. Model accuracy was out of scope.

### 2. The rules

| Regime | What it requires | Is the reportability call a rule? | Source |
|---|---|---|---|
| **US, 14 CFR 121.703(a)(5)** | Report "an aircraft component that causes accumulation or circulation of smoke, vapor, or toxic or noxious fumes" in flight, within 96 hours. Required fields include "apparent cause". Reports may not be withheld because information is incomplete | **Partly.** The text turns on a component causing the fumes, which needs diagnosis. But the FAA's own page says airlines must file "when smoke, vapor or noxious odors enter". An airline that files every odour follows a rule | Z01, Z02 |
| **US, FAA Reauthorization Act 2024 §362** | (a) finish the 2018 bleed-air and sensor studies; (b) a voluntary crew reporting system within 180 days; (c) a National Academies study within 3 years; (d) the FAA "may" propose training, post-event actions and detectors a year after the study | No new airline duty. The FAA met (b) with InFO 24013, which routes reports into the existing SDR system and puts source, smell, duration and symptoms in a free-text field | Z03, Z04 |
| **US, implementation in 2026** | FAA lists §362(a) as done, (b) as InFO 24013 and (c) as agreements signed. Members of Congress asked in September 2025 for the system to be expedited. The NASEM committee lost three members in 2026 and has not reported | Rule-making is at least a year after a study with no date | Z02, Z07, Z08 |
| **US, Cabin Air Safety Act of 2026 (H.R. 10267)** | Would require annual training, FAA investigations when someone needs medical care, and onboard detectors that identify the source within 180 days | A bill only. Introduced 2026-09-03 and referred to committee; versions have been introduced in earlier Congresses without passing | Z06 |
| **EU and UK, Regulation 2015/1018 under 376/2014** | Annex I 4(2): "Any burning, melting, smoke, fumes, arcing, overheating, fire or explosion"; 4(3): contaminated air that "has or could have endangered" occupants | **Yes, for 4(2).** "Any ... fumes" is a keyword rule. EU 2026/1821 replaced the annexes from August 2026; the new wording was not read | Z09 |
| **UK CAA** | SN-2025/008 (June 2025), "following industry engagement", asks operators to set procedures for "smell/odour events that are not smoke/fumes events" | Pushes the other way: it lets operators sort out benign odours. That sorting is done in flight by crews | Z10 |
| **Australia, CASA AC 91-34 (Feb 2026)** | Advisory: recognising and managing events, with a sample report form (snippet) | Guidance, not a duty | Z11 |
| **EASA** | Research (FACTS, 2017 studies, a long-term-effects project to December 2024) found cabin air comparable to indoor air. No 2025–2026 rule-making found (snippets) | No new duty | Z12 |
| **SAE** | AIR4766/2, ARP4418B, AIR6418 cover chemicals and bleed-air sampling. AIR6945 and AS6923 (2021) cover sensor design and portable troubleshooting devices. AC-9M is working on installed sensors "to improve troubleshooting procedures on reported fume events" | The standards bodies treat source-finding as a sensor problem | Z02, Z13 |
| **US states** | None found | — | Z41 |

**Reading (opinion).** The only part of reportability that needs judgment is the US "component" test. That test depends on a diagnosis the records usually lack (section 4). The rest is a keyword rule plus a filing policy. The gap the hunter saw is will, not classification: one airline sent 70% of its internal fume events to the FAA and another 13% [Z16].

### 3. Pain and money: real, rising, and spent on hardware and lawyers

- **Events are rising and concentrated.**
  - The WSJ counted 12 fume events per million departures at the biggest US airlines in 2014 and 108 in 2024. A320 rates were more than seven times the 737's [Z14].
  - In 2018–2023 SDRs, the A320 family was about 20% of the US fleet and about 80% of fume events. 143 A320-family aircraft had five or more fume SDRs; one had 48 [Z16].
  - In the UK, one operator reported 536 smell, smoke or fumes events to the CAA in 2019, 398 of them on A320s [Z17].
- **Litigation is growing but aimed mostly at manufacturers.**
  - Harris v. Boeing seeks US$40M; Ferrel v. Airbus seeks at least US$30M (snippet) [Z22, Z23].
  - Three ex-JetBlue flight attendants sued JetBlue, Airbus and Honeywell in September 2025. Another JetBlue flight attendant sued the airline for concealment in February 2026, and a law firm is investigating JetBlue's directors over non-disclosure [Z15, Z22].
  - One 2025 suit against Airbus was voluntarily dismissed (snippet). No 2025–2026 settlement or verdict was found. The older outcomes are a 2011 Boeing settlement and a defence verdict [Z23, Z24].
  - A defence lawyer compared the possible insurance exposure to asbestos; causation remains "the key issue" [Z22].
- **Workers' compensation.** In 2020 an Oregon judge found causation for a JetBlue pilot, overturning JetBlue's and AIG's denial, and added a 25% penalty for unreasonable denial [Z22]. That is one payer loss, not a trend.
- **Cost per event is modest.** Kansas State estimated US$32,000–47,000 per incident and US$4.5–7M across the US in 2012 [Z35]. At 700–1,100 US events a year, that is roughly US$22–52M a year (my estimate; 2012-era unit costs). No fume-specific figure was found for APU removals, crew sick leave or diversions.
- **What airlines actually buy is hardware.**
  - Delta is replacing APUs on more than 300 A320-family jets, about 90% done; the program started in 2022 [Z15].
  - American has upgraded Honeywell APU seals since April 2023 [Z15]. easyJet and the Lufthansa Group fit carbon cabin filters (snippets) [Z33].
  - Honeywell markets its third seal fix for "reduced possibility of in-cabin odor events" (snippet) [Z34].
  - Airbus says moving the APU inlet would cut smell events by 85%, but only on new aircraft [Z15].

### 4. Rule or judgment, decision by decision

| Decision | What settles it today | What is left for judgment | Verdict (opinion) |
|---|---|---|---|
| **Is this a fume event at all?** | Airlines already tag SDRs as "smoke/fumes/fluid loss"; ATA chapters 21, 36 and 49; Airbus's structured smell descriptors; ATA Spec 126 and CASA forms | Slang and misspellings defeat keywords ("dirty socks", "farmyard") [Z16, Z30, Z31]. Benign odour or fume event is decided in flight by the crew [Z10] | Small, real gap. Keyword plus code rules catch most; a model helps at the margin |
| **Reportable?** | EU and UK: "any ... fumes" [Z09]. US: file when noxious odours enter, per FAA [Z02] | Only the US "component" test, which needs a found cause | **Rule**, plus a filing policy. The miss is will (13–78%) [Z16] |
| **Likely source?** | Post-event work packages and troubleshooting: conditional inspections of the APU, packs and ducts [Z17] | Most events have no answer to learn from. Definitive cause in about 5% at one UK operator; 52% unclear in US SDRs; 57% in Switzerland; 75% no leak at TAP [Z16–Z20] | **Diagnosis, not text.** No ground truth for most events, so a model cannot be calibrated on them. The standards bodies and TAP are moving to sensors [Z02, Z19] |
| **Repeat on the same tail, engine or APU?** | Tail and component fields; post-event work packages; generic repeat-defect tools [Z26–Z29] | Linking smells across differently worded entries. But crews already read the prior event in the log, and the aircraft went back into service after no fault was found [Z17] | **Already sold, and not the failure.** The repeats were seen; nobody could find the cause [Z17, Z18] |

The MEL lesson repeats. There, the costly errors were in fault diagnosis; here, the source is unknown because troubleshooting finds nothing [Z18]. A model reading the same write-up cannot know more than the engineer who inspected the aircraft (opinion).

### 5. Incumbents

| Vendor | What it does | Threat | Source |
|---|---|---|---|
| **Lufthansa Technik AVIATAR TRE** | First AI tool on AVIATAR (early 2025), co-built with TUI. Analyses defects from "all technical logbook write-ups", groups identical components, assigns ATA chapters | **High for repeat linking.** Reads any tech log, not just AVIATAR's | Z26 |
| **Collins Ascentia Repeaters** | Launched April 2025 with Republic Airways. NLP over free text and codes to cluster repeaters; built on logs from about 15 airlines | High for repeat linking | Z27 |
| **Veryon next-generation Defect Analysis** | September 2026: Chronic Detection with adaptive clustering, fault data, rogue-parts detection, AI chronic summaries. Data from about 30% of the world fleet | High for repeat linking and rogue APUs. No fume mention | Z28 |
| **Airbus Skywise** | Store lists a Repetitive Defects app and a Cabin Defects app that uses NLP on logbook defects. Airbus also ran Project Fresh to centralise operator fume data (2016–2021) | **High on A320s.** The OEM holds cross-operator fume data and the platform (snippets) | Z15, Z29, Z30 |
| **Honeywell Forge for APUs** | Downloads APU fault data to predict failures (vendor claims) | Medium. Owns APU health data | Z34 |
| **Teledyne ACES** | Cabin and flight-deck sensor detecting oil, hydraulic fluid, de-icing fluid and fuel. FAA STC for 737 and A320 (2021); four carriers by 2022 (snippets) | Medium now; high if sensors are mandated. A sensor answers "which fluid" better than text | Z32 |
| **Unions** | CUPE/GCAQE GCARS form (February 2026, about 100 reports); AFA-CWA form (snippets) | Low commercially. Free tools set the union price at zero | Z36 |
| **Safety-reporting tools** (Coruson, Q-Pulse, AQD, Intelex, Comply365) | No fume module found; Intelex is configurable | Low | Z36 |
| **Start-ups** | None found that classify fume events; one 2023 sensor start-up | — | Z42 |
| AMOS, TRAX, Ramco, IFS, GE, Boeing | Nothing fume-specific found | — | Z42 |

**Reading (opinion).** Nobody sells a fume-specific verdict; the hunter was right on that. But the three parts of the verdict are each covered or blocked. Generic repeat tools cover linking, rules cover reporting, and diagnosis or sensors cover source. What remains is a fume label on top of an existing repeat tool. AVIATAR, Veryon, Collins or Skywise could add it as a saved filter.

### 6. The discoverability fear: does it kill or flip the idea?

- **Against the airline buyer.**
  - Tech logs and SDRs are already records. A model verdict such as "likely engine oil, fourth event on this APU" is a new, dated statement of what the airline knew. That is the evidence plaintiffs' firms are recruiting for [Z22, Z25] (opinion).
  - An Airbus staffer wrote in 2019, "Don't officially give them the report", about a study naming airlines and aircraft [Z15].
  - An Australian reporter alleged that an operator edited its manual toward "more ambiguous definitions" that raise the bar for declaring a fume event. The operator disputed part of the account (snippet) [Z21].
  - 49 U.S.C. 44735 limits the FAA's public release of safety data, but no civil-discovery shield for airline-held records was found [Z40].
- **For the record.**
  - The JetBlue directors probe is about failing to disclose a systemic risk, so not knowing is also a risk [Z22].
  - Insurers "will focus on what manufacturers and airlines knew and what steps they took" [Z22].
  - The Oregon penalty punished an unreasonable denial [Z22].
- **Who would demand the record.** No insurer exclusion or underwriting requirement was found. Lessors are entitled to maintenance records but nothing fume-specific was found (snippet) [Z39]. Unions and the FAA want it, but unions use free forms and the FAA keeps its §362 data as free text [Z04, Z36].
- **Conclusion (opinion).** For the airline buyer, the fear does not flip. It strengthens the kill, as in the [PSIRT gate](../../ai-appsec/reports/2026-12-20-vet-psirt-intake-gate.md). It flips only for plaintiffs, unions and possibly the FAA. None showed a budget beyond free forms and expert-witness fees.

### 7. Market size (estimates)

- **Buyers.** The A320 family has "300+ customers" and 12,321 deliveries to October 2025; a secondary source lists more than 350 operators [Z37]. The 737 adds little demand: 3% of US fume SDRs [Z16].
- **US.** The A320 family is about 20% of the US fleet [Z16], so on the hunter's 7,000-aircraft Part 121 fleet that is about 1,400 aircraft. At an assumed US$1,000–3,000 per aircraft-year, that is US$1.4–4.2M a year if every US A320 operator bought (estimate). The hunter's US$7–21M counted every US aircraft.
- **Worldwide.** About 11,000–12,000 A320-family aircraft × US$1,000–3,000 ≈ US$11–36M a year ceiling (estimate).
- **Against the cost.** US fume events cost roughly US$22–52M a year (estimate, section 3). A tool that classifies rather than prevents would capture a small share.
- **Prices.** No public per-aircraft price was found for any reliability or predictive-maintenance product [Z38]. All market figures are estimates on assumed prices.

### 8. Inputs

- **Tech logs and crew reports: the airline's, and exportable.** AVIATAR TRE reads write-ups from any tech log [Z26]. Crew and cabin reports sit in the airline's safety system. TAP notes that medical information is held separately and is sensitive [Z19].
- **Engine and APU data: partly locked.** Airlines generally retain ownership, but OEM analytics are sold under maintenance contracts (snippets) [Z39]. Honeywell holds APU health analytics [Z34]. Oil-uplift trends are likely in the airline's own maintenance records (opinion; not verified).
- **Labels: the real gap.** The source label exists for a minority of events [Z16–Z20]. Without it, the "likely source" output cannot be checked against outcomes.

### 9. Scope fit (D-003)

- **As pitched, the idea is outside D-003.** The "sensor" is a crew member's nose and a tech-log line. The same reasoning put MEL triage outside scope: it was a text decision on logbook entries [D-003 in DECISIONS.md](../../../DECISIONS.md).
- **It would fit only if reshaped** around interpreting an onboard air-quality sensor such as Teledyne ACES or TAP's analyser. Few aircraft carry one, TAP's approval is not expected until end-2026, and no rule requires sensors yet [Z06, Z19, Z32]. If a sensor mandate comes, the sensor makers are best placed to interpret their own data (opinion).

### 10. Scorecard

For reliability and engineering teams at A320-family operators: fume and odour events recur on the same aircraft, are reported inconsistently, and now carry litigation risk. Today teams use post-event work packages, generic repeat-defect tools and hardware fixes. The proposal is a third-party typed model giving source, reportability and repeat verdicts per event.

| Criterion | Assessment | Evidence / date | Confidence |
| --- | --- | --- | --- |
| Pain and frequency | 3. Frequent and rising (108 per million in 2024; 143 A320s with five or more fume SDRs), with suits and a shareholder probe. But the cost sits in diagnosis and hardware, and a 2015 estimate is only US$32,000–47,000 per event | Z14–Z17, Z22, Z35; desk research, 2026-12-20 | Medium: several independent sources agree on frequency; cost data is old; nothing ties the pain to classification |
| Buyer and budget | 2. Spend found goes to APUs, seals and filters. No purchase of fume classification found. Airline counsel has reason to avoid the record; unions and plaintiffs, who want it, have no budget found | Z15, Z22, Z33, Z34, Z36; desk research, 2026-12-20 | Low: no buyer contacted; counsel's view is inferred |
| Product advantage | 2. Reportability is a rule or will problem; the source has no ground truth for most events; repeat linking is sold by AVIATAR, Collins, Veryon and Skywise. Only a fume-specific label is new | Z09, Z16–Z20, Z26–Z29; desk research, 2026-12-20 | Medium: primary rule texts and investigation reports; vendor features from releases and snippets |
| Acquisition and distribution | 2. A few hundred A320 operators. Tech-log access runs through platforms that already sell repeat tools; Airbus holds cross-operator fume data | Z26–Z30, Z37; desk research, 2026-12-20 | Low: channel untested |
| Economics | U. No price found; US ceiling estimated at US$1.4–4.2M a year for A320 fleets | Z37, Z38; estimate, 2026-12-20 | No evidence |
| Feasibility and delivery | 2. Text inputs are obtainable. But source labels are missing for 50–95% of events, and engine and APU analytics sit with OEMs | Z16–Z20, Z34, Z39; desk research, 2026-12-20 | Medium: the label gap appears in four independent sources |
| Repeat demand and expansion | U | None | No evidence |
| Founder advantage | U | No founder evidence in the repo for airline engineering | No evidence |

Scores are not summed. Three dimensions are unknown.

### 11. Critical risk and next test

**Critical risk:** none of the three answers needs a new per-event model.

- Reportability is a written rule or a filing choice.
- The source is unknowable from the records for most events.
- Repeat linking is already sold, and the repeats were seen.

What is left is airlines choosing not to report, and aircraft returning to service after no fault is found. Those are will and diagnosis failures that a classifier does not fix, and the record it creates is one airline counsel has reason to avoid.

**Next test (only if the owner wants to keep the idea alive):** five calls in two weeks with reliability or engineering managers at A320-family operators (at least two US, two EU or UK). Add one call with an aviation defence lawyer. Ask about the last 12 months:

- how fume events are tagged and linked;
- which repeat tool or work package they use;
- the last fume repeat chain or reportability call they missed;
- whether legal reviews fume records;
- whether they would share de-identified fume write-ups.

| | Threshold (set in advance) |
|---|---|
| Pass | At least 3 of 5 name a missed fume repeat chain or reportability call in the last 12 months that their current tool or work package did not catch; and at least 2 say legal would accept a per-event source and repeat verdict on file; and at least 1 offers 12 months of de-identified fume write-ups for a back-test |
| Kill | 1 or fewer of 5 name such a miss; or most say AVIATAR, Skywise, Veryon, Ascentia or their work package already covers it; or legal blocks the record at 2 or more of 5 |
| Desk pre-check (optional, free) | On public FAA SDR data for one year, compare a keyword-and-tail rule against the AFA hand count (2,845 events over four years). If the rule recovers 90% or more of the hand-classified events and repeat chains, the "is it a fume event" and "repeat" decisions are rules and the idea is dead without calls |

### 12. Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS.md.** The idea fails three earlier lessons:

- the decision is really a rule (reportability);
- the input is diagnosis the records do not hold (source);
- the harm comes from known, logged events and known APU faults, not unseen ones (repeats) [Z15, Z17, Z18].

Generic incumbents shipped repeat linking in 2025–2026. The pitched buyer has reason not to want the record.

**No reshape is proposed now.** Two were considered:

- **A neutral fume record for unions and workers' compensation.** Unions use free forms, and plaintiffs buy expert reports. No budget was found [Z36].
- **An interpreter for onboard cabin-air sensors.** This would fit D-003, but no rule requires sensors and few aircraft carry them [Z06, Z32].

**Suggested watch trigger (not a DECISIONS.md entry):** re-vet as a sensor-interpretation idea if the FAA proposes onboard air-quality monitoring after the National Academies study, or if the Cabin Air Safety Act or an equivalent passes. No DECISIONS.md entry is proposed.

### 13. Check of the hunter's claims

| Hunter claim | Result | Note |
|---|---|---|
| About 12 AAIB A319/A320 fume investigations, 2005–2021 | Partly confirmed, range extended | Three bulletins read (2020, 2021, 2022). G-EUUT is from 2022. The others were seen as titles only [Z17, Z18] |
| ATSB AO-2023-026 and a 2025 concern that an investigation ignored two APU replacements and five events | Corrected in part | RA2025-00189 is a reporter's concern about an operator's manual definitions. The operator says there was one APU replacement in 2025, not two in early 2024 (snippet) [Z21] |
| CASA AC 91-34, February 2026 | Confirmed (snippet) | v1.0, migrated from Cabin Safety Bulletin 13, with a sample report [Z11] |
| Rates of 33, 108 and ~800 per million show an inconsistent, unmade judgment | Figures confirmed; inference corrected | 33 is a 2015 FAA ceiling; 108 is WSJ's 2024 SDR count; ~800 is WSJ's reading of internal industry data, attributed to IATA only by a secondary outlet. They count different things (filed SDRs versus every odour). The 13–78% compliance spread is better evidence, and it points to will [Z14, Z16] |
| Suits seeking US$30–40M each in 2025–26 | Confirmed | Harris v. Boeing US$40M; Ferrel v. Airbus at least US$30M (snippet). Both target manufacturers. One 2025 suit against Airbus was dismissed. No settlements or verdicts found [Z22, Z23] |
| Workers' comp payers have mostly won | Unverifiable | One clear payer loss with a penalty (Myers, 2020); no aggregate data [Z22] |
| Insurers compare fume litigation to asbestos | Corrected | A defence lawyer quoted in Insurance Journal made the comparison, not an insurer [Z22] |
| SDRs are filed only when tied to a component; "many times" not | Partly confirmed | The rule text turns on a component. AFA's analysis says some operators report only confirmed defects and compliance ran from 13% to 78%. The "many times" quote was not found in sources read [Z01, Z16] |
| TAP found no leak in 75% of A320 cases; APU oil 11%; ANAC suggests LLMs | Confirmed | Also de-icing fluid 8%; A330 64% no finding [Z19] |
| FAA 2024 voluntary reporting system (Sec. 362) | Confirmed and corrected | The FAA met it with InFO 24013, which keeps source and symptoms in free text inside SDRs. Rule-making is optional and follows a study with no date [Z03, Z04, Z02] |
| A320 family is 20% of the US fleet and 80% of events | Confirmed | AFA author's hand classification of 2018–2023 SDRs [Z16] |
| No product makes this call; repeat tools are generic | Confirmed, but the gap is narrower | No fume-specific product found. Generic repeat linking shipped at AVIATAR (2025), Collins (2025) and Veryon (2026); Skywise lists a cabin-defect NLP app; Airbus ran Project Fresh; Teledyne sensors are certified [Z26–Z32] |
| Fits D-003 through sensor fusion | Corrected | As pitched it is a text decision; it fits only with an onboard sensor, which few aircraft carry [Z32] |
| US$7–21M US, US$25–75M worldwide | Corrected | No price found. Limited to A320 fleets, my estimate is US$1.4–4.2M (US) and US$11–36M (worldwide) [Z16, Z37] |
| Biggest doubt: airlines may not want a discoverable record | Supported | The evidence leans toward the fear (section 6) |

## Evidence

All sources checked 2026-12-20. "Read" means the text was downloaded or fetched and read. "Snippet" means only a search tool's summary was seen.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| Z01. 14 CFR 121.703(a)(5) requires reporting "an aircraft component that causes accumulation or circulation of smoke, vapor, or toxic or noxious fumes" in flight; reports due within 96 hours; "apparent cause" is a field; (g) no withholding for incomplete information | [eCFR, 14 CFR 121.703](https://www.ecfr.gov/current/title-14/chapter-I/subchapter-G/part-121/subpart-V/section-121.703) | Version as of 2026-12-01 / 2026-12-20 | Primary regulation; downloaded through the eCFR API and read |
| Z02. FAA: no definition of a fume event; airlines must file SDRs "when smoke, vapor or noxious odors enter"; §362(a) studies "Completed", (b) met by InFO 24013, (c) NASEM agreements signed; SAE AC-9M works on installed sensors to improve troubleshooting | [FAA, Cabin Air Quality](https://www.faa.gov/newsroom/cabin-air-quality-0) | 2025-09-04 / 2026-12-20 | Primary agency page; read. The FAA's paraphrase is broader than the rule text in Z01 |
| Z03. §362: voluntary crew reporting system within 180 days with fields including "source (if discernible)"; FAA may not publish event data or use unvalidated reports for enforcement; NASEM study within 3 years; FAA "may" propose training, post-event actions and detectors within a year after the study | [Public Law 118-63, §362](https://www.govinfo.gov/content/pkg/PLAW-118publ63/html/PLAW-118publ63.htm) | 2024-05-16 / 2026-12-20 | Primary statute; downloaded and read |
| Z04. InFO 24013 standardises Part 121 fume SDRs; dropdowns capture flight, date and phase; description, location, source, duration, medical attention and other factors go into the free-text "Problem Description" | [FAA InFO 24013](https://www.faa.gov/other_visit/aviation_industry/airline_operators/airline_safety/info/all_infos/InFO24013.pdf) | 2024-11-12 / 2026-12-20 | Primary FAA guidance; downloaded and read; advisory |
| Z05. InFO 21002 introduced FAA cabin-air educational materials under the 2018 Act and recommends crew and technician training and reporting procedures | [FAA InFO 21002](https://www.faa.gov/sites/faa.gov/files/about/initiatives/cabin_safety/section_326/InFO21002.pdf) | 2021-03-01 / 2026-12-20 | Primary FAA guidance; downloaded and read |
| Z06. Cabin Air Safety Act of 2026 (H.R. 10267), introduced 2026-09-03 and referred to committee: annual training NPRM, mandatory FAA investigation when medical attention beyond first aid is needed, onboard source-identifying detectors within 180 days, MMEL inclusion. No committee action found; earlier versions introduced in prior Congresses | [H.R. 10267 text](https://www.govinfo.gov/content/pkg/BILLS-119hr10267ih/html/BILLS-119hr10267ih.htm); [Garamendi release](https://garamendi.house.gov/media/press-releases/garamendi-blumenthal-reintroduce-bill-protect-airline-passengers-crew) | 2026-09-03 / 2026-12-20 | Bill text read; status and history are snippets; a bill, not law |
| Z07. NASEM study on cabin air and fume events is in progress; members resigned in March and July 2026; an open session was held in August 2026; no report found | [NASEM project DELS-BEST-25-01](https://www.nationalacademies.org/projects/DELS-BEST-25-01) | 2026 / 2026-12-20 | Snippet |
| Z08. Members of Congress asked the FAA on 2025-09-25 to expedite the standardized fume reporting system; APFA backed a similar push in July 2026 | [Pappas letter](https://pappas.house.gov/sites/evo-subsites/pappas.house.gov/files/evo-media-document/09.25.2025-letter-to-faa-on-toxic-fume-events.pdf); [APFA](https://www.apfa.org/?p=97726) | 2025-09-25; 2026-07 / 2026-12-20 | Snippets; APFA page returned 403 |
| Z09. Regulation 2015/1018 Annex I 4(2): "Any burning, melting, smoke, fumes, arcing, overheating, fire or explosion"; 4(3): contaminated air that "has or could have endangered" occupants; Annex II (16): identified burning, smoke, overheating. EU 2026/1821 replaced Annexes I–III from August 2026 | [UK legislation copy of 2015/1018](https://www.legislation.gov.uk/eur/2015/1018/data.htm); [EUR-Lex 2026/1821](https://eur-lex.europa.eu/eli/reg_impl/2026/1821/oj) | 2015, UK retained; 2026-07-27 / 2026-12-20 | UK copy read. EU 2026 annex text not read (empty page); the EU wording may differ |
| Z10. UK CAA SN-2025/008: "Following industry engagement", operators should have procedures for "smell/odour events that are not smoke/fumes events", with training on "recognition, differentiation" | [UK CAA SN-2025/008](https://www.caa.co.uk/publication/download/25210) | 2025-06-02 / 2026-12-20 | Primary guidance; PDF read; not mandatory |
| Z11. CASA AC 91-34 v1.0, February 2026: management of smoke and fume events; content from Cabin Safety Bulletin 13; sample report in Appendix A | [CASA](https://www.casa.gov.au/management-smoke-and-fume-events) | 2026-02 / 2026-12-20 | Snippet; advisory |
| Z12. EASA: FACTS and 2017 studies found cabin air similar to indoor environments; long-term-effects project ended December 2024; no 2025–2026 rule-making found; an older cabin-air task closed without rule changes | [EASA studies](https://www.easa.europa.eu/en/newsroom-and-events/press-releases/easa-publishes-two-studies-cabin-air-quality); [EASA project](https://www.easa.europa.eu/research-projects/cabin-air-quality-assessment-long-term-effects-contaminants); [Airguide](https://airguide.info/eu-aviation-safety-agency-states-that-the-industry-must-implement-new-cabin-air-standards/) | 2017–2024 / 2026-12-20 | Snippets; Airguide article undated; absence finding for 2025–2026 |
| Z13. SAE: AIR4766/2 airborne chemicals (reaffirmed 2011); ARP4418B bleed-air sampling; AIR6418 transient methods (2022); AIR6945 sensor design information (2021); AS6923 portable devices for maintenance troubleshooting (2021); no installed-sensor standard found | [SAE AS6923](https://saemobilus.sae.org/standards/as6923-portable-measuring-devices-systems-maintenance-troubleshooting-aircraft-cabin-flight-deck-air-quality-issues); [SAE AIR6945](https://saemobilus.sae.org/content/AIR6945); [SAE ARP4418B](https://saemobilus.sae.org/content/ARP4418B) | 2011–2022 / 2026-12-20 | Snippets; standards are paywalled |
| Z14. WSJ analysed over one million SDRs with custom software, a statistical model and an LLM check; 12 per million departures in 2014 to 108 in 2024 at the biggest US airlines; A320 rates more than seven times the 737's; repeats rose after Airbus loosened maintenance requirements; lobbying against sensors | [Online Journalism Awards entry](https://awards.journalists.org/entries/toxic-fumes-are-leaking-into-airplanes/) | 2025–2026 / 2026-12-20 | Award entry summarising the investigation; read; the WSJ article itself was not read |
| Z15. WSJ: Delta replacing APUs on more than 300 A320-family jets since 2022, about 90% done; "airlines have different standards when reporting to the FAA"; Airbus changes from 2017 let airlines "regularly send aircraft back into service after a fume event"; optional 2019 Airbus–Honeywell guide; 2019 email "Don't officially give them the report"; Airbus told customers in 2001 of a worn APU seal; Project Fresh 2016–2021: 12% internal APU leaks, the rest ingested via the inlet; top inlet cuts smell events 85% on new aircraft; JetBlue suit 2025-09-03 against JetBlue, Airbus, Honeywell; American seal upgrades since April 2023 | [WSJ article, third-party copy](https://s3images.coroflot.com/user_files/individual_files/original_pdf_221275_qx0dyve0mr6btxixjnkabizix.pdf); [Fox News summary](https://www.foxnews.com/travel/toxic-air-sickens-crew-passengers-airlines-delta-upgrades-engines-more-than-300-planes) | 2025-09 / 2026-12-20 | Read from a copy of unconfirmed provenance; quotes match secondary coverage; company documents as reported by the WSJ |
| Z16. AFA author's hand classification of 2018, 2019, 2022 and 2023 SDRs: 9,158 airline-tagged smoke/fumes/fluid-loss SDRs; 2,845 oil, bleed or hydraulic fume events; A320 family about 20% of fleet and 80% of events; 737 3%; 143 A320s with five or more fume SDRs, one with 48; source APU 33%, engines 11%, packs 4%, unclear 52%; compliance 13% to 78% at two airlines in 2024; slang and spelling errors defeat keywords | [MDPI Aerospace 12(5) 437](https://www.mdpi.com/2226-4310/12/5/437) | 2025-05-14 / 2026-12-20 | Peer-reviewed; read. Author works for AFA and writes expert reports for injured crew; manual classification by one analyst |
| Z17. AAIB G-EUYB: operator's post-fume Work Packages; aircraft returned to service, then "four further events ... no faults could be found"; CAA received 674 smell, smoke or fumes MORs in 12 months, 3,166 in five years; operator reported 536 in 2019, 398 on A320s; another crew saw the prior event "recorded in the maintenance log" | [AAIB Bulletin 9/2020](https://assets.publishing.service.gov.uk/media/5f16a2ab3a6f405c00b4456c/Airbus_A320-232_G-EUYB_09-20.pdf) | 2020 / 2026-12-20 | Primary investigation report; read |
| Z18. AAIB G-EUUT: no technical cause; in the operator's fleets "a definitive technical cause has only been identified in approximately 5% of occurrences" | [AAIB Bulletin 11/2022](https://assets.publishing.service.gov.uk/media/63469a41e90e0731a307b5a2/Airbus_A320-232_G-EUUT_11-22.pdf) | 2022 / 2026-12-20 | Primary; read; one operator's figure |
| Z19. TAP, October 2024 to August 2026: no leak or malfunction in 75% of A320-family cases, APU oil 11%, de-icing 8%; A330 64% no finding; analyser on 87 flights detected nothing; ANAC thinks LLMs could structure narratives; reports are free text; approval for in-service analyser expected end-2026 | [Aerospace Global News](https://aerospaceglobalnews.com/news/portugal-ai-sensors-aircraft-fume-events/) | 2026-09-22 / 2026-12-20 | Trade press with airline and regulator sources; read |
| Z20. Swiss FOCA 2024: about 19% of smoke, smell and fume incidents traced to engines or APU; about 57% no identifiable cause or troubleshooting ongoing | [FOCA ASR24](https://www.bazl.admin.ch/en/asr24-incidents-due-to-smoke-smells-fumes-fire) | 2025-08-18 / 2026-12-20 | Regulator safety report; read; no totals given |
| Z21. ATSB RA2025-00189: reporter alleges an operator's manual shifted to "more ambiguous definitions" raising the threshold to declare a fume event; operator says one APU replacement in 2025, not two in 2024. AO-2023-026: operator changed oxygen guidance and maintenance program; safety issue closed | [ATSB RA2025-00189](https://www.atsb.gov.au/node/2843); [ATSB AO-2023-026 safety issue](https://www.atsb.gov.au/safety-issues/AO-2023-026-SI-01) | 2025–2026 / 2026-12-20 | Snippets; ATSB pages returned 403; the concern is unverified |
| Z22. Harris v. Boeing US$40M (late 2025); JetBlue flight attendant concealment suit (February 2026, North Carolina); law-firm probe of JetBlue directors over non-disclosure; Myers (Oregon, 2020) causation found against JetBlue and AIG with a 25% penalty; a defence lawyer compared exposure to asbestos; insurers will focus on what airlines knew; causation is "the key issue" | [Insurance Journal, 2026-04-13](https://www.insurancejournal.com/magazines/mag-features/2026/04/13/865244.htm); [Insurance Journal, 2026-03-20](https://www.insurancejournal.com/news/national/2026/03/20/862555.htm) | 2026-03-20; 2026-04-13 / 2026-12-20 | Trade press; read; pleadings not read |
| Z23. Ferrel v. Airbus, at least US$30M (January 2026); a United flight attendant's suit against Airbus filed 2025-04-09 and voluntarily dismissed 2025-07-03 | [Aeroxplorer](https://www.aeroxplorer.com/articles/american-airlines-flight-attendant-files-landmark-lawsuit-alleging-severe-illness-from-toxic-cabin-air-exposure.php); [Shook Hardy](https://www.shb.com/intelligence/publications/2025/q4/arber-airplane-cabin-fume-incidents) | 2025–2026 / 2026-12-20 | Snippets; outlets differ on Ferrel details |
| Z24. Terry Williams v. Boeing settled for an undisclosed amount; a Seattle jury found Boeing not liable to 26 Alaska Airlines flight attendants | [AVweb](https://avweb.com/news/boeing-settles-toxic-cabin-air-case/); [i-law](https://www.i-law.com/ilaw/doc/view.htm?id=43917) | 2011-10-07; undated / 2026-12-20 | AVweb read; jury verdict is a snippet and undated |
| Z25. Plaintiffs' firms recruiting; class actions may survive motions to dismiss; failure-to-warn theories; advice centres on insurance notice | [Morgan Lewis](https://www.morganlewis.com/pubs/2026/01/clearing-the-air-navigating-toxic-fume-litigation-risk) | 2026-01-12 / 2026-12-20 | Law-firm alert; read; nothing on records |
| Z26. AVIATAR TRE, the first AI tool on AVIATAR, can "analyze defects from all technical logbook write-ups", recognises identical components and assigns ATA chapters; co-created with TUI; "20+ airlines" claim | [Lufthansa Technik release](https://lufthansa-technik.com/en/aviatar-adds-technical-repetitives-examination-to-its-reliability-suite-f58a894db33f64fd); [Aviation Week](https://aviationweek.com/mro/emerging-technologies/lufthansa-technik-debuts-aviatars-first-ai-tool) | 2025 / 2026-12-20 | Snippets; airline count from a LinkedIn post, unverified |
| Z27. Collins Ascentia Repeaters launched with Republic Airways (200+ E-Jets); NLP over free text and codes to cluster repeaters; model built on logs from about 15 airlines | [RTX release](https://www.rtx.com/news/news-center/2025/04/09/rtxs-collins-aerospace-launches-ascentia-repeaters-with-republic-airways) | 2025-04-09 / 2026-12-20 | Snippet; vendor release |
| Z28. Veryon next-generation Defect Analysis: Chronic Detection with adaptive clustering, fault data, rogue-parts detection, AI chronic summaries; data from "roughly 30% of the world's fleet"; nearly 6,000 customers; no fume mention | [Business Wire via FinancialContent](https://www.financialcontent.com/article/bizwire-2026-9-9-veryon-unveils-next-generation-defect-analysis-pulling-aircraft-faults-and-part-failures-into-every-chronic) | 2026-09-09 / 2026-12-20 | Vendor release; read; no customers named; Business Wire original returned 403 |
| Z29. Skywise Store lists a Repetitive Defects app and a Cabin Defects app that uses NLP on logbook defects for cabin issues | [Skywise Store](https://aircraft.airbus.com/en/services/enhance/skywise/skywise-store-app-editors-programme); [Airbus brochure](https://mediaassets.airbus.com/pm_38_874_874923-8ke5dd9ndu.pdf) | Undated / 2026-12-20 | Snippets; whether either is used for fume events is unknown |
| Z30. Airbus "Project Fresh" to centralise analysis of fume incidents; enhanced ECS filtration with retrofit; BA reported hundreds of fume or odour events in a year; no flight-data correlation; odours described as "sweaty socks, manure and farmyard" | [Aviation Week](https://aviationweek.com/mro/safety-ops-regulation/airbus-operators-study-aircraft-fume-anomalies) | 2020-08-14 / 2026-12-20 | Trade press; read |
| Z31. Airbus poster "What's that smell?": report location, indications, duration, intensity, smell type (electrical, oil/old socks, chemical, waste, fuel), symptoms | [Airbus D10X poster](https://d10x.airbus.com/wp-content/uploads/2025/10/Airbus-D10X-Poster-Whats-that-smell.pdf) | 2025-10 / 2026-12-20 | Primary; read |
| Z32. Teledyne ACES cabin sensor: FAA STC for 737 (2021-03) and A320 (2021-07); implemented at four carriers by 2022; detects oil, hydraulic fluid, de-icing fluid, fuel | [Business Wire](https://www.businesswire.com/news/home/20210727005971/en); [Runway Girl Network](https://runwaygirlnetwork.com/2022/06/teledyne-aces-airbus-a320/) | 2021–2022 / 2026-12-20 | Snippets; current install base unknown |
| Z33. easyJet retrofitting Pall A-CAF odour filters ("expensive delays or air turn-backs"); Lufthansa Group A320s getting carbon filters | [HP Mag on easyJet](https://hpmag.co.uk/news/fullstory.php/aid/1380/.html); [Lufthansa Group](https://business.lufthansagroup.com/ge/en/news/carbon-filter-technology) | Undated / 2026-12-20 | Snippets; no before-and-after data |
| Z34. Honeywell 131-9A load-compressor seal upgrade marketed for "reduced possibility of in-cabin odor events"; Forge Connected Maintenance for APUs predicts failures from APU fault data | [Honeywell 131 series](https://aerospace.honeywell.com/en/products/auxiliary-power-and-thermal/131-series-apus); [Honeywell blog](https://aerospace.honeywell.com/us/en/about-us/blogs/moving-beyond-the-hype-of-predictive-maintenance) | Undated / 2026-12-20 | Snippets; vendor claims |
| Z35. Bleed-air contamination costs about US$32,000–47,000 per incident; about US$4.5–7M in the US in 2012; could double with under-reporting | [SAE 2015-01-9007](https://saemobilus.sae.org/articles/bleed-air-contamination-financial-related-costs-board-commercial-flights-2015-01-9007) | 2015 / 2026-12-20 | Peer-reviewed abstract; read; 2012 data |
| Z36. CUPE/GCAQE GCARS launched February 2026, about 100 reports, no response to filers; AFA-CWA reporting form; ATA Spec 126 includes a cabin air quality event form; no fume module found in Coruson, Q-Pulse, AQD, Comply365 or Intelex | [Aerospace Global News](https://aerospaceglobalnews.com/news/how-to-report-aircraft-cabin-fume-events/); [CUPE](https://cupe.ca/node/69334); [AFA-CWA form](https://afaeagle.com/system/files/2024-10/afa-cwa_fume_event_reporting_form.pdf); [Intelex](https://www.intelex.com/industries/aviation/) | 2023–2026 / 2026-12-20 | Snippets; vendor absence after one search |
| Z37. A320 family: 19,472 orders from "300+ customers", 12,321 deliveries (to October 2025); a secondary source lists 10,714 in service with more than 350 operators (April 2024) | [Airbus A320 Family Facts and Figures](https://www.airbus.com/sites/g/files/jlcbta136/files/2025-11/Airbus-A320-Family-Facts-and-Figures-November-2025.pdf); [Wikipedia operators list](https://en.wikipedia.org/wiki/List_of_Airbus_A320_family_operators) | 2025-11; 2024-04 / 2026-12-20 | Airbus PDF read; operator count is a snippet from a secondary source |
| Z38. No public per-aircraft price found for reliability or predictive-maintenance software; Skywise SFP+ has about 40 customers with about 1,500 aircraft | [Airbus, Keeping the fleet flying](https://aircraft.airbus.com/en/newsroom/news/2024-10-keeping-the-fleet-flying) | 2024-10 / 2026-12-20 | Snippet; absence finding |
| Z39. Airlines generally retain ownership of operational data; OEM predictive analysis is sold under maintenance contracts; lessors are entitled to maintenance records but may lack access during leases | [Computer Weekly](https://www.computerweekly.com/feature/Fly-by-data-how-service-models-drive-data-collaboration-in-aerospace); [Aviation Week, engine lessors](https://aviationweek.com/mro/aircraft-propulsion/data-dilemma-engine-lessors); [IATA principles](https://www.iata.org/contentassets/dc9952459208445ab801146f9e20194a/statement_of_principles_and_best_practices_regarding_aircraft_operational_data.pdf) | Undated / 2026-12-20 | Snippets; IATA document is a draft framework |
| Z40. 49 U.S.C. 44735 limits FAA public release of voluntarily submitted safety information (ASAP, FOQA, SMS); no civil-discovery privilege for airline-held records found | [49 U.S.C. 44735](https://www.law.cornell.edu/uscode/text/49/44735) | Current / 2026-12-20 | Snippet; my reading; not legal advice |
| Z41. No FAA civil penalty found against an airline for failing to file a fume SDR; no US state bill on cabin air found | [FAA enforcement reports](https://faa.gov/about/office_org/headquarters_offices/agc/practice_areas/enforcement/reports) | n.d. / 2026-12-20 | Absence after one search each |
| Z42. No start-up found that classifies fume events, in YC or elsewhere; Cabin Air Sensor Solutions opened a US$4.5M Series A in May 2023 for an organophosphate detector; nothing fume-specific found for AMOS, TRAX, Ramco, IFS, GE or Boeing | [YC aviation directory](https://www.ycombinator.com/companies/industry/aviation-and-space); [EIN Presswire](https://www.einpresswire.com/article/631750966/cabin-air-sensor-solutions-initiates-series-a-funding-round-of-4-5m) | 2023–2026 / 2026-12-20 | Snippets; absence finding |
| Z43. Boeing's stated reason for the 787 no-bleed design was efficiency, about 3% less fuel burn, not cabin air | [Airways](https://airwaysmag.com/new-post/the-boeing-787-bleedless-air-system); [FlightGlobal](https://flightglobal.com/787-special-electric-dream/69721.article) | 2007–2023 / 2026-12-20 | Snippets; Boeing AERO original seen only through copies |
| Z44. Estimates: US fume events about 700–1,100 a year; US cost about US$22–52M a year; A320 market ceiling about US$1.4–4.2M (US) and US$11–36M (worldwide) at an assumed US$1,000–3,000 per aircraft-year | [Working notes](../sources/2026-12-20-vet-cabin-fume-event-gate-notes/notes.md) | 2026-12-20 | **Estimates** built from Z16, Z35, Z37 and an assumed price; US departures and fleet size not sourced today |

## Implications

- **The lessons list grows by one.** Check whether the "unseen" item was actually seen and logged. Here the repeats were in the maintenance log and crews read them. The failure was that no one could find the cause.
- **Investigation boards show recurrence, not a classification gap.** The hunter's lens found real, repeated harm. But in every bulletin read, the board's fix was procedure, inspection or hardware, never better tagging of reports.
- **If cabin air stays of interest,** the opening is sensors, not text. It depends on a US rule after the National Academies study, which has no date.

## Open questions

- Would any A320 operator's counsel accept a per-event source and repeat verdict on file? This is untested.
- Does any of AVIATAR, Skywise, Veryon or Ascentia already tag smell or fume repeats in practice? Their releases are silent.
- What did the EU's 2026/1821 annexes change for smoke and fumes reporting on crewed aircraft?
- What do APU removals, crew sick leave and fume diversions cost per event today? The only figure found is from 2012.
- How many A320-family aircraft now carry an onboard air-quality sensor?
