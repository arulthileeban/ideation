# Physical AI — five-pass research synthesis

- **Space:** physical-ai
- **Date:** 2026-12-15
- **Type:** idea evaluation
- **Status:** draft; desk research, no customer validation
- **Review status:** all five passes completed; independent desk-review audit and local document checks passed
- **Objective / constraints:** Evaluate primitives and competition before choosing further discovery. Founder robotics experience, capital, customer access and business ambition remain unknown.

## Summary

- **The earlier evaluation was a domain screen, not a systematic primitive or competitor assessment.** The new [architecture](2026-12-15-primitives-and-architecture.md) and [competitive landscape](2026-12-15-competitive-landscape.md) examine the dependencies from embodiment to repeated task delivery.
- The initial manipulation-regression idea has substantial direct overlap: Foxglove documents a grasp-regression workflow, SignalFlag offers evaluation orchestration, and Roboto offers automated failure-analysis/data workflows. Generic acceptance tooling has no demonstrated differentiation on this evidence. [S01–S03]
- Replay, simulation, hardware tests and field acceptance answer different questions. A release dashboard cannot establish the unobserved physical outcome of a different action; an acceptance product needs a specific testable boundary. This is an engineering conclusion, not a measured vendor comparison.
- **Next research should establish an unmet release or operating requirement against configured existing tools.** A task-specific integration or physical test workflow may be worth investigating, but remains a hypothesis rather than an inferred gap.
- Five passes improve coverage and change the recommendation; they do not prove global completeness, field reliability, attractive economics or founder fit.

## Question

How does a deeper examination of the technical primitives, open alternatives and commercial competition change the original Physical AI opportunities?

## Findings

### 1. Iteration record

The five passes below were completed as successive reviews of the same assessment. Preparatory suggestions were not counted as completed draft reviews. The independent reviewer read the revised reports, synthesis, README and scorecard, including the final perception/world-model additions, before the final verdict.

| Pass | Input and test | Findings carried into the next version | State |
| --- | --- | --- | --- |
| 1 — Primitive decomposition | Expand from model/fleet categories into the physical execution and learning loops | Create P01–P16 from embodiment/calibration to service/retirement, with data rights, physical acceptance and owner boundaries | Complete; architecture report |
| 2 — Competitor mapping | Compare models, open components, infrastructure, integrated stacks and vertical task providers | Create C01–C33 plus five adjacent-sector contexts; distinguish offered tools, pilots, operating accounts and planned deployments | Complete; competitive report |
| 3 — Adversarial review | Root and independent reviewer read both full drafts and challenge layers, rights and gaps | Require explicit readiness, hardware tradeoffs, correct utilization denominator, public access/price checks and current naming; test exact regression overlap rather than assuming an empty category | Complete; review requests incorporated in revised reports |
| 4 — Revised opportunity analysis | Reassess all four earlier candidates against applicable substitutes | Mark generic regression tooling insufficiently differentiated; update the scorecard, economic gate and configured-incumbent baseline before a custom trial | Complete; this synthesis and scorecard |
| 5 — Evidence and coverage audit | Independent revised-artifact review and primary-source spot checks; root checks IDs/ranges, links, counts and preservation | Added concrete perception/world-model alternatives, C34 and a primitive-to-alternative crosswalk; verified pricing/name and asset-license distinctions. No blocking issues remained. All 145 local links/anchors across both spaces' 19 checked files resolve; historical content and decisions are unchanged | Complete; sector, field and commercial limits below remain open |

### 2. What the primitive map should decide

Our proposed unit of value is **correct completed work under the buyer's operating conditions**, rather than a model score, a single successful grasp or a robot's active time. Decompose that outcome before selecting tools: the system must sense the relevant condition, estimate state, choose an action, execute it, detect success or failure, recover where possible and record the result. The [architecture report](2026-12-15-primitives-and-architecture.md) supplies the detailed interface and failure map. [S04]

Two loops need separate owners. The operating loop performs the task within timing and execution limits. The improvement loop captures outcomes, curates examples, trains/configures a revision and tests it before rollout. Fast iteration in the second loop does not remove the physical constraints of the first.

For each dependency, identify who can modify the controller, provide drivers/calibration, approve data capture, run the necessary tests, authorize a release and service the hardware. A model API may be easy to access while customer trial access, proprietary outcomes and integration labor remain limiting. Those are delivery questions to establish with the specific buyer.

### 3. What the new competition changes

Foxglove's guide makes the overlap unusually concrete: it uses grasp outcomes, held-out recordings, a versioned test dataset and comparisons between revisions. SignalFlag's product covers hardware, simulation and replay evaluation. Roboto describes failure investigation and curated data workflows. These inspected capabilities challenge the original generic product, even though their incremental effectiveness on a target team's process remains untested. [S01–S03]

SignalFlag's public pricing includes a free entry tier with usage charges beyond included compute, so “affordable testing for smaller teams” is not a defensible position without an actual workload and contract comparison. This is an interpretation of the offer, not a finding that all deployments are inexpensive. [S05]

Do not rescue the idea by asserting that competitors lack some undocumented feature. A possible missing task/outcome definition or physical sign-off process needs direct evidence. Nor does the existence of a powerful toolkit settle the purchasing question: the buyer could still have costly integration work. Establish whether that work repeats enough to support software, is primarily a service, or is already handled by an integrator.

### 4. Reassess the four proposed opportunities

The rows are our judgments. Detailed provider capabilities and maturity/access limits are in the [competitive report](2026-12-15-competitive-landscape.md). [S06]

| Earlier hypothesis | Strongest comparison required | Smallest potential distinction to test | Evidence that would contradict a new standalone product |
| --- | --- | --- | --- |
| Manipulation regression acceptance | Foxglove, SignalFlag, Roboto, training/simulation tooling and the release team's own tests [S01–S03] | One buyer's consequential task-specific acceptance requirement that existing configured tools cannot meet economically | Existing tools perform the required gate; outcome labels or hardware trial access are unavailable; or no separate budget exists |
| Material-handling exception diagnosis | Fleet/data operations tools, OEM remote support and internal engineers [S06] | A documented exception with a measurable resolution burden and usable evidence beyond the existing workflow | An existing agent/dashboard/support procedure resolves it; most cost is unavoidable physical intervention; or integration cost consumes savings |
| Repeated-cell commissioning evidence | Integrated development/deployment platforms, OEM simulation tools and integrator acceptance services [S06] | A genuinely repeated configuration/task acceptance requirement with evidence reuse across sites | No reuse, no access to approved acceptance process, or customer already buys the service in an integrator contract |
| Inspection-to-maintenance workflow | Robot vendor operations software, inspection analytics and the plant's maintenance system [S06] | A recurring equipment-specific decision with actionable evidence and an accountable maintenance owner | Existing inspection/asset software meets the need; observations do not change maintenance decisions; or data access is blocked |

A vertically integrated machine supplier may compete for the customer's task budget without selling a general platform. Open components may lower implementation cost without supplying a managed service. An internal engineering team is an alternative even when it has no published product page. These categories must remain separate in the comparison.

### 5. An economic gate before product work

Analytical model, not a cost benchmark:

**Cost per accepted physical task = allocated equipment/financing + commissioning + operating compute + maintenance + supervision/intervention + failure/rework + supporting integration, divided by accepted completed tasks.**

For a software candidate, separately calculate retained engineering/service value and the vendor's cost of delivery. An assumed team saving 400 engineer-hours/year at an assumed $100/hour creates $40,000/year in gross labor value. A hypothetical $36,000 annual contract leaves little customer surplus before integration and any new review work. Those inputs are invented to expose the gate, not a claim about robotics teams or a price recommendation.

Record physical test time, task/setup variation, customer-specific adapters, labeling, on-site visits and ongoing review. A large cumulative task count does not establish low intervention cost, and an annual recurring invoice does not establish software-like delivery economics. The companion reports distinguish offered capabilities, pilots and reported operations rather than treating them as equivalent ROI evidence. [S04, S06]

### 6. Revised next investigation

Keep the [manipulation scorecard](../ideas/manipulation-regression-acceptance.md) unvetted. Before its proposed historical trial:

1. Reconstruct a recent release decision with a deployment team, including its current tools and approved physical test process. Identify a consequential failure that the current process could not evaluate adequately.
2. Separate missing data, missing test definitions, orchestration friction and unavailable hardware access. These can require different products or services.
3. Configure or price the strongest applicable existing solution for that requirement. Confirm actual access, licensing, infrastructure and integration work rather than comparing only public taglines.
4. Ask the release/budget owner whether an incremental product would change a real decision and merits a paid test. If current tools are adequate, record contradiction of the generic product hypothesis.
5. Only then run the predeclared comparative study, including a configured-incumbent baseline and known release-blocking failures. Review-time savings do not establish safety or improved physical task performance; subsequent site-controlled trials would test those separately.

All steps are proposed and **not run**. The cheapest next learning may be evidence that a new product is unnecessary.

### 7. Coverage and remaining limits

| Dimension | What is covered | What remains unresolved |
| --- | --- | --- |
| Technical primitives | 16 stable rows; four operating/learning loops; interfaces, owners, failure tests, readiness, hardware tradeoffs and asset-specific rights [S04] | No implementation, model bake-off, contact-fidelity benchmark or site acceptance trial |
| Core competition | 34 product/ecosystem profiles across models, perception/spatial-world tools, open components, data/evaluation, fleet/application platforms and integrated task suppliers; comparisons for all four prior workflows [S06] | Profiles are not 34 independent companies; not a market-share census or full supplier-consolidation review |
| Wider sectors | Five contextual comparisons: road autonomy, drones, agriculture, heavy equipment and medical systems [S06] | These are representative architecture/channel contexts, not equally deep sector diligence or a comparison of autonomy levels |
| Commercial evidence | Named customer/operator accounts where available; pilots and forward-looking commitments separated from operations; public entry offers distinguished from target total cost [S05–S06] | No independent comparable fleet economics, intervention burden or retention data |
| Startup viability | Task denominator, capital/service/integration costs, control/data rights and competitive disconfirmation gate | No validated budget, repeat demand, founder access, scalable delivery or product advantage |

Specialist sensing/actuation, broader data-collection services, consumer floor robotics, regional ecosystems and sector-specific procurement remain explicit follow-up areas. Their limited treatment is not evidence of low importance or weak competition. Select the next deep dive using customer access and an actual physical task, rather than treating this map as exhaustive.

## Evidence

All sources checked **2026-12-15**. Companion reports contain the wider primary-source registers. Candidate judgments, equations and numerical examples above are our synthesis.

| ID / claim supported | Source | Source / checked date | Evidence type / limitation |
| --- | --- | --- | --- |
| S01 — Documented incident/outcome-to-regression workflow | [Foxglove testing guide](https://docs.foxglove.dev/docs/data/datasets/testing) | Living docs / checked 2026-12-15 | Specific workflow instructions; no independent customer comparison or physical-outcome guarantee |
| S02 — Hardware, simulation and replay evaluation offer | [SignalFlag product](https://signalflag.ai/product) | Living page / checked 2026-12-15 | Vendor capabilities; no target-task effectiveness test |
| S03 — Failure analysis and data workflows with agents | [Roboto Agents launch](https://www.roboto.ai/blog/agents-launch/) | 2026-07-21 / checked 2026-12-15 | Vendor announcement with attributed customer examples; no independent comparison |
| S04 — Primitive interfaces, physical/learning loops and evidence limits | [Primitives and architecture](2026-12-15-primitives-and-architecture.md) | 2026-12-15 | Companion technical synthesis; no implementation or physical tests |
| S05 — Public entry tier and additional usage economics | [SignalFlag pricing](https://signalflag.ai/pricing) | Living page / checked 2026-12-15 | Public offer, not a complete workload or enterprise quotation |
| S06 — Wider product, access and deployment comparisons | [Competitive landscape](2026-12-15-competitive-landscape.md) | 2026-12-15 | Companion desk research; underlying primary sources and limits in its Evidence table |

## Implications

The initial regression-acceptance suggestion is now a **conditional route for problem discovery**, with stronger competitive counterevidence than the original evaluation showed. It should not be treated as a differentiated startup thesis until an actual buyer establishes what is missing beyond existing tools and integrations.

No portfolio status is changed. The older domain report remains a dated baseline; the living scorecard and this synthesis carry the updated interpretation. `DECISIONS.md` remains unchanged.

## Open questions

- Which reachable teams have paid production work, recurring consequential release decisions and accessible evidence?
- What are the actual effort and limits of the configured incumbent on the selected workflow?
- Who owns labels, recordings, model outputs, customer-site footage and permissions for reuse?
- What share of failure cost can software change, versus physical redesign, commissioning or intervention?
- Which sectors, regions and procurement channels should receive dedicated diligence after founder constraints are known?
- What comparative field, renewal and contribution evidence would change the domain or product assessment?
