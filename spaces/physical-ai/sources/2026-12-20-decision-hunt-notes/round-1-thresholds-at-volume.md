# Round 1 — crude thresholds and defaults at huge volume

- **Date:** 2026-12-20
- **Lens:** decisions made at very high volume with a threshold, default, first-come-first-served or blanket policy, because per-item judgment was too costly.
- **Status:** working notes, not a report. Nothing here is a shortlist decision.
- **Source quality:** every link below was seen only as a **search-result summary** (snippet-only). No page was opened and read in full. Access date for all links is 2026-12-20. Kills marked "memory" rest on my recall of incumbents, with no search run.

## Headline (opinion)

This lens is the most incumbent-dense one. Thresholds on machine event streams have attracted tabular ML and, since 2025, vendor "AI agents" for a decade. Of 40 candidates, 22 were pre-screened with 31 searches. No candidate clears all six bars cleanly. Five weak survivors are ranked at the end, each with a named doubt that could kill it. Agriculture produced no survivor.

Two patterns repeat:

1. **Where the item is worth more than about a dollar (invoices, repair orders, claims), a hosted LLM is affordable and the system-of-record vendor shipped it in 2025–2026.** Bar 5 and bar 1 fail together.
2. **Where the item is worth a fraction of a cent (meter events, scans, pings), the inputs are numeric streams owned by the device vendor.** Bar 3 and bar 1 fail together.

## 1. Brainstorm (40 candidates)

Tags: P = `physical-ai`, O = `outside`, A = `ai-appsec`. "Pre" = pre-screened in section 2.

| # | Candidate and buyer | Typed decision | Volume | Today's default and its cost | Inputs and owner | Why cheap typed model | Tag | Pre |
|---|---|---|---|---|---|---|---|---|
| 1 | Facility repair invoices; multi-site retailers and restaurants | Pay / dispute / audit per invoice | Millions a year per platform | Auto-approve under a dollar limit; contractors bill to the limit | Invoice lines, work order text, asset history; buyer's CMMS | Weak: item worth hundreds of dollars | P | Yes |
| 2 | Outside-shop repair orders; fleets and fleet lessors | Approve / negotiate / decline per line | Tens of millions a year | Auto-approve under a dollar limit | Estimate lines, vehicle history; fleet system | Weak | P | Yes |
| 3 | Relay and recloser operations; utility protection teams | Correct / suspect / precursor per operation | Thousands a day per large utility | Momentary operations are not reviewed | Event reports and waveforms; relay vendor formats | Offline inside substations and control networks | P | Yes |
| 4 | Burglar-alarm signals; monitoring centres | Alarm level 0–4 per event | Billions of signals a year | Dispatch on most; false-alarm fines | Zone sequences, call results; monitoring software | Volume | P | Yes |
| 5 | Delivery credits and short-pays; food distributors | Approve / research / write off | Thousands a day per distributor | Write off under $250 | Order, pick, driver and customer history; ERP | Weak | O | Yes |
| 6 | Billing exceptions; utilities | Release / fix / hold per held bill | Millions a year per large utility | Tolerance thresholds, clerks, or loosened limits | Reads, account history; billing system | Volume | P | Yes |
| 7 | Driver vehicle inspection defect notes; fleets | Out of service / schedule / ignore | Millions a day in the US | Template severity map | Free-text defect notes; telematics vendor | Volume | P | Yes |
| 8 | Failed charging sessions; charge-point operators | Fault owner and auto-refund yes/no | Billions of sessions soon | Driver must call; no refund | Protocol logs; operator back end | Volume | P | Yes |
| 9 | Cycle-count variances; warehouses and 3PLs | Post / recount / investigate per variance | Thousands a day per large site | Post automatically inside a quantity or value tolerance | Transaction history, scans; buyer's WMS | Volume, and it can run on the site server | P | Yes |
| 10 | Dig-notification tickets; utilities and telcos | Clear / locate / high-risk | Hundreds of millions of transmissions a year | Buffer polygons; 30–35% needless dispatch | Ticket text, maps; ticket system | Volume | P | Yes |
| 11 | Warranty claims; equipment makers | Approve / audit / deny | Millions a year | Auto-approve under a limit | Claim narrative, parts, history; warranty system | Weak | P | Yes |
| 12 | Water leak alerts; water utilities | Notify / suppress / call | Millions of meter-days | Fixed continuous-flow threshold | Interval reads; meter vendor head-end | Volume | P | Yes |
| 13 | Controlled-substance orders; drug distributors | Ship / hold / report | Millions of lines a day | Statistical thresholds | Order history, due-diligence notes; distributor | Privacy, audit trail | O | Yes |
| 14 | Proof-of-delivery notes; carriers and shippers | Exception notation yes/no | Billions a year | Nobody reads them | Scanned receipts; document system | Volume | P | Yes |
| 15 | Technician completion notes; utilities | Follow-up needed yes/no and type | Millions a year | Notes are not read | Free text; field-service system | Weak | P | Yes |
| 16 | Completed field jobs; telcos, utilities, installers | Audit this job yes/no | Millions a year | Random 5–10% sample | Job record, tech history, notes; field-service system | Weak | P | Yes |
| 17 | Return requests for electronics; makers and depots | Likely no-fault-found yes/no before return | Millions a year | Accept all; 20–50% test fine | Complaint text, device logs; maker | Weak | P | Yes |
| 18 | Incoming lots; manufacturers | Inspect / reduce / skip | Thousands a day | Fixed sampling tables | Supplier history; quality system | None | P | Yes |
| 19 | Work orders in leased buildings; property managers | Bill tenant yes/no | Millions a year | Do not bill | Lease text, work order text; property system | Weak | O | Yes |
| 20 | Safety signals in complaints, returns and reviews; brands and retailers | Safety incident yes/no and hazard type | Millions to hundreds of millions a year per large firm | Keyword lists or nothing; late-report penalties | Review, return and contact text; the firm itself | Volume; pinned model as an audit record | O | Yes |
| 21 | Pre-shift equipment checklists; warehouses and fleets | Credible / pencil-whipped | Millions a day | Nobody checks | Form timing and answers; checklist app | On-device | P | Yes |
| 22 | Downed-wire reports; electric utilities | Priority score per report | Thousands per storm | Assess every wire; standby crews wait | Caller text, meter pings, ownership maps; outage system | Burst volume in storms | P | Yes |
| 23 | Meter event streams; utilities | Actionable yes/no per event bundle | Billions a year | Events discarded | Meter events; meter vendor | Volume | P | Yes (partial) |
| 24 | Doorstep leave / redirect; parcel carriers | Leave / locker / signature | Billions a year | Value threshold for signature | Address history, parcel value; carrier | Volume | P | Memory |
| 25 | Returns disposition; retailers | Restock / refurbish / liquidate / keep | Billions a year | Blanket rules | Item, condition; returns platform | Volume | P | Memory |
| 26 | Hazardous-goods and waste class per item; retailers, 3PLs | Class per item | Millions of items | Seller self-declares; treat unknowns as hazardous | Safety sheets, descriptions | Weak | P | Memory |
| 27 | Freight accessorial charges; shippers | Pay / dispute | Millions a year | Pay inside a tolerance | Invoices, contracts | Weak | O | Memory |
| 28 | Point-of-sale exceptions; retailers | Flag yes/no | Billions a year | Fixed rules | Transaction logs | Volume | O | Memory |
| 29 | Phantom inventory; retailers | Trigger count yes/no per item-store | Billions of item-store-days | No sales in N days | Sales and stock data | Volume | P | Memory |
| 30 | Refrigeration and fuel-tank alarms; grocers, fuel retailers | Dispatch / ignore | Millions a year | Dispatch on all | Controller alarms | Volume | P | Memory |
| 31 | Door-forced and door-held alarms; corporate security | Real / nuisance | Millions a year | Ignored | Badge and door events | Volume | P | Memory |
| 32 | Hot and cold complaints; building owners | Adjust / dispatch / ignore | Top work-order type | Dispatch a technician | Complaint text, building controls | Weak | P | Memory |
| 33 | Micro-stop reason codes; plants | Cause per stop | Thousands a day per line | Stops under five minutes go uncoded | Controller alarm sequences | Plant-floor offline | P | Memory |
| 34 | Test-station fails; electronics makers | Retest / debug / scrap | Billions of units | Retest up to N times | Test logs | Volume | P | Memory |
| 35 | Cold-chain excursions; pharma and food shippers | Accept / test / reject | Millions of shipments | Reject on any excursion | Temperature logs, stability data | None: it is a calculation | P | Memory |
| 36 | Transformer oil samples; utilities | Normal / resample / investigate | Millions a year | Standard gas limits | Lab results | None | P | Memory |
| 37 | Pesticide application records; ag retailers, processors | Label-legal yes/no | Hundreds of millions a year | Applicator memory | Label text, application record | Offline in field | P | Memory |
| 38 | Selective dry-cow treatment; dairies | Antibiotic yes/no per cow | Millions a year | Blanket treatment | Herd records | On-farm | P | Memory |
| 39 | Sensitive data in log lines; software firms | Contains personal data or secret yes/no | Trillions of lines | Regular expressions | Logs; the firm itself | Volume makes an LLM impossible | A (weak) | Memory |
| 40 | Preventive-maintenance tasks; plants and facilities | Do / defer / skip | Millions a year | Calendar schedule | Past findings text, condition data | Weak | P | Memory |

## 2. Pre-screen log

Bars: 1 incumbent · 2 really a rule · 3 inputs are perception or locked · 4 payer already wins or pain undocumented · 5 hosted LLM does as well · 6 buyer fragmented.

| # | Candidate | Searches | What turned up | Verdict |
|---|---|---|---|---|
| 1 | Facility repair invoices | 2 | ServiceChannel's own invoice auto-approval is still a dollar rule ([help page](https://servicechannel.atlassian.net/wiki/spaces/SCU/pages/557613062/Configuring+Invoice+Auto-Approval)); its AI works at work-order creation ([Spring 2026 release](https://servicechannel.com/blog/spring-2026-product-release/)). But Vixxo sells line-level AI invoice audit ([Vixxo](https://www.vixxo.com/facilities-management-news/can-ai-detect-overcharges-in-facilities-management-invoices)) and Facilio sells AI invoice validation ([Facilio](https://facilio.com/blog/ai-invoice-validation-facilities-management/)). | **Kill: 1, 5** |
| 2 | Fleet repair orders | 1 | Fleetio Service Advisor, open beta March 2026, auto-approves when its assessment is acceptable ([Fleetio](https://www.fleetio.com/resources/press/fleetio-launches-ai-service-advisor-to-simplify-and-accelerate-fleet-maintenance-approvals)). Element's DigiAdvisor rates each line ([Automotive Fleet, Aug 2026](https://www.automotive-fleet.com/articles/how-element-uses-ai-to-streamline-fleet-maintenance-decisions)). ServiceUp audits estimates ([SDC Exec](https://www.sdcexec.com/22970552)). | **Kill: 1** |
| 3 | Relay and recloser operations | 4 | Pain is real: one paper says utilities often do not analyse momentary interruptions (URL not pinned). SCE "has no automated way to rapidly process the data" ([ORNL](https://www.ornl.gov/news/new-ai-enhanced-tools-detect-electrical-arcing-reduce-wildfires)). ComEd staffs a team to review each record ([DistribuTECH 2025](https://www.distributech.com/2025-technical-conference-sessions/inside-comeds-operational-analysis-with-distribution-automation)). But SEL lists Blueframe Automated Fault Analysis as "coming soon", analysing every record from relays and reclosers ([SEL](https://selinc.com/software/automated-fault-analysis-afa/)); Qualitrol has an ML classifier pilot ([Qualitrol](https://www.qualitrolcorp.com/knowledge-center/technical-papers/qualitrol-whitepaper/ai-fault-record-analysis)); EPRI plans algorithms in 2026 ([EPRI](https://transmission.epri.com/p34_analytics/pofs/p34002)). | **Weak survivor.** Likely to fail 1 and 3 once SEL ships |
| 4 | Burglar-alarm scoring | 1 | The ANSI/TMA AVS-01 standard already defines a five-level score that operators or automation software apply ([TMA](https://tma.us/standards/tma-avs-01-alarm-validation-standard/); [SDM](https://www.sdmmag.com/articles/104469-bridging-the-gap-how-avs-01-addresses-longstanding-tensions-between-alarm-monitoring-companies-and-public-safety-agencies)). | **Kill: 2** |
| 5 | Food distributor credits | 1 | A vendor post confirms the default: short-pays under $250 are written off, and it sells an agent for it ([CallSphere](https://callsphere.ai/blog/food-distributors-write-off-short-pays-under-250-an-overnight-agent-re.md)). Descartes sells discrepancy automation ([Descartes](https://www.descartes.com/resources/knowledge-center/automate-osd-management-protect-profits-customer-relationships)). No share-of-sales figure found. Close to Gemini pick 9. | **Kill: 1, 5** |
| 6 | Utility billing exceptions | 1 | Wipro sells AI exception triage ([Wipro](https://www.wipro.com/business-process/solutions/smart-exception-and-case-lifecycle-management/)); Infosys and SAP partners do the same. | **Kill: 1** |
| 7 | Inspection defect notes | 1 | Samsara checks report quality with AI ([Samsara](https://www.samsara.com/ca/products/telematics/dvir)). Severity is mapped in the template, so routing is deterministic ([Fleetrabbit](https://fleetrabbit.com/blogs/post/zero-touch-maintenance-agentic-ai-dvir-to-bay-booking)). | **Kill: 1, 2** |
| 8 | Failed charging sessions | 1 | Monta, ChargeLab, Driivz, Tridens and Noodoe all read protocol logs and classify faults ([Monta](https://monta.com/en/?p=31569)). No auto-refund product found, but it is a small add-on for them. | **Kill: 1, 3** |
| 9 | Cycle-count variances | 2 | Oracle and Infor WMS post or hold variances by quantity and value tolerance ([Oracle](https://docs.oracle.com/en/cloud/saas/warehouse-management/26a/owmol/selection-criteria-button.html); [Infor](https://docs.infor.com/wms/11.5.x/en-us/sceolh/qmi1612894273973.html)). ASCM says root-cause work is usually skipped ([ASCM](https://www.ascm.org/ascm-insights/inventory-discrepancy-inquiries/)). Blue Yonder describes an inventory agent that detects anomalies ([Blue Yonder, 2025](https://blueyonder.com/blog/2025/optimizing-inventory-operations-with-generative-AI)). No dedicated product found. | **Survivor** |
| 10 | Dig-notification tickets | 1 | Irth sells AI ticket screening that recommends clear or locate; Cox uses it to auto-clear ([Irth](https://irthsolutions.com/damage-prevention/811-ticket-screening)). Pain figure: 30–35% needless dispatches ([AT&T, 2023](https://about.att.com/blogs/2023/call-before-you-dig.html)). | **Kill: 1** |
| 11 | Warranty claims | 1 | Tavant claims 90%+ of claims automated and scores each for fraud ([Tavant](https://tavant.com/products/warranty-ai/)). | **Kill: 1** |
| 12 | Water leak alerts | 1 | Defaults are fixed thresholds, such as 37 gallons over 48 hours ([Colorado Springs Utilities](https://www.csu.org/blog/ami-continuous-water-use-alert-program)). The reported problem is customer follow-through, not alert volume ([AWE study](https://allianceforwaterefficiency.org/wp-content/uploads/2023/03/An-Evaluation-of-AMI-Enabled-Proactive-Leak-Notification-Programs.pdf)). | **Kill: 3, 4, 6** |
| 13 | Controlled-substance orders | 1 | IQVIA sells an AI module for suspicious-order monitoring ([IQVIA, 2026](https://www.iqvia.com/-/media/iqvia/pdfs/us/fact-sheet/2026/iqvia-som-ai-fact-sheet-2026.pdf)). | **Kill: 1** |
| 14 | Proof-of-delivery notes | 1 | V7 and Kognitos read handwritten shortage and damage notes ([V7](https://www.v7labs.com/go/automations/proof-of-delivery-verification)). | **Kill: 1, 3** |
| 15 | Technician completion notes | 1 | Essential Energy mines field notes with AI ([iTnews, Apr 2026](https://www.itnews.com.au/news/essential-energy-turns-to-ai-for-safety-inspections-625091)); Salesforce sells work summaries. No evidence that missed follow-ups cost money. | **Kill: 4, 5** |
| 16 | Field-job audit selection | 1 | Random sampling is the stated norm; guides propose a risk lane ([FitGap](https://us.fitgap.com/stack-guides/auditing-technician-performance-fairly-with-qc-sampling-and-risk-based-inspection-plans)). ServicePower pushes photo checks instead ([ServicePower](https://www.servicepower.com/blog/the-end-of-the-random-field-audit)). No selection product found. No cost figure found. | **Weak survivor** |
| 17 | No-fault-found returns | 1 | Bruviti sells pre-return log triage across appliances, network gear and data-centre hardware ([Bruviti](https://bruviti.com/s/high_tech_network/warranty_returns/operator-problem_solving.html)). | **Kill: 1** |
| 18 | Incoming-lot sampling | 1 | Switching rules are standard tables; iFactory applies them from a supplier score ([iFactory](https://ifactoryapp.com/quality-control-management/incoming-inspection-process-ai-sampling-skip-lots)). | **Kill: 2** |
| 19 | Tenant bill-back | 1 | Vendors claim lease-aware checks; no independent evidence ([Propmodo](https://propmodo.com/the-real-problem-with-ap-automation-in-cre-isnt-extraction-its-judgment/)). Low volume per owner. | **Kill: 5** |
| 20 | Product-safety signals | 2 | Penalties for late reporting in 2026: Johnson Health Tech $16.875M, Royal Sovereign $16.025M, Clorox $14.15M, Shimano $11.5M, Daikin $8.5M ([Buchalter, May 2026](https://www.buchalter.com/blogs/cpsc-escalates-enforcement-in-2026-expanded-market-oversight-civil-penalties-and-criminal-exposure/); [Arnold & Porter, Mar 2026](https://www.arnoldporter.com/en/perspectives/blogs/consumer-products-and-retail-navigator/2026/03/shimano-agrees-to-settle-cpsc-late-reporting-charges)). Shimano held 150+ reports before filing. A 2026 bill would remove the penalty cap ([CAP Act one-pager](https://www.welch.senate.gov/wp-content/uploads/2026/08/20260804-CAP-Act-One-Pager-2.pdf)). The incumbent search returned only drug-safety tools (IQVIA, Veeva), none for consumer goods. | **Survivor** |
| 21 | Pencil-whipped checklists | 1 | Vendors already flag 30-second completions and lock the truck until done ([MMH](https://www.mmh.com/article/lift_truck_tips_beyond_checklist_compliance)). | **Kill: 1, 2** |
| 22 | Downed-wire reports | 1 | Blanket policy confirmed: Dominion assesses every reported wire and says it takes time after storms ([Dominion](https://www.dominionenergy.com/virginia/report-outage-or-emergency/downed-power-lines)). Ubicquia claims AI that ranks storm events from its own pole sensors ([T&D World](https://tdworld.com/vegetation-management/news/55140679/ubicquia-ubicquia-launches-ai-powered-storm-watch-and-vegetation-encroachment-reporting)). No figure found for the share that are not power lines. | **Weak survivor** |
| 23 | Meter event streams | 1 | Pain confirmed: 70–80% of outage messages at BC Hydro were unwanted ([Renewable Energy World](https://www.renewableenergyworld.com/?p=8079831594)). Itron, GE Vernova and Landis+Gyr all sell the filter; a 2027 DistribuTECH talk covers it ([DistribuTECH](https://www.distributech.com/2027-event-agenda/from-ami-alarms-to-action-leveraging-ai-and-grid-edge-data-for-predictive-outage-management)). | **Kill: 1, 3** |

Memory-only kills (no search run): 24 UPS DeliveryDefense address score · 25 Optoro, goTRG · 26 Smarter Sorting, WERCSmart, Hazcheck Detect · 27 Loop and freight auditors · 28 Appriss, Agilence · 29 Zebra, RELEX · 30 Axiom Cloud, Titan Cloud · 31 HiveWatch, Vector Flow · 32 JLL Hank · 33 MachineMetrics and other OEE tools · 34 OptimalPlus · 35 and 36 are calculations · 37 Agrian label database · 38 is a threshold and the buyers are fragmented · 39 Cribl, Datadog, Nightfall · 40 Maximo, MaintainX.

## 3. Top 5 survivors, ranked

None is solid. Rank reflects how many bars each clears, not conviction.

### 1. Product-safety signal triage for consumer goods — `outside`

- **Buyer:** product-safety and compliance heads at consumer brands, importers and retailers.
- **Decision:** per complaint, return reason, review or contact note: safety incident yes/no, hazard type, abstain. Positives feed the firm's reporting clock.
- **Why not done today:** signals sit in review, return and call-centre text that compliance staff never see. Keyword lists are the default.
- **Evidence:** five late-reporting penalties of $8.5M–$16.9M in 2026; Shimano held 150+ reports; a bill to remove the cap (links in row 20).
- **Incumbents checked:** two searches found only drug-safety signal tools. Not checked: review-analytics vendors, recall-service firms, large retailers' in-house tools.
- **Biggest doubt:** bar 5. A hosted LLM with enterprise terms handles this volume at acceptable cost. The cheap typed model matters only as a pinned, auditable record.

### 2. Cycle-count variance disposition — `physical-ai` (weak fit)

- **Buyer:** operations heads at 3PLs and large distribution centres.
- **Decision:** per variance: post, recount or investigate, with a likely cause (mis-pick, unit-of-measure error, mis-slot, loss).
- **Why not done today:** WMS posts anything inside a quantity or value tolerance. Root cause is skipped.
- **Evidence:** Oracle and Infor tolerance rules; ASCM on skipped root-cause work (row 9). No dollar figure found.
- **Incumbents checked:** no dedicated product in two searches. Blue Yonder describes an inventory agent. Drone-count firms attack the same pain by counting more.
- **Biggest doubt:** bars 1 and 2. This is tabular anomaly scoring, and the WMS vendor owns the data and can ship it.

### 3. Downed-wire report priority — `physical-ai`

- **Buyer:** storm and outage managers at electric utilities.
- **Decision:** a score per report for dispatch order: likely energised primary, likely secondary, likely telecom, abstain.
- **Why not done today:** blanket policy treats every report as live, so crews stand by wires that are not theirs.
- **Evidence:** Dominion's stated practice (row 22). No figure for the non-power share.
- **Incumbents checked:** Ubicquia ranks storm events from its own sensors. Outage-system vendors not checked.
- **Biggest doubt:** bar 4. The pain is storm-only, the cost is unquantified, and a wrong "low" carries fatal liability, so utilities may refuse any ranking.

### 4. Screening every relay and recloser operation — `physical-ai`

- **Buyer:** protection and distribution-automation engineers at utilities.
- **Decision:** per operation: correct, suspect misoperation, or precursor worth review.
- **Why not done today:** engineers review only lockouts and major events; momentary operations go unread.
- **Evidence:** SCE, ComEd and the unpinned paper (row 3).
- **Incumbents checked:** SEL's Automated Fault Analysis is announced but not shipped; Qualitrol pilot; EPRI 2026 work.
- **Biggest doubt:** bars 1 and 3. The key input is waveform data in the relay vendor's format, and the dominant relay vendor is about to ship this.

### 5. Risk-based selection of field jobs to audit — `physical-ai` (weak fit)

- **Buyer:** quality heads at telcos, utilities and installer networks that audit contractor work.
- **Decision:** per completed job: audit yes/no.
- **Why not done today:** a random 5–10% sample is the norm.
- **Evidence:** practitioner guides only (row 16). No cost or defect-rate figure.
- **Incumbents checked:** none found for selection; ServicePower and others check photos instead.
- **Biggest doubt:** bar 4. No documented pain, and photo checks of every job may make selection moot.

## 4. Gaps in this round

- No page was read in full; every claim above needs a primary-source check before it enters a report.
- Seventeen kills rest on memory of incumbents.
- No agriculture candidate survived. The buyers are fragmented or the decision is a label lookup.
- Telecom network events were not searched; I treated AIOps as crowded from memory.
