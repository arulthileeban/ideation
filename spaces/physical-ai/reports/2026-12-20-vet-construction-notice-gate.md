# Construction notice-trigger gate does not survive as a standalone product: time bars are real and enforced, but small rivals already watch project email and logs, and Document Crunch now sits inside Procore's correspondence and change tools selling against late notices

- **Space:** Physical AI (scope fit assessed in section 10; it does not fit without a new decision)
- **Date:** 2026-12-20
- **Type:** idea vetting
- **Status:** draft

## Summary

- **Verdict: does not survive as pitched; do not add (opinion).** The law and the buyer hold up. The gap does not: the detection step is already being sold by small firms, and the firm best placed to add it already holds the contract and runs inside Procore.
- **The clocks are real and bite.** FIDIC's 28 days run from when the contractor "became aware or should have become aware", and a DIFC appeal court held a missed notice fatal "no matter how strong" the entitlement. An arbitrator barred A$22M of a WestConnex subcontractor's claims for late notice and ordered A$15M repaid (November 2025). The UAE's new Civil Code put the notice duty into statute on 1 June 2026. But several rules soften the bar: FIDIC 2017 sub-clause 20.2.5, US federal and "substantial compliance" states, NEC events the client should have notified, and Victoria's new power to void unfair time bars. No source counts how often claims are actually lost [N24–N36].
- **The gap is crowded.** Claims Intelligence (US$49–999 a month) already reads project email for claim language and drafts notices. Datagrid, now Procore's AI layer, pitches real-time flagging of delay events from daily reports and email. Trunk Tools detects change events when an RFI response lands. Document Crunch, bought by Trimble for US$246.4M, works inside Procore's correspondence, RFI and change-event tools and markets "notifications when key events occur" and fewer late notices. NEC notice registers have existed for years: one product holds 25,000 contracts [N01–N19].
- **Critical risk: the losses may not come from unseen triggers.** The notice cases found were about when the clock started or about known events left un-notified, and Arcadis ranks "failing to understand and/or comply with" contract obligations as the first cause of disputes. A detector does not fix a known event nobody notified [N27, N33, N37].
- **Scope decision needed.** The product reads text and senses nothing physical, so it falls outside Physical AI under D-003. Adding it would need a DECISIONS.md entry first [N47].

## Question

Would a cheap, typed per-item model that reads every daily log, RFI, instruction, minute, email and inspection report, and decides whether each starts a contractual notice clock, have a real buyer, a legal reason to exist and a gap against incumbents? Does it fit the repo's active scope?

The idea came from the [round-2 hunter notes](../sources/2026-12-20-decision-hunt-notes/round-2-imputed-knowledge.md), where it ranked first and "survives". The round-1 hunter had killed the same idea on an incumbent ([round-1 notes](../sources/2026-12-20-decision-hunt-notes/round-1-sampled-review.md), row 18). Queries and raw findings are in the [working notes](../sources/2026-12-20-vet-construction-notice-gate-notes/notes.md). Model accuracy was out of scope by instruction. No buyers were interviewed, no vendor demo was taken and no model was run. The session's web-search budget ran out before a few vendors were checked; they are listed in the notes.

## Findings

### 1. The clocks

| Form | Trigger wording | Period | Effect of missing it | Softeners | Source |
|---|---|---|---|---|---|
| FIDIC 2017, 20.2.1 | Claiming party "became aware, or should have become aware" of the event | 28 days | Not entitled to the claim; Engineer must say the notice is late within 14 days or it is deemed valid | 20.2.5 lets the Engineer accept a late claim, weighing prejudice to the other party and its prior knowledge | N24, N25 |
| NEC4, 61.3 | Contractor becomes aware that the event has happened | 8 weeks | No change to Prices or dates | Bar does not apply to events the Project Manager should have notified (most client-caused events) | N28, N29 |
| AIA A201-2017, 15.1.3.1 | Later of the event, or when the claimant "first recognizes the condition" | 21 days (14 for concealed conditions) | Depends on state law | State split, below | N30, N31 |
| ConsensusDocs 200, 8.4 | Later of the occurrence or first recognition | 14 days | Depends on state law | State split, below | N31 |
| US federal (FAR 52.243-4) | Brief says 20 days | Not verified this session | Prejudice usually needed | Hoel-Steffen line: notice not applied "too technically" where the government knew | N32 |

- **"Should have become aware" is real, but only in FIDIC.** AIA and ConsensusDocs run from actual recognition, and NEC4 from awareness that the event happened. That weakens the hunters' point that "the firm's own daily log is the proof of when it knew" outside FIDIC (opinion).
- **Contract amendments matter.** Particular conditions and Z clauses change the periods; one 2026 review rates AI tools weak on exactly this ("Reports standard period, misses amended one") [N45].

### 2. Are the bars enforced?

| Case or rule | Year | Result | Source |
|---|---|---|---|
| Obrascon v Gibraltar, [2014] EWHC 1028 (TCC) | 2014 | Parties accepted FIDIC 20.1 is a condition precedent; Akenhead J construed it "reasonably broadly"; notice not needed until delay is actual or anticipated | N26 (search summary) |
| Panther v MESC, [2022] DIFC CA 016 | 2022 | Clock runs from awareness of the event, not of delay; missed notice "fatal to any EOT or additional payment claim, no matter how strong"; MESC's EOT and prolongation claims dismissed | N27 |
| NIHE v Healthy Buildings, [2014] NICA 27 | 2014 | NEC3 8-week bar did **not** apply: the employer should have notified the instruction; clause read against the employer | N28 |
| NIHE v Healthy Buildings, [2017] NIQB 43 | 2017 | About assessing a compensation event at actual cost, not the time bar. The brief's citation points to the wrong judgment | N28 |
| Heyday v CPB Dragados Samsung JV (WestConnex M5 arbitration) | Award 2025-11-28 | A$22M of delay, disruption and variation claims time-barred; A$15M received earlier to be repaid; parent wrote off a A$19M contract asset | N33 |
| US state courts | Various | Strict: New York, Massachusetts, Virginia (owner's actual knowledge not enough), Washington, Wyoming, Maryland. Substantial compliance: Texas, Pennsylvania, Georgia. Waiver by conduct widely accepted | N31 |
| US federal | Various | Court of Federal Claims requires "material prejudice" (SIPCO); Hoel-Steffen reads notice liberally | N31, N32 |

- **The trend is mixed.**
  - **Harder:** the new UAE Civil Code (in force 2026-06-01) says a contractor that fails to notify "bears the consequences"; counsel call it a potential "game changer" for enforcing time bars in onshore UAE [N35].
  - **Softer:** Victoria's security-of-payment reforms let adjudicators, courts and arbitrators declare notice-based time bars unfair, retrospectively (proclamation expected by 2026-09-01); Western Australia has a narrower version [N34]. Some GCC courts have treated late notice as not fatal [N36]. FIDIC 2017 lets the Engineer accept a late claim [N25].
- **NEC narrows the target.** An NEC commentator argues that every time-barrable compensation event except unexpected physical conditions and weather comes from a client-side failure the client team should know about [N29]. On NEC jobs the gate's real target is mostly ground and weather (opinion).
- **How often are claims lost for late notice?** No count was found. DLA Piper calls time-bar enforceability "a frequent theme in disputes in the Middle East", without numbers [N27]. The often-quoted "60% of change events go unidentified, nearly half miss notice deadlines" appears only on a vendor's glossary, with no primary source [N42].

### 3. Pain in money

- **Dispute size.** Arcadis's 2026 United States report: average dispute US$56.0M, average 12.2 months, largest US$100M; 57.9% of respondents saw more disputes in 2025 [N37]. Its 2021 global report gave US$54.26M for 2020 [N38]. In 2017 the global average was US$43.4M over 14.8 months, and the Middle East averaged US$91M [N39]. These are disputes Arcadis's respondents handled, not a random sample.
- **Causes.** 2025 ranking: (1) failing to understand and/or comply with contractual obligations; (2) errors or omissions in contract documents; (3) delays and time extensions [N37]. "Failure to properly administer the contract" was a top-three global cause in 2017 and the top cause in Continental Europe in 2020 [N38, N39]. In 2021, respondents' "common theme was timeliness", including "following contract notice requirements" [N38]. HKA's CRUX data puts scope change behind 38.8% of disputed projects worldwide [N40].
- **Change orders.** In Clearstory's 2026 survey with Dodge, 98% of US general contractors report fee erosion from change-order negotiations; two-thirds name poor handling of unsolicited changes and time-and-materials work as the main driver; 72% run change requests from spreadsheets [N41]. The survey is commissioned by a vendor and gives no sample size.
- **A single loss can be large.** Heyday's A$19M write-off plus the A$15M repayment came from one time-barred project [N33].
- **Not found:** any estimate of total claim value lost to missed notice, or a reliable contractor margin source.
- **Reading (opinion).** Disputes are large and "contract administration" causes rank high, so the pain is plausible. None of the sources shows that the lost value came from triggers nobody saw, as opposed to events people saw and did not notify.

### 4. Incumbents

| Vendor | What it does now | Scores every log or email for a notice trigger? | Threat | Source |
|---|---|---|---|---|
| **Claims Intelligence** (Contract Dispute Analytics, Florida, founded 2024) | Reads "project communications" for additional work, unforeseen conditions, stop-work, delay language; alerts and drafts a notice against the uploaded contract; US$49–999 a month | **Yes, for email** (tested on email; folder scanning planned). No named paying customer | High as proof the product exists; low as a business so far | N01 |
| **Document Crunch** (Trimble since 2026-04-04, US$246.4M) | Reads contracts, specs and addenda; Notice Builder drafts a notice once a user picks a type and describes the event; Project Assist analyses whole document sets; inside Procore it works in correspondence, RFI, observation, schedule and change-event tools and markets "Receive notifications when key events occur" and preventing late notices; Trimble plans to push obligations into project and ERP workflows | **Not found.** Notice drafting is started by a user; no reading of daily logs or email found | **Highest.** Holds the contract, the buyer and the Procore seat; field-record watching is one release away (opinion) | N02–N07 |
| **Procore** (incl. Datagrid) | 20 agents. Change Analyst reads changes, RFIs, drawings and records for "scope shifts, cost exposure, and schedule risk"; Daily Log agent lists "Defend against delay claims". A Datagrid guide (July 2025) tells claims consultants to "monitor project activity and flag potential delay events in real time" from daily reports, emails, minutes and RFIs. Datagrid embedded in Procore in private beta from May 2026 | **Close.** Real-time delay-event flagging is described; no notice clock, clause or deadline. No product called "Helix" was found | High | N08–N11 |
| **Trunk Tools** | TrunkChange (early adopters) "detects a change event the moment a bulletin or RFI response lands" and drafts the change order; connected to Gilbane's Procore and SharePoint in a day or two | Change events from RFIs and bulletins; no notice clock found | Medium | N12 (search summary) |
| **Cyberate** (Adelaide) | Reviews outbound email drafts and flags "claim and notice triggers"; does not read the mailbox | Outbound only | Low | N13 |
| **Magra** | Described by a rival as generating notices, tracking notice deadlines, and with "proactive detection" and WhatsApp field capture | Unconfirmed; no vendor page found | Unknown | N15 |
| **Aven-AI** | Capterra listing: links P6 or MS Project schedules to contract obligations, watches notice requirements and time bars, for FIDIC and NEC4 contractors in the Gulf; listed price US$803; no reviews | Schedule-linked; unconfirmed | Unknown; aimed at the same Gulf wedge | N16 (search summary) |
| Lupa Technology, Nomic | Search and chronology tools for claims and disputes, after the fact | No | Low; they build claims after a dispute | N14, N15 |
| Constructable (YC) | Team enters delay causes in the daily log; AI answers questions over records | No; people enter the categories | Low | N17 |
| HKA | "Contract Claims Management Tool" combining forensic insight with "real-time project visibility" (July 2026); features not stated | Unknown | Unknown | N18 |
| **Thinkproject CONTRACTS** (formerly CEMAR) | NEC, FIDIC and JCT workflows for early warnings, compensation events and claims; countdown reminders; over 25,000 contracts and 100,000 users; AI is search only | No; it is the register once someone notifies | Owns the register on UK NEC jobs | N19 |
| Built Intelligence FastDraft, Oracle Unifier NEC4, Mastt | Registers, reminders, NEC modules | No | Own the register | N20, N21 |
| Autodesk (Construction IQ), Oracle Aconex, InEight, CMiC, Kahua, Newforma, nPlan, Clearstory, HAQQ | RFI risk ranking, document control, AI search, natural-language change items, email filing, schedule risk, change-order management, manual FIDIC workflow | None found | Low to medium | N21–N23 |

- **Not checked** (search budget ran out): Pype, Buildots, ALICE, Contruent, Briq (homepage returned a title only), Kahua's NEC module, Viewpoint, Secretariat, Driver Trett, Atvero. Briq, Buildots, nPlan and ALICE are cost, progress and schedule tools as far as I know; that is from memory and unverified.
- **Does anyone score every daily log or email for a notice trigger?** Claims Intelligence does it for email. Datagrid describes it for delay events, without the clock. No large platform was found doing it with the clause and the deadline. The hunters' "one tiny start-up" undercounts by at least three products and two unconfirmed ones.
- **Reading (opinion).** This matches the earlier lesson that a new obligation attracts a vendor feature within about a year. The pieces exist in Document Crunch (contract and clause), Procore and Datagrid (record watching) and Thinkproject (the register). A start-up would sell the join between them, which the platform owners are better placed to build.

### 5. Buyer and budget

- **Who signs.** Document Crunch's public testimonials come from a "Senior VP of Risk Management & General Counsel" (Bond Brothers) and an "SVP Legal" (Balfour Beatty). Customers named include Balfour Beatty, Shawmut, Commodore Builders and McCownGordon [N07]. In the UK, Gulf and Australia the user would be the commercial manager or contracts administrator; the signer the commercial director (opinion, unsourced).
- **What contractors pay.** Document Crunch publishes no prices [N07]. Claims Intelligence lists US$588–11,988 a year [N01]; Aven-AI shows US$803 with no period given [N16]. Trimble's filings say Document Crunch added under 1% of Trimble's revenue in the first half of 2026 [N03]. Trimble's annual revenue is roughly US$3.5–3.7B from memory, which would put Document Crunch under about US$35M a year; that is my arithmetic on an unverified figure.
- **How many contractors care (estimate).** ENR's 2025 Top 400 had median revenue of US$672M [N43]. I estimate 1,000–2,000 contractors worldwide (US Top 400 and large specialists, plus tier-1 and tier-2 contractors in the UK, Gulf and Australia) run enough notice-bearing projects to have a commercial or legal function that would buy this. At US$10K–50K a year that is US$10M–100M a year at most (my arithmetic, low confidence).
- **Workaround.** Commercial managers, quantity surveyors and contract administrators are already paid to read site records and raise notices, and NEC registers record what they raise [N19]. The gate is a coverage aid for staff who exist, not a new duty.

### 6. Inputs and labels

- **Inputs are mostly the contractor's own.**
  - Procore's API exposes daily-log notes and delay logs, per third-party references; the default limit is 3,600 requests an hour per token [N44].
  - Document Crunch already reads Procore correspondence, RFI and change-event tools [N05]. Trunk Tools connected to Procore and SharePoint in a day or two [N12].
  - Email sits in the contractor's own mail system. No source on Microsoft Graph access was checked; this is general knowledge.
  - **Caveat for FIDIC and NEC jobs:** formal correspondence often runs through an owner-procured system such as Aconex or Thinkproject, where API access depends on the owner's setup (opinion, unverified).
- **Labels exist but are lopsided.**
  - **Positives:** every early warning and compensation-event notice is logged with a timestamp and linked documents in NEC registers [N19]. Contractors' notice letters cite the event and its date.
  - **Negatives:** a missed trigger only becomes visible when a claim fails. The "should have become aware" date is what the parties argue about in exactly those cases [N27]. Training data for the costly error is therefore thin and disputed (opinion).

### 7. Two-sided risk

- **The owner side is a second market, and it is already served.** Owners win by pleading the time bar (Panther, Heyday) [N27, N33]. Under FIDIC 2017 the Engineer must tell the contractor within 14 days that a notice is late, or the notice is deemed valid, so owners have their own clock [N24]. Claims Intelligence says its tool can serve more than one side of a project [N01]. Claims consultancies already reconstruct awareness dates for both sides in disputes (opinion).
- **It also hurts the contractor.** A dated register of "yes" flags is evidence of when the contractor "should have become aware". A flag nobody acted on gives the owner its time-bar defence, the same double edge found in the [product-safety vetting](2026-12-20-vet-product-safety-incident-gate.md). No source on privilege or discovery of such flags was found (opinion).
- **Reading (opinion).** Selling to both sides is not fatal; consultancies do it. But contractor counsel may want the register under privilege or not at all, which limits how much of the record the product can keep.

### 8. Is the decision a rule?

- **Partly.** Many triggers arrive as explicit, structured items: instructions changing the scope, RFI responses, suspension orders, change events. Those are rules, and Procore change events, NEC instruction registers and Trunk Tools already catch them [N12, N19, N28].
- **The judgment is in buried facts,** such as "crew idle waiting on owner's electrical design" or "rock at grid C4". That is the part worth a model (opinion).
- **"Notify when in doubt" lowers the value of precision.** Counsel advise contractors to "always err on the side of caution and issue timeous notices" [N27]. If firms over-notify by habit, the binding constraint is that someone reads every record, not how well the reader judges (opinion).

### 9. Lessons from earlier vettings

| Test | Result | Why |
|---|---|---|
| No incumbent already makes the decision | **Fail, narrowly** | Claims Intelligence ships it for email; Datagrid describes it for delay events; Document Crunch holds the contract inside Procore [N01, N05, N11] |
| The decision is not a rule | Partial pass | Structured triggers are rules; buried facts in logs need judgment [N12, N19] |
| Inputs are not locked in another vendor's system | Pass in the US; partial elsewhere | Procore and email are the contractor's; FIDIC and NEC correspondence often sits in owner systems [N05, N44] |
| The payer is losing without it | **Not shown** | Large losses exist (Heyday), but no case shows the trigger was unseen; protective notices are standard advice [N27, N33] |
| Someone is obliged or paid to look | Pass | Commercial teams exist, and NEC registers are kept [N19] |
| The buyer is large enough | Pass | Large contractors with legal and risk heads already buy contract AI [N03, N07] |

### 10. Scope fit

The product reads text. It senses nothing in the physical world and controls nothing, so it falls outside Physical AI as widened by D-003, and it is not AI application security. D-002 limits active work to those two spaces [N47]. Adding it would need a DECISIONS.md scope entry first. The round-2 hunter tagged it "outside (physical industry, text only)"; the round-1 hunter tagged it "physical-adjacent" [N46]. This report does not draft a scope entry.

### 11. Scorecard

Assessed against the anchors in [FRAMEWORK.md](../../../FRAMEWORK.md). Scores are not summed. All evidence is desk research checked 2026-12-20.

| Criterion | Assessment | Evidence | Confidence |
|---|---|---|---|
| Pain and frequency | **3.** Short clocks on every project; bars enforced with large losses (A$22M barred, A$15M repaid); the UAE statute raises the stakes. Several rules soften the bar, and no source counts how often claims are lost | N24–N39 | Medium on law (primary-quality commentary and one award); low on frequency (no count found) |
| Buyer and budget | **3.** Legal and risk heads at large contractors buy contract AI, and Trimble paid US$246.4M for the leader. No purchase of a trigger gate found; the visible prices are US$49–999 a month | N01, N03, N07 | Low: vendor testimonials, no buyer calls |
| Product advantage | **2.** Typed per-record decisions with abstain and clause, across all record types, are better than one-channel email scans. But Document Crunch holds the contract inside Procore, Datagrid pitches the record watching, and registers exist | N01, N05, N08–N12, N19 | Medium: vendor pages read; Document Crunch's roadmap unknown |
| Acquisition and distribution | **2.** The natural shelves (Procore Marketplace, Trimble ecosystem, Aconex, Thinkproject) belong to likely rivals. No other channel found | N05, N10, N19 | Low |
| Economics | **U.** Only list prices for small tools; no willingness-to-pay evidence | N01, N16 | Low |
| Feasibility and delivery | **3.** Contractor data is reachable by API and labels exist for notices sent. Amended clauses vary per project; FIDIC and NEC correspondence may sit in owner systems; examples of missed triggers are scarce and disputed | N19, N27, N44, N45 | Medium for US inputs; low for owner systems and labels |
| Repeat demand and expansion | **U.** Use would recur on every live project, and owner-side and multi-form expansion is plausible (opinion), but there is no renewal evidence for this product | N19, N24 | Low |
| Founder advantage | **U.** No founder evidence in the repo | — | — |

### 12. Critical risk and next test

**Critical risk:** contractors may lose claims because of events they knew about and did not notify, or because they misread when the clock started, rather than because a trigger sat unseen in a log or email. In Panther the fight was over when the clock started, the bar in Obrascon turned on timing, and Arcadis ranks failing to understand or comply with contract obligations first [N26, N27, N37]. If that holds, a detector does not touch the loss, whatever the incumbents do.

**Next test:** a late-notice post-mortem, recruited through claims consultancies (they rebuild these chronologies anyway) or commercial directors at five contractors. Collect 15–20 claims from 2022–2026 that were barred, cut or settled down for late notice. For each, record:

- the date the triggering fact first appeared in the contractor's own daily logs, emails, minutes or RFIs;
- the date the commercial or claims team knew of it, from their own file;
- the date the notice went, and the stated reason it was late (unseen, seen but judged not notifiable, held back for the relationship, or clock misread);
- the number of notice-worthy events per project-year, to check whether a person could simply read them all.

Limit: four weeks, no build.

- **Pass:** in at least 40% of the claims, the trigger sat in the contractor's own records at least 7 days before the deadline and the team's file shows nobody had flagged it, **and** at least 2 firms agree to a paid back-test on one closed project.
- **Kill:** fewer than 20% of the claims are "unseen" cases, **or** most late notices were known and held back or rest on a misread clock, **or** at least 3 of 5 firms say Document Crunch, Procore or their NEC register already covers it.
- **Inconclusive:** anything between. Do not extend without a back-test partner.

### 13. Recommendation (opinion; the owner decides)

**Do not add.** The law and the buyer are better than in most earlier vettings, but three things stop it:

- the detection step is already on sale in small tools and described by Procore's AI layer;
- the firm best placed to finish it, Document Crunch, now has Trimble's money, the contract and a seat in Procore's correspondence and change tools;
- no evidence yet shows that the costly losses come from unseen triggers.

The idea also sits outside D-002 and D-003.

**What would change this.** If the owner wants a text-only idea anyway and writes a scope decision, the only version worth the test above is narrow: FIDIC contractors in the Gulf whose records sit in Aconex mail, Outlook and site diaries outside Procore. The UAE Civil Code change gives a timing hook there [N35]. Even that wedge has a listed rival (Aven-AI, unconfirmed) [N16]. Add it only if the post-mortem passes.

### 14. Check of the hunters' claims

| Claim | Result |
|---|---|
| Construction notice survives with "no established vendor found" (round 2) | **Partly confirmed.** No large platform found scoring every record against the clause and clock. But Claims Intelligence ships it for email, Datagrid describes real-time delay flagging, Trunk detects change events, and Magra and Aven-AI are listed [N01, N11, N12, N15, N16] |
| Killed by an incumbent because "Constructable captures delay events" (round 1) | **Weak reason.** Constructable's delay categories are entered by people [N17]. Datagrid and Document Crunch are the stronger kill arguments |
| FIDIC 28 days from "became aware, or should have become aware" | **Confirmed** [N24, N27] |
| AIA 21 days | **Confirmed with nuance:** the later of the event or first recognition; 14 days for concealed conditions [N30] |
| "Most US states enforce the bar"; owner's actual knowledge often does not excuse | **Partly confirmed.** True in strict states such as New York and Virginia; Texas, Pennsylvania and Georgia accept substantial compliance; federal claims need prejudice [N31, N32] |
| Claims Intelligence scans project email, drafts notices, US$49–999 a month, no named paying customer | **Confirmed** [N01] |
| Document Crunch Notice Builder drafts only once a user starts it; Project Assist analyses contract sets; no field-record watching | **Confirmed**, but incomplete: the hunter missed that Document Crunch works inside Procore's correspondence, RFI and change-event tools and markets event notifications [N04–N06] |
| Procore's daily-log agent drafts logs, not notice flags | **Confirmed**, but incomplete: Change Analyst reads records for scope shifts, and Datagrid describes real-time delay-event flagging [N08, N09, N11] |
| Datagrid and Nomic market claims reconstruction after the fact | **Corrected for Datagrid**, whose 2025 guide describes live monitoring of daily reports and email. Confirmed for Nomic [N11, N15] |
| "60% of change events unidentified, nearly half miss notice" | **Not verified.** Found only on a vendor glossary [N42] |
| "The firm's own daily log is the proof of when it knew" | **Holds for FIDIC only;** AIA, ConsensusDocs and NEC4 run from actual awareness or recognition [N24, N28, N30, N31] |
| US: about 10,000+ contractors above US$10M revenue | **Not verified** |
| (Brief) NIHE v Healthy Buildings [2017] on NEC 61.3 | **Corrected.** The time-bar ruling is [2014] NICA 27 and went against the bar; the 2017 judgment concerns assessment [N28] |
| (Brief) CEMAR's current owner is Atvero | **Corrected.** Thinkproject has owned CEMAR since 2018 [N19] |
| (Brief) Procore "Helix" | **Not found** |

## Evidence

All sources checked 2026-12-20. "Read" means the page was fetched and summarised, or a PDF was converted locally. "Search summary" means only the search tool's summary was seen.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| N01. Claims Intelligence (Contract Dispute Analytics, Florida, 2024) reviews project communications for claim language, alerts, drafts notices against the uploaded contract; tested on email; US$49–999 a month; a Masci PM tested it; competitors called "adjacent"; says it can serve more than one side | [Newsweek](https://www.newsweek.com/ai-bot-spot-construction-claims-before-costly-disputes-12412792) | About 2026-09 (inferred from image paths) / 2026-12-20 | Trade press; read. No paying customer named; vendor site returned no text |
| N02. Trimble to acquire Document Crunch; addresses "notification failures", generates "delay notifications"; will push obligations into project-management and ERP workflows; integrations "planned as part of the future product roadmap" | [Trimble investor release](https://investor.trimble.com/news/news-details/2026/Trimble-to-Acquire-Document-Crunch-to-Add-AI-Powered-Risk-Management-and-Document-Compliance-to-Trimble-Construction-One-Project-Delivery-Ecosystem/default.aspx) | 2026-04-02 / 2026-12-20 | Vendor release; read |
| N03. Purchase price US$246.4M cash, closed 2026-04-04; under 1% of Trimble revenue in Q2 and H1 2026 | [Trimble 10-Q, Q2 2026](https://www.sec.gov/Archives/edgar/data/0000864749/000086474926000108/trmb-20260703.htm) | 2026 / 2026-12-20 | **Search summary** of SEC filing |
| N04. Project Assist analyses full contract document sets (contracts, specs, markups, flow-downs, addenda); 10,000+ projects; US$350B annual construction volume; no logs or email named | [Trimble news](https://news.trimble.com/2026-06-09-Document-Crunch-Launches-Constructions-First-Project-Level-AI-Risk-Intelligence-Platform) | 2026-06-09 / 2026-12-20 | Vendor release; read |
| N05. Document Crunch in Procore: "Receive notifications when key events occur", preventing late notices; operates in ten Procore tools including correspondence, RFI, observation, schedule and change event | [Document Crunch Procore page](https://documentcrunch.com/procore); [setup guide](https://support.documentcrunch.com/articles/9510250004-procore-integration-setup-guide) | Undated; guide updated about mid-2026 / 2026-12-20 | Vendor pages; read. How "key events" are detected is not described |
| N06. Notice Builder: user clicks "+New Notice", picks a type and describes the situation; no automatic detection | [Document Crunch support](https://support.documentcrunch.com/articles/1778840044-generating-notice-letters-with-notice-builder) | About 2025 / 2026-12-20 | Vendor help article; read |
| N07. Document Crunch named customers include Balfour Beatty, Shawmut, Commodore Builders, McCownGordon; testimonials from an SVP Risk Management & General Counsel and an SVP Legal; no public pricing | [Document Crunch success stories](https://documentcrunch.com/success-stories); [G2 pricing](https://g2.com/products/document-crunch/pricing) | Undated / 2026-12-20 | **Search summary**; vendor testimonials |
| N08. Procore lists 20 agents; Change Analyst reads changes, RFIs, drawings, records and contract terms for scope shifts, cost exposure and schedule risk; none mentions notices or time bars | [Procore agent library](https://www.procore.com/ai/agents); [Change Analyst](https://www.procore.com/ai/agents/change-analyst) | 2026 / 2026-12-20 | Vendor pages; read |
| N09. Procore Daily Log agent drafts logs from photos, video, notes and voice; lists "Defend against delay claims" | [Procore Daily Log agent](https://www.procore.com/ai/agents/daily-log) | Undated / 2026-12-20 | Vendor page; read |
| N10. Datagrid embedded in Procore in private beta; broader availability from mid-2026; five agents named | [Procore press release](https://www.procore.com/press/new-procore-ai-experience-embeds-datagrid-into-procore); [ENR](https://www.enr.com/articles/63042-procore-releases-new-ai-agents-after-datagrid-integration) | 2026-05-21 / 2026-12-20 | Vendor release and trade press; read. Acquisition date not stated |
| N11. Datagrid guide: "Use AI to monitor project activity and flag potential delay events in real time" from daily reports, emails, minutes, RFIs; no notice deadlines | [Datagrid blog](https://datagrid.com/blog/automate-delay-claim-documentation-claims-consultants) | 2025-07-04 / 2026-12-20 | Vendor how-to guide; read. Describes a workflow built on its agents, not a named shipped feature |
| N12. Trunk Tools TrunkChange (early adopters) detects a change event when a bulletin or RFI response lands and drafts the change order; Gilbane linked it to Procore and SharePoint in a day or two | [Trunk Tools help](https://intercom.help/trunk-tools/en/articles/12183125-ai-agents); [ENR on Gilbane](https://www.enr.com/articles/61435-gilbane-rolls-out-trunk-tools-ai-agents-across-its-jobsites) | 2025–2026 / 2026-12-20 | **Search summary** |
| N13. Cyberate Email Review Agent reviews outbound drafts and flags "claim and notice triggers"; does not read the mailbox | [Cyberate](https://cyberate.com.au/ai/email-review-agent) | Undated / 2026-12-20 | Vendor page; read |
| N14. Lupa Forensics Agent links emails, minutes, RFIs and field communications to events and builds chronologies; no notice deadlines | [PR Newswire](https://www.prnewswire.com/news-releases/lupa-technology-launches-forensics-agent-to-transform-construction-claims-risk-and-dispute-analysis-with-data-intelligence-302844460.html) | 2026-08-06 / 2026-12-20 | Vendor release; read |
| N15. Nomic offers contract lookup and RFI history, no detection or notice tracking; describes Magra as generating notices and tracking notice deadlines | [Nomic comparison](https://www.nomic.ai/compare/best-ai-for-change-order-management) | Reviewed 2026-12 / 2026-12-20 | Rival's comparison page; read. Magra not confirmed on any page of its own |
| N16. Aven-AI links P6 or MS Project schedules to contract obligations and watches notice requirements and time bars for FIDIC and NEC4 Gulf contractors; US$803 listed; no reviews | [Capterra UK](https://www.capterra.co.uk/software/1110990/Aven-AI) | 2026 / 2026-12-20 | **Search summary only**; page returned 403 |
| N17. Constructable: delay causes categorised by the team in the daily log; weather auto-pulled; no detection, notices or email | [Constructable blog](https://constructable.ai/blog/construction-delay-types) | 2026-09-09 / 2026-12-20 | Vendor blog; read |
| N18. HKA Contract Claims Management Tool "combines forensic insight with real-time project visibility"; inputs and AI use not stated | [HKA news](https://www.hka.com/news/turning-over-40-years-of-forensic-dispute-expertise-into-a-real-time-risk-prevention-tool/) | 2026-07-21 / 2026-12-20 | Vendor news; read |
| N19. Thinkproject CONTRACTS (CEMAR): over 25,000 contracts, 100,000 users, £200bn a year; early-warning, CE, claims and EOT workflows; countdown reminders; owned by Thinkproject since 2018; AI is search and retrieval | [G-Cloud 14 service definition](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-14/documents/700298/754497026656872-service-definition-document-2025-06-24-1434.pdf); [acquisition, 2018](https://extranetevolution.com/2018/05/cemar-acquired-by-think-project/); [product page](https://www.thinkproject.com/products/contracts/) | 2025-06-24; 2018-05 / 2026-12-20 | Vendor document; read (PDF converted locally). Acquisition and AI scope: search summary |
| N20. Built Intelligence FastDraft: NEC registers, reminders, dashboards; AI for coaching only; Defra NEC contract award August 2025 | [FastDraft NEC](https://builtintelligence.com/solutions/fastdraft/nec-contract-management/); [Contracts Finder](https://www.contractsfinder.service.gov.uk/Notice/3e2fe3a0-91ba-406c-a3c9-f9b9ba5a016f) | 2025–2026 / 2026-12-20 | **Search summary** |
| N21. No notice-trigger feature found at Autodesk (Construction IQ ranks RFI risk), Oracle Aconex and Unifier (NEC4 modules), InEight Intelligence, CMiC NEXUS (natural-language potential change items), Kahua or Mastt | [Construction IQ](https://construction.autodesk.com/tools/construction-iq); [Unifier NEC4 contractor guide](https://docs.oracle.com/en/industries/construction-engineering/primavera-unifier/26/nec-contractor/user-guide-nec4-contractor.pdf); [InEight Intelligence](https://ineight.com/news/ineight-launches-ineight-intelligence/); [CMiC](https://www.bnnbloomberg.ca/press-releases/2026/09/09/cmic-expands-nexus-with-new-ai-capabilities-across-job-costing-project-operations/); [Mastt](https://www.mastt.com/blogs/time-bar) | 2025–2026 / 2026-12-20 | **Search summary**; absence after one or two searches each |
| N22. Newforma AI files email to workflows, no claims or notices; nPlan sells schedule forecasting ("Insights Contract Risk" undescribed); HAQQ's FIDIC workflow is manual | [Newforma](https://www.newforma.com/ai-in-construction-why-managing-aec-communications-is-the-next-big-opportunity/); [nPlan](https://www.nplan.io/); [HAQQ](https://www.haqq.ai/blog/fidic-notice-of-claim-28-days) | 2026 / 2026-12-20 | Vendor pages; read |
| N23. Clearstory: US$16M Series B (2024); change-order agents; GC-to-sub change notifications | [Commercial Observer](https://commercialobserver.com/2024/06/proptech-startup-clearstory-series-b/); [Clearstory](https://www.clearstory.build/change-notifications) | 2024–2026 / 2026-12-20 | **Search summary** |
| N24. FIDIC 2017 20.2.1: notice within 28 days after the party became aware or should have become aware; otherwise not entitled; Engineer's 14-day time-bar notice or deemed valid | [ICC guest blog](https://iccwbo.org/news-publications/guests-blog-speeches/guest-blog-its-easy-when-you-know-how-an-explanation-of-the-ins-and-outs-of-claims-under-fidic-2017/) | Undated / 2026-12-20 | **Search summary**; FIDIC text not opened |
| N25. 20.2.5 lets the Engineer waive a time-bar failure, weighing prejudice and the other party's prior knowledge | [Fenwick Elliott](https://www.fenwickelliott.com/research-insight/articles-papers/contract-issues/2017-fidic-contract-time) | 2018-04-03 / 2026-12-20 | Law-firm commentary; read |
| N26. Obrascon: parties accepted 20.1 is a condition precedent; construed "reasonably broadly"; notice not needed until delay is actual or anticipated | [Fenwick Elliott](https://www.fenwickelliott.com/research-insight/annual-review/2014/conditions-precedent-fidic-form-contract); [Mondaq](https://www.mondaq.com/uk/construction-planning/313244/contractor-not-required-to-notify-claim-for-eot-until-delay-has-started) | 2014 / 2026-12-20 | **Search summary**; judgment not opened |
| N27. Panther v MESC [2022] DIFC CA 016: clock from awareness of the event; condition precedent; claims dismissed; "frequent theme in disputes in the Middle East"; advice to "always err on the side of caution" | [CMS](https://cms.law/en/int/legal-updates/delay-claims-under-the-fidic-form-obrascon-challenged); [DLA Piper](https://www.dlapiper.com/insights/publications/2023/06/danger---contractor-warning-the-importance-of-timely-notices-for-eot-or-additional-payment) | 2023-11-06; 2023-06-05 / 2026-12-20 | Law-firm commentary; read. Claim values not given |
| N28. NIHE v Healthy Buildings [2014] NICA 27: 8-week bar did not apply where the employer should have notified; contra proferentem. [2017] NIQB 43 concerns assessment of a CE at actual cost and cites the earlier appeals | [HK Legal](https://hklegal.co.uk/newsroom/nec3-compensation-events-and-the-time-bar/); [Judiciary NI, 2017 judgment](https://www.judiciaryni.uk/files/judiciaryni/decisions/Northern%20Ireland%20Housing%20Executive%20v%20Healthy%20Buildings%20%28Ireland%29%20Limited.pdf) | Undated; 2017-04-27 / 2026-12-20 | Commentary read; 2017 judgment read (PDF converted locally). 2014 judgment not opened |
| N29. NEC time bar "extinguishes the contractor's right to compensation"; all time-barrable CEs except physical conditions and weather stem from client-side failures; 39% of surveyed NEC users did not find the bar unfair (2019) | [NEC contract site, GVE Commercial Solutions](https://www.neccontract.com/news/notifying-compensation-events-and-time-bars-a-fairer-approach-needed) | 2022-10-18 / 2026-12-20 | Practitioner opinion on the publisher's site; read. Survey by author's own firm |
| N30. AIA A201-2017 15.1.3.1: 21 days after the event or first recognition, whichever is later; concealed-conditions notice cut to 14 days | [Jimerson Firm](https://www.jimersonfirm.com/blog/2020/02/construction-project-notice-and-documentation-the-sword-and-the-shield/); [National Law Review](https://natlawreview.com/article/notice-requirements-under-revised-a201-general-conditions-document-revisions-to-aia) | 2020; undated / 2026-12-20 | **Search summary**; AIA text not opened |
| N31. US state split: strict (NY, MA, VA incl. actual knowledge not enough, WA, WY, MD) vs substantial compliance (TX, PA, GA); Court of Federal Claims needs material prejudice; ConsensusDocs 200 §8.4: 14 days | [ConsensusDocs](https://www.consensusdocs.org/news/snooze-you-lose-enforcement-of-notice-and-timing-provisions/) | 2024-10-14 / 2026-12-20 | Law-firm commentary on the form publisher's site; read. No damages figures |
| N32. US federal notice read liberally where the government knew (Hoel-Steffen, 1972); government bears burden of prejudice | [Davis Wright Tremaine](https://dwt.com/blogs/government-contracts-insider/2021/02/exceptions-to-claim-notice-government-contracts); [FindLaw](https://corporate.findlaw.com/law-library/notice-a-key-to-contract-relief.html) | 2021; undated / 2026-12-20 | **Search summary**; FAR 52.243-4 text not opened |
| N33. Heyday v CPB Dragados Samsung JV (WestConnex M5): A$22M claims time-barred; A$15M to be repaid; A$19M contract asset written off; Partial Final Award 2025-11-28 | [Legal500](https://www.legal500.com/intelligence/australia/real-estate-and-construction/know-your-construction-contract-%E2%80%94-a-cautionary-time-bar-tale-from-the-westconnex-m5-motorway-tunnel-project-sydney); [SCEE announcement via Market Index](https://www.marketindex.com.au/asx/sxe/announcements/arbitration-update-6A1300624) | 2025-12-24; 2025-12-01 / 2026-12-20 | Law-firm article read; ASX announcement **search summary**. Why notice was late is not stated |
| N34. Victoria SOP s.13A lets tribunals declare notice-based time bars unfair, retrospectively; proclamation expected by 2026-09-01; WA s.16 similar but narrower | [Clayton Utz](https://www.claytonutz.com/insights/2026/march/victorian-security-of-payment-reforms-new-power-to-void-unfair-time-bars) | 2026-03-04 / 2026-12-20 | Law-firm commentary; read. Proclamation not confirmed |
| N35. New UAE Civil Code in force 2026-06-01; Art. 816(3): contractor must notify immediately and otherwise "bears the consequences"; a potential "game changer" for time bars | [Charles Russell Speechlys](https://www.charlesrussellspeechlys.com/en/insights/expert-insights/construction-engineering-and-projects/2026/notice-obligations-and-contractual-time-bars-under-the-new-uae-civil-code-article-8163/) | 2026-04-16 / 2026-12-20 | Law-firm commentary; read. Statute not opened |
| N36. In some GCC regions late notice "may not prove fatal"; UAE and Qatar courts have been reluctant to enforce strictly | [Norton Rose Fulbright](https://nortonrosefulbright.com/en/knowledge/publications/86454cbe/does-time-equal-money-costs-claims-in-construction-projects); [Al Tamimi](https://www.tamimi.com/law-update-articles/conditions-precedent-in-construction-claims-traps-for-the-unwary) | 2025; 2021 / 2026-12-20 | NRF read; Tamimi **search summary** |
| N37. Arcadis US 2026: average dispute US$56.0M, 12.2 months; 57.9% saw more disputes; causes ranked (1) failing to understand/comply with contract obligations, (2) errors in documents, (3) delays and time extensions | [Arcadis 16th Annual Construction Disputes Report, US](https://media.arcadis.com/-/media/project/arcadiscom/com/expertise/global/contract-solutions/2026/2026_construction-disputes-report.pdf) | 2026 / 2026-12-20 | Consultancy survey; read (PDF converted locally). US edition, respondent sample |
| N38. Arcadis 2021: global average US$54.26M in 2020; "common theme was timeliness", including "following contract notice requirements"; Continental Europe top cause "Owner's failure to properly administer the contract" | [Arcadis 2021 Global Construction Disputes Report](https://media.arcadis.com/-/media/project/arcadiscom/com/perspectives/north-america/united-states/2021/global-construction-disputes-report/2021-global-construction-disputes-report.pdf?rev=-1) | 2021 / 2026-12-20 | Consultancy survey; read (PDF converted locally). Older |
| N39. 2017: global average US$43.4M, 14.8 months; "failure to properly administer the contract" among top three causes; Middle East average US$91M | [Pinsent Masons](https://www.pinsentmasons.com/out-law/news/arcadis-global-construction-value-disputes) | 2018-07-20 / 2026-12-20 | Law-firm news on Arcadis data; read. Old |
| N40. HKA CRUX: scope change behind 38.8% of disputed projects globally and 25.7% in the Americas | [Construction Owners](https://www.constructionowners.com/news/scope-disputes-lead-construction-claims-in-the-americas) | 2025-12-20 / 2026-12-20 | **Search summary** |
| N41. Clearstory and Dodge 2026: 98% of GCs report fee erosion from change-order negotiations; two-thirds name unsolicited changes and T&M as the main driver; 72% use spreadsheets | [Clearstory blog](https://www.clearstory.build/construction-blog/2026-gc-change-order-report) | 2026-06-17 / 2026-12-20 | Vendor-commissioned survey; read. No sample size |
| N42. "60% of potential change order events go unidentified, and nearly half miss contractual notice deadlines" appears only on a vendor glossary; no primary source found | [Nomic glossary](https://www.nomic.ai/glossary/ai-claims-management) | Undated / 2026-12-20 | **Search summary**; absence of a primary after one targeted search |
| N43. ENR 2025 Top 400 median revenue US$672.28M | [ENR 2025 Top 400 review](https://www.enr.com/articles/61320-enr-2025-top-400-review) | 2025 / 2026-12-20 | **Search summary** |
| N44. Procore API lists daily-log delay logs and notes logs; default rate limit shown as 3,600 requests an hour | [Procore SDK reference (delay logs)](https://hexdocs.pm/procore_sdk/Procore.Api.ProjectManagementDailyLogDelayLogs.html); [Procore rate limiting](https://procore.github.io/documentation/rate-limiting) | 2026 / 2026-12-20 | **Search summary**; official endpoint page returned 404 |
| N45. AI contract tools rated weak on notice periods: "Reports standard period, misses amended one" | [Talkory](https://www.talkory.ai/blog/ai-construction-contract-review-catch-the-time-bars) | 2026-11-28 / 2026-12-20 | Vendor blog; read. Opinion, no test data |
| N46. Hunters' claims and tags: round 2 ranks the idea first and "survives"; round 1 killed it on Constructable, Datagrid and Nomic | [Round-2 notes](../sources/2026-12-20-decision-hunt-notes/round-2-imputed-knowledge.md); [Round-1 notes](../sources/2026-12-20-decision-hunt-notes/round-1-sampled-review.md) | 2026-12-20 / 2026-12-20 | Repo notes; mostly search snippets |
| N47. D-002 keeps App security and Physical AI active; D-003 widens Physical AI to devices that perceive and interpret the physical world | [DECISIONS.md](../../../DECISIONS.md); [Physical AI README](../README.md) | 2026-12-16 / 2026-12-20 | Repo decisions |

## Implications

- Do not add the idea to POTENTIAL-IDEAS (opinion). If the owner wants text-only compliance ideas at all, that needs one scope decision covering this and the product-safety gate, not one per idea.
- The useful finding for the repo is about the pattern, not this idea. Construction already shows the sequence the earlier vettings predicted: small tools in 2024–2026, then a platform buyout (Trimble and Document Crunch, Procore and Datagrid) that puts the contract and the records in one owner's hands.
- If the post-mortem in section 12 is ever run, claims consultancies are the cheapest way in, and the "unseen versus known but held back" split is the number that decides it.

## Open questions

- Does Document Crunch's "notifications when key events occur" already read Procore correspondence or change-event text, or only show the clause when a user opens a record? A demo would settle it.
- Are Magra and Aven-AI real, funded and selling? Neither has a vendor page that could be read.
- What share of time-barred claims involved an event the commercial team never saw? No source found.
- Can a contractor's AI integration read Aconex or Thinkproject correspondence on owner-procured projects without the owner's consent?
- Would contractor counsel allow a dated register of flags that can prove "should have become aware"?
- Not checked: Pype, Buildots, ALICE, Contruent, Briq, Kahua NEC, Viewpoint, Secretariat, Driver Trett, Atvero.
