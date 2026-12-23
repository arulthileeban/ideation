# Perception and sensing: opportunities, MVP and ideal customers

- **Space:** physical-ai / perception-sensing
- **Date:** 2026-12-22
- **Type:** idea evaluation / imported competitor map
- **Status:** draft; proposed direction, no customer validation

## Summary

- Explore **independent verification of physical task outcomes tied to a costly operational decision**, initially in picking/parcel handling. This is an untested refinement of the existing regression-acceptance route. [E0, E6]
- Generic monitoring, failure investigation and release evaluation already overlap with existing products. Joining capabilities is not sufficient evidence of differentiation. [E2-E5]
- Preserve the supplied [60-organization map](../../sources/2026-12-22-perception-sensing/market-map.md) as a selective snapshot; its rankings, prices and market estimates remain attributed hypotheses. [E0]

## Question

Which supplied perception/sensing opportunities fit the current research, and what would make an external offer worth purchasing?

## Findings

**Demand context.** The earlier corpus classifies 24 requests as perception/sensing, including inspection, tracking and optics selection. These are application briefs, not 24 buyers for monitoring software. R229 anticipated two to five optics reviews monthly, so sensor selection is not inherently one-off. Listing status and actual purchases remain unverified. [E1]

**Competitive overlap.** Picsellia distinguishes unlabeled drift checks from reviewed accuracy and supports shadow models. Foxglove demonstrates camera-assisted grasp investigation. OORB documents recorded outcomes, provenance and release comparisons. Vimaan verifies packed contents against manifests. These sources establish advertised workflows, not comparative performance or a remaining market gap. [E2-E5]

**Supplied wedges - hypotheses, not an adopted ranking.** [E0]

| Wedge | Proposed consequential decision / existing overlap |
| --- | --- |
| Picking failure verification | Which recurring fault merits a fix? Data, observability and OEM tooling |
| Manufacturing inspection audit | Which escaped defects require rework? Separate plant-quality buyer |
| Perception regression testing | Should this release progress? Existing acceptance idea |
| Sensor health/calibration | Recalibrate, clean or replace? Hardware and maintenance tooling |
| Mobile-robot stop investigation | What caused lost time? Fleet diagnostics |
| Deployment acceptance | Does this site meet agreed criteria? Readiness/services |
| Container inspection/repair verification | Is the repair evidence/estimate acceptable? Separate depot workflow |
| Difficult-example collection | Which missing examples merit collection? Existing data hypothesis |

**MVP sequence - proposed.** Start with one customer's existing task records: align attempts, images, commands, versions, interventions and downstream checks. Sample reported successes as well as failures. Deliver episode-linked discrepancies, unresolved cases, measured review/rework time and candidate fixes. Next automate only repeatable, buyer-confirmed checks. Evaluate fixes with historical tests plus controlled physical trials before expanding monitoring across sites. [E0, E6]

Outcome evidence is imperfect: vacuum does not prove item identity, scans may miss extra items, and a second model can share the original model's errors. Record coverage and matching uncertainty. Separate task failure from its proposed perception, hardware, environment or control cause; version correlation does not establish causality. Offline replay cannot establish an unexecuted action's physical outcome. [E0, E2, E4, E6]

**Ideal customers - proposed.** Target RaaS providers, OEMs or integrators bearing recurring intervention/support costs, with an engineering release owner and operations budget owner. Qualify for repeated deployments, usable outcome evidence, costly unresolved decisions and a funded need beyond configured alternatives. Use the imported map and customer cases to find engineering and field-operations leads; named companies are discovery candidates, not purchase-intent evidence. [E0]

## Evidence

| ID / claim | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| E0 - supplied map, wedges, MVP and commercial hypotheses | [Originals and provenance](../../sources/2026-12-22-perception-sensing/README.md), [searchable map](../../sources/2026-12-22-perception-sensing/market-map.md) | PDF 2026-12-22; discussion undated / imported 2026-12-22 | Supplied desk research; six PDF pages, 60 organizations in 12 segments. Prices, loss examples and moat rankings unvalidated; market sizes not rechecked |
| E1 - 24 classified requests and repeated optics reviews | [Lifecycle report](../services/2026-12-21-robotics-lifecycle-service-requests.md#evidence), E7; [workbook](../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), R229 row 215 | Snapshot 2026-12-18 / corpus import checked 2026-12-21; report consulted 2026-12-22 | Historical briefs; R229 marked Verify; no new listing or procurement check |
| E2 - drift, reviewed accuracy and shadow comparison | [Picsellia Reliability Engine](https://www.picsellia.com/reliability-engine) | Undated / checked 2026-12-22 | Vendor product description; establishes overlap, not independently measured accuracy |
| E3 - camera-assisted grasp investigation | [Foxglove Automations demonstration](https://foxglove.dev/blog/automating-analysis-escalation-and-deep-dives-on-robotic-data-with-foxglove-automations) | 2026-11-17 / checked 2026-12-22 | Vendor demonstration on 100 recordings; reference mixes hand labels and scripted thresholds, not independent production ground truth |
| E4 - outcome measurement and release evaluation | [OORB success-rate documentation](https://docs.oorb.io/robot-success-rate/), [policy-update validation](https://docs.oorb.io/robot-policy-update-validation/) | Undated / checked 2026-12-22 | Vendor documentation; validated outcome records and customer-run physical trials required; comparison-only pass rates differ from task success |
| E5 - downstream order verification | [Vimaan order manifest verification](https://vimaan.ai/order-manifest-verification/) | Undated / checked 2026-12-22 | Vendor description of SKU/quantity checks and photographic evidence; marketing accuracy claims not adopted |
| E6 - existing acceptance hypothesis and competitive limits | [Manipulation regression acceptance](../../ideas/manipulation-regression-acceptance.md), [competitive landscape](../2026-12-15-competitive-landscape.md) | 2026-12-15 / consulted 2026-12-22 | Existing unvetted desk assessment; no new customer evidence or change to viability scores |

## Implications

Reconstruct one costly decision with the customer's current tools, then compare the proposed audit against the best applicable configured alternative. Continue toward a product only if it changes that decision with evidence, repeats economically and attracts payment. The supplied $3,000-$10,000 audit and $100-$300/station/month ranges are pricing experiments, not market rates. No interview, pilot or subscription has occurred. [E0, E6]

## Open questions

- Can attempts be matched to sufficiently independent outcomes, including silent errors?
- Who pays, what decision changes, and what do existing tools miss after configuration?
- Can recurring customer value exceed integration, review, storage and field-support costs?
