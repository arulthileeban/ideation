# Camera-based positioning for drones: what works, what does not, what to build

Date: 2026-12-22. Desk research only. Nothing was built, flown or re-run. Scope is navigation only; targeting and weapon guidance are left out.

**Source labels:** [T#] refers to the Evidence table, which says whether the page was read or only seen as a search snippet. **(vendor)** is a claim by the seller or developer. **(est.)** is my calculation or estimate. **(opinion)** is judgement. **(background)** is general knowledge not checked in this pass. Many 2026 papers here are preprints, and no result was independently repeated.

This note builds on the [2026-12-19 notes](../2026-12-19-gnss-denied-navigation-notes/) and does not repeat their vendor, test-event or programme lists.

## Verdict

| Question | Answer | Confidence |
|---|---|---|
| Is daytime positioning over towns and roads solved? | **Mostly.** Typical error is 3 to 25 m with a satellite map, and working code is free | Medium-high |
| Is it solved everywhere? | **No.** Night, forest, water, plain ground and changed terrain still break it | High |
| Is better accuracy a good wedge for two or three people? | **No.** Code is open and the field is crowded | High |
| Is a trustworthy "I do not know" more open? | **Yes, but the method alone cannot be defended.** One researcher already published a version under an open licence | Medium-high |
| Can a small team prove something useful in eight weeks? | **Yes, at prototype level.** It cannot prove aviation-grade safety | Medium-high |
| Should this be a separate company idea? | **No, on technical grounds. Use it as the first test of idea 3**, the position trust layer | Medium |

**Weakest link:** a wrong match that looks right. The filter then reports high confidence in a false position.

**Most promising wedge (opinion):** an independent checker that takes a position from any camera system, says "trusted", "degraded" or "unknown", and comes with measured evidence of how often it is wrong, by terrain and map age.

## 1. The methods, simply

| Method | What it does | Typical result | Main weakness |
|---|---|---|---|
| **Visual odometry** | Tracks how the ground moves between frames | About 0.3% to 4% of distance flown, sometimes far worse | Error keeps growing |
| **Visual plus inertial** | Adds motion sensors, which give scale and cover short gaps | 1.0% over 3.1 km at 30 m/s with a thermal camera, one flight [T1] | Still drifts. Hurt by vibration and poor timing |
| **Map matching** | Lines up the camera view with a satellite image or 3D map | 3 to 25 m typical error by day | Fails where map and view do not look alike |
| **Place recognition** | Searches a large map for the area that looks most similar | Narrows the search; too coarse alone | Repeated patterns cause wrong picks |
| **Learned models** | Neural networks that do the matching or searching | Better on hard images | Some always give an answer, even when wrong |
| **Fusion** | A filter joins all of these with height and heading | Best overall | Can become confident and wrong |

**Drift examples**

- Movement tracking alone ended **2,803 m** off after 74 km (3.8%). Correcting the compass from map matches cut that to 639 m (0.87%) [T2].
- Five modern single-camera methods averaged 2.9% to 5.2% of path length on overhead footage, on a data-centre graphics card. The authors call them insufficient alone [T3].
- A stereo-plus-inertial rig reached 2.19 m over 800 m at 60 m altitude (0.27%, est.). That was its best run; others were several times worse [T4].

**Computing**

| Setup | Speed | Source |
|---|---|---|
| Orin NX, SuperPoint + LightGlue matching | 386 ms per fix on the graphics chip; about 2 s on the processor alone | [T5] |
| Original Jetson Nano, older method | About 3.2 s per update, one update every 40 m | [T6] |
| Laptop graphics card, XFeat + LighterGlue | 76 to 94 ms, 490 MB memory | [T7] |

**Slow fixes are acceptable.** In one test, throwing away half the map fixes raised error only from 6.6 to 7.4 m, and losing 75% gave 10.8 m [T2]. Cheap hardware may therefore be enough (est.).

**Camera needs:** a downward view, a global shutter (all pixels captured at once), short exposure, good calibration and a rigid or damped mount. Height and heading must come from other sensors. At 466 m, a 2° tilt error moves the answer by 16 m [T2].

## 2. Results by condition

| Condition | Best evidence found | Status |
|---|---|---|
| **Day, mixed land, 406–2,572 m** | Seven of ten public flights: 8 to 25 m median. Three failed: 53, 127 and 648 m [T2] | Mostly solved, with bad tails |
| **Day, 60–150 m, 2–4 m/s** | 2.94 m overall error on five real flights, checked against RTK GPS. Matching worked 87% of the time [T5] | Good, but slow flight and few sites |
| **Low altitude, 30–300 m** | 74% of images within 5 m using a drone-made map, but only **18.5% using a satellite map** [T8] | Map quality decides |
| **Very low, under 25 m** | Under 11 m error, but using LiDAR against a height map, not camera-to-image matching [T9] | Different problem |
| **High altitude** | Works at 2,313 and 2,572 m: 17 and 25 m median. But the worst 10% of frames were beyond 183 and 424 m [T2] | Partly solved |
| **Night, thermal** | Conflicting; see below | **Open** |
| **Snow and seasons** | 12.6 to 18.7 m after settling, on autumn, spring and January flights against a summer map. 75% to 100% of runs settled. The paper does not say whether snow was present [T6] | Partly solved. **No clear snow result found** |
| **Forest** | One German flight: 120 m median on weak-match frames, mostly forest, against 5.5 m elsewhere. One false match caused a **19.9 km** error [T7] | **Open** |
| **Farmland** | 2.73 m on one 60 m flight [T5]. Elsewhere, uniform fields often give no match [T2] | Mixed |
| **Water** | No satellite-map result, as there is nothing fixed to match. A Navy test flew six hours over ocean with under 0.5% drift (vendor) [T10] | Drift only, never a fix |
| **Desert** | Night thermal results only. Dunes repeat and cause false matches [T11] | **Open** |
| **Fog and smoke** | Artificial fog cost 0.6 m [T2], but that is an image filter, not real fog. Thermal sees through some smoke [T1, claim, not tested there]. No outdoor error figure found | **Open** |
| **Fast flight** | 30 m/s on one 3.1 km loop: 1.00% drift, no map [T1]. Moderate blur raised map error from 6.6 to **58 m** [T2] | Mostly a camera and exposure problem |
| **Oblique views** | Thermal at 30° to 40° down: 12.7 m median, 27 m mean [T12]. A benchmark at 70° to 85° off vertical exists but gives no metres [T13] | Partly solved |
| **Old maps** | Out-of-date maps cut precision by about 30% in an older study [T14] | Partly solved |
| **Damaged terrain** | In image-based simulation, reaching the goal fell from 91% with ordinary change to **60% after disasters**. A single-answer method fell from 51% to 8% [T15] | **Open** |

**Night results conflict, and the reason matters.** One team reports 7 m error and 97% success at night. That test starts within 512 m of the truth, uses a trained network, and counts "success" as frames the system chose not to reject [T11]. Another team used the same data family without training and found trustworthy fixes on only **6.2% of frames**, at 95% precision [T2]. A 2026 thermal method averaged 9.4 m, but took 14 seconds per image on a desktop [T16]. **None proves a continuous night flight.**

**Medians hide the danger.** Three of the seven "working" flights above had a worst-10% error beyond 180 m [T2]. A buyer should ask for the tail, not the average (opinion).

**Vendor accuracy claims** are in the earlier notes. Still none was found with independent testing.

## 3. Maps

| Source | Detail | Age | Cost | Can we use it on board? |
|---|---|---|---|---|
| **Sentinel-2** | 10 m (background) | Days (background) | Free | **Yes.** Copying, sharing and adapting are allowed with a credit line [T17]. Too coarse for low flight (est.) |
| **Copernicus elevation, 30 m** | 30 m | Fixed set | Free | **Likely yes**, with credit and a liability clause [T18, snippet] |
| **US NAIP aerial photos** | 0.6 m since 2018, 0.3 m in some states | Three-year cycle | Free download | **Yes, best US start.** Page is marked public domain. Accuracy is 6 m at 95% [T19] |
| **Google Maps** | High | Mixed | Per use | **No.** Bans machine interpretation, image analysis and offline use [T20]; also bans caching and use in training or testing AI [T21] |
| **Airbus** (Pléiades Neo) | 0.3 m | Archive or new | About US$22.50/km² archive, US$32.50 new [T22, snippet] | **Not by default** |
| **Other 0.3–0.5 m resellers** | 0.3–0.5 m | Archive or new | US$7–20/km² archive, usually 15–25 km² minimum [T23, undated list] | Ask. Some satellites are Chinese-operated |
| **Vantor** (was Maxar) | 0.3 m images, 3D terrain | Archive or new | No current price found | **Not by default.** An older licence barred machine learning [T24, snippet]. It also sells a rival product |
| **Planet** | About 3 m daily, 0.5 m SkySat (background) | Daily (background) | No price found | Its resold SPOT/Pléiades licence is internal only |

**The licence trap.** The SPOT/Pléiades licence sold by Planet allows internal use and machine-learning training. It bans passing the images, or products still containing them, to anyone else. It also bans using them to extract ground control points [T25]. Putting map tiles on a customer's drone would likely need a special agreement (my reading, not legal advice). Derived feature files with no imagery *might* qualify as freely shareable, but that needs written permission.

**Two gaps in published work:**

- Several strong papers used Google imagery [T5, T16]. **A product cannot copy that setup.**
- UAV-VisLoc and Boson-nighttime are for non-commercial research, and VPAIR is for academic use [T7]. A company needs permission, or its own data.

**Storage is not a problem (est.).** At 0.6 m detail, 100 km² is about 0.8 GB uncompressed; at 0.3 m, about 3.3 GB. Precomputed features can be larger: one method needed 3.5 to 56 GB for 100 km² [T6].

**Accuracy limit.** The map's own error passes straight into the answer. A 6 m map cannot support a 1 m claim.

## 4. Hardware

**Low-cost development module**

| Part | Example | Cost |
|---|---|---|
| Computer | Jetson Orin Nano Super kit. Rose from US$249 to US$399 in July 2026 [T26] | $399 |
| Camera | 2.3 MP global shutter, AR0234 [T27, snippet] | $110 |
| Height sensor | Small laser rangefinder | $50–200 (est.) |
| Storage, power, mount, cables | | $80–120 (est.) |
| Motion sensor | Use the autopilot's own first | $0 |
| **Total** | | **About $640–830 (est.)** |

Expect roughly 150–300 g and 10–20 W (est.). A thermal camera could add US$2,000–4,000 (est., not priced).

**Alternatives**

| Option | Facts | Fit |
|---|---|---|
| **ModalAI VOXL 2 Mini** | 11 g, 0.5–8 W, four camera ports, runs PX4 or ArduPilot [T28]. About US$1,250 board only; vendor says US-assembled and Section 848 compliant [T29, snippet] | Best for US supply rules |
| **Processor-only board**, such as a Raspberry Pi 5 | A fix every few seconds may be enough, but nobody was found testing it | **Cheapest to try**, about $250–350 in total (est.) |

A US$399 finished module already exists for relative positioning (earlier notes). **We cannot win on hardware price (opinion).**

**PX4 and ArduPilot**

- **ArduPilot:** a map position can enter as a second GPS or as a vision position. Both routes have been shown, the second in real flight [T5, T7]. Source switching is manual or by command [T30].
- **PX4 1.18:** accepts up to four outside position sources, horizontal only [T31].
- Two code bases are free to use under the MIT licence: [ngps_flight](https://github.com/snktshrma/ngps_flight), used in real flights, and [GeoAnchor](https://github.com/YusufGUNEL/GeoAnchor), never flown [T7, T32].

**US supply rules**

- Since 22 December 2025, new models of **any foreign-made** drone or key part cannot get FCC approval. This is not limited to China [T33].
- The key-parts list includes **navigation systems, sensors and cameras**, plus linked software. General-purpose parts not designed mainly for drones are outside it [T34].
- Exemptions for Blue UAS parts and parts with at least 65% US content now run to 1 January 2028 [T35].
- Federal buyers face further limits that name navigation modules and onboard processors (earlier notes).
- **Effect (opinion):** prototype on cheap parts, but keep the software portable to a US board.
- **Export rules are unresolved.** US drone rules changed in August 2026 [T36, snippet]. Get advice before sharing code or hardware abroad.

## 5. Knowing when it is wrong

**This is the most important finding.** A stronger matching model made navigation much worse. On three hard flights, RoMa raised apparent matches from 12–42% to 96–100%. It did so by finding matches between **unrelated places**. On one flight it was wrong by 6,250 m on average while answering 95.5% of the time. The weaker model answered on 4.5% of frames, in effect saying "I do not know" [T2].

| Way it goes wrong | Can it notice? |
|---|---|
| Blank or blurred view | Usually. Few or no matches |
| Repeated pattern (fields, dunes, roofs) | Sometimes. Needs several possible positions kept alive |
| Destroyed or rebuilt area | Hard. Old features mislead a single-answer system [T15] |
| Fake or projected scene | Compare with motion sensors. Published attacks exist (earlier notes) |
| Map altered in one area | Compare with movement tracking and a second map |
| **Whole map shifted evenly** | **Not from matching alone.** Needs signed maps, a known start point or another source |
| Slow, steady error in every source | May not be detectable |

No study was found of tampered satellite maps used against drone map matching. That is one search, not proof of absence.

**Confidence figures today are weak**

- One filter's "95%" range held the truth on **fewer than 90%** of frames in nine of ten flights. After correction, it covered 94.8% on flights held out of tuning. Its warning caught 94.8% of errors over 50 m, but **no false-alarm rate was given** [T7]. So about one in 20 large errors still passed.
- A 2022 review calls missing integrity monitoring the main obstacle to safety-critical camera navigation. Neural-network confidence does not yet give a bounded error [T37].
- Honest limits can be too wide to use. A 2026 Stanford and Airbus simulation gave a bound of over **700 m** along the flight path at 2 km from a runway [T38].

**What autopilots do with a bad position**

| Autopilot | Behaviour |
|---|---|
| **ArduPilot** | Rejects sudden jumps, but after about **7 seconds** resets to the GPS position [T39]. A false position sent as GPS may therefore win in the end (my inference). The failsafe needs two of three error measures high for one second, then lands by default |
| **PX4** | Checks an outside position against its own estimate, default three standard deviations [T31, snippet]. The sender supplies its own uncertainty, so an overconfident source is trusted more. Losing position triggers return, then land, then descend [T40] |

In simulation, bad velocity from the camera system triggered the ArduPilot failsafe in 8 of 10 runs. A "declare lost" rule stopped kilometres of false flight, but fired late: errors were already 63 to 808 m, and two flights that would have recovered were landed [T7].

**Is "I do not know" more valuable than accuracy?**

- **Yes, technically (opinion).** Going from 8 m to 5 m rarely changes a mission. Avoiding one hidden 6 km error does.
- **It is more open.** Drone matching papers mostly report averages. One search found no commercial vision-integrity product and no independent test service. ESA-funded and German DLR work is research [T41, snippet].
- **Three limits:**
  1. It only helps if the drone has a safe fallback, such as climb, slow down, return or land.
  2. A system that says "unknown" too often is useless. Availability must be sold with trust.
  3. The basic method is already free.

**Link to idea 3.** Idea 3 checks whether any position can be trusted. Camera positioning is one of its inputs, and the one with the least mature self-check. So build the checker, use free positioning code as the first source under test, and add GPS and other vendors' boxes later.

## 6. What a small team can defend

| Possible edge | Strength | Why |
|---|---|---|
| Matching algorithm | **Weak** | Free models improve every few months |
| Hardware module | **Weak** | Cheap rivals; supply rules add cost |
| PX4 or ArduPilot integration | **Weak to medium** | Useful for entry, easy to copy |
| Hard-condition flight data with clear rights | **Medium** | Public sets are mostly non-commercial. Slow to copy, but large rivals fly more |
| Fault library: old, shifted, altered and wrong maps; fake scenes; blur | **Medium** | Few people collect failures on purpose |
| **Independent error evidence across vendors** | **Strongest, unproven** | Vendors cannot credibly grade themselves. Needs vendor access and a buyer who cares |

Large rivals can add a confidence flag. They cannot easily be neutral (opinion). **No evidence was found here that anyone will pay for that neutrality.**

## 7. Eight-week prototype

**Build:** a small program that takes camera frames, motion data, a map and a claimed position. It returns a position, a 95% error radius, a state (**trusted, degraded or unknown**) and the reason.

**Do not build:** a new matcher, a drone, a custom board or any jamming equipment.

| Weeks | Work | Gate |
|---|---|---|
| **1** | Check data licences. Run both open code bases on public recordings. Freeze measures and test sites | Reproduce one published flight within 25% |
| **2–3** | Build the checker. Tune on some sites, test on others. Add map faults | Beats the open GeoAnchor flag on unseen flights |
| **4** | Bench-test on the small computer. Fly in simulation with ArduPilot | One fix per second or better; correct state changes |
| **5–6** | Record open-area flights: town edge, farmland, forest edge, near water, dusk | About 190 km (roughly 5–6 flight hours) over five or more sites |
| **7** | Freeze the code. Run once on untouched sites | Score against the table below |
| **8** | Repeat failures, write the evidence report, show it to five integrators | Decide |

**Legal and safe flying**

- The normal GPS stays on for the pilot and autopilot. A second accurate GPS log is **ground truth only**. The checker never sees it, and its output does not control the aircraft.
- "GPS lost" is created in software, on recordings or in simulation. **No jamming or spoofing transmissions.** US law bars wilful interference with licensed radio signals and the use of non-compliant devices [T42].
- US commercial flight needs a licensed remote pilot, line of sight and normally a 400 ft (about 120 m) ceiling (background). This prototype therefore **cannot prove high-altitude or long-range performance**.

**Measures and thresholds** (proposed, all est.; set before testing)

| Measure | Pass | Stop or rethink |
|---|---|---|
| True error inside the stated 95% radius, unseen sites | 95% or more overall; 90% or more at the worst site | Under 85% at any site |
| **Dangerous miss:** share of frames over 50 m wrong that still say "trusted" | 1% or less | Over 5%, no better than today's free code |
| Longest single dangerous miss | 5 seconds or less | Over 30 seconds |
| False alarm: error under 25 m but marked "unknown" | 10% or less | Over 25% |
| Time in "trusted", good terrain | 80% or more | Under 50% |
| Typical 95% radius when trusted | 40 m or less | Over 100 m |
| Injected faults caught (wrong area, partly altered map, replayed video) | 95% or more within 10 seconds | Under 80% |
| Pre-flight forecast of where it will work (ranking score, AUC) | 0.85 or more | Under 0.70 |
| Time per fix on the small computer | 1 second or less | Over 3 seconds |

Report the evenly shifted map separately. **Expect it to fail without a signed map or a trusted start point.**

**What this can prove.** Frames close together are not independent. Taking one sample every 100 m, 190 km of flight gives about 1,900 samples. Zero dangerous misses would then show a rate below about **0.16% of all samples** at 95% confidence (est., rule of three). The 1% pass mark above is different: it counts only frames that are truly wrong. Proving it needs about 300 independent wrong cases with no miss, so most must come from injected faults and hard recordings, not normal flights. Safety-critical aviation asks for far smaller rates; the simulation above used a risk budget of one in 100,000 [T38]. **Call the result "measured evidence", never "certified" or "safe".**

**Cost (est., excluding pay)**

| Item | US$ |
|---|---|
| Two computers | 800 |
| Cameras, lenses, rangefinders, mounts | 500 |
| Used or self-built ArduPilot drone, batteries, spares | 2,200 |
| Accurate GPS logger or base | 700 |
| Cloud computing and storage | 500 |
| Free US imagery, plus one 25 km² paid image | 560 |
| Travel, pilot licence, insurance | 1,000 |
| Contingency, about 20% | 1,250 |
| **Total** | **About 7,500** |

A recordings-only version costs about **US$1,000–1,500**. A thermal camera adds about US$2,000–4,000. Commercial data rights or legal advice are extra.

**Skills:** one computer-vision and state-estimation engineer; one drone and embedded engineer who can fly; one security or test engineer for faults, statistics and signed logs. A security team can cover the third role. **The first is the hard hire.**

## 8. Final judgement

- **Weakest link:** false confidence after a wrong or outdated match. Night, forest and changed terrain make it worse.
- **Best technical wedge:** a neutral checker, tested on a rights-cleared library of failures. Start with daytime maps that are old or altered. That needs no costly camera, fits security skills and tests the central risk.
- **Hardest open condition:** continuous night flight over low-feature or changed land. Do not start there.
- **Verdict: go for a two-to-three-week recordings-only test, then decide on flights. No-go as "another GPS-free navigation system".** Confidence: **medium-high** that accuracy is the wrong wedge, **medium** that the checker can beat free code, **low** that anyone will pay for it separately.

**What would change this view:**

- **Better:** two integrators share logs and ask for the same independent report; or the checker cuts dangerous misses fivefold on unseen sites.
- **Worse:** GeoAnchor's simple flag does equally well on our data; or integrators accept each vendor's own confidence figure.

## Not found or not settled

- Any independent side-by-side test of commercial products.
- Real snow, real fog or real smoke results in metres for camera-to-satellite matching.
- A continuous night flight using satellite-map fixes, with independent ground truth.
- Any satellite-imagery licence that expressly allows tiles on customers' drones.
- Current Vantor, Planet and thermal-camera prices.
- Export classification for this software.
- Tests on a processor-only board.
- Buyer willingness to pay. This note did not research it.

## Evidence

All pages accessed 2026-12-22. "Read" means the page or its extracted text was opened, often through a summarising fetch tool; it does not mean every appendix was checked.

| ID | Source and date | Used for | Access |
|---|---|---|---|
| T1 | [Embedded thermal-inertial odometry, arXiv 2603.02114](https://arxiv.org/html/2603.02114v1), 2026-03-02 | 30 m/s flight, 1.00% drift; thermal limits | Read. Preprint |
| T2 | [Knowing When You Do Not Know, arXiv 2612.00042](https://arxiv.org/abs/2612.00042), 2026-11-27 | Ten flights, tails, night, blur, matcher failure | Read in full. Single-author preprint; tuned on the first 20% of each flight, which appears to use reference positions |
| T3 | [Monocular SLAM on high-altitude footage, arXiv 2608.18632](https://arxiv.org/html/2608.18632), 2026-08-24 | Drift of five methods | Read. Preprint |
| T4 | [Visual-inertial odometry at high altitude, Drones 7(1):36](https://mdpi.com/2504-446X/7/1/36), January 2023 | 40–100 m tests | Read. Peer-reviewed |
| T5 | [NGPS, arXiv 2607.18936](https://arxiv.org/html/2607.18936), 2026-07-21 | Real ArduPilot flights, 2.94 m, timing, Google imagery | Read. Page says accepted to IROS 2026 |
| T6 | [LSVL, arXiv 2212.03581](https://ar5iv.labs.arxiv.org/html/2212.03581), 2022-12-07; journal version 2023 | Seasons, map memory, Jetson Nano timing | Read. Peer-reviewed version exists |
| T7 | [GeoAnchor README](https://github.com/YusufGUNEL/GeoAnchor), undated, seen 2026-12-22 | Confidence flag, forest failure, simulation, data licences, MIT licence | Read. Developer's own figures, not peer-reviewed |
| T8 | [AnyVisLoc, arXiv 2503.10692](https://arxiv.org/html/2503.10692v1), March 2025 | Drone-made against satellite map accuracy | Read. Preprint |
| T9 | [SPRIN-D challenge system, arXiv 2510.01348](https://arxiv.org/html/2510.01348v1), October 2025 | Low flight with height map | Read. Team's own report |
| T10 | [Interesting Engineering](https://interestingengineering.com/innovation/drone-fly-hours-without-gps), 2026-11-17 | ScanEagle ocean flight | Read. Vendor and team claim |
| T11 | [UASTHN, arXiv 2502.01035](https://arxiv.org/html/2502.01035), February 2025 | Night thermal, 7 m and 97%; dunes | Read. Preprint |
| T12 | [ScalLoc, arXiv 2610.14866](https://arxiv.org/html/2610.14866), v3 2026-12-07 | Oblique thermal, day and night | Read. Preprint |
| T13 | [OffNadirLoc, arXiv 2607.19951](https://arxiv.org/html/2607.19951), 2026-07-22 | Extreme side-view benchmark | Read. Preprint |
| T14 | [Particle filter and visual odometry, arXiv 1910.12121](https://ar5iv.labs.arxiv.org/html/1910.12121), October 2019 | Old maps, about 30% loss | Read |
| T15 | [Localization Is Sufficient, arXiv 2611.37888](https://arxiv.org/abs/2611.37888), 2026-11-27 | Map change and disaster damage | Main sections read. Image-based simulation; preprint |
| T16 | [SCC-Loc, arXiv 2604.03120](https://arxiv.org/html/2604.03120v1), 2026-04-03 | Thermal, 9.4 m, 14 s per image, Google imagery | Read. Preprint |
| T17 | [Copernicus Sentinel legal notice](https://sentinels.copernicus.eu/documents/247904/690755/Sentinel_Data_Legal_Notice), undated | Sentinel use rights | Read |
| T18 | [Copernicus DEM licence](https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/Data/DEM/resources/license/License-COPDEM-30.pdf), undated | Elevation use rights | Snippet only |
| T19 | [USGS NAIP page](https://www.usgs.gov/centers/eros/science/usgs-eros-archive-aerial-photography-national-agriculture-imagery-program-naip), undated | Resolution, cycle, accuracy, public-domain mark | Read. Public-domain mark is on page media; confirm for the data |
| T20 | [Google Map Tiles policies](https://developers.google.com/maps/documentation/tile/policies), undated | Ban on machine interpretation and offline use | Read |
| T21 | [Google Maps Platform terms](https://cloud.google.com/maps-platform/terms), 2026-08-26 | Caching and AI limits | Read, first part |
| T22 | [SkyWatch catalogue](https://skywatch.com/geospatial-data-providers/airbus/), June 2026 | Pléiades Neo price | Snippet only. The opened page showed no prices |
| T23 | [EOSDA price list](https://eos.com/wp-content/docs/high-resolution-imagery/EOSDA-High-Resolution-Imagery-Price-List-%5BEN%5D.pdf), undated | Reseller prices and minimums | Read |
| T24 | [Maxar/Vricon internal-use licence](https://www.maxar.com/legal/vricon-internal-use-license), undated | Machine-learning ban | Snippet only. Link now redirects; may be out of date |
| T25 | [Planet SPOT/Pléiades licence 2023.1](https://assets.planet.com/docs/Geomatics_EULA_SPOT_PLEIADES_2023.1.pdf), 2023 | Internal use, sharing limits | Read in full. Current Airbus-direct terms not checked |
| T26 | [CNX Software](https://cnx-software.com/2026/07/22/nvidia-increases-the-price-of-jetson-modules-and-devkits-by-up-to-101), 2026-07-22 | Jetson price | Read |
| T27 | [Arducam AR0234](https://www.arducam.com/presale-arducam-2-3mp-ar0234-global-shutter-camera-for-nvidia-jetson-nano-nx.html), undated | Camera price | Snippet only |
| T28 | [VOXL 2 Mini feature matrix](https://docs.modalai.com/voxl2-mini-feature-matrix/), undated | Weight, power, ports | Read. Vendor |
| T29 | [VOXL 2 Mini shop page](https://modalai.com/voxl-2-mini), undated | Price, US assembly | Snippet only. Vendor; page blocked |
| T30 | [ArduPilot EKF sources](https://ardupilot.org/copter/docs/common-ekf-sources.html), undated | Source switching | Read |
| T31 | [PX4 1.18 release notes](https://docs.px4.io/main/en/releases/1.18) and [parameter reference](https://docs.px4.io/main/en/advanced_config/parameter_reference), undated | Four sources; three-standard-deviation check | Notes read in part; the check is snippet only |
| T32 | [ngps_flight](https://github.com/snktshrma/ngps_flight), undated | MIT licence, contents | Read |
| T33 | [FCC announcement DOC-416839A1](https://docs.fcc.gov/public/attachments/DOC-416839A1.pdf), 2025-12-22 | Foreign drones and parts | Read |
| T34 | [Pillsbury summary](https://www.pillsburylaw.com/en/news-and-insights/fcc-categorical-prohibition-foreign-produced-uas-critical-components.html), about January 2026 | Key-parts list, software | Read. Law-firm summary |
| T35 | [FCC fact sheet DOC-423277A1](https://docs.fcc.gov/public/attachments/DOC-423277A1.txt), 2026-07-21 | Exemptions to 2028 | Read |
| T36 | [Federal Register 2026-16628](https://www.federalregister.gov/documents/2026/08/14/2026-16628/streamlining-export-controls-for-drone-exports), 2026-08-14 | Export rule change | Snippet only |
| T37 | [Integrity of Visual Navigation, NAVIGATION 69(2)](https://navi.ion.org/content/69/2/navi.518), June 2022 | Integrity gaps | Read, most of it. Peer-reviewed |
| T38 | [Protection Levels for Vision-Based Pose, arXiv 2608.10023](https://arxiv.org/html/2608.10023), 2026-08-09 | Width of honest bounds | Read. Simulation only |
| T39 | [ArduPilot EKF failsafe](https://ardupilot.org/copter/docs/common-ekf-inav-failsafe.html), undated | Seven-second reset, failsafe | Read |
| T40 | [PX4 safety page](https://docs.px4.io/main/en/config/safety.html), undated | Position-loss actions | Read, relevant section |
| T41 | [ESA NAVISP TOPASE](https://navisp.esa.int/news/article/final-presentation-navisp-el1-073-trusted-pnt-for-unmanned-aerial-systems), 2026-05-13; [DLR](https://www.dlr.de/en/kn/about-us/departments/navigation/ion-gnss-2026/exhibition/navigation-uav-multi-sensor-and-integrity), 2026 | Integrity research | ESA page read, no figures given; DLR snippet only |
| T42 | [47 U.S.C. § 333](https://www.law.cornell.edu/uscode/text/47/333) and [§ 302a](https://www.law.cornell.edu/uscode/text/47/302a), undated | Interference law | Read. Not legal advice |

**Search log:** 25 web searches, the full limit. Not searched: competitors' newest products, buyers, European or Ukrainian flight rules, and thermal-camera prices.
