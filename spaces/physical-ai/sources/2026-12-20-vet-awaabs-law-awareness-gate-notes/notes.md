# Working notes: vetting the Awaab's Law hazard-awareness gate

- **Date:** 2026-12-20
- **Report:** [Vetting report](../../reports/2026-12-20-vet-awaabs-law-awareness-gate.md)
- **Hunter notes vetted:** [round 2, physical-hazard text](../2026-12-20-decision-hunt-notes/round-2-physical-hazard-text.md) (Hunter B, candidate 1, ranked first) and [round 2, imputed knowledge](../2026-12-20-decision-hunt-notes/round-2-imputed-knowledge.md) (Hunter A, regime 22, "Killed: crowded")
- **Method:** desk research only. I read the law and guidance myself. Three research agents worked in parallel on: (1) AI triage vendors and start-ups, (2) housing management systems, CRMs and sensor platforms, (3) enforcement, buyer and inputs. I re-opened their most decisive vendor pages myself: Mobysoft, Wordnerds, Infinity and Netcall. No buyer was interviewed and no vendor demo was taken. Model accuracy was out of scope by instruction. No personal information was used in any query.
- **Labels.** "Read" means the page or PDF was fetched and its text read, either by me or by a research agent (marked "agent"). "Snippet" means only a search summary was seen. Long PDFs were converted to text in the session scratchpad, which is temporary; the paths are below for this session only.

## 1. The law (read myself)

### Regulations

Source: SI 2025/1042, consolidated "as they will have effect from 30th November 2026". GOV.UK PDF: https://assets.publishing.service.gov.uk/media/6a54d0862467584757371e07/Awaab_s_Law_Regulations_as_they_apply_from_30_November_2026.pdf. Original made version: https://www.legislation.gov.uk/uksi/2025/1042/made.

**Scope and in-force dates**
- Reg 1: in force 27 Oct 2025. Applies to lessors of "social homes" in England, meaning leases to which LTA 1985 s.10A applies.
- Reg 3:
  - "Significant hazard": a reasonable lessor "with the relevant knowledge" would make it safe within 15 working days, but not within 24 hours.
  - "Emergency hazard": a reasonable lessor would make it safe within 24 hours.
  - "Relevant knowledge" is what the lessor "has, or reasonably ought to have, about the health and circumstances of the occupier".
  - Significant hazards cover damp, mould or fungal growth, plus HHSRS Schedule 1 paragraphs 2, 3, 14A, 18A, 21, 22, 23, 23A and 29 (from 30 Nov 2026).
  - Emergency hazards cover every prescribed hazard except crowding and space.

**The trigger**
- Reg 2: "issue of concern" means "(a) a relevant matter, or (b) a material change relating to a relevant matter of which a lessor is already aware". A "relevant matter" is anything that "is or may be" a significant or emergency hazard.
- "Becomes aware" is **not defined** anywhere in the regulations.

**The clocks**

| Reg | Duty | Clock |
|---|---|---|
| 5 | Emergency action. Condition 1: the landlord "becomes aware of an issue of concern" and "has reasonable grounds to believe" there is an emergency hazard | Investigate and complete relevant safety work within the 24-hour "emergency action period", which begins "at the time that Condition 1 begins to apply" |
| 6 | Standard investigation | 10 working days, starting the day after the landlord becomes aware. Must "take into account any information provided by the lessee or any third party" |
| 7 | Renewed investigation at the tenant's request | 10 working days |
| 9 | Written summary to the tenant | 3 working days after the investigation |
| 11 | Make safe a significant hazard | 5 working days |
| 13 | Supplementary preventative work | Begin within 5 working days, or within 12 weeks if that is not practicable |

**Enforcement-related provisions**
- Reg 18: contracting out is void.
- Reg 19: courts may order specific performance.
- Reg 21 (transitional): for hazards known before the relevant time, the clock runs only from a concern "first reported" after that time, or from a material change. Relevant times are 27 Oct 2025 for damp and mould and emergencies, and 30 Nov 2026 for the Phase 2 hazards.
- Reg 23: first review report due before 27 Oct 2030.

### Phase 2 guidance

Source: https://www.gov.uk/government/publications/awaabs-law-phase-2-guidance-for-social-housing-landlords/awaabs-law-phase-2-guidance-for-social-landlords, updated 30 Nov 2026. Read in three passes; the page is about 147k characters.

**Phase 2 hazards** (where they pose a significant risk of harm):
- excess cold and excess heat;
- falls on the level, on stairs and between levels;
- structural collapse;
- fire and explosions;
- electrical hazards;
- domestic hygiene, including personal hygiene and food safety.

**Phase 3:** "all remaining HHSRS hazards (apart from overcrowding)". The guidance gives no date.

**Section 4, how a landlord becomes aware** (quoted fragments; the fetch tool limits quote length):
- "Legal obligations begin under Awaab's Law when the social landlord becomes aware of a potential emergency or" significant hazard.
- Routes it lists:
  - "discovering a potential hazard … during a routine inspection or visit (for example, by housing officers or support staff)";
  - "conducting an investigation into a different or related hazard … (for example, by maintenance staff)";
  - "being notified by a third party, including contractors";
  - "being notified/made aware by a regulator or other body";
  - "a tenant raising an issue … or someone raising an issue on behalf of a tenant".
- Third parties: "the landlord will usually be considered to have become aware of the hazard on the date they are notified by the third party".
- Managing agents and other departments, such as an officer in another council department: this is "likely to establish the landlord's awareness" (paraphrase).
- Contractors: "is likely to depend on whether the contractor is, legally, acting as an agent of the landlord". "Landlords should take legal advice as to the status of their contractors."
- Scenario: a tenant tells a council maintenance officer. The landlord "becomes aware … when it is first reported by the tenant to the maintenance officer". "It is the landlord's responsibility to have internal procedures established for reporting and escalation."
- Sensors: "Risk notifications generated by environmental monitoring systems" do not "in themselves" necessarily make the landlord aware. Consistent readings should still prompt timely investigation (paraphrase).

**Triage and records**
- "Social landlords must use all available information to determine if the hazard is potentially a significant" one (s.1.4). Triage "is not a separate step in the timeframes".
- "We recommend that landlords have in place robust knowledge and information management processes." Landlords should "keep clear records of all attempts to comply".
- The 24-hour emergency clock "starts as soon as a landlord becomes aware". Other clocks usually begin the day after the trigger.

**Enforcement**
- Breach of the implied term is actionable in the courts. Remedies are specific performance, damages and costs. "Awaab's Law does not provide for fines."
- The Housing Ombudsman adjudicates disputes about compliance.
- The Regulator of Social Housing does not determine individual complaints. It assesses landlords against the Safety and Quality Standard.
- Defence of all reasonable endeavours under s.10A(5).
- The Pre-Action Protocol for Housing Conditions Claims applies.

**Not mentioned:** councillors, MPs, complaints and social media as routes; IT systems. The guidance does mention data protection of tenant health information.

### Phase 2 triage guidance

Source: https://www.gov.uk/government/publications/awaabs-law-phase-2-hazards-guidance-for-social-landlords/awaabs-law-phase-2-guidance-to-support-triaging-of-hazards, updated 30 Nov 2026.
- The test is whether a reasonable landlord would make the hazard safe in 24 hours or 15 working days.
- It gives prompt questions for each hazard and says to take vulnerabilities "at face value".
- Isolated mould with no wider issues is "not usually" in scope.
- No IT, scripts or software are mentioned. It does not say who triages or which routes.

### PRS extension and phasing

- GOV.UK press release, 8 Oct 2026: https://www.gov.uk/government/news/clampdown-on-dangerous-homes-to-protect-more-tenants-and-families.
  - Consultation open until 18 Dec 2026 on extending Awaab's Law to private renters, temporary accommodation, care leavers' accommodation and supported housing.
  - The outcome "will set the timescale".
  - Coverage could rise from about 4M to about 9M homes.
  - Phase 2 starts 30 Nov 2026; Phase 3 is due in 2027.
  - Renters' Rights Act fines of up to £7,000 apply to landlords who fail to act on serious hazards.
- Trowers, 26 Oct 2026: https://www.trowers.com/insights/awaabs-law-in-the-private-rented-sector-the-governments-consultation. Consultation 9 Oct to 18 Dec 2026, "as part of the Renters' Rights Act 2025". No date for the private rented sector.
- Search summary only: Homeless Link says the consultation assumes PRS phases in 2028, 2029 and 2030. Norton Rose Fulbright says no earlier than 2027.

## 2. Enforcement and pain

### Housing Ombudsman, Awaab's Law Insight Report (Issue 20, published 2 Dec 2026)

Source: https://www.housing-ombudsman.org.uk/app/uploads/2026/11/Awaabs-Law-Insight-Report-December-2026.pdf. Read: the agent extracted the text and I re-read the key passages.

**Scope and headline results**
- 55 determinations (60 made, 5 under review) up to 31 Jul 2026. All were higher-risk cases; 84% concerned condensation, damp and mould.
- "Awaab's Law only applies if the landlord knows about a potential emergency or significant hazard. The information can come from any source."
- In 78% of cases the landlord did not show it met any requirement; 15% met some and 7% met all.
- "Things most often went wrong from initial triage … Both service delivery and complaint handling teams failed to recognise a potential Awaab's Law case."

**Triage and information**
- Triage: in 36 cases (65%) landlords "had not linked the information they received to the potential for an Awaab's Law hazard".
- In 25 cases (45%) the landlord did not recognise a possible material change.
- In 21 cases the household was vulnerable and "the information was documented but not used".
- "Information that residents provide during any contact might indicate a potential Awaab's Law hazard."

**Case examples**
- Case study 2: a councillor wrote on 2 Dec 2025 and the MP said he was "horrified". The landlord "thought the Awaab's Law requirements might only apply after it had raised a damp and mould repair".
- Case study 1: a hospital letter about a severe mould allergy was not considered.
- An operative's inspection report noted 3 dehumidifiers running, visible damp and mould, and "high humidity which needed urgent investigation". There was "no evidence that the operative or landlord's other staff acted on this information".

**Process failures**
- Records were missing in 55% of cases and unclear in 47%.
- 82% of complaint responses had no Awaab analysis.
- Contractors delayed work in 20% of cases.
- There was no ownership in 27%.

**Context**
- In 80% of damp and mould cases the resident first reported before the law took effect.
- Councils had 47% of determinations against 35% of stock. They met no requirements in 88% of cases, against 69% for housing associations.
- 49% of cases were inside the M25.
- The chart's top failure is "Failure to identify Awaab's Law applied".
- Remedies proposed are triage, records, ownership and training. No technology is proposed.

### Other Ombudsman sources (agent)

**Landlord expectations page**: https://www.housing-ombudsman.org.uk/centre-for-learning/key-topics/awaabs-law/expectations/. Undated, © 2026; I read it.
- A complaint can raise a potential hazard or material change; the Awaab and complaint timescales run "concurrently".
- The Ombudsman checks "whether it recognised Awaab's Law might apply".
- Evidence sought includes call and email records and system notes.

**Annual Complaints Review 2025-26**: via Local Government Lawyer, 15 Sep 2026, https://localgovernmentlawyer.co.uk/housing-law/397-housing-news/101683-housing-ombudsman-hails-real-progress-as-annual-review-reveals-lower-proportion-of-complaints-being-upheld (read by agent).
- 8,783 determinations; 62% upheld.
- 470 severe maladministration findings, down from 714.
- £4.8M compensation, averaging £703 per upheld case.
- Damp and mould make up 34% of repairs complaints.
- Asks landlords to audit whether complaints teams identify Awaab cases.

**Annual Complaints Review 2024-25**: https://www.housing-ombudsman.org.uk/annual-complaint-review-reports/annual-complaints-review-2024-25/ (read by agent). £5.4M compensation, "over 40%" for leaks, damp and mould. 418 findings on information and data management.

**KIM Spotlight "On the record"**, May 2023: https://housing-ombudsman.org.uk/wp-content/uploads/2023/05/KIM-report-v2-100523.pdf (read by agent).
- Two in three maladministration findings had information failings.
- Repair logs record "an operative's visit but not what they did".
- 93% of 315 complaint handlers had data problems.
- In one case, all information was held on the contractor's databases.

**Learning from Severe Maladministration**, Oct 2025: https://www.housing-ombudsman.org.uk/app/uploads/2025/10/Severe-maladministration-publication-October-2025.pdf (read by agent).
- In most cases the landlord already knew; the failure was in acting.
- GP letters appear in the Stoke (202416992) and Ealing (202411436) cases.

**Individual decisions** (read by agent):
- **Sanctuary 202427340** (7 Aug 2025): https://www.housing-ombudsman.org.uk/decisions/sanctuary-housing-association-202427340/. Damp and mould raised at a 2022 visit; the operative took photos; there was "no evidence the landlord took any steps". Severe maladministration, £2,464.22. Pre-Awaab.
- **Hull 202537227** (26 Mar 2026): https://www.housing-ombudsman.org.uk/decisions/kingston-upon-hull-city-council-202537227/. A tenancy officer's visit was captured and an inspection followed 3 weeks later. The failures came later.
- **Sanctuary 202519852** (29 Jan 2026): https://www.housing-ombudsman.org.uk/decisions/sanctuary-housing-association-202519852/. A report made during another repair was captured; the inspection was late.

**Awaab Ishak Prevention of Future Deaths report**, Nov 2022: https://www.judiciary.uk/wp-content/uploads/2022/11/Awaab-Ishak-Prevention-of-future-deaths-report-2022-0365_Published.pdf (read by agent).
- Health visitor letter dated 9 Jul 2020; RBH inspected on 14 Jul 2020 and confirmed mould.
- No treatment followed because of RBH's disrepair-claim policy.
- None of the five matters of concern is about how information was routed.

### Regulator and claims (agent)

**Regulator of Social Housing**
- Haringey C4, 28 Oct 2026 (via Local Government Lawyer): https://www.localgovernmentlawyer.co.uk/housing-law/397-housing-news/102077-regulator-of-social-housing-hands-london-borough-lowest-possible-consumer-grade-after-catalogue-of-serious-failings
- Kirklees and Kingston C3, 14 Oct 2026: https://www.gov.uk/government/news/rsh-gives-two-local-authorities-a-c3-consumer-grade
- LGC, Sep 2026 (snippet): 48 of 54 landlords failing after first inspection are councils. https://www.lgcplus.com/services/housing/why-some-councils-have-missed-housing-standards-02-09-2026/
- I did not get a complete count of C3 and C4 grades that cite damp and mould.

**Claims and legal costs**
- FCA interim report, via Inside Housing Management, 15 Dec 2026 (I re-read it): https://management.insidehousing.co.uk/home/interim-fca-report-finds-firms-handling-housing-disrepair-claims-may-have-financial-incentive-to-prolong-disputes-100066
  - About 61,000 disrepair claims were handled by professional representatives in 2025, up 88% since 2022.
  - **Correction to the agent's summary:** it is the *tenants* who "retained only 56%" of a representative £2,000 award after success fees and insurance.
  - The final report is due May 2027.
- Pabla + Pabla FOI study, 10 Nov 2025: https://localgovernmentlawyer.co.uk/housing-law/397-housing-news/98988-housing-condition-claims-against-councils-rise-nearly-400-in-five-years-report. 81 responses; claims up 392% and legal costs up 427% over five years. A claimant firm's work.
- Lambeth Lib Dems, 14 Aug 2026 (partisan, based on draft accounts): https://www.lambethlibdems.org.uk/news/article/lib-dems-reveal-shocking-cost-of-housing-disrepair-in-lambeth. £35.1M in disrepair costs for 2025/26.
- Clyde & Co, 27 Aug 2026: https://www.clydeco.com/en/insights/2026/08/awaab-s-law-phase-2-the-next-compliance-challenge. Expects a rise in claims that test procedural compliance; clocks run from "notification or discovery".

### Government and sector surveys (agent)

- **Test and Learn executive summary**, 13 Jul 2026: https://www.gov.uk/government/publications/awaabs-law-phase-1-test-and-learn-research-report/awaabs-law-test-and-learn-research-report-executive-summary-accessible-version
  - 35 landlords.
  - Clock-start triggers were described as "subjective or insufficiently defined".
  - Reported limits: IT interoperability, surveyor and trade shortages.
  - Some landlords over-categorise cases as emergencies.
- **Housemark pulse**, via Inside Housing Management, 12 Feb 2026: https://management.insidehousing.co.uk/news/landlords-complying-with-awaabs-law-but-facing-challenges-in-consistency-and-capacity-survey-finds-95896
  - 154 landlords.
  - Median 17 emergency hazards per 1,000 homes, ranging from 0 to over 150.
  - Emergencies resolved within 24 hours fell from 71% to 56%.
- **Housemark May 2026**, via HCR Law, 29 Sep 2026: https://www.hcrlaw.com/news-and-insights/navigating-the-reality-of-awaabs-law-year-one-in-social-housing/. About 57% agree their IT can collect and report Awaab data.
- **Phase 2 impact assessment**: https://assets.publishing.service.gov.uk/media/6a68b3caa5debd9e92d5c2c3/Awaabs_Law_phase_2_final_stage_impact_assessment.pdf
  - £190.2M present-value cost; IT costs not monetised.
  - 11.2M non-emergency repairs a year.
  - 1,581 stock-holding registered providers (1,353 private, 228 councils).
  - About 8,000 housing officers (its estimate).

## 3. Incumbents

### Pages I re-opened

| Vendor | What I confirmed | Source |
|---|---|---|
| **Mobysoft PropertySense** (formerly RepairSense) | "Natural language processing of unstructured repairs job logs and notes"; "Hazard tracking against Awaab's Law statutory timescales"; "Identifies hidden risk in homes with little tenant contact"; connectors for MIDAS (SQL), Microsoft Dataverse, Salesforce and Aareon; trained on 7M jobs; chargeable proof of value. Service definition 16 Oct 2026, pricing 3 Dec 2026, judging by the file names | https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/782269837224420 |
| **Wordnerds** (homepage) | "Pre-built frameworks for TSM, Awaab's Law, Consumer Duty and ORR reporting". Housing customers: Sovereign Network Group, Guinness. Sources: surveys, complaints, reviews, contact-centre calls, social media | https://wordnerds.ai/ |
| **Wordnerds** (blog, 23 Mar 2026, updated 22 Jun 2026) | A tenant safety early-warning system that "scans every free-text field for hazard language"; "the clock starts the moment a hazard is raised on any channel"; "audit-ready metadata". Channels: TSM and transactional surveys, emails, call notes, live chat, social media. **No staff or officer notes named.** Offered as a diagnostic, then a 90-day pilot on historic data | https://wordnerds.ai/blog/benchmark-series-4/ |
| **Infinity BRIKHousing** (Dynamics 365 housing management system) | AI Smart Assistant "reads and understands every inbound message, whether it's email, survey, web form or a social media message"; categorises damp and mould; no Awaab mention. Damp and mould module "spots damp and mould mentions automatically" but quotes the old draft timescales (14 days and 7 days) | https://www.infinitygroup.co.uk/housing-management-system/ai-smart-assistant ; https://www.infinitygroup.co.uk/housing-management-system/damp-and-mould/ |
| **Netcall Liberty** (triage page) | "The right statutory clock starts automatically", with 24-hour and 10-working-day clocks; reports are checked against the housing management system | https://www.netcall.com/presentations/from-first-report-to-full-compliance/the-triage/ |

### Agent findings (read by agent unless marked)

**Readers of tenant contact and repair text**
- **Netcall intake page**: reads "incoming tenant correspondence … from any channel". https://www.netcall.com/presentations/from-first-report-to-full-compliance/the-intake/. Tenant Hub: https://www.netcall.com/industries/housing/tenant-hub/. Netcall claims 100+ councils and 40+ housing associations; the named housing customers are Scottish.
- **Made Tech Hazard Case Management** (G-Cloud 15): https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/700063/798472290864771-service-definition-document-2026-01-26-0939.pdf
  - Automatically assigns emergency, significant or out of scope "based on report data and household health information".
  - Has an SLA dashboard.
  - Cases come from the portal, the repairs system or manual entry.
  - AI writes tenant summaries from operative notes.
  - Customer: Barking & Dagenham (snippet).
- **Puzzel at L&Q** (updated 7 Jul 2026): https://www.puzzel.com/blog/lq-conversational-intelligence. Trackers flag damp and mould on every call; L&Q "is now extending Conversational Intelligence to email and digital channels".
- **Avoira Xdroid** (Sep 2025): https://avoira.com/wp-content/uploads/2025/09/Xdroid-Social-Housing-1.pdf
  - Calls only.
  - Captures "sub-reasons", such as mould mentioned on a rent call.
  - Customers: Thirteen, Barking & Dagenham.
- **askporter**: https://www.askporter.com/mould-agent ; https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/753344928232650 ; Property Week, 13 Feb 2024: https://www.propertyweek.com/insight/askporters-till-eichenauer-asks-if-ai-can-stop-the-menace-of-mould/5128650.article
  - Tenant-facing intake only: WhatsApp, SMS, email, webchat and voice.
  - Customers: L&G Affordable Homes; Taff (Wales).
- **Leading AI complaints app**: https://www.leadingai.co.uk/blog/complaints-handling/
  - Reads complaint emails, letters and call notes.
  - Splits multi-issue complaints, damp and mould included.
  - No Awaab flag.

**Not text readers**
- **Cotality**: an Awaab's Law guide for lenders and surveyors only; no product (snippet). https://www.cotality.com/uk/resources/awaabs-law-a-guide-for-lenders-and-surveyors
- **AI-DOMP**: building data and IoT; beta; no text. Housing Today, 13 Aug 2025: https://www.housingtoday.co.uk/buildings-design-and-specification/ai-domp-moves-into-beta-leeds-becketts-ai-platform-for-mould-prevention-enters-real-world-trials/5137589.article

**Housing management systems**
- **NEC**: 135 customers and 3M homes. https://www.necsws.com/solutions/housing-management-solution/
  - The Wolverhampton damp model uses structured data. Government Transformation, 19 May 2025: https://www.government-transformation.com/data/ai-enables-early-response-to-damp-and-mould-risk-at-wolverhampton-homes
  - "Silences" in note-pad entries. Housing Technology, Jan 2023: https://www.housing-technology.com/the-silences-in-the-system-predicting-and-preventing-damp-and-mould
  - Free-text vulnerability information is "buried in the case history where no system can flag it". Inside Housing Management, 9 Nov 2026: https://management.insidehousing.co.uk/home/awaabs-law-phase-2-is-a-data-challenge-not-a-logistics-one-99325
- **Aareon**: Aidenn Repairs and Compliance, and Aareon AI; no reading of notes. https://www.aareon.co.uk/solutions/aareon-ai. Its "statutory clock" piece says the clock should start "from a system event you can evidence rather than a note someone meant". Housing Technology, Sep 2026: https://www.housing-technology.com/the-statutory-clock-is-ticking/

**Landlord pilots and other tools**
- **Active Housing (Southern Housing)** and **Spotr (Stonewater)**. Inside Housing Management, 10 Nov 2026: https://management.insidehousing.co.uk/insight/ai-triage-and-fault-spotting-drones-social-landlords-race-to-innovate-ahead-of-awaabs-law-phase-2-99545
  - Active Housing: an algorithm in the app decides emergency or significant and "starts the clock ticking".
  - Stonewater wants to make non-technical staff "hazard-spotters" using photos.
- **Totalmobile**: summarises property history for operatives; no hazard detection. https://www.totalmobile.com/?p=34191
- **Converse360**: intake automation; Sep 2025. https://www.housing-technology.com/regulatory-compliance-via-intelligent-automation/
- **Infinity contact centre**: https://www.housing-technology.com/putting-ai-in-your-contact-centre/
- **FourNet**: Nov 2025. https://www.housing-technology.com/digital-transformation-awaabs-law/
- **CHP**: Salesforce case management; Nov 2025. https://www.housing-technology.com/chps-salesforce-solution-for-awaabs-law/
- **Moat**: XGBoost model on structured data; Mar 2026. https://www.housing-technology.com/moats-early-warnings-for-damp-mould-through-ai
- **Notting Hill Genesis**: trial of Gemini and OpenAI on photos. Inside Housing Management, 20 May 2025: https://management.insidehousing.co.uk/learning-and-development/tackling-damp-and-mould-using-ai-91286
- **Cambridge PRISM**: proof of concept using "logs of tenant contacts"; 22 Jun 2026. https://www.cam.ac.uk/research/news/ai-system-could-predict-safety-problems-in-social-housing-before-they-happen

**Sensors**
- **Aico HomeLINK**: 146,449 live gateways and 821,043 live connected devices (fetched 20 Dec 2026). https://aico.co.uk/homelink
  - Case Management (leaflet dated Apr 2025) stores tenant correspondence but does not classify it. https://www.aico.co.uk/homelink/wp-content/uploads/2025/06/HCM-Leaflet-DIGITAL.pdf
- **Switchee**: "over 130 housing providers". https://switchee.com/. About 35,000 properties (Big Issue, 6 Aug 2024): https://www.bigissue.com/news/housing/awaabs-law-damp-mould-social-housing-ai
- **Plentific–Switchee integration**, Apr 2026: https://www.housing-technology.com/iot-based-damp-mould-monitoring-from-plentific/
- No vendor was found combining sensor data with free-text awareness.

**Absences after light search**
- Nothing relevant found: MRI (Agora is for leasing), Orchard, Capita OHMS and Capita One, Kirona, Civica beyond a brochure case module, Salesforce Agentforce, Genesys, NICE, Granicus, Content Guru, Voicescape, NEC "Optimi".
- **Not checked** (the shared search quota ran out): Vericon, Wondrwall, Lettable, Airthings, Kerv, Hitachi Solutions, Fivium, Housemark tools, Gladstone, Unify, Mears, Wates, Sopra Steria.
- Engage-Me (https://www.engage-me.io/awaabs-compliance), Enghouse (403) and Capita (bot check) were read only in part or seen as snippets.

## 4. Buyer and inputs (agent)

**Buyer numbers**
- 228 private registered providers own 1,000+ units: 17% of providers and 96% of stock. Total stock 3,339,425 units at 31 Mar 2026. Page updated 30 Oct 2026, and I re-read it: https://www.gov.uk/government/statistics/private-registered-provider-social-housing-stock-and-rents-in-england-2025-to-2026/private-registered-providers-stock-and-rents-in-england-summary-key-facts
- 162 councils hold a Housing Revenue Account (snippet).
- Total social homes about 4.6M: 3.0M housing association and 1.6M council (agent).

**Price anchors**
- Salix Homes / Switchee: £130k for 12 months, direct award via PfH, 21 May 2026 (read by agent). https://www.locarla.com/insight/awards/thursday-21-05-2026-awards/
- SafetyCulture damp and mould software: £72k excluding VAT over 2 years. Snippet; the Find a Tender page returned 403.
- An older Mobysoft damp module: £5 per unit per year. Snippet; the listing now returns 404.

**Procurement**
- Housing associations are generally contracting authorities under the Procurement Act 2023 (PfH, undated): https://www.procurementforhousing.co.uk/article/is-your-housing-association-subject-to-the-procurement-act-2023
- Sub-central threshold £207,720 from 1 Jan 2026 (PPN 023): https://www.gov.uk/government/publications/ppn-023-2026-threshold-amounts/ppn-023-2026-threshold-amounts-html

**Who signs** (thin evidence):
- head of digital delivery (CHP);
- repairs and maintenance manager (Greatwell, Mobysoft);
- chief information officer (Notting Hill Genesis);
- customer insights manager (Guinness, Wordnerds; snippet).

No procurement notice names a budget owner.

**Inputs**
- **Data standard**: the MHCLG/HACT data standard (20 Aug 2025) records how a request was raised; it is not described as having an awareness-date or route field. https://mhclgdigital.blog.gov.uk/2025/08/20/delivering-a-data-standard-to-support-awaabs-law-in-social-housing/
- **Commentary**: Ashfords (23 Jan 2026) says awareness is "quite broad": housing officers on visits, maintenance staff, contractors, the fire service, solicitors, support workers, neighbours. https://www.ashfords.co.uk/insights/articles/seven-top-tips-for-compliance-with-awaabs-law
- **Where data sits**: no direct evidence was found on whether operative notes sit in contractor job systems or in the landlord's housing management system. The KIM report and the Insight Report both describe contractor-held records and poor sharing.

## Reasoning notes

- **The legal hook is the strongest of the 27 vettings.** The regulations hang every clock on "becomes aware" and do not define it. The guidance names housing-officer and support-staff visits, and maintenance staff on another hazard, as routes. The Ombudsman says information "can come from any source" and checks whether the landlord "recognised Awaab's Law might apply". The duty to look is real.
- **The "prefer not to know" doubt is weaker here than elsewhere.** Awareness through an employee is the landlord's awareness, so the clock has already started whether or not anyone reads the note. A gate surfaces a breach that already exists; it does not create one. The notes are already disclosable in a claim. This is my opinion, not legal advice.
- **The pain is real but mostly on the core channels.** Most recognition failures in the Insight Report sit in the resident's own repeat contacts and complaints. The material-change cases, the councillor and MP letters and the hospital letter are mostly the complaint channel. Only the operative inspection report is a staff-note miss. Both verified non-repairs-route decisions were captured. Awaab Ishak's case was not an awareness failure.
- **The material change is the hardest decision type.** It needs the open case history as well as the item. That favours whoever holds the case history: the housing management system or Mobysoft.
- **Incumbent coverage by route:**

| Route | Who covers it |
|---|---|
| Calls | Xdroid, Puzzel, Netcall |
| Tenant email, web and chat | Infinity, Netcall, askporter, Wordnerds, Converse360 |
| Complaints text | Wordnerds, Leading AI; partly Infinity |
| Social media | Wordnerds, Infinity |
| Operative and repair job notes | Mobysoft (NLP), partially |
| Housing-officer visit notes, tenancy-sustainment and ASB case notes, inbound third-party letters to non-repairs teams | **Nobody found** |

- **The register is commodity.** Made Tech, Netcall and Active Housing already assign emergency, significant or out of scope and start clocks.
- **Buyer estimate.** 228 large housing associations plus about 160 councils gives about 390 buyers, holding about 4.8M homes. At £0.50–2 per home a year for a staff-notes gate, the UK ceiling is roughly £2–10M a year. This is an estimate; the price band is my assumption, anchored below Mobysoft's older £5-per-unit damp module (snippet).
- **D-003.** A text model over human notes is not a gadget or retrofit. Pairing it with sensors does not help:
  - the guidance says sensor alerts are not in themselves awareness;
  - HomeLINK (about 146k gateways) and Switchee (130+ providers) own the sensor interpretation and its workflow integrations, and HomeLINK already stores tenant correspondence in its case tool;
  - a fused product would be a feature request to HomeLINK.
