# Manufacturing and operations services: gaps and plan to fill them

- **Space:** physical-ai
- **Date:** 2026-12-22
- **Type:** market scan; coverage audit and research plan
- **Status:** draft; source review and selected primary-source checks completed; customer validation not run
- **Input:** [Preserved 24-problem breakdown and provenance](../../sources/2026-12-22-manufacturing-operations/README.md).

## Summary

- The breakdown is a useful problem map. Its main missing bridge is evidence that a defined buyer will purchase an outside service that improves on the current process. Hiring activity supports investigation, not outsourced demand. [E1]
- Manufacturing coverage needs explicit supplier-quality containment, revision/change control, in-process quality, contract-manufacturer handoffs and factory-to-field corrective-action workflows. Operations needs routine throughput and intervention analysis alongside repairs. These are coverage questions, not newly validated opportunities.
- Buyers, pricing models, metrics, barriers and pilots are **partly described or said to exist in an unseen spreadsheet**. Recover and inspect those details before calling them absent or duplicating them. The local 270-request workbook is separate evidence. [E1–E3]
- Generic failure investigation has competitive overlap: Instrumental, Tulip, MaintainX and Foxglove advertise relevant capabilities, while Formic bundles support. The research must find a specific remaining gap. Vendor pages establish advertised alternatives, not achieved results or demand for us. [E6–E10]
- Proposed sequence: restore provenance → map workflows and alternatives → collect past-case and data-access evidence → define one bounded service → test paid delivery and repeat purchase. Plan roughly ten working days for the first research pass, conditional on access; a live pilot and outcome follow-up come later. This is a planning estimate.

## Question

What information is missing from the manufacturing and operations service thesis, and what work will add enough evidence to choose the next test?

Manufacturing here means **building robots and their subsystems**. Operations means **running and supporting deployed robots**. Factories that use robots are a separate customer segment from factories that build them. Deployment and reliability testing remain adjacent workflows; their demand cannot automatically validate either service.

## Findings

### 1. Preserve what is already present

The supplied text names 24 problems, proposes services and gives illustrative buyer/value examples. It says the associated spreadsheet includes individual jobs, target buyers, monetization, metrics, barriers and four pilots. Those spreadsheet fields have not been inspected. Exact job URLs, collection dates, classification rules and pilot designs are not available in the pasted summary. [E1]

Recounting the supplied responsibility rows gives **50 field-service + 48 deployment + 42 testing + 38 manufacturing = 178 roles**. The stated **49 / 42 / 38 / 36** figures concern companies hiring in broad categories and must remain separate; overlaps and company-level deduplication are unknown. Neither set is a market-size estimate. The claimed 102-company sample and exclusion of nine title-only listings remain source-author claims until the job workbook is audited. [E1]

The existing lifecycle report already covers 28 components/manufacturing and 21 operations/maintenance request records, plus related deployment and testing requests. Reuse that corpus to look for outside purchasing, but distinguish tenders, awards, partner recruitment and grants. Its December 18 statuses are historical and need rechecking before action. [E2]

### 2. Decision-critical information to add

This table is an analytical audit of the supplied summary, not a claim that these gaps apply to every robotics company.

| Priority / gap | Current state | Information to add | Evidence that would resolve the gap |
| --- | --- | --- | --- |
| P0 — source traceability | Jobs and pilots referenced; underlying file uninspected | Exact job text/URL, employer, date, duplicates, primary responsibility, outsourcing language; inspect the four pilot designs | Reproducible job register linked to all 24 problems; unresolved records explicitly flagged |
| P0 — segment and payer | Example buyers named; segments broad | OEM vs contract manufacturer vs integrator vs facility operator; prototype/ramp/steady production; user, budget owner, approver and who bears losses | Recent case, actual cost allocation and purchase route from each candidate segment |
| P0 — separate purchase | Hiring used as resource-spend proxy | Past outsourcing, bundled support, supplier obligations, purchase trigger, procurement requirements and a separately priced deliverable | Actual outside engagement/contract or later paid offer; interest alone stays weak evidence |
| P0 — current alternatives | No systematic comparison in pasted summary | Customer's own engineers, spreadsheets/BI, manufacturing execution (MES), quality (QMS), maintenance (CMMS), product/change (PLM) tools, OEM support and consultants | Side-by-side review of the same case using the existing process and proposed service |
| P0 — usable evidence | Data access acknowledged as a challenge | Available fields, permissions, export effort, stable IDs, time alignment, completeness, ownership and supplier/customer access boundaries | A real sample joined and reviewed with the customer's engineer; document missing links |
| P0 — action and proof | Associations imply possible causes; verification not specified | Alternative explanations, physical confirmation needed, accountable action owner, approval and recurrence follow-up | Engineer-reviewed hypothesis, agreed confirmation method, authorized corrective action and comparable follow-up |
| P1 — pain and benefit | Hypothetical economics; example metrics | Actual event frequency, engineering time, rework/scrap, repeat visits, waiting time and incremental expense; identify the binding constraint | Records plus finance/operations review; distinguish recoverable capacity from cash savings |
| P1 — delivery and pricing | Monthly/per-fleet model suggested | Setup, cleaning, integrations, expert hours, travel, instruments, callbacks, follow-up and support; quote unit and renewal trigger | Costed manual delivery and an actual fee; customer value does not establish willingness to pay |
| P1 — reachable market and acquisition | Preliminary opportunity ranking | Named reachable buyer cohort, purchasing frequency, channel access, sales cycle and annual spend scenarios | Bottom-up range with explicit assumptions; job counts must not substitute for customer counts |
| P1 — repeatability and founder fit | Service-first, limited-hardware assumption | Which work repeats across incidents/customers; available domain skill, customer access, time, capital and geography | Second independent delivery with measured setup effort; founder constraints remain unknown until supplied |

The $216,000 annual saving in the example is arithmetically consistent: 1,000 × 15% × $400 × 12 × 30%. Its inputs are hypothetical. Add the avoidable fraction of cost, intervention expense, customer adoption and a credible comparison before estimating realized value. Recovered employee time and avoided lost production must not be counted twice. [E1; analytical qualification]

### 3. Add missing workflow coverage without multiplying overlapping ideas

The following are proposed additions to the coverage map, not evidence of unmet demand.

| Coverage to add or deepen | Concrete question / records | Boundary with existing work |
| --- | --- | --- |
| Incoming supplier quality and containment | Which received lots fail inspection, which units used them, and what can still be quarantined or replaced? Receipt, lot, inspection and disposition records | Extends component traceability; exact-part sourcing in Map C is a different purchase |
| Engineering change and build configuration | Did the unit use the approved BOM, hardware, firmware, calibration and test revision effective on that build date? | Deepens prototype transfer and traceability; avoid treating every revision mismatch as a defect |
| In-process assembly quality | Where do missed steps, torque/calibration errors, instruction gaps or rework loops originate? | Distinguish quality from assembly speed; assess training and standard work as possible remedies |
| Test and measurement validity | Is the product faulty, or are fixtures, instruments, test limits or test software producing false failures? | Already named under testing; connect it to factory yield instead of creating a duplicate opportunity |
| Production planning and material flow | Are shortages, work-in-process queues, changeovers or scheduling causing missed output despite adequate equipment uptime? | Distinguish line constraints from equipment stoppages and nominal capacity |
| Contract-manufacturer handoffs | Who holds build/test records, owns containment and pays for rework when the OEM and factory disagree? | A contract/data-access question within manufacturing; no assumption that the OEM controls supplier records |
| Corrective-action closure across factory and field | Can a returned unit or repeat repair be linked to its build, disposition, engineering change and verified field outcome? | Connects yield, returned-equipment inspection and recurring failures; a report alone does not close the loop |
| Routine fleet operations | What causes missed missions, human interventions, queueing, charging delays, consumable shortages or operator errors during otherwise healthy operation? | Deepens post-install performance; distinguish robot downtime from site/workflow constraints |

For the original 24 problems, add these minimum questions to each row when recovering the spreadsheet. This is a completion checklist, not 24 separate research projects:

| Original group | Existing problems → information to add |
| --- | --- |
| Field service / six | **Remote troubleshooting:** sufficient evidence before travel? **Recurring failures:** recurrence definition and operating exposure? **Preventive maintenance:** usage history and existing interval baseline? **On-site repairs:** authorization, parts and first-visit constraints? **Service coordination:** current dispatch/SLA and ownership? **Returned inspection:** disposition and factory feedback? |
| Deployment / six | **Feasibility:** actual task mix and economic acceptance? **Readiness:** who bears a missed prerequisite? **Scheduling:** critical dependency and contractor authority? **Configuration:** robot/interface versions and approval? **Acceptance:** contractual metrics and authorized signatory? **Post-install performance:** upstream constraints and ongoing purchase trigger? |
| Testing / six | **Failure reproduction:** observability and reproducibility? **Regression:** customer baseline and release decision? **Durability:** physical samples, operating exposure and test duration? **Equipment reliability:** calibration and false-fail evidence? **Coverage:** defined scenario universe and risk? **Fault isolation:** engineer-confirmed ground truth and required physical work? |
| Manufacturing / six | **Prototype transfer:** revision and instruction consistency? **Bottlenecks:** measured station/queue times and material constraints? **Yield/rework:** first-attempt vs retest outcomes and avoidable cost? **Stoppages:** event evidence and downstream output impact? **Cost/capacity:** binding constraint and achievable benefit? **Traceability:** complete as-built genealogy and actionable containment? |

### 4. Test the generic investigation thesis against real alternatives

Selected primary-source checks establish overlap, without proving that every buyer is well served:

| Alternative | Checked capability or practice | Research implication |
| --- | --- | --- |
| Instrumental | Advertises joining unit-level supplier, assembly and return signals, correlating test/process data and deploying production controls. [E6] | Joining factory records and suggesting causes needs a narrower advantage or a service-delivery gap |
| Tulip | Advertises in-process checks, nonconformance routing, genealogy and rework verification. [E7] | Compare against configuring the customer's manufacturing/quality workflow |
| MaintainX | Documents work-order-linked failure reports, incident/repair timing, causes and actions. [E8] | Separate better investigation from structured maintenance reporting |
| Foxglove | Demonstrates automated recording review, typed events and evidence-linked issue creation. [E9] | Event extraction and an AI-written incident report are an insufficient differentiation claim on their own |
| Formic / internal OEM tools | Formic includes diagnostics, support and spare-parts service. Figure describes internally built factory/service systems and a field-to-engineering feedback loop. [E10, E4] | Compare against bundled and internal delivery; identify the actual payer for any remaining gap |

The Figure and Pickle examples support the importance of manufacturing and validation work, not purchasing our service. Figure reports over 50 in-process inspection points, over 80 functional tests, robot end-of-line first-pass yield above 80% and battery-line yield of 99.3%. Those yields have different denominators and cannot establish a shared defect rate or outside-service budget. Pickle's published physical-setup and simulated-test timings concern different activities, so they do not establish a universal test-cost saving. [E4–E5]

## Plan to add the missing information

All tasks below are **proposed / not run**, except this source audit and the selected checks above. Owners are functions to assign, not people already committed. Days are working-day estimates relative to a future start; interviews and access may extend the schedule. No outreach is included in work completed here.

### First research pass: approximately ten working days

| Order / timing | Owner | Work and output | Completion criterion / dependency |
| --- | --- | --- | --- |
| 1 / days 1–2 | Research lead | Obtain the referenced job workbook; audit dates, employers, duplicates, classifications and four pilot cards. Produce a source register and 24-row coverage matrix | Every supplied problem has an exact evidence locator or an explicit missing-source flag. Reconcile role totals and employer overlaps where possible. If workbook access fails, label the job thesis unverified and continue independent research |
| 2 / days 1–3 | Research lead | Review the existing 28 manufacturing and 21 maintenance records, then related testing/deployment briefs. Tag buyer, request type, outside work, scope, paid/awarded status, eligibility and date; recheck relevant primary notices | Each of the 49 core records is reviewed or flagged inaccessible. Separate independent buying examples from hiring, grants and partner searches; no required quota of positive findings |
| 3 / days 2–4 | Research lead + domain reviewer | Build two comparable segment briefs: robot/subsystem manufacturing quality and recurring deployed-fleet failures. Add the workflow coverage above and compare internal/OEM tools, a relevant platform and a service alternative | Each brief names user/payer, trigger, baseline process, remaining gap and disconfirming evidence. Record advertised vs observed capabilities separately |
| 4 / days 3–5 | Data/integration reviewer | Specify minimum data for each segment, sample export format and join audit. Draft a cost/value model and a bounded service package for each | List required vs optional fields, source owners, access effort, physical work and exclusions. Mark feasibility unknown until actual customer records are inspected |
| 5 / days 5–10, access dependent | Customer researcher + domain reviewer | Conduct, subject to recruitment and access, 6–8 past-case interviews across at least four independent firms, split across both segments. Seek anonymized incident/build records and the current support/purchasing process | Record raw firm/interview counts, missing participants and contrary cases. Target at least two independent record-backed cases per segment; unmet access targets remain inconclusive |
| 6 / after tasks 3–5 | Research lead + engineer | Compare segments on evidence of paid pain, access, incremental value and delivery effort; propose the next narrow experiment | Recommend one test or further learning with reasons. Keep unknowns explicit; do not rank on summed speculative scores or change portfolio status |

These targets limit the first pass; they do not establish prevalence or validate a market. For market sizing, start with a named reachable cohort and low/base/high assumptions for qualifying fraction, purchase frequency and fee. Do not multiply all robotics companies or advertised losses by an assumed subscription price.

### Information capture for each candidate service

Use one record per **segment × trigger × purchase**, with: source/date; observed past case; user; budget owner; technical/change approver; current tools and contract; event frequency/denominator; cost borne; proposed deliverable and fee unit; required evidence and rights; physical tasks; baseline; success measure; delivery cost; repeat-purchase trigger; contradictory evidence; confidence; next test. Preserve the original classification and proposed pilot before adding audit fields.

For interviews, ask for the last two or three incidents: what happened, who investigated, records used, elapsed and hands-on time, fix, verification, expenditure, outside help and why existing tools were insufficient. Ask what purchasing an equivalent investigation would require. General enthusiasm is not a paid-demand result.

### Data audit before a pilot

For manufacturing, request unit/subassembly serials, supplier lots, approved and actual revisions, station/fixture IDs, test software/limits, **all test attempts**, results, timestamps, work orders, defects, disposition and rework. For operations, request asset/configuration history, tickets, fault logs, operating hours or missions, site conditions, repairs, replaced parts, labor/travel/parts costs and subsequent operation. Include successful units and non-recurrent incidents as well as failures.

Audit join coverage, missingness, duplicate/retest handling and time alignment. A batch with many failed units may simply supply most of the fleet; compare failures with exposure. Investigate confounding from revision, station, time period, usage and test changes. A ticket-only sample can test record reconstruction but cannot establish fleet failure rates without operating denominators. A last ticket with no follow-up cannot establish a durable repair.

Deduplicate tickets into incidents and retain asset/batch relationships; repeated records are not independent cases. Include unresolved work where relevant rather than only completed tickets. For retrospective comparison, freeze the evidence available at the investigation date so later repair conclusions do not leak into the proposed diagnosis.

Do not require a universal completeness percentage before seeing the data. Predeclare acceptable coverage and exclusions for the selected decision, then report unlinked cases and sensitivity. If essential genealogy or operating exposure is absent, narrow the question or report that it cannot be answered.

### Conditional manual pilot and follow-up

After the first pass, draft a separate experiment card under the repository framework. Illustrative discovery candidates are **one final-test/rework investigation for one robot/subsystem family** and **one repeat-failure investigation for one deployed robot family**. These are alternative next tests, not selected offers, and do not validate each other.

1. Agree on one decision, authorized data, a fixed deliverable, fee, customer action owner, baseline and delivery-hour cap. Quote preparation, analysis and any physical confirmation separately where their costs differ.
2. Start with an available bounded cohort. The source's proposed 50–100 tickets may test reconstruction and useful analysis; it does not guarantee enough independent recurring failures, adequate follow-up or statistical power.
3. Compare the service with the customer's current process on evidence assembly time, engineer-reviewed usefulness and actions supported. Keep correlation, suspected cause and confirmed mechanism distinct. No automatic production changes or definitive cause claim without supporting confirmation.
4. Measure contribution as collected fee minus replacement-cost labor, data/tools, travel, specialist/physical work and rework/support. Record setup separately from repeat-case effort. A paid pilot with negative contribution validates neither pricing nor scalability.
5. Follow the agreed corrective action for sufficient subsequent units or operating exposure. Predeclare the observation window and comparison before reviewing outcomes. Report concurrent changes, censored cases and uncertainty; a short pilot can establish usefulness without proving avoided failures.
6. Test an actual repeat purchase and delivery for a second independent customer before treating recurring revenue or reusable software as supported. Reconsider the offer if existing tools solve the case at lower incremental cost, data cannot be accessed, the buyer cannot act or no separate purchase emerges.

## Evidence

The gap tables and research sequence are this report's analytical proposals. External product descriptions below are first-party claims, checked for scope rather than benchmarked. They do not establish customer adoption, effectiveness, pricing or an unmet market.

| ID / claim | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| E1 — 24 problems, claimed sample, role arithmetic, referenced workbook/pilots and hypothetical economics | [Supplied text](../../sources/2026-12-22-manufacturing-operations/pasted-background.txt), especially category tables, ranking, closing pilot and footnote | Source date unstated; received/checked 2026-12-22 | Author's research summary. Recounted role rows and example arithmetic; jobs, 102-company coverage, classifications and unseen pilot cards not independently reproduced |
| E2 — existing 28 manufacturing and 21 maintenance records; request-type/status limitations | [Lifecycle report and evidence locators](2026-12-21-robotics-lifecycle-service-requests.md#evidence), E1/E3/E6; [original request workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx) | Workbook snapshot 2026-12-18; prior audit 2026-12-21; report read 2026-12-22 | Existing repository evidence, not a new row-level audit or live status check in this report |
| E3 — current offers and untested status | [Services assumption register](../../assumptions/robotics-services.md) and [evaluation framework](../../../../FRAMEWORK.md) | Read 2026-12-22 | Internal research records; readiness/maintenance and parts offers do not validate production-failure investigation |
| E4 — production checks/yields and internal manufacturing/field-service feedback | [Figure: Ramping Figure 03 Production](https://www.figure.ai/news/ramping-figure-03-production) | Published 2026-04-29; checked 2026-12-22 | Company report; production figures and internal capabilities not independently verified; yields refer to different processes |
| E5 — physical setup versus simulation timing | [Pickle Robot: Simulation](https://www.picklerobot.com/technology/simulation) | Publication date not shown; checked 2026-12-22 | Company description: up to two hours physical setup vs approximately 30-minute simulated test; different activities, not a general cost ratio |
| E6 — factory-data integration, traceability and failure-analysis overlap | [Instrumental product](https://instrumental.com/product/) | Publication date not shown; checked 2026-12-22 | Advertised capabilities; no independent performance check or customer pricing obtained |
| E7 — in-process quality, nonconformance, genealogy and rework | [Tulip nonconformance management](https://tulip.co/quality/nonconformance-management/) | Publication date not shown; checked 2026-12-22 | Advertised configurable workflows; integration effort and effectiveness for the target buyer unknown |
| E8 — structured maintenance failure reports | [MaintainX: Create a Root Cause Analysis Report](https://help.getmaintainx.com/create-a-root-cause-analysis-report) | Publication date not shown; checked 2026-12-22 | Product documentation; workflow availability does not establish automatic diagnosis |
| E9 — automated recording review and evidence-linked issues | [Foxglove Automations example](https://foxglove.dev/blog/automating-analysis-escalation-and-deep-dives-on-robotic-data-with-foxglove-automations) | Page checked 2026-12-22; publication date not established in this audit | Vendor demonstration; overlap with incident extraction/reporting, not proof of cross-system causal investigation |
| E10 — bundled robot diagnostics/support and parts | [Formic full-service automation](https://formic.co/full-service-automation) | Publication date not shown; checked 2026-12-22 | Advertised bundled service; no support contract inspected; does not verify the pasted job description |

## Implications

Prioritize **source recovery, actual purchasing, a usable record sample and comparison with existing tools** before building a horizontal platform. Investigate manufacturing quality and fleet recurrence as separate buyer/workflow candidates; let access and documented incremental value determine the next test. A profitable specialist service may remain a service if integration and engineering judgment do not standardize.

The [existing assumption map](../../assumptions/robotics-services.md) retains its current offers and statuses. This audit adds no paid-use evidence, changes no assumption conclusion and makes no shortlist/park/reject decision. Create a separate stable assumption set only after a specific new offer is defined; do not reuse readiness or parts IDs for production diagnosis.

## Open questions

- Where is the referenced job-description workbook, and what do its four pilot proposals already specify?
- Which buyer and robot family can provide records and approve a useful corrective action?
- Is the remaining bottleneck evidence assembly, diagnosis, physical testing, change approval or implementing the fix?
- Which documented cost can that buyer actually avoid, and what is already included in its contracts?
- What founder access, domain expertise, geography, time and capital should constrain the next test?
