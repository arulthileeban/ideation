# Working notes: vetting the memory-care exit-risk verdict (E2)

- **Date:** 2026-12-19
- **Report:** [2026-12-19-vet-memory-care-exit-risk.md](../../reports/2026-12-19-vet-memory-care-exit-risk.md)
- **Method:** desk research only. Web search plus direct page fetches. No buyers interviewed, no vendor quotes.
- **Legend:** "opened" = page fetched and read (through a summarising fetch tool, or extracted locally with `pdftotext`); "snippet" = seen only in a search summary; "failed" = fetch blocked.

## Fetch log

| Source | Result |
|---|---|
| ProPublica, Maine elopement article (2024-05-28) | opened. Maine only; **no national figure** |
| InvestigateTV / Gray TV "Don't lose our mother" (azfamily.com, 2025-01-13) | opened. Holds the "more than 1,100" figure |
| Senior Housing News on the Washington Post series (2023-12-17) | opened |
| CMS Appendix PP PDF (cms.gov) | opened; text extracted locally. File is an "Advance Copy" whose cover reads Rev. 173, 11-22-17, but it contains the substance-use-disorder text added in 2022. Latest transmittal (Rev. 232, 2025-07-23, snippet) not compared line by line |
| Indiana CMS-2567, event E19V11 (survey 2025-07-17/18) | opened; text extracted locally |
| ECRI blog on wandering and elopement technology | opened; no date, © 2026 |
| CNA, five key findings in the 2024 Aging Services Claim Report | opened (after redirect) |
| WSHB law firm on the US$110M verdict (2026-05-21) | opened |
| FOX6 on Kenosha US$4M punitive verdict | opened |
| Arizona AG press release (2026-01-08) | opened |
| CarePredict memory-care page | opened |
| SiliconANGLE on Sage Series C (2026-03-05) | opened |
| Stock Titan, SafeSpace Global / Blakeford release (2026-07-27) | opened |
| Senior Housing News, Intrex sponsored "Voices" (2025-12-18) | opened |
| Minnesota Statutes 144.6502 | opened |
| Georgia rule 111-8-62-.18 (Cornell LII) | opened |
| Securitas wander-management page, WanderGuard BLUE overview PDF, Arial integrations page | failed (403) |
| WTW "Managing elopement risk" (2025-09) | failed (429) |
| NC Lawyers Weekly US$1M settlement | failed (403) |
| McKnight's wander-management article (?p=4343) | failed (403) |
| Benesch elopement risk PDF | failed (404) |
| Intrexis Rythmos Wander page | failed (expired certificate) |
| DAB decision CR6988 (2026) | failed (403) |
| PMC 22207645 (JAMDA WiFi alert study) | failed (browser check) |
| FDA product code PJO page | failed (400) |
| Virginia 22VAC40-73-1090 | opened, but it is the assessment section, not the door-monitoring one |

## Searches run (no personal information in any query)

1. ProPublica nursing homes cited elopement "1,100"
2. Washington Post "Memory Inc" assisted living wandering deaths
3. SafelyYou door / elopement detection memory care
4. Inspiren AUGi elopement / exit-seeking / wandering; funding
5. Securitas Healthcare WanderGuard BLUE Arial elopement predictive / loiter features
6. CMS F689 elopement citations, immediate jeopardy, civil money penalty
7. SafeSpace Global Blakeford pilot
8. Appendix PP F689 alarms "do not replace" supervision
9. Door alarm fatigue, ignored / silenced / disabled, elopement death
10. State electronic-monitoring laws; SafelyYou consent
11. KamiCare elopement detection, pricing
12. Senior living liability claims: CNA Aging Services, elopement severity
13. Exit-seeking / elopement / wandering prediction with machine learning
14. Vayyar Care room exit / night wandering
15. CarePredict wander / elopement alerts, pricing
16. WanderGuard cost per door
17. AI elopement prediction startups 2026
18. FDA classification of wander management / bed alarms
19. Insurer premium credits for fall / elopement technology
20. State assisted-living rules: secured units, door alarms, drills (FL, TX, GA, VA, NM, MN)
21. Elopement verdicts and settlements 2025–2026
22. Inspection reports: door alarm silenced / reset / not responded to
23. Sage senior living elopement, funding
24. NCAL counts of communities and units
25. Who signs senior-living technology purchases; sales cycle
26. Securitas Arial integrations / API
27. FDA 2026 CDS guidance "pattern" criterion; wandering systems
28. Wander-management false or nuisance alarm rates
29. Helpany radar room-exit alerts, pricing (no relevant result)

## Raw findings

### The "over 1,100 homes" claim
- The ProPublica article linked in the source report (D70) is about Maine residential care. It has 115 elopements at 48 of ~190 Level IV facilities in 2020–2022, 98 with a desk review or no investigation, two sanctions (plans of correction only), state fines of up to US$10,000 never imposed. Federal side for Maine nursing homes Feb 2021–Feb 2024: at least 11 elopements investigated, one fine above US$71,000, three immediate-jeopardy citations.
- The national figure is in an InvestigateTV piece syndicated across Gray TV stations (2025-01-13): of ~15,000 nursing homes, "more than 1,100" cited for serious elopement violations; 2020 to August 2024; more than 1,300 inspections; over 85% complaint-triggered; 138 facilities cited after two or more inspections, 13 three times. Source of data: ProPublica's nursing-home inspection data, analysed by the reporters. **Nursing homes only; assisted living is not in the data.** The case in the story (an assisted living and memory care home in Georgia) had no security cameras and three prior staffing citations; the family's lawyer: "Staffing is always the issue."

### Assisted living numbers
- Washington Post "Memory Inc." (Dec 2023) via Senior Housing News: more than 2,000 residents wandered away or were left unattended outside since 2018; 98 deaths; likely an undercount because 19 states publish no downloadable reports. The Post tied cases to not following procedures "such as not locking doors or heeding door alarms" and to staffing. Argentum: wandering deaths were 0.0015% of residents served over five years.
- NCAL 2026 fact sheet (snippet): 41,465 communities, 1,369,317 licensed units.
- Estimate (mine): 2,000 documented cases / ~6 years / ~41,000 communities ≈ 0.008 per community a year (floor, undercount). Maine reported rate: 115 / 190 / 3 ≈ 0.2 per facility a year.

### CMS text (Appendix PP, F689 guidance)
- "While wander, door, or building alarms can help to monitor a resident's activities, staff must be vigilant in order to respond to them in a timely manner. Alarms do not replace necessary supervision, and require scheduled maintenance and testing to ensure proper functioning."
- Elopement: a resident "leaves the premises or a safe area without the facility's knowledge and supervision, if necessary".
- Position-change alarms: the guidance says false alarms lead to "alarm fatigue", that efficacy "has not been proven", and that facilities reduced falls after removing alarms. Under F604 audible position-change alarms can count as a restraint. Wander/door alarms are carved out of the position-change definition.
- No text on cameras in rooms found in the F689 section; one mention of cameras elsewhere concerns photographing residents.

### Penalties
- DAB decisions (snippets): per-instance CMPs of US$10,000, US$15,000, US$18,370, US$20,780; per-day immediate-jeopardy CMPs from US$3,550 (2010) to US$9,485 for 20 days (2025) and US$12,210 for three days (2026). No national average for elopement found.

### Litigation and claims
- CNA 2024 Aging Services Claim Report (claims closed 2021–2023): average total incurred US$259,443 across all allegations; elopement US$303,883, fifth-highest allegation by severity; falls 41.0% and pressure injuries 22.2% of closed claims. Elopement frequency not on the page.
- CNA 2016 (snippet): 46 closed elopement claims; assisted living US$388,048, skilled nursing US$251,172.
- ECRI cites CNA's 2022 report: elopement "highest severity allegation", US$360,000 per closed claim.
- Hernandez v. Formation Capital (Sacramento, verdict March 2026): US$110M including US$100M punitive; 100-year-old resident with Alzheimer's died of hypothermia near an exit door that locked behind her; post-trial motions pending.
- Kenosha, Wisconsin (Nov 2024): US$4M punitive; the resident set off a door alarm; about seven hours passed before staff realised she was gone.
- Maryland (Dec 2025, snippet): US$1.85M, capped to US$965,000. Virginia (Oct 2025, snippet): US$342,220.
- Arizona AG consent judgment (2026-01-08): owners must divest; home lacked working door alarms on all egress doors.
- NC US$1M settlement: headline confirmed in search results; page not opened.

### What actually fails (Indiana 2567, E19V11)
- Resident on WanderGuard, elopement assessment score 8. 8:36 pm patio-door alarm sounded; an employee shut the door and keyed in the code without checking the patio or doing a head count. 8:38 pm patio-gate alarm: not audible inside; the unit's pagers had been missing for three days; the red message on the nursing-station screen went unnoticed; two-hourly rounds were not done. Police found the resident at a gas station; seven sutures.
- Other inspection snippets: alarm sounding nine minutes before anyone checked (Indiana, 2021); alarms that auto-silenced on door close (South Dakota, 2026); nurse "went to clear" a front-door alarm (Indiana, 2024).

### Incumbents
- Securitas Healthcare (formerly Stanley Healthcare): WanderGuard BLUE bracelets, door controllers that alarm and lock, geofencing, resident locating, UL 294 access control, Arial for alerting and reporting (snippets; pages blocked). No public third-party API found. No predictive or loiter-risk claim found.
- Intrex Rythmos "Wander AI" (snippet): proximity wander alerts, door-open alerts, door-propped alerts. Sponsored piece (opened): pitches a shift "from reactive to predictive", says legacy systems are siloed.
- Sage: US$124M raised (US$65M Series C, March 2026, plus US$35M debt, snippet). Pulls signals from room and common-area sensors and EHR data; flags increased night-time movement and routine changes (opened). Hardware includes "elopement sensors"; predictive engine "Sage Detect" (snippets).
- Inspiren: US$70M Series C (Sept 2026), US$225M total; 500+ communities; about US$1,000 per resident deployment fee; bed exit, chair exit, falls; no elopement feature found (snippets). A 2026 journal study found no significant change in falls (snippet).
- SafelyYou: in-room cameras with written consent of the responsible party; no bathroom cameras, no audio; video kept only around a fall; 83–87% opt-in (company and partner statements, snippets); 800+ communities (snippet). No door or elopement product found.
- SafeSpace Global: camera-based, non-wearable elopement detection with cloud dashboards; Blakeford pilot (2026-07-23); 36-month deal for seven Tennessee facilities (snippet).
- CarePredict: wearable plus beacons; "Instant alerts if residents enter unsafe areas or elope"; predictive claims are about health, not exits.
- Vayyar Care: falls, time in bed/room, bathroom use; no exit alert found. NtelCare builds bed-exit alerts on Vayyar radar (snippets).
- KamiCare: camera falls and bed exit; no elopement feature confirmed.
- Not found or not relevant: HPCS (no result), Sensydia (cardiac), Accushield (visitor sign-in, not researched), Nobi, Ella, Electronic Caregiver (not researched in depth).

### Cameras
- Minnesota 144.6502 governs monitoring placed by the resident or representative; it does not prohibit facility cameras. Covers nursing homes, boarding care homes and assisted living.
- ACL fact sheet 2020 (snippet): IL, KS, LA, MN, MO, NM, OK, TX, WA permit in-room cameras with resident and roommate consent. Texas 242.847 (snippet): an institution "shall permit" resident monitoring.
- Virginia (snippet): monitoring of outside doors may be by door alarms, cameras, constant staff oversight, security bracelets or delayed egress.

### State assisted-living rules
- Florida s. 429.41 (snippet): at least two elopement drills a year; rule requires at-risk residents be identified to staff.
- Georgia 111-8-62-.18 (opened): policies and training, safety devices that do not impede mobility, electronic exit locks with fire release, photos of at-risk residents.
- New Mexico, Minnesota 144G.81 (snippets): secured environment definitions; awake staff 24/7 in secured dementia units.
- Maine (ProPublica): door alarms not required outside memory care; staffing 1:12 day, 1:18 evening, 1:30 overnight.

### Insurers
- Church Mutual–SafelyYou (2020): the 10% discount is given by SafelyYou, not the insurer. KB Underwriters–VirtuSense: premium may be lower with continued use. A broker executive: insurers "have been slower to translate" technology into premium discounts (snippets). Nothing found for elopement technology.

### FDA
- Bed and chair fall alarms: product code PJO, Class I, 21 CFR 880.2400, 510(k) exempt; patient bed monitor KMI Class I (snippets). No FDA classification found for wander systems.
- 2026 CDS guidance: exclusion fails if software analyses a "pattern or signal from a signal acquisition system"; FDA ties that to parameters measured from the body for medical purposes (law-firm summaries, snippets).

### Buying
- Corporate CFO and COO approve; executive directors decide renewal; cycles 2–6 months (single community) to 6–15 months (enterprise). Single revenue-operations blog, no method (snippet).
- Price anchors: wander systems US$750–2,000 per door (McKnight's directory 2013, snippet); 10-door system US$10,000–50,000 (undated trade piece, snippet).

### Prediction research
- No validated 2024–2026 study predicting exit-seeking or elopement in long-term care found. A 2025 sensor review calls the evidence small and observational. A skilled-nursing WiFi alert study reported a 9.1% outdoor false-alarm rate (snippet; page blocked).

## Not done
- No operator, insurer or vendor calls.
- No count of F689 elopement citations from CMS data directly.
- Securitas documentation not read (blocked); API question open.
- UK and EU markets not researched.
