# Water and leak loss can expand about three to four times, but toward the insurer as payer, not more devices for operators. That makes it idea 1's first peril, not a revived IoT company.

- **Space:** physical-ai (idea 1's water module); the original pitch came from archived IoT + smart homes
- **Date:** 2026-12-20
- **Type:** idea expansion research
- **Status:** draft

**This is desk research only: no buyer interviews or vendor demos. The web-search budget ran out partway through each research strand, so some figures come from search snippets; the evidence table marks which. All sizes are estimates. Shortlist, park and reject calls belong to the repo owner.**

## Summary

- **Answer: yes, it expands, but the gain comes from a new payer, not new perils.**
  - **Original pitch:** leak and freeze sensing, shutoff and AI triage for rental operators. Estimated US software market about US$0.1–0.35B a year, about US$10–50M ARR realistic.
  - **Expanded:** add insurer-facing verdicts and evidence, sold per claim, plus subrogation and device-conditioned programmes. That takes the US opportunity to about **US$0.5–1.25B a year** [L30]. Estimate, low confidence.
- **The open gap is the cause and onset verdict, not prevention.**
  - "Sudden and accidental" versus gradual seepage is the most disputed question in non-flood water claims. Water reportedly has the highest homeowners denial rate, about 10% [L12, L13, L14].
  - Experts call dating a leak "extremely difficult" once remediation starts [L13].
  - We found no one selling a signed, time-stamped onset and cause record.
- **Prevention is crowded and moving to insurer-sold managed services, and its measured effect is shrinking.**
  - **Insurer and device-maker programmes:** Asurion LeakProtect with Phyn, Moen with Stand, free LeakBot from Nationwide and PURE, and Chubb with Phyn [L17, L18, L19, L20].
  - **Operator platforms:** SmartRent at 942k units and Wint at a US$36M Series D [L21, L22].
  - **Shrinking effect:** the vendor-linked "96% fewer claims" figure falls to about 36% once only pressurised-side losses are counted [L16].
  - **No full loop for operators:** no one sells alert → verdict → dispatch → claim record to operators. Crawford and LeakBot run the loop with people, sold through insurers [L35, L36].
- **The payer is shifting from insurer to owner as deductibles rise, which makes evidence decide who pays.**
  - **Deductible levels:** multifamily up to US$150k (Fannie Mae); builders' risk US$150k–2M; condo master policies US$25k–50k, with the unit where the leak started often charged the deductible [L05, L06, L07, L08].
- **Scope:** the verdict, evidence pack, drying logs and a sensing-only evidence box fit D-003. Automatic shutoff, hubs and commissioning stay with D-002, whose revisit trigger has not been met [L31].

## Question

Can Gemini's #2 pick, "water and leak loss prevention for rental operators", expand beyond its original pitch? The original pitch was leak and freeze sensing with automatic shutoff, plus AI triage, dispatch and claim write-up, for operators with 2k–20k units and their brokers. The questions are:
- Which buyers lose the most to water, and who pays?
- Which perils and revenue lines can be added?
- Where would a per-event decision model matter?
- How does it fit idea 1 and D-002/D-003?

## Findings

### 1. Who loses money to water

Ranked by loss size, payer concentration, current spend and signer clarity (opinion scores in [buyers-and-money.md](../sources/2026-12-20-water-loss-expansion-notes/buyers-and-money.md)):

| Rank | Segment | Who pays | Annual loss (estimate unless cited) | Market state (opinion) |
|---|---|---|---|---|
| 1 | US homeowners | Insurer above the deductible | About US$20–23B, from 1.42 claims per 100 house-years × US$17,240 [L01] | **Crowded.** Carriers give devices away [L18, L19, L20] |
| 2 | Builders' risk | Contractor up to US$150k–2M deductible; carrier above | US$0.5–1.5B insured, plus retained losses. Water is about 30% of claims [L07, L09] | Crowded for detection (Wint, HSB warranty); **thin for cause and subcontractor-fault evidence** |
| 3= | US multifamily | Owner up to a rising deductible; insurer above | US$3–6B. Premiums US$39 → US$68 per unit per month (2019–24, real); 70% of firms had a water claim [L02, L03, L04] | Crowded for sensors; **thin for evidence on losses under the deductible** |
| 3= | UK escape of water | Insurer; landlord for damp (uninsured) | About £1B (2022, all escape of water). One source gives £1.3B (2025) for multi-occupancy alone [L10, L16]. The two figures conflict and are unreconciled | Crowded (LeakBot, Switchee) |
| 3= | US single-family rental, top six | Operator, largely self-insured | About US$0.1–0.2B across about 422k homes [L11] | Small but very concentrated; pilot-sized |
| 8= | Condos and HOAs | Unit where the leak started pays the master deductible; boards self-insure water | US$1–4B, very low confidence. 29.6M association units [L08, L23] | **Thin.** Where the leak started decides who pays |
| 8= | Germany, residential buildings | Insurer above the deductible | About €4.9B (2024). Over 1M claims a year, averaging over €4,600 [L24] | Not researched; possible opening |

Hotels, commercial buildings and REITs, data centres, senior living and schools are covered in the notes. They rank lower, mainly because their numbers were too thin to rank them higher.

### 2. Expansion vectors

Scores are opinion. Each is backed in [vectors-and-economics.md](../sources/2026-12-20-water-loss-expansion-notes/vectors-and-economics.md).

| Vector | Score | Key evidence | Size (estimate) |
|---|---|---|---|
| **Cause and onset verdict plus evidence pack**, sold per claim to carriers, MGAs and TPAs | **Strong pain; medium as a product** | Highest homeowners denial rate, about 10% [L12]. About 50% of Citizens water claims were litigated in 2016 [L14]. Dating a leak is "extremely difficult" after repairs [L13]. The UK ombudsman regularly sees "the damage was gradual" complaints [L15] | US$0.15–0.25B a year |
| **Device-conditioned cover** (deductible buy-downs, conditions of cover) | Medium | Insight Risk cuts a US$250k water deductible to US$125k if the alert is answered in time [L25]. Shepherd with Brickeye cuts water deductibles by 50% or more [L26]. Stand with Moen waives a water endorsement when a device is active [L19]. A 2026 review favours conditions of cover over discounts [L16]. No apartment-building programme was found | US$10–40M of MGA commission |
| **Subrogation evidence** | Medium | Liberty Mutual: water-programme "recoveries … greater than our profit" [L27]. About 40% of water claims involve failed plumbing [L28]. Carriers lack the failed part, the serial number and install history [L27, L29] | US$30–130M a year in fees |
| **Same-install perils:** freeze, supply lines, water heaters, condensate | Strong (freeze, supply lines); medium (heaters, condensate) | In Chubb's commercial mix: toilets 15%, water heaters 11%, HVAC 8%, vacancy 8% [L32]. Temperature sensing is already in most leak pucks | Plus 20–30% on price per unit |
| Sprinkler leaks and freeze | Medium | 14% of commercial water losses; needs a sensor in the riser room [L32] | Per building, for mid- and high-rise |
| Mould and damp (Awaab's Law), sewer backup, roofs | Weak | UK incumbents own damp sensors; US insurers sub-limit mould; sewer and roof need different installs [L31] | — |
| Hardware as a service, parametric cover, restoration referral, utilities, maker warranties | Weak | Asurion and Moen already sell device bundles. Paying for leads conflicts with neutral evidence [L33]. Water-heater makers build in shutoff | Referral pool US$0.19–0.46B, excluded from the total (conflict of interest) |

### 3. Where a per-event decision model matters

- **Covered versus excluded cause, with onset dating,** is a judgment call. Today it rests on vendor experts reading wood decay and staining [L13]. This is the only verdict that is both disputed and unsold.
- **"Responded in time"** is already priced by Insight Risk. It proves insurers pay for per-event verdicts, but it is rule-like [L25].
- **Real versus false alarm, and dispatch,** are covered by rules plus human review. Examples: Asurion's "human review of significant alerts" and AI maintenance triage from AppFolio, Property Meld and EliseAI [L17, L34].
- **Shut off now or wait** stays on rules, and it falls under D-002 [L31].
- **Limit:** the evidence cuts both ways. A 30-day trickle in a flow log proves gradual seepage against the insured. And the carrier still decides coverage, so a third-party verdict can only be advisory evidence [L13].

### 4. Fit with idea 1 and scope (opinion)

- **Water is the right first peril for [idea 1](../../../POTENTIAL-IDEAS.md):**
  - **Same buyer:** the insurer, MGA or TPA.
  - **Same product:** a signed record of cause, onset, severity, mitigation and whether the evidence is complete.
  - **Sites:** add apartment buildings and condos next to builders' risk and commercial property.
  - **Data source:** idea 1 can use operators' existing sensor feeds (SmartRent, Kairos, Brickeye) read-only, instead of installing its own.
- **Selling prevention to operators is a separate company.** It has a different buyer, a crowded field, and hardware and automation that sit in D-002. Reviving it needs D-002's trigger: both active spaces parked, or the founders choosing to widen the search. Neither has happened.

| Component | Space |
|---|---|
| Interpreting leak, freeze and flow signals; cause and onset verdicts | D-003 |
| Evidence and subrogation pack; drying logs (Damp Log) | D-003 (already in idea 1) |
| Sensing-only evidence box (no valve control) | D-003 |
| Read-only ingestion of third-party sensor feeds | D-003, borderline |
| Automatic shutoff; hubs and gateways; commissioning; thermostat freeze protection | D-002 |
| Night dispatch over resident texts | Neither |

### 5. Incumbents

The full segment × layer map is in [incumbents-map.md](../sources/2026-12-20-water-loss-expansion-notes/incumbents-map.md).

- **Crowded layers:** sensors and shutoff hardware; homeowner insurer programmes; and restorers' claim documentation and AI estimating (Xactimate, Encircle, DocuSketch, Cotality) [L37, L39].
- **No one sells the whole loop to operators with an automated verdict.** The loop is alert → real-or-false verdict → dispatch → claim-ready record. Two products touch all four steps, both sold through insurers and both with people making the verdict:
  - Crawford's Escape of Water (since 2019) [L35];
  - LeakBot, whose Claims Mitigation Report covers the mains side only [L36].

  Everyone else stops earlier:
  - SmartRent stops at a work order after the resident marks a false alarm [L38].
  - AppFolio, EliseAI and Property Meld triage resident messages, not sensor alerts [L34].
  - Resideo L7 filters false positives only for its own valve [L40].
- **Insurers pay for proven response and working devices, not for owning a device.**
  - Insight Risk's credit requires a timely response [L25].
  - Quebec insurers recognise only monitored systems [L41].
  - Beagle estimates 30–50% of insurer-credited shutoff devices are offline [L42].
- **The post-loss stack is closed to leak sensors.**
  - No leak-sensor vendor is among Verisk's ecosystem partners; the only sensor partner listed is for drying [L39].
  - Encircle markets against "sensor-only" drying tools [L37].
  - We found no carrier rule that accepts remote drying logs. That is a headwind for idea 1's Damp Log module.
- **Subrogation AI starts from claim notes.** Shift's water-subrogation agents draft spoliation notices after the loss. No one captures the failed part, its serial number or the failure time at the device [L43].
- **The two strands disagree on one point.** The incumbents strand lists a hardware-neutral real-or-false verdict across mixed sensor fleets as white space for operators. The vectors strand scores it medium, because rules and human review already cover it.
  - Both agree it serves the operator, not idea 1's insurer buyer.
  - Both agree SmartRent or AppFolio could close the gap quickly.

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| L01. US homeowners water and freeze: 22.2% of losses (2024); 1.42 claims per 100 house-years; US$17,240 average (2020–24) | [Triple-I](https://www.iii.org/fact-statistic/facts-statistics-homeowners-and-renters-insurance) | 2020–24 data / 2026-12-20 | Industry data, read. The US$20–23B total is our estimate, assuming 80–95M insured homes |
| L02. Apartment property insurance rose from US$39 to US$68 per unit per month (2019–24, real); owners bear about 72–74 cents of each extra dollar | [Federal Reserve FEDS Note](https://www.federalreserve.gov/econres/notes/feds-notes/rising-property-insurance-costs-and-pass-through-to-rents-for-apartment-buildings-20250919.html) | 2025-09-19 / 2026-12-20 | Research note, read. Sample of properties financed through CMBS |
| L03. 70.2% of 160 apartment firms had a water claim in 2022, the top claim type | [Multifamily Dive (NMHC survey)](https://www.multifamilydive.com/news/top-reasons-for-multifamily-property-claims/686724/) | 2023-07-12 / 2026-12-20 | Survey, read. Measures the share of firms, not of claims or dollars |
| L04. US multifamily water loss of US$3–6B a year | [buyers-and-money.md](../sources/2026-12-20-water-loss-expansion-notes/buyers-and-money.md); [vectors-and-economics.md](../sources/2026-12-20-water-loss-expansion-notes/vectors-and-economics.md) | 2026-12-20 / 2026-12-20 | **Estimate.** Assumes water is 25–50% of losses and a 55–65% loss ratio. Low confidence; NMHC dollar data unreachable |
| L05. Fannie Mae multifamily deductible caps of US$50k/US$100k; blanket US$250k; expanded US$100k–150k allowed | [Fannie Mae MF Guide 501.02 (PDF)](https://mfguide.fanniemae.com/fnmf-pdf/download/4346) | Effective 2026-12-14 / 2026-12-20 | Lender rule, read |
| L06. 61% of multifamily firms raised deductibles over three years | [Multifamily Executive](https://www.multifamilyexecutive.com/business-finance/61-of-multifamily-firms-have-increased-their-deductibles-to-maintain-affordability_o) | 2023 / 2026-12-20 | Survey; snippet only |
| L07. Builders'-risk water deductibles US$150k–250k standard, US$500k–2M on some projects; water about 30% of claims; HSB/Munich Re say Wint cuts claims 73% and severity 90% | [Wint whitepaper](https://wint.ai/whitepapers/what-insurers-know-about-water-risk-that-the-construction-industry-doesnt/); [AXA XL](https://axaxl.com/fast-fast-forward/articles/dont-go-with-the-flow_water-is-the-new-fire-in-construction-risk) | 2025; 2020-07-07 / 2026-12-20 | Vendor whitepaper plus carrier article, read. Wint's "US$16B builders'-risk water payouts" is likely misattributed (US builders'-risk premium is only about US$5.4B) |
| L08. Condo master deductibles of US$25k–50k are "increasingly common"; the unit where the leak started may be charged the deductible; state caps (Maryland US$10k); boards are urged to self-insure water. In Canada, unit-owner shares rose to C$100k–250k | [Rees Broome (PDF)](https://reesbroome.com/uploads/newsletters/2026-April-Water-Water-Everywhere.pdf); [Insurance Business Canada](https://www.insurancebusinessmag.com/ca/news/claims/is-this-a-joke-condo-owners-brace-for-deductible-tsunami-and-sixfigure-risks-557147.aspx) | 2026-04; 2025-11-19 / 2026-12-20 | Law-firm newsletter and trade press, read |
| L09. US builders'-risk market about US$5.36B (2024); water deductibles of US$500k–1M "place a lot on the contractor" | [Munich Re Specialty](https://www.munichre.com/specialty/north-america/en/insights/marine-and-cargo/builders-risk-booms-to-8-75-billion-dollar-but-munich-re-warns-nothing-is-calm.html) | 2026-09-03 / 2026-12-20 | Sponsored article, read; the market size comes from a market-research firm |
| L10. UK escape-of-water claims £987m in 2022 (residential and commercial, +15%); 12,000 burst-pipe claims in 2023, averaging over £17k | [Insurance Times (ABI)](https://www.insurancetimes.co.uk/news/abi-warns-of-costly-burst-pipe-claims-as-cold-weather-hits/1454094.article) | 2025-01-06 / 2026-12-20 | Trade press citing ABI, read. ABI's own site returned 403 |
| L11. Top six US SFR landlords hold about 422k homes; AMH self-insures under "substantial deductibles"; top-six water losses about US$0.1–0.2B | [Wolf Street](https://wolfstreet.com/2025/09/15/the-biggest-single-family-rental-landlords-and-multifamily-landlords-in-the-us-big-shifts-underway/); [AMH 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1562401/000156240126000010/amh-20251231.htm) | 2025-09-15; 2026-02-20 / 2026-12-20 | Read. The loss figure is **our estimate** at the homeowner per-home rate |
| L12. Water damage has "the highest denial rate of any homeowners claim", about 10%; reasons: gradual leaks, seepage, maintenance | [Insurance Business US](https://www.insurancebusinessmag.com/us/news/property/water-damage-has-the-highest-denial-rate-of-any-homeowners-claim--it-matters-for-every-client-588244.aspx) | 2026-09-02 / 2026-12-20 | Trade press, read. "Industry estimates", source not named |
| L13. "Few areas where homeowners and insurance companies disagree more often"; insurers use vendor experts to set duration; dating a leak after remediation is "extremely difficult" | [United Policyholders (Pollack & Wade)](https://uphelp.org/claim-guidance-publications/temporal-requirements-for-water-damage-exclusions-in-homeowner-policies) | About 2016–17 / 2026-12-20 | Policyholder-side legal article, read; dated |
| L14. Citizens Florida: nearly 50% of water claims litigated in 2016 (under 15% in 2011); non-catastrophe litigation down to 6% by 2023 after reforms | [Insurance Journal](https://www.insurancejournal.com/news/southeast/2018/06/21/492865.htm); [Carrier Management](https://www.carriermanagement.com/news/2024/06/19/263473.htm) | 2016–18; 2024-06-19 / 2026-12-20 | 2016 figure is a snippet; 2023 figure read |
| L15. UK ombudsman sees declines on the ground that damage "was gradual"; the insurer must prove the exclusion | [Financial Ombudsman Service](https://www.financial-ombudsman.org.uk/gradual-damage) | Undated (© 2026) / 2026-12-20 | Regulator guidance, read |
| L16. Prevention evidence: 96% (2020) → 44% (2022) → about 36% overall once only pressurised-side losses are counted (about 60% of non-weather water); favours conditions of cover over discounts; ABI multi-occupancy escape of water £652M (2017) → £1.3B (2025) | [Connected Insurance Hub](https://www.connectedinsurancehub.com/what-escape-of-water-proves-about-proof/) | 2026-10-26 / 2026-12-20 | Industry analysis, read. The £1.3B figure conflicts with L10 and is unreconciled |
| L17. Asurion LeakProtect: a managed programme for carriers covering plumber install, 24/7 monitoring with "human review of significant alerts", and Phyn devices | [Asurion](https://www.asurion.com/press-releases/asurion-expands-leak-protect/) | 2026-09-29 / 2026-12-20 | Press release, read |
| L18. Nationwide gives LeakBot free in 16 states (6,000 pilot devices) | [IIR](https://iireporter.com/nationwide-expands-availability-of-leakbot-devices-to-additional-nationwide-customers/) | 2024-11-15 / 2026-12-20 | Trade press, read |
| L19. Stand and Moen: device for under US$25 a month on a 36-month contract; an active device can waive a limited water endorsement | [Press release copy (Finviz)](https://finviz.com/news/366680/moen-and-stand-insurance-launch-program-to-help-homeowners-cut-water-damage-risk-and-insurance-costs) | 2026-07-08 / 2026-12-20 | Press release, read |
| L20. Chubb gives 15% off Phyn, lists accepted devices, may discount | [Phyn x Chubb](https://phyn.com/pages/chubb); [Chubb agents](https://www.chubb.com/us-en/agents-brokers/resources/water-coverage.html) | Undated / 2026-12-20 | Vendor and carrier pages, read |
| L21. SmartRent: 941,977 units deployed; SaaS ARPU US$5.67 a unit a month; claims customers cut water losses 50% (no sample given) | [IoT validated evaluation](../../../archive/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md); [SmartRent](https://smartrent.com/news/after-apartmentalize-five-shifts-that-are-already-happening/) | 2026-11-04; 2026-07-09 / 2026-12-20 | Unit count and ARPU carried from the repo; claim is vendor-reported |
| L22. Wint raised a US$36M Series D for AI water intelligence with local valve closing | [PR Newswire](https://www.prnewswire.com/il/news-releases/wint-raises-36-million-in-series-d-funding-to-scale-ai-powered-water-intelligence-globally-302873443.html) | 2026-09-09 / 2026-12-20 | Press release; snippet |
| L23. 373,000 US community associations; 29.6M units; Florida 4.47M units | [CAI Foundation 2025 Statistical Review (PDF)](https://foundation.caionline.org/wp-content/uploads/2026/03/2025StatisticalReviewFoundation.pdf) | 2026-03 / 2026-12-20 | Industry statistics, read |
| L24. Germany: over 1M pipe-water claims a year; average over €4,600 (2025); about half of residential-buildings loss costs over 20 years; €4.9B (2024) | [cash.online (GDV)](https://www.cash-online.de/a/leitungswasserschaeden-versicherung-weniger-faelle-aber-hoehere-kosten-731173/); [Finanztip](https://www.finanztip.de/presse/leitungswasserschaeden-steigen-stark-und-verteuern-die-wohngebaeudeversicherung-massiv/) | 2026-11-21; 2025-11 / 2026-12-20 | First source read; the €4.9B figure is a snippet only |
| L25. Insight Risk Alert Response Credit: a US$250k water deductible falls to US$125k if the insured responds to alerts in time; the MGA installs and oversees the sensors | [Insurance Innovation Reporter](https://iireporter.com/insight-risk-launches-alert-response-credit-for-builders-risk/) | 2025-04-08 / 2026-12-20 | Trade press, read |
| L26. Shepherd and Brickeye cut water deductibles "50% or more"; Zurich example: US$2M versus US$1M | [ENR](https://www.enr.com/articles/63217-insurers-offer-discounts-for-using-site-monitoring-tech-to-reduce-risk) | 2026-06-25 / 2026-12-20 | Trade press; snippet (read in an earlier repo report) |
| L27. Liberty Mutual's trend programme: 3,189 claims, 87% supply lines; "recoveries … greater than our profit"; "Without evidence, you have no claim" | [Claims Journal](https://amp.claimsjournal.com/news/national/2012/06/11/208280.htm) | 2012-06-11 / 2026-12-20 | Trade press, read; old |
| L28. About 40% of water claims involve failed plumbing; water damage is Aviva Canada's most frequent recovery action | [Aviva Canada](https://www.aviva.ca/en/business/news-and-insights/subrogation-helps-recover-property-losses/) | 2025-05-20 / 2026-12-20 | Carrier article, read |
| L29. Water subrogation fails when the part is discarded ("We just trashed it") or lacks a serial number | [Claims Journal](https://amp.claimsjournal.com/news/national/2022/03/11/309137.htm) | 2022-03-11 / 2026-12-20 | Trade press, read |
| L30. Sizing: original pitch US$0.11–0.34B a year software addressable market (US$10–50M ARR realistic); expanded about US$0.5–1.25B a year | [vectors-and-economics.md §6](../sources/2026-12-20-water-loss-expansion-notes/vectors-and-economics.md) | 2026-12-20 / 2026-12-20 | **Estimate**, low confidence. The share of units held by operators with 2k–20k units is assumed |
| L31. Scope split between D-003 and D-002; mould, sewer and roof scored weak; shutoff stays on rules | [DECISIONS.md](../../../DECISIONS.md); [vectors-and-economics.md §1, §5](../sources/2026-12-20-water-loss-expansion-notes/vectors-and-economics.md); [Kev deep dive](2026-12-19-kev-edge-decision-models.md) | 2026-12-16 to 2026-12-20 / 2026-12-20 | Decision record plus **opinion** |
| L32. Chubb commercial interior water sources: roofs 15%, toilets 15%, sprinklers 14%, water heaters 11%, HVAC 8%, vacancy 8% | [Chubb](https://www.chubb.com/us-en/businesses/resources/10-most-common-sources-of-commercial-water-damage.html) | 2021-02-09 / 2026-12-20 | Carrier article, read |
| L33. Plumbers receive "as much as $1,000 for a referral"; managed-repair networks charge restorers about 5–20% of the invoice | [Utah Insurance Department](https://insurance.utah.gov/?p=19599); [Tygart Media](https://tygartmedia.com/restoration-tpa-programs-compared/) | 2025-01-17; undated / 2026-12-20 | Regulator page, read; vendor blog, read |
| L34. AI maintenance triage and dispatch already sold by AppFolio Realm-X, Property Meld and EliseAI | [AppFolio](https://www.appfolio.com/product-demos/realm-x-performers); [Property Meld](https://propertymeld.com/blog/how-ai-powered-triage-minimizes-late-night-maintenance-stress/) | 2026 / 2026-12-20 | Vendor pages; snippet |
| L35. Crawford Escape of Water: sensors alert the policyholder and Crawford; Crawford dispatches mitigation 24/7; an IICRC specialist sends the estimate to the carrier; launched 2019 with human validation of alerts. Claims "93%" (unsourced) | [Crawford](https://crawco.com/innovation/escape-of-water); [Business Insurance](https://www.businessinsurance.com/Business-Insurance-2019-Innovation-Awards-Crawford-&-Co-Escape-of-Water/) | Undated (© 2026); 2019-09-13 / 2026-12-20 | Vendor page re-checked; trade article read. Current scale and pricing unknown |
| L36. LeakBot: insurer-paid; plumber verdict; same-day "Claims Mitigation Report" on the carrier dashboard; 60% fewer mains-water claims (co-authored by Ondo) | [LeakBot whitepaper 2026](https://leakbot.io/resources/whitepaper-2026/) | Undated (© 2026) / 2026-12-20 | Vendor whitepaper, re-checked. Mains side only |
| L37. Encircle markets against "sensor-only solutions"; Clean Claims from US$1,000 a month (per Encircle) | [Encircle comparison](https://explore.getencircle.com/compare-encircle-vs-cleanclaims/) | Undated / 2026-12-20 | Vendor comparison page, re-checked |
| L38. SmartRent: the resident can mark a leak alert as a false alarm; otherwise an automatic work order | [SmartRent sensors](https://smartrent.com/hardware/sensors) | Undated / 2026-12-20 | Vendor page, re-checked |
| L39. Xactware ecosystem: the only sensor partner is Phoenix DryLINK (drying equipment); no leak-sensor vendor listed | [Xactware ecosystem](https://www.xactware.com/home/ecosystem.html) | Undated / 2026-12-20 | Vendor page, re-checked |
| L40. Resideo First Alert L7: AI filters false-positive alerts on its own valve; "designed with insurers" | [Residential Systems](https://www.residentialsystems.com/technology/security/resideo-introduces-ai-powered-first-alert-l7-smart-water-flow-monitor-and-shutoff-valve) | 2026-11-30 / 2026-12-20 | Trade press, re-checked |
| L41. Quebec insurers recognise only systems with panel, monitoring and shutoff; about 50% of unmonitored units disconnected within 2 years | [Insurance Portal](https://insurance-portal.ca/article/more-insurers-showing-interest-in-water-damage-prevention/) | 2025-11-24 / 2026-12-20 | Trade press, read; figures from one association's data |
| L42. Beagle Services: 30–50% of insurer-credited smart water devices are offline | [IA Magazine](https://www.iamagazine.com/?p=32407); [Risk & Insurance podcast](https://riskandinsurance.com/predict-prevent-podcast-episode-28-turning-water-damage-prevention-into-a-trust-business/) | Undated / 2026-12-20 | Vendor CEO estimate; snippet only |
| L43. Shift Technology water-subrogation AI agents draft spoliation notices and demand packages from claim data; claims "50% to 80%" efficiency gains | [Shift Technology](https://www.shift-technology.com/resources/reports-and-insights/precision-recovery-how-ai-agents-unlock-the-full-value-of-water-damage-subrogation) | 2026-10-26 / 2026-12-20 | Vendor white paper, re-checked |

## Implications

- **Options for the owner:**
  - **(a) Carry the findings into idea 1 as its first peril.** Add the cause and onset verdict, the subrogation pack and the responded-in-time record. Add apartment buildings and condos as site types next to builders' risk.
  - **(b) Revive the operator prevention company.** This needs D-002's trigger first, and the field is crowded.
  - **(c) Vet condo and HOA deductible allocation separately.** Where the leak started decides who pays a US$5k–250k deductible. The market is thin, and so are the numbers.
- **Recommendation (opinion): (a).** It adds the strongest finding to an idea that is already live, needs no change to DECISIONS.md, and keeps the hardware and automation out of scope. Any edit to POTENTIAL-IDEAS waits for the owner's approval.
- **Outcome (2026-12-20):** the owner chose (a). Idea 1 in [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md) now names water as its proposed opening peril.
- **Two cautions for idea 1:**
  - **Crawford's Escape of Water already runs the loop with people for carriers.** It is the nearest rival, and possibly a channel [L35].
  - **Restorer tools are closed to sensor-based drying logs.** Encircle markets against them and Verisk lists no leak sensors [L37, L39]. Damp Log needs a carrier that will accept remote logs before it can sell.
- **Next test (proposed, unchanged in spirit from idea 1):**
  - Five calls with claims managers and programme MGAs that insure apartment buildings or builders' risk, plus two with subrogation counsel.
  - The question: would they pay per claim for an onset and cause record built from the insured's existing sensors?

## Open questions

- Will carriers accept a third-party onset record as evidence, or will it count only as an input for their own adjusters?
- Will operators share sensor logs if "dry until time T" counts as proof of a sudden onset? The same log can prove gradual seepage against them.
- What share of water denials and disputes comes from gradual-seepage exclusions? We found no figure; it needs state complaint or carrier data.
- How many US operators hold 2k–20k units?
- Germany's prevention market and its large landlords: unresearched.
- UK figures: £987m (2022, all escape of water) versus £1.3B (2025, multi-occupancy) do not reconcile.
