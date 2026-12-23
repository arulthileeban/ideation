# Potential ideas

Running list of ideas we think have real potential, across all spaces. Add an idea when the team agrees it is worth more work. Newest ideas go at the bottom, and numbers are never reused.

Being on this list is not a portfolio status. Shortlisting, parking and rejecting still go through [DECISIONS.md](DECISIONS.md). When an idea has a concrete buyer and workflow, create its record from the [idea scorecard](templates/idea-scorecard.md) and link it in the index below.

| # | Idea | Space | Added | Idea record |
|---|---|---|---|---|
| 1 | [Loss evidence layer for commercial insurers](#1-loss-evidence-layer-for-commercial-insurers) | [Physical AI](spaces/physical-ai/) | 2026-12-17 | Not yet |
| 2 | [Counter verdict for any product](#2-counter-verdict-for-any-product) | [Physical AI](spaces/physical-ai/) | 2026-12-18 | Not yet |
| 3 | [Position trust layer for drones and robots](#3-position-trust-layer-for-drones-and-robots) | [Physical AI](spaces/physical-ai/) | 2026-12-19 | Not yet |

## 1. Loss evidence layer for commercial insurers

- **Added:** 2026-12-17
- **Space:** [Physical AI](spaces/physical-ai/)
- **Pitch:** One system that turns cheap sensors and the cameras a commercial site already has into the loss record insurers and claims firms need. Each module covers one peril:
  - water: leak timelines, evidence for recovering costs from the party at fault, a responded-in-time record and drying logs;
  - spill-notice logs for slip-and-fall claims;
  - battery-charging guards for fire;
  - walk-in cooler failure warnings for spoilage;
  - dock condition records for freight claims.
- **Buyer (hypothesis):** [B] commercial property and casualty insurers, managing general agents and claims firms, who pay for the system. Insured sites (restorers, grocers, restaurants, shippers, apartment buildings, condos, construction sites) are where it is installed. **First buyers to test (2026-12-22):** multi-site operators with their own claims lead and a large deductible or self-insurance, such as apartment owners, regional grocers, restaurants and hotels. They hold the data and lose the money first; insurers come later (opinion).
- **Status:** desk-vetted and queued for outreach as [vetted idea 1](VETTED-IDEAS.md#1-incident-evidence-record) (2026-12-22).
- **Current direction (hypothesis, from the [2026-12-22 deep dive](spaces/physical-ai/reports/2026-12-22-loss-evidence-deep-dive.md)):**
  - **Product:** when an incident happens, save the video, sensor data, inspection logs, work orders and photos before they are overwritten, and join them into one timeline. State facts, gaps and uncertainty; leave fault, cause and coverage to a human expert.
  - **First claim type: open.** Slip-and-fall scored slightly above water, but the order is fragile and its field is crowded. Buyer calls decide.
  - **Water is narrower than first thought.** Only about 2% of apartment and 5% of builders'-risk water claims would have adequate sensor data (low-confidence estimates). The feasible niche is burst supply lines and construction sites where flow is logged.
  - **Water size:** the earlier US$0.5–1.25B a year ([water-loss expansion](spaces/physical-ai/reports/2026-12-20-water-loss-expansion.md), L30) did not limit for sensor coverage, so do not use it as the reachable market.
  - **Scope:** automatic shutoff, hubs and commissioning stay out under D-002.
- **Why it has potential:**
  - Five of our top 20 produce evidence of a loss for the same kind of payer: Damp Log (#1), Equipment Ears (#2), Slip Log (#3), Dock Witness (#5) and Charge Guard (#19) ([viability and cap ranking](spaces/physical-ai/reports/2026-12-17-viability-and-cap-ranking.md)). As separate gadgets each was estimated at $100M–1B a year (estimate). One buyer paying for several modules could reach a bigger market (opinion, not sized).
  - YC companies Synara and Verdun already sell AI-plus-human monitoring of existing cameras with loss guarantees of $20–25K. That shows the guarantee model sells ([YC scan](spaces/physical-ai/reports/2026-12-17-yc-physical-ai-scan.md), Y70, Y71).
  - In the six YC batches covered, no company sells sensor-based loss evidence to insurers. Ageospatial sells building data for underwriting and Hesper sells claims-investigation software (YC scan, Y82).
  - Detection is becoming a platform feature (OpenVector, OnDeck, Conntour; YC scan, Y20, Y38, Y51), so the value is in the record and the payer, not the model (opinion).
- **Main risks:**
  - Insurer sales cycles are slow, and insurers have treated devices as perks rather than paying for them (ranking report).
  - Each peril already has single-product vendors, for example SeeChange, icetana and Dragonfruit for spills (ranking report, V14).
  - Evidence cuts both ways: a spill log can prove the store knew about the hazard, and a 30-day trickle in a flow log proves gradual seepage against the insured. The carrier still decides coverage, so a third-party verdict is advisory evidence only (water report L13).
  - A first peril is needed to get in; the bundle cannot be the opening offer. Which one is open (2026-12-22).
  - Crawford's Escape of Water has run the water loop for carriers since 2019, with people validating alerts. It is the nearest rival and possibly a channel. LeakBot's Claims Mitigation Report covers the mains side (water report L35, L36).
  - Restorer tools are closed to sensor-based drying logs: Encircle markets against them and Verisk's ecosystem lists no leak sensors. Damp Log needs a carrier that accepts remote drying logs before it can sell (water report L37, L39).
  - Verkada already produces a slip-and-fall incident PDF, and Truepic sells authenticated photos and video inside Verisk ClaimSearch. The product may be a feature, not a company (deep dive D09, D12).
  - Automated verdicts are legally weak, and utility bills plus one engineer can be a cheap substitute (deep dive D02, D03).
- **Unknowns:**
  - Whether anyone will pay per record; no buyer was found.
  - Whether the insurer or the insured site pays.
  - Whether evidence changes claim outcomes or premiums enough to fund the product.
  - Whether carriers will accept a third-party onset record as evidence, or use it only as input for their own adjusters.
  - Whether operators will share sensor logs that can also prove gradual seepage against them.
  - What share of water denials and disputes comes from gradual-seepage exclusions (no figure found).
  - Reachable market size, for water or any other peril.
- **Next test (proposed):**
  - Twelve calls: four apartment owner-operators, four regional grocers, restaurants or hotels, two claims administrators or MGAs, one recovery law firm and one forensic engineering firm. Ask which claims they lose for lack of evidence before naming any peril. The questions and go/stop rules are in the [deep dive](spaces/physical-ai/reports/2026-12-22-loss-evidence-deep-dive.md#call-plan).
  - If someone agrees, rebuild timelines by hand for 5–10 closed files before writing software.
  - A sized deep dive on the payers, what they already buy, and non-YC competitors (done for water 2026-12-20: [water-loss expansion report](spaces/physical-ai/reports/2026-12-20-water-loss-expansion.md); other perils still open).

## 2. Counter verdict for any product

- **Added:** 2026-12-18
- **Space:** [Physical AI](spaces/physical-ai/)
- **Pitch:** A counter station (camera, scale, maybe a microphone for tap tests) and models that give a fast, recorded verdict on any item changing hands: is it what it claims to be, what condition is it in, what has happened to it, and what is it worth. The same job appears at many counters:
  - pawn and consignment shops;
  - retail returns desks;
  - trade-ins;
  - rental check-in;
  - warranty and insurance claims;
  - marketplace authentication;
  - refurbishers grading e-waste.
- **Buyer (hypothesis):** [B] whoever loses money on a wrong call at the counter. Pawn and consignment shops are the first wedge to test, because they see many categories and set a payout on every verdict (opinion).
- **Why it has potential:**
  - All three models (Claude, Gemini, GPT) reached this job independently in the cross-model round, though the prompt partly named pawnshops (X6 in the [cross-model idea round](spaces/physical-ai/reports/2026-12-18-cross-model-idea-round.md)).
  - Earlier narrow versions scored small because each covered one niche: Legit Loupe for resellers and Old Guy at the Counter for hardware stores ([viability and cap ranking](spaces/physical-ai/reports/2026-12-17-viability-and-cap-ranking.md)). The general job spans many counters (opinion, not sized).
  - It pairs with the strongest cross-model signal, the custody record (X1): the record is the "before" snapshot and the verdict is the "after". Together they make a condition record that follows an item from sale to return, resale, pawn and insurance claim, which also links to idea 1.
- **Main risks:**
  - "Any product" needs category-specific ground truth, so starting with every category at once is likely to fail.
  - Category specialists already exist, for example in luxury authentication, phone trade-in kiosks, car-damage claims and returns processing (from memory, unverified).
  - Liability for wrong verdicts, and stolen goods at pawn counters.
- **Unknowns:**
  - Which counter loses the most money to wrong calls.
  - Whether shops pay per verdict, by subscription, or only with a guarantee.
  - Volumes and market size (not estimated).
- **Next test (proposed):**
  - Desk research on who pays at each counter, the existing specialists, and pawn, returns and trade-in volumes (done 2026-12-18: [counter verdict market scan](spaces/physical-ai/reports/2026-12-18-counter-verdict-market-scan.md)).
  - Five calls with pawn and consignment shop owners about their last costly wrong call.

## 3. Position trust layer for drones and robots

- **Added:** 2026-12-19
- **Status:** its position-checking part is desk-vetted and listed as [vetted idea 4](VETTED-IDEAS.md#4-drone-position-checker) (2026-12-22). The [deep dive](spaces/physical-ai/reports/2026-12-22-camera-positioning-deep-dive.md#7-corrections-to-earlier-notes) corrects two claims below, on vendor security and the 252 m error.
- **Space:** [Physical AI](spaces/physical-ai/)
- **Pitch:** One vendor-neutral software layer between a vehicle's position sources and its autopilot. It answers two questions: can this position be trusted right now, and can we prove later what happened? It folds five jobs that nobody was found selling into one product:
  - cross-check GPS, camera and inertial outputs from different vendors and say which to trust;
  - sign map packs and authenticate the position feed into the autopilot;
  - detect fake or projected camera views aimed at visual navigation;
  - test and benchmark navigation stacks against jamming, spoofing and visual attacks;
  - keep tamper-evident records of jamming and spoofing that insurers and regulators can rely on.
- **Buyer (hypothesis):** [B] drone and robot makers and autopilot integrators, who build it in, and commercial fleet operators (inspection, delivery, mapping, beyond-line-of-sight), who need it for approvals and incident reviews. Insurers are a later payer for the records. The first buyer is not chosen (opinion).
- **Why it has potential:**
  - Navigation itself is crowded: startups, Palantir, Vantor, Auterion, drone makers' in-house teams, avionics makers and a US$399 module already sell it ([startup notes](spaces/physical-ai/sources/2026-12-19-gnss-denied-navigation-notes/us-israel-apac-startups.md), [incumbent notes](spaces/physical-ai/sources/2026-12-19-gnss-denied-navigation-notes/incumbents-and-in-house.md)). The gap sits above the navigation boxes, not in them.
  - Across five research strands on 2026-12-19, no company was found selling a vendor-neutral integrity layer across position sources for drones. Incumbents sell their own bundled stacks, and each box reports its own health ([alternative positioning notes](spaces/physical-ai/sources/2026-12-19-gnss-denied-navigation-notes/alternative-pnt-modalities.md), incumbent notes).
  - The autopilot input is open. PX4's own docs say its control interfaces are unauthenticated, unsigned and unencrypted by default ([PX4 secure boot docs](https://docs.px4.io/main/en/advanced_config/bootloader_secure_boot.html), read 2026-12-19). No documented way was found to authenticate or cross-check external position sources (incumbent notes).
  - Visual navigation can be fooled: projected video caused position errors up to 252 m in a drone simulation ([USENIX VehicleSec, Aug 2025](https://www.usenix.org/node/309171)). No vendor publicly addresses tampered maps or attacks on map matchers (incumbent notes).
  - Nobody certifies or independently tests GPS-free navigation. Commercial test simulators model GPS signals and at most inertial sensors, not camera imagery ([test and standards notes](spaces/physical-ai/sources/2026-12-19-gnss-denied-navigation-notes/test-standards-and-programmes.md)).
  - Insurers say spoofing claims are untested and causation is hard to prove ([Insurance Business, 2026-03-31](https://www.insurancebusinessmag.com/asia/news/breaking-news/the-iran-wars-hidden-insurance-crisis-570336.aspx); [Allianz Safety & Shipping Review 2026](https://safety4sea.com/wp-content/uploads/2026/07/Allianz-safety-shipping-review-2026_06.pdf)). No signed, vehicle-generated evidence product was found ([interference notes](spaces/physical-ai/sources/2026-12-19-gnss-denied-navigation-notes/interference-detection-and-monitoring.md)). This is the same evidence-for-the-payer model as idea 1.
  - The work is security engineering (signing, attestation, integrity checks, adversarial testing), which fits an app-security team better than building another navigation engine (opinion).
- **Main risks:**
  - Paying demand is mostly defence today; incumbents are almost all defence-first (incumbent notes). Civil buyers may not pay until rules or insurers ask for it.
  - Incumbents such as Honeywell, Safran or Auterion could add cross-checks to their own stacks.
  - GPS receiver makers already ship spoof detection as a free default, so detection alone is not a product (interference notes).
  - Five jobs at once is too broad; one has to be the opening offer.
- **Unknowns:**
  - Which buyer pays first: autopilot makers, fleet operators or insurers.
  - Whether civil drone approvals (FAA Part 108 proposal, EASA SORA) will ask for navigation integrity evidence (not researched).
  - European and Ukrainian competitors (not researched).
  - Market size (not estimated).
- **Next test (proposed):**
  - Five calls with autopilot integrators and beyond-line-of-sight fleet operators: how they tell a position is wrong today, and what an approval or incident review asks them to show.
  - Write the dated competitor report from the 2026-12-19 research notes (not yet written).
