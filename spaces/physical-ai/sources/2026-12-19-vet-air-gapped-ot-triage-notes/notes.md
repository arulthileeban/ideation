# Working notes: vetting the air-gapped OT alert pre-triage gate (I3)

- **Date:** 2026-12-19
- **Report:** [Air-gapped OT triage vetting](../../reports/2026-12-19-vet-air-gapped-ot-triage.md)
- **Method:** desk research, one session, about 45 web searches and 25 page opens. No buyer or vendor contacted. Pages were read through a summarising fetch tool, so quotes are short. Three PDFs (NERC CIP-015-1, Dragos EmberAI datasheet, Darktrace OT datasheet) were downloaded and read as extracted text.
- **Limits:** "not found" means not found in these searches. Vendor documentation behind customer portals (Dragos, Nozomi, Claroty) was not reachable. Kev, Jev and SecJev figures were not rechecked; they come from the source report.

## Queries run (grouped)

1. Vendor air-gap: Dragos EmberAI (4 queries), Nozomi Vantage IQ (4), Claroty Claire (2), Microsoft Defender for IoT / Security Copilot (2), Armis / Tenable (1), Darktrace/OT (2).
2. Other vendors: SentinelOne on-prem, Google Distributed Cloud / Splunk / CrowdStrike / Palo Alto / Elastic (2, mostly no result), Dropzone / Prophet / Torq / Intezer / Radiant (2, no result), iOT365 / Seceon / Crogl (1).
3. Alert volume: SANS 2025 and 2026 surveys, OT alert-fatigue studies, Nozomi and Dragos noise claims, the refinery "27,000 alerts" figure.
4. Diodes and export: Waterfall / OPSWAT, syslog and CEF export for Nozomi, Claroty, Dragos.
5. Regulation: NERC CIP-015-1 and -2, joint AI-in-OT guidance, NRC, TSA, EU AI Act recital 55.
6. Buyer: SANS/OPSWAT budget survey, managed OT SOC providers.
7. Research: LLM and small-model alert triage papers.
8. Market: air-gap prevalence, entity counts.

## Raw findings

### Vendors

- **Dragos EmberAI**
  - Press release 2026-06-23: "operates inside the Dragos Platform deployment the organization already controls"; "Customer data never leaves the customer's environment"; "The analyst remains in control at every step". No model named. No air-gap statement.
  - Datasheet (PDF, "Updated October 2026"): "Your data is not trained on or shared with third parties. EmberAI processes data in-region for US, EU, and Australia customers." "Analysts direct the work and approve every action; Dragos EmberAI never acts on xOT devices directly." Example Skill: "Prioritize which notifications to work first, weighted by severity, crown jewel status, and cross-zone activity." Skills are "delivered continuously, independent of Platform releases".
  - The two statements conflict. "In-region" processing and continuous Skill delivery read like a hosted service; the press release reads like local processing. Not reconciled. My reading (opinion): a disconnected SiteStore is unlikely to get EmberAI today.
  - Search snippet from the Dragos portal: EmberAI is a licensed add-on activated through the account team, mentioned with Platform 3.2. Not opened.
  - Dragos segmentation add-on "runs on a Dragos SiteStore" and is pitched for air-gapped sites (snippet). So Dragos does ship some add-ons that run locally.
  - SecurityWeek article returned 403.
- **Nozomi Vantage IQ**
  - Product page: runs "throughout the Vantage cloud management platform"; uses "the Nozomi Networks LLM and AI engine"; "Analyzes and correlates alerts to generate events classified by severity". Does not close alerts.
  - Q2 2026 blog (2026-04-29): "now available as a widget directly within the Vantage UI".
  - Responsible AI page (rev 2026-07-17): customers "may opt for local processing, ensuring no data leaves their environment". It does not say which product this applies to.
  - Nothing found tying Vantage IQ to Guardian or CMC (the on-prem manager).
- **Claroty Claire**
  - Press release 2026-05-28: "whether in the cloud with Claroty xDome or on-premise with Claroty Continuous Threat Detection (CTD)" (a sentence about the platform). Claire page: "Instantly Triage Alerts", "Diagnose any alert in minutes". Blog: "CPS domain-specific language models (DSLMs)"; "automates triage and response workflows while keeping a human-in-the-loop model". 1,300 customers.
  - No statement on where Claire's model runs. CTD supports on-prem and air-gapped flyaway kits (snippet).
- **Microsoft Defender for IoT**
  - Learn page updated 2026-04-28: on-prem management console unsupported after 2025-01-01. Air-gapped sensors are managed from the sensor UI and forward alerts to an on-prem SIEM, syslog and APIs. No AI feature described for air-gapped use. No document found on Security Copilot in disconnected environments.
- **Tenable**
  - Webinar page (2026, undated): "Connect Tenable Enterprise Manager to local models like Embra AI and Mistral, or cloud solutions like AWS Bedrock." "Running local models ensures your data stays entirely on-prem." Links a "Tenable OT Exposure MCP". Not a triage product; it is a bring-your-own-model route.
- **Armis**
  - Centrix for OT/IoT Security (On-Prem), from the OTORIO purchase, is aimed at air-gapped sites (snippet). No AI assistant described for it.
- **Darktrace/OT**
  - Datasheet (PDF, © 2026): "deployable in isolation and air gapped environments without the need for any external connectivity"; analysis "is performed onsite"; "Only Cyber AI Analyst automatically investigates all threats"; "Reduce triage and investigation time of OT threats by 90%" (92% elsewhere in the same sheet; vendor claim). Not an LLM claim; the sheet does not name the model.
- **Small air-gapped AI SOC vendors**
  - iOT365 press release 2026-11-23: LLM SOC "in fully air-gapped critical infrastructure", CPU-only VMs, OpenAI open-weight models, false-positive identification and incident classification. No customer, no numbers.
  - Seceon SeraAI: "On-premises, in your cloud or air-gapped, with local models"; "autonomously investigating, validating, and resolving routine Level 1 (L1) alerts"; monitors OT data.
  - Crogl blog 2026-10-16: "fully air-gapped, with no reduced-feature on-prem edition"; a "U.S. defense agency uses Crogl in an air-gapped deployment to investigate 60,000 alerts per month"; a public energy utility cited; logs "every query, result, and reasoning step as an inspectable investigation record".
  - Also seen in snippets, not opened: GuardsArm, AiSOC (open source), HawkEye, WitFoo, DeepTempo Vigil.
- **IT vendors**
  - SentinelOne 2026-03-23: Prompt Security On-Premise and AI Data Pipelines for disconnected sites (snippet). No Purple AI on-prem found.
  - Google: Gemini on Google Distributed Cloud air-gapped, GA August 2025 (snippet). No SecOps product on it found.
  - Splunk AI Assistant, CrowdStrike Charlotte, Palo Alto XSIAM, Dropzone, Prophet, Torq, Intezer, Radiant: no result in these searches. Unknown, not absent.

### Diodes and alert export

- Waterfall for Syslog: alerts forwarded through the gateway; on the outside "new Syslog alerts are formulated and sent to a central enterprise or cloud-based SIEM or SOC" (snippet). OPSWAT says the same for diodes generally (snippet).
- Export formats (third-party SIEM docs, snippets): Nozomi Guardian CEF / LEEF / JSON over syslog; Claroty CTD alerts, baselines and events over syslog (CEF); Dragos Platform CEF.
- Consequence: a diode blocks inbound traffic, not outbound alerts. A diode site can triage outside the diode. Only a site with no outbound path needs triage inside.

### Alert volume and staffing

- SANS 2026 survey (blog 2026-11-10), 696 respondents: 40% cite lack of personnel to manage and tune alerts as a barrier to expanding detection; budget is the top barrier (43%); detection coverage at 61% of sites on average; 34% had an incident; 33% use AI or automation to support staff; OT-specific platforms found 38% of incidents.
- SANS/OPSWAT 2025 budget survey (snippet): budget shared IT/OT 37%, IT 31%, OT 26%; 27% of decisions led by a CISO or CSO; 9% of respondents work on OT security full time.
- OTORIO (now Armis) refinery case study (snippet): "27,000+ Events, 2,441 Indicators, 76 Alerts, 29 Insights"; over 12,000 alerts were ghost assets, external assets or out-of-hours noise. The reduction is done by the vendor's own correlation, not an LLM.
- Dragos (snippets): threat-behaviour analytics as the primary method; notification rollups; OT Watch Complete includes "tuning, 24/7 monitoring/alert triage".
- No public figure found for alerts per day at an air-gapped OT site.

### Regulation

- **NERC CIP-015-1** (primary text read):
  - R1.2 "Implement one or more method(s) to detect anomalous network activity"; R1.3 "Implement one or more method(s) to evaluate anomalous network activity detected in Part 1.2. to determine further action(s)."
  - M1 examples for 1.3: "Documentation of method(s) used to evaluate anomalous activity"; "Documentation of actions in response to detected anomalies".
  - R2: retain data on activity found anomalous "at a minimum until the action is complete".
  - R3: protect monitoring data "to mitigate the risks of unauthorized deletion or modification".
  - Evidence kept three calendar years. No mention of AI, signatures or hash chains.
- Dates (Dragos blog): FERC approved CIP-015-2 on 2026-08-10. 2028-10-01 control centres; 2029-10-01 CIP-015-2 phase 1; 2030-10-01 phase 2a; 2031-10-01 fully enforceable.
- Joint AI-in-OT guidance (2025-12-03): advisory. "The authoring agencies encourage critical infrastructure owners and operators to review this guidance". Full PDF returned 403; NCSC NZ summary read.
- EU AI Act recital 55 (snippet of the text): "Components intended to be used solely for cybersecurity purposes should not qualify as safety components." So a security-only triage gate is not high-risk through the critical-infrastructure route.
- TSA: the November 2024 proposed rule is not final as of a CRS report of 2026-06-26; it would cover about 293 operators (snippet).
- NRC: AI FAQ says the agency does not regulate AI as a standalone technology (snippet; page returned 403). 10 CFR 73.54 and RG 5.71 not opened.

### Research on closing alerts with models

- arXiv 2611.33470 (2026-11-24): unconstrained LLM auto-closure removes 90% of false positives while "silently discarding 31-44% of true attack cases"; evasion rises sharply against an adaptive adversary unless a deterministic policy harness runs first. IT datasets, one author.
- arXiv 2612.06885 (2026-12-04): a tool-using agent on Qwen3-4B changed 18 of an XGBoost detector's decisions, "correcting 2 errors but introducing 16 new ones"; accuracy 82.47% to 68.04%. 97 cases, CICIDS2017.
- arXiv 2604.26079 (snippet): LLM as a human-in-the-loop triage layer over Modbus traffic on two public ICS datasets.
- No paper found testing a decision model or small LLM on Nozomi, Dragos, Claroty, Zeek or Suricata alerts from a real plant.

### Market

- No dataset measures the share of OT networks that are truly air-gapped (snippet, Pasu article). Vendor claims: 6 of 237 "air-gapped" US water assessments had no connectivity path (Blastwave, snippet); 13% of segments with OT devices are OT-only (Forescout, snippet).
- Counts (snippets): about 1,706 US entities under mandatory CIP (FERC notice, August 2026); 94 reactors at 54 plants (EIA, March 2026); about 50,000 community water systems, 92% serving under 10,000 people; Nozomi 11,000+ installations (2023 figure).

## Reasoning notes

- The pitch's "must run locally" claim holds only for sites with no outbound path. Diode sites can send alerts out.
- The gap at Dragos, Nozomi and Claroty is real but unconfirmed, and Darktrace plus at least three small vendors already sell into it.
- Every incumbent keeps a human approving. None advertises closing alerts unattended. The idea's distinct feature is the one the research says is unsafe on small models.
- CIP-015 R1.3 and R3 are the only binding hooks found. They ask for a documented method and protection from deletion or change, which the IDS vendors already cover in their compliance material.
