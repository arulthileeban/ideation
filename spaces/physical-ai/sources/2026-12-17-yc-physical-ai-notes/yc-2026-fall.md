# Physical AI startups in YC Fall 2026 (F26)

Source conventions for these notes:
- **[YC dir]** = company text from the YC directory as mirrored by the community API [yc-oss/api](https://github.com/yc-oss/api), fetched 2026-12-17. The link goes to the company's YC page. The text is self-reported by the company. "Status" and "team" values come from the same mirror and may lag.
- **[site]** = the company's own website, fetched with WebFetch on **2026-12-17**. This is also self-reported marketing.
- Anything marked **(estimate)** or **(opinion)** is my inference, not a sourced fact.
- Funding: none of the 15 sites I checked gave a round size or investors beyond "Backed by Y Combinator" (plus NVIDIA, Antler or The Residency logos on a few). A web search for F26 robotics seed rounds found none ([search results incl. YC robotics list](https://www.ycombinator.com/companies/industry/robotics), checked 2026-12-17). Treat "funding: not disclosed" as the default.

## Which candidates are genuinely physical AI (keep) vs false positives (drop)?

### Takeaway
Of the 104 keyword-matched F26 candidates, I kept 58 as physical AI. I marked 9 of those borderline and tagged 19 as enablers. I dropped 46. Among the 135 F26 companies outside the candidate list, one is a plausible miss (Kailash Labs, an enabler for video AI). Several others share our buyers but are software only.

### Cited Findings
- The full directory mirror lists 239 F26 companies. The candidate file holds 104 of them; I name-matched the other 135 and searched their text for physical terms (local script over `all.json`, [yc-oss/api](https://github.com/yc-oss/api), fetched 2026-12-17).
- **Kept (58), by category.** Full profiles are in the next section.
  - Action robots and machines, civil (12): Rodeo Robotics, Rhem Labs, Theseus Robotics, Deploy Robotics, Nines, Shepherd Robotics, twentyfour26, Antropi Robotics, Primordiant, Aviern, Degla Inc, Micora (borderline).
  - Retrofit (2): Odin Robotics, Ailit (borderline: little AI).
  - B2B AI-interpreted sensing (8): Talos, Kanopy, Shire Intelligence, Synara, Verdun, Hundred, Bayworks, Ageospatial (borderline: uses third-party imagery, no own sensor).
  - Consumer and health sensing devices (9): Saccade, STASIS, Trepo, Dydema, The Subvocal Company, antimattr, Vexo, Raven (borderline: phone), Cyclon (borderline: phone).
  - Enablers for robotics (15): Libra Robotics, Runtime, SE3 Labs, Outworld Labs, Hemlock, Axonnic, Preload, Dreamscale Labs, Asim, Silica, Open Actuation, Mantle Machines, Avout (borderline: financing), Nutation Research (borderline: vague research lab), Evident Machines (borderline: sells to frontier AI labs).
  - Enablers for hardware development (4): Simantic, HyperBench, Resin Technologies, Confetti.
  - Defense and space autonomy (8): Kairox Systems, Caladh, Streamline Systems, Foreshadow Industries, Keres, Polemos Industries, Orca Aerospace (enabler), UXDuck (enabler).
- **Dropped (46):** Ryhla, Ergodex AI, Reason, Fire Wallet, CONUS, isoquant, HillStar, Sentient OS, Simulithic, ChemPilot.ai, Faraday, Viraj Aero, Applied Kinetics, Inflection Space Systems, Central Blue, Nitroduck, horizontal., Nodus Compute, River, Helios Intelligence, Invertix, Ordo Labs, 0.security, Vorelios, Halmos Labs, Verno, Telamont, Archgen Labs, Organizely, Liquid Energy, Evardi, Lux Foods, Dualizer, OpEra, Sinter, Perit.AI, GrayPass, HABU, BioDelivera, Contour, Canos, RATLOG, Super Powers Mobility (SPM), Aikido Technologies, Spacesheep, Constor.
- Drops that were close calls:
  - ChemPilot.ai: materials discovery that uses an in-house automated wet lab ([YC dir](https://www.ycombinator.com/companies/chempilotai)).
  - Lux Foods: crop biotech whose plants are designed "to make robotic farming easier" ([YC dir](https://www.ycombinator.com/companies/lux-foods)).
  - Invertix: AI agents to run power plants, with no sensor or device described ([YC dir](https://www.ycombinator.com/companies/invertix)).
  - Central Blue: power-beaming satellites ([YC dir](https://www.ycombinator.com/companies/central-blue)).
  - Applied Kinetics: a manufacturer of transformers and switchgear ([YC dir](https://www.ycombinator.com/companies/applied-kinetics)).
  - Super Powers Mobility: battery packs; it pivoted away from electric off-road vehicles ([YC dir](https://www.ycombinator.com/companies/super-powers-mobility-spm)).
- Constor is tagged "Computer Vision" and its directory description is empty. Its site, however, describes quantity takeoffs from PDF plans, with no cameras or site sensors ([site](https://constor.ai), checked 2026-12-17), so I dropped it.
- **Possible miss outside the candidate list:** Kailash Labs. It distills small video vision-language models (Marlin, 2B parameters) for industries whose video is sensitive and has to stay on-premises ([YC dir](https://www.ycombinator.com/companies/kailash-labs)). It would be an enabler for camera-AI products.
- Software-only F26 companies that share our buyers (out of scope for physical AI, relevant for overlap):
  - Fleety: dispatch for trades businesses ([YC dir](https://www.ycombinator.com/companies/fleety)).
  - Ascenix: software for running senior homes, including incident reporting ([YC dir](https://www.ycombinator.com/companies/ascenix)).
  - Hesper AI: agents that investigate P&C insurance claims ([YC dir](https://www.ycombinator.com/companies/hesper-ai)).
  - DeepMark: caller ID for AI voice ([YC dir](https://www.ycombinator.com/companies/deepmark)).
  - Canos (dropped above): a cancer blood test for dogs ([YC dir](https://www.ycombinator.com/companies/canos)).

### Inferences
- Roughly a quarter of F26 (58 of 239) touches physical AI by this broad definition. Most of the 46 drops are energy or data-center buildout plays, chip-design tools, or agent software. The keyword filter mainly picked them up through words like "hardware", "energy" and "industrial".
- The enabler share is high (19 of 58). YC is funding as many robotics tools and services as robotics applications in this batch. (Inference from the counts above.)
- YC directory slugs don't always match the company name (for example `ravenphone`, `talos-us`, `asim-group`). The yc_url field is the reliable key.

### Gaps
- The mirror may lag the live YC directory. Companies added late in the batch may be missing.
- Kailash Labs and the software-only companies above were not profiled with web checks.
- Borderline calls are judgment calls. Defense companies are kept because they are physical machines, but they are low relevance for a two-founder civil team.

## Profiles of kept companies

### Takeaway
Most kept companies are 2–5-person teams with directory text and thin websites. Only a few disclose traction:
- Bayworks: close to seven figures in contracted ARR (cARR), at dealership groups.
- Saccade: $62K ARR.
- The Subvocal Company: more than $150K in preorder deposits.
- Streamline Systems: $95K in contracted revenue.
- STASIS: first batch of preorders sold out.

No company disclosed a funding round beyond YC. All 58 are listed as "Active" in the mirror ([yc-oss/api](https://github.com/yc-oss/api), fetched 2026-12-17).

### Cited Findings
Legend: Buyer **B** = business, **C** = consumer. "Model" is stated only where a source says it; otherwise it reads "not stated", with my estimate if I have one. Team sizes come from the mirror. "Site checked" means the website was fetched on 2026-12-17.

#### A. Action robots and machines (civil)
| Company | Links | What it does (my words) | Buyer | Model | Team | Traction / notes |
|---|---|---|---|---|---|---|
| Rodeo Robotics | [YC](https://www.ycombinator.com/companies/rodeo-robotics) · [site](https://www.rodeorobotics.com/) | Robots that inspect vehicles, diagnose problems and do routine service (oil, tires, fluids), so technicians can take the complex jobs ([YC dir](https://www.ycombinator.com/companies/rodeo-robotics); [site](https://www.rodeorobotics.com/)). | **B**: auto shops. The site lists rental, delivery, long-haul, municipal bus, service van and refuse fleets ([site](https://www.rodeorobotics.com/)). | Not stated. The site has a "Reserve a robot" waitlist ([site](https://www.rodeorobotics.com/)); placement or RaaS is my estimate. | 2 | Autonomous for 96% of execution time on its first tasks. Founders came from Applied Intuition ([YC dir](https://www.ycombinator.com/companies/rodeo-robotics)). No customers named on the site. |
| Rhem Labs | [YC](https://www.ycombinator.com/companies/rhem-labs) · [site](https://rhem.ai) | "Rhosie": a two-armed home care robot. It moves around the home, fetches things, remembers where items were put down, and reminds about medication and routines. It has six clip-in health sensors and a "StableBase" that stays put if someone leans or falls on it ([site](https://rhem.ai)). | **C**: older adults and families. The site doesn't mention facilities or insurers ([site](https://rhem.ai)). | Free beta from Q1 2027. Target price $15,000–20,000, which it calls under a third of a home aide's cost ([site](https://rhem.ai)). | 5 | No pilots or funding disclosed. Fall detection is not stated explicitly ([site](https://rhem.ai)). |
| Theseus Robotics | [YC](https://www.ycombinator.com/companies/theseus-robotics) · [site](https://theseus.bot/) | "Theo", its own two-armed wheeled humanoid for grocery stores. Overnight it restocks from the back room, picks e-grocery orders, scans for gaps and wrong price labels, and checks expiry dates ([site](https://theseus.bot/)). | **B**: grocers ([site](https://theseus.bot/)). | RaaS: "No robots to buy. One monthly fee", growing store by store ([site](https://theseus.bot/)). | 7 | Deployments listed in Zürich and San Francisco; no customers named ([site](https://theseus.bot/)). |
| Deploy Robotics | [YC](https://www.ycombinator.com/companies/deploy-robotics) · [site](https://deployrobotics.co/) | Puts AI robots on warehouse stations (returns, kitting, autobagging, FBA prep). Its "RoboJudge" catches failures in real time and hands them to remote teleoperators ([YC dir](https://www.ycombinator.com/companies/deploy-robotics); [site](https://deployrobotics.co/)). | **B**: enterprise fulfillment and e-commerce ([YC dir](https://www.ycombinator.com/companies/deploy-robotics)). | Throughput guaranteed "from day one, with no capex" ([site](https://deployrobotics.co/)); a RaaS or outcome fee is my estimate. | 2 | Pitch: "99% accurate still fails 50 times a day at 5,000 tasks" ([YC dir](https://www.ycombinator.com/companies/deploy-robotics)). |
| Nines | [YC](https://www.ycombinator.com/companies/nines) · [site](https://ninesrobotics.ai/) | Robots and models for data centers: matching and inserting fiber connections during build-out, then swapping drives, transceivers and fans ([YC dir](https://www.ycombinator.com/companies/nines)). | **B**: data center operators ([YC dir](https://www.ycombinator.com/companies/nines)). | Not stated ([site](https://ninesrobotics.ai/)). | 2 | The site is a bare landing page ([site](https://ninesrobotics.ai/)). |
| Shepherd Robotics | [YC](https://www.ycombinator.com/companies/shepherd-robotics) | Modular general-purpose manipulation robots running robot foundation models. It starts with data center construction and operations, plus electrical and electronics manufacturing, and integrates into existing workflows ([YC dir](https://www.ycombinator.com/companies/shepherd-robotics)). | **B**: data center builders and electronics makers. | Not stated. | 4 | Not checked on the web. |
| twentyfour26 | [YC](https://www.ycombinator.com/companies/twentyfour26) | Standardized autonomous CNC cells: models read the CAD, plan machining and run the machines. It runs its own shop and already makes parts for Bay Area hardware companies in as little as ~24 hours ([YC dir](https://www.ycombinator.com/companies/twentyfour26)). | **B**: hardware companies. | Sells parts (manufacturing as a service), with the stated aim of "the entire manufacturing infrastructure into an API" ([YC dir](https://www.ycombinator.com/companies/twentyfour26)). | 2 | Already producing paid parts (per directory). |
| Antropi Robotics | [YC](https://www.ycombinator.com/companies/antropi-robotics) | "Autonomous factories that turn designs into metal parts, in days." The one-liner is all there is; the description is empty ([YC dir](https://www.ycombinator.com/companies/antropi-robotics)). | **B**: hardware companies (estimate). | Not stated; parts sales likely (estimate). | 0 listed | Directly comparable to twentyfour26. |
| Primordiant | [YC](https://www.ycombinator.com/companies/primordiant) | Autonomous labs run by general-purpose robot scientists, sold as an API ([YC dir](https://www.ycombinator.com/companies/primordiant)). | **B**: R&D teams (its tags list energy, advanced materials and biotech). | API, lab-as-a-service ([YC dir](https://www.ycombinator.com/companies/primordiant)). | 3 | Not checked on the web. |
| Aviern | [YC](https://www.ycombinator.com/companies/aviern) | Unmanned cargo airplanes. A scaled aircraft built in 2 months taxis, takes off, flies and lands autonomously; a 50 lb aircraft is in progress ([YC dir](https://www.ycombinator.com/companies/aviern)). | **B/Gov**: commercial operators and defense logistics. | Not stated. | 5 | Dual-use. |
| Degla Inc | [YC](https://www.ycombinator.com/companies/degla-inc) · [site](https://degla.ai) | Its own drones with an onboard vision-language model on NVIDIA Jetson. An operator states the goal by voice ("find the hiker in a red sweater") and the drone plans and adapts the mission ([YC dir](https://www.ycombinator.com/companies/degla-inc); [site](https://degla.ai)). | **B/Gov**: implied search and rescue, public safety and border. A San Diego demonstration was observed by the FBI, CBP, DIU and police and fire departments; none is named as a customer ([site](https://degla.ai)). | Not stated ([site](https://degla.ai)). | 2 | No customers named. |
| Micora (borderline) | [YC](https://www.ycombinator.com/companies/micora) · [site](https://micora.com) | Directory: prefabricated solar and battery modules "designed, built, and maintained by a swarm of distributed autonomous robots" ([YC dir](https://www.ycombinator.com/companies/micora)). The site shows solar blocks "lifted and placed by any forklift" and does not mention robots ([site](https://micora.com)). | **B**: remote and off-grid sites, manufacturing, disaster relief ([site](https://micora.com)). | The site has "Design Your System" and "Order" buttons, which suggests equipment sales ([site](https://micora.com)). | 3 | The directory and the site disagree on robots. |

#### B. Retrofit
| Company | Links | What it does | Buyer | Model | Team | Traction / notes |
|---|---|---|---|---|---|---|
| Odin Robotics | [YC](https://www.ycombinator.com/companies/odin-robotics) · [site](https://odin-robotics.com) | Software that connects a factory's ERP and part library to "the robots and machines on your floor". Odin also selects and installs arms and tooling and gets the first job running ([site](https://odin-robotics.com)). | **B**: high-mix, short-run manufacturers (defense, aerospace, semiconductors, food, logistics) ([site](https://odin-robotics.com)). | One-time integration fee plus a monthly fee per robot. Pilots are priced upfront, "pay only if you're satisfied" ([site](https://odin-robotics.com)). | 2 | Named customer: PBC Linear. Member of NVIDIA Inception ([site](https://odin-robotics.com)). |
| Ailit (borderline) | [YC](https://www.ycombinator.com/companies/ailit) | "Superwagon": a battery wagon that powers existing diesel-electric locomotives. Its packs are swapped along the route and recharged off-board ([YC dir](https://www.ycombinator.com/companies/ailit)). | **B**: North American freight railroads. | Not stated. | 6 | Retrofits a fleet the buyer already owns. Little AI. |

#### C. B2B AI-interpreted sensing
| Company | Links | What it does | Buyer | Model | Team | Traction / notes |
|---|---|---|---|---|---|---|
| Talos | [YC](https://www.ycombinator.com/companies/talos-us) · [site](https://www.talos-us.com/) | Retrofittable sensors (vibration, magnetic flux, temperature, humidity, 9-axis motion) on pumps, blowers, poles, transformers and turbines. It warns early of catastrophic failure and correlates problems across a whole plant ([YC dir](https://www.ycombinator.com/companies/talos-us); [site](https://www.talos-us.com/)). | **B**: utilities and power plants ([YC dir](https://www.ycombinator.com/companies/talos-us)). | Hardware plus "continuous monitoring and analytics"; pricing not stated ([site](https://www.talos-us.com/)). | 3 | YC and NVIDIA logos under "Backed by"; no customers named ([site](https://www.talos-us.com/)). |
| Kanopy | [YC](https://www.ycombinator.com/companies/kanopy) · [site](https://www.kanopy-ai.com/) | "AI-Powered Vegetation Management for Power Lines". It analyzes "any standard video" from drone, dashcam or phone, on "the cameras you already own", across many miles of right-of-way ([site](https://www.kanopy-ai.com/)). The directory also names pipelines and rail ([YC dir](https://www.ycombinator.com/companies/kanopy)). | **B**: utilities ([site](https://www.kanopy-ai.com/)). | Not stated. | 3 | A site counter reads ~2,936 miles of line "already deployed" (the counter text is garbled). Backed by YC and Antler ([site](https://www.kanopy-ai.com/)). |
| Shire Intelligence | [YC](https://www.ycombinator.com/companies/shire-intelligence) · [site](https://shireintelligence.com/) | Uses a restaurant's existing CCTV to keep table status live, pick the next seating and spot guests who need attention, then routes tasks to staff. It is also a POS with AI agents for scheduling and inventory ([YC dir](https://www.ycombinator.com/companies/shire-intelligence); [site](https://shireintelligence.com/)). | **B**: restaurants, mainly full-service; it lists every format from QSR to hotel dining ([site](https://shireintelligence.com/)). | Software tiers: a Vision add-on for a restaurant keeping its POS, the full POS (positioned on lower transaction fees), and Enterprise. Pricing on request ([site](https://shireintelligence.com/)). | 3 | Named customers include Rebel Bar and Wiseguys Bar & Grill. Claims $40K+ average annual savings. No food-safety or kitchen-prep features ([site](https://shireintelligence.com/)). |
| Synara | [YC](https://www.ycombinator.com/companies/synara) · [site](https://synaraops.com) | AI monitoring of existing cameras (ONVIF, RTSP, NVR/VMS). Trained operators verify each event, can talk down intruders over on-site speakers, and can request police dispatch ([site](https://synaraops.com)). | **B**: security integrators resell it white-label. End sites include construction sites, dealerships, warehouses and data centers ([site](https://synaraops.com)). | Integrators bill monthly recurring fees on cameras already installed. A Loss Guarantee covers eligible losses up to $25,000 ([site](https://synaraops.com)). | 21 | The founder previously co-founded Calipsa, which Motorola Solutions acquired in 2022. SOC 2 Type II and ISO 27001 certified ([site](https://synaraops.com)). One example event: "Person down in a lobby". |
| Verdun | [YC](https://www.ycombinator.com/companies/verdun) · [site](https://verdun.ai) | A monitoring center where AI agents review every alarm and escalate to human operators, who dispatch guards or police ([YC dir](https://www.ycombinator.com/companies/verdun); [site](https://verdun.ai)). | **B**: commercial sites (its examples are retail, an employee lot and a truck yard) ([site](https://verdun.ai)). | Not stated. Offers $20,000 reimbursement if a miss leads to damage, free side-by-side monitoring next to the incumbent, and a switch-at-contract-end discount ([site](https://verdun.ai)). | 11 | Security use cases only ([site](https://verdun.ai)). |
| Hundred | [YC](https://www.ycombinator.com/companies/hundred) · [site](http://hundred.systems/) | A benchtop imaging station that scans a whole shipping tray of high-mix parts in place. It finds defects under 100 µm, grades each part against the customer's cosmetic spec and keeps a photo of every part ([site](http://hundred.systems/)). | **B**: contract manufacturers' incoming quality control. The directory names consumer electronics, medical devices and aerospace ([site](http://hundred.systems/); [YC dir](https://www.ycombinator.com/companies/hundred)). | Not stated; early access and a "Build with Hundred" program ([site](http://hundred.systems/)). | 3 | Pitch claim: human inspectors miss ~15% of defects ([YC dir](https://www.ycombinator.com/companies/hundred)). |
| Bayworks | [YC](https://www.ycombinator.com/companies/bayworks) · [site](https://bayworks.app) | Smart glasses capture expert technicians' car repairs (voice and video), recorded as symptom → diagnosis → fix → outcome. The data runs dealership service operations now and is meant as "context for robots" later ([YC page](https://www.ycombinator.com/companies/bayworks)). | **B**: dealership groups, sold to fixed-ops directors (testimonial from Harvey Auto Group) ([site](https://bayworks.app)). | Not stated ([site](https://bayworks.app); [YC page](https://www.ycombinator.com/companies/bayworks)). | 2 | "Almost seven figures in cARR" in 4 months, 8 dealership groups including a top-50 US dealer, 50,000+ repairs ([YC dir](https://www.ycombinator.com/companies/bayworks)). The launch post says 80+ dealerships and ~4,000 repairs a day ([YC page](https://www.ycombinator.com/companies/bayworks)). Hiring 4 roles at $160K–200K ([YC page](https://www.ycombinator.com/companies/bayworks)). |
| Ageospatial (borderline) | [YC](https://www.ycombinator.com/companies/ageospatial) · [site](https://ageospatial.com/) | Geospatial AI over satellite, aerial, drone and street imagery plus public records. It reports a building's materials, roof condition and age, sprinklers and hazard zones ([site](https://ageospatial.com/)). | **B**: property underwriters at insurers, and banks. Logos include AXA, Die Mobiliar and swisstopo ([site](https://ageospatial.com/)). | Not stated. | 1 | No claims use case mentioned ([site](https://ageospatial.com/)). |

#### D. Consumer and health sensing devices
| Company | Links | What it does | Buyer | Model | Team | Traction / notes |
|---|---|---|---|---|---|---|
| Saccade | [YC](https://www.ycombinator.com/companies/saccade) | A patent-pending attachment for any VR headset that captures eye movement at 350+ fps. Computer vision scores the movements as an early Alzheimer's marker in a 15-minute test ([YC dir](https://www.ycombinator.com/companies/saccade)). | **B→C**: wellness beta sold through longevity practices. The diagnostic will go through clinics after FDA clearance. | A wellness assessment bundled with a blood panel, wearable data and a neurologist session. An FDA Class II submission is planned ([YC dir](https://www.ycombinator.com/companies/saccade)). | 2 | $62K ARR two weeks after the beta launched. IRB study with 2,000 patients ([YC dir](https://www.ycombinator.com/companies/saccade)). |
| STASIS | [YC](https://www.ycombinator.com/companies/stasis) | Smart glasses with six sensors tracking eye movement and blood flow at the temples. They score cognitive load, visual fatigue and sleep ([YC dir](https://www.ycombinator.com/companies/stasis)). | **B→C**: pilots with MLB, NFL and NHL teams and a military demo, then consumers ([YC dir](https://www.ycombinator.com/companies/stasis)). | Device preorders ([YC dir](https://www.ycombinator.com/companies/stasis)). | 2 | First preorder batch sold out. Launch posts drew 5M views in 48 hours ([YC dir](https://www.ycombinator.com/companies/stasis)). |
| Trepo | [YC](https://www.ycombinator.com/companies/trepo) · [site](https://hellotrepo.com/) | A kitchen countertop device with a downward-facing camera, a mic and a dial. You check food in and out under the camera; agents track stock and buy groceries ([site](https://hellotrepo.com/); [YC dir](https://www.ycombinator.com/companies/trepo)). | **C**: households. | $99 device preorder plus "Food Club" at $9.99 a month after 3 free months ([site](https://hellotrepo.com/)). | 2 | No traction disclosed. |
| Dydema | [YC](https://www.ycombinator.com/companies/dydema) | A non-invasive brain-computer interface headset with cameras and a mic. It infers what you want and acts on your computer or in the world ([YC dir](https://www.ycombinator.com/companies/dydema)). | **C** | Not stated. | 2 | Not checked on the web. |
| The Subvocal Company | [YC](https://www.ycombinator.com/companies/the-subvocal-company) | Glasses that use radio-frequency sensing to turn silently mouthed words into text ([YC dir](https://www.ycombinator.com/companies/the-subvocal-company)). | **C** | Preorder deposits. | 3 | More than $150K in preorder deposits; launch reached 12M+ impressions ([YC dir](https://www.ycombinator.com/companies/the-subvocal-company)). |
| antimattr | [YC](https://www.ycombinator.com/companies/antimattr) | A smart ring plus voice-isolating earbuds for controlling AI agents and capturing memory. It cites noisy settings, including factory floors ([YC dir](https://www.ycombinator.com/companies/antimattr)). | **C** | Not stated. | 2 | Not checked on the web. |
| Vexo | [YC](https://www.ycombinator.com/companies/vexo) | An always-listening AI bracelet that remembers what you say and controls your agents ([YC dir](https://www.ycombinator.com/companies/vexo)). | **C** | Not stated. | 3 | Not checked on the web. |
| Raven (borderline) | [YC](https://www.ycombinator.com/companies/ravenphone) | A phone with an agent-based operating system that sits on your calls and messages ([YC dir](https://www.ycombinator.com/companies/ravenphone)). | **C**/prosumer | Preorders open ([YC dir](https://www.ycombinator.com/companies/ravenphone)). | 1 | First phones "used every day for work" (self-reported). |
| Cyclon (borderline) | [YC](https://www.ycombinator.com/companies/cyclon) | A phone where AI agents are the interface ([YC dir](https://www.ycombinator.com/companies/cyclon)). | **C** | Not stated. | 2 | Not checked on the web. |

#### E. Enablers (sold to robotics or hardware companies)
| Company | Links | What it does | Buyer | Model / notes | Team |
|---|---|---|---|---|---|
| Libra Robotics | [YC](https://www.ycombinator.com/companies/libra-robotics) | A "deployment engine" that turns customer requirements into a hardware configuration and executable software; aims to be "the Palantir for robotics" ([YC dir](https://www.ycombinator.com/companies/libra-robotics)). | B: deployers of robots | Not stated | 2 |
| Runtime | [YC](https://www.ycombinator.com/companies/runtime-si) | An agentic robot "brain" that learns new tasks without fine-tuning ([YC dir](https://www.ycombinator.com/companies/runtime-si)). | B: robot makers | Not stated | 5 |
| SE3 Labs | [YC](https://www.ycombinator.com/companies/se3-labs) | Real-world RL environments: tests policies on real robots, then sets up physical sandboxes at partner sites ([YC dir](https://www.ycombinator.com/companies/se3-labs)). | B | Not stated | 3 |
| Outworld Labs | [YC](https://www.ycombinator.com/companies/outworld-labs) | Simulation built on a new physics engine for dexterous manipulation ([YC dir](https://www.ycombinator.com/companies/outworld-labs)). | B: robot foundation-model teams | Not stated | n/a |
| Hemlock | [YC](https://www.ycombinator.com/companies/hemlock) | A pre-training-scale tactile and force dataset captured with proprietary EMG ([YC dir](https://www.ycombinator.com/companies/hemlock)). | B | Data sales (estimate) | 1 |
| Axonnic | [YC](https://www.ycombinator.com/companies/axonnic) | Captures intent, effort and force from muscle activity while humans demonstrate tasks ([YC dir](https://www.ycombinator.com/companies/axonnic)). | B | Data (estimate) | 2 |
| Preload | [YC](https://www.ycombinator.com/companies/preload) | Wearable sensors for surgeons: egocentric video, forearm EMG, hand pose and per-finger force, all synced. The data trains surgical foundation models and robots ([YC dir](https://www.ycombinator.com/companies/preload)). | B: surgical AI and robotics | Data library (estimate) | 3 |
| Dreamscale Labs | [YC](https://www.ycombinator.com/companies/dreamscale-labs) | Cloud inference for robots, claiming 40–50% lower latency than neoclouds ([YC dir](https://www.ycombinator.com/companies/dreamscale-labs)). | B | Usage (estimate) | 4 |
| Asim | [YC](https://www.ycombinator.com/companies/asim-group) | "Crash tests for robots": independent tests for falls and unsafe contact, plus a real-time safety layer in development ([YC dir](https://www.ycombinator.com/companies/asim-group)). | B: robot makers and deployers | Testing service | 4 |
| Silica | [YC](https://www.ycombinator.com/companies/silica) | Affordable actuators that sense force directly ([YC dir](https://www.ycombinator.com/companies/silica)). | B | Component sales | 1 |
| Open Actuation | [YC](https://www.ycombinator.com/companies/open-actuation) | Quick-turn custom drone motors and robot actuators built in Los Angeles; "thousands of motors per month" capacity; has built motors for top drone OEMs ([YC dir](https://www.ycombinator.com/companies/open-actuation)). | B: drone and robot OEMs | Component sales | 2 |
| Mantle Machines | [YC](https://www.ycombinator.com/companies/mantle-machines) · [site](https://www.mantlemachines.com/) | Full-stack field service that deploys, fixes and maintains ~20 machine types, from humanoids, AMRs and CNC to kiosks, restaurant automation, compressors and chillers ([site](https://www.mantlemachines.com/)). | B: robot OEMs deploying at customer sites, overseas machine makers entering the US, multi-brand shops ([site](https://www.mantlemachines.com/)) | Flat monthly fee per unit. Nationwide US, with parts hubs in San Francisco and New York ([site](https://www.mantlemachines.com/)) | 2 |
| Avout (borderline) | [YC](https://www.ycombinator.com/companies/avout) | Packages equipment financing for robot fleets, data centers and data receivables ([YC dir](https://www.ycombinator.com/companies/avout)). | B: physical AI startups | Deal structuring. 3 live deals and $10M in LOIs from capital providers (as written in the directory) ([YC dir](https://www.ycombinator.com/companies/avout)) | 2 |
| Nutation Research (borderline) | [YC](https://www.ycombinator.com/companies/nutation-research) | A research lab for "embodied super-intelligence" ([YC dir](https://www.ycombinator.com/companies/nutation-research)). | n/a | n/a | 2 |
| Evident Machines (borderline) | [YC](https://www.ycombinator.com/companies/evident-machines) | Benchmarks and RL environments for AI doing electrical engineering, including physical experiments in its San Francisco lab ([YC dir](https://www.ycombinator.com/companies/evident-machines)). | B: frontier AI labs | Data and environments | 2 |
| Simantic | [YC](https://www.ycombinator.com/companies/simantic) | "Pyrite" runs compiled firmware against simulated microcontrollers and peripherals ([YC dir](https://www.ycombinator.com/companies/simantic)). | B: embedded teams and coding agents | Published plans at simantic.com/pricing | 4 |
| HyperBench | [YC](https://www.ycombinator.com/companies/hyperbench) | Agents for hardware/software co-development that verify changes on real hardware ([YC dir](https://www.ycombinator.com/companies/hyperbench)). | B | Not stated | 2 |
| Resin Technologies | [YC](https://www.ycombinator.com/companies/resin-technologies) | From a spec, designs and manufactures validated circuit boards ([YC dir](https://www.ycombinator.com/companies/resin-technologies)). | B: hardware teams | Service | 2 |
| Confetti | [YC](https://www.ycombinator.com/companies/confetti) | Prompt-to-hardware: design, parts and printed parts delivered ([YC dir](https://www.ycombinator.com/companies/confetti)). | C: makers | Not stated | 2 |

#### F. Defense and space autonomy (kept, low relevance)
- Kairox Systems: low-cost autonomous amphibious drones that both fly and swim, for mine search and maritime threats ([YC dir](https://www.ycombinator.com/companies/kairox-systems)). B/Gov.
- Caladh: detects, tracks and defeats drones above and below the waterline around maritime infrastructure ([YC dir](https://www.ycombinator.com/companies/caladh)).
- Streamline Systems: a drop-in GPS-free navigation module for ArduPilot, INAV and PX4 flight controllers ([YC dir](https://www.ycombinator.com/companies/streamline-systems)). It reports $95K+ in contracted revenue and says it supplies the Pentagon's Drone Dominance Program (self-reported). This is a retrofit enabler.
- Foreshadow Industries: the "Zulu" model, retrofitted onto existing military vessels, aircraft and vehicles. It has demonstrated night-long missions on two vessels at once ([YC dir](https://www.ycombinator.com/companies/foreshadow-industries)). Retrofit.
- Keres: reusable unmanned jet interceptors against drones and cruise missiles ([YC dir](https://www.ycombinator.com/companies/keres)).
- Polemos Industries: AI-guided ballistic missiles and compact launchers networked with reconnaissance drones ([YC dir](https://www.ycombinator.com/companies/polemos-industries)).
- Orca Aerospace: onboard AI satellite operations ([YC dir](https://www.ycombinator.com/companies/orca-aerospace)). Enabler.
- UXDuck: a modern operator interface for drones, rovers, boats and subs ([YC dir](https://www.ycombinator.com/companies/uxduck)). Enabler.

### Inferences
- Bayworks has the strongest disclosed traction among the kept companies, and it earns that money from a capture-and-intelligence product today, not from robots (inference from [YC page](https://www.ycombinator.com/companies/bayworks)).
- The clearest pricing signals:
  - RaaS monthly fee: Theseus.
  - Integration fee plus a monthly fee per robot: Odin.
  - Flat monthly fee per unit: Mantle.
  - Integrator-billed monthly fee on existing cameras: Synara.
  - $99 device plus $9.99 a month: Trepo.
  - $15–20K robot: Rhem.
- Many sites are pre-launch landing pages (Nines, Rodeo, Degla, Hundred). Expect real model and pricing information only after Demo Day (estimate).

### Gaps
- No funding amounts were found for any company. The batch is in progress, and one search found no F26 seed announcements.
- 43 kept companies were not checked on the web; their profiles rest on directory text only.
- Bayworks' "80+ dealerships" (launch post) and "8 dealership groups" (directory) are probably different units (stores vs groups), but this isn't confirmed.
- Micora's robot claim is not supported by its website.

## What patterns recur (buyers, wedges, business models, retrofit, RaaS, data collection)?

### Takeaway
Seven patterns dominate. Most relevant to us: (1) AI on cameras the customer already has; (2) AI plus human operators backed by a money-back guarantee; (3) a monthly fee instead of capex (RaaS or per-unit service); (4) a capture tool that sells today and feeds robot training data tomorrow; (5) retrofitting fleets and equipment the buyer already owns. The buyers that come up most often are data centers, auto service, security and defense.

### Cited Findings
- **Cameras the customer already has, no hardware install:**
  - Shire uses a restaurant's "existing CCTV" ([site](https://shireintelligence.com/)).
  - Synara works on "cameras already installed" via ONVIF, RTSP and NVR/VMS ([site](https://synaraops.com)).
  - Kanopy runs on "the cameras you already own": drone, dashcam or phone ([site](https://www.kanopy-ai.com/)).
  - Verdun replaces the alarm queue of a camera monitoring center ([site](https://verdun.ai)).
- **AI triage, human verification and a dollar guarantee:**
  - Synara: operators verify events, plus a Loss Guarantee up to $25,000 ([site](https://synaraops.com)).
  - Verdun: $20,000 reimbursement if a miss causes damage ([site](https://verdun.ai)).
  - Deploy: RoboJudge escalates to remote teleoperators, and throughput is guaranteed from day one ([site](https://deployrobotics.co/); [YC dir](https://www.ycombinator.com/companies/deploy-robotics)).
- **No-capex monthly pricing:**
  - Theseus: "No robots to buy. One monthly fee" ([site](https://theseus.bot/)).
  - Deploy: "no capex" ([site](https://deployrobotics.co/)).
  - Odin: monthly fee per robot ([site](https://odin-robotics.com)).
  - Mantle: flat monthly fee per unit ([site](https://www.mantlemachines.com/)).
  - Avout exists to finance robot fleets because startups otherwise pay for machines with equity ([YC dir](https://www.ycombinator.com/companies/avout)).
- **Capture human expertise now, train robots later:**
  - Bayworks: smart glasses at dealerships ([YC page](https://www.ycombinator.com/companies/bayworks)).
  - Preload: surgeon wearables ([YC dir](https://www.ycombinator.com/companies/preload)).
  - Axonnic and Hemlock: muscle and force (EMG) data ([YC dir](https://www.ycombinator.com/companies/axonnic); [YC dir](https://www.ycombinator.com/companies/hemlock)).
  - SE3: failure-driven data collection on real robots ([YC dir](https://www.ycombinator.com/companies/se3-labs)).
- **Retrofit existing assets:**
  - Talos: "retrofittable sensors on critical equipment" ([YC dir](https://www.ycombinator.com/companies/talos-us)).
  - Ailit: powers the locomotives railroads "already own" ([YC dir](https://www.ycombinator.com/companies/ailit)).
  - Odin: "the machines already on your floor" ([site](https://odin-robotics.com)).
  - Foreshadow: turns "existing military systems" into intelligent machines ([YC dir](https://www.ycombinator.com/companies/foreshadow-industries)).
  - Streamline: a drop-in module for existing flight controllers ([YC dir](https://www.ycombinator.com/companies/streamline-systems)).
- **Data centers as the buyer:**
  - Robots: Nines (fiber and parts swaps) and Shepherd (construction and operations) ([YC dir](https://www.ycombinator.com/companies/nines); [YC dir](https://www.ycombinator.com/companies/shepherd-robotics)).
  - Dropped companies serving the same buildout: Applied Kinetics, Liquid Energy, Viraj Aero, Aikido ([YC dir](https://www.ycombinator.com/companies/applied-kinetics); [YC dir](https://www.ycombinator.com/companies/aikido-technologies)).
- **The auto service technician shortage, targeted twice in one batch:**
  - Rodeo: shops "struggle to recruit new technicians" ([YC dir](https://www.ycombinator.com/companies/rodeo-robotics)).
  - Bayworks: there are not enough technicians and repair know-how is undocumented ([YC page](https://www.ycombinator.com/companies/bayworks)).
  - Mantle sells the same "own the uptime" idea to machine OEMs ([site](https://www.mantlemachines.com/)).
- **Run the operation yourself instead of selling tools:**
  - twentyfour26 runs its own machines and sells parts ([YC dir](https://www.ycombinator.com/companies/twentyfour26)).
  - Primordiant sells lab experiments as an API ([YC dir](https://www.ycombinator.com/companies/primordiant)).
  - Mantle: "we own uptime directly" ([YC dir](https://www.ycombinator.com/companies/mantle-machines)).
- **Consumer AI wearables and interfaces cluster, validated with preorders:**
  - Seven companies: Vexo, antimattr, Subvocal, Dydema, STASIS, Raven, Cyclon.
  - Subvocal: more than $150K in deposits ([YC dir](https://www.ycombinator.com/companies/the-subvocal-company)).
  - STASIS: first batch sold out ([YC dir](https://www.ycombinator.com/companies/stasis)).
  - Trepo: $99 preorder ([site](https://hellotrepo.com/)).
- **Wellness first, regulated product later:** Saccade sells a non-diagnostic wellness version through longevity practices ($62K ARR) while its FDA study runs. The wellness revenue pays for control-group data ([YC dir](https://www.ycombinator.com/companies/saccade)).
- **Defense and dual-use autonomy:** 10 kept companies (Degla, Aviern, Kairox, Caladh, Streamline, Foreshadow, Keres, Polemos, Orca, UXDuck). For example: [Degla](https://www.ycombinator.com/companies/degla-inc), [Aviern](https://www.ycombinator.com/companies/aviern), [Kairox](https://www.ycombinator.com/companies/kairox-systems), [Foreshadow](https://www.ycombinator.com/companies/foreshadow-industries), [Keres](https://www.ycombinator.com/companies/keres) (YC dir). The rest are linked in profile section F.

### Inferences
- The camera-AI companies sell through whoever already owns the customer relationship: security integrators (Synara) or the POS (Shire). For a two-founder team, distribution through an existing installer or platform looks like the repeatable wedge (opinion).
- Money-back guarantees appear exactly where AI accuracy is the buyer's main doubt. A guarantee is a cheap way to answer "what if it misses?" for Slip Log or Dock Witness (opinion).
- Almost every kept robotics application sells to a business. The only consumer robot is Rhem's, at $15–20K, and it isn't available until 2027. Consumer bets in this batch are wearables and interfaces, not robots (inference from the table).
- There are 19 enablers, and the service layer (Mantle, Asim, Avout, Deploy) shows that YC sees deployment, maintenance and financing as the bottleneck, not just models (inference).

### Gaps
- Without disclosed pricing for most companies, I can't compare unit economics across models.
- Whether the guarantees (Synara, Verdun) are insured or self-funded is not stated.

## Which companies overlap with our top 20 ideas (competitors or validation)?

### Takeaway
One near-direct competitor: **Kanopy vs Tree Sway**, both doing AI vegetation management for utilities. Strong validation, no direct clash:
- Talos for Equipment Ears (retrofit failure sensors, different asset class).
- Synara, Verdun and Shire for Slip Log and Kitchen check (AI on existing CCTV, different job).
- Bayworks for Heat-pump install QA (capturing technician work against manufacturer spec).
- Rhem for Dose Companion and fall detection (medication adherence inside a $15–20K robot).

No F26 company touches Damp Log, Pest Map, the livestock barn camera, weed-control retrofit, Charge Guard or the stove guard.

### Cited Findings
| Our idea | Overlapping F26 company | Relationship | Evidence |
|---|---|---|---|
| Tree Sway (vegetation risk for utilities) | **Kanopy** | **Direct competitor.** Its tagline is "AI-Powered Vegetation Management for Power Lines"; it uses existing drone, dashcam or phone video and sells to utilities, with a ~2,936-mile counter. Evardi (dropped; outage prediction agents for utilities) and Talos (pole sensors) are adjacent. | [Kanopy site](https://www.kanopy-ai.com/); [Evardi YC dir](https://www.ycombinator.com/companies/evardi); [Talos site](https://www.talos-us.com/) |
| Equipment Ears (walk-in cooler failure warnings) | **Talos**; Mantle Machines | Validation for the same technology on a different buyer. Talos retrofits vibration, magnetic flux and temperature sensors onto pumps and blowers for the grid. Mantle services "compressors and chillers" and restaurant automation for a flat monthly fee, so it could be a channel or a competitor for the service layer. | [Talos site](https://www.talos-us.com/); [Mantle site](https://www.mantlemachines.com/) |
| Slip Log (spill/ice detection on existing CCTV) | **Synara**, **Verdun**, Shire | Validation of the existing-camera wedge. Synara and Verdun do security only; Synara's examples include "Person down in a lobby" but no slip or spill detection. Synara's integrator white-label channel could be a route to market for us or a fast follower. | [Synara site](https://synaraops.com); [Verdun site](https://verdun.ai) |
| Dock Witness (freight-claim cameras at docks) | Synara, Verdun | Adjacent. Their end sites include warehouses and truck yards, but the job is security, not damage evidence. | [Synara site](https://synaraops.com); [Verdun site](https://verdun.ai) |
| Kitchen check (food-prep vision for QSR) | **Shire Intelligence**; Trepo | Closest adjacent. Shire uses restaurant CCTV for front-of-house (tables, guests, staff). Its site mentions no food safety or prep. Shire owns the POS and the cameras relationship, so it could extend into back-of-house. Trepo is a home kitchen camera for consumers. | [Shire site](https://shireintelligence.com/); [Trepo site](https://hellotrepo.com/) |
| Heat-pump install QA | **Bayworks** (pattern match) | Validation of the model in another trade: capture technician work (glasses, voice, video) as symptom → diagnosis → fix → outcome and standardize against manufacturer spec. It reached close to seven figures in cARR from dealerships. | [Bayworks YC page](https://www.ycombinator.com/companies/bayworks) |
| Dose Companion (medication adherence device) | **Rhem Labs** | Partial overlap. Rhosie does medication adherence and routines plus health sensors, at a $15–20K target price with beta in 2027. That validates the need; a single-purpose cheap device sits far below its price. | [Rhem site](https://rhem.ai) |
| Facility fall detection (assisted living) | Rhem Labs; Ascenix (software, not in candidates); Synara | Adjacent. Rhem targets homes and doesn't state fall detection. Ascenix builds incident reporting for senior homes from EHR data, so it is a possible integration partner or channel. Synara flags "person down" for security. | [Rhem site](https://rhem.ai); [Ascenix YC dir](https://www.ycombinator.com/companies/ascenix); [Synara site](https://synaraops.com) |
| Exact Match (replacement material copies for insurers) | Ageospatial; Hesper AI (software); Hundred (technology) | Same buyer, different job. Ageospatial gives underwriters building materials and roof condition from imagery and mentions no claims. Hesper investigates P&C claims. Hundred's tray-scan imaging is related technology. | [Ageospatial site](https://ageospatial.com/); [Hesper YC dir](https://www.ycombinator.com/companies/hesper-ai); [Hundred site](http://hundred.systems/) |
| Commercial laundry robot | Deploy Robotics; Theseus | Validation of the model. Deploy guarantees throughput with no capex and uses teleop fallback; Theseus charges "One monthly fee". Neither does laundry. | [Deploy site](https://deployrobotics.co/); [Theseus site](https://theseus.bot/) |
| Departure Check (van-stock check for trades) | Fleety (software, not in candidates); Rodeo (service vans as a target fleet) | Same buyer, different job. Fleety does dispatch for trades. | [Fleety YC dir](https://www.ycombinator.com/companies/fleety); [Rodeo site](https://www.rodeorobotics.com/) |
| Move the Shelf (warehouse lift-risk cameras) | Axonnic, Hemlock (EMG effort sensing); Synara (warehouse cameras) | Technology adjacent only. Axonnic captures "intent, effort and force" from muscle activity, but sells to robotics. | [Axonnic YC dir](https://www.ycombinator.com/companies/axonnic) |
| Grandparent Firewall (scam-call guard) | DeepMark (software, not in candidates); Raven | Adjacent. DeepMark is "Caller ID for Voice AI". Raven's AI phone "is on your calls", a possible platform. | [DeepMark YC dir](https://www.ycombinator.com/companies/deepmark); [Raven YC dir](https://www.ycombinator.com/companies/ravenphone) |
| Pet health via insurers (litter-box sensor) | Canos (dropped: blood test) | Same end market, different modality. YC funded a pet diagnostics company in this batch. | [Canos YC dir](https://www.ycombinator.com/companies/canos) |
| Stove guard | Trepo (loosely) | No real overlap. Trepo is a camera device on the kitchen counter for groceries. | [Trepo site](https://hellotrepo.com/) |
| Damp Log, Pest Map, livestock barn camera, weed-control retrofit, Charge Guard | none found | No F26 overlap in the 239-company directory, by keyword and manual read. | [yc-oss/api](https://github.com/yc-oss/api) |

### Inferences
- Tree Sway's differentiation needs rethinking. Kanopy already sells periodic video analysis to utilities. Tree Sway would have to be clearly different, for example continuous sensors for wind and sway, or a different buyer such as municipal street trees, rail or telecom (opinion).
- Slip Log and Kitchen check sit next to well-placed camera-AI companies (Synara with integrators, Shire with the POS). The risk is a fast follower rather than an incumbent. Partnering through integrators may beat competing with them (opinion).
- Having no overlap for Damp Log, Pest Map, Charge Guard and the livestock camera is neutral evidence. It doesn't show these markets are good (opinion; unknown is not a positive score).

### Gaps
- I didn't check whether Synara or Shire plan non-security or back-of-house features; their public sites mention none.
- Kanopy's pricing, customers and whether it works beyond power lines (the directory mentions pipelines and rail) were not confirmed.

## Inspiration: adjacent or untaken ideas suggested by the most interesting companies (all opinion)

### Takeaway
The most transferable playbooks:
- Bayworks: capture expert technicians, monetize the intelligence now.
- Synara: white-label AI monitoring for integrators, with a loss guarantee.
- Talos: retrofit sensors on existing critical equipment.
- Theseus and Deploy: no-capex monthly fee, with throughput guarantees and teleop fallback.
- Saccade: a wellness-first revenue bridge.

Each suggests a "same buyer, different job" or "same technology, different buyer" variant of our ideas. **Everything below is opinion.**

### Cited Findings
These are opinions anchored to the cited company facts above, not findings.
1. **Bayworks → "Bayworks for HVAC/heat-pump installs" (opinion).** Bayworks shows that dealers pay for capturing technician work against manufacturer spec ([YC page](https://www.ycombinator.com/companies/bayworks)). The untaken version is install capture for heat pumps, solar or EV chargers, sold to manufacturers, distributors or utility rebate programs that need proof of correct install. This upgrades our Heat-pump install QA from a checklist app to a capture-plus-verification product.
2. **Synara/Verdun → a non-security SKU sold through security integrators (opinion).** Integrators already bill monthly fees on installed cameras ([Synara site](https://synaraops.com)). Slip/spill detection (Slip Log) or dock damage evidence (Dock Witness) could be an add-on the same integrators resell. The buyer is the same; the job and the budget differ (risk management or claims, not security).
3. **Shire → back-of-house food-safety vision (opinion).** Shire covers front-of-house and doesn't mention food safety ([Shire site](https://shireintelligence.com/)). Kitchen check could target the same restaurant CCTV for prep, handwashing and temperature-log compliance, sold to QSR franchise operations or food-safety auditors. It could also integrate with a POS like Shire's rather than compete.
4. **Talos → small-asset retrofit sensors (opinion).** Talos goes after high-value grid assets ([Talos site](https://www.talos-us.com/)). The long tail of small commercial refrigeration (walk-ins in restaurants, c-stores and pharmacies) uses the same sensor types (vibration, magnetic flux, temperature). It could be paired with a service network like Mantle's, which already lists compressors and chillers ([Mantle site](https://www.mantlemachines.com/)). This strengthens Equipment Ears.
5. **Kanopy → vegetation risk for a different buyer or sensor (opinion).** Kanopy owns "existing video for utility right-of-way" ([Kanopy site](https://www.kanopy-ai.com/)). Possible untaken variants: continuous tree-sway or strain sensors on the highest-risk spans (a sensing approach rather than periodic video), or tree risk for cities' street trees, rail corridors or property insurers.
6. **Rhem Labs → a cheap single-job device for the same household (opinion).** Rhem bundles medication adherence and health sensing into a $15–20K robot arriving in 2027 ([Rhem site](https://rhem.ai)). A device under $300 that does medication dispensing plus fall alerting, sold through home-care agencies or Medicare Advantage plans, could be on the market years earlier. This is Dose Companion plus facility fall detection.
7. **Deploy/Theseus → a laundry robot under an outcome contract (opinion).** Copy Deploy's model of a guaranteed throughput, a failure judge and remote teleop fallback ([Deploy site](https://deployrobotics.co/)). Price folding per piece or per pound for commercial laundries rather than selling robots. This de-risks our commercial laundry robot idea.
8. **Hundred / Ageospatial → claims-time material matching (opinion).** Ageospatial gives insurers materials at underwriting and doesn't mention claims ([Ageospatial site](https://ageospatial.com/)). Hundred shows close-up imaging of a tray of samples is a sellable rig ([Hundred site](http://hundred.systems/)). Exact Match could be a phone-or-rig capture of a damaged tile or siding sample → SKU or closest match, sold to carriers' claims teams.
9. **Axonnic/Hemlock EMG → ergonomic lift-risk wearables for workers' comp insurers (opinion).** They capture muscle effort for robot training ([Axonnic YC dir](https://www.ycombinator.com/companies/axonnic)). The same signal could score lift risk in warehouses, an alternative sensor for Move the Shelf, with workers' comp carriers as the buyer.
10. **Saccade → wellness-first revenue for regulated pet or medication devices (opinion).** Saccade funds its FDA path with a wellness product sold through longevity practices ([YC dir](https://www.ycombinator.com/companies/saccade)). The same staging could work for a pet-health sensor (wellness via insurers first) or Dose Companion (adherence aid before any medical claims).
11. **Trepo → pricing benchmark for a consumer kitchen device (opinion).** Trepo sells a $99 device plus a $9.99 monthly subscription ([Trepo site](https://hellotrepo.com/)). A stove guard or Dose Companion with a similar price shape would sit in a familiar consumer price band.

### Inferences
- The strongest new framing for our list is "capture plus verification for skilled-trade installs", borrowed from Bayworks. Of these playbooks it is the only one with disclosed fast revenue in this batch (opinion).
- A second strong framing: sell through the party that already has the cameras or service relationship (security integrators, POS, field-service networks) instead of building direct sales (opinion).

### Gaps
- None of the ideas above has been tested with buyers. They are hypotheses for the scorecard, not evidence.
- I didn't check older YC batches or non-YC competitors for these adjacent ideas. This note covers F26 only.
