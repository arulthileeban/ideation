# Sovereign Drone Push, Real Dependencies: Where a Private Entrant Can Help Close the Gaps (December 2026)

Allied countries have not built sovereign drone industries yet. What they have built is sovereign final assembly. Underneath it, almost everyone still depends on Chinese magnets, motors, battery cells and thermal sensors, on US compute and satellite links, and on Europe's thin supply of explosives. The most bridgeable gaps for a new entrant are the unglamorous middle layers: China-free component second-sourcing (thermal cores, cells, motors), counter-drone protection for civil infrastructure, GNSS-denied navigation and sovereign datalinks, test-and-evaluation services, and production engineering. The crowded layer is "yet another drone airframe/AI-strike startup".

## TL;DR
- **The premise is mostly right, but the reasons are mixed.** NATO allies pledged 5% of GDP by 2035, the EU's SAFE loan instrument is fully subscribed (21 member states, over €141bn), and Asian allies are writing "no Chinese parts" rules into drone tenders. Governments attribute this as much to Russia, the Iran war and Ukraine's lessons as to US burden-shifting under Trump. And Washington's own "Drone Dominance" policy is protectionist too.
- **Drones are cheap per unit, not cheap as a system.** Ukraine plans 7M+ drones in 2026 and Russia builds about 10,000 strike drones and decoys a month, per Ukrainian military intelligence (HUR). Electronic warfare, rapid obsolescence and attrition make the hard parts the supply chain, the software update cycle and scale manufacturing, not the airframe. China's November 2026 export-control rule (Announcement No. 49) and earlier rare-earth curbs show how fragile that supply chain is.
- **The best openings for a small entrant are in the "boring middle".** In rough order: thermal-sensor and optics supply; China-free battery cells and packs; motors and magnet alternatives; counter-UAS for airports, energy and ports; GNSS-denied navigation and resilient comms; test, evaluation and certification services; and production tooling/contract manufacturing. Airframes, strike-AI and large primes' territory are crowded and capital-heavy.

## Key Findings: The Top Gaps at a Glance

1. **Thermal/IR sensors (microbolometers): the sharpest supply-demand mismatch in the Western ecosystem.** Europe makes about 600,000 thermal sensors a year against Ukraine's estimated need of 4 million, according to Ukrainian maker Taganskyi speaking to AP (Odd Systems co-founder Yaroslav Azhnyuk puts European output below 500,000). Azhnyuk also says European sensors are "about five times more expensive than Chinese ones, but often lower in quality as well". Highly bridgeable at the camera-module, optics and integration level; capital-intensive at the detector-fab level.
2. **Rare-earth magnets and the motors built around them: the deepest dependency.** China controls about 90% of rare-earth supply and roughly 98% of finished-magnet manufacturing, per Goldman Sachs analysis. Motor-G, Europe's largest drone-motor maker at nearly 100,000 units a month, still draws every magnet from Chinese rare-earth supply. Bridgeable for motor makers and magnet-free motor designs; magnet production itself is a multi-year, heavy-capex play.
3. **Battery cells: packs are localised, cells are not.** The IEA says China produces 99% of LFP cells (though drones mostly use Li-ion/LiPo cells), and Taiwan's DSET found non-Chinese critical battery materials "cost about 40 to 50 percent more". US Drone Dominance rules now bar Chinese packs, and Taiwan mandates non-Chinese modules from 2027.\[1\]\[2\] Bridgeable through cell supply partnerships and drone-optimised chemistries.
4. **Counter-UAS for civil and critical infrastructure: demand is proven by incidents, buyers are fragmented.** Airports from Copenhagen to Munich to Leipzig/Halle have been disrupted.\[3\]\[4\] NATO Secretary General Rutte said at the July 2026 Ankara summit's Defence Industry Forum that "over 40 billion dollars will be invested in counter-drone capabilities over the next five years". Highly bridgeable for detection, sensor-fusion software, integration and managed services.
5. **Navigation and comms resilience: a GNSS-jammed continent running on one US satellite network.** Lithuania's regulator RRT reported that more than 1,000 aircraft a month on average were affected by signal interference in Lithuanian airspace in the first half of 2025. Ukraine's front relies on Starlink, whose access rules have changed abruptly twice in 2026. IRIS² will not launch before 2029. Bridgeable in visual/terrain navigation, anti-jam antennas and multi-path datalinks.
6. **Edge compute and ITAR exposure: Western autonomy runs on Nvidia Jetson.** EU funding rules increasingly reward "ITAR-free" content. Partly bridgeable through software portability and non-US modules, though foundry dependence on TSMC remains.
7. **Energetics: a hard ceiling on munitions, including drone warheads.** Europe makes 4,500–10,000 tonnes of nitrocellulose a year against a need near 20,000.\[5\] EU TNT production depends on one plant.\[6\] Real but not for small entrants: heavily regulated, capex-heavy and prime-dominated.
8. **The "valley of death" between prototype and volume: under-built test, certification, tooling and contract-manufacturing infrastructure.** This is the fastest route to revenue for services-oriented entrants.

## Part 1: Testing the Premise

### What actually changed in US policy

The factual record supports a real shift in US posture, but "isolation" overstates it. "Burden-shifting plus America-First industrial policy" is more accurate.

- **Rhetoric and conditionality.** In March 2025, Trump publicly said the United States would not necessarily defend allies that did not spend enough on defence. A Congressional Research Service report notes that his statements calling NATO a "bad deal", and his intensified Greenland rhetoric in early 2026, caused some allied governments to question US commitment.
- **Force posture.**
  - On 1 May 2026 the Pentagon announced the withdrawal of roughly 5,000 troops from Germany, cutting US combat brigades in Europe from four to three.
  - Rotations to Poland and Lithuania were suspended.
  - Secretary of State Rubio told NATO foreign ministers in May 2026 there would "eventually be less US troops in Europe than there have historically been".
  - The Pentagon framed this as "not an American withdrawal from Europe or a signal of lessened commitment to NATO and Article 5".
- **Spending targets.** At the June 2025 Hague summit, allies agreed to invest 5% of GDP by 2035: 3.5% for core defence and 1.5% for defence-related spending, including industrial capacity. National roadmaps were due by mid-2026.
- **Trade and tech policy that cuts both ways.**
  - In December 2025 the US FCC added foreign-made drones and critical drone components to its Covered List.\[7\]
  - September 2026 tariffs of 25% to 100% apply to covered imported drones and components.
  - Pentagon programmes now exclude Chinese components.\[8\]
  - For allied firms, Washington is simultaneously a huge new drone buyer and a protectionist market.
- **Continued engagement.** The US brokered the December 2026 holiday ceasefires between Russia and Ukraine.\[9\] Patriot interceptor shipments to Ukraine continued through late 2026.\[10\]

**How allies describe their own motives.** European documents cite Russia first: the Readiness Roadmap 2030, the "drone wall" (European Drone Defence Initiative) and Eastern Flank Watch respond to drone incursions and hybrid attacks. Some analysts frame Europe's rearmament as a hedge against US withdrawal. Others, such as the Defense Priorities think tank, argue US drawdowns are modest and that European ambitions "have repeatedly stalled when Washington has signaled continued commitment". A fair reading: US unpredictability accelerated a trend driven mainly by the Russian threat and battlefield lessons. That matters commercially, because demand is less hostage to any single US decision than the "Trump isolation" framing implies.

### How far the sovereign push has actually gone (late 2026)

**EU level**
- **ReArm Europe / Readiness 2030** aims to mobilise up to €800bn.
- **SAFE** (€150bn in loans of up to 45 years) is fully subscribed.
  - After the second-call allocation of €12.7bn on 17 December 2026, 21 member states have taken up over €141bn.
  - Poland's allocation (€43.7bn) is the largest.
  - Almost €13.5bn had been pre-financed by October 2026.
  - SAFE's "Buy European" rule caps non-EU components at 35%.
  - The second round explicitly prioritised air and missile defence, drones, counter-drone systems, ammunition and missiles.
- **EDIP** provides €1.5bn for 2025–2027, including €300m for Ukraine's defence industry.\[8\] Its 2026 work programme explicitly funds energetics (TNT, RDX, HMX, propellants).\[11\]
- **Flagship projects** were adopted on 28 September 2026:
  - DECODER (drone and counter-drone) at an indicative €3.5–5bn by 2033.\[12\]
  - Eastern Flank Watch at €60–100bn by 2036, led jointly by Finland and Poland since December 2025.
  - Targets: initial capacity by end-2026, the drone initiative fully functional by end-2027\[3\] and Eastern Flank Watch by end-2028. Independent observers note there is no public inventory of deployed systems, so treat "initial capacity" claims sceptically.
- **European Defence Fund counter-UAS calls** carried €90m and €80m as of August 2026.\[3\]
- **Ukraine support.** The €90bn Ukraine Support Loan has a €60bn defence component, €28.3bn of it scheduled for 2026.\[13\] Recent payments (e.g. €1.79bn for drones, ammunition and air defence) went heavily to Ukrainian and EU manufacturers.

**National snapshots (Europe)**
- **Poland:** largest SAFE borrower. Signed the SAN counter-drone programme in January 2026 with a Kongsberg–PGZ consortium (18 batteries; Kongsberg's share is about NOK 16bn).\[12\] Taiwan's biggest export market for drones and components.\[14\]
- **Germany:**
  - Home of Helsing, Quantum Systems and Stark, and of the strongest venture-funding cluster ($3.5bn raised by German defence startups in 2026).
  - The Bundeswehr selected Stark and Helsing for loitering munitions, and Stark won a framework contract for "several thousand systems" for Brigade 45.
  - Hosts Build with Ukraine joint ventures: Quantum Frontline Industries (10,000 Linza drones a year from February 2026), Auterion–Airlogix, and Skyfall–Auterion (announced 20 November 2026).\[13\]\[15\]
- **UK:** producing Ukrainian Octopus interceptor drones (reported at 2,000 a month).\[16\] On 21 November 2026 it signed arrangements to build Ukrainian middle- and deep-strike drones in Britain under Project LYRA.\[15\]
- **Denmark:** pioneered Build with Ukraine (DKK 500m, June 2025), with joint ventures such as Twist Robotics–Vidar and TAF–Upteko.\[17\]\[18\] Fire Point's planned rocket-propellant plant there is delayed to late 2027.\[19\]
- **Netherlands:** €110m memorandum (October 2025) for joint production of Ukrainian deep-strike drones.\[15\]
- **Baltics, Nordics, Romania:** frontline demand driven by incursions. Romania recorded at least 23 drone airspace violations in 2026 against 18 across 2022–2025.\[20\] Estonia is building an RDX plant (production expected 2028).\[21\] Finland co-leads Eastern Flank Watch.
- **Croatia:** Orqa expanded FPV capacity to 280,000 a year, aims for 1M a year without Chinese parts, and signed a co-production deal with Qatar's Barzan.
- **France, Italy, Spain:** SAFE borrowers (France €15.09bn). Harmattan AI became France's first defence unicorn. My sourcing on these countries' drone-specific programmes is thinner than for Germany and the UK.

**Outside Europe**
- **Ukraine:** see below. It is both the world's leading drone producer and a would-be exporter.
- **Taiwan:**
  - Drone-industry plan of NT$44.2bn (2025–2030).\[22\]
  - Proposed NT$210bn budget for 209,646 domestic drones.\[23\]
  - "Non-red" (China-free) targets: non-Chinese battery modules and passive components in public tenders from 2027, Taiwan-made cells by 2028.\[1\]
  - Taiwan's export boom still relies heavily on a "pink" supply chain of Chinese parts. Executives of three suppliers were detained for delivering drones with prohibited Chinese components.\[24\]\[25\]
- **Japan:** ¥100bn+ for the SHIELD littoral drone layer. Reports conflict: ¥100bn allocated per Asian Military Review; ¥128.7bn requested per a market-research summary.\[23\]\[26\] A record ¥8.89tn FY2027 request.\[27\] Japan's drone industry "relies heavily on Chinese imports, particularly control and guidance components."\[26\]
- **South Korea:** "500,000 drone warriors" programme with a stated no-Chinese-components rule. But more than 70% of Korea's roughly 600 drone firms use Chinese parts and only about 21% of drone batteries are made domestically.\[28\]\[29\]
- **India:**
  - Drone import ban since 2021.\[23\]
  - A small drone production-linked incentive scheme (₹120 crore).\[30\]
  - A ₹2,000 crore scheme targeting at least 40% localisation of critical drone parts by FY2027-28.\[28\]
  - Founders say propulsion is about 40% of drone cost, and motors, flight-controller silicon and batteries still come mainly from China and Taiwan.\[28\]
- **United States** (for comparison, because it shapes allied supply chains):
  - Executive Order 14307 "Unleashing American Drone Dominance" (6 June 2025) and Secretary Hegseth's July 2025 drone memo.\[31\]\[32\]
  - Blue UAS list transferred to DCMA (December 2025).\[31\]
  - Drone Dominance Program (~$1.1bn, 200,000+ drones by 2027):\[32\]\[33\]
    - Gauntlet I produced about 30,000 drones ordered (~$150m).\[32\]
    - Gauntlet II named nine firms for 60,000 one-way attack drones.\[34\]
    - Phase III (opened 28 September 2026) offers $450m at government-posted prices of $5,000 and $3,000 per drone.\[34\]
  - Component shortages slowed deliveries from Gauntlet I winners (Inside Unmanned Systems, August 2026).\[33\] Even the US cannot yet build at volume without the components it is banning.
  - The Army's SkyFoundry depot plan (target 10,000 drones a month) became a commercial partnership, with Hadrian Automation at Red River Army Depot.\[32\]
  - The Supply Chain Framework v2 (23 July 2026) bars Chinese battery packs, with some exemptions running to 1 January 2028.\[2\]\[33\]\[34\]
- **Gulf states, Turkey, Australia, Canada:** the 2026 Iran war spiked Gulf demand for cheap interceptors. Jordan, the UAE, Saudi Arabia, Bahrain and Qatar approached Kyiv directly,\[35\] and Ukraine sent counter-drone teams to the Gulf. I could not verify specific 2026 drone budgets or local-content rules for Turkey, Australia or Canada within this research. Treat those markets as unassessed here. Turkey in particular is a mature drone exporter and a competitor rather than an obvious customer.

### Is drone warfare "cheap, quick and easy"?

**Cheap per unit: yes.**
- FPV drones commonly cost a few hundred dollars.
- Ukrainian interceptor drones cost $1,000–$5,000.\[36\]\[37\] The Wild Hornets Sting costs about $2,100 and is produced at more than 10,000 a month.\[36\]\[38\]
- A Shahed-type drone costs an estimated $20,000–$80,000, against roughly $4m for a Patriot missile.\[39\]\[40\]
- Long-range Ukrainian strike drones such as Fire Point's FP-1 cost $55,000–$75,000 per the maker's CEO.\[41\]

**Quick to scale: yes, in Ukraine.**
- Ukraine went from about 7 drone manufacturers before 2022 to around 500.
- It produced 3–4 million drones in 2025 (sources differ), and the MoD targets more than 7 million in 2026, with installed capacity put at 8–10 million.
- Zelensky's July 2026 claim of 10 million a year is higher than other official figures; treat it as an upper bound.
- Russia has reached about 10,000 strike drones a month, a total that includes decoys, per Ukrainian military intelligence (HUR) speaking to NV on 20 October 2026 (up to 4,000 jet-powered Geran-4/5 and 2,000 Geran-2). Ukrainian officials cite more than 19,000 Russian FPVs a day (single-source estimate).\[42\]

**Easy: no. The hard parts are:**
- **Electronic warfare and obsolescence.** Designs and radio links must be updated constantly. Russia ended Geran-3 production and shifted to faster jet drones specifically because Ukraine's cheap interceptors became effective. That forces another interceptor generation.\[43\] Fiber-optic FPVs (Ukraine was reportedly making 30,000–50,000 a month in spring 2026, from a lower-quality aggregator source) evade jamming but create a new fiber-spool supply dependency.
- **Volume economics in air defence.** Russia launches 350–500 Shaheds a day and aims for 1,000.\[36\] Zelensky estimated that would require about 3,000 interceptors a day. He says Ukraine can build 2,000 a day "provided there is a budget". Money and components, not designs, are the binding constraint.\[36\]
- **Supply chains.** Ukraine's FPV industry is almost fully assembled domestically but imports most components. Russia gets an estimated 80% of critical drone electronics from China. Both sides draw on the same Shenzhen supply base.
- **Integration.** The value is in battle networks (Ukraine's Delta system), training pipelines and rapid feedback loops, which Western militaries have only begun to build.

**Bottom line:** drones are cheap, quick and easy to *prototype*. They are hard to *sustain at volume under electronic warfare and export controls*. That gap is the business opportunity.

## Part 2: The Value Chain, Layer by Layer

### 2.1 China dependency in components

**Export-control timeline**
- Gallium and germanium (August 2023) and graphite (October 2023).
- Drone engines, thermal imagers, lasers and comms (September 2023, expanded September 2024).
- Seven heavy rare earths and magnets containing dysprosium or terbium (April 2025): Chinese magnet shipments fell about 75% year on year in May 2025, and fewer than a quarter of licence applications were initially approved.
- An extraterritorial rule (October 2025) requiring Chinese licences for foreign products containing 0.1% or more Chinese-origin controlled material, with licences for foreign military end users largely denied. It was partly pulled back after US–China talks, but the April 2025 controls were not suspended.
- Case-by-case licensing for drone items to the US (Announcement No. 34, 5 August 2026).\[7\]
- **Announcement No. 49** (issued 19 October, effective 18 November 2026). It covers 13 categories:
  - high-power brushless motors (≥3 kW plus voltage and speed criteria) and their ESCs;
  - carbon-composite propellers, autopilots and onboard radios;
  - drones with ranges of at least 300 km;
  - engines above 16 kW and turbojets of at least 400 N thrust;
  - autonomy technologies.
- Typical small FPV motors fall outside the motor thresholds. The rule mainly hits larger multirotors, long-range one-way attack drones and cheap cruise missiles.
- Beijing has also sanctioned specific European firms over Taiwan arms sales (seven companies in April 2026), showing it can interrupt supply company by company.

**Severity by component**

| Component | Who dominates | Recent events | Who is filling the gap | Openness |
|---|---|---|---|---|
| NdFeB magnets / motors | China (~90% REE supply, ~98% magnet manufacturing) | April 2025 curbs; European price spikes; Announcement 49 covers high-power motors | MP Materials, VAC, Noveon; iron-nitride and magnet-free designs; Ukrainian motor makers | Magnets: low for small firms (capex). Motors: medium-high |
| Battery cells | China (~85% Li-ion capacity; ~99% of LFP cells per IEA) | US bars Chinese packs; Taiwan 2027/2028 mandates; Korea 21% domestic | SES AI (Chungju plant; LOI for 2M cells to Europe), LionVolt (€31m Series A, Dec 2026), CustomCells, Lyten | High at pack/cell-partnership level |
| Thermal cores and optics | China (Raytron, HIKMICRO, Guide); Europe <0.6M a year | Ukraine localisation of thermal cameras ≤25%; germanium lenses Chinese | Project Foundation (Odd Systems + The Fourth Law, 1M sensors a year, output from 2027); Lynred, Exosens, Leonardo DRS | High (modules/optics); medium (detectors) |
| Flight controllers / ESCs / video and radio links | China | Announcement 49 on autopilots and radios for long-range drones | Orqa, Auterion, Ukrainian makers (Vyriy claims 70–80% domestic content) | Medium; crowded at FPV low end |
| Frames, props, fiber spools | China | Carbon props covered by No. 49; fiber demand surging | Ukrainian and EU workshops | Medium; low barriers, low margins |
| Cameras (EO) | China (~9 in 10 targeting optics/sensors per European Parliament estimate) | Imported in Ukraine | UDD Tech, Wild Hornets "Hornet Vision" | Medium-high |

**How much has Ukraine reduced its dependence?** Sources conflict, mainly because they measure different things:
- A Snake Island Institute and Ukrainian Council of Defense Industry report put China at 38% of the *value* of drone components imported in H1 2025.
- AP analysis of customs data found direct Chinese shipments fell from nearly 90% of imported drone parts in early 2024 to about 28% in the first eight months of 2026. Some of that reflects rerouting through third countries rather than true substitution.
- RFE/RL reported Chinese-part imports in H1 2026 had already reached 76% of the previous year's total, and that Kyiv won an exemption allowing Chinese components in EU-funded drone purchases.

**Conclusion:** Ukraine has localised assembly and some subsystems. The upstream materials layer (magnets, cells, sensor dies, germanium) remains Chinese-dependent everywhere, including in Taiwan's "sovereign" designs.

### 2.2 Semiconductors and compute

- **Edge AI.** Western drone autonomy runs largely on Nvidia Jetson. Examples include Auterion's stack, Skydio's X10, and a Scaleout Systems demo for BAE Bofors' ALMA loitering munition. Jetson modules have also turned up in Russian drones (Nvidia denies selling to Russia).
- **ITAR-free demand.** SAFE requires at least 65% European-origin components, and commentators report ReArm/EDIP and EDF treat ITAR-free status as a funding criterion. Germany's rifle-replacement tender barred ITAR components.
- **European alternatives:**
  - Airvolute's "ITAR-free" Hedgehog board, which uses an Israeli Hailo-15 chip.
  - Axelera AI (Netherlands).
  - Semidynamics (Spain, RISC-V).
  - NXP i.MX at the low end.
  - All are fabless or TSMC-dependent, so "ITAR-free" does not mean "supply-chain-free".
- **MEMS IMUs.** DARPA's May 2026 PINPOINT notice states MEMS IMU performance "has plateaued for over a decade". Low-quality market data suggests 16–24-week lead times for tactical-grade dies and 10–20% European price premiums. Evidence here is thin.

**Opportunity:** porting autonomy stacks to multiple compute targets ("compute-agnostic" software), qualifying non-US modules, and certifying ITAR-free bills of materials. Fabs are out of reach for entrants.

### 2.3 Navigation and comms resilience

- **GNSS denial is the norm, not the exception.**
  - Lithuania's regulator reported more than 1,000 aircraft a month affected in H1 2025, spoofing exceeding 3,000 incidents a month in summer 2025, and Kaliningrad jammers reaching more than 400 km.
  - A November 2026 North Sea event hit about 140 aircraft.
  - A Ukrainian defence firm says GPS is "unusable even in Kyiv because of jamming and spoofing".
- **Funded entrants in GNSS-denied navigation:**
  - Zero Industries (Toulouse): €3.2m seed, December 2026; claims a 55 km GNSS-free test flight.
  - Sightec (Israel): about US$5.5–6m, October 2026.
  - Tera AI (US): $24m.
  - SE3 (Munich), Occam Industries (London), PDKINEMATICS (Lithuania) and Six Robotics (Norway), per secondary reporting.
  - US programmes: AFRL's $49.7m award and Army NorthStar Assured PNT.
- **Anti-jam antennas (CRPA).** Russia's Geran drones carry 32-element CRPAs, mainly from China's Harxon, and Russia is preparing domestic 20-element arrays. I found no solid 2026 data on European CRPA suppliers. This looks like a genuine allied gap but is thinly evidenced.
- **Satellite dependence.**
  - Ukraine runs on Starlink (an NGO estimates over 160,000 terminals). In February 2026 Ukraine and SpaceX imposed a terminal whitelist to cut off Russian use, after which Russian drone connectivity reportedly fell sharply.
  - From 14 October 2026, terminals moving above about 160 km/h lost service. The cap returned over occupied territory from around 10 November, and who imposed it "remains in dispute" (CSIS).
  - Ukraine's commander-in-chief said units now need "two, sometimes three times as many drones per target" and that Ukraine is working with three countries on alternatives.
  - Eutelsat OneWeb is operational but lacks military-grade encryption, and its entire capacity is sold to Ukraine. IRIS² (€15.6bn, ~348 satellites) will not see first launches until 2029.

**Opportunity:** multi-bearer datalinks that fail over between satellite, mesh, cellular and relay drones; terminal-agnostic integration; and anti-jam antennas for allied makers. This is one of the clearest sovereignty gaps, and your own team's 18 December meeting notes already flag alternative satellite networks and their downstream dependencies as an area of interest.

### 2.4 Software and autonomy

- **Autopilots.** Open-source ArduPilot, PX4 and Betaflight underpin much of the ecosystem. Proprietary stacks (Auterion, Helsing, Quantum Systems) dominate funded programmes.
- **Where capital is concentrated.** Terminal guidance and "AI strike" autonomy is where venture money has gone. European defence-tech VC hit a record $7.4bn in 2026 by October (Dealroom/Resilience Media), with more than 85% in mega-rounds:
  - Helsing: $1.8bn at $18bn.
  - Quantum Systems: $1.2bn at about $8bn.
  - Stark: €500m at €3.2–3.5bn.
  - Tekever: $580m at $6.4bn.
  - Anduril: $5bn at $61bn.
- **Underserved areas:**
  - Software supply-chain security and certification (SBOMs, provenance for open-source autopilots).
  - Interoperability adapters between national command-and-control systems (Delta, NATO formats).
  - Simulation and synthetic EW training data.
  - Mission-planning tools for counter-UAS operators.
- **The real requirement is speed of update.** Ukrainian systems must be reflashed in weeks as EW changes. Western procurement and certification cycles are not built for that.

### 2.5 Propulsion and energetics (industrial level)

- **Small engines.** Announcement No. 49 now licenses Chinese turbojets of at least 400 N and engines above 16 kW. Russia's Geran-4 reportedly uses Chinese Telefly turbojets.\[43\] Allied small-engine capacity for long-range drones and low-cost cruise missiles is limited. This is a real but capital- and export-control-heavy niche.
- **Energetics:**
  - Europe produces an estimated 4,500–10,000 tonnes of nitrocellulose a year against a need near 20,000 (European Policy Centre).\[5\]
  - EU TNT production rests on Nitro-Chem in Poland, which plans to double output to 20,000 tonnes over 3–4 years.\[6\]\[44\]
  - The US produces no TNT domestically, and the destruction of a Serbian explosives plant in December 2026 further tightened supply.\[21\]
  - New capacity (Rheinmetall, Nammo, CSG, Estonia's RDX plant in 2028) arrives over 2026–2028.\[6\]\[11\]\[21\]\[45\]
  - This layer is not suitable for a small entrant beyond adjacent services (process automation, safety engineering, logistics).

### 2.6 Counter-UAS

**Demand signals**
- Copenhagen (about 4 hours on 22 September 2025; police later could neither prove nor deny drones were present).\[4\]
- Munich (2–3 October 2025, affecting about 3,000 and then 6,500 passengers).\[4\]
- Brussels, Liège and Luxembourg (19 diversions, September 2026).\[4\]\[46\]
- Leipzig/Halle (August 2026): an explosive-laden drone reached the apron, reportedly missed by the airport's anti-drone system.\[4\]
- The IISS counted 144 incursions over European airports and military sites since August 2024.\[20\]
- NATO Secretary General Rutte said at the July 2026 Ankara summit's Defence Industry Forum that "over 40 billion dollars will be invested in counter-drone capabilities over the next five years".

**Military supply** is consolidating around primes (Kongsberg, Rheinmetall, Saab) and well-funded interceptor startups (Tytan: €30m Series A co-led by the NATO Innovation Fund; Alpine Eagle).\[12\] Ukrainian interceptors (Sting, Skyfall's P1-Sun at about $3,000, which downed more than 3,000 Shaheds in 2026) set the cost benchmark.

**Civil supply is the gap.** Airports, energy, ports and prisons need detection, classification, sensor fusion and lawful-response workflows. Jamming and kinetic options are legally restricted to state actors, and the Leipzig case shows existing systems miss real threats. This market is fragmented, procurement is by operators rather than ministries, and products are dual-use.

### 2.7 Manufacturing and scale

- **Europe and the US lag Ukraine on scale.** Quantum Systems produced up to about 4,000 drones a year before its 2026 round. European Build with Ukraine sites together target roughly 22,000 drones a year (Geopol Report estimate).\[13\] Ukraine targets millions, and Russia makes about 10,000 strike drones and decoys a month (HUR).
- **US scale constraint.** Gauntlet I component shortages show that scale depends on suppliers, not assembly lines.\[33\]

**Opportunity:** design-for-manufacture consulting, automated test stations, harness and PCB contract manufacturing with traceable China-free content, and quality systems. All of these let funded drone makers hit volume without building every capability in-house.

### 2.8 Testing, validation and training

- **Testing.** Combat feedback is Ukraine's unique asset, accessed via Brave1, "Test in Ukraine" and joint ventures. Ukraine's domestic production covers about 50% of its needs, and it could export up to €1.8bn of arms in 2026 (EU ISS estimate).\[19\] Western makers lack realistic EW test environments at home.
- **Training.** Ukrainian instructors are training units in a growing list of countries.\[47\] Korea alone plans to train hundreds of thousands of drone operators.\[29\]

**Gaps:** EW-realistic ranges, independent T&E and certification houses, simulator and training-as-a-service offerings, and NDAA/"non-red" component verification. Taiwan's procurement fraud cases show buyers need trusted audit.\[25\]

### 2.9 Procurement, regulation and financing

- **Fragmentation.** National procurement remains fragmented despite SAFE's push for joint buys.
- **Ukrainian exports are bottlenecked:**
  - Ukraine's "Fast Track" export mechanism had issued no permits by November–December 2026.\[48\]
  - About 95% of approved export permits went to state-owned enterprises, although private firms hold roughly 70% of capacity.\[48\]
  - Drone Deal arrangements carry a 20–30% levy\[48\] to a state defence fund.
- **Capital is concentrated.** Late-stage capital is abundant for platform leaders. Seed and Series A capital for component, materials and manufacturing firms is scarcer, judging by round sizes (LionVolt €31m;\[49\] Zero Industries €3.2m). Commentators note American investors now outspend Europeans in European defence tech, which complicates "sovereignty".

### 2.10 Other domains

Maritime drones and unmanned ground vehicles are scaling fast:
- Kraken (UK) uncrewed surface vessels are series-produced by Rheinmetall.\[50\]
- Thales agreed to acquire Exail for about €3.9bn.\[50\]
- Ukraine–Denmark joint ventures cover unmanned ground vehicles (the "Ravlyk" family).\[18\]
- Ukraine has launched interceptors from uncrewed surface vessels.\[38\]

These domains share the same component dependencies (batteries, motors, sensors, comms).

## Summary Table of Gaps

| Layer | Dominant supplier / dependency | Severity | Who is addressing it | How open | Best-suited entrant |
|---|---|---|---|---|---|
| Thermal sensors and IR optics | China; Europe <0.6M a year vs ~4M Ukrainian need | Critical | Project Foundation, Lynred, Exosens, Leonardo DRS | **High** | Optics/camera-module maker; EU/US/Taiwan/Japan/Korea-based |
| Battery cells and packs | China (85–99%) | Critical | SES AI, LionVolt, CustomCells, Lyten, Taiwan cells | **High** | Pack integrator; cell partner; Korea/Japan/EU/US |
| Motors and magnets | China (~98% magnets) | Critical | MP Materials, VAC, Noveon; Ukrainian motor makers | Medium (motors high; magnets low) | Electromechanical maker; magnet-free motor R&D |
| Civil-infrastructure counter-UAS | Fragmented; military primes | High | Primes and interceptor startups (military focus) | **High** | Software/integration/services; any allied country |
| GNSS-denied navigation and anti-jam antennas | US/Israel/China (CRPA) | High | Zero Industries, Sightec, SE3, Tera AI | **High** (CRPA especially) | RF/hardware and vision-software firms |
| Sovereign/multi-path datalinks | Starlink (US) | High | OneWeb, IRIS² (2029+), Ukrainian workarounds | **High** at integration layer | Comms/software integrator |
| Edge compute / ITAR-free BOMs | Nvidia/TSMC | Medium-high | Airvolute, Axelera, Semidynamics | Medium | Software portability; compliance services |
| Autopilot/autonomy software | Open source plus funded leaders | Medium | Auterion, Helsing, Quantum, Shield AI | **Crowded** | Only niche plays (security, certification, interop) |
| Airframes / FPV assembly | Ukraine, China; hundreds of EU startups | Low (commoditised) | ~500 Ukrainian makers, Orqa, Stark | **Crowded** | Avoid unless co-producing |
| Small turbojets and engines | China, few Western firms | High | Limited | Medium (capex, export controls) | Established aero-engine SMEs only |
| Energetics | Few EU plants | Critical | Rheinmetall, Nammo, Nitro-Chem, CSG | Low for entrants | Process/safety services only |
| Test, evaluation and certification | Ukraine (combat), national ranges | High | Brave1, national agencies | **High** | Services firms; range operators |
| Manufacturing scale-up / contract manufacturing | Ukraine, China | High | Hadrian (US), JVs | **High** | Contract manufacturers; tooling/automation |
| Training and simulation | Ukrainian instructors; ad hoc | Medium-high | National programmes | High | Training/sim companies |

## Part 3: Country Snapshots: Builds, Dependencies, Unmet Needs

**Frontline, urgent buyers**
- **Ukraine.** *Builds:* FPVs, interceptors, long-range strike drones, maritime drones, UGVs, at a world-leading scale of 7M+ targeted in 2026. *Depends on:* Chinese components (magnets, cells, thermal cores, electronics), Starlink and Western financing. *Unmet needs:* funding for interceptor volume, sovereign comms, thermal sensors and export liberalisation. *Best entry:* Build with Ukraine joint ventures, component supply, financing.
- **Poland and the Baltics.** *Build:* growing domestic industry (PGZ), with large SAFE money. *Depend on:* foreign primes for counter-UAS and on imported components (Poland buys Taiwanese parts). *Unmet needs:* layered counter-UAS for the Eastern Flank Watch, energetics (Estonia's RDX in 2028) and rapid procurement. *Best entry:* subcontracting to SAFE-funded programmes; counter-UAS integration.
- **Taiwan.** *Builds:* a rapidly growing industry (exports up roughly 35-fold in 2025).\[1\] *Depends on:* Chinese parts, despite "non-red" mandates, and on US/French chips that double costs.\[24\] *Unmet needs:* verified China-free cells, motors and engines, and trusted audit. *Best entry:* component supply from Japan, Korea, the US or Europe; verification services.

**Larger, slower buyers**
- **Germany.** *Builds:* strongest drone-startup cluster and growing Bundeswehr contracts. *Depends on:* Chinese magnets and cells, Nvidia compute. *Unmet needs:* production scale, counter-UAS at critical infrastructure (Munich, Leipzig) and component sovereignty.
- **UK.** *Builds:* co-production of Ukrainian systems (Octopus, LYRA). *Depends on:* imported nitrocellulose (no domestic capacity)\[51\] and components. *Unmet needs:* energetics, volume manufacturing.
- **France.** *Builds:* strong primes and emerging drone/AI firms. My evidence on drone-specific gaps there is thin.
- **Japan.** *Builds:* the SHIELD programme. *Depends on:* Chinese control and guidance components. *Unmet needs:* manufacturing infrastructure, combat-tested doctrine.\[26\]
- **South Korea.** *Builds:* mass training programme with a no-China rule. *Depends on:* Chinese parts (70%+ of firms) and imported batteries (79%).\[29\] *Unmet needs:* domestic cells and motors. Korea is also a potential *supplier* of NDAA-compliant cells (SES AI's Chungju plant).\[2\]
- **India.** *Builds:* domestic assembly behind an import ban. *Depends on:* China/Taiwan propulsion and electronics. *Unmet needs:* component localisation (40% target by FY2027-28).\[28\]
- **United States.** *Builds:* Drone Dominance volume buys and SkyFoundry. *Depends on:* Chinese components (shortages delayed deliveries).\[33\] *Unmet needs:* compliant motors, cells, magnets at price points of $3,000–$5,000 per drone.\[34\]

## Part 4: Opportunity Assessment

### Ranking for a new or small entrant

| Rank | Gap | Why it is attractive | Main barrier |
|---|---|---|---|
| 1 | **Counter-UAS for civil and critical infrastructure** (detection, fusion software, integration, managed service) | Proven, durable, peacetime demand; dual-use; buyers reachable (airports, utilities); not dependent on Ukraine war | Legal limits on effectors; integration with authorities |
| 2 | **Thermal camera modules and IR optics** (non-Chinese, cost-down) | Largest documented supply-demand gap; military and civil (industrial, security, automotive) markets | Detector supply until 2027+; germanium supply |
| 3 | **China-free battery packs/cells for drones** | Regulatory pull (US framework, Taiwan 2027/28, Korea); dual-use (robotics, eVTOL) | Cell supply; 40–50% materials cost premium (DSET) |
| 4 | **GNSS-denied navigation modules and anti-jam antennas** | Universal requirement; civil aviation/maritime spillover; CRPA gap | Export controls on anti-jam tech; competition growing |
| 5 | **Resilient multi-bearer datalinks / satellite-agnostic integration** | Starlink policy risk is now explicit; IRIS² is years away | Spectrum regulation; incumbent radio makers |
| 6 | **Test, evaluation, certification and supply-chain verification** | Every buyer needs NDAA/"non-red"/ITAR-free proof; low capex; fast revenue | Requires credibility and security clearances |
| 7 | **Production engineering, tooling and traceable contract manufacturing** | Funded drone makers need volume now; lower technology risk | Thin margins; customer concentration |
| 8 | **Motors** (with magnet-light or magnet-free designs) | Critical dependency; Announcement 49 hits high-power motors | Magnet supply; scale economics vs Shenzhen |
| 9 | **Training and simulation** | Huge operator pipelines (Korea, NATO); dual-use | Fragmented, often in-house buyers |
| Avoid/late | Airframes, FPV assembly, strike autonomy, energetics, small turbojets | Crowded, or capital- and regulation-heavy | |

### Dual-use angles that lower risk

- Thermal modules: industrial inspection, firefighting, security.
- Batteries: robotics, e-mobility, eVTOL.
- GNSS-resilient navigation: aviation, shipping, agriculture.
- Counter-UAS: airports, stadiums, prisons, energy.
- T&E and certification: commercial drone regulation.

Dual-use products also ease the bank and ESG financing barriers that pure weapons makers face.

### Entry routes

- **Co-production with Ukrainian firms** under Build with Ukraine and the EU–Ukraine Drone Deal (Germany, Denmark, UK, Netherlands models). This gives combat feedback and SAFE/EU-loan eligibility. Watch the 20–30% Ukrainian levy and the slow export licensing.\[48\]
- **Component supply to funded drone makers.** Helsing, Quantum, Stark, Tekever and Ukrainian makers all need second sources.
- **EU/NATO instruments:** EDF calls (e.g. the €90m and €80m counter-UAS calls), EDIP production-scaling calls, NATO DIANA, the NATO Innovation Fund (€1bn+), and national innovation agencies.
- **Subcontracting to primes** on SAFE-funded programmes (e.g. Poland's SAN with Kongsberg/PGZ).
- **US market:** the Drone Dominance supply chain (compliant components) and DIU's commercial solutions openings. For EU firms, expect Buy American and ITAR friction.

### How location changes feasibility

- **US-based entrants.** Advantages: access to Drone Dominance and the DIU. Constraints: ITAR/EAR controls on export to allies, and products may be penalised in SAFE/EDF ("ITAR-free" preference, 35% non-EU cap). A European subsidiary is often needed.
- **EU/UK-based entrants.** Best placed for SAFE, EDF and EDIP. UK firms access EU programmes on more limited terms (my sourcing here is thin). Both can sell to Ukraine and Taiwan, though Taiwan sales risk Chinese company-specific sanctions.
- **Allied Asia (Japan, Korea, Taiwan).** Strong in cells, sensors and electronics. A natural "non-Chinese" supplier to Europe and the US, but must navigate local-content rules abroad.
- **Non-aligned entrants.** Face the steepest barriers: exclusion from SAFE content counts, NDAA lists, and reputational screening.

### Risks and counterarguments

1. **A ceasefire or settlement in Ukraine.** Holiday ceasefires were agreed for late December 2026–January 2027, and Zelensky is pushing to extend them.\[9\]\[52\] A durable peace would cut Ukrainian volume demand and release Ukrainian capacity into export markets, flooding them with cheap, combat-proven products. European rearmament (5% target, SAFE, Eastern Flank Watch to 2028–2036) and civil counter-UAS demand would persist. Favour gaps that survive peace.
2. **Obsolescence.** Russia's switch to jet drones shows product lifecycles measured in months. Favour components and services over complete systems.
3. **Chinese price competition.** Chinese suppliers can cut prices or ease licences selectively. Non-Chinese parts cost 30–100%+ more, and customers pay at most a ~30% premium (per a Taiwanese researcher).\[24\] Regulatory mandates, not price, are what protect you.
4. **Protectionism.** SAFE's 65% European content rule, Buy American, Taiwan's "non-red" rules and India's import ban can exclude outsiders. Local partnerships are often mandatory.
5. **Compliance burden.** This includes ITAR/EAR, Chinese extraterritorial rules (0.1% content), Ukrainian export licences, and verification of component origin (Taiwan's fraud cases).
6. **Ethics and reputation.** Autonomy in lethal systems, and civilian harm from strikes, carry risk. Dual-use and defensive products (counter-UAS, navigation, sensors) carry less.
7. **Consolidation.** Mega-funded incumbents and primes (e.g. Thales buying Exail) can vertically integrate your niche. Aim to be acquired, or become an indispensable multi-customer supplier.

## Caveats

- Many 2026 figures come from Ukrainian officials, company claims or trade aggregators. Examples: Russian production estimates from Ukrainian intelligence; interceptor kill counts from manufacturers; Zelensky's production claims. Treat them as directional.
- Ukraine's drone production figures conflict (3M vs 4M in 2025; 7M vs 10M in 2026). So do China-dependency shares (38% by value vs 28% direct shipments).
- The Starlink speed-cap episode is disputed as to who imposed it.
- The IRIS² 2029 date is first launch, not service.
- My evidence for Turkey, the Gulf, Australia, Canada, France, Italy and Spain is thin.
- Projections (EDDI "initial capacity" by end-2026, Project Foundation output in 2027, LionVolt cells in early 2027) are plans, not delivered capacity.

## Questions to Answer About Yourselves

1. **Where are you incorporated and where are your engineers?** This decides SAFE/EDF eligibility, ITAR exposure and access to Ukrainian co-production.
2. **What can you already build or do?** Hardware (RF, optics, electromechanical, cells), software (navigation, fusion, security), manufacturing, or services (T&E, training, compliance).
3. **How much capital can you deploy, and over what horizon?** Under €5m points to services, software and integration. €20–50m opens modules and packs. €100m+ is needed for fabs, magnets or energetics.
4. **What is your risk appetite on lethality and reputation?** Defensive and dual-use only, or willing to supply strike systems?
5. **Who are your reachable customers today?** Ministries, primes, drone startups, airports and utilities, or Ukrainian firms?
6. **Can you obtain security clearances and export licences, and do you have compliance capacity?**
7. **Would your business survive a Ukraine ceasefire in 2027?** If not, re-weight toward civil counter-UAS, sensors and navigation.

## Sources

1. [Powering Resistance: Opportunities and Challenges in Localizing Taiwan’s Drone Battery Supply Chain - Research Institute for Democracy, Society and Emerging Technology](https://dset.tw/en/research/492-2/)
2. [UAV Battery Market Size, Share & Forecast 2036](https://www.transparencymarketresearch.com/uav-battery-market.html)
3. [Counter-UAS in Europe: market, programmes and industrial base (2026) — DFM](https://platform.defencefinancemonitor.com/briefings/counter-uas-europe)
4. [Closed on a Sighting: Why Airports Close on Drone Sightings](https://osint.drosonic.com/assessments/airport-drone-detection-gap.html)
5. [Munitions Production Race: 2026 trend briefing](https://www.311institute.com/starburst-centre/trend/munitions-and-explosives-shortages-driving-production-race/)
6. [The Powder Gap: Western Munitions Supply Chain Crisis](https://www.ces-intelligence.com/analysis/powder-gap-western-munitions-supply-chain-2026)
7. [Drone Components Market Size, Share, Trends, and Industry Analysis - Global Forecast, 2026-2036](https://uk.finance.yahoo.com/news/drone-components-market-size-share-160900131.html)
8. [China tightens drone export controls, raising supply chain risks for the US, Europe, and Ukraine](https://www.armyrecognition.com/news/army-news/2026/china-tightens-drone-export-controls-raising-supply-chain-risks-for-the-us-europe-and-ukraine)
9. [Russia, Ukraine agree to 3 holiday ceasefires covering Christmas and New Year - Türkiye Today](https://www.turkiyetoday.com/world/russia-ukraine-agree-to-3-holiday-ceasefires-covering-christmas-and-new-year-3234552)
10. [Putin Agrees to Ceasefires That Skip Ukraine’s Christmas Hours After Russian Drones Kill 27 on Buses \* The Gateway Pundit \* by Antonio Graceffo](https://www.thegatewaypundit.com/2026/12/putin-agrees-ceasefires-that-skip-ukraines-christmas-hours/)
11. [Europe's TNT Shortage: New Plants Target Military Explosives Gap](https://thedefensewatch.com/global-news/europe-tnt-production-ammunition-supply/)
12. [EU Drone Wall and Eastern Flank Watch Explained (2026)](https://www.europedefencetech.com/news/eu-drone-wall-eastern-flank-watch)
13. [Ukrainian Drone Co-Production in Europe — Geopol Report](https://www.geopolreport.com/reports/ukrainian-drone-co-production-in-europe)
14. [Aerospace industry in Taiwan](https://en.wikipedia.org/wiki/Aerospace_industry_in_Taiwan)
15. [180 partnerships and now British factories: why Europe wants to build Ukraine’s strike drones](https://oskarhallgrimsson.substack.com/p/180-partnerships-and-now-british)
16. [Inside the Secret Munich Factory Producing 10,000 Ukrainian Drones a Year](https://dronexl.co/2026/03/02/secret-munich-factory-ukrainian-drones/)
17. [Build with Ukraine: Kyiv’s new approach to defence industrial cooperation with European partners](https://www.osw.waw.pl/en/publikacje/osw-commentary/2026-04-27/build-ukraine-kyivs-new-approach-to-defence-industrial)
18. [The Militarization of Europe - Denmark/Ukraine](https://international-reporters.com/news/western-world/nato/the-militarization-of-europe-denmark-ukraine/)
19. [Building together: How Europe and Ukraine should deepen their defence industrial partnership](https://www.iss.europa.eu/publications/briefs/building-together-how-europe-and-ukraine-should-deepen-their-defence-industrial)
20. [Russian Drone and Missile Incursions into NATO Territory: The Running Record](https://www.grosswald.org/russian-drone-and-missile-incursions-nato-territory/)
21. [The destruction of a Serbian explosives plant leaves U.S. and European military supply chains more vulnerable as Russia’s hybrid warfare gets bolder](https://fortune.com/2026/12/13/us-european-military-supply-chains-defense-industrial-base-serbia-explosives-plant-russia-sobotage-hybrid-war/)
22. [Taiwan Breaks Ground on \$217M Drone Park to Build a ‘Non-Red’ Supply Chain - TechRepublic](https://www.techrepublic.com/article/news-drone-industrial-park-apac-taiwan/)
23. [Drone Components Market - Global Opportunity Analysis and Industry Forecast (2026–2036)](https://www.meticulousresearch.com/product/drone-components-market-6998)
24. [Why Do Taiwanese Drone Exports Still Rely on China's "Pink Supply Chain"?｜Industry｜2026-08-31｜CommonWealth Magazine Vol.856](https://english.cw.com.tw/article/article.action?id=4971)
25. [Taiwan’s China-Free Supply Chain for Drones Has a Verification Problem - Domino Theory](https://dominotheory.com/taiwans-china-free-supply-chain-for-drones-has-a-verification-problem/)
26. [Japan’s drone ambitions face multiple impediments - Asian Military Review](https://www.asianmilitaryreview.com/2026/07/japans-drone-ambitions-face-multiple-impediments-foc/)
27. [Weekly INDOPACOM Containment SITREP: September 5 to 19, 2026 - Ronin's Grips](https://blog.roninsgrips.com/weekly-indopacom-containment-sitrep-september-5-to-19-2026/)
28. [Where Taiwan's Drone Demand Opportunity Comes From Next](https://www.taiwandrones.com/news/taiwan-drone-demand-beyond-ukraine-us-india-japan-korea)
29. [Chinese Parts Slow Korea's Push to Train 500,000 Drone Soldiers - Seoul Economic Daily](https://en.sedaily.com/politics/2026/11/14/chinese-parts-slow-koreas-push-to-train-500000-drone)
30. [Production Linked Incentive schemes in India](https://en.wikipedia.org/wiki/Production_Linked_Incentive_schemes_in_India)
31. [DIU for Drone Companies in 2026 · Dronehub](https://dronehub.ai/blog/diu-for-drone-companies-2026)
32. [Drone Dominance Program: Essential Guide to the Pentagon’s 200,000-Drone Push](https://www.droneranker.com/pentagon-drone-dominance-program-explained/)
33. [Drone Dominance Program: Gauntlets, Costs, Deliveries](https://drone-warfare.com/research/drone-dominance-program/)
34. [Drone Dominance Industry Insights: The Companies, the Orders and the Supply Chain Rules](https://govcondash.ai/blog/35_drone-dominance-program-industry-insight)
35. [Ukraine’s Interceptor Elite: Meet the 5 Drones Reshaping Global Air Defense](https://dronexl.co/2026/03/22/ukraines-interceptor-5-drones-air-defense/)
36. [Zelenskyy Says Ukraine Can Build 2,000 Interceptor Drones A Day, But Only With The Money To Do It](https://dronexl.co/2026/03/29/zelenskyy-ukraine-2000-interceptor-drones-per-day-budget/)
37. [Wild Hornets](https://en.wikipedia.org/wiki/Wild_Hornets)
38. [Sting (drone)](<https://en.wikipedia.org/wiki/Sting_(drone)>)
39. [Inside Ukraine's \$1,000 Interceptor Drones Replacing \$4M Patriot Missiles — UNITED24 Media](https://united24media.com/defense-tech/what-is-ukraines-interceptor-one-of-the-worlds-most-in-demand-drones-17055)
40. [Shahed drones](https://en.wikipedia.org/wiki/Shahed_drones)
41. [Fire Point FP-1](https://en.wikipedia.org/wiki/Fire_Point_FP-1)
42. [Russia’s Weapons Production: How Many Tanks, Missiles and Drones Does It Build?](https://defenseandtech.com/russia-weapons-production-tanks-missiles-drones/)
43. [Russia builds 3,000 jet drones monthly to counter Ukrainian interceptors, HUR says](https://euromaidanpress.com/2026/08/12/russia-geran-drones-production/)
44. [Europe’s Ammunition Race: The Chemical Bottleneck](https://responsiblepublicaffairs.com/europes-ammunition-race-has-a-chemical-bottleneck/)
45. [EXCLUSIVE REPORT - Europe’s Explosives Crisis 2025: Rheinmetall’s Expansion and EU Artillery Shell Commitments Amid Ukraine Defense Challenges - https://debuglies.com](https://debuglies.com/2025/03/21/exclusive-report-europes-explosives-crisis-2025-rheinmetalls-expansion-and-eu-artillery-shell-commitments-amid-ukraine-defense-challenges/)
46. [Drone incursions force Europe to rethink the security of critical infrastructure - CIJ.World](https://cij.world/drone-incursions-force-europe-to-rethink-the-security-of-critical-infrastructure/)
47. [Europe's New Drone Front Line: 9 Kinds of Counter-Drone Kit](https://drava.shop/blogs/military/europes-new-drone-front-line-9-kinds-of-counter-drone-kit-and-how-it-is-transported)
48. [How the Drone Deal Program Works and Why "Fast Track" for Ukraine's Defense Industry Is Not Effective](https://defpulse.news/en/how-the-drone-deal-program-works-and-why-fast-track-for-ukraines-defense-industry-is-not-effective/)
49. [LionVolt raises €31 million to power Europe's battery independence - LionVolt](https://lionvolt.com/news/lionvolt-raises-e31-million-to-power-europes-battery-independence/)
50. [War Drones, 2026: EU and worldwide landscape](https://m-ric.com/blog/european-drone-landscape/)
51. [Running on empty: the chemical shortage undermining European defence](https://www.epc.eu/publication/running-on-empty-the-chemical-shortage-undermining-european-defence/)
52. [Zelenskyy discusses with Trump possibility of extending ceasefire beyond holidays](https://en.interfax.com.ua/news/general/1254786.html)
