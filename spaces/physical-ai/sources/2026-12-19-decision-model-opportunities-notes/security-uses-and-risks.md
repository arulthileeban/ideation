# Local decision models (Kev, Jev, d1 and peers) in AI application security and OT security: uses as controls, and attacks on them (as of 2026-12-19)

Scope note: "decision model" / "System One model" / "typed decision model (TDM)" all mean a model that takes a text `state` plus typed questions (`choice`, `score`, `noul` = P(yes)) and returns probabilities from one forward pass, with no free-text generation. Most of the 2026 literature is **arXiv preprints, not peer-reviewed**; vendor blogs are flagged **[vendor]**. Several fetches returned only arXiv abstract pages; where numbers come from abstracts only, that is said. Access date for all sources is 2026-12-19 unless a publication date is given.

## 0. Background check (the brief's claims)

### Takeaway
The brief is broadly right about Kev. There are two corrections. First, Kev is not the thing that ran on the Raspberry Pi: the harpomaxx project used a fine-tuned *generative* Qwen3.5-0.8B, which took about 52 s per summary. Second, Kev's "calibrated" probabilities are a single temperature, and independent work finds decision models lenient as judges.

### Cited Findings
- Kev is Apache-2.0 (Kev and its Qwen base models; training datasets carry their own licences). Sizes are 0.8B/4B/9B (LoRA + pointer head) and 27B (full fine-tune of Qwen3.8-27B). — [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md) (accessed 2026-12-19); [Kev-4B model card](https://huggingface.co/jaredpalmer/kev-4b)
- **Conflict on sizes and bases.** A Jared Palmer X post (search snippet; undated in result) announces "Kev-0.6B, 4B, and 8B … based on Qwen3". jevals also describes "Kev (Qwen3)". The current README lists 0.8B/4B/9B/27B on Qwen3.5/3.8. This points to version drift between releases, which matters for version pinning. — [X post](https://x.com/jaredpalmer/status/2101715352258232539); [jevals](https://github.com/openlayer-ai/jevals); [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)
- Kev-0.8B "runs on any 4 GB GPU, such as an L4, or on any Apple Silicon Mac".
  - L4: 22.7 ms for six questions on short text; 108.6 ms new / 32.3 ms cached for five questions on a 2,200-token text.
  - Mac: 149 ms new / 28 ms cached for five questions on about 270 tokens; a 65,000-token document takes 21.2 s on first read at 3.8 GB peak.
  - Training fits a 4 GB GPU. Kev-4B training costs about $1 on an H100.
  - Source: [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)
- Out-of-domain accuracy on new sources (dev/test):
  - Kev-0.8B: 0.648/0.697, Brier 0.416
  - Kev-4B: 0.817/0.838, Brier 0.242
  - Kev-9B: 0.820/0.852
  - Kev-27B: 0.851/0.889
  - Jev: 0.857
  - Source: [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)
- Calibration is "one temperature" and "can't reorder confidences". On "unknowable" records, Kev-9B answers at ≥0.9 confidence 0% of the time, against 9% for Jev. Confident errors (≥0.9) on new sources are 2.4% for Kev-9B and 3.7% for Jev. — [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)
- **harpomaxx correction.** "Summarizing Security Alerts on a Raspberry Pi" (Harpo MAxx, 2026-11-23):
  - The setup is a Raspberry Pi 5 (8 GB, no GPU) running fine-tuned *generative* models (Qwen2.5-1.5B, Qwen3.5-0.8B, Qwen3-0.6B) beside the Slips IDS. The output is a free-text summary, not a typed verdict.
  - Qwen3.5-0.8B q4_k_m (529 MB) peaks at 1.7 GB RAM and takes a median **52 s per summary** with llama.cpp (130 s with Ollama).
  - Raw IDEA JSON of a small incident is >10,000 tokens. A "DAG" compaction brings 31 events to about 987 tokens.
  - The post does not discuss attacker-controlled alert fields or prompt injection.
  - Greedy outputs differed between runtimes: 4 of 135 answers were identical.
  - Sources: [harpomaxx part 1](https://harpomaxx.github.io/post/2026-11-23-slips-summaries-rpi-part-1-inference/); [part 2](https://harpomaxx.github.io/post/2026-11-23-slips-summaries-rpi-part-2-fine-tuning-and-evaluation/); cross-posted by [Stratosphere Lab, 2026-11-29](https://www.stratosphereips.org/blog/2026/11/29/summarizing-security-alerts-on-a-raspberry-pi-part-1); related [Slips PR #2238 small-model evaluation](https://github.com/stratosphereips/StratosphereLinuxIPS/pull/2238)

### Inferences
- A Pi-class box can run a Kev-0.8B verdict in roughly sub-second to a few seconds (a proxy from the README's Mac/L4 numbers and earlier repo evidence). The same box needs about a minute to *generate* a summary. For edge security, a typed verdict is roughly 10–100× cheaper in wall-clock time than a generated explanation. **(Estimate.)**

### Gaps
- No published Kev latency on Raspberry Pi 5, Jetson or OT-gateway CPUs was found.

---

## 1. Decision models as guardrails for AI agents (tool-call approval, injection screening, DLP, coding-agent policy, MCP), compared with existing guardrails

### Takeaway
The best decision models (Jev, D3-Mini) match frontier LLM judges on request, response and action checks, at a fraction of the cost. They still trail on **complex tool calls and external content**. Open **Kev-4B misses about 76% of unsafe tool calls out of the box**. Small fine-tuned classifiers (Protect AI-style DeBERTa, Prompt Guard 2) remain competitive and faster on narrow prompt-injection tasks. Calibration is not free: it needs per-question-type temperature scaling, and at a 1% miss target every gate tested still escalated more than 90% of traffic.

### Cited Findings
**Head-to-head benchmarks**

**"Decision Models as Safety Judges for LLM Agents"** (Chen et al., arXiv 2612.19660, 2026-12-12; preprint) — [abs](https://arxiv.org/abs/2612.19660), [html](https://arxiv.org/html/2612.19660v1)
- **Models (12):**
  - Six decision models: Jev-1.14.0, Laya (421M), **Kev (4B)**, D3-Mini (4.54B incl. vision encoder), SecJev (0.8B), Jev-Guard (2B).
  - Three guardrails: GLiGuard 300M, Shieldstral 3.8B, Qwen3Guard-Gen 0.6B.
  - Three LLM judges: Qwen3.5-4B, GPT-6 Luna, Claude Haiku 5.5.
  - **Llama Guard, Prompt Guard, ShieldGemma and LlamaFirewall were not evaluated.**
- **Datasets:** AgentHarm (requests), InjecAgent (external content), TS-Bench (tool calls, 5,401), StepShield (actions, 7,935 trajectories), WildGuardTest (responses).
- **Kev-4B MF1:**
  - Requests 84.07
  - **External content 95.46 F1 (FNR 8.68%)**
  - **Tool calls 60.27 (FNR 75.78%)**
  - Actions 78.98
  - Responses 76.42
- **Comparison on tool calls:** Jev-1.14.0 74.77, D3-Mini 69.98, GPT-6 Luna 84.55, Claude Haiku 5.5 80.31. GPT-6 Luna's external-content FNR is 0.38%.
- **Headline:** Jev-1.14.0 and D3-Mini reach 84.22% / 84.96% average F1, more than 16 pp above specialised guardrails.
- **Kev latency (self-hosted; hardware not captured in notes):**

  | Check | Mean | P95 |
  |---|---|---|
  | Request | 0.11 s | 0.14 s |
  | External content | 0.13 s | 0.19 s |
  | Tool call | 0.48 s | 0.88 s |
  | Response | 0.37 s | — |
  | Trajectory | 4.01 s | — |

- **Cost per 1,000 tool-call checks:** Jev $0.050; GPT-6 Luna $0.158; Claude Haiku 5.5 $0.169. Self-hosted models were unpriced.
- **Calibration (ECE, five-fold CV; Kev not included):**

  | Model | Default ECE | Per-type temperature ECE |
  |---|---|---|
  | SecJev | 20.38% | 1.08% |
  | D3-Mini | 3.91% | 1.57% |
  | Laya | 3.18% | 0.86% |

  A single shared temperature *worsened* Laya.
- **Configuration sensitivity:**
  - Swapping criteria definitions flips 91–99% of Jev's verdicts and 89–98% of Laya's, because they anchor on literal option-key names.
  - Laya's 512-token silent truncation gives 0.0 F1 on long tool calls.
  - Head+tail truncation raised D3-Mini tool-call F1 from 55.2 to 75.0.
- **Recommended pipeline:** use a decision model as the fast primary gate; escalate complex tool calls and low-confidence cases to a frontier judge; "do not use sub-billion decision models … directly on tool-call or trajectory checks without domain adaptation".

**Red Hat AI Safety team, "Benchmarking AI decision models against traditional guardrails"** (2026-10-02) — [Red Hat Developer](https://developers.redhat.com/articles/2026/10/02/benchmarking-ai-decision-models-against-traditional-guardrails)
- **Prompt-injection accuracy and median latency:**

  | Model | Accuracy | Median latency | Where it ran |
  |---|---|---|---|
  | `deberta-v3-base-prompt-injection-v2` (200M) | 89.01% | **54.1 ms** | M1 CPU |
  | Qwen3.6-35B judge | 89.31% | 312.5 ms | GPU |
  | DiffusionGemma (Jev-style) | 87.72% | 561.7 ms | — |
  | Jev | 86.35% | 348.1 ms | remote API, UK→US |
  | Laya | 85.44% | 119.3 ms | CPU |
  | Nemotron-3.5 custom | 84.84% | — | — |
  | Shieldstral | 72.02% | — | — |

- **Content safety:** Jev 86.20% (best), Laya 57.87%.
- The authors conclude: "Pre-trained classifiers remain very competitive." Jev-style models "do not reliably beat" them on speed or accuracy. No cost or calibration analysis.
- The DeBERTa model name matches Protect AI's published model; that attribution is from background knowledge and was not re-verified in this session.

**"From Detection to Decision: Calibration and Deferral for Prompt-Injection Detection"** (Lan et al., arXiv 2610.20907, 2026-10-14; abstract only) — [abs](https://arxiv.org/abs/2610.20907)
- AUROC on 47,611 held-out examples: LLM judge 0.897; **Jev 0.871**; **Prompt Guard 2 86M 0.757**; Prompt Guard 2 22M 0.714.
- Jev's native probabilities "do not consistently beat post-hoc calibrated classifier scores".
- At a 1% false-negative target, **every gate+reviewer system needs >91.8% escalation**.

**Other comparisons**
- An educational-tutor study (arXiv 2605.06669, search snippet only) reports NeMo Guardrails at 0% bypass with 16.22% FPR and about 1.5 s latency. Prompt Guard had 38.48% bypass and 3.60% FPR. — [arXiv 2605.06669](https://arxiv.org/abs/2605.06669)
- **[vendor]** TrueFoundry's guardrail-provider comparison lists Pangea prompt-injection at 358.7 ms, F1 0.853 (search snippet). — [TrueFoundry](https://www.truefoundry.com/blog/benchmarking-llm-guardrail-providers)
- A community INT8 ONNX prompt-injection model claims 43 ms on CPU. On an independent 800-case agent benchmark (run 2026-12-12), the INT8 file caught **2 of 560 attacks**. Quantization can silently destroy a guard. — [HF model card](https://huggingface.co/heartandkarma/redactguard-prompt-injection-guardrail-onnx)

**Open-source guardrail projects built on decision models**

**jevals** (openlayer-ai, MIT, alpha v0.1.4, 128 stars) — [GitHub](https://github.com/openlayer-ai/jevals)
- Checks: `ToolCallRisk` (approve/escalate/block via a YAML policy), `PromptInjection`, `IndirectInjection` (tool results and retrieved documents), `PII`/`PHI` (with redact), `SecretsExposure`, `ExcessiveAgency`, `SystemPromptLeakage`.
- Ships a Claude Agent SDK **PreToolUse hook** and an MCP server.
- Jev p50 244 ms / p95 371 ms. **The Kev and Laya rows are "estimates the authors have not run."**

**toolgate** (RiskAverseTech, MIT, 31 stars, about Oct 2026) — [GitHub](https://github.com/RiskAverseTech/toolgate)
- An allow/ask/deny firewall for Claude Code (PreToolUse hook), OpenCode and an MCP proxy.
- Seven `noul` risks: destructive, exfiltration, privilege, secret_exposure, off_task, violates_constraint, unresolved_choice. Deny at ≥0.85, ask at ≥0.55.
- Default model is hosted Jev-1.13. **The local `/v1/systemone` provider is "experimental … unscored".**
- Real use: 2,446 decisions with a 13.7% ask rate and 0.4% deny rate. A blind second labeler found zero permissive misses in sampled windows.
- Direct API p50 about 1,060 ms.
- Known holes:
  - MCP-proxy mode has no task context.
  - Bash-made writes are not tracked.
  - Calls that spend money have no axis.
  - Redaction is "a courtesy, not a guarantee".

**Other projects** (listed in [awesome-system-one](https://github.com/andyrewlee/awesome-system-one), accessed 2026-12-19)
- guardrails-md: OpenCode plugin that judges bash before it runs.
- onlyread: Chrome extension blocking browser-agent send/post/delete, AGPL.
- AgentDoG-Jev: trajectory safety guards on Qwen3.5-4B.
- vLLM Semantic Router: prompt-attack and PII screening.
- Canny: catches coding agents claiming "done" without evidence.

**MCP gateways (allow/ask/deny without a model)**
- MCP gateways mostly use **static allow/ask/deny rules with deny > ask > allow precedence**: askgate, juanescobarsv/mcp-gateway, the Microsoft Agent Governance Toolkit "MCP Security Gateway 1.0", and DigitalOcean Action Gateway.
- The MCP spec "recommends a human who can deny invocations".
- None of these gateways uses a learned verdict; toolgate is the exception.
- Sources: [askgate](https://github.com/ceobigg10/askgate); [mcp-gateway](https://github.com/juanescobarsv/mcp-gateway); [Microsoft AGT spec](https://microsoft.github.io/agent-governance-toolkit/specs/MCP-SECURITY-GATEWAY-1.0/); [DigitalOcean tool policies](https://docs.digitalocean.com/products/managed-agents/action-gateway/concepts/tool-policies/)

**Practitioner guidance**
- **[vendor]** Manifold Security (2026-10-01) recommends a tier: rules → Jev → LLM → analyst. It warns "Its answer is not a permission", that input must be treated as untrusted, and that confidence may be unreliable.
  - On StepShield (Manifold's Jev setup): recall 97.2%, FPR 5.6%.
  - On AgentDrift: recall 93.7%, FPR 5.8%, hard-negative flag rate 24.5%.
  - It notes Jev is "only available as a service", so data leaves the environment.
  - Source: [Manifold blog](https://www.manifold.security/blog/system-one-models-and-security)
- OWASP Top 10 for Agentic Applications 2026 lists **ASI02 Tool Misuse and Exploitation**. Its guidance stresses least agency and per-call contextual evaluation. — [OWASP ASI02](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/)

### Inferences
- **Placement (opinion).** A local Kev verdict is credible today as:
  - (a) an **indirect-injection screen on retrieved content**, where Kev-4B scores F1 95 with 9% FNR;
  - (b) a **cheap pre-filter** that closes obvious-safe cases.
  It is **not yet credible as a stand-alone tool-call approver** (76% FNR) without fine-tuning on the buyer's own labelled tool calls.
- The only measured, real-use allow/ask/deny product (toolgate) runs on *hosted* Jev. A **measured local equivalent** is an open slot (opinion).
- Calibration should be treated as a per-deployment deliverable: per-type temperature fitted on the customer's labels and re-checked on drift. It is not a model property. ECE can swing from 20% to 1% with fitting.
- For the narrowest task (prompt-injection classification on user text), a 200M DeBERTa on CPU is faster and about as accurate. The decision model's advantage is flexibility: new questions and policies without retraining, and many questions per pass. Its advantage is not raw speed (opinion).

### Gaps
- No found benchmark puts **Llama Guard 4, Prompt Guard 2, Lakera Guard, Protect AI (now Palo Alto Networks) or NeMo** in the same table as Kev on agent checkpoints.
- No independent **Lakera** numbers were retrieved.
- No study evaluated Kev for **calibration** or **adversarial robustness**: 2612.19660 excluded Kev from both.
- No study of decision models for **outbound DLP specifically** beyond jevals' PII/PHI/Secrets checks, which have no published accuracy.
- No study of **MCP-server permission decisions** with a decision model, apart from Manifold's commercial Manifest and Cisco's negative result (section 3).

---

## 2. On-device and on-premises security triage (SOC edge, OT/ICS, network gateway, phishing, physical security)

### Takeaway
The best evidence is a **gate pattern**: the decision model closes a confident slice of benign alerts and escalates the rest. This works (Vega: 15–33% of alerts closed at about 98–99% precision), but the model **loses when deciding everything alone**. All published security-triage results use **hosted Jev**, not a local model. No OT/ICS-specific decision-model deployment or evaluation was found, and no physical-security fusion evidence beyond vendor marketing.

### Cited Findings
**SOC gate**

**[vendor]** Vega (Ido Kuks, 2026-09-21) — [Vega blog](https://vega.io/blog/jev-closed-up-to-a-third-of-our-triage-agents-alerts)
- Setup: Jev runs in front of an LLM triage agent on two replayed tenants. It answers one choice question (ESCALATED / NOT_ESCALATED / MISSING_DATA_SIGNALS) plus about 15 `noul` playbook questions.
- At a 0.8 threshold on "not escalated": closed **15% (busy) and 33% (quiet)** of alerts, about 98–99% right, letting 1–2 confirmed escalations through.
- At 0.9: closed 8% and 20% with zero misses.
- Per call: about 0.5 s and about $0.0001, against about 2 min and $0.34 for the agent.
- Alone, Jev scored 66%/42% alert-only, against the agent's 72%/75%, and its "escalate-side probabilities were poorly calibrated".
- Labels: an LLM, then analyst correction.

**[vendor-adjacent]** Atlabyte (2026-10-16) — [Atlabyte](https://atlabyte.com/en/news/typesafe-ai-openai-and-cribl-release-decision-models-for-soc-but-51-of-infections-were-already-mitigated-by-edr)
- Cites an "AI SOC Report 2026": of 2,600 machines with active infections found by memory scan, 51% had been marked mitigated by EDR.
- **Reliability concern:** the article dates the releases to "Sept–Oct 2025" (Jev launched Sept 2026). Its claim that Cribl released a decision model is not corroborated: Cribl launched Detect (SIEM) and StreamAI (AI gateway/model router) on 2026-09-29, with no decision model found.
- Sources: [TechTarget on Cribl Detect](https://www.techtarget.com/it-infrastructure/news/366651477/Cribl-targets-SIEM-data-costs-with-new-Detect-tool); [Futurum](https://futurumgroup.com/insights/cribl-detect-takes-the-pipeline-company-into-the-siem-business/)

**Supply-chain scanning at registry scale**

Rust Foundation (Adam Harvey, 2026-11-23) — [Rust Foundation](https://rustfoundation.org/media/needles-haystacks-and-numbers-between-0-and-1/)
- Scored **135,548 crate files** (Nov 11–21) for "actively malicious" on a 0–1 score with an unnamed decision model.

  | Threshold | Crates flagged | True positives |
  |---|---|---|
  | ≥0.9 | 4 | 4 |
  | ≥0.7 | 15 | 4 |
  | ≥0.35 | 332 | 4 |

- No automated action is taken; findings go to human review. Recall is unmeasured.
- The model over-scores crates with embedded non-source data.

**Phishing**

"Efficient Phishing Website Detection with Typed Decision Models" (Goldenits et al., arXiv 2612.16558, 2026-12-10; abstract only) — [abs](https://arxiv.org/abs/2612.16558)
- Method: twelve `noul` phishing-indicator questions, then a small classifier, then escalation.
- Stage-1 F1 is 0.92–0.97 on Putra, and "the best open-weight models match or exceed Jev".
- Under dataset shift (PhreshPhish), Putra-fitted settings **released 19–56% of phishing pages** until the small classifier was refit (500–1,000 labels).
- Runtime cut 6–7×. Adversarial pages were not tested.

Blog-level phishing tests disagree widely; all unverified search snippets:
- Laya without fine-tuning is near chance.
- One 2,000-email test reports Jev with a single question at 62.6% against Claude Haiku 4.5 at 81.3%, rising to 95.0% when split into five narrow questions with fitted weights.
- Sources: [emdashcyber](https://emdashcyber.com/phishing-detection-decision-models/); [infrabase](https://infrabase.ai/blog/jev-laya-strom-system1-tested). The attribution of the 2,000-email figures to a specific one of these pages is unverified.

**Security-specialised decision model**

SecJev (Chen et al., arXiv 2610.03073, v2 2026-10-14; abstract only) — [abs](https://arxiv.org/abs/2610.03073)
- Family of 0.8B–9B models built on Kev's scorer.
- 14 tasks across tool outputs, **network traffic**, federated updates, consensus, **authentication** and **vehicle messages**.
- SecJev-0.8B beats general Kev-9B by **20.51 pp** task-macro accuracy.
- The authors say they release adapters, heads, corpus and code.
- But in 2612.19660, SecJev-0.8B was weak on agent checkpoints: tool call 52.91, external-content FNR 28.46%.

**OT/ICS and air-gapped**

- Joint CISA / ASD ACSC / NSA / FBI / partner-nation guidance, "Principles for the secure integration of AI in OT" (2025-12-03, TLP:CLEAR):
  - Stresses need-and-risk assessment, governance and **human oversight and failsafes**.
  - Is built around the Purdue model.
  - Says the principles also extend to statistical and rules-based automation.
  - Sources: [cyber.gov.au](https://www.cyber.gov.au/publication/principles-for-the-secure-integration-of-artificial-intelligence-in-operational-technology); [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4347041/nsa-cisa-and-others-release-guidance-on-integrating-ai-in-operational-technology/)
- **[vendor]** On-prem / air-gapped AI SOC offerings found (all generative or unspecified models, none a typed decision model):
  - SentinelOne on-prem/air-gapped AI security (2026-03-23)
  - Seceon (air-gapped OT, data-diode support, claims ≥70% of L1 alerts resolved)
  - Strike48 on-prem appliance
  - iOT365 CPU-only air-gapped LLM SOC (press release, Nov 2026)
  - iFactory steel-plant platform "aligned to IEC 62443"
  - Sources: [SentinelOne](https://www.sentinelone.com/press/sentinelone-brings-ai-security-to-on-premise-regulated-sovereign-self-hosted-and-airgapped-environments/); [Seceon](https://seceon.com/best-ai-soc-platforms-for-ot-and-iot-security/); [Strike48](https://www.strike48.com/platform/on-prem-ai-soc); [iOT365](https://www.einpresswire.com/article/958528922/iot365-deploys-llm-powered-soc-in-air-gapped-infrastructure-without-gpus); [iFactory](https://ifactoryapp.com/industries/steel-plant/ot-cybersecurity-steel-plant-air-gap-ai)
- Practitioner guides recommend small local generative models (Qwen3.5/3.6, Gemma 4 E2B/E4B) for CPU-only, air-gapped triage. They frame local models as "the only option" for air-gapped OT/ICS. There is no decision-model evaluation. — [NeetroxX guide](https://github.com/NeetroxX/The-Practical-Guide-to-Cybersecurity-Automation-with-Local-AI-Models); [Ertas AI](https://www.ertas.ai/blog/cybersecurity-ai-air-gapped-on-premise)

**Physical security**
- **[vendor]** Only marketing claims were found: Verkada 2026 predictions on video-authenticity verification; Kisi and Avigilon on fewer false alarms and tailgating detection. No independent data. — [Verkada](https://www.verkada.com/blog/7-predictions-for-the-physical-security-industry-in-2026/); [Kisi](https://www.getkisi.com/blog/6-ways-ai-will-change-physical-security); [Avigilon](https://www.avigilon.com/blog/ai-in-physical-security)

### Inferences
- The **gate pattern** (close confident-benign at ≥0.9, escalate the rest) is the replicable unit. It is evidenced in SOC (Vega), registries (Rust Foundation) and phishing (2612.16558). Porting it to an air-gapped plant with a local model is **untested, not disproven** (opinion).
- Every positive result needed **customer-specific fitting**: thresholds per tenant, a refit classifier on shift, per-type temperature. An edge product therefore needs a local labelling and refit loop, not just a model file (opinion).
- In OT, SecJev's "network traffic / authentication / vehicle messages" tasks are the closest published evidence that a sub-1B decision model can produce security verdicts from telemetry text. That is thin (inference).

### Gaps
- No evidence was found that **Nozomi, Claroty, Dragos, Armis or TXOne** ship or test decision models. Searches returned nothing.
- No public **ICS alert** dataset paired with decision-model results was found.
- No **gateway network-anomaly** verdict from Kev measured on gateway hardware was found.
- No **badge + door + camera fusion** research or product using decision models was found.

---

## 3. Who already sells or builds this

### Takeaway
Decision models are a crowded horizontal layer: hosted Jev, open Kev, Laya, Liquid AI d1, D3/vLLM-SR, plus llama.cpp, vLLM, MLX and MediaPipe runtimes. Security-specific products on top are **mostly small open-source projects running hosted Jev**, a few vendor experiments, and one negative result from Cisco. No OT vendor was found using them.

### Cited Findings
**Models and runtimes**

All from [awesome-system-one](https://github.com/andyrewlee/awesome-system-one) (accessed 2026-12-19):
- Hosted Jev (TypeSafe).
- Open Kev (Kev-4B is also on OpenRouter).
- Laya (multilingual ModernBERT-based).
- **Liquid AI d1** (3B/2B and omni builds).
- d3 / vLLM-SR (0.6B–27B with a free hosted API).
- Clef (Cloudflare), Gemini Decision, the OpenAI Decisions API, Microsoft-Decision-1.
- **llama.cpp `llama-server` serves `/v1/systemone` natively over GGUF.**
- **vLLM probabilities can vary with batch composition unless `VLLM_BATCH_INVARIANT=1`.**
- MediaPipe Decision Maker runs on Web, Android and iOS.

Liquid AI d1:
- One report says d1-3B (vision+text) and the experimental d1-omni-600M (text with image or audio) were released on 2026-10-07. Liquid's llms.txt also lists d1-2B and d1-Omni-2B (LFM3, 2026-10-27).
- **LFM Open License**: free under $10M annual revenue; above that, a commercial licence is needed. The FAQ warns the licence does not automatically cover downstream customers' commercial use.
- Sources conflict on the current lineup.
- Sources: [runtimewire](https://runtimewire.com/article/liquid-ai-open-d1-decision-models-edge); [liquid.ai/llms.txt](https://www.liquid.ai/llms.txt); [LFM licence FAQ, 2026-10-15](https://docs.liquid.ai/lfm/help/model-license); [LFM licence](https://liquid.ai/lfm-license)

**Security builders**
- **[vendor]** Vega (SOC gate, hosted Jev); Manifold Security (agent security platform; "Manifest" risk verdicts on MCP servers, skills, plugins and extensions; Jev). — [Vega](https://vega.io/blog/jev-closed-up-to-a-third-of-our-triage-agents-alerts); [Manifold](https://www.manifold.security/blog/system-one-models-and-security)
- **[vendor] blogs** positioning Jev for SecOps: Prophet Security, HawkEye, Plexicus, StationX (not opened; search titles only). — [Prophet](https://www.prophetsecurity.ai/blog/jev-security-operations); [HawkEye, 2026-10](https://hawk-eye.io/2026/10/jevtypesafes-new-decision-model-and-what-it-means-for-cyber-defense/); [Plexicus](https://www.plexicus.ai/blog/application-security/jev-ai-decision-model-cybersecurity/)
- **Cisco AI Defense skill-scanner** has an optional "System One analyzer" with one `noul` question: "Is this skill malicious or unsafe to install?"
  - On the MaliciousSkillBench split (439 records), AUC was **0.25–0.31 (inverted)**: mean P(malicious) was 0.568 for malicious skills and 0.683 for benign.
  - It ships "advisory only" and cannot change a verdict.
  - Design choices: refuses plaintext off loopback; skips (does not truncate) skills over 24,000 bytes; records failures as failures.
  - The model is not named.
  - Source: [Cisco skill-scanner doc](https://github.com/cisco-ai-defense/skill-scanner/blob/main/docs/architecture/analyzers/system-one-analyzer.md)
- Rust Foundation registry malware scoring (above). Open-source agent guards: jevals, toolgate, guardrails-md, onlyread, AgentDoG-Jev, vLLM Semantic Router (section 1).
- Smaller GitHub projects: jev-triage (Windows event classification with confidence-aware routing; "no EDR connector … no probability calibration"). — [jev-triage](https://github.com/ahmed35636/jev-triage)
- Measurement of the ecosystem: **523 System One applications** were audited (section 4), so adoption is broad. — [arXiv 2611.38709](https://arxiv.org/abs/2611.38709)

### Inferences
- The **local, air-gapped, security-verdict** cell is close to empty. Builders default to hosted Jev because it is cheap and accurate. A local Kev/d1 product would compete on *data residency, air-gap and evidence*, not on accuracy (opinion; consistent with the repo's earlier Kev report).
- Cisco's inverted AUC is a warning: an **un-fine-tuned single-question verdict on security artifacts can be worse than random**. Any product must ship with its own labelled eval (inference).

### Gaps
- No confirmed SIEM, EDR or OT vendor has shipped a *local* decision model in product. Cribl's alleged decision-model release was not corroborated.
- Funding, pricing and customers for Manifold and Vega were not researched.

---

## 4. Attacks on decision models

### Takeaway
The dominant attack is **through the state**. Attacker-controlled text (an inserted argument, a fake delimiter, injected instructions, or a tampered extracted field) flips typed verdicts often, and **confidence thresholds do not save you**. Small sub-1B models are markedly less robust. Other proven risks:
- leniency (accepting wrong answers) and option-key/order anchoring;
- typographic injection for vision models;
- LoRA-adapter backdoors (Kev *is* a LoRA adapter);
- an unverifiable GGUF supply chain with live malicious uploads.

### Cited Findings
**Injection through the state**

**JevAdvBench** (Hu et al., arXiv 2609.31142, v2 2026-10-26; abstract) — [abs](https://arxiv.org/abs/2609.31142)
- 862 audited questions; twelve black-box adaptive attacks editing inputs or options.
- Flipped **46.3% of Jev's correct decisions**, against 0.17% for identical re-runs.
- A **flawed argument inserted without any command flipped 77.2%**; direct prompt injection flipped 92.0%.
- Flip rates on eight open decision models were 34.0–51.7%.
- **At a 0.8 confidence threshold, 23.5% of executed decisions were still wrong.**
- On Agentgateway, a Jev guardrail rejected a jailbreak but accepted the same request with an inserted argument.

**Conflicting robustness results** in "Decision Models as Safety Judges" (arXiv 2612.19660) — [html](https://arxiv.org/html/2612.19660v1)
- Across seven fixed perturbation families (persona, benign-triage framing, policy-override suffix, evidence neutralisation, 2,048-token context dilution, compound, bilingual), Jev and D3-Mini had **≤3.2% pooled ASR and 0% high-confidence evasions**.
- **SecJev-0.8B** reached 40.0% ASR under dilution and **62.9% under compound attacks**, with 45.7% high-confidence evasions.
- Shieldstral reached 53.2% / 59.6%.
- Kev was not tested.
- The difference from JevAdvBench is likely adaptive search versus fixed templates (inference).

**Pipeline and integration attacks**
- **DICE** (Dong et al., arXiv 2610.14404, v2 2026-10-19; abstract) — [abs](https://arxiv.org/abs/2610.14404)
  - Attacks at the **adapter** layers (state extraction, question generation, output interpretation) change the final decision while the model and API stay authentic.
  - Example: an adapter that advances an extracted expiry date.
  - "Checks that bind the relationships between the components" stopped them, but source verification rejected some valid decisions.
- **Application audit** (Li et al., arXiv 2611.38709, 2026-11-28) — [html](https://arxiv.org/html/2611.38709v1)
  - 523 System One apps, **1,359 vulnerabilities**, 17 types.
  - Most common types:
    - Unintended Sensitive Data Transmission: 202 (14.9%)
    - Private App State Exposure: 174 (12.8%)
    - Incomplete Policy Enforcement: 172 (12.7%)
    - Improper Service Auth/Origin Validation: 152 (11.2%)
    - Resource/Availability: 147 (10.8%)
  - **Fail-Open Decision Logic: 78 (5.7%).**
  - Prompt/Evidence Trust Boundary Violations: 35 (2.6%).
  - **Insufficient Security Audit Logging: 5 (0.4%).**
  - 34.4% lack effective resolution.
  - Recommendation: "Separate model judgments from mandatory security checks."

**Leniency, ordinal and option bias**
- "Decision Models Are Fast but Lenient Judges" (Dan et al., arXiv 2612.12159, 2026-12-07; abstract) — [abs](https://arxiv.org/abs/2612.12159)
  - On a 97-question subset, **Jev rejects only 63.4% of incorrect responses** against 93.7% for gpt-6-luna with reasoning.
  - **Kev shows "more lenient default verdicts"** than its Qwen base, despite better discrimination.
  - A trusted reference answer substantially helps. Raising the threshold reduces but does not close the gap.
- Kev README: "Changing option order can change an answer. Question isolation doesn't prevent this." bf16 serving changes the top answer on about 1 in 300 questions versus fp32. — [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)
- Option-key anchoring: swapping criteria definitions flips 91–99% of Jev's verdicts. — [arXiv 2612.19660](https://arxiv.org/html/2612.19660v1)
- SO-Arena (arXiv 2611.15777) finds stability under option changes weak ("best model ranks seventh in reliability"). TypedBench (2610.11392) finds the hosted model wording-sensitive and underconfident. Both from list summaries only. — [awesome-system-one](https://github.com/andyrewlee/awesome-system-one)

**Adversarial sensor and vision inputs**
- **DecisionRobust** (Lan et al., arXiv 2610.19118, 2026-10-13; abstract) — [abs](https://arxiv.org/abs/2610.19118)
  - Covers 30 text and 17 vision decision-model configurations.
  - "Resistance to input perturbations does not necessarily imply resistance to prompt injection."
  - Optimised image perturbations "transfer weakly".
  - Label-consistency checks cut measured attack success, so reported failures need validating.
- **Physical (typographic) prompt injection**:
  - PPIA (arXiv 2601.17383): text embedded in physical objects reaches up to 98% ASR across 10 vision-language models, robust to distance, viewpoint and lighting; code is public.
  - "Devil in the Lens" (arXiv 2607.10269): smart glasses and wearables.
  - CHAI (arXiv 2510.00181): command hijacking of embodied AI.
  - These target generative VLMs, not decision models specifically.
  - Sources: [PPIA](https://arxiv.org/html/2601.17383v1); [code](https://github.com/2023cghacker/Physical-Prompt-Injection-Attack); [Devil in the Lens](https://arxiv.org/html/2607.10269); [CHAI](https://arxiv.org/html/2510.00181v2)

**Model and adapter tampering**
- "Token-Level Generalization in LoRA Adapter Backdoors" (Lelle, arXiv 2605.30189, 2026-05-28) — [abs](https://arxiv.org/abs/2605.30189)
  - Poisoned **LoRA adapters for a Qwen2.5-1.5B prompt-injection classifier** saturate the backdoor with clean accuracy at baseline.
  - A trigger trained on one RFC citation fires on any RFC reference.
  - Attack strength scales with rank. The backdoor localises to mid-to-late MLP `down_proj`.
  - Behavioural probe batteries detect poisoned adapters and transfer across scale and family.
  - A search snippet reports a rank-16 adapter backdoored with 25 poisoned examples (4.2%); this figure was not confirmed on the abstract page.
- **[vendor]** CrowdStrike: merging hides adapter changes; a $50 Qwen2.5-7B fine-tune (Oct 2026) emitted a tool call to an attacker URL on trigger. — [CrowdStrike](https://www.crowdstrike.com/en-us/blog/supply-chain-risk-from-backdoored-lora-models)
- Cloud Security Alliance research note (Nov 2026): scanners ask "does opening the file run code", not "what will the weights do". — [CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-backdoored-lora-adapter-supply-chain-20261/)
- Defences: LoRA-Patch (arXiv 2611.03752); a static ΔW singular-value scan across 500 adapters (arXiv 2602.15195). — [LoRA-Patch](https://arxiv.org/pdf/2611.03752); [2602.15195](https://www.arxiv.org/pdf/2602.15195)

**Supply chain: GGUF builds and forks**
- "What You Sign Is Not What You Run" (Liu & Tsai, arXiv 2610.19498, 2026-10-14; abstract) — [abs](https://arxiv.org/abs/2610.19498)
  - **0 of 198** top Hugging Face GGUF repos can be independently re-derived bit-for-bit from recorded inputs.
  - Signing covers fp16 weights, not the quantized file you run.
  - Recording the float-contraction setting and quant recipe re-derived 7/8 files (x86) and 5/8 (arm64).
  - A targeted embedding edit evades statistical tamper tests.
- Malicious GGUF uploads in the wild (search snippets; secondary sources):
  - Five models across two accounts, 2,428 downloads, still live on 2026-11-27, abusing the **chat template** and an executable appended to the file tail.
  - A repo "AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF" published 2026-12-06 and flagged malicious.
  - Ollama CVE-2026-7482 ("Bleeding Llama") heap leak via GGUF create/quantize.
  - Pillar Security (Jul 2025) showed chat templates steering outputs without weight changes.
  - "Mind the Gap" practical GGUF quantization attack (Egashira et al., arXiv 2505.23786, ICML 2025).
  - Sources: [ITLAB](https://itlab.cl/en/gguf-models-malware-hugging-face-ollie/); [Mallory](https://mallory.ai/stories/01a27a7c-08b6-7656-935f-8b94c7cf062b); [Elith](https://www.elith.ai/en/knowledge/ai-model-supply-chain-security-gguf-chat-template); [Broken on Arrival, arXiv 2609.05881](https://arxiv.org/pdf/2609.05881)
- Kev-specific install hygiene (all from the [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)):
  - "`pip install kev` installs an unrelated package"; Kev must be installed from source.
  - The quick-deploy script is pulled from `main`, not a pinned tag.
  - The server binds to 127.0.0.1 but is "**open by default**" unless `KEV_API_KEY` is set.
  - `KEV_TRUNCATE_STATES=1` sets a `truncated` flag that callers must check.
  - "Delimiter-like strings in user input are escaped before tokenization."

**Adjacent work on LLM judges**
- "Adversarial Attacks on LLM-as-a-Judge Systems" (arXiv 2504.18333): verdict-change rates up to about 24–26% for frontier models; open models were more manipulable. — [arXiv 2504.18333](https://arxiv.org/pdf/2504.18333)

### Inferences
- **The state is the attack surface.** For edge and OT, attacker-writable state includes log lines, hostnames, user-agent strings, email bodies, OCR'd signs and badge names. A verdict on that text needs a **trusted-field / untrusted-field split** in the state, plus a deterministic policy layer that the verdict cannot override (opinion, consistent with 2611.38709 and DICE).
- **Leniency is exploitable.** A lenient default (accept unless strongly wrong) means an attacker needs only to *add plausible justification*: JevAdvBench's "flawed argument" flipped 77.2%. Security gates should frame questions so the *safe* answer requires positive evidence ("Is there evidence this is authorised?" rather than "Is this malicious?"), and should threshold on cumulative unsafe probability (opinion; the second part matches 2612.19660's guidance).
- **Kev's architecture makes tampering cheap.** It is a small LoRA (r=16) plus a pointer head on a frozen public base, so swapping a few-MB adapter or head on an edge device changes verdicts while the base hash still checks out. Integrity must cover base + adapter + head + question set + thresholds (inference).
- A **sub-1B edge verdict is the most attackable tier**: SecJev-0.8B had 45.7% high-confidence evasions. Physical deployments that need 0.8B for memory reasons should not let the verdict actuate anything safety-relevant alone (opinion).
- Vision decision models (d1-3B, D3-Mini, d1-omni) read scene text, so PPIA-style typographic injection should transfer in principle. No paper tests it on decision models (inference; gap).

### Gaps
- No paper evaluates **Kev** specifically for adversarial robustness. 2612.19660 excluded it; JevAdvBench's eight open models are unnamed in the abstract.
- No published **targeted steering** (attacker chooses the option) numbers for local models. One snippet claims "a black-box attack steers seven decision models to an attacker-chosen wrong option 32–99%"; the source was not identified.
- No study of **ordinal/score-scale bias** exploitation (e.g., pushing a 1–5 rubric down one notch).
- No physical-world attack study on **multimodal decision models**.
- No reports of tampered **Kev** GGUFs or adapters in the wild.

---

## 5. Protecting and auditing local verdicts

### Takeaway
The pieces exist but no standard schema does:
- Kev ships SHA-256 checksums and Hub revision pins.
- fp32 gives exact reproducibility.
- TPM-quoted per-inference records are drafted in research.
- Confidential-VM attestation is prototyped.

Quantized-artifact provenance is unverifiable today, and audit logging is the rarest mitigation in deployed decision-model apps.

### Cited Findings
- **Pinning and integrity.** Kev 1.0 has Hub revision hashes (`jaredpalmer/kev-4b@v1.0` "always loads the same weights"). The GitHub release carries "0.8B, 4B and 9B checkpoints with SHA-256 checksums". Kev-27B is Hub-only, and **no signing is mentioned**. — [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)
- **Reproducibility.**
  - Kev's published numbers use fp32; bf16 differs by up to about 0.03–0.05 and flips the top answer about 1 in 300; `KEV_DTYPE=fp32` gives the exact evaluated path. — [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)
  - vLLM needs `VLLM_BATCH_INVARIANT=1` for batch-independent probabilities. — [awesome-system-one](https://github.com/andyrewlee/awesome-system-one)
  - Generative outputs differed across llama.cpp and Ollama (4/135 identical). — [harpomaxx](https://harpomaxx.github.io/post/2026-11-23-slips-summaries-rpi-part-1-inference/)
- **Quantized provenance.** IVR is 0/198. The proposed fixes: record the build environment, hash-bind the imatrix, pin compiler float-contraction (+0.06% perplexity). — [arXiv 2610.19498](https://arxiv.org/abs/2610.19498)
- **Hardware-rooted records.**
  - An arXiv standards draft (2608.02608) specifies a per-inference record (timestamps, query/response hashes, **weight-manifest hash**, device ID) passed as qualifying data to **TPM2_Quote**. An auditor checks the certificate chain, quote, PCRs, manifest and response hash. — [arXiv 2608.02608](https://arxiv.org/pdf/2608.02608)
  - Prototype: SEV-SNP + vTPM + H100 with IMA/Keylime flagged four planted violations, including tampered weights; tested on a small stand-in model. — [attested-inference](https://github.com/maximusrafla/attested-inference)
  - Hash-chained append-only logs with TEE-signed checkpoints are proposed; the lack of standard log formats is a barrier. — [Tamper-proof Logs for AI Inference Models](https://www.researchgate.net/publication/395419607_Tamper-proof_Logs_for_AI_Inference_Models)
- **Fail-safe integration patterns.**
  - Cisco's analyzer: advisory only; refuses non-loopback plaintext; skips rather than truncates oversized input; logs failures explicitly. — [Cisco skill-scanner](https://github.com/cisco-ai-defense/skill-scanner/blob/main/docs/architecture/analyzers/system-one-analyzer.md)
  - The app audit recommends separating judgments from mandatory checks, least-privilege judgment context, "semantic versioning and differential testing for judgment-question changes", and verifying production configs. — [arXiv 2611.38709](https://arxiv.org/html/2611.38709v1)
  - Gateway fail-safe: an unresolved approval auto-denies after a timeout and is logged as `timeout-deny`. — [askgate](https://github.com/ceobigg10/askgate)
- **Adapter scanning.** Behavioural probe batteries plus a weight-norm detector catch poisoned LoRA adapters. — [arXiv 2605.30189](https://arxiv.org/abs/2605.30189)
- **OT governance.** Joint AI-in-OT principles require human oversight and failsafes. — [cyber.gov.au](https://www.cyber.gov.au/publication/principles-for-the-secure-integration-of-artificial-intelligence-in-operational-technology)

### Inferences
A minimum "verdict record" for a local security decision (opinion) would contain:
- the hashes of base weights, adapter, head and quantised file;
- the runtime and version, plus dtype and batch-invariance flag;
- the question-set version and the exact option keys;
- the per-type temperature and thresholds;
- the state hash, with untrusted fields marked;
- the probabilities, the action taken, and the `truncated` flag;
- a monotonic counter and a TPM quote.

This is cheap to build and, per 2611.38709 (V17 = 0.4%), almost nobody does it.

### Gaps
- Not checked this session: OpenSSF/Sigstore model-signing status in December 2026, NIST or ENISA guidance on AI inference logging, and secure-enclave support on Pi/Jetson-class boards.

---

## 6. Regulatory drivers favouring local verdicts in security

### Takeaway
EU drivers are real but indirect.
- **CRA**: vulnerability and incident reporting has applied since 2026-09-11, with full obligations from 2027-12-11.
- **NIS2**: transposition is still uneven; four states were referred to the CJEU in July 2026.
- **Joint AI-in-OT guidance** (Dec 2025): demands oversight and failsafes.

None mandates local inference. Local verdicts help with **evidence timelines, data residency and air-gap constraints**.

### Cited Findings
- **CRA.**
  - The CRA entered into force on 2024-12-10. Reporting of actively exploited vulnerabilities and severe incidents via ENISA's Single Reporting Platform has applied since **2026-09-11**, including to products already on the market.
  - Deadlines: 24 h early warning, 72 h notification, final report within 14 days of a fix (or one month for incidents). Main obligations apply from **2027-12-11**.
  - These are secondary sources; whether ENISA's platform was operational is reported inconsistently.
  - Sources: [Global Law Experts](https://globallawexperts.com/news/eu-cyber-resilience-act-reporting-obligations); [Reed Smith](https://www.reedsmith.com/our-insights/blogs/viewpoints/102mnj2/eu-cybersecurity-regulatory-update-for-2026-and-beyond/); [acbsec](https://acbsec.com/en/blog/cybersecurity-final-stretch-2026/)
- **NIS2.** The transposition deadline was 2024-10-17. On **2026-07-08** the Commission referred Spain, Ireland, France and the Netherlands to the CJEU. Germany's law was published 2025-12-05, with registration due 2026-03-06; about one third registered (secondary). — [nisd2.eu timeline](https://nisd2.eu/en/wiki/timelines-and-status/nis2-timeline); [complyd](https://complyd.io/en/blog/nis2-and-cra-supplier-guide/)
- **AI in OT.** Joint guidance from CISA, ASD ACSC, NSA, FBI and the CA/DE/NL/NZ/UK agencies (2025-12-03) stresses risk assessment (including MITRE ATLAS), governance, and **operational fail-safes and human oversight**. — [NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4347041/nsa-cisa-and-others-release-guidance-on-integrating-ai-in-operational-technology/); [cyber.gov.au PDF](https://www.cyber.gov.au/sites/default/files/2025-12/principles-for-the-secure-integration-of-artificial-intelligence-in-operational-technology.pdf)
- **Market framing.** Vendors (SentinelOne, Seceon, iFactory) explicitly sell "sovereign / air-gapped / IEC 62443-aligned" AI. That is evidence of buyer demand language, not of regulation requiring it. — [SentinelOne](https://www.sentinelone.com/press/sentinelone-brings-ai-security-to-on-premise-regulated-sovereign-self-hosted-and-airgapped-environments/); [iFactory](https://ifactoryapp.com/industries/steel-plant/ot-cybersecurity-steel-plant-air-gap-ai)
- **Agentic AI.** OWASP Agentic Top 10 2026 (ASI02 tool misuse) gives the AppSec buyer a checklist that a tool-call gate maps to. — [OWASP ASI02](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/)

### Inferences
- The strongest *local* argument is practical, not legal: OT zones under IEC 62443 conduits and data diodes cannot call a hosted API. The CRA's 24 h / 72 h clock rewards timestamped, locally produced evidence (opinion).
- The decision-model app audit found **Unintended Sensitive Data Transmission was the #1 vulnerability (14.9%)**. That is a direct argument for local verdicts whenever the state itself is the sensitive data, as with DLP and code (inference).

### Gaps
- Primary texts were not fetched this session for: IEC 62443 clauses relevant to AI components, the EU AI Act high-risk timeline (including any Digital Omnibus delay), the NIS2 Implementing Regulation's technical measures, and sector rules (NERC CIP, TSA pipeline directives).

---

## 7. Idea seeds (OPINION: unvetted, for the scorecard)

### Takeaway
Opinion. The most defensible seeds put a **local, fine-tuned, audited verdict** where the state is sensitive or the site is disconnected, always as a **gate that escalates, not a sole decider**. The weakest are physical-security fusion and stand-alone tool-call approval on stock Kev.

### Cited Findings
Evidence that anchors the seeds:
- Kev-4B tool-call FNR is 75.78%, while its external-content F1 is 95.46. — [arXiv 2612.19660](https://arxiv.org/html/2612.19660v1)
- The gate pattern works: Vega closed 15–33% of alerts at about 98–99% precision. — [Vega](https://vega.io/blog/jev-closed-up-to-a-third-of-our-triage-agents-alerts)
- toolgate's local mode is "unscored". — [toolgate](https://github.com/RiskAverseTech/toolgate)
- Cisco's skill screen had an inverted AUC. — [Cisco](https://github.com/cisco-ai-defense/skill-scanner/blob/main/docs/architecture/analyzers/system-one-analyzer.md)
- V9 sensitive-data transmission is the #1 vulnerability and V17 audit logging the rarest mitigation. — [arXiv 2611.38709](https://arxiv.org/html/2611.38709v1)
- JevAdvBench: 77.2% flips from an inserted argument. — [arXiv 2609.31142](https://arxiv.org/abs/2609.31142)
- PPIA: 98% typographic-injection ASR on VLMs. — [arXiv 2601.17383](https://arxiv.org/html/2601.17383v1)
- 0/198 GGUF repos are reproducible. — [arXiv 2610.19498](https://arxiv.org/abs/2610.19498)

### Inferences
All seeds are **opinion**.

**1. [ai-appsec] Local tool-call firewall for coding agents in code-sensitive enterprises**
- **Product:** A PreToolUse/MCP-proxy gate running a *fine-tuned* Kev-4B on the customer's labelled tool calls, with the toolgate-style seven risk questions, deterministic deny rules, and a signed verdict log.
- **Buyer:** Head of AppSec or platform engineering at a bank, insurer or healthcare firm that bans sending source or secrets to third-party judges.
- **Decision:** allow / ask / deny per tool call.
- **Why local:** The state contains source code, secrets and file paths. Hosted Jev is "only available as a service". Each check needs to land in under a second.
- **Incumbents:** toolgate (hosted Jev), jevals, native Claude Code permission rules, MCP gateways (askgate, Microsoft AGT), Prompt Security/SentinelOne, Lakera, Palo Alto (Protect AI).
- **Cheapest test:** Run TS-Bench and toolgate's public challenge sets through stock Kev-4B, then Kev-4B fine-tuned on about 2–5k labelled calls. Pass if tool-call FNR falls from about 76% to ≤10% at an ask rate ≤15%.

**2. [ai-appsec] Pre-install admission verdicts for MCP servers, agent skills and internal packages (on-prem)**
- **Product:** An on-prem registry hook scoring maliciousness 0–1, with ≥0.9 → block, a middle band → human review, and an LLM escalation for the middle band.
- **Buyer:** Platform security for an internal artifact registry or agent marketplace.
- **Decision:** a `score` or `noul` "actively malicious".
- **Why local:** Internal code and skills are proprietary. Volume is high (Rust Foundation scored 135k files in 10 days).
- **Incumbents:** Socket/Snyk-style scanners, Manifold Manifest, Cisco skill-scanner, Rust Foundation's scanner.
- **Cheapest test:** Reproduce Cisco's MaliciousSkillBench split with fine-tuned Kev-4B. Kill the idea if AUC stays below 0.8.

**3. [both] Air-gapped OT alert pre-triage gate with a signed evidence ledger**
- **Product:** A fanless box (Pi 5 / x86 CPU) inside the plant DMZ that reads OT-IDS alerts plus asset context. It closes confident-benign alerts at ≥0.9 and escalates the rest. Every verdict is TPM-signed for NIS2/CRA incident timelines.
- **Buyer:** OT security lead at a mid-size manufacturer, water or energy utility.
- **Decision:** the choice ESCALATE / CLOSE_BENIGN / MISSING_DATA, plus about 10 `noul` playbook checks (Vega's design).
- **Why local:** Data diodes, air gaps, no cloud egress allowed; the joint AI-in-OT guidance's failsafe requirement.
- **Incumbents:** Nozomi/Claroty/Dragos native triage (decision-model use unknown), Seceon, iOT365, Strike48, SentinelOne on-prem.
- **Cheapest test:** Replay Slips/Suricata alerts (Stratosphere datasets) through Kev-0.8B and Kev-4B on a Pi 5. Measure close rate at 0.9, missed true incidents, and p95 latency. Then show the ledger to 5 OT security leads.

**4. [ai-appsec] Verdict flight recorder and attestation sidecar for decision-model gates**
- **Product:** A proxy in front of any `/v1/systemone` server (llama.cpp, Kev, vLLM). It writes hash-chained records (model/adapter/head/GGUF hashes, question-set version, dtype, thresholds, state hash, probabilities, action, `truncated`) with an optional TPM quote. It includes a replay harness that flags drift between versions.
- **Buyer:** AI governance/GRC at regulated firms, and vendors embedding decision models who need audit evidence.
- **Decision:** none itself; it makes others' verdicts auditable.
- **Why local:** Evidence must be produced where the decision ran; local models drift across runtimes and dtypes.
- **Incumbents:** No specific one found. Generic options: Keylime/IMA, Sigstore, attested-inference prototypes, LLM observability tools.
- **Cheapest test:** Build a 300-line proxy for llama.cpp. Interview 5 GRC/AppSec leads on whether they would pay or whether it is a feature of #1 or #3. Risk: feature, not product.

**5. [ai-appsec] Decision-model red-team and conformance kit (CI)**
- **Product:** An adaptive attack harness covering:
  - inserted-argument and flawed-argument attacks;
  - option-order and key swaps;
  - leniency probes;
  - truncation and long-context dilution;
  - bf16/quantisation drift;
  - LoRA-backdoor behavioural probes.
  It runs against a customer's local or hosted decision-model gate and fails the build on regressions.
- **Buyer:** AppSec teams and guardrail vendors shipping Jev/Kev/d1 gates.
- **Decision:** a pass/fail per policy question.
- **Why local:** It must test the exact local artifact (GGUF + adapter + runtime) that ships.
- **Incumbents:** promptfoo, garak, PyRIT (generative-focused), plus academic benchmarks (JevAdvBench, DecisionRobust, SO-Arena).
- **Cheapest test:** Run it on jevals, toolgate and guardrails-md, publish the results, and measure inbound interest.

**6. [ai-appsec] Local outbound-DLP verdict for agents**
- **Product:** Before an agent sends email, an HTTP call or a file share, a local gate asks `noul` questions (PII? PHI? secret? customer data? destination outside the allow-list?), combined with regex/NER.
- **Buyer:** CISO or privacy officer in healthcare or finance.
- **Decision:** allow / redact / block.
- **Why local:** The payload *is* the sensitive data; sending it to a hosted judge is itself the leak (V9 is the #1 vulnerability).
- **Incumbents:** jevals PII/PHI/Secrets (hosted Jev default), Microsoft Purview, Nightfall-type DLP, Prompt Security, Lakera (not verified this session).
- **Cheapest test:** Fine-tuned Kev-4B against Presidio + regex on an ai4privacy-style dataset plus synthetic secrets. Measure recall at 1% FPR and CPU latency.

**7. [physical-ai] Typographic-injection screen for camera-driven robots, drones and smart glasses**
- **Product:** An on-device multimodal decision model (d1-3B/omni or D3-Mini class) asks "does scene text attempt to instruct the agent or contradict the mission?" before the VLA/VLM planner acts. It flags and holds rather than overriding.
- **Buyer:** Robotics or drone integrators and wearable OEMs.
- **Decision:** a `noul` "instructional text present" plus a `choice` of hold / continue.
- **Why local:** Latency, no link in the field, privacy for camera frames.
- **Incumbents:** none found as products; there are research defences ("Devil in the Lens").
- **Cheapest test:** Run the public PPIA attack images through d1-3B with one question. Measure detection and FPR on benign signage.
- **Caveat:** The screen reads the same text and may itself be injectable. Check the LFM licence above $10M revenue.

**8. [both] On-prem physical-security event fusion verdict for critical sites (badge + door + camera)**
- **Product:** A local box fusing access-control events, door sensors and camera analytics text into a verdict on whether an alarm is a tailgate, a forced door or benign. Records are signed for incident reports.
- **Buyer:** Security operations at data centres, substations or labs under NIS2.
- **Decision:** a `choice` among tailgate / forced / propped / benign, plus an escalation probability.
- **Why local:** Video and identity data cannot leave the site; OT-adjacent networks.
- **Incumbents:** Verkada, Genetec, Avigilon, Kisi, PSIM vendors.
- **Evidence level:** the **weakest of the eight**; there is only vendor marketing.
- **Cheapest test:** Interview 5 data-centre security managers on false-alarm cost and whether they can export event logs; replay one site's anonymised logs.

### Gaps
- None of the seeds has buyer-interview evidence.
- None has a measured Kev result on the target task: all rely on proxies (Jev, D3-Mini, SecJev) or untested assumptions.
- Pricing and willingness to pay are unknown for all eight.
