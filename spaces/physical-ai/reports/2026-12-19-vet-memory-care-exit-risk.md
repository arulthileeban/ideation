# The memory-care exit-risk verdict does not survive vetting: elopements happen when alarms are missing, broken or keyed off without a check, so a smarter local verdict does not change the outcome, and its two "must be local" reasons do not hold

- **Space:** Physical AI
- **Date:** 2026-12-19
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: do not add as a stand-alone idea (opinion).** The payer is losing today: elopement claims average about US$304K and one 2026 verdict reached US$110M [M07, M09]. But in the cases found, the failure was a missing or broken alarm, or staff who silenced an alarm without checking. It was not a wrong alarm decision [M03, M10, M12, M13, M14].
- **CMS's own guidance says the alarm is not the control.** Its surveyor guidance for tag F689 says alarms "do not replace necessary supervision" [M05]. A better verdict does not move a citation or a jury (opinion).
- **Both "must run locally" reasons fail.** Cameras in rooms are not banned: state laws govern cameras that residents place, and SafelyYou runs consented in-room cameras with 83–87% opt-in [M19, M23, M24]. Camera-based elopement detection with cloud dashboards is already sold [M20].
- **The decision is owned and its inputs are closed.** Securitas, Intrex, CarePredict and SafeSpace sell door, tag and location alerts; Sage (US$124M raised) and Inspiren (US$225M) fuse room sensors and care records and can add an exit score as a feature [M15–M21]. No public interface to WanderGuard or Arial door events was found [M34].
- **Corrected claim:** "over 1,100 homes cited" counts nursing homes only, comes from a TV investigation and not from the ProPublica article cited, and excludes assisted living and memory care, the idea's buyers [M01, M02].

## Question

Does a local box that fuses door contacts, wander-tag readers, bed and chair sensors, radar, time of day and care-plan context, and uses a small decision model to issue a signed "exit-risk" verdict, have a buyer, a gap against incumbents and a workable business in memory care, assisted living and nursing homes?

The idea is row E2 of the [decision-model opportunities report](2026-12-19-decision-model-opportunities.md). It was tested against three conditions from the earlier vetting round: a real decision that needs judgment, inputs a third party can reach, and a payer who is losing today. Queries, fetch failures and raw findings are in the [working notes](../sources/2026-12-19-vet-memory-care-exit-risk-notes/notes.md). No operators, insurers or vendors were interviewed.

## Findings

### 1. The three conditions

| Condition | Result | Why |
|---|---|---|
| A decision that needs judgment, not a rule | **Mostly fails** | "Tagged resident at an open door" is a rule, and incumbents alarm and lock on it [M15]. The judgment part (is this resident exit-seeking tonight?) has no validated method and no labels [M31] |
| Inputs open to a third party | **Fails** | Door and tag events sit in vendor systems; no public interface found [M34]. The alternative is installing a second set of sensors |
| Payer losing today | **Passes, for a different reason** | Operators lose claims and verdicts [M07, M09, M10]. They lose on supervision and response, which a verdict does not supply [M05, M13] |

### 2. Incumbents: who decides what today

| Vendor | Sensing | What it decides automatically | Exit prediction? |
|---|---|---|---|
| Securitas Healthcare (formerly Stanley Healthcare): WanderGuard BLUE, Arial | Bracelets, door controllers, optional locating | Alarms and locks a door when a bracelet approaches; geofence alerts; reporting in Arial [M15] | None found |
| Intrex Rythmos "Wander AI" | Wearable with indoor and outdoor location | Proximity, door-open and door-propped alerts; markets a shift "from reactive to predictive" [M16] | Marketing language only |
| Sage | Room and common-area sensors, "elopement sensors", care-record data | Flags more night-time movement and routine changes; predictive engine "Sage Detect" [M17] | Closest; no elopement accuracy claim found |
| Inspiren (AUGi) | Room device | Bed exit, chair exit, falls [M18] | None found |
| SafelyYou | In-room cameras with consent | Falls [M19] | None found |
| SafeSpace Global | Existing cameras, no wearable | "Real-time elopement detection", cloud dashboards [M20] | Detection, not prediction |
| CarePredict | Wearable and beacons | "Instant alerts if residents enter unsafe areas or elope"; predictive claims cover health only [M21] | No |
| Vayyar Care, NtelCare, KamiCare | Radar; cameras | Falls, bed exit, time in room [M22] | No |

- Nobody found claims a validated exit-seeking prediction. That is a technical gap, but no buyer was found asking for it (opinion).
- Capital is on the incumbents' side: Sage raised US$65M in March 2026 and Inspiren US$70M in September 2026 [M17, M18].
- Not covered: HPCS (no search result), Accushield, Nobi, Ella and Electronic Caregiver (not researched in depth); Sensydia is a cardiac company.

### 3. Elopement data: real harm, rare per site, thinly penalised by regulators

- **Nursing homes.** More than 1,100 of about 15,000 were cited for serious elopement violations between 2020 and August 2024, in more than 1,300 inspections; over 85% followed a complaint; 138 homes were cited after two or more inspections [M01].
- **Assisted living and memory care.** The Washington Post counted more than 2,000 residents who wandered away or were left outside since 2018, with 98 deaths. It called this an undercount because 19 states publish no downloadable reports. The industry replied that deaths were 0.0015% of residents served [M03].
- **Rate per site (estimate, mine).** About 0.008 documented cases per assisted-living community a year nationally (2,000 cases, about six years, 41,465 communities [M03, M04]); about 0.2 reported cases per facility a year in Maine (115 cases, about 190 facilities, three years [M02]). A typical site sees a reported elopement once in 5 to 100 years.
- **Federal penalties are small next to litigation.** Appeal decisions show per-instance penalties of US$10,000–20,780 and per-day immediate-jeopardy penalties of US$3,550–12,210 [M06]. Maine's one federal fine was above US$71,000 [M02]. No national average for elopement was found.
- **State enforcement in assisted living is weak.** Maine sanctioned two facilities for 115 elopements, both with correction plans only; 98 cases got a desk review or no investigation [M02].
- **Claims and verdicts.** CNA's average elopement claim closed in 2021–2023 cost US$303,883, the fifth most severe allegation; falls are 41% of all closed claims [M07]. Earlier CNA editions put assisted-living elopement claims at US$388,048 and counted 46 closed elopement claims [M08]. Verdicts found: US$110M (California, 2026, post-trial motions pending), US$4M punitive (Wisconsin, 2024), US$1.85M capped to US$965,000 (Maryland, 2025), US$342,220 (Virginia, 2025), and a US$1M settlement (North Carolina, 2024) [M09–M11]. The "about US$1M" in the pitch is one case, not a typical figure.

### 4. Regulatory text: alarms are an aid, supervision is the duty

- The federal rule (42 CFR 483.25(d), tag F689) requires "adequate supervision and assistance devices to prevent accidents" [M06].
- CMS surveyor guidance: "While wander, door, or building alarms can help to monitor a resident's activities, staff must be vigilant in order to respond to them in a timely manner. Alarms do not replace necessary supervision, and require scheduled maintenance and testing" [M05].
- The same guidance says bed and chair alarms cause "alarm fatigue", that their efficacy "has not been proven", and that audible ones can count as a restraint [M05]. Bed and chair sensors are two of the idea's inputs.
- F689 applies to nursing homes only. Assisted living is state-regulated and rules are prescriptive, not outcome-based: Georgia requires elopement policies, training, safety devices and photos of at-risk residents; Florida requires two elopement drills a year; Virginia lets a home choose among door alarms, cameras, staff oversight, bracelets or delayed egress; Minnesota requires awake staff around the clock in secured dementia units [M25]. Maine does not require door alarms outside memory care [M02].
- Nothing found requires or rewards a risk score or a signed record (absence of evidence).

### 5. Is the problem false alarms or missed exits? Mostly missed response and missing hardware

- **Indiana, July 2025.** A memory-care resident on WanderGuard left through a patio door. The alarm sounded; an employee shut the door and keyed in the code without checking outside or counting residents. The gate alarm could not be heard indoors, the unit's pagers had been missing for three days, and a red alert on the nursing-station screen went unnoticed. Police found her at a gas station [M13].
- **Wisconsin.** The resident set off a door alarm; staff realised she was gone about seven hours later [M10].
- **Arizona.** The home lacked working alarms on all exit doors before and on the day of a fatal elopement [M12].
- **Other inspection reports.** An alarm sounding for nine minutes before a check; alarms that silenced themselves when the door closed; a nurse who "went to clear" an alarm [M14].
- **Staffing.** The Post tied cases to short staffing and to "not locking doors or heeding door alarms"; a plaintiff lawyer says "Staffing is always the issue"; Maine's overnight ratio is 1 to 30 [M01–M03]. ECRI says technology must not "substitute for supervision" [M32].
- **Alarm fatigue is plausible but unmeasured.** Trade sources say tags trigger alarms when a resident is merely near a door, and vendors sell silent alerts to counter fatigue [M35]. No false-alarm or nuisance-alarm rate for door or tag systems was found. One older study of a WiFi outdoor alert reported 9.1% false alarms (search snippet) [M35].
- **Reading (opinion):** the keyed-off alarm is consistent with fatigue, but the fix regulators and juries ask for is a check and a head count. A model that lowers some alarms to "low risk" removes the one prompt that exists.

### 6. "No cameras in rooms" and "WAN links fail" do not force a local model

- **Cameras are not banned.** Minnesota's law governs monitoring that a resident or representative places, with written consent; it does not prohibit facility cameras [M23]. Nine states had laws permitting in-room cameras with consent by 2020, and Texas says an institution "shall permit" them [M24]. The CMS F689 guidance does not mention cameras [M05].
- **Operators already run in-room cameras.** SafelyYou installs them with written consent from the responsible party, with no bathroom cameras and no audio; it and a customer report 83–87% opt-in [M19].
- **Elopements happen at doors and in corridors,** where cameras are routine, and SafeSpace sells camera-based elopement detection there with cloud analytics [M20].
- **WAN outages.** Door controllers that alarm and lock are on-site hardware [M15]; the local case was already met decades ago by tag-and-door systems (inference; Securitas documents could not be opened).
- "No camera" is a product preference some operators hold. It is not a rule that makes local processing necessary.

### 7. Buyer, budget, price and insurers

- **Who signs.** One source says the corporate CFO and COO approve and executive directors decide renewal, with cycles of 2–6 months for single sites and 6–15 months for large operators (single blog, no method) [M29].
- **Price anchors.** Wander systems: US$750–2,000 per door in 2013, US$10,000–50,000 for ten doors (old trade figures) [M30]. Inspiren: about US$1,000 per resident to deploy (search snippet) [M18]. No current quote obtained.
- **Insurers.** No premium credit tied to elopement technology was found. In the best-known fall programme the 10% discount came from SafelyYou, not from Church Mutual, and a broker executive says insurers have been slow to turn technology into premium discounts [M26]. REITs: no evidence of them paying; the US$110M verdict named private-equity and REIT owners, which is a motive but not a budget [M09].
- **Market size:** not estimated. The addressable base is about 41,000 assisted-living and residential-care communities and 15,000 nursing homes [M01, M04]; the share with secured memory-care units was not confirmed.

### 8. Labels

- True elopements are too rare to train on: one reported event per site every 5 to 100 years (estimate, section 3), against 1,000–5,000 real labels per task in the source report [M33].
- The frequent event is "tagged resident near a door". Staff do not record a disposition for it; in the Indiana case the response was a keypad code [M13]. Labels would have to be created by changing staff workflow (opinion).
- Staff notes on exit-seeking exist in care records and elopement assessments [M13], but they sit in the care-record vendor's system and are free text, which the source report flags as the injection-prone input [M33].
- No validated study predicting exit-seeking or elopement in long-term care was found; a 2025 review calls sensor evidence for dementia behaviours small and observational [M31].

### 9. Liability and FDA

- **Liability (opinion).** A "low risk" verdict before a death would be a design-defect and negligence exhibit against the vendor and proof the operator relied on a device in place of supervision, which CMS guidance warns against [M05]. An escalation that staff ignored is signed proof of notice, the fact pattern behind punitive awards [M10]. The record helps the plaintiff in both cases.
- **FDA (opinion, not legal advice).** Bed and chair fall alarms are Class I, 510(k)-exempt devices (code PJO, 21 CFR 880.2400) [M27]. No classification was found for wander systems. A product that only reports location and door state, and makes no claim about dementia, likely stays outside device rules. A product that scores "exit risk" for a named patient from radar and bed-sensor patterns and care-plan context moves toward the 2026 CDS guidance's excluded category, software that analyses a pattern from a signal acquisition system [M28]. Unresolved.

### 10. Decision model versus rules or a small classifier

- The source report's own findings apply [M33]: no decision model reads raw radar or sensor time series, so a classical stage must summarise them first; fixed, labelled tasks favour small classifiers; Kev-0.8B is "near chance" as a general judge.
- The one advantage of a text policy (staff can reword the question) has little value where the question never changes: did an at-risk resident go through that door alone? (opinion)
- A decision model would only earn a place in joining care-plan text to sensor state. That text is the least available and least trustworthy input (section 8).

### 11. Relation to ideas 1–3

- No overlap with ideas 2 and 3.
- Idea 1's pattern (a signed record for the party that settles claims) appears here in its unfavourable form: the record mostly documents what the operator knew. That is a caution for idea 1, already listed there as "evidence cuts both ways".

### 12. Scorecard

Assessed against the anchors in [FRAMEWORK.md](../../../FRAMEWORK.md). Scores are not summed. All evidence is desk research dated 2026-12-19.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 3. Severe, litigated harm with documented claim costs, but rare per site, and the documented failure is staff response and missing hardware, not verdict quality | M01–M03, M07–M14 | Medium: claims data and several primary records agree; no false-alarm rates |
| Buyer and budget | 3. Operators demonstrably buy wander systems and AI monitoring; that budget goes to incumbents; no insurer credit found | M15–M21, M26, M29 | Low: no buyer calls; purchasing data from one blog |
| Product advantage | 1. Incumbents alarm, lock and locate; regulators say alarms are not the control; no evidence a better verdict changes outcomes | M05, M13, M15–M21, M31 | Medium: primary CMS text and inspection record; incumbent features from marketing |
| Acquisition and distribution | 2. Dual corporate and site sign-off, long cycles, and the nurse-call and wander channels are held by incumbents | M15, M29 | Low: one weak source |
| Economics | U. Old per-door prices and one deployment fee only; cost of a box plus duplicate sensors not estimated | M18, M30 | Low |
| Feasibility and delivery | 2. Buildable with its own sensors, but inputs are closed, labels do not exist and liability is high | M13, M31, M33, M34 | Low: no bench test; API absence is a no-result search |
| Repeat demand and expansion | U. Nothing known for a new entrant | — | Low |
| Founder advantage | U. No founder evidence in the repo | — | — |

### 13. Critical risk and next test

**Critical risk:** elopement harm comes from absent, broken or ignored alarms and thin staffing, so a more accurate exit verdict does not reduce elopements, citations or verdicts, and its signed record adds evidence against the buyer.

**Next test (only if the owner wants to keep the idea alive):** a one-week desk study, then calls.

1. Read 40 public elopement findings from 2024–2026 (CMS-2567 reports and state assisted-living reports). Code each root cause: (a) no alarm or failed hardware; (b) alarm fired, staff did not respond or silenced it; (c) exit with no alarm possible, such as following a visitor or an unsecured unit; (d) nuisance or false alarms cited as the reason staff did not respond; (e) recorded warning signs at least ten minutes before the exit that sensors could have caught.
2. Five calls with memory-care executive directors or regional operations heads: door and tag alarms per night, share that are nuisance, what they pay, and whether they would let a system lower any alarm's priority.

- **Pass:** at least 12 of 40 findings fall in (d) or (e), **and** at least 2 of 5 operators name a nuisance-alarm count and a budget line.
- **Kill:** fewer than 4 of 40 in (d) or (e), or most operators say they would not allow alarms to be downgraded.
- **Inconclusive:** 4–11 of 40; do not continue without an operator offering a year of door and tag logs with incident reports.

### 14. Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS.md.** Nothing here needs folding into ideas 1–3 beyond the caution in section 11. If the test passes, the reshaped idea would be software, not a box: an alarm-response audit for operators and their liability insurers that measures time from door alarm to documented check and head count, using the logs incumbents already hold. That targets the failure regulators and juries actually punish. It would need a new vetting, starting with whether Securitas, Sage or a nurse-call vendor already reports response times.

### 15. Check of the source report's claims

| Claim in the source report | Result |
|---|---|
| "More than 1,100 US nursing homes were cited for serious elopement violations", citing ProPublica (D70) | **Corrected.** The figure is real but comes from InvestigateTV's analysis of ProPublica's inspection data (2020 to August 2024), not from the linked article, which covers Maine only. It excludes assisted living [M01, M02] |
| ProPublica date "unconfirmed" (D70) | **Confirmed:** 2024-05-28 [M02] |
| A North Carolina memory-care elopement death settled for US$1M (D70) | **Confirmed by headline only**; page blocked [M11]. It is one case; CNA's average is about US$304K and verdicts range from US$342K to US$110M [M07, M09–M11] |
| "No cameras in rooms" as a must-run-local reason (table E, section 7) | **Contradicted.** Cameras are permitted with consent and are deployed in rooms [M19, M23, M24] |
| "Works through WAN outages" as a differentiator | **Not a differentiator.** Tag-and-door systems are on-site hardware (inference) [M15] |
| "Tag-and-door and radar systems are bought" (section 7, D69) | **Confirmed**, and the category is broader and better funded than stated [M15–M22] |
| "Elopement citations enforce supervision" as a documented-decision hook | **Partly.** F689 enforces supervision in nursing homes; CMS says alarms do not replace it; assisted living is state-regulated and weakly enforced [M02, M05, M25] |
| "Incumbents could add rules" as the only incumbent risk | **Understated.** Incumbents already hold the door decision and its data [M15–M17, M34] |
| "Must stay outside medical-device claims" (D68) | **Unverifiable.** No FDA position on wander or exit-risk systems found [M27, M28] |

## Evidence

All sources checked 2026-12-19. "Opened" means the page was fetched and read (PDFs extracted locally); "search snippet" means seen only in a search summary.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| M01. More than 1,100 of about 15,000 US nursing homes cited for serious elopement violations, 2020 to August 2024; over 1,300 inspections; over 85% complaint-triggered; 138 homes cited twice or more, 13 three times; assisted living excluded. Lawyer: "Staffing is always the issue" | [InvestigateTV via AZFamily](https://www.azfamily.com/2025/01/13/dont-lose-our-mother-woman-wanders-far-home-memory-care-facility-found-dead-days-later/) | 2025-01-13 / 2026-12-19 | Opened. Press analysis of ProPublica inspection data; "serious" not defined in the piece; not recomputed |
| M02. Maine: 115 elopements at 48 of about 190 residential care facilities in 2020–2022; 98 with desk review or no investigation; two sanctions, both correction plans; state fines up to US$10,000 never imposed; one federal nursing-home fine above US$71,000; door alarms not required outside memory care; overnight ratio 1:30 | [ProPublica](https://www.propublica.org/article/maine-health-department-care-facilities-elopement) | 2024-05-28 / 2026-12-19 | Opened. Investigative press; one state |
| M03. Washington Post: more than 2,000 assisted-living and memory-care residents wandered away or were left outside since 2018; 98 deaths; undercount (19 states lack downloadable reports); cases tied to "not locking doors or heeding door alarms" and staffing. Argentum: deaths 0.0015% of residents served | [Senior Housing News](https://seniorhousingnews.com/2023/12/17/washington-post-highlights-patterns-of-resident-elopement-dangerously-understaffed-senior-living-communities/) | 2023-12-17 / 2026-12-19 | Opened. Trade summary of the Post series; original not opened; industry disputes the data |
| M04. 41,465 assisted-living and residential-care communities; 1,369,317 licensed units | [NCAL fast facts 2026](https://www.ahcancal.org/Assisted-Living/Facts-and-Figures/Pages/default.aspx) | 2026 / 2026-12-19 | Search snippet; trade association |
| M05. CMS guidance for F689: wander, door and building alarms "do not replace necessary supervision"; elopement defined as leaving "without the facility's knowledge and supervision, if necessary"; position-change alarms cause "alarm fatigue", efficacy "has not been proven", and audible ones may be restraints; no camera text in the F689 section | [CMS State Operations Manual, Appendix PP](https://www.cms.gov/files/document/appendix-pp-guidance-surveyor-long-term-care-facilities.pdf) | Advance copy with 2022 revisions / 2026-12-19 | Opened; primary. File is an advance copy; latest transmittal (Rev. 232, 2025) not compared line by line |
| M06. 42 CFR 483.25(d) requires adequate supervision and assistance devices. Appeal decisions show per-instance penalties of US$10,000, US$15,000, US$18,370 and US$20,780, and per-day immediate-jeopardy penalties of US$3,550 (2010), US$9,485 for 20 days (2025) and US$12,210 for three days (2026) | [HHS Departmental Appeals Board decisions, e.g. CR6988](https://www.hhs.gov/about/agencies/dab/decisions/alj-decisions/2026/alj-cr6988/index.html) | 2010–2026 / 2026-12-19 | Search snippets of primary decisions; page blocked; not all cases are elopements; no national average |
| M07. CNA, claims closed 2021–2023: average total incurred US$259,443; elopement US$303,883, fifth most severe allegation; falls 41.0% and pressure injuries 22.2% of closed claims | [CNA](http://www.cna.com/about/newsroom/cna-insights/five-key-findings-in-the-2024-aging-services-claim-report) | 2024 / 2026-12-19 | Opened. Insurer summary; one carrier's book; elopement frequency not given |
| M08. CNA 2016: 46 closed elopement claims; assisted living US$388,048, skilled nursing US$251,172. ECRI cites CNA 2022: US$360,000 per closed elopement claim | [McKnight's Senior Living](https://www.mcknightsseniorliving.com/?p=6770); [ECRI](https://home.ecri.org/blogs/ecri-blog/preventing-harm-in-aging-services-emerging-technologies-to-mitigate-hazardous-wandering-and-elopement) | 2016; © 2026 / 2026-12-19 | McKnight's is a search snippet; ECRI opened, undated |
| M09. Hernandez v. Formation Capital, Sacramento: US$110M verdict including US$100M punitive; resident aged 100 with Alzheimer's died of hypothermia near an exit door that locked behind her; post-trial motions pending | [Wood Smith Henning & Berman](https://www.wshblaw.com/publication-the-110-million-verdict-a-warning-signal-for-the-long-term-care-industry) | 2026-05-21 / 2026-12-19 | Opened. Defence law-firm article; amount may change; owner types from a search snippet |
| M10. Kenosha, Wisconsin: US$4M punitive damages (November 2024); resident set off a door alarm; about seven hours before staff realised | [FOX6](https://www.fox6now.com/news/kenosha-assisted-living-weather-death-damages) | 2024 / 2026-12-19 | Opened. Local press; staff response not detailed |
| M11. Maryland US$1.85M verdict capped to US$965,000 (2025); Virginia US$342,220 verdict (2025); North Carolina US$1M memory-care settlement (2024) | [Daily Record](https://thedailyrecord.com/2025/12/26/jury-judgment-mornigside-house-satyr-hill-heat-stroke/); [Virginia Lawyers Weekly](https://valawyersweekly.com/2025/11/02/woman-escaped-nursing-home-and-fell-leading-to-decline-and-death-342220-verdict/); [NC Lawyers Weekly](https://nclawyersweekly.com/2024/02/15/resident-dies-after-leaving-memory-care-facility-1-million-settlement/) | 2024–2025 / 2026-12-19 | Search snippets; NC page blocked. Anecdotes, not a sample |
| M12. Arizona: home lacked working door alarms on all exit doors before and on the day of a fatal elopement; consent judgment forces owners to divest | [Arizona Attorney General](https://www.azag.gov/press-release/attorney-general-mayes-settles-case-involving-elopement-and-heat-death-vulnerable) | 2026-01-08 / 2026-12-19 | Opened; primary press release |
| M13. Indiana memory-care unit, 2025-07-09: resident on WanderGuard with elopement score 8; patio-door alarm keyed off without a check or head count; gate alarm inaudible; pagers missing three days; screen alert unnoticed; rounds not done; police found resident | [Indiana Department of Health, CMS-2567 event E19V11](https://www.in.gov/health/reports/QAMIS/Final2567/Res/014602-E19V11.pdf) | Survey 2025-07-17/18 / 2026-12-19 | Opened; primary inspection record; one case |
| M14. Other inspection findings: alarm sounding nine minutes before a check (Indiana, 2021); alarms that auto-silenced when the door closed (South Dakota, 2026); nurse "went to clear" a door alarm (Indiana, 2024) | [South Dakota DOH](https://doh.sd.gov/media/hxomn3fh/02-26-26_sioux-falls_ponderosa-lodge-senior-living_c.pdf); [Indiana reports](https://www.in.gov/health/reports/QAMIS/Final2567/Res/013163-HEU011.pdf) | 2021–2026 / 2026-12-19 | Search snippets of primary records; exact Indiana report for each quote not confirmed |
| M15. WanderGuard BLUE: bracelets, door alarm and optional lock, geofencing, locating, UL 294 access control, Arial alerting and reporting; no predictive claim found | [Securitas Healthcare](https://securitashealthcare.com/solutions/wander-management) | Undated / 2026-12-19 | Search snippets; vendor pages returned 403 |
| M16. Intrex Rythmos "Wander AI": proximity, door-open and door-propped alerts; pitches "reactive to predictive", calls legacy systems siloed | [Intrexis](https://oldweb.intrexis.com/wander/); [Senior Housing News](https://seniorhousingnews.com/2025/12/18/voices-lacy-roberts-vice-president-of-operations-intrex/) | 2025-12-18 / 2026-12-19 | Product page is a search snippet (certificate error); interview opened, sponsored |
| M17. Sage: US$65M Series C (March 2026), US$124M total; uses room and common-area sensors plus care-record data; flags night-time movement and routine changes. "Elopement sensors" and "Sage Detect" engine | [SiliconANGLE](https://siliconangle.com/2026-03-05/senior-care-tech-startup-sage-raises-65m-platform-monitors-resident-activity-care-facilities/); [Pulse 2.0](https://pulse2.com/sage-profile-raj-mehra-interview/) | 2026-03-05 / 2026-12-19 | SiliconANGLE opened; elopement sensors and Sage Detect are search snippets |
| M18. Inspiren: US$70M Series C (September 2026), US$225M total; 500+ communities; about US$1,000 per resident deployment fee; bed exit, chair exit, falls | [Senior Housing News](https://seniorhousingnews.com/2026/09/10/senior-careai-company-inspiren-raises-70m-in-new-funding-round/) | 2026-09-10 / 2026-12-19 | Search snippets; vendor figures |
| M19. SafelyYou: in-room cameras only with written consent of the responsible party; no bathroom cameras or audio; 83–87% opt-in; 800+ communities | [SafelyYou FAQ](https://www.safely-you.com/wp-content/uploads/2021/07/SY-FAQ.pdf); [Senior Housing News](https://seniorhousingnews.com/2020/10/06/voices-george-netscher-founder-and-ceo-safelyyou/) | 2020–2021 / 2026-12-19 | Search snippets; vendor and customer statements; opt-in rates are old |
| M20. SafeSpace Global: camera-based, non-wearable elopement detection with cloud dashboards; Blakeford pilot signed 2026-07-23; 36-month deal for seven Tennessee facilities | [Stock Titan](https://www.stocktitan.net/news/SSGC/safe-space-global-announces-ai-powered-senior-living-safety-pilot-wxu8sq34uk96.html) | 2026-07-27 / 2026-12-19 | Opened (pilot); seven-facility deal is a search snippet. Company release; no performance data; camera locations not stated |
| M21. CarePredict: "Instant alerts if residents enter unsafe areas or elope"; predictive claims concern health | [CarePredict](https://www.carepredict.com/who-we-serve/memory-care) | Undated / 2026-12-19 | Opened; vendor marketing |
| M22. Vayyar Care: falls and room-time data, no exit alert found; NtelCare adds bed-exit alerts on Vayyar radar; KamiCare: falls and bed exit | [Vayyar](https://vayyar.com/care/why); [Dallas Innovates](https://dallasinnovates.com/fort-worths-ntelcare-launches-ai-radar-system-to-help-prevent-falls-in-care-centers/); [TechTimes](https://www.techtimes.com/articles/316216/20260429/how-kamicares-ai-fall-detection-changing-way-families-facilities-approach-senior-safety.htm) | 2025–2026 / 2026-12-19 | Search snippets; "none found" is a no-result search |
| M23. Minnesota law lets a resident or representative place monitoring devices with written consent; covers nursing homes, boarding care homes and assisted living; no ban on facility cameras | [Minn. Stat. 144.6502](https://www.revisor.mn.gov/statutes/cite/144.6502) | Current / 2026-12-19 | Opened; primary; one state |
| M24. Nine states permitted in-room cameras with resident and roommate consent by 2020; Texas: an institution "shall permit" resident monitoring | [ACL / NCEA fact sheet](https://pfs2.acl.gov/strapib/assets/CV_NCEA_Surveillance_factsheet2020_d02d2e6de3.pdf); [Tex. Health & Safety Code 242.847](https://texas.public.law/statutes/tex._health_and_safety_code_section_242.847) | 2020 / 2026-12-19 | Search snippets; list is dated; laws address resident-placed cameras |
| M25. State assisted-living rules: Georgia (policies, training, devices, exit locks, photos); Florida (two elopement drills a year); Virginia (door alarms, cameras, staff, bracelets or delayed egress); Minnesota (awake staff 24/7 in secured dementia units) | [Ga. R. 111-8-62-.18](https://www.law.cornell.edu/regulations/georgia/Ga-Comp-R-Regs-R-111-8-62-.18); [Fla. Stat. 429.41](https://flsenate.gov/Laws/Statutes/2024/0429.41); [Virginia 22VAC40-73 Part X](https://law.lis.virginia.gov/admincodefull/title22/agency40/chapter73/partX/); [Minn. Stat. 144G.81](https://www.revisor.mn.gov/statutes/2024/cite/144G.81/pdf) | Current / 2026-12-19 | Georgia opened; others search snippets; four states only |
| M26. Church Mutual–SafelyYou: the 10% discount is provided by SafelyYou; a broker executive says insurers have been slow to turn technology into premium discounts; no elopement-technology credit found | [Church Mutual](https://churchmutual.com/safelyyou); [Business Insurance](https://www.businessinsurance.com/senior-care-liability-claims-grow-costlier/) | 2020; undated / 2026-12-19 | Search snippets; absence is a no-result search |
| M27. Bed and chair fall alarms: FDA product code PJO, Class I, 21 CFR 880.2400, 510(k) exempt; no classification found for wander systems | [FDA product classification](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpcd/classification.cfm?id=PJO) | Current / 2026-12-19 | Search snippet of primary database; page returned 400 |
| M28. FDA's January 2026 CDS guidance keeps software that analyses a "pattern or signal from a signal acquisition system" outside the exclusion; a pattern means repeated or sequential measurements | [Covington](https://www.cov.com/en/news-and-insights/insights/2026/01/5-key-takeaways-from-fdas-revised-clinical-decision-support-cds-software-guidance) | 2026-01 / 2026-12-19 | Search snippet; law-firm summary; guidance not read |
| M29. Senior-living software: corporate CFO and COO approve, executive directors decide renewal; cycles 2–6 months (single site) to 6–15 months (enterprise) | [Pulse RevOps](https://pulserevops.com/revenue-architecture/ra0137) | Undated / 2026-12-19 | Search snippet; single blog, no method |
| M30. Wander systems: US$750–2,000 per door (2013); ten-door system US$10,000–50,000 | [McKnight's directory 2013](https://www.mcknights.com/wp-content/uploads/sites/5/2018/07/wanderingmanagement2013_13113.pdf); [I Advance Senior Care](https://www.iadvanceseniorcare.com/wander-management-systems/) | 2013; undated / 2026-12-19 | Search snippets; over a decade old |
| M31. No validated 2024–2026 study predicting exit-seeking or elopement in long-term care found; a 2025 review calls sensor evidence for dementia behaviours small and observational | [Karger review](https://karger.com/dee/article/16/1/21/945259/Can-Sensor-Technologies-Accurately-Detect-and) | 2025 / 2026-12-19 | Search snippet; absence is a no-result search |
| M32. ECRI: do not use technology "to substitute for supervision"; door alarms are "older solutions"; about 45% of elopements occur within 48 hours of admission | [ECRI](https://home.ecri.org/blogs/ecri-blog/preventing-harm-in-aging-services-emerging-technologies-to-mitigate-hazardous-wandering-and-elopement) | © 2026 / 2026-12-19 | Opened; undated; underlying studies not checked |
| M33. Source report: no decision model reads raw sensor time series; 1,000–5,000 real labels per task; fixed labelled tasks favour small classifiers; Kev-0.8B "near chance" as a judge; free text in the state is the injection route | [Decision-model opportunities report](2026-12-19-decision-model-opportunities.md), sections 3.2–3.6 | 2026-12-19 | Internal desk research; not re-verified here |
| M34. No public third-party interface to WanderGuard or Arial door and tag events found; Securitas lists packaged integrations | [Securitas Arial integrations](https://www.securitashealthcare.com/products/arial-software-integrations) | Undated / 2026-12-19 | Search snippet; page returned 403; absence of evidence, to confirm with the vendor |
| M35. Trade sources: tags trigger alarms when a resident is merely near a door; vendors sell silent alerts against alarm fatigue. A WiFi outdoor-alert study in a skilled nursing facility reported 9.1% false alarms | [McKnight's](https://mcknights.com/?p=4343); [JAMDA study](https://pmc.ncbi.nlm.nih.gov/articles/pmid/22207645) | Undated; 2012 / 2026-12-19 | Search snippets; both pages blocked; no rate for door or tag systems |

## Implications

- Row E2 should lose its "Strong" marks for the must-run-local reason in the source report's filter, and D70 needs the corrected source. This report does not edit that file.
- The pattern "sell a record to whoever settles the claim" needs a prior check: whose side does the record help? Here it mostly helps the plaintiff (opinion).
- Where regulators say a device "does not replace" a human duty, a better device verdict is weak leverage. Check the primary guidance for that phrase before vetting similar care ideas such as E1 (opinion).
- The unmet need suggested by the evidence is response assurance: proof that someone checked after an alarm. Nobody was found selling that as a stand-alone product, and it was not researched (opinion).

## Open questions

- How many door and tag alarms does a memory-care unit get per night, and what share are nuisance alarms? No source gives a number.
- Do Securitas, Sage or nurse-call vendors already report time from alarm to documented check?
- Does any liability carrier price elopement controls, or ask for alarm-response records at underwriting?
- What share of F689 immediate-jeopardy citations involve elopement, and what is the typical penalty? Needs CMS enforcement data.
- Would FDA treat a per-resident exit-risk score as a device?
- What share of assisted-living communities have a secured memory-care unit?
