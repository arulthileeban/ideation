# SBOM and VEX triage on a small local model does not survive vetting: call graphs and shipped AI agents already make the decision, and the pitch's text inputs leave out the code that decides it

- **Space:** AI AppSec
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

**Desk research only; no buyer or vendor contact. Scores and the recommendation are opinion and are labelled. Add, reshape and reject calls belong to the repo owner. Working notes: [notes](../sources/2026-12-20-vet-sbom-vex-triage-notes/notes.md).**

## Summary

- **Verdict (opinion): do not add.** The idea fails the first of the three tests. Incumbents already make this decision, and they make it with better inputs.
- **Reachability is a call-graph problem, and it is sold.** Endor Labs, Semgrep, Snyk and Mend ship it [V05–V08]. Red Hat's Exploit Intelligence is generally available and writes the VEX file itself [V01]. NVIDIA publishes a self-hostable reference pipeline for the same job [V03].
- **The pitch's inputs cannot hold the answer.** Advisory, SBOM entry, config snippet and vendor VEX claim contain no code. Frontier agents that do read the code reach only about 80% F1 on the yes/no question [V13]. Kev-4B has a validated 8,192-token window and weak base knowledge [V30].
- **The leftover judgment is real but is not a reading task.** Linux distributors disagree in 9.2–28.9% of comparable cases and mostly give no reason [V14]. In the one public dispute found, the answer turned on whether a patch was in the binary [V15].
- **"Local" is not a gap, and the CRA does not ask for this.** Self-hosted AI triage already ships [V03, V09, V10]. The CRA asks for documented vulnerability handling, not VEX and not a model [V17–V20]. Confident auto-suppression raises the manufacturer's exposure.

## Question

Can a third party sell a fine-tuned Kev model that reads a CVE advisory, an SBOM component entry, a build-config snippet and a vendor VEX claim, then decides "affected", "not affected" or "escalate", suppressing alerts only at high confidence?

The idea is opportunity 6 in the [Gemini run](../../physical-ai/sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md), summarised in the [Gemini opportunities report](../../physical-ai/reports/2026-12-20-gemini-kev-opportunities.md). It is tested against the three conditions from earlier rounds: a decision that needs judgment and that no incumbent makes well, inputs a third party can reach, and a payer who is losing today. Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md). The space-level context is the [AI AppSec domain evaluation](2026-12-16-post-ai-appsec-domain-evaluation-validated.md).

## Findings

### 1. Method and limits

- One session of desk research: about 30 searches and 20 pages opened.
- Pages were read through a summarising fetch tool, so quotes are short. Items seen only in search summaries are marked "snippet" in the Evidence table.
- The CISA KEV count was computed from CISA's own JSON feed.
- CRA Articles 13, 14, 31 and 71 were read on a third-party mirror of the final text. EUR-Lex would not load. Annex I was only available as the 2022 proposal wording. Annex VII, Article 64 and the Commission guidance were not opened.
- Red Hat product documentation returned an access error; the Red Hat blog was opened.
- Kev figures come from this repo's earlier reports and were not rechecked.

### 2. Who already makes this decision

| Vendor or tool | What it does for this decision | AI in the loop | Runs inside the customer's network? | Evidence |
|---|---|---|---|---|
| **Red Hat Trusted Profile Analyzer, Exploit Intelligence** | Takes an SBOM and a CVE, gathers advisories, checks whether the vulnerable function is reachable, and "generates a CSAF VEX file" when the finding is a false positive. Generally available in version 3.1 | Yes: an LLM planner and agent | Deployed as Kubernetes workloads with a customer database. Where the LLM runs is **not confirmed** | V01, V02 |
| **NVIDIA vulnerability-analysis blueprint** | Reference pipeline: scanner CVE list plus SBOM plus source in, a VEX status out. The earlier version used four Llama 3 models, three of them LoRA-tuned | Yes | Self-hosting the model services is an option | V03 |
| **Endor Labs** | Function-level reachability across direct and transitive dependencies; exports VEX with reachability per CVE; claims 92% fewer findings | Call graph first; AI in its SAST line | No self-hosted option found; a rival calls it SaaS | V05 |
| **Semgrep Supply Chain** | Dataflow reachability; whitepaper claims 11 languages, with no C or C++ row | Rules, plus an assistant | Not checked | V06 |
| **Snyk** | Reachability that favours cutting work over completeness | Not checked for 2026 | Not checked | V07 |
| **Mend** | Reachability over 45.8 million findings in November 2026; 53% unreachable. Uses AI to find the vulnerable function for each CVE | AI builds the rule; the call graph decides | Not checked | V08 |
| **Checkmarx** | "Attackability": traces attacker input to the vulnerable code and returns exploitable, not exploitable or risk accepted, for SCA and other finding types | Yes | Not stated for this feature | V11 |
| **Black Duck** | Coverity AI Triage works with open-weight models through any OpenAI-compatible endpoint, "No public internet required". This is SAST for C and C++, not SCA. Black Duck Signal has a bring-your-own-model setup with an SCA agent | Yes | Yes for Coverity; Signal unconfirmed | V09 |
| **Pixee** | Air-gapped deployment with model calls sent to a customer-hosted endpoint | Yes | Yes (vendor claim) | V10 |
| **Docker Hardened Images, Chainguard, Minimus** | Remove the alert at source: minimal images plus a VEX feed that Docker Scout, Trivy, Grype, Wiz and Aikido read automatically | No | Feed is consumed locally | V15, V16 |
| **OWASP Dependency-Track** | Free and self-hosted. Records each finding's analysis state and justification with a permanent audit trail, and generates CycloneDX VEX from those decisions | No | Yes | V12 |
| **Microsoft hve-core VEX agent, StellaOps** | Open agent designs that draft "not affected" only when the symbol is provably unreachable, and require a human reviewer | Yes | Open source | V04 |

What this settles:

- **Every part of the pitched decision is on sale.** Reachability, exploitability verdicts, VEX output and the audit record each have a shipping product, and two are free.
- **Self-hosted AI triage exists.** Black Duck and Pixee say so in their own documents [V09, V10]. NVIDIA's pipeline can be self-hosted [V03]. Red Hat's is likely but unconfirmed [V02].
- **Nobody uses a typed decision model.** That is a difference in technique. No buyer was found asking for it.
- **No YC or seed-stage company was found** doing VEX automation in 2025–2026 [V29]. That is weak evidence of a gap: the platforms above already cover it.

### 3. Is reachability already solved without a language model?

Largely yes, where the language is supported.

- An academic study of 2,414 open-source repositories found a 92.0% false-positive rate in SBOM-based scanning. Function-call analysis removed 61.9% of those false alarms [V21].
- Mend reports 49–60% of findings unreachable in every month of 2026, across 714 organisations [V08]. Endor claims 92% [V05]. Vendor figures, but they agree in direction with the academic one.
- The method is deterministic and repeatable. A 4B text model that never sees the call graph cannot match it (opinion).

Where call graphs stop:

- **Languages and layers.** Semgrep's coverage table has no C or C++ row [V06]. No source was found on reachability for OS packages and container base layers.
- **Reachable is not exploitable.** Checkmarx: "Reachability confirms that code can run, not that an attacker can abuse it" [V11]. The VEX-Bench authors say exploitability also depends on configuration and environment [V13].
- **Supplier statements.** Covered next.

### 4. The judgment left over, and how large it is

| Residue | Size | Can a text-only model decide it? | Evidence |
|---|---|---|---|
| **Conflicting supplier VEX** | Red Hat, SUSE and Ubuntu disagree in 9.2–28.9% of comparable cases across about 94,700 CVEs | **Poorly.** Only about 23% of Red Hat's "not affected" CVEs state a specific reason; SUSE states none. There is little prose to weigh | V14 |
| **Backports and "won't fix" in distro packages** | One public dispute found: Docker marked glibc CVEs "not affected" on the strength of Debian's "no-DSA" tag; Chainguard says the images remain vulnerable | **No.** The answer was a fact about the binary: no patch had been applied | V15 |
| **Scanner disagreement** | VEX-generating tools show "a low level of consistency"; similarity tracks the vulnerability database each tool uses | No. This is a data-source problem | V16 |
| **Config-dependent exploitability** | Not measured in any source found | Partly, if the config snippet holds the deciding flag. Frontier agents with repository access reach about 80% F1 on yes/no and about 70% on the justification | V13 |

Reading (opinion): the residue exists, but it is small next to the volume that call graphs clear, and most of it needs evidence that is not in the pitch's four inputs. What a text model can add is a choice of which supplier to believe. The study shows that choice cannot be checked from the statements themselves [V14].

### 5. The three conditions

**Is there a decision needing judgment that no incumbent makes well?** No. Section 2 lists who makes it. The narrow residue in section 4 is real, but it is not the pitched product and it does not suit a text-only model.

**Can a third party get the inputs?** Yes, and that is the weak point. The software producer owns its SBOM, build config and tickets, so access is easy. But the four named inputs leave out the source and the binary. The products in section 2 read both.

**Is a payer losing today with the tools it has?** Partly.

- **Triage load is documented, mostly by vendors.** In a StackHawk-published survey of 250+ AppSec stakeholders, 71% called alert fatigue a moderate to critical challenge and about half said their teams spend 40% or more of their time on triage [V22].
- **The noise is measured independently.** 92.0% false positives in SBOM-based scanning [V21].
- **Buyers already have a paid fix.** Reachability SCA and hardened images are both bought for this reason [V05, V08, V15]. The [domain evaluation](2026-12-16-post-ai-appsec-domain-evaluation-validated.md) found the same: patched-dependency suppliers prove buyers pay to make the work disappear.
- **Not shown:** a team that already runs reachability and still loses money or fails an audit on the residue.

### 6. Regulation, checked against the text

| Claim | Finding | Evidence |
|---|---|---|
| CRA reporting starts 2026-09-11 | **Confirmed.** Article 71(2): the Regulation applies from 2027-12-11; "Article 14 shall apply from 11 September 2026" | V17 |
| What Article 14 requires | Notify any **actively exploited** vulnerability in the product: early warning "within 24 hours", notification "within 72 hours", final report within 14 days of a fix. It also covers severe incidents. It does not cover ordinary scanner findings | V18 |
| Vulnerability-handling duties | Article 13(6): on finding a vulnerability in a component, report it upstream and remediate it under Annex I Part II. Article 13(8): handle vulnerabilities for a support period of at least five years. Annex I Part II (proposal wording): "identify and document vulnerabilities and components", including an SBOM. These apply from 2027-12-11 | V19, V20 |
| Does a "not affected" call need an auditable record? | **Yes in effect, but VEX is not named.** Article 13(7): manufacturers "shall systematically document ... vulnerabilities of which they become aware". Article 13(13): keep technical documentation "for at least 10 years". The text does not mention VEX, reachability or AI | V19 |
| Component vulnerabilities and the 24-hour clock | Per law-firm summaries of the Commission guidance, a third-party component vulnerability must be reported only if it is exploitable and exploited in the manufacturer's own product. **Not read in the guidance itself** | V23 |
| Penalties | Up to €15 million or 2.5% of turnover for breaching Articles 13 and 14, per one secondary note. **Article 64 not opened** | V23 |
| DORA 4-hour/72-hour windows | Not checked. DORA concerns ICT incidents at financial entities, not VEX statements (my reading) | — |

Two consequences (opinion):

- **The CRA creates a record duty, not a triage-model duty.** Dependency-Track already keeps that record for free [V12].
- **The CRA makes wrong suppression costly.** A manufacturer that ships with a vulnerability it marked "not affected" on a model's confidence has a ten-year paper trail showing how it decided. That pushes buyers towards deterministic evidence and a named reviewer. The open agent designs found already forbid low-confidence "not affected" drafts and require human sign-off [V04].

The one volume the CRA does add is small. CISA added 377 entries to its exploited list in 2026 to 18 December [V24]. Each one that matches a manufacturer's SBOM starts a 24-hour question. That is roughly one a day across all products, before filtering by component. It is a high-stakes, low-volume decision, which is the opposite of what a bulk suppression gate serves.

### 7. Does local or open-weight matter?

Less than the pitch says.

- **Most firms do not ban hosted AI on code.** One survey of 900 security professionals found 15% prohibit AI code tools [V25]. That survey is from 2024 and is a snippet.
- **Where code must stay inside, there are already choices.** Black Duck's Coverity triage, Pixee, NVIDIA's pipeline and Dependency-Track all run inside the network [V03, V09, V10, V12].
- **Deterministic reachability needs no model at all.** A call-graph engine has no weights to host.
- **Not found:** a named buyer who rejected a reachability product because its AI was hosted.

### 8. Labels

- **Historical suppressions are a biased label.** No study of their quality was found. The nearest evidence is on the supplier side: most "not affected" statements carry no reason [V14], and in the Docker case "not affected" stood in for "will not be fixed" [V15].
- **Internal tickets are likely worse** (opinion). "Won't fix" mixes "unreachable", "no time" and "risk accepted". A model trained on them learns the team's habits, including the bad ones.
- **Fine-tuning does not fix calibration.** Kev fits one temperature, and one team reported wrong accepts rising fourfold after fine-tuning without re-tuning the threshold [V30].
- **Clean labels would come from a reachability engine or expert review.** VEX-Bench has 75 expert-labelled cases [V13]. That is an evaluation set, not a training set.

### 9. Can Kev-4B judge exploitability?

No evidence that it can, and several reasons to doubt it.

- **Frontier models with tools are at about 80%.** On VEX-Bench, GPT-5.5 and Claude Opus 4.6 reach roughly 80% F1 on the yes/no call. Only GPT-5.5 passes 70% on the justification [V13]. Those agents read repositories. Kev reads a prompt.
- **No small or open-weight result was found** on this task.
- **Kev's own limits bite here.** Validated context is 8,192 tokens; base knowledge is MMLU-Pro 0.565 against 0.840 for hosted Jev; option order can flip answers [V30].
- **Inputs are written by third parties.** Advisory text and supplier VEX arrive from outside. An inserted note reversed 24–33% of Kev-4B's correct verdicts in one study [V30].
- **Suppliers of this kind of tool say to check the output.** NVIDIA says all output should be vetted by a security analyst [V03].

### 10. Scorecard (opinion)

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 3 | Noise is measured [V08, V21] and triage load is reported [V22]. But the workaround is a bought product, and pain on the residue after reachability is unmeasured | Medium: one independent study plus vendor data; nothing on the residue |
| Buyer and budget | 3 | AppSec leads buy SCA with reachability today [V05–V08], so a budget line exists. It belongs to the incumbents. CRA adds a record duty from 2027 [V19] | Low: no buyer contacted |
| Product advantage | 1 | The decision ships from at least six vendors, with VEX output and self-hosted options [V01–V12]. The pitch's inputs omit the code | Medium: several independent vendor documents agree; deployment details partly unconfirmed |
| Acquisition and distribution | 2 | Crowded platforms and free tools hold the channel [V05–V12]. No distinct route to the buyer found | Low: desk research only |
| Economics | U | No price or cost data gathered | — |
| Feasibility and delivery | 2 | Running a small model in CI is easy. Accuracy is unproven and unlikely [V13, V30]; labels are biased [V14, V15] | Medium on accuracy doubts; low on labels |
| Repeat demand and expansion | U | No usage evidence | — |
| Founder advantage | U | Not assessed | — |

### 11. Critical risk

**After reachability, hardened images and supplier VEX have done their work, the decisions left are few, high-stakes and need evidence a text model does not have.** No payer was found who runs those tools, still loses on the remainder, and needs the answer from a local model.

### 12. Next test, with thresholds set in advance

**Step 1: six calls with AppSec or product-security leads who already run reachability SCA** (at least three at device or software makers in CRA scope). Ask for last month's count of dependency findings left after reachability, hours spent deciding them, how a "not affected" call is recorded, and whether hosted AI is barred for this work.

- **Pass:** at least 3 of 6 report more than 10 hours a week on the remainder, and at least 2 of those say hosted AI is not allowed.
- **Kill:** 1 or fewer report that load, or 4 or more say their current tool or image supplier already clears it.
- **Cost limit:** two weeks.

**Step 2, only on a pass: a bench run on VEX-Bench.** Give Kev-4B the pitch's four inputs for the 75 cases, stock and after fine-tuning on a separate set.

- **Pass:** at a threshold that gives zero wrong "not affected" calls on expert-labelled exploitable cases, it clears at least 30% of the truly not-affected cases, and an injected line in the advisory flips under 1% of verdicts.
- **Kill:** anything less. The Gemini run proposed 40% suppression on one firm's closed tickets. That test would grade the model against biased labels (section 8), so it is not used.

### 13. Recommendation (opinion; the owner decides)

- **Do not add to POTENTIAL-IDEAS.** It fails as the earlier six did: incumbents own the decision, and they hold better evidence than the pitch would give the model.
- **No reshape is recommended as a Kev idea.** Two were considered:
  - *Checking supplier VEX claims.* The 9.2–28.9% disagreement is a real opening [V14]. But the work is patch and binary analysis, and Chainguard, Minimus and Docker are already fighting over it in public [V15]. It would need its own vetting, without Kev.
  - *A CRA exploitability record for product-security teams.* This is the PSIRT buyer already listed in the domain evaluation's next interviews. Carry two questions into those calls: how a "not affected" decision is recorded today, and how the 24-hour question is answered when an exploited CVE matches the SBOM. No new idea line is needed for that.
- **Space fit:** the idea does sit inside AI AppSec scope. No `DECISIONS.md` entry is proposed.

### 14. Check of the Gemini claims

| Claim relied on | Result |
|---|---|
| CISA's KEV catalog added 324 vulnerabilities from 2026-01-01 to 2026-11-27 | **Confirmed** from CISA's feed. 245 for all of 2025 is also confirmed. The total reached 377 by 2026-12-18 [V24] |
| Vicarius 2026 survey: 79% had an incident from a known vulnerability; n=300 | **Confirmed in press coverage** (snippet). Corrected in emphasis: respondents were at 500–2,000-employee firms, the survey was run for a vendor, and it measures slow remediation, not scanner noise. It does not support the triage pitch [V26] |
| "Scanners flood teams with unreachable CVEs" | **Confirmed** [V08, V21] |
| "Endor Labs and Minimus focus on reachability or minimal base images; resolving conflicting prose ... remains manual" | **Corrected.** Red Hat, NVIDIA, Checkmarx and others ship AI that produces the verdict and the VEX file [V01, V03, V11]. And there is little prose to resolve [V14] |
| Local reason: source and SBOM confidentiality | **Weak.** Self-hosted options exist [V03, V09, V10, V12]; no buyer refusal was found |
| Labels: historical VEX suppressions and "won't fix" tickets | **Unverifiable, and doubtful.** No study of label quality; supplier-side evidence shows unexplained and misused "not affected" [V14, V15] |
| Buyers include DORA-covered financial firms | **Unverified.** DORA not checked; the CRA covers manufacturers of products with digital elements [V19] |
| Kev limits (calibration, context, knowledge) | **Not rechecked.** Used as given [V30] |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| V01. Red Hat's Exploit Intelligence checks whether a flagged CVE is exploitable at function level, is built on NVIDIA's agent toolkit, and when a CVE is a false positive "generates a CSAF VEX file" that Trusted Profile Analyzer ingests. The post stresses "human-verifiable proof" and names no approval step | [Red Hat blog](https://redhat.com/en/blog/agentic-ai-red-hat-openshift-and-nvidia-shifting-precision-security) | 2026-07-17 / 2026-12-20 | Vendor blog, opened; no accuracy or time figures; does not say where the model runs |
| V02. Trusted Profile Analyzer 3.1 release notes call Exploit Intelligence generally available, taking SBOM files or repository URLs and producing exploitability reports and VEX. The admin guide describes Kubernetes workloads, a customer-provided MongoDB database and a configurable pool of LLM requests | [Release notes](https://docs.redhat.com/en/documentation/red_hat_trusted_profile_analyzer/3.1/html/release_notes/introduction); [admin guide](https://docs.redhat.com/en/documentation/red_hat_trusted_profile_analyzer/3.1/html/administration_guide/exploit-intelligence-system-components_admin) | n.d. / 2026-12-20 | Search snippets only; pages returned HTTP 403; LLM hosting and disconnected install not confirmed |
| V03. NVIDIA's vulnerability-analysis blueprint takes a scanner's CVE list, the SBOM and source locations and assigns a VEX status. The earlier version used four Llama 3 models, three LoRA fine-tuned. Self-hosting the model services is optional. NVIDIA says output should be vetted by a security analyst | [NVIDIA developer blog](https://developer.nvidia.com/blog/applying-generative-ai-for-cve-analysis-at-an-enterprise-scale/); [blueprint card](https://build.nvidia.com/nvidia/vulnerability-analysis-for-container-security/blueprintcard) | n.d. / 2026-12-20 | Search snippets only; the card page rendered navigation only; current model list not verified |
| V04. Microsoft's hve-core VEX agent may draft "not affected" only when the vulnerable symbol is provably unreachable, falls back to "under investigation" otherwise, and requires a code-owner reviewer. StellaOps documents an AI flow proposing "not affected" with a justification and a confidence score | [hve-core docs](https://microsoft.github.io/hve-core/docs/agents/security/vex-capability); [StellaOps flow](https://git.stella-ops.org/stella-ops.org/git.stella-ops.org/src/branch/main/docs/flows/12-vex-auto-generation-flow.md) | n.d. / 2026-12-20 | Search snippets only; project documentation, not evaluations |
| V05. Endor Labs does function-level reachability across direct and transitive dependencies, exports VEX with reachability per CVE, and claims a 92% cut in SCA findings. A Checkmarx comparison page describes Endor as SaaS | [Endor Labs SCA](https://www.endorlabs.com/use-case/sca-with-reachability); [Checkmarx comparison](https://checkmarx.com/endor-labs/) | n.d. / 2026-12-20 | Search snippets only; vendor claims; the SaaS statement is a competitor's |
| V06. Semgrep's whitepaper claims reachability in 11 languages; its table lists no C or C++ entry. Its own blog argues transitive call-graph reachability over-reports | [Semgrep whitepaper](https://semgrep.dev/assets/content/whitepapers/semgrep-reachabilityanalysis-whitepaper-1225.pdf); [Semgrep blog](https://semgrep.dev/blog/2024/overrated-and-underperforming-transitive-reachability-analysis) | 2025-12; 2024 / 2026-12-20 | Search snippets only; vendor material |
| V07. Snyk's reachability "errs on the side of work-reduction", ignoring minor branches | [Dark Reading](https://darkreading.com/application-security/reachability-analysis-static-security-testing-overload) | n.d. / 2026-12-20 | Search snippet only |
| V08. Mend: in November 2026, 53% of 45.8 million findings were unreachable, across about 1.5 million scans and 714 organisations; the monthly share stayed between 49% and 60% from January. "Mend.io uses AI to identify the vulnerable code behind each CVE automatically, at scale" | [Mend blog](https://www.mend.io/blog/vulnerability-reachability-data-2026/) | 2026-12-11 / 2026-12-20 | Vendor data, opened; customers of one vendor; languages not listed |
| V09. Black Duck: Coverity "AI Triage for C and C++ is now generally available, and it works with open-weight LLMs", through any OpenAI-compatible API, "No public internet required". Black Duck Signal has a bring-your-own-model configuration with an SCA agent | [Black Duck blog](https://www.blackduck.com/blog/coverity-ai-sast-triage.html) | 2026-12-17 / 2026-12-20 | Vendor blog, opened; SAST, not SCA; no accuracy figures; the Signal item is a search snippet |
| V10. Pixee supports air-gapped deployment with model requests routed to a customer-hosted endpoint; web-dependent features do not work there | [Pixee docs](https://docs.pixee.ai/enterprise/air-gap) | n.d. / 2026-12-20 | Search snippet only; vendor documentation |
| V11. Checkmarx: "Reachability confirms that code can run, not that an attacker can abuse it". Its Attackability feature traces attacker input to impact and returns exploitable, not exploitable or risk accepted, for SCA, SAST and other findings | [Checkmarx blog](https://checkmarx.com/blog/ai-llm-tools-in-application-security/reachability-was-a-breakthrough-but-now-its-not-enough/) | 2026-03-24 / 2026-12-20 | Vendor blog, opened; on-prem availability not stated |
| V12. OWASP Dependency-Track records an analysis state and justification per finding with "a permanent, exportable audit trail", applies policies to the same fields, and generates CycloneDX VEX from audit decisions | [Dependency-Track features](https://dependencytrack.org/features); [vulnerability policies](https://dependencytrack.github.io/hyades/snapshot/usage/policy-compliance/vulnerability-policies/) | n.d. / 2026-12-20 | Search snippets only; open-source project docs |
| V13. VEX-Bench: 75 expert-labelled real cases in Python, Java and Go; nine models across three agent harnesses; GPT-5.5 and Claude Opus 4.6 reach roughly 80% F1 on yes/no status; only GPT-5.5 passes 70% macro-F1 on the justification. Authors state that reachability does not imply exploitability | [arXiv 2609.08040](https://arxiv.org/abs/2609.08040) | 2026-09-07 / 2026-12-20 | Preprint, abstract read; no small or open-weight results in the abstract; the reachability statement is from a search snippet |
| V14. "Not Affected, Says Who?": across Red Hat, SUSE and Ubuntu VEX (about 94,700 CVEs, over 108 million "not affected" statements), an estimated 23% of Red Hat's "not affected" CVEs state a specific reason; SUSE's give none; Ubuntu gives no note for 67%; suppliers disagree in 9.2–28.9% of comparable cases | [arXiv 2612.06042](https://arxiv.org/abs/2612.06042) | 2026-12-03, rev. 2026-12-07 / 2026-12-20 | Preprint, abstract read; one author; Linux distributors only |
| V15. Chainguard says Docker Hardened Images marked glibc CVE-2026-0861 and CVE-2026-0915 "not affected" on the basis of Debian's "no-dsa" tag, though "no patch has been applied"; Docker Scout and other VEX-reading scanners then hide them | [Chainguard blog](https://www.chainguard.dev/unchained/going-deep-upstream-distros-and-hidden-cves) | 2026-02-25 / 2026-12-20 | Competitor's account, opened; Docker's response not found |
| V16. VEX-generating tools (Trivy, Grype, DepScan, Scout, Snyk, OSV, Vexy) show "a low level of consistency" on the same container images. Docker's VEX is applied automatically by Scout and can be read by Trivy and Grype | [arXiv 2503.14388](https://arxiv.org/abs/2503.14388v2); [Docker docs](https://docs.docker.com/dhi/core-concepts/vex.md) | 2025-03, rev. 2026-03 / 2026-12-20 | Search snippets only; the paper measures consistency, not accuracy |
| V17. CRA Article 71(2): "This Regulation shall apply from 11 December 2027. However, Article 14 shall apply from 11 September 2026" | [CRA Article 71 (mirror)](https://www.european-cyber-resilience-act.com/Cyber_Resilience_Act_Article_71.html) | 2024-10-23 / 2026-12-20 | Primary text on a third-party mirror, read in full; EUR-Lex did not load |
| V18. CRA Article 14(1)–(2): notify "any actively exploited vulnerability contained in the product"; early warning "within 24 hours", notification "within 72 hours", final report "no later than 14 days after a corrective or mitigating measure is available". Article 14(3)–(4) covers severe incidents | [CRA Article 14 (mirror)](https://www.european-cyber-resilience-act.com/Cyber_Resilience_Act_Article_14.html) | 2024-10-23 / 2026-12-20 | Primary text on a third-party mirror, read in full |
| V19. CRA Article 13: (6) report component vulnerabilities upstream and remediate under Annex I Part II; (7) "systematically document ... vulnerabilities of which they become aware"; (8) support period "at least five years"; (13) keep technical documentation "for at least 10 years". No mention of VEX, reachability or AI in Article 13 | [CRA Article 13 (mirror)](https://www.european-cyber-resilience-act.com/Cyber_Resilience_Act_Article_13.html) | 2024-10-23 / 2026-12-20 | Primary text on a third-party mirror, read in full; Annex VII not opened |
| V20. CRA Annex I Part II, 2022 proposal wording: "identify and document vulnerabilities and components contained in the product, including by drawing up a software bill of materials"; "address and remediate vulnerabilities without delay" | [CRA Annex I, proposal text (mirror)](https://www.european-cyber-resilience-act.com/Cyber_Resilience_Act_Annex_1.html) | 2022-09-15 / 2026-12-20 | **Proposal text, not the final Regulation.** Final Annex I not opened; wording may differ |
| V21. Across 2,414 open-source repositories, SBOM-based vulnerability scanners had a 92.0% false-positive rate, mainly from unreached code; function-call analysis removed 61.9% of those false alarms | [arXiv 2511.20313](https://arxiv.org/abs/2511.20313) | 2025-11-25, rev. 2026-04-17 / 2026-12-20 | Preprint, abstract read; open-source repositories, not enterprise code |
| V22. StackHawk survey of 250+ AppSec stakeholders (December 2025): 71% cite alert fatigue as a moderate to critical challenge; 50% say teams spend "40% or more of their time triaging and prioritizing findings" | [StackHawk blog](https://www.stackhawk.com/blog/2026-state-of-appsec-survey-survival-guide/) | 2026-01-22 / 2026-12-20 | Vendor-published survey, opened; panel provider unnamed; covers all AppSec findings, not SCA alone |
| V23. Commission CRA guidance (C/2026/6013) has a section on known exploitable vulnerabilities; law-firm summaries say a component vulnerability must be reported only if exploitable and exploited in the manufacturer's own product, and that cost or risk appetite alone do not justify leaving a known vulnerability. A CSA note puts fines for Articles 13 and 14 at up to €15 million or 2.5% of turnover | [Commission guidance](https://eur-lex.europa.eu/eli/C/2026/6013); [Heuking summary](https://www.heuking.de/en/news-events/newsletter-articles/detail/commission-guidelines-on-the-cyber-resilience-act-what-manufacturers-need-to-know-now.html); [CSA note](https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-cra-reporting-deadline-20260903-csa-sty/) | 2026 / 2026-12-20 | Search snippets only; guidance is non-binding and did not load; Article 64 not opened; sources disagree on the guidance's dates |
| V24. CISA's KEV feed (released 2026-12-18) holds 1,861 entries. Added by year: 2025: 245; 2026: 377 to date. Added 2026-01-01 to 2026-11-27: 324 | [CISA KEV JSON feed](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json) | 2026-12-18 / 2026-12-20 | Primary data; counted by `dateAdded` in this session |
| V25. A survey of 900 CISOs and AppSec professionals found 15% of organisations prohibit AI code-generation tools | [The Decoder](https://the-decoder.com/15-of-companies-ban-code-ai-but-99-of-developers-use-it-anyway/) | 2024 / 2026-12-20 | Search snippet only; vendor (Checkmarx) survey; two years old; about code generation, not security tooling |
| V26. Vicarius 2026 remediation report: 79% of 300 IT and security leaders (US and UK, firms of 500–2,000 employees) had an incident in 12 months involving a known vulnerability; 20 of 300 had removed manual remediation | [Help Net Security](https://www.helpnetsecurity.com/2026/07/16/ciso-vulnerability-remediation-gap/) | 2026-07-16 / 2026-12-20 | Search snippet only; vendor-commissioned survey; about remediation speed, not triage noise |
| V27. Socket says its application reachability typically marks about 80% of vulnerabilities unreachable, and that a "not affected" VEX status must carry a justification | [Socket glossary](https://socket.dev/glossary/vex.md) | n.d. / 2026-12-20 | Search snippet only; vendor claim; context only, not relied on |
| V28. A May 2026 NIST supply-chain forum talk covered "a vulnerability reachability analysis update" | [NIST CSRC](https://csrc.nist.gov/presentations/2026/automation-for-risk-mediation) | 2026-05-20 / 2026-12-20 | Event page, opened; slides not read; context only |
| V29. No YC 2025–2026 company doing VEX automation was found. Cybeats markets reachability checks and draft VEX with an AI layer; Vigilant Ops raised a US$2 million seed for SBOM automation | [YC security directory](https://ycombinator.com/companies/industry/security); [Cybeats](https://www.cybeats.com/sbom-system-of-record) | n.d. / 2026-12-20 | Search snippets only; a no-result search, not proof of absence |
| V30. Kev limits used here: validated context 8,192 tokens on Kev-4B; MMLU-Pro 0.565 against Jev's 0.840; one scalar calibration temperature; a reported fourfold rise in wrong accepts after fine-tuning without re-tuning the threshold; option order can flip answers; an "evaluator note" reverses 24–33% of Kev-4B's correct verdicts | [Gemini output](../../physical-ai/sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md); [Kev edge decision models](../../physical-ai/reports/2026-12-19-kev-edge-decision-models.md) (E03); [decision-model opportunities](../../physical-ai/reports/2026-12-19-decision-model-opportunities.md) (D29) | 2026-12-19 / 2026-12-20 | Internal reports and an unverified import; not rechecked; the fine-tuning account is a forum self-report |

## Implications

- The SBOM/VEX pick joins the six earlier Kev ideas: an incumbent owns the decision. Here the incumbents also hold the deciding evidence (the code), which the pitch withholds from the model.
- The pattern suggests a filter for future Kev ideas: reject any where the answer depends on an artefact outside the prompt (opinion).
- The CRA matters to this space as a record and deadline duty on manufacturers. That belongs to the PSIRT segment already in the domain evaluation, not to a triage model.
- Supplier VEX claims are unexplained and inconsistent. That is the most interesting finding here and may deserve its own look, without Kev.

## Open questions

- After reachability, how many dependency findings a week does a team still decide by hand, and how long does each take?
- Does Red Hat's Exploit Intelligence run with a customer-hosted model in a disconnected cluster?
- What does the final Annex I, Annex VII and the Commission guidance say about recording a "not exploitable" conclusion?
- Has any buyer refused a reachability product because its AI was hosted?
- How does a small open-weight model score on VEX-Bench?
- Did Docker answer the Chainguard claim, and has any scanner started checking supplier VEX against the binary?
