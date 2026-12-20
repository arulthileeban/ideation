# Working notes: vetting the robot ask-for-help arbiter (2026-12-19)

Researcher notes for [the vetting report](../../reports/2026-12-19-vet-robot-help-arbiter.md). All pages read or searched 2026-12-19. "Snippet" means seen only in a search-result summary, not opened. "Fetched" means the page was opened and read through a summarising fetch tool, so quotes are short and wording may be paraphrased. No personal information was used in searches.

## Queries run

1. robot fleet automatic remote assistance request trigger "stuck" detection teleoperation intervention InOrbit Formant incident
2. vision-language-action model uncertainty "ask for help" OR "request human intervention" failure detection 2026
3. Starship Coco Serve sidewalk robot operator ratio robots per remote operator interventions percent autonomous
4. Machinery Regulation 2023/1230 Annex III 1.2.1 "tracing log" intervention safety software five years text
5. AMR warehouse robot interventions per hour remote monitoring "robots per operator" Locus OR Symbotic OR "Plus One Robotics" Yonder human-in-the-loop
6. Plus One Robotics Yonder "robots per" crew chief confidence threshold requests human assistance ratio picks intervention rate
7. InOrbit incident management automatic incident robot "needs assistance" rules status triggers action teleoperation docs
8. Formant "intervention request" API robot requests help teleop labeling selection operator
9. Ottopia OR DriveU "remote assistance" request initiated by vehicle "minimal risk" tele-assist trigger autonomy stack decides when to call operator
10. Fleet-DAgger interactive fleet learning allocate limited human supervisors to robots priority function
11. failure detection VLA policies runtime monitor "SAFE" OR "FAIL-Detect" conformal prediction multitask failure detection generalist robot policies
12. Phantom Auto shut down 2024 teleoperation company ceased operations reason
13. Serve Robotics 10-K remote supervisors "robots per" supervisor ratio intervention rate autonomy miles per intervention 2026
14. Product Liability Directive 2024/2853 Article 9 disclosure of evidence Article 10 presumption defectiveness logs software manufacturer transposition 9 December 2026
15. startup robot "human-in-the-loop" escalation "when to ask for help" product fleet remote operations AI triage operator queue 2026 launch
16. Machinery Regulation 2023/1230 corrigendum application date "20 January 2027" "14 January 2027"
17. intervention data bias human-in-the-loop imitation learning operators intervene inconsistently "intervention" labels noisy selection bias human-gated DAgger takeover timing
18. Kabam Robotics Cognicept OR Cobalt security robot remote specialist "human-in-the-loop" robot automatically escalates anomaly to operator ratio robots per operator
19. Physical Intelligence OR Figure OR 1X OR Agility humanoid deployment "requests help" OR "asks for help" OR "flags" remote operator autonomous failure detection model itself decides 2026
20. EU AI Act Article 12 record-keeping automatic logging high-risk; Digital Omnibus machinery Annex I Section A moved delay 2028 robots logging obligation
21. Coco Robotics OR Starship Technologies 2026 "per operator" OR "pilots" teleoperation robots supervised ratio autonomy level remote pilot cost per delivery
22. robot teleoperation connectivity loss latency cellular dropouts sidewalk robot warehouse "minimal risk condition" stop when connection lost remote operation requirement
23. Foxglove OR Formant OR InOrbit 2026 AI agent "anomaly detection" robots automatically flag events escalate operator new feature launch

## Raw findings

### How fleets decide today (who owns the trigger)

- **Plus One Robotics (parcel picking).** Fetched: [Robotics 24/7, 2024-04-10](https://www.robotics247.com/article/how-supervised-autonomy-keeps-robot-arms-moving). When PickOne "does not reach a confidence threshold, it invokes Yonder to request human operator intervention". Interventions "usually take about six seconds". CEO names two levers: shorter interventions and fewer requests; fewer requests come from retraining on curated intervention data. Not every intervention is fed back: some errors "you would not want the robot to learn from". No robots-per-crew-chief number. Snippet only: a Plus One blog says a Yonder round trip averages about 10 s; AI-chosen picks were 80% acceptable to reviewers vs 95% first-pass success for crew chiefs ([Plus One blog](https://plusonerobotics.com/blog/from-human-in-the-loop-to-ai-in-the-loop-the-aicc-experiment)).
- **Waymo.** Fetched: [Waymo blog, 2026-02-17](https://waymo.com/blog/shorts/advice-not-control-the-role-of-remote-assistance/). Agents "respond to specific requests for information initiated by the Waymo Driver". About 70 agents on duty, 3,000 vehicles, median one-way latency about 150 ms (US) and 250 ms (overseas). The trigger sits in the Waymo Driver.
- **Woowa Brothers (Baemin sidewalk robots, Seoul).** Fetched: [GCN, 2026-12-06](https://gcn.com/delivery-robot-completes-percent-route-alone/23790/), citing a Korea Times report. 99.2% of travel distance without human intervention after two years. One remote operator supervises more than 20 robots, up from two or three. Interventions per delivery fell to about one-eighth. Control passes to a remote person when the robot "can't confidently resolve" a situation. Same article repeats Serve's one-third cut (2,000+ robots, 150 cities).
- **Action Intelligence Duet.** Fetched: [Pandaily, 2026-12-15](https://pandaily.com/action-intelligence-duet-human-robot-shared-deployment-system). The model leads; the company's own agent (Continuo) first tries to fix the problem itself before requesting an operator. One operator supervises six robots. 532 plates, 37 takeovers averaging 7.6 s; one 5 h 20 min run had 281.2 s of takeover (1.46% of time). Commercial launch planned Q1 2027; one hotel deployment named; no paying customers named. Company claims, single source.
- **Cobalt (security robots).** Snippet only: [Cobalt blog](https://blog.cobaltrobotics.com/human-in-the-loop-robotics-demonstrates-the-power-of-partnership). When the AI "doesn't know how to respond", robots "can immediately notify a Specialist". Robot-initiated, in-house, bundled with Cobalt's own specialists.
- **Ottopia / DriveU.** Snippet only: [Ottopia on Medium](https://medium.com/ottopia/teleoperation-safety-principles-and-indirect-methods-of-control-f47404bfd86e); [DriveU](https://driveu.auto/?p=1172). Both describe the vehicle recognising a problem, slowing and triggering the request; the AV developer owns the trigger and the minimal-risk manoeuvre. Teleop vendors supply the link and the operator station.
- **France ARTS decree 2021-873.** Snippet only: [DGITM remote intervention 2024](https://www.ecologie.gouv.fr/sites/default/files/documents/DGITM-Remote_intervention-2024-EN_1.pdf). The system description must cover "the conditions for triggering a request" to the remote operator. So in regulated road vehicles the trigger is part of the approved system design.
- **Patents.** Fetched: [US12045052](https://patents.google.com/patent/US12045052), Dexterity Inc, priority 2018-05-01, granted 2024-07-23, "Autonomous robot with on demand teleoperation". Claim 1 is narrow (dropped item, no pick strategy left, prompt a human to reorient). The description says a robot lacking a strategy "generates a request for on demand teleoperation". Search also listed several other USPTO filings on vehicle- or robot-initiated assistance (titles only). Shows the pattern is old and built in-house; not a freedom-to-operate analysis.

### Vendors and platforms

- **Formant.** Fetched: [Formant docs, last updated 2025-11-11](https://docs.formant.io/docs/intervention-requests). "You can add intervention requests to your robot's logic via the Formant Agent SDK." Types: selection (up to 100 options) and labelling. Snippet only: a v1.1 API reference lists `create_teleop_intervention_request` with instruction, timestamp and severity ([v1.1 docs](https://docs.formant.io/v1.1/docs/intervention-requests)). So the platform already ships the request-and-route plumbing; the decision of when to call sits in the customer's robot code.
- **InOrbit.** Fetched: [InOrbit blog, 2022-06-27](https://www.inorbit.ai/blog/manage-complex-states-with-advanced-incidents). Incidents are defined from "any combination of dynamic values from data sources and user-defined tags", with time ranges and spatial calculations, with no robot-software change; responses "can be automatic or manual". Snippet only: an incident rule example where a condition held for 60 s sets a WARNING state ([Advanced Incidents](https://www.inorbit.ai/advance-incidents)); the operations page says the platform "identifies situations where the robot needs extra help" ([InOrbit operations](https://www.inorbit.ai/operations)).
- **Avea / Sentinel.** Fetched: [YC launch page](https://www.ycombinator.com/launches/Qd1-avea-robotics-the-human-in-the-loop-system-for-robots). No automatic detection described; "18k MRR"; "nearly 30 robots". Confirms the source report's D91. Absence of a described trigger on a launch page is weak evidence of a gap.
- **Phantom Auto.** Snippet only: [TechCrunch, 2024-03-12](https://techcrunch.com/2024/03/12/remote-driving-startup-phantom-auto-is-shutting-down/amp/). Shut down after failing to raise. Snippet only (CB Insights): Serve bought Phantom Auto and Voysys assets for US$5.75M. An independent teleop vendor failed and its assets went in-house at a fleet operator.
- **Other 2026 entrants (snippets only).** Aktoria (YC S26, remote operators as a service, [YC](https://www.ycombinator.com/companies/aktoria-robotics)); Avatar Robotics (US$6.5M seed, remote operators first, [The Robot Report](https://www.therobotreport.com/avatar-robotics-raises-6-5-m-seed-round-address-industrial-labor-constraints/)); Alloy Robotics (US$8M, AI agents that explain fleet failures from logs after the fact); ANYbotics Shift (inspection fleet operations engine, 2026-10-01). None was found selling a stand-alone need-help decision. None was found saying they lack one either.
- **Not found.** Freedom Robotics, Kabam/Cognicept, Starship and Coco returned nothing primary on trigger logic. Starship ">99% autonomous" and Coco facts came only from Sacra and robotics.press summaries (snippets, low reliability).

### Research

- **KnowNo.** [PMLR v229, CoRL 2023](https://proceedings.mlr.press/v229/ren23a.html). Not re-read today; the 10–15% less help figure is taken from the source report's D90.
- **INSIGHT.** Fetched: [arXiv 2510.01389](https://arxiv.org/abs/2510.01389), v1 2025-10-01, v2 2026-05-24. Uses token-level entropy, log-probability and Dirichlet uncertainty from inside π0-FAST; compact transformer classifiers predict when to request help. Temporal modelling of token-level uncertainty "provides far greater predictive power than static sequence-level scores". Weak (episode-level) labels are noisier but usable when training and evaluation are aligned. Says current VLAs "lack introspective mechanisms".
- **SAFE.** Snippet only: [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/392d0d05e2f514063e6ce6f8b370834c-Abstract-Conference.html). Failure detector that reads a VLA's internal features, trained on success and failure rollouts across tasks, threshold set by functional conformal prediction; tested on OpenVLA, π0, π0-FAST. Follow-ups listed by search (titles only): SAFECAST (arXiv 2608.04246), Hide-and-Seek, SafeContract (a black-box action-space monitor).
- **Shifting uncertainty to critical moments** (snippet: [arXiv 2603.18342](https://arxiv.org/abs/2603.18342)) and **When to Act, Ask, or Learn** (snippet: [arXiv 2602.22474](https://arxiv.org/abs/2602.22474)): more uncertainty-triggered intervention work, 2026.
- **Fleet-DAgger.** Snippet only: [PMLR v205, CoRL 2022](https://proceedings.mlr.press/v205/hoque23a.html). Formalises allocating M humans to N robots with a priority function; up to 8.8x higher return on human effort than baselines; 100 simulated robots and 4 physical arms with 2 humans. The queue-and-priority part of the idea is published research from 2022.
- **Label quality.** Snippets only: HG-DAgger ([arXiv 1810.02890](https://arxiv.org/pdf/1810.02890)): the human decides when to take and release control; intervention-gated collection can make the human adapt their behaviour over time. Expert Intervention Learning ([Spencer et al. 2022](https://personalrobotics.cs.washington.edu/publications/spencer2022eil.pdf)) studies inconsistent, suboptimal interveners. No study was found that measures how biased fleet intervention logs are as need-help labels.

### Regulation

- **Machinery Regulation (EU) 2023/1230.** Fetched in three chunks from [EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1230); the tool paraphrased most of it.
  - Annex III 1.1.9: the machinery "shall collect evidence of a legitimate or illegitimate intervention in the software" (and configuration). "Intervention" here means a change to software, hardware or configuration.
  - Annex III 1.2.1: "the tracing log of the data generated in relation to an intervention and of the versions of safety software uploaded" is "enabled for five years after such upload", solely to show conformity on a reasoned request from a national authority. For self-evolving control systems, safety-related decision data is recorded and "retained for one year after its collection". For wireless control, a communication failure must not lead to a hazardous situation.
  - Annex I Part A items 5 and 6: safety components and machinery with "fully or partially self-evolving behaviour using machine learning approaches" ensuring safety functions.
  - Annex IV Part A (m): source code or programming logic of safety-related software on reasoned request.
  - The base text says "14 January 2027"; a corrigendum of 2023-07-04 changes it to 20 January 2027 (snippet: [corrigendum](https://eur-lex.europa.eu/eli/reg/2023/1230/corrigendum/2023-07-04/oj/eng)).
  - My reading (opinion, not legal advice): none of this asks for a record of each decision to call or not call a remote operator. It asks for evidence of software tampering and changes, and, for self-evolving safety systems, a one-year record of safety-related decisions.
- **Product Liability Directive (EU) 2024/2853.** Fetched: [EUR-Lex](https://eur-lex.europa.eu/eli/dir/2024/2853/oj/eng). Art. 9(1): defendant discloses relevant evidence "at its disposal" once the claimant shows plausibility. Art. 10(2)(a): defectiveness presumed where "the defendant fails to disclose relevant evidence pursuant to Article 9(1)". Applies to products placed on the market after 2026-12-09 (Art. 2(1)). The visible articles create no duty to make or keep logs; Recital 46 says a missing log can matter where "other Union or national law" requires the product to log. Snippet: Sidley says some member states are late transposing.
- **AI Act and Digital Omnibus.** Snippets only: [IAPP](https://iapp.org/news/a/the-eu-ai-act-deadline-moved-the-record-keeping-obligation-did-not): Article 12 automatic event recording is unchanged but deferred (Annex III to 2027-12-02, Annex I to 2028-08-02). The Omnibus moves the Machinery Regulation from Annex I Section A to Section B, so AI in machinery leaves the direct high-risk regime, with delegated acts under the Machinery Regulation to follow ([EP Legislative Train](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai)). Final adoption not confirmed in results.

### Local inference

- Waymo's request-and-advice loop already runs over a link with 150–250 ms median latency. A help call is by definition useless without a link to the operator, so "works with no link" only helps the decision to stop, which must be rule-based (Machinery Regulation wireless clause above; snippets on stop-on-connection-loss practice: [RidgeRun](https://developer.ridgerun.com/wiki/index.php/RidgeRun_Immersive_Teleoperation/Safety%20and%20Operational%20Considerations), [arXiv 2502.10243](https://arxiv.org/pdf/2502.10243)).
- Plus One's edge PC runs perception in tens of milliseconds with the confidence threshold on site. The trigger is already local because it lives in the stack.

### Economics (my estimates; inputs sourced above)

- Wage: US$28.24/hour (source report D89; ZipRecruiter returned HTTP 403 today, so not re-verified). Assumed burden 1.3x gives about US$36.7/hour.
- Sidewalk case: 1,000 robots at 20 robots per operator (Woowa) is 50 operators on duty. At 12 hours a day, 365 days: 219,000 operator-hours, about US$8.0M a year. A 10–15% cut in help (KnowNo's lab figure, assumed to transfer and to convert fully into staffing) saves US$0.8–1.2M a year, or US$800–1,200 per robot-year. A vendor taking 10–20% of savings earns US$80–240 per robot-year, US$80–240K a year from a 1,000-robot fleet.
- Manipulation case: 6 robots per operator (Duet) is about US$6.1 of operator cost per robot-hour. A 10–15% cut saves US$0.6–0.9 per robot-hour; at 2,000 hours a year, US$1,200–1,800 per robot-year; vendor share US$120–370 per robot-year.
- Comparison: fleets' own model upgrades cut interventions by one-third (Serve) and by seven-eighths (Woowa, over two years). Those dwarf a 10–15% trigger improvement and are done in-house.
- Caveats: no source gives the share of help calls that are unneeded or missed. Operators are staffed for peak concurrency, so fewer calls may not cut headcount one for one.

### Things looked for and not found

- Any fleet or vendor publishing a false-help-call rate or a missed-call rate.
- Any company selling a third-party need-help decision model.
- Any fleet saying its trigger is a pain point it wants to buy a fix for.
- Any published B2B price for remote-assist seats.
