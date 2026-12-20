# Working notes: vetting the signed local verdict layer for regulated alarm and deviation review

- **Date:** 2026-12-19
- **Report:** [vetting report](../../reports/2026-12-19-vet-regulated-alarm-review-verdict.md)
- **Method:** desk research only, about 45 web searches and page fetches in one session. No customer contact. Web pages were treated as data. PDFs were opened and text-extracted where the fetch tool could not read them.
- **Access labels:** "opened" = page or PDF text read; "snippet" = seen only in a search-engine summary; "failed" = fetch failed.

## 1. Regulation text

- **49 CFR 192.631** — opened via the eCFR versioner API for 2026-12-01 and Cornell LII.
  - (a)(1): applies to operators with a controller in a control room using SCADA. Exception: for control rooms limited to distribution with fewer than 250,000 services, or transmission without a compressor station, only (d) fatigue, (i) and (j) apply. **So the alarm paragraph (e) does not apply to those control rooms.**
  - (e)(1): review safety-related alarm operations "using a process that ensures alarms are accurate". No interval.
  - (e)(2): the only monthly item. "Identify at least once each calendar month points affecting safety that have been taken off scan in the SCADA host, have had alarms inhibited, generated false alarms, or that have had forced or manual values for periods of time exceeding that required for associated maintenance or operating activities".
  - (e)(3): verify set-points and descriptions yearly (≤15 months).
  - (e)(4): review the plan yearly (≤15 months).
  - (e)(5): monitor content and volume of activity directed to each controller **yearly** (≤15 months), not monthly.
  - (e)(6): address deficiencies found under (e)(1)–(5).
  - (j): keep records that demonstrate compliance, and documentation for deviations. No format, signature or integrity requirement.
  - Amendments: 74 FR 63327 (2009-12-03); 75 FR 5537; 76 FR 35135 (2011-06-16); 82 FR 7997 (2017-01-23).
  - Sources: https://www.ecfr.gov/api/versioner/v1/full/2026-12-01/title-49.xml?part=192&section=192.631 ; https://www.law.cornell.edu/cfr/text/49/192.631
- **49 CFR 195.446** — opened via Cornell LII. (e) matches the gas text, except (e)(3) also requires verification "when associated field instruments are calibrated or changed". (a) has no small-operator exception. https://www.law.cornell.edu/cfr/text/49/195.446
- **PHMSA CRM FAQ (2018)** and **PHMSA gas CRM inspection question set**: both failed (HTTP 403). Not used.

## 2. The 2009 final rule (74 FR 63310), opened as PDF text

Source: https://www.govinfo.gov/content/pkg/FR-2009-12-03/pdf/E9-28469.pdf

- Scope was narrowed to exclude "some gas LDCs and some gas transmission" operators.
- Regulatory flexibility section: PHMSA estimated 220 hazardous-liquid operators with fewer than 50 miles of pipe are small entities; 1,257 of 1,330 gas distribution systems and 475 of 950 transmission systems are small operators. "Small" here is the RFA definition, not the 250,000-service line, so it is only a rough proxy for who is exempt from (e).
- Cost per small operator (whole rule): annual recurring US$2,300–2,800.
- PHMSA's total cost estimate for the whole rule: US$4.3–5.9M in year one and US$4.2–5.8M in later years.
- Industry disagreed: trade associations said the proposed rule would cost over US$100M a year; INGAA estimated US$139.8M a year for selected requirements.
- One company estimated US$52,000 a year "to review SCADA operations at least once a week as proposed". The final rule made the review monthly. Dividing by about 4.3 gives roughly US$12,000 a year (my arithmetic, an estimate in 2009 dollars, one commenter).

## 3. Enforcement

- **Crestwood Midstream (Energy Transfer), CPF 3-2024-020-NOPV, final order 2024-10-10** — PDF opened.
  - Items found: 195.446(c)(4), (c)(3), (e)(2), (e)(3), (e)(4), (e)(5), (h)(1); item 7 was a warning.
  - (e)(2) finding: failed to demonstrate it identified the points monthly; "at the time of the inspection Respondent had not completed its review".
  - Total penalty US$41,200: item 1 (backup SCADA test) US$11,100 and item 2 (manual-operation plan) US$30,100. **The alarm items (3–6) carried no penalty**, only the compliance order.
  - The NOPV states the statutory maximum as US$266,015 per violation per day, up to US$2,660,135 for a related series.
  - Operator did not contest.
  - https://primis.phmsa.dot.gov/enforcement-documents/32024020NOPV/32024020NOPV_Final%20Order_10102024_(21-199489).pdf
- **Colonial Pipeline, CPF 3-2022-026-NOPV** — PRIMIS case page opened. Opened 2022-05-05, consent order 2023-09-01, closed 2024-04-09. Cites 195.446(a), (c)(3), (c)(4), (e)(2); 7 items. Proposed US$986,400, assessed and collected US$948,400. Penalty split by item not checked. https://primis.phmsa.dot.gov/enforcement-data/case/32022026NOPV
- **Tallgrass, CPF 3-2020-1008** — snippet only: 192.631 items with proposed penalties of US$19,000 and US$19,600; the visible item is about training intervals.
- **PRIMIS cited-regulation pages** for 192.631(e)(2) and 195.446(e)(2) exist ("Control Room Management: Alarm Management", data as of 2026-12-02) but the case tables did not load. **No count of (e)(2) citations obtained.** https://primis.phmsa.dot.gov/enforcement-data/cited-reg/195446e2
- **Consultant slides at the Alabama PSC seminar, 2025-12-01 (W. McGaughey, ENTRUST Solutions)** — PDF opened.
  - "PHMSA has issued 86 compliance actions on natural gas (192) control room programs" and "175 compliance actions on liquid (195) control room programs", covering 2012 to July 2025 and paragraphs (a) through (j).
  - By region, gas: Central 25, Eastern 16, Southern 3, Southwest 17, Western 25. Liquid: Central 58, Eastern 31, Southern 6, Southwest 31, Western 48.
  - Section (e) findings: "effectiveness review, insufficient detail, what is reviewed, what does right look like, what was deficient, how was it addressed"; "identification and remediation of false alarms, points taken off scan, alarm descriptors, setpoints, review process and documentation of the actions"; "Monthly reviews, deficiencies found, remediation and verification of issues found".
  - DOT memo of 2025-07-17 lists "Control Room Management and Leak Detection" as inspection and enforcement priority 3.
  - Secondary source: a consultant's summary of PHMSA data, not PHMSA's own table.
  - https://psc.alabama.gov/wp-content/uploads/2025/12/Wally-McGaughey-Alabama-2025-CRM-PHMSAs-Focus-Going-Forward.pdf
  - My arithmetic: 261 actions over about 13.5 years is roughly 19 a year across every CRM paragraph (estimate).
- **Texas RRC CRM slides (July 2025)** — PDF opened. Lists "Monthly Alarm Analysis", "Malfunctioning Alarms", "Alarm Deficiency Resolution" as expected elements and points to API 1167. No violation counts extracted. https://rrc.texas.gov/media/wogevnsu/control-room-management-mark-herrin.pdf
- **PHMSA enforcement briefing, 2017** — snippet only: in incident-related enforcement for 2010–2016, 19 control-room items, 17 of them alarm management, 11 of those for not following written procedures. A companion deck gives different shares. Not reconciled.
- **2026 rule changes** — one search found no 2026 proposal amending 192.631 or 195.446. Several 2026-04-24 PHMSA proposals were not opened. No-result search, not proof.

## 4. How operators comply today; incumbents

- **AVEVA / MAC Solutions ProcessVue Analyser** — page opened. Reports based on "ISA-18.2, API-1167, IEC/BS 62682 and EEMUA191"; "Automated reports can be scheduled to run daily, weekly, or monthly and emailed to stakeholders"; covers "nuisance alarms, such as chattering, stale". No AI mentioned. https://aveva.com/en/connect-experience/connect-ecosystem/processvue-analyser
- **AVEVA Enterprise SCADA (formerly OASyS)** — snippet: AVEVA says the latest systems support PHMSA regulations; a user idea post says time-in-alarm-state reports are hard to build natively.
- **Weatherford CygNet Alarm Manager (2017 deck)** — snippet; fetch failed (403). Built around 195.446(e)/192.631(e), ISA 18.2 and API RP 1167.
- **Hexagon PAS PlantState Integrity / PAS AlarmManagement** — snippets. Automated alarm reporting and metrics for ISA 18.2 / IEC 62682; a Hexagon article and 2025 webinar on pipeline control room management. No explicit 192.631 report found. ARC named Hexagon a leading alarm-management supplier (2023).
- **Emerson OpenEnterprise SCADA case study** — snippet; fetch failed. Alarm statistics used to keep Control Room Management standards at a gas pipeline.
- **ABB AlarmInsight / SABIC ethylene pipeline** — snippet; fetch timed out. ABB collected and analysed SCADA alarm messages; 50% cut in nuisance-alarm impact; maintenance tests distort monthly counts.
- **Emerson Ovation Alarm Insight Agent (©2026, file saved 2026-07-22)** — PDF opened.
  - "Identifies chattering, stale standing, and duplicate alarms and generates evidence-backed rationalization packages".
  - "Automatically classifies nuisance alarms and prepares them for engineering review".
  - "On-prem GPU infrastructure powering proprietary Large Language Models (LLMs)".
  - "Operates within the security of Ovation highways' closed networks".
  - Subscription licensing, 1, 3 and 5 years. Requires Ovation 4.0 with Ovation Virtual Advisor.
  - Ovation is Emerson's power and water control system, not a pipeline SCADA. It shows an incumbent shipping local AI alarm classification, not that pipelines have it.
  - https://www.emerson.com/is/content/emerson/en/systems-and-software/ovation-distributed-control-systems/documents/PWS_011280-Ovation-AI-Alarm-Insight-Agent.pdf
- **ARC Advisory** — snippet: AI being applied to alarm ranking and adaptive limits; AI "an enabler rather than a replacement".
- **Practitioner evidence on hours or cost of the monthly review:** none found in two searches. Trade articles (Pipeline & Gas Journal 2012, 2015, 2023; Hart Energy) failed to open (404/403/empty). **This is the main gap.**
- A memory of a pipeline-specific CRM software vendor could not be confirmed by search and is not used.

## 5. Must it be local?

- **TSA Security Directive Pipeline-2021-02E (issued 2024-07-26)** — PDF opened. Requires "network segmentation policies and controls designed to prevent operational disruption to the Operational Technology system if the Information Technology system is compromised or vice versa", a list of "All external connections to the Operational Technology system", zone boundaries, and auditing of OT-to-external communications that deviate from baseline. It does not ban cloud services or exporting alarm data. https://tsa.gov/sites/default/files/tsa-security-directive-pipeline-2021-02e-and-memo-508c.pdf
- Renewal after 02E: snippets only (January 2025 ratification notice; December 2025 information-collection renewal). Current letter not confirmed.
- Reading (opinion): "on-premises" is a normal requirement that the incumbent alarm suites already meet. It is a condition of sale, not a differentiator.

## 6. GMP / HACCP deviation triage

- **Veeva Deviation Agent** — help page opened. Generates "a narrative summary of the investigation or CAPA plan for a Deviation" and answers questions in Vault AI Chat. Limits: 10 related records per relationship, 5,000 characters. No classification or severity triage on this page. Must be switched on by an admin. https://quality.veevavault.help/en/gr/1006460/index.md
- Veeva roadmap — snippets: quality agents during 2026, with product releases three times a year.
- **Honeywell TrackWise AI / QualityWise.ai** — snippets from Honeywell pages: suggests "categories, risks and reportability"; "suggestions on type, reportability and severity, to help teams quickly triage"; claims coverage of complaints, deviations, nonconformances, CAPA, change control and audit. Vendor claims; no accuracy data.
- **MasterControl Deviations Analyzer** — snippet: natural-language chat over deviation data.
- **USDM (2026)** — snippet: AI-suggested deviation categories and severity flags are "mature enough to deploy" with a human deciding.
- **EU GMP Annex 22** — snippets only. EMA/HMA February 2026 summary: about 1,300 comments, under revision, final expected by end of 2026. A 2026-06-30 EMA workshop moved toward a technology-neutral, risk-based framing but "does not yet authorise" generative or adaptive models in critical GMP applications. Final adoption not found.
- **HACCP** — snippets, all vendor marketing (iFactory, OxMaint): a CCP limit breach already auto-creates a corrective-action record or work order. The named incumbents (SafetyChain, TraceGains, FoodLogiQ, Redzone) did not appear. Weak evidence.

## 7. OT alert triage

- **Dragos EmberAI** — SiliconANGLE article opened (2026-06-23). Supports "alert triage, incident summaries and reporting"; runs "inside the Dragos Platform deployment an organization already controls"; "customer data never leaves the customer environment"; "generally available today". Model not named. Air-gapped use not stated. https://siliconangle.com/2026/06/23/new-dragos-ai-assistant-emberai-targets-ot-security-skills-gap/
- **Nozomi Vantage IQ** — press release opened (2026-01-15). "Instantly triage, investigate, and respond to incidents with AI guidance specific to your environment"; "powered by a secure LLM". Deployment model not stated; Vantage is Nozomi's cloud product. https://www.nozominetworks.com/press-release/nozomi-networks-unleashes-vantage-iq-the-worlds-first-private-ot-iot-cybersecurity-assistant
- **Claroty Claire** — Help Net Security article opened (2026-05-29). "CPS-native AI security agent"; prioritises and orchestrates remediation of exposures. Claroty's own blog (snippet) says alert triage can be offloaded to an agent. Deployment not stated. https://www.helpnetsecurity.com/2026/05/29/claroty-claire/
- Armis and Tenable OT: not researched.
- Reading: the source report's D107 is true only in the narrow sense that none uses a typed "decision model". All three leaders shipped AI triage in 2026. On-prem and air-gapped availability is unconfirmed except Dragos's "inside the deployment" statement.

## 8. Market size (all estimates)

- Gas distribution subject to (e): at most about 73 systems in 2009 (1,330 minus 1,257 small), a rough proxy. Call it under 100.
- Gas transmission subject to (e): those with compressor stations. 475 of 950 systems were not small in 2009. Call it 200–475.
- Hazardous liquid: no exemption. Total operator count not obtained; PHMSA annual-report files would give it. Unknown; a few hundred assumed.
- Many operators share one control room or one parent. A working range of 300–800 buying entities is an assumption, not a count.
- At an assumed US$10,000–50,000 a year per control room, the wedge ceiling is about US$3–40M a year. No willingness-to-pay evidence exists.

## 9. Searches that returned nothing useful

- Practitioner hours for the monthly review (two queries).
- PHMSA count of control rooms or controllers.
- OMB 2137-0624 burden hours.
- A pipeline-specific third-party alarm-review product with AI.
- Count of (e)(2) citations.
