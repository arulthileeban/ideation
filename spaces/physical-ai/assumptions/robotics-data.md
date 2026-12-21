# Robotics data: current assumption register

- **Updated:** 2026-12-21
- **Owner:** unassigned
- **Research stage:** unvetted; no direct customer evidence added
- **Primer / folder:** [Robotics data](../reports/robotics-data/README.md)
- **Source and provenance:** [Supplied PDF, background and checked references](../sources/2026-12-21-robotics-data-assumption-maps/README.md)
- **Related map:** [Robotics services](robotics-services.md), covering readiness, financing and parts; separate offers and evidence
- **Test planning:** deferred at the user's request

This is the canonical living map. The PDF remains an immutable source. `RD-` distinguishes these IDs from the robotics-services map; the suffix retains the original card number. The 30 source hypothesis families become 32 separately tracked claims after splitting L8 and C4; RD-X1 adds the background's expansion hypothesis. The nine source-context cards are listed separately below.

All startup claims are **untested**, including those with indirect context. Prices and margins below are provisional hypotheses imported from the source, not adopted commercial targets. Synthetic examples cannot establish real customer demand or field accuracy. No founder fit is assumed. This map records assumptions, dependencies and evidence; it does not prescribe experiments, samples or decision thresholds.

## Offers and boundaries

Warehouse robot picking is a proposed common segment, not a validated market choice. A useful offer needs a defined robot/task and acceptance specification. A failed task with complete observations may be useful data; recording defects and task failures are separate classifications.

| Offer ID | User / proposed buyer or payer | Trigger and deliverable | Provisional source price / boundary | Current alternative |
| --- | --- | --- | --- | --- |
| RD-Q | Data operations / quality lead; budget owner to verify | Before batch acceptance or supplier renewal: independent inspection, evidence memo and buyer adjudication | $900 for 40 existing attempts, one view, no custom connector. Buyer retains acceptance authority. | Internal inspection, vendor QA, existing validators, manual review |
| RD-L | Robot-learning / evaluation lead; budget owner to verify | Before training or evaluation: reviewed outcomes, intervention flags and observable event times | $600 for 100 short attempts, fixed clip limit, one view, one correction round | Existing automatic labels, engineers reviewing clips, annotation vendors |
| RD-CD | Learning/data acquisition lead; budget owner to verify | A documented coverage gap: collection design and setup brief | $500; a planning purchase does not validate capture demand | Archive search, relabeling, simulation, internal planning |
| RD-CC | Learning/data acquisition lead; budget owner to verify | Approved collection window: buyer/partner-operated capture meeting agreed signal and coverage requirements | $275 per accepted hour, separately capped order; no rig ownership assumed | Internal capture, other vendors, retrieving or relabeling existing material |

Collection is one business hypothesis with two distinct purchases, RD-CD and RD-CC. Independent QA also competes with an internal quality team; proving that quality work matters does not prove that a second provider is useful.

## How to read the map

Importance and evidence strength follow the [shared framework](../../../FRAMEWORK.md#4-test-the-riskiest-assumptions). Evidence strength is `none`, `indirect`, `direct-limited` or `direct-repeated`; conclusion is tracked separately as `untested`, `supported`, `contradicted` or `inconclusive`. These are not additive scores.

| Importance / evidence | None or indirect | Direct evidence, whether supportive or contrary |
| --- | --- | --- |
| Critical | RD-Q1-Q8; RD-L1-L8 and RD-L8R; RD-C1-C8 and RD-C4X | None for these real-world offer claims |
| Later | RD-Q11-Q12; RD-L11-L12; RD-C11-C12; RD-X1 | None |

The critical group covers problem value, access, technical delivery, payment, costs and repeat purchase. The evidence axis runs left to right with increasing strength; a contradicted claim can move right. Evidence quality never means the claim is necessarily true.

### Quality assurance

All rows are critical except Q11-Q12, which are later. All conclusions are untested; all rows last updated 2026-12-21; owner unassigned. The evidence column records context only; no direct field result has been added.

| ID / offer | Assumption / consequence if false / dependencies | Evidence strength and limits |
| --- | --- | --- |
| RD-Q1 / RD-Q | Independent review identifies consequential defects missed by existing checks and changes a real batch or supplier decision. Otherwise an incremental inspection offer lacks value. Depends on RD-Q2. | indirect; S-Q9/Q10 show inspection responsibilities, not unmet need |
| RD-Q2 / RD-Q | Teams permit timely access to the data needed for an independent review. Otherwise the proposed delivery route is unavailable. | none; local or buyer-run review is a possible access route, not established access |
| RD-Q3 / RD-Q | The checker detects relevant defect classes beyond existing checks without excessive false holds. Otherwise the technical advantage is inadequate. Depends on RD-Q2 and usable source lineage. | none for this field claim; the source's synthetic miss and replay are limited technical illustrations |
| RD-Q4 / RD-Q | Detection performance holds on naturally occurring defects in buyer data. Otherwise the checker cannot support the intended acceptance workflow. Depends on RD-Q2/Q3. | none; seeded faults do not establish natural-defect performance |
| RD-Q5 / RD-Q | Incremental benefit retained by the payer exceeds the audit fee after buyer effort and false-hold costs. Otherwise the offer lacks a value case at that price. Depends on RD-Q1/Q4. | none; hypothetical credits or released hours are not automatically cash savings |
| RD-Q6 / RD-Q | A qualified budget owner will pay for the defined independent diagnostic. Otherwise this package lacks demonstrated commercial demand. | none; purchasing collection does not establish QA demand |
| RD-Q7 / RD-Q | A reusable diagnostic can achieve the source's provisional 45% contribution margin while including all delivery labor and maintaining quality. Otherwise pricing, scope or delivery economics must change. Depends on RD-Q6. | none; the source's $495 cost ceiling at $900 is arithmetic, not observed cost |
| RD-Q8 / RD-Q | Buyers with recurring eligible deliveries will pay again and use the report. Otherwise recurring QA revenue is unsupported. Depends on RD-Q6/Q7. | none; an absent next delivery cannot establish a renewal failure |
| RD-Q11 / RD-Q; later | Buyer engineers can complete the audit and reproduce its findings without founder help. Otherwise delivery remains a service or requires better onboarding. Depends on RD-Q4/Q7. | none; self-service capability is unestablished |
| RD-Q12 / separate later offer | Buyers will pay for a comparison of multiple data suppliers. Otherwise supplier benchmarking is not an established expansion route. Depends on comparable specifications and rights across suppliers. | none; future offer scope and pricing remain undefined |

### Outcome and event labeling

All rows are critical except L11-L12, which are later. All conclusions are untested; all rows last updated 2026-12-21; owner unassigned. L8's delivery cost and repeat purchase remain separate assumptions.

| ID / offer | Assumption / consequence if false / dependencies | Evidence strength and limits |
| --- | --- | --- |
| RD-L1 / RD-L | Teams repeatedly need corrected outcomes or events that existing logs do not provide, and use those fields in training, evaluation or release. Otherwise the proposed label lacks a consequential consumer. | indirect; S-L9/L10 show adjacent workflows, not this unmet labeling need; synthetic command ambiguity proves no customer gap |
| RD-L2 / RD-L | Available recordings and intervention signals make the required outcome and assistance status observable. Otherwise the acquisition or label scope must change. | none; missing information must remain unknown |
| RD-L3 / RD-L | Reviewers can apply the same outcome and assistance rubric consistently. Otherwise delivery will require excessive disagreement resolution. Depends on RD-L2. | none; agreement is separate from correctness |
| RD-L4 / RD-L | Labels correctly reflect outcomes and assistance under a reliable expert rubric. Otherwise incorrect autonomous-success labels could harm the intended use. Depends on RD-L2/L3. | none; expert reference quality and failure-class coverage are unestablished |
| RD-L5 / RD-L | Required event boundaries are observable and can be labeled at the precision the buyer needs. Otherwise that timing field cannot be sold at the promised precision. | none; the source's initial 100 ms tolerance is not a universal requirement |
| RD-L6 / RD-L | The export fits the buyer's workflow and reduces total effort per correct result without reducing accuracy. Otherwise faster draft labeling creates no useful workflow gain. Depends on RD-L4/L5. | none; draft-label speed alone is insufficient |
| RD-L7 / RD-L | A qualified buyer will pay for the defined labeling package and has a named consumer for the export. Otherwise this package lacks demonstrated commercial demand. | none; research annotation and vendor case studies are not demand for our offer |
| RD-L8 / RD-L | Delivery can achieve the source's provisional 40% contribution margin after calibration, QA and correction. Otherwise pricing or delivery economics must change. Depends on RD-L7. | none; the source's $360 cost ceiling at $600 is arithmetic; source L8 combined cost with renewal |
| RD-L8R / RD-L | Buyers with recurring eligible releases will reorder on comparable terms. Otherwise recurring demand is unsupported even if initial delivery is profitable. Depends on RD-L7. | none; separated from source L8; no customer behavior added |
| RD-L11 / RD-L; later | Machine suggestions lower total delivery cost per correct result, including correction, without reducing accuracy. Otherwise assistance does not improve delivery economics. Depends on RD-L4/L8. | none; later automation advantage is unestablished |
| RD-L12 / RD-L; later | The core rubric can serve another customer with manageable setup effort. Otherwise delivery is more bespoke than assumed. | none; cross-customer reuse is unestablished |

### Targeted collection

All rows are critical except C11-C12, which are later for a specification-compliant capture service. **C11 becomes critical before promising better policy performance.** All conclusions are untested; all rows last updated 2026-12-21; owner unassigned.

| ID / offer | Assumption / consequence if false / dependencies | Evidence strength and limits |
| --- | --- | --- |
| RD-C1 / RD-CD, RD-CC | Teams have a specific coverage gap their archive cannot fill, tied to an intended training or evaluation use. Otherwise new capture has no demonstrated purpose. | indirect; S-C9/C13 show procurement/collection context, not this specific gap |
| RD-C2 / RD-CD, RD-CC | New physical collection is preferable to retrieval, relabeling or simulation for the required gap. Otherwise the cheaper adequate alternative undermines this offer. Depends on RD-C1. | indirect; S-C10 shows a build-versus-buy alternative, not outsourcing advantage |
| RD-C3 / RD-CC | A buyer or approved partner can provide the cell, operator, signals, rights and acceptance reviewer needed for capture. Otherwise the proposed delivery route is unavailable. | none; no hardware access or operating authorization established |
| RD-C4 / RD-CD | Buyers will fund a collection design and setup brief. Otherwise the paid planning offer lacks demonstrated demand. Depends on RD-C1/C2. | none; paid planning alone does not support capture demand |
| RD-C4X / RD-CC | Buyers will commit budget to a separate, capped capture order on agreed acceptance terms. Otherwise planning interest cannot support capture operations. Depends on RD-C3/C4. | none; separated from source C4's two purchase actions |
| RD-C5 / RD-CC | Recordings meet the buyer's signal, provenance and rights requirements and can be reloaded for the intended use. Otherwise acquisition or intake is inadequate. Depends on RD-C3. | none; schema import alone does not establish useful signals |
| RD-C6 / RD-CC | Capture reliably supplies the required conditions, including difficult cases, at an acceptable usable-data yield. Otherwise easy examples mask a coverage gap. Depends on RD-C5. | none; data acceptance and task success are different measures |
| RD-C7 / RD-CC | Accepted-hour yield can cover full delivery costs at the source's provisional 40% contribution margin, with setup costs covered separately. Otherwise pricing or operations must change. Depends on RD-C4X/C5/C6. | none; $165 cost per accepted hour at $275 is a hypothetical boundary, not measured shift economics |
| RD-C8 / RD-CC | Buyers use the delivered data and fund further capture when another eligible need arises. Otherwise recurring capture demand is unsupported. Depends on RD-C4X. | none; use and reorder are separate observations; an absent next need leaves renewal unresolved |
| RD-C11 / RD-CC; later | Targeted examples improve the intended robot behavior beyond an equivalent generic-data investment without unacceptable intervention burden. Otherwise a learning-gain promise is unsupported. Depends on RD-C5/C6. | none; accepted recordings are not evidence of policy improvement |
| RD-C12 / RD-CC; later | Another lab can use the core capture procedure with manageable setup effort. Otherwise delivery is more bespoke than assumed. Depends on RD-C5/C7. | none; cross-lab reuse is unestablished |

### Expansion

| ID / offer | Assumption / consequence if false / dependencies | Importance | Evidence strength | Conclusion |
| --- | --- | --- | --- | --- | --- |
| RD-X1 / later RD-L or RD-CC sale to RD-Q buyer | Audit buyers with documented label or coverage gaps will separately pay for the corresponding follow-on service. Otherwise audit findings do not establish a cross-sell business. Depends on RD-Q6 and gap-specific RD-L1 or RD-C1. | later | none; proposed in pasted background | untested |

## Context cards, separated from startup claims

The [source register](../sources/2026-12-21-robotics-data-assumption-maps/README.md#published-context-and-checked-references) holds linked observations, source dates and limitations. These nine cards are not counted among the 33 tracked claims.

| Original card / source ID | Claim IDs informed | Question raised |
| --- | --- | --- |
| Q9 / S-Q9 | RD-Q1/Q3/Q6 | What does the internal inspection miss, and why buy another review? |
| Q10 / S-Q10 | RD-Q1/Q5 | Who owns rejection or recollection, and who retains the benefit? |
| Q13 / S-Q13 | RD-Q3 | Which duplicate checks transfer from human video to robot episodes? |
| L9 / S-L9 | RD-L1/L2 | Which outcome is already inferred and what signals support it? |
| L10 / S-L10 | RD-L1/L6 | Are the unsolved errors outcome labels, perception annotations or workflow friction? |
| L13 / S-L13 | RD-L3/L12 | What expert knowledge is needed beyond language annotation? |
| C9 / S-C9 | RD-C3/C4/C4X/C7 | What are vendor qualification, acceptance and rejected-hour terms? |
| C10 / S-C10 | RD-C2/C12 | Why outsource rather than build a capture operation internally? |
| C13 / S-C13 | RD-C5/C6/C11 | Which signals, failure cases and training exclusions does the buyer actually need? |

## Open uncertainties

- **QA:** whether timely authorized access is available, and whether an independent review adds consequential value beyond existing checks.
- **Labeling:** whether the missing fields have a real consumer, are observable and can be delivered correctly at workable cost.
- **Collection:** whether a genuine archive gap favors new capture, an approved operation is accessible and accepted yield supports the economics.
- **Across offers:** who owns budget, whether purchases recur, which specifications can be reused and how founder resources fit delivery.

These are current gaps in evidence. Test planning is deferred at the user's request; the map makes no commitment to an experiment sequence or execution schedule.

## Update history

| Date | IDs / previous state | New state / evidence | Meaning |
| --- | --- | --- | --- |
| 2026-12-21 | 30 source hypothesis families; visual map and proposed tests | Imported as explicit offer-bound claims; all untested, evidence none or indirect | Source numbering preserved; no customer evidence added |
| 2026-12-21 | Source L8: profitable repeat batch; source C4: paid brief plus capture authorization | L8 cost tracked as RD-L8; renewal as RD-L8R. C4 planning as RD-C4; capture as RD-C4X. | Payment, cost and repeat purchase remain separate assumptions |
| 2026-12-21 | Background: QA could lead to labels and collection | Added RD-X1, later / none / untested | Audit findings alone do not establish follow-on sales |
| 2026-12-21 | Source-reported 16/20 detection, then 20/20 replay; command ambiguity; hypothetical shift | Kept in source register as unverified synthetic reports; cost arithmetic recalculated only | The initial detector missed all four near-copy records and failed the source's per-class criterion; no upgrade to field evidence |
| 2026-12-21 | Nine published cards adjacent to hypotheses | Separated into context with checked references and limits; no direct offer evidence | Internal QA and vendor alternatives may contradict the assumed need for an independent service |
| 2026-12-21 | Imported experimental thresholds, next-test links and a proposed learning sequence | Removed from the living map at the user's request; claims restated as business and technical assumptions | Test planning deferred; stable IDs, dependencies, evidence and conclusions retained |
