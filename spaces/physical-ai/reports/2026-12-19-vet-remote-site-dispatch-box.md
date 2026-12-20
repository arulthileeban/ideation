# Remote-site dispatch box does not survive vetting: a verdict made on site cannot reach the dispatcher during an outage, and cloud platforms already make the call when the link is up

- **Space:** Physical AI
- **Date:** 2026-12-19
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict (opinion): do not add to the potential-ideas list.** The reason for running locally does not hold. The dispatcher is off site, so a verdict made during a comms outage cannot be delivered until the link returns, and by then the data logger has backfilled the cloud [S13, S17].
- **Existing rules already cover the outage case.** Solar platforms rank an inverter comms alert at the bottom (impact 1 of 9) because the plant keeps producing [S08]. Wastewater practice ranks comms loss high because the station's status is unknown [S23]. Neither needs a model.
- **Incumbents own the decision when the link is up.** Omnidian says it diagnoses comms failures "without a site visit" and runs more than 6 GW [S02, S03]. Power Factors suppresses no-impact events and turns events into work orders [S07]. ChargerHelp and Telstra do the same for chargers and towers [S26, S29].
- **The pain is real but only vendors have measured it.** No independent source gives the share of unnecessary truck rolls for solar, water or towers. The 6.06 rolls per MW "benchmark" appears to come from one cooperative comparison [S01, S02, S16].
- **Wastewater adds liability the source report missed.** Overflows are prohibited without a permit, and the federal maximum is US$68,445 per day per violation. Design standards require alarms to be sent to a person, not held on site [S18, S20, S21].

## Question

Can a third party earn money with a small edge box at unstaffed remote sites that runs a local decision model, decides "truck roll, remote reset or wait" from local telemetry, and writes a signed verdict record? The brief was adversarial: try to kill the idea with evidence gathered today.

The idea is row C2 of the [decision-model opportunities report](2026-12-19-decision-model-opportunities.md). Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md). Queries and raw findings are in the [working notes](../sources/2026-12-19-vet-remote-site-dispatch-box-notes/notes.md).

## Findings

### 1. Method and limits

- Desk research only, one session, about 40 web searches and about 35 page reads. No operator or vendor was interviewed.
- Pages were read through a summarising fetch tool. Five PDFs were converted to text and read directly [S08, S12, S17, S18, S25].
- Items seen only in search summaries are marked "snippet" in the Evidence table.
- "Not found" means not found in this search, not proven absent.
- Not read individually: Sensaphone, Ovarro, Trimble Unity, Aquarius, Raycatch, 60Hertz, Arbox and Enphase fleet tools.

### 2. The reason to run locally fails

The pitch is that central monitoring is blind during comms faults. That is true, but it does not make a local verdict useful.

- **The verdict has nowhere to go.** The person who sends the truck is off site. With the link down, the box cannot tell them anything.
- **A second link is a different product.** If the box carries its own backup modem, the value is the backup path, which is a commodity.
- **The data arrives anyway.** Data loggers keep readings during an outage and forward them when the link returns [S13]. The cloud can then make the same call with more context: weather, similar sites and history.
- **Outages are long enough to matter, but that does not help.** One gateway vendor calls outages "a recurring operating condition" and says restoring a link takes "hours to over a week" [S13]. For that whole time the box's verdict stays on the box.

What sites do during an outage today:

| Site | What keeps running | How the comms alert is ranked | Source |
|---|---|---|---|
| Solar plant | The plant keeps producing | Low. SolarEdge gives an inverter comms issue an impact of about 1, on a scale that tops out at 9 | [S08] |
| Lift station | Pump control is local and keeps running | High. "SCADA blind — station status unknown" | [S17, S23] |
| Telecom tower | Site controllers act on their own on power loss | Not researched | [S27] |

Both rankings are rules, and both are already shipped. A model on site would not change either one (opinion).

The one local action that does help is automatic recovery, such as power-cycling a modem. That is a watchdog rule. Site controllers already script it [S17, S27].

### 3. Incumbents: the decision is owned when the link is up

| Sector | Vendor | What it already does | Source |
|---|---|---|---|
| Solar | Omnidian | Diagnoses comms failures, shade and soiling "without a site visit"; removes "up to 90%" of nuisance alerts; software plus a 24/7 team; more than 6 GW | [S01–S03] |
| Solar | Power Factors | Suppresses events with no impact; creates an event-aware work order; schedulers compare loss rate with truck cost | [S05–S07] |
| Solar | SolarEdge | Computes an impact value for every alert from energy loss or risk | [S08] |
| Solar | Invertix, Areg.AI | Agents classify alarms in real time and draft work orders; a human approves | [S11] |
| Wastewater | Mission Communications | Managed RTU and cloud SCADA for more than 2,800 utilities; thresholds set in the portal; comms-fail alarm built in | [S17] |
| Wastewater | Samotics (Siemens), Xylem | Clog detection from motor current; pumps with built-in logic | [S30] |
| Towers | Telstra InfraCo | Its own AI on power and site telemetry cut reactive truck rolls by 10% on about 25,000 a year | [S26] |
| Towers | Asentria, DPS Telecom | On-site controllers with scripting or derived-alarm logic | [S27] |
| EV chargers | ChargerHelp, InCharge | AI diagnostics, remote-first resolution and scoped dispatch; InCharge claims up to 80% resolved without a truck | [S29] |

- One search summary reports an Omnidian case study where 0.8% of 189,610 issues needed a truck. The page could not be located, so this is unverified [S04].
- No vendor was found selling an on-site model that decides dispatch. Given section 2, the likely reason is that it adds nothing over the cloud version (opinion).

### 4. The decision: part rule, part judgment, and the judgment needs fleet data

- **The dispatch step is arithmetic.** Power Factors frames it as truck-roll cost divided by daily lost revenue, after safety [S05].
- **The cause step needs judgment.** An offline inverter may be a comms fault, a failed restart, overheating or a board failure, and each needs a different action [S06]. A contractor says monitoring "cannot interpret root causes" and that comms failures are a significant share of daily alerts [S09].
- **A general model does this badly without the operator's logs.** kWh Analytics found an untrained language model misclassified 15–25% of common power-loss events, including communication loss. Fine-tuning on more than 8,000 O&M log points fixed much of it [S10].
- **So the judgment sits with whoever holds the logs and the fleet view.** That is the monitoring platform or the O&M provider, not a box at one site (opinion).

### 5. Truck rolls: only vendor numbers exist

- Omnidian: 6.06 rolls per MW-year against its own 2.37, at US$950 a roll. The page's arithmetic does not add up [S01].
- The 6.06 figure is described elsewhere on Omnidian's site as from "a commercial portfolio analysis", with the 60% reduction sourced to the Amicus O&M Cooperative [S02]. It is not an industry dataset.
- Power Factors' example read today uses US$400 a roll [S05].
- NREL's O&M cost model and Sandia's ticket studies give no share of unnecessary or no-fault-found visits [S12, S16].
- Wastewater: vendor case studies report a 75% drop in overtime callout cost and the end of twice-weekly false alarms, each after a normal telemetry upgrade [S24].
- Towers: Telstra's crews were sent to sites where power had already come back [S26].

The pattern in the water and tower cases is that the waste was removed by buying existing tools (opinion).

### 6. The three conditions from the earlier round

| Condition | Result | Why |
|---|---|---|
| A real decision that needs judgment | Partly | Cause classification needs judgment [S06, S10]; the dispatch step and the outage case are rules [S05, S08, S23] |
| Inputs available to a third party | Partly | Inverters expose local SunSpec or API data [S14]; weather, peer sites and work-order history sit in the platform; Mission is a closed managed service [S17] |
| Payer losing money with today's tools | Weak | The gap between 6.06 and 2.37 is between operators with and without existing tools [S01]; water case studies show standard upgrades fix it [S24] |

### 7. Buyer and price

- **Solar O&M providers** work on thin contracts. Wood Mackenzie put utility-scale O&M at US$7.90 per kW-year in 2022; a vendor blog puts commercial contracts at US$15–25 per kW-year (snippets) [S15]. A 500 kW site earns the provider roughly US$4,000–12,500 a year (estimate).
- **Asset owners** buy an outcome from Omnidian or a platform seat from Power Factors, not site hardware [S02, S07].
- **Small wastewater utilities** buy a managed RTU with an annual fee [S17]. State revolving funds pay for SCADA and telemetry, usually inside a larger capital project; 179 such projects were funded in 2013–2023, almost half in small communities [S25]. Whether a subscription qualifies was not established.
- No purchase of a third-party dispatch-decision product was found in any of the three sectors.

### 8. Economics (estimate, mine)

| Step | Figure |
|---|---|
| Truck spend at a legacy operator | 6.06 × US$950 ≈ US$5,757 per MW-year (vendor figures) [S01] |
| Assumed saving from the box, 10–20% of rolls | US$575–1,150 per MW-year |
| Per commercial site of 0.3–1 MW | US$170–1,150 per site-year |
| Vendor share at 20–30% | about US$35–350 per site-year |

- Fitting the box needs a site visit, which costs about one truck roll [S01].
- At a best-in-class operator the saving is less than half of this, because it already rolls 2.37 times per MW-year [S01].
- **Market size:** not estimated. No sourced count of commercial solar sites or lift stations was found [S31]. The US had 158,500 towers and 254,850 macrocell sites at end 2025 [S28]. At US$35–350 per site-year, 100,000 sites would be US$3.5–35M a year (assumption, for scale only).

### 9. Labels

- Work orders exist, but as free text. Sandia needed topic models to sort 55,000 records [S12]. kWh Analytics needed more than 8,000 labelled log points [S10].
- The labels belong to O&M providers and platforms, the same parties that would compete.
- "Wait" has no label. If no truck is sent, nobody records whether a visit would have found a fault (opinion).
- Water utility records are inconsistent in at least one city audit (snippet) [S32].

### 10. Regulation and liability, checked against primary text

- **Alarms must reach a person.** The Ten States Standards (2014), section 46, say pumping-station alarm systems "shall transmit and identify alarm conditions" to a facility staffed 24 hours, or to offices and the responsible person's home [S18]. Illinois and Oklahoma follow the same pattern (snippets) [S19]. A box may add advice, but it cannot hold an alarm back (my reading; not legal advice).
- **Overflows are prohibited.** EPA: "SSOs are prohibited unless authorized by a NPDES permit", with at least 23,000–75,000 a year [S20].
- **Penalties.** The maximum under 33 U.S.C. 1319(d) is US$68,445 per day per violation for penalties assessed from 2025-01-08 [S21]. Actual settlements seen were US$30,000 to US$563,000 plus required works (snippets) [S22].
- **Who carries it.** The permit holder is liable, and a signed "wait" verdict before an overflow would be evidence against it (opinion). This is the same "evidence cuts both ways" risk recorded for idea 1 in [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md).
- **No rule asks for a signed dispatch record** in solar, water or towers (not found).

The source report rated C2's risk as "a miss costs lost kWh, not safety". That holds for solar only.

### 11. Scorecard

For solar O&M providers and small wastewater utilities, unnecessary site visits cause truck-roll and overtime cost during alarm response. Today they use monitoring platforms, managed RTUs, rules and human schedulers. The proposal is an on-site decision box with a signed record.

| Criterion | Assessment | Evidence / date | Confidence |
|---|---|---|---|
| Pain and frequency | 3. Truck rolls recur and cost hundreds of dollars each, but the unnecessary share is unmeasured outside vendor pages | S01, S05, S09, S16, S24, S26; desk research, 2026-12-19 | Low: vendor figures only; no interviews |
| Buyer and budget | 2. Buyers exist but buy outcomes or managed services; no purchase of this product found | S02, S07, S15, S17, S25; desk research, 2026-12-19 | Low to medium: consistent across three sectors; no buyer asked |
| Product advantage | 1. The local verdict cannot be delivered during an outage; with the link up, the cloud has more context | S02, S08, S10, S13, S23; vendor documents and reasoning, 2026-12-19 | Medium: the logic is simple and the documents agree; no field test |
| Acquisition and distribution | 2. The channels are the incumbents that already own the decision | S02, S07, S17, S29; desk research, 2026-12-19 | Low: channel interest untested |
| Economics | U. Estimate only: about US$35–350 per site-year, against an install visit | S01, S15; estimate, 2026-12-19 | Low: built on vendor figures and an assumed saving |
| Feasibility and delivery | 2. Per-site device mapping, closed RTU services, free-text labels held by competitors, overflow liability | S10, S12, S14, S17, S18, S21; desk research, 2026-12-19 | Low to medium |
| Repeat demand and expansion | U | None | No evidence |
| Founder advantage | U | No founder evidence in the repo for solar O&M, water telemetry or tower operations | No evidence |

Scores are not summed. Three dimensions are unknown.

### 12. Critical risk and next test

**Critical risk:** the local-inference premise is wrong in use. A dispatch verdict only has value when it reaches an off-site dispatcher, so the outage case gives a site box no advantage, and outside outages the monitoring platforms already decide with more data.

**Next test (only if the owner wants to keep the idea alive):** get six months of alerts and work orders from one commercial solar O&M provider that does not use Omnidian, within three weeks. Tag each truck roll: was it avoidable, and did the deciding data exist only on site during a comms outage?

| | Threshold (set in advance) |
|---|---|
| Pass | At least 15% of truck rolls were avoidable, and at least half of those could only have been avoided with on-site data that never reached the cloud, even after backfill |
| Kill | Fewer than 5% of truck rolls fall in a comms-outage window; or backfilled data would have been enough for most avoidable rolls; or no provider will share the export |
| Side check | Three calls with small wastewater superintendents: would they accept "wait" advice on a lift-station alarm? Kill the water wedge if none would |

### 13. Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS.md.** The idea fails the same way as the earlier three: incumbents own the decision. It also fails on its own premise in section 2.

- Do not fold it into an existing idea. No payer was found for the signed record here.
- A cloud-side dispatch triage tool for small O&M firms would be a different idea. It would compete directly with Omnidian, Power Factors and the 2026 agent startups [S02, S07, S11], so it is not recommended either.

No DECISIONS.md entry is proposed, because the idea was never on the list.

### 14. Check of the source report's claims

| Source-report claim | Result | Note |
|---|---|---|
| D53: Omnidian 6.06 rolls per MW-year at US$950, own 2.37, arithmetic inconsistent | Confirmed, with a correction | The "industry benchmark" appears to be one cooperative comparison [S01, S02] |
| D53: Power Factors' worked example uses a US$1,500 roll | Not confirmed | Today's read of the page found a US$400 example; the read was a summary, so the US$1,500 example may also be there [S05] |
| Section 7: central systems are blind during comms faults, so the decision must be local | Corrected | Blindness is real; the local verdict still cannot reach the dispatcher [S08, S13, S23] |
| Table C: regulatory hook "none for solar; overflow rules not researched" | Researched | Alarm-transmission standards and Clean Water Act penalties apply to lift stations [S18–S21] |
| Section 7: "a miss costs lost kWh, not safety" | Corrected for wastewater | A missed lift-station fault can be a prohibited overflow [S20, S21] |
| Notes: comms and config failures cause many solar alerts (Solar Power World) | Confirmed | No number is given [S09] |
| D59: EPA workforce figure; Sensaphone case study | Not re-read | Taken as given |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| S01. Omnidian states an "industry benchmark" of 6.06 truck rolls per MW per year, US$950 per roll and its own average of 2.37. Stated savings do not match the inputs. It filters alerts with machine learning, live weather and a 24/7 team. No false-alarm rate is given | [Omnidian](https://www.omnidian.com/insights/5-big-issues-facing-ci-solar-developers/) | Page © 2025 / 2026-12-19 | Vendor; benchmark unsourced on the page |
| S02. Omnidian says comms failures, shade and soiling can be diagnosed "without a site visit" and that it removes "up to 90% of nuisance alerts". It calls 6.06 the average "in a commercial portfolio analysis" and sources a 60% truck-roll reduction to the Amicus O&M Cooperative | [Omnidian commercial](https://www.omnidian.com/solutions/commercial-solar/); [Omnidian uptime page](https://www.omnidian.com/increase-uptime-decrease-opex/) | Pages © 2025 / 2026-12-19 | Vendor claims; link between 6.06 and Amicus is my inference |
| S03. Omnidian covers more than 6 GW of solar and 3 GWh of storage; its CEO says remote diagnosis lets it "avoid truck rolls when we don't need to roll a truck" | [pv magazine USA](https://pv-magazine-usa.com/2026/10/15/omnidian-celebrates-its-10-year-anniversary-looks-to-the-future-with-a-new-offering/) | 2026-10-15 / 2026-12-19 | Trade press quoting the company |
| S04. An Omnidian case study is summarised as 1,227 commercial systems, 189,610 issues, 1,476 corrective truck rolls and 0.8% of issues needing a truck | [Omnidian site](https://www.omnidian.com/solutions/commercial-solar/) (page with these figures not located) | n.d. / 2026-12-19 | Snippet only; unverified |
| S05. Power Factors frames dispatch as truck-roll cost divided by daily lost revenue, after safety; its example uses US$400 a roll; schedulers decide | [Power Factors](https://www.powerfactors.com/blog/the-10-things-you-need-to-know-to-de-risk-solar-om-4-know-your-break-even-truck-roll-cost) | 2018-08-14 / 2026-12-19 | Vendor blog; read through a summary |
| S06. An offline inverter may be a comms fault, failed restart, overheating or board failure, and "the action required ... is different in each case" | [Power Factors](https://www.powerfactors.com/blog/diagnostic-analytics-solar) | 2022-09-29 / 2026-12-19 | Vendor blog |
| S07. Power Factors suppresses events without impact and generates an event-aware work order from an event | [Power Factors field service](https://www.powerfactors.com/unity/field-service-management) | n.d. / 2026-12-19 | Snippet; vendor |
| S08. SolarEdge computes an impact value per alert. An inverter communication issue "is not likely to affect its production" and gets a low value, for example 1; the maximum is 9 | [SolarEdge application note v1.3](https://knowledge-center.solaredge.com/sites/kc/files/se-alerts-prioritization-using-the-impact-indicator-application-note-row.pdf) | 2023-11 / 2026-12-19 | Vendor document, read directly |
| S09. A contractor writes that DAS comms failures are "a significant share of daily alerts", that equipment alerts are often symptoms of comms or config failures, and that monitoring "cannot interpret root causes". No numbers | [Solar Power World](https://www.solarpowerworldonline.com/2026/02/in-a-world-of-ai-real-life-technicians-are-most-important-element-in-solar-om/) | 2026-02 / 2026-12-19 | Contributed article by a service contractor |
| S10. An untrained language model misclassified 15–25% of common power-loss events such as curtailment, communication loss and maintenance; fine-tuning on more than 8,000 O&M log points improved it | [PV Tech on kWh Analytics](https://www.pv-tech.org/kwh-analytics-cybersecurity-ai-underperformance-trump) | 2025-06-10 / 2026-12-19 | Trade press on an insurer's report; report not read |
| S11. Invertix agents classify alarms in real time with "Decision and execution = human"; Areg.AI runs detection through work order to operator-approved dispatch. Neither mentions on-site processing | [pv magazine](https://www.pv-magazine.com/2026/06/01/ai-platforms-split-on-how-far-to-push-solar-om-automation/) | 2026-06-01 / 2026-12-19 | Trade press; company claims |
| S12. Sandia and NREL analysed 55,000 maintenance records from 800+ sites with machine learning; communications is among the most-discussed inverter subsystems. Tickets are free text. No no-fault-found share is reported | [OSTI record](https://www.osti.gov/pages/biblio/1811161-machine-learning-evaluation-maintenance-records-common-failure-modes-pv-inverters); [Sandia deck](https://www.osti.gov/servlets/purl/1767382) | 2020 / 2026-12-19 | Paper details from snippet; deck read directly, partly garbled |
| S13. AlsoEnergy's PowerLogger keeps data during a network interruption and forwards it later. HMS Networks recommends store-and-forward at the edge, calls outages "a recurring operating condition" and says restoring a link takes "hours to over a week" | [Solar Power World](https://www.solarpowerworldonline.com/2017/05/alsoenergy-introduces-new-interactive-datalogger-commercial-pv-projects/); [Smart Water Magazine](https://smartwatermagazine.com/news/hms-networks/why-your-scada-system-is-losing-data-and-what-to-do-about-it) | 2017-05; 2026-08-05 / 2026-12-19 | First is snippet; second is vendor content |
| S14. SolarEdge inverters expose SunSpec data to a local device; Fronius offers a local API | [SolarEdge SunSpec note](https://knowledge-center.solaredge.com/sites/kc/files/sunspec-implementation-technical-note.pdf); [Fronius](https://www.fronius.com/en/solarweb-query-api) | n.d. / 2026-12-19 | Snippets; vendor |
| S15. US utility-scale O&M contracts averaged US$7.90 per kW-year in 2022; a vendor blog puts commercial contracts at US$15–25 per kW-year | [pv magazine](https://www.pv-magazine.com/2023/10/04/us-solar-om-contract-prices-averaged-7-90-kw-in-2022-says-woodmac/); [Surge PV](https://www.surgepv.com/blog/solar-om-business-guide) | 2023-10-04; n.d. / 2026-12-19 | Snippets; second is vendor marketing |
| S16. NREL's PV O&M cost model builds cost from service frequency and cost; no share of unnecessary truck rolls was found in it | [NREL](https://nrel.gov/docs/fy20osti/74840.pdf) | 2020 / 2026-12-19 | Snippet; absence finding |
| S17. Mission RTUs have digital and analog alarm inputs with thresholds set in the web portal, remotely controlled relays, and relay behaviour on communication failure set to "Deenergize or No Change". The M110 has a built-in comms-fail alarm. More than 2,800 utilities use Mission RTUs | [MyDro manual](https://www.123mc.com/wp-content/uploads/2021/09/MyDroManual2109.pdf); [Mission M110](https://www.123mc.com/m110.asp); [WaterWorld](https://www.waterworld.com/home/article/16190193/purpose-built-rtus-for-water-wastewater) | 2021-09; n.d. / 2026-12-19 | Manual read directly; other two snippets, vendor |
| S18. Ten States Standards section 46: pumping-station alarm systems "shall transmit and identify alarm conditions to a municipal facility that is staffed 24 hours a day", or to offices and the responsible person's home. Section 47.1: the aim is to prevent discharge of raw wastewater | [Ten States Standards, NY DEC copy](https://extapps.dec.ny.gov/fs/projects/spdes/TenStateStrdsWastewater.pdf) | 2014 edition / 2026-12-19 | Primary standard, read directly; adoption varies by state |
| S19. Illinois requires pumping-station alarms telemetered to a facility staffed 24 hours; Oklahoma requires warning before an overflow occurs | [Illinois 35 IAC 370.440](https://www.ilga.gov/ftp/JCAR/AdminCode/035/035003700D04400R.html); [Oklahoma OAC 252:656-7-4](https://regulations.justia.com/states/oklahoma/title-252/chapter-656/subchapter-7/section-252-656-7-4/) | n.d. / 2026-12-19 | Snippets; pages would not open |
| S20. EPA estimates "at least 23,000 - 75,000 SSOs per year" and says "SSOs are prohibited unless authorized by a NPDES permit" | [EPA](https://www.epa.gov/npdes/sanitary-sewer-overflows-ssos) | Updated 2026-04-13 / 2026-12-19 | Agency page |
| S21. The maximum civil penalty under 33 U.S.C. 1319(d) is US$68,445 per day per violation for penalties assessed on or after 2025-01-08 | [Federal Register](https://www.govinfo.gov/content/pkg/FR-2025-01-08/html/2025-00206.htm) | 2025-01-08 / 2026-12-19 | Primary; a 2026 adjustment was not checked |
| S22. Overflow settlements: Tyler, Texas US$563,000; Bucks County US$450,000; Cahokia Heights US$30,000 plus about US$30M of works | [EPA Tyler](https://www.epa.gov/node/166793); [DOJ Bucks County](https://www.justice.gov/archives/opa/pr/federal-state-clean-water-act-settlement-resolves-sewer-overflow-violations-bucks-county); [DOJ Cahokia Heights](https://www.justice.gov/opa/pr/justice-department-and-epa-announce-settlement-cahokia-heights-illinois-improper-operation) | Various / 2026-12-19 | Snippets; Tyler URL not confirmed; none tied to an alarm failure |
| S23. A lift-station response checklist ranks communication loss "Treat as high" with "SCADA blind — station status unknown", and has the operator confirm the alarm is real in the first 15 minutes | [Oxmaint](https://oxmaint.com/industries/government/wastewater-lift-station-alarm-response-checklist) | 2026-06-24 / 2026-12-19 | Vendor content; not a utility procedure |
| S24. After telemetry upgrades, one district reported a 75% drop in overtime callout cost, and Lowndes County ended about two false alarms a week | [WWD / XiO](https://www.wwdmag.com/channel/casestudies/scada-upgrade-helps-community-services-district-gain-control-ii-while-reducing); [WWD / Xylem](https://www.wwdmag.com/collection-systems/article/10938583/xylem-inc-lowndes-county-utilitys-wastewater-system) | n.d. / 2026-12-19 | Snippets; vendor case studies |
| S25. The Clean Water State Revolving Fund financed 179 intelligent-technology projects in 2013–2023, almost half in small communities; SCADA and telemetry "can often be implemented as part of a larger improvement project" | [EPA](https://www.epa.gov/system/files/documents/2024-04/cwsrf-intelligent-water-systems.pdf) | 2024-04 / 2026-12-19 | Agency brief, read directly; subscription eligibility not stated |
| S26. Telstra InfraCo runs about 25,000 truck rolls a year; AI on power and site telemetry cut reactive rolls by 10%; crews had been sent where power restored itself | [itnews](https://www.itnews.com.au/news/telstra-infraco-trials-ai-to-reduce-reactive-truck-rolls-for-power-issues-617456) | 2025-05-27 / 2026-12-19 | Trade press quoting the CEO; builder and location of processing not stated |
| S27. Asentria SiteBoss is a site controller with on-board scripting that acts on its own on AC loss; DPS uses menu-set "Derived Alarm" logic; one DPS client cut after-hours callouts by over 75% | [Asentria](https://asentria.com/siteboss/); [DPS comparison](https://www.dpstele.com/blog/dps-telecom-vs-asentria-siteboss.php); [DPS tower monitoring](https://www.dpstele.com/network-monitoring/remote-cell-tower-monitoring.php) | n.d. / 2026-12-19 | First two snippets; all vendor |
| S28. The US had 158,500 purpose-built towers and 254,850 macrocell sites at end 2025 | [WIA](https://wia.org/wireless-infrastructure-by-the-numbers-2025-key-statistics/) | 2026-03-18 / 2026-12-19 | Industry association |
| S29. ChargerHelp sells "AI Diagnostics", "Remote-First Resolution" and "Intelligent Dispatch"; InCharge claims up to 80% of issues resolved without a truck roll | [ChargerHelp](https://www.chargerhelp.com/?p=736); [InCharge](https://inchargeus.com/remote-diagnostics-a-game-changer-for-faster-resolutions-in-ev-charging/) | n.d. / 2026-12-19 | Vendor; InCharge is snippet |
| S30. Samotics detects pump clogging from motor electrical signals, used at Yorkshire Water; Xylem sells pumps with built-in intelligence | [Siemens / Samotics](https://assets.new.siemens.com/siemens/assets/api/uuid:e67260e8-81a1-4657-a419-063b79ffc706/automated-clogging-feature-explainer.pdf); [Xylem](https://www.xylem.com/en-tj/resources/blog-posts/lets-solve-water/smart-pumps-power-wastewater-evolution/) | n.d. / 2026-12-19 | Snippets; vendor |
| S31. No official US count of lift stations was found; one dated summary cites 100,000 major pumping stations | [vLex summary](https://law-journals-books.vlex.com/vid/sic-sewerage-systems-52085852) | Mid-2000s / 2026-12-19 | Snippet; unsourced; absence finding |
| S32. A Phoenix audit found water-maintenance work-order records too inconsistent to conclude whether policy was met | [City of Phoenix audit](https://phoenix.gov/auditorsite/Documents/Water%20Distribution%20System%20Maintenance.pdf) | n.d. / 2026-12-19 | Snippet; one city |

## Implications

- The lesson from the earlier round holds a fourth time: where a monitoring platform already sees the data, it owns the decision.
- "The link fails when it matters" is not by itself a reason for local inference. The test is whether the decision's consumer is also on site. Here it is not. This should be applied to rows G2 (on-charger fault verdict) and C1 (substation DGA triage) in the source report before more work on them (opinion).
- The source report's risk rating for C2 should not be reused for wastewater.

## Open questions

- What share of truck rolls at a mid-size commercial O&M provider are unnecessary? No independent figure exists.
- Does the Omnidian case study with 0.8% of issues needing a truck exist as summarised?
- Would any small utility accept "wait" advice on a lift-station alarm?
- Is there a site type where the decision's consumer is on site during the outage, such as a staffed but disconnected facility? That would be a different idea.
