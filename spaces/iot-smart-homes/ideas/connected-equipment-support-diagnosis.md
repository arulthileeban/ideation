# Connected-equipment support diagnosis — scorecard

- **Updated:** 2026-12-15
- **Research stage:** unvetted
- **Portfolio status:** exploring
- **Domain assessment:** [2026-12-15 — IoT + smart homes](../reports/2026-12-15-domain-evaluation.md)
- **Competitive refresh:** [Primitives](../reports/2026-12-15-primitives-and-architecture.md), [competitors](../reports/2026-12-15-competitive-landscape.md) and [five-pass synthesis](../reports/2026-12-15-five-pass-synthesis.md)

## Buyer, problem and product

**Hypothesis:** For a **frontline support engineer at a small connected-equipment OEM**, a **ticket requiring device history, firmware details, known faults and a service manual** creates **repeated troubleshooting and engineer escalations**. Their frequency and cost are unknown. The proposed buyer is the **head of support**, with engineering approving diagnostic access. Choose one equipment family after establishing customer access; pumps and refrigeration loggers are examples, not selected segments.

Current alternatives to investigate are the OEM's support process, device console, service documentation and engineering escalation. We propose an evidence-backed diagnostic packet with approved next steps, joining permissioned device data to the existing ticket. Reach buyers through an embedded consultancy or equipment distributor. Test an annual software contract plus separately priced integration; the report's $15k–$30k annual range is a planning assumption, not observed willingness to pay.

**Competitive update:** The [deeper comparison](../reports/2026-12-15-competitive-landscape.md) includes nRF Cloud and EMQX for device operations, and ServiceMax/Salesforce for service workflows. Combining device context, manuals and a generated answer does not establish a separate product advantage. “Small OEM” is a segment hypothesis; onboarding burden, contract price and channel access must be compared before claiming that segment is underserved. The original product description remains a hypothesis to disprove or narrow.

## Assessment

`U` means unknown. All available evidence is desk research; no interview, replay or sale has been completed. Each row links the dated assessment and its evidence register.

| Criterion | Assessment | Evidence / date | Confidence |
| --- | --- | --- | --- |
| Pain and frequency | U — no customer account quantifying repeated diagnosis | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; proposed support workflow | Low; no direct pain evidence |
| Buyer and budget | U — head of support is a proposed buyer | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; no procurement or budget evidence | Low |
| Product advantage | U — direct device/service workflow overlap; no advantage demonstrated | [Competitive landscape](../reports/2026-12-15-competitive-landscape.md), 2026-12-15; compare platform AI, service tools and the OEM's current process | Medium on documented overlap; low on the existence of a remaining gap |
| Acquisition and distribution | U — consultancy/distributor channel is untested | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; proposed route only | Low |
| Economics | U — price, savings and integration labor are unknown | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; hypothetical revenue/cost scenarios | Low |
| Feasibility and delivery | U — essential telemetry, permissions and identifiers may be missing | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; E5/E6 show available infrastructure, not team delivery | Low |
| Repeat demand and expansion | U — no repeated use, renewal or adjacent segment validated | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; conditional expansion only | Low |
| Founder advantage | U — relevant access, experience and resources unprovided | [Domain report](../reports/2026-12-15-domain-evaluation.md), 2026-12-15; founder constraints unknown | Unknown |

## Critical risk

The buyer may already resolve tickets economically with existing tools, or the evidence needed for diagnosis may not be available without firmware changes. Establish an expensive repeated workflow, usable data and a demonstrable improvement over the best applicable current alternative before building. A possible equipment-specific evidence/entitlement handoff remains unverified; changing the product's label does not establish differentiation.

## Next test

**Not run.** Use the [domain report's discovery and conditional replay](../reports/2026-12-15-domain-evaluation.md#next-step). Interview eight support leaders in one equipment category; seek three repeated costly workflows with evidence, two scoped replays and one budget owner accepting a specific paid-pilot proposal. Contradiction and inconclusive criteria are defined in the report.

**Additional gate from the competitive review:** Reconstruct the last five incidents using the buyer's actual configured tools, including available device/service AI. Record essential missing evidence, authority to access it, implementation effort and the cost of configuring an incumbent. Obtain a buyer-confirmed incremental requirement before a custom replay. If current tools meet the requirement economically, the standalone product hypothesis is contradicted; a configuration service or another segment would require its own assessment. Public feature descriptions alone cannot decide this comparison.

The proposed replay uses 40 consecutive eligible tickets, paired and randomly assigned to current or assisted handling (20 per arm), with blinded correctness review. At least 30% lower median handling time, at least 18 of 20 materially correct assisted packets, no unapproved action and a paid continuation support another test. A critical incorrect recommendation stops the test. Record actual results in a new dated report before changing this assessment.
