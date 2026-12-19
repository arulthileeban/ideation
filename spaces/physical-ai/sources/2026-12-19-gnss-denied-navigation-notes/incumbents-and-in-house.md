# Incumbents, platforms, inertial/receiver makers and drone makers' in-house teams in GNSS-denied navigation (state as of 2026-12-19)

Label key: **[CC]** company claim, including trade press repeating a vendor statement. **[IR]** independent reporting or primary documentation (contracts, filings, open-source docs). **[EST]** my own estimate or inference. Dates are source publication dates. "Undated" means the page shows no date; it was accessed on 2026-12-19. Almost every performance figure below is vendor-reported. I found no independent comparative test results for any GNSS-free navigation product.

## 1. What does each player offer (technique, product form, platforms, launch date, customers or combat use, pricing)?

### Takeaway
Every category of incumbent already has a GNSS-free offer:
- **Data and software platforms:** Palantir VNav, Vantor Raptor.
- **Autonomy platforms:** Auterion Skynode S, Shield AI Hivemind.
- **Drone makers' own stacks:** Skydio, Helsing, Quantum Systems, AeroVironment.
- **Avionics and inertial incumbents:** Honeywell (VAN, HANA), Safran DRAGN, Inertial Labs VINS, UAV Navigation VNS01.
- **Receiver makers:** anti-jam and anti-spoof products from NovAtel, Septentrio, u-blox and Thales.

The dominant technique is camera plus IMU (visual-inertial odometry, VIO), with absolute position fixes from matching the camera view to satellite imagery or 3D terrain. Public pricing exists only at the very low end: UNIBIRD's N200M module costs US$399.

### Cited Findings

#### Software and data platforms

**Palantir: VNav**
- [CC] VNav fuses visual-inertial odometry with reference matching against satellite imagery in multiple visual bands. It runs onboard and fully offline, per the 2024 Red Cat–Palantir partnership announcement. — [Red Cat/Palantir press release via Nasdaq](https://www.nasdaq.com/press-release/red-cat-partners-palantir-equip-black-widowtm-autonomous-visual-navigation-and-warp) (2024; exact date not verified)
- [CC] October 2025 flight test on Red Cat's Black Widow, a drone in the US Army's Short Range Reconnaissance programme, under simulated GPS denial:
  - flew as low as 150 ft and up to 16 mph, including low light;
  - mean position error of about 7 m over a 2.7 km route;
  - no additional hardware.
  - Sources: [defence-industry.eu](https://defence-industry.eu/red-cat-tests-palantirs-visual-navigation-software-on-black-widow-drone-in-gps-denied-environments/) (Oct 2025); [GPS World](https://www.gpsworld.com/red-cat-proves-drone-software-for-gps-denied-navigation/) (Oct 2025); [Unmanned Systems Technology](https://www.unmannedsystemstechnology.com/2025/10/red-cat-achieves-successful-visual-navigation-software-integration-on-multirotor-drone/) (Oct 2025)
- [CC] Stated next steps: a formal Army demonstration, then productised VNav for all fielded Black Widow systems. — [defence-industry.eu](https://defence-industry.eu/red-cat-tests-palantirs-visual-navigation-software-on-black-widow-drone-in-gps-denied-environments/) (Oct 2025)
- [IR] I found no 2026 VNav-specific contract. Palantir's Army enterprise agreement (up to US$10bn, 2025) is not VNav-specific. — [army.mil](https://www.army.mil/article/287506/) (2025)

**Vantor (formerly Maxar Intelligence): Raptor**
- [CC] Launched 25 March 2025 under the Maxar name, as a software suite that lets autonomous drones navigate and extract ground coordinates without GPS. — [BusinessWire](https://www.businesswire.com/news/home/20250325579897/en/Maxar-Launches-Raptor-a-First-of-its-Kind-Software-that-Unlocks-Next-Gen-GPS-Resilience-for-Autonomous-Systems) (2025-03-25)
- [CC] How it works and what it needs:
  - matches the drone's own forward- and side-looking camera imagery (EO, IR, black-and-white, colour) against Vantor 3D terrain (Vivid Terrain);
  - described as a "lightweight software package designed to be inherently platform-agnostic" with "No extra hardware required";
  - claimed accuracy of 1 m;
  - targets everything "from consumer quadcopters" to the MQ-9;
  - draws on 100m+ sq km of 3D terrain, growing by about 2m sq km a month;
  - names no customers.
  - Source: [Vantor blog](https://vantor.com/blog/five-facts-about-vantors-raptor-software-suite/) (2025-06-04)
- [IR, quoting Vantor] Defense One, November 2026:
  - Raptor takes the camera feed plus an initial position and altitude estimate kept by the drone's own navigation system.
  - It has been flight-tested in live GPS-jammed environments, including a 40-minute long-range operation.
  - Poor cameras or weak processors may limit it.
  - Over the next year Vantor plans integration with the Pentagon's Drone Dominance programme, swarms, counter-drone and CCAs, and is exploring ground vehicles and soldier-worn cameras.
  - The article gives no customers, pricing or accuracy figures.
  - Source: [Defense One](https://www.defenseone.com/business/2026/11/defense-business-brief-vantors-raptor-hadrians-foundry-and-more/417327/) (2026-11-19)
- [CC] Integrated with Sightline Intelligence's onboard target-recognition software. Target location reached CE90 under 3 m in tested configurations (9 of 10 within 3 m), with both packages sharing one edge processor and the camera. — [ExecutiveBiz](https://www.executivebiz.com/articles/vantor-sightline-gps-resilient-drone-targeting-navigation) (2026-10-16)
- [CC] Separate flight-test report of continuous navigation by georegistering imagery against Vivid Terrain. — [Unmanned Systems Technology](https://www.unmannedsystemstechnology.com/2026/10/autonomous-systems-achieve-high-precision-navigation-targeting-in-gps-denied-flight-tests/) (Oct 2026)
- [Note] Breaking Defense's April 2026 Raptor pieces are sponsored content. — [Breaking Defense sponsored](https://breakingdefense.com/2026/04/3d-vision-is-redefining-how-drones-navigate-without-gps/) (2026-04)

#### Autonomy platforms

**Auterion: Skynode S, Skynode X and Vision Kit S**
- [IR, quoting Auterion] Skynode S is a strike-drone autonomy kit that navigates long distances under jamming by matching the terrain view against high-resolution satellite maps. — [Breaking Defense](https://breakingdefense.com/2024/06/skynode-s-auterion-autonomy-kit-lets-attack-drones-fly-through-jamming/) (2024-06); [Defence UA](https://en.defence-ua.com/weapon_and_tech/ukraine_receives_skynode_s_universal_machine_vision_for_drones_from_american_company_auterion-11011.html) (undated, about 2024)
- [CC] Skynode X shipped with a vision SDK for GPS-denied navigation. The optional Vision Kit S camera serves as primary navigation when GPS is denied, using VIO. — [DroneDJ](https://dronedj.com/2023/10/10/auterion-skynode-x-drone-autonomy/) (2023-10-10); [Auterion Vision Kit S](https://auterion.com/introducing-the-auterion-vision-kit-s/) (undated); [Auterion engineering post](https://auterion.com/enabling_uav_navigation_in_environments_with_limited_or_no_gps_signal/) (undated)
- [IR, low weight] Auterion's app ecosystem includes an OKSI app for GPS-denied navigation, so a third-party navigation vendor sells through Auterion. — [Wikipedia: Auterion](https://en.wikipedia.org/wiki/Auterion) (accessed 2026-12-19)
- [IR] Pentagon contract of about US$50m for 33,000 AI Skynode strike kits for Ukraine, to be delivered by end of 2025. — [RBC-Ukraine](https://newsukraine.rbc.ua/news/unprecedented-boost-ukraine-to-receive-tens-1753631077.html) (2025-07); [Yahoo/FT](https://www.yahoo.com/news/articles/ukraine-receive-33-000-ai-183000107.html) (2025)
- [CC] Deliveries began of 50,000 Skyfall Shrike FPV strike drones, each fitted with Skynode S. These give terminal guidance against moving targets in signal-denied environments. — [Auterion](https://auterion.com/auterion-and-skyfall-to-ship-50000-shrike-strike-drones-to-ukraines-front-lines/) (2026-07); [Breaking Defense](https://breakingdefense.com/2026/07/auterion-ukrainian-drone-maker-skyfall-to-supply-50000-fpvs/) (2026-07); [The Defense Post](https://thedefensepost.com/2026/07/16/ukraine-50000-strike-drones/) (2026-07-16)
- [CC] The Auterion–Airlogix joint venture received a first German contract for thousands of autonomous strike systems for Ukraine. — [Auterion](https://auterion.com/auterion-airlogix-joint-venture-receives-first-contract-from-germany/) (2026-02)
- [EST] The kit contract implies about US$1,500 per kit (US$50m ÷ 33,000). The contract may cover more than the kits. Product form is a hardware compute module plus software, not a pure licence.

**Shield AI: Hivemind**
- [CC] Hivemind is marketed as running missions in GPS- and comms-jammed environments. Shield AI reports that V-BATs flew in Ukraine "always in GPS and GNSS denied environments", flying more than 35 missions and finding more than 200 Russian targets in 2025. I took the figures from a search summary of Shield AI's site and did not read them on the page. — [Shield AI Hivemind](https://shield.ai/hivemind/) (undated)
- [IR, quoting an executive] Shield AI's president said up to 99% of today's autonomous military systems fail in GPS-denied environments. — [Military Embedded Systems](https://militaryembedded.com/unmanned/sensors/shield-ai-president-up-to-99-of-todays-autonomous-military-systems-fail-in-gps-denied-environments) (undated)
- [Secondary, low confidence] Hivemind is reported as licensed to Airbus, Kratos and L3Harris. The source is an AI-generated analysis page. — [Sacra](https://sacra.com/chat/h/ee586bdf-67de-4ee4-b901-c445269fef81/) (undated)
- [CC] Recent Hivemind news:
  - maritime teaming demonstration with Thunder Tiger (Taiwan), 2026-07-29;
  - a partnership with UAV Navigation–Grupo Oesía to extend Hivemind across European unmanned systems (date not verified);
  - "Hivemind on Green Wolf" (electronic warfare integration), 2026-12-15.
  - Source: [Shield AI newsroom](https://www.shield.ai/newsroom) (accessed 2026-12-19)

#### Drone makers with in-house navigation

**Anduril**
- [IR] I found no public GNSS-free navigation product, navigation acquisition or navigation supplier announcement.
- [CC, job ads] GNC roles in the Tactical Recon & Strike team (Ghost, Anvil, Bolt, Altius) ask for vision-based navigation, map matching, TERCOM, celestial navigation and collaborative navigation. — [Anduril GNC Engineer, Greenhouse](https://job-boards.greenhouse.io/andurilindustries/jobs/5159698007) (undated, live Dec 2026)
- [CC] Advanced Navigation shows the Anduril logo under "Trusted by", which suggests Anduril buys inertial hardware. — [Advanced Navigation](https://www.advancednavigation.com/electronic-protection/) (undated)

**Skydio**
- [CC] The X10D uses VIO "at high altitudes up to several kilometers" and can navigate by map coordinates without GNSS. — [Skydio X10D](https://skydio.com/X10D) (undated)
- [IR] Ukrainian units fly the X10D, per a company representative at World Defense Show 2026. The same report gives a GPS-free altitude ceiling of 300 m, which conflicts with Skydio's "several kilometers". — [Militarnyi](https://militarnyi.com/uk/news/vijskovi-vykorystovuyut-amerykanski-x10d/) (2026-02)
- [IR] "Anchor Points" let the drone return home on vision alone. — [DroneXL](https://dronexl.co/guides/skydio-x10/) (undated)
- [IR] L3Harris–Skydio tactical radio integration. The article says the X10 combines camera imagery and motion sensors to estimate position without satellite navigation. — [The Defense Post](https://thedefensepost.com/2026/10/21/l3harris-skydio-tactical-radios/amp/) (2026-10-21)

**Helsing (HX-2)**
- [IR, quoting Helsing] A downward camera compares hundreds of terrain features with a digital map stored onboard. — [Calibre Defence](https://www.calibredefence.co.uk/?p=3961) (undated)
- [IR, quoting Helsing] Three weeks of testing gave a "100% strike rate" under jamming that caused full GNSS denial. Ukrainian demand for HX-2 is growing amid Starlink concerns. — [Janes](https://www.janes.com/defence-intelligence-insights/defence-news/air/growing-ukrainian-demand-for-helsings-hx-2-lt-amid-starlink-concerns) (date not shown)
- [IR, quoting Helsing] 39 of 41 attacks succeeded across four trials in Europe and the US. The Drone Shield 2026 trial in Czechia ran without GNSS. — [ES&T](https://esut.de/2026/10/meldungen/75748/helsing-95-prozent-erfolg-hx-2/) (2026-10)
- [CC, job ad] Navigation roles ask for vision-based, terrain-relative and magnetic navigation and signals of opportunity. — [Wellfound](https://wellfound.com/jobs/4339017-senior-navigation-engineer) (undated)

**Quantum Systems**
- [CC] "Receptor AI" upgrade for Vector: infrared-supported visual navigation for night and bad weather, on an Nvidia Jetson Orin. First deployed in Ukraine with no added weight. — [Soldier Systems](https://soldiersystems.net/2024/07/15/quantum-systems-deploys-receptor-ai-in-ukraine-for-the-first-time/) (2024-07-15); [Dronelife](https://dronelife.com/2024/07/17/quantum-systems-enhances-reconnaissance-drone-capabilities-in-ukraine-with-ai-upgrade/) (2024-07-17)
- [CC] The 2025 brochure lists "absolute and relative referencing for uninterrupted operation without GNSS" on Vector and Trinity. — [DSEI brochure PDF](https://www.targikielce.pl/storage/file/core_files/2025/8/22/cef67816704b58ef7015c05f236694a8/DSEI-Brochures-compressed.pdf) (2025-08)
- [IR] Acquired Spleenlab, whose VISIONAIRY suite covers perception and GPS-denied navigation. The deal tripled Quantum's software and AI team, and the technology was already flying on Quantum platforms. — [Dronelife](https://dronelife.com/2025/10/21/quantum-systems-acquires-german-ai-company-spleenlab/) (2025-10-21); [Munich Startup](https://www.munich-startup.de/en/news/quantum-systems-acquires-ai-startup-spleenlab) (2025-10)

**AeroVironment (Puma)**
- [CC] The Visual Navigation System (VNS) is integrated on Puma LE and across the Puma family:
  - downward cameras plus VIO;
  - a two-piece retrofit kit that fits standard Puma cases;
  - automatic switching between GNSS and GNSS-denied modes;
  - no supplier named.
  - Source: [Military & Aerospace Electronics](https://militaryaerospace.com/sensors/product/55354499/computer-vision-navigation-for-uncrewed-aircraft-without-access-to-gnss-integrated-by-aerovironment) (2026-02-03)

#### Avionics and inertial incumbents

**Honeywell**
- [CC] Vision-Aided Navigation (VAN) correlates real-time imagery against onboard reference maps. It pairs with Honeywell's HCINS or other inertial units and is described as "available today". — [Honeywell VAN](https://aerospace.honeywell.com/us/en/products-and-services/products/navigation-and-sensors/navigation-systems/vision-aided-navigation) (undated)
- [CC] Honeywell Alternative Navigation Architecture (HANA), launched October 2025, is a software platform. Its first release is vision-aided navigation; magnetic-anomaly and LEO-satellite navigation are planned for 2026. — [Honeywell newsroom](https://www.honeywellaerospace.com/us/en/company/newsroom/2025/10/honeywell-launches-new-alternative-navigation-software-to-counte) (2025-10); [GPS World](https://www.gpsworld.com/honeywell-launches-alternative-navigation-software-to-counter-threats/) (2025-10)
- [CC] Kestrel is an embedded GNSS/INS:
  - HG3900 MEMS IMU plus M-code and multi-GNSS receivers;
  - "40 percent smaller and lighter" and up to 50% lower cost;
  - for Group 2/3 CCAs and loitering munitions;
  - available in non-ITAR configurations;
  - no vision mentioned and no price given.
  - Source: [Honeywell](https://www.honeywellaerospace.com/us/en/company/newsroom/2026/06/compact-navigation-system-for-uncrewed-aerial-systems-launch) (2026-06-16)
- [IR, quoting Honeywell] At JamFest 2026 Honeywell showed:
  - a Radar Velocity System;
  - matching infrared camera views to known daytime images;
  - LEO navigation under consideration for small drones;
  - the line "There's no one silver bullet".
  - Source: [AIN](https://www.ainonline.com/aviation-news/futureflight/2026-06-22/honeywell-advances-alternative-navigation-methods) (2026-06-22)
- [CC] At the Army APEX demonstration, Honeywell flew vision-aided, magnetic-anomaly and LEO navigation. — [Honeywell blog](https://aerospace.honeywell.com/us/en/about-us/blogs/resilient-navigation-army-apex-demonstration) (undated)

**Safran**
- [CC] DRAGN, launched at Eurosatory on 23 June 2026, is modular resilient PNT. It combines resilient GNSS with day and IR cameras, visual odometry and AI map matching for absolute fixes, and targets UAVs. — [Safran Navigation & Timing](https://safran-navigation-timing.com/dragn-resilient-pnt-next-generation-platforms/) (2026-06); [DRAGN datasheet](https://safran-navigation-timing.com/wp-content/uploads/2026/06/SAFRAN-DRAGN-Datasheet-2026.pdf) (2026-06)
- [CC] The SkyNaute INS claims integrity "even in 'GNSS denied' environments". Geonyx production rose sevenfold between 2022 and 2026. — [Safran airborne INS brochure 2026](https://safran-navigation-timing.com/wp-content/uploads/2026/06/SAFRAN-AERO-INS-Brochure-2026.pdf) (2026-06)

**Collins Aerospace (RTX)**
- [CC] Collins is the production contractor for the Army's MAPS Gen II, which reached full-rate production in 2025. It showed its smallest ground APNT card at the All-Domain Persistent Experiment. — [RTX](https://www.rtx.com/news/news-center/2025/12/22/rtxs-collins-aerospace-demonstrates-latest-development-in-anti-jam-technology) (2025-12-22)
- [IR] I found no Collins vision-based drone navigation product. Its focus is anti-jam GPS and assured PNT for vehicles and aircraft.

**Thales**
- [IR] The TopStar Smart Receiver puts GNSS reception, CRPA anti-jam and timing in one enclosure "small enough for drones and munitions". It is GNSS-hardened, not GNSS-free. — [AeroTime](https://www.aerotime.aero/articles/thales-topstar-smart-receiver-resilient-pnt) (2026-04)
- [IR] TOPASE (ESA NAVISP EL1-073), presented by Thales Alenia Space France on 2026-05-13, is a positioning-integrity concept for drones with GNSS, GNSS/INS and vision-aided configurations. It is a research project, not a product. — [ESA NAVISP](https://navisp.esa.int/news/article/final-presentation-navisp-el1-073-trusted-pnt-for-unmanned-aerial-systems) (2026-05)

**BAE Systems**
- [CC] BAE partnered with Vantor (May 2026) to integrate part of Raptor into BAE's Geospatial eXploitation Products (GXP) against spoofing and jamming. — [ExecutiveBiz](https://www.executivebiz.com/articles/vantor-sightline-gps-resilient-drone-targeting-navigation) (2026-10-16)
- [IR] BAE, Collins and Safran can supply M-code receivers. — [European Security & Defence](https://euro-sd.com/2025/09/articles/exclusive/46914/time-as-a-weapon-resilient-pnt-in-the-age-of-navwar/) (2025-09)
- [IR] I found no BAE visual-navigation product for drones.

**UAV Navigation–Grupo Oesía (Spain)**
- [CC] VNS01 visual navigation added terrain-referenced navigation and satellite map matching. Error stays at about 30 m in favourable conditions regardless of distance flown. — [GPS World](https://www.gpsworld.com/uav-navigation-enhances-vns01-for-precision-drone-navigation-in-gnss-denied-environments/) (2026-09); [Military & Aerospace Electronics](https://www.militaryaerospace.com/directory/platform-systems-subsystems/navigation-equipment/press-release/55402355/uav-navigation-grupo-oesia-uav-navigation-grupo-oesia-enhances-its-vns01-visual-navigation-system-with-terrain-referenced-navigation-trn-and-satellite-map-matching-for-precision-gnss-denied-operations) (2026-09-02)

#### Inertial and receiver makers

**Hexagon / NovAtel**
- [IR] GAJT-AE3 is an airborne CRPA anti-jam antenna:
  - 180×140×25 mm and under 1 kg;
  - up to seven nulls per band, plus jammer power and direction finding;
  - spoof detection when paired with OEM7 receivers running GRIT firmware.
  - Source: [Inside GNSS](https://insidegnss.com/novatel-expands-anti-jam-coverage-with-gajt-ae3/) (2026)
- [IR] The smaller GAJT-310 targets UAVs and autonomous vehicles; ppm distributes it in Germany. — [ES&T](https://esut.de/2025/07/meldungen/61914/schutz-fuer-drohnen-und-autonome-fahrzeuge-durch-neue-anti-jam-antenne-novatel-gajt-310/) (2025-07)

**Septentrio (part of Hexagon since March 2025)**
- [CC] The mosaic-G5 P8 receiver offers the "highest level" of anti-jam and anti-spoof protection, with interference detection and spoofing awareness. — [GeoConnexion](https://www.geoconnexion.com/news/septentrio-unveils-mosaic-g5-p8-ultra-resilient-gnss-module) (2026-06)
- [IR] PX4 v1.17 surfaces Septentrio's resilience reporting (jamming, spoofing and authentication state) (PR #25012). — [PX4 v1.17 release notes](https://docs.px4.io/main/en/releases/1.17.html) (2026; release date not shown)

**u-blox**
- [CC] The ZED-X20P, ZED-F20P and ZED-F9P RTK modules are marketed for drones with built-in anti-jam, anti-spoof and Galileo OSNMA signal authentication. — [u-blox drone navigation](https://www.u-blox.com/en/drone-navigation) (undated)
- [IR] Mouser began shipping the ZED-F20P on 21 April 2026. — [Electronic Design](https://www.electronicdesign.com/directory/boards-systems/modules/press-release/55394154/mouser-electronics-mouser-now-shipping-new-u-blox-zed-f20p-multi-band-high-precision-gnss-module-for-autonomous-robotics-applications) (2026-04)
- [CC] The ZED-X20P-01B variant improves jamming and spoofing detection and mitigation, with samples from June 2026. A new ZED-R20P assured-PNT (APNT) module was billed for Jammertest 2026 (14–18 September). — [everything RF](https://www.everythingrf.com/news/details/21912-u-blox-introduces-global-high-precision-gnss-module-with-decimeter-level-accuracy-ppp-support) (2026); [u-blox Jammertest 2026](https://www.u-blox.com/en/jammertest-2026) (2026)

**Advanced Navigation**
- [CC] The "Inertial Navigation with Anti-Jamming and Anti-Spoofing" range:
  - Certus Evo (MEMS GNSS/INS);
  - Boreas D50 (fibre-optic gyro GNSS/INS, "resisting GPS jamming and spoofing");
  - Boreas D70/D90.
  - The page mentions no visual aiding. Customer logos include BAE, Hanwha Defence Australia, Anduril, Rheinmetall, Lockheed Martin and Leonardo.
  - Source: [Advanced Navigation](https://www.advancednavigation.com/electronic-protection/) (undated)

**Inertial Labs (part of VIAVI)**
- [CC] The Visual Inertial Navigation System (VINS) combines an INS with visual odometry from a ground-facing camera. — [AIN](https://backend.ainonline.com/aviation-news/aerospace/2025-06-16/inertial-labs-unveils-vins-gps-denied-flight) (2025-06-16); [GPS World](https://www.gpsworld.com/inertial-labs-unveils-visual-aided-inertial-navigation-system-for-gps-denied-environments/) (2025)
- [CC] VINS was flight-tested with Maxar's Raptor SDK. A March 2026 case study pairs it with Vantor and reports bounded error during GNSS-denied segments. — [Inertial Labs](https://inertiallabs.com/vins-advancing-autonomous-navigation-beyond-traditional-ins/) (2026-03)

**VectorNav and SBG Systems**
- [IR] I found no 2025–2026 announcement of visual-aided or GNSS-free products from either. Both appear only as INS suppliers: VectorNav for unmanned systems, SBG for MEMS, ITAR-free INS. SBG showed its Stellar-40 INS at ExpoUAV in September 2026. — [Defense Advancement](https://www.defenseadvancement.com/suppliers/gnss-gps-denied-navigation-positioning/) (undated); [ExpoUAV](https://www.expouav.com/stellar-40/) (2026)

#### Low-cost bolt-on modules (commoditisation signal)
- [CC] UNIBIRD N200M (Dubai):
  - VIO/SLAM fusing vision, IMU and laser ranging, with no preloaded maps;
  - **US$399**, 128 g;
  - MAVLink plug-and-play with PX4 and ArduPilot ("APM");
  - works up to 200 m altitude, claiming error "within 2%" of distance travelled;
  - an earlier N200 is in mass production;
  - available for "large-scale commercial orders".
  - Source: [Cision/AAP](https://www.aap.com.au/aapreleases/cision20260317ae09583) (2026-03-17)

### Inferences
- [EST] The coverage matrix below is my synthesis from the findings above. "Mil" means defence-first.

| Player | Technique | Form | Absolute fix? | Disclosed combat or programme use |
|---|---|---|---|---|
| Palantir VNav | VIO + satellite image matching | Software on host | Yes | Army SRR (Black Widow) demonstration |
| Vantor Raptor | Image to 3D terrain registration | Software + proprietary 3D data | Yes | None named |
| Auterion Skynode S | Terrain/satellite map matching + vision terminal guidance | Compute module + software | Yes | Ukraine, at scale |
| Shield AI Hivemind | VO + IMU (secondary sources) | Licence, plus own V-BAT | Unclear | Ukraine (V-BAT) |
| Skydio X10/X10D | VIO + map coordinates | Bundled in drone | Partial | Ukraine, US Army |
| Helsing HX-2 | Terrain-feature map matching | Bundled in drone | Yes | Ukraine |
| Quantum Systems | IR visual navigation + Spleenlab | Bundled in drone | Yes ("absolute referencing") | Ukraine |
| AeroVironment Puma VNS | VIO | Retrofit kit | No (relative only) | None named |
| Honeywell VAN/HANA/Kestrel | Image correlation; MagNav, LEO, radar velocity planned | Software + INS boxes | Yes | Army demonstrations |
| Safran DRAGN | VO + AI map matching + resilient GNSS | Modular box | Yes | None named |
| UAV Navigation VNS01 | VO + TRN + satellite map matching | Module | Yes | None named |
| Inertial Labs VINS | INS + VO; Vantor for absolute fix | Box | Via Vantor | None named |
| UNIBIRD N200M | VIO/SLAM, no maps | US$399 module | No | None named |

- [EST] Absolute-fix map matching, the hard part that bounds drift, is already offered by at least eight incumbents or platforms. Relative VIO is effectively free: it ships in Skydio drones, AeroVironment kits, Inertial Labs boxes and a US$399 module.
- [EST] Vantor's moat is its data (100m+ sq km of 3D terrain), not the algorithm. A software-only startup without proprietary reference data would compete on algorithms against companies that bundle data, hardware or the airframe.
- [EST] Defence buyers in Ukraine mainly get GNSS-free navigation through Auterion kits or the drone maker's own stack, not through standalone navigation software.

### Gaps
- I found no pricing for Palantir VNav, Vantor Raptor, Honeywell HANA or Kestrel, Safran DRAGN, Hivemind licences or UAV Navigation VNS01.
- One search summary said Raptor is "deployed across Taiwan's UAV industry". I could not tie this to a verifiable source, so I excluded it.
- I could not reconcile Skydio's GPS-free altitude claim (Skydio: "several kilometers"; Militarnyi: 300 m).
- I could not open the Maxar Raptor launch release (HTTP 403), so I could not verify the suite's component names or licensing terms.
- How Hivemind navigates comes only from AI-generated secondary profiles. I found no Shield AI technical description.
- Anduril's actual fielded GNSS-free capability is not public; job adverts show intent only.
- OKSI (OMNInav, which claims PX4 and ArduPilot integration) appeared only in search snippets without a citable URL. I did not verify its claims.
- I found no independent accuracy data for any product.

## 2. Which drone makers build navigation in-house, which buy it, and from whom?

### Takeaway
Funded Western drone makers mostly build GNSS-free navigation in-house or buy a company that has it: Skydio, Helsing, Quantum Systems (via Spleenlab), AeroVironment, Shield AI, and Anduril by hiring. The visible buyers are smaller or lower-cost makers:
- Red Cat buys Palantir VNav.
- Skyfall and Airlogix buy Auterion Skynode S.
- Primes reportedly license Shield AI Hivemind.
- INS vendors pair with Vantor.

### Cited Findings
- [CC/IR] Built in-house:
  - Skydio X10D VIO — [Skydio](https://skydio.com/X10D) (undated)
  - Helsing HX-2 terrain matching, with navigation engineer hiring — [Calibre Defence](https://www.calibredefence.co.uk/?p=3961) (undated); [Wellfound](https://wellfound.com/jobs/4339017-senior-navigation-engineer) (undated)
  - AeroVironment Puma VNS, no supplier named — [Military & Aerospace Electronics](https://militaryaerospace.com/sensors/product/55354499/computer-vision-navigation-for-uncrewed-aircraft-without-access-to-gnss-integrated-by-aerovironment) (2026-02-03)
  - Anduril GNC hiring for vision, map matching, TERCOM and celestial navigation — [Greenhouse](https://job-boards.greenhouse.io/andurilindustries/jobs/5159698007) (undated)
- [IR] Built in-house by acquisition: Quantum Systems bought Spleenlab, whose GPS-denied navigation was already on Quantum platforms. — [Dronelife](https://dronelife.com/2025/10/21/quantum-systems-acquires-german-ai-company-spleenlab/) (2025-10-21)
- [CC] Bought:
  - Red Cat Black Widow uses Palantir VNav — [defence-industry.eu](https://defence-industry.eu/red-cat-tests-palantirs-visual-navigation-software-on-black-widow-drone-in-gps-denied-environments/) (Oct 2025)
  - Skyfall Shrike FPVs use Auterion Skynode S — [Auterion](https://auterion.com/auterion-and-skyfall-to-ship-50000-shrike-strike-drones-to-ukraines-front-lines/) (2026-07)
  - The Auterion–Airlogix joint venture builds on Auterion's stack — [Auterion](https://auterion.com/auterion-airlogix-joint-venture-receives-first-contract-from-germany/) (2026-02)
- [Secondary, low confidence] Airbus, Kratos and L3Harris license Hivemind. — [Sacra](https://sacra.com/chat/h/ee586bdf-67de-4ee4-b901-c445269fef81/) (undated)
- [CC] Navigation-box makers pair with data or software vendors rather than airframes: Inertial Labs VINS with Vantor Raptor — [Inertial Labs](https://inertiallabs.com/vins-advancing-autonomous-navigation-beyond-traditional-ins/) (2026-03). Vantor with Sightline's onboard software — [ExecutiveBiz](https://www.executivebiz.com/articles/vantor-sightline-gps-resilient-drone-targeting-navigation) (2026-10-16).
- [CC] Anduril appears as a customer logo for Advanced Navigation's anti-jam/anti-spoof INS, which suggests it buys inertial hardware and builds the navigation logic itself. — [Advanced Navigation](https://www.advancednavigation.com/electronic-protection/) (undated)

### Inferences
- [EST] The buyer market for third-party GNSS-free navigation is the long tail: second-tier Western makers, Ukrainian and European volume makers using Auterion, Asian makers, and Group 2/3 primes integrating several suppliers. Leading drone makers treat navigation as core IP and take it in-house, sometimes by acquisition (Quantum–Spleenlab).
- [EST] A startup selling navigation software to drone makers competes with Auterion (which bundles compute and is already at Ukrainian scale), Palantir and Vantor (government relationships, data), and Honeywell and Safran (certified avionics channels). The most plausible exit for a strong navigation team is acquisition by a drone maker, as with Spleenlab.

### Gaps
- I did not research which navigation stack Ukrainian volume makers use outside Auterion (for example, domestic modules); other researchers may cover this.
- I found no evidence on whether Skydio, Helsing or Quantum source any navigation components (IMUs, map data) from third parties.
- I could not confirm the Hivemind licensee list from a primary source.

## 3. Are incumbents acquiring navigation startups? Acquisitions and partnerships, 2024–2026

### Takeaway
Consolidation is active, but mostly at the sensor, receiver and inertial layer and inside drone makers. I found no acquisition in 2024–2026 of a pure-play visual or map-matching navigation software startup by Palantir, Vantor, Honeywell, Safran, Thales, Collins or BAE. Those players partner instead. The deals I found are:
- VIAVI buying Inertial Labs (December 2024);
- Hexagon buying Septentrio (closed March 2025) and Inertial Sense (date not verified);
- Quantum Systems buying Spleenlab (October 2025);
- Shield AI agreeing to buy the radar maker Echodyne (November 2026; adjacent, not navigation).

### Cited Findings
- [IR] **VIAVI acquired Inertial Labs**, announced 2024-12-13: US$150m at close plus up to US$175m contingent over four years. Expected to add about US$50m of revenue in calendar 2025; VIAVI's second PNT acquisition after Jackson Labs (2022). — [SEC 8-K](https://www.sec.gov/Archives/edgar/data/912093/000091209324000097/viaviprvelocity12132024prn.htm) (2024-12-13); [optics.org](https://optics.org/news/viavi-expands-market-reach-with-150-million-plus-acquisition-of-inertial-labs) (2024-12); [Inside GNSS](https://insidegnss.com/viavi-deepens-pnt-portfolio-with-acquisition-of-inertial-labs/) (2024-12)
- [IR] **Hexagon completed the Septentrio acquisition** on 2025-03-19 (announced 2025-01-07). Septentrio sits in Hexagon's Autonomous Solutions division; reported 2024 turnover was about €50m. — [Hexagon](https://hexagon.com/company/newsroom/press-releases/2025/hexagon-completes-acquisition-of-septentrio-expanding-the-reach-of-mission-critical-navigation-and-autonomy-applications) (2025-03-19); [GPS World](https://www.gpsworld.com/hexagon-completes-acquisition-of-septentrio/) (2025-03)
- [CC] Inertial Sense (single-chip INS) says it is "now part of Hexagon". — [Inertial Sense](https://inertialsense.com/future-navigation-technology-ai-gps-denied-systems-and-single-chip-ins/) (undated; deal date not verified)
- [IR] **Quantum Systems acquired Spleenlab** (VISIONAIRY perception and GPS-denied navigation) for an undisclosed price. — [Dronelife](https://dronelife.com/2025/10/21/quantum-systems-acquires-german-ai-company-spleenlab/) (2025-10-21); [GIM International](https://www.gim-international.com/content/news/quantum-systems-acquires-ai-firm-spleenlab-to-bolster-autonomy-capabilities) (2025-10)
- [IR] **Shield AI agreed to acquire Echodyne** (radar, counter-UAS) on 2026-11-05:
  - US$4.8bn at close plus up to US$500m earn-out;
  - funded by a US$2.5bn raise at a US$28.8bn post-money valuation;
  - closing expected early 2027.
  - Sources: [Breaking Defense](https://breakingdefense.com/2026/11/shield-ai-acquires-radar-firm-echodyne-in-5-3b-deal/) (2026-11); [Washington Technology](https://www.washingtontechnology.com/companies/2026/11/shield-ai-acquires-radar-maker-echodyne-53-billion-deal/417086/) (2026-11)
- [CC] Shield AI also lists a completed acquisition of Aechelon Technology (simulation and visualisation). — [Shield AI blog](https://shield.ai/blog/) (date not verified)
- [CC] NorthStrive Defense Tech (PMGC Holdings, NASDAQ: ELAB) holds an exclusive option on a patented cooperative GPS-denied UAS navigation technology. It announced independent technical validation and extended the option to 2027-01-13, so this is not a closed acquisition. — [GlobeNewswire](https://www.globenewswire.com/news-release/2026/04/23/3279787/0/en/northstrive-defense-tech-acquires-patented-gps-denied-autonomous-drone-navigation-technology-option-built-for-defense-and-counter-unmanned-aircraft-systems.html) (2026-04-23); [GlobeNewswire update](https://www.globenewswire.com/news-release/2026/11/19/3406902/0/en/northstrive-defense-tech-announces-successful-completion-of-technical-validation-and-update-to-acquire-gps-denied-drone-navigation-technology.html) (2026-11-19)
- [CC] Partnerships:
  - Red Cat–Palantir VNav (2024 partnership; flight test October 2025) — [Nasdaq PR](https://www.nasdaq.com/press-release/red-cat-partners-palantir-equip-black-widowtm-autonomous-visual-navigation-and-warp)
  - Vantor–Inertial Labs (Raptor SDK test 2025; case study March 2026) — [Inertial Labs](https://inertiallabs.com/vins-advancing-autonomous-navigation-beyond-traditional-ins/)
  - Vantor–Niantic Spatial (2025-12-16) — [BusinessWire](https://www.businesswire.com/news/home/20251216330019/en/)
  - Vantor–BAE Systems GXP (May 2026) and Vantor–Sightline (October 2026) — [ExecutiveBiz](https://www.executivebiz.com/articles/vantor-sightline-gps-resilient-drone-targeting-navigation) (2026-10-16)
  - Shield AI–UAV Navigation–Grupo Oesía (date not verified) and Shield AI–Thunder Tiger (2026-07-29) — [Shield AI newsroom](https://www.shield.ai/newsroom)
  - Auterion–Skyfall (2026-07) and Auterion–Airlogix (2026-02) — [Auterion](https://auterion.com/auterion-and-skyfall-to-ship-50000-shrike-strike-drones-to-ukraines-front-lines/)

### Inferences
- [EST] The pattern is that platform and data incumbents partner for navigation, drone makers acquire it, and test-and-measurement and geospatial groups (VIAVI, Hexagon) buy the inertial and receiver layer. A navigation startup's realistic acquirers are drone makers (Quantum-style) and PNT hardware roll-ups (VIAVI, Hexagon). Defence primes (Honeywell, Safran) have so far built in-house.
- [EST] Shield AI's US$28.8bn valuation and US$4.8bn cash acquisition show that the autonomy platforms have the capital to buy any navigation startup that becomes strategically important. This caps how independent such a startup can stay.

### Gaps
- I did not verify deal dates for Hexagon–Inertial Sense or Shield AI–Aechelon.
- I did not search for Honeywell, Safran, Thales, Collins, BAE or Anduril acquisitions specifically in navigation. Broad searches surfaced none, but absence is not proof.
- Not checked: other 2024–2026 deals adjacent to navigation, such as AeroVironment–BlueHalo or Applied Intuition–EpiSci.

## 4. Do inertial and receiver makers bundle anti-spoofing, anti-jam and visual aiding in one box, and how does that squeeze a software-only entrant?

### Takeaway
Yes, and the bundling is accelerating:
- **Safran DRAGN** (June 2026) puts resilient GNSS, cameras, visual odometry and AI map matching in one modular product.
- **Inertial Labs VINS** adds camera visual odometry to an INS.
- **Honeywell** sells an INS (Kestrel, with M-code GNSS) alongside separate vision-aided navigation software (HANA).
- **Thales TopStar** combines GNSS, CRPA anti-jam and timing in one enclosure for drones.
- **u-blox, Septentrio and NovAtel** ship anti-jam, anti-spoof and authentication in the receiver or antenna.

A software-only entrant would sell into a stack where the receiver already detects spoofing and the INS box already does visual odometry.

### Cited Findings
- [CC] Safran DRAGN combines resilient GNSS with an "integrated vision upgrade" (day and IR cameras, visual odometry, AI map matching for absolute fixes). — [Safran datasheet](https://safran-navigation-timing.com/wp-content/uploads/2026/06/SAFRAN-DRAGN-Datasheet-2026.pdf) (2026-06); [Safran N&T](https://safran-navigation-timing.com/dragn-resilient-pnt-next-generation-platforms/) (2026-06)
- [CC] Honeywell:
  - Kestrel combines an IMU with M-code and multi-GNSS (EGI), at up to 50% lower cost, in non-ITAR configurations — [Honeywell](https://www.honeywellaerospace.com/us/en/company/newsroom/2026/06/compact-navigation-system-for-uncrewed-aerial-systems-launch) (2026-06-16)
  - HANA software starts with vision-aided navigation, with magnetic-anomaly and LEO aiding to follow — [Honeywell newsroom](https://www.honeywellaerospace.com/us/en/company/newsroom/2025/10/honeywell-launches-new-alternative-navigation-software-to-counte) (2025-10)
  - VAN pairs with HCINS "or other inertial platforms" — [Honeywell VAN](https://aerospace.honeywell.com/us/en/products-and-services/products/navigation-and-sensors/navigation-systems/vision-aided-navigation) (undated)
- [CC] Inertial Labs VINS combines an INS with ground-camera visual odometry, and pairs with Vantor for absolute fixes. — [Inertial Labs](https://inertiallabs.com/vins-advancing-autonomous-navigation-beyond-traditional-ins/) (2026-03)
- [IR] Thales TopStar: "folding GNSS reception, CRPA-based anti-jamming and radio-grade timing into a single enclosure small enough for drones and munitions". — [AeroTime](https://www.aerotime.aero/articles/thales-topstar-smart-receiver-resilient-pnt) (2026-04)
- [CC] Advanced Navigation Boreas and Certus INS: anti-jam and anti-spoof inside the INS, with no visual aiding listed. — [Advanced Navigation](https://www.advancednavigation.com/electronic-protection/) (undated)
- [IR] NovAtel GAJT-AE3 CRPA plus OEM7 GRIT spoof detection — [Inside GNSS](https://insidegnss.com/novatel-expands-anti-jam-coverage-with-gajt-ae3/) (2026). Septentrio mosaic-G5 P8 anti-jam and anti-spoof — [GeoConnexion](https://www.geoconnexion.com/news/septentrio-unveils-mosaic-g5-p8-ultra-resilient-gnss-module) (2026-06). u-blox modules with anti-jam, anti-spoof and OSNMA — [u-blox](https://www.u-blox.com/en/drone-navigation) (undated).
- [IR] Receiver integrity data now flows into the open-source autopilot: PX4 v1.17 exposes Septentrio jamming, spoofing and authentication state. — [PX4 v1.17 notes](https://docs.px4.io/main/en/releases/1.17.html) (2026)
- [IR, quoting Honeywell] "There's no one silver bullet with alternative navigation modalities": layered fusion is the incumbent pitch. — [AIN](https://www.ainonline.com/aviation-news/futureflight/2026-06-22/honeywell-advances-alternative-navigation-methods) (2026-06-22)

### Inferences
- [EST] Three squeezes on a software-only navigation entrant:
  1. **Bundling:** incumbents give vision aiding away inside INS or GNSS boxes that the buyer has to purchase anyway (Safran, Inertial Labs, Honeywell). The algorithm becomes a feature, not a product.
  2. **Data:** absolute fixes need reference maps. Vantor owns global 3D terrain, and Palantir uses satellite imagery. A startup must license imagery, often from these same competitors, or rely on open orthophotos.
  3. **Low-end hardware price:** a US$399 VIO module (UNIBIRD) with PX4 and ArduPilot support sets a low price anchor for relative navigation.
- [EST] What bundling does *not* provide is an independent judge. Each box reports its own health, but nobody visibly cross-checks GNSS, vision, INS and magnetometer outputs from different vendors, or proves the fused answer is trustworthy. That integrity and assurance layer sits above the boxes and suits a software and security team better than building another navigation algorithm.
- [EST] Export control and sovereignty cut both ways. Honeywell now offers non-ITAR Kestrel configurations, which reduces the "ITAR-free" advantage European and Asian entrants have relied on.

### Gaps
- I found no price lists for any bundled box, so the cost advantage of bundling is inferred, not measured.
- I did not confirm whether HANA ships on Kestrel by default; Honeywell's Kestrel release does not mention vision.

## 5. Do open-source autopilots (PX4, ArduPilot) now ship usable visual, optical-flow or map-matching navigation?

### Takeaway
Partly. Both ship optical flow and the plumbing to fuse external vision or position. PX4 has an experimental GNSS dead-reckoning mode and an `AuxGlobalPosition` input that names vision, terrain, magnetic and LEO sources. Neither ships a map-matching algorithm: absolute GNSS-free navigation still needs a companion computer and third-party or community code. Basic relative navigation is commoditised; absolute map-matched navigation is not, but the integration point is now standard.

### Cited Findings
- [IR] PX4 v1.16 enables optical flow by default in the EKF2 estimator (PR #23436) and adds EKF2 terrain state and ellipsoidal-earth navigation. — [PX4 v1.16 release notes](https://docs.px4.io/main/en/releases/1.16.html) (2025)
- [IR] PX4 v1.17:
  - surfaces Septentrio jamming, spoofing and authentication state (PR #25012);
  - suppresses GNSS altitude reset in dead-reckoning mode;
  - improves EKF2 GNSS reset (PR #25297);
  - accepts external heading via `MAV_CMD_EXTERNAL_ATTITUDE_ESTIMATE`;
  - adds a baro-inertial AHRS driver (PR #24534).
  - No map-matching feature is listed.
  - Source: [PX4 v1.17 release notes](https://docs.px4.io/main/en/releases/1.17.html) (2026; release date not shown)
- [IR] PX4's "GNSS-Degraded & Denied Flight (Dead-Reckoning Mode)" is experimental in v1.17. It is enabled with `EKF2_GPS_MODE=1`, needs an alternative position or velocity source (optical flow or VIO), and requires GNSS before arming. — [PX4 docs](https://docs.px4.io/main/en/advanced_config/gnss_degraded_or_denied_flight) (current main/v1.18 docs, accessed 2026-12-19)
- [IR] The PX4 `AuxGlobalPosition` uORB message carries external global position "from pseudolites, visual navigation, or other positioning system". Its source enum includes vision, terrain, magnetic and LEO, with horizontal and vertical standard deviations. — [PX4 msg docs](https://docs.px4.io/main/en/msg_docs/AuxGlobalPosition) (accessed 2026-12-19)
- [IR] ArduPilot's supported non-GPS options are:
  - optical flow;
  - Intel RealSense T265 and Luxonis OAK-D tracking cameras;
  - ModalAI VOXL/VOXL2;
  - beacons (MarvelMind, Nooploop, Pozyx);
  - motion capture (OptiTrack, Vicon, Nokov);
  - ROS with Cartographer for developers.
  - The page does not mention map matching. It warns that low-cost IMUs "drift too quickly to allow position estimation", recommends an H7 autopilot, and notes AHRS_OPTIONS origin save and restore only from version 4.7.
  - Source: [ArduPilot non-GPS navigation](https://ardupilot.org/copter/docs/common-non-gps-navigation-landing-page.html) (current docs, accessed 2026-12-19)
- [IR, community] A forum module matches a downward colour or thermal camera to an onboard orthophoto and injects the result as a second GPS through MAVLink `GPS_INPUT`. It reported 1.9 m mean error over a 7 km jammed mission in simulation (SITL) only, not as a shipped feature. — [ArduPilot Discourse](https://discuss.ardupilot.org/t/gps-denied-position-from-a-downward-camera-and-an-orthophoto-fed-to-ardupilot-as-gps2-sitl-results/146086) (date not verified, likely 2026)
- [IR, community] A 2025 project fuses VO with coarse visual positioning (SuperPoint plus a transformer matcher) into EKF3 for high-altitude GPS-denied flight, still in development. It builds on Google Summer of Code (GSoC) 2024 "High Altitude Non-GPS Navigation" work. — [ArduPilot Discourse](https://discuss.ardupilot.org/t/transformer-optimization-based-high-altitude-gps-denied-fusion/134181) (2025); [GSoC 2024 wrap-up](https://discuss.ardupilot.org/t/gsoc-2024-wrapping-up-high-altitude-non-gps-navigation/122905?page=2) (2024)
- [IR] A PX4 community design runs visual or LiDAR localisation on a companion computer, with PX4 as the low-level controller. — [PX4 Discourse](https://discuss.px4.io/t/an-integrated-px4-based-architecture-for-gnss-denied-autonomous-uavs/49169) (date not verified)
- [CC] Commercial modules advertise MAVLink plug-and-play with PX4 and ArduPilot (UNIBIRD N200M, US$399). — [Cision/AAP](https://www.aap.com.au/aapreleases/cision20260317ae09583) (2026-03-17)

### Inferences
- [EST] Open source has standardised the interface: MAVLink `GPS_INPUT`, external vision input, PX4 `AuxGlobalPosition` with a source type and uncertainty. That is good for a software entrant, because any vendor's map matcher can plug in. It is also bad, because switching costs between navigation vendors drop and differentiation shifts to accuracy, data and trust.
- [EST] The open-source integration point accepts any position a companion computer asserts, with an uncertainty the source reports about itself. I found no documented mechanism for authenticating or cross-checking these external position sources. For an application-security team this is a concrete gap: integrity monitoring, source attestation, and spoof or tamper detection on the companion-computer-to-autopilot path.

### Gaps
- I could not see the full v1.17 release notes (truncated) or confirm the v1.17 or v1.18 release dates.
- I could not confirm whether `AuxGlobalPosition` fusion is enabled in a stable release or only on main.
- I did not check ArduPilot 4.6 or 4.7 release notes directly for new non-GPS features.

## 6. What do these players visibly NOT cover?

### Takeaway
Incumbents are almost entirely defence-first, ISR or strike, and vendor-reported. Visible gaps:
- certification evidence for civil use;
- independent, comparative testing;
- integrity across vendors and sources (who checks the navigation boxes against each other);
- security of the navigation software and map-data supply chain;
- cheap absolute (map-matched) navigation for FPV and civil small drones;
- maritime small craft, where visual matching over water is weak.

These are the areas where a software and security team is not up against a bundled incumbent.

### Cited Findings
- [IR] Air Force CCA autonomy contracts, including Shield AI's work on Anduril's YFQ-44A, "do not specify" how the platform navigates without GPS or how it performs when navigation fails. — [Belfer Center](https://www.belfercenter.org/research-analysis/navigating-without-gps-cascading-alt-pnt-architecture-american-defense) (date not shown)
- [IR] GAO found alternative PNT not prioritised in DoD, with no central programme office for alternative-PNT technologies. — [GAO](https://www.gao.gov/assets/720/714196.pdf) (older report; date not verified, likely before 2024)
- [IR] Every performance figure found is company-reported: Palantir about 7 m over 2.7 km; Vantor 1 m and CE90 under 3 m; Helsing 39 of 41; UAV Navigation about 30 m; UNIBIRD 2% of distance; Shield AI's Ukraine mission counts. — sources in section 1
- [IR] Test events exist but I found no published cross-vendor results:
  - Jammertest 2026 in Norway, 14–18 September — [u-blox](https://www.u-blox.com/en/jammertest-2026) (2026)
  - JamFest 2026 in the US — [AIN](https://www.ainonline.com/aviation-news/futureflight/2026-06-22/honeywell-advances-alternative-navigation-methods) (2026-06-22)
  - the SPRIN-D GNSS-denied challenge in Germany — [arXiv](https://arxiv.org/html/2510.01348v1) (2025-10)
- [IR] The only positioning-integrity concept for drones I found is ESA research led by Thales Alenia Space (TOPASE). — [ESA NAVISP](https://navisp.esa.int/news/article/final-presentation-navisp-el1-073-trusted-pnt-for-unmanned-aerial-systems) (2026-05)
- [CC] Civil and dual-use exposure:
  - Honeywell offers non-ITAR Kestrel configurations "for global defense and commercial operators" — [Honeywell](https://www.honeywellaerospace.com/us/en/company/newsroom/2026/06/compact-navigation-system-for-uncrewed-aerial-systems-launch) (2026-06-16)
  - Vantor cites search-and-rescue and commercial uses in general terms — [Vantor blog](https://vantor.com/blog/five-facts-about-vantors-raptor-software-suite/) (2025-06-04)
  - Vantor–Niantic targets "shared coordinate systems" across air and ground — [BusinessWire](https://www.businesswire.com/news/home/20251216330019/en/) (2025-12-16)
- [CC] Maritime: Shield AI's Hivemind maritime teaming with Thunder Tiger, 2026-07-29 — [Shield AI newsroom](https://www.shield.ai/newsroom). Advanced Navigation markets INS for USV and UUV fleets — [Advanced Navigation](https://www.advancednavigation.com/defense/unmanned-maritime-systems/) (undated). Neither describes visual GNSS-free navigation over open water.
- [CC] Low end: UNIBIRD's US$399 module is relative-only (no maps) and rated to 200 m altitude. — [Cision/AAP](https://www.aap.com.au/aapreleases/cision20260317ae09583) (2026-03-17). Auterion's FPV deployment (Shrike) is described as terminal guidance against targets, not mid-course map-matched navigation. — [Auterion](https://auterion.com/auterion-and-skyfall-to-ship-50000-shrike-strike-drones-to-ukraines-front-lines/) (2026-07)

### Inferences
- [EST] **Certification evidence:** I found no visual or map-matching product with civil airworthiness or software-assurance evidence (DO-178C/DO-254 or EASA SORA safety cases) for GNSS-free navigation. Civil BVLOS operators facing GNSS interference (the Baltics, Middle East and ports) have no certified GNSS-free option visible. This is an evidence and tooling gap, not only a product gap.
- [EST] **Independent testing and scoring:** buyers compare vendor-reported numbers measured under different conditions. A neutral benchmark (standard routes, jamming profiles, terrain types, published error and integrity metrics) is not offered by any incumbent; each has a conflict of interest. Test ranges exist but do not publish comparative scorecards.
- [EST] **Cross-vendor integrity monitoring:** incumbents sell integrated stacks and partner in pairs (Vantor+Inertial Labs, Vantor+Sightline, Palantir+Red Cat). Nobody visibly sells a vendor-neutral monitor that consumes GNSS spoof flags (Septentrio, u-blox, NovAtel), vision fixes and INS state, and outputs an integrity bound and alarm. PX4's `AuxGlobalPosition` already carries the inputs.
- [EST] **Navigation and map-data security:** no vendor publicly addresses tampered or stale reference imagery and terrain, adversarial ground patterns aimed at map matchers, signing and provenance of map tiles loaded on drones, or attestation of the companion-computer position feed. This is closest to an application-security background.
- [EST] **Low-cost absolute navigation for FPV and civil small drones:** relative VIO is cheap, but map-matched absolute fixes at FPV cost and size are visibly served only by Auterion (defence, bundled compute). Civil operators are not targeted by any incumbent product found.
- [EST] **Maritime small craft:** visual matching over open water lacks features. Incumbents offer INS and anti-jam here, not GNSS-free absolute positioning. This gap is likely hard physics, not a software opening.
- [EST] Net for a software-first entrant: the core navigation algorithm market is crowded and bundled. The least-contested adjacent layers are (1) integrity, assurance and certification-evidence tooling for GNSS-free navigation, (2) independent test, benchmark and red-team services, including spoofing and adversarial-imagery testing, and (3) security of map data and navigation inputs. These are opinions to test with buyers, not findings.

### Gaps
- I found no source that measures market share or revenue for GNSS-free navigation by vendor, so "how much is covered" is qualitative.
- I did not search civil-aviation regulators (FAA, EASA) for certification guidance on visual or terrain navigation for UAS. This is worth a dedicated check before claiming a certification gap.
- I did not search specifically for an existing navigation-integrity or red-team company (other researchers may cover startups). The gaps above are "not visibly covered by the incumbents researched", not "uncovered by anyone".
- I did not verify the Belfer report date or the GAO report date and number.
