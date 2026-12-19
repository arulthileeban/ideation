# Non-visual alternatives to GNSS for PNT, and who sells them (state as of 2026-12-19)

Scope: magnetic anomaly navigation (MagNav), LEO-satellite PNT, terrestrial and signals-of-opportunity (SoOP) positioning, eLoran, celestial navigation, quantum inertial sensors and clocks, and multi-source fusion software. Camera-based navigation is out of scope; other notes cover it.

Labels used on every finding:
- **[Co]**: company claim, including press releases relayed by trade press.
- **[Ind]**: independent reporting or analysis.
- **[Gov]**: government or programme source.
- **[Acad]**: academic or research-lab source.
- **[Est]**: my own estimate or inference. Not a sourced fact.

Dates are publication dates as shown in the source or its URL. "Date n/c" means I could not confirm the date.

Research limits: the Iridium spec pages and fact-sheet PDF returned HTTP 403. The AIN articles on Q-CTRL and Honeywell returned only their opening text (paywall or empty page). I found no public price for any product covered here.

---

## Q1. Each modality and company: maturity, accuracy, hardware, SWaP, price, funding, contracts, customers

### Takeaway
MagNav is the most advanced non-visual alternative to GNSS for aircraft. Three groups lead it:
- SandboxAQ: software-first.
- Q-CTRL: quantum sensor plus software.
- Honeywell: prime contractor for the DIU MagNav prototype.

All three have flight trials, including a 4h23m GPS-free Honeywell/DIU flight in 2026. None has a disclosed production fielding or a published absolute accuracy figure from 2026.

The other modalities stand as follows:
- **LEO PNT:** heavily funded (Xona has raised $570M in total), but no service is live. Xona's beta starts in early 2027, and TrustPoint is still at testbed stage.
- **Iridium PNT:** the only commercially available LEO PNT product, as an ASIC since July 2026.
- **Terrestrial (eLoran, NextNav):** driven by national infrastructure policy, with the UK furthest ahead. NextNav is stuck in an FCC rulemaking.
- **Quantum inertial sensors and clocks:** flight and undersea demonstrations so far. Honeywell says quantum IMUs are still too large for airborne use.

### Summary table (details and sources in the findings below)

| Modality | Lead commercial players | Maturity (Dec 2026) | Best published accuracy | Hardware needed | Funding and contracts (examples) |
|---|---|---|---|---|---|
| Magnetic anomaly nav | SandboxAQ AQNav; Q-CTRL Ironstone Opal; Honeywell (DIU MagNav) | Flight and sea trials; Q-CTRL claims airworthiness qualification | Relative only: RNP 2 met 100% (SandboxAQ, 2025); "up to 111x" vs high-end INS (Q-CTRL); "89% better" than conventional backup (DIU/Honeywell, 2026) | Magnetometer(s), INS, magnetic anomaly map; SandboxAQ says it runs on existing onboard computers | Q-CTRL: DARPA RoQS ~US$24.4M (2025), $290M Series C (Nov 2026). SandboxAQ: USAF SBIR 2B TACFI, DIU TQS. Honeywell: two DIU contracts (Jul 2025) |
| LEO dedicated PNT | Xona (Pulsar, L-band); TrustPoint (C-band) | Xona: 6 sats launched Oct 2026, beta early 2027. TrustPoint: 3 demo sats, 4-sat testbed funded | Xona claims cm-level (with corrections); no independent data | New or upgraded GNSS-style receiver. Xona says firmware on existing receivers | Xona: $250M Series D at $2.45B (Oct 2026), $570M total. TrustPoint: $1.9M SBIR II, $4M SpaceWERX TACFI |
| LEO existing comms constellation | Iridium PNT (ex-Satelles STL) | Commercially available ASIC (Jul 2026) | Not obtained (spec pages blocked) | 8x8 mm ASIC plus Iridium antenna | Satelles acquired for $115M (2024); >150 organisations expressed demand |
| LEO SoOP (Starlink/OneWeb) | Research only (Ohio State ASPIN lab, UT Austin RNL) | Lab and flight experiments; Starlink withdrew its "Starlink PNT" service | Research-grade; drone demo over 500 m | Software-defined radio plus algorithms | Academic and government grants |
| Terrestrial beacons | NextNav (900 MHz); Locata | NextNav: FCC NPRM stage. Locata: fielded at White Sands (test range) | DOT 2021: NextNav met all applicable scenarios | Dedicated receiver and ground network | NextNav public (Nasdaq: NN); Locata: 9 US federal awards to Apr 2025 |
| eLoran | UK (Team Elaris/QinetiQ, national system); Korea (3 transmitters) | UK: £6M MoD concept (May 2026), national IOC 2028. Korea: operational testbed, expansion reported Dec 2026 | Not obtained | Large LF transmitters; LF receive antenna | UK MoD £6M; DSIT national procurement FY26/27 |
| Cellular / 5G SoOP | Research (UC Irvine / OSU) | Research flight tests, including a 2019 jamming event | Meter-level ground, sub-meter low-altitude UAV (LTE) | SDR plus algorithms | Grants |
| Celestial | Sodern (Astradia) | Commercial star tracker; position mode in development | Target "100 m class" (Sodern); UniSA night-only ~4 km | Star tracker camera plus INS | n/a |
| Quantum inertial and clocks | AOSense, IonQ (Vector Atomic), Infleqtion, Q-CTRL | Flight demos (Boeing/AOSense 2025, Honeywell/Vector Atomic 2026); UUV clock demo (Infleqtion 2025) | Not published | Atom-interferometer IMU or optical clock; quantum IMUs "too large for airborne use" (Honeywell, 2026) | DIU TQS OTAs; APFIT $11M each to Infleqtion and Vector Atomic |
| Fusion and "PNT OS" | pntOS/ASPN (US gov-owned; IS4S support); Honeywell HANA; QinetiQ; TNO TOPS | pntOS is open/free with paid support; HANA demonstrated at Army APEX | n/a | Software | Gov-funded |

### Cited findings: Magnetic anomaly navigation (MagNav)

**SandboxAQ: AQNav**
- **Sept 2026 drone flight test [Co].** AQNav flew on Northrop Grumman's Lumberjack, a Group 3 attritable one-way-attack drone. It is described as the first reported operational flight test of a MagNav payload on an expendable, attritable drone. — [The Quantum Insider, 2026-09-09](https://thequantuminsider.com/2026/09/09/sandboxaq-tests-gps-free-navigation-on-northrop-grumman-drone/)
- **Software-first architecture [Co].**
  - AQNav runs on the drone's existing onboard computers with no extra processing hardware.
  - It processes sensor data in real time using physics-based models and supports open-architecture interfaces.
  - SandboxAQ says installation took under an hour.
  - OEMs can choose a full-stack, performance-optimised build or a software-only version for existing architectures.
  - Source: [The Quantum Insider, 2026-09-09](https://thequantuminsider.com/2026/09/09/sandboxaq-tests-gps-free-navigation-on-northrop-grumman-drone/)
- **What the Lumberjack article leaves out [Ind].** It gives no accuracy results, magnetometer vendor or type, map source, SWaP or price. It says only that the system "is being evaluated against defense-relevant use cases." — [The Quantum Insider, 2026-09-09](https://thequantuminsider.com/2026/09/09/sandboxaq-tests-gps-free-navigation-on-northrop-grumman-drone/)
- **Military customers and programmes [Co].**
  - SandboxAQ has worked with the US Air Force for more than three years.
  - It has flight-tested on C-17 and C-130J aircraft and in three large military exercises.
  - Selected for the NATO DIANA 2025 cohort.
  - Flight partners since 2023 include Airbus and Boeing.
  - Source: [The Quantum Insider, 2026-09-09](https://thequantuminsider.com/2026/09/09/sandboxaq-tests-gps-free-navigation-on-northrop-grumman-drone/)
- **DIU programme [Co/Gov].** SandboxAQ joined DIU's Transition of Quantum Sensing (TQS) programme for MagNav on autonomous military platforms. — [The Quantum Insider, 2025-11-18](https://thequantuminsider.com/2025/11/18/sandboxaq-diu-magnetic-navigation-program/); [GPS World, date n/c](https://www.gpsworld.com/sandboxaq-defense-innovation-unit-advance-quantum-navigation-for-gps-denied-operations/)
- **Air Force funding [Co].** The US Air Force extended its contract with a SBIR Phase 2B Tactical Funding Increase (TACFI). — [iConnect007, date n/c](https://iconnect007.com/article/141942/us-air-force-extends-contract-with-sandboxaq-to-further-develop-aqnav-technology-to-address-gps-jamming-and-spoofing/141939/aep)
- **Civil aviation trial with Airbus Acubed [Co].**
  - Flight tests on a Beechcraft Baron 58 using publicly available magnetic maps.
  - Reported as meeting RNP 2 (3,704 m) 100% of the time.
  - Source: [SandboxAQ post / The Quantum Insider, 2025-07-16](https://thequantuminsider.com/2025/07/16/sandboxaq-and-acubed-achieve-progress-in-magnetic-navigation/); [Acubed blog](https://acubed.airbus.com/blog/quantum/magnetic-navigation-at-scale-advancing-resilient-flight-through-quantum-sensing/)
- **Deployment model [Co].** SandboxAQ evaluates the customer's existing navigation setup, integrates the software, and advises on any hardware needed. — [SandboxAQ AQNav page, date n/c](https://sandboxaq.com/aqnav)

**Q-CTRL: Ironstone Opal**
- **DARPA RoQS awards [Gov/Ind].** Q-CTRL won two awards worth A$38M (US$24.4M) under DARPA's Robust Quantum Sensors programme, with Lockheed Martin as a subcontractor on one. — [The Quantum Insider, 2025-08-27](https://thequantuminsider.com/2025/08/27/darpa-selects-q-ctrl-to-develop-next-generation-quantum-sensors-for-navigation-on-advanced-defense-platforms/); [Defence Connect, 2025](https://www.defenceconnect.com.au/industry/16737-q-ctrl-secures-two-contracts-with-darpa-robust-quantum-sensors-program)
- **Accuracy claim [Co].** "Up to 111x" better positioning accuracy than a high-end INS without GPS. This is a company figure from its 2024–25 field trials. I could not pin it to a specific primary page in this round. — cited in coverage of [DARPA selection, 2025-08-27](https://thequantuminsider.com/2025/08/27/darpa-selects-q-ctrl-to-develop-next-generation-quantum-sensors-for-navigation-on-advanced-defense-platforms/)
- **Series C [Ind].** Q-CTRL raised $290M led by Salesforce Ventures, at a valuation above $1B. — [SiliconANGLE, 2026-11-12](https://siliconangle.com/2026/11/12/quantum-sensor-and-software-maker-q-ctrl-raises-290m-in-funding/)
- **Maritime trials [Ind].** Q-CTRL is trialling MagNav at sea in the Pacific. It was earlier validated aboard the Royal Australian Navy vessel MV Sycamore. — [Janes, date n/c](https://www.janes.com/defence-intelligence-insights/defence-news/land/q-ctrl-moves-quantum-magnetic-navigation-trials-from-air-to-sea)
- **Airbus and Lockheed Martin [Ind, relaying Co].** Both are partners. Q-CTRL says it aims to be in "every Airbus aircraft". — [AIN, 2026-07-18](https://backend.ainonline.com/aviation-news/aerospace/2026-07-18/q-ctrl-eyes-multiple-markets-quantum-navigation-system) (article body not retrievable; from search snippet)
- **Airworthiness claim [Co, via Ind].** Q-CTRL claims Ironstone Opal is the first quantum-navigation system to reach airworthiness qualification as a GPS backup. It also claims a working MagNav demo in 2024. — [Leeham News, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/)

**Honeywell and DIU: MagNav prototype**
- **GPS-free flight [Ind, relaying Gov].**
  - Embraer 170 test aircraft flew 4h23m over the Pacific with no GPS, from Paine Field (Everett) to the Gulf of Alaska and back.
  - Pilots used standard tablets rather than installed avionics.
  - Source: [Leeham News, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/)
- **Accuracy [Gov claim].** DIU says position accuracy was 89% better than conventional backup navigation. No absolute figure was given and the baseline was not named. — [Leeham News, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/)
- **Sensors [Co].**
  - Honeywell says quantum magnetometers are small enough for aircraft and commercially available.
  - Its quantum IMUs, developed with Vector Atomic, are "currently too large for airborne use".
  - Source: [Leeham News, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/)
- **Programme facts [Gov via Ind].**
  - Launched in spring 2024 through a commercial solutions opening that drew 72 proposals.
  - Honeywell holds two contracts announced in July 2025, one for MagNav algorithms and one for quantum IMUs.
  - A C-17 demonstration was expected later in 2026. I found no report of whether it happened.
  - Source: [Leeham News, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/)
- **Conflicting date [Ind].** An opinion blog dates the flight to 4 September 2026. Leeham published on 9 September and gives no flight date. — [migflug, 2026](https://migflug.com/afterburner/de/diu-honeywell-magnav-gps-free-flight-test-2026/)

**DIU TQS vendor list (2025)**
- **Lines of effort [Gov].** TQS has five: inertial sensors, gravimeters, magnetic anomaly detection, magnetic navigation, and component development. — [DIU, 2025](https://www.diu.mil/latest/dius-transition-of-quantum-sensing-tqs-field-testing-to-begin-across-five); [ExecutiveGov, 2025-03](https://executivegov.com/2025/03/diu-field-testing-quantum-sensors-tqs-program/)
- **Vendors with OTAs [Gov].** Named recipients include Alare Technologies, Anduril, AOSense, Beacon Photonics, Freedom Photonics, Frequency Electronics, Honeywell, Leidos and Nexus. — [DIU, 2025](https://www.diu.mil/latest/dius-transition-of-quantum-sensing-tqs-field-testing-to-begin-across-five)
- **Vendor count [Ind].** Breaking Defense counted 18 vendors, including Lockheed Martin and Northrop Grumman. — [Breaking Defense, 2025-03](https://breakingdefense.com/2025/03/diu-to-start-field-testing-quantum-sensors-in-tough-conditions)
- **Planned testing [Gov].** More than 10 field tests across air, ground and maritime over 12 months from March 2025. — [ExecutiveGov, 2025-03](https://executivegov.com/2025/03/diu-field-testing-quantum-sensors-tqs-program/)
- **Naming conflict [Ind].** Leeham calls the MagNav programme "initially called Transition of Quantum Sensing". DIU describes TQS as the umbrella over five lines. — [Leeham, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/) vs [DIU](https://www.diu.mil/latest/dius-transition-of-quantum-sensing-tqs-field-testing-to-begin-across-five)

### Cited findings: LEO satellite PNT

**Xona Space Systems: Pulsar**
- **First production block [Ind].**
  - Six satellites launched on SpaceX Bandwagon-5 on 2026-10-20.
  - Four were built by Aerospacelab and will carry the initial beta service.
  - Two in-house Pulsar Test Satellites will validate Xona's own design.
  - Sources: [SatNews, 2026-10-22](https://satnews.com/2026/10/22/xona-space-systems-secures-250m-series-d-at-2-45b-valuation-to-scale-pulsar-pnt-fleet/); [Via Satellite, 2026-10-23](https://www.satellitetoday.com/technology/2026/10/23/xona-prepares-to-start-navigation-service-in-beta-with-recent-launch-and-250m-raise/)
- **Service timing [Co].** Initial beta service is planned in multiple countries from early 2027. — [Via Satellite, 2026-10-23](https://www.satellitetoday.com/technology/2026/10/23/xona-prepares-to-start-navigation-service-in-beta-with-recent-launch-and-250m-raise/)
- **Performance and signal claims [Co].**
  - Centimetre-level precision.
  - Signals "up to 100 times more powerful than GPS".
  - L-band, so the signal can be integrated into many existing GPS receivers.
  - The CEO refers to "customers integrating Pulsar firmware into their devices" but names none.
  - Source: [Via Satellite, 2026-10-23](https://www.satellitetoday.com/technology/2026/10/23/xona-prepares-to-start-navigation-service-in-beta-with-recent-launch-and-250m-raise/)
- **FCC approval [Ind].** FCC approval in August 2026 for more than 250 satellites. — [Via Satellite, 2026-10-23](https://www.satellitetoday.com/technology/2026/10/23/xona-prepares-to-start-navigation-service-in-beta-with-recent-launch-and-250m-raise/)
- **Filing [Ind].** An April report put the filing at 259 LEO satellites. — [Advanced Television, 2026-04-13](https://www.advanced-television.com/2026/04/13/xona-space-wants-259-leo-satellites/)
- **Funding [Ind].**
  - $250M Series D, led by Steve Jurvetson / Future Ventures, at a $2.45B valuation. Cumulative funding is $570M. — [SatNews, 2026-10-22](https://satnews.com/2026/10/22/xona-space-systems-secures-250m-series-d-at-2-45b-valuation-to-scale-pulsar-pnt-fleet/)
  - $170M Series C. — [SiliconANGLE, 2026-03-26](https://siliconangle.com/2026/03/26/satellite-navigation-startup-xona-space-nabs-170m-investment/)
  - $92M Series B. — [Axios, 2025-06-26](https://www.axios.com/2025/06/26/xona-space-gps-pulsar-funding)
- **Production target [Co].** 50 satellites a year by the end of 2027. — [Payload, 2026-10](https://payloadspace.com/xona-raises-250m-series-d-to-scale-commercial-gps-constellation/)
- **Schedule risk [Ind].** Commentary flags that manufacturing yield, launch availability and receiver qualification could delay service. — summarised from search results; same sources as above

**TrustPoint: C-band LEO PNT**
- **LEONS demonstration [Co].** First demonstration of its Low Earth Orbit Navigation System, sending time-transfer and tracking signals from a ground node to an orbiting spacecraft, under the SpaceWERX AltPNT Challenge. — [SatNews, 2026-01-15](https://satnews.com/2026/01/15/trustpoint-achieves-key-milestone-in-resilient-gps-independent-navigation/); [Business Wire, 2026-01-15](https://www.businesswire.com/news/home/20260115432736/en)
- **SBIR Phase II [Ind].** $1.9M award reported in February 2026. — [Inside GNSS, 2026](https://insidegnss.com/trustpoint-achieves-key-milestone-in-building-gps-independent-commercial-pnt/)
- **SpaceWERX TACFI [Ind].** $4M to field a four-satellite PNT testbed. — [Via Satellite, 2026-05-12](https://www.satellitetoday.com/government-military/2026/05/12/trustpoint-receives-4m-spacewerx-tactical-funding-for-independent-pnt-system/)
- **Satellite manufacturing [Co].** EnduroSat US is contracted to build 40 commercial satellites. Three single demonstrator satellites are in orbit. — [SatNews, 2026-09-10](https://satnews.com/2026/09/10/trustpoint-contracts-endurosat-us-to-manufacture-40-satellites-for-c-band-pnt-constellation/)
- **Receiver partner [Co].** TrustPoint's C-band signals are being integrated with Hexagon NovAtel receivers for hybrid LEO plus GNSS. — [Inside GNSS, date n/c](https://insidegnss.com/trustpoint-and-hexagon-novatel-in-c-band-leo-pnt-collaboration/)

**Iridium PNT (formerly Satelles STL)**
- **ASIC timeline [Co].** The Iridium PNT ASIC was unveiled in October 2025 and became broadly commercially available on 2026-07-14. It is 8x8 mm. — [SatNews, 2026-07-14](https://satnews.com/2026/07/14/iridium-opens-commercial-availability-for-hardware-level-assured-pnt-modems/); [Iridium IR, 2025-10-27](https://investor.iridium.com/2025-10-27-Iridium-Unveils-Revolutionary-Global-GPS-Device-Protection-on-a-Chip?asPDF=1)
- **Satelles acquisition [Ind].** Iridium bought Satelles for $115M in 2024. — [SatNews, 2026-07-14](https://satnews.com/2026/07/14/iridium-opens-commercial-availability-for-hardware-level-assured-pnt-modems/)
- **Demand and early integrators [Co].**
  - More than 150 organisations have expressed demand.
  - Solace Communications is adding the ASIC to its Vector assured-PNT products.
  - Skyband Systems will use it in its M100 line-replaceable unit for business and commercial aviation.
  - Source: [SatNews, 2026-07-14](https://satnews.com/2026/07/14/iridium-opens-commercial-availability-for-hardware-level-assured-pnt-modems/)
- **Capability claims [Co].**
  - Configurable as a standalone Iridium PNT receiver or a hybrid Iridium plus GNSS receiver.
  - Cryptographically secure time and location signal.
  - "1,000 times more powerful than GPS" and works inside buildings.
  - Source: [SatNews, 2026-07-14](https://satnews.com/2026/07/14/iridium-opens-commercial-availability-for-hardware-level-assured-pnt-modems/)
- **No independent data [Ind].** I found no independent performance test or shipping volume. — same source set

**Opportunistic use of Starlink and OneWeb (research)**
- **Ohio State ASPIN lab [Acad].** The lab (Z. Kassas, formerly UC Irvine) was the first to exploit Starlink for positioning. Its software-defined radio extracts carrier phase, Doppler and code phase from Starlink OFDM signals using only public information. — [Ohio State News, date n/c](https://news.osu.edu/from-the-heartland-to-the-arctic-starlink-and-oneweb-are-redefining-navigation/)
- **Overview feature [Acad].** "Modern Northstar: Starlink LEO PNT across land, air, stratosphere and Arctic seas". — [GPS World, 2026-02](https://www.gpsworld.com/modern-northstar-starlink-leo-pnt-across-land-air-stratosphere-and-artic-seas/)
- **Drone demonstration [Ind, secondary].**
  - A DJI M600 flew a 500 m trajectory in 75 s using signals from nine Starlink satellites.
  - Described as the first experimental demonstration of UAV navigation on Starlink as a signal of opportunity.
  - The article notes this is not an operational Starlink navigation service.
  - I did not find the primary paper.
  - Source: [Sunday Guardian, 2026-09-06](https://sundayguardianlive.com/news/starlink-signals-could-give-drones-navigation-option-278066/)
- **Starlink PNT service withdrawn [Acad].** Starlink removed its "Starlink PNT" service. Researchers can still exploit the signals non-cooperatively. — [UT Austin Radionavigation Lab, 2026-05](https://radionavlab.ae.utexas.edu/?p=5298)
- **Space Force interest [Ind].** Air & Space Forces Magazine reports the Space Force is building an ecosystem of LEO GPS alternatives. I did not retrieve the article body. — [Air & Space Forces, date n/c](https://www.airandspaceforces.com/?p=248548)

### Cited findings: Terrestrial beacons, eLoran and signals of opportunity

**NextNav (900 MHz terrestrial 3D PNT)**
- **Proposal [Ind].** NextNav wants to reconfigure 902–928 MHz into a 5G-based terrestrial complement and backup to GPS, plus broadband. It has proposed returning its licences in exchange for a 15 MHz nationwide licence. — [GPS World, date n/c](https://www.gpsworld.com/nextnav-proposes-a-gps-complement-and-backup-in-the-lower-900-mhz-band/); [Power Magazine, date n/c](https://www.powermag.com/what-utilities-need-to-know-about-the-900-mhz-nextnav-fcc-proceeding/)
- **FCC status [Ind].** The FCC reportedly sent a draft NPRM to OMB/OIRA in March 2026. I found no final FCC decision as of December 2026. — [Broadband Breakfast, 2026](https://broadbandbreakfast.com/nextnav-cleared-for-more-coexistence-tests/)
- **Congressional concern [Ind].** At least eight members raised concerns at a House hearing on 2026-06-04. — [House E&C testimony, 2026-06-04](https://democrats-energycommerce.house.gov/sites/evo-subsites/democrats-energycommerce.house.gov/files/evo-media-document/06.04.26_testimony_feld.pdf)
- **Organised opposition [Ind].** Dozens of groups urged administration officials to oppose the plan. — [Broadband Breakfast, 2026](https://broadbandbreakfast.com/dozens-of-groups-urge-top-trump-officials-to-oppose-nextnav-plan.md)
- **SpaceX filing [Ind].** SpaceX asked the FCC to add the lower 900 MHz band to its satellite-to-mobile spectrum request. — [Stocktwits, 2026](https://stocktwits.com/news-articles/markets/equity/nn-stock-soars-as-space-x-backs-900-m-hz-for-satellite-rules/cZU3QjWRBzE?.tsrc=rss) (low-quality source)
- **Licence assignment [Co].** The FCC consented to the assignment of 128 Lower 900 MHz licences to NextNav in June 2025. — [Business Wire, 2025-09-25](https://www.businesswire.com/news/home/20250925880846/en)
- **DOT 2021 report [Gov].** All TRL-qualified vendors showed some PNT value. Only NextNav performed in all applicable scenarios. Neither eLoran technology succeeded in the static basement timing scenario. — [DOT Report to Congress, 2021-01](https://www.transportation.gov/sites/dot.gov/files/2021-01/FY%2718%20NDAA%20Section%201606%20DOT%20Report%20to%20Congress_January%202021.pdf)

**DOT Complementary PNT "Rapid Phase" (newer)**
- **Timeline [Gov].**
  - Nine vendors were awarded contracts in July 2024.
  - Testing finished in June 2025.
  - The report went to OST-R leadership in March 2026.
  - I found no public vendor-level results.
  - Sources: [Volpe, date n/c](https://www.volpe.dot.gov/news/executing-rapid-phase-us-dot-complementary-positioning-navigation-and-timing-action-plan-one); [DOT award release](https://www.transportation.gov/briefing-room/department-transportation-awards-7-million-complementary-positioning-navigation-and)

**Locata**
- **White Sands [Ind].** The US Air Force signed a sole-source, 13-year, multimillion-dollar contract for LocataNet at White Sands Missile Range (c. 2018). — [Inside GNSS, c. 2018](https://insidegnss.com/?p=26386)
- **Federal awards [Gov data].** USAspending lists 9 awards to Locata Corp between 2022-09-21 and 2025-04-02. They include a DOT complementary PNT field-trial award (June 2024) and USAF PO FA910124PB083 (746th Test Squadron, 2024-08-16, engineering support through 2029). I found nothing for 2026. — [GovConInABox, date n/c](https://govconinabox.com/explore/contractors/profile/locata-corp-nfb9f4); [Federal Compass](https://federalcompass.com/fed-contract-award/FA910124PB083)

**eLoran: United Kingdom**
- **MoD "Urgent Compass" [Gov].** The MoD awarded £6M to Team Elaris, led by QinetiQ, for a two-year programme to develop eLoran technology. — [GOV.UK, 2026-05-06](https://www.gov.uk/government/news/uk-armed-forces-better-protected-with-new-jamming-proof-navigation-tech); [QinetiQ, 2026](https://qinetiq.com/en/news/team-elaris)
- **National system [Gov].** DSIT is procuring a nationally owned UK eLoran PNT system. Initial operating capability is due by the start of 2028 and full operating capability by 2030. Contract award is expected from FY26/27. — [Find a Tender, 2025](https://www.find-tender.service.gov.uk/Notice/027816-2025)
- **Smaller awards [Gov].**
  - Roke: eLoran antennas and receivers.
  - Chronos Technology: prototype eLoran timing receivers, a direct award published January 2026.
  - Sources: [Find a Tender](https://www.find-tender.service.gov.uk/Notice/003208-2026); [RNTF, 2026-04-27](https://rntfnd.org/2026/04/27/uk-mod-moving-on-eloran/)

**eLoran: South Korea**
- **Infrastructure [Acad].** Built 2016–2020. It has a central control station, three transmitters (Pohang, Gwangju, Socheong Island) and two reference stations in Incheon. — [arXiv 2509.26018, 2025-09](https://arxiv.org/html/2509.26018v1)
- **Jamming and timing context [Acad].** North Korea has jammed GPS repeatedly since 2010. The Korean Positioning System (KPS) is not due until 2035. — [arXiv 2509.26018, 2025-09](https://arxiv.org/html/2509.26018v1)
- **International meeting [Ind].** UK and French representatives attended a November 2025 eLoran meeting in Seoul. — [Inside GNSS via RNTF, 2025-12-02](https://rntfnd.org/2025/12/02/republic-of-korea-rok-leading-global-collaboration-on-eloran-inside-gnss/)
- **Unverified expansion headline [Ind].** A GPS World headline, "South Korea to Expand Its eLoran Network in Response to Jamming", is dated 2026-12-08. I saw only the headline. — [GPS World author page](https://www.gpsworld.com/author/matt-pike/)

**eLoran: United States**
- I found no 2026 US eLoran contract or legislative action. See Gaps.

**Cellular and 5G signals of opportunity (research)**
- **Accuracy review [Acad].** A 2024 IEEE T-ITS paper summarises earlier work: cellular SoOPs gave meter-level accuracy on ground vehicles and sub-meter accuracy on low-altitude UAVs, mostly with LTE. — [NSF PAR copy](https://par.nsf.gov/servlets/purl/10652797)
- **Live jamming test [Acad].** UC Irvine navigated on LTE inside a jammed region during a 2019 live jamming event at Edwards AFB. — [OSU ECE PDF, 2022 upload](https://ece.osu.edu/sites/default/files/2022-09/I_am_not_afraid_of_the_GPS_jammer_resilient_navigation_via_signals_of_opportunity_in_GPS_denied_environments.pdf)
- **Integrity on a UAV flight [Acad].** On an 823 m UAV flight, adding LTE SoOPs cut the vertical protection level by 56.9% versus GPS-only and 58.8% versus GNSS-only. This is direct evidence for a SoOP *integrity* layer. — [NSF PAR, 2021](https://par.nsf.gov/servlets/purl/10413005)
- **5G gap.** I found no 5G NR-specific UAV accuracy figure.

### Cited findings: Celestial navigation and star trackers
- **Sodern Astradia [Co].** A commercial day-and-night star tracker paired with an INS for GNSS-denied flight. The hard problem is filtering atmospheric sky background in daylight. — [MDPI Eng. Proc. / ENC 2025](https://www.mdpi.com/2673-4591/126/1/53); [Sciforum ENC 2025](https://sciforum.net/paper/24132)
- **Position accuracy target [Co].** Sodern targets "100 m class" position precision. This is a development target, not a demonstrated result. — [Sciforum ENC 2025](https://sciforum.net/paper/view/24132)
- **University of South Australia trial [Acad].** A low-cost, passive, night-only system on a fixed-wing drone positioned within about 4 km. — [UniSA, 2024-12-03](https://fii.unisa.edu.au/media-centre/Releases/2024/gps-alternative-for-drone-navigation-using-visual-data-from-stars)
- **No 2026 news.** I found no 2026 celestial-navigation drone product launch.

### Cited findings: Quantum inertial sensors and clocks
- **Boeing and AOSense [Co].** A six-axis quantum IMU flew on a Beechcraft 1900D in flights announced in March 2025, the first known in-flight operation. It was integrated into a full INS. — [Boeing Innovation Quarterly, 2025-03](https://www.boeing.com/innovation/innovation-quarterly/2025/03/beyond-gps-quantum-navigation-flight-test)
- **IonQ (Vector Atomic) and Honeywell [Ind].** Quantum inertial sensors flew on Honeywell's E170. A second flight and a military-aircraft test are being explored. IonQ acquired Vector Atomic in October 2025. — [Military & Aerospace Electronics, 2026](https://www.militaryaerospace.com/commercial-aerospace/news/55424679/ionq-and-honeywell-aerospace-advance-quantum-navigation-for-gps-denied-flight)
- **Size constraint [Co].** Honeywell says quantum IMUs are "currently too large for airborne use". — [Leeham, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/)
- **Infleqtion optical clock at sea [Co].** Its Tiqker optical clock was demonstrated aboard a Royal Navy autonomous underwater vehicle. — [Business Wire, 2025-10-28](https://www.businesswire.com/news/home/20251028116796/en)
- **APFIT awards [Ind].** Infleqtion received $11M from DoD APFIT for its Tiqker rack-mounted optical clock. Vector Atomic received another $11M. — [SpaceNews](https://spacenews.com/?p=509524); [Defense Daily](https://www.defensedaily.com/quantum-information-company-received-dod-apfit-award-for-precise-timing-technology/advanced-transformational-technology). The two sources disagree on the date.
- **Infleqtion software contract [Co].**
  - $2M US Army Direct-to-Phase II SBIR for "Secured AI for Positioning at the Edge, Navigation, and Timing", using contextual machine learning.
  - 18 months, running to October 2026.
  - It is a software contract from a hardware company.
  - Source: [Business Wire, 2025-12-11](https://www.businesswire.com/news/home/20251211191576/en/Infleqtion-Secures-%242M-U.S.-Army-Contract-to-Advance-Contextual-Machine-Learning-for-Assured-Navigation-and-Timing)
- **Clock market size [Co].** Infleqtion's CEO said the precision clock market runs up to $1B. — [Stocktwits, 2026-04](https://stocktwits.com/news-articles/markets/equity/us-iran-war-gps-disruptions-could-turn-into-billion-dollar-quantum-opportunity/cZJt7dERIvH) (low-quality source; company claim)
- **DARPA success story [Gov].** DARPA published an Infleqtion success story in February 2026. — [DARPA PDF, 2026-02](https://www.darpa.mil/sites/default/files/attachment/2026-02/infleqtion-success-story.pdf) (not read in full)

### Inferences
- **[Est] MagNav maturity.** MagNav is at the "late trial / early qualification" stage for crewed aircraft and Group 3 drones. Evidence: a 4h23m GPS-free flight, C-17 and C-130J trials, and an airworthiness claim from Q-CTRL. Buyers still cannot compare vendors, because nobody publishes absolute accuracy in metres for 2026 tests.
- **[Est] LEO PNT money versus maturity.** LEO PNT has the most capital (Xona's $570M alone exceeds the disclosed MagNav funding here) but the least service maturity. Before 2027–28 it will not be usable as a production source.
- **[Est] Iridium.** Iridium is the only non-visual source here that a drone integrator can buy as a component today. It is low-rate and timing-oriented. Precise accuracy could not be verified.
- **[Est] Terrestrial systems.** These are national-infrastructure plays. Their buyers are governments, and they are slow and geographically bounded (US for NextNav, UK and Korea for eLoran).

### Gaps
- I found no published price, per-unit or subscription, for AQNav, Ironstone Opal, Xona, TrustPoint, Iridium PNT, NextNav or Locata.
- No absolute 2026 MagNav accuracy in metres, and no SWaP figures for any MagNav kit.
- SandboxAQ total funding was not retrieved in this round.
- Iridium PNT ASIC accuracy, power and TTFF: Iridium pages returned 403.
- No vendor-level results from DOT Rapid Phase (report delivered March 2026, not found publicly).
- No 2026 US eLoran contract or legislation was found. Korea's December 2026 expansion headline is unverified.
- No 2026 dated contract for AOSense. The magnetometer vendor in the Honeywell/DIU and SandboxAQ/Lumberjack tests was not disclosed.

---

## Q2. Which modalities fit small drones versus larger aircraft, ships or ground vehicles?

### Takeaway
The evidence base is skewed towards large platforms. MagNav and quantum sensors have been proven on airliners, transports, ships and one Group 3 attritable drone, but not on small Group 1–2 drones. The best near-term non-visual options for small drones are:
- chip-scale LEO receivers: Iridium now, Xona firmware from 2027;
- SDR-based signals of opportunity, which so far are research only.

eLoran, quantum IMUs and optical clocks fit ships, ground infrastructure and large aircraft.

### Cited findings
- **MagNav on drones.** The smallest drone with a reported MagNav flight is Northrop's Lumberjack, Group 3. — [The Quantum Insider, 2026-09-09](https://thequantuminsider.com/2026/09/09/sandboxaq-tests-gps-free-navigation-on-northrop-grumman-drone/)
- **MagNav on larger aircraft.** Other MagNav platforms: E170 (Honeywell), C-17 and C-130J (SandboxAQ), Beechcraft Baron 58 (SandboxAQ/Acubed). — [Leeham, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/); [TQI, 2025-07-16](https://thequantuminsider.com/2025/07/16/sandboxaq-and-acubed-achieve-progress-in-magnetic-navigation/)
- **MagNav at sea.** Ships: Q-CTRL maritime trials in the Pacific and aboard MV Sycamore. — [Janes, date n/c](https://www.janes.com/defence-intelligence-insights/defence-news/land/q-ctrl-moves-quantum-magnetic-navigation-trials-from-air-to-sea)
- **Quantum magnetometers versus quantum IMUs.** Honeywell says quantum magnetometers are small enough for aircraft, but quantum IMUs are too large for airborne use. — [Leeham, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/)
- **Undersea timing.** An optical clock has been demonstrated on an autonomous underwater vehicle (Infleqtion and Royal Navy). — [Business Wire, 2025-10-28](https://www.businesswire.com/news/home/20251028116796/en)
- **Iridium ASIC footprint.** 8x8 mm, so the chip fits small devices. Antenna size was not found. — [SatNews, 2026-07-14](https://satnews.com/2026/07/14/iridium-opens-commercial-availability-for-hardware-level-assured-pnt-modems/)
- **Xona fit.** Xona's L-band signal is meant to fit existing GNSS receivers through firmware, which favours small drones once service is live. — [Via Satellite, 2026-10-23](https://www.satellitetoday.com/technology/2026/10/23/xona-prepares-to-start-navigation-service-in-beta-with-recent-launch-and-250m-raise/)
- **Starlink on a small multirotor.** A Starlink SoOP demonstration flew on a DJI M600, a small multirotor (research). — [Sunday Guardian, 2026-09-06](https://sundayguardianlive.com/news/starlink-signals-could-give-drones-navigation-option-278066/)
- **Cellular on low-altitude UAVs.** Cellular SoOP gave sub-meter accuracy on low-altitude UAVs (LTE research). — [NSF PAR](https://par.nsf.gov/servlets/purl/10652797)
- **Honeywell small-platform products.** Honeywell showed smaller-form, unlicensed radar-velocity, visual and LEO products. It describes them as interchangeable on smaller platforms, chosen "à la carte" by mission, each with limits tied to terrain, weather and size or weight. — [AIN, 2026 (URL 06-22; page shows 07-18)](https://www.ainonline.com/aviation-news/futureflight/2026-06-22/honeywell-advances-alternative-navigation-methods)
- **Celestial.** Celestial UAV work is on fixed-wing aircraft: UniSA's night-only trial was within about 4 km, and Sodern targets 100 m class. — [UniSA, 2024-12-03](https://fii.unisa.edu.au/media-centre/Releases/2024/gps-alternative-for-drone-navigation-using-visual-data-from-stars); [Sciforum, 2025](https://sciforum.net/paper/view/24132)
- **eLoran.** eLoran is aimed at national and maritime infrastructure: Korea's maritime agenda and the UK's national timing system. The UK MoD's Urgent Compass is a "deployable" concept for armed forces. — [GOV.UK, 2026-05-06](https://www.gov.uk/government/news/uk-armed-forces-better-protected-with-new-jamming-proof-navigation-tech); [RNTF, 2025-09-22](https://rntfnd.org/2025/09/22/south-korea-unveils-five-year-agenda-for-arctic-shipping-security-and-fisheries-sectors-baird-maritime/)

### Inferences
- **[Est] Fit matrix**, combining domain knowledge with the sources above:

  | Modality | Small drones (Group 1–2) | Larger aircraft / Group 3+ UAS | Ships | Ground vehicles |
  |---|---|---|---|---|
  | MagNav | Unproven | Strong | Proven in trials | Weak |
  | LEO dedicated (Xona, TrustPoint) | Good, once live | Good | Good | Good |
  | Iridium PNT | Good, mainly timing and coarse position | Good | Good | Good |
  | SoOP (cellular, Starlink) | Good in populated or connected areas | Good | Fair (Starlink) | Good |
  | eLoran | Poor | Fair | Strong | Fair, timing |
  | Celestial | Poor (clouds, day) | Fair | Fair | Poor |
  | Quantum IMU | Not yet | Emerging | Emerging, subs | Emerging |

  Reasons for the small-drone ratings:
  - MagNav: motor and battery magnetic noise and low altitude near interference make it hard.
  - eLoran: the low-frequency antenna and noise are a problem.
  - Celestial: clouds and daylight.
- **[Est] Magnetic noise is the binding constraint.** For small electric drones, platform magnetic noise is a calibration and compensation problem, which is a software problem. That is plausibly why SandboxAQ markets a hardware-agnostic, software-only option. No source here gives small-drone MagNav results.
- **[Est] Front-line coverage.** Near contested front lines, cellular towers may be down or hostile, so cellular SoOP fits rear-area and civil use better. Starlink SoOP depends on a commercial operator that has already withdrawn its PNT service.

### Gaps
- No source here gives SWaP for any MagNav kit or for an Iridium or Xona antenna and receiver installation on a small drone.
- No MagNav test on a Group 1–2 drone was found.
- No 5G NR UAV positioning results were found.

---

## Q3. Where is the software share highest, and is anyone selling a vendor-neutral fusion or integrity layer across modalities?

### Takeaway
The software share is highest in three places:
- **MagNav:** the map-matching, compensation and filter are the product. SandboxAQ sells a software-only option.
- **SoOP:** an SDR plus algorithms, with no infrastructure of its own.
- **Multi-source fusion.**

Players sell some of these layers already:
- **Honeywell HANA**, a software architecture, bundled with Honeywell sensors.
- **US government pntOS/ASPN**, an open, government-owned plug-in architecture. IS4S sells support. ASPN access is limited to US persons with government contracts.
- **QinetiQ and TNO**, which offer fusion toolkits.

I found no independent commercial company selling a vendor-neutral fusion *and integrity/assurance* layer across MagNav, LEO, SoOP, eLoran and INS for drones. Gap analysis below.

### Cited findings
- **SandboxAQ software-only option [Co].** AQNav runs on existing onboard computers with a software-only option for existing architectures. It "can work alone or alongside inertial, visual, and satellite navigation". — [The Quantum Insider, 2026-09-09](https://thequantuminsider.com/2026/09/09/sandboxaq-tests-gps-free-navigation-on-northrop-grumman-drone/)
- **Xona firmware [Co].** Customers are "integrating Pulsar firmware into their devices", so receiver-side software is the integration point. — [Via Satellite, 2026-10-23](https://www.satellitetoday.com/technology/2026/10/23/xona-prepares-to-start-navigation-service-in-beta-with-recent-launch-and-250m-raise/)
- **Honeywell HANA [Co].**
  - Honeywell describes HANA (Honeywell Alternative Navigation Architecture) as a software offering.
  - It demonstrated vision-aided, magnetic-anomaly-aided and LEO navigation under HANA at the Army APEX event.
  - Its position is that "no single sensor is enough".
  - Source: [Honeywell blog, date n/c](https://aerospace.honeywell.com/us/en/about-us/blogs/resilient-navigation-army-apex-demonstration)
  - I found no evidence that HANA is sold as a vendor-neutral layer over third-party sensors.
- **pntOS licensing [Gov/Co].**
  - IS4S describes pntOS as open and free, with tiered paid support packages.
  - The pntOS documentation says it is fully government-owned and that plugins may be closed-source, allowing proprietary algorithms.
  - The two sources conflict on the exact licence status.
  - Sources: [IS4S pntOS, date n/c](https://is4s.com/pntos); [pntOS-C docs](https://open-pnt.github.io/pntOS-C/src/tutorial/introduction.html)
- **ASPN access [Gov].** ASPN is the All-Source Positioning and Navigation data standard. Access requires verified US citizenship and government contract status. — [IS4S ASPN page](https://is4s.com/aspn)
- **IS4S products [Co].** IS4S sells a Timing Fusion System and "Cobra", a Python pntOS implementation for rapid prototyping. — [IS4S](https://www.is4s.com/pnt); [IS4S Cobra](https://is4s.com/cobra)
- **AFRL background [Acad/Gov].** AFRL all-source PNT background. — [SPIE proceedings, 2020](https://ebooks.spiedigitallibrary.org/conference-proceedings-of-spie/11424/1142407/All-source-position-navigation-and-timing-all-source-PNT/10.1117/12.2557755.full); [GPS.gov PNTAB brief, 2023-05](https://www.GPS.gov/governance/advisory/meetings/2023-05/brown.pdf)
- **TNO TOPS [Co].** A toolkit of flexible software components for building navigation solutions. Commercial licensing was not found. — [NATO STO MP-SET-275](https://www.sto.nato.int/publications/STO%20Meeting%20Proceedings/STO-MP-SET-275/MP-SET-275-17.pdf)
- **QinetiQ [Co].** QinetiQ cites more than 30 years of multi-sensor fusion combining GNSS, inertial and alternative sources. It leads Team Elaris for eLoran. — [QinetiQ blog, date n/c](https://www.qinetiq.com/en/blogs/hybrid-pnt-turning-multiple-technologies-into-trusted-navigation)
- **ESA NAVISP TOPASE [Gov/Acad].** Developed a multi-sensor, integrity-driven navigation solution for UAVs. Final presentation: May 2026. — [ESA NAVISP](https://navisp.esa.int/news/article/final-presentation-navisp-el1-073-trusted-pnt-for-unmanned-aerial-systems); [webinar PDF, 2026-05-13](https://navisp.esa.int/uploads/files/project_documents/NAVISP-EL1-073%20TOPASE%20Webinar%20FP-13-05-26_novideo.pdf)
- **ESA LocAI [Gov].** An AI-enhanced hybrid positioning project. — [ESA NAVISP 327](https://navisp.esa.int/project/details/441/show)
- **Belfer Center [Ind].** No single alt-PNT technique is sufficient in all conditions, but a "cascading" architecture works. US doctrine and procurement have not yet adapted. — [Belfer Center, date n/c](https://www.belfercenter.org/research-analysis/navigating-without-gps-cascading-alt-pnt-architecture-american-defense)
- **Georgia Tech [Acad].** A licensable "Distributed PNT Chain" lets swarm members with GPS share blended navigation data with those without. — [Georgia Tech licensing](https://licensing.research.gatech.edu/technology/distributed-position-navigation-and-timing-pnt-chain-significantly-improves-drone)
- **Infleqtion [Co].** A $2M Army contract for "Secured AI for Positioning at the Edge, Navigation, and Timing" (contextual ML). A hardware company is buying into the software/assurance layer. — [Business Wire, 2025-12-11](https://www.businesswire.com/news/home/20251211191576/en/Infleqtion-Secures-%242M-U.S.-Army-Contract-to-Advance-Contextual-Machine-Learning-for-Assured-Navigation-and-Timing)
- **Integrity evidence [Acad].** Adding cellular SoOP to GNSS cut UAV vertical protection levels by about 57–59%. — [NSF PAR, 2021](https://par.nsf.gov/servlets/purl/10413005)

### Inferences
- **[Est] Software share by modality:**
  - SoOP: about 80–90%. Commodity SDR, value in algorithms.
  - MagNav: about 60–80%. Magnetometers are commercially available; value in compensation, map-matching and maps.
  - Fusion and integrity: about 100% software.
  - LEO PNT: about 10–20%, mostly receiver firmware. Value sits in spacecraft and spectrum.
  - eLoran, quantum IMU and clocks: below 10%. Physics hardware dominates.
- **[Est] Fusion is owned by sensor sellers.** The fusion layer today belongs to sensor and system primes (Honeywell, QinetiQ), to government reference architectures (pntOS/ASPN), or to research projects. A company selling an independent fusion layer would compete with primes' bundled stacks. It could align with pntOS plugin interfaces, but faces export and citizenship gating on ASPN.
- **[Est] Possible wedge for an application-security team: a PNT integrity and assurance layer.** Evidence points to this; it is not a validated market. It would cover:
  - cross-checking sources for spoofing and inconsistency;
  - protection levels;
  - signed provenance of maps and ephemerides;
  - a supply-chain and SBOM view of PNT plugins and firmware;
  - test and evaluation against jamming and spoofing scenarios.
  Supporting signals: Infleqtion's "Secured AI" Army contract, ESA's integrity-driven TOPASE, and the SoOP protection-level research.

### Gaps
- No pricing or licence terms were found for Honeywell HANA.
- I could not confirm whether HANA accepts third-party sensors.
- No commercial product built on ASPN/pntOS other than IS4S tooling was found.
- I did not search for Collins Aerospace or Safran assured-PNT fusion offerings in depth; the one search returned nothing on them.
- I did not cover GNSS-integrity and anti-spoofing vendors (for example Septentrio or GPSPatron) here.

---

## Q4. What do these players visibly NOT do?

### Takeaway
Across modalities, the visible gaps are:
- vendor-neutral orchestration across other companies' sources;
- published, independently verified absolute accuracy;
- small-drone (Group 1–2) integration of non-visual sources;
- map and data supply as a standalone, trustworthy product;
- explicit cyber-assurance of the PNT software stack (provenance, tamper-evidence, spoofing detection across sources, test and evaluation).

Most players are vertically integrated around their own physical signal or sensor.

### Cited findings
- **No absolute accuracy in key 2026 MagNav tests.**
  - The SandboxAQ/Lumberjack article gives no accuracy result.
  - Honeywell/DIU gives only a relative "89% better", with no baseline named.
  - Sources: [TQI, 2026-09-09](https://thequantuminsider.com/2026/09/09/sandboxaq-tests-gps-free-navigation-on-northrop-grumman-drone/); [Leeham, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/)
- **Map sources not disclosed in 2026 MagNav tests.** Leeham says only "a magnetic map". SandboxAQ's 2025 Acubed trial used *publicly available* magnetic maps. — [Leeham, 2026-09-09](https://leehamnews.com/2026/09/09/honeywell-tests-magnetic-navigation-in-gps-free-flight/); [TQI, 2025-07-16](https://thequantuminsider.com/2025/07/16/sandboxaq-and-acubed-achieve-progress-in-magnetic-navigation/)
- **LEO PNT not yet a service.** Xona's beta begins in early 2027. TrustPoint is building a four-satellite testbed. Starlink withdrew its PNT service. — [Via Satellite, 2026-10-23](https://www.satellitetoday.com/technology/2026/10/23/xona-prepares-to-start-navigation-service-in-beta-with-recent-launch-and-250m-raise/); [Via Satellite, 2026-05-12](https://www.satellitetoday.com/government-military/2026/05/12/trustpoint-receives-4m-spacewerx-tactical-funding-for-independent-pnt-system/); [UT RNL, 2026-05](https://radionavlab.ae.utexas.edu/?p=5298)
- **No independent validation of Iridium claims.** Iridium's performance claims (1,000x signal strength, indoor use) are company-only. — [SatNews, 2026-07-14](https://satnews.com/2026/07/14/iridium-opens-commercial-availability-for-hardware-level-assured-pnt-modems/)
- **NextNav is US-only and spectrum-bound.** Its business depends on an FCC rulemaking that faces congressional and industry opposition. — [Broadband Breakfast, 2026](https://broadbandbreakfast.com/dozens-of-groups-urge-top-trump-officials-to-oppose-nextnav-plan.md)
- **Locata's footprint is test ranges.** Its main visible deployment is test-range infrastructure (White Sands). — [Inside GNSS, c. 2018](https://insidegnss.com/?p=26386)
- **eLoran is government-run.** Systems are run by national governments and large primes (QinetiQ in the UK). Receivers are a niche (Chronos, Roke). — [GOV.UK, 2026-05-06](https://www.gov.uk/government/news/uk-armed-forces-better-protected-with-new-jamming-proof-navigation-tech); [Find a Tender, 2026](https://www.find-tender.service.gov.uk/Notice/003208-2026)
- **Honeywell sells à la carte, inside its own catalogue.** Its alt-nav modalities are sold "à la carte" with its own INS heritage. I saw no evidence that it integrates competitors' sensors. — [AIN, 2026](https://www.ainonline.com/aviation-news/futureflight/2026-06-22/honeywell-advances-alternative-navigation-methods); [Honeywell blog](https://aerospace.honeywell.com/us/en/about-us/blogs/resilient-navigation-army-apex-demonstration)
- **ASPN is closed to non-US entrants.** Access is limited to US citizens with government contracts. — [IS4S ASPN](https://is4s.com/aspn)
- **Procurement has not caught up.** US doctrine and procurement have not adapted to a cascading multi-source PNT architecture. — [Belfer Center](https://www.belfercenter.org/research-analysis/navigating-without-gps-cascading-alt-pnt-architecture-american-defense)

### Inferences
- **[Est] What no visible player offers as a product:**
  1. A vendor-neutral fusion and integrity layer for small and medium drones that ingests third-party MagNav, LEO (Iridium, Xona), SoOP and INS data.
  2. Independent test, evaluation and benchmarking of alt-PNT sources, a "Consumer Reports for PNT". DOT's Rapid Phase results are not public, and vendors publish relative claims only.
  3. Magnetic and SoOP map data as a maintained, signed, versioned data product. Today maps appear to be public datasets or in-house.
  4. Security assurance of the PNT software supply chain: firmware integrity of LEO receivers, map tampering, spoofing of SoOP sources, and logging for post-incident forensics.
- **[Est] Constraints on that whitespace.**
  - Primes (Honeywell) and MagNav leaders (SandboxAQ, Q-CTRL) already market "works alongside other sources".
  - Government open architectures (pntOS) reduce willingness to pay for a generic fusion framework.
  - The wedge is more likely to be integrity/assurance, or test and evaluation, than fusion per se.
  - This needs buyer interviews to validate. It is not established by these sources.
- **[Est] Market structure.** Hardware-heavy modalities (LEO constellations, eLoran, quantum sensors) are capital- and spectrum-intensive, and a software-first team cannot enter them directly. They become *inputs* to a software layer.

### Gaps
- No buyer-side evidence was found on whether drone OEMs or militaries would pay separately for an integrity or assurance layer, or would expect it bundled with sensors.
- I did not check whether SandboxAQ or Q-CTRL licence their map-matching or compensation software to third parties beyond their own systems.
- I found no information on export-control (ITAR/EAR) classification of MagNav software or pntOS plugins. This matters for a non-US or dual-use entrant.
