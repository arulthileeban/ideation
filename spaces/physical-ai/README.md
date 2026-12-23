# Physical AI

> Original prompt: "Smart Homes/IoT/Physical AI". Separated from [IoT + smart homes](../../archive/iot-smart-homes/) at the user's request on 2026-12-15.

**Status:** exploring

## Working documents

Additional Physical AI and robotics material is being consolidated here:

- [Physical AI + robotics notes (Google Docs)](https://docs.google.com/document/d/1xSGjObplg0RqTjNMSiwg4Q8TSyeR3lgIT9PbacrvL00/edit?tab=t.0)
- [Physical AI + robotics spreadsheet (Google Sheets)](https://docs.google.com/spreadsheets/d/1HFNSJhTYCVmszfInZIzX1CcxlUzVP6ErLp8_U4Kq8mo/edit?gid=0#gid=0)
- [Robotics data folder and primer](reports/robotics-data/README.md): quality assurance, labeling and targeted collection, with a [current assumption map](assumptions/robotics-data.md); test planning deferred.
- [Robotics services and lifecycle demand](reports/services/README.md): summary of supplied service requests, with the [original spreadsheet](sources/2026-12-21-robotics-lifecycle-requests/Robotics_Lifecycle_Requests.xlsx), including its reusable Sources directory; historical opportunity statuses, unvalidated startup hypotheses.
- [Perception and sensing](reports/perception-sensing/README.md): proposed physical outcome verification, MVP and buyer criteria; supplied [60-organization market map](sources/2026-12-22-perception-sensing/market-map.md), preserved originals and selected primary-source checks; differentiation and demand unvalidated.

## Assessments

- **Method:** [Shared evaluation framework](../../FRAMEWORK.md)
- **Current assumption maps:** [Robotics data](assumptions/robotics-data.md) (quality, labeling and collection) and [robotics services](assumptions/robotics-services.md) (readiness, financing and parts); distinct offers, all untested
- **Latest domain assessment:** [2026-12-15 — Domain evaluation](reports/2026-12-15-domain-evaluation.md) (draft; desk research)
- **Technical and competitive research:** [16 primitives](reports/2026-12-15-primitives-and-architecture.md) and [34 core competitive profiles](reports/2026-12-15-competitive-landscape.md) plus five adjacent-sector contexts, dated 2026-12-15
- **Latest problem evidence:** [2026-12-15 — Existing problems and evidence](reports/2026-12-15-existing-problems-and-evidence.md) — 50 linked sources and 13 reported-problem groups, with [shared search/source provenance](../../research/README.md)
- **Idea records:** [Manipulation regression acceptance](ideas/manipulation-regression-acceptance.md) (unvetted; all viability dimensions unknown)
- **Research stage:** unvetted opportunities; customer discovery and pilots have not been run
- **Founder ambition, constraints and fit:** unknown

## Thesis

**Working hypothesis:** Search around a recurring physical task and the cost of deploying it reliably. Robot learning may create opportunities in evaluation, data and operations, but a useful product must improve completed work, intervention burden or engineering time. See the [domain assessment](reports/2026-12-15-domain-evaluation.md) for capability evidence and its limits.

**Updated interpretation:** The [deeper competitor review](reports/2026-12-15-competitive-landscape.md) finds direct overlap with generic incident-to-regression tooling. The earlier acceptance idea remains a conditional discovery route; a task-specific unmet requirement, physical trial access and an advantage beyond configured existing tools must be established.

## Scope

- **In:** Industrial and service robotics; manipulation; autonomous inspection and navigation; home robots; robot learning; demonstration data; simulation; evaluation; teleoperation; deployment and fleet operations. Since 2026-12-16, also AI-interpreted sensing gadgets for consumer and business buyers: devices and retrofits that perceive the physical world and interpret it for a person or payer, even if they never act (for example expert-in-a-box sensors, appliance and meter readers, safety guards, care and pet monitors).
- **Out:** Connectivity, protocols, hubs, device commissioning and home/building automation rules; those stay with the archived [IoT + smart homes](../../archive/iot-smart-homes/) space.
- **Overlaps with:** [IoT + smart homes](../../archive/iot-smart-homes/) (edge inference, telemetry and device operations); [Audio AI](../../archive/audio-ai/) (robot speech and acoustic perception); [Interfaces for AI](../../archive/ai-interfaces/) (operator control and human intervention).

A home robot belongs here because the task involves perception and physical action. A sensing gadget belongs here when its value is interpreting the physical world (scope widened at the user's request on 2026-12-16). Thermostat or lighting integrations, networks and automation rules stay with the IoT space.

## Initial angles (unvetted)

- Turning robot failure and intervention logs into regression tests
- Deployment acceptance and repeatable site/task evaluation
- Demonstration and exception-data workflows for a narrow task
- Operations tools for one service-robot fleet and its human supervisors
- Narrow autonomous inspection where an operator can quantify the present cost
- AI-interpreted sensing gadgets paid for by the party that loses money (insurers, care payers); see the [2026-12-16 ideation report](reports/2026-12-16-what-the-gadget-scan-missed.md)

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
| Independent perception outcome verification | OEM/RaaS engineering and operations leads; reconciling physical outcomes with robot reports before a release or remediation decision | [Perception and sensing synthesis](reports/perception-sensing/2026-12-22-perception-sensing-opportunity-summary.md); overlaps regression acceptance and data labels; unvetted, no missing requirement or budget established |
| Material-handling exception diagnosis | OEM support/operations lead; investigating recurring stops | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |
| Repeated-cell commissioning evidence | Integrator delivery director; preparing comparable cell acceptance and sign-off | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |
| Independent robot-data QA | Data operations / batch-acceptance lead; reviewing a delivery or supplier decision beyond existing checks | [Primer and assumption map](reports/robotics-data/README.md); unvetted, access and incremental value unknown |
| Outcome and event labeling | Robot-learning / evaluation lead; correcting outcomes, assistance and event times before a run | [Assumption map](assumptions/robotics-data.md#outcome-and-event-labeling); unvetted, observability and paid demand unknown |
| Targeted robot-data collection | Learning / data acquisition lead; filling a specific archive gap before a scheduled experiment | [Assumption map](assumptions/robotics-data.md#targeted-collection); unvetted, setup and capture purchases are distinct assumptions |
| Inspection-to-maintenance workflow | Plant reliability manager; turning robot inspection evidence into reviewed work orders | [Domain assessment](reports/2026-12-15-domain-evaluation.md#buyerproblem-opportunities); unvetted |

## Reports

Finance research is grouped in [reports/finance/](reports/finance/README.md).
Robotics data research is grouped in [reports/robotics-data/](reports/robotics-data/README.md).
Robotics services and lifecycle demand are grouped in [reports/services/](reports/services/README.md).
Perception and sensing research is grouped in [reports/perception-sensing/](reports/perception-sensing/README.md).

- [2026-12-22 — Perception and sensing: opportunities, MVP and ideal customers](reports/perception-sensing/2026-12-22-perception-sensing-opportunity-summary.md) (draft; imported request context and 60-organization market map, selected primary-source checks, proposed outcome-verification wedge and buyer criteria; no customer validation; [originals and provenance](sources/2026-12-22-perception-sensing/README.md))
- [2026-12-22 — Loss evidence layer (idea 1): deep dive](reports/2026-12-22-loss-evidence-deep-dive.md) (draft; change and test before building. Existing sensors cover few water claims; slip-and-fall has better evidence of need but a crowded field; sell a preserved record, not a verdict, to operators that carry their own losses. Includes a 12-call plan with go/stop rules. [Notes](sources/2026-12-22-loss-evidence-deep-dive-notes/))
- [2026-12-21 — Robotics lifecycle service requests](reports/services/2026-12-21-robotics-lifecycle-service-requests.md) (draft; imported 270-record, 15-stage demand map and 109-source directory; separates application projects, repeatable services and software hypotheses; preserves the revised site-readiness assessment; [spreadsheet and discussion](sources/2026-12-21-robotics-lifecycle-requests/README.md); December 18 statuses not revalidated)
- [2026-12-21 — Robotics data primer](reports/robotics-data/2026-12-21-robotics-data-primer.md) (draft; vocabulary, buyer workflows, quality dimensions, alternatives and contribution economics; [living map](assumptions/robotics-data.md) separates 30 imported hypothesis families into 32 claims plus an expansion hypothesis; nine context cards kept separate; [supplied originals](sources/2026-12-21-robotics-data-assumption-maps/README.md))
- [2026-12-21 — Robotics assumption maps: review and integration](reports/2026-12-21-robotics-assumption-map-review.md) (draft; improves the supplied three maps, separates the offers and tracks 30 untested hypotheses in a [living register](assumptions/robotics-services.md); three initial test cards, not run; connects the finance/readiness reports included in this change set; [supplied originals](sources/2026-12-21-robotics-assumption-maps/README.md))
- [2026-12-20 — Water and leak loss: expansion](reports/2026-12-20-water-loss-expansion.md) (draft; Gemini pick #2. It expands about 3–4× (estimate) toward the insurer as payer: a cause-and-onset verdict, subrogation evidence and device-conditioned cover. Prevention is crowded, and no one sells the full loop to operators; Crawford and LeakBot run it with people, through insurers. Fits idea 1 as its first peril; shutoff and hubs stay with D-002. [Notes](sources/2026-12-20-water-loss-expansion-notes/))
- [2026-12-20 — Gemini's top 10 from the discarded ideas](reports/2026-12-20-gemini-top10-discarded.md) (draft; outside-model second opinion on [DISCARDED-IDEAS.md](../../DISCARDED-IDEAS.md); five picks sit in spaces parked by D-002, five are open in active spaces and unvetted; seven were never killed on evidence; [raw output](sources/2026-12-20-gemini-top10-discarded-notes/gemini-output.md))
- [2026-12-20 — Decision-model hunt (rounds 1–3)](reports/2026-12-20-decision-hunt.md) (draft; three rounds of hunters and 13 vettings for a problem that has long needed a cheap typed decision model; one survivor with conditions (consumer product-safety incident register, outside D-003, small); all Physical AI candidates failed; [hunt notes](sources/2026-12-20-decision-hunt-notes/README.md))
- [2026-12-20 — Vet: aircraft-contact verdict (ramp)](reports/2026-12-20-vet-aircraft-contact-verdict.md) (draft; round 3; does not survive: enhanced GSE records contact by standard (AHM 913), Samsara puts impact video before reviewers, light contact is perception; [notes](sources/2026-12-20-vet-aircraft-contact-verdict-notes/notes.md))
- [2026-12-20 — Vet: cabin fume-event gate](reports/2026-12-20-vet-cabin-fume-event-gate.md) (draft; round 3; does not survive: mostly a rule, source needs a diagnosis the records lack (about 5% definitive), repeat-defect clustering already shipped; [notes](sources/2026-12-20-vet-cabin-fume-event-gate-notes/notes.md))
- [2026-12-20 — Vet: wind and BESS availability verdict](reports/2026-12-20-vet-availability-verdict.md) (draft; round 3; does not survive: per-event categorisation is a fixed code table, owners already buy recalculation, no OEM will name a third-party classifier; [notes](sources/2026-12-20-vet-availability-verdict-notes/notes.md))
- [2026-12-20 — Vet: warranty supplier-responsibility verdict](reports/2026-12-20-vet-warranty-responsibility-verdict.md) (draft; round 3; does not survive: the contract, not claim evidence, sets the supplier's bill; supplier records lack narratives; Axion already serves suppliers; outside D-003; [notes](sources/2026-12-20-vet-warranty-responsibility-verdict-notes/notes.md))
- [2026-12-20 — Vet: Awaab's Law awareness gate](reports/2026-12-20-vet-awaabs-law-awareness-gate.md) (draft; round 2; does not survive: misses come mostly via tenant contacts already triaged, Wordnerds and Mobysoft already read free text; outside D-003; [notes](sources/2026-12-20-vet-awaabs-law-awareness-gate-notes/notes.md))
- [2026-12-20 — Vet: ADAS/ADS crash-notice gate](reports/2026-12-20-vet-adas-crash-notice-gate.md) (draft; round 2; does not survive: 91% of Level 2 crash reports come from telematics, about 64 text-only reports a year outside Tesla, makers already screen claims for TREAD; [notes](sources/2026-12-20-vet-adas-crash-notice-gate-notes/notes.md))
- [2026-12-20 — Vet: construction notice-trigger gate](reports/2026-12-20-vet-construction-notice-gate.md) (draft; round 2; does not survive as pitched: Trimble's Document Crunch already sits inside Procore records; outside D-003; [notes](sources/2026-12-20-vet-construction-notice-gate-notes/notes.md))
- [2026-12-20 — Vet: claim notes to underwriting referral](reports/2026-12-20-vet-claim-notes-underwriting-referral.md) (draft; round 2; does not survive: no loss figure, few claims reveal unknown conditions, Federato closes the loop; separate from idea 1; outside D-003; [notes](sources/2026-12-20-vet-claim-notes-underwriting-referral-notes/notes.md))
- [2026-12-20 — Red team: product-safety incident gate](reports/2026-12-20-redteam-product-safety-incident-gate.md) (draft; no fatal flaw found; survives with conditions; sharpest version is a reviewed register for US durable-goods brands of US$50M–1B over own-site reviews and retailer notices; small ceiling; outside D-003; [notes](sources/2026-12-20-redteam-product-safety-incident-gate-notes/notes.md))
- [2026-12-20 — Vet: product-safety incident gate](reports/2026-12-20-vet-product-safety-incident-gate.md) (draft; round 1; survives weakly, add reshaped (opinion), pending a DECISIONS.md scope entry; [notes](sources/2026-12-20-vet-product-safety-incident-gate-notes/notes.md))
- [2026-12-20 — Vet: medical-device complaint gate](reports/2026-12-20-vet-device-complaint-gate.md) (draft; round 1; does not survive as proposed: ComplianceQuest, TrackWise AI and integrators claim the decision; [notes](sources/2026-12-20-vet-device-complaint-gate-notes/notes.md))
- [2026-12-20 — Vet: Medicare Advantage grievance gate](reports/2026-12-20-vet-ma-grievance-gate.md) (draft; round 1; does not survive: Orvera and others market 100% call screening, penalties are small; [notes](sources/2026-12-20-vet-ma-grievance-gate-notes/notes.md))
- [2026-12-20 — Vet: replacement-in-kind (MOC) gate](reports/2026-12-20-vet-replacement-in-kind-gate.md) (draft; round 1; does not survive as pitched: no duty to prove in-kind, costly cases are physical mix-ups; [notes](sources/2026-12-20-vet-replacement-in-kind-gate-notes/notes.md))
- [2026-12-20 — Vet: customs pre-entry gate](reports/2026-12-20-vet-customs-pre-entry-gate.md) (draft; idea vetting of Gemini pick 3; does not survive: incumbents already audit entries before filing, checks are rules or need knowledge a small model lacks, about 2,949 trade penalties against 36M entries; outside D-002/D-003 scope; [notes](sources/2026-12-20-vet-customs-pre-entry-gate-notes/notes.md))
- [2026-12-20 — Vet: FSMA 204 certificate triage](reports/2026-12-20-vet-fsma-coa-triage.md) (draft; idea vetting of Gemini pick 2; does not survive: TraceGains and Waystation already read certificates against specs on hosted models, the check is a rule once values are extracted, the cited warning letter was not found and the 2028 extension is only proposed; [notes](sources/2026-12-20-vet-fsma-coa-triage-notes/notes.md))
- [2026-12-20 — Vet: aviation MEL deferral triage](reports/2026-12-20-vet-aviation-mel-triage.md) (draft; idea vetting of Gemini pick 15; does not survive: Zymbly (YC W26) went live at JetBlue on 2026-12-10, procedures and extension authority are written rules, costly errors come from fault diagnosis; [notes](sources/2026-12-20-vet-aviation-mel-triage-notes/notes.md))
- [2026-12-20 — Vet: maritime PSC readiness](reports/2026-12-20-vet-maritime-psc-readiness.md) (draft; idea vetting of Gemini pick 16; does not survive: detentions come from equipment failing on test, not text logs; Kaiko/RISK4SEA already ship offline PSC checklists; the "+70%" rise is a pandemic-baseline artefact; [notes](sources/2026-12-20-vet-maritime-psc-readiness-notes/notes.md))
- [2026-12-20 — Gemini Kev opportunities](reports/2026-12-20-gemini-kev-opportunities.md) (draft; imported Gemini Deep Research second opinion; 18 ranked Kev opportunities, almost all document judgment in regulated workflows rather than sensor verdicts; only four are physical-adjacent and one fits AI AppSec; incumbent checks thin; flags a Kev coverage figure conflict; [raw output](sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md))
- [2026-12-19 — Vet: remote-site dispatch box](reports/2026-12-19-vet-remote-site-dispatch-box.md) (draft; idea vetting of top pick C2; does not survive: a verdict made during a comms outage cannot reach the off-site dispatcher, loggers backfill the cloud afterwards, and existing rules already rank comms-loss alerts; [notes](sources/2026-12-19-vet-remote-site-dispatch-box-notes/notes.md))
- [2026-12-19 — Vet: memory-care exit-risk verdict](reports/2026-12-19-vet-memory-care-exit-risk.md) (draft; idea vetting of top pick E2; does not survive: elopements stem from missing, broken or disabled alarms and thin staffing, in-room cameras are not banned, and the "1,100 homes" figure covers nursing homes only; [notes](sources/2026-12-19-vet-memory-care-exit-risk-notes/notes.md))
- [2026-12-19 — Vet: air-gapped OT alert triage](reports/2026-12-19-vet-air-gapped-ot-triage.md) (draft; idea vetting of top pick I3, cross-space with AI AppSec; does not survive as pitched: diodes pass alerts outward, and Tenable, Darktrace/OT, Seceon, iOT365 and Crogl already sell on-site AI triage; Dragos, Nozomi and Claroty air-gap support unconfirmed; [notes](sources/2026-12-19-vet-air-gapped-ot-triage-notes/notes.md))
- [2026-12-19 — Vet: regulated alarm-review verdict](reports/2026-12-19-vet-regulated-alarm-review-verdict.md) (draft; idea vetting of candidate 1 from the decision model scan; does not survive as pitched: the monthly pipeline alarm review is narrow and mostly rule-based, Emerson already sells an on-premises LLM nuisance-alarm agent, and GMP and OT extensions have incumbents that shipped AI in 2026; [notes](sources/2026-12-19-vet-regulated-alarm-review-verdict-notes/notes.md))
- [2026-12-19 — Vet: room-violation verdict](reports/2026-12-19-vet-room-violation-verdict.md) (draft; idea vetting of candidate 2; does not survive: FreshAir, Rest (ex-NoiseAware), Wynd and Minut already sell sensor evidence that wins hotel fee disputes without audio; suggests folding only the signed-record piece into idea 1; [notes](sources/2026-12-19-vet-room-violation-verdict-notes/notes.md))
- [2026-12-19 — Vet: robot ask-for-help arbiter](reports/2026-12-19-vet-robot-help-arbiter.md) (draft; idea vetting of candidate 3; does not survive: the help trigger lives inside each autonomy stack, Formant already ships robot-raised intervention requests, and the EU Machinery Regulation log does not cover help calls; [notes](sources/2026-12-19-vet-robot-help-arbiter-notes/notes.md))
- [2026-12-19 — Decision model opportunities](reports/2026-12-19-decision-model-opportunities.md) (draft; market scan across nine domains of what small local decision models such as Kev make possible; about 50 de-duplicated ideas, eight top picks by an unsummed filter, led by escape-of-water evidence, hotel room-violation verdicts and air-gapped alarm review; corrects the Kev deep dive; [research notes](sources/2026-12-19-decision-model-opportunities-notes/))
- [2026-12-19 — Kev on edge boards](reports/2026-12-19-kev-edge-decision-models.md) (draft; imported technical deep dive on Kev, an open local decision model; Kev-0.8B fits 4–8 GB boards at about 0.2–3 s per request; its edge is privacy, offline use and auditable verdicts, not cost or speed; ranks an escape-of-water evidence box for idea 1 first; poor fit for idea 3's real-time path)
- [2026-12-19 — Product Hunt physical AI scan](reports/2026-12-19-product-hunt-physical-ai-scan.md) (draft; competitor map of 232 Product Hunt results from 45 searches, 71 classed as physical AI in 11 clusters; agent-drivable hardware is a new pattern; Dialect and Phare C1 are new and relevant to idea 1 and D-003; [search notes](sources/2026-12-19-product-hunt-physical-ai-notes/search-results.md))
- [2026-12-19 — Sovereign drone gaps](reports/2026-12-19-sovereign-drone-gaps.md) (draft; imported desk research on allied drone supply-chain dependencies; nine entry gaps for a small entrant ranked by opinion, led by civil counter-UAS, thermal modules and China-free cells; many claims single-source or unlinked; [original document](sources/2026-12-19-sovereign-drone-gaps-notes/original-report.md))
- [2026-12-18 — Counter verdict market scan](reports/2026-12-18-counter-verdict-market-scan.md) (draft; market scan for potential idea 2 across pawn, consignment, returns, trade-in, refurbishment, rental, authentication and claims counters; photo pricing is taken, a measured and guaranteed handover verdict is open; [research notes](sources/2026-12-18-counter-verdict-research-notes/))
- [2026-12-18 — Cross-model idea round](reports/2026-12-18-cross-model-idea-round.md) (draft; speculative; same seven lenses run through Gemini and GPT and compared with Claude, 1,119 raw ideas, 25 cross-model convergences, 25-item watchlist; Gemini and GPT outputs in the [round notes](sources/2026-12-18-no-evidence-idea-round-notes/))
- [2026-12-18 — No-evidence idea round](reports/2026-12-18-no-evidence-idea-round.md) (draft; speculative; seven provocation lenses, 447 raw ideas, 19 convergences, top 15 picked by a light unsummed filter; [round notes](sources/2026-12-18-no-evidence-idea-round-notes/))
- [2026-12-18 — Financing information requirements](reports/finance/2026-12-18-financing-information-requirements.md) (draft; what customers, producers, integrators and RaaS operators provide for credit review, funding and ongoing reporting; published requests versus suggested data packages)
- [2026-12-18 — Site readiness and ROI](reports/2026-12-18-site-readiness-and-roi.md) (desk research; producer-to-customer responsibilities, company landscape, 11 use cases, reported outcomes and counterexamples, financial model and unvetted discovery directions; [research notes](sources/2026-12-18-site-readiness-roi-notes/))
- [2026-12-18 — Robotics financing value chain](reports/finance/2026-12-18-robotics-financing-value-chain.md) (draft; producer-to-customer funding, established financiers and challengers, RaaS risk allocation and unvetted discovery routes; [research notes](sources/2026-12-18-robotics-financing-notes/))
- [2026-12-17 — YC physical AI scan](reports/2026-12-17-yc-physical-ai-scan.md) (draft; competitor map of 167 physical AI companies in six YC batches, W25–F26 minus W26 and Spring 2026; overlap with our top 20 and 14 idea seeds; [YC notes](sources/2026-12-17-yc-physical-ai-notes/))
- [2026-12-17 — Viability and cap ranking](reports/2026-12-17-viability-and-cap-ranking.md) (draft; desk ranking of ~43 candidates from the three 2026-12-16 reports by viability /10 × cap band; top 20 all M band, led by business loss-prevention sensing; [scoring worksheet](sources/2026-12-17-viability-and-cap-ranking-notes/scoring.md))
- [2026-12-16 — Gadget idea sprint](reports/2026-12-16-gadget-idea-sprint.md) (draft; speculative seven-lens sprint, 218 ideas, 30 convergences, combined top 10 across both ideation reports; [sprint notes](sources/2026-12-16-gadget-idea-sprint-notes/))
- [2026-12-16 — What the gadget scan missed](reports/2026-12-16-what-the-gadget-scan-missed.md) (draft; speculative consumer ideation across six lenses, 39 concepts ranked by opinion; [ideation notes](sources/2026-12-16-gadget-revival-ideation-notes/))
- [2026-12-16 — Gadgets ahead of their time](reports/2026-12-16-gadgets-ahead-of-their-time.md) (draft; market scan of 76 gadget families from 1996–2026, which modern AI could revive, scored on an unvalidated rubric; [research notes](sources/2026-12-16-gadgets-ai-could-revive-research-notes/))
- [2026-12-16 — Smart-home and home-robotics context](../../archive/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md) (draft; upstream assessment under the former combined scope, retained in IoT + smart homes)
- [2026-12-15 — Existing problems and evidence](reports/2026-12-15-existing-problems-and-evidence.md) (draft; consulting guides, deployment cases, forums/issues and support evidence; separates historical fixes and current constraints)
- [2026-12-15 — Primitives and architecture](reports/2026-12-15-primitives-and-architecture.md) (draft; execution/learning loops, interfaces, readiness, tests, rights and build/buy tradeoffs)
- [2026-12-15 — Competitive landscape](reports/2026-12-15-competitive-landscape.md) (draft; direct tools, open enablers, integrated platforms and task-delivery alternatives)
- [2026-12-15 — Domain evaluation](reports/2026-12-15-domain-evaluation.md) (draft; initial domain screen and proposed discovery tests)

The [historical smart-home report](../../archive/iot-smart-homes/reports/2026-12-14-why-no-smart-home-comeback.md) belongs to the IoT space and is retained as context, not as verified evidence for robotics readiness. See the [current research brief](research-prompt.md).

## Next action

Follow the [competitive review's proposed investigation](reports/2026-12-15-competitive-landscape.md#implications): reconstruct a release decision with a deployed robotics team and its existing test stack. Establish a consequential requirement the configured alternatives cannot meet economically before testing a new product. Founder access and available resources remain open inputs.

Use the [problem report's discovery tracks](reports/2026-12-15-existing-problems-and-evidence.md) to examine a release, support incident or repeated deployment with its actual evidence and responsible team. Public examples do not establish the target buyer's remaining cost or willingness to pay.
