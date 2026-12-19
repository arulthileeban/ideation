# Product Hunt's physical AI launches cluster in memory wearables, robot tooling and agent-drivable hardware; camera-to-data services and AI-upgraded home sensors sit closest to our sensing angle

- **Space:** physical-ai
- **Date:** 2026-12-19
- **Type:** competitor map
- **Status:** draft

**Desk scan of Product Hunt listings, pulled through Product Hunt's MCP server on 2026-12-19 without signing in. Taglines and descriptions are the makers' own claims; points are upvotes, not sales. Which products count as physical AI, the cluster boundaries and every "read" are our opinion. Shortlist, park and reject calls belong to the repo owner.**

## Summary

- **Answer:** Product Hunt has a thin but real physical AI layer. Of 232 products returned by 45 searches, we class 71 as physical AI hardware or tooling [P01]. 53 of those 71 scored under 150 points [P01], and Product Hunt's audience is mostly software people, so the scan is a map of who is launching, not evidence of demand.
- **Crowded:** AI memory and voice wearables (10 products, including a Series A ring and an acquired pendant) [P03–P07], AI glasses with Meta, HTC and Even Realities present [P08–P10], and health-sensing wearables where Oura, Garmin and Google launch too [P20–P22].
- **New pattern:** hardware sold as something an AI agent can drive, over MCP or an SDK. Examples are a robot arm and camera kit, a ceiling-hung room robot, a pocket KVM that lets an agent use any screen, and a camera service that answers over MCP [P11–P15]. An agent-facing interface is becoming a selling point, not an extra.
- **Closest to our ideas:** Dialect (point a camera at a shelf or valve, describe what to watch, get a typed API) [P15] and Phare C1 (a multi-sensor smoke alarm that "detects fire, not toast") [P16] are new to the repo and sit next to idea 1 and the sensing thesis (D-003). Rhem Labs (a tabletop robot watching ageing parents' health) and Axonnic (forearm sleeves recording muscle signals as robot training data) are already in our YC scan [P17, P18, P27]. Nothing touches idea 2, and drones are thin for idea 3 [P25].
- **Next (opinion):** add Dialect and Phare C1 to idea 1's competitor checks; sign in to the Product Hunt MCP and run its Series A forecast on robotics and hardware; treat Product Hunt as a monthly watch feed alongside YC batches.

## Question

Which physical AI products have launched on Product Hunt in the last two years, how do they cluster, and what do they mean for our three potential ideas and the AI-interpreted sensing angle (D-003)?

This builds on the [YC physical AI scan](2026-12-17-yc-physical-ai-scan.md), which mapped 167 YC companies, and on [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md). Product Hunt adds indie, consumer and non-YC launches that a YC scan misses. Raw results are in the [search notes](../sources/2026-12-19-product-hunt-physical-ai-notes/search-results.md).

## Findings

### How we searched

- **Topic searches:** 40, run on 2026-12-19 over the last 730 days, up to 25 results each. They ran from "AI wearable", "home robot" and "robot training data" to "smart home sensor", "drone", "visual inspection" and "air quality monitor" [P01].
- **Category browses:** 5 (Physical Products, Wearables, Toys, Fitness, Webcams), over the last 365 days, sorted by points [P01].
- **Profiles:** 33 product profile lookups, used to check what a product does and whether it is hardware [P01].
- **What we could not run:** Product Hunt's Series A forecast (`find_investable_startups`) needs sign-in and returned 401 [P02].
- **Results:** 232 unique products. Most were software that matched loosely, such as browser inspectors for "visual inspection" or desktop pets for "AI toy". We classed 71 as physical AI, below.

### Clusters (our classification)

| Cluster | Count | Products (top launch points, latest launch, round as Product Hunt reports it) | Read (opinion) |
|---|---|---|---|
| Memory and voice wearables | 10 | Memoket Gem (489, 2026-05, seed), Fieldy (386, 2025-06), Omi (279, 2026-09, pre-seed), Stream by Sandbar ring (138, 2026-07, Series A), Bee (138, 2025-07, acquisition), Saveclip clip camera (137, 2025-10, pre-seed), OASIS 1 Ring (158, 2026-07), Tacit silent-speech headphones (123, 2026-12), Flic Cue voice button (74, 2026-11, crowdfunding), Aura pendant (66, 2026-12) | Crowded; differentiation is form factor (ring, button, clip, headphones) rather than the AI |
| AI glasses | 6 | Ray-Ban Meta G2 prescription optics (108, 2026-04), VIVE Eagle (111, 2025-08), Even G2 (62, 2026-11, Series B), Ally Solos (126, 2025-08), Monako Glass for coding agents (162, 2026-06), Aria Gen 2 research glasses (163, 2025-03) | Large companies own the base; niches are accessibility and developer use |
| Companion devices and AI pets | 6 | Casio Moflin (173, 2025-10), AIBI Pocket (131, 2025-08), EBO X family robot (123, 2025-01), rabbit (192, 2025-06), Ghost Core on-device AI computer (190, 2026-10, seed), Nuv1 DIY companion (68, 2026-12) | Consumer novelty; no work buyer |
| Humanoids | 6 | Unitree G1 (303, 2025-07), 1X (278, 2025-02, Series B), Figure (140, 2025-02), Protoclone (170, 2025-03), Asimov 1 (129, 2026-10), Realbotix (112, 2025-06) | Capital-heavy; launches here are showcases |
| Work robots | 4 | Axol dual-arm robot by Almond (147, 2026-06, seed, YC), Salem Robotics hazardous-facility surveys (77, 2026-08, seed), QuikBot last-mile delivery (68, 2026-05), Stringman cable-driven room robot with MCP control (83, 2026-11) | Few launch on Product Hunt |
| Agent-to-hardware and robot developer tooling | 10 | Drift robot simulation agent (228, 2026-03, seed), OLO Robotics browser control (116, 2026-06, seed), NanoKVM-Go (114, 2026-07, crowdfunding), ESP-Mosaico agent dev board (110, 2026-10), Sentinel teleoperation by Avea (101, 2026-06, seed, YC), Hebbian RUA open-source arm control (93, 2026-12, YC), Arduino (86, 2026-03, Series B), Microflow (83, 2026-07), BotBot open-source legged-robot brain (75, 2026-02), Kodro robot-coding simulator (73, 2026-09) | All 10 launched in 2026; open source and MCP are common |
| Robot data, models and simulation | 10 | SIMA 2 (206), Gemini Robotics 2.5 (170, 2026-11), Odyssey 3 world model (158, 2026-10, Series B), Gemini Robotics (143), Magma (107), Voxel51 multimodal data platform (101, 2026-10, Series B), HFlow robotics data pipelines (89, 2026-08, seed), Axonnic muscle-sensing sleeves (81, 2026-10, YC), Zibra AI (69, 2026-04), Trossen ML kits (66, 2025-09) | Picks and shovels; large labs launch models here for attention |
| Camera-to-data and inspection | 5 | Behold wildlife camera (138, 2025-09), sizeless trench video to CAD (88, 2026-09, pre-seed, YC), Dialect camera-to-API (83, 2026-11), Ailyssa construction CCTV safety (74, 2026-05, seed), Litmus NVR free AI video recorder (56, 2026-10) | Closest to the sensing thesis; mostly software on existing cameras |
| AI-upgraded home sensing and care | 2 | Phare C1 smoke alarm (105, 2026-10, seed), Rhem Labs tabletop health robot (100, 2026-10, YC) | Exactly the "ahead of its time, works now with AI" pattern; thin on Product Hunt |
| Health-sensing wearables | 9 | Oura (317, 2026-05), Eight Sleep (155, 2025-05, Series C), Garmin CIRQA screenless band (110, 2026-07), AWEAR ear-worn EEG (97, 2026-05, pre-seed), Google Fitbit Edge (96, 2026-10), INSPEC camera-based lucid dreaming device (77, 2026-04), Electrokare electrolytes from ECG straps (63, 2026-05, seed), Reborn Medical portable brain imaging (62, 2026-05), Chargerless Ray solar band (52, 2026-12, pre-seed) | Busy; small entrants win on one sensor or one constraint (no charging, no subscription) |
| Drones | 3 | Antigravity 8K 360° drone (145, 2025-12), DJI (119, 2026-04), Degla AI onboard autonomy (74, 2026-11, seed, YC) | Thin; Product Hunt is the wrong place to scan drones |

Sources for the table: [P01], with product claims in [P03–P27].

### Agent-drivable hardware

At least seven products present an AI-agent interface as the point of the product:
- Hebbian RUA: an agent can see the scene, preview poses and run arm motions from a CLI or SDKs [P11].
- Stringman: MCP control [P12].
- NanoKVM-Go: "acts as an open MCP server" for screen, keyboard and mouse control [P13].
- ESP-Mosaico: a dev board "built for agents" [P14].
- Dialect: serves camera readings over REST and MCP [P15].
- Monako Glass: runs coding agents from glasses [P09].
- Flic Cue: hands jobs to ChatGPT, Claude or your own agent [P07].

Opinion: for any sensing gadget we build, an MCP or agent endpoint is now table stakes for developer and prosumer buyers. It may also be a cheap distribution channel, since Product Hunt's own MCP lists products with MCP servers [P02].

### Fit with our ideas

| Idea | Relevant Product Hunt products | Effect (opinion) |
|---|---|---|
| [1. Loss evidence layer for commercial insurers](../../../POTENTIAL-IDEAS.md#1-loss-evidence-layer-for-commercial-insurers) | Phare C1 (fewer false alarms, learning detection) [P16]; Dialect (camera checks turned into a typed feed) [P15]; Ailyssa (hazard detection from construction CCTV) [P23]; Litmus NVR [P24] | Adds two candidate data sources or competitors. None pitches the evidence to insurers. |
| [2. Counter verdict for any product](../../../POTENTIAL-IDEAS.md#2-counter-verdict-for-any-product) | None found | No change to the [counter verdict market scan](2026-12-18-counter-verdict-market-scan.md). |
| [3. Position trust layer for drones and robots](../../../POTENTIAL-IDEAS.md#3-position-trust-layer-for-drones-and-robots) | Degla AI onboard autonomy [P25]; Sentinel teleoperation [P26] | Weak signal; Product Hunt has almost no navigation or GNSS products. |
| Sensing gadgets (D-003) | Phare C1, Rhem Labs, Behold, INSPEC, Chargerless Ray [P16, P17, P19, P21, P22] | Confirms the pattern exists in market, mostly as single-purpose consumer devices from small teams. |

### Overlap with the YC scan

- **Already in our [YC scan](2026-12-17-yc-physical-ai-scan.md):** Rhem Labs, Axonnic and Degla (Fall 2026); Hebbian Robotics and Salem Robotics (Summer 2026); Almond, maker of Axol (Spring 2025); Avea, maker of Sentinel, which our notes record as acquired [P27].
  - Product Hunt does not mark Salem Robotics as YC, while our YC notes list it [P27].
  - Product Hunt marks sizeless as YC, but it is not in our scan. It may be in Winter or Spring 2026, the batches we could not cover. This is unverified.
- **New to the repo:** about 60 of the 71 products, including Dialect, Phare C1, Tacit, Chargerless Ray, Electrokare, Stringman and NanoKVM-Go.

### Launch volume

- **Count:** Product Hunt's Physical Products category holds 204 products whose latest launch fell in the last 365 days [P28].
- **By month:** counted by latest launch, the category had 9 to 18 a month from January to September 2026, then 26 to 29 a month in October to December [P28].
- **Not a trend:** recent months gain products that relaunched, and the category includes non-physical items such as games and books [P28]. Read it as activity, not as a growth rate.

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| P01. 45 searches returned 232 unique products; points, launch dates and rounds as listed | [Search notes](../sources/2026-12-19-product-hunt-physical-ai-notes/search-results.md) | 2026-12-19 | Product Hunt MCP `search_products`; relevance-ranked limited result sets; physical AI classification is ours |
| P02. Series A forecast needs sign-in; Product Hunt MCP can filter products with MCP servers | [Search notes](../sources/2026-12-19-product-hunt-physical-ai-notes/search-results.md); server at `https://mcp.producthunt.com/mcp` | 2026-12-19 | Direct tool calls; 401 on `find_investable_startups` |
| P03. Memoket Gem is an AI wearable linking conversations over time; 489 points, seed | [Product Hunt](https://www.producthunt.com/products/memoket-gem) | 2026-12-19 | Maker description |
| P04. Stream by Sandbar is a private voice ring; Series A per Product Hunt | [Product Hunt](https://www.producthunt.com/products/stream-stream-ring-by-sandbar) | 2026-12-19 | Maker description; round label from Product Hunt data |
| P05. Bee is an always-on AI wearable; latest round "acquisition" | [Product Hunt](https://www.producthunt.com/products/bee-7) | 2026-12-19 | Product Hunt data; acquirer not checked |
| P06. Omi is a conversation-capturing AI wearable; Fieldy a wearable meeting note taker | [Omi](https://www.producthunt.com/products/open-source-ai-necklace-friend); [Fieldy](https://www.producthunt.com/products/fieldy-ai) | 2026-12-19 | Maker descriptions |
| P07. Flic Cue voice button hands tasks to ChatGPT, Claude or your own agent; Tacit headphones read silently mouthed words with radio sensors | [Flic Cue](https://www.producthunt.com/products/flic-cue); [Tacit](https://www.producthunt.com/products/tacit-headphones) | 2026-12-19 | Maker descriptions |
| P08. Even G2 are 36 g display glasses with no camera; Series B per Product Hunt | [Product Hunt](https://www.producthunt.com/products/even-g2) | 2026-12-19 | Maker description |
| P09. Monako Glass is a 48 g Linux wearable for running coding agents, reservation-only | [Product Hunt](https://www.producthunt.com/products/monako-glass) | 2026-12-19 | Maker description; shipping not verified |
| P10. Ray-Ban Meta G2 prescription optics and VIVE Eagle AI glasses launched on Product Hunt | [Ray-Ban Meta](https://www.producthunt.com/products/ray-ban-meta-g2-blayzer-scriber-optics); [VIVE Eagle](https://www.producthunt.com/products/vive-eagle) | 2026-12-19 | Listings only |
| P11. Hebbian RUA is open source and lets an AI agent see, preview poses and run arm motions | [Product Hunt](https://www.producthunt.com/products/hebbian-rua) | 2026-12-19 | Maker description |
| P12. Stringman is a room-scale cable-driven pick-and-place robot with a 2 kg payload and MCP control | [Product Hunt](https://www.producthunt.com/products/stringman) | 2026-12-19 | Maker description |
| P13. NanoKVM-Go acts as an open MCP server giving agents screen and keyboard control | [Product Hunt](https://www.producthunt.com/products/nanokvm-go) | 2026-12-19 | Maker description; crowdfunding |
| P14. ESP-Mosaico is a modular development board "built for agents" | [Product Hunt](https://www.producthunt.com/products/esp-mosaico) | 2026-12-19 | Tagline; "ipo" round label likely refers to a parent company |
| P15. Dialect turns a camera view into a typed endpoint served over REST and MCP, nothing to train | [Product Hunt](https://www.producthunt.com/products/dialect) | 2026-12-19 | Maker description; accuracy unverified |
| P16. Phare C1 is a multi-sensor smoke and CO alarm with learning detection that cuts false alarms; seed | [Product Hunt](https://www.producthunt.com/products/phare-c1) | 2026-12-19 | Maker description |
| P17. Rhem Labs makes a tabletop robot to catch health and routine changes in ageing parents | [Product Hunt](https://www.producthunt.com/products/rhem-labs) | 2026-12-19 | Maker description |
| P18. Axonnic's forearm sleeve records EMG to build robot training datasets | [Product Hunt](https://www.producthunt.com/products/axonnic) | 2026-12-19 | Maker description |
| P19. Behold is a wildlife camera; INSPEC is a night-vision camera that detects REM sleep | [Behold](https://www.producthunt.com/products/behold-2); [INSPEC](https://www.producthunt.com/products/inspec-lucid-dreaming-device) | 2026-12-19 | Maker descriptions |
| P20. Oura, Garmin CIRQA and Google Fitbit Edge launched on Product Hunt in 2026 | [Oura](https://www.producthunt.com/products/oura); [Garmin CIRQA](https://www.producthunt.com/products/garmin-cirqa-smart-band); [Fitbit Edge](https://www.producthunt.com/products/google-fit-2) | 2026-12-19 | Listings only |
| P21. Chargerless Ray is a 7 g screen-free band charged by sunlight, $219, no subscription | [Product Hunt](https://www.producthunt.com/products/chargerless-ray) | 2026-12-19 | Maker description |
| P22. Electrokare estimates electrolytes from ECG straps; AWEAR is an ear-worn EEG wearable | [Electrokare](https://www.producthunt.com/products/electrokare); [AWEAR](https://www.producthunt.com/products/awear) | 2026-12-19 | Maker descriptions; clinical validity unverified |
| P23. Ailyssa detects construction safety hazards from CCTV feeds; seed | [Product Hunt](https://www.producthunt.com/products/ailyssa) | 2026-12-19 | Maker description |
| P24. Litmus NVR is free AI NVR software that indexes people and vehicles on existing cameras | [Product Hunt](https://www.producthunt.com/products/grablo-spot) | 2026-12-19 | Maker description |
| P25. Drone products found: Antigravity 8K 360° drone, DJI, Degla AI onboard autonomy | [Antigravity](https://www.producthunt.com/products/antigravity); [DJI](https://www.producthunt.com/products/dji); [Degla](https://www.producthunt.com/products/degla-ai) | 2026-12-19 | Listings only; three "drone" results in 730 days |
| P26. Sentinel by Avea is remote teleoperation software for robot fleets | [Product Hunt](https://www.producthunt.com/products/sentinel-10) | 2026-12-19 | Maker description |
| P27. Rhem Labs, Axonnic, Degla, Hebbian, Salem Robotics, Almond and Avea appear in our YC notes | [YC Fall 2026 notes](../sources/2026-12-17-yc-physical-ai-notes/yc-2026-fall.md); [YC Summer 2026 notes](../sources/2026-12-17-yc-physical-ai-notes/yc-2026-summer.md); [YC W25/X25 notes](../sources/2026-12-17-yc-physical-ai-notes/yc-2025-winter-spring.md); [YC thesis notes](../sources/2026-12-17-yc-physical-ai-notes/yc-thesis-and-outcomes.md) | 2026-12-19 | Internal cross-check by name search |
| P28. Physical Products: 204 products with latest launch in last 365 days; monthly counts 9–18 (Jan–Sep 2026) and 26–29 (Oct–Dec 2026) | [Search notes](../sources/2026-12-19-product-hunt-physical-ai-notes/search-results.md) | 2026-12-19 | Product Hunt facet by month of latest launch; includes non-physical items and relaunches |

## Implications

- **Idea 1:** add Dialect and Phare C1 to the competitor and data-source checks, and ask in insurer calls whether fewer false alarms or camera-to-API feeds change how they price risk.
- **D-003 sensing gadgets:** the market already has single-purpose AI sensing devices from small teams. Our angle needs a business buyer or a money-backed outcome, not another consumer gadget (opinion).
- **Any device we build:** ship an MCP or agent endpoint from day one; it is becoming expected in this audience (opinion).
- **Monitoring:** run this scan monthly with sign-in, adding the Series A forecast, and diff it against YC batches.

## Open questions

- What does Product Hunt's Series A forecast rank highest among robotics and hardware launches? This needs sign-in.
- Is sizeless in YC Winter or Spring 2026, the batches our YC scan could not cover?
- Do Dialect's camera endpoints hold up in real lighting and occlusion, and who pays for them today?
- Does Phare C1 sell through insurers or installers, or only direct to consumers?
