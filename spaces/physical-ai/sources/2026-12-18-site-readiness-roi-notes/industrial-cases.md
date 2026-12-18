# Industrial robotics site readiness and ROI — research notes

Checked 2026-12-18. Primary-source focus. Customer and vendor case studies are statements by interested parties, not independent financial audits. Undated historical case studies are labeled below. Any suggested measurement or implication is analysis rather than a reported company result.

## 1. DHL and Locus: mature assisted picking, not autonomous item grasping

**Reported facts.** DHL's customer-owned article describes robots moving through aisles while people pick the items. It reports **30–180% higher units picked per hour** and **80% lower training time**, and says DHL Robotics Hub connects AMRs to warehouse management/control systems. These are historical productivity claims from an article updated June 2023; its deployment counts and rollout targets should not be presented as December 2026 installed-base facts. [DHL, updated June 2023](https://www.dhl.com/global-en/delivered/innovation/locus-robotics-robotic-picking.html).

**Current scale signal.** Locus says DHL reached one billion picks, with thousands of robots across more than 40 DHL-managed sites, coordinated with LocusONE. This is vendor-reported operating scale as of February 20, 2026. [Locus, February 20, 2026](https://locusrobotics.com/resources/blog/one-billion-dhl-warehouse-picks/).

**Analysis.** The deployment chain is OEM/platform → logistics operator and its warehouse managers/IT → client brand → shopper. Reduced picker walking and faster onboarding can increase capacity without meaning equivalent payroll reduction. ROI needs shift-level labor hours per shipped order, seasonal premiums, order mix, packing constraints and subscription/support charges. A 180% improvement in one process is not 180% whole-warehouse ROI.

## 2. Locus publishes what readiness actually entails

**Vendor process description.** Locus lays out kickoff and responsibilities; solution design around site, workflow, containers and targets; WMS/network definition and integration; installation, mapping and navigation validation; end-to-end testing and User Acceptance Testing; role-specific training for associates, supervisors and site champions; onsite go-live and stabilization. Its RaaS support includes monitoring, field service, repair and ongoing optimization. Performance reviews examine mission data, induction time, dwell time, order mix, associate performance and floor observations. Locus describes checkpoints at 14, 30, 60 and 90 days. [Locus Customer Success and Support, undated; checked December 18, 2026](https://locusrobotics.com/platform/customer-success-support/).

**Analysis.** Readiness is a joint operational implementation, not a robot spec sheet or Wi-Fi survey. This provides a useful pattern: agree success metrics before integration; validate navigation and end-to-end work; qualify multiple staff roles; reconcile the model with live operating data after launch. An external product must complement an OEM's established customer success teams rather than assume this workflow is absent.

## 3. DHL and Boston Dynamics Stretch: automate a dock task, integrate downstream

**Customer report.** DHL says its collaboration with Boston Dynamics began in 2018, with commercial Stretch introductions in North America in 2023 and expansion into the UK and Europe. It reports unloading rates **up to 700 cases/hour**, and joint development integrating conveyors and palletizers. A May 13, 2025 MOU paved the way for **more than 1,000 additional units**; this is a future deployment agreement, not evidence that that many were installed. DHL explicitly describes co-development, testing and scaling in its live facilities rather than only buying finished hardware. No deployment-level financial payback is disclosed in that release. [DHL, May 13, 2025](https://group.dhl.com/en/media-relations/press-releases/2025/dhl-group-signs-mou-with-boston-dynamics-and-accelerates-cross-business-automation-strategy.html).

**Analysis.** Site suitability depends on sustained floor-loaded container volume, freight mix and condition, dock geometry, human exception handling and downstream conveyor/palletizer capacity. The relevant outcome is the cost and elapsed time of completing the inbound workflow with normal exceptions. Treat 700/hour as a reported upper bound, not an average, SLA or ROI. A robot unloading faster than receiving can process creates a queue rather than more shipped output.

### Concrete vendor acceptance process

Boston Dynamics' webinar describes roughly three to four days of setup and three to four days of training, varying with trainee count, followed by a **site acceptance test** against agreed criteria. It says first productive boxes can be moving around day five, not that every entire project closes in five days. It describes connection to telescopic conveyors, LiDAR safety fields and configurable placement/singulation. Wet or soaked freight can require a person to remove and inspect it. [Boston Dynamics, *Your Blueprint for Switching to Automated Unloading*, undated; checked December 18, 2026](https://bostondynamics.com/webinars/your-blueprint-for-switching-to-automated-unloading/).

**Analysis.** This is concrete evidence for acceptance and exception handling, but no claim should imply this is the contractual schedule for all customers. Site changes and pre-arrival preparation can precede the quoted onsite work.

### Why robot success must include the next machine

Boston Dynamics' Otto/Hermes case study describes a robot wirelessly coordinating with a telescopic conveyor as it advances into the trailer. Hermes needed shipping labels oriented toward existing scanners, illustrating that pick success alone is insufficient. The same case announces a historical plan for Stretch at more than 20 facilities and Spot at more than 10 by 2025; it does not establish those rollout totals were completed. [Boston Dynamics Otto Group case study, undated; checked December 18, 2026](https://bostondynamics.com/case-studies/stretch-enhances-logistics-maintenance-at-otto-group/).

## 4. FORVIA Faurecia Písek and MiR: internal factory logistics

**Vendor-hosted customer case.** The historical case describes **14 MiR robots**, including heavy units moving empty/full pallets and MiR250 units replenishing components, covering three shifts and **24/7 operations**. MiR Fleet and internal scripts coordinate missions and interactions with doors, gates and a strapping machine. A special top module automates unloading at the line. The customer selected for global coverage, mapping/network/fleet capability and service. MiR reports **payback under two years**, without exposing a full cash-flow model. It also describes supervision, staff adoption and employees moving into supervision/programming. A Warehouse 4.0 rollout planned for 2023 is historical forward-looking content, not a verified completed expansion. [MiR, undated historical case referring to 2023 plans; checked December 18, 2026](https://mobile-industrial-robots.com/de/falle/forvia).

**Analysis.** Navigation autonomy does not remove process engineering: automatic docking/unloading, equipment handshakes, paths, scheduling and replenishment policy are part of the solution. Three-shift utilization can materially strengthen economics. The primary business owner is factory supply-chain/production management; maintenance, controls and floor teams retain operational responsibilities. Verify whether claimed labor savings became avoided hiring/overtime, reallocated capacity or actual lower spend.

## 5. FT-Produktion: a small factory buys a complete CNC-tending cell

**Vendor-hosted customer case.** This historical case assembles Universal Robots' arm, OnRobot dual grippers and EasyRobotics' ProFeeder through distributor/integrator **Edströms**, which supplies installation and training. It reports **500 hours saved for a run of 150,000 parts**, from a 12-second per-part reduction, and an owner's **expected nine-month payback**. An operator can tend three or four machines. Robots work up to 16 hours/day, five days/week. The shop makes many part types; personnel replenish trays and change configurations. An employee became a robot programmer/operator after two days of distributor training. [Universal Robots, undated historical case mentioning a 2017 investment; checked December 18, 2026](https://www.universal-robots.com/case-stories/ft-produktion/).

**Analysis.** This is a clear producer-to-customer chain: arm OEM → gripper/feeder suppliers → distributor/integrator → machine-shop owner/operators → automotive and other industrial customers. Customer readiness includes machine interfaces, repeatable part presentation, gripper reach, fixtures, batch duration and staff able to replenish/reconfigure the cell. It is misleading to describe the arm price as the total project cost. Nine months is a customer forecast reported by its supplier, not an independently verified realized return.

## 6. BMW and Figure 02: pilot operation and learning, not a published payback

**Customer-owned account.** BMW says Figure 02's ten-month 2025 pilot supported production of **more than 30,000 X3s**, moved **more than 90,000 components**, and accumulated approximately **1,250 operating hours**. The task was retrieving/positioning sheet metal for welding. Readiness changes included **additional barriers/partitions and better 5G coverage**. The robot learned movements in a test environment and connected via standardized interfaces. BMW deliberately chose an already highly automated body shop with an experienced workforce, communicated goals/workflows early, and used its Physical AI competence centre to evaluate partners and guide pilots. No unit cost, intervention rate, net savings or financial payback is disclosed. [BMW, September 21, 2026](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html).

**Analysis.** Do not equate assisting vehicle production with independently building complete vehicles. Neither elapsed pilot months nor a stated shift schedule supplies a valid uptime denominator. This is valuable task-level deployment evidence and a revealing readiness example; it does not establish superior economics over a fixed arm, cobot or human worker.

## 7. GXO, Agility Digit and SPANX: OEM → 3PL → brand

**Commercial structure.** GXO's June 27, 2024 release describes a late-2023 proof of concept progressing into a multiyear RaaS agreement. At the SPANX facility, Digit transfers totes from other mobile robots to conveyors. Agility Arc supports mapping, workflow definition, management and troubleshooting. [GXO, June 27, 2024](https://gxo.com/nl/news_article/gxo-signs-industry-first-multi-year-agreement-with-agility-robotics/).

**Follow-on evidence.** A joint release hosted by GXO says Digit moved **more than 100,000 totes** at Flowery Branch and announces additional North Carolina and Tennessee deployments **expected in early 2027**. Those additions were planned as of October 26, 2026; they are not completed deployments in this report. No price, all-in cost per tote, complete uptime series or financial payback is disclosed. [GXO and Agility, October 26, 2026](https://investors.gxo.com/news-releases/news-release-details/gxo-and-agility-robotics-expand-partnership-accelerate).

**Analysis.** Agility supplies robots, orchestration and service; GXO integrates/operates the fulfillment process for SPANX. The contract needs to define which party absorbs engineering work, interruptions and changes in throughput/demand. Public cumulative tote counts confirm useful work, but cannot determine ROI without robots, elapsed on-task hours, interventions and total fees. A later expansion is evidence of continuing buyer interest, not a public ROI calculation.

## Cross-case conclusions for the report (analysis)

- **A narrow workflow is the unit of deployment.** Picking travel, trailer unloading, pallet movement, CNC loading and sheet-metal placement have different readiness conditions. A building-wide readiness score can conceal task-specific blockers.
- **The system boundary matters.** Robots interact with WMS/MES/ERP, doors, conveyors, machines, people and downstream capacity. Readiness must test these connections as a complete workflow.
- **Robotics vendors already do deployment and value engineering.** Locus' formal implementation and post-live optimization show that a startup is competing with service teams and embedded workflows, not just spreadsheets.
- **Intermediaries can be the real customer.** A robot maker may sell to a 3PL or integrator rather than the consumer brand. The party controlling the operating data and the party receiving savings can differ.
- **Use evidence maturity labels.** Historical supplier forecast (FT); supplier-reported payback (MiR); customer-reported process gains (DHL); operational pilot counts without ROI (BMW); commercial RaaS plus expansion plans without public unit economics (GXO).
- **Measure the counterfactual.** Compare cost per good completed unit at equivalent mix, demand and service level. Separate paid hours avoided, overtime/recruiting avoided, redeployed hours and incremental contribution margin. Count site preparation, integration, safety work, support, exceptions, reconfiguration and stabilization.
- **Customer readiness has a supplier counterpart.** The provider needs deployment engineers, repeatable acceptance, field repair, spares, remote diagnosis and a financially sustainable contract. Customer economics can look good while vendor service costs erase margin.

## Evidence ledger for integration

| ID | Claim scope | Source date / checked | Evidence type / limitation |
|---|---|---|---|
| IND-1 | DHL/Locus 30–180% picker throughput; 80% training reduction; Robotics Hub | Updated June 2023 / 2026-12-18 | Customer-owned marketing; process metric, not full ROI; old rollout counts |
| IND-2 | DHL/Locus one billion picks and 40+ sites | 2026-02-20 / 2026-12-18 | Vendor-reported scale, cumulative count |
| IND-3 | Locus mapping, WMS/network, UAT, training, monitoring and optimization | Undated / 2026-12-18 | Vendor's explicit service description, no universal delivery guarantee |
| IND-4 | DHL/Stretch up to 700/hour and 1,000+ additional-unit MOU | 2025-05-13 / 2026-12-18 | Customer report; upper bound and future agreement |
| IND-5 | Stretch setup/training/acceptance and human freight exceptions | Undated / 2026-12-18 | Vendor webinar, illustrative onsite deployment sequence |
| IND-6 | Hermes conveyor integration and scanner label orientation | Undated / 2026-12-18 | Vendor-hosted customer case, qualitative integration evidence |
| IND-7 | FORVIA 14 robots, 24/7, doors/equipment integration, <2-year payback | Historical, refers to 2023 plans / 2026-12-18 | Vendor-hosted customer case; financial inputs undisclosed |
| IND-8 | FT multi-vendor cell/integrator, 500 hours saved and expected 9-month payback | Historical, mentions 2017 / 2026-12-18 | Vendor-hosted customer forecast, not verified realized ROI |
| IND-9 | BMW Figure 02 production assistance and readiness changes | 2026-09-21 / 2026-12-18 | Customer-owned operating account; no financial ROI |
| IND-10 | GXO/Agility multiyear RaaS at SPANX, Arc and tote workflow | 2024-06-27 / 2026-12-18 | Customer press release, commercial agreement, no unit economics |
| IND-11 | GXO >100,000 totes and planned early-2027 additional sites | 2026-10-26 / 2026-12-18 | Joint customer/vendor release; planned sites not completed |
