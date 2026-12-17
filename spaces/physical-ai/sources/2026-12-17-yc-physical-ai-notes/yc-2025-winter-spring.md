# YC Winter 2025 (W25) and Spring 2025 (X25): Physical AI companies

Scope: the 67-company keyword-filtered candidate list (W25 + X25), from the community mirror of the YC directory ([yc-oss/api](https://github.com/yc-oss/api), fetched 2026-12-17). All web URLs below were checked on **2026-12-17**. "Mirror" = text from that dataset, which copies each company's YC listing (YC URL given per company). Funding figures from aggregators (FundUp, VCBacked, Seedtable, Crunchbase snippets, startup-seeker) are flagged as unverified. Opinions and inferences are labelled.

## Q1. Which candidates are genuinely Physical AI (keep) vs false positives (drop)?

### Takeaway
Of the 67 candidates, **24 are kept** as physical AI: 18 core (8 action robots and 10 AI-sensing companies) plus 6 robotics enablers (robot hand, joints, control models, training data). Another **7 are hardware-design software, tagged "enabler-design"**: they are sold to hardware companies but never touch a sensor or machine. The other **36 are dropped**. A check of the full mirror (165 W25 + 143 X25 companies) found **no physical-AI companies missing** from the candidate list.

### Cited Findings
- **Miss-check method:** keyword and industry/tag scans of every W25 and Spring 2025 company in the mirror that was not a candidate. Search terms covered robot, drone, sensor, camera, device, wearable, vehicle, lidar, factory, farm, weld, fleet, world model, perceptual and video. Tags/industries covered Robotics, Hardware, Manufacturing, Drones, Agriculture, Industrial, Consumer Electronics, Computer Vision and IoT. The only near-hits were Mundo AI (audio/video data for frontier labs), Lucid (game world models), Jeevy Fabrication (a weld-job marketplace), fleet or trucking back-office software (Rally, Flott HQ, Hemut) and Sygaldry (quantum AI servers). None meets the definition. — [yc-oss mirror](https://github.com/yc-oss/api)
- **Core keep, action robots (8):** Red Barn Robotics, Pave Robotics, Revise Robotics, Splash Inc. (W25); Almond, Boost Robotics, Zeon Systems, Mbodi AI (X25). Also kept but tagged enabler: General Trajectory (W25) and The Robot Learning Company (X25), which sell robot-control models. — mirror descriptions ([Red Barn](https://www.ycombinator.com/companies/red-barn-robotics), [Pave](https://www.ycombinator.com/companies/pave-robotics), [Revise](https://www.ycombinator.com/companies/revise-robotics), [Splash](https://www.ycombinator.com/companies/splash-inc), [Almond](https://www.ycombinator.com/companies/almond-2), [Boost](https://www.ycombinator.com/companies/boost-robotics), [Zeon](https://www.ycombinator.com/companies/zeon-systems), [Mbodi](https://www.ycombinator.com/companies/mbodi-ai), [General Trajectory](https://www.ycombinator.com/companies/general-trajectory), [Robot Learning Co](https://www.ycombinator.com/companies/the-robot-learning-company))
- **Core keep, AI sensing (10):** Optifye.ai, Conntour, Enhanced Radar, Mentra and Pickle (W25); Kirana AI, Code Four, ValueMate, NODI Energy and Aravolta (X25). ValueMate, NODI and Aravolta are borderline. — mirror ([Optifye](https://www.ycombinator.com/companies/optifye-ai), [Conntour](https://www.ycombinator.com/companies/conntour), [Enhanced Radar](https://www.ycombinator.com/companies/enhanced-radar), [Mentra](https://www.ycombinator.com/companies/mentra), [Pickle](https://www.ycombinator.com/companies/pickle-2), [Kirana](https://www.ycombinator.com/companies/kirana-ai), [Code Four](https://www.ycombinator.com/companies/code-four), [ValueMate](https://www.ycombinator.com/companies/valuemate), [NODI](https://www.ycombinator.com/companies/nodi-energy), [Aravolta](https://www.ycombinator.com/companies/aravolta))
- **Keep, robotics enablers (4 more, 6 with the two above):** Proception (W25, robot hand plus data glove), Vassar Robotics (X25, gearless joints and arms "starting with AI research labs and robot developers") and Linewise (X25, factory video turned into robot training data). HABIT Labs (X25, research agents for world-model labs) is a weak enabler. — mirror ([Proception](https://www.ycombinator.com/companies/proception-inc), [Vassar](https://www.ycombinator.com/companies/vassar-robotics), [Linewise](https://www.ycombinator.com/companies/linewise), [HABIT](https://www.ycombinator.com/companies/habit))
- **Enabler-design (hardware-design software, tagged but not profiled):** Adam (W25, AI CAD agents), Dalus (W25, AI systems engineering for aerospace, defence and robotics), Artifact (W25, wire-harness and electrical CAD), Trim (W25, physics foundation model), MorphoAI (X25, generates mechanical assemblies), Photonium (X25, optical design), Godela (X25, AI physics engine instead of simulation). — mirror ([Adam](https://www.ycombinator.com/companies/adam), [Dalus](https://www.ycombinator.com/companies/dalus), [Artifact](https://www.ycombinator.com/companies/artifact-2), [Trim](https://www.ycombinator.com/companies/trim), [MorphoAI](https://www.ycombinator.com/companies/morphoai), [Photonium](https://www.ycombinator.com/companies/photonium), [Godela](https://www.ycombinator.com/companies/godela))
- **Drops (36), one line:** Atum Works, Uncommon Therapeutics, Delineate, Bild AI, Steinmetz, Dartboard, Astro, Maritime Fusion, Inversion Semiconductor, Amby Health, Oki, Mecha Health, HUD, Asteroid, Valkai, Orbital Operations, Forge Automation, Reditus Space, Permitify, Goodshelf, Instinct Space, Axal, Frekil, GroundControl, Synthio Labs, Galen AI, Tinfoil, Opusense AI, QualGent, Vesence, Bramante, chrt, Rimba, Lumari, Cascade Space, Foundation Industries. — [yc-oss mirror](https://github.com/yc-oss/api)
- **Borderline drops and why** (from mirror text):
  - Contract manufacturing for hardware teams, not AI acting physically: Forge Automation ("software enabled factories" for CNC parts), Axal (PCB assembly), Foundation Industries.
  - Non-AI hard tech: Atum Works (nanoscale 3D printing), Steinmetz (power electronics), and the space, fusion and lithography companies.
  - Consumes summarised wearable data through APIs and does no perception of its own: Amby Health, Galen AI.
  - Medical imaging AI, outside the brief by convention: Mecha Health (X-ray foundation models). Flag it if you want medical imaging included.
  - Workflow apps where a phone photo is incidental: Opusense AI (voice plus photo inspection reports). Rimba (data integration that includes IoT feeds).
  - Local AI computer with no sensing or acting: Oki. A directory lists "Oki Home" as a $99 tabletop hub running on-device AI over personal files. — [theresanaiforthat (single source)](https://theresanaiforthat.com/device/oki-home/)
- **Pickle was kept even though its current listing reads like software.** The mirror's one-liner says "personal AI agent network for Asia", but the company makes the **Pickle 1 AR glasses**. — [eWeek](https://www.eweek.com/news/pickle-soul-computer-ar-glasses-neuron/)
- **Mirror vs web conflict on Almond:** the mirror calls Axol a "wheeled-humanoid". YC's launch calls it a dual-arm robot, and Hackster says it "doesn't even have legs". — [YC launch](https://www.ycombinator.com/launches/QlH-axol-a-dual-arm-robot-built-for-ai), [Hackster](https://www.hackster.io/news/almond-wants-to-put-their-dual-arm-axol-robot-on-your-assembly-line-6c6fb2e99428)

### Inferences
- **Rule I used (opinion):** keep a "sensing" company only if its AI does the perception on raw sensor streams (video, audio, LiDAR, grid measurements). That covers buyer-owned cameras (Conntour, Kirana, Code Four, Optifye). Drop companies that only consume already-summarised metrics (Amby, Galen). This rule matches the brief's Slip Log-style "software on existing CCTV" ideas.
- Robotics is a small slice of these batches: 24 of 308 companies (~8%), or ~10% counting the design-tooling enablers (estimate, from the counts above).

### Gaps
- A keyword scan cannot catch a company that pivoted out of hardware wording, or into it, after its listing text changed. Pickle shows the risk. Status fields come from the mirror on 2026-12-17.
- The mirror may lag YC's live directory; I did not check YC's live batch pages.

## Q2. Profiles of kept companies

### Takeaway
Most kept companies are 1–12 people on standard YC money (~$500K, mostly from aggregators). Four have raised notable rounds:

| Company | Round | Date | Lead |
|---|---|---|---|
| Proception | $11M seed | June 2026 | First Round |
| Mentra | ~$8M | July 2025 | — |
| Conntour | $7M seed | March 2026 | General Catalyst |
| Enhanced Radar | $7M | reported May 2026 | Initialized |

Kirana AI is listed as **acquired**. Business models are rarely published; where a cell says "(inferred)", it is my estimate.

### Cited Findings

**Legend.** Buyer: B = business or government, C = consumer. Category: action robot / sensing device / retrofit / enabler. Status is from the mirror unless noted.

#### Action robots

| Company | Batch | Links | What it does (own words) | Buyer | Category | Model | Status | Funding / traction (sources) |
|---|---|---|---|---|---|---|---|---|
| Red Barn Robotics | W25 | [YC](https://www.ycombinator.com/companies/red-barn-robotics) · [site](https://www.redbarnrobotics.com) | Autonomous "Field Hand" robot that removes weeds inside crop rows without hitting crops | B: farms (row and specialty crops) | action robot | Weeding sold as a service: consultation, then the robot is deployed for the season, with plans by crop and bed layout ([extruct profile](https://www.extruct.ai/hub/redbarnrobotics-com/), third-party). Price not published | Active | ~$500K from YC and Pioneer Fund ([Crunchbase](https://crunchbase.com/organization/red-barn-robotics)). Stage, date and founder names conflict across aggregators ([FundUp](https://fundup.ai/recently-funded-startups/company/5a102c68e1a1177ea2ddb0692a9162b5fd65a5ba2be4a2baed29aa09939d012a/red-barn-robotics), [VCBacked](https://www.vcbacked.co/company/red-barn-robotics)) |
| Pave Robotics | W25 | [YC](https://www.ycombinator.com/companies/pave-robotics) · [site](https://pave-robotics.com) | "Tracer" robot seals asphalt cracks on its own; claims to outwork a six-person crew and run 24/7 ([YC launch](https://www.ycombinator.com/launches/MmN-pave-robotics-robots-that-repair-roads)) | B: paving contractors | action robot | Not published. Equipment sale, lease or service (inferred) | Active, team 3 | No round found. Jan 2026 feature: very early, hiring a founding fabrication technician and robotics engineer ([Huge Magazine](https://huge-magazine.pages.dev/feature/pave-robotics)) |
| Revise Robotics | W25 | [YC](https://www.ycombinator.com/companies/revise-robotics) · [site](https://www.reviserobotics.com/) | Robot cell in e-waste facilities that tests, wipes, photographs and lists used laptops for resale | B: e-waste recyclers / ITAD facilities | action robot (in-facility cell) | Not published. Equipment, robot-as-a-service or a share of resale revenue (inferred) | Active, team 3 | Pilot completed in early 2025 ([YC launch](https://www.ycombinator.com/launches/MdL-revise-robotics-automated-electronics-refurbishment)). "Hundreds of laptops daily" is a company claim ([Built In](https://builtin.com/company/revise-robotics)). Crunchbase lists a pre-seed, amount not shown ([Crunchbase](https://crunchbase.com/organization/revise-robotics)) |
| Splash Inc. | W25 | [YC](https://www.ycombinator.com/companies/splash-inc) · [site](https://splash9.com/) | Low-cost autonomous patrol boats to guard oil rigs, terminals and coastlines | B: defence / government | action robot (vehicle) | Hardware sale to government (inferred) | Active, team 9 | No amount found. A third-party profile reports 10-ft jet boats, 50 knots, 800-mile patrols ([Daily Dropout](https://dailydropout.substack.com/p/splash-autonomous-boats-guarding)). An Axios URL dated 2026-07-22 references a Splash "Typhoon" drone boat at RIMPAC; the page returned 403, so I could not read it ([Axios](https://www.axios.com/2026/07/22/rimpac-splash-typhoon-drone-boat)). Bigger rivals: Saronic raised $55M ([TechCrunch 2023](https://techcrunch.com/2023/10/09/saronic-a-defense-startup-building-autonomous-ships-raises-55m/)); Blue Water Autonomy raised a $50M Series A ([Fortune 2025](https://fortune.com/2025/08/26/exclusive-blue-water-autonomy-raises-gv-led-50-million-series-a-to-build-unmanned-ships/)) |
| Almond | X25 | [YC](https://www.ycombinator.com/companies/almond-2) · [site](https://almond.bot/) | Builds "Axol", a dual-arm robot for AI research and assembly lines ("America's robot factory") | B: robotics/AI teams, manufacturers | action robot (also a research platform) | Hardware sale. An aggregator lists $7,999, unverified ([TAAFT](https://theresanaiforthat.com/robot/axol/)) | Active, team 6 | $500K seed, aggregator only ([FundUp](https://fundup.ai/recently-funded-startups/company/ccc77fac036313eb8d4a0d7f365463d1c5e07de2ee06f17ce6b61c1ce4c971d3/almond)) |
| Boost Robotics | X25 | [YC](https://www.ycombinator.com/companies/boost-robotics) · [site](https://www.boostrobotics.ai) | Mobile robots with arms that inspect and do manual tasks in data centres; pitched as saving insurance premiums and SLA penalties (mirror) | B: data-centre operators | action robot | Not published. Robot-as-a-service plausible (inferred) | Active, team 2 | $500K pre-seed, Jun 2025 ([VCBacked](https://www.vcbacked.co/company/boost-robotics), unverified). Launch post seeks pilot partners ([YC launch](https://www.ycombinator.com/launches/Nfr-boost-robotics-robots-for-the-inspection-and-maintenance-of-data-centers)). Rivals raised more: Watney $80M Series A ([Dealroom](https://app.dealroom.co/news/note/data-centre-robot-startup-watney-raises-80m-series-a)); a data-centre repair robot startup $5M ([TechFundingNews](https://techfundingnews.com/ex-google-and-nvidia-roboticist-raises-5m-for-ai-data-centre-repair-robots/)) |
| Zeon Systems | X25 | [YC](https://www.ycombinator.com/companies/zeon-systems) · [site](https://www.zeonsystems.ai/) | Scientists type an experiment in plain English; the software runs it on two off-the-shelf robot arms with depth cameras | B: research labs | action robot (off-the-shelf arms plus software) | Hardware-plus-software package ([Fondo repost of YC launch](https://fondo.com/blog/zeon-systems-launches-a51e8)) | Active, team 5 | Pilots reported at UCSF and Stanford labs ([Fondo](https://fondo.com/blog/zeon-systems-launches-a51e8), [YC launch](https://www.ycombinator.com/launches/NOp-zeon-systems-ai-powered-robotics-for-lab-automation)). No round found |
| Mbodi AI | X25 | [YC](https://www.ycombinator.com/companies/mbodi-ai) · [site](https://www.mbodi.ai/) | Agent software that lets operators teach industrial robots (cobots first) new skills by talking to them | B: manufacturers / logistics, through ABB | action robot software (enabler-like) | Software sold through robot maker ABB as joint commercialisation partner ([Robot Report](https://www.therobotreport.com/mbodi-ai-launches-y-combinator-developing-embodied-ai-industrial-robots/)) | Active, team 6 | ~$500K seed ([Signalbase](https://trysignalbase.com/news/funding/mbodi-ai-raises-500k-seed)). Won the Automate 2026 startup challenge ([automate.org](https://www.automate.org/ai/industry-insights/meet-mbodi-automates-2026-startup-challenge-winner)). Demo at TechCrunch Disrupt 2025 ([TechCrunch](https://techcrunch.com/2025/10/27/mbodi-will-show-how-it-can-train-a-robot-using-ai-agents-at-techcrunch-disrupt-2025/)) |
| General Trajectory | W25 | [YC](https://www.ycombinator.com/companies/general-trajectory) · [site](https://www.generaltrajectory.com/) | "Reasoning" (chain-of-thought) models for industrial robot tasks: palletising, sorting, picking, packing ([YC launch](https://www.ycombinator.com/launches/MyN-general-trajectory-reasoning-models-for-robotics), [StartupIntros](https://startupintros.com/orgs/general-trajectory)) | B: industrial robot users / integrators | enabler (models) | Not published | Active, team 1 | $500K seed from YC and GTMfund, aggregator only ([FundUp](https://fundup.ai/recently-funded-startups/company/2670beec30a3d948c798f4fc8c40ae00d26fc736f96b7742cb0aadf0488286c5/general-trajectory)) |
| The Robot Learning Company | X25 | [YC](https://www.ycombinator.com/companies/the-robot-learning-company) · [site](https://www.robot-learning.co/) | Self-learning robot control software (imitation learning plus offline RL) to automate repetitive manual tasks; launch post is titled "affordable robotic workers" ([YC launch](https://www.ycombinator.com/launches/Nil-trlc-affordable-robotic-workers)) | B: manufacturers (inferred) | enabler / action robot | Not published | Active, team 1, Munich | Investors 468 Capital, YC, Munich Innovation Ecosystem and TUM Venture Labs ([PitchBook](https://pitchbook.com/profiles/company/840193-21)); ~$500K ([Crunchbase](https://crunchbase.com/organization/the-robot-learning-company)) |

#### AI sensing (devices, or AI on existing sensors)

| Company | Batch | Links | What it does (own words) | Buyer | Category | Model | Status | Funding / traction (sources) |
|---|---|---|---|---|---|---|---|---|
| Optifye.ai | W25 | [YC](https://www.ycombinator.com/companies/optifye-ai) · [site](https://www.optifye.ai) | Vision models on factory IP/CCTV cameras measure operator cycle times, SOP adherence, line output and bottlenecks. Daily WhatsApp production reports; models train on the camera streams for 3 days, then go live ([optifye.ai](https://www.optifye.ai)) | B: manufacturers (auto components, apparel, welding, medical, electronics; India first) | sensing (mainly AI on existing cameras; the site is unclear whether it supplies cameras) | Not published. Subscription (inferred) | Active, team 12 | Claims "50+ enterprises". Names Vega Auto, Polymedicure and Maso Automotive, with 26–61% efficiency claims ([optifye.ai](https://www.optifye.ai)). Mirror: "5 out of the 10 largest autocomponent manufacturers in India". $500K seed, Feb 2025, aggregator ([Seedtable](https://seedtable.com/companies/optifye-ai/funding-rounds/seed-2025-02)). Viral backlash over a worker-surveillance demo ("Number 17"); YC removed its promotion ([umatechnology, low-quality source](https://umatechnology.org/y-combinator-removes-optifye-ai-promotion-after-backlash-over-number-17-worker-surveillance-demo/)) |
| Conntour | W25 | [YC](https://www.ycombinator.com/companies/conntour) · [site](https://www.conntour.com/) | Plain-language search, live alerts and counts across existing security cameras, body cams and drone feeds | B: government agencies, security operations | sensing (software on existing cameras; "no new hardware") | Software licence (terms not published) | Active, team 20 | $7M seed, Mar 2026, led by General Catalyst with YC ([TechCrunch](https://techcrunch.com/2026/03/26/conntour-raises-7m-from-general-catalyst-yc-to-build-an-ai-search-engine-for-security-video-systems/)). Singapore government became a paying customer within months ([YC launch](https://www.ycombinator.com/launches/Mii-conntour-ask-security-cameras-anything)). No new hardware and no facial biometrics ([WebProNews](https://www.webpronews.com/the-7-million-bet-that-your-security-cameras-should-work-like-google-search/)). Claims up to 90% less review time ([PR Newswire](https://www.prnewswire.com/il/news-releases/conntour-transforms-video-intelligence-with-limitless-ai-search-launches-with-7m-seed-round-302726063.html), company claim) |
| Enhanced Radar | W25 | [YC](https://www.ycombinator.com/companies/enhanced-radar) · [site](https://www.enhancedradar.com/) | Its own audio hardware at airports plus an air-traffic-control speech model ("Yeager") that transcribes ATC radio into operational insight (e.g. causes of delays) | B: airlines and airports (ATC towers longer term) | sensing device (audio) | Enterprise platform. Subscription (inferred) | Active, team 12 | $7M led by Initialized, with United Airlines Ventures and YC. Hardware installed at 80 North American airports. Claims >98% transcription accuracy ([Flying, 2026-05-13](https://www.flyingmag.com/united-airlines-startup-enhanced-radar/)). Yeager model ([Fondo/YC launch](https://fondo.com/blog/enhanced-radar-launches)) |
| Mentra | W25 | [YC](https://www.ycombinator.com/companies/mentra) · [site](https://mentra.glass) | Open-source smart-glasses OS (MentraOS) and app store, plus its own camera/audio glasses (Mentra Live) | C (early adopters), plus app developers | sensing device (wearable) plus platform | Hardware sale plus app platform | Active, team 12 | ~$8M (Jul 2025) ([GamesBeat](https://gamesbeat.com/mentra-raises-8m-and-launches-mentraos-2-0-open-source-smartglasses-software/), [heise](https://heise.de/-10475558)). First batch of 1,000 Mentra Live pairs shipping 2026-02-15 ([Engadget](https://www.engadget.com/wearables/mentras-first-smart-glasses-are-open-source-and-come-with-their-own-app-store-150021126.html)). Price reported at $249–$349 across sources |
| Pickle | W25 | [YC](https://www.ycombinator.com/companies/pickle-2) · [site](https://www.pickle.com) | Pickle 1 AR glasses ("soul computer") that turn what you experience into searchable memories and suggest actions unprompted. Current listing: "personal AI agent network for Asia" | C | sensing device (wearable) | Hardware sale. $799 reported by a single outlet ([Digit](https://www.digit.in/news/general/pickle-launches-soul-computer-ar-glasses-that-remember-your-life-opens-pre-orders-check-features-and-more.html)) | Active | Product coverage ([eWeek](https://www.eweek.com/news/pickle-soul-computer-ar-glasses-neuron/)). Privacy and legal scepticism ([WebProNews](https://www.webpronews.com/pickle-unveils-ai-ar-glasses-soul-computer-with-memory-bubbles)). No funding found |
| Kirana AI | X25 | [YC](https://www.ycombinator.com/companies/kirana-ai) · [site](https://www.kirana-ai.com) | An on-site GPU box watches existing grocery cameras 24/7 for theft, **slip-and-fall hazards** and out-of-stocks; competitor price checks listed as "coming soon" ([YC page](https://www.ycombinator.com/companies/kirana-ai)) | B: independent grocery stores (founders' family has run grocery stores for ~100 years, per mirror) | sensing (edge box on existing cameras) | Not published. Box plus subscription (inferred) | **Acquired** per the YC page; acquirer not disclosed ([YC](https://www.ycombinator.com/companies/kirana-ai)). Note: one search summary said "Active"; the YC page I fetched says Acquired | No customers or metrics on the YC page |
| Code Four | X25 | [YC](https://www.ycombinator.com/companies/code-four) · [site](https://codefour.us/) | AI layer over police body-cam footage and records systems: transcription, redaction, search and draft incident reports; claims 60% less desk time ([YC](https://www.ycombinator.com/companies/code-four)) | B: police / sheriff departments | sensing (software on existing body cams) | Software sold to government; listed with reseller Carahsoft ([Carahsoft](https://www.carahsoft.com/code-four)) | Active, team 3 | YC page: "processed hundreds of videos", seeking design-partner agencies of 10–200 officers ([YC](https://www.ycombinator.com/companies/code-four)). A tracker reports a $2.7M seed (Nov 2025) led by AME Cloud Ventures ([FundUp](https://fundup.ai/recently-funded-startups/company/ca0bd8fa808624f29724b8c3d7756ef2a8d731f8236dddccad8ee28c2d09abd6/code-four), unverified). A vendor listing claims 100+ agencies ([Police1](https://www.police1.com/code-four), unverified). Legal experts warn about AI-written reports ([GovTech](https://www.govtech.com/artificial-intelligence/should-idaho-police-use-ai-to-write-reports-from-body-cam-footage)) |
| ValueMate | X25 | [YC](https://www.ycombinator.com/companies/valuemate) · [site](https://valuemate.ai) | 3–5 minute phone LiDAR walkthrough produces a 3D model, floor plan and an appraisal report in the new mandated format (UAD 3.6) | B: appraisers, valuation firms, appraisal management companies, banks | sensing (phone LiDAR; borderline) | Software. Subscription (inferred) | Active, team 2 | Mirror claims 80% faster cycle times "for the valuation firms already on board". $130K announced, aggregator ([startup-seeker](https://startup-seeker.com/company/valuemate~ai)). Product details ([YC launch](https://www.ycombinator.com/launches/Nbs-valuemate-ai-real-estate-appraisals)) |
| NODI Energy | X25 | [YC](https://www.ycombinator.com/companies/nodi-energy) · [site](https://www.nodienergy.com) | Devices at the grid edge measure impedance and spare capacity live; a grid model finds locked capacity so data centres can connect in months (mirror) | B: utilities / distribution operators and large loads | sensing device (borderline) | Not published | Active, team 2 | Not web-checked |
| Aravolta | X25 | [YC](https://www.ycombinator.com/companies/aravolta) · [site](https://www.aravolta.com/) | Data-centre monitoring: a "utility node" onboards assets within an hour and detects hardware failures and hotspots; PUE reports (mirror) | B: data-centre operators | sensing (borderline; mostly software) | Subscription (inferred) | Active, team 4 | Not web-checked |

#### Robotics enablers (hardware components and data)

| Company | Batch | Links | What it does (own words) | Buyer | Category | Model | Status | Funding / traction (sources) |
|---|---|---|---|---|---|---|---|---|
| Proception | W25 | [YC](https://www.ycombinator.com/companies/proception-inc) · [site](https://proception.ai/) | Dexterous 22-degree-of-freedom, tendon-driven robot hand (ProHand) with tactile skin, plus ProGlove, a sensor glove that records human hand data ([YC launch](https://www.ycombinator.com/launches/R78-proception-the-dexterous-robot-hand-we-wish-existed), [Robot Report](https://www.therobotreport.com/proception-takes-hands-first-approach-with-pro-1-robot/)) | B: robotics companies, research labs | enabler (hardware component plus data capture) | Hardware sale | Active, team 10 | $11M seed, Jun 2026, led by First Round with YC and BoxGroup. Tesla's June 2025 trade-secret suit was reportedly settled in June 2026. First units shipping ([TNW](https://thenextweb.com/news/proception-robot-hand-tesla-trade-secret-settlement-seed-round)) |
| Vassar Robotics | X25 | [YC](https://www.ycombinator.com/companies/vassar-robotics) · [site](https://www.vassarrobotics.com) | Gearless robot joints and arms using high-torque transverse-flux motors; pitched for better training data and sim-to-real transfer (mirror) | B: AI research labs, robot developers | enabler (hardware component) | Hardware sale | Active, team 2 | A web search found nothing company-specific |
| Linewise | X25 | [YC](https://www.ycombinator.com/companies/linewise) · [site](https://linewise.io/) | Captures how things are made (first-person factory video plus step-by-step process knowledge) and sells it as training data for AI and robotics models. The YC launch ran under the earlier name "Vision Lab" ([YC launch](https://www.ycombinator.com/launches/Pkt-vision-lab-the-industrial-data-layer-for-robotics)) | B: AI/robotics labs (data buyers); factories (data sources) | enabler (data) | Data sales / licensing (inferred) | Active, team 25 | No round found |
| HABIT Labs | X25 | [YC](https://www.ycombinator.com/companies/habit) · [site](https://habit.inc) | Autonomous research agents for frontier world-model labs (mirror) | B: world-model labs | enabler (weak) | Not published | Active | Not web-checked |

### Inferences
- **Funding signal (inference):** in these batches the money went to **robot components and data** (Proception $11M), **AI on existing cameras or own audio sensors sold to government or enterprise** (Conntour $7M, Enhanced Radar $7M) and a **consumer smart-glasses platform** (Mentra ~$8M). Single-task field robots (Pave, Red Barn, Boost, Revise) show no reported raise beyond standard YC money as of 2026-12-17. Missing news is weak evidence, not proof.
- **Kirana AI** (camera AI for small grocers, including slip-and-fall hazards) was listed as acquired by 2026-12-17, within about 18 months of its batch (acquisition date unknown). That points to a strategic buyer for "edge box on existing CCTV" in retail. Without the acquirer or the price, this could also have been an acqui-hire (inference).

### Gaps
- Most business models and prices are unpublished: Pave, Revise, Boost, Optifye, Kirana, Code Four.
- Red Barn's price per acre was not found. A FarmWise benchmark (~$200/acre) appeared in search summaries, but I could not tie it to a primary source.
- Kirana AI's acquirer and terms are unknown.
- Splash's contracts are unknown; the Axios article returned 403.
- Code Four's funding and agency count come only from trackers and vendor listings.
- Not web-checked: NODI Energy, Aravolta, HABIT Labs, the enabler-design group. Vassar returned nothing.

## Q3. What patterns recur?

### Takeaway
Seven patterns recur:
1. Almost everything is sold to businesses or governments.
2. The fastest-moving wedge is **AI on sensors the buyer already owns** (CCTV, body cams), sometimes with a small edge box.
3. Robot companies pick **one dull, labour-short, measurable task** (weeding, crack sealing, laptop refurbishing, data-centre inspection).
4. Many **avoid building hardware** by using off-the-shelf arms or a robot maker as a channel.
5. A distinct cluster sells **robot training data and hardware for collecting it**.
6. **Surveillance and privacy backlash** is a real risk for camera products.
7. **Mandated paperwork** (police reports, appraisal formats) is a forcing function.

### Cited Findings
- **Buyer mix:** 22 of the 24 kept companies sell to businesses or government. The only consumer products are two smart-glasses companies, Mentra and Pickle. — Q2 tables; [Mentra/Engadget](https://www.engadget.com/wearables/mentras-first-smart-glasses-are-open-source-and-come-with-their-own-app-store-150021126.html), [Pickle/eWeek](https://www.eweek.com/news/pickle-soul-computer-ar-glasses-neuron/)
- **Software on existing sensors ("no rip-and-replace"):**
  - Conntour sells search "on top of existing security camera infrastructure. No new hardware." — [WebProNews](https://www.webpronews.com/the-7-million-bet-that-your-security-cameras-should-work-like-google-search/)
  - Optifye plugs IP cameras into existing CCTV. — [optifye.ai](https://www.optifye.ai)
  - Code Four integrates with existing body cams and evidence systems. — [YC](https://www.ycombinator.com/companies/code-four)
  - Kirana adds an on-site GPU to store cameras. — [YC](https://www.ycombinator.com/companies/kirana-ai)
- **Own cheap hardware to own a data stream:** Enhanced Radar put its own audio hardware at 80 airports and sells insight to airlines. — [Flying](https://www.flyingmag.com/united-airlines-startup-enhanced-radar/)
- **Single-task robots for labour-short jobs:**
  - Red Barn cites 1 in 5 US farm positions unfilled (mirror). — [YC](https://www.ycombinator.com/companies/red-barn-robotics)
  - Pave claims to replace a six-person crew. — [YC launch](https://www.ycombinator.com/launches/MmN-pave-robotics-robots-that-repair-roads)
  - Revise targets manual laptop triage. — [YC launch](https://www.ycombinator.com/launches/MdL-revise-robotics-automated-electronics-refurbishment)
  - Boost cites data-centre staffing shortages (mirror). — [YC](https://www.ycombinator.com/companies/boost-robotics)
- **Robot as a service:** Red Barn deploys its robot for the season after a consultation instead of selling a machine. — [extruct profile](https://www.extruct.ai/hub/redbarnrobotics-com/)
- **Avoid building the robot:**
  - Zeon ships two off-the-shelf arms plus software. — [Fondo](https://fondo.com/blog/zeon-systems-launches-a51e8)
  - Mbodi sells through ABB. — [Robot Report](https://www.therobotreport.com/mbodi-ai-launches-y-combinator-developing-embodied-ai-industrial-robots/)
  - General Trajectory and the Robot Learning Company sell models and control software only. — [YC launch](https://www.ycombinator.com/launches/MyN-general-trajectory-reasoning-models-for-robotics), [YC launch](https://www.ycombinator.com/launches/Nil-trlc-affordable-robotic-workers)
- **Data collection as a business:**
  - Proception's ProGlove captures human hand data. — [YC launch](https://www.ycombinator.com/launches/R78-proception-the-dexterous-robot-hand-we-wish-existed)
  - Linewise turns first-person factory video into training data. — [YC launch](https://www.ycombinator.com/launches/Pkt-vision-lab-the-industrial-data-layer-for-robotics)
  - Vassar pitches its joints to help labs "collect better training data" (mirror). — [YC](https://www.ycombinator.com/companies/vassar-robotics)
- **Data-centre boom riders:**
  - Boost: inspection robots. — [YC](https://www.ycombinator.com/companies/boost-robotics)
  - Aravolta: monitoring. — [YC](https://www.ycombinator.com/companies/aravolta)
  - NODI: grid-capacity sensing for data centres. — [YC](https://www.ycombinator.com/companies/nodi-energy)
- **Government and defence buyers:**
  - Splash builds patrol boats. — [YC](https://www.ycombinator.com/companies/splash-inc)
  - Conntour counts the Singapore government as a paying customer. — [YC launch](https://www.ycombinator.com/launches/Mii-conntour-ask-security-cameras-anything)
  - Code Four sells to police through Carahsoft. — [Carahsoft](https://www.carahsoft.com/code-four)
- **Insurance or penalty framing of ROI:** Boost pitches savings on "insurance premiums and SLA violations" (mirror). — [YC](https://www.ycombinator.com/companies/boost-robotics)
- **Backlash and privacy risk with cameras:**
  - Optifye's worker-monitoring demo drew viral backlash. — [umatechnology](https://umatechnology.org/y-combinator-removes-optifye-ai-promotion-after-backlash-over-number-17-worker-surveillance-demo/)
  - Legal concerns about Code Four-style AI police reports. — [GovTech](https://www.govtech.com/artificial-intelligence/should-idaho-police-use-ai-to-write-reports-from-body-cam-footage)
  - Pickle's privacy scepticism. — [WebProNews](https://www.webpronews.com/pickle-unveils-ai-ar-glasses-soul-computer-with-memory-bubbles)
  - Conntour deliberately avoids facial biometrics. — [WebProNews](https://www.webpronews.com/the-7-million-bet-that-your-security-cameras-should-work-like-google-search/)
- **Mandated documentation as the hook:**
  - ValueMate positions around the new UAD 3.6 appraisal format. — mirror; [YC launch](https://www.ycombinator.com/launches/Nbs-valuemate-ai-real-estate-appraisals)
  - Code Four turns body-cam footage into required incident reports. — [YC](https://www.ycombinator.com/companies/code-four)
- **Delivery channel:** Optifye sends daily production reports over WhatsApp, not only a dashboard. — [optifye.ai](https://www.optifye.ai)

### Inferences
- **(Opinion)** The pattern closest to a two-founder team's means is "AI on sensors the buyer already owns, delivered as a report the buyer already has to produce" (Code Four, ValueMate, Kirana). It avoids hardware cost and has a ready budget line.
- **(Opinion)** Retrofit kits for existing equipment are largely **absent** from these batches. The robot companies build whole machines (Red Barn, Pave, Boost) or arms. That leaves "retrofit existing equipment" (our weed-control retrofit, stove guard, Charge Guard) relatively uncontested among recent YC peers.
- **(Opinion)** Consumer physical AI in these batches was only smart glasses, and Pickle's listing has drifted toward software. That is weak evidence that consumer AI hardware is hard to sustain at YC scale.

### Gaps
- No pricing or unit economics are public for any kept company, so I cannot compare hardware sale vs subscription vs per-outcome on evidence.
- I could not confirm whether Optifye or Kirana supply their own cameras.

## Q4. Overlap with our top-20 ideas (competitors or validation)

### Takeaway
- **Direct overlaps:** Slip Log ↔ Kirana AI (slip-and-fall hazards on existing grocery cameras; since acquired), and weed control ↔ Red Barn Robotics (a whole robot, not a retrofit).
- **Same technology for a different buyer (validation):** kitchen check, Move the Shelf and facility fall detection overlap with Optifye or Conntour.
- **Pattern-level validation only:** Damp Log, Dock Witness, Equipment Ears, Exact Match and Tree Sway.
- **No overlap found:** Grandparent Firewall, pet health, stove guard, Charge Guard, Dose Companion, Pest Map, heat-pump install QA, Departure Check, the livestock barn camera and the laundry robot.

### Cited Findings
- **Slip Log (spill/ice on existing CCTV): direct overlap.**
  - Kirana AI detects "slip-and-fall hazards" plus theft and out-of-stocks on grocery cameras with an on-site GPU, and is listed as Acquired. — [YC](https://www.ycombinator.com/companies/kirana-ai)
  - Conntour supports custom live alerts in plain language (e.g. "Notify me if someone climbs over the wall"), so a general platform could express spill alerts. Its buyers are government and security operations. — mirror, [YC](https://www.ycombinator.com/companies/conntour)
- **Weed-control retrofit: direct overlap in job, different form.** Red Barn sells a whole autonomous weeding robot as a seasonal service. — [YC](https://www.ycombinator.com/companies/red-barn-robotics), [extruct](https://www.extruct.ai/hub/redbarnrobotics-com/)
- **Kitchen check (food-prep vision for fast-food chains): same technology, different buyer.** Optifye monitors SOP and assembly-step compliance and cycle times from existing IP cameras in factories. — [optifye.ai](https://www.optifye.ai)
- **Move the Shelf (warehouse lift-risk cameras): adjacent.**
  - Optifye watches operators on factory lines. — [optifye.ai](https://www.optifye.ai)
  - Kirana flags workplace health and safety issues in stores. — [YC](https://www.ycombinator.com/companies/kirana-ai)
  - Neither targets lifting ergonomics.
- **Facility fall detection (assisted living): adjacent.**
  - Kirana's slip-and-fall hazard detection is about the floor, not the resident. — [YC](https://www.ycombinator.com/companies/kirana-ai)
  - Conntour's plain-language alerts are a general capability. — [YC launch](https://www.ycombinator.com/launches/Mii-conntour-ask-security-cameras-anything)
  - No W25/X25 company targets senior care.
- **Dock Witness (freight-claim cameras at docks): adjacent.**
  - Conntour lets users search past footage and pull counts ("How many pickup trucks entered yesterday?"). — mirror, [YC](https://www.ycombinator.com/companies/conntour)
  - Kirana does theft detection. — [YC](https://www.ycombinator.com/companies/kirana-ai)
  - Neither targets freight claims.
- **Equipment Ears (walk-in cooler failure): pattern match only.**
  - Aravolta detects hardware failures and hotspots for data centres. — [YC](https://www.ycombinator.com/companies/aravolta)
  - Enhanced Radar proves an audio-hardware-plus-AI business. — [Flying](https://www.flyingmag.com/united-airlines-startup-enhanced-radar/)
  - Boost frames ROI as insurance and SLA savings. — [YC](https://www.ycombinator.com/companies/boost-robotics)
- **Damp Log (moisture loggers writing drying logs): pattern match only ("sensor capture to mandated report").**
  - ValueMate: LiDAR walkthrough to a regulator-format appraisal report. — [YC launch](https://www.ycombinator.com/launches/Nbs-valuemate-ai-real-estate-appraisals)
  - Code Four: body-cam footage to a draft police report. — [YC](https://www.ycombinator.com/companies/code-four)
  - No restoration-industry company found.
- **Exact Match (replacement tile/material copies for insurers): adjacent.** ValueMate captures properties as 3D models and floor plans for lenders and appraisers, in the same property/claims world. — [YC launch](https://www.ycombinator.com/launches/Nbs-valuemate-ai-real-estate-appraisals)
- **Tree Sway (vegetation risk for utilities): same buyer, different job.** NODI sells grid-edge sensing to distribution networks. — [YC](https://www.ycombinator.com/companies/nodi-energy)
- **Commercial laundry robot: pattern validation.**
  - Revise automates a repetitive handling and triage task inside a processing facility. — [YC launch](https://www.ycombinator.com/launches/MdL-revise-robotics-automated-electronics-refurbishment)
  - Almond and Mbodi could be platform suppliers (dual-arm robot; teach-by-talking software through ABB). — [YC launch](https://www.ycombinator.com/launches/QlH-axol-a-dual-arm-robot-built-for-ai), [Robot Report](https://www.therobotreport.com/mbodi-ai-launches-y-combinator-developing-embodied-ai-industrial-robots/)
- **No overlap found in W25/X25:** Grandparent Firewall, pet health/litter-box sensor, stove guard, Charge Guard, Dose Companion, Pest Map, heat-pump install QA, Departure Check, livestock barn camera. — [yc-oss mirror](https://github.com/yc-oss/api) scan

### Inferences
- **(Opinion)** Kirana AI is the most important finding for Slip Log. It confirms the "on-site box on existing CCTV for slip hazards" approach is buildable by two people, and that someone acquired it. It also means grocery is now an occupied entry point; differentiate by buyer (insurers, or facility managers of multi-site properties) or by environment (forecourt ice, car parks).
- **(Opinion)** Optifye's backlash is a warning for kitchen check and Move the Shelf. Frame them as safety or food-safety evidence, not worker productivity scoring.
- **(Opinion)** Red Barn validates paid demand for robotic weeding. Our retrofit angle is the differentiator, since no W25/X25 company retrofits existing implements.

### Gaps
- Other YC batches (S24, F24, S25, F25, W26) were out of scope; more competitors may sit there.
- I did not check non-YC competitors.

## Q5. Inspiration: adjacent or untaken ideas from the most interesting companies (all **opinion**)

### Takeaway
The strongest openings for us are:
1. **"Ask your cameras" for one vertical**, e.g. dock and freight-claim search, built on Conntour's pattern.
2. **Sensor-to-mandated-report** products for trades and facilities, built on the Code Four and ValueMate pattern.
3. **Retrofit or service versions** of the single-task robots: a weeding kit for existing cultivators, and crack-mapping cameras for paving contractors.
4. **Own cheap sensors to own a data stream** that can be sold to a second buyer (insurers or service firms), built on Enhanced Radar's pattern.

### Cited Findings
Each idea below is an **opinion**, labelled with the company it builds on; the facts it rests on are cited in Q2–Q4.
1. **Kirana AI → Slip Log for forecourts and multi-site facilities (opinion).** Kirana proved the edge box on store CCTV ([YC](https://www.ycombinator.com/companies/kirana-ai)).
   - *Same tech, different buyer:* fuel-station forecourts (spills, ice), car parks, or a commercial-property insurer who pays for the box to cut slip-and-fall claims.
   - *Same buyer, different job:* independent grocers' cold-chain alarms. This links to Equipment Ears.
2. **Conntour → vertical "ask your cameras" for docks (opinion).** Conntour sells plain-language video search to government ([TechCrunch](https://techcrunch.com/2026/03/26/conntour-raises-7m-from-general-catalyst-yc-to-build-an-ai-search-engine-for-security-video-systems/)).
   - *Untaken:* a freight-claims version for 3PL and dock managers. "Show pallet loading for BOL 1234" plus auto-assembled claim evidence: this is Dock Witness built as software on existing dock cameras, with no new hardware.
3. **Code Four → "footage or sensor data to the report the trade must file" (opinion).** Code Four turns body-cam footage into police reports ([YC](https://www.ycombinator.com/companies/code-four)). The same move applies to:
   - restoration drying logs (Damp Log);
   - heat-pump commissioning or install QA reports;
   - food-safety temperature logs from walk-in probes (Equipment Ears).
   - Also copy its route to market: Code Four sells through a government reseller ([Carahsoft](https://www.carahsoft.com/code-four)).
4. **Enhanced Radar → own cheap sensors, sell the data twice (opinion).** Its audio hardware sits at 80 airports and the insight is sold to airlines ([Flying](https://www.flyingmag.com/united-airlines-startup-enhanced-radar/)).
   - *Analogy:* acoustic and vibration clip-ons on walk-in compressors (Equipment Ears). The first buyer is the restaurant; the second is refrigeration service companies or insurers who want fleet-wide failure data.
5. **Optifye → SOP-adherence vision for kitchens and laundries, framed as compliance (opinion).** Optifye already runs step-compliance vision on existing IP cameras and sends WhatsApp daily reports ([optifye.ai](https://www.optifye.ai)).
   - *Same tech, different buyer:* fast-food kitchens (kitchen check) or commercial laundries.
   - *Lesson:* avoid individual-worker scoring, given the backlash ([umatechnology](https://umatechnology.org/y-combinator-removes-optifye-ai-promotion-after-backlash-over-number-17-worker-surveillance-demo/)).
6. **Red Barn Robotics → retrofit plus service (opinion).** Red Barn sells weeding as a seasonal service with a whole robot ([extruct](https://www.extruct.ai/hub/redbarnrobotics-com/)).
   - *Untaken:* a camera-and-actuator kit for cultivators farmers already own, sold to custom-hire operators who already charge per acre. Lower capital cost and faster coverage.
7. **Pave Robotics → sense before you act (opinion).** Pave builds a crack-sealing robot for paving contractors ([YC launch](https://www.ycombinator.com/launches/MmN-pave-robotics-robots-that-repair-roads)).
   - *Same buyer, different job:* a dash or rear camera on contractor trucks that maps cracks and potholes and turns them into quotes and bids for property managers. Software plus a cheap camera instead of a robot, and possibly a path to robots later.
8. **ValueMate → ride a mandated format change (opinion).** ValueMate's wedge is the forced switch to UAD 3.6 ([YC launch](https://www.ycombinator.com/launches/Nbs-valuemate-ai-real-estate-appraisals)).
   - *For us:* look for upcoming forced documentation changes in our buyers' worlds (restoration standards, insurer claim-photo rules, food-safety traceability). Time Damp Log or Exact Match launches to them. Specific rule dates are not verified here.
9. **Proception / Linewise → trades as a data source for robot labs (opinion).** Robot-data collection is fundable: Proception's ProGlove and $11M seed ([TNW](https://thenextweb.com/news/proception-robot-hand-tesla-trade-secret-settlement-seed-round)); Linewise's first-person factory video ([YC launch](https://www.ycombinator.com/launches/Pkt-vision-lab-the-industrial-data-layer-for-robotics)).
   - *Untaken (two-sided):* give trade contractors (laundry, restoration, HVAC) a head-camera job-documentation product, and license the anonymised first-person task video to robotics labs. This needs consent design.
10. **Boost Robotics / Aravolta → small-site version (opinion).** Boost and Aravolta target large data centres ([YC](https://www.ycombinator.com/companies/boost-robotics), [YC](https://www.ycombinator.com/companies/aravolta)).
    - *Untaken:* thermal and acoustic retrofit sensors for server closets, telecom huts or small colocation sites, sold with Boost's insurance and SLA framing.

### Inferences
- **(Opinion)** Ideas 2, 3 and 5 are the most actionable for two founders: no new hardware, a named budget holder, and validation from a funded YC company in the same pattern.
- **(Opinion)** Ideas 6 and 7 keep the physical-AI edge while avoiding whole-robot capital cost. Both reuse the buyer a YC robot company already found.

### Gaps
- None of these adjacent ideas has been tested with buyers. Each needs the FRAMEWORK.md scorecard before an `ideas/` record is created.
- Regulatory dates for idea 8 (restoration and food-safety documentation changes) were not researched here.
