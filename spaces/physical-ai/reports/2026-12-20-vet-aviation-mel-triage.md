# Aviation MEL triage does not survive vetting: a funded start-up already ships it at JetBlue, two of its three decisions are written rules, and the costly errors come from fault diagnosis

- **Space:** Physical AI (scope fit assessed in this report)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict (opinion): do not add to the potential-ideas list.** Zymbly, a Y Combinator start-up, went live at JetBlue on 2026-12-10 doing this exact job: it checks whether a write-up can be deferred, finds the MEL item, pulls the O and M procedures and fills the form for the maintenance controller [L01, L02].
- **Only one of the three decisions needs judgment.** The O and M procedures are printed in the chosen MEL item. Who may extend a deferral is a fixed rule: the operator may extend category B and C items once and must tell the FAA within 24 hours; anything else goes to the FAA [L09, L10].
- **The expensive errors are not text-matching errors.** In the largest penalty case found (American Airlines, US$4.1M proposed), technicians deferred without finding the real fault. FAA guidance reserves that diagnosis for qualified maintenance staff [L11, L14].
- **The pain figure is unsupported and points at tracking.** The US$1.2M per 40 aircraft claim has no source on the vendor's page and describes expired deferrals, which tracking software already handles [L16].
- **Local and open weights do not matter here.** A deferral needs maintenance control and the maintenance system, so it needs a link. No rule was found asking for pinned model weights [L01, L19].

## Question

Can a third party earn money with a small, local decision model that reads a pilot's or mechanic's defect write-up and the operator's Minimum Equipment List (MEL), then decides whether the defect can be deferred, which procedures apply and who must approve an extension? The buyers proposed are regional airlines, Part 135 charter operators and business-aviation repair shops with 10–100 aircraft.

The brief was adversarial: try to kill the idea with evidence gathered today. The idea is Opportunity 15 in the [Gemini Deep Research output](../sources/2026-12-19-gemini-kev-opportunities-notes/gemini-output.md). Scoring follows [FRAMEWORK.md](../../../FRAMEWORK.md). Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-aviation-mel-triage-notes/notes.md).

## Findings

### 1. Method and limits

- Desk research only, one day, 24 web searches and about 25 pages opened. No operator, vendor or regulator was interviewed.
- Most pages were read through a summarising fetch tool, so quotes are short. Two FAA documents were downloaded and read as text. Items seen only in search summaries are marked "snippet".
- "Not found" means not found in this search, not proven absent.
- Kev model facts were not re-checked; they come from the Gemini output.
- Regulatory readings are mine and are not legal advice.

### 2. Incumbents: the decision is already sold

- **Zymbly ships the whole flow at an airline.**
  - A JetBlue technician logs a discrepancy by photo, voice or typing on an iPad.
  - The tool checks whether it can be deferred, identifies the MEL reference number and pulls the O and M procedures.
  - It fills the MEL form and sends it to the maintenance controller, who submits it with a control number from the Trax maintenance system. A dispatcher concurs where needed.
  - JetBlue says "there's a human in the loop all the time" [L01].
- **Zymbly is built to sit on top of the incumbent systems.** It links to the operator's maintenance system, manuals and operations data, and hires forward-deployed engineers. It says 75–80% of the work carries over between customers [L01, L02].
- **AIXI has coded Southwest's defect text since 2022.** It classifies every defect and non-routine item for about 800 aircraft and claims 95% accuracy. Its vendor page lists "MEL procedure recommendations" [L03, L04].
- **The maintenance-system vendors are adding assistants.** Swiss-AS said its AMOS assistant will retrieve from the MEL (snippet; not confirmed as shipped). Veryon launched four agents in May 2026, none for MEL matching [L05].
- **On Airbus types the match is largely a lookup.** Airbus teaches crews to enter the MEL from the cockpit alert title (snippets; article body not readable) [L06].
- **Nothing was found for TRAX, CAMP, Ultramain, Traxxall, Ramco or IFS** on AI matching of defects to MEL items [L05].

The Gemini output's incumbent check ("the free-text snag-to-MEL judgment step remains manual") was true of the tracking vendor it cited. It is no longer true of the market.

### 3. The rule: who decides, and what is left to decide

- **The regulations place the decision on people.** Take-off with inoperative equipment needs an approved MEL, an operations-specification authorisation, crew access to the MEL and operation under its conditions [L07]. The operator, pilot in command and dispatcher "are all responsible" for airworthiness at release [L08].
- **O and M procedures follow from the item.** The "(M)" and "(O)" symbols mark required procedures, which are printed in the MEL or referenced from it [L09]. Once the item is chosen, this is retrieval.
- **Extension authority is a rule.**
  - The operator may approve one extension for category B and C items only, and should notify the FAA within 24 hours.
  - Category A and D items, and any second extension, need the FAA [L10].
  - The EU rule is similar: a one-time extension for B, C and D under an approved procedure (snippet) [L10].
- **Diagnosis is reserved.** "Only qualified maintenance personnel may perform troubleshooting or fault diagnosis necessary to determine suitable MEL relief" [L11].
- **No approval path for a suggestion tool was found, and no ban.** AC 120-125 says nothing about software. Electronic logbooks are authorised through OpSpec A025 (snippet). FAA and EASA AI papers are non-binding and do not address operator maintenance tools (snippets) [L12].

So the model's only real judgment is the first question: does this write-up match a deferrable item? The other two belong in ordinary code.

### 4. Pain: real, but in diagnosis and interpretation

- **Wrong deferrals do draw penalties.**
  - American Airlines, 2008: US$4.1M and US$325K proposed over two MD-83s and 58 flights [L14].
  - AirTran, 2011: US$250K. Centurion, 2013: US$66K (snippets) [L15].
- **The cause in the biggest case was skipped troubleshooting.** Technicians "did not check the actual fault"; it was a radio altimeter, deferred as an autopilot item [L14]. A text model that reads the same write-up would suggest the same wrong item (opinion).
- **Safety reports describe unclear MEL wording.** NASA's reporting system says "Mistakes are common", with maintenance, maintenance control and dispatch reading the same item differently [L13]. Business-aviation "gotchas" are misread rules and wrong manufacturer interpretations [L13]. A model trained on past choices inherits those readings (opinion).
- **JetBlue's stated pain was waiting time.** Technicians were on hold with maintenance control to defer an item [L01]. That is a workflow problem at a large airline with a central control desk.
- **No public number was found** for wrong-item rates, deferrals per aircraft or MEL-related grounding cost. The 2026 Southern Airways Express case (US$263,750, 29 flights with a faulty autopilot) does not mention the MEL [L15].
- **The vendor figure is about expiry.** Oxmaint gives no source for US$1.2M or "6 in 10", and describes the US$1.2M two different ways on one page [L16]. Expiry tracking is required by the FAA-approved management program and is what tracking software does [L09].

### 5. Buyer: the proposed segment is thin

- **Most charter operators are too small.** About 1,800 Part 135 certificates exist; 87% have fewer than 10 aircraft [L17]. That leaves about 230 with 10 or more (my arithmetic).
- **Small fleets have no hold queue.** The Director of Maintenance or a mechanic looks the item up directly (opinion; no source found).
- **The only purchase found is by a large airline.** No AI MEL tool sale to a 10–100 aircraft operator was found, and no price for one [L01, L17].
- **The channel is owned.** The write-up lives in the tech log and maintenance system. A new entrant must integrate with each one, as Zymbly does with Trax [L01].

### 6. Offline and open weights: not a real reason

- The crew must already have the MEL before flight [L07]. Tech-log apps advertise offline modes (snippet) [L19].
- A deferral is not complete on the aircraft. It needs the controller and a control number from the maintenance system [L01].
- No source says line stations lack connectivity. No rule or guidance was found that asks for pinned model weights [L12, L19].

### 7. Data and labels

- **Operators do share tech-log data with start-ups.** Southwest gave AIXI six years of history; JetBlue gave Zymbly manuals and operations data [L01, L03]. Both are large airlines. Zymbly says customer data is not used for training [L02].
- **Text classification of tech logs is hard without one operator's deep history.** On public FAA reports from 97 operators, a baseline reached 51% top-1 accuracy over 306 classes, and its 90% confidence sets averaged about 41 labels [L18]. Southwest's own first attempt failed before AIXI reached its claimed 95% on one airline's data [L03].
- **Small fleets may not have enough labels.** At an assumed 20–100 deferrals per aircraft-year, a 10-aircraft fleet has 200–1,000 a year across hundreds of MEL items (estimate; no public rate found). MELs differ by operator and type, so labels do not pool.
- **The MEL will not fit the model.** Kev-4B is unvalidated past 8,192 tokens (Gemini output). A retrieval step must first pick the excerpt, and that step is the match (opinion).

### 8. Scope fit

The idea is a text decision on logbook entries. It involves no robot and no sensing device, so it falls outside the Physical AI scope in D-003 and the two active spaces in D-002 ([DECISIONS.md](../../../DECISIONS.md)). Adding it would need a new scope entry there. None is proposed, because the recommendation is not to add it.

### 9. Scorecard

For maintenance control and Directors of Maintenance at operators with 10–100 aircraft, matching a defect write-up to an MEL item causes delay and, when wrong, penalties. Today they look the item up by hand in the approved MEL and track it in maintenance software. The proposal is a third-party local decision model.

| Criterion | Assessment | Evidence / date | Confidence |
| --- | --- | --- | --- |
| Pain and frequency | 3. Wrong deferrals are penalised and safety reports call mistakes common, but no rate or cost is public and the largest case was a diagnosis failure | L13, L14, L15, L16; desk research, 2026-12-20 | Low: old enforcement cases; no data for the 10–100 segment; no interviews |
| Buyer and budget | 2. One large airline bought; no purchase or price found in the proposed segment; 87% of charter certificates are under 10 aircraft | L01, L17; desk research, 2026-12-20 | Low: one deployment; fleet-size data has known errors |
| Product advantage | 2. Zymbly ships the same flow inside the incumbent workflow; two of three decisions are rules; local weights add nothing found | L01, L02, L04, L09, L10; desk research, 2026-12-20 | Medium: trade-press account of a live deployment plus primary FAA text; no accuracy data for anyone |
| Acquisition and distribution | 2. Needs integration with each tech log and maintenance system; the vendors are adding their own assistants | L01, L05; desk research, 2026-12-20 | Low: channel interest untested |
| Economics | U | No price or cost data found | No evidence |
| Feasibility and delivery | 2. Per-operator MELs and thin labels in small fleets; public-data baseline is 51%; right item depends on diagnosis by qualified staff | L03, L11, L18; desk research and estimate, 2026-12-20 | Low: no test of MEL matching exists; label volume is assumed |
| Repeat demand and expansion | U | None | No evidence |
| Founder advantage | U | No founder evidence in the repo for aviation maintenance | No evidence |

Scores are not summed. Three dimensions are unknown.

### 10. Critical risk and next test

**Critical risk:** the one judgment in the idea is already sold by a funded start-up with a live airline reference, working inside the maintenance system. What that product cannot fix, a wrong diagnosis behind the write-up, a text model cannot fix either.

**Next test (only if the owner wants to keep the idea alive):** five calls in two weeks with Directors of Maintenance or maintenance-control managers at operators with 10–100 aircraft (regional, Part 135, fractional). Ask about the last 12 months: how many deferrals, how many wrong-item findings from audits or the FAA, minutes per deferral, whether their software vendor or Zymbly has pitched them, and whether they would export write-ups paired with MEL items.

| | Threshold (set in advance) |
|---|---|
| Pass | At least 3 of 5 name a wrong-item finding or a measured delay cost from the matching step; and at least 1 will export 1,000 or more write-up and MEL-item pairs; and none is trialling a vendor tool for it |
| Kill | 1 or fewer of 5 name such a finding or cost; or most say the problem is parts, tracking or diagnosis; or none will share data |
| If passed, replay test | On one operator's held-out write-ups: top-1 item accuracy of 90% or more, and no no-go defect marked deferrable at the chosen threshold. Anything less is a kill |

### 11. Recommendation (opinion; the owner decides)

**Do not add to POTENTIAL-IDEAS.md.** It fails the first lesson test: an incumbent now makes the decision. It also has no reachable buyer shown in the proposed segment, an unsupported pain figure, and a local-weights argument that does not hold.

No reshaped version is proposed. The nearest reshape, a wrong-deferral audit of past records for small operators, has no evidence of a payer and is still outside scope.

No DECISIONS.md entry is proposed. A scope entry would be needed only if the owner chooses to pursue it.

### 12. Check of Gemini's claims

| Gemini claim | Result | Note |
|---|---|---|
| Vendor Oxmaint estimates US$1.2M a year in expired-MEL losses for 40 aircraft; about 6 in 10 MEL groundings trace to expiry | Confirmed as vendor text; unsupported | No source on the page; US$1.2M is described two ways; both concern expiry, not matching [L16] |
| Grounded narrowbody cost of US$10,000–150,000 an hour (IATA via a secondary site) | Unverifiable today | Not re-checked |
| "The free-text snag-to-MEL judgment step remains manual" | Corrected | Zymbly at JetBlue; AIXI lists MEL procedure recommendations [L01, L04] |
| Tracking vendors start timers once a human selects the item | Consistent | Oxmaint's page does not say how the item is selected [L16] |
| The model decides whether an extension needs Director of Maintenance or regulator sign-off | Corrected | Fixed rule by category and extension count; Director of Maintenance is not named in the guidance read [L10] |
| The model decides which O and M procedure and placard apply | Corrected | These are attached to the chosen item [L09] |
| Offline hangar and outstation reliability | Corrected | A deferral needs maintenance control and the maintenance system [L01, L19] |
| Pinned weights avoid drift under FAA and EASA audits | Unverifiable | No rule or guidance found that asks for this [L12] |
| Labels: past write-ups paired with MEL codes | Partly confirmed | Exist at large airlines; volume in small fleets is unknown [L03] |
| Buyers with 10–100 aircraft | Corrected in part | 87% of Part 135 certificates have fewer than 10 aircraft [L17] |
| Liability requires humans as final approvers | Confirmed | Responsibility sits with the operator, pilot and dispatcher [L08] |

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| L01. JetBlue deployed Zymbly on 2026-12-10 after a May–June pilot. The tool checks whether a discrepancy can be deferred, identifies the MEL reference number, pulls O and M procedures, fills the MEL form and routes it to the maintenance controller, who submits with a Trax control number. "there's a human in the loop all the time". Motive: technicians on hold with maintenance control. 75–80% of work overlaps across customers | [Aviation Week](https://aviationweek.com/mro/emerging-technologies/jetblue-tech-ops-deploys-startup-tool-mro-plans-use-case-expansion) | 2026-12-14 / 2026-12-20 | Trade press with airline and vendor quotes; no figures on accuracy, time saved or volume; deployment mode not stated |
| L02. Zymbly is a Y Combinator W26 company in London with three founders; "voice-first agents surface answers across manuals, local procedures and historical defects"; hiring a forward-deployed engineer; sits on top of the operator's system; customer data not used for training | [YC](https://www.ycombinator.com/companies/zymbly); [Aviation Week](https://aviationweek.com/mro/emerging-technologies/zymbly-ai-tool-enable-aviation-maintenance-workforce-productivity) | 2026; 2025-12-18 / 2026-12-20 | Company page and trade press; funding amount not found; claims are the company's |
| L03. AIXI's ATA AutoCoder has run at Southwest since 2022 and classifies 100% of defects and non-routines at "95% and above"; Southwest's internal attempt "was unable to achieve the desired accuracies"; a tool giving "the MEL code" is described as a goal. About 800 aircraft and six years of history | [Aircraft IT MRO](https://www.aircraftit.com/articles/case-study-southwest-airlines-realizes-the-power-of-historic-data-and-digital-maintenance); [Aviation Week](https://aviationweek.com/mro/emerging-technologies/southwest-embraces-ai-improved-maintenance-operations) | Q4 2025 / 2026-12-20 | Customer case study in a trade outlet; accuracy is a company claim; fleet size and history are snippet only |
| L04. AIXI's vendor page lists "MEL procedure recommendations" and says its tool can "influence go/no-go decisions based on ATA codes" | [Aircraft IT vendor page](https://www.aircraftit.com/vendors/aixi) | n.d. / 2026-12-20 | Vendor marketing; no proof the feature is in use |
| L05. Swiss-AS said its AMOS assistant "Amy" will retrieve information from documents such as the MEL. Veryon's four May 2026 agents do not mention MEL or deferral. No AI MEL matching found for TRAX, CAMP, Ultramain, Traxxall, Ramco or IFS | [Aircraft IT webinar](https://www.aircraftit.com/webinars/amos-latest-tech-developments-with-ai-interactive-assistant-and-digital-ecosystem-plus-new-line-maintenance-planning-app-demo-webinar); [Veryon](https://veryon.com/press-media/new-ai-agents-in-veryon-tracking-drive-faster-smarter-aviation-maintenance) | 2025-03; 2026-05-04 / 2026-12-20 | AMOS item is snippet only and a plan; Veryon page read; absence is not proof |
| L06. On Airbus A320 and A330, warning and caution messages are used to enter the MEL; failure identification is usually based on the alert title | [Airbus presentation hosted by ICAO](https://www.icao.int/sites/default/files/WACAF/MeetingDocs/2025/Seminar%20on%20Aircraft/P16-MMEL-MEL-How-to-Use-the-MEL.pdf); [Airbus Safety First](https://safetyfirst.airbus.com/a-recall-on-the-correct-use-of-the-mel/) | 2025 / 2026-12-20 | Snippets only; article body could not be opened; Airbus types only |
| L07. 14 CFR 121.628 and 135.179: no take-off with inoperable equipment unless an approved MEL exists, operations specifications authorise it, the crew has access to the MEL, records of inoperable items are available to the pilot and the aircraft is operated under MEL conditions | [121.628](https://www.law.cornell.edu/cfr/text/14/121.628); [135.179](https://www.law.cornell.edu/cfr/text/14/135.179) | current / 2026-12-20 | Regulation text via Cornell LII, read through a tool with a short-quote cap; eCFR blocked the tool |
| L08. The operator, pilot in command and dispatcher "are all responsible for ensuring the aircraft is dispatched/released and operated in an airworthy condition"; this may be done "through a maintenance control organization" | [FAA AC 120-125](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_120-125.pdf), 6.2.1 and 6.2.3 | 2023-11-01 / 2026-12-20 | Primary FAA guidance, downloaded and read; advisory, not binding |
| L09. "(M)" and "(O)" mark required procedures that may be printed in the MEL or referenced from it. The management program must track deferral dates, review each deferred item and set duties "by job title" | [FAA AC 120-125](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_120-125.pdf), 3.9 and 5.2 | 2023-11-01 / 2026-12-20 | Primary FAA guidance, read |
| L10. The operator may approve "a single, one-time extension" for "category B and C items only", is "not authorized" for A or D, and should notify Flight Standards "within 24 hours"; further extensions need the FAA. EU: a one-time extension for B, C and D under an authority-approved procedure | [FAA AC 120-125](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_120-125.pdf), 5.3 and 5.4; [UK CAA copy of ORO.MLR.105](https://regulatorylibrary.caa.co.uk/965-2012/Content/Regs/03120_OROMLR105_Minimum_equipment_list.htm) | 2023-11-01; n.d. / 2026-12-20 | FAA text read; EU item is snippet only from a UK copy that may differ from current EU text |
| L11. "Only qualified maintenance personnel may perform troubleshooting or fault diagnosis necessary to determine suitable MEL relief, unless otherwise approved" | [FAA AC 120-125](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_120-125.pdf), 6.3.2.3 | 2023-11-01 / 2026-12-20 | Primary FAA guidance, read; written for defects found after leaving the gate |
| L12. AC 120-125 has no text on software suggestion tools. AC 120-78B (2024-12-11) covers electronic records under OpSpec A025. The FAA AI roadmap (2024) is non-binding; EASA's AI concept paper covers assistance-level AI; neither addresses operator maintenance tools | [FAA AC 120-125](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_120-125.pdf); [FAA AC 120-78 page](https://www.faa.gov/regulations_policies/advisory_circulars/index.cfm/go/document.current/documentNumber/120-78); [EASA AI page](https://easa.europa.eu/domains/research-innovation/ai) | 2023–2024 / 2026-12-20 | First item read; the rest are snippets only; absence finding |
| L13. NASA's reporting system: "Mistakes are common, and compliance can be difficult"; four narratives of unclear wording, an item that did not cover the fault, steps done in the wrong state and poor communication. NBAA: common errors are misread rules and manufacturer interpretations "in error" | [ASRS CALLBACK 488](https://asrs.arc.nasa.gov/publications/callback/cb_488.html); [NBAA](https://nbaa.org/aircraft-operations/maintenance/nbaa-news-hour-explores-common-gotchas-with-mels-and-deferred-maintenance/) | 2020-09; 2020-10-16 / 2026-12-20 | Voluntary reports and a webinar summary; no counts; 2020 |
| L14. FAA proposed US$4.1M and US$325K against American Airlines for two MD-83s flown on 58 flights in December 2007 after improper MEL deferrals; in one event technicians did not check the actual fault, later found in a radio altimeter | [OH&S](https://ohsonline.com/articles/2008/08/faa-seeks-71-m-in-penalties-against-american-airlines.aspx) | 2008-08-15 / 2026-12-20 | Secondary report of an FAA release; proposed, not final; 18 years old |
| L15. AirTran: US$250K proposed in 2011 for MEL misuse on four flights. Centurion: US$66K in 2013. Southern Airways Express: US$263,750 proposed in 2026 for 29 flights "with a malfunctioning autopilot in violation of its Operations Specifications" | [AviationPros](https://www.aviationpros.com/home/press-release/10389817/faa-proposes-250000-civil-penalty-against-airtran-airway); [AviationPros](https://www.aviationpros.com/aircraft/commercial-airline/press-release/12084682/faa-proposes-66000-civil-penalty-against-centurion-air-cargo-inc); [FAA](https://www.faa.gov/newsroom/faa-proposes-263750-fine-against-southern-airways-express-alleged-operations-unairworthy) | 2011; 2013; 2026-07-22 / 2026-12-20 | First two are snippets only; FAA release read; it does not mention the MEL |
| L16. Oxmaint: "Average annual cost of AOG events linked to expired MEL deferrals across a 40-aircraft fleet" of US$1.2M, also called "recovered schedule reliability"; "Roughly 6 in 10 MEL-related groundings trace back to paperwork that expired"; no sources given | [Oxmaint](https://oxmaint.com/industries/aviation-management/mel-deferred-defect-expiry-tracking-cmms-guide-2026) | 2026-07-27 / 2026-12-20 | Vendor marketing; unsourced |
| L17. FAA list has "around 1,800 certificated operators and more than 11,000 aircraft"; "87% of Part 135 operators had fewer than 10 aircraft"; 39% have one | [Private Jet Card Comparisons](https://privatejetcardcomparisons.com/2026/02/21/faa-part-135-private-jet-charter-list-contains-many-mistakes/) | 2026-02-21 / 2026-12-20 | Secondary report of a trade-group analysis (July 2025); the FAA list has known errors; the 230 figure is my arithmetic |
| L18. On 4,430 FAA difficulty reports from 97 operators, a text classifier reached top-1 0.509 and top-3 0.683 over 306 classes; 90% conformal sets averaged about 40.9 labels; the system "does not replace MEL/CDL constraints" | [Transactions on Aerospace Research](https://reference-global.com/article/10.2478/tar-2026-0009?tab=article) | 2026-06-17 / 2026-12-20 | Peer-reviewed paper; simple baseline; predicts system codes, not MEL items |
| L19. A tech-log app advertises an offline mode. No source found saying line stations lack connectivity or that regulators want pinned model weights | [NGFT eTechLog listing](https://apps.apple.com/app/id6743227883) | n.d. / 2026-12-20 | Snippet only; absence finding |
| L20. Estimate: 20–100 deferrals per aircraft-year gives 200–1,000 labels a year for a 10-aircraft fleet | [Working notes](../sources/2026-12-20-vet-aviation-mel-triage-notes/notes.md) | 2026-12-20 | Estimate on an assumed rate; no public rate found |

## Implications

- The lesson from the six earlier vettings holds again: check for a live deployment before scoring the gap. Here the gap closed ten days ago.
- Gemini's incumbent checks look at the vendor it cites, not the market. Treat the remaining opportunities in that output the same way.
- If aviation maintenance is of interest at all, it needs a scope decision first, and the open question is what Zymbly-style tools leave undone, not MEL matching.

## Open questions

- How often do operators with 10–100 aircraft pick the wrong MEL item, and what does it cost them?
- Does Zymbly, or any maintenance-system vendor, sell to operators below airline size?
- Does any regulator ask how an AI suggestion tool was validated before an operator uses it?
- How many deferrals per aircraft-year does a regional or charter fleet generate?
