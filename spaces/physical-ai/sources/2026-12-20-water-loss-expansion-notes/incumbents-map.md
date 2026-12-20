# Working notes: who already sells what in water and leak loss

- **Date:** 2026-12-20
- **Question:** how far can "water and leak loss prevention" expand beyond its original pitch? This note covers one strand: incumbents by segment and by product layer, and whether anyone already sells the full loop "sensor alert → real-or-false verdict → dispatch → claim-ready record".
- **Original pitch:** leak and freeze sensing, automatic shutoff, and an AI triage agent that filters false alarms, dispatches a vendor and writes up the claim, for rental operators with 2k–20k units and their brokers. It was archived with the IoT space under D-002, not killed on evidence ([DISCARDED-IDEAS](../../../../DISCARDED-IDEAS.md), row "Water and leak loss prevention for rental operators").
- **Sibling notes:** [buyers-and-money.md](buyers-and-money.md) covers who pays and loss sizes; [vectors-and-economics.md](vectors-and-economics.md) covers expansion vectors and pricing. Vendors they already document (ProSentry, Stand + Moen, Fireavert, Insight Risk, Asurion) are cited from there rather than re-researched.
- **Method:** desk research only. Four parallel researchers covered: residential hardware and insurer programmes; operator platforms (multifamily, condo, hotel, commercial, construction); post-loss layers (claims documentation, drying, subrogation, referral); and AI maintenance triage and new entrants. I then re-fetched the load-bearing pages myself.
- **Limits:**
  - The shared web-search budget ran out partway through every strand. After a reset I ran 15 targeted follow-up searches and fetches, on Crawford, Hippo, hotels, UK social housing, Sedgwick, sensor evidence in subrogation, AI leak agents, commercial carriers, restoration referral, device verification and drying AI. Items still unchecked are listed in section 8.
  - Almost every results figure is vendor-run or vendor-commissioned. Who measured each one is stated.
- **Labels:**
  - **Read:** a researcher opened the page.
  - **Read, re-checked:** I fetched it again on 2026-12-20 and confirmed the quoted text.
  - **Snippet:** search-result summary only.
  - **Opinion** and **estimate** are marked where used.

## 1. Short answer

- **Crowded layers:**
  - (1) hardware;
  - (6) homeowner insurer programmes;
  - (4) post-loss documentation and AI estimating for restorers.
  - Resident-reported AI maintenance triage, one part of layer 3, is also crowded.
- **White space:**
  - a hardware-neutral verdict on sensor alerts for operators;
  - a claim-ready loss-onset and response record;
  - device-side subrogation evidence.
  - Smaller gaps: a carrier-accepted, sensor-verified drying log; independent outcome measurement; hotels; UK social-housing leak-to-repair.
- **Full loop:** nobody sells all four steps with an automated verdict to operators. Two products touch all four steps, both with humans making the verdict and both sold through insurers:
  - **Crawford & Co "Escape of Water"** (commercial and residential, insurer and TPA channel, since 2019) [I01, I02].
  - **LeakBot** (homeowners via insurers; the verdict is a plumber's pressure test; it outputs a "Claims Mitigation Report") [I03].
  - Everyone else stops at two or three steps (section 4).
- **Most surprising findings (opinion):**
  1. **The closest thing to the full loop is a claims TPA, not a proptech.** Crawford has sold sensor alert → its operations centre → 24/7 mitigation dispatch → IICRC estimate to the carrier → managed repair since 2019. It has a CBRE testimonial, but no 2025–26 news was found [I01, I02, I208].
  2. **Insurers now pay for proven response and working devices, not for owning a device.**
     - Insight Risk halves a builders'-risk water deductible only if alerts are answered in time [I63].
     - Quebec insurers recognise only monitored systems with shutoff [I103].
     - FloProtect pays out against the insurer's report [I25].
     - About 50% of Quebec units were disconnected after 2 years without monitoring; Beagle says 30–50% of devices are offline [I103, I216, I217].
     - A response and uptime record is therefore something insurers already price.
  3. **The post-loss stack is closed to leak sensors.**
     - No leak-sensor vendor is among Verisk's 62 ecosystem partners [I165].
     - The market-leading restoration tool, Encircle, markets against "sensor-only solutions" [I153].
     - Even so, device makers are moving into triage themselves: Resideo L7's AI false-positive filter (2026-11) and Asurion's human-reviewed managed service (2026-09) [I38, I29].

## 2. Layer key

| # | Layer | Short name |
|---|---|---|
| L1 | Sensors and shutoff hardware | Hardware |
| L2 | Flow-signature or whole-building water analytics | Flow analytics |
| L3 | Alert triage, false-alarm filtering and dispatch | Triage/dispatch |
| L4 | Claim documentation and loss evidence | Claim record |
| L5 | Drying and restoration verification | Drying |
| L6 | Insurer programmes (device subsidies, premium or deductible credits, data sharing) | Insurer programme |
| L7 | Subrogation against plumbing and appliance makers | Subrogation |
| L8 | Restoration referral or lead-gen | Referral |

## 3. Segment × layer map

Cells name vendors found. **Gap** means none was found within the search limits. "(human)" means a person, not software, makes the verdict. Section 5 gives evidence IDs per vendor.

| Segment | L1 Hardware | L2 Flow analytics | L3 Triage/dispatch | L4 Claim record | L5 Drying | L6 Insurer programme | L7 Subrogation | L8 Referral |
|---|---|---|---|---|---|---|---|---|
| **Multifamily** | SmartRent; Kairos; ProSentry; Connected Sensors; Fireavert; DOOR (ex-Latch); Alarm.com/PointCentral; RealPage Smart Water (STRATIS); HSB Sensor Solutions; LAIIER; Everon; Resideo L7 (listed for multifamily); Moen Flo; Phyn | WINT; Alert Labs; Kairos meter; Shayp; WaterSignal; DrizzleX (fixture meters, 2026) | Sensor → work order: SmartRent (the resident marks false alarms), RealPage/STRATIS, DOOR. WINT staffed control centre. AI triage of *resident* requests only: AppFolio Realm-X, EliseAI, Property Meld MAX, Yardi, Entrata, RealPage Lumina, Vendoroo, Latchel, Haven (YC W23) | **Gap** for operators. Crawford EoW via insurer (CBRE testimonial) | Restorer tools, segment-neutral (see homeowners row) | HSB habitational (90+ insurers); Travelers 20% off Alert Labs; PointCentral "up to 8%" premium (vendor); Lockton Asset Connect with LAIIER and Watergate (broker channel) | Segment-neutral: Shift, CLARA; law firms (White and Williams) | Alert Labs + First Onsite (Canada, 2022); TPA networks |
| **Single-family rental** | PointCentral (valve and meter auto-shutoff); SmartRent; Moen Flo; Phyn (builders' programme); Resideo | Flume; Phyn; Moen Flo; Hydrific Droplet | Lessen Aiden (34,000+ vendors), Latchel, Vendoroo, Property Meld, Rentvine, Buildium: all start from resident reports. SmartRent work orders | **Gap** | As above | Little found beyond PointCentral's premium claim | As above | Lessen's vendor network (dispatch, not referral). Otherwise **gap** |
| **Condo/HOA** | Kairos; HSB; Watts (Sunset Pointe); Akisens (Quebec); Connected Sensors; ProSentry; FirstService programme partners (unnamed) | Kairos meter; Connected Sensors | Prevcan-accredited monitoring (Quebec; human); FirstService alerts to on-site team (human) | **Gap** | As above | FS Insurance Brokers (FirstService affiliate) programme; Quebec insurers recognise only panel + monitoring + shutoff; HSB US$72k condo case | As above | FirstService owns HOA manager, broker and restorers (Paul Davis, First Onsite); no product link found |
| **Hotels** | HSB (Westfield pilot); WINT; LAIIER; Watergate; Shayp; Smartvatten (NH Hotel Group) [I212]; Connected Sensors [I226]; Chubb StreamLabs [I214] | WINT; Shayp; Smartvatten | WINT control centre. Otherwise **gap** | **Gap** | As above | Westfield + HSB pilot (free install and 2 years' monitoring); HSB US$18k hotel case; Zurich offers Smartvatten (paid pilot with NH, 2023) | As above | **Gap** |
| **Commercial / REIT** | WINT (Empire State Realty Trust); Alert Labs (15,000+ buildings); LAIIER; Watergate; HSB Meshify; Disruptive Technologies | WINT (AI on flow; Boiler Health Analyzer); Alert Labs AlertAQ; Shayp; WaterSignal | WINT control centre and auto-shutoff; Alert Labs 24/7 automated calls; Everon; Crawford EoW (human) | Crawford EoW: IICRC estimate to carrier | As above | HSB; The Hartford (free first year, 2022); Travelers; Chubb guidance; Lockton Asset Connect | Shift's water-subrogation agents (insurer-side) | Crawford Contractor Connection; Sedgwick; Alert Labs + First Onsite |
| **Construction / builders' risk** | Brickeye (4,500+ projects); WINT; LAIIER; Pillar (status unclear) | WINT | Brickeye "24/7 service"; WINT control centre | Brickeye BuildersRiskIQ and "Certificate of Protection" (pre-loss proof); Aviva cites "better claim documentation" | As above | **Densest commercial programmes:** Shepherd (deductibles cut 50%+); Zurich (US$2M vs US$1M); Travelers 10% off Brickeye; Aviva Canada; HSB–WINT warranty up to US$250k; Insight Risk Alert Response Credit; AXA XL | Contractor recovery disputed (sibling note) | **Gap** |
| **Homeowners via insurers** | Moen Flo; Phyn (Protect, Assist, XL); LeakBot; Kangaroo; Roost; Guardian; Resideo L5 and L7; Grohe Sense; Ting (freeze alerts only); ADT; Vivint; Alarm.com; Scout (Bolt); Hydrific; Conservation Labs | Flume; Phyn Assist (AI on 4bn events); Moen Flo; Resideo L7; Hydrific; Conservation Labs (acoustic); AquaShield (YC Spring 2026) | LeakBot (app check, then employee plumber); Asurion LeakProtect ("human review of significant alerts"); Flume (technician call); Resideo L7 (AI false-positive filter, pro portal); Roost and Kangaroo monitoring | LeakBot "Claims Mitigation Report" on carrier dashboard; Roost → Duck Creek incident (2019); FloProtect (needs insurer's loss report). Hippo's Clara AI takes FNOL calls but no sensor link was found | Encircle; DocuSketch; Cotality Mitigate; Verisk Xactimate; Phoenix DryLINK; Dri-Eaz; Dantherm Simplify; Clean Claims; Polygon (also resells WINT) | **Densest layer:** Nationwide (LeakBot, Phyn, Ting); Westfield; Amica (Flume); Liberty Mutual and Farmers (Flo); Stand + Moen; Chubb (Phyn, Asurion, StreamLabs; 3% sensor and up to 8% shutoff credits); Beagle Services (installs and checks device health for Chubb); PURE; Selective; Kin and Hippo (Kangaroo, 2020; Hippo also gave Roost detectors); State Farm (ADT, Ting); HSB → Flume | Shift; CLARA; omni:us; forensic firms (EFI Global, Envista); alarm-contractor liability for failed sensors (IDS) | Vivint referral link (2022); LeakBot's own plumbers; Crawford, Sedgwick, Accuserve networks; Angi/HomeAdvisor leads |
| **UK/EU housing** | LeakBot (UK and Nordics); Watergate (formerly Hero Labs; Sonic valve); Quensus; Grohe Sense; Waterguard (Norway); Enzo (Germany); Shayp (Belgium) | Shayp; Watergate | SmartRent + Hero Labs/Watergate auto work order (2022). Switchee and Aico HomeLINK cover damp and mould only. Buyer signal: Metropolitan Housing Trust tendered "Leak Detection Services" (2026-09) [I224] | **Gap** | Dantherm; Polygon UK (in administration since 2026-12-07) | UK: Admiral, Direct Line, NFU Mutual, Covéa (LeakBot); Zurich UK and Aviva give leak-detection guidance to landlords [I225]. Nordics: Länsförsäkringar (LeakBot, 5–10% off), If, Topdanmark, Alm Brand, Gjensidige, Storebrand, SpareBank 1, LähiTapiola (Grohe). Lockton Asset Connect | **Gap** | LeakBot/HomeServe engineers |

**Reading the map (opinion):**
- Layers 1, 2 and 6 are full in every segment except hotels.
- Layer 3 is split. Software triage exists only for resident messages; sensor alerts get a resident's tap, a rule or a human.
- Layer 4 for operators is empty, apart from Crawford's insurer-sold programme and Brickeye's pre-loss certificate.
- Layers 5, 7 and 8 are segment-neutral, owned by restorers, TPAs and insurer claims units. None takes a leak-sensor feed as input.

## 4. Full-loop check: alert → verdict → dispatch → claim-ready record

| Vendor | Segment and channel | Alert | Verdict (real or false) | Dispatch | Claim-ready record | Evidence |
|---|---|---|---|---|---|---|
| **Crawford & Co, Escape of Water** | Commercial and residential; sold to carriers and corporates; CBRE Property Management testimonial | Yes: "IoT sensors instantly notify policyholder and Crawford". At the 2019 launch, alerts went to Crawford's operations centre, which told the owner "within minutes"; the sensor vendor was not named | Human. In 2019 a Crawford manager said: "We validate that, yes, a claim is going on." A 2019 article says mitigation is sent "if necessary" (snippet). The current page names no verdict step | Yes: "Crawford dispatches mitigation company onsite", 24/7 | Partly: an "IICRC certified specialist provides damage estimate to policyholder and carrier", then managed repair. Claims "93% reduction in water losses", unsourced. No 2025–26 news found, so current scale is unknown | [I01] re-checked; [I02]; [I208] |
| **LeakBot (Ondo)** | Homeowners; insurer-paid, US$5 a house a month | Yes (thermal sensor on mains) | Human: app self-check, then a plumber's pressure test | Yes: LeakBot-employed plumbers, insurer pays | Yes for avoided losses: "Claims Mitigation Report, visible on the carrier's dashboard the same day". Mains side only. No evidence pack found for losses already under way (1,470 of 7,000 repairs in 2025) | [I03] re-checked; [I04] |
| **Asurion LeakProtect** (Phyn hardware) | Homeowners; managed service sold to carriers (Sept 2026) | Yes | Human: "human review of significant alerts" | Plumber network; up to US$500 plumbing discount | Not mentioned (warranty administration only) | [I29] re-checked |
| **WINT** | Commercial, multifamily, hotels, construction; direct, with HSB warranty | Yes | AI on its own flow data, plus a staffed control centre | Auto-shutoff; no outside vendor dispatch described | Incident dashboard only; HSB warranty up to US$250k | [I70–I73] |
| **SmartRent** | Multifamily, SFR; operator | Yes | The resident can "mark the alert as a false alarm"; otherwise none | Automatic work order to in-house technicians | No | [I77] re-checked |
| **Resideo First Alert L7** | Homeowners, also listed for multifamily; via installers | Yes | AI: "filter out false-positive alerts" (own valve only) | Alerts and micro-leak tests go to pros through Resideo One | No | [I38] re-checked |
| **Brickeye** | Construction | Yes | Not described | Not described | Pre-loss mitigation proof (Certificate of Protection), not a post-loss claim file | [I65–I67] |
| **Insight Risk** (MGA) | Builders' risk | Yes; the MGA runs the IoT | Rules | Insured must respond in time | The response time earns the credit | Sibling W22; [I63] |
| **Roost** | Homeowners | Yes | No | No | Alert opened a Duck Creek Claims "incident" (2019) | [I42, I43] |
| **Vivint** | Homeowners | Yes | No | Email link to a cleanup service (2022) | No | [I191] |
| **AI maintenance agents** (AppFolio, EliseAI, Property Meld, Latchel, Vendoroo, Yardi, Entrata, RealPage Lumina, Lessen) | Multifamily, SFR | **No sensor intake found** | AI: emergency vs non-emergency, from resident messages | Yes | Work-order record, not a claim file | [I114–I128] |
| **Beagle Services** | Homeowners; insurer channel (Chubb) | Device-health monitoring ("Watchdog"): offline, power loss, failed actuation test | Device-status verdict, not a leak verdict | Installs devices | Proof that a credited device is online | [I216–I218] |
| *McKinsey scenario (concept)* | Multifamily | An AI agent watches the sensor | Agent finds the unit | Alerts maintenance; smart lock grants access | Not described | [I221]; a hypothetical, not a product |

**Verdict:** no operator-facing product joins a sensor feed, an automated verdict, outside-vendor dispatch and a claim-ready file. McKinsey's 2026 scenario describes the sensor-watching agent as something to come, which fits this. The pieces are spread across firms that do not integrate:
- sensor platforms stop at the work order;
- AI agents only hear residents;
- Crawford and LeakBot close the loop with people, for insurers.

The researchers disagreed on Crawford's verdict step. The current page lists detection, notification, mitigation, estimation and restoration, with no validation step. Only the 2019 article describes human validation.

## 5. Per-layer findings

### L1 Hardware (crowded)
- **Strong:**
  - Homeowners: Moen Flo, Phyn, LeakBot, Flume (no shutoff), Resideo.
  - Operators: SmartRent (941,977 units, per sibling notes), Kairos, ProSentry, Alarm.com/PointCentral.
  - Commercial and construction: WINT, Brickeye, Alert Labs, LAIIER, HSB.
  - UK: Watergate (formerly Hero Labs).
- **Exits and shake-out:**
  - LeakSmart's cloud service reportedly shut down (2024, snippet).
  - StreamLabs is a Chubb subsidiary, per Chubb's pages (snippet). Its "Signal" sensor is pitched to hotels, offices and retail [I214]. One retailer page says the consumer line is discontinued.
  - Pillar's site footer reads "© 2022 Recon Pillar".
  - Alert Labs is now Watsco-owned and focused on commercial buildings.
  - Hero Labs appears to have rebranded as Watergate. I infer this because hero-labs.com now serves Watergate pages with the Sonic valve [I92].
- **Prices:**
  - Flo about US$500–608, or US$745 installed through Farmers [I24, I27].
  - Phyn Protect listed at US$579.99 in the 2026-12-15 archive report [R03].
  - Flume US$269 list [I36].
  - Kangaroo US$169 kit plus US$99 a year [I44].
  - Guardian US$249 or US$399, no fees [I48].
  - Hydrific Droplet about US$185–249 [I51].
  - Conservation Labs US$129 plus US$36 a sensor a year [I147].
  - ProSentry US$1 a sensor a month (sibling W29).
  - Operator hardware US$100–250 a unit for point sensors and US$500–2,000 for flow plus shutoff (sibling W30).
- **AI shipped 2025–26:**
  - Resideo L7 (2026-11-30): AI false-positive filter and micro-leak detection to four drops an hour [I38].
  - Phyn Assist (2026-09): trained on 4bn water events; no accuracy published [I28].
  - Hydrific fixture-level detection (2025 app update).
  - Elsewhere "AI" means pattern learning, as in Flo's CES 2024 claim [I24].

### L2 Flow analytics (crowded in commercial; consumer devices in homes)
- **Strong:** WINT (about 600 enterprise customers; US$36M Series D 2026-09-09), Alert Labs, Shayp, WaterSignal, Flume, Phyn, Moen Flo.
- **New entrants:** DrizzleX (fixture meters, US$6.8M Series A-2, 2026-10-21), AquaShield (YC Spring 2026), Conservation Labs (US$7.5M A, 2024), HULO (utility networks).
- **AI shipped:**
  - WINT Boiler Health Analyzer (late 2025) and AI Water Insights [I70].
  - Alert Labs AlertAQ: a per-building water profile [I47].
- **Results (vendor):**
  - WINT: 1,300+ incidents prevented in 2025 (about US$100M); 20–25% water savings [I70, I72].
  - Shayp: 22% consumption cut [I57].
  - Alert Labs: US$150M saved across 15,000 buildings; 56% of floods after hours [I47].

### L3 Triage, false-alarm filtering and dispatch (split)
- **Sensor side:** verdicts come from residents (SmartRent), fixed or "dynamic" thresholds (LAIIER), severity context (Kairos), human reviewers (Asurion, Crawford, Flume technician calls, Prevcan monitoring centres) or the vendor's own model on its own device (WINT, Resideo L7).
  - Kairos: "severity context" before "dispatching your busy team" [I80].
  - ProSentry claims zero false alarms in 3,610 leaks; Fireavert logged 5,251 leaks at 25 properties, some false (sibling W28, W30).
- **Resident side (crowded, AI shipped 2024–26):**
  - AppFolio Realm-X Maintenance Performer [I123].
  - Property Meld MAX, from Mezo (bought 2025-01-14): says 40% of resident "emergencies" are not; 24-hour completion 12.5% → 23.75%; cost a repair US$394 → US$320 [I118, I119].
  - EliseAI: emergency calls −26% at Student Quarters [I120].
  - Latchel (vendor): 80% of work orders handled by AI; 48% of emergencies de-escalated [I114].
  - Yardi Virtuoso agents (2025-09-11, snippet) [I124].
  - Entrata Maintenance AI (2025-06-11) [I125].
  - RealPage Lumina Facilities Agent [I126].
  - Rentvine AI triage (2026-07) [I127].
  - Vendoroo, about US$3–8.50 a door (snippet) [I115, I116].
  - Lessen Aiden [I122]; Haven (YC W23) [I135].
  - Frontdesk tells an active leak from a slow drain on a phone call (snippet) [I129].
  - **None ingests sensor alerts.**
- **SmartRent's 2025 AI** (SMRT IQ, a chat over device data) is not applied to alert triage [I75].

### L4 Claim documentation and loss evidence (crowded for restorers; empty for operators)
- **Strong:** Verisk Xactimate (the format everyone exports to), Encircle (3,000+ shops), DocuSketch (1M+ claims; 8 of the 10 largest restoration franchises), Cotality Mitigate, Elara Spatial (hosta.ai redirects there), Hover, Matterport, CompanyCam, Clean Claims, Albi (YC).
- **AI shipped 2025–26:**
  - Encircle Scope: S500-cited mitigation scope to Xactimate; reads meter photos [I150, I151].
  - DocuSketch 360AI (beta 2026-03) and Estimate Grader (2025-07) [I155, I156].
  - Verisk XactAI bundle and XactRebuild (brochure 2026-10) [I164].
  - Clean Claims OCR readings and Instant ESX (2026-03) [I172].
  - LEVLR estimate comparison (2025-04) [I174].
  - Insurer FNOL agents: Five Sigma Clive [I132]. Hippo's Clara completed 81% of attempted FNOL calls without a person in August 2026, by Hippo's own measure (snippet) [I131, I211]. No link from sensors to FNOL was found at either.
- **Prices:**
  - Encircle US$285 a month for field documentation; US$583 with Scope [I152].
  - DocuSketch US$379–1,095 a month [I159].
  - Matterport sketch from US$30 [I168].
  - Clean Claims from US$1,000 a month (a rival's claim) [I153].
- **Results (vendor):**
  - Encircle: 90–95% scope completeness; 10% fewer carrier disputes [I150, I151].
  - Elara: 40%+ faster first notice of loss to first payment [I166].
- **Pre-loss proof:**
  - Brickeye's Certificate of Protection [I66].
  - LeakBot's Claims Mitigation Report [I03].
- **No leak-sensor vendor is in Verisk's partner ecosystem.** Phoenix DryLINK is the only sensor source listed, and it covers drying equipment, not leaks [I165, re-checked].

### L5 Drying verification (equipment makers; no AI prediction)
- **Strong:** Phoenix DryLINK (in the Xactware ecosystem; reports into Cotality Restoration Manager), Dri-Eaz Command Hub, Dantherm Simplify, Clean Claims sensor kit, Polygon (PolyWise; UK arm in administration 2026-12-07).
- **AI:** only photo-OCR of meter readings (Encircle, Clean Claims). **No AI drying-time prediction found.**
- **Pressure that makes logs valuable:**
  - Sedgwick bill review: 21% average leakage per mitigation invoice [I186].
  - Desk reviews: about 40% average cut (snippet) [I188].
  - Verisk: 20–27% cut in inflated commercial bills [I189].
  - R&R (2026-07): flat or incomplete logs lead reviewers to "cut the days" [I184].
- **Headwind for Damp Log:** Encircle's comparison page says it avoids "sensor-only solutions — with devices that disconnect, high deployment costs, and extra site visits" [I153, re-checked]. I found no carrier rule that accepts remote drying logs.
- **Tailwind (forecast, not fact):** the Restoration Industry Association's 2026 trends post expects carriers to accept "sensor-backed, model-explained drying logs", and "weather-aware drying autopilots" [I222, snippet]. A Cleanfax piece also describes predictive drying as the next step, not a shipped product [I223, snippet].
- **Leak detection meets drying:** Polygon agreed to "sell, distribute and support" WINT and to merge WINT data into its platform (2024-11-29). Alerts do not trigger Polygon crews [I210]. This is the only leak-AI-to-drying-firm link found, and Polygon UK is now in administration.

### L6 Insurer programmes (the densest layer in homeowners and construction)
- **Homeowners:**
  - Nationwide: LeakBot free in 16 states in 2024, plus 10 more in Nov 2025 (snippet); Phyn 15% for new high-value homes [I09, I10, I30].
  - Westfield LeakBot: 5,000+ enrolled [I11].
  - Amica: free Flume plus 3 years' monitoring in CA, CT and RI [I34].
  - Liberty Mutual and Farmers with Flo [I21, I27].
  - Stand + Moen: under US$25 a month on a 36-month contract (sibling W24).
  - Chubb: Phyn 15% and Asurion [I31, I32].
  - PURE, Selective, Hanover and Indiana Farm Bureau with LeakBot.
  - Kin and Hippo with Kangaroo (2020; current status unverified) [I45, I46].
  - State Farm: ADT discounts, but no premium credit for water-only monitoring (snippet) [I40].
  - HSB refers carriers to Flume [I37].
  - Bolt with Scout white-label kits [I54].
  - Chubb: 3% credit for sensors and up to 8% for shutoff devices (snippet) [I214].
  - Hippo gave new policyholders a free Roost detector (undated snippet) [I211].
  - **Device verification is its own niche.** Beagle Services installs shutoff devices for Chubb and monitors their health ("Watchdog"). Beagle's CEO estimates 30% of insurer-credited shutoff devices are offline; its podcast puts it at 30–50%. These are vendor estimates. One carrier asked for a photo and a paid invoice before giving the credit [I216–I218]. This matches Quebec's roughly 50% disconnection rate [I103].
- **Commercial:**
  - HSB Sensor Solutions through 90+ insurers [I97].
  - The Hartford: free first year for Class A/B offices, education and hospitals (2022) [I101].
  - Westfield + HSB pilot (2025-07) [I100].
  - Zurich offers Smartvatten (Finland, whole-building water data) to customers. A paid pilot with NH Hotel Group was announced on 2023-09-29, with no results reported [I212].
  - Arch publishes a commercial leak-sensor bulletin; it gives no credit terms [I213].
  - Travelers: 20% off Alert Labs hardware; 10% off a Brickeye first-year subscription [I68, I69].
  - Lockton Asset Connect with LAIIER and Watergate (2026-10) [I90].
- **Construction:**
  - Shepherd: 50%+ off deductibles [I60].
  - Zurich: US$2M vs US$1M deductible example [I60].
  - Allianz: estimates adoption near 50% on large projects [I60].
  - Insight Risk Alert Response Credit [I63].
  - HSB–WINT warranty up to US$250k [I71].
- **Condo:**
  - FirstService broker programme [I104, re-checked].
  - Quebec insurers recognise only systems with panel, monitoring and shutoff [I103].
- **UK and Nordics:** LeakBot through Admiral, Direct Line, NFU Mutual, Covéa and Länsförsäkringar; Norwegian insurers give up to 10% off or waive the deductible (snippet) [I12, I13, I16–I18, I53].
- **Published results (who measured them):**
  - LeakBot:
    - 60% fewer mains-water claims against an "actuarially constructed control" after three months, over 366,000 device-exposure years. Co-authored by Ondo and Matteo Carbone (IoT Insurance Observatory) [I03, re-checked].
    - US$25M+ of US claims savings identified in 2025 [I03].
    - 70% lower cost and 39% lower frequency (UK), from Consumer Intelligence research LeakBot commissioned [I06].
    - Länsförsäkringar: 40% lower average claims cost [I06].
    - LeakBot's own 60/40 split of mains-side versus drain-side losses implies about 36% overall, matching the earlier critique [R05].
  - Flo: 96% fewer water claims and 72% lower severity, from a 2020 LexisNexis correlation study of 2,306 homes done with Flo [I19]. Also 81% / 85% from a Moen white paper with an unnamed national insurer (gated) [I22, I23].
  - Phyn: 99% lower chance of a claim, from its own study of 13,500 homes [I30].
  - Flume: 70% (its own surveys); 60% / 24% (an unnamed carrier study); "up to 80%" (Amica release, 2024) [I34–I36].
  - LähiTapiola with Grohe: 70% lower water-damage cost (snippet) [I52].
  - WINT: 73% fewer claims and 90% lower payouts, from a Munich Re study with no sample published [I71, re-checked].
  - SmartRent at Centerspace: about 50% lower water-damage losses on 23 of 55 properties, from Centerspace's data published by SmartRent [I76].
  - Quebec (Akisens data via the association): US$31.8M of claims across about 5,000 units in the 3 years before installation and none reported in the 3 years after. About 50% of units were disconnected within 2 years where there was no monitoring [I103].
  - Nationwide LeakBot early results: 90 leaks, 16 "significant", NPS +87 [I09].
  - **No independent outcome study was found.**

### L7 Subrogation (insurer-side AI; no device evidence)
- **Strong:**
  - Shift Technology: Shift Subrogation (about 2025-04) and a water-subrogation white paper (2026-10-26). It describes AI agents that draft spoliation notices and demand packages and claims "50% to 80%" efficiency gains [I198, re-checked; I199].
  - CLARA subrogation flagging (2025-05) [I200]; omni:us [I201].
  - Forensic firms: EFI Global (Sedgwick), Envista [I206, I207].
  - Law firms such as White and Williams pursue makers of supply lines, valves, dishwashers and washing machines, with listed matters of US$100k–2.4M [I204].
- **All of them work from claim notes after the loss.** None captures the failed part, its serial or date code, or the failure time at the device.
- **No published water-claim recovery rate was found.** Industry figures (about 15% of claims with a missed recovery; US$15–20B a year) are recycled trade estimates [I205; sibling W12].
- Practitioners report evidence thrown away ("Nobody told us to keep it. We just trashed it.") [I203].
- **Sensor logs as evidence:**
  - An Insurance Journal piece (2022) suggests sensor logs could rebut damage-age claims [I219, snippet].
  - Verisk says connected-device data helps claims staff judge severity and duration and route claims [I220, snippet].
  - No case was found where sensor logs carried a subrogation recovery.
- **New subrogation target:** when a sensor fails, IDS (2026-02-25, sponsored) puts the duty on the alarm contractor to design, install, program and monitor it. It names central-station records and "log-only" data as evidence [I209].

### L8 Restoration referral and lead-gen (TPA-owned)
- **Strong:**
  - Crawford Contractor Connection: 5,000 contractors; 500k assignments a year [I190].
  - Sedgwick: 2,000+ locations [I187].
  - Accuserve (Code Blue, MADSKY, AccuWin).
  - Franchises: Servpro (2,300+), Paul Davis and First Onsite (FirstService), BELFOR, PuroClean.
  - Alacrity sold its managed-repair arm (2026-01, snippet) [I194].
- **Device-to-restorer links are rare and old:** Alert Labs + First Onsite (2022), Vivint's referral link (2022), Crawford EoW, WINT via Polygon (2024, distribution only) [I93, I191, I01, I210].
- **Trade-to-restorer referral apps:** Neighborly's plumbers (Mr. Rooter) refer water damage to Rainbow Restoration through TradeEngage "within 30 seconds" (2026-02, snippet) [I215]. It is triggered by a person, not a sensor.
- **Lead prices:** US$275–700+ per restoration lead; shared US$35–90, exclusive US$150–500 (contractor-marketing sites, snippet) [I195].
- **Regulatory risk:** Utah warns about plumber referral fees reaching US$1,000 (snippet) [I197].
- **AI:** call answering only (Dialzara from US$29 a month, Avoca, Retell).

## 6. Per-vendor notes (alphabetical, compact)

- **Alarm.com / PointCentral:**
  - Smart Water Valve+Meter with rule-based main shutoff, sold through dealers. Claims "up to 8%" premium savings.
  - No AI verdict and no confirmed automatic work order [I83].
- **Beagle Services:**
  - Installs water shutoff devices for insurers, including Chubb (flyer), and monitors whether credited devices stay online ("Watchdog").
  - Estimates that 30–50% of devices are offline (vendor estimate) [I216–I218].
  - A possible partner or rival for any "verified device" record.
- **Albi (YC S22):** restoration CRM; Series B 2025-08; bought Oak Estimates (2026-06). AI estimating is planned, not shipped [I170, I171].
- **Alert Labs:**
  - Watsco-owned and commercial-focused: AlertAQ AI per-building profile, 24/7 automated calls, Travelers 20% discount.
  - First Onsite restoration partnership (2022). Claims US$150M saved [I47, I69, I93, I94].
- **Asurion LeakProtect (2026-09-29):**
  - Three tiers for carriers on Phyn hardware.
  - Includes plumber installation, 24/7 monitoring, "human review of significant alerts" and up to US$500 in plumbing discounts.
  - No price, results or claim record published [I29].
- **Brickeye:**
  - Construction sensors and shutoff, "24/7 service", BuildersRiskIQ, Certificate of Protection.
  - 4,500+ projects; US$10M Series B (2026-01).
  - Insurer ties: Shepherd, Travelers and Aviva. "AI-native" branding with no named feature [I60, I61, I65–I68].
- **Connected Sensors:** multifamily flow, leak and shutoff with "AI" anomaly detection; claims US$1.2M in claims avoided [I95, I96].
- **Cotality (formerly CoreLogic):** Mitigate (2024) does AI photo tagging, LiDAR and flags S500 gaps. "Aly Scope" is unverified. No public price [I160–I163].
- **Crawford & Co:**
  - Escape of Water: alert → mitigation dispatch → IICRC estimate → managed repair. Crawford also runs Contractor Connection.
  - It is closest to the full loop, but sold to insurers and corporates, not to operators directly [I01, I02, I190].
- **DocuSketch:** 360° capture to ESX; 360AI (2026); Estimate Grader; integrated with Verisk; US$379–1,095 a month [I155–I159].
- **DOOR (formerly Latch):** leak sensor; sensor critical alerts can go "directly into a work order" (snippet) [I84, I85].
- **Encircle:**
  - Field documentation, Hydro and Scope AI; 3,000+ shops; Tramex meter integration (2025).
  - Markets against sensor-only drying tools [I150–I154].
- **FirstService:**
  - FirstService Residential manages HOAs. Its affiliate FS Insurance Brokers runs a water-detection programme (alerts, optional shutoff, unnamed partners).
  - FirstService Brands also owns Paul Davis and First Onsite; restoration revenue fell 4% in 2025 (snippet) [I104, I192].
- **Flume:** meter strap-on; AI anomaly detection plus a technician call; Amica, HSB and utility programmes. No shutoff [I34–I37].
- **HSB (Munich Re):**
  - Sensor Solutions through 90+ insurers: apartments, condos, hotels; Meshify Defender Slim on Amazon Sidewalk (2025).
  - Backs WINT's warranty. Its alerts go to customer staff, with no dispatch [I97–I100].
- **Kairos:**
  - Sensors, tape sensors, MOSES meter with shutoff, severity context, Engrain map integration.
  - Vendor claims: 10k+ units; US$9M+ prevented; "0 customers… filed insurance claims post install". No 24/7 monitoring or claim record found [I80–I82].
- **Kangaroo / Roost / Guardian:**
  - Consumer kits with insurer deals that are mostly 2017–2020.
  - Roost's 2019 Duck Creek link is the only alert-to-claims-system integration found [I42–I45, I48].
- **LAIIER:**
  - Peel-and-stick 12-zone sensor tape with "dynamic thresholds"; US$4M seed extension (2025).
  - In Lockton Asset Connect (2026-10) [I88–I90].
- **LeakBot (Ondo):**
  - US$5 a house a month to carriers, with employee plumbers and a Claims Mitigation Report.
  - Partners across the US, UK and Nordics. Mains side only [I03–I18].
- **Moen Flo:**
  - Valve with pressure and flow sensing; open insurer partner programme (2025); Liberty Mutual, Farmers, Stand.
  - FloProtect reimburses deductibles up to US$5,000 against the insurer's loss report [I19–I27].
- **Phyn:** Protect, Assist and XL; builders' programme (manufactured by Badger Meter); Nationwide, Chubb; powers Asurion [I28, I30, I86].
- **Resideo:** First Alert L7 (2026-11-30) has an AI false-positive filter, auto-shutoff, the Resideo One pro portal, and was "designed with insurers"; no price [I38, I87].
- **Shift Technology:** subrogation AI, including water-specific agents (white paper 2026-10-26) [I198, I199].
- **Smartvatten (Finland):**
  - "Unified Water Data as a service": consumption monitoring for buildings and units, with unusual-use flags.
  - Zurich offers it to customers; NH Hotel Group pilot (2023) [I212].
- **SmartRent:**
  - 1M+ leak alerts in 2025 and "US$30–50M" of damage avoided (vendor; method not stated).
  - Resident false-alarm mark, then an automatic work order. SMRT IQ AI is not used for alerts. CEO change in 2025-06 [I75–I79].
- **Watergate (formerly Hero Labs, inferred):**
  - UK Sonic valve; Greystar client; £1.7M angel round (2025); Lockton partner.
  - Integrated with SmartRent in 2022 under the Hero Labs name [I79, I90–I92].
- **WINT:**
  - AI flow model, auto-shutoff, staffed control centre; HSB warranty up to US$250k.
  - Munich Re study: 73% fewer claims and 90% lower payouts. US$36M Series D (2026-09). No outside dispatch or claim file [I70–I74].
- **Insurer-side and other names checked:**
  - ProSentry, Fireavert and Stand: see the sibling notes.
  - AppFolio, EliseAI, Property Meld, Latchel, Vendoroo, Yardi, Entrata, RealPage, Lessen: AI triage of resident messages only (section 5, L3).

**Start-ups found, 2023–2026, water-relevant:**
- AquaShield (YC Spring 2026): leak detection in consumption data [I134].
- DrizzleX (2026 Series A-2) [I146].
- Enzo (Germany; €4M seed extension; insurer partnerships) [I145].
- Conservation Labs [I147].
- Quensus (UK; claims more than 80% fewer claims) [I149].
- HULO (Netherlands; utility networks) [I148].
- Brickwise (YC Fall 2025) and Wayline (YC S25): AI property managers with no sensors [I136, I137].
- Hesper AI, Avallon and ClaimSorted: insurer claims agents with no sensors [I140–I142].
- None does sensor-fed triage plus a claim record.

## 7. White space (opinion)

1. **A hardware-neutral verdict on sensor alerts for operators.**
   - Sensor platforms stop at the work order (SmartRent, RealPage, DOOR).
   - AI maintenance agents only hear residents.
   - Device makers filter only their own alerts (Resideo L7, WINT).
   - Nobody scores mixed-fleet alerts (SmartRent + Kairos + HSB + Flo) as real, false or sensor fault, and routes them to outside vendors.
   - **Risk:** SmartRent or AppFolio could join the two halves quickly.
2. **A claim-ready loss-onset and response record for operators and brokers.**
   - What the record would hold: alert time, flow volume, shutoff time, response log, photos, failed part.
   - Insurers already price the *response*, not the device: Insight Risk's credit, Quebec's monitoring rule, FloProtect's paperwork.
   - No leak-sensor feed reaches Xactimate, Encircle, DocuSketch or Cotality.
   - Lockton's Asset Connect (2026-10) shows brokers are starting to organise this channel.
3. **Device-side subrogation evidence.**
   - Subrogation AI (Shift, CLARA) starts from claim notes.
   - Nobody captures failure time and the failed part's identity at the device, or prompts preservation before the part is thrown away.
   - No published water recovery rate exists, so the size is unproven.
4. **Smaller gaps:**
   - A carrier-accepted, sensor-verified drying log. No carrier rule was found, Encircle markets against sensors, and the RIA forecasts carrier acceptance.
   - Independent outcome measurement: every figure is vendor-run or commissioned.
   - Device-uptime proof across vendors: Beagle does it for its own installs, and 30–50% of devices are said to be offline.
   - Hotels: no specialist leader; Zurich–Smartvatten and HSB pilots only.
   - UK social-housing leak-to-repair: Switchee and Aico cover damp only.
   - Drain-side and appliance losses: about 40% of losses, outside LeakBot's mains-side coverage.

## 8. Not verified

- **Vendors:**
  - Quext, Notion (Comcast), Kontrol, Pani, Interface Systems.
  - Moen Flo multi-property product; Resideo L5 price; StreamLabs consumer status.
  - Hippo's current sensor kit and its Clara FNOL agent (snippet only).
  - Whether SERVPRO, ServiceMaster or Paul Davis have leak-sensor referral deals (none found in one search).
  - Plnar; BELFOR, PuroClean, BluSky and Rainbow programmes; Rimkus, SEA and Exponent water practices.
  - ResMan's own AI.
- **Insurer programmes:**
  - Zurich, FM, AXA XL and Liberty Mutual commercial programme terms.
  - Allstate, Plymouth Rock, Lemonade, Travelers residential and USAA terms.
  - Current Aviva, LV= and AXA UK programmes.
- **Integrations and scale:** Procore integrations; Crawford EoW's current scale and pricing.
- **Facts I could not confirm:**
  - The Hosta → Elara Spatial rebrand (inferred from a redirect).
  - The Hero Labs → Watergate rebrand (inferred from the site).
  - The Alert Labs acquisition date.
  - Kairos funding.

## 9. Evidence

All rows were checked on 2026-12-20. "Read" means a researcher opened the page; "re-checked" means I fetched it again myself.

### Repo sources

| ID | Claim | Link | Source date | Basis |
|---|---|---|---|---|
| R01 | Original pitch, stated risks, archived by D-002 | [DISCARDED-IDEAS](../../../../DISCARDED-IDEAS.md) | 2026-12-20 | Read |
| R02 | Recommended segment; Flo/LexisNexis 96% judged "unverifiable"; homeowners water claims US$17,240 | [Validated domain evaluation](../../../../archive/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md) | 2026-12-16 | Read |
| R03 | SmartRent leak work orders; Phyn Protect US$579.99; LeakBot insurer model | [Competitive landscape](../../../../archive/iot-smart-homes/reports/2026-12-15-competitive-landscape.md) | 2026-12-15 | Read |
| R04 | Damp Log ranked #1; Dantherm and Encircle adjacent | [Viability and cap ranking](../../reports/2026-12-17-viability-and-cap-ranking.md) | 2026-12-17 | Read |
| R05 | LeakBot about 60% vendor vs about 36% overall recomputed | [Kev edge decision models](../../reports/2026-12-19-kev-edge-decision-models.md) (E38) | 2026-12-19 | Read |

### Web sources

| ID | Claim | URL | Source date | Basis |
|---|---|---|---|---|
| I01 | Crawford EoW steps: sensors notify policyholder and Crawford; dispatch; IICRC estimate to carrier; CBRE testimonial; "93%" unsourced | https://crawco.com/innovation/escape-of-water | Undated (©2026) | Read, re-checked |
| I02 | Crawford validates alerts; replaces FNOL; launched 2019 | https://www.businessinsurance.com/Business-Insurance-2019-Innovation-Awards-Crawford-&-Co-Escape-of-Water/ | 2019-09-13 | Read |
| I03 | LeakBot: 60% mains-water frequency cut; 366k exposure-years; Carbone co-author; US$25M+ savings 2025; Claims Mitigation Report same day | https://leakbot.io/resources/whitepaper-2026/ | Undated (©2026) | Read, re-checked |
| I04 | LeakBot: US$5/house/month; 7,000 repairs in 2025, 1,470 with damage (sponsored) | https://www.insurancethoughtleadership.com/index%2Ephp/iot/water-loss-prevention-program-truly-works | 2026-09-18 | Read |
| I05 | LeakBot ROI framing (sponsored) | https://www.insurancethoughtleadership.com/lets-get-real-about-non-weather-water-loss | 2026-08-21 | Read |
| I06 | LeakBot 70/39/50/44% (Consumer Intelligence, commissioned); Länsförsäkringar 40% | https://leakbot.io/us/for-insurers/success-stories/ | Undated | Read |
| I07 | LeakBot employee plumbers; partner list | https://leakbot.io/ | Undated | Read |
| I08 | LeakBot repair flow | https://leakbot.io/us/for-homeowners/repair-service/ | Undated | Read |
| I09 | Nationwide–LeakBot: 16 states; 90 leaks, 16 significant; NPS +87 | https://news.nationwide.com/nationwide-leakbot-expand-partnership/ | 2024-11-12 | Read |
| I10 | Nationwide: US$250 parts cap; +10 states Nov 2025 | https://www.nationwide.com/agents/smart-home/ ; https://marketscreener.com/quote/stock/ONDO-INSURTECH-PLC-125228602/news/Ondo-InsurTech-plc-Announces-New-Partnership-with-Nationwide-to-Offer-the-Leakbot-Device-to-U-S-Hom-45383113 | 2025 | Snippet |
| I11 | Westfield LeakBot: 5,000+ enrolled | https://www.insurancethoughtleadership.com/index%2Ephp/reactive-proactive-how-westfield-helping-homeowners-prevent-catastrophic-losses-they-occur | 2026-08-27 | Read |
| I12 | Admiral 20,000-customer LeakBot pilot | https://www.insurancetimes.co.uk/news/ondo-pilots-leakbot-project-with-20000-admiral-platinum-policyholders/1441791.article | 2022-07-18 | Read |
| I13 | Covéa: free engineer visits; 50% of homes had minor leaks | https://www.coveainsurance.co.uk/brokers/broker-news/leakbot-the-story-so-far/ | Undated (2017 trial) | Read |
| I14 | Sceptical quotes (AXA, Sedgwick, LexisNexis staff) | https://www.postonline.co.uk/node/4276141 | 2019-07-29 | Read |
| I15 | Ecclesiastical trial; earlier UK partners | https://www.insurancetimes.co.uk/news/ecclesiastical-rolls-out-leakbot-trials-with-brokers/1429352.article | 2019-01-28 | Read |
| I16 | Länsförsäkringar Stockholm "Vanja" = LeakBot, 5% | https://www.lansforsakringar.se/4aac27/globalassets/stockholm/dokument/information/vattenvakten/2025/fragor-och-svar_01.pdf | 2025-09-30 | Read |
| I17 | Länsförsäkringar Södermanland: free LeakBot, plumber, 10% | https://www.lansforsakringar.se/490ddd/globalassets/sodermanland/dokument/information/leakbot-infoblad.pdf | 2021/22 | Read |
| I18 | Länsförsäkringar Västerbotten: SEK 2,000 + 10% for shutoff valve | https://lansforsakringar.se/globalassets/vasterbotten/dokument/information/00000-vattenfelsbrytare-broshyr-b34.pdf | Undated | Snippet |
| I19 | LexisNexis/Flo: 96% fewer claims, 72% lower severity, 2,306 homes | https://risk.lexisnexis.com/about-us/press-room/press-release/20200505-flo-by-moen | 2020-05-05 | Snippet |
| I20 | Moen open insurer partner programme | https://www.moen.com/blogs/press-room/moen-flo-shutoff-insurance-partner-program-expansion | 2025-04-14 | Read |
| I21 | Moen–Liberty Mutual | https://www.moen.com/press-room/press-releases/us-moen-partners-with-liberty-mutual-insurance-to-offer-savings-on-in-home-leak-protection | 2025-04-10 | Read |
| I22 | Moen white paper: 81% frequency, 85% severity | https://insurance-canada.ca/2026/01/28/moen-easy-protect-vulnerable-homeowners/ | 2026-01-28 | Read |
| I23 | Moen white paper gated; sample not given | https://www.insurancebusinessmag.com/us/white-papers/reducing-nonweather-water-losses-through-smart-technology-570256.aspx | Undated | Read |
| I24 | Flo learns patterns; 1 drop/min; about US$500 | https://www.cepro.com/control/energy-power/moen-flo-smart-water-network-monitor-emergency-shutoff-ai-ces-2024/ | 2024-01-10 | Read |
| I25 | FloProtect deductible reimbursement up to US$5,000; insurer report required | https://solutions.moen.com/Moen_Flo_Shutoff/Terms_and_Conditions/Deductible_Reimbursement_Program_(FloProtect) | Effective 2018-05-01 | Read |
| I26 | Moen leak protection service pricing (conflicting) | https://shop.moen.com/products/moen-leak-protection-service-10360704074038 | Undated | Snippet |
| I27 | Farmers Flo bundle US$745 installed | https://flo.moen.com/pages/insurance-partner/farmers-insurance | Undated | Read |
| I28 | Phyn Protect/Assist; AI on 4bn events; Asurion tie-up | https://iireporter.com/phyn-expands-water-protection-portfolio/ | 2026-09-29 | Read |
| I29 | Asurion LeakProtect: three tiers for carriers; human review of significant alerts; up to US$500 plumbing | https://www.asurion.com/press-releases/asurion-expands-leak-protect/ | 2026-09-29 | Read, re-checked |
| I30 | Nationwide–Phyn 15%; Phyn internal 99% (13,500 homes) | https://news.nationwide.com/nationwide-and-phyn-partner-to-offer-advanced-water-damageprotection-for-homeowners/ | 2024-12-17 | Read |
| I31 | Chubb qualifying devices; Asurion auto-confirm | https://www.chubb.com/us-en/agents-brokers/resources/water-coverage.html | Undated (©2026) | Read |
| I32 | Chubb 15% off Phyn | https://phyn.com/pages/chubb | Undated | Snippet (read in sibling note E53) |
| I33 | Phyn "Ph.D.-level AI"; up to 15% premium savings | https://phyn.com/ | Undated | Read |
| I34 | Amica–Flume: free device and 3 years in CA/CT/RI; 60%/24%; 1 in 60 non-weather water loss | https://www.insurancejournal.com/news/east/2026/10/09/888585.htm | 2026-10-09 | Read |
| I35 | Flume "up to 80%" | https://prnewswire.com/news-releases/flume-partners-with-amica-insurance-to-help-homeowners-prevent-costly-water-damage-with-smart-leak-detection-302215579.html | 2024-08-06 | Read |
| I36 | Flume 70% (own surveys); AI; technician call; partners; US$269 | https://flumewater.com/insurance/ | Undated | Read |
| I37 | HSB refers carriers to Flume | https://www.munichre.com/hsb/en/press-and-publications/press-releases/2025/2025-03-06-flow-based-water-leak-homeowners-protection.hsb.html | 2025-03-06 | Read |
| I38 | Resideo L7: AI filters false positives; 4 drops/hour; Resideo One pro portal; designed with insurers; multifamily listed | https://www.residentialsystems.com/technology/security/resideo-introduces-ai-powered-first-alert-l7-smart-water-flow-monitor-and-shutoff-valve | 2026-11-30 | Read, re-checked |
| I39 | State Farm: device-vendor discounts only | https://www.statefarm.com/simple-insights/residence/water-leak-detection | 2025-06-20 | Read |
| I40 | ADT/State Farm water: up to US$549 off; no premium credit for water-only | https://www.adt.com/about-adt/legal/statefarm-promotional-water-terms | Undated | Snippet (403) |
| I41 | Ting frozen-pipe alerts | https://www.tingfire.com/blog/introducing-frozen-pipe-prevention/ | About 2025-12 | Read |
| I42 | Roost products; alerts to owner, insurer, third parties | https://getroost.com/ | Undated (©2026) | Read |
| I43 | Roost → Duck Creek Claims incident | https://www.duckcreek.com/?p=8476 | 2019-05-29 | Read |
| I44 | Kangaroo kit US$169; US$99/yr; up to 20% | https://info.heykangaroo.com/policyholders | Undated | Read |
| I45 | Kin–Kangaroo | https://iireporter.com/kin-partners-with-kangaroo-to-offer-policyholders-home-security-systems/ | 2020-09-17 | Read |
| I46 | Hippo homepage: no kit mentioned | https://www.hippo.com/ | ©2026 | Read |
| I47 | Alert Labs: commercial focus; AlertAQ; Watsco; US$150M; 480k alerts; 56% after hours | https://www.alertlabs.com/ | Undated | Read |
| I48 | Guardian prices; no fees | https://www.getguardian.com/ | ©2026 | Read |
| I49 | LeakSmart shut down | https://aartech.ca/blog/post/2024/05/23/leaksmart-closed-stopped-working-out-of-business | 2024-05-23 | Snippet |
| I50 | Hydrific Droplet CES honoree | https://ces.tech/innovation-awards/2025/droplet-smart-home-water-sensor | 2025 | Snippet |
| I51 | Hydrific Droplet US$229; LIXIL; consumer only | https://hydrificwater.com/ | Undated | Read |
| I52 | Grohe/LähiTapiola 70% | https://www.grohe.com/en/corporate/news/category_news/pressreleases/pressrelease/a-smart-game-changer-grohe-sense-system-reduces-water-damage-costs-of-finnish-insurer-localtapiola-by-70-percent.html | Undated | Snippet |
| I53 | Norway: up to 10% off or deductible waiver | https://www.bytt.no/forsikring/husforsikring/a-lvan | 2025 | Snippet |
| I54 | Bolt–Scout white-label kits | https://fintech.global/?p=226910 | 2026-01-06 | Read |
| I55 | Switchee: no leak sensing | https://switchee.com/ | Undated | Read |
| I56 | Aico HomeLINK: no leak sensor listed | https://aico.co.uk/homelink | Undated | Read |
| I57 | Shayp: ML on main meter; 22% | https://www.shayp.com/ | Undated | Read |
| I58 | Vivint water sensor; no shutoff | https://www.vivint.com/products/water-sensor | As of 2026-09 | Read |
| I59 | Sense: no water product | https://sense.com/ | Undated | Read |
| I60 | Shepherd "50% or more"; Zurich US$2M vs US$1M; Allianz about 50% adoption | https://www.enr.com/articles/63217-insurers-offer-discounts-for-using-site-monitoring-tech-to-reduce-risk | 2026-06-25 | Read |
| I61 | Brickeye US$10M Series B; insurers want controls before binding | https://www.enr.com/articles/62384-when-builders-risk-insurance-starts-dictating-jobsite-decisions | 2026-01-19 | Read |
| I62 | IoT deductible buydowns (Insight Risk author) | https://www.enr.com/articles/62372-building-sensors-make-financial-sense-in-construction-insurance | 2026-01-16 | Read |
| I63 | Insight Risk Alert Response Credit terms | https://iireporter.com/insight-risk-launches-alert-response-credit-for-builders-risk/ | 2025-04-08 | Read (also sibling W22) |
| I64 | Insight Risk 90% target; Munich Re backing | https://insurancejournal.com/news/national/2022/05/24/669024.htm | 2022-05-24 | Read |
| I65 | Brickeye 4,500+ projects; BuildersRiskIQ; "AI-native" | https://www.brickeye.com/ | Undated | Read |
| I66 | BuildersRiskIQ; up to 50% deductible | https://www.globenewswire.com/news-release/2025/06/17/3100708/0/en/Brickeye-Launches-BuildersRiskIQ-An-IoT-Enabled-Dashboard-to-De-Risk-Construction-Projects-and-Lower-Builders-Risk-Insurance-Costs.html | 2025-06-17 | Snippet (403) |
| I67 | Aviva–Brickeye; "better claim documentation" | https://www.aviva.ca/en/business/news-and-insights/use-smart-technology-to-manage-water-exposure-on-construction-sites/ | 2025-09-19 | Read |
| I68 | Travelers 10% off Brickeye first-year subscription | https://innovationnetwork.travelers.com/solution/hub/53 | Undated | Read |
| I69 | Travelers 20% off Alert Labs hardware | https://innovationnetwork.travelers.com/solution/hub/110 | Undated | Read |
| I70 | WINT US$36M Series D; 1,300+ incidents; Boiler Health Analyzer; Munich Re 73%/90% | https://www.unite.ai/wint-raises-36-million-series-d-to-scale-ai-powered-water-intelligence-globally/ | 2026-09-09 | Read |
| I71 | HSB–WINT warranty up to US$250k; Munich Re 73% fewer claims, 90% lower payouts | https://www.munichre.com/hsb/en/press-and-publications/press-releases/2024/2024-06-24-wint-water-intelligence-technology-leak-detection.html | 2024-06-24 | Read, re-checked |
| I72 | WINT staffed control centre; 20–25% savings | https://wint.ai/ | Undated | Read |
| I73 | WINT AI, shutoff, 24x7 monitoring | https://wint.ai/lp/ai/ | Undated | Read |
| I74 | WINT Suffolk: 30+ systems, 0 major claims | https://wint.ai/success-stories/how-suffolk-uses-wint-to-eliminate-water-damage-save-thousands-of-gallons-and-improve-project-predictability/ | ©2025 | Read |
| I75 | SmartRent: 1M+ leak alerts; US$30–50M; SMRT IQ; CEO change | https://smartrent.com/news/smartrent-celebrates-a-year-of-innovation-carries-strategic-momentum-into-2026/ | 2025-12-19 | Read |
| I76 | SmartRent Centerspace: about 50% on 23 of 55 properties | https://smartrent.com/case-studies/centerspace-beat-its-own-roi-projections-with-smartrent/ | ©2026 | Read |
| I77 | SmartRent: resident can mark false alarm, else auto work order | https://smartrent.com/hardware/sensors | Undated | Read, re-checked |
| I78 | SmartRent 2021: sensor → automatic work order; 3,991 leaks | https://smartrent.com/news/small-but-mighty-the-power-of-water-leak-sensors/ | 2021-11-04 | Read |
| I79 | SmartRent + Hero Labs auto work order (UK) | https://smartrent.com/news/why-uk-operators-will-love-our-new-hero-labs-integration/ | 2022-05-11 | Read |
| I80 | Kairos: sensors, severity context, vendor claims | https://kairoswater.pages.dev/ | ©2025 | Read |
| I81 | Kairos–Engrain | https://prnewswire.com/news-releases/kairos-partners-with-engrain-to-visualize-water-risk-mitigation-in-multifamily-302256016.html | 2024-09-24 | Read |
| I82 | Kairos about US$1.6M (2026-04) | https://fundediq.co/kairos-kairoswater-io-funding/ | 2026 | Snippet |
| I83 | PointCentral auto-shutoff; "up to 8%" premium | https://www.pointcentral.com/?p=21407 | Undated | Read |
| I84 | Latch → DOOR leak sensor | https://door.com/?from=latch | Undated | Read |
| I85 | DOOR sensor alerts → work order | https://support.door.com/hc/en-us/articles/30732818881943-Automate-DOOR-Smart-Home-sensor-data-to-PMS | Undated | Snippet (403) |
| I86 | Phyn builders' programme; Badger Meter | https://www.phyn.com/builders | Undated | Read |
| I87 | Resideo multifamily predictive analytics | https://www.resideo.com/us/en/corporate/newsroom/featured-articles/Why-smart-home-technology-is-a-win-win-for-multifamily-operators-and-residents | 2025-06-17 | Read |
| I88 | LAIIER product; dynamic thresholds | https://www.laiier.io/ | Undated | Read |
| I89 | LAIIER US$4M seed extension | https://markets.financialcontent.com/clarkebroadcasting.mymotherlode/article/prlog-2025-1-28-laiier-closes-oversubscribed-us4m-seed-extension-funding-round-led-by-closed-loop-partners | 2025-01-28 | Read |
| I90 | Lockton Asset Connect with LAIIER and Watergate | https://fintech.global/2026/10/16/lockton-partners-with-laiier-and-watergate-to-tackle-water-claims | 2026-10-16 | Read |
| I91 | Watergate £1.7M; Greystar | https://tech.eu/2025/06/20/water-is-the-next-climate-frontier-and-watergates-ultrasonic-device-doesnt-just-detect-leaks-it-stops-them/ | 2025-06-20 | Read |
| I92 | hero-labs.com serves Watergate pages (Sonic valve; student, BTR, hospitality, insurers) | https://hero-labs.com/ | Undated | Read (fetched by me; HTTP 403 status but page body returned) |
| I93 | Alert Labs–First Onsite | https://www.randrmagonline.com/articles/90273-first-onsite-partners-with-alert-labs-for-water-monitoring | 2022-10-07 | Read |
| I94 | Alert Labs profile | https://insurance-canada.ca/insurtech-spotlight/alert-labs/ | Undated | Read |
| I95 | Connected Sensors: US$1.2M claims avoided | https://connectedsensors.com/solutions/multifamily/ | Undated | Read |
| I96 | NY condo premium anecdote (vendor) | https://connectedsensors.com/blog/us-insurers-are-finally-rewarding-leak-detection-is-canada-is-next/ | 2026-05-13 | Read |
| I97 | HSB commercial: 90+ insurers; Meshify | https://www.munichre.com/hsb/en/services/applied-technology-solutions/sensor-solutions/commercial.html | Undated | Read |
| I98 | HSB habitational: US$72k / US$18k / US$27k cases | https://www.munichre.com/hsb/en/services/applied-technology-solutions/sensor-solutions/commercial/commercial-iot-occupancies/habitational.html | Undated | Read |
| I99 | HSB Defender Slim on Amazon Sidewalk | https://www.munichre.com/hsb/en/press-and-publications/press-releases/2025/2025-05-08-iot-slim-sensors-amazon-sidewalk.hsb.html | 2025-05-08 | Read |
| I100 | Westfield–HSB pilot | https://www.westfieldinsurance.com/agency-news/articles/2025/sensor-pilot-program-reminder | 2025-07-18 | Read |
| I101 | The Hartford water-sensor programme | https://hig-res.cloudinary.com/image/upload/water_sensor_technology_program.pdf | 2022-02 | Read |
| I102 | Chubb commercial IoT guidance | https://chubb.com/us-en/businesses/resources/iot-water-leak-detection-devices-for-businesses.html | 2021-05-06 | Read |
| I103 | Quebec/Prevcan rules; 5,000-unit data; 50% disconnected | https://insurance-portal.ca/article/more-insurers-showing-interest-in-water-damage-prevention/ | 2025-11-24 | Read |
| I104 | FirstService: FS Insurance Brokers water-detection programme; unnamed partners; alerts and optional shutoff | https://www.fsresidential.com/firstservice-financial/water-detection-solutions/ | ©2026 | Read, re-checked |
| I105 | Sunset Pointe condo (Watts) | https://www.watts.com/resources/case-studies/luxury-florida-condos-install-leak-defense-system | Undated | Read |
| I106 | Multifamily leak tech trends | https://propmodo.com/a-new-wave-of-flood-and-leak-tech-is-safeguarding-multifamily-assets/ | 2025-12-03 | Read |
| I107 | Pillar footer "© 2022 Recon Pillar" | https://www.pillar.tech/ | ©2022 | Read |
| I108 | Vutility: no leak product | https://www.vutility.com/ | Undated | Read |
| I109 | Everon multifamily leak detection | https://www.everonsolutions.com/industries/multifamily/leak-detection | Undated | Read |
| I110 | Triple+ dashboard | https://www.fmlink.com/triple-system-monitors-water-leaks-24-7-portfolio/ | 2019-04-03 | Read |
| I111 | RealPage Smart Water | https://realpage.com/smart-water-management | Undated | Read |
| I112 | STRATIS sensor → work order | https://stratisiot.com/leak-detection-with-realpage/ | Undated | Snippet |
| I113 | STRATIS = RealPage Smart Building OS | https://www.stratis.com/ | ©2026 | Read |
| I114 | Latchel channels and metrics | https://latchel.com/ | Undated | Read |
| I115 | Vendoroo modules | https://vendoroo.ai/pricing-vendors | Undated | Read |
| I116 | Vendoroo per-door prices | https://www.capterra.com/p/10187125/Vendoroo/ | Undated | Snippet |
| I117 | Vendoroo 1,000 doors per coordinator | https://www.vendoroo.ai/home-page-vendoroo | Undated | Read |
| I118 | Property Meld acquires Mezo | https://prnewswire.com/news-releases/property-meld-acquires-mezo-advancing-ai-driven-property-maintenance-operations-302350847.html | 2025-01-14 | Read |
| I119 | Property Meld MAX triage and results | https://propertymeld.com/what-is-ai-maintenance-coordination/ | 2026-04-17 | Read |
| I120 | EliseAI maintenance | https://www.eliseai.com/maintenance | Undated | Read |
| I121 | HappyCo JoyAI | https://happy.co/press/mfe-happyco-unveils-ai-powered-centralized-maintenance-platform | 2024-04-11 | Read |
| I122 | Lessen Aiden (SFR) | https://www.lessen.com/residential/single-family | Undated | Read |
| I123 | AppFolio Realm-X Maintenance Performer | https://www.appfolio.com/product-demos/realm-x-performers | ©2026 | Read |
| I124 | Yardi Virtuoso AI agents | https://www.yardi.com/news/press-releases/yardi-launches-virtuoso-ai-agents-to-deploy-ai-powered-workflows/ | 2025-09-11 | Snippet (403) |
| I125 | Entrata Maintenance AI | https://www.entrata.com/press/ai-powered-maintenance | 2025-06-11 | Read |
| I126 | RealPage Facilities Agent | https://www.realpage.com/property-management-software/ai-facilities-agent/ | Undated | Read |
| I127 | Rentvine AI triage | https://www.rentvine.com/blog/automated-maintenance-work-orders-vendor-coordination-ai-triage | 2026-07-15 | Read |
| I128 | Buildium triage and dispatch | https://www.buildium.com/resource/property-management-maintenance-on-autopilot/ | Undated | Read |
| I129 | Frontdesk: leak vs drain, dispatch | https://www.myaifrontdesk.com/multifamily/ai-plumber-vendor-dispatch-multifamily | Undated | Snippet (410) |
| I130 | FieldProxy emergency-line agent | https://www.fieldproxy.ai/ai-agents/property-emergency-line-agent | Undated | Snippet |
| I131 | Hippo Clara; 500k sensors | https://www.emarketer.com/content/hippo-debuts-ai-driven-claims-workflow | Undated | Snippet (403) |
| I132 | Five Sigma Clive FNOL | https://coverager.com/five-sigma-launches-clive-blueprint-enabling-conversational-ai-configuration-of-claims-operations/ | 2026-12 | Snippet |
| I133 | bolttech prevention ↔ claims workflows | https://bolttech.io/?p=34707 | Undated | Snippet |
| I134 | AquaShield (YC Spring 2026) | https://www.ycombinator.com/companies/aquashield | 2026 | Read |
| I135 | Haven (YC W23) | https://www.ycombinator.com/companies/haven-2 | Undated | Read |
| I136 | Brickwise (YC Fall 2025) | https://ycombinator.com/companies/brickwise | 2025 | Read |
| I137 | Wayline (YC S25) | https://ycombinator.com/companies/wayline | 2025 | Read |
| I138 | CentralComs → Eightsend (pivot) | https://www.ycombinator.com/companies/centralcoms | 2026 | Read |
| I139 | Albiware (YC S22) | https://ycombinator.com/companies/albiware-inc | Undated | Read |
| I140 | Hesper AI (YC Fall 2026) | https://www.ycombinator.com/companies/hesper-ai | 2026 | Read |
| I141 | Avallon (YC Spring 2025) | https://ycombinator.com/companies/avallon-ai | 2025 | Read |
| I142 | ClaimSorted (YC S24) | https://www.ycombinator.com/companies/claimsorted | 2024 | Read |
| I143 | ProhostAI (YC S24) | https://ycombinator.com/companies/prohostai | 2024 | Read |
| I144 | Trellis (YC Spring 2026) | https://www.ycombinator.com/companies/trellistech | 2026 | Read |
| I145 | Enzo €4M seed extension | https://completeaitraining.com/news/insurtech-enzo-lands-4m-seed-extension-to-scale-ai/ | 2025-12-31 | Read |
| I146 | DrizzleX US$6.8M Series A-2 | https://proptechconnect.com/drizzlex-raises-68-million-series-a-2-to-expand-water-management-platform/ | 2026-10-21 | Read |
| I147 | Conservation Labs | https://techcrunch.com/2024/02/21/conservation-labs-uses-sound-to-diagnose-plumbing-issues | 2024-02-21 | Read |
| I148 | HULO seed | https://ioplus.nl/en/posts/hulo-raises-23-mln-for-ai-leak-detection-to-combat-water-waste | 2025-10 | Snippet |
| I149 | Quensus; false alerts as a barrier | https://fintech.global/2026/10/27/the-shift-towards-proactive-water-risk-management/ | 2026-10-27 | Read |
| I150 | Encircle AI features; 90–95% scope completeness | https://www.getencircle.com/solutions/ai/ | Undated | Read |
| I151 | Encircle Scope pricing; 3,000+ shops; 10% fewer disputes | https://www.getencircle.com/scoping | Undated | Read |
| I152 | Encircle US$285 / US$583 a month | https://www.getencircle.com/pricing | Undated | Read |
| I153 | Encircle vs Clean Claims: against "sensor-only solutions"; Clean Claims from US$1,000/mo | https://explore.getencircle.com/compare-encircle-vs-cleanclaims/ | Undated | Read, re-checked |
| I154 | Encircle–Tramex | https://www.randrmagonline.com/articles/91439-encircle-and-tramex-transform-moisture-data-collection-for-restoration-contractors | 2025-06-24 | Read |
| I155 | DocuSketch 360AI; 1M+ claims; 30k users | https://www.randrmagonline.com/articles/91898-docusketch-launches-360ai-engine-to-accelerate-workflow-automation-with-instant-floor-plans-and-estimates | 2026-03-24 | Read |
| I156 | DocuSketch Estimate Grader | https://www.randrmagonline.com/articles/91499-docusketch-launches-free-estimate-grader-powered-by-ask-aime-to-transform-claims-accuracy | 2025-07-29 | Read |
| I157 | DocuSketch 40k claims/month; Summit Partners | https://www.randrmagonline.com/articles/90696-docusketch-announces-a-significant-growth-investment-from-summit-partners-to-fuel-growth-of-innovative-solutions-for-the-property-restoration-industry | 2024-01-16 | Read |
| I158 | DocuSketch–Verisk integration | https://www.docusketch.com/post/verisk-and-docusketch-announce-strategic-integration-to-enhance-estimate-digitization | 2023-12-14 | Read |
| I159 | DocuSketch pricing | https://www.docusketch.com/pricing | Undated | Read |
| I160 | Cotality Mitigate AI tagging, LiDAR | https://www.cotality.com/press-releases/corelogic-reimagines-water-loss-documentation-through-mitigate | 2024-06-10 | Read |
| I161 | Mitigate flags S500 gaps | https://content.cotality.com/product-docs/cotality-restoration-mitigate/ | Undated | Read |
| I162 | "Mitigate Aly Scope" | https://www.cotality.com/resources/webinars/whats-new-in-cotality-restoration-q2-2026 | 2026-05-14 | Read |
| I163 | Restoration trends: 84% open to AI; TPA dissatisfaction | https://www.cotality.com/resources/top-restoration-industry-trends-defining-2026 | 2026 | Read |
| I164 | Verisk XactAI bundle; XactRebuild | https://www.verisk.com/4ad82d/siteassets/media/downloads/property-estimating/xactai-does-the-busywork-you-run-the-job.pdf | 2026-10 | Read |
| I165 | Xactware ecosystem: only sensor partner is Phoenix DryLINK (drying) | https://www.xactware.com/home/ecosystem.html | Undated | Read, re-checked |
| I166 | Elara Spatial (hosta.ai redirect) metrics | https://www.elaraspatial.ai/ | Undated | Read |
| I167 | Hover insurance | https://hover.to/insurance/ | Undated | Read |
| I168 | Matterport TruePlan; US$30 sketch | https://matterport.com/industries/insurance-restoration | Undated | Read |
| I169 | CompanyCam | https://companycam.com/ | Undated | Read |
| I170 | Albi buys Oak Estimates; AI planned | https://cleanfax.com/?p=76047 | 2026-06-23 | Read |
| I171 | Albi Series B | https://www.businesswire.com/news/home/20250812073324/en | 2025-08-12 | Snippet |
| I172 | Clean Claims OCR and Instant ESX | https://www.randrmagonline.com/articles/91893-clean-claims-launches-ocr-smart-readings-and-instant-esx-for-faster-documentation | 2026-03-20 | Read |
| I173 | Clean Claims remote-monitoring kit | https://cleanclaimsllc.freshdesk.com/support/solutions/articles/154000166412-the-ultimate-guide-to-setting-up-clean-claims-remote-monitoring | Undated | Snippet |
| I174 | LEVLR estimate comparison | https://www.randrmagonline.com/articles/91329-levlrs-ai-flags-missed-or-changed-line-items-in-xactimate-estimates-helping-restorers-work-smarter | 2025-04-17 | Read |
| I175 | Xcelerate Analytics | https://www.randrmagonline.com/articles/91692-xcelerate-launches-xcelerate-analytics-to-deliver-visibility-and-control-for-restoration-companies | 2025-11-13 | Snippet |
| I176 | Dantherm Simplify | https://danthermgroup.com/uk/products/simplify-climate-solutions | Undated | Read |
| I177 | DryLINK app | https://apps.apple.com/us/app/drylink/id1321136896 | Undated | Read |
| I178 | Phoenix DryMax XL Pro / DryPHONE | https://www.randrmagonline.com/articles/90728-phoenix-announces-drymax-xl-pro-with-completele-drylink-integration | 2024-02-13 | Read |
| I179 | Dri-Eaz remote monitoring | https://cleanfax.com/summer-2025-restoration-showcase-legend-brands/ | 2025 | Read |
| I180 | MICA–Dri-Eaz Command Hub | https://www.randrmagonline.com/articles/89329-new-integration-mica-by-next-gear-solutions-dri-eaz-command-hub | 2021 | Snippet |
| I181 | PolyWise app | https://apps.apple.com/us/app/polywise/id6446124505 | Undated | Snippet |
| I182 | Polygon "audit-ready" reports for insurers | https://www.polygongroup.com/clients/insurers/ | Undated | Read |
| I183 | Polygon UK administration | https://www.polygongroup.com/en-GB/climate-and-digital-solutions/digital-solutions/ | 2026-12-07 | Read |
| I184 | What drying-log audits check | https://www.randrmagonline.com/articles/92115-documentation-that-survives-an-insurance-audit-moisture-mapping-drying-logs-and-photo-discipline | 2026-07-23 | Read |
| I185 | S500 daily monitoring | https://www.accuserve.com/blog/why-ongoing-monitoring-recording-of-readings-should-occur-daily | Undated | Snippet |
| I186 | Sedgwick mitigation bill review: 21%, 650% ROI | https://www.sedgwick.com/loss-adjusting/property-claims/mitigation-bill-review | Undated | Read |
| I187 | Sedgwick 2,000+ locations; >80% of invoices with leakage | https://www.sedgwick.com/solutions/property/repair-restoration-mitigation/ | Undated | Read |
| I188 | Desk reviews average 40% cut | https://www.randrmagonline.com/articles/87982-audit-proof-large-losses-what-triggers-third-party-audits | Undated | Snippet |
| I189 | Verisk: 20–27% cut in inflated commercial bills | https://www.insurancejournal.com/magazines/mag-features/2025/09/22/839634.htm | 2025-09-22 | Read |
| I190 | Contractor Connection 5,000 / 500k / US$2B | https://www.contractorconnection.com/ | Undated | Read |
| I191 | Vivint water emergency mitigation referral | https://www.vivint.com/company/newsroom/press/vivint-launches-smart-home-water-emergency-mitigation-services ; https://www.sdmmag.com/articles/101374-vivint-unveils-smart-home-water-emergency-mitigation-offering | 2022-11-10; 2022-11-14 | Read |
| I192 | FirstService restoration −4% in 2025 | https://www.fool.com/earnings/call-transcripts/2026/02/04/firstservice-fsv-q4-2025-earnings-transcript/ | 2026-02-04 | Snippet |
| I193 | Servpro 2,300+ franchises | https://www.entrepreneur.com/franchises/why-servpro-remains-a-leader-in-restoration-services/502014 | Undated | Snippet |
| I194 | Alacrity managed-repair sale | https://www.businesswire.com/news/home/20260120180840/en | 2026-01-20 | Snippet |
| I195 | Restoration lead prices | https://pushleads.com/restoration-company-seo/restoration-cost-per-lead/ | Undated | Snippet |
| I196 | Restoration lead brokers | https://tygartmedia.com/restoration-lead-buying-platforms/ | Undated | Read |
| I197 | Utah: plumber referral fees up to US$1,000 | https://insurance.utah.gov/?p=19599 | Undated | Snippet |
| I198 | Shift water-subrogation agents; spoliation notices; "50% to 80%" efficiency | https://www.shift-technology.com/resources/reports-and-insights/precision-recovery-how-ai-agents-unlock-the-full-value-of-water-damage-subrogation | 2026-10-26 | Read, re-checked |
| I199 | Shift Subrogation product sheet | https://www.shift-technology.com/hubfs/250407-Subrogration-Product-Summary-WP-r3%20(2).pdf | About 2025-04 | Read |
| I200 | CLARA subrogation flagging | https://iireporter.com/clara-analytics-launches-ai-tool-to-detect-subrogation-claims/ | 2025-05-08 | Read |
| I201 | omni:us recovery | https://omnius.com/?p=48510 | Undated | Read |
| I202 | Kumo subrogation claim | https://kumo.ai/solutions/industries/insurance/subrogation/ | Undated | Snippet |
| I203 | Spoliation; "Nobody told us to keep it" | https://www.claimsjournal.com/news/national/2022/03/11/309137.htm | 2022-03-11 | Read (also sibling W10) |
| I204 | White and Williams water-loss subrogation targets and matters | https://www.whiteandwilliams.com/services-subrogation-water-loss | Undated | Read |
| I205 | 15% missed subrogation; US$15–20B | https://www.propertycasualty360.com/amp/2026/01/26/the-hidden-drain-on-casualty-claims/ | 2026-01-26 | Snippet |
| I206 | Envista figures | https://www.envistaforensics.com/ | Undated | Read |
| I207 | EFI Global (Sedgwick) | https://www.efiglobal.com/ | Undated | Read |
| I208 | Crawford EoW launch: sensors alert the operations centre, which informs the owner "within minutes"; sensor vendor not named; UK version early 2018 | https://insurancebusinessmag.com/us/news/breaking-news/crawford-and-company-launches-industrys-first-smart-waterdetection-product-163863.aspx | 2019-04-03 | Read |
| I209 | Failed water sensors: the alarm contractor's duties; central-station and log-only records as evidence (sponsored, IDS) | https://www.claimsjournal.com/thought-leadership/ids-research-development/water-leak-sensor-failures-and-identifying-responsible-parties-in-these-claims.htm | 2026-02-25 | Read |
| I210 | Polygon to "sell, distribute and support" WINT and merge its data; alerts by SMS and email; no crew dispatch described | https://www.pmmag.com/articles/106214-wint-water-intelligence-partners-with-polygon-to-deliver-enhanced-water-damage-prevention | 2024-11-29 | Read |
| I211 | Hippo: free Roost detector for new policyholders; Clara 81% of attempted FNOL calls without a person (Aug 2026, Hippo measure) | https://getperspective.ai/blog/hippo-insurance-s-ai-home-strategy-iot-smart-home-data-and-the-conversational-risk-interview ; https://landing.hippo.com/smart-home | 2026; undated | Snippet |
| I212 | Zurich offers Smartvatten; NH Hotel Group paid pilot; no results | https://smartvatten.com/en/references/hospitality/collaboration-zurich-nhgroup-smartvatten | 2023-09-29 | Read |
| I213 | Arch AIRE commercial leak-detection sensor bulletin | https://www.archgroup.com/wp-content/uploads/Arch-AIRE-Commercial-Leak-Detection-Sensors_MCE-002RB-0526.pdf | Undated | Snippet |
| I214 | Chubb: StreamLabs subsidiary; Signal sensor for hotels and offices; 3% sensor and up to 8% shutoff credits | https://www.chubb.com/us-en/business-insurance/iot-solutions-to-prevent-losses-to-your-home-or-business.html ; https://www.chubb.com:443/content/dam/chubb-sites/chubb-com/us-en/business-insurance/iot-solutions-to-prevent-losses-to-your-home-or-business/pdf/chubb_streamlabs-commercial-brochure.pdf | Undated | Snippet |
| I215 | Neighborly/TradeEngage: plumber-to-Rainbow Restoration referral "within 30 seconds" | https://aijourn.com/?p=487492 | 2026-02 | Snippet |
| I216 | Beagle Services: 30% of insurer-credited shutoff devices offline (CEO estimate); actuation tests; installation failures | https://www.iamagazine.com/?p=32407 | Undated | Snippet |
| I217 | Beagle "Watchdog": 30–50% of smart water devices offline; why devices go offline | https://riskandinsurance.com/predict-prevent-podcast-episode-28-turning-water-damage-prevention-into-a-trust-business/ ; https://www.dig-in.com/opinion/active-monitoring-necessary-for-connected-devices | Undated | Snippet |
| I218 | Chubb–Beagle Services flyer | https://chubb.com/content/dam/aem-chubb-global/amc/pdf/chubb_beagleservices_flyer_ada.pdf | Undated | Snippet |
| I219 | Sensor logs could rebut damage-age claims (suggestion) | https://www.insurancejournal.com/news/national/2022/01/31/651005.htm | 2022-01-31 | Snippet |
| I220 | Verisk: connected-device data for claims severity, duration and routing; consent is critical | https://www.verisk.com/blog/how-smart-devices-are-providing-the-data-claims-professionals-need/ | Undated | Snippet |
| I221 | McKinsey hypothetical: an AI agent watches a leak sensor, finds the unit, alerts maintenance, grants smart-lock access | https://www.mckinsey.com/industries/real-estate/our-insights/how-agentic-ai-can-reshape-real-estates-operating-model | Undated (2026) | Snippet |
| I222 | RIA 2026 AI trends: carriers expected to accept sensor-backed, model-explained drying logs (forecast) | https://www.restorationindustry.org/restoration-blog/ai-trends-restoration-pros-need-watch-and-how-act-them | Undated | Snippet |
| I223 | Cleanfax: predictive drying forecasts as the next step; "flawed sensors will lead to flawed conclusions" | https://cleanfax.com/ai-and-the-future-of-restoration/ | Undated | Snippet |
| I224 | Metropolitan Housing Trust "2026-2027-007 Leak Detection Services" tender | https://www.find-tender.service.gov.uk/procurement/ocds-h6vhtk-06f059 | 2026-09-02 | Snippet |
| I225 | Zurich UK on leak detection in social housing; escape of water about a fifth of claims | https://www.zurich.co.uk/news-and-insight/preventing-water-leaks-social-housing | Undated | Snippet |
| I226 | Connected Sensors hotel page | https://connectedsensors.com/solutions/hotels/ | Undated | Snippet |
