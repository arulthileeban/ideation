# Manipulation regression acceptance — scorecard

- **Updated:** 2026-12-22
- **Research stage:** unvetted
- **Portfolio status:** exploring
- **Domain assessment:** [2026-12-15 — Physical AI](../reports/2026-12-15-domain-evaluation.md)
- **Competitive refresh:** [Primitives](../reports/2026-12-15-primitives-and-architecture.md) and [competitors](../reports/2026-12-15-competitive-landscape.md)

## Buyer, problem and product

**Hypothesis:** For a **field/ML engineer at an OEM or integrator with deployed picking or kitting cells**, a **policy update that breaks a previously working item or configuration** creates **investigation time and release delays**. Their frequency and cost are unknown. The proposed buyer is the **head of autonomy or engineering**; the actual budget owner is unverified.

Current alternatives to investigate are scripts, manual physical trials and existing replay/training tools. We propose turning one task family's incident records into versioned acceptance cases and reviewed release comparisons, integrating with the team's existing data stack. Reach initial buyers through manipulation integrators and OEM engineering teams. Pricing is a hypothesis: a paid $3k–$5k four-week pilot, followed by an annual team fee if repeated value is demonstrated. These are offers to test, not observed willingness to pay.

**Competitive update:** The [deeper comparison](../reports/2026-12-15-competitive-landscape.md) identifies direct overlap from Foxglove's documented grasp-regression workflow, SignalFlag's evaluation orchestration and Roboto's failure-analysis workflows. The generic incident-to-regression product is insufficiently differentiated on current evidence. A task-specific physical acceptance requirement could change the assessment, but its existence, procurement path and advantage over existing tools are unknown. Keep this record for traceability, not as a selected product.

## Assessment

**Related research, 2026-12-22:** The [perception and sensing synthesis](../reports/perception-sensing/2026-12-22-perception-sensing-opportunity-summary.md) adds a supplied market map and selected primary-source checks of model monitoring, grasp investigation, outcome measurement and release evaluation. It refines the discovery question toward independently observed outcomes tied to a costly decision; it supplies no customer validation and does not change this record's scores, stage or competitive gate.

`U` means unknown. All available evidence is desk research; no interview, data trial or sale has been completed. Each row links the dated assessment and its evidence register.

| Criterion | Assessment | Evidence / date | Confidence |
| --- | --- | --- | --- |
| Pain and frequency | U — no customer account of regression cost or frequency | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; E05/E09/E10 establish operating/iteration workflows, not this pain | Low; indirect relevance |
| Buyer and budget | U — proposed role, no purchase path verified | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; buyer hypothesis | Low; no buyer evidence |
| Product advantage | U — direct regression/evaluation overlap; no advantage demonstrated | [Competitive landscape](../reports/2026-12-15-competitive-landscape.md), 2026-12-15; Foxglove, SignalFlag, Roboto and internal tooling | Medium on documented overlap; low on an unsatisfied incremental requirement |
| Acquisition and distribution | U — integrator/OEM channel is a proposed route | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; no recruitment evidence | Low |
| Economics | U — price, integration labor and renewal are untested | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; illustrative scenarios only | Low |
| Feasibility and delivery | U — data access, labels and physical acceptance constraints unresolved | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; E09/E10/E14 and engineering limitations | Low; tooling existence does not prove team delivery |
| Repeat demand and expansion | U — no repeated use or paid customer | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; task/stack expansion is a hypothesis | Low |
| Founder advantage | U — relevant access, experience and resources unprovided | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; founder constraints unknown | Unknown |

## Critical risk

Teams may not have an unsatisfied, separately funded acceptance workflow. Existing products and internal scripts may be sufficient. Before building, establish recurring cost, usable incident/outcome data, a release owner whose decision would change and an unmet requirement beyond the configured alternatives. Offline replay cannot prove the physical result of an action that was not executed.

## Next test

**Not run.** Use the [domain report's proposed experiment](../reports/2026-12-15-domain-evaluation.md#next-step): interview eight qualified leaders across at least three independent organizations; seek three quantified recurring problems and two usable datasets with release-owner access before a manual trial. The report defines held-out review measurements, contradiction thresholds and a paid-pilot offer. Record actual observations in a new dated report before updating this assessment.

**Additional gate from the competitive review:** First reconstruct the team's release process with its current replay/evaluation tools and price an incumbent configuration for the same requirement. Separate data curation, test orchestration, task/outcome definition and site-controlled physical acceptance. Continue toward a new product only if the buyer identifies a consequential missing requirement, can supply the necessary evidence and would pay more than the incremental delivery cost. Otherwise, the generic standalone product hypothesis is contradicted. Any later comparative trial must include the best applicable configured incumbent, not only an unaided manual baseline.
