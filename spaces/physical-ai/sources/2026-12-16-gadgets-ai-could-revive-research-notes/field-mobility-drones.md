# Outdoor/field machines, personal mobility and drones (1996–2026): ahead-of-their-time cases and whether AI can revive them

Research notes, 2026-12-16. Scope: outdoor and field machines, personal mobility devices and drones launched 1996–2026. Indoor workplace robots and medical/assistive devices are excluded (other researchers cover them). Status is as of 2026-12-16. Each source is dated by publication date where known. "(date not verified)" means the search result did not show a date and I did not open the page. "(accessed 2026-12-16)" marks undated company or reference pages. Everything under **Inferences** and every "Assessment" line is my opinion, not a sourced fact. About 26 web searches were used.

Tag key: **[C]** = consumer buyer, **[B]** = business buyer. Cause tags: **AI-fixable** = perception in unstructured outdoor scenes, autonomy/navigation, manipulation of variable objects, edge-case handling. **Not AI-fixable** = cost/ROI, battery/energy, regulation, safety liability, seasonality, business model, execution/funding.

---

## Q1. Candidate list: which outdoor/field machines, mobility devices and drones solved a real problem but were early?

### Takeaway
18 candidates qualify. About half failed or stalled for reasons AI does not fix: cost, regulation, the business model or funding. The strongest cases where AI was the missing piece are fruit harvesting, highway trucking, follow-me camera drones, wire-bound lawn mowers, plant-level weed spraying and sidewalk delivery. These six get deep profiles in Q4.

### Cited Findings

#### Summary table (facts; each row's sources are in the entry below it or in the Q4 profile)

| # | Candidate | Maker | Years (launch → status 2026-12) | Price / pricing model | Buyer tag (role) | Main failure type | Profile |
|---|---|---|---|---|---|---|---|
| 1 | Segway PT | Segway Inc. (later Segway-Ninebot) | 2001 → production ended July 2020 | ~$4,950–$5,000 at launch | [C] commuters/tourists; [B] police, security, tour operators | Not AI-fixable (cost, limited buyers) | Q1 |
| 2 | Lily Camera (follow-me drone) | Lily Robotics | Preorders from 2015 (year not verified) → shut down Jan 2017, never shipped | Preorder price not verified | [C] action-sports and travel consumers | Mixed: funding plus unproven autonomy | Q4 |
| 3 | Skydio R1 / Skydio 2 (survivor reference) | Skydio | R1 2018 → consumer exit Aug 2023; enterprise continues | R1 price not verified | [C] then [B] enterprise/public sector | Business focus, not AI | Q4 (with Lily) |
| 4 | Airware (enterprise drone OS) | Airware | Founded 2011 (not verified) → shut down Sep 2018 | Enterprise software/services; price not found | [B] enterprise inspection buyers (Caterpillar was an investor) | Not AI-fixable (business model, DJI hardware competition) | Q1 |
| 5 | Amazon Prime Air (early attempts) | Amazon | Announced 2013 (not verified) → 2026: Amazon targets 500 communities | Price not found | [C] recipients; Amazon is the operator | Mostly regulation (FAA BVLOS) | Q1 |
| 6 | Starsky Robotics (teleop plus highway autonomy trucks) | Starsky Robotics | 2016 → shut down 2020-03-19 | Freight service; price not found | [B] carriers/shippers | Mixed: ML edge cases plus capital | Q4 |
| 7 | Amazon Scout and early sidewalk delivery robots | Amazon; Starship (founded 2014) | Scout unveiled 2019 → field tests ended Oct 2022 | Price not found | [C] recipients; [B] retailers, campuses, food platforms | Business model (Scout); autonomy partly | Q4 |
| 8 | Abundant Robotics apple harvester | Abundant Robotics (SRI spinout) | 2015 or 2016 (sources conflict) → shut down July 2021 | Price not found | [B] apple growers/orchard managers | Stated: funding and traction. Underlying: manipulation throughput | Q4 |
| 9 | Harvest CROO strawberry harvester | Harvest CROO Robotics | Pre-commercial; trials through April 2025 | Planned per-use pricing, like paying pickers (2019) | [B] strawberry growers | Manipulation and throughput, plus funding | Q4 (with Abundant) |
| 10 | Root AI "Virgo" picker (borderline: greenhouse) | Root AI → AppHarvest | Acquired Apr 2021 → AppHarvest Chapter 11 July 2023 | Price not found | [B] greenhouse growers | Parent's business model | Q1 |
| 11 | Iron Ox (borderline/out of scope: indoor greenhouse) | Iron Ox | Founded ~2015 → layoffs 2022; 2023 Chapter 7 claim uncorroborated | Price not found | [B] produce buyers (it grew and sold produce itself) | Business model (indoor-farm economics) | Q1 |
| 12 | Blue River LettuceBot → See & Spray | Blue River (founded 2011) → John Deere | Acquired Sep 2017 for $305M → 5M acres in 2025 | Per-acre fee: $1 per fallow acre, $5 per in-crop acre (Deere guarantee program) | [B] row-crop farmers, custom applicators | Survivor: early ML vision that scaled after acquisition | Q4 |
| 13 | Boundary-wire robotic lawn mowers | Husqvarna (Automower), Friendly Robotics (Robomow), others | Solar mower marketed 1995, just before the window. Wire generation from late 1990s (exact years not verified). Wire-free from 2019–2020 | Price not found | [C] homeowners; [B] commercial grounds | AI-fixable (localization and perception) | Q4 |
| 14 | iRobot Looj gutter robot (plus pool robots) | iRobot | Launched in the 2000s (year not verified) → discontinued Feb 2017 | Price not found | [C] homeowners | Not AI-fixable (niche, seasonality, still needs a ladder) | Q1 |
| 15 | Built Robotics autonomous excavator (Exosystem) | Built Robotics | Founded 2016 (not verified) → pivoted to RPD 35 solar piling (launched ~2022–23) | Price not found | [B] earthmoving contractors, then solar builders (e.g. Blattner) | Business focus: narrowed to a structured task | Q1 |
| 16 | SAM bricklaying robot; FBR Hadrian X (comparator) | Construction Robotics; FBR | SAM 2015 → status unknown. Hadrian X still pre-scale in 2026 | Price not found | [B] masonry contractors, homebuilders | Mostly not AI-fixable (ROI, partner and funding) | Q1 |
| 17 | Monarch Tractor MK-V (failed revival attempt) | Monarch Tractor | Early 2020s (year not verified) → assets to Caterpillar Apr 2026 | Moved toward autonomy software-as-a-service | [B] vineyard, orchard and dairy farmers | Not AI-fixable (manufacturing, business model) | Q1 |
| 18 | Autonomous boats (Mayflower; Saildrone and Sea Machines as revivals) | IBM/ProMare (Mayflower); Saildrone; Sea Machines | Mayflower ~2020–22 (not verified) → revival mainly in defense | Saildrone sells data-as-a-service ("ocean intelligence") | [B] navies, ocean-data buyers, shipbuilders | Regulation and market; little evidence found | Q1 |

#### 1. Segway PT (2001 → July 2020) [C][B]
- About 140,000 units sold over roughly two decades. Production ended in 2020 — [TechCrunch, 2020-06-23](https://techcrunch.com/2020/06/23/say-so-long-to-the-original-segway/). Hypebeast also reports "over 140,000" units and a $4,950 launch price — [Hypebeast, 2020-06](https://hypebeast.com/2020/6/segway-pt-personal-transporter-cancelled-tech-ninebot). Wikipedia-derived text says ~$5,000 — [Wikipedia, accessed 2026-12-16](https://EN.wikipedia.com/wiki/Segway).
- The last PT was due off the line on July 15, 2020, and 21 New Hampshire employees were laid off (per Fast Company, as relayed by [National Interest, 2020](https://nationalinterest.org/node/163332)). The PT made up only 1.5% of the company's 2019 revenue, and many units went to police and security agencies — [Hypebeast, 2020-06](https://hypebeast.com/2020/6/segway-pt-personal-transporter-cancelled-tech-ninebot); [Fortune, 2020-06-23](https://fortune.com/2020/06/23/the-segway-rolls-into-the-sunset/).
- The press called it "still ahead of its time" — [The Drive, 2020](https://www.thedrive.com/tech/34367/the-segway-is-dead-after-20-years-in-production-but-it-was-still-ahead-of-its-time).
- Failure causes: cost/price and narrow buyer base are **not AI-fixable** (sources above). I found no source in this pass for sidewalk-law restrictions or social stigma; see Gaps.
- Revival: no direct revival found. The maker now sells AI-navigated wire-free mowers under the Segway Navimow brand. It reports serving 400,000+ families in 40+ countries — [Navimow release via AAP/Cision, 2026-04-20](https://www.aap.com.au/aapreleases/cision20260420ae37205/).
- Assessment (opinion): AI-fit **low**. Self-balancing was never the bottleneck. A personal transporter has nothing to perceive or decide for a seated or standing rider. Revival crowding: not applicable. E-scooters took the use case.

#### 4. Airware (enterprise drone platform; shut down Sep 2018) [B]
- Raised about $118M from investors including Andreessen Horowitz, GV and Kleiner Perkins. It shut down in September 2018 — [TechCrunch, 2018-09-14](https://techcrunch.com/2018/09/14/airware-shuts-down/?guccounter=1). Caterpillar was also an investor, and about 120 employees lost jobs — [DroneLife, 2018-09-15](https://dronelife.com/2018/09/15/drone-company-airware-crashes/); [Inside Unmanned Systems, 2018](https://insideunmannedsystems.com/drone-startup-airware-shuts-down-operations/).
- It opened a Tokyo HQ with a Mitsubishi investment four days before the shutdown — [Global Venturing, 2018-09-19](https://globalventuring.com/blog/2018/09/19/airware-comes-crashing-down/?format=md).
- Cause: it built its own hardware, which could not compete with DJI, then pivoted to data and analytics services. This is **not AI-fixable** (business model, competition, funding) — [DroneDJ, 2018-09-17](https://dronedj.com/2018/09/17/airware-shuts-down-drone-business/); [The Drone Girl, 2018-09-14](https://www.thedronegirl.com/2018/09/14/airware-closing/).
- Remaining blocker today: routine BVLOS still needs waivers. The FAA's Part 108 final rule had not been published by 2026-12-09 and missed the 2026-12-07 statutory deadline — [UAV Coach, 2026-12](https://uavcoach.com/faa-misses-part-108-deadline/); [AvWeb, 2026-12](https://avweb.com/aviation-news/faa-misses-congressional-part-108-deadline/).
- Assessment (opinion): AI-fit **low–medium**. Autonomous inspection is better now. Skydio's pivot to enterprise and public sector (Q4) is the survivor version. Airware's own failure was hardware strategy and go-to-market, not perception.

#### 5. Amazon Prime Air (early attempts) [C recipient; Amazon operator]
- Amazon paused deliveries in College Station, TX and Tolleson, AZ in January 2025 to update MK30 software. The cause was an altitude-sensor problem: dust could produce bad position readings. Deliveries resumed about two months later after FAA approval — [Flying Magazine, 2025-01](https://www.flyingmag.com/amazon-temporarily-pauses-drone-delivery-service/); [NBC, 2025](https://www.nbcnewyork.com/news/business/money-report/amazon-resumes-drone-deliveries-after-two-month-pause/).
- In 2026, Amazon said Prime Air would reach 500 communities by year-end and had made "hundreds of thousands" of drone deliveries in 2026. It also launched in Darlington, England — [FreightWaves, 2026 (date not verified)](https://www.freightwaves.com/?p=578773). Amazon paused plans for a North Haven, CT site after resident and official concerns about noise and environmental impact — [AvWeb, 2026 (date not verified)](https://avweb.com/aviation-news/amazon-pauses-connecticut-drone-plans/).
- Walmart's Wing plus Zipline program passed 1 million drone deliveries on 2026-05-29, from 66 stores in four states — [Walmart, 2026-05-29](https://corporate.walmart.com/news/2026/05/29/walmart-celebrates-1-million-drone-deliveries-marking-a-major-milestone-in-customer-convenience). It reportedly passed 2 million by November 2026 — [PPC Land (date not verified)](https://ppc.land/zipline-wins-300-walmart-drone-delivery-sites-in-multi-year-deal/). See Gaps.
- Regulation: the Part 108 BVLOS NPRM was published 2025-08-07 — [DLA Piper, 2025-08](https://www.dlapiper.com/en/insights/publications/2025/08/faa-proposes-comprehensive-bvlos-uas-regulatory-framework). The final rule went to OIRA 2026-07-10 and is still unpublished as of December 2026. Operators still rely on Part 107 waivers and exemptions — [UAV Coach, 2026-12](https://uavcoach.com/part-108-stuck/); [The Drone U, 2026-12](https://www.thedroneu.com/blog/faa-part-108-bvlos-deadline-passes-final-rule-still-at-oira-auvsi/).
- Failure/stall causes: regulation (BVLOS), local community acceptance and noise are **not AI-fixable**. Sensor robustness in dust is partly **AI-fixable** (perception and edge cases).
- Assessment (opinion): AI-fit **low–medium**. Drone delivery was early mainly because of regulation and unit economics, not autonomy. Revival crowding is **high** and already at scale (Amazon, Wing, Zipline).

#### 10. Root AI "Virgo" (borderline: indoor greenhouse harvesting) [B]
- AppHarvest bought Root AI in April 2021 for about $60M ($10M cash, rest in stock). Root AI had raised $9.5M, drawn by interest in its Virgo harvesting system — [TechCrunch, 2021-04-08](https://techcrunch.com/2021/04/08/appharvest-buys-ag-robotics-firm-root-ai/amp/). AppHarvest filed Chapter 11 on 2023-07-24 — [Yahoo News, 2023](https://ca.news.yahoo.com/appharvest-bankruptcy-look-rise-fall-180124172.html); [Food Dive, 2023](https://www.fooddive.com/news/appharvest-bankruptcy-indoor-farming-martha-stewart-jd-vance/689040/).
- Cause: the parent's controlled-environment business model failed, which is **not AI-fixable**. Variable-fruit manipulation is an **AI-fixable** sub-problem, shared with Q4 profile A.
- Assessment (opinion): out of core scope because it is indoor. AI-fit for the picking task is **medium–high**, but this case says more about greenhouse economics than AI.

#### 11. Iron Ox (out of scope: indoor greenhouse; for completeness) [B]
- Laid off 50 staff, nearly half its workforce. Iron Ox told TechCrunch it had no intention of winding down. It used "Grover", a mobile robot, inside its greenhouses — [TechCrunch, 2022 (date not verified)](https://techcrunch.com/?p=2436362); [AgFunderNews, 2022](https://agfundernews.com/another-blow-for-indoor-farm-robotics-as-iron-ox-lays-off-nearly-half-its-staff). Bloomberg: "Venture Capital's AI-Run Lettuce Farms Start to Go Bust" — [Bloomberg, 2023-06-16](https://www.bloomberg.com/news/articles/2023-06-16/venture-capital-s-ai-run-lettuce-farms-are-starting-to-go-bust).
- A startup-failure site claims a Chapter 7 filing in Delaware in August 2023 — [IdeaProof, undated](https://ideaproof.io/failure/iron-ox). **Uncorroborated; do not treat as fact.**
- Assessment (opinion): exclude from the final list as indoor. The failure was indoor-farm unit economics, **not AI-fixable**.

#### 14. iRobot Looj gutter robot; robotic pool cleaners [C]
- iRobot discontinued Looj in 2017 — [The Robot Report, 2025-12](https://www.therobotreport.com/looking-back-irobot-scrapped-retired-robots-through-years/). It was quietly pulled from sale in February 2017, with support and accessories continuing — [blog post, 2017-06](https://techmediatainment.blogspot.ca/2017/06/irobot-discontinues-looj-gutter.html). An updated Looj had launched in 2012 — [TechCrunch, 2012-08-14](https://techcrunch.com/2012/08/14/irobot-releases-new-versions-of-its-vacuuming-robot-and-its-gutter-cleaning-robot).
- Pool robots were never a failed category. AI vision is being added as a premium feature. Beatbot's AquaSense 2 Ultra launched in early 2025 at $3,450 with 27 sensors including AI cameras — [Digital Trends, 2025-01](https://www.digitaltrends.com/home/beatbot-reveals-aquasense-2-series-pool-cleaners-ces-2025/). Its AquaSense X (CES 2026) can identify up to 40 debris categories — [Gizmodo, 2026-01](https://gizmodo.com/beatbots-new-pool-cleaning-robot-uses-ai-to-find-pool-debris-2000705768). Aiper claims #1 by global sales volume in 2025, citing Euromonitor; this is a company claim — [Aiper, accessed 2026-12-16](https://aiper.com/us/about-us).
- Looj causes (inference from the product's niche; no post-mortem found): seasonality, small market, and a human still had to climb a ladder to place it. All are **not AI-fixable**.
- Assessment (opinion): AI-fit **low** for gutters and **medium** for pools (debris recognition is an add-on, not an unlock). Pool revival crowding: **high** (many Chinese entrants).

#### 15. Built Robotics autonomous excavator → solar pile driver [B]
- First product: Exosystem, a retrofit kit that makes a standard excavator autonomous. Second: the RPD 35, a dedicated solar piling robot holding close to 200 piles. The company claims about 82% faster piling and 88% lower labor costs (unverified company figures) — [Wikipedia, accessed 2026-12-16](https://Www.wikipedia.org/wiki/Built_Robotics); [The Robot Report (date not verified)](https://www.therobotreport.com/built-robotics-develops-autonomous-solar-piling-robot/); [pv magazine, 2023-04-27](https://www.pv-magazine.com/2023/04/27/robotic-pile-driver-faster-than-manual-versions-says-us-startup).
- The company "now shifted their focus on pile driving for large solar farm projects" — [Sumitomo Corp. VISIONS, 2025-09/10](https://www.sumitomocorp.com/en/us/scoa/publications/VISIONS_10_2025_2). Blattner chose the pile drivers for solar projects — [ENR (date not verified)](https://www.enr.com/articles/61329-blattner-picks-autonomous-pile-drivers-from-built-robotics-for-solar-projects).
- Australia's ARENA funds up to AUD 14.5M for a Brisbane manufacturing hub, expected to make and deploy 12 robotic piling systems. A trial ran at Fortescue's Cloudbreak solar farm — [ARENA Gen 2 lessons-learnt report, 2025-07](https://arena.gov.au/assets/2025/07/Built-Robotics-Australian-Robotic-Piling-Deployment-for-Large-Scale-Solar-Lesson-Learnt-Report-2.pdf); [ARENA trial report](https://arena.gov.au/knowledge-bank/fortescue-solar-innovation-hub-built-robotics-trial-report/).
- Cause tag: the excavator product was not a public failure; the company re-focused. I found no post-mortem on why the excavator was de-emphasized.
- Assessment (opinion): AI-fit **medium**. The pivot shows a pattern: pick a repetitive, GPS-surveyed task (solar piling) over open-ended digging, where perception is hardest. Crowding: **low–medium** (only Built was sourced).

#### 16. SAM bricklaying robot (Construction Robotics, 2015); FBR Hadrian X [B]
- SAM laid bricks while a human mason did finishing work, and was reported to lay about three times as many bricks as a worker — [MIT Technology Review, 2015-09-02](https://www.technologyreview.com/2015/09/02/10587/robots-lay-three-times-as-many-bricks-as-construction-workers/). Some masons feared job losses — [Fortune, 2019-11-23](https://fortune.com/2019/11/23/construction-industry-robots-ai/).
- FBR signed a binding agreement with CRH Ventures in January 2024 that could deliver up to 300 Hadrian X robots to the US — [The Robot Report, 2024-01](https://www.therobotreport.com/fbr-prepares-to-deliver-hadrian-x-robotic-bricklaying-solution-in-the-u-s/). The CRH joint-venture option later lapsed — [iTiger (undated)](https://itiger.com/news/2512918254). FBR plans a Perth deployment — [Domain, 2026-02-03](https://domain.com.au/news/meet-hadrian-the-bricklaying-robot-that-can-build-a-house-in-a-day-1478063).
- Causes: ROI per site, a commercial partner pulling out, labor acceptance. All are **not AI-fixable**. Site variability is partly **AI-fixable**.
- Assessment (opinion): AI-fit **low–medium**. Brick placement is a structured task; the bottleneck is construction economics. Crowding: **low**.

#### 17. Monarch Tractor (a failed revival attempt) [B]
- Monarch warned staff in November 2025 it might lay off up to 102 employees or shut down (a WARN filing listed 89). It had lost its contract manufacturer after Foxconn sold the plant to SoftBank in August 2025. It was pivoting to autonomy software-as-a-service — [TechCrunch, 2025-11-19](https://techcrunch.com/2025/11/19/monarch-tractor-preps-for-layoffs-and-warns-employees-it-may-shut-down).
- A dealer, Burks Tractor, sued claiming "defective" vehicles; Monarch denied it. The assets were acquired by Caterpillar — [TechCrunch, 2026-04-15](https://techcrunch.com/2026/04/15/monarch-tractors-collapse-ends-in-with-an-acquisition-by-caterpillar/); [Equipment World, 2026-04](https://www.equipmentworld.com/business/mergers-acquisitions/article/15822489/monarch-tractor-bought-by-caterpillar).
- Causes: manufacturing, business model, and product reliability claims (disputed). These are **not AI-fixable**.
- Assessment (opinion): a warning that even in the 2020s "AI-native" field hardware fails on manufacturing and channel. Supports the claim that AI is necessary but not sufficient.

#### 18. Autonomous boats [B]
- Saildrone closed a $100M Series C, bringing total funding to $190M, to scale "ocean domain intelligence" — [Saildrone press release (date not verified)](https://www.saildrone.com/press-release/saildrone-announces-series-c-funding). Lockheed Martin invested $50M in October 2025 for Navy uncrewed surface vessel work — [MarineLink, 2025-10](https://www.marinelink.com/news/lockheed-martin-invests-m-saildrone-531729).
- Sea Machines supplies autonomy kits to shipbuilders. It reported first-part-of-2026 bookings 10x the same period of 2025 and a five-year US Special Operations Forces contract — [The Defense Post, 2026-09-14](https://thedefensepost.com/2026/09/14/sea-machines-us-maritime-autonomy/amp/); [Military.com, 2025-09-23](https://secure.military.com/daily-news/2025/09/23/future-of-crewless-naval-warfare-being-built-in-new-england.html).
- Assessment (opinion): the revival is real but **defense-led**. Civil maritime autonomy was not evidenced at scale in this pass. AI-fit **medium**. Crowding: **medium–high** in defense.

### Inferences
- (Opinion) The list splits into three groups. (a) **AI was the missing piece**: fruit picking, trucking autonomy, follow-me drones, wire-free mowers, plant-level spraying, sidewalk delivery. (b) **AI helps but the real block was elsewhere**: drone delivery (regulation), construction (ROI), autonomous boats (market and regulation). (c) **AI irrelevant**: Segway PT, Airware, Looj, Monarch, Iron Ox.
- (Opinion) Segway-Ninebot now leads wire-free mower volume (Navimow). The PT's maker moved into a category where AI perception is the core value.

### Gaps
- Launch prices not found for Lily, Skydio R1, Looj, early Automower/Robomow, SAM, Abundant, Starship and Prime Air. I did not search these specifically, to stay within budget.
- Exact launch years for the first Husqvarna Automower and Friendly Robotics Robomow are not verified. Wikipedia gives only the 1995 solar mower, which is outside the 1996 window.
- Segway PT regulatory and social-acceptance causes (sidewalk bans, "Segway stigma") are commonly cited, but I found no source this pass. Treat them as unverified.
- Mayflower Autonomous Ship: no results returned. Its years, outcome and lessons are unverified. Buffalo Automation was not checked.
- Kiwibot: not covered by any result. Its status, fleet size and funding are unverified.
- SAM's current status (discontinued or not) is unknown.
- Iron Ox's final status (Chapter 7 in 2023?) is not corroborated by a news or court source.

---

## Q2. Which failed mainly on perception/autonomy in messy outdoor conditions, and which on cost, regulation or business model?

### Takeaway
Few of these companies said outright that they failed on perception or autonomy. Starsky's founder came closest: he blamed the limits of supervised ML, with the cost of each improvement rising exponentially, alongside timing and capital. Abundant cited funding and traction, but its product was a manipulation-throughput problem. Wire-bound mowers worked around a localization gap. Lily's autonomy claims were challenged in court. Segway, Airware, Prime Air's early years, Amazon Scout, Iron Ox, AppHarvest, Monarch and construction robotics failed mainly on cost, regulation, business model or funding.

### Cited Findings

#### Mainly AI-fixable causes (perception, autonomy, manipulation, edge cases), often combined with funding
- **Starsky Robotics**: the founder's post argued that "supervised machine learning doesn't live up to the hype". He said the field faced exponential increases in the cost of improving AI, not exponential gains. He also blamed timing ("Timing, more than anything else") — [Mind Matters, 2020-03](https://mindmatters.ai/2020/03/star-self-driving-truck-firm-shuts-ai-not-safe-enough-soon-enough). Wikipedia's summary also cites falling investor enthusiasm, high capital needs and slow industry-wide technical progress — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Starsky_Robotics). Tags: autonomy and edge cases **AI-fixable**; capital and investor appetite **not AI-fixable**. The original Medium post (2020-03-19) returned HTTP 403 and could not be read directly.
- **Abundant Robotics**: the CEO said it was "unable to raise enough investment funding to continue development and launch a production system" — [Good Fruit Grower, 2021-07-02](https://goodfruit.com/abundant-robotics-closes-shop/). A memo said it could not develop market traction during the pandemic — [Fruit Growers News, 2021-07-07](https://fruitgrowersnews.com/news/abundant-robotics-discontinues-fruit-harvesting-business/). It used computer vision plus a vacuum end-effector — [The Robot Report, 2021-07](https://www.therobotreport.com/abundant-robotics-shuts-down-fruit-harvesting-business/). Tags: stated causes are funding and traction (**not AI-fixable**). The underlying need to reach production-grade throughput is **AI-fixable** (manipulation and perception). That second tag is my inference.
- **Fruit-harvest robots in general (2025–26)**: a 2026 field study says "low throughput and poor performance in challenging orchard environments" still hinder commercial adoption — [arXiv 2606.14089, 2026-06](https://arxiv.org/html/2606.14089). This supports tagging the category as perception- and manipulation-limited.
- **Lily Camera**: shut down after failing to fund manufacturing, despite $34M+ in preorders from 60,000+ customers — [TechCrunch, 2017-01-11](https://techcrunch.com/2017/01/11/unable-to-fund-production-of-its-camera-drone-lily-will-shut-down-and-refund-customers/). The SF District Attorney sued for false advertising, alleging the promo video used footage from other devices — [TechCrunch, 2017-01-12](https://techcrunch.com/2017/01/12/sf-district-attorney-lawsuit-against-lily-may-have-prompted-refund). Tags: funding **not AI-fixable**. Unproven follow-me autonomy is **AI-fixable**. Inference: the lawsuit allegation implies the product could not yet show what was promised.
- **Boundary-wire mowers**: early robotic mowers needed a user-installed border wire and mostly mowed in random patterns, running near-continuously on large lawns — [Wikipedia: Robotic lawn mower, accessed 2026-12-16](https://en.wikipedia.org/wiki/Robotic_lawn_mower). Tag: localization and perception, **AI-fixable** (fixed by 2019–2025 vision and RTK; see Q4 D).

#### Mainly not AI-fixable (cost/ROI, regulation, business model, funding)
- **Segway PT**: ~$5,000 price, ~140,000 units in ~20 years, 1.5% of the maker's revenue, buyers concentrated in police and security — [TechCrunch, 2020-06-23](https://techcrunch.com/2020/06/23/say-so-long-to-the-original-segway/); [Hypebeast, 2020-06](https://hypebeast.com/2020/6/segway-pt-personal-transporter-cancelled-tech-ninebot). Cost and market.
- **Airware**: own hardware could not compete with DJI; $118M burned — [TechCrunch, 2018-09-14](https://techcrunch.com/2018/09/14/airware-shuts-down/?guccounter=1); [DroneDJ, 2018-09-17](https://dronedj.com/2018/09/17/airware-shuts-down-drone-business/). Business model and competition.
- **Skydio consumer exit**: the CEO sunset the consumer business "to put everything we've got into serving our enterprise and public sector customers" — [TechCrunch, 2023-08-10](https://techcrunch.com/2023/08/10/skydio-closing-consumer-drone-business/); [PetaPixel, 2023-08-14](https://petapixel.com/2023/08/14/skydio-dips-from-the-consumer-drone-market/). Business focus. The autonomy worked.
- **Drone delivery / Prime Air**: BVLOS rule still not final in December 2026 — [UAV Coach, 2026-12](https://uavcoach.com/faa-misses-part-108-deadline/). Local opposition paused a Connecticut site — [AvWeb, 2026](https://avweb.com/aviation-news/amazon-pauses-connecticut-drone-plans/). Regulation and community acceptance.
- **Amazon Scout**: Amazon ended field tests in October 2022, about four years after unveiling it, and described it as "scaling back" — [The Robot Report, 2022-10](https://www.therobotreport.com/amazon-ends-testing-of-scout-delivery-robots/); [Digital Trends, 2022-10](https://www.digitaltrends.com/news/amazon-ends-field-tests-scout-delivery-robot/). Business-model and corporate cost decision.
- **Iron Ox / AppHarvest (Root AI)**: indoor-farm economics. AppHarvest went to Chapter 11 in July 2023 — [Food Dive, 2023](https://www.fooddive.com/news/appharvest-bankruptcy-indoor-farming-martha-stewart-jd-vance/689040/); [Bloomberg, 2023-06-16](https://www.bloomberg.com/news/articles/2023-06-16/venture-capital-s-ai-run-lettuce-farms-are-starting-to-go-bust).
- **Monarch Tractor**: lost its contract manufacturer and faced a dealer lawsuit; assets sold to Caterpillar — [TechCrunch, 2025-11-19](https://techcrunch.com/2025/11/19/monarch-tractor-preps-for-layoffs-and-warns-employees-it-may-shut-down); [TechCrunch, 2026-04-15](https://techcrunch.com/2026/04/15/monarch-tractors-collapse-ends-in-with-an-acquisition-by-caterpillar/).
- **FBR Hadrian X**: the CRH joint-venture option lapsed — [iTiger (undated)](https://itiger.com/news/2512918254). Partner and ROI.

#### 2022–2026 AI capabilities with production evidence (these address the AI-fixable causes)
- **Vision foundation model in the field**: Carbon Robotics launched its "Large Plant Model" on 2026-02-02. It is trained on 150M+ labeled plant images and powers LaserWeeder classification and targeting. Growers can retune it from 2–3 photos ("Plant Profiles") via a software update on existing machines — [TechCrunch, 2026-02-02](https://techcrunch.com/2026/02/02/carbon-robotics-built-an-ai-model-that-detects-and-identifies-plants/); [Business Wire, 2026-02-02](https://businesswire.com/news/home/20260202630325/en/Carbon-Robotics-Launches-the-Worlds-First-Ever-Large-Plant-Model); [AgFunderNews, 2026](https://agfundernews.com/frontier-ai-heads-to-the-farm-with-carbon-robotics-large-plant-model).
- **Production ML vision at scale**: See & Spray covered 5M+ acres in 2025, cutting non-residual herbicide use by nearly 50% on average (company-reported) — [Deere, 2025-11-04](https://www.deere.com/en/news/all-news/see-spray-technology-across-5-million-acres/).
- **Driverless highway autonomy in production**: Aurora runs 10 driverless routes and logged nearly 440,000 cumulative driverless miles by the end of June 2026 — [GCN, 2026-08-06](https://gcn.com/aurora-launches-second-generation-driverless-trucks/20501/). It reported 250,000+ driverless miles as of January 2026 with zero Aurora Driver-attributed collisions (company claim) — [Truckinginfo, 2026 (date not verified)](https://www.truckinginfo.com/news/aurora-heads-into-2026-with-big-plans-on-tap).
- **On-device vision navigation (consumer)**: Mammotion sells a vision-only mower that "requires zero setup, no wires, and no stations" — [Mammotion, accessed 2026-12-16](https://mammotion.com/). Volta's 2019 mower was the first commercially available one to navigate by visual perception without a perimeter wire — [Wikipedia: Robotic lawn mower, citing McElroy, Crop Science, 2025-05](https://en.wikipedia.org/wiki/Robotic_lawn_mower).
- **On-device debris recognition (consumer)**: Beatbot AquaSense X identifies up to 40 debris categories — [Gizmodo, 2026-01](https://gizmodo.com/beatbots-new-pool-cleaning-robot-uses-ai-to-find-pool-debris-2000705768).

### Inferences
- (Opinion) Perception-limited categories have mostly been unlocked by **task-specific deep vision models trained on large proprietary field datasets** (Deere, Carbon, Aurora, mower makers). General-purpose VLA or robot foundation models have not done this so far, as far as this pass found. See Gaps.
- (Opinion) Manipulation of variable objects (fruit) is the one AI-fixable cause not yet clearly solved at production scale (see Q4 A).
- (Opinion) For trucking and drones, AI progress was necessary, but the 2026 pacing items are regulatory and operational: hours-of-service treatment of in-cab observers, the Part 108 timing, and local acceptance.

### Gaps
- **No production evidence found** of VLA or robot foundation models (e.g. Physical Intelligence, Gemini Robotics) running commercially in outdoor field machines. I did not spend a search on it; another researcher may cover it. Treat any claim that VLAs fix fruit picking today as unverified.
- Independent (non-company) validation of See & Spray, Carbon and Aurora performance figures was not found; all figures are company-reported.
- No post-mortem found for the Looj, the Built excavator de-emphasis, or SAM.

---

## Q3. Where are revivals already deployed at scale?

### Takeaway
At-scale revivals (2025–2026): plant-level spraying (See & Spray, 5M+ acres in 2025); sidewalk delivery (Starship 10M+ deliveries and 3,000+ robots; Serve 2,000+ robots); drone delivery (Walmart's Wing and Zipline program, 1M deliveries by May 2026, reportedly 2M by November; Amazon targeting 500 communities); wire-free mowers (Navimow 400,000+ households); driverless trucks (Aurora, 10 routes, ~440k driverless miles, 200+ trucks targeted by end of 2026). Still pre-scale: fruit harvesting, bricklaying, solar piling and civil autonomous boats.

### Cited Findings

| Revival area | Who (2023–2026) | Scale evidence | Date | Source |
|---|---|---|---|---|
| Plant-level weed spraying | John Deere See & Spray (ex-Blue River) | 5M+ acres in 2025; ~31M gallons of herbicide mix saved (company estimate) | 2025-11-04 | [Deere](https://www.deere.com/en/news/all-news/see-spray-technology-across-5-million-acres/); [AgTechNavigator, 2025-11-10](https://www.agtechnavigator.com/Article/2025/11/10/john-deere-uses-ai-to-slash-farmers-input-costs) |
| Laser weeding | Carbon Robotics LaserWeeder | Fleet-trained foundation model (150M+ images); fleet size not found | 2026-02-02 | [TechCrunch](https://techcrunch.com/2026/02/02/carbon-robotics-built-an-ai-model-that-detects-and-identifies-plants/) |
| Sidewalk delivery | Starship Technologies | 10M+ deliveries; 3,000+ robots; 300+ locations; 8 countries; $50M Series C (Oct 2025), total >$280M | 2026-04 / 2026-06-05 / 2025-10-15 | [Starship, 2026-04](https://starship.xyz/press/autonomous-delivery-moves-into-the-mainstream-as-starship-technologies-passes-10-million-deliveries/); [Business Wire, 2026-06-05](https://www.businesswire.com/news/home/20260605921793/en/Starship-Technologies-Doubles-Down-on-Grocery-Delivery-in-EU-and-US-Markets); [Business Wire, 2025-10-15](https://www.businesswire.com/news/home/20251015387447/en) |
| Sidewalk delivery | Serve Robotics | 2,000+ robots in US markets (LA, Atlanta, DFW, Miami, Chicago, Fort Lauderdale) | 2025-12 | [The Robot Report](https://www.therobotreport.com/serve-robotics-has-deployed-2000-delivery-robots-across-u-s/) |
| Sidewalk delivery | Coco | In Chicago since Dec 2024; pedestrian friction; a robot "pileup" attributed to a deployment error | 2026-09-21 | [Axios Chicago](https://www.axios.com/local/chicago/2026/09/21/chicago-delivery-robots-coco-serve-robotics) |
| Drone delivery | Walmart with Wing and Zipline | 1M deliveries by 2026-05-29 (66 stores, 4 states); reportedly 2M+ by Nov 2026; Zipline +300 sites; Wing +150 locations | 2026-05-29 / 2026-11 | [Walmart](https://corporate.walmart.com/news/2026/05/29/walmart-celebrates-1-million-drone-deliveries-marking-a-major-milestone-in-customer-convenience); [DroneXL, 2026-05-31](https://dronexl.co/2026/05/31/walmart-1m-drone-deliveries-40/); [PPC Land](https://ppc.land/zipline-wins-300-walmart-drone-delivery-sites-in-multi-year-deal/); [Supermarket News](https://www.supermarketnews.com/grocery-technology/walmart-zipline-reach-agreement-to-add-300-drone-delivery-sites) |
| Drone delivery | Amazon Prime Air (MK30) | "Hundreds of thousands" of deliveries in 2026; 500-community target by year-end; UK (Darlington) launch | 2026 | [FreightWaves](https://www.freightwaves.com/?p=578773) |
| Wire-free robotic mowers | Segway Navimow; Mammotion; Husqvarna (EPOS/NERA) | Navimow: #1 wire-free retail volume in 2024 and 2025 (Euromonitor, per company), 400,000+ families. Mammotion: #1 wire-free revenue Jul 2024–Jun 2025 (Frost & Sullivan, per company); commercial mowers added Jan 2026 | 2026-04-20; accessed 2026-12-16 | [Navimow via AAP](https://www.aap.com.au/aapreleases/cision20260420ae37205/); [Mammotion](https://eu.mammotion.com/blogs/news/mammotion-world-no-1-wire-free-robotic-lawn-mower-brand) |
| Driverless trucking | Aurora Innovation | 10 driverless routes (TX, NM, AZ); ~440k driverless miles by end of June 2026; 200+ trucks targeted by end of 2026; customers McLane, Hirschbach (500-truck MOU, non-binding) | 2026-08-06 | [GCN](https://gcn.com/aurora-launches-second-generation-driverless-trucks/20501/) |
| Follow-me camera drones | Zero Zero Robotics HoverAir X1 | Indiegogo $1.7M+ from 5,000+ backers; Amazon retail since Oct 2023; "100k+ users" (company claim) | 2023-08 / 2023-10-11 | [PR Newswire, 2023-08](https://prnewswire.com/news-releases/after-raising-1-7m-on-indiegogo-zero-zero-launches-direct-sales-of-the-hoverairx1-pocket-sized-self-flying-camera-301899632.html); [DroneDJ, 2023-10-11](https://dronedj.com/2023/10/11/hover-x1-pocket-drone-buy/) |
| Fruit harvesting | advanced.farm (CNH), Tevel, USDA/MSU, Harvest CROO | Field trials and early commercial pilots only | 2025 | See Q4 A |
| Solar piling | Built Robotics | AUD 14.5M ARENA grant; 12 systems planned (Australia) | 2025-07 | [ARENA](https://arena.gov.au/assets/2025/07/Built-Robotics-Australian-Robotic-Piling-Deployment-for-Large-Scale-Solar-Lesson-Learnt-Report-2.pdf) |
| Autonomous vessels | Saildrone, Sea Machines | Defense-led; Lockheed $50M into Saildrone (Oct 2025); Sea Machines bookings 10x year on year (2026) | 2025-10 / 2026-09-14 | [MarineLink](https://www.marinelink.com/news/lockheed-martin-invests-m-saildrone-531729); [The Defense Post](https://thedefensepost.com/2026/09/14/sea-machines-us-maritime-autonomy/amp/) |

### Inferences
- (Opinion) The revivals at true scale all have three things in common: a **business or operator buyer, or a high-volume consumer good** with clear per-unit savings (per-acre fee, per-delivery cost, no wire install); **narrow and repeatable operating areas** (fixed truck lanes, geofenced campuses and neighborhoods, a known lawn); and **fleet data loops** feeding the models (stated explicitly by Carbon).
- (Opinion) Crowding: wire-free mowers and drone delivery are **very crowded**. Sidewalk delivery and trucking are **crowded, with capital-intensive leaders**. Weed control is **concentrated** (Deere, Carbon). Fruit harvesting is **open but technically unproven**.

### Gaps
- The Walmart "2M deliveries" figure comes via PPC Land's account of a 2026-11-06 Walmart release that I did not open. Treat it as reported, not verified.
- No independent fleet counts for Wing, Zipline, Coco or Carbon Robotics; no 2026 Serve fleet count.
- No unit sales for HoverAir or DJI Neo. DJI Neo (2024) is a likely mass-market follow-me revival but was not sourced this pass.
- One search summary mentioned a "multi-state lawsuit against the FAA" over Amazon's drone expansion. I could not identify the primary source, so it is excluded from findings.

---

## Q4. Deep profiles: the six strongest "AI was the missing piece" cases

### Takeaway
Ranked by how clearly AI was the missing piece (opinion): (A) fruit harvesting (Abundant, Harvest CROO), the highest AI-fit and least crowded, but not yet proven; (B) Starsky → driverless trucking, AI largely delivered, regulation and capital now gate it; (C) Lily → follow-me drones, solved and commoditizing; (D) wire-bound mowers → wire-free vision and RTK mowers, solved and very crowded; (E) Blue River → See & Spray and laser weeding, solved and at scale; (F) Amazon Scout → sidewalk delivery robots, solved enough, with city acceptance now the constraint.

### Cited Findings

#### A. Robotic fruit harvesting: Abundant Robotics (apples, 2015/16–2021) and Harvest CROO (strawberries) [B]
- **Machine and maker**: Abundant Robotics, an SRI International spinout in Hayward, CA. It used computer vision plus a vacuum end-effector that sucked apples off the tree — [The Robot Report, 2021-07](https://www.therobotreport.com/abundant-robotics-shuts-down-fruit-harvesting-business/). Founding year is 2015 per [CB Insights](https://www.cbinsights.com/company/abundant-robotics) but 2016 per [Fruit Growers News, 2021-07-07](https://fruitgrowersnews.com/news/abundant-robotics-discontinues-fruit-harvesting-business/) (conflict).
- **Years and status**: it put all IP and assets up for sale on 2021-06-29 and shut down in July 2021. Wavemaker Labs bought the IP (no staff). advanced.farm bought the harvester. Wavemaker later tried to relaunch the brand as "Abundant Robots" via equity crowdfunding — [The Robot Report (date not verified)](https://www.therobotreport.com/wavemaker-labs-acquires-ip-from-agtech-startup-abundant-robotics/); [Good Fruit Grower, 2021-07-02](https://goodfruit.com/abundant-robotics-closes-shop/).
- **Price/pricing**: not found for Abundant. Harvest CROO's 2019 plan was for growers to pay per use, the way they pay human pickers — [Fruit Growers News, 2019-03](https://fruitgrowersnews.com/article/harvest-croo-robotics-strawberry-harvester-nears-fruition/).
- **Buyer**: [B] apple and strawberry growers, orchard and farm managers.
- **Problem and demand evidence**: Abundant had "a series of promising commercial trials" with prototype harvesters (no figures given) — [Good Fruit Grower, 2021-07-02](https://goodfruit.com/abundant-robotics-closes-shop/). Roughly 70% of the US strawberry industry is reported to back Harvest CROO — [The Packer, 2025-04](https://www.thepacker.com/news/produce-crops/harvest-croo-demonstrates-commercially-viable-automated-strawberry-harvesting). Harvest CROO's machine is 32 ft × 18 ft with 16 robots and is claimed to replace 6–10 pickers — [Produce Blue Book, 2025](https://www.producebluebook.com/?p=341058). Labor-shortage statistics for harvest work were not gathered (gap).
- **Why it failed/stalled**:
  - Funding and traction, **not AI-fixable** — [Good Fruit Grower, 2021-07-02](https://goodfruit.com/abundant-robotics-closes-shop/).
  - Low throughput and poor performance in hard orchard environments, **AI-fixable** (perception, manipulation, edge cases). A 2026 study says these still block commercial adoption — [arXiv 2606.14089, 2026-06](https://arxiv.org/html/2606.14089).
  - Seasonality (short harvest windows idle the machine for most of the year), **not AI-fixable**. This is my inference; no source in this pass.
- **2022–2026 AI capabilities**: the evidence is field-trial grade, not production grade.
  - advanced.farm's six-arm vacuum harvester averaged about 2,500 apples per hour in trials (claimed ~3x a human). It was tested with Washington growers in 2024, and CNH acquired the technology in 2025 — [Interesting Engineering (date not verified)](https://interestingengineering.com/videos/this-robot-picks-apples-3x-faster-than-humans-heres-how-it-works).
  - The USDA/MSU dual-arm robot is 34% faster than the single-arm version, at 4–5 s per fruit (target 2–3 s). It was trialed in Washington commercial orchards in the 2025 harvest, and an MSU startup was formed to commercialize it — [Fresh Fruit Portal, 2025](https://www.freshfruitportal.com/?p=584548).
  - Harvest CROO says it combines "AI decision-making, computer vision, and precision robotics", and that its 2025 Florida trials showed commercial viability — [The Packer, 2025-04](https://www.thepacker.com/news/produce-crops/harvest-croo-demonstrates-commercially-viable-automated-strawberry-harvesting).
- **Who is reviving (2023–2026)**:
  - CNH via advanced.farm (above).
  - Tevel's tethered flying pickers, deployed in Unifrutti Chile's orchards (year not confirmed) and announced for HMC Farms in California and for Washington — [Tevel, accessed 2026-12-16](https://www.tevel-tech.com/home); [AgFunderNews (date not verified)](https://agfundernews.com/tevel-co-founder-yaniv-maor-talks-fruit-field-trials-with-flying-robots).
  - The USDA/MSU startup (above).
  - Cornell's prototype, harvesting experimentally in fall 2025 — [Cornell Chronicle (date not verified)](https://news.cornell.edu/node/333576).
  - Harvest CROO has hired an investment bank to raise commercialization funding — [The Packer, 2025-04](https://www.thepacker.com/news/produce-crops/harvest-croo-demonstrates-commercially-viable-automated-strawberry-harvesting).
- **Remaining blockers**: throughput and cost per picked fruit versus labor, capital, and seasonality. Regulation is not a major blocker (inference).
- **Assessment (opinion)**: AI-fit **high**, the clearest case where better manipulation and perception is the deciding factor. Revival crowding is **medium** (several players, none at scale). It is also the riskiest to time.

#### B. Starsky Robotics → driverless highway trucking [B]
- **Machine and maker**: Starsky Robotics (San Francisco), founded 2016 by Stefan Seltz-Axmacher and Kartik Tiwari. Its hybrid design combined highway autonomy with remote teleoperation, moving drivers from the cab to an office. It claimed full deliveries at 85% autonomy — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Starsky_Robotics).
- **Years**: 2016 → defunct 2020-03-19 — [Wikipedia](https://en.wikipedia.org/wiki/Starsky_Robotics).
- **Funding**: $5M in 2017 (Y Combinator, Sam Altman, Trucks VC, Data Collective) and a $16.5M Series A in 2018 led by Shasta Ventures, both per Wikipedia citing Bloomberg (2017-06-22) and TechCrunch (2018-03-08) — [Wikipedia](https://en.wikipedia.org/wiki/Starsky_Robotics). That sums to ~$21.5M (my calculation from the two rounds).
- **Price/pricing**: not found. It sold a freight service.
- **Buyer**: [B] shippers and carriers (fleet operations or logistics managers).
- **Problem and demand evidence**: in 2019 it ran what Wikipedia calls the first unmanned freight run on a public highway: 9.4 miles on the Florida Turnpike with no one in the cab (citing Wired). Over 85% of staff were laid off in November 2019 (citing FreightWaves, 2020-02-24) — [Wikipedia](https://en.wikipedia.org/wiki/Starsky_Robotics). Driver-shortage and freight-demand data were not gathered (gap).
- **Why it failed**:
  - Supervised ML "doesn't live up to the hype", with exponentially rising cost of improvement, **AI-fixable** (autonomy and edge cases) — [Mind Matters, 2020-03](https://mindmatters.ai/2020/03/star-self-driving-truck-firm-shuts-ai-not-safe-enough-soon-enough).
  - Timing, investor enthusiasm and capital requirements, **not AI-fixable** — [Wikipedia](https://en.wikipedia.org/wiki/Starsky_Robotics); [Mind Matters, 2020-03](https://mindmatters.ai/2020/03/star-self-driving-truck-firm-shuts-ai-not-safe-enough-soon-enough).
  - Patents related to remote vehicle operation were sold by March 2020 — [Wikipedia](https://en.wikipedia.org/wiki/Starsky_Robotics).
- **2022–2026 AI capabilities with production evidence**:
  - Aurora reported 250,000+ driverless miles by January 2026 with zero Aurora Driver-attributed collisions (company claim) — [Truckinginfo, 2026 (date not verified)](https://www.truckinginfo.com/news/aurora-heads-into-2026-with-big-plans-on-tap).
  - ~440,000 driverless miles by the end of June 2026, on 10 Sun Belt routes — [GCN, 2026-08-06](https://gcn.com/aurora-launches-second-generation-driverless-trucks/20501/).
  - Second-generation hardware on the International LT Series is designed to run without an in-cab observer — [FreightWaves (date not verified)](https://www.freightwaves.com/news/aurora-autonomous-truck-production). GCN does not say whether observers still ride (unresolved).
- **Who is reviving (2023–2026)**:
  - Aurora's routes include Dallas–Houston, Fort Worth–El Paso, El Paso–Phoenix, Fort Worth–Phoenix and Laredo–Dallas.
  - Aurora targets 200+ driverless trucks by the end of 2026 and a 1,000-truck-per-year production run-rate.
  - Customers are McLane, Hirschbach (a 500-truck MOU, non-binding), and AVI-SPL and DSV via Volvo Autonomous Solutions — [GCN, 2026-08-06](https://gcn.com/aurora-launches-second-generation-driverless-trucks/20501/).
  - Other AV-truck players (Kodiak, Waabi, Bot Auto, PlusAI) were not sourced this pass.
- **Remaining blockers (regulation)**:
  - It is open whether solo-driver hours-of-service rules apply to an in-cab observer — [Overdrive (date not verified)](https://www.overdriveonline.com/equipment/article/15817617/aurora-adds-1kmile-driverless-lane-will-solo-hos-regs-apply-for-the-in-cab-observer).
  - Aurora plans future driverless operations in Nevada, Oklahoma and Arkansas — [Automotive World, 2026 (date not verified)](https://www.automotiveworld.com/news/aurora-expands-autonomous-trucking-across-sun-belt/). Inference: expansion is gated state by state.
  - The FMCSA warning-device (triangle) exemption status was not verified (gap).
- **Assessment (opinion)**: AI-fit **high**. Starsky is the textbook case where 2016–2020 ML could not cover the long tail, and 2025–26 systems are running driverless commercially on fixed lanes. Crowding is **high and capital-intensive**, with a clear leader. It is not a new-entrant opportunity.

#### C. Lily Camera → self-flying follow-me camera drones (Skydio R1 as survivor reference) [C], later [B] for Skydio
- **Machine and maker**: Lily Robotics' throw-and-follow camera drone. It took $34M+ in preorders from 60,000+ customers and shut down in January 2017 after failing to finance manufacturing — [TechCrunch, 2017-01-11](https://techcrunch.com/2017/01/11/unable-to-fund-production-of-its-camera-drone-lily-will-shut-down-and-refund-customers/); [Engadget, 2017-01-12](https://www.engadget.com/2017/01/12/lily-drone-is-dead-despite-34-million-in-pre-orders).
- **Years**: preorders from 2015 (not verified) → January 2017, never shipped.
- **Price**: not verified this pass.
- **Buyer**: [C] outdoor and action-sports consumers and travelers.
- **Problem and demand evidence**: hands-free aerial self-filming. Demand was 60,000+ preorder customers and $34M+ — [TechCrunch, 2017-01-11](https://techcrunch.com/2017/01/11/unable-to-fund-production-of-its-camera-drone-lily-will-shut-down-and-refund-customers/).
- **Why it failed**:
  - Funding and manufacturing, **not AI-fixable**.
  - The SF DA's false-advertising suit alleged the promo used footage from other devices — [TechCrunch, 2017-01-12](https://techcrunch.com/2017/01/12/sf-district-attorney-lawsuit-against-lily-may-have-prompted-refund).
  - How many refunds were finally paid was not found.
  - My inference: follow-me autonomy and obstacle avoidance were not production-ready, which is **AI-fixable**.
- **Survivor reference**:
  - Skydio's R1 (2018) had 12 navigation cameras plus a 4K gimbal camera, with subject following and obstacle avoidance. The Skydio 2+ won Best Drone at CES 2022 — [Wikipedia: Skydio, accessed 2026-12-16](https://en.wikipedia.org/wiki/Skydio); [Digital Camera World, 2023-08](https://www.digitalcameraworld.com/news/skydio-pulls-out-of-consumer-drone-market).
  - Skydio exited consumer in August 2023 to focus on enterprise and public sector — [TechCrunch, 2023-08-10](https://techcrunch.com/2023/08/10/skydio-closing-consumer-drone-business/).
  - Bans on Chinese hardware beyond the Pentagon opened the enterprise market for Skydio's domestic drones — [Sacra (date not verified)](https://sacra.com/chat/h/5d0bce0a-b2d9-4258-8633-d2cae7252279/).
- **2022–2026 AI capability and revival**:
  - Zero Zero Robotics' HoverAir X1 is a pocket self-flying camera. It launched May 2023, raised $1.7M+ from 5,000+ Indiegogo backers, and has been on Amazon since October 2023. The X1 Pro and ProMax followed in August 2024 — [PR Newswire, 2023-08](https://prnewswire.com/news-releases/after-raising-1-7m-on-indiegogo-zero-zero-launches-direct-sales-of-the-hoverairx1-pocket-sized-self-flying-camera-301899632.html); [DroneDJ, 2023-10-11](https://dronedj.com/2023/10/11/hover-x1-pocket-drone-buy/); [Digital Camera World, 2024-08](https://www.digitalcameraworld.com/news/hoverair-x1-pro-and-promax-drones-finally-go-on-sale-for-real-and-dji-has-a-serious-competitor-again).
  - The company claims a 100k+ user community — [HoverAir, accessed 2026-12-16](https://eu.hoverair.com/es/pages/campaign-x1-flying-camera-combo).
  - Digital Camera World framed it as making DJI face "a serious competitor again" (2024-08, same link).
- **Remaining blockers**: consumer drone rules (Remote ID, local no-fly zones) were not researched this pass (gap). Competition and pricing pressure from DJI are inferred.
- **Assessment (opinion)**: AI-fit **high**. On-device visual tracking and obstacle avoidance are exactly what Lily lacked, and they now ship in sub-$500-class devices (pricing not verified). Crowding is **high** and it is commoditizing. The remaining opportunity is enterprise and public-sector autonomy (Skydio's path), not consumer.

#### D. Boundary-wire robotic mowers → wire-free vision and RTK mowers [C][B]
- **Machine and makers**: Husqvarna marketed the first fully solar robotic mower in 1995 (outside the window), then the Automower line, plus Robomow and others. Early models needed a user-installed border wire and mostly mowed randomly — [Wikipedia: Robotic lawn mower, accessed 2026-12-16](https://en.wikipedia.org/wiki/Robotic_lawn_mower).
- **Years**: wire era from the late 1990s (exact years not verified) → wire-free products from 2019 (Volta, vision) and 2020 (Husqvarna, RTK, 2–3 cm claimed accuracy). AM Robots' lidar mower followed in 2024 — [Wikipedia, same](https://en.wikipedia.org/wiki/Robotic_lawn_mower).
- **Price**: not gathered.
- **Buyer**: [C] homeowners. [B] grounds and landscape managers (Mammotion entered commercial mowers in January 2026 — [Mammotion, accessed 2026-12-16](https://eu.mammotion.com/blogs/news/mammotion-world-no-1-wire-free-robotic-lawn-mower-brand)).
- **Problem and demand evidence**: in 2012, robotic mower sales grew 15x faster than traditional mowers (Bloomberg Businessweek, 2012-10-25). By the end of 2005, robotic mowers were the second-largest domestic-robot category — [Wikipedia, same](https://en.wikipedia.org/wiki/Robotic_lawn_mower).
- **Why it was held back**:
  - Wire installation burden and random coverage, **AI-fixable** (localization and perception) — [Wikipedia](https://en.wikipedia.org/wiki/Robotic_lawn_mower).
  - Seasonality and theft are **not AI-fixable**. This is an inference; no source.
- **2022–2026 AI capability and revival**:
  - Navimow ranked #1 in wire-free retail volume for 2024 and 2025 (Euromonitor, per company) and serves 400,000+ families in 40+ countries — [Navimow via AAP, 2026-04-20](https://www.aap.com.au/aapreleases/cision20260420ae37205/).
  - Mammotion ranked #1 in wire-free revenue for July 2024–June 2025 (Frost & Sullivan, per company) and sells a vision-only, zero-setup model — [Mammotion, accessed 2026-12-16](https://mammotion.com/).
  - Husqvarna added wire-free EPOS models to its Automower NERA line in May 2025 — [MarketsandMarkets blog (date not verified)](https://www.marketsandmarkets.com/blog/AT/lawn-mower-market-trends).
  - Europe holds about 43% of the robotic mower market (market-research estimate) — [Persistence Market Research via Bolsamania (date not verified)](https://www.bolsamania.com/nota-de-prensa/mercados/robotic-lawn-mower-market-accelerates-as-ai-navigation-redefines-landscaping-cagr-114---persistence-market-research--22368731.html).
- **Remaining blockers**: no major regulation found. For non-domestic use, RTK is said to be the only GPS precise enough without a wire (USGA, 2022-03-04, via [Wikipedia](https://en.wikipedia.org/wiki/Robotic_lawn_mower)).
- **Assessment (opinion)**: AI-fit **high**, and the cleanest "AI and better localization unlocked it" consumer story. Crowding is **very high** (Navimow, Mammotion, Husqvarna and many Chinese brands). The commercial and large-turf segment is less crowded.

#### E. Blue River LettuceBot → John Deere See & Spray; Carbon Robotics LaserWeeder [B]
- **Machine and maker**: Blue River Technology (Sunnyvale, founded 2011). LettuceBot automatically culled lettuce plants to space out the rest — [TechCrunch, 2017-09-06](https://techcrunch.com/2017/09/06/after-scraping-monsanto-deal-deere-agrees-to-buy-precision-farming-startup-blue-river-for-305m).
- **Years**: Deere acquired it in September 2017 for $305M, about 4x its last $87M post-money valuation; Blue River had raised ~$31M — [CNBC, 2017-09-06](https://www.cnbc.com/2017/09/06/deere-is-acquiring-blue-river-technology-for-305-million.html); [AgFunderNews, 2017-09](https://agfundernews.com/breaking-exclusive-john-deere-acquires-see-spray-robotics-startup-blue-river-technology-305m.html). See & Spray is active in 2026.
- **Price/pricing**: Deere's Application Savings Guarantee charges $1 per fallow acre or $5 per in-crop acre. Farmers pay a per-acre fee when the technology delivers measurable savings — [Deere, 2025-11-04](https://www.deere.com/en/news/all-news/see-spray-technology-across-5-million-acres/) (as summarized from the release; terms not independently verified).
- **Buyer**: [B] row-crop farmers and custom applicators.
- **Problem and demand evidence**: LettuceBot reportedly touched about 10% of US lettuce production by 2017 — [Yahoo/Fortune, 2017-09](https://www.yahoo.com/tech/why-john-deere-just-spent-002346668.html). In 2024, See & Spray averaged 59% herbicide savings on corn, soybean and cotton, and an Iowa State study found 76% average product savings — [Deere, 2024-09-18](https://deere.com/en/news/all-news/see-spray-herbicide-savings).
- **Why it was "early"**: not a failure. The LettuceBot-era startup could not have scaled alone; it needed an OEM channel (Deere's dealer network) — [Fortune, 2017-09-06](https://fortune.com/2017/09/06/john-deere-blue-river-acquisition/). The not-AI-fixable tag is distribution, capital and business model. The AI-fixable part was real-time plant-level perception at spray-boom speed.
- **2022–2026 AI capability with production evidence**:
  - 5M+ acres in 2025, nearly 50% average non-residual herbicide reduction, ~31M gallons of mix saved. These are company figures, and the gallons rest on an assumed 15 gal/acre — [Deere, 2025-11-04](https://www.deere.com/en/news/all-news/see-spray-technology-across-5-million-acres/); [AgTechNavigator, 2025-11-10](https://www.agtechnavigator.com/Article/2025/11/10/john-deere-uses-ai-to-slash-farmers-input-costs).
  - Carbon Robotics' Large Plant Model (2026-02-02, 150M+ images) is a vision foundation model in production on LaserWeeders — [TechCrunch, 2026-02-02](https://techcrunch.com/2026/02/02/carbon-robotics-built-an-ai-model-that-detects-and-identifies-plants/).
- **Who is reviving**: Deere (incumbent) and Carbon Robotics. Others such as Ecorobotix were not sourced this pass.
- **Remaining blockers**: no major regulation found. Yield claims rest on Deere-sponsored research — [Deere, 2025-11-04](https://www.deere.com/en/news/all-news/see-spray-technology-across-5-million-acres/).
- **Assessment (opinion)**: AI-fit **high**, already proven at scale. Crowding is **high and concentrated**: an OEM incumbent holds the channel, so a new entrant would need a niche (specialty crops, laser or mechanical weeding, retrofit for non-Deere fleets).

#### F. Amazon Scout and early sidewalk delivery → Starship, Serve, Coco [B] operators; [C] recipients
- **Machine and maker**: Amazon Scout, a six-wheeled sidewalk delivery robot. Amazon ended field tests in October 2022, about four years after unveiling it, calling it "scaling back" — [The Robot Report, 2022-10](https://www.therobotreport.com/amazon-ends-testing-of-scout-delivery-robots/).
- **Price/pricing**: not found.
- **Buyer**: [B] retailers, food-delivery platforms and university campuses (operations or dining managers); [C] recipients.
- **Problem and demand evidence**: Starship passed 1M deliveries (2021) and 6M with a $90M raise (Feb 2024). It reached 10M+ deliveries by April 2026 with 3,000+ robots across 300+ locations in eight countries — [Parcel & Postal Technology International, 2021](https://www.parcelandpostaltechnologyinternational.com/news/delivery/starship-technologies-hits-one-million-deliveries-milestone-and-raises-us17m-in-funding.html); [TechCrunch, 2024-02-05](https://techcrunch.com/2024/02/05/starship-technologies-raises-90m-as-its-sidewalk-robots-pass-6m-deliveries); [Starship, 2026-04](https://starship.xyz/press/autonomous-delivery-moves-into-the-mainstream-as-starship-technologies-passes-10-million-deliveries/); [Business Wire, 2026-06-05](https://www.businesswire.com/news/home/20260605921793/en/Starship-Technologies-Doubles-Down-on-Grocery-Delivery-in-EU-and-US-Markets).
- **Why Scout stopped**: a business-model and corporate cost decision, **not AI-fixable** — [Digital Trends, 2022-10](https://www.digitaltrends.com/news/amazon-ends-field-tests-scout-delivery-robot/). The AI-fixable part is sidewalk navigation in crowded, variable urban scenes. Starship's scale suggests it is now good enough for campuses and suburbs (inference).
- **Who is reviving (2023–2026)**:
  - Starship: $50M Series C in October 2025, total >$280M, expanding into grocery in the EU and US in 2026 — [Business Wire, 2025-10-15](https://www.businesswire.com/news/home/20251015387447/en).
  - Serve Robotics: 2,000+ robots, as of December 2025 — [The Robot Report, 2025-12](https://www.therobotreport.com/serve-robotics-has-deployed-2000-delivery-robots-across-u-s/).
  - Coco: in Chicago since December 2024 — [Axios, 2026-09-21](https://www.axios.com/local/chicago/2026/09/21/chicago-delivery-robots-coco-serve-robotics).
  - Kiwibot: status not verified.
- **Remaining blockers**: city permits and pedestrian acceptance. Chicago tension, including a Coco robot pileup blamed on a deployment error, makes 2026–27 "make-or-break" there — [Axios, 2026-09-21](https://www.axios.com/local/chicago/2026/09/21/chicago-delivery-robots-coco-serve-robotics).
- **Assessment (opinion)**: AI-fit **medium–high**. Perception was necessary, but the winners also needed tight geofenced markets and teleop backup. Crowding is **high**.

### Inferences
- (Opinion) Of the six, only **fruit harvesting** is a case where AI is both the main remaining gap and not yet solved in production. It has the most upside for a new entrant and the most technical risk.
- (Opinion) **Trucking, mowers, weed spraying, follow-me drones and sidewalk delivery** show that "AI was the missing piece" was true, and the revival has already happened with well-funded leaders. The remaining whitespace is narrower verticals: commercial turf, specialty-crop weeding, enterprise drone autonomy, and grocery delivery outside campuses.
- (Opinion) Pattern across successes: narrow and repeatable operating areas, a per-unit pricing model tied to measurable savings (See & Spray per-acre fee, per-delivery fees), and fleet data loops. Failures lacked at least one of these: Abundant had no production throughput, Lily no working product, Airware no differentiated hardware or software, Monarch no manufacturing.

### Gaps
- Labor-cost and labor-shortage data for harvesting and trucking were not gathered. They are needed to size Profiles A and B.
- Launch prices for Lily, Skydio R1 and early mowers not verified.
- The founder's original Starsky post (Medium, 2020-03-19) returned HTTP 403, and the archive.org fetch was blocked. Quotes come from secondary coverage (Mind Matters, Wikipedia).
- Competitors not sourced this pass: AV trucking (Kodiak, Waabi, Bot Auto, PlusAI), DJI Neo for consumer follow-me drones, Ecorobotix and others for precision spraying, Kiwibot for sidewalk delivery.
- Consumer drone regulation (Remote ID, 2023 onward) and the FMCSA autonomous-truck warning-device rules were not checked.
- No evidence found of VLA or robot foundation models in production outdoor manipulation (Profile A); this was not searched directly.
