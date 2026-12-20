# The neutral availability verdict does not survive: contracts already settle each downtime event with a fixed code table, at least nine vendors sell independent recalculation, and the OEM, which writes the contract, has no reason to accept a neutral

- **Space:** Physical AI (scope fit assessed in section 9; partial fit)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: do not add (opinion).** The data is available and the pain is real. But the per-event decision is a rule, both sides of the gap are already served, and no one was found who pays for neutrality.
- **The decision is a lookup, not a judgement.** Contracts attach an event-code allocation table. In the 2026 SCPPA template, about 380 codes each carry one fixed owner: about 300 go to Manufacturer and the rest to Normal Operation, Environmental, Utility or Owner. IEC 61400-26-1 adds a priority order and entry and exit criteria. The parts that are contested turn on facts outside SCADA (crane efforts, site access) or on definitions (derates, anti-icing, "technical stops") [Y01–Y04, Y12, Y15, Y16].
- **Both sides of the gap are taken.**
  - Owner side: Clir, Power Factors (Bazefield), Natural Power, PEAK Wind, Fluence Nispera, Avathon, WindDeep, Delfos and TWAICE already recalculate contractual availability and flag mislabelled downtime.
  - Joint side: Siemens Gamesa hosts a daily log in which customer and OEM both comment on contractual adjustments [Y17–Y31].
- **The money is modest, and disputes mostly settle.**
  - One availability point is worth about US$1.5–1.9k per MW a year (estimate). The 0.7% gap left open at one 50 MW site is about £40–55k a year (estimate).
  - Of the three German cases, two concern the validity of the clause and the damages measure. The third turned on the owner's access roads. The large disputes are about defects and delay [Y03, Y10–Y15].
- **Data access holds, unlike the solar-inverter idea.** Owners get 10-minute SCADA, event logs and service reports under audit rights. OEM restrictions bite on high-resolution and controller data, which availability does not need.
  - The whole availability-verification category is about US$37–171M a year (estimate), and it is already contested.
  - The neutral layer needs the OEM's signature at contract renewal, and Vestas's average service contract runs about 11 years [Y05, Y38–Y46].

## Question

Does a pinned, open-weight per-event classifier have a real gap? Owner and OEM would both run it on the same SCADA events, alarm codes and work-order text, and it would categorise each downtime event (OEM fault, owner-requested, grid, force majeure, out-of-envelope weather, scheduled maintenance, waiting for parts, excluded) or abstain. The idea would sit in wind LTSAs and full-service agreements and in BESS availability guarantees.

The checks were:
- how availability is computed and disputed;
- whether owners get the inputs;
- which incumbents already make the decision;
- whether categorisation is judgement or a rule;
- whether OEMs would accept a neutral;
- market size;
- scope fit.

Sources:
- The idea is row 29, filter row 14 and top pick 1 in the [round 3 hunter notes](../sources/2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md) [Y33].
- Queries, raw findings and sub-agent results are in the [working notes](../sources/2026-12-20-vet-availability-verdict-notes/notes.md).

Model accuracy was out of scope by instruction. No buyer or OEM was interviewed, no vendor demo was taken and no model was run.

## Findings

### 1. How availability is computed

- **The standard is built to remove judgement.** IEC 61400-26-1:2019 merged the three earlier technical specifications into one information model.
  - Its scope says its categories "unambiguously describe how data is used to characterise and categorise the operation". It "specifies category priority for discrimination between possible concurrent categories", and it defines entry and exit criteria for allocating each slice of time.
  - It "does not prescribe how availability indicators shall be calculated". That is left to the parties [Y01].
  - DNV adds that states overlap, so "all states must be assigned a priority", and the precedence order is part of each contract's definition [Y02].
- **Contracts turn the categories into a code table.**
  - The SCPPA Linden template (an owner-drafted RFP form, January 2026) counts only energy lost to events "attributed to Manufacturer in the Event Code Allocation Table".
  - Exhibit H lists about 380 REpower event codes. By my count: about 302 Manufacturer, about 29 Normal Operation, about 23 Environmental, about 20 Utility and 6 Owner [Y03, Y04].
  - A 2006 Vestas contract uses the same device, an "Error Code Allocation Table" [Y07].
- **Excluded Events sit on top of the table.** The SCPPA template's carve-outs are:
  - a safety shutdown not caused by a failed part;
  - the owner failing its obligations;
  - force majeure, or a crane that is unavailable despite "commercially reasonable efforts";
  - an owner or authority pause;
  - curtailment;
  - conditions outside the turbine's specification;
  - cable untwisting without a fault.

  Concurrent events count once [Y03].
- **The measured party calculates.** Every contract text read has the O&M contractor or supplier compute the figure: SCPPA, Vestas–MGE, Entergy for BESS, and the Welsh Government guidance [Y03, Y07, Y09, Y36].
- **Joint review is already built in.** In SCPPA:
  - the owner, the BOP contractor and the O&M contractor meet at least monthly to discuss allocation;
  - adjustments need mutual agreement, and if there is none within 15 days the matter goes to formal dispute resolution;
  - the undisputed portion is paid within 30 days;
  - the owner has audit rights and must raise an allocation dispute within 30 days [Y03].
- **Guarantee levels:**
  - Germany: usually 93–97% [Y10]. Wales: about 95% for standalone sites [Y09].
  - SCPPA: 97%, energy-based, with LDs of (PAA − MAA) × min(US$80/MWh, average price) × energy, and a bonus at 50% of the LD rate [Y03].
  - Vestas–MGE (2006): 95% and US$50/MWh [Y07].
  - BESS forms: about 98%, capacity-based per 15-minute interval, with force majeure the only excuse [Y36].
- **Caps:**
  - Wind O&M contractors resist a cap at 100% of the annual fee and seek sub-caps for availability LDs [Y08].
  - For BESS LTSAs, one source says LD caps are "commonly one to three times the annual service fee". Another says expectations are "less uniform" [Y35].

### 2. How much money moves

- **One availability point (estimate).** 1 MW at a 35% capacity factor makes about 3,066 MWh a year, so a point is about 30.7 MWh, or US$1.5–1.9k at US$50–60/MWh. That is about US$150–190k a year for a 100 MW site. These are my numbers from the SCPPA and Vestas–MGE formulas [Y03, Y07].
- **Gaps before and after reconciliation.**
  - At one 50 MW site, Natural Power saw monthly gaps of "around 10%". Once the OEM's data presentation was fixed, the gap fell to about 0.7% a year. That residue stayed open "due to a query regarding technical stops".
  - The OEM's bonus claim was withdrawn after a contract review, saving about £160k over the term [Y15].
  - The residue is worth roughly £40–55k a year (estimate).
- **Definitions alone move the figure.** One SCPPA site reported "manufacturer" against "commercial" availability of:
  - 85.73% vs 99.79% in 2022;
  - 91.6% vs 98.6% in 2023;
  - 94.4% vs 94.5% in 2024.

  The labels are not defined [Y06]. The gap is a definitional choice, not a per-event call.
- **BESS.** A 3–6% gap between capacity measured at the DC rack and at the AC meter "can mean hundreds of thousands of euros" over 10 years (vendor op-ed) [Y34]. This is a measurement dispute.

### 3. Disputes found

| Case | What it was about | Could a per-event classifier decide it? | Source |
|---|---|---|---|
| LG Hamburg 415 HKO 28/24 (2025) | A defective control system caused shutdowns; the operator challenged the clause limiting it to availability compensation. Clause upheld | No: clause validity | Y10 |
| LG Flensburg 6 O 49/24 (2026) | Operator sought market-price damages on top of availability compensation paid at the feed-in tariff. Refused | No: damages measure | Y11 |
| LG Hamburg 307 O 76/24 (12 Mar 2026) | 95% guarantee; a month-long standstill caused by the operator's missing access roads and crane pads; the turbine was deemed available, so no LDs | **Attribution dispute, but decided by a fact no SCADA log or classifier sees** | Y12 |
| Vineyard Wind v GE Vernova; Diablo v Fluence | Blade failure and delay (about US$545M claimed); EPC defects (US$229M sought) | No: defects and delay | Y14 |
| Natural Power reconciliation | 10% monthly gaps from data presentation; 0.7% left over "technical stops"; bonus claim withdrawn | Partly: the "technical stops" query is definitional | Y15 |
| Clir case | "Misclassified downtime", "manual data-entry errors", inconsistent derates and anti-icing | Partly: mislabels yes, derate and anti-icing treatment is definitional | Y16 |

- Ashurst Perkins Coie calls the availability warranty "the commercial centrepiece of O&M agreements". It names its flashpoints as LD start dates, baselining and the scope of deemed events. It recommends:
  - a closed list of deemed events;
  - quarterly reconciliation;
  - SCADA audit rights;
  - a streamlined dispute mechanism.

  It gives no counts [Y13].
- No public arbitration or ruling on per-event categorisation was found for any named OEM. Arbitrations are confidential, so this absence is weak evidence [Y14].
- The 2024 German operator survey (197 operators, 2,903 turbines) asks nothing about availability. Customers on full service rate OEMs better than customers on case-by-case service [Y41].

### 4. Data access: not the killer

- **Owner-drafted contracts deliver the inputs.**
  - The SCPPA template requires "all WEC Data" to be available to the owner without charge, plus a daily event and downtime log, monthly summaries, signed service order reports and monthly reports with event codes.
  - The owner runs the site server and holds the controller passwords [Y05, Y06].
  - Vestas–MGE required data within 10 business days [Y07].
- **OEM restrictions are real, but they sit elsewhere.**
  - Danish owners accuse Vestas of keeping real-time data, settings and error-code tools behind a toolkit costing "thousands of euros per turbine each year". They say they get delayed 10-minute averages [Y38].
  - RES says LTSAs rarely provide data "for enhanced monitoring, advanced analytics" [Y40].
  - Turbit's Data Act slides cite vibration data the operator could not see [Y39].
  - These are high-resolution, controller and condition-monitoring data. Contractual availability runs on 10-minute SCADA, status codes and service reports, which is exactly what Clir, Natural Power and WindDeep already recalculate from [Y15–Y17, Y23].
- **Tailwind.** The EU Data Act has applied since September 2025, and a German "Daten stärken Wind" alliance formed to enforce it [Y38, Y39].
- **BESS is weaker.** Owners report missing baseline and high-frequency data, and say "the supplier should not be the sole arbiter" [Y34].

### 5. Rule or judgement?

- **Rule (most events).** One fixed allocation per code (Exhibit H), plus IEC priority and entry and exit criteria, settles the bulk of events [Y01, Y04].
  - GE Vernova's SCADA already emits an IEC state and a NERC state for each event [Y28].
  - Bazefield ships "Timebased IEC" and "Contractual Categorization" allocations by default [Y19].
  - Greenbyte users ask for status events to be categorised "based on rules" [Y20].
- **Residue (opinion).** What stays contested falls into four groups:
  1. **Facts outside SCADA:** crane efforts, site access, owner obligations, force majeure, parts logistics [Y03, Y12].
  2. **Definitions and boundaries:** derates, anti-icing, technical stops, HV boundary, whether deemed availability counts as 100% or past performance [Y08, Y15, Y16].
  3. **Data and presentation errors:** counters, missing 10-minute data, manual entry [Y15, Y16].
  4. **Energy-deficit measurement:** reference turbine and power curve [Y03, Y49].

  Work-order text can inform group 1, but entitlement there is a contract question. Groups 2–4 are negotiation, data engineering and measurement.
- **Reproducibility comes from code, not a model.** A published allocation table plus a deterministic precedence engine gives both sides the identical answer. A model adds variance: the hunter notes record Q4 and Q8 quantisations disagreeing on 3–6% of decisions [Y50].

### 6. Incumbents

| Vendor | What it does on contractual availability | Shared with the counterparty? | Threat (opinion) | Source |
|---|---|---|---|---|
| **Clir** | "Validates OEM calculations against each contract's own definitions", "identifies mislabelled downtime"; claims 350+ GW; AI assistant layer through MCP | Pitches "one independent view of availability" for "OEMs, service providers and offtakers"; reports "stand up in a dispute" | **High** | Y16, Y17 |
| **Power Factors** (Unity, Bazefield, Greenbyte) | Unity "automatically categorize[s] downtime, curtailment, and underperformance"; REMI AI summarises events; Bazefield ships Timebased IEC and Contractual Categorization allocations | Owner or operator side | **High** | Y18–Y20 |
| **Siemens Gamesa Wind Dialogue** | Day-by-day time-based and yield-based availability | **Yes.** Customer and OEM register and comment on contractual adjustments daily | **High** on the "shared" claim (OEM-hosted; test subdomain) | Y27 |
| Natural Power | Consultancy reconciliation; the £160k case | Owner side | Medium | Y15 |
| PEAK Wind | "Automated claims and carve-out allocation", 10-minute transparency (WindEurope 2026 poster) | Owner side | Medium | Y25 |
| Fluence Nispera | "Calculate and report contractual availability … based on your specific O&M agreements" | Owner side; Fluence is also an integrator | Medium | Y21 |
| Avathon; WindDeep / Zelya; Delfos | Contractual time-based and energy-based availability with responsibility counters; software that "categorizes and reassigns" downtime plus audit; "automates the auditing of contractual availability" | Owner side | Medium | Y22–Y24 |
| TWAICE | BESS KPIs "that match your contract terms", system availability for warranties; "independent data source, separate from the supplier"; "Both sides rely on it" | Owner side, used as evidence against the supplier | Medium–high for BESS | Y30 |
| GE Vernova APM | Imports IEC-typed events and NERC states; manual event splitting | OEM software | Medium | Y28 |
| UL, Intertek, ACCURE, DNV | Event-log loss reports; LTSA collaboration workspace without availability; warranty tracker; verified Fluence's own fleet availability for Fluence | Mixed | Low | Y26, Y29, Y31, Y37 |

No vendor was found offering a pinned classifier that both parties name in the contract. The nearest are Siemens Gamesa's OEM-hosted joint log and ESCA's named independent-analytics role (section 7).

### 7. Will OEMs accept a shared neutral verdict?

- **No evidence they will.**
  - The OEM controls the joint workflow (Siemens Gamesa) [Y27].
  - The OEM buys verification it controls: DNV's report on Fluence's fleet is released only with Fluence's approval [Y37].
  - Contracts route disagreement through joint meetings and dispute resolution, not through a third-party calculator [Y03, Y07].
  - Ashurst recommends a dispute mechanism, not an independent expert, for availability [Y13].
- **No contract was found** that names an independent expert, an independent engineer or shared software for the contractual figure. Lenders' engineers monitor operations and report availability, but no evidence was found that they re-determine the contractual figure [Y48].
- **The one institutional push is buyer-side and BESS.** ESCA has 22 buyers holding more than 40 GWh. Its open model supply contract reportedly makes "independent battery analytics" a named role, with seller and independent figures "on equal footing" [Y32, Y34].
  - No OEM members are confirmed. The role naturally goes to analytics vendors that already exist (TWAICE, ACCURE, volytica).
  - The BESS dispute is about how much capacity is available, a measurement question, not a category [Y34].
- **Incentive.** The OEM earns bonuses and avoids LDs under the current method. Accepting a neutral can only cost it money, unless reconciliation cost is large, which no source quantifies (opinion).

### 8. Market size

All figures below are estimates unless marked.

- **Wind.**
  - Global installed base: 1,299 GW at end-2025, of which China 640.5 GW [Y42].
  - Cumulative installs by OEM: Vestas more than 201 GW, Goldwind 163 GW, Siemens Gamesa 148 GW, GE Vernova 125 GW, Envision 103 GW [Y43].
  - Vestas services 161 GW, holds a €38.7bn service backlog and has an average contract of about 11 years [Y44].
  - In Germany, about 72% of surveyed turbines are OEM-serviced, and about 93% of those are on full service [Y41].
  - Estimate: ex-China wind under OEM or ISP contracts with availability guarantees is **about 300–460 GW** (45–70% of about 659 GW).
- **BESS.**
  - About 307 GW / 747 GWh cumulative at end-2025 [Y45].
  - Estimate: ex-China BESS under LTSAs with availability terms is **about 70–110 GW**.
- **Price anchors.**
  - GreenBridge.AI's benchmarking product lists at US$28.8k–60k per wind site a year; at the top of each tier that is about US$290–580 per MW [Y46].
  - TWAICE: about US$5–15k per BESS site a year (third-party listing) [Y47].
  - No list price was found for Clir, Power Factors or Nispera.
- **Ceiling.**
  - The whole availability-verification category is about 370–570 GW × US$100–300 per MW-year, or **about US$37–171M a year**. This is the hunter's range, slightly lower. It is the category that at least nine vendors already sell into, not the neutral slice.
  - The neutral slice needs a clause at contract signing or renewal. With about 11-year contracts, roughly a tenth of the fleet re-contracts each year (arithmetic). My opinion is that the reachable neutral slice is under US$25M a year within five years.
- **Owner counts** were not found.

### 9. Scope fit (D-003)

**Partial (opinion).**
- The idea does interpret machine state: it categorises turbine and battery status events.
- But it is back-office contract administration over existing logs, with no gadget or retrofit. [D-003](../../../DECISIONS.md) widened scope to "gadgets and retrofits that perceive and interpret the physical world".
- It is closer to the earlier alarm-review vetting than to the text-only cases ruled outside D-003. The scope call is the user's.

### 10. Scorecard

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | **3.** Reconciliation recurs monthly or quarterly on every guaranteed contract. Gaps can be large (10% a month at one site; 14 points between two labels at another). They mostly close in routine meetings, and the residue seen is about £40–55k a year at 50 MW (estimate) | Y03, Y06, Y13, Y15, Y16, Y34, Y36 | Medium. Contract texts are strong; the size of the residue rests on one vendor case; no survey of dispute frequency exists |
| Buyer and budget | **2.** Owners already pay for independent recalculation. No one was found paying for neutrality. The OEM, whose signature a neutral needs, hosts its own joint workflow and buys only verification it controls | Y15–Y27, Y30, Y37 | Medium. Consistent across vendor pages and contract texts; no interviews |
| Product advantage | **1.** The per-event category is a table lookup plus IEC precedence rules. Deterministic code gives reproducibility better than a model. The contested residue is off-SCADA facts, definitions and measurement. At least nine vendors already recalculate | Y01–Y04, Y12, Y15–Y31, Y50 | Medium–high. Contract texts and the standard were read directly; only one full allocation table was seen |
| Acquisition and distribution | **2.** A neutral must be named in the contract, which the OEM writes. Contracts run about 11 years. Owner templates (SCPPA) and buyer alliances (ESCA) are a possible route, but ESCA already gives the role to analytics vendors | Y03, Y32, Y34, Y44 | Low. No OEM or buyer conversations |
| Economics | **U.** Anchors only: a point is worth about US$1.5–1.9k per MW-year; competing tools charge US$5–60k per site-year. No willingness to pay for a neutral verdict was found | Y03, Y46, Y47 | Low |
| Feasibility and delivery | **3.** The inputs are reachable under audit rights. But each turbine model has its own code set and each contract its own carve-outs, and pinned-model reproducibility needs care | Y03–Y07, Y38–Y40, Y50 | Medium |
| Repeat demand and expansion | **3.** If adopted, it would be used every month for a 10–20-year contract life. The expansion targets (BESS capacity, solar EPC, PPA curtailment) look like measurement disputes rather than categorisation | Y03, Y34, Y49 | Low. The expansion markets were not researched in depth |
| Founder advantage | **U** | — | — |

### 11. Critical risk and next test

**Critical risk.** Nobody pays for neutrality. The OEM writes the contract and gains nothing from naming a third-party classifier. The owner already gets an independent figure from Clir-type tools. Without the clause, the product is one more owner-side recalculator whose core decision is a lookup table.

**Next test (proposed; not run): a disputed-item audit plus a clause ask.** Four weeks; calls and document review only.

- **Method.**
  - Obtain 12 months of availability reconciliation records (disputed-item lists and how each was settled) from three wind owners. Owner asset managers, or a reconciler such as Natural Power or PEAK Wind, could supply them.
  - Classify every disputed item by what settled it:
    - (a) the code table or precedence rule;
    - (b) work-order or log text;
    - (c) facts outside the logs;
    - (d) definition or contract interpretation;
    - (e) data or measurement error.
  - In parallel, ask two OEM service commercial leads and the ESCA secretariat whether they would name a published, pinned method as the first-instance decider in one new contract.
- **Pass (all three):**
  - group (b) holds at least 30% of disputed LD and bonus value across the three owners;
  - the median disputed value is at least US$50k per 100 MW a year;
  - at least one OEM or buyer alliance agrees in writing to trial a named method on one contract.
- **Kill (any one):**
  - group (b) is under 15% of disputed value;
  - the median disputed value is under US$20k per 100 MW a year;
  - no OEM and no buyer alliance will name a third-party method.

### 12. Recommendation (opinion)

**Do not add.**
- The "self-scored contract" pattern fails here because the contract already pre-scores each event with a fixed code table, and both sides have tools.
- One small piece could be kept, as a feature rather than a company: flag events where the service-report text contradicts the code allocation, for example "waiting for crane" during a Manufacturer-coded stop. It would be offered to an owner-side reconciler such as Clir, PEAK Wind or TWAICE.
- If the user wants to keep the neutral-verdict thesis alive, BESS buyer standardisation through ESCA is the only place with institutional pull. The dispute there is capacity measurement, which is a different product.

### 13. Check of the hunter's claims

| Hunter claim | Result | Evidence |
|---|---|---|
| The measured party computes the figure | **Confirmed.** Every contract read has the contractor calculate, but always with monthly joint review, audit rights and payment of the undisputed portion | Y03, Y07, Y09, Y36 |
| Both sides can already reach the data (SCADA audit rights) | **Confirmed** for the inputs availability needs. Restrictions apply to high-resolution and controller data | Y05–Y07, Y38–Y40 |
| Clir: "the party calculating your contractual availability is usually the party being measured by it" | **Not found** on the Clir wind page as fetched on 2026-12-20. The page says it "validates OEM calculations" and offers "one independent view of availability" to OEMs and others | Y17 |
| Power Factors Unity auto-classifies downtime | **Confirmed, with a limit.** The categories are operational (downtime, curtailment, underperformance), not contractual. Bazefield separately ships contractual categorisation (snippet) | Y18, Y19 |
| Natural Power saved more than £160k in bonuses on a 50 MW farm | **Confirmed, with nuance.** The gap came from the OEM's data presentation, and the bonus claim fell after a contract review. It was not a per-event classification win | Y15 |
| A law firm calls the warranty central and recommends audit rights, quarterly reconciliation and a dispute mechanism | **Confirmed.** No frequency data given | Y13 |
| German courts ruled on availability guarantees in 2025 and 2026 | **Confirmed, but misleading as support.** Two of three rulings concern clause validity and the damages measure. The attribution case turned on access roads | Y10–Y12 |
| Typical warranted level 93–97% | **Confirmed** (Germany) | Y10 |
| BESS LDs capped at 1–3× the annual service fee | **One source** (POWER, Nov 2026). Foley says expectations vary | Y35 |
| Sandia poster: a site missed its guarantee and the LD review method was undocumented | **Confirmed.** It is a consultant's composite case at a Sandia forum, not Sandia research | Y36 |
| Nobody offers a classifier both parties name in the contract | **Confirmed absence.** But Siemens Gamesa runs an OEM-hosted joint adjustment log, and ESCA names an independent analytics role for BESS | Y27, Y32, Y34 |
| Market about US$50–240M a year | **Partly.** About US$37–171M on my inputs, and it is the whole contested category, not the neutral slice | Y41–Y47 |
| Thousands of events per farm a year make it worth running on every item | **True but beside the point.** Almost all are mapped by the code table; the disputed residue is small | Y04, Y15 |

## Evidence

All sources were checked on 2026-12-20. "Read" means I fetched the page. "Read (agent)" means a research sub-agent in this vetting fetched it. I re-read the SCPPA, Clifford Chance, Natural Power, Clir, Siemens Gamesa and volytica sources myself. "Search summary" means only the search tool's summary was seen. PDFs that came back as binary were converted to text locally.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| Y01. IEC 61400-26-1:2019 replaces TS 26-1, 26-2 and 26-3. Its categories "unambiguously describe" operation; it "specifies category priority" for concurrent categories and entry and exit criteria; it "does not prescribe how availability indicators shall be calculated"; stakeholders agree on uncertainty | [IEC 61400-26-1:2019 preview (iTeh)](https://cdn.standards.iteh.ai/samples/101844/b8d7e53db9fa40b3a6fcdd1e8ec34141/IEC-61400-26-1-2019.pdf) | 2019 / 2026-12-20 | Standard; read, preview pages only (scope and contents); normative section 5 not seen |
| Y02. Contractual availability is negotiated, with carve-outs (for example 40 hours of maintenance "flagged by the OEM as 'available'"); states are non-exclusive and need a precedence order; the example manufacturer definition counts grid, BoP and weather-impeded maintenance as available | [DNV GL white paper EAA-WP-15 (mirror)](https://www.ourenergypolicy.org/wp-content/uploads/2017/08/Definitions-of-availability-terms-for-the-wind-industry-white-paper-09-08-2017.pdf); [DNV page](https://www.dnv.com/publications/definitions-of-availability-terms-for-the-wind-industry-229137/) | 2017-08-09 / 2026-12-20 | Advisory white paper; read; dated, cites the 2011 TS |
| Y03. SCPPA template: the O&M contractor calculates MAA = AEP/(AEP+ED), counting only events attributed to Manufacturer in the Event Code Allocation Table; Excluded Events list; parties meet at least monthly, adjustments by mutual agreement, then dispute resolution after 15 days; PAA 97%; LD = (PAA−MAA) × min(US$80/MWh, average price) × energy; bonus at 50%; undisputed portion paid; owner audit rights with 30 days to dispute | [SCPPA Linden O&M Agreement Template](https://scppa.org/wp-content/uploads/2026/01/SCPPA-Linden-OM-Agreement-Template.pdf) | 2026-01 / 2026-12-20 | Owner-drafted RFP template, not a signed deal; read (PDF converted locally) |
| Y04. Exhibit H lists about 380 REpower event codes, each with one fixed allocation: about 302 Manufacturer, about 29 Normal Operation, about 23 Environmental, about 20 Utility, 6 Owner | Same as Y03, Exhibit H | 2026-01 / 2026-12-20 | My count from the text extract; approximate because of PDF layout; one turbine model |
| Y05. The O&M contractor must make "all WEC Data" available to the owner without charge, keep a daily event and downtime log, send monthly summaries, signed service order reports and monthly reports with MAA and event codes | Same as Y03, Exhibit B | 2026-01 / 2026-12-20 | Template; read |
| Y06. Same site: "manufacturer" vs "commercial" availability 85.73% vs 99.79% (2022), 91.6% vs 98.6% (2023), 94.4% vs 94.5% (2024); one bidder offered no availability guarantee; another asked for LDs as a percentage of the annual fee; owner holds the Bachmann server and controller passwords | [SCPPA Linden RFP clarifying Q&A](https://scppa.org/wp-content/uploads/2025/10/Clarifying-Questions-Linden-Wind-2025-RFP-WEC-OM-10_20_2025.pdf) | 2025-10-20 / 2026-12-20 | Primary; read (converted locally); labels not defined; one site |
| Y07. Vestas–MGE O&M: PAA 90% then 95%; LDs at US$50/MWh; bonus above 96% at 50%; Error Code Allocation Table; supplier calculates; reconciliation meeting; data within 10 business days; AAA arbitration; fee US$45,875 per turbine a year | [SEC exhibit 10.4](https://www.sec.gov/Archives/edgar/data/61339/000006133906000020/ex104.htm) | 2006-09-29 / 2026-12-20 | Signed contract; read (agent); 20 years old, one US deal |
| Y08. Offshore O&M contractors are "reluctant to offer a cap of 100% of the annual fee" and seek sub-caps; whether deemed availability is 100% or past performance "is often heavily negotiated"; shift to yield-based guarantees | [Clifford Chance briefing](https://cliffordchance.com/content/dam/cliffordchance/briefings/2017/03/client-briefing-offshore-wind-operation-and-maintenance-om-agreements.pdf) | 2017 / 2026-12-20 | Law-firm briefing; read (converted locally); offshore, dated |
| Y09. Standalone sites "usually guarantee an AA of ~95%"; independent verification of "the contractor's AA calculation will reduce errors in the attribution of downtime" | [Welsh Government guidance](https://www.gov.wales/renewables-operation-monitoring-and-maintenance-contracts-html) | 2026-02-17 / 2026-12-20 | Government guidance for small and community generators; read (agent) |
| Y10. German guarantees "usually between 93% and 97%"; LG Hamburg 415 HKO 28/24 upheld a clause limiting the operator to availability compensation for control-system shutdowns; "only a few" decisions exist | [Legal500 syndication of the Taylor Wessing note](https://www.legal500.com/intelligence/germany/energy-and-natural-resources/court-ruling-on-the-effectiveness-of-availability-guarantees-for-wind-turbines); [Taylor Wessing original](https://www.taylorwessing.com/en/insights-and-events/insights/2025/07/windenergieanlagen-urteil-zur-wirksamkeit-von-verfuegbarkeitsgarantien) | 2025-07-31 / 2026-12-20 | Law-firm summary; read (agent) via Legal500; original returned 403; judgment not read |
| Y11. LG Flensburg 6 O 49/24: claim for market-price damages on top of tariff-based availability compensation dismissed | [Taylor Wessing](https://www.taylorwessing.com/en/insights-and-events/insights/2026/03/lg-flensburg-kein-anspruch-auf-berechnung-eines-schadensatzes-nach-massgabe-des-marktpreises) | 2026-03 / 2026-12-20 | **Search summary only** (403) |
| Y12. LG Hamburg 307 O 76/24 (12 Mar 2026): 95% guarantee; a month-long standstill caused by the operator's missing access roads and crane pads; the turbine was deemed available, so no LDs were due | [Taylor Wessing](https://www.taylorwessing.com/en/insights-and-events/insights/2026/04/hamburg-regional-court) | 2026-04-23 / 2026-12-20 | **Search summary only** (403); appeal status unknown |
| Y13. Availability warranties are "the commercial centrepiece of O&M agreements"; flashpoints are LD start dates, baselining and the scope of deemed events; recommends a closed list of deemed events, quarterly reconciliation, SCADA audit rights and a streamlined dispute mechanism | [Ashurst Perkins Coie, Part III](https://www.ashurstperkinscoie.com/en/insights/caught-in-the-crosswinds-navigating-the-surge-in-wind-energy-disputes-part-iii/) | 2026-03-19 / 2026-12-20 | Law-firm article; read (agent); no counts or amounts |
| Y14. Large disputes are about defects and delay: Vineyard Wind v GE Vernova (about US$545M claimed); Diablo v Fluence (US$229.1M sought on about a US$238M contract). No public award on availability categorisation found; ICC 2024 shows energy at 20.5% of 841 cases with no availability breakdown | [Offshore magazine opinion](https://www.offshore-mag.com/special-reports/blog/55372819/opinion-lessons-from-the-vineyard-windge-vernova-dispute); [BEST magazine](https://www.bestmag.co.uk/fluence-energy-and-diablo-energy-storage-in-contract-dispute/); [ICC statistics 2024](https://iccwbo.org/news-publications/news/icc-dispute-resolution-statistics-2024/) | 2024-01-05; 2025–26; 2025-06 / 2026-12-20 | Vineyard and ICC are search summaries; BEST read (agent); arbitration is confidential, so absence is weak |
| Y15. 50 MW, 25 turbines: monthly gaps of "around 10%"; reduced to about 0.7% a year after the OEM's data presentation was fixed; residue open over "technical stops"; bonus claim withdrawn after contract review, saving about £160k; HV boundary work separate (>£300k) | [Natural Power case study](https://www.naturalpower.com/uk/project-detail/confidential-onshore-wind-farm) | Undated (page © 2026) / 2026-12-20 | Vendor case study; read; OEM not named |
| Y16. Owners had trouble trusting CA calculations submitted by operators and OEMs; reviews found "misclassified downtime events", "manual data-entry errors" and "inconsistent handling of derates and special systems such as anti-icing" | [Clir case page](https://www.clir.eco/new-standard-contractual-availability) | Undated / 2026-12-20 | Vendor marketing; read; no numbers |
| Y17. Clir "validates OEM calculations against each contract's own definitions", "identifies mislabelled downtime"; "Keep OEMs, service providers and offtakers working from one independent view of availability"; 350+ GW; AI layer through MCP. The hunter's quote was not found on the page | [Clir wind](https://www.clir.eco/wind); [Clir BESS](https://www.clir.eco/bess) | Undated / 2026-12-20 | Vendor pages; read; no price, customers unnamed |
| Y18. Unity APM: "Automatically categorize downtime, curtailment, and underperformance events"; REMI "AI-powered event summarization"; trained on more than 310 GW; 600+ customers; no contractual availability on the page | [Power Factors Unity APM](https://powerfactors.com/unity/asset-performance-management) | © 2024–2026 / 2026-12-20 | Vendor page; read |
| Y19. The Bazefield Availability app ships "Timebased IEC" and "Contractual Categorization" allocations, with an "ISP contractual" option | [Bazefield user manual](https://bazefield.freshdesk.com/support/solutions/articles/36000275666-doc-availability) | Undated / 2026-12-20 | **Search summary only**; manual behind login |
| Y20. Greenbyte ideas forum has an "Availability contracts" category; users ask to automate status-event categorisation "based on rules" and to exclude service hours | [Greenbyte Ideas](https://influence.powerfactors.app/forums/918697-greenbyte-ideas/category/352666-availability-contracts) | Undated / 2026-12-20 | **Search summary only**; page returned 410; user posts |
| Y21. Nispera: "Calculate and report contractual availability figures … based on your specific O&M agreements"; Fluence also offers availability guarantees as an integrator | [Nispera O&M one-pager](https://info.fluenceenergy.com/hubfs/Nispera%20One-Pagers_O&M%20Management_BR-033-01-EN.pdf) | © 2022 / 2026-12-20 | Vendor; read (agent); old document |
| Y22. Avathon calculates contractual time-based and energy-based availability with responsibility counters (OEM, owner, weather, grid); ML for reference energy | [Avathon knowledge base](https://kb.avathon.com/migration/renewables/wind-availability-calculations) | © 2026 / 2026-12-20 | Vendor; read (agent) |
| Y23. WindDeep software "identifies, categorizes and reassigns" downtime responsibility; Zelya adds an audit report and negotiation support | [WindDeep](https://www.winddeep.com/en/wind-power-services/contractual-availability-verification-audit-calculate-report.html) | © 2026 / 2026-12-20 | Vendor; read (agent); likely small |
| Y24. Delfos "automates the auditing of contractual availability"; claims 16+ GW and 50+ customers | [Delfos](https://www.delfos.energy/) | Undated / 2026-12-20 | Vendor; read (agent); method not disclosed |
| Y25. PEAK Wind: contract-aware warranty management with automated claims and carve-out allocation and "full transparency down to 10-minute intervals" | [WindEurope Annual 2026 poster PO202](https://windeurope.org/annual2026/conference/posters/PO202) | 2026 / 2026-12-20 | Conference abstract; read; no results given |
| Y26. UL event-log analysis gives "downtime and loss of energy by downtime type"; contractual availability as a loss category | [UL turbine diagnostic services](https://www.ul.com/services/turbine-diagnostic-services) | © 2026 / 2026-12-20 | Vendor; read (agent); report service |
| Y27. Siemens Gamesa Wind Dialogue / Global Reporting Tool: day-by-day yield-based and time-based availability; customer and Siemens register and comment on contractual adjustments "on a daily basis" | [Wind Dialogue page](https://testwinddialogueint.siemensgamesa.com/Content/siemens-wind-dialogue/index.html) | Undated / 2026-12-20 | OEM page; read; on a test subdomain; production status and method unknown |
| Y28. GE Vernova APM imports IEC event data, each event with an IEC state and a NERC state; users modify and split events; output is GADS | [GE Vernova GAA Wind docs](https://www.gevernova.com/software/documentation/cloud-apm/usw/gaa-wind-overview.html) | © 2026 / 2026-12-20 | Vendor docs; read (agent); North American reporting |
| Y29. Intertek WindAware offers "LTSA collaboration" with OEM role-based access; availability summaries only | [Intertek WindAware](https://www.intertek.com/asset-integrity-management/asset-performance-management-software/windaware/) | Undated / 2026-12-20 | Vendor; read (agent) |
| Y30. TWAICE: "KPIs that match your contract terms"; partial downtime counted; "independent data source, separate from the supplier"; "Both sides rely on it"; Warranty Tracker adds system availability for contractual guarantees | [TWAICE webinar deck](https://reneweconomy.com.au/wp-content/uploads/2026/10/TWAICE-Webinar-Decks.pdf); [TWAICE product update](https://twaice.com/product-updates/update-to-the-warranty-tracker) | 2026-10-14; 2025 / 2026-12-20 | Deck read (agent); product page search summary only (403) |
| Y31. ACCURE Warranty Tracker: "automated verification" to secure compensation; no availability categorisation found | [ACCURE warranty coverage](https://www.accure.net/battery-analytics-solutions/warranty-coverage) | © 2026 / 2026-12-20 | Vendor; read (agent) |
| Y32. ESCA launched by 22 buyers with 40+ GWh; open model BESS supply agreement; availability at system level; ICC arbitration | [ESS News](https://www.ess-news.com/2026/10/14/buyers-launch-open-model-contract-for-utility-scale-bess-procurement/) | 2026-10-14 / 2026-12-20 | News; read (agent); contract text not read; no OEM members confirmed |
| Y33. Hunter notes: availability verdict pitch, incumbent check and market estimate of US$50–240M | [Round 3 hunter notes](../sources/2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md) | 2026-12-20 / 2026-12-20 | Internal; mostly snippets and memory |
| Y34. Availability is "already a major point of dispute"; the supplier "should not be the sole arbiter"; disputes centre on subcomponent underperformance; a 3–6% DC/AC gap can mean "hundreds of thousands of euros"; ESCA makes independent battery analytics a named role "on equal footing" | [ESS News op-ed](https://www.ess-news.com/2026/11/11/the-phew-we-have-a-warranty-fallacy-in-bess-contracts/) | 2026-11-11 / 2026-12-20 | Read; written by the volytica CEO, who sells diagnostics; ESCA claim not checked against the contract |
| Y35. BESS LTSA availability LD caps "commonly one to three times the annual service fee"; another firm says cap expectations are "less uniform"; "excused output" in storage offtake agreements | [POWER magazine](https://www.powermag.com/bess-bankability-managing-commercial-risk-in-utility-scale-bess-projects/); [Foley](https://www.foley.com/insights/publications/2026/09/pitfalls-in-bess-contracts-with-new-counterparties-part-1/); [DWT](https://www.dwt.com/blogs/energy--environmental-law-blog/2026/02/managing-performance-risk-battery-energy-storage) | 2026-11-09; 2026-09-08; 2026-02-25 / 2026-12-20 | Read (agent); single consultant author for the cap range; DWT is about offtake, not LTSAs |
| Y36. Entergy BESS availability exhibit: guaranteed "[98]%"; LDs per 1% shortfall, sole remedy; capacity-based per 15-minute interval; force majeure the only excuse; O&M contractor calculates and supplies raw data monthly. Sandia forum poster: a composite site underperforms its guarantee and "the LD review method is not formally documented"; recommends formal monthly review of LD calculations | [Entergy RFP exhibit G-2](https://rfp.entergy.com/ENTRFP/SEND/2021ETIRenewablesRFP/Documents/07152021/RFP%20Docs/Appendix%20H%20%28OM%20Agreement%29%20%28Exhibit%20G-2%20-%20Guaranteed%20BESS%20Availability%29_final.pdf); [ESSRF 2026 poster](https://www.sandia.gov/app/uploads/sites/163/2026/06/2026ESSRF_HAN_ADAM_poster.pdf) | 2021-07; 2026-06 / 2026-12-20 | Entergy: buyer draft with the rate blank, read (agent). Poster: read (converted locally); consultant authors, composite case |
| Y37. DNV verified Fluence's fleet availability at 98.7% MW-weighted; full report released only with Fluence's approval | [energy-storage.news](https://www.energy-storage.news/dnv-verifies-98-7-availability-of-fluences-global-battery-energy-storage-fleet/) | 2026-06 / 2026-12-20 | **Search summary only** (403) |
| Y38. Owners accuse Vestas of withholding real-time data and charging "thousands of euros per turbine each year" for its toolkit; owners receive delayed 10-minute averages; Vestas denies blocking customers' data; EU Data Act since 12 Sep 2025; "Daten stärken Wind" alliance | [Ingeniøren](https://ing.dk/artikel/vestas-accused-digital-slavery-wind-turbine-industry-mafia) | "22 October", year not shown (probably 2025) / 2026-12-20 | Trade press; read; critical framing; nothing on availability |
| Y39. Data Act schema: OEM as data holder; the operator lacked vibration data the OEM had; crane and part lead times over 12 months; business-interruption loss can exceed €500k despite full service | [Turbit slides, Bundesnetzagentur Data Act event](https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/DataAct/Veranstaltungen/_DL/260922/3_Turbit.pdf) | 2026-09-22 / 2026-12-20 | Vendor advocacy; read (converted locally) |
| Y40. OEM LTSAs "rarely include the provision of data for enhanced monitoring, advanced analytics, and performance optimisation purposes" | [RES blog](https://www.res-group.com/resources/wind-turbine-data-independence/) | 2023-10-23 / 2026-12-20 | Owner and ISP blog; read; about high-frequency data |
| Y41. BWE service survey: 197 operators, 2,903 turbines, 2,095 OEM-serviced, 92.6% of OEM questionnaires on full service; no availability item | [BWE Service-Umfrage 2024](https://www.windindustrie-in-deutschland.de/f/b519/0/65aeb73f9ce2a4784d652425/20240116_BWE_Service_Umfrage_2024.pdf) | 2024-01 / 2026-12-20 | Read (agent); self-selected German members; the 2026 edition returned 404 |
| Y42. 1,299 GW of wind installed at end-2025, 165 GW added in 2025; China 640.5 GW | [GWEC release](https://www.gwec.net/news/global-wind-installations-rise-record-40-as-industry-charts-way-out-of-energy-crisis); [Energía Estratégica](https://www.energiaestrategica.com/energiaestrategica/en/notes/la-energia-eolica-crece-40-a-nivel-global-se-instalan-165-gw-en-2025-quienes-lideran-el-mercado) | 2026-04 / 2026-12-20 | **Search summary only** |
| Y43. Cumulative installs at end-2025: Vestas >201 GW, Goldwind 163, Siemens Gamesa 148, GE Vernova 125, Envision 103 | [GWEC OEM release](https://www.gwec.net/news/gwec-records-sharp-rise-in-wind-turbine-installations-as-five-oems-exceed-100-gw) | 2026-05-14 / 2026-12-20 | Industry body; read; installed, not serviced |
| Y44. Vestas: 161 GW under service, €38.7bn service backlog, average contract about 11 years | [Vestas annual report announcement](https://www.vestas.com/en/media/company-news/2026/vestas-annual-report-2025---generating-value-amidst-gro-c4302973); [Q4 2025 transcript](https://www.roic.ai/quote/VWSB.DE/transcripts/2025-year/4-quarter) | 2026-02-05 / 2026-12-20 | **Search summary only**; the 11-year figure is from a transcript, period unclear |
| Y45. About 307 GW / 747 GWh of storage cumulative at end-2025, excluding pumped hydro | [pv magazine on BNEF](https://www.pv-magazine.com/2026/05/11/bloombergnef-confirms-energy-storage-has-reached-the-100-gw-era/) | 2026-05-11 / 2026-12-20 | **Search summary only**; annual and cumulative figures are mixed in some reports |
| Y46. GreenBridge.AI benchmarking list prices per site a year: wind US$28.8k (≤50 MW), US$43.2k (50–150 MW), US$60k (≥150 MW); solar or BESS US$18k, US$24k, US$36k | [AWS Marketplace listing](https://aws.amazon.com/marketplace/pp/prodview-nrjuvk2zrfbfa) | Undated (© 2012–2026) / 2026-12-20 | Read; benchmarking, not contractual availability; a price anchor only |
| Y47. TWAICE about US$5–15k per average BESS site a year | [Travelers Innovation Network](https://innovationnetwork.travelers.com/solution/hub/80) | Undated / 2026-12-20 | **Search summary only**; third-party listing tied to a discount programme |
| Y48. Independent engineers have an operations-monitoring phase; DNV lender reports cover availability; no evidence found of IEs re-determining the contractual figure | [World Bank sample ToR](https://ppp.worldbank.org/ppp-overview/practical-tools/sample-ppp-terms-reference/tor-technical-due-diligence-wind-power); [DNV operational monitoring](https://www.dnv.com/services/wind/energy-assessment/operational-monitoring-for-renewables/) | Undated / 2026-12-20 | **Search summary only**; absence after about 3 searches |
| Y49. Across 2,200 turbines, lost-energy proxies (nacelle wind speed, OEM power curve) carry regime-dependent error; verifying availability guarantees in SLAs named as a use case | [WindEurope Tech 2026 abstract](https://windeurope.org/tech2026/programme/presentations/237) | 2026 / 2026-12-20 | Research abstract; read (agent) |
| Y50. Kev quantisation: Q4 vs Q8 disagree on 3–6% of decisions; Q8_0 showed no flips against the reference; a neutral verdict must pin weights, quantisation, runtime and prompt | [Round 3 hunter notes](../sources/2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md) | 2026-12-20 / 2026-12-20 | Internal; from the Kev deep dive, not re-checked |

## Implications

- **Reject the "self-scored contract" framing for wind availability.** The measured party does calculate, but against a code table both sides signed, with monthly joint review. The fight is over the table, the carve-outs and off-SCADA facts, not over reading each event.
- **The lessons from earlier vettings hold:**
  - an incumbent already makes the decision (Clir and peers, plus Siemens Gamesa's joint log);
  - the decision is a rule (the code table plus IEC precedence);
  - the payer for neutrality does not exist (the OEM gains nothing).
- **Data access did not kill this one.** That is worth remembering for other owner-side energy ideas.
- **If anything is pursued, run the disputed-item audit in section 11 first.** It costs calls only, and it would show whether any disputed value sits in text a model could read.
- **For BESS, ESCA is the place to watch.** It is the only body found writing a neutral analytics role into contracts. Its disputes are about measurement, though, so a categorisation model is the wrong product there.

## Open questions

- How many disputed items does a typical wind site reconcile each year, and what share of their value is settled by work-order text rather than by the table, off-log facts or definitions?
- Is Siemens Gamesa's joint adjustment log live in production, and do other OEMs (Vestas, Nordex, GE Vernova) offer the same?
- What does ESCA's model contract actually say about independent analytics, and has any integrator signed it?
- Do lenders' independent engineers ever re-determine the contractual figure, or only report it?
- What do Clir, Power Factors and PEAK Wind charge for contractual availability reconciliation?
- What is the current global split of fleet between OEM, ISP and self-perform service?
- Is the D-003 scope fit (partial) acceptable to the user for back-office tools that read machine-state logs?
