# Maritime PSC readiness triage does not survive vetting: detentions come from equipment that fails on test, incumbents already sell ship-and-port-specific PSC checklists that work offline, and the "+70%" rise is a pandemic-baseline artefact

- **Space:** Physical AI (scope fit assessed in this report: it does not fit as scoped)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict (opinion): do not add to the potential-ideas list.** The idea fails the product-advantage test on three separate grounds, and it sits outside both active spaces.
- **Detentions are mostly physical.** In the Tokyo MOU's 2025 top ten detainable deficiencies, eight are equipment conditions (fire systems, lifeboats, air pipes, oily water equipment) and make up 77% of the count; the two ISM items make up 23% [P02]. A text model cannot see a seized damper, and a defect the crew has already written down is already known ashore (opinion).
- **Incumbents own pre-arrival PSC readiness.** RISK4SEA, Kaiko (with an offline crew app), RightShip PSC RiskIQ and DNV's free PSC Planner all issue ship-and-port-specific checklists triggered by the next port call [P12, P13, P15, P16]. None was found reading free-text onboard logs, which is the only open slice.
- **The pain is real but overstated in the source.** Paris and Tokyo detentions together are about 28% above 2019, not 70%; the larger figure only appears from a 2020 or 2021 pandemic base. Counts have been flat since 2023 and US detentions fell [P01, P04, P05]. No non-vendor detention cost was found [P07–P09].
- **"Offline at sea" is not a moat.** Kaiko's checklist already runs offline, and acting on a finding (spares, class, flag notification) needs the shore office anyway [P10, P16]. No audited Starlink share of the merchant fleet was found [P23].

## Question

Can a third party earn money with a fine-tuned Kev-0.8B on the shipboard PC that reads logbooks, crew inspection narratives, checklists and past port state control (PSC) findings before arrival, and answers: is this entry a detainable deficiency, which PSC code applies, and what is the rectification priority?

The brief was adversarial: try to kill the idea with evidence gathered today. The idea is opportunity 16 in the [Gemini output](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md), which is unverified. Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md). Queries, raw tables and arithmetic are in the [working notes](../sources/2026-12-20-vet-maritime-psc-readiness-notes/notes.md).

## Findings

### 1. Method and limits

- Desk research only, one session: about 30 web searches and about 30 page reads. No ship manager, vendor or inspector was interviewed.
- Read directly as text: the Tokyo MOU Annual Report 2025, the ABS PSC Annual Report 2025 and IMO Resolution A.1185(33) [P01, P02, P05, P10]. Other pages were read through a summarising fetch tool.
- **The Paris MoU site returned errors to the fetch tool**, so Paris figures come from secondary summaries and from ABS's reproduction [P03–P05]. The US Coast Guard page was also blocked [P06].
- Items seen only in search summaries are marked "snippet" in the Evidence table.
- "Not found" means not found in this search, not proven absent.
- Not read individually: DNV ShipManager, ABS Wavesight, Kongsberg, BASS, IDEA SBA, Mastex, Danaos, OrbitMI, Hanseaticsoft, SERTICA, Shipnet, Idwal and Tero Marine.

### 2. The pain: real, but the "+70%" claim is a baseline artefact

| Regime | 2019 | 2021 | 2023 | 2024 | 2025 | 2025 rate |
|---|---|---|---|---|---|---|
| Tokyo MOU detentions | 983 | 526 | 1,334 | 1,189 | 1,255 | 3.53% |
| Paris MoU detentions | 534 | 528 (snippet) | 639 | 665 | 688–692 | 4.18% |
| US Coast Guard detentions | not found | not found | 101 | 82 | 78 | 0.85–0.86% |

Sources: [P01, P03–P06].

- **Where "+70%" comes from.** A paper by Survitec, a fire and survival equipment supplier, says detentions rose "about 70 percent" in five years. The only numbers given are Tokyo MOU's 526 in 2021 and 1,255 in 2025 [P07]. The vendor blog Gemini cited repeats it with no source [P08].
- **Against 2019 the rise is about 28%** for Paris and Tokyo combined (my arithmetic, in the notes). Against 2023 it is about −1%.
- **Rates.** Tokyo's 2025 rate (3.53%) is below its 2015 rate (3.67%) and has fallen two years running; the report itself says the rate "continued the decreasing trend" [P01]. Paris is up: 2.98% in 2019 to 4.18% in 2025 [P03, P04].
- **"Inspections stayed flat" is wrong for Tokyo:** 30,887 in 2023 to 35,546 in 2025 [P01].
- **19 Paris MoU bans in 2025 is confirmed** by three secondary sources, up from 10 in 2022 [P03–P05].
- **Cost.** No P&I club, regulator or academic cost per detention was found. RightShip gives 5.6 days lost per detention and "approximately US$25,000 to US$200,000 or more", unsourced [P09]. Survitec's only cost input is a charter rate of US$10,000–18,000 a day [P07]. The blog's US$250K–1M+ a day has no source [P08].
- **Frequency per ship is low.** About 3.6% of inspections end in detention, and an inspected ship sees about 2.4 inspections a year [P09]. That is roughly one detention per ship every 11–12 years (estimate, mine).

### 3. Text versus physical: the source's own kill test

Gemini's kill test was: kill it "if the vast majority of detentions stem from physical failures not recorded in text logs" [P26]. No dataset measures what was in the logs beforehand. The category data points strongly one way.

**Tokyo MOU 2025, most frequent detainable deficiencies** [P02]:

| Deficiency | Count | Type |
|---|---|---|
| Fixed fire extinguishing installation | 215 | Equipment |
| ISM | 200 | Management system |
| Lifeboats | 152 | Equipment |
| Ventilators, air pipes, casings | 138 | Equipment |
| Fire pumps and pipes | 118 | Equipment |
| Fire detection and alarm system | 114 | Equipment |
| Remote means of control, machinery spaces | 109 | Equipment |
| Fire-dampers | 106 | Equipment |
| Maintenance of the ship and equipment (ISM) | 104 | Management system |
| Oil filtering equipment | 92 | Equipment |

- **Equipment items are 1,044 of 1,348 (77%); ISM items are 304 (23%)** (my arithmetic).
- **ABS's dataset agrees.** Of 565 detainable deficiencies on ABS-related ships, fire safety was 149, ISM 69, lifesaving appliances 59, emergency systems 44 and navigation 39 [P05].
- **The ISM items are usually raised because of physical findings.** ABS says an ISM detention finding "reflects wider weaknesses in defect reporting, maintenance control, corrective action follow-up" [P05]. Weak defect reporting means the defect is missing from the text.
- **How inspectors find them.** IMO procedure: after the document check, the officer checks "the overall condition of the ship, including its equipment" [P10]. ABS shows an emergency generator that failed "at the time of the operational test" [P05]. DNV's Q1 2026 examples are a failed simulated blackout test and a poor fire drill [P11].
- **The logic problem (opinion).** There are two cases. If the crew wrote the defect down, the planned-maintenance system already shows it ashore, and the remaining question (repair, dispensation, tell the port) is the superintendent's. If the crew did not write it down, the model has nothing to read. The model only helps in the narrow middle: a defect described in free text that nobody recognised as serious.
- **Detainability is not a property of one entry.** RightShip reports a 4.1% detention rate for ships with one high-risk deficiency and 61% for ships with eleven or more deficiencies including high-risk ones [P09]. The call also rests on the officer's judgement, and a WMU study describes inconsistent application between ports [P25]. Labels built from outcomes will be noisy.

**Result against the kill test:** met on the balance of evidence, though not measured directly.

### 4. Incumbents: pre-arrival PSC readiness is a sold product

| Vendor | What it ships | Source |
|---|---|---|
| RISK4SEA | Port Call Risk Assessment and an automated checklist that is ship, port and manager specific, led by "trending detainable items in the port"; next-port feed triggers it; rank-specific versions; defects dashboard | [P15] |
| Kaiko Systems with RISK4SEA | Mobile crew app; checklist generated when the AIS next port changes; "can be completed fully offline"; shore dashboard tracks rectification; claims over 90% accuracy on detention reasons. Used on over 1,000 vessels; reported acquired by UniSea (snippets) | [P16, P17] |
| RightShip PSC RiskIQ | Machine-learning detention predictor (claims 80% accuracy in high-risk categories); automatic vessel-specific checklists sent to crews; Fleet Focus adds AI summaries of findings and deficiencies | [P13, P14] |
| DNV PSC Planner | Checklists from the ship's past deficiencies, port focus areas, the DNV Top 18 detainable items and campaign questions; free to DNV class customers | [P11, P12] |
| ABS | Annual and quarterly PSC reports and pre-arrival checklists for classed ships | [P05] |
| DetentionTrackr | Detention intelligence platform launched February 2026; "AI-driven", no detail | [P18] |
| marineinspection.app | Certificate alerts, maintenance history, corrective actions; no AI or offline feature on the page | [P08] |
| SmartSeas AI, Marcura, Helm Admiral | Searchable defect-log knowledge base with offline mobile; offline inspection app; agent platform in beta with general availability planned for Q1 2027 (snippets) | [P19] |

- **What is open:** no vendor was found classifying free-text onboard entries into PSC deficiency codes with a detainability call. Research uses language models on PSC inspection records, not onboard logs [P20].
- **Why it may be open (opinion):** the incumbents predict from the inspector's side (what this port detains for, on this ship type), which needs no onboard data and no per-fleet integration. Section 3 suggests the onboard text adds little.
- **A vendor that wanted the feature already has the channel.** Kaiko holds crew-entered inspection text on its own app and RightShip holds 20 years of inspection data [P13, P16].

### 5. The three tests from the earlier round

| Test | Result | Why |
|---|---|---|
| Judgment a rule cannot make, and no incumbent makes it well | Fails | Mapping a described defect to a PSC code is close to lookup; "detainable" is the inspector's call on the day and depends on accumulation [P09, P10]. Incumbents already rank likely detention items per ship and port [P13, P15, P16] |
| Inputs available to a third party | Partly | Onboard logs belong to the manager and sit in a dozen different maintenance systems. Public inspection histories exist, but Equasis bans commercial reuse and bulk download, and Paris MoU bulk data is by application [P21, P22] |
| A payer losing money or failing audits with today's tools | Weak | About 2,000 detentions a year across three regimes [P01, P03, P05]. Buyers already pay for RISK4SEA and RightShip, and get DNV's tool free [P12, P13, P15]. No evidence that those users are still detained for defects that were sitting in their logs |

### 6. Buyer and price

- **Who signs (not verified with any buyer):** vendor pages address technical and marine superintendents, the ISM designated person and fleet or HSEQ managers. Which one holds the budget is unknown.
- **Price anchors are low.**
  - RISK4SEA lists €850 per user per year plus €75–275 per ship per year, with a €75 per ship defects-dashboard add-on [P15].
  - DNV's PSC Planner is free to class customers [P12].
  - RightShip bundles PSC RiskIQ into RightFLEET Pro and Enterprise; no price is published [P13, P14].
  - A full ship-management suite lists at US$250–600 per ship per month (snippet) [P24].
- A stand-alone PSC text-triage module would be priced against the €275 line, not the suite (opinion).

### 7. Offline: true, but not a reason to buy

- **An incumbent already works offline.** Kaiko's PSC checklist "can be completed fully offline" [P16]. RISK4SEA delivers by email with a spreadsheet [P15].
- **The action needs the shore office.** Ordering spares, calling class and notifying flag and the port State all need a link. IMO procedure rewards notification before entering port [P10].
- **Connectivity is improving, but no audited share was found.** Non-geostationary services carried 85% of maritime satellite capacity in 2024 [P23]. Fleet-wide Starlink deals cover 80+ Oldendorff ships and 140+ Angelicoussis ships (snippets). Vessel-count estimates of 75,000–150,000 come from blogs and include yachts and fishing boats [P23]. **Starlink's share of the merchant fleet is unknown.**
- Ships that still have thin links exist. The idea does not need connectivity to be universal to fail; it fails because a local verdict has little to add (sections 3 and 4).

### 8. Labels

- **Public side:** inspection histories with deficiency codes exist in THETIS, the Tokyo MOU database and Equasis. Equasis prohibits commercial reproduction, bulk download and robots [P21]. Paris MoU shares bulk data on application (snippet) [P22].
- **Onboard side:** the pitch needs deficiency reports "mapped to onboard logs". Only the ship manager holds the logs, in its own system and format.
- **Positives are rare (estimate, mine).** A 30-ship manager would see about 2.6 detentions a year; a 300-ship manager about 26. A useful training set needs one of the largest managers or several fleets.
- **Calibration.** Kev's own limits say calibration does not carry over after fine-tuning and thresholds must be re-fitted per checkpoint [P26]. A miss here is a detained ship; a false alarm is crew time at sea.

### 9. Regulation, checked against primary text

- **Detention is defined by condition, not paperwork.** IMO Resolution A.1185(33): detention is action taken "when the condition of the ship or its crew does not correspond substantially with the relevant conventions" [P10].
- **Records matter as clear grounds.** Documents that "are not maintained or are falsely maintained" are clear grounds for a more detailed inspection [P10]. A tool that writes dated internal verdicts creates a record that an inspector or auditor can ask for (opinion; not legal advice).
- **Pre-arrival notification helps only for accidental damage.** Paragraph 2.3.7 says "no detention order should be issued" where flag or class was notified, the port State was told before entry and remedial action is under way [P10]. This is a real hook for a "tell the port before arrival" workflow, but it is a form and a phone call, not a model.
- **Tokyo MOU now publishes under-performing company lists** quarterly from 2026-01-01 [P01]. This raises the reputational cost of detentions. It is the one new pressure found.

### 10. Scope fit

- **Physical AI (D-003):** the scope covers robots and "gadgets and retrofits that perceive and interpret the physical world". This product reads text on a PC. It senses nothing. It does not fit.
- **AI AppSec:** not related.
- **So D-002 applies.** Pursuing this would need a new DECISIONS.md scope entry from the owners. None is proposed, because the recommendation is not to add it.
- The nearest in-scope variant would be a sensing tool for the physical items in section 3 (for example a camera or sensor check of fire dampers or lifeboat gear). That is a different idea and was not vetted here.

### 11. Scorecard

For ship managers' technical superintendents and compliance staff, PSC detentions cause off-hire and reputational cost at port calls. Today they use class and vendor PSC checklists, risk scores and their own superintendent visits. The proposal is an onboard text model that flags detainable entries before arrival.

| Criterion | Assessment | Evidence / date | Confidence |
|---|---|---|---|
| Pain and frequency | 3. About 2,000 detentions a year in three regimes and 5.6 days lost each, but rare per ship, flat since 2023 and costed only by vendors | P01, P03–P05, P07, P09; desk research, 2026-12-20 | Medium on counts (one primary report, two secondary); low on cost |
| Buyer and budget | 3. Buyers already pay for PSC readiness tools; list prices are €75–275 per ship per year and one tool is free | P12, P13, P15; vendor pages, 2026-12-20 | Low to medium: list prices only; no buyer asked |
| Product advantage | 1. Deciding evidence is physical, logged defects are already known, and incumbents ship port-specific checklists, one of them offline | P02, P05, P10–P13, P15, P16; primary data and vendor pages, 2026-12-20 | Medium: category data is primary; share of detentions foreshadowed in logs is unmeasured |
| Acquisition and distribution | 2. The channels are class societies, RightShip and maintenance-system vendors, which are the competitors | P12–P17; desk research, 2026-12-20 | Low: channel interest untested |
| Economics | U. Estimate only: at €275–350 per ship per year, 5,000 ships would be €1.4–1.75M a year | P15; estimate, 2026-12-20 | Low: assumed price and ship count |
| Feasibility and delivery | 2. Per-vendor log integration, rare positives, restricted public data, noisy outcome labels, recalibration per checkpoint | P09, P21, P22, P26; desk research, 2026-12-20 | Low to medium |
| Repeat demand and expansion | U | None | No evidence |
| Founder advantage | U | No founder evidence in the repo for ship management or PSC | No evidence |

Scores are not summed. Three dimensions are unknown.

### 12. Critical risk and next test

**Critical risk:** the evidence that decides a detention is not in the onboard text. If the detainable condition was either never written down or was already an open, known defect, a model over the logs changes no outcome.

**Next test (only if the owners want to keep the idea alive):** with one ship manager, within three weeks, take its last 30 detainable deficiencies and pull every log, defect note and checklist entry for that ship from the 30 days before the inspection. Tag each deficiency: was there a prior text entry pointing to it, and was that entry already an open item visible ashore?

| | Threshold (set in advance) |
|---|---|
| Pass | At least 40% of detainable deficiencies had a prior text entry pointing to the item, and at least half of those were not already open defects or on the RISK4SEA, RightShip or DNV checklist the manager used |
| Kill | Fewer than 15% had any prior text entry; or most entries were already open, known defects; or no manager will share the records within three weeks |
| Side check | Ask three superintendents who use RISK4SEA, RightShip or DNV's planner whether any recent detention was for something written in their own logs. Kill if none can name one |

### 13. Recommendation (opinion; the owners decide)

**Do not add to POTENTIAL-IDEAS.md.**

- It fails like the earlier six: incumbents own the decision, and here the decisive evidence is also physical.
- It is out of scope for both active spaces. No DECISIONS.md entry is proposed; one would be needed only if the owners chose to pursue it against this recommendation.
- No reshaped version is recommended. The one open slice (free-text entries to PSC codes) is a feature Kaiko, RightShip or a maintenance-system vendor could add to data they already hold.

### 14. Check of the Gemini claims relied on

| Gemini claim | Result | Note |
|---|---|---|
| Detentions up 70% in five years while inspections stayed flat | Corrected | Origin is a Survitec paper; holds only from a 2020–2021 pandemic base. About +28% against 2019 for Paris and Tokyo; flat since 2023; Tokyo inspections rose 15% in two years [P01, P04, P07] |
| 19 ships banned by the Paris MoU in 2025 | Confirmed (secondary) | Three secondary sources agree; primary PDF not reachable [P03, P05] |
| 48–72 hour detention costs US$80K–150K | Unverifiable | Vendor blog with no source. RightShip gives 5.6 days average and US$25K–200K+, also unsourced [P08, P09] |
| US$250K–1M+ per day with knock-on costs | Unverifiable | Vendor blog only [P08] |
| 1 in 7 merchant vessels detained within three years | Unverifiable | Survitec projection, repeated by the blog [P07, P08] |
| Current tool is static PDF checklists emailed ashore | Corrected | RISK4SEA, Kaiko, RightShip and DNV ship dynamic, port-specific checklists [P12, P13, P15, P16] |
| No incumbent runs an offline local decision model over free-text logs | Partly confirmed | None found doing exactly this; Kaiko's checklist is offline and RightShip runs a detention predictor [P13, P16] |
| Vessels rely on constrained satellite links | Partly | True for some ships; fleet-wide LEO rollouts are common; no audited share found [P23] |
| WMU/MACN study of 2026-12-09 with US$6K–24K delay costs | Confirmed, with a caveat | The dollar figures are the article's illustration at US$24,000 a day, not study findings; the study itself was not read [P25] |
| Labels: PSC reports mapped to onboard logs | Corrected | Public data has reuse limits; onboard logs are held by managers; positives are rare per fleet [P21, P22] |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| P01. Tokyo MOU 2025: 35,546 inspections (record), 1,255 detentions, 3.53%; detentions 983 (2019), 493 (2020), 526 (2021), 725 (2022), 1,334 (2023), 1,189 (2024); rate 3.67% in 2015; "the detention rate continued the decreasing trend in 2025"; company performance lists published quarterly from 2026-01-01 | [Tokyo MOU Annual Report 2025](https://www.tokyo-mou.org/wp/wp-content/uploads/ANN25.pdf) | 2026-05 / 2026-12-20 | Primary; PDF read directly as text. Yearly series read from chart labels; year assignment of the rate series is my reading |
| P02. Tokyo MOU 2025 most frequent detainable deficiencies: fixed fire extinguishing 215, ISM 200, lifeboats 152, ventilators and air pipes 138, fire pumps 118, fire detection 114, remote means of control 109, fire-dampers 106, maintenance (ISM) 104, oil filtering equipment 92. Fire safety is 19.98% of all deficiencies, ISM 1.48% | [Tokyo MOU Annual Report 2025](https://www.tokyo-mou.org/wp/wp-content/uploads/ANN25.pdf), Figure 7, Figure 8, Table 15 | 2026-05 / 2026-12-20 | Primary; read directly. The 77% / 23% split is my arithmetic and my typing of items |
| P03. Paris MoU 2025: 16,474 inspections, 9,879 with deficiencies, 51,797 deficiencies, 4,744 detainable deficiencies, 688 detentions, 4.18% (4.03% in 2024), 19 bans. Fire safety 16.8% of deficiencies, structural and electrical 11.6%, MLC Title IV 10.0%; fire doors 3.1%; ISM 4.5% | [Safety4Sea](https://safety4sea.com/paris-mou-annual-report-2025-detentions-and-bans-rise-as-fire-safety-tops-psc-deficiencies/); [IIMS](https://www.iims.org.uk/rising-detention-rates-and-recurring-areas-of-concern-in-paris-mou-annual-report-2025/) | 2026-07 / 2026-12-20 | Secondary summaries; the [primary PDF](https://parismou.org/system/files/2026-06/Paris%20MoU%20Annual%20Report%202025.pdf) returned an error and was not read. No breakdown of detainable deficiencies obtained |
| P04. Paris MoU history: 2019 17,916 inspections, 534 detentions, 2.98%, 25 bans; 2022 17,289 inspections, 723 detentions, 4.18%, 10 bans. 2020: 369 detentions, 13,168 inspections, 2.81%. 2021: 528 detentions, 15,387 inspections, 3.43% | [SWZ Maritime](https://swzmaritime.nl/news/2023/07/04/paris-mou-record-highest-detention-rate-in-ten-years/) for 2019 and 2022; Paris MoU press releases for [2020](https://parismou.org/sites/default/files/2021-10/Press%20release%20Annual%20Report%202020.pdf) and [2021](https://parismou.org/system/files/2023-06/Press%20release%20Annual%20Report%202021.pdf) | 2023-07-04; 2021; 2022 / 2026-12-20 | Trade press read through a summary; 2020 and 2021 figures are snippet only, and sources disagree slightly on 2019 and 2020 |
| P05. ABS 2025: 565 detainable deficiencies on ABS-related ships (fire safety 149, ISM 69, lifesaving 59, emergency systems 44, navigation 39); an ISM finding "reflects wider weaknesses in defect reporting"; photo of an emergency generator failing "at the time of the operational test". Reproduces Paris 2023–2025 (639, 665, 692 detentions; 19 bans) and USCG 2023–2025 (101, 82, 78 detentions; 8,999 exams; 0.86%) | [ABS Port State Control Annual Report 2025](https://ww2.eagle.org/content/dam/eagle/rules-and-resources/Flag-and-Port-State-Information/abs-port-state-control-annual-report-2025_.pdf) | 2026 / 2026-12-20 | Class society report, read directly. Covers ABS-related ships only; regime tables are ABS's reproduction and differ slightly from P03 (692 vs 688) |
| P06. USCG 2025: 8,999 safety exams; detention rate fell to 0.85%, with fewer fire safety and lifesaving detentions | [USCG Maritime Commons](https://www.news.uscg.mil/maritime-commons/Article/4495805/2025-port-state-control-annual-report-posted/) | 2026-05-19 / 2026-12-20 | Snippet only; page blocked. Annual report PDF not read |
| P07. Survitec paper: detentions "have risen by about 70 percent over the past five years"; Tokyo MOU 526 in 2021 and 1,255 in 2025; one in seven ships likely detained within three years; charter rates of US$10,000–18,000 a day | [The Maritime Executive](https://maritime-executive.com/article/report-preventable-psc-detentions-are-increasing-across-the-fleet) | 2026-06-06 / 2026-12-20 | Trade press on a vendor paper; the paper was not read. Survitec sells fire and survival equipment and inspection services |
| P08. marineinspection.app blog repeats the 70%, US$80K–150K, US$250K–1M+ a day, 19 bans and 1-in-7 figures without naming a source; the page lists no AI or offline feature and no price | [marineinspection.app](https://marineinspection.app/blog/cost-of-psc-detention-software-roi-justification) | 2026-08-11 / 2026-12-20 | Vendor marketing; read through a summary |
| P09. RightShip 2025 review: 77,400+ inspections on 32,470+ ships; 3.6% detained; 5.6 days lost per detention; exposure "approximately US$25,000 to US$200,000 or more"; 4.1% detention with one high-risk deficiency, 61% with eleven or more including high-risk | [RightShip](https://rightship.com/insights/the-inspection-iceberg-what-psc-trends-in-2025-reveal-about-fleet-risk-beneath-the-surface) | 2026-07-14 / 2026-12-20 | Vendor analysis of its own data; cost range unsourced; read through a summary |
| P10. IMO procedures: detention is action "when the condition of the ship or its crew does not correspond substantially with the relevant conventions"; the officer "should check the overall condition of the ship, including its equipment"; clear grounds include documents "not maintained or are falsely maintained"; for accidental damage "no detention order should be issued" if flag and port State were notified before entry and remedial action is under way | [IMO Resolution A.1185(33)](https://wwwcdn.imo.org/localresources/en/OurWork/IIIS/Documents/A%2033-Res.1185%20-%20PROCEDURES%20FOR%20PORT%20STATE%20CONTROL%2c%202023%20(Secretariat)%20(1).pdf), paragraphs 1.7.4, 2.2.4, 2.3.7, 2.4.2 | 2023-12 / 2026-12-20 | Primary; read directly. Regional MoU procedures were not read |
| P11. DNV Q1 2026: 64 detentions of DNV-classed ships (52 in Q1 2025); top items ISM, maintenance, fire detection, fire doors, emergency fire pump, fire drills, emergency generator; examples found by a simulated blackout test and a fire drill; recommends the PSC Planner | [DNV](https://www.dnv.com/news/2026/port-state-control-q1-2026-detention-review-and-other-updates/) | 2026 / 2026-12-20 | Class society news; read through a summary |
| P12. DNV PSC Planner: checklists with ship-specific items, port-specific aspects, the Top 18 detainable deficiencies and campaign items; "free of charge" to DNV customers on Fleet Status; PSC Insights benchmarks fleet detention and deficiency ratios | [DNV PSC services](https://www.dnv.com/services/port-state-control-psc-services/) | n.d. / 2026-12-20 | Vendor page; no AI mentioned |
| P13. RightShip PSC RiskIQ: machine-learning detention predictor claiming 80% accuracy in high-risk categories; vessel-specific checklists generated and shared with crews; AIS port-call detection; in RightFLEET Pro and Enterprise; launch coverage dated 2024-09-23 | [RightShip PSC RiskIQ](https://rightship.com/solutions/shipowner/psc-riskiq) | n.d. / 2026-12-20 | Vendor claims; accuracy method not given; no mention of onboard records |
| P14. RightFLEET Enterprise adds Fleet Focus: AI-generated summaries and hotspot insights over RightShip inspection findings, PSC deficiencies and incidents; no price published | [RightShip RightFLEET](https://rightship.com/solutions/shipowner/rightfleet) | n.d. / 2026-12-20 | Vendor page |
| P15. RISK4SEA: €850 per user per year plus €75, €225 or €275 per ship per year by tier; optional web app and defects dashboard €75 per ship; top tier adds next-port feed, automated checklists and rank-specific versions. Checklist leads with "trending detainable items in the port" | [RISK4SEA pricing](https://risk4sea.com/pricing/); [SPARC](https://risk4sea.com/sparc) | n.d. / 2026-12-20 | Vendor list prices; no customer count |
| P16. Kaiko Systems and RISK4SEA PSC preparation tool: mobile crew app, checklist generated when AIS next port updates, "can be completed fully offline", shore dashboard for rectification status, claims over 90% accuracy predicting detention reasons | [Hellenic Shipping News](https://www.hellenicshippingnews.com/?p=1076264) | 2025-02-13 / 2026-12-20 | Press release; accuracy claim unverified |
| P17. Kaiko raised a €6M Series A in March 2025; tools used on over 1,000 vessels; customers include Columbia Group and OSM Thome; UniSea reported to have acquired Kaiko | [tech.eu](https://tech.eu/2025/03/19/kaiko-systems-raises-6m-series-a-for-maritime-intelligence/); [Offshore Source](https://offshoresource.com/news/finance/unisea-acquires-ai-powered-frontline-intelligence-company-kaiko-systems/) | 2025-03-19; 2026 / 2026-12-20 | Snippets only; acquisition seen as a headline, date not confirmed |
| P18. DetentionTrackr launched an "AI-driven" detention intelligence platform for ship managers, charterers and P&I clubs; 164 detentions tracked in 2026 at launch | [The Maritime Executive](https://maritime-executive.com/corporate/detentiontrackr-launches-ai-powered-global-detention-intelligence-platform) | 2026-02-24 / 2026-12-20 | Press release |
| P19. SmartSeas AI indexes defect logs and manuals with offline mobile support; Marcura's inspection app works offline; Helm Admiral agent platform is in beta with general availability planned for end of Q1 2027 | [G2: SmartSeas AI](https://www.g2.com/products/smartseas-ai/reviews); [Marcura](https://marcura.com/manage-technical-projects/inspect-vessels); [The Maritime Executive](https://maritime-executive.com/article/helm-operations-launches-admiral-bringing-ai-to-maritime-operations) | n.d.; n.d.; 2026 / 2026-12-20 | Snippets only |
| P20. Research: MSD-LLM predicts detention with a language model on 31,707 PSC inspection records; a 2026 study on 1,416 AMSA detentions finds ISM, fire safety and navigation deficiencies the main risk factors | [arXiv 2505.19568](https://arxiv.org/abs/2505.19568); [TRID](https://trid.trb.org/View/2734428) | 2025-05; 2026 / 2026-12-20 | Snippets only; papers not read. Both use inspection records, not onboard logs |
| P21. Equasis prohibits reproduction of site data for commercial purposes, bulk downloads and web robots, and requires written permission for storage or transmission | [Equasis right of use](https://www.equasis.org/EquasisWeb/public/About?fs=HomePage&P_ABOUT=MainConcern.html) | n.d. / 2026-12-20 | Primary terms page; read through a summary |
| P22. Paris MoU has shared inspection data in bulk since October 2021 to parties that apply for an account; public THETIS access is for consultation | [Paris MoU press release](https://parismou.org/system/files/2023-06/Paris%20MoU%20Press%20Release%20Data%20Sharing%20-%204%20October%202021.pdf); [EMSA THETIS](https://www.emsa.europa.eu/thetis.html) | 2021-10-04 / 2026-12-20 | Snippets only; conditions on commercial use not read |
| P23. Non-geostationary services carried 85% of maritime satellite capacity in 2024; large operators pair GEO with NGSO. Fleet-wide Starlink deals: 80+ Oldendorff ships, 140+ Angelicoussis ships. Blog estimates of 75,000–150,000 Starlink vessels are unaudited | [Navatom blog](https://navatom.com/blog/starlink-at-sea-crew-connectivity); [Satnews on Novaspace](https://satnews.com/2025/06/18/the-starlink-effect-ngso-services-to-dominate-maritime-satellite-communications-market/); [Satnews](https://satnews.com/2026/06/23/fleet-wide-hybrid-networks-marlink-integrates-starlink-across-80-oldendorff-carriers-vessels/); [Safety4Sea](https://safety4sea.com/angelicoussis-group-expands-fleet-connectivity-on-more-than-140-vessels/) | 2025-06-18; 2026-06-23; 2026-07 / 2026-12-20 | First item read through a summary; the rest snippets. No share of merchant fleet found |
| P24. Navatom lists US$250, US$450 and US$600 per ship per month for a ship-management suite including maintenance and HSEQ | [Navatom pricing](https://navatom.com/pricing) | n.d. / 2026-12-20 | Snippet only; currency and scope not confirmed |
| P25. WMU and MACN published a study on 2026-12-09 on corruption risk in inspections, citing inconsistent national enforcement and administrative discretion; the US$6,000–24,000 delay costs are the article's illustration at US$24,000 a day | [ShipUniverse](https://www.shipuniverse.com/news/new-maritime-study-reveals-hidden-costs-and-corruption-risks-in-ship-inspections/) | 2026-12-10 / 2026-12-20 | Trade blog; the study itself was not read |
| P26. Gemini opportunity 16: the pitch, its vendor-sourced figures, its kill test, and Kev's limits (text only; calibration must be re-fitted per checkpoint) | [Gemini output](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md) | 2026-12-19 / 2026-12-20 | Imported, unverified model output |

## Implications

- Opportunity 16 should not move forward from the Gemini list. This is the seventh Kev idea to fail on "an incumbent already owns the decision".
- A pattern worth keeping (opinion): where the label is an inspector's on-the-day judgement of physical condition, text-only models over operator records are weak. The same check applies to Gemini's aviation and food-safety items.
- If maritime stays interesting, the in-scope question is physical: which of the top detainable items (section 3) can a cheap sensor or camera check verify before arrival? That fits D-003 and was not researched here.

## Open questions

- What share of detainable deficiencies had a prior entry in onboard text? No source measures it (section 12 test).
- What is the non-vendor cost of a detention? P&I club and European Commission impact-assessment figures were not found.
- What do the Paris MoU 2025 primary report and its detainable-deficiency tables say? The site was unreachable to the fetch tool.
- What share of merchant ships has a LEO link in 2026? Novaspace's paid report likely has it.
- Do DNV ShipManager, ABS Wavesight, BASS, SERTICA and the other maintenance systems already ship AI over defect reports? One combined search found nothing; they were not read individually.
