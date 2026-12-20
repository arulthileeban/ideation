# Round 1 — Data that cannot leave, and queues that keep growing

- **Date:** 2026-12-20
- **Lens:** judgment decisions stuck in backlogs or skipped, where records cannot go to a cloud AI service.
- **Method:** 30 candidates brainstormed from prior knowledge, 12 pre-screened with 27 web searches and page fetches on 2026-12-20. Model accuracy ignored, per brief.
- **Source marking:** `[S]` = seen only as a search-result summary; `[F]` = page fetched and read through a summariser. Nothing here was read in full by a human.
- **Status:** working notes, not a report. All shortlist calls are the user's.

## Headline

1. **The lens is thin.** Only three candidates survive, all in classified release review, and all carry serious doubts. All three are tagged `outside`.
2. **"Cannot leave" is mostly false in 2026.** Azure OpenAI is authorised at IL6 and Top Secret; CJIS, HIPAA, FTI and ITAR data all have compliant hosted paths; Starlink has eroded "offline" for ships, rigs and mines. The constraint still holds for compartmented (SAP/SCI) enclaves, standalone systems, coalition networks and inside cross-domain guards.
3. **Government is building the obvious ones itself.** The Pentagon adopted ACME (AI classification and declassification) in October 2026; State has run machine-assisted declassification since 2022; two SBIR topics fund declassification tools.
4. **Two near-misses have strong problems but fail the lens** (a hosted LLM with a BAA or government terms would serve): sensitive-note segmentation before health record exchange, and guardianship accounting review. They are listed as picks 4 and 5 with that failure stated.

## 1. Brainstorm (30 candidates)

Cloud-rule column: **Strong** = no hosted path exists for the typical buyer; **Partial** = holds for some enclaves only; **Weak** = a compliant hosted LLM exists. Volumes without a source are my estimates from memory and are unverified.

| # | Candidate | Buyer | Typed decision | Volume / backlog | Who decides today | Rule stopping cloud | Inputs and owner | Tag |
|---|---|---|---|---|---|---|---|---|
| 1 | Foreign disclosure precedent pre-screen | Military department foreign disclosure offices, DTSA | Covered by existing delegated authority / needs exception / abstain | ~7,000 FMS cases a year; Navy short 126 staff [E5] | Foreign disclosure officers | Partial: classified, some compartmented; IL6 cloud exists [E3] | Request, prior decisions, policy; DoD-owned, in separate databases | outside |
| 2 | Cross-domain high-to-low release pre-review | Programme offices and cleared primes running guards | Release / hold for human / abstain, per file | Unquantified; every unstructured file needs a human check in strict setups [E7] | Data transfer agents | Strong inside the guard and on standalone enclaves | File text; owner's high-side network | outside |
| 3 | DOE lab classification review triage | DOE/NNSA lab classification offices | Needs derivative-classifier review: yes / no / abstain | ORNL reviews up 94% since 2021 [E8] | Derivative classifiers | Strong: DOE policy requires classifier consult before any GenAI input [E8] | Draft papers, guides; lab-owned | outside |
| 4 | Derivative classification assist | DoD components | Marking level per paragraph | 4,000+ guides searched by hand [E2] | Authors | Partial | Documents, guides; DoD | outside |
| 5 | Declassification review triage | NARA, DoD, State | Declassify / exempt / refer | DoD 140M-page hardcopy backlog [E1] | Reviewers | Partial | Records; agencies | outside |
| 6 | Prepublication and public-release review | DOPSR, lab release offices | Cleared for release: yes / no / refer | Thousands a year (estimate) | Security reviewers | Weak (IL5) | Manuscripts; authors | outside |
| 7 | Spill detection on unclassified networks | Cleared contractors | Contains classified: yes / no | Unknown | DLP keyword rules | Structural problem: a model trained on classified labels is itself classified | Email, files | outside |
| 8 | Continuous-vetting alert triage | DCSA | Alert adjudicatively relevant: yes / no | Millions enrolled (estimate) | Adjudicators | Weak (IL5) | Alerts; DCSA | outside |
| 9 | Insider-threat monitoring alert triage on classified networks | Agency insider-threat hubs | Escalate / dismiss | High | Analysts | Partial | Activity logs; agency | ai-appsec-adjacent, weak fit |
| 10 | Tactical captured-document triage | Army, SOCOM | Exploit now / send rear / discard | Chronic | Linguists | Strong at the edge | Captured text | outside |
| 11 | Nuclear plant condition-report screening | Nuclear utilities | Condition adverse to quality: yes / no; significance level | 5–10K reports per plant a year (estimate) | Daily screening committee | Partial (on-prem preference) | Reports; utility | physical-ai-adjacent |
| 12 | Nuclear 50.59 applicability screening | Nuclear utilities | Evaluation required: yes / no | Thousands a year per fleet (estimate) | Engineers | Partial | Change packages; utility | physical-ai-adjacent |
| 13 | DOE-site occurrence reportability | DOE site contractors | Reportable under ORPS: yes / no / category | Daily | Facility managers | Partial (CUI/UCNI) | Event logs; contractor | physical-ai-adjacent |
| 14 | Seized-device chat relevance triage | Police digital forensics labs | Thread relevant to offence: yes / no | UK backlog over 20,000 devices [E9] | Examiners | Partial (evidence handling, illegal content) | Extractions; inside Cellebrite/Magnet tools | outside |
| 15 | Wiretap minimisation | Federal and state wire rooms | Pertinent / minimise / privileged | ~2,000 orders a year (estimate) | Monitors | Strong | Audio; intercept vendors | outside |
| 16 | Jail call attorney-privilege flag | Jails | Privileged call: yes / no | Millions of calls | Phone vendor rules | Weak | Audio; Securus, ViaPath | outside |
| 17 | Jail sick-call request triage | Jail health contractors | Urgent: yes / no | Every facility, daily | Nurses; requests go missing [E12] | Weak (HIPAA cloud) | Paper and tablet requests; vendors | outside |
| 18 | PREA report detection in grievances | State corrections | Sexual-abuse allegation: yes / no | Unknown | Grievance clerks | Weak | Grievances; tablet vendors | outside |
| 19 | Court e-filing clerk review | State courts | Accept / reject filing | High | Clerks | Weak | Filings; Tyler and others | outside |
| 20 | Debt-collection default judgment proof check | State courts | Required proof present: yes / no per element | High | Clerks, rarely | Weak | Filings; court | outside |
| 21 | Guardianship annual accounting review | State court administrations | Accounting shows red flags: yes / no / abstain | 36% of Texas county-court cases lacked accounts [E10] | Often nobody | Weak | Filings, bank data; court | outside |
| 22 | Missing-disposition research for gun background checks | FBI NICS, state repositories | Record prohibiting: yes / no / research | 21M records not accessible [E13] | Examiners | Weak (CJIS cloud) | Rap sheets; states | outside |
| 23 | Police report approval | Police agencies | Approve / return for correction | High | Sergeants | Weak (CJIS cloud) | Narratives; RMS vendor | outside |
| 24 | Child-welfare case-note safety flag | State agencies | Note shows unaddressed safety risk: yes / no | High | Supervisors, by sampling | Weak | Notes; state system | outside |
| 25 | Nursing-home complaint priority | State survey agencies | Immediate jeopardy / high / medium / low | Documented backlogs (not re-checked) | Triage nurses | Weak | Complaints; CMS system | outside |
| 26 | Sensitive-service segmentation of clinical notes before exchange | EHR vendors, exchanges, health systems | Note contains protected category: yes / no / abstain | Every exchanged document | Structured-code filters only | Weak (HIPAA cloud) | Notes; EHR vendor | outside |
| 27 | Adolescent confidential-note flag before proxy portal release | Children's hospitals | Contains confidential content: yes / no | 21–22% of notes [E11] | Nobody; auto-released | Weak | Notes; EHR vendor | outside |
| 28 | Aviation safety report screening | NASA ASRS, airline review committees | Category and processing tier | Over 10,000 reports a month [E14] | Two analysts per report | Weak | Narratives; NASA | physical-ai-adjacent |
| 29 | GxP audit-trail review by exception | Pharma QC labs | Entry needs investigation: yes / no | Every batch | QA, by sampling | Weak (validated cloud) | Logs; locked in Empower, Chromeleon | outside |
| 30 | State tax correspondence triage under FTI rules | State revenue agencies | Route / priority | High | Clerks | Weak to partial [E15] | Letters; tax system vendor | outside |

No candidate earned a clean `physical-ai` or `ai-appsec` tag. Edge-device and offline physical settings mostly turned into perception inputs, rules, or excluded ideas.

## 2. Pre-screen log (12 candidates)

| # | Candidate | Searches | Result | Why |
|---|---|---|---|---|
| 4 | Derivative classification assist | 2 + 2 fetches | **Killed** (bar 1) | ACME, an Air Force-built AI system, was adopted DoD-wide in October 2026 to classify and declassify, digitising 4,000+ guides [E1][E2]. MIT Lincoln Lab published on it in 2025 [E2]. |
| 5 | Declassification review triage | 2 | **Killed** (bar 1) | State's pilot became a programme and cut human review by 80% [E4]; ACME covers DoD; SBIR topics MDA241-005 and AF241-D012 fund tools [E6]. |
| 1 | Foreign disclosure pre-screen | 3 + 1 fetch | **Survives, with doubts** | GAO (June 2026) documents missed deadlines, staff shortfalls and separate databases, and does not mention automation or AI [E5]. ACME coverage of it is not stated [E1][E2]. No vendor found [E6]. |
| 2 | Cross-domain release pre-review | 3 | **Survives, weakly evidenced** | Everfox and Owl sell rule-based content inspection [E7]; no product found that makes the release judgment on unstructured text. Backlog evidence is vendor opinion only. |
| 3 | DOE lab classification review triage | 1 | **Survives, weakly evidenced** | ORNL reviews up 94% since 2021; DOE GenAI policy forces a classifier consult before input [E8]. No tool found. One search only. |
| 11–13 | Nuclear condition-report and 50.59 screening | 1 | **Killed** (bar 1) | Nuclearn sells CAP screening and 50.59 screening; INL MIRACLE and Jensen Hughes DataAdvisr also exist [E16]. |
| 14 | Seized-device chat triage | 1 | **Killed** (bars 1, 3) | Magnet sells AI evidence review; data sits inside Magnet and Cellebrite tools [E9]. Pain is real: over 20,000 devices backlogged in the UK. |
| 29 | GxP audit-trail review | 1 | **Killed** (bars 1, 5) | Zifo launched an AI audit-trail review product in May 2026 [E17]; pharma accepts validated cloud. |
| 21 | Guardianship accounting review | 3 | **Fails lens** (bar 5); kept as near-miss | Court data can use cloud. Nevada's portal already uses AI flags and bank links; Texas is seeking a vendor [E10]. |
| 26–27 | Sensitive-note segmentation | 3 | **Fails lens** (bar 5); kept as near-miss | HIPAA-eligible hosted LLMs exist. No commercial product found; Stanford built its own [E11]. |
| 17 | Jail sick-call triage | 1 | **Killed** (bars 3, 5) | Pain is well documented in death lawsuits [E12], but requests are on paper or in vendor tablets, and HIPAA cloud works. No AI product found. |
| 28 | Aviation safety report screening | 1 | **Killed** (bars 4, 5, 6) | ASRS already categorises 100% of reports with two analysts each; single buyer; cloud allowed [E14]. |
| 22 | Missing-disposition research | 1 | **Killed** (bars 2, 5) | Core problem is records never transmitted (for example 147,000 Los Angeles felony convictions), not judgment [E13]. |
| 9 | Insider-threat alert triage | 1 | **Killed** (bar 1) | Microsoft Purview, Netskope, Gurucul and Exabeam all ship AI triage [E18]. |

Killed without search, from prior knowledge (unverified): 6 and 8 (IL5 hosted LLMs suffice); 7 (classified-model problem); 10 (crowded defence AI field); 15 (tiny market); 16, 18, 19, 23, 24 (incumbent owns the data or the decision); 20, 25 (cloud allowed; inputs in another party's system); 30 (cloud path exists; not confirmed, see E15).

## 3. Top 5

Picks 1–3 pass the lens with doubts. Picks 4–5 **fail the lens** and are included only because the problem and the "not done today" evidence are stronger than anything that passed.

### Pick 1 — Foreign disclosure precedent pre-screen (`outside`)

- **Pitch:** tell a foreign disclosure officer in seconds whether a request is already covered by existing policy and precedent.
- **Buyer:** military department foreign disclosure offices; DTSA leads reform.
- **Typed decision:** covered by delegated authority / needs a policy exception / abstain.
- **Why not done today:** each department and committee keeps its own tracking database; denial reasons may not reach stakeholders; officers rotate every 6 months to 3 years [E5].
- **Evidence (2026-06-26, fetched 2026-12-20):** about 7,000 FMS cases a year get review; over 70% are follow-on cases approved at department level (one official's estimate); six of 10 organisations missed deadlines; the Navy is short 126 full-time staff; the GAO report does not mention automation or AI [E5].
- **Incumbents checked:** ACME (scope does not state foreign disclosure) [E1][E2]; one search for start-ups and SBIR awards found none [E6]. DoD is "exploring a common knowledge system" [E5], which could absorb this.
- **Cloud constraint:** partial. Azure OpenAI holds IL6 and Top Secret authorisations [E3]; the constraint holds for compartmented cases and coalition or field networks.
- **Biggest doubt:** volume is low (thousands, not millions), so a cheap fast model adds little over an IL6-hosted LLM; and the reform programme ended November 2026 with the knowledge system undecided.

### Pick 2 — Cross-domain release pre-review (`outside`)

- **Pitch:** a model inside the guard that clears routine files for high-to-low transfer and sends the rest to a human.
- **Buyer:** programme offices and cleared primes with standalone or compartmented enclaves; channel through guard vendors.
- **Typed decision:** release / hold for human review / abstain, per file.
- **Why not done today:** guards check labels, formats and keyword lists; judgment on unstructured text is left to a human release check [E7].
- **Evidence:** Nexor describes a range from automated transfer to a human check on every file; Everfox's CTO says manual reviews and physical media transfers cannot keep pace; Australian guidance quarantines failed files until a human approves [E7]. All `[S]`.
- **Incumbents checked:** Everfox Data Guard and Policy Engine Guard, Owl XD Air 6 (August 2026) — rule-based inspection; no judgment product found [E7].
- **Cloud constraint:** strong. The check must run inside the boundary device or enclave.
- **Biggest doubt:** no quantified backlog found; and a new filter needs national cross-domain accreditation, which is a multi-year path dominated by two vendors.

### Pick 3 — DOE lab classification review triage (`outside`)

- **Pitch:** sort lab documents into "clearly needs a classifier" and "clearly does not" before the queue.
- **Buyer:** classification offices at DOE and NNSA labs.
- **Typed decision:** needs derivative-classifier review: yes / no / abstain.
- **Why not done today:** DOE policy requires consulting a derivative classifier before any interaction with a GenAI tool when sensitivity is uncertain, so hosted tools cannot do the first pass [E8].
- **Evidence:** classification reviews at ORNL rose 94% since 2021 (FY2027 budget narrative) [E8]. `[S]`.
- **Incumbents checked:** one search; no tool found. ACME is a DoD system [E1].
- **Cloud constraint:** strong on paper.
- **Biggest doubt:** a model trained on classification-guide labels may itself be classified, so it could not run where authors draft. Also only one search was run; in-house lab tools are likely and unchecked.

### Pick 4 — Sensitive-note gate before health record exchange or portal release (`outside`; fails lens)

- **Pitch:** flag free-text notes that contain legally protected categories before they are exchanged or shown to a parent.
- **Buyer:** EHR vendors and exchanges that store California records; children's hospitals.
- **Typed decision:** contains protected category (abortion, gender-affirming care, contraception, adolescent confidential): yes / no / abstain.
- **Why not done today:** filters work on structured codes; a 2023 law-firm analysis said no algorithm reliably classifies sensitive-service information [E11]; notes auto-release under information-blocking rules.
- **Evidence:** California AB 352 enforcement began 2026-01-31; 21–22% of adolescent notes held confidential content in a Stanford study (2023) [E11].
- **Incumbents checked:** two searches found no commercial product; Stanford uses a home-grown model [E11]. Epic's own handling was not found and is the key unknown.
- **Lens failure:** HIPAA-eligible hosted LLMs would do this (bar 5). The case for a small model rests on per-document cost at exchange volume, not on law.
- **Biggest doubt:** the EHR vendor owns the notes and the release point, and can build it.

### Pick 5 — Guardianship accounting red-flag review (`outside`; fails lens)

- **Pitch:** read every guardian's annual accounting and flag the ones a court auditor should open.
- **Buyer:** state court administrations (Texas, Nevada, Minnesota have central programmes).
- **Typed decision:** red flags present: yes / no / abstain.
- **Why not done today:** courts lack staff and accounting skills; Texas found 36% of county-court cases lacked annual accounts in FY2024; Minnesota has a complaint backlog [E10].
- **Evidence:** Texas programme reports FY2024–25; NCSC case study; State Justice Institute write-up [E10].
- **Incumbents checked:** Nevada's portal already flags fraud with AI and live bank links via Plaid; Texas "is pursuing a vendor-based solution" [E10]. No named product vendor found.
- **Lens failure:** court data can use cloud services (bar 5); much of the check is arithmetic and rules once bank data is linked (bar 2).
- **Biggest doubt:** few buyers, small budgets, and Nevada's design makes the judgment a reconciliation rule.

## 4. Evidence

Checked 2026-12-20. `[S]` search summary only; `[F]` fetched through a summariser.

| ID | Claim | Source | Date | Type / limits |
|---|---|---|---|---|
| E1 | ACME is an Air Force-built AI suite; a deputy secretary memo orders a small pilot within six months; RFI cites a ~140M-page hardcopy backlog; cross-domain and foreign disclosure roles not stated | [DefenseScoop](https://defensescoop.com/2026/10/07/pentagon-launches-ai-pilot-program-automated-classification-management/) | 2026-10-07 | Trade press `[F]` |
| E2 | ACME classifies and declassifies, digitises 4,000+ classification guides, received $2.35M; MIT Lincoln Lab 2025 report on AI for derivative classification | [ClearanceJobs](https://news.clearancejobs.com/2026/11/25/not-a-cartoon-pentagons-acme-takes-aim-at-classification-bottlenecks/); [MIT DSpace](https://dspace.mit.edu/handle/1721.1/162628) | 2026-11-25; 2025 | Trade press `[F]`; report `[S]` |
| E3 | Azure OpenAI authorised at IL6 (February 2025) and in the Top Secret cloud; GPT-5.2 announced for Secret and Top Secret clouds (January 2026). Bedrock classified-region status not found | [Microsoft Azure Government blog](https://devblogs.microsoft.com/azuregov/azure-openai-authorization/); [Nextgov](https://www.nextgov.com/acquisition/2025/04/microsofts-azure-openai-authorized-il6-defense-operations/404612/) | 2025-04-16 | Vendor blog, trade press `[S]` |
| E4 | State's machine-assisted declassification pilot (from October 2022) became a programme; human review volume cut 80% | [State AI pilot results](https://transforming-classification.blogs.archives.gov/wp-content/uploads/sites/10/2024/07/State-AI-Pilot-Results-June-24-2024.pdf); [PIDB CY2025 report](https://www.archives.gov/files/declassification/pidb/recommendations/pidb-cy2025-report-to-congress-508.pdf) | 2024-06-24; 2026 | Government `[S]` |
| E5 | Foreign disclosure: ~7,000 FMS cases a year; >70% approved at department level; six of 10 organisations missed deadlines; Navy short 126 staff; separate databases; no mention of AI; 26 of 33 reforms done by May 2026 | [GAO-26-108435](https://files.gao.gov/reports/GAO-26-108435/index.html) | 2026-06-26 | Government audit `[F]`; several figures are officials' estimates |
| E6 | SBIR topics for an AI declassification tool (MDA241-005) and an MDR language tool (AF241-D012); no foreign-disclosure or tearline award found | [HigherGov MDA241-005](https://www.highergov.com/contract-opportunity/artificial-intelligence-declassification-tool-mda241-005-sbir-66656); [HigherGov AF241-D012](https://www.highergov.com/contract-opportunity/mandatory-declassification-review-mdr-natural-la-af241-d012-sbir-b3977) | 2024 | Aggregator `[S]`; absence from one search is weak evidence |
| E7 | Guards range from automated to a human check on every file; Everfox and Owl offer rule-based deep content inspection; Everfox CTO says manual review cannot keep pace; Australian guidance quarantines failed files for human approval | [Nexor](https://www.nexor.com/blog/file-transfers-data-guard); [Everfox Data Guard](https://www.everfox.com/products/cross-domain-solutions/data-guard); [Owl](https://owlcyberdefense.com/ai-cross-domain-solutions/); [GovInfoSecurity](https://www.govinfosecurity.com/how-ai-global-tensions-strain-secure-data-sharing-a-31638); [ASD ISM](https://www.cyber.gov.au/business-government/asds-cyber-security-frameworks/ism/cybersecurity-guidelines/guidelines-for-data-transfers) | 2025–2026 | Vendor pages and guidance `[S]`; no backlog figure |
| E8 | ORNL classification reviews up 94% since 2021; DOE GenAI policy requires consulting a derivative classifier before interacting with a GenAI tool | [DOE SC FY2027 narrative](https://science.osti.gov/-/media/budget/pdf/sc-budget-request-to-congress/2027/FY-2027-Request-Narrative--SS.pdf); [DOE GenAI policy](https://www.energy.gov/documents/doe-p-2031-use-generative-ai) | 2026; 2025 | Government `[S]` |
| E9 | UK backlog of over 20,000 devices; Magnet markets AI evidence review | [Computer Weekly](https://www.computerweekly.com/news/366639212/House-of-Lords-committee-concerned-over-digital-forensics-backlog); [Magnet Forensics](https://www.magnetforensics.com/blog/from-backlogs-to-breakthroughs-ais-role-in-evidence-review/) | 2026 | Trade press, vendor blog `[S]` |
| E10 | Texas: 36% of county-court guardianship cases lacked annual accounts (FY2024), vendor solution being pursued; Nevada portal flags fraud with AI and Plaid bank links; Minnesota complaint backlog | [Texas FY25 programme report](https://txcourts.gov/media/1461836/gafedp-annual-report-fy-25.pdf); [NCSC](https://www.ncsc.org/resources-courts/strengthening-guardianship-monitoring-ai); [State Justice Institute](https://www.sji.gov/nevada-guardianship-portal-supreme-court-of-nevada-administrative-office-of-the-courts); [Minnesota report](https://www.leg.mn.gov/docs/2025/Other/250799.pdf) | 2025–2026 | Government `[S]` |
| E11 | AB 352 enforcement from 2026-01-31; "no algorithm" for classifying sensitive-service data (2023); 21–22% of adolescent notes contain confidential content; Stanford uses a home-grown model | [Troutman](https://www.troutman.com/insights/new-california-law-imposes-significant-data-management-requirements-for-sensitive-health-data/); [McDermott](https://mwe.com/?p=258380); [Applied Clinical Informatics](https://www.thieme-connect.com/products/ejournals/html/10.1055/a-2051-9764); [Healthcare IT News](https://www.healthcareitnews.com/news/stanford-uses-ai-navigate-health-information-sharing-teens-and-their-families) | 2023–2024 | Law-firm notes, journal, trade press `[S]`; which source holds each AB 352 quote was not confirmed |
| E12 | Jail sick-call requests ignored or lost; 2026 lawsuits and a $5M settlement | [TribLive](https://triblive.com/local/lawsuit-claims-allegheny-county-jail-failed-to-care-for-man-who-died-of-pneumonia); [Prison Legal News](https://www.prisonlegalnews.org/news/2026/jun/1/5-million-paid-by-colorado-county-for-jail-detainees-gruesome-death-from-untreated-ulcer-claims-proceeding-against-southern-health-partners/) | 2026 | News; allegations `[S]` |
| E13 | ~21M criminal records not accessible to NICS; Los Angeles court failed to send ~147,000 felony convictions | [34 USC 40902](https://www.law.cornell.edu/uscode/text/34/40902); [NRA-ILA](https://www.nraila.org/articles/20260330/california-court-s-technical-issue-nullifies-background-checks/) | statute; 2026-03-30 | Statute finding (old); advocacy source `[S]` |
| E14 | ASRS exceeds 10,000 reports a month; two analysts screen each within five days; 100% get high-level categorisation | [ASRS CALLBACK 555](https://asrs.arc.nasa.gov/publications/callback/cb_555.html); [ASRS programme briefing](https://asrs.arc.nasa.gov/docs/ASRS_ProgramBriefing.pdf) | 2026-04; undated | Government `[S]` |
| E15 | IRS bars staff from entering taxpayer data into GenAI tools and from training public models on it; Publication 1075 text on state agencies not found | [IRM 10.24.1](https://www.irs.gov/node/156046); [TaxProf Blog](https://taxprofblog.aals.org/2026/02/17/irs-adopts-generative-artificial-intelligence-policy/) | 2026 | Government, blog `[S]`; question unresolved |
| E16 | Nuclearn markets CAP screening and 50.59 screening; INL MIRACLE scores condition reports; Jensen Hughes DataAdvisr claims 80% less review time | [NRC presentation](https://ww2.nrc.gov/docs/ML2527/ML25273A301.pdf); [INL MIRACLE](https://inlsoftware.inl.gov/product/miracle); [Jensen Hughes](https://www.jensenhughes.com/services/dataadvisr) | 2025 | Vendor claims `[S]` |
| E17 | Zifo launched AI audit-trail review | [Zifo](https://zifornd.com/news/zifo-transforms-gxp-compliance-with-ai-enabled-audit-trail-review-solution/) | 2026-05 | Vendor release `[S]` |
| E18 | Microsoft Purview insider-risk triage agent in public preview (April 2026); Netskope, Gurucul, Exabeam equivalents | [Microsoft](https://techcommunity.microsoft.com/t5/microsoft-security-community/introducing-a-faster-more-intelligent-end-to-end-insider-risk/ba-p/4497128); [Netskope](https://www.netskope.com/netskope-one/agentskope/insider-threat-agent) | 2026 | Vendor pages `[S]`; none is specific to classified networks |

## 5. Not verified

- No primary source was read in full; every item is a search summary or a summariser's reading of a page.
- Brainstorm volumes marked "estimate" come from memory.
- Whether ACME's roadmap includes foreign disclosure or cross-domain release.
- Any quantified backlog for cross-domain transfer review.
- Whether DOE labs already run in-house classification triage tools.
- How Epic and other EHR vendors handle AB 352 for free-text notes.
- Bedrock and Google availability in Secret and Top Secret regions.
- Pre-screen depth was uneven: picks 2 and 3 rest on one to three searches each.
