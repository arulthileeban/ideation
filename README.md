# ideation

Exploring problem spaces for a startup. Each space gets its own folder holding an overview and dated research reports.

## Spaces

| # | Space | Status | Latest report |
|---|-------|--------|---------------|
| 1 | [Dynamic software workflows](spaces/dynamic-software-workflows/) | not started | — |
| 2 | [Data protection against AI-based cyber attacks](spaces/ai-attack-data-protection/) | not started | — |
| 3 | [AI-based security for applications](spaces/ai-appsec/) | not started | — |
| 4 | [Interfaces for AI](spaces/ai-interfaces/) | not started | — |
| 5 | [Smart homes / IoT / physical AI](spaces/physical-ai-iot/) | not started | — |
| 6 | [Audio AI](spaces/audio-ai/) | not started | — |

Status values: `not started` → `exploring` → `shortlisted` | `parked` | `rejected`.

## Layout

```
spaces/<slug>/
  README.md                         overview: thesis, scope, questions, candidate ideas, report list
  reports/YYYY-MM-DD-<topic>.md     one file per piece of research
templates/
  space-readme.md                   starting point for a new space
  report.md                         starting point for a report
  idea-scorecard.md                 rubric for comparing candidate ideas
DECISIONS.md                        binding decisions (shortlist, park, reject) with revisit triggers
```

## Workflow

1. Pick a space; set its status to `exploring` here and in its README.
2. Copy `templates/report.md` to `spaces/<slug>/reports/YYYY-MM-DD-<topic>.md` and fill it in.
3. Link the report from the space README and update **Latest report** above.
4. Score candidate ideas with `templates/idea-scorecard.md`.
5. Record shortlist / park / reject calls in `DECISIONS.md`.

New space: copy `templates/space-readme.md` to `spaces/<slug>/README.md`, create `spaces/<slug>/reports/`, add a row above.
