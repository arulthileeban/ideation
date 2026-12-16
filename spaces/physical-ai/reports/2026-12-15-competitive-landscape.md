# Physical AI — competitive landscape

- **Space:** physical-ai
- **Date:** 2026-12-15
- **Type:** competitor map
- **Status:** draft; desk research, no hands-on product comparison
- **Coverage:** 34 selected product/ecosystem profiles plus adjacent-sector context. Profiles are not 34 independent companies: one organization can supply several layers, and open-source projects are substitutes rather than companies. The final coverage audit added C34 for the spatial-world layer.

## Summary

- **The earlier map understated direct competition for regression acceptance.** Foxglove documents outcome-labeled grasp tests across software revisions; SignalFlag, renamed from ReSim in September 2026, offers evaluation orchestration and log-to-simulation scenarios; Roboto offers automated analysis and failure investigation. [E14–E16, E39]
- Competition spans models, open development components, data/evaluation tools, fleet platforms and vertically integrated suppliers. These layers can be partners, substitutes and distribution channels simultaneously; a flat ranking would mislead.
- Industrial incumbents also supply simulation/programming and integration ecosystems. A new deployment or commissioning tool competes against an installed workflow, including the integrator's labor, rather than an empty software category. [E22–E24]
- Commercial evidence varies: GXO reports live Digit work and future expansion; BMW describes its humanoid work as pilots; Locus and Exotec publish named customer accounts. None supplies comparable unit economics across embodiments. [E26–E27, E31–E32]
- **Revised recommendation:** Investigate a buyer's remaining acceptance/support work after trying available tools. Do not proceed on the claim that turning incidents into regression cases is itself a novel product. Differentiation and willingness to pay remain unknown.

## Question

Who already supplies the primitives and buyer workflows identified in the [architecture report](2026-12-15-primitives-and-architecture.md), and what would a new entrant need to prove against them? This extends, and qualifies the opportunity recommendations in, the [earlier domain assessment](2026-12-15-domain-evaluation.md).

## Findings

### 1. Comparison rules

The table distinguishes **enabler** (a component we could use), **direct** (materially overlaps a proposed workflow), **adjacent** (competes for related budget), and **vertical substitute** (the buyer purchases an integrated task outcome instead of assembling software). These labels are our analysis relative to the four candidate workflows, not permanent company classifications.

“Offered” means an inspected product, code release, access route or commercial announcement exists. “Pilot,” “announced” and “operating” remain distinct. Published feature descriptions do not verify quality or every integration; a missing statement is **unknown**, not evidence a feature is absent. Prices are **not established in this review** unless specifically reported. That wording does not mean a vendor has no price or is expensive. Channel/advantage interpretations below are our judgments from the inspected product shape, not measured sales efficiency or market share.

### 2. Models, adaptation and compute

| ID / relationship | Provider and intended buyer | Offered scope and access | Deployment / economic model | Advantage, limitation and implication |
| --- | --- | --- | --- | --- |
| **C01 — Enabler / adjacent platform** | Google DeepMind; autonomy developers/OEM partners | Gemini Robotics 2 separates reasoning, action and on-device offerings; access differs by component. [E01] | Developer/partner integration; our target contract, deployment support and all-in inference price unverified. | Model capability plus ecosystem could absorb parts of orchestration; task-specific field performance and portability need testing. |
| **C02 — Enabler / adjacent platform** | Physical Intelligence; robot builders adapting tasks | Pi API beta manages fine-tuning and hosted inference from uploaded data. [E02] | Managed compute/gateway creates a service dependency; beta terms and price require diligence. | Reduces infrastructure work but does not supply site acceptance. Compare hosted dependence with a locally deployable alternative. |
| **C03 — Enabler / broad platform** | NVIDIA; robotics developers and infrastructure buyers | GR00T N1.7, Isaac tools, Cosmos world models and Isaac ROS perception packages. GR00T code is Apache 2.0; its weights use NVIDIA Open Model License. Other assets have their own terms. [E03, E42, E44] | Local assets/developer tools plus compute ecosystem; licenses, runtime and simulation assets must be checked separately. | Breadth spans perception, policy and generated environments. It does not establish target-task performance or replace physical validation. |
| **C04 — Enabler / potential platform substitute** | Skild AI; robot/OEM partners | S1's August 2026 account describes video-prompted adaptation and partner work. [E04] | Partner model; self-service availability, supported target hardware and contract economics not established here. | Demonstrations support research progress, not a field reliability ranking. Do not assume generalization across a buyer's object mix. |
| **C05 — Enabler / research competitor** | Generalist; embodied-model partners/developers | Company index lists GEN-1.6 in December after GEN-1.5; inspected evidence is research/product updates. [E05] | Access, deployment entitlement and pricing require direct verification. | A proprietary data/model approach is an alternative to adapting public assets. Company experiment claims do not establish independent commercial mastery. |
| **C34 — Enabler / spatial-world alternative** | World Labs Atlas; simulation/research and spatial-application builders | Current product offers world generation/reconstruction, mesh export and APIs, and lists robotics simulation as a use. Historical World API launched with Marble in January 2026. [E43] | API/application access; target current terms, price, export permissions and supported integrations need checking. | Competes with manual scene creation and adjacent simulation-data tooling. A plausible scene does not prove calibrated contact dynamics or accepted physical robot performance. |

### 3. Open components and internal-build substitutes

| ID / relationship | Project and user | Offered scope / access | Integration and economic model | Advantage, limitation and implication |
| --- | --- | --- | --- | --- |
| **C06 — Enabler / build substitute** | Hugging Face LeRobot; ML/robotics teams | Open code and integrated data/training/inference workflows; 0.7 released November 2026. [E06] | Adopt source and supported models/hardware; compute, integration and operations remain our costs. | Broad workflow coverage constrains a thin training wrapper. Check each model/dataset's terms separately from framework code. |
| **C07 — Enabler / build substitute** | OpenVLA; manipulation researchers/developers | Released VLA code, checkpoints and adaptation instructions. [E07] | Team owns runtime, fine-tuning and robot integration; upstream/base-model terms require inspection. | Useful baseline without inventing a foundation model. Release availability does not establish production support or target-robot success. |
| **C08 — Enabler / build substitute** | ROS 2 ecosystem; robot platform teams | Public middleware/client-library ecosystem and development tooling. [E08] | Integration, distribution/version choice and commercial support are separate decisions. | Interfaces and existing engineering expertise are advantages. ROS adoption alone does not guarantee real-time or cross-vendor behavior. |
| **C09 — Enabler / adjacent tooling** | MoveIt 2; manipulation engineers | Planning, constraints and trajectory interfaces with interchangeable planners. [E09] | Open project plus optional supplier support/integration; our total delivery cost unknown. | A concrete alternative to replacing all planning with a VLA. Validate contact-rich tasks and physical outcomes separately. |
| **C10 — Enabler / build substitute** | Nav2; mobile-robot engineers | Public navigation framework with structured behaviors. [E10] | Team integrates sensing/maps, robot controls and recovery behavior. | Supplies substantial navigation plumbing. Site-specific localization, human interactions and recovery remain acceptance questions. |
| **C11 — Enabler / simulation substitute** | MuJoCo; controls/learning teams | Public dynamics simulation, Apache 2.0 source. [E11] | Self-managed models/compute or integrations supplied by others. | Accessible dynamics experimentation; an accurate contact model for the target task is not automatic. |
| **C12 — Enabler / simulation substitute** | Gazebo; robot/systems developers | Public simulation tooling for worlds, sensors, plugins and ROS interaction. [E12] | Integration and maintenance of simulator/ROS/plugin versions are team responsibilities. | A systems-testing alternative; compare actual scenario needs rather than choosing by rendered appearance. |
| **C13 — Enabler / orchestration substitute** | Open-RMF; fleet/site integrators | Multi-fleet management framework and adapter ecosystem. [E13] | Build adapters and site coordination around public components; implementation/support costs remain. | Direct alternative to purchasing generic fleet coordination. Existing adapters do not establish compatibility with every customer's robot APIs. |

### 4. Data, evaluation, deployment and operations

| ID / relationship | Provider and buyer | Offered workflow / access | Deployment and economic model | Advantage, limitation and implication |
| --- | --- | --- | --- | --- |
| **C14 — Direct: regression/data workflow** | Foxglove; robotics engineering teams | Guide explicitly creates labeled grasp episodes, frozen test versions and baseline/candidate comparisons using the team's test tools. [E14] | Code/MCAP integration; Free plan, Pro $20/month base plus usage/additional seats/devices, Enterprise custom. Target total remains unknown. [E40] | Very close overlap with the initial regression hypothesis. Dataset/version and outcome-label handling are existing capabilities, not assumed whitespace. |
| **C15 — Direct: evaluation/scenario workflow** | SignalFlag, formerly ReSim since 2026-09-21; autonomy/release teams. [E39] | Hardware, replay and simulation tests; A/B metrics and scenario creation from logs. [E15] | Listed Starter $0, Growth $99/month and Professional $500/month, with credits and additional usage charges; Enterprise quote. Scenario service is Enterprise on the inspected table. | Challenges both generic evaluation and affordability positioning. Total cost requires workload, retention, integration and service estimates; advertised breadth is not a quality benchmark. |
| **C16 — Direct: diagnosis/data workflow** | Roboto; robotics data/reliability teams | Analysis automation, curated datasets and failure investigation; July 2026 Agents complement code-based Actions. [E16] | Free up to three users/100 GB; Premium and Enterprise custom, with self-managed deployment listed in Enterprise. Target workload total unknown. [E41] | Named customer testimonials make it a concrete diligence target, although savings are vendor-curated. A natural-language incident assistant overlaps an offered product. |
| **C17 — Direct/enabler: data foundation** | Rerun; robotics/data-platform teams | Open SDK for logging/query/visualization plus Rerun DB indexing recordings in customer cloud storage. [E17] | Open SDK and commercial database path; total enterprise terms unverified. | Shared data foundation can support an internal application. Compare an add-on against building it on Rerun, not only against raw logs. |
| **C18 — Direct: fleet/exception operations** | Formant; fleet owners/OEM operations | Multi-vendor orchestration, governed AI interaction and synchronized operation/intervention records. [E18] | Platform integration with robot/business systems; pricing and target adapter readiness unverified. | Existing operations relationship can own diagnosis and data capture. Cross-vendor coverage is a claim to test on the actual fleet. |
| **C19 — Direct: incidents/intervention** | InOrbit; operators/robot OEMs | Incident exploration, actions, mission tracking and levels of teleoperation. [E19] | Cloud-enabled operations and robot integrations; target cost/access terms unverified. | A concrete substitute for exception-triage UI. Prove a specific cost left after existing incident workflows. |
| **C20 — Direct/enabler: robot application lifecycle** | Viam; builders, integrators and OEMs | Hardware APIs, local data capture/sync, fleet configuration, OTA, restore and customer-facing application infrastructure. [E20] | Edge server plus managed cloud/API layer; target pricing, export and contract terms require review. | Broad lifecycle overlap constrains a generic robot-management layer. Can also be an implementation partner; platform safety marketing does not certify our application. |
| **C21 — Direct: workcell deployment/commissioning** | Intrinsic Flowstate; institutional robotics developers/integrators | Digital workcells, skills, behavior trees, simulation and physical deployment; technical specs define developer responsibility. [E21] | Developer/partner access; supported hardware and commercial terms need verification. | Direct alternative to commissioning software. Customer-created skills and acceptance/backup responsibilities remain explicit; an assumed absent handover feature is not evidence. |

### 5. Integrated industrial and vertical alternatives

| ID / relationship | Provider / buyer | Offering and maturity evidence | Delivery / commercial model | Advantage, limit and implication |
| --- | --- | --- | --- | --- |
| **C22 — Vertical/tooling substitute** | ABB; plant engineers/integrators | RobotStudio supports offline programming, cell simulation, collisions and cycle analysis; license options are published. [E22] | Robot/controller ecosystem, licensed software and integrator delivery; our configuration quote unknown. | Existing engineering workflow competes with new cell-acceptance tooling. No claim of automatic general-purpose AI autonomy. |
| **C23 — Vertical/tooling substitute** | FANUC; plants/integrators | ROBOGUIDE V10 provides cell/program simulation and virtual-controller workflows. [E23] | Software alongside robot ecosystem and specialist engineering; price not established. | Familiar simulation and commissioning alternative. A vendor simulator does not prove acceptance under new object/contact conditions. |
| **C24 — Vertical/enabler** | Universal Robots; manufacturers/developers | PolyScope/PolyScope X, UR+ and developer interfaces support application extension; core software is included with the robot, some packages cost extra. [E24] | Hardware plus application/partner ecosystem; full cell cost exceeds an arm purchase. | Existing integration/distribution can favor a partner product. Additional software must justify value beyond included capabilities and integrator services. |
| **C25 — Vertical substitute** | Boston Dynamics; warehouse and industrial operators | Stretch commercial unloading and Spot inspection products; December vendor release reports 50 million cumulative boxes. [E25] | Task machines, software/integration and service; target price and intervention burden unverified. | Established narrow task alternative to a generalist body. A cumulative box count is not per-site availability, margin or autonomy without assistance. |
| **C26 — Vertical substitute** | Agility/Digit; logistics operators | GXO's October release describes live commercial Georgia operations and additional sites expected in 2027. [E26] | RaaS arrangement with task/fleet infrastructure; unit price/economics undisclosed. | Named customer commitment is stronger than a demo. Planned sites are not current installed capacity; compare task fit and service burden. |
| **C27 — Vertical substitute** | Figure; manufacturing/logistics operators | BMW reports Figure 02's 2025 production pilot; Figure's June 2026 account describes Figure 03 in a new BMW logistics demonstration. [E27] | Integrated robot/policy and partner delivery; commercial terms unverified. | Embodiment + task data can constrain external tooling access. A pilot touching production is still distinct from independently proven repeatable economics. |
| **C28 — Vertical alternative, scope unverified** | Apptronik/Apollo; manufacturers/warehouse operators | Current product site offers a modular humanoid platform and industrial application paths. [E28] | Partner/contact sales; target delivery status and operating outcomes not established by the inspected page. | Relevant OEM/distribution alternative. Product positioning is not evidence of installed productive fleet scale. |
| **C29 — Domestic vertical alternative** | 1X/NEO; households/early adopters | October 2025 launch describes chores and expert-assisted learning for unknown tasks. [E29] | Consumer/assisted-service product; current paid delivery, retention and autonomous fraction not established here. | Service and data loop matter alongside hardware. Do not equate preorder/launch with unsupervised general household reliability. |
| **C30 — Embodiment/enabler** | Unitree G1; research/development buyers | Official page lists $13,500 base hardware before tax/shipping; development support appears on EDU, priced by contact sales. [E30] | Hardware/variant-specific access; integration, hands, compute and support are additional diligence. | Entry hardware price is not a programmable fully deployed task price. Target capability/firmware must be checked by variant. |
| **C31 — Vertical substitute** | Locus Robotics; warehouse operations | Named DHL case describes expansion from a pilot to an operating picking deployment. [E31] | Robot solution integrated with WMS and operations; contract price not established here. | Task integration and operational relationship constrain generic orchestration entry. Vendor-selected gains are not a controlled comparison to humanoids. |
| **C32 — Vertical/integrator substitute** | Exotec; distribution operators | March 2026 Skyfleet announcement describes a seven-site Decathlon program and reusable system architecture. [E32] | OEM plus integrator, robot storage system and execution software; target pricing unknown. | Repeated site delivery is already an explicit supplier proposition. Do not turn program-wide supplier numbers into independently measured site outcomes. |
| **C33 — Vertical inspection substitute** | ANYbotics; asset/reliability operators | Current case material and webinar describe ANYmal inspection at BASF/Equinor, including explosion-rated environments. [E33] | Robot/payload/inspection solution with site integration; our target commercial terms unknown. | Inspection analytics and asset integration may already be bundled. Customer participation strengthens evidence of use, not independent maintenance ROI. |

### 6. Head-to-head tests of the four prior hypotheses

These are revised discovery judgments, not approved portfolio decisions.

| Prior hypothesis | Closest substitutes to investigate | Test before proposing a new company |
| --- | --- | --- |
| Manipulation regression acceptance | Foxglove's exact grasp guide; SignalFlag tests/scenarios; Roboto analysis; LeRobot/internal CI; OEM acceptance engineers | Configure a real task using current tools. Document the remaining release decision, work hours, data/physical-test access and owner. A versioned dataset or AI summary alone is insufficient differentiation. |
| Material-handling exception diagnosis | Roboto, InOrbit, Formant, Viam and the OEM's support desk | Replay held-out customer incidents through the existing process and best relevant tool. Determine whether the residual cost is missing data, diagnosis, recovery authority or physical repair. |
| Repeated-cell commissioning evidence | Intrinsic Flowstate, ABB RobotStudio, FANUC ROBOGUIDE, UR ecosystem and integrator delivery packs | Follow three repeated deployments. Identify evidence that cannot already be captured economically; verify reuse rather than assuming every cell has the same acceptance needs. |
| Inspection-to-maintenance workflow | Spot/Orbit and ANYbotics inspection stack; plant asset/maintenance systems; human reliability team | Trace an actual detection through reviewed maintenance closeout. Missing robot-specific software is not proven if the bottleneck is an existing work-order process or unreliable observation. |

**Economic comparison:** Obtain the same task workload, retention, integrations, support expectations and physical-test obligations before comparing prices. SignalFlag's accessible entry plans rebut the assumption that all evaluation platforms are enterprise-only, while not proving a lower total cost. An internal implementation has staff, maintenance and opportunity costs; “free source” is not free delivery. Hardware comparisons need conforming output, availability, intervention hours, service and financing in a common denominator.

**Potential advantage, still hypothetical:** A startup might own a difficult task-specific measurement protocol, permissioned failure distribution or delivery relationship. An integration can create customer value, but that does not establish defensibility or repeatable software margins. Treat partner distribution, supplier bundling and internal-build competence as active competitive questions.

### 7. Breadth beyond the core sample

The 34 profiles emphasize manipulation, logistics, mobile inspection, spatial-world tools and their software. Physical AI also touches the sectors below. These entries add architectural context, not a second equally complete market evaluation; their buyer channels and operating assumptions require separate research.

| Sector / representative | Verified contextual evidence | What this review leaves unresolved |
| --- | --- | --- |
| Road autonomy / Waymo | September 2026 first-public-rider announcement in three cities, plus a published readiness methodology. [E34] | Current local availability/operating restrictions, vehicle economics, insurance and route-level acceptance. Do not transfer road-autonomy metrics to a factory arm. |
| Drones / Skydio | Ops Center offers mission, fleet and remote-flight workflows; FAQ makes approvals conditional on the operation. [E35] | Exact aircraft/site integration, applicable approvals, pilot concurrency and mission cost. “Remote” is not identical to no responsible operator. |
| Agriculture / Deere | Official tractor page describes autonomous tillage, perception upgrades and Operations Center supervision; page says orders will open soon. [E36] | Target-region delivery, crop/task seasonal economics, dealer service and comparison with other agricultural OEMs. Product announcement is not an installed-fleet census. |
| Heavy equipment / Caterpillar | January 2026 account describes an operating Luck Stone quarry application and embedded implementation work. [E37] | Broader rollout, site network/service cost and transfer beyond the documented operating task. |
| Medical systems / Intuitive | Instrument documentation explicitly describes surgeon-console control. [E38] | Autonomy levels, clinical evaluation, procurement and specific product authorizations. Robotic assistance is not evidence of autonomous surgery. |

Consumer floor robots, surgical systems, road vehicles, drones and humanoids cannot be ranked by one success percentage. A sector-specific analysis would need its own competitors, buyer, denominator and delivery evidence. Other geographic ecosystems, specialist actuators/sensors and data-collection services are follow-up coverage gaps; their absence from this selected sample is not evidence they are unimportant or uncontested.

### 8. Primitive-to-alternative coverage crosswalk

This crosswalk is our synthesis of the profiles above and the companion architecture. It makes coverage inspectable; it does not assert interchangeable implementations, guaranteed integration or an absent capability. Component examples in the architecture are not counted as additional fully profiled companies.

| Primitive group | Mapped alternatives / building blocks | Remaining comparison |
| --- | --- | --- |
| P01–P02: embodiment, sensing, calibration | C22–C30 supply different machine/platform choices; the architecture separately examines gripper/vacuum/stereo/tactile examples | Select payload/contact/sensing requirements and measure target-task performance; no full component procurement comparison was run |
| P03/P06: middleware, motion and control | C08–C10, C21 and OEM controller ecosystems | Pin versions/drivers, timing and hardware interfaces; an open planning API is not accepted physical execution |
| P04: observed state and world representation | C03 perception packages; C34 spatial-world tools | Keep measured geometry distinct from generated scenes; test calibration and the required state representation |
| P05/P07: task/recovery logic and learned policies | C01–C07, C09–C10, C21 | Compare explicit logic and learned policies on the same task distribution, recovery and intervention denominator |
| P08: inference/runtime | C02–C03, C20 and the selected OEM's runtime | Tail latency, local/cloud dependency, power and target-asset deployment rights |
| P09–P10: demonstrations, data and lineage | C06, C14, C16–C20 | Outcome labels, rights, synchronization, export and held-out separation under actual customer contracts |
| P11: simulation and generated environments | C03, C11–C12, C15 and C34 | Distinguish dynamics, scene generation and learned futures; measure agreement with relevant physical failures |
| P12–P13: evaluation and site acceptance | C14–C16, C21–C24 and integrator/customer acceptance teams | A reproducible tool result versus a responsible release/site decision; physical trial access and false-pass cost |
| P14–P15: fleet, interventions and staged change | C13, C18–C20 and integrated vertical suppliers | Multi-vendor adapters, job interfaces, rollback bundles and end-to-end site throughput |
| P16: service and retirement | OEM/integrator/operator obligations across C22–C33; data/export responsibilities across tool suppliers | Contract-specific repair/recalibration, parts, support, exit and retained-data obligations remain unverified |

## Evidence

All links checked **2026-12-15**. Living pages have no verified publication date unless stated. This is a product/evidence map, not a procurement certification, market-share table or audit of financial traction. Each profile's interpretation is ours; source evidence establishes only the stated offering or event.

| ID / support | Primary source | Source date / limitation |
| --- | --- | --- |
| E01 — C01 reasoning/action split and access | [Google Gemini Robotics 2](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/) | 2026-07-30; vendor release/controlled research. |
| E02 — C02 managed adaptation and gateway | [PI API beta](https://www.pi.website/blog/api-beta) | 2026-10-13; beta, not audited target-site ROI. |
| E03 — C03 code/weights licensing and toolchain | [GR00T repository](https://github.com/NVIDIA/Isaac-GR00T), [Isaac Sim](https://developer.nvidia.com/isaac/sim) | Living official materials; framework, weights and runtime terms differ. |
| E04 — C04 video-prompted model/partner account | [Skild S1](https://skild.ai/blogs/s1) | August 2026; vendor experiments, access terms not independently established. |
| E05 — C05 current model chronology | [Generalist research index](https://generalistai.com/blog) | GEN-1.6 entry 2026-12-08; chronology rather than proof of production success. |
| E06 — C06 open development workflow | [LeRobot 0.7](https://huggingface.co/blog/lerobot/lerobot-release-v070) | 2026-11-05; maintainer release. |
| E07 — C07 released code/checkpoints/adaptation | [OpenVLA repository](https://github.com/openvla/openvla) | Living repository; no application acceptance test conducted. |
| E08 — C08 middleware ecosystem | [ROS 2 root repository](https://github.com/ros2/ros2) | Living upstream; not a turnkey robot product. |
| E09 — C09 planning interfaces | [MoveIt documentation](https://moveit.picknik.ai/main/doc/concepts/motion_planning.html) | Living Rolling documentation. |
| E10 — C10 navigation framework | [Nav2 repository](https://github.com/ros-navigation/navigation2) | Living upstream; no site coverage test. |
| E11 — C11 simulator and license | [MuJoCo repository](https://github.com/google-deepmind/mujoco) | Living upstream; Apache 2.0 source. |
| E12 — C12 simulation/ROS interfaces | [Gazebo documentation](https://gazebosim.org/docs/latest/getstarted/) | Living Jetty documentation. |
| E13 — C13 multi-fleet framework/adapters | [Open-RMF](https://github.com/open-rmf/rmf) | Living upstream; adapters require task validation. |
| E14 — C14 exact regression workflow | [Foxglove testing guide](https://docs.foxglove.dev/docs/data/datasets/testing) | Living docs; test execution remains in user tools. |
| E15 — C15 tests/scenarios/pricing | [SignalFlag product](https://signalflag.ai/product), [Scenario creation](https://signalflag.ai/scenario-creation-service), [Pricing](https://signalflag.ai/pricing) | Living pages; ReSim product URL redirects here. Prices exclude workload-dependent charges; no effectiveness test. |
| E16 — C16 analysis and Agents/Actions | [Roboto Agents](https://www.roboto.ai/blog/agents-launch/), [Product/customer account](https://www.roboto.ai/) | Launch 2026-07-21; vendor-selected customer testimony. |
| E17 — C17 SDK and customer-storage database | [Rerun](https://rerun.com/) | Living product site; no performance comparison performed. |
| E18 — C18 orchestration and data scope | [Formant products](https://www.formant.ai/products) | Living vendor description. |
| E19 — C19 incidents/interventions | [InOrbit operations](https://www.inorbit.ai/operations) | Living vendor description. |
| E20 — C20 hardware/data/application lifecycle | [Viam overview](https://www.viam.com/platform/overview), [Operate](https://www.viam.com/platform/operate) | Living vendor pages; contract/runtime limits untested. |
| E21 — C21 workcell/developer scope | [Intrinsic Flowstate](https://www.intrinsic.ai/flowstate), [Technical specifications](https://www.intrinsic.ai/legal/technical-specifications) | Specs effective 2026-07-08; vendor scope, not application certification. |
| E22 — C22 programming/simulation/licenses | [ABB RobotStudio](https://one.robotics.abb.com/en/software/p/RobotStudio) | Living product/license-options page; actual quote unknown. |
| E23 — C23 offline programming | [FANUC ROBOGUIDE](https://www.fanucamerica.com/products/robots/roboguide) | Living V10 product page; savings claims not adopted. |
| E24 — C24 core/extra software and ecosystem | [UR official FAQ](https://www.universal-robots.com/insights/faq/) | Living documentation; bundle definitions depend on hardware generation. |
| E25 — C25 task products/commercial metric | [Stretch milestone](https://bostondynamics.com/news/boston-dynamics-stretch-robots-have-autonomously-unloaded-50-million-boxes/), [Inspection](https://bostondynamics.com/solutions/inspection/) | Milestone 2026-12-02; cumulative vendor metric, no margin/intervention denominator. |
| E26 — C26 current versus future deployments | [GXO/Agility expansion](https://www.agilityrobotics.com/content/gxo-and-agility-robotics-expand-partnership-to-accelerate-deployment-of-humanoids-in-u-s-operations) | 2026-10-26; commercial arrangement and forward-looking expansion. |
| E27 — C27 customer pilot and next-generation demo | [BMW account](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html), [Figure 03 at BMW](https://www.figure.ai/news/f-03-at-bmw) | 2026-09-21 / 2026-06-30; customer account versus supplier demo. |
| E28 — C28 current platform positioning | [Apptronik](https://apptronik.com/) | Living page; installation scale and economics not established. |
| E29 — C29 chores/expert assistance announcement | [1X NEO launch](https://www.1x.tech/discover/neo-home-robot) | 2025-10-28; historical launch, current deliveries not confirmed here. |
| E30 — C30 hardware/EDU access and price | [Unitree G1 official comparison](https://www.unitree.com/g1/) | Living table; base excludes tax/shipping, EDU quote, some shown features under development. |
| E31 — C31 named operating deployment | [Locus/DHL case](https://locusrobotics.com/customers/dhl-life-sciences/) | Publication date not shown; vendor-curated customer account, not independently controlled ROI. |
| E32 — C32 repeat deployment program | [Exotec/Decathlon Skyfleet](https://www.exotec.com/news/decathlon-scales-european-logistics-with-exotecs-skyfleet-multi-site-automation-program/) | 2026-03-24; supplier announcement/customer quote, no independent site audit. |
| E33 — C33 inspection use and site context | [ANYbotics BASF/Equinor webinar](https://www.anybotics.com/webinars-on-demand/webinar-subscription-anymal-x-deployments-at-basf-and-equinor/) | Undated; customer participants listed, full webinar not reviewed. |
| E34 — Road sector context | [Waymo rider announcement](https://waymo.com/blog/2026/09/ride-in-denver-san-diego-tampa/), [Readiness methodology](https://waymo.com/blog/2025/06/safe-to-deploy/) | 2026-09-01 / June 2025; dated event/method, not today's unrestricted operating map. |
| E35 — Drone operations context | [Skydio Ops Center](https://www.skydio.com/software/ops-center), [FAQ](https://www.skydio.com/software/ops-center/faqs) | Living pages; operation-specific approval requirements, not permission for any flight. |
| E36 — Agricultural autonomy context | [Deere autonomous tractor](https://www.deere.com/en-us/products-solutions/tractors/autonomous-tractor/) | Living page; availability conditional; no installed-base count asserted. |
| E37 — Heavy-equipment operations context | [Caterpillar/Luck Stone](https://www.caterpillar.com/content/caterpillarDotCom/en/news/caterpillarNews/2026/scaling-autonomy-system.html) | 2026-01-07; supplier/customer operating account. |
| E38 — Medical control context | [Intuitive instruments](https://www.intuitive.com/en-us/products-and-services/da-vinci/instruments) | Living product documentation; surgeon control, not autonomous surgery evidence. |
| E39 — ReSim/SignalFlag identity and rename date | [Official rename notice](https://www.signalflag.ai/blog/resim-is-now-signalflag), [Migration documentation](https://docs.resim.ai/rename/) | 2026-09-21; same product/team/account, not two independent competitors. |
| E40 — Foxglove published access/pricing | [Foxglove pricing](https://foxglove.dev/pricing) | Living pricing page; plan inclusions and incremental charges apply; not a target-workload quote. |
| E41 — Roboto published access/pricing | [Roboto pricing](https://www.roboto.ai/pricing/) | Living pricing page; limited free resources, higher tiers custom; total usage/integration cost unmeasured. |
| E42 — C03 world-model and action-conditioned simulation scope | [NVIDIA Cosmos](https://github.com/NVIDIA/cosmos) | Living official repository checked 2026-12-15; offered models/workflows, no independent target-task test. |
| E43 — C34 spatial worlds and API chronology | [World Labs Atlas](https://worldlabs.ai/atlas), [World API launch](https://worldlabs.ai/blog/announcing-the-world-api) | Current page undated; launch 2026-01-21, checked 2026-12-15; current endpoint terms, pricing and dynamics fidelity not established. |
| E44 — C03 perception/localization implementation examples | [NVIDIA Isaac ROS](https://developer.nvidia.com/isaac/ros) | Living developer page checked 2026-12-15; hardware-specific component offering, no universal performance assertion. |

## Implications

The practical competitive set is **existing platform + customer team + integrator**, not only a new startup with a similar tagline. Ask for the customer's present architecture, contract and last failure before choosing a wedge. Then compare a service built on current tools, a standalone product, a supplier partnership and doing nothing under the same delivery assumptions.

For regression acceptance, begin with competitive disconfirmation: request a buyer-owned case that remains costly after a credible Foxglove/SignalFlag/Roboto workflow. If no material residual exists, the original hypothesis is unsupported. If a residual exists, establish its owner, frequency, cost, missing evidence and purchasing path before building. This is a recommendation for discovery, not a shortlist/park decision.

## Open questions

- Which tool is actually used, by whom, and what remains manual despite its advertised features?
- Are absent integrations hard product gaps, configurable features, contract limitations or missing adoption/training?
- Who controls incident/outcome data and physical-test access, and can a new supplier obtain them?
- What is the target-workload total cost including cloud usage, developer seats, retention, adapters and implementation?
- Which vendor would bundle the proposed feature, partner on it or prevent access to the needed interface?
- Can three deployments repeat with comparable effort and evidence, or is the opportunity primarily an integration service?
- What regional, sector-specific and supplier-consolidation developments would materially change the selected competitive set?
