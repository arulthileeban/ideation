# Physical AI

> Original prompt: "Smart Homes/IoT/Physical AI". Separated from [IoT + smart homes](../iot-smart-homes/) at the user's request on 2026-12-15.

**Status:** exploring

## Working documents

Additional Physical AI and robotics material is being consolidated here:

- [Physical AI + robotics notes (Google Docs)](https://docs.google.com/document/d/1xSGjObplg0RqTjNMSiwg4Q8TSyeR3lgIT9PbacrvL00/edit?tab=t.0)
- [Physical AI + robotics spreadsheet (Google Sheets)](https://docs.google.com/spreadsheets/d/1HFNSJhTYCVmszfInZIzX1CcxlUzVP6ErLp8_U4Kq8mo/edit?gid=0#gid=0)

## Assessments

- **Method:** [Shared evaluation framework](../../FRAMEWORK.md)
- **Latest domain assessment:** [2026-12-15 — Domain evaluation](reports/2026-12-15-domain-evaluation.md) (draft; desk research)
- **Latest research synthesis:** [2026-12-15 — Five-pass review](reports/2026-12-15-five-pass-synthesis.md), with [16 primitives](reports/2026-12-15-primitives-and-architecture.md) and [34 core competitive profiles](reports/2026-12-15-competitive-landscape.md) plus five adjacent-sector contexts
- **Latest problem evidence:** [2026-12-15 — Existing problems and evidence](reports/2026-12-15-existing-problems-and-evidence.md) — 50 linked sources and 13 reported-problem groups, with [shared search/source provenance](../../research/README.md)
- **Idea records:** [Manipulation regression acceptance](ideas/manipulation-regression-acceptance.md) (unvetted; all viability dimensions unknown)
- **Research stage:** unvetted opportunities; customer discovery and pilots have not been run
- **Founder ambition, constraints and fit:** unknown

## Thesis

**Working hypothesis:** Search around a recurring physical task and the cost of deploying it reliably. Robot learning may create opportunities in evaluation, data and operations, but a useful product must improve completed work, intervention burden or engineering time. See the [domain assessment](reports/2026-12-15-domain-evaluation.md) for capability evidence and its limits.

**Updated interpretation:** The [deeper competitor review](reports/2026-12-15-five-pass-synthesis.md) finds direct overlap with generic incident-to-regression tooling. The earlier acceptance idea remains a conditional discovery route; a task-specific unmet requirement, physical trial access and an advantage beyond configured existing tools must be established.

## Scope

- **In:** Industrial and service robotics; manipulation; autonomous inspection and navigation; home robots; robot learning; demonstration data; simulation; evaluation; teleoperation; deployment and fleet operations.
- **Out:** Connected sensors, home assistants, device commissioning and home/building automation; those belong in [IoT + smart homes](../iot-smart-homes/).
- **Overlaps with:** [IoT + smart homes](../iot-smart-homes/) (edge inference, telemetry and device operations); [Audio AI](../audio-ai/) (robot speech and acoustic perception); [Interfaces for AI](../ai-interfaces/) (operator control and human intervention).

A home robot belongs here because the task involves perception and physical action. Its thermostat or lighting integrations can be researched in the IoT space when those are the buyer's problem.

## Initial angles (unvetted)

- Turning robot failure and intervention logs into regression tests
- Deployment acceptance and repeatable site/task evaluation
- Demonstration and exception-data workflows for a narrow task
- Operations tools for one service-robot fleet and its human supervisors
- Narrow autonomous inspection where an operator can quantify the present cost

## Key questions

- Which task has paid repeat use, and what is still a demo, pilot or announced deployment?
- What are task success, recovery rate, intervention minutes and cost per completed job?
- Who owns the failure workflow and can approve access to synchronized data?
- Why would an OEM or operator buy rather than use internal tools, open source or an existing platform?
- How much integration and on-site labor does each customer require?
- What evidence would justify a software product, a service business or a new hardware platform?

## Candidate ideas

All candidates remain hypotheses. The dated assessment compares buyer workflows, competition, delivery costs and conditions that would rule them out; it does not approve a portfolio choice.

| Idea / angle | Proposed buyer and workflow | Record / research stage |
| --- | --- | --- |
| Manipulation regression acceptance | Head of autonomy/engineering; evaluating whether a policy update regresses known items or configurations | [Living scorecard](ideas/manipulation-regression-acceptance.md); unvetted, generic product insufficiently differentiated |
| Material-handling exception diagnosis | OEM support/operations lead; investigating recurring stops | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |
| Repeated-cell commissioning evidence | Integrator delivery director; preparing comparable cell acceptance and sign-off | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |
| Inspection-to-maintenance workflow | Plant reliability manager; turning robot inspection evidence into reviewed work orders | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |

## Reports

- [2026-12-16 — Smart-home and home-robotics context](../iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md) (draft; upstream assessment under the former combined scope, retained in IoT + smart homes)
- [2026-12-15 — Existing problems and evidence](reports/2026-12-15-existing-problems-and-evidence.md) (draft; consulting guides, deployment cases, forums/issues and support evidence; separates historical fixes and current constraints)
- [2026-12-15 — Five-pass research synthesis](reports/2026-12-15-five-pass-synthesis.md) (draft; start here for changed conclusions, iteration record and residual gaps)
- [2026-12-15 — Primitives and architecture](reports/2026-12-15-primitives-and-architecture.md) (draft; execution/learning loops, interfaces, readiness, tests, rights and build/buy tradeoffs)
- [2026-12-15 — Competitive landscape](reports/2026-12-15-competitive-landscape.md) (draft; direct tools, open enablers, integrated platforms and task-delivery alternatives)
- [2026-12-15 — Domain evaluation](reports/2026-12-15-domain-evaluation.md) (draft; initial domain screen and proposed discovery tests)

The [historical smart-home report](../iot-smart-homes/reports/2026-12-14-why-no-smart-home-comeback.md) belongs to the IoT space and is retained as context, not as verified evidence for robotics readiness. See the [current research brief](research-prompt.md).

## Next action

Follow the [synthesis's revised investigation](reports/2026-12-15-five-pass-synthesis.md): reconstruct a release decision with a deployed robotics team and its existing test stack. Establish a consequential requirement the configured alternatives cannot meet economically before testing a new product. Founder access and available resources remain open inputs.

Use the [problem report's discovery tracks](reports/2026-12-15-existing-problems-and-evidence.md) to examine a release, support incident or repeated deployment with its actual evidence and responsible team. Public examples do not establish the target buyer's remaining cost or willingness to pay.
