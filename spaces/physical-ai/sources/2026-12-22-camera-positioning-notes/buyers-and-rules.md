# Camera positioning for drones: who would pay, how much, how soon, and under which rules

- **Date:** 2026-12-22
- **Type:** research notes, for a deep dive
- **Scope:** navigation only. Targeting and weapon guidance are left out.

**Desk research only: no buyer was contacted and nothing was tested. Estimates and opinions are labelled. The export and security section is research, not legal advice.** It builds on the [2026-12-19 navigation notes](../2026-12-19-gnss-denied-navigation-notes/) and does not repeat them. Codes such as [B01] point to the evidence table.

## Summary

- **Verdict (opinion): no realistic civil first buyer was found for a team of two or three.** Civil jamming harm is real, but no civil contract, tender or price for camera positioning turned up.
- **Best first buyer to test (opinion): a small or mid-size maker of fixed-wing or vertical-takeoff drones for surveillance, mapping or cargo.** It should have no camera positioning of its own and a customer already asking for it.
- **Price evidence is thin and spread 50 to 1.** A camera module that tracks movement lists at US$399 [B01]. Vermeer's chief executive puts its add-on at about US$20,000 per aircraft [B02]. No royalty or licence price was found.
- **Time to first money (estimate):** two to four months for a small paid evaluation by a drone maker, and 6 to 12 months or more for a government award.
- **The biggest volumes sit outside our scope.** The largest US programme found buys one-way attack drones at US$3,000–5,000 each [B03]. For those drones, navigation is close to weapon guidance.
- **Biggest barrier:** ownership and nationality rules decide which public money is available. US defence funding can also place the product under US arms-export rules [B12].
- **No relevant grant call was found open on 2026-12-22.**

## 1. Buyers compared

Time to first money is an estimate throughout.

| Buyer | Does GPS loss hurt them? | Who holds the budget, and how they buy | Time to first money | What they ask of suppliers |
|---|---|---|---|---|
| **Drone makers** | **Yes, through lost sales.** US and UK military calls have asked for flight without GPS [B03, B09] | Engineering or product head. Evaluation, then integration, then units | **2–4 months** for a paid test; 9–18 for volume | Works with their autopilot, low weight and power, flight evidence, clean parts origin |
| **Autopilot makers** | Indirectly | Product head. Licence or partnership | 4–9 months | Stable interface and support. Several already bundle their own (see the 2026-12-19 incumbent notes) |
| **Military units** | **Strongest need** | Unit or innovation funds; prototypes first | 3–9 months for a trial; payment uncertain | Field testing and trusted ownership. Theseus had a US Special Forces testing agreement but no US military deal as of April 2025 [B04] |
| **Defence ministries** | Strong | Programme offices; competitions and prototype contracts | 6–24 months | Eligibility, security checks, production capacity |
| **Inspection, mapping, energy and ports** | Plausible, but **no dated loss or cancelled job was found** | Operations or drone-programme head | Unknown | Safety case, insurance, no extra pilot work |
| **Agriculture** | **Yes, in Israel.** Spraying drones could not be used in 2023 [B05] | Farm or spraying contractor | Unknown | Centimetre-level accuracy, which map matching does not give |
| **Delivery** | Drivers were disrupted in the Gulf [B06]; no grounded drone service was found | Central engineering team | 12+ months | Aviation-grade safety evidence |
| **Drone light shows** | **Best-documented civil losses** (section 2) | Show operator | Unknown | Tight formation at night, often over water. A poor fit for matching a camera view to a map |
| **Public safety** | No jamming loss found | Police, rescue or border agency; tender | 9–18 months | Approved drones and simple operation |
| **Critical-infrastructure owners and airports** | Money found goes to **detecting and stopping** drones, not guiding them [B07] | Security head; tender | 12+ months | Certification and integration with authorities |

**Reading the table (opinion):** the people hurt most are military users, but the buyer a tiny team can reach fastest is the company selling drones to them.

## 2. Civil demand: spending or concern?

### Documented harm

| Place | What happened | Does camera positioning fix it? (opinion) |
|---|---|---|
| **Israel, 2023** | GPS-based spraying drones were unusable or unreliable. Farms went back to tractors and flags [B05] | **Mostly no.** Spraying needs far finer accuracy |
| **Finland, 2026** | The regulator says interference may affect drones near the border and further inland. It gives no count of affected flights [B08] | Possibly, for long flights over land |
| **Norway, Finnmark** | Jamming is so common that authorities stopped asking for reports [B10]. No drone operator loss was found | Unknown |
| **Gulf, 2026** | Delivery drivers and more than 1,650 ships were affected [B06]. No drone operator loss was found | Unknown |
| **Sydney, May 2026** | About 89 show drones fell. The operator blamed a change in the radio environment and said it was not deliberate [B11] | No |
| **Budva, January 2026** | A 600-drone show failed; a jammer is suspected, not proven [B13] | No |
| **Hong Kong, 2018** | About 40 show drones fell into the harbour [B14]. One report puts damage at HK$1M [B15] | No |
| **Black Sea and India** | No civil drone loss was found in this pass | — |

**Be careful with "jamming" as a cause.** GPS World reported likely GPS interference when more than 350 drones were lost in Melbourne in 2023 [B16]. From memory, the Australian safety investigator later pointed to wind. Its report could not be opened, so this needs checking.

In the UK investigator's February–March 2026 list, one of three drone occurrences involved a GPS warning. Jamming was not mentioned [B17].

### Rules

- **US, Part 108:** still not final. The White House has held it since 10 July 2026, and the FAA missed the 7 December deadline [B18].
- **The proposal asks for a result, not a GPS backup.** It requires positioning good enough to keep a safe distance and names no technology. The final wording is unknown (see [test and standards notes](../2026-12-19-gnss-denied-navigation-notes/test-standards-and-programmes.md)).
- **Europe:** no rule was found that requires a non-GPS backup on drones. Published drone navigation guidance covers satellite navigation only (same notes).

### Insurers

- No drone insurer was found that requires a GPS backup or offers a discount for one.
- One guide says many policies already cover drones that fly away because of GPS interference [B19]. If so, the insurer carries part of the loss and the operator has less reason to pay.

### The spending test

| Real money found | Concern only |
|---|---|
| US attack-drone programme: US$450M in its third phase [B03] | Regulator warnings to drone operators |
| Finnish border counter-drone system: €76M available [B07] | Part 108 as a reason to buy |
| US Army order for Skydio drones with built-in camera navigation: over US$52M [B20] | Insurer pressure |
| Air Force small-business funding: Vermeer has over US$7M in public awards [B02] | Baltic and Nordic commercial operators |

**A simple civil value check (estimate):** a US$30,000 drone with a 1% yearly chance of loss from jamming has US$300 a year at risk. A US$1,200 yearly subscription needs a 4% chance, or a large cost from cancelled work.

## 3. Prices and volumes

| Reference | Price | What it tells us |
|---|---|---|
| UNIBIRD N200M module | US$399 [B01] | Tracks movement without a map, with a claimed error within 2%. This sets a low anchor |
| Auterion strike kit | About US$1,500 (**estimate** in the 2026-12-19 notes) | Does more than navigation, so it is not a clean comparison |
| Vermeer add-on | About US$20,000 per aircraft [B02] | Chief executive's claim, reported second-hand; no volume given |
| Skydio X10D, whole drone | About US$17,000–21,000 [B20] | Camera navigation is included, not sold separately |
| US attack drones, whole drone | US$3,000 and US$5,000, fixed [B03] | At 10% of the price, navigation gets US$300–500 (**estimate**) |

**Not found:** a royalty rate, a per-drone software licence, or a public contract for a stand-alone camera navigation module with a unit count.

### What it takes to reach US$1M and US$10M a year (estimates)

| Price to us | Units for US$1M | Units for US$10M | Fit |
|---|---:|---:|---|
| US$100 royalty per drone | 10,000 | 100,000 | Needs mass programmes, mostly attack drones |
| US$400 module | 2,500 | 25,000 | Competes with a US$399 product; hardware margin is thin |
| US$1,500 software and module | 667 | 6,667 | Plausible for mid-size drones |
| US$5,000 per aircraft | 200 | 2,000 | Larger surveillance or cargo aircraft |
| US$20,000 per aircraft | 50 | 500 | Needs Vermeer-level proof |
| US$1,200 a year per civil drone | 834 | 8,334 | No evidence of willingness to pay |
| US$50,000 paid integration | 20 | 200 | Service work; useful at the start only |

**Most believable path (opinion):** two or three paid integrations, then US$1,500–5,000 per aircraft. US$1M a year is possible with a few drone makers. US$10M needs a military programme or many makers.

## 4. Small-company routes

| Route | Typical award | Who can apply | Open on 2026-12-22? |
|---|---|---|---|
| **US SBIR/STTR** | Up to US$335,937 in Phase I and US$2,239,578 in Phase II without a waiver [B21] | More than 50% owned by US citizens or permanent residents, with some fund-owned exceptions for SBIR [B22]. Foreign ties are screened [B23] | Programme renewed to 2031 [B23]. **No matching open topic found.** The last close match closed 28 January 2026 [B24] |
| **US DIU** | Prototype contracts; no typical value found | Any company may answer; DIU aims to reply within 30 days [B25] | **No commercial call open.** One drone-swarm prize runs to 11 January 2027 and is not a navigation call [B26] |
| **Drone Dominance** | Fixed-price drone orders | Must show capacity for 8,000 drones in five months [B03] | **Closed** 12 October 2026. Attack drones, so out of scope |
| **NATO DIANA** | €100,000, then up to €300,000 more | Based in a NATO country, and majority owned and controlled by NATO-country nationals [B27] | **Closed** 3 July 2026. Next date not found |
| **EU EDF/EUDIS small-company calls** | Up to €5M (research) or €6M (development) per project | At least three companies from three member states; no single applicants [B28] | **Closed** 29 September 2026. The 2027 dates are not published |
| **UK Defence Innovation** | Not confirmed | Not confirmed | **No open match found.** An earlier call wanted drone navigation without GPS, 50 m at minimum and 5 m as the goal [B09] |
| **Ukraine Brave1** | Up to UAH 8M for AI topics including GPS-free navigation [B29] | That call was for Ukrainian-registered firms. A newer €100M+ international scheme accepts foreign teams and requires testing in Ukraine [B30] | AI call **closed** in June 2026. No open navigation call found |
| **India iDEX** | Up to ₹1.5 crore, about US$160,000–175,000 (**estimate**) [B31] | Indian startups, small firms and individual innovators. The foreign-shareholding limit was not found | Round 14 **closed** 4 May 2026 |

**What this means for founders:**

- **US visa holders** without permanent residency cannot hold the majority of an SBIR company under the individual-ownership test.
- **Indian nationals** do not count toward DIANA's NATO-ownership test. India is not a member.
- **Odds are long in Europe.** The 2026 small-company calls drew 279 and 54 proposals. The 2025 calls funded 16 projects in total [B28].
- **Time from application to cash (estimate):** 4–9 months for most grants, and over a year for EDF.

## 5. Export and security rules, at a high level

| Place | What matters |
|---|---|
| **US arms rules (ITAR)** | Navigation systems **developed with US defence funding** can be controlled as military items. One exception covers contracts that state the work is for both civil and military use [B12]. Sharing controlled technical data with a foreign person counts as an export, even inside the US [B32] |
| **US commercial rules (EAR)** | A rule effective 13 August 2026 eased software controls for drones with under three hours' endurance. Military end-user limits remain [B33]. Giving controlled source code to a foreign person in the US can also be an export [B34]. **The class for our product was not determined** |
| **EU** | Controls cover dual-use exports, brokering and technical assistance. Most items move freely inside the EU [B35]. The regulation text could not be opened, so the military end-use rule needs checking |
| **UK** | Sending controlled technology abroad needs a licence, including by email. Unlisted items can need one because of military end use [B36] |
| **Israel** | The defence export agency handled about 16,000 **marketing** licence applications from January to late November 2026 [B37]. Pitching abroad can therefore need permission before any sale. A new dual-use bill was in draft in March 2026 [B38] |
| **India** | The control list covers autonomous drones and related software [B39]. Whether stand-alone navigation software is covered needs advice |

### Settle these before hiring, sharing code or giving a demo abroad

1. Where the company is registered, who owns it, and each person's citizenship and residency.
2. Whether the first product is civil or military, written down before work begins.
3. A written export classification from a specialist lawyer.
4. Whether to take defence money. If so, ask for the civil-and-military statement in the contract **before signing**.
5. Who can see the code, where it is stored, and whether contractors are abroad.
6. Rights to the map images, including military use.
7. A rule that no foreign demo, file transfer or technical call happens until items 1–3 are done.

## 6. What a ceasefire in Ukraine would change

**Status:** talks were unresolved in mid-December 2026. Three short holiday truces were agreed [B40]. No data was found on drone orders after a ceasefire, so the rest is opinion.

- **Falls first:** urgent Ukrainian buying, battlefield testing and investor excitement.
- **Gets harder:** Ukrainian firms with proven products would look for export customers and push prices down.
- **Probably continues:** US and European rearmament, though with slower buying and more formal testing.
- **Unclear:** jamming in the Baltic and Arctic. It may continue if Russia still wants to protect its bases.
- **Test for us:** if the first customer's order depends on Ukraine, count it as a trial, not as demand.

## 7. First buyer, first use and test

### Ranking of first buyers (opinion)

| Rank | Buyer | Why |
|---|---|---|
| 1 | **Drone makers without their own camera positioning** | Shortest route to a paid test; they own the flight data and the integration |
| 2 | **Military units, reached through a drone maker** | Strongest need; slow and restricted for a new team |
| 3 | **Autopilot makers** | One deal reaches many drones, but several are already rivals |
| 4 | **Long-distance inspection operators near jammed borders** | Best civil fit; no proof of loss or budget yet |
| 5 | **Defence ministries directly** | Large money, wrong size for this team |
| 6 | **Public safety, infrastructure owners and airports** | Spending goes to counter-drone systems |
| 7 | **Farming, light shows and delivery** | The accuracy, night or safety need does not match |

### One narrow first use

**When GPS fails, help a fixed-wing surveillance or mapping drone hold its route and return home.** Limit it to daylight, over land with recognisable features, using maps loaded before takeoff. It must say "I don't know" when unsure.

Leave out night, open water, snow, precision landing and anything to do with targets.

### Six-week test, under about US$5,000 (estimate)

**No jamming and no new aircraft.** Use recorded flights, hide the GPS track from the software, then compare the two. Jamming needs official permission.

1. **Week 1:** get export advice and choose one country. Use only civil or cleared data.
2. **Weeks 1–3:** hold 15 interviews: eight drone makers, two autopilot makers, and five civil operators near jammed areas.
3. **Weeks 2–5:** ask for three past flights each, with video, motion-sensor data and GPS logs. Return an error report.
4. **Weeks 4–6:** offer a paid integration test at **US$15,000–25,000**, half up front.

| Measure | Continue | Stop |
|---|---|---|
| Can show a dated GPS failure or a lost sale from the past year | 6 or more of 15 | 2 or fewer |
| Companies that share usable flight data | 4 or more | 1 or none |
| Paid tests with a deposit received | **2 or more** | **None** |
| Signed conditional order that states price and quantity | At least one, for US$50,000 or more | None |
| Accuracy on shared flights | Meets the limit the buyer wrote down before the test, on at least 3 of 4 data sets | Misses on most, or gives confident wrong answers |

Anything in between is unclear, not a pass. A free trial, a polite letter or "keep us posted" counts as zero.

**Civil check:** if none of the five civil operators can show a loss over US$10,000, drop the civil story.

### Interview guide

Ask about the past first. Do not describe the idea until question 9.

1. Tell me about the last flight where position or GPS went wrong. When was it?
2. What did the drone do, and what did the pilot do?
3. How did you find the cause? Can we look at the log?
4. What did it cost in equipment, crew time, refunds or a lost customer?
5. How often did it happen in the past 12 months?
6. What have you bought, built or tried since? What did you pay?
7. Has a customer, regulator or insurer asked for flight without GPS? May I see the wording?
8. Who approved the last navigation or sensor purchase? How long did it take?
9. **Now describe the idea in two sentences.** What would stop you from using it?
10. What error, weight, power and price would you accept?
11. Will you share three flights this week?
12. Will you sign a paid test with those limits? Who else must agree?

## Verdict

| Question | Answer (opinion) | Confidence |
|---|---|---|
| Is there a realistic **civil** first buyer today? | **No** | Medium: the search was limited and mostly in English |
| Is there a realistic **defence-linked** first buyer? | **Maybe:** a drone maker with a customer request in hand | Low to medium |
| Will this team get two paid tests in six weeks? | About a **15% chance** | Low: a judgement, not a calculation |
| Should the team build the full product now? | **No.** Run the test first | High |

**What would change this:** a founder who already knows a drone maker, a signed request naming flight without GPS, or a civil operator with repeated, costly losses.

## Evidence

"Read" means the page was opened through a page-reading tool that returns a summary. "Snippet" means only a search summary was seen. All were checked on 2026-12-22.

| Code | Claim | Source and date | Read or snippet; limits |
|---|---|---|---|
| B01 | UNIBIRD N200M: US$399, error within 2%, no preloaded maps | [AAP release](https://www.aap.com.au/aapreleases/cision20260317ae09583), 2026-03-17 | Read. Vendor claim |
| B02 | Vermeer: about US$20,000 per aircraft; over US$7M in SBIR and other public funding | [DroneXL](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/), 2026-05-29 | Read. Company claims, price via the New York Post |
| B03 | Drone Dominance Phase III: 60,000 drones plus 40,000 option; US$3,000 and US$5,000 each; US$450M; capacity rule; GPS-free navigation desired; closed | [DroneLife](https://dronelife.com/2026/10/14/drone-dominance-phase-iii-gauntlet-2-5/), 2026-10-14 | Read. Trade press |
| B04 | Theseus: special-forces testing agreement; no US military deal at that time | [TechCrunch](https://techcrunch.com/2025/04/17/defense-tech-theseus-landed-y-combinator-the-us-special-forces-and-4-3m-from-a-tweet), 2025-04-17 | Read. The company's [YC page](https://ycombinator.com/companies/theseus) (read, undated) claims later sales to special forces and others; no value given |
| B05 | Israeli spraying drones unusable without GPS; tractors and flags used | [Calcalist](https://www.calcalistech.com/ctechnews/article/q9msjj6cb), 2023-12-25 | Read. A few farms; no money figure |
| B06 | Gulf drivers disrupted; more than 1,650 ships affected on 7 March | [Rest of World](https://restofworld.org/2026/gps-disruption-gulf-gig-workers/), 2026-04-02 | Read. No drone operators covered |
| B07 | Finnish Border Guard counter-drone system, €76M available | [Nordic Defence Sector](https://nordicdefencesector.com/en/article/finland-selects-consortium-for-drone-defence), 2026 | Snippet |
| B08 | Interference may affect drones near the border and inland | [Traficom](https://traficom.fi/en/news/interference-affecting-mobile-communications-and-satellite-navigation-services-continues-finland), 2026-04-21 | Read. Regulator; no drone count |
| B09 | UK call for drone navigation without GPS, 50 m minimum and 5 m goal | [UKDI Cycle 7](https://www.gov.uk/government/publications/competition-innovation-support-to-operations-phase-3-cycle-7/competition-document-innovation-support-to-operations-phase-3-cycle-7), 2026 | Snippet. The page-reading tool declined this page, so award size and eligibility are unconfirmed |
| B10 | Finnmark authorities stopped asking for jamming reports | [High North News](https://highnorthnews.com/en/stops-registering-gps-disruptions-finnmark-northern-norway), date not checked | Snippet |
| B11 | About 89 show drones fell in Sydney on 25 May 2026 | [DroneXL](https://dronexl.co/2026/06/02/vivid-sydney-drone-shows-after-crash/), 2026-06-02 | Read. Cause is the operator's account |
| B12 | US defence-funded navigation development is controlled, with an exception for contracts naming civil and military use | [22 CFR 121.1, Category XII(d)(6)](https://www.law.cornell.edu/cfr/text/22/121.1), current copy | Read in part, as a summary. Counsel must check the wording |
| B13 | Budva show failure; jammer suspected | [GPS World](https://www.gpsworld.com/jammer-suspected-as-cause-of-budva-drone-show-disaster/), 2026-01-21 | Read. Not proven |
| B14 | About 40 drones fell in Hong Kong | [Coconuts](https://coconuts.co/?p=951275), 2018-10-29 | Read. Cause was under investigation |
| B15 | HK$1M damage | [Inside Unmanned Systems](https://insideunmannedsystems.com/dozens-of-drones-crash-after-gps-jammed-causing-hk1m-in-damages-criminal-investigation-launched/), 2018 | Snippet. Page blocked |
| B16 | More than 350 drones lost in Melbourne; interference called likely | [GPS World](https://www.gpsworld.com/hundreds-of-uavs-lost-during-melbourne-show/), 2023 | Read. The wind explanation is from memory; [ATSB report](https://www.atsb.gov.au/publications/investigation_reports/2023/report/ao-2023-033) blocked |
| B17 | One of three listed UK occurrences had a GPS warning | [AAIB](https://www.gov.uk/government/publications/aaib-record-only-uas-investigations-reviewed-february-march-2026/aaib-record-only-uas-investigations-reviewed-february-march-2026), 2026 | Read. Tiny list, one investigation type |
| B18 | Part 108 not final; deadline missed | [UAV Coach](https://uavcoach.com/faa-misses-part-108-deadline/), 2026-12-07 | Read |
| B19 | Many drone policies cover GPS-interference flyaways | Search summary of drone-insurance guides, such as [Drone U](https://www.thedroneu.com/blog/drone-insurance-guide/), undated | Snippet. The exact source page was not confirmed, and no policy wording was read |
| B20 | Skydio: over 2,500 drones for over US$52M; camera navigation built in | [DroneXL](https://dronexl.co/2026/03/22/skydio-x10d-army-52-million-order), 2026-03-22 | Read. Price per drone is implied |
| B21 | SBIR award ceilings | [SBIR.gov](https://www.sbir.gov/about), figures as of 2026-10-16 | Read. Ceilings, not typical awards |
| B22 | SBIR/STTR ownership rules | [13 CFR 121.702](https://www.law.cornell.edu/cfr/text/13/121.702), current copy | Read |
| B23 | SBIR renewed to 2031; foreign ties screened | [Crowell](https://www.crowell.com/en/insights/client-alerts/sbirsttr-programs-reauthorized-after-six-month-lapse), 2026-04 | Read. Law-firm summary |
| B24 | Air Force camera-navigation topic closed 28 January 2026 | [Topic listing](https://console.sweetspotgov.com/sbirs/b0399b98-37c5-58d5-b050-548d22f22f86), 2026-01 | Snippet. Which listing carries this date was not confirmed |
| B25 | DIU open to any company; reply within 30 days | [DIU](https://www.diu.mil/work-with-us/companies), undated | Read. Foreign ownership not addressed |
| B26 | DIU open calls | [DIU](https://www.diu.mil/work-with-us/open-solicitations), live page | Read |
| B27 | DIANA money, ownership test and dates | [Innovate UK Business Connect](https://iuk-business-connect.org.uk/opportunities/nato-defence-innovation-accelerator-diana-2027-cohort/), 2026-06 | Read |
| B28 | EU small-company call rules, sizes and counts | [EUDIS](https://eudis.europa.eu/sme-calls_en), live page | Read |
| B29 | Brave1 AI grants up to UAH 8M for Ukrainian-registered applicants | [Funds for Companies](https://fundsforcompanies.fundsforngos.org/grant/cfps-artificial-intelligence-technologies-grant-program-ukraine/), 2026 | Snippet. June closing date is from the 2026-12-19 notes |
| B30 | Brave International: over €100M, foreign teams, testing in Ukraine | [Ukrainian government](https://www.kmu.gov.ua/en/news/uriad-zaprovadyv-iedynyi-poriadok-i-chitki-pravyla-roboty-z-mizhnarodnymy-partneramy-dlia-rozvytku-oboronnykh-innovatsii-brave-international), 2026-06-27 | Read |
| B31 | iDEX round 14: up to ₹1.5 crore; closed 4 May 2026 | [Internshala](https://internshala.com/competitions/disc-14-defence-india-startup-challenge/), 2026 | Snippet. Official site did not load |
| B32 | US arms-rule definition of export | [22 CFR 120.50](https://www.law.cornell.edu/cfr/text/22/120.50), current copy | Read |
| B33 | US drone export change | [Federal Register 2026-16628](https://www.govinfo.gov/content/pkg/FR-2026-08-14/html/2026-16628.htm), 2026-08-14 | Read, as a summary |
| B34 | Source code shared with a foreign person | [15 CFR 734.13](https://www.law.cornell.edu/cfr/text/15/734.13), current copy | Read |
| B35 | EU dual-use rules | [European Commission](https://policy.trade.ec.europa.eu/help-exporters-and-importers/exporting-dual-use-items_en), 2026 | Read |
| B36 | UK rules | [GOV.UK](https://www.gov.uk/guidance/export-controls-military-goods-software-and-technology), current page | Read. Demonstrations not covered |
| B37 | Israeli marketing licence volume | [DroneXL](https://dronexl.co/2026/11/26/israel-defense-exports-startups-deca-iai-rafael-elbit-85-percent/), 2026-11-26 | Read. Applications, not approvals |
| B38 | Israeli dual-use draft bill | [Shibolet](https://www.shibolet.com/en/q1-2026-international-trade-regulation-update-key-developments-and-new-israeli-dual-use-export-control-bill/), 2026 | Read. Later status unknown |
| B39 | Indian controls on drones and software | [Indian trade-control handbook](https://www.mea.gov.in/images/NCSTC-2025-Handbook-on-Indias-Strategic-Trade-Control-System.pdf), 2025 | Snippet, from a search covering several Indian sources. Current wording not confirmed |
| B40 | Talks unresolved; three holiday truces | [Defense Post](https://thedefensepost.com/2026/12/17/kushner-witkoff-talks-ukraine-russia/), 2026-12-17; [Le Temps](https://www.letemps.ch/en/world/war-against-ukraine-our-coverage-from-14-to-16-december-2026), 2026-12 | Snippet |

## Gaps

- No drone maker, operator, insurer or official was contacted.
- **Not found:** licence or royalty prices, a civil buyer, an insurer requirement, or a costed civil inspection, mapping or delivery loss from jamming.
- National tender sites in the Baltics, Poland and Finland were not searched. Local-language coverage was one query.
- UK award size and eligibility, iDEX foreign-ownership limits, and the EU military end-use text were not confirmed.
- The team's location, citizenship and defence contacts are unknown here. They could change the ranking.
- The search limit of 25 was used in full.
