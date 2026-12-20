# Working notes: water-loss expansion vectors and business models

- **Date:** 2026-12-20
- **Question:** how far can "water and leak loss prevention" expand beyond its original pitch? These notes cover one strand: expansion vectors, revenue lines, the decision-model role, fit with idea 1, scope, and sizing.
- **Original pitch:** leak and freeze sensing with automatic shutoff, plus an AI triage agent that filters false alarms, dispatches a vendor and writes up the claim. Buyers: rental operators with 2k–20k units and their insurance brokers. It was recommended in the archived IoT space and archived by D-002, not killed on evidence ([DISCARDED-IDEAS](../../../../DISCARDED-IDEAS.md), row "Water and leak loss prevention for rental operators").
- **Method:** desk research only. No buyer was interviewed and no vendor was demoed.
  - The web-search budget ran out partway through. Some planned checks were not made: home-warranty revenue (Frontdoor), operator counts by portfolio size, Verisk commercial water-claim counts, and multifamily water severity.
  - Figures carried from earlier repo reports were not re-checked; they are marked "carried".
- **Labels.**
  - **Read:** the page or PDF was fetched and its text read.
  - **Snippet:** only a search summary was seen.
  - **Estimate** and **opinion** are marked where used.
  - **Scores** (strong / medium / weak) are opinion. Each has a reason.
- **Evidence IDs:** [W01]–[W60], listed at the end.

## Summary

- **The strongest expansion is not a new peril. It is a new verdict, sold to a new payer: cause and onset of a water loss, for the insurer (opinion).**
  - "Sudden and accidental" versus "continuous or repeated seepage" is the most disputed question in non-flood water claims [W03, W04].
  - Industry estimates give water the highest denial rate of any homeowners claim, at about 10% [W02].
  - At its peak, around half of Citizens' water claims in South-East Florida went to litigation [W06, W07].
  - Experts find a leak "extremely difficult" to date once remediation has started [W03]. Time-stamped readings from before the loss, or from the first visit, are exactly the evidence that is missing.
- **Insurers already price per-event verdicts in water cover.**
  - Insight Risk's builders'-risk Alert Response Credit halves a US$250k water deductible to US$125k if the insured responds to an alert in time [W22].
  - Shepherd and Brickeye cut water deductibles by 50% or more [W23].
  - Stand and Moen waive a limited water endorsement when a device is active [W24].
  - An October 2026 review concludes that the evidence supports conditions of cover more than discounts [W17].
- **Several adjacent perils share the same buyer and the same in-unit install: freeze, appliance supply lines, water heaters and HVAC condensate.**
  - In Chubb's commercial mix, these sources plus vacancy and sprinklers make up about 56% of interior water losses: toilets 15%, water heaters 11%, HVAC 8%, vacancy 8% and sprinklers 14% [W15]. Sprinklers need a riser install.
  - Mains-level devices reach only the pressurised side, about 60% of non-weather water losses [W17].
  - Mould and damp, sewer backup, sprinklers and roofs need different installs or different buyers.
- **Prevention itself is crowded and moving to insurer-sold managed services:**
  - Asurion LeakProtect, with Phyn, launched September 2026 [W25];
  - Moen with Stand and Farmers [W24, W48];
  - SmartRent at 942k units, claiming a 50% cut in customers' water losses (no sample given) [W26, W27];
  - Kairos, ProSentry and WINT (US$36M Series D) [W29, W31, W32].
- **Rough sizing (estimate, low confidence).**
  - The original US pitch has an addressable market of about US$0.1–0.35B a year, and a realistic share of US$10–50M ARR.
  - Adding the insurer-facing layers (cause and onset verdicts, subrogation evidence, device-conditioned programmes) takes the US opportunity to about US$0.5–1.25B a year.
  - Most of the gain goes to the insurer-facing layer, which is idea 1's buyer, not to the rental operator.

## 0. Baseline facts carried into this strand

| Fact | Source |
|---|---|
| US homeowners water and freeze claims: 1.42 per 100 house-years, average US$17,240 (2020–2024) | [W01] carried |
| Non-weather water: frequency −7.8% and severity +2.5% in 2025; severity +63% since 2019 | [W52] snippet |
| US apartment property insurance averaged US$68 per unit per month in 2024, up from US$39 in 2019 (real terms). That is about 5% of revenue; owners bear about 72 cents of each extra dollar | [W18] read |
| 70.2% of multifamily firms reported a water-damage claim in 2022, the top category (NMHC, 160 firms) | [W19] read |
| 61% of multifamily firms raised deductibles in the past three years to keep cover affordable | [W20] snippet |
| UK escape-of-water claims on multi-occupancy buildings rose from £652M (2017) to £1.3B (2025), per ABI as cited | [W17] read |
| UK residential real estate: insurers now report average escape-of-water claims of £5,000–10,000, against £2,000–3,000 five years ago | [W40] snippet |
| One failure in a multi-unit building can produce "dozens of parallel claims" (NFP broker) | [W54] read |
| SmartRent: 941,977 units; hardware revenue +61% in Q3 2026; SaaS ARPU US$5.67 per unit per month (2025) | [W27] carried |

## 1. Adjacent perils on the same sensors or install

**Shared buyer and install test.** "Same install" means an in-unit or riser point sensor (leak plus temperature), or a meter-level flow sensor, fitted by the same crew on the same visit. "Same buyer" means the rental operator's risk or maintenance lead, and their property insurer.

| Peril | Same buyer? | Same install? | Key evidence | Score | Size note |
|---|---|---|---|---|---|
| Freeze (pipes, vacant units, sprinkler freeze) | Yes | Yes: temperature is already in most leak pucks | Insight Risk's credit counts temperature-drop alerts [W22]. About US$50M of 2021 Texas-freeze subrogation went through one firm [W13]. Vacancy is 8% of commercial water losses [W15]. UK frozen-pipe escape-of-water claims average £21,234 [W39] | **Strong.** No extra hardware; high severity; clear causation for subrogation | Inside the original price; adds severity, not units |
| Appliance supply lines (toilets, washers, dishwashers, ice makers) | Yes | Yes: point sensors under each appliance | Toilets are 15% of commercial water losses [W15]. In Liberty Mutual's trend programme, 87% of 3,189 claims involved supply lines; 7,000 washing-machine-hose claims were pooled [W09]. About 40% of water claims involve failed plumbing [W11] | **Strong.** The most common source; it also feeds subrogation | Core of the original pitch |
| Water-heater failure prediction | Yes | Detection yes (pan sensor). Prediction needs install date and age, not AI | 11% of commercial water losses; "high failure rate after 7–10 years" [W15]. Rheem LeakGuard caps a leak at about 20 oz; A.O. Smith Leak Shield is built in [W47]. Average claim about US$4,400 (old IBHS figure, secondary) [W57] | **Medium.** Detection is strong. Prediction is mostly an age rule, and the makers own built-in shutoff | Small add-on; a rule (replace at 8–10 years) gets most of the value |
| HVAC condensate | Yes | Yes: sensor in the drain pan or closet | HVAC is 8% of commercial water losses (clogged drains, frozen coils) [W15]. A Florida case shows a US$10k water endorsement for AC discharge [W42] | **Medium.** Common in Sun Belt garden-style stock (opinion). Code-required float switches already exist, so detection is cheap and the value is the record | Small add-on |
| Mould and damp (UK Awaab's Law; US mould claims) | Yes (landlord) | Partly: an RH/temperature sensor in the same unit | UK: in force for social landlords since 27 Oct 2025. HomeLINK has 821,043 devices; Switchee has 130+ providers, priced from £99 a home. Sensor alerts are not "in themselves" awareness. The private-rented extension is at consultation (closed 18 Dec 2026), 4M → 9M homes, possibly 2028–2030 [W44, W45]. US: insurers exclude or sublimit mould, often at US$10k [W42]; the big tenant verdicts found date from 2001 [W43] | **Weak now; medium if the private rented sector is added.** UK incumbents own the sensors; the US payer is the landlord, not the insurer. A damp log proves the landlord knew, so the evidence cuts both ways | UK social housing: a crowded £ tens-of-millions niche (opinion). Watch the private-rented timing |
| Sewer backup | Partly | No: needs floor-drain or backwater-valve hardware, ground floors and basements only | 5% of commercial water losses [W15]. Endorsement sublimits are typically US$5k–25k [W46]. Drain-side losses are about 40% of non-weather water losses, out of reach of a mains sensor [W17] | **Weak.** Different install; low limits cap the payer's interest | Small |
| Fire-sprinkler leaks and freeze | Yes (owner, insurer) | Partly: low-temperature and leak sensors in riser rooms and attics; the system itself belongs to licensed fire contractors (NFPA 25) | 14% of commercial water losses [W15]. Dry systems that fill and freeze; a six-figure sprinkler-freeze loss example [W13] | **Medium.** High severity per event; matters for mid- and high-rise, less for garden-style | Building-level add-on (riser count, not units) |
| Roof leaks | No (roofing and facilities) | No: membrane leak-detection systems | 15% of commercial water claims [W15]; residential roof water is mostly wind and hail (weather) | **Weak.** Different install, buyer and trade; weather-driven | Out of scope |
| Appliance makers as a sensor source | No | — | Covered in 2f below | — | — |

**Answer.** Freeze, supply lines, water-heater leaks and condensate share the buyer and the install with the original pitch. In Chubb's mix, these plus vacancy and sprinklers make up about 56% of commercial interior water losses [W15]. Sprinklers share the buyer but need a riser install. Mould and damp share the buyer and partly the install, but in the UK the incumbents own it and in the US the insurer does not pay for it. Sewer backup and roofs fail both tests.

## 2. Revenue lines beyond per-unit SaaS

### 2a. Hardware as a service

- **Evidence:**
  - Stand and Moen offer the Flo shutoff for under US$25 a month on a 36-month contract, or a one-off purchase [W24].
  - Asurion LeakProtect is an end-to-end managed programme sold to carriers. It covers assessment, plumber install, monitoring, "human review of significant alerts" and warranty administration [W25].
  - ProSentry charges US$1 per sensor per month for monitoring, with 4–5 sensors in a one-bedroom unit [W29].
  - SmartRent's hardware revenue was up 61% in Q3 2026 [W27].
- **Score: weak as an expansion vector.** It is a billing form, not a new pool, and Asurion and Moen already do it at insurer scale. It is useful only to lower the operator's upfront capital spend.
- **Size:** no new pool. It moves US$100–250 per unit of point sensors, or US$500–2,000 per unit for flow plus shutoff [W30], from capital spending into monthly fees (estimate).

### 2b. Insurance-linked models

**Device-required MGA or programme business.**
- **Evidence:**
  - Insight Risk is an MGA that "designs, procures, installs, and oversees" its own IoT monitoring for builders' risk. Example: a US$250k water deductible gets a 5% premium credit and an initial cut to US$200k. It falls to US$125k if the insured responds to an alert within the required timeframe; the maximum cut is 50% [W22].
  - Shepherd and Brickeye: "50% or more" off water deductibles. Zurich's example is US$2M against US$1M [W23].
  - Stand and Moen: an active device can waive a limited water endorsement on older homes [W24].
  - Citizens Florida capped non-weather water at US$10k unless the insured used its managed repair programme [W08].
  - The October 2026 review: the evidence "supports conditions of cover and mandates more than premium discounts" [W17].
  - No habitational (apartment) MGA that requires devices was found; the searches returned only builders'-risk and homeowners examples.
- **Score: medium.** The economics are strong, and the per-event "responded in time" verdict is already priced. But it needs carrier capacity, licences and actuarial proof, and it has the longest cycle.
- **Size (estimate):** about US$14.5B a year of US apartment property premium (17.8M apartment units × US$68 × 12) [W18, W21]. A device-required programme writing 0.5–1% of that is US$70–145M of premium. At 15–25% commission that is about US$10–36M of revenue, plus any profit commission.

**Shared premium credits.**
- **Evidence:**
  - Credits exist but are informal and vary. IBHS says only that "some insurers may offer premium discounts" [W16]. Yardi says individual-risk premium modifications of up to 25% are possible (vendor) [W60].
  - A New York condo's premium rose from US$150k to US$850k after water incidents, then fell by US$300k after detection was installed (vendor anecdote) [W28].
  - UK: customers who made escape-of-water claims "saw no reduction in quoted premiums", unlike other claim types [W41].
- **Score: weak.** Credits are thin, discretionary and slow to show up, and the review evidence favours conditions over discounts [W17].

**Parametric water cover.**
- **Evidence:**
  - Sensor-triggered parametric cover exists for flood depth (FloodFlash, Descartes) [W51].
  - No parametric product for escape of water was found.
  - FloodFlash's wording calls artificially triggering the sensor fraud [W51]. Moral hazard is much worse for a leak sensor inside the insured's own unit.
- **Score: weak.** One niche is possible but untested: a parametric buy-down of the large water deductibles (US$100k–2M) in builders' risk and habitational, paid when a signed sensor record confirms the event (opinion).

### 2c. Claims evidence and subrogation

- **Evidence on money:**
  - Liberty Mutual's subrogation head said, of its trend programme, "Our recoveries last year were greater than our profit." The programme pooled 3,189 toilet and supply-line claims, 87% of them supply lines [W09].
  - Aviva Canada: "our most frequent recovery actions are on water damage", and about 40% of water claims involve failed plumbing [W11].
  - About 15% of all claims are said to close with a missed subrogation opportunity, roughly US$15B a year. This figure is attributed to the National Association of Subrogation Professionals (NASP) [W12, snippet].
  - Water and freezing cost insurers US$15–20B a year [W13].
- **What carriers lack:**
  - **The failed part.** "Without evidence, you have no claim" [W09]. "Nobody told us to keep it. We just trashed it" [W10].
  - **Proof of defect.** Without an expert, carriers "usually lose" to claims of misuse, age and comparative fault [W09].
  - **A manufacturer identifier.** Generic online filters lack serial numbers [W10].
  - **Installation and maintenance history,** and records of recent work [W10, W13].
  - **A legal route.** Some routes are barred by the economic loss rule, for example a supply line that came with the house (Idaho) [W14].
- **What a sensor and verdict record adds (opinion).** It adds:
  - the failure time and flow signature, which separate a sudden burst from a slow drip;
  - temperature at failure, which matters for freeze claims against contractors and HVAC operators [W13];
  - the appliance and install date, if registered at install;
  - an automatic "preserve the part" prompt, with a photo of the tag.

  It does not prove a product defect. The physical part and a lab are still needed.
- **Score: medium.** The money is proven and the evidence gap is specific. But sensor data only supports a defect case, and subrogation firms and Verisk-type platforms already run the recovery work.
- **Size (estimate):** about 40% of US$15–20B is US$6–8B of plumbing-failure losses. If better evidence lifts recoveries by 1–2 points of water losses paid, that is US$150–400M a year more recovered. At typical 20–33% contingency fees, that is a revenue pool of about US$30–130M a year.

### 2d. Restoration referral fees

- **Industry size:**
  - IBISWorld puts US damage restoration at US$7.2B in 2025, across 62,582 businesses [W33, snippet].
  - Mordor puts US disaster restoration at US$17.91B in 2025, with water at 32.6%, or about US$5.8B [W34, snippet].
  - Typical consumer water jobs average about US$3,800 [W38, snippet]. Insurance mitigation jobs are often US$3,000–8,000 (operator guide, snippet).
- **Referral economics:**
  - Plumbers receive "as much as $1,000 for a referral" (Utah Insurance Department, 2025) [W35]. Forum anecdotes put it at US$700–1,300 cash per job, with bidding wars [W37].
  - Third-party administrator (TPA) and managed-repair networks charge restorers about 5–20% of the invoice, most often about 8% (vendor blog) [W36].
  - Utah's regulator warns homeowners to ask whether the plumber gets a referral fee [W35].
  - Citizens Florida used a US$10k cap to push water repairs into its managed repair programme, after assignment-of-benefits abuse [W08].
- **Score: weak for idea 1, weak-to-medium as a side line for an operator-facing company.**
  - Insurers prefer to control the restorer through managed repair, not to pay for leads.
  - A referral fee makes the evidence provider conflicted. That is the same failure mode as Florida's assignment-of-benefits era.
  - Operators already have preferred-vendor contracts.
- **Size (estimate):** about US$2.4–5.8B of water restoration × about 8% is a US$190–460M a year fee pool. A sensor company's realistic capture is small, and it would hurt neutrality.

### 2e. Utility or municipal water-loss angles

- **Evidence:**
  - Utilities subsidise consumer flow monitors for conservation. LADWP has 25,000 Flume installs at US$24 after discount; Portland refunds US$25 [W49].
  - HomeServe sells service-line plans through about 1,350 municipal and utility partners to nearly 5M customers [W50].
  - The repo's round-1 pre-screen killed utility leak alerts: fixed thresholds work, the problem is customer follow-through, and the inputs are locked in meter head-ends [W56].
  - Non-revenue water is a distribution-network problem, with a different buyer and different sensors (opinion).
- **Score: weak.** The goal (conservation), the buyer and the install all differ. At most, utility rebates could subsidise owners' devices.

### 2f. Warranty partnerships with water-heater and appliance makers

- **Evidence:**
  - Rheem and A.O. Smith build leak detection and shutoff into the heater [W47].
  - American Home Shield installs Moen devices at a flat rate, and Farmers promotes Moen [W48].
  - The repo's warranty supplier-responsibility vetting found that the party holding the money (the manufacturer) also holds the final word, and that no contract slot exists for a per-claim verdict [W59].
- **Score: weak.** The makers own the sensor. A cause verdict that names their part is the basis of a subrogation claim against them (2c), not a partnership.

## 3. Decision-model role: where a cheap per-event typed verdict matters

| Verdict | Who pays for it | Rule or judgment? | Incumbents | Score |
|---|---|---|---|---|
| Real vs false alarm | Operator (night calls); managed programmes | Mostly rules plus human review | Asurion's "human review of significant alerts" [W25]. ProSentry claims zero false alarms in 3,610 leaks [W28]. Fireavert logged 5,251 leaks at 25 properties in a year, "some" of them spills or false alarms [W30] | **Medium.** Needed at volume, but already covered by rules and people |
| Severity | Operator (whether to dispatch tonight); insurer (reserving) | Judgment: flow rate, location, floor, units below | No typed severity product found | **Medium.** Most useful in multi-unit buildings, where water travels down [W54] |
| Shut off now or wait | Operator | High stakes when the valve serves a riser or a whole building | Valves run on rules. The Kev deep dive kept shutoff on rules, not the model [W55] | **Weak as a product.** It is also D-002 territory (automation) |
| Dispatch which trade | Operator | Mostly rules from intake text | AppFolio Realm-X, Lessen, Property Meld, EliseAI, Buildium [W53] | **Weak.** Crowded; text workflow; outside D-003 |
| Covered vs excluded cause, with onset dating (sudden and accidental vs gradual seepage) | Insurer claims, TPA, MGA; the policyholder in disputes | **Judgment.** Today it rests on expert opinion from wood decay, mould and staining [W03] | None found that sells a typed, signed onset and cause record | **Strong pain; medium as a product** (see below) |
| Responded in time (deductible credit) | MGA or insurer | Rule-like but needs a trusted timestamp | Insight Risk runs it in-house [W22] | **Medium.** Proves that insurers price per-event verdicts |
| Evidence complete and part preserved (subrogation flag) | Insurer subrogation unit | Checklist plus judgment | Subrogation firms; no sensor-side product found | **Medium** |

### The coverage-cause verdict

**Evidence on how often it is disputed.**

- **Water has the highest denial rate.** Industry estimates give water damage "the highest denial rate of any homeowners claim", at about 10% (unnamed sources). The stated reasons are gradual leaks, seepage and deferred maintenance [W02].
- **Policyholder attorneys say no other area is disputed more.** They write: "There are few areas where homeowners and insurance companies disagree more often than on routine non-flood water damage claims." Insurers lean on vendor "experts" to show a leak lasted more than 14 days. Once remediation has begun, experts find it "extremely difficult to evaluate the temporal component". Policyholders rarely hire their own expert while the evidence is fresh [W03].
- **The UK Ombudsman sees these complaints regularly.** The Financial Ombudsman Service lists "the damage was gradual" as a type of decline it sees, and says customers "often complain because they don't think the damage was gradual". The insurer must prove an exclusion applies. The Ombudsman also asks whether the customer "could have known about the damage" [W04].
- **UK acceptance rates are low.** Buildings-insurance claims acceptance was about 62% in 2025 (FCA value-measures data, via secondary analysis). That figure is not broken down by cause [W05, snippet].
- **Florida litigation peaked at about half of water claims.** Citizens' chief executive said nearly 50% of water-related claims were litigated in 2016, against under 15% in 2011 [W06, snippet]. Non-catastrophe litigation fell to 6% by 2023 after the 2022 reforms, and to 16% in South Florida [W07].
- **Courts split on the 14-day exclusion.** Some found coverage for the first 13 days. In others, the insured lost for lack of evidence separating early damage from later damage [W58, snippet].
- **No figure exists for the share of denials caused by gradual-leak exclusions.** Getting one would need state complaint data or carrier data. This is a gap.

**Is the cause verdict a stronger product than prevention? Yes as the product; no as the door opener (opinion).**

- **Why it is stronger:**
  - Prevention is crowded and moving to insurer-sold managed services: Asurion, Moen, Phyn, Flume, LeakBot, SmartRent, Kairos, ProSentry and WINT [W24, W25, W27, W29, W31, W32].
  - Prevention's measured effect keeps shrinking. A 96% claim fell to about 36% overall once only the pressurised side was counted [W17].
  - The cause and onset question is the one carriers, policyholders, courts and ombudsmen fight over, and nobody sells a neutral, time-stamped record of it.
  - It is worth more per event than a false-alarm filter.
- **Why it cannot stand alone:**
  1. **It needs data from before the loss**, from someone else's installed sensors or from the first restorer visit. The second is idea 1's drying-log module (Damp Log).
  2. **The most disputed leaks are hidden** (inside walls, shower pans, under floors), where floor pucks do not reach.
  3. **The evidence cuts both ways.** A whole-unit flow log showing a continuous trickle for 30 days proves gradual seepage against the insured. Operators may resist sharing data unless the programme promises to treat "dry until time T" as proof of a sudden onset.
  4. **The carrier decides coverage.** A third-party verdict can only be advisory evidence.

## 4. Fit with idea 1 (loss evidence layer for commercial insurers)

**What idea 1 is.** One system that turns cheap sensors and existing cameras into the loss record insurers and claims firms need, one module per peril, with water damage (drying logs for restorers) as the first listed module. The buyer is the commercial property and casualty insurer, MGA or claims firm; the insured site is where it is installed. The Kev deep dive narrowed it to escape of water on builders' risk and commercial property, with the signed verdict as the product [W55].

**My call (opinion): water is the right first peril for idea 1. The rental-operator prevention business is a separate company.**

- **Water fits idea 1:**
  - The verdict (cause, onset, severity, mitigation done, evidence complete) is the same artefact idea 1 sells, and the payer is the same: the insurer, MGA or TPA.
  - Habitational portfolios are a good first site type next to builders' risk. Water is the top claim type for 70% of operators [W19], one failure causes many parallel claims [W54], deductibles are rising [W20], and UK multi-occupancy escape-of-water losses doubled to £1.3B [W17].
  - Large operators already have sensors installed, for example SmartRent's 942k units [W27]. Idea 1 can consume those feeds rather than install its own, if a programme makes data sharing a condition of cover.
- **The operator-facing pitch is a different company:**
  - Its buyer (the operator's maintenance or risk lead), product (install, shutoff, night dispatch) and competitors (SmartRent, Kairos, ProSentry, WINT, AI maintenance triage) all differ from idea 1's.
  - Most of its hardware and automation sits in D-002 (section 5).
  - Building it would turn idea 1 into a hardware-install company, against idea 1's own finding that value lies in the record and the payer, not the model.
- **What to carry into idea 1's water module:**
  - onset dating and the sudden-versus-gradual verdict;
  - the "responded in time" record for deductible credits;
  - the subrogation pack (failure signature, part-preservation prompt, appliance and install date);
  - post-loss drying logs (already in idea 1).

## 5. Scope: D-003 vs D-002

D-003 brings in "gadgets and retrofits that perceive and interpret the physical world", even if they never act. Connectivity, hubs, commissioning and home or building automation stay with the archived IoT space, which is parked under D-002 [DECISIONS.md].

| Component of an expanded water idea | Where it sits | Why |
|---|---|---|
| Interpreting leak, freeze, humidity and flow signals: real vs false, severity, cause, onset dating | **D-003** | Interprets the physical world for a payer |
| Signed evidence record and subrogation pack; post-loss drying and moisture verdicts (Damp Log) | **D-003** | Same; already idea 1's module |
| A self-contained sensing gadget, such as an escape-of-water evidence box with flow, acoustic and temperature sensing that does not control valves | **D-003** | A sensing retrofit that does not act. The Kev report kept valves on rules [W55] |
| Ingesting third-party sensor feeds (SmartRent, Kairos, Brickeye, Phyn) through their APIs | **D-003, borderline** | An integration to read data, not commissioning or automation. Keep it read-only (opinion) |
| Automatic shutoff logic and valve actuation ("shut off now or wait" as an automated action) | **D-002** | Home and building automation rules |
| Hubs, gateways and LoRaWAN or Thread networks; portfolio-wide install and commissioning | **D-002** | Named in D-003 as staying with IoT |
| Thermostat "climate protection" for freeze (SmartRent-style) | **D-002** | Building automation |
| Night dispatch and work-order agent over resident texts | **Neither** | Property-operations text workflow; outside D-003, like the Awaab's Law text gate [W44] |
| Device-required MGA or programme design | **Not a space question** | A business model, not a technology space. Usable by idea 1 without reopening D-002 |

**Answer.** The interpreting layer and the evidence record fit D-003 without reopening D-002: verdicts, onset dating, the subrogation pack, drying logs and a sensing-only evidence box. The original pitch's automatic shutoff, gateways, commissioning and installed-device platform all sit in D-002. Reviving the operator-facing prevention company would need D-002's trigger: both active spaces parked, or the founders choosing to widen the search. Neither has happened, so that is the user's call.

## 6. Sizing (all estimates; low confidence)

### Original pitch, bottom-up (US)

- **Apartment units:** 45.6M renter households × 39% living in apartments ≈ 17.8M [W21].
- **Units held by operators with 2k–20k units:** assumed 25–40% of apartment stock, so about 4.5–7M units. No source was found for the distribution by portfolio size.
- **Water-only monitoring software:** US$2–4 per unit per month, or US$24–48 a year. Anchors: ProSentry at US$1 per sensor per month with 4–5 sensors [W29]; SmartRent's whole-platform SaaS ARPU of US$5.67 [W27].
- **Software addressable market:** about **US$110–340M a year.** Hardware is a one-off US$0.45–1.75B over the install cycle, at US$100–250 per unit [W30], at thin margins.
- **Realistic share after 5–7 years:** 10–15% of the segment, or **US$10–50M ARR**. SmartRent, Kairos, ProSentry, WINT and Asurion-type insurer programmes compete for the same units.

### Top-down loss pool (US multifamily)

- **Insurance cost:** about US$14.5B a year, from 17.8M units × US$68 per unit per month × 12 [W18, W21]. The Trepp sample (CMBS-financed properties) may skew to larger, coastal properties.
- **Insured water losses:** assume water is 25–40% of losses and the loss ratio is 55–65%. That gives about US$2.2–3.5B a year (opinion on the shares).
- **Retained losses:** add retained water losses under rising deductibles [W20]. The total US multifamily water loss is then about **US$3–5B a year**.
- **Implied software revenue:** a prevention-and-evidence product capturing 3–5% of the loss it addresses yields US$100–250M a year. That matches the bottom-up figure.

### Expanded opportunity (US, annual)

| Layer | Pool | Basis |
|---|---|---|
| Original operator prevention SaaS, plus same-install perils (freeze, supply lines, heaters, condensate) | US$0.11–0.34B, plus 20–30% for added perils | Section above; the added perils raise price per unit more than unit count |
| Cause and onset verdict plus evidence pack, sold per claim to carriers and TPAs (all residential, habitational and commercial lines) | US$0.15–0.25B | About 1.3M residential water claims a year (1.42 per 100 × about 90M policies [W01], estimate) plus 0.2–0.4M commercial (guess). US$50–150 per claim with data; US$300–600 for the roughly 10% that are disputed or large |
| Subrogation uplift fees | US$0.03–0.13B | Section 2c |
| Device-required programme (MGA commission) | US$0.01–0.04B | Section 2b |
| Restoration referral | US$0.19–0.46B pool, but realistic capture is small and conflicted | Section 2d; excluded from the total |
| **Total excluding referral** | **About US$0.5–1.25B a year** | About 3–4 times the original pitch |

- **UK (not summed):**
  - Escape-of-water losses on multi-occupancy buildings are £1.3B a year [W17]. Domestic escape of water is about £1.8M a day in an older ABI figure, roughly £0.66B a year [W39, snippet].
  - Awaab's Law damp sensors for about 4M social homes are owned by HomeLINK and Switchee [W44].
- **Read-out:**
  - The expansion multiplies the opportunity mainly by adding the insurer as payer for verdicts and evidence across every water claim, not by adding perils for operators.
  - That insurer-facing layer is idea 1's market. Idea 1's earlier per-gadget estimate was US$100M–1B a year.

## 7. Open questions and proposed tests

1. **Will a habitational carrier, MGA or TPA accept a third-party onset and cause record as evidence, and pay per claim?** Test: five calls with habitational claims managers and programme MGAs, plus two with subrogation counsel.
2. **Will operators share sensor logs with their insurer** if "dry until time T" is treated as proof of a sudden onset? Can SmartRent and Kairos data be exported by API?
3. **Back-test:** 100 closed water claims with sensor or restorer moisture data and the adjuster's cause and duration finding. Measure agreement, and how often the record would have changed the coverage call.
4. **Share of water denials and disputes caused by gradual-seepage exclusions.** Needs state complaint data (for example from Texas and Florida) or carrier data; not found.
5. **Number of US operators with 2k–20k units, and the units they hold.** Not found; the NMHC 50 lists were not read.
6. **A habitational device-required programme.** None found. Check whether one exists before treating it as open.

## Evidence

All entries were checked on 2026-12-20. "Carried" means taken from an earlier repo report and not re-opened today.

| ID | Claim | Source | Source date | Read / snippet |
|---|---|---|---|---|
| W01 | Homeowners water and freeze claims: 1.42 per 100 house-years, average US$17,240 (2020–2024) | [Insurance Information Institute](https://www.iii.org/fact-statistic/facts-statistics-homeowners-and-renters-insurance), via the [IoT validated evaluation](../../../../archive/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md) | 2020–2024 data | Carried (read 2026-12-16) |
| W02 | Water has "the highest denial rate of any homeowners claim", about 10% (unnamed industry estimates); 22.6% of homeowners claims; average US$15,400; reasons: gradual leaks, seepage, maintenance | [Insurance Business US](https://www.insurancebusinessmag.com/us/news/property/water-damage-has-the-highest-denial-rate-of-any-homeowners-claim--it-matters-for-every-client-588244.aspx) | 2026-09-02 | Read |
| W03 | "Few areas where homeowners and insurance companies disagree more often"; insurers' vendor experts set duration; dating a leak after remediation is "extremely difficult"; 14-day wording; Citizens rate rise over water claims | [United Policyholders: Pollack & Wade, "Temporal requirements for water damage exclusions"](https://uphelp.org/claim-guidance-publications/temporal-requirements-for-water-damage-exclusions-in-homeowner-policies) | Undated, about 2016–17 (latest citation 2016) | Read (PDF converted to text) |
| W04 | The Ombudsman sees declines because damage "was gradual"; the insurer must prove an exclusion; asks whether the customer "could have known" | [Financial Ombudsman Service: gradual damage](https://www.financial-ombudsman.org.uk/gradual-damage) | Undated (© 2026) | Read |
| W05 | Home claims acceptance 62–71% in 2025; buildings about 62% | [FCA GI value measures 2025](https://www.fca.org.uk/data/general-insurance-value-measures-data-2025); [Insurance Business UK](https://www.insurancebusinessmag.com/uk/news/property-insurance/some-home-insurers-accept-45-of-claims--others-accept-85-585323.aspx); [Which?](https://www.which.co.uk/policy-and-insight/article/some-home-insurers-still-accepting-fewer-than-half-of-customer-claims-which-finds-aHBog5V10oOi) | 2025–2026 | Snippet |
| W06 | Citizens: nearly 50% of water claims litigated in 2016, under 15% in 2011; about 50% in South-East Florida in 2018 | [Insurance Journal](https://www.insurancejournal.com/news/southeast/2018/06/21/492865.htm); [Insurance Journal](https://www.insurancejournal.com/news/southeast/2016/01/25/396171.htm) | 2016–2018 | Snippet |
| W07 | Citizens non-catastrophe litigation: 14% (2020) to 6% (2023); South Florida 28% to 16%; linked to SB 2A | [Carrier Management](https://www.carriermanagement.com/news/2024/06/19/263473.htm) | 2024-06-19 | Read |
| W08 | Citizens proposed a US$10k cap on water repairs outside its managed repair programme; assignment-of-benefits abuse | [Claims Journal](https://amp.claimsjournal.com/news/southeast/2017/06/21/279050.htm) | 2017-06-21 | Read |
| W09 | Liberty Mutual trend programme: 3,189 claims, 87% supply lines; "recoveries … greater than our profit"; 7,000 washing-machine-hose claims across 27 carriers; manufacturer defences; "Without evidence, you have no claim" | [Claims Journal](https://amp.claimsjournal.com/news/national/2012/06/11/208280.htm) | 2012-06-11 | Read |
| W10 | Preserve evidence in water subrogation; "Nobody told us to keep it. We just trashed it."; generic filters lack serial numbers; 29.4% of homeowners claims in 2019 | [Claims Journal](https://amp.claimsjournal.com/news/national/2022/03/11/309137.htm) | 2022-03-11 | Read |
| W11 | About 40% of water claims involve failed plumbing; water damage is Aviva Canada's most frequent recovery action | [Aviva Canada](https://www.aviva.ca/en/business/news-and-insights/subrogation-helps-recover-property-losses/) | 2025-05-20 | Read |
| W12 | 15% of claims close with a missed subrogation opportunity, about US$15B a year (attributed to NASP) | [PropertyCasualty360](https://propertycasualty360.com/2021/09/17/insurers-are-overlooking-subrogation-options-when-paying-claims/?amp=1); [Genpact](https://www.genpact.com/insight/maximize-subrogation-opportunities-to-strengthen-the-bottom-line) | 2021-09-17; 2025 | Snippet (article body not served) |
| W13 | Frozen-pipe causes and subrogation targets; water and freezing cost US$15–20B a year; about 1 in 50 homes; about US$50M of Texas-freeze subrogation at one firm; sprinkler-freeze example | [Claims Journal viewpoint](https://claimsjournal.com/news/national/2022/07/06/311368.htm) | 2022-07-06 | Read |
| W14 | Economic loss rule barred a tort claim over a toilet supply line that was part of the house when sold (Idaho) | [White and Williams](https://whiteandwilliams.com/the-subrogation-strategist/part-of-the-whole-idaho-district-court-holds-economic-loss-rule-bars-tort-claims-related-to-water-supply-line-that-was-part-of-home-purchase) | Undated | Snippet |
| W15 | Chubb top 10 commercial interior water sources: roofs 15%, toilets 15%, sprinklers 14%, water heaters 11%, HVAC 8%, vacancy 8%, boilers 7%, sewer 5%, tanks 4%, mains 3% | [Chubb](https://www.chubb.com/us-en/businesses/resources/10-most-common-sources-of-commercial-water-damage.html) | 2021-02-09 | Read |
| W16 | IBHS: smart water monitors can auto-close the main valve; "some insurers may offer premium discounts" | [IBHS](https://ibhs.org/prevent-interior-water-damage-at-your-business/) | Undated | Read |
| W17 | Prevention evidence review: 96% (2020), 44% (2022), 60% pressurised-side only, giving about 36% overall; pressurised side about 60% of non-weather water losses; supports conditions of cover over discounts; ABI multi-occupancy escape of water £652M (2017) to £1.3B (2025) | [Connected Insurance Hub](https://www.connectedinsurancehub.com/what-escape-of-water-proves-about-proof/) | 2026-10-26 | Read |
| W18 | Apartment insurance US$39 to US$68 per unit per month (2019–2024, real); 5% of revenue; 72 cents of each dollar borne by owners | [Federal Reserve FEDS Note](https://www.federalreserve.gov/econres/notes/feds-notes/rising-property-insurance-costs-and-pass-through-to-rents-for-apartment-buildings-20250919.html) | 2025-09-19 | Read |
| W19 | NMHC survey: 70.2% of 160 firms reported water-damage claims in 2022, the top category | [Multifamily Dive](https://www.multifamilydive.com/news/top-reasons-for-multifamily-property-claims/686724/) | 2023-07-12 | Read |
| W20 | 61% of multifamily firms raised deductibles in the past three years (NMHC 2023) | [Multifamily Executive](https://www.multifamilyexecutive.com/index%2Ephp/business-finance/61-of-multifamily-firms-have-increased-their-deductibles-to-maintain-affordability_o) | 2023 | Snippet |
| W21 | 45.6M renter households; 39% of renters live in apartments | [NMHC quick facts](https://www.nmhc.org/research-insight/quick-facts-figures/quick-facts-resident-demographics/) | Undated (© 2026) | Read |
| W22 | Insight Risk Alert Response Credit: US$250k deductible, 5% credit, US$200k, then US$125k if the insured responds in time; up to 50% off; the MGA installs and oversees the IoT | [Insurance Innovation Reporter](https://iireporter.com/insight-risk-launches-alert-response-credit-for-builders-risk/) | 2025-04-08 | Read |
| W23 | Shepherd and Brickeye: water deductibles cut "50% or more"; Zurich US$2M vs US$1M | [ENR](https://www.enr.com/articles/63217-insurers-offer-discounts-for-using-site-monitoring-tech-to-reduce-risk) | 2026-06-25 | Carried (repo D118/E39); snippet today |
| W24 | Stand and Moen: device discount; under US$25 a month on a 36-month contract; an active device can waive a limited water endorsement | [Press release copy (Finviz)](https://finviz.com/news/366680/moen-and-stand-insurance-launch-program-to-help-homeowners-cut-water-damage-risk-and-insurance-costs) | 2026-07-08 | Read |
| W25 | Asurion LeakProtect: managed programme for carriers; three tiers; plumber install; 24/7 monitoring with human review of significant alerts; Phyn as partner | [Asurion](https://www.asurion.com/press-releases/asurion-expands-leak-protect/) | 2026-09-29 | Read |
| W26 | SmartRent claims customers cut water-damage losses 50%, saving US$133k per property; no sample given; dispatch is human | [SmartRent](https://smartrent.com/news/after-apartmentalize-five-shifts-that-are-already-happening/) | 2026-07-09 | Read |
| W27 | SmartRent: 941,977 units; Q3 2026 hardware revenue +61%; SaaS ARPU US$5.67 | [IoT validated evaluation](../../../../archive/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md) | 2026-03-04; 2026-11-04 | Carried |
| W28 | ProSentry: condo premium US$150k to US$850k, then −US$300k; "uninsurable" properties; 3,610 leaks with zero false alarms (vendor); US$13B a year of non-weather water losses (cited to ConsumerAffairs) | [Insurance Thought Leadership](https://www.insurancethoughtleadership.com/predict-prevent/leak-detection-revives-uninsurable-properties) | 2025-07-09 | Read (vendor author) |
| W29 | ProSentry sells sensors and charges US$1 per sensor per month; 4–5 per one-bedroom | [The Real Deal](https://therealdeal.com/national/2025/04/01/leak-detection-for-apartment-buildings-gains-steam) | 2025-04-01 | Snippet (403) |
| W30 | Fireavert: 5,251 leaks at 25 properties in a year, some of them false alarms; OxMaint: US$100–250 per unit for point sensors, US$500–2,000 per unit for flow plus shutoff | [Fireavert](https://fireavert.com/blogs/multi-family-properties/how-property-managers-stop-water-claims-building-damage); [OxMaint](https://oxmaint.com/blog/post/water-leak-detection-monitoring-property) | Undated | Snippet (vendor) |
| W31 | WINT: US$36M Series D; AI water intelligence; local autonomous valve closing | [PR Newswire](https://www.prnewswire.com/il/news-releases/wint-raises-36-million-in-series-d-funding-to-scale-ai-powered-water-intelligence-globally-302873443.html) | 2026-09-09 | Snippet |
| W32 | Kairos: multifamily leak detection; insurer collaboration with IOA (2021); seed rounds up to US$5.2M | [Dealroom](https://app.dealroom.co/companies/kairos_water); [IOA](https://www.ioausa.com/?p=16223) | Undated; 2021 | Snippet |
| W33 | US damage restoration US$7.2B in 2025; 62,582 businesses | [IBISWorld](https://www.ibisworld.com/united-states/industry/damage-restoration-services/6278/) | 2025 | Snippet |
| W34 | US disaster restoration US$17.91B in 2025; water 32.6% | [Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/united-states-disaster-restoration-services-market) | 2025 | Snippet |
| W35 | "Some plumbers have received as much as $1,000 for a referral"; ask whether your plumber gets a fee; use the insurer's preferred vendors | [Utah Insurance Department](https://insurance.utah.gov/?p=19599) | 2025-01-17 | Read |
| W36 | TPA and managed-repair referral fees 5–20% of invoice, most about 8% | [Tygart Media](https://tygartmedia.com/restoration-tpa-programs-compared/) | Undated (© 2026) | Read (vendor blog) |
| W37 | Plumbers paid US$700–1,300 cash per job lead; referral bidding wars | [Cleanfax](https://cleanfax.com/plumbers-for-sale/); [Cleanfax](https://cleanfax.com/?p=71134) | Undated | Snippet (anecdotal) |
| W38 | Average water restoration job about US$3,800 (2025) | [HomeAdvisor](https://homeadvisor.com/cost/disaster-recovery/repair-water-damage); [Angi](https://angi.com/articles/how-much-does-it-cost-repair-water-damage.htm) | 2025 | Snippet |
| W39 | ABI: escape of water about £1.8M a day (older figure); freezing escape-of-water claims average £21,234 (Confused.com 2021–2024 data) | [Insurance Times](https://www.insurancetimes.co.uk/insight/escape-of-water-claims-at-25m-a-day/1430915.article); [Confused.com](https://www.confused.com/press/releases/2025/cost-of-home-insurance-claims-increases-50-percent-in-3-years) | Various | Snippet |
| W40 | WTW: residential real-estate escape-of-water claims now average £5,000–10,000, against £2,000–3,000 five years earlier | [WTW](https://www.wtwco.com/en-gb/insights/2026/01/residential-real-estate-how-to-manage-growing-escape-of-water-risk) | 2026-01 | Snippet (429 on fetch) |
| W41 | Prestige: 41.4% of escape-of-water claims over £20k and 22.4% over £50k (unoccupied and holiday homes); escape-of-water claimants saw no premium reduction | [Insurance Business UK](https://www.insurancebusinessmag.com/uk/news/property-insurance/escapeofwater-claims-data-exposes-a-gap-brokers-need-to-address-579733.aspx) | 2026-06-22 | Read |
| W42 | Florida appeal: US$10k AC-discharge water endorsement plus US$10k mould endorsement; mould cover cannot raise the limit | [Insurance Journal](https://www.insurancejournal.com/news/southeast/2026/12/01/894000.htm) | 2026-12-01 | Read |
| W43 | Mould verdicts against landlords (Sacramento US$2.7M; Delaware US$1M) and Ballard (US$32M) date from 2001; insurers then tightened mould cover | [Insurance Journal](https://www.insurancejournal.com/news/west/2001/11/12/15599.htm); [NBC Los Angeles](https://www.nbclosangeles.com/news/business/money-report/insurers-deemed-mold-too-risky-decades-ago-that-coverage-gap-still-surprises-homeowners/3485305/) | 2001; undated | Snippet |
| W44 | Awaab's Law: damp and mould in force 27 Oct 2025; private-rented consultation to 18 Dec 2026, 4M to 9M homes; sensor alerts not "in themselves" awareness; HomeLINK 821,043 devices; Switchee 130+ providers; Salix–Switchee £130k | [Awaab's Law vetting](../../reports/2026-12-20-vet-awaabs-law-awareness-gate.md) (B01–B09, B41, B43) | 2025–2026 | Carried |
| W45 | Switchee "from just £99 per home" | [Switchee pricing](https://switchee.com/pricing/) | Undated | Snippet |
| W46 | Sewer backup endorsement sublimits usually US$5k / 10k / 25k; average claim US$5k–20k | [NerdWallet](https://www.nerdwallet.com/article/insurance/water-backup-coverage); [Policygenius](https://www.policygenius.com/homeowners-insurance/what-is-water-backup-coverage) | Undated | Snippet (consumer sites) |
| W47 | Rheem LeakGuard: factory shutoff caps a leak at about 20 oz; A.O. Smith Leak Shield included or available | [Rheem](https://www.rheem.com/water-heating/articles/smart-features-prevent-leak-damage-and-save-you-money/); [Lowe's listing](https://www.lowes.com/pd/A-O-Smith-Electric-Grid-Capable-Water-Heater/5014106415) | Undated | Snippet (vendor) |
| W48 | Parks Associates: 57% of insured internet households prefer their insurer to install leak devices; Farmers and Moen; American Home Shield installs Moen | [Parks Associates](https://www.parksassociates.com/blogs/home-systems-and-controls/smart-water-shut-off-the-insurance-play) | 2024-07-09 | Read |
| W49 | Utility Flume programmes: LADWP 25,000 installs at US$24 after discount; Portland US$25 refund | [LADWP](https://ladwp.com/residential-services/programs-and-rebates-residential/flume-smart-water-monitor?page=0); [Flume help](https://help.flumewater.com/en/articles/8686348-how-does-the-portland-water-bureau-rebate-work) | Undated | Snippet |
| W50 | HomeServe: about 1,350 municipal and utility partners; nearly 5M customers | [HomeServe partnerships](https://homeserve.com/sc/partnerships); [Business Wire](https://www.businesswire.com/news/home/20260402025330/en/) | 2026-04 | Snippet |
| W51 | FloodFlash: depth-sensor parametric flood cover; artificially triggering the sensor is fraud; Descartes runs sensor-based flood cover | [PropertyCasualty360](https://www.propertycasualty360.com/fcs/2023/03/27/floodflash-parametric-insurance-policy-analysis-making-a-claim-other-party-at-fault-cancellation-5-7/); [Descartes](https://descartesunderwriting.com/white-papers/parametric-flood-insurance-site-sensor-based-coverage-businesses) | 2023; undated | Snippet |
| W52 | LexisNexis 2026: non-weather water frequency −7.8% and severity +2.5% (2025); severity +63% since 2019 | [LexisNexis press release](https://risk.lexisnexis.com/about-us/press-room/press-release/20260722-home-trends-report) | 2026-07-22 | Snippet |
| W53 | AI maintenance triage and dispatch: AppFolio Realm-X, Lessen, Property Meld, EliseAI, Buildium | [AppFolio](https://www.appfolio.com/product-demos/realm-x-performers); [Property Meld](https://propertymeld.com/blog/how-ai-powered-triage-minimizes-late-night-maintenance-stress/); [EliseAI](https://eliseai.com/blog/property-maintenance-software-the-9-best-features-in-2026) | 2026 | Snippet (vendor) |
| W54 | NFP: water is the leading cause of loss in multi-unit buildings; one failure, dozens of parallel claims | [Insurance Business Canada](https://www.insurancebusinessmag.com/ca/news/property-insurance/water-damage-overtakes-fire-as-leading-peril-in-multiunit-buildings-589384.aspx) | 2026-09-11 | Read |
| W55 | Escape-of-water evidence box: cause, evidence-complete, severity and mitigation verdicts; valves stay on rules; idea 1 narrowed to builders' risk and commercial property | [Kev deep dive](../../reports/2026-12-19-kev-edge-decision-models.md); [decision-model opportunities A1](../../reports/2026-12-19-decision-model-opportunities.md) | 2026-12-19 | Carried |
| W56 | Water-utility leak alerts pre-screen killed: thresholds work; follow-through is the problem; head-end lock-in | [Round 1, thresholds at volume #12](../2026-12-20-decision-hunt-notes/round-1-thresholds-at-volume.md) | 2026-12-20 | Carried |
| W57 | Water-heater claim about US$4,400 on average; about 69% of failures are tank leaks or bursts (IBHS via secondary sources) | [Brotherhood Mutual](https://www.brotherhoodmutual.com/resources/safety-library/risk-management-articles/buildings-and-property/building-maintenance/maintain-water-heater-to-prevent-problems/); [Leavitt](https://news.leavitt.com/personal-insurance/protecting-home-water-damage/) | Undated | Snippet (secondary) |
| W58 | 14-day exclusion: some courts found coverage for the first 13 days; Landrum v. Allstate (11th Cir.) for the insurer, with no evidence separating early from later damage | [Property Insurance Coverage Law](https://www.propertyinsurancecoveragelaw.com/blog/are-there-thirteen-days-of-coverage-under-a-weeks-months-or-years-seepage-exclusion/) | Undated | Snippet |
| W59 | Warranty supplier-responsibility verdict: the manufacturer holds the money and the final word; no contract slot for a per-claim verdict | [Warranty verdict vetting](../../reports/2026-12-20-vet-warranty-responsibility-verdict.md) | 2026-12-20 | Carried |
| W60 | Yardi: verified leak detection may qualify for individual-risk premium modifications; savings "up to 25%" over time | [Yardi white paper](https://www.yardi.com/resources/leak-detection-white-paper/pdf/) | Undated | Snippet (vendor) |
