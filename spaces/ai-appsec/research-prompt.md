I'm exploring startup opportunities in application security now that attackers use AI. Research this deeply and write a sourced report.

## Context and starting question

AI is making attacks on applications faster, cheaper and more numerous. Today's application security is mostly a defensive loop: find vulnerabilities, prioritize them, patch them, and block known attack patterns at runtime. My concern is that this loop can't keep up when attackers have AI, and that "playing defense" won't cut it. What is missing? Do we need a paradigm shift in how application security works after AI, and if so, which one?

Don't just list AI-powered versions of today's tools (AI code scanning, AI pentesting). Test whether those are enough, and identify what would actually change the attacker–defender asymmetry: the attacker needs one hole, the defender has to close them all. If the evidence says today's approach plus AI is enough, say so plainly.

## Questions

1. **What actually changed on offense?** Documented evidence of AI's effect on attacks against applications: attack volume, time from disclosure to exploitation, AI-generated exploits, AI-found vulnerabilities, automated reconnaissance, attacks on APIs and business logic. Which application attack classes grew most? Separate documented incidents and measured data from vendor claims.
2. **Where does today's model break?** Measure each stage of the find → triage → fix → deploy → block loop against AI-speed attacks: time to remediate, vulnerability backlogs and the share of findings never fixed, patch adoption lag, false-positive load, legacy apps that can't be patched. Which stage is the binding constraint?
3. **AI on defense today.** AI code review, AI static analysis with automatic fixes, autonomous pentesting, large-scale AI vulnerability discovery (e.g. the DARPA AI Cyber Challenge and AI-lab or vendor programs), AI triage, virtual patching. Is defender AI closing the gap, and where does it fall short? Does AI favor attackers or defenders, or help both equally?
4. **Candidate paradigm shifts.** For each: what it is, how it changes the asymmetry, evidence that it works, maturity, cost, and who is building it.
   - **Secure by construction:** eliminate whole bug classes instead of finding bugs (memory-safe languages, safe-by-default frameworks and APIs, AI-assisted formal verification, AI-assisted migration of legacy code).
   - **Compartmentalization by default:** sandboxing, capability-based design and least privilege, so one exploit gains the attacker little.
   - **Moving-target and ephemeral systems:** rebuild instead of patch, short-lived infrastructure, randomization that makes reconnaissance go stale.
   - **Deception and counter-AI:** canaries, honeypots and decoy endpoints or data, and defenses that exploit the weaknesses of AI attack agents (for example, manipulating them through what they read).
   - **Continuous self-testing and self-healing:** applications that are attacked and patched continuously by their own agents.
   - **Choke points outside the app:** abuse monitoring by AI model providers, identity, network-level controls.
   - Any other shift the evidence supports.

   Cover lawful approaches only; note where "going on offense" (e.g. hacking back) is illegal.
5. **Why hasn't this happened already?** For each shift, what held it back (cost, legacy code, performance, developer friction, incentives, liability), and what is changing now: AI lowering the cost of rewrites and verification, regulation and guidance (e.g. CISA Secure by Design, the EU Cyber Resilience Act), software liability, cyber-insurance requirements?
6. **Market map and buyers.** Who is here for each shift and for AI application-security tools: funding, acquisitions and failures since 2023, pricing, and where the gaps are. Compare possible buyers (enterprise application-security teams, engineering and platform leaders, startups with no security staff, regulated industries). Compare a horizontal tool with a vertical start and say where the evidence points. Estimate reachable market as buyers × plausible annual spend, with ranges and stated assumptions; total industry spend is not addressable revenue.
7. **Where's the opening?** Propose 3–5 buyer/problem opportunities, each written as: "For [specific buyer], when [workflow], [problem] causes [measurable cost]; today they use [alternative]." For each, give a possible first product, why now, competition, how to reach first customers, and what would kill it.

Out of scope: securing AI apps and agents themselves (prompt injection, agent permissions), except as a weakness of AI attack agents; and data-layer controls that limit what a compromised app can read, which are researched separately.

## Sources

- Prefer primary, dated sources: breach and exploitation reports with stated methodology (e.g. Verizon DBIR, Mandiant M-Trends, VulnCheck, CISA KEV data), government guidance and regulatory texts, AI labs' and security vendors' threat reports, DARPA and academic research (security and programming-language venues), remediation and backlog studies, vendor documentation and pricing, funding announcements.
- Use practitioner communities (r/netsec, r/AskNetsec, r/devsecops, Hacker News, OWASP) for real pain points and the words practitioners use.
- AI-attack claims are often marketing. Separate documented incidents from vendor claims and speculation, and count several articles repeating one announcement as one source.
- Prioritize 2024–2026 data. Date every claim, flag data that is old or estimated, and separate facts from opinion.
- Do not assess founder fit; leave it Unknown. Do not add up scores or rank ideas by total.

## Output format

Markdown, in exactly this structure:

```
# <Report title>

- **Space:** ai-appsec
- **Date:** <today, YYYY-MM-DD>
- **Type:** domain evaluation
- **Status:** draft

## Summary
<≤5 bullets. The first bullet answers: is today's application security plus AI enough against AI-driven attacks, or is a paradigm shift needed, and which one?>

## Question

## Findings
<one subsection per question 1–6>

## Verdict
<Is a paradigm shift needed: yes / partly / no, with the evidence. Rank the candidate shifts by strength of evidence and say which hold up.>

## Assessment
| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Potential | Low / medium / high / unknown | | Low / medium / high |
| Entry difficulty | Low / medium / high / unknown (high = harder) | | Low / medium / high |
| Founder fit | Unknown | Not assessed: no founder information provided | — |

## Buyer/problem opportunities
| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
| --- | --- | --- | --- | --- |

## Evidence
| Claim | Source (link) | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |

## Implications

## Open questions
<What needs customer conversations rather than desk research to answer?>

## Next step
<The cheapest useful next research step, and why.>
```
