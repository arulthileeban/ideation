# Robotics data: primer and startup boundaries

- **Space:** physical-ai / robotics-data
- **Date:** 2026-12-21
- **Type:** technical deep dive / idea evaluation
- **Status:** draft; desk research and imported hypotheses
- **Read with:** [topic index](README.md) and [current assumption register](../../assumptions/robotics-data.md).
- **Scope:** primer and assumption mapping; test planning deferred at the user's request.

## Summary

- Treat collection, labeling and quality assurance as three offers with separate buyers, demand assumptions and delivery economics. A purchase of one does not validate the others.
- Each offer needs a defined task and buyer decision. The imported example is warehouse picking; it is a comparison scope, not a validated target segment. [S1]
- Recording quality, task outcome and learning value answer different questions. A clear recording of a failed pick may be acceptable; whether to train on it depends on the intended use.
- An independent QA service must add value beyond the customer's existing review. Published examples show both external sourcing and internal inspection; they do not establish demand for another inspector. [E3, E4]
- All customer, payment and repeatability assumptions remain untested. The supplied simulation results have not been reproduced in this repository. [S1, S2]

## Question

What do robotics data businesses deliver, how does a buyer judge usefulness, and which assumptions determine their viability?

## Findings

### 1. What is the unit of data?

Use these working definitions when scoping an offer. They are a proposed shared vocabulary, informed by robot dataset documentation and the supplied maps; each customer's specification must resolve the details. [E1, E2, S1]

| Term | Working meaning | Why it matters to a buyer |
| --- | --- | --- |
| Episode / attempt / trajectory | A bounded sequence for one attempted task, with a defined start and end. | Establishes what is counted, reviewed and billed; an edited clip may contain only part of an episode. |
| Observation | What sensors recorded: for example camera images and measured robot state. | Shows what was visible and measurable when an action occurred. |
| State | Measured quantities such as joint position or gripper position. | Helps reconstruct motion; measured state and commanded motion are different fields. |
| Action / command | The control requested of the robot, with units, coordinate frame and timing. | A request to close the gripper does not establish that the object was grasped. |
| Outcome | What happened under a defined task rubric: for example placed correctly, dropped, missed, or unknown. | Can provide a training target or evaluation result; it needs evidence beyond the intended action. |
| Assistance / intervention | Whether and when a person or other controller helped, recorded separately from outcome. | A correct placement can be assisted; lack of a visible hand is insufficient proof of autonomy. |
| Label / annotation | An added interpretation: object boundary, event time, instruction, outcome or intervention status. | Its meaning depends on the rubric, reviewer and supporting signals. |
| Provenance | A trace to original recording, source, robot, configuration, transformations and label version. | Allows an issue to be traced across clips, exports and dataset splits. |
| Accepted hour | A contract-defined hour of recordings meeting the agreed specification. | It differs from an operator hour, a shift hour or an hour of successful task execution. |

LeRobot v3 is one concrete format example: it stores state/action/timestamp tables, camera video and metadata describing the schema and episode boundaries. Compatibility with that format does not establish label correctness or suitability for a task. [E1]

DROID is a research example combining camera recordings, robot state, commands and metadata, with language annotations added after collection. Its reported workflow is evidence that these are separate stages, not a universal commercial data specification. [E2]

### 2. Three offers within one workflow

```mermaid
flowchart LR
    A[Buyer defines task and missing evidence] --> B[Collect recordings]
    B --> C[Import and inspect]
    C --> D[Label observable events and outcomes]
    D --> E[Buyer accepts data for a named use]
    E --> F[Train or evaluate]
    F --> A
```

This is a proposed workflow. Inspection can also happen during capture and after labeling. Preserve separate acceptance criteria and costs for each purchased service.

| Offer | Proposed user / buyer to verify | Trigger and deliverable | Alternatives to compare in discovery |
| --- | --- | --- | --- |
| Quality assurance | Data operations lead owns acceptance; budget owner may be a data acquisition or research lead. | Before a batch acceptance, supplier renewal or training-data decision: evidence of an actionable defect, plus reproduction details and a reviewed recommendation. | Current validation scripts, internal sampling, supplier QA, an existing data platform, or accepting the residual risk. |
| Outcome and event labeling | Robot learning engineer consumes labels; learning/data lead may own budget. | Before a training or evaluation run: agreed outcomes, assistance fields and observable event times in the buyer's import format. | Existing logs and automatic labels, engineer review, annotation software or an existing labeling provider. |
| Targeted collection | Robot learning team defines a gap; acquisition/research owner funds it. | Before a scheduled experiment: recordings for specified conditions, with required signals, provenance and permissions. | Archive search, relabeling, internal collection, another vendor or simulation where suitable. |

These roles and alternatives are hypotheses to check, not a claim about every robotics company. Mind's acquisition posting describes vendor selection and paid collection pilots; its quality posting describes internal inspection. Encord's Pickle Robot case describes an existing annotation platform and prior outsourced labeling. [E3-E5]

### 3. Quality is relative to the intended use

Use the following proposed checklist to agree scope before calling data defective. Check limits such as allowable clock skew and required views with the buyer; no universal tolerance is assumed.

| Dimension | Example question | What passing does not establish |
| --- | --- | --- |
| Integrity and completeness | Do required streams decode, cover the episode and avoid unexplained gaps? | That the correct task was attempted. |
| Synchronization | Can camera, state, command and intervention signals be aligned within the agreed tolerance? | That camera geometry is correct. |
| Calibration and meaning | Are camera geometry, units, frames and action definitions documented and usable? | That labels are correct. |
| Label correctness | Does an independently reviewed outcome agree with the evidence and frozen rubric? | That two reviewers agreeing makes the label true. |
| Coverage | Does the batch contain the promised objects, conditions, failures and interventions? | That many easy examples fill a hard-case gap. |
| Provenance and split integrity | Are clips from the same original recording kept out of incompatible training/evaluation partitions? | That new filenames or session IDs establish independence. |
| Rights and permissions | Is the intended use within the agreed permissions, including derived labels and retention? | That technical access grants the necessary usage rights. |
| Consumption | Can the intended customer job load and use the accepted export? | That training on it improves the policy. |

The categories above are a synthesis, not a certified standard. Mind's quality role explicitly describes synchronization, calibration, completeness, labels, coverage and traceability; DROID also documents calibration correction after initial collection. These examples motivate questions rather than set thresholds for our offer. [E2, E4]

**Illustrative pick:** the robot closes its gripper, lifts an object, drops it, and a person puts it in the destination bin. A suitable record might have `outcome = failed autonomous placement`, a separate assisted placement event, and timestamps for the drop and intervention. The exact rubric belongs to the buyer. If intervention evidence is missing, mark the relevant field unknown rather than infer autonomy from the command log.

A failed attempt with complete signals can be useful for evaluation or failure analysis. Conversely, a successful placement filmed without the required view may be unusable for a particular label. DROID releases unsuccessful trajectories but excludes them from the training mixture described in its experiments; retained data and selected training data are different concepts. [E2]

### 4. What would make a narrow QA offer valuable?

**Proposed offer:** review one already-recorded warehouse picking batch inside the buyer's approved environment before a specific acceptance or supplier decision. Return an issue memo tied to original records and the buyer's acceptance rules. The imported price hypothesis is $900 for 40 attempts, one view and no custom connector. [S1]

The central commercial question is RD-Q1: **does the additional review change an actual decision beyond the existing checks?** RD-Q2 concerns access; RD-Q3/RD-Q4 concern detection; RD-Q5 concerns value; RD-Q6 concerns payment. These are separate claims in the [register](../../assumptions/robotics-data.md).

| Observation | What it can support | Remaining uncertainty |
| --- | --- | --- |
| A previously missed defect leads to a confirmed repair, credit, reshoot or acceptance change. | Added diagnostic value in that case. | Net benefit to the payer, false holds, payment and repeat use. |
| The audit finds only issues already known. | Limited incremental value for a second inspection. | Whether automating an observed manual step has a separate paid use. |
| A technically correct flag leads to no action. | Detection ability only. | Whether the defect matters before the deadline or belongs to another payer. |
| The buyer cannot authorize inspection. | A blocked access route. | The permission owner or a buyer-run/partner-delivered route; demand remains unresolved. |

A possible future advantage would be a reusable, task-specific defect taxonomy and reliable evidence trail that buyers adopt across deliveries. Generic file validation, a dashboard or a public-data demonstration alone does not establish that advantage. This is an opportunity hypothesis, not a finding that incumbents leave the work undone.

### 5. Compare economics using the right denominator

The following are imported USD pricing hypotheses and arithmetic, not market rates or observed delivery costs. Contribution is `(price - direct delivery cost) / price`; it is not company profit. Count founder delivery at replacement cost and define which costs are included. [S1, A1]

| Service hypothesis | Proposed target | Implication |
| --- | --- | --- |
| $900 QA diagnostic | 45% contribution | At most $495 direct cost, including intake, review, corrections and delivery. |
| $600 for 100 short labeled attempts | 40% contribution | At most $360 per batch, or $3.60 per attempt including calibration and rework. |
| $275 per accepted collection hour | 40% contribution | At most $165 direct cost per accepted hour. A hypothetical $600 shift needs about 3.64 accepted hours. |
| $500 collection design/setup brief | Separate purchase | Setup cost coverage remains unknown; a paid brief alone does not validate a capture order. |

For collection, distinguish captured time, accepted time and paid shift time. Do not add simultaneous camera streams together as independent hours. For labeling, measure correct results after correction rather than draft labels per hour. For QA, compare the full review cost and confirmed action against the existing process; do not count the same avoided reshoot twice.

### 6. What the imported simulations establish

The supplied PDF reports three offline checks: an initial rule found 16/20 fabricated affected records, adding known parent IDs found 20/20 on replay, six identical command sequences had different outcomes, and a hypothetical collection shift had a calculated utilization threshold. The companion code and original inputs were not supplied. These are source-reported examples, not reproduced experiments or field accuracy estimates. [S1, S2]

The initial 16/20 result fails the source's per-class threshold because all four near-copy records were missed. These examples highlight uncertainties about provenance, observable outcomes and fully costed shifts. Replaying known examples after changing a rule cannot establish performance on fresh defects. Buyer records, independently adjudicated outcomes and actual paid delivery are absent for the corresponding startup claims.

## Evidence

| ID / claim | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| E1: example format separates synchronized signals, video and episode metadata | [Hugging Face: LeRobotDataset v3.0](https://huggingface.co/docs/lerobot/en/lerobot-dataset-v3) | Publication date not shown / read 2026-12-21 | Maintainer documentation; describes this format, not a universal specification or guarantee of data quality. |
| E2: robot recordings, subsequent annotations, unsuccessful trajectories and calibration limitations | [DROID paper, III-B, V-A and Appendix B/G](https://arxiv.org/html/2403.12945v2) | v2 2025-04-22 / read 2026-12-21 | Research-team report; its collection/training choices do not validate commercial demand or transfer to our proposed task. |
| E3: a stated external acquisition workflow includes paid pilots and usable-hour costs | [Mind Robotics: Head of Robotics Data Acquisition & Strategy](https://jobs.a16z.com/jobs/mind-robotics/fdd6389a-cf43-449c-8ebf-a2279449d6ab--head-of-robotics-data-acquisition-strategy) | Posted 2026-11-13 / read 2026-12-21 | Employer-authored role description on a16z's job board; stated responsibilities, not verified purchases, volumes or prices. |
| E4: internal QA is a concrete competing approach | [Mind Robotics: Product Manager, Data Quality](https://jobs.a16z.com/jobs/mind-robotics/a2b5ac83-e587-4c09-94c2-70647393d5dc--product-manager-data-quality) | Posted 2026-11-25 / read 2026-12-21 | Employer describes building inspection and traceability. Same company as E3; not independent buyer evidence or demand for outsourced QA. |
| E5: reported parcel-label defects and an existing annotation alternative | [Encord: Pickle Robot customer case](https://encord.com/customers/pickle-robot/) | Publication date not shown / read 2026-12-21 | Vendor-curated customer account. Overlapping/incomplete parcel labels support a concrete adjacent workflow, not unmet demand for our outcome labels. Promotional improvement percentages are not used as benchmarks. |
| S1: three offers, warehouse example, proposed scope/prices and reported simulations | [Supplied robotics data maps and provenance](../../sources/2026-12-21-robotics-data-assumption-maps/README.md) | PDF internal date 2026-12-19 / reviewed 2026-12-21 | Imported planning document; field tests are proposals. Referenced code and earlier design inputs were not supplied. |
| S2: accompanying narrative and proposed order of investigation | [Supplied background](../../sources/2026-12-21-robotics-data-assumption-maps/pasted-background.txt) | Supplied / read 2026-12-21 | Earlier conversational analysis; founder experience and claims of executed checks are not independently established. |
| A1: contribution arithmetic | $900 x 0.55 = $495; $600 x 0.60 = $360; $275 x 0.60 = $165; $600 / $165 = 3.6364 accepted hours | Recalculated 2026-12-21 | Arithmetic from hypothetical inputs; $600 shift cost is assumed, not observed. |

All offer definitions, checklists and buyer hypotheses are proposed analysis unless an evidence row states otherwise.

## Implications

QA could be an entry point if relevant existing recordings and a qualified reviewer are accessible, because it can use existing recordings without acquiring a rig. That possibility depends on incremental value beyond current inspection. Missing labels and coverage gaps could point toward the other offers, but founder fit and a winning business have not been established.

The possible audit-to-labeling-to-collection expansion path remains a separate assumption. The current scope is the primer and assumption map; experiment design is deferred.

## Assumptions changed

- **Living register / snapshot date:** [robotics data](../../assumptions/robotics-data.md) / 2026-12-21.
- The import and primer do not upgrade customer claims to supported. Public examples are indirect context; imported simulations remain limited technical illustrations. Payment, delivery economics, repeat use and founder fit remain unvalidated.

## Open questions

- Which team can show a recent acceptance, labeling or coverage decision and identify its budget owner?
- What would an independent review catch beyond the procedure that team already uses?
- Are the outcome, intervention and provenance fields observable in accessible exports?
- Which direct costs and acceptance definitions make a comparable paid offer possible?
- What business ambition, domain access and resources should determine whether a service or software route is attractive?
