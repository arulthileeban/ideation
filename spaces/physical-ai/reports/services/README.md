# Robotics services and lifecycle demand

Research on services across the robotics lifecycle, using public requests and a supplied hiring-based problem map to distinguish **specific customer projects, repeatable services and possible software products**.

**Status:** exploring within Physical AI. **Research stage:** imported desk research; buyer demand for the proposed startup offers remains unvalidated.

The [manufacturing and operations gap audit and plan](2026-12-22-manufacturing-operations-gaps-and-plan.md) adds a supplied 24-problem hiring-based breakdown, missing workflow coverage, selected checks of existing alternatives and a proposed research/validation sequence. Its referenced job-description workbook has not been inspected and is separate from the requests spreadsheet below.

## Start here

| Document | Purpose |
| --- | --- |
| [2026-12-22 — Manufacturing and operations: gaps and plan](2026-12-22-manufacturing-operations-gaps-and-plan.md) | Priority information gaps, coverage checklist for all 24 problems, existing alternatives, proposed research sequence and conditional manual-pilot gates |
| [Manufacturing/operations source and provenance](../../sources/2026-12-22-manufacturing-operations/README.md) | Preserved supplied breakdown, role-count checks, unavailable job-workbook dependency and verification limits |
| [Original spreadsheet](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx) | Full December 18, 2026 snapshot: 270 request records, a 13-entry source-authored Shortlist and a Sources tab with 109 reusable sources covering 230 records |
| [2026-12-21 — Robotics lifecycle service requests](2026-12-21-robotics-lifecycle-service-requests.md) | Lifecycle breakdown, representative requests, recurring-service hypotheses and limits of the evidence |
| [Original discussion and provenance](../../sources/2026-12-21-robotics-lifecycle-requests/README.md) | Preserved files, integrity checks and the discussion's revisions to its initial recommendations |
| [Current robotics services assumption map](../../assumptions/robotics-services.md) | Separate readiness, deployment, maintenance, funding and parts offers; all imported hypotheses remain untested |

The workbook's **Sources** tab includes source links, geographic coverage, suggested search terms and example request IDs. Source coverage overlaps. The **Requests** tab retains the technical requirements, commercial terms, timing, eligibility and next steps for each ID. Counts and locators were checked on December 21, 2026; see the [report's Evidence table](2026-12-21-robotics-lifecycle-service-requests.md#evidence).

## Working interpretation

These are research interpretations, not validated opportunities or portfolio decisions:

- Use-case automation projects demonstrate a need for a particular outcome. Reusable deployment software requires separate evidence.
- Annual maintenance and repeated fleet support offer clearer recurring-service signals than a single customer's site assessment. Repeat work alone does not establish a subscription purchase.
- The supplied discussion ends with three hypotheses: aftermarket diagnostics and repair intelligence, perception evaluation, and spare-parts intelligence. Access, incremental value and willingness to pay remain open.
- Standalone readiness should be evaluated as one offer within deployment and operations. Channel conflict, bundled assessments and the payer's actual deployment frequency matter.

## Maintenance diagnostics and repair verification

Consolidated on **2026-12-22**. Proposed initial scope: repair triage for authorized teams supporting one cleaning-robot family. The lifecycle corpus contains 21 maintenance/operations records, mixing recruitment, procurement, research and awards; independent software demand is unvalidated. Existing monitoring and AI support are alternatives to outperform. [E1-E2]

### Proposed service opportunities

1. **Diagnostics and dispatch:** recommend approved checks, remote resolution or escalation using logs and verified repairs.
2. **Repair verification:** establish whether repairs, firmware updates or site changes restored performance; detect recurrence.
3. **Parts intelligence:** identify exact approved parts before dispatch; expand into stock planning.

Reachable market size remains unknown.

### Proposed technical modules

1. **Incident pipeline:** Parse OEM CSV/JSON exports or ROS bags where available; join tickets, faults, firmware/configuration and telemetry by serial/time. Normalize units and clock offsets; flag missing signals. Segment docking into approach/contact/charging and export a replay timeline. Validate against manually reconstructed incidents. [E7]
2. **Diagnostic assistant:** Index versioned manuals, bulletins and confirmed fixes with model/firmware/part-revision filters. Combine text/vector retrieval with fault-tree rules to rank causes and propose the next discriminating check; abstain without evidence. Cite source passages. Benchmark chronologically held-out incidents, excluding their resolutions from retrieval.
3. **Repair verifier:** Capture before/after telemetry during technician-run OEM tests. Check docking and sustained charging against OEM battery-state/temperature limits. Return pass/fail/unknown, supporting traces and installed-part revision. Compare with independently adjudicated repairs; measure false clearances and recurrence over a fixed window. [E7]

### Proposed ICPs and discovery

| ICP / buyer | Qualifying qualities | Where to find them |
| --- | --- | --- |
| **Primary: authorized cleaning-robot distributors/service operators.** Service director or owner. | Multiple customer sites; repeated faults within one family; bear travel/callback costs; authorized logs and tickets; measurable gap beyond OEM support. | OEM dealer referrals [E3]; ISSA Show exhibitors, Robotics category [E4]; LinkedIn: “robotics service manager.” |
| **Secondary: growing robot OEMs/RaaS providers.** Head of support/after-sales. | Fleet growth outpaces support capacity; own warranty/uptime costs; repeated escalations; logs and confirmed fixes; budget for external tools. | A3 company directory [E5], ISSA exhibitors [E4]; support-engineering vacancies and deployment announcements. |
| **Conditional: multi-site cleaning/FM operators.** Robotics lead or operations director. | Centralized fleet; consistent models; interruptions cause manual-cleaning/overtime costs; authority over data and maintenance purchasing. | BSCAI contractor directory [E6], OEM customer case studies; LinkedIn: “robotics” + “facility management.” |

Qualify cost ownership, authorized access and recurring incidents; fleet size alone is insufficient.

### Source register

Reference checks recorded **2026-12-22**. OEM compatibility, authorization, incremental savings, repeat demand and willingness to pay remain unresolved. No implementation or pilot has been run.

| ID / claim | Source / date / limitation |
| --- | --- |
| E1: counts and recurring activity | [Lifecycle report](2026-12-21-robotics-lifecycle-service-requests.md#evidence), 2026-12-21; workbook snapshot 2026-12-18, historical statuses |
| E2: existing monitoring/AI support | [ToolSense](https://toolsense.io/), undated vendor offering |
| E3: dealer service/referrals | [LionsBot support](https://www.lionsbot.com/support); undated vendor example, includes existing diagnostic support |
| E4: cleaning/robotics discovery | [ISSA exhibitor directory](https://visitor.issashow.com/event/issa-show-north-america-2026/exhibitors/RXZlbnRWaWV3XzEyNzg1NTc%3D), 2026; listing does not establish fit |
| E5: robotics discovery | [A3 companies](https://www.automate.org/companies); broad directory, screen for cleaning robots |
| E6: contractor discovery | [BSCAI organization search](https://apps.bscai.org/orgSearch/index.cfm); directory membership does not establish robot adoption |
| E7: technical examples | [ROS bag recording/replay](https://github.com/ros2/rosbag2), [BatteryState schema](https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/BatteryState.msg); format examples, OEM compatibility unverified |

## Related research

- [Site readiness and ROI](../2026-12-18-site-readiness-and-roi.md)
- [Robotics services assumption-map review](../2026-12-21-robotics-assumption-map-review.md)
- [Robotics data](../robotics-data/README.md): collection, labeling and quality assurance
- [Perception and sensing](../perception-sensing/README.md): expands the perception request category into outcome-verification hypotheses and a supplied competitor map; monitoring demand remains unvalidated
- [Finance](../finance/README.md): financing, funding evidence and valuation
- [Physical AI overview](../../README.md)

The original workbook is retained unchanged under `sources/` and linked above. Its statuses and advertised terms are historical source claims; availability and underlying listings were not revalidated for this import. Existing reports remain in their original locations.
