# Recent YC physical AI startups mostly sell camera software, no-capex robots and robot data; five of our top 20 already face a YC company on the same job

- **Space:** physical-ai
- **Date:** 2026-12-17
- **Type:** competitor map
- **Status:** draft

**This is a desk scan of YC directory text plus web checks. There was no customer contact. Company facts are mostly self-reported. Overlap calls and idea seeds are opinion. Shortlist, park and reject calls belong to the repo owner.**

## Summary

- **Answer:** The scan covers six batches from Winter 2025 to Fall 2026; Winter and Spring 2026 are left out. In those six, researchers kept 167 physical AI companies out of 340 keyword candidates [Y02]. About 19 sell mainly to consumers (estimate). The rest sell to businesses or government. Physical-world companies were about 7–10% of each 2025 batch and about 19% of Summer and Fall 2026 [Y03]. YC's Requests for Startups went from one or two physical items in Summer 2025 to about half the list in Summer 2026 [Y07, Y08, Y10]. **Winter and Spring 2026 (101 candidates) are not covered.**
- **Patterns:** The most common playbook is AI on cameras, meters or robots the buyer already owns, producing a record the buyer has to keep anyway. Many robots are sold without upfront cost to the buyer (per pick, per hour, monthly), often with a human fallback or a cash guarantee. A large group sells robot data, teleoperation and evals to labs. Disclosed rounds above YC's check are spread across that supplier group, vertical sensing and defence. Two of the four acquisitions found were vertical sensing companies (Kirana AI, Nexa Labs) [Y19, Y35].
- **Overlap:** Five of our top 20 face a YC company doing the same job:
  - Slip Log: Kirana AI, since acquired.
  - Facility fall detection: Semiotic.
  - Tree Sway: Kanopy.
  - Laundry robot: OS3 and Parametric.
  - Weed control: Red Barn, which builds a whole robot rather than a retrofit.

  Dock Witness meets Dream on the same job for a different asset. Camera platforms that take plain-English tasks (OpenVector, OnDeck, Conntour) could cover parts of every camera idea. The other 14 ideas have no direct YC competitor in the covered batches. That says nothing about their markets or about non-YC competitors.
- **Inspiration (opinion):** The strongest seeds are:
  - install capture for heat pumps, on the Bayworks pattern;
  - equipment tracking plus automatic drying logs for restorers, on the Norra pattern;
  - freight-claim search on existing dock cameras;
  - a slip-and-spill add-on sold through security integrators, on the Synara pattern.
- **Limits:** Directory text is founder marketing, and most traction figures are self-reported or come from aggregators. Who bought Kirana AI and Nexa Labs is unknown. Non-YC competitors were not rechecked in this scan.

## Question

Which Y Combinator startups from the Winter 2025 to Fall 2026 batches work on physical AI? That covers robots and machines, hardware devices and retrofits, AI-interpreted sensing, and enablers sold to robotics or hardware companies. What patterns do they show? How do they overlap with the top 20 in the [viability and cap ranking](2026-12-17-viability-and-cap-ranking.md), which was built from the [gadget idea sprint](2026-12-16-gadget-idea-sprint.md) and two sibling reports? And what new or sharpened ideas do they suggest for a two-founder team?

Research notes: [2026-12-17 YC physical AI notes](../sources/2026-12-17-yc-physical-ai-notes/). There is one file per batch pair plus one on YC's thesis and outcomes.

## Findings

### 1. Coverage and method

**Source.** The source is a community mirror of the YC directory, [yc-oss/api](https://github.com/yc-oss/api): file all.json, 6,417 companies, fetched 2026-12-17 [Y01]. The mirror copies founder-written directory text and may lag YC's live site. Batch labels used here:

| Label | Batch |
|---|---|
| W25 | Winter 2025 |
| X25 | Spring 2025 |
| S25 | Summer 2025 |
| F25 | Fall 2025 |
| W26 | Winter 2026 |
| X26 | Spring 2026 |
| S26 | Summer 2026 |
| F26 | Fall 2026 |

**Method.** The steps were:
1. A keyword and industry pre-filter produced candidates for each batch.
2. A researcher for each batch or batch pair triaged every candidate by hand as keep, borderline or drop.
3. The same researcher scanned the rest of the batch for misses.
4. The researcher web-checked the most relevant companies [Y02].

**What counts as physical AI:**
- robots and machines;
- hardware devices and retrofits;
- AI that interprets sensor data, including software on cameras or sensors the buyer already owns;
- enablers sold to robotics or hardware companies.

**What was dropped:** pure hardware-design software, non-AI hard tech, medical imaging, and apps that only read summarised wearable data. Researchers drew the line slightly differently:
- The W25/X25 researcher set aside 7 hardware-design tools.
- The F26 researcher kept 4 hardware-development tools as enablers [Y02].

So per-batch counts are close but not strictly comparable.

| Batches | Companies in mirror | Pre-filter candidates | Kept after triage | Covered here |
|---|---|---|---|---|
| W25 + X25 | 165 + 143 | 67 | 24 | Yes |
| S25 + F25 | 168 + 146 | 71 | 37 (incl. 2 borderline, 1 miss) | Yes |
| **W26 + X26** | 197 + 191 | **101** | **—** | **No** |
| S26 | 226 | 98 | 48 (incl. 3 misses) | Yes |
| F26 | 239 | 104 | 58 (incl. 9 borderline) | Yes |
| Covered total | 1,087 | 340 | 167 | |

**Winter 2026 and Spring 2026 are not covered.** The research run for those two batches (101 pre-filtered candidates) failed and was not repeated. Their companies appear here only where another note picked them up:
- Avea Robotics and Prototyping.io (X26, both acquired) [Y12, Y13];
- Human Archive (W26) [Y87].

How W26 and X26 overlap with our top 20 is unknown. The batch-share figures in section 2 come from a separate fixed keyword rule run over the whole mirror, and they **do** include W26 and X26 [Y03].

**Other limits:**
- **False positives.** About half the pre-filter candidates were false positives: 53 of 98 in S26, mostly chips, space, energy, biotech and agent software [Y02].
- **Misses.** The filter missed few true positives: sotto (S25), and Edviro, Marble and Kebra (S26) [Y02].
- **Funding data.** Aggregator funding lines need care. Dealroom lists a "$125k seed" for nearly every S26 company. That is almost certainly YC's standard check, not an outside round [Y06].
- **Non-YC competitors.** These were not searched in this scan. Where this report names one, it is carried from the ranking report [Y89].

### 2. Trend: physical AI share and YC's requests

Under a fixed keyword rule (estimate), physical AI went from a niche to about a fifth of each batch in two years [Y03]:

| Batch | W24 | W25 | X25 | S25 | F25 | W26 | X26 | S26 | F26 |
|---|---|---|---|---|---|---|---|---|---|
| Companies | 248 | 165 | 143 | 168 | 146 | 197 | 191 | 226 | 239 |
| Core-rule matches | 7 | 12 | 11 | 16 | 12 | 25 | 25 | 42 | 46 |
| Share | 2.8% | 7.3% | 7.7% | 9.5% | 8.2% | 12.7% | 13.1% | 18.6% | 19.2% |

**The rule.** A company counts if its industry is "Manufacturing and Robotics" or its text mentions robots, humanoids, drones, sensors, UAVs, actuators or exoskeletons.

**How reliable it is.** The rule has a few false positives: about 3 of 46 F26 matches. It also misses companies that avoid those words. Hand triage found more (58 in F26), because it counts camera software [Y02, Y03].

**Absolute numbers.** The four 2026 batches hold about 138 matches against about 51 in 2025. That is 2.7 times more, while batches grew 1.4 times [Y04]. Two secondary Demo Day write-ups give similar shares for W26 and S26 [Y05].

YC's Requests for Startups (RFS) moved the same way. Item counts are the researcher's estimates, and most lists were read through secondary sources.

| RFS list | Physical-world items | Examples | Evidence |
|---|---|---|---|
| Summer 2025 | about 1–2 of 11–14 | Software tools to make robots; AI residential security | [Y07], secondary |
| Spring 2026 | about 0 of 8 (unverified) | Software-heavy | [Y08], secondary |
| Summer 2026 | about 7–8 of 15 | Robotic precision farming; counter-swarm drones; lunar manufacturing; semiconductor supply chain | [Y08], secondary |
| Fall 2026 | 4–5 of 13 | Defence essay by the US Army Secretary; AI for the aging population (incl. assistive robotics); operating systems for the physical world; data for the real world | [Y09], secondary |
| Winter 2027 (live 2026-12-17) | 6 of 11 | Robots made in America; financing for robots and data centers; vertical foundation models; data-center supply chain; air-gapped AI; space access | [Y10], YC page |

YC says the list is not an admission condition [Y10].

(Opinion) The asks favour supply chain, defence, data layers, fleet coordination and financing over consumer devices. Of our top 20, only the aging-related ideas sit near a named item: facility fall detection and Dose Companion.

YC's April 2026 Lightcone episode on robotics hosted Quan Vuong, co-founder of Physical Intelligence. He is a guest, not a YC partner. His advice [Y11]:
- pick one vertical;
- use cheap hardware;
- run mixed autonomy, with humans taking over, until unit economics break even.

He also named teleoperation and data collection as underbuilt.

**Money and exits so far.** Outcomes are early and small. These are the disclosed rounds above YC's standard check in the covered batches:

| Company (batch) | Type | Event | Evidence |
|---|---|---|---|
| Proception (W25) | Enabler: robot hand and data glove | $11M seed, Jun 2026 | Y28 |
| Nox Metals (S25) | Automated metal service centre (borderline: no AI described) | $11.5M seed | Y48 |
| Robocurve (S26) | Enabler: robot evals | $10M seed | Y15 |
| Mentra (W25) | Consumer smart glasses | ~$8M, Jul 2025 | Y29 |
| Conntour (W25) | Sensing: AI search on existing cameras | $7M seed, Mar 2026 | Y20 |
| Enhanced Radar (W25) | Sensing: its own airport audio hardware | $7M | Y22 |
| Albacore, Perseus (S25); Icarus (F25) | Defence | $6.5M and $6M; Icarus $25M reported, but one tracker shows $0.5M | Y47 |
| Aktoria Robotics (S26) | Enabler: teleoperation | $6M seed, Dec 2026 | Y14 |
| Marble (S26) | Restaurant inventory by phone camera | $5.5M seed | Y59 |
| Edviro (S26) | Software on existing building equipment | $4.2M seed | Y57 |
| Darwin Robotics (F25) | Data-center robots | $3.6M pre-seed | Y32 |
| Grip (S26) | Waste-sorting robot | $3M pre-seed, Dec 2026 | Y55 |

Four acquisitions turned up:
- **Kirana AI (X25)**, camera AI for grocers: listed as acquired, no acquirer named [Y19].
- **Nexa Labs (S25)**, a cattle health implant: listed as acquired, no acquirer named [Y35].
- **Avea Robotics (X26)**, teleoperation: bought by Foundry Robotics [Y12].
- **Prototyping.io (X26)**: reported to have gone to Prometheus, but not confirmed [Y13].

No terms are public, so these may be small deals or acqui-hires (opinion).

Context from just outside the window [Y16–Y18]:
- Ultra (S24) raised a $50M Series A for warehouse robots sold as a service.
- K-Scale Labs (W24) shut down its humanoid after failing to raise.
- Gecko Robotics (W16) reached a $1.25B valuation selling robot-collected inspection data.

### 3. The most relevant companies

This table lists forty companies. Each was chosen because it overlaps with our top 20 or is a clear example of a pattern. Defence is mostly left out, because it is of low relevance to a two-founder civilian team (opinion). The full lists are in the notes.

Traction labels: **(company claim)** means self-reported; **(news)** means a press report; **(aggregator)** means a funding tracker, unverified.

| Company | Batch | Category | Buyer | Business model | Traction (labelled) | Evidence |
|---|---|---|---|---|---|---|
| Kirana AI | X25 | Sensing: edge box on existing cameras | B: independent grocers | Not published | Listed as acquired; acquirer undisclosed (YC page; one search summary said active) | Y19 |
| Conntour | W25 | Sensing: software on existing cameras, body cams and drone feeds | B: government, security operations | Software licence | $7M seed (news); Singapore government is a paying customer (company claim) | Y20 |
| Optifye.ai | W25 | Sensing: software on existing factory cameras | B: manufacturers, India first | Not published | "50+ enterprises" (company claim); backlash over a surveillance demo | Y21 |
| Enhanced Radar | W25 | Sensing: its own audio hardware plus a speech model | B: airlines, airports | Enterprise platform | $7M (news); hardware at 80 airports (news) | Y22 |
| Code Four | X25 | Sensing: software on police body cams | B: police departments | Software sold through a government reseller | $2.7M seed (aggregator) | Y23 |
| ValueMate | X25 | Sensing: phone LiDAR (borderline) | B: appraisers, lenders | Not published | 80% faster cycle times (company claim) | Y24 |
| Semiotic | F25 | Sensing: its own camera and bedside device | B: assisted-living operators; C: families | Facility quote for hardware, install and service | None disclosed; team of 2 | Y33 |
| Norra | F25 | Sensing: custom equipment trackers | B: skilled-nursing operators | Not stated | 70% rental-spend cut at first facilities (company claim) | Y34 |
| Nexa Labs | S25 | Sensing: cattle ear implant | B: dairy and cattle farms | Not stated | Listed as acquired; dairy pilots (sponsored article) | Y35 |
| OnDeck AI | S25 | Sensing: zero-shot search on any footage | B: defence, ports, offshore | Not stated | $160K military pilot (secondary) | Y38 |
| Dream | S26 | Sensing: battery cameras at gates and service lanes | B: dealership service, rental yards, fleets | Not stated | Onboarding partners; no customers named | Y50 |
| OpenVector | S26 | Sensing: plain-English tasks on existing cameras | B: gas stations, logistics, manufacturing | Not stated | Sold to large gas-station operators (founder claim) | Y51 |
| Edviro | S26 | Retrofit: software on existing meters and HVAC | B: schools, public facilities | Not stated; savings verified against bills | $4.2M seed (news); 34 facilities (company claim) | Y57 |
| Salem Robotics | S26 | Retrofit: autonomy on robots the customer owns | B: nuclear sites | Software; does not sell robots (news) | Funding figures conflict | Y58 |
| Marble | S26 | Sensing (borderline): phone-camera inventory | B: restaurants, QSR franchisees | Not stated | $5.5M seed after signing 150+ restaurants (news) | Y59 |
| Kebra | S26 | Software for field technicians (borderline) | B: HVAC and field-service contractors | Not stated | Investors listed; no metrics | Y60 |
| Talos | F26 | Sensing: retrofit vibration, magnetic-flux and temperature sensors | B: utilities, power plants | Hardware plus monitoring | None named | Y68 |
| Kanopy | F26 | Sensing: software on existing drone, dashcam or phone video | B: utilities | Not stated | ~2,936 line miles on a site counter (company claim) | Y67 |
| Shire Intelligence | F26 | Sensing: software on existing restaurant CCTV, plus a POS | B: restaurants | Vision add-on or full POS | Named bars; "$40K+" savings (company claim) | Y69 |
| Synara | F26 | Sensing: existing cameras with human verification | B: security integrators (white label) | Integrators bill monthly; loss guarantee up to $25,000 | Not disclosed | Y70 |
| Bayworks | F26 | Sensing: smart-glasses capture of car repairs | B: car dealership groups | Not stated | Close to seven figures of contracted ARR in 4 months (company claim) | Y72 |
| Saccade | F26 | Sensing device: eye-tracking add-on for VR headsets | B→C: longevity practices | Wellness assessment now; FDA path later | $62K ARR (company claim) | Y77 |
| Red Barn Robotics | W25 | Action robot: weeding | B: row and specialty-crop farms | Seasonal weeding service | ~$500K (aggregator) | Y25 |
| Verne Robotics | S25 | Action robot: two-armed kitting | B: kitting, biotech | Pay by the hour | Live at a customer 4 days after unpacking (company claim) | Y36 |
| Parametric | F25 | Action robot: wheeled, two-armed | B: long-tail operations | Not stated | "Live with real customers" (company claim) | Y37 |
| OS3 | S26 | Action robot: wheeled semi-humanoid | B: hotels first | Hardware sale; $14,995 developer unit | Towel folding in hotels (company claim) | Y52 |
| Nori | S26 | Action robot: $1,688 home manipulator | C and B: homes, small businesses | Hardware sale | $440K+ in sales in 6 weeks (company claim) | Y53 |
| Manifold | S26 | Action robot: warehouse case picking | B: warehouses | Per pick, no upfront cost | Target specs only | Y54 |
| Grip | S26 | Action robot: picks plastic out of organic waste | B: compost and biogas plants | Not stated | $3M pre-seed (news); 2 pilots | Y55 |
| Theseus Robotics | F26 | Action robot: overnight grocery restocking | B: grocers | Monthly fee, no robot to buy | Deployments in Zürich and San Francisco (company claim) | Y73 |
| Deploy Robotics | F26 | Action robot: warehouse stations | B: fulfilment, e-commerce | Guaranteed throughput, no upfront cost | None disclosed | Y74 |
| Rhem Labs | F26 | Action robot: home care | C: older adults, families | Target price $15–20K; free beta from 2027 | None disclosed | Y76 |
| Flywheel AI | S25 | Retrofit: remote-operation kit for any excavator | B: construction contractors | Not stated | ~$500K (aggregator) | Y40 |
| Odin Robotics | F26 | Retrofit: connects the ERP to robots already on the floor | B: high-mix manufacturers | Integration fee plus monthly fee per robot | One named customer (company claim) | Y75 |
| Proception | W25 | Enabler: robot hand and data glove | B: robot makers, labs | Hardware sale | $11M seed (news) | Y28 |
| DeepReach | S26 | Enabler: wearable capture run by local partners | B: frontier labs | Data sales | Multimillion-dollar lab contracts (company claim) | Y64 |
| Aktoria Robotics | S26 | Enabler: teleoperation | B: robot deployers | Not stated | $6M seed (news) | Y14 |
| Robocurve | S26 | Enabler: robot evals | B: robotics labs | Benchmarking | $10M seed (news) | Y15 |
| Mantle Machines | F26 | Enabler: field service for ~20 machine types | B: robot and machine makers | Flat monthly fee per unit | None disclosed | Y78 |
| IMPACT Drones | S26 | Action robot (defence): interceptor drones | B: data centers, grid, airports | Subscription including hardware and reloads | $180M+ in signed LOIs (company claim) | Y62 |

### 4. Patterns and playbooks

| Pattern | Examples (batch) | Evidence | What it suggests for us (opinion) |
|---|---|---|---|
| 1. AI on sensors the buyer already owns | Conntour, Optifye (W25); Kirana, Code Four (X25); OnDeck (S25); Allus (F25, factory defect vision); OpenVector, Edviro, Salem (S26); Shire, Synara, Verdun, Kanopy (F26) | Y19–Y21, Y23, Y38, Y39, Y51, Y57, Y58, Y67, Y69–Y71 | The fastest route for two founders. Detection is becoming a platform feature, so the advantage is the workflow output and the sales channel |
| 2. The output is a record the buyer must keep | Code Four (police reports); ValueMate and Automax (appraisals in mandated formats); Salem (auditable radiation surveys); Edviro (savings verified against bills); Norra (equipment audits) | Y23, Y24, Y44, Y58, Y57, Y34 | Fits Damp Log, Heat-pump QA and Slip Log directly |
| 3. No upfront cost to the buyer | Red Barn (per season), Verne (per hour), Manifold (per pick), IMPACT (subscription with reloads), Theseus (monthly), Deploy (guaranteed throughput), Odin (per robot per month), Mantle (per unit per month). Avout finances robot fleets, and the Winter 2027 RFS asks for robot financing | Y25, Y36, Y54, Y62, Y73–Y75, Y78, Y79, Y10 | Our hardware ideas can be tested as a monthly or per-outcome offer, not a device sale |
| 4. Human fallback and cash guarantees | Synara (human verification; loss guarantee up to $25,000); Verdun ($20,000 reimbursement); Deploy (failure judge plus remote teleoperators); Manifold (remote operators) | Y70, Y71, Y74, Y54 | A capped guarantee is a cheap answer to "what if it misses?" for Slip Log or Dock Witness |
| 5. Retrofit machines the buyer owns | Flywheel (excavators) and Forge (welding arms), S25/F25; Salem (S26); Odin, Foreshadow, Streamline, Ailit (F26). In W25/X25 only Mbodi, with teach-by-talking software for existing cobots, comes close | Y30, Y40, Y41, Y58, Y75, Y86 | No YC company yet sells a weeding retrofit |
| 6. Supplying robot labs | Proception, Linewise (W25/X25); Cortex (F25); DeepReach, Praxis, 6thSense, Aktoria, Robocurve (S26); Hemlock, Axonnic, Preload (F26); Human Archive (W26). F26 tagged 19 of its 58 keeps as enablers | Y02, Y14, Y15, Y28, Y31, Y45, Y64, Y84, Y87 | A second revenue line from deployed cameras is plausible, but it depends on lab budgets and on consent |
| 7. Capture now, robots later | Bayworks (smart glasses at dealerships, pitched as "context for robots" later); Flywheel (teleop sessions as training data); Verne, OS3 and Nori (fleet data flywheels) | Y72, Y40, Y36, Y52, Y53 | Capture products earn money now and keep a robotics option open |
| 8. One dull, labour-short task | Red Barn, Pave, Revise, Boost (W25/X25); Grip, Cosmic (S26); Rodeo (F26) | Y25–Y27, Y55, Y56, Y81 | The buyers are real. Grip and Cosmic raised $3–4M; the others show little beyond YC's check |
| 9. AI build-out buyers | Data-center robots and monitoring: Boost, Aravolta, NODI (X25); Darwin (F25); Proprio (S26); Nines, Shepherd (F26). IMPACT protects data centers | Y32, Y62 | A busy lane, far from our list |
| 10. Defence | Splash (W25); Albacore, Perseus, Icarus (S25/F25); seven defence companies in S26; ten defence or dual-use companies in F26 | Y47, Y63, Y86 | Holds several of the larger rounds. Not a lane for a two-founder civilian team |
| 11. Consumer: wearables and AI phones sold on preorder | Mentra (W25); Blue (S25); Lumeria, Nori (S26); Subvocal, STASIS, Raven, Cyclon, Trepo, Rhem (F26). Saccade sells a wellness version first | Y29, Y43, Y53, Y66, Y76, Y77, Y80, Y85 | Consumer bets are interfaces, not home-safety devices. Deposits are the demand test |
| 12. Sell through whoever already owns the customer | Mbodi through ABB; Code Four through a government reseller; Lightberry bundled with Unitree robots; Synara through security integrators; Shire through its own POS | Y30, Y23, Y46, Y70, Y69 | Integrators and POS vendors are a channel for our camera ideas |
| 13. Surveillance backlash | Optifye's worker-monitoring demo drew backlash and YC removed its promotion; legal experts question AI-written police reports; Conntour avoids facial biometrics; a reviewer notes Dream's damage flag may not prove who caused the mark | Y21, Y23, Y20, Y50 | Frame camera ideas around places and events, never scores for individual workers |

### 5. Overlap with our top 20

A **direct competitor** here is a YC company in the covered batches doing the same job for the same or a similar buyer.

"None found" covers W25, X25, S25, F25, S26 and F26 only. W26 and X26 were not checked.

**No YC overlap is not evidence of a good market. It also says nothing about non-YC competitors**, several of which the ranking report already found [Y89].

Ranks and buyers are from the ranking report [Y90].

| Idea (rank) | Direct competitor in YC | Validation / adjacent | Implication for that idea (opinion) |
|---|---|---|---|
| Damp Log (1) | None found | Products that turn sensor capture into a mandated record: Code Four, ValueMate, Automax [Y23, Y24, Y44]. Norra's trackers plus AI for equipment operations are the nearest model for restorers' drying kit [Y34]. Applied Electrodynamics' through-wall radio camera could be a partner tool [Y61] | No YC company serves restorers, so the wedge is open among YC peers but still unproven. Consider bundling equipment tracking and billable days (seed 2). Non-YC drying-monitoring vendors remain [Y89] |
| Equipment Ears (2) | None found | Talos retrofits failure-warning sensors on grid pumps and blowers [Y68]. Edviro diagnoses faults on school HVAC and meters, with a $4.2M seed [Y57]. Aravolta monitors data-center hardware [Y32]. Mantle services compressors and chillers for a flat monthly fee [Y78] | The same sensing is validated on higher-value assets, but restaurant walk-ins are untouched in YC. School food service (Edviro's buyer) and service networks (Mantle) are new routes (seed 6). Non-YC refrigeration-monitoring vendors remain [Y89] |
| Slip Log (3) | **Kirana AI (X25):** an edge box on existing grocery cameras flags slip-and-fall hazards; listed as acquired [Y19] | OpenVector, OnDeck and Conntour turn existing cameras into monitors from plain-English instructions [Y51, Y38, Y20]. Synara and Verdun sell AI-plus-human monitoring of existing cameras through integrators, with loss guarantees [Y70, Y71] | The grocery detection wedge is taken, and detection is becoming a platform feature. Compete on the liability record and on channel: integrators, insurers, forecourts, car parks (seed 4) |
| Pest Map (4) | None found | Tornyol detects mosquitoes by wingbeat sound, inside a consumer drone that kills them [Y42] | No YC company here. Tornyol's detection suggests a monitoring product for abatement districts (seed 9). Rentokil remains [Y89] |
| Dock Witness (5) | None at loading docks | **Dream (S26)** does the same job for a different asset: battery cameras at gates and service lanes build a condition record and flag new damage, for dealerships, rental yards and fleets [Y50]. Conntour and OpenVector search existing footage [Y20, Y51]. Rebulk measures bulk goods at transload yards [Y49]. Outside the covered batches, "transload" measures LTL freight from existing security cameras [Y88] | The same job is fundable in YC, and Dream could move to docks. Make the freight-claim packet and the claims-manager buyer explicit; software on existing dock cameras is an option (seed 3). Kargo remains [Y89] |
| Heat-pump QA (6) | None found | Kebra documents HVAC jobs and files manufacturer warranty claims [Y60]. Bayworks captures technicians' repairs against manufacturer spec and reports close to seven figures of contracted ARR (company claim) [Y72]. Edviro tunes HVAC after install [Y57] | Capture of trade work is selling in YC. Re-aim towards manufacturers' and distributors' warranty teams, as the evidence feeding warranty and rebate paperwork (seed 1) |
| Facility fall detection (7) | **Semiotic (F25):** its own camera in shared spaces, a second model for unclear cases and a stick-figure privacy mode, sold to assisted-living operators [Y33] | Rhem's home robot [Y76]; Synara flags "person down" [Y70]; Ascenix builds incident-reporting software for senior homes [Y83] | A YC-backed two-person entrant now joins SafelyYou [Y89], so detection is no longer an open wedge. What remains: documentation beside detection, or a different buyer such as home-care agencies (seed 8) |
| Move the Shelf (8) | None found | Optifye watches operators on factory CCTV and drew backlash over a worker-surveillance demo [Y21]. OpenVector lists PPE and safety checks [Y51]. Axonnic and Hemlock capture muscle effort for robot training data [Y84] | No YC company works on lift ergonomics. Optifye's backlash supports the "by location, never by worker" rule. EMG wearables are an alternative sensor, not yet vetted |
| Departure Check (9) | None found (no van sensing) | Kebra orders parts and manages inventory for field technicians, in software only [Y60]. Norra's trackers cut rental spend (company claim) [Y34]. Fleety does dispatch for trades [Y83] | Field-service software can absorb part of this job. Van sensing has to prove something software cannot. Integrating with Kebra-type tools is an option |
| Grandparent Firewall (10) | None found | Blue runs its own OS on a stock Pixel and sold out its first batch (company claim) [Y42]. Raven and Cyclon are agent phones [Y85]. DeepMark is caller ID for AI voices, in software [Y83] | Custom software on a stock phone is a cheaper form than a new phone base. YC's AI phones target power users, not older adults |
| Pet health via insurers (11) | None found | Canos sells a cancer blood test for dogs; it is not physical AI [Y83]. Lumeria's phone-clip camera shows a cheap form factor [Y66]. Saccade sells a wellness version before its FDA path [Y77] | No YC competitor, and no YC evidence that insurers pay. Selling a wellness version first is a possible route |
| Kitchen check (12) | None at the pass | Shire reads existing restaurant CCTV for front-of-house and sells a POS, but offers no food-safety features [Y69]. Marble sells phone-camera inventory to QSR franchisees and raised $5.5M after signing 150+ restaurants [Y59]. Optifye checks step-by-step procedure on factory lines [Y21]. OpenVector [Y51] | YC camera companies are already reaching the QSR buyer, and Shire could add back-of-house. Frame the idea as food-safety compliance and consider a POS or integrator channel (seed 5) |
| Livestock barn camera (13) | None found with cameras | Nexa Labs' ear implant detects disease and heat in dairy cattle; listed as acquired [Y35] | The buyer is validated and an exit exists. A camera approach is open in YC. Collar sellers remain [Y89] |
| Weed control retrofit (14) | **Red Barn (W25)**, same job in a different form: a whole weeding robot sold as a seasonal service [Y25] | Retrofit pattern: Flywheel (excavators), Forge (welding arms) [Y40, Y41]. Agency Tool Company sells deployment tooling to field-robot companies [Y65] | Paid demand for robotic weeding is validated in YC, and nobody there sells the retrofit form. Per-acre pricing through custom-hire operators would match Red Barn's service model (seed 14) |
| Exact Match (15) | None found | Ageospatial gives underwriters building-material data and mentions no claims use case. Hesper AI builds claims-investigation agents. Hundred makes a tray-scan imaging station [Y82]. ValueMate and Automax do property capture [Y24, Y44] | Insurers are being sold to at underwriting and claims investigation, but not for material matching. No YC company does this |
| Laundry robot (16) | **OS3 (S26):** its first hotel job is towel folding [Y52]. **Parametric (F25)** lists towel folding among its examples [Y37]. Nori lists folding [Y53] | Ways to sell without upfront cost: Verne per hour [Y36], Deploy with guaranteed throughput and teleoperators [Y74], Theseus monthly fee [Y73] | General-purpose YC robots are going after folding. A narrow entrant needs distribution to laundry operators and outcome pricing, or a sensing or retrofit alternative |
| Stove guard (17) | None found | Trepo sells a $99 countertop kitchen camera for groceries, plus $9.99 a month [Y80] | Neutral. Trepo gives a consumer price benchmark |
| Tree Sway (18) | **Kanopy (F26):** vegetation management for power lines, from existing drone, dashcam or phone video [Y67] | Talos puts sensors on poles [Y68] | The utility buyer now has a YC-backed video vendor. Tree Sway's tags are a different sensor but must beat cheap video. A city or rail buyer is an option (seed 13). AiDash remains [Y89] |
| Charge Guard (19) | None found | IMPACT sells protection as a subscription with hardware and reloads included; this is a pricing analogy only [Y62] | Neutral |
| Dose Companion (20) | None for a single-purpose device | Rhem's home robot includes medication reminders, at a $15–20K target price with a beta in 2027 [Y76]. Saccade sells a wellness version first [Y77]. YC's Fall 2026 list asks for AI for the aging population [Y09] | The need is validated at a much higher price. The medical-device path is unchanged |

**Tally:**

| Overlap | Count | Ideas |
|---|---|---|
| Direct competitor | 5 | Slip Log, facility fall detection, Tree Sway, laundry robot, weed control (different form) |
| Same job, different asset | 1 | Dock Witness |
| Same buyer or same technology, different job | 10 | Equipment Ears, Heat-pump QA, Move the Shelf, Departure Check, Grandparent Firewall, pet health, Kitchen check, Livestock barn camera, Exact Match, Dose Companion |
| Pattern or pricing analogy only | 4 | Damp Log, Pest Map, Stove guard, Charge Guard |

### 6. Inspiration: idea seeds (all opinion)

The seeds are drawn from all four batch notes, with duplicates merged. They are ranked by my judgement of four things:
- whether a similar product is already selling in YC;
- how little new hardware it needs;
- whether the buyer has a budget line;
- how far it sits from YC companies and known funded sellers.

None has been tested with buyers. Each needs the FRAMEWORK.md scorecard before an `ideas/` record.

**1. Install capture for heat pumps** (sharpens Heat-pump QA)
- **Inspired by:** Bayworks (F26) and Kebra (S26) [Y72, Y60].
- **Buyer:** warranty teams at heat-pump manufacturers and distributors; then rebate-program QA.
- **Pitch:** phone video plus clamp readings record each install against the manufacturer's spec, so warranty claims and rebates pay out without a site visit.
- **Why two founders:** Bayworks is a two-person team reporting close to seven figures of contracted ARR from capture alone (company claim). Phones and clamps are off the shelf, and no autonomy is needed.
- **First test:** record 5 installs with one contractor. Show the records to 2 distributor warranty managers and 1 program QA manager, and ask what they would pay per install.

**2. Drying-kit tracker plus an automatic drying log** (sharpens Damp Log)
- **Inspired by:** Norra (F25) [Y34].
- **Buyer:** water-damage restorers.
- **Pitch:** tags on every dehumidifier and air mover, plus moisture loggers. The software knows where each unit is, bills every day it ran, and writes the drying log.
- **Why two founders:** Norra's three-person team shipped custom trackers into a traditional vertical and claims a 70% cut in rental spend. No YC company serves restorers.
- **Untested assumption:** that restorers lose or under-bill their kit.
- **First test:** tag 20 units at one restorer for a month, then compare billed equipment-days with days actually run.

**3. Freight-claim search on existing dock cameras** (sharpens Dock Witness)
- **Inspired by:** Conntour (W25), OpenVector and Dream (S26) [Y20, Y51, Y50].
- **Buyer:** claims managers at shippers and 3PLs.
- **Pitch:** type a bill-of-lading number and get the clips of that pallet being loaded and unloaded, packed as claim evidence.
- **Why two founders:** it is software only, on cameras docks already have. Zero-shot video models are available as suppliers [Y38, Y51].
- **First test:** take two weeks of one dock's footage and rebuild the evidence for 5 past claims with the claims manager.

**4. Slip-and-spill add-on sold through security integrators** (sharpens Slip Log)
- **Inspired by:** Synara and Verdun (F26), and Kirana AI (X25) [Y70, Y71, Y19].
- **Buyer:** security integrators, who resell to retailers, property managers and car parks.
- **Pitch:** an add-on integrators switch on for cameras they already bill monthly. It logs each spill or icy patch from notice to clean-up, backed by a capped guarantee.
- **Why two founders:** no direct sales force is needed, and integrator billing already exists.
- **First test:** 5 integrator calls on whether they would resell it, and at what monthly price per site.

**5. Back-of-house food-safety vision** (sharpens Kitchen check)
- **Inspired by:** Shire (F26), Optifye (W25), Marble (S26) [Y69, Y21, Y59].
- **Buyer:** QSR franchise operators; food-safety auditors.
- **Pitch:** existing kitchen cameras check handwashing, glove changes and allergen steps, and send a daily compliance summary by station. It never scores individual workers.
- **Why two founders:** it is software on existing cameras. Marble shows QSR franchisees buy from a young YC company.
- **First test:** score one week of one franchisee's kitchen footage against their own audit checklist.

**6. Walk-in failure warnings for school cafeterias** (sharpens Equipment Ears)
- **Inspired by:** Edviro (S26) and Talos (F26) [Y57, Y68].
- **Buyer:** school-district food-service and facilities directors.
- **Pitch:** clamps on cafeteria walk-ins warn days before a failure and record the food saved.
- **Why two founders:** clamps are cheap, and Edviro shows districts buy AI on existing equipment with verified savings.
- **First test:** 3 calls with food-service directors, plus clamps on 2 walk-ins in one district for 8 weeks.

**7. Trade-task video licensed to robot labs** (new)
- **Inspired by:** DeepReach (S26), Cortex (F25), Linewise (X25), Bayworks (F26) [Y64, Y45, Y31, Y72].
- **Buyer:** two-sided. Robotics labs pay for data; trade firms get free or cheap job documentation.
- **Pitch:** head cameras document HVAC, restoration or laundry jobs for the firm. Consented, anonymised first-person video is then licensed to labs.
- **Why two founders:** capture hardware is off the shelf, and YC is funding this layer: Proception, Aktoria and Robocurve raised $6–11M [Y28, Y14, Y15].
- **Risks:** it depends on a few labs' budgets, and consent and labour relations are hard.
- **First test:** get one lab letter of intent at a stated price per hour of footage before building anything.

**8. Post-fall incident report and rounds log** (re-aims facility fall detection)
- **Inspired by:** Semiotic (F25) and Ascenix (F26) [Y33, Y83].
- **Buyer:** assisted-living operators.
- **Pitch:** it works beside any detection vendor, turning a fall alert and staff check-ins into the incident report and a verified rounds log.
- **Why two founders:** it avoids competing head-on with Semiotic and SafelyYou on detection. It is software plus cheap check-in tags.
- **First test:** 5 operator calls on the hours spent per post-fall report and on recent inspection findings.

**9. Fixed acoustic mosquito counter** (sharpens Pest Map)
- **Inspired by:** Tornyol (F25) [Y42].
- **Buyer:** mosquito-abatement districts and pest-control operators.
- **Pitch:** a solar pod counts mosquito activity overnight from wingbeat sound, in place of manual trap counts.
- **Why two founders:** microphones are cheap. Monitoring avoids building a drone and the rules that come with it. No YC company does this.
- **Unproven:** whether wingbeat sound tells species apart in the field.
- **First test:** microphones beside 2 district traps for 2 weeks, compared with trap counts.

**10. Per-load contamination scoring at organics plants** (new)
- **Inspired by:** Grip (S26) [Y55].
- **Buyer:** compost and biogas plant operators.
- **Pitch:** a camera over the tipping floor scores plastic contamination for each hauler's load, so the plant can charge or reject haulers.
- **Why two founders:** it is a camera only, with no robot. Grip claims about 10,000 such plants in Europe and North America (company claim).
- **Not checked:** non-YC players.
- **First test:** a phone camera over one tipping floor for a week, compared with manual checks.

**11. Crack and pothole mapping from contractor trucks** (new)
- **Inspired by:** Pave Robotics (W25) [Y26].
- **Buyer:** paving contractors.
- **Pitch:** a dash camera on the contractor's trucks maps cracks and potholes in the lots they pass, and drafts quotes for property managers.
- **Why two founders:** it is a cheap camera and a sales tool, not a robot, and Pave has already found the buyer.
- **First test:** a dash camera on one contractor's truck for 2 weeks. Count defects worth quoting and ask how many quotes they would produce.

**12. Temperature-mapping surveys on hardware the site already owns** (new)
- **Inspired by:** Salem Robotics (S26) [Y58].
- **Buyer:** QA leads at pharma and food warehouses.
- **Pitch:** software runs the periodic temperature-mapping survey on an existing mobile robot or a sensor cart, and writes the audit record.
- **Why two founders:** it is software on existing hardware, for a recurring job.
- **Not checked:** whether such surveys are required and costly.
- **First test:** 3 calls with warehouse QA leads on how often they map and what it costs.

**13. Tree risk for city streets and rail** (re-aims Tree Sway)
- **Inspired by:** Kanopy (F26) [Y67].
- **Buyer:** city arborists; rail-corridor managers.
- **Pitch:** sway tags rank which street-side or trackside trees to inspect first.
- **Why two founders:** it steps around Kanopy's utility video, and tags are cheap.
- **First test:** 3 calls with city arborists, plus tags on 10 trees known to be decayed and 10 healthy ones.

**14. Weeding retrofit priced per acre through custom-hire operators** (sharpens weed control)
- **Inspired by:** Red Barn (W25), Flywheel (S25), Forge (F25) [Y25, Y40, Y41].
- **Buyer:** custom-hire operators who charge growers per acre.
- **Pitch:** a camera-and-actuator kit for cultivators already in use, priced per acre treated.
- **Why two founders:** it is cheaper than a whole robot, though capital is still the main risk.
- **First test:** interviews with 3 growers and 2 custom-hire operators on per-acre rates and the cost of hand-weeding.

## Evidence

All web sources were checked on 2026-12-17 by the researchers who wrote the notes. Most YC pages and company sites are undated. "Company claim" means self-reported marketing.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| Y01 — The YC directory mirror (all.json) holds 6,417 companies. Batch sizes: W25 165, X25 143, S25 168, F25 146, W26 197, X26 191, S26 226, F26 239 | [yc-oss/api](https://github.com/yc-oss/api) | Fetched 2026-12-17 | Community mirror of founder-written directory text. May lag the live directory. Some long descriptions are cut or empty. Tags are sparse in W26 and X26 |
| Y02 — Triage results. W25+X25: 67 candidates, 24 kept (7 design tools set aside). S25+F25: 71 candidates, 34 kept, 2 borderline, 1 miss (sotto). S26: 98 candidates, 45 kept, 53 dropped, plus 3 misses (Edviro, Marble, Kebra). F26: 104 candidates, 58 kept (9 borderline, 19 enablers). About 19 of the 167 sell mainly to consumers (estimate). W26+X26: 101 candidates, not triaged because the run failed and was not repeated | [Notes folder](../sources/2026-12-17-yc-physical-ai-notes/): [W25/X25](../sources/2026-12-17-yc-physical-ai-notes/yc-2025-winter-spring.md), [S25/F25](../sources/2026-12-17-yc-physical-ai-notes/yc-2025-summer-fall.md), [S26](../sources/2026-12-17-yc-physical-ai-notes/yc-2026-summer.md), [F26](../sources/2026-12-17-yc-physical-ai-notes/yc-2026-fall.md); [yc-oss/api](https://github.com/yc-oss/api) | 2026-12-17 | Researcher judgement; the inclusion line varies slightly by researcher. The W26/X26 count comes from this scan's run, which left no notes file. The consumer count is my estimate from the batch tables |
| Y03 — Core-rule share of each batch: W24 7 of 248 (2.8%), W25 12 (7.3%), X25 11 (7.7%), S25 16 (9.5%), F25 12 (8.2%), W26 25 (12.7%), X26 25 (13.1%), S26 42 (18.6%), F26 46 (19.2%). Companies with the "Manufacturing and Robotics" industry rose from 1.6% (W24) to 10% (S26, F26) | [yc-oss/api](https://github.com/yc-oss/api), via the [thesis notes](../sources/2026-12-17-yc-physical-ai-notes/yc-thesis-and-outcomes.md) | Fetched 2026-12-17 | Keyword rule. About 3 false positives in 46 F26 matches; misses companies that avoid the keywords |
| Y04 — About 51 core-rule matches across the four 2025 batches against about 138 across the four 2026 batches (2.7x). Total batch size grew from 622 to 853 (1.4x) | [yc-oss/api](https://github.com/yc-oss/api) | Fetched 2026-12-17 | Arithmetic on Y01 and Y03; same limits |
| Y05 — One W26 recap says about 18% of the batch had hardware components. One S26 Demo Day write-up counted 45 companies shipping physical products, 24 of them robotics or physical AI | [Hubkub](https://hubkub.com/tech-news/yc-w26-demo-day-2026/); [TechFlow](https://www.techflowpost.com/en-US/article/31402); [Scaling the Enterprise](https://scalingtheenterprise.com/p/my-first-yc-demo-day-what-summer) | 2026 / 2026-12-17 | Secondary; the methods differ from each other |
| Y06 — YC's standard deal is $500K: $125K for 7% plus $375K on an uncapped MFN SAFE. Dealroom's "$125k seed" lines for S26 companies are likely just YC's check | [YC deal page](https://www.ycombinator.com/deal) | Undated / 2026-12-17 | Primary for the deal terms; the reading of the Dealroom lines is an inference |
| Y07 — The Summer 2025 RFS included "Software Tools To Make Robots" and "AI Residential Security", which involves camera hardware. The other items were software | [Specter blog](https://www.tryspecter.com/blog/y-combinator-rfs-s25) | ~2025-05-13 / 2026-12-17 | Secondary; YC's archived page was not read |
| Y08 — The Spring 2026 RFS had 8 categories and reads as software-heavy; the full list was not seen. The Summer 2026 RFS had 15 categories, 8 needing capital or hardware. Items included robotic precision treatment for low-pesticide farming, counter-swarm drone defence, lunar manufacturing, semiconductor supply-chain software and radiation-hardened inference chips | [The Next Web](https://thenextweb.com/news/yc-summer-2026-rfs-hard-tech-pivot); [ccstartup](https://ccstartup.com/blog/2026/05/02/ycs-summer-2026-rfs-bets-on-agriculture-robots-drone-defence-and-lunar-manufacturing-as-software-loses-its-moat/) | 2026-05-02 / 2026-12-17 | Secondary; not checked against YC's archive |
| Y09 — The Fall 2026 RFS had 13 ideas, framed around AI moving into the physical world. They included a defence essay by Army Secretary Daniel P. Driscoll, "AI for the Aging Population" (including assistive robotics), "New Operating Systems for the Physical World" and "Data for the Real World" | [explainx.ai](https://explainx.ai/blog/yc-requests-for-startups-fall-2026); [Startup Fortune](https://startupfortune.com/y-combinators-fall-2026-wish-list-puts-a-sitting-army-secretary-in-the-founder-pitch-room/) | 2026-07-23 to 2026-07-25 / 2026-12-17 | Secondary |
| Y10 — The Winter 2027 RFS, live on 2026-12-17, has 11 items, 6 of them physical-world: Robots Made in America; Wall Street for the Physical Buildout (financing for robots and data centers); Vertical Foundation Models; Data Center Supply Chain; Abundant Space Access; AI for the Air-Gapped Economy. YC says the requests are not admission conditions | [YC RFS](https://www.ycombinator.com/rfs); [Startup Fortune](https://startupfortune.com/y-combinators-fall-2026-wish-list-puts-a-sitting-army-secretary-in-the-founder-pitch-room/) | Publication date not found / 2026-12-17 | Primary YC page |
| Y11 — YC Lightcone episode "The GPT Moment for Robotics Is Here" (2026-04-16). Its guest, Quan Vuong of Physical Intelligence, advised one vertical, cheap hardware and mixed autonomy until breakeven, and called teleop, data collection and annotation underbuilt | [Metacast listing](https://metacast.app/podcast/y-combinator-startup-podcast/5Ub0Wy7G/the-gpt-moment-for-robotics-is-here/HA2uagLc); [Wave summary](https://pod.wave.co/podcast/y-combinator-startup-podcast/the-gpt-moment-for-robotics-is-here) | 2026-04-16 / 2026-12-17 | Secondary transcript summary. These are the guest's views, not YC partners' |
| Y12 — Avea Robotics (X26), which makes VR teleoperation software, was acquired by Foundry Robotics alongside Foundry's $100M Series A. Terms undisclosed | [Dealroom](https://dealroom.co/news/168160-foundry-robotics-raises-100m-buys-avea-to-build-adaptive-factory-robots/); [Fundz](https://app.fundz.net/acquisitions/foundry-robotics-acquires-avec-robotics-c914) | ~2026-11-02 / 2026-12-17 | News aggregators. Fundz misspells the company's name |
| Y13 — Prototyping.io (X26) turns CAD into machined parts. It raised a $6.2M seed (June 2026) and paused hiring. It is reported to have been acquired by Prometheus; neither party has confirmed this | [Dealroom, acquisition](https://dealroom.co/news/180794-prototyping-io-reportedly-acquired-by-bezos-backed-prometheus-months-aft/); [Dealroom, hiring pause](https://dealroom.co/news/156465-prototyping-io-pauses-hiring-after-6-2m-seed-round/) | 2026 / 2026-12-17 | Reported, unconfirmed |
| Y14 — Aktoria Robotics (S26), "human as API" teleoperation and robot training data, raised a $6M seed led by Accel with YC | [Robotics & Automation News](https://roboticsandautomationnews.com/2026/12/16/aktoria-robotics-6-million-seed-real-world-data/108772/); [Forbes](https://forbes.com/sites/johnkoetsier/2026/12/15/robots-fail-all-the-time-this-startup-just-raised-6-million-to-monetize-that) | 2026-12-15/16 / 2026-12-17 | News |
| Y15 — Robocurve (S26), open-source robot evals, raised a $10M seed led by Initialized Capital | [F-Prime Robotics Roundup #33](https://roboticsroundup.substack.com/p/robotics-roundup-33-september-2026) | 2026-10-01 / 2026-12-17 | Investor newsletter |
| Y16 — Ultra (S24) sells warehouse robots as a service. It raised a $50M Series A in October 2026, for $62M in total | [FinSMEs](https://www.finsmes.com/2026/10/ultra-robotics-raises-50m-in-series-a-funding.html); [The AI Insider](https://theaiinsider.tech/2026/10/15/ultra-raises-62m-in-funding-to-expand-deployment-of-its-ai-powered-warehouse-robots/) | 2026-10 / 2026-12-17 | News; batch outside the window |
| Y17 — K-Scale Labs (W24), maker of an open-source humanoid, shut down in November 2025 after failing to raise, and refunded preorder deposits | [The Robot Report](https://www.therobotreport.com/6-lessons-learned-watching-a-robotics-startup-die-from-the-inside/); [Mike Kalil](https://mikekalil.com/blog/k-scale-labs-shuts-down/) | 2025-11 to 2026-03 / 2026-12-17 | Trade press and blog; batch outside the window |
| Y18 — Gecko Robotics (W16) raised a $125M Series D at a $1.25B valuation in June 2025 | [SiliconANGLE](https://siliconangle.com/2025/06/12/gecko-robotics-raises-125m-inspect-monitor-critical-infrastructure/) | 2025-06-12 / 2026-12-17 | News; older batch |
| Y19 — Kirana AI (X25) puts an on-site GPU box on existing grocery cameras to flag theft, slip-and-fall hazards and out-of-stocks. Its YC page lists it as acquired, with no acquirer named | [YC page](https://www.ycombinator.com/companies/kirana-ai) | Undated / 2026-12-17 | Company page. One search summary said "Active"; the fetched page says acquired |
| Y20 — Conntour (W25) offers plain-language search and alerts across existing security cameras, body cams and drone feeds, with no new hardware and no facial biometrics. It raised a $7M seed (March 2026) led by General Catalyst. The Singapore government is a paying customer | [TechCrunch](https://techcrunch.com/2026/03/26/conntour-raises-7m-from-general-catalyst-yc-to-build-an-ai-search-engine-for-security-video-systems/); [YC launch](https://www.ycombinator.com/launches/Mii-conntour-ask-security-cameras-anything); [WebProNews](https://www.webpronews.com/the-7-million-bet-that-your-security-cameras-should-work-like-google-search/) | 2026-03-26 / 2026-12-17 | News; the customer claim is the company's |
| Y21 — Optifye.ai (W25) runs vision models on factory CCTV for cycle times and adherence to standard procedures, with daily WhatsApp reports, and claims 50+ enterprises. A worker-surveillance demo drew viral backlash, and YC removed its promotion | [optifye.ai](https://www.optifye.ai); [umatechnology](https://umatechnology.org/y-combinator-removes-optifye-ai-promotion-after-backlash-over-number-17-worker-surveillance-demo/) | Undated / 2026-12-17 | Company site; the backlash source is low quality |
| Y22 — Enhanced Radar (W25) uses its own audio hardware at airports and an ATC speech model. It raised $7M led by Initialized, with United Airlines Ventures. Its hardware is installed at 80 North American airports | [Flying](https://www.flyingmag.com/united-airlines-startup-enhanced-radar/) | 2026-05-13 / 2026-12-17 | News |
| Y23 — Code Four (X25) puts AI on police body-cam footage to draft incident reports, and sells through Carahsoft. One tracker reports a $2.7M seed. Legal experts have raised concerns about AI-written reports | [YC page](https://www.ycombinator.com/companies/code-four); [Carahsoft](https://www.carahsoft.com/code-four); [FundUp](https://fundup.ai/recently-funded-startups/company/ca0bd8fa808624f29724b8c3d7756ef2a8d731f8236dddccad8ee28c2d09abd6/code-four); [GovTech](https://www.govtech.com/artificial-intelligence/should-idaho-police-use-ai-to-write-reports-from-body-cam-footage) | Undated; 2025-11 / 2026-12-17 | Company page and reseller listing; the funding figure is an aggregator's, unverified |
| Y24 — ValueMate (X25) turns a 3–5 minute phone LiDAR walkthrough into an appraisal in the newly mandated UAD 3.6 format, and claims 80% faster cycle times | [YC launch](https://www.ycombinator.com/launches/Nbs-valuemate-ai-real-estate-appraisals) | Undated / 2026-12-17 | Company claim |
| Y25 — Red Barn Robotics (W25) sells weeding by an autonomous robot as a seasonal service. It has raised ~$500K | [YC page](https://www.ycombinator.com/companies/red-barn-robotics); [extruct profile](https://www.extruct.ai/hub/redbarnrobotics-com/); [Crunchbase](https://crunchbase.com/organization/red-barn-robotics) | Undated / 2026-12-17 | Third-party profile and aggregator |
| Y26 — Pave Robotics (W25) builds a crack-sealing robot for paving contractors and claims it outworks a six-person crew. Reported seed: $5M by one source, $500K by another | [YC launch](https://www.ycombinator.com/launches/MmN-pave-robotics-robots-that-repair-roads); [Seedtable](https://seedtable.com/companies/pave-robotics/funding-rounds/seed-2025-03) | 2025-03 / 2026-12-17 | Company claim; funding sources conflict |
| Y27 — Single-task robots: Revise (a robot cell that refurbishes laptops in e-waste facilities, pilot completed), Boost (data-center inspection robots, seeking pilots) and Zeon (off-the-shelf arms for labs, with pilots at UCSF and Stanford labs) | [Revise launch](https://www.ycombinator.com/launches/MdL-revise-robotics-automated-electronics-refurbishment); [Boost YC](https://www.ycombinator.com/companies/boost-robotics); [Zeon via Fondo](https://fondo.com/blog/zeon-systems-launches-a51e8) | 2025 / 2026-12-17 | Company launch posts. Revise is W25; Boost and Zeon are X25 |
| Y28 — Proception (W25) makes a dexterous robot hand and a data glove. It raised an $11M seed (June 2026) led by First Round | [The Next Web](https://thenextweb.com/news/proception-robot-hand-tesla-trade-secret-settlement-seed-round) | 2026-06 / 2026-12-17 | News; the thesis researcher could not confirm it against a primary announcement |
| Y29 — Mentra (W25) makes an open-source smart-glasses OS and its own glasses. It raised ~$8M in July 2025 and began shipping its first 1,000 pairs in February 2026 | [GamesBeat](https://gamesbeat.com/mentra-raises-8m-and-launches-mentraos-2-0-open-source-smartglasses-software/); [Engadget](https://www.engadget.com/wearables/mentras-first-smart-glasses-are-open-source-and-come-with-their-own-app-store-150021126.html) | 2025-07 / 2026-12-17 | News |
| Y30 — Mbodi AI (X25) lets operators teach industrial robots by talking, and sells through ABB as a joint commercialisation partner | [The Robot Report](https://www.therobotreport.com/mbodi-ai-launches-y-combinator-developing-embodied-ai-industrial-robots/) | Undated / 2026-12-17 | Trade press |
| Y31 — Linewise (X25) turns first-person factory video and process knowledge into training data for AI and robotics | [YC launch](https://www.ycombinator.com/launches/Pkt-vision-lab-the-industrial-data-layer-for-robotics) | Undated / 2026-12-17 | Company launch post |
| Y32 — Data centers as buyers: Boost (inspection robots), Aravolta (hardware monitoring) and NODI (grid capacity for data centers) in X25; Darwin (F25) robot technicians, with a $3.6M pre-seed; Proprio (S26), deployments from Q1 2027; Nines and Shepherd (F26) | [Aravolta](https://www.ycombinator.com/companies/aravolta); [NODI](https://www.ycombinator.com/companies/nodi-energy); [Darwin via Runtimewire](https://runtimewire.com/article/darwin-robotics-raises-3-6m-preseed-robot-technicians-data-centers); [Proprio](https://www.ycombinator.com/companies/proprio-robotics); [Nines](https://www.ycombinator.com/companies/nines); [Shepherd](https://www.ycombinator.com/companies/shepherd-robotics) | Undated / 2026-12-17 | Directory text and news. The year of Darwin's raise is unconfirmed |
| Y33 — Semiotic (F25) Lighthouse is a camera fall monitor for assisted living, placed in shared spaces only. A second model reviews unclear cases, and a stick-figure privacy mode is available. Pricing comes as a facility quote. Team of 2 | [semiotic.com](https://semiotic.com); [YC page](https://www.ycombinator.com/companies/semiotic) | Undated / 2026-12-17 | Company site; no traction disclosed |
| Y34 — Norra (F25) tags skilled-nursing equipment with custom trackers and adds an AI layer. It claims a 70% cut in rental spend at its first facilities | [YC launch](https://www.ycombinator.com/launches/Onb-norra-the-ai-equipment-operations-platform-for-nursing-facilites) | Undated / 2026-12-17 | Company claim |
| Y35 — Nexa Labs (S25) makes an implanted ear chip for cattle health and heat detection. It is listed as acquired, with no acquirer named. Dairy pilots announced | [YC page](https://www.ycombinator.com/companies/nexa-labs); [AgProud](https://www.agproud.com/articles/62449-nexa-labs-announces-first-implantable-cattle-monitoring-system-and-ai-powered-dairy-insights-accessible-for-all) | 2025-11-05 / 2026-12-17 | Company page; the AgProud piece is sponsored |
| Y36 — Verne Robotics (S25) makes a two-armed robot priced by the hour instead of as capital spend. It says it automated vial packing at ABClonal 4 days after unpacking | [YC page](https://www.ycombinator.com/companies/verne-robotics) | Undated / 2026-12-17 | Company claim |
| Y37 — Parametric (F25) makes a wheeled two-armed robot that learns each customer's standards; folding towels a particular way is one example. Says it is live with customers | [YC page](https://www.ycombinator.com/companies/parametric) | Undated / 2026-12-17 | Company claim |
| Y38 — OnDeck AI (S25) offers zero-shot search over any footage, and has a $160K Singapore military pilot | [CDL profile](https://creativedestructionlab.com/companies/ondeck-fisheries-ai-inc/); [YC launch](https://www.ycombinator.com/launches/OEm-ondeck-ai-analyze-any-video-without-training-a-model) | Undated / 2026-12-17 | Accelerator profile; secondary |
| Y39 — Allus AI (F25) has a vision foundation model for factory defect detection, deployed at five Fortune 500 manufacturers | [YC page](https://www.ycombinator.com/companies/allus-ai) | Undated / 2026-12-17 | Company claim |
| Y40 — Flywheel AI (S25) makes a kit that lets an operator drive any excavator remotely, with sessions logged as autonomy training data. It has raised ~$500K | [FundUp](https://fundup.ai/recently-funded-startups/company/9cae2d35b37f0a12a029334b5370eb6bfe123b93cf8a3631c285c5311b69730d/flywheel-ai); [Launch HN](https://hn.svelte.dev/item/45362914) | 2025 / 2026-12-17 | Aggregator (date conflicts); Launch HN post |
| Y41 — Forge Robotics (F25) mounts a vision system on existing human-programmed welding arms so they find seams and weld on their own | [YC page](https://www.ycombinator.com/companies/forge-robotics) | Undated / 2026-12-17 | Company claim; taking pilots |
| Y42 — Tornyol (F25) makes a 40 g drone that detects mosquitoes by wingbeat (sonar plus microphones) and rams them. It takes a $100 deposit, targets US shipping in 2027, and has shipped no units | [TechRadar](https://techradar.com/cameras/drones/a-mosquito-hunting-killer-drone-is-available-for-preorder-and-i-have-questions); [DroneXL](https://dronexl.co/2026/07/18/tornyol-40-gram-drone-hunts-mosquitoes-sonar/) | 2026-07 / 2026-12-17 | News |
| Y43 — Blue (S25) sells an AI phone running its own OS on a Pixel 10 Pro, at $1,299 or $0 with an iPhone trade-in. It says it sold out its first batch at YC's Alumni Demo Day | [YC page](https://www.ycombinator.com/companies/blue) | Undated / 2026-12-17 | Company claim |
| Y44 — Automax.ai (F25): an inspector's phone LiDAR scan becomes a Fannie Mae / Freddie Mac compliant appraisal in under 20 minutes | [YC launch](https://www.ycombinator.com/launches/Oq3-automax-ai-powered-property-appraisals-in-minutes) | Undated / 2026-12-17 | Company claim |
| Y45 — Cortex AI (F25) captures egocentric video in real workplaces and pays workplaces to host capture sessions. It has raised $6.5M | [YC page](https://ycombinator.com/companies/cortex-ai); [CB Insights](https://www.cbinsights.com/company/cortexai) | Undated / 2026-12-17 | Funding from an aggregator |
| Y46 — Lightberry (F25) makes robot "brain" software and reportedly closed a deal to sell it bundled with Unitree robots in the US | [TBPN digest](https://tbpn-digest.vercel.app/story/2025-12-03/ali-attar-on-lightberrys-natural-language-os-for-humanoid-robots-and-a-just-closed-deal-with-unitree) | 2025-12-03 / 2026-12-17 | Secondary |
| Y47 — Defence: Splash (W25) builds autonomous patrol boats. Albacore (S25) raised a $6.5M seed and won a US Navy contract. Perseus (S25) raised a $6M seed. Icarus (F25) reportedly raised $25M, though CB Insights shows $500K | [Splash YC](https://www.ycombinator.com/companies/splash-inc); [Tectonic, Albacore](https://www.tectonicdefense.com/exclusive-yc-backed-albacore-swims-into-6-5m-seed-round/); [Defense Post](https://thedefensepost.com/2026/08/27/us-subsea-drones-albacore/); [Tectonic, Perseus](https://www.tectonicdefense.com/exclusive-yc-backed-perseus-defense-closes-6m-seed-round/); [Dealroom, Icarus](https://dealroom.co/news/176475-icarus-raises-25m-for-solar-powered-modern-day-u-2-spy-drone/); [CB Insights, Icarus](https://www.cbinsights.com/company/icarusone) | 2025-10 to 2026-08 / 2026-12-17 | Trade press; Icarus sources conflict |
| Y48 — Nox Metals (S25) runs automated metal service centres where robots pick, cut, package and label. It raised an $11.5M seed. Team of 85. Its page never mentions AI | [YC page](https://www.ycombinator.com/companies/nox-metals) | 2026-06-14 news item / 2026-12-17 | Company page; borderline keep |
| Y49 — Rebulk (S25) measures bulk piles at transload and rail sites with cameras and LiDAR. Pilots with Cargill and Charm Industrial reported | [YC launch](https://www.ycombinator.com/launches/Nzn-rebulk-accurately-measure-and-monitor-bulk-inventory); [Yespress](https://yespress.io/rebulk-yc-s25) | Undated / 2026-12-17 | Company launch post; the pilots come from a secondary source |
| Y50 — Dream (S26) places pocket-sized battery AI cameras at gates, lanes or service drives. They photograph every vehicle, build a condition record and flag new damage on return. Buyers are dealership service departments, rental yards and fleets. It is onboarding partners and names no customers. A reviewer cautions that a flag may not prove who caused the damage | [YC launch](https://www.ycombinator.com/launches/Sjp-dream-pocket-sized-ai-cameras-that-catch-asset-damage); [Streamline Feed](https://streamlinefeed.co.ke/news/yc-summer-2026-ai-factories-health-schools-markets) | ~2026-08 / 2026-12-17 | Company launch post; secondary review |
| Y51 — OpenVector (S26) turns existing cameras into monitors from plain-English task descriptions, then acts by email, POS or CRM update. Use cases include PPE checks and warehousing. The founder says it sold to some of the biggest gas-station operators during YC. A $449-a-month price seen in a search snippet is unverified | [openvector.com](https://openvector.com); [YC page](https://www.ycombinator.com/companies/openvector); [Fondo interview](https://fondo.com/blog/start-andrey-gizdov-ceo-openvector) | Undated / 2026-12-17 | Company site and founder interview |
| Y52 — OS3 (S26) makes a wheeled semi-humanoid. Its first hotel service is autonomous towel folding; the developer unit costs $14,995. Two-person team | [RuntimeWire](https://runtimewire.com/article/startup-spotlight-os3-hale-humanoid-robot-hotel-laundry); [YC page](https://www.ycombinator.com/companies/os3) | 2026 / 2026-12-17 | Secondary profile; hotel deployment is self-reported |
| Y53 — Nori (S26) sells a $1,688 wheeled, two-armed home manipulator that lists folding among its chores. It reports $440K+ in sales in 6 weeks | [YC page](https://www.ycombinator.com/companies/noril1); [New Atlas](https://newatlas.com/robotics/household-robot-chores-nori-a3/) | 2026-07 / 2026-12-17 | Company claim; unit and shipping figures conflict across sources |
| Y54 — Manifold (S26) makes mobile arm robots for case picking, priced per pick with no upfront cost. Remote operators handle edge cases | [manifoldindustries.ai](https://www.manifoldindustries.ai/); [YC page](https://www.ycombinator.com/companies/manifold-2) | Undated / 2026-12-17 | Company site; no customers named |
| Y55 — Grip (S26) builds robot cells that pick plastic out of organic waste. It raised a $3M pre-seed (Dec 2026), runs pilots at La Coulette and Biogas Zürich, and claims ~10,000 organics facilities in the EU and North America | [SiliconANGLE](https://siliconangle.com/2026/12/15/grip-robotics-raises-3m-for-ai-powered-robots-that-pull-plastic-out-of-organic-waste/) | 2026-12-15 / 2026-12-17 | News; the facility count is the company's |
| Y56 — Cosmic Robotics (S26) builds a heavy-lift solar-panel installation robot. It raised a $4M pre-seed in April 2025 | [TechCrunch](https://techcrunch.com/2025/04/16/cosmic-robotics-is-building-robots-to-speed-solar-power-deployments-for-data-centers); [YC page](https://www.ycombinator.com/companies/cosmic-robotics) | 2025-04-16 / 2026-12-17 | News; the raise predates its YC batch |
| Y57 — Edviro (S26) connects to existing meters, HVAC, batteries and solar to diagnose waste and verify savings against bills, starting with schools. It raised a $4.2M seed. Live in 34 facilities, with $400K+ in avoidable costs found | [Dealroom](https://dealroom.co/news/181281-edviro-raises-4-2m-seed-to-cut-building-energy-waste/); [YC page](https://www.ycombinator.com/companies/edviro) | 2026 / 2026-12-17 | News aggregator; facility figures are company claims |
| Y58 — Salem Robotics (S26) runs hardware-agnostic autonomy software on robots customers already own, for radiation surveys that produce auditable records. It does not sell robots. Funding figures conflict | [RuntimeWire](https://runtimewire.com/article/salem-robotics-autonomous-nuclear-inspection-yc-s26); [YC launch](https://www.ycombinator.com/launches/SLg-salem-robotics-autonomous-robots-for-hazardous-spaces) | 2026 / 2026-12-17 | Secondary profile |
| Y59 — Marble (S26) is a restaurant back-of-house system that counts inventory from phone photos and video. It raised a $5.5M seed after signing 150+ restaurants | [Unite.AI](https://unite.ai/marble-draws-5-5m-in-seed-funding-after-signing-150-plus-restaurants); [Dealroom](https://dealroom.co/news/173475-restaurant-ai-startup-marble-raises-5-5m-seed-round/) | 2026 / 2026-12-17 | News |
| Y60 — Kebra (S26) guides field technicians, documents jobs, files manufacturer warranty claims (e.g. through the Trane portal), orders parts and manages inventory. Backed by YC, SV Angel and Browder Capital | [F4 Fund](https://f4.fund/startups/kebra); [VoiceAISpace](https://www.voiceaispace.com/tool/kebra) | Undated / 2026-12-17 | Investor page and directory listing |
| Y61 — Applied Electrodynamics (S26) makes a radio-wave imaging camera that maps studs, utilities and hidden objects behind walls in 3D | [YC launch](https://www.ycombinator.com/launches/SAN-applied-electrodynamics-a-new-kind-of-camera-that-can-see-through-walls) | Undated / 2026-12-17 | Company claim; no customers found |
| Y62 — IMPACT Drones (S26) sells "Air Defense as a Service": sites subscribe, with hardware, reloads and monitoring included. It reports $180M+ in signed LOIs | [YC launch](https://www.ycombinator.com/launches/SKo-impact-drones-air-defense-as-a-service-for-civilian-infrastructure); [DCD](https://www.datacenterdynamics.com/en/news/y-combinator-backed-impact-drones-launches-offers-missile-intercepting-drone-service-for-data-centers-and-grid-operators/) | 2026-08-04 / 2026-12-17 | Company claim; the LOIs are non-binding |
| Y63 — S26 has seven defence or counter-drone companies (IMPACT, Greypoint, Isengard, Earendil, Vernius, Edgerun, Hop Aero). Vernius reports a 45-unit sale and $500–580M in LOIs | [yc-oss/api](https://github.com/yc-oss/api); [RuntimeWire](https://runtimewire.com/article/vernius-ukraine-radar-seekers-45-unit-sale-500m-lois) | 2026 / 2026-12-17 | Directory text; the LOI figures conflict and are self-reported |
| Y64 — DeepReach (S26) designs wearable stereo capture devices run by local data partners, and reports multimillion-dollar contracts with frontier labs. Praxis (S26) captures egocentric video inside large conglomerates. 6thSense (S26) makes a tactile capture glove | [DeepReach YC](https://www.ycombinator.com/companies/deepreach-inc); [Praxis YC](https://www.ycombinator.com/companies/praxis-robotics); [6thSense launch](https://www.ycombinator.com/launches/R3X-6thsense-giving-robots-touch) | Undated / 2026-12-17 | Company claims |
| Y65 — Agency Tool Company (S26) sells over-the-air deployment and hardware CI for field robots. Its founders previously sold Scythe Robotics (autonomous mowers) | [YC page](https://www.ycombinator.com/companies/agency-tool-company) | Undated / 2026-12-17 | Company claim |
| Y66 — Lumeria (S26) sells a phone-clip multispectral skin camera on preorder at $199 (regular price $329). No FDA, clinical-trial or PubMed record as of 2026-09-25 | [RuntimeWire](https://runtimewire.com/article/lumeria-199-preorders-phone-mounted-ai-skin-scanner); [healthcarediscovery.ai](https://healthcarediscovery.ai/companies/lumeria/) | 2026-09 / 2026-12-17 | Secondary |
| Y67 — Kanopy (F26) sells AI vegetation management for power lines, analysing existing drone, dashcam or phone video. Its site counter shows ~2,936 miles deployed. Backed by YC and Antler | [Kanopy site](https://www.kanopy-ai.com/); [YC page](https://www.ycombinator.com/companies/kanopy) | Undated / 2026-12-17 | Company site; the counter text is garbled |
| Y68 — Talos (F26) retrofits vibration, magnetic-flux, temperature, humidity and motion sensors on pumps, blowers, poles, transformers and turbines, and sells hardware plus continuous monitoring to utilities | [Talos site](https://www.talos-us.com/); [YC page](https://www.ycombinator.com/companies/talos-us) | Undated / 2026-12-17 | Company site; no customers named |
| Y69 — Shire Intelligence (F26) uses a restaurant's existing CCTV for table status and guest attention, and also sells a POS with AI agents. It offers a Vision add-on tier, names customers, claims $40K+ in average annual savings, and lists no food-safety features | [Shire site](https://shireintelligence.com/) | Undated / 2026-12-17 | Company claim |
| Y70 — Synara (F26) monitors existing cameras with AI, and trained operators verify each event. Security integrators resell it white-label for monthly fees. It offers a Loss Guarantee up to $25,000; "person down in a lobby" is one example event. The founder co-founded Calipsa, which Motorola Solutions acquired | [Synara site](https://synaraops.com) | Undated / 2026-12-17 | Company site |
| Y71 — Verdun (F26) runs a monitoring center where AI agents review alarms and humans dispatch. It reimburses $20,000 if a miss leads to damage | [Verdun site](https://verdun.ai) | Undated / 2026-12-17 | Company site |
| Y72 — Bayworks (F26) captures technicians' car repairs with smart glasses. It reports close to seven figures of contracted ARR in 4 months, from 8 dealership groups and 50,000+ repairs, and says the data is meant as "context for robots" later. Two-person team | [YC page](https://www.ycombinator.com/companies/bayworks); [Bayworks site](https://bayworks.app) | Undated / 2026-12-17 | Company claim. The launch post says 80+ dealerships, probably counting stores rather than groups |
| Y73 — Theseus Robotics (F26) restocks grocery stores overnight with its own humanoid, under a "one monthly fee", no-purchase model. Lists deployments in Zürich and San Francisco | [Theseus site](https://theseus.bot/) | Undated / 2026-12-17 | Company site |
| Y74 — Deploy Robotics (F26) puts robots on warehouse stations. A failure judge hands problems to remote teleoperators, and throughput is guaranteed with no capital spend | [Deploy site](https://deployrobotics.co/); [YC page](https://www.ycombinator.com/companies/deploy-robotics) | Undated / 2026-12-17 | Company site |
| Y75 — Odin Robotics (F26) connects a factory's ERP to existing robots and installs arms. It charges an integration fee plus a monthly fee per robot. Named customer: PBC Linear | [Odin site](https://odin-robotics.com) | Undated / 2026-12-17 | Company site |
| Y76 — Rhem Labs (F26) is building a two-armed home care robot with medication and routine reminders. Target price $15–20K; free beta from Q1 2027 | [Rhem site](https://rhem.ai) | Undated / 2026-12-17 | Company site; no pilots disclosed |
| Y77 — Saccade (F26) makes a VR eye-tracking attachment that scores early Alzheimer's markers. A wellness version is sold through longevity practices: $62K ARR two weeks after beta. An FDA Class II submission is planned | [YC page](https://www.ycombinator.com/companies/saccade) | Undated / 2026-12-17 | Company claim |
| Y78 — Mantle Machines (F26) deploys and maintains ~20 machine types, including compressors and chillers, for a flat monthly fee per unit | [Mantle site](https://www.mantlemachines.com/) | Undated / 2026-12-17 | Company site |
| Y79 — Avout (F26) packages equipment financing for robot fleets and data centers. It reports 3 live deals and $10M in LOIs | [YC page](https://www.ycombinator.com/companies/avout) | Undated / 2026-12-17 | Company claim |
| Y80 — Trepo (F26) sells a $99 countertop kitchen camera on preorder, plus "Food Club" at $9.99 a month after 3 free months | [Trepo site](https://hellotrepo.com/) | Undated / 2026-12-17 | Company site |
| Y81 — Rodeo Robotics (F26) builds robots for vehicle inspection and routine service. It says they are autonomous for 96% of execution time on first tasks | [YC page](https://www.ycombinator.com/companies/rodeo-robotics) | Undated / 2026-12-17 | Company claim |
| Y82 — Ageospatial (F26) gives property underwriters building materials and roof condition from imagery, and mentions no claims use case. Hesper AI (F26) builds agents that investigate P&C claims. Hundred (F26) makes a benchtop station that images whole trays of parts | [Ageospatial site](https://ageospatial.com/); [Hesper YC](https://www.ycombinator.com/companies/hesper-ai); [Hundred site](http://hundred.systems/) | Undated / 2026-12-17 | Company sites and directory text |
| Y83 — F26 companies that share our buyers but are not physical AI: Ascenix (senior-home operations, incl. incident reporting), Fleety (dispatch for trades), DeepMark (caller ID for AI voices), Canos (cancer blood test for dogs) | [Ascenix](https://www.ycombinator.com/companies/ascenix); [Fleety](https://www.ycombinator.com/companies/fleety); [DeepMark](https://www.ycombinator.com/companies/deepmark); [Canos](https://www.ycombinator.com/companies/canos) | Undated / 2026-12-17 | Directory text only |
| Y84 — Axonnic and Hemlock (F26) capture muscle effort and force (EMG) during human demonstrations. Preload (F26) puts wearable sensors on surgeons. All three sell the data for robot training | [Axonnic](https://www.ycombinator.com/companies/axonnic); [Hemlock](https://www.ycombinator.com/companies/hemlock); [Preload](https://www.ycombinator.com/companies/preload) | Undated / 2026-12-17 | Directory text only |
| Y85 — F26 consumer devices: The Subvocal Company (>$150K in preorder deposits), STASIS (first preorder batch sold out), Raven and Cyclon (phones with agent operating systems) | [Subvocal](https://www.ycombinator.com/companies/the-subvocal-company); [STASIS](https://www.ycombinator.com/companies/stasis); [Raven](https://www.ycombinator.com/companies/ravenphone); [Cyclon](https://www.ycombinator.com/companies/cyclon) | Undated / 2026-12-17 | Company claims |
| Y86 — F26 retrofit and defence autonomy: Foreshadow (autonomy model retrofitted onto existing military vehicles), Streamline (drop-in GPS-free navigation module for existing flight controllers), Ailit (battery wagon that powers existing locomotives). Ten F26 keeps are defence or dual-use, e.g. Degla and Kairox | [Foreshadow](https://www.ycombinator.com/companies/foreshadow-industries); [Streamline](https://www.ycombinator.com/companies/streamline-systems); [Ailit](https://www.ycombinator.com/companies/ailit); [Degla](https://www.ycombinator.com/companies/degla-inc); [Kairox](https://www.ycombinator.com/companies/kairox-systems) | Undated / 2026-12-17 | Directory text only |
| Y87 — Human Archive (W26), which does egocentric stereo capture, was described as the most requested startup at W26 Demo Day | [Wing VC](https://www.wing.vc/content/human-archive-the-common-crawl-for-embodied-intelligence) | 2026 / 2026-12-17 | Investor blog; the batch is not covered here |
| Y88 — "transload", listed as a YC company with batch label "P26", measures less-than-truckload freight from existing security cameras | [Launch HN mirror](https://hn.nuxt.dev/item/48463273) | Undated / 2026-12-17 | Found via search only; the batch label and company details are unverified; outside the covered batches |
| Y89 — Funded non-YC sellers named in the ranking report: Dantherm (drying monitoring), ConnectedFresh (refrigeration monitoring), Rentokil (AI-camera pest monitoring), Kargo (dock camera towers; $42M Series B), SafelyYou (fall detection; $43M Series C, >$100M raised), Halter (cattle collars), AiDash (satellite trim prioritisation) | [Dantherm](https://danthermgroup.com/uk/insights/the-benefits-of-remote-monitoring-in-water-damage-restoration); [Hospitality Technology](https://hospitalitytech.com/startup-spotlight-connectedfresh-innovates-data-driven-sensor-tech); [Rentokil](https://www.rentokil.com/au/commercial-pest-control/digital-pest-control/pestconnect-optix); [TT News](https://www.ttnews.com/articles/kargo-42m-ai-warehouse-tech); [Business Wire](https://www.businesswire.com/news/home/20250128706931/en); [Feedstuffs](https://www.feedstuffs.com/agribusiness-news/halter-raises-255m-more-than-doubles-valuation-over-the-year); [NBC New York](https://www.nbcnewyork.com/news/business/money-report/how-one-climate-startup-aims-to-use-ai-to-protect-the-power-grid/5790253/) | 2025–2026 / 2026-12-17 | Carried from the [ranking report](2026-12-17-viability-and-cap-ranking.md#evidence) (V06, V11, V17, V20, V26, V40, V47); not rechecked here |
| Y90 — Our top-20 ideas, ranks, buyers and scores | [Viability and cap ranking](2026-12-17-viability-and-cap-ranking.md); [scoring worksheet](../sources/2026-12-17-viability-and-cap-ranking-notes/scoring.md) | 2026-12-17 | Our own desk ranking; the scores are opinion |

## Implications

- **Ideas that lost their obvious wedge among YC peers** (opinion):
  - **Slip Log in grocery.** Kirana AI was acquired, and plain-English camera platforms can express spill alerts [Y19, Y51].
  - **Facility fall detection.** Semiotic joins SafelyYou [Y33, Y89].
  - **The laundry robot as a general folding robot.** OS3, Parametric and Nori already fold [Y52, Y37, Y53].
  - **Tree Sway's utility buyer.** Utilities now have a YC-backed video vendor, Kanopy [Y67].

  To stand apart from YC peers, these would need a different buyer, artefact or channel.
- **Ideas worth re-aiming** (opinion):
  - **Heat-pump QA:** aim at manufacturers' and distributors' warranty teams, feeding the paperwork that tools like Kebra already file [Y60, Y72].
  - **Equipment Ears:** aim at school food service, or sell through service networks [Y57, Y78].
  - **Dock Witness:** aim squarely at freight claims, possibly as software on existing dock cameras, before Dream moves to docks [Y50].
  - **Kitchen check:** sell as food-safety compliance through POS vendors or camera integrators [Y69, Y70].
  - **Departure Check:** must show what van sensing proves that field-service software cannot [Y60].
- **Pricing and guarantees** (opinion). First tests for the hardware ideas could ask about per-job, per-load or monthly pricing with a capped guarantee. That is what YC peers now offer [Y54, Y62, Y70, Y73].
- **No YC peer found** for Damp Log, Pest Map, Exact Match, Stove guard, Charge Guard, pet health, Grandparent Firewall, Move the Shelf, a camera-based livestock product or a cheap Dose Companion. This is neutral evidence:
  - Funded non-YC sellers already exist for several of them, such as Dantherm, Rentokil and Halter [Y89].
  - W26 and X26 were not checked.
- **YC's stated direction.** The RFS lists favour supply chain, defence, data layers and financing [Y08–Y10]. Few of our top 20 sit under those headings. Our consumer home-safety ideas had no YC analogue in the covered batches (opinion).
- **Next investigations:**
  - rerun the W26 and X26 triage (101 candidates);
  - add YC peers to the one-page crowding check proposed in the ranking report;
  - find out who bought Kirana AI and Nexa Labs, and whether their products are still sold.
- **Decisions.** This report proposes no shortlist, park or reject calls.

## Open questions

- Do W26 and X26 hold direct competitors for Damp Log, Equipment Ears, Pest Map or Heat-pump QA?
- Who bought Kirana AI and Nexa Labs, and at what price? Were these product exits or acqui-hires?
- Will Dream move to loading docks, Shire to back-of-house, or Synara to non-security alerts? None of their public pages say so.
- What do Dream, OpenVector, Semiotic and Norra charge? None publish prices.
- Does Bayworks' dealership model transfer to HVAC, where the manufacturer rather than the dealer may be the payer?
- Is spending on robot data (DeepReach, Cortex, Aktoria) durable enough to fund a second revenue line for our deployed cameras, or does it hang on a few labs' budgets?
- Does YC's shift towards defence and supply chain lower the odds for consumer and home-safety ideas? The data here cannot tell.
