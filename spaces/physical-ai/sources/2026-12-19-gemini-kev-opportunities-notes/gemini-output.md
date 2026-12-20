# Gemini Deep Research output: Kev startup opportunities (raw, unverified)

Captured 2026-12-19 from a Gemini Deep Research run in Chrome. Imported as-is for reference; not vetted. Figures and links are Gemini's and need checking before any report cites them.

---

Startup Opportunities for Kev Decision Models as of December 2026

As of December 2026, Jared Palmer’s open-source Kev family (github.com/jaredpalmer/kev, Apache-2.0) creates real startup opportunities primarily where data sovereignty, offline or on-device execution, regulatory auditability, or proprietary in-distribution fine-tuning matter more than raw API unit cost
. Founders hoping to build a venture merely by undercutting hosted System One APIs face steep price compression: TypeSafe AI’s Jev 1.16 (jev-1.16.0, released December 16, 2026) already bills $0.042 per million input tokens ($0.021 promotional through December 31, 2026) with free output tokens and a 24-month LTSafe lifecycle
. Processing one million 400-token tickets on Jev costs roughly $16.80 at standard rates
. By contrast, Jared Palmer’s launch post puts self-hosted GPU serving for Kev-0.8B at $3.54 per million requests on an L4 (63 req/s), with higher-tier GPU serving in the Kev table listed at $10.54–$13.80 per million requests (42 ms model time on the $10.54 tier)
, while OpenRouter lists kev-4b at $0.042/M input tokens
. Kev-0.8B also runs locally on CPU or Apple Silicon
.

Consequently, the strongest startup wedge is vertical workflow software built on Kev’s three structural advantages: zero data egress for regulated records (HIPAA, ITAR/CUI, GDPR, attorney-client privilege, trade secrets), ~$1 domain fine-tuning on 1,000–5,000 proprietary labels to adapt the model in-distribution, and pinned, inspectable Apache-2.0 weights suitable for audit trails
. Every opportunity ranked below excludes the vetted rejections (pipeline control-room alarms, STR smoking/party verdicts, robot ask-for-help triggers, remote solar/water dispatch, memory-care elopement, air-gapped OT security alerts, escape-of-water insurance evidence, general decision-model APIs, weapons/smoke/CO/clinical alarms, sub-second control loops, emotion inference, and face-derived verdicts) and is graded on three tests: non-rule judgment with no dominant incumbent solver, third-party-accessible inputs, and an active payer losing money or failing audits today.

Kev 1.0 Reality Check and December 2026 Competitive Baseline

Verified Hub metadata places Kev 1.0’s core kev-4b checkpoint publication on September 24, 2026 (revision 139fdd94), with repository pushes continuing through October 27, 2026 (9,755 stars, 668 forks, and 58 open issues captured November 2, 2026)
. While the query refers to an October 2026 release, the frozen Kev 1.0 checkpoints descend from those late-September 2026 releases
. The family comprises LoRA adapters plus a pointer head on Qwen3.5 (0.8B, 4B, 9B) and a full fine-tune on Qwen3.8 (27B), exposing TypeSafe’s POST /v1/systemone contract for noul (yes/no), choice (multiple choice), and score (ordinal rubric) outputs in one forward pass with no text generation
.

Model / Provider License / Hosting Size / Backbone Reported Latency Input Price (per 1M) Key Differentiation & Caveats

Kev-0.8B / 4B / 9B / 27B

Apache-2.0 / Self-hosted or Modal

0.8B–9B Qwen3.5 LoRA; 27B Qwen3.8 full

42 ms model time (mid-tier GPU); 0.8B practical on CPU

Self-host: $3.54/M (0.8B L4) to $10.54–$13.80/M req; $0.042/M on OpenRouter (4B)

Open weights, ~$1 H100 fine-tune, single-request default server
.

TypeSafe Jev 1.16

Proprietary Managed API

Closed non-autoregressive

70–500 ms (260–330 ms p50)

$0.042 ($0.021 promo to Dec 31); 1.1× US-only

LTSafe 24-mo support; adds ~257 fixed tokens/req (Opper test)
.

Cloudflare Clef-2 / Clef-flash

Apache-2.0 / Workers AI

27B / 9B multimodal (Qwen)

~200 ms (27B); <40 ms edge (9B)

Workers AI / self-host

Jev-API compatible, handles text/JSON/image/video
.

Perplexity pplx-decider-v1.3

Open Weights (HF / API)

27B multimodal (Qwen)

150–300 ms

~$0.02 hosted

Lower-cost hosted multimodal decider; native images up to 1.6 MP
.

OpenAI Decisions (gpt-6-luna)

Proprietary Managed API

gpt-6-luna

150–300 ms

$0.10 (output free)

Up to 200–400 questions/req; HIPAA and EU residency
.

Microsoft-Decision-1.1 / Gemini Decision 2

Proprietary Managed API

Closed

Not verified in sources

$0.042 (MS) / $0.10 (Google)

Direct enterprise cloud alternatives
.

Mica v0.1-4B / Laya 421M

Open Weights

4B / 421M compact

~50 ms on RTX 3090 (Mica)

Self-hosted

Community rivals reporting stronger out-of-box benchmarks
.

Four verified Kev technical limitations must shape every product architecture below. First, calibration does not automatically improve with fine-tuning: Kev fits a single scalar temperature in-distribution, which cannot reorder confidences
. Out-of-domain, Kev-4B trails Jev by 16 points on breadth-v1, with coverage at ≤5% error on development data of 0.620 vs. Jev’s 0.70
(and an earlier Kev-9B snapshot automated 0.45–0.57 of decisions at a 5% error budget vs. Jev’s 0.70
). In a December 2026 Reddit self-report (r/LLMDevs), a team fine-tuning Kev-4B on supplier matching beat Jev on first-choice accuracy (96% vs. 89%) yet reported that wrong accepts jumped 4× in production because errors shifted higher in the score range and the threshold was not re-tuned per checkpoint
. Second, date arithmetic is weak: Kev-4B scores 0.65 vs. Jev’s 0.95 on deadline-policy questions; the KEV_DATE_FACTS=1 preprocessor improved an earlier checkpoint (0.60 to 0.85) but was not re-measured on the final Kev 1.0 kev-4b weights
. Third, option order can flip answers, and question isolation does not prevent positional bias
. Fourth, long-context accuracy is unvalidated past 8,192 tokens on Kev-4B (the 16k bucket falls outside tolerance with a −3.4 pp lower bound) even though serving accepts up to 65,536 tokens, and base knowledge is capped (MMLU-Pro 0.565 vs. Jev’s 0.840)
. Founders should therefore compute dates and hard rules in deterministic code, pin and recalibrate thresholds per checkpoint, and chunk long documents under 8k tokens.

Who Is Already Building with Kev and Decision Models

Public builder activity as of December 2026 clusters heavily around developer tooling, agent routing, and browser automation—mostly using Jev for out-of-the-box generality while turning to Kev, Mica, and Laya for local or self-hosted prototyping
. Commercial and open-source integrations reported by TypeSafe ecosystem trackers include Stagehand (Browserbase) using Jev inside its Act, Extract, and Observe browser primitives, Box demoing Jev to triage incident reports (severity, folder, metadata), Dify exposing a Question Classifier node, LangChain (langchain-typesafe) evaluating Jev as an agent judge, and Vercel AI Gateway, where Vercel reported roughly 13% of paid teams tried Jev within 24 hours of launch
. On the infrastructure side, mode-io/vllm-jev has built native vLLM validation for merged Kev-4B and Kev-27B checkpoints, and Neywa-Labs/mlx-vlm has an open issue to add Kev-27B 8-bit Apple Silicon support
.

In community forums (GitHub, Reddit, Hacker News, X), active builder projects concentrate in four patterns. On GitHub (awesome-jev), developers build agent guardrails and routers such as jev-permission-gate (auto-approving Claude Code tool calls 2× faster than the built-in classifier), pi-heed (checking side-effecting tool calls before execution), agent-fastpath (MCP server for ship gates and risk checks), jev-router / typesafe-skill-router (routing prompts to the cheapest LLM or skill), and JevFlow (verifying phase completion)
. On r/LocalLLaMA, developers describe adding Kev-4B as a local prompt-injection detector over web-fetch tool results, while Opper published a side-by-side benchmark of Kev-4B against Jev 1.13 on 362 post-cutoff items
. On r/LLMDevs, production fine-tuning discussions highlight the wrong-accept calibration regression when replacing Jev with fine-tuned Kev-4B
. Alternate open stacks and experiments include arjun988/Kev (a separate model-agnostic Apache-2.0 decision layer targeting Ollama/vLLM, self-reporting 83% on Banking77 with a 9B model), Mica-v0.1-4B (outperforming Kev-4B in Tetris line-clearing tests), laya-browser-agent (local browser automation), and chess, Pac-Man, and trading-bot demos
. No Y Combinator company exclusively built on Kev was verified in the available December 2026 sources, and most public X threads (e.g., voice browser control, TikTok discovery) remain builder experiments rather than audited enterprise deployments
.

Ranked Startup Opportunities (18 Thesis-Driven Plays)

Opportunities are ranked from strongest to weakest startup fit based on: (1) severity of verified financial or audit pain, (2) strength of the Kev-specific moat over hosted Jev or OpenAI Decisions, (3) accessibility of third-party inputs, and (4) ease of acquiring 1,000–5,000 fine-tuning labels.

Rank Opportunity Sector Primary Kev Advantage Pain Severity (Verified) Overall Viability
1 PA Appeal-Worthiness & Medical-Necessity Gate Healthcare Admin Zero-egress PHI / VPC / fine-tuning

High ($43B–$48.4B/yr hospitals)

Very High
2 FSMA 204 KDE Extraction & COA Triage Food & Agriculture High-volume fine-tuning + supplier IP privacy

High ($10M avg recall est.; 24h rule)

Very High
3 Customs HTS & Pre-Entry Discrepancy Gate Logistics & Customs Pinned auditability + trade-secret privacy

High (0.5×–8× duty loss; holds)

Very High
4 FOIA / GDPR DSAR Exemption & Redaction Triage Gov / Legal Compliance Sovereignty / zero egress + batch cost

High (267k backlog; 53% late DSAR)

High
5 On-Device Prompt-Injection Tool Firewall DevTools / PC & Mobile Local CPU/0.8B offline, zero egress

High (emerging agentic vector)

High
6 SBOM + VEX Vulnerability Exploitability Triage DevTools / AppSec On-prem source/SBOM privacy + volume

High (324 KEVs YTD; $50K+/yr/eng est.)

High
7 FDA 483 / CAPA Adequacy & AI-Draft QA Mfg Quality (Pharma) Pinned Apache-2.0 validation / 21 CFR 211.22

High (+50% CDER letters; AI cites)

High
8 SNAP Payment Error Rate (PER) Pre-Award QA Public Sector State residency + no cloud PII egress

High (FY28 cost-share ≥13.34% PER)

High
9 Wholesale Chargeback & Return-Abuse Triage Retail Operations High-volume cost + margin protection

High (5%–7% supplier loss; $849.9B ret.)

Med-High
10 Friendly-Fraud Representment Evidence Gate Finance Back Office Fine-tuned issuer rules + PCI/PII privacy

High ($128/dispute; 1.5% VAMP)

Med-High
11 FCC RMD / KYC / KYUP Carrier Vetting Gate Telecom Auditability + high-volume call-path logs

High ($1,000–$10k fines; 1,200 removed)

Med-High
12 Construction RFI / Change-Order Exposure Check Construction High-volume docs + offline jobsite/VPC

Med-High (22% unanswered RFIs)

Med-High
13 KYC / Adverse-Media False-Positive Triage Finance (Banking) Data residency + pinned model governance

High (analyst overhead; compliance)

Medium
14 Special Ed IEP / 504 IDEA Pre-Audit Checker Education Student FERPA privacy / local district VPC

Medium (burnout + litigation risk)

Medium
15 Aviation MEL Deferred-Defect Logbook Triage Aviation Ground Ops Offline hangar/line-mx + audit trail

High ($1.2M/yr per 40-aircraft est.)

Medium
16 Maritime PSC Pre-Inspection Readiness Triage Maritime Offline at sea (CPU 0.8B) + record proof

High ($80K–$1M+ per detention est.)

Medium
17 Defense CUI / ITAR Technical-Data Triage Defense / GovCon Air-gap / strict non-egress sovereignty

High (CMMC 2.0 / ITAR liability)

Medium
18 Local On-Device Email Triage for Regulated Pros On-Device PC/Mobile 0.8B/4B local Apple Silicon/CPU privacy

Medium (low SaaS willingness to pay)

Low-Med

1. Prior Authorization Appeal-Worthiness and Medical-Necessity Packet Triage

Buyer: Hospital revenue-cycle VPs, multi-specialty group practices, and outsourced RCM billing firms. Exact decision: Given a clinical note extract, payer coverage checklist, and denial letter, answer typed noul/choice/score checks: Is step-therapy failure explicitly documented?, Does the denial match a recoverable documentation gap vs. non-covered benefit?, and Appeal priority score (1–5). Inputs and owner: EHR clinical notes (PDF/HL7/FHIR), payer denial codes (835/277), and prior authorization packets owned by the provider.

Current tool and why it fails: Manual RN/coder review and static EDI scrubbers. Rules check missing auth numbers (CO-15/CO-197) but cannot judge whether six months of office notes satisfy payer medical-necessity prose
. Verified facts: hospitals spent $43B chasing payments in 2025 (AHA 2026 report) and lost $48.4B to denials and uncollected bills (Kodiak Solutions 2025 benchmark)
. Medicare Advantage plans denied 7.7% of 52.8M PA requests in 2024; only 11.5% were appealed, yet 80.7% of appeals were partially or fully overturned (KFF)
. Premier puts average appeal handling cost at $57.23 per claim on 2023 hospital claims
. Local or cost reason: Healthcare providers frequently resist sending raw PHI to startups relying on external LLM APIs; VPC-hosted or on-prem Kev-4B/9B eliminates third-party inference egress and enables ~$1 task-specific fine-tuning on payer-specific denial patterns
. Seconds of latency are acceptable for batch appeal queues.

Label source: Historical appealed PA packets paired with final payer determinations (overturned vs. upheld) stored in the hospital’s RCM/EHR database. Incumbent check: Epic, Optum, and Waystar focus on front-end eligibility and EDI edits; Experian Health’s 2025 survey notes ~90% of providers still give denials human review before resubmission
. Evidence (Verified vs. Estimate): KFF 2024/2025 PA stats, CMS March 31, 2026 insurer disclosures (12% MA, 14% Medicaid, 18% Marketplace denial rates), AHA 2026 report, and Premier 2025 survey
. Secondary blog extrapolations of “~71 winnable denials per 100” are estimates assuming unappealed denials resemble appealed ones
. Links: https://www.docsumo.com/blog/medical-billing-statistics (2026), https://bilnow.com/medical-billing-statistics/ (2026), https://oig.hhs.gov/reports/all/2026/ (2026)
. Fastest kill test: Take 1,000 closed denials from one orthopedic or imaging clinic; if fine-tuned Kev-4B cannot beat a deterministic payer-code rule baseline at separating overturned vs. upheld denials after re-tuning its acceptance threshold, kill it.

2. FSMA 204 KDE Extraction and Supplier Certificate of Analysis Verification Triage

Buyer: QA/Food Safety Directors at mid-market food manufacturers, co-packers, importers, and distributors ($50M–$500M revenue)
. Exact decision: Given emailed PDFs (COAs, BOLs, POs, spec sheets), decide: Does this COA contain a missing/expired allergen, pathogen, or parameter flag against the SKU spec?, Which Critical Tracking Event (CTE) does this document represent?, and Is a lot-code or quantity mismatch likely? Inputs and owner: Supplier emails, COA PDFs, receiving logs, and SKU allergen specs owned by the food processor (not locked in an ERP).

Current tool and why it fails: QA managers manually inspect folders, chase emails, and track COAs in spreadsheets
; regex/OCR templates break across inconsistent supplier layouts. A vendor summary citing GMA/FMI puts average direct recall cost at $10M, and reports 422 FDA food recall events in 2024 with 45.5% tied to undeclared allergens and labeling errors
. FSMA 204 requires producing an electronic, sortable chain-of-custody spreadsheet within 24 hours of an FDA request; the FDA extended compliance from January 20, 2026 to July 20, 2028, but implementation typically takes 6–14 months
. An October 28, 2026 FDA Warning Letter specifically highlighted relying on unverified supplier COAs
. Local or cost reason: High email/PDF volume across 80+ suppliers and 300+ ingredients makes fine-tuned Kev-4B inexpensive inside a single-tenant VPC without exposing proprietary formulations or supplier pricing
.

Label source: Historical QA acceptance/rejection emails and past mock-recall spreadsheets already maintained by plant QA staff. Incumbent check: TraceGains, SafetyChain, OpsSmart, FoodReady AI, and Waystation exist
, though supplier portals face adoption friction among smaller growers/vendors; an inbox-first, Kev-calibrated triage layer addresses unstructured email attachments. Evidence (Verified vs. Estimate): FSMA 204 July 20, 2028 extension, 24-hour rule, and Oct 28, 2026 GMP News Warning Letter summary are verified
; IONI’s “70% readiness gap” is explicitly flagged as a vendor synthesis rather than a survey statistic
, and Oxmaint’s $10M figure is vendor-cited
. Links: https://www.waystationai.com/blog/fsma-204-24-hour-test-supplier-data-inbox/ (2026), https://ioni.ai/post/food-safety-compliance-readiness-report (2026), https://www.gmp-compliance.org/gmp-news/latest-gmp-news (2026-10-28)
. Fastest kill test: Run Kev-4B (zero-shot vs. 1,000-label fine-tune) on 300 real supplier COAs from one mid-market processor; if false-negative allergen misses exceed 1%, drop any auto-pass tier (restrict to human-in-the-loop flagging) or pivot.

3. Customs HTS Classification and Pre-Entry Document Discrepancy Gate

Buyer: Licensed customs brokers, freight forwarders, and mid-to-large U.S./EU importers. Exact decision: Given commercial invoice, packing list, bill of lading, and product description, answer: Is the product description too vague for CBP entry (e.g., “gift set”)?, Do declared invoice/packing list/BOL items materially disagree?, Does the SKU flag UFLPA forced-labor or IMDG 42-24 sodium-ion DG risk?, and Does this line need HTS review? Inputs and owner: Commercial invoices, packing lists, supplier spec sheets, and historical entry summaries (CBP Form 7501) owned by the importer/broker.

Current tool and why it fails: Manual broker line-item checks and keyword rules. Under 19 U.S.C. § 1592 and 19 CFR Part 171 Appendix B, CBP mitigates negligence at 0.5×–2× duty loss, gross negligence at 2.5×–4×, and fraud at 5×–8×, while brokers face § 1641 liability (e.g., $75,000 upheld in U.S. v. UPS Customhouse Brokerage)
. Recordkeeping failures carry up to $10,000 or 40% dutiable value (negligent) and $100,000 or 75% (willful)
. In FY2026 Q1–Q3, CBP stopped 3,138 shipments, and the UFLPA Entity List grew by 43 to 187 in September 2026
. EU ENS late-filing penalties rose to EUR 2,500 in 2026
. Local or cost reason: Importers treat supplier lists, unit costs, and BOMs as trade secrets; pinned Apache-2.0 weights also give brokers reproducible “reasonable care” documentation under 19 U.S.C. § 1484
.

Label source: Historical CF-28 (Request for Information), CF-29 (Notice of Action), CBP CROSS binding rulings, and corrected entry summaries
. Incumbent check: Gaia Dynamics, FreightAmigo, and legacy broker TMS tools offer calculators and AI-assisted lookup
, while cross-document discrepancy judgment across inconsistent supplier PDFs remains largely manual. Evidence (Verified vs. Estimate): Statutory penalty bands and FY2026 Q1–Q3 stop counts are verified; vendor-cited breakdown of exam triggers (27% weight mismatch, 22% FDA Prior Notice, 18% vague description, 15% HS code) traces to a logistics blog attributing CBP’s 2025 report—treat exact shares as unverified secondary
. Links: https://www.gaiadynamics.ai/blog/penalties-for-wrong-hts-codes-cbp-fines-audit-risk-and-how-to-fix-misclassification (2026), https://spinise.com/fr/tools/trade-risk (2026-10-20)
. Fastest kill test: Test Kev-4B against 500 historical entry packets containing 50 known CF-28/CF-29 flags; given Kev’s weak world knowledge, if fine-tuning fails to outperform string/weight-match scripts on vague descriptions and DG flags, kill it.

4. U.S. Federal FOIA and EU GDPR DSAR Exemption and Redaction Triage

Buyer: Government agency FOIA offices, state/municipal clerks, and enterprise EU DPO/privacy legal teams. Exact decision: Per document chunk (<8k tokens), classify: Contains PII/third-party personal data requiring redaction?, Likely FOIA exemption (b)(4) trade secret / (b)(5) deliberative / (b)(6) personal privacy?, and Responsive vs. non-responsive to request scope? Inputs and owner: Internal email archives, PDFs, memos, and request letters owned entirely by the agency or enterprise.

Current tool and why it fails: Manual attorney/paralegal review and keyword regexes that miss contextual exemptions and over-redact. Secondary reporting by Logikcull cites federal FOIA figures of 1.5M requests (+25% YoY), 267,056 backlogged requests at fiscal year-end, and $723.4M spent recovering only 0.34% in fees (noting the FY25 report was still pending spring 2026), plus a secondary claim that only 47% of European DSARs meet GDPR deadlines
. Local or cost reason: Strict data residency and sovereignty. Government records, pre-redacted PII, and privileged material generally cannot transit external commercial LLM APIs. Self-hosted Kev-4B/9B processes large page backlogs on agency-owned GPUs at predictable fixed cost.

Label source: Previously released vs. withheld/redacted FOIA/DSAR document sets logged by the same agency or legal team. Incumbent check: Logikcull and Motorola evidence redaction tools serve litigation and video
, yet manual backlogs persist under high per-GB/per-seat costs and cloud-egress barriers. Evidence (Verified vs. Estimate): Federal FOIA volume/cost/backlog figures and the 47% EU DSAR figure trace to Logikcull’s blog; verify primary DOJ FY25 FOIA and EU EDPB sources before fundraising
. Links: https://www.logikcull.com/blog/how-foia-teams-are-fighting-ai-with-ai (2025/2026)
. Fastest kill test: Take 2,000 publicly released FOIA pages (original vs. exemption-coded versions); if Kev-4B’s recall on exemption-triggering paragraphs falls below 95% at <50% false-positive rate (forcing excessive manual re-review), attorneys will not adopt it.

5. On-Device Prompt-Injection Firewall for Agentic Tool Outputs

Buyer: Enterprise IT/security teams deploying coding agents or desktop AI assistants, plus developer-tool vendors embedding browser/MCP/fetch tools. Exact decision: Before feeding an untrusted web fetch, email body, PDF, or GitHub issue into a reasoning LLM, score noul: Does this content contain instructions attempting to override agent goals, exfiltrate data, or trigger unauthorized tool calls? Inputs and owner: Raw tool outputs (HTML, Markdown, email text) already resident in the client/agent runtime—owned by the user or enterprise.

Current tool and why it fails: Regex/blocklist filters miss paraphrased prompt injections, while calling a frontier LLM on every web fetch multiplies latency and token cost. Community builders on r/LocalLLaMA already identify fast local classifiers as a missing layer for pre-checking web fetches
. Local or cost reason: On-device CPU/Apple Silicon execution (Kev-0.8B at Q8, ~800 MB RAM) and zero per-call cloud cost at high volume. Sending every internal Slack message, email, and fetched page to a cloud safety API defeats privacy and adds network round trips.

Label source: Public prompt-injection benchmarks blended with synthetic adversarial payloads generated by an LLM plus user override feedback logs. Incumbent check: Prompt-guard models and Jev wrappers (pi-heed, jev-permission-gate) focus largely on outgoing tool calls
, leaving room for an Apache-2.0 inbound untrusted-content firewall embedded locally in IDEs and browsers. Evidence (Verified vs. Estimate): Kev-0.8B CPU viability verified on M1 Linux Docker
; prompt-injection builder interest verified qualitatively on Reddit/GitHub (awesome-jev)
. Unverified: Direct dollar losses from agent prompt-injection incidents are not quantified in retrieved December 2026 records. Links: https://www.reddit.com/r/LocalLLaMA/comments/1wq2hfc/jev_vs_kev_opensource_jev_alternative_tested_side/ (2026), https://github.com/daftai2026/awesome-jev (2026)
. Fastest kill test: Benchmark fine-tuned Kev-0.8B CPU latency (<500 ms on 1k tokens) and adversarial recall against indirect prompt-injection corpora; if a compact BERT/DeBERTa encoder matches accuracy at 10× lower RAM and latency, use an encoder instead.

6. SBOM and VEX Vulnerability Exploitability and Reachability Triage

Buyer: AppSec/Product Security leads at regulated software, IoT, and EU CRA/DORA-covered financial firms. Exact decision: Given a CVE advisory, SBOM component entry, build-config snippet, and vendor VEX claim, decide: Is this component affected, not affected (unreachable/patched), or needing escalation?, plus Confidence-gated suppression. Inputs and owner: SBOMs (CycloneDX/SPDX), build configs, scanner outputs (Trivy/Syft), and internal patch logs owned by the software producer.

Current tool and why it fails: Scanners flood engineers with unreachable CVEs, and CVSS scores ignore build flags and backported patches
. CISA’s KEV catalog added 324 exploited vulnerabilities between January 1 and November 27, 2026 (up 32% from 245 in all of 2025)
. In Vicarius’s July 2026 survey (n=300 US/UK leaders), 79% had an incident involving a vulnerability already in their inventory, yet only 7% run fully automated remediation
. Under EU DORA, financial entities face 4-hour/72-hour incident notification windows
. Local or cost reason: Proprietary source/SBOM confidentiality plus high alert volume (vendor blogs warn AI-discovered CVEs could jump from ~30k/yr baseline
). Self-hosted Kev-4B runs inside CI/CD or air-gapped build servers without uploading internal build topologies.

Label source: Historical VEX suppressions, Jira “won’t fix / not affected” resolutions, and security-team triage logs. Incumbent check: Endor Labs and Minimus focus on reachability or minimal base images
; resolving conflicting prose between vendor VEX advisories, backport changelogs, and scanner alerts remains manual. Evidence (Verified vs. Estimate): CISA KEV count (324 vs. 245) and Vicarius 2026 survey (n=300) are verified
; “$50K+/yr per engineer” alert-fatigue cost and “300,000+ CVEs by 2028” are vendor/blog estimates
. Links: https://www.vicarius.io/articles/what-is-vulnerability-management (2026-12), https://www.minimus.io/post/vulnerability-management-engineering-teams-2026 (2026)
. Fastest kill test: Take 1,000 closed CVE tickets from one enterprise engineering org; if fine-tuned Kev-4B fails to suppress ≥40% of false positives with zero missed true-exploitable KEVs after threshold calibration, kill it.

7. FDA Form 483, CAPA, and NCR Quality-Record Adequacy and AI-Draft QA

Buyer: VP of Quality / Quality Unit heads at pharmaceutical, biotech, and medical-device (QMSR / ISO 13485) manufacturers. Exact decision: Given a draft CAPA investigation, NCR, or Form 483 response (<8k tokens), score: Is root cause supported by objective evidence vs. assumption?, Is a global scope assessment across other lots/sites present?, and Does an AI-assisted draft contain unverified boilerplate needing QA sign-off? Inputs and owner: QMS deviation records, lab investigation summaries, and CAPA drafts owned by the manufacturer.

Current tool and why it fails: Manual QA reviewer checklists; generic LLM writing copilots recently triggered citations. CDER warning letters rose 50% in FY2025 (with Reed Smith counting 327 warning letters between July 1 and December 3, 2025, +73% YoY, and Emergo by UL counting 54 CDRH device letters in 2025)
. In April 2026, FDA issued its first warning letter citing inappropriate AI use in pharma manufacturing documentation under 21 CFR 211.22(c), and May/July 2026 brought the first QMSR warning letters citing ISO 13485 clauses 7.1 and 7.3.9
. Local or cost reason: Validation, reproducibility, and zero egress. Pinned Apache-2.0 weights (Kev-4B/9B with SHA-256 checksums) that emit no generative prose are easier to qualify inside GxP/CGMP validation workflows than shifting hosted LLMs
.

Label source: Historical internal QA rejections, mock-audit findings, and public FDA Form 483/warning-letter observations mapped to deficiency categories. Incumbent check: Consulting-led AI tools like AskDona target warning-letter response assessment
; a lightweight, validated on-prem pre-submission gate remains underserved. Evidence (Verified vs. Estimate): FY2025–2026 FDA enforcement figures are verified via RAPS/Reed Smith/Emergo citations in secondary legal summaries
; remediation cost per 483 varies widely and is unquantified here. Links: https://askdona.com/en/content/learning/fda-warning-letter/ (2026), https://fdainspections.com/fda-pharmaceutical-cgmp-inspection-trends-2025-2026/ (2026-02-22)
. Fastest kill test: Test Kev-4B against 100 public FDA warning letters paired with compliant CAPA templates; if Quality Unit reviewers view the tool itself as an extra validation burden rather than a 483-risk reducer, kill it.

8. SNAP Payment Error Rate (PER) Pre-Award Case-File QA

Buyer: State Departments of Human Services (DHS) and county social-service IT directors. Exact decision: Before benefit issuance or recertification, inspect case-worker notes, income/shelter verification text, and household-composition changes to flag: Likely overpayment/underpayment error?, Missing corroborating documentation?, and Mandatory supervisor second-review? Inputs and owner: Case notes, applicant verification docs (OCR text), and eligibility interview summaries owned by the state/county agency.

Current tool and why it fails: Deterministic eligibility engines catch math mistakes once structured fields are typed in, but miss contradictions buried in free-text case notes or uploaded income letters. Federal FY2028 cost-sharing ties state fiscal liability to SNAP PER—states at 13.34% or above face the highest cost-sharing tier
. New Jersey cut its PER from 14.33% (FY24) to 6.86% (FY25)
; Maryland exceeded 10%
; D.C.’s PER hovered just under 20%
. North Carolina explicitly appropriated funds in 2026 to cut its SNAP PER
. Local or cost reason: Strict state/FedRAMP data residency. Low-income beneficiary PII/tax records cannot leave state-controlled environments for non-FedRAMP startup APIs.

Label source: Historical federal/state QC sample audits (cases verified as correct vs. overpaid/underpaid with specific error codes). Incumbent check: Legacy SI contractors maintain monolithic eligibility systems without fast, fine-tuned Apache-2.0 text-judgment gates at caseworker submission. Evidence (Verified vs. Estimate): State PER percentages and the FY2028 cost-share threshold are verified in legislative and comptroller PDFs
. Public-sector sales cycles are long (12–24 months estimate/opinion). Links: https://comptroller.nyc.gov/reports/annual-state-of-the-citys-economy-and-finances-2025/ (2025), https://dls.maryland.gov/pubs/prod/RecurRpt/Joint-Chairmens-Report_Vol-I_2026.pdf (2026)
. Fastest kill test: Obtain one county’s anonymized QC-audited case-note sample (500+ records), compute all dollar thresholds in deterministic code first
, and test whether Kev-4B flags ≥50% of known error cases in the top 15% risk bucket.

9. Retail Wholesale Vendor Chargeback Deduction Matching and Return-Abuse Triage

Buyer: Wholesale CPG/apparel CFOs and e-commerce VP of Operations / Loss Prevention ($20M–$500M GMV). Exact decision: (1) On wholesale short-pays: Is this retailer deduction valid, disputable on receiving/RA proof, or duplicate? (2) On DTC returns: Classify free-text return claim as ordinary fit/preference, policy abuse (bracketing/wardrobing), warranty defect, or likely fraud (empty-box/decoy). Inputs and owner: EDI 812/chargeback PDFs, RMA notes, customer support chats, and warehouse grading text owned by the brand/retailer.

Current tool and why it fails: Static rules block only repeat IDs or high dollar values, missing textual contradictions (inconsistent claim stories, reused wording across accounts)
. NRF/Happy Returns (Oct 2025 survey of 358 large merchants) projected U.S. retail returns at $849.9B in 2025 (15.8% of sales; 19.3% online; 9% fraudulent), though Appriss Retail puts 2025 U.S. returns at $706B
. Wholesale suppliers lose 5%–7% of revenue to retailer chargebacks on average
. Local or cost reason: Very high per-event volume at thin margins plus fine-tuning on brand-specific return policies, avoiding per-return vendor fees
.

Label source: Historical disputed vs. won vendor deductions and warehouse-inspected return outcomes (restocked vs. worn/empty/swapped). Incumbent check: Loop, Narvar, AfterShip, and Appriss dominate portals and analytics, Claimlane handles image/video warranty claims
, and 85% of retailers say they employ AI against return fraud
. Differentiation is strongest in wholesale deduction matching, where incumbent AI focus is thinner. Evidence (Verified vs. Estimate): NRF/Happy Returns 2025 data and Appriss discrepancy verified via secondary analysis; “$14B fraud vs. $86B abuse” split is a blog estimate
. Links: https://www.chargeflow.io/blog/refund-abuse (2026), https://sellarix.ai/de/resources/blog/returns-build-vs-buy (2026-07-22)
. Fastest kill test: Take 1,000 closed wholesale chargeback disputes from one apparel supplier; if Kev-4B cannot beat a simple threshold + EDI-code rule at identifying winnable deductions, kill it.

10. Chargeback Representment and Friendly-Fraud Evidence-Completeness Gate

Buyer: High-risk e-commerce merchants, PSPs/PayFacs, and chargeback-management platforms. Exact decision: Given dispute reason code, customer comms, shipping/delivery log text, and order notes, decide: Is this dispute economically winnable via representment?, Which evidence element is missing (delivery confirmation, usage log, refund policy acceptance)?, and Fight vs. accept? Inputs and owner: Order metadata, support emails, chat logs, and dispute narratives owned by the merchant/PSP.

Current tool and why it fails: Blanket “fight everything” or rigid dollar-threshold rules waste fees on unwinnable disputes while leaving winnable ones unchallenged. Merchant cost per chargeback averages $128 ($82 internal + $46 third-party fees, excluding goods/disputed amount; 2026 U.S. merchant/MRC data)
. Since April 1, 2026, Visa lowered its Excessive Merchant VAMP threshold to 1.5% (with ≥1,500 monthly fraud/dispute events), and Mastercard’s Global Merchant Audit Program replaces current monitoring on April 1, 2027
. LexisNexis puts 2026 fraud cost at $5.13 per $1 lost
. Local or cost reason: PCI/PII minimization plus fine-tuning on card-network reason-code win rates; running Kev-4B inside the PSP’s VPC avoids sending cardholder chats externally.

Label source: Historical won vs. lost chargeback representment outcomes by Visa/Mastercard reason code. Incumbent check: Chargeflow, Chargeblast, and Signifyd sell full representment automation
; a white-label, self-hosted Kev triage layer fits PSPs and enterprise billing teams building in-house rather than competing head-on for SMBs. Evidence (Verified vs. Estimate): Visa 1.5% VAMP rule (April 1, 2026) and MRC 2026 survey ($82/$128 cost) verified; global $36.9B 2026 chargeback forecast traces to Mastercard/Datos Insights
. Links: https://www.chargeblast.com/blog/chargeback-statistics-every-merchant-should-know (2026), https://www.signifyd.com/blog/chargeback-rate-calculation/ (2026)
. Fastest kill test: Backtest Kev-4B on 2,000 resolved disputes from one merchant/PSP; verify whether net recovery minus $46 representment fees improves over the current policy threshold.

11. FCC Robocall Mitigation Database, KYC, and KYUP Upstream-Carrier Vetting Gate

Buyer: VoIP carriers, intermediate/transit providers, CPaaS platforms, and MVNOs handling U.S. voice traffic. Exact decision: Given an upstream carrier’s FCC RMD filing, Robocall Mitigation Plan (RMP) PDF, corporate disclosures, and traceback response logs, decide: Is the RMP substantively complete or boilerplate/deficient?, and Does this customer/upstream exhibit red flags requiring KYUP escalation or STIR/SHAKEN attestation downgrade? Inputs and owner: Public FCC RMD filings, customer onboarding packets, and internal traceback tickets owned by the carrier.

Current tool and why it fails: Manual annual spreadsheet checks ahead of the March 1 recertification window. Effective February 5, 2026, the FCC raised base forfeitures to $10,000 per violation for false/inaccurate RMD filings and $1,000 for failing to update within 10 business days
. In August 2025, the FCC ordered 185 companies blocked and removed over 1,200 providers; in September 2025, it issued a 12-provider group order on missed 24-hour traceback commitments
. April–May 2026 KYC/KYUP FNPRMs propose $2,500 minimum per-call fines, and 49 state AGs backed pre-listing vetting in November 9, 2026 comments
. Local or cost reason: Auditability plus continuous high-volume onboarding screening without handing proprietary CDR/customer data to external SaaS vendors.

Label source: Public FCC Enforcement Bureau removal/block orders, Industry Traceback Group notices, and internal compliance-team onboarding rejections. Incumbent check: TelcoBridges and telecom law firms offer SBC blocking and manual legal review
, not automated semantic RMP/KYUP adequacy scoring. Evidence (Verified vs. Estimate): FCC rule dates, Feb 5, 2026 fines, April/May 2026 FNPRMs, and Nov 9, 2026 AG comments are verified
. Caveat: KYC/KYUP $2,500 minimum per-call fines are proposed rules, not yet final
. Links: https://www.mintz.com/insights-center/viewpoints/2776/2026-07-01-robocall-enforcement-continues-shift-upstream-fcc-pushes (2026-07-01), https://www.regulatoryoversight.com/2026/11/49-state-ags-tell-fcc-vet-every-robocall-mitigation-database-filing-before-a-provider-can-carry-calls/ (2026-11)
. Fastest kill test: Score 500 random live RMD filings (including removed/traceback-cited providers); if simple field-presence checks catch >90% of the same deficiencies Kev flags, kill it.

12. Construction RFI, Submittal, and Change-Order Exposure Check

Buyer: Mid-size general contractors ($50M–$500M annual volume) and large specialty subcontractors. Exact decision: On incoming RFIs, emails, and drawing-revision notices: Does this RFI imply unpriced scope creep / potential change-order exposure?, Does it reference a superseded spec/drawing revision?, and Which discipline owner must review before the contractual deadline? Inputs and owner: RFI text, addendum diffs, subcontract clauses, and email threads accessible via Procore/Autodesk Construction Cloud APIs or email export—owned by the GC/subcontractor.

Current tool and why it fails: Manual project-engineer reading and Procore AI add-on credits. Bluebeam cites Navigant data showing a median RFI response time of 9.7 days and ~22% of RFIs never receiving a response, while JLL calls 3%–6% annual construction cost growth the permanent new baseline in 2026
. Unresolved RFIs and unsigned change orders leave crews working at risk
. Local or cost reason: Moderate-to-high document volume across jobsites, contractual privacy (bid margins/subcontractor disputes), and predictable fixed cost vs. per-credit platform pricing
.

Label source: Historical project RFI logs linked to whether an RFI later spawned a change order (PCO/CO) or back-charge. Incumbent check: Procore and Autodesk Forma sell native AI features as add-on credits
, and startups (Segeta, Klutch AI, Ingenious.build) target GC workflows
. Differentiation requires fine-tuning on specialty-trade PCO outcomes. Evidence (Verified vs. Estimate): Navigant 9.7-day/22% figure and JLL 2026 index verified via secondary blog
; the “$612,000 CO-047” case on Segeta’s site is a vendor illustration, not an industry benchmark
. Links: https://blog.bluebeam.com/construction-and-the-economy/ (2026), https://www.ingenious.build/blog-case-studies (2026-12-13)
. Fastest kill test: Take 1,000 closed RFIs from one GC where ~10% converted to change orders; if Kev-4B cannot beat a keyword filter (“cost”, “additional”, “missing”, “conflict”) on recall/precision, kill it.

13. KYC and AML Adverse-Media and Sanctions False-Positive Triage

Buyer: Compliance operations heads at regional banks, payment processors, and cross-border fintechs. Exact decision: Given an alerted customer profile and a candidate adverse-media article or sanctions-list match text, judge: Same legal entity/person vs. name collision?, Material financial-crime nexus?, and Confidence-gated close as false positive vs. escalate to Level-2 analyst? Inputs and owner: Customer KYC profile, corporate-registry records, and news/sanctions hits owned by the bank.

Current tool and why it fails: Fuzzy-string/phonetic matching generates heavy false positives on common names and homonyms, draining analyst hours on no-action alerts
. Local or cost reason: Banking data residency, model-risk governance, and zero egress. Banks often prefer pinned, inspectable open weights running in-region over black-box APIs for regulator-audited alert suppression
.

Label source: Historical analyst-dispositioned alerts (“closed false positive” vs. “escalated / SAR filed”) stored inside case-management logs. Incumbent check: Crowded—Sigma360 and KYC2020 reflect widespread vendor marketing around “AI-powered decisioning” and false-positive reduction
. Viable primarily as a self-hosted, bank-owned Kev model drop-in for mid-tier or sovereign banks avoiding SaaS lock-in. Evidence (Verified vs. Estimate): Operational pain confirmed across compliance vendors
. Unverified: No independent 2026 industry-wide false-positive % or dollar cost was found in retrieved sources. Links: https://www.sigma360.com/cost-of-financial-crime-compliance/ (2026), https://www.kyc2020.com/blog/aml-vendor-pricing-comparison-2026/ (2026)
. Fastest kill test: Run Kev-4B on 5,000 historical bank alerts and measure false-negative rate at ≥99% recall on escalated cases—guarding against the wrong-accept trap noted on Reddit
.

14. Special Education IEP, 504, and Prior Written Notice IDEA Compliance Pre-Audit

Buyer: K–12 school district Special Education Directors and state education agencies. Exact decision: Before finalizing an IEP, 504 plan, or Prior Written Notice (PWN), check: Are measurable annual goals tied to baseline present-levels data?, Does the PWN document required IDEA evaluation rationale?, and Do service-minute commitments contradict accommodation notes? Inputs and owner: Draft IEP/504/PWN documents (text/PDF) owned by the school district.

Current tool and why it fails: Manual coordinator review before annual meetings; IEP, 504, and PWN paperwork is cited as the most-common teacher workload complaint in 2026 education analyses
, leaving districts exposed to IDEA due-process complaints and audits
. Local or cost reason: Student-privacy mandates plus constrained district budgets. Districts restrict sending identified minor disability records to commercial LLMs; self-hosted Kev-4B on one district/state GPU serves many schools privately.

Label source: State education-agency corrective-action findings and past district compliance checklists (pass/fail per IDEA element). Incumbent check: SIS/IEP platforms enforce mandatory form fields but rarely judge semantic alignment between baseline prose and goals. Evidence (Verified vs. Estimate): IDEA workload and litigation exposure confirmed
. Unverified: National dollar figure for IDEA due-process settlements or audit penalties was not found in retrieved records. Links: https://sharemylesson.com/system/files/document/2026-09/ai-in-education-year-ahead.pdf (2026-09)
. Fastest kill test: Have 3 special-ed coordinators grade 200 anonymized draft IEPs; if Kev-4B cannot reliably separate non-compliant goal/PWN prose from compliant drafts, kill it.

15. Aviation MEL Deferred-Defect Logbook Categorization and Expiry Routing

Buyer: Regional airlines, Part 135 charter operators, and business-aviation MROs (10–100 aircraft fleets). Exact decision: Given a pilot/mechanic defect write-up (free text) and the operator’s approved MEL excerpt (<8k tokens), decide: Does this defect match a valid MEL deferral item vs. requiring immediate grounding?, Which operating condition/placard applies (O/M procedure)?, and Does extension require Director of Maintenance vs. regulator sign-off? (Calendar/cycle countdown math stays in deterministic code.) Inputs and owner: Electronic technical logbooks (eTechLog), defect write-ups, and approved operator MEL documents owned by the airline/operator.

Current tool and why it fails: Manual planner/DOM review and calendar-only trackers. Secondary industry citing of IATA 2025 puts grounded narrowbody AOG cost at $10,000–$150,000/hour
; vendor Oxmaint estimates $1.2M/year in expired-MEL AOG losses across a 40-aircraft fleet and claims ~6 in 10 MEL groundings trace to administrative expiry/tracking gaps
. Local or cost reason: Offline hangar/outstation reliability plus certified audit trail. Pinned Apache-2.0 weights avoid silent model drift under FAA/EASA continuing-airworthiness audits.

Label source: Historical operator defect write-ups paired with approved MEL reference codes and DOM deferral approvals. Incumbent check: Aviation CMMS vendors like Oxmaint track timers once a human selects the MEL item
; the free-text snag-to-MEL judgment step remains manual, though liability barriers require humans as final approvers. Evidence (Verified vs. Estimate): IATA 2025 AOG hourly range verified via secondary citation
; Oxmaint’s $1.2M/40-aircraft figure and “6 in 10” share are vendor marketing claims requiring independent operator verification
. Links: https://oxmaint.com/industries/aviation-management/mel-deferred-defect-expiry-tracking-cmms-guide-2026 (2026-07-27), https://obc-one.com/industries/aog-aircraft-on-ground/ (2025/2026)
. Fastest kill test: Take 1,000 past logbook defects from one Part 135/regional carrier; if mechanics reject suggested MEL codes because top-1 accuracy after fine-tuning is under 90%, kill it.

16. Maritime Port State Control (PSC) Pre-Inspection Deficiency Readiness Triage

Buyer: Ship-management companies, fleet technical superintendents, and maritime compliance officers. Exact decision: Prior to port arrival (offline at sea), scan vessel logbooks, crew-inspection narratives, gangway/ballast/safety checklists, and prior Paris/Tokyo MoU findings to answer: Does any entry indicate a detainable deficiency?, Which IMO/PSC code category applies?, and Priority rectification before port call? Inputs and owner: Onboard PMS/safety log exports, defect notes, and crew reports owned by the shipowner/manager.

Current tool and why it fails: Static PDF checklists filled on board and emailed ashore. Vendor marineinspection.app reports a 70% rise in detentions over five years while inspections stayed flat, putting 1 in 7 merchant vessels at risk over 3 years, with typical 48–72 hour detentions costing $80K–$150K (rising to $250K–$1M+/day once charter hire, demurrage, and cargo claims compound) and 19 ships banned from Paris MoU in 2025
. A December 9, 2026 WMU/MACN study highlighted how inconsistent inspections also create costly dispute exposure ($6K–$24K per 6–24h delay illustration)
. Local or cost reason: Genuine offline execution at sea. Vessels rely on constrained satellite links; Kev-0.8B at Q8 (~800 MB RAM) runs on an existing shipboard PC with zero cloud round trips
.

Label source: Historical Paris/Tokyo MoU/USCG PSC inspection deficiency reports mapped to shipboard pre-arrival defect logs. Incumbent check: Fleet software (marineinspection.app) digitizes checklists
; none run an offline local decision model over free-text onboard logs. Note: Kev is text-only, so it cannot inspect physical damage photos. Evidence (Verified vs. Estimate): Dec 9, 2026 WMU/MACN study verified
; “+70% detention rise”, “$80K–$150K”, “$250K–$1M+/day”, and “19 ships banned in 2025” come from a vendor ROI blog—verify against Paris MoU official annual reports before investing
. Links: https://marineinspection.app/blog/cost-of-psc-detention-software-roi-justification (2026-08-11), https://www.shipuniverse.com/news/new-maritime-study-reveals-hidden-costs-and-corruption-risks-in-ship-inspections/ (2026-12-10)
. Fastest kill test: Test Kev-0.8B CPU inference on 500 historical ship defect logs from one fleet manager; if the vast majority of detentions stem from physical failures not recorded in text logs, kill it.

17. Defense Contractor CUI and ITAR USML Technical-Data Boundary Classification

Buyer: Facility Security Officers (FSOs), Export Compliance Managers, and ITAR/CMMC 2.0 leads at Tier-2/3 defense subcontractors. Exact decision: Before an engineer attaches a spec, email, or BOM to a vendor RFQ or shared drive, decide: Does this document contain Controlled Unclassified Information (CUI) or ITAR USML-controlled technical data (post-September 15, 2025 USML revisions) requiring restricted enclave handling? Inputs and owner: Internal engineering emails, CAD metadata/notes, RFQs, and work instructions owned by the defense contractor.

Current tool and why it fails: Keyword DLP rules trigger heavy false positives on defense jargon while missing paraphrased performance specs; CMMC 2.0, NIST 800-171 Rev 3, and GSA’s January 2026 CUI mandate raise audit cost and compliance exposure
. Local or cost reason: Strict air-gapped/on-prem non-egress. Suspect CUI/ITAR data cannot be sent to a commercial non-ITAR cloud LLM API; Kev-4B/9B runs inside the contractor’s CMMC-scoped enclave.

Label source: Historical export-control officer markings (ITAR/EAR/CUI vs. non-controlled commercial items). Incumbent check: Existing DLP and labeling tools rely heavily on regexes or manual user tagging; a fine-tuned, enclave-resident Kev classifier adds contextual judgment without leaving the boundary. Evidence (Verified vs. Estimate): Federal Register CMMC 2.0 rule and Sept 15, 2025 ITAR USML / Jan 2026 GSA CUI mandate references verified
. Unverified: Exact fine/remediation spend per mid-market subcontractor audit failure was not quantified in retrieved records. Links: https://govconfeed.com/credits (2026), https://www.federalregister.gov/documents/2024/10/15/2024-22905/cybersecurity-maturity-model-certification-cmmc-program (2024)
. Fastest kill test: Evaluate Kev-4B on 1,000 labeled engineering memos inside an enclave from one machine shop; if false negatives on true ITAR items exceed 1%–2% at usable precision, compliance officers will revert to manual review.

18. Local On-Device Email Triage and Shared-Inbox Routing for Regulated Professionals

Buyer: Independent law firms, tax/accounting practices, and privacy-sensitive SMB/prosumer macOS/Windows users. Exact decision: Locally categorize inbound emails and shared-inbox messages (urgent_deadline, client_privileged, invoice_pay, phishing_risk, newsletter) and route to folder or staff queue without uploading inbox contents to cloud AI. Inputs and owner: IMAP/Gmail/Outlook message bodies and headers stored locally on the user’s PC/Mac—owned by the user.

Current tool and why it fails: Static mail-client rules miss intent/urgency; cloud AI email wrappers require granting third-party OAuth and inference access to confidential client mail
. Local or cost reason: Zero cloud key / on-device execution (Kev-0.8B CPU or Kev-4B on 32GB Apple Silicon Macs
) removes recurring token bills and confidentiality objections.

Label source: User’s own historical folder moves, stars, flags, and archive actions (easily exceeds 1,000–5,000 labels per mailbox). Incumbent check: Ranked last because willingness to pay is lower and competition is fierce (paid tools starting around $49/mo plus open local email-triage agents like AMD Gaia)
. Evidence (Verified vs. Estimate): On-device SLM feasibility verified
. Unverified: Direct dollar loss from email mis-triage is diffuse rather than an acute audit fine. Links: https://dev.classmethod.jp/en/articles/kev-oss-jev-compatible-docker/ (2026), https://agnt.gg/articles/agents/best-local-ai-agents (2026)
. Fastest kill test: Run a paid pilot charging $29–$49/seat/month to boutique law/CPA firms emphasizing “zero cloud upload”; if <5% convert, kill it.

Evidence Gaps, Unverified Areas, and Methodological Caveats

Four requested sectors were excluded from the ranked list due to insufficient December 2026 primary evidence of audit/financial pain or Kev-specific differentiation: mining safety shift-handover narratives (only MSHA’s homepage was retrieved
), online game chat moderation under EU DSA/COPPA (general DSA enforcement confirmed, but no game-studio fine benchmarks or evidence that Kev-0.8B beats smaller existing classifiers
), contract redlining / eDiscovery privilege review (only an EDPS v. SRB pseudonymization ruling fragment was retrieved, insufficient to size redline error losses vs. incumbent legal-AI tools
), and embedded consumer devices (no verified consumer willingness-to-pay for 800 MB local text-only decision models).

Before committing engineering capital to any of the 18 plays above, apply three operational rules: (1) benchmark against stock Jev 1.16 ($0.042/M) and Cloudflare Clef-flash first—if cloud egress is legally allowed and hosted APIs match your fine-tuned Kev, avoid maintaining GPU infrastructure
; (2) re-tune confidence thresholds on an out-of-time live slice after every fine-tune to avoid the wrong-accept regression reported in production
; and (3) offload all dates, currency math, and regulatory thresholds to deterministic Python/SQL code, reserving Kev strictly for bounded semantic judgment
.

Sources used in the report
github.com
jaredpalmer/kev: Jev-like family of decision models built on ... - GitHub
Opens in a new window
jaredpalmer.com
Introducing Kev | Jared Palmer
Opens in a new window
pub.towardsai.net
Jev vs Kev: The Two Decision Models Changing How ... - Towards AI
Opens in a new window
docs.typesafe.ai
Models - TypeSafe docs
Opens in a new window
rezolve.ai
Jev Pricing: Jev 1.16 Rates and What Each Call Costs | Rezolve.ai
Opens in a new window
aiagentskit.com
TypeSafe AI Jev & System One Models List (2026 Guide)
Opens in a new window
openrouter.ai
Jared Palmer: Kev 4B - API Pricing & Providers - OpenRouter
Opens in a new window
dev.classmethod.jp
Tried running "Kev", an OSS implementation of a compatible API for
Opens in a new window
huggingface.co
jaredpalmer/kev-4b - Hugging Face
Opens in a new window
jevaihub.com
Kev: Jared Palmer profile | Jev AI Hub
Opens in a new window
github.com
Kev-27B decision model (jaredpalmer/kev-27b) on the shared
Opens in a new window
github.com
GitHub - musubi-labs/kev-snapshot-2026-09: tiny Jev-like family of
Opens in a new window
reddit.com
Jev vs. Kev: open-source Jev alternative tested side by side - Reddit
Opens in a new window
news.ycombinator.com
Has anyone actually seen better or the same results with Laya
Opens in a new window
reddit.com
We fine-tuned Kev-4B to beat Jev on accuracy (96% vs 89 ... - Reddit
Opens in a new window
github.com
GitHub - daftAI2026/awesome-jev: Curated TypeSafe Jev / System
Opens in a new window
apimodels.app
Jev Use Cases: 62 Real Examples of TypeSafe's Decision Model
Opens in a new window
github.com
kev-native-validation.md - mode-io/vllm-jev - GitHub
Opens in a new window
gitdiagram.com
how jaredpalmer/kev is structured - GitDiagram
Opens in a new window
reddit.com
Kev - an open-source System One decision engine that can ... - Reddit
Opens in a new window
reddit.com
Kev 4B topped out in every Tetris game I ran. Mica v0.1 4B cleared
Opens in a new window
reddit.com
jevman: AI decision models play Pac-Man : r/LocalLLaMA - Reddit
Opens in a new window
pooyagolchian.com
What Is Jev AI? TypeSafe's Decision Model vs LLMs in Outside Tests
Opens in a new window
producthunt.com
Jev Reviews (2026) | Product Hunt
Opens in a new window
bilnow.com
Medical Billing & Denial Statistics 2026: 70 Sourced Stats - BilNow
Opens in a new window
waystationai.com
FSMA 204 is a 24-hour test. Your email inbox is the exam room.
Opens in a new window
oxmaint.com
AI for Reducing Food Product Recalls - Oxmaint
Opens in a new window
gaiadynamics.ai
Penalties for Wrong HTS Codes and How to Fix Them
Opens in a new window
en.anl-cn.com
Do You Have a Self-checklist for U.S. Customs Clearance
Opens in a new window
logikcull.com
FOIA and AI: How Records Teams Are Fighting AI With AI Tools
Opens in a new window
checkthat.ai
Endor Labs AI Visibility Data | CheckThat.ai
Opens in a new window
vicarius.io
What Is Vulnerability Management? A Remediation-First Guide
Opens in a new window
askdona.com
FDA Warning Letters in 2026: Trends and Responses - AskDona
Opens in a new window
comptroller.nyc.gov
Annual State of the City's Economy and Finances 2025
Opens in a new window
chargeflow.io
Refund Abuse vs. Legitimate Returns: A Merchant Checklist
Opens in a new window
femfounded.org
Returns Management - Femfounded
Opens in a new window
[cut off here: this tool result is too long to check for sensitive data, so what follows is left out. Read a smaller part.]