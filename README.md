# ideation

Exploring problem spaces for a startup. Each space gets an overview and dated research reports; concrete ideas get their own current records.

The shared process is **domain → buyer/problem → specific idea → experiment → evidence → decision**. See [FRAMEWORK.md](FRAMEWORK.md) for the source-backed method, scoring rules and evidence standards. Domain potential, difficulty of entry and founder fit are assessed separately from an individual idea's viability.

## Spaces

| # | Space | Status | Latest report |
|---|-------|--------|---------------|
| 1 | [AI-based security for applications](spaces/ai-appsec/) | exploring | [2026-12-20 — Vet: PSIRT security-report intake gate](spaces/ai-appsec/reports/2026-12-20-vet-psirt-intake-gate.md) |
| 2 | [Physical AI](spaces/physical-ai/) | exploring | 2026-12-26 — [Scoring all eight ideas](research/2026-12-26-eight-idea-scoring.md) (cross-space); 2026-12-22 — [Manufacturing/operations gaps and plan](spaces/physical-ai/reports/services/2026-12-22-manufacturing-operations-gaps-and-plan.md); [Perception request comparison](spaces/physical-ai/reports/perception-sensing/2026-12-22-perception-request-comparison.md) / [hardware and integration](spaces/physical-ai/reports/perception-sensing/hardware-and-integration/2026-12-22-hardware-requirements-and-delivery.md) / [vision engineering and revalidation](spaces/physical-ai/reports/perception-sensing/hardware-and-integration/2026-12-22-machine-vision-engineering-and-revalidation.md); [Finance, lending and insurance](spaces/physical-ai/reports/finance/README.md): [financing, leasing and insurance](spaces/physical-ai/reports/finance/README.md), [collateral valuation and monitoring](spaces/physical-ai/reports/finance/2026-12-22-robotics-collateral-valuation-monitoring.md); [camera positioning deep dive](spaces/physical-ai/reports/2026-12-22-camera-positioning-deep-dive.md); [loss evidence deep dive](spaces/physical-ai/reports/2026-12-22-loss-evidence-deep-dive.md) |

### Archived

Archived 2026-12-16 ([D-002](DECISIONS.md)). Folders moved to `archive/` unchanged; research kept for reference.

| Space | Status | Latest report |
|-------|--------|---------------|
| [Dynamic software workflows](archive/dynamic-software-workflows/) | parked | [2026-12-16 — Android fork vs agent app](archive/dynamic-software-workflows/reports/2026-12-16-managed-android-fork-vs-agent-app.md) |
| [Data protection against AI-based cyber attacks](archive/ai-attack-data-protection/) | parked | [2026-12-16 — Data distance, validated](archive/ai-attack-data-protection/reports/2026-12-16-data-distance-domain-evaluation-validated.md) |
| [Interfaces for AI](archive/ai-interfaces/) | parked | [2026-12-16 — Beyond chat and screens, validated](archive/ai-interfaces/reports/2026-12-16-beyond-chat-and-screens-domain-evaluation-validated.md) |
| [IoT + smart homes](archive/iot-smart-homes/) | parked | [2026-12-16 — Smart home, validated](archive/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md) |
| [Audio AI](archive/audio-ai/) | parked | [2026-12-16 — Audio AI domain evaluation](archive/audio-ai/reports/2026-12-16-audio-ai-domain-evaluation.md) |

Status values: `not started` → `exploring` → `shortlisted` | `parked` | `rejected`.

These are portfolio statuses. Research stages such as problem discovery, testing and pilot are recorded separately. Domain evaluations are dated drafts with explicit evidence and limitations; no customer validation has been completed, and idea records remain unvetted.

The [robotics data folder](spaces/physical-ai/reports/robotics-data/README.md) groups a primer and a [living assumption map](spaces/physical-ai/assumptions/robotics-data.md) for quality assurance, labeling and targeted collection. Published context and reported synthetic results are separated from customer evidence; test planning is deferred. The [robotics services folder](spaces/physical-ai/reports/services/README.md) groups the lifecycle demand summary and links the original requests spreadsheet, including its reusable Sources directory. The [robotics services map](spaces/physical-ai/assumptions/robotics-services.md) separately covers readiness, financing and parts; the imported request corpus does not validate its offers.

IoT + smart homes and Physical AI have separate desk-research domain assessments, primitive/architecture deep dives and competitive landscapes dated 2026-12-15. The competitive landscapes and living idea records explain how the deeper competition changes the earlier recommendations. Coverage is systematic and representative, with residual gaps documented. Their opportunities remain unvetted; customer demand, founder fit and unit economics are not validated. The original 2026-12-14 smart-home report is preserved in the IoT space as a historical draft.

The upstream [2026-12-16 smart-home assessment](archive/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md), authored under the former combined scope, is preserved in the IoT space alongside the separate analyses. The other software and Audio AI spaces also include the new 2026-12-16 assessments shown above.

The newer problem reports draw on a [shared 100-source evidence corpus](research/README.md): 50 sources and 13 reported-problem groups per space. References include consulting/research guidance, named case accounts, forums, issue trackers and support/lifecycle notices. Resolved examples, vendor claims, source-access limits and independent-evidence limits are explicit; public problem evidence does not validate demand for a new product.

The [perception and sensing folder](spaces/physical-ai/reports/perception-sensing/README.md) adds a supplied 60-organization market map and a dated opportunity synthesis. It connects physical outcome verification with the existing data, maintenance and regression-acceptance research; differentiation, buyer demand and pricing remain unvalidated.

### Boundary between the two physical-world spaces

| Space | Organizing question | Examples |
| --- | --- | --- |
| [IoT + smart homes](archive/iot-smart-homes/) | How do connected devices sense, communicate and operate reliably? | Home/building automation, energy control, leak monitoring, commissioning and device operations |
| [Physical AI](spaces/physical-ai/) | How do learned systems perceive and interpret the physical world, and plan and perform physical tasks? | Robot manipulation, autonomous inspection, robot evaluation, deployment and intervention workflows; AI-interpreted sensing gadgets such as safety guards, expert-in-a-box sensors and care or pet monitors |

Home robots and, since 2026-12-16, AI-interpreted sensing gadgets belong in Physical AI. Connectivity, commissioning and home/building automation stay with the archived IoT + smart homes space. Shared topics such as edge inference, telemetry and safety are assigned by the buyer's workflow and cross-linked; they are not separate evidence of two markets.

## Layout

```
spaces/<slug>/
  README.md                         living overview, current assessment, candidates, report links
  research-prompt.md                deep-research prompt for Claude on the web, when used
  reports/YYYY-MM-DD-<topic>.md     dated research, domain evaluations, interviews and experiments
  ideas/<idea-slug>.md              living buyer/problem/product record and scorecard, when concrete
  assumptions/<topic>.md            optional living assumption map, evidence and test links
  sources/                         original material and source register, when needed
archive/<slug>/                     archived spaces, same layout as spaces/
templates/
  space-readme.md                   starting point for a new space
  report.md                         general research report
  domain-evaluation.md              domain potential, entry challenges, founder fit, opportunities
  idea-scorecard.md                 specific idea, evidence, confidence and next tests
  experiment.md                     hypothesis, method, thresholds and results
  assumption-map.md                 current claims, importance, evidence, conclusions and history
FRAMEWORK.md                         shared evaluation method and primary references
POTENTIAL-IDEAS.md                   running list of ideas the team thinks have real potential
VETTED-IDEAS.md                      desk-vetted ideas: queued for outreach or being reworked
DISCARDED-IDEAS.md                   catalogue of every idea considered and set aside, with stage and reason
DECISIONS.md                         approved decisions with evidence and revisit triggers
research/                            shared source registers and search provenance for cross-space studies, plus ideas outside the active spaces
```

## Workflow

1. Pick a space; set its status to `exploring` here and in its README. Record business ambition and founder constraints, leaving unknowns explicit.
2. Use `templates/domain-evaluation.md` for a dated domain assessment; use `templates/report.md` for supporting research. Identify concrete buyer/problem opportunities.
3. Link each report from the space README and update **Latest report** above. Keep originals and provenance under `sources/` when importing material.
4. When an idea has a specific buyer and workflow, create `ideas/<idea-slug>.md` from `templates/idea-scorecard.md`. Track assessment, evidence and confidence separately; unknowns stay unknown.
5. Use `templates/experiment.md` to test a critical assumption. Set thresholds before running it, save the dated result in `reports/`, and update the idea record with a link.
6. Compare evidence and propose the next action. Add shortlist / park / reject calls to `DECISIONS.md` only after the user's approval.

New space: copy `templates/space-readme.md` to `spaces/<slug>/README.md`, create `spaces/<slug>/reports/`, add a row above. Add `ideas/` and `sources/` when there is content for them.

Archive a space: `git mv spaces/<slug> archive/<slug>`, set its status to `parked`, move its row to **Archived** and fix cross-space links.
