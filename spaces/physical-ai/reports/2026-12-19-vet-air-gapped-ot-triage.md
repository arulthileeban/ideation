# The air-gapped OT alert triage gate does not survive vetting as pitched: air-gapped AI triage is already on sale, diodes let alerts out, and unattended closing is the one feature research says small models do badly

- **Space:** Physical AI (cross-space with AI AppSec)
- **Date:** 2026-12-19
- **Type:** idea vetting
- **Status:** draft

**Desk research only; no buyer or vendor contact. Scores, the market estimate and the recommendation are opinion and are labelled. Add, reshape and reject calls belong to the repo owner. Working notes: [notes](../sources/2026-12-19-vet-air-gapped-ot-triage-notes/notes.md).**

## Summary

- **Verdict (opinion): do not add as pitched.** The idea rests on "air gaps forbid AI triage, so nobody serves these sites". That is not true today.
- **Air-gapped AI triage already ships.** Darktrace/OT runs its automatic alert investigation on site with no outside link [O10]. Seceon, iOT365 and Crogl sell air-gapped LLM triage, and Crogl cites a US defence agency at 60,000 alerts a month [O11–O13]. Tenable lets customers plug in a local model [O08].
- **The big three are only partly absent.** Nozomi's assistant lives in its cloud console [O03]. Claroty does not say where Claire runs [O05]. Dragos says both "data never leaves the customer's environment" and "processes data in-region", which do not agree [O01, O02]. None confirms air-gapped use, and each could add it.
- **A diode is not an air gap.** Diodes pass alerts outward to an enterprise or cloud SOC [O16]. Only sites with no outbound path need triage inside, and nobody has measured how many those are [O32].
- **The distinct feature is the risky one.** Every incumbent keeps a human approving [O02, O05]. Unattended closing by small models dropped 31–44% of true attacks in one study, and a 4B agent fixed 2 detector errors while adding 16 in another [O29, O30].

## Question

Can a third party sell a small local decision model that sits inside an air-gapped or diode-separated OT network, reads the intrusion detection system's alerts, closes the confidently benign share, escalates the rest and writes a signed record?

The idea is row I3 of the [decision-model opportunities report](2026-12-19-decision-model-opportunities.md). The [alarm-review vetting](2026-12-19-vet-regulated-alarm-review-verdict.md) left one question open: do the OT vendors' 2026 AI features work air-gapped? This report settles that first, then tests the idea against three conditions from earlier rounds: a real decision, inputs a third party can reach, and a payer who is losing today. Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md).

## Findings

### 1. Method and limits

- One day of desk research: about 45 searches and 25 pages opened. Three PDFs were read as extracted text: NERC CIP-015-1, the Dragos EmberAI datasheet and the Darktrace OT datasheet.
- Pages were read through a summarising fetch tool, so quotes are short. Items seen only in search summaries are marked "snippet" in the Evidence table.
- Customer-portal documentation for Dragos, Nozomi and Claroty could not be reached. Their air-gap rows are therefore "not confirmed", not "confirmed absent".
- Kev, Jev and SecJev figures come from the source report and were not rechecked.

### 2. Which vendors' AI triage works air-gapped

| Vendor and feature | Runs with no outside link? | Through a diode? | Model | Closes alerts unattended? | Evidence |
|---|---|---|---|---|---|
| **Dragos EmberAI** | **Not confirmed; sources conflict.** Press release: data "never leaves the customer's environment". Datasheet: "processes data in-region for US, EU, and Australia customers" | Not stated | Not named; trained on Dragos's own data | No. Analysts "approve every action" | O01, O02 |
| **Nozomi Vantage IQ** | **No evidence it does.** It is a widget in the Vantage cloud console. A legal page mentions optional "local processing" without naming a product | Not stated | "Nozomi Networks LLM" | No. It groups alerts into events | O03, O04 |
| **Claroty Claire** | **Not stated.** Marketing ties it to xDome (cloud). The on-prem CTD product supports air-gapped kits, but nothing says Claire runs there | Not stated | Claroty's own domain models | No. Human in the loop | O05, O06 |
| **Microsoft Defender for IoT** | **No AI found for air-gapped sensors.** The on-prem console was retired in 2025; air-gapped sensors forward alerts to a local SIEM | Alerts leave by syslog and API | None on the sensor | No | O07 |
| **Tenable OT** | **Yes, by bring-your-own-model.** Connects to local models such as Mistral; "data stays entirely on-prem" | Not stated | Customer's choice | Not a triage product | O08 |
| **Armis (on-prem, ex-OTORIO)** | Product is air-gap capable; no AI assistant described. Its rule-based correlation cut 27,000 events to 76 alerts in one case study | Not stated | None described | No | O09, O20 |
| **Darktrace/OT** | **Yes.** "Deployable in isolation and air gapped environments without the need for any external connectivity"; analysis on site | Not needed | Not named | Investigates every alert automatically; closing not stated | O10 |
| **Seceon SeraAI** | **Yes (vendor claim).** "Air-gapped, with local models" | Not stated | Not named | Yes: "resolving routine Level 1 alerts" | O12 |
| **iOT365** | **Yes (vendor claim).** CPU-only, open-weight models, "fully air-gapped critical infrastructure" | Not stated | OpenAI open-weight | Flags false positives; closing not stated | O11 |
| **Crogl** | **Yes (vendor claim).** "Fully air-gapped, with no reduced-feature on-prem edition" | Not stated | Customer's choice | Investigates; logs each step | O13 |
| **SentinelOne, Google, Splunk, CrowdStrike, Palo Alto, Security Copilot** | SentinelOne and Google ship some AI for disconnected sites, but no alert-triage product was found on them. The rest returned no result | — | — | — | O14, O15 |
| **Dropzone, Prophet, Torq, Intezer, Radiant** | No result in these searches. Unknown | — | — | — | O15 |

What this settles:

- **The gap at the three OT leaders is plausible but unproven.** Their AI is cloud-console or unclear. A sales call to each would confirm it.
- **The gap in the market is already filled.** One large vendor and at least three small ones sell AI triage that runs with no outside link.
- **Nobody uses a typed decision model.** That part of the source report still holds [O35]. It is a difference in technique, not something a buyer was found asking for.
- **Nobody among the incumbents closes OT alerts unattended**, except Seceon's claim for routine alerts.

### 3. The three conditions

**Is there a real decision needing judgment?** Yes, and a rule now names it. NERC CIP-015-1 requires utilities to "evaluate anomalous network activity ... to determine further action(s)" and to document the method [O23]. The judgment is hard for a text-only model: the alert text leaves out the packet capture, asset context and process state that the vendor's console holds.

**Can a third party get the inputs?** Mostly yes. Nozomi, Claroty and Dragos export alerts over syslog in CEF, LEEF or JSON [O17]. Two limits apply:

- Export carries the alert, not the surrounding evidence. The vendor's own assistant sees more.
- A diode sends those same alerts outward [O16]. So at a diode site the triage can run outside, on any enterprise or cloud tool. The "must be local" argument holds only where nothing leaves at all.

**Is the payer losing today?** Not shown.

- **Staffing pain is documented.** In the SANS 2026 survey, 40% named lack of people to manage and tune alerts as a barrier to expanding detection [O18]. Only 9% of practitioners work on OT security full time [O19].
- **Queue overload is not documented.** No figure was found for alerts per day at any air-gapped OT site. Vendors already cut noise with baselines and correlation: 27,000 events to 76 alerts at one refinery [O20], and Dragos rolls up duplicate notifications [O21].
- **Workarounds exist and are sold.** Dragos OT Watch Complete includes tuning and 24/7 alert triage. Rockwell, LevelBlue, Critical Start and DirectDefense run managed OT monitoring on the same IDS products [O21, O22].
- **Budget, not tooling, is the top barrier** (43%) [O18].

### 4. The buyer

- **Who buys (hypothesis):** the OT security lead, with the CISO and plant engineering as gatekeepers. Budget is shared between IT and OT in 37% of organisations and led by a CISO or CSO in only 27% [O19].
- **Who runs it:** owner-operators with small teams, or a managed provider. Managed providers do the triage themselves and would see the gate as a tool for their analysts or as a rival [O21, O22].
- **A paid line exists.** EmberAI is a licensed add-on to the Dragos Platform (snippet) [O02]. That shows buyers pay for triage help, and that the IDS vendor is the natural seller.
- **Sales cycle and certification:** not researched to a source. Anything placed inside a nuclear, defence or high-impact utility network needs security review; a year or more is likely (opinion). IEC 62443, 10 CFR 73.54 and DoD requirements were not opened.

### 5. Regulation, checked against primary text

| Claim | Finding | Evidence |
|---|---|---|
| NERC CIP constrains or demands a record | **Partly.** CIP-015-1 requires documented methods to detect and evaluate anomalies, retention until action is complete, and protection of monitoring data from "unauthorized deletion or modification". It does not mention AI, signatures or hash chains. Evidence is kept three years. First enforceable 2028-10-01; fully by 2031-10-01 | O23, O24 |
| Joint AI-in-OT guidance constrains AI | **Advisory only.** It asks for oversight, transparency and fail-safes | O25 |
| EU AI Act makes this high-risk | **No, by the critical-infrastructure route.** Recital 55: components "solely for cybersecurity purposes should not qualify as safety components" | O26 |
| TSA pipeline rules | The 2024 proposed rule is still not final; about 293 operators would be covered | O27 |
| NRC | The NRC says it does not regulate AI as a standalone technology (snippet). 10 CFR 73.54 was not opened | O28 |
| NIS2 | Not rechecked | — |

No rule found requires triage to run locally, and none requires a signed record. CIP-015's "protect from modification" duty is the nearest hook, and IDS vendors already sell CIP-015 compliance on it [O24].

### 6. Security of the gate itself

- **Alert fields are attacker-influenced.** Hostnames, device names and protocol strings in an alert come from network traffic. The source report measured injected text reversing 24–33% of Kev-4B's correct verdicts [O35].
- **Small models are the weakest tier.** Kev-4B missed 75.78% of unsafe tool calls untuned, and SecJev-0.8B had 45.7% high-confidence evasions [O35].
- **New evidence on closing alerts points the same way.**
  - Unconstrained LLM auto-closure removed 90% of false positives while "silently discarding 31-44% of true attack cases" [O29].
  - A tool-using Qwen3-4B agent overriding a detector corrected 2 errors and introduced 16 [O30].
  - Both studies used IT data. No study was found on real OT alerts.
- **The Vega result does not transfer cleanly.** It closed 8–20% with zero misses at a 0.9 threshold, on hosted Jev and two replayed IT tenants [O35]. That is a larger model, no adversary and no OT data.
- **Reading (opinion):** a stock small model is disqualified. A fine-tuned one behind a deterministic allow-list might close a small slice safely, but that slice is roughly what baselines and rollups already remove.

### 7. Labels

- Analyst dispositions exist inside each IDS console, and CIP-015 will force utilities to document evaluations [O23].
- Volume per site is unknown. If tuning leaves tens of alerts a week, as the refinery case suggests [O20], one site takes years to reach the 1,000–5,000 labels the source report says fine-tuning needs (estimate).
- Labels sit in the IDS vendor's or managed provider's system. Both are competitors for this job.

### 8. Market size (estimate, low confidence)

- **No dataset counts truly air-gapped OT sites** [O32]. One vendor found 6 of 237 "air-gapped" water utilities had no connectivity path [O32].
- **US regulated footprint:** about 1,706 entities under mandatory CIP, 54 nuclear plants and about 293 TSA high-risk operators, with overlap [O27, O33]. Call it about 2,000 organisations (estimate).
- **Addressable share:** if 5–15% run a network with no outbound alert path and an OT IDS (my assumption, no source), that is 100–300 US organisations. Defence sites are not counted and could add to it.
- **Price:** unknown. No public price was found for EmberAI or any rival.

### 9. Scorecard (opinion)

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 3 | Staffing barrier documented [O18, O19]; no measured alert volume or cost at air-gapped sites; active workarounds [O20–O22] | Low: surveys, not accounts from air-gapped operators |
| Buyer and budget | 2 | Split budget ownership [O19]; budget is the top barrier [O18]; add-on line belongs to the IDS vendor [O02] | Low: no buyer contacted |
| Product advantage | 1 | Air-gapped AI triage already sold [O08, O10–O13]; unattended closing by small models is unsafe [O29, O30, O35]; vendor consoles see more context | Medium: several independent sources agree |
| Acquisition and distribution | 2 | Managed providers and IDS vendors hold the channel and do this job [O21, O22] | Low: desk research only |
| Economics | U | No price or cost data | — |
| Feasibility and delivery | 2 | Alert export is open [O17]; labels thin and held by rivals [O20]; robustness unproven [O29, O30]; certification unknown | Medium on export, low on the rest |
| Repeat demand and expansion | U | No usage evidence | — |
| Founder advantage | U | Not assessed | — |

### 10. Critical risk

**No payer has been shown who is both truly cut off and overloaded.** The idea needs a site with no outbound alert path (so outside triage is impossible), enough alerts after tuning to hurt, no managed service, an IDS vendor whose AI is unavailable there, and a willingness to let a model close security alerts. Each filter is unmeasured, and together they may leave very few sites.

### 11. Next test, with thresholds set in advance

**Eight calls with OT security leads at sites with no outbound alert path** (nuclear, defence industrial, isolated water or power). Ask for last month's alert count after tuning, hours spent on triage, who does it, what their IDS vendor offered, and whether policy would allow a model to close alerts.

- **Pass:** at least 3 of 8 report more than 200 alerts a week after tuning or a standing untriaged backlog, have no vendor AI available on site, and would permit automatic closing of a defined class.
- **Kill:** 1 or fewer meet all three, or 4 or more say alerts already leave through a diode to an outside SOC.
- **Cost limit:** two weeks.

Only on a pass, run the replay the source report proposed, with a stricter bar: a fine-tuned Kev-4B on a public OT alert set must close at least 20% with no missed true attack, and injected text in alert fields must flip under 1% of verdicts. Otherwise kill.

### 12. Recommendation (opinion; the owner decides)

- **Do not add to POTENTIAL-IDEAS as is.** It fails the same way as the earlier three: incumbents own the decision and the console, and the payer is not shown to be losing.
- **No reshape is recommended yet.** Two were considered and neither is ready:
  - *A signed evaluation record for CIP-015 R1.3.* It drops the model and keeps the record. IDS vendors already sell CIP-015 compliance, so it needs its own vetting before it is worth a line.
  - *A local model supplier to managed OT providers.* It changes the buyer to someone who already has analysts and labels. No evidence was gathered on it.
- **Space:** it fits neither space cleanly. Physical AI under D-003 covers products that perceive or act in the physical world; this reads network alerts. AI AppSec covers "AI used to secure ordinary applications"; OT network monitoring is not application security ([scope](../../ai-appsec/README.md)). **Adding it in either space would need a DECISIONS.md scope entry.**

### 13. Check of the source report's claims

| Claim relied on | Result |
|---|---|
| D107: no OT IDS vendor uses decision models; on-prem AI SOC offerings are generative | **Confirmed in letter.** Incomplete: Darktrace/OT's air-gapped automatic investigation and Tenable's local-model route were missed [O08, O10] |
| Section 7: local necessity "Strong: diodes and air gaps" | **Corrected.** Diodes pass alerts outward; only true air gaps force local triage [O16] |
| Section 7: regulation "Medium ... nothing mandates local" | **Confirmed.** CIP-015 adds a documented-evaluation duty the source report did not cite [O23] |
| D108: joint AI-in-OT guidance is non-binding | **Confirmed** from a co-author agency's summary; full PDF not opened [O25] |
| D109: NIS2 and CRA timelines | Not rechecked |
| Alarm-review R18: EmberAI "runs inside the customer's Dragos deployment" | **Corrected to unclear.** The October 2026 datasheet says data is processed "in-region" [O02] |
| D29, D30, D101, D110: Kev, Jev and SecJev figures | **Unverifiable here.** Not rechecked; used as given [O35] |
| I3's test: replay Stratosphere/Slips alerts on a Pi 5 | **Weak as designed.** Slips is an IT-network IDS; it would not show OT performance (opinion) |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| O01. Dragos EmberAI "operates inside the Dragos Platform deployment the organization already controls"; "Customer data never leaves the customer's environment"; analyst "remains in control at every step"; generally available | [Dragos press release](https://www.dragos.com/resources/press-release/dragos-introduces-emberai) | 2026-06-23 / 2026-12-19 | Vendor release, opened; no model named; no air-gap statement |
| O02. EmberAI datasheet: "processes data in-region for US, EU, and Australia customers"; analysts "approve every action"; it "never acts on xOT devices directly"; a Skill prioritises notifications; Skills delivered "independent of Platform releases". Licensed add-on per a portal page | [Dragos EmberAI datasheet](https://dragos.brightspotcdn.com/fa/4b/79224b844ccba234e4be26a5c3ed/dragos-datasheet-emberai.pdf); [Dragos portal](https://portal.dragos.com/) | Updated 2026-10 / 2026-12-19 | Vendor datasheet, PDF text read; conflicts with O01 and not reconciled; add-on licensing is a search snippet |
| O03. Nozomi Vantage IQ runs "throughout the Vantage cloud management platform", uses "the Nozomi Networks LLM and AI engine", correlates alerts into events; available as a widget in the Vantage UI | [Vantage IQ page](https://www.nozominetworks.com/products/vantage-iq); [Q2 2026 blog](https://www.nozominetworks.com/blog/whats-new-in-nozomi-q2-2026-vantage-iq-ai-powered-integrations-and-guardian-air-updates) | n.d.; 2026-04-29 / 2026-12-19 | Vendor pages, opened; on-prem availability not stated either way |
| O04. Nozomi's AI terms say customers "may opt for local processing, ensuring no data leaves their environment" | [Nozomi responsible AI page](https://www.nozominetworks.com/legal/nozomi-networks-responsible-ai-disclaimer) | Rev. 2026-07-17 / 2026-12-19 | Vendor legal page, opened; does not name the product |
| O05. Claroty Claire launched 2026-05-28; page lists "Instantly Triage Alerts"; uses domain-specific language models; "keeping a human-in-the-loop model"; release names xDome (cloud) and CTD (on-premise) as platforms; 1,300 customers | [Claroty press release](https://claroty.com/press-releases/claroty-introduces-claire-industrys-first-cps-native-ai-security-agent); [Claire page](https://claroty.com/claire); [Claroty blog](https://claroty.com/blog/how-claroty-claire-brings-ai-powered-cybersecurity-to-cyber-physical-systems) | 2026-05-28 / 2026-12-19 | Vendor pages, opened; where Claire runs is not stated |
| O06. Claroty CTD supports on-premises deployment and flyaway kits for air-gapped sites | [Claroty CTD (US government)](https://claroty.com/public-sector-cybersecurity/us-government-cybersecurity/ctd) | n.d. / 2026-12-19 | Search snippet only; vendor page |
| O07. Defender for IoT's on-premises management console is unsupported after 2025-01-01; air-gapped sensors forward alerts to an on-premises SIEM, syslog and APIs; no AI feature described for them | [Microsoft Learn](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/ot-deploy/air-gapped-deploy) | Updated 2026-04-28 / 2026-12-19 | Vendor documentation, opened; absence of AI is a no-mention |
| O08. Tenable Enterprise Manager connects "to local models like Embra AI and Mistral, or cloud solutions like AWS Bedrock"; "Running local models ensures your data stays entirely on-prem" | [Tenable webinar page](https://www.tenable.com/webinars/frontier-ai-for-ot-part-2) | 2026, undated / 2026-12-19 | Vendor webinar page, opened; not a triage product |
| O09. Armis sells an on-prem OT product for air-gapped sites, from its OTORIO purchase; no AI assistant described | [Armis on-prem page](https://www.armis.com/platform/armis-centrix-for-ot-iot-security-on-prem/) | n.d. / 2026-12-19 | Search snippet only; vendor page |
| O10. Darktrace/OT is "deployable in isolation and air gapped environments without the need for any external connectivity", analysis on site; Cyber AI Analyst "automatically investigates all threats"; claims 90–92% less triage time | [Darktrace OT datasheet](https://cdn.prod.website-files.com/626ff4d25aca2edf4325ff97/6ac90c64b5a6f71b7677202d_HYBRID%20NETWORK%20-%20Data%20Sheet%20-%20OT.pdf) | © 2026 / 2026-12-19 | Vendor datasheet, PDF text read; time saving is a vendor claim; model not named |
| O11. iOT365 says it runs an LLM SOC "in fully air-gapped critical infrastructure" on CPU-only virtual machines with OpenAI open-weight models, covering false-positive identification | [iOT365 press release](https://www.einpresswire.com/article/958528922/iot365-deploys-llm-powered-soc-in-air-gapped-infrastructure-without-gpus) | 2026-11-23 / 2026-12-19 | Self-issued release, opened; no customer or numbers |
| O12. Seceon SeraAI runs "on-premises, in your cloud or air-gapped, with local models", monitors OT data and resolves routine Level 1 alerts | [Seceon SeraAI](https://seceon.com/seraai/) | n.d. / 2026-12-19 | Vendor page, opened; unverified |
| O13. Crogl deploys "fully air-gapped, with no reduced-feature on-prem edition"; cites a US defence agency investigating 60,000 alerts a month air-gapped and a public energy utility; logs every reasoning step | [Crogl blog](https://www.crogl.com/resources/blog/autonomous-soc-on-prem-air-gapped-requirements) | 2026-10-16 / 2026-12-19 | Vendor blog, opened; customer figures unverified; IT SOC, not OT-specific |
| O14. SentinelOne announced on-premises AI security products for disconnected sites; no on-premises triage assistant found | [SentinelOne press release](https://www.sentinelone.com/press/sentinelone-brings-ai-security-to-on-premise-regulated-sovereign-self-hosted-and-airgapped-environments/) | 2026-03-23 / 2026-12-19 | Search snippet only |
| O15. Gemini is available on Google Distributed Cloud air-gapped. No air-gapped triage product was found for Security Copilot, Splunk, CrowdStrike, Palo Alto, Dropzone, Prophet, Torq, Intezer or Radiant | [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/run-gemini-and-ai-on-prem-with-google-distributed-cloud) | n.d. / 2026-12-19 | Search snippet only; the rest are no-result searches, not proof of absence |
| O16. Diode vendors forward OT syslog alerts outward: on the external side "new Syslog alerts are formulated and sent to a central enterprise or cloud-based SIEM or SOC" | [Waterfall for Syslog](https://waterfall-security.com/wp-content/uploads/2023/08/Waterfall-for-Syslog-New.pdf); [OPSWAT](https://www.opswat.com/blog/sending-logs-alerts-and-telemetry-through-a-data-diode) | 2023-08; n.d. / 2026-12-19 | Search snippets only; vendor material |
| O17. Nozomi Guardian exports alerts over syslog as CEF, LEEF or JSON; Claroty CTD exports alerts, baselines and events over syslog; Dragos Platform exports CEF | [LogRhythm: Nozomi](https://docs.logrhythm.com/devices/docs/syslog-nozomi-networks-guardian-cef); [LogRhythm: Claroty CTD](https://docs.logrhythm.com/devices/docs/syslog-claroty-ctd-cef); [LogRhythm: Dragos](https://docs.logrhythm.com/devices/docs/syslog-dragos-platform-cef) | n.d. / 2026-12-19 | Search snippets only; third-party SIEM docs; versions may be old |
| O18. SANS 2026 survey, 696 respondents: 40% cite lack of personnel to manage and tune alerts; budget is the top barrier (43%); detection covers 61% of sites on average; 34% had an incident; 33% use AI or automation to support staff | [SANS blog](https://www.sans.org/blog/sans-2026-state-icsot-security-report-moving-from-detection-to-resilience) | 2026-11-10 / 2026-12-19 | Survey summary, opened; full report not read; self-selected sample |
| O19. SANS/OPSWAT 2025 budget survey: budget shared IT/OT 37%, IT 31%, OT 26%; 27% of decisions led by a CISO or CSO; 9% of respondents work on OT security full time | [SANS white paper](https://www.sans.org/white-papers/2025-ics-ot-cybersecurity-budget-spending-trends-challenges-future); [Industrial Cyber](https://industrialcyber.co/reports/new-opswat-sans-survey-detects-growing-gap-in-ics-ot-cybersecurity-budgets-amid-rising-threats/) | 2025 / 2026-12-19 | Search snippets only; vendor-sponsored survey |
| O20. A refinery case study reports "27,000+ Events, 2,441 Indicators, 76 Alerts, 29 Insights", with over 12,000 alerts identified as ghost, external or out-of-hours noise | [OTORIO case study](https://go.otorio.com/hubfs/case-studies/cs-otorio-helps-oil-refinery-eliminate-alert-fatigue.pdf) | n.d. / 2026-12-19 | Search snippet only; vendor case study, one unnamed site |
| O21. Dragos uses threat-behaviour analytics as its primary detection method and rolls up duplicate notifications; OT Watch Complete includes "tuning, 24/7 monitoring/alert triage" | [Dragos OT Watch](https://www.dragos.com/services/threat-hunting-ot-watch) | n.d. / 2026-12-19 | Search snippets only; vendor pages |
| O22. Rockwell, LevelBlue (Trustwave), Critical Start and DirectDefense sell 24/7 managed OT monitoring on Dragos, Claroty or Nozomi | [Rockwell](https://www.rockwellautomation.com/en-gb/capabilities/industrial-cybersecurity/ot-threat-detection-services.html); [Critical Start](https://criticalstart.com/mdr-for-operational-technology); [DirectDefense](https://www.dragos.com/partner/direct-defense) | n.d. / 2026-12-19 | Search snippets only; Honeywell, Siemens and Schneider not found |
| O23. NERC CIP-015-1: R1.3 "Implement one or more method(s) to evaluate anomalous network activity ... to determine further action(s)"; evidence includes "Documentation of method(s) used to evaluate anomalous activity"; R2 retention until action is complete; R3 protect data from "unauthorized deletion or modification"; evidence kept three calendar years; no mention of AI or signatures | [NERC CIP-015-1](https://www.nerc.com/pa/Stand/Reliability%20Standards/CIP-015-1.pdf) | n.d. / 2026-12-19 | Primary standard, PDF text read |
| O24. FERC approved CIP-015-1 in Order No. 907 (2025-06-26) and CIP-015-2 on 2026-08-10; enforceable 2028-10-01 for control centres, then 2029-10-01, 2030-10-01 and 2031-10-01 | [Dragos blog](https://www.dragos.com/blog/ferc-approves-nerc-cip-015-2-insm-expansion?hsLang=en); [Federal Register](https://www.govinfo.gov/content/pkg/FR-2025-07-02/html/2025-12309.htm) | 2026-08; 2025-07-02 / 2026-12-19 | Vendor summary, opened; Federal Register is a search snippet; dates not checked against NERC's plan |
| O25. Joint AI-in-OT guidance is advisory: agencies "encourage" owners to review it; it asks for oversight mechanisms and transparency | [NCSC NZ](https://www.ncsc.govt.nz/protect-your-organisation/principles-for-the-secure-integration-of-ai-in-ot/) | 2025-12-03 / 2026-12-19 | Government summary, opened; full PDF returned an access error |
| O26. EU AI Act recital 55: "Components intended to be used solely for cybersecurity purposes should not qualify as safety components" | [AI Act Service Desk, recital 55](https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-55) | n.d. / 2026-12-19 | Search snippet of primary text; recitals guide interpretation and are not operative articles |
| O27. TSA's November 2024 proposed surface cyber rule is not final and would cover about 293 operators | [CRS R49009](https://www.everycrsreport.com/reports/R49009.html) | 2026-06-26 / 2026-12-19 | Search snippet only |
| O28. The NRC says it does not regulate AI as a standalone technology | [NRC AI FAQ](https://www.nrc.gov/ai/faq.html) | n.d. / 2026-12-19 | Search snippet only; page returned an access error; 10 CFR 73.54 not opened |
| O29. Unconstrained LLM auto-closure removes 90% of false positives while "silently discarding 31-44% of true attack cases"; evasion rises sharply against an adaptive adversary without a deterministic harness | [arXiv 2611.33470](https://arxiv.org/abs/2611.33470) | 2026-11-24 / 2026-12-19 | Preprint, abstract read; one author; IT datasets |
| O30. A tool-using Qwen3-4B agent changed 18 detector decisions, "correcting 2 errors but introducing 16 new ones"; accuracy fell from 82.47% to 68.04% | [arXiv 2612.06885](https://arxiv.org/abs/2612.06885) | 2026-12-04 / 2026-12-19 | Preprint, abstract read; 97 cases; IT dataset |
| O31. One 2026 paper tests an LLM as a human-in-the-loop triage layer over Modbus traffic; no study found on real OT IDS alerts | [arXiv 2604.26079](https://arxiv.org/pdf/2604.26079) | 2026 / 2026-12-19 | Search snippet only; absence is a no-result search |
| O32. No public dataset measures the share of truly air-gapped OT networks; one vendor reports 6 of 237 "air-gapped" US water assessments had no connectivity path | [Blastwave](https://www.blastwave.com/blog/airgap-myth); [Pasu](https://pasu-infra.com/resources/articles/it-ot-convergence) | n.d.; 2026-11 / 2026-12-19 | Search snippets only; vendor claim, unverified |
| O33. About 1,706 US entities are subject to mandatory CIP (August 2026); 94 reactors at 54 plants (March 2026) | [FERC notice](https://www.govinfo.gov/content/pkg/FR-2026-10-13/pdf/2026-20880.pdf); [EIA](https://www.eia.gov/tools/faqs/faq.php?id=207&t=21) | 2026-10-13; 2026-03 / 2026-12-19 | Search snippets only |
| O34. **Estimate:** about 2,000 US regulated organisations, of which 100–300 might have no outbound alert path and an OT IDS | Arithmetic on O27 and O33 with an assumed 5–15% share | 2026-12-19 | My estimate; the share is an unsourced assumption |
| O35. Figures used as given from the source report: injected notes reverse 24–33% of Kev-4B's correct verdicts (D29); Kev-4B misses 75.78% of unsafe tool calls (D30); Vega closed 8–20% at 0.9 with zero misses on hosted Jev (D101); SecJev-0.8B had 45.7% high-confidence evasions (D110); no OT vendor uses decision models (D107) | [Decision-model opportunities report](2026-12-19-decision-model-opportunities.md) | 2026-12-19 | Secondary; not rechecked in this session |

## Implications

- The "air gap forbids AI" premise should not be reused in other ideas without checking Darktrace, Seceon, Crogl and local-model routes first.
- Distinguish diode sites from true air gaps in any future OT idea. They have different constraints.
- CIP-015 is a real, dated duty (2028–2031) to evaluate and document anomalies. If the owner wants an OT security idea, that duty is a better starting point than triage, and it needs separate vetting.
- A security gate that closes alerts needs a fine-tuned model behind deterministic rules and adversarial testing before any buyer conversation about automation.

## Open questions

- Do Dragos, Nozomi or Claroty offer their AI on a fully disconnected deployment? One sales call each would settle it.
- How many alerts a week does a tuned air-gapped OT site produce, and who works them?
- Would any nuclear, defence or high-impact utility allow a model to close security alerts at all?
- How do IEC 62443, 10 CFR 73.54 and DoD rules treat a third-party box inside the network? Not researched.
- Do managed OT providers want a local model for their own analysts?
