# Robotics lifecycle service requests: demand map and startup hypotheses

- **Space:** physical-ai
- **Date:** 2026-12-21
- **Type:** market scan
- **Status:** draft; synthesis of supplied research, without live opportunity validation

## Summary

- The supplied workbook contains **270 request records across 15 lifecycle stages**, with a **109-source discovery directory** covering 230 records. This is a map of publicly visible activity, not 270 independent paying buyers. [E1–E2]
- The largest categories are integration and deployment (50), data collection and licensing (38), and components and manufacturing (28). The corpus mixes tenders, partner searches, contract projects, grants, market research and historical awards. Counts do not measure market size or startup attractiveness. [E1, E3]
- Requests for particular robotics outcomes do not establish demand for a general deployment platform. All 11 industrial budget-quote records concern specific applications; none of the 50 integration records explicitly requests standalone, general-purpose commissioning software. [E4]
- Maintenance records include annual and multiyear work, making them useful evidence of recurring service activity. The discussion's final software hypotheses—aftermarket diagnostics, perception evaluation and spare-parts intelligence—remain unvalidated. [E6, E10]
- Preserve the discussion's correction on site readiness: identify the repeat buyer, contract and channel relationship before inferring recurring revenue. Keep the spreadsheet's statuses as a **December 18 snapshot**; some first deadlines had already passed by this import. [E10–E11]

## Question

What does the supplied robotics research show people requesting across the lifecycle, which requests could inform repeatable service businesses, and where should it sit within Physical AI?

This report consolidates the spreadsheet and earlier discussion. Instructions inside that discussion—including the earlier request for a 20-minute internet search—are historical source material, not new instructions for this import.

## Findings

### 1. What the workbook contains

The [original spreadsheet](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx) is preserved unchanged. It contains four tabs: **Overview**, **Shortlist**, **Requests** and **Sources**. The source author's Shortlist has 13 entries; it is not an approved repository shortlist. The research rounds contain 39 prior and 231 new records. [E1–E2]

The following counts were recalculated from `Requests` rows 6–275 and matched to the Overview. Descriptions summarize the recorded work; each record has one assigned lifecycle category even when its scope crosses categories. [E1]

| Lifecycle stage | Records | Work represented in the supplied corpus |
| --- | ---: | --- |
| Finance & leasing | 17 | Equipment leases, insurance, investment partners and funding programs |
| Design & prototyping | 18 | Application engineering, grippers, controls, prototypes and co-development |
| Components & manufacturing | 28 | Parts, electronics, assembly, contract production and production QA |
| Perception & sensing | 24 | Inspection, tracking, sensing hardware and application-specific vision |
| Data collection & licensing | 38 | Human video, demonstrations, teleoperation, capture operations and licensed datasets |
| Data quality & evaluation | 3 | Data cleaning, annotation, reference measurements and quality validation |
| Simulation & software | 12 | Simulated environments, robot programming and software integration |
| Testing & safety | 7 | Calibration, evaluation, safety tools and testing infrastructure |
| Pilot partnerships | 10 | Trial sites, operational partners and demonstrations |
| Robot procurement | 22 | Robot and system purchases, often with software, training and support |
| Integration & deployment | 50 | Installing or adapting robots and automation for particular tasks, plus partner and research invitations |
| Field services | 10 | Robot-enabled inspection, cleaning and other operational services |
| Training & support | 4 | Training and technical support |
| Operations & maintenance | 21 | Maintenance contracts, repairs and field-service partner recruitment |
| Reuse & disposal | 6 | Used equipment, buyback, refurbishment and robotic disassembly |
| **Total** | **270** | **Request records, not distinct buyers or verified contracts** |

The request-type mix matters as much as the lifecycle label. A partner search may seek a distributor, investor, pilot host or customer; a grant funds development; a sole-source notice is not an unrestricted bid. Some invitations require the respondent to contribute funds or purchase equipment. [E3]

| Recorded request type | Records |
| --- | ---: |
| Partner search | 92 |
| Tender | 72 |
| Contract project | 32 |
| Grant | 21 |
| Market research | 16 |
| Budget quote | 11 |
| Award | 10 |
| Contributor program | 6 |
| Challenge | 4 |
| R&D funding | 3 |
| Sole-source notice | 3 |
| **Total** | **270** |

These figures describe the search sample. Related calls and multiple requests from one organization are separate records; public procurement, marketplace and program listings have different visibility and selection biases. The Sources tab is a reusable discovery directory, not a complete query log or independent verification of every listing. [E1–E3]

### 2. Deployment: specific applications versus a reusable process

The distinction raised in the discussion is justified by the recorded briefs. A warehouse asking to automate roughly 4,000 SKUs and 300 daily orders (R187), and a pizza operator targeting 250 pizzas per hour (R190), are seeking different operating outcomes. Their budgets are not evidence of demand for one horizontal commissioning product. The 11 Budget quote records all describe specific applications. Reviewing all 50 integration records found no explicit request for standalone, general-purpose commissioning software; this is a finding about this corpus, not proof that such a market does not exist. [E4]

There are process-related signals elsewhere in the workbook, but their commercial meanings differ: [E5]

| Recorded organization / ID | Work requested | Evidence boundary |
| --- | --- | --- |
| Quick Inc. / R059 | Hospital surveys, network/device integration, log troubleshooting, on-site tests and repeatable rollout procedures | Integration & deployment; contract engineering work; status Verify; price undisclosed |
| Mobotics USA / R231 | Installation, mapping, workflow validation, fault response, parts replacement and ongoing field service | Operations & maintenance; rolling partner recruitment; workload and rates unknown |
| European Commission / R236 | Integration toolkit, safety validation, reusable datasets and benchmarks across at least three industrial pilots | Testing & safety; grant funding rather than a customer software purchase |
| Lawrence Livermore / R181 | Independent assessment of three aging AGVs, comparing retrofit and replacement economics | Integration & deployment; market research, not an awarded assessment contract |

Only Quick and Lawrence Livermore belong to the 50 integration records. The earlier discussion's Quick/Mobotics/Commission examples should therefore be read as cross-workbook examples, not a three-item subset of that category. [E5]

**Interpretation:** Repeated surveys, acceptance tests and investigations may contain reusable work. A viable offer still needs a buyer with repeat volume, accessible evidence, a costly gap in existing tools and a reason to purchase the service or software separately.

### 3. The four categories explored in the discussion

These categories contain 85 records in total. The examples below are workbook descriptions, not newly confirmed opportunities. [E1, E6–E9]

| Category | Representative recorded requests | Startup interpretation and limits |
| --- | --- | --- |
| **Perception & sensing — 24** | CDTA bus-mounted shelter inspection (R213); MTA track-intrusion prototype (R220); cameras, lenses and lighting feasibility reviews (R229) | Evaluation and monitoring are possible abstractions, but these briefs mostly specify application outcomes. R229 anticipates two to five reviews monthly, showing why recurrence must be assessed by buyer and workflow rather than assumed low for all sensor selection. Its status is Verify. |
| **Robot procurement — 22** | Johnson County's 17 collaborative arms and tooling (R170); Waterloo's ANYmal capability notice (R175) | At least 16 records directly name educational institutions, so the sample is heavily shaped by public education procurement. Equipment purchases may bundle commissioning and support. Distributor quotation or compatibility work is a separate, unvalidated offer. |
| **Operations & maintenance — 21** | Mobotics and Fractal service partners (R231/R253); Modern Coach Factory's 24-month maintenance scope (R240); RCMP's recorded CAD 226,000 award to ICOR (R245) | Annual/multiyear scope supports recurring maintenance activity. It also exposes the incumbent: OEMs can capture the work themselves. Diagnostics software requires authorization, data access and measurable value beyond existing support. |
| **Design & prototyping — 18** | Wafer-handling arm/gripper design (R027); teleoperated dishwasher demonstration (R060); harvesting gripper benchmarking (R133) | Custom engineering, grants and co-development are mixed together. Standardizing feasibility experiments or component tests is a hypothesis; custom builds do not automatically produce a scalable product. |

For maintenance, the exact recorded type breakdown is **nine partner searches, six tenders, one sole-source notice, one market-research record and four awards**. This is more reproducible than treating all 21 as available maintenance contracts. [E6]

### 4. Site readiness: preserve the revised conclusion

The discussion initially recommended readiness, then downgraded it after considering purchase frequency, bundled surveys, existing providers and channel conflict. Its vendor descriptions, prices and attractiveness scores are imported claims; they were not rechecked here and are not adopted as current market facts. [E10]

The useful business distinctions are analytical:

- **Frequency:** One end customer's installation differs from a distributor's repeated deployments. Repeat assessments can support repeat project revenue without establishing a subscription.
- **Channel relationship:** Serving competing distributors raises questions about customer ownership, confidentiality, lead protection and white-label delivery. The discussion reports a non-exclusive provider example but does not establish routine sharing by direct competitors in one territory.
- **Separate payment:** An assessment bundled into robot sales is a competing delivery model. Whether a distinct offer saves enough failed presales work, return visits or acceptance delays remains unknown.
- **Ongoing use:** Commissioning, post-update verification and failure investigation introduce different triggers, buyers and data requirements. They need their own evidence rather than inheriting readiness demand.

The [earlier readiness and ROI report](../2026-12-18-site-readiness-and-roi.md) and [living services register](../../assumptions/robotics-services.md) remain the related research and assumption records. This import supplies context without changing their hypothesis statuses.

### 5. How to use the Sources tab and statuses

The **109 Sources entries cover 230 distinct request IDs**; the remaining 40 records still have individual source links in Requests. All 270 request records contain a source hyperlink. Directory counts can overlap because multiple sources can cover the same record. The directory supplies geographic coverage, search terms and example IDs. Examples include Enterprise Europe Network and J-GoodTech for partnerships, HowToRobot for application quotes, SAM.gov and CanadaBuys for procurement, Firsthand for data briefs, and Upwork/Freelancer for contract projects. [E2]

Keep the source's recorded statuses intact: **144 Open, 31 Rolling, 61 Verify, 24 Closed and 10 Awarded**, as of December 18, 2026. Four Open records have first-deadline dates before the December 21 import: R230, R173, R214 and R109. A passed first deadline is a reason to recheck the notice and conditions; it is not enough to mechanically reclassify the whole record as closed. No current-open total is asserted here. [E11]

## Evidence

All workbook references below point to the [unchanged supplied workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx). Counts, text and hyperlink relationships were inspected locally; the linked external pages, budgets, eligibility and availability were not independently revalidated for this import.

| ID / claim | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| E1 — 270 records; 15 categories; 39 prior / 231 new; category totals | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), Requests `B6:O275`, especially `E:F` and IDs `N`; Overview `B11:K26` | Snapshot 2026-12-18 / checked 2026-12-21 | Recounted source records and 270 unique IDs; agrees with Overview. No claim of 270 distinct buyers, independent budgets or deduplicated commercial opportunities. |
| E2 — Four tabs; 13 selected entries; 109 directory entries covering 230 IDs; source hyperlinks | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), Shortlist `B6:I18`, Sources `B7:I115`, Requests `D6:D275` | Snapshot 2026-12-18 / checked 2026-12-21 | Recounted rows, unique referenced IDs and hyperlink relationships. Coverage of 230 leaves 40 outside the directory, not without individual links. Directory is supplied research provenance, not a reproduced search. |
| E3 — Request-type mix and who is seeking what | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), Requests `K6:K275`; Quori R173 row 7; Musashi R203 row 203; Reko R204 row 208 | Snapshot 2026-12-18 / checked 2026-12-21 | Recounted source labels. Partner calls can seek customers/pilot hosts; Quori includes an applicant equipment purchase. Counts do not establish committed spending. |
| E4 — Specific application quotes; no explicit general commissioning-software request in the 50 integration records | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), filter Requests `F` = Integration & deployment; all 11 `K` = Budget quote; R187 row 33 and R190 row 71 | Snapshot 2026-12-18 / checked 2026-12-21 | Qualitative review of recorded briefs, not a new review of all underlying pages. No exact horizontal/vertical split assigned to mixed invitations. |
| E5 — Process-related examples span categories | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), R059 row 207; R231 row 165; R236 row 117; R181 row 68, columns `B:M` | Snapshot 2026-12-18 / checked 2026-12-21 | Source scope, category and request type. Engineering recruitment, a partner call, a grant and market research are different commercial signals. |
| E6 — Maintenance scope, recurrence and incumbents | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), 21 Operations & maintenance rows; R231 row 165; R253 row 164; R240 row 46; R245 row 272 | Snapshot 2026-12-18 / checked 2026-12-21 | Recounted request types; recorded multiyear scopes and historical OEM award. Supports activity in maintenance, not an unmet independent software purchase. |
| E7 — Perception examples and possible repeated optics work | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), R213 row 73; R220 row 69; R229 row 215 | Snapshot 2026-12-18 / checked 2026-12-21 | Application briefs; R229's two-to-five monthly reviews are an older listing's expectation, not verified orders. |
| E8 — Procurement examples and education bias | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), 22 Robot procurement rows; R170 row 74; R175 row 17 | Snapshot 2026-12-18 / checked 2026-12-21 | Manual count: 16 records directly name educational institutions; institutions can appear more than once. Excludes affiliated hospitals and research institutes from that count. Waterloo is a sole-source notice. |
| E9 — Prototyping examples | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), R027 row 148; R060 row 197; R133 row 89 | Snapshot 2026-12-18 / checked 2026-12-21 | Marketplace/forum descriptions and a grant brief. Availability, budget commitment and technical feasibility unverified. |
| E10 — Evolving recommendations, recurrence concerns and final hypotheses | [Supplied discussion](../../sources/2026-12-21-robotics-lifecycle-requests/pasted-background.txt), deployment correction, site-readiness reassessment and final four-category explanation | Discussion undated; received / read 2026-12-21 | Prior analysis and judgments. Vendor claims and prices are not independently checked; qualitative or numeric ratings are not customer evidence. |
| E11 — Historical statuses and passed first deadlines | [Workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), Requests `C6:C275`, `H6:H275`, timing `L`; R230 row 6, R173 row 7, R214 row 8 and R109 row 9; Overview `B33:C40` | Snapshot 2026-12-18 / checked against import date 2026-12-21 | Status recount and date comparison only; no refreshed status, amendment or local-cutoff check. |

## Implications

**Suggested organization:** Keep this demand map in [services/](README.md), with the workbook and discussion preserved in the [source folder](../../sources/2026-12-21-robotics-lifecycle-requests/README.md). Keep detailed [robotics data](../robotics-data/README.md) and [finance](../finance/README.md) research in their existing folders; cross-link shared requests rather than treating them as independent market evidence.

**Unvalidated business hypotheses carried forward from the discussion:**

| Hypothesis | Proposed repeat buyer / trigger | What remains to establish |
| --- | --- | --- |
| Aftermarket diagnostics and repair intelligence | OEM, distributor or authorized service team; repeat fleet incidents | Access to logs and resolutions, a support gap, reduced diagnosis/dispatch cost and separate payment |
| Perception evaluation and monitoring | Perception team; releases, new sites or changing conditions | Reliable ground truth, application-specific acceptance criteria and value beyond existing evaluation tools |
| Spare-parts intelligence | Purchasing or service team; shortages, repairs and substitutions | Exact compatibility, authorized sourcing, repeat purchasing and improvement over OEM/distributor channels |
| Commissioning and operational verification | Integrator delivery or fleet operations team; installation, updates and changes | Common tests within one robot family, access, repeat volume and willingness to buy verification separately |

These are analytical directions, not a ranked shortlist. The [services assumption register](../../assumptions/robotics-services.md) retains the existing offers and their untested status. The [data folder](../robotics-data/README.md) remains the home for collection, labeling and QA hypotheses. No idea scores, portfolio decisions or new experiment plans were added by this import.

## Open questions

- Which records describe a buyer purchasing outside work, and which seek investors, customers, hosts or consortium members?
- For a chosen buyer, how often does the same workflow recur, who bears its cost, and what is already bundled into the robot or support contract?
- What data, hardware, authorization and customer access would an independent provider actually receive?
- Where would a standardized service improve an existing decision or delivery outcome enough to earn repeat purchases?
- Before acting on any listing, what are its current status, eligibility, funding basis and supplier requirements?
