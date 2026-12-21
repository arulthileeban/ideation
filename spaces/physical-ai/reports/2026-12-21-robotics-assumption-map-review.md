# Robotics assumption maps: review and integration

- **Space:** physical-ai
- **Date:** 2026-12-21
- **Type:** idea evaluation and experiment design
- **Status:** draft; all experiments not run
- **Inputs:** [Supplied PDF and earlier discussion](../sources/2026-12-21-robotics-assumption-maps/README.md).
- **Living map:** [Robotics services assumption register](../assumptions/robotics-services.md).

## Summary

- Keep the three maps. The PDF already contains buyer-specific offers, paid tests, cost checks and failure criteria; preserve those features. The next improvement is traceability from a precise claim to evidence, a conclusion and the next decision.
- Separate the offers inside each map. A readiness review, deployment coordination and maintenance need different purchases; funding evidence, valuation and direct financing have different risks; sourcing, substitution and inventory recovery have different buyers and delivery costs.
- Track importance, relevant evidence strength and conclusion independently. Strong contrary evidence should trigger a revised recommendation, rather than look like validation because a card moved left.
- Use a living register for the current map and dated reports for tests and learning. The initial register carries all 30 supplied hypotheses, still untested, with nine context cards kept separately.
- The finance folder was preserved on unmerged branches. It disappeared from the working tree when the branch changed to `main`; the pull did not delete it. This change set now includes those finance and readiness reports alongside the maps.

## Question

How should the supplied assumption maps be improved and integrated with this repository's research reports, and why is the finance folder absent from `main`?

This is a method and document review. It is not a new market scan. Company observations in the supplied PDF and earlier reports remain source-specific desk research; this review adds no interviews, paid use or lender decisions. The geography, founder access, capital and desired business scale are still planning inputs to establish.

## Findings

### 1. What to keep, and what to change

The PDF is more developed than the earlier pasted summary: it separates several purchases, counts independent firms, distinguishes actual payment from administrative progress, considers other bottlenecks and includes adverse outcomes. These are already in the supplied document, especially pages 4-7. [S1]

Strategyzer's mapping method prioritizes precise hypotheses by importance and evidence; its Test and Learning Cards connect a hypothesis to measurements, observations and action. The register and workflow below adapt these methods to this repository. They are a proposed working process, not a validated startup scoring formula. [M1-M3]

| Improvement | Concrete change | Why it helps |
| --- | --- | --- |
| Identify the offer behind each claim | Attach an offer ID, buyer, purchase trigger and delivery unit to every claim | A paid site review supports that offer, without implying a maintenance or financing sale |
| Separate observations from hypotheses | Keep vendor observations in a context register and link the claims they inform | A service plan proves an alternative exists; it does not prove a maintenance gap or demand for our service |
| Show evidence direction | Give every claim separate importance, evidence-strength and conclusion fields | Repeated records can refute a critical claim; leftward movement must not silently mean success |
| Preserve an audit trail | Keep stable source IDs, dated tests, evidence links and wording revisions | Later reports can say exactly what changed without rewriting the original analysis |
| Split claims at test time | Split payment, profitable delivery and repeat demand into linked child IDs | A purchase alone cannot establish positive contribution or retention |
| Make thresholds decision-specific | Record the minimum buyer benefit, fee, cost and frequency needed; predeclare the next action | Small discovery samples guide the next test rather than establish industry prevalence or business viability |

Continuous placement within the quadrants is optional. Clear definitions and evidence links are more useful initially than precise coordinates that cannot be justified. Importance changes when the offer changes; evidence strength changes when relevant observations arrive. A completed test alone changes neither.

Use these independent fields:

| Field | Working labels | Interpretation |
| --- | --- | --- |
| Importance | critical / important / later | Consequence if false for this particular offer |
| Evidence strength | none / indirect / direct-limited / direct-repeated | Relevance, inspectability, independent firms and limits; not a probability |
| Conclusion | untested / supported / contradicted / inconclusive | Direction of current evidence for the exact claim |
| Test state | not run / in progress / completed | Execution state, separate from the conclusion |

**Example, hypothetical:** if contract and invoice records show that customers reimburse every return visit, A-R1 can acquire direct contrary evidence. It should move left with `contradicted`, and the next recommendation might be to test the customer as payer. Do not label the integrator-payer hypothesis supported or quietly rewrite its old wording.

### 2. Three maps, separate routes to a first sale

The [living register](../assumptions/robotics-services.md) preserves the original IDs with A/B/C prefixes, and separates nine possible offers. Direct financing remains conditional because no capital product or risk bearer has been chosen. Stocking inventory and prototype kits remain later possibilities.

| Map | First route to test | Distinct branches | First critical uncertainty |
| --- | --- | --- | --- |
| A: readiness, deployment, maintenance | One pre-dispatch review for a fixed-price integrator repeating one warehouse mobile-robot family | Coordination sold separately to a project owner; authorized maintenance sold to the site budget owner | Does the proposed payer bear enough preventable cost, and can a reviewer detect an actionable issue before dispatch? |
| B: financing and valuation | Evidence for one specific funding condition, reviewed by the actual approver | Residual valuation for one arm family; direct financing with a separate capital/risk model | Is missing evidence actually the binding condition, and can an outside provider clear it? |
| C: supply chain | Exact approved parts for one non-safety part family, bought directly by the customer | Engineering-funded substitution support; manufacturer-funded recovery after design changes | Can an alternative source change the feasible build date or verified expense after approvals and other constraints? |

**A:** Cost ownership comes before a payment offer. Detection and follow-up are different problems: a checklist cannot fix a known issue if nobody can act. The existing readiness report also distinguishes installation, acceptance, productive output and realized cash benefit. [R1]

**B:** Name the financial event: initial approval, a draw/funding release, or monitoring after funding. Specify the borrower, payer and approver separately. A document service does not establish valuation demand, and a valuation service does not establish viable direct lending. The existing finance reports already separate borrower credit from fixable evidence gaps and propose a live financier decision plus a paying buyer. Carry those distinctions into tests. [R2-R3]

**C:** Keep the chain explicit: written quote → approved source/part → actual delivery → qualification if needed → feasible build → verified economic benefit. An earlier quote or available substitute is insufficient if another component still blocks the build. Compare inventory recovery with the buyer's existing alerts and actual cancellation/reuse rights. These are test-design recommendations, not established gaps.

### 3. Economic value should set the next threshold

Use observed records to populate these relationships before choosing a price or a minimum success rate. These are proposed calculations, not forecasts:

- **Buyer benefit:** incremental expense avoided or cash benefit attributable to this intervention, minus the buyer's added review/implementation effort. Count only what the payer retains.
- **Provider contribution per job:** collected fee minus replacement-cost labor, travel, data/specialist costs, rework and other direct delivery costs. Allocate sales and fixed costs separately.
- **Repeatable annual contribution:** contribution per job × eligible paid jobs per account per year × reachable accounts. Check team capacity and acquisition costs rather than multiplying by all robot installations.
- **Earlier-cash interest benefit:** amount advanced × annual borrowing rate × calendar days saved / 365. The PDF's illustrative $100,000 × 12% × 10 / 365 is about $329, not enough by itself to justify a $1,000 service fee. The rate and amounts are illustrative, not current financing terms. [S1, A1]

Avoid double-counting: readiness, sourcing and funding coordination may all improve the same project. Allocate a benefit once and show the causal contribution of each intervention. Technical uptime, released staff hours and spendable cash savings should remain separate measures.

The PDF's purchase and case-count rules are useful starting screens. Passing them warrants the next test only. A small paid sample does not establish retention, a profitable delivery model or a venture-scale market. Full portfolio decisions remain with the user under [FRAMEWORK.md](../../../FRAMEWORK.md).

### 4. Initial test cards

These three designs are ready for recruitment planning. **Owner: unassigned; status: not run; results: none.** Do not begin the observation window until the owner, records, eligibility, exclusions and time limit are fixed. Thresholds below are provisional discovery rules adapted from the PDF; approve their fit to the chosen offer before execution and log later changes.

Use the PDF's shared access check as a separate gate: approach 15 firms per chosen offer through one channel over two weeks; aim for three eligible buyers and two that share a redacted record or a walkthrough. This is a proposed access test, not authorization to contact anyone. An access failure calls for a different channel or record format; it is not evidence that the underlying problem is absent. [S1]

#### A-T1: Who bears the avoidable cost?

- **Assumption:** A-R1. In the selected fixed-price deployment segment, integrators bear preventable return-visit or crew-day costs that could justify a pre-dispatch service.
- **Records / cohort:** Ten consecutive completed installations across at least three firms, including smooth launches. Match contracts, change orders, dispatch dates, timesheets, travel invoices and the dates site evidence first existed. Analyze one comparable robot/task family.
- **Primary measure:** Jobs with at least one avoidable return trip or full crew-day borne by the integrator / all ten jobs. Show the separate firm count and dollar amounts; subtract customer reimbursements.
- **Attribution:** The blocker must have been observable before dispatch and an owner must have had time to act. Record detection opportunity and actionability separately; hindsight judgment does not prove A-R2's detector accuracy.
- **Support screen:** At least three of ten jobs across two firms meet that definition. Record whether the recoverable value could cover the proposed fee; if it cannot, narrow the offer before a paid test.
- **Contradiction screen:** A complete cohort has zero qualifying jobs, or contract/invoice evidence shows the selected integrator never bears the targeted cost. Recommend revising the payer or segment; do not generalize to all integrators.
- **Otherwise:** Inconclusive, including inaccessible cost records or one concentrated problem account.
- **Time / cost limit:** Proposed two-week analysis window after access; monetary budget and replacement hourly cost must be set before recruitment.
- **Next decision:** If supported, test A-R2 with only records available before dispatch, then make A-R3 paid offers. If the customer bears the cost, investigate that payer before changing the claim.

For A-R2, the PDF's five-problem/five-smooth blinded sample is a diagnostic comparison. It can test missed-blocker detection and unnecessary holds, but its constructed 50% problem rate cannot estimate prevalence. Freeze the checklist before reviewing a held-out sample, and value false holds as well as missed blockers.

#### B-T1: Can the file clear the actual funding condition?

- **Primary assumption:** B-F1. Missing or inconsistent evidence, rather than unfinished work, borrower credit, a dispute or contractual timing, is the last condition delaying a defined cash receipt.
- **Records / cohort:** Ten consecutive eligible milestones across at least three integrators. Reconcile work completion, acceptance, invoice, eligibility, last-open-condition, approval and actual cash-receipt dates against the agreement. Record normal cases too.
- **Primary measure:** Milestones delayed at least five business days solely by missing/inconsistent records / all ten milestones; show independent firms and the amount delayed. Calendar days are used separately for interest arithmetic.
- **Support screen:** At least three of ten across two firms meet that definition, with the actual approver confirming which item blocked release. Estimate the payer's benefit before quoting the service.
- **Contradiction screen:** A complete cohort has no record-only delays, or a non-documentary condition always determines the cash date. Recommend dropping the acceleration claim for this segment; an admin-effort offer would need its own evidence and payment test.
- **Otherwise:** Inconclusive, including inability to reconcile cash receipt or determine the binding condition.
- **Secondary check, B-F2:** Show a redacted sample package to three actual approvers/funders. The PDF's two willing live-file reviewers is a recruitment screen; comments or agreement to review do not establish actual acceptance. Record B-F2 separately and require live use before calling it supported.
- **Time / cost limit:** Proposed two-week review after access; budget and specialist cost to be set before recruitment.
- **Next decision:** Only if the condition is causal and third-party preparation is permitted, test B-F3 prospectively and B-F4 with a paid offer. Valuation requires a separate B-V1 binding-constraint test.

Prospective acceleration needs an expected payment date recorded before intervention, the actual receipt date and all other open conditions. Approver attribution alone is provisional; report other explanations and avoid a causal claim stronger than the comparison permits.

#### C-T1: Does the part change the build date or cost?

- **Assumption:** C-S1. Shortages in one selected approved part family change feasible build dates or cause verified extra spend for the intended purchasing buyer.
- **Records / cohort:** At five integrators, review the last three late orders in that family within 90 days plus each firm's full order count for the same window. Record firms with no late orders. Match promised/actual dates, other blockers, build schedules and expedite invoices.
- **Primary measure:** Firms with at least one documented part-caused build delay or verified incremental expense / all five firms. Report delay events and extra-spend events separately; calculate any within-firm late-order rate against the full eligible order count.
- **Support screen:** At least three firms show a qualifying event with a named buyer who retains the benefit. Quantify the value remaining after approval, inspection and search costs.
- **Contradiction screen:** Complete records at all five firms show no qualifying event: other constraints always set the build date and no incremental spend arose. Recommend another part family or offer.
- **Otherwise:** Inconclusive, including incomplete schedules, unknown denominators or disputed expense attribution.
- **Time / cost limit:** Proposed two-week review after access; budget and procurement effort to be set before recruitment.
- **Next decision:** If supported, run C-S2 alongside current purchasing without buying stock, then test a paid search under C-S3. Substitutes need their own C-Q1/Q2 approval and net-time tests.

The late-order cases explain failure mechanisms; they do not estimate sector-wide shortage rates. Count events within firms separately from independent firms, and distinguish promised arrival, delivered arrival and build impact in the live comparison.

### 5. Where the finance folder went, and what this change includes

At inspection, `main` was `719d6c7`. The following commits were preserved locally and were not ancestors of `main`. [G1]

| Branch / commit | Contents |
| --- | --- |
| `codex/physical-ai-finance-research` and its origin tracking branch, `906dccb` | `spaces/physical-ai/reports/finance/README.md`, the financing value-chain report and the financing-information-requirements report, plus six source-note files |
| `codex/physical-ai-site-readiness-roi`, `b67bb57` | The finance commit above, plus the site-readiness/ROI report and its notes |

The session switched from the readiness branch to `main`. Git then displayed `main`'s tracked files, where those reports had never been merged. The later fast-forward pull brought in other research, not those branch commits. No deletion of financing paths was found in the inspected history. [G1]

The finance branch's README places financing research under `reports/finance/`, while general site-readiness/ROI research belongs in the parent `reports/` folder. [R2] The original branch snapshots can still be read without changing the working tree:

```sh
git show codex/physical-ai-finance-research:spaces/physical-ai/reports/finance/README.md
git show codex/physical-ai-site-readiness-roi:spaces/physical-ai/reports/2026-12-18-site-readiness-and-roi.md
```

At the user's subsequent request, this PR also imports the [finance folder](finance/README.md), [site-readiness/ROI report](2026-12-18-site-readiness-and-roi.md) and their supporting notes from `b67bb57`. It preserves all dated research and source notes unchanged, adds navigation from the current indexes and links the finance index to Map B. The PR targets `main`, bringing the maps and their underlying research into one reviewable change.

Existing proposals at inspection were [finance PR #3](https://github.com/arulthileeban/ideation/pull/3), [readiness PR #4](https://github.com/arulthileeban/ideation/pull/4) targeting the finance branch, and [readiness PR #5](https://github.com/arulthileeban/ideation/pull/5) targeting `main`. Their relevant report content is included here. [G2]

## Evidence

| ID / claim | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| S1: three maps, hypotheses, context cards, tests and proposed thresholds | [Original PDF](../sources/2026-12-21-robotics-assumption-maps/Robotics_Assumption_Maps.pdf) | Internal date 2026-12-19 / inspected 2026-12-21 | Seven pages visually reviewed and text-extracted; test designs, not results. Vendor examples not independently checked here |
| S2: earlier discussion and intended three areas | [Supplied background](../sources/2026-12-21-robotics-assumption-maps/pasted-background.txt) | Supplied / read 2026-12-21 | Earlier conversational material; accompanying HTML not supplied; not customer evidence |
| M1: prioritize precise claims by importance and evidence | [Strategyzer assumption mapping](https://www.strategyzer.com/library/how-assumptions-mapping-can-focus-your-teams-on-running-experiments-that-matter) | 2020-08-04 / read 2026-12-21 | Practitioner method; does not validate our categories, thresholds or venture |
| M2: hypothesis, test, measurement and success threshold | [Strategyzer Test Card](https://www.strategyzer.com/library/validate-your-ideas-with-the-test-card) | 2015-03-05 / read 2026-12-21 | Practitioner method; our test designs are adaptations |
| M3: observation, inference and action after testing | [Strategyzer Learning Card](https://www.strategyzer.com/library/capture-customer-insights-and-actions-with-the-learning-card) | 2015-03-09 / read 2026-12-21 | Practitioner method; observations and interpretation should remain distinct |
| R1: prior readiness research distinguishes whole-application readiness and realized benefit | [Site readiness and ROI](2026-12-18-site-readiness-and-roi.md), imported from `b67bb57` | Report 2026-12-18 / inspected 2026-12-21 | Preserved desk research; not new customer validation |
| R2: finance report layout, prior hypotheses and proposed live-decision/paid-buyer gate | [Finance index](finance/README.md) and [financing value chain](finance/2026-12-18-robotics-financing-value-chain.md), original research from `906dccb` | Reports 2026-12-18 / inspected 2026-12-21 | Finance market claims not independently rechecked; living index extended with map links |
| R3: approval, draw and monitoring distinctions; proposed decision-change and payment check | [Financing information requirements](finance/2026-12-18-financing-information-requirements.md), imported from `906dccb` | Report 2026-12-18 / inspected 2026-12-21 | Draft source-specific public requirements; no universal robot telemetry checklist established |
| G1: branch contents, ancestry and absence from main | Local `git branch -a`, `git log`, `git ls-tree`, `git show` and ancestry inspection; [source provenance](../sources/2026-12-21-robotics-assumption-maps/README.md) | 2026-12-21 | Local and origin-tracking refs at inspection, not a claim about future remote state |
| G2: existing finance/readiness PRs and target branches | [PR #3](https://github.com/arulthileeban/ideation/pull/3), [PR #4](https://github.com/arulthileeban/ideation/pull/4), [PR #5](https://github.com/arulthileeban/ideation/pull/5); inspected with `gh pr list` | 2026-12-21 | All were open at inspection; status may change after this snapshot |
| A1: illustrative interest savings | $100,000 × 0.12 × 10 / 365 = $328.77 | Recalculated 2026-12-21 | Arithmetic using the PDF's hypothetical inputs; not a market rate or financing recommendation |

All other judgments, offer definitions and test designs above are proposed analysis. They do not establish demand, willingness to pay, unit economics or founder fit.

## Assumption update

| Assumption ID | Before | After / evidence date | Implication / next test |
| --- | --- | --- | --- |
| A-R1, B-F1, C-S1 | Proposed claims in the supplied PDF | Still untested, 2026-12-21; no field evidence added | Draft A-T1, B-T1 and C-T1 focus the first record reviews |
| All 30 imported hypotheses | Visual map plus proposed test pages | Stable IDs, offer links and separate evidence/conclusion fields in the current register | Update only after an actual evidence report; one offer's sale does not validate another |
| Nine published context cards | Placed beside startup assumptions | Separated into a context register, with claim-specific limits | Use to frame questions and alternatives; verify live claims before relying on them |

## Implications

Use `reports → assumption ID → current register → next test` as the ongoing loop. The [framework](../../../FRAMEWORK.md) and [assumption-map template](../../../templates/assumption-map.md) now define the fields; idea records link to their canonical map; relevant dated reports record which assumptions changed; [experiment reports](../../../templates/experiment.md) retain the baseline, primary metric, raw counts and learning.

The older reports remain dated snapshots. Their content is imported unchanged; the living finance and space indexes link to this review and the current map so readers can follow the later assumption work.

Start by checking evidence access with the intended buyers. Choose the first field test based on records available and the uncertainty it can resolve; there is no new evidence here establishing a winner among the three maps. Any recommendation to shortlist, park or reject follows the user's decision process.

## Open questions

- Is the target a service business, a software product, a financing balance sheet, or a service used to discover a later product?
- Which geography, robot family, part family and repeatable customer segment can we actually access?
- Can buyers share the contracts, invoice dates, cost records and order histories needed to reconstruct a binding condition?
- What minimum fee, contribution, case frequency and reachable account count meet the founder's goals?
- For Map B, which specific approval, funding-release or monitoring workflow should receive the first live test?
