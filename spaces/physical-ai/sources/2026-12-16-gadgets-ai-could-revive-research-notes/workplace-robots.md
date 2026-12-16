# Indoor workplace robots that were ahead of their time (1996–2026), and whether modern AI could revive them

Research notes, compiled 2026-12-16. Scope: business-bought robots for indoor workplaces (factories, warehouses, retail, hospitality, food service, hospital logistics, offices, security). Out of scope: field/outdoor robots, drones, vehicles, and medical/assistive devices (other researchers cover these).

Conventions used in these notes:
- Facts carry an inline source with its publication date. "Accessed 2026-12-16" marks undated reference pages (Wikipedia, company pages).
- Company-reported figures are marked "(company claim)". Where outlets conflict, both are given.
- Cause tags (AI-fixable vs not AI-fixable) are my classification of the cited cause. They are analysis, not sourced fact.
- Anything marked **Opinion** is my judgment and must not be presented as fact.
- Budget: 25 web searches plus about 20 page fetches. Some primary pages (The Robot Report, TechRepublic, BusinessWire, pi.website) returned 403 or 429 errors. For those, the figures come from search-result summaries and are flagged.

---

## Q1. Which indoor workplace robots were ahead of their time, and what does each record show? (Candidate list and deep profiles)

### Takeaway
I found 17 machines with enough evidence to record: 13 failures or stalls, 3 survivors (Simbe Tally, Aethon TUG, Sweetgreen/Spyce Infinite Kitchen) and 1 success reference (Kiva). Most failed or stalled mainly on cost/ROI, business model, funding or customer concentration. Only Rethink Baxter/Sawyer, Willow Garage PR2, SoftBank Pepper and the retail and hotel service robots (Fellow NAVii, Savioke Relay) had a missing capability (manipulation, task generalization, language, programming effort) as a primary cause, and in each of those an AI-fixable cause sat alongside a non-AI one (price, precision hardware, reliability).

### Cited Findings

#### A. Candidate records (17 machines)

**1. Rethink Robotics Baxter (2012) / Sawyer (2015): factory cobots.** *Deep profile: see B1.*
- Years: Baxter introduced June 2012 at $22,000, which IEEE Spectrum called "ridiculously low for an industrial robot at the time". Rethink had raised US$150M and shut down in October 2018 — [IEEE Spectrum, 2018-10-04](https://spectrum.ieee.org/rethink-robotics-pioneer-of-collaborative-robots-shuts-down). Sawyer was released in 2015 as a smaller, more precise one-arm robot. HAHN Group bought most of the assets (patents, trademarks, Intera 5 software). Rethink Robotics GmbH closed in August 2024. Rethink Robotics, Inc. relaunched in September 2024 with new products (Reacher, Ryder, Riser) and shut down again in 2025 — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Rethink_Robotics). The second shutdown was reported 2025-09-16 — [The Robot Report, 2025-09-16](https://www.therobotreport.com/rethink-robotics-shuts-down-again/) (page returned 403; date and content from search summary).
- Buyer: plant / manufacturing engineering managers at small and mid-sized manufacturers (inferred from product positioning; not separately sourced).
- Demand evidence: Rodney Brooks (Rethink co-founder) says Rethink "sold thousands of Baxter and Sawyer robots", deployed in factories worldwide — [rodneybrooks.com, 2025-09-26](https://rodneybrooks.com/why-todays-humanoids-wont-learn-dexterity/). Hunan CoThink bought about 100 Baxters plus North American sales rights after the 2018 closure — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Rethink_Robotics).
- Why it failed:
  - Sales fell short of goals; a pending acquisition fell through; Universal Robots came to dominate the cobot market and some distributors switched to it — [IEEE Spectrum, 2018-10-04](https://spectrum.ieee.org/rethink-robotics-pioneer-of-collaborative-robots-shuts-down). Tags: not AI-fixable (cost/ROI, business model, execution/funding).
  - Persistent precision and repeatability problems, which The Robot Report linked to the choice of series elastic actuators — [The Robot Report, 2025-09-16](https://www.therobotreport.com/rethink-robotics-shuts-down-again/) (via search summary). Tag: mostly not AI-fixable (reliability/hardware). Partly AI-fixable through closed-loop visual servoing (my view).
  - The 2025 second shutdown: no detailed public reason found beyond the former CEO saying the company "died a second time" — [The Robot Report, 2025-09-16](https://www.therobotreport.com/rethink-robotics-shuts-down-again/) (via search summary).

**2. Willow Garage PR2 (2010–2014): general-purpose mobile manipulator, research buyers.** *Deep profile: see B2.*
- Years: PR2 was "ready for beta production" in January 2010. Willow Garage lent PR2s to 11 research teams for two years in June 2010, offered PR2 for sale in August 2010, and sold remaining stock until it shut down in early 2014. Support moved to Clearpath Robotics — [Wikipedia PR2, accessed 2026-12-16](https://en.wikipedia.org/wiki/PR2_robot).
- Price: commonly cited as ~$400,000, but **not verified** in this pass (Wikipedia does not state it).
- Buyer: university and corporate R&D labs, not workplace operators. **Borderline scope.** I include it because it is the archetype that robot foundation models now target.
- Capabilities shown: opening doors, finding power outlets and plugging itself in (2009), folding towels — [Wikipedia PR2, accessed 2026-12-16](https://en.wikipedia.org/wiki/PR2_robot).
- Why it ended: founder Scott Hassan decided to wean the lab off his private funding — [Robohub, 2013](https://robohub.org/so-long-and-thanks-for-all-the-bots); "early Google backer pulling the plug" — [Bloomberg Businessweek, 2014-02-20](https://www.bloomberg.com/bw/articles/2014-02-20/robotics-research-lab-willow-garage-shuts-down). Tag: not AI-fixable (funding). The underlying reason PR2 never became a commercial product (general manipulation was too hard to program per task) is my inference, not sourced.
- Legacy: ROS "rapidly became a common, standard tool among robotics researchers" after its 2010 release — [Wikipedia PR2, accessed 2026-12-16](https://en.wikipedia.org/wiki/PR2_robot).

**3. Savioke Relay (launch year not verified, likely mid-2010s → Relay Robotics, 2022–present): hotel, office and hospital delivery robot.** *Deep profile: see B4.*
- Demand evidence: Savioke had robots in 70 hotels, including two at the Las Vegas Renaissance — [IEEE Spectrum, Jan 2018](https://spectrum.ieee.org/view-from-the-valley/robotics/industrial-robots/ces-2018-delivery-robots-are-fulltime-employees-at-a-las-vegas-hotel). Seaview Investors put a Relay in every one of its Western US hotels, which Savioke called a US industry first — [Robotics 24/7, date not captured](https://www.robotics247.com/article/savioke_relay_service_robots_work_seven_seaview_investors_hotels/RaaS). A 2022 announcement said Relay robots were in "hundreds of hotels" with more than 1,000,000 deliveries (company claim) — [BusinessWire, 2022-04-11](https://www.businesswire.com/news/home/20220411005239/en) (403; figures from search summary).
- Status: Savioke announced a next-generation Relay for hotels, offices and foodservice — [BusinessWire, 2021-12-14](https://www.businesswire.com/news/home/20211214006336/en/Savioke-Announces-Relay-a-Next-Generation-Service-Robot-for-Hotels-Offices-and-Foodservice-Operations). Relay Robotics then raised $10M and acquired Savioke's R&D and the Relay product line — [BusinessWire, 2022-04-11](https://www.businesswire.com/news/home/20220411005239/en) (via search summary). Relay Robotics still markets hotel deployments, e.g. in Los Angeles — [Relay Robotics blog, date not captured](https://relayrobotics.com/blog/hotel-delivery-robot-deployed-in-los-angeles-california).
- Pricing: subscription / monthly fee, per search summaries. **Amount not found.**
- Buyer: hotel general manager / rooms-division operations.
- Why it stalled: **no primary account found** of why Savioke sold its product line. See Gaps.

**4. Bossa Nova Robotics shelf-scanning robots (Walmart, 2017–2020).** *Deep profile: see B5.*
- Years: work with Walmart began in 2014 and the product was finished in 2017, when Walmart tested it in 50 stores. About 300 more robots were added in 2019. The Auto-S line used cameras and lidar to detect out-of-stocks and wrong prices. Bossa Nova raised $29M in 2018 (Cota Capital, LG, Intel Capital and others) — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Bossa_Nova_Robotics).
- Store count conflicts: ~500 stores with a plan for 1,000 — [CBS News, 2020](https://www.cbsnews.com/news/walmart-laying-off-shelf-scanning-robots-to-let-humans-do-the-work); 350 stores — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Bossa_Nova_Robotics); "600 Walmart supercenters" — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/).
- Buyer: retailer store operations / inventory management (Walmart).
- Why it failed: Walmart ended the contract in late 2020. WSJ sources said Walmart "found human workers could get similar results", and Walmart began using pickers for online orders to do inventory during COVID — [Retail Dive, 2020](https://www.retaildive.com/news/walmart-ends-aisle-scanning-robot-contract/588306/); [CBS News, 2020](https://www.cbsnews.com/news/walmart-laying-off-shelf-scanning-robots-to-let-humans-do-the-work). Bossa Nova laid off more than 61 workers (about 50% of staff) and closed its European division — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Bossa_Nova_Robotics). Former CEO Sarjoun Skaff attributes the struggles to losing the Walmart contract. Fortune says Bossa Nova "struggled to find new customers and shut down" — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/). Tags: not AI-fixable (cost/ROI against human labour; customer concentration / business model).

**5. Simbe Robotics Tally (survivor; launch year not verified in this pass → scaling in 2026).**
- Funding: $28M Series B in July 2023; $50M Series C in October 2024 led by Goldman Sachs growth equity, at 3x the previous valuation (amount undisclosed) — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/).
- Deployment: in October 2024, 29 retail brands (Schnucks, BJ's Wholesale Club, Albertsons), more than half on full contracts, and Schnucks in every store — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/). By 2026, more than 3,000 Tally robots were under contract — [TechRepublic, 2026](https://www.techrepublic.com/article/news-simbe-3000-contracted-retail-robots/) (403; headline and figure from search summary; exact date not captured).
- Pricing and model: per-store monthly subscription billed annually, plus a revenue-share option for selling shelf data to vendors. The CEO claims retailers save 4–6x the cost of the service (company claim) — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/).
- AI: built on computer vision and perception; as of Oct 2024 Simbe "hasn't put foundation models into the robot itself" — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/).
- Buyer: grocery/retail store operations, merchandising, inventory.

**6. Fellow Robots NAVii / Lowe's "LoweBot" (2014 OSHbot pilot → 2016 rollout).**
- Lowe's put LoweBot (Fellow Robots' NAVii) into 11 San Francisco Bay Area stores in 2016, after an OSHbot/NAVii pilot at an Orchard Supply Hardware store in San Jose — [Inc., 2016](https://www.inc.com/tess-townsend/lowes-introduces-lowebot.html); [Lowe's Innovation Labs, 2016](https://lowesinnovationlabs.com/journal/perspectives/lowe-s-introduces-lowebot-the-next-generation-robot-to-enhance-the-home-improvement-shopping-experience-in-the-bay-area). The robot answered customer questions about item locations and scanned inventory (same sources).
- Buyer: store operations / customer experience (Lowe's Innovation Labs).
- Status / why it stalled: **no source found** for discontinuation or current status (see Gaps). My presumption is that it is no longer deployed at scale, but that is unverified.

**7. Knightscope K5 / ASR line (first robots shipped 2015 → public company, ongoing losses).**
- Founded 2013. First robots shipped 2015. Priced at about $7/hour per machine to compete with minimum wage. Customers as of 2017 included Microsoft, Uber, Juniper Networks, the Sacramento Kings, LaGuardia Airport and NBCUniversal. Listed on Nasdaq 2022-01-27 — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Knightscope).
- Incidents:
  - July 2016: a K5 ran over a toddler's foot at Stanford Shopping Center.
  - July 2017: a K5 fell into a fountain in Washington DC, which Knightscope blamed on a self-driving algorithm error.
  - December 2017: the SF SPCA ended its contract amid accusations the robot was used to deter homeless encampments.
  - October 2019: a Huntington Park K5 alert button was not connected to police.
  - Source for all four — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Knightscope).
- FY2025: revenue $11.3M (+5%), of which service revenue was $8.0M (about 70%). Gross loss $4.8M. Net loss $33.8M (2024: $31.7M). The company acquired Event Risk (now "Knightscope Security Force", human guards) and expects triple-digit revenue growth in 2026. The next-generation K7 is "under development with pilot commercialization expected in late 2026" — [Knightscope via BusinessWire, 2026-03-30](https://www.businesswire.com/news/home/20260330703849/en/Knightscope-Reports-2025-Results-Advances-Autonomous-Security-Force).
- Buyer: corporate security / facilities managers, property managers, municipalities.
- Why it stalls: negative gross margin and widening losses (not AI-fixable: cost/ROI, reliability/maintenance). Navigation incidents (AI-fixable: navigation). A limited ability to act on what it detects (partly AI-fixable: perception and anomaly reporting; physical intervention is not).

**8. Zume Pizza (robot assembly plus ovens in trucks; about 5 years old in Jan 2020 → exited pizza 2020; company dissolved 2023).**
- SoftBank invested $375M in 2018 at a reported $2.25B valuation (later "close to $4B"). Bloomberg reported a $10M-per-day burn rate. In January 2020 Zume exited pizza delivery, cut about 53% of staff and moved to packaging — [Restaurant Business, 2020-01-10](https://www.restaurantbusinessonline.com/technology/zume-shuts-down-its-robot-powered-pizza-business). It shut down entirely in June 2023 after raising about $445–450M — [Bloomberg, 2023-06-03](https://www.bloomberg.com/news/articles/2023-06-03/fallen-pizza-startup-zume-shuts-down-after-raising-millions); allegedly insolvent and liquidated rather than filing for bankruptcy — [NRN, 2023](https://www.nrn.com/restaurant-segments/-400-million-ex-pizza-robot-company-zume-shuts-down). It struggled to keep melted cheese from sliding off pies in moving trucks — [Futurism citing Bloomberg, 2023](https://futurism.com/the-byte/robot-pizza-startup-shuts-down).
- Miso Robotics lists acquiring Zume's "300+ patents" in 2026 (company claim, undated page) — [Miso investor page, accessed 2026-12-16](https://invest.misorobotics.com/).
- Buyer: none. Zume was a vertically integrated operator, not a robot vendor.
- Tags: not AI-fixable (business model, execution/funding).

**9. Creator burger robot (San Francisco, 2018 → pandemic closure; final status unclear).**
- Launched summer 2018, had raised $18M, and went on "temporary hiatus" in 2020 when stay-at-home orders emptied SoMa — [The Spoon, 2020](https://thespoon.tech/creator-temporarily-closes-its-robot-restaurant/). A new Creator robot burger restaurant opened at Westlake Shopping Center, Daly City — [SF Chronicle, date not captured (c. 2021)](https://preview-prod.w.sfchronicle.com/food/article/s-f-s-wildly-popular-robot-burgers-are-back-16396589.php).
- Permanent-closure date: **not confirmed** (see Gaps).
- Buyer: none (operator model).
- Tags: not AI-fixable (business model, location/traffic shock).

**10. Café X robotic coffee kiosks (2017–2020).**
- Founded 2015 and raised about $14.5M. Machines cost $250,000 each for orders of four or more and made "up to six drinks in a minute". All three San Francisco locations closed in January 2020, and the CEO called them "prototypes" — [Crunchbase News, 2020-01-07](https://news.crunchbase.com/venture/robotic-coffee-startup-cafe-x-shutters-stores-pivots-to-airports/). Airport operations at SFO and San Jose shut down in August 2020 as the pandemic cut traffic — [Vending Times, 2020-08-13](https://www.vendingtimes.com/news/cafex-closes-robotic-coffee-bars/) (secondary report).
- Buyer: own-operated, later airport concession partners.
- Tags: not AI-fixable (cost/ROI, business model, demand shock).

**11. Spyce → Sweetgreen Infinite Kitchen (survivor via acquirer).**
- Spyce temporarily closed its restaurant in November 2019 — [Restaurant Business, 2020-01-10](https://www.restaurantbusinessonline.com/technology/zume-shuts-down-its-robot-powered-pizza-business).
- Sweetgreen bought Spyce in 2021 for about $70M. The Infinite Kitchen was in more than 20 restaurants by November 2025, when Sweetgreen sold Spyce to Wonder for $186.4M ($100M cash plus $86.4M Wonder stock). About 38 Spyce staff moved to Wonder, and Sweetgreen keeps deploying under supply and licensing agreements. Context: Sweetgreen's Q3 2025 net loss was $36M (a −21% margin) after three straight quarters of same-store sales declines — [Restaurant Dive, 2025-11-06](https://www.restaurantdive.com/news/sweetgreen-sells-spyce-to-wonder-186-million/804959/). The sale closed in December 2025 — [Barchart/BusinessWire, Dec 2025](https://www.barchart.com/story/news/36818259/sweetgreen-completes-sale-of-spyce-to-wonder).
- Buyer: restaurant chain operations (Sweetgreen), now Wonder.
- Performance: Sweetgreen claims "significantly faster throughput" and better accuracy and consistency. **No figures were disclosed** — [Restaurant Dive, 2025-11-06](https://www.restaurantdive.com/news/sweetgreen-sells-spyce-to-wonder-186-million/804959/).

**12. Miso Robotics Flippy (2018 → 2026, stalled).** *Deep profile: see B6.*
- Unit counts:
  - 2022: White Castle committed to Flippy 2 in 100 more locations (about a third of its ~350 restaurants) — [Robotics 24/7, 2022](https://robotics247.com/article/miso_robotics_to_install_flippy_2_in_100_more_white_castle_locations).
  - End of 2025: 14 units at White Castle and Insert Coin, down from 17 across White Castle, Jack in the Box and others about two years earlier. Partnerships with CaliBurger and Panera ended — [Fortune, 2026-02-26](https://fortune.com/2026/02/26/robot-disruption-fast-food-short-order-cook-flippy-labor-shortage/).
- Revenue: about $385K net revenue in 2024, down from about $493K in 2023 — [Fortune, 2026-02-26](https://fortune.com/2026/02/26/robot-disruption-fast-food-short-order-cook-flippy-labor-shortage/).
- Price: about $5,000/month to install, per CEO Rich Hull — [Fortune, 2026-02-26](https://fortune.com/2026/02/26/robot-disruption-fast-food-short-order-cook-flippy-labor-shortage/).
- Funding: more than $130M invested to date, mostly through equity crowdfunding (company claim; page undated) — [Miso investor page, accessed 2026-12-16](https://invest.misorobotics.com/).
- Buyer: quick-service restaurant franchise operations / kitchen operations.

**13. Aethon TUG (survivor; hospital logistics AMR; launch year not verified in this pass, in 140 hospitals by 2015 → ST Engineering Aethon).**
- Installed in about 140 hospitals with more than 400 TUGs in US hospitals (company claim) — [BusinessWire, 2015-05-19](https://businesswire.com/news/home/20150519005310/en/St.-Elizabeth-Healthcare-Enters-the-Robotic-Age-Using-the-TUG-Autonomous-Mobile-Robot-from-Aethon). Used in more than 150 hospitals; ST Engineering acquired Aethon for $36M — [The Robot Report, 2017](https://www.therobotreport.com/st-engineering-acquires-mobile-robot-maker-aethon-inc-for-36-million/). 140 hospitals plus 40 VA medical centres — [ExecutiveBiz, 2020](https://www.executivebiz.com/articles/st-engineering-launches-aethon-mobile-robots-to-deliver-supplies-increase-health-safety-amidst-covid-19-pandemic-tom-vecchiolla-quoted). Partnership with Oracle on hospital supply-chain automation — [ST Engineering, Sep 2025](https://www.stengg.com/en/newsroom/news-releases/st-engineering-aethon-and-oracle-collaborate-to-automate-hospital-supply-chain-processes/).
- Note: the hospital count has stayed at about 140–150 from 2015 to 2020, which suggests a plateau. This is my inference, and no current count was found.
- Buyer: hospital materials management / supply chain / facilities. This is a logistics robot, not a medical device, so it is in scope.

**14. Sarcos Guardian XO industrial exoskeleton (announcement year not verified in this pass → hardware ended Nov 2023).**
- Sarcos went public via SPAC (Nasdaq: STRC) in September 2021. In November 2021 it projected up to 500 units a year. By October 2023 only two units had shipped, both Guardian "Sea Class" robots. In November 2023 the board halted hardware development and production and turned to AI software. The company was renamed Palladyne AI in March 2024 (ticker PDYN). Its current products are Palladyne IQ autonomy software, a UAV pilot and SwarmOS — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Palladyne_AI); [BusinessWire, 2024-03-15](https://www.businesswire.com/news/home/20240315028771/en/Sarcos-Robotics-is-Now-Palladyne-AI).
- Price: Guardian XO at about $100K/year robots-as-a-service — [robotics.press profile, undated, low authority](https://www.robotics.press/news/sarcos-robotics-palladyne-ai-company-profile/). Treat as unverified.
- Buyer: plant / logistics / defence maintenance managers.
- Tags: not AI-fixable (execution/funding, cost, hardware manufacturability). The pivot itself is a bet that software, not hardware, was the missing piece. The same profile notes 12–18-month sales cycles for Palladyne IQ — [robotics.press, undated](https://www.robotics.press/news/sarcos-robotics-palladyne-ai-company-profile/).

**15. SoftBank Robotics Pepper (launch year not verified in this pass → production halted 2020).** *Deep profile: see B3.*
- Production halted in 2020 with about 27,000 units built (by Foxconn). Sales were hurt by "limited functionality and unreliability" (three sources) and by culture clashes between the French unit and Tokyo. SoftBank shifted to the Whiz cleaning robot and cut about half of 330 French positions — [Reuters via Euronews, 2021-06-28](https://www.euronews.com/2021/06/28/uk-softbank-group-robotics-exclusive).
- Price 198,000 yen (~$1,790). Assembly halted in August after inventory piled up. Sales fell below 100 units in some months, and SoftBank does not disclose sold versus rented units — [Bloomberg, 2021-06-29](https://www.bloomberg.com/news/articles/2021-06-29/softbank-mothballs-once-hyped-1-800-pepper-humanoid-robot) (via search summary).
- Buyer: retail store managers, bank branch operations, reception / front-of-house. Named customers beyond SoftBank's own phone shops were **not found** in this pass.

**16. Fetch Robotics AMRs (acquired by Zebra 2021 → wind-down Dec 2025).**
- Zebra paid $290M in July 2021 for the 95% it did not own, at about 30x annual revenue (Interact Analysis); run-rate sales were about $10M. On 2025-12-09 Zebra decided to "dispose of or exit" the robotics automation business. Most staff were expected to be laid off by end-2025, with about 25% kept to March 2026 to support current deployments. The field fleet size is unknown — [Forkliftaction, 2025-12-18](https://www.forkliftaction.com/news/winding-down-of-fetch-robotics-a-cautionary-tale.aspx?n=31906); [The Robot Report, Dec 2025](https://www.therobotreport.com/zebra-technologies-winding-down-fetch-based-mobile-robot-group/). Up to $80M in one-time charges — [Robotics 24/7, Dec 2025](https://www.robotics247.com/article/zebra_technologies_announces_plan_to_dispose_or_exit_robotics_automation_business_unit).
- Analysts cite commoditization, unproven ROI claims and vendor lock-in risk. Most AMR volume now comes from large retailers and 3PLs deploying hundreds of robots per site — [Forkliftaction, 2025-12-18](https://www.forkliftaction.com/news/winding-down-of-fetch-robotics-a-cautionary-tale.aspx?n=31906).
- Buyer: warehouse / DC operations managers, 3PLs.
- Tags: not AI-fixable (business model, commoditization, acquisition integration).

**17. Kiva Systems (success reference).**
- Founded 2003 as Distrobot. Early customers included Walgreens (2007), Saks (2010), Staples, Gap, Crate & Barrel and Office Depot. Amazon agreed to buy it for about $775M cash on 2012-03-19, after which Kiva stopped marketing to outside customers. Renamed Amazon Robotics in August 2015. In 2012 a starter system cost $1–2M and a 1,000-robot warehouse $15–20M. 2010 sales were reportedly over $100M — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Kiva_Systems).
- Amazon deployed its one millionth robot in July 2025, across more than 300 facilities. It released DeepFleet, a foundation model for fleet traffic, which Amazon expects to cut robot travel time by about 10% (company estimate) — [Amazon, 2025-07-01](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model); [TechCrunch, 2025-07-01](https://techcrunch.com/2025/07/01/amazon-deploys-its-one-millionth-robot-releases-generative-ai-model).

**Not recorded (insufficient evidence gathered):** Toyota HSR (a research platform, not researched in this pass). Cleaning robots (SoftBank Whiz, Brain Corp, Avidbots) were not researched. See Gaps.

#### B. Deep profiles: the six strongest "AI was the missing piece" cases

Selection rule (my judgment): an AI-fixable cause, such as manipulation, task generalization, programming effort or language, appears among the primary documented causes, and the underlying demand was real.

**B1. Rethink Robotics Baxter/Sawyer: programming effort and manipulation versus price and precision**
- Real problem: low-cost robots that small manufacturers could redeploy across short-run tasks. Demand was real: "thousands" of Baxter and Sawyer units were sold — [Brooks, 2025-09-26](https://rodneybrooks.com/why-todays-humanoids-wont-learn-dexterity/).
- Failure causes and tags:
  - Sales shortfall and the UR competition (not AI-fixable: cost/ROI, business).
  - Precision and repeatability from series elastic actuators (mostly not AI-fixable: hardware reliability) — [IEEE Spectrum, 2018-10-04](https://spectrum.ieee.org/rethink-robotics-pioneer-of-collaborative-robots-shuts-down); [The Robot Report, 2025-09-16](https://www.therobotreport.com/rethink-robotics-shuts-down-again/).
  - The relaunch also failed in 2025, after the 2022–2025 AI wave had begun — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Rethink_Robotics).
- 2022–2026 AI that addresses the AI-fixable part (teaching new tasks, tolerating variation):
  - Learning-from-demonstration pipelines in production: Agility's Digit at GXO combines teleoperated demonstrations, policy training, RL and simulation, and has moved more than 100,000 totes (company claim) — [Agility Robotics, 2025-11-20](https://www.agilityrobotics.com/content/digit-moves-over-100k-totes).
  - Physical Intelligence π*0.6 (RECAP RL from deployment experience) reports more than 2x throughput on the hardest tasks, about 2x lower failure rates, and hours-long continuous operation including factory box assembly (company claim) — [Physical Intelligence, Nov 2025](https://pi.website/blog/pistar06); [arXiv 2511.14759, Nov 2025](https://arxiv.org/abs/2511.14759).
- Counter-evidence: Brooks argues that VLA methods trained on video and teleoperation reach only about 1–3 cm precision and suit tasks like towel folding. He predicts more than 10 years before profitable humanoid deployment — [Brooks, 2025-09-26](https://rodneybrooks.com/why-todays-humanoids-wont-learn-dexterity/).
- Who is reviving it: the "easy-to-teach general-purpose arm" idea now lives in VLA startups and humanoid makers (see Q3). Rethink's own relaunch did not survive.
- Remaining blockers: precision (5 mm-class placement is doable per Figure at BMW, but sub-mm assembly is not shown). Cost against UR-class cobots. No independent reliability data.
- **Opinion:** AI-fit medium. AI removes the programming-effort barrier that limited Baxter's redeployability, but Baxter also lost on precision and price, which AI does not fix. Crowding: very high. Every VLA and humanoid company is effectively pursuing "Baxter that learns".

**B2. Willow Garage PR2: general-purpose mobile manipulation**
- Real problem: a robot that does varied household and workplace manipulation (doors, outlets, towels) — [Wikipedia PR2, accessed 2026-12-16](https://en.wikipedia.org/wiki/PR2_robot). Demand evidence is weak commercially (research buyers only; 11 loaned units cited). It closed for funding reasons — [Bloomberg, 2014-02-20](https://www.bloomberg.com/bw/articles/2014-02-20/robotics-research-lab-willow-garage-shuts-down).
- AI-fixable gaps (my classification): task generalization, perception, and manipulation in unstructured settings. The bottleneck was per-task programming; PR2 demos were hand-engineered (inference).
- 2022–2026 capability evidence:
  - π0.6 ran a full shift of order packaging at Ultra's customer site at 96.4% autonomy (company claim) — [Physical Intelligence partner post, Feb 2026](https://www.pi.website/blog/partner) (429 on fetch; figures from search summary).
  - Apptronik Apollo 2 collects data for Gemini Robotics at Mercedes-Benz, GXO and Jabil. A DeepMind post says Apollo 2 with Gemini Robotics transferred to Mercedes-Benz production "with very little drop-off" (vendor claim) — [Automate.org, 2026](https://www.automate.org/industry-insights/google-deepmind-releases-gemini-robotics-2-5); [Robotics & Automation News, 2026-07-06](https://roboticsandautomationnews.com/2026/07/06/apptronik-launches-robot-park-to-train-apollo-humanoid-robots-with-google-deepmind/).
  - Independent caution: it is an open question how well these results hold "across unseen hardware, unfamiliar settings and commercial deployment" — [AIM Media House, date not captured](https://aimmediahouse.com/ai-startups/robots-learn-from-doing-physical-intelligence).
- Who is reviving it: Physical Intelligence, Google DeepMind with Apptronik (Apptronik added $520M in Feb 2026 to ramp Apollo production — [The Robot Report, Feb 2026](https://www.therobotreport.com/apptronik-brings-in-another-520m-to-ramp-up-apollo-production/)), Figure, Agility.
- Remaining blockers: safety certification for mobile manipulators in shared spaces (Brooks advises staying 3 m from full-size walking robots — [Brooks, 2025-09-26](https://rodneybrooks.com/why-todays-humanoids-wont-learn-dexterity/)), cost, dexterity and precision, and long-tail reliability.
- **Opinion:** AI-fit high. This is the purest "AI was the missing piece" case, because PR2's hardware was adequate for many tasks and the software could not generalize. Crowding: extremely high and very well funded, so not a gap for a newcomer.

**B3. SoftBank Pepper: language understanding and usefulness versus reliability**
- Real problem: front-of-house greeting, wayfinding and basic Q&A in retail and banks. About 27,000 units were built, which shows initial demand — [Reuters/Euronews, 2021-06-28](https://www.euronews.com/2021/06/28/uk-softbank-group-robotics-exclusive). Sales then collapsed to under 100 units in some months — [Bloomberg, 2021-06-29](https://www.bloomberg.com/news/articles/2021-06-29/softbank-mothballs-once-hyped-1-800-pepper-humanoid-robot) (via search summary).
- Failure causes: "limited functionality" (AI-fixable: language understanding, task generalization; also no manipulation), "unreliability" (not AI-fixable: reliability), and organizational culture clash (not AI-fixable: execution) — [Reuters/Euronews, 2021-06-28](https://www.euronews.com/2021/06/28/uk-softbank-group-robotics-exclusive).
- 2022–2026 AI: LLMs and VLMs plainly address open-ended conversation and scene understanding. **However, I found no production-deployment evidence of LLM-powered reception or retail humanoids in this pass** (see Gaps).
- Who is reviving it: not established by sources gathered here.
- Remaining blockers: proving ROI for a robot that talks but cannot manipulate, hardware reliability, and the kiosk/tablet substitute.
- **Opinion:** AI-fit medium-high on the conversation gap but low on the business case. LLMs make the robot articulate, not useful; a $20 tablet chatbot captures most of the value. Crowding: unknown (not researched).

**B4. Savioke Relay and Fellow Robots NAVii: service robots limited to one narrow task**
- Real problem: hotel amenity delivery (Relay) and in-store product finding plus inventory (NAVii). Relay was in 70 hotels by Jan 2018 — [IEEE Spectrum, Jan 2018](https://spectrum.ieee.org/view-from-the-valley/robotics/industrial-robots/ces-2018-delivery-robots-are-fulltime-employees-at-a-las-vegas-hotel) — and "hundreds" with more than 1M deliveries by 2022 (company claim) — [BusinessWire, 2022-04-11](https://www.businesswire.com/news/home/20220411005239/en). NAVii was in 11 Lowe's stores in 2016 — [Inc., 2016](https://www.inc.com/tess-townsend/lowes-introduces-lowebot.html).
- Failure causes:
  - Savioke's product line was sold to Relay Robotics in 2022, and the reason is **not documented**.
  - NAVii's end is **not documented**.
  - Inferred AI-fixable limits (my analysis, unsourced): single-purpose delivery (no manipulation, e.g. elevator or door integration needed) and scripted Q&A (language).
  - Inferred non-AI factors (my analysis, unsourced): the COVID hotel-occupancy shock and per-property ROI on low-value deliveries.
- Who is reviving it:
  - LG led a $60M Series C in Bear Robotics (Servi serving robots) in March 2024 — [TechCrunch, 2024-03-12](https://techcrunch.com/2024/03/12/bear-robotics-a-robot-waiter-startup-just-picked-up-60m-from-lg). LG took majority control in January 2025 at a reported ~$600M valuation — [TechCrunch, 2025-01-24](https://techcrunch.com/2025/01/24/lg-electronics-takes-majority-stake-in-bear-robotics-reportedly-valuing-startup-at-600m).
  - Bear has reportedly bought UK manipulation startup Kinisi and is seeking about $300M to move toward "physical AI" — [Automate.org, date not captured (2026)](https://www.automate.org/robotics/news/bear-robotics-wants-300-million-the-bigger-bet-is-what-comes-next/boa).
  - Relay Robotics continues to sell to hotels — [Relay Robotics, date not captured](https://relayrobotics.com/blog/hotel-delivery-robot-deployed-in-los-angeles-california).
- Remaining blockers: unit counts and ROI data are not public, and manipulation adds cost.
- **Opinion:** AI-fit medium. Adding VLA manipulation and LLM interaction could turn single-task carts into multi-task staff helpers. The cart-only delivery category is already commoditized and crowded (LG/Bear plus Asian vendors I did not verify).

**B5. Bossa Nova shelf scanning (and Simbe as the survivor): perception was good enough, while ROI and customer concentration decided the outcome**
- Real problem: out-of-stocks and price errors. Demand was real (Walmart deployed robots in 350–600 stores, depending on source).
- Failure: Walmart judged humans got "similar results" and folded inventory checks into online-order picking — [Retail Dive, 2020](https://www.retaildive.com/news/walmart-ends-aisle-scanning-robot-contract/588306/). Bossa Nova then could not replace its single large customer — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/). Tags: cost/ROI and business model, not AI-fixable.
- Simbe solved it with the same core CV approach, by diversifying across 29 brands and adding data revenue-share. It has more than 3,000 contracted robots by 2026, and "hasn't put foundation models into the robot itself" as of 2024 — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/); [TechRepublic, 2026](https://www.techrepublic.com/article/news-simbe-3000-contracted-retail-robots/).
- 2022–2026 AI relevance: VLMs could raise recognition accuracy and extract more value from the same images (planogram compliance, analytics). Skaff says moving toward a foundation model needs large data-capture investment — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/).
- **Opinion:** AI-fit low-to-medium as a cause of failure, since the business model was the fix, not AI. This is a useful counter-example: the revival worked without foundation models. Crowding: Simbe leads; competitors were not verified in this pass.

**B6. Miso Robotics Flippy (with Creator, Spyce, Café X, Zume): food-prep manipulation where ROI and integration dominate**
- Real problem: QSR labour shortages and hot, repetitive fry and grill work. The CEO says "We can't hire enough" — [Fortune, 2026-02-26](https://fortune.com/2026/02/26/robot-disruption-fast-food-short-order-cook-flippy-labor-shortage/). Demand signal: White Castle's 2022 commitment to 100 locations — [Robotics 24/7, 2022](https://robotics247.com/article/miso_robotics_to_install_flippy_2_in_100_more_white_castle_locations).
- Failure: 14 units at end-2025 against a 100-unit plan, and 2024 revenue of about $385K — [Fortune, 2026-02-26](https://fortune.com/2026/02/26/robot-disruption-fast-food-short-order-cook-flippy-labor-shortage/). Causes cited in the same article:
  - Automation requires restructuring the whole restaurant (Agrawal). Tag: integration, not AI-fixable.
  - Hardware costs are falling more slowly than AI software costs (Marinescu and Kording). Tag: cost.
  - An MIT/IBM study (Jan 2024) found humans cheaper than AI automation more than 75% of the time. Tag: ROI.
- Food-service counterparts: Spyce, as hard automation without foundation models, found an acquirer at $186.4M — [Restaurant Dive, 2025-11-06](https://www.restaurantdive.com/news/sweetgreen-sells-spyce-to-wonder-186-million/804959/). Zume, Creator and Café X died on business model and pandemic demand shocks (see A8–A10).
- **Opinion:** AI-fit low-medium. VLAs could make a kitchen arm handle more menu items, but the binding constraints are kitchen redesign, capex, uptime and franchisee ROI. Crowding: medium (Miso, Wonder/Spyce and others unverified). Revival evidence is weak.

### Inferences
- **Opinion:** robots that rose or survived (Kiva, Simbe, Aethon TUG, Spyce/Infinite Kitchen) mostly avoided hard perception and dexterity by changing the task. Kiva moved shelves to people instead of picking. Simbe only looks at shelves. TUG only carries. Spyce turned cooking into a structured makeline. The failures that were truly capability-bound (Baxter/Sawyer, PR2, Pepper) attempted open-ended manipulation or interaction a decade early.
- **Opinion:** "AI was the missing piece" holds cleanly only for general-purpose manipulation (PR2, Baxter's teach-by-demo promise) and for conversational usefulness (Pepper, NAVii). Even there, price, precision hardware and reliability were co-primary causes that AI does not fix.
- Inference: Rethink's 2024 relaunch failed in 2025, during the VLA boom. Having the right AI timing did not rescue a weak business.
- Inference: Sarcos/Palladyne is an attempted pivot from "hardware company that failed" to "AI software company". It has not shown commercial traction in sources found.

### Gaps
- Toyota HSR: not researched (budget). It was primarily a research platform; I found no business-buyer evidence.
- Cleaning robots (Brain Corp, Avidbots, SoftBank Whiz) are in scope but were not researched. Reuters notes only that SoftBank pivoted to Whiz in 2021.
- Fellow Robots NAVii: no source on discontinuation, unit counts or company status.
- Savioke: no primary source on why it sold its product line to Relay Robotics, and no Relay subscription price.
- Bossa Nova: no price, and no final shutdown date. Fortune 2024 says it "shut down" but gives no date.
- Creator: permanent closure date not confirmed.
- PR2 price (~$400K is commonly cited) and total units sold were not verified.
- Baxter/Sawyer exact unit counts: Brooks says only "thousands".
- Pepper: named business customers, rental price, and any LLM-era revival evidence were not found.
- Knightscope: fleet size and current pricing not found. The $7/hour figure is circa 2017.
- Fetch Robotics: founding details and installed base not gathered. Zebra says the field fleet size is unclear.

---

## Q2. Which failed mainly because perception, dexterity or programming effort were too hard, and which failed on ROI, reliability or business model?

### Takeaway
Of the 13 failed or stalled machines, I classify 4 as failing mainly or partly on AI-fixable capability limits: Baxter/Sawyer, PR2, Pepper and NAVii/Relay. Even these have co-equal non-AI causes. The other 9 failed mainly on ROI, business model, funding, customer concentration or demand shocks: Bossa Nova, Knightscope, Zume, Creator, Café X, Miso Flippy, Sarcos XO, Fetch, plus Willow Garage's funding exit. The survivors (Simbe, TUG, Spyce/Infinite Kitchen, Kiva) won through business model and task structuring, not better AI.

### Cited Findings
Cause classification table. Causes are sourced; the AI-fixable tags are my classification.

| Machine | Primary documented causes | AI-fixable? | Source (date) |
|---|---|---|---|
| Rethink Baxter/Sawyer | Sales shortfall; failed acquisition; UR competition | No (ROI, business, funding) | [IEEE Spectrum, 2018-10-04](https://spectrum.ieee.org/rethink-robotics-pioneer-of-collaborative-robots-shuts-down) |
| Rethink Baxter/Sawyer | Precision/repeatability (series elastic actuators) | Mostly no (hardware reliability) | [The Robot Report, 2025-09-16](https://www.therobotreport.com/rethink-robotics-shuts-down-again/) (via search summary) |
| Willow Garage PR2 | Founder stopped funding | No (funding); the commercialization barrier (task generalization) is my inference | [Robohub, 2013](https://robohub.org/so-long-and-thanks-for-all-the-bots); [Bloomberg, 2014-02-20](https://www.bloomberg.com/bw/articles/2014-02-20/robotics-research-lab-willow-garage-shuts-down) |
| SoftBank Pepper | "Limited functionality" | Yes (language understanding, task generalization) | [Reuters/Euronews, 2021-06-28](https://www.euronews.com/2021/06/28/uk-softbank-group-robotics-exclusive) |
| SoftBank Pepper | "Unreliability"; culture clash; weak demand and inventory pile-up | No (reliability, execution) | [Reuters/Euronews, 2021-06-28](https://www.euronews.com/2021/06/28/uk-softbank-group-robotics-exclusive); [Bloomberg, 2021-06-29](https://www.bloomberg.com/news/articles/2021-06-29/softbank-mothballs-once-hyped-1-800-pepper-humanoid-robot) |
| Bossa Nova | Humans got "similar results"; COVID process change; single-customer dependence | No (ROI, business model) | [Retail Dive, 2020](https://www.retaildive.com/news/walmart-ends-aisle-scanning-robot-contract/588306/); [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/) |
| Knightscope | Gross loss, widening net loss | No (ROI, reliability/maintenance) | [BusinessWire, 2026-03-30](https://www.businesswire.com/news/home/20260330703849/en/Knightscope-Reports-2025-Results-Advances-Autonomous-Security-Force) |
| Knightscope | Navigation incidents (fountain 2017, toddler 2016); alerts not linked to police | Partly yes (navigation, perception); partly no (integration) | [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Knightscope) |
| Zume | Cash burn; cheese sliding off in moving ovens; insolvency | No (business model, execution) | [Restaurant Business, 2020-01-10](https://www.restaurantbusinessonline.com/technology/zume-shuts-down-its-robot-powered-pizza-business); [Futurism, 2023](https://futurism.com/the-byte/robot-pizza-startup-shuts-down) |
| Creator | Pandemic emptied SoMa | No (demand shock, business model) | [The Spoon, 2020](https://thespoon.tech/creator-temporarily-closes-its-robot-restaurant/) |
| Café X | SF stores were "prototypes"; airports hit by pandemic | No (ROI, business model) | [Crunchbase News, 2020-01-07](https://news.crunchbase.com/venture/robotic-coffee-startup-cafe-x-shutters-stores-pivots-to-airports/); [Vending Times, 2020-08-13](https://www.vendingtimes.com/news/cafex-closes-robotic-coffee-bars/) |
| Miso Flippy | Restaurant restructuring; slowly falling hardware costs; humans cheaper | No (integration, cost/ROI) | [Fortune, 2026-02-26](https://fortune.com/2026/02/26/robot-disruption-fast-food-short-order-cook-flippy-labor-shortage/) |
| Sarcos Guardian XO | 2 units shipped against 500/yr projected; hardware halted | No (execution, manufacturability, funding) | [Wikipedia Palladyne AI, accessed 2026-12-16](https://en.wikipedia.org/wiki/Palladyne_AI) |
| Fetch (Zebra) | Commoditization; ~30x-revenue acquisition; small target segment | No (business model) | [Forkliftaction, 2025-12-18](https://www.forkliftaction.com/news/winding-down-of-fetch-robotics-a-cautionary-tale.aspx?n=31906) |
| Fellow NAVii, Savioke Relay | Not documented | Unknown | See Q1 Gaps |

Other cited evidence:
- Cost-versus-labour evidence across categories: a January 2024 MIT/IBM study found it cheaper to use humans than to automate with AI more than 75% of the time — [Fortune, 2026-02-26](https://fortune.com/2026/02/26/robot-disruption-fast-food-short-order-cook-flippy-labor-shortage/). Note: this study concerned vision-automatable tasks, so applying it to robots is Fortune's framing.
- Brooks, the founder of the clearest "too early" case (Rethink), argues that today's learning methods still lack the touch data needed for dexterity — [Brooks, 2025-09-26](https://rodneybrooks.com/why-todays-humanoids-wont-learn-dexterity/).

### Inferences
- **Opinion:** two-thirds or more of this list would not be rescued by 2026 AI alone. Kitchen, coffee, pizza, exoskeleton, AMR and security robots died on capex, uptime, integration, single-customer dependence or pandemic demand shocks.
- **Opinion:** the categories where AI changes the answer are (a) redeployable manipulation (Baxter/PR2-type) and (b) open-ended interaction (Pepper/NAVii-type). For (b), the business value of conversation without manipulation is questionable.
- Inference: Knightscope's 2026 strategy is to buy a human guard firm and push robot-plus-guard "security force" revenue. This implies the robot alone did not sell on ROI, independent of AI quality.

### Gaps
- No primary failure post-mortems were found for Savioke, Fellow Robots, Creator or Bossa Nova's final closure.
- Rethink's 2025 second shutdown lacks a detailed public reason.
- Quantitative reliability data (MTBF, uptime) for any of the failed machines was not found.

---

## Q3. Where are revivals already shipping, and what deployment evidence exists? (Including whether 2022–2026 AI works at production reliability)

### Takeaway
Revivals that are shipping at scale are mostly not foundation-model-driven: Simbe (3,000+ contracted), Amazon/Kiva (1M robots), Aethon TUG (~140+ hospitals), Sweetgreen/Wonder Infinite Kitchen (20+ restaurants) and Bear/LG Servi (counts undisclosed). Foundation-model-driven revivals of the Baxter/PR2 idea have single-site, company-reported production runs. Figure 02 at BMW ran 1,250+ hours over 11 months. Agility Digit at GXO moved 100,000+ totes. π0.6 ran a full shift at 96.4% autonomy at Ultra's customer site. None publishes independently audited reliability, and Figure did not publish achieved accuracy or intervention rates.

### Cited Findings
**Revival evidence: non-foundation-model robots in the same categories**
- Shelf scanning: Simbe has 3,000+ contracted Tally robots (2026) — [TechRepublic, 2026](https://www.techrepublic.com/article/news-simbe-3000-contracted-retail-robots/) (via search summary). It had 29 brands and Schnucks chain-wide in 2024 — [Fortune, 2024-10-24](https://fortune.com/2024/10/24/goldman-sachs-simbe-series-c-robot-business/).
- Warehouse goods-to-person: Amazon deployed its one millionth robot in July 2025 across more than 300 facilities, and DeepFleet targets a 10% travel-time cut (company estimate) — [Amazon, 2025-07-01](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model).
- Hospital logistics: Aethon TUG had about 140 hospitals plus 40 VA centres (2020) — [ExecutiveBiz, 2020](https://www.executivebiz.com/articles/st-engineering-launches-aethon-mobile-robots-to-deliver-supplies-increase-health-safety-amidst-covid-19-pandemic-tom-vecchiolla-quoted). It added an Oracle partnership in Sep 2025 — [ST Engineering, Sep 2025](https://www.stengg.com/en/newsroom/news-releases/st-engineering-aethon-and-oracle-collaborate-to-automate-hospital-supply-chain-processes/).
- Restaurant automation: the Infinite Kitchen is in more than 20 Sweetgreen restaurants, and Wonder now supplies and maintains new units — [Restaurant Dive, 2025-11-06](https://www.restaurantdive.com/news/sweetgreen-sells-spyce-to-wonder-186-million/804959/).
- Service and hospitality: Bear Robotics (LG majority, ~$600M valuation, January 2025) operates in the US, South Korea and Japan; unit counts are not disclosed — [TechCrunch, 2025-01-24](https://techcrunch.com/2025/01/24/lg-electronics-takes-majority-stake-in-bear-robotics-reportedly-valuing-startup-at-600m). Relay Robotics continues Savioke's product — [Relay Robotics, undated](https://relayrobotics.com/blog/hotel-delivery-robot-deployed-in-los-angeles-california).

**Revival evidence: foundation-model and learned-policy robots (the Baxter/PR2 idea)**
- **Figure 02 at BMW Spartanburg** — [Figure AI, 2025-11-19](https://figure.ai/news/production-at-bmw) (company claim):
  - 11-month deployment loading sheet metal onto welding fixtures, in 10-hour shifts Monday to Friday.
  - More than 1,250 operating hours and more than 90,000 parts loaded, contributing to over 30,000 X3s.
  - Targets were an 84 s cycle (37 s load), more than 99% placement success per shift, zero interventions, and 5 mm tolerance in 2 s. **Achieved values were not reported.**
  - The forearm was the top hardware failure point. The fleet has been retired in favour of Figure 03.
- **Agility Digit at GXO Flowery Branch** — [Agility Robotics, 2025-11-20](https://www.agilityrobotics.com/content/digit-moves-over-100k-totes) (company claim):
  - More than 100,000 totes moved (AMR to conveyor, plus stacking).
  - Uses a learning-from-demonstration pipeline combining teleoperation, policy training, RL and simulation.
  - No uptime or intervention data, and no robot count.
  - Context: started 2024 under a multi-year robots-as-a-service agreement described as the first formal commercial humanoid deployment — [Agility Robotics, 2024](https://agilityrobotics.com/content/gxo-signs-industry-first-multi-year-agreement-with-agility-robotics). Expanding to more US e-commerce sites — [The Robot Report](https://www.therobotreport.com/agility-gxo-logistics-plan-expanded-deployment-digit-humanoid/) (date conflicts between 2025 and 2026 across sources).
- **Physical Intelligence**:
  - π0.6 at Ultra's customer site: a full shift of order packaging at 96.4% autonomy, with throughput gains when Ultra's pre-training data was added (company claim) — [Physical Intelligence, Feb 2026](https://www.pi.website/blog/partner) (fetch returned 429; from search summary).
  - π*0.6 (RECAP): more than 2x throughput on hard tasks, at least 2x lower failure rates, and day-long espresso making plus factory box assembly (company claim) — [Physical Intelligence, Nov 2025](https://pi.website/blog/pistar06); [arXiv 2511.14759](https://arxiv.org/abs/2511.14759).
  - A third-party aggregator cites an 18-hour espresso run and 59 chocolate boxes. These are unverified and excluded.
- **Google DeepMind Gemini Robotics with Apptronik**:
  - Apollo 2 is mainly a data-collection and training platform at Mercedes-Benz, GXO and Jabil — [Robotics & Automation News, 2026-07-06](https://roboticsandautomationnews.com/2026/07/06/apptronik-launches-robot-park-to-train-apollo-humanoid-robots-with-google-deepmind/).
  - DeepMind claims Apollo 2 with Gemini Robotics transferred to Mercedes production with little drop-off (vendor claim) — [Automate.org, 2026](https://www.automate.org/industry-insights/google-deepmind-releases-gemini-robotics-2-5).
  - Apptronik raised $520M (Feb 2026) to ramp production — [The Robot Report, Feb 2026](https://www.therobotreport.com/apptronik-brings-in-another-520m-to-ramp-up-apollo-production/). No disclosed count of paying customers was found.

**Stalled or retreating revivals (2023–2026)**
- Rethink relaunch: shut down in 2025 — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Rethink_Robotics).
- Knightscope: K7 pilot commercialization expected late 2026; net loss $33.8M in FY2025 — [BusinessWire, 2026-03-30](https://www.businesswire.com/news/home/20260330703849/en/Knightscope-Reports-2025-Results-Advances-Autonomous-Security-Force).
- Miso: 14 units at end-2025 — [Fortune, 2026-02-26](https://fortune.com/2026/02/26/robot-disruption-fast-food-short-order-cook-flippy-labor-shortage/). Miso bought Zignyl (restaurant AI) at the start of 2026 (same source) and claims to have bought Zume's patents (company page).
- Zebra/Fetch: exit decided 2025-12-09 — [Forkliftaction, 2025-12-18](https://www.forkliftaction.com/news/winding-down-of-fetch-robotics-a-cautionary-tale.aspx?n=31906).
- Palladyne AI (ex-Sarcos): software-only, with no hardware revival — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/Palladyne_AI).

**Sceptical evidence on production reliability**
- Brooks: VLA-style learning from video and teleoperation gives roughly 1–3 cm precision (citing Benjie Holson). He predicts more than 10 years to the first profitable humanoid deployment — [Brooks, 2025-09-26](https://rodneybrooks.com/why-todays-humanoids-wont-learn-dexterity/).
- The open question is whether VLA results hold across unseen hardware, settings and commercial deployment — [AIM Media House, undated](https://aimmediahouse.com/ai-startups/robots-learn-from-doing-physical-intelligence).

### Inferences
- **Opinion:** 2022–2026 AI is at "single-site, single-task, company-reported production" maturity for manipulation (tote moving, sheet-metal loading, order packing). That is real progress beyond demos, but not yet the multi-site, multi-task, audited reliability a Baxter or PR2 buyer would need to redeploy one robot across many jobs.
- **Opinion:** the tasks in production (tote transfer, part loading at 5 mm tolerance, packing) are structured logistics tasks, close to where Kiva-style restructuring already works. VLAs are winning first where the task is nearly structured anyway.
- **Opinion, crowding:**
  - General-purpose manipulation: extremely crowded and capital-heavy (Figure, Agility, Apptronik/DeepMind, Physical Intelligence).
  - Hotel and restaurant delivery: crowded and consolidating (LG/Bear).
  - Shelf scanning: led by Simbe, with competitors not assessed.
  - Kitchen robots: medium crowding and weak traction.
  - Security robots: thin and loss-making.
  - Industrial exoskeletons: largely abandoned (Sarcos).
- **Opinion, AI-fit summary:**

| Machine | AI-fit | Revival crowding |
|---|---|---|
| PR2 | High | Very high |
| Baxter/Sawyer | Medium | Very high |
| Pepper | Medium-high on the capability gap, low on ROI | Not assessed |
| Relay/NAVii | Medium | High |
| Knightscope | Medium (perception, navigation) | Low-medium |
| Bossa Nova | Low-medium | Simbe-dominated |
| Flippy, Creator, Café X, Zume | Low-medium | Medium |
| Sarcos XO | Low | Low |
| Fetch | Low | Very high (commoditized AMRs) |

### Gaps
- No independent (non-vendor) audits of uptime, intervention rates or ROI were found for any foundation-model deployment.
- Figure did not publish achieved accuracy or intervention numbers, and Agility gave no robot count or uptime.
- I could not fetch the PI partner post directly (HTTP 429). Its 96.4% figure comes from a search summary of PI's own page.
- RT-2 and NVIDIA GR00T: no production-deployment evidence was gathered in this pass.
- No evidence was found of LLM or VLM upgrades deployed at scale in retail-assistant, reception or security robots (the Pepper, NAVii and Knightscope revival path).
- Unit counts for Bear/LG Servi and Relay Robotics are not public in the sources found.
- Asian service-robot vendors (Pudu, Keenon and others), cleaning-robot revivals, and security competitors (e.g. Cobalt) were not researched within the search budget.
