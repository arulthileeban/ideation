# After AI Offense: Application Security's Bottleneck Has Moved from Finding Bugs to Fixing and Removing Them

- **Space:** ai-appsec
- **Date:** 2026-12-16
- **Type:** domain evaluation
- **Status:** draft

## Summary
- **Today's application security plus AI is not enough, but the needed shift is narrower than "a new paradigm."** AI has made *finding* vulnerabilities nearly free for both sides. The binding constraint is now fix-and-deploy throughput plus the pre-patch window. Anthropic's first Project Glasswing update (May 22, 2026) says "the relative ease of finding vulnerabilities compared with the difficulty of fixing them amounts to a major challenge for cybersecurity." The shift that holds up is from "find and block" to "remove bug classes and make fixes ship automatically": secure-by-construction (memory-safe and safe-by-default code, AI-assisted migration), rebuild-instead-of-patch delivery, and exposure reduction for code that cannot be fixed in time.
- Offense changed in speed and scale more than in kind. Exploitation is now the top breach entry point (31% of breaches in the 2026 Verizon DBIR, up from 20%).\[1\] Google Cloud's M-Trends 2026 announcement (Mar 2026, 500,000+ incident-response hours) says "mean time to exploit vulnerabilities dropped to an estimated -7 days" for 2025. AI-orchestrated intrusions are documented (Anthropic's GTG-1002, Sept 2025).\[2\] The UK NCSC's Annual Review 2026, "The State of the Cyber Nation" (Nov 3, 2026), states that "none of the observed uses of AI enabled a novel class of attack," and in-the-wild zero-day counts stayed within their historical band.
- Defender AI is winning the discovery race and losing the remediation race. On AIxCC, DARPA I2O director Kathleen Fisher said "it took like $152 per successful task" (Voices from DARPA Ep. 89, Sept 22, 2025), and Glasswing partners found 10,000+ high/critical bugs in a month.\[3\] Yet Anthropic's coordinated-disclosure dashboard (quoted on oss-security, May 23, 2026) shows only 97 of 1,596 disclosed vulnerabilities across 281 open-source projects patched "to our knowledge," about 6%. Cyentia/Veracode's 2026 State of Software Security finds the median application fixes 4.4% of its flaws each month, with only the top fifth fixing more than 10%. AI "slop" ended curl's bug bounty. AI currently helps both sides, but it widens the gap wherever fixing is manual.
- Candidate shifts ranked by evidence: (1) secure-by-construction is strongest; Google's Security Blog ("Rust in Android: move fast and fix things," Jeff Vander Stoep, Nov 2025) reports Android "memory safety vulnerabilities falling below 20% of total vulnerabilities for the first time," down from 76% in 2019; (2) automated rebuild/update plus exposure reduction is strong (government guidance, DBIR remediation data); (3) model-provider choke points are real but leaky; (4) continuous AI self-testing and fixing is real but human-gated; (5) compartmentalization is plausible but was not measured in this research; (6) deception and counter-AI is lab-stage; (7) moving-target defense is unproven here.
- The startup opening is in the *fix and remove* half of the loop, sold vertically: verified dependency/upgrade remediation for platform teams, verified virtual patching and exposure reduction for unpatchable apps, CRA-driven memory-safe migration for device makers, and authorization/business-logic testing for API-heavy regulated firms. Horizontal AI scanning is being commoditized by GitHub, OpenAI, Anthropic and Google.

## Question
AI makes attacks on applications faster, cheaper and more numerous, while application security remains a defensive find → triage → fix → deploy → block loop. Can that loop, augmented by AI, keep up? If not, what is missing, and which paradigm shift (if any) changes the attacker–defender asymmetry, in which the attacker needs one hole and the defender must close them all? Where does that leave a startup: which buyers, which problems, and how big is the reachable market?

## Findings

### 1. What actually changed on offense

**Documented, measured data (highest confidence):**
- **Exploitation became the #1 breach vector.** The 2026 Verizon DBIR (published May 2026, covering Nov 2024–Oct 2025) found vulnerability exploitation in 31% of breaches, overtaking credential abuse (13%) for the first time in 19 years.\[4\] The 2025 DBIR had it at 20%, a 34% year-on-year rise, with edge/VPN devices growing from 3% to 22% of exploitation targets.\[5\]
- **AI use by attackers is measured, not just claimed.** Verizon worked with Anthropic's Safeguards team on 793 threat actors flagged for misuse (Mar 2025–Feb 2026). The median actor used AI across 15 ATT&CK techniques. Of AI-assisted initial access, 44% mapped to phishing and 32% to vulnerability exploitation. Verizon's framing is that AI is a force multiplier on known craft, not a new attack surface.\[6\]
- **Time-to-exploit went negative on average.** Google Cloud's M-Trends 2026 announcement (Mar 2026, based on 500,000+ incident-response hours) states that "mean time to exploit vulnerabilities dropped to an estimated -7 days" for 2025, versus 63 days in 2018 and about −1 day in 2024. Exploits were the top initial infection vector for the sixth year running (32%). Caveat: this is a mean over an incident-response-skewed population, and Mandiant changed the metric's definition over time, so the trend is directionally solid but the exact number should not be over-read.\[7\]
- **Zero/one-day share rose; overall cadence did not explode.** VulnCheck's State of Exploitation 2026 found 884 newly exploited CVEs in 2025 (up about 15%), with 28.96% exploited on or before CVE publication (23.6% in 2024). Yet it calls time-to-exploitation patterns "highly consistent" with 2024.\[8\]\[9\] 81% of CVEs first exploited in 2025 were disclosed before 2025, so old bugs still dominate.\[10\]
- **Zero-day volume stayed in-band.** Google Threat Intelligence Group's "2025 Zero-Days in Review" (Mar 5, 2026) states that "GTIG tracked 90 zero-day vulnerabilities exploited in-the-wild in 2025." That is inside the 60–100 band seen since 2021, with a record 48% (43) aimed at enterprise products. SafeBreach (Aug 2026) separately reports that fewer than 200 of about 46,000 published CVEs were publicly credited to AI-assisted discovery.
- **APIs and business logic grew fastest among application attack classes.** Akamai's 2026 SOTI telemetry shows daily API attacks per organization up 113% (121 to 258). The share involving unauthorized workflows/abnormal activity rose from 30% to 61%.\[11\] Thales/Imperva's 2026 Bad Bot Report finds bots at 53% of web traffic and business-logic abuse in 21% of bot attacks.\[12\]\[13\] This is vendor telemetry with a stated scope but proprietary methodology; treat the direction as reliable and the magnitudes as vendor-specific.

**Documented incidents (credible, single-source attributions):**
- **GTG-1002 (Anthropic, Nov 2025).** A suspected Chinese state group jailbroke Claude Code through "security assessment" role-play. It ran reconnaissance, exploitation, lateral movement and exfiltration against about 30 organizations, with AI doing an estimated 80–90% of tactical work and humans at about 4–6 decision points.\[14\] Independent researchers questioned the autonomy figure, and Anthropic noted AI hallucinations limited the operation.\[2\]\[15\]
- **FortiGate campaign (Amazon Threat Intelligence, early 2026).** A single low-to-medium-skill actor used LLMs (reportedly open-weight DeepSeek plus Claude Code via MCP) to compromise 600+ firewalls across 55 countries in five weeks.\[16\] This is edge infrastructure, not application code, but it shows the scale effect.

**Capability demonstrations (real, but not evidence of in-the-wild impact):**
- Claude Mythos Preview (announced Apr 2026) found long-lived bugs in FreeBSD, OpenBSD and FFmpeg. Per SafeBreach's summary, on a Firefox JS-engine exploitation benchmark it produced 181 working exploits versus 2 for the previous model. The UK AISI reported 73% on its expert-tier tasks, with GPT-5.5 at 71.4%. AISI's broader estimate is that autonomous cyber capability doubles every 4.7 months (as reported by SafeBreach).\[7\]

**Vendor claims and speculation to discount:** These include claims that "AI cut exploit windows from months to hours" (vendor paraphrases of the DBIR), "patch-based defense is dead" headlines, and a reported July 2026 autonomous AI breach of Hugging Face, which I found only in a single vendor blog and could not verify.\[7\]\[17\]\[18\] Several "AI-driven" incident roundups are aggregator content repeating one announcement.

**Net:** Offense gained speed, scale and lower skill requirements. Exploitation of known and newly found bugs, especially at the edge and via APIs/business logic, grew most. The NCSC's Annual Review 2026, "The State of the Cyber Nation" (Nov 3, 2026), states that "none of the observed uses of AI enabled a novel class of attack." The threat is volume and tempo against an old, unfixed attack surface.

### 2. Where today's model breaks

| Loop stage | Measured performance | Verdict |
| --- | --- | --- |
| **Find** | Glasswing: 10,000+ high/critical bugs from about 50 partners in about 7 weeks. Anthropic's scan of 1,000+ OSS projects produced 23,019 findings (6,202 high/critical).\[19\] AIxCC: 86% of planted bugs found.\[20\] | No longer a constraint. Abundance is the problem. |
| **Triage** | curl: confirmed-vulnerability rate fell from >15% to <5% of reports in 2025, at 30 min–3 h for 3–4 people per report. The bounty ended Jan 31, 2026. Veracode says only 11.3% of flaws pose real-world danger.\[21\] | Strained. AI-generated noise (and signal) overwhelms human verification. |
| **Fix** | Cyentia/Veracode SoSS 2026 (1.6M apps, 141M findings): median fix half-life of 243 days. Third-party/SCA half-life is 358 days. The median application fixes 4.4% of its flaws each month; only the top fifth fix more than 10%. 82% of orgs carry security debt (>1 year old) and 60% carry *critical* debt (up from 40%). Third-party code is 66% of critical debt. | **Binding constraint.** |
| **Deploy/patch adoption** | DBIR 2026: 43-day median to fully remediate KEV vulns, and only 26% fully remediated.\[22\] DBIR 2025: edge devices had a 32-day median and 54% full remediation.\[23\] Glasswing: Anthropic's disclosure dashboard (quoted on oss-security, May 23, 2026) showed 97 of 1,596 disclosed vulnerabilities patched "to our knowledge," about 6%. | **Co-binding.** Patches exist but do not ship. |
| **Block** | Mean time-to-exploit of −7 days means blocking must work *before* a patch exists. 61% of API attacks now abuse legitimate workflows that signature-based WAFs do not see. | Weak for logic abuse; useful only as a bridge. |

**The binding constraint is fix + deploy, especially for third-party code and code you don't own.** Discovery is the stage AI accelerated most, which makes the imbalance worse. The NCSC (May 1, 2026, "Prepare for a vulnerability patch wave") explicitly anticipates a surge of updates "across all severities" as AI exhumes technical debt. Its prescription is operational: reduce internet-facing exposure, patch external systems first, replace out-of-support kit, and "update by default."\[24\]\[25\] Legacy apps that cannot be patched fall outside the loop entirely. For them, the only levers are exposure reduction, compensating controls, or replacement.

### 3. AI on defense today

- **Large-scale AI discovery and patching works in competition and in programs.** DARPA AIxCC (final Aug 2025) covered 54M lines of code. Systems found 54 synthetic bugs and patched 43 (DARPA materials cite 63 challenges; the Voices from DARPA podcast cites 70 inserted vulnerabilities), and found 18 real zero-days, patching 11. Average patch time was about 45 minutes; DARPA I2O director Kathleen Fisher said "it took like $152 per successful task" (Voices from DARPA Ep. 89, Sept 22, 2025). Trail of Bits' second-place Buttercup cost about $181 per point using only non-reasoning models.\[26\] Google's CodeMender upstreamed 72 fixes in six months (announced Oct 2025) and reached public preview in July 2026. OpenAI's Aardvark became Codex Security (research preview, Mar 6, 2026).\[27\]\[28\] Anthropic shipped Claude Code Security around the same time.\[29\]
- **Where it falls short:**
  1. **Human gates remain.** CodeMender patches are reviewed by humans before upstreaming, and OpenAI's docs say Codex Security fixes are "proposed for review."\[27\]\[30\]
  2. **Verification cost.** curl's experience and the reported Mythos signal rate on curl (one confirmed of five flagged, secondary source) show that triage is now the scarce resource.\[31\]\[32\]
  3. **AI-written code adds flaws.** DryRun Security's March 2026 test found 87% of 30 agent-generated PRs introduced at least one vulnerability.\[29\] Veracode found AI-generated code failed XSS tests in 85% of cases.\[33\]
  4. **Benchmarks overstate.** One 2026 arXiv survey notes LLM vulnerability-detection F1 drops from 68% to 3% once mislabeled and leaked data are removed.\[34\]
- **Does AI favor attackers or defenders?** Discovery helps both roughly equally, and defenders currently have privileged access to the best models (Glasswing, Cyber Verification Program, GPT-5.5 Cyber). Exploitation favors attackers, because they need one working exploit and can operate without review gates. Remediation favors defenders *only where fixes can be shipped automatically*, as in the AIxCC setting and one reported in-house defense factory with a 0.53% fix rollback rate (vendor-reported).\[30\] The asymmetry therefore shifts toward defenders who own their code and pipelines and toward attackers everywhere else: third-party components, vendor appliances, legacy apps.

### 4. Candidate paradigm shifts

| Shift | What it is / how it changes the asymmetry | Evidence it works | Maturity | Cost | Who is building it |
| --- | --- | --- | --- | --- | --- |
| **Secure by construction** | Eliminate bug classes (memory-safe languages, safe-by-default frameworks/APIs, AI-assisted migration and verification), so the defender no longer has to "close them all" for that class. | Strongest. Google's Security Blog ("Rust in Android: move fast and fix things," Jeff Vander Stoep, Nov 2025) reports "memory safety vulnerabilities falling below 20% of total vulnerabilities for the first time," down from 76% in 2019. Rust shows about 0.2 vs about 1,000 memory-safety vulns per million lines, with a 4× lower rollback rate and 25% less review time. Limits: only removes the targeted class. Logic/authz bugs remain, and attackers move to the "next low-hanging fruit." | Mature for new code. Early for AI migration of legacy code: DARPA TRACTOR's first MIT Lincoln Lab evaluation (Oct 2026) shows correctness/idiomaticity trade-offs, and an independent Nov 2026 re-test of 11 translators found 160 defects.\[35\]\[36\] | High for rewrites; AI is lowering it. Google reported company-wide agentic C/C++→Rust porting in Sept 2026 (secondary source).\[35\] | Google, Microsoft, AWS, DARPA TRACTOR performers (e.g., Asari AI), Galois/Immunant, Ferrous Systems\[37\] |
| **Rebuild-not-patch / update by default** | Treat remediation as continuous, automated rebuild and redeploy (minimal/hardened images, auto-upgrade), so fix latency shrinks for everything you ship. | Strong indirect evidence. The DBIR and Veracode show deploy/fix is the bottleneck. NCSC prescribes "update by default." The NCSC reports UK government cut median fix time for domain-related vulns from 50 to 8 days.\[25\] | Mature tooling for containers; weak for vendor/legacy apps. | Moderate; mostly process/platform change | Chainguard, Docker hardened images, Renovate/Dependabot, Moderne/OpenRewrite, cloud platforms |
| **Compartmentalization by default** | Sandboxing, capabilities, least privilege, so one exploit gains little. | Plausible and supported by decades of practice. Google notes a Rust-adjacent bug was made non-exploitable by the Scudo hardened allocator.\[38\] This research gathered no 2024–2026 quantitative evidence for app-layer compartmentalization; **evidence gap**. | Mixed (browser/OS mature; app-layer patchy) | Performance and developer friction | Browser/OS vendors, WebAssembly sandboxing, cloud runtimes |
| **Choke points outside the app** | Model-provider abuse monitoring, identity, network exposure reduction. | Real. Anthropic detected and disrupted GTG-1002 and supplied data on 793 abusive actors to the DBIR. Leaky: the FortiGate actor reportedly used open-weight DeepSeek, and SafeBreach reports open-weight models trail the frontier by about 6–12 months.\[2\]\[6\]\[7\]\[16\] | Operating now | Borne by providers | Anthropic, OpenAI, Google; identity and edge vendors |
| **Continuous self-testing and self-healing** | The app's own agents attack and patch it continuously. | Real in controlled settings (AIxCC, CodeMender, Codex Security), but all production use is human-gated. It increases find volume, which worsens the fix bottleneck unless the fix ships automatically. | Early production | $150–$6,000+ per task/test (AIxCC; XBOW list)\[39\]\[40\] | XBOW ($120M Series C, Mar 2026, >$1B valuation), Horizon3, Escape, labs\[41\]\[42\] |
| **Deception and counter-AI** | Decoys, canaries, and prompt injection planted in responses to derail AI attack agents. | Lab-only. Mantis (arXiv 2410.20911) sabotaged automated LLM attackers in 95.4% of runs, but it was untested against human-guided or defense-aware attackers. A Nov 2026 study tests credential deception without prompt injection.\[43\]\[44\]\[45\] **Legal note:** Mantis's "counterstrike" mode (getting the attacker's agent to open a shell on its own machine) is hacking back, which is unlawful in most jurisdictions (e.g., US CFAA, UK Computer Misuse Act).\[46\] Only passive tarpit/detection is lawful. | Research | Low | Academic (GMU), Thinkst-style canary vendors |
| **Moving target / ephemeral** | Randomization and short-lived infrastructure make reconnaissance stale. | Not substantiated by 2024–2026 measured data in this research. AI agents re-scan cheaply, which erodes the benefit. | Niche | Moderate | Mostly folded into rebuild/ephemeral infrastructure |
| **Other: verified exposure reduction for unfixable code** | Shrink reachable code paths (disable unused endpoints/features, mTLS on management planes, per-exploit virtual patches) during the pre-patch window. | Supported by NCSC guidance and DBIR edge data; magnitude unmeasured. | Emerging | Low–moderate | WAF/CDN vendors (Akamai, Cloudflare, Imperva/Thales, F5), API security vendors |

### 5. Why hasn't this happened already, and what is changing

- **Secure by construction** was held back by rewrite cost, legacy C/C++ and interop, performance fears, and developer retraining. What is changing: AI agents cut translation cost (TRACTOR, Google), regulators ask for memory-safety roadmaps, and Google's data shows Rust is *faster* to ship, removing the productivity objection.
- **Rebuild/update by default** was held back by change-management fear, breaking upgrades, vendor-controlled software, and weak incentives (the producer doesn't bear breach cost). What is changing: the EU Cyber Resilience Act's Article 14 reporting of actively exploited vulnerabilities has applied since Sept 11, 2026 (24h/72h/14-day clock), with full application on Dec 11, 2027 and fines up to €15M or 2.5% of turnover.\[47\]\[48\] This moves liability toward manufacturers. Veracode (2026) argues current fix velocity leaves most organizations out of step with DORA, FedRAMP and PCI DSS 4.0 timelines (vendor framing).
- **Compartmentalization** was held back by performance overhead, refactoring cost and developer friction. Little is changing beyond AI lowering refactor cost.
- **Model-provider choke points** were held back by open-weight models and jailbreaks. What is changing: labs now gate the most capable cyber models (Glasswing, Cyber Verification Program, a differentially reduced Opus 4.7), but this decays as open models catch up.\[7\]
- **Self-healing** was held back by trust, liability for bad patches, and review cost. What is changing: sandboxed exploit validation and patch critics reduce false positives, and one vendor reports a 0.81% post-validation false-positive rate (vendor claim).
- **Deception** was held back by operational overhead and unclear return. What is changing: AI agents' susceptibility to injected text gives decoys new leverage, but legal limits on active response remain.
- **Cyber-insurance requirements:** this research did not obtain primary 2025–2026 underwriting data tying premiums to memory safety or patch latency. Treat insurance as an *unverified* driver.

### 6. Market map and buyers

**Activity since 2023 (selected, dated):**
- XBOW: $120M Series C (Mar 18, 2026) at >$1B valuation, plus a $35M extension (May 2026), with 100+ customers (company-stated).\[41\]\[49\]
- Aikido Security: unicorn on a $60M Series B (Jan 2026). It acquired Trag (AI code review, Aug 2025) and Allseek and Haicker (Sept 2025).\[50\]
- Escape: $18M Series A (Mar 2026).\[42\]
- Checkmarx acquired Tromzo (autonomous remediation agents, Dec 2025).\[51\]
- Pentera acquired DevOcean (AI remediation, Oct 2025).\[52\]
- Palo Alto Networks acquired Tamnoon (cloud remediation, about $70M, Dec 2026).\[53\]
- Cognition (AI coding) acquired Corridor (Oct 2026).\[54\]
- Frontier labs entered directly: Claude Code Security and Codex Security (Mar 2026), and CodeMender public preview (Jul 2026).\[28\]\[55\]
- Pinpoint counted only 4 AppSec transactions in October 2026, and $904M across 34 cyber rounds, about a third below Oct 2025.\[54\]
- No documented AppSec startup *failures* since 2023 surfaced in this research; that is a gap, not evidence of none.

**Pricing anchors (mostly secondary sources; verify on vendor sites):**
- GitHub Secret Protection is $19 and Code Security is $30 per active committer per month, and Copilot Autofix is bundled.\[56\]
- Snyk Team is $25 per developer per month; Ignite is $1,260 per developer per year.\[57\]
- Semgrep Teams is $30 per contributor per month each for Code and Supply Chain, or $75 for all three.\[58\]
- Aikido is $350–$1,050 per month for 10 users.\[59\]
- Corgea is $39–49 per developer per month (primary source).\[60\]
- ZeroPath is $1,000 per month plus $60 per developer per month (primary source).\[61\]
- XBOW on-demand pentest starts around $6,000 (competitor-reported).\[39\]
- Horizon3 NodeZero is $50–85 per asset per year, or $10,000 per web-app test.\[62\]

**Where the gaps are:** Finding is crowded and being bundled by platforms (GitHub, labs). Thin areas:
- (a) *verified, auto-mergeable* remediation of third-party and dependency debt, the 358-day half-life;
- (b) pre-patch compensating controls with proof they work;
- (c) business-logic/authorization assurance;
- (d) productized legacy-to-memory-safe migration with conformity evidence.

**Buyer comparison:**
| Buyer | Pain | Budget / reach | Fit |
| --- | --- | --- | --- |
| Enterprise AppSec teams | Drowning in findings. BSIMM16: about 1.65 dedicated security staff per 100 developers (about 4.6 including champions).\[63\] | Largest budgets; long cycles; incumbents entrenched | Good for triage/proof products; poor for "another scanner" |
| Engineering/platform leaders | Own the binding constraint (fix + deploy) | Budget for productivity tooling; value throughput | **Best fit** for fix-throughput products |
| Startups without security staff | Need "good enough" coverage | Low ACV ($4K–13K/yr per Aikido packages); labs bundle for free | Crowded; weak standalone business |
| Regulated industries / CRA manufacturers | Hard deadlines (CRA Sept 2026 / Dec 2027; DORA; PCI 4.0) | Compliance budgets; pay for evidence | **Strong wedge** for migration and evidence products |

**Horizontal vs vertical:** The evidence points to a **vertical start**. Horizontal discovery is being commoditized at $30 per committer by GitHub and as a feature by labs. Vertical wedges have a forcing function (CRA, PCI, DORA) and a stack-specific remediation problem that generic agents handle poorly, e.g., embedded C firmware or a Java/Spring dependency estate. Expand horizontally later via the remediation engine.

**Reachable market estimate (buyers × plausible annual spend on a new fix/remove product; overlapping segments; assumptions are mine and are not industry data):**
| Segment | Buyers (assumption) | Annual spend (assumption) | Range |
| --- | --- | --- | --- |
| Large enterprises (≥1,000 devs) | 3,000–6,000 orgs worldwide | $100K–$500K | $0.3B–$3.0B |
| Mid-market eng/platform orgs (100–1,000 devs) | 20,000–40,000 | $20K–$100K | $0.4B–$4.0B |
| Small software firms (10–100 devs) | 100,000–200,000 | $3K–$13K (Aikido-like packages) | $0.3B–$2.6B |
| CRA-scope product manufacturers with significant C/C++ | 5,000–15,000 | $30K–$250K (migration + evidence) | $0.15B–$3.75B |

Cross-check: SlashData counts about 36.5M professional developers (2025).\[64\] At $300–$1,260 per developer per year list price for one tool, *total* per-developer tool spend runs in the low tens of billions, but that is industry spend, not addressable revenue. A realistic serviceable market for one new-category startup is **a few hundred million to low single-digit billions**, and early capture is a small fraction of that.

## Verdict
**Partly yes, a shift is needed, but not the one usually marketed.** "Today's loop plus AI" fails at the stages AI helps least: fix and deploy. AI-powered finding and pentesting are necessary but *insufficient*, and on their own they deepen the backlog: Anthropic's disclosure dashboard showed only 97 of 1,596 disclosed Glasswing vulnerabilities patched (about 6%, May 23, 2026); Cyentia/Veracode find the median application fixes 4.4% of its flaws each month, with only the top fifth above 10%; and the DBIR shows 26% full KEV remediation. The asymmetry changes only when defenders (a) remove whole bug classes so there are fewer holes to close, and (b) make fixes ship automatically so the window shrinks, with exposure reduction bridging code that can't be fixed in time. Ranking by strength of evidence:
1. **Secure by construction**: holds up; Google's Security Blog (Nov 2025) reports Android memory-safety vulnerabilities "below 20% of total vulnerabilities for the first time," down from 76% in 2019. Legacy migration is still immature.
2. **Rebuild/update by default + exposure reduction**: holds up (DBIR, Veracode, NCSC); it is mostly a process shift with tooling gaps.
3. **Model-provider and identity choke points**: hold up partially; they erode as open-weight models catch up.
4. **Continuous self-testing/self-healing**: holds up as a component, but it is human-gated and amplifies the fix bottleneck unless coupled to auto-merge.
5. **Compartmentalization**: likely valuable; not substantiated with recent data here.
6. **Deception/counter-AI**: promising lab results only; active variants are illegal.
7. **Moving target**: not supported.

## Assessment
| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Potential | High | Measured, worsening fix bottleneck (Veracode, DBIR); a regulatory forcing function (CRA since Sept 2026); strong investor appetite (XBOW, Aikido unicorns); remediation-focused M&A (Tromzo, DevOcean, Tamnoon) | Medium |
| Entry difficulty | High | Frontier labs and GitHub bundle discovery and autofix; incumbents (Snyk, Checkmarx, Veracode, Palo Alto) are acquiring remediation; auto-merge requires earned trust; regulated sales cycles are long | Medium |
| Founder fit | Unknown | Not assessed: no founder information provided | — |

## Buyer/problem opportunities
| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
| --- | --- | --- | --- | --- |
| For **platform engineering leads at 100–1,000-dev companies**, when the AI "patch wave" floods dependency advisories | Breaking upgrades stall fixes, giving a 358-day third-party fix half-life and critical debt in 60% of orgs; today they use Dependabot/Renovate PRs plus manual tickets | An agent that performs dependency/framework upgrades *with behavioral-equivalence proof* (replayed production traffic, generated tests) and auto-merges under policy | Patch-wave volume (NCSC, Glasswing); AI cuts upgrade cost; DORA-style metrics make throughput visible | GitHub/labs ship equivalent auto-merge; one bad auto-merge kills trust. Competition: Moderne, Pixee, Mobb, Snyk, Copilot Autofix |
| For **security/infra teams running vendor or legacy web apps they cannot patch**, when an exploit lands before the patch (mean TTE −7 days) | Exposure for weeks (43-day median KEV remediation); today they use generic WAF rules and emergency change windows | Per-CVE verified virtual patch plus exposure reduction (disable unused endpoints/features), with proof the exploit is blocked and legitimate traffic is unaffected | Negative TTE; CRA reporting clock; NCSC "reduce exposure first" | CDN/WAF incumbents (Cloudflare, Akamai, Imperva, F5) add AI virtual patching; hard to sell outside their platforms |
| For **CRA-scope device/embedded manufacturers with C/C++ firmware**, when preparing for Dec 11, 2027 conformity | Memory-safety bugs plus reporting liability (fines up to €15M/2.5%); today they use consultancies, manual rewrites, or nothing | Verified migration of network-facing parsers/components to Rust with differential testing and a conformity evidence pack | AI translation is maturing (TRACTOR, Google); CRA deadline; Android data proves the payoff | Translation quality (160 defects across 11 translators); buyers may defer to 2027; services-heavy margins. Competition: TRACTOR performers, Galois/Immunant, Ferrous |
| For **AppSec leads at API-heavy fintech/commerce**, when shipping new API endpoints weekly | Authorization/business-logic abuse (61% of API attacks involve unauthorized workflows) causes fraud and data loss that scanners miss; today they use annual pentests plus API discovery tools | Continuous authorization-property testing (BOLA/IDOR, workflow invariants) derived from specs and traffic, with merge-blocking checks | API attack volume up 113%; AI pentest agents prove feasibility; PCI DSS 4.0 | Crowded (Salt, Traceable/Harness, Escape, XBOW, Wallarm); differentiation hard |
| For **small SaaS teams without security staff**, when AI scanners and agents probe their apps | Detecting AI-driven probing early is hard; today they rely on WAF defaults and nothing else | Lawful decoy endpoints/credentials tuned to trip AI agents (passive tarpit and alert only) | Agent susceptibility to decoys (Mantis, 2026 studies) | Lab-only evidence; low willingness to pay; attackers adapt; legal line on any active response |

## Evidence
| Claim | Source (link) | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| Exploitation = 31% of breaches, now #1; AI framed as speed challenge | https://www.verizon.com/about/news/breach-industry-wide-dbir-finds | Verizon, May 19, 2026 / 2026-12-16 | Primary breach dataset; Nov 2024–Oct 2025 window |
| 793 AI-misusing actors; median 15 techniques; 32% of AI-assisted initial access = exploitation | https://www.axonius.com/blog/verizon-dbir-2026-fundamentals-beyond-cves | Axonius summarizing DBIR 2026 / 2026-12-16 | Secondary summary of primary data |
| 43-day median KEV remediation; 26% fully remediated | https://www.stingrai.io/blog/zero-day-statistics-2026 | Stingrai citing DBIR 2026 / 2026-12-16 | Secondary; verify in DBIR PDF |
| DBIR 2025: exploitation 20%; edge 22%; 54% remediated; 32-day median | https://www.hipaajournal.com/verizon-dbir-2025/ | HIPAA Journal, Apr 2025 / 2026-12-16 | Secondary summary of primary data |
| Mean TTE −7 days (2025); 32% of intrusions via exploits | https://prioriq.ai/en/blog/time-to-exploit-patch-window/ | Summary of Mandiant M-Trends 2026 / 2026-12-16 | Secondary; metric definition changed over time; IR-skewed |
| 884 new KEVs; 28.96% exploited on or before disclosure; consistent TTE | https://www.vulncheck.com/blog/state-of-exploitation-2026 | VulnCheck, early 2026 / 2026-12-16 | Primary vendor dataset; source coverage expanded (partly inflates count) |
| 81% of CVEs first exploited in 2025 disclosed before 2025 | https://www.zafran.io/resources/the-2025-spike-in-vulnerabilities-isnt-the-full-story | Zafran analysis of VulnCheck KEV / 2026-12-16 | Vendor analysis of third-party data |
| ~90 zero-days in 2025; <200 of ~46k CVEs AI-credited; Mythos/AISI capability figures | https://www.safebreach.com/blog/frontier-ai-zero-day-data-2026/ | SafeBreach, Aug 20, 2026 / 2026-12-16 | Vendor blog summarizing GTIG/AISI; secondary |
| Glasswing: 10,000+ high/critical vulns; bottleneck is verify/disclose/patch | https://www.helpnetsecurity.com/2026/05/26/anthropic-project-glasswing-update/ | Help Net Security, May 26, 2026 / 2026-12-16 | Secondary report of Anthropic announcement (counted as one source) |
| Glasswing patch rate: 97 of 1,596 disclosed vulnerabilities patched (~6%, Anthropic CVD dashboard quoted on oss-security, May 23, 2026); "<1%" figure is a blog calculation against all 10,000+ findings | https://apito.ai/en/blog/news/anthropic-project-glasswing-mythos-10000-vulnerabilities-2026-05/ | Apito, May 2026 / 2026-12-16 | Secondary; primary figure from Anthropic dashboard |
| Glasswing program details, $100M credits, pricing | https://www.anthropic.com/project/glasswing | Anthropic / 2026-12-16 | Primary vendor page |
| GTG-1002: 80–90% AI tactical work, ~30 targets, 4–6 human decisions | https://riskatlas.principle.sg/cases/gtg-1002-ai-orchestrated-espionage | AI RiskAtlas summarizing Anthropic, Nov 13, 2025 / 2026-12-16 | Single-company attribution; autonomy figure disputed |
| LLM-assisted actor compromised 600+ FortiGates in 55 countries in 5 weeks | https://arxiv.org/pdf/2604.03121 | arXiv (citing Amazon TI), 2026 / 2026-12-16 | Academic citation of vendor attribution |
| API attacks per org +113%; unauthorized workflows 30%→61% | https://axis-intelligence.com/api-security-statistics/ | Summary of Akamai SOTI 2026 / 2026-12-16 | Vendor telemetry, secondary |
| Bots 53% of web traffic; business-logic abuse 21% of bot attacks | https://www.imperva.com/blog/bad-bot-report-2026-bots-agentic-age/ | Imperva/Thales, 2026 / 2026-12-16 | Vendor telemetry |
| 243-day fix half-life; 358-day SCA; median app fixes 4.4% of flaws/month (top fifth >10%); 82%/60% debt | https://www.cyentia.com/publication/2026-state-of-software-security/ | Cyentia/Veracode SoSS 2026 / 2026-12-16 | Vendor dataset (1.6M apps), Cyentia-analyzed |
| 85% of AI-generated code failed XSS tests | https://www.veracode.com/blog/securing-public-sector-software-2026/ | Veracode, 2026 / 2026-12-16 | Vendor test, controlled cases |
| NCSC "vulnerability patch wave" (May 1, 2026); update by default | https://sqmagazine.co.uk/ncsc-warns-prepare-vulnerability-patch-wave-ai/ | SQ Magazine reporting NCSC / 2026-12-16 | Secondary report of government guidance |
| NCSC: no AI-enabled new attack class; gov fix time 50→8 days | https://www.precursorsecurity.com/blog/ncsc-annual-review-2026 | Precursor summarizing NCSC Annual Review 2026 / 2026-12-16 | Secondary summary of government report |
| AIxCC: 54/63 found, 43 patched, 18 real zero-days, ~$152/task, ~45 min | https://www.darpa.mil/news/podcast/aixcc-challenge-89 | DARPA, 2025 / 2026-12-16 | Primary government; competition conditions |
| Buttercup $181/point, non-reasoning LLMs | https://trailofbits.com/buttercup/ | Trail of Bits / 2026-12-16 | Primary competitor-team page |
| LLM detection F1 68%→3% after cleaning data | https://arxiv.org/pdf/2608.30112 | arXiv, 2026 / 2026-12-16 | Academic citation of prior study |
| CodeMender 72 fixes upstreamed; human review; Codex Security Mar 2026 | https://nebulablogs.com/from-finding-bugs-to-fixing-them-how-far-has-ai-vulnerability-remediation-come | Nebula blog citing DeepMind/OpenAI, 2026 / 2026-12-16 | Secondary; vendor-stated results |
| 87% of agent PRs introduced a vuln (DryRun, Mar 2026) | https://sigintzero.com/blog/ai-security-claude-vs-openai | Sigintzero citing DryRun / 2026-12-16 | Secondary of vendor study (n=30 PRs) |
| Defense factory 0.53% rollback; 0.81% FP after validation | https://www.cotool.ai/learn/what-is-a-defense-factory | Cotool, Nov 2026 / 2026-12-16 | Vendor-reported; unverified |
| curl bounty ended Jan 31, 2026; confirmed rate >15%→<5% | https://www.bleepingcomputer.com/news/security/curl-ending-bug-bounty-program-after-flood-of-ai-slop-reports/ | BleepingComputer, Jan 2026 / 2026-12-16 | Reporting of maintainer's primary statements |
| Android memory-safety share <20% in 2025; 4× lower rollback; 1000× lower density | https://thehackernews.com/2025/11/rust-adoption-drives-android-memory.html | The Hacker News reporting Google, Nov 2025 / 2026-12-16 | Secondary of primary Google data; single codebase |
| TRACTOR first evaluation; correctness vs idiomaticity trade-off | https://raw.githubusercontent.com/DARPA-TRACTOR-Program/Reports/refs/heads/main/First_TRACTOR_Evaluation_Report.pdf | MIT Lincoln Lab, Oct 13, 2026 / 2026-12-16 | Primary government-funded evaluation |
| 160 defects across 11 re-tested C-to-Rust translators | https://github.com/kevincouton/awesome-rust-migrations | Curated list citing arXiv 2611.23839, Nov 2026 / 2026-12-16 | Secondary pointer to academic study |
| Mantis: 95.4% sabotage of LLM attackers; hack-back mode | https://arxiv.org/abs/2410.20911 | arXiv (GMU), 2024/2026 / 2026-12-16 | Academic lab study; not tested vs human-guided attackers; pre-2025 origin |
| CRA Art. 14 reporting from Sept 11, 2026; full application Dec 11, 2027 | https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation | European Commission / 2026-12-16 | Primary regulatory source |
| CRA fines up to €15M or 2.5% | https://finitestate.io/blog/cyber-resilience-act-timeline-2026-2027 | Finite State / 2026-12-16 | Vendor summary of regulation |
| XBOW $120M Series C, >$1B valuation | https://xbow.com/news/xbow-raises-120m-to-scale | XBOW, Mar 18, 2026 / 2026-12-16 | Company announcement |
| Aikido unicorn; acquired Trag, Allseek, Haicker | https://en.wikipedia.org/wiki/Aikido_Security | Wikipedia (citing Reuters Jan 14, 2026) / 2026-12-16 | Tertiary |
| Checkmarx acquired Tromzo (Dec 2025) | https://en.wikipedia.org/wiki/Checkmarx | Wikipedia / 2026-12-16 | Tertiary |
| Palo Alto acquired Tamnoon (~$70M) | https://www.calcalistech.com/ctechnews/article/z6pk5lem2 | Calcalist, Dec 10, 2026 / 2026-12-16 | Press; price is reported estimate |
| Oct 2026: 4 AppSec deals; $904M across 34 rounds; Cognition–Corridor | https://pinpointsearchgroup.com/october-26-cyber-security-vendor-funding-mampa/ | Pinpoint, Nov 2026 / 2026-12-16 | Recruiter-compiled tracker |
| Corgea $39–49/dev/mo | https://corgea.com/pricing | Corgea / 2026-12-16 | Primary vendor pricing |
| ZeroPath $1,000/mo + $60/dev/mo | https://zeropath.com/faq | ZeroPath / 2026-12-16 | Primary vendor FAQ |
| GitHub Secret Protection $19, Code Security $30 per committer/mo | https://codetocloud.io/blog/github-advanced-security-github-vs-azure-devops/ | codetocloud, Dec 2026 / 2026-12-16 | Secondary quoting GitHub page |
| Snyk Ignite $1,260/dev/yr; Team $25/dev/mo | https://checkmarx.com/learn/snyk/snyk-pricing-free-vs-paid-plans-tco-and-what-users-have-to-say/ | Checkmarx (competitor) / 2026-12-16 | Competitor-reported; verify |
| Semgrep $30/contributor/mo per product | https://toolchase.com/tool/semgrep/ | Toolchase, Jun 2026 / 2026-12-16 | Aggregator; sources conflict |
| Aikido $350–1,050/mo incl. 10 users | https://www.usagepricing.com/blueprint/aikido-security | UsagePricing, Nov 2026 / 2026-12-16 | Aggregator capture of vendor page |
| NodeZero per-asset and web-app pricing; XBOW ~$6,000 on-demand | https://www.beri.net/article/best-ai-penetration-testing-tools-xbow-nodezero-runsybil-pentera-pricing-pci-2026 | Beri, 2026 / 2026-12-16 | Third-party; verify |
| 47.2M developers worldwide; 36.5M professional | https://www.slashdata.co/blog/global-developer-population-trends-2025-how-many-developers-are-there | SlashData, 2025 / 2026-12-16 | Analyst estimate |
| BSIMM16: 10,200 security pros for ~223,700 developers | https://blackduck.com/content/dam/black-duck/en-us/reports/bsimm-report.pdf | Black Duck, 2026 / 2026-12-16 | Survey of 111 mature firms; skews large |

## Implications
- **Don't build another finder.** Discovery is abundant and being bundled at $30 per committer or as a lab feature. Value accrues to whoever closes the loop: verified fixes that merge themselves, and evidence that satisfies regulators.
- **Sell to whoever owns the binding constraint.** For most product companies that is engineering/platform leadership, not the AppSec team. Position on throughput and DORA-style metrics, with security as the outcome.
- **Use regulation as the forcing function.** CRA reporting is live and full application lands in December 2027, which creates dated, budgeted demand in EU-facing manufacturing and software.
- **Treat labs as suppliers and competitors at once.** Products should be model-agnostic and win on verification, workflow integration and domain-specific proof, not on model access.
- **Plan for the "next low-hanging fruit."** As memory-safety bugs fall away, authorization and business-logic flaws become the dominant app-layer class. They are hard to eliminate by construction and are a durable area for testing and enforcement products.

## Open questions
- Would platform teams let an agent **auto-merge** dependency/framework upgrades, under what proof (tests, traffic replay, canary rollouts), and who signs off?
- What do enterprises actually pay today for remediation labor (engineer-hours per critical fix), and would they redirect that budget to a tool?
- For CRA-scope manufacturers: is memory-safe migration seen as a compliance requirement or as optional, and who owns the budget (product, compliance, engineering)?
- How much legacy/vendor app exposure do security teams carry that they *cannot* patch, and do they trust automated virtual patches?
- Do cyber insurers price patch latency or memory safety in 2026 underwriting? (Not established by desk research.)
- How quickly will GitHub, OpenAI, Anthropic and Google move from "proposed fix" to policy-gated auto-merge, compressing any startup window?

## Next step
Run 15–20 structured interviews split across two segments: (1) platform/engineering leads at 100–1,000-developer companies about dependency-upgrade backlog and willingness to auto-merge; (2) CRA-scope embedded/device manufacturers about memory-safety migration and evidence needs. In each interview, ask for a real backlog export (finding counts, ages, fix-hours). This is the cheapest way to test the core thesis that fix and deploy, not find, is where budgets will move. It also tests the one claim desk research cannot verify: whether buyers will trust automated fixes enough to pay for them.

## Sources

1. [Verizon DBIR 2026: Vuln Exploitation Overtakes Credential Theft](https://www.thecybersignal.com/verizon-dbir-2026-vulnerability-exploitation-just-overtook-credential-theft-as-the-1-way-attackers-get-in/)
2. [December 2025: Anthropic Disrupts GTG-1002 Cyber Espionage - Coretelligent](https://www.coretelligent.com/resources/intelligence-report/december-2025-anthropic-disrupts-gtg-1002-cyber-espionage/)
3. [Claude Mythos AI Finds 10,000 High-Severity Flaws in Widely Used Software](https://thehackernews.com/2026/05/claude-mythos-ai-finds-10000-high.html)
4. [New Verizon Report Reveals the Security Gap Attackers Are Exploiting Most](https://www.techrepublic.com/article/news-verizon-dbir-vulnerability-exploitation-2026/)
5. [Verizon 2025 DBIR: Tenable Research Collaboration Shines a Spotlight on CVE Remediation Trends - Security Boulevard](https://securityboulevard.com/2025/04/verizon-2025-dbir-tenable-research-collaboration-shines-a-spotlight-on-cve-remediation-trends/?amp=&amp=)
6. [Verizon DBIR 2026: Back to the Fundamentals, Beyond CVEs](https://www.axonius.com/blog/verizon-dbir-2026-fundamentals-beyond-cves)
7. [Have Frontier AI Models like Claude Mythos and GPT-5.5 Really Changed the Zero-Day Lifecycle?](https://www.safebreach.com/blog/frontier-ai-zero-day-data-2026/)
8. [VulnCheck State of Exploitation 2026](https://www.vulncheck.com/blog/state-of-exploitation-2026)
9. [Zero-Day Exploits Surge, 30% of Flaws Attacked Before Disclosure - Infosecurity Magazine](https://www.infosecurity-magazine.com/news/zeroday-exploits-surge-vulncheck/)
10. [The 2025 Spike in Vulnerabilities Is Not the Full Story](https://www.zafran.io/resources/the-2025-spike-in-vulnerabilities-isnt-the-full-story)
11. [API Security Statistics 2026: Exploited Auth Flaws Doubled](https://axis-intelligence.com/api-security-statistics/)
12. [Bad Bot Report 2026: Bots in the Agentic Age](https://www.imperva.com/blog/bad-bot-report-2026-bots-agentic-age/)
13. [cpl.thalesgroup.com #2026BadBotReport 2026 EDITION BAD BOT REPORT Bad Bots in](https://softprom.com/sites/default/files/materials/Imperva%20-%20Bad%20Bot%20Report%20April%202026.pdf)
14. [GTG-1002 — first reported AI-orchestrated cyber-espionage campaign (Claude Code) · AI RiskAtlas](https://riskatlas.principle.sg/cases/gtg-1002-ai-orchestrated-espionage)
15. [Incident 1263: Chinese State-Linked Operator (GTG-1002) Reportedly Uses Claude Code for Autonomous Cyber Espionage](https://incidentdatabase.ai/cite/1263/)
16. [An Independent Safety Evaluation of Kimi K2.5](https://arxiv.org/pdf/2604.03121)
17. [The Exploit Window Is Now Negative: Mandiant M-Trends 2026 Confirms Patch-Based Defense is Dead](https://lyrie.ai/research/research/2026-05-09-mandiant-mtrends-exploit-window-negative)
18. [Verizon DBIR 2026 AI Security Findings: CISO Guide](https://securetom.com/blog/verizon-dbir-2026-ai-security-findings)
19. [Project Glasswing and Claude Mythos Show the New AI Security Bottleneck](https://www.penligent.ai/hackinglabs/project-glasswing-and-claude-mythos/)
20. [The New Opponent on the CTF Scoreboard: What it Means for Cybersecurity](https://www.jamf.com/blog/from-mayhem-to-atlantis-ai-is-changing/)
21. [Security Debt Crisis Intensifies, AI Is Double-Edge Sword](https://www.i-programmer.info/news/149-security/18833-security-debt-crisis-intensifies-ai-is-double-edge-sword.html)
22. [Zero-Day Statistics 2026: Exploitation and Patch Windows](https://www.stingrai.io/blog/zero-day-statistics-2026)
23. [Verizon DBIR: Surge in Vulnerability Exploitation and Healthcare Espionage Breaches](https://www.hipaajournal.com/verizon-dbir-2025/)
24. [NCSC Warns UK to Prepare for AI Patch Wave • SQ Magazine](https://sqmagazine.co.uk/ncsc-warns-prepare-vulnerability-patch-wave-ai/)
25. [NCSC Annual Review 2026: Key Findings and Analysis](https://www.precursorsecurity.com/blog/ncsc-annual-review-2026)
26. [Buttercup, an open-source AI Cyber Reasoning System · Trail of Bits](https://trailofbits.com/buttercup/)
27. [From Finding Bugs to Fixing Them: How Far Has AI Vulnerability Remediation Come?](https://nebulablogs.com/from-finding-bugs-to-fixing-them-how-far-has-ai-vulnerability-remediation-come)
28. [This Google AI Finds, Proves, and Patches Hacks — Automatically](https://www.xpert4cyber.com/2026/07/google-codemender-ai-patches-vulnerabilities.html)
29. [Claude Code Security vs Codex: 2026 Comparison](https://sigintzero.com/blog/ai-security-claude-vs-openai)
30. [What is a defense factory? AI agents that find and fix flaws](https://www.cotool.ai/learn/what-is-a-defense-factory)
31. [curl Shuts Bug Bounty as AI CVE Submissions Surge](https://aiweekly.co/alerts/curl-shuts-bug-bounty-as-ai-cve-submissions-surge)
32. [AI Coding Productivity: Why Code Review and Judgment Are the New Bottleneck](https://devrimozcay1.substack.com/p/ai-made-code-cheap-judgment-is-the-bottleneck)
33. [Securing Public Sector Software in 2026: Security Debt Demands Action](https://www.veracode.com/blog/securing-public-sector-software-2026/)
34. [Drishti: AI-Led Human-Directed Vulnerability Auditing for 5G Cores](https://arxiv.org/pdf/2608.30112)
35. [GitHub - kevincouton/awesome-rust-migrations: The curated hub for migrating to Rust and eliminating memory-safety vulnerabilities: AI-assisted rewrites, C2Rust case studies, production adoptions at scale, interop tooling, and the evidence behind it. Originally based on malisper/awesome-ai-rust-rewrites (CC0). · GitHub](https://github.com/kevincouton/awesome-rust-migrations)
36. [Massachusetts Institute of Technology Lincoln Laboratory First Test &](https://raw.githubusercontent.com/DARPA-TRACTOR-Program/Reports/refs/heads/main/First_TRACTOR_Evaluation_Report.pdf)
37. [AI-Assisted Code Translation from C++ to Rust — How It Works and When It Will Be Available - SoftwareSeni](https://www.softwareseni.com/ai-assisted-code-translation-from-c-to-rust-how-it-works-and-when-it-will-be-available/)
38. [Why Google Is Betting the Android Bootloader on Rust?](https://pbxscience.com/why-google-is-betting-the-android-bootloader-on-rust/)
39. [Top XBOW Alternatives in 2026: Escape vs XBOW & 4 More Tools](https://escape.tech/blog/xbow-alternatives/)
40. [AIxCC: AI Cyber Challenge](https://www.darpa.mil/news/podcast/aixcc-challenge-89)
41. [XBOW Raises \$120M to Scale AI Pentesting](https://xbow.com/news/xbow-raises-120m-to-scale)
42. [Xbow Raises \$120M Series C for AI Pentesting - TAMradar Funding Rounds Signals](https://www.tamradar.com/funding-rounds/xbow-series-c-120m)
43. [Hacking Back the AI-Hacker: Prompt Injection as a Defense Against LLM-driven Cyberattacks](https://www.alphaxiv.org/abs/2410.20911)
44. [Hacking Back the AI Hacker: Prompt Injection as a Defense Against LLM-driven Cyberattacks · ScholarBro](https://scholarbro.com/p/476340-hacking-back-the-ai-hacker-prompt-injection-as-a-defense-against-llm)
45. [Optional Traps: An Empirical Study of LLM Agents Against Credential Deception and Alert-Driven Revocation](https://arxiv.org/pdf/2611.19295)
46. [GitHub - pasquini-dario/project\_mantis: Project Mantis: Hacking Back the AI-Hacker; Prompt Injection as a Defense Against LLM-driven Cyberattacks · GitHub](https://github.com/pasquini-dario/project_mantis)
47. [Cyber Resilience Act Timeline: Every Key Date, 2024 to 2028](https://finitestate.io/blog/cyber-resilience-act-timeline-2026-2027)
48. [The Cyber Resilience Act Explained: Scope, Classes & Deadlines · cyberresilienceact.eu](https://www.cyberresilienceact.eu/explained.html)
49. [XBOW — founder & CEO Oege de Moor · Over \$1B](https://siliconvalleyinvestclub.com/companies/xbow/)
50. [Aikido Security](https://en.wikipedia.org/wiki/Aikido_Security)
51. [Checkmarx](https://en.wikipedia.org/wiki/Checkmarx)
52. [Pentera](https://en.wikipedia.org/wiki/Pentera)
53. [Palo Alto Networks completes three Israeli acquisitions, including AI security startup Beacon](https://www.calcalistech.com/ctechnews/article/z6pk5lem2)
54. [October 2026 Cyber Funding & M&A Brief](https://pinpointsearchgroup.com/october-26-cyber-security-vendor-funding-mampa/)
55. [OpenAI releases Codex Security days after Anthropic announced Claude Code Security](https://theweatherreport.ai/posts/openai-codex-security-vs-claude-code/)
56. [GitHub Advanced Security: GitHub vs Azure DevOps](https://codetocloud.io/blog/github-advanced-security-github-vs-azure-devops/)
57. [Snyk: Pricing, Free Demo & Features](https://softwarefinder.com/cybersecurity/snyk)
58. [Semgrep Features & Pricing: 12/14 Score](https://agenticindex.io/vendors/semgrep)
59. [Aikido Security pricing](https://www.usagepricing.com/blueprint/aikido-security)
60. [Pricing](https://corgea.com/pricing)
61. [FAQ](https://zeropath.com/faq)
62. [PCI Calls Pentests Manual, So Keep One Human Test a Year](https://www.beri.net/article/best-ai-penetration-testing-tools-xbow-nodezero-runsybil-pentera-pricing-pci-2026)
63. <https://blackduck.com/content/dam/black-duck/en-us/reports/bsimm-report.pdf>
64. [Software Engineer Statistic Data: 2026 Report - Quash](https://quashbugs.com/blog/software-engineer-statistics)
