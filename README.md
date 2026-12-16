# ideation

Exploring problem spaces for a startup. Each space gets an overview and dated research reports; concrete ideas get their own current records.

The shared process is **domain → buyer/problem → specific idea → experiment → evidence → decision**. See [FRAMEWORK.md](FRAMEWORK.md) for the source-backed method, scoring rules and evidence standards. Domain potential, difficulty of entry and founder fit are assessed separately from an individual idea's viability.

## Spaces

| # | Space | Status | Latest report |
|---|-------|--------|---------------|
| 1 | [Dynamic software workflows](spaces/dynamic-software-workflows/) | exploring | [2026-12-16 — Android fork vs agent app](spaces/dynamic-software-workflows/reports/2026-12-16-managed-android-fork-vs-agent-app.md) |
| 2 | [Data protection against AI-based cyber attacks](spaces/ai-attack-data-protection/) | exploring | [2026-12-16 — Data distance, validated](spaces/ai-attack-data-protection/reports/2026-12-16-data-distance-domain-evaluation-validated.md) |
| 3 | [AI-based security for applications](spaces/ai-appsec/) | exploring | [2026-12-16 — Post-AI appsec, validated](spaces/ai-appsec/reports/2026-12-16-post-ai-appsec-domain-evaluation-validated.md) |
| 4 | [Interfaces for AI](spaces/ai-interfaces/) | exploring | [2026-12-16 — Beyond chat and screens, validated](spaces/ai-interfaces/reports/2026-12-16-beyond-chat-and-screens-domain-evaluation-validated.md) |
| 5 | [IoT + smart homes](spaces/iot-smart-homes/) | exploring | [2026-12-16 — Smart home, validated](spaces/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md) |
| 6 | [Physical AI](spaces/physical-ai/) | exploring | [2026-12-15 — Existing problems and evidence](spaces/physical-ai/reports/2026-12-15-existing-problems-and-evidence.md) |
| 7 | [Audio AI](spaces/audio-ai/) | exploring | [2026-12-16 — Audio AI domain evaluation](spaces/audio-ai/reports/2026-12-16-audio-ai-domain-evaluation.md) |

Status values: `not started` → `exploring` → `shortlisted` | `parked` | `rejected`.

These are portfolio statuses. Research stages such as problem discovery, testing and pilot are recorded separately. Domain evaluations are dated drafts with explicit evidence and limitations; no customer validation has been completed, and idea records remain unvetted.

IoT + smart homes and Physical AI have separate desk-research domain assessments, primitive/architecture deep dives, competitive landscapes and research syntheses dated 2026-12-15. Read each synthesis first for the review record and how the deeper competition changes the earlier recommendations. Coverage is systematic and representative, with residual gaps documented. Their opportunities remain unvetted; customer demand, founder fit and unit economics are not validated. The original 2026-12-14 smart-home report is preserved in the IoT space as a historical draft.

The upstream [2026-12-16 smart-home assessment](spaces/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md), authored under the former combined scope, is preserved in the IoT space alongside the separate analyses. The other software and Audio AI spaces also include the new 2026-12-16 assessments shown above.

The newer problem reports draw on a [shared 100-source evidence corpus](research/README.md): 50 sources and 13 reported-problem groups per space. References include consulting/research guidance, named case accounts, forums, issue trackers and support/lifecycle notices. Resolved examples, vendor claims, source-access limits and independent-evidence limits are explicit; public problem evidence does not validate demand for a new product.

### Boundary between the two physical-world spaces

| Space | Organizing question | Examples |
| --- | --- | --- |
| [IoT + smart homes](spaces/iot-smart-homes/) | How do connected devices sense, communicate and operate reliably? | Home/building automation, energy control, leak monitoring, commissioning and device operations |
| [Physical AI](spaces/physical-ai/) | How do learned systems perceive, plan and perform physical tasks? | Robot manipulation, autonomous inspection, robot evaluation, deployment and intervention workflows |

Home robots belong in Physical AI. Sensor networks and home assistants belong in IoT + smart homes. Shared topics such as edge inference, telemetry and safety are assigned by the buyer's workflow and cross-linked; they are not separate evidence of two markets.

## Layout

```
spaces/<slug>/
  README.md                         living overview, current assessment, candidates, report links
  research-prompt.md                deep-research prompt for Claude on the web, when used
  reports/YYYY-MM-DD-<topic>.md     dated research, domain evaluations, interviews and experiments
  ideas/<idea-slug>.md              living buyer/problem/product record and scorecard, when concrete
  sources/                         original material and source register, when needed
templates/
  space-readme.md                   starting point for a new space
  report.md                         general research report
  domain-evaluation.md              domain potential, entry challenges, founder fit, opportunities
  idea-scorecard.md                 specific idea, evidence, confidence and next tests
  experiment.md                     hypothesis, method, thresholds and results
FRAMEWORK.md                         shared evaluation method and primary references
DECISIONS.md                         approved decisions with evidence and revisit triggers
research/                            shared source registers and search provenance for cross-space studies
```

## Workflow

1. Pick a space; set its status to `exploring` here and in its README. Record business ambition and founder constraints, leaving unknowns explicit.
2. Use `templates/domain-evaluation.md` for a dated domain assessment; use `templates/report.md` for supporting research. Identify concrete buyer/problem opportunities.
3. Link each report from the space README and update **Latest report** above. Keep originals and provenance under `sources/` when importing material.
4. When an idea has a specific buyer and workflow, create `ideas/<idea-slug>.md` from `templates/idea-scorecard.md`. Track assessment, evidence and confidence separately; unknowns stay unknown.
5. Use `templates/experiment.md` to test a critical assumption. Set thresholds before running it, save the dated result in `reports/`, and update the idea record with a link.
6. Compare evidence and propose the next action. Add shortlist / park / reject calls to `DECISIONS.md` only after the user's approval.

New space: copy `templates/space-readme.md` to `spaces/<slug>/README.md`, create `spaces/<slug>/reports/`, add a row above. Add `ideas/` and `sources/` when there is content for them.
