# Claim notes → underwriting referral has no incumbent but no money: the law already lets carriers act on conditions adjusters see, yet the gap left is interior hazards on the ~5% of homes with a claim each year, imagery tools already cover the rest, and homeowners just had its first underwriting profit since 2019

- **Space:** Physical AI (scope fit assessed in section 8; text only, outside D-003 without a new decision)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: does not survive as a standalone idea. Recommendation: do not add (opinion).** It passes the incumbent test and fails on money and reach. No loss figure exists, and the gap is narrower than the hunter thought.
- **No product reads claim notes to refer hazards to underwriting**, after checks on about 25 vendors and the YC list. But the workflow is old and documented. Adjusters have written "risk reports" for underwriting since at least 2005, and Guidewire PolicyCenter has an API for referring in-force information to underwriting before renewal. Federato launched a claims system in August 2026 to close the claims-to-underwriting loop for pricing. Guidewire's August 2026 agent framework includes claim summarisation, so a carrier could build this itself [U18–U21, U30, U31].
- **The law is friendlier than the hunter feared.** The NCOIL model act lets a carrier act on a "known condition" of the home. West Virginia and Maryland tie nonrenewals after weather claims to evidence of poor upkeep or an ignored repair notice, and Maryland's rule names a notice sent after an adjuster saw the need. Connecticut and Texas want evidence of the roof's actual condition, not its age or a cosmetic aerial image. What is restricted is acting on the claim itself: inquiries, denied claims and single weather claims. Advocates are pushing hard on that [U01–U08].
- **The gap is narrow.** Verisk, ZestyAI, Moody's/CAPE, Nearmap and LexisNexis already flag roofs, trampolines, pools, vacancy and rentals at renewal from imagery, permits and other data. Repeated water losses are already in structured claim history. What claim notes add is interior conditions: wiring, polybutylene, wood stoves and business use. A claim file exists for only about 5% of homes a year [U13–U17, U36].
- **No money.** No estimate was found of losses from conditions known in claims but not acted on. Homeowners insurers made a US$16.5B underwriting profit in 2025, a combined ratio of 84.5. My rough US ceiling is US$2.5M–15M a year. The idea is a separate idea from idea 1, not a module or a wedge for it [U11, U13].

## Question

Should "claim notes → underwriting hazard referral" (candidate 13, pick 2 in the [round-2 hunt](../sources/2026-12-20-decision-hunt-notes/round-2-physical-hazard-text.md)) be added to [POTENTIAL-IDEAS](../../../POTENTIAL-IDEAS.md)? The idea is a cheap typed model that reads every adjuster note, independent-adjuster report, contractor estimate and inspection report on property claims. For each, it decides yes, no or abstain, with a hazard class, on whether underwriting should know before renewal.

The vetting covers incumbents, the gap left by claims databases, money, legal limits, buyer, inputs and labels. Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-claim-notes-underwriting-referral-notes/notes.md). Model accuracy was out of scope by instruction. No buyer was interviewed and no vendor demo was taken.

## Findings

### 1. Incumbents

| Vendor or group | Reads claim notes for a per-policy underwriting referral? | What it does instead | Threat | Evidence |
|---|---|---|---|---|
| **Guidewire** | No product found | PolicyCenter "referral reasons": for in-force information "that has implications for the policy's renewal", created by API, which raise an underwriting issue at the next job. ClaimCenter sends large-loss notices to PolicyCenter. The Qusar release (2026-08-03) added an agent framework with Claim Summarization and Underwriting agents | **High as a build path.** The plumbing and agents exist, so a carrier on Guidewire could configure this (opinion) | U19–U21 |
| **Federato** | No per-hazard referral | Federato Claims (2026-08-04): "Claims data feeds back into pricing and appetite while a claim is still open". Examples are class codes, reserves and appetite. It does not mention property conditions, adjuster-note reading or customers | **Medium.** Same pitch, aimed at the portfolio rather than one home | U18 |
| **Verisk** | No claim-note reading found | Renewal reunderwriting from imagery, permits and nontraditional data. Covers vacancy, rentals, pools, trampolines, "building, mechanical, electrical, and plumbing" systems, and an "inspection trigger". OneXperience can "confirm claim work has been completed". Xactware carries 400,000+ claim estimates a day | **High for exterior and occupancy classes.** Verisk also sits on the estimate flow (opinion) | U13, U39 |
| **LexisNexis** | No | C.L.U.E. claims history. Home Inspection Index chooses which homes to inspect for "condition hazards" at renewal. Rooftop pairs imagery with claims history | Medium. Sells the "whom to inspect" decision from structured data | U17 |
| **ZestyAI, Moody's/CAPE, Nearmap/Betterview, Cotality** | No | Change detection before renewal: roof damage, debris, trampolines, vegetation, pools. Zesty claims a 60%+ rise in renewal action rate. CAPE says nearly half the top 50 property insurers use it. Nearmap has a PolicyCenter accelerator | **High for the roof, trampoline and debris classes** | U14–U16 |
| **Shift Technology** | Not stated | Detects misrepresentation and premium leakage, including at "pre-renewal reviews" | Low to medium. Overlaps on undisclosed business use or rentals | U24 |
| Duck Creek, Majesco, Sapiens, Insurity | No | Agentic underwriting workbenches and intake (2026); Insurity loss-control AI | Low today | U22, U23 |
| Hi Marley, Five Sigma, Snapsheet, CLARA, EvolutionIQ, Gradient AI | No | Claims communication, AI adjusting, severity and litigation alerts. Mostly casualty, workers' comp and disability | Low. Five Sigma's Clive Blueprint (2026-12-16) lets claims teams configure workflows by conversation | U25–U27 |
| Sixfold, Kalepa, Cytora | No | New-business submissions and loss-run digitisation | Low | U28 |
| YC 2024–2026 | No | Nearest are Qlo (renewal workbench), Florin and Ageospatial (imagery underwriting) and Hesper (claim investigation) | Low | U29 |

- **Not checked:** Planck and Decerto. LexisNexis pages redirected, so its rows rest on search summaries.
- **In-house practice is documented.** A 2005 article by a Marshall & Swift/Boeckh claims executive describes adjusters' "risk reports" that alert the company to condition issues. He argues they are "not enough" and asks adjusters to record dog breed, wood stove and roof type [U30]. An independent adjuster wrote in 2005 of a "persistent disconnect between the underwriting and claims departments at some carriers" [U31]. Text mining of adjuster notes for water losses, used in pricing models, was described in a trade article (search summary only) [U35].
- **Reading (opinion).** The hunter's "no product" holds. But the decision is not new: carriers already route it by hand, and their core vendors now ship the plumbing and agents to automate it. This is the lesson-1 pattern ("an incumbent already made the decision") in a weaker form. The incumbent has not made the decision, but it sells everything needed for the carrier to make it.

### 2. The gap that C.L.U.E. and ClaimSearch leave

- Claims history reports carry "claims history or loss experience" (NCOIL definition). Insurers contributed about 3.6 billion records to one database in 2025, including premiums and losses [U01, U05]. No source read says these databases carry what the adjuster saw. Denied claims can still be reported [U43].
- **So the gap is real in kind.** A condition seen during a claim, such as knob-and-tube wiring behind a kitchen fire, is not in the shared databases.
- **It matters less than it looks.** At renewal, the carrier already holds its own full claim file. C.L.U.E. mostly matters to a *different* carrier at new business. The problem is routing information inside one firm, not getting the data (opinion).
- **Most of the hunter's hazard classes are already covered elsewhere:**

| Hazard class | Already caught by | Left for claim notes |
|---|---|---|
| Roof at end of life | Imagery, permits and roof-age products [U13–U16] | Physical evidence from a denied wear-and-tear claim (see section 4) |
| Trampoline, pool | Imagery [U13, U14] | Little |
| Vacancy, rental, business use | Verisk occupancy and listing data; Shift misrepresentation checks [U13, U24] | Partial: home business seen inside |
| Repeated water intrusion | Structured claim history and cause-of-loss codes [U01, U05] | Little |
| Unpermitted addition | Permits and footprint change detection [U13] | Partial |
| Dog with bite history | Liability claims are coded; breed sits in notes | Partial |
| Knob-and-tube or aluminium wiring, polybutylene, wood stove | Verisk claims "major systems" insight; 4-point inspections on older homes [U13, U42] | **Yes: the main gap** |

- **Reach is small.** Homeowners claim frequency was 5.33 per 100 house-years in 2023 [U36]. Verisk says about 70% of policies have no past claims [U13]. A claim-note product touches about 5% of a book a year; imagery tools touch all of it.

### 3. The money

- **No figure was found for losses from conditions known in claims but not acted on.** Several targeted searches returned nothing.
- **Nearby figures (all estimates, mostly Verisk's own):**
  - US$1.31B a year in premium leakage from underestimated roof age, against US$1.14B on a Verisk blog [U13, U40].
  - "90% of most carrier's book of business are renewals but only 10% are inspected" [U13].
  - 14% of properties have had a "coverage-impacting event since policy inception" [U13].
  - About 30% of inspection dollars yield an actionable underwriting outcome (Marshall & Swift/Boeckh research from 2011) [U32].
  - No total homeowners leakage figure exists. Verisk's totals are for auto (US$29B) and commercial property misclassification (US$4.5B over four years). Shift cites US$50B across all US lines [U24, U40].
- **The payer is winning without it.**
  - AM Best reports homeowners combined ratios of 90.7 in 2024 and 84.5 in 2025, with a US$16.5B underwriting profit in 2025, the first since 2019 [U11].
  - The drivers were rate, a calm hurricane season, reserve releases and Florida tort reform, not better risk selection.
  - AM Best also reported a US$15.2B loss for 2023, on a different basis [U12].
- **Per-carrier value (my estimate; the assumptions are unsourced).**
  - A regional carrier with 250,000 policies sees about 13,000 claims a year.
  - If 1–5% of claim files reveal a condition nobody else caught, that is 130–650 referrals a year.
  - If about 30% lead to an action, that is 40–200 actions a year.
  - At US$500–2,000 of avoided expected loss per action, the value is roughly US$20K–400K a year.
- **US ceiling (estimate).** Assume 100–200 carrier groups and property MGAs that would buy rather than build, at US$25K–75K a year. That gives roughly US$2.5M–15M a year. This is smaller than the product-safety red team's US$6M–24M.

### 4. Legal and fairness constraints

- **Acting on the claim is restricted.**
  - **NCOIL model act:** bars use of inquiries "in whole or in part". Claims closed without payment may be used only if there was more than one in three years, or if the claim "affects the nature of the risk and is predictive of future loss" [U01].
  - **States:**
    - About 22 states bar treating inquiries as claims (search summary), and 18 have no explicit protection (2017) [U04].
    - New Jersey bars nonrenewal solely for weather claims (search summary) [U45].
    - Maryland and West Virginia limit nonrenewal for weather claims [U02, U03].
- **Acting on the condition is allowed, and some rules rely on what the adjuster saw.**
  - **NCOIL model act, sections 4D and 5C:** an insurer may non-renew "based on the known condition or use of the premises" [U01].
  - **Maryland:** a weather claim can support nonrenewal only after a repair notice. The notice may follow "the filing of a claim by the insured where the insurer's adjuster recognized the need for the repair". It must be mailed at least 60 days before the later loss [U02].
  - **West Virginia:** a single wind or hail claim cannot alone end a policy held four years or more "unless the insurer has evidence that the insured unreasonably failed to maintain the property" [U03].
  - **Connecticut:** insurers "must have evidence of material degradation or damage to a roof". Aerial imagery is "typically used as a screening tool" [U06].
  - **Texas:** insurers may not nonrenew on roof age alone but "may base decisions on the physical conditions" (rule clarification, status not confirmed) [U07].
  - **California:** the proposed AB 1559 would let homeowners dispute imagery used to nonrenew and bar images older than 180 days unless independently verified [U08].
- **What this means (opinion).**
  - Regulators are raising the evidence bar for imagery-only actions. After binding, the adjuster's visit is often the only time anyone from the carrier sees the inside of the home.
  - The legally clean product routes a flag to an inspection or a repair notice and never to a nonrenewal directly.
  - This is the strongest argument *for* the idea, but it argues for a repair-notice and evidence record, not for a classifier.
- **AI governance.**
  - The NAIC AI model bulletin is adopted in 30 jurisdictions as of 2026-12-03, and California, Colorado and New York have their own rules [U09].
  - Colorado's governance regulation now covers life, private auto and health, not homeowners (search summary) [U10].
  - The carrier owns governance of any vendor model [U08, U09].
- **Pressure from advocates.** On 2026-12-03, NCLC and partners published a report on claims databases that "track claims and block access to affordable insurance" [U05]. United Policyholders has campaigned against "use it and lose it" since 2017 [U04]. A product that sounds like "your claim triggers a nonrenewal" will draw this fire even where it is legal (opinion).

### 5. Buyer

- **Who signs (opinion).** The head of personal-lines underwriting or product at a regional carrier. Claims leadership must agree to share data, and compliance must accept it under the NAIC bulletin. ZestyAI's renewal testimonials come from a COO and an underwriting manager [U14].
- **How many.**
  - 715 companies wrote homeowners insurance in 2024 (NAIC, search summary). Company counts overstate the number of groups.
  - The top five hold 45.72% of US$151.95B in premium (search summary) and are the likeliest to build in-house [U37].
  - US MGA premium was about US$128B in 2025; no count of firms or property share was found [U38].
- **MGAs are a weak first buyer (opinion; not verified).** Claim files often sit with the fronting carrier or a third-party administrator, so the MGA may not hold the inputs.
- **Budget.**
  - Insurers spent about US$3B in 2025 on claims databases and other customer and market information [U05].
  - Imagery vendors report wide adoption [U14, U15].
  - Insurer inspection prices to consumers run about US$75–150 for a 4-point inspection (vendor guide, search summary) [U42].
  - No budget line for claims-text referral was found.

### 6. Inputs and labels

- **Claim notes** sit in the carrier's own claims system. Independent-adjuster reports and contractor estimates usually reach the claim file through Verisk's XactAnalysis network (search summary) [U39]. Most inputs are the carrier's own; for MGAs, see section 5.
- **Some hazards may be rule-detectable.** Xactimate estimates are coded line items, so a wiring or plumbing replacement may already show up as a code (own knowledge, not verified). Terms like "knob and tube", "polybutylene" or "Stab-Lok" are distinctive, so a keyword search is a cheap baseline. The model's edge is negation ("no knob-and-tube found"), paraphrase and inferences such as vacancy or business use (opinion).
- **Output.** PolicyCenter's referral-reasons API is the natural place to send a flag [U19].
- **Labels.**
  - Past underwriting issues and referral reasons with their outcomes, nonrenewal notices (which must state reasons in Connecticut and West Virginia), and inspection orders and results can all serve as labels [U03, U06, U19].
  - Their weakness is bias: they record what someone already noticed, which is the blind spot the product is meant to fix. Inspection-confirmed findings are the better label (opinion).
  - No public labelled data was found.

### 7. Lessons from earlier vettings

| Test | Result | Why |
|---|---|---|
| No incumbent already makes the decision | **Pass, narrowly** | Nobody reads notes for a per-policy referral, but Guidewire's API and agents and Federato Claims make it a configuration job [U18–U21] |
| The decision is not a rule | **Partial** | Water history and claim codes are structured; key hazard terms are distinctive keywords [U01, U05] |
| Inputs are not perception and not locked in another vendor | Pass for carriers; partial for MGAs | Notes are the carrier's own; estimates flow through Verisk [U39] |
| The payer is not already winning without it | **Fail for now** | US$16.5B underwriting profit in 2025 [U11] |
| Someone is obliged or paid to look | **Partial** | No duty to look; Maryland and West Virginia reward carriers that documented the condition [U02, U03] |
| The buyer is large enough | **Weak** | The top five build; the rest are many small carriers (estimate) [U37] |

### 8. Scope and idea 1

- **Scope.** The idea reads text and uses no device that senses the physical world. Under D-003, Physical AI covers "gadgets and retrofits that perceive and interpret the physical world". "The adjuster is the sensor" stretches that wording. Adding the idea would need a new scope entry in [DECISIONS.md](../../../DECISIONS.md), as the product-safety vetting also found [U44].
- **Idea 1 (loss evidence layer for commercial insurers).** This is a **separate idea**, not a module and not a better wedge (opinion).
  - **Buyer.** Idea 1 sells to commercial claims and loss-control teams; this sells to personal-lines underwriting.
  - **Inputs.** Idea 1 creates new sensor evidence at the insured site; this reads text the carrier already holds.
  - **Wedge.** A personal-lines underwriting relationship does not lead to commercial sensor sales.
  - **Shared ground.** Both are a dated record for the insurer that cuts both ways. If the team keeps idea 1, the repair-notice record in section 4 is a pattern worth reusing, not a product to fold in.

### 9. Scorecard

Scores follow [FRAMEWORK.md](../../../FRAMEWORK.md). Unknown is `U`. Scores are not summed.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | **2** | U11, U13, U30–U32, U36 | Low. The gap has been noted since 2005 and there are about 5 claims per 100 homes a year, but no cost figure was found and the line is profitable now |
| Buyer and budget | **3** | U05, U14, U15, U17, U37 | Medium-low. Underwriting heads buy renewal property data and the spend is large; no purchase of claims-text referral was seen, and the largest carriers likely build |
| Product advantage | **2** | U13–U21, U24 | Low. The advantage is limited to interior hazards on about 5% of the book. Imagery and permit tools, keyword search and core-platform agents cover the rest |
| Acquisition and distribution | **U** | U16, U19 | Guidewire's marketplace and API show a technical route (Nearmap has a PolicyCenter accelerator), but there is no evidence of conversion |
| Economics | **U** | Section 3 estimates | Only my estimate: US$20K–400K of value per regional carrier and a US$2.5M–15M US ceiling. No price signal |
| Feasibility and delivery | **3** | U01–U03, U09, U19, U39 | Medium. Inputs are the carrier's own and the output API exists. The legal path requires routing to inspection or a repair notice. NAIC governance and MGA data access add work |
| Repeat demand and expansion | **U** | U13 | Use would recur with every claim. Expansion to small commercial or repair verification is untested, and Verisk OneXperience already confirms claim repairs |
| Founder advantage | **U** | — | No founder information was assessed |

### 10. Critical risk

**Too few claim files reveal a condition that underwriting did not already know, or could not learn more cheaply from imagery, permits, claim codes or a keyword search, to pay for the product.** If that share is small, nothing else matters. No measurement of it exists.

### 11. Next test

**Back-test plus five calls, limit six weeks.**

- **Calls first.** Speak to five heads of personal-lines underwriting at regional carriers. Ask how adjuster observations reach them today, what happened with the last one, and what the claims side records in "risk reports".
- **Back-test.** If at least two carriers will share 12 months of closed homeowners claim files (at least 5,000 files), run the model and a keyword baseline. Compare both with what underwriting already knew at renewal: underwriting issues, inspection orders and imagery-vendor flags. Underwriters confirm or reject each flag.
- **Pass.**
  - At least 15 underwriter-confirmed, previously unknown, actionable conditions per 1,000 claim files;
  - **and** at least half of them missed by the keyword baseline;
  - **and** compliance at both carriers approves routing flags to inspection or repair notices;
  - **and** at least one underwriting head names a budget of US$25K a year or more.
- **Kill.**
  - Fewer than 5 such conditions per 1,000 files;
  - **or** the keyword baseline catches 80% or more of them;
  - **or** compliance refuses to use claim-file findings at renewal;
  - **or** no carrier will share files.

### 12. Recommendation (opinion)

**Do not add.** The idea survives the incumbent test, but it has no money figure. It reaches only about 5% of a book a year and is partly a keyword rule. Core platforms can build it with agents they already ship. It also needs a scope decision to fit Physical AI. If the team wants to keep a foothold in insurer workflows, the version worth one back-test is narrower: an **interior-condition referral plus repair-notice record** for regional carriers on Guidewire. The record would be built to meet the Maryland and West Virginia evidence standards. Revisit only if the back-test in section 11 passes.

### 13. The hunter's claims, checked

| Hunter's claim | Result | Why | Evidence |
|---|---|---|---|
| Claims and underwriting are separate teams | **Supported** | 2005 adjuster account of a "persistent disconnect"; Federato says legacy systems do not link losses to underwriting context; a 2026 preprint says claims data takes a year or more to feed back (search summary) | U18, U31, U41 |
| Referral is manual and rare | **Manual: supported. Rare: unverified** | "Risk reports" by adjusters; no frequency data found | U30 |
| No product or documented workflow | **Product: holds. Workflow: wrong** | Risk reports (2005); Maryland's adjuster-recognised repair notice; Guidewire referral reasons and large-loss notices | U02, U19, U20, U30 |
| Text mining is used for pricing and claim alerts | **Partly** | Carrier Management (2021) covers claim triage, not pricing; Risk & Insurance (2026) is claims-only; one trade article on water-loss tagging for pricing is search summary only | U33–U35 |
| Regulators are watching property-condition AI | **Supported** | Connecticut, Texas, California AB 1559; the NAIC bulletin in 30 jurisdictions | U06–U09 |
| Millions of claim files a year per large carrier | **Overstated for homeowners** | At 5.33 claims per 100 homes, a 10M-policy carrier sees about 530K claims a year (my arithmetic) | U36 |
| No loss figure (hunter's doubt) | **Confirmed** | None found | Section 3 |
| Fairness scrutiny if claims are used to nonrenew (doubt) | **Real but navigable** | Acting on the condition is allowed; acting on the claim is restricted | U01–U05 |
| Overlap with idea 1 (doubt) | **Low** | Different buyer, inputs and segment | Section 8 |
| Carriers may already do this in-house (doubt) | **Likely, by hand** | Risk reports; core-vendor plumbing | U19, U30 |

## Evidence

All sources checked 2026-12-20. "Read" means the page was fetched and summarised by the fetch tool, or a PDF was converted to text locally. "Search summary" means only the search tool's summary was seen.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| U01. NCOIL model act: insurers may non-renew "based on the known condition or use of the premises" (4D, 5C); inquiries may not be used (5A); claims closed without payment are limited (5B); claims history reports are C.L.U.E. and A-PLUS reports of "claims history or loss experience" | [NCOIL Claims History Model](https://ncoil.org/wp-content/uploads/2025/12/NCOIL-Claims-History-Model-Readopted-2024.pdf) | Readopted 2024-07-20 / 2026-12-20 | Primary; read (PDF converted). Model act; state adoption varies and was not mapped |
| U02. Maryland: weather claims support nonrenewal only after a repair notice, which may follow a claim "where the insurer's adjuster recognized the need for the repair"; mailed at least 60 days before the later loss | [COMAR 31.15.10.02 (Cornell LII)](https://law.cornell.edu/regulations/maryland/COMAR-31-15-10-02) | Undated / 2026-12-20 | Primary text; read. Currency not confirmed |
| U03. West Virginia: a single wind, hail or similar claim cannot alone end a policy held four years or more "unless the insurer has evidence that the insured unreasonably failed to maintain the property"; nonrenewal notices must state reasons | [W. Va. Code §33-17A](https://code.wvlegislature.gov/pdf/33-17A/) | Retrieved 2026-12-20 / 2026-12-20 | Primary; read (PDF converted) |
| U04. 18 states have no explicit "use it and lose it" protection (2017); about 22 states bar treating inquiries as claims | [United Policyholders, 2017](https://uphelp.org/rutgers-law-school-project-addresses-use-it-and-lose-it-in-homeowners-insurance/); [UP report PDF](https://uphelp.org/wp-content/uploads/2021/01/use_it_report_2-15-2017_0-1.pdf) | 2017-03-08 / 2026-12-20 | Advocacy. 18: read. 22: search summary only. Old |
| U05. C.L.U.E. and A-PLUS cover about 90% of the market; about 3.6B records contributed in 2025; insurers paid about US$3B in 2025 for this and other customer and market information; errors include inquiries coded as claims; calls to limit use | [NCLC press release on *Locked Out*](https://www.nclc.org/the-shadowy-databases-used-to-deny-access-to-affordable-insurance/) | 2026-12-03 / 2026-12-20 | Advocacy; read (release, not full report). No mention of adjuster observations |
| U06. Connecticut: nonrenewal needs "evidence of material degradation or damage to a roof"; cosmetic imagery is not enough; imagery is a screening tool; 60 days' notice with reason | [CID consumer advisory](https://portal.ct.gov/cid/consumer-information-center/consumer-alerts/2026-consumer-alerts/advisory-2026-02-06) | 2026-02-06 / 2026-12-20 | Primary; read |
| U07. Texas: insurers "can't decline or not renew ... based on the age of a house or its roof" but "may base decisions on the physical conditions" | [TDI release](https://tdi.texas.gov/news/2026/tdi09292026.html) | 2026-09-29 / 2026-12-20 | Primary; read. Rule status (proposal) not confirmed |
| U08. Proposed California AB 1559: notice of imagery use, right to dispute, chance to remediate, 180-day image limit unless verified; insurers cannot outsource responsibility to vendors | [Merlin Law Group blog](https://www.propertyinsurancecoveragelaw.com/blog/artificial-intelligence-is-inspecting-your-roof-and-deciding-your-insurance-future-insurance-regulators-are-paying-attention/) | 2026-05-31 / 2026-12-20 | Policyholder-side blog; read. Bill status not checked |
| U09. NAIC AI model bulletin adopted in 30 jurisdictions (28 states, DC, Puerto Rico); California, Colorado and New York have their own AI rules or guidance | [NAIC adoption map](https://content.naic.org/sites/default/files/legal-adoption-map-ai-model-bulletin.pdf) | Status 2026-12-03 / 2026-12-20 | Primary; read (PDF converted) |
| U10. Colorado Regulation 10-1-1, amended effective 2025-10-15, covers life, private auto and health insurers; homeowners not named | [Debevoise](https://www.debevoise.com/insights/publications/2025/09/colorado-approves-extension-of-ai-regulation-to); [Willkie](https://www.willkie.com/publications/2025/09/colorado-division-of-insurance-adopts-amended-ai-governance-regulation) | 2025-09 / 2026-12-20 | Search summary; Division page returned 403 |
| U11. Homeowners combined ratio 99.5 (2023), 90.7 (2024), 84.5 (2025); US$16.5B underwriting profit in 2025, first since 2019; drivers were rate, a calm season, US$4.1B of reserve releases and Florida tort reform | [Insurance Journal on AM Best](https://www.insurancejournal.com/news/national/2026/09/29/887179.htm) | 2026-09-29 / 2026-12-20 | Trade press reporting AM Best; read. 2023 figure conflicts with U12 |
| U12. AM Best put the 2023 homeowners underwriting loss at about US$15.2B, the worst since at least 2000 | [Insurance Journal](https://www.insurancejournal.com/magazines/mag-features/2024/08/19/788758.htm) | 2024-08-19 / 2026-12-20 | Search summary; different basis from U11 |
| U13. Verisk estimates: 90% of a carrier's book is renewals, 10% inspected; US$1.31B a year of roof-age leakage; 14% of properties had a coverage-impacting event since inception; 1 in 100 vacant; 22% of rental listings on homeowners forms; about 70% of policies have no past claims. Products detect pools, trampolines, occupancy, major systems; reunderwriting "inspection trigger"; OneXperience confirms claim work | [Verisk Personal Property Solutions brochure](https://www.verisk.com/siteassets/media/downloads/underwriting/personal-property/personal-property-solutions.pdf) | April 2023 / 2026-12-20 | Vendor; read (PDF converted). Estimates without method; no claim-note input named |
| U14. ZestyAI detects roof damage, debris, trampolines, vegetation, new pools and solar before renewal from imagery and permits; claims 60%+ rise in renewal action rate and 3–5% loss-ratio reduction | [ZestyAI renewals](https://zesty.ai/solutions/renewals) | Undated (© 2026) / 2026-12-20 | Vendor; read. Unverified performance claims |
| U15. Moody's agreed to buy CAPE Analytics; CAPE says nearly half the top 50 US property insurers use it; 5-point roof condition rating | [TechCrunch](https://techcrunch.com/2025/01/13/moodys-agrees-to-acquire-cape-analytics-which-develops-geospatial-ai-for-insurance-providers); [Moody's release](https://ir.moodys.com/press-releases/news-details/2025/Moodys-to-Acquire-CAPE-Analytics-Adding-AI-Powered-Geospatial-Property-Risk-Intelligence-to-Its-Industry-Leading-Insurance-Risk-Models/default.aspx) | 2025-01-13 / 2026-12-20 | Search summary; adoption is a vendor claim |
| U16. Nearmap/Betterview monitors property condition for renewal pricing; PolicyCenter accelerator (Oct 2025); Zurich integration shows deferred-maintenance indicators (May 2026) | [Nearmap PolicyCenter release](https://digital-release.ktla.com/business/press-releases/cision/20251027LA06921/betterview-property-intelligence-by-nearmap-now-integrated-with-guidewire-policycenter); [FF News on Zurich](https://insurtech.ffnews.com/newsarticle/insurtech/nearmap-and-zurich-advance-property-underwriting-with-ai-integration/) | 2025-10-27; 2026-05 / 2026-12-20 | Search summary |
| U17. LexisNexis Home Inspection Index ranks which homes to inspect for condition hazards using loss history and public records (case: 40% fewer inspections); Rooftop pairs imagery with claims history | [Home Inspection Index](https://risk.lexisnexis.com/products/home-inspection-index); [Rooftop sheet](https://risk.lexisnexis.com/-/media/files/insurance/brochure/rooftop%20sells%20sheet%20pdf.pdf) | Undated / 2026-12-20 | Search summary; pages redirect. Vendor case figures |
| U18. Federato Claims: "Claims data feeds back into pricing and appetite while a claim is still open"; examples are class codes, reserves, appetite; no property conditions, no note reading, no customers named | [Federato article](https://www.federato.ai/articles/introducing-federato-claims) | 2026-08-04 / 2026-12-20 | Vendor; read. BusinessWire release returned 403 |
| U19. PolicyCenter referral reasons track in-force information "that has implications for the policy's renewal"; created via POST `/policy/v1/policies/{policyId}/uw-referral-reasons`; raise an underwriting issue at the next job | [Guidewire Cloud API docs](https://docs.guidewire.com/cloud/pc/202511/cloudapibf/cloudAPI/topics/124-PCsupport/00-underwriting-issues/c_referral_reasons.html) | Release 202511 / 2026-12-20 | Primary docs; read. Only example is potential fraud |
| U20. ClaimCenter notifies PolicyCenter of large losses (policy number, loss date, gross incurred), so the underwriter can be told | [Guidewire 10.x integration doc](https://gwwars.s3.us-east-2.amazonaws.com/pc1012docs/10.x/active/integration/common/topics/c_receiving-a-notification-of-a-large-loss.html) | 10.x / 2026-12-20 | Search summary; page returned 403 |
| U21. Guidewire Qusar added an Agentic Framework with Claim Summarization and Underwriting agents; Connections platform for agentic insurance; some features early access | [Qusar release](https://www.guidewire.com/en/about/press-center/press-releases/20260803/guidewire-introduces-qusar-release-to-help-insurers-build-and-control-ai-agents); [Connections release](https://www.guidewire.com/de/about/press-center/press-releases/20261027/guidewire-delivers-the-open-secure-and-complete-core-platform-for-agentic-insurance) | 2026-08-03; 2026-10-27 / 2026-12-20 | Search summary |
| U22. Duck Creek launched an agentic AI platform with an Underwriting Workbench and Agentic FNOL; nothing on claim notes for renewal | [Duck Creek release](https://www.duckcreek.com/resource/press-releases/launch-agentic-ai-platform-underwriting-claims/) | 2026-04 / 2026-12-20 | Search summary |
| U23. Majesco, Sapiens and Insurity market agentic AI across underwriting and claims; no claims-to-renewal hazard feature found | [Majesco Spring '26](https://iireporter.com/majesco-launches-spring-26-release-with-ai-workflow-enhancements/); [Sapiens CoreSuite](https://iireporter.com/sapiens-releases-upgraded-coresuite-for-property-casualty-insurers/) | 2026 / 2026-12-20 | Search summary; absence after one search |
| U24. Shift Underwriting Risk detects misrepresentation and premium leakage, including "scheduled analysis during mid-term and pre-renewal reviews"; cites US$50B US premium leakage (Aite Novarica 2021) | [Shift product sheet](https://www.shift-technology.com/hubfs/Product%20Sheets/Shift%20Underwriting%20Risk%20Detection.pdf?hsLang=en) | File modified 2025-06-17 / 2026-12-20 | Vendor; read (PDF converted). Inputs not specified |
| U25. Hi Marley: claims-communication analytics; AI assistants for claims triage announced for fall 2026; no underwriting feature | [GlobeNewswire](https://www.globenewswire.com/news-release/2026/06/10/3309748/0/en/Hi-Marley-Unveils-Vision-for-the-Intelligent-Communication-Platform-for-P-C-Insurance.html) | 2026-06-10 / 2026-12-20 | Search summary |
| U26. Five Sigma Clive handles intake, coverage, reserves and payments; Clive Blueprint configures claims workflows by conversation; no underwriting feature found | [Coverager](https://coverager.com/five-sigma-launches-clive-blueprint-enabling-conversational-ai-configuration-of-claims-operations/) | 2026-12-16 / 2026-12-20 | Search summary |
| U27. Gradient AI claims models use adjuster notes (mostly workers' comp); CLARA covers commercial auto, workers' comp and GL; EvolutionIQ (CCC) covers auto casualty, disability and workers' comp | [Gradient–Duck Creek release](https://www.businesswire.com/news/home/20230307005493/en); [Snapsheet on CLARA](https://snapsheetclaims.com/snapsheet-partners/clara-analytics); [Slashdot comparison](https://slashdot.org/software/comparison/EvolutionIQ-vs-Snapsheet) | 2023–2026 / 2026-12-20 | Search summary; third-party profiles |
| U28. Sixfold, Kalepa and Cytora digitise submissions and loss runs for new business; nothing on claim notes at renewal | [IIR on Sixfold](https://iireporter.com/itc-brief-sixfold-broadens-ais-role-in-underwriting/); [Kalepa](https://kalepa.com/solution); [Cytora–Warren Group](https://fintech.global/2026/02/19/cytora-and-the-warren-group-integrate-real-estate-data-for-insurers/) | 2026 / 2026-12-20 | Search summary; absence after one search each |
| U29. No YC insurance company reads claim files for underwriting referral; nearest are Qlo, Florin, Ageospatial, Hesper AI, Verdex | [YC insurance companies](https://www.ycombinator.com/companies/industry/Insurance) | 2026 / 2026-12-20 | Read; 50 of 66 listed companies loaded |
| U30. Adjusters' "risk reports" alert the company to condition issues; the author says they are "not enough" and asks adjusters to note dog breed, wood stove, roof type | [Claims Journal, Kost](https://amp.claimsjournal.com/news/national/2005/11/04/61603.htm) | 2005-11-04 / 2026-12-20 | Opinion by a vendor executive; read. Old |
| U31. "There remains a persistent disconnect between the underwriting and claims departments at some carriers" | [Insurance Journal, Danko](https://www.insurancejournal.com/magazines/mag-partingshots/2005/04/04/54076.htm) | 2005-04-04 / 2026-12-20 | One adjuster's opinion; read. Old |
| U32. "approximately 30 percent of inspection dollars yield an actionable underwriting outcome"; cause of loss not captured on every transaction | [Claims Journal, Brewer and Jagannathan](https://www.claimsjournal.com/magazines/idea-exchange/2012/04/15/204618.htm) | 2012-04-15 / 2026-12-20 | Read; cites 2011 vendor research not seen |
| U33. NLP on claim notes described for claim similarity, triage and reserves; underwriting text examples are underwriting reports and loss-control surveys | [Carrier Management](https://www.carriermanagement.com/features/2021/07/28/224035.htm) | 2021-07-28 / 2026-12-20 | Read |
| U34. Nationwide litigation and severity alerts use adjuster notes and other text; no underwriting link | [Risk & Insurance](https://riskandinsurance.com/rethinking-claims-intelligence-with-early-intervention-tools/) | 2026-10-22 / 2026-12-20 | Read; line of business not named |
| U35. Text mining of adjuster notes tags water losses; tags used in underwriting and pricing models | [Insurance & Technology](https://insurancetech.com/leveraging-text-mining-in-insurance/d/d-id/1312111.html) | Undated / 2026-12-20 | **Search summary only**; host did not resolve |
| U36. Homeowners claim frequency 5.33 per 100 house-years in 2023; 5.81 in 2022 with an average paid claim of US$19,740 | [Triple-I facts and statistics](https://www.iii.org/fact-statistic/facts-statistics-homeowners-and-renters-insurance) | ISO data 2019–2023 / 2026-12-20 | Search summary; 2022 figure revised between versions |
| U37. 715 companies wrote homeowners in 2024; regional counts 316–365; top five held 45.72% of US$151.95B direct premium in 2024 | [NAIC homeowners report](https://content.naic.org/resource-center/mcas-homeowners-insurance-report); [PropertyCasualty360](https://www.propertycasualty360.com/amp/2025/04/22/naic-top-home-insurance-companies-of-2025/) | 2025–2026 / 2026-12-20 | Regional counts read; 715, share and premium from search summary. Company, not group, counts |
| U38. US MGA premium about US$128B in 2025; no firm count found | [Conning release](https://www.conning.com/about-us/news/ir-pr---mga-2026) | 2026-07-28 / 2026-12-20 | Search summary |
| U39. XactAnalysis is described as the largest full-cycle claims network; 400,000+ estimates move through the Verisk network daily; Property InSight requestable through Xactimate, XactAnalysis or 360Value | [Verisk Xactware ecosystem blog](https://www.verisk.com/blog/the-xactware-ecosystem.-built-for-every-claim-every-role-every-day/); [Property InSight release](https://www.verisk.com/company/newsroom/xactware-s-property-insight-is-now-available) | Undated / 2026-12-20 | Search summary; vendor claims |
| U40. Verisk leakage estimates: auto US$29B a year; commercial property US$4.5B over four years from misclassification; roof age US$1.14B (blog) | [Auto leakage](https://www.verisk.com/blog/auto-insurance-premium-leakage-a-29b-problem-for-the-industry/); [Commercial property](https://www.verisk.com/blog/4-5-billion-in-commercial-property-premium-leakage-due-to-misclassification/); [How old is that roof?](https://www.verisk.com/blog/how-old-is-that-roof/) | Various / 2026-12-20 | Search summary; vendor estimates; roof figure conflicts with U13 |
| U41. Claims data can take a year or more to feed back into the rest of the insurance stack | [arXiv 2607.11999](https://arxiv.org/pdf/2607.11999) | 2026-07 / 2026-12-20 | Search summary; preprint, not peer reviewed |
| U42. A standalone 4-point inspection costs about US$75–150; inspections are triggered by older homes, renewals without recent inspection, and major claims | [Inspect and Test guide](https://inspectandtest.net/guides/insurance-home-inspection/) | Undated / 2026-12-20 | Search summary; consumer-facing vendor prices, not carrier-paid |
| U43. A denied claim can still be reported to C.L.U.E. | [Utah Insurance Department](https://insurance.utah.gov/consumers/clue/) | Undated / 2026-12-20 | Search summary |
| U44. Idea 1 scope and buyer; D-002 and D-003 scope; hunter's candidate 13 | [POTENTIAL-IDEAS](../../../POTENTIAL-IDEAS.md); [DECISIONS](../../../DECISIONS.md); [hunter notes](../sources/2026-12-20-decision-hunt-notes/round-2-physical-hazard-text.md) | 2026-12-16 to 2026-12-20 / 2026-12-20 | Internal |
| U45. New Jersey bars cancelling or nonrenewing owner-occupied homeowners policies solely for weather claims or third-party criminal acts | [N.J.S.A. 17:36-5.20a (Justia)](https://law.justia.com/codes/new-jersey/title-17/section-17-36-5-20a/) | 2023 code / 2026-12-20 | Search summary; currency not confirmed |

## Implications

- Nothing to add to POTENTIAL-IDEAS on this evidence (opinion; the owner decides). If the owner wants it anyway, it needs a DECISIONS.md scope entry first, because it is text-only.
- The section 4 finding travels. Rules in Maryland, West Virginia, Connecticut and Texas reward a dated record of a physical condition seen by a person. That supports the "record for the payer" logic of idea 1 and is worth citing there.
- The cheapest way to reverse this verdict is the back-test in section 11. Without carrier claim files, no desk research can measure the critical risk.

## Open questions

- What share of homeowners claim files reveal an interior condition underwriting did not know? No measurement exists.
- Do carriers on Guidewire already route adjuster observations into referral reasons, by rule or by hand?
- Do Xactimate line items encode wiring or plumbing type, making part of the decision a rule?
- Who holds claim files for property MGAs: the MGA, the fronting carrier or a TPA?
- Would compliance teams accept claim-file findings as the trigger for a renewal inspection, given NCOIL section 5 and state "use it and lose it" laws?
- Small-commercial property was not researched separately; loss-control AI from Insurity and Duck Creek may already cover the commercial version.
