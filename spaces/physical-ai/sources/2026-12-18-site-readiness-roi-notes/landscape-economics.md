# Site readiness and ROI: company landscape and economics research notes

- **Checked:** 2026-12-18
- **Scope:** Assessment, simulation, deployment software, integration, operations, and RaaS. Representative landscape; not a market-share ranking.
- **Method:** Primary product pages, technical specifications, terms, and customer announcements. Product descriptions demonstrate an offered capability, not independently verified economic results. Buyer and incentive interpretations below are research synthesis.

## Main finding

Readiness and ROI are already served by several adjacent categories. There is no clean handoff where a robot is simply declared “ready” and the customer begins receiving the producer's modeled savings. Assessment creates the business hypothesis; simulation checks modeled technical behavior; installation and acceptance test the contracted application; production telemetry shows operations; the customer's finance and operations teams must still establish whether the operational change produced realizable financial value.

This distinction is the useful organizing framework: **can the task work → can it work here → can this operation absorb it → does the contracted system pass → did the customer actually gain economic value?** This is synthesis, not a published standard.

## Representative company landscape

| Category / company | Primary-source capability and workflow | Buyer / economic role (interpretation) | What this does not establish |
| --- | --- | --- | --- |
| **Assessment and sourcing — HowToRobot** | Offers an on-site Automation Feasibility Assessment to find viable opportunities, prioritize them, and align stakeholders. Its sourcing workflow converts a process description into requests and comparable supplier quotes. [Assessment](https://howtorobot.com/uncover-potential), [sourcing](https://howtorobot.com/get-quotes). | Manufacturer without a large internal automation team; independent advisor helps the buyer scope and compare options before committing to an integrator. | A shortlist or feasibility opinion is not customer acceptance or measured post-installation savings. |
| **Business-case calculators — HowToRobot** | Investment Calculator models current process cost, labor hours, quality, and material savings, then exports a management report. It explicitly depends on correct production inputs. [Calculator](https://howtorobot.com/robot-investment-calculator). | Operations champion and finance approver; turns site inputs and assumptions into a budget/target. | A report generated from inputs is a forecast, not an audit of realized ROI. |
| **Virtual commissioning — Siemens** | Process Simulate X Standard models robot paths, cycles, collision checks, event sequences, and real PLC logic before workcell or line installation. [Product](https://www.siemens.com/en-gb/products/tecnomatix/offerings/process-simulate-x-standard/). | Integrator, production engineer, and large manufacturer; reduce engineering rework and commissioning risk. | Accurate behavior for a modeled environment does not settle actual site variance, demand, workforce adoption, or financial benefit. |
| **Factory digital twins — NVIDIA / BMW** | BMW's FactoryExplorer uses Omniverse and OpenUSD for collaborative layout, robotics, and logistics planning, including autonomous robot and vision application development before physical deployment. [BMW case](https://www.nvidia.com/en-eu/case-studies/bmw-group-develop/). | Enterprise factory planning organization and engineering ecosystem. | This is an engineering/planning capability; no universal per-robot customer ROI follows from it. |
| **Motion/design optimization — Realtime Robotics** | Resolver accepts workcell data from simulation tools; generates paths, interlocks, task allocation, reachability results, and cycle-time estimates; exports back for validation/deployment. [Resolver](https://rtr.ai/resolver/). | Robot integrator proposal/design team; improve quotation confidence and engineering productivity. | A modeled cycle-time target is not a complete production-line utilization or profit measure. |
| **Simulation-to-execution layer — Wandelbots** | NOVA connects virtual and physical robot controllers through common interfaces across supported configurations. Omniverse/Isaac Sim tools support cell validation; the vendor states that application risk assessment and production validation remain necessary. [Platform/FAQ](https://www.wandelbots.com/wandelbots-nova-the-physical-ai-platform). | Integrator, robot developer, enterprise automation group. | Robot-agnostic interfaces do not make every controller supported or replace application safety validation. |
| **Application development — Intrinsic** | Flowstate supports digital-twin workcells, robot/sensor controls, behavior-tree skills, simulation, and physical execution. Specifications identify experienced institutional robotics and integration teams as the intended users. [Technical specifications](https://www.intrinsic.ai/legal/technical-specifications). | Robotics software developer or integrator; reuse development work across solutions. | A developer environment is not a turnkey site survey or a guaranteed economic outcome for an unstaffed customer. |
| **Enterprise integration — SVT Robotics** | SOFTBOT uses reusable connectors and monitoring across warehouse technologies. SVT offers cloud-hosted or customer-hosted deployment and describes annual fees as supporting uptime and easier system changes. [FAQ](https://www.svtrobotics.com/faqs/). | 3PL/enterprise IT and operations, OEMs, and integrators; shrink integration and support burden. | Integration readiness remains application-specific, including connectivity, hosting, messaging requirements, and system access. |
| **Orchestration and RobOps — InOrbit** | Space Intelligence connects enterprise systems, robots, workers, and spatial data for coordination, real-time monitoring, and alerts. Ground Control addresses robot developers. [Platform](https://www.inorbit.ai/). | Fleet operator, enterprise operations team, robot producer. | Mission visibility supports improvement; the page does not supply an independent reconciliation to customer cash savings. |
| **RobOps / remote intervention — Formant** | Offers fleet monitoring, incident workflows, teleoperation, and human-to-robot ratio improvements. Its solution-provider offering includes customer portals and business/operational metrics to show customer value. [Operations](https://www.formant.ai/operations), [solution providers](https://www.formant.ai/solution-providers). | Robot OEM or service operator that must support fleets economically; enterprise fleet owner. | A vendor assertion that a platform can prove ROI is not an independent audit of a particular customer's benefits. |
| **Bundled RaaS — Formic** | Combines scoping, on-site commissioning, equipment from multiple robot OEMs, monitoring, spare parts, field service, and performance SLAs under a monthly service model. Production intelligence includes OEE, throughput, and cycle-time analytics. [Full Service Automation](https://formic.co/full-service-automation). | Midmarket manufacturer buying ongoing automation capability; provider packages supplier, integrator, service, and financing roles. | Public service descriptions do not disclose each customer's negotiated SLA, exclusions, price, or verified net savings. |
| **Bundled RaaS — RobCo** | Describes fixed monthly service encompassing application planning, deployment, software updates, support, and maintenance; says RobCo retains hardware ownership and can adapt modular systems. [RaaS model](https://www.rob.co/en-us/solutions/robotics-as-a-service). | Manufacturer seeking one automation supplier and less initial equipment expenditure. | Subscription billing changes cash timing and risk allocation. It cannot alone guarantee that a customer's volume, staffing plan, and realized margin make the deployment profitable. |

There are overlaps: simulation providers add execution and operations, RobOps providers add orchestration and outcome reporting, and RaaS providers build their own scoping/monitoring software. These are not sealed markets. The customer's alternative to a new platform is often an integrator's existing engineering process plus the OEM dashboard, rather than doing nothing. This is inference from the capability overlap above.

## Two concrete examples of how the chain works

### DHL: faster integration is a readiness result, not a complete ROI statement

DHL's own March 16, 2026 announcement says SVT's platform was live at 30 sites, with over 100 planned in three years. It reports integrations up to 12 times faster than custom coding and one repeat goods-to-person integration completed in three hours. The previous approach required separate custom coding for each technology. This is customer-reported deployment evidence, stronger than a software-vendor claim alone; it does not disclose financial ROI. Also, three hours refers to integration work for a repeat solution, not the complete purchase-to-production deployment of a new warehouse. [DHL announcement](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-accelerates-automation-deployments-with-svt-robotics-softbot-platform.html).

### RobCo: the written handoff is more specific than “no risk” marketing

RobCo's public general terms make negotiated Order Terms controlling. They assign cooperation and suitable-environment duties to the customer, exclude customer-caused service-level failures, and specify customer acceptance tests for Project Services. Serious or significant defects fail acceptance; minor defects do not. This illustrates that a bundled service can transfer selected equipment and service burdens while leaving important readiness obligations with the customer. The terms are not proof that any particular customer's negotiated agreement uses identical defaults. [General terms, A.1.2/A.3, E.3.4.4, F.5](https://www.rob.co/en-us/terms-and-conditions).

## Producer-to-customer allocation: recommended questions

The following is an analytical model to apply to individual deals, not a claim that every vendor has this exact contract:

| Participant | Economic test it needs to pass | Readiness / evidence responsibility to clarify |
| --- | --- | --- |
| Robot / physical-AI producer | Product margin, repeatability, warranty and support cost, deployment conversion | Supported tasks, environment envelope, controller/software version, failure and intervention data |
| Integrator / deployment partner | Scoping and engineering hours, commissioning cost, change orders, reference value | Complete cell, tooling, fixtures, PLC/WMS integration, site changes, acceptance criteria and change control |
| RaaS / managed-service operator | Contract revenue exceeds equipment, financing, deployment, interventions, maintenance, and replacement costs | Measured service level, excluded downtime, recovery ownership, minimum term, scope changes, redeployment |
| Customer operations / facilities / IT | Can the operation run the new process consistently? | Site preparation, volume and product mix, upstream/downstream flow, network access, staff training and escalation |
| Customer finance / business owner | Net incremental cash contribution meets the decision threshold | Verified baseline, fully loaded ongoing costs, actually avoided spending, realized output/margin, ramp and downside scenarios |

Paying monthly is distinct from paying per successful outcome. A flat-fee RaaS supplier may bear repair and performance duties while the customer bears low demand or low utilization. For per-unit pricing, define whether the unit means an attempted pick, successful pick, accepted good part, completed delivery, or finished clean area. These definitions affect both incentive alignment and the denominator used in reported ROI.

## Economic methodology: what to measure

A3's ROI guidance includes grippers, vision, guards, interfaces, transport, integration, maintenance, skilled operating labor, shifts, throughput, waste, and rework. A separate A3 article includes site preparation, utility connections, training, spares, and information-system overhead. These support a whole-application cost boundary rather than using the arm's purchase price alone. [A3 2018](https://www.automate.org/robotics/blogs/calculating-the-roi-of-your-first-industrial-or-collaborative-robots), [A3 total-cost guidance](https://www.automate.org/robotics/blogs/how-to-find-roi-in-robotic-automation).

Recommended financial structure (our synthesis):

`Annual net operating cash benefit = cash labor spend actually avoided + incremental contribution from sellable output + separately attributable quality/material savings − incremental robot, service, support, operating and process costs.`

`Simple steady-state payback = all initial incremental cash costs / annual net operating cash benefit.`

For a ramp, irregular service costs, contract renewals or residual value, model dated cash flows and NPV instead of treating the steady-state ratio as a full investment decision. Keep the customer's discount rate and scenario assumptions explicit. For subscription deployment, include site preparation and internal implementation in initial cash costs and recurring fees in operating costs; avoid suggesting that “zero robot capex” implies zero investment or infinite ROI.

The crucial distinctions are:

- **Hours freed versus cash saved:** redeploying a worker may increase capacity or service quality without reducing payroll. Count documented avoided overtime, agency hours, vacancies not backfilled, or additional contribution. Do not automatically multiply all robot hours by a wage rate.
- **Robot availability versus business utilization:** an available robot waiting for upstream product creates little incremental output; a high mission-success rate can coexist with poor wall-clock throughput.
- **Capacity versus sold output:** extra theoretical units only produce contribution if there is demand and downstream capacity. Do not count extra revenue as profit.
- **Average versus exception burden:** intervention count, duration, support location, travel, and unscheduled downtime can dominate fleet service economics.
- **Reported outcomes versus counterfactual:** match volume, product mix, shifts, and staffing when comparing before/after. Include scope changes and other process improvements in attribution.

These are analytical recommendations. Public data reviewed here generally support operational outcomes or vendor claims; they do not provide access to customers' complete cost ledgers and counterfactuals.

## Implications for an additional product

Research hypothesis: a useful gap may be the shared record linking the site survey, agreed task/environment envelope, unresolved prerequisites, quotation assumptions, acceptance tests, and production deviations to the financial case. It should answer “which assumption changed, who owns fixing it, and what happened to the economics?”

However, generic ROI calculators, dashboards, simulation, and fleet observability already have strong alternatives. A new entrant would need evidence that OEMs/integrators or multi-site operators will pay for the cross-company handoff and allow access to sensitive operating and cost data. Start with one repeatable application and an existing deployment channel; neutrality, cross-vendor compatibility, and readiness scoring are costs to validate rather than automatic moats.

## Source register

All sources checked **2026-12-18**. “Undated” means no publication date was established from the accessible page, not that the product existed unchanged earlier.

| Source | Publication / source date | Evidence type and limit |
| --- | --- | --- |
| [HowToRobot feasibility assessment](https://howtorobot.com/uncover-potential) | Undated | Primary product page; indexed content accessible, full open failed in browser tool |
| [HowToRobot sourcing](https://howtorobot.com/get-quotes) | Undated | Primary product page; indexed content accessible, full open failed |
| [HowToRobot Investment Calculator](https://howtorobot.com/robot-investment-calculator) | Undated | Primary tool description; calculated scenarios depend on inputs |
| [Siemens Process Simulate X Standard](https://www.siemens.com/en-gb/products/tecnomatix/offerings/process-simulate-x-standard/) | Undated | Primary capability description |
| [NVIDIA / BMW FactoryExplorer](https://www.nvidia.com/en-eu/case-studies/bmw-group-develop/) | Undated | Vendor-published named customer case |
| [Realtime Robotics Resolver](https://rtr.ai/resolver/) | Undated | Primary capability description; marketing performance claims not adopted as universal results |
| [Wandelbots platform / FAQ](https://www.wandelbots.com/wandelbots-nova-the-physical-ai-platform) | Undated | Primary platform and safety-boundary description |
| [Intrinsic technical specifications](https://www.intrinsic.ai/legal/technical-specifications) | Effective 2026-07-08 | Primary intended-user/capability specification; contract-specific obligations |
| [SVT FAQ](https://www.svtrobotics.com/faqs/) | Undated | Primary hosting, integration and commercial description |
| [DHL / SVT announcement](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-accelerates-automation-deployments-with-svt-robotics-softbot-platform.html) | 2026-03-16 | Customer-owned announcement; operational metrics, not audited financial ROI |
| [InOrbit platform](https://www.inorbit.ai/) | Undated | Primary capability description |
| [Formant operations](https://www.formant.ai/operations), [solution providers](https://www.formant.ai/solution-providers) | Undated | Primary capability/positioning descriptions |
| [Formic Full Service Automation](https://formic.co/full-service-automation) | Undated, current page references Q4 2026 | Primary service-scope and SLA marketing; actual agreements not reviewed |
| [RobCo RaaS](https://www.rob.co/en-us/solutions/robotics-as-a-service) | Undated | Primary business-model description; outcome claims unverified |
| [RobCo general terms](https://www.rob.co/en-us/terms-and-conditions) | Undated | Public default terms, superseded by negotiated Order Terms where inconsistent; not a review of executed customer contracts |
| [A3 ROI calculation](https://www.automate.org/robotics/blogs/calculating-the-roi-of-your-first-industrial-or-collaborative-robots) | 2018-09-18 | Industry-association methodology; not current pricing |
| [A3 total-cost guidance](https://www.automate.org/robotics/blogs/how-to-find-roi-in-robotic-automation) | Search index approx. 2017, exact date unconfirmed | Industry-association methodology; not current pricing |
