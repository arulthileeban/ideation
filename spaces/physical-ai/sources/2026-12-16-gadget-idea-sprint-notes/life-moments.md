# Gadget idea sprint: life moments

- **Space:** physical-ai
- **Date:** 2026-12-16
- **Type:** loose idea sprint (generation over verification; not a report and not evidence for a decision)
- **Lens:** rare, high-stakes, emotional episodes when people will pay for a physical gadget for weeks, not years. The gadget is often rented, gifted, or paid for by someone else.
- **Method:** desk ideation. 5 web searches, used only to spark examples (listed as S1–S5 at the end). Everything else is from memory or invented.

**How to read the tags.**
- **[S#]** means a search on 2026-12-16 sparked it. These were checked through search-result summaries only, not by reading the full source.
- **(memory)** means recalled without a check. It may be wrong.
- **~** means a rough number and **?** means unknown. Every price, payer, mechanism and test below is **speculative**.
- **W** = weirdness (1 = obvious, 5 = strange). **P** = plausibility (1 = long shot, 5 = could ship next year). Both are opinion.

**Excluded on purpose.** These ideas overlap with earlier concepts: Night Shift (stool and jaundice photos, swallow sensing), Inspector Crate (move-in inspection), Nobody Watches and the Parent-at-Home Kit (an older parent living alone), and Learner's Permit (learning to drive). They are not repeated here.

---

## A. Ideas (24)

| # | Moment | Name | One-line pitch | Lineage | Buyer → payer | Why now | W | P |
|---|---|---|---|---|---|---|---|---|
| 1 | Moving house | **Packrat** | A tape gun with a camera that photographs every item as a box is sealed, prints a QR label, and answers "which box is the kettle in?" at the new place | Brother P-touch label makers; QR home-inventory apps such as Sortly (memory) | DIY mover → moving company bundles it, because a sealed-box photo record settles damage claims | Vision models name household objects at a glance; thermal label printers cost ~$30 (memory, ~) | 3 | 4 |
| 2 | Moving, first apartment | **PIVOT** | Scan the stairwell and pick a sofa listing; it solves the "piano mover's problem" and tells you whether the sofa fits through, at which angles, or which sofa would | Bosch laser measures; Google Project Tango phones, 2014 (memory) | Buyer → furniture retailer, since a failed delivery or return costs it ~$? per sofa | Phone LiDAR plus motion-planning solvers; retailers already have 3D product models for AR | 3 | 4 |
| 3 | Moving house | **Lift Suit Counter** | Rent a passive back exosuit by the day at the truck-rental counter, with an earbud coach that warns you before a bad lift | Industrial exosuits from Ekso, German Bionic and Hyundai (memory) | DIY mover → truck-rental chain upsell; maybe its injury insurer | Passive exosuits are lighter and cheaper than before (memory, ~); IMU pose estimation | 4 | 2 |
| 4 | Renovating | **Before the Drywall** | A clamp-on camera scans every open wall and ceiling cavity before it is closed, so for decades you can "X-ray" any wall for pipes, wires, studs and what the contractor actually installed | Brinno construction time-lapse cameras; Walabot DIY wall scanner (memory) | Homeowner → contractor offers it as warranty proof; the home's next buyer and insurer benefit later | Phone photogrammetry and 3D splats; vision can label pipe, wire and blocking; AR overlays on phones | 3 | 4 |
| 5 | Hosting the holidays | **Holiday Air Traffic Control** | A one-week rental of 4 wireless probes and a stovetop camera that plans a once-a-year, 8-dish feast backwards from serving time and calls out each step | Meater probe, 2017; June oven (memory) | First-time host → grocer rents it with the turkey preorder | LLMs turn a stack of recipes into one shared timeline; multi-probe Bluetooth is cheap | 2 | 3 |
| 6 | New baby | **Crawl Scout** | A knee-height rover rented for one weekend around month 5 that crawls the house at baby-eye level, finds choking-size objects, cords and open outlets, and checks whether dressers are anchored | Roomba; Amazon Astro; paid childproofing consultants (memory) | Parents → baby-registry gift; maybe furniture makers' anti-tip campaigns | Open-vocabulary detection can find "small things a baby could swallow"; Roomba-class bases are cheap | 3 | 3 |
| 7 | New baby | **Click-Check** | A harness clip and a base sensor that check seat angle, harness tightness and chest-clip height on every ride, with a camera-guided first install | 4moms self-installing car seat, ~2015 (memory) | Parents → discharge kit from the hospital, paid by an auto insurer | Roughly half of car seats are misused in safety checks (memory, ~); vision can grade a harness photo | 2 | 4 |
| 8 | Adopting a pet | **Decompression Den** | A 6-week loaner camera and collar that reads a shelter dog's stress, coaches the family through the "3-3-3" settling period, and runs graded alone-time training | Furbo, 2016; Petcube; PetTutor treat dispensers (memory) | Adopter → shelter or rescue, since each return costs a re-intake | Pose and audio models can read pacing, panting and whining; donors fund "keep them home" programs | 2 | 4 |
| 9 | Puberty | **Bend Test** | A depth-camera mat that screens for scoliosis once a month during the growth spurt, using a depth silhouette only and never a photo | Scoliometers; Kinect research rigs (memory, unsure) | Parents → pediatric practice lends it; school districts that dropped screening (memory) | Phone depth sensors; on-device models keep raw images off servers | 3 | 3 |
| 10 | Wedding | **The Phone That Rings Once a Year** | Rent the rotary audio-guestbook phone for the reception, then keep it: on each anniversary it rings and plays one guest's message, picked by AI to fit that year | Audio-guestbook phone rentals; Polaroid guestbooks (memory) | Couple → guests chip in through the registry | Speech models can transcribe and tag messages and match them to life events ("first kid", "new house") | 4 | 4 |
| 11 | Divorce | **Two Houses** | A shelf-and-bag kit at each parent's home that knows what made the trip (meds, retainer, homework, the stuffed toy) and alerts both parents before the handoff, not at bedtime | Tile trackers, 2013; kids' go-bags; co-parenting apps such as OurFamilyWizard (memory) | Each parent buys one; family mediators recommend it | A door camera can check a bag without tagging every item. It tracks objects, not people, and both parents opt in | 2 | 3 |
| 12 | Retirement | **Hitch Whisperer** | A rental kit of tank, level, tire and hitch sensors plus a rear camera that talks a first-time RVer through hookups, dumping and backing in | Unreliable stock RV tank gauges; backup cameras (memory) | Retired renter → RV-rental platform, which cuts damage claims | Voice agents can coach step by step; ultrasonic tank sensors are cheap (memory, ~) | 2 | 4 |
| 13 | Death in the family | **Sibling Draft** | A camera rig walks the late parent's house, inventories every object, flags papers and valuables, lets siblings in other cities claim things in a fair "draft", and routes the rest to sale, donation or the dump with receipts for the estate | Matterport, ~2012; home-inventory apps (memory) | Executor → the estate, since cleanout costs are often reimbursable [S4]; funeral-home or estate-attorney bundle | Vision LLMs can identify objects and give rough resale value; resale-marketplace APIs | 2 | 4 |
| 14 | Caring for a sick parent | **Lift Coach** | A belt clip and phone camera that teach a family caregiver safe bed-to-chair transfers and buzz when the caregiver's own back is at risk | Workplace lifting wearables from Kinetic and StrongArm (memory) | Family caregiver → home-health agency or a Medicaid self-directed-care budget | Phone pose estimation is good enough; the caregiver pool is large (63M US, per the earlier report's G56) | 2 | 3 |
| 15 | Caring for a sick parent | **Ankle Camera** | A bed-end depth camera and under-mattress radar that track ankle swelling and night-time breathing for 30 days after a heart-failure discharge | Health Buddy telehealth hub, ~2000; CardioMEMS (memory) | Patient's family → hospital, which faces readmission penalties (memory) | mmWave radar chips are cheap; leg volume from depth data works as a no-contact proxy (speculative) | 3 | 3 |
| 16 | Recovering from surgery | **Incision Ring** | A phone-clip ring light with a color card that takes the same wound photo every day, flags spreading redness to the surgeon's team, and saves a follow-up visit | Wound-photo research apps (memory); wearable recovery monitoring after knee replacement such as Stryker MotionSense [S3] | Patient → surgery center under bundled payment | Fixed light and color make vision reliable; Medicare pays for short remote-monitoring episodes (per the earlier payer notes) | 2 | 4 |
| 17 | New diagnosis (cancer) | **Chemo Week** | A stick-on temperature patch rented for each cycle's danger window that catches the first fever at 2 a.m. and talks the family through the call to the oncologist | TempTraq continuous temperature patch, ~2015 (memory) | Patient → oncology practice in a value-based oncology program (memory) | Continuous temperature patches are cheap; LLMs can follow a triage script | 2 | 4 |
| 18 | New diagnosis (celiac, food allergy) | **Crumb** | Revive the Nima gluten and peanut tester with cheap test strips read by a phone camera, plus a shared map of how each restaurant dish tested | Nima sensor, 2016 to ~2020 (memory) | Newly diagnosed family → ? (maybe an allergy nonprofit or a school) | Phone cameras can read lateral-flow strips; crowd data could be the moat | 2 | 3 |
| 19 | Flood, burst pipe | **Drying Referee** | Homeowner-held wall moisture pins and humidity loggers that predict the dry date, flag the room that is stalling toward mold, and write the daily drying log the adjuster wants | Delmhorst-style moisture meters; restorers' remote-monitoring kits [S2] | Homeowner → flood insurer, since NFIP checks billed equipment days against drying logs [S2] | Cheap LoRa sensors (memory); LLMs write the log and the dispute memo | 2 | 4 |
| 20 | Wildfire smoke | **Clean Room Proof** | A particle-sensor wand that finds where smoke gets into the bedroom, tells you which gap to tape, and certifies that the room is clean | PurpleAir, ~2015; Awair; blower-door tests (memory) | Household → air districts that already give out or lend purifiers [S5] | Particle sensors are cheap; AI can map leaks from one walk-through | 2 | 4 |
| 21 | Wildfire recovery | **Re-Entry Kit** | A county-lent case for the first trip home after evacuation: VOC sniffer, ash particle counter, water-strip reader and crack-finding camera that says which rooms and taps are safe, then logs the claim | Gas detectors and water test kits; benzene found in water pipes after the Tubbs and Camp fires (memory) | Returning resident → county emergency office or home insurer | Cheap metal-oxide and PID gas sensors (memory, ~); vision LLMs draft the claim | 3 | 3 |
| 22 | Long trip | **Snowbird** | A small tabletop robot and valve kit for a house left empty for months: it waters plants, runs taps, flushes toilets, watches for leaks and sends the weekly proof that an insurer's vacancy clause wants | Vincross Hexa robot, 2017; Water Hero shut-off valves (memory) | Snowbird → home insurer, since cover often narrows after ~30–60 days vacant (memory) | Smart valves are standard; LLMs write a weekly occupancy-proof report | 3 | 3 |
| 23 | Starting a business | **Opening Week Analyst** | A ceiling puck that counts on-device how many people walk in, stop at the menu, queue and leave, so a new café can fix its first 90 days. It keeps counts only, no faces, and shows a sign | ShopperTrak; Density people counter (memory) | New owner → landlord or SBA lender co-pays | On-device counting keeps images off the cloud; an LLM writes the "what to change" brief | 2 | 4 |
| 24 | Exam season | **Mock Paper Pen** | A smart pen that grades handwritten mock exams as you write and times each question like the real paper, so practice feels like the exam hall | Livescribe Pulse, 2008; Anoto pens (memory) | Student → parents rent it for one exam season; tutoring centers | Vision LLMs can read handwritten math; exam boards publish past papers | 2 | 4 |

---

## B. Top 5 (opinion)

I picked these because each has a third party with money on the line and a short, defined episode, and each could be tested in two weeks without building hardware. Runners-up: Clean Room Proof (the payer exists [S5], but you can only test it in smoke season), Before the Drywall (original, but the payoff arrives years later) and The Phone That Rings Once a Year (cheap and lovely, but thin on sensing).

### 1. Sibling Draft (death in the family)
- **How it works:** The executor rents a case for 3 weeks: a gimbal camera, a document-scanner wand and a label printer. One walk per room lets the model segment objects, flag papers, keys, jewelry, firearms, medications and photos, and give rough resale ranges. Siblings far away take turns picking in a snake draft, with a few "sentimental veto" tokens each. Whatever is left becomes a sale list, a donation receipt and a dump-load estimate.
- **First customer:** executors of estates with 2–4 siblings, reached through probate attorneys and funeral homes as a referral bundle.
- **Price guess:** ~$299 for 3 weeks, or ~5–10% of resale proceeds. For comparison, estate-sale firms take ~35–40% commission, and cleanout costs are often reimbursable from the estate [S4].
- **2-week test:** Recruit 5 executors through one probate attorney. Run it as a concierge service: a phone on a gimbal and a shared spreadsheet draft. Measure items claimed, sibling conflicts, hours saved, and whether the attorney or the estate pays.
- **What kills it:** the real bottleneck is hauling, not the inventory; sibling fights are about money, not process; estate-sale firms treat it as a threat and refuse to partner.

### 2. Drying Referee (flood, burst pipe)
- **How it works:** After the water is out, the homeowner gets 10 wireless pin moisture sensors, 2 humidity loggers and a guided photo checklist. The model fits a drying curve for each wall, predicts the dry date, flags the room that is stalling toward mold, and outputs a daily drying log in the form adjusters accept [S2]. It is neutral evidence that the homeowner, the restorer and the carrier can all read.
- **First customer:** an insurer's or claims administrator's managed-repair program that already argues over billed equipment days, or public adjusters working for homeowners.
- **Price guess:** ~$15–25 a day billed into the claim, or ~$200 a claim paid by the carrier.
- **2-week test:** Partner with one restoration firm and run the sensors next to its meters on 5 jobs. Compare predicted and actual dry dates, then ask 3 adjusters whether they would accept the log.
- **What kills it:** restorers already run remote monitoring [S2] and don't want a referee; carriers prefer their own vendor networks; flood volume is lumpy and seasonal.

### 3. PIVOT (moving, first apartment)
- **How it works:** The buyer scans the route (door, hall, stair turn, landing) with phone LiDAR or a ~$39 clip-on laser for older phones. The retailer supplies the sofa's exact geometry, including legs-off and arms-off states. A motion planner searches the rotations ("pivot!") and returns go or no-go, an animation of the move, and alternative sofas that fit.
- **First customer:** a direct-to-consumer sofa brand, as a checkout widget. Hardware is loaned only for tricky walk-ups.
- **Price guess:** the retailer pays ~$2–5 a scan or a fee per prevented failed delivery; free for the buyer.
- **2-week test:** Have 20 recent buyers in walk-up-heavy cities scan their route, then compare the solver's verdict with whether delivery actually worked. Ask the retailer what a failed delivery costs (~?).
- **What kills it:** retailers treat failed deliveries as a cost of doing business; compressed sofa-in-a-box and modular designs make the problem go away; the solver is only as good as a quick phone scan.

### 4. Decompression Den (adopting a pet)
- **How it works:** The shelter sends the dog home with a loaner treat-tossing camera and a collar for 6 weeks. The model reads pacing, panting, whining, sleep and early guarding cues. The app tells the family "normal for week 2" or "call our trainer", and runs graded alone-time sessions with remote treat tosses. The kit then goes back to the shelter.
- **First customer:** a mid-size rescue with high return rates for adolescent large dogs (returns ~10–20%?, memory), then shelter-software platforms such as Shelterluv (memory).
- **Price guess:** ~$40–60 per adoption in loan cost, paid by the shelter or by a donor sponsoring "keep them home" kits.
- **2-week test:** Lend 10 off-the-shelf treat cameras to new adopters. A volunteer trainer reviews LLM-summarized clips each day. Measure questions answered, how often adopters say they are thinking of returning the dog, and how adopters rate the support.
- **What kills it:** most returns are about landlords and housing, not behavior; shelters have no budget; the camera feeds owner anxiety instead of calming it.

### 5. Crawl Scout (new baby)
- **How it works:** A Roomba-class base with a camera at 30–50 cm is rented for one weekend around month 5. It maps each room at baby height and flags objects small enough to choke on, dangling cords, open outlets, sharp corners and chemicals on low shelves. A soft bumper with a force gauge tests whether dressers are anchored, using a gentle force below the tip-over threshold. Because furniture tip-over recalls exist (IKEA MALM, 2016, memory), the push test has to be designed with great care. Output is a fix list with product links.
- **First customer:** baby registries, as a "childproofing weekend" gift; later pediatric practices or furniture makers' anti-tip campaigns.
- **Price guess:** ~$79 a weekend, or free with a registry-completion discount.
- **2-week test:** Skip the robot: walk 10 homes with a phone on a stick at 40 cm and run open-vocabulary detection. Compare the results with a paid childproofer walking the same homes. Measure what each one finds and misses.
- **What kills it:** parents make one pass with a checklist and a ~$40 kit; liability if it misses something and a baby is hurt; the push test is itself a hazard.

---

## C. Wild cards (unhinged, speculative)

1. **Mom's House Smell.** Before the cleanout, an e-nose sampler captures the smell of the house, the sweater and the workshop. AI matches the readings to a fragrance library, and a perfumer blends a candle labelled "Mom's living room, 1998". The funeral home sells it as an add-on. Lineage: iSmell, ~2001; the oNotes Cyrano scent speaker, ~2016; Aryballe e-noses (memory).
2. **Dress Rehearsal Baby.** A robotic newborn is rented for the weekend before the due date. It cries at 2 a.m., needs feeding and swaddling, and grades the couple on teamwork and who got up. It is tuned to a "predicted temperament" built from the parents' own baby stories, which is mostly pseudoscience and partly the joke. Lineage: Baby Think It Over and RealCare Baby infant simulators, 1990s (memory).
3. **Last Window.** A hospice patient gets a robotic window frame that rebuilds a place from their memory: generated video, matched sunlight color, a breeze from a hidden fan, scent, and birdsong from the right region and decade, all assembled from family stories. Hospice pays it out of its daily rate, or the family rents it. Lineage: Philips Ambient Experience rooms; Sky Factory virtual skylights (memory).

---

## D. Pattern

Life moments briefly create a third party with money or guilt at stake (an estate, an insurer, a shelter, a retailer, a circle of relatives on a registry), so the winning shape is to rent the episode, bill that party, and make the AI's output a record that two sides who don't trust each other can both accept.

---

## Search sparks (2026-12-16, checked through result summaries only)

| ID | What it sparked | Source |
|---|---|---|
| S1 | Peer-to-peer SNOO bassinet rentals run ~$125–300 a month; the paid app tier is usually not included. Confirms "rent the episode" for baby gear | [BabyQuip SNOO listing](https://babyquip.com/p/940/items/snoo-bassinet); [GMA on SNOO rental](https://www.goodmorningamerica.com/family/story/now-rent-1300-snoo-bassinet-parents-swear-60284649) |
| S2 | NFIP guidance: drying costs can be included in a claim, equipment counts are checked against the drying log, and daily monitoring labor is allowable. Restorers already use remote monitoring | [FEMA/NFIP bulletin W-13025a](https://agents.floodsmart.gov/sites/default/files/bulletins/W-13025a/w-13025a.pdf); [R&R on remote monitoring](https://www.randrmagonline.com/articles/87935-remote-monitoring-embracing-new-innovations-in-water-damage-restoration) |
| S3 | Wearable recovery monitoring after knee replacement exists: Stryker MotionSense, and a Cleveland Clinic trial of a smart knee sleeve that tracked exercise compliance and knee flexion | [Stryker MotionSense](https://stryker.com/us/en/joint-replacement/products/MotionSense.html); [Cleveland Clinic](https://consultqd.clevelandclinic.org/new-hybrid-remote-patient-monitoring-system-feasible-and-motivating-following-total-knee-arthroplasty) |
| S4 | Estate cleanouts: averages range from ~$1,250 to several thousand dollars depending on the source; firms that sell contents take ~35–40% commission; full house to sale-ready takes ~3–6 weeks; costs are often reimbursable from the estate | [Angi](https://angi.com/articles/estate-cleanout-services-cost.htm); [Junkluggers](https://www.junkluggers.com/placer-county/about-us/blog/how-long-does-an-estate-cleanout-take-before-selling/); [1-800-GOT-JUNK](https://1800gotjunk.com/us_en/blog/decluttering/estate-probate-cleanout) |
| S5 | Air districts and counties give out or lend purifiers for wildfire smoke (San Joaquin Valley Clean Air Rooms; Butte-Silver Bow loan program) | [Valley Air District](https://www.valleyair.org/roompurifier); [KXLF on Butte-Silver Bow](https://www.kxlf.com/news/local-news/as-wildfire-season-approaches-butte-silver-bow-invites-residents-to-apply-for-air-purifiers) |
