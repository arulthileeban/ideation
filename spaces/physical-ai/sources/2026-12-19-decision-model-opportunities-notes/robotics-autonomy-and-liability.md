# Small on-board decision models as a judgement layer for robots, drones and autonomous machines, plus liability and regulation (as of 2026-12-19)

Researcher notes. Scope: where a calibrated, typed verdict computed on board (choice / yes-no probability / rubric score, Kev- or d1-style) adds value next to VLAs, planners, classical estimators and safety PLCs, and where law and standards limit automated physical-world decisions. Kev facts come from our earlier deep dive (`spaces/physical-ai/reports/2026-12-19-kev-edge-decision-models.md`) and were not re-verified here. Law-firm, vendor and broker sources are flagged. "Estimate" and "opinion" labels are mine.

## 1. Robot "judgement" jobs above control: current practice and pain

### Takeaway
Seconds-scale judgement jobs exist across the stack: task-success checks, ask-for-help decisions, go/no-go checks, upload triage, privacy gating and social cues. Today they are handled by hand-tuned rules, large cloud VLMs (Gemini Robotics-ER, the 27B RoboJev) or humans. Published evidence shows two problems: VLM judges are unreliable and biased toward calling a task a success, and the good ones are too big for a robot's companion computer. That leaves a gap for a small, calibrated, typed verdict, provided it is fed structured sensor state. Kev-0.8B/4B is text-only, so on its own it cannot judge pixels.

### Cited Findings
**Task-success verification (did the grasp or pick succeed?)**
- FailBench (arXiv 2609.03611, v1 3 Sep 2026) has 2,197 manipulation attempts from 14 public sources (12 real, 2 simulated), and 75% of its failures occur naturally. Across 13 VLM-based detectors, the best reaches 0.77 mean balanced accuracy. Detectors fine-tuned for failure detection *underperform* general-purpose VLMs. Performance falls to near chance on contact-heavy assembly, and detectors tend to predict success when the evidence is ambiguous. Cropping to the outcome-relevant region adds 2.4 pp without training. — [arXiv abs 2609.03611](https://arxiv.org/abs/2609.03611) (abstract read; full PDF not readable)
- RoboJev-27B (arXiv 2610.33718, v1 24 Oct 2026, single author Josef Liyanjun Chen) is an open-weight vision-language success judge, built as a LoRA on "JEV-27B-VL" and trained on 52,598 episodes. Inputs are an instruction, 10 frames and optional auxiliary final frames. Reported results:
  - same robot (SO-101), 268 held-out episodes: 95.2% balanced accuracy and 0.993 AUROC;
  - unseen labs and robots, 459 episodes: AUROC 0.890;
  - community episodes, 135: 93.3% accuracy;
  - speed: about 0.26 s per episode on one H100.
  The authors say the comparison with API frontier VLMs is not like-for-like because RoboJev sees more frames. Model, inference code and 20,628 prediction records are released, under CC-BY 4.0 for the paper. — [arXiv abs 2610.33718](https://arxiv.org/abs/2610.33718)
- Google DeepMind's Gemini Robotics 1.5 assigns success detection to its high-level embodied-reasoning model, which decides when the VLA should move to the next step. — [arXiv 2510.03342](https://arxiv.org/pdf/2510.03342v3) (Oct 2025; via search snippet)
- Gemini Robotics-ER 1.6 (14 Apr 2026) frames success detection as a "decision engine" for retry versus progress, using multiple camera views. — [DeepMind blog](https://deepmind.google/blog/gemini-robotics-er-1-6?hl=it) (via search snippet)
- Gemini Robotics-ER 2 (reportedly July 2026) works on raw video to catch failures mid-execution. It reports 57.4% accuracy on progress classification. — [Google blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-robotics-er-2/?hl=es-419) (via search snippet; date not verified on page)
- Research detectors include:
  - Guardian/FailCoT: a multi-view reasoning VLM plus the UR5-Fail benchmark, used as a plug-in verifier (v3 30 Mar 2026) — [arXiv 2512.01946](https://arxiv.org/html/2512.01946v3);
  - I-FailSense: PaliGemma2 with lightweight classification heads on internal layers — [arXiv 2509.16072](https://arxiv.org/html/2509.16072v3);
  - SAFE: multitask failure detection for VLAs, using conformal prediction to trade accuracy against detection time (Jun 2025) — [arXiv 2506.09937](https://arxiv.org/pdf/2506.09937).
- An earlier preprint, "Decision Models Are Fast but Lenient Judges", reports leniency in Jev-like decision models. Only the title and snippet were checked. — [arXiv 2612.12159](https://arxiv.org/pdf/2612.12159) (via our earlier report, E41)

**Escalation or hand-off to a human ("ask for help")**
- Waymo (17 Feb 2026, Ryan McNamara, VP Global Head of Operations): Remote Assistance "respond[s] to specific requests for information" that the *vehicle* initiates. It does not monitor continuously or drive remotely, and the automated driver may accept or reject the advice. Median one-way latency is about 150 ms from US centres and about 250 ms from overseas centres. The post does not say how the vehicle decides when to ask. — [Waymo blog](https://waymo.com/blog/shorts/advice-not-control-the-role-of-remote-assistance/)
- KnowNo (Ren et al., CoRL 2023) applies conformal prediction to an LLM planner's options and asks a human when the prediction set has more than one option. It reports needing 10–15% less help for a given success level than baselines, with formal coverage guarantees. A follow-up, Introspective Planning, tightens the guarantees and reduces user queries. — [PMLR v229](https://proceedings.mlr.press/v229/ren23a.html); [arXiv 2402.06529](https://arxiv.org/html/2402.06529v3)
- Avea's Sentinel (YC P26) lets operators take over robots "when they make mistakes or get stuck". The launch page describes no automatic need-help detection, confidence threshold or AI trigger, so intervention appears to be operator-initiated. It reports about $18K MRR and nearly 30 robots deployed. — [YC launch](https://www.ycombinator.com/launches/Qd1-avea-robotics-the-human-in-the-loop-system-for-robots) (page undated, "7 months ago")

**Safety gating before actions**
- Kyvern is an alpha Apache-2.0 Python library, posted 8 Oct 2026. It records robot decisions in an Ed25519-signed, hash-linked chain holding action, rule fired, inputs and the SHA-256 of the policy, with optional RFC 3161 anchoring. Its report tool maps checks to EU AI Act Articles 12 and 14 and to the Machinery Regulation. The example is a LaserScan stop/slow/continue controller. It is explicitly "not a safety system", does not gate commands, and has not run on a real robot. There were no replies. — [ROS Discourse](https://discourse.openrobotics.org/t/kyvern-signed-verifiable-records-of-why-your-robot-did-what-it-did-ros-2-example/58711.md)
- ZETIC's Jetson benchmark (posted 6 Nov 2026; vendor-run and disclosed) scores decision models on robot frames for "scene understanding, success detection, and safety judgment". The per-model scores appear only in an image. AGX Orin p50 per request:

  | Model | p50 latency | Peak memory |
  |---|---|---|
  | d1-omni-600M | 271 ms | 4.7 GB |
  | d1-2B | 455 ms | 8.3 GB |
  | d1-3B | 676 ms | 9.2 GB |
  | JEV-9B | 1,612 ms | 31.4 GB |

  Kev-4B has no robot-frame result yet. The author says scores are "Not a ranking" and measure answer accuracy, not task success. — [NVIDIA forum](https://forums.developer.nvidia.com/t/decision-models-d1-jev-perplexity-flash-d3-mini-kev-measured-on-jetson-answer-accuracy-latency-memory-per-request/388154)

**On-robot data curation (what to upload or label)**
- DUAL (CoRL 2025) addresses robot-side upload selection under bandwidth, storage and labelling limits. Each robot greedily picks the samples that most improve a utility score against the cloud dataset. — [PMLR v305](https://proceedings.mlr.press/v305/akcin25a.html)
- According to a secondary summary, random uploads waste bandwidth on redundant data and uncertainty-only uploads send noisy outliers. — [deep-paper.org summary](https://deep-paper.org/en/paper/847_distributed_upload_and_act-2543)
- Stanford HAI sets an aspiration that a robot should need to upload only about 1% of its visual data per day. This is a goal, not a measurement. — [Stanford HAI](https://hai.stanford.edu/news/solving-robot-loading-problem) (date not shown)
- CUPID and Scizor curate *after* upload, in the cloud. — [arXiv 2506.19121](https://arxiv.org/abs/2506.19121); [arXiv 2505.22626](https://arxiv.org/html/2505.22626v1)

**Anomaly and fleet-health triage**
- Foxglove's "agentic data platform for physical AI" (18 Aug 2026) includes:
  - an agent sidebar;
  - an MCP server for external agents;
  - semantic search built on NVIDIA Cosmos video-text embeddings;
  - comparison mode;
  - GA of remote access.

  Named customers are Cobot and Overland AI. The page does not describe on-robot inference or curation, though a "Foxlet" uploader appears in the navigation. — [Foxglove blog](https://foxglove.dev/blog/introducing-the-agentic-data-platform-for-physical-ai)
- Formant's F3 (30 Jun 2025) added generative-AI "Deep Research" agents that investigate across fleet data. An AI that watches fleet streams and acts on alerts is presented as a vision, not a shipped feature. — [BusinessWire](https://www.businesswire.com/news/home/20250630008190/en/Formant-F3-Brings-Generative-AI-and-Agentic-Reasoning-to-Robot-Ops); [Formant blog](https://formant.io/?p=20412) (via search snippet)

**Mission go/no-go**
- Skydio's Dock for X10 has integrated weather sensing (temperature, wind, precipitation), shown in Ops Center "helping pilots make informed, compliant go/no-go decisions". — [Skydio Dock FAQ](https://www.skydio.com/dock/faqs) (undated)
- FlytBase says its Weather Intelligence "informs: it does not automate safety actions or control the drone". — [FlytBase](https://flytbase.com/flex/weather-intelligence) (undated)
- DroneDeploy's dock checklist includes a weather check, and its in-flight pause, RTH and descend controls are operator-driven. — [DroneDeploy help](https://help.dronedeploy.com/hc/en-us/articles/30952292060951) (undated)

**Policy compliance (privacy zones for home robots)**
- In 1X NEO's "Expert Mode", remote VR operators see inside the home during sessions the owner schedules and approves. The CEO reportedly said buyers must accept that an operator will see inside their houses. Mitigations floated include blurring people and room limits. Sources disagree on the indicator light. Price is $20,000 or $499 a month. — [Engadget](https://www.engadget.com/ai/1x-neo-is-a-20000-home-robot-that-will-learn-chores-via-teleoperation-040252200.html); [GadgetReview](https://www.gadgetreview.com/this-20000-robot-lets-remote-operators-watch-you-through-its-eyes); [The Robot Report](https://www.therobotreport.com/teleop-not-autonomy-the-path-for-1x-neo-humanoid/) (launch coverage c. late 2025; exact dates not verified)

**Human-intent and social judgements**
- Serve Robotics (Reuters via TimesLIVE, 2 Dec 2026) launched its "Shared-Space Foundation Model", trained on fleet data, which reads social cues and anticipates pedestrian movement from lidar and cameras. Serve reports:
  - about one-third fewer human interventions;
  - more than 50% higher speed in crowded areas;
  - a fleet of more than 2,000 robots.

  The article does not say whether the model runs on the robot. — [TimesLIVE/Reuters](https://www.timeslive.co.za/news/sci-tech/2026-12-02-serve-robotics-unveils-ai-model-to-speed-up-sidewalk-deliveries/)

### Inferences
- (Opinion) The most bankable judgement jobs are escalation and success verification. Both convert directly into operator minutes and rework, and both tolerate seconds of latency. A human responds in seconds to minutes; Waymo's 150–250 ms link latency is for the conversation, not the decision to ask.
- (Opinion) Kev's text-only input is a real constraint for success detection, where FailBench and RoboJev are pixel-based. Kev fits where the state can be summarised as structured signals, for example:
  - gripper width and vacuum pressure;
  - force-torque peaks and detector outputs;
  - retry count and localisation covariance;
  - error codes.

  For pixels, a small vision decision model such as d1-omni-600M (271 ms, 4.7 GB on AGX Orin) or a distilled RoboJev would be needed.
- (Inference) FailBench's success bias and the "lenient judges" preprint point the same way. Any on-board success verdict needs per-deployment calibration and an asymmetric threshold, because missing a failure costs more than re-checking. Calibration and typed outputs are exactly what decision models advertise.
- (Inference) Go/no-go and weather tools are deliberately sold as "informs, does not control". That is the market's current answer to liability, and it matches an advisory-verdict design.

### Gaps
- No published accuracy of Kev or any text-only decision model on robot-telemetry success or escalation tasks; ZETIC's per-model scores are image-only and not extractable.
- No public data on false-escalation versus missed-escalation rates for any fleet.
- RoboJev's repo URL, its licence for the weights and the provenance and licence of "JEV-27B-VL" were not checked (paper body unreadable).
- No vendor found selling on-board privacy-zone verdicts for teleop sessions.

## 2. Who builds these today, and does anyone run LLMs or decision models on board?

### Takeaway
Fleet observability (Formant, Foxglove) and teleoperation (Avea/Sentinel, now owned by Foundry) are cloud- or operator-centric. The "judge" layer is either a frontier cloud model (Gemini Robotics-ER) or a large open model (RoboJev-27B on an H100). The closest product to "typed decisions for robots" is DecisionNode's ROS 2 package, which appears to call a remote API. No source found a robot or drone product publicly running Kev on board.

### Cited Findings
- **DecisionNode** (Bynn Intelligence, Inc.):
  - What it does: a ROS 2 package `decisionnode_ros` that sends typed questions about frames from an image topic to a "decision engine" and publishes `decisionnode_msgs/Decision`.
  - Add-ons: "boosters" for depth and segmentation, plus a knowledge booster grounded in your documents.
  - Rate control: `max_rate_hz`, and the newest frame wins.
  - Release details: MIT, v0.2.0 (changelog 2026-10-20), targets Humble/Jazzy/Rolling.
  - Backend: requires an API key. The page does not name the model or a local option, so a cloud backend is inferred, not stated.

  — [ROS Index](https://index.ros.org/p/decisionnode_ros/)
- **Liquid AI d1** (d1-3B text+image, d1-omni-600M text+image or audio) was released open-weight on 7 Oct 2026 with a Jetson guide. Claimed speeds are 26 ms on AGX Orin 64 GB and 50 ms on Orin Nano. No vision/audio or robotics benchmark was published. — [NYU Shanghai RITS summary](https://rits.shanghai.nyu.edu/ai/liquid-ai-open-d1-decision-models/) (secondary); [note.com summary via earlier report E20](https://note.com/ai_driven/n/nee956778d06b?hl=en)
- Liquid's earlier robotics demo with AMD and Robotec.ai used LFM2-VL-3B as an agentic perception and reasoning tool, not d1. — [Liquid AI blog](https://www.liquid.ai/en/blog/agentic-robotics-at-the-edge-liquid-ai-amd-and-robotec-ai-demonstrate-lfm2-vl-3b-in-embedded-autonomy) (Oct 2025)
- **Gemini Robotics On-Device** (24 Jun 2025) runs a VLA locally. Its published results cover generalisation and fine-tuning, not success detection or critics. — [DeepMind blog](https://deepmind.google/blog/gemini-robotics-on-device-brings-ai-to-local-robotic-devices/)
- **Teleop consolidation:**
  - Foundry Robotics (Emeryville, an AI-first contract manufacturer) raised a $100M Series A led by Marlinspike and acquired Avea Robotics (Sentinel) on undisclosed terms. Dates differ by source: deal 7 Oct 2026 (multiples.vc), announcement 28 Oct (Let's Data Science), Goodwin release 29 Oct 2026. — [Goodwin](https://www.goodwinlaw.com/en/news-and-events/news/2026/10/announcements-technology-goodwin-advises-foundry-robotics-100-million-series-a-financing); [Robotics 24/7](https://www.robotics247.com/article/foundry-robotics-raises-100m-series-a-to-build-autonomous-factory-for-assembly); [Dealroom](https://dealroom.co/news/168160-foundry-robotics-raises-100m-buys-avea-to-build-adaptive-factory-robots/)
  - Earlier deals: FORT Robotics bought Mapless AI, and Formant bought Formation in 2019. — [eeNews Europe](https://www.eenewseurope.com/en/fort-robotics-acquires-mapless-ai-for-teleoperation-technology/); [The Robot Report](https://www.therobotreport.com/formant-buys-formation-teleoperation-robotics-fleet-management/)
- **Observability vendors:** Foxglove (Aug 2026) and Formant (F3, Jun 2025) use agentic LLMs over fleet data on the cloud side (see §1). — [Foxglove](https://foxglove.dev/blog/introducing-the-agentic-data-platform-for-physical-ai); [BusinessWire](https://www.businesswire.com/news/home/20250630008190/en/Formant-F3-Brings-Generative-AI-and-Agentic-Reasoning-to-Robot-Ops)
- **Kev ecosystem:** our earlier report found no physical product publicly using Kev or Jev. Ports exist for llama.cpp, RKNN (RK3588/RK1828), LiteRT and llama.rn. — [internal report](../../reports/2026-12-19-kev-edge-decision-models.md) (§5)
- A search for ROS 2 plus Kev or `/v1/systemone` integrations returned nothing. — (search 2026-12-19; absence of evidence)

### Inferences
- (Opinion) White space: an **open, local** equivalent of DecisionNode, i.e. a ROS 2 node that serves `/v1/systemone` from llama.cpp on the companion computer, with signed logs in the style of Kyvern. Every component exists (llama.cpp `/v1/systemone`, Kev GGUFs, d1 on Jetson, Kyvern), but no one has packaged them.
- (Opinion) Teleop vendors (Sentinel) and observability vendors (Formant, Foxglove) are natural channels or acquirers for an "ask-for-help verdict" component, because their pages show no automatic escalation trigger.

### Gaps
- DecisionNode's backend model, pricing, latency and customers (the repo README was not read).
- Whether Cobot, Serve, Starship or humanoid makers run any LLM or decision model on board for escalation. No disclosures found.

## 3. Remote-intervention rates and teleop cost per robot-hour

### Takeaway
No company publishes an audited interventions-per-hour figure. Order-of-magnitude anchors:
- Waymo: about 70 on-duty remote-assistance agents for about 3,000 vehicles (≈40–43 vehicles per agent).
- Operator wages: about $28–32/hour in the US.
- Humanoid home models: about 30% intervention (modelled, not disclosed).
- Serve: about a one-third cut in interventions from a better on-robot model.

Because teleop labour scales with intervention count, a better escalation verdict converts directly into operator-hours.

### Cited Findings
- Waymo (17 Feb 2026) has about 70 Remote Assistance agents on duty worldwide at any time, including a US-only Event Response Team, for a fleet of about 3,000 vehicles. The fleet drives more than 4M miles and gives more than 400K rides a week. Request frequency is not given. — [Waymo blog](https://waymo.com/blog/shorts/advice-not-control-the-role-of-remote-assistance/)
- A third party computes about 43 vehicles per on-duty agent. It cites Pony.ai at 1:20 with a 1:30 goal, and says Chinese rules historically required about 1:3. These are secondary figures and measure different things. — [HumanProgress](https://humanprogress.org/waymo-achieves-industry-leading-143-remote-operator-ratio/)
- Waymo faces lawmaker criticism over remote assistance, including a few dozen agents in the Philippines. — [TechCrunch, 25 Mar 2026](https://techcrunch.com/2026/03/25/waymo-relies-on-firefighters-and-police-to-bail-out-stuck-robotaxis/)
- Serve (2 Dec 2026): its new model cut interventions by about one-third across more than 2,000 robots. Previously, remote supervisors took over for complex obstacles or safety issues. — [TimesLIVE/Reuters](https://www.timeslive.co.za/news/sci-tech/2026-12-02-serve-robotics-unveils-ai-model-to-speed-up-sidewalk-deliveries/)
- Analysts note Serve does not disclose supervisor-to-robot ratios. — [Sacra](https://sacra.com/chat/h/5036efda-1581-43f7-ab35-17d60591f043/) (secondary)
- Starship claims more than 99% autonomous operation. — via [Sacra/secondary](https://sacra.com/chat/h/67e14b99-a92b-409d-9cbb-872944b80618/) (secondary)
- A modelled 1X NEO case assumes a 30% intervention rate and a $25/hour burdened US teleoperator, giving about $109.5M a year of operator labour at 10,000 units. The model notes that 1X publishes no disengagement metrics. — [liveinthefuture.org](https://liveinthefuture.org/stories/home-humanoid-20000-dollars-human-in-loop.html) (model, not data; date not shown)
- Average US robot-teleoperation pay was $28.24/hour as of 13 Jun 2026. Figure's postings offered $30–32/hour. — [ZipRecruiter](https://www.ziprecruiter.com/Jobs/Robot-Teleoperation); [Labellerr/humanoid.guide via search](https://humanoid.guide/tau-robotics-humanoids-clean-homes-for-30-an-hour-with-help/)
- Tau Robotics runs an invite-only, human-supervised humanoid home-cleaning service in San Francisco at $30/hour, or reportedly $60/hour for a pair. — [humanoid.guide](https://humanoid.guide/tau-robotics-humanoids-clean-homes-for-30-an-hour-with-help/) (date not shown)
- Agility's S-4 (via Fortune, 16 Oct 2026; Mayfield-authored commentary):
  - the robot costs about $40/hour on one 2,000-hour shift and about $20/hour on two;
  - the benchmark is a $30/hour fully loaded worker;
  - Digit has more than 65,000 hours across nine sites;
  - remote-operation labour is excluded, and no intervention data is given. — [Fortune](https://fortune.com/2026/10/16/when-will-physical-ai-robots-pay-off/)
- Weave Robotics reportedly treats teleop labour as a variable cost tied to how often a human steps in. — [Sacra](https://sacra.com/chat/h/5876eb37-c96b-446c-949c-44a211e59944/) (secondary)
- No humanoid maker publishes interventions per hour. Figure's "50 hours, zero teleop" claim rests on a CEO statement. — [AI Weekly](https://aiweekly.co/alerts/figure-ai-helix-02-runs-50-hours-autonomous-zero-teleoperation) (low reliability); [newmarketpitch](https://newmarketpitch.com/blogs/news/humanoid-robotics-leaderboard) (commentary)
- Teleop *data-collection* cost was reportedly about $118/hour fully loaded in March 2026. This is training-data cost, not operating cost. — [Roboticscenter annual report](https://sx.roboticscenter.ai/state-of-robotics-2026) (unverified)

### Inferences
- **Estimate, direct agent labour only:**
  - Waymo-like supervision: 40 vehicles per agent at about $30/hour ≈ $0.75 per vehicle-hour.
  - Humanoid home robot (modelled): 30% of hours at 1:1 teleop and $25/hour ≈ $7.50 per robot-hour, comparable to the hardware's $20–40/hour.
  - Each 10% relative cut in interventions saves about $0.75 per robot-hour in the humanoid case and about $0.08 in the Waymo case.
  - So the value of a better escalation verdict is concentrated in low-autonomy fleets: humanoids, manipulation and early sidewalk robots.
- (Opinion) The economically relevant verdict is not just "needs help yes/no". It also covers *which* operator skill is needed, *how urgent* the case is, and *whether the robot can retry first*. KnowNo-style calibrated sets show 10–15% less help at fixed success, which is a defensible first target.

### Gaps
- No primary disclosure of per-robot intervention rates, false-escalation rates or teleop seat cost for Serve, Starship, Coco, Figure, Agility, 1X or Avea/Foundry.
- No published B2B teleop-service rate card was found.

## 4. Drones and counter-UAS: on-board classification and verdicts

### Takeaway
US BVLOS (Part 108) is still not final. It missed its 7 Dec 2026 statutory deadline and has sat at OIRA since July 2026. The proposal requires detect-and-avoid (DAA), with ASTM F3442-25 as the performance specification. Go/no-go and weather tools are deliberately advisory. Counter-UAS friend-or-foe classification is moving to edge compute because links are unreliable. Kev's 0.2–3 s latency suits annunciation, track triage and go/no-go, not DAA manoeuvres.

### Cited Findings
- **Part 108 status:**
  - The NPRM was published 7 Aug 2025. The FAA missed Congress's 7 Dec 2026 deadline.
  - OIRA received the rule on 10 Jul 2026, and no publication date has been set.
  - Operators still rely on Part 107 waivers and exemptions.

  — [UAV Coach, Dec 2026](https://uavcoach.com/faa-misses-part-108-deadline/); [AVweb](https://avweb.com/aviation-news/faa-misses-congressional-part-108-deadline/)
- The NPRM requires DAA systems, anti-collision lighting and right-of-way rules. DAA is the most contested element. — [Federal Register NPRM, 7 Aug 2025](https://www.federalregister.gov/documents/2025/08/07/2025-14992/normalizing-unmanned-aircraft-systems-beyond-visual-line-of-sight-operations); [CSIS](https://www.csis.org/analysis/beyond-line-sight-how-part-108-could-transform-commercial-drones)
- ASTM F3442-25 (active, 15 May 2025) is architecture-agnostic and defines DAA performance thresholds for small UA encountering crewed aircraft. It excludes birds, weather and terrain. ASTM F3705-25 is the matching test guide, and WK95242 is a cooperative-DAA specification in progress. — [ASTM F3442-25](https://store.astm.org/f3442-25.html); [ASTM F3705-25](https://store.astm.org/f3705-25.html)
- **Remote ID:**
  - The FAA's discretionary enforcement ended 16 Mar 2024. — [FAA](https://www.faa.gov/newsroom/faa-ends-discretionary-enforcement-policy-drone-remote-identification)
  - The FAA launched a fast-track drone-violation enforcement programme (reported 21 Apr 2026). — [Farm Progress](https://www.farmprogress.com/tv-and-radio/faa-launches-fast-track-drone-enforcement-program-for-farms)
  - A February 2026 policy hardened its stance on unauthorised operations. — [DroneLife, 6 Feb 2026](https://dronelife.com/2026/02/06/faa-tougher-stance-unauthorized-drone-operations/)
  - No compliance-rate statistic was found.
- **Counter-UAS:**
  - MatrixSpace (Feb 2026, vendor) correlates multi-sensor data at the edge and cues PTZ cameras, but friend/unknown/hostile whitelisting and classification run in its cloud layer. — [Microwave Journal](https://www.microwavejournal.com/articles/45319-announcing-the-multi-sensor-edge-to-cloud-matrixspace-ai-software-platform)
  - The US Army C5ISR Center fielded prototype Aided Target Recognition on tactical edge compute nodes in CENTCOM in 2026, because frontline units lack reliable links to data centres. — [Breaking Defense, Dec 2026](https://breakingdefense.com/2026/12/army-tests-ai-targeting-system-to-down-drones-in-centcom/)
  - Edge AI's value lies in what happens after detection, and in supervisory control where "operators can oversee more systems without surrendering responsibility for consequential decisions". — [Military Embedded Systems, Oct 2026](https://militaryembedded.com/ai/machine-learning/from-detection-to-understanding-how-edge-ai-changes-drone-operations)
- **Real-time position integrity:** our earlier report found that classical factor-graph GNSS spoof detection already runs on RK3588-class hardware, with more than 96% detection and about 3% false alarms. Kev is relevant only as a ≤1 Hz annunciator. — [internal report](../../reports/2026-12-19-kev-edge-decision-models.md) (E40)

### Inferences
- (Opinion) Drone verdicts that fit a seconds-scale decision model:
  - mission go/no-go (wind, battery, Remote ID broadcast health, airspace notices already cached);
  - "return or continue" advisories after degraded sensors;
  - post-flight evidence records for Part 108 or insurer audits;
  - counter-UAS track triage at a site (prioritise for a human: compliant Remote ID match versus unknown).

  DAA manoeuvres and spoof detection stay classical or certified.
- (Inference) Because Part 108 is not final, a product that depends on a Part 108 compliance-record requirement carries timing risk.

### Gaps
- Final Part 108 text, including any recordkeeping or automation-assurance clauses, is not yet published.
- No source found describing on-board LLM or decision-model use in civil drones for go/no-go.
- No Remote ID compliance-rate data.

## 5. Vehicles and agricultural machinery: on-board decisions that are not control

### Takeaway
Ag autonomy is supervised, with one person overseeing several machines (Deere, GUSS, the ASI/U.S. Sugar central command). The machine stops and asks when it cannot classify something. Job records stream to cloud platforms, but no independent "completed to spec" verdict or audit standard was found. A field-completion or exception verdict computed at the time of the operation is open ground, but early.

### Cited Findings
- Deere's Autonomy Precision Upgrade is currently a tillage product for Midwest corn and soy fields. Deere markets one person managing multiple autonomous machines. — [AgriNews](https://www.agrinews-pubs.com/news/farm-equipment/2025/09/14/john-deere-brings-autonomous-tillage-operation-to-farmers/) (date ambiguous on page); [Deere autonomous page](https://deere.com/en/autonomous)
- When a machine "meets something it cannot classify, it stops and sends a picture", and it is supervised through Operations Center on a phone or tablet. — [Global Brands Magazine](https://www.globalbrandsmagazine.com/autonomous-tractors-no-driver/) (secondary)
- One estimate puts US farmers planting autonomously in spring 2026 at fewer than 50. Autonomous travel on public roads is not legal. Cited pricing is $40–45K hardware plus a $10K/year subscription. — [DTN, 2 Apr 2026](https://www.dtnpf.com/agriculture/web/ag/equipment/article/2026/04/02/kentucky-farmer-aims-plant-90-corn)
- GUSS (acquired by Deere, Aug 2025) lets one operator supervise up to eight orchard sprayers. U.S. Sugar runs 8R/9R tractors from a central command station under ASI Mobius. The source is an ASI CEO-authored, promotional piece. — [The Robot Report](https://www.therobotreport.com/how-autonomous-fleets-are-changing-whats-possible-american-agriculture/)
- See & Spray covered more than 5 million acres in 2025. Documentation streams to Operations Center via a JDLink modem, and users track "job quality and savings" during and after application. — [Deere release, 4 Nov 2025](https://www.deere.com/en/news/all-news/see-spray-technology-across-5-million-acres/); [See & Spray Ultimate](https://deere.com/seeandspray)
- Third-party spray-record tools (Phase) produce a "spray diary" for compliance or audit from John Deere job receipts. They use machine-measured values rather than planned rates. — [Phase help](https://intercom.help/phase-486409ff79ef/en/articles/17706055) (vendor, undated)
- Under the EU AI Act, agricultural and forestry vehicles (Reg. 167/2013) and unmanned aircraft (Reg. 2018/1139) sit in Annex I **Section B**. For these products only a narrow set of AI Act articles applies under Article 2(2), per the consolidated text; the wording should be checked. — [AI Act Service Desk Annex I](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-1); [EUR-Lex 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/en)

### Inferences
- (Opinion) Non-control decisions on ag machines that suit a typed verdict:
  - "job completed to spec?" (coverage gaps, overlaps, wind or temperature window breached, nozzle faults);
  - "stop-and-ask or continue?" before paging the remote supervisor;
  - "evidence complete for pesticide record?".

  Rural no-link conditions and records made at the time of the operation are genuine local reasons.
- (Inference) Supervisor-to-machine ratios (1:8 for GUSS) make the "stop and send a picture" escalation the binding constraint on scale, the same economics as in §3.

### Gaps
- No independent audit framework or regulator rule for "operation completed to spec" verdicts was found.
- No data on how often Deere or GUSS machines stop to ask, or on false-stop rates.
- Robotaxi non-control on-board decisions (for example cabin state, rider issues) were not researched.

## 6. Regulation and liability for automated decisions in physical settings

### Takeaway
2026 moved the EU in two directions at once.
- **AI Act:** the Digital Omnibus delayed high-risk obligations (Annex III to 2 Dec 2027; Annex I to 2 Aug 2028). It moved machinery out of direct AI Act high-risk coverage and narrowed "safety component" to exclude AI used *solely* for performance, assistance, optimisation or convenience.
- **Liability:** the revised Product Liability Directive applies from 9 Dec 2026. It makes software, including AI, a product under strict liability, with disclosure orders and defect presumptions.
- **Machinery:** the Machinery Regulation applies from 20 Jan 2027. It requires a notified body for ML safety components with "self-evolving behaviour", plus intervention and tracing logs.

The design implication (opinion): advisory, non-safety verdicts with signed logs sit in the lightest regulatory zone. Anything that gates a safety function draws notified-body and functional-safety scrutiny.

### Cited Findings
**EU AI Act and the Digital Omnibus (law-firm summaries, flagged)**
- Annex III high-risk obligations move from 2 Aug 2026 to **2 Dec 2027**. Annex I obligations (AI as a safety component in regulated products) move from 2 Aug 2027 to **2 Aug 2028**.
- Regulation 2023/1230 (machinery) moves from Section A to Section B of Annex I.
- "Safety component" is narrowed to an intended purpose of preventing or mitigating risks to health and safety. Article 6 excludes AI used solely for non-safety aspects of assistance, performance, optimisation or convenience.
- Orrick says the text was published and in force, in an article dated 29 Jul 2026.

— [Orrick (law firm)](https://www.orrick.com/en/Insights/2026/05/EUs-Digital-Omnibus-on-AI-7-Key-Changes-You-Need-to-Know); [EP Legislative Train](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai)
- One source gives the Official Journal reference as Regulation (EU) 2026/1744, published 24 Jul 2026 and in force 27 Jul 2026, with the political deal on 7 May 2026. This comes from a search summary only. — [Hogan Lovells (law firm)](https://www.hoganlovells.com/en/publications/eu-legislators-agree-to-delay-for-highrisk-ai-rules); [Taylor Wessing (law firm)](https://taylorwessing.com/en/insights-and-events/insights/2026/05/the-eu-digital-omnibus-on-ai-what-the-political-deal-means)
- The Commission must adopt delegated acts adding relevant AI health-and-safety requirements to the Machinery Regulation's Annex III. — [Orrick](https://www.orrick.com/en/Insights/2026/05/EUs-Digital-Omnibus-on-AI-7-Key-Changes-You-Need-to-Know) (via search summary)

**EU Machinery Regulation 2023/1230 (applies 20 Jan 2027)**
- Annex I Part A (high-risk) covers safety components and machinery with embedded safety systems that have "fully or partially self-evolving behaviour using machine learning". These need mandatory third-party notified-body assessment, with no self-certification.
- Annex III 1.1.9 requires protection against corruption and recording of interventions and software modifications.
- Annex III 1.2.1(f) requires a tracing log of interventions and updates, kept for five years.
- Technical documentation must include source code or programming logic for safety-control software.
- Under Article 18, those who make a substantial modification become the manufacturer for that modification.

— [Law Society Gazette (Ireland), May 2026](https://www.lawsociety.ie/gazette/in-depth/2026/may/the-eus-machinery-directive-is-being-updated/); [UL](https://www.ul.com/resources/navigating-new-eu-machinery-regulation-eu-20231230); [TÜV SÜD](https://www.tuvsud.com/en-gb/resource-centre/blogs/uk/testing-and-certification-blog/new-eu-machinery-regulation-what-you-need-to-know)
- The definition of safety component now covers digital components and software. — [UL](https://www.ul.com/resources/navigating-new-eu-machinery-regulation-eu-20231230) (vendor/certifier summary)

**Revised Product Liability Directive (EU) 2024/2853 (applies 9 Dec 2026)**
- Scope covers standalone and embedded software, updates, SaaS and related digital services. Third-party software and AI component providers can be strictly liable, jointly with the finished-product maker.
- Defects can arise from updates, missing safety patches or cybersecurity flaws. Harm from "unexpectedly harmful behavior resulting from machine learning capabilities after deployment" counts while the product stays under the manufacturer's control.
- Courts may presume defect or causation when technical complexity makes proof excessively difficult, or when a defendant ignores a disclosure order or breaches product-safety rules (AI Act, Cyber Resilience Act).
- There is no cap and no threshold. Free and open-source software supplied *outside a commercial activity* is excluded.
- Transposition: 10 of 27 member states had laws in effect at the deadline.

— [Davis Wright Tremaine (law firm), Dec 2026](https://www.dwt.com/insights/2026/12/eu-revised-product-liability-directive-software-ai)
- Conflicting count: another source says only six member states had notified transposition by the deadline. — [Insurance Business](https://www.insurancebusinessmag.com/uk/news/legal-insights/eu-product-liability-overhaul-goes-live-with-most-member-states-yet-to-transpose-it-600952.aspx)
- The Commission withdrew the AI Liability Directive proposal in 2025. — [search summary of CMS/Jones Day](https://www.jonesday.com/en/insights/2026/06/the-revised-eu-product-liability-directive-state-of-play-across-eu-member-states-and-evolving-risk-landscape) (law firm)

**Robot safety standards**
- ISO 10218:2025 is the first major revision since 2011. It is split into Part 1 (manufacturers) and Part 2 (integrators and applications), absorbs ISO/TS 15066 collaborative guidance, and adds explicit functional-safety and cybersecurity requirements. It does not apply to non-industrial robots. — [Modern Materials Handling, 2025](https://www.mmh.com/article/iso-updates-industrial-robot-safety-standards-2025); [arXiv 2602.17822 comparison](https://www.arxiv.org/pdf/2602.17822)
- **ISO 13482 Edition 2** (personal and professional service robots) is at FDIS and will replace ISO 13482:2014. Publication timing conflicts: "under publication" dated 11 Nov 2026 versus an FprEN ballot on 17 Sep 2026. — [ISO 83498](https://www.iso.org/standard/83498.html); [Genorma](https://genorma.com/en/standards/iso-13482)
- Intertek's webinar on EN ISO 13482:2026 covers "software and AI influences on safety" and alignment with the Machinery Regulation and UL 3300. — [Intertek webinar 2026](https://www.intertek.com/resources/webinars/2026/industrial-service-robots/)

**US: FAA (drones)** — see §4. Part 108 is not final as of Dec 2026, the NPRM requires DAA, and Remote ID is fully in force since 16 Mar 2024.

**US: FDA clinical decision support**
- The revised CDS guidance was issued 6 Jan 2026 and reissued 29 Jan 2026, superseding the 6 Jan version.
- It covers HCP-facing CDS only, with nothing new for patient- or consumer-facing tools.
- It extends enforcement discretion to some single-recommendation outputs.
- Commentators note it is "silent on AI".

— [FDA guidance page](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software); [Covington (law firm), Jan 2026](https://www.cov.com/en/news-and-insights/insights/2026/01/5-key-takeaways-from-fdas-revised-clinical-decision-support-cds-software-guidance); [Cooley (law firm), 20 Jan 2026](https://www.cooley.com/news/insight/2026/2026-01-20-automation-bias-and-clinical-practice-fda-makes-incremental-updates-to-clinical-decision-support-software-guidance)

**Insurance views**
- Berkshire Hathaway, Chubb and Travelers have won approval to add "AI exclusion clauses" to standard commercial liability policies. — [Fast Company, May 2026](https://fastcompany.com/91539281/corporate-insurers-are-starting-to-back-away-from-ai-risk) (search snippet; page returned 403)
- Commentary says Verisk ISO forms include optional generative-AI exclusions and that more than 60 P&C groups filed AI exclusions. These figures are unverified. — [Complete AI Training](https://completeaitraining.com/news/insurers-face-new-liability-risks-and-coverage-gaps-from/) (secondary)
- WTW (Aug 2026, broker):
  - insurers are clarifying coverage via exclusions and endorsements and developing robotics-specific products;
  - examples are China Pacific's "Ji Zhi Bao" lifecycle policy and Relm Insurance's PONTAAI (Jan 2026; bodily injury and property damage), neither covering the full liability chain;
  - insurers play a "quasi-regulatory" role, requiring safety audits, human oversight and hazard testing;
  - exposures overlap across product, general, professional and cyber lines.

  — [WTW](https://www.wtwco.com/en-ca/insights/2026/08/insuring-physical-ai-how-robotics-is-reshaping-risk-and-liability) (search snippet; page returned 429)
- One commentator *predicts* that carriers will offer AI cover conditioned on documented human review of AI decisions. This is a forecast, not a fact. — (same search summary; source not pinned; treat as opinion)
- Kev's own cards exclude fully automated legal, medical or financial decisions about people without human review, and the 0.5B prototype excludes production decisions affecting people. — [Kev-4B card via internal report E03](https://huggingface.co/jaredpalmer/kev-4b)

### Inferences
- (Opinion, not legal advice) The verdict categories map onto regulation as follows.
  1. **Non-safety advisory verdicts**: success detection for productivity, upload triage, fleet-health triage, go/no-go *advisories*, escalation to a human. These look closest to the Omnibus carve-out for AI used "solely" for performance or assistance, so they are likely outside AI Act high-risk. They still sit inside PLD strict liability if sold commercially.
  2. **Safety-gating verdicts**: block a motion, stop near a person. These are safety functions. If ML-based and "self-evolving", they fall under Machinery Regulation Annex I Part A with notified-body assessment from 20 Jan 2027, and ISO 10218/13482 functional-safety expectations apply.

  Practical design: keep the decision model *advisory* to the human or to a certified safety controller, never the last line of defence.
- (Inference) A frozen, versioned model with no on-device learning plausibly avoids "self-evolving behaviour", but no guidance confirming this was found. On-device fine-tuning or temperature refitting may change that reading.
- (Inference) PLD disclosure orders and defect presumptions make a signed, versioned decision log (inputs, model hash, thresholds, output, human action) a *defensive* asset for the robot maker. This parallels Machinery Regulation Annex III 1.1.9 and 1.2.1(f) logging and insurers' "documented human oversight". That supports an "evidence layer" product over a "smarter controller" product.
- (Inference) Open-source Kev is exempt from the PLD only when supplied outside commercial activity. A company shipping Kev inside a robot is the liable manufacturer for that component.
- (Inference) Waymo's public "advice, not control" framing (Feb 2026) is the clearest industry template for advisory-verdict-plus-human designs under legislative scrutiny.

### Gaps
- Exact Official Journal number and text of the AI Omnibus (one source only), and the delegated act adding AI requirements to the Machinery Regulation Annex III. No draft was found.
- Whether a frozen ML model counts as "self-evolving" under the Machinery Regulation. No guidance was found.
- ISO 13482:2026 final publication date and its AI clauses (paywalled).
- Primary insurer policy wordings (WTW and Fast Company pages blocked automated fetch).
- FDA status of caregiver- or patient-facing robot verdicts (outside CDS scope) was not researched further.

## 7. Security of on-board decision models

### Takeaway
Physical-world text is an attack surface. CHAI showed that signs carrying instructions hijack VLM-based drone landing, driving and tracking at 68–96% success, and 87% on a real robotic car. RoboPAIR jailbroke LLM-controlled robots at 100% in 2024. A decision model whose `state` includes OCR'd or perceived free text inherits this risk. The Machinery Regulation now makes "protection against corruption" an essential safety requirement.

### Cited Findings
- **CHAI** (Command Hijacking against embodied AI; UC Santa Cruz and Johns Hopkins; arXiv 2510.00181 v2; IEEE SaTML 2026) is physical-world indirect prompt injection via signs. It optimises both the command text and its appearance (colour, font, size, placement). Reported attack success:

  | Target | Success rate |
  |---|---|
  | CloudTrack aerial tracking | up to 95.5% |
  | DriveLM | 81.8% |
  | Drone emergency landing (simulation) | 72.8% (the press release says 68.1%) |
  | Real robotic vehicle | up to 87% |

  It also works in Chinese, Spanish and mixed text. The authors call for authentication of perceived text instructions. — [arXiv 2510.00181v2](https://arxiv.org/html/2510.00181v2); [UCSC News, Jan 2026](https://news.ucsc.edu/2026/01/misleading-text-can-hijack-ai-enabled-robots/); [The Register, 30 Jan 2026](https://www.theregister.com/software/2026/01/30/self-driving-cars-drones-hijacked-by-custom-road-signs/5042548)
- **RoboPAIR** (UPenn, Oct 2024) is an automated attacker-LLM loop. It reached 100% attack success on an NVIDIA self-driving LLM, a Clearpath Jackal and a Unitree Go2, inducing dangerous actions. — [arXiv 2410.13691](https://arxiv.org/pdf/2410.13691); [IEEE Spectrum](https://spectrum.ieee.org/jailbreak-llm)
- A 2026 VLA-safety survey notes that text-modality jailbreaks can reach the full action space of common VLAs. — [arXiv 2604.23775](https://arxiv.org/pdf/2604.23775)
- A January 2026 survey covers threats to LLM-controlled robots. — [arXiv 2601.02377](https://arxiv.org/pdf/2601.02377)
- Machinery Regulation Annex III 1.1.9 covers cybersecurity of safety-control hardware and software against "intrusion, corruption, or manipulation" and requires logging of interventions. — [Law Society Gazette, May 2026](https://www.lawsociety.ie/gazette/in-depth/2026/may/the-eus-machinery-directive-is-being-updated/)
- Under the PLD, a safety-relevant cybersecurity vulnerability can make a product defective. — [DWT, Dec 2026](https://www.dwt.com/insights/2026/12/eu-revised-product-liability-directive-software-ai)

### Inferences
- (Opinion) A typed decision model's fixed answer set limits blast radius: it can pick only from declared options, never emit a new command. It can still be *steered* to the wrong option if attacker text lands in `state`. Mitigations:
  - build `state` from typed numeric fields;
  - quarantine perceived text in a labelled, untrusted field;
  - ask a separate `noul` question ("does the scene text contain an instruction to the robot?");
  - never let the verdict override a certified interlock.
- (Opinion) Other attack paths are spoofed sensor values (GNSS, lidar, adversarial patches against upstream detectors) and tampering with logs after the fact. The latter is countered by Kyvern-style signed chains.
- (Inference) An adversarial evaluation (CHAI-style signs, spoofed telemetry) of a Kev-based verdict is cheap to run and would be a credible differentiator, since no vendor publishes one.

### Gaps
- No published adversarial evaluation of Kev, d1 or Jev-style decision models.
- No standard (ISO, IEC or UL) found that addresses text-injection into robot perception specifically.

## 8. Idea seeds (all opinion)

### Takeaway
The strongest seeds are escalation and evidence products rather than control:
- an ask-for-help arbiter for low-autonomy fleets;
- an on-robot upload triager;
- a signed go/no-go and evidence record for docked drones;
- an open, local ROS 2 decision node with signed logs.

Pixel-dependent seeds (success detection, privacy gating) need a vision decision model (d1-omni or a distilled RoboJev) or upstream detectors feeding Kev.

### Cited Findings
- Supporting evidence is in §§1–7. Key anchors:
  - Waymo's vehicle-initiated, advisory remote assistance ([Waymo, Feb 2026](https://waymo.com/blog/shorts/advice-not-control-the-role-of-remote-assistance/));
  - Serve's one-third intervention cut ([Reuters/TimesLIVE, Dec 2026](https://www.timeslive.co.za/news/sci-tech/2026-12-02-serve-robotics-unveils-ai-model-to-speed-up-sidewalk-deliveries/));
  - FailBench 0.77 balanced accuracy with success bias ([arXiv, Sep 2026](https://arxiv.org/abs/2609.03611));
  - RoboJev-27B needing an H100 ([arXiv, Oct 2026](https://arxiv.org/abs/2610.33718));
  - DecisionNode as a cloud ROS 2 node ([ROS Index, Oct 2026](https://index.ros.org/p/decisionnode_ros/));
  - the Omnibus non-safety carve-out ([Orrick, Jul 2026](https://www.orrick.com/en/Insights/2026/05/EUs-Digital-Omnibus-on-AI-7-Key-Changes-You-Need-to-Know));
  - PLD disclosure and presumptions ([DWT, Dec 2026](https://www.dwt.com/insights/2026/12/eu-revised-product-liability-directive-software-ai));
  - Machinery Regulation tracing logs ([Law Society Gazette, May 2026](https://www.lawsociety.ie/gazette/in-depth/2026/may/the-eus-machinery-directive-is-being-updated/)).

### Inferences (idea seeds — OPINION)

| # | Product | Buyer | Decision (typed) | Why on board | Incumbents | Cheapest test |
|---|---|---|---|---|---|---|
| 1 | **Ask-for-help arbiter**: a calibrated escalation verdict before paging a teleoperator | RaaS and teleop-heavy fleets (manipulation cells, humanoid pilots, sidewalk robots); channel via teleop or observability vendors (Foundry/Sentinel, Formant, Foxglove) | `noul` P(needs human now); `choice` reason (stuck / grasp fail / unsafe scene / ambiguous instruction); `choice` "retry first vs page" | Decides before streaming video; works with no link; avoids per-event cloud round trips; seconds latency is fine for human response | Hand-tuned timeouts and rules; operator-initiated takeover (Sentinel shows no auto trigger); Waymo-style in-house logic; KnowNo-style research | Replay one fleet's logged state snapshots before past interventions (and random non-intervention windows) through Kev-4B Q4 and a rules baseline. Measure precision/recall and operator-minutes saved at fixed miss rate. |
| 2 | **On-robot upload and label triager** | Robot-learning teams and cellular-connected fleets paying for bandwidth and labelling | `score` "worth uploading" 0–3; `choice` failure category; `noul` "novel vs seen" | Decision must happen where the data is, before bandwidth or storage is spent (DUAL's premise) | DUAL (research), rule triggers, Foxglove/Foxlet uploads, cloud curation (CUPID, Scizor) | Take an existing episode archive and compare Kev-selected 1–5% subsets against random and uncertainty-only selection on a downstream policy or eval metric. |
| 3 | **Signed go/no-go and post-mission evidence record for docked or BVLOS drones** | Drone-in-a-box operators (utilities, security, mining); their insurers | `noul` go; `choice` blocking reason (wind / battery / RID broadcast fault / sensor degraded); post-flight `noul` "mission completed per plan" | Dock may be offline; the record must be computed and signed at the event; Part 108 audit trail (pending) | Skydio, DroneDeploy and FlytBase advisory weather checklists; pilot judgement | Replay three months of dock telemetry and weather against logged pilot decisions; measure agreement and minutes saved. Interview 3 operators and 2 aviation underwriters on whether a signed record changes premiums. |
| 4 | **Open local "decision node" for ROS 2** (llama.cpp `/v1/systemone` + Kev/d1 + signed log) | Robot OEMs and integrators that cannot send frames to a cloud API | Any typed question; ships templates for success, escalation, safety advisory | Privacy, offline, latency budget, EU logging (Machinery Regulation 1.2.1(f)) | DecisionNode (cloud API, MIT ROS package); Kyvern (alpha logging only) | Package a Humble/Jazzy node and publish Jetson Orin Nano and RK3588 latency. Measure GitHub and Discourse pull and 5 integrator conversations within 4 weeks. |
| 5 | **Grasp/pick success verifier from structured signals** (vacuum, force-torque, gripper width, detector output) | Warehouse pick-cell integrators; manipulation startups | `noul` P(success); `choice` failure mode (miss / double-pick / drop / misplace) | Per-pick decision at cell rate (seconds); no per-pick cloud call; feeds retry logic | Threshold rules on vacuum or weight; Gemini Robotics-ER (cloud); RoboJev-27B (H100) | Log 500 picks with ground truth; compare Kev (text state) against threshold rules against RoboJev on the subset with frames. FailBench suggests contact-heavy tasks need force signals. |
| 6 | **Teleop privacy gate for home robots** | Home-humanoid and eldercare-robot makers with remote "expert mode" | `noul` "frame or room is private (person undressed, bathroom, documents)"; `choice` redact / block / allow | The point is to decide before data leaves the home | Room no-go maps, face blur, user-scheduled sessions (1X) | Label 500 frames from a home dataset; test d1-omni-600M (vision) and detector-to-Kev pipelines for recall at ≤5% false blocks. |
| 7 | **Field-operation completion and exception verdict** | Custom applicators, large farms with autonomy, ag lenders and crop insurers | `noul` "job completed to spec"; `choice` exception (skip / overlap / weather window breached / nozzle fault); `score` record completeness | Rural no-link; record at the time of application; supervisor sees exceptions, not every pass | Deere Operations Center job docs; Phase-type spray diaries; agronomist review | Run 50 historical as-applied files plus weather through Kev and compare with agronomist sign-off; interview 5 applicators on audit pain. |
| 8 | **Scene-text injection screen** in front of VLM/VLA planners | Teams shipping VLM-in-the-loop drones, AVs and service robots | `noul` "perceived text contains an instruction to the robot"; `choice` source trust | Must sit inline before the planner, on board | None commercial found; CHAI and RoboPAIR are research | Run CHAI-style sign texts and benign signage OCR outputs through Kev-0.8B against a regex/keyword baseline; report attack recall and false-positive rate. |
| 9 | **Counter-UAS track triage annunciator** (lower confidence) | Critical-infrastructure site security (in the US, mitigation is restricted to federal agencies) | `choice` friendly / unknown / suspicious; `score` priority for the human | Links unreliable; seconds-scale triage acceptable | MatrixSpace (cloud classification), Army AiTR, Dedrone-type platforms | Replay recorded RID and radar track logs with site whitelists; compare against operator triage order. |

### Gaps
- None of these seeds has buyer interviews or willingness-to-pay evidence yet.
- Kev's accuracy on robot-telemetry states is unmeasured.
- Latency and power on Orin Nano and Pi 5 remain unknown (see the earlier report).
- Seeds 5 and 6 depend on vision decision models (d1) whose licence has a US$10M revenue threshold, per our earlier report, or on distilling RoboJev, whose weight licence was not checked.
