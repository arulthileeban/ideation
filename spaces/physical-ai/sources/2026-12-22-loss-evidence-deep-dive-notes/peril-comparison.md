# Which peril should open the loss-evidence product? Slip-and-fall edges out water, but the order depends on who the buyer is

- **Space:** physical-ai (idea 1)
- **Date:** 2026-12-22
- **Type:** source notes, desk research only. No interviews, no vendor demos.
- **Scope:** US first. Water figures marked [W] come from the repo's own [2026-12-20 water report](../../reports/2026-12-20-water-loss-expansion.md) and were not re-checked here.
- **How "read" is used:** "Read" means the page was fetched and its text extracted by a tool. "Read (PDF text)" means I read the extracted PDF text directly. "Snippet" means I saw only a search summary, so treat it as weaker.
- **Search effort:** 27 searches. Slip-and-fall got the most; freight, spoilage and battery fire are thin.

## Answer

1. **The worry about selection bias was justified.** Water was called first because it was the only peril researched. On the same yardstick, slip-and-fall has better proof on loss size, disputes, evidence value and installed cameras.
2. **Ranking (opinion, low-to-medium confidence): slip-and-fall, then water close behind, then freight, spoilage and battery fire.**
3. **Water wins if two things matter most:** the payer must be an insurer, and the product must be unsold today. Doubling those two scores produces a tie (see "Scores").
4. **The slip-and-fall buyer is different.** Walmart and Kroger self-insure. The buyer there is a retailer's risk or claims team, or its claims administrator, not an insurer. Insurers fit better for restaurants, hotels and smaller stores.
5. **The biggest warning against slip-and-fall is that it is not a new idea.** Electronic floor-inspection records have been sold since about 1999, and camera vendors now archive falls automatically.

## Slip-and-fall (premises liability)

### Size, frequency and severity

- **Small businesses:** slip, fall and customer injury made up 20% of The Hartford's small-business claims, averaging US$45,000. Water and freezing also made up 20%, averaging about US$35,000. Slip claims were 10% and US$20,000 in 2015 [S1].
  - At equal claim shares, slip costs about 1.3 times water in that book (45 ÷ 35; our arithmetic). The water average leaves out business interruption, so the real gap may be smaller.
- **Large retailers (2019 benchmark):** general liability cost US$0.77 per US$1,000 of sales. There was about one paid claim per US$11M of sales, averaging US$8,500 with each claim capped at US$1M. Grocers were at US$1.25 per US$1,000 [S2].
- **Annual US retail pool, estimate: about US$3.9B in 2019, perhaps US$6–8B now.**
  - The benchmark's participants had US$500B of revenue and were put at about 10% of US retail, so retail is about US$5T.
  - US$5T × 0.77 ÷ 1,000 = US$3.9B. US$5T ÷ US$11M = about 455,000 paid claims a year.
  - Growing US$3.9B by 9.7% a year for six years gives US$6.8B; adding 2.3% a year in claim volume gives about US$7.8B. Both rates are from [S3] and cover all general liability, not retail.
  - **Limits:** this covers all retail general liability, not only slips. The slip share was not found. Restaurants, hotels and apartments are excluded.
- **Costs are rising sharply.** Walmart reported about US$0.9B of *higher* self-insured US general liability claims expense in fiscal 2026 [S4]. Claim counts fell while the cost to resolve each rose. Dollar Tree and Dollar General described the same pattern [S5].
- **Hospitality:** a wholesale broker calls slip, trip and fall "the most significant driver of liability losses" and says claims often settle for six or seven figures [S6].

### Disputes and litigation

| Measure | Figure | Source |
|---|---|---|
| Retail general liability claims litigated, by count | About 8% (department stores about 11%) | [S2], 2019 |
| Litigated share of retail loss and legal dollars | About 70% | [S2], 2019 |
| Average litigated vs non-litigated retail claim | US$65,800 vs US$2,500 (closed 2018) | [S2] |
| All general liability: litigated share of closed claims, and of dollars paid | 5.76% and nearly 70% | [S3], 2025 |
| Litigated claims with a lawyer within 24 hours of filing | 71% | [S3], 2025 |

The last row matters for product design: evidence has to be saved at the time of the fall, not when a claim arrives (opinion). No figure was found for the share of slip claims denied or closed without payment.

### Does time evidence change the payout?

**Yes. This is the clearest case of the five.** The injured person usually has to show the store caused the hazard, knew about it, or should have known because it was there long enough. That last test is called constructive notice, and it is a question about time.

- **Evidence that helped the store:** in *Kozlowski v. Wal-Mart* (M.D. Fla., 2023-05-19), video showed an employee checking the mat about 11 minutes before the fall. The store won summary judgment. The same article says Florida courts generally do not find notice for conditions lasting 15 minutes or less [S7].
- **Evidence that hurt the store:** in *Cruz v. Costco* (7th Cir., 2025-04-21), 28 minutes of video with no cleanup let a jury infer the spill had been there longer than that. The store's win was reversed [S8].
- **Inspection logs count:** a New York court accepted an hourly restroom log as meeting Whole Foods' first burden. General cleaning policies were not enough [S9, snippet]. Another New York supermarket lost its win because it could not show when the area was last inspected [S10, snippet].
- **Paper logs are weak:** a Georgia appeals court found sweep cards hard to read or match to the date [S11, snippet].
- **Rules vary by state.** Some states shift the burden to the store. This was not researched state by state.

No independent study was found that measures how much video or logs reduce settlements. The available numbers come from users or the vendor:
- Harveys Supermarkets: 15% fewer incidents and 72% lower average payouts [S12, 2001]. A later account says stores *without* the system also fell 64%, versus 78% with it [S13, snippet]. Most of the drop may therefore have had another cause.
- Lofino's: claims down 25% and costs down 67% in one store [S14, 2004].

### Video retention and spoliation

- An insurer executive said in 2019 that video was "pretty standard now" in US restaurants and grocers, but how long it is kept was an ongoing problem. Courts may tell juries to presume destroyed footage was harmful [S15].
- In *Heagy v. Burlington Stores* (E.D. Pa., 2023-09-06), staff kept about 3 minutes before and 17 minutes after the fall, although more was requested. The court found spoliation (loss or destruction of evidence) and denied summary judgment on punitive damages. It left sanctions for a later motion [S16].
- A 2024 New York appeal reversed a refusal to sanction after footage was auto-deleted at 30 days [S17, snippet; the page blocked access].
- **Product meaning (opinion):** a record that says what was kept, for how long, and what is missing solves a real and expensive problem.

### Fraud

- NICB studied 6,471 questionable slip-and-fall claims from 2017–2019, 79% of them on business policies [S18, snippet]. Set against roughly 455,000 paid retail claims a year, that is small: about 2,150 a year, or 0.5% (rough; the two populations differ).
- Trade press reports that most experts think the majority of cases are legitimate [S19]. Three people were convicted over a New York scheme worth more than US$31M [S20].
- **Fraud is a selling point, not the market (opinion).** The money is in ordinary claims where timing is disputed.

### Who pays

- **Walmart:** general liability is "funded predominantly through self-insurance" [S4]. An older filing put its stop-loss cover at US$15M per occurrence in most instances [S21, snippet].
- **Kroger:** "primarily self-insured" for general liability, with stop-loss cover above a per-claim limit [S22, snippet]. **Kohl's** kept US$250,000 per claim in 2017–18 [S23, snippet].
- **Hospitality:** higher deductibles and self-insured retentions are becoming more common [S6]. That pushes the cost toward operators here too, as in water.
- **Result:** the more dollars a retailer loses, the less likely an insurer is the buyer. No insurer or MGA programme that pays for premises cameras or gives a liability credit for them was found.

### Who already sells the evidence

| Seller | What it records | Gap left |
|---|---|---|
| GleasonESP, now RiskLimiter | Electronic floor-inspection record. "Over 2,000 locations across 16 countries" [S24]. In 2004: US$2,100 setup, then US$1,867 a year per store, falling to US$1,400 [S14] | Proves the inspection, not when the hazard appeared |
| Verkada | Detects falls, auto-archives footage, builds PDF reports with timestamps and audit logs, shares with lawyers and insurers [S25] | Starts at the fall; limited to its own platform (inference) |
| Dragonfruit | Spill detection on existing cameras; stores a clip of each detection; claims better "defensibility" [S26] | No insurer-facing record or named customers on the page |
| CompScience | Workers' compensation insurance plus AI on existing cameras; also flags slip-and-falls [S27] | Insurance product is for workers, not customers. Closest to idea 1's model |
| SeeChange with Ocucon | Spill alerts and clean-up times on existing CCTV [S28, 2021] | Sold as prevention |

**What was not found:** a vendor-neutral signed record joining four facts: when the hazard appeared, the last inspection, the response, and whether the footage is complete. But each piece is sold, so this gap is narrow.

**Two readings of RiskLimiter.** It proves stores have paid about US$1,400–1,900 a year for evidence alone. It also shows that after some 25 years the category reached only about 2,000 locations.

### The main product danger

A spill detector creates notice. If the system logs a spill and nobody responds, the log helps the injured person. A claimant-side law firm already advises demanding sensor and alert logs, and notes that confidence scores and error rates may be discoverable [S29]. Some risk managers may refuse detection for this reason (opinion).

## Water damage

**For water as first choice**
- **Large insured pool:** US homeowners US$20–23B a year (estimate) and multifamily US$3–6B (estimate, low confidence) [W].
- **The insurer is the payer**, and it already buys related services: LeakBot, Asurion and Crawford programmes [W].
- **The gap looks open:** no seller of a signed cause-and-onset record was found on 2026-12-20 [W]. One further search here found none either.
- **Onset matters:** "sudden" is covered and "gradual" often is not. Experts call dating a leak "extremely difficult" after repairs start [W].
- **Second revenue line:** recovering money from the maker or installer of the failed part [W].

**Against water as first choice**
- **Its dispute figures are weak.** The 10% denial rate is an unnamed "industry estimate" for homeowners. The litigation figure is Florida in 2016, and it had fallen to 6% by 2023 (all non-catastrophe claims) [W]. No figure was found for commercial water claims. Slip has a 375,000-claim benchmark.
- **The best numbers are residential, but idea 1 sells to commercial insurers.** Using the repo's price assumptions of US$50–150 per claim, plus US$300–600 on the 10% that are disputed or large:

| Per-claim revenue pool (estimate) | Claims a year | Pool |
|---|---|---|
| Water, residential | About 1.3M [W] | US$104–273M |
| Water, commercial | 0.2–0.4M (a guess in the repo) [W] | US$16–84M |
| Slip, US retail only | About 455,000, with 8% litigated | US$34–90M |

  On commercial claims alone, slip in retail is at least as large as water. Slip also has restaurants, hotels and apartments still to add.
- **The sensors are mostly not there.** The pitch says "already on site". SmartRent, a leading platform, has about 942,000 units [W], a small share of US rentals (opinion; total not sourced here). Cameras are standard in stores. Water may need new hardware; slip may not.
- **No proof that the evidence is used.** No US court decision was found that relied on leak-sensor data to date a loss. Verisk already tells claims staff that sensor data can show how long water was leaking [S30, snippet].
- **No proof that anyone pays for the record alone.** An unsold product can mean an open gap or no demand. Slip has a published price; water has none.
- **The evidence also cuts both ways.** A long trickle in a log proves gradual seepage against the insured [W].

## Freight and cargo damage

- **Frequency and size:** US and Canada cargo *theft* was nearly US$725M in 2025: 2,646 confirmed thefts averaging US$273,990 [S31]. That is mostly crime, not damage. No reliable total for damage was found. A vendor's "more than $50B" a year is unsourced [S32] and should not be used.
- **Damage is shrinking at good carriers.** Old Dominion's claims ratio is 0.1% and XPO's is below 0.2%. Estes paid US$14M in 2025, down from about US$30M a year [S33]. Such ratios are usually a share of revenue.
- **Disputes:** 20–35% of claims denied, and 35–40% of denied claims failing on missing or late documents. Both are unsourced vendor figures [S32].
- **Does evidence matter?** Yes. Condition at handover decides who is liable, and hidden damage must be reported within 5 business days [S32].
- **Evidence today:** delivery notes and phone photos. Cost not found.
- **Who pays:** carriers and shippers, often without an insurer (opinion). That is a poor fit for idea 1.
- **Already sold:** Roboflow markets dock photo records for carrier claims [S34, snippet]. Earlier repo work also lists Kargo and others.

## Refrigerated spoilage

- **Frequency:** about 7% of NEXT's restaurant claims [S35].
- **Severity:** no average found. Three examples from an equipment insurer show US$10,000–22,300 of spoilage each [S36, 2019]. These are illustrations, not a sample.
- **Annual total, disputed share and evidence cost:** not found.
- **Does evidence matter?** Sometimes. Cover can depend on a mechanical breakdown, or on reasonable steps to protect the goods [S37, snippet]. A plain temperature log mostly answers this, so there is little left to judge (opinion).
- **Sensors:** temperature monitoring is common in chains (opinion, not measured).
- **Verdict:** a cheap add-on, not an opening product.

## Lithium battery and charging fire

- **Frequency:** low per site. One report gives New York City 292 battery fires in 2025, but also quotes a count of 401 [S38, snippet; unreconciled]. The UK had 1,760 fires in 2025, 23% in commercial premises [S39]. No US commercial claim count was found.
- **Severity:** high. Erie Insurance reported about US$222,000 of average property damage, against US$73,000 for its average fire [S39, older data].
- **Annual total and disputed share:** not found.
- **Does evidence matter?** It affects recovery from the battery maker more than whether the claim is paid (opinion). Battery fires can destroy the point of origin [S40, snippet], so off-site footage could help.
- **Sensors:** cameras are sometimes present; battery or off-gas sensors rarely are (opinion).
- **Evidence today:** a fire investigator. Cost not found.
- **Verdict:** too rare per site to sell or test first.

## Comparison table

| | Slip-and-fall | Water | Freight damage | Spoilage | Battery fire |
|---|---|---|---|---|---|
| **Frequency** | 20% of small-business claims; about 455k paid retail claims a year (est.) | 20% of small-business claims; 1.42 per 100 homes a year [W] | Damage count not found | About 7% of restaurant claims (one insurer) | Rare; US claims not found |
| **Average severity** | US$45k small business; US$8.5k large retail (2019) | US$35k small business; US$17k homes [W] | Not found (theft US$274k) | Not found; examples US$10–22k | About US$222k (one insurer, older) |
| **Annual loss** | US$6–8B, retail only (est.) | US$20–23B homes; US$3–6B multifamily (est.) [W] | Not found | Not found | Not found |
| **Disputed or litigated** | 8% by count, about 70% of dollars | About 10% of home claims denied (weak); commercial not found | 20–35% denied (unsourced) | Not found | Not found |
| **Evidence changes payout** | **Yes, shown in court rulings** | Likely; no US ruling using sensor data found | Yes, by contract rules | Sometimes | Mainly for recovery |
| **Evidence today** | Video, sweep logs, experts | Adjuster and engineer opinion | Delivery notes, photos | Photos, service reports | Fire investigator |
| **Cost of evidence today** | Logs US$1,400–1,867 a store a year (2004); experts about US$175–400+ an hour [S41, snippet] | Not found | Not found | Not found | Not found |
| **Sensors on site** | **Usually** | Usually not | Sometimes | Often in chains (opinion) | Rarely |
| **Payer** | Self-insured chains; insurers for smaller sites | **Insurer above the deductible** | Carriers and shippers | Insurer, low limits | Insurer |
| **Evidence already sold** | **Yes, several sellers** | Not as a signed onset record | Yes | Yes, as temperature logs (opinion) | None found; not searched in depth |

## Scores (opinion, 0–5)

| Test | Slip | Water | Freight | Spoilage | Battery |
|---|---|---|---|---|---|
| Loss pool | 4 | 5 | 2 | 1 | 2 |
| Disputed dollars | 5 | 3 | 3 | 2 | 2 |
| Evidence moves the payout | 5 | 3 | 4 | 3 | 2 |
| Sensors already on site | 5 | 1 | 3 | 3 | 1 |
| Insurer is the payer | 3 | 5 | 2 | 4 | 4 |
| Evidence record not yet sold | 1 | 4 | 2 | 2 | 4 |
| Quality of the proof | 5 | 2 | 1 | 1 | 1 |
| **Total of 35** | **28** | **23** | **17** | **16** | **16** |

**Sensitivity:** doubling "insurer is the payer" and "not yet sold" gives slip 32 and water 32. The order at the top is not robust.

## Ranking and reasons (opinion)

1. **Slip-and-fall.** Best-proven dispute, timing decides liability, cameras are in place, costs are rising and stores have paid for evidence before. It needs a different first buyer and a sharp difference from existing sellers.
2. **Water.** Better insurer fit and a more open gap. Its commercial numbers, sensor coverage and willingness to pay are unproven.
3. **Freight.** Evidence matters, but there is no insurer buyer and dock-camera sellers exist.
4. **Spoilage.** Small losses, and a simple log is enough.
5. **Battery fire.** Large but rare. It ties spoilage on score and ranks lower because a pilot would see too few events.

**Suggested slip-and-fall opening:** regional grocers, restaurants and hotels, plus the claims administrators and liability MGAs that serve them. Walmart-sized chains are poor first customers. Sell the evidence-complete record first, triggered by a fall: footage saved, last inspection, response, and what is missing. Leave live spill detection until lawyers have cleared the notice risk.

**Suggested test:** do not drop water. Put the same question to both sides: five retail or hospitality claims managers or administrators, and five property claims managers. Ask what they paid for evidence on their last ten disputed files, and whether a complete record would have changed the result.

## What would change the ranking

**Water moves to first if:**
- a carrier or MGA agrees to pay per claim for an onset record;
- commercial claim data shows disputes near or above slip's 8%;
- target buildings already have usable sensor data;
- the owner decides the buyer must be an insurer.

**Slip-and-fall falls if:**
- claims teams say Verkada, RiskLimiter or their administrator already covers this;
- defence lawyers advise against creating the record;
- closed-claim data shows that injury severity, not timing, drives most of the payout.

## Not found

- Slip-and-fall share of retail general liability; share denied or closed without payment.
- Any independent measure of how video or logs change settlements.
- Commercial water claim counts, denial or litigation rates.
- Cost of a water cause-and-origin report.
- Totals for freight damage, spoilage and US battery-fire claims.
- Share of US sites with cameras or leak sensors.
- Court treatment of electronic sweep logs, beyond users' own statements.
- State-by-state notice rules.

## Sources

All checked 2026-12-22.

| ID | Source | Source date | Access and limits |
|---|---|---|---|
| S1 | [Insurance Journal on The Hartford](https://www.insurancejournal.com/news/national/2025/12/10/850545.htm) | 2025-12-10 | Read. One insurer; over 1M small-business policies; claims from 2020–24 |
| S2 | [Aon 2019 Retail Benchmark, executive summary](https://www.aon.com/getmedia/a45a2094-4e94-4ec6-8633-306f761b9ad3/2019-Retail-Benchmark-Report-Executive-Summary.aspx) | 2019 | Read (PDF text). Over 40 retailers, 375,000 claims, 2009–18. Old |
| S3 | [Sedgwick State of the Line, general liability, year-end 2025](https://stateoftheline.sedgwick.com/wp-content/uploads/2026/03/sedgwick-stateoftheline-2025yearend-generalliability-summary-1.pdf) | 2026-03 (from the URL) | Read (PDF text). All general liability, not slips. The 9.7% is bodily injury severity |
| S4 | [Walmart 10-K, fiscal 2026](https://www.sec.gov/Archives/edgar/data/104169/000010416926000055/wmt-20260131.htm) | Year ended 2026-01-31 | Read in sections. The claims expense is not split by cause |
| S5 | [Retail Dive](https://www.retaildive.com/news/retailers-rising-costs-medical-liability-claims/760185) | 2025-09-17 | Read. Dollar General said its impact was not material |
| S6 | [Amwins hospitality market report](https://www.amwins.com/resources-and-insights/market-insights/article/state-of-the-market-2026--a-focus-on-hospitality) | 2026-07-13 | Read. Broker view |
| S7 | [Dinsmore on *Kozlowski v. Wal-Mart*](https://www.dinsmore.com/publications/inspecting-floors-every-15-minutes-may-defeat-a-constructive-notice-argument-in-florida-slip-trip-and-fall-lawsuits/) | Case 2023-05-19 | Read. Law-firm article, not the opinion |
| S8 | [*Cruz v. Costco*, 7th Cir. No. 24-1843](https://caselaw.findlaw.com/court/us-7th-circuit/117188344.html) | 2025-04-21 | Read |
| S9 | [New York trial-court opinion, Whole Foods](https://www.nycourts.gov/reporter/pdfs/2024/2024_33091.pdf) | 2024 | Snippet. The search summary did not tie the text to a URL; this is the likeliest match |
| S10 | [*Polanco v. 756 Jomo Food Corp.*, digest](https://www.newyorkappellatedigest.com/2023/01/24/defendant-supermarket-did-not-offer-proof-of-when-the-area-of-the-slip-and-fall-was-last-inspected-or-cleaned-prior-to-the-fall-therefore-defendant-did-not-demonstrate-a-lack-of-constructive-notice-o/) | 2023-01-24 | Snippet; page blocked |
| S11 | [Georgia Court of Appeals](https://caselaw.findlaw.com/court/ga-court-of-appeals/1427894.html) | Date not seen | Snippet. Two Georgia opinions appeared; the exact match is unconfirmed |
| S12 | [Supermarket News on Harveys](https://www.supermarketnews.com/grocery-operations/harveys-uses-tech-to-reduce-slip-fall) | 2001-04-30 | Read. Self-reported, old |
| S13 | [Supermarket News archive on Harveys](https://www.supermarketnews.com/archive/harveys-uses-tech-reduce-slip-fall) | Date not seen | Snippet. URL match unconfirmed |
| S14 | [Supermarket News on Lofino's](https://www.supermarketnews.com/grocery-operations/lofino-s-continues-installing-inspection-system-2004-02-09-2-) | 2004-02-09 | Read. Self-reported, old |
| S15 | [Insurance Business](https://insurancebusinessmag.com/us/news/breaking-news/jawdropping-settlements-becoming-the-norm-in-retail-slip-and-fall-claims-174264.aspx) | 2019-08-01 | Read. The speaker is Rooney Gleason of Argo; his surname matches the GleasonESP vendor, link not checked |
| S16 | [Tort Talk on *Heagy v. Burlington*](https://www.torttalk.com/2023/09/federal-court-finds-spoliation-of-video.html?m=0) | 2023-09-25 | Read. Blog summary, not the opinion |
| S17 | [*Acosta-Romero v. Suiyeng Hung Fong*](https://www.nycourts.gov/reporter/3dseries/2024/2024_05180.htm) | 2024 | Snippet; page returned 403. Case match inferred |
| S18 | [PropertyCasualty360 on NICB](https://www.propertycasualty360.com/amp/2021/01/08/slip-fall-scams-continue-troubling-trend/) | 2021-01-08 | Snippet; article body not available |
| S19 | [Business Insurance](https://www.businessinsurance.com/retailers-wrestle-with-slip-and-fall-risk-management/) | 2018-05-01 | Read |
| S20 | [NICB release](https://insurancenewsnet.com/oarticle/nicb-video-surveillance-pulls-the-rug-out-from-under-phony-slip-and-fall-scams) | 2019-06-06 | Read. Promotes video use |
| S21 | [Walmart annual report, fiscal 2015](https://www.sec.gov/Archives/edgar/data/0000104169/000010416915000011/wmtars-1312015.htm) | 2015 | Snippet. Current limit not found |
| S22 | [Kroger 10-K](https://www.sec.gov/Archives/edgar/data/56873/000155837018002753/kr-20180203x10k.htm) | Year not confirmed | Snippet from a Kroger filing. The fiscal 2024 filing was opened but the passage was not reached |
| S23 | [Kohl's 10-K](https://www.sec.gov/Archives/edgar/data/0000885639/000156459018006671/kss-10k_20180203.htm) | 2018 | Snippet |
| S24 | [RiskLimiter](https://risklimiter.com/about-us) | Undated | Read. Vendor; counts all its products |
| S25 | [Verkada](https://www.verkada.com/solutions/slip-and-fall/) | Undated | Read. Vendor; no outcome data |
| S26 | [Dragonfruit](https://dragonfruit.ai/apps/workplace-safety/ai-agents/liquid-spill-detection) | Undated | Read. Vendor |
| S27 | [CompScience](https://www.compscience.com/retail) | Undated | Read. Vendor |
| S28 | [SeeChange and Ocucon release](https://pressreleases.responsesource.com/newsroom/SeeChangeTechnologiesLTD/release/101407/?print=true) | 2021-06-16 | Read |
| S29 | [iTWire guest piece by Lipsig Law](https://itwire.com/guest-articles/guest-opinion/how-retail-computer-vision-smart-floors-and-iot-cameras-are-changing-the-slip-and-fall-record) | 2026-09-26 | Read. Claimant-side opinion |
| S30 | [Verisk blog](https://www.verisk.com/blog/how-smart-devices-are-providing-the-data-claims-professionals-need/) | Undated | Snippet; body did not load |
| S31 | [Claims Journal on CargoNet](https://www.claimsjournal.com/news/national/2026/01/28/335280.htm) | 2026-01-28 | Read |
| S32 | [OxMaint guide](https://oxmaint.com/industries/fleet-management/freight-claim-management-and-evidence-guide) | 2026-08-24 | Read. Vendor; figures unsourced |
| S33 | [Trucking Dive](https://truckingdive.com/news/estes-express-lines-seeks-to-pay-out-more-in-bonuses-than-damage-claims/828271) | 2026-08-24 | Read. Estes figures given from memory |
| S34 | [Roboflow](https://roboflow.com/ai/dock-loading-verification) | Undated | Snippet. Vendor |
| S35 | [NEXT Insurance](https://www.nextinsurance.com/commercial-property-insurance/edu/food-spoilage-insurance/) | 2025-02-25 | Read. One insurer |
| S36 | [HSB Canada](https://www.munichre.com/hsbcanada/en/hsb-insights/restaurants-equipment-breakdown.en.html) | 2019-07-16 | Read. Examples; currency not stated, may be Canadian dollars |
| S37 | [PropertyCasualty360 on spoilage cover](https://www.propertycasualty360.com/fcs/2012/07/11/spoilage-loss-requires-mechanical-breakdown/) | 2012-07-11 | Snippet. URL match unconfirmed |
| S38 | [ABC7 New York](https://abc7ny.com/post/battery-deaths-injuries-rise-sharply-nyc-2026/20018407/) | 2026 | Snippet. It also reports 401 fires, 248 of them outside; period unclear, URL match unconfirmed |
| S39 | [Insurance Business UK](https://www.insurancebusinessmag.com/uk/news/breaking-news/uk-lithiumion-battery-fires-surge-147-as-ebikes-ignite-insurer-alarm-574847.aspx) | 2026-05-12 | Read. The Erie figure is older and secondary |
| S40 | [Insurance Business Australia](https://www.insurancebusinessmag.com/au/news/breaking-news/ebikes-in-hallways-the-strata-risk-brokers-need-to-raise-before-the-next-claim-572269.aspx) | Date not seen | Snippet. URL match unconfirmed |
| S41 | [Expert Institute](https://expertinstitute.com/expert-witness/slip-and-fall) | Undated | Snippet. Marketing page; URL match unconfirmed |
| W | [Water-loss expansion report](../../reports/2026-12-20-water-loss-expansion.md) and [vectors-and-economics.md](../2026-12-20-water-loss-expansion-notes/vectors-and-economics.md) | 2026-12-20 | Repo research; see its evidence table |
