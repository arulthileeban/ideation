# The room-violation evidence verdict does not survive vetting: incumbents already sell sensor evidence that wins hotel fee disputes without recording audio, so a local decision model has no paying gap to fill

- **Space:** Physical AI
- **Date:** 2026-12-19
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: do not add as a stand-alone idea (opinion).** The premise that hotels lose fee disputes because incumbent sensor evidence is weak is contradicted. In the cases found, hotels that sent a sensor report won the card dispute, and one FreshAir customer says it has "won all of our chargebacks" [H01, H02].
- **The category is occupied and cheap.** FreshAir, Rest (the renamed NoiseAware), Wynd, Minut and Alertify sell in-room smoke, vape, noise and occupancy sensing with evidence reports, PMS and lock integrations, at about US$60–180 per room a year or on revenue share [H03–H08].
- **Local processing is not a differentiator.** Incumbents already ship no cameras and no audio recording, and Minut says most processing stays on the device. Airbnb's rule bans devices that record or transmit audio or video; it allows decibel monitors and says nothing against air-quality sensors [H09–H11].
- **The live pain belongs to guests, not buyers.** Press reports describe false US$250–1,000 charges. Hotels respond by refunding under pressure or removing sensors, not by buying better evidence [H12–H14]. No measured false-positive, dispute or refund rate exists [H15].
- **What survives is a feature, not a product:** a "chargeable or not" check that joins the alert to key-card, occupancy and neighbouring-room data and abstains when unsure. Keep the signed-verdict record as a primitive inside idea 1; test hotel demand only with the calls below.

## Question

Does a small in-room box with cheap sensors and a local decision model, issuing a signed and hash-chained verdict on smoking, vaping, parties and over-occupancy, have a buyer, a gap against incumbents and a workable business? And is it a separate idea, a first market for [idea 1](../../../POTENTIAL-IDEAS.md#1-loss-evidence-layer-for-commercial-insurers), or a part of [idea 2](../../../POTENTIAL-IDEAS.md#2-counter-verdict-for-any-product)?

The idea comes from row A2 of the [decision-model opportunities report](2026-12-19-decision-model-opportunities.md). Queries and raw findings are in the [working notes](../sources/2026-12-19-vet-room-violation-verdict-notes/notes.md). No buyers were interviewed and no vendor quotes were obtained.

## Findings

### 1. Incumbents already sell "sensor evidence to collect smoking fees"

| Vendor | What it sells | Evidence and dispute claim | Price | Privacy stance |
|---|---|---|---|---|
| FreshAir Sensor | "Molecular" plug-plate sensors for hotels, casinos and multi-family housing; integrations with PMS, autobilling and door-lock systems | "Scientific proof of smoking"; "eliminate chargebacks with scientific evidence"; "court-proven" (no case cited) [H03] | Not published | Not stated on home page |
| Rest (formerly NoiseAware) | Wi-Fi air-quality sensor, dashboard with time-stamped events, printed "Smoking Policy Violation Report"; on Oracle's marketplace for OPERA Cloud | Evidence reports; says it makes no enforcement decisions [H04, H12] | Not published | "No cameras or microphones" [H04] |
| Wynd Sentry | Smoke, vape and noise sensor | Claims ">99% accuracy" and US$2,500–5,000 extra revenue per room a year [H05] | US$180 per sensor a year (search snippet) [H05] | — |
| Minut | One sensor for noise level, Bluetooth crowd count, cigarette and marijuana smoke risk, temperature, humidity; hotel and short-stay lines | "Timestamped evidence to back every fee" [H06] | US$5–15 per home a month plus sensor; hotels by quote [H06] | "No cameras, nothing recorded"; most data "never stored nor leaves the device" [H10] |
| Alertify, NoiseAware (short-stay), Roomonitor | Smoke and noise sensors | — | About US$180 a year (search snippets) [H07] | Decibel only |

- Trade press describes two sensing methods: particulate and VOC pattern analytics, "sometimes AI-enhanced and self-adapting", and chemical detection of specific molecules. Vendors sell device plus SaaS or take a share of collected fees [H08].
- HALO-type vape detectors cost US$700–1,500 a unit and target schools; they are not a hotel-room competitor on price (search snippet) [H07].
- **What a local decision model would add (opinion):** a typed "chargeable given occupancy?" answer with abstention. The inputs it needs (lock events, PMS reservation, neighbouring rooms) are already reachable through incumbents' integrations [H03, H04], so an incumbent can add the check as a rule or a cloud call.

### 2. The dispute premise is wrong: sensor reports mostly win

- A consumer journalist who reviewed many cases says that when a dispute reached the card issuer, the hotel sent the air-quality report and the guest lost in nearly all of them. Refunds came from escalation to management or press attention [H01].
- A FreshAir casino customer: "Without evidence, we lost chargebacks all the time." "As a result of this system, we have won all of our chargebacks" (vendor-placed case study) [H02].
- Counter-examples exist: two banks reversed charges, one on a debit card [H12, H13]. They are anecdotes.
- **Card rules reward procedure, not cryptography.** Visa lets a lodging merchant process a delayed charge for damage without express consent. The merchant must send documentation within 10 business days that "explains the charge and connects the charge" to the stay, wait 20 business days, and charge the actual cost of repair [H16]. Secondary sources say Mastercard requires a separate, itemised transaction authorised by the cardholder [H17]. Nothing found asks for signed or hash-chained records. A signed record would not cure a missing notice or authorisation (opinion).
- No dispute, refund or false-positive rate has been published by anyone [H15].

### 3. Size of the pain

- Fees run US$250–566.90, and US$1,000 where a sensor triggered twice [H12, H13].
- Vendors estimate smoking in 0.6–1% of occupied room nights and say housekeeping catches about one in eight. A FreshAir-supplied study puts the cost at US$1,157 per incident against US$145 collected [H08]. All vendor figures.
- Estimate (mine): a 200-room hotel at 70% occupancy has about 300–500 incidents a year, a fee pool of roughly US$75K–250K. This is the incumbents' pitch and is already being sold.
- Short-term rentals: Airbnb reports party allegations on 0.039% of 2022 reservations and damage payouts of US$1,000 or more on about 0.02% [H18]. The event is rare per unit.

### 4. Platform rules do not force a local model

- Airbnb bans indoor "security cameras or recording devices", defined as devices that record or transmit video, images or audio. Decibel monitors are allowed indoors when disclosed, but not in bedrooms, bathrooms or sleeping areas. The policy does not mention smoke, air-quality or occupancy sensors [H09].
- Vrbo's policy is similar (search snippet) [H11].
- Airbnb already gives hosts a free Minut sensor in 60+ countries [H18]. A new entrant would compete with a free, platform-endorsed device.
- No source shows sensor data winning or losing an AirCover damage claim. Host guides say Airbnb wants proof that the guest caused damage and that odour-only smoking claims are hard to win (search snippets) [H19].

### 5. Privacy and legal exposure sits with the whole category

- The ACLU filed a class action in 2026 against a New Hampshire public housing authority over about 300 Minut sensors that log smoke, noise each minute and Bluetooth device counts. The claims are constitutional and apply to a state landlord, not directly to hotels [H20].
- No data-protection-authority ruling on decibel or smoke sensors in guest rooms was found; hospitality GDPR fines concentrate on video (search snippet) [H21].
- No attorney-general action, class action or bill on hotel smoking sensors was found [H15]. Absence of evidence only.
- Local processing would not have changed the New Hampshire complaint, which objects to monitoring and consent, not to where the computing runs (opinion).

### 6. A decision model is unlikely to beat rules here

- No independent accuracy test of any smoking sensor exists, and one vendor told the trade press that only side-by-side tests would settle false-positive rates [H08, H15].
- Published work on low-cost sensors reports high accuracy on small, controlled sets and does not test vape against hairspray, steam and cooking in real rooms (search snippets) [H22].
- The source report's own findings cut against the idea [H23]:
  - no decision model takes raw sensor time series, so a classical stage must summarise the signal first;
  - fixed, labelled tasks favour small classifiers;
  - Kev-0.8B is "near chance" as a general judge.
- The discriminating step is sensor chemistry and signal processing. The model would only apply the policy ("occupied? prior alerts? neighbouring room?"), which a rule table does (opinion).
- Ground truth is missing. Nobody knows whether a guest smoked, so 1,000–5,000 real labels per task [H23] would have to be built from refunds and dispute outcomes, which measure hotel discretion, not truth (opinion).

### 7. Buying

- Buyers named in case studies are a hotel GM and a hotel services manager [H02, H24]. Trade press says the buyers are hotels that already charge or plan to charge smoking fees, and multi-property operators [H08].
- Brands gatekeep the PMS; other systems are at the discretion of the owner or management company (search snippet) [H25]. The route is PMS marketplaces such as Oracle's, where Rest is already listed [H04].
- No sales-cycle length or brand-approved vendor list was found.
- Price ceiling: US$60–180 per room a year [H05–H07]. A box that runs a 0.8B–4B model in every room has to fit under that, against plug-in sensors that need no local compute (opinion; no bill of materials made).

### 8. Edge-case harm

- A wrong verdict means a US$250–1,000 charge on a non-smoker, viral coverage and a hotel that drops the product [H12, H13].
- Rest's public position is that it supplies data and the hotel decides [H12]. A product that issues the verdict itself takes on the liability incumbents avoid (opinion).
- Sensors also flag legal vaping and state-legal cannabis, and can be extended to visitors and occupancy [H20]. Discrimination claims are plausible but none was found.

### 9. Relation to ideas 1 and 2

- **Not a separate idea (opinion).** The buyer, sensors and evidence report already exist as a product category.
- **Not part of idea 2.** There is no counter, no item and no grading; only the "record at the moment" pattern is shared.
- **A weak first market for idea 1.** Idea 1's payer is an insurer and its claim is a large loss. Here the payer is the hotel, the claim is a US$500 fee, and incumbents already win it. The reusable part is the signed, time-of-event verdict record, which belongs in idea 1 as a component.

### 10. Scorecard

Assessed against the anchors in [FRAMEWORK.md](../../../FRAMEWORK.md). Scores are not summed. All evidence is desk research dated 2026-12-19.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 2. Smoking incidents are frequent and costly by vendor figures, but the stated pain (losing disputes for lack of evidence) is contradicted; the documented pain is false charges on guests | H01, H02, H08, H12, H13 | Medium: several press investigations and one case study agree; no rates measured |
| Buyer and budget | 3. Hotels and rental managers demonstrably buy this category, but the budget is already spent with incumbents | H02, H06, H08, H24 | Medium: vendor and trade sources; no buyer calls |
| Product advantage | 1. Incumbents give evidence reports, integrations and no-audio sensing; no evidence that a local model improves accuracy or dispute outcomes | H01, H03–H06, H10, H22, H23 | Medium: incumbent claims are vendor statements, but the absence of any measured gap is clear |
| Acquisition and distribution | 2. Channels (PMS marketplaces, Airbnb's free-sensor programme) are held by incumbents | H04, H18, H25 | Low: no sales-cycle or channel data |
| Economics | U. Price anchor is US$60–180 per room a year or revenue share; cost of a per-room model box not estimated | H05–H08 | Low: no bill of materials, no willingness-to-pay evidence |
| Feasibility and delivery | 2. Needs a classical sensing stage, per-site integrations and labels that do not exist | H15, H22, H23 | Low: no bench test done |
| Repeat demand and expansion | U. Incumbents sell subscriptions; nothing known for a new entrant | H06 | Low |
| Founder advantage | U. No founder evidence in the repo | — | — |

### 11. Critical risk and next test

**Critical risk:** hotels do not lose enough money on disputed or refunded sensor fees to pay for a better verdict, because existing sensor reports already win.

**Next test (only if the owner wants to keep the idea alive):** ten calls with GMs, rooms directors or revenue managers at hotels that use Rest, FreshAir, Wynd or Minut. Ask for the last 12 months: sensor-triggered fees posted, fees refunded voluntarily, chargebacks filed, chargebacks lost, and what they pay the vendor. Limit: two weeks.

- **Pass:** at least 4 of 10 report that 20% or more of sensor-triggered fees were refunded or lost, **and** name a sum or a budget line they would spend to cut that.
- **Kill:** fewer than 2 of 10 meet that bar, or most say the vendor's report settles disputes.
- **Inconclusive:** 2 or 3 of 10; do not extend without a design partner offering sensor, lock and dispute logs.

### 12. Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS.md.** Fold the one reusable part into idea 1: the signed verdict record made at the time of the event. If hotel demand is still of interest, run the ten calls first; a pass would support a reshaped idea, a vendor-neutral "fee fairness check" sold as software on top of existing sensors, not a new box.

### 13. Check of the source report's claims

| Claim in the source report | Result |
|---|---|
| Fees of US$250–566.90 are disputed; a sensor flagged an empty room and gave two times; the hotel did not check key-card records (D76) | **Confirmed** [H12, H14]. One blogger thinks the first graph came from the wrong room |
| "FreshAir says card companies accept its charts" citing CSE Magazine (D76) | **Corrected.** The CSE page does not say this [H24]. FreshAir's own site and a case study make stronger claims [H02, H03] |
| "Single-sensor cloud alerts are what lose disputes" (section 7, D76) | **Contradicted** [H01, H02] |
| Airbnb bans indoor cameras and permits noise monitors in common areas (D77) | **Confirmed with the policy text**, with a precision: allowed indoors except bedrooms, bathrooms and sleeping areas [H09] |
| "No audio or video may leave guest rooms", so processing must be local | **Overstated.** The rule bans recording or transmitting audio and video. Decibel and air-quality readings may go to the cloud, and incumbents send them [H09, H10] |
| Incumbents are "all cloud dashboards" (notes) | **Corrected.** Minut says most processing is on the device [H10] |
| NoiseAware listed as a competitor separate from Rest (D77, A2) | **Corrected.** NoiseAware rebranded as Rest in 2024 and moved into hotels [H04] |
| Airbnb and Minut give hosts in 60+ countries a free sensor (D77) | **Confirmed** [H18] |
| Hotel chargeback and refund rates on smoking fees are unknown | **Still unverifiable** [H15] |

## Evidence

All sources checked 2026-12-19. "Opened" means the page was fetched and read; "search snippet" means seen only in a search summary.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| H01. In nearly all reviewed cases that reached a card dispute, the hotel supplied its air-quality report and the consumer lost; refunds came from escalation | [The Points Guy](https://thepointsguy.com/hotel/incorrect-hotel-room-smoking-fees-rest-sensor) | 2026-02-15 / 2026-12-19 | Consumer journalism; opened; no counts given |
| H02. Treasure Bay Casino and Hotel: "Without evidence, we lost chargebacks all the time"; "we have won all of our chargebacks"; system "more than paid for itself" | [ISHN](https://www.ishn.com/articles/113905-treasure-bay-casino-and-hotel-increases-profit-improves-guest-satisfaction-with-smoking-detection-system) | 2023-10-18 / 2026-12-19 | Vendor-placed case study; opened; one customer |
| H03. FreshAir sells molecular sensors with PMS, autobilling and lock integrations; claims "scientific proof of smoking", "eliminate chargebacks with scientific evidence", "court-proven", "100% scientific certainty"; no pricing or test data | [FreshAir Sensor](https://www.freshairsensor.com/) | Undated / 2026-12-19 | Vendor site; opened; no court ruling found in search |
| H04. Rest: Wi-Fi air-quality sensors, time-stamped dashboard, "no cameras or microphones"; on Oracle Cloud Marketplace for OPERA Cloud; NoiseAware rebranded as Rest in 2024 | [Rest](https://www.restsensor.com/); [Hospitality Net](https://www.hospitalitynet.org/supplier/17024210/rest); [Hospitality Upgrade](https://hospitalityupgrade.com/techtalk/definitely-doug-6-21-24-whats-that-smell) | 2024-02-07 and 2024-06-21 / 2026-12-19 | Vendor site and trade press; opened; scale figures (11M+ stays) seen only as a search snippet |
| H05. Wynd claims ">99% accuracy" and US$2,500–5,000 extra revenue per room a year; public price US$180 per sensor a year | [Checkbook](https://www.checkbook.org/national/consumers-notebook/articles/Hotels-In-Room-Smoking-Sensors-Falsely-Charge-Some-Guests-Hundreds-in-Fees-7990); [strhub](https://strhub.com/product/wynd-sentry/) | 2026-06-01 / 2026-12-19 | Vendor claims reported by consumer press (opened); price is a search snippet |
| H06. Minut: US$5, 10 or 15 per home a month plus sensor; noise, Bluetooth crowd detection, smoke risk, climate in one device; hotel page says "Timestamped evidence to back every fee"; logos include MGM Resorts, Airbnb, Greystar | [Minut pricing](https://www.minut.com/pricing); [Minut hotels](https://www.minut.com/enterprise/hotels) | Undated / 2026-12-19 | Vendor site; opened; hotel pricing by quote only |
| H07. Alertify about US$180 a year with device; NoiseAware starter US$15 a month for 1–9 properties; HALO sensors US$713.99–1,483 a unit | [Safewise](https://safewise.com/news/alertify-revolutionizing-safety-and-guest-experience-in-hospitality); [NoiseAware](https://noiseaware.com/?p=9569); [CDW](https://cdw.com/product/halo-smart-sensor-3c-pc-health-security-and-vape-detection/7476369) | Undated / 2026-12-19 | Search snippets only; retail and promotional prices |
| H08. Two sensing methods (particulate/VOC analytics, "sometimes AI-enhanced"; chemical detection); device plus SaaS or revenue share; smoking in 0.6–1% of occupied room nights; housekeeping finds about 1 in 8; US$1,157 cost against US$145 collected per incident; "only way to really know" false-positive rates is side-by-side tests | [Hospitality Upgrade](https://hospitalityupgrade.com/techtalk/definitely-doug-6-21-24-whats-that-smell) | 2024-06-21 / 2026-12-19 | Trade press; opened; figures come from vendors and a FreshAir-supplied study |
| H09. Airbnb bans indoor "security cameras or recording devices" (devices that record or transmit video, images or audio); decibel monitors allowed indoors if disclosed, not in bedrooms, bathrooms or sleeping areas; no mention of smoke or occupancy sensors | [Airbnb help article 3061](https://www.airbnb.com/help/article/3061) | Rules effective 2024-04-30 / 2026-12-19 | Primary policy text; opened |
| H10. Minut: most sensor data "is never stored nor leaves the device"; "no audio recordings ever leave (or are stored) on the device" | [Minut GDPR blog](https://www.minut.com/blog/how-minut-works-with-gdpr) | 2020-06-09 / 2026-12-19 | Vendor statement; opened; old and unaudited |
| H11. Vrbo/Expedia: no cameras or audio recorders inside a rental; noise monitors allowed if disclosed | [Expedia Group surveillance policy](https://expediagroup.com/en-us/marketplace-policies/use-of-surveillance-policy) | Undated / 2026-12-19 | Search snippet of the policy page; not opened |
| H12. Fees of US$250–566.90 at the Venetian, Pell Hotel and M Social; a bank refunded one debit-card charge; Rest says it "does not issue charges to hotel guests or make enforcement decisions" | [Checkbook](https://www.checkbook.org/national/consumers-notebook/articles/Hotels-In-Room-Smoking-Sensors-Falsely-Charge-Some-Guests-Hundreds-in-Fees-7990); [The Points Guy](https://thepointsguy.com/hotel/incorrect-hotel-room-smoking-fees-rest-sensor) | 2026-06-01 and 2026-02-15 / 2026-12-19 | Consumer press; opened; guest accounts |
| H13. US$500 and US$1,000 fees in Newport and Boston; refunds after a viral video; one bank accepted a dispute; the Boston hotel "is no longer using the sensors"; a hotel group said "We didn't see it as a revenue driver" | [WHDH](https://whdh.com/7-investigates/7-investigates-hotel-guests-billed-500-for-smoking-they-say-never-happened/) | 2025-08-26 / 2026-12-19 | Local TV investigation; opened; four guests |
| H14. M Social: first graph showed smoking while the guest was out, a second graph showed another time, the manager declined to check lock records; the author guesses the first graph was from the wrong room | [Your Mileage May Vary](https://yourmileagemayvary.com/2025/10/23/hotel-smoking-sensor-fees/) | 2025-10-23 / 2026-12-19 | Travel blog; opened; one case |
| H15. No published adoption count, dispute rate, false-positive rate or independent accuracy test; no regulator action, class action or bill on hotel smoking sensors found | [Checkbook](https://www.checkbook.org/national/consumers-notebook/articles/Hotels-In-Room-Smoking-Sensors-Falsely-Charge-Some-Guests-Hundreds-in-Fees-7990); own searches in the [notes](../sources/2026-12-19-vet-room-violation-verdict-notes/notes.md) | 2026-06-01 / 2026-12-19 | Absence of evidence after four searches; court dockets not searched |
| H16. Visa section 5.8.8.3, Table 5-18: lodging merchants may process delayed charges for loss, theft or damage without express consent (except Chile); charge must be the actual repair cost; documentation within 10 business days must explain and connect the charge to the stay; 20-business-day wait; 90-day limit | [Visa Core Rules and Visa Product and Service Rules](https://usa.visa.com/dam/VCOM/download/about-visa/visa-rules-public.pdf) | 2026-10-24 / 2026-12-19 | Primary rule text, read from the PDF; whether a flat smoking fee is processed under this rule is my reading, not confirmed with an acquirer |
| H17. Mastercard reason 4834: damage charges must be a separate, itemised transaction authorised by the cardholder | [Chargebacks911](https://chargebacks911.com/chargeback-reason-codes/mastercard/4834-charges-for-loss-theft-or-damages/); [Teya](https://www.teya.com/legal/hotels-and-accommodation-policies); [Chargeflow](https://www.chargeflow.io/blog/hotel-damage-incidental-chargebacks) | 2021-04-29; © 2026; 2026-10-20 / 2026-12-19 | Secondary summaries; opened; Mastercard's own guide returned HTTP 403 |
| H18. Airbnb: 0.039% of 2022 reservations had a party allegation; about 0.02% led to damage reimbursement of US$1,000 or more; free Minut noise sensor for hosts in 60+ countries | [Airbnb newsroom](https://news.airbnb.com/an-update-on-our-work-to-crack-down-on-parties-and-disruptive-behavior) | 2023-08-31 / 2026-12-19 | Company statement; opened; 2022 data |
| H19. Host guides: odour-only smoking claims are hard to get approved; Airbnb needs proof the guest caused damage; nothing found on sensor data as claim evidence | [Hostfully](https://www.hostfully.com/blog/how-to-file-airbnb-aircover-claim/); [Traverse Legal](https://www.traverselegal.com/blog/aircover-denied-host-legal-options/) | Undated / 2026-12-19 | Search snippets of third-party guides; not opened |
| H20. ACLU class action against the Concord (NH) housing authority over about 300 Minut sensors (about US$46,060) logging smoke, noise each 60 s and Bluetooth device counts; claims of informational privacy and warrantless search | [Connecticut Public](https://www.ctpublic.org/2026-09-02/concord-housing-authority-lawsuit-aclu-surveillance-minut-monitoring-renters-tenants) | 2026-09-02 / 2026-12-19 | News report; opened; pending case against a public landlord |
| H21. About two thirds of GDPR fines in hospitality concern video surveillance; no ruling found on decibel or smoke sensors | [CMS GDPR Enforcement Tracker Report](https://cms.law/en/deu/publication/gdpr-enforcement-tracker-report-2025/accommodation-and-hospitality) | 2025 / 2026-12-19 | Search snippet; not opened |
| H22. Low-cost-sensor studies: household smoking detection AUC 0.96 in external validation; lab e-nose cigarette vs vape 96.55%; none tests look-alike aerosols in real rooms | [MDPI](https://www.mdpi.com/2813-4168/3/4/27); [ITS journal](https://iptek.its.ac.id/index.php/jfa/article/download/20%283%2901/pdf_100) | 2024 / 2026-12-19 | Search snippets; small controlled datasets |
| H23. No decision model takes raw sensor time series; fixed labelled tasks favour small classifiers; Kev-0.8B "near chance" as a judge; budget 1,000–5,000 real labels per task | [Decision-model opportunities report](2026-12-19-decision-model-opportunities.md), sections 3.2, 3.3 and 3.6 (D14, D16, D25, D34) | 2026-12-19 | Internal report; not re-verified here |
| H24. Hyatt Place Miami Airport GM quoted as a FreshAir customer; the page says nothing about card companies accepting charts | [CSE Magazine](https://www.csemag.com/products/freshair-smoking-sensors/) | 2023-11-15 / 2026-12-19 | Vendor product listing; opened |
| H25. Brands gatekeep PMS and reservation systems; other systems are at the owner's or operator's discretion | [CoStar](https://www.costar.com/article/1465547271/how-hoteliers-handle-tech-challenges-during-conversions) | Undated / 2026-12-19 | Search snippet; general hotel tech, not sensors |

## Implications

- Row A2 should lose its "Strong" marks for gap and local reason in the source report's filter. This report does not edit that file.
- The pattern "record the verdict at the moment of the event" stays valid, but the hotel example does not support it: a plain time-stamped chart already wins.
- For idea 1, the lesson is to check early whether the payer already wins with existing evidence before building a stronger record.
- The unmet need found here is on the other side: guests and hotel brands exposed to false charges. Nobody was found paying for that (opinion).

## Open questions

- What share of sensor-triggered fees is refunded, charged back or lost? No source gives a number.
- Do hotels post smoking fees as Visa "delayed charges for damages" or as folio charges under the registration card? This decides which evidence matters.
- Does Airbnb accept sensor logs in AirCover claims?
- Would a brand or management company pay for an independent audit of a sensor vendor's false-positive rate?
- Incumbent prices for hotels (all by quote) and revenue-share percentages.
