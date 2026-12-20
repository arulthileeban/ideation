# Working notes: vetting the cabin fume-event gate

- **Date:** 2026-12-20
- **Report:** [Vetting report](../../reports/2026-12-20-vet-cabin-fume-event-gate.md)
- **Idea source:** pick #1 in the [round-3 investigation-findings hunt](../2026-12-20-decision-hunt-notes/round-3-investigation-findings.md)
- **Method:** desk research only. About 53 web searches and 26 pages or documents opened. No airline, vendor, union, insurer or regulator was contacted. Model accuracy was out of scope by instruction.
- **Reading mode:** where a page could be downloaded, the text was read directly (statute, eCFR, FAA InFOs, CAA notice, AAIB bulletins, FAA cabin-air page, Airbus fact sheet and poster). Other pages were read through a summarising fetch tool. Items seen only in a search tool's summary are marked "snippet" in the report.
- **Access limits:** ALPA's site served a bot challenge (not bypassed). ATSB, APFA, Business Wire and FAA (through the fetch tool) returned 403; the FAA PDFs were then downloaded directly. EUR-Lex returned an empty page, so the 2026 EU annex text was not read. Airbus FAST 52 returned 404. The WSJ article on Delta was read from a copy hosted on a third-party site; its provenance is not confirmed.

## Searches run (no personal information used)

1. FAA Reauthorization Act 2024 section 362 cabin air, implementation
2. 14 CFR 121.703 smoke fumes "noxious" text
3. CASA AC 91-34 smoke and fume events 2026
4. FAA section 326 bleed air study report to Congress, sensors feasibility
5. National Academies cabin air study DELS-BEST-25-01
6. Cabin Air Safety Act 2025–2026 status
7. EASA cabin air quality research, AVOIL, FACTS, rulemaking
8. UK CAA fume events guidance, MOR
9. Regulation 2015/1018 "smoke" "fumes" annex
10. Regulation (EU) 2026/1821 annexes
11. EASA cabin air 2026 rulemaking or SIB
12. SAE AIR4766/2, ARP4418, cabin air sensor standard
13. Delta APU replacement, fume events
14. Onboard cabin air sensors, airline trials 2025–2026
15. AI classification of fume events from maintenance logs; start-ups
16. IATA STEADES fume rates
17. Airbus Skywise smell or fume analytics
18. AVIATAR Technical Repetitives Examination
19. Airbus "Project Fresh"
20. Airbus loosened maintenance requirements, WSJ
21. Fume lawsuits: settlements and verdicts 2025–2026
22. AFA-CWA fume database and reporting app
23. ALPA November 2026 article; IATA rate
24. FAA standardized reporting system status; Pappas and Garamendi letter
25. WSJ: SDRs filed only when component-related
26. SAE AC-9M installed sensors
27. Cost per fume event: diversions, APU removals, sick leave
28. Pall cabin air filters, easyJet business case
29. Honeywell Forge APU, 131-9A seal upgrade
30. Veryon AIRE and Skywise reliability AI 2026
31. Skywise "Cabin Defect" and "Repetitive Defects" apps
32. AMOS, TRAX, Ramco, IFS: AI repetitive defects
33. Cabin air sensor start-ups 2025–2026
34. Collins Ascentia Repeaters, Republic Airways
35. Teledyne ACES certification and installs
36. Boeing AnalytX, Insight Accelerator, 737 fumes
37. Safety-reporting software fume modules (Coruson, Q-Pulse, AQD, Intelex)
38. CUPE GCARS reporting system
39. ATSB RA2025-00189 concern
40. ATSB AO-2023-026
41. A320-family operator counts
42. Reliability software price per aircraft
43. 49 U.S.C. 44735 and civil discovery
44. Fume lawsuits and maintenance records
45. Airbus smell-event troubleshooting decision tree
46. US state bills on cabin air
47. Insurers and lessors: fume exclusions, records
48. YC and other start-ups: cabin air or fume events
49. The 800-per-million figure and IATA
50. Boeing 787 no-bleed rationale
51. FAA Phase 2 bleed-air sensor report conclusions
52. FAA enforcement for failing to file fume SDRs
53. Engine health data ownership, airline vs OEM

## Pages and documents opened

### Rules

- **14 CFR 121.703 (eCFR API, version as of 2026-12-01; downloaded and read).**
  - (a)(5): "An aircraft component that causes accumulation or circulation of smoke, vapor, or toxic or noxious fumes in the crew compartment or passenger cabin during flight."
  - (c): report any other defect that "in its opinion" has endangered or may endanger safe operation.
  - (d): reports cover each 24-hour period from 0900 local and are due within the next 96 hours.
  - (e)(7): "Apparent cause" is a required field. (g): no withholding because information is incomplete. (h): supplements when new information arrives.
  - Reading (mine): the duty attaches to a component causing fumes in flight. Ground-only events and events with no component found are arguably outside it.
- **FAA cabin air quality page (dated 2025-09-04; downloaded and read).**
  - "While the FAA does not have a definition for a 'fume event,' airlines are required to file Service Difficulty Reports (SDRs) when smoke, vapor or noxious odors enter the cockpit or passenger cabin."
  - "The FAA investigates the causes and makes sure they're fixed before the aircraft returns to service."
  - Section 362 status: (a) "Completed the studies"; (b) "Issued INFO24013 to address this requirement"; (c) "Signed agreements with" NASEM.
  - FAA sits on SAE AC-9M, which is developing "Cabin Air Measurements for installed sensors to provide airline operators maintenance with information to improve troubleshooting procedures on reported fume events."
  - The page says the remaining two Section 326 reports were expected by end-2024.
- **Public Law 118-63, Section 362 (govinfo; downloaded and read).**
  - (a) Finish the 2018 Section 326 bleed-air study and the sensor feasibility report within 6 months.
  - (b) Within 180 days, a "standardized submission system for air carrier employees to voluntarily report fume or smoke events". Fields A–I include description, location, "source (if discernible)", phase, duration, medical attention.
  - (b)(5): FAA may not publish event-specific information; may give carriers their own data; "may not, without validation, assume that information submitted ... is accurate for the purposes of initiating rulemaking or taking an enforcement action"; may use it for SMS oversight.
  - (c) NASEM study to be arranged within 3 years; recommendations on detection, accuracy and reporting.
  - (d) Within 1 year after the study the FAA "may" propose rules on training, required actions after events needing medical attention, and onboard detectors.
  - (e) Defines a fume or smoke event as an "atypical noticeable or persistent presence of fumes or air contaminants in the cabin".
- **FAA InFO 24013 (2024-11-12; downloaded and read).** Implements 362(b) through the existing Service Difficulty Reporting System. Dropdowns capture items A, B and F; "Items C, D, E, G, H, and I will need to be entered in Item 4, Problem Description." So the federal fume record stays free text.
- **FAA InFO 21002 (2021-03-01; downloaded and read).** Section 326 (2018) educational materials; recommends crew and technician training and reporting procedures; "structured and reliable framework for data collection".
- **H.R. 10267, Cabin Air Safety Act of 2026 (govinfo; downloaded and read).** Introduced 2026-09-03 by Garamendi and Fitzpatrick; referred to Transportation and Infrastructure.
  - NPRM within 180 days for annual training, including "Odor, location, and phase of flight descriptors" to tell oil and hydraulic fumes apart from exhaust, fuel, de-icing fluid, electrical and ozone.
  - FAA must investigate when a report shows medical attention beyond first aid.
  - Carriers must install detectors in the air supply that identify the source and type of contamination, with flight-deck notification, within 180 days; MMEL inclusion.
  - No committee action found. Sponsors' press releases show versions in earlier Congresses (snippets).
- **NASEM DELS-BEST-25-01 (snippets).** In progress; two members resigned 2026-03-10, another effective 2026-07-23; open session on health impacts 2026-08-21; no report found.
- **Pappas-led letter, 2025-09-25 (snippet).** Urged the FAA to expedite the standardized reporting system. APFA (July 2026, snippet) backed a similar push. Page returned 403.
- **UK CAA SN-2025/008 (2025-06-02; PDF read).** "Following industry engagement", asks operators to have procedures for "smell/odour events that are not smoke/fumes events", with training on "recognition, differentiation and appropriate actions/checklists".
- **Regulation (EU) 2015/1018, UK retained version (legislation.gov.uk; read).**
  - Annex I 4(2): "Any burning, melting, smoke, fumes, arcing, overheating, fire or explosion."
  - Annex I 4(3): "Contaminated air in the cockpit or in the passenger compartment which has or could have endangered the aircraft, its occupants or any other person."
  - Annex II (16): "Identified burning, melting, smoke, arcing, overheating or fire occurrences."
  - EU Implementing Regulation 2026/1821 (adopted 2026-07-27) replaces Annexes I–III; the new crewed-aircraft wording was not read (EUR-Lex empty; snippets only).
- **CASA AC 91-34 v1.0, February 2026 (snippet).** Content moved from Cabin Safety Bulletin 13; includes recognition guidance and a sample smoke and fumes report (Appendix A).
- **EASA (snippets).** FACTS (2017–2020) and the 2017 studies found cabin air comparable to indoor air; the long-term-effects project ran to December 2024; no 2025–2026 rulemaking found. A secondary article says EASA closed an old cabin-air task without changing rules, and a comment-response document shows EASA disagreeing with mandatory monitoring.
- **SAE (snippets).** AIR4766/2 "Airborne Chemicals in Aircraft Cabins" (reaffirmed 2011); ARP4418B bleed-air sampling (2018); AIR6418 transient methods (2022); AIR6945 sensor design information (2021); AS6923 portable devices for maintenance troubleshooting (2021). No installed-sensor standard found.
- **US state bills.** None found in one search.
- **FAA enforcement.** No civil penalty found against an airline for failing to file a fume SDR (one search).
- **49 U.S.C. 44735 (snippets).** Limits FAA public release of voluntarily submitted safety information (ASAP, FOQA, SMS). No civil-discovery privilege for airline-held records was found.

### Rates and pattern data

- **MDPI Aerospace 12(5) 437, Anderson, 2025-05-14 (read).** Author is with AFA-CWA and discloses expert legal reports for injured crew.
  - FAA SDRs for 2018, 2019, 2022, 2023; 243,676 SDRs; 9,158 classified by airlines as smoke/fumes/fluid loss; 6,679 with actual smoke or fumes; 2,845 oil, bleed or hydraulic fume events (1,970 oil, 778 bleed, 97 hydraulic). Classified by hand.
  - A320 family about 20% of the US fleet and about 80% of fume events; B737 about 27% of fleet and 3%.
  - 143 A320-family aircraft had five or more fume SDRs; one had 48. No 737 had five.
  - Source: APU 33%, engines 11%, packs or ducts 4%, unclear 52%.
  - "Airline compliance with fume event reporting is uneven": 13% to 78% of internal events sent to the FAA at two airlines in 2024.
  - Narratives contain "spelling errors and slang", so keyword searches miss reports; some operators report only confirmed defects.
- **WSJ investigation (Online Journalism Awards entry; read).** Over one million SDRs; custom software; a statistical model trained on expert-classified reports, then an LLM check. 12 per million departures in 2014 to 108 in 2024 at the biggest US airlines. A320 rates more than seven times the 737 at the three largest mixed fleets. Repeat incidents rose after Airbus loosened maintenance requirements. Industry lobbied against sensors.
- **WSJ, "Delta Replaces Engine Units in Effort to Address Toxic-Fume Surge on Planes" (September 2025; read from a third-party copy).**
  - Delta is replacing APUs on more than 300 A320-family jets, about 90% done, program started 2022.
  - "not all fume events are flagged by the crew, and airlines have different standards when reporting to the FAA."
  - Airbus maintenance changes from 2017 "allowed airlines to regularly send aircraft back into service after a fume event had occurred."
  - 2019 Airbus–Honeywell good-practices guide (weekly APU inspections, 3-minute bleed delay) was optional.
  - 2019 Airbus internal email: "Don't officially give them the report because it identifies the airline and aircraft".
  - Airbus notified customers in November 2001 of oil fumes from a worn Honeywell APU load-compressor seal.
  - Project Fresh (2016–2021): 12% internal APU oil leaks; the rest ingested through the belly inlet (overfilled reservoirs, hydraulic fluid, de-icing fluid). Moving the inlet to the top would cut "smell" events by 85%, new aircraft only.
  - JetBlue suit filed 2025-09-03 by three former flight attendants against JetBlue, Airbus and Honeywell; one aircraft had diverted two days before a 2022 event.
  - American has upgraded Honeywell seals across its A320 fleet since April 2023.
- **Rate figures.** FAA cites a 2015 review: under 33 per million departures. A 2016–2019 SDRS analysis: 17.5–30.4 (snippet). WSJ: 108 in 2024. WSJ: about 800 per million in US internal industry data, about 22 a day; Jalopnik attributes this to IATA (secondary; WSJ copy does not name IATA).

### Investigations

- **AAIB 9/2020, G-EUYB (read).**
  - Operator had post-fume "Work Packages" of conditional inspections. G-EUYB completed them and returned to service; "four further events were reported up to the end of December 2019. In each case no faults could be found during the troubleshooting."
  - CAA MOR scheme: 674 smell, smoke or fumes reports in 12 months; 3,166 in five years. The operator reported 536 such events in 2019, 398 on A320s.
  - G-EUUK crew "had noted that another fume event had taken place on the previous afternoon ... and was recorded in the maintenance log".
  - The manufacturer was collating operator data on fume events.
- **AAIB 11/2022, G-EUUT (read).** No technical cause; "For all aircraft in the operator's fleets that have been examined post fumes events, a definitive technical cause has only been identified in approximately 5% of occurrences." Union campaigns tell crews to report every event.
- **AAIB 4/2021, G-EZDD (read, summary page).** Oil contamination of the air conditioning; serious incident.
- **Aviation Week, 2020-08-14 (read).** Airbus "Project Fresh" to centralise analysis; enhanced ECS filtration with retrofit; BA reported hundreds of fume or odour events in a year; no correlation with flight-data settings; no fume sample captured.
- **Swiss FOCA ASR24, 2025-08-18 (read).** About 19% traced to engines or APU; about 57% "no identifiable cause" or still under troubleshooting.
- **TAP and ANAC, Aerospace Global News, 2026-09-22 (read).** October 2024 to August 2026: no leak or malfunction in 75% of A320-family cases; APU oil 11%; de-icing 8%; A330 64% no finding. Portable analyser on 87 flights detected nothing. ANAC thinks LLMs could turn narratives into structured data; humans would analyse patterns. Reports are free text without dedicated fields; "very labour-intensive". Approval for in-service analyser expected end-2026.
- **ATSB RA2025-00189 (snippets; page 403).** A reporter's concern: edits to an operator's manual "suggest a shift toward more ambiguous definitions, increasing the threshold" to declare a fume event. Operator response: no evidence of two APU replacements in early 2024; one APU replacement in 2025; APU replacements for air-quality events are tracked fleet-wide.
- **ATSB AO-2023-026 (snippets).** QantasLink 717 crew incapacitation, June 2023; operator changed oxygen guidance and the maintenance program; safety issue closed.

### Litigation and money

- **Insurance Journal, 2026-03-20 and 2026-04-13 (read).** Harris v. Boeing, US$40M, filed late 2025, awaiting hearing. JetBlue flight attendant suit, February 2026, North Carolina, concealment. Lowey Dannenberg investigating JetBlue directors over non-disclosure. Myers (Oregon, 2020): JetBlue and AIG denied, judge found causation and added a 25% penalty for unreasonable denial. A Honigman lawyer compared possible coverage triggers to asbestos. Insurers will focus on what makers and airlines knew. Causation is "the key issue".
- **Ferrel v. Airbus (snippets).** Former American flight attendant, at least US$30M, January 2026; outlets differ on details. United flight attendant v. Airbus filed 2025-04-09, voluntarily dismissed 2025-07-03 (Shook Hardy summary).
- **Older outcomes.** Terry Williams v. Boeing settled, amount undisclosed (AVweb, 2011-10-07; read). A Seattle jury found Boeing not liable to 26 Alaska Airlines flight attendants (snippet; undated).
- **Morgan Lewis, 2026-01-12 (read).** Plaintiffs' firms recruiting; class actions may survive motions to dismiss; failure-to-warn theories; advice is about insurance notice; nothing on records.
- **Cost per event.** Kansas State (SAE, 2015; abstract read): about US$32,000–47,000 per incident; US$4.5–7M total in 2012; could double for under-reporting. No APU removal cost, sick-leave cost or diversion figure specific to fumes found.
- **Hardware spend found instead.** Delta APU replacements; American seal upgrades; easyJet Pall A-CAF retrofit (head of engineering: odour events lead to "expensive delays or air turn-backs"); Lufthansa Group A320 carbon filters; Honeywell seal upgrade marketed for "reduced possibility of in-cabin odor events" (snippets).

### Incumbents

- **Lufthansa Technik AVIATAR TRE (snippets).** First AI tool on AVIATAR, early 2025; co-created with TUI; "can analyze defects from all technical logbook write-ups"; recognises identical components and assigns ATA chapters. "20+ airlines" is from a LinkedIn post (unverified).
- **Collins Ascentia Repeaters (snippets).** Launched 2025-04-09 with Republic Airways (200+ E-Jets); NLP on freehand text and discrepancy codes, clusters repeaters; model built on log data from about 15 airlines.
- **Veryon next-generation Defect Analysis, 2026-09-09 (read via mirror).** Chronic Detection with "AIRE Adaptive Clustering" learning from engineers' approve, split and merge decisions; fault data; rogue-parts detection; chronic summaries; dataset from "roughly 30% of the world's fleet"; nearly 6,000 customers. No fume or cabin-air mention.
- **Airbus Skywise Store (snippets).** "Repetitive Defects" app; "Cabin Defects" app that "uses NLP to analyse logbook defects" for cabin issues.
- **Airbus D10X poster, October 2025 (read).** "What's that smell?": report location, indications, duration, intensity, smell type (electrical, oil/old socks, chemical, waste, fuel), symptoms.
- **Teledyne ACES (snippets).** FAA STC for 737 (March 2021) and A320 (July 2021); "implemented at four carriers" by 2022; detects hydraulic fluid, engine oil, de-icing fluid, fuel.
- **Honeywell Forge Connected Maintenance for APUs (snippet).** Downloads APU fault data to predict failures; vendor claims.
- **Safety-reporting tools.** No fume module found for Coruson, Q-Pulse, AQD, Comply365 or Intelex. Intelex is configurable. ATA Spec 126 includes a cabin air quality event reporting form (snippet).
- **Union tools.** CUPE's GCARS (GCAQE database) launched February 2026, about 100 reports, no response to filers. AFA-CWA reporting form (snippets).
- **Start-ups.** No fume-specific classifier found, in YC or elsewhere. Cabin Air Sensor Solutions opened a US$4.5M Series A in May 2023 for an organophosphate detector (snippet).
- **Not found:** AMOS, TRAX, Ramco, IFS, GE or Boeing products for fume events. Boeing analytics pages describe generic predictive maintenance.

### Market and inputs

- **Airbus A320 Family Facts and Figures, November 2025 (read).** 19,472 orders from "300+ customers"; 12,321 deliveries. A secondary page lists 10,714 in service with more than 350 operators as of April 2024 (snippet).
- **Price.** No public per-aircraft price for reliability or predictive-maintenance software. Skywise SFP+ has about 40 customers and 1,500 aircraft (snippet).
- **Data ownership (snippets).** Rolls-Royce: "Airlines provide us with data and they retain ownership." OEM predictive analysis is sold under maintenance contracts. IATA principles favour operator access.
- **787 no-bleed design (snippets).** Boeing's stated reason was fuel efficiency (about 3%), not cabin air.

## My arithmetic and estimates

- US fume SDRs: 2,845 over four years ≈ 710 a year (2018–2023 sample). At 108 per million and roughly 10M US airline departures a year, about 1,000 (estimate; departures not sourced today).
- US cost: 700–1,100 events × US$32,000–47,000 ≈ US$22–52M a year (estimate; 2012-era unit costs).
- US A320 fleet: about 20% of the US fleet (MDPI). On a 7,000-aircraft US Part 121 fleet (the hunter's unsourced figure) that is about 1,400 aircraft. At an assumed US$1,000–3,000 per aircraft-year: US$1.4–4.2M a year if every US A320 operator bought (estimate).
- Worldwide A320 family: about 11,000–12,000 in service (estimate from deliveries) × US$1,000–3,000 ≈ US$11–36M a year ceiling (estimate). The 737 adds little: 3% of US fume SDRs.

## Interpretation notes (mine)

- The three decisions split cleanly. Reportability is a written rule in the EU and UK and close to one in the US once an airline decides to file all odours. Source attribution has no ground truth for most events. Repeat linking is what four generic tools now sell.
- The repeats in the records were seen by crews and engineers; the aircraft went back into service because troubleshooting found nothing. That is a diagnosis and policy failure, like the MEL case.
- The 25-fold spread mixes populations: SDRs (filed after a component test) versus internal reports of every odour. It shows reporting choices, not necessarily a missing classifier.
- The record a gate would create (likely source, repeat on this APU) is the evidence plaintiffs are recruiting for. That cuts against the airline buyer and for unions and plaintiffs, who have no budget found beyond free forms and expert fees.
