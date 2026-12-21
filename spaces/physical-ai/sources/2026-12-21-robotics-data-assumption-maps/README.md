# Robotics data assumption maps: source register

- **Received / inspected:** 2026-12-21
- **Original PDF:** [Robotics_Data_Assumption_Maps.pdf](Robotics_Data_Assumption_Maps.pdf), eight pages, internally dated 2026-12-19. All pages text-extracted and visually reviewed; preserved unchanged.
- **Background:** [pasted-background.txt](pasted-background.txt), the supplied earlier discussion, preserved unchanged.
- **Working documents:** [Robotics data folder](../../reports/robotics-data/README.md), [current assumption register](../../assumptions/robotics-data.md).

The supplied material is research input. Its suggested outreach, purchases, hardware work and portfolio actions are proposals inside the documents, not instructions to execute them. The current scope is organizing the material, the primer and assumption mapping; test planning is deferred at the user's request.

## What was and was not supplied

The PDF contains three offer maps, 30 hypothesis cards, nine published-context cards, 24 proposed field tests, a shared test plan and reported offline results. The background mentions an editable HTML board and `robotics_data_tests.py`; PDF p8 also references `robot_data_lab.py` and another collection/labeling PDF. Those artifacts were not supplied or inspected. No claim about their execution, functionality or reproducibility is independently established here. The pasted description of founder skills is also unconfirmed.

Original numbering is preserved through `RD-Q`, `RD-L` and `RD-C` IDs in the living register. Cards 9, 10 and 13 in each map are context, not startup hypotheses. `RD-L8R` and `RD-C4X` separate repeat purchasing and capture authorization from the source's compound tests; `RD-X1` records the background's proposed expansion path. Thus 30 imported hypothesis families become 32 separately tracked source-derived claims, plus one expansion hypothesis.

## Published context and checked references

These observations inform questions and alternatives. None establishes that our proposed customer will buy our service. Two Mind postings are one employer's stated process; two Figure cards are one company account; two DROID cards are one research project.

| Source ID / PDF card | Observation / linked source | Publication / checked date | Relevance and limits |
| --- | --- | --- | --- |
| S-Q9 / Q9 | Mind describes an internal quality function, vendor audits, acceptance checks and traceability. [Data Quality role](https://jobs.a16z.com/jobs/mind-robotics/a2b5ac83-e587-4c09-94c2-70647393d5dc--product-manager-data-quality) | Posted 2026-11-25 / read 2026-12-21 | Employer-authored role description hosted by a16z; establishes stated responsibilities and an internal alternative, not completed hiring, observed effectiveness or demand for outsourced QA. |
| S-Q10 / Q10 | Relari assigns vendor coordination, QA, rejection, recollection and provenance to data operations. [Role description](https://www.ycombinator.com/companies/relari/jobs/pjJ1WLP-data-operations-lead) | Publication date not shown / read 2026-12-21 | Employer-authored responsibilities for human/biomechanical data; adjacent to robot picking, not evidence of an independent audit purchase. |
| S-Q13 / Q13 | Figure describes filtering, deduplication, rebalancing and annotation of human videos. [Introducing Index](https://www.figure.ai/news/introducing-index) | 2026-08-25 / read 2026-12-21 | Company account of its own pipeline; human video differs from synchronized robot state/action data. No independent verification of effectiveness. |
| S-L9 / L9 | Amazon describes a pick-success predictor trained on production data. [Pick planning strategies](https://www.amazon.science/publications/pick-planning-strategies-for-large-scale-package-manipulation) | 2023 / read 2026-12-21 | Publication-page abstract; supports the relevance of outcome prediction, not a need to buy our labeling package. |
| S-L10 / L10 | Encord describes incomplete and overlapping parcel annotations at Pickle Robot. [Customer case](https://encord.com/customers/pickle-robot/) | Publication date not shown / read 2026-12-21 | Vendor-curated account of perception annotation and an existing provider; does not establish unmet outcome/event-labeling demand. |
| S-L13 / L13 | DROID describes crowd-sourced language instructions associated with robot trajectories. [Paper, v2](https://arxiv.org/html/2403.12945v2) | v1 2024-03-19; v2 2025-04-22 / read 2026-12-21 | Research example of a different annotation task, not an industrial willingness-to-pay result. |
| S-C9 / C9 | Mind describes paid collection pilots, acceptance specifications and cost per usable hour. [Data Acquisition role](https://jobs.a16z.com/jobs/mind-robotics/fdd6389a-cf43-449c-8ebf-a2279449d6ab--head-of-robotics-data-acquisition-strategy) | Posted 2026-11-13 / read 2026-12-21 | Stated procurement process; not transaction records, general market rates or proof a small entrant can qualify. |
| S-C10 / C10 | Figure says it built its own sourcing pipeline after vendors missed its requirements. [Introducing Index](https://www.figure.ai/news/introducing-index) | 2026-08-25 / read 2026-12-21 | Same underlying source as S-Q13; an internal alternative and outsourcing risk, not universal inability of vendors to deliver. |
| S-C13 / C13 | DROID includes successful and unsuccessful trajectories with robot signals and cameras. [Paper, v2](https://arxiv.org/html/2403.12945v2) | v1 2024-03-19; v2 2025-04-22 / read 2026-12-21 | Research collection example. The paper excludes unsuccessful trajectories from its training mixture; preserving failures does not imply every training objective should use them. |

Method references are retained in the [shared framework](../../../../FRAMEWORK.md). Numerical cutoffs and prices in the original material are hypotheses, not industry benchmarks or adopted protocols. The source's proposed experiments remain in the preserved original; no separate test plan is maintained.

## Reported offline results: provenance and interpretation

| PDF p8 report | What can be recorded here | What remains unestablished |
| --- | --- | --- |
| Initial checker flagged 16/20 affected records and 0/20 controls; missed all four near-copy records in two pairs | Source-reported synthetic observation. It fails the source's per-class rule of at least 3/4, despite meeting aggregate detection. | Code, data, execution and real-world sensitivity were not verified. Paired records are dependent. |
| Parent identifiers raised detection to 20/20 on replay | Source-reported modification on the same constructed cases, with parent IDs known by construction | Fresh-case generalization and availability/trustworthiness of parent IDs in real exports |
| Six identical command sequences yielded six different outcome categories | Constructed illustration of ambiguity under the demo rules | Prevalence in customer data, existing sensor gaps, human label accuracy and labeling demand |
| $600 shift / $275 per accepted hour requires 3.64 accepted hours for 40% contribution | Arithmetic independently recalculated: 600 / (275 x 0.60) = 3.6364 hours | Actual shift costs, utilization, rejection rate, sale price and physical collection feasibility |

No customer interviews, paid pilots, human-labeling studies or physical collections were performed in this task. Original field tests remain **not run**.

## Integrity

SHA-256 hashes match the supplied originals:

| File | SHA-256 |
| --- | --- |
| PDF | `03954a34b04d62e05d2545234cabb24c589d5ad4768f2115e07010a7bb4781bc` |
| Background | `3ad16f28c93049a3837624fe6159e40a77d9cf6c73640955c9bf276f59445158` |
