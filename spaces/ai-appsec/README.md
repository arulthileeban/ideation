# AI-based security for applications

> Original prompt: "AI based Security for applications"

**Status:** exploring

## Thesis

**Starting question (to test):** AI is sharply increasing attacks on applications. Today's find → fix → block loop is defensive and may not keep up. What is missing: is AI added to today's tools enough, or does application security need a paradigm shift after AI?

## Scope

- **In:** AI used to secure ordinary applications, across the whole lifecycle (no stage narrowed yet); paradigm shifts that change the attacker–defender asymmetry.
- **Out:** Securing AI apps and agents themselves (prompt injection, agent permissions), except as a weakness of AI attackers; data-layer controls (covered in [data protection](../../archive/ai-attack-data-protection/)).
- **Buyer:** open; research to rank. Horizontal vs vertical: compare both.
- **Overlaps with:** [Data protection against AI-based cyber attacks](../../archive/ai-attack-data-protection/) (shared buyer: security teams), [Dynamic software workflows](../../archive/dynamic-software-workflows/) (security of self-modifying software)

## Initial angles (unvetted)

- Secure by construction: AI-assisted migration to memory-safe code and formal verification, removing bug classes instead of finding bugs
- Compartmentalization by default, so one exploit gains the attacker little
- Deception and counter-AI: decoys and traps aimed at AI attack agents
- Continuous self-testing and self-healing: apps attacked and patched by their own agents
- AI code review and autonomous pentesting that ship verified fixes, not findings

## Key questions

- Who has the pain, how bad is it, and what do they pay to deal with it today?
- Why now — what changed (tech, cost, regulation, behaviour) that makes this possible or urgent?
- Who is already here (incumbents, funded startups, open source), and where are the gaps?
- What is the narrowest wedge we could win first, and how do we reach those buyers?
- What would make this space a "no"?

## Candidate ideas

| Idea | One-liner | Score | Status |
|------|-----------|-------|--------|

## Reports

- [2026-12-20 — Vet: PSIRT security-report intake gate](reports/2026-12-20-vet-psirt-intake-gate.md) (idea vetting, draft; round 1 of the [physical-ai decision-model hunt](../physical-ai/reports/2026-12-20-decision-hunt.md); nearest miss, does not survive as pitched: no incumbent found, but the Commission says makers need not monitor support channels and legal may not want the record; [notes](sources/2026-12-20-vet-psirt-intake-gate-notes/notes.md))
- [2026-12-20 — Vet: SBOM and VEX triage on a local decision model](reports/2026-12-20-vet-sbom-vex-triage.md) (idea vetting, draft; Gemini pick 6 from the [physical-ai Kev opportunities scan](../physical-ai/reports/2026-12-20-gemini-kev-opportunities.md); does not survive: call graphs and shipped AI agents such as Red Hat Exploit Intelligence already make the call, and text inputs leave out the code that decides it; [notes](sources/2026-12-20-vet-sbom-vex-triage-notes/notes.md))
- [2026-12-16 — Post-AI application security, validated: move fix work off app teams, shrink exposure, and make access control structural](reports/2026-12-16-post-ai-appsec-domain-evaluation-validated.md) (domain evaluation, draft; validates and supersedes the report below)
- [2026-12-16 — After AI offense: application security's bottleneck moves from finding bugs to fixing and removing them](reports/2026-12-16-post-ai-appsec-domain-evaluation.md) (domain evaluation, draft; from [research-prompt.md](research-prompt.md))
