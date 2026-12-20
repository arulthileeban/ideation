# Robot ask-for-help arbiter does not survive vetting: the trigger already lives inside each autonomy stack, and the EU logging hook does not cover it

- **Space:** Physical AI
- **Date:** 2026-12-19
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict (opinion): do not add to the potential-ideas list as a stand-alone idea.** Every fleet found already decides when to ask for help inside its own autonomy stack, and the best research triggers read signals from inside the robot's model, which a text-only outside arbiter cannot see [A01–A06, A12–A14].
- **The value is small next to what fleets do themselves.** A better trigger is worth roughly US$800–1,800 per robot-year in saved operator time (estimate). Fleets' own model upgrades cut interventions by one-third to seven-eighths [A04, A20, A21].
- **The buyer is thin.** Fleets with real teleop spend build their own stack and trigger. Independent teleop vendors are small or gone: Phantom Auto shut down in 2024 and Avea reported US$18K monthly revenue before it was acquired [A09, A10].
- **The EU hook is weaker than the source report says.** The Machinery Regulation's "intervention" log is about changes to software and configuration, not operator help calls. The Product Liability Directive creates no duty to keep logs [A16–A18].
- **What could be kept (opinion):** a signed record of help calls is at most one record type inside idea 3's evidence job or the open ROS 2 decision node (H4). It should be tested only if a buyer asks for it.

## Question

Can a small local decision model, sold by a third party, earn money by deciding when a robot should ask a remote human for help, which queue gets the call and how urgent it is, and by writing a signed record of that decision? The brief was adversarial: try to kill the idea with evidence gathered today, and let it survive only if the evidence holds.

The idea comes from row H1 and top pick 3 of the [decision-model opportunities report](2026-12-19-decision-model-opportunities.md). Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md). Queries and raw findings are in the [working notes](../sources/2026-12-19-vet-robot-help-arbiter-notes/notes.md).

## Findings

### 1. Method and limits

- Desk research only, one day, 23 web searches and about 20 pages opened. No fleet or vendor was interviewed.
- Pages were read through a summarising fetch tool, so quotes are short. Items seen only in search summaries are marked "snippet" in the Evidence table.
- Absence findings ("no vendor sells this", "no fleet publishes that") mean not found in this search, not proven absent.
- Kev model facts were not re-checked; they come from the source report.

### 2. How fleets decide today: the trigger is a built-in part of the stack

Every deployed example found has the robot's own software raise the call.

| Fleet | How the call is raised | Source |
|---|---|---|
| Plus One Robotics (parcel picking) | Picking software falls below a confidence threshold and invokes the remote "crew chief" tool | [A01] |
| Waymo | Requests are "initiated by the Waymo Driver" | [A02] |
| Woowa Brothers (Seoul sidewalk robots) | Onboard software hands over when it cannot confidently resolve a situation | [A04] |
| Action Intelligence Duet (hotel manipulation) | The company's own agent retries first, then requests an operator | [A05] |
| Cobalt (security robots) | Robot notifies a specialist when its AI does not know how to respond (snippet) | [A06] |
| Road vehicles using Ottopia or DriveU | The vehicle recognises the problem and triggers the request; the teleop vendor supplies the link (snippet) | [A07] |

- **Regulators treat the trigger as part of the approved design.** France's automated road transport rules require the system description to cover the conditions for triggering a request to the remote operator (snippet) [A07].
- **The pattern is old.** Dexterity holds a patent family on robots that request teleoperation on demand, with a 2018 priority date [A08].
- **"Retry first, then page" is also already built.** Duet's agent does exactly this [A05].

So the decision is not an open gap. It is a threshold or rule that each robot maker owns and tunes. What was not found is any fleet saying its trigger is a problem it wants to buy a fix for.

### 3. Vendors: the platforms ship the plumbing, and could add the decision

- **Formant** documents intervention requests that the robot raises through its SDK, with selection and labelling types [A11]. An older API reference adds a teleop request with a severity field (snippet) [A11]. The request, routing and urgency fields the arbiter would write to already exist.
- **InOrbit** lets users define incidents from any mix of robot data, tags, time ranges and locations, with no robot-software change, and automatic or manual responses [A11]. That is a rules-based "needs help" trigger at fleet level.
- **Avea's Sentinel** describes no automatic trigger [A10]. This confirms the source report. It is weak evidence of a gap: Avea had about 30 robots and US$18K monthly revenue, and its customers' robots can raise calls from their own code.
- **Independent teleop is a hard business.** Phantom Auto shut down in March 2024 after failing to raise, and Serve bought assets from it and Voysys (snippet) [A09].
- **New 2026 entrants sell operators, not triggers.** Aktoria and Avatar Robotics sell remote human labour; Alloy Robotics explains failures after the fact (snippets) [A10].

No company was found selling a stand-alone need-help decision. Given section 2, the likelier reason is that there is no separate product to sell, not that nobody thought of it (opinion).

### 4. Research: it supports a trigger inside the model, not a separate text-only arbiter

- **The strongest signals are internal.** INSIGHT predicts help triggers from token-level uncertainty inside the π0-FAST robot model, and finds that tracking it over time gives "far greater predictive power" than summary scores [A12]. SAFE reads a robot model's internal features and sets its threshold by conformal prediction (snippet) [A13].
- **A text-only arbiter cannot see those signals.** Kev reads structured text, not model internals or pixels (source report section 3.2). It would work from telemetry summaries that the robot maker chooses to export.
- **These detectors are small add-ons that the model owner trains.** Compact classifiers and probes, trained on that robot's own rollouts [A12, A13]. This is a feature of the robot model, not a second company's product (opinion).
- **Queue and priority are published work.** Fleet-DAgger (2022) formalises assigning a few humans to many robots by a priority score (snippet) [A14].
- **One point in the idea's favour.** INSIGHT says current robot models "lack introspective mechanisms" [A12], so the capability is not yet standard in every model. Black-box monitors that watch only actions also exist in research (snippet, title only) [A13].

KnowNo's 10–15% reduction in help at equal success is the size of prize the research shows [A15]. It was measured on a language planner in a lab, not on fleet telemetry.

### 5. Economics: real labour cost, small share addressable by a better trigger

Published anchors:

- Waymo: about 70 agents on duty for 3,000 vehicles [A02].
- Woowa: more than 20 robots per operator, up from two or three; 99.2% of distance without intervention; interventions per delivery down to one-eighth [A04].
- Duet: six robots per operator; takeovers were 1.46% of operating time in one run (company claim) [A05].
- Plus One: interventions take about six seconds [A01].
- Serve: a new model cut interventions by about one-third across more than 2,000 robots [A20].

Estimate (mine; assumptions in the notes):

| Case | Operator cost per robot-year | Saved by a 10–15% cut in help | Vendor revenue at 10–20% of savings |
|---|---|---|---|
| Sidewalk fleet, 20 robots per operator, 12 h a day | about US$8,000 | US$800–1,200 | US$80–240 per robot-year |
| Manipulation pilot, 6 robots per operator, 2,000 h a year | about US$12,200 | US$1,200–1,800 | US$120–370 per robot-year |

- A 1,000-robot sidewalk fleet would pay about US$80–240K a year (estimate). Only a handful of fleets are that large.
- The estimate is generous. It assumes the lab figure transfers, and that fewer calls cut headcount one for one. Operators are staffed for peak load.
- **No source gives the share of help calls that are unneeded or missed.** Without it, the value claim is unmeasured.
- Fleets get far larger cuts from improving their own models: one-third at Serve, seven-eighths at Woowa over two years [A04, A20]. Plus One's CEO names retraining on intervention data as the way to cut requests [A01].

### 6. Buyer: the ones with budget build it; the ones who would buy have little spend

- **Robot makers and vertically integrated operators** (Waymo, Serve, Woowa, Plus One, Cobalt, Action Intelligence) own the stack, the trigger and the intervention data [A01–A06]. They are the only ones with large teleop payrolls.
- **Pure fleet operators** running someone else's robots cannot reach the stack's internal signals and usually buy remote assistance bundled from the maker (opinion; no source found either way).
- **Platform vendors** (Formant, InOrbit, Foundry/Avea) are a channel, but they already own the request plumbing and rule engines and could add a learned trigger themselves [A10, A11].
- **Small robot startups** using Formant or Avea are reachable, but have tens of robots each [A10].

No purchase of a third-party help trigger was found anywhere.

### 7. Local inference: it does not matter for this decision

- A help call needs a link to reach the operator. With no link, the only useful decision is to stop safely, and that must be a rule: the Machinery Regulation says a wireless communication failure must not lead to a hazardous situation [A16].
- Waymo runs its request-and-advice loop over links with 150–250 ms median latency [A02].
- Where the trigger must be fast, it already runs on site inside the stack. Plus One's edge PC works in tens of milliseconds [A01].

### 8. Labels: past interventions are biased labels

- **Fleets that rely on the robot to call have no record of missed calls.** If operators only connect when the robot asks, the log holds the old trigger's positives. Training on it copies the old trigger (opinion, from how the data is generated).
- **Operators intervene for their own reasons.** Duet operators step in to improve quality, such as straightening chopsticks [A05]. Plus One does not feed every intervention back, because some are errors the robot should not learn from [A01].
- **Research flags the same issue.** In human-gated data collection the human decides when to take over, and that behaviour drifts over time (snippet) [A19]. INSIGHT finds coarse labels noisier than precise ones, though still usable [A12].
- **The owner of the labels is the robot maker.** The data needed to train the arbiter is the same data the maker uses to improve its own model.

"Every past intervention is a label" is true only in a loose sense. Usable labels need a fleet where humans watch continuously and take over on their own judgement, plus a note of why. No study was found measuring this bias in fleet logs.

### 9. Regulation: no rule asks for a signed help-call record

- **Machinery Regulation, applies 2027-01-20.** Annex III 1.1.9 requires evidence of "legitimate or illegitimate intervention in the software" and configuration. Annex III 1.2.1 requires a tracing log of data "in relation to an intervention" and of safety-software versions, for five years, to show conformity to an authority on request [A16]. "Intervention" means a change to the machine's software or hardware. It does not mean an operator helping a robot (my reading; not legal advice).
- **The closest fit cuts the other way.** Control systems with self-evolving behaviour must record safety-related decision data and keep it one year [A16]. If the arbiter's decision counts as safety-related, the record is required, but the arbiter then looks like a machine-learning safety component, which needs a notified body [A16]. The source report's own design rule is never to be a safety function.
- **Product Liability Directive.** A defendant must disclose evidence "at its disposal", and failing to do so creates a presumption of defect [A17]. The directive does not require anyone to create logs; a missing log matters only where another law requires it [A17]. This gives a maker a reason to keep good records, and also a reason not to create a record that shows the robot chose not to call.
- **AI Act.** Its automatic event-logging duty for high-risk systems is deferred to 2027–2028, and the Digital Omnibus moves machinery out of the direct high-risk regime (snippets; final adoption not confirmed) [A18].

Whatever logging is required falls on the manufacturer and covers the machine's own software. A manufacturer would log its own trigger; it does not need a third party's.

### 10. Liability: an advisory label does not remove the exposure

- An arbiter that says "no help needed" before an incident is a software component in the causal chain. Software is a product under the Product Liability Directive, and the signed record would be disclosable evidence [A17].
- In practice a maker would keep its existing rule as the floor and let the arbiter only add or suppress calls above it (opinion). Suppressing calls is where the savings are and also where the liability is.
- This is the same "evidence cuts both ways" risk recorded for idea 1 in [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md).

### 11. Scorecard

For teleop-heavy robot makers and fleet operators, unneeded and missed help calls cause operator-labour cost and stalled robots during remote-assist operations. Today they use confidence thresholds, rules and timeouts inside their own stack. The proposal is a third-party local decision model with a signed record.

| Criterion | Assessment | Evidence / date | Confidence |
| --- | --- | --- | --- |
| Pain and frequency | 2. Operator labour is a real, tracked cost, but no source shows that trigger quality, as opposed to autonomy quality, is the costly part | A01, A04, A05, A20; desk research, 2026-12-19 | Low: no fleet publishes unneeded or missed call rates; no interviews |
| Buyer and budget | 2. Those with teleop budgets own the stack and build the trigger; no purchase of a third-party trigger found | A01–A06, A09, A10; desk research, 2026-12-19 | Medium: six fleets agree; vendor failures are documented; small fleets not interviewed |
| Product advantage | 2. In-stack triggers see model internals that a text-only arbiter cannot; the measured prize is 10–15% in a lab | A12, A13, A15; research papers, 2026-12-19 | Low: no head-to-head test on fleet telemetry exists |
| Acquisition and distribution | 2. Formant and InOrbit are possible channels with existing request APIs, but they can add the feature themselves | A10, A11; vendor docs, 2026-12-19 | Low: channel interest untested |
| Economics | U. Estimate only: US$80–370 of revenue per robot-year | A02, A04, A05, A21; estimate, 2026-12-19 | Low: built on a lab figure and assumed staffing |
| Feasibility and delivery | 2. The model is easy; each fleet needs custom telemetry integration and unbiased labels, and a safety reading triggers notified-body review | A01, A05, A16, A19; desk research, 2026-12-19 | Low to medium: label bias is argued, not measured |
| Repeat demand and expansion | U | None | No evidence |
| Founder advantage | U | No founder evidence in the repo for robot autonomy or teleop | No evidence |

Scores are not summed. Three dimensions are unknown.

### 12. Critical risk and next test

**Critical risk:** there is no separable product. The decision to ask for help is a tuned threshold inside each maker's autonomy stack, improved with data only the maker holds, and the platforms that route help calls already expose the request APIs.

**Next test (only if the owner wants to keep the idea alive):** five calls with heads of remote operations or autonomy at teleop-heavy fleets below the top tier (manipulation pilots, sidewalk, security, agricultural), within two weeks. Ask about the last month: what share of help calls were unneeded, which missed calls caused an incident, where the trigger lives, and whether they would export pre-call telemetry.

| | Threshold (set in advance) |
|---|---|
| Pass | At least 3 of 5 put unneeded calls at 20% or more of operator time, or name a costly missed call; and at least 1 agrees to share 1,000 or more logged interventions with pre-event telemetry and non-intervention windows |
| Kill | 1 or fewer of 5 rank trigger quality among their top three operations problems; or all 5 say the trigger is tuned in-house and they would not buy one; or none will share logs |
| If passed, replay test | A Kev-class arbiter on exported text telemetry must give 10% or more fewer calls than the fleet's own rule at the same miss rate; less than that is a kill |

### 13. Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS.md.** It does not meet the list's bar of "real potential" on today's evidence: built-in alternative, no reachable buyer with budget, small estimated revenue per robot, biased labels, and a regulatory hook that does not apply.

If any part is kept, fold only the record into existing work: list "help-call and takeover decisions" as one optional record type under idea 3's tamper-evident records job, or under the open ROS 2 decision node (H4) in the source report. Do not add the trigger itself to idea 3; it has a different buyer inside the robot maker (autonomy team, not navigation or security) and would widen an idea already flagged as too broad.

No DECISIONS.md entry is proposed, because the idea was never on the list.

### 14. Check of the source report's claims

| Source-report claim | Result | Note |
|---|---|---|
| D87: Waymo's vehicle starts requests; about 70 agents for about 3,000 vehicles | Confirmed | Waymo blog re-read [A02] |
| D88: Serve's model cut interventions by about a third across 2,000+ robots | Confirmed by a second outlet | Both trace to one company announcement [A20] |
| D89: US$28.24/hour teleoperation pay | Unverifiable today | ZipRecruiter returned HTTP 403 [A21] |
| D90: KnowNo needs 10–15% less help | Not re-read | Taken as given [A15] |
| D91: Sentinel describes no automatic trigger; US$18K monthly revenue; about 30 robots | Confirmed | Launch page re-read [A10] |
| D97: Machinery Regulation applies 2027-01-20 | Confirmed | Base text says 14 January; a 2023 corrigendum sets 20 January [A16] |
| D97: "tracing log of interventions … kept for five years" as a hook for a help-call record | Corrected | The log concerns interventions in software and safety-software versions, not operator interventions [A16] |
| H1 row: "no automatic trigger in Sentinel; observability is cloud-side" scored Strong for no incumbent | Corrected | Formant ships robot-raised intervention requests; InOrbit ships rule-based incidents; fleets build triggers in-stack [A01–A06, A11] |
| H1 row: "every past intervention is a label" scored Strong | Corrected | Labels are biased by the existing trigger and by operators' own reasons [A01, A05, A19] |
| H1 row: local inference "decides before streaming; works with no link" | Corrected | A help call needs a link; the no-link decision is a rule-based safe stop [A02, A16] |
| D98 (as used): PLD creates a records buyer | Partly corrected | Disclosure and presumption confirmed; no duty to create logs [A17] |
| D96: Omnibus delays AI Act high-risk duties and moves machinery out of direct scope | Consistent, snippets only | Final adoption not confirmed [A18] |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| A01. Plus One's picking software invokes its remote tool when it "does not reach a confidence threshold"; interventions take about six seconds; requests fall by retraining on curated intervention data; not every intervention is fed back; edge PC works in tens of milliseconds | [Robotics 24/7](https://www.robotics247.com/article/how-supervised-autonomy-keeps-robot-arms-moving) | 2024-04-10 / 2026-12-19 | Trade press interview with the CEO; no robots-per-operator figure; 2024 |
| A02. Waymo remote assistance answers requests "initiated by the Waymo Driver"; about 70 agents on duty; 3,000 vehicles; median one-way latency about 150 ms (US) and 250 ms (overseas) | [Waymo blog](https://waymo.com/blog/shorts/advice-not-control-the-role-of-remote-assistance/) | 2026-02-17 / 2026-12-19 | Company blog; trigger logic not described |
| A03. In all six deployed fleets found, the robot maker's own software raises the help call | A01, A02, A04, A05, A06, A07 | 2026-12-19 | Synthesis; small sample; not found is not proof of absence |
| A04. Woowa's Seoul robots cover 99.2% of distance without intervention; one operator supervises more than 20 robots, up from two or three; interventions per delivery fell to about one-eighth; control passes when the robot cannot confidently resolve a situation | [GCN](https://gcn.com/delivery-robot-completes-percent-route-alone/23790/) | 2026-12-06 / 2026-12-19 | Secondary article citing Korea Times; company figures |
| A05. Action Intelligence Duet: model leads, the company's agent retries before requesting an operator; one operator per six robots; 37 takeovers averaging 7.6 s over 532 plates; 1.46% takeover time in one run; operators also step in for quality; sales planned Q1 2027 | [Pandaily](https://pandaily.com/action-intelligence-duet-human-robot-shared-deployment-system) | 2026-12-15 / 2026-12-19 | Launch coverage; company claims; one deployment |
| A06. Cobalt's security robots notify a remote specialist when the AI does not know how to respond | [Cobalt blog](https://blog.cobaltrobotics.com/human-in-the-loop-robotics-demonstrates-the-power-of-partnership) | n.d. / 2026-12-19 | Snippet only; vendor marketing |
| A07. Ottopia and DriveU describe the vehicle recognising a problem and triggering the request; France's automated road transport decree requires describing the conditions for triggering a request to the remote operator | [Ottopia](https://medium.com/ottopia/teleoperation-safety-principles-and-indirect-methods-of-control-f47404bfd86e); [DriveU](https://driveu.auto/?p=1172); [DGITM](https://www.ecologie.gouv.fr/sites/default/files/documents/DGITM-Remote_intervention-2024-EN_1.pdf) | 2021–2024 / 2026-12-19 | Snippets only; vendor blogs; regulator summary; road vehicles, not robots |
| A08. Dexterity holds US12045052, "Autonomous robot with on demand teleoperation", priority 2018-05-01, granted 2024-07-23; claim 1 is narrow | [Google Patents](https://patents.google.com/patent/US12045052) | 2024-07-23 / 2026-12-19 | Patent page; not a freedom-to-operate review |
| A09. Phantom Auto shut down in March 2024 after failing to raise; Serve bought Phantom Auto and Voysys assets for US$5.75M | [TechCrunch](https://techcrunch.com/2024/03/12/remote-driving-startup-phantom-auto-is-shutting-down/amp/) | 2024-03-12 / 2026-12-19 | Snippet only; asset price from a CB Insights snippet |
| A10. Avea's Sentinel page describes no automatic detection; "18k MRR"; "nearly 30 robots". Aktoria and Avatar Robotics sell remote operators; Alloy Robotics explains failures from logs | [YC launch](https://www.ycombinator.com/launches/Qd1-avea-robotics-the-human-in-the-loop-system-for-robots); [Aktoria](https://www.ycombinator.com/companies/aktoria-robotics); [The Robot Report](https://www.therobotreport.com/avatar-robotics-raises-6-5-m-seed-round-address-industrial-labor-constraints/) | 2026 / 2026-12-19 | Launch page read; the other three are snippets only |
| A11. Formant: "You can add intervention requests to your robot's logic via the Formant Agent SDK", with selection and labelling types; a v1.1 reference lists a teleop request with severity. InOrbit: incidents from "any combination of dynamic values from data sources and user-defined tags", responses automatic or manual | [Formant docs](https://docs.formant.io/docs/intervention-requests); [Formant v1.1](https://docs.formant.io/v1.1/docs/intervention-requests); [InOrbit blog](https://www.inorbit.ai/blog/manage-complex-states-with-advanced-incidents) | 2025-11-11; 2022-06-27 / 2026-12-19 | Vendor docs and blog; v1.1 teleop request is snippet only; InOrbit post is from 2022 |
| A12. INSIGHT predicts help triggers from token-level uncertainty inside π0-FAST with compact transformers; temporal modelling gives "far greater predictive power"; weak labels are noisier but usable; current models "lack introspective mechanisms" | [arXiv 2510.01389](https://arxiv.org/abs/2510.01389) | 2026-05-24 (v2) / 2026-12-19 | Preprint abstract; lab tasks |
| A13. SAFE detects failures from a robot model's internal features with a conformal threshold, tested on OpenVLA, π0 and π0-FAST; follow-ups include a black-box action-space monitor | [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/392d0d05e2f514063e6ce6f8b370834c-Abstract-Conference.html) | 2025 / 2026-12-19 | Snippet only; follow-ups seen as titles |
| A14. Fleet-DAgger assigns M humans to N robots by a priority function; up to 8.8x higher return on human effort than baselines | [PMLR v205](https://proceedings.mlr.press/v205/hoque23a.html) | 2022 / 2026-12-19 | Snippet only; simulation plus four arms |
| A15. KnowNo needs 10–15% less help for the same task success | [PMLR v229](https://proceedings.mlr.press/v229/ren23a.html) | 2023 / not re-read | From the source report's D90; language planner, lab |
| A16. Machinery Regulation 2023/1230: Annex III 1.1.9 requires evidence of "legitimate or illegitimate intervention in the software"; 1.2.1 requires a five-year tracing log of intervention data and safety-software versions, a one-year record of safety-related decision data for self-evolving systems, and that wireless communication failure not create a hazard; Annex I lists self-evolving machine-learning safety components; applies 2027-01-20 by corrigendum | [EUR-Lex text](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1230); [corrigendum](https://eur-lex.europa.eu/eli/reg/2023/1230/corrigendum/2023-07-04/oj/eng) | 2023-06-29; 2023-07-04 / 2026-12-19 | Primary text, read through a summarising tool; corrigendum is snippet only; the reading of "intervention" is my interpretation, not legal advice |
| A17. Product Liability Directive 2024/2853: defendant discloses evidence "at its disposal" (Art. 9(1)); defect presumed if it "fails to disclose" (Art. 10(2)(a)); applies to products placed on the market after 2026-12-09; no duty to create logs, and Recital 46 refers to logging required by other law; software is a product | [EUR-Lex](https://eur-lex.europa.eu/eli/dir/2024/2853/oj/eng) | 2024 / 2026-12-19 | Primary text, first 100,000 characters read; "software is a product" from a law-firm snippet |
| A18. AI Act Article 12 logging is unchanged but deferred (2027-12-02 and 2028-08-02); the Omnibus moves machinery to a sectoral approach | [IAPP](https://iapp.org/news/a/the-eu-ai-act-deadline-moved-the-record-keeping-obligation-did-not); [EP Legislative Train](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai) | 2026 / 2026-12-19 | Snippets only; final adoption not confirmed |
| A19. In human-gated data collection the human decides when to take over, and that behaviour can drift; one framework studies inconsistent interveners | [arXiv 1810.02890](https://arxiv.org/pdf/1810.02890); [Spencer et al.](https://personalrobotics.cs.washington.edu/publications/spencer2022eil.pdf) | 2018; 2022 / 2026-12-19 | Snippets only; lab studies; no fleet-log study found |
| A20. Serve's new model cut supervisor interventions by about a third across more than 2,000 robots | [GCN](https://gcn.com/delivery-robot-completes-percent-route-alone/23790/); source report D88 | 2026-12 / 2026-12-19 | Two outlets, one company announcement |
| A21. Estimate: operator cost about US$8,000–12,200 per robot-year; a 10–15% cut saves US$800–1,800; vendor revenue US$80–370 per robot-year. Inputs: US$28.24/hour wage (not re-verified; ZipRecruiter returned 403), 1.3x burden (assumed), ratios from A04 and A05, cut from A15 | [Working notes](../sources/2026-12-19-vet-robot-help-arbiter-notes/notes.md) | 2026-12-19 | My estimate; assumes lab result transfers and staffing falls one for one |

## Implications

- **For the source report's top picks (opinion):** H1 should drop out of the top three. Its "Strong" marks for labels and for no incumbent do not hold.
- **For idea 3:** no change to scope. A help-call record is at most one optional record type, added only on buyer request.
- **A general lesson for decision-model ideas:** where the decision's best inputs are internal to another company's model, a text-only outside judge starts behind. Check this before scoring "no incumbent" as strong.
- **Regulatory claims need the primary text.** "Intervention" in the Machinery Regulation was read as operator intervention; it means changes to software. Other ideas that lean on D97 (H4, H7, I4 in the source report) should be re-checked against Annex III.

## Open questions

- What share of help calls at real fleets are unneeded, and how many needed calls are missed? No published figure was found.
- Do pure fleet operators running third-party robots have any say over the trigger, or any separate teleop budget?
- Would Formant, InOrbit or Foundry buy or build a learned trigger? Not asked.
- Does a frozen, fine-tuned arbiter that suppresses help calls count as a safety function under the Machinery Regulation? Needs legal advice.
- Does a black-box, action-only monitor come close to in-model detectors on real fleets? Research is early and was seen only as titles.
