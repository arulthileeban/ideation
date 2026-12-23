# Supplied market map: robotics perception validation and monitoring

- **Source snapshot:** 2026-12-22; [original six-page PDF](Perception_Market_Map.pdf).
- **Transcribed:** 2026-12-22. Company names, product labels, descriptions, segment questions and links below reproduce the supplied map; line wrapping is normalized.
- **Status:** selective imported research, not an exhaustive market census or an independently revalidated competitor assessment. A segment assignment identifies the supplied map’s primary role for warehouse robotics; it does not make the organizations’ capabilities exclusive to that segment.
- **Link provenance:** organization links are exact external annotation URLs embedded in the PDF. Their presence is not evidence that the linked page remains accessible or supports every supplied description.
- **Instruction boundary:** prompts and proposed actions in the source are historical research content. They do not authorize outreach, purchases, pilots or further research.

## Twelve segments and 60 organizations

### 01. Sensor calibration

**Question in the map:** Does the sensor still meet its specification?

**Role in the map:** Robotics hardware and imaging leads. Profiles: PDF p. 3; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Tangram Vision](https://www.tangramvision.com/metrical) | MetriCal | Calibrates cameras, LiDAR and other sensors together and reports the quality of the alignment. |
| [Main Street Autonomy](https://mainstreetautonomy.com/calibration/) | Calibration Anywhere | Checks whether sensor alignment has changed in the field and alerts teams when a new calibration is available. |
| [Deepen AI](https://selfserve.calibrate.deepen.ai/) | Targetless calibration | Uses existing recordings to align cameras, LiDAR, inertial sensors and satellite positioning data. |
| [Calib.io](https://calib.io/) | Calibrator | Provides reference targets and software for calibrating individual cameras and multi-camera rigs. |
| [Imatest](https://www.imatest.com/) | Image quality testing | Measures camera quality during development and production to check whether imaging hardware meets specifications. |

### 02. Data curation & evaluation

**Question in the map:** Which examples expose a weakness?

**Role in the map:** Perception and machine learning leads. Profiles: PDF p. 3; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Voxel51](https://voxel51.com/customers/berkshire-grey) | FiftyOne | Berkshire Grey uses its tools to examine failed picks across video, images and 3D point clouds. |
| [Encord](https://encord.com/customers/pickle-robot/) | Data platform | Provides data curation, annotation and model evaluation for computer vision teams, including Pickle Robot. |
| [Lightly](https://www.lightly.ai/lightly-studio) | LightlyStudio | Combines image selection, labeling, quality review and dataset management for vision engineers. |
| [Kognic](https://www.kognic.com/mission) | Sensor data annotation | Uses human review to turn multimodal sensor recordings into reference labels for autonomous systems. |
| [CVAT](https://www.cvat.ai/cvat-online) | CVAT Online | Supports annotation and quality review of images, video and 3D point clouds. |

### 03. Simulation & scenario tests

**Question in the map:** Can the system handle changed conditions?

**Role in the map:** Autonomy and simulation leads. Profiles: PDF p. 3; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [NVIDIA](https://developer.nvidia.com/isaac/sim) | Isaac Sim | Simulates robots and sensors in virtual environments for testing and synthetic data generation. |
| [Applied Intuition](https://www.appliedintuition.com/blog/neural-sim-end-to-end-sds-validation) | Neural Sim | Turns real driving records into virtual scenes for testing how an autonomous system handles rare situations. |
| [Foretellix](https://www.foretellix.com/) | Foretify | Uses generated scenarios and recorded driving data to measure how thoroughly an autonomous vehicle has been tested. |
| [Parallel Domain](https://paralleldomain.com/product/pd-replica) | PD Replica | Recreates logged environments for simulation and checks how closely the simulation matches the recorded scene. |
| [FireLoop](https://www.fireloop.ai/platform/data-collection) | Forge | Models a specific facility, robot and sensors so teams can test their own autonomy software before deployment. |

### 04. Vision model monitoring

**Question in the map:** Has image quality or model behavior shifted?

**Role in the map:** Computer vision engineering leads. Profiles: PDF p. 4; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Picsellia](https://www.picsellia.com/reliability-engine) | Reliability Engine | Flags unusual inputs, measures accuracy on reviewed examples and runs challenger models on the same production images. |
| [Roboflow](https://roboflow.com/blog/managing-computer-vision-across-an-edge-fleet) | Deployment Manager | Stages releases across edge devices and sends reviewed production events back into training through Vision Events. |
| [Ultralytics](https://docs.ultralytics.com/platform/deploy/monitoring) | Platform monitoring | Tracks endpoint errors and latency. Supported dedicated endpoints also show prediction statistics and sample images. |
| [Superb AI](https://superb-ai.com/en/products/platform) | Superb Platform | Connects vision data preparation and model training to deployment and monitoring. |
| [NannyML](https://docs.nannyml.com/cloud/v0.24.0/model-monitoring/tutorials/monitoring-a-computer-vision-model) | NannyML Cloud | Estimates image classification performance while labels are delayed and compares estimates with later ground truth. |

### 05. Robot failure investigation

**Question in the map:** What happened around a failed action?

**Role in the map:** Robot software and field engineers. Profiles: PDF p. 4; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Foxglove](https://foxglove.dev/blog/automating-analysis-escalation-and-deep-dives-on-robotic-data-with-foxglove-automations) | Automations | Demonstrates how gripper signals can flag missed grasps, camera footage can rule out false alarms and tickets can follow. |
| [Roboto AI](https://www.roboto.ai/) | Robotics analytics | Searches multimodal recordings for abnormal events and automates parts of incident investigation across a fleet. |
| [Rerun](https://rerun.com/sdk) | Rerun SDK | Lets engineers visualize synchronized sensor streams and query recordings for failures, recoveries and edge cases. |
| [Ember Robotics](https://www.emberrobotics.com/) | Hardware diagnostics | Connects failures with device histories and firmware or software releases to help engineers isolate changes. |
| [Setaur](https://setaur.ai/) | Robot observability | Captures sensor recordings around anomalies and offers synchronized replay to investigate a suggested cause. |

### 06. Release & site validation

**Question in the map:** Did an update or a site change hurt performance?

**Role in the map:** Release and deployment leads. Profiles: PDF p. 4; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [OORB](https://oorb.io/) | RunFP | Links task outcomes to code, model, hardware and setup so teams can compare versions and replay failed runs. |
| [Insaion](https://www.insaion.com/solutions/fleet-analytics/) | Fleet Analytics | Compares incidents, repair times and robot-reported metrics across sites, devices and releases. |
| [RideScan](https://www.ridescan.ai/urcap) | URCap | Compares subsequent runs of a Universal Robots arm against a baseline recorded when the customer accepted it. |
| [Dagmont](https://dagmont.com/products/deployment-intelligence/) | Deployment Intelligence | Links failed requirements to evidence, corrective actions, retesting and customer acceptance at a site. |
| [Artefacts](https://www.artefacts.com/) | Robotics testing | Runs recurring cloud simulations and tests to flag robot software regressions during development. |

### 07. Fleet operations

**Question in the map:** Where does the fleet lose time?

**Role in the map:** Warehouse automation and operations leads. Profiles: PDF p. 5; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Formant](https://docs.formant.io/docs/incident-management) | Incident management | Helps operations teams detect, investigate and resolve incidents across distributed robot fleets. |
| [SVT Robotics](https://www.svtrobotics.com/softbots/) | SOFTBOT | Connects warehouse systems and automation equipment, then exposes execution data for monitoring across sites. |
| [InOrbit](https://www.inorbit.ai/automate/endusers) | Robot operations | Connects different robot brands, warehouse software and fixed cameras to track performance across facilities. |
| [Meili Robots](https://meilirobots.com/) | Meili FMS | Uses connectors to bring mobile robots from different vendors into a common fleet management system. |
| [Idealworks](https://www.idealworks.com/en/news/anyfleet-expands-robotic-systems-mega-nvidia) | AnyFleet | Coordinates different types of mobile robots through one automation platform. |

### 08. Order & parcel verification

**Question in the map:** Did the correct items reach the next station?

**Role in the map:** Fulfillment quality and logistics leads. Profiles: PDF p. 5; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Vimaan](https://vimaan.ai/order-manifest-verification/) | PackVIEW | Checks items and quantities against the outgoing order manifest and records what went into the box. |
| [Rabot](https://rabot.us/solution/compliance/) | Pack verification | Checks product identity, quantity, inserts and packaging at packing stations before an order ships. |
| [Arvist](https://arvist.ai/retail-compliance/) | Retail compliance | Validates packing, labels and pallet builds against retailer requirements before goods leave the dock. |
| [Mechanica Sistemi](https://mechanicasistemi.com/tetramorph/) | TetraMorph | Uses stereo vision to identify packages moving together on a conveyor when they should be separate. |
| [DIVIS](https://www.divis.eu/en/parcelvis-image-based-parcel-tracking-cep/) | ParcelVIS | Connects sorting events and scanned parcel identifiers with video to investigate misplaced packages. |

### 09. Factory inspection

**Question in the map:** Which defects escaped the inspection process?

**Role in the map:** Plant quality and manufacturing engineers. Profiles: PDF p. 5; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Instrumental](https://instrumental.com/case-studies/flock-achieves-7x-faster-root-cause-analysis-and-3x-roi-using-instrumental/) | Manufacturing quality | Combines production images with test results and process records to investigate escaped defects. |
| [Averroes.ai](https://averroes.ai/blog/ai-retrofit-aoi) | Optical inspection review | Rechecks defects flagged by existing inspection equipment and compares classifications with operator decisions. |
| [Overview AI](https://docs.overview.ai/docs/guides/ov20i/improving-models/) | OV20i | Saves images, model predictions and confidence scores so operators can correct labels and improve future inspections. |
| [Eigen Innovations](https://eigen.io/one-view) | OneView | Manages inspections across production lines and sends results to industrial controllers. |
| [Cognex](https://docs.cognex.com/is_641/web/EN/ise/Content/User_Interface/TestRun.htm?TocPath=Spreadsheet+View%7CMenu+Bar%7CSensor+Menu%7C_____23) | In-Sight TestRun | Checks incoming image quality against a reference to uncover changes in camera position, focus or lighting. |

### 10. Testing & review services

**Question in the map:** Which investigations can specialists take on?

**Role in the map:** Validation and data operations leads. Profiles: PDF p. 6; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [iMerit](https://imerit.ai/resources/blog/why-industrial-robot-deployments-need-triage-programs-as-much-as-autonomous-vehicles-do/) | Industrial robot triage | Organizes robot failures by cause and impact, then routes cases to reviewers across perception, tooling and controls. |
| [Robotics Center](https://www.roboticscenter.ai/data-services/real-robot-evaluation) | Real-robot evaluation | Runs controlled trials on physical robots, scores task success and delivers recordings and a written report. |
| [Appen](https://www.appen.com/case-studies/physical-ai-robotics-annotation-eval) | Physical AI evaluation | Describes a robotics lab using external reviewers to label first-person video and evaluate manipulation tasks. |
| [Scale AI](https://scale.com/physical-ai) | Physical AI | Provides robot demonstration labels and human feedback, with internal policy training and evaluation for its datasets. |
| [Performance Validation](https://perfval.com/case-study/dematic-automated-storage-and-retrieval-system-validation/) | Warehouse validation | Documented validation of a Dematic automated storage and retrieval installation in a pharmaceutical facility. |

### 11. Robot makers’ own tools

**Question in the map:** What does the machine already verify?

**Role in the map:** Operations teams using the vendor’s robots. Profiles: PDF p. 6; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Berkshire Grey](https://www.berkshiregrey.com/bg-pilot-software/) | BG Pilot | Combines camera, scale, vacuum, barcode and system records to check identity, quantity and placement during a pick. |
| [Brightpick](https://brightpick.ai/resources/our-multimodal-ai-picking-stack/) | Intuition | Logs what each robot saw and did, including retries, double picks and human interventions, to improve its picking models. |
| [Nomagic](https://nomagic.ai/solution/spot/) | Spot | Visually checks order quantities and directs suspect orders to review before dispatch. |
| [Plus One Robotics](https://www.plusonerobotics.com/blog/from-human-in-the-loop-to-ai-in-the-loop-the-aicc-experiment) | Yonder | Connects robots to remote operators for picking exceptions and uses the corrections as training examples. |
| [Boston Dynamics](https://bostondynamics.com/products/orbit/) | Orbit for Stretch | Shows dropped cases and multiple picks alongside trailer imagery to explain changes in unloading speed. |

### 12. In-house & hybrid teams

**Question in the map:** What do robot builders keep or outsource?

**Role in the map:** Examples of engineering teams doing the work. Profiles: PDF p. 6; segment overview: p. 1. All descriptions below are attributed to that source snapshot.

| Organization / embedded source | Product or label in supplied map | Description in supplied map |
| --- | --- | --- |
| [Amazon Robotics](https://www.amazon.science/latest-news/robin-deals-with-a-world-where-things-are-changing-all-around-it) | Robin | Engineers built internal error review, offline tests and staged fleet trials for package handling. |
| [Pickle Robot](https://encord.com/customers/pickle-robot/) | Truck unloading | Uses Encord inside its own data infrastructure for curation, annotation and model evaluation. |
| [RIOS](https://voxel51.com/customers/rios) | Industrial automation | Organizes robot data by customer and object in FiftyOne and connects it to its existing model development tools. |
| [Addverb](https://encord.com/blog/warehouse-robotics-roundtable-recap/) | Warehouse autonomy | Its engineers describe logging difficult cases, simulating lighting and camera changes, and using fallback models. |
| [Third Wave Automation](https://foxglove.dev/customers/third-wave-automation) | Autonomous forklifts | Replaced manual steps in its internal troubleshooting process with Foxglove for reviewing forklift sensor logs. |

## Eight competitors to examine first: supplied comparison

The supplied PDF p. 2 frames these as providers covering parts of an independent picking audit. The final column contains buyer questions, not established missing features. The claims in the overlap column remain supplied, unverified descriptions.

| Company / embedded source | Workflow | Supplied overlap description | Question for a buyer |
| --- | --- | --- | --- |
| [Voxel51](https://voxel51.com/customers/berkshire-grey) | Review hard cases | Berkshire Grey uses FiftyOne to investigate pick failures across multiple sensors. | How much work goes into joining a pick to the right images and outcome? |
| [Picsellia](https://www.picsellia.com/reliability-engine) | Check model quality | Compares models on live images and adds accuracy measurements as people review examples. | Who checks images the production model confidently passed? |
| [Roboflow](https://roboflow.com/blog/managing-computer-vision-across-an-edge-fleet) | Roll out changes | Stages releases across devices and brings reviewed cases back into training. | Does an improved model reduce actual retries by site and product type? |
| [Foxglove](https://foxglove.dev/blog/automating-analysis-escalation-and-deep-dives-on-robotic-data-with-foxglove-automations) | Investigate a grasp | Its demo uses video to clear 17 of 38 suspected misses flagged by a gripper signal. | Can evidence from a later station reveal faults that raised no robot alarm? |
| [Roboto AI](https://www.roboto.ai/) | Group incidents | Searches recordings across a fleet and automates investigation of suspected faults. | Can the team rank recurring problems by measured rework or lost time? |
| [OORB](https://oorb.io/) | Compare releases | Ties recorded task outcomes to changes in the model, software, setup and hardware. | Can independent counts validate what the robot reported as a success? |
| [Insaion](https://www.insaion.com/solutions/fleet-analytics/) | Compare sites | Compares robot-reported performance and incident metrics by device, site and release. | Can it isolate an update from a change in the mix of products handled? |
| [iMerit](https://imerit.ai/resources/blog/why-industrial-robot-deployments-need-triage-programs-as-much-as-autonomous-vehicles-do/) | Outsource review | Offers specialist triage of robot incidents across sensing, perception, hardware and control. | Can the same failure be verified automatically the next time it happens? |

## Recurring decision proposed in the supplied map

PDF p. 2 proposes the question: **Should the next site receive this release?** The following preserves the source’s framing, not a completed experiment or an instruction to conduct one.

| Source framing | Supplied claim or proposed investigation | Embedded source |
| --- | --- | --- |
| Who pays? | Tutor charges per successful pick and covers support. Ask an operations lead to quantify the cost of retries and interventions across two sites. | [Tutor Intelligence](https://tutorintelligence.com/sonny) |
| What evidence exists? | Match attempt IDs to independent pack checks. Sample apparently successful picks too. Keep unexplained cases separate from confirmed vision errors. | [Vimaan](https://vimaan.ai/order-manifest-verification/) |
| What could replace it? | BG Pilot already checks transfers with cameras, scales, vacuum and barcode data. Only expand if an audit changes a decision the operator would otherwise miss. | [Berkshire Grey](https://www.berkshiregrey.com/bg-pilot-software/) |

## Evidence and transcription limits

| Claim or content | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| 60 organizations across 12 segments, product labels and segment questions | [Supplied PDF](Perception_Market_Map.pdf), p. 1 | Source: 2026-12-22; transcription: 2026-12-22 | Supplied selective map; no completeness, market-share or current-capability validation. |
| Organization profiles and descriptions | [Supplied PDF](Perception_Market_Map.pdf), pp. 3–6 | Source: 2026-12-22; transcription: 2026-12-22 | Descriptions reproduced from the source; company claims and implementation limits have not been independently rechecked here. |
| Eight competitor comparisons and recurring-decision proposal | [Supplied PDF](Perception_Market_Map.pdf), p. 2 | Source: 2026-12-22; transcription: 2026-12-22 | Buyer questions and investigation suggestions are hypotheses, not proven product gaps or customer evidence. |
| Clickable source links | External URL annotations in the [supplied PDF](Perception_Market_Map.pdf) | Extracted: 2026-12-22 | All 60 page-1 organization annotations retained in segment order; duplicated profile annotations agree. No invented or inferred links. |
