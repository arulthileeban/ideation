# Local decision models (Kev-class) in industrial, energy, infrastructure, agriculture and environmental settings — research notes

Checked 2026-12-19. Sources come from web search and page fetches. "(search excerpt)" means the claim came from a search-result summary and the page itself was not opened. "(vendor)" marks vendor or vendor-adjacent material. "(estimate)", "(inference)" and "(opinion)" mark my own reasoning. Kev facts are taken from the existing deep dive (`spaces/physical-ai/reports/2026-12-19-kev-edge-decision-models.md`) and were not re-checked.

## Q1. How bad is alarm and alert overload in these settings, and does a typed verdict fit the problem?

### Takeaway
Alarm and alert overload is documented in process plants, ships, pipelines, transformers, wind farms, solar fleets, dairy farms and rail wayside detectors. The common failure is not missed sensing: too many low-value alerts reach people who triage them inconsistently and rarely record why. That is the gap a "classify, route and log" verdict fills. It does not fill the "detect in milliseconds" gap.

### Cited Findings
- **Process-plant benchmark.** EEMUA 191 recommends fewer than 1 alarm per 10 minutes in normal operation and fewer than 10 alarms in the 10 minutes after an upset. In an ASM Consortium benchmark, about one-third of surveyed consoles met the normal-operation guideline, and only 2 of 37 came close to the upset guideline. The paper also cites an HSE survey average of about 5 alarms per 10 minutes. **Data from 2005; search excerpt, PDF not opened.** — [Honeywell/ASM Consortium white paper, 2005-02-28](https://process.honeywell.com/content/dam/process/en/documents/document-lists/doc_asm-consortium/white-papers/February%2028%202005%20-%20Acheiving%20Effective%20Alarm%20System%20Performance%20Benchmarking.pdf)
- **Emerson's DeltaV zones** (per 10 minutes): 0–1 acceptable, 2–4 manageable, 5–9 demanding, 10 or more unacceptable (vendor; undated; search excerpt) — [Emerson, "Alarm management by numbers"](https://d1-live.emerson.com/documents/automation/article-alarm-management-by-numbers-deltav-en-38292.pdf)
- **Maritime alarm study** (Lloyd's Register, released 2026-01-20; 11 vessels, more than 2,000 days, more than 40 million alarm-related events, IEC 62682 and EEMUA 191 applied):
  - some cruise ships reached 2,600 alarms a day, with one peak of 4,691 alarms in ten minutes;
  - fewer than half of the vessels met the benchmark of under 30 alarms per hour;
  - on ships with unattended machinery spaces, alarms disrupted 63% of rest periods;
  - a pilot cut total alarms by almost 50% in six months, and fixing the 10 most frequent alarms could cut the load by nearly 40%.
  - Source: [LR press release, 2026-01-20](https://www.lr.org/en/knowledge/press-room/press-listing/press-release/2026/alarm-overload-is-undermining-safety-at-sea-as-new-research-shows-crews-face-tens-of-thousands-of-daily-alerts/)
- **Pipeline control rooms (rule).** US gas pipeline operators must identify, at least monthly, safety-related points that produced false alarms or had alarms inhibited. They must also monitor the volume and content of activity directed at each controller (49 CFR 192.631(e)(2), (e)(5)). See Q2. — [49 CFR 192.631, Cornell LII, checked 2026-12-19](https://www.law.cornell.edu/cfr/text/49/192.631)
- **Transformer DGA monitors.**
  - Trade and vendor pages quote CIGRE TB 783: false alarms from stray gassing will be much more frequent than real arcing alarms. They also name CO as a major false-positive source when used as a fault trigger. (Quoted secondhand; not checked against TB 783.) — [TD World](https://www.tdworld.com/substations/power-sector-performance-still-hampered-transformer-monitoring-inefficiencies); [Megger, "Beyond Hydrogen" (2026)](https://www.megger.com/en/knowledge-article/benefits-of-off-line-partial-discharge-testing)
  - In a Vaisala case study, older composite monitors at Xcel Energy could not tell fault types apart, so every alarm got the same standard response. Multi-gas monitors allowed targeted responses (vendor case study; undated). — [Vaisala/Xcel](https://www.vaisala.com/en/case/xcel-energy-improves-transformer-fault-assessments-using-online-dga-monitoring)
- **Wind farms.** In large wind farms, the alarms triggered within a single 10-minute SCADA period can overwhelm operators and maintainers. The authors call SCADA alarm research sparse. (Qiu et al., *Wind Energy*, 2012.) — [Durham Research Online](https://dro.dur.ac.uk/11026)
- **Solar fleets.**
  - Monitoring alerts attributed to equipment faults are often symptoms of upstream communication failures or configuration errors (2026-02). — [Solar Power World, 2026-02](https://www.solarpowerworldonline.com/2026/02/in-a-world-of-ai-real-life-technicians-are-most-important-element-in-solar-om/)
  - Omnidian says alert volume, not visibility, is the problem: trucks get rolled for false alarms and important alerts are missed (vendor; page © 2025). — [Omnidian](https://www.omnidian.com/insights/5-big-issues-facing-ci-solar-developers/)
- **Dairy.**
  - In an older 7-farm Dutch study cited in a 2021 *J. Dairy Sci.* paper, farmers checked only 3% of mastitis alerts, and 67% of those checked had clinical mastitis. Yet 74% of the alert-associated clinical mastitis cases went undetected by farmers. (Small sample; dated.) — [J. Dairy Sci. 2021 (AIR Unimi PDF)](https://air.unimi.it/retrieve/handle/2434/859358/1849725/1-s2.0-S0022030221007499-main.pdf)
  - UW-Extension (Jan 2026) frames the choice as a sensitivity/specificity trade-off: false positives waste time and milk, false negatives harm cows. — [UW Dairy Extension](https://dairy.extension.wisc.edu/articles/managing-mastitis-in-automatic-milking-systems-ams)
- **Rail.**
  - AAR's 2026 East Palestine fact sheet describes a hot-bearing alarm threshold change meant to improve early detection while avoiding excessive false positives. — [AAR fact sheet, 2026-02](https://www.aar.org/wp-content/uploads/2026/02/AAR-East-Palestine-Fact-Sheet.pdf)
  - A 2026 *Railway Sciences* review says false-positive rates still impose operational and economic burdens (search excerpt). — [Railway Sciences](https://castjournals.cast.org.cn/joweb/rs/EN/PDF/10.1108/RS-09-2025-0046)
- **Predictive maintenance.** Trade press reports that when teams repeatedly investigate alerts that lead to no real finding, they become sceptical of the whole system (undated; search excerpt). — [Aviation Week](https://aviationweek.com/mro/emerging-technologies/false-alerts-test-trust-predictive-maintenance-systems)
- **Lift stations.** A small utility (4 staff, 69 stations) reported that after switching systems it no longer had to drive to stations to address alarms and had fewer nuisance alarms (vendor-adjacent case study; undated, older). — [WWD/Sensaphone](https://www.wwdmag.com/utility-management/article/10936818/sensaphone-remote-monitoring-system-prevents-wastewater-disasters)
- **Confidence routing and audit trails** are already marketed for agentic edge AI in OT:
  - an N3uron + Barbara design avoids acting when telemetry falls below defined confidence levels and keeps an audit trail for operators and compliance officers (analyst note, Sept 2026; search excerpt) — [ABI Research](https://www.abiresearch.com/market-research/insight/7788545-agentic-ai-with-guardrails-accelerating-op?hsLang=en)
  - the EU GMP Annex 22 draft (clause 9.2) suggests flagging low-confidence AI outcomes as "undecided" so they go to a person — [BioProcess Online, 2026-11-04](https://www.bioprocessonline.com/doc/what-europe-s-draft-annex-actually-asks-of-human-oversight-of-ai-0001)
- **Kev's limits** (from the existing deep dive; not re-checked):
  - Kev-0.8B scores 0.652 out of domain, and covers only 0.23 of decisions at ≤5% error before fine-tuning — [Kev-0.8B model card](https://github.com/jaredpalmer/kev/blob/main/docs/model-cards/kev-0.8b.md)
  - on M1 CPU, one question takes about 0.6–2 s, with 4 GB RAM — [Classmethod, 2026-09-27](https://dev.classmethod.jp/en/articles/kev-oss-jev-compatible-docker/)

### Inferences
- **The shape that fits (inference).** Across domains, the decision to automate is the triage step after detection:
  - "what is this alert most likely to be?" (`choice`)
  - "does it need a person or truck now?" (`noul`)
  - "how urgent is it?" (`score`)
  - plus a time-stamped record of the policy version applied.
  - Detection itself stays with thresholds, DSP, TinyML or vision models.
- **Throughput limit (estimate).** At about 0.6–2 s per single-question request on CPU, one Kev-0.8B instance handles roughly 300–1,000 verdicts per 10 minutes. That covers EEMUA-scale normal operation many times over. It cannot verdict raw alarm floods like LR's 4,691 alarms in 10 minutes. Product design should give verdicts on grouped episodes (an alarm burst or an asset-hour) rather than on individual alarms.
- **"Label exhaust" (inference).** The workflows with the best fine-tuning prospects already produce labelled history as a by-product, which matters because Kev-0.8B is weak until fine-tuned. Examples:
  - alarm journals with operator actions;
  - CMMS work orders closed with "no fault found" or a finding;
  - NCR/MRB dispositions;
  - GMP deviation classifications;
  - truck-roll outcomes;
  - HACCP corrective-action logs.
- **Why "verdict plus record" beats "smarter alarm" (opinion).** Regulators in several domains ask for documented review of alarms and deviations (Q2). A local verdict log that states which policy was applied is therefore sellable as compliance evidence, not only as noise reduction.

### Gaps
- No independent 2026 measurement of alarm rates in typical process plants was found; the best benchmark is 2005. The ISA-18.2 and IEC 62682 texts were not opened.
- For predictive-maintenance false-alert rates, only unsourced vendor statistics turned up, so they are not cited here as facts:
  - Llumin: "67% of AI alerts ignored daily" ([Llumin](https://llumin.com/blog/how-to-build-technician-trust-in-ai-powered-alerts/));
  - OxMaint: "crews ignore all alerts above a 30–40% false-positive rate" ([OxMaint](https://oxmaint.com/industries/facility-management/facility-pdm-false-positive-rate-kpi)).
- No alarms-per-turbine-per-day figure for wind was found.
- No independent field data on DGA false-alarm rates was found.

## Q2. Which regulations and standards require documented, explainable decisions at the point of operation?

### Takeaway
The strongest hooks for an auditable local verdict are rules that already require a written, periodic review of alarms or deviations, with records kept for inspection:
- US gas pipelines (49 CFR 192.631);
- US food preventive controls (21 CFR 117.150);
- US drug GMP investigations (21 CFR 211.192, cited in several 2026 warning letters);
- EU GMP Annex 22 (draft, AI-specific).

ISO 55001:2024 adds a decision-making-criteria clause for asset owners. US methane monitoring rules moved the other way in 2026.

### Cited Findings
- **49 CFR 192.631(e), gas pipeline SCADA alarm management.** Operators need a written alarm management plan that:
  - reviews safety-related alarms to ensure they are accurate and support safe operation (e)(1);
  - identifies, at least monthly, safety-related points that were taken off scan, had alarms inhibited, produced false alarms, or were forced or manually set for longer than necessary (e)(2);
  - verifies set-points at least once each calendar year, with no more than 15 months between checks (e)(3);
  - reviews the plan at least every 15 months (e)(4);
  - monitors the content and volume of activity directed at each controller (e)(5);
  - corrects deficiencies (e)(6).
  - Under 192.631(j), compliance records and documentation of any deviation from procedures must be available for inspection.
  - Source: [Cornell LII, checked 2026-12-19](https://www.law.cornell.edu/cfr/text/49/192.631)
  - The eCFR text was current as of 2026-07-16, and no 2026 amendment to (e) was found. The rule was published 2009-12-03, and alarm management became due 2012-08-01 under the 2011 final rule (search excerpt). — [eCFR](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-I/subchapter-D/part-192/subpart-L/section-192.631); [2011 final rule](https://www.govinfo.gov/content/pkg/FR-2011-06-16/pdf/2011-14991.pdf)
  - A 2025 presentation on PHMSA's control-room-management focus lists control room management and leak detection as an inspection priority (search excerpt; not opened). — [Alabama PSC slides, 2025-12](https://psc.alabama.gov/wp-content/uploads/2025/12/Wally-McGaughey-Alabama-2025-CRM-PHMSAs-Focus-Going-Forward.pdf)
- **PHMSA gas leak detection and repair (LDAR) rule.**
  - PHMSA transmitted the final rule to the Federal Register around January 2025. It covers advanced leak detection, including continuous monitoring systems, plus leak grading and mandatory repair timelines.
  - Its publication and effective dates are inconsistent across sources (search excerpt). — [PHMSA final rule as submitted (2025-01)](https://www.phmsa.dot.gov/sites/phmsa.dot.gov/files/2025-01/PHMSA%20Final%20Rule%20-%20Gas%20Pipeline%20Leak%20Detection%20and%20Repair%20-%20As%20submitted.pdf)
  - A separate repair-criteria NPRM for liquid and gas transmission pipelines was published 2026-07-08, with comments due 2026-09-08. — [Federal Register 2026-13805](https://www.federalregister.gov/documents/2026/07/08/2026-13805/pipeline-safety-repair-criteria-for-hazardous-liquid-and-gas-transmission-pipelines)
- **US methane rules (EPA OOOOb/c) loosened in 2026.**
  - A final revision on 2026-04-09 expanded exemptions from continuous net-heating-value monitoring of flares and enclosed combustion devices. — [Harvard EELP summary, 2026-04](https://eelp.law.harvard.edu/wp-content/uploads/2026/04/OOOO-Revision-Rule-April-2026-final.pdf); [EPA fact sheet, 2026-04](https://www.epa.gov/system/files/documents/2026-04/oil-and-gas-reconsideration-1_fact-sheet_0.pdf)
  - A second-phase proposal was signed 2026-10-27, with comments due 2026-12-16. — [Greenberg Traurig, 2026-10](https://www.gtlaw.com/en/insights/2026/10/epas-second-oooobc-proposal-associated-gas-flaring-super-emitter-program)
- **21 CFR 117.150 (FSMA preventive controls).** When a preventive control is not properly implemented, the facility must:
  - follow written corrective-action procedures;
  - evaluate all affected food for safety;
  - prevent food that may be adulterated from entering commerce;
  - document all corrective actions in records subject to verification.
  - Minor, isolated problems that do not directly affect product safety are exempt. — [21 CFR 117.150, Cornell LII](https://www.law.cornell.edu/cfr/text/21/117.150)
- **HACCP practice.**
  - Corrective-action procedures should be set in advance for each critical control point (CCP) so that control is restored quickly. — [CFIA](https://inspection.canada.ca/preventive-controls/preventive-control-plans/corrective-action-procedures/eng/1513625708125/1513625708454)
  - Product made since the last good monitoring check must be dealt with, and records must show both the action taken and what happened to the product. — [UF/IFAS FS142](https://edis.ifas.ufl.edu/publication/FS142)
  - CCP records must be written when the measurement is taken (2015). — [Food Protection Trends, 2015-09](https://www.foodprotection.org/members/fpt-archive-articles/2015-09applying-haccp-guidance-and-avoiding-gaps-a-practical-guide-part-3-of-a-3-part-series)
- **FSMA 204 (food traceability).** The compliance date moved from 2026-01-20 to 2028-07-20. FDA says the rule's requirements are unchanged. — [FDA](https://fda.gov/food/food-safety-modernization-act-fsma/fsma-final-rule-requirements-additional-traceability-records-certain-foods); [NC State Extension](https://foodbusiness.ces.ncsu.edu/news/fda-fsma-204-food-traceability-rule-july-20-2028/)
- **21 CFR 211.192 (drug GMP investigations)** was cited in 2026 FDA warning letters:
  - Fresenius Kabi (dated 2026-09-22): deficient discrepancy investigations, with media-fill failures blamed on operator error (secondary). — [BioPharm International](https://www.biopharminternational.com/view/fda-warns-fresenius-kabi-sterile-injectable-contamination)
  - Jabil (2026-08-27): inadequate investigations of fungal contamination. — [FDA warning letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/jabil-inc-731037-08272026)
  - CareFusion 213 (2026-04-30): inadequate complaint investigations and root causes. — [FDA warning letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/carefusion-213-llc-722729-04302026)
  - All three are search excerpts; the letters were not opened.
- **EU GMP Annex 22 (AI), draft.**
  - Consultation ran 2025-07-07 to 2025-10-07 and drew about 1,300 comments. EMA expected a final text by the end of 2026, and a 2026-11-04 column still treats it as a draft.
  - In scope: static models with deterministic output in critical GMP applications. Dynamic models, models with probabilistic output, and generative AI or LLMs "should not be used in critical GMP applications".
  - "Critical" means direct impact on patient safety, product quality or data integrity.
  - Clause 4.3: performance must show "no decrease" against the existing process.
  - Clause 10.5: oversight may mean reviewing or testing every output.
  - Clause 9.2: low-confidence outcomes may be flagged "undecided".
  - Source: [BioProcess Online, 2026-11-04](https://www.bioprocessonline.com/doc/what-europe-s-draft-annex-actually-asks-of-human-oversight-of-ai-0001); draft text at [PIC/S](https://picscheme.org/docview/9715)
  - ISPE argued that limiting the annex to static models would restrict innovation. — [ISPE comments, 2025](https://ispe.org/sites/default/files/regulatory/ISPE-Commenting/2025/ISPE_Comments_-_Annex%2022%20AI%20-%20EMA_PICs_Final%20.pdf)
- **ISO 55001:2024** adds clause 4.5, "asset management decision-making":
  - 4.5.1 framework, 4.5.2 criteria, 4.5.3 methods, processes and tools;
  - criteria must consider the impacts of decisions and how long they last, and support timely governance;
  - top management must ensure the criteria are established and used.
  - Source: [AS ISO 55001:2024 listing](https://store.standards.org.au/product/as-iso-55001-2024); [NQA gap guide (third-party interpretation)](https://nqa.com/getmedia/ae470aa9-94ac-4536-b318-eb1c37ae81a5/NQA-ISO-55001-Gap-Guide-2024.pdf)
- **NERC CIP (electric grid).**
  - FERC Order No. 919 approved revisions to the virtualization CIP standards, effective 2026-05-26. — [Federal Register, 2026-03-24](https://www.federalregister.gov/documents/2026/03/24/2026-05716/order-no-919-virtualization-reliability-standards)
  - A CIP-100 series for third-party cloud services is in drafting, with balloting expected later in 2026 (vendor blog). — [HSI](https://hsi.com/blog/nercs-cip-100-utilities-and-cloud-compliance)
  - NERC's cloud guidance covers storing BES Cyber System Information (BCSI) in the cloud. It does not address running BES Cyber Systems, their PACS or their EACMS in the cloud. — [NERC primer](https://www.nerc.com/comm/RSTCReviewItems/1_14_SG_Primer_Cloud_BCSI_Protection%20-%20CLEAN.pdf)
- **Rail.** FRA's 2023 hot-bearing detector advisory and its supplements urge railroads to use detector data better, for example through trend analysis. The second supplement (July 2024) asks railroads to evaluate how they monitor and act on wayside detector information. — [Federal Register, 2024-07-17](https://www.govinfo.gov/content/pkg/FR-2024-07-17/html/2024-15691.htm); [Railway Age](https://www.railwayage.com/regulatory/fra-publishes-second-supplement-to-2023-hot-bearing-wayside-detector-safety-advisory/?RAchannel=cs)
  - A Minnesota legislative study (2026) reviews deployed and emerging wayside detectors. — [MN LRL, 2026](https://www.lrl.mn.gov/docs/2026/mandated/260603.pdf)
- **Construction noise and vibration.**
  - A Florida DOT guideline says that when vibration thresholds are exceeded, the source is stopped and any open excavation is backfilled (FY2015–16). — [FDOT GL-21](https://www.fdot.gov/docs/default-source/content-docs/construction/constadm/guidelist/inspectguidelist/fy1516/GL-21.pdf)
  - Many UK local authorities require construction management plans that cover noise, dust and vibration (consultancy). — [Stroma](https://stroma.com/built-environment-consultants/built-environment-services/acoustics/noise-dust-vibration-monitoring/)
  - Monitoring plans define limits, who receives alerts, and the expected field response (consultancy). — [Trinity Consultants](https://trinityconsultants.com/services/acoustic-design-and-engineering/construction-noise-and-vibration-monitoring/)
- **Construction AI cameras (UK).** A 2026 recruiter article flags UK data-protection rules on automated decision-making, recommends keeping humans in the loop, and suggests edge processing (secondary). — [Randstad UK](https://www.randstad.co.uk/market-insights/emerging-workforce-trends/navigating-ai-construction-sites-implementing-safety/)

### Inferences
- **Annex 22 tension (inference).** A frozen Kev checkpoint with a fixed temperature is static, and on pinned hardware and quantisation it gives the same output for the same input. But it emits probabilities. Whether "probabilistic output" in the draft means stochastic sampling or any probability-valued output is unresolved (Gap). Until clarified, GMP use should be positioned as non-critical triage with human-in-the-loop, which the draft explicitly permits. Clause 9.2's "undecided" routing maps directly onto Kev's confidence value plus a threshold.
- **Pipeline compliance (inference).** 192.631(e)(2) and (e)(5) amount to a monthly, documented classification task over the alarm journal: false, inhibited too long, forced, nuisance. That is a natural batch job for a typed verdict model running inside the OT network. Rank: strong (opinion).
- **Food safety (inference).** 117.150 and HACCP make "evaluate all affected food" and "document the corrective action" mandatory at the moment of a CCP deviation. A verdict that fixes the affected lot range, a hold/evaluate/release recommendation and the policy version, written at the time of the event, matches the record the rule asks for.
- **US methane (inference).** The 2026 rollback weakens US methane monitoring as a near-term buying trigger. EU rules were not researched.
- **NERC (inference).** Because NERC guidance does not cover running BES Cyber Systems in the cloud, decisions that need operational substation data are easier to keep on-premises. That supports "local" for grid asset triage, though the benefit is compliance simplicity rather than a ban.

### Gaps
- Final Annex 22 text and status as of December 2026: not confirmed.
- The definition of "probabilistic output" in Annex 22: not resolved.
- PHMSA LDAR rule publication and effective dates: conflicting.
- EU Methane Regulation (2024/1787) LDAR obligations: not researched.
- OSHA: no 2026 rule or guidance on AI cameras or AI-assisted safety decisions was found. OSHA PSM 1910.119 was not researched.
- NERC FAC-003 (vegetation) and wildfire mitigation plan documentation requirements were not read in primary text.
- Whether ISO 55001 requires the decision criteria themselves to be documented could not be confirmed (paywalled).

## Q3. When does the decision have to run locally (connectivity, OT air gaps, residency, volume, hardware)?

### Takeaway
The best "must be local" reasons in these sectors are:
- **OT segregation.** SCADA, substation and plant networks, where vendors are already putting small models on air-gapped HMIs.
- **Links that fail exactly when the decision matters.** Comms-loss alerts at remote sites, underground mines, unattended spaces.
- **Patchy rural connectivity.** About 15% of US farms have no internet.

Cloud cost is not a reason (Jev is cheap). Hardware is cheap enough: 4–8 GB Arm boards and $130–200 NPU HATs.

### Cited Findings
- **Rockwell on air-gapped hardware.** Rockwell's FactoryTalk Design Studio Copilot runs Nemotron-Nano-9B-v2 "directly on HMI panels and air-gapped edge appliances". Small models serve as "advisory and diagnostic systems" feeding deterministic PLCs and safety controllers. Safety interlocks (<10 ms) stay rule-based. — [IIoT World, 2026-08-19](https://iiot-world.com/artificial-intelligence-ml/slm-factory-edge-hardware-2026/)
- **Edge hardware tiers** named for factory small-model inference in 2026:
  - Jetson Orin NX 16 GB (20–35 W);
  - Intel Core Ultra 7 155H;
  - AMD Ryzen AI Embedded X100 (sampling since June 2026).
  - The same article says memory bandwidth, not TOPS, governs token speed. — [IIoT World, 2026-08-19](https://iiot-world.com/artificial-intelligence-ml/slm-factory-edge-hardware-2026/)
- **Raspberry Pi AI HAT+ 2** (Hailo-10H, 8 GB on-board RAM) launched in January 2026 at $130. The official page and July 2026 product brief now list $200. — [Raspberry Pi product page](https://raspberrypi.com/products/ai-hat-plus-2); [The Register, 2026-01-15](https://www.theregister.com/2026/01/15/pi_5_ai_hat_2/)
- **US farm connectivity** (USDA NASS, August 2025): about 85% of farms have internet access. 55% use broadband, 74% a cellular data plan, about 24% satellite and 1% dial-up. Sources differ on whether the base is all farms or internet-connected farms. — [USDA NASS Farm Computer Usage, 2025-08](https://esmis.nal.usda.gov/sites/default/release-files/h128nd689/bv73dz25x/n8711q81s/fmpc0825.pdf)
- **Mining.**
  - South African mining reporting (2026-08-06) says edge AI on existing CCTV is a practical starting point, and distributed fibre sensing can monitor conveyor idlers acoustically. — [Engineering News, 2026-08-06](https://www.engineeringnews.co.za/article/from-connected-mines-to-intelligent-mines-sas-next-mining-transformation-2026-08-06)
  - Huawei uses distributed acoustic sensing on existing fibre to monitor whole conveyor systems (vendor via trade press). — [Mining Weekly, 2026-08-14](https://www.miningweekly.com/article/ai-monitoring-enables-early-fault-detection-2026-08-14)
  - A Kallipr/Intel/NORCAT underground pilot (March 2025) used rugged IoT, Intel edge AI and private 5G for water and environmental monitoring (vendor). — [Intel builders](https://builders.intel.com/ecosystem-engagement/marketing/events/ew-2026/blogs/ark-2252-evolving-remote-monitoring-with-edge-ai-intelligence)
- **IT/OT gap.** In Cisco's 2026 manufacturing report, 43% of manufacturers show little or no IT/OT collaboration, and 34% cite that as a major barrier to AI-enabled operations (vendor survey). — [Cisco 2026 State of Industrial AI](https://www.cisco.com/c/dam/en/us/solutions/networking/industrial-iot/2026-state-of-industrial-ai-report-manufacturing.pdf)
- **Air-gapped power plant LLM assistant.** A preprint describes a design where the LLM interprets requests and deterministic software retrieves evidence from authoritative sources (date and authorship hard to verify; aggregator page). — [arXiv 2611.20398 via OpenTrain](https://www.opentrain.ai/papers/deploying-a-control-logic-llm-assistant-in-air-gapped-power-plants-lessons-in-so--arxiv-2611.20398/)
- **Remote assets report centrally.** Tower companies collect passive-infrastructure alarms (energy, fuel, temperature) through RTUs that report to a central alarm management system (vendor). — [DPS Telecom](https://dpstele.com/blog/telecom-towers-remote-monitoring.php)
  - Municipal wastewater utilities may run hundreds of remote lift stations (vendor). — [Digi](https://www.digi.com/pdf/wireless-lift-station-monitoring)
- **Off-grid wildlife monitoring.**
  - The open-source acoupi framework runs on-device classification (BirdNET, BatDetect2) on low-cost hardware such as a Raspberry Pi (*Methods in Ecology and Evolution*, 2026; attribution from search excerpt). — [arXiv 2501.17841](https://arxiv.org/abs/2501.17841v1)
  - A UCL review of 82 studies (2017–2025) finds ecological edge AI fragmented and disconnected from deployment constraints. — [UCL Discovery](https://discovery.ucl.ac.uk/10230481/1/EdgeAI_Review_MEE_Final.pdf)
- **Cloud cost** (existing deep dive): Jev costs $0.042 per million input tokens, so per-call cost is not a reason to go local. — [TypeSafe pricing](https://typesafe.ai/pricing)

### Inferences
- **The "comms-paradox" reason (inference).** In solar, towers and lift stations, a large share of alerts are caused by comms or config failures (Solar Power World, Q1). A central or cloud system cannot tell "the inverter died" from "the modem died" during the outage. An on-site verdict box with local state can, and can store the verdict until the link returns. This is a cleaner "why local" than privacy for these buyers.
- **OT segregation is the dominant local reason in plants, substations and pipelines (inference).** Buyers are already accepting 9B models on HMIs (Rockwell). A sub-1B verdict model running on the existing industrial PC or HMI is an easier sell than a new cloud data flow, which the Cisco survey suggests faces IT/OT friction.
- **Hardware is not the constraint (estimate).** Kev-0.8B at about 1–4 GB fits a Pi 5 8 GB or an industrial PC. Whether Kev can run on the Hailo-10H is unknown (Gap).

### Gaps
- No published Kev latency or power figures exist on Pi 5, RK3588, Jetson or Hailo-10H; these are carried over from the deep dive.
- No primary figures were found on connectivity coverage for underground mines, rail wayside bungalows or telecom tower backhaul outages.
- A Freeform Dynamics (June 2026) figure that "56% of manufacturers deploy edge or distributed AI" appeared in a search excerpt with no clear source URL, so it is not used.

## Q4. Manufacturing quality, maintenance, pharma GMP and food safety workflows

### Takeaway
Four plant-floor workflows look viable:
- **Line-side disposition (MRB pre-screen).** Shaped by IATF 16949, ISO 13485 and AS9100 documented review.
- **Predictive-maintenance alert-to-work-order triage.** Trust erodes with false alerts.
- **GMP deviation triage.** 211.192 warning letters, backlogs, and Annex 22's "undecided" routing.
- **HACCP/117.150 corrective-action verdicts.** Mandatory records at the time of deviation.

All four have labelled history to fine-tune on. GMP carries the most regulatory nuance.

### Cited Findings
- **Material Review Board (MRB) dispositions.** An MRB is a cross-functional group (quality, engineering, operations) that decides the disposition of nonconforming material: use-as-is, rework, repair, return to supplier or scrap (vendor glossary). — [QT9](https://qt9software.com/glossary/material-review-board-mrb)
  - IATF 16949 (automotive) and ISO 13485 (medical devices) build their nonconforming-product requirements on documented, traceable, cross-functional review (vendor article; attribution from search excerpt). — [1factory guide](https://1factory.com/quality-academy/guide-nonconformance-management.html)
  - An SAE paper (2026-26-0763, AeroCON 2026) proposes an "Agentic Digital Thread" for managing nonconformities in aerospace manufacturing (metadata only). — [TRID](https://trid.trb.org/View/2712149)
- **Vision false rejects.**
  - Keyence says rule-based machine vision often has false-reject rates of 5–15% or more on complex parts (vendor). — [Keyence](https://www.keyence.com/blog/ai-vision-accuracy-explained-how-to-measure-performance-and-understand-false-accept-reject-rates.jsp)
  - Rejected parts are pulled, reviewed manually, often cleared, then reintroduced or scrapped (2026-02; search excerpt). — [Edge AI and Vision Alliance, 2026-02](https://www.edge-ai-vision.com/2026/02/what-happens-when-the-inspection-ai-fails-learning-from-production-line-mistakes/)
- **Cost of poor quality.** ASQ's widely repeated figure puts quality costs at 15–20% of sales. Scrap and rework alone are cited at about 1.5–2.5% of COGS (APQC median, secondhand). — [Reliability Magazine, 2026](https://reliamag.com/topics/articles/cost-of-poor-quality-scrap-rework-returns)
- **Predictive maintenance.**
  - Tractian raised a $130M Series D at a $1.4B valuation, announced 2026-10-22 per search excerpt; the page itself shows no date. It frames itself as "physical AI". — [Tractian](https://tractian.com/en/blog/tractian-raises-series-d-to-scale-physical-ai)
  - Augury raised $75M at a $1B+ valuation in February 2025 and said revenue had grown five-fold since 2021. — [BusinessWire, 2025-02-19](https://www.businesswire.com/news/home/20250219700559/en/Augury-Announces-$75-Million-of-Funding-and-Maintains-$1B-Valuation-as-it-Accelerates-Leadership-in-Industrial-AI-Solutions)
  - Rockwell's GuardianAI identifies 23 fault types in PowerFlex drives at the edge (vendor). — [IIoT World, 2026-08-19](https://iiot-world.com/artificial-intelligence-ml/slm-factory-edge-hardware-2026/)
  - Small-model use cases listed for plants include maintenance work-order generation (5–30 s latency, 7–9B models) and sensor anomaly detection (1–3B). — same source.
- **GMP deviations.**
  - A consultancy describes a client whose deviation backlog grew by up to 20 deviations a day. It warns that weak investigations used to clear a backlog resurface, and that CAPA work created by clearing a backlog is often unplanned (2026-02). — [The FDA Group](https://insider.thefdagroup.com/p/quality-backlog-reduction)
  - NSF says deviation and investigation reports are held over too long or not engaged with in time, and expects more regulatory pressure. — [NSF](https://www.nsf.org/gb/en/knowledge-library/post-pandemic-gmp-inspection)
  - EU GMP and ICH Q10 require significant deviations to be fully recorded and investigation effort to be proportionate to risk (ICH Q10 3.2.2) (2026-03-11). — [ECA GMP news, 2026-03-11](https://www.gmp-compliance.org/gmp-news/the-true-effort-behind-a-gmp-deviation)
  - 2026 warning letters citing 211.192 and Annex 22 details: see Q2.
- **Pharma cold chain.**
  - One trade estimate puts pharma product lost to temperature excursions at about $35B a year; this is a single estimate. — [Pharmaceutical Commerce, 2026-09-22](https://www.pharmaceuticalcommerce.com/view/why-temperature-control-is-now-pharma-s-make-or-break-variable)
  - A peer-reviewed article notes that excursion-affected products are often discarded without further risk assessment. Its modelling suggests longer excursions could be tolerated when long-term storage was maintained. — [PMC8842539](https://pmc.ncbi.nlm.nih.gov/articles/PMC8842539)
- **Food safety.** 21 CFR 117.150 and HACCP corrective actions: see Q2.
  - Trade guidance recommends that electronic HACCP systems capture corrective-action logs, multi-level review and digital signatures (undated). — [Food Safety Magazine](https://www.food-safety.com/articles/3938-moving-from-paper-to-electronic-haccp-records)
  - Vendors already link sensor alarms to work orders and corrective records (vendor). — [OxMaint](https://oxmaint.com/industries/food-manufacturing/automated-haccp-monitoring-replace-manual-temperature-logs)

### Inferences
Workflow sketches (inference and estimate unless cited):

| Workflow | Buyer | Decision (typed) | Frequency, who today | Cost of wrong or late call | Why local | Incumbents | Pain evidence |
|---|---|---|---|---|---|---|---|
| Line-side disposition / MRB pre-screen | Plant quality manager (automotive, medical devices, aerospace) | `choice` accept / rework / scrap / hold-for-MRB; `noul` "within written use-as-is rule?"; `score` severity | Per flagged part or lot, many per shift; quality tech or MRB | Escapes cost warranty and recall; false scrap wastes yield (no number found) | OT network, IP-sensitive specs and images, line rate, timestamped record | Cognex/Keyence vision; QMS (QT9, ComplianceQuest); MES | False rejects 5–15% (vendor, Keyence); COPQ 15–20% of sales (ASQ, secondhand) |
| PdM alert → work order triage | Reliability or maintenance manager | `noul` "create WO?"; `choice` likely failure mode; `score` priority | Daily per alert; planner or tech | Missed failure means downtime; false WO erodes trust (Aviation Week) | OT segregation; brownfield plants | Tractian, Augury, Rockwell GuardianAI, CMMS | Only vendor-unsourced false-alert figures (Q1 Gaps) |
| GMP deviation triage | Site QA head, CDMO quality | `choice` minor / major / critical; `noul` "full 211.192 investigation needed?"; `noul` "batch impact?" | Several to tens per day at large sites (FDA Group backlog anecdote); QA reviewers | Warning letters (2026 examples); batch loss; backlog | Validated on-prem systems, data integrity; Annex 22 favours static, deterministic models | QMS (TrackWise, Veeva, MasterControl; not researched) | Backlog up to 20 per day (consultancy); NSF |
| Excursion disposition (pharma or food cold chain) | Distributor or 3PL QA; hospital pharmacy | `choice` release / quarantine / discard / refer-to-stability; `noul` "within stability budget?" | Per excursion; QA staff | Product loss (about $35B a year, single estimate) vs patient risk | Weak: QA decides centrally; only reefer or remote clinics lack a link | Data loggers + QA software (not researched) | Discard without risk assessment (PMC) |
| HACCP / 117.150 CCP deviation verdict | Food plant food-safety manager | `choice` affected-lot range; `choice` hold / evaluate / release; `noul` "minor isolated (117.150(c))?" | Per CCP deviation; line lead + QA | Adulterated food in commerce vs needless destruction | Plant floor; record written at time of event | Digital HACCP apps (SafetyCulture), sensor + CMMS (OxMaint) | 117.150 documentation mandate |

- **Ranking within this group (opinion).** The MRB pre-screen and GMP deviation triage have the clearest regulated-records value and the most labelled history. Cold-chain disposition has a weak "local" reason.

### Gaps
- No figures were found for deviations per site per year, hours per deviation, or MRB volumes per plant.
- The IATA figure of USD 6,500 per pharma temperature-excursion investigation appeared in a search excerpt but was not found in the cited BSI PDF. It is unverified and should not be used.
- QMS incumbents (TrackWise, Veeva, MasterControl, ETQ) and their AI features were not researched.

## Q5. Energy and utilities: grid, wildfire and vegetation, solar, wind, BESS, oil and gas, pipelines

### Takeaway
The best local-verdict workflows here are:
- substation transformer DGA alert triage, where stray gassing floods alarms and NERC CIP favours keeping operational data on-premises;
- pipeline control-room alarm review (192.631);
- solar and wind "dispatch or not" decisions, where truck rolls cost hundreds to thousands of dollars and many alerts are comms faults.

Wildfire and vegetation work is dominated by well-funded imagery platforms. BESS safety is a real-time problem that is out of scope for Kev.

### Cited Findings
- **DGA (transformers):** see Q1. Static IEEE and IEC thresholds are said to cause false positives, especially under variable load (search excerpt). — [Megger](https://www.megger.com/en/knowledge-hub/bridging-gap-online-dga-monitoring)
  - A patent describes running DGA alarm logic at the edge to keep data on site for cybersecurity (patent claim). — [USPTO 12704491](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12704491)
- **Wildfire.**
  - PG&E's 2026–2028 wildfire mitigation plan includes drones, AI weather forecasting, sensors that detect vibration, sound and light anomalies on the system, and more than 1,000 miles of undergrounding. It was pending CPUC approval. — [T&D World](https://www.tdworld.com/wildfire/news/55280868/pge-submits-2026-2028-wildfire-mitigation-plan)
  - Portland General Electric pairs Pano AI cameras with IND Technology grid sensors. — [Renewable Energy World](https://www.renewableenergyworld.com/td/outage-management/ai-cameras-satellites-and-grid-sensors-inside-a-utilitys-wildfire-playbook/)
  - PNNL's database holds more than 400 wildfire mitigation plans from 170 utilities in 19 states, and added an AI assistant in March 2026. — [PNNL, 2026-03-24](https://www.pnnl.gov/news-media/wildfire-mitigation-plan-database-now-includes-ai)
- **Vegetation management.**
  - Overstory (2026-04-21, vendor PR) claims the first AI models predicting outages and utility-caused wildfires at tree level, and says 6 of the 10 largest North American utilities use it. — [Cision via AAP](https://www.aap.com.au/aapreleases/cision20260421ae40056/)
  - National Grid reportedly saves $2M with AiDash. — [TechTarget](https://www.techtarget.com/ai/feature/National-Grid-saves-2-million-by-partnering-with-AI-startup)
  - A summary reports that Schneider Electric agreed to acquire about 90% of AiDash at an implied enterprise value of $350M (unverified secondary). — [yespress](https://yespress.io/aidash)
  - Vegetation-management lapses cause more overhead line outages than any other factor (vendor, 2026-08). — [GE Vernova](https://www.gevernova.com/software/blog/lidar-vs-satellite-utility-vegetation-management)
- **Solar O&M.**
  - "Industry benchmark" of 6.06 truck rolls per MW per year at an assumed $950 per roll, giving about $5,757 per MW. Omnidian's own average is 2.37. The page's savings arithmetic is internally inconsistent (vendor; unsourced benchmark; page © 2025). — [Omnidian](https://www.omnidian.com/insights/5-big-issues-facing-ci-solar-developers/)
  - Worked example: a lost 500 kW inverter at $0.10/kWh costs about $180 a day, so a $1,500 truck roll pays back in about 8 days (vendor; search excerpt). — [Power Factors](https://www.powerfactors.com/blog/the-10-things-you-need-to-know-to-de-risk-solar-om-4-know-your-break-even-truck-roll-cost)
  - Remote fixes that avoid visits: auto-reclosing, tracker stow resets, inverter resets and updates, and event-log retrieval (vendor). — [Forefront Power](https://www.forefrontpower.com/operations-maintenance-playbook)
- **Wind.** SCADA alarm floods are recognised, but alarm research is sparse (Qiu et al., 2012; Q1). — [Durham](https://dro.dur.ac.uk/11026)
- **BESS.**
  - EPRI's October 2026 white paper calculates failure likelihood from its incident database. — [EPRI white paper, 2026-10](https://www.wpr.org/wp-content/uploads/2026/10/3002034920_Risk-Factors-and-Failure-Statistics-of-Lithium-Ion-BESS.pdf)
  - pv magazine reports failures down 98% since 2018, with a rate now "comparable" to large oil-filled transformers. — [pv magazine USA, 2026-10-14](https://pv-magazine-usa.com/2026/10/14/battery-energy-storage-failures-are-down-98-since-2018-and-continue-to-decline/)
  - In earlier EPRI root-cause work, a root cause could be assigned for only 26 of 81 incidents, and 72% of incidents occurred during construction, commissioning or the first two years (secondary; undated). — [Yahoo Finance summary](https://ca.finance.yahoo.com/news/bess-failures-study-identifies-opportunities-170849188.html)
  - No US jurisdiction requires BESS incident reporting, per EPRI. — [EPRI storage wiki](https://storagewiki.epri.com/index.php/BESS_Failure_Incident_Database)
- **Pipelines:** 192.631 alarm review, the LDAR rule and the repair NPRM — see Q2.
- **Oil and gas methane:** OOOOb continuous monitoring loosened in 2026 — see Q2.
- **Vendor positioning.** Emerson (May 2026) says industrial AI can mitigate alarm floods and deliver natural-language insights to operators (vendor). — [Emerson Automation Experts](https://www.emersonautomationexperts.com/2026/digital-transformation/how-industrial-ai-and-edge-intelligence-enable-smarter-faster-operations/)
  - ABB sells an alarm benchmark service (vendor). — [ABB](https://new.abb.com/process-automation/process-automation-service/advanced-digital-services/alarm-management/alarm-benchmark)

### Inferences

| Workflow | Buyer | Decision (typed) | Frequency, who today | Cost of wrong or late call | Why local | Incumbents | Pain evidence |
|---|---|---|---|---|---|---|---|
| Substation DGA alert triage | T&D asset-health engineer | `choice` stray gassing / oil ageing / thermal / partial discharge / arcing / sensor fault; `noul` "pull oil sample in 7 days?"; `score` urgency | Per alert; engineer reviews trends, often days later | Transformer failure (cost not sourced here) vs needless sampling and outages | NERC CIP and OT; substation data stays on site | Vaisala, Megger and other monitor OEMs | Stray-gassing false alarms dominate (CIGRE, quoted); one response for all alarms (Xcel) |
| Pipeline alarm-journal review | Control-room manager (gas distribution or transmission) | Per point per month: `choice` valid / nuisance / chattering / stale-inhibit / forced; `noul` "deficiency to correct (e)(6)?" | Monthly, mandatory; alarm engineer | Enforcement findings; controller overload | SCADA data inside OT; audit record | Alarm-management suites (ABB service; others not researched) | Explicit rule (192.631(e)) |
| Solar / wind dispatch verdict | C&I O&M provider, independent power producer | `noul` "truck roll?"; `choice` comms / config / soiling-shade-snow / equipment / grid; `score` revenue at risk | Per alert, daily; remote ops centre | About $950–1,500 per roll (vendor) vs lost kWh | Comms faults blind central monitoring; on-site state decides | Omnidian, Power Factors, Tigo EI, SolarEdge | Overlapping causes make filtering hard (Omnidian) |
| Line-sensor wildfire event verdict | Utility wildfire team | `noul` "patrol now?"; `score` ignition risk | Per event; fire-season shifts | Ignition liability is existential (no number sourced) | Remote lines with poor coverage | IND Technology, Pano AI | PG&E WMP sensor programme |
| BESS safety | — | — | Real-time | — | — | BMS and gas detection | **Not a Kev fit (opinion):** sub-second protection belongs to BMS and rules. Kev could at most summarise post-event evidence. |

- **Vegetation management (opinion).** It is a cloud and imagery business with scale players (AiDash/Schneider, Overstory). A local verdict model has little to add there.

### Gaps
- No cost-of-transformer-failure figure or DGA alarm volume per utility was found.
- No wind alarm volume figures were found.
- No sourced cost for a utility-caused ignition was found.
- Line-sensor incumbents beyond IND Technology (for example Sentient Energy) were not researched.
- No midstream or upstream oil and gas edge-AI deployments were researched in depth, including remote well-pad SCADA and tank-level theft.
- EU methane rules were not covered.

## Q6. Infrastructure and field sites: water and wastewater, rail, telecom towers, mining, construction, cold chain

### Takeaway
Remote, thinly staffed sites with nuisance alarms are a consistent pattern: lift stations, towers, wayside detectors and underground conveyors. Water and wastewater has a documented workforce squeeze. Rail has an FRA push to act on detector trends. Construction noise and vibration exceedances need attributable evidence. Most incumbents sell RTUs and alarm forwarding, not judged verdicts.

### Cited Findings
- **Water workforce.**
  - AWWA's 2026 State of the Water Industry survey (2,171 professionals) keeps workforce in the top-10 concerns, but "aging workforce and retirement" fell from 3rd (2023) to 9th. — [Smart Cities Dive](https://www.smartcitiesdive.com/news/aging-infrastructure-climate-risks-american-water-works-association-report/820089/)
  - EPA says about one-third of the water workforce is nearing retirement age. — [EPA workforce page](https://epa.gov/dwcapacity/learn-about-workforce-issues)
  - Other figures conflict: 21% of utility staff eligible to retire within 5 years and a 9% vacancy rate (AWWA 2025 benchmarking), or 30–50% within 5–10 years (search excerpts). — [NLC, 2026-04-20](https://www.nlc.org/article/2026/04/20/building-a-resilient-water-workforce-in-u-s-cities/)
- **Lift stations.**
  - Typical real-time alarms: pump failure, wet-well overflow, tampering, power failure, pump temperature and vibration (trade press). — [WWD](https://www.wwdmag.com/utility-management/article/10919263/effective-monitoring)
  - A 4-staff, 69-station utility case: see Q1.
- **Rail:** FRA advisory, AAR threshold change and the Minnesota 2026 study — see Q1 and Q2.
  - An older patent links some hot-bearing false alarms to brake heat during drag braking (background only). — [USPTO 6373394](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6373394)
- **Telecom towers.**
  - Towercos monitor alarms, energy, fuel and temperature through RTUs (vendor). — [DPS Telecom](https://dpstele.com/blog/telecom-towers-remote-monitoring.php)
  - A tower-industry article says "administrative theft" (insiders in diesel delivery) accounts for 50% of stolen fuel (undated; single source). — [TowerXchange/azeti](https://towerxchange.com/article/2blfx569useaa1bbqgdts/azeti-how-to-protect-your-sites-from-theft-of-fuel-and-equipment)
  - A Nigerian tower manager ties unplanned shutdowns to diesel outages caused by theft. — [BusinessDay](https://businessday.ng/?p=554654)
  - Vendors detect theft by comparing tank drop with expected generator consumption (vendor). — [DATOMS](https://datoms.io/blogs/dg-monitoring/vital-role-diesel-generator-monitoring-uninterrupted-telecom-connectivity/)
- **Mining.** CCTV plus edge AI is the practical start, and fibre DAS covers conveyors (2026-08). See Q3.
  - Mining firms are turning to automated wireless monitoring and AI analytics to keep critical assets running 24/7 (vendor, July 2026). — [Emerson](https://www.emerson.com/is/content/emerson/en/systems-and-software/ams/articles/documents/continuous-monitoring-for-continuous-mining.pdf)
- **Construction safety AI.**
  - Computer-vision PPE monitoring is the most mature layer, with a real lab-to-field accuracy gap (vendor guide). — [DataGrid](https://datagrid.com/guides/ai-in-construction-safety)
  - A May 2026 article argues against total reliance on video AI for jobsite safety. — [Construction Executive](https://constructionexec.com/article/five-reasons-why-total-reliance-on-video-based-ai-for-construction-jobsite-safety-isnt-the-answer/)
  - Large contractors (Skanska, Turner, Balfour Beatty) are covered using AI for safety (headline only; not opened). — [Construction Dive](https://constructiondive.com/news/ai-safety-skanska-turner-balfour-beatty/819491/)
- **Construction noise and vibration.** Real-time monitors text site managers when limits are breached. "Noise credit" regimes cap average levels over time (consultancy and proceedings). — [dBx Acoustics](https://dbxacoustics.com/services/noise-and-vibration-monitoring/); [IOA proceedings](https://www.ioa.org.uk/system/files/proceedings/DJ%20NICHOLLS%20CONSTRUCTION%20NOISE%20AND%20VIBRATION%20MONITORING%20SYSTEMS%20PAST%20PRESENT%20AND%20FUTURE.pdf)
  - Permit enforcement: see Q2 (FDOT, UK construction management plans).
- **Cold chain:** pharma excursion economics — see Q4. Food and grocery refrigeration was not researched.

### Inferences

| Workflow | Buyer | Decision (typed) | Frequency, who today | Cost of wrong or late call | Why local | Incumbents | Pain evidence |
|---|---|---|---|---|---|---|---|
| Lift / pump station "visit tonight?" verdict | Small or mid municipal wastewater utility | `noul` "call out on-call operator now?"; `choice` power / pump / level sensor / comms / intrusion; `score` overflow risk | Per alarm, nights and weekends; on-call operator decides by phone | Sanitary sewer overflow (fines not sourced) vs overtime and fatigue | Cellular-only sites; verdict must survive comms loss; OT | Sensaphone, Digi, Advantech RTUs | Nuisance alarms (utility quote); workforce squeeze (EPA, AWWA) |
| Wayside detector trend verdict (short line or regional) | Railroad mechanical or operations manager | `choice` set out / inspect at next siding / continue; `score` trend severity across detectors | Per train pass; dispatcher plus rules today | Derailment vs train delays | Wayside latency of minutes; audit for FRA | Detector OEMs and Class I in-house (not researched) | FRA advisories; AAR threshold change |
| Tower fuel and energy anomaly verdict | Towerco NOC (Africa, South Asia) | `choice` normal burn / theft / leak / sensor fault / delivery shortfall; `noul` "dispatch security?" | Per refuel and per anomaly; NOC staff | Site downtime and penalties vs patrol cost | Intermittent backhaul at remote sites (inference) | azeti, Telemisis, DATOMS, Asentria, DPS | 50% administrative theft (single source) |
| Construction exceedance attribution box | GC or contractor on urban permits | `choice` site source / traffic / sirens / other / sensor; `noul` "stop-work trigger met?"; evidence record | Per exceedance; site manager | Permit breach and complaints vs needless stoppage | Variable site connectivity; raw audio kept local (privacy) | Larson Davis, Casella, consultancies | FDOT stop-work rule; UK construction management plan requirements |
| Underground conveyor event verdict | Mine maintenance superintendent | `choice` idler bearing / belt damage / spillage / sensor; `noul` "stop belt at next window?" | Continuous; control room | Belt fire or rip vs lost production | Underground connectivity limits (unsourced commentary) | Huawei DAS, vision vendors | Vendor-only evidence |

### Gaps
- No sourced sanitary sewer overflow penalty figures or lift-station alarm volumes were found.
- No sourced telecom tower downtime costs or theft rates for 2026 were found.
- No primary data on wayside detector false-alarm rates was found.
- Construction progress tracking and permits (as opposed to safety and noise) were not researched.
- Food and grocery cold chain was not researched.
- MSHA rules were not researched.

## Q7. Agriculture, livestock and environmental monitoring

### Takeaway
Agriculture has the clearest connectivity reason: about 15% of US farms are offline, and many rely on cellular. It also has sensor alert overload: dairy farmers check only a few per cent of alerts. But farm budgets are thin, and greenhouse control is consolidating into well-funded platforms (Source.ag + Priva). Beekeeping and poultry disease sensing are early, research-heavy markets. Bioacoustic monitoring already runs on Raspberry Pi-class hardware and would benefit from policy-shaped verdicts.

### Cited Findings
- **Connectivity:** USDA NASS 2025 — see Q3.
- **Dairy:** alert behaviour — see Q1.
  - Merck Animal Health markets SenseHub Dairy for early detection (vendor). — [Merck Animal Health](https://www.merck-animal-health-usa.com/producers/cattle/cattle-insights/dairy/early-detection-sensehub-dairy/)
- **Greenhouses.**
  - Source.ag (Amsterdam) acquired Optimal (London), an AI system that runs commercial greenhouse climate autonomously. Source said its first autonomous deployments would go live "this winter". — [HortiDaily](https://www.hortidaily.com/article/9881518/source-acquires-optimal-for-autonomous-greenhouse-control/)
  - Source's irrigation module computes a strategy and sends it to Priva Connext, which executes it, with growers keeping control (vendor). — [Priva × Source](https://www.priva.com/blog/horticulture/priva-x-sourceag)
  - Priva and IUNU partnered on 2026-01-28. — [Priva](https://priva.com/blog/horticulture/priva-iunu-partners-in-ai-driven-growing)
  - WUR's AGROS II cucumber trial (January–May 2026) compared a digital twin, an AI algorithm and growers in three greenhouses. No results found. — [WUR](https://www.wur.nl/en/research/plant/agros-ii-next-steps-towards-autonomous-greenhouse)
- **Beekeeping.**
  - A 2024–25 US national survey estimated a 55.6% loss of managed colonies, about 14 points above the long-run average (cited in a preprint; search excerpt). — [Research Square rs-11486069](https://www.researchsquare.com/article/rs-11486069/v1)
  - A UC Riverside team prioritises keeping hive sensors under $50 per hive. — [University of California](https://www.universityofcalifornia.edu/news/beehive-sensors-offer-hope-saving-honeybee-colonies)
  - BeeHero sells sensor-based "pollination as a service" (older TechCrunch coverage). — [TechCrunch](https://techcrunch.com/?p=1994077)
- **Poultry and HPAI.**
  - A USDA ARS project starting July 2026 is developing airborne disease-marker sampling and acoustic sampling for early respiratory infection detection. — [USDA ARS](https://www.ars.usda.gov/research/project/?accnNo=449465)
  - Alveo and AgriNerds (August 2026) are linking on-farm molecular testing (about one hour) with migratory-bird risk monitoring across more than 1,500 farms in 25 states. — [Feedstuffs](https://www.feedstuffs.com/poultry/alveo-and-agrinerds-partner-on-dynamic-bird-flu-surveillance-system)
  - Migratory birds were the infection source in 68% of US H5N1 outbreaks since 2022 (USDA data via trade press). — [AgFunder News](https://agfundernews.com/can-smarter-surveillance-help-poultry-farms-catch-bird-flu-earlier)
- **Bioacoustics and wildlife.** acoupi and the UCL review: see Q3.
  - A 2025 paper reports a multi-species bird classifier at 77 mJ per inference on AudioMoth, more than 16× more energy-efficient than BirdNET on a Pi 3B+ (attribution from search excerpt). — [arXiv 2509.20103](https://arxiv.org/pdf/2509.20103v1)
  - A satellite-linked autonomous survey prototype was tested in remote landscapes (2026). — [USDA Forest Service Treesearch](https://research.fs.usda.gov/treesearch/81194)

### Inferences

| Workflow | Buyer | Decision (typed) | Frequency, who today | Cost of wrong or late call | Why local | Incumbents | Pain evidence |
|---|---|---|---|---|---|---|---|
| Dairy "check this cow today" verdict | Dairy farmer or herd vet | `score` check priority; `choice` mastitis / lameness / heat / sensor noise; `noul` "milk withhold?" (human final) | Daily, per alert; farmer | Missed clinical cases vs wasted milk and time | Rural links; OEM data lock-in (inference) | Lely, DeLaval, SenseHub (not all researched) | Farmers check 3% of alerts (dated study) |
| Hive intervention verdict | Commercial or migratory beekeeper; pollination broker | `choice` queenless / swarm-prep / starvation / healthy; `noul` "visit this week?" | Weekly per yard | Colony loss (55.6% in 2024–25) | Remote yards, no power or link (inference) | BeeHero, ApisProtect and others | High losses; cost cap of about $50 per hive |
| Poultry house early-warning verdict | Integrator flock supervisor | `score` respiratory or mortality anomaly; `noul` "request HPAI test now?" | Daily per house | Whole-flock depopulation vs needless test or quarantine | Biosecurity limits visits; on-farm data | Big Dutchman controllers; Alveo test (not fully researched) | ARS project; Alveo/AgriNerds network |
| Greenhouse climate and irrigation policy verdict | Grower | — | — | — | — | Source.ag, Priva, IUNU | **Weak fit (opinion):** control is moving to integrated platforms that already sit on the climate computer. |
| Conservation detection verdict | Conservation NGO, environmental-impact consultant (wind-farm bird and bat curtailment, construction ecology) | `noul` "protected species present → curtail or stop?"; `choice` species group | Per detection | Permit breach vs lost generation | Off-grid sites; satellite link only (inference) | acoupi (open source), BirdNET-based devices | Fragmented edge ecology (UCL review) |

### Gaps
- No sourced data on willingness to pay for farm alert-triage, or on dairy alert volumes in 2026.
- Irrigation scheduling and harvest-timing decision tools were not researched beyond Source.ag.
- Air-quality and noise monitoring networks (municipal or regulatory) were not researched.
- Wildlife curtailment rules (for example bat curtailment at wind farms) were not researched. They could be a strong regulated-decision hook.

## Q8. Who are the incumbents, and is anyone already shipping local typed verdicts in OT?

### Takeaway
No industrial product publicly using Kev, Jev or other `/v1/systemone` decision models was found. A search for Jev in manufacturing and maintenance returned only unrelated academic decision-theory papers. Vendors are converging on adjacent features: edge small models for advice (Rockwell), confidence-gated edge agents with audit trails (N3uron/Barbara), and AI alarm filtering (Emerson, Omnidian). The "typed, calibrated, policy-as-questions, time-stamped" niche looks open but is easy for incumbents to copy.

### Cited Findings
- **Advisory small models on HMIs:** Rockwell on air-gapped HMIs; Siemens AI Inference Server for local vision and time-series. — [IIoT World, 2026-08-19](https://iiot-world.com/artificial-intelligence-ml/slm-factory-edge-hardware-2026/)
- **Confidence-gated agent with audit trail:** N3uron + Barbara. — [ABI Research](https://www.abiresearch.com/market-research/insight/7788545-agentic-ai-with-guardrails-accelerating-op?hsLang=en)
- **Predictive maintenance with large funding:** Tractian ($130M Series D, $1.4B); Augury ($75M, $1B+). — see Q4
- **Grid vegetation and wildfire:** AiDash (reported Schneider acquisition), Overstory, Pano AI, IND Technology. — see Q5
- **Solar O&M:** Omnidian, Power Factors, Tigo, SolarEdge. — see Q5
- **Greenhouse:** Source.ag (+ Optimal), Priva, IUNU. — see Q7
- **Vision QC:** Cognex, Keyence; QMS vendors QT9, ComplianceQuest. — see Q4

### Inferences
- **Moat (opinion).** The defensible part is not the model:
  - the domain policy libraries (question sets mapped to a regulation: 192.631(e), 117.150, Annex 22, IEEE/IEC DGA guides);
  - the fine-tuning datasets drawn from customers' label exhaust;
  - the signed, time-stamped verdict record format that auditors accept.
- **Channel (opinion).** Alarm-management, CMMS and QMS vendors are natural partners or acquirers. A standalone product should probably integrate with them rather than compete.

### Gaps
- No OT or industrial product using Jev, Kev or `/v1/systemone` was found. A search on 2026-12-19 for "Jev decision model manufacturing maintenance industrial" returned only unrelated decision-theory papers. This is absence of evidence, not proof that none exists.
- Product-level details for alarm-management suites (Honeywell, Emerson DeltaV, Yokogawa, TiPS, Exida) and CMMS AI features (IBM Maximo, SAP) were not researched.

## Q9. Idea seeds (all opinion)

### Takeaway
Ranked by: a regulatory or documented-review hook, labelled history for fine-tuning, a real "must be local" reason, and an identifiable buyer with budget. Ranks 1–4 meet all four criteria; ranks 5–9 are weaker on at least one.

### Cited Findings
- Each seed's evidence is cited in Q1–Q8. No new facts are introduced here.

### Inferences

1. **Alarm-review verdict log for pipeline and SCADA control rooms.**
   - **Product:** On-premises Kev service that classifies each safety-related alarm point monthly (valid / nuisance / chattering / stale-inhibit / forced) and drafts the (e)(2) and (e)(5) review record.
   - **Buyer:** Gas distribution or transmission control-room manager; later, process plants (EEMUA/ISA-18.2) and ships (LR study).
   - **Decision:** Per point per month, plus a controller-load verdict.
   - **Why local:** SCADA data stays in OT; audit record.
   - **Incumbents:** Alarm-management suites and services (ABB benchmark service; others not researched).
   - **Cheapest test:** Get one month of an alarm/event journal plus the engineer's completed monthly review from one operator. Measure Kev-4B vs Kev-0.8B (fine-tuned) agreement and coverage at ≤5% error.
2. **Substation DGA alert triage box.**
   - **Product:** Verdict layer on existing online DGA monitors. It encodes the utility's written DGA policy as questions.
   - **Buyer:** Utility T&D asset-health team.
   - **Decision:** Fault-type `choice`, "sample oil within 7 days?" `noul`, urgency `score`.
   - **Why local:** NERC CIP and OT; substation data stays on site.
   - **Incumbents:** Vaisala, Megger and other monitor OEMs.
   - **Cheapest test:** Replay 2–3 years of one utility's online DGA readings with lab results and outcomes. Compare Kev with static IEEE/IEC thresholds on false alarms.
3. **Line-side disposition pre-screen (MRB clerk).**
   - **Product:** Takes vision-flag or out-of-spec measurements plus the part's written disposition rules and returns accept / rework / scrap / hold-for-MRB with a signed record.
   - **Buyer:** Quality manager in IATF 16949, ISO 13485 or AS9100 plants.
   - **Decision:** Per flagged part or lot.
   - **Why local:** OT network, IP-sensitive specs, line rate.
   - **Incumbents:** Cognex/Keyence (detection), QMS tools (records).
   - **Cheapest test:** 500 historical NCRs with MRB outcomes from one contract manufacturer; measure agreement and the share auto-routable.
4. **GMP deviation triage (non-critical, human-in-the-loop).**
   - **Product:** Pre-classifies new deviations (minor / major / critical; "full 211.192 investigation?"; "batch impact?"). Low-confidence cases are routed "undecided" per the Annex 22 clause 9.2 idea.
   - **Buyer:** Site QA head, CDMO quality.
   - **Decision:** Per deviation.
   - **Why local:** Validated on-prem systems, data integrity; a static, frozen model suits Annex 22.
   - **Incumbents:** QMS vendors (not researched).
   - **Cheapest test:** 300 closed deviations from one site. Measure agreement with final QA classification, and ask one QP whether Kev's probability output counts as "probabilistic" under the draft.
5. **Remote-site "dispatch or not" box (C&I solar first, then lift stations and towers).**
   - **Product:** On-site verdict box that tells comms and config faults from equipment faults using local state, and stores verdicts through outages.
   - **Buyer:** C&I solar O&M provider; small wastewater utility; towerco NOC.
   - **Decision:** `noul` truck roll / call-out; `choice` cause.
   - **Why local:** The link is down exactly when the decision matters.
   - **Incumbents:** Omnidian, Power Factors, Sensaphone, azeti and similar.
   - **Cheapest test:** Six months of alerts plus truck-roll outcomes from one portfolio. Measure avoidable rolls flagged at ≤5% missed real faults.
6. **HACCP / 117.150 CCP deviation verdict.**
   - **Product:** At each CCP deviation, proposes the affected lot range, a hold / evaluate / release recommendation, and the "minor isolated" exemption call, and writes the record at the time of the event.
   - **Buyer:** Food plant food-safety manager.
   - **Decision:** Per CCP deviation.
   - **Why local:** Plant floor, timestamp at the event.
   - **Incumbents:** SafetyCulture, OxMaint, paper logs.
   - **Cheapest test:** 100 past CCP deviation records from one plant; compare with the corrective actions actually taken.
7. **Construction exceedance attribution box.**
   - **Product:** Noise and vibration monitor add-on that attributes each exceedance to site or non-site sources, evaluates stop-work triggers, and keeps the evidence (no raw audio retained).
   - **Buyer:** Urban GC or contractor under permit or construction-management-plan limits.
   - **Decision:** Per exceedance.
   - **Why local:** Patchy site connectivity, privacy.
   - **Incumbents:** Larson Davis, Casella, consultancies.
   - **Cheapest test:** Label 200 exceedances from an existing monitor's logs with the site manager.
8. **Dairy alert triage (herd-specific policy).**
   - **Product:** Daily ranked "check list" from all sensor alerts, using the farm's own rules.
   - **Buyer:** Dairy farmer or herd vet.
   - **Decision:** `score` per alert.
   - **Why local:** Rural connectivity, OEM data silos (weak).
   - **Incumbents:** Milking-robot and collar OEMs.
   - **Cheapest test:** Three months of alerts plus treatment records from one farm.
   - Weak on willingness to pay; included because alert overload is well documented.
9. **Wayside detector trend verdict for short lines.**
   - **Product:** Combines multi-detector readings into a trend verdict (set out / inspect / continue), advisory only.
   - **Buyer:** Regional or short-line railroad.
   - **Decision:** Per train pass.
   - **Why local:** Wayside latency, audit trail for FRA.
   - **Incumbents:** Detector OEMs.
   - **Cheapest test:** Request historical hot-bearing detector data with set-out outcomes from one short line.
   - High liability; regulated.

**Not recommended for Kev (opinion):**
- BESS thermal-runaway protection, safety interlocks and any sub-second control (rules and BMS own these).
- Greenhouse climate control (integrated platforms).
- Vegetation management (cloud imagery platforms).
- US methane continuous monitoring as a near-term trigger (2026 rollback).

### Gaps
- No buyer interviews; willingness to pay for every seed is unknown.
- No access was found to public labelled datasets for alarm journals, DGA with outcomes, MRB dispositions or GMP deviations. Each test needs a design partner.
- Kev's accuracy on sensor-derived states after fine-tuning is untested in any of these domains.
