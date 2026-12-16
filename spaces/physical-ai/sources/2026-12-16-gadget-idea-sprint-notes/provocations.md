# Gadget idea sprint: provocations lens

**Date:** 2026-12-16
**Status:** loose brainstorm notes. Every idea here is **Speculative** and unvetted. Nothing has been checked with a buyer. Shortlist, park and reject calls belong to the user.
**Lens:** provocations, with three generators: (1) inversions of familiar gadgets, (2) non-human users, (3) forced mash-ups (two dead or faded gadgets from 1996–2026, plus one AI capability and one payer).
**Scope reminder:** gadgets that sense and interpret the physical world or act in it, for any buyer.
**Rules followed:** five web searches, used only for sparks (listed at the end). Facts from memory are tagged "(memory)". Rough or unknown numbers are written with "~" or "?". Ratings are opinions. None of these concepts repeats one from the excluded list. Where a concept sits next to an earlier one, the notes say so.

---

## A. Idea table (26)

Weirdness and plausibility use a 1–5 scale (opinion). Plausibility means "could a small team ship a version that someone pays for within ~2 years". It is not a measure of evidence.

| # | Generator | Name | One-line pitch | Lineage | Buyer → payer | Why now | Weird | Plaus |
|---|---|---|---|---|---|---|---|---|
| 1 | Inversion (serves the other party) | **Downstairs** | A floor puck that estimates what your downstairs neighbour hears from your footsteps, dropped toys and chair scrapes, and nudges you before it turns into a feud. | Minut-style party-noise sensors, which serve hosts (~2017, memory); handheld sound meters | Upstairs families with young kids → apartment builders, landlords and condo boards that inherit floor-noise disputes | Small on-device audio and vibration models can classify impact noise. In Korea, floor-noise disputes run to ~tens of thousands of complaints a year, and post-construction floor-impact testing started ~2022 (memory, ~) | 4 | 3 |
| 2 | Inversion (protects from surveillance, forgets on purpose) | **Polite Porch** | A doorbell camera that physically cannot see past your property line and forgets every face at midnight unless you pin an incident. | Ring (2013) and the neighbour-privacy backlash; the CJEU *Ryneš* ruling (2014), which held that home CCTV covering public space falls outside the household exemption (memory) | Renters and condo owners → HOA or condo boards that currently ban street-facing cameras | On-device segmentation can mask public space at the sensor, before anything is stored | 2 | 4 |
| 3 | Inversion (protects from surveillance) | **Locker Room Sentinel** | A camera-free ceiling node for changing rooms that detects active recording devices (smart-glasses radio signatures, lens glint) and alerts staff to a zone, never to a person's identity. | RF bug sweepers; the 2026 "Nearby Glasses" detector app ([search](https://www.malwarebytes.com/blog/news/2026/02/developer-creates-app-to-detect-nearby-smart-glasses)) | Gyms, pools, schools → their liability insurers | IDC reportedly put Q1 2026 smart-glasses market growth at ~167% year on year (secondary report via [search](https://fortune.com/2026/08/14/people-stop-filming-meta-pervert-glasses-privacy/); not opened) | 3 | 3 |
| 4 | Inversion (collectively owned) | **Street Ear** | A block-owned pole sensor that counts speeding cars using radar and sound, captures no plates or faces, and prints a petition-grade traffic study. | "Your speed" radar signs (memory); Ambient Orb (2002) as a shared display | Neighbourhood association, crowdfunded by residents → later the city traffic department | Cheap mmWave radar. Cities often require counts before they install traffic calming (memory) | 2 | 4 |
| 5 | Inversion (serves the other party) | **Beware of Dog, Actually** | A gate or doorbell add-on that knows whether the dog is loose in the yard right now and warns the arriving courier or visitor rather than the owner. | "Beware of dog" signs; Ring | Dog owners → home insurers paying dog-bite liability claims (~$1B+ a year in the US, memory, ~) | Cheap dog-vs-person vision. Carriers report ~5–6k postal-worker dog attacks a year (memory, ~) | 3 | 3 |
| 6 | Inversion (deliberately slow, analog-first) | **Crack Diary** | A stick-on camera that photographs one wall crack once a day for a year and tells you whether it is growing, seasonal or dormant before you pay for foundation work. | Avongard-style plastic tell-tale crack gauges (memory) | Homeowners and buyers in an inspection period → home inspectors who resell it | Sub-millimetre change detection with phone-grade optics, multi-year batteries, and a VLM that explains the pattern | 2 | 4 |
| 7 | Inversion (analog-first) | **Chalkboard Cart** | Write "milk, eggs, birthday candles" on a real chalkboard on the fridge; a small camera reads it and fills a grocery cart for one-tap approval. | Amazon Dash Wand (2017), Hiku scanner (2014) (memory) | Families → grocery delivery platforms (customer acquisition) | Handwriting VLMs read messy, multilingual lists. Parents want fewer screens in the kitchen (opinion) | 2 | 3 |
| 8 | Inversion (a smart home for no humans) | **Ghost Tenant** | A retrofit kit that keeps a vacant house "lived in": it flushes traps, runs taps, cycles HVAC, spots leaks, mould and pests, and writes a log the insurer accepts. | Lamp-timer occupancy simulators; leak sensors | Estates in probate, snowbirds, landlords between tenants → property insurers (vacancy clauses often apply after ~30–60 days, memory, ~) | Cheap valve actuators, plus VLM reading of pest and mould signs | 4 | 3 |
| 9 | Inversion (deliberately slow) | **The Darkroom** | A screenless first camera for kids. Photos come back a week later as a printed zine that the AI selects and captions. | Game Boy Camera (1998), disposable cameras, Google Clips (2017–2019), Dispo app (2021) (memory) | Parents → parents (gift) | Curation and captioning VLMs; parents pushing back on screens (opinion) | 2 | 3 |
| 10 | Non-human (livestock, chickens, crops, wildlife) | **Scarecrow That Learns** | A deterrent that experiments on the intruder. It tries light, sound, motion and water, measures how fast each animal leaves, and never repeats a pattern long enough for habituation to set in. | Contech ScareCrow motion sprinkler, propane cannons, Nite Guard lights (memory); AI predator alerts on the Coop CoopCam ([search](https://www.tractorsupply.com/tsc/product/coop-ai-powered-coopcam-2403811)) | Vineyards, berry farms, backyard flocks → growers; later airport wildlife programmes | On-device species ID plus bandit-style policy learning on a cheap board | 3 | 4 |
| 11 | Non-human (bees) | **Hornet Gate** | A hive-entrance camera that spots invasive hornets hunting at the entrance, logs them to a regional map, and helps volunteers triangulate nests. | VespAI research camera (Univ. of Exeter, ~2024, memory); hive monitors such as Arnia and BeeHero (memory); hive-sensing research ([search](https://arxiv.org/abs/2509.14061)) | Hobby and commercial beekeepers → national invasive-species programmes | The Asian hornet is spreading across Europe (memory); edge vision is cheap | 3 | 3 |
| 12 | Non-human (trees) | **Line Tree Listener** | A strap-on sway-and-lean sensor for trees near power lines. It learns each tree's natural sway frequency and flags root-plate loosening or decay before the tree fails. | Dendrometers; TreeTalker research nodes (memory); lidar tree scanning by Greehill/Davey and Treetronics ([search](https://www.cbsnews.com/minnesota/news/plymouth-ai-smart-tree-technology-health-greehill)) | Utility vegetation managers → electric utilities facing outage and wildfire liability | Cheap IMUs plus time-series models; wildfire liability is rising (memory) | 3 | 3 |
| 13 | Non-human (fish) | **Tank Doctor** | A magnetic tank camera that watches fish behaviour and skin (ich, fin rot, gasping), reads test strips, and tells a beginner exactly what to do. The store sells it with a fish-survival guarantee. | Seneye monitor (~2011, memory, ?), Neptune Apex (memory); AquariumAI ich/fin-rot dataset ([search](https://universe.roboflow.com/aquariumai/diseases-fe1dy)) | New hobbyists → aquarium retailers trying to cut refunds and churn | Fish-disease vision models, plus VLM coaching | 2 | 3 |
| 14 | Non-human (soil) | **Soil Stethoscope** | A buried microphone spike that listens to the soil (worms, roots, larvae) and turns the soundscape into a biodiversity index that regenerative farms can show buyers. | Soil eco-acoustics research (~2023–2024, memory); Edyn garden sensor (2015, memory) | Regenerative farmers → food brands paying premiums for verified soil health | Bioacoustic foundation models; brand regenerative-sourcing pledges (memory) | 4 | 2 |
| 15 | Non-human (backyard wildlife) | **Window Strike Sentry** | A window module that tracks birds on a collision course and flashes a pattern only in the last second, so the glass reads as a wall to the bird and stays clear to people. | UV window decals (memory); NYC Local Law 15 of 2020 on bird-friendly glass (memory) | Glass-heavy offices and museums → building owners with bird-safe targets | US building collisions kill ~365–988M birds a year (Loss et al. 2014, memory); fast flight-path prediction on edge chips | 4 | 2 |
| 16 | Non-human (pets left alone) | **Call Home** | A dog-safe button-and-camera puck that a home-alone dog can press to "call" its person. The AI triages the call (bored, anxious, needs to go out) and decides whether to ring the human, drop a treat or play a familiar voice. | DogPhone (Univ. of Glasgow, 2021, memory); FluentPet talking buttons; Bow-Lingual (2002) | Owners of dogs with separation distress → pet insurers or vet behaviourists | Behaviour classification from video and audio; post-2020 separation-anxiety cases (memory, ~) | 5 | 2 |
| 17 | Non-human (lawns) | **Night Greenkeeper** | A night rover that scans golf greens with a multispectral camera, catches turf disease before it is visible, and spot-sprays only the patch. | Robomow (memory, ?); Lytro-era computational imaging | Golf course superintendents → the course, which carries large turf-chemical budgets (memory, ~) | Cheap multispectral sensors plus robot-mower navigation | 2 | 3 |
| 18 | Non-human (livestock) | **Welfare Black Box** | A sealed logger for livestock trailers that records heat, ammonia, vibration and animal posture (falls, piling) over the whole trip, as proof for welfare-certified brands. | Truck tachographs; cold-chain loggers | Haulers → welfare certifiers and meat brands | Posture vision in low light; tighter EU transport-welfare rules under discussion (memory, ?) | 2 | 3 |
| 19 | Mash-up | **Bedtime Alarm** | A child's nightlight plush that hears the home smoke alarm, then wakes the child in a parent's voice using their rehearsed escape route. Once a month it runs a 2-minute drill game. | Furby (1998) + Nest Protect gen 1 (2013, recalled 2014, memory) + voice synthesis | Families → home insurers or fire-department risk-reduction programmes | In one study, far more children woke to a mother's-voice alarm than to a tone (Nationwide Children's, 2018, ~86% vs ~53%, memory, ~) | 3 | 3 |
| 20 | Mash-up | **Contents Ledger** | The robot vacuum already sees every room each week. This add-on turns that into a dated, private contents inventory for an insurance claim after a fire or burglary. | Google Clips (2017) + Roomba + VLM object ID | Homeowners → home and contents insurers | VLMs can name brand and model; contents are often under-insured (memory, ~) | 3 | 3 |
| 21 | Mash-up | **Poop Pathologist** | Instead of only avoiding the dog's accident, the vacuum photographs and grades it (consistency, blood, worms, frequency) and opens a vet chat. Adjacent to Litter Sentinel; this one covers dogs and floors. | Roomba j7 poop avoidance (2021, memory) + Petnet SmartFeeder (service collapsed 2020, memory) + stool-grading VLM | Dog owners → pet insurers (early GI detection) | Poop detection already ships; only the purpose changes | 5 | 3 |
| 22 | Mash-up | **Compostagotchi** | A kitchen compost caddy with a face. It is happy with peels and sulks at plastic bags, and the city pays because contamination ruins organics loads. | Tamagotchi (1996) + Edyn sensor (2015) + VLM contamination check | Households → city organics programmes (for example under California SB 1383, memory) | VLMs can tell food scraps from film plastic; cities have diversion targets | 4 | 3 |
| 23 | Mash-up | **Kennel Rounds** | A quiet night robot that walks shelter kennels after staff leave, drops treats, plays recorded voices, and writes each dog's "who I am at night" adoption note. | Sony AIBO (1999) + Petnet SmartFeeder + VLM behaviour notes | Municipal shelters → adoption platforms or shelter foundations | Cheap quadruped and wheeled bases; behaviour summarisation | 4 | 2 |
| 24 | Mash-up | **Commons Mower** | One robot mower owned by a cul-de-sac. It crosses driveways and gates on a schedule and mows 6–10 small lawns. | Segway PT (2001–2020) + Robomow + cross-lot navigation | Neighbours → HOA | RTK-free vision navigation on new mowers (memory); robot mowers are too expensive for one small lawn (opinion) | 3 | 2 |
| 25 | Mash-up | **Plantagotchi Warranty** | Plant shops sell a clip-camera with each expensive plant. If the plant dies while you followed the clip's advice, the shop replaces it free, and it learns which plants to stop selling. | Tamagotchi + Parrot Flower Power (2013, memory) + VLM leaf diagnosis | Plant buyers → plant retailers | VLM leaf reading from a cheap camera; online plant shops pay for "dead plant" refunds (opinion) | 3 | 3 |
| 26 | Mash-up | **Morning Rabbit** | A camera-free bedside rabbit (radar presence only) that runs a child's morning routine and pings a parent, not the school, when the bus is about to be missed. Districts give it free to chronically absent families. | Clocky (2005) + Nabaztag (2005) + on-device LLM | Families → school district attendance offices | US chronic absenteeism ~doubled after 2020 (memory, ~); some state funding is tied to attendance (memory) | 4 | 2 |

### Mash-up generator: the raw combos (26 generated, 8 kept)

| # | Dead or faded gadget A | Dead or faded gadget B | AI capability | Payer | Result | Kept? |
|---|---|---|---|---|---|---|
| 1 | Tamagotchi (1996) | Parrot Flower Power (2013) | VLM leaf diagnosis | Plant retailer | Plantagotchi Warranty | Kept |
| 2 | Furby (1998) | Nest Protect gen 1 (2013) | Parent-voice synthesis | Home insurer / fire dept | Bedtime Alarm | Kept |
| 3 | Roomba j7 (2021) | Petnet SmartFeeder | Stool-grading VLM | Pet insurer | Poop Pathologist | Kept |
| 4 | Tamagotchi | Edyn (2015) | VLM contamination check | City organics programme | Compostagotchi | Kept |
| 5 | Sony AIBO (1999) | Petnet SmartFeeder | VLM behaviour notes | Shelter / adoption platform | Kennel Rounds | Kept |
| 6 | Google Clips (2017) | Roomba | VLM object inventory | Home insurer | Contents Ledger | Kept |
| 7 | Segway PT | Robomow | Cross-lot navigation | HOA | Commons Mower | Kept |
| 8 | Clocky (2005) | Nabaztag (2005) | On-device LLM routine coach | School district | Morning Rabbit | Kept |
| 9 | Bow-Lingual (2002) | Ring Always Home Cam (2020, memory) | Bark classification | Landlord | Bark Ledger, an owner-side bark report | Cut: too close to Downstairs |
| 10 | HAPIfork (2013) | Vessyl (2014) | Portion estimation | School food-service contractor | Tray-return waste auditor | Cut: Leanpath/Winnow already do this (memory) |
| 11 | Game Boy Camera (1998) | Pokéwalker (2009) | Species ID | School district | Schoolyard Naturalist | Cut: iNaturalist/Seek cover most of it (memory) |
| 12 | Kinect (2010) | Wii Balance Board (2007) | Pose estimation | Medicare Advantage | Fall-risk mat | Cut: crowded and close to the excluded PERS concepts |
| 13 | Ambient Orb (2002) | Chumby (2008) | Summarisation | Electric utility | Grid mood lamp | Cut: Ambient already did an energy orb (memory) |
| 14 | Nabaztag | Mother by Sen.se (2014) | Bioacoustics | Audubon | Dawn-chorus counter | Cut: BirdNET-Pi / BirdWeather exist (memory) |
| 15 | Juicero (2016) | Vessyl | NIR spectroscopy | Avocado packer | Ripeness Oracle fruit bowl | Cut: weak payer |
| 16 | Narrative Clip (2013) | Pleo (2007) | VLM | Zoo | Animal-eye enrichment cam | Cut: no clear job |
| 17 | Lytro (2012) | Kuri (2017) | Gaussian splatting | Listing agent | Robot home tour | Cut: Matterport plus phones already cover it |
| 18 | Segway PT | Google Glass (2013) | VLM | City ADA office | Sidewalk barrier auditor | Cut: Project Sidewalk overlaps (memory) |
| 19 | Juicero | HAPIfork | Date and label reading | Food bank | Expiry Reader intake bench | Cut: plausible but dull; revisit if the food-bank angle comes up |
| 20 | CueCat (2000) | Amazon Dash Wand (2017) | Handwriting VLM | Grocer | Chalkboard Cart | Moved to the inversions |
| 21 | Owlet Sock 2 (pulled 2021, memory) | Moocall | Anomaly detection | Dairy co-op | Udder and calving watch | Cut: crowded |
| 22 | Lily drone (2015) | Ambient Orb | Bird ID | Vineyard | Hazing drone | Merged into Scarecrow That Learns |
| 23 | Jibo (2017) | Sense by Hello (2015) | Sleep radar | Hotel | Room sleep concierge | Cut: no payer |
| 24 | Robosapien (2004) | iRobot Looj (2007) | VLA | Home insurer | Gutter robot for post-hail roof checks | Cut: drones already inspect roofs (memory) |
| 25 | Microsoft SPOT watch (2004) | Tile | LLM | Ski resort | Lost-child finder | Cut: tracks people |
| 26 | Moxie (2020) | Bow-Lingual | Speech LLM | Pet behaviourist | Talking-robot dog trainer | Cut: Call Home covers the stronger version |

---

## B. Top 5, expanded (all Speculative)

**1. Scarecrow That Learns** (an adaptive, habituation-proof deterrent)
- **How it works:** a solar mast with a camera, microphone and IR runs on-device species ID. It controls interchangeable actuators: strobe, directional speaker, pop-up inflatable, water jet and an optional drone. Each intrusion is treated as a trial. A bandit-style policy picks a stimulus, measures time-to-leave for that species (and, where possible, that individual), and rotates stimuli before the animal habituates.
- **First customer:** small wine-grape or blueberry growers losing fruit to birds, or backyard flock owners losing hens to foxes and raccoons. Airport wildlife programmes come later (regulated, slow).
- **Price guess:** ~$400–900 per mast plus ~$10–30 a month; farm pricing per acre is ?.
- **2-week test:** lend 3 masts to 2 farms before harvest, or to 10 flock owners. Run them beside the farms' existing static deterrent and plot time-to-leave over 14 days. If the static deterrent's effect fades while ours does not, that is the signal.
- **What kills it:** animals habituate to every stimulus within weeks anyway; noise ordinances; protected-species rules limit tactics (for example on migratory birds); farm budgets are seasonal.

**2. Downstairs** (a puck that hears your floor the way your neighbour does)
- **How it works:** a puck sits on the upstairs floor. A one-time 10-minute calibration, with a second puck downstairs and the neighbour's consent, learns how floor impacts become sound in the room below. After that, only the upstairs puck runs. It classifies heel strikes, jumps, drops and chair drags, estimates the level below, and nudges with light or haptics. A kids' "ninja feet" game and a weekly quiet score can be shared with the neighbour as a goodwill gesture.
- **First customer:** families with young kids in Korean apartments, through a large builder or the floor-noise mediation channel (memory). Second market: US condo boards with hardwood-floor rules.
- **Price guess:** ~$79 retail, or given free by a builder or landlord.
- **2-week test:** recruit 10 stacked unit pairs through a parenting forum. The downstairs household keeps a diary of disturbances. In week 1 the upstairs puck stays silent; in week 2 it nudges. Compare diary counts.
- **What kills it:** kids ignore the nudges; calibration does not hold across rooms; the relationship is already broken; builders refuse anything that implies their floors are thin.

**3. Bedtime Alarm** (a smoke-alarm repeater in a parent's voice)
- **How it works:** a nightlight plush in the child's room listens for the standard smoke (T3) and CO (T4) alarm patterns. It does not replace a listed alarm. On detection it speaks in a parent's voice, recorded or synthesised, using the child's name and their practised route. It also lights the path and calls the parents. A monthly drill game makes the route familiar.
- **First customer:** a fire department's community risk-reduction programme, since departments already hand out alarms (memory). Next is a home insurer's family segment.
- **Price guess:** ~$49–69 retail, with an insurer subsidy (?).
- **2-week test:** 20 families run a planned, parent-supervised nighttime drill with the plush and report wake and exit times. In parallel, pitch 5 fire departments and 3 insurers with a landing page and measure replies.
- **What kills it:** life-safety liability and listing requirements; existing vocal alarms may already deliver most of the gain; insurers may not price it.

**4. Locker Room Sentinel** (camera-free detection of recording devices)
- **How it works:** a ceiling node scans BLE and Wi-Fi for known smart-glasses and action-cam signatures, sweeps IR for retroreflective lens glint, and listens for shutter sounds. It has no camera. It alerts staff to a zone ("bench row C"), never to a person.
- **First customer:** a regional gym chain or a university aquatics centre; school districts later.
- **Price guess:** ~$300–600 per node plus ~$20 per node per month.
- **2-week test:** a bench test against ~5 glasses models and ~10 phones at locker-room distances, plus 10 calls to gym managers and their insurers about smart-glasses incidents and current policy.
- **What kills it:** false positives from glasses that are only carried in a bag; vendors hiding radio signatures; phones, which dominate and are hard to detect; gyms settling for a sign on the wall.

**5. Line Tree Listener** (sway signatures for trees that can hit power lines)
- **How it works:** strap-on IMU and inclinometer nodes go on the "trees of concern" within strike distance of a line. Each node learns its tree's baseline sway frequency and damping under wind, using a weather feed. Drift in frequency or lean after a storm flags root-plate damage or decay and re-ranks the trim crew's list.
- **First customer:** a rural electric co-op or municipal utility with tree-caused outages. City foresters running lidar-scan programmes are a second route ([search](https://www.cbsnews.com/minnesota/news/plymouth-ai-smart-tree-technology-health-greehill)).
- **Price guess:** ~$50–150 per node plus a per-tree yearly fee (?).
- **2-week test:** instrument 20 trees in one windy corridor, including several an arborist has already flagged. See whether the flagged trees show distinct sway signatures over 2 weeks of wind. Interview 5 utility vegetation managers.
- **What kills it:** the signal cannot be separated from wind noise; periodic lidar or arborist surveys are cheaper per tree; installation labour across many trees; utility procurement cycles.

---

## C. Wild cards (unhinged allowed, all Speculative)

1. **Crow Contractors.** A vending machine that pays crows in peanuts for every cigarette butt they drop in, with vision checking each deposit. City sanitation pays per kilo of litter collected. Lineage: a Swedish start-up reportedly trialled crows picking up cigarette butts in ~2022 (memory, ?). The gadget becomes a labour market for birds.
2. **Tree Lawyer.** A sensor bundle strapped to a 200-year-old tree that represents the tree's interests. It logs root-zone stress and files public comments with the planning commission when construction threatens it, funded by a conservancy trust in the tree's name. Lineage: rivers granted legal personhood, such as the Whanganui in 2017 (memory). The gadget is the tree's voice in civic process.
3. **Barnyard Seismograph.** Collars on goats, cows and dogs across a region pool their restlessness into a crowd-sourced, probabilistic earthquake and storm early-warning feed, paid for by regional emergency agencies. Lineage: a ~2020 Max Planck study reported farm animals growing restless before some quakes (memory, ?). It probably does not work, which is what makes it fun.

---

## D. The pattern this lens reveals

Most of the strongest provocations move the AI away from watching the owner and towards mediating between two parties who cannot talk to each other (upstairs and downstairs, a farm and a fox, a tree and a utility, a sleeping child and an alarm), so the natural payer is whoever currently absorbs the cost of that miscommunication, not the person who installs the gadget.

---

## Sparks (searches run 2026-12-16; result summaries only, pages not opened)

1. Discontinued and failed gadgets roundups: [Gadget Review, 2000s tech that died](https://www.gadgetreview.com/technologies-that-built-2000s-and-then-died); [Scientific American, Gadget Failure Hall of Fame](https://www.scientificamerican.com/article/pogue-the-gadget-failure-hall-of-fame/)
2. Hive acoustic and sensor monitoring: [arXiv 2509.14061 (queen detection from hive sensors)](https://arxiv.org/abs/2509.14061); [we4bee report](https://www.mathematik-informatik.uni-wuerzburg.de/en/news/messages/single/news/we4bee-report-2023/)
3. Anti-surveillance wearables and smart-glasses detection: [Fortune, 2026-08-14](https://fortune.com/2026/08/14/people-stop-filming-meta-pervert-glasses-privacy/); [Malwarebytes, Nearby Glasses app](https://www.malwarebytes.com/blog/news/2026/02/developer-creates-app-to-detect-nearby-smart-glasses); [PetaPixel, anti-facial-recognition glasses](https://petapixel.com/2026/07/23/these-anti-facial-recognition-glasses-block-surveillance-cameras/)
4. Fish-disease vision and AI chicken coops: [Roboflow AquariumAI diseases dataset](https://universe.roboflow.com/aquariumai/diseases-fe1dy); [Tractor Supply, Coop AI CoopCam](https://www.tractorsupply.com/tsc/product/coop-ai-powered-coopcam-2403811)
5. Urban tree-health sensing: [CBS Minnesota, Plymouth and Greehill](https://www.cbsnews.com/minnesota/news/plymouth-ai-smart-tree-technology-health-greehill); [FAPESP, urban tree management (Treetronics)](https://revistapesquisa.fapesp.br/en/innovative-solutions-improve-urban-tree-management/)
