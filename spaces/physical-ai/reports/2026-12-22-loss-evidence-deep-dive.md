# Idea 1 should change before anyone builds it: sell preserved evidence to operators that carry their own losses, not leak verdicts to insurers

- **Space:** physical-ai ([idea 1](../../../POTENTIAL-IDEAS.md), loss evidence layer)
- **Date:** 2026-12-22
- **Type:** idea evaluation
- **Status:** draft

**Desk research only: no buyer interviews, vendor demos or device tests. Sizes and scores are estimates or opinion. Nothing here is legal advice. This report corrects parts of the [2026-12-20 water-loss expansion](2026-12-20-water-loss-expansion.md).**

## Summary

- **Recommendation (opinion): change and test, do not build yet.** The problem is real, but no version of the product has a proven buyer.
- **Water from existing sensors is too thin to open with.** Roughly 2% of apartment, 5% of builders'-risk and 1.5% of commercial water claims would have adequate data (low-confidence estimates) [D01]. No sensor proves cause by itself.
- **Slip-and-fall has stronger evidence of need, but a crowded field.** Timing decides cases and cameras are usually in place. Verkada already produces the incident PDF, and several vendors work on existing cameras [D05, D06, D09, D10].
- **Sell a record, not a verdict.** Dated utility records helped an insurer win in 2025. Testimony built on a proprietary report was barred in 2021 [D02, D03].
- **Start with the buyer, not the peril.** Operators with large deductibles or self-insurance hold the data, lose the money first and are there before evidence disappears. Twelve calls should decide which claim type comes first.

## Question

Four unknowns could kill or redirect idea 1:

1. Is water the right first peril, or only the first one we researched?
2. Will the record be trusted, paid for and shared?
3. Can existing sensors prove when and why a leak started?
4. Who signs, from what budget and at what price?

## Findings

### 1. What changed from the 2026-12-20 view

| Earlier view | Now | Why |
|---|---|---|
| Water is the opening peril | Open question; slip-and-fall is at least as strong | Slip-and-fall scored 28 of 35 and water 23. Doubling two criteria makes it a tie, so the order is fragile [D04] |
| Sell a cause and onset verdict | Sell a timeline of what is known, what is missing and how sure it is | Sensors bracket onset at best, and secret methods fail in court [D01, D03] |
| Read the insured's existing sensors | Works for few water claims | Leak pucks record when water arrived, not when the leak began [D01] |
| Insurers and MGAs buy first | Operators that carry their own losses buy first (hypothesis) | They hold the data and act before an adjuster arrives [D11] |
| Nobody sells a signed record | Still true for leak onset; signing itself is becoming common | Truepic now sells authenticated photos and video inside Verisk ClaimSearch [D12] |

### 2. Which peril first

Full comparison: [peril-comparison.md](../sources/2026-12-22-loss-evidence-deep-dive-notes/peril-comparison.md).

| | Slip-and-fall | Water |
|---|---|---|
| **Proof that timing matters** | Strong. In *Cruz v. Costco*, 28 minutes of video without a spill or cleanup before the fall helped reverse Costco's win [D05] | Real but thin. One case found where dated records decided a leak claim [D02] |
| **Disputed money** | About 8% of retail liability claims are litigated, taking about 70% of dollars (2019, all liability, not only slips) [D06] | Florida 2025: 11% of accidental water claims litigated [D07]. Nothing found for commercial water nationally |
| **Data on site** | Cameras usually present (opinion) | Logged water flow rarely present [D01] |
| **Who pays** | Large chains self-insure; insurers for smaller sites [D08] | Insurer above the deductible, owner below it |
| **Competition** | Verkada, RiskLimiter, Dragonfruit; Actuate, Spot AI and others on existing cameras [D09, D10] | No direct seller of onset records found; Wint and LeakBot hold the best data and could add it |
| **Worst risk** | It may already be a camera feature | Too few claims have usable data |

Freight damage, spoilage and battery fire ranked lower. Their data was thin, so treat that as "not shown", not "ruled out".

### 3. Will it be trusted, paid for and shared?

- **Trusted: yes for plain records, doubtful for automated verdicts.**
  - In *Croxdale v. Travelers*, roughly monthly water-use records plus an engineer dated a leak to more than four weeks. The insurer won, including on bad faith. The homeowners offered no evidence against the date [D02].
  - **The same case shows a cheap substitute:** utility bills and one engineer were enough.
  - In *Hernandez v. Citizens*, wind-speed testimony was barred because the expert could not explain or verify the report's proprietary method [D03]. It is one trial-court order.
- **Paid for: unproven.** Nobody was found buying a water onset record per claim. Price anchors are low: US$10–40 for an automated hail report and US$509 for a written one [D13].
- **Shared: only if agreed before the loss.** After a loss, an owner has little reason to hand over logs that could defeat their own claim. Working precedents trade a discount or better terms for access up front [D14].
- **Interests line up best against an outsider (opinion).** That means an injured claimant's lawyer in slip-and-fall, or the plumber or part maker in water. They clash on "sudden or gradual".

### 4. What water sensors can prove

- **Feasible:** burst supply lines where flow was logged on that pipe, monitored construction sites, and "more or less than 14 days" for larger continuous leaks.
- **Not feasible:** most drain, roof, toilet-seal and condensate leaks, slow pinholes, and naming the failed part.
- **Even a fully instrumented apartment building** reaches only about 25% of claims (range 10–54%, estimate) [D01].

### 5. Buyer and money

- **First buyer (hypothesis):** multi-site operators with their own claims or risk lead and a large deductible or self-insured retention. That covers apartment owners, regional grocers, restaurants and hotels.
  - These operators can face both water and slip-and-fall losses, so one buyer could support more than one module (opinion). Apartment slip-and-fall losses were not sized.
- **Price to test:** US$500 per disputed file. A trade article calls a US$1,000 expert sensible on a US$25,000 claim but not on a US$2,500 one [D15].
- **Per-record water revenue does not scale on existing sensors (estimate):**
  - 20,000 water claims × 10% disputed × 4% with data = 80 records, or US$40,000 a year at US$500.
  - US$1M a year would need about 39 owners of 30,000 units each [D11].
- **A bigger business needs** a standing fee per site, or a record built from ordinary sources: video, work orders, photos, access logs and meters.

### 6. The revised product (hypothesis)

**When an incident happens, freeze everything that proves what happened before it is overwritten.**

1. Staff report an incident, or an alert fires.
2. The system saves video, sensor data, inspection logs, work orders and photos across whatever systems the site has.
3. It produces one timeline that states the facts, the gaps and the uncertainty. It gives no opinion on fault or coverage.
4. A named human expert or the operator's lawyer draws the conclusions.

**What could make it different:** it works across vendors and joins video with maintenance and inspection records. **We have not shown that buyers want this**, or that claims software and camera platforms do not already do enough.

**Legal caution:** the record can hurt the operator. Whether it should run through the operator's lawyer needs legal advice.

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| D01. Water claims with adequate data: apartments 2% (0.4–8%), builders' risk 5% (1–16%), commercial 1.5% (0.3–6%); instrumented building about 25% (10–54%); limits by sensor and leak type | [technical-feasibility.md](../sources/2026-12-22-loss-evidence-deep-dive-notes/technical-feasibility.md) §1, §2, §5 | 2026-12-22 / 2026-12-22 | **Estimate**, low confidence; most inputs assumed. The sensor matrix is engineering judgement |
| D02. *Croxdale v. Travelers*: utility records covering roughly monthly periods, plus an engineer, dated the leak to on or before 2022-01-12; insurer won summary judgment, including on bad faith; plaintiffs offered no contrary evidence | [Opinion (PDF)](https://www.propertyinsurancecoveragelaw.com/wp-content/uploads/2026/11/Croxdale-v.-Travelers.pdf) | 2025-06-23 / 2026-12-22 | Court opinion; key passages re-checked in the text. Homeowner claim; appeal status not checked |
| D03. *Hernandez v. Citizens*: wind-speed testimony barred because the CoreLogic report's proprietary method could not be verified | [Order (PDF)](https://www.propertyinsurancecoveragelaw.com/wp-content/uploads/2023/11/ivette-hernandez-v-citizens.pdf) | 2021-03-24 / 2026-12-22 | Trial-court order; key passages re-checked. Not binding elsewhere |
| D04. Peril scores: slip 28, water 23, freight 17, spoilage 16, battery fire 16 of 35; slip and water tie at 32 when two criteria are doubled | [peril-comparison.md](../sources/2026-12-22-loss-evidence-deep-dive-notes/peril-comparison.md) | 2026-12-22 / 2026-12-22 | **Opinion** scores; totals re-added |
| D05. *Cruz v. Costco*: summary judgment for Costco reversed; no spill or cleanup in the 28 minutes of video before the fall | [7th Cir. No. 24-1843](https://caselaw.findlaw.com/court/us-7th-circuit/117188344.html) | 2025-04-21 / 2026-12-22 | Court opinion, re-checked. The court called the video "not conclusive proof" |
| D06. Retail general liability: about 8% of claims litigated; litigated claims take about 70% of loss and legal dollars; US$65,800 versus US$2,500 average | [Aon 2019 Retail Benchmark (PDF)](https://www.aon.com/getmedia/a45a2094-4e94-4ec6-8633-306f761b9ad3/2019-Retail-Benchmark-Report-Executive-Summary.aspx) | 2019-12 / 2026-12-22 | Broker benchmark, re-checked. Old; the slip-and-fall share is not given |
| D07. Florida 2025: 73,638 accidental water-discharge claims closed, 11.04% litigated | [Florida OIR (PDF)](https://floir.gov/docs-sf/default-source/property-and-casualty/stability-unit-reports/july-2026-isu-report.pdf) | 2026-07 / 2026-12-22 | Regulator data, read by the research agent. Residential insurers; Florida is unusually litigious |
| D08. Walmart funds general liability "predominantly through self-insurance"; about US$0.9B higher US claims expense in fiscal 2026 | [Walmart 10-K](https://www.sec.gov/Archives/edgar/data/104169/000010416926000055/wmt-20260131.htm) | FY ended 2026-01-31 / 2026-12-22 | Filing. Self-insurance wording confirmed; the US$0.9B was seen through a page summary. Not split by cause |
| D09. Verkada archives detected falls and generates a PDF with clips, timestamps and audit logs | [Verkada](https://www.verkada.com/solutions/slip-and-fall/) | Undated / 2026-12-22 | Vendor page, re-checked. Does not say whether other makers' cameras work |
| D10. Fall detection on existing cameras: Actuate, Spot AI | [Actuate](https://actuate.ai/slip-and-fall); [Spot AI](https://www.spot.ai/blog/video-intelligence-reduces-slips-trips-falls-retail) | Undated / 2026-12-22 | Vendor claims; search summary only. RiskLimiter and Dragonfruit are in the peril notes |
| D11. Operator-first buyer case; per-customer arithmetic; 23 target organisations | [buyer-and-workflow.md](../sources/2026-12-22-loss-evidence-deep-dive-notes/buyer-and-workflow.md) §4, §5, §7 | 2026-12-22 / 2026-12-22 | **Opinion and estimate.** Several target roles rest on snippets. Fairstead's posting, re-checked, lists water as one property peril among several, not a core focus as the notes say |
| D12. Truepic authenticates photos and video from Verisk ClaimSearch; "available now to all carriers" | [Press release copy](https://www.financialcontent.com/article/gnwcq-2026-9-29-truepic-brings-verified-visual-evidence-to-verisks-claimsearch-workflow) | 2026-09-29 / 2026-12-22 | Vendor claim, re-checked. Truepic's partner page still said "coming soon" (snippet) |
| D13. Hail report prices: US$9.95; US$40 automated; US$509 written forensic | [Hail Point](https://www.hailpoint.com/report.php); [AnythingWeather](https://store.anythingweather.com/hailfacts) | Undated / 2026-12-22 | Vendor prices, read by the research agent |
| D14. Dashcam and telematics precedents trade money or free devices for access; no insurer found promising not to use sensor data against the insured | [evidence-acceptance.md](../sources/2026-12-22-loss-evidence-deep-dive-notes/evidence-acceptance.md) §1, §3 | 2026-12-22 / 2026-12-22 | Desk research plus **opinion** |
| D15. A US$1,000 expert does not make sense on a US$2,500 claim but does on a viable US$25,000 one | [Risk Management Magazine](https://www.rmmagazine.com/articles/article/2021/10/27/how-to-subrogate-claims-in-your-self-insured-retention) | 2021-10-27 / 2026-12-22 | Trade article, re-checked; an illustration about faulty products |

## Implications

### Options

- **(a) Run 12 buyer calls, then choose the first claim type (recommended).** It costs little and tests the biggest unknown: whether anyone pays.
- **(b) Commit to slip-and-fall now.** This has the best evidence of need, but we would enter a crowded field without knowing what is missing.
- **(c) Commit to construction-site water.** This is the most feasible water niche and has a ready partner type in sensor-carrying MGAs. It is narrow, and Wint could do it itself.

### Call plan

| Group | Calls | Who |
|---|---|---|
| Apartment owner-operators | 4 | Head of claims or risk |
| Regional grocers, restaurants, hotels | 4 | Risk or liability claims manager |
| Claims administrators or MGAs | 2 | Claims lead |
| Recovery law firm; forensic engineering firm | 2 | Partner; practice lead |

**Ask, in this order. Do not name a peril or describe the product before question 6.**

1. Which types of claim do you most often lose, or overpay, because you couldn't prove what happened?
2. Take the most recent one. What happened, step by step?
3. What evidence did you look for and not have? When was it lost?
4. Who did you hire, what did it cost, and whose budget paid?
5. How many like that in the last 12 months?
6. Do your camera, claims or maintenance systems already save this for you? Where do they fall short?
7. Has a recording or log ever hurt your side? Would your lawyer want this record to exist?
8. Can we rebuild the timeline for two or three closed files, with names removed?
9. If that is useful, who would approve US$500 a file?

**Decision rules (opinion; a small sample shows direction, not proof):**

| Signal | Go | Stop or change |
|---|---|---|
| Same claim type named first, unprompted | 5 or more of 12: that is the first module | No type above 2: no clear wedge |
| Real case in the last year where missing evidence changed the result | 7 or more | 3 or fewer: evidence is not the problem |
| Current tools already preserve enough | 4 or fewer | 8 or more: it is a feature, not a company |
| Will share closed files | 4 or more | 1 or none |
| Will pay about US$500 a file, or names the approver and a date | 2 or more | **None: stop idea 1 in this form** |

Results between the two columns mean more calls, not a go. The longer guide and named organisations are in the [buyer notes](../sources/2026-12-22-loss-evidence-deep-dive-notes/buyer-and-workflow.md).

**Next after the calls:** rebuild timelines by hand for 5–10 closed files. Write no software until someone pays for one. Run the leak bench test only if water wins.

## Open questions

- Does anyone already sell a cross-vendor incident evidence record? Slip-and-fall competitors got only a shallow check here.
- What share of retail liability cost is slip-and-fall, and how large is it for apartments?
- Does better evidence lower payouts? No independent study was found.
- How often are outside experts hired on water or slip-and-fall claims?
- Would defence lawyers support or block a record that can be used against their client?
