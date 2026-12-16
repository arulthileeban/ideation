# IoT + smart homes

> Original prompt: "Smart Homes/IoT/Physical AI". Separated into IoT + smart homes and [Physical AI](../physical-ai/) at the user's request on 2026-12-15.

**Status:** exploring

## Assessments

- **Method:** [Shared evaluation framework](../../FRAMEWORK.md)
- **Latest domain assessment:** [2026-12-16 — Smart-home assessment, validated](reports/2026-12-16-smart-home-domain-evaluation-validated.md) (draft; upstream report authored under the former combined scope)
- **Latest research synthesis:** [2026-12-15 — Five-pass review](reports/2026-12-15-five-pass-synthesis.md), with [18 primitives](reports/2026-12-15-primitives-and-architecture.md) and a [competitive landscape](reports/2026-12-15-competitive-landscape.md)
- **Latest problem evidence:** [2026-12-15 — Existing problems and evidence](reports/2026-12-15-existing-problems-and-evidence.md) — 50 linked sources and 13 reported-problem groups, with [shared search/source provenance](../../research/README.md)
- **Idea records:** [Connected-equipment support diagnosis](ideas/connected-equipment-support-diagnosis.md) (unvetted; all viability dimensions unknown)
- **Research stage:** unvetted opportunities; customer discovery and pilots have not been run
- **Founder ambition, constraints and fit:** unknown

## Thesis

**Working hypothesis:** Search for a buyer who pays to install, maintain or operate connected devices and can measure the cost of failures. AI may help diagnose incidents and coordinate work, but the product must also handle device access, reliability and service costs. See the [domain assessment](reports/2026-12-15-domain-evaluation.md) for evidence and competing explanations.

**Updated interpretation:** The [deeper competitor review](reports/2026-12-15-five-pass-synthesis.md) weakens generic support diagnosis and commissioning as differentiated products. Treat the earlier suggestions as conditional discovery routes: first establish an incremental requirement beyond the buyer's configured device, installer and service systems.

## Scope

- **In:** Connected sensors and actuators; home/building automation; commissioning and interoperability; Matter/Thread; edge inference; device fleet support; property operations; energy management; ambient monitoring.
- **Out:** Learned robotic manipulation, navigation and autonomous physical task execution; those belong in [Physical AI](../physical-ai/), including home robots.
- **Overlaps with:** [Physical AI](../physical-ai/) (edge compute, telemetry and deployment); [Audio AI](../audio-ai/) (voice control and ambient sensing); [Interfaces for AI](../ai-interfaces/) (human control and permissions).

Shared technology is assigned by the buyer and workflow. A connected leak sensor and maintenance work order are IoT; a robot that finds and repairs a leak is Physical AI.

## Initial angles (unvetted)

- Installation and commissioning evidence that reduces repeat visits
- Device-support triage tied to a specific fleet and support process
- Leak detection linked to a property operator's response workflow
- Home/building energy operations with a clearly identified payer
- Monitoring that produces useful actions within a care operator's existing workflow

## Key questions

- Which failure generates a recent ticket, repeat visit, loss or other measurable expense?
- Who buys: the device manufacturer, installer, operator, utility, insurer or resident?
- Can the buyer grant access to logs, device state and the workflow system?
- What do existing controllers, fleet platforms, integrators and support staff already solve?
- Can a narrow product deliver value after installation, hardware, support and channel costs?
- Which actions need deterministic control or human review, and where does AI help?

## Candidate ideas

All candidates remain hypotheses. The dated assessment compares buyer workflows, alternatives, economics assumptions and conditions that would rule them out; it does not approve a portfolio choice.

| Idea / angle | Proposed buyer and workflow | Record / research stage |
| --- | --- | --- |
| Connected-equipment support diagnosis | Small OEM head of support; turning a ticket and device history into a reviewed diagnostic packet | [Living scorecard](ideas/connected-equipment-support-diagnosis.md); unvetted, conditional on a gap beyond configured incumbents |
| Multifamily leak-response operations | Property operations/risk leader; alert routing, response escalation and repair closeout | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |
| Commissioning and handover assurance | Installation company owner; verifying one supported device package before handover | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |
| DER participation assurance | Battery installer or program operator; enrollment, connectivity and payment exceptions | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |

## Reports

- [2026-12-16 — Smart homes and physical AI: validated domain evaluation](reports/2026-12-16-smart-home-domain-evaluation-validated.md) (draft; upstream assessment preserved unchanged from the former combined space)
- [2026-12-15 — Existing problems and evidence](reports/2026-12-15-existing-problems-and-evidence.md) (draft; consulting guides, cases, forums/issues and support notices; distinguishes reported, mitigated and unverified needs)
- [2026-12-15 — Five-pass research synthesis](reports/2026-12-15-five-pass-synthesis.md) (draft; start here for changed conclusions, iteration record and residual gaps)
- [2026-12-15 — Primitives and architecture](reports/2026-12-15-primitives-and-architecture.md) (draft; interfaces, readiness, protocols, lifecycle, failure tests and build/buy tradeoffs)
- [2026-12-15 — Competitive landscape](reports/2026-12-15-competitive-landscape.md) (draft; 35 representative offerings, access/commercial models, direct substitutes and evidence limits)
- [2026-12-15 — Domain evaluation](reports/2026-12-15-domain-evaluation.md) (draft; initial domain screen and proposed discovery tests)
- [2026-12-14 — Smart homes after LLMs: why there was no comeback, and where a startup can still win](reports/2026-12-14-why-no-smart-home-comeback.md) (historical draft; preserved unchanged from the combined space, with its [original prompt](sources/2026-12-14-original-combined-research-prompt.md))

The historical draft contains claims requiring qualification and correction. Use the new assessment's dated evidence and limitations for current conclusions. See [source provenance](sources/README.md) and the [current research brief](research-prompt.md).

## Next action

Follow the [synthesis's revised investigation](reports/2026-12-15-five-pass-synthesis.md): reconstruct recent incidents with one buyer type and compare the best applicable configured incumbent before proposing a new product. Establish usable evidence, an incremental requirement and retained economic value. Founder access and available resources remain open inputs.

Use the [problem report's discovery tracks](reports/2026-12-15-existing-problems-and-evidence.md) to choose a concrete incident workflow to observe. Its public examples are evidence for questions to ask, not proof the same issue remains unresolved for the next buyer.
