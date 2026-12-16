# Gadget idea sprint: bodies and physical skills

- **Space:** physical-ai
- **Date:** 2026-12-16
- **Type:** loose idea sprint (generation over verification; not a report and not evidence for a decision)
- **Lens:** sports and skill sensors that gave owners data instead of coaching, and died. Can an AI coach plus physical feedback (haptics, sound, projection, resistance, a robot partner, a world that pushes back) close the loop?
- **Method:** desk ideation. 5 web searches, used only to spark examples. Everything else is from memory or invented.

**How to read the tags.**
- **[S1]–[S5]** link to the sparks table below. Each was seen in web-search result summaries on 2026-12-16; the full sources were not read.
- **(memory)** means recalled and not checked.
- **~** marks a rough number and **?** an unknown. Every price, mechanism, customer and test is **speculative**.
- Weirdness and plausibility scores (1–5) are opinions.

## Sparks (web searches, 2026-12-16)

| # | What the search surfaced | Source |
|---|---|---|
| S1 | Zepp's baseball/softball sensor was pulled from US sale after a patent fight with Blast Motion; one listing marks the Zepp Golf sensor discontinued. Nothing found on why Hykso, 94Fifty or Babolat Play ended. | [Wareable](https://www.wareable.com/zepp/zepp-baseball-softball-sensor-us-5592); [SaaSHub listing](https://www.saashub.com/zepp-golf-sensor-alternatives) |
| S2 | Real-time haptic form coaching is still mostly apps, student projects and hackathon builds: FlexCue (AirPods / Apple Watch cues), Berkeley's Tactus, a 2025 Dyson Award entry, Drexel's BioCoach (June 2026). No funding or validation found. | [FlexCue](https://www.producthunt.com/products/flexcue); [Tactus](https://design.berkeley.edu/studentworks/tactus); [HapticTech](https://www.jamesdysonaward.org/en-US/2025/project/haptictech); [Drexel BioCoach](https://drexel.edu/news/archive/2026/june/biocoach-ai-cv-exercise-form-coaching) |
| S3 | Perturbation-based balance training: a review quoted in the search summary reports ~40–46% fewer falls than controls (which review was not confirmed). Programs are mostly clinic-based; home devices (a 0.9 kg wearable, "Balance T") are small, early studies. | [Gerontology (Karger)](https://karger.com/ger/article/69/7/910/836807/Comparing-the-Effects-of-Two-Perturbation-Based); [Balance T (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12704060/); [MedicalXpress (2023)](https://medicalxpress.com/news/2023-11-lightweight-wearable-device-home.pdf) |
| S4 | Sony AI's Ace robot beat elite table-tennis players under official rules (Nature, April 2026). Pongbot lists AI table-tennis robots at $299.99–$1,099.99 and an AI tennis machine at $1,199.99 on sale from $1,999.99 (vendor prices). Galbot and the ITTF announced a training partnership in December 2026. | [Fortune (2026-04-22)](https://www.fortune.com/2026/04/22/meet-ace-the-paddle-wielding-robot-who-just-beat-humans-at-ping-pong-in-ai-breakthrough/); [Pongbot blog](https://store.pongbotsports.com/blogs/news/ai-table-tennis-robot); [Unite.AI](https://unite.ai/galbot-brings-embodied-ai-robots-to-table-tennis-world-cup) |
| S5 | Welding: an AR in-helmet guidance study (CHI 2026, 24 novices) beat video instruction on transfer to independent tasks. A 2024 CMU helmet prototype gave audio alerts from a small model, noting that weld sound changes with settings. Miller sells the AugmentedArc simulator. | [arXiv 2603.07959](https://arxiv.org/abs/2603.07959); [CMU (2024)](https://www.cmu.edu/news/stories/archives/2024/april/machine-learning-and-extended-reality-used-to-train-welders); [Miller AugmentedArc](https://www.millerwelds.com/products/augmentedarc) |

## Why the old sensors died (opinion)

- **They measured the implement, not the body.** Clubs, rackets and balls were instrumented, but most faults start in the hips, feet and timing.
- **The feedback came after the movement, on a screen.** Nobody can read a phone mid-swing, and the apps showed ~10–20 metrics where a coach would give one cue.
- **They gave a number with no prescription.** The coach's real work is choosing the next drill, and that was missing.
- **They sold to the wrong payer.** Hobbyists churn. The cost of bad form falls on schools, gyms, insurers, employers and residency programs.
- **Counter-example:** Carv's ski insoles stayed alive by moving to real-time audio coaching (memory; current status not checked).

**What changed (speculative):**
- Phone pose estimation removes the need to clip a sensor on.
- A language model can choose one cue and one drill.
- Feedback can now arrive *during* the movement: through the ear, the skin, or the environment pushing back (a robot, resistance, a perturbation).

---

## A. Ideas (25)

W = weirdness, P = plausibility (1–5, opinion).

| # | Skill | Name | One-line pitch | Lineage | Buyer → payer | Why now | W | P |
|---|---|---|---|---|---|---|---|---|
| 1 | Golf | **Kinematic Choir** | Earbuds turn your swing's body sequence (hips → chest → arms → club) into a chord: a well-sequenced swing resolves, a casting swing clangs. You learn by ear, not from a replay screen. | Zepp Golf, Blast Motion, K-Vest (memory). Dead Zepp/Blast clips in drawers could be revived as the club sensor. | Amateur golfer → golfer (subscription), resold by teaching pros | Phone-in-pocket and watch IMUs plus earbuds are already in most golf bags; a model can pick one cue per session instead of 20 metrics | 3 | 3 |
| 2 | Tennis / pickleball | **Nemesis** | A ball machine learns your regular rival's patterns from video of matches you played against them, then drills you on the shots you keep losing points to. | Babolat Play, Sony Smart Tennis Sensor (memory); Pongbot AI machines [S4] | Club player → club, renting machine time by the hour | AI ball machines at ~$1.2k–2k [S4]; video-to-shot-pattern models; Ace shows fast reactive robot play [S4] | 3 | 3 |
| 3 | Climbing | **Setter** | A camera add-on for LED training boards generates tonight's problems around your weakest move, grades each attempt from video, and tells you which hip to turn in. | MoonBoard, Kilter and Tension LED boards (memory) | Bouldering gym → gym (member retention) | LED boards are already installed in many gyms (memory); climbing pose estimation; generative problem setting | 2 | 4 |
| 4 | Swimming | **Bottom Feeder** | Your robotic pool cleaner gets a camera and becomes an underwater coach. It crawls beneath you filming your stroke from below, flashes pace lights, and talks through a bone-conduction cap. | FINIS SwimSense, Instabeat goggles, Maytronics/Dolphin pool robots (memory) | Masters club, triathlete or pool owner → club, or the pool-robot maker as an upsell | Pool robots already map the pool floor; underwater pose models; cheap bone-conduction audio | 4 | 3 |
| 5 | Running | **Quiet Feet** | Earbuds listen to your footstrike and coach you mid-run to land quieter and raise cadence, the gait-retraining cue that usually needs a clinic treadmill. Your PT sees the log. | Lumo Run, RunScribe, Milestone Pod (memory) | Injured runner → PT clinic, perhaps billed as remote therapeutic monitoring (memory; codes and rates ?) | Earbuds carry mics and IMUs; "run quieter" is a known retraining cue (memory; study ?) | 2 | 4 |
| 6 | Partner dance | **Phantom Lead** | A haptic back harness and hand grip play a skilled leader's signals so followers can practise alone. Leaders wear it the other way round and get graded on how clear their signals are. | New (haptic vests such as bHaptics and Teslasuit, memory) | Social dancer → dance-studio class package | Cheap haptic actuators; motion models trained on paired dancers | 5 | 2 |
| 7 | Boxing | **Pillow Fist** | A wall-mounted padded arm throws slow foam jabs at whatever you leave open, so you train guard and defence, not just punch counts. | Hykso, PIQ Robot boxing, BotBoxer (memory) | Boxing or MMA gym → gym | High-frame-rate pose estimation; cheap actuators; reactive sport robots [S4] | 3 | 3 |
| 8 | Martial-arts forms | **Belt Judge** | A camera "third judge" for dojo belt tests and kata or poomsae practice scores you against the federation standard and gives two fixes for next week. | Electronic scoring vests in taekwondo sparring (memory) | Dojo owner → students' monthly fees | Pose models handle fast whole-body motion; dojos want grading consistent across instructors (opinion) | 2 | 4 |
| 9 | Skateboarding | **Pop Deck** | An actuated indoor deck on a gimbal simulates rolling and tail-pop timing, so a kid learns the ollie on carpet before concrete. | Indo Board balance trainers (memory) | Parent → parent, or a skate school | Cheap motors and IMUs; trick-phase models trained on skate video | 4 | 2 |
| 10 | Basketball | **Closeout** | A shot-return machine with a motorized arm rises to contest your shot at your measured release time, pushing you toward a quicker release and a higher arc. | 94Fifty smart ball, Dr. Dish and The Gun rebounders, Noah arc tracking (memory) | Skills trainer or high-school program → booster club | Single-camera ball and release tracking; cheap linear actuators | 3 | 3 |
| 11 | Bowed strings | **Straight Bow** | A clip-on bow sensor and a wristband buzz when the bow drifts from the sounding point or tilts. An AI teacher writes the week's practice plan from what it heard. | Fretlight, gTar (memory); IRCAM augmented-violin research (memory) | Suzuki parent → parent, sold through the teacher | Tiny IMUs; audio models judge tone; teachers can't see the six days between lessons | 2 | 3 |
| 12 | Singing and voice | **Strain Gauge** | A throat-contact sensor warns singers, teachers and coaches the moment they push into a pressed, strained voice, and logs a daily vocal "dose". | VocaLog and ambulatory phonation monitors (memory) | Singer or voice-heavy worker → voice clinic or speech-language pathologist; maybe school districts | Cheap contact mics; phonation-type classifiers (opinion) | 2 | 3 |
| 13 | Handwriting | **Groove Paper** | A tablet changes surface friction under the stylus so the right letter path feels slick and errors feel sticky: training wheels you can feel, for kids with dysgraphia. | LiveScribe, Anoto pens, TeslaTouch electrovibration research (memory) | Parent or occupational therapist → school district (special-education plans) | Stroke-by-stroke handwriting models; friction displays matured in research labs (memory) | 4 | 2 |
| 14 | Drawing and calligraphy | **Faded Hand** | A pen-plotter arm guides your pen through a master's stroke, then withdraws its force rep by rep until you draw alone. Living masters license their strokes for royalties. | AxiDraw, Shaper Origin, MIT-Manus rehab robot (memory) | Hobby artist → self; master calligraphers paid per stroke set | Assist-as-needed control from rehab robotics; cheap plotter mechanics | 4 | 2 |
| 15 | Pottery | **Wobble** | A clamp-on sensor reads the wheel motor's load while a camera watches the clay, telling a beginner when it's centred and which hand is fighting the other. | New | Ceramics studio → members (class upsell) | Motor current is a free sensor; pottery classes are popular (memory) | 3 | 3 |
| 16 | Knife skills | **Brunoise Grader** | Photograph the pile and get a size histogram of your cuts plus the yield you lost, turning a culinary-school knife test into daily scored reps. | New | Culinary school or restaurant group → employer | Phone segmentation models; food-cost pressure (opinion) | 1 | 4 |
| 17 | Stroke rehab | **Funhouse Mirror** | A home arm trainer exaggerates your errors instead of correcting them, because amplified mistakes sped up learning in some rehab studies. | MIT-Manus/InMotion, Wii Fit in rehab, Kinect rehab (memory); error-augmentation research (memory) | Stroke survivor → PT clinic, then Medicare or insurer | Cheaper home robotics; remote-monitoring billing (memory) | 4 | 3 |
| 18 | Ergonomics | **Move the Shelf** | Instead of buzzing workers about posture, visible ceiling cameras log risky lifts by location (no per-worker scores) and tell the safety manager which shelf, pallet height or pick slot to move. | Upright, Lumo Lift, Kinetic Reflex, StrongArm (memory) | Warehouse safety manager → workers'-comp insurer | Ceiling-camera pose estimation; posture nagging didn't stick (opinion). Fix the environment, not the body | 2 | 4 |
| 19 | Welding | **Arc Ear** | A helmet mic and camera coach students on real arcs, not simulators, from the sound and the puddle, and grade every coupon so schools burn fewer plates. | Lincoln VRTEX (memory); Miller AugmentedArc and the CMU prototype [S5] | Community college or fab shop → school or workforce grant | AR helmet guidance beat video in a small study, and weld sound tracks settings [S5] | 2 | 4 |
| 20 | Surgery and dental | **Knot Report** | A sensorized suture pad and overhead camera grade bite spacing, knot tension and tissue handling every night, and file the result to the trainee's competency record. | Laparoscopic box trainers, ProMIS (memory) | Medical or dental school → program budget | Vision-language models can grade technique video; competency-based training (memory) | 1 | 4 |
| 21 | Driving (older drivers) | **Keys Kept** | An in-car coach for drivers 75+ drills left turns, merges and head checks. The driver owns the record and can show it to family to keep the keys. | Mature-driver courses, DriveCam (memory) | Older driver or adult child → auto insurer (mature-driver discounts, memory) | Dashcam AI is cheap; more drivers are ageing (opinion) | 2 | 3 |
| 22 | Balance | **Banana Peel** | A small motorized floor plate plus an overhead harness give safe surprise slips, bringing perturbation training that cut falls in trials out of the clinic. | Wii Balance Board / Wii Fit, perturbation treadmills (memory) | Senior living or PT clinic → Medicare Advantage plan | Fall-reduction evidence [S3]; AI tunes intensity to each recovery step | 4 | 2 |
| 23 | Fall recovery | **Floor Drill** | A voice-and-camera coach and a sturdy grab-pole teach older adults to get up off the floor in stages, the skill that prevents a dangerous "long lie" after a fall. | Personal emergency pendants (memory); otherwise new | Older adult → senior living or Medicare Advantage plan | Pose models can judge each stage; home fall programs are scarce [S3] | 2 | 4 |
| 24 | Safe falling | **Ukemi for Elders** | Judo-style breakfall lessons on an air mat with camera coaching, so a fall you can't prevent becomes a roll, not a hip fracture. | New (judo fall-training programs, memory) | Senior centre or gym → Medicare Advantage plan or city health department | Pose models; cheap inflatable mats | 3 | 3 |
| 25 | Wheelchair skills | **Wheelie Spotter** | An anti-tip frame with an IMU and a voice coach teaches new wheelchair users wheelies, kerbs and ramps, skills formal programs teach but few people actually get. | Wheelchair Skills Program, Dalhousie (memory) | New wheelchair user → rehab hospital or VA | IMU plus pose estimation; demand ? | 3 | 3 |

**Feedback channel by idea (opinion):**
- **Sound:** 1, 5, 11, 12, 19, 23.
- **Touch:** 6, 11, 13, 14, 17.
- **A robot or environment that pushes back:** 2, 3, 7, 9, 10, 17, 22.
- **Sensing and grading only:** 8, 16, 18, 20, 21.

Idea 18 changes the workplace rather than the worker.

---

## B. Top 5 (speculative)

### B1. Arc Ear: a welding coach for real arcs, not simulators

- **How it works:**
  - A clip-on module fits a standard auto-darkening helmet: a mic, a small camera looking through the filter, and a bone-conduction speaker.
  - A model maps arc sound and puddle image to travel speed, arc length and angle, then speaks one cue at a time ("slow down", "tighter arc").
  - It photographs each finished coupon and grades it against the instructor's rubric. The instructor's screen shows who needs help right now.
- **First customer:** a community-college or high-school career-and-technical welding program with more students than instructors.
- **Price guess:** ~$500–900 per helmet kit plus ~$15–30 per student per month.
- **2-week test:** no hardware.
  - Fit a phone mic and an action cam to 6 helmets.
  - An instructor watches the live feed and speaks cues through earbuds to 3 students (Wizard of Oz). The other 3 practise as normal.
  - On day 10, compare instructor-graded coupons and plates used.
- **What kills it:** heat, spatter and arc interference wreck the electronics. Schools have already bought simulators [S5]. Instructors see it as a replacement. Noise from neighbouring booths confuses the audio model.

### B2. Setter: generative problems for climbing training boards

- **How it works:**
  - A camera on the board wall reads each attempt: hold sequence, hip position, where you fell.
  - It names a weakness (heel hooks, compression, dynos) and lights up a generated problem on the LED board that targets it at your grade.
  - It tracks progress per climber.
- **First customer:** an independent bouldering gym with one or two LED boards.
- **Price guess:** ~$1–2k install per board plus ~$150–300 a month, or ~$5–8 per member per month as an add-on.
- **2-week test:** Wizard of Oz.
  - A human setter watches filmed sessions of 15 board regulars and texts each a personal three-problem set every night.
  - Compare board sessions per week with 15 regulars who don't get the sets, and ask both groups what they would pay.
- **What kills it:** the board makers (Kilter, Tension, MoonBoard) control the apps and protocols and build it themselves. Climbers like choosing their own problems. Generated problems feel worse than a human setter's.

### B3. Floor Drill: learning to get up off the floor

- **How it works:**
  - A TV or tablet camera, a voice coach, and a sturdy floor-rise pole or heavy chair.
  - The program works backwards in stages: chair to kneel, kneel to half-kneel, half-kneel to standing, and finally from lying down.
  - A pose model checks each stage and flags unsafe moves. Progress goes to family or a PT.
- **First customer:** the wellness director at a senior-living community, run as a weekly small-group class with staff present.
- **Price guess:** ~$200–400 for a home kit, or ~$? per resident per month for communities.
- **2-week test:**
  - A PT runs the program with 8–10 residents through a tablet acting as the "coach" (the PT speaks through it).
  - Measure the time and stages needed to get up from the floor, and fear of falling, before and after.
  - Ask the director what they would pay.
- **What kills it:** liability for floor practice. The frailest residents, who need it most, can't do it. PTs already teach it. Medicare Advantage plans won't pay without outcome data.

### B4. Kinematic Choir: hear your swing sequence

- **How it works:**
  - The phone in your pocket tracks the pelvis, a watch tracks the lead arm, and an optional revived Zepp or Blast clip sits on the club.
  - Earbuds play an arpeggio with one note per body segment, each sounding at that segment's speed peak.
  - The downswing lasts only ~0.3 s (memory), so if latency is too high the chord plays the instant the swing ends.
  - Between swings, a model picks one cue and one drill.
- **First customer:** mid-handicap amateurs who practise at the range, sold through teaching pros as homework between lessons.
- **Price guess:** ~$10 a month or ~$80 a year, plus an optional ~$49 club clip.
- **2-week test:**
  - Week 1: sonify 20 public swing videos using pose estimation and check whether 10 golfers can tell good swings from bad by ear.
  - Week 2: 5 golfers use a rough build at the range. See whether they keep using it.
- **What kills it:** latency. Golfers trust video and launch-monitor numbers more. Garmin or Apple ship the same feature. Sound feedback is awkward at a crowded range.

### B5. Banana Peel: perturbation training out of the clinic

- **How it works:**
  - A low platform with a motor-driven plate slides or tilts a few centimetres at random moments.
  - The user wears a harness clipped to an overhead rail or frame.
  - A camera reads each recovery step, and the AI adjusts the size and timing of the next slip. Reports go to the PT.
- **First customer:** a senior-living fitness room or an outpatient PT clinic, always supervised. A home version comes later.
- **Price guess:** ~$4–10k per unit, or a lease of ~$300 a month. Perturbation treadmills likely cost more (memory, price ?).
- **2-week test:** no device.
  - A PT gives manual perturbations (lean-and-release, gentle pulls on a waist belt) to 8 residents three times a week.
  - Track attendance, enjoyment and step quality.
  - Ask the director, and one Medicare Advantage plan contact, whether they would fund it.
- **What kills it:** a single injury during training. Device classification and medical claims (FDA status ?). People hate being startled. Plans will want trial results for this specific device, not just the S3 literature.

**Runner-up:** Funhouse Mirror (#17). It's the most interesting mechanism, but it's a regulated rehab device with a slower path to a first customer.

---

## C. Wild cards (unhinged allowed)

1. **Puppet Strings: the instrument plays you.**
   - An electrical muscle stimulation (EMS) sleeve and a finger exoskeleton move your hand through a master's motion faster than you can, then fade the assist week by week.
   - Lineage: PossessedHand (~2011), EMS skill-transfer research, and a hand exoskeleton reported to raise pianists' finger speed by moving their fingers passively (all memory; years ?).
   - Kills: muscle-stimulation safety, how unpleasant it feels to be puppeted, regulators.
2. **Sleep Reps: practise while you sleep.**
   - A headband detects deep sleep and quietly replays the Kinematic Choir chord of your best swing from the day. The bet is targeted memory reactivation: lab studies suggest sound cues during sleep can strengthen motor-sequence learning (memory; effect size ?).
   - Sold as a subscription.
   - Kills: effects too small to feel, and the sleep-tech graveyard.
3. **Choke Chamber: pressure inoculation for the yips.**
   - A putting studio reads your heart rate and injects pressure exactly when you're calm: crowd noise, a "live broadcast" camera light, a friend's voice through the app.
   - You rehearse under stress until the stress stops mattering. No money is wagered.
   - Lineage: new (pressure training in sport psychology, memory).
   - Kills: the artificial pressure doesn't feel real enough.

---

## D. Pattern this lens reveals

The dead sensors measured the implement and reported to a screen after the movement was over. The opening is to close the loop *inside* the movement, through the ear, the skin or a world that pushes back, and to sell it to whoever pays for bad form (schools, gyms, insurers, employers, residency programs), not to the hobbyist who quits in a month.

---

**Not checked; worth checking before any report:**
- Why Hykso, 94Fifty and Babolat Play ended, and Carv's current status.
- Remote therapeutic monitoring codes and whether gait retraining or fall-prevention exercise qualifies.
- Whether Kilter, Tension or MoonBoard open their board protocols.
- The size of the error-augmentation effect in stroke rehab.
- How perturbation devices are regulated.
- Typical prices for perturbation treadmills and welding simulators.
