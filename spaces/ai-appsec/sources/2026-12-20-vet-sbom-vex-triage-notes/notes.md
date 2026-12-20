# Working notes: vetting SBOM and VEX exploitability triage on Kev

- **Date:** 2026-12-20
- **Report:** [2026-12-20-vet-sbom-vex-triage.md](../../reports/2026-12-20-vet-sbom-vex-triage.md)
- **Source idea:** opportunity 6 in the [Gemini output](../../../physical-ai/sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md) (unverified import).
- **Method:** one session of desk research. About 30 web searches and 20 page opens. No buyer or vendor contact.

## How pages were read

- Pages were read through a summarising fetch tool, so quotes are short and some are paraphrase. Search results came back as summaries; anything seen only there is marked "snippet" in the report.
- **CISA KEV feed:** downloaded the JSON feed and counted `dateAdded` directly. Feed released 2026-12-18, 1,861 entries. By year: 2021: 311, 2022: 555, 2023: 187, 2024: 186, 2025: 245, 2026: 377 (to 2026-12-18). 2026-01-01 to 2026-11-27: 324. To 2026-11-30: 326.
- **CRA text:** EUR-Lex returned an empty page three times (HTML, ELI, and the Commission guidance C/2026/6013). Articles 13, 14, 31 and 71 were read in full on a third-party mirror that labels them "Final Text". The mirror's Annex I page is the **2022 proposal** text, not the final one, so Annex I wording in the report is marked as proposal wording. Annex VII and Article 64 were not opened.
- **Red Hat docs:** the Exploit Intelligence Guide and admin guide returned HTTP 403. The Red Hat blog (2026-07-17) was opened. Docs content is from search snippets.
- **NVIDIA blueprint page:** opened but rendered navigation only. Content is from search snippets.
- **The Register (2026-02-24) on Dependabot noise:** redirected to a paywall host; not followed. Not used as evidence.
- **GitHub Dependabot docs:** opened; the page does not list dismissal reasons. The reason list is therefore not cited.

## Searches run (topics)

1. AI VEX generation and "not affected" justification, by vendor.
2. NVIDIA vulnerability-analysis blueprint.
3. CRA Article 14 reporting date and Annex I Part II.
4. CISA KEV 2026 additions.
5. Vicarius 2026 survey.
6. Air-gapped / self-hosted / bring-your-own-model SCA triage.
7. Red Hat Exploit Intelligence (twice).
8. Vendor AI triage and false-positive figures (twice).
9. Empirical studies of VEX consistency.
10. LLM reachability and exploitability benchmarks.
11. AppSec alert-fatigue surveys 2026.
12. Hardened images and VEX feeds (Chainguard, Minimus, Docker).
13. Enterprise policies on sending code to hosted LLMs.
14. Endor Labs deployment and VEX export.
15. Anchore and Dependency-Track VEX audit trail.
16. ENISA / BSI / Commission CRA guidance on exploitable vulnerabilities (twice).
17. YC and seed-stage VEX startups.
18. Reachability coverage limits by language.
19. Kev model listing.
20. Dependabot dismissal studies.

## Searches that returned nothing useful (not proof of absence)

- Anchore Enterprise VEX and air-gap behaviour.
- Aikido AutoTriage, Snyk 2026 AI reachability, an Endor Labs AI triage agent for SCA.
- Endor Labs on-prem or self-hosted deployment (only a competitor's page calls it SaaS).
- Independent (non-vendor) 2026 practitioner survey on SCA noise. SANS and ESG items surfaced without figures.
- Any study of how good historical suppressions are as training labels.
- Any small or open-weight model result on exploitability triage.
- Reachability for C/C++, OS packages and container base layers.
- A YC 2025–2026 company doing VEX automation.

## Things I chose not to claim

- Annex I Part I(2)(a) final wording ("without known exploitable vulnerabilities"): recalled, not opened in final text. Reported as proposal wording only.
- Article 64 fine levels: one snippet from a Cloud Security Alliance note. Marked snippet.
- DORA 4-hour/72-hour windows in the Gemini text: not checked. DORA concerns ICT incidents at financial entities, not VEX statements (my reading, unverified).
- Kev figures (context window, knowledge score, calibration, injection): taken from the repo's 2026-12-19 reports and the Gemini output. Not rechecked.

## Reasoning notes

- The pitch's four inputs (advisory, SBOM entry, config snippet, vendor VEX claim) do not include the code or call graph. Reachability is decided by the call graph. So the model would be judging reachability from text that cannot contain the answer.
- The honest residue for a text model is "which supplier statement to believe". The December 2026 VEX study shows that statements are mostly unexplained, so there is little prose to adjudicate. The Docker/Chainguard glibc dispute shows the right answer needed a fact about the binary (was the fix applied), not better reading.
- CRA cuts against confident auto-suppression: a wrong "not affected" is a compliance exposure, and the record must be kept for ten years. That favours deterministic evidence plus sign-off.
- Two reshapes considered and not recommended as Kev ideas: (a) verifying supplier VEX claims, which is binary and patch analysis; (b) a CRA exploitability record for PSIRT teams, which is the buyer row already in the domain evaluation and is a record product, with no need for a decision model.
