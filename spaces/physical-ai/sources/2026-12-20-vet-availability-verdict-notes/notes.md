# Working notes: vet of the neutral availability verdict for self-scored energy-asset contracts

- **Date:** 2026-12-20
- **For:** [report](../../reports/2026-12-20-vet-availability-verdict.md)
- **Idea source:** [hunter notes, round 3](../2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md), row 29, filter row 14 and top pick 1.
- **Scope rule:** model accuracy out of scope by instruction. No buyer interviewed, no vendor demo, no model run.

## Method and marks

- `[F]` I fetched and read the page or PDF. PDFs that WebFetch returned as binary were copied to the session scratchpad and converted with `pdftotext`. They were read locally and nothing was executed.
- `[F-agent]` A research sub-agent in this vetting fetched and read the page. I re-read the SCPPA template and the Clifford Chance briefing from its text extracts, and spot-checked Natural Power, Clir, Siemens Gamesa Wind Dialogue and the volytica op-ed myself. The rest are taken from the sub-agent's report.
- `[S]` Search-result snippet or search-tool summary only.
- `[I]` Internal repo document.
- Two research sub-agents ran in parallel:
  - A: legal, commercial and dispute evidence.
  - B: incumbents other than Clir, Power Factors and Natural Power.

  I ran data access, the IEC information model, rule-versus-judgement, Power Factors, Clir, market size and pricing myself.
- An earlier batch of my own searches in this run was lost to a context reset. Its results are not cited. The checks that mattered were re-run and are listed below.
- No personal information went into any search.

## Queries run (by me, re-run after the reset)

1. Power Factors contractual availability downtime classification wind OEM warranty Drive Bazefield
2. IEC 61400-26-1 information categories (information available, operative, non-operative, technical standby, out of environmental specification, force majeure)
3. EU Data Act wind turbine operators access SCADA data OEM 2026 "Daten stärken Wind"
4. wind farm owner access OEM SCADA alarm log status codes full service agreement data restriction availability verification
5. Power Factors Greenbyte "contractual availability" wind downtime allocation IEC 61400-26
6. Bazefield availability contracts wind "contractual availability" calculation module
7. Greenbyte Energy Cloud "contractual availability" wind turbine downtime categorization
8. 2026 launch AI "contractual availability" wind OEM validation platform owners
9. GWEC Global Wind Report 2026 total installed wind capacity end of 2025
10. Siemens Gamesa GE Vernova Nordex GW under service fleet 2025
11. Vestas annual report 2025 GW under service, service order backlog, contract duration
12. global battery energy storage installed capacity end 2025 (BNEF)
13. renewable asset performance management software price per MW per year
14. ACCURE BESS availability over-reported
15. lender's technical advisor operations phase monitoring, availability guarantee verification

Sub-agent A ran about 40 searches and fetches. Sub-agent B ran about 45. Their queries covered:
- Taylor Wessing and Legal500 on the German cases;
- Ashurst Perkins Coie;
- the SCPPA template and Q&A;
- the Vestas–MGE SEC exhibit;
- Clifford Chance, Entergy, POWER, Foley, DWT, BWE, ESCA, Fluence–Diablo, Vineyard Wind and ICC statistics;
- vendor pages for Nispera, Avathon, WindDeep, Delfos, Intertek, UL, DNV, Turbit, ONYX, Sereema, K2, Hitachi, QBi, Kavaken, TWAICE, ACCURE, PowerUp, volytica, Peaxy, Fluence, Wärtsilä, Stem and Zitara;
- the GE Vernova, Vestas, Siemens Gamesa and Nordex OEM portals.

## Q1. How availability is computed and disputed

### IEC 61400-26
- **IEC 61400-26-1:2019** replaces TS 61400-26-1:2011, TS -26-2:2014 and TS -26-3:2016. It is a single information model for time-based and production-based indicators.
  - Scope, verbatim: the document "provides information categories, which unambiguously describe how data is used to characterise and categorise the operation". "The information model specifies category priority for discrimination between possible concurrent categories" and "defines entry and exit criteria to allocate fractions of time and production values to the proper information category".
  - It "does not prescribe how availability indicators shall be calculated". "The stakeholders should agree upon acceptable uncertainty parameters."
  - The table of contents shows the categories:
    - INFORMATION AVAILABLE, split into OPERATIVE (full and partial performance, ready standby), NON-OPERATIVE (scheduled maintenance, planned corrective action, forced outage, suspended) and OUT OF SERVICE (technical standby, out of environmental or electrical specification, requested shutdown);
    - FORCE MAJEURE;
    - INFORMATION UNAVAILABLE.
  - Optional sub-categories include derated, degraded, calm winds, retrofit, upgrade, and response, diagnostic and logistic (under forced outage).
  - Annex D holds dozens of verification scenarios, for example "FORCE MAJEURE: No access to the WTGS due to flooding".
  - `[F]` Preview PDF from iteh, pages 1–15 only; the normative text of section 5 was not available.
  - Reading: the standard is designed to make per-interval categorisation a rule (priority order plus entry and exit criteria). The contract then decides which categories count as available.
- **DNV GL white paper EAA-WP-15** (9 Aug 2017) `[F]`:
  - Contractual availability is "negotiated" per contract with "carve-outs". Example footnote: 40 hours a year of scheduled maintenance "flagged by the OEM as 'available'".
  - States are "non-exclusive", so "All states must be assigned a priority". The precedence order is part of the definition.
  - Table 3-1: the example manufacturer's definition counts scheduled maintenance, grid or BoP outage, and weather-impeded maintenance as Ready (available). The owner's operational definition counts scheduled and weather-impeded maintenance as Unavailable.
  - TS 61400-26 lets lightning, icing and temperature all sit under "out of environmental specification", so minimally compliant data cannot tell them apart.
  - Production-based and time-based figures can differ "by up to 2%".

### Contract mechanics (wind)
- **SCPPA Linden O&M agreement template** (owner-drafted RFP form, Jan 2026; 50 MW REpower MM92) `[F]` (re-read locally):
  - Exhibit D, section 3.2: "O&M Contractor shall calculate the MAA". MAA = AEP / (AEP + ED). ED counts only events "attributed to Manufacturer in the Event Code Allocation Table (other than Excluded Energy)".
  - Section 3.3: energy deficit per 10-minute step from the primary neighbour turbine, then the secondary neighbour, then the site average, then the reference anemometer and power curve.
  - Section 3.4, Excluded Events:
    - emergency or safety shutdown not caused by a failed part;
    - owner failure to meet obligations;
    - change in law, force majeure, or crane unavailable despite "commercially reasonable efforts";
    - owner or authority pause;
    - curtailment;
    - conditions outside operating parameters;
    - untwisting without fault;
    - concurrent events counted once.
  - Section 3.5(b): Owner, BOP contractor and O&M contractor meet "no less than monthly" to discuss allocation per the Event Code Allocation Table. Adjustments need mutual agreement. If there is no agreement within 15 days, the matter goes to Article 21 dispute resolution. The table is reviewed periodically.
  - Section 3.6: PAA 97%. LD = (PAA − MAA) × min($80/MWh, average energy price) × (AEP + ED). The undisputed portion is paid within 30 days.
  - Section 3.7: bonus at 50% of the LD rate.
  - Section 4: owner may review "all data reasonably necessary". Allocation disputes must be raised within 30 days.
  - **Exhibit H, Event Code Allocation Table.** My count from the text extract, approximate because of PDF layout: about 380 coded rows, allocated as Manufacturer 302, Normal Operation about 29, Environmental about 23, Utility about 20 and Owner 6.
    - Examples: 100 "Safety chain open" → Manufacturer; 200 "Service" → Manufacturer; 220 "Noise opt. operating mode" → Environmental; 3130 "Timeout grid synchronisation" → Environmental.
    - **Each code has one fixed allocation. Per-event categorisation is a table lookup.**
  - Exhibit B, remote monitoring:
    - "Make sure all WEC Data is available to Owner … without additional charge";
    - "Maintain a log of WEC events and downtime tracking. Provide daily summary report";
    - a monthly summary;
    - Service Order Reports for every visit, sent monthly;
    - a Monthly Performance Report with MAA and event codes, which the owner must dispute within 30 days.
- **SCPPA Linden RFP clarifying Q&A** (2025-10-20) `[F]` (re-read locally):

  | Year | "Manufacturer availability" | "Commercial availability" |
  |---|---|---|
  | 2022 | 85.73% | 99.79% |
  | 2023 | 91.6% | 98.6% |
  | 2024 | 94.4% | 94.5% |

  - The two labels are not defined in the Q&A.
  - One bidder offered "no availability guarantee". Another asked for LDs as a percentage of the annual fixed fee.
  - The turbine waiting for blade replacement is excluded from the time-based calculation.
  - The owner's existing Bachmann WPS server stores the data, and controller passwords can be provided.
- **Vestas–Madison Gas & Electric O&M** (SEC exhibit, 2006) `[F-agent]`:
  - PAA 90% for 6 months, then 95%. LDs (PAA − MAA) × $50/MWh × production/MAA. Bonus above 96% at 50%.
  - "Error Code Allocation Table". The supplier calculates. Reconciliation meeting; AAA arbitration.
  - Fee $45,875 per turbine per year.
- **Clifford Chance, offshore O&M briefing** (2017) `[F]` (re-read locally):
  - Turbine-supplier service contractors are "reluctant to offer a cap of 100% of the annual fee", and some require sub-caps on availability LDs.
  - Whether deemed availability is 100% or based on past performance "is often heavily negotiated".
  - There is a trend from time-based to yield-based guarantees.
- **Welsh Government O&M contracts guidance** (2026-02-17) `[F-agent]`:
  - Standalone sites "usually guarantee an AA of ~95%".
  - "Independent verification of the contractor's AA calculation will reduce errors in the attribution of downtime."
  - Comms failures and HV-provider downtime fall to the owner unless the contract says otherwise.

### Contract mechanics (BESS)
- **Entergy BESS O&M availability exhibit** (2021 RFP) `[F-agent]`:
  - Guaranteed "[98]%". LDs "[$__] per 1%", and they are the sole remedy.
  - Capacity-based per 15-minute MISO interval.
  - Force majeure is the only excused outage. The O&M contractor calculates within 15 days and supplies raw data monthly.
- **POWER magazine** (2026-11-09) `[F-agent]`:
  - LTSA availability LD caps are "commonly one to three times the annual service fee".
  - OEMs are moving the capacity guarantee into the LTSA.
  - An aggregate cap can be used up over two to three bad years.
  - Single consultant author.
- **Foley** (2026-09-08) `[F-agent]`: LTSA caps have "less uniform expectations".
- **DWT** (2026-02-25) `[F-agent]`: "excused output" in storage offtake and tolling agreements (not OEM LTSAs).
- **volytica CEO op-ed, ESS News** (2026-11-11) `[F]`:
  - Availability is "already a major point of dispute"; contracts "routinely omit where it is determined".
  - The supplier "should not be the sole arbiter".
  - The common problem is subcomponent underperformance (state-of-charge errors, cell imbalance, control software) rather than whole-plant outage. The author favours graded availability.
  - A 3–6% gap between DC-rack and AC-meter capacity can mean "hundreds of thousands of euros" over 10 years.
  - The ESCA model contract makes independent battery analytics a named role, with seller and independent figures "on equal footing".
- **Sandia ESS Safety and Reliability Forum poster** (June 2026; authors from Advanced Energy and Environmental Solutions) `[F]` (local extraction):
  - Composite case: "A site shows significant underperformance against its availability guarantee, the LD review method is not formally documented, and monthly maintenance descriptions are incomplete."
  - Recommends "formal monthly review procedures for performance reports and LD calculations".
  - Consultant audit observations, not Sandia research.

### Disputes found
- **LG Hamburg 415 HKO 28/24** (reported Jul/Aug 2025) `[F-agent]` via Legal500 syndication of the Taylor Wessing note:
  - A defective control system caused repeated shutdowns. The operator challenged the clause limiting it to availability compensation.
  - The court held the limitation valid. The note says only "a few" decisions exist.
  - German guarantees are "usually between 93% and 97%".
  - **Clause validity, not categorisation.**
- **LG Flensburg 6 O 49/24** (Mar 2026) `[S]`: more damages at market price were refused; the EEG tariff applies. **Damages measure, not categorisation.**
- **LG Hamburg 307 O 76/24** (12 Mar 2026; note dated 23 Apr 2026) `[S]`:
  - 95% guarantee. A standstill of almost a month was caused by the operator's missing access roads and crane pads.
  - The availability fiction deemed the turbine available, so no LDs were due.
  - **This is an attribution dispute, decided on a fact outside SCADA.**
- **Ashurst Perkins Coie Part III** (2026-03-19) `[F-agent]`:
  - Availability warranties are "the commercial centrepiece of O&M agreements".
  - Flashpoints: LD start dates, baselining, and the scope of deemed or assumed events (force majeure, BoP, site conditions, safety, grid curtailment).
  - Recommends a "closed and clearly defined list of deemed availability events", "quarterly reconciliation", "SCADA audit rights" and "a streamlined dispute mechanism".
  - No counts or amounts.
- **Large disputes found are about defects and delay, not categorisation:**
  - Vineyard Wind v GE Vernova, about $545M claimed `[S]`;
  - Fluence–Diablo, $229.1M sought on a $238M contract `[F-agent]`.
- **ICC statistics** `[S]`: energy was 20.5% of 841 cases in 2024, with no availability breakdown.
- **No public arbitration or court case on per-event categorisation** was found for any named wind or BESS OEM. Arbitration is confidential, so this absence is weak evidence.

### Contested residue: where the fights actually sit
- **Natural Power case** (undated; page © 2026) `[F]`:
  - 50 MW, 25 turbines on a control setting "not seen before".
  - "At times we were seeing a difference of around 10% each month." Natural Power helped the OEM understand the data presentation, and the deviation fell to about 0.7% annually.
  - The remaining 0.7% was "outstanding due to a query regarding technical stops".
  - The OEM's bonus claim was rejected after a contract review and withdrawn: an "estimated £160,000 in bonuses". The HV boundary work (>£300k) is separate.
- **Clir case page** (undated) `[F]`:
  - Owners had trouble trusting "contractual availability (CA) calculations" submitted by operators and OEMs.
  - Reviews found "misclassified downtime events", "manual data-entry errors" and "inconsistent handling of derates and special systems such as anti-icing".
  - No numbers.
- **Kavaken, WindEurope Technology Workshop 2026 abstract** `[F-agent]`: across 2,200 turbines, lost-energy proxies (nacelle wind speed, OEM power curve) carry regime-dependent error. It names "verifying availability guarantees in SLAs" as a use case. This is a measurement dispute, not a categorisation one.
- **Reading (opinion).** The residue falls into four groups:
  - (a) facts outside SCADA: site access, crane efforts, owner obligations, force majeure, parts logistics;
  - (b) definitions and boundaries: derates, anti-icing, technical stops, HV boundary, deemed-availability basis;
  - (c) data and presentation errors: counters, missing 10-minute data, manual entry;
  - (d) energy-deficit measurement: reference turbine, power curve.

  None of these is mainly a "pick a category from text" problem. (a) needs evidence and legal reading. (b) is contract negotiation. (c) is data engineering. (d) is measurement.

## Q2. Data access

- **Owner-drafted templates give owners the data.** In SCPPA they get all WEC data at no charge, a daily event log, service order reports and monthly performance reports with event codes. The owner also holds the Bachmann server and controller passwords `[F]`.
- **Vestas–MGE 2006:** data within 10 business days on request `[F-agent]`.
- **Ingeniøren** (dated "22. oktober", probably 2025) `[F]`:
  - Owners accuse Vestas of withholding real-time data and of putting settings, error codes and control parameters behind a toolkit costing "thousands of euros per turbine each year". Owners receive delayed 10-minute averages.
  - Vestas says customers keep access to their data after service ends, but it does not offer the tools to competing service companies.
  - The EU Data Act has applied since 12 Sep 2025. Eight companies formed the "Daten stärken Wind" alliance.
- **Turbit CEO slides, Bundesnetzagentur Data Act event** (22 Sep 2026) `[F]` (local extraction):
  - Data Act schema: OEM = data holder, operator = user, third parties = recipients.
  - Example: vibration data existed, the operator had no access, the OEM already knew.
  - Lead times and cranes take more than 12 months. Depending on the contract, business-interruption loss can exceed €500k despite full service.
- **RES blog** (2023-10-23) `[F]`: OEM LTSAs "rarely include the provision of data for enhanced monitoring, advanced analytics, and performance optimisation purposes". It is about high-frequency controller data.
- **Search summary** `[S]`: one Data Act analysis says access may be "in situ" via the OEM's server, and restrictable on security grounds.
- **BESS** `[F]`/`[S]`: the volytica op-ed says owners lack baseline data (cell datasheets, OCV curves, raw high-frequency logs). Peaxy says "LTSA enforcement is wholly up to the fox" `[S]`. TWAICE pitches itself as an "independent data source, separate from the supplier" `[F-agent]`.
- **Reading.** For contractual availability, the needed inputs are 10-minute SCADA, status and event codes, and service reports. Owners usually do get these under contract audit rights; they are what Clir, Natural Power and WindDeep already recalculate from. Restrictions bite on high-resolution, controller and CMS data and on OEM toolkits, which availability does not need. **Unlike the solar-inverter case, data access is not the killer here.**

## Q3. Incumbents

### Owner-side recalculation (direct)
- **Clir** (`/wind` and `/bess` pages, undated) `[F]`:
  - "Clir Portfolio validates OEM calculations against each contract's own definitions", "identifies mislabelled downtime and data gaps".
  - "Keep OEMs, service providers and offtakers working from one independent view of availability".
  - "share audit-ready reports that stand up in a dispute".
  - Claims 350+ GW and "50+ automated detectors"; its AI layer plugs into Claude, Copilot, Gemini and ChatGPT through MCP.
  - **The hunter's quote ("the party calculating your contractual availability is usually the party being measured by it") is not on the page as fetched today.**
- **Power Factors Unity APM** (© 2024–2026) `[F]`:
  - "Automatically categorize downtime, curtailment, and underperformance events."
  - Unity REMI does "AI-powered event summarization and investigation"; trained on more than 310 GW; 600+ customers.
  - No contractual availability or IEC 61400-26 on this page.
- **Bazefield (Power Factors)** `[S]`: the Availability app has "Timebased IEC" and "Contractual Categorization" allocation categorisations by default, plus an "ISP contractual" option. The manual is behind a login.
- **Greenbyte (Power Factors)** `[S]`:
  - An ideas forum has an "Availability contracts" category. Users ask to automate status-event categorisation "based on rules" and to exclude service hours.
  - The page returned 410.
- **Natural Power:** consultancy reconciliation, above.
- **Fluence Nispera** `[F-agent]` (one-pager © 2022):
  - "Calculate and report contractual availability figures … based on your specific O&M agreements."
  - Storage brochure (Apr 2025) `[S]`: "independent calculation of performance".
  - Fluence is itself an integrator with availability guarantees up to 99% `[S]`.
- **Avathon** `[F-agent]`: contractual time-based and energy-based availability with responsibility counters (OEM, owner, weather, grid). ML is used for reference energy.
- **WindDeep / Zelya** `[F-agent]`: "identifies, categorizes and reassigns" downtime responsibility, plus an expert audit report and negotiation support.
- **Delfos** `[F-agent]`: "automates the auditing of contractual availability"; claims 16+ GW and 50+ customers.
- **PEAK Wind, WindEurope Annual 2026 poster PO202** `[F]`: "Turning Data into Warranty Value". Automated claims and carve-out allocation, "full transparency down to 10-minute intervals", and an auditable pipeline.
- **UL turbine diagnostic services** `[F-agent]`: event-log analysis gives "downtime and loss of energy by downtime type". Report-based.
- **TWAICE** `[F-agent]` (deck), `[S]` (product pages, 403):
  - Webinar deck (2026-10-14): "KPIs that match your contract terms"; partial downtime counts; "independent data source, separate from the supplier"; "Both sides rely on it: your claim and their warranty".
  - The Warranty Tracker adds System Availability for warranties and contractual guarantees `[S]`.
- **ACCURE** `[F-agent]`: warranty tracker with "automated verification" for compensation. No availability or LTSA categorisation found.
- **volytica, Peaxy, PowerUp:** BESS diagnostics and warranty insights. PowerUp is embedded by Socomec, so it sits on the integrator side `[S]`.

### OEM-side and joint
- **Siemens Gamesa Wind Dialogue / Global Reporting Tool** `[F]` (test subdomain):
  - Day-by-day site and turbine availability, yield-based and time-based.
  - Customer and Siemens can each register and comment on contractual adjustments "on a daily basis", which the page says reduces month-end work.
  - **A joint reconciliation workflow already exists, hosted by the measured party.**
- **GE Vernova APM GAA Wind** `[F-agent]`:
  - Imports IEC event data from Digital Wind Farm; each event carries an IEC state and a NERC state. Users can modify and split events. Output is NERC GADS reporting.
  - OEM SCADA already emits IEC-typed states.
- **Intertek WindAware** `[F-agent]`: an "LTSA collaboration" workspace with OEM role-based access. Maintenance history, not contractual availability.
- **Vestas VestasOnline** `[F-agent]`: no public availability or categorisation feature. **Nordex:** availability reports per its brochure `[S]`.
- **DNV verified Fluence's fleet availability at 98.7%** `[S]` (energy-storage.news, 403). The OEM paid for third-party verification of its own figure; the full report is released only with Fluence's approval.

### Standard-setting
- **ESCA** (Energy Storage Contract Alliance), launched 2026-10-13 `[F-agent]`:
  - 22 buyers with 40+ GWh, including Neoen, Fortum, MN8, Munich Re and BW ESS.
  - Open model BESS supply agreement v1.2: availability measured at system level, ICC arbitration.
  - The independent-analytics role is reported in the op-ed above `[F]`. The ESCA text itself was not read.

### AI launches 2025–2026
- None found that categorises contractual downtime with a model and is accepted by both sides. Closest:
  - Power Factors REMI (event summarisation);
  - Clir's AI layer (an assistant over its data);
  - Delfos (automation claim, method not disclosed);
  - ONYX Cortex (reliability, 2026) `[S]`.

## Q4. Rule or judgement

- **Rule:**
  - the contract table (Exhibit H) fixes the allocation for each code;
  - IEC 61400-26-1 supplies the category priority and entry and exit criteria;
  - DNV says the precedence order is part of the definition;
  - GE SCADA emits IEC states;
  - Bazefield ships "Timebased IEC" and "Contractual Categorization" allocations;
  - Greenbyte users ask for rule-based automation.
- **Judgement residue (opinion):**
  - whether an Excluded Event applies, which turns on facts outside SCADA (crane "commercially reasonable efforts", owner obligations, force majeure, site access as in LG Hamburg 2026);
  - definitional boundaries (derates, anti-icing, technical stops);
  - concurrent states where the contract's precedence list is silent.

  Work-order and service-report text can inform the first group, but entitlement is a contract question.
- **Volume (estimate):** thousands of status events per farm per year are mapped by table. The disputed residue at the Natural Power site was one open query category after the presentation gap was fixed. The number of disputed items per site per year was not found.

## Q5. Will OEMs accept a shared neutral verdict?

- Every contract text read has the measured party calculate:
  - SCPPA (O&M contractor);
  - Vestas–MGE (supplier);
  - Entergy (O&M contractor);
  - Welsh guidance ("the contractor's AA calculation").
- Contracts already build in joint process: monthly allocation meetings, mutual agreement on adjustments, payment of the undisputed portion, then dispute resolution (SCPPA, Vestas–MGE).
- **No contract found that names an independent expert, an agreed third-party calculator or jointly used software for the contractual figure.** Sub-agent A searched about 6 times.
- Ashurst recommends a "streamlined dispute mechanism", not an expert, for availability.
- Lenders' independent engineers: the World Bank ToR has an operations-monitoring phase `[S]`, and DNV sells lender reports covering availability `[S]`. No evidence was found that IEs re-determine the contractual figure.
- OEM behaviour seen: Siemens Gamesa hosts joint logging; Fluence commissions DNV to verify its own fleet number. Both keep the method under OEM control.
- Buyer-side behaviour: ESCA (BESS, buyers only, no confirmed OEM members) names an independent analytics role.

## Q6. Market size

- **Wind:**
  - 1,299 GW cumulative at end-2025; China 640.5 GW `[S]` (GWEC Global Wind Report 2026 via secondary reports).
  - OEM cumulative installed at end-2025: Vestas >201 GW, Goldwind 163, Siemens Gamesa 148, GE Vernova 125, Envision 103 `[F]` (GWEC, 2026-05-14).
  - Vestas: 161 GW under service, €38.7bn service backlog, average contract about 11 years `[S]` (Q4 2025 transcript, announcement table).
  - German BWE 2024 sample: 197 operators, 2,903 turbines, 2,095 serviced by OEMs (about 72%), 92.6% of OEM questionnaires on full service. No availability item in the survey `[F-agent]`.
  - About 60% OEM share of onshore O&M (circa 2017) `[S]`.
- **BESS:** about 307 GW / 747 GWh cumulative at end-2025, excluding pumped hydro `[S]` (BNEF via pv magazine and energy-storage.news).
- **Estimates (mine):**
  - Ex-China wind is about 659 GW (arithmetic). Assuming 45–70% under OEM or ISP contracts with an availability guarantee gives **about 300–460 GW**.
  - Ex-China BESS is about 120–140 GW; at 60–80% under LTSAs with availability terms, **about 70–110 GW**.
- **Value of one availability point (estimate):** 1 MW × 35% capacity factor × 8,760 h ≈ 3,066 MWh, and 1% of that ≈ 30.7 MWh. At $50–60/MWh that is about **$1.5–1.9k per MW per year**, or about $150–190k per 100 MW site. The Natural Power residual of 0.7% on 50 MW at a UK price is roughly **£40–55k a year** (estimate).
- **Price anchors:**
  - GreenBridge.AI benchmarking, AWS Marketplace list `[F]`: wind sites $28.8k (≤50 MW), $43.2k (50–150 MW), $60k (≥150 MW) a year; solar or BESS $18k/24k/36k.
  - TWAICE: $5–15k per BESS site per year, third-party listing `[S]`.
  - Vestas toolkit: "thousands of euros per turbine each year" `[F]`.
  - Clir, Power Factors and Nispera prices were not found.
- **Ceiling (estimate):** (300–460 + 70–110 GW) × $100–300 per MW-year gives about **US$37–171M a year**. That is for the whole availability-verification category, which at least ten vendors already contest.
- **Owner counts:** not found. The BWE German sample had 197 operators.

## Q7. Scope fit (D-003)

- **Partial (opinion).** The idea interprets machine state: it categorises turbine and battery status events from SCADA logs. But it is back-office contract administration over existing logs, with no sensing gadget or retrofit. D-003 covers "gadgets and retrofits that perceive and interpret the physical world". This is closer to the regulated alarm-review case than to the text-only cases ruled outside D-003. The user decides.

## Hunter-claim check (summary)

See the report, section 8. In short:
- The measured party computes: **confirmed**.
- Data is shared: **confirmed for availability inputs**.
- Clir quote: **not found on the page today**.
- Power Factors auto-classifies: **confirmed, but operational categories**.
- Natural Power £160k: **confirmed, with nuance**.
- German rulings: **confirmed, but two of three are not about categorisation**.
- 93–97%: **confirmed**.
- BESS caps 1–3× fee: **one source**.
- Sandia poster: **confirmed; a consultant poster**.
- "Nobody offers a contract-named classifier": **confirmed absence, but an OEM-hosted joint log and ESCA's named analytics role come close**.
- Market $50–240M: **partly; it is the whole contested category**.

## Not found or not verified

- Full judgments and appeal status of the three German cases; Taylor Wessing pages returned 403.
- Any contract naming an independent calculator or shared software for the contractual figure.
- Any count of disputed items per site per year, or of how often reconciliations escalate.
- Current global OEM / ISP / self-perform split.
- Clir, Power Factors, Nispera and PEAK Wind prices.
- The ESCA contract text and its independent-analytics clause.
- Whether Siemens Gamesa Wind Dialogue's joint adjustment log is live in production. It sits on a test subdomain.
- The IEC 61400-26-1 normative text beyond the preview pages.
- BWE 2026 survey (404).
