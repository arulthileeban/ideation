# Site readiness and ROI in physical AI and robotics

- **Space:** physical-ai
- **Date:** 2026-12-18
- **Type:** market scan and deployment/economics deep dive
- **Status:** final desk-research report; customer discovery and independent financial validation not performed
- **Scope:** Interprets “side readiness” as **site readiness**, including producer readiness, customer preparation, deployment acceptance and realized economics. Representative industrial, service and field applications; principally US/European examples with a Malaysian service deployment. Not a global supplier census or market-share ranking.
- **Research record:** [Industrial cases](../sources/2026-12-18-site-readiness-roi-notes/industrial-cases.md), [service and field cases](../sources/2026-12-18-site-readiness-roi-notes/service-field-cases.md), [landscape and economics](../sources/2026-12-18-site-readiness-roi-notes/landscape-economics.md), [method and arithmetic](../sources/2026-12-18-site-readiness-roi-notes/process-and-method.md). Sources checked 2026-12-18; historical results retain their source dates.

## Summary

- **Companies sell and deploy a working application, not just a capable robot.** Readiness spans the task, physical site, surrounding software/equipment, staff and support model. Locus, for example, explicitly includes WMS integration, mapping, navigation validation, user acceptance testing, training and post-launch optimization. [Locus deployment process](https://locusrobotics.com/platform/customer-success-support/)
- **The landscape is occupied but divided across functions.** Advisors and integrators scope projects; simulation companies validate designs; OEMs and deployment partners commission them; fleet platforms monitor operations; RaaS providers bundle several roles. A calculator, simulation result or robot dashboard proves a different thing from realized customer ROI. The company map below identifies these boundaries.
- **ROI belongs to a particular customer workflow and contract.** A factory needs good parts at acceptable cost; a hospital may buy nursing capacity; a cleaning operation needs required coverage and quality. Freed hours, autonomous runtime, throughput and avoided payroll must be reported separately. The framework below is our synthesis, informed by [A3's whole-application cost guidance](https://www.automate.org/robotics/blogs/calculating-the-roi-of-your-first-industrial-or-collaborative-robots).
- **Real examples include gains and reversals.** FORVIA/MiR reports payback below two years; Western Growers documents crop-specific laser-weeding economics; Kroger's filing records closures of automated facilities that missed expectations. These have different evidence quality and cannot establish a sector-wide average return. [MiR case](https://mobile-industrial-robots.com/de/falle/forvia), [Western Growers case](https://wga.s3.us-west-1.amazonaws.com/cit/2024/cit_case-study_carbon-robotics.pdf), [Kroger filing](https://www.sec.gov/Archives/edgar/data/56873/000110465926037723/R28.htm)
- **A plausible remaining opportunity is connecting the handoffs:** site observations → costed prerequisites → quoted assumptions → acceptance results → live economics. This is an unvalidated product hypothesis. Existing deployment teams, software and consultants are substantial alternatives; no willingness to pay for another platform is established here.

## Question

How do companies determine whether physical AI or robotics can be deployed profitably, from the producer through integrators and service providers to the actual customer? Who does the work, who captures the value, what changes by application, and where do projects break down?

“Physical AI” includes learned perception or behavior, but many commercially relevant examples combine it with conventional controls and structured workflows. This report compares the resulting application rather than treating a humanoid, an AMR and a fixed robot cell as interchangeable products. The organizing frameworks, recommended measurements and opportunity judgments below are our analysis; company-specific facts are sourced.

## Findings

### 1. Readiness is several separate decisions

The useful unit is **one task, with defined inputs, at a particular site, under an agreed operating model**. A building can be suitable for pallet transport and unsuitable for autonomous trailer unloading. A successful task demonstration may still leave site preparation, staffing and economics unresolved.

| Decision | Question | Evidence to request | A common mistaken substitute |
| --- | --- | --- | --- |
| Producer/product readiness | Can this hardware/software configuration perform the supported task repeatedly and be serviced? | Task limits, representative evaluations, version/configuration records, repair procedures, spares and field-support plan | A successful demonstration or model benchmark |
| Task/process fit | Is enough suitable work available, and is this the right constraint to automate? | Baseline volumes, product mix, cycle times, exceptions, seasonality, upstream/downstream capacity | Average demand or maximum advertised speed |
| Site readiness | Can the complete application operate in the actual environment? | Measured routes/workspace, floors, payload/part presentation, lighting, power, charging, network and equipment interfaces as applicable | A floor plan or remote questionnaire alone |
| Operational readiness | Can the customer's organization run it every shift? | Trained owners, replenishment/loading procedures, recovery, escalation, maintenance and fallback plan | One trained project champion |
| Acceptance | Does the installed system meet agreed criteria? | End-to-end tests on representative work, quality/service thresholds, exception tests and signed results | “The robot moves” or a supplier declaring installation complete |
| Economic readiness and realization | Does the investment meet the buyer's hurdle, and does live performance support the original assumptions? | Full deployment cost, cash-flow scenarios, matched operating baseline, actual fees/labor and realized benefits | Robot hours multiplied by an hourly wage |

These should be separate statuses with named owners. A serious unresolved prerequisite should remain visible rather than disappearing into an average readiness score. A score can prioritize investigation; it cannot substitute for application validation.

Safety is also application-specific. OSHA's technical manual discusses assessment across design, integration, operation and maintenance, involving the employer and workers. Its live page includes older standards references; it is used here for lifecycle principles, not as a statement of the latest standard edition or a determination of site compliance. [OSHA technical manual](https://www.osha.gov/otm/section-4-safety-hazards/chapter-4)

### 2. Producer-to-customer: several businesses must work economically

```mermaid
flowchart LR
    A[Robot producer and component suppliers] --> B[Integrator or deployment partner]
    B --> C[Operating customer]
    A --> D[RaaS or managed service provider]
    D --> C
    A --> C
    C --> E[Customer's customer or end user]
    C --> F[Acceptance and operating evidence]
    F --> A
    F --> B
    F --> D
```

One company can perform several roles. The important distinction is responsibility and cash flow, rather than company count.

| Role | What it needs to deliver | Its own economic test | What the next party needs to verify |
| --- | --- | --- | --- |
| Producer/OEM and component suppliers | Supported robot, software, tooling and serviceable configuration | Hardware/software contribution after warranty, engineering and support | What task/environment is supported? What requires an integrator or new development? |
| Integrator/dealer | Complete cell or workflow, including interfaces, fixtures, installation and training | Project price covers scoping, engineering, travel, commissioning and warranty/rework | What is included, what is a change order, and what constitutes acceptance? |
| RaaS/managed-service operator | Continuing automation capacity and contracted support | Recurring receipts cover equipment, funding, deployment, human intervention, service and replacements | Price basis, minimum commitments, service exclusions, recovery ownership and termination costs |
| Operating customer | Consistent use in production or service delivery | Net local benefit exceeds all incremental costs and meets service requirements | Actual volume, quality, staff participation, interventions and savings realization |
| End beneficiary | Delivered order, manufactured component, clean space, clinical capacity or other useful outcome | Value of the final service/product | Whether automation improves the outcome they receive |

**Three concrete chains:** FT-Produktion bought a CNC-tending application combining Universal Robots, OnRobot and EasyRobotics through Edströms. GXO operates Digit for a SPANX fulfillment workflow. Denver Public Schools uses Tennant scrubbers powered by BrainOS. The factory owner, 3PL and school district have different business cases; their customers or building users are further downstream. [FT-Produktion](https://www.universal-robots.com/case-stories/ft-produktion/), [GXO agreement](https://gxo.com/nl/news_article/gxo-signs-industry-first-multi-year-agreement-with-agility-robotics/), [DPS case](https://www.tennantco.com/content/dam/resources/case-studies/dps-casestudy-en-noam.pdf)

Value capture needs explicit attention. A 3PL may improve labor productivity while its client receives some savings through contract pricing. A cleaning contractor may benefit differently under a fixed-price contract than under reimbursed staffing. These are contract scenarios to investigate, not assumed features of the named deployments.

### 3. How the work proceeds in practice

The sequence below is a synthesized deployment model. The strongest supplier evidence is that these activities are already embedded in delivery, rather than forming an entirely new category.

| Stage | Main work and participants | Concrete output |
| --- | --- | --- |
| 1. Find and baseline a task | Operations and finance quantify current good output, labor, delay, quality and variability | Baseline with a defined denominator and measurement period |
| 2. Survey and qualify | Applications engineer/integrator works with site operations, facilities, IT and relevant specialists | Task/environment limits; costed prerequisites with owners |
| 3. Design and quote | Select equipment/tooling; model cycle times, traffic and integration where useful | Scoped solution, assumptions, total cost and downside case |
| 4. Prepare and validate | Customer completes prerequisites; supplier tests representative inputs, interfaces and exceptions | Readiness evidence and unresolved blockers before shipment/go-live |
| 5. Commission and accept | Map/configure, connect systems, train staff and test the complete workflow | Site/user acceptance record; defects and remediation owners |
| 6. Ramp and reconcile | Both sides examine live volume, support needs, staffing and performance | Actual-versus-model review; updated cost per accepted unit |
| 7. Replicate and maintain | Separate reusable configuration from local differences; revalidate changes | Site-specific sign-off and continuing operating/economic review |

Locus publishes a six-stage implementation process and reviews live mission data, dwell time, order mix and associate activity, with post-launch checkpoints through 90 days. Boston Dynamics describes Stretch setup/training followed by a site acceptance test. Neither is evidence of one universal deployment duration. [Locus](https://locusrobotics.com/platform/customer-success-support/), [Stretch deployment webinar](https://bostondynamics.com/webinars/your-blueprint-for-switching-to-automated-unloading/)

There can be readiness work before a purchase and before equipment arrival. A short onsite installation or integration time should therefore not be presented as the complete sales-to-production lead time.

### 4. Company landscape: who handles which part?

These are representative offerings checked on the report date. Product pages establish advertised scope; they do not independently verify performance or financial outcomes.

| Layer | Examples and concrete offering | Typical buyer | Boundary of the evidence |
| --- | --- | --- | --- |
| Assessment and supplier selection | [HowToRobot](https://howtorobot.com/uncover-potential) offers feasibility assessment and [supplier quote sourcing](https://howtorobot.com/get-quotes); [ProLogLab](https://prologlab.com/) offers buyer-side AGV/AMR project support and handover planning | Operations/engineering leader, especially without a large internal automation team | Helps decide and scope; does not itself establish realized returns |
| Integrator assessment and ROI calculators | [Rigorous](https://www.rigorous.co/automation-readiness-self-assessment) offers a readiness self-assessment; [MiR](https://mobile-industrial-robots.com/your-amr-journey) and [HowToRobot](https://howtorobot.com/robot-investment-calculator) provide investment tools | Plant champion and financial approver | Calculated outputs depend on inputs and assumptions |
| Simulation and virtual commissioning | [Siemens Process Simulate X](https://www.siemens.com/en-gb/products/tecnomatix/offerings/process-simulate-x-standard/) models cells, sequences and PLC behavior; [NVIDIA/BMW](https://www.nvidia.com/en-eu/case-studies/bmw-group-develop/) illustrates factory digital-twin planning | Integrator and enterprise production engineering | Tests the modeled system; physical variability and business demand still need evidence |
| Motion and cell optimization | [Realtime Robotics Resolver](https://rtr.ai/resolver/) generates workcell paths, interlocks and cycle-time estimates | Integrator design/proposal teams | Engineering improvement is distinct from customer profit |
| Development and execution infrastructure | [Wandelbots NOVA](https://www.wandelbots.com/wandelbots-nova-the-physical-ai-platform) connects supported virtual/physical controllers; [Intrinsic Flowstate](https://www.intrinsic.ai/legal/technical-specifications) supports workcells, skills and execution | Robot developers and experienced integrators | Reusable interfaces do not remove application engineering or validation |
| Enterprise system integration | [SVT SOFTBOT](https://www.svtrobotics.com/faqs/) uses reusable connectors and monitoring across warehouse technologies | 3PL/enterprise IT, OEM and integrator | Reduces an integration burden; the whole operating workflow remains the acceptance boundary |
| Fleet operations and intervention | [InOrbit](https://www.inorbit.ai/) offers orchestration/monitoring; [Formant](https://www.formant.ai/operations) offers monitoring, incident workflows and teleoperation | OEM support team, fleet operator and enterprise operations | Visibility and intervention tools support economics; cash benefit still needs reconciliation |
| OEM deployment and optimization | [Locus](https://locusrobotics.com/platform/customer-success-support/), [OTTO](https://ottomotors.com/fleet-manager/) and [Tennant](https://www.tennantco.com/content/dam/tennant/tennantco/products/Innovations/amr/robotics-implementation-guide-en-noam.pdf) combine equipment with deployment/operations support | Warehouse, factory and facilities operators | Substantial incumbent capability already addresses readiness |
| Bundled automation service | [Formic](https://formic.co/full-service-automation) bundles scoping, commissioning, monitoring and field service; [RobCo](https://www.rob.co/en-us/solutions/robotics-as-a-service) offers planning, deployment and maintenance under recurring service | Manufacturers buying ongoing automation capability | Actual commitments, prices and exclusions require the specific agreement |

**A quantified integration example:** DHL's March 2026 announcement says SVT was live at 30 sites, with integrations up to 12 times faster than custom coding and one repeat goods-to-person integration completed in three hours. This supports reusable integration value. It does not mean a new warehouse becomes production-ready in three hours, and the announcement supplies no full financial ROI. Its 100-plus-site expansion was a plan. [DHL announcement](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-accelerates-automation-deployments-with-svt-robotics-softbot-platform.html)

**Landscape interpretation:** services, software and equipment bundles overlap. A new provider competes with internal automation engineers, integrators, OEM customer-success teams, existing dashboards and process changes. The reviewed sources do not establish a dominant independent system that reconciles all parties' readiness assumptions to customer cash outcomes; they also do not prove that customers want to buy one.

### 5. What changes across customer use cases?

This table gives recommended evaluation criteria, not universal requirements or reported results. The cases that follow provide the evidence anchors.

| Customer/use case | Readiness work that often determines fit | Economic unit and what to verify | Example |
| --- | --- | --- | --- |
| Warehouse assisted picking | WMS/order integration, replenishment, SKU/order mix, picker interaction, traffic and packing capacity | Cost per correctly shipped order at matched service level; picker gain versus whole-site gain | DHL/Locus |
| Trailer unloading | Box condition, dock/conveyor interface, freight arrival profile, exceptions and receiving capacity | Cost/time per fully unloaded trailer, including exceptions | DHL/Stretch |
| Factory material transport | Payload presentation, docking/top modules, doors/machine handshakes, route congestion and shifts | Cost per completed move and effect on line starvation | FORVIA/MiR |
| CNC tending or palletizing | Fixtures/grippers, repeatable inputs, machine interface, batch length, replenishment and changeovers | Good parts/pallets per paid hour; scrap and utilization | FT-Produktion CNC cell |
| Commercial cleaning | Floor and route suitability, cleaning windows, preparation, water/charging, quality inspection | Cost per accepted cleaned area, including residual manual work | Denver Public Schools |
| Hospital internal delivery | Eligible delivery types/deadlines, access/elevators, secure handoff, nursing/pharmacy participation | Net clinician/logistics minutes released with deadline compliance | ChristianaCare; MultiCare countercase |
| Food service | Kitchen dispatch, traffic, loading/retrieval responsibility, table/delivery-point mapping | Total labor per cover and ready-to-table time | El Portón; Food Bayana |
| Inspection | Route/payload suitability, asset identification, data quality, maintenance-system handoff | Cost per usable inspection and resulting maintenance action | Woodside/Spot |
| Construction layout | Coordinated design files, revision/control ownership, clear working area and trained operator | Accepted layout output plus rework and downstream impact | DPR/Dusty |
| Agricultural weeding | Crop/weed model, soil and timing, field transport, seasonal acreage and residual hand work | Cost per acre by crop at acceptable crop damage and timing | Braga Fresh/Carbon Robotics |
| Humanoid industrial task | Task-specific tooling/interfaces, connectivity, separation/safety design, recovery and support | Accepted units per total operating cost, against fixed automation and labor alternatives | BMW/Figure; GXO/Digit |

For a household buyer, a further evaluation would emphasize useful time returned, convenience, reliability and willingness to pay. A wage-substitution model would need separate justification; this report does not claim proven household humanoid financial returns.

### 6. Concrete examples: results and their limits

#### Warehouse picking: DHL and Locus

DHL's article, updated June 2023, reports **30–180% more units picked per hour** and **80% less training time** for assisted picking. People still pick the items; the robots reduce carrying/walking. Those are customer-reported process gains, not equivalent whole-warehouse labor savings or audited ROI. [DHL case](https://www.dhl.com/global-en/delivered/innovation/locus-robotics-robotic-picking.html)

The evaluation should include packing/replenishment, subscription fees and actual paid labor at matched order mix. Faster picking creates financial value through avoided spend, supported growth or better service only when the rest of the workflow can use it. These are recommended measurement distinctions.

#### Manufacturing: FORVIA transport and FT-Produktion machine tending

MiR's historical FORVIA Písek case reports **14 robots operating across three shifts, 24/7**, automatic interactions with doors/gates and a strapping machine, and **payback below two years**. Custom top modules and internal scripts were part of the application. It supplies no reproducible cash-flow model; treat the return as supplier-reported customer payback. [FORVIA case](https://mobile-industrial-robots.com/de/falle/forvia)

Universal Robots' historical FT-Produktion case reports **500 hours saved over 150,000 parts** and an **expected nine-month payback**. Edströms supplied installation/training around the multi-vendor cell. The payback was a forecast, not a verified realized result. [FT-Produktion case](https://www.universal-robots.com/case-stories/ft-produktion/)

The contrast matters: transport depends on handoffs across a factory; tending depends on the machine, tooling and part presentation. Neither can be costed from the bare robot alone.

#### Unloading: DHL and Stretch

DHL's May 2025 release reports Stretch unloading **up to 700 cases/hour** and collaboration on conveyors/palletizers. Its MOU for more than 1,000 additional units described a planned rollout, not completed installations. No project payback is disclosed. [DHL release](https://group.dhl.com/en/media-relations/press-releases/2025/dhl-group-signs-mou-with-boston-dynamics-and-accelerates-cross-business-automation-strategy.html)

Boston Dynamics describes setup, staff training and site acceptance testing; wet/soaked freight can require human removal. Readiness and ROI must cover a completed trailer with normal exceptions and downstream receiving, rather than a maximum picking rate. [Deployment webinar](https://bostondynamics.com/webinars/your-blueprint-for-switching-to-automated-unloading/)

#### Cleaning: Denver Public Schools, Tennant and BrainOS

Tennant's 2025 case describes **23 robotic scrubbers** and approximately **35 daily labor hours** attributed to autonomous operation. Named customer comments emphasize covering staffing gaps and redeploying employees. The case does not disclose net savings, purchase cost or residual tending labor. [DPS case](https://www.tennantco.com/content/dam/resources/case-studies/dps-casestudy-en-noam.pdf)

Tennant's implementation guide includes matching equipment to the environment, demonstrations, route programming, training and continuing reviews. The buyer should reconcile verified cleaning quality/coverage with preparation and support time. Autonomous runtime alone does not measure net labor saved. [Implementation guide](https://www.tennantco.com/content/dam/tennant/tennantco/products/Innovations/amr/robotics-implementation-guide-en-noam.pdf)

#### Hospital logistics: positive operational results and a deployment reversal

ChristianaCare's own 2022 annual report lists **9,321 Moxi deliveries and 4,914 active caregiver hours saved during April–November 2022**. These are hospital-reported operating benefits, not demonstrated reductions in payroll or audited cash ROI. The annual-report endpoint could not be opened by the research browser; its indexed table supplied the figures. [ChristianaCare, printed pp.22–23](https://christianacare.org/content/dam/ccorg/us/en/about-us/we-serve-together/about-us-pdf-we-serve-together-2022.pdf#page=13)

Its pilot logic model included extensive nurse input and clinical-system partners, with completion time and adoption among the proposed measures. It documents evaluation design, not final results. [American Nurses Foundation model](https://anaprodsite2.nursingworld.org/globalassets/foundation/rni/logic-models/christianacare-logic-model.pdf)

At MultiCare, a 2026 worker/union account and subsequent reporting describe discontinuation after elevator/navigation problems and limited utilization. Proof News includes both hospital and vendor responses; Diligent said the experience informed elevator-integration refinements. These are site-specific accounts, not evidence that the product fails everywhere. [WSNA](https://www.wsna.org/news/2026/saying-goodbye-to-moxi-the-ai-powered-robot), [Proof News](https://www.proofnews.org/moxi/)

**Implication:** test the complete delivery under peak conditions and measure net staff time after requests, loading, collection, escorts and failed missions. Nursing capacity is a valuable outcome, but requires an explicit financial or service-quality valuation.

#### Food service: carrying automation can require substantial infrastructure

Pudu's Food Bayana case describes **30 FlashBots, 20 charging stations and nine dedicated elevators**, with custom paths, trays and scheduling. Staff still load and retrieve orders. Its implementation ran May–July 2024; no numerical net ROI is disclosed. [Food Bayana](https://www.pudurobotics.com/uk/about/news/6705f7643d9093004330df68)

Pudu's El Portón story describes local partner ToDo Robotics assessing and deploying the system. Its owner's **over-25% ROI estimate lacked formal tracking**, so it should not be used as a comparable financial return. [El Portón](https://www.pudurobotics.com/en/case-studies/el-porton-restaurant-service-robotics-success)

The economic question is whether carrying automation improves full-shift service and staffing. Cooking, dispatch and guest interaction remain separate tasks; extra robot trips do not by themselves answer it.

#### Agriculture: an unusually explicit cost comparison

Western Growers' March 2024 study uses grower-provided data. For Braga Fresh, it compares **$900/acre manual weeding with $550/acre laser plus residual hand work**, approximately **39% lower cost**. The calculation includes five-year equipment depreciation, operators, tractor/fuel, service and logistics. It is a historical cost model rather than cash payback or a current equipment quote. [Western Growers study](https://wga.s3.us-west-1.amazonaws.com/cit/2024/cit_case-study_carbon-robotics.pdf)

The same study shows why task scope matters: Triangle Farms' direct-seeded romaine comparison was **$88.73/acre more expensive**, but included thinning as well as weeding. It is not a like-for-like weeding comparison. Timing, soil, model adjustment and transport also affected fit.

The transferable method is to retain residual manual work and utilization constraints in the calculation, then evaluate each task/crop instead of relying on aggregate labor-reduction claims.

#### Construction and inspection: acceptance extends beyond robot output

DPR's customer-authored Dusty pilot account says layout using a robot and operator was **five times faster than a typical two-person crew**. Its later workflow description shows coordinated trade files, printing and trade verification. This is task-level evidence; it does not establish an equivalent reduction in the entire construction schedule or cost. [DPR pilot](https://www.dpr.com/media/blog/dpr-and-dusty-robotics-collaborate-to-set-up-success-for-craft?collectionId=191965), [current workflow](https://www.dustyrobotics.com/customers/dpr-construction)

Boston Dynamics' Woodside LNG case describes Spot inspection data feeding a digital twin through DroneDeploy, with a custom gas-safety payload. It gives no complete before/after financial ROI. The application is useful inspection evidence reaching an asset-management decision; route completion alone is insufficient. The custom payload is not proof of universal hazardous-site suitability. [Woodside case](https://bostondynamics.com/case-studies/woodside-energy-integrates-spot-for-enhanced-safety-at-lng-facility/)

#### Humanoids: operational progress has stronger evidence than public payback

BMW's September 2026 account describes Figure 02's ten-month 2025 Spartanburg pilot: **over 90,000 components handled and approximately 1,250 operating hours**, supporting X3 production. Site changes included additional barriers/partitions and improved 5G. No price, intervention series or financial payback is disclosed. [BMW account](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)

GXO's June 2024 announcement describes a multiyear RaaS agreement for Digit transferring totes between mobile robots and conveyors at a SPANX site. An October 2026 update reports **over 100,000 totes** and further sites expected in early 2027. Those sites were planned at the report date; cumulative tote counts do not supply cost per tote. [GXO agreement](https://gxo.com/nl/news_article/gxo-signs-industry-first-multi-year-agreement-with-agility-robotics/), [2026 update](https://investors.gxo.com/news-releases/news-release-details/gxo-and-agility-robotics-expand-partnership-accelerate)

For procurement, compare the specified humanoid task against a fixed cell, an AMR-plus-arm design, process redesign and human work. Generality is a potential benefit to test, not an assumption that makes local economics work.

#### Counterexample at network scale: Kroger and Ocado

Kroger's FY2025 filing says three automated fulfillment sites closed in January 2026 after missing operational or financial expectations; a Charlotte site was canceled. It recognized **$2.497 billion in impairment and related charges**, including approximately **$350 million paid to Ocado**. The filing points to demand density and cost structure in evaluating automated fulfillment. [Kroger, note 19](https://www.sec.gov/Archives/edgar/data/56873/000110465926037723/R28.htm)

These are whole-facility charges, including property, equipment, leases and related obligations, rather than losses attributable solely to robots. The lesson is economic: technical automation does not remove demand, location and fulfillment-network risk.

### 7. How to calculate ROI without losing the operating reality

#### Use three connected views

1. **Technical performance:** accepted task completion, quality, cycle-time distribution, availability and intervention rate under a defined task mix.
2. **Operational performance:** good output per paid shift, waiting/queueing, total human support, coverage of real demand and downstream service levels.
3. **Financial realization:** cash spend actually avoided, additional contribution earned, independently attributable quality savings and every incremental cost.

A3's guidance includes the surrounding application: tooling, vision, guarding, interfaces, integration, operating labor and maintenance. Additional guidance includes preparation, utilities, training, spares and system overhead. This supports a full cost boundary; these older articles are methodology sources, not current price benchmarks. [A3 ROI guidance](https://www.automate.org/robotics/blogs/calculating-the-roi-of-your-first-industrial-or-collaborative-robots), [A3 cost guidance](https://www.automate.org/robotics/blogs/how-to-find-roi-in-robotic-automation)

Our recommended cash-flow structure is:

```text
Annual net operating cash benefit
  = labor cash spend actually avoided
  + incremental contribution from additional sellable output
  + separately attributable quality/material savings
  - incremental equipment-service/subscription fees
  - human operation, intervention and support costs
  - maintenance, energy, consumables and other process costs

Simple steady-state payback
  = all upfront incremental cash investment / positive annual net cash benefit
```

Upfront investment includes equipment where purchased, tooling, site changes, integration, training, internal implementation and ramp costs. With subscriptions, retain customer-side upfront costs and include recurring fees. Use dated cash flows and NPV for ramp, renewals, replacements and residual value. Simple payback is a screening metric, not a complete investment decision. An ROI percentage also needs a stated time horizon and investment denominator; it is not interchangeable with years to payback.

Count a labor benefit once. A redeployed worker may create service capacity without lowering payroll. Extra theoretical output requires sellable demand and downstream capacity; value it at incremental contribution after associated costs, not revenue. Avoid counting the same production as both labor savings and additional output without reconciling the staffing/volume scenario.

#### Worked illustration: an apparent one-year payback becomes five years

**Invented inputs, not a market quote or named customer result.** Assume $150,000 fully deployed upfront cost and 4,000 scheduled hours/year. One productive robot-hour is assumed to replace one baseline worker-hour of accepted work; that conversion would need measurement in a real application. The model credits no additional sales margin.

| Assumption or result | Base case | Downside |
| --- | ---: | ---: |
| Eligible share of scheduled work | 75% | 55% |
| Availability during eligible demand | 85% | 75% |
| Autonomous completion share | 95% | 90% |
| Quality acceptance share | 98% | 97% |
| Accepted equivalent baseline hours/year | 2,374 | 1,440 |
| Share converted to cash labor savings | 60% | 35% |
| Loaded baseline labor cost/hour | $35 | $35 |
| Annual cash labor savings | $49,855 | $17,646 |
| Additional annual quality savings | $5,000 | $2,000 |
| Annual software/service | $12,000 | $12,000 |
| Annual incremental human operation/recovery | $9,000 | $9,000 |
| Annual maintenance/consumables | $4,000 | $4,000 |
| **Annual net operating cash benefit** | **$29,855** | **−$5,354** |
| **Simple payback** | **5.02 years** | **None at assumed steady state** |

`Equivalent hours = 4,000 × eligible share × availability × autonomous completion × quality acceptance.` Factors are conditional stages of this illustrative calculation, not an assumption that real failures are statistically independent.

A naive `150,000 / (4,000 × $35)` produces **1.07 years**. It assumes all hours are productive, all labor becomes cash savings and operating costs are zero. The base case produces 5.02 years before ramp, taxes, financing and discounting. Small differences in the eligible workload and cash realization change the decision materially. [Inputs and checked arithmetic](../sources/2026-12-18-site-readiness-roi-notes/process-and-method.md)

### 8. Recurring problems across the chain

These combine observed constraints with possible failure mechanisms. The examples do not establish every proposed cause, or an industry failure rate.

| Problem | How it damages readiness or economics | Evidence anchor | What to establish |
| --- | --- | --- | --- |
| Human handoffs limit automation | Escort, loading or retrieval work can reduce the net benefit | MultiCare reporting; Food Bayana's planned retrieval workflow | Test the job end to end and record all human time |
| A local gain is mistaken for system gain | Faster work may be limited by waiting elsewhere | DHL, Stretch and DPR report task-level metrics; the system effect needs measurement | Measure the whole operation's constraint and service level |
| Demand/utilization falls short | A functioning asset can have too little valuable work | Kroger's facility-level outcome | Eligible demand by shift/season, with a downside case |
| Averages hide task differences | Aggregate savings can conceal costly inputs or different task scope | Western Growers crop-level and thinning differences | Segment economics and exceptions by actual input class |
| Integration is bespoke or incompletely scoped | Engineering and changes consume margin or delay value | DHL/SVT reuse example; FORVIA equipment interfaces | Interface ownership, reusable elements and change-order rules |
| Staff use and recovery remain unresolved | Low use or workaround labor can defeat technical capability | Hospital accounts; Locus training/optimization scope | Owners and trained coverage across operating shifts |
| Supplier and customer optimize different metrics | Installed units or robot uptime improve while customer benefit remains weak | Distinct metrics across the cited cases | Agree a customer outcome plus the supplier's delivery/support cost |
| “Scale” copies an untested assumption | New locations differ in layout, task mix or systems | Site-specific deployments throughout this report | A local variation checklist and site-specific acceptance |

Producer-side risk also matters: if each deployment requires senior engineers, expensive intervention or unusual replacement parts, a customer can have attractive economics while the supplier loses money. This is a unit-economics hypothesis to measure with deployment hours, support minutes, travel, spares, repeatability and renewal data—not a finding about the profitability of any named supplier.

### 9. Business models change risk allocation, not the need to qualify the site

| Model | Typical commercial logic | What must still be specified |
| --- | --- | --- |
| Equipment plus integration | Customer funds the application; vendor/integrator have delivery and warranty obligations | Complete scope, customer prerequisites, acceptance, service and change orders |
| Lease/financed purchase | Changes funding and payment timing | Operating performance, utilization and support remain separate questions |
| Fixed-fee RaaS | Provider retains equipment/service responsibilities; customer pays periodically | Minimum term/fees, included work, service exclusions, utilization assumptions and exit |
| Usage pricing | Payment follows measured activity | Attempted versus successful versus quality-accepted units; minimum commitments |
| Managed or outcome service | Provider performs more of the workflow and may promise a service result | Measurable quality/service result, customer dependencies, remedies and recovery ownership |

These are analytical archetypes; a vendor's actual contract can combine them. **Paying monthly is different from paying only for successful work.** Lower equipment capex does not imply zero site investment, guaranteed payback or transfer of low-demand risk.

RobCo's public default terms provide a concrete example: customer cooperation and suitable-facility duties remain, customer-caused service-level failures are excluded, and Project Services include acceptance provisions. Negotiated Order Terms can override the defaults. This illustrates why readiness responsibility must be read in the actual agreement rather than inferred from RaaS marketing. [RobCo terms](https://www.rob.co/en-us/terms-and-conditions)

## Evidence

All sources below were checked **2026-12-18**. “Undated” means no publication date was established from the accessible material. Vendor/customer publications are interested-party evidence; operating results, forecasts and financial filings are distinguished explicitly. Multiple claims from one announcement are one source, not independent corroboration.

| ID and claim scope | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| E01 Deployment, training, UAT and optimization | [Locus customer success](https://locusrobotics.com/platform/customer-success-support/) | Undated / 2026-12-18 | Supplier's service description; no universal schedule or return |
| E02 Full-application ROI inputs | [A3 first-robot ROI](https://www.automate.org/robotics/blogs/calculating-the-roi-of-your-first-industrial-or-collaborative-robots) | 2018-09-18 / 2026-12-18 | Industry methodology, not current pricing |
| E03 Additional preparation and ongoing costs | [A3 cost guidance](https://www.automate.org/robotics/blogs/how-to-find-roi-in-robotic-automation) | Historical, exact date unconfirmed / 2026-12-18 | Industry guidance, not observed investment results |
| E04 Application/lifecycle risk assessment | [OSHA technical manual](https://www.osha.gov/otm/section-4-safety-hazards/chapter-4) | Undated live manual / 2026-12-18 | Process principles; contains older standards references |
| E05 Buyer-side assessment and sourcing | [HowToRobot assessment](https://howtorobot.com/uncover-potential), [sourcing](https://howtorobot.com/get-quotes) | Undated / 2026-12-18 | Primary offer; indexed passages accessible, full opens failed |
| E06 Investment calculator | [HowToRobot calculator](https://howtorobot.com/robot-investment-calculator) | Undated / 2026-12-18 | Forecast from user inputs |
| E07 Buyer-side project/readiness services | [ProLogLab](https://prologlab.com/) | Undated / 2026-12-18 | Self-described scope; no market-share or independence audit |
| E08 Integrator self-assessment | [Rigorous](https://www.rigorous.co/automation-readiness-self-assessment) | Undated / 2026-12-18 | Assessment offer; accuracy not validated here |
| E09 OEM journey and calculator | [MiR](https://mobile-industrial-robots.com/your-amr-journey) | Undated / 2026-12-18 | Planning capability, not observed ROI |
| E10 Cell simulation/virtual commissioning | [Siemens](https://www.siemens.com/en-gb/products/tecnomatix/offerings/process-simulate-x-standard/) | Undated / 2026-12-18 | Primary product scope |
| E11 Factory digital twins | [NVIDIA/BMW](https://www.nvidia.com/en-eu/case-studies/bmw-group-develop/) | Undated / 2026-12-18 | Vendor-published named customer example |
| E12 Cell motion/design optimization | [Realtime Robotics Resolver](https://rtr.ai/resolver/) | Undated / 2026-12-18 | Product capability; no universal savings adopted |
| E13 Development/execution platforms | [Wandelbots NOVA](https://www.wandelbots.com/wandelbots-nova-the-physical-ai-platform), [Intrinsic specifications](https://www.intrinsic.ai/legal/technical-specifications) | Undated; Intrinsic effective 2026-07-08 / 2026-12-18 | Supported configurations and intended users constrain scope |
| E14 Warehouse integration offering | [SVT FAQ](https://www.svtrobotics.com/faqs/) | Undated / 2026-12-18 | Primary commercial/technical description |
| E15 DHL integration-speed/site claims | [DHL/SVT announcement](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-accelerates-automation-deployments-with-svt-robotics-softbot-platform.html) | 2026-03-16 / 2026-12-18 | Customer announcement; repeat integration time, not full deployment or ROI |
| E16 Fleet monitoring/orchestration/intervention | [InOrbit](https://www.inorbit.ai/), [Formant operations](https://www.formant.ai/operations) | Undated / 2026-12-18 | Product scope, not independent value audit |
| E17 OEM simulation and dashboards | [OTTO Fleet Manager](https://ottomotors.com/fleet-manager/) | Undated / 2026-12-18 | Supplier capability description |
| E18 Bundled service models | [Formic](https://formic.co/full-service-automation), [RobCo RaaS](https://www.rob.co/en-us/solutions/robotics-as-a-service) | Undated live offers / 2026-12-18 | Actual pricing/SLAs not reviewed |
| E19 Readiness, exclusions and acceptance allocation | [RobCo default terms](https://www.rob.co/en-us/terms-and-conditions) | Undated / 2026-12-18 | Default terms; negotiated Order Terms control conflicts |
| E20 Assisted-picking process gains | [DHL/Locus](https://www.dhl.com/global-en/delivered/innovation/locus-robotics-robotic-picking.html) | Updated 2023-06 / 2026-12-18 | Customer marketing; historical process metrics, no financial model |
| E21 Transport integration and reported payback | [FORVIA/MiR](https://mobile-industrial-robots.com/de/falle/forvia) | Undated historical case, references 2023 plans / 2026-12-18 | Supplier-hosted case; payback inputs unavailable |
| E22 Multi-vendor CNC cell and forecast payback | [FT-Produktion/UR](https://www.universal-robots.com/case-stories/ft-produktion/) | Undated historical case, mentions 2017 investment / 2026-12-18 | Supplier-hosted case; nine months was expected |
| E23 Unloading rate and planned rollout | [DHL/Stretch](https://group.dhl.com/en/media-relations/press-releases/2025/dhl-group-signs-mou-with-boston-dynamics-and-accelerates-cross-business-automation-strategy.html) | 2025-05-13 / 2026-12-18 | “Up to” rate; MOU is not installed base |
| E24 Stretch acceptance and exceptions | [Boston Dynamics webinar](https://bostondynamics.com/webinars/your-blueprint-for-switching-to-automated-unloading/) | Undated / 2026-12-18 | Supplier-described sequence, not universal commitment |
| E25 Cleaning deployment and operating results | [Tennant guide](https://www.tennantco.com/content/dam/tennant/tennantco/products/Innovations/amr/robotics-implementation-guide-en-noam.pdf), [DPS case](https://www.tennantco.com/content/dam/resources/case-studies/dps-casestudy-en-noam.pdf) | 2025; case results through 2025-03 / 2026-12-18 | Supplier documents; hours are not net cash ROI |
| E26 Hospital deliveries and reported hours | [ChristianaCare annual report](https://christianacare.org/content/dam/ccorg/us/en/about-us/we-serve-together/about-us-pdf-we-serve-together-2022.pdf#page=13) | 2022, Apr–Nov table / 2026-12-18 | Customer report; indexed table read, direct endpoint failed; method not independently verified |
| E27 Hospital pilot evaluation design | [American Nurses Foundation model](https://anaprodsite2.nursingworld.org/globalassets/foundation/rni/logic-models/christianacare-logic-model.pdf) | Undated / 2026-12-18 | Proposed implementation/measures, not results |
| E28 Hospital countercase | [WSNA](https://www.wsna.org/news/2026/saying-goodbye-to-moxi-the-ai-powered-robot), [Proof News](https://www.proofnews.org/moxi/) | 2026-03-13; 2026-06-09 / 2026-12-18 | Worker/union account and reporting with hospital/vendor responses; no audited ROI |
| E29 Food-service infrastructure and human handoffs | [Pudu/Food Bayana](https://www.pudurobotics.com/uk/about/news/6705f7643d9093004330df68) | 2024-10-10 / 2026-12-18 | Supplier case; no numeric net return |
| E30 Local deployment and informal ROI estimate | [Pudu/El Portón](https://www.pudurobotics.com/en/case-studies/el-porton-restaurant-service-robotics-success) | Undated, discusses 24 months after 2023-05 / 2026-12-18 | Supplier/partner story; index exposes fuller text; ROI not formally tracked |
| E31 Crop-specific cost comparison and readiness | [Western Growers](https://wga.s3.us-west-1.amazonaws.com/cit/2024/cit_case-study_carbon-robotics.pdf) | 2024-03, using 2022–23 data / 2026-12-18 | Grower association using customer data; includes depreciation; historical and crop-specific |
| E32 Construction layout result and handoff | [DPR pilot](https://www.dpr.com/media/blog/dpr-and-dusty-robotics-collaborate-to-set-up-success-for-craft?collectionId=191965), [Dusty/DPR workflow](https://www.dustyrobotics.com/customers/dpr-construction) | 2021-11-02, updated 2022-08-23; workflow undated / 2026-12-18 | Customer-authored pilot plus vendor case; task-level attribution |
| E33 Inspection integration and custom safety payload | [Boston Dynamics/Woodside](https://bostondynamics.com/case-studies/woodside-energy-integrates-spot-for-enhanced-safety-at-lng-facility/) | Undated / 2026-12-18 | Supplier-hosted customer case; no financial ROI |
| E34 Humanoid pilot operations and site changes | [BMW](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html) | 2026-09-21, recounts 2025 pilot / 2026-12-18 | Customer operating account; no financial payback |
| E35 RaaS tote-transfer workflow | [GXO/Agility agreement](https://gxo.com/nl/news_article/gxo-signs-industry-first-multi-year-agreement-with-agility-robotics/) | 2024-06-27 / 2026-12-18 | Commercial agreement announcement, no unit economics |
| E36 Tote count and future expansion | [GXO/Agility update](https://investors.gxo.com/news-releases/news-release-details/gxo-and-agility-robotics-expand-partnership-accelerate) | 2026-10-26 / 2026-12-18 | Joint release; early-2027 sites planned, not completed |
| E37 Facility closures and financial charges | [Kroger FY2025 note 19](https://www.sec.gov/Archives/edgar/data/56873/000110465926037723/R28.htm), [full 10-K](https://www.sec.gov/Archives/edgar/data/56873/000110465926037723/kr-20260131x10k.htm) | FY ended 2026-01-31, filed 2026-03-31 / 2026-12-18 | Financial filing; table in millions; charges cover whole facilities and related obligations |
| E38 Illustrative financial sensitivity | [Method and arithmetic](../sources/2026-12-18-site-readiness-roi-notes/process-and-method.md) | 2026-12-18 | Invented assumptions; arithmetic checked with Python; not empirical return |

## Implications

### The most useful discovery target is a costly handoff in one repeated application

The following are **unvetted research directions**, not approved ideas or validated demand. They follow from the source map and the repository's earlier [competitive landscape](2026-12-15-competitive-landscape.md).

| Direction | Specific buyer and trigger | Useful proposed output | Existing alternative and critical uncertainty |
| --- | --- | --- | --- |
| Readiness-to-acceptance record | Integrator delivery lead preparing repeat installations | Survey evidence, prerequisite owners/costs, quoted assumptions, acceptance tests and change history in one record | Project tools, engineering documents and OEM portals; does fragmentation create material repeated loss? |
| Multi-site economics reconciliation | Customer automation/finance lead deciding the next site rollout | Compare modeled and observed cost per good unit; explain variance from volume, mix, intervention or integration | Internal analysts, BI and fleet dashboards; will the buyer share cost/staffing data and pay for the reconciliation? |
| Task-specific eligibility and exception analysis | OEM applications team or operator qualifying a particular workload | Quantify which inputs are suitable and how exceptions change staffing/cost | Manual trials, simulation and existing logs; can a repeatable method materially improve qualification economics? |

Generic ROI calculators, readiness scores, simulation and fleet dashboards have direct alternatives in the landscape. A stronger initial proposition would need to reduce a measured cost such as avoidable site visits, late prerequisites, change orders, acceptance disputes or unsupported rollout decisions. Cross-vendor neutrality is a capability to deliver and fund, not automatic differentiation.

### Make the next investigation concrete

Reconstruct three completed deployments and one stalled or reversed deployment within **one** application, using both supplier and operating-customer perspectives where access permits. This is a proposed research sample, not a statistical validation design.

Request the original site survey, quote/ROI assumptions, prerequisite list, acceptance record, a representative operating period and actual invoices/support/staffing records. Trace each material deviation to its owner and economic effect. Include changes unrelated to the robot when interpreting results.

The discovery should determine whether the costly work is predominantly engineering judgment, stakeholder coordination, data cleanup or repeatable analysis. Only the last two are obvious candidates for broad software automation; the others may support a focused service or a narrower tool. Founder access, integration burden, budget ownership and willingness to pay remain unknown.

## Open questions

- Which narrow workflow has repeat deployments and buyers we can reach with actual survey, acceptance and operating evidence?
- How often do prerequisites or quote assumptions change, and what is the documented cost of those changes?
- Who owns the relevant baseline and finance data, and can it be joined to supplier telemetry without substantial manual work?
- Do customers want independent economic verification, or will they accept an OEM/integrator's existing reporting?
- Which benefits become avoided cash spend, which support growth, and which are service-quality decisions?
- Can a new provider improve outcomes economically after travel, integration, support and domain expertise are included?

This report recommends a discovery direction; it does not change the space's portfolio status or approve a new business idea.
