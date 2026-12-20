# Three rounds of hunting for a long-needed decision-model problem: 13 ideas vetted, one survives with conditions (a product-safety incident register), and the recurring killer is that the per-item decision is already sold, is a rule, or is not the cause of the loss

- **Space:** physical-ai (the survivor is outside D-003 scope; noted)
- **Date:** 2026-12-20
- **Type:** idea evaluation
- **Status:** draft

**Desk research only; no buyer or vendor contact. Verdicts and scores are the vetting agents' opinions and are labelled. Add, park and reject calls belong to the repo owner. Working notes: [hunt notes](../sources/2026-12-20-decision-hunt-notes/README.md).**

## Summary

- **Answer: one idea met the hunt's written bar, with conditions.** A **consumer product-safety incident register** survived vetting ("add reshaped") and a separate red team ("no fatal flaw; survives with conditions"). It scores every own-site review and retailer-forwarded incident notice at a US durable-goods brand and records who reviewed each flag against the CPSA §15(b) clocks. Its precedent: HSN paid US$16M in 2023 on charges that counted complaints and injury reports from its own site reviews [H01–H03].
- **It is small and outside scope.** CPSC plans for about 600 firms a year filing §15(b) reports; the red team estimates a US ceiling of US$6M–24M a year (estimate). It is text-only and outside D-003; the owner parked it as [D-004](../../../DECISIONS.md) [H04, H05].
- **The other 12 failed**, including all four Physical AI candidates in rounds 2–3 (crash notice, availability, fume events, aircraft contact), for three repeating reasons: a product already makes the decision (often an AI feature shipped in 2025–2026); the decision is a rule once the data is structured; or the loss comes from something the decision cannot see, such as known-but-ignored information, a physical mix-up or a missing diagnosis [H06–H16, H20, H21].
- **Lenses that worked and did not.** "The law imputes knowledge of the firm's own text" (round 1) found the survivor. "Neutral verdicts between counterparties" found that most disputes already have a neutral, and the rest are self-scored contracts where the score is a lookup table. "Mixed fleets no single OEM owns" found vendor-neutral aggregators already deciding in 12 of 17 cases [H17–H19].
- **Next step, if pursued:** the red team's paid back-test: five brands of US$50M–1B, US$5,000 each, 12 months of reviews and retailer notices; solid if at least 2 pay, counsel approves the dated register, and each back-test surfaces a missed item [H03].

## Question

Is there a problem that has long needed a "Kev kind" of decision model: a cheap, typed, calibrated per-item decision (yes/no, choice or score, with abstain), hosted or local, over text or structured state? Model accuracy was out of scope by instruction; the hunt judged the problem, the decision, the buyer and the incumbents.

The bar for a "solid idea" was set before round 1 ([hunt notes](../sources/2026-12-20-decision-hunt-notes/README.md)): a typed decision that needs judgment; no incumbent making it; a payer losing money today; a reason a cheap per-item model is needed; and survival of a vetting agent plus a separate red team.

## Findings

### 1. Method

Three rounds, each with independent hunters on different lenses, then one vetting agent per shortlisted idea, then a red team on any survivor. Round 1 used Fable agents; rounds 2–3 used Opus agents at the owner's request. The hunt stopped after round 3 at the owner's instruction.

| Round | Lenses | Candidates | Vetted |
|---|---|---|---|
| 1 | sampled review; thresholds at volume; data that cannot leave; failed automation | about 140 brainstormed, about 60 pre-screened | 5 |
| 2 | imputed-knowledge duties and reporting clocks; human-written text about physical hazards | 30 regimes and 36 candidates; 32 pre-screened | 4 |
| 3 | recurring investigation-board findings; neutral reproducible verdicts between counterparties; mixed fleets no single OEM owns | 24 patterns, 35 decisions, 23 fleet decisions; 52 pre-screened | 4 |

Hunter files: [round 1 sampled review](../sources/2026-12-20-decision-hunt-notes/round-1-sampled-review.md), [round 1 thresholds](../sources/2026-12-20-decision-hunt-notes/round-1-thresholds-at-volume.md), [round 1 data cannot leave](../sources/2026-12-20-decision-hunt-notes/round-1-data-cannot-leave.md), [round 1 failed automation](../sources/2026-12-20-decision-hunt-notes/round-1-failed-automation.md), [round 2 imputed knowledge](../sources/2026-12-20-decision-hunt-notes/round-2-imputed-knowledge.md), [round 2 physical-hazard text](../sources/2026-12-20-decision-hunt-notes/round-2-physical-hazard-text.md), [round 3 investigation findings](../sources/2026-12-20-decision-hunt-notes/round-3-investigation-findings.md), [round 3 neutral verdicts](../sources/2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md), [round 3 mixed fleet](../sources/2026-12-20-decision-hunt-notes/round-3-mixed-fleet.md).

### 2. Results of all 13 vettings

| # | Idea | Scope | Verdict (opinion) | Main reason | Report |
|---|---|---|---|---|---|
| 1 | Consumer product-safety incident register | outside | **Add reshaped; red team: survives with conditions** | Law imputes knowledge of the firm's own complaints; HSN penalty rested on review text; no established vendor sells it | [vet](2026-12-20-vet-product-safety-incident-gate.md), [red team](2026-12-20-redteam-product-safety-incident-gate.md) |
| 2 | Medical-device service-record-to-complaint gate | outside | Do not add as proposed | ComplianceQuest and TrackWise AI claim the decision | [vet](2026-12-20-vet-device-complaint-gate.md) |
| 3 | Medicare Advantage grievance gate | outside | Do not add | Orvera and others market 100% call screening; small penalties | [vet](2026-12-20-vet-ma-grievance-gate.md) |
| 4 | PSIRT security-report intake gate | ai-appsec | Do not add as pitched (nearest miss) | Commission FAQ: makers need not monitor these channels | [vet](../../ai-appsec/reports/2026-12-20-vet-psirt-intake-gate.md) |
| 5 | Replacement-in-kind (MOC) gate | outside | Do not add as pitched | No duty to prove in-kind; costly cases are physical mix-ups | [vet](2026-12-20-vet-replacement-in-kind-gate.md) |
| 6 | Claim notes → underwriting referral | outside | Do not add | No loss figure; few claims reveal unknown conditions; Federato closes the loop | [vet](2026-12-20-vet-claim-notes-underwriting-referral.md) |
| 7 | Construction notice-trigger gate | outside | Do not add as pitched | Trimble's Document Crunch already sits inside Procore records | [vet](2026-12-20-vet-construction-notice-gate.md) |
| 8 | ADAS/ADS crash-notice gate | physical-ai (vetter: outside) | Do not add | 91% of Level 2 reports come from telematics; about 64 text-only reports a year outside Tesla | [vet](2026-12-20-vet-adas-crash-notice-gate.md) |
| 9 | Awaab's Law awareness gate | outside | Do not add | Wordnerds scans every free-text field; Mobysoft reads job notes | [vet](2026-12-20-vet-awaabs-law-awareness-gate.md) |
| 10 | Warranty supplier-responsibility verdict | outside | Do not add | The contract, not claim evidence, sets the supplier's bill | [vet](2026-12-20-vet-warranty-responsibility-verdict.md) |
| 11 | Wind/BESS availability verdict | physical-ai | Do not add | Per-event categorisation is a fixed code table | [vet](2026-12-20-vet-availability-verdict.md) |
| 12 | Cabin fume-event gate | physical-ai (vetter: outside as pitched) | Do not add | Source needs a diagnosis the records lack | [vet](2026-12-20-vet-cabin-fume-event-gate.md) |
| 13 | Aircraft-contact verdict (ramp) | physical-ai | Do not add | Enhanced GSE already records contact by standard (AHM 913); Samsara puts impact video in front of reviewers; light contact is perception | [vet](2026-12-20-vet-aircraft-contact-verdict.md) |

### 3. Why ideas died

Patterns across the 12 kills (opinion, drawn from the vetting reports; several ideas fail on more than one):

- **Already sold.** Device complaints, MA grievances, construction notices and Awaab's Law were already marketed as "every item" AI screening; fume-event repeats are clustered by reliability tools shipped in 2025–2026 [H06–H09, H14]. The round-2 hunter's observation held: a new regulatory duty attracts a vendor feature within about a year.
- **A rule, not a judgment.** Availability categories are a fixed code-to-party table; fume-event reportability and much of the warranty split are set by codes or contract terms; ramp equipment built to AHM 913 stops and logs on contact, and Samsara already puts impact video in front of reviewers [H12, H13, H20, H21].
- **The loss is not in the text, or nobody loses enough.** The costly refinery MOC cases were look-alike parts; Level 2 crash reports come from telematics; fume-event sources need a diagnosis found in about 5% of cases; lost construction claims may be known but unnotified; homeowners carriers are profitable without the referral [H10, H11, H14, H15].
- **No obligation to look.** The EU Cyber Resilience Act does not require monitoring of support channels [H16].

### 4. The survivor, sharpened

From the red team (opinion):

- **Buyer:** head of product safety or compliance, with the general counsel, at US durable-goods brands and importers of roughly US$50M–1B in sales that sell through their own site and Walmart or Amazon; heat, battery, juvenile and fitness categories first.
- **Decision:** per review or retailer notice: safety incident yes/no/abstain, hazard class, severity; each flag logged with reviewer and time against the 5-day, 10-day and 24-hour §15(b) clocks.
- **Why now:** the HSN penalty counted own-site review text; Walmart reportedly began pushing customer-reported safety incidents to sellers in August 2026 (forum repost only) [H01, H02].
- **Squeeze:** Axion (US$37M Series B) holds warranty and call-centre data at large brands; US$49–999-a-month register apps sell in cosmetics and supplements; Stethy showed the same product at ICPHSO in February 2026 [H03, H04].

### 5. Side findings worth keeping

- **Idea 2 (counter verdict) gains a trust argument.** The neutral-verdicts hunter found that after the backlash against rental-return damage scanners, an open verdict both parties can re-run is a feature at rental check-in ([round 3 neutral verdicts](../sources/2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md); unvetted).
- **Unvetted weak survivors** remain in the hunter notes: passenger-transport safety reports, wildfire inspection-tag priority checks, 811 strike-fault verdicts, rail delay attribution, leave and accommodation notice, and school staff-inbox notices.

## Evidence

Claims below are taken from the linked vetting and red-team reports, which hold the primary sources and their own evidence IDs; limitations are those reports'.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| H01. HSN US$16M settlement counted about 500 spraying and 150 leak complaints and 87 injury reports received "via Online Reviews on the HSN website" | [Federal Register 2023-24900](https://www.govinfo.gov/content/pkg/FR-2023-11-13/html/2023-24900.htm), via [red team X01](2026-12-20-redteam-product-safety-incident-gate.md) | 2023-11-13 / 2026-12-20 | Primary; staff charges, no admission; does not say the reviews were unread |
| H02. Walmart Marketplace: from 2026-08-14 sellers are notified of customer-reported safety incidents and must monitor them | [Forum repost](https://sellersasksellers.com/t/important-update-to-our-safety-incident-reporting-policy/7430), via red team X07 | 2026-08-12 / 2026-12-20 | Forum repost; no official Walmart page found |
| H03. Red team verdict "survives with conditions", sharpest version and paid back-test thresholds | [Red team report §8](2026-12-20-redteam-product-safety-incident-gate.md) | 2026-12-20 | Agent opinion |
| H04. Stethy ICPHSO 2026 poster: Zendesk and Salesforce feeds, 100% of inbound triaged for hazards; Axion US$37M Series B with warranty and call-centre data at SharkNinja, Newell, Husqvarna; register apps at US$49–999 a month | [ICPHSO poster](https://cdn.ymaws.com/icphso.org/resource/resmgr/2026_annual/am26_presentations/ai_triage_for_substantial_pr.pdf) (vet Q24); [axion.com](https://www.axion.com/) (X02); [Probata Beauty listing](https://www.gorgias.com/apps/probata-beauty) (X04) | 2025-12 to 2026-10 / 2026-12-20 | Vendor material; Axion Series B is a search summary |
| H05. CPSC expects up to 600 respondents a year filing Section 15(b) reports; red-team US ceiling US$6M–24M a year | [Federal Register 2026-25812 (Justia mirror)](https://regulations.justia.com/regulations/fedreg/2026/12/18/2026-25812.html), via red team X21 | 2026-12-18 / 2026-12-20 | Search summary only (page returned 403); ceiling is an estimate |
| H06. ComplianceQuest markets case-to-complaint triage and automated reportability determination | [Quality Digest PDF](https://www.qualitydigest.com/static/magazine/pdfs/ComplianceQuest-7-31-24.pdf), via [device vet E15](2026-12-20-vet-device-complaint-gate.md) | 2024-07-31 / 2026-12-20 | Vendor slides |
| H07. Orvera markets AI review of every call to find grievance and appeal language agents miss | [Orvera blog](https://orvera.ai/blogs/why-3-percent-call-sample-cms-compliance-liability), via [MA vet G14](2026-12-20-vet-ma-grievance-gate.md) | Undated / 2026-12-20 | Vendor marketing |
| H08. Trimble paid US$246.4M cash for Document Crunch, closed 2026-04-04 | [Trimble 10-Q Q2 2026](https://www.sec.gov/Archives/edgar/data/0000864749/000086474926000108/trmb-20260703.htm), via [construction vet N03](2026-12-20-vet-construction-notice-gate.md) | 2026 / 2026-12-20 | Search summary of SEC filing |
| H09. Wordnerds markets a system that "scans every free-text field for hazard language" with Awaab's Law frameworks | [Awaab's Law vet B28](2026-12-20-vet-awaabs-law-awareness-gate.md) | 2026 / 2026-12-20 | Vendor marketing |
| H10. OSHA: no file is required to prove a change was in kind | [OSHA interpretation letter](https://www.osha.gov/laws-regs/standardinterpretations/2006-07-12-0), via [RIK vet W03](2026-12-20-vet-replacement-in-kind-gate.md) | 2006-07-12 / 2026-12-20 | Agency letter; not checked for withdrawal |
| H11. NHTSA SGO Level 2 data since June 2025: telematics a source on 91% of 3,064 incidents; about 64 text-only reports a year outside Tesla | [NHTSA SGO data](https://static.nhtsa.gov/odi/ffdd/sgo-2021-01/SGO-2021-01_Incident_Reports_ADS.csv), via [ADAS vet D09–D10](2026-12-20-vet-adas-crash-notice-gate.md) | Data to Nov 2026 / 2026-12-20 | Vetting agent's own analysis of public data |
| H12. A 2026 owner contract template fixes about 380 turbine event codes to one responsible party each | [Availability vet Y03–Y04](2026-12-20-vet-availability-verdict.md) | 2026-01 / 2026-12-20 | Agent's count from a PDF extract; one turbine model |
| H13. Axion lists DENSO and Cummins as customers; supplier warranty bills set by contract factors the OEM can overrule | [Axion customers](https://www.axion.com/customers), via [warranty vet J35](2026-12-20-vet-warranty-responsibility-verdict.md) | 2026 / 2026-12-20 | Vendor logos; contract terms per vet report |
| H14. AAIB: a definitive technical cause found in about 5% of one operator's fume occurrences | [AAIB Bulletin 11/2022](https://assets.publishing.service.gov.uk/media/63469a41e90e0731a307b5a2/Airbus_A320-232_G-EUUT_11-22.pdf), via [fume vet Z18](2026-12-20-vet-cabin-fume-event-gate.md) | 2022 / 2026-12-20 | Primary; one operator |
| H15. Homeowners line made a US$16.5B underwriting profit in 2025 | [Insurance Journal on AM Best](https://www.insurancejournal.com/news/national/2026/09/29/887179.htm), via [underwriting vet U11](2026-12-20-vet-claim-notes-underwriting-referral.md) | 2026-09-29 / 2026-12-20 | Trade press |
| H16. Commission CRA FAQ 5.1: awareness examples do "not imply that the manufacturer is required to ... monitor such channels" | [PSIRT vet I03](../../ai-appsec/reports/2026-12-20-vet-psirt-intake-gate.md) | 2026 / 2026-12-20 | Official FAQ, quoted in vet |
| H17. Round 3 neutral verdicts: most dispute types already have a neutral (Arbitration Forums, deposit schemes, IDR entities, Financial Ombudsman) | [Round 3 neutral verdicts notes](../sources/2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md) | 2026-12-20 | Hunter notes; mostly search snippets |
| H18. Round 3 mixed fleet: 12 of 17 kills had a vendor-neutral platform already deciding (Monta, ChargerHelp, Clir, Bazefield, Lift AI, Powerfleet, Fleetio, Axiom Cloud) | [Round 3 mixed-fleet notes](../sources/2026-12-20-decision-hunt-notes/round-3-mixed-fleet.md) | 2026-12-20 | Hunter notes; mostly search snippets |
| H19. Round 1: three of four hunters independently surfaced the product-safety gate | [Hunt notes](../sources/2026-12-20-decision-hunt-notes/README.md) | 2026-12-20 | Hunter notes |
| H20. AHM 913 as quoted: GSE must automatically stop on actual contact with an aircraft and record every such stop | [Patent US11926300B2 background](https://patents.google.com/patent/US11926300B2/en), via [aircraft vet C17](2026-12-20-vet-aircraft-contact-verdict.md) | 2024-03-12 / 2026-12-20 | Standard quoted in a patent, not read directly |
| H21. Samsara cameras on Alaska's GSE (250+ at Seattle since May 2024) and fleet-wide at Swissport North America; footage reviewed after collisions | [AviationPros on Alaska](https://www.aviationpros.com/ground-support-worldwide/airlines/article/55330117/alaska-airlines-uses-ai-driven-technology-to-transform-ramp-safety-culture); [Samsara release](https://www.samsara.com/company/news/press-releases/Aviation-Industry-Success), via aircraft vet C28 | 2024–2026 / 2026-12-20 | Trade press and vendor release |

## Implications

- **Decided:** the owner parked the survivor as [D-004](../../../DECISIONS.md) on 2026-12-20. It is outside D-003 and below the size bar, and is revisited only if the paid back-test passes. It is not added to POTENTIAL-IDEAS.
- **What the hunt says about Kev as an idea source (opinion):** across 13 vettings here and 11 earlier Kev vettings, the cheap per-item decision was never the scarce part. Where judgment over text pays, a vendor that owns the records ships it within about a year. Kev looks more useful as a component inside an idea that already owns its data or channel (for example ideas 1–3) than as the source of a new one. A DECISIONS.md entry could record that, if the owner agrees.
- **If the hunt resumes later:** lenses that produced near misses were "the law imputes knowledge of the firm's own text" and "the measured party scores itself". Both need a payer who loses when the decision is skipped, which most candidates lacked.

## Open questions

- Do mid-size durable-goods brands receive enough real safety items (the red team's kill threshold is about 10 a year per brand) to need a model?
- Will brand counsel accept a dated register of flags, given discovery risk?
- Is the CPSC figure of about 600 §15(b) filers a year correct (seen only as a search summary)?
- Does Axion or a help-desk vendor already sell safety triage to mid-size brands without saying so publicly?
