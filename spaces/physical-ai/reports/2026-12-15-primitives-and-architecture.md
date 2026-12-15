# Physical AI — primitives and architecture

- **Space:** physical-ai
- **Date:** 2026-12-15
- **Type:** technical deep dive
- **Status:** draft; desk research, no implementation or customer validation
- **Scope:** Robot manipulation, mobility, inspection and their development/operating stack. Adjacent sectors and their limits appear in the [competitive landscape](2026-12-15-competitive-landscape.md). Founder resources and access remain unknown.

## Summary

- **A physical AI system is a closed physical feedback loop plus a lifecycle for changing it.** A capable policy does not replace embodiment, calibrated state, control, recovery, deployment or task acceptance. This decomposition is our engineering synthesis.
- This report evaluates **16 primitives**, their interfaces, failure metrics, ownership and build/buy choices. Primitive IDs P01–P16 are stable references, not maturity scores or proposed companies.
- Classical planning and control coexist with learned policies. MoveIt exposes constrained trajectory planning; ROS control manages controller/hardware lifecycle; generalist-model offerings expose different reasoning/action and access boundaries. [E01, E05, E07–E09]
- **Incident-to-regression infrastructure already exists.** Foxglove documents grasp-outcome regression datasets; SignalFlag offers test orchestration and field-to-simulation scenarios; Roboto automates analysis. A generic acceptance layer is therefore an occupied category. [E14–E15, E23]
- The useful discovery question is whether a buyer has an expensive residual task after those tools are used. Delivery cost, acceptance ownership and data access matter as much as model choice. No unmet workflow or commercial advantage is established here.

## Question

What are the reusable technical building blocks of physical AI, what must be integrated to deliver an outcome, and which interfaces might support a defensible startup? The earlier [domain assessment](2026-12-15-domain-evaluation.md) identified broad constraints; it did not evaluate every layer. This report adds that decomposition and should be read with the [competitor comparison](2026-12-15-competitive-landscape.md).

## Findings

### 1. Architecture: four loops, four kinds of state

The diagram is a reference design, not a claim that every product implements it. The fast control loop, task/recovery loop, human operations loop and learning/release loop need different timing and authority. Do not route a hard execution deadline through a cloud assistant merely because it has a convenient API.

```mermaid
flowchart LR
    S[Sensors and calibration] --> X[Observed and estimated state]
    X --> P[Task and motion policy]
    P --> G[Execution limits and controller]
    G --> A[Actuators and tool]
    A --> W[Physical work]
    W --> S
    W --> V[Independent outcome check]
    V --> R[Recovery or human intervention]
    R --> P
    X --> L[Time aligned incident record]
    P --> L
    G --> L
    V --> L
    L --> D[Curated data and acceptance cases]
    D --> T[Train or adapt]
    T --> E[Replay and closed loop evaluation]
    E --> H[Site physical acceptance]
    H --> C[Staged release and rollback]
    C --> P
```

Our recommended state contract distinguishes **observed** measurements with timestamps, **inferred** pose/intent with uncertainty, **commanded** action with version and authority, and **verified** task outcome. A command acknowledgement is evidence of software receipt; it is not proof that a part arrived correctly. Store the mapping between these states rather than collapsing them into one “success” flag.

Every boundary should identify an owner, units/coordinate frame, freshness rule, version, timeout, retry/recovery behavior and evidence of completion. These are proposed engineering requirements. Existing reference points include ROS coordinate-transform packages, QoS contracts and hardware/controller lifecycle management. [E01–E04]

### 2. Primitive inventory

**How to read the table:** Functions and suggested metrics are our analysis. Named implementations are factual examples supported by the Evidence register. “Available component” means something can be adopted; it does not mean our team can deliver an accepted installation. Metrics require task-specific thresholds and operating conditions.

| ID / primitive | Input → output / interface | Readiness question and failure metric | Owner, dependency and build/buy choice |
| --- | --- | --- | --- |
| **P01 — Embodiment and end effector** | Payload, reach, contact geometry, power → physically achievable actions; robot/drive/tool interfaces | Does the tool survive the actual object mix and duty cycle? Measure dropped/damaged items, thermal limits, wear, runtime and replacement downtime. | OEM/integrator owns hardware selection and servicing. Buy an appropriate mechanism first; novel dexterity needs a justified task advantage. UR exposes an execution platform; model code alone supplies no gripper. [E24] |
| **P02 — Sensing, calibration and synchronization** | Cameras, depth, encoders, force/tactile/IMU readings → timestamped observations in known frames | Is the scene and contact state observable? Track missing frames, skew, calibration drift and invalid transforms under motion. | Sensor/robot engineers own physical calibration and timebase. Reuse drivers and transform tooling; record calibration IDs, not only images. ROS geometry packages provide transform infrastructure. [E02] |
| **P03 — Middleware and robot description** | Typed messages, frames, robot geometry and process graph → exchanged state/actions | Are deadlines, discovery, queueing and QoS compatible across the deployed stack? Measure age at consumption, loss, reconnect behavior and bandwidth. | Platform team owns version compatibility. ROS 2/DDS and rmw_zenoh are options, not interchangeable performance promises. Validate the chosen transport on the target network. [E03–E04] |
| **P04 — State estimation and world representation** | Aligned sensor observations → object poses, maps, robot state and uncertainty | Can state recover after occlusion, moved fixtures or localization loss? Measure drift, relocalization time and uncertainty calibration by scene. | Perception team owns frame consistency and scene assumptions. Build task-specific representations on available perception infrastructure; do not mistake generated visual plausibility for measured geometry. [E02, E07] |
| **P05 — Task planning and recovery** | Goal, constraints, skills and live state → ordered actions, branches and escalation | What happens when an item is missing or a grasp fails? Measure completed tasks, recovery success, loop/deadlock rate and human minutes. | Application owner defines acceptable outcomes and fallback. Use explicit state machines/behavior trees where inspectable; learned high-level reasoning can propose choices. Nav2 and Intrinsic expose structured execution approaches. [E06, E17] |
| **P06 — Motion and contact control** | Target pose/action chunk and robot state → constrained trajectory and motor commands | Does execution respect actual dynamics/contact? Track tracking error, overshoot, collision events, deadline misses and force excursions. | Controller/OEM owns low-level execution; integrator owns task configuration. MoveIt supplies planning interfaces; ros2_control supplies controller management. Neither removes physical acceptance work. [E01, E05] |
| **P07 — Learned policy/model adaptation** | Images, language, state/history and demonstrations → actions or action distributions | What transfers across objects, scenes and embodiments? Track task-specific success with confidence intervals, speed and intervention; separate zero-shot, fine-tuned and assisted results. | ML team owns data/model/version contract. Buy hosted adaptation or adapt released assets; Google, PI and NVIDIA have different access/licensing boundaries. [E07–E09] |
| **P08 — Edge inference and runtime** | Model plus compute/power/network budget → timed action proposals | Can the actual device sustain tail latency without thermal throttling or a connection? Track observation-to-command age, jitter, memory, power and reconnect behavior. | Platform/OEM owns hardware/runtime envelope. Benchmark deployment artifacts, not training throughput. PI's hosted gateway and GR00T's local deployment artifacts represent different dependencies. [E08–E09] |
| **P09 — Demonstration, teleoperation and intervention capture** | Human actions, robot state and context → aligned episodes and intervention records | Are demonstrations relevant and recoveries labeled? Measure usable episodes per paid collector hour, synchronization failures and coverage of rare cases. | Operator + data owner agree capture/consent and task taxonomy. LeRobot supplies capture/training workflows; fleet systems supply interventions. Human-video volume is not equivalent to robot action coverage. [E10, E18–E19] |
| **P10 — Dataset semantics, lineage and rights** | Recordings, labels, robot/configuration IDs and terms → versioned training/test manifests | Can a release be reproduced and leakage excluded? Measure missing outcomes, duplicates, train/test overlap, provenance completeness and exportability. | Dataset owner controls access/retention; ML team records derivations. Reuse formats/catalogs but inspect each asset's terms. A repository's license does not resolve every contributed dataset's rights. [E13–E14] |
| **P11 — Simulation and synthetic data** | Geometry, dynamics, sensors, task scenarios and randomization → controlled rollouts | Which modeled errors predict field failures? Test contact/friction/sensor sensitivity and compare simulated/physical results, including failures. | Simulation team owns fidelity and compute budget. MuJoCo, Gazebo and Isaac provide different building blocks; asset/tool redistribution terms differ. A digital twin needs calibration and maintenance. [E11–E12, E21] |
| **P12 — Evaluation and release acceptance** | Frozen cases, candidate/baseline versions and scoring rules → comparative evidence and release decision | Does evaluation include known failures and realistic recovery? Measure false passes, false blocks, coverage and physical-test agreement, not only a scalar benchmark. | Release owner accepts residual risk; tooling runs evidence workflows. Foxglove, SignalFlag and Roboto already address parts of this loop. Compare against them before proposing a new product. [E14–E15, E23] |
| **P13 — Safety boundary and site commissioning** | Application, workspace, operator roles and equipment configuration → allowed operation and signed acceptance | What can change without reacceptance? Exercise stop/restart, loss of sensing/network, human entry and recovery under a task-specific plan. | Responsible integrator/site owns deployment acceptance. Intrinsic explicitly separates development parameters from the robot's configured safety system. No compliance determination is made here. [E17] |
| **P14 — Fleet/task/intervention orchestration** | Jobs, robot capabilities, shared space and availability → dispatch, escalation and mission history | Does local robot success improve site throughput? Track queueing, blocked missions, help response, human concurrency and backlog. | Operations owner controls jobs; OEM/API partners expose capabilities. InOrbit, Formant and Open-RMF already offer relevant functions; multi-vendor adapters still require validation. [E18–E20] |
| **P15 — Deployment, updates and rollback** | Versioned code/models/configuration and acceptance evidence → staged deployment and recovery | Can failures be isolated and the prior valid bundle restored? Measure failed updates, rollback time, drift and incompatible mixed versions. | Platform + release owner controls rollout. Viam supplies versioned remote operation and restore; our proposed requirement adds site-specific acceptance links, not a presumed missing platform feature. [E16] |
| **P16 — Service, repair and retirement** | Wear, incidents, parts/configuration history and customer contract → maintained or retired asset | Can repaired/replaced hardware resume with valid calibration and data rights? Track service hours, spares, availability, recovery and export/delete completion. | OEM/integrator/operator share obligations; contracts must identify who pays. BMW's production pilot exposed facility/network/safety integration needs. Treat these as lifecycle work, not just inference cost. [E25] |

### 3. Present readiness and hardware tradeoffs

These are **evidence-limited judgments**, rather than a universal technology-readiness scale. Confidence refers to the inspected evidence for the component/workflow category; target-task performance remains untested.

| Primitive group | Present assessment / evidence strength | Commercial implication |
| --- | --- | --- |
| P02–P03, P05–P06: transforms, middleware, planning and control infrastructure | **Available and reusable; medium confidence.** Public implementations and documented interfaces exist. [E01–E06] Their existence establishes neither our integration competence nor deadline/safety performance on a particular machine. | Adopt suitable components. Compete only on a demonstrably expensive remaining integration or task requirement. |
| P04, P07–P08: perception, learned policies and inference | **Available with task/embodiment/access constraints; medium confidence on availability, low on our task.** Public/partner products and beta access differ. [E07–E10] | Benchmark target inputs, outputs, adaptation and runtime before choosing a supplier. Generality and economical autonomy are unproven for our application. |
| P09–P12: capture, datasets, simulation and evaluation | **Substantial offered tooling; medium confidence on scope, low on field-predictive fidelity.** Existing products cover major parts of the learning loop. [E10–E15, E23] | A generic data-to-regression product faces direct competition. Task coverage, labels and correlation with physical outcomes require customer evidence. |
| P13–P15: acceptance, operations and rollout | **Offered platforms plus site-specific responsibility; medium confidence.** Products expose orchestration/deployment functions; the application and release owner retain acceptance work. [E16–E20] | Investigate the residual ownership/process problem after using existing tools; do not assume that contractual responsibility is a software feature gap. |
| P01, P16: embodiment and service | **Procurable task hardware, service-intensive integration; medium confidence.** Concrete component products and operating-pilot accounts exist; economics vary by task and supplier. [E24–E29] | Budget spares, calibration, installation and field labor. Building new hardware requires a separate capital/access case. |

For P01/P02, the first question is which physical variable the task needs to control or observe. The following engineering tradeoffs are proposed selection criteria. Manufacturer pages establish the component examples, not that one category wins the buyer's task.

| Physical choice / example | Decision and failure experiment |
| --- | --- |
| Adaptive/parallel gripper — Robotiq offers configurable fingers and gripper variants. [E26] | Test the actual shape, payload and surface mix, inaccessible grasp points, damage, finger wear and changeover. More articulation is useful only if extra capability exceeds calibration/control/service cost. |
| Vacuum gripping — Schmalz supplies cups, generators, valves and monitoring. [E27] | Test seal loss, porous/irregular surfaces, contamination and supply interruptions. Include air/power and maintenance; verify grasp outcome independently of the command. |
| Stereo/depth and motion sensing — Stereolabs' ZED family provides spatial-perception hardware/SDK options. [E28] | Test occlusion, low texture, reflective objects, lighting, motion and timestamp/calibration error against task tolerances. An object may be visible but its contact state still unobserved. |
| Contact/tactile sensing — GelSight Mini is offered for robotics touch sensing. [E29] | Test whether contact information resolves the actual failure, its delay and repeatability, mounting/skin wear, and integration effort. Do not assume tactile sensing replaces vision or supplies a whole-hand control policy. |

### 4. VLA, world model and planner are different roles

For this analysis, a **VLA** maps multimodal observations and instructions to actions; a **world model** predicts future observations or latent state under possible actions; and a **planner/controller** chooses or executes behavior under constraints. These are functional distinctions, not mutually exclusive brands. A system can use a high-level language model, a learned action policy and a conventional low-level controller together. Google's reasoning/action separation and the GR00T action architecture illustrate this composition; LeRobot's release includes multiple policy/model approaches. [E07, E09–E10]

The procurement question is the contract at each boundary: observations consumed, action units/rate, memory, supported embodiments, adaptation inputs, licensing and failure behavior. A vendor's impressive aggregate success number cannot establish performance on our SKU distribution. Demand per-task outcomes, numbers of trials, exclusions, assistance, changed scenes and reset policy before comparing models.

The word “world” also covers different products. The final coverage review added concrete perception and world-generation alternatives so these roles are evaluated rather than only defined:

| Role / affected primitives | Inspected example | What it establishes / what must still be tested |
| --- | --- | --- |
| Measured scene/state, P02–P04 | Isaac ROS includes localization, mapping and FoundationPose pose-estimation packages. [E30] | Available perception components, not guaranteed accuracy, calibration or latency on the target scene. |
| Generated or reconstructed spatial environment, P04/P11 | World Labs' current Atlas product exposes scene reconstruction/generation and developer APIs; its January World API announcement described Marble-based environments. [E32] | A scene-generation/import alternative. Geometry, materials, collisions and scale need task-specific checking; historical API access is not proof every current endpoint or feature is available under the same terms. |
| Learned future prediction/action-conditioned simulation, P07/P11 | NVIDIA's current Cosmos repository describes world-generation/reasoning models and action-conditioned examples. [E31] | A learned-model alternative to investigate. Visual plausibility alone cannot establish correct forces, contact, causal response or sim-to-real validity. Inspect the exact asset/version license separately. |
| Explicit dynamics simulation, P06/P11 | MuJoCo, Gazebo and Isaac Sim provide the previously mapped simulation approaches. [E11–E12, E21] | Controlled tests are possible, but task geometry/dynamics and observed field agreement still need validation. A rendered or predicted rollout is not physical ground truth. |

These roles can be combined: reconstruct a scene, define dynamics, generate variations and test a policy. Our engineering judgment is to validate each interface rather than infer that one family replaces all others.

**Recommended build/buy posture:** Adopt transport, formats, simulation and mature hardware where suitable. Own the task's outcome definition, representative cases, deployment constraints and customer integration. Reconsider owning a model only after task-specific data or deployment access produces a measured advantage. This is an initial resource-allocation hypothesis; founder capability remains unknown.

### 5. Incident-to-regression example, including its limits

**Illustrative picking-cell workflow:** An empty gripper is reported as a successful pick. The response should first determine whether the failure was sensing, state interpretation, planning, execution, tool wear or outcome verification. This example closely overlaps Foxglove's published guide, rather than proving unexplored demand. [E14]

1. Preserve the incident window: sensor streams, acquisition timestamps, transforms/calibration, controller state, action commands, policy and firmware versions, human interventions and downstream outcome.
2. Label what was independently observed, what was inferred and which ground-truth evidence supports the result. Include successful cases as well as failures to detect a trivial “always reject” fix.
3. Freeze the relevant recording/site splits and case version. Prevent an incident's adjacent frames leaking into training while the episode is called held out.
4. Compare baseline and candidate on the same tests. Replay can test classification or decision logic against recorded observations; it does not tell us how a new contact action would change the scene.
5. Use parameterized simulation to search relevant variations, then check promising changes on controlled physical trials. SignalFlag already markets a log-to-scenario workflow; the buyer must still judge whether the resulting scenarios model the relevant contact/scene. [E15]
6. Obtain the release owner's reviewed decision. Deploy to a defined cell cohort, monitor actual outcomes, and retain a rollback bundle linking code, model, configuration and calibration. Recalibrate/reaccept after a repair affecting the physical geometry.

The minimum artifact is a reproducible decision record, not an AI-generated failure summary. Our product hypothesis would have to reduce effort or improve coverage beyond an existing stack while preserving inspectable evidence.

### 6. Lifecycle, data control and economics

A useful lifecycle is **factory calibration → site commissioning → accepted operation → staged change → monitoring/rollback → repair/recalibration → retirement/export**. This is our proposed completeness checklist. Confirm who can authorize each transition and who retains recordings when the OEM, plant and software vendor are different entities.

| Dependency to contract or test | What to resolve before committing |
| --- | --- |
| API and connectivity | Local fallback, quotas, region, timeout, remote-control authority, log access and provider exit. A beta API is not an uptime guarantee. |
| Code versus model weights | Identify exact version and distinct terms. GR00T's current repository gives code Apache 2.0 and weights the NVIDIA Open Model License. [E09] |
| Simulation engine versus assets/runtime | Isaac Sim's framework terms do not automatically grant every Omniverse redistribution right. Imported CAD/materials and customer-site scans need their own permissions. [E21] |
| Training data and derived artifacts | Record consent/use scope, attribution, retention, deletion/export and whether model training by a provider is permitted. Open X-Embodiment's repository notice is not a substitute for inspecting selected contributions and provenance. [E13] |
| Customer operational data | Agree identifiers, access by tenant/site, incident redaction, ownership of annotations, export format and what remains usable after cancellation. Avoid claiming a proprietary data advantage before rights and coverage exist. |

**Illustrative cost model, not industry data:** For a cell scheduled 160 hours/month, 90% availability leaves 144 available hours. If 80% of those available hours perform productive work, productive time is 115.2 hours. This conditional definition avoids counting downtime twice. At $6,000 total monthly operating cost, cost is about $52 per productive hour before attributing quality or conforming output per hour. If interventions require 20 operator hours at an assumed $40/hour, another $800 is due unless already included. These assumptions are not a robot price or customer ROI estimate; they show why utilization and human support must appear in the denominator.

Measure completed conforming output, scrap, downtime, integration, maintenance, compute/storage, travel and human help. Do not compare a robot's headline hourly price with only an employee's wage. A software layer that saves review minutes but adds custom integration may have worse contribution economics. Customer records are needed to choose the relevant metric and avoid double-counting savings.

## Evidence

All sources checked **2026-12-15**. Dates describe the source, not a test conducted by us. Product documentation establishes offered functionality; reference code and vendor research do not establish site reliability. Engineering requirements, architecture, failure metrics and numerical scenarios above are our synthesis.

| ID / factual support | Source | Source date | Evidence and limitations |
| --- | --- | --- | --- |
| E01 — Controller lifecycle, hardware interfaces and update loop | [ros2_control Controller Manager](https://control.ros.org/master/doc/ros2_control/controller_manager/doc/userdoc.html) | Living Rolling documentation, Dec 2026 | Development documentation; pin a released version before implementation. |
| E02 — Coordinate-transform infrastructure | [ROS geometry2](https://github.com/ros2/geometry2) | Living repository | Source project; no calibration-accuracy claim. |
| E03 — QoS compatibility and transport policies | [ROS 2 QoS design](https://design.ros2.org/articles/qos.html) | Written 2015-10; updated 2019-05 | Historical design, used for concepts; current implementation must be checked separately. |
| E04 — Zenoh ROS middleware implementation | [rmw_zenoh](https://github.com/ros2/rmw_zenoh) | Living repository | Available implementation; no DDS-versus-Zenoh speed ranking established. |
| E05 — Constrained trajectory planning interfaces | [MoveIt motion planning](https://moveit.picknik.ai/main/doc/concepts/motion_planning.html) | Living Rolling documentation | Planning capabilities; not physical execution assurance. |
| E06 — Navigation stack and structured behavior execution | [Nav2](https://github.com/ros-navigation/navigation2) | Living repository | Project scope; no universal navigation performance claim. |
| E07 — Reasoning and action model roles/access | [Gemini Robotics 2](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/) | 2026-07-30 | Vendor architecture/research and access announcement. |
| E08 — Managed fine-tuning and hosted inference | [PI API beta](https://www.pi.website/blog/api-beta) | 2026-10-13 | Beta announcement; commercial terms and target-site reliability unverified. |
| E09 — Action model, deployment artifacts and separate code/weights terms | [NVIDIA Isaac-GR00T repository](https://github.com/NVIDIA/Isaac-GR00T) | Living N1.7 repository | Current README takes precedence over broad “open” shorthand; asset-specific terms need review. |
| E10 — Capture, data, training, inference and model workflows | [LeRobot 0.7 release](https://huggingface.co/blog/lerobot/lerobot-release-v070) | 2026-11-05 | Maintainer release; not field acceptance evidence. |
| E11 — Available dynamics simulator | [MuJoCo repository](https://github.com/google-deepmind/mujoco) | Living repository | Apache 2.0 project; simulator fidelity untested here. |
| E12 — Simulation worlds/sensors and ROS integration | [Gazebo documentation](https://gazebosim.org/docs/latest/getstarted/) | Living Jetty documentation | Framework functions, not guaranteed sim-to-real transfer. |
| E13 — Dataset access and repository licensing notice | [Open X-Embodiment](https://github.com/google-deepmind/open_x_embodiment) | 2023 project; living repository | Software/materials notice and constituent citations; no complete dataset-rights audit. |
| E14 — Outcome-labeled, versioned grasp regression tests | [Foxglove testing guide](https://docs.foxglove.dev/docs/data/datasets/testing) | Living documentation | Explicit workflow overlap; tests run in the user's own tools. |
| E15 — Hardware/simulation/replay orchestration and log-based scenario service | [SignalFlag product](https://signalflag.ai/product), [Scenario service](https://signalflag.ai/scenario-creation-service) | Living pages | ReSim URL redirects to SignalFlag; service currently specifies Isaac Sim; no independent accuracy validation. |
| E16 — Versioned remote deployment, restore and operations/data APIs | [Viam Operate](https://www.viam.com/platform/operate) | Living product page | Offered functionality; no universal safety/availability guarantee inferred from vendor marketing. |
| E17 — Workcell skills/behavior trees and safety responsibility boundary | [Intrinsic technical specifications](https://www.intrinsic.ai/legal/technical-specifications) | Effective 2026-07-08 | Primary contract-oriented description; no legal/compliance opinion. |
| E18 — Incidents, mission management and human intervention | [InOrbit operations](https://www.inorbit.ai/operations) | Living page | Vendor capabilities; savings unverified. |
| E19 — Fleet orchestration and synchronized intervention data | [Formant products](https://www.formant.ai/products) | Living page | Vendor description; no cross-vendor interoperability test. |
| E20 — Multi-fleet framework and adapters | [Open-RMF](https://github.com/open-rmf/rmf) | Living repository | Existing software, not turnkey support for every fleet. |
| E21 — Simulation framework and redistribution distinctions | [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim) | Living documentation | Framework versus Omniverse Kit terms distinguished; no complete dependency-license audit. |
| E23 — Containerized analysis and AI-assisted failure workflows | [Roboto Agents](https://www.roboto.ai/blog/agents-launch/) | 2026-07-21 | Vendor launch; not an independently measured productivity comparison. |
| E24 — Existing execution platform for AI applications | [Universal Robots physical AI](https://www.universal-robots.com/products/physical-ai/) | Living product page | OEM capability claims; application-level validation still needed. |
| E25 — Facility integration lessons from a production pilot | [BMW humanoid account](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html) | 2026-09-21; describes 2025 Spartanburg work | Named customer account; not a general humanoid economic benchmark. |
| E26 — Available adaptive gripper/finger options | [Robotiq adaptive grippers](https://robotiq.com/products/adaptive-grippers) | Living manufacturer page | Component specifications, no comparative task performance adopted. |
| E27 — Available vacuum-system components | [Schmalz vacuum components](https://www.schmalz.com/en-us/products/vacuum-technology-for-automation-301607/vacuum-components-301608) | Living manufacturer catalog | Establishes supplied categories; suitability/operating cost untested. |
| E28 — Spatial-perception hardware/SDK examples | [Stereolabs ZED 2 family](https://www.stereolabs.com/products/zed-2) | Living manufacturer page | Hardware/software offering; target scene performance not measured. |
| E29 — Available tactile sensing example | [GelSight Mini](https://www.gelsight.com/products/gelsightmini/) | Living manufacturer page | Product positioning, not a benchmark against vision/force sensors. |
| E30 — Concrete perception/localization/mapping packages | [NVIDIA Isaac ROS](https://developer.nvidia.com/isaac/ros) | Living developer page; checked 2026-12-15 | Vendor component descriptions; no benchmark adopted as target-system performance. |
| E31 — World-model platform and action-conditioned simulation examples | [NVIDIA Cosmos repository](https://github.com/NVIDIA/cosmos), [current repository license](https://github.com/NVIDIA/cosmos/blob/main/LICENSE) | Living repository; chronology lists 2026 releases; checked 2026-12-15 | Current offered assets/research examples; no independent contact-fidelity result or blanket license conclusion. |
| E32 — Spatial-world generation/reconstruction and API access | [World Labs Atlas](https://worldlabs.ai/atlas), [World API announcement](https://worldlabs.ai/blog/announcing-the-world-api) | Current page undated; API announcement 2026-01-21; checked 2026-12-15 | Current product plus historical access evidence; target runtime, pricing, rights and simulation fidelity unverified. |

## Implications

**Assessment:** Available primitives reduce the need to recreate basic infrastructure, but move differentiation toward task distribution, evidence quality, customer access and delivery. That is a hypothesis about value capture, not proof of an investable gap. The direct evaluation/tooling overlap is stronger than the earlier domain report established.

Start a discovery session by reconstructing an actual failure across P01–P16. Ask which step consumes money, who owns it and why the existing supplier/toolchain cannot resolve it. If the answer is simply missing setup or use of an available product, a service or integration may be the right business; recurring software is not established.

## Open questions

- Which primitives are already covered by the buyer's current contract, including support and acceptance services?
- Can we obtain timestamped logs, ground truth, frozen evaluation cases and physical-test access with the necessary rights?
- Is the pain poor evidence, unclear acceptance authority, missing tooling, difficult tooling setup, or an unreliable physical task itself?
- What percentage of deployment/service work repeats across three customers without custom engineering?
- Which cost denominator matters to the buyer: conforming units, task-hours, completed routes or release engineering hours?
- Autonomous vehicles, drones, agriculture, heavy equipment and medical systems need sector-specific follow-up; this architecture map does not validate their procurement, operating envelope or economics.
