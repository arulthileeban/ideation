I'm exploring startup opportunities in protecting data against AI-driven cyber attacks. Research this deeply and write a sourced report.

## Context and starting hypothesis

AI is making attacks faster and cheaper: finding vulnerabilities, writing exploits, running phishing and intrusion at scale. Securing every application against that looks like a race defenders lose. My hypothesis: instead of chasing application security, keep sensitive data at enough distance from applications that even a fully compromised app, or an AI agent hijacked by prompt injection, cannot reach or bulk-extract the raw data.

Treat this as something to test, not a given. The obvious weak spot: anything an app can legitimately read, an attacker who controls the app can ask for. So "distance" only works if the app holds less (tokens instead of values), gets narrower access (per-user, purpose-bound, rate- and volume-limited), or computes without seeing the data, while a separate data layer decides and detects. Find out which of these hold up in practice, and say plainly where the idea fails.

## Questions

1. **Is the premise right?** What is documented, not just claimed, about AI changing attack speed, scale and cost: time from disclosure to exploitation, AI-found vulnerabilities, AI-assisted intrusions reported by governments, threat-intel teams and AI labs. Separately: which paths actually lead to data loss today (application exploits, stolen credentials, misconfigured cloud storage, compromised SaaS or third parties, insiders)? For major 2023–2026 breaches, would keeping data at a distance from the app have stopped or limited the loss?
2. **What can "distance" mean?** Map the patterns: tokenization and data vaults; field-level, client-side and queryable encryption; confidential computing and enclaves; privacy-enhancing tech (multi-party computation, homomorphic encryption, differential privacy, clean rooms); data-access brokers that enforce per-user, purpose-based, rate- and volume-limited access with detection at the data layer; just-in-time access with no standing credentials; egress controls; isolated, immutable backups; interfaces that return answers instead of raw records. For each: what attack it stops, what it doesn't, performance and developer cost, and real adoption.
3. **Does it survive a compromised app?** How do the best designs bound the blast radius when the app itself is controlled by an attacker: passing the end user's identity through to the data layer instead of using a service account, caps on bulk reads, step-up approval, anomaly detection on access patterns. Find case studies where an app or vendor was breached but the data stayed safe because of such controls, and cases where these controls failed.
4. **AI agents and LLM apps.** Agents and RAG systems are being given broad access to company data, and prompt injection can turn them into exfiltration tools. Does the "distance" model fit agents naturally (brokered, scoped, logged access per task)? What do current agent and tool-access protocols do about data access? Who is building this, and how far along are they?
5. **Why hasn't data-centric security already won?** The idea is old (rights management, tokenization for card payments, format-preserving encryption). What held it back: performance, search and analytics on protected data, key management, developer friction, legacy systems, cost? What has changed now: AI attack pressure, agents needing data, regulation (e.g. PCI DSS 4.0, DORA, SEC incident disclosure, privacy laws), cyber-insurance requirements, cloud data platforms?
6. **Market map.** Who is here: data security posture management, tokenization and vault vendors, data-access governance, encryption and key management, confidential computing, backup and cyber-resilience, and AI/agent security startups. Include funding, acquisitions and failures since 2023, pricing models, who buys (CISO, data/platform teams, compliance), and where the gaps are. Estimate reachable market as buyers × plausible annual spend, with ranges and stated assumptions; total industry spend is not addressable revenue.
7. **Where's the opening?** Propose 3–5 buyer/problem opportunities, each written as: "For [specific buyer], when [workflow], [problem] causes [measurable cost]; today they use [alternative]." For each, give a possible first product, why now, competition, how to reach first customers, and what would kill it.

## Sources

- Prefer primary, dated sources: breach reports with stated methodology (e.g. Verizon DBIR, IBM Cost of a Data Breach, Mandiant M-Trends), government advisories (CISA, NCSC, ENISA), AI labs' and security vendors' threat reports, NIST guidance, regulatory texts, SEC incident filings, breach post-mortems, vendor documentation and pricing, funding announcements.
- Use practitioner communities (r/cybersecurity, r/netsec, Hacker News, vendor forums) for real pain points and the words practitioners use.
- AI-attack claims are often marketing. Separate documented incidents from vendor claims and speculation, and count several articles repeating one announcement as one source.
- Prioritize 2024–2026 data. Date every claim, flag data that is old or estimated, and separate facts from opinion.
- Do not assess founder fit; leave it Unknown. Do not add up scores or rank ideas by total.

## Output format

Markdown, in exactly this structure:

```
# <Report title>

- **Space:** ai-attack-data-protection
- **Date:** <today, YYYY-MM-DD>
- **Type:** domain evaluation
- **Status:** draft

## Summary
<≤5 bullets. The first bullet answers: can keeping data at a distance from apps protect it against AI-driven attacks, and in what form?>

## Question

## Findings
<one subsection per question 1–6>

## Hypothesis verdict
<Confirmed / partly / rejected, with the evidence. Say which forms of "distance" hold up and which don't.>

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
