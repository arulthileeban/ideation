# FSMA 204 and supplier-certificate triage does not survive vetting: incumbents already read certificates against specs with hosted models, the check is a rule once the values are extracted, and neither regulation is hurting the buyer today

- **Space:** Physical AI (scope fit assessed in section 9; it does not fit)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: do not add (opinion).** The idea fails two of the three tests. Incumbents already make the decision, and no payer was found losing money or failing audits over it today.
- **The gap is occupied at both ends of the market.** TraceGains has shipped AI extraction of certificates of analysis (COAs) with automatic spec comparison since March 2025, built on OpenAI, to a base of 1,500 clients. Ioni sells extraction plus spec matching from US$199 a month. Waystation already sells the "inbox-first, no supplier portal" wedge [F01–F06].
- **The regulatory hooks are weaker than claimed.**
  - FSMA 204 covers only foods on the Food Traceability List and allows paper records. Its 2028 extension is still a proposal, Congress bars enforcement before 2028-07-20, and FDA is discussing looser lot-code rules [F09–F14].
  - The "2026-10-28 warning letter" could not be found. The nearest matches are drug-manufacturing letters, and they fault firms for not testing, not for misreading a PDF [F15–F18].
- **The local-model reason has no support.** The market leader runs on a hosted OpenAI model and no vendor found offers on-premise deployment. No buyer objection to hosted models was found [F01, F04, F23].
- **Kev is a poor fit for the task (opinion).** Reading a scanned certificate is an extraction problem that a text-only model cannot do. Once the values are out, "result within limit" and "certificate not expired" are rules, and Kev is weak on dates [F24].

## Question

Does a fine-tuned Kev decision model that triages emailed supplier documents have a buyer, a gap against incumbents and a reason to run locally? The model would flag COA results missing or out of spec, name the FSMA 204 Critical Tracking Event a document represents, and flag lot or quantity mismatches. Does the idea fit the repo's active scope?

The idea is opportunity 2 in the [Gemini output](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md), summarised in the [Gemini Kev opportunities report](2026-12-20-gemini-kev-opportunities.md). Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-fsma-coa-triage-notes/notes.md). No buyers were interviewed, no vendor demo was taken and no model was run.

## Findings

### 1. Incumbents already extract COA values and check them against specs

| Vendor | What it ships | Model and hosting | Price | Source |
|---|---|---|---|---|
| TraceGains (Intelligent Document Processing, launched 2025-03-25) | Reads non-standard COA layouts without templates, recognises supplier, item and multiple lots, "automatically reviews inbound COAs against required specifications" and flags issues. Users review extracted data or "enable full automation" | "Built on OpenAI's foundation model" | Not published | F01, F02 |
| Ioni (Ingredients Intelligence) | "Extracts key data from CoAs and certificates"; results "matched against your specifications in real time". Aimed at plants with 10–100 employees | "Fully encrypted cloud environment"; model not named | From US$199 a month | F04 |
| Waystation | Ingests supplier documents "your team is already receiving by email"; captures lot codes from COAs and quantities from purchase orders and bills of lading for FSMA 204. "No supplier behavior change. No portal rollout." | Not stated | Not published | F05 |
| Cognitio Labs (CoAsync, Y Combinator launch) | Ingests supplier documents, extracts lab data, validates specs, drafts COAs | Not stated | Not published | F06 |
| Trustwell FoodLogiQ | Dedicated COA document type with property tables, acceptable values and colour-coded out-of-spec flags. No AI extraction mentioned | Not stated | Not published | F03 |
| FoodReady | "Supplier COAs are automatically requested and verified"; FSMA 204 lot genealogy and sortable export | Not stated | By quote | F07 |
| ReposiTrak, SmartFoodSafe | Automated COA handling (2021 release); "automated COA validation" | — | ReposiTrak suppliers from US$59 a month | F08 (search snippets) |

- A vendor-neutral directory lists 38 food-compliance vendors. Trustwell, iTradeNetwork, ReposiTrak, Icicle and FoodReady all claim FSMA 204 record capture and the sortable spreadsheet export [F08].
- Nothing was found on AI COA review at SafetyChain, Redzone, Icicle or iTradeNetwork, and nothing at all on Certivo, Ecolab or Intertek for this workflow. That is absence after a few searches, not proof.
- **What is left for a new entrant (opinion):** nothing in the feature list. Gemini's claimed wedge, an inbox-first layer over emailed attachments, is Waystation's stated product. Its claimed gap, layouts that break OCR templates, is the problem TraceGains says it solved in 2025.

### 2. What FSMA 204 actually requires

- **Who.** The rule applies to "persons who manufacture, process, pack, or hold foods that appear on the list" [F09]. The Food Traceability List covers named foods such as certain cheeses, shell eggs, nut butters, leafy greens and seafood. A food that contains a listed food is covered only if the listed ingredient "remains in the same form (e.g., fresh)" [F10].
- **Kill-step exemption.** Food that a firm subjects to a kill step is exempt, provided the firm keeps the receiving record and a record of the kill step [F09]. Many cooked or pasteurised products fall here (opinion), which shrinks the buyer set among manufacturers and co-packers.
- **What to keep.** At receiving, eight data elements per lot: traceability lot code, quantity, product description, previous source, receiving location, date, lot-code source, and reference document type and number [F09]. This is field extraction, not judgement (opinion).
- **Format.** Records may be paper or electronic. A firm does not need a single set of records. The electronic sortable spreadsheet is owed within 24 hours only when FDA asks during an outbreak, recall or similar threat, and firms with food sales up to US$1 million are excused from it [F09, F10].
- **Date.** The original compliance date was 2026-01-20. FDA *proposed* a 30-month extension on 2025-08-07. FDA's own page, current as of 2026-11-04, still says "proposed", and a 2026-10-23 review says it has not been finalised [F10, F11].
- **Enforcement.** Section 780 of Public Law 119-37 bars FDA from spending to administer or enforce the rule before 2028-07-20. The House-passed fiscal 2027 bill carries the same bar [F11, F12].
- **Direction of travel.** FDA held a public meeting on 2026-11-06 on lot-level flexibilities, including "reasonable range" and inferred lot codes. In October 2026 it drafted enforcement discretion for small retailers and restaurants [F10, F11]. The risk is further loosening, not tightening (opinion).
- **Consequence.** No firm can fail a FSMA 204 inspection before mid-2028. The "24-hour test" is a future obligation, and incumbents already sell the export for it [F08].

### 3. The warning letter and what FDA cites on supplier COAs

- **The 2026-10-28 letter was not found.** Gemini's link is the news index of gmp-compliance.org, a pharmaceutical GMP site. The nearest items are:
  - a letter dated 2026-10-26 to Guangdong Bangze Medicine, an over-the-counter drug maker, under 21 CFR 210 and 211 [F15];
  - a letter dated 2026-09-02 to TCI Co., also a drug facility, summarised on 2026-10-21 [F16].
  - Neither concerns food.
- **What these letters fault.** The drug letters say the firm relied on supplier COAs "without establishing the reliability" of the supplier's analyses, under 21 CFR 211.84(d). The remedy is testing and supplier qualification [F15–F17]. A tool that reads the certificate more carefully does not cure it (opinion).
- **Dietary supplements.** 21 CFR 111.75(a)(2)(ii) lets a manufacturer rely on a supplier's COA only if it first confirms the supplier's test results, re-confirms them periodically and has quality control approve the qualification [F19]. A 2022 supplement letter cites this section because the firm "never conducted" its own tests [F18]. One secondary summary counts 265 citations of 111.75 (search snippet; period not seen) [F18].
- **Conventional food.** 21 CFR 117 Subpart G does not mention certificates of analysis. It requires verification activities: onsite audits, sampling and testing, review of the supplier's food safety records, or other activities. Where the hazard is serious, the default is an annual onsite audit [F20]. No 2026 food-facility warning letter citing the supply-chain program was found in three searches. The supplier-verification letters found were to importers, and eight of ten cited having no verification program at all for some or all foods [F21].
- **Penalties.** Letters threaten "seizure and injunction"; importer letters threaten refusal of admission or detention without physical examination [F17, F21]. No fines attach to a warning letter itself.

### 4. Is COA review painful?

Every figure found comes from a vendor.

- Cognitio Labs reports one unnamed manufacturer going from 8 hours a week on COA processing to under 1 hour [F06].
- TraceGains says COAs are processed "in seconds instead of minutes" and that large brands handle thousands a month [F01, F02].
- A Trustwell LinkedIn poll: 80% of respondents called manual document review the biggest bottleneck in COA management. The sample size is not given [F03].
- Practitioner forum threads surfaced in search are about getting COAs out of suppliers, not about reading them (search snippets; the forum blocked fetching) [F22].
- **Estimate (mine):** 8 hours a week at an assumed loaded cost of US$35 an hour is about US$14,000 a year per plant. That fits Ioni's US$199 a month and is small next to an enterprise contract.
- No independent measure of hours per week, COAs per week or suppliers per plant was found. Gemini's "80+ suppliers and 300+ ingredients" was not verified.

### 5. Allergens are the wrong hook

- The allergen share of recalls is roughly right. Published tallies run from 39% to about 45%, depending on the dataset [F25].
- The cause is mostly labelling. A study of FDA recalls in fiscal 2013–2019 found labelling errors behind 71.1% of major-allergen recalls with a known root cause (search snippet) [F25].
- A check of supplier COAs does not address wrong labels or packaging mix-ups (opinion). COAs typically report microbiological and chemical results for a lot; allergen status usually sits in supplier allergen statements and spec sheets (opinion from general knowledge, not sourced here).

### 6. The local-model reason

- TraceGains built its COA product on OpenAI and markets it to a base that it says includes more than half of the top 100 food and beverage manufacturers [F01].
- Ioni describes an encrypted cloud. No vendor found offers on-premise or open-weights deployment, and none advertises it as a selling point [F04, F23].
- Industry surveys found in search discuss data readiness and skills as AI blockers, not confidentiality of formulations (search snippet) [F23].
- A COA shows test results for a supplier's lot. It does not show the buyer's formulation or prices (opinion). Purchase orders do show prices, but they already travel by cloud email.
- **Conclusion (opinion):** a cloud product with a hosted model is what this market buys. "Single-tenant, no data leaves" might help in a security questionnaire; nothing shows it wins a deal.

### 7. Liability and the human in the loop

- For conventional food, records of supplier and supply-chain verification must be reviewed "by (or under the oversight of)" a preventive controls qualified individual, within a reasonable time [F20].
- For supplements, quality control must approve supplier qualification [F19].
- TraceGains nonetheless offers full automation as an option [F01, F02], so vendors do let a machine pass a certificate. No false-pass rate has been published by anyone.
- The UK Food Standards Agency's Science Council says AI should support and not replace human judgement in safety-critical food decisions (search snippet) [F26].
- **Effect on the idea (opinion):** the human stays for exceptions and sign-off, and the saving is in typing and matching. That saving is real but is what incumbents already sell.

### 8. Labels and model fit

- **Rejects are rare.** One TraceGains customer is reported to have cut out-of-spec lots at the dock by 75% (search snippet) [F02]. No base rate of out-of-spec COAs was found. If most pass, a plant's history holds few reject labels, and "accept" emails carry little signal (opinion).
- **The decision is a rule.** After extraction, the check is "value within limit, unit matches, lot matches the purchase order, date not expired". Gemini's own advice is to compute dates and hard rules in code [F24].
- **Kev's limits bite here** [F24]:
  - it is text-only, so scanned or image PDFs need a separate OCR or vision stage;
  - it scores 0.65 against 0.95 for the hosted Jev model on deadline questions;
  - accuracy past 8,192 tokens is unvalidated.
- **What Kev could add (opinion):** naming the document type and the Critical Tracking Event. That is an easy classification that a hosted model or a small classifier also does.

### 9. Scope fit

- The idea is a document workflow. It involves no robot, sensor or device that perceives the physical world, so it falls outside Physical AI as widened by D-003. It is not AI application security either [F27].
- D-002 limits active work to those two spaces [F27]. Pursuing this idea would need a new [DECISIONS.md](../../../DECISIONS.md) scope entry. This report does not propose one, because the idea fails on its merits.

### 10. The three tests from earlier vetting

| Test | Result | Why |
|---|---|---|
| The decision needs judgement a rule can't make, and no incumbent makes it well | **Fail** | The check is a rule after extraction; TraceGains, Ioni, Waystation and others ship it [F01–F07] |
| Inputs are available to a third party | Pass | Emailed PDFs and the buyer's own specs; nothing is locked in another vendor's system |
| A payer is losing money or failing audits today with the tools it has | **Fail on the evidence found** | FSMA 204 cannot be enforced before 2028-07-20; COA citations are about testing and sit in drugs and supplements [F12, F15–F20] |

### 11. Scorecard

Assessed against the anchors in [FRAMEWORK.md](../../../FRAMEWORK.md). Scores are not summed. All evidence is desk research dated 2026-12-20.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 2. COA review recurs with every lot, but the only cost figures are vendor claims, the largest being 8 hours a week at one plant; the regulatory pain is deferred or misattributed | F03, F06, F12, F15–F20, F22 | Low: no independent measure and no buyer calls |
| Buyer and budget | 3. QA and food-safety leaders demonstrably buy this category from US$199 a month to enterprise contracts, but the budget goes to incumbents | F01, F04, F08 | Medium: several vendor price points and customer claims; no buyer calls |
| Product advantage | 1. Extraction plus spec check, inbox ingestion and FSMA 204 export all ship today; no evidence that a local decision model does any of it better | F01–F08, F24 | Medium: vendor claims are unaudited, but the features are plainly on sale |
| Acquisition and distribution | 2. A 38-vendor field, a leader with a claimed network of 90,000 supplier locations, and low-priced entrants | F01, F04, F08 | Low: no channel or sales-cycle data |
| Economics | U. Price anchors are US$199 a month and unpublished enterprise quotes; labour saved per plant is an estimate of about US$14,000 a year | F04, F06 | Low: one vendor anecdote and my wage assumption |
| Feasibility and delivery | 2. Needs an OCR or vision stage Kev lacks, rule code for dates and limits, and reject labels that are rare | F02, F24 | Low: no bench test |
| Repeat demand and expansion | U. Incumbents sell subscriptions; nothing known for a new entrant | F04, F08 | Low |
| Founder advantage | U. No founder evidence in the repo | — | — |

### 12. Critical risk and next test

**Critical risk:** the buyer's decision is a rule once the values are extracted, and incumbents already sell extraction with the rule on hosted models, so there is no decision left that needs a local model.

**Next test (only if the owner wants to keep the idea alive):** ten calls with QA or food-safety directors at US$50M–500M food or supplement manufacturers and co-packers. Ask for the last 12 months:

- COAs received per week, and hours spent reviewing them;
- the tool used, and whether TraceGains IDP or a similar AI tool was evaluated;
- lots rejected on a COA;
- any audit or FDA finding about COA review;
- whether IT or legal blocked a hosted-model tool over confidentiality.

Limit: two weeks.

- **Pass:** at least 4 of 10 report 10 or more hours a week on COA review, **and** either blocked a hosted-AI tool over confidentiality or had an audit finding on COA review, **and** name a budget.
- **Kill:** fewer than 2 of 10 meet that bar, or most say their current vendor or a spreadsheet is good enough.
- **Inconclusive:** 2 or 3 of 10; do not extend without a design partner offering 300 or more historical COAs with outcomes.

### 13. Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS.md.** No reshaping rescues it as a Kev idea.

- The nearest live pain is in dietary supplements, where 21 CFR 111.75 names the COA and FDA cites it [F18, F19]. What that rule demands is confirmatory testing and requalification on a schedule. That is workflow software and lab spend, not a decision model.
- No scope decision is needed unless the owner wants to pursue it anyway. In that case a DECISIONS.md entry widening scope beyond D-002 would have to come first.

### 14. Check of Gemini's claims

| Claim in the Gemini output | Result |
|---|---|
| FSMA 204 requires an electronic sortable spreadsheet within 24 hours of an FDA request | **Corrected.** Records are due within 24 hours; the spreadsheet is owed only for outbreak, recall or similar requests, and records may be paper [F09, F10] |
| FDA "extended compliance" to 2028-07-20; "verified" | **Corrected.** The extension is proposed, not final. A funding rider bars enforcement before that date [F10–F12] |
| A 2026-10-28 FDA warning letter "specifically highlighted relying on unverified supplier COAs"; "verified" | **Unverifiable as stated, and misleading.** No such letter found. The nearest are drug letters of 2026-10-26 and 2026-09-02 under 21 CFR 211, about testing [F15, F16] |
| 45.5% of 2024 FDA recall events tied to undeclared allergens and labelling | **Roughly confirmed** (39–45% in other tallies), but most allergen recalls trace to labelling, which COA checks do not touch [F25] |
| Regex and OCR templates break on supplier layouts, leaving a gap | **Out of date.** TraceGains has sold template-free extraction since 2025-03 [F01, F02] |
| Supplier portals face adoption friction, so an inbox-first layer is open | **Contradicted.** Waystation already sells it [F05] |
| A single-tenant Kev deployment protects formulations and supplier prices | **Unsupported.** No buyer objection to hosted models found; the leader uses OpenAI [F01, F23] |
| Labels exist in QA accept and reject emails and mock-recall spreadsheets | **Unverifiable.** No base rate of rejects found [F02] |
| Buyers have 80+ suppliers and 300+ ingredients | **Unverifiable.** No source found |
| Average direct recall cost US$10M | **Not checked.** Gemini itself labels it vendor-cited |

## Evidence

All sources checked 2026-12-20. "Opened" means the page was fetched and read through a summarising fetch tool, so quotes are as that tool returned them. "Search snippet" means seen only in a search summary.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| F01. TraceGains launched Intelligent Document Processing: reads non-standard COA formats, "automatically reviews inbound COAs against required specifications", flags issues; "built on OpenAI's foundation model"; 1,500 clients including "more than half of the top 100 food and beverage manufacturers"; network of 90,000 supplier locations; no accuracy numbers | [PR Newswire](https://www.prnewswire.com/news-releases/tracegains-launches-first-purpose-built-ai-powered-certificate-of-analysis-solution-to-eliminate-manual-processes-and-improve-ingredient-safety-and-compliance-302410646.html) | 2025-03-25 / 2026-12-20 | Vendor press release; opened; claims unaudited; no count of customers using the feature |
| F02. TraceGains IDP: multi-lot detection, adapts to new formats, "correct once, and AI remembers", review extracted data or "enable full automation"; COAs "processed in seconds instead of minutes"; proof of concept on 1,000 COAs with no figures; Chelsea Milling 75% fewer out-of-spec lots | [TraceGains IDP page](https://tracegains.com/landing/intelligent-document-processing); [Food Dive sponsored article](https://www.fooddive.com/spons/ai-for-certificates-of-analysis-the-future-of-compliance-is-here/750000/); [ProFood World](https://www.profoodworld.com/automation/software/article/22937400/chelsea-milling-incorporates-ai-system-to-improve-ingredient-safety-and-compliance) | Undated; 2025-06-09; undated / 2026-12-20 | Vendor page and sponsored content, opened; the Chelsea Milling figure is a search snippet |
| F03. Trustwell FoodLogiQ has a dedicated COA document type with property tables and colour-coded out-of-spec flags; no AI extraction mentioned; LinkedIn poll: 80% named manual document review the biggest COA bottleneck | [Trustwell blog](https://blog.trustwell.com/food-supply-chain-coa-management-software) | 2026-04-10 / 2026-12-20 | Vendor blog; opened; poll size not given; the worked example is fictional |
| F04. Ioni extracts COA data and matches results "against your specifications in real time"; "pricing starts at $199 per month"; built for manufacturers with 10–100 employees; "fully encrypted cloud environment"; no on-premise option described | [Ioni Ingredients Intelligence](https://ioni.ai/ingredients-intelligence-for-food-companies) | Undated / 2026-12-20 | Vendor page; opened; no customer counts |
| F05. Waystation ("AI procurement for CPG") ingests supplier documents received by email and captures lot codes from COAs and quantities from POs and BOLs for FSMA 204; "No supplier behavior change. No portal rollout." | [Waystation blog](https://www.waystationai.com/blog/fsma-204-24-hour-test-supplier-data-inbox/) | 2026, undated / 2026-12-20 | Vendor blog; opened; does not describe a spec check; funding and customers not found |
| F06. Cognitio Labs' CoAsync ingests supplier documents, extracts lab data, validates specs and drafts COAs; one unnamed manufacturer went from 8 hours a week to under 1 hour on COA processing | [Y Combinator launch page](https://www.ycombinator.com/launches/RGd-cognitio-labs-the-ai-back-office-for-food-product-quality) | About mid-2026 ("6 months ago") / 2026-12-20 | Founder launch post; opened; one anecdote; batch not stated |
| F07. FoodReady: "Supplier COAs are automatically requested and verified"; FSMA 204 lot genealogy and one-up, one-back reports; pricing by quote | [FoodReady](https://foodready.ai/) | Undated / 2026-12-20 | Vendor site; opened; "verified" is not defined |
| F08. A directory lists 38 food-compliance vendors; Trustwell, iTradeNetwork, ReposiTrak, Icicle and FoodReady claim FSMA 204 capture and sortable export; ReposiTrak suppliers from US$59 a month. ReposiTrak announced automated COAs in 2021; SmartFoodSafe markets automated COA validation | [Food compliance software directory](https://foodcompliancesoftware.com/vendors/); [Benzinga](https://www.benzinga.com/node/19856416); [SmartFoodSafe](https://smartfoodsafe.com/smart-gpt) | Updated 2026-11-27; 2021; undated / 2026-12-20 | Directory opened (operator not named; first 100,000 characters read); ReposiTrak and SmartFoodSafe are search snippets |
| F09. 21 CFR 1 Subpart S: applies to persons who manufacture, process, pack or hold listed foods; kill-step exemption in §1.1305(d); eight receiving data elements in §1.1345; records may be paper or electronic and need not be a single set; records within 24 hours; electronic sortable spreadsheet for outbreak-type requests, with a US$1 million sales exception (§1.1455) | [eCFR, 21 CFR Part 1 Subpart S](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-1/subpart-S) | Rule of 2022-11-21, amended 2023-09-26 / 2026-12-20 | Primary text; read through the eCFR renderer; paraphrased except where quoted |
| F10. FDA page: compliance date was 2026-01-20; FDA "proposed to extend the compliance date for the rule by 30 months to July 20, 2028"; FDA "intends to comply" with Congress's direction not to enforce earlier; covered foods containing a listed ingredient only if it "remains in the same form"; public meetings 2026-06-15 and 2026-11-06 on lot-level tracking; draft enforcement discretion for small retailers and restaurants | [FDA Food Traceability Rule page](https://www.fda.gov/food/food-safety-modernization-act-fsma/fsma-final-rule-requirements-additional-traceability-records-certain-foods) | Content current as of 2026-11-04 / 2026-12-20 | Primary agency page; opened; one section of the page still states the old date |
| F11. The proposed extension (2025-08-07) had not been finalised by 2026-10-23; Section 780 of Public Law 119-37 (2025-11-12) bars funds to enforce before 2028-07-20; House passed H.R. 8646 on 2026-06-04 with the same bar; 2026-11-06 meeting topics include "reasonable range" and inferred lot codes; FDA said in 2023 that routine inspections would not start until 2027 | [Food Safety News](https://www.foodsafetynews.com/2026/10/publishers-platform-the-food-traceability-rule-has-been-law-since-2022-nobody-has-to-follow-it-until-2028-here-is-how-that-happened-and-what-fda-is-doing-with-the-time/) | 2026-10-23 / 2026-12-20 | Opinion column by the publisher; opened; dates match F10 and F12 |
| F12. CRS: proposed rule at 90 Fed. Reg. 38084; Section 780, Division B, P.L. 119-37 bars enforcement "prior to July 20, 2028"; rule estimated to cover more than 323,000 domestic businesses; GAO (January 2026) found FDA has no internal product tracing system yet | [CRS report R48925](https://www.everycrsreport.com/files/2026-04-29_R48925_8efaa71ccf8d7209a2b70e0df8090b444578733a.html) | 2026-04-29 / 2026-12-20 | Congressional Research Service via a mirror; opened; first 100,000 characters read |
| F13. The Federal Register document for the proposed extension exists as 2025-14967 | [Federal Register](https://www.federalregister.gov/documents/2025/08/07/2025-14967/requirements-for-additional-traceability-records-for-certain-foods-compliance-date-extension) | 2025-08-07 / 2026-12-20 | Primary; the site blocked fetching, so only the title and URL were seen |
| F14. Trade and extension sources variously call the extension "proposed" or done | [NC State Extension](https://foodbusiness.ces.ncsu.edu/news/fda-fsma-204-food-traceability-rule-july-20-2028/); [Food Safety Magazine](https://www.food-safety.com/articles/10872-shutdown-deal-restricts-funds-for-fsma-204-produce-safety-rule-enforcement) | 2025–2026 / 2026-12-20 | Search snippets; shows why Gemini read it as final |
| F15. ECA summary of an FDA letter dated 2026-10-26 to Guangdong Bangze Medicine (over-the-counter drugs, 21 CFR 210 and 211): the firm "relied on suppliers' certificates of analysis without demonstrating the reliability of their test analyses" | [ECA Academy GMP news](https://www.gmp-compliance.org/gmp-news/fda-warning-letter-highlights-component-testing-batch-release-and-quality-oversight-gaps) | Page dated 2026-11-18; letter published 2026-11-03 / 2026-12-20 | Secondary summary; opened; the FDA letter itself was not opened |
| F16. ECA summary of an FDA letter dated 2026-09-02 to TCI Co. (drug facility, Taiwan): COA reliance is acceptable only after qualifying the supplier's analytical results | [ECA Academy GMP news](https://www.gmp-compliance.org/gmp-news/fda-identifies-critical-deficiencies-in-analytical-testing-and-cgmp-oversight) | 2026-10-21 / 2026-12-20 | Secondary summary; opened. No item dated 2026-10-28 found in two searches, the news index (did not load) or the news feed (held only December items) |
| F17. FDA letter to LiquidCapsule Manufacturing (drug, 21 CFR 211.84(d)): "you relied on your suppliers' Certificates of Analysis (COAs) without establishing the reliability"; threatens "seizure and injunction" | [FDA warning letter 320-26-31](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/liquidcapsule-manufacturing-llc-717069-12192025) | 2025-12-19 / 2026-12-20 | Primary; opened; a drug letter, not food |
| F18. FDA letter to MCACO (dietary supplements): cites 21 CFR 111.75(a)(2)(ii)(A); firm relied on a COA for microbiological and heavy-metal results and never ran confirming tests. A third-party summary counts 265 citations of 111.75 | [FDA warning letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/mcaco-ltd-624606-04212022); [BSCG blog](https://www.bscg.org/blogs/single/fda-warning-letters-triggers-response-steps-and-lessons-for-supplement-brands) | 2022-04-21; undated / 2026-12-20 | Letter is primary and opened; the 265 count is a search snippet with no period seen |
| F19. 21 CFR 111.75(a)(2)(ii): a firm may rely on a supplier's COA if it first qualifies the supplier by confirming test results, the COA states methods, limits and results, the firm re-confirms periodically, and quality control approves | [eCFR, 21 CFR Part 111 Subpart E](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-111/subpart-E) | Current text / 2026-12-20 | Primary text; read through the eCFR renderer |
| F20. 21 CFR 117 Subpart G: supply-chain program required where a hazard needs a supply-chain-applied control; verification activities are onsite audits, sampling and testing, review of supplier food safety records, or other; annual onsite audit for serious hazards unless justified; the phrase "certificate of analysis" does not appear. §117.165(a)(4): supplier verification records reviewed "by (or under the oversight of) a preventive controls qualified individual" within a reasonable time | [eCFR Subpart G](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-117/subpart-G); [eCFR Subpart C](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-117/subpart-C) | Current text / 2026-12-20 | Primary text; read through the eCFR renderer; the absence of the phrase rests on the tool's reading |
| F21. FDA sent ten importer warning letters dated 2026-07-22 to 2026-10-27; eight had no verification program for some or all foods; FDA "could refuse admission of the foods or place them on detention without physical examination"; COAs not mentioned. No 2026 food-facility letter citing 21 CFR 117 Subpart G found | [Food Safety News](https://www.foodsafetynews.com/2026/11/fda-cites-10-food-importers-for-failures-to-verify-foreign-suppliers/) | 2026-11-30 / 2026-12-20 | News report; opened; the absence rests on three web searches, not on FDA's database or its 483 spreadsheets |
| F22. Forum threads on supplier COAs concern difficulty obtaining them and whether to expect one per load | [IFSQN thread 40428](https://www.ifsqn.com/forum/index.php/topic/40428-difficulty-on-getting-coas-from-suppliers/); [IFSQN thread 50260](https://www.ifsqn.com/forum/index.php/topic/50260-sqf-edition-10-section-2521-how-do-you-verify-coas-cocs-and-letters-of-guarantee/) | Undated / 2026-12-20 | Search snippets; the forum returned HTTP 403; no Reddit threads surfaced |
| F23. Food-industry AI surveys name data readiness, skills and scaling as blockers; nothing found on objections to hosted models or demand for on-premise | [Food Industry Executive](https://foodindustryexecutive.com/2026/04/state-of-ai-food-manufacturing-2026/); [Food Engineering](https://www.foodengineeringmag.com/articles/104007-rockwell-automation-f-and-b-manufacturers-adopting-ai-but-they-still-need-connected-data) | 2026 / 2026-12-20 | Search snippets; absence of evidence after one search |
| F24. Kev is text-only; Kev-4B scores 0.65 against Jev's 0.95 on deadline questions; accuracy past 8,192 tokens is unvalidated; Gemini advises computing dates and hard rules in code | [Gemini output](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md); [Gemini Kev opportunities report](2026-12-20-gemini-kev-opportunities.md) (G04) | Captured 2026-12-19 / 2026-12-20 | Author benchmarks relayed by Gemini; not re-verified here |
| F25. Undeclared allergens: 39% of 2025 FDA and USDA recall announcements (PIRG); 45.2% of 2021–2025 recalls (Trace One). Labelling errors caused 71.1% of major-allergen recalls with known root causes, fiscal 2013–2019 (914 of 1,286) | [PIRG Food for Thought 2026](https://pirg.org/edfund/reports/food-for-thought-2026/); [FoodNavigator partner feature](https://www.foodnavigator.com/News/Promotional-features/why-do-undeclared-allergens-keep-causing-food-recalls/); [Journal of Food Protection study on PubMed](https://pubmed.ncbi.nlm.nih.gov/36940660/) | 2026; 2026; 2023 / 2026-12-20 | Search snippets; PubMed page did not load; different denominators |
| F26. UK Food Standards Agency Science Council: AI "must not replace human judgement in safety-critical contexts" | [Science Council report](https://www.gov.uk/government/publications/report-artificial-intelligence-applications/science-council-report-of-project-artificial-intelligence-applications-in-food-safety-and-authenticity) | Undated / 2026-12-20 | Search snippet; UK advisory body, not US law |
| F27. D-002 keeps only AI application security and Physical AI active; D-003 widens Physical AI to devices that perceive and interpret the physical world | [DECISIONS.md](../../../DECISIONS.md) | 2026-12-16 / 2026-12-20 | Internal binding record |

## Implications

- Opportunity 2 should lose its "verified" marks for the warning letter and the compliance extension in the Gemini opportunities report. This report does not edit that file.
- The pattern from the six sensor ideas repeats in documents: where a decision reduces to extraction plus a rule, incumbents with the customer base add a hosted model and close the gap within a year.
- "Data cannot leave" needs a named rule or a buyer who said no to a hosted tool. Confidential formulations did not meet that bar here.
- Regulatory hooks from Gemini need the primary text and the enforcement calendar checked before they count as pain.

## Open questions

- What share of supplier COAs is out of spec or incomplete at a mid-market plant? No base rate exists in public sources.
- How many TraceGains customers use the AI feature, and how many enable full automation?
- Was there any food or supplement warning letter dated 2026-10-28 that mentions supplier COAs? FDA's warning-letter database was not searched directly.
- How often do FDA's food inspection observations cite the supply-chain program? The fiscal 2025 observation spreadsheets were not opened.
- Will FDA finalise the 2028 date, and will lot-code flexibilities shrink the receiving record?
