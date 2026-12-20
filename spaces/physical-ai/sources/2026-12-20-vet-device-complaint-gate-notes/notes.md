# Working notes: vetting the device service-record-to-complaint gate

- **Date:** 2026-12-20
- **Report:** [Vetting report](../../reports/2026-12-20-vet-device-complaint-gate.md)
- **Method:** desk research only. About 30 web searches and 25 page opens. No buyer interviews, no vendor demos, no model run.
- **Access limits:** eCFR, ComplianceQuest's site and the TCS blog refused automated fetches. ISO 13485:2016 is paywalled. Where a page could not be opened the source is marked "snippet".

## Searches run (no personal information used)

1. QMSR 820.35 control of records, complaint and servicing records, ISO 13485 7.5.4 and 8.2.2
2. FY2025 inspectional observations for devices: 820.198, 803.17 counts
3. FDA warning letters: service records not evaluated as complaints, 820.200(c)
4. AI complaint intake classification and MDR reportability: Veeva, MasterControl, TrackWise
5. Start-ups 2025–2026: AI device complaint handling, funding
6. Smarteeva AI complaint determination
7. ComplianceQuest AI triage, Service Cloud case to complaint
8. Veeva AI agents, complaint intake agent, Product Surveillance
9. Warning letters 2023–2026 with "service reports" and "complaint" (extended search)
10. ISO 13485 7.5.4 text, "handled as a complaint"
11. Veeva demo "AI-Enabled Complaint Intake, Triage, and Disposition"
12. Service records to potential complaints: ServiceMax, Salesforce Life Sciences Cloud, Agentforce
13. MasterControl, Greenlight Guru, ETQ, Qualio, Arena AI complaint triage
14. Y Combinator start-ups for device complaints or MDR reporting
15. Flinn complaint handling; Ketryx complaint intake
16. QMSR preamble on 820.200 (search returned unrelated mortgage rules; the rule text was then downloaded directly)
17. Complaint-handling cost per complaint, FTEs, volumes, outsourcing
18. MAUDE annual report volume; registered establishments
19. Consent decrees and criminal pleas tied to MDR failures
20. Third-party servicing: FDA 2018 report, ISOs
21. 3Analytics complaint classification
22. ServiceMax / Life Sciences Cloud complaint flag on work orders

## Pages opened and what they said

### Rule

- **21 CFR 820.35 (QMSR), via Cornell LII and the Federal Register final rule text (2024-02-02).**
  - (a) Complaint records: adds to ISO 13485 clause 8.2.2. Records of review, evaluation and investigation. Seven minimum fields for complaints reportable under part 803 and for investigated complaints.
  - (b) "Records of servicing activities. In adhering to Clause 7.5.4 in ISO 13485, Servicing Activities, the manufacturer must record the following information, at a minimum": device name, UDI/UPC, date of service, who serviced, service performed, test and inspection data.
  - The explicit old sentence that a service report representing a part 803 event is automatically a complaint is **not** in 820.35.
- **Federal Register final rule, comment response on scope.** FDA "declines to incorporate third-party servicers and refurbishers into this rulemaking".
- **ISO 13485:2016 clause 7.5.4.** Not opened (paywalled). Reviewer's recollection of the clause: the organisation must analyse servicing records, carried out by itself or its supplier, to determine whether the information is to be handled as a complaint. Secondary support: Advisera (snippet) says "Servicing records must be assessed. If records identify any servicing issue as a complaint, then the whole complaint management process has to be initiated."
- **Old 820.200(c).** Quoted by FDA in the Uscom letter: procedure "does not ensure that service reports that represent an event which must be reported to FDA are automatically considered as a complaint". FDA's inspection guide (snippet): "every service report is not necessarily a complaint"; "Remember when reviewing service records to also check for MDR reportable events."
- **21 CFR 803.** Not opened today (eCFR blocked). Sections as cited in the warning letters: 803.50 (30-day manufacturer reports), 803.17 (written MDR procedures), 803.3 (definitions, including "become aware"), 803.52, 803.12.

### Enforcement

- **Covington annual summary (2026-02-19), PDF read in full for the summary section.** 59 device warning letters in 2025, up from 45 in 2024. QSR alleged in 38, MDR in 23. Within QSR: design controls 26, CAPA 26, complaint files 25. CAPA, design controls and complaint files are the three most cited "for at least the last two years". One Q4 letter cited failure to review complaints received on e-commerce sites.
- **RAPS (FDLI conference, 2026-05-06).** Keisha Thomas, CDRH: "just north of 100" QMSR inspections from February to mid-April 2026. Top observations: risk management first, outsourcing and purchasing second, complaint handling third.
- **Greenlight Guru blog (updated 2026-12-18).** 10,181 device 483 citations in FY2021–FY2025. The "post-market loop" (complaints, CAPA, MDR, corrections and removals, nonconforming product) is 3,697, about 36%, and 35–39% each year. Vendor analysis of FDA data.
- **FY2025 483 counts for 820.198 (secondary, conflicting).** GMP Insiders: 820.198(a) 211 observations (7.9%), 803.17 63 (2.4%). Pure Global: 243 for 820.198(a), or 286 for complaint handling in another table. FDA's own spreadsheet was not opened. The two FDA files downloaded (media 197380 and 191408) were unrelated documents.
- **Hogan Lovells (2025-09-18).** Device QSR warning letters 19 by 2025-09-04 against 12 a year earlier. Complaint handling listed as a top focus, no counts.
- **Uscom Kft warning letter (2025-07-30), opened.** Three service reports for repaired SpiroThor devices "were not processed as complaints"; one service report covering five returned devices not documented as a complaint; no complaint record for 19 returned devices; FDA says these were reportable under part 803. Threat: "seizure, injunction, and civil money penalties".
- **Avertix Medical warning letter (2025-09-03), opened.** "issues" and "nonconforming product reports" "were not evaluated for MDR reportability and were not reviewed to determine if an investigation is necessary, since they were not considered complaints". 11 issues and 6 of 11 NCMRs met the complaint definition.
- **3B Medical warning letter (2026-05-20), opened.** "Thirteen (13) out of fifteen (15) inquiries reviewed met the definition of a complaint." 7 of 11 complaint records cancelled though they met the definition. "No medical device report (MDR) was filed" for three complaints. Inspection was under the old rule, so the letter cites 820.198, not ISO 13485 8.2.2.
- **Olympus Medical Systems warning letter (2026-10-07), opened.** Event log retrieved by the field service engineer after a death "was not reviewed as part of the investigation". Two MDRs filed four and eight months late. Over 1,900 Thunderbeat complaints, 1,583 reportable. Threat: refusal of admission. No finding that service records hid unreported complaints.
- **Consequences (search snippets, not opened).** Philips Respironics consent decree (2024) after the sleep-device recall; ProPublica reported thousands of foam complaints held for years. Magellan Diagnostics criminal plea (2024): US$21.8M fine, US$10.9M forfeiture, US$9.3M victim compensation; the misdemeanour information alleged failure to file a timely MDR (Ropes & Gray alert). Meridian Bioscience 2025 letter: FDA asked for annual expert-audit certifications signed off by the CEO (Covington, opened).

### Incumbents

- **ComplianceQuest (Quality Digest deck, 2024-07-31; PDF text extracted).** "Intelligent triage to automate Cases to Complaints"; "Intelligent triage helps agent decide if case becomes a complaint"; "Automated determination of health authority reportability"; "Automatic recommendation of Complaint reportability"; "Agent determines reportability of incident to FDA/EU". Built on Salesforce, integrated with Service Cloud. Company site returned 403; search snippet of the site: "convert cases info logged in Salesforce Service Cloud to complaints without manual intervention".
- **Honeywell TrackWise AI (product page, opened).** "AI-Assisted complaint triage": "Automatically categorize incoming complaints and prioritize cases based on potential risk, severity, and reportability." Service records and CRM sources not mentioned.
- **Tata Elxsi ComplaintIQ (product page, opened; © 2026).** "Real-time classification of complaints based on severity, risk signals, and clinical context"; "Automated MDR flagging"; field-service capture; "integrates seamlessly with systems like Salesforce, ServiceNow, TrackWise, and Veeva Vault". Claims 80% less manual effort. No named customers. Called a platform.
- **Tech Mahindra with 3Analytics (Unite.AI, announced 2026-12-10, opened).** Agents "separate complaints from other reports", validate and classify, extract IMDRF codes; the system "applies standard operating procedures to decisions about whether complaints must be reported". Sold on AWS Marketplace as professional services. No customer results.
- **3Analytics with AssurX (AssurX blog, 2024-12-18, snippet).** AI IMDRF coding of device complaints, pre-trained on MAUDE.
- **Veeva Product Surveillance features brief (2026-01, PDF text extracted).** "Global Reportability Decision Tree"; automated eMDR submission; "AI agents" mentioned in a benefits line. No complaint-or-not classifier described. Veeva demo centre lists "AI-Enabled Complaint Intake, Triage, and Disposition" (title only; snippet). A second demo page says custom agents "could help identify, prioritize, and resolve serious product quality complaints".
- **IQVIA white paper (2026, PDF text extracted).** AI "can parse free text narratives from call-center interactions, emails, social media, and technical service reports and automatically map them to standardized complaint categories". Written as capability, not as a shipped SmartSolve feature. SmartSolve fact sheet (snippet): AI prioritises incoming complaints; pre-configured reportability trees. Pilgrim Quality Solutions is the origin of SmartSolve (reviewer knowledge).
- **Smarteeva (press release copy, 2025-03-14, opened).** SmarteevaAI on Salesforce: "Fine-Tuned Large Language Model (LLMs) and Retrieval-Augmented Generation (RAG)"; Smart Extraction, Similar Records; populates complaints and MDRs. Complaint determination and service records not mentioned.
- **MakerChecker (article 2026-06-13, opened).** Open-source control layer for agents. Device complaint triage pilot: intake, deduplication, triage, routing; "append-only, hash-chained ledger"; "reportability and closure stay named human gates".
- **Flinn (snippets).** Vienna; modules include "AI-Driven Complaint Data Handling"; US$20M Series A reported 2026-02. **Ketryx (snippet):** US$39M Series B 2025-09; Citeline says it automates "complaint intake". Neither product page opened.
- **Oracle Siebel AECM (docs snippet).** "Identify whether service request is potential adverse event or complaint": the long-standing manual flag on a service request.
- **Not found after one search each:** MasterControl, Greenlight Guru (its "Compliance Guru" is in closed beta for ISO 13485 reviews), ETQ, Qualio, Arena, ArisGlobal, Oracle Argus for devices, Complion, any Y Combinator company. Absence after one search is not proof.
- **USDM case study (published 2024-02-08, opened).** Unnamed global patient-monitoring maker. Backlog of "complaints and service records that needed review for potential reportable events" after an acquisition and a regulatory audit. Model mirrors the manual decision tree in three tiers: potential complaint or not, patient impact, reportability by severity and region. Unprocessable records go to regional centres. Data from "legacy systems, service management sources, and third-party partners"; output into TrackWise complaint modules. Manual resources cut 75%. Custom build, not a product.
- **MDIC Medtronic case study (page dated 2026-02-10, opened).** Pilot from September 2023 with FDA. "Generative Artificial Intelligence (AI) technology coupled with rule-based automation" for "data entry, summarization, and process recommendations". The page does not say the tool makes the complaint or reportability call.

### Buyer, volume, cost

- **FDA MDR data page (snippet).** Over two million reports a year.
- **BMJ 2025 study (snippet via RAPS/EurekAlert).** About 4.4 million initial reports from 3,028 manufacturers, September 2019 to December 2022.
- **Wipro case study (snippet).** 40% lower complaint-handling operations cost for a large class III maker after consolidating into offshore centres. Tata Elxsi claims a similar 40% (snippet).
- **BCG 2023 (opened).** Efficiency gains of 15–30% in complaint record processing from automation; algorithms improved cause-code accuracy by 33%; data in "ten or more disparate legacy systems" at most of the top 16 firms. No volumes or costs.
- **Not found:** cost per complaint, complaint-handling headcount, service-record volumes, budget lines.

### Inputs

- **FDA 2018 servicing report (snippet).** Between 16,520 and 20,830 firms service medical devices in the US. Third-party servicers are outside the quality-system rule.
- USDM case shows third-party partner records can be pulled in when the maker has contracts with those partners.

## Things I could not verify

- The exact wording of ISO 13485 clause 7.5.4 and 8.2.2.
- Whether ComplianceQuest's case-to-complaint triage reads field-service work orders as well as service-desk cases, and how many device makers run it.
- FDA's own FY2025 count for 820.198 and 803.17.
- Any buyer-side figure for labour cost or service-record volume.
- Whether any 2026 letter cites ISO 13485 clause 7.5.4 for unscreened service records.
