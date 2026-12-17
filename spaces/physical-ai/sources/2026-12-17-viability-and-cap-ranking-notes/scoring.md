# Scoring worksheet: viability and cap ranking (2026-12-17)

Working notes for [the viability and cap ranking report](../../reports/2026-12-17-viability-and-cap-ranking.md). All sub-scores, cap ranges and ranks are opinion or estimate unless the report's Evidence table gives a source. Evidence IDs (V01–V56) refer to that table.

Input reports: [gadget idea sprint](../../reports/2026-12-16-gadget-idea-sprint.md) (S), [what the gadget scan missed](../../reports/2026-12-16-what-the-gadget-scan-missed.md) (M), [gadgets ahead of their time](../../reports/2026-12-16-gadgets-ahead-of-their-time.md) (R).

## Rubric

Viability is five sub-scores of 0–2 each.

| Sub-score | 2 | 1 | 0 |
|---|---|---|---|
| a. Tech ready now | Sensors and models are off the shelf and a comparable product already does the core sensing in the field | Parts exist but the key inference is unproven in the target setting | The capability has not been shown |
| b. Unit economics | Small bill of materials against price, or software-heavy recurring revenue; gross margin above ~50% | Hardware- or service-heavy; margin ~20–50% | Cost at or above what buyers pay |
| c. Payer clarity | A named business or institution loses money today and already pays for something similar | Payer named but no budget line yet, or consumer willingness only | No clear payer |
| d. Regulatory and liability drag (2 = light) | Ordinary product risk | Privacy or consent issues, certification, or a record that can be used against the buyer | Safety listing for a device that controls a hazard, a medical-device path, or possible harm to a vulnerable person |
| e. Capital and time to first revenue | Under $2M and under 12 months | One of the two exceeded | Over $10M or over 24 months |

Cap is a US-first serviceable estimate (UK added where noted): buyers × plausible annual spend for the wedge product and its natural adjacent buyers, cut to the slice a newcomer could own where funded incumbents sell the same product to the same buyer. Bands: S under $100M, M $100M–1B, L $1–10B, XL over $10B. The band is set by the range midpoint.

Score = Viability × band weight (S 1, M 2, L 3, XL 4). Viability below 5 is not ranked (listed as high cap, low viability). Ties: viability, then cap midpoint, then sub-scores c, a, e, b, d in that order; ideas still tied share a rank.

## Scores for all 43 candidates

| Rank | Candidate | Merged from | a | b | c | d | e | V | Cap range (estimate) | Band | Mid $M | Score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Damp Log | S: Drying Referee, Mould Clock | 2 | 2 | 2 | 2 | 2 | 10 | $100–250M | M | 175 | 20 |
| 2 | Equipment Ears | S: Walk-in Whisperer, Machine Ears | 2 | 2 | 2 | 2 | 2 | 10 | $100–200M | M | 150 | 20 |
| 3 | Slip Log | S: Slip Ledger, Black Ice Witness, Precog Mop | 2 | 2 | 2 | 1 | 2 | 9 | $100–250M | M | 175 | 18 |
| 4 | Pest Map | S: Squeak, Rat Map; adjacent Termite Ear, Bedbug Tripwire, Attic Ear | 2 | 2 | 2 | 2 | 1 | 9 | $100–250M | M | 175 | 18 |
| 5 | Dock Witness | S: Dock Witness, Damage Alibi | 2 | 2 | 2 | 2 | 1 | 9 | $100–200M | M | 150 | 18 |
| 6 | Heat-pump QA | S: Strip Snitch; M: Second Opinion | 2 | 2 | 2 | 2 | 1 | 9 | $80–200M | M (edge) | 140 | 18 |
| 7 | Facility fall detection | R: facility fall detection (SafelyYou lineage) | 2 | 2 | 2 | 1 | 1 | 8 | $150–350M | M | 250 | 16 |
| 8 | Move the Shelf | S: Move the Shelf | 2 | 2 | 2 | 1 | 1 | 8 | $100–250M | M | 175 | 16 |
| 9 | Departure Check | S: Van Shelf, Out the Door, Two Houses, Wheels-Up; M: Did-I? | 1 | 2 | 2 | 2 | 1 | 8 | $100–250M | M | 175 | 16 |
| 10 | Grandparent Firewall | M: Grandparent Firewall | 2 | 2 | 1 | 1 | 2 | 8 | $80–250M | M (edge) | 165 | 16 |
| 11 | Pet health via insurers | M: Litter Sentinel; S: Poop Pathologist, Hallway Gait | 2 | 1 | 1 | 2 | 2 | 8 | $80–250M | M (edge) | 165 | 16 |
| 12 | Kitchen check | S: Line Eye, Pass Check, Tray Bouncer | 2 | 2 | 2 | 1 | 1 | 8 | $100–200M | M | 150 | 16 |
| 13 | Livestock barn camera | S: Pant Count, Kidding Call | 1 | 2 | 2 | 2 | 1 | 8 | $60–200M | M (edge) | 130 | 16 |
| 14 | Weed control retrofit | R: weed control (Blue River lineage) | 2 | 1 | 2 | 2 | 0 | 7 | $100–200M | M | 150 | 14 |
| 15 | Exact Match | S: Exact Match | 1 | 1 | 2 | 2 | 1 | 7 | $100–200M | M | 150 | 14 |
| 16 | Laundry robot (commercial wash-and-fold) | R: laundry folding | 1 | 1 | 2 | 2 | 0 | 6 | $100–300M | M | 200 | 12 |
| 17 | Stove guard | M: Hearth, Stove Sentinel | 2 | 1 | 2 | 0 | 1 | 6 | $80–250M | M (edge) | 165 | 12 |
| 18 | Tree Sway | S: Sway, Line Tree Listener | 1 | 1 | 2 | 2 | 0 | 6 | $100–200M | M | 150 | 12 |
| 19 | Charge Guard | S: Off-Gas, Runaway Watch; adjacent Swell Watch | 1 | 2 | 2 | 0 | 1 | 6 | $80–200M | M (edge) | 140 | 12 |
| 20 | Dose Companion | M: Dose Companion; S: Bullseye adjacent | 1 | 2 | 1 | 0 | 1 | 5 | $80–250M | M (edge) | 165 | 10 |
| 21 | Wall X-ray / Dig Clear | S: Wire Map, Wall Whisperer, Before the Drywall, Dig Clear | 1 | 1 | 2 | 1 | 0 | 5 | $80–200M | M (edge) | 140 | 10 |
| 22 | Leak Ear | S: Hiss Map, Dowser, Flapper Ear | 2 | 2 | 2 | 2 | 1 | 9 | $60–120M | S | 90 | 9 |
| 23 | Knock | S: Knock | 2 | 2 | 1 | 2 | 2 | 9 | $30–100M | S | 65 | 9 |
| 24 | Barn Lab | M: Barn Lab | 2 | 2 | 1 | 2 | 2 | 9 | $30–80M | S | 55 | 9 |
| 25 | Choreo | M: Choreo | 2 | 2 | 1 | 2 | 2 | 9 | $10–40M | S | 25 | 9 |
| 26 | Setter | S: Setter | 2 | 2 | 1 | 2 | 2 | 9 | $5–20M | S | 12 | 9 |
| 27 | Vacancy Keeper | S: Snowbird, Ghost Tenant | 2 | 2 | 1 | 1 | 2 | 8 | $50–100M | S | 75 | 8 |
| 28 | House Inventory | S: Sibling Draft, Packrat, Contents Ledger; M: Closet to Cash adjacent | 2 | 1 | 1 | 2 | 2 | 8 | $30–90M | S | 60 | 8 |
| 29 | Old Guy at the Counter | S: Old Guy at the Counter | 1 | 2 | 1 | 2 | 2 | 8 | $20–60M | S | 40 | 8 |
| 30 | Fixer | M: Fixer | 1 | 2 | 1 | 2 | 2 | 8 | $10–50M | S | 30 | 8 |
| 31 | Arc Ear | S: Arc Ear | 1 | 2 | 2 | 2 | 1 | 8 | $10–40M | S | 25 | 8 |
| 32 | Species Gate | S: Picky Sprinkler, Shoo, Picky Trap, Scarecrow That Learns, Robo-Falcon | 1 | 1 | 1 | 2 | 2 | 7 | $40–100M | S | 70 | 7 |
| 33 | Learner's Permit | M: Learner's Permit; S: Keys Kept | 2 | 1 | 1 | 1 | 2 | 7 | $30–80M | S | 55 | 7 |
| 34= | Peak Clock | S: Night Proof, Bloom Clock, Ripe Clock, Crock Watch | 1 | 2 | 1 | 1 | 2 | 7 | $20–60M | S | 40 | 7 |
| 34= | Ward Watch | S: Ward Watch, Kennel Rounds | 1 | 2 | 1 | 1 | 2 | 7 | $20–60M | S | 40 | 7 |
| 34= | Dock Watch | S: Waterline Patrol, Bilge Whisperer | 1 | 2 | 1 | 1 | 2 | 7 | $20–60M | S | 40 | 7 |
| 34= | Legit Loupe | M: Legit Loupe | 1 | 2 | 1 | 1 | 2 | 7 | $20–60M | S | 40 | 7 |
| 38 | Tank Truth | S: Scumline, Clear Elbow, Hitch Whisperer tank sensors | 1 | 1 | 1 | 2 | 1 | 6 | $50–100M | S | 75 | 6 |
| 39 | Afterlife | M: Afterlife, Second Shift; Quarantine adjacent | 1 | 1 | 1 | 1 | 2 | 6 | $5–20M | S | 12 | 6 |
| Not ranked | Robotic fruit harvesting | R: fruit harvesting | 0 | 0 | 2 | 2 | 0 | 4 | $1–3B | L | 2,000 | (12) |
| Not ranked | Family Pilot Robot | M: Family Pilot Robot, Roomba Backpack, Grandparent Teleoperators | 1 | 1 | 1 | 0 | 1 | 4 | $100–500M | M | 300 | (8) |
| Not ranked | Call-Out | S: Call-Out | 0 | 0 | 2 | 1 | 0 | 3 | $1–3B | L | 2,000 | (9) |
| Not ranked | Parent-at-Home Kit | M: Parent-at-Home Kit (Hearth, Grandparent Firewall, Heatkeeper, Zero and others as modules) | 1 | 1 | 1 | 0 | 0 | 3 | $300M–1B | M | 650 | (6) |

Scores in brackets are what the formula would give without the viability gate.

## Cap arithmetic and notes per candidate

All buyer counts not tied to an Evidence ID are estimates.

1. **Damp Log.** ~1.2M US homeowner water and freeze claims a year (1.42 per 100 house-years [V03] × ~86M owner-occupied homes, estimate) plus commercial jobs, at $50–150 of monitoring per job ≈ $60–180M; plus UK social-housing damp monitoring after Awaab's Law [V07, V08]. NFIP already checks equipment against the drying log and allows daily monitoring labour [V04]. Adjacent: Dantherm Simplify, Encircle (job documentation), Switchee (UK damp) [V06, V08]. d = 2 because the drying log is already required; it does not create a new record against the restorer.
2. **Equipment Ears.** ~500k food-service and food-retail sites with walk-in or reach-in refrigeration (from 1M+ restaurant locations [V09] and 45,575 supermarkets [V10]; share with walk-ins is an estimate) × $300–600 a year ≈ $150–300M; newcomer slice $100–200M. Competitors: Emerson (Cooper-Atkins, Locus Traxx, PakSense), ConnectedFresh, many temperature-log vendors [V11, V12]. Expansion: laundromat machines (Machine Ears), other kitchen equipment.
3. **Slip Log.** 45,575 supermarkets [V10] plus ~20k other large-format stores (estimate) × $1,200–3,600 a year for software on existing cameras ≈ $80–230M; ice-on-lots adds snow contractors. Competitors: SeeChange, icetana, Dragonfruit, Badger robots [V14]. d = 1: a timestamped log proves notice in court.
4. **Pest Map.** US structural pest control $13.4B in 2025 [V16]; commercial share 30–40% and digital monitoring 3–5% of that (estimates) ≈ $120–270M; newcomer slice through independent operators $100–250M. Rentokil already sells PestConnect and AI cameras [V17]; Spotta covers bed bugs [V18]. e = 1: selling through operators takes longer than a year.
5. **Dock Witness.** ~15–25k US warehouses and DCs with 10+ dock doors × 10–30 doors × $40–80 per door per month gives a wide $70–720M (all estimates); newcomer slice after Kargo $100–200M [V20]. Damage rate evidence is weak [V19].
6. **Heat-pump QA.** 3.64M heat pumps shipped in 2025 [V22]; if 15–30% go through programs that require QA at $40–80 a verification ≈ $20–90M, plus contractor-side monitoring subscriptions on the installed base ≈ $50–120M (estimates). Programs already pay for sampled field QA [V24]. The 25C credit ended for installs after 2025 [V23]. Competitor: SmartAC.com [V25]. Band edge.
7. **Facility fall detection.** ~964k assisted-living and memory-care units (2020) [V27] × $40–60 per unit per month ≈ $460–690M in total; newcomer slice after SafelyYou $150–350M [V26]. d = 1: cameras in resident rooms need consent; e = 1: operator sales cycles.
8. **Move the Shelf.** ~20–30k large US warehouses, DCs and plants with manual handling × $5–10k per site per year ≈ $100–300M (estimates). Overexertion is the top workplace-injury cost [V28]. Competitor: TuMeke [V29]; EHS software suites not checked. d = 1: worker-surveillance concerns even with location-only logging.
9. **Departure Check.** ~1M US trade service vans (estimate) × $10–20 per van per month ≈ $120–240M. ServiceTitan tracks truck stock in software and serves 100,000+ service companies (vendor claim) [V30]. a = 1: recognising small parts on cluttered van shelves is unproven.
10. **Grandparent Firewall.** ~15.8M Americans 65+ living alone [V34] × 3–8% adoption × $120 a year ≈ $57–150M; plus bank and credit-union channel. Losses: $4.9B reported by people 60+ in 2024 [V31]; UK banks now reimburse APP fraud [V32]. Google ships on-device call scam detection free [V33]. Scope flag: overlaps the App security space. Band edge.
11. **Pet health via insurers.** 1–2% of $5.7B US pet-insurance premiums on devices ≈ $57–114M [V35], plus retail health monitors (Petivity lists at $129.99) [V36]. Insurers so far mostly bundle trackers as perks [V36, carried G18]. Band edge.
12. **Kitchen check.** ~200k quick-service, fast-casual and institutional kitchens (estimate, inside 1M+ locations [V09]) × $50–100 a month ≈ $120–240M; newcomer slice $100–200M. Competitors: HME (acquired Agot AI), PreciTaste [V37]. d = 1: an allergen verdict carries liability.
13. **Livestock barn camera.** 9.5M US milk cows [V39] × $5–10 per cow per year ≈ $48–95M for heat stress; birth alerts for beef, goat and sheep keepers add ~$10–100M (estimate). Heat stress costs dairy $1.2–1.5B a year [V38]. Collar vendors (Halter and others) already monitor cows individually [V40, V41]. Band edge.
14. **Weed control retrofit.** Specialty-crop hand-weeding labour is large but not sized here; newcomer-ownable retrofit slice $100–200M (estimate) after Deere See & Spray, Carbon Robotics and Greeneye [V42]. e = 0: hardware programs need over $10M.
15. **Exact Match.** If 20–30% of ~1.2M water claims [V03] involve flooring where matching drives full-room replacement and a match saves $2–5k, a vendor taking ~20% of savings gets ~$100–360M; range kept at $100–200M (all estimates). Matching rules create the insurer's loss [V43]. No direct competitor found in this pass (not searched deeply).
16. **Laundry robot.** ~5–10k US laundromats, hotel laundries and wash-and-fold operations × $1–3k a month robot service ≈ $60–360M (estimates). Folding reliability is not independently shown; Dyna raised $120M [V44].
17. **Stove guard.** ~15.8M 65+ living alone [V34] × 5–10% × $60–150 a year ≈ $50–240M; plus Medicaid home-care programs. Cooking causes ~158,400 US home fires a year [V45]; insurers fund Ting for electrical fires [V46]. d = 0: a device that cuts stove power needs safety listing. e revised from 0 to 1 during scoring: listing is plausible inside 12–18 months and under $2M (estimate). Band edge.
18. **Tree Sway.** US utility vegetation management is $6–8B a year [V47]; a ground-sensor prioritisation slice of 1.5–3% ≈ $100–200M (estimate). AiDash prioritises trims from satellites [V47]. e = 0: utility sales cycles.
19. **Charge Guard.** Dense-city buildings and bike rooms; insurer- or landlord-paid; $80–200M (estimate). NYC lithium-ion fire counts [V48]. d = 0: a device that claims to stop fires carries listing and liability. Band edge.
20. **Dose Companion.** 0.5–1.5M GLP-1 users reachable through employers and plans (estimate) × $10–25 per member per month ≈ $60–450M; kept at $80–250M. d = 0: medical-device and health-data rules. Earlier adherence hardware struggled [V49]. Band edge.
21. **Wall X-ray / Dig Clear.** US underground utility mapping ~$327M (base year unclear) [V52]; damage costs $30B+ a year [V50]; Exodigo is well funded [V51]. Private-line locating slice $80–200M (estimate). d = 1: a miss can cause a strike. e = 0: hardware and validation.
22. **Leak Ear.** Acoustic camera market $163–260M worldwide [V53]; leaks waste 20–30% of compressed-air output [V53]. US slice $60–120M. Expansion to insurer water-leak programs could reach M.
23. **Knock.** Building-envelope, balcony and tile inspection; $30–100M (estimate). Expansion: bridge decks and facades (M).
24. **Barn Lab.** Horse, goat and sheep owners who use mail-in egg counts; $30–80M (estimate). Zoetis Imagyst sells to clinics (carried G23).
25. **Choreo.** Holiday-light and display hobbyists; $10–40M (estimate).
26. **Setter.** LED climbing-board owners and gyms; $5–20M (estimate). Most viable idea in the pool, smallest market.
27. **Vacancy Keeper.** Owners of seasonal or vacant homes facing an insurer vacancy clause; $50–100M (estimate).
28. **House Inventory.** Estate cleanouts, moves and contents claims; $30–90M (estimate).
29. **Old Guy at the Counter.** Hardware stores and maintenance cribs; $20–60M (estimate).
30. **Fixer.** Prosumer 3D-printer owners; $10–50M (estimate).
31. **Arc Ear.** Welding schools and employer training; $10–40M (estimate).
32. **Species Gate.** Koi keepers, gardeners, vineyards and trapping programmes; $40–100M (estimate).
33. **Learner's Permit.** Parents of teen drivers; crowded by phone apps and insurer telematics (not checked); $30–80M (estimate).
34. **Peak Clock, Ward Watch, Dock Watch, Legit Loupe.** Each $20–60M (estimates); identical sub-scores, so tied.
38. **Tank Truth.** More than 1 in 5 US homes on septic [V54] plus RV owners; $50–100M (estimate); grease traps could lift it to M.
39. **Afterlife.** Owners of orphaned smart devices; $5–20M (estimate).
- **Robotic fruit harvesting (not ranked).** Labour is ~40% of fruit and tree-nut production expenses [V55]; harvest-robot service slice $1–3B (estimate). Throughput and cost per fruit not yet competitive (carried E72–E76).
- **Family Pilot Robot (not ranked).** Demand from robot-learning labs for in-home episodes is speculative; $100–500M (estimate).
- **Call-Out (not ranked).** Restaurant dish-pit labour pool not sourced; $1–3B (estimate). Needs mobile manipulation in unmapped kitchens.
- **Parent-at-Home Kit (not ranked).** ~15.8M 65+ living alone [V34] × 10–25% × ~$300 a year ≈ $470M–1.2B; kept at $300M–1B (estimate).

## Screening: what did not make the 43

Rule used: keep (1) every concept that scored 12 or more of 15 on either earlier ideation rubric, (2) every revival-shortlist family where a startup has an entry angle, and (3) catalogue ideas with an institutional payer and a known loss pool (Line Tree Listener, Dig Clear, Move the Shelf, Dock Witness, Line Eye and Pass Check, Walk-in Whisperer, Snowbird and Ghost Tenant). Then merge near-duplicates and neighbours.

Screened out, with the main reason:

- **Autonomous trucking, general mobile manipulation (R).** Capital far above $10M and well-funded leaders; not a startup wedge this rubric can rank.
- **Wire-free mowing, follow-me camera (R).** Crowded consumer categories with incumbent hardware brands (see revival report).
- **Conversation capture, visual interpreter (R).** Being absorbed by big tech (Amazon bought Bee, Meta bought Limitless; Ray-Ban Meta, Be My Eyes), per revival report E117–E118; also mostly outside physical AI.
- **Eldercare companion (R).** Folded into the Parent-at-Home Kit; companion robots alone have no clear payer.
- **Fingerwatch (S).** A guard that stops a machine needs functional-safety certification; d = 0 and e = 0.
- **Crawl Sweep, Car-Seat Check, Night Shift, Nap Radar (S, M).** Possible harm to a child or patient if the device misses; small consumer ceilings.
- **Frozen Stories, Two-Tongue Bear, Hush, Zero, Guest Mode (M).** Voice or software products; outside physical sensing.
- **Inspector Crate (M).** Rental expert kit with a small ceiling; its jobs appear in Wall X-ray, Knock and Damp Log.
- **Remaining ~170 catalogue ideas (S).** Scored below 12 on the sprint rubric and had no institutional payer or sized loss pool.
