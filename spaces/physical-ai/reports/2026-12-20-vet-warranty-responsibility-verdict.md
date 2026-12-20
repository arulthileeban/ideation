# The warranty supplier-responsibility verdict does not survive: the contract sets the supplier's share from sampled lab results, the supplier already classifies its own parts, and the OEM holds the money and the final word

- **Space:** Physical AI (scope fit assessed in section 9; it does not fit)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: do not add (opinion).** The money and the friction are real. But no contract has a slot for a per-claim verdict, and the party that would have to accept one already holds the money and the final word [J13, J14, J18].
- **Ordinary warranty recovery is a formula, not a per-claim judgement.**
  - Claims reach a supplier by rule: causal part, labour code or part family. GM's 2010 50/50 programme charged suppliers regardless of root cause and had no dispute mechanism [J15].
  - The supplier's share is a factor from sampled physical analysis. Stellantis caps it at 50% and weights a no-trouble-found (NTF) part at 0.25 [J13, J14].
  - The 2025 industry data standard (Catena-X) has the supplier check each billed claim mainly against the agreed factor, and its billing record carries no narrative [J47].
- **The hunter's "self-scored" premise is reversed.** At Stellantis and Mercedes-Benz U.S., the supplier's own lab classifies each sampled part. The OEM audits it and can overrule it. Mercedes withholds 50% a month by default and 100% if the supplier misses its analysis targets [J13, J14].
- **The incumbent gap is narrower than reported.**
  - Tavant codes claims from technician comments and flags supplier-responsible ones [J32].
  - Axion markets fault attribution for chargebacks and lists DENSO, a Tier 1 supplier, as a customer [J34, J35].
  - PrimaSolv sells Tier 1s evidence for disputed chargebacks [J40].
  - Nobody sells a shared, pinned verdict. That gap is real, but it has no buyer with power to adopt it.
- **Per-buyer money is small, and the idea is outside D-003.** US-based suppliers paid US$2.18B in warranty claims in 2025; Aptiv paid US$62M and BorgWarner US$86M [J05, J06]. The product is a text classifier with no sensing, so pursuing it needs a scope decision [J55].

## Question

Is there a buyer and a gap for a cheap, typed, pinned per-claim model that the OEM and supplier both run to decide who is responsible for each warranty repair? The proposal is that this verdict replaces today's sampled technical factors and negotiation.

- The verdict categories proposed: supplier design, supplier manufacturing, NTF, OEM system or integration, dealer misdiagnosis, customer misuse, or abstain (send the part to the lab).
- The idea is item 2 in the [round 3 hunter notes](../sources/2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md) [J56].
- Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-warranty-responsibility-verdict-notes/notes.md).
- Model accuracy is out of scope by instruction. No buyers were interviewed, no vendor demo was taken and no model was run.

## Findings

### 1. Money: large at the carmaker, small per supplier

**Carmaker warranty cost**

| Measure | Figure | Source |
|---|---|---|
| Worldwide passenger-car OEM claims paid, 2024 | US$57.9B (+18%); accruals US$72.5B; reserves US$154.2B | J02 |
| Ford, 2025 | US$5.73B claims; US$6.71B accruals | J01 |
| GM, 2025 | US$5.32B claims; US$5.07B accruals | J01 |
| Volkswagen, 2025 | €12.59B claims; €14.90B accruals | J03 |
| Stellantis, 2025 | €6.26B claims; €11.65B accruals (+84%, including €4.56B change of estimate) | J03 |
| All US-based manufacturers, all industries, 2025 | US$30.37B claims, of which vehicles US$20.81B (69%) | J04 |

**What suppliers pay**

| Measure | Figure | Source |
|---|---|---|
| US-based auto parts makers, 2025 | US$2.18B claims. 55 of 136 tracked companies report warranty | J05 |
| Of which Cummins | US$730M (an engine maker that also warrants to end users) | J05 |
| Large Tier 1s, 2025 claims paid | BorgWarner US$86M; Dana US$68M; Aptiv US$62M; Allison US$38M; Visteon US$30M | J05, J06 |
| Supplier share of US automotive claims | About 14% over the long run; 12% at the start of 2023; peaks of 17% | J08, J09 |
| Share of recoverable cost actually recovered, 2011–2012 | About 50–51% in autos, against 73–76% in electronics | J07 |
| Typical recovery as a share of warranty cost | 16–18%, with many OEMs below (vendor white paper; snippet) | J11 |
| Ford, 2020 | Bad supplier parts about one-third of Ford's warranty cost; Ford began charging suppliers half the cost upfront | J12 |

- **Estimate (mine):** supplier-borne automotive warranty is about **US$7–10B a year worldwide**. This applies the 12–17% US share to the US$57.9B global total, so it mixes scopes [J02, J08, J09, J58].
- **The contested slice is not measured anywhere I found.** Two anchors only:
  - Mercedes-Benz U.S. tolerates up to 20% of a supplier's part classifications being overruled before penalising it [J14].
  - MEMA's worked example shows a factor moving from a 60% default to a 25% calculated rate [J22].
- **Trend, 2024–2026.**
  - I found **no warranty-specific change** to GM, Ford or Stellantis supplier terms in 2024–2026. The 2025 changes reported were Ford removing suppliers' annual opt-out right and Stellantis tightening enforceability [J31].
  - Litigation is rising, but at campaign and recall level. Warner Norcross counted six OEM suits against suppliers in Michigan courts in six months to December 2025, including FCA v. Plastic Omnium over customer satisfaction campaign costs [J29, J30].
  - Foley says ordinary warranty costs are small beside recall costs, which can reach nine figures [J17].

### 2. How supplier recovery is decided today

**Step 1: which claims reach a supplier. This is a rule.**

- GM's 2010 50/50 programme: a cost is the supplier's if its part was replaced, the dealer identified it, or the repair used a labour code linked to it. This applied regardless of root cause, with no dispute mechanism [J15].
- Mercedes-Benz U.S.: claims are grouped into part families that only the OEM's quality centre can assign. Claims for unassigned parts are withheld at 100% [J14].
- Stellantis: claims are grouped by contractual "Parameters" into groups of supplies sharing one factor [J13].
- Ford: its 2021 terms name a Global Warranty Chargeback programme and Error State Free Warranty Recovery (snippet); the mechanics were not readable [J27].
- Pega's case study: a commercial vehicle and engine maker found 150,000 claims with missing supplier codes. The per-claim problem was mapping, not judgement [J38].

**Step 2: the supplier's share. This is a contract formula applied to a sampled lab result.**

| | Stellantis Global Warranty Terms (December 2021) [J13] | Mercedes-Benz U.S. Buyer Warranty Process (April 2025) [J14] |
|---|---|---|
| Who classifies each sampled part | The supplier, under the agreed investigation procedure | The supplier, under the VDA field failure analysis and Mercedes's own standard |
| Categories | Non-conforming; NTF; consequential damage | Accepted (supplier fault); NTF; customer at fault (plant, dealer or end customer) |
| How categories become money | Weights 0.5, 0.25 and 0.25 give the technical factor; the supplier pays at most 50% of claimable costs | Annual acceptance rate per part family; NTF and customer-at-fault parts count at 50% unless an NTF project clears them, or 100% if the trigger was reached and no project was run |
| Default before analysis | 50% initial factor | 50% monthly withholding of worldwide warranty cost; 100% if the supplier misses its analysis targets |
| Sample | Representative sample defined in the parameters | US reference market; other markets only with OEM approval and at the supplier's cost |
| OEM review | Buyer has 30 days to reclassify parts as disputed | OEM may overrule any classification; unless the supplier objects within 14 days, the OEM's call becomes final and binding |
| Invoice disputes | Must not reopen the factor | Annual true-up; 14 days to object |

- **Other models.** The July 2026 MAPconnected benchmark (Ford, GM, Stellantis, VW, Cummins, Kia) found three: a default rate then a technical factor; fixed share rates; and delayed recovery until analysis is done [J20].
- **Ordinary warranty is often charged regardless of fault.** Foley (2022, 2023), Stout (2012) and Plante Moran (2014) all describe flat or formula splits, often 50/50, that need no proof of defect. NTF claims are chargeable unless the contract excludes them [J16–J19].
- **Joint standards already govern the lab work.** The VDA field failure analysis (2009, audit standard 2011, revised 2018) sets jointly specified tests and NTF triggers, and is used in contracts. AIAG's CQI-14 was written with the supplier association OESA [J24, J25].

### 3. Rule or judgement?

- **Claim to supplier: a rule.** It runs on causal part, labour code and part family [J13–J15, J37].
- **Share: a contractual formula** applied to physical lab outcomes on a sample [J13, J14].
- **Per-claim check: a rule.** The Catena-X claim verification model released in July 2025 has the supplier compare the billed factor with the agreed factor, run other plausibility checks, then mark the claim approved or disputed with a reason [J47].
- **Where judgement remains (opinion).** Three questions are genuine judgements:
  - Was the failure caused by an adjacent part or system? Secondary damage drives the largest disputes [J20].
  - Is an NTF part really fine, or did the bench test miss the vehicle condition? NTF is common: in a small 2006 survey, about a third of supplier respondents put their no-fault-found rate above 50% [J28].
  - Did the dealer misdiagnose?

  The contracts settle all three with physical tests and NTF projects, not by reading the repair narrative [J13, J14, J24]. Narratives help: AIAG and MEMA both say mining repair text is cheaper than physical analysis for NTF clusters [J22, J26]. But under these contracts a narrative-based verdict is an input to the lab and to NTF projects. It does not decide the bill.
- **The proposed categories do not match the contracts.** Stellantis has three categories with fixed weights. Mercedes has three. Neither prices dealer misdiagnosis or customer misuse separately from "consequential damage" or "customer at fault" [J13, J14].

### 4. Who decides, and would an OEM accept a shared verdict?

- **Who decides now.**
  - The supplier's lab classifies each sampled part.
  - The OEM's quality centre audits and overrules.
  - The OEM holds the money through withholding or set-off, and has the final word [J13, J14, J18].
- **This is the "payer already won" pattern from earlier vettings (opinion).** The OEM collects first and adjudicates appeals. Stellantis's terms bar invoice disputes from reopening the agreed factor [J13]. Stout says carmakers keep the right to finally determine the amount, and that suing a customer is an extraordinary step for a supplier [J18].
- **Precedents for jointly agreed process exist; none for a jointly run model.**
  - The VDA field failure analysis is a joint standard for lab work [J24].
  - Mercedes recognises pre-agreed acceptance-rate deals ("GALA agreements") that override its default rates [J14].
  - Catena-X standardises OEM-to-supplier exchange of claims, diagnostics and warranty billing, but says analysis methods and algorithms are not standardised [J46–J48].
  - CLEPA asks that no cost-sharing be agreed before a joint NTF exercise [J23].
- **Signals against OEM adoption.**
  - Ford's 2020 policy called for being punitive with suppliers that ship faulty parts [J12].
  - A supplier attorney said OEMs treat recovery as a revenue source [J12].
  - CLEPA, for suppliers, opposes third parties in the warranty process that are paid on recovery. A neutral therefore could not take a contingency fee [J23].
- **Signal for.** Ford's quality chief said in 2022 that the company wasted effort deciding whom to blame [J54].

### 5. Incumbents

| Vendor | Side | What it claims | Source |
|---|---|---|---|
| Tavant Warranty.AI and Supplier Recovery | OEM | AI flags every claim tied to a supplier-responsible failure and routes it for chargeback. Predicts symptom, remedy and QA codes from technician comments. Supplier portal. Named customers: Daimler Truck North America, Kubota, GAF, Cincinnati Inc. | J32, J33 |
| Axion (formerly Axion Ray) | Both | Traceable fault attribution; an auditable record of supplier failures for chargebacks and disputes. Logos include DENSO and Cummins. US$37M Series B (December 2025) | J34, J35, J57 |
| PrimaSolv | Supplier | Field data and DTC/freeze-frame decoding as evidence to defend disputed chargebacks; AI across the OEMs a supplier serves | J40 |
| Bosch Software Technologies | OEM | Links warranty claims to diagnostic data; cuts NTF claims; claims 7–10% savings. Bosch is itself a top Tier 1 | J39 |
| Pega Warranty | OEM | Supplier claim with a dispute stage; if the supplier denies liability, the cost can be charged back to the dealer | J38 |
| Syncron (Mize), SAP, PTC, WarrantyHub | OEM | Contract-driven, rule-based supplier recovery claims (snippets) | J36, J37, J42 |
| Deloitte, Wipro, LTIMindtree, Tech Mahindra | OEM (services) | Warranty analytics including supplier chargeback management | J11, J41, J42 |
| iFactory | Supplier (implied) | Monitors NTF rates against agreed thresholds; marketing-heavy, no named customers | J43 |
| J.D. Power Repair Analytics | Both | Industry repair records sold to OEM quality teams and Tier 1s (snippet) | J44 |
| GM, in house | OEM | Internal tool that classifies warranty claim verbatims (snippet) | J49 |

- **Nobody sells a shared, pinned, per-claim verdict run by both sides.** That is consistent with the hunter, after about 20 vendor searches. It is not proof of absence.
- **The OEM side is moving first.** OEM warranty leaders named automated supplier recovery as an AI opportunity in July 2026. McKinsey found 18% already use AI or machine learning in production for quality prediction (snippet) [J21, J53].
- **The hunter's "OEM-side only" claim is wrong.** Axion counts a Tier 1 among its customers, PrimaSolv targets Tier 1s, and Bosch is a supplier selling OEM-side warranty analytics [J35, J39, J40].
- **Tavant's named customers are truck, agricultural, machine-tool and building-products makers, not the big carmakers.** Mercedes and Stellantis run their own recovery systems (SRS and QEC-Tool; SAWRP on eSupplierConnect) [J14, J32, J51].
- **Nothing found** for After Inc., Sight Machine, Elementary or Instrumental in this workflow (one search each).

### 6. Data access: narratives exist in a standard, but not in the billing record

- **Mercedes-Benz U.S.** gives suppliers claim and cost data through its recovery system and QEC-Tool, and says they are not entitled to more [J14].
- **Stellantis** lets suppliers export the claims behind a debit to Excel. The fields were not confirmed (snippet) [J51].
- **Ford's claim data holds technician comments, but some claims lack them.** That comes from an NHTSA filing (snippet). Supplier visibility is unknown [J50].
- **Catena-X has two relevant models.**
  - `FleetClaim` 3.0.0 (July 2025) carries customer comment, technician comment, damage code, diagnostic sessions, mileage and a "causal part" flag. It is used for joint quality tasks [J48].
  - `WarrantyClaimRequest` 1.0.0 (July 2025) carries only billing and labour fields: no VIN, mileage, narrative or DTC. The standard states its purpose as serving suppliers who get no quality data from their customers [J47].
- **Narratives are hand-entered and uneven.** Predii, which mines repair orders, says complaint, cause and correction notes are hard to mine (snippet) [J45].
- **The supplier associations treat narrative access as unfinished business.** MEMA's best-practice list asks for mandatory verbatims, DTCs, downloadable data rather than PDFs, and direct Tier 2 access, because Tier 1s sometimes filter data. The list was written by suppliers in 2019 [J22]. CLEPA asks for verbatims behind defect codes and for DTC access [J23].
- **Inputs are therefore partly reachable (opinion).** Narratives flow in quality data where an OEM shares it. The billed claim the supplier pays on often arrives without them.

### 7. Buyer count and market size (estimates)

- **Buyer.** A Tier 1 supplier's warranty or field quality manager, with finance. MEMA's Warranty Management Council and CLEPA's warranty expert group are where they gather [J22, J23]. No budget figure was found.
- **Count.**
  - 55 US-based suppliers report warranty expense [J05].
  - CLEPA has more than 120 global suppliers among 3,000 member companies [J23].
  - **Estimate (mine):** 150–300 suppliers worldwide pay at least US$10M a year in OEM warranty charges [J58].
- **Value per buyer.** A large US Tier 1 pays US$30–90M a year in all warranty claims [J05, J06]. If a tool moved 5% of that, the saving is US$1.5–4.5M (estimate).
- **Ceiling.**
  - **Supplier-side tool (estimate):** 150–300 buyers × US$100–300K a year = **US$15–90M**. A realistic share is far lower [J58].
  - **The hunter's US$50–200M** assumes per-claim fees on 50–100M claims a year, which needs OEMs to adopt and pay. Nothing found suggests they would.
- **Against the US$25M floor (opinion).** The supplier-only version straddles it at best. The shared version clears it only if OEMs adopt.

### 8. Generalisation beyond cars

- **Appliances and HVAC are small.** US-based makers paid US$1.18B in warranty claims in 2025. Truck and bus makers paid US$3.94B [J04].
- **Electronics already recovers well.** It recovered about three-quarters of what it could in 2011–2012 [J07].
- **The tools already reach other industries.**
  - Axion lists HVAC, outdoor power, aerospace and medical customers [J35].
  - Tavant lists Kubota and Daimler Truck [J32].
- **No non-auto supplier warranty terms were found.** Caterpillar, Deere and Whirlpool terms were searched and not found. There is no equivalent of the VDA standard outside cars, so the allocation method there is unknown.
- **Solar was not researched.** Module warranty disputes are owner-against-manufacturer, a different relationship (opinion).

### 9. Scope fit

- D-003 widens Physical AI to gadgets and retrofits that perceive and interpret the physical world [J55].
- This idea reads text, codes and stored diagnostic snapshots after a repair. It senses nothing and is not a gadget. The hunter already marked it borderline [J56].
- **It does not fit either active space.** Pursuing it would need a scope entry in [DECISIONS.md](../../../DECISIONS.md), and that call is the user's. I am not proposing one.

### 10. Scorecard

Per [FRAMEWORK.md](../../../FRAMEWORK.md): `U` is unknown; scores are not summed.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | **3.** Recurring: monthly withholding, annual true-ups, overrules and NTF projects. Suppliers call recovery tense, and litigation is rising. But ordinary warranty is small per supplier and small beside recalls, and the contested slice is unmeasured | J05, J13, J14, J17, J20, J22, J29 | Medium: two primary contract documents and trade bodies; no supplier account of cost |
| Buyer and budget | **2.** Supplier warranty managers are identifiable, but no budget was found. The party that must adopt a shared verdict, the OEM, holds the money and the final word. CLEPA opposes recovery-paid third parties | J14, J18, J22, J23 | Low: no buyer contact; budget unknown |
| Product advantage | **2.** A shared, pinned verdict is new, but it has no contractual slot: shares come from sampled lab results and the per-claim check is billed against agreed factor. The supplier-side fallback faces Axion, PrimaSolv, Tavant and in-house teams | J13, J14, J15, J32–J40, J47 | Medium: contracts read directly; vendor claims not seen working |
| Acquisition and distribution | **2.** Buyers are concentrated and meet in MEMA and CLEPA councils. A shared verdict would need OEM adoption through VDA, AIAG or Catena-X, which standardise data and process, not algorithms | J22–J25, J46 | Low: inferred from structure; no channel tested |
| Economics | **U.** No price, cost or willingness-to-pay evidence | — | — |
| Feasibility and delivery | **2.** Narratives exist in OEM data and in the Catena-X quality model, but not in the billing record suppliers pay on. Access is set per OEM, and Mercedes caps it. The contracts require physical analysis to change the share | J14, J22, J47, J48, J50 | Low to medium: only two OEMs' terms read; no supplier export seen |
| Repeat demand and expansion | **U.** The monthly and annual cadence suggests recurring use, but there is no product-use evidence. Non-auto expansion is small or unknown | J04, J14 | — |
| Founder advantage | **U** | — | — |

### 11. Critical risk

**The contract, not the claim evidence, sets the supplier's bill, and the OEM holds both the money and the final word.**

- Shares come from part-family factors set by sampled lab analysis, with OEM overrule and set-off [J13, J14].
- A per-claim verdict changes nothing unless OEMs rewrite warranty terms that now favour them. Nothing found suggests any OEM wants to [J12, J18].

### 12. Next test

- **Step 1, desk, about one week.**
  - Obtain MEMA's comparative analysis of 11 North American OEM warranty programmes (members only) and any GM, Ford, Toyota or VW supplier warranty manual [J52].
  - Answer two questions for each OEM. Can a supplier contest an unreturned claim individually, with evidence other than a physical part? Does the supplier's claim export include technician verbatims and DTCs?
- **Step 2, ten calls** with Tier 1 warranty managers from the MEMA and CLEPA councils, and **two calls** with OEM supplier-recovery leads.
- **Pass, all of:**
  - At least two OEMs (from the terms, or cited by four or more of the ten suppliers) allow per-claim reclassification of unreturned claims.
  - At least six of the ten suppliers get verbatims in their claim exports.
  - At least three suppliers offer a de-identified month of claims.
  - At least one OEM recovery lead would pilot a shared classification on one part family.
- **Kill, any of:**
  - Every OEM reviewed fixes the share by part-family factor or acceptance rate with no per-claim route.
  - Five or more suppliers lack verbatims in their exports.
  - Both OEM leads reject a shared model.
  - Four or more suppliers already use Axion or in-house text analytics for this.

### 13. Recommendation (opinion)

- **Do not add.** The idea repeats three earlier failure patterns:
  - **The decision is really a rule.** Claims reach a supplier by labour code or part family, and the share is a contract formula.
  - **The payer already won.** The OEM withholds, sets off and has the final word.
  - **Incumbents hold the data.** Axion and Tavant already attribute fault for chargebacks.
- **Reshape for reference only; not recommended for the list unless step 1 passes.** The narrowest version left standing would be a **true-up evidence service for Tier 1 suppliers**:
  - Read the supplier's own claim exports for one OEM.
  - Flag claims mis-assigned to its part families.
  - Detect complaint clusters that should trigger an NTF or customer-at-fault project. Mercedes's trigger is 10 parts in one complaint cluster in six months.
  - Pick which parts to request from outside the reference market.
  - Assemble the annual true-up objection.

  That is supplier-side analytics, competing with Axion, PrimaSolv and in-house teams. Its ceiling is likely under US$25M (estimate).
- **Either form needs a scope decision first** (section 9).

### 14. Check of the hunter's claims

| Claim | Result | Basis |
|---|---|---|
| GM paid US$5.32B and Ford US$5.73B in claims in 2025 | **Confirmed** | J01 |
| US-based manufacturers paid US$30.37B in 2025 | **Confirmed, with a correction.** That is all industries; vehicles are US$20.81B and auto suppliers US$2.18B | J04, J05 |
| Average OEM supplier-recovery gap of about US$2.5B a year | **Corrected.** Warranty Week's 2003–2018 average, measured against suppliers' share of sales. The author calls that benchmark unrealistic; it is not a measured unrecovered amount | J10 |
| Technical factors come from a random sample chosen jointly | **Confirmed as a supplier best practice.** In Stellantis's and Mercedes's terms, the supplier analyses and classifies the sample and the OEM can overrule | J13, J14, J22 |
| The OEM's vendor (e.g. Tavant) flags supplier-responsible claims | **Half right.** Tavant markets it, but its named customers are truck, agricultural, machine-tool and building-products makers. Large carmakers run in-house recovery systems; the per-part call is the supplier's lab, reviewed by the OEM | J13, J14, J32 |
| MEMA calls recovery negotiations tense; legal action in rare cases | **Confirmed.** Six OEM suits against suppliers in six months to December 2025, mostly over campaigns | J22, J29 |
| MEMA treats verbatims as mandatory in shared data | **Corrected.** A 2019 best-practice wish list written by suppliers, which says it is not a standard. It signals that verbatims are not reliably shared | J22 |
| The data is already shared through supplier portals | **Partly.** Billing data is; narratives are uncertain per OEM. Catena-X's 2025 billing model has no narrative field | J14, J47, J48, J51 |
| The incumbents are OEM-side only; no supplier-side tool | **Corrected.** Axion lists DENSO; PrimaSolv targets Tier 1 disputes; Bosch sells OEM-side warranty analytics | J35, J39, J40 |
| No neutral or shared verdict exists | **Confirmed** after about 20 vendor searches; not proof of absence | Section 5 |
| Doubt: the OEM keeps final say | **Confirmed and sharper.** Mercedes's 2025 process makes the OEM's call final and binding after 14 days. Stellantis bars invoice disputes from reopening the factor | J13, J14, J18 |
| Market of US$50–200M a year at US$0.50–2 per claim | **Unsupported.** It needs OEM adoption; the supplier-only ceiling is US$15–90M before share (estimates) | J58 |
| A contract clause could name a pinned classifier as first-instance decider | **Unverified and unlikely (opinion).** Current clauses name physical analysis under the VDA standard as the basis | J13, J14, J24 |

## Evidence

All sources checked 2026-12-20. "Snippet" means the page was not opened and the claim rests on a search-result summary. "PDF converted" means the file was downloaded and converted to text locally before reading.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| J01. 2025: Ford US$5.73B claims and US$6.71B accruals; GM US$5.32B and US$5.07B | [Warranty Week](https://www.warrantyweek.com/archive/ww20260312.html) | 2026-03-12 / 2026-12-20 | Secondary analysis of filings; read |
| J02. Worldwide passenger-car OEM claims US$57.9B in 2024; accruals US$72.5B; reserves US$154.2B; per-maker figures | [Warranty Week](https://www.warrantyweek.com/archive/ww20251030.html) | 2025-10-30 / 2026-12-20 | Secondary; read. Includes recall costs where makers report them together |
| J03. Europe 2025: VW €12.59B claims; Stellantis €6.26B claims, €11.65B accruals (+84%) | [Warranty Week](https://www.warrantyweek.com/archive/ww20260702.html) | 2026-07-02 / 2026-12-20 | Secondary; read |
| J04. US-based manufacturers, all industries, 2025: US$30.37B claims; vehicles US$20.81B; cars and cycles US$13.35B; truck and bus US$3.94B; appliances and HVAC US$1.18B | [Warranty Week](https://warrantyweek.com/archive/ww20260416.html) | 2026-04-16 / 2026-12-20 | Secondary; read |
| J05. US-based auto parts makers 2025: US$2.18B claims; 55 of 136 report; Cummins US$730M; BorgWarner US$86M; Dana US$68M; Aptiv US$62M; Allison US$38M; Visteon US$30M | [Warranty Week](https://www.warrantyweek.com/archive/ww20260604.html) | 2026-06-04 / 2026-12-20 | Secondary; read. US-listed companies only |
| J06. Warranty payments: BorgWarner US$86M (2025), US$71M (2024); Aptiv US$62M (2025), US$57M (2024) | [SEC XBRL, BorgWarner](https://data.sec.gov/api/xbrl/companyconcept/CIK0000908255/us-gaap/ProductWarrantyAccrualPayments.json); [SEC XBRL, Aptiv](https://data.sec.gov/api/xbrl/companyconcept/CIK0001521332/us-gaap/ProductWarrantyAccrualPayments.json) | FY2025 10-Ks filed 2026-02 / 2026-12-20 | Primary filing data; read. Covers all warranty, not only OEM chargebacks |
| J07. OEMs recovered about 50–51% of recoverable cost from suppliers in 2011–2012; electronics 73–76% | [Warranty Week](https://www.warrantyweek.com/archive/ww20130411.html) | 2013-04-11 / 2026-12-20 | Secondary; read. Old; "recoverable" is the author's construct |
| J08. Suppliers about 14% of automotive claims long-term; supplier claims US$1.762B in 2016 | [Warranty Week](https://www.warrantyweek.com/archive/ww20170622.html) | 2017-06-22 / 2026-12-20 | Secondary; read. Old |
| J09. Supplier share of claims 12% at start of 2023, peaks 17%; suppliers dispute via NTF findings | [Warranty Week](https://www.warrantyweek.com/archive/ww20231214.html) | 2023-12-14 / 2026-12-20 | Secondary; read |
| J10. "Recovery gap" averaged US$2.5B in 2003–2018 against a 37% sales-share benchmark the author calls unrealistic | [Warranty Week](https://www.warrantyweek.com/archive/ww20190418.html) | 2019-04-18 / 2026-12-20 | Secondary; read. A benchmark gap, not measured leakage |
| J11. Typical supplier recovery 16–18% of warranty cost; many OEMs below | [Tech Mahindra white paper](https://files.techmahindra.com/static/img/pdf/ai-powered-warranty-management.pdf) | Undated / 2026-12-20 | Snippet; vendor claim |
| J12. Ford charges suppliers half of a warranty problem upfront; supplier parts about one-third of Ford warranty cost; CEO wants to be punitive; a supplier attorney says recovery is treated as revenue | [Reuters via Investing.com](https://investing.com/news/stock-market-news/fords-new-ceo-tackles-warranty-costs-in-bid-to-boost-profit-2354802) | 2020-11-24 / 2026-12-20 | News; read. Current Ford terms not read |
| J13. Stellantis: supplier analyses sample; weights 0.5/0.25/0.25; cap 50%; initial factor 50%; buyer may reclassify within 30 days; invoice disputes cannot reopen the factor; 50% advance on campaigns | [Stellantis Global Warranty Terms](https://fcagroup.esupplierconnect.com/irj/go/km/docs/SC_Suppliers/Anonymous%20Site/GLOBAL_Reference_docs/Global_Warranty_Terms_effective_1_1_2022.pdf) | December 2021, effective 2022-01-01 / 2026-12-20 | Primary contract terms; PDF converted. Regional implementation procedures not seen |
| J14. Mercedes-Benz U.S. International: supplier classifies Accepted/NTF/customer at fault; OEM may overrule, final and binding after 14 days; 50% default withholding, 100% if out of compliance; overrules under 20% a compliance target; US reference market; NTF trigger 10 parts per cluster in six months; no data beyond SRS and QEC-Tool | [Buyer Warranty Process rev. 3.0](https://docmaster.supplier.mercedes-benz.com/DMPublic/de/doc/ALD00002494.2025-04.EN.pdf) | 2025-04-03 / 2026-12-20 | Primary; PDF converted. One plant entity; global Mercedes terms not read |
| J15. GM 50/50: cost linked to supplier by part replacement, dealer identification or labour code, regardless of root cause; no dispute mechanism | [Foley & Lardner](https://www.foley.com/?p=57062) | 2010-06-14 / 2026-12-20 | Law-firm summary; read. Old; current GM terms not found |
| J16. Ordinary warranty: flat split or sample-based share applied to all failures; no proof of defect; NTF claims chargeable unless excluded | [Foley & Lardner via Legal500](https://www.legal500.com/intelligence/united-states/corporate-commercial-law/oems-expanding-suppliers-responsibility-for-ordinary-warranty-claims) | 2022-03-22 / 2026-12-20 | Law-firm commentary; read. No OEM named |
| J17. Ordinary warranty charged by formula regardless of fault; small beside recalls, which can reach nine figures; disputes rising since 2022 | [Foley & Lardner](https://foley.com/?p=46098) | 2023-02-22 / 2026-12-20 | Law-firm commentary; read |
| J18. Allocation programmes impose fixed percentages regardless of causation; carmaker keeps the final say on the amount; suing a customer is extraordinary | [Stout](https://www.stout.com/en/insights/article/warranty-cost-sharing-framework-resolving-disputes) | 2012-03-01 / 2026-12-20 | Advisory article; read. Old |
| J19. Many OEMs simplify cost sharing to 50/50 even when responsibility is unclear | [Plante Moran](https://www.plantemoran.com/explore-our-thinking/insight/2014/06/warranty-claims-a-hidden-financial-risk-for-auto-suppliers) | 2014-04-02 / 2026-12-20 | Advisory article; read. Old |
| J20. Benchmark with Ford, GM, Stellantis, VW, Cummins, Kia: default-rate then factor, fixed share rates, delayed recovery; biggest disputes over secondary damage; suppliers challenge test methods | [MAPconnected via MOTOR](https://www.motor.com/2026/07/supplier-recovery-models-industry-benchmark/) | 2026-07-07 / 2026-12-20 | Peer-group summary; read. No figures |
| J21. OEM warranty leaders see AI for adjudication and supplier recovery; complex decisions still need experts | [MAPconnected via MOTOR](https://www.motor.com/2026/07/warranty-decisions-manuals-to-ai/) | 2026-07-06 / 2026-12-20 | Peer-group summary; read |
| J22. Supplier best practices: verbatims mandatory, DTCs, downloadable data, Tier 2 access; factor from a jointly chosen random sample; example 60% default to 25%; recovery can be tense and end in court; data analysis cheaper than physical for NTF | [MEMA OE Suppliers](https://www.mema.org/system/files/2023%20Automotive%20Warranty%20Best%20Practices%20Final%20Document.pdf) | Content 2019-12, rebranded 2023 / 2026-12-20 | Trade body wish list by supplier members; PDF converted. Not an OEM commitment |
| J23. Avoid recovery-paid third parties; verbatims and DTC access needed; joint dealer access unusual; debits subject to agreement; no cost-sharing before a joint NTF exercise; 3,000 members, 120+ global suppliers | [CLEPA warranty papers](https://clepa.eu/wp-content/uploads/2025/04/Warrenty-Guidelines_all-documents.pdf) | Uploaded 2025-04 / 2026-12-20 | Trade body position; PDF converted. Non-binding |
| J24. VDA field failure analysis: jointly specified tests, NTF triggers, used in contracts; OEM data should include dealer diagnostic protocols and comments; return sample 0–100% by reference market; a failed test does not assign responsibility | [ZVEI training deck](https://www.zvei.org/fileadmin/user_upload/Themen/Mobilitaet/Schadteilanalyse/ZVEI-Field-Failure-Analysis-Process-Steps-for-Training-V6.pdf); [ZVEI guideline](https://www.zvei.org/fileadmin/user_upload/Presse_und_Medien/Publikationen/2015/september/Field_Failure_Analysis_in_the_Electronics_Supply_Chain/2015-09_Field-Failure-Analysis-in-the-Electronics-Supply-Chain_engl.pdf) | 2016-07-01; 2015-09 / 2026-12-20 | Industry guidance; PDFs converted. The 2018 VDA revision is paywalled and was not read |
| J25. AIAG CQI-14 warranty guideline developed with OESA; 4th edition; NTF decision tree | [AIAG blog](https://blog.aiag.org/cqi-14-automotive-warranty-management-a-guideline-for-industry-best-practices-4th-edition-now-available); [MEMA page](https://mema.org/research-and-insights/mema-insights/cqi-14-automotive-warranty-management-guidelines) | Undated / 2026-12-20 | Snippet; guideline itself paywalled |
| J26. Mining technician narratives traced an NTF cluster (blown fuses) to windshield leaks | [AIAG blog](https://blog.aiag.org/addressing-no-trouble-found-via-data-analysis) | 2016-08-17 / 2026-12-20 | Practitioner blog; read |
| J27. Ford's 2021 terms name Global Warranty Chargeback, Error State Free Warranty Recovery and Warranty Program Agreements | [Butzel Long analysis](https://www.butzel.com/assets/htmldocuments/uploads/Automotive/Ford%20Motor%20Company%20Terms%20and%20Conditions%20Change%20Analysis%20July%201%202021.pdf); [Foley](https://foley.com/-/media/b7fd62a9647c4dadba49fbcaaa10053c.ashx) | 2021 / 2026-12-20 | Snippet; Ford's terms microsite returned no text |
| J28. OEM survey respondents put NFF below 50%; about a third of supplier respondents above 50% | [Warranty Week](https://www.warrantyweek.com/archive/ww20060613.html) | 2006-06-13 / 2026-12-20 | Snippet; small old survey |
| J29. Six OEM suits against suppliers in Michigan in six months, including FCA v. Plastic Omnium over campaign costs; OEMs usually rely on chargebacks and set-off | [Warner Norcross via JD Supra](https://www.jdsupra.com/legalnews/when-your-customer-becomes-the-1466482/) | 2025-12-18 / 2026-12-20 | Law-firm commentary; read |
| J30. FCA sued a supplier over a defective air heater grid relay | [Law360](https://law360.com/articles/1890709) | 2024-10 / 2026-12-20 | Snippet; paywalled |
| J31. 2025 contract tightening: Ford removed annual opt-out; Stellantis enforceability term sheets; no warranty clause mentioned | [Crain's via Auto Body News](https://autobodynews.com/news/ford-stellantis-tighten-supplier-contracts-amid-tariff-pressures) | 2025-07-10 / 2026-12-20 | News; read |
| J32. Tavant Warranty.AI flags supplier-responsible claims for chargeback and predicts codes from technician comments; customers Daimler Truck NA, Kubota, GAF, Cincinnati Inc. | [Tavant Warranty.AI](https://tavant.com/products/warranty-ai/) | © 2026 / 2026-12-20 | Vendor marketing; read. Not seen working |
| J33. Tavant Supplier Recovery: contract-driven recovery claims; supplier portal | [Tavant](https://tavant.com/products/supplier-recovery/) | © 2026 / 2026-12-20 | Vendor marketing; read |
| J34. Axion markets traceable fault attribution and an auditable record of supplier failures for chargebacks and disputes; US$2.2M supplier recovery identified at one OEM | [Axion](https://www.axion.com/quality-leaders) | © 2026 / 2026-12-20 | Vendor marketing; read |
| J35. Axion customer logos include DENSO and Cummins, plus HVAC, outdoor power, aerospace and medical makers | [Axion customers](https://www.axion.com/customers) | © 2026 / 2026-12-20 | Vendor site; read. Logos do not show what each customer uses |
| J36. Syncron (merged with Mize) auto-generates supplier claims; vendor cites 30% of cost covered by recovery | [Syncron](https://www.syncron.com/de/solutions/warranty-management) | Undated / 2026-12-20 | Snippet; vendor claim |
| J37. SAP supplier recovery: one causal part per claim; reimburser from material vendor data | [SAP Learning](https://learning.sap.com/learning-journeys/implement-sap-s-4hana-cloud-public-edition-for-service/explaining-the-process-steps-and-business-roles-for-warranty-claim-management-supplier-recovery-processing_cf48affd-0f0e-4ade-b6e1-0209c98c63c2) | Undated / 2026-12-20 | Snippet; vendor documentation |
| J38. Pega: supplier claim with dispute stage and dealer chargeback; case study with US$12M a year more recovery and 150,000 missed supplier codes | [Pega case study](https://pega.com/customers/vehicle-and-engine-maker-end-end-warranty-management); [Pega docs](https://docs-previous.pega.com/node/57101) | Undated / 2026-12-20 | Case study read; docs snippet. Customer unnamed |
| J39. Bosch Software Technologies links warranty claims to diagnostic data, cuts NTF claims, claims 7–10% savings | [Bosch Software Technologies](https://bosch-softwaretechnologies.com/en/services/enterprise-services/ai-and-big-data/warranty_and_diagnostics) | Undated / 2026-12-20 | Vendor marketing; read |
| J40. PrimaSolv sells Tier 1s field data and DTC/freeze-frame decoding as evidence for disputed chargebacks | [PrimaSolv](https://primasolv.com/industries/tier-1-suppliers) | © 2026 / 2026-12-20 | Vendor marketing; read. No named customers; size unknown |
| J41. Deloitte Warranty Analytics used for supplier chargeback management at a large manufacturer | [Deloitte case study](https://www.deloitte.com/us/en/what-we-do/case-studies/make-the-robot-do-the-grunt-work) | © 2026 / 2026-12-20 | Consulting case study; read. Client unnamed |
| J42. PTC Warranty, WarrantyHub, Wipro Warranty Cloud and LTIMindtree list supplier recovery | [PTC](https://www.ptc.com/en/products/ptc-warranty); [WarrantyHub listing](https://www.softwareadvice.com/warranty-management/bidboxpro-profile/); [Wipro](https://www.wipro.com/process-and-industrial-manufacturing/solutions/warranty-cloud/); [LTIMindtree](https://www.ltimindtree.com/?p=10870) | Undated / 2026-12-20 | Snippets |
| J43. iFactory monitors NTF rates against agreed thresholds | [iFactory](https://ifactoryapp.com/article/automotive-warranty-defect-reduction-software) | 2026-06-08 / 2026-12-20 | Vendor content; read. Low quality |
| J44. J.D. Power Repair Analytics sells industry repair data to OEMs and Tier 1s | [J.D. Power](https://www.dev.jdpower.com/?p=11153) | Undated / 2026-12-20 | Snippet; fetch refused |
| J45. Predii: complaint/cause/correction notes are hard to mine; no warranty-allocation product | [Vehicle Service Pros](https://www.vehicleservicepros.com/aftermarket-business/newsmaker/vendor-newsmaker-q-tilak-kasturi); [Emerj](https://emerj.com/automotive-repair-equipment-oem-uses-ai-monetize-repair-service-data/) | Undated / 2026-12-20 | Snippets |
| J46. Catena-X Field Quality Standard v4.0.0: claim, diagnostic and warranty models; analysis methods and algorithms not standardised | [Catena-X CX-0123](https://catenax-ev.github.io/docs/standards/CX-0123-QualityUseCaseStandard) | © 2026 / 2026-12-20 | Primary standard; read |
| J47. Catena-X WarrantyClaimRequest 1.0.0: billing and labour fields only, no narrative or DTC; for suppliers without OEM quality data. Verification 1.0.0: billed vs agreed factor, approved or disputed | [WarrantyClaimRequest](https://github.com/eclipse-tractusx/sldt-semantic-models/tree/main/io.catenax.warranty_claim_request); [Verification](https://github.com/eclipse-tractusx/sldt-semantic-models/tree/main/io.catenax.warranty_claim_request_verification) | Released 2025-07-01 / 2026-12-20 | Primary model files; read through the GitHub API. Adoption count unknown |
| J48. Catena-X FleetClaim 3.0.0: customer comment, technician comment, damage code, diagnostic sessions, mileage, causal-part flag | [FleetClaim](https://github.com/eclipse-tractusx/sldt-semantic-models/tree/main/io.catenax.fleet.claim_data) | Released 2025-07-07 / 2026-12-20 | Primary model file; read through the GitHub API. Which OEMs send it is unknown |
| J49. GM has an internal tool that classifies warranty claim verbatims | [GM data portal](https://www.data.gm.com/docs/business-functions/quality/data-products/quality-warranty) | Undated / 2026-12-20 | Snippet; fetch refused |
| J50. Ford's claim data includes technician comments, missing on some claims | [NHTSA RQ24-003 Ford response](https://static.nhtsa.gov/odi/inv/2024/INRD-RQ24003-13643.pdf) | 2024 / 2026-12-20 | Snippet |
| J51. Stellantis SAWRP on eSupplierConnect; claims behind a debit exportable to Excel | [SAWRP user guide](https://www.scribd.com/document/498060256/SAWRP-User-Instructions) | Undated / 2026-12-20 | Snippet; body not readable |
| J52. MEMA compares the warranty programmes of 11 OEMs | [MEMA](https://www.mema.org/research-and-insights/oesa-comparative-analysis-north-american-oem-warranty-programs) | Page dated 2024-05-29 / 2026-12-20 | Snippet; members only |
| J53. About seven weeks to confirmed root cause; 18% use AI/ML in production; supplier quality a top OEM pain point | [McKinsey](https://www.mckinsey.com/industries/automotive-and-assembly/our-insights/when-warranty-costs-rival-r-and-d-spend-remaking-vehicle-quality-with-ai) | Undated / 2026-12-20 | Snippet; fetch timed out |
| J54. Ford's quality chief says the company spent too much effort deciding whom to blame | [Detroit Free Press via Yahoo](https://finance.yahoo.com/news/ford-specialist-plan-overhaul-culture-012635470.html) | 2022-04 / 2026-12-20 | News; read. Internal blame, not supplier allocation |
| J55. D-003 widens Physical AI to gadgets and retrofits that perceive and interpret the physical world | [DECISIONS.md](../../../DECISIONS.md) | 2026-12-16 / 2026-12-20 | Internal decision |
| J56. Hunter's pitch, evidence and estimates for the idea | [Round 3 notes](../sources/2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md) | 2026-12-20 / 2026-12-20 | Internal; mostly snippets |
| J57. Axion's US$37M Series B and its data at SharkNinja, Newell and Husqvarna; carmakers already screen claims for TREAD | [Red team report](./2026-12-20-redteam-product-safety-incident-gate.md); [ADAS report](./2026-12-20-vet-adas-crash-notice-gate.md) | 2026-12-20 / 2026-12-20 | Internal reports |
| J58. Estimates: supplier-borne warranty US$7–10B a year; 150–300 buyers; ceiling US$15–90M; about 115M claims a year at an assumed US$500 each | [Working notes](../sources/2026-12-20-vet-warranty-responsibility-verdict-notes/notes.md) | 2026-12-20 / 2026-12-20 | **Estimates** (mine), built from J02, J05, J08, J09, J23; assumptions unsourced |

## Implications

- **Drop the per-claim neutral verdict as a product.** It has no contractual hook and no adopting buyer.
- **Keep the "self-scored contract" lens, with a correction.** In automotive warranty, the measured party (the supplier) scores its own sample and the payer referees. That is a different shape from turbine availability, where the OEM scores itself. The availability case in the hunter's notes may still hold; this one does not.
- **Catena-X is worth noting for future ideas.** It is the one place where OEMs and suppliers already agreed to exchange claim narratives and diagnostics in a common format, and it leaves analysis methods open [J46, J48].
- **Run step 1 of the next test only if the user wants to keep the idea alive.** It is cheap, and it settles the critical risk.

## Open questions

- Do GM, Ford, Toyota, Honda, Hyundai or VW allow a supplier to contest unreturned claims individually?
- Which OEMs include technician verbatims and DTCs in the claim exports suppliers pay on?
- How many OEM–supplier pairs exchange FleetClaim data through Catena-X today?
- How large is the contested slice: overruled classifications, disputed true-ups and NTF share disputes, in money?
- What do Tier 1s spend on warranty analytics, and do they already buy Axion or similar for this?
- How do OEMs outside cars (trucks, agricultural equipment, appliances, HVAC) allocate warranty cost to suppliers?
