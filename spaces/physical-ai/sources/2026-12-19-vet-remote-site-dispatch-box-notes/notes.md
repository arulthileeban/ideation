# Working notes: vetting the remote-site dispatch box (C2)

- **Date:** 2026-12-19
- **Report:** [vet report](../../reports/2026-12-19-vet-remote-site-dispatch-box.md)
- **Method:** desk research, one session, about 40 web searches and about 35 page reads. Pages were read through a summarising fetch tool; five PDFs were converted to text locally and read directly (Sandia deck, Mission MyDro manual, EPA CWSRF brief, Ten States Standards, SolarEdge impact note). No operator or vendor was interviewed.
- **Snippet** means seen only in a search-result summary, page not opened or not readable.

## Queries run (abridged)

- NREL PV O&M cost model, truck roll, "no fault found"
- solar monitoring: communication outage vs inverter fault, AlsoEnergy, Power Factors
- Omnidian truck roll, remote resolution share
- Mission Communications RTU: comms failure, store and forward, local logic, price, installed base
- telecom tower remote monitoring, truck rolls, no-fault-found, RMS vendors, SiteBoss, DPS derived alarms
- sanitary sewer overflow penalties, consent decrees; CWA penalty amounts 2025
- Sandia / Gunda PV O&M tickets, communication share
- lift station nuisance alarms, callout share; Xylem, Ovarro, Trimble, Grundfos analytics
- edge AI gateway solar fault classification; AI agents for solar O&M 2026
- data logger store and forward; SunSpec / Modbus local access
- solar O&M contract price per kW; monitoring cost
- EV charger remote resolution, ChargerHelp
- Ten States Standards alarm section; state lift-station alarm rules
- CWSRF eligibility for SCADA and telemetry; small utility counts
- CMMS work-order data quality
- "6.06 truck rolls" source
- counts: towers, lift stations, non-residential PV systems, EV stations

## Raw findings

### Solar

- Omnidian "5 big issues" page (© 2025): 6.06 rolls per MW-year "industry benchmark", US$950 per roll, own average 2.37. Arithmetic on the page does not add up (3.69 x 950 = 3,506, page says 3,325). No false-alarm rate. Filtering is "machine learning and artificial intelligence" plus live weather plus a 24/7 operations team.
- Omnidian commercial page (© 2025): comms failures, shade and soiling diagnosed "without a site visit"; "up to 90% of nuisance alerts" removed; calls 6.06 the average "in a commercial portfolio analysis". Its uptime page sources the 60% truck-roll reduction to the Amicus O&M Cooperative. So the "industry benchmark" looks like one cooperative comparison, not an industry dataset.
- Omnidian case study (search summary only, page not located on five tries): 1,227 commercial systems, about 125 MW, 12 months, 189,610 issues, 1,476 corrective truck rolls; 3.7% of issues remotely resolved; 0.8% needed a truck. If true, the cloud funnel already removes about 99% of alerts.
- pv magazine USA 2026-10-15: Omnidian at more than 6 GW solar and 3 GWh storage; CEO says remote diagnosis lets them "avoid truck rolls when we don't need to roll a truck".
- Power Factors 2018 blog (#4, break-even truck roll): break-even days = truck-roll cost / daily lost revenue. Example read today: US$400 per trip, about US$28 a day, 14 days. Schedulers decide; platform shows loss rates. The US$1,500 example in the source report was not seen in today's read.
- Power Factors 2022 diagnostic analytics blog: an offline inverter may be a comms fault, a failed auto-restart, overheating or a board failure, and "the action required ... is different in each case". Goal: right technician first time.
- Power Factors Event Manager / FSM (snippet): events without impact are suppressed by design; an event-aware work order is generated from the event.
- SolarEdge impact-indicator note v1.3 (Nov 2023, read directly): each alert gets an impact value from energy loss or risk. "an inverter communication issue is not likely to affect its production", impact for example 1; maximum 9. That is a rule that already ranks comms alerts last.
- Solar Power World 2026-02 (Got Electric, a contractor): DAS comms failures are "a significant share of daily alerts"; equipment alerts are often symptoms of comms or config failures; "Monitoring tools can flag anomalies, but they cannot interpret root causes". No numbers.
- kWh Analytics Solar Risk Assessment 2025 via PV Tech 2025-06-10: untrained LLM misclassified 15-25% of common power-loss events (curtailment, communication loss, maintenance); 40-50% for extreme weather and damage; fine-tuning on more than 8,000 O&M log points "significantly improved" it.
- pv magazine 2026-06-01: Invertix (22 AI workers, real-time alarm classification, "Decision and execution = human"), Areg.AI (detection through work order to operator-approved dispatch). Neither mentions on-site processing.
- Sandia / NREL: Gunda et al. 2020, 55,000 records over 800+ sites; communications among the most-discussed inverter subsystems (snippet). Sandia deck read directly: inverter 43% of failures in one table; tickets are free text analysed with topic models.
- NREL 2020 O&M cost model and 2018 best-practice guide: no no-fault-found or unnecessary-truck-roll share found.
- Store and forward: AlsoEnergy PowerLogger keeps data during a network interruption and forwards later (2017, snippet). HMS Networks 2026-08-05: store-and-forward at the edge is the top recommendation; outages are "a recurring operating condition"; restoring a link takes "hours to over a week".
- Local data access: SolarEdge inverters expose SunSpec data to a local device; Fronius has a local Solar API (snippets). Inputs are reachable on site without the OEM cloud, per device model.
- Prices: Wood Mackenzie utility-scale O&M averaged US$7.90/kW-year in 2022 (snippet); a vendor blog puts commercial contracts at US$15-25/kW-year (snippet).

### Water and wastewater

- Mission MyDro manual (2021, read directly): 8 digital inputs and 2 analog inputs; thresholds set from the web portal; pump runtime accumulators; three relays remotely controlled; "Relay behavior on communication failure is configurable ... as Deenergize or No Change". M110 has a built-in communications-fail alarm (snippet). More than 2,800 utilities use Mission RTUs (vendor, snippet). Price not published; annual service fee.
- Ten States Standards 2014, section 46 (read directly): alarms for power failure, high water, pump failure, entry "or any other cause of pump station malfunction"; systems "shall transmit and identify alarm conditions to a municipal facility that is staffed 24 hours a day", or to offices and the home of the responsible person. Section 47.1: objective is to prevent discharge of raw wastewater.
- Illinois 35 Ill. Adm. Code 370.440 and Oklahoma OAC 252:656-7-4 follow the same pattern (snippets).
- EPA SSO page (updated 2026-04-13): "at least 23,000 - 75,000 SSOs per year"; "SSOs are prohibited unless authorized by a NPDES permit".
- Federal Register 2025-01-08: 33 U.S.C. 1319(d) maximum US$68,445 per day per violation.
- Settlements (snippets): Tyler TX US$563,000; Bucks County US$450,000; Cahokia Heights US$30,000 plus about US$30M of work.
- Wikipedia, citing EPA's Report to Congress: lift-station mechanical or power failure causes about 10% of SSOs (secondary, not checked).
- Oxmaint alarm-response checklist 2026-06-24 (vendor): communication loss is "Treat as high", "SCADA blind — station status unknown", "Never dismiss a communication-loss alarm"; operator confirms the alarm is real in the first 15 minutes.
- Case studies (vendor, snippets): XiO district cut overtime callout cost 75% after adding level sensors; Lowndes County had two false alarms a week on the old system; Tavares stopped driving out after the upgrade. Pattern: modern telemetry already fixes nuisance callouts.
- Samotics SAM4 (Siemens): clog detection from motor current, Yorkshire Water; Xylem Concertor pump has built-in logic (snippets).
- EPA CWSRF brief 2024 (read directly): 179 intelligent-technology projects 2013-2023, almost half in small communities; SCADA and telemetry "can often be implemented as part of a larger improvement project".
- Lift-station count: no official figure found. One dated, unsourced "100,000 major pumping stations" (snippet).
- CMMS quality: Phoenix audit found inconsistent maintenance records (snippet). No measured share of work orders missing cause codes.

### Telecom, EV

- Telstra InfraCo (itnews 2025-05-27): about 25,000 truck rolls a year; AI on power and site telemetry cut reactive rolls 10%; crews had been sent to sites where power restored itself. Builder and location of processing not stated.
- Asentria SiteBoss: Linux site controller with Lua scripting, REST API, acts on its own on AC loss; vendor claims 30% fewer emergency truck rolls for an Alaska operator (snippets). DPS NetGuardian: "Derived Alarm" logic by menu (snippet); DPS page: one client cut after-hours callouts by over 75% over six years.
- WIA 2026-03-18: 158,500 towers, 254,850 macrocell sites at end 2025.
- EV: ChargerHelp sells "AI Diagnostics", "Remote-First Resolution" and "Intelligent Dispatch"; InCharge claims up to 80% resolved without a truck roll; Alpitronic two-thirds (vendor, snippets).

## Reasoning notes

- **The local-inference claim.** A dispatch verdict is useful only when the dispatcher, who is off site, receives it. During a comms outage the box cannot deliver it. If the box has its own second link, the product is a backup modem, which is a commodity. After the link returns, the data logger backfills and the cloud can make the same call with more context (weather, peers, history).
- **What sites do in an outage today.** Solar: plant keeps producing; cloud raises a comms alert ranked low by rule (SolarEdge impact 1 of 9). Lift station: pump control is local and keeps running; comms loss is ranked high because status is unknown. Both are rules, and both already exist.
- **Install cost.** Fitting a box needs a site visit, which is itself a truck roll of about US$950 (vendor figure).

## Estimate working (mine)

- Legacy operator: 6.06 rolls per MW-year x US$950 = US$5,757 per MW-year (vendor figures).
- Assume the box removes 10-20% of rolls: US$575-1,150 per MW-year.
- C&I site of 0.3-1 MW: US$170-1,150 saved per site-year.
- Vendor share 20-30%: about US$35-350 per site-year.
- Best-in-class operator (2.37 rolls): total truck spend is about US$2,250 per MW-year, so the saving is under half of the above.
- Site counts for a market size were not sourced; any total is an assumption.

## Not done

- No interviews. No AWWA, EPRI or SEPA benchmarking report was found with truck-roll or callout shares.
- Sensaphone, Ovarro, Trimble Unity, Aquarius, Raycatch, 60Hertz, Arbox and Enphase fleet tools were not read individually.
- EPA workforce page and the Sensaphone case study (D59) were not re-read.
