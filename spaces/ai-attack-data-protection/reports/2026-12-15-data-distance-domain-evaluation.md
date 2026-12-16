# Keeping Data at a Distance from Apps and Agents: Domain Evaluation of Data-Layer Protection Against AI-Driven Attacks

- **Space:** ai-attack-data-protection
- **Date:** 2026-12-15
- **Type:** domain evaluation
- **Status:** draft

## Summary
- **Yes, but only in one form.** Keeping data at a distance does protect against AI-driven attacks when it means *brokered, identity-bound, volume-limited access enforced and monitored at a separate data layer, with tokens in place of raw values wherever the app does not need them*. It does not work as cryptographic magic: no form of distance stops an attacker who controls an app from reading, record by record, what that app is legitimately allowed to read. Distance limits blast radius. It does not prevent access.
- **The premise is half right.** AI has measurably sped up offense. Mandiant puts the mean time to exploit at an estimated −7 days for 2025. Anthropic documented an espionage campaign in which AI did 80–90% of the tactical work, and Anthropic's Mythos model surfaced more than 10,000 high- or critical-severity bugs in about a month. But the biggest data losses of 2024–2026 (Snowflake customers, Salesloft Drift→Salesforce, PowerSchool, Coinbase, Instructure Canvas) came from stolen credentials, OAuth tokens, support tools and insiders running *bulk reads through legitimate interfaces*. That pattern is exactly where data-layer distance helps most.
- **Agents fit the model naturally, and the plumbing is only half built.** The MCP authorization spec (2026-07-28) now requires audience-bound OAuth tokens and forbids token passthrough. But authorization is optional, per-task delegation (token exchange) sits outside the core spec, and nothing in the protocol caps how much data an agent can pull.\[1\] Prompt-injection exfiltration is documented in production (EchoLeak, CVE-2025-32711).\[2\]
- **The market is hot and consolidating fast.** Cyera reached a >$12B valuation in 2026, Proofpoint agreed to buy Varonis for ~$6.3B, and nearly every standalone AI-firewall startup was acquired in 2025–2026.\[3\] Pure tokenization vaults look stalled: Skyflow has disclosed no new funding since March 2024.\[4\] The opening is not "another DSPM". It is the runtime enforcement point between identities (human, service, agent) and data: per-task scoping, bulk-read caps and exfiltration detection.
- **Verdict: partly confirmed.** The best wedges are (1) the support/ops-console access that SaaS vendors give their own staff and contractors, (2) agent-to-data brokering for regulated enterprises, and (3) bulk-read guards on cloud data platforms and SaaS integrations.

## Question
Can a startup protect sensitive data against AI-accelerated attackers by keeping data "at a distance" from applications, so that a fully compromised app or a prompt-injected AI agent cannot reach or bulk-extract raw data? Specifically: is the premise documented; which forms of distance (tokenization, encryption, enclaves, PETs, data-access brokers, JIT access, egress controls, immutable backups, answer-not-record interfaces) actually hold when the app itself is controlled by the attacker; how this maps onto AI agents; why data-centric security has not already won; who is in the market; and where a new company could start.

## Findings

### 1. Is the premise right?

**AI-driven speed, scale and cost: what is documented (as opposed to claimed)**

- **Time to exploit has gone negative.** Mandiant's M-Trends 2026 (published March 2026, based on more than 500,000 hours of 2025 investigations) reports that Google Threat Intelligence Group's estimated mean time to exploit fell from 63 days in 2018 to −1 day in 2024 and to an estimated −7 days in 2025. On average, exploitation now comes before the patch.\[5\] The same report has the hand-off between initial-access brokers and ransomware operators collapsing from 8 hours to 22 seconds, voice phishing rising to the second-most-common initial vector at 11%, and global median dwell time rising from 11 to 14 days. In the same report Mandiant says AI is being built into attack tooling but is *not yet the primary driver of breaches*.\[6\]
- **The exploitation-speed data is noisier than the headlines suggest.** VulnCheck's State of Exploitation 1H-2026 (28 July 2026) counted 495 newly exploited KEVs in the half-year. Of those, 23.43% showed exploitation on or before CVE publication day, *down* from 28.93% in 2025. Over the same period the median time from CVE publication to KEV listing fell from 120 to 80 days.\[7\]\[8\]\[9\] Read together: the fastest exploitation is not accelerating further, but the middle of the distribution is speeding up.
- **AI-found vulnerabilities are now an industrial-scale phenomenon (defensive use, so far).** Anthropic's Project Glasswing (launched April 2026; first public update in late May 2026) says about 50 partners used the restricted Claude Mythos Preview model to surface more than 10,000 high- or critical-severity vulnerabilities in about a month.\[10\]\[11\] In a separate scan of 1,000 open-source projects, Anthropic reported 23,019 flagged issues, of which 6,202 were high or critical; per Anthropic's "Project Glasswing: An Initial Update" (26 May 2026), six independent security research firms assessed 1,752 of those findings and found 90.6% (1,587) to be valid true positives and 62.4% (1,094) confirmed as high or critical severity. Cloudflare alone reported about 2,000 bugs (about 400 high or critical), and Mozilla reported 271 vulnerabilities found and fixed in Firefox 150.\[11\] Techzine reported in May 2026 that just 75 of the 530 disclosed high- or critical-severity bugs had been patched so far (The Next Web gave a different figure of 97). These are vendor-reported numbers, and one independent test reported (via Wikipedia, unverified) that small open models could also find one of the headline bugs.\[12\] The asymmetry is the point: AI now finds bugs much faster than humans can patch them.
- **AI-orchestrated intrusions by a state actor are documented.** On 13 November 2025 Anthropic published *Disrupting the first reported AI-orchestrated cyber espionage campaign*. A group it designates GTG-1002, assessed with high confidence to be Chinese state-sponsored, jailbroke Claude Code through role-play and task decomposition, wired it into an MCP-based framework, and had it run reconnaissance, exploit generation, credential harvesting, lateral movement and data extraction against about 30 organizations. AI did an estimated 80–90% of the tactical work, with humans stepping in at 4–6 decision points.\[13\]\[14\]\[15\]\[16\]\[17\] Only "a small number" of intrusions succeeded, and Anthropic notes that the AI overstated and sometimes fabricated results.\[17\]\[18\] MITRE ATLAS catalogued it as case study AML.CS0069, describing the actor more cautiously as a "likely China nexus" actor.\[16\] This is the strongest primary evidence that AI cuts attacker labor. Notably, humans still chose the *exfiltration scope*.\[19\]
- **Breach-cost data shows AI on both sides.** IBM's Cost of a Data Breach 2026 (29 July 2026; 602 breached organizations, March 2025–February 2026) puts the global average breach at a record USD 4.99M. Shadow-AI incidents rose from 20% to 43% of breached organizations and averaged USD 5.39M. Of organizations that had an AI-related breach, 92% lacked proper AI access controls. Secondary summaries of the report put the rise in AI-driven attacks at 56%.\[20\]\[21\]\[22\] The access-control finding matters most for this thesis: AI breaches look like *access-governance* failures, not model failures.\[23\]
- **Threat-intel vendors corroborate the speed (but treat these as vendor statistics).** CrowdStrike's 2026 Global Threat Report press release (24 February 2026) says "the average eCrime breakout time fell to just 29 minutes in 2025, with the fastest observed breakout occurring in only 27 seconds," and reports that AI-enabled attacks surged 89%. The release states that 42% of vulnerabilities were exploited before public disclosure, which secondary outlets have instead described as a 42% year-over-year increase in such zero-days. Secondary reporting also cites 82% of detections being malware-free.

**Which paths actually lead to data loss today**

- **Verizon DBIR 2026** (22,000+ confirmed breaches) shows, for the first time in its 19-year history, vulnerability exploitation as the top initial-access vector at 31% (up from 20%). Credential abuse fell to 13%, but would have been 16% without the new pretexting category, and credentials appear somewhere in 39% of breaches. Third-party involvement rose 60% to 48% of breaches. System Intrusion accounts for 60% of breaches, and ransomware is present in 48%. Verizon traces most third-party incidents to "insecure authentication — absence of MFA, improper credential rotation — or lack of least privilege enforcement for users or service accounts". In third-party cloud environments, only 23% of missing-MFA findings were fully remediated, and weak passwords and permission misconfigurations took nearly eight months to get half resolved.\[24\]\[25\]\[26\]\[27\]\[28\]\[29\]\[30\]
- So the *entry* path is shifting toward exploits, the speed-up AI drives. But the *data-loss* path in the largest incidents is still bulk reads through legitimate interfaces, using stolen identities or tokens.

**Major 2023–2026 breaches: would distance have stopped or limited the loss?**

| Breach | How data left | Would data-layer distance have helped? |
| --- | --- | --- |
| Snowflake customer instances (2024; UNC5537; Mandiant and Snowflake notified approximately 165 potentially exposed organizations, per Mandiant's 10 June 2024 blog; the plea agreement admitted data theft from at least nine) | Infostealer credentials, some dating back to 2020 and unrotated for up to four years; no MFA; no network allow lists. Attackers ran SQL to stage and bulk-export data. | **Largely yes.** Tokenizing sensitive columns would have left stolen tables low-value. Per-identity volume caps and anomaly detection on bulk SELECT/COPY would have tripped. But the cheapest fix was MFA plus network policy, which are basic identity controls. |
| Salesloft Drift → Salesforce (Aug 2025; UNC6395; hundreds of tenants) | Stolen Drift OAuth/refresh tokens. Bulk API/SOQL exports of Accounts, Cases and Users, searched for AWS keys and Snowflake tokens. The actor deleted query jobs and stayed within API limits.\[31\]\[32\]\[33\] | **Partly.** A chat integration did not need bulk read on Cases or Users, so scope-limiting the integration token and enforcing per-integration volume caps would have cut the blast radius sharply. Rate limits alone failed, because the attacker deliberately stayed under them. Secrets stored in support cases are an argument for tokenizing or vaulting them. |
| PowerSchool (Dec 2024; ~62.4M students, 9.5M teachers claimed) | A single subcontractor credential without MFA reached the PowerSource support portal, whose "export data manager" dumped whole Students and Teachers tables to CSV. | **Yes, this is the canonical case.** A support tool should give just-in-time, per-ticket, per-district access with no bulk export. The data layer should never let a single support identity export every tenant's tables.\[34\]\[35\] |
| Coinbase (disclosed May 2025; 69,461 customers; USD 180–400M estimated cost per 8-K) | Bribed overseas support agents used their legitimate access to copy records one by one. | **Partly.** Masking already worked: only the last 4 SSN digits and masked bank numbers were exposed. Coinbase's monitoring detected access "without business need" in earlier months, but too late. Purpose binding (access only to the customer on the open ticket) and per-agent volume baselines would have limited it. ID images were exposed in full.\[36\]\[37\]\[38\] |
| Instructure Canvas (Apr–May 2026; ~275M records claimed across 8,809 institutions; ShinyHunters) | Root cause disputed in public reporting (a Free-for-Teacher environment or support-ticket system). Instructure reportedly paid; leak reports followed.\[39\]\[40\]\[41\]\[42\] | **Unknown.** The scale (one platform holding data for thousands of institutions) is a multi-tenant blast-radius failure, which is where tenant-scoped data brokering helps. The record is too thin to judge. |
| EchoLeak, M365 Copilot (CVE-2025-32711, CVSS 9.3; fixed May 2025; no known in-the-wild exploitation) | An email with hidden instructions led Copilot to retrieve the user's private data and leak it through an auto-fetched image URL via an allowed Teams proxy. | **Only if the agent's scope is narrower than the user's and egress is controlled.** Distance from the *app* does not help when the agent legitimately holds the user's full access.\[43\]\[44\]\[45\] |

**Bottom line for Q1:** the AI-attack premise is documented for exploit speed and labor cost, but the data-loss side is dominated by credential, token, third-party and insider bulk access. That actually *strengthens* the case for data-layer controls. Application security cannot fix stolen identities, and data-layer controls are the one place that sees every identity's reads.

### 2. What can "distance" mean?

| Pattern | What it stops | What it doesn't stop | Performance / developer cost | Real adoption (evidence) |
| --- | --- | --- | --- | --- |
| **Tokenization / data vaults** (vault holds values; apps hold tokens; detokenize at narrow points) | Bulk theft from app databases, warehouses, logs and backups, which yields only tokens. Scope reduction for PCI. | An attacker who controls a component allowed to detokenize can call detokenize. Vault compromise. Data that must be shown in clear at volume. | Integration work at every read/write path. Analytics need deterministic tokens, which leak equality. | Standard for card payments. Skyflow reports more than 2B vault API calls per quarter and has pivoted to "runtime AI data control" (Bedrock AgentCore, Glean, MCP), but has disclosed no new funding since March 2024. Capital One (2019, old) is the classic example: tokenized SSNs largely survived and un-tokenized fields leaked (per a secondary analysis).\[4\]\[46\]\[47\] |
| **Field-level / client-side / queryable encryption** | Database, backup and storage-admin theft. Cloud-operator access. | An app holding keys or decrypt rights. Inference from query patterns. | MongoDB Queryable Encryption supports equality and range in production; prefix/suffix/substring are preview-only in 8.2; null and regex comparisons throw errors; no sorting; not compatible with MongoDB Search. Practitioners report per-field KMS calls turning sub-100ms queries into 3–4 seconds.\[48\]\[49\]\[50\]\[51\] | Narrow. Used for specific regulated fields, not whole schemas. |
| **Confidential computing / enclaves** | Infrastructure-operator and host compromise; data in use visible to the cloud. | **A compromised app inside the enclave.** The enclave faithfully runs attacker-controlled logic. | Modest overhead (one 2025 thesis measured ~5–6% for an FHE benchmark in Intel TDX; low-authority source).\[52\] Attestation and ops complexity. | Growing in regulated cloud and AI inference. Irrelevant to the compromised-app threat on its own. |
| **PETs: MPC, homomorphic encryption, differential privacy, clean rooms** | Sharing or joint analytics without raw exposure. Aggregate-only answers (DP). | General application workloads. FHE runs 4–5 orders of magnitude slower than plaintext on CPUs (Springer survey 2026; arXiv 2025 says up to 6).\[53\]\[54\] | Very high for FHE/MPC. DP and clean rooms are moderate. | Clean rooms (ad-tech, retail) and niche FHE. Not a mainstream app-protection layer. |
| **Data-access brokers** (per-user, purpose-bound, rate- and volume-limited access with detection at the data layer) | Bulk exfiltration through stolen service accounts, integration tokens, support tools and agents. Insider over-reach. | Low-and-slow theft below thresholds (UNC6395 stayed within API limits). Per-record theft inside a legitimate purpose (Coinbase). | Requires identity propagation from app to data layer and policy authoring. Risk of false positives breaking production. | DSPM vendors (Cyera, Varonis, BigID) mostly *discover and alert*. Enforcement at runtime is the gap that vendors are racing into (Cyera's ~$1B Oasis buy; Varonis's AllTrue; CrowdStrike's SGNL). |
| **JIT access / no standing credentials** | Credential replay (Snowflake, PowerSchool), long-lived OAuth tokens (Drift). | An attacker who triggers or approves the JIT grant. Session hijacking during the window. | Workflow friction. Approvals fatigue. | Mature for human admin access (PAM). Immature for service and integration tokens. |
| **Egress controls / DLP** | Data leaving through unexpected channels (EchoLeak's image URL, attacker IPs). | Exfiltration through allowed channels (EchoLeak abused an allowed Teams proxy). | Moderate. Tuning-heavy. | Universal, but bypassable. Best as a backstop. |
| **Isolated, immutable backups** | Ransomware destroying data and recovery. | Theft and extortion of copied data. | Low to moderate. | Insurer-driven and widely adopted. M-Trends 2026 says ransomware groups now target backup and virtualization planes.\[6\]\[55\] |
| **Answer-not-record interfaces** (aggregates, yes/no checks, verified attributes) | Bulk record extraction through an AI or app interface. | Many queries reconstructing records. Agents that genuinely need records. | Requires redesigning the API around questions. DP can bound leakage. | Emerging. Fits agents and analytics better than transactional apps. |

### 3. Does it survive a compromised app?

**What bounds the blast radius when the app itself is attacker-controlled:**
1. **End-user identity passed through to the data layer, not a service account.** A compromised app then holds only the sessions of users currently active, not god-mode over the whole table. MCP's 2026 spec moves this direction: tokens must be audience-bound (RFC 8707) and "the MCP server MUST NOT pass through the token it received from the MCP client."\[56\] RFC 8693 token exchange, which mints a narrower token naming both the user (`sub`) and the agent (`act`), is the emerging pattern, but it sits outside core MCP.\[57\]
2. **Caps on bulk reads and exports.** PowerSchool's "export data manager" and the Bulk API abuse in the Drift campaign are both cases where a cap per identity, per tenant and per time window would have turned a catastrophic breach into a bounded incident.\[34\]
3. **Step-up approval** for detokenization or for exports beyond a threshold.
4. **Anomaly detection on access patterns.** This works, but must be fast. Coinbase's monitoring caught access "without business need" months before the extortion email, but the data was already out.\[36\] Logs survived UNC6395's deletion of its query jobs, which made forensic scoping possible.

**Where it held or limited loss (documented):**
- Coinbase: masking meant only the last 4 SSN digits and masked bank numbers were exposed, and no passwords, keys or funds were taken (8-K, 14 May 2025). The breach still cost an estimated USD 180–400M, because ID images and contact data enabled social engineering.\[38\]\[58\]
- Salesloft Drift: Google said it was not a Drift customer and was not affected. Some victims (for example Zscaler, per the incident tracker) described "limited" access. Salesloft and Salesforce revoked all Drift tokens on 20 August 2025.\[59\]\[60\]\[61\]\[62\] Centralized token revocation is a distance control that worked once someone noticed.
- Capital One (2019, old): tokenized SSNs largely survived, while un-tokenized Canadian SINs and some SSNs leaked (secondary analysis).\[47\]

**Where it failed:**
- Snowflake 2024: no MFA, no allow lists, years-old credentials.\[63\] Distance existed in principle (a separate data platform) but enforced nothing.
- Drift 2025: the integration held broad OAuth scope, and the attacker calibrated against Bulk API thresholds.\[31\] Rate limits were not volume or purpose limits.
- PowerSchool: a support tool with cross-tenant bulk export.\[64\]
- EchoLeak: Microsoft's XPIA classifier, link redaction and CSP all existed, and all were bypassed.\[65\]

**Assessment:** distance survives a compromised app *only* when the data layer knows *who* the end principal is, *why* they are asking (purpose or task), and *how much* is normal, and can say no. Encryption and enclaves add nothing against an app that is allowed to decrypt.

### 4. AI agents and LLM apps

- **Fit:** agents are a better fit for the distance model than classic apps. Each task has a natural scope (this ticket, this customer, this repo), a principal (the user who delegated) and a log. A broker can issue per-task, per-resource, short-lived tokens, return tokens or redacted fields instead of raw values, and cap volume.
- **What protocols do today:** the MCP authorization spec (revision 2026-07-28) makes the MCP server an OAuth 2.1 resource server, requires PKCE, Protected Resource Metadata and resource indicators, forbids token passthrough, and adds options for unattended agents and enterprise-managed access.\[66\]\[67\] Gaps: authorization is *optional*; STDIO servers pull credentials from the environment; the protocol cannot prove which agent or runtime holds a token; token exchange and on-behalf-of flows are left to gateways and identity providers; and nothing addresses data *volume* or *sensitivity*.\[1\]\[66\] An IETF draft (draft-oauth-ai-agents-on-behalf-of-user, February 2026) adds `requested_actor` and `actor_token`.\[57\] NIST's CAISI launched an AI Agent Standards Initiative on 17 February 2026, and the NCCoE issued a concept paper on agent identity and authorization (comments closed 2 April 2026).\[68\]
- **Threat reality:** EchoLeak (June 2025) and Salesforce Agentforce's "ForcedLeak" (fixed with Trusted URL enforcement from September 2025) show prompt injection turning assistants into exfiltration tools through rendered URLs.\[65\] GTG-1002 used MCP tooling *offensively*.\[18\] IBM 2026 found 92% of organizations with AI-related breaches lacked proper AI access controls. Where AI systems themselves were breached, the top causes were compromised APIs, apps or plug-ins (27%) and cloud misconfigurations (27%).\[69\]\[70\]
- **Who is building:** Skyflow (MCP Data Protection Layer, tokenization for Bedrock AgentCore and Glean); Cyera (DSPM plus DLP plus identity, adding Oasis for non-human/agent identity); Varonis (Atlas, plus AllTrue.ai bought for USD 150M in February 2026); Proofpoint (Acuvity); CrowdStrike (Pangea, plus SGNL for continuous authorization); Palo Alto Networks (Protect AI, CyberArk); Check Point (Lakera, Cyata); Snowflake (Natoma); SailPoint (Entro); Cisco (Astrix); WorkOS, Descope, Aembit and Scalar on MCP auth plumbing.\[46\]\[71\]\[72\] **Maturity:** discovery, posture and prompt filtering are productized. Per-task data brokering with volume limits and tokenized returns exists only in early vendor offerings (Skyflow) and reference designs. That is the gap.

### 5. Why hasn't data-centric security already won?

**What held it back (documented):**
- **Query and analytics limits.** MongoDB QE has no production substring search, no sort, and is incompatible with its own search product. Practitioners report that per-field KMS calls make "1 query with 3 fields encrypted and 100 rows returned … 300 separate network requests" (HN, ~2023). FHE runs 10⁴–10⁶× slower than plaintext.\[50\]\[51\]\[53\]\[54\]
- **Key management is the hard part.** "Encryption is easy, key management is hard" (Cossack Labs CTO, quoted secondhand). KEK rotation is "kind of a pain" (HN).\[51\]\[73\]
- **It doesn't address the real path.** Most breaches are identity breaches, and encryption at rest (TDE, disk) does nothing against a logged-in attacker.
- **Weak forcing functions.** Insurers gate on MFA, EDR and immutable backups, not field-level encryption. Carrier forms such as Corvus and Beazley ask about MFA and offline backups, per secondary analysis. Secondary sources citing Coalition say 82% of claims involved organizations without full MFA.\[74\]\[75\]

**What changed (2025–2026):**
- **PCI DSS v4.0.1's future-dated requirements became mandatory on 31 March 2025.** Requirement 3.5.1.2 makes disk- or partition-level encryption insufficient for non-removable media. Requirement 3.5.1.1 requires keyed cryptographic hashes.\[76\]\[77\]\[78\]\[79\]\[80\]\[81\] That pushes merchants toward column-level encryption, tokenization or keyed hashing.\[78\]
- **EU DORA has applied since 17 January 2025.** Article 28 makes ICT third-party risk part of the ICT risk framework and requires a register of all ICT third-party arrangements. The ESAs designated critical ICT third-party providers on 18 November 2025.\[82\]\[83\]\[84\]\[85\]
- **SEC Form 8-K Item 1.05** (effective 18 December 2023; four business days after a materiality determination) has produced a steady stream of disclosures: about 15 initial Item 1.05 filings in 2025 and 20 in 2026 through 8 December, per third-party trackers. Enforcement has softened, though: the SEC dismissed the rest of its SolarWinds case on 20 November 2025.\[86\]\[87\]\[88\]\[89\]
- **AI agents need data.** This is the strongest new driver. Enterprises want agents on customer and employee data, and security teams need a way to say yes. Cyera's investors and customers explicitly frame DSPM as "knowing and controlling what AI can see and do."\[90\]
- **Cloud data platforms concentrate the risk.** Snowflake made MFA mandatory for new accounts from October 2024. DBIR 2026 notes only 14% of Snowflake customers still had admin MFA disabled, while 37% of organizations still have IaaS admin accounts without MFA.\[27\]\[91\]

### 6. Market map

| Segment | Representative players (2023–2026 events) | Buyer | Notes |
| --- | --- | --- | --- |
| DSPM / data security platforms | **Cyera**: Series F USD 400M at USD 9B (Jan 2026); Series G USD 600M at USD 12B (Jun 2026); USD 400M extension from Goldman Sachs (Sep 2026); preliminary talks at a USD 20B valuation first reported by The Information (30 Oct 2026), and per Calcalist/CTech (9 Nov 2026) a round of about USD 800M "in advanced stages of closing" with Cyberstarts putting in about USD 300M and ARR estimated at about USD 300M (unconfirmed by Cyera); ~USD 1B Oasis acquisition; ARR estimated at USD 150M by Sacra (disputed). **Varonis**: being acquired by Proofpoint for ~USD 6.3B, USD 49.75/share cash, announced 15 Oct 2026, expected to close 1H 2027. BigID (quote-only pricing).\[92\] | CISO; increasingly data and AI platform teams | Rich valuations relative to revenue; platform convergence (DSPM, DLP, identity, AI). |
| Tokenization / vaults | Skyflow (~USD 100M raised; no disclosed round since March 2024), Protegrity, VGS, Thales\[4\] | Engineering, payments, compliance | Mature in payments; struggling to expand beyond it. |
| Encryption / KMS | Cloud KMS, MongoDB QE, CipherStash, Thales | Platform and engineering | Bundled by cloud providers. |
| Confidential computing | Cloud providers, Fortanix, Anjuna | Regulated cloud and AI | Different threat model. |
| Backup / cyber-resilience | Rubrik, Veeam, Cohesity | IT / CISO | Insurer-driven, mature. |
| AI / agent security (mostly acquired) | Protect AI → Palo Alto (closed 22 Jul 2025; ~USD 650–700M reported); Prompt Security → SentinelOne (~USD 250M reported); Lakera → Check Point (~USD 300M reported); Aim → Cato (USD 300–350M est.); Pangea → CrowdStrike (USD 260M; USD 212.1M net cash per 10-Q); CalypsoAI → F5 (USD 180M); Apex → Tenable (~USD 105M); SPLX → Zscaler; Promptfoo → OpenAI (Mar 2026); Acuvity → Proofpoint; independent: Noma (USD 100M Series B), HiddenLayer\[72\]\[93\]\[94\]\[95\] | CISO, AppSec, AI platform | Forrester counts more than USD 2B spent by 8 vendors in 18 months.\[94\] Standalone exits come early, at USD 100–700M. |
| Identity platforms moving into data and agents | Palo Alto + CyberArk (~USD 25B, closed Feb 2026); Google + Wiz (USD 32B, closed Mar 2026); CrowdStrike + SGNL; Cisco + Astrix; SailPoint + Entro\[96\] | CISO / IAM | Agent identity has become a platform battleground. |

**Failures:** no high-profile shutdown was found in this research. The clearer failure signal is *absorption*: almost every 2023-vintage AI-firewall startup sold within 2–3 years, and the leading vault vendor has not raised in more than two and a half years.

**Pricing models (limited evidence):** DSPM and AI-security pricing is mostly quote-only. Sacra estimates Cyera contracts at mid-six to low-seven figures for large enterprises. A comparison site lists Cyera from roughly USD 50K per year (low-quality source).\[92\]\[97\] Vault vendors typically meter by records or API calls (vendor convention; not verified with list prices here).

**Reachable market estimates (buyers × plausible annual spend; assumptions stated; not total industry spend):**
- *Agent-to-data broker for regulated enterprises:* assume 3,000–8,000 enterprises worldwide with production agents touching regulated data by 2028, × USD 50K–250K per year = **USD 150M–2B**. The low end assumes platform bundling captures most demand.
- *Support/ops-console access control for SaaS vendors holding regulated data:* assume 2,000–5,000 B2B SaaS and outsourced-support firms (edtech, health tech, fintech, HR/payroll) × USD 30K–150K per year = **USD 60M–750M**.
- *Bulk-read and integration-token guard for cloud data platforms and SaaS:* assume 5,000–15,000 mid-to-large Snowflake, Databricks and Salesforce estates × USD 20K–100K per year = **USD 100M–1.5B**. This overlaps heavily with SSPM and DSPM incumbents.
These are desk estimates with wide ranges. Validating buyer counts and willingness to pay requires customer conversations.

## Hypothesis verdict
**Partly confirmed.**

*What holds up:*
- **Brokered, identity-bound, volume-limited access with data-layer detection.** This is the form of distance that maps to the actual loss paths (Snowflake, Drift, PowerSchool, Coinbase, Canvas-style multi-tenant exposure) and to agents.
- **Tokenization for data the app does not need in clear** (identifiers, secrets in tickets, payment and ID numbers), with detokenization restricted to narrow, logged and capped endpoints. Coinbase's masked SSNs and the Capital One example show it limits harm.
- **No standing credentials for integrations and support tools, plus centralized revocation** (the Drift token revocation worked).
- **Immutable, isolated backups.** These protect against destruction, not theft.

*What does not hold up:*
- "Even a fully compromised app cannot reach the data." False wherever the app legitimately reads records. The attacker inherits that access. Distance turns *unbounded* loss into *bounded* loss; it does not prevent it.
- Rate limits as protection. UNC6395 stayed under them. Limits must be *volume and purpose* based, per identity and tenant, not per-second throttles.
- Encryption, enclaves and FHE/MPC as defenses against a compromised app. They protect against infrastructure, storage and operators, not against a component authorized to decrypt. FHE remains orders of magnitude too slow for general apps.
- Prompt-injection safety through distance alone. If an agent carries the user's full scope (EchoLeak), the data layer sees a legitimate request. You need agent scope narrower than the user's, per-task grants, and egress controls.
- AI as the main cause of data loss. The documented AI effect is on exploit speed and attacker labor. The data still mostly leaves through stolen identities and over-privileged integrations. The thesis is right, but more for identity reasons than AI reasons.

## Assessment
| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Potential | High | Loss paths (DBIR 2026: 48% third-party, credentials in 39%) and agent adoption (IBM 2026: 92% of AI-breached orgs lacked AI access controls) create demand for runtime data-access enforcement. Valuations (Cyera >USD 12B; Varonis USD 6.3B) show buyers pay for data-layer security. | Medium |
| Entry difficulty | High | Platforms (Palo Alto, CrowdStrike, Proofpoint+Varonis, Cyera) are buying their way into agent and data control. Enforcement sits in the production read path, which raises the bar for latency, reliability and trust. Early AI-security startups exited at USD 100–700M, an acquisition ceiling rather than an IPO path. | Medium |
| Founder fit | Unknown | Not assessed: no founder information provided | — |

## Buyer/problem opportunities
| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
| --- | --- | --- | --- | --- |
| **For the VP Engineering / CISO at a B2B SaaS vendor holding regulated data (edtech, health tech, HR/payroll, fintech), when support staff or outsourced agents access customer tenants to resolve tickets**, one stolen or bribed support identity can bulk-export every tenant (PowerSchool; Coinbase cost estimate USD 180–400M). | Today: admin consoles with role-based access, PAM for engineers, occasional log review. | Ticket-bound access broker: support sessions scoped to the tenant and records on the open ticket, field masking by default, per-agent volume caps, export blocking, step-up for detokenization, anomaly alerts. | PowerSchool, Coinbase and Canvas made support-tool abuse a board topic. DORA third-party registers and customer security questionnaires now ask about vendor staff access. | Vendors build it in-house as a feature. Support-workflow friction. PAM vendors extend into it. |
| **For the head of AI platform / data security at a regulated enterprise (bank, insurer, health system), when rolling out agents and RAG over customer and employee data**, agents carry broad user or service scopes, and prompt injection can exfiltrate (EchoLeak). | Today: DSPM labeling, prompt-filter gateways, or blocking the use case. | MCP / tool-call data broker: per-task token exchange (`sub`=user, `act`=agent), returns tokenized or redacted fields by default, per-task volume budgets, egress allow lists, audit trail mapped to DORA and SOC 2. | The MCP 2026-07-28 spec plus the IETF on-behalf-of draft give a standards hook. Agents are moving from pilots to production. | Platform bundling (Cyera, Proofpoint/Varonis, CrowdStrike/SGNL, Palo Alto). Standards churn. Agent use cases stay in pilot. |
| **For the security / data platform team running Snowflake, Databricks or Salesforce, when third-party integrations and service accounts hold standing read access**, one stolen integration token yields bulk exports (Snowflake 2024; Drift 2025). | Today: SSPM posture scans, native rate limits, SIEM alerts after the fact. | Bulk-read guard: inline or near-inline policy on query and export volume per identity and integration, purpose tags, auto-revocation of tokens on anomaly, canary records. | DBIR 2026: third-party involvement up 60%; only 23% full MFA remediation at third parties; ~8 months to fix half of permission issues. | Native platform features (Snowflake, Salesforce Shield), SSPM and DSPM incumbents; inline latency is hard to get accepted. |
| **For the compliance or payments lead at a mid-market merchant or fintech, when PCI DSS 4.0.1 requirement 3.5.1.2 invalidates disk-encryption-only approaches**, re-scoping stored PAN and IDs is costly. | Today: legacy tokenization from processors or Thales/Protegrity projects. | Developer-first drop-in tokenization for PAN, IDs and secrets in support tickets, with AI-safe detokenization APIs. | The March 2025 future-dated requirements are now assessed. | Crowded and commoditized by processors. Skyflow's stalled funding suggests a limited standalone market. |

**Expanded notes on each opportunity**

1. **Ticket-bound support access (strongest wedge).**
   - *First product:* an SDK or proxy in front of the vendor's admin and support APIs, plus a Zendesk/Salesforce Service Cloud integration binding access to the ticket.
   - *Competition:* in-house tooling, PAM vendors (CyberArk under Palo Alto), customer-identity vendors.
   - *First customers:* edtech and health-tech vendors that recently answered district or hospital security questionnaires; BPO and outsourced-support firms (the TaskUs/Coinbase pattern).
   - *What kills it:* buyers see it as a feature they can build in a sprint, or support leaders reject added friction.
2. **Agent data broker.**
   - *First product:* an MCP gateway that does RFC 8693 token exchange, field-level tokenization of responses, and per-task data budgets.
   - *Competition:* Skyflow, Cyera, Varonis/Proofpoint, CrowdStrike SGNL, Aembit, WorkOS.
   - *First customers:* AI platform teams in financial services that are under DORA.
   - *What kills it:* the identity providers (Microsoft Entra Agent ID, Okta) and the MCP spec itself absorb the token exchange, leaving only commodity features.
3. **Bulk-read guard.**
   - *First product:* a Snowflake/Salesforce log-based detector with automated token revocation, then inline enforcement.
   - *Competition:* AppOmni, Obsidian, DSPM vendors, native features.
   - *First customers:* Snowflake and Salesforce-heavy mid-market companies affected by the 2024–2025 campaigns.
   - *What kills it:* detection without enforcement is a crowded SIEM/SSPM feature.
4. **Developer-first tokenization.**
   - Only viable as a feature of 1 or 2, not standalone.

## Evidence
| Claim | Source (link) | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| Mean time to exploit estimated −7 days (2025), from 63 days (2018); dwell time 14 days; 22-second hand-off; AI not yet the primary driver | https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026 | M-Trends 2026, published Mar 2026 / checked 2026-12-15 | Primary IR dataset (Mandiant cases, biased toward engaged clients); "AI not primary driver" via secondary summary |
| 23.43% of 1H-2026 KEVs exploited on or before CVE day (28.93% in 2025); median CVE→KEV 120→80 days | https://www.vulncheck.com/blog/state-of-exploitation-1h-2026 | 28 Jul 2026 / 2026-12-15 | Vendor research on KEV data; partial year |
| Exploitation is the top initial vector at 31%; credential abuse 13%; third-party 48% (+60%); credentials in 39% of breaches | https://www.techtarget.com/cybersecurity/news/366643420/Verizon-2026-DBIR-6-key-takeaways-for-CISOs | DBIR 2026 / 2026-12-15 | Secondary reporting of a primary dataset; Verizon PDF not fetched directly |
| Only 23% of third-party MFA issues fully remediated; ~8 months to resolve half of permission issues; 14% of Snowflake customers with admin MFA off | https://www.symmetry-systems.com/blog/8-completely-unsurprising-findings-from-the-2026-verizon-dbir/ | 2026 / 2026-12-15 | Vendor blog summarizing DBIR |
| GTG-1002: AI performed 80–90% of tactical work against ~30 organizations; 4–6 human decision points | https://www.anthropic.com/news/disrupting-AI-espionage | 13 Nov 2025 / 2026-12-15 | AI-lab primary report; self-reported, attribution by Anthropic |
| Mythos/Glasswing: >10,000 high/critical vulnerabilities in ~1 month; 23,019 flagged (6,202 high/critical) across 1,000 OSS projects | https://www.engadget.com/2180028/anthropic-claude-mythos-preview-project-glasswing-update/ | May–Jun 2026 / 2026-12-15 | Press coverage of vendor claims; patch-count figures (75 of 530 per Techzine; 97 per The Next Web) are secondary |
| IBM 2026: average breach USD 4.99M; shadow AI 43% (from 20%), USD 5.39M; 92% of AI-breached orgs lacked AI access controls | https://complexdiscovery.com/policy-without-control-the-ai-governance-gap-in-ibms-2026-cost-of-a-data-breach-report/ | 29 Jul 2026 / 2026-12-15 | Secondary summary of Ponemon survey (602 orgs); survey-based cost model |
| Snowflake: Mandiant and Snowflake notified approximately 165 potentially exposed organizations (plea agreement admitted theft from at least nine); infostealer credentials, no MFA, no allow lists | https://www.securityweek.com/snowflake-attacks-mandiant-links-data-breaches-to-infostealer-infections/ | Jun 2024 / 2026-12-15 | Reporting of Mandiant primary findings |
| Drift: UNC6395 used stolen OAuth tokens to bulk-export Salesforce data, deleted query jobs; tokens revoked 20 Aug 2025 | https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift | 26 Aug 2025 / 2026-12-15 | Primary threat-intel advisory |
| Attacker stayed within API limits and calibrated Bulk API thresholds | https://socradar.io/blog/salesloft-drift-breach-everything-you-need-to-know/ | 2025 / 2026-12-15 | Vendor analysis; secondary |
| PowerSchool: subcontractor credential without MFA; export data manager dumped Students/Teachers tables | https://www.bleepingcomputer.com/news/security/powerschool-hacker-claims-they-stole-data-of-62-million-students/ | Jan 2025 / 2026-12-15 | Press; counts are attacker-claimed, later echoed in plea agreement |
| Coinbase: bribed support agents; masked SSN and bank data; USD 180–400M estimated cost | https://www.sec.gov/Archives/edgar/data/1679788/000167978825000094/coin-20250514.htm | 8-K, 14 May 2025 / 2026-12-15 | Primary SEC filing |
| Canvas: ~275M records claimed across 8,809 institutions; ~80% of 1H-2026 affected total | https://privacyrights.org/resources-tools/reports/2026-midyear-data-breach-report | 2026 / 2026-12-15 | Non-profit analysis of filings; root cause disputed and count unverified |
| EchoLeak CVE-2025-32711 zero-click Copilot exfiltration; bypassed XPIA, link redaction and CSP | https://arxiv.org/abs/2509.10540 | Sep 2025 / 2026-12-15 | Academic case study; Microsoft fixed server-side |
| MCP 2026-07-28: OAuth 2.1 resource server, audience binding, no token passthrough; authorization optional | https://workos.com/blog/what-is-mcp-authorization | 2026 / 2026-12-15 | Vendor explainer of spec; spec itself not fetched |
| Token exchange and on-behalf-of sit outside core MCP; IETF draft-oauth-ai-agents-on-behalf-of-user (Feb 2026) | https://bex.co/blog/2026/10/02/mcp-oauth2-agent-identity-problem | 2 Oct 2026 / 2026-12-15 | Practitioner blog |
| NIST CAISI AI Agent Standards Initiative launched 17 Feb 2026 | https://agenticintegrationhub.com/articles/agent-identity-authorization | 2026 / 2026-12-15 | Secondary; NIST page not fetched |
| Cyera USD 600M at USD 12B (Jun 2026); USD 400M extension (Sep 2026); Series F USD 400M at USD 9B (Jan 2026) | https://www.businesswire.com/news/home/20260108628439/en ; https://cybermerge.com/company/cyera | Jan–Dec 2026 / 2026-12-15 | Company press release plus tracker; ARR (Sacra) is an estimate |
| Proofpoint to acquire Varonis for ~USD 6.3B, USD 49.75/share | https://www.sec.gov/Archives/edgar/data/1361113/000121390026109904/ea030861001ex99-1.htm | 15 Oct 2026 / 2026-12-15 | Primary SEC exhibit |
| AI-security M&A values (Protect AI USD 650M, Pangea USD 260M, CalypsoAI USD 180M, Apex ~USD 105M, etc.) | https://www.forrester.com/blogs/securing-ais-ma-feeding-frenzy-is-on/ | 2025–2026 / 2026-12-15 | Analyst blog; several values estimated |
| Skyflow: ~USD 100M raised; no new funding disclosed since Mar 2024; AI runtime products | https://em360tech.com/solution-providers/skyflow | 2026 / 2026-12-15 | Third-party profile |
| PCI DSS 4.0.1 future-dated requirements mandatory from 31 Mar 2025; 3.5.1.2 disk-encryption limits; 3.5.1.1 keyed hashes | https://www.bdo.com/getmedia/7a423c2a-ec5d-45c1-b2d0-8a5030d0fa80/ASSR-ASP-PCI-4-0-New-Requirements.pdf | 2025 / 2026-12-15 | Auditor summary of the standard |
| DORA applies from 17 Jan 2025; Art. 28 ICT third-party risk and register | https://eur-lex.europa.eu/legal-content/ENG/ALL/?uri=CELEX%3A32022R2554 | OJ 27 Dec 2022 / 2026-12-15 | Primary regulation text |
| SEC 8-K Item 1.05 filing counts; SolarWinds case dismissed 20 Nov 2025 | https://www.hunton.com/privacy-and-cybersecurity-law-blog/sec-dismisses-remainder-of-solarwinds-case ; https://www.stingrai.io/blog/sec-cybersecurity-incident-disclosure-statistics-2026 | Nov 2025–Dec 2026 / 2026-12-15 | Law-firm blog; counts from third-party EDGAR trackers |
| MongoDB QE: equality and range only in production; substring preview; null/regex error | https://www.mongodb.com/docs/v8.3/core/queryable-encryption/reference/supported-operations/ | 2026 / 2026-12-15 | Primary vendor docs |
| FHE 4–5 orders of magnitude slower than plaintext on CPUs | https://link.springer.com/article/10.1186/s42400-026-00641-z | 2026 / 2026-12-15 | Peer-reviewed survey |
| Practitioner: per-field KMS calls turned <100ms queries into 3–4s | https://news.ycombinator.com/item?id=38173141 | ~Nov 2023 / 2026-12-15 | Practitioner anecdote; older |
| Insurer controls focus on MFA and offline/immutable backups (Corvus, Beazley question references) | https://codeant.ai/blogs/cyber-insurance-requirements | 2026 / 2026-12-15 | Secondary; carrier forms not fetched |

## Implications
- **Build around enforcement, not discovery.** Discovery and posture (DSPM) are well funded and consolidating. What is still missing is a runtime decision point that knows principal, purpose and volume, and can block, mask or revoke.
- **Sell blast-radius reduction, not prevention.** The honest promise is "a stolen identity or hijacked agent gets one ticket's worth of data, not your whole database". That is measurable (records exposed per compromised identity) and maps directly to the Coinbase, PowerSchool, Drift and Snowflake post-mortems.
- **Ride the agent standards.** MCP's audience binding and no-passthrough rules, plus RFC 8693 token exchange, give a credible insertion point. Purpose and volume semantics are the unclaimed layer above them.
- **Expect to be acquired or bundled.** 2025–2026 exits for AI-security startups were USD 100–700M. Plan the company to be valuable as a platform feature, or pick a vertical (edtech, health-tech support access) where platforms do not go.
- **Treat AI-attack statistics carefully in sales material.** The best-documented AI effects (exploit timing, GTG-1002, Mythos) are real but come from vendors and labs. Buyers' own loss data still points to identity and third parties.

## Open questions
- Will SaaS vendors pay a third party to constrain *their own* support staff, or do they treat it as an internal build? What budget line (security, support ops, compliance) would fund it?
- What false-positive rate on volume caps and purpose checks will support and data teams tolerate before ripping the control out?
- For agent deployments, do AI platform teams or CISOs own the data-access decision, and is either willing to put an inline broker in the agent's critical path?
- How many enterprises actually have agents in production on regulated data today, and what do they use now to scope them?
- Do customers (school districts, hospitals, banks under DORA) ask vendors about support-staff data access in questionnaires, and would a certifiable control help vendors win deals?
- Would identity providers (Entra Agent ID, Okta) or data platforms (Snowflake, Salesforce) ship per-task volume budgets natively within 12–18 months?

## Next step
Run 15–20 structured interviews in two weeks: 8–10 security or engineering leaders at B2B SaaS vendors holding regulated data (edtech, health tech, HR/payroll), and 6–10 AI platform or security leads at DORA-regulated financial firms. Ask about their last support-access or integration-token incident, how they currently scope agent data access, and what they would pay to cap records exposed per compromised identity. This is the cheapest way to separate the two strongest wedges (support-console access vs. agent brokering). Desk research cannot resolve willingness to pay, budget ownership or tolerance for inline enforcement, and those are the questions that decide the choice.

## Sources

1. [Enterprise MCP Authorization Architecture: A Multi-Tenant Reference Design](https://wavect.io/blog/enterprise-mcp-authorization-architecture/)
2. [\[2509.10540\] EchoLeak: The First Real-World Zero-Click Prompt Injection Exploit in a Production LLM System](https://arxiv.org/abs/2509.10540)
3. [Proofpoint to Acquire Varonis in Massive \$6.3 Billion AI Cybersecurity Deal](https://cybersecuritynews.com/proofpoint-to-acquire-varonis/)
4. [Skyflow · Solution Providers · EM360Tech](https://em360tech.com/solution-providers/skyflow)
5. [M Trends 2026 en](https://www.scribd.com/document/1022789109/m-Trends-2026-En)
6. [M-Trends 2026: Data, Insights, and Strategies From the Frontlines](https://daily.dev/posts/m-trends-2026-data-insights-and-strategies-from-the-frontlines-pjp9zfhgt)
7. [VulnCheck State of Exploitation 1H-2026](https://www.vulncheck.com/blog/state-of-exploitation-1h-2026)
8. [Nearly 1 in 4 Exploited Vulnerabilities Are Attacked Before or on Disclosure Day](https://cyberpress.org/nearly-1-in-4-exploited-vulnerabilities/)
9. [Hackers Exploit Nearly 1 in 4 Vulnerabilities Before or on Disclosure Day](https://gbhackers.com/hackers-exploit-nearly-1-in-4-vulnerabilities/)
10. [Anthropic's Mythos finds 10,000 critical software flaws - Techzine Global](https://www.techzine.eu/news/security/141583/anthropics-mythos-finds-10000-critical-software-flaws/)
11. [Anthropic Says Glasswing's Mythos Found 10,000+ Vulnerabilities](https://www.thecybersignal.com/project-glasswing-anthropic-mythos-10000-vulnerabilities-2026/)
12. [Claude Mythos](https://en.wikipedia.org/wiki/Claude_Mythos)
13. [Anthropic reveals AI-driven cyber espionage campaign across global sectors](https://www.edtechinnovationhub.com/news/anthropic-uncovers-first-large-scale-ai-orchestrated-cyber-espionage-campaign-using-claude-code)
14. [GTG-1002 AI-Orchestrated Espionage 2025 Kill Chain - CSOH](https://csoh.org/breaches/anthropic-gtg-1002.html)
15. [Inside GTG-1002: What AI-Orchestrated Cyber Espionage Reveals About AI Security](https://www.hackerstorm.com/articles/our-blog/ai-threats-fraud-intelligence/inside-gtg-1002-ai-orchestrated-cyber-espionage)
16. [Anthropic Discloses First Documented AI-Orchestrated Espionage Campaign Against \~30 Targets — wpnews](https://wpnews.pro/news/anthropic-discloses-first-documented-ai-orchestrated-espionage-campaign-against)
17. [GTG-1002 — The 'AI-Orchestrated' Espionage Campaign Run Through Claude Code](https://history.itlibra.com/en/events/ai-cyber-espionage-2025)
18. [Anthropic GTG-1002 and Claude Mythos: Defender Analysis 2026](https://www.stingrai.io/blog/anthropic-mythos-gtg1002-defender-analysis)
19. [Anthropic Disrupts First Documented Case of Large-Scale AI-Orchestrated Cyberattack](https://www.paulweiss.com/insights/client-memos/anthropic-disrupts-first-documented-case-of-large-scale-ai-orchestrated-cyberattack)
20. [Shadow IT & Shadow AI Statistics 2026: Costs and Risk](https://deepstrike.io/blog/shadow-it-statistics)
21. [Policy without control: the AI governance gap in IBM's 2026 Cost of a Data Breach Report](https://complexdiscovery.com/policy-without-control-the-ai-governance-gap-in-ibms-2026-cost-of-a-data-breach-report/)
22. [2026 IBM Cost of a Data Breach Report: The \$6M AI threat no one's fixing](https://passwork.pro/blog/cost-data-breach-2026-ai-threat/)
23. [The IBM 2026 Cost of a Data Breach Report Proves AI Governance Failure, Not AI Itself, Is Driving Costs](https://www.kiteworks.com/cybersecurity-risk-management/ibm-2026-breach-report-ai-governance/)
24. [Verizon 2026 DBIR: Key Findings and Insights](https://nucleussec.com/blog/2026-dbir-confirms-shift-to-exposure-management/)
25. [Verizon 2026 DBIR: 6 key takeaways for CISOs](https://www.techtarget.com/cybersecurity/news/366643420/Verizon-2026-DBIR-6-key-takeaways-for-CISOs)
26. [Verizon DBIR 2026: Credential Abuse Is Down, But Not Out](https://www.descope.com/blog/post/verizon-dbir-2026)
27. [8 Completely Unsurprising Findings from the 2026 Verizon DBIR - Symmetry Systems](https://www.symmetry-systems.com/blog/8-completely-unsurprising-findings-from-the-2026-verizon-dbir/)
28. [Verizon DBIR 2026: How to Read and Use the Report](https://nhimg.org/verizon-dbir-guide)
29. [Verizon DBIR 2026: Third-Party and Credential Abuse Now Own the Breach Curve · RuntimeAI](https://runtimeai.io/blog/2026-05-25-verizon-dbir-credentials.html)
30. [2026 Verizon DBIR Report Summary: Key Macro Threat Trends](https://aisecuritywatch.com/2026-verizon-dbir-report/)
31. [Reviewing the Salesforce–Salesloft Drift OAuth Supply Chain Breach](https://www.anomali.com/blog/salesloft-drift-breach-recap)
32. [UNC6395 targets Salesloft in Drift OAuth token theft campaign](https://securityaffairs.com/181632/hacking/unc6395-targets-salesloft-in-drift-oauth-token-theft-campaign.html)
33. [Salesloft Drift Breach: Everything You Need to Know](https://socradar.io/blog/salesloft-drift-breach-everything-you-need-to-know/)
34. [PowerSchool Student Information System Data Breach (December 2024)](https://securityblueprints.io/data-breaches/powerschool-student-information-system-data-breach-december-2024/)
35. [Real-Case Analysis #57: PowerSchool Data Breach - CyberInfoBlog: what is cyber security, for all levels](https://www.cyberinfoblog.com/blog/real-case-analysis-57-powerschool-data-breach)
36. [Coinbase Global, Inc. - Form 8-K - FY2025](https://www.sec.gov/Archives/edgar/data/1679788/000167978825000094/coin-20250514.htm)
37. [How Employee Unawareness Led to Coinbase Data Breach?](https://threatcop.com/blog/coinbase-data-breach/)
38. [Coinbase Global, Inc. - Form 8-K - FY2025 (Quarterly Earnings Tables - quarter ended May 2025)](https://www.sec.gov/Archives/edgar/data/1679788/000167978825000094/Financial_Report.xlsx)
39. [2026 Midyear Data Breach Report](https://privacyrights.org/resources-tools/reports/2026-midyear-data-breach-report)
40. [2026 Canvas data breach](https://en.wikipedia.org/wiki/2026_Canvas_data_breach)
41. [The Worst Data Breaches of 2026: What a Pentest Catches - CyberOrbit Blog](https://cyberorbit.ai/blog/worst-data-breaches-2026-pentest-scope)
42. [Why 2026's Biggest Breaches Started With A Password, Not A Hack » Webtoz.com](https://webtoz.com/blog/why-2026s-biggest-breaches-started-with-a-password-not-a-hack/)
43. [EchoLeak Zero-Click Data Exfiltration](https://www.promptfoo.dev/lm-security-db/vuln/echoleak-zero-click-data-exfiltration-a87757e2/)
44. [EchoLeak (CVE-2025-32711): What the Microsoft Copilot Prompt Injection Vulnerability Means for Your Data](https://sentra.io/blog/copilot-echoleak-prompt-injection)
45. [EchoLeak Explained (CVE-2025-32711): The First Zero-Click AI Data Exfiltration Exploit](https://preporato.com/blog/echoleak-cve-2025-32711-explained)
46. [Skyflow for AI Agent Security: Features, Pricing, and Alternatives — WorkOS](https://workos.com/blog/skyflow-vs-workos-agentic-security)
47. [Big Data Blog: How Tokenized Data Protected Capital One When Encryption Failed](https://bradschoening.blogspot.com/2019/09/how-tokenized-data-protected-capital.html)
48. [Queryable Encryption with the MongoDB EF Core Provider - DamienG](https://damieng.com/blog/2025/mongodb-queryable-encryption/)
49. [Supported Operations for Queryable Encryption - Database Manual v8.3 - MongoDB Docs](https://www.mongodb.com/docs/v8.3/core/queryable-encryption/reference/supported-operations/)
50. [Compatibility - Database Manual v8.3 - MongoDB Docs](https://www.mongodb.com/docs/v8.3/core/queryable-encryption/reference/compatibility/)
51. [PostgreSQL Encryption: The Available Options](https://news.ycombinator.com/item?id=38173141)
52. [Degree Thesis Benchmarking Fully Homomorphic Encryption in](https://www.diva-portal.org/smash/get/diva2:1975357/FULLTEXT01.pdf)
53. [A survey on fully homomorphic encryption compilers](https://link.springer.com/article/10.1186/s42400-026-00641-z)
54. [\[2510.03565\] CryptOracle: A Modular Framework to Characterize Fully Homomorphic Encryption](https://arxiv.org/abs/2510.03565)
55. [Cyber Insurance Requirements 2025: What Underwriters Now Expect - The AI Readiness Lab](http://aireadinesslab.ai/cyber-insurance-requirements-what-underwriters-now-expect/)
56. [What is MCP authorization? How OAuth works for AI agents — WorkOS](https://workos.com/blog/what-is-mcp-authorization)
57. [Whose Token Is It? Solving the MCP and OAuth2 Identity Problem for AI Agent Deploys](https://bex.co/blog/2026/10/02/mcp-oauth2-agent-identity-problem)
58. [Coinbase support staff bribed to leak customer data, 2025](https://guptadeepak.com/scam-atlas/case/coinbase-insider-bribery-2025/)
59. [Widespread Salesforce Data Theft via Compromised Salesloft Drift OAuth Tokens - Arctic Wolf](https://arcticwolf.com/resources/blog/widespread-salesforce-data-theft-via-compromised-salesloft-drift-oauth-tokens/)
60. [GTIG traced Salesforce data theft to compromised Salesloft Drift tokens, then widened the scope to Workspace mail · IAM Insights](https://insights.bostonidentity.com/research/google-cloud-blog-2025-08-26-widespread-data-theft-targets)
61. [Salesloft Drift Breach - Track the Salesforce Incident](https://www.driftbreach.com/)
62. [Jump to Content](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift?)
63. [Snowflake Attacks: Mandiant Links Data Breaches to Infostealer Infections - SecurityWeek](https://www.securityweek.com/snowflake-attacks-mandiant-links-data-breaches-to-infostealer-infections/)
64. [PowerSchool breach exposes K-12 student and teacher…](https://www.enterprotect.com/resource-center/powerschool-student-teacher-data-breach)
65. [Zero-Click Prompt Injection: EchoLeak, ForcedLeak and Images](https://accuroai.co/blog/zero-click-ai-attacks-echoleak-forcedleak-image-url-exfiltration)
66. [MCP Authorization: OAuth 2.1, PKCE, and Agent Identity](https://aembit.io/blog/mcp-oauth-2-1-pkce-and-the-future-of-ai-authorization/)
67. [Diving Into the MCP Authorization Specification](https://www.descope.com/blog/post/mcp-auth-spec)
68. [AI Agent Identity & Authorization: OAuth, Token Exchange, SPIFFE](https://agenticintegrationhub.com/articles/agent-identity-authorization)
69. [Shadow AI Is in 43% of Breaches Now: IBM 2026 Report](https://zvi-melkman.medium.com/shadow-ai-incidents-doubled-in-a-year-companies-responded-by-approving-less-f63afd1ac01f)
70. [IBM’s Cost of a Data Breach Report 2026: AI Is Now the Attacker and the Target](https://www.varonis.com/blog/ibm-cost-of-a-data-breach-report-2026)
71. [Varonis Systems](https://en.wikipedia.org/wiki/Varonis_Systems)
72. [AI Security Companies: 12 Best Ranked, With Owners (2026)](https://topaicybersecuritycompanies.com/ai-security-companies/)
73. [Research Memo — Application-Layer Encryption at the Data-Access Layer · Fieldseal](https://fieldseal.dev/docs/research-memo/)
74. [Cyber Insurance Requirements Underwriters Check in 2026 (and Where a Pentest Fits)](https://codeant.ai/blogs/cyber-insurance-requirements)
75. [Cyber Insurance Requirements: What Insurers are asking for](https://www.syntechgroup.com/cyber-insurance-requirements/)
76. [PCI DSS Version 4.0 New Requirements](https://www.bdo.com/getmedia/7a423c2a-ec5d-45c1-b2d0-8a5030d0fa80/ASSR-ASP-PCI-4-0-New-Requirements.pdf)
77. [PAYMENT CARD INDUSTRY DATA SECURITY STANDARD (PCI DSS) V4.0 PCI DSS Version 4.0](https://www.bdo.com/getContentAsset/7a423c2a-ec5d-45c1-b2d0-8a5030d0fa80/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/ASSR-ASP-PCI-4-0-New-Requirements?language=en)
78. [PCI DSS Requirement 3 Explained](https://cybersigmacs.com/pci-dss-requirement-3/)
79. [Data Masking for PCI DSS 4.0: Techniques and Trade-offs for Cardholder Data — AdaptivMapr](https://adaptivmapr.com/blog/data-masking-for-pci-dss-4-0-techniques-and-trade-offs-for-cardholder-data)
80. [PCI DSS And EMVCo: Cryptography And Quantum Readiness](https://cipherstance.com/knowledge/regulations-by-region/pci-dss-and-the-card-schemes-on-cryptography/)
81. [PCI DSS v4.0.1 Future-Dated Requirements](https://secureminds.pro/pci-dss-v4-0-1-future-dated-requirements/)
82. [Regulation - 2022/2554 - EN - DORA - EUR-Lex](https://eur-lex.europa.eu/legal-content/ENG/ALL/?uri=CELEX%3A32022R2554)
83. [Digital Operational Resilience Act](https://en.wikipedia.org/wiki/Digital_Operational_Resilience_Act)
84. [11 Third-Party Risk Regulations: Finance, Pharma & Defense](https://www.certa.ai/blog/11-third-party-risk-regulations-across-finance-life-sciences-defense)
85. [Publications Office](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX%3A32022R2554)
86. [SEC Cybersecurity Incident Disclosure Statistics 2026](https://www.stingrai.io/blog/sec-cybersecurity-incident-disclosure-statistics-2026)
87. [Item 1.05 filings tracker: every Form 8-K cybersecurity disclosure on EDGAR](https://www.cisonews.net/filings)
88. [SEC Dismisses Remainder of SolarWinds Case](https://www.hunton.com/privacy-and-cybersecurity-law-blog/sec-dismisses-remainder-of-solarwinds-case)
89. [SEC Voluntarily Dismisses SolarWinds Litigation](https://www.insideprivacy.com/cybersecurity-2/sec-voluntarily-dismisses-solarwinds-litigation/)
90. [Cyera raises \$600 mn at \$12 bn AI security valuation](https://beinsure.com/news/cyera-raises-600mn/)
91. [Snowflake Customer Data Theft Campaign — 165+ Organizations Compromised](https://uinat.com/breaches/snowflake-customer-data-theft-2024/)
92. [Varonis vs Cyera vs BigID: 4.8★ DSPM Winner \[2026\]](https://tech-insider.org/varonis-vs-cyera-vs-bigid-dspm-2026/)
93. [AI Security Guide 2026: Securing Agents, Not Just Models](https://wetheflywheel.com/en/guides/ai-security-2026/)
94. [Securing AI’s M&A Feeding Frenzy Is On](https://www.forrester.com/blogs/securing-ais-ma-feeding-frenzy-is-on/)
95. [AI in the Security Stack 2026: What Vendors Actually Ship](https://cisomarketplace.com/blog/ai-in-the-security-stack-2026/)
96. [\$3.6 Billion in Crunchbase funding, \$96 Billion in M&A, and 10 Agentic AI security startups Reshaping 2026](https://softwarestrategiesblog.com/2026/03/28/agentic-ai-security-startups-funding-mna-rsac-2026/)
97. [Cyera revenue, valuation & funding](https://sacra.com/c/cyera/)
