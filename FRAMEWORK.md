# Startup domain and idea evaluation

- **Updated:** 2026-12-21
- **Purpose:** Decide what to investigate next, then gather evidence before committing to a business.
- **Basis:** Adapted from the practitioner methods linked in Evidence. The stages, rubric and file conventions are our synthesis, not a validated formula for predicting startup success.

## The process

```mermaid
flowchart LR
    A[Domain] --> B[Buyer and problem]
    B --> C[Specific idea]
    C --> D[Experiment]
    D --> E[Evidence update]
    E --> B
    E --> F[User decision]
```

A **domain** is a search area such as Audio AI. A **customer opportunity** is a particular buyer with a recurring problem. An **idea** proposes a product, business model and way to reach that buyer. An **experiment** tests an important assumption. These need different assessments.

Example: Audio AI → contact-center quality teams reviewing failed voice-agent calls → a call-replay evaluation product → a test of whether those teams will supply recordings and pay for a useful evaluation. This is an illustrative hypothesis, not a selected opportunity.

## 1. Screen the domain: where should we search?

Use the [domain evaluation template](templates/domain-evaluation.md). Compare domains through three separate lenses:

| Lens | Questions | Output |
| --- | --- | --- |
| Opportunity potential | Which workflows have costly problems and existing spend? What has changed? Is there a plausible reachable market and expansion path? | Low / medium / high / unknown, with evidence |
| Entry difficulty | How hard are customer access, adoption, competition, delivery, regulation, rights and capital requirements? | Low / medium / high / unknown, with evidence; high means harder |
| Fit for us | What experience, relationships, insight, resources and sustained interest do we bring? | Weak / moderate / strong / unknown, based on actual founder information |

Keep these judgments separate. An attractive domain can be difficult to enter; a broad domain can contain promising and poor segments. Identify concrete buyer/problem opportunities rather than assigning one startup score to an entire technology category.

Before comparing, record the business ambition and constraints: venture-scale, profitable independent business, or undecided; available time, capital, geography, skills and customer access. Unprovided founder preferences stay unknown. Market attractiveness depends on the objective.

Estimate reachable market potential from buyers × plausible annual spend, with ranges and explicit assumptions. Keep the initial segment separate from possible expansion; total industry spend is not addressable revenue.

**Deliverable:** A dated domain-evaluation report containing the market map, promising buyer/problem segments, critical unknowns and the cheapest next research step. Its conclusion recommends where to learn next, not a binding portfolio decision.

## 2. Define the opportunity: whose problem is it?

Write one sentence: **For [specific buyer/user], when [workflow/trigger], [problem] causes [measurable cost]; today they use [alternative].**

Identify the user, buyer and budget owner separately. Collect examples of past behavior, the current workaround, frequency, spend, switching constraints and purchasing process. Keep what someone did distinct from what they say they might do.

Create `spaces/<domain>/ideas/<idea-slug>.md` from the [idea scorecard](templates/idea-scorecard.md) once the buyer and workflow are concrete. Keep broad angles in the space README until then. Use one stable idea page with links to dated evidence reports.

## 3. Assess the idea: can this become a business?

Reference the domain report for market potential and timing. Assess the specific initial segment and product here, including alternatives such as internal tools, manual work and doing nothing. These anchors define a strongly favorable assessment:

| Criterion | What a 5 requires |
| --- | --- |
| Pain and frequency | A repeated, important problem with a documented cost and active workaround |
| Buyer and budget | A reachable decision maker with budget and a demonstrated purchase path |
| Product advantage | A narrow product delivers a meaningful improvement over actual alternatives |
| Acquisition and distribution | A repeatable way to reach and convert the initial segment at workable cost |
| Economics | Willingness to pay and delivery costs support positive contribution economics under realistic use |
| Feasibility and delivery | The team can meet reliability, integration and permission constraints within available resources |
| Repeat demand and expansion | Continued use, renewal or repeat purchase, with a credible route to expansion |
| Founder advantage | Relevant insight, access, credibility and execution ability are demonstrated |

For each dimension record:

- **Assessment:** `U` for unknown, or 1–5 where 1 is unfavorable, 3 is credible but mixed, and 5 is strongly favorable. Explain the assessment against the row's criteria.
- **Evidence:** A dated source/report link and whether it is desk research, a customer account, observed behavior, or paid use.
- **Confidence:** Low / medium / high, with a reason covering relevance, sample, source quality and contradictory results.

Unknown is different from bad. A reported customer problem can support pain without proving willingness to buy our product. A technical demo supports feasibility, not demand. Several articles repeating one announcement count as one underlying source.

Use the individual assessments to identify one critical risk and the next useful test. Do not sum scores or treat them as probabilities of success. Do not impute unknowns as 3 or rank partially assessed ideas by a total. A failed critical assumption can outweigh favorable scores elsewhere. Leave economics and retention unknown until relevant evidence exists; add detail as the idea matures.

## 4. Test the riskiest assumptions

For a specific offer with several uncertainties, use the [assumption-map template](templates/assumption-map.md). Keep the current register on the idea page or in `spaces/<domain>/assumptions/<topic>.md`, linked from that page. This living register is the canonical map; dated reports preserve snapshots and explain changes. A market scan need not create a map before it identifies a concrete offer.

Give each assumption a stable ID and one falsifiable claim about a defined offer, payer and workflow. Separate different purchases even when one buyer could buy them together. State what fails if the claim is false, and distinguish prerequisites from later expansion assumptions. Never reuse an ID for an unrelated claim; retain the old wording when revising it.

Record importance, evidence strength and conclusion separately:

| Field | Values / interpretation |
| --- | --- |
| Importance | `critical`: failure ends or changes this offer; `important`: affects its performance or economics; `later`: not needed for the next decision |
| Evidence strength | `none`; `indirect`: context or proxy; `direct-limited`: relevant records or behavior in a limited sample; `direct-repeated`: relevant evidence repeated across independent cases. Explain the sample and limits for this claim. |
| Conclusion | `untested`, `supported`, `contradicted` or `inconclusive`, bounded to the stated segment and test |

A quadrant view places critical, weakly evidenced claims first. Strong contrary evidence also moves a claim toward the evidence side; it does not make the claim true. Published vendor examples remain context unless they directly address the claim. Payment for one service does not validate another, and evidence of a problem does not establish demand. Do not add these fields into a total score.

Use the [experiment template](templates/experiment.md). Choose a consequential uncertainty for which evidence is weak. State the hypothesis, method, target participant/cohort, support and contradiction thresholds, time/cost limit, and interpretation before observing results.

Define the measurement, denominator and observation period. Explain recruitment and sample limitations when relevant; record changes to the design and their timing. Use `not run` until execution, then `supported`, `contradicted` or `inconclusive` for the outcome.

Test customer demand, the ability to deliver, and whether economics can work as relevant. Interviews, workflow observations, manual services, prototypes and paid trials answer different questions. Choose the smallest suitable test; numerical thresholds are specific to the hypothesis, not universal startup rules.

Record observations and evidence links with dates, including deviations and limitations. Passing one test does not validate the whole business. Link results to the idea page and update the assessment without rewriting historical reports.

Link each test to its assumption IDs and record the owner, current alternative, access to the required evidence, primary measure and predeclared exclusions. Report raw counts as well as rates. A selected failure sample can test diagnosis but cannot establish prevalence. After a test, append the evidence and before/after conclusion to the register's update history; a dated report records what changed, its limits and the next decision.

## 5. Compare and decide

Compare opportunities at a similar research stage and under the same founder constraints. Discuss evidence, contradictions, critical risks and cost of the next test. Avoid researching every domain to equal depth before talking to any buyer.

| Research stage | Meaning |
| --- | --- |
| Unvetted | A hypothesis or imported analysis |
| Problem discovery | Direct work to understand the buyer and workflow |
| Testing | A specific assumption has an experiment and a threshold |
| Pilot | An actual customer is trying the proposed workflow |
| Repeat use | Repeated use/payment and operating economics can be examined |

Research stages describe the work and evidence, not automatic approvals. Portfolio statuses remain `not started`, `exploring`, `shortlisted`, `parked` and `rejected`. We may recommend a next action; the user makes shortlist, park and reject calls. Approved decisions go in [DECISIONS.md](DECISIONS.md) with evidence and a revisit trigger.

## Where information lives

| Location | Role | Update behavior |
| --- | --- | --- |
| [Root README](README.md) | Compare spaces and find current work | Living index |
| `spaces/<domain>/README.md` | Thesis, scope, current assessment, candidates, report links and next research | Living overview |
| `spaces/<domain>/reports/YYYY-MM-DD-<topic>.md` | Research, domain assessments, interviews, idea reviews and experiments | Dated snapshots; new findings get a new report |
| `spaces/<domain>/ideas/<idea-slug>.md` | Specific buyer/problem/product, current scorecard, hypotheses and test links | Living idea record; create when concrete |
| `spaces/<domain>/assumptions/<topic>.md` | Optional current assumption register for one or related offers; linked from idea pages | Living map with stable IDs, evidence and update history |
| `spaces/<domain>/sources/` | Originals, provenance and source register when needed | Preserve imported originals; add new sources |
| `templates/` | Reusable space, report, domain, idea and experiment formats | Shared process |
| [DECISIONS.md](DECISIONS.md) | Approved portfolio decisions | Append approved decisions |

This file defines the ongoing evaluation process across all domains. The seven Audio AI topic reports are a research baseline; eight candidate angles remain unvetted, with buyer validation and scoring still to do.

Templates contain fields to fill in; this framework holds the instructions and scoring definitions. Use the structure suited to the work, leaving unknown fields blank or marked unknown. In evidence tables, give source links and dates, distinguish statements from observed behavior, and label hypotheses, estimates and source limitations.

## Evidence: methods consulted

Sources were checked on the dates listed below. These are practitioner methods, not empirical guarantees. Descriptions are brief paraphrases; our templates adapt the concepts to this repository.

| Source | Relevant method | Date / access limit |
| --- | --- | --- |
| [Market Opportunity Navigator](https://wheretoplay.co/the-navigator/) | Generate opportunities, compare potential and challenges, then choose a focus with related options. | Publication date not shown; official overview read 2026-12-14 |
| [YC: How to get startup ideas](https://www.ycombinator.com/library/8g-how-to-get-startup-ideas) | Evaluate idea quality and the opportunity to build a large business; outcomes remain uncertain. | Search-indexed transcript consulted 2026-12-14; direct open returned no readable text; page refers to Startup School 2020 |
| [YC: How to Talk to Users](https://www.youtube.com/watch?v=MT4Ig2uqjTc) | Ask about concrete past problems and attempted solutions rather than hypothetical interest. | Published 2019-07-25; official video description/chapters consulted 2026-12-14 |
| [Strategyzer: Start with critical hypotheses](https://www.strategyzer.com/library/how-to-test-your-idea-start-with-the-most-critical-hypotheses) | Identify assumptions about desirability, feasibility and viability; connect tests and results to them. | Published 2017-05-02; read 2026-12-14 |
| [Strategyzer: Experiment Library](https://www.strategyzer.com/library/experiment-library) | Choose experiments by uncertainty, cost, duration and evidence required. | Publication date not shown; official overview read 2026-12-14 |
| [Strategyzer: How assumptions mapping can focus your teams on running experiments that matter](https://www.strategyzer.com/library/how-assumptions-mapping-can-focus-your-teams-on-running-experiments-that-matter) | Prioritize assumptions by importance and evidence, then select experiments. | Published 2020-08-04; official article read 2026-12-21 |
| [Strategyzer: Validate your ideas with the Test Card](https://www.strategyzer.com/library/validate-your-ideas-with-the-test-card) | State a hypothesis, test, measure and success threshold before running the experiment. | Published 2015-03-05; official article read 2026-12-21 |
| [Strategyzer: Capture customer insights and actions with the Learning Card](https://www.strategyzer.com/library/capture-customer-insights-and-actions-with-the-learning-card) | Record observations, learning and resulting actions after a test. | Published 2015-03-09; official article read 2026-12-21 |
| [Sequoia: Writing a Business Plan](https://sequoiacap.com/article/writing-a-business-plan) | Cover problem, solution, timing, market, alternatives, business model and team. | Publication date not shown; official guide read 2026-12-14; a pitching checklist, not proof of demand |
| [NFX: The 4 Signs of Founder-Market Fit](https://www.nfx.com/post/4-signs-founder-market-fit) | Consider founder motivation, story, personality and experience alongside the market. | James Currier, February 2020; read 2026-12-14 |
