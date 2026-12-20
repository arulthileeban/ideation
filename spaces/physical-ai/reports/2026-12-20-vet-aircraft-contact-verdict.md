# Aircraft-contact verdict for ramp GSE does not survive vetting: enhanced GSE already records contact by standard, Samsara already puts impact video before reviewers on handler fleets, and the party holding the data is the one that pays

- **Space:** Physical AI (scope fit assessed: in scope under D-003)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict (opinion): do not add to POTENTIAL-IDEAS.md.** No vendor sells the fused verdict or damage attribution, so the hunter's gap is real at product level. But most of the decision is already taken by a hardware rule or by an incumbent's review loop.
  - IATA's enhanced-GSE standard requires the vehicle to stop on contact and to record every such stop. JBT loaders lock after forceful contact until a supervisor checks.
  - Samsara is on Alaska's and Swissport North America's ramp fleets. It pulls impact video into a review inbox and has publicly named "bumping aircraft during loading" as a detection it could add [C17, C28–C31].
- **The money is real; the catastrophic case is rare and mostly human concealment.** Ground damage costs about US$5B a year (IATA estimate, including indirect costs), and 29,000 events were reported in 2025. Only three in-flight events after unreported ramp damage were found (2005, 2007, 2018). In two of them the handler felt or saw the contact and hid it. Qatar Airways cut its found-later share from about 60% to 10% through non-punitive reporting alone [C01–C04, C08, C11–C13].
- **The payer is misaligned.** Under the IATA Standard Ground Handling Agreement (SGHA), the handler pays for aircraft damage only if its negligence is proven. The cap is the airline's hull deductible, never above USD 1.5M, and nothing is paid below USD 3,000.
  - The handler holds the GSE data and is the party a verdict would blame.
  - Airlines carry the larger consequential losses whoever caused the damage, and some "nearly never claim".
  - Insurers mostly sit above hull deductibles of USD 100k–1M, while the average damage costs about USD 18k direct [C05, C24–C26].
- **What is left needing judgment is thin.** It is (a) impacts on tugs and service trucks without cameras, which a threshold-plus-stand rule covers; (b) light contact that no GSE sensor registers, which is perception; and (c) attribution of found damage, which needs three parties' data [C15–C17, C33, C40].
- **Market (estimate): tens of millions of US dollars a year at most.** Rules are tightening: the EU's ground-handling rules apply from March 2028 and the UK CAA will regulate ground handling. But no rule obliges anyone to mine telematics for contact nobody reported [C21, C22, C45].

## Question

Can a cheap, typed, per-event model sell a verdict on each GSE or boarding-bridge event? The verdict would say "probably contacted an aircraft: yes / no / abstain → inspect before departure". Later, when a dent is found, it would say which unit, handler or turn caused it. The proposed buyers are ground handlers, airports, airlines and aviation insurers.

This is pick 1 in the [round-3 mixed-fleet hunt](../sources/2026-12-20-decision-hunt-notes/round-3-mixed-fleet.md). The brief was adversarial: try to kill the idea with evidence, and apply the lessons from 31 earlier vettings. Model accuracy was out of scope. Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md). Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-aircraft-contact-verdict-notes/notes.md).

## Findings

### 1. Method and limits

- **Desk research only, one day.**
  - The lead ran 23 searches and 26 fetch attempts.
  - Two research agents ran 102 searches between them and opened about 90 pages, covering incumbents and the rules.
  - The lead re-checked the agents' key claims and corrected two (see the notes, section 5).
- **No handler, airport, airline or insurer was interviewed.** No vendor demo was taken.
- **Paywalled standards were not read directly.** The text of IATA AHM 913, IGOM and SGHA 2023 is paywalled. AHM 913 is quoted from a patent that cites it; the SGHA text is the 2013 edition. "AHM 914" could not be identified.
- **Absence is not proof.** "Not found" means not found in these searches.
- **Legal readings are mine and are not legal advice.**

### 2. Money and safety

- **Cost.**
  - IATA's 2022 Ground Damage Report says the annual cost "could double to nearly $10 billion by 2035". That implies about US$5B today. The figure includes indirect costs and the forecast is a linear extrapolation [C01, C02].
  - The often-quoted "US$4B" is FSF's early repairs-only estimate, also repeated on Assaia's site. FSF's own current line is "at least $10 billion a year" including injuries, but its figures were already called "over five years old" in 2012 [C03].
- **Volume.**
  - IATA counted more than 29,000 ground damage events reported in 2025 [C04].
  - Older rates are 0.6–0.75 per 1,000 departures (Busk) and 1 per 5,000 flights (NLR) [C05, C07].
  - Switzerland's rate rose from 0.43 to 0.51 per 10,000 movements in 2024. 93% happened during container loading or bridge and stairs docking, and 95% were minor [C09].
  - The UK CAA says ground damage rates have stayed "broadly static", which is its reason to regulate [C10].
- **Cost per incident.** Average direct cost is about US$18,000 at Nordic prices. Disruption costs run 4–10 times that, and the airline bears them [C05].
  - Air Peace (Nigeria) claims US$42M in lost revenue from three aircraft damaged by handling equipment in 12 months. The handlers paid some repairs and refused the rest [C06].
- **Unreported share.**
  - NLR (data to 2007): in 27% of incidents the origin was not specified, and 7% were internal damage found later. "over one-third of the incidents" was unreported damage, the "highest risk to flight safety" [C07].
  - Jazz: 27% of 224 events were of unknown origin. Qatar Airways went from a 60/40 to a 10/90 found/reported ratio by promoting non-punitive reporting [C08].
- **In-flight events after unreported ramp damage.** Three were found:

| Case | What happened | Reported? | Source |
|---|---|---|---|
| Alaska 536, MD-83, Seattle, 26 Dec 2005 | Tug or baggage-loader strike; hole in the fuselage; decompression at about 26,000 ft | **Hidden.** The driver "felt my tug going against something", took "a quick glance", and "did not report the incident to anyone" | C11 |
| Northwest DC-9, Syracuse, 18 May 2007 | Tug cab hit the aircraft while pushing a dead belt loader; depressurised climbing through 20,000 ft, diverted | **Hidden.** A senior agent said "don't say anything" | C12 |
| Qantas A380, Sydney, 28 Aug 2018 | Catering truck damaged the upper-deck door seal; loud noise at FL250, fuel dump, return | **Missed** through distraction; not observed | C13 |

- **No case after 2018 was found.** Bridge strikes in 2025–2026 broke windshields or were filmed, so they were reported [C14].
- **Reading (opinion).** The catastrophic case is rare. Two of the three were known to the person and hidden, which matches the earlier "known and ignored" kill pattern. A sensor flag that goes to a supervisor does bypass the person. But the proven fixes so far are reporting culture, hardware interlocks and cameras [C08, C17, C28].

### 3. Rules

| Rule | What it says | Effect on the idea | Source |
|---|---|---|---|
| IATA AHM 913 (enhanced GSE) | GSE "must have the ability to automatically and immediately stop if actual contact is made with aircraft" and "must have facility to record all occasions when it had automatically stopped due to unintended contact" | **Contact on enhanced GSE is already a recorded hardware event.** Recommended, not required, in IATA's public wording | C17, C18 |
| IATA eGSE programme | AHM advises eGSE "as a best practice". From April 2025 fleet declarations are mandatory at ISAGO-accredited stations; recognition does not affect accreditation. First phase covers belt loaders, ULD loaders and stairs. No event logging collected | Pushes adoption on the GSE types that cause most interface damage. Tugs, which feature in both concealment cases, are outside the first phase | C18, C19 |
| AHM 47th edition and IGOM (released Sept 2026) | Distinguishes "active and passive aircraft damage reduction systems"; IGOM adds a no-touch policy for GSE not designed to touch the aircraft | Same direction: more contact handled by design and hardware | C20 |
| EU Delegated Regulation 2025/20 (with Implementing Regulation 2025/23), from 27 March 2028 | Handlers must report occurrences to the authority, the aerodrome and the airline within 72 hours. Procedures must cover "inspection of aircraft exterior… prior to aircraft arrival and departure". "A no-touch policy shall be applied unless the GSE is equipped with proximity or self-levelling sensors" | Strongest new duty, but it is to report and inspect, not to mine telematics. The no-touch rule makes sensors effectively required on touching GSE in the EU | C21 |
| EU 376/2014 and 2015/1018 | Ground-handling staff must report. "Damage to aircraft by ground handling equipment or vehicles including previously unreported damage" is a mandatory occurrence | A duty to report what is known; no duty to look for the unknown | C22 |
| US | NTSB: dents and small punctures are not "substantial damage". The airline reports defects under 14 CFR 121.703. No federal ramp safety standard | No US compliance hook | C23 |
| Boeing 787 maintenance manual | Inspection required if "Ground Support Equipment… hits the structure at more than 2 mph (3 km/h)"; non-destructive testing "if visible indications are seen or not seen"; relies on a "reasonable expectation that such events will be reported" | The best hook for the idea: a typed trigger that today depends on someone reporting. It is also a rule (speed threshold) | C15 |
| ISAGO | Set up in 2008 "at request of airlines to address ground damage". About 300 audits in 2025; voluntary, but used by over 50 regulators and airports | Audit channel exists; no requirement found to analyse impact data | C04, C44 |
| SGHA Article 5.7 | Handler must report "immediately all loss or damage… noticed" | Duty to report what is noticed | C24 |

### 4. Incumbents: who already decides contact

No vendor was found that turns GSE or bridge events into an "aircraft contact likely" verdict, or that attributes found damage to a unit, handler or turn. The decision is nonetheless already taken, piece by piece:

| Who | What it does | Takes the contact decision? | Source |
|---|---|---|---|
| **Samsara** | AI cameras and gateways on Alaska's GSE (more than 250 units at Seattle; all drivable Alaska-owned GSE by end-2026) and across Swissport North America's fleet. Its 360 Camera for belt loaders and bag tugs (Nov 2026) flags "harsh impacts" and pulls video into a Safety Inbox. It asks "When a belt loader hits an aircraft, was the brake engaged?". Its head of aviation named "bumping aircraft during loading" as something AI "could be trained" to detect: "Collision prevention is just the beginning" | **Partly, by a human reviewing impact video.** Has the sensor, the video, the operator ID and the customers. One release from the verdict (opinion) | C28–C30 |
| JBT / Oshkosh AeroTech loaders | Radar slows the loader; touch bumpers stop it on contact; "if the contact is too forceful… locked in position until a supervisor can assess potential damage" | **Yes, in hardware**, on equipped loaders | C31 |
| Tri-Logical BodyGuard, ASO Safety Solutions | Retrofit eGSE kits. BodyGuard keeps an auditable trail of incidents and near misses linked to the safety system (in use at a Swissport unit). ASO bumpers detect "a touch or a crash" | Yes at device level, per vehicle | C32 |
| ACG, TLD LINK, Proemion, Adveez, EBIS, Motive, Agereh | Log vehicle impacts or shocks with time, location and often operator ID. ACG can lock the vehicle. Proemion pitches its records against "unjustified liability claims" | No: an impact is not labelled as aircraft contact | C33 |
| Undagrid, Blackhawk.io | Tracking and fleet management (Blackhawk: more than 10,000 GSE assets at more than 60 airports); no impact feature found | No | C33 |
| Oshkosh iOPS, Jetway, TK Elevator, CIMC (bridges) | iOPS reads bridge-controller faults and docking status, reports GSE "collisions" and offers 7-day video. Jetway touch switches stop the bridge on contact. No public "bridge contacted aircraft" event | No verdict; local stop | C34 |
| Assaia, ADB SAFEGATE (with Synaptic), Sotereon, Çelebi CompliAI, SAFVR, Fraport "seer" | Apron cameras: speeding, stand clear, chocks, exclusion-zone breaches, turn timestamps. Assaia is "exploring" sensors for "aircraft damage due to collisions". SAFVR routes breaches to the "responsible handler" | No; watch Assaia and ADB | C35, C36 |
| Mainblades, Donecle, dentCHECK, Sedgwick | Dent detection and mapping after the fact | No cause attribution | C38 |
| Airbus patent US9676493B2 | Estimates which GSE caused damage, using fuselage accelerometers plus ground surveillance | Concept only; **lapsed July 2025** | C39 |
| IATA Ground Damage Database | Records "Reported" vs "Found" (at arrival, servicing, walkaround or departure), "Previous Station", and "Source of Damage" that may be "Unknown" | Manual, after the fact | C40 |

- **Searched with no relevant result:** Searidge, Smart Airport Systems, Aerobahn, INFORM, Amadeus, Sabre, Bluebotics, ultra-wideband kits (Kinexon, Pozyx, Litum, Inpixon, Zone Defense), Mallaghan and Textron telematics. Handlers and airlines (Menzies, dnata, WFS, SATS, Delta, United, Emirates, Qantas, KLM) disclosed no in-house contact detection [C37].
- **Reading (opinion).** The hunter's check ("logs impacts but none decides") holds for the companies it named. It misses that enhanced GSE records contact by standard, and that Samsara already runs the impact-to-video-to-reviewer loop on handler fleets. This is the lesson-1 pattern: an incumbent one feature away, with the data and the customers.

### 5. Rule or judgment

| Event | What settles it today | Rule, judgment or perception? |
|---|---|---|
| Enhanced loader or stairs touches the aircraft | Bumper stop, recorded under AHM 913; JBT lockout for forceful contact | **Rule** (hardware) [C17, C31] |
| Any GSE impact above a threshold near an aircraft | ACG lockout; Boeing's 2 mph inspection trigger; Samsara impact clip to a reviewer | **Rule plus human video review** [C15, C29, C33] |
| Bridge strike | Touch switches stop the bridge; strikes are usually visible | **Rule** [C14, C34] |
| Tug or service-truck impact at a stand, no camera | Nothing | **Mostly rule.** "Impact above X g, inside the aircraft envelope, between on-blocks and off-blocks → inspect" covers it. A model could only cut false alarms. Ramp GPS is unlikely to separate a cart strike from a fuselage strike (inference; not tested) |
| Light contact with no impact spike (the dangerous case) | Nothing. The Alaska 536 driver felt it | **Perception.** Airbus needed accelerometers on the aircraft to locate impacts [C11, C16] |
| Dent found later: which turn, station, handler or unit | Manual; IATA data allows "Unknown"; 27% of origins unknown at Jazz | **Judgment**, but needs the handler's telematics, the airport's stand data and the airline's damage records [C08, C40] |

Only attribution is a real per-item judgment, and it is the half of the idea that depends on all three parties' data.

### 6. Data access

| Input | Held by | Access for a third party |
|---|---|---|
| GSE impacts and telematics | The handler, inside each vendor's cloud (Samsara, TLD, ACG, Proemion, Adveez and others) | Per vendor and per handler. TLD said in 2018 it could feed third-party fleet systems; no open schema found [C33] |
| Enhanced-GSE contact-stop records | On board the vehicle (AHM 913) | No export or telematics requirement found [C17, C18] |
| Bridge logs | Bridge owner (airport, or airline at US leased gates), with a copy at the maker's monitoring service | Ownership not stated anywhere [C34] |
| Aircraft on stand, turn times | Airport (operational database) or camera vendor | Airports do collect vehicle data: Hong Kong has required location, speed and ID from all airside vehicles since 2015, but no impacts [C41] |
| Found damage records | Airline, via IATA's damage database | Airline-owned [C40] |

- **Reading (opinion).** Most of the contact verdict could be built from the handler's own data, but the handler is the party it implicates. Attribution needs data to cross from handler to airline. No SGHA clause requiring that was found; airlines could ask for it in their service-level agreements.

### 7. Buyer and money

- **Who would sign.**
  - Handler: head of safety or global head of fleet. Alaska's Samsara programme was proposed by its Director of GSE [C28, C42].
  - Airport: airside operations, for bridges and airport-wide tracking.
  - Airline: ground-safety or ground-damage manager.
  - No purchase of a contact verdict or an attribution product was found.
- **Who pays for damage.**
  - SGHA Article 8.5: the handler indemnifies only for damage caused by its negligence, up to the airline's hull deductible and never above USD 1.5M. Below USD 3,000 nothing is paid, and consequential loss is excluded. Article 8.1 waives the rest unless intent or recklessness. No 2023 change to Article 8.5 was found.
  - A Gallagher contributor: Article 8 "in no way provides that a Handling Company carries any substantial financial risk" [C24].
  - Busk: handlers "can limit the claim to a minimum, or simply have the claim rejected". Some airlines "nearly never claim", even at about USD 1M [C25].
- **Insurers are not the payer for most ground damage.**
  - Airlines "typically self-insure most of their non-catastrophic, attritional losses" [C26].
  - Hull deductibles run USD 100k–1M against an average direct damage of about USD 18k [C05, C25].
  - The interest that exists is a working group: FSF, airlines, insurers and brokers agreed in November 2025 to work on ground-damage metrics [C27].
- **Budget lines that exist.** GSE telematics and AI cameras: Samsara at Alaska and Swissport North America; Swissport says it uses "telematics providers, OEMs" data [C28, C42]. Generic telematics lists at US$10–60 per vehicle-month; no GSE-specific price was found [C43].
- **Reading (opinion).** The verdict benefits the airline most (safety, earlier finding) and the handler least (a record against itself). The airline cannot buy it without the handler's data.

### 8. Overlap with idea 1 (loss evidence layer for insurers)

- **Low overlap.** Idea 1's payer is commercial property and casualty insurers for site perils.
- **The insurer-as-payer thesis does not transfer.** Ground damage is mostly self-insured by airlines below their hull deductibles, and the handler's share is capped by the SGHA [C24–C26].
- **What is shared is the concept,** a dated evidence record for the party bearing the loss, and the FSF/insurer working group shows interest in metrics [C27]. If an aviation insurer ever paid, this would be a new aviation module, not idea 1's buyer.

### 9. Market size (estimates)

- **Fleet.**
  - No census of GSE in service was found.
  - Swissport runs about 14,500 motorised units and dnata over 8,000. Hong Kong tracks up to 5,000 airside vehicles and GSE, and Changi over 4,000 [C41, C42].
  - Assuming 1,000–2,500 motorised GSE at each of the 200 largest airports, plus a tail, gives 250,000–600,000 units (estimate; low confidence).
- **Buyers.** More than 230 ISAGO-registered handlers at 441 stations, concentrated in a few groups (Menzies alone serves 347 airports). ACI's traffic data covers 2,817 commercial airports [C04, C42].
- **Ceiling by units.** An add-on at US$3–10 per unit-month on every unit gives about US$9M–72M a year. Realistic capture is a small fraction (estimate) [C43, C45].
- **Ceiling by value.**
  - If one-third of incidents are unreported or of unknown origin and carry a proportional share of a US$5B cost, the pool is about US$1.5B. Qatar-level reporting culture would shrink it to about US$0.5B.
  - Capturing 1–3% of that gives about US$5M–45M a year (estimate; the one-third comes from 2007 data) [C01, C07, C08, C45].
- **Both routes land in the tens of millions at best,** in line with the hunter's US$12–30M.

### 10. Scorecard

For ground handlers' safety and fleet heads (with airlines' ground-damage managers as a second buyer): unseen contact between GSE and aircraft, and damage found later with no known cause, lead to hidden-damage risk and unrecovered repair and disruption costs during the turnaround. Today the controls are enhanced-GSE interlocks, walkarounds, reporting culture, and impact cameras with human review. The proposal is a cross-fleet contact verdict and an attribution model.

| Criterion | Assessment | Evidence / date | Confidence |
| --- | --- | --- | --- |
| Pain and frequency | 3. Large, persistent cost (about US$5B a year by IATA estimate; 29,000 events in 2025; rates static or rising). The specific harm the idea targets, unseen contact causing in-flight events, appears three times since 2005, and two of those were concealment | C01–C13; desk research, 2026-12-20 | Medium: industry estimates with indirect costs and linear forecasts; unreported share from 2007 data; no interviews |
| Buyer and budget | 2. Telematics and camera budgets exist at handlers. But the handler holds the data and bears the blame; the airline bears consequential losses and often does not claim; insurers sit above the deductible. No purchase of a verdict or attribution found | C05, C24–C28, C42; desk research, 2026-12-20 | Medium on liability structure (SGHA text, insurer commentary); low on willingness to pay (none asked) |
| Product advantage | 2. Contact on enhanced GSE is recorded by standard; impacts on other GSE are settled by a threshold rule or a human reviewing Samsara video. Samsara names aircraft bumping as a possible detection. The residue is perception (light contact) or needs three parties' data (attribution) | C15–C17, C28–C36; desk research, 2026-12-20 | Medium: vendor pages and standard quotes read; Samsara's next step is a stated possibility, not a release |
| Acquisition and distribution | 2. Must integrate with each telematics vendor, on-board enhanced-GSE records with no export standard, bridge monitoring and airport data; the handler group is concentrated but already buys from Samsara-type vendors | C33, C34, C41, C42; desk research, 2026-12-20 | Low: no channel tested |
| Economics | U. No price for a verdict exists; generic telematics anchors only; market ceiling is an estimate | C43, C45 | No evidence |
| Feasibility and delivery | 2. Data sit with three parties; light-contact sensing is unproven on GSE (Airbus needed aircraft-side accelerometers); ramp GPS precision for stand geometry untested | C11, C16, C17, C33, C34, C41; desk research and inference, 2026-12-20 | Low: no data test; inference on GPS |
| Repeat demand and expansion | U. Per-event use would recur if bought; no evidence of purchase or renewal | None | No evidence |
| Founder advantage | U | No founder evidence in the repo for ramp operations | No evidence |

Scores are not summed. Three dimensions are unknown.

### 11. Critical risk and next test

**Critical risk:** little is left for a cheap typed model to decide.

- Enhanced GSE already records contact in hardware.
- Camera-equipped fleets already put each impact clip in front of a human reviewer, and Samsara is one feature from automating that.
- Light contact that no GSE sensor registers is a perception problem.

If found-later damage rarely lines up with a sensor event the handler holds, there is nothing for the model to read. If it usually does, a threshold rule settles it.

**Next test (only if the owner wants to keep the idea alive):** a station back-test, six weeks.

- **Recruit:** a self-handling airline, or one handler and one airline at the same station, through five calls with airline ground-damage managers and handler safety heads.
- **Data:** six months from that station:
  - GSE impact and shock events, and enhanced-GSE contact stops if they can be exported;
  - bridge alarms;
  - on-block and off-block times by stand;
  - every damage report, marked reported or found.

| | Threshold (set in advance) |
|---|---|
| Pass | At least 50% of found-later or unknown-origin damage events have a sensor event at that stand during a plausible turn; **and** the best simple rule (impact threshold plus stand envelope plus on-blocks) classifies 80% or fewer of the matched events correctly, so judgment adds something; **and** the handler and the airline both sign a data-sharing letter; **and** one of them names a budget of at least US$50k a year for the network |
| Kill | Fewer than 25% of found-later damage events match any sensor event (the residue is perception); **or** the simple rule gets 90% or more right (it is a rule); **or** the handler declines to share with the airline; **or** the station's GSE already has impact cameras with a review queue that settles the matched events |

### 12. Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS.md.** The idea fails three lesson tests in part each, and none in full:

- **An incumbent is one feature away.** Samsara, with impact video on handler fleets.
- **Much of the decision is a rule.** AHM 913 contact stops, Boeing's 2 mph trigger, ACG and JBT lockouts.
- **The payer is misaligned.** The data holder is the party that pays, and the SGHA caps and excludes the rest.

The fourth pattern, harm from known-and-hidden information, matches the two concealment cases. Together these leave no strong version.

- **Nearest reshape (not recommended without evidence).** An airline-side attribution service for damage found later. It would rank the likely station, turn and GSE type from the airline's own turn records and damage location, and pull in handler telematics where service-level agreements require it.
  - It is the only part with a real per-item judgment and no incumbent; the Airbus patent has lapsed.
  - Nothing found shows airlines pay to recover ground-damage costs. Some "nearly never claim", and recovery is capped at direct cost [C25].
  - The back-test above would show whether it is worth a second look.
- **No DECISIONS.md entry is proposed.** The idea is inside D-003 scope, so no scope entry is needed.

### 13. Check of the hunter's claims

| Hunter claim | Result | Note |
|---|---|---|
| No telematics vendor classifies whether an impact involved an aircraft | Confirmed for products; weakened | Enhanced GSE records contact stops by standard; JBT locks loaders; Samsara pulls impact video and names aircraft bumping as a possible detection [C17, C29–C31] |
| No vendor sees both sides of the boundary | Partly confirmed | Data are split across handler, airport and airline [C33, C34, C40, C41]. But contact itself is decided on the GSE side, where Samsara sits |
| IATA: about US$10B a year by 2035 | Confirmed | 2022 report; linear extrapolation, including indirect costs [C01, C02] |
| About US$5B a year today | Confirmed as coverage of IATA | Implied by "double"; US$4B is FSF's early repairs-only figure [C02, C03] |
| IDX: over 5,800 GSE-caused events in three years | Unverifiable (403) | Far below IATA's 29,000 events in 2025 alone, so IDX covers a subset [C04] |
| NLR: unreported damage is the highest flight-safety risk | Confirmed | Over one-third of incidents; data to 2007 [C07] |
| Concealed tug strike led to a DC-9 depressurisation | Confirmed | Northwest, Syracuse, 2007 [C12] |
| SGHA caps about US$750k narrowbody, US$1.5M widebody | Corrected | Cap is the airline's hull deductible, never above USD 1.5M; nothing under USD 3,000; no consequential loss. No US$750k figure found [C24, C25] |
| Hong Kong requires tracking on all airside GSE | Confirmed | Since 2015; location, speed, ID; no impacts [C41] |
| Proemion logs impacts for disputed claims, no aircraft classification | Confirmed | [C33] |
| Undagrid: location only | Confirmed | Homepage mentions generic "detecting damage" [C33] |
| ACG: impact and gyro events | Confirmed, stronger | Operator ID and vehicle lockout [C33] |
| Oshkosh AeroTech aircraft proximity detection | Confirmed, stronger | Contact stop and lockout until a supervisor assesses [C31] |
| Assaia: no contact detection | Confirmed | Assaia says it is "exploring" collision damage detection [C35] |
| Damage-source estimation exists only in patents | Confirmed | Airbus patent lapsed July 2025 [C39] |
| Market US$12–30M a year | Consistent | Tens of millions at most (estimate) [C45] |
| Biggest doubt: light contact may not register | Unresolved; supported | Airbus needed aircraft-side accelerometers; Boeing relies on reporting; the Alaska 536 driver felt the contact, but no data show whether the tug's sensors would have [C11, C15, C16] |
| The data holder pays up to the cap and may not want a record | Confirmed | SGHA structure; Assaia's own case study avoids singling out individuals [C24, C35] |
| Airport mandates cover location and speed, not impacts | Confirmed | [C41] |
| D-003 fit: in | Agree | Interprets sensing for a business buyer |

## Evidence

All sources checked 2026-12-20. "Read" means the page or PDF was opened, mostly through a summarising fetch tool. "Text" means the PDF text was checked directly. "Snippet" means only a search summary was seen. "Agent" marks rows found by a research agent and not re-opened by the lead.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| C01. Ground damage "could double to nearly $10 billion by 2035"; belt loaders, cargo loaders, stairs and bridges "cause 40% of total incidents"; 75% eGSE would cut expected cost per turn by 42%; AHM advises eGSE "as a best practice" | [IATA press release](https://www.iata.org/en/pressroom/2022-releases/2022-12-06-04/) | 2022-12-06 / 2026-12-20 | Primary industry release; read. Estimates; no current-year figure stated |
| C02. About US$5B a year attributed to IATA's 2022 report; IATA 2024 deck says figures include direct and indirect costs and the forecast is a linear extrapolation | [The Will](https://thewillnews.com/iata-puts-cost-of-aircraft-ground-damage-at-5b-annually/); [IATA GMD 2024 deck](https://www.iata.org/en/iata-repository/pressroom/presentations/digitalization-operations-safety-gmd-2024) | Undated; 2024 / 2026-12-20 | **Snippet only**; press coverage; estimate |
| C03. FSF: ramp accidents cost "at least $10 billion a year" including indirect costs; 27,000 a year, 1 per 1,000 departures; figures over five years old in 2012. Earlier repairs-only estimate about US$4B (US$4.25B repairs plus US$5.8B casualties). Assaia's page also cites US$4B | [FSF, Covering the Ground](https://flightsafety.org/asw-article/covering-the-ground/); [FlightGlobal](https://flightglobal.com/mishaps-on-ramps-costly-for-airlines/66310.article); [Assaia case study](https://assaia.com/resources/real-time-safety-alerts-case-study) | 2012-08-13; undated / 2026-12-20 | FSF read; FlightGlobal snippet only; estimates, old |
| C04. More than 29,000 ground damage events reported in 2025; ISAGO covers 230+ providers at 441 stations, used by 200+ airlines, about 300 audits in 2025; eGSE programme 450+ applications, 187 validated, 75 recognised; "Fragmented data, manual processes and delayed information remain major barriers" | [IATA press release](https://www.iata.org/en/pressroom/2026-releases/2026-05-19-01/) | 2026-05-19 / 2026-12-20 | Primary release; read. No cost figure |
| C05. Average direct cost about US$18,000 per damage (Nordic levels); indirect 4–10 times; 0.6–0.75 per 1,000 departures; "the most common damage is seldom reported when it happens"; airlines bear disruption costs | [AviationPros, Busk](https://www.aviationpros.com/ground-support-worldwide/ground-handling/ground-handlers-service-providers/ramp-operations-training/article/21256126/break-the-ground-damage-code) | 2022-03-17 / 2026-12-20 | Practitioner article (former airline safety head); read. Regional, method not shown |
| C06. Air Peace: three aircraft seriously damaged by handling equipment in 12 months; about US$42M lost revenue; handlers paid some repairs (US$3.2M toward an E195-E2) but refused consequential losses | [AviationPros](https://www.aviationpros.com/ground-support-worldwide/ground-handling/news/55399789/air-peace-says-ground-handling-damage-led-to-42-million-in-lost-revenue) | 2026-08-21 / 2026-12-20 | Trade press reporting an airline's claim; read. Not verified; one airline |
| C07. One damage incident per 5,000 flights; 61% when the interface is set up; origin not specified in 27%, internal damage 7%; "over one-third of the incidents" unreported and "the highest risk to flight safety" | [NLR-CR-2007-961 for the Dutch regulator, EASA-hosted](https://www.easa.europa.eu/sites/default/files/dfu/NLR-CR-2007-961.pdf) | 2008-01 / 2026-12-20 | Study; text checked. Data to 2007 |
| C08. Qatar Airways moved from "approximately a 60/40 found/reported ratio" to "10/90" through non-punitive reporting; Jazz 61 of 224 events (27%) of unknown origin; easyJet credits open reporting | [AviationPros, Pierobon](https://www.aviationpros.com/ground-handling/article/12076178/aircraft-ground-damage-reporting) | 2015-06-18 / 2026-12-20 | Trade article quoting airline safety managers; read. Old; self-reported |
| C09. Switzerland 2024: 0.51 incidents per 10,000 movements, up from 0.43; 59 incidents; 93% during container loading or bridge/stairs docking; 95% minor | [FOCA](https://www.bazl.admin.ch/en/asr24-aircraft-damage-ground-handling) | 2025-08-18 / 2026-12-20 | Regulator page; read. Silent on unreported damage |
| C10. UK CAA will regulate ground handling (CAP3183, October 2025); ground damage rates "remained broadly static" | [UK CAA consultation response](https://consultations.caa.co.uk/aerodrome-standards-department/consultation-on-ground-handling-regulations/results/consultationresponsedocumentgroundhandlingupdatedv1.pdf) | 2026 / 2026-12-20 | Regulator document; text checked (agent download) |
| C11. Alaska 536: driver "felt my tug going against something", took "a quick glance", "did not report the incident to anyone"; decompression at about 26,000 ft | [NTSB factual report SEA06LA033](https://fss.aero/accident-reports/dvdfiles/US/2005-12-26-US.pdf) | 2006 / 2026-12-20 | Primary investigation; text checked |
| C12. Northwest DC-9, Syracuse, 18 May 2007: tug cab struck the aircraft while pushing a dead belt loader; senior agent said "don't say anything"; depressurised climbing through 20,000 ft, diverted to Buffalo | [FlightGlobal](https://flightglobal.com/dc-9-depressurised-after-ramp-crew-covered-up-tug-strike/84369.article) | 2008-12-15 / 2026-12-20 | Trade press on an NTSB report; read. NTSB docket not opened |
| C13. Qantas A380, Sydney, 28 Aug 2018: catering truck damaged the upper-deck door seal; not observed "due to distraction"; loud noise at FL250, fuel dump, return | [ATSB AB-2018-104](https://www.atsb.gov.au/node/2935); [Aviation Week](https://aviationweek.com/air-transport/safety-ops-regulation/qantas-a380-turned-back-after-door-damage-catering-truck) | 2018 / 2026-12-20 | **Snippet only**; ATSB page returned 403 |
| C14. Bridge strikes are visible: two at Brisbane gate 82 in mid-2025 broke 737 windshields; China Eastern A350 hit a bridge at Shanghai on 2026-05-02 | [FSF summary of ATSB](https://flightsafety.org/?p=82418); [AeroTime](https://www.aerotime.aero/articles/china-eastern-a350-strikes-jet-bridge-in-shanghai-video/amp) | 2025; 2026-05 / 2026-12-20 | **Snippet only** |
| C15. Boeing 787 manual conditional inspection: GSE hitting "at more than 2 mph (3 km/h)" or a jetway at abnormal speed or angle; "NDI is necessary if visible indications are seen or not seen"; relies on "reasonable expectation that such events will be reported" | [FAA/NIAR workshop deck](https://faa.niar.wichita.edu/Portals/0/HEWABI%20FAA%20Recap%203_31_15.pdf) | 2015-09-16 / 2026-12-20 | Boeing presentation to an FAA workshop; text checked. Current manual revision not seen |
| C16. GSE impacts on composite may leave damage "invisible from a naked-eye inspection"; six accelerometers on an A350 located 50% of impacts within 2 m. FSF: composite returns to shape and "the damage underneath is invisible" | [Comptes Rendus Mécanique](https://comptes-rendus.academie-sciences.fr/mecanique/item/10.5802/crmeca.12.pdf); [FSF](https://flightsafety.org/asw-article/covering-the-ground/) | 2020-09-17; 2012-08-13 / 2026-12-20 | Peer-reviewed research (Airbus co-authors); text checked. Aircraft-side sensing, not GSE |
| C17. AHM 913 as quoted: GSE "must have the ability to automatically and immediately stop if actual contact is made with aircraft" and "must have facility to record all occasions when it had automatically stopped due to unintended contact" | [Tri-Logical patent US11926300B2](https://patents.google.com/patent/US11926300B2/en) | Granted 2024-03-12 / 2026-12-20 | Patent background quoting the standard; read. AHM text itself paywalled; edition not stated |
| C18. eGSE programme: AHM "advises the use of Enhanced GSE as a best practice"; fleet declarations mandatory at ISAGO-accredited locations from April 2025; recognition "will NOT affect the station accreditation"; first phase belt loaders, ULD loaders, stairs; collects fleet makeup, not events. Its "% reduction" table is internally inconsistent (labels 80–86% as reduction, computes risk as 80% of the original) | [Programme page](https://www.iata.org/en/programs/ops-infra/ground-operations/ground-support-equipment/enhanced-gse-recognition-program/); [Programme PDF v1.67](https://www.iata.org/contentassets/f135f60f52e9495d9a6bb09aab8e39e7/enhanced-gse-recognition-program---detail-info-and-participation-v167.pdf); [IATA release](https://www.iata.org/en/pressroom/2025-releases/2025-05-13-02/) | 2024–2025 / 2026-12-20 | Primary; read (agent) and PDF text checked by lead. Reduction figures are estimates |
| C19. An IATA manager is quoted saying IATA "now requires" proximity sensors on GSE interfacing with aircraft, and that the sensor only warns; conflicts with IATA's "best practice" wording | [Airside International](https://airsideint.com/issue-article/how-enhanced-gse-reduces-damage-on-the-ground/) | Autumn 2025 / 2026-12-20 | **Snippet only** (bot-blocked); agent |
| C20. AHM 47th edition (2027) distinguishes "active and passive aircraft damage reduction systems" and requires risk assessment across aircraft types; IGOM adds a no-touch policy for GSE not designed to touch the aircraft | [IATA AHM page](https://www.iata.org/ahm); [AviationPros](https://www.aviationpros.com/ground-support-worldwide/ground-handling/news/55403453/iata-updates-ground-operations-standards-for-autonomous-gse-and-ramp-safety) | 2026; 2026-09-09 / 2026-12-20 | Read (agent) |
| C21. Delegated Regulation (EU) 2025/20 applies from 27 March 2028; occurrence reports to authority, aerodrome and aircraft operator within 72 hours; procedures for "inspection of aircraft exterior… prior to aircraft arrival and departure"; "A no-touch policy shall be applied unless the GSE is equipped with proximity or self-levelling sensors". Implementing Regulation 2025/23 covers the authorities | [EUR-Lex 2025/20](https://eur-lex.europa.eu/eli/reg_del/2025/20/oj/eng/pdf); [EASA release](https://www.easa.europa.eu/en/newsroom-and-events/press-releases/ground-handlings-importance-aviation-safety-recognised-new-rules) | 2025-03-07 / 2026-12-20 | Primary law; text checked |
| C22. Regulation 376/2014 Article 4(6)(g) makes ground-handling staff reporters; 2015/1018 Annex IV 2.3(12): "Damage to aircraft by ground handling equipment or vehicles including previously unreported damage" | [376/2014 Art. 4 (UK-retained text)](https://www.legislation.gov.uk/eur/2014/376/article/4); [2015/1018](https://eur-lex.europa.eu/eli/reg_impl/2015/1018/oj/eng) | 2014; 2015 / 2026-12-20 | Primary law; read (agent). UK-retained copy of 376/2014 |
| C23. US: NTSB 830.2 excludes dents and small punctures from "substantial damage"; 14 CFR 121.703 puts defect reports on the carrier; "there is no federal ramp safety standard"; FAA ramp-worker call to action focuses on jet blast and ingestion | [49 CFR 830.2](https://www.law.cornell.edu/cfr/text/49/830.2); [14 CFR 121.703](https://www.law.cornell.edu/cfr/text/14/121.703); [TTD](https://ttd.org/policy/policy-statements/faa-must-swiftly-implement-overdue-ramp-worker-safety-actions-required-by-reauthorization-law/); [FAA readout](https://www.faa.gov/newsroom/faa-ramp-worker-safety-listening-session-readout) | Current; 2025 / 2026-12-20 | Regulations read (agent); FAA item snippet only |
| C24. SGHA 8.5: handler indemnifies for aircraft damage caused by its negligence up to the carrier's hull deductible, "not, in any event, exceed USD 1,500,000"; incidents below USD 3,000 not indemnified; 8.1 general waiver; 5.7 report "immediately all loss or damage… noticed". 2023 changes listed by IATA include Article 5.10 (IGOM) and nothing on 8.5. Article 8 "in no way provides that a Handling Company carries any substantial financial risk" | [SGHA 2013 copy](https://lawinsider.com/contracts/g0EGcZuLFNy); [Gallagher Plane Talking](https://www.ajg.com/uk/-/media/files/gallagher-uk/news-insights/gallagher-aerospace-plane-talking-october-2019.pdf); [IATA Knowledge Hub](https://www.iata.org/en/publications/newsletters/iata-knowledge-hub/what-is-the-iata-standard-ground-handling-agreement-sgha-and-what-has-changed-in-the-latest-edition) | 2013; 2019-10; 2022-11-11 / 2026-12-20 | Contract text (2013 edition, third-party copy; agent); Gallagher text checked; SGHA 2023 wording not seen |
| C25. Hull deductibles "from USD 100,000 to USD 1 million"; handlers "can limit the claim to a minimum, or simply have the claim rejected"; some airlines "nearly never claim" even at about USD 1M; consequential loss 4–10 times direct | [AviationPros, Busk](https://www.aviationpros.com/gse/article/12107192/the-impossible-balance-of-managing-ground-handling-insurance-premiums-and-claims) | 2015-08-26 / 2026-12-20 | Practitioner quotes; read. Old; one source |
| C26. "Airlines typically self-insure most of their non-catastrophic, attritional losses"; contractors "almost never liable for consequential damages" | [FSF, They've Got You Covered](https://flightsafety.org/asw-article/theyve-got-you-covered/) | 2013-11-01 / 2026-12-20 | Trade article; read. Old |
| C27. FSF summit breakout (Lisbon, November 2025) approved a working group of FSF, airlines, insurers and brokers on ground-damage attritional losses (about USD 5B a year); underwriters want "standardised safety metrics" | [Gallagher](https://specialty.ajg.com/plane-talking/safety-a-common-goal) | 2025-12-23 / 2026-12-20 | Broker newsletter; read. Interest, not spend |
| C28. Alaska: Samsara cameras on 250+ GSE at Seattle since May 2024; "every drivable piece of Alaska-owned GSE" by end-2026; footage reviewed after collisions; proposed by its Director of GSE. Swissport North America: fleet-wide gateways and dash cams; 60% fewer incidents and 23% less vehicle damage in 18 weeks | [AviationPros on Alaska](https://www.aviationpros.com/ground-support-worldwide/airlines/article/55330117/alaska-airlines-uses-ai-driven-technology-to-transform-ramp-safety-culture); [Samsara release](https://www.samsara.com/company/news/press-releases/Aviation-Industry-Success) | 2025-12-02; 2025-12-10 / 2026-12-20 | Trade press and vendor release; read. Statistics supplied by customers |
| C29. Samsara 360 Camera for operated equipment names belt loaders and bag tugs; detects "harsh impacts", which pull video into the Safety Inbox; asks "When a belt loader hits an aircraft, was the brake engaged?". Coverage quotes Alaska on "damage to aircraft" | [Samsara blog](https://www.samsara.com/blog/an-industry-first-samsara-provides-ai-safety-to-forklifts-off-highway-equipment-and-airport-ground-support); [Highways Today](https://highways.today/2026/11/13/samsara-360-degree-ai-camera/) | 2026-11-12 / 2026-12-20 | Vendor blog read; coverage snippet only |
| C30. Samsara's aviation lead: phone use, speeding and hard braking are "the precursors to aircraft contact"; "bumping aircraft during loading" and too much force in pushback could be detected by trained cameras and AI; "Collision prevention is just the beginning" | [AviationPros Q&A](https://www.aviationpros.com/ground-support-worldwide/ground-handling/article/55352097/using-ai-to-reduce-risk-on-the-ramp-a-qa-with-samsaras-johan-land) | 2026-01-21 / 2026-12-20 | Vendor interview; read. Stated direction, not a release |
| C31. JBT loaders: radar slows, sensors auto-brake, touch bumpers stop on contact; "if the contact is too forceful… locked in position until a supervisor can assess potential damage" | [Sensata/Preco application note](https://gvzcomp.it/images/files/Application-Notes/Preco%20Application%20Note%20-%20JBT%20Corporation.pdf) | 2021 / 2026-12-20 | Supplier note; read (agent). Fleet share unknown |
| C32. Tri-Logical BodyGuard keeps a "fully auditable trail" of incidents and near misses, linked to the safety system; used at QAS (Swissport). ASO SENTIR bumper detects "a touch or a crash" | [Tri-Logical](https://www.trilogical.com/bodyguard/); [AviationPros on ASO](https://www.aviationpros.com/gse/gse-technology/product/21158246/aso-safety-solutions-sentir-bumper) | ~2019; ~2020 / 2026-12-20 | Vendor pages; Tri-Logical read (agent), ASO snippet only |
| C33. Vehicle impact loggers, none labelling aircraft contact: ACG (impact plus gyro, operator ID, lockout); TLD LINK ("contacts or shocks involving GSE"; third-party feed announced 2018); Proemion ("impact detection", against "unjustified liability claims"); Adveez (shock detection); EBIS (impact map with operator); Motive; Agereh. Undagrid tracks location; Blackhawk.io manages 10,000+ GSE assets at 60+ airports with no impact feature | [AviationPros on ACG](https://www.aviationpros.com/gse/gse-parts-components/gse-parts-accessories/article/21146562/protect-equipment-from-abuse); [TLD](https://www.tld-group.com/?p=4791); [Proemion](https://www.proemion.com/en/solutions/industry/ground-support-equipment.html); [Adveez](https://www.aviationpros.com/ground-support-worldwide/gse/product/55396477/gse-expo-preview-adveez-localeez-telematics-platform-connected-fleet-data-drives-smarter-gse-operations); [EBIS](https://www.aviationpros.com/gse/article/55041863/telemetrys-ability-to-enhance-communication-between-ground-ops-and-maintenance); [Motive](https://gomotive.com/blog/aviation-ground-ops-fleet-safety/); [Undagrid](https://www.undagrid.com/); [Blackhawk.io](https://www.aviationpros.com/ground-support-worldwide/gse/news/55408057/blackhawkio-connects-more-than-10000-gse-assets-across-global-airport-network) | 2018–2026 / 2026-12-20 | Vendor and trade pages; mostly read (agent; Blackhawk by lead). Absence of a feature on a page is not proof |
| C34. Oshkosh iOPS reads bridge-controller faults and docking status, reports GSE "collisions", optional 7-day video; Jetway touch switches stop the bridge on contact; TK Elevator MAX Automate has no public contact logging; CIMC uses ultrasonic and mm-wave anti-collision; log ownership not stated | [Oshkosh iOPS](https://oshkoshaerotech.com/products-and-services/airport-operations-maintenance-and-services/iops-intelligent-monitoring); [Oshkosh gate safety](https://oshkoshaerotech.com/customer-care/safety/gate-equipment); [TK Elevator](https://www.tkelevator.com/global-en/newsroom/press-releases/tk-elevator-showcases-unified-smart-apron-ecosystem-for-airport-operations-at-passenger-terminal-expo-london-2026-195648.html); [ICAO WP/180](https://www.icao.int/sites/default/files/Meetings/2024/AN-CONF-14/WP/wp_180_en.pdf) | 2023–2026 / 2026-12-20 | Vendor pages read (agent); CIMC snippet only |
| C35. Assaia alerts on speeding, stand clear, chocks, cones, restricted areas; no aircraft-damage detection; "exploring" mixed sensors for "aircraft damage due to collisions"; case study aims "not to single out individuals". ADB SAFEGATE: AI docking and FOD; bought Synaptic Aviation (apron-video events) | [Assaia safety article](https://www.assaia.com/resources/how-technology-can-increase-safety); [Assaia roundtable](https://www.assaia.com/resources/airlines-collaborate-with-safety-roundtable); [Assaia case study](https://assaia.com/resources/real-time-safety-alerts-case-study); [Pulse 2.0 on Synaptic](https://pulse2.com/adb-safegate-synaptic-aviation-acquisition-adds-ai-aircraft-turnaround-intelligence/) | Undated; 2026-11-11 / 2026-12-20 | Vendor pages read by lead; Synaptic item read (agent) |
| C36. Sotereon.AI "Apron Overwatch" (Tampa) preserves evidence; Çelebi CompliAI reports incidents "in under 60 seconds"; SAFVR routes exclusion-zone breaches to the "responsible handler"; OxMaint claims contact alerts and "unambiguous" attribution with no mechanism, vendor or customers | [International Airport Review](https://www.internationalairportreview.com/digital-and-automation/how-tampa-international-airport-is-bringing-operational-certainty-to-the-modern-apron/2136441.article); [Air Cargo Week](https://aircargoweek.com/?p=96831); [SAFVR](https://www.safvr.com/industries/aviation); [OxMaint](https://oxmaint.com/industries/aviation-management/computer-vision-ramp-software-for-damage-safety-2026) | 2025-11 to 2026-09 / 2026-12-20 | Read (agent; OxMaint by lead). Early-stage or marketing claims |
| C37. No relevant product found for Searidge, Smart Airport Systems, Aerobahn, INFORM, Amadeus, Sabre, Bluebotics, Kinexon, Pozyx, Litum, Inpixon, Zone Defense, Orlaco, Mallaghan or Textron telematics; no in-house contact detection disclosed by Menzies, dnata, WFS, SATS, Aviapartner, Delta, United, Emirates, Qantas, KLM | [Working notes](../sources/2026-12-20-vet-aircraft-contact-verdict-notes/notes.md) | 2026-12-20 | Absence after one or two searches each (agent) |
| C38. Mainblades, Donecle (€10M raised April 2026) and dentCHECK detect and map dents; Sedgwick at IATA's risk forum showed AI dent mapping; none attributes cause | [DroneLife](https://dronelife.com/2026/04/16/donecle-raises-e10-million-to-expand-drone-based-aircraft-inspection-platform/); [Sedgwick deck](https://www.iata.org/contentassets/95b2519185af4d5aac1bd21043bcd3d1/dean_hawley_sedgwick_ai.pdf) | 2026-04-16; 2026-03-05 / 2026-12-20 | DroneLife snippet only; Sedgwick read (agent) |
| C39. Airbus patent US9676493B2 estimates which GSE caused damage by correlating damage with GSE configuration and status data; lapsed for unpaid fees 2025-07-21 | [Google Patents](https://patents.google.com/patent/US9676493B2/en) | Granted 2017 / 2026-12-20 | Patent record; read (agent) |
| C40. IATA Ground Damage Database: "Report Type" Reported vs Found (arrival, servicing, walkaround, departure), "Previous Station", "Source of Damage" may be "Unknown"; airlines upload batch files | [GDDB Schedule D v15.1, ICAO-hosted](https://www.icao.int/sites/default/files/SMI/TrainingDocs/Chapter%205%20Safety%20Data%20Collection%20and%20Processing%20Systems/5.3-3-IATA-GDDB-Schedule-D-v15.1-Final.doc) | 2018 / 2026-12-20 | Primary schema; read (agent). May have been updated since |
| C41. Hong Kong airport authority has tracked "all vehicles and motorised equipment on the airside" since November 2015; up to 5,000 units; location, speed, status, driver ID; operators with own systems must feed ID, location and speed; no impact data | [HKIA sustainability report](https://www.hongkongairport.com/iwov-resources/html/sustainability_report/eng/SR1617/ourFutureAirport/capacityEnhancement/2rs.html); [gpsgate](https://gpsgate.com/blog/digi-mobi-hong-kong-airport); [Airside International](https://www.airsideint.com/issue-article/keeping-in-touch/) | 2016/17; 2024-10 / 2026-12-20 | HKIA and Airside snippet only; gpsgate is a vendor blog, read (agent) |
| C42. Swissport about 14,500 motorised units, 55% electric target by 2032, global head of fleet uses "telematics providers, OEMs" data; dnata over 8,000 motorised GSE (2024) plus 800 in 2025; Menzies 347 airports in 65 countries; ACI 2025 dataset 2,817 commercial airports; Changi tracks 4,000+ airside vehicles | [Swissport release via AviationPros](https://www.aviationpros.com/ground-support-worldwide/ground-handling/press-release/55300607/swissport-makes-15-billion-investment-in-fleet-electrification-over-five-years); [AviationPros on Swissport](https://www.aviationpros.com/ground-support-worldwide/ground-handling/article/55410612/swissports-david-fernandez-on-the-next-evolution-of-gse-fleet-management); [dnata](https://www.dnata.com/media-centre/dnata-to-expand-airside-fleet-with-800-new-units-in-us-110-million-rollout-in-2025/); [Menzies annual review](https://menziesaviation.com/wp-content/uploads/2026/04/Menzies-Aviation-Annual-Review-Sustainability-Report-2025.pdf); [Air Journal on ACI](https://www.air-journal.fr/en/2026-09-26-global-airport-traffic-a-record-9-8-billion-passenger-movements-in-2025-according-to-aci-world-5281582.html); [Tech Coffee House](https://techcoffeehouse.com/2026/10/12/wireless-logic-iot-network-tracks-changi-airport-vehicles/) | 2024–2026 / 2026-12-20 | Swissport interview read; other rows **snippet only**; company figures |
| C43. Generic fleet telematics US$10–20 basic, US$20–40 mid, US$40–60+ advanced per vehicle-month; asset trackers US$5–15; no GSE-specific price found | [GPS Insight](https://www.gpsinsight.com/blog/what-is-the-cost-of-telematics/?amp=1) | Undated / 2026-12-20 | **Snippet only**; vendor blog; not GSE |
| C44. ISAGO set up in 2008 "at request of airlines to address ground damage"; 226 HQ registrations in 2024; revamped 2025; voluntary, used in oversight by over 50 regulators and airports | [IATA slides](https://www.iata.org/contentassets/e28d00ea3ba54be5a9ec5b34347d1c22/20250925_1100_marc-volkl_approved.pdf); [IATA release](https://www.iata.org/en/pressroom/2025-releases/2025-05-13-02/) | 2025-10-01; 2025-05-13 / 2026-12-20 | Primary; read (agent) |
| C45. Estimate: 250,000–600,000 motorised GSE worldwide; add-on at US$3–10 per unit-month on every unit gives US$9M–72M a year; value route (one-third of US$5B, or US$0.5B under Qatar-level culture, times 1–3%) gives about US$5M–45M | This report, from C01, C07, C08, C41–C43 | 2026-12-20 | **Estimate**; fleet count assumed (1,000–2,500 units at the 200 largest airports plus a tail); low confidence |

## Implications

- **The lessons held again.** The gap at product level was real, but the decision was already split between a hardware rule and an incumbent's review loop. Checking standards (AHM 913) and horizontal fleet platforms (Samsara), not only aviation specialists, is what found this.
- **The hunter's "equipment-on-asset boundary" pattern is still useful,** but the boundary has to cross where the data sits. Here the equipment owner holds the data and also bears the blame, so the boundary does not create a willing buyer.
- **If ramp safety stays of interest,** the real per-item judgment is attribution of found damage. Its blocker is whether airlines pay to recover costs, not the technology.

## Open questions

- Does any airline pursue ground-damage recoveries systematically, and what share of found-later damage does it attribute today?
- Do GSE impact sensors register low-speed fuselage contact at all? No data were found either way.
- What does the AHM 913 contact-stop record contain, and can it be read remotely?
- Does SGHA 2023 Annex B, or any airline's service-level agreement, require handlers to share telematics after damage?
- Who owns boarding-bridge controller logs at airports outside the US?
- What is "AHM 914"?
