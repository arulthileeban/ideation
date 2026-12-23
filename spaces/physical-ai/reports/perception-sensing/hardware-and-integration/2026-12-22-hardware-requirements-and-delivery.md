# Perception hardware requirements and delivery models

- **Space:** physical-ai / perception-sensing / hardware-and-integration
- **Date:** 2026-12-22
- **Type:** technical deep dive / offer scoping
- **Status:** draft; analytical framework, no hardware trial or cost validation

## Summary

- Include hardware feasibility and physical outcome observability in the first customer assessment. The request corpus contains optics selection, installed sensing systems and recalibration work, alongside software/data projects. [E1-E3]
- Separate three offers: analyze existing recordings, integrate available sensing hardware, and develop new sensing hardware. These are working business distinctions, not validated products.
- Equipment, setup engineering and recurring review/support need separate cost and revenue assumptions. No bill of materials, installation quote, field trial or validated unit economics has been supplied for the proposed offer.

## Question

Can the customer's existing equipment observe the required defect or outcome, and what must be added, maintained and paid for if it cannot?

## Findings

### Delivery models - working distinctions

| Offer | Hardware dependency to establish | Commercial questions |
| --- | --- | --- |
| **Analyze existing recordings** | Sufficient viewpoints, resolution, synchronization, accessible original data and outcome evidence already exist | What cannot be observed? Who pays for missing evidence, data extraction and human review? |
| **Integrate available sensing hardware** | Select and qualify sensors, optics, illumination, mounts, compute and interfaces for one application | Who installs, calibrates, commissions and maintains the equipment? Can setup work repeat economically? |
| **Develop new sensing hardware** | A required capability cannot be met economically with an available configuration | Who funds prototyping, validation, manufacturing, spares and reliability work? Is this a separate hardware venture? |

These models can coexist within one provider, but their costs and evidence requirements should be assessed separately. Repeated sensing activity alone does not demonstrate a monitoring subscription.

### Qualification questions before a pilot - proposed

| Area | What to establish |
| --- | --- |
| **Observable requirement** | Defect size or physical outcome, tolerance, cycle time, operating conditions and acceptance owner |
| **Imaging and sensing** | Whether candidate cameras/sensors, lenses, lighting and viewpoints can capture the required evidence under representative conditions |
| **Physical installation** | Mounting, access, vibration, enclosure, cleaning and any production interruption; responsibilities for site work |
| **Compute and interfaces** | Where processing runs; power, connectivity, data access, synchronization and retention requirements |
| **Outcome verification** | Whether independent observations or reference measurements are available; whether a second viewpoint, scanner, scale, fixture or physical trial is necessary |
| **Lifecycle ownership** | Calibration, replacement, fault response, maintenance and repeat acceptance after changes |

Treat these as questions to resolve with the buyer, not a universal equipment list. A model prediction or controller success flag is not automatically adequate evidence of the intended physical result. [E4]

### Cost and MVP implications - proposed

Separate **equipment and replacement costs**, **installation/qualification labor**, and **recurring review, storage and support**. Include site travel, rework and downtime where applicable. Assign each responsibility to the customer, integrator or proposed provider before pricing the offer.

Start with a qualification review of one existing inspection setup. Record what its sensors can observe, the missing evidence, required changes, a priced delivery scope and an acceptance test. Proceed to a physical pilot only when equipment access and responsibilities are established. Offer continuing monitoring after demonstrating repeat value and delivery economics.

Integrators with hardware expertise and installation access are a proposed initial channel/customer. Their existing services and supplier support are also the baseline to outperform. This does not change any idea's viability score or portfolio status.

## Evidence

| ID / claim | Source / date | Evidence type / limitations |
| --- | --- | --- |
| E1 - optics qualification | [Request comparison](../2026-12-22-perception-request-comparison.md), R229; [workbook](../../../sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), `Requests!G215:M215`; snapshot 2026-12-18, reviewed 2026-12-22 | Cameras, lenses, lighting, mounts and defect visibility; historical contract listing now unavailable, not a complete installed-cost estimate |
| E2 - installed inspection systems | [Request comparison](../2026-12-22-perception-request-comparison.md), R213/R217/R220/R185; snapshot 2026-12-18, reviewed 2026-12-22 | Transit/container inspection and installation/validation scopes; application-specific obligations, not evidence for one standard hardware package |
| E3 - recalibration after changes | [Request comparison](../2026-12-22-perception-request-comparison.md), R038; snapshot 2026-12-18, reviewed 2026-12-22 | Grant brief for onboard 3D sensing and recalibration after tool changes; funded development rather than proven recurring procurement |
| E4 - outcome evidence and physical trials | [Original perception synthesis](../2026-12-22-perception-sensing-opportunity-summary.md), E2/E4/E6; [regression-acceptance record](../../../ideas/manipulation-regression-acceptance.md); consulted 2026-12-22 | Existing desk research; imperfect outcome evidence and replay limits, no new equipment or production experiment |

## Open questions

- Which necessary equipment and installation capabilities does the first customer already have?
- Can the proposed review change an acceptance or remediation decision beyond existing integrator support?
- How much customer-specific engineering, physical access and ongoing service would each deployment require?
