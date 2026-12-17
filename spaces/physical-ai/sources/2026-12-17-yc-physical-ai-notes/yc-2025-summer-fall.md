# Physical AI startups in YC Summer 2025 (S25) and Fall 2025 (F25)

All web pages below were checked on 2026-12-17. "YC dir mirror" means the candidate JSON pulled from the community mirror of the YC directory ([yc-oss/api](https://github.com/yc-oss/api), fetched 2026-12-17). Opinions and estimates are labelled **(opinion)** or **(estimate)**. Funding numbers from aggregators (FundUp, Neuronfeed, CB Insights, Yespress, TBPN digest) are secondary and marked as such.

## Q1. Which candidates are genuinely physical AI (keep) and which are false positives (drop)?

### Takeaway
Of the 71 keyword-filtered candidates, 34 are physical AI and 2 more are borderline edge-AI enablers. The other 35 are false positives. A scan of the whole directory for the two batches (314 companies) found one company the filter missed: **sotto** (S25), a wearable ring. In total that makes 35 core keeps plus 2 borderline.

### Cited Findings
- Batch sizes in the mirror: Summer 2025 has 168 companies and Fall 2025 has 146. The candidate file holds 71 of these 314 — [YC dir mirror](https://github.com/yc-oss/api)
- **Kept: action robots and machines (17).** Piggy Robotics, Prox, Parametric, Verne Robotics, Physical Turing, Relling, Darwin Robotics, Philon, Flywheel AI (retrofit), Forge Robotics (retrofit), Tornyol, Albacore, Icarus, Perseus Defense, Wardstone, b12 Labs (robotic chemistry lab, borderline), Nox Metals (automated metal service centre, borderline: the page never mentions AI) — [YC dir mirror](https://github.com/yc-oss/api); [Nox Metals YC page](https://www.ycombinator.com/companies/nox-metals)
- **Kept: sensing devices and AI-interpreted sensing (10, including sotto).** Semiotic, Norra, Nexa Labs, Rebulk, Allus AI, OnDeck AI (software on existing cameras), Automax.ai (phone LiDAR, borderline), Blue (AI phone, borderline), Juxta (positioning from inertial sensors), sotto (missed by the filter) — [YC dir mirror](https://github.com/yc-oss/api); [sotto YC page](https://www.ycombinator.com/companies/sotto)
- **Kept: enablers sold to robotics or hardware companies (8).** Efference (stereo cameras for robots), Lightberry (robot "brain" software), Cortex AI (robot and egocentric data), DeepAware AI / Robotics Center of Silicon Valley (robot parts, teleop data, RL environments), Null Labs (defence autonomy simulation), Embedder and BootLoop (firmware agents that flash and test on real hardware), Phases ("AI for the physical world"; no detail anywhere, so the keep is tentative) — [YC dir mirror](https://github.com/yc-oss/api); [Efference YC page](https://www.ycombinator.com/companies/efference); [Phases YC page](https://www.ycombinator.com/companies/phases)
- **Borderline edge-AI enablers (2).** Cactus Compute (on-device models for "phones, wearables, smart home and small robots") and Stellon Labs (tiny models for "smartphones, wearables and embedded systems"; KittenTTS) — [YC dir mirror](https://github.com/yc-oss/api)
- **Dropped (35).** Stormy, Bidflow, Topological, Cyberdesk, DeepGrove, Nori, Magnitude, Panoptive, Riverbank, Flai, Normal, TwentyTwo, Iron Grid, Autosana, F4 Industries, SigmanticAI, Convexia, Locata, Duranium, Luminal, Paloma, Structured AI, MOVEdot, Scoop, SellRaze, SF Tensor, LogosGuard, Helonic, Bravi, Paceline Bio, Anto Biosciences, Axial, Moss, Amika, Zephyr Fusion — [YC dir mirror](https://github.com/yc-oss/api)
- Non-candidates checked and dropped: AirCaps AI (now listed as a speech-to-text API), Lakonia (radio transcription for command and control), Kaigo Health (phone calls plus remote patient monitoring data, software only), NOSO LABS (AI agents for home-service technicians, software), Nautilus (car-wash software), GETASAP (produce logistics) — [YC dir mirror](https://github.com/yc-oss/api)

### Inferences
- **Drop rules used (opinion).**
  - Hardware design and engineering software was dropped: CAD, GD&T, chip RTL, simulation agents, GPU physics kernels, data-centre engineering. Examples are Topological, F4, SigmanticAI, MOVEdot, Axial, Normal and Iron Grid. These are sold to hardware teams but never touch a sensor or machine.
  - Embedder and BootLoop were kept because their agents flash and test firmware on physical boards.
  - Duranium (magnesium and aluminium production) and Zephyr Fusion (fusion in orbit) were dropped as physical but not AI.
  - Nori (an app that reads Apple Health and wearable data) and SellRaze (phone-photo listing app) were dropped as pure apps. Automax was kept as borderline because its product is a LiDAR scan that becomes a compliance document.
- The defence cluster (Albacore, Icarus, Perseus, Wardstone, Null Labs) is in scope but is not a realistic lane for a two-founder civilian team **(opinion)**.

### Gaps
- The mirror's long descriptions are cut short, and some YC companies hide their listings, so a few physical AI companies may be missing.
- I did not check whether AirCaps sold captioning glasses before its current speech-API listing. The directory now shows only the API.
- Phases, Prox and Relling publish almost nothing (see Q2), so their categories are tentative.

## Q2. Profiles of the kept companies

### Takeaway
The cohort is mostly B2B, and most of it is unproven early hardware. The buyer-specific sensing plays have the clearest traction claims: Norra (rental spend cut 70% at its first facilities), Allus (five Fortune 500 manufacturers), Verne (a named deployment set up in 4 days) and Blue (first batch sold out). The largest funding is in defence and in the automated metal supplier: Icarus $25M (reported), Nox $11.5M, Albacore $6.5M, Perseus $6M. Every kept company is listed Active except Nexa Labs, which is listed Acquired.

### Cited Findings

Columns:
- **Buyer:** B = business, C = consumer.
- **Category:** AR = action robot, SD = sensing device or sensing software, RF = retrofit, EN = enabler.
- **Status:** from the YC dir mirror or the YC company page.

#### Most interesting 15 (web-checked)

| Company (batch) | What it does (own words) | Buyer | Cat. | Business model | Status | Funding / traction | Sources |
|---|---|---|---|---|---|---|---|
| Semiotic (F25), [YC](https://www.ycombinator.com/companies/semiotic), [site](http://semiotic.com) | "Lighthouse": a camera fall monitor for seniors. It analyses a 20-second clip, and a second vision model reviews unclear cases. Alerts go to agreed contacts with video and two-way audio. Cameras sit only in shared spaces, with a stick-figure privacy mode. Kit is a Semiotic camera plus a 7-inch clock device. Also building a bedside companion. | B: assisted-living owners and care teams. C: families | SD | Facility quote covering hardware, installation, service and support; prices not public. Individual-home "device and plan" pricing mentioned but not listed (estimate: hardware plus subscription) | Active | No traction, customers or amounts disclosed; "Backed by Y Combinator" and "leading investors". Team of 2 | [YC page](https://www.ycombinator.com/companies/semiotic); [semiotic.com](https://semiotic.com) |
| Norra (F25), [YC](https://www.ycombinator.com/companies/norra), [site](https://www.norra.io) | Custom hardware trackers tag every bed, wheelchair and oxygen concentrator in a skilled-nursing facility. An AI layer adds maintenance reminders, automated purchasing and utilisation insight. | B: skilled-nursing facility operators and executives | SD | Not stated (estimate: per-facility SaaS with tracker hardware) | Active | "We've cut our first facilities' rental spend by 70%". Claims equipment issues cost each facility "over $100K and 1,000 hours of staff time per year". FundUp lists a $500K seed, but that page mixes in another company, so treat it as unreliable | [YC launch](https://www.ycombinator.com/launches/Onb-norra-the-ai-equipment-operations-platform-for-nursing-facilites); [fundup](https://fundup.ai/recently-funded-startups/company/eb8af7e9f0249971b87585238a532aefd9809b42710c4bcef4d07dc76be10f3a/norra) |
| Nexa Labs (S25), [YC](https://www.ycombinator.com/companies/nexa-labs), [site](https://nexa.farm/) | Microchip implanted under the skin of a cow's ear. It reads temperature, heart rate, blood oxygen, activity and GPS, and an AI health engine flags disease early (e.g. mastitis, pneumonia) and detects heat. | B: dairy and cattle farmers | SD | Not stated. Claims "up to 70% cheaper than current solutions" (estimate: device plus subscription) | **Acquired** (acquirer not named) | Dairy pilot programme. A sponsored AgProud piece (5 Nov 2025) announced launch and first deployments | [YC page](https://www.ycombinator.com/companies/nexa-labs); [AgProud](https://www.agproud.com/articles/62449-nexa-labs-announces-first-implantable-cattle-monitoring-system-and-ai-powered-dairy-insights-accessible-for-all) |
| Tornyol (F25), [YC](https://www.ycombinator.com/companies/tornyol), [site](https://tornyol.com/) | Autonomous 40 g micro-drone. Sonar and a microphone array pick out a mosquito's wingbeat Doppler signature, then the drone rams it. About 5-minute flights, then it returns to a base station. | C: households (pre-orders). Stated long-term aim is city-scale mosquito control | AR | Hardware sale. $100 refundable deposit; US shipping targeted for 2027; prototype costs about $1,100 | Active | First announced kill was a moth in a curtained test area. No shipped units | [TechRadar pre-order](https://techradar.com/cameras/drones/a-mosquito-hunting-killer-drone-is-available-for-preorder-and-i-have-questions); [TechRadar cost](https://techradar.com/pro/ex-mbda-engineer-builds-usd1-100-40g-ai-micro-drone-using-amd-phased-array-sonar-for-yc-backed-startup-tornyol-to-eradicate-mosquitoes-currently-restricted-to-3-minute-flights); [DroneXL](https://dronexl.co/2026/07/18/tornyol-40-gram-drone-hunts-mosquitoes-sonar/) |
| Flywheel AI (S25), [YC](https://ycombinator.com/companies/flywheel-ai), [site](https://useflywheel.ai/) | Kit that works on any make of excavator and lets an operator drive it remotely from a laptop and joysticks. The sessions are logged as training data for autonomy ("Waymo for excavators"). | B: construction contractors | RF | Not stated (estimate: kit plus remote-operation service) | Active | $500K round led by YC; date and stage conflict between aggregators. The public record shows teleoperation only, with no autonomous commercial work | [FundUp](https://fundup.ai/recently-funded-startups/company/9cae2d35b37f0a12a029334b5370eb6bfe123b93cf8a3631c285c5311b69730d/flywheel-ai); [Launch HN](https://hn.svelte.dev/item/45362914); [Runtimewire](https://runtimewire.com/article/flywheel-ai-remote-excavators-founder-spotlight) |
| Verne Robotics (S25), [YC](https://www.ycombinator.com/companies/verne-robotics), [site](https://vernerobotics.com/) | "Nemo3" two-armed robot (2.5 ft reach, 4 lb payload). The AI splits about 30 minutes of teleoperation into skills, each learned by a diffusion model. | B: meal-kit assembly, consumer-goods kitting, warehousing, biotech | AR | **Pay by the hour** instead of upfront capital spend | Active | ABClonal automated vial packing "just 4 days" after unpacking. An unnamed biotech unicorn uses it in production | [YC page](https://www.ycombinator.com/companies/verne-robotics) |
| Parametric (F25), [YC](https://www.ycombinator.com/companies/parametric), [site](https://parametric.company/) | Wheeled robot with two arms that learns each customer's own standard (e.g. packing boxes in a set order, folding towels a particular way). Customer feedback plus a judge model drive RL fine-tuning, with "less than an hour of data" per new behaviour. Pitches "autonomous physical businesses". | B: long-tail operations | AR | Not stated | Active | "live with real customers today"; no names | [YC page](https://www.ycombinator.com/companies/parametric) |
| OnDeck AI (S25), [YC](https://ycombinator.com/companies/ondeck-ai), [site](https://www.ondeckai.com) | "Perception-0" vision-language model: plain-language search for objects, behaviours or events in any footage, with no training. | B: defence, ports, offshore oil and gas, robotics, conservation | SD (software on existing cameras) / EN | Not stated (estimate: platform licence or API) | Active | Singapore military pilot worth $160K, searching footage from autonomous vessels. Started out counting fish | [CDL profile](https://creativedestructionlab.com/companies/ondeck-fisheries-ai-inc/); [Yespress](https://yespress.io/ondeck-ai-yc-s25); [YC launch](https://www.ycombinator.com/launches/OEm-ondeck-ai-analyze-any-video-without-training-a-model) |
| Allus AI (F25), [YC](https://www.ycombinator.com/companies/allus-ai), [site](https://allus.ai) | 1B-parameter vision foundation model for factory defect detection and process monitoring. An agent is set up per use case from a few reference examples. Camera hardware not specified. | B: manufacturers (electronics, automotive, food and beverage, consumer goods, materials) | SD | Not stated | Active | Deployed at "five global fortune 500 manufacturers" in three months. Claims >99.95% defect-detection accuracy | [YC page](https://www.ycombinator.com/companies/allus-ai) |
| Rebulk (S25), [YC](https://ycombinator.com/companies/rebulk), [site](https://www.rebulk.com) | Cameras, LiDAR and computer vision measure bulk piles (feed, sand, biomass), alongside AI-native software for rail and transload operations. | B: railroads, transload terminals, bulk truckers, plants, commodity merchants | SD | Not stated (estimate: SaaS plus sensors) | Active | Pilots with Cargill and Charm Industrial for biomass tracking (secondary source) | [YC launch](https://www.ycombinator.com/launches/Nzn-rebulk-accurately-measure-and-monitor-bulk-inventory); [Yespress](https://yespress.io/rebulk-yc-s25) |
| Darwin Robotics (F25), [YC](https://www.ycombinator.com/companies/darwin-robotics), [site](https://darwinrobotics.ai) | General-purpose robot technicians for data-centre assembly, commissioning and maintenance. They learn from human demonstrations. | B: data-centre operators and builders | AR | Not stated | Active | $3.6M pre-seed led by Link Ventures. First deployments targeted for early 2027; no live deployments documented | [Runtimewire](https://runtimewire.com/article/darwin-robotics-raises-3-6m-preseed-robot-technicians-data-centers); [Dealroom](https://dealroom.co/news/170585-darwin-raises-3-6m-pre-seed-to-put-robots-inside-ai-data-centers/) |
| Physical Turing (S25), [YC](https://www.ycombinator.com/companies/physical-turing), [site](https://physicalturing.ai/) | Calls itself a "neo robot deployer" whose deployments generate its training data. Starting with industrial inspection and security. In Dec 2026 it began a robot-dog testing programme at Industry City, Brooklyn (3D maps, inspection reports, flagging construction errors). | B: industrial inspection and security; construction | AR | Not stated (estimate: robots as a service) | Active | No funding disclosed. Its YC page also carries a launch for "Riff", a music-editing product by the same founders | [YC page](https://www.ycombinator.com/companies/physical-turing); [Robotics & Automation News](https://roboticsandautomationnews.com/2026/12/10/physical-turing-puts-robot-dogs-through-intensive-training-ahead-of-construction-site-operations/108066/) |
| Piggy Robotics (F25), [YC](https://ycombinator.com/companies/piggy-robotics), [site](https://piggyrobotics.com) | Humanoid for household chores. Artificial muscles (braided-fibre tubes driven by one pump) replace motors so it can be mass-produced. | C: households | AR | Hardware sale "at iPhone prices" | Active | Company claims a full prototype with 22-DoF hands built for "less than $1000". No independent check | [YC launch](https://www.ycombinator.com/launches/OTM-piggy-robotics-humanoid-robots-that-do-your-chores-at-iphone-prices) |
| Blue (S25), [YC](https://www.ycombinator.com/companies/blue), [site](https://heyblue.com/) | AI "chief of staff" phone: a Pixel 10 Pro running Blue's own OS, which triages notifications and messages and drafts replies. Its own hardware is planned. | C: iPhone switchers | SD (consumer device, borderline) | Hardware sale at $1,299, or $0 with an iPhone trade-in, including 3 months of unlimited use. $100 deposit for its own hardware (target Q3 2027) | Active | "sold out our first batch at YC's Alumni Demo Day"; switched 10 people from iPhone | [YC page](https://www.ycombinator.com/companies/blue) |
| sotto (S25, missed by filter), [YC](https://www.ycombinator.com/companies/sotto), [site](https://sottoring.com) | Ring you whisper to; the text is typed wherever the Mac cursor is. Also tracks heart rate, SpO2, temperature, sleep, HRV and steps. Open SDK. | C: AI-heavy knowledge workers. B: team orders | SD | Hardware sale; ships within a week | Active | "Founders at a dozen YC companies already use it"; several companies ordered for whole teams. Team of 1, based in Shenzhen | [YC page](https://www.ycombinator.com/companies/sotto) |

#### Remaining kept companies (lighter check)

| Company (batch) | What it does | Buyer | Cat. | Business model | Status | Funding / traction | Sources |
|---|---|---|---|---|---|---|---|
| Forge Robotics (F25), [YC](https://www.ycombinator.com/companies/forge-robotics) | Vision system mounted on the robot builds a sub-mm 3D map, finds weld seams and drives existing "dumb, human-programmed" welding arms. Plans modular fabrication cells later. | B: metal fabricators, OEMs, Tier 1 suppliers | RF / AR | Not stated | Active | Taking pilot customers; none named | [YC page](https://www.ycombinator.com/companies/forge-robotics) |
| Efference (F25), [YC](https://www.ycombinator.com/companies/efference) | Stereo cameras for robots: learned depth with wrappers for RealSense and ZED, then its own hardware. Claims 10–100x lower autonomy sensor cost. | B: robot, AV, drone and humanoid makers | EN | Pre-orders (hardware) plus model wrappers | Active | Pre-orders; team of 12 | [YC page](https://www.ycombinator.com/companies/efference) |
| Lightberry (F25), [YC](https://ycombinator.com/companies/lightberry) | Voice, social and "act" brain for robots; works on upfitted Unitree G1s | B: robot makers and their buyers | EN | Software bundled with robots | Active | Reported deal (Dec 2025) to sell its software bundled with Unitree robots in the US. A Lightberry-powered Unitree robot MC'd YC Demo Day | [TBPN digest](https://tbpn-digest.vercel.app/story/2025-12-03/ali-attar-on-lightberrys-natural-language-os-for-humanoid-robots-and-a-just-closed-deal-with-unitree); [YC launch](https://www.ycombinator.com/launches/Okr-lightberry-robots-with-soul) |
| Cortex AI (F25), [YC](https://ycombinator.com/companies/cortex-ai) | Egocentric video and robot trajectories captured in real workplaces, plus human-in-the-loop evals. Runs a marketplace that pays workplaces to host capture sessions. | B: frontier robotics labs | EN | Data sales | Active | CB Insights reports $6.5M total (aggregator) | [YC page](https://ycombinator.com/companies/cortex-ai); [CB Insights](https://www.cbinsights.com/company/cortexai) |
| DeepAware AI / Robotics Center of Silicon Valley (S25), [YC](https://www.ycombinator.com/companies/deepaware-ai-robotics-center-of-silicon-valley) | Robots and robot parts with 48–72 h delivery or SF pickup, plus teleop data collection, RL environments and deployment help | B: AI labs, industrial ops, researchers | EN | Hardware resale plus services | Active | Not checked | [YC dir mirror](https://github.com/yc-oss/api) |
| Null Labs (F25), [YC](https://www.ycombinator.com/companies/null-labs) | Simulation to train and validate autonomous defence systems | B: defence companies | EN | Not stated | Active | None | [YC page](https://www.ycombinator.com/companies/null-labs) |
| Embedder (S25), [YC](https://ycombinator.com/companies/embedder) | Agent writes firmware, then builds, flashes and tests it on real hardware | B: hardware and embedded teams | EN | Not stated (estimate: SaaS) | Active | $500–550K seed (aggregators, unverified). Nominated for Embedded Award 2026 | [Neuronfeed](https://neuronfeed.com/startups/embedder); [Embedded Computing](https://embeddedcomputing.com/technology/ai-machine-learning/ai-logic-devices-worload-acceleration/embedder-v031-ai-powered-firmware-engineering-platform-nominated-for-embedded-award-2026-in-the-startup-category) |
| BootLoop (S25), [YC](https://www.ycombinator.com/companies/bootloop) | Firmware agent that reads datasheets and schematics and tests on the customer's hardware | B: hardware teams | EN | Not stated | Active | Not checked | [YC dir mirror](https://github.com/yc-oss/api) |
| Automax.ai (F25), [YC](https://www.ycombinator.com/companies/automax-ai) | Certified inspector scans the property with a mobile app; LiDAR and computer vision pull out 150+ attributes; AI produces a Fannie Mae / Freddie Mac compliant appraisal in under 20 minutes | B: mortgage lenders | SD (phone LiDAR, borderline) | Per-appraisal service, apparently sold direct to lenders (secondary analysis) | Active | Not disclosed | [YC launch](https://www.ycombinator.com/launches/Oq3-automax-ai-powered-property-appraisals-in-minutes); [YC dir mirror](https://github.com/yc-oss/api) |
| Juxta (S25), [YC](https://ycombinator.com/companies/juxta) | Software-only "Universal Positioning System": inertial sensors plus ML for sub-metre location with no new hardware | B: defence, robotics (RC Mowers partnership) | EN / SD | Not stated | Active | Conflicting reports: $5M raise and $150K revenue in 6 weeks (TBPN digest) vs a $500K seed (FundUp) | [Villpress](https://villpress.com/?p=5831); [TBPN digest](https://tbpn-digest.vercel.app/story/2025-09-10/juxta-raises-5m-for-gps-alternative-indooroutdoor-positioning-system-150k-revenue-in-6-weeks); [FundUp](https://fundup.ai/recently-funded-startups/company/936da10b0353f9f222cb92f4fb0464e8a4771b3e3c00cf856292e9b326aa8d40/juxta) |
| Albacore Inc. (S25), [YC](https://ycombinator.com/companies/albacore-inc) | "Ghostfin" long-range autonomous drone submarine | B: US Navy and military | AR | Government procurement | Active | $6.5M seed (Oct 2025) led by Outlander VC; US Navy contract for Ghostfin (Aug 2026) | [Tectonic](https://www.tectonicdefense.com/exclusive-yc-backed-albacore-swims-into-6-5m-seed-round/); [Defense Post](https://thedefensepost.com/2026/08/27/us-subsea-drones-albacore/) |
| Icarus (F25), [YC](https://www.ycombinator.com/companies/icarus) | Autonomous solar-powered aircraft flying at 60,000 ft for ISR and communications ("modern-day U2") | B: military | AR | Government procurement | Active | Reported $25M across pre-seed and seed (Boost VC, Initialized). CB Insights shows only $500K, a conflict | [Dealroom](https://dealroom.co/news/176475-icarus-raises-25m-for-solar-powered-modern-day-u-2-spy-drone/); [CB Insights](https://www.cbinsights.com/company/icarusone) |
| Perseus Defense (S25), [YC](https://ycombinator.com/companies/perseus-defense) | Man-portable, mass-produced counter-drone micro-missile | B: DoD and DHS | AR | Government procurement; about $10K per shot (reported) | Active | $6M seed | [Tectonic](https://www.tectonicdefense.com/exclusive-yc-backed-perseus-defense-closes-6m-seed-round/); [TBPN digest](https://tbpn-digest.vercel.app/story/2025-09-10/perseus-defense-builds-10k-counter-drone-missiles-to-fill-gap-between-patriot-and-short-range-systems) |
| Wardstone (F25), [YC](https://www.ycombinator.com/companies/wardstone) | Low-cost modular interceptor for air and missile defence | B: military | AR (borderline) | Government procurement | Active | Not checked | [YC dir mirror](https://github.com/yc-oss/api) |
| Nox Metals (S25), [YC](https://www.ycombinator.com/companies/nox-metals) | Vertically integrated automated metal service centres: "Robots pick, cut, package, and label"; quotes turn directly into jobs; aluminium plate now | B: job shops, OEMs, Tier 1–3 suppliers, aerospace and defence | AR (borderline; no AI mentioned) | Sells metal direct (cuts out brokers) | Active | $11.5M seed (news item dated 14 Jun 2026); team of 85 | [YC page](https://www.ycombinator.com/companies/nox-metals) |
| b12 Labs (S25), [YC](https://www.ycombinator.com/companies/b12-labs) | Makes hard-to-synthesise molecules with an AI agent driving a robotic lab | B: pharma and biotech | AR (lab automation, borderline) | Per-molecule service (estimate) | Active | Not checked | [YC dir mirror](https://github.com/yc-oss/api) |
| Relling (S25), [YC](https://www.ycombinator.com/companies/relling) | "deploying the first billion robots for manufacturing". Job ads cover robot learning, perception and "Partnerships Lead, Specialty Manufacturing" | B: specialty manufacturers (inferred from job ads) | AR | Not stated | Active | None disclosed | [YC page](https://www.ycombinator.com/companies/relling) |
| Prox (F25), [YC](https://www.ycombinator.com/companies/prox) | "Robotics deployment for critical industries"; no further detail; Hawthorne, CA | B | AR (deployer) | Not stated | Active | None | [YC page](https://www.ycombinator.com/companies/prox) |
| Philon (F25), [YC](https://www.ycombinator.com/companies/philon) | Open-source general-purpose robots. The page also lists a "Spatial AI" launch with the SEA egocentric dataset on Hugging Face | Unclear | AR / EN | Not stated | Active | None | [YC page](https://www.ycombinator.com/companies/philon) |
| Phases (S25), [YC](https://www.ycombinator.com/companies/phases) | "AI for the physical world"; nothing more | Unclear | Unknown | Not stated | Active | None | [YC page](https://www.ycombinator.com/companies/phases) |
| Cactus Compute (S25), Stellon Labs (S25) | On-device or tiny models for phones, wearables, embedded systems and small robots | B: device and app makers | EN (borderline) | Open source plus (estimate) commercial licence | Active | Stellon says KittenTTS got 8K GitHub stars in 2 weeks | [YC dir mirror](https://github.com/yc-oss/api) |

### Inferences
- Pricing is almost never public for B2B sensing (Semiotic, Norra, Nexa, Allus and Rebulk all hide it). Consumer hardware openly publishes deposits and prices (Tornyol $100, Blue $1,299 / $100, Piggy "iPhone prices") **(opinion)**.
- Several companies are two- or three-person teams shipping hardware into a regulated or traditional vertical: Semiotic (2), Norra (3), Nexa (3), Flywheel (2), Physical Turing (2). The founder-count bar for vertical sensing is low **(opinion)**.

### Gaps
- I found no public pricing for Semiotic, Norra, Nexa, Allus, Rebulk, OnDeck or Verne.
- Nexa Labs' acquirer is not named anywhere I found.
- Darwin's raise date is "a November blog post" per the sources; the year is not confirmed in the snippets (probably 2025).
- Funding for Juxta, Icarus, Flywheel, Embedder and Cortex rests on aggregators that conflict.
- Not web-checked: DeepAware, BootLoop, Wardstone, b12 Labs, Cactus, Stellon.

## Q3. Recurring patterns (buyers, wedges, business models)

### Takeaway
Six patterns repeat across the batches:
1. Robots paid per hour or per outcome, where every deployment also produces training data.
2. Retrofits that make machines customers already own autonomous or AI-capable.
3. Data and simulation sold to robotics labs.
4. Cheap-by-design hardware.
5. Vertical sensing whose output is a compliance or operations record for one regulated buyer (senior care, dairy, factories, appraisal).
6. A large defence cluster.

### Cited Findings
- **Deployment as data flywheel and robots as labour.**
  - Verne charges "by the hour instead of large capital expenditures" — [Verne YC](https://www.ycombinator.com/companies/verne-robotics)
  - Physical Turing says "every deployment produces the real-world data we use to train our own intelligence" — [YC dir mirror](https://github.com/yc-oss/api)
  - Flywheel's teleop sessions become autonomy training data — [Launch HN](https://hn.svelte.dev/item/45362914)
  - Parametric sells "autonomous physical businesses" and learns each customer's standards — [Parametric YC](https://www.ycombinator.com/companies/parametric)
- **Retrofit existing equipment.**
  - Flywheel's kit works on any make of excavator — [FundUp](https://fundup.ai/recently-funded-startups/company/9cae2d35b37f0a12a029334b5370eb6bfe123b93cf8a3631c285c5311b69730d/flywheel-ai)
  - Forge turns existing human-programmed welding arms autonomous — [Forge YC](https://www.ycombinator.com/companies/forge-robotics)
  - Efference ships wrappers for RealSense and ZED cameras — [Efference YC](https://www.ycombinator.com/companies/efference)
  - Lightberry upfits Unitree G1s — [Lightberry job listing](https://www.ycombinator.com/companies/lightberry/jobs/zMM4MQ4-robotics-engineer)
  - OnDeck works on "any footage" — [YC dir mirror](https://github.com/yc-oss/api)
  - Juxta needs "no new hardware" — [Villpress](https://villpress.com/?p=5831)
- **Picks and shovels for robotics labs.**
  - Cortex AI pays workplaces to host capture sessions — [Cortex YC](https://ycombinator.com/companies/cortex-ai)
  - DeepAware sells robots, parts and teleop data — [YC dir mirror](https://github.com/yc-oss/api)
  - Philon/Spatial AI published the SEA egocentric dataset — [Philon YC](https://www.ycombinator.com/companies/philon)
  - Null Labs sells simulation — [Null Labs YC](https://www.ycombinator.com/companies/null-labs)
- **Cheap by unconventional design.**
  - Piggy: artificial muscles; claims a prototype under $1,000 — [Piggy launch](https://www.ycombinator.com/launches/OTM-piggy-robotics-humanoid-robots-that-do-your-chores-at-iphone-prices)
  - Tornyol: a toy drone plus phone microphones and parking sensors — [YC dir mirror](https://github.com/yc-oss/api)
  - Efference: claims 10–100x cheaper autonomy sensing — [Efference YC](https://www.ycombinator.com/companies/efference)
  - Perseus: about $10K per shot — [TBPN digest](https://tbpn-digest.vercel.app/story/2025-09-10/perseus-defense-builds-10k-counter-drone-missiles-to-fill-gap-between-patriot-and-short-range-systems)
- **Vertical sensing that writes the record.**
  - Automax output is a Fannie Mae / Freddie Mac compliant appraisal — [YC dir mirror](https://github.com/yc-oss/api)
  - Norra targets failed audits, missed repairs and over-purchasing — [Norra launch](https://www.ycombinator.com/launches/Onb-norra-the-ai-equipment-operations-platform-for-nursing-facilites)
  - Rebulk replaces "spreadsheets, paperwork, manual data entry" — [YC dir mirror](https://github.com/yc-oss/api)
  - Nexa turns implant data into disease and heat alerts for dairies — [Nexa YC](https://www.ycombinator.com/companies/nexa-labs)
- **Senior and post-acute care as a buyer.** Semiotic (assisted living) and Norra (skilled nursing) — [Semiotic](https://semiotic.com); [Norra launch](https://www.ycombinator.com/launches/Onb-norra-the-ai-equipment-operations-platform-for-nursing-facilites)
- **Data centres as a buyer of physical labour.** Darwin says AI buildouts outpace the supply of technicians — [Runtimewire](https://runtimewire.com/article/darwin-robotics-raises-3-6m-preseed-robot-technicians-data-centers)
- **Consumer hardware uses deposits and pre-orders to test demand.** Tornyol takes a $100 deposit — [TechRadar](https://techradar.com/cameras/drones/a-mosquito-hunting-killer-drone-is-available-for-preorder-and-i-have-questions). Blue takes a $100 deposit and sold out its first batch — [Blue YC](https://www.ycombinator.com/companies/blue). Efference takes pre-orders — [Efference YC](https://www.ycombinator.com/companies/efference)
- **Defence is the best-funded cluster.**
  - Albacore: $6.5M seed and a Navy contract — [Tectonic](https://www.tectonicdefense.com/exclusive-yc-backed-albacore-swims-into-6-5m-seed-round/); [Defense Post](https://thedefensepost.com/2026/08/27/us-subsea-drones-albacore/)
  - Perseus: $6M — [Tectonic](https://www.tectonicdefense.com/exclusive-yc-backed-perseus-defense-closes-6m-seed-round/)
  - Icarus: $25M reported — [Dealroom](https://dealroom.co/news/176475-icarus-raises-25m-for-solar-powered-modern-day-u-2-spy-drone/)

### Inferences
- A pure sensing company with a two-person team and an existing-camera or tracker wedge (Semiotic, Norra, OnDeck) can get into YC without building novel hardware. Robotics companies, by contrast, lean on general-purpose ambition plus a narrow first task **(opinion)**.
- Sensing companies make money from the workflow record, alert or compliance artefact, not from the model. OnDeck-style zero-shot VLMs are making detection a commodity layer **(opinion)**.
- Few consumer plays exist (Piggy, Tornyol, Blue, sotto), and all are pre-revenue or early. B2B verticals dominate **(opinion)**.

### Gaps
- Few companies state their business model, so the split between hardware sale, hardware-as-a-service and SaaS is mostly my estimate.
- There is no churn or unit-economics data for any company.

## Q4. Overlap with our top-20 ideas (competitors or validation)

### Takeaway
There is one direct competitor: **Semiotic** against our facility fall detection idea. Three strong adjacent validations stand out: Parametric and Verne for the commercial laundry robot, Nexa Labs for the livestock barn camera, and Norra for Departure Check and equipment tracking. OnDeck AI is a possible supplier, or a horizontal competitor, for Slip Log, Dock Witness and Move the Shelf. Nine ideas have no overlap in these batches: Damp Log, Equipment Ears, Heat-pump QA, Grandparent Firewall, Pet health, Stove guard, Tree Sway, Charge Guard and Dose Companion.

### Cited Findings
- **Facility fall detection: direct competitor.** Semiotic Lighthouse sells to "Assisted-living owners and care teams seeking additional visibility between rounds". It uses its own camera plus a 7-inch clock device, a privacy stick-figure mode, and a second model for unclear cases — [semiotic.com](https://semiotic.com); [Semiotic YC](https://www.ycombinator.com/companies/semiotic). Incumbent context: SafelyYou reportedly raised a $43M Series C in 2025 (aggregator) — [Yespress](https://yespress.io/safelyyou)
- **Commercial laundry robot: validation and a likely competitor.** Parametric's example tasks include "folding towels a particular way", on a wheeled two-armed robot — [Parametric YC](https://www.ycombinator.com/companies/parametric). Verne charges per hour for two-armed kitting and packing robots — [Verne YC](https://www.ycombinator.com/companies/verne-robotics)
- **Livestock barn camera: validation of the buyer (dairy) and an exit.** Nexa Labs (ear implant, disease and heat detection, dairy pilots) is listed as Acquired — [Nexa YC](https://www.ycombinator.com/companies/nexa-labs); [AgProud](https://www.agproud.com/articles/62449-nexa-labs-announces-first-implantable-cattle-monitoring-system-and-ai-powered-dairy-insights-accessible-for-all)
- **Departure Check (van stock): validation of the asset-tracking wedge, different buyer.** Norra tracks every bed, wheelchair and oxygen concentrator with custom hardware and claims a 70% rental-spend cut — [Norra launch](https://www.ycombinator.com/launches/Onb-norra-the-ai-equipment-operations-platform-for-nursing-facilites)
- **Slip Log, Dock Witness, Move the Shelf, kitchen check: horizontal vision layers.**
  - OnDeck finds "any object, behavior or event, in any footage, without needing to train a model" — [YC dir mirror](https://github.com/yc-oss/api)
  - Allus does defect and process monitoring, with food and beverage among its target industries — [Allus YC](https://www.ycombinator.com/companies/allus-ai)
  - Out of batch: transload (YC P26) measures less-than-truckload freight from existing security cameras, which is close to Dock Witness — [Launch HN via search](https://hn.nuxt.dev/item/48463273)
- **Dock Witness: adjacent buyer.** Rebulk uses cameras and LiDAR at transload terminals and bulk yards — [Rebulk launch](https://www.ycombinator.com/launches/Nzn-rebulk-accurately-measure-and-monitor-bulk-inventory)
- **Weed-control retrofit: same retrofit pattern, different machine.** Flywheel (excavators) — [FundUp](https://fundup.ai/recently-funded-startups/company/9cae2d35b37f0a12a029334b5370eb6bfe123b93cf8a3631c285c5311b69730d/flywheel-ai); Forge (welding arms) — [Forge YC](https://www.ycombinator.com/companies/forge-robotics)
- **Pest Map: adjacent, not competing.** Tornyol kills mosquitoes with drones and sells to consumers; it does not monitor for pest-control operators — [TechRadar](https://techradar.com/cameras/drones/a-mosquito-hunting-killer-drone-is-available-for-preorder-and-i-have-questions)
- **Exact Match and Damp Log: adjacent capture pattern.** Automax uses phone LiDAR and computer vision to extract 150+ attributes into a compliant report for lenders — [Automax launch](https://www.ycombinator.com/launches/Oq3-automax-ai-powered-property-appraisals-in-minutes)
- **Heat-pump install QA: adjacent buyer only.** Stormy (office software for HVAC and other service shops) and NOSO LABS (AI for home-service technicians) are software and were dropped — [YC dir mirror](https://github.com/yc-oss/api)

### Inferences
- Facility fall detection now faces a YC-backed two-person startup plus a well-funded incumbent (SafelyYou). Differentiation would need a different buyer or job (see Q5) **(opinion)**.
- Laundry folding is on Parametric's example list. A general-purpose robot company could take the vertical, but a laundry-specific product with laundry-operator distribution may still win on focus **(opinion)**.
- The Nexa acquisition, with its acquirer unknown, is weak but positive evidence that animal-health incumbents buy livestock-sensing startups early **(opinion)**.
- No company in these batches targets insurers as a buyer (water damage, pet health, Exact Match, Charge Guard). That is unclaimed space in this YC cohort **(opinion)**.

### Gaps
- I could not confirm SafelyYou's figures from a primary source.
- I did not search other batches (W25, X25/Spring 2025, W26) for competitors to the nine ideas with no overlap here.

## Q5. Inspiration: adjacent or untaken ideas suggested by the most interesting companies (all opinion)

### Takeaway
The strongest prompts are:
- Selling to Semiotic's and Norra's buyers a job they don't cover.
- Using OnDeck-style zero-shot vision as a supplier, not a moat.
- Reusing Tornyol's acoustic insect detection for monitoring, not killing.
- Pairing Damp Log with Norra-style equipment tracking for restorers.
- Copying Blue's "custom OS on a stock phone" for a scam-proof senior phone.

### Cited Findings
- Facts behind each idea are cited in Q2 to Q4. This section is opinion only, so there are no new web claims.

### Inferences
1. **Semiotic → same buyer, different job (opinion).** Assisted-living operators still need incident documentation after a fall, plus night-round verification for state surveys. A "post-fall incident report + rounds log" product could sit beside, or integrate with, detection vendors instead of competing on detection. A different buyer for the same tech: home-care agencies or long-term-care insurers.
2. **Norra → same tech, different buyer (opinion).** Tracker plus AI equipment management fits water-damage restorers, who lose and under-bill dehumidifiers and air movers on job sites. That combines our Damp Log (drying logs) with equipment location and billable-days tracking. It is the same "rental spend / leakage" pitch Norra uses. The same idea also strengthens Departure Check for trade contractors.
3. **OnDeck AI / Allus → build the workflow, buy the model (opinion).** If zero-shot vision on existing cameras is now available as a product, Slip Log, Dock Witness, Move the Shelf and kitchen check should compete on the buyer-specific artefact: insurance claims packets, freight-claim evidence bundles, OSHA logs. A vision model alone is not a moat. Possible move: pilot on OnDeck's API.
4. **Tornyol → same sensing, different buyer (opinion).** Its wingbeat Doppler and microphone-array detection could become a fixed acoustic insect counter sold to mosquito-abatement districts or pest-control operators (an extension of Pest Map). Monitoring hardware is cheaper and regulatorily simpler than a killing drone.
5. **Nexa Labs → same buyer, non-invasive modality (opinion).** Dairies pay for early mastitis and heat detection. An implant faces vet and regulatory friction, so a barn camera or collar version for smaller herds, or for swine and poultry, is the adjacent untaken slot. Nexa's acquisition hints at an exit path through animal-health incumbents.
6. **Parametric / Verne → per-hour robot for one narrow vertical (opinion).** Our commercial laundry robot should copy Verne's pay-by-the-hour model and quick setup ("4 days"), and focus only on hospitality or healthcare linen. Alternative without robotics: retrofit sensing on existing commercial washers and dryers (failure prediction, cycle verification), in the spirit of Equipment Ears.
7. **Flywheel / Forge → retrofit-first, autonomy-later (opinion).** For the weed-control retrofit, start by adding vision-guided spot spraying to the farmer's existing sprayer (Forge's "make the dumb machine smart"), not a new robot. Log every pass as data, like Flywheel.
8. **Automax → phone LiDAR to a compliance document for a regulated buyer (opinion).** The same capture tech applied to insurance claims (room scans that also feed a matching-material spec, i.e. Exact Match) or restoration moisture maps (Damp Log) gives the "AI-native services firm" model a different buyer.
9. **Blue / sotto → stock hardware with a custom OS or firmware (opinion).** Blue runs its own OS on a Pixel, and sotto ships a ring from a one-person team. That suggests Grandparent Firewall could ship as a pre-configured senior phone, with call screening, scam-pattern blocking and an adult-child dashboard, instead of a new device. Buyer: adult children (C), or insurers and banks (B).
10. **Cortex AI → our sensing deployments as a second revenue line (opinion).** Kitchens, docks and laundries fitted with our cameras could, with consent, also supply egocentric and process data to robotics labs, as Cortex's paid-host marketplace does.

### Gaps
- I have not tested these ideas for competitors outside the S25/F25 batches; incumbents may already exist (e.g. restoration equipment trackers, senior-safe phones).
- I have no buyer interviews or pricing evidence for any of these adjacent ideas.
