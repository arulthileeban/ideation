# Round 3 — Mixed-fleet decisions no single OEM owns

- Date: 2026-12-20
- Lens: buyers that own or host heterogeneous physical equipment from many manufacturers, with data available through an open standard or the buyer's own collection, needing a per-item typed judgment across the fleet.
- Status: working notes, not a report. Rankings, scores and market sizes are opinion or estimate. Shortlist / park / reject calls are the user's.
- **Source marks.** `[F]` = page fetched and read. `[S]` = search-result snippet only; the page itself was not opened. `[M]` = from memory, not checked this round; treat as an estimate. `[vendor]` = a claim a company makes about itself.
- 58 searches and 7 fetch attempts were run, all on 2026-12-20. No personal information was used in any query. Three fetches failed (nap.edu blocked, ic.iata.org 403, airsideint.com bot wall), so most evidence below is `[S]`.
- Exclusions honoured: solar inverters, pipeline alarms, robot help triggers, OT alert triage, remote-site dispatch, consumer product safety, medical-device complaints, MOC, aviation MEL, maritime PSC, downed wires, relays and reclosers, cycle counts, ADAS crash notice, Awaab's Law, ideas 1–3, and the listed perception and consumer categories. Rental check-in damage is dropped because the [counter verdict market scan](../../reports/2026-12-18-counter-verdict-market-scan.md) already covers it (idea 2).

## Headline (opinion)

- **The lens mostly fails, for one structural reason: mixed fleets do not stay unowned.** Of 23 decisions pre-screened, 17 were killed and one was dropped as idea 2. In 12 of the 17 kills, an OEM-neutral aggregator already sits across the mixed fleet and already makes, or is one release away from, the decision; the other five died as rules, low volume, single-vendor fleets or stale pain. Examples: Monta and ChargerHelp for chargers; Clir and Bazefield for wind and battery storage; Lift AI and SafeLine for elevators; Powerfleet for forklifts; Fleetio, Motive and Element for fleet warranty; Axiom Cloud for refrigerant leaks; ESQ for ATMs; MachineMetrics for CNC stops; Hexagon for mining collision alerts. The round-2 lesson ("incumbents live inside one system of record") holds one level up: the neutral aggregator becomes the new perimeter.
- **One candidate clears the pre-screen: an aircraft-contact verdict over mixed ground support equipment (GSE) and boarding bridges at airports.** It survives because the decision sits on the boundary between two owners' assets: the handler's or airport's equipment and the airline's aircraft. No telematics vendor was found that classifies whether an impact involved an aircraft. IATA puts ground damage on course for about $10B a year by 2035 `[F]`.
- **Picks 2–5 are conditional or weak.** They are listed because the brief asks for five, not because they clear the bar. Two of them (delay attribution, training-aircraft damage) are also aviation boundary decisions.
- **Pattern for the next round:** look for *equipment-on-asset* boundary decisions, where one party's machine acts on another party's asset and neither party's aggregator sees both sides. Mixed fleets as such are not the gap.

## 1. Mixed-fleet decisions (34)

Volumes and fleet sizes are `[M]` estimates unless marked. "Today": N = not decided; R = rule or threshold; H = a person decides each one; V = a vendor product already decides.

| # | Typed decision | Buyer and fleet | Data standard and holder | Volume | Today | Documented cost |
|---|---|---|---|---|---|---|
| 1 | Failed session or outage → charger / network / vehicle / user / utility / vandalism; counts against uptime yes/no | Charge-point operators (EVgo, Electrify America, Ionna, Shell Recharge); CA publicly funded DC ports | OCPP 1.6/2.0.1 via the CPO's CSMS vendor | Millions of sessions a year per large CPO | V (Monta, Driivz, ChargeLab) + NOC staff | CEC 97% per-port uptime from 1 Apr 2026 `[S]`; truck roll ~$250–700 `[S, vendor]` |
| 2 | Charger fault → remote reset / parts / dispatch which skill | Same, plus O&M contractors | OCPP logs; CSMS | Thousands of faults a month per large CPO | V (ChargerHelp) | Multi-visit repairs median 32 days `[S, vendor]` |
| 3 | Elevator callback → maintainer-attributable / vandalism-misuse (billable) / no fault | Commercial owners with contracted maintenance; independent service providers | Retrofit sensors (Lift AI, SafeLine, Bosch) or controller logs; owner or ISP | ~1M US elevators; a few callbacks per unit a year | H (technician logs); consultant audits | After-hours callbacks billed 1.5–2× `[S]`; vandalism excluded from full-maintenance cover `[S]` |
| 4 | Transit escalator/elevator outage → counts against contractor yes/no, cause | Transit agencies, airports (WMATA ~1,000 units `[S]`) | Agency monitoring or SCADA + contractor work orders; agency | Thousands of outages a year per large agency | H; outages under-recorded `[S]` | Contract penalties (amounts not found) |
| 5 | Imaging downtime event → counts toward OEM uptime guarantee yes/no | Hospitals and IDNs with mixed GE/Siemens/Philips fleets | OEM service reports, system logs; hospital or ISO | ~5–20 events per scanner a year | N or H; credit needs written notice `[S]` | Philips tiers: 4–7% contract reduction below 95–99% uptime `[S]` |
| 6 | MRI cryogen state → dispatch now / this week / fine | Independent service organisations (ISOs) | Retrofit compressor, chiller, helium sensors; ISO | ~1 reading stream per magnet | V (BC Technical Cold-TRAC, Cool Pair Plus) `[S]` | Quench helium refill ~$30–50k `[S]` |
| 7 | Infusion pump → pull for PM/recall / locate / fine | Hospital HTM | Each maker's pump server (BD, Baxter, ICU Medical) | 1,000s of pumps per IDN | R | Not searched |
| 8 | Rental return → abuse vs normal wear (billable) | United Rentals, Sunbelt, Herc | ISO 15143-3 (AEMP 2.0) feeds; rental company | Millions of returns | V (Record360, Texada) | **Dropped: idea 2 overlap** |
| 9 | Rented unit on jobsite → off-rent now yes/no | General and specialty contractors | Rental companies' AEMP/telematics portals | Daily per unit | R (idle hours) | 24% of rentals returned ~15 days late `[S, vendor]` |
| 10 | AEMP fault code → technician now / next PM / ignore | Contractors, rental fleets | ISO 15143-3; Trackunit, Tenna, EquipmentShare | Many per machine-month | V `[M]` | Not searched |
| 11 | Truck/van repair order → warranty-claimable yes/no | Mixed-OEM truck and van fleets | J1939 + repair orders in fleet CMMS | Every repair order | V (Fleetio AI Service Advisor, Motive, ServiceUp, Element) `[S]` | Recoverable 8–20% of repair spend, 30–50% captured `[S, vendor]` |
| 12 | Transit bus work order → claimable from bus OEM / component supplier / not claimable | US transit agencies (~60–70k buses `[M]`) | J1939 via CAD/AVL vendor + EAM work orders; agency | ~30–50 work orders per bus a year `[M]` | H; FTA requires a recovery system `[S]` | Toronto audit: up to $2.6M missed (2019) `[S]`; repairs "buried" in inspection work orders `[S]` |
| 13 | DVIR defect + DTC → out of service yes/no | Motor carriers | J1939; Samsara, Motive, Geotab | Every inspection | V `[M]` | Not searched (round 2 killed the text side) |
| 14 | Wind stop event → IEC 61400-26 / contractual availability category | Owners with mixed Vestas/GE/SGRE fleets | SCADA events; owner | Thousands of stops per farm a year | V (Bazefield automatic allocation; Clir independent recalculation) `[S]` | Availability LDs |
| 15 | BESS shortfall → integrator-caused (claim) vs operator-caused | Storage owners | BMS/EMS; owner or integrator | Per event, per capacity test | V (Clir BESS warranty evidence) `[S]` | LTSA LD caps 1–3× annual fee `[S]` |
| 16 | Forklift impact → lockout and inspect / log only | Distribution centres with mixed Toyota/Crown/Hyster fleets | Retrofit telematics; DC | Many impacts per truck a month | V (Powerfleet ML sensor "any mix of vehicles", SIERA.AI) `[S]` | Racking and product damage |
| 17 | Kitchen equipment ticket → crew fix / remote / dispatch which trade | QSR and c-store chains | Error codes + ticket text in FM platform | Tens of thousands a year per chain | V (Corrigo Self-Help, Aquant, FieldProxy, Vixxo) `[S]` | Truck rolls, re-dispatches `[S]` |
| 18 | Rack state → refrigerant leak yes/no (indirect ALD) | Supermarkets with mixed Copeland/Danfoss/Carel controllers | Controller data; grocer | Continuous per rack | V (Axiom Cloud CARB-listed, Copeland RLDS) `[S]` | EPA ALD for ≥1,500 lb systems from 2026 `[S]` |
| 19 | ATM status → first-line / second-line / cash / remote fix | Banks, independent ATM operators | CEN/XFS; monitoring platform | Many per ATM a month | R + V (Diebold advisor, ESQ OperationsBridge) `[S]` | Not quantified |
| 20 | Detector or comms degradation → dispatch signal tech | City and state traffic agencies | NTCIP/ATC hi-res logs; ATSPM | Daily per intersection | R (ATSPM watchdog) `[S]` | Partial detector failures missed `[S]` |
| 21 | AMI exception → field visit yes/no | Water utilities | Head-end/MDMS (usually one vendor per utility) | Thousands a night | R + vendor analytics `[S]` | Truck rolls, apparent losses |
| 22 | AMR stoppage → robot vendor / site infrastructure / fleet master | 3PLs with mixed AMR fleets | VDA 5050 (3.0 March 2026 `[S]`); fleet master | Many per shift | H; fleet master logs | RaaS SLA credits (not found) |
| 23 | Machine stop → downtime reason code | Multi-vendor job shops | MTConnect / OPC UA; monitoring vendor | Many per machine-shift | V (MachineMetrics, Shoplogix) `[S]` | OEE loss |
| 24 | CAS interaction → significant potential incident vs routine | Open-pit mines | ISO 21815 interface; CAS vendor (Hexagon 65k units `[S]`) | Thousands a day per mine | V (Hexagon CAS Analytics) `[S]` | Haul-truck collisions |
| 25 | Shipment excursion → release / quarantine | Pharma distributors | Mixed logger clouds | Per shipment | R (stability budget) `[S]` | Discarded lots `[S]` |
| 26 | ISOBUS fault → tractor / implement / version mismatch → which dealer | Large farms, multi-line dealers | ISO 11783 CAN logs; farmer or dealer | Seasonal, per incident | H; "electronic finger pointing" `[S]` | Downtime at planting/harvest (not quantified) |
| 27 | **GSE or bridge event → possible aircraft contact: inspect aircraft now yes/no/abstain** | Ground handlers, airports, airlines | Retrofit GSE telematics (Proemion, ACG), enhanced-GSE proximity sensors, airport vehicle tracking (HKIA mandate `[S]`); handler or airport | Many impacts and proximity breaches per unit a week | N for contact; V for impact logging | Ground damage ~$5B a year `[S]`, ~$10B by 2035 `[F]` |
| 28 | Dent found later → which turnaround / handler / unit caused it | Airlines, handlers | Same + AODB stand and timestamps | Thousands of damage reports a year globally | H | IDX: >5,800 GSE-caused damage events in three years `[S]` |
| 29 | Delayed departure → IATA delay code and responsible party | Airlines, handlers, airports | AHM 780 MVT messages, A-CDM milestones, GSE telematics, video timestamps | Every delayed flight | H (station or ops control) | Bonus-malus penalties `[F]` (amounts not found) |
| 30 | Training flight → hard landing / prop strike / overstress: inspect before next flight yes/no | Flight schools with mixed Cessna/Piper/Diamond fleets | G1000 CSV or engine-monitor logs; school | Every flight | N (pilot logbook only) `[S]` | Unreported hard landing → gear failure (NTSB via AOPA) `[S]` |
| 31 | Vending/micro-market fault → visit now / next route | Vending operators | DEX/UCS; Cantaloupe, Nayax | Daily per machine | V `[M]` | Not searched |
| 32 | Camera health → truck roll | Security integrators | ONVIF; Viakoo-type platforms | Daily per camera | V `[M]` | Not searched; IoT scope |
| 33 | Drone after hard landing → airworthy yes/no | Drone service providers | MAVLink/DJI logs; Airdata | Per flight | V `[M]` | Not searched; near idea 3 |
| 34 | Home oxygen concentrator alarm → swap visit / remote fix / patient education | Home medical equipment providers | Each maker's cloud; ResMed owns Brightree | Per patient-month | V `[M]` | Delivery visits; not searched |

## 2. Pre-screen log (23 candidates, 1–11 searches each)

| Candidate | Searches | Incumbent or aggregator found | Pain or money found | Result |
|---|---|---|---|---|
| 1–2 Charger session attribution and dispatch | 7 | Monta Session analyzer reads OCPP 1.6/2.0.1 logs "from any charger brand" and gives a root cause `[S, vendor]`; ChargeLab Spark AI `[S]`; Driivz AI `[S]`; ChargerHelp "Intelligence Before Dispatch" `[S]`; Paren third-party reliability data `[S]` | CEC 97% per-port rule in force 1 Apr 2026, first report due 31 Jan 2027 `[S]`; NEVI standards stand but $503.8M of unobligated NEVI funds transferred away in Feb 2026 `[S]` | **Killed: aggregator ships it.** The CSMS is the mixed-fleet perimeter. |
| 3 Elevator callback attribution | 4 | Lift AI: any make, platform for "compliance and spend management" for owners and consultants; 400 units with an independent ISP `[S]`; SafeLine Orion brand-agnostic `[S]`; Bosch retrofit `[S]`; Simplifa, WeMaintain, Digital Spine `[S]` | Contracts exclude vandalism; consultants audit against history `[S]` | **Killed: aggregator.** |
| 4 Transit escalator/elevator outage attribution | 1 | Same monitoring vendors; agency systems | WMSC audit Oct 2025 (~1,000 units) `[S]`; NYC Comptroller: unrecorded outages `[S]`; Sound Transit cut unreported downtime 90% `[S]` | **Weak survivor (pick 5).** Few buyers; incumbents adjacent. |
| 5–6 Imaging uptime credits; MRI cryogen risk | 2 | BC Technical Cold-TRAC, Cool Pair Plus multi-vendor monitoring `[S]`; OEM remote monitoring | Philips: written notice needed, credit is sole remedy `[S]`; quench helium $30–50k `[S]` | **Killed.** Uptime events are few per scanner, so a person can review each; cryogen risk is anomaly detection with incumbents. |
| 8 Rental abuse vs wear | repo check | Record360, Texada (idea 2 scan) | 2–3% of returns carry unbilled damage `[vendor, via idea 2 scan]` | **Excluded: idea 2.** |
| 9 Off-rent call | 1 | Trackunit "every asset in one view" `[S]`; Procore equipment `[S]`; Tenna `[M]` | Rental leakage `[S]`; late returns `[S]` | **Killed: aggregator; mostly a rule.** |
| 11 Truck/van warranty-claimable | 3 | Fleetio AI Service Advisor reviews work for "warranty opportunities", GA Sept 2026 `[S]`; Motive warranty tracking `[S]`; ServiceUp checks warranty requirements `[S]`; Element AI `[S]` | 8–20% recoverable, 30–50% captured `[S, vendor]` | **Killed: shipped in 2026.** |
| 12 Transit bus warranty-recoverable | 2 | Transit EAMs (Trapeze, AssetWorks) not checked; FleetRabbit pitches transit `[S, vendor]` | FTA treats an agency without a recovery system as deficient `[S]`; TTC and Toronto audits `[S]`; OCTA audit found claim values undocumented `[S]` | **Weak survivor (pick 3).** |
| 14–15 Wind and BESS availability | 3 | Bazefield "automatic allocation from SCADA events", IEC and contractual `[S]`; Clir recalculates contractual availability "rather than the OEM's" and flags mislabelled downtime; Clir BESS warranty evidence with operator-cause exclusion `[S]` | LTSA caps `[S]` | **Killed: aggregator ships it.** |
| 16 Forklift impact lockout | 1 | Powerfleet ML impact sensor, metrics "normalized and unbiased for any fleet and any mix of vehicles" `[S, vendor]`; SIERA.AI; Trio Mobil `[S]` | — | **Killed.** Also largely perception (impact sensing). |
| 17 Kitchen equipment dispatch | 1 | Corrigo Self-Help (snippet, page not pinned), Aquant, FieldProxy, Vixxo, ServiceChannel `[S]` | Re-dispatch costs `[S]` | **Killed: crowded.** |
| 18 Refrigerant leak (indirect ALD) | 2 | Axiom Cloud software-only, CARB-listed ALD, vendor-neutral `[S, vendor]`; Copeland RLDS `[S]` | EPA ALD ≥1,500 lb from 1 Jan 2026 `[S]`; EPA intends to propose ER&R changes (May 2026) `[S]` | **Killed: incumbent; rule under review.** |
| 19 ATM dispatch | 1 | Diebold advisor predefines each status as first line / second line / cash `[S]`; ESQ OperationsBridge multi-vendor `[S]` | — | **Killed: rule + aggregator.** |
| 20 Traffic detector degradation | 1 | UDOT open-source ATSPM watchdog `[S]` | Oregon DOT: tools detect total failures, "not able to assess data quality" `[S]` | **Killed.** Statistics on counts, public budgets. |
| 21 Water AMI exceptions | 1 | Vendor analytics; utilities buy one vendor's meters and software `[S]` | — | **Killed: not a mixed fleet in practice.** |
| 22 AMR stoppage attribution | 1 | Fleet masters (SYNAOS, NAiSE, idealworks) certified with OTTO `[S]`; MiR adapter `[S]` | Not found | **Killed for now.** Few truly mixed sites; the master owns state. |
| 23 Downtime reason codes | 1 | MachineMetrics categorises from I/O, alarm codes and alarm text `[S]`; Shoplogix prompts with likely reasons `[S]` | — | **Killed: crowded.** |
| 24 Mining CAS interactions | 2 | Hexagon CAS Analytics alarm analysis on 65k units `[S]` | WMC paper: interpreting alerts in context "remains challenging" `[S]` | **Killed: inputs inside the CAS vendor.** |
| 25 Pharma excursion disposition | 1 | Elpro and logger platforms `[S]` | Lots discarded without risk assessment `[S]` | **Killed: rule once the stability budget is known.** |
| 26 ISOBUS fault attribution | 2 | AEF database and Task Validator `[S]`; dealer tools | "Electronic finger pointing" `[S]` but evidence mostly 2016–2019; AEM 2025 says early problems eased `[S]` | **Killed: stale pain, no money.** |
| 27–28 Aircraft contact; damage-source attribution | 11 + 5 fetch attempts (3 read) | Proemion: impact detection, automated incident reporting, records for "disputed damage claims"; page does not classify aircraft contact `[F]`. Undagrid: location only, 8,500 trackers at Schiphol `[S]`. ACG impact + gyro events `[S]`. Oshkosh AeroTech proximity detection `[S]`. Assaia: video turnaround timestamps, no contact detection found `[S]`. Patents only for damage-source estimation `[S]` | $10B a year by 2035 without enhanced GSE `[F]`; unreported damage is the highest flight-safety risk (NLR for EASA) `[S]`; concealed tug strike → DC-9 depressurisation `[S]` | **Survives (pick 1).** |
| 29 Delay-code attribution | 3 + 1 fetch | No product found that assigns codes or responsibility `[S]`; Assaia data used to "investigate airline customer complaints" `[S]` | Bonus-malus contracts penalise the responsible party `[F]`; SLA penalties per delay code (Bologna) `[S]`; "equipment availability" clauses cause disputes `[S]` | **Conditional survivor (pick 2).** |
| 30 Training-aircraft hidden damage | 3 | NGAFID (free, FAA-backed flight-data tool) `[S]`; academic G1000 FDM work `[S]`; no commercial maintenance verdict found | Unreported hard landings caused gear and firewall damage `[S]`; prop strikes evident in data `[S]` | **Weak survivor (pick 4).** |

## 3. Top 5 (ranked; opinion)

### 1. Aircraft-contact verdict across mixed GSE and boarding bridges — `physical-ai`

- **Pitch.** Turn every impact, hard stop or proximity breach from a mixed GSE and bridge fleet into a calibrated "possible aircraft contact: inspect before departure" call, with abstain sending a walkaround.
- **Buyer.** Ground handlers' safety and technical directors (Swissport, Menzies, dnata, WFS, airline-owned handlers). Airport operators that host many handlers are a second buyer, especially where they already collect vehicle data (HKIA). Airlines' ground-damage managers are a third.
- **Typed decision.** Per GSE or bridge event: aircraft contact likely / not / abstain, plus contact zone (door sill, cargo door, fuselage). Second decision on the same data: for a dent found later, which turnaround and unit is the likely source, or abstain.
- **Inputs.** GSE impact and IMU events, speed and docking state, proximity-sensor logs on enhanced GSE, stand position, and whether an aircraft was on stand (AODB or A-CDM). All structured.
- **Why no OEM or aggregator owns it.** GSE comes from many makers (TLD, Oshkosh AeroTech/JBT, Textron, Mallaghan, Schopf). Handlers mix fleets and telematics retrofits, and airports mix handlers. Telematics vendors log impacts but stop there: Proemion documents impacts for "disputed damage claims" and does not classify aircraft contact `[F]`. Undagrid tracks location only `[S]`. The aircraft-side truth (turnaround, stand, damage reports) sits with the airline and airport. No vendor sees both sides.
- **Evidence (dated).**
  - IATA, 8 May 2024: ground damage "could reach $10 billion by 2035"; 75% enhanced GSE (belt loaders, cargo loaders, stairs, bridges) would cut expected cost per turn by 42% `[F]`.
  - AIN, 12 Dec 2022: cost would "double over the next 15 years, to $9.7 billion" `[F]`.
  - About $5B a year today `[S]`; IATA 2024 presentation: four GSE types cause over 40% of cost; stairs ~$620M, belt loaders ~$610M `[S]`; set-aside $580 per widebody flight, $74 per narrowbody `[S]`.
  - IATA IDX: over 5,800 GSE-caused damage events (including bridges) in three years `[S]`.
  - NLR study for EASA (2007): unreported damage "poses the highest risk to flight safety" `[S]`. Safety Sense BART n.170 and FlightGlobal: a concealed tug strike led to a DC-9 depressurisation `[S]`.
  - SGHA Article 8: handler liability capped around $750k narrowbody / $1.5M widebody (2021 source) `[S]`.
  - HKIA requires all motorised airside vehicles and GSE to install the airport's tracking system or send ID, location and speed to it `[S]` (year not stated).
- **Incumbents checked.** Proemion `[F]`; Undagrid `[S]`; Adveez (tracking, maintenance, access; no impact found) `[S]`; Access Control Group (impact + gyro events) `[S]`; Oshkosh AeroTech aircraft proximity detection `[S]`; Brigade (camera, perception) `[S]`; Assaia (video timestamps, no contact detection found) `[S]`; Samsara and Motive generic `[S]`. Not checked: TLD and Textron OEM telematics, Mallaghan, Searidge, airline in-house tools.
- **D-003 fit.** In. It interprets sensing for a business payer, and it is fleet operations for physical equipment.
- **Market size (estimate).** About 100k motorised GSE and bridges at the ~200 largest airports `[M]` × $10–25 per unit per month ≈ $12–30M a year. Cross-check on value: cutting 5% of a ~$5B annual loss is ~$250M; capturing 5–10% of that is $12–25M. Modest.
- **Biggest doubt.** The sensing may not support the decision. Light contact at docking speed, the dangerous case, may not register as an impact on GSE accelerometers, which would make this a perception problem. The party holding the data (the handler) also pays the damage up to the cap and may not want a record. Airport mandates seen so far cover location and speed, not impacts.

### 2. Turnaround delay-attribution verdict — `physical-ai` (partial)

- **Pitch.** For every delayed departure, propose the IATA delay code and the responsible party from turnaround milestones, GSE availability and breakdown events, and message history, with abstain for real disputes.
- **Buyer.** Airline station and network performance teams; handlers defending against penalties; airports running SLAs.
- **Typed decision.** Delay code (choice) + responsible party (handler / airline / airport / other) + abstain.
- **Why no OEM or aggregator owns it.** The evidence is split: GSE telematics sit with handlers, milestones with the airport (A-CDM) or a video vendor, and movement messages with the airline. Codes are typed by people in station or ops control.
- **Evidence.** Bonus-malus contracts penalise the party causing the delay (Isarsoft explainer, 1 Jun 2024) `[F]`. Bologna airport's 2020–23 SLA ties penalties to delays per IATA code attributed to the airport company `[S]`. Commentary on AHM 803: "equipment availability" clauses cause disputes `[S]`. Assaia's 2026 report: turnarounds average 11 minutes longer than planned, seven quarters running `[S]`. IATA's ground-ops digitalisation group has a delay-codes sub-group (2024) `[S]`.
- **Incumbents checked.** Assaia (data used to investigate complaints) `[S]`; Isarsoft (video analytics, no attribution product) `[F]`; SITA delay alerts `[S]`. Not checked: airline ops-control suites (Lufthansa Systems, Sabre, Amadeus), INFORM GroundStar, IATA's own work.
- **D-003 fit.** Partial. It interprets sensor-derived milestones, but most inputs are operational messages.
- **Market size (estimate).** A few hundred large stations × $20–60k a year ≈ $5–20M.
- **Biggest doubt.** The money per decision is small and codes are settled in commercial reconciliation, not per item. The best milestone data sits inside Assaia or A-CDM systems, the exact pattern that killed earlier ideas.

### 3. Transit bus warranty-recovery verdict — outside D-003 (weak)

- **Pitch.** Read every bus work order with its fault codes and say whether it is claimable, from whom (bus OEM or component maker such as engine, transmission, HVAC or drive), and by when.
- **Buyer.** Transit agency maintenance and warranty administrators.
- **Typed decision.** Claimable from bus OEM / from component supplier / not claimable / abstain.
- **Why no OEM owns it.** Agencies run mixed bus OEMs and component suppliers. Each OEM's warranty portal sees only its claims and has no reason to surface more.
- **Evidence.** TCRP synthesis: FTA treats an agency as deficient without a recovery system or if it pursues claims lazily; repairs get "buried" in inspection work orders `[S]`. Toronto audit: up to $2.6M potentially missed (2019) `[S]`. OCTA audit: claim values lacked supporting documentation `[S]`. Vendor claim of $4,850 recovered per bus a year `[S, vendor]`.
- **Incumbents checked.** Fleetio, Motive, ServiceUp and Element already ship warranty checks in general fleets `[S]`. Not checked: Trapeze EAM, AssetWorks, Clever Devices, Hexagon EAM.
- **D-003 fit.** Weak. The input is mostly text plus J1939 codes; this is maintenance administration, not sensing.
- **Market size (estimate).** ~65k buses × $50–150 per bus a year ≈ $3–10M.
- **Biggest doubt.** Fleetio already shows the decision is a feature. Transit EAM vendors are likely to copy it, and the evidence of loss is old.

### 4. Training-aircraft hidden-damage verdict — `physical-ai` (weak)

- **Pitch.** After every training flight, read the avionics and engine-monitor log and call "inspect before next flight" for a likely hard landing, prop strike or overstress the student did not report.
- **Buyer.** Directors of maintenance and safety at flight schools and university programmes with mixed Cessna, Piper and Diamond fleets.
- **Typed decision.** Inspect yes / no / abstain, plus event type.
- **Why no OEM owns it.** Schools mix airframes and avionics. OEM manuals often define a hard landing only by a pilot logbook entry `[S]`, so the OEM has no detection duty.
- **Evidence.** AOPA: unreported hard landings led to gear and firewall damage; NTSB notes such events are common on trainers `[S]`. AOPA 2022: a school's data clearly showed porpoised landings with prop strikes `[S]`. One school's 28,935 flights paired with maintenance logs (arXiv 2022) `[S]`.
- **Incumbents checked.** NGAFID (free, FAA-backed) `[S]`; academic G1000 FDM `[S]`. Not checked: CloudAhoy, Flight Schedule Pro, Garmin, Savvy Aviation.
- **D-003 fit.** In. It is sensing interpretation for a maintenance payer.
- **Market size (estimate).** ~15–20k training aircraft in the US `[M]` × $20–50 a month ≈ $4–12M.
- **Biggest doubt.** A small, cash-poor market with a free tool. Prop strikes at low power may not show in the data.

### 5. Transit and airport escalator/elevator outage attribution — `physical-ai` (weak; borderline building systems)

- **Pitch.** Classify every outage on a contracted escalator or elevator portfolio as maintainer-attributable or excluded (vandalism, water ingress, power, misuse), so penalties and credits rest on a record, not on the contractor's own log.
- **Buyer.** Vertical-transportation managers at transit agencies and airports.
- **Typed decision.** Counts against contractor yes / no / abstain, plus cause.
- **Why no OEM owns it.** Portfolios mix makes, and the maintainer, often an OEM, is the counterparty.
- **Evidence.** WMATA runs nearly 1,000 units; WMSC audit October 2025 `[S]`. NYC Comptroller: outages not all recorded, data not credible `[S]`. Sound Transit: unreported downtime cut 90% after process changes `[S]`. Contracts exclude vandalism `[S]`.
- **Incumbents checked.** Lift AI (any make; compliance and spend management) `[S]`; SafeLine Orion `[S]`. Not checked: agency SCADA vendors; elevator consultants' tools.
- **D-003 fit.** In as sensing interpretation, but next to building automation, which D-002 parks.
- **Market size (estimate).** ~10–20k transit and airport units in North America `[M]` × $20–50 a month ≈ $2–12M.
- **Biggest doubt.** Lift AI already sells independent monitoring with compliance reporting to owners; the buyer count is small.

## 4. Evidence

All accessed 2026-12-20. `[S]` rows rest on search snippets.

| Claim | Source | Source date | Mark |
|---|---|---|---|
| IATA: ground damage could reach $10B a year by 2035; 75% enhanced GSE incl. bridges cuts expected cost per turn by 42%; belt loaders, ULD loaders, stairs named | [IATA press release](https://www.iata.org/en/pressroom/2024-releases/2024-05-08-01/) | 2024-05-08 | F |
| Cost would double over 15 years to $9.7B | [AIN](https://www.ainonline.com/aviation-news/air-transport/2022-12-12/anti-collision-equipment-needed-cut-ground-support-damage) | 2022-12-12 | F |
| Ground damage ~$5B a year | [The Will](https://thewillnews.com/iata-puts-cost-of-aircraft-ground-damage-at-5b-annually/) | undated | S |
| Four GSE types >40% of cost; stairs ~$620M, belt loaders ~$610M | [IATA GMD 2024 presentation](https://www.iata.org/en/iata-repository/pressroom/presentations/digitalization-operations-safety-gmd-2024) | 2024 | S |
| Set-aside $580 per widebody flight, $74 narrowbody, $19 regional | AIN (as above; paywalled section) | 2022-12-12 | S |
| IDX: >5,800 GSE-caused damage events incl. bridges in three years | [IATA safety issue 130](https://ic.iata.org/capture/safety-issue/130) | undated | S |
| Unreported damage poses the highest flight-safety risk | [NLR CR 2007-961 for EASA](https://www.easa.europa.eu/sites/default/files/dfu/NLR-CR-2007-961.pdf) | 2007 | S |
| Concealed tug strike; dent danger on pressurisation | [Safety Sense BART n.170](https://gcs-safety.com/wp-content/uploads/2020/12/Safety-Sense-BART-n.-170.pdf); [FlightGlobal](https://www.flightglobal.com/dc-9-depressurised-after-ramp-crew-covered-up-tug-strike/84369.article) | ~2020; undated | S |
| Proemion: impact detection, automated incident reporting, records for disputed damage claims; no aircraft-contact classification on page | [Proemion GSE](https://www.proemion.com/en/solutions/industry/ground-support-equipment.html) | © 2026 | F |
| Undagrid: 8,500 trackers at Schiphol; KLM and Schiphol investors; no impact detection found | [KLM news](https://news.klm.com/klm-and-schiphol-invest-in-dutch-startup-undagrid/); [DEKRA](https://www.dekra.nl/en/undagrid/) | undated | S |
| ACG impact sensors with gyros record events | [AviationPros](https://www.aviationpros.com/gse/gse-parts-components/gse-parts-accessories/article/21146562/protect-equipment-from-abuse) | undated | S |
| Oshkosh AeroTech aircraft proximity detection | [Oshkosh AeroTech](https://oshkoshaerotech.com/aircraft-proximity-detection-apd-06-18-24) | 2024-06-18 (from URL) | S |
| HKIA requires tracking on all motorised airside vehicles and GSE, or a feed of ID, location, speed | [Airside International](https://www.airsideint.com/issue-article/keeping-in-touch/) | undated | S |
| SGHA handler liability caps ~$750k / $1.5M | [WTW](https://wtwco.com/en-us/insights/2021/07/corporate-aviation-operators-and-ground-handling-losses) | 2021-07 | S |
| Patent: estimate damage source among GSE | [US 9,676,493](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9676493) | undated | S |
| Assaia: camera milestones; $26.6M Series B | [Pulse 2.0](https://pulse2.com/assaia-26-6-million-series-b/amp/) | 2025-12 | S |
| Assaia data used to investigate airline complaints (Ljubljana) | [Assaia](https://assaia.com/customer-stories/ljubljana-airport-reduces-ground-delays-by-4-minutes-per-flight-with-assaia) | undated | S |
| Turnarounds average 11 min over plan, seven quarters | [AviationPros](https://www.aviationpros.com/ground-support-worldwide/ground-handling/news/55411432/study-finds-aircraft-turnarounds-average-11-minutes-longer-than-planned) | 2026 | S |
| Bonus-malus contracts penalise responsible party; Isarsoft sells video analytics | [Isarsoft](https://www.isarsoft.com/knowledge-hub/delay-code) | 2024-06-01 | F |
| SLA penalties per IATA delay code | [Bologna Airport SLA](https://www.bologna-airport.it/System/files/2018/TariffeAviation/SLA-2020-2023-finale-per-sito.pdf) | 2020–23 | S |
| "Equipment availability" clauses cause disputes | [AHM 803 commentary](https://sassofia.com/wp-content/uploads/2024/12/Comments-and-Notes-Ref-IATA-AHM803-Service-Level-Agreement.pdf) | 2024-12 | S |
| IATA ground-ops digitalisation group with delay-codes sub-group | [ICAO APAC workshop](https://www.icao.int/sites/default/files/APAC/Meetings/2024/2024%20Ground%20OPS%20Workshop/5-Presentations/Ground-Operations-Workshop-5-6-Aug-2024.pdf) | 2024-08 | S |
| CEC 97% per-port uptime adopted 8 Oct 2025, effective 1 Apr 2026; first report due 31 Jan 2027 | [CEC](https://www.energy.ca.gov/programs-and-topics/programs/clean-transportation-program/ev-charger-data-and-reliability-standards); [CEC-600-2026-034](https://www.energy.ca.gov/sites/default/files/2026-11/CEC-600-2026-034.pdf) | 2025–2026-11 | S |
| NEVI standards kept in revised guidance | [FHWA](https://highways.dot.gov/newsroom/president-trumps-transportation-secretary-sean-p-duffy-unveils-revised-nevi-guidance); [Atlas fact sheet](https://atlaspolicy.com/wp-content/uploads/2026/07/NEVI-Status-Update-Fact-Sheet.pdf) | 2025-08; 2026-07 | S |
| $503,756,000 of unobligated NEVI funds transferred (Feb 2026) | search summary on NEVI status; source page not pinned (likely the Atlas fact sheet) | 2026-02 | S |
| Monta Session analyzer: OCPP 1.6/2.0/2.0.1, any charger brand, root cause | [Monta](https://monta.com/en-us/?p=5912); [Monta AI](https://monta.com/en-us/products/monta-ai/) | undated | S |
| ChargeLab Spark AI parses OCPP logs | [ChargeLab](https://chargelab.co/blog/introducing-spark-ai-chat) | undated | S |
| Driivz survey: vehicle compatibility 45%, hardware 42% of failed sessions | [Driivz](https://driivz.com/blog/ai-in-ev-charging-improving-charging-success-rates/) | undated | S |
| ChargerHelp pre-dispatch intelligence; multi-visit repairs median 32 days | [ChargerHelp](https://www.chargerhelp.com/post/intelligence-before-dispatch/); [MarketScale](https://www.marketscale.com/industries/transportation/chargerhelps-2026-data-puts-multi-visit-ev-charger-repairs-at-a-median-32-days) | 2026 | S |
| Truck roll ~$500–700 (vendor) | [Franklin Fueling](https://franklinfueling.com/en/this-is-franklin/whats-trending/how-much-are-ev-charger-outages--truck-rolls-costing-you) | undated | S |
| Paren reliability 93% (2025) | [Electrek](https://electrek.co/2026/04/23/ev-fast-charging-is-stabilizing-in-the-us-heres-what-changed/) | 2026-04-23 | S |
| Lift AI any make; compliance and spend management; 400 units with an independent ISP | [CB Insights](https://www.cbinsights.com/company/lift-ai); [Elevator World](https://elevatorworld.com/news/daily-news/companies-partner-on-largest-independent-elevator-iot-deployment-in-north-america/) | 2023 | S |
| SafeLine Orion brand-agnostic | [SafeLine](https://www.safeline-group.com/en/news/why-true-independence-in-lift-monitoring-matters) | undated | S |
| Vandalism excluded; vendor must flag vandalism | [DC Courts spec](https://www.dccourts.gov/sites/default/files/solicitations/PM-and-Repair-Specification-Revised.pdf) | undated | S |
| WMATA ~1,000 units; WMSC audit | [WMSC](https://wmsc.gov/wp-content/uploads/2025/10/2025.10.15-WMSC-Audit-of-Elevators-and-Escalators-Final-Report-1.pdf) | 2025-10-15 | S |
| NYCT outage data not credible | [NYC Comptroller](https://comptroller.nyc.gov/reports/follow-up-audit-report-on-new-york-city-transits-efforts-to-inspect-repair-and-maintain-elevators-and-escalators) | undated | S |
| Sound Transit cut unreported downtime 90% | [Mass Transit](https://www.masstransitmag.com/technology/computer-hardware-software/blog/55398492/how-sound-transit-improved-escalator-and-elevator-reliability) | 2026 | S |
| Philips uptime tiers; written notice; sole remedy | [Philips terms](https://www.usa.philips.com/c-dam/b2bhc/us/terms-conditions/general-customer-service-terms-and-coditions-rev22.pdf) | 2025 | S |
| Multi-vendor MRI monitoring (Cold-TRAC); quench refill $30–50k | [DOTmed](https://www.dotmed.com/legal/print/story.html?nid=48624) | ~2019 | S |
| Fleetio AI Service Advisor reviews warranty opportunities; GA Sept 2026 | [Fleetio](https://www.fleetio.com/resources/press/fleetio-expands-ai-service-advisor-to-save-fleets-2-5-hours-per-repair) | 2026-09 | S |
| Motive warranty tracking | [Fleet Equipment](https://www.fleetequipmentmag.com/motive-maintenance-ai-fleet-repair/) | 2026 | S |
| ServiceUp checks warranty requirements | [Work Truck](https://www.worktruckonline.com/news/serviceup-adds-ai-repair-agents-to-automate-fleet-maintenance-workflows) | 2026 | S |
| Element AI decision support incl. warranty | [Automotive Fleet](https://www.automotive-fleet.com/articles/how-element-uses-ai-to-streamline-fleet-maintenance-decisions) | 2026 | S |
| 8–20% recoverable, 30–50% captured (vendor) | [OxMaint](https://oxmaint.com/industries/fleet-management/fleet-warranty-claim-tracking-process-for-parts-and-labor-recovery-comparison-guide) | undated | S |
| Toronto: up to $2.6M warranty savings potentially missed | [Global News](https://globalnews.ca/news/6053357/auditor-general-report-city-of-toronto-fleet-vehicles) | 2019 | S |
| FTA warranty-recovery expectations; repairs buried in PMI work orders | [TCRP synthesis](https://www.nap.edu/read/22410) | undated | S |
| TTC audit: maximise bus warranty recovery | [Toronto Auditor](https://www.toronto.ca/legdocs/mmis/2014/au/bgrd/backgroundfile-67395.pdf) | 2014 | S |
| OCTA audit: claim values undocumented | [OCTA](https://www.octa.net/pdf/IntAud-09-12-18-Warranty-Administration.pdf) | ~2009 | S |
| $4,850 recovery per bus (vendor) | [FleetRabbit](https://fleetrabbit.com/industry/passenger-transit/transit-maintenance-history-software-for-agencies) | undated | S |
| Bazefield automatic allocation from SCADA events | [Bazefield](https://product.bazefield.com/core.html) | undated | S |
| Clir independent contractual availability; BESS warranty evidence | [Clir](https://www.clir.eco/new-standard-contractual-availability); [Clir BESS](https://www.clir.eco/bess) | undated | S |
| BESS LTSA caps 1–3× annual fee | [POWER](https://www.powermag.com/bess-bankability-managing-commercial-risk-in-utility-scale-bess-projects/) | undated | S |
| Powerfleet ML impact sensor normalised for any vehicle mix | [Powerfleet white paper](https://www.powerfleet.com/wp-content/uploads/2024/08/WP_In-Waewhouse-Impact-Mgmt_EN_0824.pdf) | 2024-08 | S |
| SIERA.AI lockout after high-G impacts | [SIERA.AI](https://www.siera.ai/blog/5-step-response-plan-for-high-g-forklift-impacts/) | undated | S |
| Restaurant repair AI: ServiceChannel, Vixxo, Aquant, FieldProxy | [ServiceChannel](https://servicechannel.com/blog/ai-signal-driven-restaurant-facilities/); [Vixxo](https://www.vixxo.com/facilities-management-news/how-a-vixxo-ai-agent-cut-coffee-equipment-repair-review-time-from-three-hours-to-five-minutes); [Aquant](https://aquant.ai/industries/food-equipment); [FieldProxy](https://www.fieldproxy.ai/ai-agents/restaurant-equipment-repair-ai) | 2025–26 | S |
| Rental leakage; Trackunit one view; late returns | [Procore](https://www.procore.com/en-ae/blog/putting-your-iron-to-work); [Trackunit](https://trackunit.com/solutions/fleet-utilization/); [United Rentals](https://www.unitedrentals.com/project-uptime/expertise/6-ways-boost-your-equipment-utilization) | undated | S |
| EPA ALD ≥1,500 lb; EPA to propose ER&R changes | [EPA fact sheet](https://www.epa.gov/system/files/documents/2026-01/er-r-fact-sheet-ald-2026-01-13.pdf); [Holland & Knight](https://www.hklaw.com/en/insights/publications/2026/05/epa-finalizes-changes-to-technology-transitions-provisions-of-the-aim-act) | 2026-01; 2026-05 | S |
| Axiom Cloud software-only ALD, CARB-listed; Copeland RLDS | [Facilities Dive](https://www.facilitiesdive.com/news/axiom-cloud-earns-patent-for-ai-leak-detection-technology/753707/); [Copeland](https://climate.emerson.com/en-ca/products/controls-monitoring-systems/facility-monitoring/remote-leak-detectors) | undated | S |
| Diebold advisor; ESQ multi-vendor ATM platform | [Diebold](https://www.dieboldnixdorf.com/en-us/-/media/diebold/files/mesa-terms-sow/atm-monitoring-advisor); [ATM Marketplace](https://www.atmmarketplace.com/companies/showcases/esq-business-services/products/meet-the-operationsbridgetm-platform) | undated | S |
| Detector tools miss data-quality failures; ATSPM watchdog | [Oregon DOT SPR 837](https://www.oregon.gov/odot/Programs/ResearchDocuments/SPR837DetectorMalfunctionFinalReport.pdf); [UDOT ATSPM](https://udottraffic.utah.gov/ATSPM/Images/ATSPM_User%20Case%20Examples_Manual_20200128.pdf) | 2020 (UDOT) | S |
| VDA 5050 3.0 (Mar 2026); OTTO certified with SYNAOS, NAiSE, idealworks | [idealworks](https://idealworks.com/de/news/vda5050-300-release-march-2026); [A3](https://www.automate.org/robotics/news/otto-adds-vda-5050-certifications-to-support-mixed-fleet-deployments-otto-motors) | 2026-03 | S |
| MachineMetrics and Shoplogix automatic downtime categorisation | [MachineMetrics docs](https://docs.machinemetrics.com/docs/product-guides/automatic-downtime-categorization-guide); [Shoplogix](https://shoplogix.com/blog/automated-downtime-categorization-tools/) | undated | S |
| Hexagon CAS Analytics; 65k CAS units; alert interpretation "remains challenging" | [Hexagon](https://hexagon.com/products/hxgn-mineprotect-cas-analytics); [WMC paper](https://iimp.org.pe/WMC/actas/Track-1-AI-and-Data-Driven-Decision-Making/368/) | undated | S |
| Excursion release/quarantine is a defined assessment | [Elpro](https://elpro.com/en/learn/documenting-temperature-excursions) | undated | S |
| ISOBUS finger-pointing; AEM 2025; AEF Task Validator | [Farmer's Weekly](https://www.farmersweekly.co.za/agri-technology/machinery-equipment/getting-tractors-and-implements-to-talk-to-each-other/); [AEM](https://www.aem.org/news/ag-equipment-interoperability-expands-potential-for-sustainability); [Power Progress](https://www.powerprogress.com/news/aef-task-validator-identifies-incompatibility-issues/8024258.article) | 2025-04 (AEM) | S |
| Unreported hard landings caused gear and firewall damage | [AOPA](https://www.aopa.org/news-and-media/all-news/2015/february/flight-training-magazine/accident-report) | 2015-02 | S |
| School data showed prop strikes | [AOPA](https://www.aopa.org/training-and-safety/flight-schools/flight-school-business/newsletter/2022/august/15/manage-flight-safety) | 2022-08-15 | S |
| OEM manuals: only a pilot logbook entry defines a hard landing | [NBAA](https://nbaa.org/aircraft-operations/safety/safety-data-collection-analysis-and-sharing/flight-data-monitoring-fdm/case-studies-of-flight-data-monitoring-fdm-programs/) | undated | S |
| NGAFID as a GAJSC tool | [FAA Safety Briefing](https://www.faa.gov/sites/faa.gov/files/JanFeb2026.pdf) | 2026-01 | S |
| One school: 28,935 flights with maintenance logs | [arXiv 2210.07317](https://www.arxiv.org/pdf/2210.07317) | 2022 | S |

## 5. Not verified

- Whether GSE accelerometers or enhanced-GSE proximity logs register low-speed aircraft contact. This is the crux of pick 1 and needs a handler's raw event data.
- Whether TLD, Textron, Oshkosh AeroTech or Mallaghan OEM telematics, or any airline in-house tool, already classifies aircraft contact.
- The IATA IDX figure and the $5B annual cost; IATA pages refused the fetch.
- The year of the HKIA tracking mandate and whether it covers impact data.
- Bonus-malus penalty sizes in airline–handler SLAs.
- Transit EAM vendors' warranty features (Trapeze, AssetWorks, Hexagon EAM).
- Commercial GA flight-data vendors (CloudAhoy, Flight Schedule Pro, Savvy) for hard-landing flags.
- Trackunit, Tenna and EquipmentShare AI features for AEMP fault codes (row 10 marked `[M]`).
- All fleet sizes and volumes marked `[M]`; all market sizes are estimates.

## 6. Notes for the next round

- **Mixed fleets grow their own aggregator.** Wherever money is large (chargers, wind, storage, fleets, refrigeration), an OEM-neutral platform already exists and has shipped AI in 2025–26. Treat "no OEM owns it" as necessary, not sufficient.
- **Boundary decisions are the residue.** The one survivor sits where one owner's equipment touches another owner's asset (GSE on aircraft). Other equipment-on-asset boundaries to test: cranes on vessels at berths, yard trucks on trailers, dock equipment on trailers, robots on racking in multi-tenant warehouses, contractor plant on utility lines. Check each against idea 1 (insurer evidence) and idea 2 (counter verdict) before hunting.
- **Neutral hosts are the buyer to look for.** Airports, ports and transit agencies collect data from many owners' equipment. HKIA's tracking mandate is the pattern: a host that already compels data sharing can buy a verdict on that data.
- **Watch the perception trap.** Contact and impact verdicts can collapse into sensing problems. The first vetting test for pick 1 should be raw event data, not desk research.
