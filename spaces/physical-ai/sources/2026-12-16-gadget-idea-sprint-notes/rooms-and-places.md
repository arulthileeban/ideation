# Idea sprint, lens: rooms and places

- **Space:** physical-ai
- **Date:** 2026-12-16
- **Type:** loose idea sprint (generation, not verification). Everything here is speculative unless tagged.
- **Lens:** go through physical places one at a time. For each, ask which annoying or costly physical job still happens there, what an AI-era gadget could sense or do about it, and which dead gadget tried before.
- **Method:** 5 web searches, used only for sparks (see [Sparks](#sparks-from-5-searches)). Everything else is memory or invention.

**Tags**
- **(memory)**: recalled, not checked in this run. Treat it as a lead.
- **(search)**: from a search-result summary dated 2026-12-16. The pages were not opened, so check before reuse.
- **~ / ?**: a rough or unknown number. Every price is an estimate.
- **Scores:** weirdness 1–5 (5 = strangest). Plausibility 1–5 (5 = could ship within ~a year with today's parts).

---

## A. Ideas by place (30)

| # | Place | Name | One-line pitch | Lineage | Buyer → payer | Why now | Weird | Plaus |
|---|---|---|---|---|---|---|---|---|
| 1 | Kitchen: the fridge's back shelf | **Lazy Susan That Knows** | A motorised turntable shelf with a small camera. Each time the door opens, it spins whatever is closest to spoiling to the front. | Quirky Egg Minder (2013; became a joke product (search)); fridge cams like Smarter FridgeCam and Samsung Family Hub (~2016, memory) | household → household, or a grocery app gives it away to win customers | Old fridge cams only showed you a photo. Now a model can name leftovers in any container and act on that, by turning the shelf. | 3 | 3 |
| 2 | Kitchen: the junk drawer | **Swell Watch** | A battery tray with a thermal camera. Tip in loose cells and it tests them, sorts dead from good, and flags swollen or warm lithium cells before they reach the trash. | Call2Recycle-style drop boxes (dumb, memory) | household → battery take-back schemes or municipal waste departments | Lithium batteries are setting fire to garbage trucks and recycling plants (memory). Cheap thermal arrays make sensing them possible. | 3 | 3 |
| 3 | Bathroom: the shower drain | **Hairline** | A drain strainer with a macro camera that counts and sizes the hairs shed in each shower, giving a hair-loss trend you can act on. | Kérastase Hair Coach brush (2017); dermatology "wash test" hair counts (memory) | person with hair loss → hair-loss or GLP-1 telehealth provider | Hair-loss telehealth has boomed (memory), and shedding during GLP-1 weight loss is widely reported (memory). Treatments take months to show results, so patients quit early. | 4 | 3 |
| 4 | Bathroom/bedroom: the coldest corner | **Mould Clock** | A corner puck that photographs the coldest patch of wall and logs humidity and surface temperature. It timestamps when mould starts and when the landlord responded. | Switchee, a UK social-housing thermostat with damp-risk alerts (alive, memory) | social tenant → social landlord | UK "Awaab's Law" sets deadlines for landlords to deal with damp and mould hazards, from ~Oct 2025 (memory). | 2 | 4 |
| 5 | Garage: the floor under the car | **Drip Reader** | A mat that reads the colour, spread and growth of drips under a parked car and names the likely leak (coolant, transmission fluid, oil, or harmless AC water). | OBD-II self-diagnosis, mandated 1996 (memory); cardboard drip pans | car owner → peer-to-peer car-rental hosts (e.g. Turo), extended-warranty sellers | A cheap camera with colour calibration plus a classifier. Hosts who rent cars out need early warning of wear. | 3 | 3 |
| 6 | Garden, koi pond, balcony | **Picky Sprinkler** | A motion-triggered sprinkler (or a balcony air-puffer) that fires only at the species you chose: deer, heron, raccoon, pigeon, the neighbour's cat in the sandbox. Never at people or your dog. | Contech ScareCrow motion sprinkler (memory), which soaks anything that moves, mail carrier included | homeowner or koi keeper → same | On-device species recognition now runs on a ~$5 chip (memory, ~). | 3 | 4 |
| 7 | Lawn | **Mole Ear** | Geophone spikes listen to the soil and map which mole run is active today, so one trap does the job. | Solar "sonic" mole repellers (2000s, mostly ineffective, memory) | homeowner, golf course → greenskeeper or lawn-care company | Cheap vibration sensors and learned classifiers. | 5 | 2 |
| 8 | Nursery: the diaper pail | **Pail Report** | A camera in the diaper-pail lid counts wet and dirty diapers and checks stool colour against the biliary-atresia stool card in the first ~60 days. (It sits next to the prior Night Shift idea but is a separate device.) | Huggies TweetPee clip-on wetness sensor (~2013, memory); Pixie Scientific smart diaper (~2014, memory); Momsense | new parents → paediatric practice, health system or Medicaid newborn programme | National stool-colour-card screening exists (Taiwan, memory). A camera with a colour reference can now read those colours reliably. | 4 | 3 |
| 9 | Closet/entry: the shoe heap | **Outgrown** | A mat by the shoe rack measures a child's feet each time they put shoes on and flags shoes that are now too small. | Nike Fit phone foot scan (2019, memory) | parents → kids' shoe subscription brands | Measuring foot length from a top-down camera is solved. Children often wear shoes that are too small (memory, ~). | 3 | 3 |
| 10 | Laundry room: the washer door | **Shrink Guard** | A camera on the washer door sees the wool sweater or the "dry clean only" care label going into a hot wash and beeps before the door shuts. | Concept washers that read RFID garment tags (2000s, memory, unsure) | household → household; maybe premium knitwear brands | A model can read a care label or a knit texture in a glimpse. No tags needed. | 3 | 3 |
| 11 | Attic | **Attic Ear** | A battery puck with a mic and thermal sensor that hears squirrels or raccoons, sees wet insulation from roof leaks, and spots ice dams forming. | Leeo smart nightlight that listened for alarms (~2014–2016, memory) | homeowner → home insurer, wildlife-removal companies | Acoustic event recognition runs on-device. Insurers fund sensors that cut claims (Ting, from the prior notes). | 3 | 3 |
| 12 | Basement: the foundation crack | **Crack Witness** | A camera reads a crack tell-tale gauge every day. It logs widening to fractions of a millimetre, especially before and during a neighbour's excavation. | Avongard-style plastic crack tell-tales (dumb, memory) | homeowner next to a building site → the developer's insurer, structural engineers | Urban infill and basement digs cause damage disputes (memory). Sub-millimetre visual measurement is cheap. | 3 | 4 |
| 13 | Hot tub | **Clean Tub Receipt** | A floating chemistry and camera puck for short-term-rental hot tubs. It shows the next guest a "sanitised since last guest" badge and gives the host a log. | pHin (~2016) and Sutro (~2017) smart pool monitors (memory) | short-term-rental host → host or property manager | Guest reviews and hot-tub rash or Legionella stories (memory). Hosts want proof, not just a reading. | 2 | 4 |
| 14 | Balcony | **Sunflower** | A motorised tilt mount for plug-in balcony solar panels. It learns when the building across the street shades the panels and re-aims them through the day and year. | Germany's balcony-solar (Balkonkraftwerk) boom (memory) | renter → renter | Plug-in solar is legal and booming in Germany, and some US states are moving to allow it (memory, ~). Shade prediction from a fisheye camera. | 3 | 3 |
| 15 | Front door | **Out the Door** | A door-frame camera sees what each person is carrying as they leave: "Tuesday is trumpet day, and there's no trumpet." Overt and family-only. | Ambient Umbrella, whose handle glowed when rain was forecast (~2007, memory) | parents, often of kids with ADHD → parents | A vision-language model recognises objects and can be joined to the family calendar. | 3 | 3 |
| 16 | Front steps and shopfronts | **Black Ice Witness** | A step camera with a surface-temperature sensor alerts staff to salt the steps and logs the surface every 15 minutes as slip-and-fall evidence. | Heated mats; Yarbo snow robots (alive, memory) | small business or landlord → liability insurer | Slip-and-fall claims (memory). A camera can classify the surface state, and a timestamped log is what defends a claim. | 2 | 4 |
| 17 | Mailbox | **Landing Pad Mailbox** | A mailbox-top pad guides delivery drones in, confirms the drop and locks the parcel away. | Valqari drone mailbox patents (~2017, memory) | homeowner → drone-delivery operator | Drone delivery is scaling to more towns (prior notes: Prime Air targets ~500 communities). | 4 | 2 |
| 18 | Recycling cart | **Bin Alibi** | A lid camera on your recycling cart coaches you item by item ("no, that clamshell is #6"). If the truck's camera fines you, it keeps the proof. | GeniCan barcode trash can (~2016, memory); Bin-e and CleanRobotics TrashBot sorting bins (memory); MyMatR sorting-bin pilot (search) | household → hauler or city education budget | Truck-mounted AI cameras now flag contamination. Germany issued ~120 fines of €105; Tacoma's pilot has no fines (search). | 4 | 3 |
| 19 | Trash cart | **Bin Walker** | A motorised dolly that walks the cart to the curb on bin day and back again. | Rezzi SmartCan self-driving trash-can dolly (CES ~2019, memory) | older or disabled homeowner → city "assisted collection" programmes | Robot-mower navigation (vision or RTK GPS) is now cheap. | 3 | 3 |
| 20 | Car: back seat | **Seat Check** | A clip-on tag plus a phone pass that checks a child car-seat install: recline, harness slot, chest-clip height and tightness. It re-checks as the child grows. | 4moms self-installing car seat (~2017, discontinued, memory); SensorSafe chest clips (memory) | parents → hospitals, auto insurers, car-seat brands | Car-seat misuse runs at ~46% (memory, NHTSA, unverified). Child-passenger safety technicians are scarce. Phone vision is good enough for most checks. | 2 | 3 |
| 21 | Dorm, hotel bed, closet | **Bedbug Tripwire** | A camera bed-leg interceptor that identifies the first bed bug (not a carpet beetle) and alerts housing. The same trap with a moth lure covers closets and pantries. | ClimbUp-style interceptors and pheromone moth traps (dumb, memory) | student or guest → university housing, hotels, multifamily landlords, pest-control firms | Insect ID from a macro image. Pest firms already sell remote rodent monitoring (Rentokil, memory). | 3 | 4 |
| 22 | Home office desk | **Lamp Clerk** | A desk lamp with a downward camera. Set any paper under it and it reads it, pulls out deadlines and amounts, and files it. | HP Sprout projector-camera PC (~2014, memory); Neat Receipts scanner (memory) | freelancer or small business → bookkeeping firm | Vision-language models understand documents well. No feeder, no scanning step. | 2 | 4 |
| 23 | Home or garage gym | **Robo-Spotter** | Motorised catch arms on a rack. When a camera sees the bar's speed stall on a bench press, they rise and take the weight. | Smith machines and fixed safety arms (dumb) | solo lifter → same | Camera-based bar-speed tracking is a solved hobby feature (memory). Garage gyms grew after 2020 (memory). | 3 | 3 |
| 24 | Workshop and makerspace | **Fingerwatch** | An overhead camera that brakes or cuts power to any shop tool (router, bandsaw, mitre saw) when a hand enters its danger zone. | SawStop skin-sensing table saw (2004, alive, memory) | hobbyist, makerspace, school shop → makerspace insurer, school district | Real-time hand-pose tracking on edge chips. SawStop only protects one tool. | 2 | 3 |
| 25 | Boat: the bilge | **Bilge Whisperer** | A bilge puck that tells rainwater from seawater from oil and learns the pump's normal duty cycle: "the stuffing box drip doubled this week." | Float-switch bilge alarms; boat monitors such as Siren Marine (memory) | boat owner → marine insurer or marina | BoatUS: sinking is the costliest claim type apart from hurricanes, and outboard boats sink at the dock ~4:1 versus under way (search). | 2 | 4 |
| 26 | RV: the black tank | **Clear Elbow** | A camera on the clear sewer elbow plus external ultrasonic pucks. It tells the truth about tank level and whether a flush is really done. | In-tank probe sensors and wall-mounted external sensors (search, memory) | RVer → RV rental fleets and peer-to-peer RV hosts | Probe sensors misread because of residue and toilet paper bridging the probes (search). RVers already eyeball the clear elbow. | 3 | 3 |
| 27 | Campsite: the fire ring | **Ember Eye** | A thermal stake left in the fire ring says "really out" or "still hot under the ash" before you drive away. | new | campers → campground operators, state parks, fire agencies | Cheap thermal arrays. Abandoned campfires are a known wildfire cause (memory, share ?). | 3 | 3 |
| 28 | Farmyard: the chicken coop | **Headcount Coop** | An auto coop door that counts hens in before it closes at dusk, refuses to shut on a straggler, and names the predator at the fence. | Omlet Autodoor and ChickenGuard timer and light-sensor doors (memory) | backyard chicken keeper → same | Avian-flu egg-price spikes in 2025 drove backyard-flock interest (memory). Counting birds by vision is easy. | 2 | 4 |
| 29 | Apartment bike room or hallway | **Runaway Watch** | A charging dock for e-bike and scooter batteries. It learns each pack's normal charge curve, watches heat and off-gassing, and cuts power and seals a fire-rated drawer at the first anomaly. | Smoke detectors; off-gas sensors used for big battery installations (memory) | resident → landlord, co-op board, building insurer | Lithium e-bike battery fires in NYC apartments (memory, many deaths in 2023). Landlords face bans or claims. | 3 | 4 |
| 30 | Shared kitchen (dorm, co-living, office) | **Dish Court** | A sink camera that knows each housemate's dishware (by the mug, not the face) and posts a daily dirty-dish tally. Overt, and opt-in by the house. | chore-chart apps (software only) | housemates → co-living operators | Recognising objects at the item level. Co-living operators want fewer disputes. | 4 | 3 |

**Cut for space (one-liners):** **Flapper Ear**, a ~$10 acoustic sticker that hears a silently running toilet, handed out by water utilities in place of dye tablets. **Last Scrap**, GeniCan reborn: the bin sees what you throw away, with no barcode, and builds the shopping list. **Laser Librarian**, a garage ceiling camera that indexes shelves and points a laser dot at the caulk gun when you ask. **Hose Stare**, a camera behind the washer watching hoses bulge (adjacent to prior Hearth/Glance). **Laundroid for Laundromats**, the dead Seven Dreamers folder (memory) sold per pound to wash-and-fold shops. **Protein Plate**, a scale-cam for GLP-1 protein targets. **Slip Diver**, a hull-inspection drone that lives in the marina slip. **Crock Watch**, which tells sourdough peak and mould from kahm yeast. **Tertill with eyes**, the blind solar weeder (Tertill merged with Harvest Automation; discontinuation unconfirmed (search)) given vision.

---

## B. Top 5

**1. Runaway Watch (apartment bike room)**
- **How it works:** A dock or smart outlet logs the charge-current curve, pack temperature (thermal array) and VOC/H₂/CO off-gas readings for each battery. A per-pack model flags drift such as heating faster than last week or a voltage sag. On an anomaly it cuts charge, sounds an alarm, messages the super, and the optional cabinet version shuts a fire-rated drawer.
- **First customer:** NYC co-op and condo boards or affordable-housing operators with bike rooms, then delivery-worker charging hubs.
- **Price guess:** ~$250–400 per bay plus ~$8 per bay per month. A 6-bay cabinet ~$2–4k (estimate).
- **2-week test:** Call 15 property managers and 3 building insurers and ask: "Would you pay, discount, or just ban indoor charging?" In parallel, log ~10 packs at a hub to see whether old or abused packs show distinguishable curves.
- **What kills it:** Buildings ban indoor charging outright. Certified packs make fires rare. One false alarm too many and residents unplug it.

**2. Bilge Whisperer (boat at the dock)**
- **How it works:** A sealed puck sits in the bilge with a conductivity probe (rain vs. seawater), an IR camera (oil sheen, water level) and a mic, plus a current clamp on the pump. It learns normal pump cycling and reports causes, not just "high water."
- **First customer:** A ~200-slip marina reselling a "dock watch" add-on. Marine insurers come second, as a discount or a free device.
- **Price guess:** ~$249 plus ~$9 a month; the marina resells it at ~$20–30 a month (estimate).
- **2-week test:** Put cheap kits (pump-cycle counter, conductivity probe, Pi camera) on 10 boats at one marina, log for 14 days, and ask the manager to pre-sell the watch service at a fixed price.
- **What kills it:** Existing boat monitors (memory) add the same analytics, insurers won't discount, or dock power and connectivity is too flaky.

**3. Picky Sprinkler (garden, koi pond, balcony)**
- **How it works:** A ScareCrow-style valve and nozzle with an on-device camera model. You tick species in an app: heron, deer, raccoon, cat, pigeon. It only fires on those, and it never fires at people or at dogs you have registered. The balcony variant is a small air-puffer or mister.
- **First customer:** Koi keepers losing fish to herons. Koi can cost ~$50 to many thousands each (memory, ~).
- **Price guess:** ~$149 versus ~$50–80 for dumb motion sprinklers (memory, ~).
- **2-week test:** Retrofit 5 existing sprinklers with an ESP32-cam relay at 3 ponds and 2 vegetable gardens. Count right versus wrong fires and losses, and run a pre-order page.
- **What kills it:** Animals get used to it, a delivery driver gets soaked once, or $40 clones appear.

**4. Hairline (shower drain)**
- **How it works:** A strainer insert with a macro camera and ring light photographs the caught hair after each shower. It counts strands, estimates length and thickness (thin, short hairs are a miniaturisation signal) and plots a shedding curve against wash frequency.
- **First customer:** A hair-loss telehealth brand that wants proof the treatment is working before month 3–6, when patients often quit. Postpartum and GLP-1 shedding come second.
- **Price guess:** ~$49 retail, or free in a subscription with the provider paying ~$15–25 per unit (estimate).
- **2-week test:** 10 volunteers photograph the strainer after each shower with a ruler card, and a subset is hand-counted. Test whether signal beats noise, and ask 3 telehealth product people whether a curve would cut churn.
- **What kills it:** Too much noise (shared showers mix hair, hair length varies, wash days vary), the gross-out factor, or medical-device rules if it claims to diagnose.

**5. Seat Check (car back seat)**
- **How it works:** A tag on the seat shell reads recline angle and movement with an IMU. A guided phone pass checks harness slot height, chest-clip position, whether LATCH and the seatbelt are both used (they shouldn't be), and a pinch-test photo. Re-check prompts arrive as the child grows.
- **First customer:** Children's hospitals and maternity units that already run car-seat checks, or a car-seat brand cutting support calls.
- **Price guess:** ~$39 retail; bulk for insurers or hospitals ~$15 a unit (estimate).
- **2-week test:** At 2 community car-seat check events, run the phone check on ~40 seats before the technician sees them and measure agreement item by item.
- **What kills it:** One wrong "looks good" before a crash means ruinous liability. Technician groups won't endorse it. A camera can't judge harness tightness.

---

## C. Wild cards

1. **Dead Mouse Nose.** A handheld electronic-nose wand you sweep along the walls. It follows the smell gradient to the dead mouse in the drywall, the lost Easter egg or the slow gas weep. It keeps a "smell map" of the house season by season and notices when a room starts to smell different. Lineage: Cyranose-style lab e-noses (~2000, memory).
2. **Gutter Snake.** iRobot's Looj (discontinued 2017, per the prior notes) reborn as a permanent resident. A solar robot snake lives in your gutter year-round, eats leaves, counts the shingle granules washing past as a roof-age clock, and sends hail-impact evidence to your insurer and roofer within minutes of a storm.
3. **Mow Code.** Your robot mower mows a giant, scannable marker into the lawn that delivery drones use as a landing beacon. When no drop is due, it re-mows the lawn as a sky-facing ad, and a brand pays you per plane and satellite pass (HOA permitting).

---

## D. Pattern

The strongest places are the ones nobody visits (bilge, attic, bike room, diaper pail, drain, fire ring, coop at dusk). Damage there builds slowly and the bill lands on someone other than the occupant: an insurer, landlord, hauler or rental fleet. Old gadgets died because they measured one dumb threshold (motion, wet/dry, a float). AI lets one cheap sensor tell *which kind* of event it is: seawater or rain, heron or kid, bed bug or carpet beetle, old battery or failing battery.

---

## Sparks from 5 searches

| ID | Source (as returned by search, 2026-12-16; pages not opened) | Used for |
|---|---|---|
| S1 | [Digital Trends, "10 stupid home smart gadgets"](https://www.digitaltrends.com/home/10-stupid-home-smart-gadgets/) (date ?) and [Engadget, 2015-06-12](https://www.engadget.com/2015/06/12/quirky-bails-products/) | Egg Minder still sold as a joke product; Quirky's buggy smart products (#1) |
| S2 | [etrailer Q&A on false black-tank readings](https://www.etrailer.com/question-359442.html) and [KleenTank, "Tank sensors 101"](https://kleentank.com/tank-sensors-101-dang-i-hate-these-things/) (dates ?) | Probe sensors misread because of residue and toilet paper bridging the probes (#26) |
| S3 | [The Robot Report, Tertill merges with Harvest Automation](https://www.therobotreport.com/tertill-maker-of-home-weeding-robot-merges-with-harvest-automation/) (date ?) | Tertill status: merged; discontinuation unconfirmed (cut list) |
| S4 | [The Star, 2025-11-16, German AI bin trucks](https://www.thestar.com.my/tech/tech-news/2025/11/16/in-germany-ai-powered-rubbish-trucks-scan-for-waste-in-the-wrong-bin); [Waste Dive, Tacoma camera pilot](https://www.wastedive.com/news/prairie-robotics-tacoma-ai-camera-technology-expansion/757521/); [Resource Recycling, 2024-01-02, MyMatR bin](https://resource-recycling.com/recycling/2024/01/02/smart-bins-target-contamination-at-street-level/) | ~120 fines of €105; Tacoma pilot without fines; bin-side sorting still a pilot (#18) |
| S5 | [BoatUS, "Why boats sink" (2014)](https://www.boatus.com/expert-advice/expert-advice-archive/2014/june/why-boats-sink); [Waterway Guide, 2023 commentary](https://waterwayguide.com/knowledge-center/news-post/12054/boats-sinking-at-the-dock-is-4x-more-than-underway) | Sinking is the costliest claim type apart from hurricanes; ~4:1 dock vs. under way for outboards (commentary, not a formal study) (#25) |
