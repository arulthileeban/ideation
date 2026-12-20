# The customs pre-entry gate does not survive vetting: licensed incumbents already audit entries before filing, the checks are either rules or knowledge a small model lacks, and penalties are too rare to fund a new gate

- **Space:** Physical AI (scope fit assessed in this report: it does not fit)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: do not add (opinion).** The idea fails the judgment test and the payer test, and it sits outside both active spaces. Pursuing it would need a new `DECISIONS.md` scope entry under D-002.
- **The decision is already made by incumbents with broker licences and data.** Flexport says its "AI audits every entry before it reaches CBP". Amari AI sells document extraction and checking to more than 30 brokers. Descartes embeds document agents in its broker software. At least six seed-stage companies sell classification and entry audit [K09–K17].
- **Kev is the wrong tool for each of the four checks.** Document mismatch is extraction plus a deterministic comparison. Vague descriptions are already auto-rejected by CBP's own system. Forced-labour screening and HTS review need world knowledge and rulings retrieval: a fine-tuned 70B model reaches only 40% at ten digits, and Kev-9B scores 0.59 on a knowledge benchmark where the reference model scores 0.84 [K18–K23].
- **The penalty pain is thin.** CBP issued 2,949 trade penalties in FY2026 against about 36 million formal entry summaries, and estimates 13,415 CF-28 responses a year. A broker's own penalty is capped at US$30,000, and the case Gemini cites as "upheld" was lost by the government [K01–K08].
- **"Must run locally" is not shown.** Brokers already use cloud AI vendors. No source shows a broker or importer banning hosted models. The "reasonable care" duty sits on the importer and says nothing about reproducible model weights [K05, K24–K27].

## Question

Does a fine-tuned Kev decision model that checks each customs entry packet before filing (vague descriptions, cross-document mismatches, forced-labour or dangerous-goods risk, lines needing HTS review) have a paying buyer, a gap against incumbents and a workable route to labels? Does it pass the three tests from earlier vetting: judgment, inputs and payer?

The idea is opportunity 3 in the [Gemini Deep Research output](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md), which is unverified. Queries, raw findings and source-reading limits are in the [working notes](../sources/2026-12-20-vet-customs-pre-entry-gate-notes/notes.md). This is desk research only. No brokers, importers or vendors were contacted.

## Findings

### 1. Scope: this is not Physical AI

- D-002 keeps two spaces active: Physical AI and AI-based security for applications. D-003 defines Physical AI as products that perceive, interpret or act on the physical world ([DECISIONS.md](../../../DECISIONS.md)).
- A customs paperwork check reads text documents. It senses nothing and acts on nothing physical. It is not application security either.
- **Opinion:** the idea fits neither active space. Working on it would need a new decision that reopens the search under D-002's revisit trigger. The report sits in this folder only because the Kev research is filed here.

### 2. Incumbents already run the gate

| Company | What it ships today | Buyer | Evidence |
|---|---|---|---|
| Flexport | "Every entry runs through a 100+ point compliance audit"; "Our AI audits every entry before it reaches CBP, and licensed brokers handle what it flags". A second agent audits past entries filed by any broker. | Its own brokerage clients | K09 |
| Amari AI | Software for customs brokers that extracts and checks data from commercial invoices, bills of lading, packing lists and arrival notices; more than 30 broker customers; US$4.5M seed | Brokers | K10, K11 |
| Descartes | AI document agents embedded in its customs and transport applications; reads invoices, bills of lading and packing lists to prepare entries (snippet only) | Brokers and forwarders already on Descartes | K12 |
| Gaia Dynamics | Classification, tariff audits and compliance monitoring; publishes entry-discrepancy research | Brokers, consultants, importers | K13 |
| Trava, Tarifflo, Passage, Alchemize, MarkIt, DocUnlock | Classification, entry audit, document reading, AI-native brokerage; Y Combinator batches 2024–2026 | Importers and brokers | K14, K15 |
| VAO Labs | "AI-powered pre- and post-customs entry audit" on SAP GTS that cross-checks trade documents (snippet only) | Large importers on SAP | K16 |
| CustomsCity, Zonos, Thomson Reuters | AI classification and document products next to filing software; Zonos Greenlight "catches mislabeled HS codes, false origins, undervalued goods, and restricted shipments" | Brokers, carriers, importers | K17 |
| Sayari, Descartes, Exiger and others | UFLPA entity-list and supply-chain screening (snippets only) | Importers | K22 |

- Gemini's incumbent check said cross-document discrepancy judgment "remains largely manual". The vendor pages above contradict that. None publishes a catch rate, so how well they do it is unknown [K09–K17].
- **Licence barrier.** CBP ruling HQ H350722 (16 January 2026) held that an unlicensed company conducts customs business when it builds an OCR tool "that identifies what data will appear on an entry" or gives HTSUS suggestions beyond six digits for goods that will be entered. It adds that "a tool does not constitute a 'person'" and the decision "must be made by a duly licensed customs broker" [K24].
  - A gate that only flags lines for a broker to review may fall outside that holding (opinion; the ruling does not address it). The brokers' association has asked CBP to confirm brokers may use third-party automation tools, so the point is open [K25].
  - Incumbents that are brokers (Flexport, Alchemize, Tarifflo) do not have this problem.

### 3. The four checks, tested against "judgment a rule cannot make"

| Check | What it needs | Fit for a 4B text-only model |
|---|---|---|
| Invoice, packing list and bill of lading disagree | Read PDFs and scans, extract quantities, weights, values and parties, then compare | Poor. The comparison is arithmetic and string matching. Kev takes text only, so a separate reader must run first, and the reader is where errors arise [K19, K21] |
| Description too vague | A list of unacceptable terms plus product context | Poor. CBP's ACE system has auto-rejected manifest and cargo-release filings with insufficient cargo descriptions since 27 September 2025, so filers already get a deterministic answer from the authority itself [K18] |
| UFLPA or dangerous-goods risk | Entity lists, supplier ownership and sub-tier trade data, dangerous-goods tables | Poor. This is lookup and outside knowledge. Kev's knowledge "depend[s] mostly on the base model" [K21, K22] |
| Line needs HTS review | Tariff schedule, notes and rulings | Poor. On 18,731 CBP rulings, a fine-tuned LLaMA-3.3-70B reached 40% at ten digits; GPT-5-Thinking reached 25% (snippet of paper results) [K20] |

- Entry packets are long. Kev-0.8B, 4B and 9B are validated to 8,192 tokens; at 16k a drop cannot be ruled out and at 32k they are "measurably less accurate" [K21].
- ACE also validates duty arithmetic on filed lines. A check for lines with up to 32 HTS codes was scheduled for 17 February 2026 (snippet only) [K18].
- **Opinion:** nothing in the packet check needs a calibrated yes/no model more than it needs a document reader, a rules engine and retrieval. Incumbents can add a confidence score with a hosted model.

### 4. Pain: errors are common, penalties are rare

| Measure | FY2024 | FY2025 | FY2026 | Evidence |
|---|---|---|---|---|
| Entry summaries | 38.4M | 50.1M | 112.3M | K01 |
| of which informal | 5.2M | 15.4M | 76.3M | K01 |
| Duties, taxes and fees collected | US$88.1B | US$216.7B | US$333.7B | K01 |
| Trade penalties issued | 2,204 | 2,432 | 2,949 | K02 |
| Trade liquidated-damage actions | 22,399 | 53,052 | 62,276 | K02 |
| Collected from penalties and liquidated damages | US$26.2M | US$46.0M | US$105.1M | K02 |
| Collected from audits | US$117.7M | US$235.5M | US$276.1M | K02 |

- **Estimates (mine):**
  - FY2026 had about 36.0 million entry summaries that were not informal. Penalties ran at about 1 per 12,200 of them. "Trade penalties" covers more than entry errors, so the true rate for this idea's errors is lower.
  - Average collected per penalty or liquidated-damage action was about US$1,600.
  - CBP's burden estimate of 13,415 CF-28 responses a year is about 1 per 2,700 formal entry summaries [K03].
- No CF-29 count is published [K03].
- **Broker exposure is small.** The broker statute caps a monetary penalty at US$30,000 "in total for a violation or violations" [K06]. In the UPS case Gemini cites, the government sought US$75,000 and the court entered judgment for UPS [K07].
- **The importer carries the duty-loss risk.** Mitigation bands of 0.5–8 times the duty loss apply to § 1592 cases, and "reasonable care" is the importer of record's duty [K04, K05].
- **The real pain is tariff complexity.** Duties collected rose 3.8 times in two years. Gaia reports discrepancies in 30.1% of simple entry summaries, and Flexport cites an industry error rate of "30% or more" on one filing type. Both are vendor claims [K09, K13].
  - This pain is duty calculation and tariff stacking. It is rule-heavy and is exactly what the incumbents above sell.

### 5. Hosted versus local

- No source shows a broker or importer forbidding hosted language models for entry data [K27].
- Brokers already buy cloud AI. Amari says it uses off-the-shelf models, anonymises data, and lets customers opt out of training; a 125-year-old brokerage is a named customer [K10]. Thomson Reuters states that "customer data does not feed back into model training" [K17].
- The one legal hook is 19 CFR 111.24: a broker may not disclose client records to others without the client's written authorisation [K24]. A model hosted inside the broker avoids that disclosure. Vendors meet it today with consent and contract terms.
- Surveys say security concerns slow AI adoption among trade teams, and one agent platform markets on-premise deployment to brokers (snippets only) [K27].
- **Opinion:** local hosting is a preference some buyers hold, not a requirement that excludes incumbents.
- **"Pinned weights as a reasonable-care record" is unsupported.** Section 1484 names no record or software standard [K05]. CBP's ruling cares about who decides, not which model [K24]. Thomson Reuters sells source citations as the audit trail [K17].

### 6. Labels are not available to a third party

- CF-28 and CF-29 notices go to the importer or its agent. They are not published [K03].
- At about 13,400 CF-28s a year across the whole country, one mid-sized broker would hold tens to low hundreds, across many causes (estimate, mine). Kev's own guidance says 400 records gave a gain "inside the noise" and shows a real gain at 5,219 [K21].
- Brokers cannot hand client records to an outside party without written client consent [K24].
- Public CROSS rulings give classification labels, but only for the HTS task, where large models already struggle [K20].
- Incumbents hold the data. Amari is training on "more than one million documents" from shipments it helped clear [K10].

### 7. Market size

- 13,952 active individual licensed brokers (CBP, 2023) [K08]. The number of brokerage firms was not found.
- Filing software is cheap. CustomsCity charges US$0.20–2.45 per entry transaction [K26].
- **Estimate (mine):** a gate priced at US$0.10–0.50 per formal entry summary across all 36 million would be a pool of US$3.6–18M a year, before any share is won. Including informal entries triples the count, but those are low-value shipments with the least to lose per entry.

### 8. Scorecard

Assessments follow [FRAMEWORK.md](../../../FRAMEWORK.md). Scores are not summed.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | 3 — entry errors and workload are real and rising; the penalty and CF-28 pain the idea is built on is rare | K01–K03, K09, K13 | Medium: CBP counts are primary; error rates are vendor claims |
| Buyer and budget | 3 — brokers buy software and at least 30 already bought AI document checking; per-entry prices are low | K10, K26 | Low: one vendor's customer count; no firm count or spend data |
| Product advantage | 1 — incumbents ship the gate; each check is a rule or needs knowledge Kev lacks | K09–K23 | Medium: vendor claims are untested, but several independent vendors make them |
| Acquisition and distribution | 2 — AI is being embedded in the filing software brokers already use; a new entrant needs integration and, for most value, a licence | K12, K17, K24 | Low: desk research; no broker asked |
| Economics | U — only a price anchor from filing software | K26 | — |
| Feasibility and delivery | 2 — text-only input, 8k validated context, weak knowledge, no label route, open licensing question | K20, K21, K24 | Medium: model limits are from the author's own README; no test run |
| Repeat demand and expansion | U — no usage or renewal data | — | — |
| Founder advantage | U | — | — |

### 9. Critical risk

**There is no gap for a decision model.** Each check is either deterministic (and CBP's own system now enforces part of it) or needs knowledge and retrieval that a 4B model lacks, and licensed incumbents with millions of documents already run pre-filing audits.

### 10. Next test, if the owner wants one before closing

- **Method:** ask 10 licensed brokers at firms filing at least 5,000 entries a year two questions about the last 12 months.
  1. Did a CF-28, CF-29, penalty or rejection trace to a document mismatch or description problem that your current tools missed, and what did it cost?
  2. Does any client contract or internal policy forbid sending entry documents to a hosted AI service?
- **Pass (set in advance):** at least 4 of 10 name a specific miss costing US$5,000 or more, and at least 3 of 10 report a ban on hosted AI.
- **Kill:** 1 or fewer on either question.
- **Cost limit:** two weeks, no build.
- Only after a pass: compare fine-tuned Kev-4B against an extract-and-compare script on real packets, as Gemini proposed.

### 11. Recommendation (opinion; the owner decides)

- **Do not add to [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md).** It repeats the failure of the six earlier Kev ideas: an incumbent already owns the decision.
- **No reshape is recommended.** The only edge found is self-hosting inside a broker to avoid the § 111.24 disclosure, and no buyer evidence supports it.
- **Scope decision:** needed only if the owner overrules this and wants to continue. The idea is outside D-002's active spaces, so it would need a new `DECISIONS.md` entry. None is proposed.

### 12. Check of Gemini's claims

| Gemini claim | Result |
|---|---|
| Mitigation bands of 0.5–2×, 2.5–4× and 5–8× the duty loss under 19 CFR Part 171 App. B | **Confirmed** [K04] |
| Brokers face § 1641 liability, "e.g., $75,000 upheld in U.S. v. UPS Customhouse Brokerage" | **Corrected.** The court entered judgment for UPS in 2010; the statutory cap is US$30,000 [K06, K07] |
| Pinned weights give a reproducible "reasonable care" record under § 1484 | **Unsupported.** The section puts reasonable care on the importer of record and sets no record or software standard [K05] |
| Cross-document discrepancy judgment "remains largely manual" | **Contradicted** by vendor pages [K09–K16] |
| CF-28, CF-29 and corrected entries are a label source | **Corrected.** They are private, low in volume and restricted by broker confidentiality [K03, K24] |
| UFLPA Entity List grew by 43 to 187 in September 2026 | **Date differs.** A law-firm summary dates the CBP announcement 3 August 2026 (snippet only) [K22] |
| 3,138 shipments stopped in FY2026 Q1–Q3 | **Not checked.** CBP's full-year FY2026 figure is 4,079 shipments stopped for forced labour [K02] |
| Kev limits: 8k validated context, weak knowledge and date maths, about US$1 fine-tune | **Confirmed** against the README. The exact Kev-4B MMLU-Pro figure (0.565) was not seen; the README gives Kev-9B 0.59 [K21] |
| Recordkeeping penalties, EU ENS EUR 2,500 penalty, exam-trigger shares | **Not checked** |

## Evidence

All sources checked 2026-12-20. "Fetched" means the page or PDF text was retrieved in this run; web pages were read through a summarising tool. "Snippet only" means the claim rests on a search-result summary.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| K01. Total entry summaries were 38,362,713 (FY24), 50,084,153 (FY25) and 112,262,124 (FY26); informal 5,164,046, 15,404,788 and 76,296,704; duties, taxes and fees US$88.1B, US$216.7B and US$333.7B | [CBP Trade Statistics](https://www.cbp.gov/newsroom/stats/trade) | Page updated 2026-12-18 / 2026-12-20 | Primary; fetched; CBP notes these are not official Census statistics |
| K02. Trade penalties issued: 2,204, 2,432, 2,949; liquidated damages: 22,399, 53,052, 62,276; collected US$26.2M, US$46.0M, US$105.1M; audits collected US$117.7M, US$235.5M, US$276.1M; shipments stopped for forced labour 4,850, 7,325, 4,079 | [CBP Trade Statistics](https://www.cbp.gov/newsroom/stats/trade); [Sandler, Travis & Rosenberg](https://www.strtrade.com/trade-news-resources/str-trade-report/december/customs-enforcement-measures-saw-big-jumps-in-fy-2026) | 2026-12-18 and 2026-12-17 / 2026-12-20 | Primary plus law-firm summary; fetched; "trade penalties" is not limited to § 1592 or entry errors; CBP footnote dates FY25–26 rows "as of July 27, 2026" |
| K03. CBP estimates 13,415 CF-28 responses a year at 2 hours each; the form goes to "importers, exporters, producers, or their agents"; no CF-29 count found | [Federal Register Doc. 2026-09221](https://public-inspection.federalregister.gov/2026-09221.pdf) | 2026-05-08 / 2026-12-20 | Primary; PDF read; a paperwork burden estimate, not an issuance count |
| K04. Penalty mitigation for duty-loss violations: negligence 0.5–2×, gross negligence 2.5–4×, fraud 5–8× the loss of duty | [19 CFR Part 171 App. B (Cornell LII)](https://www.law.cornell.edu/cfr/text/19/appendix-B_to_part_171) | Undated / 2026-12-20 | Regulation text via LII copy; fetched; eCFR itself blocked the fetch |
| K05. The importer of record, "using reasonable care", makes and completes entry; the section does not mention records, software or brokers by name | [19 U.S.C. § 1484 (Cornell LII)](https://www.law.cornell.edu/uscode/text/19/1484) | Undated / 2026-12-20 | Statute text; fetched |
| K06. A broker's monetary penalty is "not to exceed $30,000 in total for a violation or violations"; unlicensed customs business is up to US$10,000 per transaction | [19 U.S.C. § 1641 (Cornell LII)](https://www.law.cornell.edu/uscode/text/19/1641) | Undated / 2026-12-20 | Statute text; fetched |
| K07. The government sought US$75,000 from UPS for failing to exercise responsible supervision; on remand "the Court will enter judgment for Defendant" | [United States v. UPS Customhouse Brokerage, Slip Op. 10-11](https://www.cit.uscourts.gov/sites/cit/files/10-11.pdf) | 2010-01-28 / 2026-12-20 | Primary court opinion; PDF read; later appeal history not checked |
| K08. "13,952 active individual brokers" | [88 FR 41224, Continuing Education for Licensed Customs Brokers](https://www.govinfo.gov/content/pkg/FR-2023-06-23/pdf/2023-12921.pdf) | 2023-06-23 / 2026-12-20 | Primary; PDF read; three years old; individuals, not firms |
| K09. Flexport: "Our AI audits every entry before it reaches CBP, and licensed brokers handle what it flags"; "100+ point compliance audit"; "files at 99.8% accuracy"; cites industry error "30% or more" on CAPE/IEEPA filings; "Audit Your Customs Broker" agent reviews past entries | [Flexport customs](https://www.flexport.com/solutions/simplify-customs/); [Winter 2026 release](https://www.flexport.com/technology/product-release/winter-2026/) | Undated; 2026-02 / 2026-12-20 | Vendor claims; fetched; checks not listed; no method for accuracy figures |
| K10. Amari AI sells AI software to customs brokers; "more than 30 customers" including GHY International; US$4.5M seed from First Round and Pear; uses off-the-shelf models now; own models "trained on more than one million documents"; anonymises data; some customers opt out of training | [TechCrunch](https://techcrunch.com/2026/02/19/this-former-big-tech-engineers-are-using-ai-to-navigate-trumps-trade-chaos/) | 2026-02-19 / 2026-12-20 | Press interview; fetched; company statements |
| K11. Amari's technology extracts and checks data from commercial invoices, bills of lading, packing lists and arrival notices | [NCBFAA exhibitor listing](https://ncbfaa.org/membership-benefits/conferences-events/ncbfaa-annual-conference-2026/exhibitors/current-exhibitors-and-floorplan/amari-ai) | 2026 / 2026-12-20 | Snippet only; vendor-written listing |
| K12. Descartes launched AI "Image Document Management" in August 2026, embedded in its customs and transport applications, reading invoices, bills of lading and packing lists to prepare entries | [AJOT](https://www.ajot.com/news/descartes-introduces-ai-powered-image-document-management) | 2026-08 / 2026-12-20 | Snippet only (page returned 403); press release |
| K13. Gaia Dynamics sells classification, tariff audits and compliance monitoring to brokers, consultants and importers; its report says 30.1% of simple entry summaries had discrepancies across 300,000+ line items | [Gaia Dynamics](https://www.gaiadynamics.ai/); [press release](https://markets.chroniclejournal.com/chroniclejournal/article/prunderground-2026-4-21-data-report-gaia-dynamics-finds-30-discrepancy-rate-as-us-customs-and-border-protection-increases-scrutiny) | Undated; 2026-04-21 / 2026-12-20 | Vendor site and vendor research; fetched; "discrepancy" not defined; sample not representative |
| K14. Trava (YC W25) "continuously reviews 100% of their customs entries and product catalog" and offers an HTS copilot; team size 1 | [Y Combinator: Trava](https://www.ycombinator.com/companies/trava) | Undated / 2026-12-20 | Company profile; fetched |
| K15. Alchemize (YC Spring 2026) is "Building AI Native Customs Brokerages"; MarkIt (YC F25) lists document OCR for bills of lading, invoices and packing lists plus classification; Tarifflo, Passage and DocUnlock sell classification, filing or document reading | [YC: Alchemize](https://www.ycombinator.com/companies/alchemize); [YC: MarkIt](https://www.ycombinator.com/companies/markit); [TechCrunch on DocUnlock](https://techcrunch.com/2025/02/25/docunlock-wants-to-solve-a-customs-bottleneck/) | 2025–2026 / 2026-12-20 | Alchemize and MarkIt fetched; Tarifflo, Passage and DocUnlock snippet only |
| K16. VAO Labs sells an "AI-powered pre- and post-customs entry audit integrated with SAP GTS" that cross-checks invoices, packing lists, bills of lading and certificates of origin | [SAP partner page](https://www.sap.com/uk/products/financial-management/partners/vao-labs-corporation-vao-customs-clearance-ai.html) | Undated / 2026-12-20 | Snippet only (page returned 403); vendor marketing |
| K17. CustomsCity lists CustomsAI HTS Classification, Duty Calculation and Docs; Zonos Greenlight "catches mislabeled HS codes, false origins, undervalued goods, and restricted shipments"; Thomson Reuters: "Customer data does not feed back into model training" and "That citation chain is an audit trail" | [CustomsCity](https://customscity.com/abi-pricing/); [Zonos AI](https://zonos.com/ai); [Thomson Reuters](https://tax.thomsonreuters.com/blog/ai-and-reasonable-care-in-trade-compliance-what-professionals-actually-need/) | Undated; undated; 2026-07-24 / 2026-12-20 | Vendor pages; fetched; no accuracy data |
| K18. ACE auto-rejects manifest and cargo-release filings with insufficient cargo descriptions (error code 548), production date 2025-09-27; ACE duty-mismatch validation for lines with up to 32 HTS codes scheduled 2026-02-17 | [GHY International](https://www.ghy.com/trade-compliance/cbp-ace-update-incomplete-cargo-manifests/); [CBP CSMS bulletin](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/409bcf4) | 2025-08-26; 2026 / 2026-12-20 | Broker advisory fetched; CSMS item snippet only; rejection covers manifest and cargo release, not entry summary |
| K19. Kev takes text input only; answers are yes/no, choice or score | [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md) | Undated / 2026-12-20 | Author's README; fetched |
| K20. ATLAS: on 18,731 CROSS rulings, fine-tuned LLaMA-3.3-70B scores 40% at ten digits and 57.5% at six; GPT-5-Thinking 25%; Gemini-2.5-Pro-Thinking 13.5% | [arXiv 2509.18400](https://arxiv.org/abs/2509.18400) | 2025-09 / 2026-12-20 | Snippet only; research paper; test set of 200 |
| K21. Kev-0.8B, 4B and 9B are validated to 8,192 tokens; at 32k "measurably less accurate than at 8k"; MMLU-Pro Kev-9B 0.59 against 0.84; "Kev can't subtract dates reliably"; knowledge depends mostly on the base model; a 4B fine-tune costs "about $1 on an H100"; 400 records gave a gain "inside the noise"; 5,219 labels moved accuracy from 0.804 to 0.904 | [Kev README](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md) | Undated / 2026-12-20 | Author's README; fetched; self-reported; README also lists a 51 GB Kev-27B not in the idea |
| K22. UFLPA screening is sold by Sayari, Descartes, Exiger and IntegrityNext using entity lists, registries and trade-flow data; CBP announced 43 additions to the UFLPA Entity List on 2026-08-03, total 187 | [Sayari](https://sayari.com/lp-uflpa-compliance/); [Descartes](https://www.descartes.com/resources/knowledge-center/addressing-forced-labor-risk-trade-compliance-software); [Gaia blog](https://www.gaiadynamics.ai/blog/forced-labor-compliance-beyond-uflpa---designing-a-program-for-the-section-301-era) | Undated; 2026-07-20 / 2026-12-20 | Snippet only; vendor marketing; entity-list date from a search summary |
| K23. Opinion: document comparison is deterministic and the other checks need lookup or retrieval | This report | 2026-12-20 | Opinion; no model test run |
| K24. HQ H350722: an unlicensed company conducts customs business by "developing an OCR tool that identifies what data will appear on an entry" and by "deriving HTSUS subheading suggestions beyond the six-digit level ... if the merchandise being classified will be entered"; "A tool does not constitute a 'person'"; under 19 CFR 111.24 a broker "must not disclose" client records without written authorisation | [CBP ruling HQ H350722](https://rulings.cbp.gov/api/getdoc/hq/2026/H350722.pdf) | 2026-01-16 / 2026-12-20 | Primary; PDF read in full; internal advice on one unlicensed foreign platform; does not address flag-only tools |
| K25. NCBFAA calls AI a "natural evolution" and asks CBP for guidance, including confirming brokers can use third-party automation tools | [NCBFAA](https://ncbfaa.org/news-advocacy/ncbfaa-in-the-news/2026/05/29/ncbfaa-says-ai-a-'natural-evolution-'-brokers-should-maintain-central-role) | 2026-05-29 / 2026-12-20 | News summary of a white paper; fetched; white paper itself not read |
| K26. CustomsCity ABI filing costs US$49 a month for 20 transactions (US$2.45 each) down to US$1,999 for 10,000 (US$0.20 each) | [CustomsCity ABI pricing](https://customscity.com/abi-pricing/) | Undated / 2026-12-20 | Vendor price list; fetched; one low-cost vendor; enterprise suites publish no prices |
| K27. No source found in which a broker or importer forbids hosted AI for entry data; an Altana/AAEI survey says AI use is held back by security concerns; a Magaya/Adelante survey of 125 forwarders and brokers found 2% had adopted AI across operations; StackAI markets on-premise deployment | [Supply & Demand Chain Executive](https://www.sdcexec.com/sourcing-procurement/procurement-software/news/22975091/altana-the-state-of-enterprise-trade-report-unveils-gap-in-workload-vs-regulatory-compliance); [Inside Logistics](https://www.insidelogistics.ca/artificial-intelligence-ai/global-forwarders-and-brokers-turn-to-ai-amid-trade-volatility-study-finds/) | 2026 / 2026-12-20 | Snippet only; absence of evidence from 21 searches is not proof of absence |

## Implications

- Seven Kev ideas have now failed on the same point. A typed, calibrated answer is easy for an incumbent to add; it is not a product on its own (opinion).
- If the owner still wants a Kev-shaped idea, the filter should start from a buyer who cannot legally or contractually use a hosted model and who holds thousands of labelled past decisions. Customs brokers meet neither condition on the evidence here.
- The tariff surge is real: entries nearly tripled and duties rose 3.8 times in two years. It is funding many customs AI companies, but that market belongs to a different space and needs a licence to serve well.

## Open questions

- Do incumbents' pre-filing audits actually catch cross-document mismatches, and at what false-alarm rate? No vendor publishes this.
- How many US brokerage firms are there, and what do they spend on software per entry?
- Would CBP treat a flag-only gate sold by an unlicensed vendor as customs business?
- What share of CF-28s stems from document errors rather than valuation, origin or preference claims?
