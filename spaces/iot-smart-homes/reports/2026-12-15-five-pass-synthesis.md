# IoT + smart homes — five-pass research synthesis

- **Space:** iot-smart-homes
- **Date:** 2026-12-15
- **Type:** idea evaluation
- **Status:** draft; desk research, no customer validation
- **Review status:** all five passes completed; independent desk-review audit and local document checks passed
- **Objective / constraints:** Evaluate primitives and competition before choosing further discovery. Founder ambition, capital, experience and customer access remain unknown.

## Summary

- **The earlier evaluation covered selected layers and competitors, not a systematic primitive or competitive assessment.** The new [architecture](2026-12-15-primitives-and-architecture.md) and [competitive landscape](2026-12-15-competitive-landscape.md) expand the analysis and document what remains unverified.
- The strongest change is to the OEM support hypothesis: device platforms and service systems already cover important parts of the proposed workflow. A generic diagnostic assistant has no demonstrated advantage. [S01–S04]
- Commissioning, property response and energy participation also need comparison with the incumbent that owns the workflow, rather than only a comparison of device features. This is an analytical conclusion from the companion maps, not evidence of unmet demand. [S05]
- **Next research should establish one incremental requirement and an accessible buyer before another product prototype.** A successful outcome may be an incumbent configuration, integration service, narrower product or no viable opportunity.
- Five passes improve coverage and expose contradictions; they do not establish exhaustive global coverage, comparative product performance, willingness to pay or founder fit.

## Question

How does a deeper examination of the primitives and competing products change the original opportunities, and what did each successive review add?

## Findings

### 1. Iteration record

The five passes below were completed as successive reviews of the same opportunity assessment, with changes carried forward. Preparatory search suggestions were not counted as completed reviews. The independent reviewer read the revised reports, synthesis, README and scorecard before the final verdict.

| Pass | Input and test | Findings carried into the next version | State |
| --- | --- | --- | --- |
| 1 — Primitive decomposition | Expand the domain report into device-to-outcome dependencies | Create I01–I18 covering physical measurement through service/energy/care; include ownership transfer and retirement | Complete; architecture report |
| 2 — Competitor mapping | Map products to primitives, buyers and distribution channels | Create C01–C35 across consumer/local, embedded/cloud, building/industrial and service/vertical alternatives; inspect access and commercial models | Complete; competitive report |
| 3 — Adversarial review | Root and independent reviewer read the full drafts and challenge omissions and openings | Add explicit readiness, Haystack/Brick semantics, SDK/gateway/read-only tradeoffs, adapter maintenance and verified-vs-recorded closeout; replace weak closeout provenance and add named-use evidence with limits | Complete; revisions incorporated in both reports |
| 4 — Revised opportunity analysis | Reconsider all four earlier hypotheses against applicable substitutes | Make support discovery conditional on an incremental requirement; update the living scorecard, economic gate and configured-incumbent trial baseline | Complete; this synthesis and scorecard |
| 5 — Evidence and coverage audit | Independent review of revised artifacts and primary-source spot checks; root checks source IDs/ranges, links, counts and preservation | No blocking issues remained. Public-price/license/lifecycle spot checks passed; state, closeout and readiness qualifications agree across artifacts. All 145 local links/anchors across both spaces' 19 checked files resolve; historical reports/prompts and decisions remain unchanged | Complete; residual limits below remain open |

### 2. What the technical map changes

Our interpretation is that the useful unit of analysis is **a buyer workflow across several primitives**. A network path, a typed attribute, a fresh measurement, an authorized command and a completed repair are different things. The [architecture report](2026-12-15-primitives-and-architecture.md) specifies the required evidence, owners and failure tests for those transitions. [S06]

Before selecting an architecture, locate four forms of control: who can instrument the device; who can read its operational history; who can authorize an action; and who owns the service record. If those parties differ, a product needs an integration and permission path across them. This is an engineering and purchasing hypothesis to test for the selected customer, not a claim that every fleet has the same problem.

Choose an entry point deliberately. A read-only integration may test support value without a new hardware rollout, but cannot create missing telemetry. A new firmware SDK or gateway may improve evidence coverage while adding qualification, installation and ongoing support work. Owning more primitives can increase delivery burden without creating more customer value.

### 3. Reassess the four proposed opportunities

The rows below are judgments. Detailed vendor capabilities, access limits and source dates are in the companion [competitive report](2026-12-15-competitive-landscape.md). [S05]

| Earlier hypothesis | Strongest comparison required | Smallest potential distinction to test | Evidence that would contradict a new standalone product |
| --- | --- | --- | --- |
| Connected-equipment support diagnosis | Device operations plus the customer's service/knowledge system; nRF Cloud, EMQX, ServiceMax and Salesforce are relevant at different boundaries [S01–S04] | One equipment family's essential evidence, entitlement or resolution requirement that the configured current process cannot meet economically | Current tools resolve representative cases adequately; needed telemetry is absent; or integration costs exceed retained savings |
| Multifamily leak-response operations | Existing property platform, installed water equipment, on-call process and service contractor [S05] | A documented response/repair handoff across the buyer's actual sites and approved equipment | Existing dispatch closes the loop; buyer cannot retain the benefit; or the business requires an insurance discount not established by evidence |
| Commissioning and handover assurance | Dealer/controller tooling, protocol tools and the installer's own acceptance process; OvrC is a direct workflow comparison [S07] | One repeated package with an expensive, reproducible acceptance or ownership-transfer failure | Existing tooling/configuration fixes it; callbacks are too rare; or each installation requires custom engineering |
| DER participation assurance | Installer, aggregator and utility program systems and existing program support [S05] | A program-specific enrollment/exception requirement with authorized access and measurable lost participation | No access to the relevant records, no incremental performance/value, or the incumbent already resolves exceptions economically |

The deeper map does not justify choosing a different candidate by counting competitor names. Competition can indicate an existing budget while also reducing differentiation. A missing feature on a public page is an **unknown**, not proof of an opening. A low public entry price is not the total deployment price, and enterprise positioning is not proof that small customers are underserved.

### 4. An economic gate before product work

The following is an analytical model, not a pricing benchmark or market estimate:

**Annual retained customer benefit = diagnostic labor saved + nonoverlapping avoided dispatch/return costs + attributable retained revenue − additional review, platform and operating costs.**

Estimate each term from actual incidents; avoid counting the same saved engineer hour or avoided visit twice. Separate one-time integration, firmware qualification and training from recurring support, connectivity, storage, inference, adapter maintenance and channel fees. A fixed software subscription does not remove those costs.

Illustrative example: an assumed 1,000 eligible tickets/year saving 15 minutes at an assumed $60/hour yields $15,000/year in gross labor value. A $24,000 annual offer would not be supported by that benefit alone, even if inference were free. These are invented inputs to show the test, not evidence about any OEM. Validate incident frequency, applicability, actual loaded cost and whether the buyer retains the saving.

### 5. Revised next investigation

Keep the [support diagnosis scorecard](../ideas/connected-equipment-support-diagnosis.md) unvetted. Before the baseline report's proposed replay:

1. Select one equipment category through actual access. Reconstruct five recent incidents for each participating buyer; include unresolved and cheaply resolved cases.
2. Identify the configured current process and the best applicable incumbent enhancement. Confirm feature access, data rights, implementation effort and real contract terms with the buyer/vendor where needed.
3. Ask the budget owner to identify a consequential unmet requirement and the expense it causes. Record when configuring the incumbent would be sufficient.
4. Proceed to a comparative trial only when the data and incremental requirement exist. Include the applicable incumbent configuration, integration hours and error costs in the comparison, rather than measuring only AI versus an unaided person.

All steps are proposed and **not run**. If no incremental requirement emerges, the generic product hypothesis is contradicted; that is useful evidence, not a reason to relabel the same feature as a new market.

### 6. Coverage and remaining limits

| Dimension | What is covered | What remains unresolved |
| --- | --- | --- |
| Technical primitives | 18 stable primitive rows; interfaces/owners/failures; readiness, protocols, semantics, lifecycle and entry architecture [S06] | No target hardware, deployment benchmark, interoperability certification or field test |
| Competition | 35 representative offerings; direct, adjacent, enabling and internal/manual alternatives; current access/commercial evidence and all four original workflows [S05] | Not a census; regional building/industrial vendors, specialist connectivity/support suppliers and actual buyer procurement shortlists need expansion |
| Evidence quality | Dated registers, named-use examples and explicit distinction between offered functionality and attributed customer use [S05–S06] | No independent controlled product comparison; vendor outcome claims do not establish our expected savings |
| Commercial feasibility | Distribution/control points, total delivery-cost model, retained-benefit gate and buyer-specific comparison plan | No quotations, contract review, observed purchase, retention or unit economics |
| Outcome verticals | Property/water, DER/energy and ambient-care context alongside general connected-equipment operations [S05–S06] | No complete regional utility economics, multifamily loss study or care procurement/clinical evaluation |

These limits are reasons for targeted follow-up, not reasons to assume uncovered areas are empty markets. Another broad provider list would be less decisive than a buyer showing the actual missing requirement.

## Evidence

All sources checked **2026-12-15**. Companion reports contain the broader dated registers. Source descriptions establish competitive scope; opportunity judgments and economic examples above are ours.

| ID / claim supported | Source | Source / checked date | Evidence type / limitation |
| --- | --- | --- | --- |
| S01 — Device observability and agent access are incumbent capabilities | [nRF Cloud announcement](https://nrfcloud.nordicsemi.com/blog/memfault-is-now-nrf-cloud/) | 2026-12-09 / checked 2026-12-15 | Vendor announcement; no comparative ticket-resolution test |
| S02 — Existing IoT operations agent offer | [EMQX pricing](https://www.emqx.com/en/pricing) | Living page / checked 2026-12-15 | Public package/pricing evidence; not total implementation cost or effectiveness |
| S03 — Manuals, service/asset context and AI actions already offered | [ServiceMax AI](https://www.ptc.com/en/products/servicemax/ai-service), [launch](https://www.ptc.com/en/news/2025/ptc-launches-servicemax-ai) | Launch 2025-02-12; living product page / checked 2026-12-15 | Direct workflow overlap; edition/feature access and customer outcomes need confirmation |
| S04 — Service/field AI and connected-asset commercial offers | [Salesforce add-ons](https://www.salesforce.com/service/pricing/add-ons/) | Living page / checked 2026-12-15 | Vendor offers with prerequisites; no inference of affordability gap or buyer savings |
| S05 — Wider product/buyer comparisons and evidence limits | [Competitive landscape](2026-12-15-competitive-landscape.md) | 2026-12-15 | Companion desk-research synthesis; underlying primary sources are in its Evidence table |
| S06 — Primitive interfaces, failure tests and lifecycle map | [Primitives and architecture](2026-12-15-primitives-and-architecture.md) | 2026-12-15 | Proposed architecture and engineering evaluation, not a tested implementation |
| S07 — Existing dealer diagnostic/management relationship | [OvrC end-user notice](https://www.adiglobal.com/privacy/ovrc-notice-for-end-users), [site workflow](https://help.snapone.com/ovrc-ug/Content/OvrC-specific%20Topics/Customer%20Locations.htm) | Living documents / checked 2026-12-15 | Vendor documentation; actual site configuration, rights and efficacy need verification |

## Implications

The original suggestion to investigate OEM support remains a **conditional discovery route**, not a differentiated product recommendation. Technical primitives are increasingly available from existing suppliers; the burden of proof is an expensive, accessible requirement those suppliers and the current process do not adequately solve.

This report updates research interpretation and the living scorecard. It does not approve a shortlist, park or reject decision, and it does not change `DECISIONS.md`.

## Open questions

- Which customer can show recent incident evidence and authorize the relevant joins and service access?
- What is the real cost and time of configuring an incumbent for the same requirement?
- Which device/controller/firmware combinations work in the target installed base?
- What are false-alarm, missed-event, intervention, renewal and contribution economics in use?
- What do regional procurement, installation, utility-program and care-service differences change?
- Which additional sectors or regional vendors should be investigated once founder access and a target buyer are known?
