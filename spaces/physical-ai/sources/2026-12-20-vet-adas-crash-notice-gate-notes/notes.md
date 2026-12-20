# Working notes: vetting the ADAS crash-notice gate

- **Date:** 2026-12-20
- **Report:** [Vetting report](../../reports/2026-12-20-vet-adas-crash-notice-gate.md)
- **Idea source:** pick 2 in the [round-2 imputed-knowledge hunt](../2026-12-20-decision-hunt-notes/round-2-imputed-knowledge.md)
- **Method:** desk research plus my own counts over NHTSA's public data files. About 40 web searches, about 25 page or file opens, and four local analyses. No buyer interviews, no vendor demos, no model run.
- **Access limits:**
  - Every nhtsa.gov page and PDF returned 403, including the order PDFs, the Cruise consent order and the SGO landing page.
  - static.nhtsa.gov, govinfo.gov, reginfo.gov and api.nhtsa.gov all worked.
  - federalregister.gov redirected to an unblock page.
  - The California DMV collision-report page returned 404.
  - The search budget ran out partway through, so EU ADS Regulation 2022/1426, UK AV Act incident duties, California SB 572, media-monitoring vendors and legal or claims systems were not checked.
  - Marks: "snippet" means only a search summary was seen. `[M]` means memory, not checked today.
- **Privacy:** no personal information was used in searches. Complaint IDs below are public NHTSA reference numbers. VINs and names are omitted.

## Searches run

1. NHTSA third amended SGO PDF, "any internal or external source"
2. SGO 2026 amendment, rulemaking, ADS, Level 2 (extended)
3. RIN 2127-AM63 proposed rule
4. NHTSA proposed rule to codify the SGO, NPRM 2026 (extended)
5. Cruise consent order, US$1.5M, October 2023 crash report
6. Tesla AQ25002, late SGO reports, data collection
7. AQ25002 closed or outcome, 2026
8. NHTSA civil penalty or consent order under the SGO, 2025–2026 (extended)
9. Standing General Order ADS crash-report search for archive CSV files
10. 49 CFR 579.4 notice and claim; early warning manufacturer counts
11. TREAD early warning software vendors (extended)
12. Axion Ray and NHTSA, early warning or TREAD
13. TREAD or early warning compliance software vendors (second phrasing)
14. Axion Ray automotive customers
15. Viaduct AI, automotive early warning, 2026
16. Automaker complaint-text classification for NHTSA reportability (extended)
17. Lymba and Honda, TREAD, NLP
18. Carmaker in-house ML for complaints or warranty, early warning
19. Honda US$70M early warning penalty
20. NHTSA early warning consent orders, 2022–2026
21. FCA US$70M early warning under-reporting
22. Volvo Group North America US$130M consent order
23. Hyundai and Kia 2020 consent orders, safety data analytics
24. Daimler Trucks North America 2020 consent order
25. "Robo Shepherd" autonomous vehicle
26. Software for SGO crash-report compliance (extended)
27. Automotive product-liability claims intake AI
28. Start-ups for NHTSA compliance, YC (extended)
29. Applied Intuition or Foretellix incident triage
30. Second amended SGO (April 2023) changes
31–32. AI Act Digital Omnibus dates; EU 2022/1426 occurrence reporting. **Not run: search budget exhausted.**

## Pages and files opened

### The order and its status

- **Federal Register 2026-10363 (2026-05-26), via govinfo HTML.** An information-collection notice to OMB, docket NHTSA-2026-0529, OMB 2127-0754, Form 1612. Read in full.
  - Quotes the third amended "notice" definition verbatim (see report D01). Quotes the "crash" definition: any physical impact that "results or allegedly results" in damage, injury or fatality.
  - Respondents: 110 on average; 106 currently named; about 114 before. 43 Level 2 and 67 ADS. About 4 new a year, all ADS. Some may be removed through closure or consolidation.
  - Burden: 9,574 responses; 19,208 hours; 2 hours a report (engineer 60 minutes; engineering manager, lawyer and IT manager 20 minutes each); US$126.29 an hour weighted; US$252.58 a report; US$2,425,778 a year.
  - Estimates: Level 2 at 3,704 five-day reports (86 per respondent); ADS at 2,810 five-day reports and 2,615 monthly.
  - Quote: "most of the reporting entities have more than five years of experience and established internal processes."
  - NHTSA "reviews other sources of information, including police reports, media reports, and consumer complaints, to ensure that reportable incidents are being reported."
  - It rejected moving the deadline to five business days (requested by the Alliance for Automotive Innovation).
  - It rejected "real-time, third-party verification gates or cryptographic audit ledgers" proposed by commenters including Robo Shepherd Inc. and The Box Commons.
  - Footnote 3: NHTSA plans to codify the order (RIN 2127-AM63).
  - Fourteen comments, four of them from one individual.
- **Federal Register 2026-04240 (2026-03-04).** The 60-day notice. Same respondent and burden figures (searched by keyword only).
- **Federal Register 2026-15483 (2026-07-31), AV Framework updates.**
  - Third amendment issued 2025-04-24, effective with the reporting period starting 2025-06-16.
  - June–December 2025: 517 ADS and 787 Level 2 alleged crashes reported.
  - From June 2025 to July 2026, engagement contributed to seven formal investigations and seven recalls.
  - "The majority of crashes reportable under prior versions of the SGO remain reportable."
  - NHTSA "is developing a proposed rule to codify."
- **reginfo.gov.**
  - Collection 2127-0754: ICR 202605-2127-005, "reinstatement without change", received 2026-06-02, concluded 2026-08-28, approved, **expires 2029-08-31**. The previous approval was 2023-03-06; the original was 2021-06-30. The page shows 31,319 hours in its abstract and 19,207 in its table.
  - Unified Agenda, Spring 2025: NPRM February 2026. Fall 2025: NPRM July 2026. Abstract: "largely codify"; may expand reportable incidents and require fleet-size and mileage reporting; no legal deadline.
- **Foley & Lardner (2026-12-08).**
  - The SGO remains in force, and no proposed rule has been published.
  - "NHTSA has not relied on consent orders in 2026."
  - Separate audit query AQ26002 (2026-09-03) concerns robotaxi self-certification.
  - Penalties: US$27,874 a day, up to about US$140M.
- **Law-firm summaries of earlier versions.**
  - Venable (June 2021): original order with 1-day reports for hospital, death, tow-away, airbag or vulnerable-road-user crashes for ADS and ADAS; 10-day follow-up; monthly reports for ADS.
  - Mayer Brown (April 2025): third amendment drops the 1-day and 10-day reports and sets 5 calendar days.
  - Legal 500 / Honigman (2025-09-19): "scheduled to expire in April 2026"; proposed rule promised for November 2025.
- **Sedgwick blog (2025-07-25).** Summarises the third amendment. Offers no SGO or early-warning detection service.
- **Not used:** vehicle-safety.org story (dated 2026-06-05). Its framing ("On June 16, It Stops") is a year off from the real effective date, and its byline looks synthetic. Treated as unreliable.

### Enforcement

- **Tesla AQ25002, opening resume (static.nhtsa.gov).**
  - Opened 2025-08-19, "Prompted By: SGO Review".
  - Population of about 2,600,000.
  - Problem: "Timeliness of incident reports".
  - About 125 report IDs listed.
  - Tesla attributed the timing to "an issue with Tesla's data collection", now fixed.
- **AQ25002 information request (dated 2025-10-10, due 2025-11-21).** Its requests ask for:
  - the date of first notice for each listed report;
  - an explanation of source categories such as "Internal Data Process Review", "Data Privacy Request", "E-mail request for data", "Employee Verbal Notification" and "NTSB";
  - Tesla's business process for identifying reportable incidents from August 2021 to date, by source;
  - IT outages affecting "database query engines or the flow of telematics information";
  - vehicle-module communication faults;
  - automated data mining that alerts staff;
  - (7a) the process when "consumer complaints or lawsuits raise allegations that are not corroborated by other Tesla data, such as telematics";
  - (7b) why a fatal crash in a 2025-09-08 news article was not reported;
  - (7c–d) the review of "older data", and any sources still not fully reviewed.
- **Tesla's response cover letter (2025-11-21).** Asks for confidential treatment of the whole submission. It says the submission reveals "the process by which Tesla identifies and investigates field incidents." No outcome was found.
- **Cruise (TechCrunch, 2024-09-30).**
  - The 1-day report and the 10-day report omitted the dragging; a third report a month later disclosed it.
  - NHTSA said Cruise "was aware of the Cruise vehicle's post-crash behavior".
  - Terms: US$1.5M penalty, a corrective action plan, reports every 90 days for two years, and an optional third year.
- **Early warning penalties (snippets).** Honda US$70M (2015); FCA US$70M (2015); Volvo Group NA US$130M (2023), including US$20M for safety data analytics; Hyundai US$140M and Kia US$70M (2020), including US$40M and US$16M performance obligations; Daimler Truck US$30M (December 2020), including US$5M of safety spending and a data analytics program, order expired 2023-12-28.
- **No 2024–2026 early warning or SGO consent order was found** apart from Cruise.

### TREAD early warning reporting and incumbents

- **49 CFR 579.4 (Cornell LII).**
  - Claim: a written request or demand for relief, including lawsuits, notices of litigation and subrogation requests.
  - Notice: a document "other than a media article" with no demand for relief.
  - Consumer complaint: any channel, but excluding claims and notices involving death or injury.
  - Field report: from an employee or representative, including dealers and fleet operators.
- **Collection 2127-0616 (Part 579).** 142,593 responses and 51,327 hours a year; expires 2028-04-30.
- **Honda patent US10839618 (Google Patents).**
  - Filed 2018-07-12, granted 2020-11-17, assigned to Honda.
  - Classifies consumer messages (email, forums, chatbot) into NHTSA categories.
  - Detects complaints and flags death, injury or property damage using lexicons.
  - Reports when a complaint, a reportable category and the vehicle identity are all present.
  - The inventors' prior employer was not confirmed.
- **Deloitte case study.** An unnamed large OEM under an NHTSA consent order. The safety data analytics infrastructure uses NLP to sort narratives into safety categories, adds alerting and case management, and finds issues about 18 months earlier.
- **Axion homepage.**
  - Ingests "error logs, warranty and call center to IoT, suppliers and software updates", plus "customer, service, field, and telematics data".
  - Names Harley-Davidson, Winnebago, Cummins, DENSO, Collins Aerospace, Medtronic, Boeing and Baxter.
  - No NHTSA, TREAD, EWR, recall, SGO or ADAS terms.
- **Viaduct (snippet).** OEM early-issue detection from manufacturing systems, telematics, diagnostics and claims. On SDVerse from 2026-02-25. Company claims more than 5 major makers (2023).
- **Applied Intuition (snippet).** Drive-log triage. **Foretellix (snippet):** scenario generation.
- **Start-up searches** returned only hobby projects on GitHub and Hugging Face that classify NHTSA complaints. None is a company.

### Expansion regimes

- **14 CFR 107.9 (Cornell LII).** The remote pilot reports within 10 calendar days after serious injury, loss of consciousness, or more than US$500 of non-drone property damage.
- **Orrick on the Digital Omnibus (July 2026).**
  - Annex III duties from 2027-12-02; Annex I from 2028-08-02.
  - The Machinery Regulation moves from Annex I Section A to Section B.
  - The AI Office takes serious-incident reports for systems under its exclusive jurisdiction.
- **Memory only `[M]`:**
  - California DMV OL 316 within 10 days for AV permit holders.
  - AI Act Art. 2(2) limits Section B products to listed articles.
  - Machinery Regulation applies from 2027-01-20.
  - EU ADS Regulation 2022/1426 and the UK AV Act incident duties: not checked.

## Data analyses

Files were downloaded into a session scratch folder, not the repo, and parsed with standard-library Python. Each report ID is counted once, at its latest version.

### A. SGO source fields, third amendment (June 2025 to November 2026)

- **Files:**
  - `SGO-2021-01_Incident_Reports_ADAS.csv` (3.1 MB);
  - `SGO-2021-01_Incident_Reports_ADS.csv` (3.5 MB);
  - `SGO-2021-01_Incident_Reports_OTHER.csv` (34 incidents, 4 entities);
  - all from `static.nhtsa.gov/odi/ffdd/sgo-2021-01/`.
- **Level 2.** 3,064 unique report IDs (5-day 2,877; latest version an update 183; monthly 4).
  - Incident years: 2025: 785; 2026: 2,250; older: 29.
  - Telematics on 2,779; complaint or claim on 113; other entity on 85; field report on 40; media on 38; testing on 23; internal review on 15; NHTSA complaint on 11 (all Tesla); law enforcement on 8.
  - Text-only (complaint or claim, media, field report, law enforcement, NHTSA complaint or state agency, without telematics): 183, of which Tesla 89 and others 94.

| Entity | Incidents | Telematics | Text-only | Main text source |
|---|---|---|---|---|
| Tesla | 2,739 | 2,565 | 89 | Media, complaint or claim, other entity |
| General Motors | 146 | 145 | 0 | — |
| Ford | 54 | 39 | 15 | Complaint or claim |
| Subaru | 20 | 0 | 20 | Complaint or claim (all 20) |
| BMW | 14 | 4 | 9 | Field report (8) |
| Kia | 14 | 0 | 14 | Complaint or claim (all 14) |
| Hyundai | 12 | 5 | 5 | Complaint or claim |
| Toyota | 10 | 2 | 8 | Complaint or claim (9) |
| Nissan | 8 | 4 | 4 | Complaint or claim |
| Mercedes-Benz | 8 | 5 | 2 | Testing, field report |
| comma.ai | 8 | 2 | 3 | Internal review, complaint |
| Honda | 7 | 0 | 5 | Complaint or claim |
| Rivian 5, FCA 4, Lucid 4, NVIDIA 3, Daimler Trucks 3, VinFast 1, Waymo 1, Wayve 1, VW 1, First Transit 1 | | | | |

- **ADS.** 1,948 unique incidents from 20 entities.
  - Waymo 1,608, Zoox 99, Avride 91, Tesla 66, May Mobility 23, Motional 16, Aurora 9, Nuro 9, others 27.
  - Telematics on 1,713; field report on 315; testing on 121; internal review on 17; complaint or claim on 10 (all Avride); law enforcement on 6; media on 1.
- **Entities filing any Level 2 or ADS report:** 39 distinct names.
- **Report counts by submission month** rose from about 60–130 a month in mid-2025 to about 270–330 in September–October 2026, driven by Tesla.
- **Annualised over 17.5 months:** Level 2 about 2,100 a year; ADS about 1,340 a year; non-Tesla text-only about 64 a year. All my arithmetic.

### B. SGO archive (June 2021 to June 2025)

- File: `Archive-2021-2025/SGO-2021-01_Incident_Reports_ADAS.csv` (4.1 MB).
- 2,690 unique Level 2 incidents. Telematics on 1,961; complaint or claim on 497 (18.5%); other on 212; media on 75.
- Honda 113 (109 from complaints); Subaru 51 (51); Toyota 31 (27); BMW 21 (18); Ford 31 (23); Kia 13 (12).
- The drop in Honda's complaint-sourced reports after June 2025 (113 in four years to 7 in 17.5 months) suggests the narrower Level 2 criteria removed most text-sourced reports. That is an inference; NHTSA did not state it.

### C. Data element definitions

`SGO-2021-01_Data_Element_Definitions.pdf`:

- Field 25, Complaint/Claim: a communication from a consumer or other individual, or a written request or demand for relief.
- Field 28, Field Report: a written communication from an employee or representative.
- Field 33, NHTSA VOQ: notice "from a posted Vehicle Owner's Questionnaire".
- Field 34, Other Entity: for example, operators.

### D. Public-complaint audit (VOQ against SGO)

- **File.** `static.nhtsa.gov/odi/ffdd/cmpl/COMPLAINTS_RECEIVED_2025-2026.zip`: 47 MB zipped, 211 MB as tab-delimited text, updated 2026-12-20. Field layout from `CMPL.txt` (last updated 2026-04-30).
- **Window.** Received from 2025-06-16 to 2026-11-30, to match the SGO data. 113,794 unique complaint numbers.
- **Pre-filter.** CRASH = Y; the narrative matches a strict Level 2 pattern; and either injured > 0, deaths > 0, or the narrative matches a severity pattern.
  - Level 2 pattern: lane keep, lane centring, lane tracing, lane assist, steering assist, autopilot, self-driving, hands-free, co-pilot, BlueCruise, Super Cruise, ProPILOT, Pilot Assist, Highway (Driving) Assist, Drive Pilot, Driving Assistant, Travel Assist, Traffic Jam Assist, autosteer, openpilot, full self.
  - Severity pattern: airbag deployment, pedestrian, cyclist, motorcycle, hospital, ambulance, emergency room, fatal, killed, died.
- **Pre-filter hits.** Tesla 110; GM 8; Honda 7; Ford 7; Toyota 7; Kia 5; Hyundai 5; VW 3; BMW 3; Subaru 3; Nissan 1; Mercedes 1; Mazda 1. Non-Tesla total: 51.
- **Manual reading of the 51 non-Tesla hits** (my judgment; SGO test = alleged Level 2 engagement within 30 seconds plus hospital transport, fatality, airbag deployment or a vulnerable-road-user strike):

| Group | Count | Complaint numbers and notes |
|---|---|---|
| Alleges Level 2 engaged **and** airbag deployment | 4 | 11768521 GMC Sierra EV 2025, NJ, Sept 2026, Super Cruise "became inoperable", driver dozed, airbags (**matched** SGO 540-16728, NJ, Sept 2026). 11774885 Subaru Ascent 2021, ID, Oct 2026, ACC engaged and lane centring enabled, airbags (**matched** SGO 1243-17559, ID, Oct 2026). 11725140 Acura MDX 2017, CA, Nov 2025, LKAS and AcuraWatch "activated", airbags except one curtain (**no match**). 11772797 Nissan Leaf 2026, MD, Sept 2026, ProPILOT engaged, front airbags, physical therapy, "The manufacturer was notified" (**no match**) |
| Alleges Level 2 engaged, severity unclear | 4 | 11743970 Chevrolet Bolt EUV 2023, VA, Super Cruise engaged, "minor injuries", no airbag mentioned. 11744403 Honda Odyssey 2025, NJ, lane keeping and adaptive cruise active, bruises. 11678633 Kia Sportage 2024, NY, lane and cruise assists on, rollover, five injured, Kia called, hospital not stated (no match). 11781214 Hyundai Santa Fe 2026, FL, SCC, LKA, LFA and HDA active, no injury field |
| Lane-keeping "intervened" (Level 1 or 2 unclear), severity met or likely | about 5 | 11753551 Kia K4 2025, NY, airbags, medical evaluation (no match). 11739895 Honda Civic 2025. 11719851 Toyota Tundra 2025. 11726018 Toyota Tacoma 2025, fatality, engagement not alleged. 11767471 Toyota RAV4 2023, spoliation hold |
| Mentions a feature but not engaged, or the wrong system | about 38 | For example: hands-free phone call; electric power-steering "assist"; BlueCruise "not equipped/being used"; lane-keep "turned off"; warning lights only |

- **Matching method.** Same make and model year in the SGO Level 2 file, then same model name and incident month, then state. A match can be missed if the maker recorded a different month or model text, or if the report was filed after the November 2026 data cut-off.
- **Caveats.**
  - Complaint narratives are unverified, and some are NHTSA paraphrases.
  - Whether a posted complaint counts as notice the maker "received" is arguable. Field 33 shows posted complaints are an accepted source, but only Tesla cited one since June 2025.
  - A maker may hold facts showing no engagement. The order still runs from allegations.

## Reasoning notes

- **Pain.** The duty, the clock and NHTSA's attention to text channels are all real (Tesla letter, request 7). But since June 2025 text reaches the SGO in about 3% of Level 2 reports outside Tesla's telematics flow. The only SGO money penalty is an omission case.
- **Buyer.** The buyers who depend on text are about 15–20 Level 2 carmakers: Subaru, Kia, Toyota, Honda, BMW, Hyundai, Nissan, part of Ford, VW, Mazda, Volvo Cars, Stellantis, Daimler Truck, Navistar and others. All already run early-warning screening of claims and notices.
- **Incumbent logic.** The SGO's extra judgment is "alleged Level 2 engaged". That needs the maker's feature taxonomy: which names are Level 1 and which Level 2 per model year. The early-warning team owns that. Media is the only channel the SGO adds beyond TREAD, and the press office already monitors media.
- **Scope.** The idea is consistent with the device-complaint gate call: text-only intake is outside D-003.
- **Lessons from earlier vettings that apply:** the payer already built it; inputs are telemetry for 9 in 10 reports; the buyer is too small; the decision is partly a rule.

## Open items

- AQ25002 outcome.
- Whether Honda and Nissan received the MDX and Leaf allegations, and whether reports were filed after the cut-off.
- Text volumes at a text-dependent carmaker.
- Media-monitoring and legal-system vendors.
- EU 2022/1426 and UK AV Act incident duties.
- The California DMV rule text.
- Any codification NPRM published after 2026-12-08.
