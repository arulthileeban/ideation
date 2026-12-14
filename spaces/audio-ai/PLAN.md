# Audio AI content split plan

- **Date:** 2026-12-14
- **Status:** Content split implemented; source verification and customer discovery remain open research.
- **Input:** User-provided “The Audio AI Ecosystem as of December 2026.”
- **Goal:** Turn the long ecosystem draft into navigable, dated research files while preserving the source and distinguishing evidence from interpretation.

## File responsibilities

| File | Responsibility | Original content / line range |
| --- | --- | --- |
| [README.md](README.md) | Working thesis, scope, unvetted candidates, questions and navigation | Synthesis of executive summary and opportunities; no new market conclusions |
| [Ecosystem and players](reports/2026-12-14-ecosystem-and-players.md) | Entry report, ecosystem diagram, company map and competitive assessment | Executive summary; Ecosystem map and major players, lines 2–99 |
| [Technical primitives and value chain](reports/2026-12-14-technical-primitives-and-value-chain.md) | Signal representations, codec tokens, training, serving, transport, agents and MLOps | Technical primitives and the value chain; From data to deployed audio intelligence, lines 101–177 |
| [Products, models and datasets](reports/2026-12-14-products-models-and-datasets.md) | Product taxonomy, open model/data inventory and licensing notes | Product areas; Representative open models and datasets, lines 178–212 |
| [Evaluation and observability](reports/2026-12-14-evaluation-and-observability.md) | Metrics, benchmark limits and agent evaluation dimensions | Benchmarks and why they are inadequate, lines 213–237; related MLOps discussion stays in technical report |
| [Economics and distribution](reports/2026-12-14-economics-and-distribution.md) | Commercial models, price claims, defensibility and consolidation timeline | Economics, distribution and competitive dynamics, lines 238–272 |
| [Rights, consent and authenticity](reports/2026-12-14-rights-consent-and-authenticity.md) | Legal/standards references, consent lifecycle, creative rights and deepfake defense | Regulation, IP, consent and deepfakes, lines 273–312 |
| [Opportunities and forecasts](reports/2026-12-14-opportunities-and-forecasts.md) | Unsolved problems, all eight opportunity hypotheses and all nine forecasts | Unsolved problems, startup opportunities and forecasts, lines 313–361 |
| [Source register](sources/README.md) | Provenance, original 20-source roster, resolved links, check limits and verification backlog | Prioritized primary and official sources, lines 362–405 |
| [Original text](sources/2026-12-14-audio-ai-ecosystem.txt) | Exact, immutable import for tracing edits and recovering original formatting | Full attachment, including title and flattened diagram artifacts |

Line ranges refer to the archived text. The seven reports own separate source sections; the executive summary intentionally recaps the other topics. Every substantive source line is assigned above, and the archive preserves the entire input.

## Implementation checklist

- [x] Inspect the existing space and repository report conventions.
- [x] Preserve the attachment byte-for-byte in `sources/`.
- [x] Create seven dated draft reports using the report template's metadata and sections.
- [x] Restore flattened tables and reconstruct the ecosystem, codec, agent and consent diagrams in Mermaid.
- [x] Retain the company inventory, resource inventory, evaluation dimensions, opportunity hypotheses and forecast confidence levels.
- [x] Add report Evidence tables with source links, receipt/check dates and explicit verification scope.
- [x] Resolve a limited set of primary technical, vendor, policy and provenance sources; retain unresolved bibliography entries.
- [x] Populate the space overview and all eight unscored candidates.
- [x] Link every report from the space README and set Audio AI to `exploring` in both indexes.
- [x] Check source-section coverage, archive byte equality, local links, report sections, table widths and code fences; complete an independent coverage review.

## Editorial and evidence rules

1. Use `README.md` for orientation and navigation; keep detailed research in dated reports.
2. The text's claimed December 2026 snapshot and the 2026-12-14 receipt date are different. Original author/publication date and URL are unknown.
3. Attribute imported narrative to the supplied draft. Its use of “Established fact” is an assessment, not a verification result; the organized version labels it accordingly.
4. A checked reference supports only the claim listed in its Evidence row. Distinguish direct-document checks, official search excerpts, company claims, analysis, hypotheses and forecasts.
5. Preserve exact prices, model versions, dates and transaction descriptions as source claims until verified. An acquisition announcement does not establish closing. Check artifact-specific licenses separately from code availability.
6. The C2PA reference was clarified: the 2.5 index links to music guidance hosted under 2.4. The rights report also avoids treating a historical Copyright Office recommendation as proof of current law.
7. Add future research as new dated reports, link it in the space README and update the root latest-report link. Preserve this imported baseline rather than overwriting it.
8. Keep candidate scores empty until evidence supports the rubric. Shortlist, park and reject decisions remain the user's and require approval before adding a binding `DECISIONS.md` entry.

## Follow-up research plan

| Step | Deliverable | Completion criterion |
| --- | --- | --- |
| Verify decision-relevant claims | New dated evidence update | Exact source URL, source/effective date, version, quoted scope and caveats for each claim used in a candidate thesis |
| Validate buyer pain | Customer-discovery report | Documented workflow, failure cost, current workaround/spend, budget owner and procurement constraints |
| Compare a narrow prototype | Technical/evaluation report | Representative consented test set; task success, entity errors, timing, cost and failure analysis against a baseline |
| Score candidates | Evidence-backed idea scorecards | Reasons linked to evidence for the template's criteria; unknowns left explicit |
| Make a portfolio decision | Proposed decision entry | User-selected outcome and revisit trigger, approved before insertion |

The remaining items are new research. They do not block completion of the requested content organization.
