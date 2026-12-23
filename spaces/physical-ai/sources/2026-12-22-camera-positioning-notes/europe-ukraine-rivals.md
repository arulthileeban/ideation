# Camera-based drone positioning: the product is taken; the leftover openings are narrow and unproven

- **Date:** 2026-12-22
- **Scope:** navigation only. Targeting and weapon guidance are left out, including where a vendor sells both.
- **Builds on:** [US, Israel and Asia-Pacific startups](../2026-12-19-gnss-denied-navigation-notes/us-israel-apac-startups.md) and [incumbents](../2026-12-19-gnss-denied-navigation-notes/incumbents-and-in-house.md), both 2026-12-19. Companies covered there are named here only for comparison.
- **Limits:** desk research, 25 searches, no buyer calls and no product tests.

**How to read the labels**

- **[Company]** a vendor's own claim, including press repeating it. **[Independent]** reporting, public records, code or a paper. **[Estimate]** or **[Opinion]** is mine.
- **(read)** I opened the page, through a fetch tool that extracts text. **(snippet)** I saw only a search summary, so check it before quoting.
- Pages with no date are marked undated; all were checked on 2026-12-22.

## Summary

- **Verdict (opinion): do not build another camera positioning product.** Confidence about 85%.
- **Europe and Ukraine are crowded too.** This pass profiles 12 specialists in camera or map-based navigation, on top of the US, Israeli and Asian field. The earlier notes only mentioned three of them in passing (SE3, Zero Industries, Lendurai). At least five sell or are preparing small add-on modules or packages.
- **The low end is already cheap.** A 16 g camera module that tracks movement sells for €102. An MIT-licensed project that matches the ground to satellite images reported 2.94 m average error in real flights.
- **The hard parts are still unsolved:** night, water, plain fields, low altitude and out-of-date maps. Funded rivals are already working on them, and some limits are physical.
- **Most open segment: commercial inspection and survey near jamming zones.** The operating pain is documented. Nobody was found saying they would pay to fix it, and an ESA-backed Hungarian team started on it in November 2026.
- **What a small security and software team could own:** independent testing and position-trust evidence across vendors, not the positioning engine. That is idea 3 in a narrower form, and demand for it is also unproven.

## 1. European and Ukrainian companies

### Specialists and module makers

| Company | Product and hardware | Claimed accuracy | Price | Funding, customers and status |
|---|---|---|---|---|
| **SE3** (Munich) | Onboard AI for GPS-free navigation plus a shared 3D battlefield map; no single hardware maker required [E1] | None given; CEO says "very robust" [E1] | Not found | US$30m Series A led by Accel; about 40 staff; Bundeswehr contract, for fleet-command software; says it is deployed in Ukraine [E1] |
| **Zero Industries** (Toulouse) | HELIOS: camera, onboard sensors, AI [E2] | None given | Not found | €3.2m seed at €25m valuation; six staff; works with Airbus and the French and Singapore armies; forecasts thousands of units in 2027 [E2, E3] |
| **Delian** (Greece) | Osiris: matches terrain to satellite maps [E4, E5] | Under 20 m on average [E4] | Called "low-cost"; no figure | Over 3,000 km flown in Ukraine; Ukrainian subsidiary and local manufacturing partner; in NATO DIANA 2026 [E4, E5] |
| **Vydar** (Delft) | Forge: 40 g, 5 W, replaces the GPS unit on ArduPilot and PX4; encrypted, will not start if tampered with [E6] | About 20 m over a 1,000 km² test map [E7] | Not found | Listed as "available now". Claims line capacity of 100,000 modules every six weeks. No customers named [E6, E7] |
| **Spectacular AI** (Helsinki) | SAI-V8: 70 g module; also sold as software; day and thermal cameras supported [E8] | About 10 m typical error over 50–92 km, flown on a Cessna in 2024 [E9] | Contact sales | Module due Q1 2027; software available now. No customers named [E8] |
| **Fiducial** (Delft) | Pathfinder: sideways-looking motion tracking plus terrain recognition [E10] | None given | Not found | Just over €2m; pilots with drone makers, trying to convert them to orders [E10] |
| **Lendurai** (Estonia) | Neocortex: software, computer and cameras for PX4 [E11] | None given | Not found | €5.57m seed (June 2025); UVision partnership; says it is combat-tested [E11, and the 2026-12-19 notes] |
| **Kessari** (UK) | SCOUT: matches camera view to stored maps; two-week integration claimed [E12] | None given | Aims for an "automotive price point"; no figure | Founded 2025, launched 2026-12-02 after a "proof of concept". No tests, customers or funding disclosed [E12] |
| **Twist Robotics** (Ukraine) | OSCAR: matches camera view to mapped landmarks, feeds the autopilot [E13] | About 20 m, including fog and night [E13] | Not found | Claims 500,000 km of test and operating data over 24 months [E13] |
| **NORDA Dynamics** (Ukraine) | Developing a separate optical navigation module [E14, snippet] | Not found | Not found | US$1m round (Sept 2025); other products used by "dozens" of Ukrainian makers [E15] |
| **Blue Arrow** (Ukraine) | Compares video with a map; tracks speed and direction [E16] | Not found | Not found | Shown by the digital minister in June 2025. No later status found |
| **Farsight Vision** (Ukraine/Estonia) | Ground robots: laser sensor matched to a 3D model made in advance [E17] | Not found | Not found | Presented October 2026. Autonomous return over a few km planned by end of 2026 |

### Others worth knowing

- **Drone makers building their own.**
  - PG Robotics has an optical module, "Salamandra", in Lucky Strike-2.1. It tracks movement between frames, and the system was still being finalised in July 2026 [E18].
  - KrattWorks (Estonia) compares downward images with stored satellite pictures in its Ghost Dragon drone [E19].
  - Buntar builds an AI navigation module tailored to its own aircraft [E20].
- **Non-camera or unclear.** KSE Institute names Bavovna alongside Twist Robotics for GPS-free navigation [E20], but Bavovna's site gives no method, accuracy or price [E21]. Sine Engineering's site could not be read, so nothing is claimed about it here.
- **Publicly funded rivals.**
  - KrattWorks led a US$6m European Defence Fund consortium that includes GIM Robotics [E22].
  - ESA contracted Rift Dynamics (Norway) in October 2026 to keep cheap drones flying for 10 minutes without satellites [E23].

### Takeaways

- **No independent accuracy result was found for any company in the table.** Reported numbers cluster around 10–20 m.
- **Nobody in the table publishes a price.** A Ukrainian expert put optical modules at "several thousand dollars" up to about US$10,000–20,000, speaking about Russian systems [E24]. Vermeer's roughly US$20,000 is in the earlier notes.
- **Brave1:** no listing or price for a standalone camera navigation module was found on Brave1 Market. The marketplace itself was not browsed, so this is weak evidence of absence.

## 2. The low-cost end

### Modules under US$1,000

| Product | Price | What it does | Limits |
|---|---|---|---|
| **MicoAir MicoVIO** | **€102.19**, in stock (about US$119, estimate) [L1] | Tracks movement with a camera, motion sensor and laser rangefinder; 16 g; works with ArduPilot and PX4 [L1] | 30 m ceiling; error about 1% of distance; no map, so error grows [L1] |
| **UNIBIRD N200M** | **US$399** [L2] | Same idea; 128 g [L2] | 200 m ceiling, 15 m/s; error "within 2%"; no map [L2] |
| **RoboBaton Neo** | Not stated [L3] | Same idea; 15.6 g, 0.6 W [L3] | Software unfinished in November 2026; about 0.4% average error on a standard dataset, not in outdoor flight [L3] |

Skyline Nav AI's "as low as US$1,000" module is in the earlier notes. **No module under US$1,000 with published, flight-tested map matching was found.** That sounds like a gap, but the open-source work below shrinks it.

### Open-source stacks

| Project | Licence | What it gives | Catch |
|---|---|---|---|
| **NGPS** | MIT [L4] | Matches a downward camera to satellite images and feeds ArduPilot. **2.94 m average error (RMSE) over five real flights, about 47 minutes in total** [L5] | 60–150 m altitude, 2–4 m/s, Jetson Orin NX. Needs about 40 m or more of height; weaker over fields and with old images. No night or seasonal tests [L5] |
| **OpenVINS, VINS-Fusion, ORB-SLAM3** | GPL-3.0 [L4] | Track movement from camera and motion sensor | No absolute position on their own. The licence is awkward for closed products (opinion, not legal advice) |
| **NVIDIA cuVSLAM** | NVIDIA licence; commercial use allowed, NVIDIA hardware only [L4] | Fast movement tracking on Jetson | Ties you to NVIDIA |
| **LightGlue** | Apache-2.0 [L4] | Matches image features | Often paired with SuperPoint, whose original licence is **non-commercial research only** [L4] |

- **A correction to the 2026-12-19 notes.** They described this ArduPilot community work as "still in development". It now has an MIT-licensed release, a published paper and real flight results. The paper says only part of the implementation is open [L5].
- **One person can get close.** A solo developer posted a commercial ArduPilot module in November 2026 with 1.9 m average error. That was simulation only, with first real flights planned for December [L6].
- **Real maps are the weak point.** In one public benchmark, the best method placed 74% of images within 5 m using custom aerial maps, but only 18.5% using ordinary satellite maps with coarse height data [L7].

### Built-in features from drone makers

- **DJI:** vision hold works at roughly 0.5–30 m over textured ground in decent light. Water, snow and plain pavement defeat it. When satellite signal is weak, the Mavic 3E and 3T are capped at about 30 m in good light, or 3 m in the dark [L8]. Current Matrice 400 limits could not be checked because the DJI page did not load.
- **FIMI X8T V2027** (announced 2026-12-07): the company claims GPS-free hovering, waypoint flight and return home up to 300 m, aimed at inspection. No price yet [L9]. **This is the clearest sign that GPS-free flight is becoming a standard feature on civil drones** (opinion).
- **Skydio X10D:** returns home by vision alone, but that is the defence version [L10].

### How fast are prices falling?

- **Like for like, no fall was found.** UNIBIRD held US$399 from November 2025 to March 2026, while claiming to halve the weight [L2, L11].
- **The entry price has dropped.** The cheapest module found is now about 70% below UNIBIRD (estimate), but it works only up to 30 m instead of 200 m. MicoVIO's launch date was not found, so no yearly rate can be given.
- **Buyers push software toward zero.** A Ukrainian drone maker says software's share of an attack drone's unit cost "approaches zero". Another says state buyers check hardware costs easily but not the value of in-house code. State contracts cap profit at 25% of cost [L12].

## 3. New since the 2026-12-19 notes, or missed by them

**Since 2026-12-19:** no new funding round, launch, acquisition, failure or price cut was found. Three days is a short window, and two searches are not proof.

**Missed by those notes:**

| Date | Event | Why it matters |
|---|---|---|
| 2026-12-07 | FIMI announces GPS-free navigation for inspection drones [L9] | Drone makers are absorbing the civil feature |
| 2026-12-02 | Kessari launches SCOUT [E12] | Another new entrant aiming at car-industry prices |
| 2026-11-17 | US Navy ScanEagle flies six hours over open ocean using Rhoman Aerospace's camera system; under 0.5% drift claimed [N1] | Weakens the idea that over-water flight is untouched |
| 2026-11-05 | ESA-backed Datakart (Hungary) starts a 24-month project for solar-park and power-line-type inspection [N2] | A direct rival in the most open segment |
| 2026-11-04 | Solo developer offers a commercial map-matching module for ArduPilot [L6] | Low barrier to entry |
| 2026-10-28 | ESA contracts Rift Dynamics [E23] | Public money for cheap drones |
| 2026-10-16 | European Defence Agency trial: image navigation worked over land, less well over sea [N3, snippet] | Rare non-vendor evidence of the sea limit |
| 2026-09-22 | Cognex agrees to buy RealSense, a depth-camera supplier, for about US$500m [N4] | Supply risk for low-volume builders (opinion) |
| 2026-07-21 | NGPS paper with real flights [L5] | Basic map matching is now public knowledge |
| 2026-04-30 | Fiducial raises just over €2m [E10] | Another European entrant |

**Failures and closures:** none found. **Acquisitions of camera-navigation companies:** none found beyond Quantum Systems–Spleenlab, already in the notes.

## 4. Segment table

Crowding and openness are **opinions** based on the vendors found. "Not found" means this research did not find a buyer complaint, not that none exists.

| Segment | How crowded | Who leads | What still hurts |
|---|---|---|---|
| **Small attack drones** | Very high | Auterion, domestic Ukrainian modules | Cost pressure and integration: modules are "far from plug-and-play" across different cameras and computers [E20]. That passage is about guidance software; navigation likely has the same problem (opinion) |
| **Reconnaissance** | Very high | Skydio, Quantum Systems, Asio, Twist Robotics, Theseus | Interceptors force drones to fly higher and faster [E20]. Night and low-texture ground |
| **Long-range fixed-wing** | High | Vermeer, Delian, Vantor, UAV Navigation, Spectacular AI | Map preparation, seasons, sea crossings, price |
| **Commercial inspection** | **Medium, rising** | Skydio, DJI and FIMI features; Datakart starting | Crashes and flight bans near jamming on Lithuania's coast [S1]; DJI's 30 m vision limit [L8] |
| **Delivery** | Unknown | Not found | Nothing found on what Zipline, Wing or Manna do without GPS |
| **Mapping and survey** | Low for navigation add-ons | Satellite-corrected GPS (RTK) | Needs centimetres. Camera navigation gives metres, so it can bring the drone home but cannot replace survey accuracy (opinion) |
| **Agriculture** | Low | GPS with RTK | Plain fields are where matching is weak [L5]. No farmer complaint found |
| **Public safety** | Medium to high | Skydio; Skyline Nav AI also targets it | Not found |
| **Indoor and underground** | High | Flyability, Emesent, Exyn, all using laser scanning [S2, snippet] | Darkness and dust favour lasers over cameras (opinion). No prices or complaints found |
| **Ground robots** | Medium, rising | TERN, Farsight Vision, GIM Robotics | Navigation and communications remain "acute" for Ukrainian ground robots [E20] |
| **Maritime craft** | Low for camera products | None found; research projects only [S3, snippet] | No landmarks at sea. One research system failed when the coast left the camera's view [S3, snippet] |

## 5. Real openings, or just hard problems?

| Gap | Verdict (opinion) | Reason |
|---|---|---|
| Cheap map matching under US$1,000 | **Closing** | Open code, a solo developer, and Kessari, Vydar and Delian all pushing on cost |
| Night, fog, snow | **Hard problem, funded rivals** | Twist and Endee already claim it; thermal cameras are supported by Spectacular AI and OKSI |
| Over water | **Hard problem, funded rivals** | Rhoman, Tera AI and Tycho.AI are on it |
| Plain fields, low altitude, old maps | **Hard problem** | Shown in papers [L5, L7]; needs data and flying time, which favours funded teams |
| Making any module work with any drone | **Real pain, weak product** | Documented by KSE [E20], but it is service work, and drone makers respond by building in-house |
| Civil inspection near jamming | **Possible opening** | Pain is shown; willingness to pay is not |
| Neutral testing and trust evidence | **Possible opening** | Every number above is a vendor's own. Buyers cannot compare them |

### Who is asking for help?

- **A small Ukrainian company, through the science ministry (2026-11-03).** The call wants an onboard module to find position and orientation under jamming. It says map matching fails over uniform ground, at night and over water. **Only state universities and research institutes can apply** [H1, snippet; the page refused access].
- **UNITE–Brave NATO.** €10m first round, up to €1m per project, including navigation under jamming. **Ukrainian and NATO-country companies must apply together** [H2].
- **Brave1 grants.** UAH 0.5–8m each; "radars and navigation" is among 53 priorities, and foreign startups can now be funded [H3].
- **Vendors that sell through others.** Vydar sells to system integrators [E7]; Zero Industries and Fiducial work with drone makers [E3, E10].
- **Not found:** any rival publicly asking for outside help with map security, testing or trust checks, and any formal partner programme for it.

## 6. What a small security and software team could own

In order of fit (opinion):

1. **Independent test and comparison.** Replay the same recorded flights, jamming, old maps and faked images through several products and publish comparable errors. It needs no new positioning engine.
   - **For:** no independent comparison was found; a December 2026 article calls for repeatable independent tests instead of vendor claims [T1].
   - **Against:** vendors may refuse to take part, and testing is usually a small services business.
2. **Position-trust evidence for civil operators.** Record when the position could be trusted, and why.
   - **For:** a 2025 EU space agency report lists integrity monitoring as a user need. It says some drone operators rely on default autopilot limits when stricter ones are needed [T2].
   - **Against:** 86% of respondents to its user survey had met interference and all of those already have a plan [T2]. That section covers crewed aviation, so it is weak evidence for drones either way.
3. **Security of maps and the position feed.** Signed map packs and protected links to the autopilot.
   - **For:** closest to the team's skills.
   - **Against:** Vydar already advertises encrypted, tamper-resistant hardware [E6]. This narrows the earlier finding that no vendor addresses security, and suggests it becomes a feature.

**Do not own:** the matching algorithm, the camera module, or global map data.

### Reasons to stop entirely

- Better-funded teams exist at every price level.
- No civil buyer was found with a budget for this.
- Defence sales need field testing, local partners and export-control advice that a team of two or three does not start with (opinion).
- Drone makers either build it in or buy the company.
- Proving accuracy needs many flights over many seasons, not just good software (opinion).

## Bottom line

- **Closest rivals:** Vydar (small plug-in module with security features), Spectacular AI (software plus module), Theseus and Skyline Nav AI (from the earlier notes), and Datakart for civil inspection.
- **Cheapest option:** MicoVIO at €102 for tracking movement. For true map-based position, NGPS is free code plus your own computer and camera.
- **Most open segment:** commercial inspection and survey near jamming zones. "Most open" means least served, not proven.
- **Verdict:**
  - Building the positioning product: **stop**, about 85% confidence.
  - Testing or trust evidence for civil operators: **worth a few calls before any code**, low confidence, about 25% that it becomes a business (estimate).
- **What would change this:** three or more inspection operators near the Baltic or Black Sea who lost paid work to jamming and would pay for a retrofit or evidence record; or a drone maker offering to fund independent testing.

## Gaps in this research

- No vendor was contacted, and no product was tested.
- Prices are missing for every European and Ukrainian specialist.
- Brave1 Market was not browsed. Pages for Ukrainska Pravda, the science ministry, the European Defence Agency story and defence-blog refused access. The NORDA article could not be processed.
- Delivery, agriculture, public safety and indoor segments rest on thin evidence.
- Whether DJI aircraft can accept an outside position source was not checked. If they cannot, the civil retrofit market is much smaller.
- Satellite-image licence terms and costs were not checked. NGPS used Google Earth images, which may not be allowed in a commercial product.

## Evidence

All sources checked 2026-12-22.

### Companies

| ID | Claim | Source and date | Type |
|---|---|---|---|
| E1 | SE3 product, funding, staff, contracts, Ukraine use | [Fortune](https://fortune.com/2026/11/12/exclusive-se3-a-munich-startup-building-spatial-intelligence-for-military-drones-gets-30-million-in-series-a-funding/), 2026-11-12 | Read. Funding independent; performance is company |
| E2 | Zero Industries round, valuation, staff, partners, forecast | [Dealroom](https://dealroom.co/news/177835-zero-industries-raises-3-2m-to-fly-military-drones-without-gps/), 2026-12-02 | Read. Forecast and partners are company |
| E3 | HELIOS: "thousands of units in 2027"; works with several drone makers | [IT Brief UK](https://itbrief.co.uk/story/zero-industries-raises-3-2-million-for-gps-free-drones), 2026-12-10 (date from snippet) | Read. Company |
| E4 | Osiris: under 20 m, over 3,000 km, 70–2,000 m altitude, subsidiary | [UNITED24](https://united24media.com/war-in-ukraine/ukraine-tests-tomahawk-style-drone-navigation-module-across-3000-kilometers-of-trial-flights-19617), 2026-06-08 | Read. Company, via Defense Express |
| E5 | Osiris: Greek maker, satellite-map matching, NATO DIANA 2026; scale of use undisclosed | [UNN](https://unn.ua/en/news/ukrainian-drones-tested-a-western-navigation-system-that-operates-like-those-in-cruise-missiles), 2026-05-30 | Read. Mostly company |
| E6 | Vydar Forge: 40 g, 5 W, ArduPilot and PX4, encrypted, "available now" | [Vydar](https://vydar.eu/), undated | Read. Company |
| E7 | Vydar: about 20 m, capacity, sells to integrators. This article gives 30 g and 3 W, which differs from E6 | [IO+](https://ioplus.nl/en/posts/vydar-wants-to-make-gps-denied-navigation-a-european-stronghold), 2025-12-08 | Read. Company |
| E8 | Spectacular AI SAI-V8: 70 g, Q1 2027, thermal support in software | [Spectacular AI](https://www.spectacularai.com/), undated | Read. Company |
| E9 | Typical errors of 9.2–11.8 m over 50–92 km, Cessna 172, Finland, 2024 | [Spectacular AI](https://www.spectacularai.com/gps-free), undated | Read. Company test |
| E10 | Fiducial products, funding, pilots | [Bits&Chips](https://bits-chips.com/article/delft-startup-fiducial-raises-e2m-for-drone-autonomy-without-gps-or-radar/), 2026-04-30 | Read. Status is company |
| E11 | Neocortex: software, computer, cameras; PX4; UVision deal | [Lendurai](https://lendurai.com/), undated; seed: [Tech.eu](https://tech.eu/2025/06/05/lendurai-secures-eur557m-for-autonomous-uav-solutions-in-gps-denied-environments/), 2025-06-05 | Site read, company. Seed is snippet |
| E12 | Kessari SCOUT launch and missing evidence | [DroneXL](https://dronexl.co/2026/12/03/kessari-scout-apex-drone-autonomy-modules/), 2026-12-03; [Interesting Engineering](https://interestingengineering.com/military/kessari-scout-apex-autonomous-drone-navigation-strike-modules), 2026-12-02 | Read. Company release |
| E13 | OSCAR: about 20 m in fog and at night; 500,000 km; feeds autopilot | [NextGen Defense](https://nextgendefense.com/ukraine-drones-vision-navigation/), about January 2026; also [Ukrainska Pravda](https://www.pravda.com.ua/eng/news/2026/01/28/8018266), 2026-01-28 | First read, second snippet (refused access). Company |
| E14 | NORDA developing an optical navigation module | [LB.ua](https://lb.ua/tech/2026/11/09/779636_norda_dynamics_rozroblyaie.html), 2026-11-09 | Snippet only |
| E15 | NORDA US$1m round; "dozens" of makers use its products | [DroneXL](https://dronexl.co/2025/09/25/ukraine-drone-norda-dynamics-gps-free-flight), 2025-09-25 | Read. Round independent, use is company |
| E16 | Blue Arrow technique and ministerial announcement | [dev.ua](https://dev.ua/en/news/nemozhlyvo-zbyty-z-kursu-ukrainska-blue-arrow-stvoryla-navihatsiiu-dlia-droniv-bez-gps-1749633544), 2025-06-11 | Read. Official claim, unverified |
| E17 | Farsight Vision ground-robot module | [Militarnyi](https://militarnyi.com/uk/news/farsight-vision-navigatsijnyj-modul-nrk/), 2026-10-05 | Read, Ukrainian. Company |
| E18 | PG Robotics Salamandra module | [24 Kanal](https://24tv.ua/military/ru/ukrainskij-dron-lucky-strike-21-vozvrashhaetsja-bez-gps_n3105271), 14 July, year inferred as 2026 | Read. Company |
| E19 | Ghost Dragon compares images with stored satellite pictures | [IEEE Spectrum](https://spectrum.ieee.org/ukraine-killer-drones), 2025-06-02 | Read. Independent, quoting company |
| E20 | Integration "far from plug-and-play"; Buntar; Bavovna and Twist; reconnaissance trends; ground robots "acute" | [KSE Institute market report](https://institute.kse.ua/wp-content/uploads/2026/03/the-ukrainian_defense_technology_market_eng_march_2026.pdf), March 2026 | Relevant PDF passages read. Independent |
| E21 | Bavovna lists products without method, accuracy or price | [Bavovna](https://bavovna.ai/), undated | Home page read, partly truncated |
| E22 | US$6m consortium led by KrattWorks, with GIM Robotics; 24 months | [GPS World](https://www.gpsworld.com/krattworks-awarded-6m-for-gnss-free-navigation/), 2024-07-16 | Read. Independent |
| E23 | ESA–Rift Dynamics contract; method and value undisclosed | [DroneXL](https://dronexl.co/2026/10/29/esa-rift-dynamics-ondas-drone-10-minutes-without-gps/), 2026-10-29 | Read. Independent |
| E24 | Optical modules at several thousand to US$10,000–20,000 | [UNN](https://unn.ua/en/news/insensitive-to-electronic-warfare-but-dependent-on-databases-an-expert-assessed-whether-russia-could-strike-ukraine-using-only-optical-navigation), 2026-12-03 | Read. One expert's estimate |

### Low-cost end

| ID | Claim | Source and date | Type |
|---|---|---|---|
| L1 | MicoVIO price, limits, error. US$ figure uses about 1.165 US$ per €, derived from hryvnia rates shown on a [ua.news page](https://ua.news/en/world/u-polshchi-povidomliaiut-pro-masshtabni-zboyi-v-roboti-gps) | [Rotorama](https://www.rotorama.com/product/micoair-micovio-visual-inertial-odometry-modul), undated | Read. Retail price; performance is company |
| L2 | N200M: US$399 unchanged, 128 g, about 54% lighter, 200 m, 15 m/s, 2% | [Digitimes, press release](https://www.digitimes.com/biz/news.asp?feed=15883), March 2026 | Read. Company |
| L3 | RoboBaton Neo weight, power, dataset error, unfinished software | [Open Robotics forum](https://discourse.openrobotics.org/t/building-a-15-5g-monocular-vio-module-robobaton-neo-hardware-sync-0-6w-power-and-euroc-benchmarks/59731), 2026-11-12 | Read. Maker's claim |
| L4 | Licences | GitHub records for [NGPS](https://github.com/snktshrma/ngps_flight), [OpenVINS](https://github.com/rpng/open_vins), [VINS-Fusion](https://github.com/HKUST-Aerial-Robotics/VINS-Fusion), [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3), [LightGlue](https://github.com/cvg/LightGlue); licence files for [cuVSLAM](https://github.com/nvidia-isaac/cuVSLAM) and [SuperPoint](https://github.com/magicleap/SuperPointPretrainedNetwork) | Read. Primary |
| L5 | NGPS flight results, hardware, limits | [arXiv 2607.18936](https://arxiv.org/abs/2607.18936), 2026-07-21; accepted to IROS 2026 | Read. Authors' own tests |
| L6 | Solo ArduPilot module: 1.9 m in simulation, commercial | [ArduPilot forum](https://discuss.ardupilot.org/t/gps-denied-position-from-a-downward-camera-and-an-orthophoto-fed-to-ardupilot-as-gps2-sitl-results/146086), 2026-11-04 | Read. Author's claim |
| L7 | 74.1% within 5 m on aerial maps; 18.5% on satellite maps | [arXiv 2503.10692](https://arxiv.org/html/2503.10692v1), March 2025 | Read. Independent research |
| L8 | DJI vision range and altitude caps | [DroneXL guide](https://dronexl.co/guides/gps-denied-drone-flight/), 2026-08-25 | Read. Independent, citing DJI manuals |
| L9 | FIMI X8T V2027 claims; no price | [The Drone U](https://www.thedroneu.com/blog/fimi-x8t-v2027-vio-visual-navigation-inspection-drone/), 2026-12-07 | Read. Company claims |
| L10 | Skydio X10D vision-only return | [DroneXL guide](https://dronexl.co/guides/skydio-x10/), undated | Read. Independent |
| L11 | N200 launched "under US$399" | [AAP, press release](https://aapnews.aap.com.au/news/cision20251118AE23741), 2025-11-18 | Read. Company |
| L12 | Software share "approaches zero"; hard to charge for code; 25% margin cap | [DOU](https://dou.ua/lenta/articles/how-much-drone-cost/), 2026-02-20 | Read, Ukrainian. Quotes from Vyriy and TAF |

### Events, segments and demand

| ID | Claim | Source and date | Type |
|---|---|---|---|
| N1 | Rhoman six-hour ocean flight, under 0.5% drift | [Interesting Engineering](https://interestingengineering.com/innovation/drone-fly-hours-without-gps), 2026-11-17 | Read. Team's claim |
| N2 | Datakart project, start date, solar and linear inspection | [ESA NAVISP](https://navisp.esa.int/project/details/444/show), updated 2026-08-31 | Read. Official |
| N3 | Defence agency trial: good over land, weaker over sea | [ASDNews](https://asdnews.com/news/defense/2026/10/16/eda-project-shows-unmanned-aircraft-can-navigate-without-satellite-signals-over-land), 2026-10-16 | Snippet only (refused access) |
| N4 | Cognex agreed to buy RealSense | [HackerNoon](https://hackernoon.com/how-drones-navigate-without-gps-a-builders-guide-to-visual-slam-in-2026), 2026-10-14 | Read. Secondary; deal not checked at source |
| S1 | Drone crashes, Klaipėda port ban, jamming up sevenfold | [LRT](https://www.lrt.lt/en/news-in-english/19/2586184/drone-chaos-on-lithuania-s-coast-gps-jamming-near-kaliningrad-increased-sevenfold), 2025-06-10 | Read. Independent, 18 months old |
| S2 | Indoor leaders use laser scanning | [Mining Technology](https://www.mining-technology.com/featured-company/2025-flyability-elios-3-mapping-innovation-infra-safety/), 2025; [The Robot Report](https://www.therobotreport.com/exyn-technologies-autonomous-navigation/), undated | Snippet only |
| S3 | Vessel camera tracking failed when coast left view | [Chalmers](https://research.chalmers.se/publication/555136/file/555136_Fulltext.pdf), 2026 | Snippet only |
| H1 | Call for a GPS-free positioning module; eligibility; named weaknesses | [Ukraine science ministry](https://mon.gov.ua/news/konkurs-rozrobok-na-zamovlennia-biznesu-avtonomna-navihatsiia-bpla-v-umovakh-prydushennia-gnss), 2026-11-03 | Snippet only, Ukrainian (refused access) |
| H2 | UNITE–Brave NATO budget and joint-application rule | [Kyiv Post](https://www.kyivpost.com/uk/post/72593), 2026-03-25 | Read, Ukrainian. Independent |
| H3 | Brave1 grant sizes, navigation priority, foreign startups | [dev.ua](https://dev.ua/news/maizhe-1-mlrd-hrn-u-vyrobnytstvo-vybukhivky-i-novi-hrantovi-priorytety-na-iaki-rozrobky-brave1-hotovyi-vytrachaty-koshty-1782929541), 2026-07-02 | Read, Ukrainian. Independent |
| T1 | Calls for repeatable independent testing | [Small Wars Journal](https://smallwarsjournal.com/2026/12/18/when-gps-becomes-unreliable-testing-autonomous-drone-resilience-and-mission-readiness-in-contested-environments/), 2026-12-18 | Read. Opinion article |
| T2 | Integrity monitoring as a drone user need; default autopilot limits; 86% met interference | [EUSPA user needs report](https://www.euspa.europa.eu/sites/default/files/documents/Report%20on%20Aviation%20and%20Drones%20-%20User%20Needs%20and%20Requirements.pdf), 2025-05-23 (PDF file date) | Relevant PDF passages read. Official; sample size not checked |
