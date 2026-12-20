# The ADAS crash-notice gate does not survive: 91% of crash-order reports start from telematics, text-sourced reports run about three a year per carmaker, and carmakers already screen that text for TREAD reporting

- **Space:** Physical AI (scope fit assessed in section 7; it does not fit D-003 as written)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: do not add (opinion).** The legal duty is real and live, but the text channel carries almost none of the reportable crashes. Since June 2025, 91% of Level 2 reports and 88% of automated-driving reports cite telematics as the source. Outside Tesla, about 64 text-only reports a year are spread across about 20 carmakers [D09, D10].
- **The buyers that do depend on text already screen it.** Every carmaker must read claims and notices for death and injury under TREAD early warning reporting. Honda patented an NLP reportability classifier in 2018. Since 2020, NHTSA consent orders have required Hyundai, Kia, Volvo Group and Daimler Truck to build safety data analytics, with US$5M–40M performance obligations [D18, D21, D24–D27].
- **The hunter's enforcement evidence does not show missed text.** Cruise was penalised for leaving known facts out of its reports. Tesla's late reports came from a telematics data-collection fault, although NHTSA's letter also asks how Tesla handles complaints, lawsuits and a fatal crash reported in the news [D14–D16]. No penalty has been found for a missed complaint, claim or media notice.
- **There is a small, real gap.** A desk audit of public NHTSA complaints found four non-Tesla complaints that allege a Level 2 system was on and that airbags deployed. Two match a filed report and two do not, including a Nissan Leaf whose owner says the maker was told [D34]. The tally is small and rests on my own reading.
- **The market is too small, and the idea is out of scope.** NHTSA names 106 reporting entities, but only 39 filed any report in 17 months. NHTSA puts the whole industry's reporting labour at US$2.4M a year. The product reads text and perceives nothing, and the in-scope fleets get notice from their own vehicles [D03, D11].

## Question

Does a cheap, typed, per-item model that screens every inbound text a carmaker or automated-driving operator receives for a crash reportable under NHTSA's Standing General Order (SGO) have a real problem, buyer and gap against incumbents? Does it fit Physical AI under D-003? Would a multi-regime "physical AI incident intake" be stronger?

- The idea is pick 2 in the [hunter notes](../sources/2026-12-20-decision-hunt-notes/round-2-imputed-knowledge.md).
- Queries, data analyses and raw findings are in the [working notes](../sources/2026-12-20-vet-adas-crash-notice-gate-notes/notes.md).
- Model accuracy is out of scope by instruction. No buyers were interviewed, no vendor demo was taken and no model was run.
- nhtsa.gov refused every fetch. The order's text was read where the May 2026 Federal Register notice quotes it, and NHTSA's own data files were downloaded from static.nhtsa.gov. The search budget ran out before the EU and state checks, so a few rows rest on memory and are marked.

## Findings

### 1. The order: broad notice, five-day clock, in force to at least 2029

- **Notice.** The third amended order defines notice "more broadly than in 49 CFR 579.4". It covers information "from any internal or external source and in any form". The listed sources include media reports, consumer or customer reports, claims, demands and lawsuits. An unverified allegation counts. Learning of a crash only from another entity's report does not [D01].
- **Categories and deadlines** [D02, D36]:

| Request | What | Deadline |
|---|---|---|
| 1 (ADS and Level 2) | Crash with the system engaged within 30 seconds before the crash, plus hospital transport, fatality, airbag deployment or a vulnerable-road-user strike. ADS also adds tow-away | 5 calendar days after notice |
| 2 (ADS only) | Other crashes with property damage likely over US$1,000, single-vehicle, or where the vehicle struck something | 15th of the following month |
| 3 (updates) | Materially new information on listed fields | 15th of the following month |

- **What the 2025 revision loosened** [D35, D36, D08]:
  - It removed the 1-day and 10-day reports and the duplicate reports by several entities.
  - It dropped monthly "nothing to report" filings and added a property-damage floor.
  - It made tow-away an ADS-only trigger.
  - NHTSA says most crashes that were reportable before remain reportable.
- **Status in late 2026.** The order has not been loosened further.
  - OMB approved its reinstatement on 2026-08-28, valid to 2029-08-31 [D05].
  - A codification rule (RIN 2127-AM63) was slated for a proposal in July 2026, and none was published by 2026-12-08 [D06, D07].
  - The draft rule would "consider" expanding the reportable incidents and adding fleet-size and mileage reporting [D06].
  - The September 2025 claim that the order would "expire in April 2026" referred to the lapsed paperwork approval, since reinstated [D37, D05].
- **Who reports.** 106 entities were named in May 2026, against about 114 before. NHTSA estimates 43 Level 2 and 67 ADS respondents [D03]. In the public data, only 39 distinct entities filed any report between June 2025 and November 2026 [D11].
- **What NHTSA thinks it costs.** Two hours per report: an engineer for one hour, then an engineering manager, a lawyer and an IT manager for 20 minutes each. That is US$252.58 a report and US$2.43M a year for the whole industry. NHTSA adds that most entities "have more than five years of experience and established internal processes" [D03].
- **NHTSA checks the text channel itself.** It reviews "police reports, media reports, and consumer complaints" to make sure reportable crashes are reported. It rejected a commenter's call for verification gates and audit ledgers [D04].

### 2. Where notice actually comes from: NHTSA's own data

I downloaded NHTSA's third-amendment SGO files (June 2025 to November 2026) and counted the "Source" fields on the latest version of each report [D09, D10, D13].

| | Level 2 ADAS | ADS |
|---|---|---|
| Incidents | 3,064 (about 2,100 a year) | 1,948 (about 1,340 a year) |
| Entities that filed | 22 | 20 |
| Largest filer | Tesla 2,739 (89%) | Waymo 1,608 (83%) |
| Telematics listed as a source | 2,779 (91%) | 1,713 (88%) |
| Complaint or claim listed | 113 | 10 |
| Media listed | 38 | 1 |
| Field report listed | 40 | 315 (the operator's own staff) |
| Text-only sources, no telematics | 183, of which 94 outside Tesla | Mostly own field staff and testing |

- **ADS fleets do not need a text gate.** Robotaxi and trucking operators learn of crashes from their own vehicles and staff. Complaints were a source in 10 of 1,948 reports.
- **The text-dependent buyers are a handful of carmakers.** Since June 2025, every report from Subaru (20) and Kia (14) came from complaints or claims, as did 9 of Toyota's 10 reports and 5 of Honda's 7. BMW's came mainly from field reports.
- Outside Tesla, the text-only count is about 64 reports a year across about 20 makers. That is about three a year for each maker (my arithmetic; an estimate).
- **The 2025 narrowing cut the text channel.** Before June 2025, complaints or claims were a source in 18% of Level 2 reports. Honda filed 113 reports in four years, 109 of them from complaints. It has filed 7 since [D12].

### 3. Enforcement: real duty, but no penalty for missed text

| Case | What happened | Was the cause unread text? |
|---|---|---|
| Cruise consent order, US$1.5M (Sept 2024) | Its 1-day and 10-day reports left out that the car dragged the pedestrian. NHTSA said Cruise "was aware" when it filed | **No.** It was an omission of known facts [D14] |
| Tesla audit query AQ25002 (opened 2025-08-19) | Many reports were filed "several months or more" late. Tesla blamed a data-collection issue | **Mostly no.** The cause was telematics and module communication. But NHTSA's letter also asks how Tesla handles notice from complaints and lawsuits that telematics does not corroborate. It asks why a fatal crash reported in a September 2025 news article was not reported [D15, D16] |
| AQ25002 outcome | Tesla's November 2025 response is fully confidential. No closure or penalty was found, and Foley says NHTSA has used no consent orders in 2026 | Unknown [D17, D07] |

- **Penalty ceiling.** US$27,874 per violation per day, up to about US$139M for a related series [D16, D07].
- **The "own unstructured text" failure is real under TREAD, not the SGO.**
  - Honda paid US$70M in 2015 for 1,729 unreported death and injury claims, which it blamed on data-entry and programming errors and an "overly narrow" reading of the rule [D22].
  - FCA paid US$70M in 2015 for coding errors in its early warning system [D23].
  - Volvo Group North America paid US$130M in 2023, partly for unreported death and injury incidents and field reports [D24].

### 4. The wider regime: TREAD early warning reporting is already staffed and automated

- **Definitions.** Under 49 CFR 579.4 [D18]:
  - A "claim" includes lawsuits, notices of litigation and subrogation requests.
  - A "notice" is a document "other than a media article".
  - Field reports include those from dealers and fleet operators.
- **Who reports.** Carmakers report death and injury incidents from claims and notices every quarter [D19]. NHTSA's paperwork estimate for Part 579 is 142,593 responses and 51,327 hours a year [D20].
- **So the carmakers that rely on text already read every claim and notice for death or injury.** The SGO question adds one more check: whether a Level 2 system was engaged. Media is the only channel the SGO adds beyond TREAD's claims and notices (opinion).
- **How it is handled today:**
  - **In-house NLP.** Honda's patent US10839618 (filed 2018, granted 2020) describes a system that decides whether each consumer message must be reported to NHTSA under early warning rules [D21].
  - **Consent-order builds.** NHTSA has required safety data analytics with performance obligations: Hyundai US$40M (including a test lab), Kia US$16M, Volvo Group US$20M. Daimler Truck's order required a data analytics program and US$5M of safety spending [D24–D26].
  - **Consultancies.** Deloitte built NLP that sorts complaint narratives into safety categories for an unnamed carmaker under a consent order. It says issues are now found about 18 months earlier [D27].
  - **Tooling history.** Early warning tools have existed since 2004–2005 (IBM with SAS, Syncata with Cypress) [D33].

### 5. Incumbents

| Vendor or route | What it does | Threat to the idea |
|---|---|---|
| Carmakers' early warning teams and NLP (Honda patent; consent-order builds) | Read every claim and notice for death or injury; some classify message text with NLP | **High.** The payer already built the screen; the SGO check is one more field (opinion) [D21, D24–D27] |
| Deloitte and similar integrators | Build consent-order safety analytics, including NLP over complaint narratives | **High** at large makers [D27] |
| Axion (formerly Axion Ray) | Detects field quality issues from warranty, call-centre, field and telematics data. Named customers include Harley-Davidson, Winnebago, Cummins and DENSO. No NHTSA, TREAD or SGO language | Medium. It holds the data at suppliers and vehicle makers; no automaker or regulatory module found [D28] |
| Viaduct | Early-issue detection for vehicle makers from telematics, diagnostics and claims; says it works with more than five major makers | Medium. Detects defects, not reportability [D29] |
| Applied Intuition, Foretellix | Drive-log triage, scenario generation | Covers the ADS telemetry side; no intake product [D30] |
| Sedgwick | Recall services; wrote about the SGO | Low. No detection service found [D31] |
| Start-ups, 2024–2026 | None found selling SGO or early-warning intake | Absence after three searches [D32] |
| Meltwater, Brandwatch; Guidewire, Origami | Not checked; search budget ran out | Unknown |

- **The hunter's "no vendor found" holds for a packaged SGO product.** It does not hold for the decision itself, which carmakers and their consultants already make on the same text.
- **One unidentified company, Robo Shepherd Inc., commented on NHTSA's 2026 notice.** NHTSA describes its proposal and others' as real-time verification gates and cryptographic audit ledgers, and declined them [D04]. I could not identify the company.

### 6. Is there an unreported-notice gap? A small desk audit

I screened NHTSA's public complaint file for complaints received between 2025-06-16 and 2026-11-30 [D34]:

- **113,794** unique complaints in the window.
- **51** non-Tesla complaints marked as crashes that name a Level 2 feature and a severity word.
- **4**, on my reading, allege that a Level 2 system was engaged **and** that airbags deployed.
- **2** of those 4 match a filed SGO report by make, model, model year, month and state: a 2025 GMC Sierra EV (New Jersey) and a 2021 Subaru Ascent (Idaho).
- **2** do not:
  - a 2017 Acura MDX in California, November 2025, where the owner says the lane-keeping and AcuraWatch systems were active and airbags deployed;
  - a 2026 Nissan Leaf in Maryland, September 2026, where the owner says ProPILOT Assist was engaged, airbags deployed and "the manufacturer was notified".
- **About 5 more** are ambiguous: they mention lane-keeping that "appeared to intervene", or injuries with no stated hospital visit. A model should abstain on these.

**Reading (opinion).** Under-reporting from text probably exists, and NHTSA can see the same public complaints. But across every non-Tesla carmaker the public channel yields about three on-face reportable allegations a year. Even if an automaker's own call centre and claims queues hold 10 to 50 times as many, a gate would surface a few dozen items a year across the whole industry (estimate).

### 7. Scope fit (D-003)

- **The subject is physical AI. The product is not.** Physical AI scope includes "deployment and fleet operations", and an automated-driving fleet's crash reporting is fleet operations. But the gate reads complaints, claims, lawsuits and news. It perceives and interprets nothing physical.
- **The in-scope buyers do not need it.** ADS fleets get notice from their own telemetry and staff [D10]. The buyers who need it are Level 2 carmakers' early-warning and legal teams, which is automotive compliance.
- **Consistent with earlier calls.** The device-complaint gate was judged outside D-002 and D-003 for the same reason ([vetting report](2026-12-20-vet-device-complaint-gate.md)). Adding this idea needs a scope entry in [DECISIONS.md](../../../DECISIONS.md); that is the owner's call.

### 8. Would a multi-regime "physical AI incident intake" be stronger?

| Regime | Who files, from what | Clock | Fit for a text gate |
|---|---|---|---|
| NHTSA SGO | 106 named entities; 91% from telematics | 5 days | Weak, as above [D09] |
| NHTSA early warning reporting | All carmakers; claims and notices | Quarterly | Served in-house and by consultancies [D18–D27] |
| California DMV AV collision report (OL 316) | AV testing and deployment permit holders, from their own fleets | 10 days | Weak: the operator already knows from telemetry `[M]` [D40] |
| FAA Part 107.9 | The remote pilot, after serious injury, loss of consciousness or over US$500 of property damage | 10 calendar days | Weak: the pilot is the witness, so no inbound text needs screening [D39] |
| EU AI Act Art. 73 | Providers of high-risk AI | 2–15 days | **Not in force.** Annex III duties start 2027-12-02 and product-embedded ones 2028-08-02. The Omnibus moved the Machinery Regulation to Annex I Section B, and vehicles already sit there, so Art. 73 does not apply to them directly `[M]` [D38, D41] |
| EU Machinery Regulation | Machinery makers | Applies from 2027-01-20; no fixed incident clock found `[M]` | Weak [D42] |

**Conclusion (opinion).** No. Each extra regime is either filed by the operator from its own data, not in force, or already served. The buyers also overlap, so a wider product adds modules per carmaker, not new buyers. As in the [product-safety red team](2026-12-20-redteam-product-safety-incident-gate.md), widening looks bigger on a slide and is weaker in the market.

## Scorecard

Assessments follow [FRAMEWORK.md](../../../FRAMEWORK.md). Scores are not summed. All evidence is desk research dated 2026-12-20.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | **2.** The duty is real and NHTSA checks text channels. But only about 64 text-only reports a year arrive outside Tesla, the only SGO penalty was for an omission, and no penalty for a missed text notice was found | D01–D04, D09, D12, D14–D17, D34 | Medium: NHTSA's own data, but under-reporting is by nature unseen, and my audit covers only public complaints |
| Buyer and budget | **2.** 106 named entities, but only about 15–20 carmakers depend on text. Early-warning and legal teams own the work. NHTSA prices all SGO filing labour at US$2.4M a year; money flows to safety analytics only after consent orders, and mostly to consultancies | D03, D09, D11, D24–D27 | Medium: no buyer interviews and no ACV comparables found |
| Product advantage | **2.** No packaged SGO intake product was found, but carmakers already screen the same claims and notices for TREAD, some with NLP. The SGO check is one field on that pipeline | D18, D21, D24–D29, D32 | Low to medium: a few searches per vendor; in-house tools are mostly invisible |
| Acquisition and distribution | **2.** The buyer list is public. But selling means entering carmaker safety and legal teams that buy through consultancies after consent orders, and no channel was found | D03, D11, D27 | Low: inferred, untested |
| Economics | **1.** Estimate: about 15–20 text-dependent carmakers at US$50K–150K a year gives a US ceiling of about US$0.75M–3M a year. The NHTSA labour figure and about three text reports per maker a year cap willingness to pay | D03, D09, D11 | Low: my arithmetic; no prices found |
| Feasibility and delivery | **3.** Inputs are the carmaker's own CRM, claims and legal records, plus public complaints and news. The hard part is mapping customer wording ("lane assist", "cruise") onto each maker's Level 1 and Level 2 features. Expect many abstains | D09, D34 | Medium: the public audit shows the data is reachable; private data access is untested |
| Repeat demand and expansion | **2.** The duty is renewed to 2029 and a rule may codify it, so use would recur. But expansion regimes are operator-filed, not in force, or already served | D05, D06, D38–D42 | Low to medium: several EU and state rows rest on memory |
| Founder advantage | **U** | — | No founder information provided |

**Lessons from earlier vettings that apply:**

- **The payer already built it.** Carmakers screen this text for TREAD, some with NLP.
- **The inputs are telemetry for 9 in 10 reports.** For ADS fleets and Tesla, the notice sits in data the gate never sees.
- **The buyer is too small.**
- **The decision is part rule.** The 30-second window, the severity triggers and US roads are rules. Only "does this text allege an engaged Level 2 system?" needs judgment.

## Critical risk

**The text channel holds too few reportable crashes per buyer, and those buyers already screen the same text for TREAD.** Since June 2025, about 64 text-only reports a year arrive across all non-Tesla carmakers, roughly three per maker [D09]. Those makers read every claim and notice for death or injury, some with NLP built under consent orders [D18, D21, D24–D27]. If a back-test on a maker's own records does not surface missed reportable crashes, nobody has a reason to pay.

## Next test

**A public-notice audit, then a paid back-test.** Six weeks in total.

1. **Desk audit (1 week, no cost).** Extend section 6 to all crash complaints since 2025-06-16 for the about 20 text-dependent carmakers. Add news reports and federal court filings that allege a crash with a driver-assistance feature engaged. Match each allegation against filed SGO reports by make, model, model year, month and state.
   - **Pass:** at least 10 on-face reportable allegations with no matching report, spread over at least 3 carmakers with 2 or more each.
   - **Kill:** fewer than 5 unmatched in total, or nearly all at one maker.
2. **Buyer test (4–5 weeks).** Show each maker's unmatched list to product-safety counsel at 5 text-dependent carmakers, or to their outside vehicle-safety counsel. Offer a back-test on 12 months of their own complaints, claims and legal intake at US$25,000.
   - **Pass:** at least 2 of 5 pay, and each back-test finds at least 3 items a year that counsel agrees should have been reported and were not.
   - **Kill:** none pays, or at least 3 of 5 say their early-warning pipeline already flags these items, or back-tests find fewer than 1 missed item per maker per year.

## Recommendation (opinion)

**Do not add.**

- The duty, the five-day clock and NHTSA's interest in text-sourced notice are all real.
- But 91% of notice arrives by telematics, and the remaining text belongs to about 20 carmakers who already screen it for TREAD.
- The idea also sits outside D-003.

If the owner wants to keep a thread open, the one-week public-notice audit in step 1 costs nothing and would show whether systematic under-reporting exists. Even a pass would point to a small service for carmakers' safety counsel, not to a Kev product, and would need a scope decision first.

## Check of the hunter's claims

| Hunter claim | Result | Evidence |
|---|---|---|
| Notice from any source and in any form starts the clock | **Confirmed.** The definition explicitly lists media, consumer reports, claims, demands and lawsuits, and counts unverified allegations | D01 |
| Some categories must be reported within days | **Confirmed.** 5 calendar days for Request 1; the 15th of the next month for ADS property-damage crashes and updates. The calendar-day standard dates from 2021 | D02, D03 |
| Cruise paid US$1.5M over a reporting failure | **Confirmed but irrelevant to the gate.** Cruise omitted facts it knew; it did not miss a notice | D14 |
| NHTSA opened an audit of Tesla's late reports in 2025 | **Confirmed.** AQ25002 opened 2025-08-19. The cause given was data collection, not unread text. NHTSA did ask about complaints, lawsuits and a news-reported fatal crash. No outcome found | D15–D17 |
| The order was loosened in 2025 | **Confirmed.** Not loosened further: renewed to 2029-08-31; codification pending | D05–D08, D36 |
| About 100 buyers | **Overstated.** 106 named, 39 filed any report in 17 months, and about 15–20 depend on text | D03, D11, D09 |
| No vendor sells notice detection | **Half right.** No packaged SGO product was found, but carmakers and consultants already run the decision on the same text for TREAD | D21, D27, D32 |
| EU AI Act Art. 73 postponed to December 2027 | **Partly.** Annex III duties start 2027-12-02 and product-embedded ones 2028-08-02. Vehicles and now machinery sit in Annex I Section B, so Art. 73 does not reach them directly `[M]` | D38, D41 |
| Scope tag is a stretch | **Agreed.** It reads text, and the in-scope fleets do not need it | D10 |

## Evidence

All sources checked 2026-12-20.

- **"Read"** means the page or file was opened and read.
- **"Snippet"** means only a search-result summary was seen.
- **`[M]`** means memory, not checked today.
- **"My analysis"** means my own count over NHTSA's downloaded data; the method is in the notes.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| D01. Third amended SGO "notice": "more broadly than in 49 CFR 579.4"; any internal or external source in any form; lists media reports, consumer or customer reports, claims, demands and lawsuits; facts "regardless of whether the manufacturer has verified"; excludes crashes known only from another entity's report | [Federal Register 2026-10363 (govinfo)](https://www.govinfo.gov/content/pkg/FR-2026-05-26/html/2026-10363.htm) | 2026-05-26 / 2026-12-20 | Primary; read. The order quoted inside an NHTSA notice; the order PDF itself refused the fetch |
| D02. Request 1: hospital transport, fatality, airbag or vulnerable-road-user strike (ADS adds tow-away), engaged within 30 seconds, due in 5 calendar days; Request 2: ADS property-damage crashes, due the 15th of the next month; Request 3: updates; 1-day track eliminated | Same as D01 | 2026-05-26 / 2026-12-20 | Primary; read |
| D03. 106 entities named (about 114 before); average of 110 expected; 43 Level 2 and 67 ADS respondents; 9,574 responses a year; 2 hours per report; US$252.58 per report; US$2,425,778 a year in total; "most of the reporting entities have more than five years of experience and established internal processes" | Same as D01 | 2026-05-26 / 2026-12-20 | Primary; read. NHTSA estimates, not measured costs |
| D04. NHTSA reviews police reports, media reports and consumer complaints to ensure reportable crashes are reported; notice rests on allegations; it declined verification gates and audit ledgers proposed by commenters including Robo Shepherd Inc. | Same as D01 | 2026-05-26 / 2026-12-20 | Primary; read. Robo Shepherd not identified |
| D05. OMB approved the reinstatement of collection 2127-0754 on 2026-08-28; it expires 2029-08-31 | [reginfo.gov ICR 202605-2127-005](https://www.reginfo.gov/public/do/PRAViewICR?ref_nbr=202605-2127-005); [history](https://www.reginfo.gov/public/do/PRAOMBHistory?ombControlNumber=2127-0754) | 2026-08-28 / 2026-12-20 | Primary; read |
| D06. RIN 2127-AM63 would largely codify the SGO and consider expanding incidents and requiring fleet-size and mileage data; NPRM scheduled for July 2026 (earlier February 2026) | [Unified Agenda, Fall 2025 edition](https://www.reginfo.gov/public/do/eAgendaViewRule?pubId=202510&RIN=2127-AM63); [Spring 2025](https://www.reginfo.gov/public/do/eAgendaViewRule?pubId=202504&RIN=2127-AM63) | 2025 / 2026-12-20 | Primary; read. Spring and Fall 2026 entries not seen |
| D07. As of 2026-12-08 the SGO remains in force with no proposed rule published; NHTSA has used no consent orders in 2026; penalties of US$27,874 a day up to about US$140M | [Foley & Lardner](https://www.foley.com/insights/publications/2026/12/autonomous-vehicles-and-advanced-driver-assistance-systems-nhtsa-safety-regulation/) | 2026-12-08 / 2026-12-20 | Law-firm summary; read |
| D08. Third amendment issued 2025-04-24, effective 2025-06-16; 517 ADS and 787 Level 2 alleged crashes reported June–December 2025; seven investigations and seven recalls through July 2026; most previously reportable crashes remain reportable | [Federal Register 2026-15483 (govinfo)](https://www.govinfo.gov/content/pkg/FR-2026-07-31/html/2026-15483.htm) | 2026-07-31 / 2026-12-20 | Primary; read |
| D09. Level 2 data since June 2025: 3,064 incidents from 22 entities; Tesla 2,739 (89%); telematics a source on 2,779 (91%); complaint or claim on 113, media on 38, field report on 40; 183 text-only, 94 outside Tesla (about 64 a year); Subaru 20 of 20 and Kia 14 of 14 from complaints or claims; Toyota 9 of 10 | [NHTSA SGO ADAS file](https://static.nhtsa.gov/odi/ffdd/sgo-2021-01/SGO-2021-01_Incident_Reports_ADAS.csv) | Data to Nov 2026 / 2026-12-20 | **My analysis** of the primary data; latest version per report ID. "Text-only" = complaint/claim, media, field report, law enforcement, NHTSA complaint or state agency, without telematics |
| D10. ADS data since June 2025: 1,948 incidents from 20 entities; Waymo 1,608 (83%); telematics on 1,713 (88%); field report on 315; complaint or claim on 10; media on 1 | [NHTSA SGO ADS file](https://static.nhtsa.gov/odi/ffdd/sgo-2021-01/SGO-2021-01_Incident_Reports_ADS.csv) | Data to Nov 2026 / 2026-12-20 | **My analysis** of the primary data |
| D11. 39 distinct entities filed any Level 2 or ADS report from June 2025 to November 2026 | D09 and D10 files | 2026-12-20 | **My analysis**; named entities with no crashes file nothing under the current order |
| D12. June 2021 to June 2025: 2,690 Level 2 incidents; complaint or claim a source on 497 (18%); Honda 113, 109 from complaints | [NHTSA SGO archive, ADAS](https://static.nhtsa.gov/odi/ffdd/sgo-2021-01/Archive-2021-2025/SGO-2021-01_Incident_Reports_ADAS.csv) | Data to Jun 2025 / 2026-12-20 | **My analysis** of the primary data |
| D13. Source-field definitions: Complaint/Claim; Field Report (employee or representative); NHTSA complaint ("posted" complaint, VOQ); Other Entity | [SGO data element definitions](https://static.nhtsa.gov/odi/ffdd/sgo-2021-01/SGO-2021-01_Data_Element_Definitions.pdf) | Undated / 2026-12-20 | Primary; read |
| D14. Cruise US$1.5M consent order (2024-09-30): its 1-day and 10-day reports omitted the post-crash dragging; NHTSA said Cruise "was aware" when it filed; corrective action plan and quarterly reports | [TechCrunch](https://techcrunch.com/2024/09/30/cruise-1-5-million-penalty-omitting-pedestrian-crash-details-regulator); [NHTSA release](https://www.nhtsa.gov/press-releases/consent-order-cruise-crash-reporting) | 2024-09-30 / 2026-12-20 | Press report read; NHTSA page refused the fetch |
| D15. AQ25002 opened 2025-08-19 after SGO review; about 2.6M vehicles; reports filed "several months or more" late; Tesla attributed the delay to a data-collection issue | [ODI opening resume](https://static.nhtsa.gov/odi/inv/2025/INOA-AQ25002-18184.pdf) | 2025-08-19 / 2026-12-20 | Primary; read |
| D16. AQ25002 information request: asks for Tesla's process for identifying reportable incidents by source, telematics outages, vehicle-module communication faults and automated data mining; its process for complaints and lawsuits "not corroborated by other Tesla data, such as telematics"; and why a fatal crash in a 2025-09-08 news article was not reported; states the penalty ceiling | [ODI information request](https://static.nhtsa.gov/odi/inv/2025/INIM-AQ25002-21153.pdf) | 2025-10-10 / 2026-12-20 | Primary; read |
| D17. Tesla's 2025-11-21 response was filed under a confidentiality request; no closure or penalty found | [Tesla confidentiality request](https://static.nhtsa.gov/odi/inv/2025/INRL-AQ25002-30871P1.pdf) | 2025-11-21 / 2026-12-20 | Primary; read. Absence of an outcome after two searches |
| D18. 49 CFR 579.4: a claim includes lawsuits, notices of litigation and subrogation requests; a notice is a document "other than a media article"; consumer complaint and field report definitions (field reports include dealers and fleet operators) | [Cornell LII, 49 CFR 579.4](https://www.law.cornell.edu/cfr/text/49/579.4) | Current / 2026-12-20 | Primary text via LII; read. eCFR not opened |
| D19. Early warning reporting requires quarterly reports, including death and injury incidents identified in claims and notices; the light-vehicle rule covers makers of 5,000 or more a year | [Federal Register 2009 EWR rule](https://www.federalregister.gov/documents/2009/09/17/E9-22365/early-warning-reporting-regulations); [Cornell LII subpart C](https://www.law.cornell.edu/cfr/text/49/part-579/subpart-C) | 2009; current / 2026-12-20 | Snippet |
| D20. Part 579 information collection: 142,593 responses and 51,327 hours a year; expires 2028-04-30 | [reginfo.gov ICR 202501-2127-002](https://www.reginfo.gov/public/do/PRAViewICR?ref_nbr=202501-2127-002) | 2025-04-15 / 2026-12-20 | Primary; read. Respondent count not shown |
| D21. Honda patent US10839618: an NLP system that decides whether to report a consumer message about a vehicle to a regulator under early warning rules; filed 2018-07-12, granted 2020-11-17 | [Google Patents](https://patents.google.com/patent/US10839618B2/en) | 2020-11-17 / 2026-12-20 | Primary; read. A patent does not prove deployment |
| D22. Honda US$70M (2015-01-08): 1,729 death and injury claims unreported, 2003–2014; data-entry or programming errors and an overly narrow reading | [US DOT release](https://www.transportation.gov/briefing-room/us-department-transportation-fines-honda-70-million-failing-comply-laws-safeguard); [NPR](https://www.npr.org/2015/01/08/375923180/honda-fined-70-million-for-underreporting-safety-issues) | 2015-01-08 / 2026-12-20 | Snippet |
| D23. FCA US$70M (2015-12-10) for under-reported death and injury claims; FCA blamed coding errors in its early warning system | [Fortune](https://fortune.com/2015/12/10/fiat-chrysler-fine/); [CBS News](https://www.cbsnews.com/news/fiat-chrysler-fined-70-million-for-safety-data-slips) | 2015-12-10 / 2026-12-20 | Snippet |
| D24. Volvo Group North America US$130M (2023-01-27): late recalls, unreported death and injury incidents and field reports; US$20M to build safety data analytics infrastructure | [NHTSA release](https://www.nhtsa.gov/press-releases/consent-order-volvo-group-north-america); [FreightWaves](https://www.freightwaves.com/?p=486044) | 2023-01 / 2026-12-20 | Snippet; NHTSA page refused the fetch |
| D25. Hyundai US$140M (including a US$40M performance obligation for safety data analytics and testing) and Kia US$70M (including US$16M for safety data analytics), November 2020 | [NHTSA release](https://www.nhtsa.gov/press-releases/nhtsa-announces-consent-orders-hyundai-and-kia-over-theta-ii-recall); [Kia order PDF](https://www.nhtsa.gov/sites/nhtsa.dot.gov/files/documents/rq17-003_kia_consent_order_executed_11272020.pdf) | 2020-11-27 / 2026-12-20 | Snippet; NHTSA pages refused the fetch |
| D26. Daimler Trucks North America US$30M (December 2020): US$5M on safety projects plus an advanced data analytics program; order expired 2023-12-28 | [FreightWaves](https://www.freightwaves.com/news/feds-fine-daimler-trucks-30m-for-slow-recall-reporting); [ODI closing resume](https://static.nhtsa.gov/odi/inv/2018/INCLA-AQ18002-10603.pdf) | 2020-12; 2023-12 / 2026-12-20 | Snippet |
| D27. Deloitte built consent-order safety analytics for an unnamed carmaker: NLP sorts text narratives into safety categories; issues found about 18 months earlier | [Deloitte case study](https://www.deloitte.com/us/en/what-we-do/case-studies/check-your-data-blind-spots.html) | 2024 / 2026-12-20 | Vendor case study; read. Client unnamed |
| D28. Axion ingests warranty, call-centre, field and telematics data; names Harley-Davidson, Winnebago, Cummins and DENSO; no NHTSA, TREAD, SGO or ADAS language; US$37M Series B in December 2025 | [axion.com](https://www.axion.com/); [Built In](https://builtin.com/articles/axion-raises-37m-series-b-to-advance-ai-platform-20251217) | Undated; 2025-12-17 / 2026-12-20 | Vendor site read; funding is a snippet |
| D29. Viaduct sells early-issue detection to vehicle makers from telematics, diagnostics and claims; on the SDVerse marketplace from 2026-02-25; says it has deployed with more than five major makers | [Viaduct OEM page](https://www.viaduct.ai/solutions/oems); [NVIDIA blog](https://blogs.nvidia.com/blog/viaduct-detecting-vehicle-failure-patterns-a100-tspp/) | 2023; 2026 / 2026-12-20 | Snippet; company claims |
| D30. Applied Intuition sells drive-log triage; Foretellix sells scenario tooling; no intake or SGO product found | [Applied Intuition log triage](https://www.appliedintuition.com/use-cases/log-visualization-and-triage); [Foretellix incident note](https://www.foretellix.com/?p=16310) | Undated / 2026-12-20 | Snippet |
| D31. Sedgwick Brand Protection blog on the third amended SGO; offers recall and incident response, no SGO or early-warning detection service | [Sedgwick blog](https://www.sedgwick.com/?p=25574) | 2025-07-25 / 2026-12-20 | Read |
| D32. No packaged SGO or early-warning intake vendor and no 2024–2026 start-up found | Searches listed in the notes | 2026-12-20 | Absence after three searches; Meltwater, Brandwatch, Guidewire and Origami not checked |
| D33. Early warning tools from 2004–2005: IBM with SAS; Syncata CoreTREAD with Cypress; Teradata with seven makers | [Computerworld](https://www.computerworld.com/article/1340444/ibm-sas-join-to-help-automakers-comply-with-tread-act-regulations.html); [IndustryWeek](https://www.industryweek.com/archive/article/21944774/ibm-sas-offer-tread-act-software-solution) | 2004–2005 / 2026-12-20 | Snippet; historical |
| D34. Public-complaint audit, 2025-06-16 to 2026-11-30: 113,794 unique complaints; 51 non-Tesla crash complaints naming a Level 2 feature and a severity word; 4 allege engagement and airbag deployment; 2 match a filed SGO report (GMC Sierra EV, New Jersey, Sept 2026; Subaru Ascent, Idaho, Oct 2026); 2 do not (Acura MDX, California, Nov 2025, complaint 11725140; Nissan Leaf, Maryland, Sept 2026, complaint 11772797, owner says the maker was notified) | [NHTSA complaints file 2025–2026](https://static.nhtsa.gov/odi/ffdd/cmpl/COMPLAINTS_RECEIVED_2025-2026.zip); D09 file | Data to 2026-12-20 / 2026-12-20 | **My analysis; the classification is my opinion.** Keyword pre-filter then manual reading. Matching by make, model, model year, month and state can miss. A posted complaint may not have reached the maker |
| D35. The original 2021 SGO required 1-day reports for hospital, death, tow-away, airbag or vulnerable-road-user crashes for ADS and ADAS, with 10-day follow-ups; penalties then US$22,992 a day | [Venable](https://www.venable.com/insights/publications/2021/06/new-mandatory-federal-reporting-obligations) | 2021-06 / 2026-12-20 | Law-firm summary; read |
| D36. The third amendment eliminated the 1-day and 10-day reports, set 5 calendar days, added a US$1,000 property-damage threshold and limited monthly reports to new information; effective 2025-06-16 | [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2025/04/dot-and-nhtsa-announce-autonomous-vehicle-framework) | 2025-04-28 / 2026-12-20 | Law-firm summary; read |
| D37. In September 2025 the SGO was "scheduled to expire in April 2026", with a proposed rule promised for November 2025 | [Legal 500 / Honigman](https://www.legal500.com/intelligence/united-states/transport/nhtsa-to-propose-rule-codifying-crash-reporting-requirements-for-automated-driving-and-level-2-assistance-systems) | 2025-09-19 / 2026-12-20 | Law-firm summary; read. Superseded by D05 |
| D38. Digital Omnibus: Annex III high-risk duties from 2027-12-02; Annex I product-embedded duties from 2028-08-02; Machinery Regulation moved from Annex I Section A to Section B | [Orrick](https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes) | 2026-07 / 2026-12-20 | Law-firm summary; read. Does not discuss Art. 73 directly |
| D39. 14 CFR 107.9: the remote pilot reports within 10 calendar days after serious injury, loss of consciousness or more than US$500 of non-drone property damage | [Cornell LII, 14 CFR 107.9](https://www.law.cornell.edu/cfr/text/14/107.9) | Current / 2026-12-20 | Primary text via LII; read |
| D40. California DMV requires AV permit holders to report collisions within 10 days on form OL 316 | California DMV AV collision reports page (returned 404) | — / 2026-12-20 | `[M]`; not verified today |
| D41. Under AI Act Art. 2(2), products in Annex I Section B, including vehicle type-approval, take only listed articles, so Art. 73 does not apply directly | Regulation (EU) 2024/1689 | 2024 / not opened | `[M]`; not verified today |
| D42. The EU Machinery Regulation 2023/1230 applies from 2027-01-20 | Regulation (EU) 2023/1230 | 2023 / not opened | `[M]`; not verified today |

## Implications

- **Drop the idea from the active list.** The hunter's survival rested on "no vendor found". The vendor is the carmakers' own early-warning pipeline, and NHTSA's data show that the reportable signal mostly never passes through text.
- **Ruling for future hunts (opinion).** Before vetting any "imputed notice" gate, check the regulator's own source fields where it publishes them. Here a ten-minute count of the SGO "Source" columns settled most of the question.
- **If the owner wants a cheap probe,** the one-week public-notice audit in the Next test needs no buyer access. Its result would be data, not a product.

## Open questions

- Did NHTSA close AQ25002, and did it find Tesla under-reported from complaints or lawsuits?
- Did the Acura MDX and Nissan Leaf allegations reach Honda and Nissan as notice? Did either file after the data cut-off?
- How much inbound text does a text-dependent carmaker receive a year (call centre, claims, legal), and how many items mention a driver-assistance feature?
- Do Meltwater, Brandwatch or carmaker legal systems (Origami, Mitratech) already tag ADAS crash allegations?
- What did the codification proposal (RIN 2127-AM63) say, if published after 2026-12-08?
