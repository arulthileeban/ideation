# US, Israeli and Asia-Pacific GNSS-denied navigation startups (state as of 2026-12-19)

Labels: **[CC]** = company claim (incl. company claims repeated by trade press); **[IR]** = independent or third-party reporting (journalist/tracker/government statement of fact, e.g. a round closed, a contract awarded); **[EST]** = my own estimate or inference. "(snippet)" = taken from a search-engine result summary, page not fetched by me; weight it lower and re-verify before quoting. Dates are publication dates of the source unless stated. Scope: venture-backed, roughly founded 2016+, in US, Israel, Taiwan, Japan, South Korea, India, Australia. A few out-of-scope players (older, state-owned, European, or incumbents) are noted where they set the bar.

## Q1. Which entities are in scope, and are the two named starting companies the right ones?

### Takeaway
Both named entities check out: **Sightec** is the Israeli NavSight visual-navigation company (founded 2017, Ben-Gurion University roots) that announced an ~AUD 8.5m (~US$5.5m; headline "$6m") convertible round on 29 Oct 2026; **Tera AI** is the San Francisco "spatial foundation model" company whose $24m is *total* funding after a Series A announced 16 Dec 2026 (the Series A itself is reported as ~$16m at a $96m valuation). The live in-scope field is US-heavy (Vermeer, Theseus, OKSI, Skyline Nav AI, Tycho.AI, VICTUS, Tera AI, plus TERN for ground vehicles), Israel has two nav-specialists (Sightec, Asio) plus a well-funded drone-OS player (AITAN, ex-eyesAtop); Asia-Pacific has no venture-backed *software-first* GNSS-free nav specialist of comparable maturity — Australia's activity is hardware/sensor-led (Advanced Navigation, Emesent, Q-CTRL), India has several seed-stage entrants, Korea/Taiwan/Japan activity is government- or conglomerate-led.

### Cited Findings
- Sightec round: announced 29 Oct 2026; Dealroom body gives "AUD 8.5 million (about $6 million)"; new investors Powerhouse Ventures and New River Asset Management; instrument described as convertible preferred stock (deal box says "convertible note") [IR] — [Dealroom, 2026-10-29](https://dealroom.co/news/167809-israels-sightec-raises-6m-for-gps-free-drone-navigation/)
- Same round reported as US$5.5m convertible preferred [IR] — [Aiera, Oct 2026](https://aiera.blog/sightec-gps-free-drone-navigation-funding/); FundedIQ lists it as a "Series A of $6.0M", Oct 2026 (snippet) — [FundedIQ](https://fundediq.co/sightec-sightec-com-funding/)
- Tera AI: San Francisco, founded 2023; Series A led by Tamarack and King River with Felicis; total funding $24m; $96m valuation; announced 16 Dec 2026 [IR] — [Pulse 2.0, 2026-12-16](https://pulse2.com/tera-ai-raises-series-a-to-bring-camera-based-navigation-to-gps-denied-machines/)
- Tera AI Series A size reported as $16m (snippet) — [Unite.AI](https://www.unite.ai/tera-ai-raises-16m-series-a-at-96m-valuation-to-expand-navigation-ai/); some outlets headline "$24m Series A" — [Ventureburn](https://ventureburn.com/tera-ai-raises-24m-gps-denied-navigation/) (snippet). Conflict: $24m is total, not the round.
- Out-of-scope but directly comparable European entrants seen in the same searches: Zero Industries (Toulouse) €3.2m seed, Dec 2026 [IR] — [The Recursive](https://www.therecursive.com/warsaw-based-expeditions-leads-eur3-2m-investment-in-french-drone-navigation-startup-zero-industries/); SE3 (Munich) $30m Series A, 12 Nov 2026 [IR] — [Fortune, 2026-11-12](https://fortune.com/2026/11/12/exclusive-se3-a-munich-startup-building-spatial-intelligence-for-military-drones-gets-30-million-in-series-a-funding/); Lendurai (Estonia) €5.57m seed June 2025, partnered with Israel's UVision Sept 2026 [IR] — [The Defense Post, 2026-09-30](https://thedefensepost.com/2026/09/30/uvision-lendurai-ai-drones/) (snippet)

### Inferences
- [EST] The upstream sovereign-drone report's "Tera AI (US): $24m" should be read as cumulative funding; "Sightec ~US$5.5–6m" is one round denominated in AUD, which hints at an Australian investor/listing angle — not confirmed.
- [EST] Funding concentration: the best-funded pure navigation-software player in scope is Tera AI ($24m total); Vermeer has ~$10m equity + >$7m non-dilutive; Tycho.AI $10m + >$5m SBIR; everyone else ≤ ~$6m disclosed. AITAN ($54m total) and Advanced Navigation (US$110m Series C) are bigger but are not nav-software specialists.

### Gaps
- Could not confirm whether the Sightec round's AUD denomination reflects an ASX-linked investor or listing plan.
- No single authoritative list of all GNSS-denied nav vendors exists; discovery relied on trade-press searches, so small stealth companies (especially in Korea/Japan/Taiwan) may be missed.

## Q2. Sightec (Israel) — what it sells, to whom, maturity, and what it does not do

### Takeaway
Sightec is a small (11–50 staff), long-lived (2017) Israeli company selling **NavSight**, a "software-first" visual navigation add-on that uses the drone's own camera (RGB and thermal) or a light add-on module, aimed at defence/security operators and UAS makers; it claims 4,000+ "battle-proven" deployments but discloses no accuracy figures, customers, or autopilot integrations.

### Cited Findings
- Founded June 2017; grew out of image-registration research at Ben-Gurion University EE department; 11–50 employees per trackers; prior funding ~$7.3m across five rounds plus a Feb 2024 grant; 2019 $2m seed led by Sherpa InnoVentures and Playfair Capital [IR/trackers] — [Aiera, Oct 2026](https://aiera.blog/sightec-gps-free-drone-navigation-funding/); 2019 seed also at [Calcalist, Apr 2019](https://www.calcalistech.com/ctech/articles/0,7340,L-3760865,00.html)
- Leadership: CEO and co-founder Roy Shmuel (snippet) — [Startupim](https://startupim.com/company/sightec); CTO listed inconsistently: Prof. Joseph Francos (Startupim/Aiera) vs Yonatan Samet (Crunchbase/Innovation Israel) (snippet) — [Crunchbase](https://www.crunchbase.com/organization/sightec)
- Israel Innovation Authority listed Sightec as a grant winner [IR] — [Innovation Israel](https://innovationisrael.org.il/en/importWinner/513740738)
- Product: NavSight, "software-first", uses platform's built-in camera or a lightweight add-on; designed to upgrade existing drones without redesign; small tactical quadcopters, fixed-wing and VTOL; "day or night"; scalable from operator-assisted to full autonomy [CC] — [Sightec release via Starburst, 2025-12-15](https://starburst.aero/news/sightec-announces-over-3000-battle-proven-deployments-of-its-gps-free-visual-navigation-technology/)
- NavSight processes RGB and thermal camera feeds (snippet) [CC] — [Startupim](https://startupim.com/company/sightec)
- Capabilities claimed beyond positioning: landing-zone/delivery-site evaluation, ground-object detection/classification, 3D mapping, change detection; "works with common autopilots" (none named) [CC] — [Aiera, Oct 2026](https://aiera.blog/sightec-gps-free-drone-navigation-funding/)
- Deployments: "over 3,000 real-world deployments in the past year" (Dec 2025) → "more than 4,000" (Oct 2026); no countries named; Dealroom notes not independently verified [CC] — [Starburst, 2025-12-15](https://starburst.aero/news/sightec-announces-over-3000-battle-proven-deployments-of-its-gps-free-visual-navigation-technology/); [Dealroom, 2026-10-29](https://dealroom.co/news/167809-israels-sightec-raises-6m-for-gps-free-drone-navigation/)
- Partnerships: ParaZero (parachute recovery + NavSight, 2022) [IR] — [DroneLife, 2022-06-08](https://dronelife.com/2022/06/08/parazero-and-sightec-using-vision-based-navigation/); Israel Aerospace Industries named as a major customer in 2019 seed context [IR] — [Aiera](https://aiera.blog/sightec-gps-free-drone-navigation-funding/); LinkedIn posts claim integrations into Starling's Pathfinder-X VTOL drone-in-a-box and Aero Sentinel's Sentinel G2 (snippet, unverified) — [Sightec LinkedIn](https://linkedin.com/company/sightec)
- Funding round use of proceeds, valuation, customers and revenue: not disclosed [IR] — [Dealroom](https://dealroom.co/news/167809-israels-sightec-raises-6m-for-gps-free-drone-navigation/)

### Inferences
- [EST] Software share of value ~80–90% (camera reuse; add-on hardware only "when required"). Closest in-scope analogue to a pure licensing model.
- [EST] "Deployments" likely counts units/sorties fielded with Israeli/allied forces; absent named customers this is an unauditable metric.
- [EST] Small round, convertible instrument and 9-year age suggest modest traction relative to newer US entrants.

### Gaps
- No accuracy/drift, altitude, range, over-water or snow performance numbers found; no independent test (Jammertest, government trial) found.
- No PX4/ArduPilot/Auterion integration named; no Blue UAS listing; no Israeli MoD contract publicly named; pricing and ITAR/Israeli export (DECA) posture unknown.
- Whether the technique is relative (VO/VIO) or absolute (map matching) is not stated in fetched sources.

## Q3. Tera AI (US) — what it sells, to whom, maturity, and what it does not do

### Takeaway
Tera AI sells **camera-only, pure-software** navigation built on a "spatial foundation model" — **Dragonfly** (air/drone mapping+navigation), **Mayfly** (over-water navigation reading wave patterns from one camera) and **DeepSLAM** (3D mapping of unmapped areas) — positioned across air, sea and ground, with partners rather than named government contracts; strongest public claim is 0.15% drift in a Cessna over-water test.

### Cited Findings
- HQ San Francisco; founded 2023; founder/CEO Tony Zhang (ex-ML lead at Google X, geospatial/quantum navigation work on Jack Hidary's team, Caltech PhD under Pietro Perona); researcher Eric Weiss (co-author of 2015 diffusion-models paper); GTM/technical leads from Shield AI and ESA [CC/IR] — [Pulse 2.0, 2026-12-16](https://pulse2.com/tera-ai-raises-series-a-to-bring-camera-based-navigation-to-gps-denied-machines/)
- Seed $7.8m, March 2025, co-led by Felicis and Inovia, with Caltech, Wilson Hill, Naval Ravikant [IR] — [Pulse 2.0](https://pulse2.com/tera-ai-raises-series-a-to-bring-camera-based-navigation-to-gps-denied-machines/); emerged from stealth for "visual navigation for robots" [IR] — [TechCrunch, 2025-03-19](https://techcrunch.com/2025/03/19/teraai-comes-out-of-stealth-with-7-8m-to-provide-visual-navigation-for-robots) (snippet)
- Product form: software that runs on hardware customers already have; flight test used "only a camera, a GPU, and software" [CC] — [Pulse 2.0](https://pulse2.com/tera-ai-raises-series-a-to-bring-camera-based-navigation-to-gps-denied-machines/)
- Performance: Mayfly tracked GPS ground truth with 0.15% drift on a Cessna flight off the coast; company compares to ~$250,000 physics-based military nav sensors [CC] — [Pulse 2.0](https://pulse2.com/tera-ai-raises-series-a-to-bring-camera-based-navigation-to-gps-denied-machines/)
- Partners: Reliable Robotics and Firestorm (air), ARA (ground), Riverside Research (sea) [CC] — [Pulse 2.0](https://pulse2.com/tera-ai-raises-series-a-to-bring-camera-based-navigation-to-gps-denied-machines/)
- Riverside Research (non-profit defence research) partnership announced Aug 2026: integrate Tera's DeepSLAM (3D maps of unmapped environments from passive cameras) for air and surface ops in GPS-denied settings; "defence and intelligence customers" unnamed [IR] — [ExecutiveBiz, 2026-08-26](https://www.executivebiz.com/articles/riverside-research-tera-ai-gps-mapping)
- Plans: grow engineering and GTM; extend into construction, mining, oil and gas [CC] — [Pulse 2.0](https://pulse2.com/tera-ai-raises-series-a-to-bring-camera-based-navigation-to-gps-denied-machines/)

### Inferences
- [EST] ~100% software; the only in-scope player explicitly pitching *over-water* camera navigation (a known failure mode for terrain/map matching).
- [EST] Go-to-market is via integrators/primes (Riverside, Firestorm) rather than selling to warfighters directly; civil/industrial expansion stated.
- [EST] Riverside Research also partnered with Anduril in 2025 on cyber-hardening of tactical-edge capabilities (same ExecutiveBiz article) — a signal that integrators are already pairing nav and cyber-hardening.

### Gaps
- No SBIR/DIU/AFRL award found; no Blue UAS; no headcount; no pricing; no night/thermal claim; no FPV/munition integration; no autopilot (PX4/ArduPilot) integration named; ITAR posture unknown; 0.15% drift figure not independently verified and test length not given.

## Q4. Vermeer (US, New York + Kyiv) — what it sells, to whom, maturity, and what it does not do

### Takeaway
Vermeer sells a **hardware-plus-software Visual Positioning System (VPS)** — EO/IR cameras (up to 4), an Nvidia edge computer and an SSD of pre-loaded 3D terrain maps built from satellite imagery, fused with inertial — at roughly **$20,000 per aircraft**, with extra modes for celestial fixing and terminal guidance; it is Ukraine-tested, AFWERX/SBIR-funded and sells to primes and the US Army/Air Force, i.e. Group 2–3 and strike rather than cheap FPV.

### Cited Findings
- Founder/CEO Brian Streem, aerial cinematographer turned computer-vision; selected for US Air Force Techstars accelerator ~2018–19; NY and Kyiv operations [IR] — [DroneXL, 2026-05-29](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/)
- Funding: >$7m SBIR/AFWERX non-dilutive; $10m Series A Oct 2025 led by Draper Associates [IR] — [DroneXL, 2026-05-29](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/); co-investors AeroX Ventures, Boscolo Intervest, High Point Ventures, Rockaway Ventures, Air Force Techstars (snippet) — [DroneLife, 2025-10-23](https://dronelife.com/2025/10/23/vermeer-secures-10-million-series-a-to-advance-gps-free-drone-navigation-for-defense-and-dual-use-applications/); [Axios, 2025-10-22](https://axios.com/2025/10/22/vermeer-ukraine-drones-draper-vc)
- Technique: live EO/IR views matched against pre-loaded 3D terrain map database from satellite imagery; inertial between matches; passive (no RF); up to four EO/IR feeds; modes VPS, Celestial (star fixes for high-altitude/featureless), Terminal Guidance; evasive manoeuvres in development [CC] — [DroneXL](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/)
- Price: hardware adds ~$20,000 per aircraft (CEO) [CC] — [DroneXL](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/)
- Customers/partners listed by Vermeer: US Army, US Air Force, Lockheed Martin, Northrop Grumman, AeroVironment, Firestorm, Ukrainian maker Skyeton; Sentry Operations partnership (Nov 2025) for a strike-navigation package; AFU deployment; DroneXL notes supporting accounts come from customers/partners, not independent evaluators [CC] — [DroneXL](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/); [Airforce Technology](https://www.airforce-technology.com/news/vermeer-sentry-navigation-system-uncrewed/) (snippet)
- One outlet gives founding year 2018 (unverified, snippet) — [Space Daily](https://www.spacedaily.com/reports/Next_generation_visual_navigation_startup_Vermeer_secures_major_funding_milestone_999.html)

### Inferences
- [EST] Software share of value ~40–60%; it is a sensor kit, priced for Group 2–3/strike platforms, not $500 FPVs.
- [EST] Heavily military, Ukraine-as-test-range; likely ITAR/EAR-controlled given terminal-guidance mode.

### Gaps
- No published accuracy, altitude, range or night figures; no third-party test; no autopilot integration list; Blue UAS status unknown; whether Vermeer was in the Drone Dominance "Gauntlet" selections is not stated; headcount unknown.

## Q5. Theseus (US, San Francisco) — what it sells, to whom, maturity, and what it does not do

### Takeaway
Theseus (YC S24) sells **Micro VPS**: a ~150 g camera/IMU pod running its software on commodity compute (Raspberry Pi 5) that matches camera views to pre-loaded satellite imagery and **emits a simulated GPS signal into any autopilot** (integration <30 min); its best public evidence is a 564 km, 5h22m fixed-wing flight (March 2026) with **median horizontal error ~52 m**, but it is still seed-stage ($4.3m) with SOCOM prototypes and LOIs rather than a named production contract.

### Cited Findings
- Founded 2024 by Ian Laffey (CEO), Sacha Lévy (CTO; ex-Yale CS PhD student, McGill B.Eng) and Carl Schoeller; YC Summer 2024; YC page lists team size 7 [IR] — [Y Combinator profile, accessed 2026-12-19](https://www.ycombinator.com/companies/theseus); [The Defense News, 2026-04-07](https://www.thedefensenews.com/Theseus-Completes-564-km-GPS-Denied-Flight-Test-of-Micro-VPS-in-Florida/)
- Origin: GPS-independent drone built in a 24-hour SF hackathon (Feb 2024) for <$500 [IR] — [Defense One, Aug 2024](https://defenseone.com/technology/2024/08/group-20-somethings-built-gps-independent-drone-24-hoursand-caught-eye-us-special-operations-forces/399017)
- Funding: $4.3m seed, April 2025 [IR] — [TechCrunch, 2025-04-17](https://techcrunch.com/2025/04/17/defense-tech-theseus-landed-y-combinator-the-us-special-forces-and-4-3m-from-a-tweet); investors YC, First Round, Lux, Pioneer Fund; no later round found (snippet) — [VCBacked](https://www.vcbacked.co/company/theseus)
- Technique/form: cameras + IMU + pre-loaded satellite imagery; "entirely self contained, can't be jammed and has no RF signature"; outputs GPS-equivalent signal to the drone [CC] — [YC profile/launch](https://www.ycombinator.com/launches/Ln6-theseus-gps-denied-navigation-for-drones)
- March 2026 test: fixed-wing, pod under wing, 500–900 ft AGL, non-linear route mimicking Group 2–3 mission, 5h22m, ~564 km, median horizontal error 51.95 m, zero mid-flight reinitialisations; pod ~150 g; runs on commercial hardware incl. Raspberry Pi 5 [CC] — [The Defense News, 2026-04-07](https://www.thedefensenews.com/Theseus-Completes-564-km-GPS-Denied-Flight-Test-of-Micro-VPS-in-Florida/)
- Customers: prototypes to US Army Special Operations Command for testing (Aug 2024); LOIs from multiple drone makers; YC page claims "eight figures in funding requested by the DoD for FY25" [CC] — [The Defense News](https://www.thedefensenews.com/Theseus-Completes-564-km-GPS-Denied-Flight-Test-of-Micro-VPS-in-Florida/); [YC profile](https://www.ycombinator.com/companies/theseus)
- Hiring (Dec 2026): Senior GNC, Senior State Estimation, Embedded Systems, Electrical, and an "Autonomy Evaluation & Replay Platform Engineer" (SF and Boulder) [IR] — [YC profile](https://www.ycombinator.com/companies/theseus)

### Inferences
- [EST] Software share ~60–70% of value; hardware is a commodity pod. The "fake GPS" interface makes it autopilot-agnostic but means the autopilot blindly trusts an injected GNSS feed — an integrity/security surface nobody discusses.
- [EST] A 52 m median error is adequate for mid-course navigation of Group 2–3 aircraft, not for terminal guidance or precision landing.
- [EST] The "evaluation & replay platform" hire signals that test/regression tooling for nav is being built in-house — an adjacent-layer opportunity.

### Gaps
- No night/thermal, over-water or low-altitude FPV results; no Blue UAS; no named production contract; pricing unknown; no later funding found (possibly stealth).

## Q6. OKSI (US) — what it sells, to whom, maturity, and what it does not do

### Takeaway
OKSI sells **OMNInav**, part of its **OMNISCIENCE** autonomy suite: SLAM for local navigation plus "zero-shot" AI feature-matching to satellite imagery for absolute fixes, fused by an EKF; delivered either as **containerised software on the existing companion computer** or as a 300 g / ~5 W hardware package; PX4 and ArduPilot supported; also sells seekers and target geolocation (OMNIlocate) — i.e. a defence optics/seeker house with a software product, probably older than 2016.

### Cited Findings
- OMNInav: SLAM + AI feature matching trained on satellite imagery for global localisation/drift reset + sensor fusion (airspeed, inertial); visible and IR imagery; optional LWIR camera; tested with imagery up to 10 years old; handles seasonal change (vegetation, snow) and construction/conflict damage [CC] — [OKSI, 2025-01-21 page (site ©2026)](https://oksi.ai/omninav-gps-denied-navigation/)
- Form: software-only (containerised, runs on existing companion computer) or combined HW+SW; hardware 70×50×50 mm, 300 g, as low as 5 W, day/night [CC] — [OKSI](https://oksi.ai/omninav-gps-denied-navigation/)
- Integrations: PX4, ArduPilot and custom variants; rotary, fixed-wing, VTOL [CC] — [OKSI](https://oksi.ai/omninav-gps-denied-navigation/)
- Other lines: Intelligent Seekers (precision guidance), OMNIlocate (target geolocation, "CAT I/II") [CC] — [OKSI](https://oksi.ai/omninav-gps-denied-navigation/)
- Odyssey: bolt-on fully passive GPS-denied module co-developed with Nokturnal AI, May 2025 (snippet) [CC] — [Soldier Systems, 2025-05-27](https://soldiersystems.net/2025/05/27/oksi-introduces-odyssey-gps-denied-module/)
- No quantitative accuracy, customers, contracts, Blue UAS or pricing on the product page [IR, absence] — [OKSI](https://oksi.ai/omninav-gps-denied-navigation/)

### Inferences
- [EST] OKSI is likely the long-established OptoKnowledge Systems (pre-2016, not a venture-backed startup); treat as an incumbent benchmark. It is the clearest example of a "software-only container" offer in the US set.
- [EST] Munitions/seekers focus implies ITAR exposure.

### Gaps
- Founding year, HQ, headcount, funding and named customers not verified in this pass.

## Q7. Skyline Nav AI (US, Boston area) — what it sells, to whom, maturity, and what it does not do

### Takeaway
Skyline Nav AI (founded 2020, ARL-licensed technology) sells **Pathfinder**, an embedded vision-navigation **software library** licensed onto customers' existing compute, plus plug-and-play modules (Pathfinder Air/Edge) priced "as low as $1,000" with claimed capacity of 10,000 units/month; claims ~5 m (95%) accuracy and a DARPA maritime jamming evaluation using one mast camera; customers listed include USAF, Army, NASA, BAE and Kearfott; no disclosed VC round found.

### Cited Findings
- Boston-area, founded 2020; CEO Kanwar Singh (captain, Massachusetts Army National Guard); software licensed to install on own platforms, or plug-and-play hardware module; drones, aircraft, ground platforms; 10,000 Pathfinder units/month capacity in Massachusetts; per-unit "as low as $1,000"; prefers US-made NDAA-compliant parts; customers/partners named: USAF, NASA, US Army, BAE Systems, Kearfott, MassChallenge, MIT, Cornell [CC] — [DroneLife, 2026-09-25](https://dronelife.com/2026/09/25/skyline-nav-ai-drone-navigation-without-gps/)
- Technique: visual odometry, semantic segmentation, image-to-map registration, deep pose estimation; can fuse with inertial/GNSS; licensed from Army Research Laboratory before spinning out (snippet) [CC] — [Inside Unmanned Systems](https://insideunmannedsystems.com/pathfinding-without-gps/); [MIT CSAIL CAP](https://cap.csail.mit.edu/new-vision-gps-independent-navigation-skyline-nav-ai)
- Pathfinder Edge small computer shown at TechCrunch Disrupt 2025; claim of "without GPS, without maps" (snippet) [CC] — [TechCrunch, 2025-10-27](https://techcrunch.com/2025/10/27/skyline-nav-ais-software-can-guide-you-anywhere-without-gps-find-it-at-techcrunch-disrupt-2025) — note tension with "image-to-map registration" above.
- Accuracy up to 5 m, 95% of the time; NASA 2023 Entrepreneurs Challenge winner (snippet) [CC via NASA] — [NASA Science](https://science.nasa.gov/?p=442332)
- DARPA-led maritime GPS-jamming evaluation: "single mast-mounted EO camera… no INS, no GNSS, no LiDAR" (CEO quote, snippet) [CC] — [Inside Unmanned Systems](https://insideunmannedsystems.com/pathfinding-without-gps/)

### Inferences
- [EST] The most explicitly *licensing-first* US vendor (library on host compute) with a cheap module as fallback — the model closest to what a software-first entrant would build, and therefore a direct competitor to such an entrant.

### Gaps
- Funding rounds/investors, SBIR award numbers, headcount, PX4/ArduPilot integration and independent test results not found.

## Q8. Tycho.AI (US) — what it sells, to whom, maturity, and what it does not do

### Takeaway
Tycho.AI (MIT-linked; CEO Thom Kenney) builds the **Voyager** autonomy/navigation stack — visual-inertial odometry plus satellite-image matching on low-SWaP FPGA/ASIC hardware ("Voyager chipset") — funded by a $10m Series A (FirstMark, Oct 2025) and >$5m SBIR/TACFI; in 2026 it won a $2m AFRL TACFI for over-water nav, but also launched its own **Halley VTOL** and counter-UAS interceptor work, i.e. it is drifting from nav supplier to full-system vendor.

### Cited Findings
- $10m Series A led by FirstMark with Pillar VC; founders "national security experts and MIT engineers"; Sertac Karaman founder/advisor; CEO Thom Kenney (US Army combat veteran); Gen. (ret.) Richard D. Clarke (ex-SOCOM) on board; >$5m SBIR incl. AFWERX Direct-to-Phase II, Strategic Capabilities Office Phase II, AFRL TACFI; VIO + sensor fusion + ML on FPGAs/ASICs; small aerial and ground platforms; mainly defence, ag stated as commercial [IR/CC] — [DroneLife, 2025-10-07](https://dronelife.com/2025/10/07/tycho-ai-raises-10m-to-advance-uav-autonomy/)
- $2m, 18-month AFRL TACFI under TRIDENT program for multi-domain nav and long-range ISR over land and water in GPS-denied conditions; Voyager = VIO + satellite image matching; operates down to 25 ft AGL; integration with FANTOM middleware; "sub-1% drift" claim (snippet) [CC/IR] — [The Defense Watch, 2026-05-28](https://thedefensewatch.com/defense-contracts/tycho-ai-2m-afrl-tacfi-contract-maritime-autonomy-gps-denied/); [Unmanned Systems Technology](https://www.unmannedsystemstechnology.com/company/tycho-ai/voyager/)
- Halley high-speed VTOL launched May 2026 (snippet) [CC] — [GlobeNewswire, 2026-05-19](https://www.globenewswire.com/news-release/2026/05/19/3297449/0/en/Tycho-AI-Redefines-Tactical-Autonomy-with-Halley-High-Speed-VTOL.html); "cannibal drone" tested at SOF Week 2026 (snippet) — [Military Embedded Systems](https://militaryembedded.com/unmanned/counter-uas/sof-week-2026-us-military-tests-tychoai-cannibal-drone-for-contested-scenarios); a $900k USSOCOM counter-UAS interceptor award in Sept 2026 appears in a search summary but primary source not identified.

### Inferences
- [EST] Software share falling: custom silicon + own airframes. Signals that pure nav-software margins/market may be too thin, pushing vendors up-stack into whole systems.

### Gaps
- HQ, founding year, headcount, pricing, autopilot integrations, independent accuracy data not found.

## Q9. VICTUS Technologies (US) and TERN (US, ground) — what they sell and what they do not do

### Takeaway
**VICTUS** is a 2024-founded, seed-stage (Bow Capital-led, amount undisclosed) **hardware-agnostic software** play for contested navigation/coordination across air, land and sea (product reportedly **PhantomNAV**), with only company-claimed numbers; **TERN** is a ground-vehicle positioning company that won an $11.26m US Army award in Sept 2026 — notable as the largest disclosed 2026 GNSS-independent nav contract to a startup in this set, but not drone-focused.

### Cited Findings
- VICTUS seed announced 25 Mar 2026; led by Bow Capital with Techstars, Marque Ventures, 10VC, Intbox Ventures; founder/CEO Jesse Hamel; "hardware-agnostic software platform" for drones, robots, crewed/uncrewed systems "from orbit to seabed"; no product names, metrics, customers or contracts in release [CC/IR] — [PR Newswire, 2026-03-25](https://www.prnewswire.com/news-releases/victus-technologies-raises-seed-round-to-advance-contested-autonomy-platform-302725321.html)
- PhantomNAV across UAS, land robotics, maritime surface; "up to 20x reduction in navigation drift" and "5–10 m precision over an hour-long mission" in jammed environments (snippet) [CC] — [Autonomy Global](https://www.autonomyglobal.co/?p=9058); founded 2024 (snippet) — [Startuply](https://startuply.vc/article/victus-lands-a-seed-round-for-a-drone-that-doesn-t-need-gps-m633ki)
- TERN: US Army contract $11.26m via xTechOverwatch for Independently Derived Positioning System (IDPS) and Vehicle Health & Maintenance System for ground combat vehicles; CEO Shaun Moore; technique not described [IR] — [The Defense Post, 2026-09-15](https://thedefensepost.com/2026/09/15/us-gps-independent-navigation/)

### Inferences
- [EST] VICTUS is the closest pure-software analogue to a new entrant and shows the "platform-agnostic contested autonomy software" positioning is already taken at seed stage.

### Gaps
- VICTUS round size, HQ, sensors used, customers; TERN funding, sensor modality, drone applicability.

## Q10. Asio Technologies (Israel) — what it sells, to whom, maturity, and what it does not do

### Takeaway
Asio sells **NavGuard NOCTA / NOCTA Mini** — integrated day/night optical (visual-inertial) navigation **hardware modules** for Group 1–2 UAS — and is the most commercially proven Israeli nav specialist in this set: a multi-million-dollar March 2026 order from an unnamed US prime for "several hundred" units and claimed >10,000 combat operational hours.

### Cited Findings
- March 2026: multi-million-dollar contract from unnamed US prime for several hundred NOCTA systems; drift-free navigation without GPS or comms; day and night; can add sensors such as LiDAR; Group 1–2 UAS; >10,000 operational hours in real-world combat; tested in snow, desert, mixed terrain; executives Tomer Malchi, Eugene Mamajek [IR/CC] — [Defence Industry Europe, 2026-03-30](https://defence-industry.eu/?p=94224)
- 2026 brochure: real-time visual–inertial processing, drift-free positioning for Group 1–2 (snippet) [CC] — [Asio NOCTA brochure, Jan 2026](https://asiotech.com/wp-content/uploads/2026/01/product-brochure-nocta.pdf)
- NOCTA Mini launched Sept 2022 as mini-size jam-proof module [IR] — [EDR Magazine, 2022-09-12](https://www.edrmagazine.eu/asio-technologies-unveils-the-navguard-nocta-mini-a-mini-size-jam-proof-navigation-solution-for-drones); earlier deal to integrate NavGuard into a US customer's drones (date not captured, snippet) — [Defence Industry Europe](https://defence-industry.eu/asio-technologies-to-integrate-its-navguard-systems-into-drones-of-a-us-customer/)

### Inferences
- [EST] Software share ~30–40%; Asio is a hardware-module vendor. Its US-prime channel shows Israeli nav vendors sell into US programmes via primes.

### Gaps
- Founding year, funding/investors, headcount, accuracy figures, autopilot integrations, Israeli MoD contracts not found.

## Q11. AITAN (ex-eyesAtop, Israel) and other Israeli adjacents

### Takeaway
**AITAN** ($41m round, 2 Sept 2026; $54m total) is a drone *operating system* company with GPS-denied autonomy as one feature, used by Israeli forces since 7 Oct 2023 — not a nav specialist but a well-funded platform that could absorb nav as a module. Other Israeli activity is either platform makers (UVision via Estonian Lendurai's Neocortex; Aero Sentinel planning visual nav by 2027) or niche (Sodyo markers).

### Cited Findings
- AITAN: $41m co-led by Deep33 and Dell Technologies Capital, plus Gokul Rajaram, Bling Capital, Scribble Ventures; joint CEOs Udi Oster and Daniel Almog (Unit 8200; Tapingo sold to Grubhub $150m in 2018) acquired eyesAtop tech in 2025; ~50 staff in Ramat Gan; >500,000 operational flight hours; drone OS [IR] — [Dealroom, 2026-09-02](https://dealroom.co/news/148375-aitan-raises-41m-to-take-israels-combat-drone-tech-global/)
- eyesAtop onboard AI enables autonomous navigation and tracking in GPS-denied/EW environments (snippet) [CC] — [Ynet](https://www.ynetnews.com/business/article/h1wf9pur11e); Kela + eyesAtop to build IDF attack-drone fleet management platform (snippet) — [Calcalist](https://www.calcalistech.com/ctechnews/article/b1dz1kbdme)
- UVision–Lendurai partnership (Neocortex: visual perception, navigation, terminal guidance; "combat tested in Ukraine" claim) announced 24 Sept 2026 (snippet) [CC/IR] — [The Defense Post, 2026-09-30](https://thedefensepost.com/2026/09/30/uvision-lendurai-ai-drones/)

### Inferences
- [EST] In Israel, GNSS-free nav is increasingly bundled inside drone OS/platforms (AITAN, UVision) — the standalone nav niche is narrow and served by Sightec and Asio.

### Gaps
- No other venture-backed Israeli pure nav-software startup found; Infinidome/Regulus-type anti-jam/anti-spoof GNSS players not researched here.

## Q12. Australia: Advanced Navigation, Emesent, Q-CTRL

### Takeaway
Australia's GNSS-independent nav money goes to **sensor/hardware-led** firms: Advanced Navigation (US$110m Series C, March 2026; ~US$0.9–1bn reported valuation; INS hardware plus NILEQ neuromorphic terrain-fingerprint partnership), Emesent (LiDAR-SLAM payloads; A$25m NRFC venture debt, July 2026) and Q-CTRL (quantum magnetic navigation; DO-160 qualified July 2026). No Australian venture-backed *vision-software* nav startup found.

### Cited Findings
- Advanced Navigation: US$110m Series C, 18 Mar 2026, led by Airtree with Quadrant PE and National Reconstruction Fund Corporation; scaling PNT incl. counter-drone (snippet) [IR] — [Advanced Navigation news](https://www.advancednavigation.com/news/advanced-navigation-secures-us110m-series-c-to-catalyze-the-next-era-of-autonomous-systems/); valuation conflicting: $710m (snippet) — [Multiples.vc](https://multiples.vc/private-comps/advanced-navigation) vs ">$1bn" (snippet) — [DealStreetAsia](https://www.dealstreetasia.com/?p=476421). Founded 2012 (pre-2016) [EST from general knowledge; not verified here].
- Advanced Navigation + MBDA NILEQ: neuromorphic camera + INS, terrain fingerprints matched to satellite-derived database; weak over water/featureless terrain; Nov 2024 (snippet) [CC] — [Hackster](https://www.hackster.io/news/nileq-advanced-navigation-aim-to-give-drones-gps-free-navigation-by-scanning-earth-s-fingerprint-23d96434f189)
- Emesent: US$17m (A$25m) NRFC venture debt to expand Queensland manufacturing and build Cortex AI onboard autonomy for GPS-denied flight, July 2026 (snippet) [IR] — [DroneXL, 2026-07-08](https://dronexl.co/2026/07/08/emesent-17-million-nrfc-venture-debt/)
- Q-CTRL Ironstone Opal: first quantum navigation system qualified to RTCA DO-160; within 0.3 nm for 95% of a flight (July 2026, snippet) [CC] — [Quantum Computing Report](https://quantumcomputingreport.com/q-ctrl-achieves-rtca-do-160-airworthiness-qualification-for-ironstone-opal-quantum-navigation/amp/); DARPA RoQS selection (Aug 2025; $24.4m per snippet) — [Q-CTRL](https://q-ctrl.com/blog/darpa-selects-q-ctrl-to-develop-next-generation-quantum-sensors-for-navigation-on-advanced-defense-platforms); UAV-compatible system previewed at Farnborough 2026 (snippet) — [Q-CTRL](https://q-ctrl.com/blog/q-ctrl-to-showcase-worlds-first-airworthiness-qualified-quantum-navigation-gps-backup-at-the-farnborough-international-airshow)

### Inferences
- [EST] Australian sovereign-capability funding (NRFC) favours domestic manufacturing; a software-only entrant would partner with, not compete against, these firms.
- [EST] Q-CTRL's 0.3 nm accuracy suits crewed aviation/long-range, not small-drone precision.

### Gaps
- Emesent and Q-CTRL founding/funding totals not verified in this pass; no Australian visual-nav startup with a disclosed round found.

## Q13. India: Endee Labs, Paar Autonomy, PhoQtek and others

### Takeaway
India has many seed-stage or pre-funding entrants, mostly **hardware-bundled**: Endee Labs (vector-database company whose **AutoNav** module matches camera embeddings to a pre-indexed reference map, MAVLink-compatible, claims sub-metre), Paar Autonomy (₹100m ≈ $1.05m seed, Oct 2026; cameras + VIO), PhoQtek (Garudanav flown at IAF Dronathon 2026 under emulated jamming). Demand signal is strong (post-Op Sindoor), evidence is company-sourced.

### Cited Findings
- Endee Labs (Bengaluru): vector DB/AI infra company; AutoNav converts camera frames to vector embeddings matched against pre-indexed visual reference map; compact onboard hardware module complementing GPS receivers; MAVLink autopilots; sub-metre claim; pilots with drone makers/defence firms through 2026; founder Vineet Dwivedi (snippet) [CC] — [Unmanned Airspace](https://unmannedairspace.info/uncategorized/endee-labs-introduces-ai-enabled-visual-navigation-system-for-drones); [WBOC press release](https://www.wboc.com/online_features/press_releases/endee-labs-unveils-autonav-worlds-first-gps-denied-visual-navigation-system-with-sub-meter-accuracy/article_feb41cd9-afa9-5989-a58a-2d015039d84f.html)
- Paar Autonomy (Bengaluru, founded June 2024, founder Vignesh Sivaram Jayaraman): ₹100m seed led by AdvantEdge Founders, 26 Oct 2026; ₹35m pre-seed by Venture Catalysts; Sentinel cameras and gyro-stabilised payloads + VIO; aerial/ground/maritime; no customers named [IR] — [Dealroom, 2026-10-26](https://dealroom.co/news/165725-paar-autonomy-raises-1-05-million-seed-round-for-gps-free-drone-navigati/)
- PhoQtek Labs: Garudanav tested at Dronathon 2026, Pokhran, in simulated EW/GPS-jammed conditions; integrates on multirotor and tactical UAVs without modification; no customers/funding stated [CC] — [IDRW, 2026-12-01](https://idrw.org/phoqtek-labs-demonstrates-gps-denied-garudanav-uav-system/)
- Others (snippets): Yaanendriya Rs 15 crore seed (July 2026), INS for GPS-blocked conditions planned 2027 — [YourStory, 2026-10](https://yourstory.com/2026/10/tech30-yaanendriya-navigation-systems-drones-autonomous-vehicles); VECROS vision+IMU inspection drones — [YourStory, 2025-06](https://yourstory.com/2025/06/vecros-autonomous-drones-gps-free-india); Enord GPS-independent drones — [YourStory, 2026-07](https://yourstory.com/2026/07/enord-gps-independent-drones); SurveyX "Shambhu" visual terrain-aided navigation — [Bridge Chronicle](https://www.thebridgechronicle.com/amp/story/pune/pune-startup-surveyx-shambhu-drone-gps-free-navigation-agn97)
- Claim that 46 indigenous drone makers failed Indian Army GPS-denied trials after Op Sindoor (LinkedIn, unverified; no primary source found)

### Inferences
- [EST] Endee's "vector DB for visual place recognition" is the most software-native architecture seen anywhere in this scan — a pattern a software team could replicate.

### Gaps
- Endee funding; PhoQtek founding/funding/technique; no independent test data; export-control posture (India SCOMET) unknown.

## Q14. South Korea, Taiwan, Japan

### Takeaway
No venture-backed GNSS-free nav *specialist* with a disclosed round was found in Korea, Taiwan or Japan. **Korea**: government-funded projects (Meissa, Scale-up TIPS through 2029; Quantum Aero with LIG D&A), drone makers adding camera nav (UbiFi, DDE), and Hanwha's anti-jam trademark. **Taiwan**: state-owned AIDC fields a visual nav system built on **licensed US Vantor (ex-Maxar) Raptor software**. **Japan**: activity is indoor/infrastructure (tunnels, plants) by drone makers (Terra Drone, Sensyn/JR Kyushu, ACSL/PFN).

### Cited Findings
- Meissa: Scale-up TIPS (KRW 2bn), vision navigation matching live imagery to pre-built 3D model; through 2029 (LinkedIn, snippet) [CC] — [LinkedIn post](https://kr.linkedin.com/in/bordo2002)
- UbiFi Omega-S at K-DEX 2026; CEO says camera-based navigation is the most practical anti-jam option (snippet) [CC] — [Seoulz](https://www.seoulz.com/news/ubifi-delivers-300-military-drones-all-rok-armed-services); DDE demonstrated GPS-free swarm terminal-strike scenario at NATO-related event in Luxembourg, 24 Nov 2026 (snippet) — [Seoulz](https://www.seoulz.com/news/korean-ai-firm-dde-demonstrates-gps-denied-swarm-drones-nato-procurement)
- Hanwha Aerospace filed "LAGNAS" trademark for anti-jamming navigation devices (snippet) [IR] — [Asia Economy, 2026-01-29](https://www.asiae.co.kr/en/article/2026012906255279921); Airbility AB-U2 interceptor uses SLAM visual positioning + INS (MSPO 2026, snippet) — [EDR Magazine](https://www.edrmagazine.eu/mspo-2026-ab-u2-when-gps-jamming-no-longer-stops-drones)
- Taiwan AIDC unveiled visual navigation (3D satellite maps + AI) using software licensed from US-based Vantor; flown without GPS at 2026 Presidential Cup (snippet) [IR] — [Aviation Week](https://aviationweek.com/defense/aircraft-propulsion/taiwan-validates-gps-denied-drone-navigation-system); Maxar–AIDC Raptor deployment across Taiwan's UAV industry (Sept 2025) — [GPS World](https://www.gpsworld.com/maxar-helps-accelerate-the-resilience-of-taiwans-uav-industry-against-gps-interference/); US firm Aevex to build drones in Taiwan with CompassX navigation (Oct 2026, snippet) — [The Star, 2026-10-09](https://www.thestar.com.my/aseanplus/aseanplus-news/2026/10/09/us-firm-to-make-battle-tested-drones-in-taiwan-boosting-supply-chain-resilience)
- Japan: Terra Drone Xross 1 LiDAR + visual-odometry indoor nav (Apr 2026) — [Terra Drone, 2026-04-23](https://terra-drone.net/global/2026/04/23/terra-drone-partners-with-maverick-drone-systems-to-accelerate-deployment-of-terra-xross-1-for-indoor-inspections-in-the-u-s/); PFN + ACSL NEDO autonomy (Sept 2026, snippet) — [MONOist, 2026-09-24](https://monoist.itmedia.co.jp/mn/spv/2609/24/news036.html); ArkEdge Space LEO-PNT study for JAXA (snippet) — [ArkEdge](https://arkedgespace.com/en?p=19452)

### Inferences
- [EST] Taiwan's choice to license US software rather than fund a domestic startup shows the buyer pattern for allied governments: license proven US vision-nav + map data, integrate locally. That favours data-plus-software incumbents (Vantor) over startups.

### Gaps
- Possible Korean/Japanese stealth startups missed (language barrier); Taiwan "Aegiverse" mentioned by one Spanish-language source only — unverified.

## Q15. Software-only incumbents that set the bar (not startups, but direct competitors to any software entrant)

### Takeaway
Two large US firms already sell **pure-software** visual navigation: **Vantor Raptor** (ex-Maxar; Guide/Sync/Ace; uses Vantor's own 3D terrain data; <10 m RMSE; licensed to Taiwan's AIDC; partnered with Niantic Spatial, BAE, Sightline) and **Palantir VNav** (VIO + multi-band satellite matching, ~7 m mean error over 2.7 km on Red Cat's Black Widow with no extra hardware). Honeywell showed small visual-nav products at JamFest 2026.

### Cited Findings
- Raptor: vision-based software using drone's camera + Vantor 3D terrain data; Raptor Guide demonstrated <10 m RMSE absolute accuracy; platform-agnostic [CC] — [Vantor/Maxar launch, 2025-03](https://vantor.com/blog/maxar-launches-raptor-a-first-of-its-kind-software-that-unlocks-next-gen-gps-resilience-for-autonomous-systems/) (snippet); Niantic Spatial partnership for air-to-ground positioning, field tests planned early 2026 — [Vantor, 2025-12-16](https://vantor.com/blog/niantic-spatial-and-vantor-partner-to-deliver-unified-air-to-ground-positioning-in-gps-denied-areas/) (snippet); Sightline integration — [ExecutiveBiz](https://www.executivebiz.com/articles/vantor-sightline-gps-resilient-drone-targeting-navigation) (snippet)
- Palantir VNav on Red Cat Black Widow: VIO + multi-band satellite matching, onboard and offline; ~7 m mean positional error over 2.7 km; 150 ft AGL; up to 16 mph; twilight/low-light; no additional hardware (snippet) [CC] — [GPS World](https://www.gpsworld.com/red-cat-proves-drone-software-for-gps-denied-navigation/)
- Honeywell showcased smaller, unlicensed radar-velocity, visual and LEO navigation products at JamFest Barcelona (June 2026, snippet) [IR] — [AIN, 2026-06-22](https://www.ainonline.com/aviation-news/futureflight/2026-06-22/honeywell-advances-alternative-navigation-methods)

### Inferences
- [EST] The pure-software absolute-positioning layer already has two well-capitalised incumbents with data moats (Vantor owns imagery/3D; Palantir owns DoD software distribution). Startups differentiate on SWaP, over-water, night, or price.

### Gaps
- Pricing/licence terms for Raptor and VNav not public; 2026 field results not found.

## Q16. Cross-cutting: software-vs-hardware share, test evidence, Blue UAS, export posture

### Takeaway
Most in-scope startups ship hardware (camera/IMU/compute module) even when their value is software; only Tera AI, VICTUS, Sightec (mostly), OKSI (option) and Skyline (option) offer software-only licensing. Independent test evidence is nearly absent — almost every number is company-reported, no in-scope startup has published Jammertest results, and none was found on the Blue UAS framework.

### Cited Findings
- Software-vs-hardware snapshot (form from sources above; share = [EST]):
  - Tera AI — software only, camera + GPU ([Pulse 2.0](https://pulse2.com/tera-ai-raises-series-a-to-bring-camera-based-navigation-to-gps-denied-machines/)) — ~100% SW [EST]
  - VICTUS — hardware-agnostic software ([PR Newswire](https://www.prnewswire.com/news-releases/victus-technologies-raises-seed-round-to-advance-contested-autonomy-platform-302725321.html)) — ~100% SW [EST]
  - Sightec — software-first, own camera or light add-on ([Starburst](https://starburst.aero/news/sightec-announces-over-3000-battle-proven-deployments-of-its-gps-free-visual-navigation-technology/)) — ~80–90% SW [EST]
  - OKSI — containerised SW or 300 g module ([OKSI](https://oksi.ai/omninav-gps-denied-navigation/)) — ~70–90% SW [EST]
  - Skyline Nav AI — licence or $1,000 module ([DroneLife](https://dronelife.com/2026/09/25/skyline-nav-ai-drone-navigation-without-gps/)) — ~60–80% SW [EST]
  - Theseus — 150 g pod on Raspberry Pi 5 ([The Defense News](https://www.thedefensenews.com/Theseus-Completes-564-km-GPS-Denied-Flight-Test-of-Micro-VPS-in-Florida/)) — ~60–70% SW [EST]
  - Vermeer — ~$20k EO/IR + Nvidia + SSD kit ([DroneXL](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/)) — ~40–60% SW [EST]
  - Tycho.AI — FPGA/ASIC stack, now own VTOL ([DroneLife](https://dronelife.com/2025/10/07/tycho-ai-raises-10m-to-advance-uav-autonomy/)) — falling SW share [EST]
  - Asio, Endee, Paar — integrated hardware modules/cameras — ~30–50% SW [EST]
  - Advanced Navigation, Emesent, Q-CTRL — sensor hardware — <30% SW [EST]
- Public accuracy numbers available: Theseus median 51.95 m over 564 km [CC]; Tera 0.15% drift [CC]; Skyline 5 m (95%) [CC]; VICTUS 5–10 m over an hour [CC]; Tycho sub-1% drift [CC]; Palantir ~7 m over 2.7 km [CC]; Vantor <10 m RMSE [CC]; Q-CTRL 0.3 nm (95%) [CC] — sources in Q3–Q15.
- Jammertest/JamFest: no 2026 visual-nav results from in-scope startups found; Honeywell at JamFest 2026 (snippet) — [AIN](https://www.ainonline.com/aviation-news/futureflight/2026-06-22/honeywell-advances-alternative-navigation-methods); UAV Navigation (Spain) VNS01 at Jammertest 2025 — [Unmanned Systems Technology, 2025-10](https://www.unmannedsystemstechnology.com/2025/10/uav-navigation-proves-flight-control-resilience-at-jammertest-2025/)
- Blue UAS: Cleared List moving to DCMA per 10 July 2025 memo [IR] — [DIU](https://www.diu.mil/blue-uas/framework); no GNSS-denied nav module confirmed added in 2026; ModalAI VOXL in framework (company statement) — [ModalAI](https://modalai.com/blogs/in-the-news/the-blue-suas-framework-a-conversation-with-modalai)

### Inferences
- [EST] Metrics are not comparable (median vs RMSE vs % drift vs 95% bound; different altitudes, speeds, terrain, durations). There is no common benchmark — buyers cannot compare vendors.
- [EST] Ukraine is the de facto proving ground (Vermeer, Lendurai, Sightec's "battle-proven"), but evidence comes from vendors/partners.

### Gaps
- No vendor states ITAR/EAR/Israeli DECA classification publicly; no pricing except Vermeer (~$20k HW) and Skyline (from $1,000/unit); Blue UAS framework component list could not be retrieved.

## Q17. What nobody visibly does — gaps through a software-first / application-security lens

### Takeaway
Every vendor sells *position*; none visibly sells *trust in the position*. No company in scope publicly addresses integrity of the navigation solution (protection levels / integrity alerts), security of the map/imagery supply chain, adversarial-visual spoofing, the security of the "fake GPS" injection interface, or independent cross-vendor benchmarking — these are the visible open layers adjacent to GNSS-denied navigation.

### Cited Findings
- Theseus feeds a "simulated GPS signal" into standard autopilots without flight-computer modification [CC] — [The Defense News, 2026-04-07](https://www.thedefensenews.com/Theseus-Completes-564-km-GPS-Denied-Flight-Test-of-Micro-VPS-in-Florida/)
- Vermeer, Theseus, OKSI, Tycho, Vantor, Palantir all depend on pre-loaded satellite imagery / 3D terrain databases (Vermeer stores maps on SSD) [CC] — [DroneXL](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/); [YC](https://www.ycombinator.com/companies/theseus); [OKSI](https://oksi.ai/omninav-gps-denied-navigation/)
- OKSI ships nav as a container on the companion computer [CC] — [OKSI](https://oksi.ai/omninav-gps-denied-navigation/)
- Theseus is hiring an "Autonomy Evaluation & Replay Platform Engineer" [IR] — [YC profile](https://www.ycombinator.com/companies/theseus)
- Riverside Research pairs nav (Tera DeepSLAM) with prior cyber-hardening work (Anduril) [IR] — [ExecutiveBiz, 2026-08-26](https://www.executivebiz.com/articles/riverside-research-tera-ai-gps-mapping)

### Inferences
- [EST] Visible "does-not-do" list across the field: (1) no integrity monitoring / confidence output standard (aviation-style protection levels) exposed to autopilots; (2) no signed/verified map-pack provenance or tamper detection for imagery/terrain databases; (3) no published defence against visual spoofing (decoy landmarks, adversarial patches, smoke) — the visual analogue of GNSS spoofing; (4) the GNSS-emulation interface means a compromised nav box can steer the aircraft — an untreated attack surface; (5) no vendor-neutral test/replay harness or scorecard (each vendor reports a different metric); (6) little FPV/sub-$100 software for cheap Group 1 drones — most pricing targets Group 2–3; (7) little civil certification work (DO-178C/DO-326A) except Q-CTRL's DO-160 hardware qualification.
- [EST] For a software-first entrant: competing head-on in vision positioning means facing Vantor/Palantir plus ~8 funded startups; the adjacent layers (nav integrity monitor, map supply-chain security, evaluation/replay benchmarking, secure integration SDK for autopilots) appear unoccupied in public materials — but absence in marketing is not proof of absence in classified/prime programmes.

### Gaps
- Whether primes (Lockheed, Northrop, Anduril) or Vantor already offer map-integrity or nav-integrity tooling internally was not researched.
- Buyer willingness to pay for nav integrity/benchmarking is unvalidated; requires customer discovery.
