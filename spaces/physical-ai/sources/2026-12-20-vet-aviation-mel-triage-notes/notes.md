# Working notes: vetting aviation MEL deferred-defect triage (2026-12-20)

Researcher notes for [the vetting report](../../reports/2026-12-20-vet-aviation-mel-triage.md). All pages read or searched 2026-12-20. "Snippet" means seen only in a search-result summary, not opened. "Fetched" means the page was opened through a summarising fetch tool, so quotes are short and wording may be paraphrased. "Downloaded" means the file was fetched directly and read as text. No personal information was used in searches. The idea is Opportunity 15 in the [Gemini output](../../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md).

## Queries run (24)

1. AI defect to MEL item matching electronic techlog "MEL" suggestion pilot write-up AI assistant airline maintenance software 2026
2. Veryon Defect Analysis AI "MEL" OR "Guided Troubleshooting" logbook write-up natural language recurring defects
3. FAA proposes civil penalty airline operated aircraft improperly deferred MEL "minimum equipment list" flights not airworthy
4. aviation maintenance logbook text classification ATA chapter BERT accuracy "MaintNet" OR "aviation maintenance" records NLP LLM MEL
5. Airbus "MEL" eTechLog OR "eLogbook" "Skywise" OR "Flysmart" defect MEL item proposed automatically fault message dispatch
6. FAA Order 8900.1 Volume 4 Chapter 4 MEL "repair interval" category A B C D "continuing authorization" extension
7. AC 120-78B electronic signatures recordkeeping manuals acceptance "electronic" logbook OpSpec A025
8. ASRS "MEL" incorrectly deferred "wrong MEL" maintenance controller report improper deferral contributing factors study
9. electronic technical logbook pilot selects fault "proposes" OR "suggests" MEL item ULTRAMAIN ELB OR Conduce eTechLog8 OR AVIATAR Technical Logbook
10. AMOS "Swiss-AS" AI 2026 "defect" OR "MEL" assistant natural language
11. startup AI "MEL" deferral aircraft maintenance control copilot LLM "minimum equipment list" lookup assistant airline 2026 funding
12. Boeing 787 OR 777 Maintenance Performance Toolbox OR Airplane Health Management EICAS message linked Dispatch Deviation Guide MEL item
13. Zymbly aviation AI maintenance startup founders funding customers
14. TRAX OR Ramco OR "IFS" aviation maintenance 2026 AI agent "MEL" deferral defect recommendation "copilot"
15. Veryon AIRE OR "CAMP Systems" AI 2026 "MEL" deferral business aviation tracking "discrepancy" AI assistant Part 135
16. EASA ORO.MLR.105 rectification interval extension operator procedure notify competent authority
17. MEL deferral share of technical delays OR cancellations airline statistics "MEL" items per aircraft
18. Comply365 OR "Web Manuals" OR Vistair OR "Yonder" MEL AI assistant search pilots natural language 2026
19. large language model "minimum equipment list" dispatch decision retrieval-augmented accuracy paper
20. number of Part 135 operators by fleet size FAA certificate holders aircraft count
21. electronic tech log works offline sync when connectivity returns iPad eTechLog
22. Boeing Microsoft Dataliner "TechOps AI Agent" what it does
23. FAA "Roadmap for Artificial Intelligence Safety Assurance" maintenance decision support OR EASA "AI Concept Paper" Level 1 Part-145
24. "MEL" deferrals "per aircraft" average open deferred items regional airline; AIXI "ATA AutoCoder" OR "Prescriptive Maintenance" airlines customers

## Raw findings

### Incumbents and start-ups

- **Zymbly at JetBlue (the direct hit).** Fetched: [Aviation Week, 2026-12-14](https://aviationweek.com/mro/emerging-technologies/jetblue-tech-ops-deploys-startup-tool-mro-plans-use-case-expansion). JetBlue Technical Operations deployed Zymbly on 2026-12-10 after a May–June pilot. Flow: technician logs a discrepancy by photo of the log page, voice or typing on an iPad; the tool checks whether it can be deferred, identifies the MEL reference number, pulls the O and M procedures, prepopulates the MEL form and sends it to the maintenance controller for that tail; the controller takes a control number from Trax and submits; dispatcher concurs where needed (anti-ice example). "there's a human in the loop all the time." No numbers on time saved, accuracy or deferral counts. Reason given: technicians were on hold with maintenance control to defer an MEL, contributing to delays. Rollout: JFK and maintenance control first, the rest over six weeks. Zymbly says 75–80% of operations overlap across customers; the rest is customised. Expansion to fault diagnosis planned for 2027.
- **Zymbly company.** Fetched: [YC page](https://www.ycombinator.com/companies/zymbly). W26, London; three founders; "voice-first agents surface answers across manuals, local procedures and historical defects"; hiring a forward-deployed engineer; design partner "a major global airline". Deployment mode and models not stated. Fetched: [Aviation Week, 2025-12-18](https://aviationweek.com/mro/emerging-technologies/zymbly-ai-tool-enable-aviation-maintenance-workforce-productivity): sits on top of the operator's ERP; "natural friction" so technicians own the action; customer data not used to train. Snippet: founders are ex Oliver Wyman aviation, one with about 25 years at Airbus and Virgin Atlantic. Funding amount not found.
- **AIXI at Southwest.** Fetched: [Aircraft IT MRO Issue 66, Q4 2025](https://www.aircraftit.com/articles/case-study-southwest-airlines-realizes-the-power-of-historic-data-and-digital-maintenance). ATA AutoCoder in production since 2022, classifies 100% of defects and non-routines, "an accuracy rate of 95% and above" (company/customer claim), saved about three full-time staff on day one. Southwest's internal AI attempt "was unable to achieve the desired accuracies". The ideal tool described would give AMM references, tooling and "the MEL code": a goal, not stated as shipped. Fetched: [AIXI vendor page](https://www.aircraftit.com/vendors/aixi): lists "MEL procedure recommendations", "What MEL procedure correlates?", and says the tool can "influence go/no-go decisions based on ATA codes". Snippet: [Aviation Week](https://aviationweek.com/mro/emerging-technologies/southwest-embraces-ai-improved-maintenance-operations): about 800 aircraft, six years of history coded; AIXI partners with AireXpert.
- **Swiss-AS AMOS.** Snippet: [Aircraft IT webinar, March 2025](https://www.aircraftit.com/webinars/amos-latest-tech-developments-with-ai-interactive-assistant-and-digital-ecosystem-plus-new-line-maintenance-planning-app-demo-webinar). "Amy" assistant; will also retrieve information from documents such as the MEL if managed in AMOS. Planned; shipping not confirmed.
- **Veryon.** Fetched: [press release, 2026-05-04](https://veryon.com/press-media/new-ai-agents-in-veryon-tracking-drive-faster-smarter-aviation-maintenance). Four agents in Veryon Tracking (work order, maintenance, logbook, knowledge base); no MEL, deferral or discrepancy wording. Company-wide: "over 5,500 customers". Snippets: Defect Analysis reads pilot and mechanic text to group repeat defects; marketing says fewer repeat MEL items.
- **Oxmaint.** Fetched: [MEL expiry guide, 2026-07-27](https://oxmaint.com/industries/aviation-management/mel-deferred-defect-expiry-tracking-cmms-guide-2026). "$1.2M" appears as "Average annual cost of AOG events linked to expired MEL deferrals across a 40-aircraft fleet" and, in the FAQ, as "roughly $1.2M in recovered schedule reliability per year". "Roughly 6 in 10 MEL-related groundings trace back to paperwork that expired". No source for either; only an unnamed DOM testimonial. Does not say how the MEL item is selected. Snippet: another Oxmaint page says it "loads the approved MEL per fleet, enforces exact-entry selection".
- **Others.** Snippet: Conduce eTechLog8 lists "MEL Integration"; TrustFlight has an "MEL Manager"; Bytron puts MEL status in the pilot briefing. Snippet: Overwatch AI (US$1.5M pre-seed, United Airlines Ventures) puts manuals and MELs behind a natural-language interface for ops crews. Snippet: Boeing Dataliner includes a "TechOps AI Agent"; functions not found. Nothing found for TRAX, Ramco, IFS, CAMP, Traxxall, Ultramain or Collins on AI MEL matching (not found is not proof of absence).
- **Airbus.** Snippet: ICAO-hosted Airbus presentation ([P16 MMEL/MEL](https://www.icao.int/sites/default/files/WACAF/MeetingDocs/2025/Seminar%20on%20Aircraft/P16-MMEL-MEL-How-to-Use-the-MEL.pdf)): on A320/A330, warning and caution messages are used to enter the MEL. Snippet: Safety First "A recall on the correct use of the MEL": identification of the failure is usually based on the ECAM alert's title. Article body could not be opened (404 on AMP, empty body on main page). Snippet: Skywise uses NLP on logbook defects for probable cause.

### Research on tech-log text

- Fetched: [Dela Peña et al., Transactions on Aerospace Research, 2026-06-17](https://reference-global.com/article/10.2478/tar-2026-0009?tab=article). 4,430 FAA SDRS reports, 97 operators, 306 JASC classes. TF-IDF + linear SVM: top-1 0.509, top-3 0.683, macro-F1 0.239. Conformal sets at 90% target average about 40.9 labels; with a 10-label cap, 73.5% abstain and error among accepted is 23.6%. MEL/CDL flag is an optional schema field; the system "does not replace MEL/CDL constraints". Weak baseline, public multi-operator data.
- Snippet: ACL 2021 maintenance-logbook paper: aviation set has 39 unbalanced classes; class imbalance is the main obstacle. Snippet: LogSyn (arXiv 2511.18727): 6,169 general-aviation entries. No paper found that tests defect-to-MEL-item matching.

### The rule

- Fetched (LII, 125-character quote cap): [14 CFR 121.628](https://www.law.cornell.edu/cfr/text/14/121.628) and [135.179](https://www.law.cornell.edu/cfr/text/14/135.179). Take-off with inoperable equipment only with an approved MEL, ops-spec authorisation, crew access to the MEL, records of inoperable items available to the pilot, and operation under MEL conditions. Items essential for safe operation, AD-required items and items required for specific operations cannot be on the MEL. eCFR itself blocked the fetch tool.
- Downloaded and read: [AC 120-125, 2023-11-01](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_120-125.pdf).
  - 3.3: repair categories A–D set maximum intervals; B is 3 calendar days excluding day of discovery.
  - 3.9: "(M)" and "(O)" symbols mark required procedures; they may be printed in the MEL or referenced from it.
  - 5.2: management program needs tracking of deferral dates, supervisory review, duties "by job title", and "Procedures for controlling an extension".
  - 5.3: D095 lets the operator approve "a single, one-time extension" for "category B and C items only"; "not authorized ... for repair category A or D items"; notify Flight Standards "within 24 hours".
  - 5.4: further extensions "can only be obtained by submitting a request to the responsible Flight Standards office"; extension may not exceed the original interval.
  - 6.2.1: operator, PIC and dispatcher "are all responsible for ensuring the aircraft is dispatched/released and operated in an airworthy condition". 6.2.3: may be done "through a maintenance control organization".
  - 6.3.2.3: "Only qualified maintenance personnel may perform troubleshooting or fault diagnosis necessary to determine suitable MEL relief, unless otherwise approved."
  - No text on software or automated suggestion tools.
- Snippet: AC 120-78B issued 2024-12-11, cancels 120-78A; covers electronic signatures, recordkeeping and manuals; authorised through OpSpec A025. FAA PDF returned an error page; text not read. No FAA text found that approves or forbids a suggestion tool.
- Snippet (UK CAA copy of the EU rule): ORO.MLR.105(f) one-time rectification interval extension for categories B, C, D under an authority-approved procedure; no longer than the original interval; AMC says notify within one month. Page needed a login when fetched.
- Snippet: FAA AI safety assurance roadmap (July 2024) is a non-binding technical document; EASA AI concept paper Issue 2 (March 2024) covers Level 1 assistance; no Part-145- or operator-specific AI guidance found.

### Pain

- Fetched: [OH&S, 2008-08-15](https://ohsonline.com/articles/2008/08/faa-seeks-71-m-in-penalties-against-american-airlines.aspx). American Airlines, two MD-83s, December 2007. Aircraft 1: autopilot deferral improper; after a later autopilot disconnect technicians did not check the actual fault and deferred under an improper MEL item; fault was a radio altimeter; 36 flights. Aircraft 2: correct diagnosis, wrong MEL item, 4 flights. 58 flights in total. Proposed US$4.1M and US$325K.
- Snippets: AirTran 2011, US$250K, misuse of MEL on a 737 for four flights; Centurion 2013, US$66K, MD-11, at least 12 flights without following MEL procedures.
- Downloaded: [FAA press release, 2026-07-22](https://www.faa.gov/newsroom/faa-proposes-263750-fine-against-southern-airways-express-alleged-operations-unairworthy). Southern Airways Express, US$263,750 proposed; 29 commercial flights in April 2025 in a Cessna Caravan "with a malfunctioning autopilot in violation of its Operations Specifications". MEL not mentioned.
- Fetched: [ASRS CALLBACK 488, September 2020](https://asrs.arc.nasa.gov/publications/callback/cb_488.html). "Mistakes are common, and compliance can be difficult." Four narratives: unclear MEL wording read differently by maintenance, maintenance control and dispatch; an interphone MEL that did not cover the actual loss; procedure steps done in the wrong aircraft state; a door MEL not communicated to ramp staff. No counts.
- Snippet: FAA MEDA results form lists "Incorrectly deferred/controlled defect" and "MEL interpretation/application/removal" as categories.
- Fetched: [NBAA News Hour, 2020-10-16](https://nbaa.org/aircraft-operations/maintenance/nbaa-news-hour-explores-common-gotchas-with-mels-and-deferred-maintenance/). Business-aviation "gotchas" are rule misunderstandings (NEF "does not mean 'never, ever fix'"), grounding when the flight manual did not require the part, and OEM MMEL interpretations "in error".
- Snippet: BCG 2025 says open MEL deferrals are higher across many carriers. No public figure found for deferrals per aircraft, for wrong-item rate, or for MEL-related AOG cost. Pilot-forum anecdote: zero to one open item per aircraft is normal.
- Not re-checked: the IATA AOG hourly range via obc-one.

### Buyer

- Fetched: [Private Jet Card Comparisons, 2026-02-21](https://privatejetcardcomparisons.com/2026/02/21/faa-part-135-private-jet-charter-list-contains-many-mistakes/). FAA list has "around 1,800 certificated operators and more than 11,000 aircraft"; a Private Aviation Safety Alliance analysis (July 2025) found "87% of Part 135 operators had fewer than 10 aircraft"; 39% have one. The FAA list has known errors.
- Arithmetic (mine): 13% of about 1,800 is about 230 Part 135 certificates with 10 or more aircraft.
- No pricing found for any MEL-specific product. No purchase of an AI MEL tool by a 10–100 aircraft operator found.

### Offline

- 121.628 already requires crew access to the MEL before flight (LII fetch). Snippet: NGFT eTechLog App Store listing mentions an offline mode. JetBlue's flow needs the maintenance controller and a control number from Trax, so it needs a link.
- No source found that says line stations lack connectivity, and none that says a regulator wants pinned model weights.

## Estimates and assumptions (mine)

- Label volume: no public rate. If an aircraft generates 20–100 deferrals a year (assumption), a 10-aircraft charter fleet has 200–1,000 a year spread over hundreds of MEL items, and a 60-aircraft regional has 1,200–6,000. Gemini's own kill test needs 1,000 past defects from one carrier.
- MEL size versus Kev's context: an airline MEL runs to hundreds of pages (general knowledge, not sourced today). Kev-4B is unvalidated past 8,192 tokens (Gemini output, not re-checked). So a retrieval step must pick the excerpt first, and that step is the match.

## Could not verify

- eCFR text directly (blocked); AC 120-78B text; EASA rule text directly; Airbus Safety First article body; Aviation Week "Airlines mull AI's limits" (paywalled); what TRAX, CAMP, Ultramain and Boeing's agent do on MEL matching; Kev model facts.
