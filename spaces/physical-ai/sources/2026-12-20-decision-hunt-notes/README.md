# Decision hunt notes (started 2026-12-20)

Working notes for an iterative hunt for a problem that has long needed a cheap, typed decision model (Kev-class: reads text or structured state, returns a calibrated yes/no, choice or score, and can abstain). Model accuracy is out of scope by instruction; the hunt judges the problem, the decision, the buyer and the incumbents.

## Bar for a "solid idea" (set before round 1)

1. **Decision.** A specific, repeated, typed decision over text or structured state that needs judgment; it is not a rule once the data is structured, and its key inputs are not perception or locked in another vendor's system.
2. **Gap.** No incumbent makes this decision well today (checked against shipped products, 2024–2026 funded and YC start-ups).
3. **Payer.** A reachable buyer with a budget is losing money, failing audits or carrying a backlog today, with documented evidence.
4. **Why a decision model.** (Clarified after round 1: "Kev kind" means a cheap, typed, calibrated per-item decision, hosted like Jev or local like Kev. A hosted model doing the job is not a kill; an incumbent product already doing it is.) Volume times per-decision cost makes human or LLM review infeasible (so the decision is sampled, skipped or thresholded today), or the data cannot leave, or a calibrated abstain and auditable record is the product.
5. **Survives two adversarial passes:** a vetting agent recommends "add" or "add reshaped", and a separate red-team pass finds no fatal flaw.

## Exclusions

Eleven Kev ideas already failed vetting (see the physical-ai and ai-appsec reports dated 2026-12-19 and 2026-12-20). Ideas 1–3 in POTENTIAL-IDEAS are ours already. D-001 parks the AI-open Android fork.

## Rounds

Round files are named `round-<n>-<lens>.md`.

### Round 1 (2026-12-20)

Four lenses, about 140 candidates brainstormed, about 60 pre-screened. Three of four hunters independently surfaced the same idea: a product-safety incident gate over customer contacts. A wider pattern emerged: **regulated events hidden in unstructured customer contacts**, where agents tick a box and QA samples a few. Sent to vetting: consumer product-safety incident gate; medical-device service-record-to-complaint gate; Medicare Advantage grievance and coverage-request misclassification gate; PSIRT security-report intake gate (ai-appsec); refinery and chemical plant replacement-in-kind (MOC) gate.

**Round 1 vetting results:**

| Candidate | Verdict | Killer |
|---|---|---|
| Consumer product-safety incident gate | Survives weakly; add reshaped (sell the reviewed record against the clocks; start with returns, warranty, reviews) | Penalised firms already knew; Stethy shows the same product; outside D-003 |
| Medical-device complaint gate | Do not add as proposed | ComplianceQuest, TrackWise AI and integrators claim the decision |
| Medicare Advantage grievance gate | Do not add | Orvera, Spearfish, Mizzeto, Authenticx market 100% call screening; tiny penalties |
| PSIRT security-report intake gate | Do not add as pitched (nearest miss) | No duty to monitor channels (Commission FAQ 5.1); legal may not want the record |
| Replacement-in-kind MOC gate | Do not add as pitched | Nobody is paid to find more changes; costly cases are physical mix-ups |

Round 2 launched: red team on the product-safety gate (widened to MoCRA, supplements, NHTSA EWR, GPSR, Canada); hunters on imputed-knowledge duties and on human-written text about physical hazards.

**Red team on the product-safety gate:** survives with conditions; no fatal flaw found. HSN paid US$16M (2023) on charges built from ~650 complaints and 87 injury reports in its own site reviews, which is the pain the gate addresses. Sharpest version: US durable-goods brands of ~US$50M–1B, CPSA §15(b) first, own-site reviews plus retailer-forwarded notices. Weaknesses: US ceiling estimated at US$6M–24M a year; Axion sits on warranty data at large brands; register apps already sell in cosmetics and supplements. Meets the written bar, but the market is small and it is outside D-003, so the hunt continues for something larger or in scope.

**Round 2 vetting (Opus agents):**

| Candidate | Verdict | Killer |
|---|---|---|
| Claim notes → underwriting referral | Do not add (separate from idea 1; outside D-003) | No loss figure; homeowners line made US$16.5B underwriting profit in 2025; adds interior hazards on only ~5% of homes a year; Federato claims system (2026-08) closes the loop; US ceiling estimated US$2.5M–15M |
| Construction notice-trigger gate | Do not add as pitched (outside D-003) | Trimble bought Document Crunch (US$246.4M), already inside Procore correspondence, RFIs and change events; Datagrid (Procore) and Claims Intelligence cover most of it; lost claims may be known-but-unnotified, not unseen |
| ADAS/ADS crash-notice gate | Do not add (vetter judged outside D-003) | 91% of L2 and 88% of ADS reports come from telematics; ~64 text-sourced reports a year outside Tesla; makers already screen the same claims for TREAD EWR; ceiling estimated US$0.75–3M |
| Awaab's Law awareness gate | Do not add (staff-notes slice survives weakly, feature-sized) | Most misses come via tenant contacts already triaged; Wordnerds markets free-text hazard scanning; Mobysoft reads job notes at 150+ landlords; UK ceiling estimated £2–10M |

Round 3 launched (Opus hunters): recurring investigation-board findings (NTSB, CSB, GAO/OIG, UK PFD reports); neutral reproducible verdicts between counterparties (open weights as the trust feature); mixed-fleet physical decisions no single OEM owns (OCPP, AEMP, BACnet, VDA 5050).

**Round 3 hunter results:**
- Investigation-board findings ([round-3-investigation-findings.md](round-3-investigation-findings.md)): cabin fume-event gate survives pre-screen; passenger-transport safety reports and wildfire inspection-tag priority survive weakly; military-housing work orders (Yardi AI triage, Aug 2026) and pilot-records checks (low volume) killed.
- Neutral verdicts ([round-3-neutral-verdicts.md](round-3-neutral-verdicts.md)): most disputes already have a neutral (Arbitration Forums, deposit schemes, IDR entities, Financial Ombudsman). Opening is self-scored contracts: wind/BESS availability, warranty supplier responsibility, 811 strike fault, freight claims, rail delay attribution.
- Mixed fleet ([round-3-mixed-fleet.md](round-3-mixed-fleet.md)): 12 of 17 kills had a vendor-neutral aggregator already deciding (Monta, ChargerHelp, Clir, Bazefield, Lift AI, Powerfleet, Fleetio, Axiom Cloud). Only aircraft-contact verdict clears the bar.

Round 3 vetting (Opus): availability verdict, warranty responsibility verdict, aircraft-contact verdict, cabin fume-event gate.

| Round 3 candidate | Verdict | Killer |
|---|---|---|
| Warranty supplier-responsibility verdict | Do not add (outside D-003) | Contract, not claim evidence, sets the supplier's bill; OEM overrules and sets off payments; supplier billing records lack narratives; Axion counts DENSO as a customer |
| Wind/BESS availability verdict | Do not add | Per-event categorisation is a table lookup (a 2026 owner template fixes ~380 event codes to one party each); owners already buy independent recalculation; Siemens Gamesa hosts a shared adjustment log; no OEM will name a third-party classifier |
| Cabin fume-event gate | Do not add (outside D-003 as pitched) | Decision mostly a rule; source needs a diagnosis the records lack (definitive cause in ~5% of inspections); AVIATAR, Collins, Veryon shipped repeat-defect clustering 2025–26; FAA met the 2024 mandate with an SDR free-text field |
| Aircraft-contact verdict (ramp) | Do not add | Enhanced GSE records contact by standard (AHM 913); Samsara puts impact video before reviewers on Alaska and Swissport fleets; light contact is perception |

No round-3 idea survived vetting, so no red team ran. The hunt stopped after round 3 at the owner's instruction. Write-up: [decision-model hunt report](../../reports/2026-12-20-decision-hunt.md).

Owner decision (2026-12-20): the product-safety incident register is parked as [D-004](../../../../DECISIONS.md).
