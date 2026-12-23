# Technical feasibility: can existing sensors prove when and why a leak started?

- **Date:** 2026-12-22
- **Scope:** idea 1's water module (see `POTENTIAL-IDEAS.md` §1)
- **Method:** desk research, about 28 web searches plus page reads. No vendor, carrier or adjuster was contacted, and no device was tested.
- **Source tags:** [T01] etc. refer to the evidence table. **Judgement** means engineering reasoning without a source. **Estimate** means our own arithmetic.

## Verdict

**Not feasible for most claims. Feasible for a narrow subset where water flow was logged.**

- **Cause cannot be proved by any existing sensor alone.** Flow and pressure data can point to a type of leak, such as a burst or a running toilet. They do not identify the failed part. That still needs the part and an inspection (judgement).
- **Onset can be bracketed, not pinpointed, and only when flow or pressure was logged on the pipe that failed.** A leak puck gives the time water reached the puck, which is a latest-possible start.
- **Rough share of today's water claims with adequate data (estimate, low confidence):**

| Segment | Low | Central | High |
|---|---|---|---|
| US apartment buildings | 0.4% | 2% | 8% |
| Builders' risk | 1% | 5% | 16% |
| Commercial buildings | 0.3% | 1.5% | 6% |
| Single-family homes, using utility meter data only | 2% | 7% | 19% |

- **Even in a fully instrumented apartment building, only about a quarter of claims would qualify** (range 10–54%, §5). Many water sources never pass a meter or reach a puck.
- **The useful legal question is narrower than "when did it start?"** Some policies exclude leakage lasting 14 or more days [T01, T02]. Daily or hourly flow data can answer "more or less than 14 days" for a leak large enough to register. This is the best technical opening found.

## 1. What each sensor can prove

"Not found" means no published figure turned up. No independent field data on clock error was found for any product in this table.

| Sensor | What it records and how often | Log, clock and offline facts found | Supports | Does not support |
|---|---|---|---|---|
| **Spot leak puck** | Wet/dry change, plus periodic check-ins. Defaults found: 10 minutes (Milesight), 2 hours (Dragino) [T03, T04] | Milesight stores 2,800 records and resends after an outage, about 19 days at 10-minute intervals. Its stated trigger is 5 mm of water [T03]. Timestamping and clock accuracy not stated | Water present at one spot, and how long it stayed. Regular dry check-ins show the spot was dry until then | When the leak began, where, or why. A slow leak can soak into drywall or run elsewhere first |
| **Rope sensor** | As a puck, along a cable | Specific figures not found | Better coverage of a riser room or pan. Some types locate the wet point (judgement) | Onset. It still records arrival |
| **In-line flow meter or shutoff** (Phyn, Moen Flo, Wint, Eddy) | Flow, pressure, often temperature. Phyn samples pressure and flow at 244 Hz [T05]. What customers can export is far coarser: hourly views (Moen), 5-minute polling (Wint via KODE) [T06, T07, T08] | Moen may still shut off when offline, but alerts are delayed; its page does not say whether readings are kept [T09]. A Beagle executive says 30% of insurer-credited shutoffs are offline [T10] | **Strongest source.** Onset bracket, duration, flow rate and sudden or gradual, for supply-side leaks downstream of the meter | Room, failed part, or any drain, roof or condensate leak |
| **Ultrasonic clamp-on** | Flow velocity from outside the pipe | Floor of about 0.03 ft/s (Flexim); ±0.5% of reading ±0.025 ft/s (Badger TFX-5000) [T11, T12] | Bursts and larger leaks | Small leaks on large pipes. At 0.03 ft/s the floor is about 5 gal/h in a 1-inch pipe and 19 gal/h in a 2-inch pipe (estimate) |
| **Clip-on thermal** (LeakBot) | Pipe and air temperature near the stop tap | Vendor claims 5 ml/minute sensitivity [T13]. Sampling, onset accuracy and independent tests not found | That continuous flow existed on the mains side | Flow volume, location, exact onset |
| **Utility smart meter** | Usually hourly. Neptune reads the register every 15 minutes, logs 96 days of hourly data and supports time sync [T14] | **Best clock and retention case found.** Error size not stated | Onset to about an hour for continuous flow; duration in days; the 14-day question | Leaks below register resolution. Anything in a master-metered building smaller than normal night use |
| **Building submeter** | Often pulse counts. Connected Sensors logs 10-minute totals [T15] | Raw time-series endpoints exist [T16]. Retention not found | As a utility meter, but for one unit or riser if metered separately | Leaks upstream of the submeter |
| **Humidity and temperature** | Periodic readings, often 10 minutes | Included in some pucks | Freeze exposure. Supporting evidence for long dampness | Onset or cause. Cooking, showers and weather also move humidity (judgement) |
| **Thermostat** | Indoor temperature, HVAC runtime | Terms and retention not researched | Heating failure before a freeze burst; whether cooling was running for a condensate leak (judgement) | Pipe temperature in an outside wall, or that a leak occurred |
| **Camera** | Video, often overwritten within weeks (judgement) | Retention not researched | Visible bursts, sprinkler discharge, first visible water | Hidden leaks. Rarely present inside homes |

**Three rules follow (judgement):**

1. **Pucks give a latest-possible start.** The verdict should read "water reached this point at 02:14; the leak began at or before then".
2. **Quiet records matter as much as alarms.** Nightly zero flow followed by a step change is stronger evidence than any alert. It also requires proof that the device was online and healthy.
3. **Check-in gaps set the error.** If the last dry check-in was two hours before the alarm, and the alarm itself was missed, the bracket is at least two hours.

## 2. Matrix by leak source

**Y** = yes, **P** = partly, **N** = no. "With flow" assumes a working meter on that pipe logging at least hourly. "Puck only" assumes a puck nearby. The matrix is judgement, informed by §1 and §3.

| Source | Onset, with flow | Onset, puck only | Sudden vs gradual, with flow | Sudden vs gradual, puck only | Reason |
|---|---|---|---|---|---|
| Supply line burst | Y | P | Y | P | Large step in flow. Water reaches a nearby puck fast. An earlier slow drip can be missed |
| Slab or in-wall pinhole | P | N | P | N | Flow may start below the meter's resolution and grow. Water may never reach a puck |
| Toilet, supply side | Y | P | Y | P | Continuous flow is clear, but a running toilet usually drains harmlessly, so flow alone does not prove damage |
| Toilet overflow, flange or seal | N | P | N | N | Flush volume looks normal; the leak is on the drain side |
| Water heater | P | P | P | P | A tank rupture is clear. A weeping tank is slow and may show only as small refill flow |
| Drain | N | P | N | N | Water has already passed the meter. Leaks only when used |
| HVAC condensate | N | P | N | N | Never passes a water meter. Thermostat runtime can support the story |
| Roof | N | P | N | N | Weather records can support the date of one storm, not a history of seepage |
| Appliance | P | P | P | P | A failed fill hose is clear. A leak during the drain cycle is not |
| Sprinkler | P | P | P | P | Often on a separate, unmetered line. A flow-switch alarm would time a discharge; not researched |
| Freeze burst | Y | P | Y | P | Temperature plus step flow is strong. The pipe may split hours before it thaws and leaks |

**How small a leak hides (estimate).** At 60 psi with a discharge coefficient of 0.6:

- a 1/64-inch hole leaks about 2 gal/h;
- a 1/32-inch hole leaks about 8 gal/h;
- a 1/16-inch hole leaks about 32 gal/h.

Three of the four utilities in the Alliance for Water Efficiency study flag single-family leaks at 7.48 gal/h for 72 hours; Sacramento uses 5 gal/h for 120 hours [T17]. A 1/64-inch pinhole would not trip either rule. In a master-metered building of 200 units averaging 120 gal a day (assumption), average use is 1,000 gal/h, so a 1/32-inch pinhole is under 1% of flow.

## 3. Published accuracy

**Fixture identification**

- The best interval study found covers **one four-person home over four weeks**. Weighted F1 was 0.89 at 1-second data, 0.85 at 5 seconds and 0.73 at 1 minute after retraining. A model trained on 1-second data missed every toilet event at 1 minute [T18].
- No hourly result was found. Existing logs are mostly 5-minute to hourly, so fixture-level cause from them is unproven.
- Phyn describes its fixture labelling as beta and says washing machines and dishwashers are harder to identify [T19].

**Leak classification and dating**

- No published test was found that measured **leak-onset error** or **sudden-versus-gradual accuracy** in a building.
- A 2023 pipeline study classified pinhole leaks with acoustic sensors. It does not transfer directly to buildings [T20].
- Continuous flow does not equal damage. In San Francisco's customer survey (n=2,138), 54% blamed a leaky toilet and 11% irrigation [T17].
- Leaks flagged by the four utilities ran a median of 4–10 days in single-family homes [T17]. Many therefore sit near the 14-day line. These figures depend on each utility's definition of a leak.

**Dating water damage today**

- **Mould:** a J.S. Held mycologist says the age of mould cannot be determined. Growth time can be estimated from colony size, for example about 25 days for a 76 mm *Stachybotrys* colony. The rates come mostly from lab cultures, and no error margin is given [T21].
- **Wood decay:** the same article says months or even years [T21]. In a 2023 Georgia federal case the court accepted an expert who inferred "years" from advanced decay [T22].
- **Rust, staining and mineral deposits:** no validated error rate found.
- **What this means:** today's methods separate days from months. No error figure was found for the 14-day question. That is a real gap, but it also means there is no measured baseline to beat.

**Legal use**

- In *Hicks v. American Integrity* (Florida, 2018) the insurer's expert put a refrigerator line leak at five weeks or more. The court held that losses in the first 13 days were covered, with the insurer to prove later losses were excluded [T02]. The leak reached nearly 1,000 gallons a day, about 42 gal/h, which an hourly meter would have shown clearly (estimate). Insurers have since been advised to reword the exclusion [T23].
- In 2022 Hartford Steam Boiler said it had not yet seen its devices used in claims litigation [T24]. One search found no court case that turned on leak-sensor data.

## 4. Data access

| Source | Access found | History depth | Gap |
|---|---|---|---|
| **SmartRent** | No public API documentation found. The app has a "View Activity" screen [T25] | Not stated | Needs a partner agreement or the operator's export |
| **Kairos** | No public API documentation found | Not found | As above |
| **Brickeye** | No public API documentation found | Not found | As above |
| **Phyn** | No official public API found; hobbyist integrations exist. The app has a Water Log of events [T19] | Event detail only from the feature's launch | No export found; terms not checked |
| **Moen Flo** | **Official download** of consumption, pressure and temperature by location and date range [T06] | Not stated | Interval and file format not stated. Unofficial libraries exist; do not build on them |
| **LeakBot** | Claims Mitigation Report goes to the insurer (water report L36) | Not found | No raw data access found |
| **Wint** | REST integration documented by KODE, including leak type, duration, amount and flow rate [T08] | Depends on what KODE stored | Needs customer credentials. **Wint already labels leak type and duration** |
| **Eddy** | KODE integration with pressure in and out, volume, humidity; 10-minute default [T26] | Historical collection supported | Needs customer credentials |
| **Connected Sensors** | Public API with raw time-series endpoints [T16] | Not found | Best open documentation found |
| **Utility meter** | Green Button Connect covers water at 1-minute to monthly intervals, with customer authorisation that can be revoked [T27] | Not stated. Neptune endpoints hold 96 days [T14] | Count of participating water utilities not found. The account holder must consent |
| **Aggregator example** (Seam) | Events API | 90 days [T28] | Shows how quickly evidence can disappear |

**Practical point (judgement):** onset evidence can expire. A claim reviewed four months after the loss may be past the 90- and 96-day windows above. The service would need a preservation request on day one.

**Vendor terms on use in insurance disputes were not reviewed.** That needs a lawyer's reading of each contract.

## 5. Coverage overlap

### Adoption figures found

- **Apartments:** 57% of owners have smart leak detection in part of their portfolio, and 29% at their largest property. This counts owners, not units; no sample size is given [T29].
- **SmartRent** has 941,977 units (water report L21) against about 23 million US apartments [T30], or about 4%. Not every unit is known to have a leak sensor.
- **Commercial:** "up to 20%" of buildings in North America and Western Europe have leak sensors [T31]. The article does not clearly name the source, and says nothing about coverage within a building.
- **Single-family:** 5% of homeowners own a smart leak or humidity detector [T29].
- **Builders' risk:** no industry-wide figure found.
- **Utility smart meters:** no reliable installed share found.

### Arithmetic

Share with adequate data = has sensor × leak source is one the sensor can see × sensor sees this leak × log is online and retrievable (× puck evidence is enough). **Every input below is an assumption** unless §5 cites a figure near it.

| Path | Low | Central | High |
|---|---|---|---|
| Apartment, puck | 8% × 50% × 30% × 60% × 30% = 0.2% | 15% × 60% × 45% × 70% × 40% = 1.1% | 25% × 70% × 60% × 85% × 50% = 4.5% |
| Apartment, unit or riser flow | 2% × 40% × 30% × 60% = 0.1% | 5% × 50% × 50% × 70% = 0.9% | 10% × 60% × 70% × 85% = 3.6% |
| **Apartment total** | **0.4%** | **2.0%** | **8.0%** |
| **Builders' risk, flow** | 5% × 50% × 50% × 70% = **0.9%** | 15% × 65% × 70% × 80% = **5.5%** | 30% × 75% × 80% × 90% = **16%** |
| **Commercial, any sensor** | 5% × 33% × 30% × 60% = **0.3%** | 12% × 40% × 45% × 70% = **1.5%** | 20% × 55% × 60% × 85% = **5.6%** |
| **Single-family, utility meter** | 20% × 40% × 40% × 50% = **1.6%** | 35% × 50% × 55% × 70% = **6.7%** | 50% × 60% × 70% × 90% = **19%** |

- **Commercial source share:** the low 33% adds toilets 15%, water heaters 11%, tanks 4% and mains 3% from Chubb's list. Roofs are another 15% and sprinklers 14% [T32].
- **Apartment paths are added without removing overlap**, so the totals are slightly high.
- **Fully instrumented apartment building:** setting sensor presence to 100% on both paths gives 10%, 25% and 54%.
- **Most sensitive input:** sensor presence. Doubling it doubles the answer.
- **Selection effect (judgement):** buildings with working sensors probably have fewer large, disputed leaks, so their share of disputed claims may be lower still.

## 6. A sensing-only box and a cheap test

### What the box must add (judgement)

- **Flow or pressure on the pipe that feeds the risk,** not just wetness at a point.
- **A trustworthy clock:** a temperature-compensated clock synced to network time, with every sync logged.
- **Proof of health:** signed check-ins every few minutes, power status, and gaps shown openly.
- **Local storage** for at least 120 days, so the 14-day and 90-day windows are covered.
- **Several wetness points** near likely sources, to turn arrival times into a path.
- **Tamper evidence:** signed, append-only records.

### Rough parts cost

Only the clock, simple flow sensor and Flume prices were checked. The rest are **estimates** for small quantities and exclude labour, enclosure certification and installation.

| Part | Cost |
|---|---|
| Controller with cellular or LoRa radio | US$15–40 |
| Temperature-compensated clock board | US$17.50 [T33] |
| Secure signing chip and flash storage | US$3–8 |
| Pressure transducer | US$15–40 |
| Four wetness probes, two temperature/humidity sensors | US$15–30 |
| Battery, power supply, enclosure | US$20–40 |
| **Total without flow** | **About US$85–175** |
| Flow option: reader strapped to the existing meter | US$269 retail for Flume 2X, which claims 0.01 gal/min depending on the meter [T34] |
| Flow option: industrial clamp-on | Hundreds to thousands of dollars; price not found |

A US$10 hobby flow sensor is unsuitable for small leaks: its range starts at 1 litre a minute, about 16 gal/h, and it needs calibration for better than 10% precision [T35].

### Experiment: three to four weeks, two or three people

**Question:** can commodity logs bracket onset and tell sudden from gradual, without knowing the answer first?

1. **Build** two mock assemblies: a wall with a floor cavity, and a vanity with a toilet supply. Feed them through a residential meter. Use a computer-controlled valve and a scale as ground truth.
2. **Instrument** with two puck brands, one rope, a Flume-type meter reader, a pressure logger and humidity sensors. Buy retail so the logs match what customers have.
3. **Run 60 blinded leaks:** five sources (burst line, pinhole, toilet fill, drain, condensate) at several rates. Include slow leaks that later burst, normal water use as noise, and forced sensor outages.
4. **Run 6–8 slow drips in parallel for 16–21 days,** to test the 14-day question directly.
5. **Have one person control the leaks and another write the verdicts** from exported logs only. Each verdict must give a time bracket, sudden/gradual/cannot tell, and source class.
6. **Downsample the same data** to 1 minute, 10 minutes and hourly, to show what existing feeds would have supported.

**Measure:** how often the true onset falls inside the bracket, bracket width, wrong sudden/gradual calls, and how often the answer is "cannot tell".

**Suggested pass marks (opinion):**

- the true onset is inside the stated bracket in at least 95% of runs that receive a verdict;
- no confident wrong sudden/gradual call. Even zero errors in 60 runs only shows the true rate is probably below about 5%;
- the median bracket is under 2 hours with flow data;
- a verdict is possible for at least half of supply-side runs using hourly data.

**Budget (estimate):** US$1,500–3,000 in parts and devices.

**Limit:** the bench test shows physics, not coverage. The more important test is to **request logs for 20–30 closed water claims** and count how many have any usable data. If fewer than about 3 do, reading existing sensors is not a business in that segment. This needs an insurer, operator or programme MGA to agree.

## 7. Feasible subset

**Feasible now, if logs are preserved:**

1. **Supply-side bursts with flow logged on that line:** supply hoses, fill valves, icemaker lines, freeze bursts and tank ruptures.
2. **Monitored construction sites,** where a flow meter already covers the temporary or riser supply. Best commercial starting point, because one meter covers much of the risk (judgement).
3. **The 14-day question for continuous supply leaks** above roughly 5–8 gal/h, in homes or units with their own hourly meter.
4. **"No leak before this date" findings,** where a healthy meter shows nightly zero flow. The claim must state the smallest leak the meter could see.

**Partly feasible, as supporting evidence only:** a puck beside a fast failure; a freeze backed by temperature data; a condensate leak backed by HVAC runtime.

**Not feasible from existing sensors:** drain, roof, toilet-seal and most condensate leaks; slow in-wall pinholes; small leaks in master-metered buildings; and naming the failed part in any claim.

**Implication for the pitch (opinion):**

- "A signed record of cause and onset from existing sensors" overclaims. "A signed timeline showing what the sensors prove, and what they cannot" is defensible.
- The existing-sensor route looks too thin to carry an apartment-first product. Builders' risk is a better first test. Homeowner utility-meter data is an unplanned but larger pool.
- Wint and LeakBot already hold the best raw data and could issue this record themselves.

## 8. Not found or not checked

- Any published onset-error or sudden-versus-gradual accuracy for building leaks.
- Any error rate for expert dating of water damage.
- Clock drift for any leak sensor; field offline rates other than Beagle's own estimate.
- Installed share of utility smart meters, and of flow monitoring on US construction sites.
- API terms, retention or insurance-use clauses for SmartRent, Kairos, Brickeye, Phyn, LeakBot or Wint.
- Share of water claims disputed over duration.
- The PropertyCasualty360 article on wood decay loaded without its text, and an Aon paper on leak devices could not be opened. Both are worth getting.

## Evidence

All sources were checked on 2026-12-22. "Read" includes pages read through a fetch tool that returns extracts.

| ID | Claim | Source | Source date | Read or snippet; limits |
|---|---|---|---|---|
| T01 | Policy wording excludes seepage "over a period of time greater than 14" days; other forms say weeks, months or years. Dating is "extremely difficult" after the fact | [United Policyholders](https://uphelp.org/claim-guidance-publications/temporal-requirements-for-water-damage-exclusions-in-homeowner-policies) | About 2016–17 | Read in part (keyword extracts). Policyholder-side |
| T02 | *Hicks*: insurer's expert said five weeks or more; first 13 days covered; insurer must prove later losses excluded; nearly 1,000 gallons a day | [FindLaw, No. 5D17-1282](https://caselaw.findlaw.com/fl-district-court-of-appeal/1890216.html) | 2018-02-23 | Read. One Florida appeal district; later treatment not checked |
| T03 | Milesight EM300: 1–1,080 minute reporting, 10 default; 2,800 records; resends after outage; 5 mm trigger | [ThingsBoard](https://thingsboard.io/iot-hub/devices/em300-zld-zone-leak-detection-sensor/); [Milesight](https://www.milesight.com/iot/product/lorawan-sensor/em300-sld-zld) | Undated | Read. Vendor specifications |
| T04 | Dragino leak sensors check in every 2 hours by default | [Dragino](https://docs.dragino.com/docs/LoRaWAN-End-Node/door-water-leak-contact-sensors/lwl03a/) | Undated | Snippet |
| T05 | Phyn samples pressure and flow at 244 Hz | [Phyn](https://phyn.com/pages/data) | Undated | Read. Vendor claim |
| T06 | Moen Flo consumption, pressure and temperature download by date range | [Moen](https://solutions.moen.com/Flo_Smart_Water_Monitor_and_Shutoff/Get_to_know_your_Product/How_To%253A_Download_Consumption%252C_Pressure%252C_and_Temperature_Data_in_user.meetflo.com) | Undated | Read. Interval and depth not stated |
| T07 | Moen portal shows hourly totals for today and the last 24 hours | [Moen](https://solutions.moen.com/Moen_Flo_Shutoff/Get_to_know_your_Product/What_Can_I_Do_in_the_App_vs_user.meetflo.com%3F) | Undated | Snippet; exact page among several Moen results not confirmed |
| T08 | Wint via KODE: REST; 5-minute default polling; leak type, duration, amount, flow rate | [KODE Labs](https://docs.kodelabs.com/products/integrations/leak-detection/wint) | Undated | Read. Third-party documentation |
| T09 | Moen offline: may still shut off; alerts delayed | [Moen](https://solutions.moen.com/Moen_Flo_Shutoff/Get_to_know_your_Product/Is_my_home_protected_while_the_Moen_Flo_Smart_Shutoff_System_is_offline%3F) | Undated | Read. Data buffering not stated |
| T10 | 30% of insurer-credited shutoffs not online | [IA Magazine](https://www.iamagazine.com/?p=32407) | 2026-03-23 | Read. By Beagle's CEO, who sells monitoring. The earlier water report gives 30–50% (L42) |
| T11 | Flexim clamp-on measures down to 0.03 ft/s | [Emerson](https://www.emerson.com/en-us/catalog/flexim-sku-fluxus-wd-stationary-ultrasonic-water-flow-meter) | Undated | Snippet. Vendor claim |
| T12 | Badger TFX-5000: ±0.5% ±0.025 ft/s | [Badger Meter](https://www.badgermeter.com/products/meters/ultrasonic/) | Undated | Snippet |
| T13 | LeakBot "as small as 5ml per minute" | [LeakBot](https://leakbot.io/for-insurers/patented-technology/) | Undated | Read. Vendor claim |
| T14 | Neptune LoRaWAN endpoint: 15-minute register reads; 96 days of hourly data; time sync | [Neptune (PDF)](https://dam.neptunetg.com/m/20a26a20903ba14d/original/PS-ENDPOINT-LoRaWAN-23-010028-05-23.pdf) | 2023-05 (from file name) | Read |
| T15 | Water Monkey reports 10-minute snapshots | [Connected Sensors](https://docs.connectedsensors.com/reference/water-monkey-v4) | Updated 2026-08-10 | Read |
| T16 | Raw time-series endpoints | [Connected Sensors index](https://docs.connectedsensors.com/llms.txt) | Undated | Read (index only) |
| T17 | Four-utility hourly study: leak thresholds; median leak 4–10 days; SFPUC survey 54% toilets, 11% irrigation | [Alliance for Water Efficiency (PDF)](https://allianceforwaterefficiency.org/wp-content/uploads/2023/03/An-Evaluation-of-AMI-Enabled-Proactive-Leak-Notification-Programs.pdf) | 2023-03 (from URL) | Read in part, including Tables 1, 11 and 12 |
| T18 | End-use accuracy by interval | [Heydari, Cominola and Stillwell](https://iopscience.iop.org/article/10.1088/2634-4505/ac8a6b) | 2022-10-07 | Read, except the final pages. One household |
| T19 | Phyn fixture labels in beta; Water Log; event detail only after launch | [Phyn](https://helpcenter.phyn.com/help/what-is-water-use-plus) | Undated | Read |
| T20 | Acoustic pinhole classification in pipelines | [Sensors (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10057666/) | 2023 | Snippet |
| T21 | Mould age cannot be determined; growth-time example; decay takes months or years | [J.S. Held](https://jsheld.com/insights/articles/understanding-indoor-mold-growth-estimating-time-of-mold-growth) | 2024-10-14 | Read. Consultant article |
| T22 | Expert's "years" opinion from decay admitted | [*Amos v. Hodge*, S.D. Ga. (PDF)](https://cases.justia.com/federal/district-courts/georgia/gasdce/5:2022cv00010/86370/41/0.pdf) | 2023-06-15 | Read in part. Home-sale dispute, not an insurance claim |
| T23 | Insurers advised to refine the 14-day exclusion | [Marshall Dennehey](https://marshalldennehey.com/articles/constant-or-repeated-seepage-over-period-14-days-or-more) | Not confirmed | Snippet; page returned 404, and the exact article was not confirmed |
| T24 | HSB had not seen its devices used in claims litigation | [Claims Journal](https://www.claimsjournal.com/news/national/2022/02/08/308536.htm) | 2022-02-08 | Read. Nearly five years old |
| T25 | SmartRent "View Activity" | [SmartRent help](https://intercom.help/public-b34acd/en/articles/10770588-how-do-i-monitor-my-leak-sensor-activity-in-the-smartrent-mobile-app) | Undated | Read |
| T26 | Eddy via KODE: 21 points; 10-minute default | [KODE Labs](https://docs.kodelabs.com/products/integrations/leak-detection/eddy.md) | Undated | Read |
| T27 | Green Button Connect covers water; customer authorisation | [Green Button Alliance](https://www.greenbuttonalliance.org/about-cmd) | Undated | Read |
| T28 | Seam keeps events for 90 days | [Seam](https://www.seam.co/help/how-long-is-event-history-stored-for-devices) | Undated | Read. An older snippet said 30 days |
| T29 | 57% of owners in part of portfolio; 29% at largest property; 5% of single-family homeowners | [Parks Associates and JCI](https://www.parksassociates.com/blogs/ce-pr/parks-associates-and-jci-research-26-of-us-internet-households-have-experienced-water-leak-damage-yet-only-5-use-smart-leak-detection-solutions) | 2026-03-25 | Read. Press release, no sample size |
| T30 | 23 million US apartments | [NMHC](https://www.nmhc.org/research-insight/quick-facts-figures/quick-facts-apartment-stock/) | Undated | Read |
| T31 | Up to 20% of buildings have leak sensors | [Insurance Business](https://www.insurancebusinessmag.com/us/news/risk-management/vacant-properties-and-aging-systems-predict-commercial-water-losses-600126.aspx) | 2026-12-07 | Read. Attribution unclear |
| T32 | Commercial water damage sources | [Chubb](https://www.chubb.com/us-en/businesses/resources/10-most-common-sources-of-commercial-water-damage.html) | 2021-02-09 | Read. No sample or period |
| T33 | Clock board US$17.50 | [Adafruit](https://www.adafruit.com/product/3013) | Undated | Read |
| T34 | Flume 2X US$269; 0.01 gal/min depending on meter | [Flume](https://flumewater.com/product/) | Undated | Read. Vendor claim |
| T35 | Hobby flow sensor US$9.95; 1–30 L/min | [Adafruit](https://www.adafruit.com/product/828) | Undated | Read |
