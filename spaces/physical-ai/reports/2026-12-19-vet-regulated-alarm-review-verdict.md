# The regulated alarm-review verdict layer does not survive vetting as pitched: the monthly pipeline review is a narrow, mostly rule-based report that existing alarm tools already produce, and each extension market has incumbents that shipped AI in 2026

- **Space:** physical-ai
- **Date:** 2026-12-19
- **Type:** idea vetting
- **Status:** draft

**Desk research only; no customer contact. Scores, market estimates and the recommendation are opinion and are labelled. Add, reshape and reject calls belong to the repo owner. Working notes: [notes](../sources/2026-12-19-vet-regulated-alarm-review-verdict-notes/notes.md).**

## Summary

- **Verdict (opinion): do not add as pitched.** The wedge is weaker than the [source report](2026-12-19-decision-model-opportunities.md) assumed, and the three markets do not share a buyer.
- **The duty is small.** Only one item is monthly: list safety points that were off scan, inhibited, forced, or gave false alarms [R01]. Three of those four are SCADA state lookups. Small gas distributors and transmission lines without compressors are exempt [R02].
- **Enforcement is light.** About 261 PHMSA control-room compliance actions in 13 years, across every paragraph, and more on liquids than gas [R07]. In the one final order read in full, the monthly-review finding carried no fine [R05].
- **Incumbents are ahead.** Alarm suites already schedule monthly API 1167 reports [R10]. Emerson sells an on-premises LLM agent that classifies nuisance alarms [R12]. Dragos, Nozomi and Claroty shipped AI triage in 2026 [R18–R20]. Veeva and Honeywell ship AI on deviations [R15, R16].
- **Largest unknown:** nobody was found saying the monthly review is costly. Five calls with control-room managers would settle it.

## Question

Does a signed local verdict layer, starting with the US pipeline control-room alarm review (49 CFR 192.631(e) and 195.446(e)) and extending to GMP and HACCP deviations and OT security alerts, hold up against the regulation text, enforcement record, incumbents and buying process?

## Findings

### 1. What the rule requires

- **One monthly item.** Paragraph (e)(2) says to identify, each calendar month, safety points that were taken off scan, had alarms inhibited, generated false alarms, or had forced or manual values for longer than maintenance or operations needed [R01].
- **The rest is yearly or untimed.** Set-point checks, the plan review and controller workload monitoring are yearly, at most 15 months apart. The general review in (e)(1) and deficiency closure in (e)(6) have no interval [R01].
- **Records.** Operators must keep "records that demonstrate compliance". The rule asks for no format, signature or tamper evidence [R01].
- **Exemption on the gas side.** Control rooms limited to distribution with fewer than 250,000 services, or transmission without a compressor station, follow only the fatigue and records paragraphs. Paragraph (e) does not apply to them [R02].
- **Liquids have no exemption** [R03].

### 2. Enforcement

- **Volume.** A consultant's summary of PHMSA data counts 86 gas and 175 liquid control-room compliance actions from 2012 to July 2025 [R07]. That is about 19 a year over all paragraphs (estimate).
- **What inspectors fault in (e).** Thin detail on what was reviewed, missing documentation of monthly reviews, and no proof that deficiencies were fixed and verified [R07].
- **Penalties.**
  - Crestwood (2024): seven findings including (e)(2) to (e)(5). The US$41,200 fine attached only to two non-alarm items; alarm items got a compliance order [R05].
  - Colonial (2022–2024): US$948,400 assessed on seven items, one of them (e)(2). The split by item was not checked [R06].
  - Statutory ceiling in 2024: US$266,015 per violation per day [R05].
- **Priority.** A DOT memo of 2025-07-17 names control room management and leak detection as an enforcement priority [R07].
- **Gap.** No count of (e)(2) citations was obtained; PHMSA's table did not load [R08].

### 3. Who is subject to it (estimates)

- In 2009 PHMSA counted 1,330 gas distribution systems, 1,257 of them small, and 950 transmission systems, 475 of them small [R04]. "Small" is not the same line as the exemption, so this is a rough proxy.
- **Estimate:** under 100 gas distributors and 200–475 gas transmission operators face (e), plus an unknown number of liquid operators. Many share one control room or parent. A working range is 300–800 buying entities.
- **Estimate:** at an assumed US$10,000–50,000 a year each, the wedge tops out near US$3–40M a year. No willingness-to-pay evidence exists.

### 4. How operators comply today

- **Scheduled reports from alarm software.** ProcessVue Analyser, sold through AVEVA, runs API 1167 and ISA-18.2 reports daily, weekly or monthly and flags chattering and stale alarms [R10]. Hexagon's PAS suite automates alarm reporting and metrics, and Weatherford's CygNet Alarm Manager was built around the two pipeline paragraphs (both search snippets) [R11].
- **Services.** ABB runs alarm analysis as a service for a pipeline customer (search snippet) [R11]. Consultants present on control-room compliance at state seminars [R07].
- **Regulator expectation.** Texas inspectors expect a "Monthly Alarm Analysis" and deficiency resolution, and point operators to API 1167 [R14].
- **AI is arriving from incumbents.** Emerson's Ovation Alarm Insight Agent "automatically classifies nuisance alarms", runs proprietary LLMs on on-premises GPUs inside closed control networks, and is sold by subscription [R12]. Ovation serves power and water, not pipelines; the point is that a control-system vendor already ships the proposed capability.
- **No third-party AI product for the pipeline review was found** (no-result search).

### 5. Is the review painful?

- **No practitioner account of hours or cost was found.** Trade articles would not open and two searches returned nothing [R09].
- **Indirect signs point to low cost.**
  - One company told PHMSA a *weekly* SCADA review would cost US$52,000 a year. The final rule made it monthly, which scales to about US$12,000 a year (estimate, 2009 dollars, one commenter) [R04].
  - PHMSA put the whole rule's cost at US$4.2–5.8M a year for the industry; trade groups claimed over US$100M [R04].
- **The fault inspectors find is paperwork**, not misjudged alarms [R05, R07].

### 6. What judgment would the model add?

| Monthly item | How it is found today | Room for a model (opinion) |
|---|---|---|
| Point off scan | SCADA state and timestamp | None |
| Alarm inhibited | SCADA state and timestamp | None |
| Forced or manual value | SCADA state and timestamp | None |
| "Longer than required" | Compare with work orders and controller notes | Some: matching free-text notes to points |
| False alarm | Controller log, field check | Some, but truth needs a field check the model cannot do |

- The classification the source report proposed (valid, nuisance, chattering, stale) is what ISA-18.2 and API 1167 metrics already compute by rule [R10].
- Where judgment exists it depends on free text, which is the input type the source report warns is most open to manipulation and leniency.
- A signed ledger answers no requirement in the rule [R01]. It would help with the documentation findings, but so would any workflow tool.

### 7. Must it be local?

- TSA's pipeline directive requires IT/OT segmentation, a list of external OT connections and auditing of unusual outbound traffic. It does not ban cloud services [R13].
- On-premises is therefore a condition of sale that incumbents already meet [R10, R12]. It is not a differentiator (opinion).

### 8. The extension markets

- **GMP deviations.**
  - Honeywell's TrackWise AI suggests type, severity and reportability for quality events, deviations included (vendor claim, search snippet) [R16].
  - Veeva ships a Deviation Agent that writes investigation and CAPA summaries; it does not classify [R15].
  - EU Annex 22 is still not final. The draft bars probabilistic models from critical uses, and a June 2026 workshop leaned toward a risk-based reading without lifting that (search snippets) [R17].
- **HACCP.** Vendors already turn a limit breach into a corrective-action record automatically (vendor marketing, search snippets) [R21].
- **OT alerts.**
  - Dragos EmberAI: alert triage, generally available June 2026, runs inside the customer's own deployment [R18].
  - Nozomi Vantage IQ: AI-guided triage, January 2026 [R19].
  - Claroty Claire: AI security agent, May 2026 [R20].
  - Air-gapped support was not confirmed for any of them.

### 9. One product or three?

| | Pipeline alarm review | GMP / HACCP deviation | OT alert triage |
|---|---|---|---|
| Buyer | Control-room or compliance manager | Site QA head | OT security lead |
| Data | SCADA alarm journal | QMS free-text records | Network IDS alerts |
| Integration | AVEVA, CygNet, Emerson, Honeywell SCADA | Veeva, TrackWise, MasterControl | Dragos, Nozomi, Claroty |
| Regulator | PHMSA, states | FDA, EMA | TSA, CISA |
| Validation | Records for inspection | Computer-system validation, Annex 22 | None formal |

The shared core is a signing and logging library. The source report itself calls that piece "a feature, not a product" (its row I4). Question sets, labels, connectors and sales motion are separate in each column (opinion).

### 10. Who signs, and how long

- **Buyer (hypothesis):** the control-room manager or pipeline compliance lead, with OT security and SCADA engineering as gatekeepers under the TSA directive [R13].
- **Budget line:** unknown. Likely SCADA support, alarm-management software or compliance consulting (opinion).
- **Sales cycle:** unknown. Anything installed on the OT network needs security review, which suggests many months (opinion).

### Scorecard

Scores follow [FRAMEWORK.md](../../../FRAMEWORK.md). They are opinion, apply to the pipeline wedge, and are not summed.

| Criterion | Assessment | Evidence | Confidence |
| --- | --- | --- | --- |
| Pain and frequency | 2 | R01, R04, R05, R07, R09 | Low: monthly and mandatory, but no documented cost and no practitioner account |
| Buyer and budget | 2 | R02, R04, R13 | Low: buyer can be named; budget and purchase path not shown; pool is a few hundred |
| Product advantage | 2 | R01, R10, R11, R12 | Medium: primary rule text and vendor documents agree that most of the task is rule-based and already served |
| Acquisition and distribution | 2 | R07, R11, R13 | Low: no channel tested; natural channels (SCADA vendors, consultants) are also competitors |
| Economics | U | — | No price or cost-to-serve evidence |
| Feasibility and delivery | 3 | R10, R13 | Low: batch and advisory, but needs per-SCADA connectors and a partner's data; no model result on alarm journals |
| Repeat demand and expansion | 2 | R15–R21 | Medium: monthly use recurs, but each expansion market has AI-shipping incumbents and a different buyer |
| Founder advantage | U | — | No founder evidence in the repo |

### Critical risk

The monthly review may be a cheap report that existing tools already print. If so, there is no judgment to automate and nothing to charge for.

### Next test

Five calls in two weeks with pipeline control-room managers, compliance leads or control-room consultants. Ask how the last monthly review was done, how long it took, what an inspector last asked for, and whether they would share one month of alarm journal with the completed review.

- **Pass:** at least 3 of 5 report 8 or more person-hours a month per control room, or an alarm-paragraph finding in the last five years; and at least 2 agree to share data.
- **Kill:** at least 3 of 5 report 2 hours or less from a canned report or an existing vendor contract; or nobody will share data.
- Results in between are inconclusive; do not add the idea on that basis.

### Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS as pitched.** If the owner wants to keep a version alive, reshape it before adding:

- **Narrower wedge:** hazardous-liquid control rooms first. They have no exemption and twice the enforcement actions [R03, R07].
- **Different job:** the evidence trail for the whole alarm paragraph, covering what was reviewed, what was deficient and proof it was closed. That is what inspectors fault [R05, R07].
- **Drop the umbrella:** remove GMP, HACCP and OT alerts from the pitch. Treat each as a separate idea needing its own vetting.
- **Caveat:** the reshaped version is mostly workflow software with rules. A decision model would be a small part of it.

No `DECISIONS.md` entry is proposed.

### Check of the source report's claims

| Source claim | Result |
|---|---|
| D47: operators must, at least monthly, identify false or inhibited alarms *and* monitor controller activity | **Corrected.** The monthly item is real. Controller-activity monitoring is yearly. The exemption for small distributors and compressor-less transmission was missed [R01, R02] |
| Wedge is "gas pipelines first" | **Corrected.** Liquid control rooms draw about twice the enforcement and have no exemption [R03, R07] |
| D46 / row B1: incumbents are the ABB service; "other alarm suites not researched" | **Corrected.** ProcessVue, Hexagon PAS, CygNet and Emerson cover reporting; Emerson ships on-premises AI classification [R10–R12] |
| D39: industrial alarm review has "no builders at all" | **Corrected** for AI in general; still true for typed decision models [R12] |
| Row B1: "Strong: SCADA stays in OT" as the reason for local | **Partly confirmed.** Segmentation is required, cloud is not banned, incumbents are on-premises already [R13] |
| D50: Annex 22 draft restricts probabilistic output; still draft | **Confirmed from search snippets only**; still not final [R17] |
| D107: no evidence OT IDS vendors use decision models | **Confirmed in letter, misleading in effect.** All three leaders shipped AI triage in 2026 [R18–R20] |
| D49: 2026 FDA warning letters on 211.192 | Not rechecked |
| D108: joint AI-in-OT guidance | Not rechecked |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| R01. 192.631(e): (e)(2) is the only monthly item; (e)(3)–(e)(5) are yearly, at most 15 months; (j) requires records that demonstrate compliance with no format rule | [eCFR 192.631, version of 2026-12-01](https://www.ecfr.gov/api/versioner/v1/full/2026-12-01/title-49.xml?part=192&section=192.631); [Cornell LII](https://www.law.cornell.edu/cfr/text/49/192.631) | Last amended 2017-01-23 / 2026-12-19 | Primary regulation, read in full |
| R02. 192.631(a)(1): control rooms limited to distribution under 250,000 services or transmission without a compressor station follow only (d), (i) and (j) | [eCFR 192.631](https://www.ecfr.gov/api/versioner/v1/full/2026-12-01/title-49.xml?part=192&section=192.631); [2009 final rule](https://www.govinfo.gov/content/pkg/FR-2009-12-03/pdf/E9-28469.pdf) | 2009-12-03 / 2026-12-19 | Primary regulation |
| R03. 195.446(e) mirrors the gas text; (e)(3) adds verification when instruments are calibrated or changed; no small-operator exception | [Cornell LII 195.446](https://www.law.cornell.edu/cfr/text/49/195.446) | Current CFR / 2026-12-19 | Primary regulation via LII; eCFR not opened for this section |
| R04. 2009 final rule: 1,257 of 1,330 gas distribution and 475 of 950 transmission systems are small; small-operator recurring cost US$2,300–2,800 a year; whole-rule cost US$4.2–5.8M a year; industry claimed over US$100M; one company put a weekly SCADA review at US$52,000 a year | [74 FR 63310](https://www.govinfo.gov/content/pkg/FR-2009-12-03/pdf/E9-28469.pdf) | 2009-12-03 / 2026-12-19 | Primary; 17 years old; cost figures are contested estimates; the monthly scaling is my arithmetic |
| R05. Crestwood final order: findings under 195.446(c)(3), (c)(4), (e)(2)–(e)(5), (h)(1); fine US$41,200 on items 1 and 2 only; (e)(2) review "not completed" at inspection; maximum US$266,015 per violation per day | [PHMSA CPF 3-2024-020-NOPV](https://primis.phmsa.dot.gov/enforcement-documents/32024020NOPV/32024020NOPV_Final%20Order_10102024_(21-199489).pdf) | 2024-10-10 / 2026-12-19 | Primary enforcement record; one case |
| R06. Colonial Pipeline: 7 items citing 195.446(a), (c)(3), (c)(4), (e)(2); proposed US$986,400, assessed US$948,400; closed 2024-04-09 | [PHMSA case 32022026NOPV](https://primis.phmsa.dot.gov/enforcement-data/case/32022026NOPV) | 2024-04-09 / 2026-12-19 | Primary case summary; penalty split by item not checked |
| R07. 86 gas and 175 liquid control-room compliance actions, 2012 to July 2025; (e) findings centre on review detail, monthly-review documentation and deficiency closure; DOT memo of 2025-07-17 makes control rooms a priority | [McGaughey, Alabama PSC seminar](https://psc.alabama.gov/wp-content/uploads/2025/12/Wally-McGaughey-Alabama-2025-CRM-PHMSAs-Focus-Going-Forward.pdf) | 2025-12-01 / 2026-12-19 | Consultant's slides summarising PHMSA data; not PHMSA's own table; per-year rate is my arithmetic |
| R08. PHMSA lists 192.631(e)(2) and 195.446(e)(2) as citable items, but the case tables did not load | [PHMSA cited-regulation page](https://primis.phmsa.dot.gov/enforcement-data/cited-reg/195446e2) | Data as of 2026-12-02 / 2026-12-19 | Primary; count not obtained |
| R09. No practitioner account of hours or cost for the monthly review was found | [Notes, sections 4 and 9](../sources/2026-12-19-vet-regulated-alarm-review-verdict-notes/notes.md) | 2026-12-19 | No-result search; absence is not proof |
| R10. ProcessVue Analyser: reports based on ISA-18.2, API-1167, IEC 62682 and EEMUA 191; scheduled daily, weekly or monthly; flags chattering and stale alarms; no AI mentioned | [AVEVA ecosystem page](https://aveva.com/en/connect-experience/connect-ecosystem/processvue-analyser) | n.d. / 2026-12-19 | Vendor page, opened |
| R11. Hexagon PAS automates alarm reporting and metrics; CygNet Alarm Manager targets 195.446(e) and 192.631(e); ABB ran alarm analysis for a pipeline and cut nuisance impact by 50% | [Hexagon](https://hexagon.com/products/pas-plantstate-integrity); [Weatherford](https://www.weatherford.com/getattachment/347f88d8-f019-404c-b336-966ba43658f9/WESC2017-CygNet-Alarm-Manager.pdf?lang=en-US); [ABB](https://new.abb.com/oil-and-gas/case-studies/refining-and-chemicals/continuous-improvement-of-pipeline-alarm-system) | 2017 to n.d. / 2026-12-19 | Search snippets only; pages failed to open; vendor claims |
| R12. Emerson Ovation Alarm Insight Agent classifies chattering, stale and duplicate alarms, runs proprietary LLMs on on-premises GPUs inside closed networks, subscription licensing | [Emerson product sheet](https://www.emerson.com/is/content/emerson/en/systems-and-software/ovation-distributed-control-systems/documents/PWS_011280-Ovation-AI-Alarm-Insight-Agent.pdf) | ©2026, file dated 2026-07-22 / 2026-12-19 | Vendor sheet, opened; power and water system, not pipeline SCADA; no accuracy data |
| R13. TSA directive requires IT/OT segmentation, a list of external OT connections and auditing of off-baseline OT communications; no cloud ban | [TSA SD Pipeline-2021-02E](https://tsa.gov/sites/default/files/tsa-security-directive-pipeline-2021-02e-and-memo-508c.pdf) | 2024-07-26 / 2026-12-19 | Primary, opened; later renewal not confirmed |
| R14. Texas regulator expects "Monthly Alarm Analysis" and "Alarm Deficiency Resolution" and points to API 1167 | [Texas RRC slides](https://rrc.texas.gov/media/wogevnsu/control-room-management-mark-herrin.pdf) | 2025-07 / 2026-12-19 | State regulator training slides, opened |
| R15. Veeva Deviation Agent writes investigation and CAPA summaries and answers questions; up to 10 related records and 5,000 characters; no classification | [Veeva Vault help](https://quality.veevavault.help/en/gr/1006460/index.md) | n.d. / 2026-12-19 | Vendor documentation, opened; release date not stated |
| R16. Honeywell TrackWise AI suggests type, severity and reportability and claims to cover deviations | [Honeywell](https://www.honeywell.com/us/en/process-automation-technology/solutions/trackwise/ai-enabled-quality) | n.d. / 2026-12-19 | Search snippet only; vendor claim |
| R17. Annex 22 not final: about 1,300 comments, final expected by end of 2026; June 2026 workshop favoured a risk-based approach without authorising generative or adaptive models in critical uses | [EMA/HMA summary](https://www.ema.europa.eu/en/documents/minutes/summary-notes-meeting-hma-ema-group-focused-ai-industry-stakeholders-february-2026_en.pdf) | 2026-02 / 2026-12-19 | Search snippets only; workshop commentary source not opened |
| R18. Dragos EmberAI supports alert triage, runs inside the customer's Dragos deployment, generally available | [SiliconANGLE](https://siliconangle.com/2026/06/23/new-dragos-ai-assistant-emberai-targets-ot-security-skills-gap/) | 2026-06-23 / 2026-12-19 | Trade press on a vendor launch, opened; air-gapped use not stated |
| R19. Nozomi Vantage IQ offers AI-guided triage on a "secure LLM" | [Nozomi press release](https://www.nozominetworks.com/press-release/nozomi-networks-unleashes-vantage-iq-the-worlds-first-private-ot-iot-cybersecurity-assistant) | 2026-01-15 / 2026-12-19 | Vendor release, opened; deployment model not stated |
| R20. Claroty Claire is an AI security agent that prioritises and orchestrates remediation | [Help Net Security](https://www.helpnetsecurity.com/2026/05/29/claroty-claire/) | 2026-05-29 / 2026-12-19 | Trade press, opened; triage claim is from a Claroty blog snippet; deployment not stated |
| R21. Food-safety vendors auto-create corrective-action records on a limit breach | [OxMaint](https://oxmaint.com/industries/food-manufacturing/haccp-ccp-deviation-corrective-action-work-order-cmms) | n.d. / 2026-12-19 | Search snippet only; vendor marketing; major incumbents not found |

## Implications

All opinion.

- The source report's first recommended candidate should not go onto the list in its current form. Its two other candidates are unaffected by this report.
- The "regulated duty to document the decision" pattern needs a tighter test: the rule must demand judgment, not a list, and the regulator must fine for getting it wrong.
- If the five calls pass, write an idea record for the reshaped liquid-pipeline version and re-score.
- If they fail, the signed ledger survives only as a component inside ideas 1 and 3.

## Open questions

- How many hours does the monthly review take, and who does it?
- How many (e)(2) citations has PHMSA issued, and with what penalties?
- How many liquid operators and control rooms exist today?
- Do AVEVA, CygNet or Emerson pipeline SCADA products plan AI alarm classification?
- Has TSA replaced directive 02E, and does the successor change data-export rules?
- Do Dragos, Nozomi or Claroty AI features work fully air-gapped?
