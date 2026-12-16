# Physical AI — domain evaluation

- **Space:** physical-ai
- **Date:** 2026-12-15
- **Type:** domain evaluation
- **Status:** draft; desk research, no customer validation
- **Objective / constraints:** Business ambition, capital, robotics experience, geography and customer access are unknown. Recommendations assume a small founding team exploring an initial product; this is an explicit working assumption, not a statement of founder fit.

## Summary

- **Physical AI is an attractive search area with difficult entry.** Start with an expensive failure in an existing robot workflow. Building a general-purpose robot or foundation model requires a different resource and access profile from building a narrow operations product. This is our assessment, not a portfolio decision.
- There is substantial deployed automation: IFR reports five million industrial robots operating in 2025; DHL reports more than 9,000 robots across its network in November 2026. Neither count measures the installed base of generalist AI robots. [E01, E03]
- Generalist models and developer access advanced in 2026, including Gemini Robotics 2, Physical Intelligence's Pi API beta and LeRobot 0.7. These releases support experimentation; their existence does not demonstrate customer payback. [E07–E10]
- Commercial evidence is uneven. Stretch has a named commercial customer base; GXO has an operating Digit deployment and announced additional sites for 2027; BMW describes its Leipzig humanoid work as a pilot. Keep those categories separate. [E04–E06]
- **Recommended discovery target:** A robotics team's recurring manipulation failures, their release acceptance process and the cost of diagnosing regressions. Existing tools already cover data replay and fleet operations, so demand for a separate product remains the central uncertainty. [E11–E13; recommendation]

## Assessment

| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Opportunity potential | High at the domain level; individual products unproven | Existing factory and logistics automation establishes buyers and operating workflows. Model access creates new technical options. Counts are context, not our addressable revenue. [E01–E04, E07–E10] | Medium: good primary deployment evidence, no interviews or purchase evidence for our candidates |
| Entry difficulty | High | Hardware integration, task variation, intervention, deployment and safety all affect delivery. Competing data and operations products already exist. [E05, E07, E09, E11–E14] | Medium; actual difficulty depends on workflow and founder access |
| Founder fit | Unknown | No evidence on relevant experience, relationships, runway or sustained interest | Unknown |

## Scope and boundary

For this repository, **physical AI** means learned perception, planning or control used through an embodied machine: robot manipulation, navigation, mobile inspection, autonomous equipment and the infrastructure needed to develop or operate them. A humanoid is one possible body, not the definition of the market.

[IoT + smart homes](../../../archive/iot-smart-homes/) covers connected-device sensing, home/building automation, interoperability and operations using installed actuators. A thermostat agent belongs there; a robot that physically handles laundry belongs here. Sensors, edge compute and remote operations overlap. Assign a project by its main buyer workflow and execution risk, and cross-link it rather than maintaining duplicate research.

## What is real, and what is still a hypothesis?

### Existing automation supplies the commercial baseline

IFR's September 2026 releases describe more than 600,000 industrial robot installations and almost 250,000 professional service robot shipments in **2025**, with transport/logistics the largest professional category. These are broad robotics categories, including systems that do not use modern generalist policies. The public summaries do not establish an obtainable software market. [E01, E02]

DHL's November 2026 account separates its existing robot fleet from pilots of adaptive robotics. Boston Dynamics reported more than 50 million boxes unloaded by Stretch across commercial customers in December 2026. These customer/operator and supplier accounts establish operational use, but do not disclose comparable margins, downtime or intervention rates. [E03, E04]

GXO's October 2026 release reports more than 100,000 totes moved at its existing Georgia site under a multi-year commercial arrangement. Additional North Carolina and Tennessee deployments are expected in early 2027. An announced expansion is evidence of customer commitment; it is not evidence those sites are operating today. [E05]

BMW's September 2026 Leipzig announcement explicitly calls its deployment a pilot. Its existence supports industrial experimentation, not a general claim that humanoids have displaced conventional cells or achieved attractive fleet economics. [E06]

Domestic robotics also includes established narrow products. Matic's press register describes its floor-cleaning robot as operating in more than 18,000 homes in a November 2026 interview. Treat that as a company-curated claim, but do not confuse uncertainty about general-purpose home humanoids with an absence of robots performing useful physical work in homes. [E18]

### Generalist capability and access improved

Google's July 2026 release distinguishes a high-level reasoning model from motor-action and on-device models. The reasoning product is publicly accessible; the latter are offered to early-access partners. Its published manipulation results vary substantially by task, and Google acknowledges continuing multifinger difficulties. This is useful evidence against treating a compelling demonstration as universal reliability. [E07]

Physical Intelligence reported broader generalization with π0.7 in April 2026. Its October API beta offers managed fine-tuning and hosted inference, and describes connectivity challenges in some early applications. LeRobot's November 0.7 release adds integrated data, training and deployment capabilities. NVIDIA's July GR00T tooling describes a simulation-to-training-to-evaluation workflow. These are enabling products and vendor research accounts, not independent measurements of installed-customer ROI. [E08–E10, E15]

**Interpretation:** The opportunity is expanding from hand-programming every behavior toward adapting learned policies. The commercial bottleneck can still be the surrounding workflow: obtaining representative examples, defining success, recovering from exceptions and deploying across sites. Which bottleneck deserves a standalone company must be discovered with buyers.

## Ecosystem and value chain

Representative examples, not an exhaustive ranking. Descriptions below refer to inspected public materials; product claims do not verify market share or superiority.

| Layer | Examples / evidence | Startup implication — our interpretation |
| --- | --- | --- |
| Models and adaptation | Google Gemini Robotics; Physical Intelligence π models/API; NVIDIA GR00T [E07–E09, E15] | Use available models where possible. A model wrapper needs an advantage in workflow, data, distribution or delivery. |
| Training, simulation and evaluation | LeRobot; NVIDIA Isaac/GR00T workflow [E10, E15] | Generic training and benchmark plumbing faces capable open alternatives. Real task acceptance and field-to-test conversion may differ. |
| Data collection and debugging | Foxglove advertises synchronized replay, data management, search and agents [E11] | “Robot observability” alone is insufficient differentiation. Integrating with an existing data system may be more credible. |
| Fleet operations and intervention | InOrbit; Formant; Agility Arc within GXO's deployment [E05, E12, E13] | Fleet monitoring, orchestration and teleoperation are occupied categories. A new entrant needs a specific unsolved exception or buyer. |
| Machines and task delivery | Stretch unloading; Digit material handling; BMW's humanoid pilots [E04–E06] | Compare against a purpose-built machine, current integrator and manual process before choosing a humanoid. |
| Domestic robots | 1X's NEO announcement includes an expert-assisted learning workflow [E16] | Household generality, assistance and service cost need direct verification. A preorder announcement does not establish paid repeat autonomy. |

## Technical readiness and delivery constraints

The following are engineering judgments informed by the source evidence, not measured performance claims about our own product.

1. **Task completion is the unit of value.** Track correct finished items per scheduled hour, not only successful grasps or accuracy while active. Count setup, resets, charging, inspection, rejected work and human intervention. A robot can improve a local metric while slowing the overall line.
2. **Long tasks amplify failure.** As an illustrative calculation, twenty independent steps each succeeding 95% of the time yield only `0.95^20 ≈ 36%` end-to-end completion. At 99%, the result is about 82%. Real failures are often correlated, so this is a teaching example, not a forecast. Recovery matters alongside policy quality.
3. **Offline replay is not a physical trial.** Replaying logs can find regressions in perception or decision logic. It cannot prove the counterfactual contact forces, grasp outcome or scene after a different action. Use simulation for screening and real hardware for acceptance.
4. **Data quality is an operational problem.** Capture the object/configuration, policy version, environment, outcome and intervention. More video without outcome labels or permissions is not automatically valuable training data. Pi's iteration workflow and LeRobot's integrated stack illustrate the tools already available. [E09, E10]
5. **Control and recovery need explicit boundaries.** For an initial product, keep inference advisory or offline. Any later actuation needs a defined operating envelope, site acceptance, independent stop behavior and a responsible integrator. ISO's public listing distinguishes industrial robot requirements from robot application/integration requirements; full compliance was not assessed here. [E14]
6. **Service effort can dominate a software price.** Model adaptation may be fast while commissioning, proprietary APIs and on-site troubleshooting remain expensive. Record engineering hours and interventions per customer before claiming recurring software economics.

## Buyer/problem opportunities

All four are **unvetted product hypotheses**. The buyer roles, proposed prices, pain costs and channels below require discovery; the cited ecosystem evidence establishes alternatives, not willingness to pay us. No experiments have been run.

| Candidate | Buyer, workflow and current alternative | Possible first product / channel | Critical risk and kill criterion |
| --- | --- | --- | --- |
| **Manipulation regression acceptance** | User: field/ML engineer at a robot OEM with deployed picking or kitting cells. Buyer: head of autonomy or engineering. Trigger: a policy update breaks a previously working item/configuration. Current alternative to investigate: scripts, manual trials and existing replay/training tools. [E09–E11] | Turn one task's incident records into versioned acceptance cases, outcome review and a release comparison. Start with one robot stack and one task family. Reach buyers through manipulation integrators and OEM engineering teams. | Existing tools or internal scripts may be sufficient; outcome labels may be unusable. Stop this product hypothesis if qualified teams cannot supply incidents, identify release decisions it changes, or fund a distinct workflow after a manual trial. |
| **Exception diagnosis for deployed material-handling robots** | User: support lead investigating recurring stops. Buyer: OEM operations/support director, or integrator responsible for uptime. Current alternative to investigate: remote operator review, vendor dashboards, on-site visits. Existing InOrbit/Formant features are direct competition. [E12, E13] | For one robot family, combine the incident window with configuration and known recovery history; produce a reviewed diagnosis and recommended next step. Sell through an OEM support team. Initial operation remains advisory. | A natural-language dashboard is readily substitutable. Stop if the product cannot reduce diagnosis effort on held-out cases, or if integration/support costs consume the expected fee. |
| **Commissioning evidence for repeated robot cells** | User: integrator commissioning similar cells at multiple plants. Buyer: integration firm's delivery director; plant engineering approves acceptance. Current alternatives to investigate: bespoke checklists, spreadsheets and commissioning engineers. Safety scope must be agreed. [E14] | A task-specific acceptance pack linking configurations, tested variants, failure evidence and sign-off. Partner with one integrator already repeating one cell design; charge implementation plus maintenance. | Could remain project consulting with little repetition. Stop if most evidence cannot be reused across the next three comparable installations, or the buyer has no reason to pay separately from existing engineering services. |
| **Robot inspection-to-maintenance workflow** | User: reliability engineer reviewing robotic thermal/visual inspections. Buyer: plant maintenance/reliability manager. Current alternatives to investigate: manual inspection, existing robot software and maintenance-system workflows. Boston Dynamics already markets inspection capabilities. [E17] | For one equipment class, turn a repeat inspection into an evidence-backed work-order draft and human review queue. Partner with an inspection robot integrator; integrate into the customer's existing maintenance system. | Could be ordinary industrial analytics with weak robot-specific advantage. Stop if repeat routes do not produce actionable issues, data access is blocked, or existing asset software meets the need. |

### Revenue and unit economics: explicit scenarios

**Illustrative planning assumptions only, not market sizing evidence, pricing recommendations or a forecast.** The scenarios describe a possible initial business to test. The number of reachable buyers is unknown until a prospect list and conversion evidence exist.

| Product shape | Hypothetical customers × annual fee | Illustrative recurring revenue | What must be true |
| --- | --- | --- | --- |
| Regression acceptance | 10–30 OEM/integrator teams × $24k–$60k | $240k–$1.8m/year | Teams repeatedly release policies, own relevant data and will buy a dedicated workflow |
| Exception diagnosis | 10–25 OEM/support accounts × $30k–$80k | $300k–$2m/year | Each account has sufficient incidents and measurable support savings; integrations repeat |
| Commissioning evidence | 5–15 integrators × $20k–$50k recurring fee | $100k–$750k/year | Comparable cells recur; paid implementation is additional and must cover its delivery cost |
| Inspection workflow | 10–40 sites × $12k–$30k | $120k–$1.2m/year | Route coverage, issue frequency and review savings justify a site budget |

For any candidate, contribution equals revenue minus storage/compute, human review, support, integrations, travel and third-party fees. For example, an assumed $36k annual fee with $6k infrastructure and $18k annual service effort leaves $12k before acquisition and company overhead; those input costs are deliberately hypothetical. It is not attractive software economics merely because the output is called AI.

For hardware delivery, separately model equipment financing, installation, spare parts, utilization and field service. A nominal hourly labor comparison omitting those costs is incomplete. Expansion could add task families, sites or policy stacks, but cross-platform transfer and distribution are hypotheses. A venture-scale case is not established by these initial scenarios.

## Evidence

All links checked **2026-12-15**. Source dates describe publication or the reported event; they do not imply independent verification. Inline IDs map factual claims to this register. Judgments, candidate products, equations and scenarios are our synthesis.

| ID / claim supported | Source | Source date | Evidence type / limitations |
| --- | --- | --- | --- |
| E01 — Five million operational industrial robots and >600k installations in 2025 | [IFR: World Robotics 2026 industrial release](https://ifr.org/ifr-press-releases/news/five-million-robots-now-operate-in-factories-globally) | 2026-09-24; data year 2025 | Industry association statistics; broad automation, not generalist AI revenue |
| E02 — Professional service shipments near 250k; logistics largest category | [IFR: Service robot release](https://ifr.org/ifr-press-releases/news/global-sales-of-professional-service-robots-surge-24-percent) | 2026-09-30; data year 2025 | Public summary; full report methodology not reviewed; shipments differ from installed productive use |
| E03 — >9,000 deployed robots; adaptive robotics still being piloted | [DHL: Digitalization and adaptive robotics](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-doubles-down-on-digitalization-strategy-pilots-adaptive-robotics-and-ai-orchestration.html) | 2026-11-09 | Customer/operator self-report; fleet includes multiple types of automation |
| E04 — Stretch commercial customer base and >50m boxes unloaded | [Boston Dynamics: Stretch milestone](https://bostondynamics.com/news/boston-dynamics-stretch-robots-have-autonomously-unloaded-50-million-boxes/) | 2026-12-02 | Supplier cumulative metric; no comparable per-site profitability or intervention denominator |
| E05 — Existing commercial Digit work; additional sites planned for 2027 | [GXO: Agility partnership expansion](https://investors.gxo.com/news-releases/news-release-details/gxo-and-agility-robotics-expand-partnership-accelerate) | 2026-10-26 | Named customer announcement; reported tote count, undisclosed price/economics; expansion forward-looking |
| E06 — Leipzig humanoid deployment described as pilot | [BMW: Humanoid robots at Leipzig](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html) | 2026-09-21 | Customer pilot account; no independent acceptance or payback data |
| E07 — Reasoning/action split, access tiers and task-dependent results | [Google DeepMind: Gemini Robotics 2](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/) | 2026-07-30 | Vendor release and controlled evaluations; not field reliability or universal task coverage |
| E08 — π0.7 reported generalization progress | [Physical Intelligence: π0.7](https://www.pi.website/blog/pi07) | 2026-04-16 | Vendor research; no inference here about broad customer adoption |
| E09 — Managed adaptation/inference beta and iterative deployment loop | [Physical Intelligence: Pi API beta](https://www.pi.website/blog/api-beta) | 2026-10-13 | Vendor beta/partner examples; notes connectivity issues; not audited ROI |
| E10 — Integrated data, training and deployment tooling | [LeRobot: v0.7.0](https://huggingface.co/blog/lerobot/lerobot-release-v070) | 2026-11-05 | Project contributor release; feature availability, not production certification |
| E11 — Existing robot data, replay, search and agent features | [Foxglove: Product](https://foxglove.dev/product) | Undated; checked 2026-12-15 | Vendor feature descriptions; no comparative effectiveness test |
| E12 — Existing incident management, intervention and operations | [InOrbit: Operations](https://www.inorbit.ai/operations) | Undated; checked 2026-12-15 | Vendor descriptions; no independent savings or market-share evidence |
| E13 — Existing orchestration, AI interface and data capture | [Formant: Products](https://www.formant.ai/products) | Undated; checked 2026-12-15 | Vendor descriptions; no independent feature validation |
| E14 — Separate robot and application/integration safety scopes | [ISO 10218-1:2025 listing](https://www.iso.org/standard/73933.html) | 2025 edition; search-indexed listing checked 2026-12-15 | Official search excerpt only; direct page fetch failed; full standard not reviewed; no compliance conclusion |
| E15 — GR00T training and simulation/evaluation workflow | [NVIDIA: End-to-end GR00T policies](https://developer.nvidia.com/blog/develop-humanoid-robot-policies-end-to-end-with-nvidia-isaac-gr00t/) | 2026-07-07 | Vendor technical guide; does not prove simulation predicts every deployment |
| E16 — NEO announcement and expert-guided unknown chores | [1X: NEO launch](https://www.1x.tech/discover/neo-home-robot) | 2025-10-28 | Historical preorder announcement; current deliveries, autonomous fraction and retention not established here |
| E17 — Existing robotic industrial inspection offering | [Boston Dynamics: Inspection](https://bostondynamics.com/solutions/inspection/) | Undated; checked 2026-12-15 | Inspected supplier product page; not measured maintenance ROI |
| E18 — Narrow floor-cleaning robots already operating in homes | [Matic: Press register](https://maticrobots.com/press) | Register cites interview dated 2026-11-23; checked 2026-12-15 | Company-curated account of >18k homes; no independent installed-base audit |

## Key uncertainties

- How many reachable robot teams have repeat production releases, sufficient incident data and an unsatisfied acceptance workflow?
- Who pays for lost output: the plant, robot OEM, integrator or RaaS provider? The party bearing the cost may not control the data or budget.
- Can the team access deployment logs and physical trials without becoming a custom integration contractor?
- Does an additional product improve decisions enough to beat existing tools, internal scripts and an experienced support engineer?
- Can useful labeling and comparison be automated without hiding errors? Field outcomes, not generated explanations, should decide.
- Where will models, OEMs and existing data platforms absorb these workflows? Current product breadth is strong counterevidence to an assumed empty tooling market.
- Founder access remains unknown. If the team already has privileged access to a repeated industrial task, a vertical solution could be more attractive than developer tooling.

## Next step

**Recommendation, not a shortlist decision:** Run problem discovery on manipulation regression acceptance first, conditional on being able to reach deployed robotics teams. It offers a way to test demand using historical incidents before owning hardware or controlling live machinery. If access is unavailable, solve customer access before building.

Proposed experiment — **not run**:

1. In two weeks, speak with eight qualified autonomy/support leaders, including at least three independent organizations with robots operating at customer sites. Review their last concrete regression or acceptance delay; request a redacted incident and its actual review process. This convenience sample is discovery, not a representative market survey.
2. Proceed to a manual data trial only if at least three organizations identify a recurring, quantified cost and two provide usable records and access to the release owner. Contradict the access/pain hypothesis if fewer than two meet both conditions; otherwise record inconclusive evidence and why.
3. With two design partners, pre-agree the scoring rubric and compare existing review with an assisted process on at least 40 historical incidents per partner, held out from configuration. Include at least ten independently labeled release-blocking failures per partner. Pair cases by severity/configuration and randomly allocate one of each pair to each process, with 20 incidents and at least five known blockers per arm. Balance engineer experience and prevent anyone reviewing the same case twice. An independent reviewer blinded to the process adjudicates classification and missed blockers against recorded outcomes. Time review from opening the case to recording a disposition; record setup/integration effort separately. Report classification, median review time, missed blockers and false release blocks with explicit denominators. If the minimum sample or blocker coverage is unavailable, record an inconclusive trial.
4. Support the workflow hypothesis only if each partner sees at least 30% less median review time, no additional missed release-blocking failures on the sample, and can identify a real release decision the result informs. Historical records cannot establish robot safety; any later acceptance gate also needs site-controlled physical trials.
5. Test buying behavior with a paid four-week pilot offer at an explicitly proposed $3k–$5k, documenting integration and review hours. Two accepted paid pilots support further investigation; refusals with no identified budget contradict willingness to pay at that offer. A passed pilot would still leave renewal, scale and contribution economics unknown.
