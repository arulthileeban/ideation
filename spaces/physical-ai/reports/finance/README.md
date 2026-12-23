# Physical AI finance, lending and insurance

This is the home for robotics finance, lending, leasing, underwriting, collateral valuation, monitoring and insurance research. General deployment, site-readiness and ROI research remains in the parent reports folder.

## Find research by topic

| Topic | Start here |
| --- | --- |
| Finance, lending and leasing | [financing models, lenders and capital flows](2026-12-18-robotics-financing-value-chain.md) |
| Underwriting and funding requirements | [Application, approval, funding and ongoing reporting](2026-12-18-financing-information-requirements.md) |
| Collateral valuation and monitoring | [Lender methods, specialist competitors and independent monitoring](2026-12-22-robotics-collateral-valuation-monitoring.md) |
| Insurance and guarantees | [Providers and roles](2026-12-18-robotics-financing-value-chain.md#4-challengers-operators-and-enabling-companies); [contractual insurance requirements](2026-12-18-financing-information-requirements.md#2-the-practical-information-package); [performance/availability product hypothesis](2026-12-18-robotics-financing-value-chain.md#9-where-opportunities-could-arise) |

## Insurance coverage in the existing research

- [Value-chain report](2026-12-18-robotics-financing-value-chain.md): Koop, Munich Re/HSB, insurance risk allocation and the proposed performance-backed availability product.
- [Information requirements](2026-12-18-financing-information-requirements.md): insurance evidence before funding and during servicing.
- Supporting evidence: [risk services and coverage boundaries](../../sources/2026-12-18-robotics-financing-notes/production-and-risk.md#residual-value-and-risk-services), [Risklytics and other challengers](../../sources/2026-12-18-robotics-financing-notes/challengers.md), and [OEM performance-risk notes](../../sources/2026-12-18-robotics-financing-notes/finance-operations-and-method.md).

The linked research covers insurance requirements and performance-risk hypotheses; no standalone insurance deep dive or customer validation has been completed. Provider details retain their source dates and limitations.

## Offer boundaries and proposed implementation

Consolidated on **2026-12-22**. Financing, leasing, insurance and net-recovery valuation are distinct offers. RaaS describes the customer's service model; its provider may use debt or leases. The modules below are unbuilt and untested proposals. Existing providers establish supply and competition, not demand or economics for a new entrant.

### Opportunities and product boundaries

1. **Financing:** Equipment loans for customers, working-capital/milestone loans for OEMs/integrators, and contract-backed debt for RaaS fleets. Opportunities include origination, draw administration and servicing. Stifel documents HaaS lending. [E1, E4]
2. **Leasing:** A lessor owns equipment and collects lease payments. Embed leasing into OEM/distributor sales, with asset tracking and recovery administration. DLL/Universal Robots already offers leasing. [E2]
3. **Insurance:** Liability, technology errors/omissions, cyber and equipment cover; separately, defined performance/availability guarantees. Opportunities include submission assembly, policy-requirement reconciliation and claims evidence. Koop and Munich Re/HSB demonstrate competition. [E3]
4. **Net recovery:** Independent robot collateral valuation and recovery planning for credit, lease-end or default decisions. Estimate realizable proceeds after recovery costs and software/support transfer requirements. [E5]

### Proposed technical modules

1. **Financing workbench:** Import financials, costs, contracts, serial numbers, acceptance, invoices and receipts into source-linked records. Apply lender-supplied eligibility/advance rules; calculate available borrowing and repayment schedules. Flag missing conditions and conflicting allocations. Export underwriting/draw packages; track approval, disbursement and repayments separately. [E4]
2. **Leasing portal:** Capture customer, robot configuration, installation costs, location and term. Versioned lessor rate cards generate indicative payments and eligibility flags. Export applications; track lessor decisions, signing, acceptance, funding and asset swaps. [E2, E4]
3. **Insurance workbench:** Import deployment requirements, asset/use details, incident history and full policy forms, declarations and endorsements. Extract requirements, compare limits/exclusions and flag possible mismatches for broker review. Generate submission/renewal packs, certificate requests and incident-evidence bundles. Broker/carrier decisions remain recorded separately. [E3; proposed design]
4. **Recovery workbench:** Import configuration, condition/service records, software/support rights and comparable sales/bids. Distinguish asking prices from completed sales; deduct removal, transport, repair, transfer and selling costs. Output a net-recovery range with valuation date/premise, evidence links, assumptions and missing-data flags for analyst review. [E5]

Shared infrastructure: relational database, document storage, reviewer corrections, access controls and audit log. CSV/API updates support arrears, location and condition alerts. [E4–E5]

### Proposed ICPs and discovery

| Buyer | Qualities | Where to find them |
| --- | --- | --- |
| **Financing: OEM/integrator/RaaS CFO** | Repeated builds/deployments; cash gap; documented contracts/costs; draw/reporting workload. | A3 listings; financing announcements. [E6] |
| **Leasing: OEM/distributor sales/finance lead** | Proven equipment; recurring quotes; upfront-cost objections; commercial customers. | A3; OEM dealer networks. [E6] |
| **Insurance: OEM risk lead or specialist broker operations** | Repeated site requirements; deployment/renewal deadlines; access to policies and incidents. | A3; specialist broker websites and robotics cases. [E3, E6] |
| **Net recovery: lessor/credit-fund asset manager** | Retains default/residual exposure; live valuation decision; access to condition and rights records. | ELFA; appraisers, refurbishment and remarketing networks. [E5–E6] |

### Source register

Reference checks recorded **2026-12-22**; source dates and limitations are retained. [Map B](../../assumptions/robotics-services.md#b-funding-evidence-and-residual-valuation) remains unchanged; insurance and direct financing are distinct from its funding-evidence and residual-valuation hypotheses.

| ID / claim | Source / date / limitation |
| --- | --- |
| E1: debt financing | [Stifel](https://bankwithstifel.com/insights/deep-tech-debt-hardware-as-a-service/), 2024-09-12; anonymized example |
| E2: leasing | [UR FAQ](https://www.universal-robots.com/insights/faq/); eligibility varies |
| E3: insurance/guarantees | [Koop](https://www.koop.ai/insurance), [Munich Re/HSB](https://www.munichre.com/en/solutions/for-industry-clients/original-equipment-manufacturers.hsb.html); policy-specific, no universal robot-credit guarantee |
| E4: models/design inputs | [Value chain](2026-12-18-robotics-financing-value-chain.md), [information requirements](2026-12-18-financing-information-requirements.md), 2026-12-18; desk research/proposals |
| E5: recovery | [Collateral research](2026-12-22-robotics-collateral-valuation-monitoring.md), 2026-12-22; valuation inputs, no verified accuracy |
| E6: discovery | [A3](https://www.automate.org/companies), [ELFA](https://www.elfaonline.org/directories/member-directory); fit unverified |

## Reports

- [2026-12-22 — Robotics collateral valuation and monitoring](2026-12-22-robotics-collateral-valuation-monitoring.md): covers lender methods, valuation premises, specialist competitors and inspection/OEM alternatives; separates recurring AMR/forklift monitoring from one-off arm valuation. [Supplied text and verification limits](../../sources/2026-12-22-robotics-finance-collateral/README.md).
- [2026-12-21 — Robotics assumption-map review and test plan](../2026-12-21-robotics-assumption-map-review.md): connects this research to funding-evidence and valuation tests. [Map B in the living register](../../assumptions/robotics-services.md#b-funding-evidence-and-residual-valuation) keeps these offers separate from direct financing; all hypotheses remain untested.
- [2026-12-18 — Financing information requirements](2026-12-18-financing-information-requirements.md): what borrowers, OEMs, integrators and customers provide at application, underwriting, funding and monitoring.
- [2026-12-18 — Robotics financing value chain](2026-12-18-robotics-financing-value-chain.md): funding from producer to customer, key players, challengers and opportunity hypotheses.

## Supporting material

Supporting sources are retained in [robotics financing research notes](../../sources/2026-12-18-robotics-financing-notes/) and the [supplied collateral research](../../sources/2026-12-22-robotics-finance-collateral/README.md), following the repository's separate `reports/` and `sources/` layout. The mixed-topic [robotics services assumption register](../../assumptions/robotics-services.md#b-funding-evidence-and-residual-valuation) and [review](../2026-12-21-robotics-assumption-map-review.md) remain shared documents, linked here for their finance sections.
