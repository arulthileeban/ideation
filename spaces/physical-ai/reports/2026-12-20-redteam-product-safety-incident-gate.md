# Red team finds no fatal flaw in the product-safety incident register, but the gap is squeezed from both ends and the market is small: one penalty did rest on unread-style review data, US$79-a-month apps already sell the register for cosmetics, and Axion already holds the large brands' warranty data

- **Space:** Physical AI (scope outside D-003; noted)
- **Date:** 2026-12-20
- **Type:** idea evaluation (red team)
- **Status:** draft

## Summary

- **No fatal flaw found. Verdict: survives with conditions (opinion).** The idea is not killed, and it is not solid. It looks like a small, real niche rather than a large business.
- **The vetter's weakest point is partly repaired.** HSN paid US$16M in 2023 on charges that counted about 650 complaints and 87 injury reports received through online reviews on its own site. A penalty has rested on review text [X01].
- **The gap is narrower than the vetter found.** At the top, Axion (US$37M Series B, December 2025) already ingests warranty, call-centre and customer data at SharkNinja, Newell Brands and Husqvarna. At the bottom, Probata Beauty, Supplement SafetyOps and Moderaigent sell flag-plus-deadline registers for US$49–999 a month. Walmart began pushing customer-reported safety incidents to sellers in August 2026 [X02–X08].
- **Widening the regimes does not help.** Cosmetics and supplements are where the cheap apps already are, the supplement duty attaches only to reports sent to the label address or phone, no MoCRA reporting enforcement was found, and the vehicle regime is structured counts from large makers [X06–X12].
- **The US hook holds; the market is small.** CPSC regained a quorum in September 2026, kept penalising through the gap and the HHS merger is not enacted. But CPSC plans for about 600 firms filing Section 15(b) reports a year, which caps urgent buyers in the hundreds [X13–X18].

## Question

The [vetting report](2026-12-20-vet-product-safety-incident-gate.md) let the idea survive weakly. Is there a fatal flaw it missed: an incumbent, collapsing enforcement, no budget, no channel, or absorption as a feature? If not, what is the sharpest version and what one test would make it solid?

This report extends the vetting; it does not repeat it. Queries and raw findings are in the [working notes](../sources/2026-12-20-redteam-product-safety-incident-gate-notes/notes.md). Model accuracy was out of scope by instruction. No buyer was interviewed and no vendor demo was taken.

## Findings

### 1. Incumbents the vetter missed

| Vendor | What it sells | Threat to the idea | Source |
|---|---|---|---|
| **Axion** (formerly Axion Ray) | AI detection of field quality issues from warranty claims, service records, call-centre and customer data. Named customers include SharkNinja, Newell Brands, Husqvarna, Harley-Davidson, Medtronic. US$37M Series B led by Salesforce Ventures | **High at large brands.** Its site says nothing about safety, recalls, CPSC or regulatory clocks. It already holds the warranty and call-centre feeds; a safety label and a review register would be a feature for it (opinion) | X02, X03 |
| **Probata Beauty** | Gorgias app. Pre-classifies tickets against MoCRA seriousness criteria, drafts the FDA form, tracks the 15-day deadline. US$79 or US$299 a month. Published 2026-10-05 | **High in cosmetics.** Same product shape on the ticket channel, at a price that sets the floor | X04 |
| **Supplement SafetyOps** | Shopify app. Complaint and adverse-event case workspace with deadline tracking, signed decisions and an audit trail. US$49–999 a month. Launched 2026-11-06, no reviews | **High in supplements.** This is "the reviewed record" sold as a US$490–9,990-a-year app | X05 |
| **Moderaigent** | Scans Instagram and Facebook comments for cosmetic adverse events, triages by severity, contacts the consumer, keeps an audit record. No named customers | Medium. Covers one of the idea's wedge channels (social) for cosmetics | X06 |
| **Walmart Marketplace** | From 2026-08-14 notifies sellers in Seller Center when customers report safety incidents, and requires sellers to monitor those notices | **Mixed.** The retailer does the detecting on its own channel. It also hands the seller a dated notice, which raises the need for a reviewed record | X07 |
| **Amazon** | Removes listings on "customer reported safety concerns" and sends a Product Safety Alert within 24 hours. Voice of the Customer shows negative-experience data from returns, reviews and messages, with no safety filter found | Same mixed effect; sellers report getting no specifics | X08 |
| Emplifi | CPG page describes an "Early Warning System" that escalates high-risk keywords on product safety in social listening | Low to medium. Keyword escalation, social only | X09 |
| Registrar Corp, SafetyCall | Adverse-event case management software; a 24/7 adverse-event call centre that says it has handled over 4 million incidents | Low. Case handling after someone reports; no scoring of unread text found | X10 |
| Stethy (update) | Site still lists no consumer-product offering, no Zendesk or Salesforce mention, no price. Roche is the only named customer | Unchanged: one poster, no visible traction | X19 |

- **Nothing found** for UL Solutions, Intertek, SGS, Bureau Veritas, Sedgwick, Medallia, Qualtrics, Sprinklr, Brandwatch, Yogi, Bazaarvoice, PowerReviews, Yotpo, Loop or Narvar selling safety-incident scoring of a brand's customer text. Sedgwick publishes a recall index and runs recalls. Each got one search; this is absence after a light search [X20].
- **Start-ups.** One extended search for funded 2026 start-ups in the durable-goods niche returned none. The new entrants found are the app-store tools above, all in cosmetics and supplements.
- **Reading (opinion).** Nobody sells "score every review, return and warranty note for a CPSA safety incident, with a reviewed register" to durable-goods brands. The gap is real but it is a mid-market gap: above it sits a funded quality platform with the data, below it sit apps that price the register at under US$10,000 a year.

### 2. Enforcement appetite

- **CPSC is not collapsing.**
  - Quorum was lost in 2025 and restored when two commissioners were confirmed in August 2026; the second was sworn in on 2026-09-08. Three of five seats are filled [X13].
  - The proposal to move CPSC into HHS needs Congress to change the statute; no action was found [X13].
  - Headcount fell from about 525–546 to about 445–459 [X14].
  - Penalties continued without a quorum: at least four of US$8.5M or more in 2026 (vetter's Q07–Q10). Fiscal 2025 collections were US$13.25M [X15].
  - Sedgwick counts 2,546 US recalls across all sectors in the first nine months of 2026, up 5.3% [X20].
  - A Senate bill, the CAP Act of 2026, would remove the cap on penalties for a related series of violations. It is a bill only [X16].
- **A penalty has rested on review text.** HSN's 2023 settlement lists what the firm received "via Online Reviews on the HSN website": about 500 complaints of hot water spraying, about 150 of leaks, and 87 reports of injury. The compliance programme it accepted requires systems for "tracking and reviewing claims" and written procedures so information reaches compliance staff "whether or not an injury has been reported" [X01]. The vetter found no case of this kind. The settlement does not say the reviews went unread, so it shows that review text counts as knowledge, not that a gate would have prevented the penalty (opinion).
- **EU.** Germany's revised product-safety law took effect 2026-02-19 and Italy's decree on 2026-05-16, both adding sanctions under the GPSR. A proposed EU Product Act would allow fines up to 6% of turnover. No accident-notification counts or GPSR fines for missed reports were found [X17].
- **Canada.** Health Canada ran mandatory-reporting compliance projects in 2018–2019, 2019–2020 and 2022–2023. No penalty for a missed incident report was found [X18].

### 3. Does widening the regimes strengthen the idea?

| Regime | Firms covered | Incumbent tool | Fined for reports hidden in customer text? | Effect on the idea |
|---|---|---|---|---|
| CPSA §15(b) (US durable goods) | CPSC expects up to 600 filers a year at two reports each; one search summary gives 1,126 reports in fiscal 2026 | None found below Axion | **Yes, once**: HSN [X01] | The wedge |
| MoCRA (US cosmetics) | More than 21,000 active facility registrations; over 1.46 million products listed | Probata, Moderaigent, Registrar Corp, others | No. A May 2026 review found no rise in cosmetics enforcement; FDA can inspect adverse-event records | Crowded and cheap; weak enforcement |
| Supplements (21 U.S.C. 379aa-1) | Not counted | Supplement SafetyOps, SafetyCall | Two warning letters found (2017, 2020) for unreported serious events. The duty attaches to reports received through the label's address or phone; FDA only recommends reporting those from other channels | The legal hook does not reach reviews or social |
| NHTSA Early Warning Reporting | Not counted | No dedicated tool found; Axion sells to vehicle and equipment makers | None found for 2025–2026 | Poor fit: quarterly structured counts from large makers |
| EU GPSR | Not counted | None found | None found | Add-on clock, not a wedge |

Sources: X06, X10–X12, X17, X21, X22.

**Conclusion (opinion).** A multi-regime product looks bigger on a slide and weaker in the market. The FDA regimes are where low-priced entrants already sell the register, and the one regime with a penalty tied to review text and no cheap entrant is the CPSA.

### 4. Buyer and money

- **Price anchors found.**
  - App-store safety registers: US$588–11,988 a year [X04, X05].
  - Dafety: US$8,000 a year (vetter's Q28).
  - Revuze review analytics: directories list a start of US$30,000 a year; another lists US$1,000–2,200 a month tiers [X23].
  - Zendesk custom intents now need the Copilot add-on; an older third-party estimate was about US$50 per agent a month [X24].
  - No price was found for Stethy, Axion, Yogi or pharmacovigilance case intake.
- **Would a brand pay US$20K–100K a year? (opinion)** Only above the app tier, where the buyer has a named product-safety owner and counsel involved. That is the tier Axion sells into. US$20K–40K is defensible against Revuze-level spend; US$100K is not supported by anything found.
- **How many buyers.** CPSC's own planning figure is up to 600 reporting firms a year [X21]. The vetter's 1,500–3,000 estimate of firms with enough volume is not contradicted, but only a few hundred a year have a live reporting event. At US$20K–40K and 300–600 customers, the ceiling is roughly US$6M–24M a year in the US (my arithmetic; an estimate).
- **Who signs.** No new evidence. The HSN, Shimano and Daikin compliance terms all name tracking and review of claims as a required control, which keeps the product-safety or compliance head as the owner [X01].

### 5. Distribution

- **App marketplaces work as shelves.** Probata is listed on Gorgias and Supplement SafetyOps on Shopify, so both stores accept this category [X04, X05]. Neither shows installs or reviews, so they prove listing, not demand.
- **The help desk's own AI is not free.** Zendesk custom intents are generally available but require the Copilot add-on. One comparison describes Gorgias intent detection as a fixed taxonomy. Neither reaches reviews, returns or retailer notices [X24].
- **The wedge channels sit outside the help desk.** Own-site reviews live in review platforms the brand controls. Walmart and Amazon notices arrive in seller portals. A marketplace app in a help desk does not reach either without separate integrations (opinion).

### 6. Fatal-flaw candidates

| Candidate | Result | Why |
|---|---|---|
| Counsel blocks it | **Not shown** | No commentary found advising against monitoring or against AI flags. The search on privilege of AI flags returned nothing on point. Still untested with buyers [X25] |
| Data access is hard | **Partial** | Own-site reviews and help-desk data are the brand's. Amazon review text stays limited (vetter's Q36). Walmart now pushes incidents to sellers [X07] |
| Volume too low at mid-size brands | **Open, and the likeliest kill** | With about 600 filers a year nationally, a mid-size brand may see a handful of true safety items a month. At that volume a person reading a keyword queue may be enough. No volume data was found |
| Insurers or retailers already require it | **Partly true, and it helps** | Walmart requires sellers to monitor its incident notices [X07]. No insurer requirement found |
| It is a feature that will be absorbed | **Likely over time** | Axion from above, help-desk AI and app-store tools from below [X02–X05, X24] |

No single candidate kills the idea today. The combination of low per-brand volume and absorption is what stops it being solid.

### 7. Revised scorecard (changed dimensions only)

| Criterion | Vetter | Red team | Reason |
|---|---|---|---|
| Pain and frequency | 3, medium confidence | **3, confidence raised** | HSN shows review text counted in a US$16M penalty [X01]. CPSC enforcement continued through the quorum gap [X13, X15] |
| Product advantage | 3 | **2** | Axion holds warranty and call-centre data at large consumer brands; app-store tools already sell the register; Walmart detects on its own channel [X02–X07] |
| Acquisition and distribution | U | **2** | App stores accept the category but show no installs; the wedge channels need integrations outside the help desk [X04, X05] |
| Economics | U | **2** | Register apps price at under US$12,000 a year; about 600 filers a year; my ceiling estimate is US$6M–24M [X04, X05, X21, X23] |
| Repeat demand and expansion | U | **2** | The obvious expansion regimes are crowded or a poor legal fit [X06, X10–X12] |

All other rows stand as the vetter scored them. Evidence is desk research dated 2026-12-20; confidence is low on every changed row except pain.

### 8. Verdict and sharpest version

**Verdict: survives with conditions (opinion; the owner decides).** Conditions: the scope decision the vetter flagged, and proof that a mid-size brand has enough flagged volume and enough budget to pay above app-store prices.

**Sharpest version.**

- **Buyer:** the head of product safety or compliance, with the general counsel, at US durable-goods brands and importers with roughly US$50M–1B in sales that sell through their own site and through Walmart or Amazon. Favour categories with heat, battery, juvenile or fitness hazards. This sits below Axion's enterprise customers and above the app tier.
- **Wedge regime:** CPSA §15(b) only, with Canada's two-day clock as an add-on. Leave cosmetics, supplements and vehicles out.
- **Wedge channel:** reviews on the brand's own site, plus incident notices forwarded by retailers and marketplaces. The first has a penalty precedent; the second now arrives as dated notices the seller must monitor [X01, X07].
- **Product:** the reviewed register for those two channels, with the 5-day, 10-day and 24-hour clocks. Tickets come later.

**The one test that would make it solid.** A paid back-test. Offer five brands in that segment a back-test on 12 months of own-site reviews and retailer-forwarded incidents, priced at US$5,000 each, with their counsel approving the register format. Limit: four weeks.

- **Solid:** at least 2 of 5 pay, **and** counsel at both approves a dated register, **and** each back-test surfaces at least one item the safety team says it should have reviewed and did not.
- **Kill:** none pays, **or** counsel refuses the register at 2 or more, **or** the back-tests surface fewer than about 10 real safety items per brand per year (too few to need a machine).
- The vetter's ten calls can be the way to recruit the five.

## Evidence

All sources checked 2026-12-20. "Search summary" means only the search tool's summary of the page was seen. "Read" means the page was fetched and summarised by the fetch tool.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| X01. HSN US$16M settlement: about 500 spraying complaints, about 150 leak complaints and 87 injury reports received "via Online Reviews on the HSN website"; compliance programme requires tracking and reviewing claims | [Federal Register 2023-24900](https://www.govinfo.gov/content/pkg/FR-2023-11-13/html/2023-24900.htm) | 2023-11-13 / 2026-12-20 | Primary; read. Staff charges, no admission; does not say the reviews were unread |
| X02. Axion sells detection of field issues from warranty, service, call-centre and customer data; logos include SharkNinja, Newell Brands, Husqvarna, Harley-Davidson, Medtronic; no mention of safety, recalls or CPSC | [axion.com](https://www.axion.com/) | Undated / 2026-12-20 | Vendor site; read. Logos do not show what each customer uses |
| X03. Axion raised a US$37M Series B led by Salesforce Ventures | [Built In](https://builtin.com/articles/axion-raises-37m-series-b-to-advance-ai-platform-20251217) | 2025-12-17 / 2026-12-20 | Search summary |
| X04. Probata Beauty: Gorgias app, MoCRA pre-classification, form drafting, deadline tracking; US$79 and US$299 a month; published 2026-10-05 | [Gorgias app listing](https://www.gorgias.com/apps/probata-beauty) | 2026-10-05 / 2026-12-20 | Vendor listing; read. No installs or reviews shown |
| X05. Supplement SafetyOps: Shopify app, complaint and adverse-event cases, deadlines, signed decisions, audit trail; US$49–999 a month; launched 2026-11-06; 0 reviews | [Shopify app listing](https://apps.shopify.com/supplement-safetyops) | 2026-11-06 / 2026-12-20 | Vendor listing; read |
| X06. Moderaigent scans Instagram and Facebook for cosmetic adverse events, triages, contacts consumers, keeps an audit record; no named customers; says supplements also carry a 15-business-day deadline | [moderaigent.com](https://www.moderaigent.com/mocra-compliance/) | 2026 / 2026-12-20 | Vendor site; read. Company size unknown |
| X07. Walmart Marketplace: from 2026-08-14 sellers are notified in Seller Center of customer-reported safety incidents and must monitor them | [Sellers Ask Sellers forum post quoting Walmart](https://sellersasksellers.com/t/important-update-to-our-safety-incident-reporting-policy/7430) | 2026-08-12 / 2026-12-20 | Forum repost; read. **No official Walmart page found** |
| X08. Amazon removes listings on customer-reported safety concerns and sends a Product Safety Alert within 24 hours; Voice of the Customer draws on returns, reviews and messages | [Amazon seller policy](https://sellercentral.amazon.com/help/hub/reference/external/GRD4EMBNNW3P47GH); [Seller forum thread](https://sellercentral-europe.amazon.com/seller-forums/discussions/t/5bf28515-c94a-4f82-a2af-ceb7ce9025d4) | Undated / 2026-12-20 | Search summary; forum posts are anecdotal |
| X09. Emplifi CPG "Early Warning System" escalates high-risk product-safety keywords in social listening | [Emplifi CPG page](https://emplifi.io/solutions/industries/cpg) | Undated / 2026-12-20 | Search summary; vendor claim |
| X10. Registrar Corp sells adverse-event management software for cosmetics; SafetyCall runs an adverse-event call centre for consumer products, cosmetics and supplements, over 4 million incidents | [Cosmetics & Toiletries](https://www.cosmeticsandtoiletries.com/news/companies/news/22915578/registrar-corp-meeting-5-mocra-mandates-for-adverse-event-reporting-registrar-corp-launches-new-tool); [CRN profile](https://crnusa.org/associate-member-spotlight-connect-safetycall-leaders-adverse-event-management) | Undated / 2026-12-20 | Search summary; Registrar Corp page returned 403 |
| X11. MoCRA: more than 21,000 active facility registrations; over 1.46 million products listed; no rise in cosmetics enforcement highlighted as of May 2026; FDA can access adverse-event records in inspections | [Duane Morris](https://www.duanemorris.com/alerts/fda_makes_cosmetic_facility_registration_data_public_through_new_portal_1226.html); [Kelley Drye](https://www.kelleydrye.com/viewpoints/blogs/ad-law-access/fda-signals-increased-cosmetics-oversight-through-mocra-implementation-and-other-regulatory-efforts); [FDA draft guidance notice](https://www.fda.gov/cosmetics/cosmetics-news-events/fda-issues-draft-guidance-industry-fda-records-access-authority-cosmetics-products) | 2026-12-15; 2026-05; 2026-01-21 / 2026-12-20 | Search summary; product count year not stated |
| X12. Supplements: the 15-business-day duty covers reports received through the label address or phone; FDA recommends reporting others; warning letters to ProSupps (2017) and Market America (2020) cite unreported serious events | [FDA guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/guidance-industry-questions-and-answers-regarding-adverse-event-reporting-and-recordkeeping-dietary); [ProSupps letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/prosupps-usa-llc-505396-02032017); [Market America letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/market-america-inc-588959-02122020) | 2017; 2020 / 2026-12-20 | Search summary; letters not opened |
| X13. CPSC quorum restored by two confirmations in August 2026, second commissioner sworn in 2026-09-08; HHS transfer needs statutory change, no action found | [CPSC release](https://www.cpsc.gov/Newsroom/News-Releases/2026/US-Consumer-Product-Safety-Commission-Welcomes-Commissioners-Sessions-and-Lorenze-Restoring-Commission-Quorum); [Husch Blackwell](https://www.productlawperspective.com/2026/08/new-era-cpsc-regains-quorum-as-senate-confirms-two-new-commissioners/) | 2026-08 to 09 / 2026-12-20 | Search summary; sources differ on when quorum was lost |
| X14. CPSC headcount fell from 525 to 445 (Inspector General); budget request of 459 against about 545 in fiscal 2024 | [CPSC OIG challenges report](https://www.oversight.gov/sites/default/files/documents/reports/2026-01/CPSC%20Management%20and%20Performance%20Challenges%20for%20Fiscal%20Year%202026.pdf); [Arnold & Porter desk reference](https://www.arnoldporter.com/en/perspectives/advisories/2026/04/cpsc-notification-requirements) | 2026-01; 2026-04 / 2026-12-20 | Search summary; PDF fetched but not readable |
| X15. CPSC collected US$13.25M in civil penalties in fiscal 2025 | [CPSC FY2025 Agency Financial Report](https://www.cpsc.gov/s3fs-public/CPSC_FY_%202025_Final_%20AFR__Print%20Version.pdf?VersionId=aAQoXNlnQ9hv9ALBUO3uHoSF8BtKn.h.) | 2025 / 2026-12-20 | Search summary; collections, not settlements agreed |
| X16. CAP Act of 2026 would strike the cap on penalties for a series of violations | [Senate one-pager](https://www.welch.senate.gov/wp-content/uploads/2026/08/20260804-CAP-Act-One-Pager-2.pdf) | 2026-08-04 / 2026-12-20 | Search summary; bill, not law |
| X17. Germany's revised product-safety law in force 2026-02-19; Italy's decree in force 2026-05-16; proposed EU Product Act with fines up to 6% of turnover | [Baker McKenzie](https://www.bakermckenzie.com/en/insight/publications/2026/03/germany-aligns-product-safety-law-with-eu-gpsr); [Jones Day](https://www.jonesday.com/en/insights/2026/06/italy-tightens-enforcement-under-the-eu-general-product-safety-regulation); [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2026/12/the-eu-product-act-modernized-rules-for-market-access) | 2026-03; 2026-06; 2026-12-16 / 2026-12-20 | Search summary; no notification counts or fines found |
| X18. Health Canada ran mandatory-reporting compliance projects in 2018–2019, 2019–2020 and 2022–2023 | [Health Canada 2022–2023 project](https://www.canada.ca/en/health-canada/services/consumer-product-safety/reports-publications/industry-professionals/enforcement-summary-report/compliance-verification-project-2022-2023-mandatory-incident-reporting.html) | 2023 / 2026-12-20 | Search summary; no penalty data found |
| X19. Stethy site lists no consumer-product offering, no price, no Zendesk or Salesforce mention; Roche is the only named customer | [stethy.co](https://stethy.co/) | Undated / 2026-12-20 | Vendor site; read |
| X20. Sedgwick: 2,546 US recalls across sectors in the first nine months of 2026, up 5.3%; no monitoring product found for Sedgwick, the testing firms, or the review and survey vendors | [Sedgwick release](https://www.sedgwick.com/press-release/u-s-records-27-increase-in-recalled-products-in-q1-2026/); [UL recall-risk article](https://www.ul.com/insights/heading-recall-risk) | 2026 / 2026-12-20 | Search summary; absence after one search per vendor group; the nine-month figure came from a later Sedgwick item in the same results |
| X21. CPSC expects up to 600 respondents a year filing two Section 15(b) reports each; 1,126 reports received in fiscal 2026 | [Federal Register 2026-25812, Justia mirror](https://regulations.justia.com/regulations/fedreg/2026/12/18/2026-25812.html) | 2026-12-18 / 2026-12-20 | **Search summary only**; page returned 403; the sentence naming the number of firms was cut off |
| X22. NHTSA Early Warning Reporting requires quarterly aggregate, death-and-injury and field-report submissions from vehicle and equipment makers; penalties up to US$27,874 a day | [NHTSA EWR page](https://www.nhtsa.gov/vehicle-manufacturers/early-warning-reporting); [Foley](https://www.foley.com/insights/publications/2026/12/autonomous-vehicles-and-advanced-driver-assistance-systems-nhtsa-safety-regulation/) | 2026 / 2026-12-20 | Search summary; no vendor or filer count found; penalty figure is general to NHTSA |
| X23. Revuze listed from US$30,000 a year on directories; another site lists US$1,000–2,200 a month | [Software Advice](https://www.softwareadvice.com/bi/revuze-profile/); [PricingSaaS](https://pricingsaas.com/companies/revuze) | 2026 / 2026-12-20 | Search summary; third-party listings conflict |
| X24. Zendesk custom intents are generally available and require the Copilot add-on; "Intent" renamed "Topic" on 2026-06-11; Gorgias intent detection described as a fixed taxonomy | [Zendesk announcement](https://support.zendesk.com/hc/en-us/articles/9882930657050-Announcing-custom-intent-categories-for-intelligent-triage); [Zendesk triage update](https://support.zendesk.com/hc/en-us/articles/10879634516762-Announcing-intelligent-triage-that-s-simpler-to-start-scale-and-manage); [eesel guide](https://www.eesel.ai/blog/ai-ticket-tagging-for-ecommerce) | 2025–2026 / 2026-12-20 | Search summary; add-on price not confirmed; Gorgias claim is from a competitor's blog |
| X25. No source found on privilege or discoverability of AI safety flags over customer complaints | [K&L Gates on AI product liability](https://www.klgates.com/AI-Product-Liability-The-Next-Wave-of-Litigation-3-27-2026) | 2026-03-27 / 2026-12-20 | Search summary; nearest result, not on point. Absence after one search |

## Implications

- The vetter's "not shown" on payer pain should move to "shown once": HSN ties a penalty to review text. Lead the pitch with that case rather than the 2026 penalties.
- Drop the multi-regime framing. Cosmetics and supplements already have cheap register apps.
- The idea is a mid-market niche with a US ceiling I estimate at US$6M–24M a year. Whether that is worth a scope decision is the owner's call.
- The next step, if any, is the paid back-test in section 8, recruited through the vetter's ten calls.

## Open questions

- How many true safety items does a mid-size durable-goods brand see per year across reviews and retailer notices? This decides whether a machine is needed.
- Does Axion sell, or plan, a safety or CPSC module? Its site is silent.
- What does the Walmart notice contain, and is there an official policy page?
- How many firms filed the 1,126 fiscal-2026 reports? The notice blocked fetching again.
- Will counsel approve a dated register? Still untested.
- Do Probata or Supplement SafetyOps have any paying customers?
