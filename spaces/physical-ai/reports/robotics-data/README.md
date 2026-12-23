# Robotics data

Robotics data is three related startup hypotheses: **quality assurance, labeling and targeted collection**. Warehouse picking is the supplied material's common example, not a validated target segment.

**Status:** exploring within Physical AI. **Research stage:** unvetted; customer evidence has not been gathered. Founder skills, customer access and business ambition remain unknown.

## Start here

| Document | Purpose |
| --- | --- |
| [2026-12-21 - Robotics data primer](2026-12-21-robotics-data-primer.md) | Vocabulary, signals, buyers, alternatives, quality dimensions and a narrow first offer |
| [Current assumption map](../../assumptions/robotics-data.md) | Canonical living register: 30 imported hypothesis families, two splits and one expansion hypothesis; importance, evidence, consequences and dependencies |
| [Supplied originals and checked references](../../sources/2026-12-21-robotics-data-assumption-maps/README.md) | Immutable eight-page PDF and pasted notes, nine published context cards and limits of the reported synthetic results |

## Business hypotheses

| Business | Proposed user / buyer | Core uncertainty | Initial price hypothesis |
| --- | --- | --- | --- |
| Quality assurance | Batch-acceptance / data operations lead; budget owner to verify | Does an independent review change a consequential decision beyond existing inspection? | $900 for 40 attempts |
| Outcome and event labeling | Robot-learning / evaluation lead; budget owner to verify | Are missing labels observable, correct and useful enough to buy? | $600 for 100 short attempts |
| Targeted collection | Learning / data acquisition lead; budget owner to verify | Is there a specific gap worth funding, with access and profitable accepted yield? | $500 setup brief; separately $275 per accepted hour |

These USD prices and margin assumptions come from the supplied material and remain provisional. A technically correct recording of a failed pick may be useful; task success, recording quality, label quality and acceptance are separate fields. Accepted data does not itself demonstrate improved policy performance.

## Technical implementation and customer qualification

Consolidated on **2026-12-22**. These are proposed implementations and qualification criteria, not built software, customer validation or completed experiments. Detailed experiment protocols remain deferred.

### Proposed technical modules

1. **QA engine:** Import LeRobot v3 Parquet/MP4 using episode metadata. Validate schema, declared units, finite values, monotonic timestamps, missing frames and parent-record split leakage where lineage exists. Check stream alignment against recorded clock mappings; absent mappings mean unverified synchronization. Export episode/time/rule/evidence rows. Validate defect-class precision/recall on injected faults and separately reviewed recordings. [E6]
2. **Labeling workbench:** Replay aligned cameras with state/action overlays. Store outcome, assistance, event start/end, evidence frame and rubric version in Parquet sidecars. Add VLM event suggestions with human correction; missing intervention evidence stays unknown. Benchmark outcome accuracy and event-time error against independently adjudicated labels. [E6]
3. **Targeted capture loop:** Build task × object × condition coverage counts from accepted episodes; turn gaps into capture instructions. Record video, state, commands, intervention events and calibration/clock metadata. Run live dropout checks; quarantine defective attempts and preserve parent IDs. Export accepted LeRobot batches; measure accepted/captured minutes and compare policies trained with/without new data at equal compute on held-out scenes. Coverage alone does not establish learning value.

### Proposed ICPs and discovery

- **QA: teams accepting recurring robot-data batches.** Buyer: Head of Data/data operations. Qualities: costly rework, authority over acceptance, accessible original episodes and an unmet inspection need. Find through company careers pages advertising data-quality, vendor-audit or data-operations roles; source companies from YC's robotics directory. [E1–E2, E4–E5]
- **Labeling: commercial manipulation/perception teams.** Buyer: robot-learning/ML lead. Qualities: engineer-heavy label correction, observable events, an agreed rubric and a funded delivery deadline. Find through annotation customer cases, CoRL industry authors and LeRobot dataset contributors. [E3, E5]
- **Collection: robot-learning teams purchasing external data.** Buyer: acquisition/research lead. Qualities: documented coverage gap, funded order, explicit acceptance criteria and suitable rig/site access. Find through YC robotics jobs and company careers pages advertising acquisition, data-operations or teleoperation roles. [E1, E4–E5]

Qualify budget, urgency and data access; directory membership is insufficient.

### Source register

Reference checks recorded **2026-12-22**; employer and vendor statements provide context, not independently verified purchases or demand for these offers.

| ID / claim | Source | Source date / limitation |
| --- | --- | --- |
| E0: definitions, offers | [Supplied-material primer](2026-12-21-robotics-data-primer.md) | 2026-12-21; hypotheses, no customer validation |
| E1: procurement | [Mind acquisition role](https://jobs.a16z.com/jobs/mind-robotics/fdd6389a-cf43-449c-8ebf-a2279449d6ab--head-of-robotics-data-acquisition-strategy) | 2026-11-13; employer-stated process |
| E2: internal inspection | [Mind quality role](https://jobs.a16z.com/jobs/mind-robotics/a2b5ac83-e587-4c09-94c2-70647393d5dc--product-manager-data-quality) | 2026-11-25; same employer |
| E3: annotation | [Pickle/Encord case](https://encord.com/customers/pickle-robot/) | Vendor-curated account |
| E4: collection operations | [Relari operations role](https://www.ycombinator.com/companies/relari/jobs/pjJ1WLP-data-operations-lead) | Employer-stated workflow |
| E5: discovery channels | [YC robotics](https://www.ycombinator.com/companies/industry/robotics), [CoRL](https://2026.corl.org/), [LeRobot community](https://huggingface.co/lerobot) | Prospect sources; budgets unverified |
| E6: technical background | [DROID](https://arxiv.org/html/2403.12945v2), [LeRobot v3](https://huggingface.co/docs/lerobot/en/lerobot-dataset-v3), [annotation pipeline](https://huggingface.co/docs/lerobot/en/annotation_pipeline) | DROID v2 2025-04-22; research/documentation, design untested |

## Current scope

The [perception and sensing track](../perception-sensing/README.md) examines operational task outcomes and verification of fixes. It overlaps outcome labels and targeted collection, while the data offers here focus on recording acceptance, labeling and filling evidence gaps.

The working documents cover the primer, assumptions and evidence gaps. Test planning is deferred at the user's request. The original source material is preserved, including its proposed experiments.

The source's code and interactive board were not supplied; its synthetic results were not reproduced. No outreach, hardware collection or purchasing was performed. Dated reports preserve the research context; the living map records current assumptions and their evidence.

Related work: [Physical AI overview](../../README.md), [robotics services map](../../assumptions/robotics-services.md), [finance research](../finance/README.md), [primitives and architecture](../2026-12-15-primitives-and-architecture.md), [competitive landscape](../2026-12-15-competitive-landscape.md).
