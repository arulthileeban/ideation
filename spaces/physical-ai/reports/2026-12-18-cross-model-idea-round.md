# Claude, Gemini and GPT converge on custody records and AI-checked amateur hands; Gemini adds proof that factory checks work, GPT adds return, door and fit checks

- **Space:** physical-ai
- **Date:** 2026-12-18
- **Type:** market scan
- **Status:** draft

**This is speculative ideation. No external evidence was gathered, by design. Model outputs are model text, not evidence. All marks and picks are opinion. Shortlist, park and reject calls belong to the repo owner.**

## Summary

- **Answer:** across 1,119 raw ideas (Claude 447, Gemini 301, GPT 371), two jobs reached all three models where the prompt did not name the job. The first is a custody or condition record for goods while they are in someone else's hands (in transit, on rent, at return). The second is amateur hands, checked by AI and paid by a third party: tenants patching walls for their landlord's deposit, and local sewers doing repairs funded by a brand. Grave upkeep, film continuity, renting a sense for one job, and tap-to-find-flaws also reached all three models, but the shared prompt named those settings or methods.
- **Claude's top 15:** T3, T5, T7, T9 and T11 got job-level support from both outside models. T14 got it from Gemini, with partial support from GPT. T2, T4, T6 and T8 got only partial support. T1, T10, T12, T13 and T15 got none.
- **What the outside models added:** Gemini added an industrial "prove the check still works" family: deliberate defects on lines, physical red-teaming of robot fleets, click-proof for connectors, slip-sensing skins and a hood grease gauge. GPT added checks for buildings, retail and rentals: rental returns, door diagnosis, assembly testing before launch, sofa-fit checks along the delivery route, and tap baselines for rented items.
- **Picks:** 8 Gemini ideas and 7 GPT ideas, chosen with an unsummed S/P/D/G filter. The combined watchlist has 25 entries in 8 families, each marked with which models support it. In my opinion, the candidates for [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md) are "AI-checked amateur hands paid by a third party" as a new idea, and custody-at-return as a module of idea 1. Neither has been added.
- **Caveat:** the shared prompt planted part of the convergence. The seven Gemini chats are probably not independent of each other, and Claude's seven generators share one model. GPT's seven calls were independent. Nothing here has been tested with a buyer.

## Question

Claude's seven-lens round produced T1–T15. When Gemini and GPT get the same seven lens prompts, where do the three models land on the same job? What does each outside model add? Which outside-model ideas pass a light filter for a combined watchlist?

## Findings

### 1. Method and caveats

- **Inputs.**
  - Claude: 447 ideas across 7 notes files [G01–G07]. The round report [G22] summarises them as T1–T15, K1–K19, 8 mechanisms and wild cards.
  - Gemini: 301 ideas across 7 files [G08–G14]. It ran in gemini.google.com, Chat mode, with the model selector on Auto, one fresh chat per lens.
  - GPT: 371 ideas across 7 files [G15–G21]. The Codex CLI reported the model as `gpt-6.1-sol` at high reasoning effort. Each lens was a separate call with no saved session. GPT's prompt was Gemini's plus one sentence asking it to answer directly.
- **Idea references.** "Cl BIZ 3" is Claude business-lens idea 3. "Gem BIZ 17" and "GPT BIZ 1" follow the same pattern. The lens codes are INV (inversions), FUT (2036 pulled back), UNS (unserved), COL (forced collisions), ACT (machines that act), BIZ (business models) and SEN (senses).
- **Independence.**
  - The three models are independent of each other.
  - GPT's seven calls are independent of each other.
  - Gemini's chats probably are not. Its 2036 top five names an idea from the inversions chat, and the same spark ("eavesdropping on wax") appears in UNS 5 and SEN 28 [G27].
  - Claude's seven generators share one model.
  - So a three-model convergence is the strongest signal here, a two-model convergence is next, and convergence within one model is weak.
- **Prompt seeding.** Every lens prompt carried example lists [G30]. Examples include funeral directors, film sets, beekeepers, colour-blind electricians, "rent for an hour", "deliberately wrong", fruit ripeness and the inside of walls. Where a convergence matches a planted example, it shows the models read the same prompt, not that the job is strong. Each convergence in section 4 is marked for this.
- **Filter.**
  - S: surprise.
  - P: a payer who plausibly pays.
  - D: two founders could demo it in 4–6 weeks.
  - G: a gap, both from big tech and from our existing pool.
  - Marks are ✓ / ~ / ✗. They are not summed, and unknown is not neutral ([FRAMEWORK.md](../../../FRAMEWORK.md)).
- **Model text as data.** All marks and picks are opinion. Model text was read as data. Each model's trailing follow-up offers were ignored.

### 2. How the outside models differ from Claude (opinion)

| | Claude | Gemini | GPT |
|---|---|---|---|
| Ideas (🌶 wild) | 447 | 301 (33) | 371 (81) |
| Domains | Homes, rentals, small trades, death and estates, insurance-adjacent records, robot fleets | Industrial and B2B: packaging lines, grain, scrap, cleanrooms, ports, rail, road departments, telecom towers, data centres, aerospace harnesses, solar and wind, airports | Venues and events (weddings, theatres, film sets, museums, libraries), crafts and hobbies, rental and retail returns, building fixtures, accessibility. Little industrial, insurance or farm content |
| Tone | Plain, with a buyer and a crude version for most ideas | Terse and jargon-heavy. Each idea runs as name, device, payer and a three-word spark | Whimsical names (Goblin, Oracle, Whisperer, Confessional) but plain descriptions. Hedged: "a proposed sub-$5 sticker", "speculative 4–6-week build" |
| Payers | Named, and often argued | Named with confidence. Only 3 "(unverified)" tags in the whole output | Every payer is tagged "(guess)". No "(unverified)" tags, but also almost no claims that need one |
| Recurring mechanisms | Saved-state diff; dumb tags, smart reader; person as the robot; pay on camera verdict; rent the episode | "Retrofits beat greenfield" (in 4 of 7 pattern lists); calibrated or deliberate failure as a gauge; tactile skins on existing grippers; liability as the buyer's motive | A person loads the object and a narrow machine does one step; an instrumented human service first, autonomy later; AI makes tiny jobs verifiable enough to sell; disposable traces read later; leagues and tournaments |
| ACT lens | Most ideas name what the machine perceives | By my count about 30 of 42 ideas state no perception or AI | Most ideas state perception ("reads", "identifies", "recognizes") |
| INV "make it worse" | Bad robots as security and social tests | Fault injection to calibrate machines (mislabels, tare bias, GPS offsets, fake potholes) | Human-experience research: robots that confuse, annoy or misinstruct people so designers can fix the product |
| Forced collisions | Varied draws | Object and verb paired by index, so only 16 object–verb pairs | Varied draws ([object × verb × setting]) |

Shared anchors show up as trivial convergences. Examples are laundromat off-peak trades (Cl COL 30, Gem COL 17, GPT COL 52) and bowling-lane oil (Cl COL 23, Gem COL 9). The COL settings of all three models overlap heavily: cemeteries, laundromats, marinas, pawnshops and film sets.

### 3. Rule breaks

- **Gemini.**
  - One clear break: LoftScent (Gem UNS 30) is pest monitoring, an excluded area.
  - Borderline:
    - StudGhost (Gem FUT 9) names termite galleries.
    - ChalkLock (Gem UNS 12) is near wet-floor drying.
    - DockGull (Gem UNS 34) and the Pigeon pusher (Gem ACT 2) deter birds.
    - The WallEcho top-5 note names senior-living operators.
    - HandSwap (Gem FUT 5) is teleoperated hands, near excluded robot data capture.
  - No invented statistics or companies. Real products appear only as parts (Roomba, GoPro, Raspberry Pi, ESP32).
  - Gemini makes ten or so statements that read as factual without an "(unverified)" tag [G28]. None was used as evidence.
- **GPT.**
  - A keyword check of all seven files found no idea in an excluded area. The terms checked were fall, stove, battery, pest, weed, laundry, livestock, barn, medication, scam, heat pump, vegetation, litter, elder, humanoid, teleoperation, training data, spill, dock, cooler, drying and moisture. "Litter" hits only Beach Obituary, which is beach rubbish, not pet litter.
  - No invented statistics or companies.
  - Payers are all "(guess)" [G29].
- **Claude.** Claude's own rule checks are in [G22].

### 4. Cross-model convergences

"Models" counts models that reached the job itself. "+½" means another model reached it only partly or by mechanism. "Seeded" means the shared prompt named the setting, group or method.

| # | Job | Claude | Gemini | GPT | Models | Seeded? | Bears on |
|---|---|---|---|---|---|---|---|
| X1 | Custody or condition record while goods are in someone else's hands | K2: SEN 45, FUT 13, FUT 23, INV 22, BIZ 12–13 | INV 1 FrictionPeel, INV 15 PaperFuse, INV 41 ColdSnapStrip, FUT 24 GripLedger | INV 7 Bruise Receipt, FUT 23 Object Passport, FUT 24 Rental Reset, FUT 32 Parcel Bedside Manner, COL 35 Costume Covenant, COL 48 Prop Promise | **3** | No | T7; Dock Witness (#5); idea 1 |
| X2 | Amateur hands, checked by AI, paid by a third party: tenant patching for the landlord, local sewers for brands, potholes for cities | K3/K14: BIZ 2, BIZ 3, BIZ 25, BIZ 47 | BIZ 17 LeaseLoom, BIZ 33 SubletSpec, BIZ 39 SeamCoach, BIZ 11 PotholeGuild | BIZ 1 Deposit Dojo, BIZ 25 Tenant Tool Butler, BIZ 22 Stitch Relay, BIZ 7 Scuff League, BIZ 12 Costume Resurrection | **3** | Method yes (landlords, brands, "AI directing human hands"); the specific pairs no | T3 |
| X3 | Grave upkeep by local tenders, checked by photo, sold through funeral directors | K1: INV 42, BIZ 6, UNS 38–39, ACT 44 | BIZ 21 TombMoss, ACT 36 Headstone Moss Brush | BIZ 4 Cemetery Tender, UNS 28–29 | **3** | Yes | T5 |
| X4 | Restore a set or stage to its reference between takes | K10: FUT 40, UNS 19–20, BIZ 22 | BIZ 6 SetTwin, BIZ 31 ScriptRig | UNS 14 Continuity Goblin, BIZ 40 Set Continuity Hands, UNS 1 Backstage Whisper | **3** | Yes | T9 |
| X5 | Rent a sense or tool for one job | K6: INV 15, 51, 52 and others | INV 7 HourlyHammer, INV 13, INV 30 RentAThermal, INV 37 RentALidar, FUT 36 | INV 38 Screech Librarian, INV 48 Borrowed Nose, INV 31, BIZ 13 | **3** | Yes ("rent for an hour") | T11 |
| X6 | Verdict at the counter: what is it, is it real, what has happened to it | FUT 22, COL 19, 38, 55, SEN 42–43 | COL 31 RuleCertifier, BIZ 27 PawnLens, SEN 6 Patina Historian Lens, FUT 3 SpecSnap | FUT 9 Pocket Materials Court, SEN 47 Repair Archaeologist, FUT 1 Salvage Sommelier, INV 39 | **3** | Partly (pawnshops among COL settings) | Legit Loupe, Old Guy (earlier small cap) |
| X7 | Tap or listen for hidden flaws | K12: SEN 6–8, SEN 24, COL 51 | SEN 13 Plaster-Void Thumper, SEN 21, UNS 26 KilnBreath | SEN 43 Ceramic Knock Translator, INV 6 Tap Passport, INV 38, SEN 15, FUT 7 | **3** | Partly (bridge stress) | Knock (#23) |
| X8 | See inside walls or slabs | K11: FUT 6, FUT 7, SEN 3 | FUT 36 SlabRadar, FUT 9 StudGhost, SEN 1, SEN 13 | FUT 3 Cable Archaeologist, SEN 3 Wall Knuckle | **3** | Yes | Wall X-ray / Dig Clear (#21); T8 |
| X9 | Follow fermentation by sound | COL 24 Airlock Ear, SEN 52, UNS 44 | SEN 9 Sourdough-Bloom Earbuds | SEN 30 Fermentation Ear, FUT 30 | **3** | No | Peak Clock (#34=) |
| X10 | Coach a physical skill through haptics between lessons | SEN 13, 18, 20, 23, 27 | SEN 7, 17, 26, 34 | SEN 1 Clay Ghost, SEN 9, SEN 29 Weld Rhythm, SEN 34 | **3** | Yes | Arc Ear (#31) |
| X11 | Judge fruit ripeness by touch | K9: SEN 1, SEN 2 | SEN 2 Avocado Whisperer Ring | SEN 2 Fruit Oracle, FUT 29 | **3** | Yes | — |
| X12 | Listen to hives | K19: SEN 12, UNS 12 | UNS 5 HivePulse, SEN 28 | UNS 22 Hive Translator | **3** | Yes | Hive Ear |
| X13 | Pipe organs that report their own faults | UNS 25, BIZ 60 (wild card) | UNS 41 OrganVoce | UNS 26 Organ Gremlin | **3** | Partly (church volunteers; organs not named) | — |
| X14 | Restoration machines: beaver-style structures, moss walls, oyster-shell reef | ACT 2, ACT 4, ACT 5 | ACT 25 Beaver-Dam Notcher, ACT 18 Oyster-Shell Tumbler | ACT 6 Beaver Intern, ACT 7 Moss Mosaic, ACT 10 Oyster Interior Designer | **3** | No | — |
| X15 | Single-axis finishing: grout, caulk, drain grates | ACT 45, ACT 46, ACT 69 | ACT 1 Grout-Slurry Squeegee Rail | ACT 44, ACT 45, ACT 50 | **3** for grout; 2 for caulk and grates | No | — |
| X16 | Sensory substitution for groups the prompt named (one hand, colour-blind electricians, deaf parents) | UNS 32–34 | UNS 14 GlossCheck, UNS 15, UNS 16 CryGloss | UNS 2–4 | **3** | Fully | — |
| X17 | Deliberately wrong as a test | Mechanism 3; INV 3 Trojan Delivery Bot | INV 8 MisprintBot, INV 12, INV 14, INV 18, INV 23, INV 29, INV 31 | INV 2 Entropy Table, INV 5, INV 27, INV 41, INV 42 | **3** (mechanism) | Yes ("deliberately wrong") | Canary Defects, Robot Red Team, Assembly Autopsy. The target differs by model: people (Claude), machines (Gemini), product experience (GPT) |
| X18 | Cheap unpowered traces that AI reads later | Mechanisms 2 and 8; INV 19 Clicker Mesh | INV 1, INV 15, INV 41 | INV 7, INV 9 Shadow Accountant, INV 11 Door Autograph, INV 25 Tearaway Route; named in GPT's pattern list | **3** (mechanism) | Partly ("no electricity", "under $5") | T7; idea 1 |
| X19 | Reset a room or space to a saved target state | FUT 1, INV 14, BIZ 41 | BIZ 33 SubletSpec (baseline only) | BIZ 28 Reverse Escape Room, UNS 49 Remote Hut Custodian, BIZ 2 Wedding Reset | **2** +½ | No | T6 |
| X20 | Sort a dead person's belongings with stories and family claims | K1: BIZ 5, UNS 8, FUT 10 | BIZ 14 HeirloomSwap (partial) | UNS 5 Last Things Table, FUT 49 Memory Excavator | **2** +½ | Partly (recently bereaved) | T4 |
| X21 | Sort textiles by fibre and decide resale, rag or recycling | K7: INV 36, FUT 20, ACT 80, SEN 42 | FUT 23 ThreadLens | FUT 21, FUT 4, ACT 2 (partial) | **2** +½ | No | T14 |
| X22 | Odour as evidence in landlord or neighbourhood disputes | FUT 3, FUT 36, BIZ 40 | FUT 1 SmellGrid, FUT 15 StinkToll | FUT 6 Smell Undo, INV 48 (partial) | **2** +½ | Yes (smell sensing) | T11 |
| X23 | Grade scrap alloys | COL 34, COL 51 | FUT 30 AlloySniff | FUT 1 (partial) | **2** +½ | No | — |
| X24 | Stand fallen things back up | K4: ACT 68, BIZ 1, INV 56 | ACT 22 Crosswalk-Cone Righter | — | **2** (mechanism) | No | T1 |
| X25 | Marina lines and docks | COL 11, COL 48, ACT 77 | UNS 27 MooringMite, COL 3 SlipPenance, ACT 12 | UNS 47 (partial) | **2** +½ | Partly (marinas among settings) | Dock Watch |

Smaller hits on Claude's K list:
- Gum removal (K16) gained Gemini (Gem ACT 14).
- Cheese (K18) gained GPT (GPT SEN 22).
- Holiday lights (K15) gained GPT, but for untangling rather than hanging (GPT INV 21, BIZ 35).
- Haunted attractions (K17) touched Gemini only in a spark (Gem SEN 36).
- Used cars (K5) and lost property (K8) got nothing from either outside model.

**Reading (opinion).** X1 and X2 matter most. They reached all three models, and the specific payer and job pairs were not planted. In X2, those pairs are a landlord paying for tenant patching and a brand paying for local sewing. X3–X5 and X8–X12 reached all three too, but the prompt named the setting. They show that the models read the same prompt more than they show that the jobs are strong. X17 and X18 are agreements on method, not on any one product.

### 5. Support for Claude's top 15

| Item | Gemini | GPT | Verdict (opinion) |
|---|---|---|---|
| T1 Robot AAA | Method only (Gem ACT 22 stands cones up). Robot Red Team shares the buyer | None | No job-level outside support |
| T2 Proxy Hands | Partial: Gem FUT 19 FingerFerry, FUT 32 WrenchTwin (remote tech guides local hands) | Partial: GPT FUT 12 Scratch Surgeon (remote craftsperson coaches a local operator) | Three models, partial |
| T3 One Master, Twenty Hands | ✓ LeaseLoom, SeamCoach, PotholeGuild | ✓ Deposit Dojo, Tenant Tool Butler, Stitch Relay | **Strongest: three models, unplanted pairs** |
| T4 Executor's Kit | Partial: HeirloomSwap | Partial: Last Things Table, Memory Excavator | Only the inventory part got support. The empty-house and post parts got none |
| T5 Grave Keeper | ✓ TombMoss | ✓ Cemetery Tender | Three models, seeded |
| T6 House Save-State | Partial: SubletSpec | Partial: Reverse Escape Room, Remote Hut Custodian | Partial |
| T7 Rental Black Box | ✓ FrictionPeel, PaperFuse, GripLedger | ✓ Bruise Receipt, Rental Reset, Parcel Bedside Manner, Object Passport | **Three models, unseeded** |
| T8 Draw Witness | Partial: Gem FUT 27 SpecsTwin (as-built records) | Partial: GPT FUT 3 Cable Archaeologist (after the wall closes) | Partial. Neither outside model named the lender as payer |
| T9 Continuity Cam | ✓ SetTwin, ScriptRig | ✓ Continuity Goblin, Set Continuity Hands | Three models, seeded |
| T10 Second Ear | None | Method only (GPT INV 38, SEN 15, FUT 7 locate noises, but not in used cars) | None. Car-noise apps exist [G22, N30] |
| T11 Diagnosis by Mail | ✓ rented sensing kits, SmellGrid | ✓ Screech Librarian, Borrowed Nose, Draft Confessional | Three models, seeded |
| T12 Dent Whisperer | None | Method only (GPT ACT 42 Furniture Chip Filler, FUT 12) | None |
| T13 Piano Pin Turner | Different piano job (Gem ACT 13 steams key felts) | Organ, not piano; GPT BIZ 16 directs basic tuning | Essentially none |
| T14 Thrift Station | ✓ ThreadLens | Partial: Fabric Truth Teller, Return Court, Seam Liberator | Two models plus partial |
| T15 Bin-as-Ledger | Method only (GreaseTax reads residue) | None | None |

### 6. Ideas only the outside models produced

**Gemini-only clusters**
1. **Fault injection and self-audit.** Examples: MisprintBot, WrongScale, WrongMapPuck, DecoyPothole, FogDecoy, QuietSabotage, DustSaboteur, GreaseTax. Claude had deliberate faults only as people tests.
2. **Inspection of heavy industry and bulk materials.** Examples: GrainJudge, SiloSigh, AlloySniff, plus pipe and rig ideas.
3. **Proof of correct assembly** (KnuckleTax, HourlyHammer, WrenchTwin, PalmScribe), and tactile sensing retrofitted to existing grippers (SkinPatch, CallusOS).
4. **Forensics for cold-chain spoilage** (RotRadar, SpoilNose). Marine insurers are named as payers.
5. **Machines that prevent building service calls.** Examples: Condensation-Line Flush Clip, Elevator-Threshold Grit Sweeper, Window-Track Vacuum Shuttle.
6. **Interlocks and friction actuators gated by AI.** Examples: PinSaboteur, GhostHinge, TruckLock, HubLock, SealSpite.
7. **Listening to infrastructure and line tension.** Examples: GrateEar, MooringMite, BellToll, WhisperPylon, RustTicker.
8. **Remote operations at telecom sites, data centres and airports.** Examples: FingerFerry, BoardBroker.
9. **Waterways and carbon measurement.** Examples: PeatProbe, Tidal-Pool Micro-Rake.
10. **Hobby crafts.** Bonsai, golf grip, sourdough, kilns.

**GPT-only clusters**
1. **Research rigs that misbehave on purpose.** Examples: Entropy Table, Box of Bad Instructions, Queue Goblin, Confused Visitor, Packaging Funeral, Tantrum Toaster.
2. **Rehearse a space or a purchase before committing.** Examples: Rental Regret, Fit-Check Theater, Space Treaty, Ghost Furniture.
3. **Building fixtures that misbehave.** Door Diplomat, Door Autograph, Sulking Doorstop.
4. **Event resets and teardown.** Examples: Wedding Reset, Last-Day Robot, Chair Custody, Chair Slipper, Pew Crew.
5. **Triage of returns and repairs.** Return Court, Assembly Autopsy, Suitcase Surgeon, Scratch Surgeon.
6. **Wayfinding and accessibility in venues.** Sign Whisperer, Threshold Translator, Sidewalk Diplomat.
7. **Interfaces for busy hands, using gestures or feet.** Boot Translator, Monastery Mouse.
8. **Vending stock and failed vends.** Route Gossip, Vend Judge.
9. **Shaping room acoustics.** Quiet Sculptor, Borrowed Hush, Silence Compass.

### 7. Light filter: Gemini candidates (opinion; marks not summed)

| ID | Candidate (source) | S | P | D | G | Call |
|---|---|---|---|---|---|---|
| GF01 | Shock Witness Strip (Gem INV 1, 15, 41; FUT 24) | ~ | ✓ shippers, insurers | ✓ | ✗ shock, tilt and temperature labels exist (memory) | Merged into T7 / idea 1 |
| GF02 | Grease Gauge (Gem INV 5 GreaseTax) | ✓ | ~ hood cleaners, restaurant groups | ✓ | ✓ the pool's Tank Truth covers traps, not hoods | **Pick** |
| GF03 | Duct Pulse (Gem INV 14 QuietSabotage) | ✓ | ~ commissioning firms | ~ needs control-system access | ~ duct leakage tests exist (memory) | Near miss; building commissioning is parked under D-003 |
| GF04 | Canary Defects (Gem INV 8 MisprintBot, INV 29 WrongScale) | ✓ | ✓ QA must show inspection works (assumption) | ✓ | ~ manual challenge tests exist (memory) | **Pick** |
| GF05 | Robot Red Team (Gem INV 18, 23, 12) | ✓ | ~ fleet operators, insurers | ✓ | ✓ | **Pick** |
| GF06 | Hourly metrology rental (Gem INV 7, 13, 30, 37) | ✗ K6 | ~ | ✓ | ~ | Cut; supports X5 |
| GF07 | Click Proof (Gem FUT 18 KnuckleTax; FUT 31, FUT 32, INV 7) | ✓ | ~ contract manufacturers, harness shops | ✓ contact mic on a jig | ~ seating checks may exist (memory) | **Pick** |
| GF08 | SmellGrid / StinkToll (Gem FUT 1, 15) | ~ | ~ landlords, cities | ✓ | ~ air-quality monitors exist (memory) | Cut; supports T11, X22 |
| GF09 | Slip Skin (Gem FUT 4 SkinPatch, FUT 11 CallusOS) | ~ | ~ contract packagers | ✓ | ~ 6thSense and Proception sell touch to robot labs [G24] | **Pick** |
| GF10 | SlabRadar / StudGhost (Gem FUT 36, 9) | ✗ X8, rank #21 | ✓ concrete cutters | ✓ | ✗ GPR scanning services exist (memory) | Cut |
| GF11 | Grain Ear (Gem UNS 18 SiloSigh, FUT 10 GrainJudge) | ✓ | ✓ elevators, co-ops | ~ needs a working bin in season | ~ temperature and moisture cables (memory) | **Pick** |
| GF12 | GrateEar (Gem UNS 2) | ~ | ~ sewer contractors | ~ manhole access | ~ sewer flow sensors (memory) | Near miss |
| GF13 | HivePulse (Gem UNS 5, SEN 28) | ✗ Hive Ear | ✗ | ✓ | ✗ hive monitors exist (memory) | Cut |
| GF14 | GlossCheck / CryGloss (Gem UNS 14, 16) | ✗ seeded | ~ | ✓ | ✗ phone apps, cry alerts (memory) | Cut |
| GF15 | MooringMite / SlipPenance (Gem UNS 27, COL 3) | ~ Dock Watch | ~ marinas | ✓ | ~ | Cut |
| GF16 | PinSaboteur (Gem COL 16) | ✓ | ~ pawnshops | ✓ | ✓ | Cut: smash-and-grab breaks the glass, not the latch (opinion) |
| GF17 | Counter verdict (Gem COL 31, BIZ 27, SEN 6) | ✗ X6 | ~ | ✓ | ✗ electronic gold testers, XRF (memory) | Cut; earlier small cap |
| GF18 | BoardBroker / WiperSpite (Gem COL 13, 44) | ✓ | ~ | ✗ airport and lift access | ~ dispatch software exists (memory) | Cut |
| GF19 | Service-call preventers (Gem ACT 3, ACT 9, ACT 31) | ~ | ~ HVAC techs, facility teams | ✓ | ~ float switches exist (memory) | Near miss; possible water-loss module |
| GF20 | Grout rail (Gem ACT 1) | ~ X15 | ~ | ✓ | ✓ | Cut: no perception |
| GF21 | Crosswalk-Cone Righter (Gem ACT 22) | ✓ | ~ road crews | ~ | ✓ | Cut: no AI; supports X24 |
| GF22 | Shoreline machines (Gem ACT 5, 12, 18) | ~ X14 | ✗ | ~ | ✓ | Cut |
| GF23 | PorchAuction (Gem BIZ 10) | ✓ | ✗ payouts unverified | ✓ | ~ | Cut |
| GF24 | Move-Out Touch-Up (Gem BIZ 17 LeaseLoom, BIZ 33 SubletSpec) | ~ X2 | ✓ landlords | ✓ | ✓ | **Pick** |
| GF25 | Repair Corps (Gem BIZ 39 SeamCoach) | ~ X2 | ~ brands | ✓ | ~ brand repair programmes exist (memory) | **Pick** |
| GF26 | SetTwin / ScriptRig (Gem BIZ 6, 31) | — | — | — | — | Merged into T9 |
| GF27 | Haptic skill coaching (Gem SEN 7, 10, 17, 34) | ✗ X10 | ~ | ✓ | ~ swing sensors exist (memory) | Cut |
| GF28 | Small crafts (Gem SEN 9, SEN 20, UNS 26) | ~ | ✗ | ✓ | ✓ | Cut |
| GF29 | FingerFerry / WrenchTwin (Gem FUT 19, 32) | ~ | ✓ tower operators | ✗ remote-site access | ~ remote-assist tools (memory) | Cut; supports T2 |
| GF30 | GazeReceipt (Gem FUT 14) | ~ | ~ fleet shops | ✓ | ✗ Bayworks captures repairs with glasses [G24] | Near miss |

### 8. Light filter: GPT candidates (opinion; marks not summed)

| ID | Candidate (source) | S | P | D | G | Call |
|---|---|---|---|---|---|---|
| PF01 | Rental Reset (GPT FUT 24, FUT 23; BIZ 2, ACT 4, COL 35) | ~ custody theme is known | ✓ rental shops argue deposits over missing parts (assumption) | ✓ camera mat, scale | ~ Dream checks heavy gear at yard gates [G24]; T7 logs during the rental | **Pick** |
| PF02 | Bruise Receipt / Parcel Bedside Manner / Prop Promise (GPT INV 7, FUT 32, COL 48) | ~ | ~ fragile-goods shippers | ✓ | ✗ shock labels and loggers exist (memory) | Merged into T7 / idea 1 |
| PF03 | Door Diplomat (GPT FUT 2; INV 11 Door Autograph) | ✓ doors are not in the pool | ~ property maintenance teams, door contractors | ✓ phone video, force gauge, mic | ✓ | **Pick** |
| PF04 | Return Court (GPT FUT 4) | ~ | ✓ refurbishers, retailers | ~ one category | ✗ returns software; Revise refurbishes laptops [G24] | Near miss |
| PF05 | Assembly Autopsy (GPT FUT 13; INV 27 Box of Bad Instructions) | ✓ | ~ kit and flat-pack brands | ✓ overhead phone, testers | ✓ Claude's BIZ 49 is a game, not a test | **Pick** |
| PF06 | Will It Turn (GPT FUT 5 Fit-Check Theater; INV 31 Rental Regret) | ✓ | ~ furniture retailers, movers | ✓ phone scan, clearance check | ~ AR room viewers exist (memory) | **Pick** |
| PF07 | Tap Passport (GPT INV 6; SEN 43) | ✓ joins X1 and X7 | ~ bike, ski, instrument rental and resale | ✓ sticker, phone mic | ~ coin-tap checks on composites are shop practice (memory) | **Pick** |
| PF08 | Last Things Table (GPT UNS 5; FUT 49) | ~ T4 inventory | ~ estate organisers, senior move managers | ✓ camera mat, label printer | ✓ | **Pick** (T4 module) |
| PF09 | Draft Confessional (GPT INV 8) | ✓ | ~ HVAC balancing contractors, facility teams | ✓ ribbons, phone video | ~ smoke pencils, anemometers (memory) | **Pick** |
| PF10 | Screech Librarian / Machine Whisperer / Deaf Mechanic's Ear (GPT INV 38, FUT 7, UNS 32) | ✗ Equipment Ears (#2), Knock, T10 | ~ | ✓ | ✗ | Cut; supports X7 |
| PF11 | Route Gossip / Vend Judge (GPT COL 36, 11) | ✓ | ~ vending operators | ✓ | ✗ vending telemetry exists (memory) | Cut |
| PF12 | Entropy Table / Tantrum Toaster / Queue Goblin / Packaging Funeral (GPT INV 2, 5, 41, 42) | ✓ | ~ design teams | ✓ | ~ transit shake tables and usability labs exist (memory) | Cut; Assembly Autopsy is the sharpest of this family |
| PF13 | Quiet Sculptor / Borrowed Hush (GPT FUT 15, COL 30) | ~ | ~ restaurants, podcasters | ✓ | ✗ acoustic consultants and apps (memory) | Cut |
| PF14 | Salvage Sommelier (GPT FUT 1) | ~ | ~ demolition crews, reuse shops | ~ | ~ overlaps AlloySniff and Claude's reuse ideas | Near miss |
| PF15 | Deposit Dojo / Tenant Tool Butler (GPT BIZ 1, 25) | — | — | — | — | Merged into Move-Out Touch-Up |
| PF16 | Stitch Relay / Scuff League / Costume Resurrection (GPT BIZ 22, 7, 12) | — | — | — | — | Merged into Repair Corps |
| PF17 | Cemetery Tender (GPT BIZ 4) | — | — | — | — | Merged into T5 |
| PF18 | Set Continuity Hands / Continuity Goblin (GPT BIZ 40, UNS 14) | — | — | — | — | Merged into T9 |
| PF19 | Turnover finishing (GPT ACT 42, 44, 45, 47 Nail Hole Dotter) | ~ X15 | ~ turnover crews | ~ | ✓ | Cut: painters fill holes in the same pass (opinion) |
| PF20 | Shelf Whisperer (GPT BIZ 11) | ~ | ✓ brands | ✓ | ✗ shelf-image recognition, merchandising services (memory) | Cut |
| PF21 | Cart Bounty (GPT BIZ 5) | ✗ Claude BIZ 27 | ~ | ✓ | ✗ cart retrieval services (memory) | Cut |
| PF22 | Colour Confessor / Crib Subtitles / One-Hand Extra Hand (GPT UNS 2–4) | ✗ seeded | ✗ users, accessibility funds | ✓ | ✗ apps and alerts exist (memory) | Cut |
| PF23 | Fruit Oracle / Clay Ghost / Weld Rhythm / Tent Ears (GPT SEN 2, 1, 29, 6) | ✗ seeded | ✗ / ~ | ✓ | ~ | Cut |
| PF24 | Boot Translator (GPT COL 23) | ✓ | ~ contractors | ✓ | ~ radios and voice assistants | Near miss |
| PF25 | Annual Untangler / Competitive Untangling (GPT INV 21, BIZ 35) | ~ K15 | ✗ | ✓ | ✓ | Cut |
| PF26 | Organ Gremlin (GPT UNS 26) | ✓ | ✗ small market | ~ | ✓ | Cut; three-model wild card (X13) |

### 9. Gemini picks (8)

Each pick lists its buyer, pitch, first crude version, cheapest first test and kill assumption. All are opinion. The load-bearing assumptions are in [G31–G38].

**1. Grease Gauge** (Gem INV 5 GreaseTax)
- *Buyer:* [B] commercial hood-cleaning firms and multi-site restaurant groups. Property insurers later, for kitchen fire risk (idea 1).
- *Pitch:* a sacrificial pad in the exhaust hood clogs at a known rate, so a pressure reading tells the cleaner how much grease has built up and when the duct really needs cleaning.
- *First crude version:* a differential-pressure sensor across a test pad in one hood, phone photos of the pad, and a simple model mapping pressure drop to grease load. Check it against the cleaner's photos at each service.
- *Cheapest first test:* five calls with hood-cleaning firms on how intervals are set and whether "clean when needed" or proof of condition would sell. Then two ride-alongs to photograph buildup against the time since the last clean.
- *Kill assumption:* required cleaning intervals (NFPA 96 in the US, from memory) fix the schedule whatever the gauge reads, so nobody gains from measuring.

**2. Canary Defects** (Gem INV 8 MisprintBot, INV 29 WrongScale)
- *Buyer:* [B] packaging and labelling lines with vision inspection or checkweighers.
- *Pitch:* on a schedule, the device slips known-bad items into the line (a misprinted label, an off-weight pack) and logs whether inspection rejects each one. QA gets running proof that the camera still works.
- *First crude version:* a label printer making deliberate defects, manual insertion at set times, and a log. Later, a small pusher on the conveyor.
- *Cheapest first test:* five calls with QA managers on how they verify vision systems now and what auditors ask for. Then one week of scheduled canaries on a co-packer's line.
- *Kill assumption:* plants already run manual challenge tests that auditors accept (memory), or vision vendors add self-tests, so automating it saves too little.

**3. Robot Red Team** (Gem INV 18 WrongMapPuck, INV 23 DecoyPothole, INV 12 FogDecoy)
- *Buyer:* [B] operators of sidewalk delivery robots, campus robots and robot-mower fleets. Insurers later. This is the same buyer as T1.
- *Pitch:* a kit of physical props and a scoring protocol that tests how a fleet copes with decoy obstacles, misleading markings and odd conditions on its own routes, before a city or insurer asks.
- *First crude version:* printed decoy-crack mats, cone patterns, reflective props and a test script, demonstrated first on consumer robot mowers and vacuums. No GPS spoofing, which is illegal in many places (memory).
- *Cheapest first test:* five calls with fleet safety leads and two with their insurers about what physical test evidence they show to cities or underwriters today.
- *Kill assumption:* operators rely on simulation and their own test tracks, and no city, insurer or customer asks for third-party physical testing.

**4. Click Proof** (Gem FUT 18 KnuckleTax; FUT 31 PalmScribe, INV 7 HourlyHammer)
- *Buyer:* [B] contract manufacturers and wire-harness shops.
- *Pitch:* a contact mic on the jig hears each snap-fit or connector seat and logs pass or fail per part, so the factory can prove every joint clicked home.
- *First crude version:* a piezo contact mic on a fixture and a laptop classifier trained on a few hundred good and half-seated connections, with a log per serial number.
- *Cheapest first test:* buy three connector types, record seated against half-seated in a quiet room and a noisy one, and show the data to three harness shops.
- *Kill assumption:* line noise masks the click, or pull tests and vision already catch half-seated parts.

**5. Slip Skin** (Gem FUT 4 SkinPatch, FUT 11 CallusOS)
- *Buyer:* [B] contract packagers and lab-automation users running pick-and-place grippers.
- *Pitch:* peel-and-stick strips on existing gripper jaws sense when a part starts to slip or crush, so the line regrips or slows before a drop.
- *First crude version:* piezo or force-sensitive strips on a bench gripper, a fast ADC and a simple slip classifier.
- *Cheapest first test:* compare drops with and without strips on three awkward items on a cobot. Ask five integrators how often mis-grips stop lines.
- *Kill assumption:* the strips do not survive wear and washdown, or mis-grips are rare or cheap.

**6. Move-Out Touch-Up** (Gem BIZ 17 LeaseLoom, BIZ 33 SubletSpec; also GPT BIZ 1 Deposit Dojo and Cl BIZ 3)
- *Buyer:* [B] multifamily and student-housing landlords and property managers.
- *Pitch:* leaving tenants get a matched paint pen and patch kit. A phone check scores each touch-up, and a pass lowers the deposit deduction.
- *First crude version:* an app that guides a photo of each wall mark against a colour card, a refill kit, a before-and-after score, and a human reviewer.
- *Cheapest first test:* with one property manager, give kits to 20 leaving tenants and compare turnover touch-up hours against 20 who did not get one.
- *Kill assumption:* landlords repaint every unit at turnover anyway, so tenant touch-ups save nothing.

**7. Repair Corps** (Gem BIZ 39 SeamCoach; also GPT BIZ 22 Stitch Relay and Cl BIZ 47)
- *Buyer:* [B] apparel and outdoor brands with repair promises.
- *Pitch:* the brand sends repair requests to vetted local sewers. A camera and projector over their machine show the stitch line and check the finished repair before the brand pays.
- *First crude version:* a webcam and small projector over a home sewing machine, a repair checklist in the brand's style, and before-and-after photos reviewed by a person.
- *Cheapest first test:* five calls with brand repair or warranty managers on cost per repair and backlog, then ten trial repairs with three home sewers.
- *Kill assumption:* brands prefer central repair partners or replacement, or guided novices miss the quality bar.

**8. Grain Ear** (Gem UNS 18 SiloSigh, FUT 10 GrainJudge)
- *Buyer:* [B] grain elevators, co-ops and large farms. Insurers later.
- *Pitch:* contact sensors on the bin wall listen for grain bridging or crusting, so nobody has to go into the bin to find it.
- *First crude version:* accelerometers and contact mics on one bin wall during unloading, compared with the operator's notes.
- *Cheapest first test:* five calls with elevator managers on how they find bridging today, then one season of recordings on a cooperating bin.
- *Kill assumption:* bridging has no distinct sound through the wall, or temperature and moisture cables (memory) already warn well enough.

### 10. GPT picks (7)

The load-bearing assumptions are in [G39–G45].

**1. Rental Reset** (GPT FUT 24, FUT 23 Object Passport; BIZ 2 Wedding Reset, ACT 4 Chair Slipper and COL 35 Costume Covenant as other beachheads)
- *Buyer:* [B] tool-hire, camera and AV, and event-rental shops.
- *Pitch:* at return, a counter station compares the kit with its checkout photo and weight, lists missing or damaged pieces, and attaches that evidence to the deposit decision.
- *First crude version:* an overhead phone over a marked mat, a scale, a reference photo per kit, and a person who confirms. The output is a return receipt.
- *Cheapest first test:* spend a day at each of two rental counters timing check-ins and counting returns with missing or damaged parts, and ask what was written off last year.
- *Kill assumption:* missing parts are rare or cheap, or staff already check a kit in within a minute or two.
- *Fit with what we have:* it pairs with T7. T7 records what happened during the rental; Rental Reset checks the state at return.

**2. Door Diplomat** (GPT FUT 2; INV 11 Door Autograph)
- *Buyer:* [B] maintenance teams in multifamily buildings, hotels and schools; door-hardware contractors.
- *Pitch:* the tech films a door closing. The app, helped by a small force gauge, says why the door fails to latch, seal or close in time and which adjustment fixes it (closer speed, hinge or strike).
- *First crude version:* guided capture (closing time, latch sound, gap photos), a clip-on force gauge, and a locksmith reviewing the first 50 cases.
- *Cheapest first test:* log one month of door work orders at two properties (count, repeat visits, time per fix), and have a door contractor grade ten diagnoses.
- *Kill assumption:* an experienced tech fixes most doors quickly, so diagnosis is not where the cost is, or fire-door inspection firms (memory) already own the job.

**3. Assembly Autopsy** (GPT FUT 13; INV 27 Box of Bad Instructions)
- *Buyer:* [B] brands selling flat-pack furniture, fitness equipment, grills and kits.
- *Pitch:* an overhead camera watches recruited testers assemble a product and marks where they stall, backtrack or build it wrong, so the brand fixes the instructions or parts before launch. Later, a customer's photo of a half-built item names the wrong step.
- *First crude version:* an overhead phone rig, ten testers, a vision model that timestamps stalls and wrong orientations, and an annotated video report.
- *Cheapest first test:* have five testers each assemble two flat-pack products, then show the report to the product or support teams of three brands.
- *Kill assumption:* brands don't trace assembly confusion to returns, support calls or missing-part claims, so no budget line pays for the report.

**4. Will It Turn** (GPT FUT 5 Fit-Check Theater; INV 31 Rental Regret)
- *Buyer:* [B] retailers of large furniture, and movers.
- *Pitch:* before ordering, the buyer walks the delivery route with a phone. The app checks the item can pivot through every door, stair and corner, and flags a likely failed delivery.
- *First crude version:* guided phone video with LiDAR where the phone has it, a few manual measurements, a simple 3D clearance check, and a human checker.
- *Cheapest first test:* ask three furniture stores and two movers how many deliveries fail on fit each month and what each costs, then check ten real routes by hand.
- *Kill assumption:* failed-fit deliveries are rare or cheap, or retailers' measuring guides and AR viewers already prevent them.

**5. Tap Passport** (GPT INV 6; SEN 43 Ceramic Knock Translator)
- *Buyer:* [B] rental and resale shops for carbon bikes, skis and snowboards, and string instruments.
- *Pitch:* a sticker marks a repeatable tap point on each item. At checkout and at return, a phone records the tap sound, and any change from the baseline flags a possible hidden crack or loose joint.
- *First crude version:* a printed sticker, a small tap hammer, the phone mic, a baseline per item and a difference score. A person inspects anything flagged.
- *Cheapest first test:* collect ten damaged and ten sound carbon frames or guitars from repair shops and see whether phone taps separate them.
- *Kill assumption:* phone recordings of taps don't separate damaged items from sound ones reliably across rooms and tappers.

**6. Last Things Table** (GPT UNS 5; FUT 49 Memory Excavator)
- *Buyer:* [B] estate organisers and senior move managers; [C] families.
- *Pitch:* a camera mat photographs each keepsake, records the stories told about it and prints claim tags. A family sorting a house ends up with an inventory and a fair claims list.
- *First crude version:* an overhead phone, a voice recorder, a label printer and a shared list, run by the organiser.
- *Cheapest first test:* offer it free to three estate organisers on their next jobs, and record the time it adds and whether families ask for the output.
- *Kill assumption:* families and organisers don't value the record enough to accept a slower sort on a job billed by time.
- *Fit with what we have:* it is the inventory piece of T4.

**7. Draft Confessional** (GPT INV 8; Gemini's QuietSabotage and DustSaboteur are nearby)
- *Buyer:* [B] HVAC balancing and commissioning contractors, and facility teams handling hot and cold complaints.
- *Pitch:* light ribbons hung around a room move with the air. Phone video turns that motion into a map of where air flows and where it stalls.
- *First crude version:* a ribbon kit on stands, phone video, an optical-flow model and an annotated floor plan.
- *Cheapest first test:* map five rooms that have known complaints alongside an anemometer, and show the maps to three HVAC contractors.
- *Kill assumption:* contractors already find the problem in minutes with smoke pencils and anemometers, so a picture of the airflow adds little.
- *Scope flag:* its first buyers are commissioning contractors, which is near the line D-003 draws around building commissioning and automation. See Open questions.

### 11. Combined watchlist (25, grouped by family, not ranked)

Support columns: ✓ means the model reached the job; ~ means partial or method only; blank means none.

| Family | Entry | Claude | Gemini | GPT | Why it stays (opinion) |
|---|---|---|---|---|---|
| A. AI-checked or stand-in hands | T1 Robot AAA | ✓ | ~ | | No outside job support. Kept because Robot Red Team shares its buyer |
| | T2 Proxy Hands | ✓ | ~ | ~ | All three models reach "a remote expert guides local hands" |
| | T3 One Master, Twenty Hands | ✓ | ✓ | ✓ | Strongest convergence that the prompt did not plant |
| | Move-Out Touch-Up | ✓ | ✓ | ✓ | Concrete T3 instance with a clear payer (landlord) |
| | Repair Corps | ✓ | ✓ | ✓ | T3 instance where the brand is the payer |
| B. After a death | T4 Executor's Kit + Last Things Table | ✓ | ~ | ✓ (inventory) | Outside support covers only the inventory part |
| | T5 Grave Keeper | ✓ | ✓ | ✓ | Three models, though the prompt seeded it |
| C. Custody and condition | T6 House Save-State | ✓ | ~ | ~ | Two outside partials |
| | T7 Rental Black Box | ✓ | ✓ | ✓ | Three models, unseeded; idea-1 module |
| | Rental Reset | ~ | ~ | ✓ | The at-return half of T7 |
| | Tap Passport | ~ | ~ | ✓ | Joins two three-model convergences (X1 and X7) |
| | T8 Draw Witness | ✓ | ~ | ~ | Partial support. The lender as payer is still untested |
| | T9 Continuity Cam | ✓ | ✓ | ✓ | Three models, seeded |
| D. Remote diagnosis and rented senses | T11 Diagnosis by Mail | ✓ | ✓ | ✓ | Three models, seeded |
| | Door Diplomat | | | ✓ | New fixture, nothing in the pool, simple demo |
| | Will It Turn | ~ | | ✓ | New buyer (furniture retail); Claude's COL 9 stair-scanning cot is nearby |
| | Draft Confessional | | ~ | ✓ | GPT and Gemini both reached airflow diagnosis from different directions. Scope flag under D-003 |
| E. Machines that act | T12 Dent Whisperer | ✓ | | ~ | Kept for its insurer link; no outside job support |
| | T14 Thrift Station | ✓ | ✓ | ~ | Two models plus a partial |
| F. Reading residue | Grease Gauge | ~ | ✓ | | Fire-peril link to idea 1; residue-reading method from Claude |
| G. Proving that checks and machines still work | Canary Defects | ~ | ✓ | ~ | "Deliberately wrong" in all three, here aimed at QA |
| | Robot Red Team | ~ | ✓ | ~ | Same buyer as T1 |
| | Click Proof | | ✓ | | Gemini-only industrial gap |
| | Slip Skin | | ✓ | | Watch against 6thSense and Proception [G24] |
| H. Product design research | Assembly Autopsy | ~ | | ✓ | Sharpest of GPT's misbehaving-rig cluster; Claude BIZ 49 is near |

**Notable cuts (opinion):**
- T10 Second Ear: no job-level outside support, and car-noise apps exist.
- T13 Piano Pin Turner: no support.
- T15 Bin-as-Ledger: no outside support.
- Grain Ear: needs a working bin in season, and cables may already suffice. It stays a Gemini pick but is off the watchlist.
- Return Court: crowded with returns tools.
- Route Gossip / Vend Judge: vending telemetry exists.
- Three-model convergences cut because earlier reports capped or covered them:
  - the counter verdict (X6, small cap);
  - inside walls (X8, rank #21, detection liability);
  - haptic skill coaching (X10, Arc Ear small cap);
  - fermentation (X9, Peak Clock small cap);
  - hives (X12, Hive Ear);
  - organs (X13, tiny market).
- Prompt-seeded sensory substitution (X11, X16): consumer payers.

### 12. Candidates for POTENTIAL-IDEAS.md (not added)

The repo owner decides. Opinion:

- **New candidate: AI-checked amateur hands paid by a third party.** This combines T3, Move-Out Touch-Up (Gemini, with GPT's Deposit Dojo) and Repair Corps (Gemini, with GPT's Stitch Relay). It is the only three-model convergence where the payer and job pairs were not planted by the prompt. The payers are concrete: landlords and brands.
- **Module candidates for idea 1 (loss evidence for insurers):** T7 Rental Black Box with Rental Reset as the custody-at-return pair (X1, three models, unseeded), and Grease Gauge (fire peril). GF19's drip preventers are a weaker option for water loss.
- **Same-buyer pairing to consider:** T1 Robot AAA and Robot Red Team both sell services to robot-fleet operators.
- **Weaker:** the Executor's Kit gained outside support only for its inventory piece (Last Things Table), not for the empty-house or post pieces.

## Evidence

All of these are ideation sources or unverified assumptions. Nothing here is market evidence.

| Claim | Source | Source / checked date | Evidence type / limitations |
|---|---|---|---|
| G01 — Claude inversions lens ideas (INV 1–61) | [inversions.md](../sources/2026-12-18-no-evidence-idea-round-notes/inversions.md) | 2026-12-18 / 2026-12-18 | Idea source; model text, not evidence |
| G02 — Claude 2036 lens ideas (FUT 1–53) | [2036-pulled-back.md](../sources/2026-12-18-no-evidence-idea-round-notes/2036-pulled-back.md) | 2026-12-18 / 2026-12-18 | Idea source; model text |
| G03 — Claude unserved lens ideas (UNS 1–69) | [unserved-people-and-places.md](../sources/2026-12-18-no-evidence-idea-round-notes/unserved-people-and-places.md) | 2026-12-18 / 2026-12-18 | Idea source; model text |
| G04 — Claude forced-collisions ideas (COL 1–56) | [forced-collisions.md](../sources/2026-12-18-no-evidence-idea-round-notes/forced-collisions.md) | 2026-12-18 / 2026-12-18 | Idea source; model text |
| G05 — Claude machines-that-act ideas (ACT 1–80) | [machines-that-act.md](../sources/2026-12-18-no-evidence-idea-round-notes/machines-that-act.md) | 2026-12-18 / 2026-12-18 | Idea source; model text |
| G06 — Claude business-model ideas (BIZ 1–64) | [business-models-and-human-actuators.md](../sources/2026-12-18-no-evidence-idea-round-notes/business-models-and-human-actuators.md) | 2026-12-18 / 2026-12-18 | Idea source; model text |
| G07 — Claude senses ideas (SEN 1–64) | [new-senses-and-skills.md](../sources/2026-12-18-no-evidence-idea-round-notes/new-senses-and-skills.md) | 2026-12-18 / 2026-12-18 | Idea source; model text. Claude's seven generators share one model |
| G08 — Gemini inversions (41 ideas) | [gemini-inversions.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-inversions.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; Auto model selector, so the exact model is unknown |
| G09 — Gemini 2036 (42 ideas) | [gemini-2036-pulled-back.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-2036-pulled-back.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; its top 5 references an inversions-chat idea (see G27) |
| G10 — Gemini unserved (42 ideas) | [gemini-unserved-people-and-places.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-unserved-people-and-places.md) | 2026-12-18 / 2026-12-18 | Idea source; model text |
| G11 — Gemini forced collisions (50 ideas) | [gemini-forced-collisions.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-forced-collisions.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; draws paired by index |
| G12 — Gemini machines that act (42 ideas) | [gemini-machines-that-act.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-machines-that-act.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; most ideas state no perception |
| G13 — Gemini business models (42 ideas) | [gemini-business-models-and-human-actuators.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-business-models-and-human-actuators.md) | 2026-12-18 / 2026-12-18 | Idea source; model text |
| G14 — Gemini senses (42 ideas) | [gemini-new-senses-and-skills.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-new-senses-and-skills.md) | 2026-12-18 / 2026-12-18 | Idea source; model text |
| G15 — GPT inversions (50 ideas) | [gpt-inversions.md](../sources/2026-12-18-no-evidence-idea-round-notes/gpt-inversions.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; model as reported by the Codex CLI; independent call |
| G16 — GPT 2036 (50 ideas) | [gpt-2036-pulled-back.md](../sources/2026-12-18-no-evidence-idea-round-notes/gpt-2036-pulled-back.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; independent call |
| G17 — GPT unserved (60 ideas) | [gpt-unserved-people-and-places.md](../sources/2026-12-18-no-evidence-idea-round-notes/gpt-unserved-people-and-places.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; independent call |
| G18 — GPT forced collisions (54 ideas) | [gpt-forced-collisions.md](../sources/2026-12-18-no-evidence-idea-round-notes/gpt-forced-collisions.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; independent call |
| G19 — GPT machines that act (55 ideas) | [gpt-machines-that-act.md](../sources/2026-12-18-no-evidence-idea-round-notes/gpt-machines-that-act.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; independent call |
| G20 — GPT business models (50 ideas) | [gpt-business-models-and-human-actuators.md](../sources/2026-12-18-no-evidence-idea-round-notes/gpt-business-models-and-human-actuators.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; independent call |
| G21 — GPT senses (52 ideas) | [gpt-new-senses-and-skills.md](../sources/2026-12-18-no-evidence-idea-round-notes/gpt-new-senses-and-skills.md) | 2026-12-18 / 2026-12-18 | Idea source; model text; independent call |
| G22 — Claude round summary: T1–T15, K1–K19, mechanisms and wild cards; its N30 notes that car-noise apps exist | [2026-12-18-no-evidence-idea-round.md](2026-12-18-no-evidence-idea-round.md) | 2026-12-18 / 2026-12-18 | Internal report; opinion on model text |
| G23 — Earlier ranks cited (Damp Log #1, Equipment Ears #2, Dock Witness #5, Wall X-ray / Dig Clear #21, Knock #23, Old Guy #29, Arc Ear #31, Peak Clock and Legit Loupe #34=, Tank Truth #38) | [2026-12-17-viability-and-cap-ranking.md](2026-12-17-viability-and-cap-ranking.md) | 2026-12-17 / 2026-12-18 | Internal report; scores are opinion on evidence cited there |
| G24 — YC companies used for overlap: Aktoria (Y14), Revise (Y27), Proception (Y28), Dream (Y50), 6thSense (Y64), Bayworks (Y72) | [2026-12-17-yc-physical-ai-scan.md](2026-12-17-yc-physical-ai-scan.md) | 2026-12-17 / 2026-12-18 | Secondary; sources and dates are in that report; not rechecked here |
| G25 — Gadget-sprint ideas cited (Dock Watch, Hive Ear, Knock, Peak Clock, Wall X-ray, Old Guy, Legit Loupe) | [2026-12-16-gadget-idea-sprint.md](2026-12-16-gadget-idea-sprint.md) | 2026-12-16 / 2026-12-18 | Internal ideation |
| G26 — Idea 1: loss evidence layer for commercial insurers | [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md) | 2026-12-17 / 2026-12-18 | Internal; buyer not yet validated |
| G27 — The Gemini chats are probably not independent: the 2036 top 5 names "RentALidar / SlabRadar-style hourly sensing kits" from the inversions chat, and "eavesdropping on wax" appears as the spark in both UNS 5 and SEN 28 | [gemini-2036-pulled-back.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-2036-pulled-back.md), [gemini-unserved-people-and-places.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-unserved-people-and-places.md), [gemini-new-senses-and-skills.md](../sources/2026-12-18-no-evidence-idea-round-notes/gemini-new-senses-and-skills.md) | 2026-12-18 / 2026-12-18 | Observation of model text; the cause (chat memory or shared priors) is unknown |
| G28 — Gemini statements that read as factual but are unverified and were not used: pawnshops face smash-and-grab on glass cases; gondola door seals ice up; gold-content disputes and "regulated assay licensing"; tarmac turn penalties; raw bars pay haulers for shell; hood "surprise inspections"; crews roll trucks to stand cones up; liability buyers pilot faster; rent-stabilised partitions and "tax evasion"; SlabRadar "beats waiting on scheduled utility locates" | Gemini notes [G08–G14] | 2026-12-18 / 2026-12-18 | Model statements; unverified |
| G29 — GPT tags every payer "(guess)"; no statistics or company claims found; it hedges where safety is involved (Colour Confessor works "without certifying electrical safety") | GPT notes [G15–G21] | 2026-12-18 / 2026-12-18 | Observation of model text |
| G30 — The shared lens prompts carry example lists (settings, groups, technologies, verbs, business models) that seed several convergences | The prompt at the top of each Gemini and GPT notes file | 2026-12-18 / 2026-12-18 | Observation; Claude's lens prompts are described in G22 |
| G31 — Grease Gauge: hood grease load varies enough between sites that a measured interval would differ from the scheduled one, and someone would act on it | — | — / 2026-12-18 | Unverified assumption |
| G32 — Canary Defects: QA teams and their auditors need recurring proof that vision and weighing checks still work, and today's manual tests are a cost | — | — / 2026-12-18 | Unverified assumption |
| G33 — Robot Red Team: cities, insurers or customers will ask fleet operators for physical test evidence | — | — / 2026-12-18 | Unverified assumption |
| G34 — Click Proof: half-seated connectors and snap-fits escape existing checks often enough to cost rework or field failures | — | — / 2026-12-18 | Unverified assumption |
| G35 — Slip Skin: mis-grips cause enough stoppages or damage on packaging and lab lines to pay for retrofit sensing | — | — / 2026-12-18 | Unverified assumption |
| G36 — Move-Out Touch-Up: some landlords touch up rather than fully repaint at turnover, and tenants respond to deposit incentives | — | — / 2026-12-18 | Unverified assumption |
| G37 — Repair Corps: brands with repair promises face backlogs or costs that distributed, checked repairs would cut | — | — / 2026-12-18 | Unverified assumption |
| G38 — Grain Ear: bridging and crusting give a sound signature that can be picked up through the bin wall | — | — / 2026-12-18 | Unverified assumption |
| G39 — Rental Reset: rental shops lose meaningful money or time to incomplete or damaged returns | — | — / 2026-12-18 | Unverified assumption |
| G40 — Door Diplomat: door faults cause repeat work orders, and diagnosis takes real time | — | — / 2026-12-18 | Unverified assumption |
| G41 — Assembly Autopsy: brands can trace returns, support calls or part claims to assembly confusion | — | — / 2026-12-18 | Unverified assumption |
| G42 — Will It Turn: failed-fit deliveries are frequent and costly enough for retailers or movers to pay for prevention | — | — / 2026-12-18 | Unverified assumption |
| G43 — Tap Passport: phone-recorded tap sounds change measurably with hidden damage in composites or wood | — | — / 2026-12-18 | Unverified assumption |
| G44 — Last Things Table: estate organisers or families will accept a slower sort in exchange for a record | — | — / 2026-12-18 | Unverified assumption |
| G45 — Draft Confessional: a visual airflow map saves HVAC contractors time over smoke pencils and anemometers | — | — / 2026-12-18 | Unverified assumption |
| G46 — D-003 brings sensing gadgets into Physical AI, but keeps connectivity, hubs, commissioning and home or building automation in the parked IoT + smart homes space | [DECISIONS.md](../../../DECISIONS.md) | 2026-12-16 / 2026-12-18 | Internal decision; binding |
| G47 — Recalled from memory, not checked: <br>• shock, tilt and temperature indicator labels and shock loggers exist <br>• GPR concrete-scanning services exist <br>• electronic gold testers and XRF are used at counters <br>• phone colour-ID apps exist <br>• vibrating or flashing baby-cry alerts exist <br>• hive monitors exist <br>• grain bins use temperature and moisture cables <br>• grain bin entry is hazardous <br>• digital torque tools log readings <br>• connector-seating check systems may exist <br>• gripper makers may offer tactile sensing <br>• NFPA 96 sets US hood-cleaning frequencies <br>• GPS spoofing is illegal in many places <br>• condensate float switches exist <br>• challenge tests for vision systems, metal detectors and checkweighers are common <br>• duct leakage tests exist <br>• air-quality monitors exist <br>• sewer flow sensors exist <br>• remote-assist tools exist <br>• brand repair programmes exist <br>• golf swing sensors exist <br>• AR room viewers for furniture exist <br>• coin-tap checks on composites are shop practice <br>• estate organisers and senior move managers are established trades <br>• smoke pencils and anemometers are standard HVAC tools <br>• transit shake tables and usability labs exist <br>• vending telemetry, shelf-image recognition, cart-retrieval services, ground-handling dispatch software and fire-door inspection firms exist | Memory | — / 2026-12-18 | Recalled; unverified; check before relying on any of it |

## Implications

All opinion:

- The two convergences the prompt did not plant (X1 custody records, X2 AI-checked paid hands) point back to work already in the repo: idea 1, T7, Dock Witness and T3. Three independent model families landing there is weak evidence that the jobs are easy to imagine. It is not evidence that buyers will pay.
- Gemini's line-proof family (Canary Defects, Click Proof, Slip Skin) is the clearest gap in the pool so far. It is industrial, B2B and demoable, and nothing in earlier reports covers it. It also sits furthest from the buyers the repo has studied.
- GPT's picks are cheap to test with calls and counter visits, because the buyers are reachable local businesses: rental shops, property maintenance teams and furniture stores. Their payers are all guesses.
- Using outside models changed the pool. Single-model ideation would have missed most of the Gemini and GPT picks above. A further round would add more value by asking each model to attack the watchlist's kill assumptions than by generating more ideas.

## Open questions

- Which of the 25 watchlist entries should move to a sourced market scan first? In my opinion, Move-Out Touch-Up, Rental Reset and Canary Defects each have a test of five calls or one site visit.
- Would a second Gemini run, in fresh chats with chat memory off, reproduce the Gemini-only clusters, or were they shaped by cross-chat context?
- Does a prompt without example lists still produce X3–X5 and X8–X12? That would separate real convergence from prompt anchoring.
- Should Robot Red Team and T1 Robot AAA be assessed together as one fleet-services domain under [FRAMEWORK.md](../../../FRAMEWORK.md)?
- Is Draft Confessional in scope? Under D-003 in [DECISIONS.md](../../../DECISIONS.md), commissioning and home or building automation stay with the parked IoT + smart homes space. Draft Confessional is a sensing tool, but its first buyers are HVAC commissioning contractors, so it sits at that line. Gemini's Duct Pulse sits on the parked side: it is a damper actuator in the building's controls. The owner should decide whether Draft Confessional stays on the watchlist. No other pick appears to touch D-001 to D-003.
