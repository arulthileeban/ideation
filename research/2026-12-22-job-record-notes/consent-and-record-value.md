# Job record app: consent does not block it, but silent whole-visit listening is out, and the record is only strong once the customer signs

- **Date:** 2026-12-22
- **Type:** research note (desk research, 24 searches)
- **Status:** draft

**Research, not legal advice. No lawyer, tradesperson or customer was consulted. "Read" means the page or document was opened, often for the relevant passages only; "snippet" means only a search summary was seen. Ratings and percentages of confidence are opinions.**

## Summary

- **Does consent block it? No, if everyone is told first. Yes, for silent background listening.** ServiceTitan already sells whole-visit recording for technicians, with a consent prompt on by default [C15].
- **Deleting the audio is not a safe way round consent.** Many of the strict state laws cover using a device to "acquire" or "obtain" a conversation, not only storing it. No court ruling on this exact design was found.
- **The record helps, but an unsigned AI summary is weak.** California makes a change order enforceable only if it is written and signed before the extra work starts [D01, D02]. A summary drafted at the end of the job is too late for that.
- **Safest useful design:** the tradesperson dictates or does a short announced recap, then texts the summary for the customer to sign. Prompt for this at each scope change, not only at the end.
- **Main worry:** that design is easy to copy. Handoff and MrOddJobs already turn a contractor's voice into job documents or change orders [C18, C19].

| Design | Consent risk | Value in a dispute | Rating |
|---|---|---|---|
| 1. Silent whole-visit listening | High. Possible crime in strict states | May be thrown out | **Red** |
| 2. Same, but text only and audio never stored | Still high. Unsettled law | May be thrown out | **Red** |
| 3. Whole-visit listening after a clear notice and a yes | Manageable. Visitors, children and withdrawal are hard | Medium; high if signed | **Amber** |
| 4. Short recap both sides hear, announced first | Low | Medium; high if signed | **Green** |
| 5. Tradesperson dictates alone | Very low | Low to medium; one side's account | **Green** on consent, **amber** on value |
| 6. Design 4 or 5, plus summary sent for signature | Low | Best of the six | **Green (recommended)** |

## 1. US rules on in-person recording

### Which states need everyone's consent?

Federal law needs only one party's consent. The tradesperson counts as that party, unless the purpose is criminal or harmful [A01]. State law can be stricter.

The Reporters Committee for Freedom of the Press (RCFP) lists about 11 mainly all-party states, and says Missouri and Oregon also need it for in-person talk. Connecticut and Nevada need it for calls but **not** in person. Hawaii and Maine need it in especially private places [A01]. Vendor lists often include Connecticut without that distinction [C13].

| State | Key words in the law | Does live transcription without audio still count? (opinion) |
|---|---|---|
| **California** | Using a "recording device to eavesdrop upon or record" a confidential conversation, including face to face. Penal Code 632 [A02] | **Unsettled.** A participant could argue a transcript is not a recording. Weak ground to build on |
| **Florida** | "Aural or other acquisition of the contents" using a device; all parties must consent. 934.02, 934.03 [A03] | **Probably yes** |
| **Maryland** | Same acquisition wording; all parties. Cts. & Jud. Proc. 10-401, 10-402 [A04] | **Probably yes** |
| **Pennsylvania** | Same acquisition wording; all parties. 18 Pa.C.S. 5702, 5704(4) [A05] | **Probably yes** |
| **New Hampshire** | Acquisition **or** recording. RSA 570-A:1, A:2 [A06] | **Probably yes** |
| **Oregon** | To "obtain" any part of a conversation by any device unless all are "specifically informed". ORS 165.540(1)(c) [A07] | **Very likely yes.** Informing people is enough; the text does not ask for agreement |
| **Washington** | Any device "designed to record or transmit" a private conversation. RCW 9.73.030 [A08] | **Probably yes** |
| **Massachusetts** | To "secretly hear, secretly record" using a device. Ch. 272 s. 99 [A09] | **Yes if secret** |
| **Illinois** | A participant secretly "transmitting or recording" a private conversation. 720 ILCS 5/14-2(a)(2) [A10] | **Unsettled.** "Transcribes" appears only in the part on electronic messages |
| **Montana** | A "hidden" device that "reproduces" a conversation without everyone's knowledge. MCA 45-8-213 [A11] | **Unsettled;** a visible phone and a warning solve it |
| **Michigan** | Using a device to eavesdrop without all parties' consent. MCL 750.539c [A12] | Probably allowed for a participant, but the state's top court has not ruled |
| **Delaware** | Two laws conflict. 11 Del. C. 1335 and 2402 [A13] | Unsettled; follow the stricter one |
| **Missouri** | Device that "transmits communications by radio" or interferes with it. RSMo 542.402 [A14] | Unclear. Processing on the phone may help (inference) |

**Penalties are real.** California allows US$5,000 per violation with no proof of actual harm [A15]. In one California case a jury awarded US$120,000 for 24 calls, although the award went back for reconsideration on appeal [A16].

### Is a home visit "confidential"?

- California asks whether someone reasonably expected **not to be overheard or recorded**, not whether the topic was secret [A16].
- RCFP says conversations in a home carry the greatest expectation of privacy [A01].
- Against that, the Otter judge found that simply calling work talk "private" or "sensitive" was not enough under section 632. Medical talk was enough [B01].
- **Opinion:** a chat about a boiler is a weaker claim than a medical visit. Homes also contain family disputes, health details and children, so the app cannot rely on this.

### Does never storing audio help?

**Unsettled, and probably not enough (about 75% confidence).** No case was found on a participant using on-phone, text-only transcription in person. The nearest evidence points both ways:

- **Against:** the federal claim against Otter survived because the software allegedly captured speech "in real time" [B01]. By that logic, later deletion would not undo it (inference). That case is about online meetings, and federal law lets one party consent, so it guides state-law risk only loosely.
- **Against:** Granola says desktop audio is transcribed live and never stored. It was still sued under California's recording law. That is only an allegation so far [B03, B04].
- **For:** some state laws say "record", and a transcript is arguably different.
- **For:** processing on the phone and never training on the data removes the main reason Otter was treated as an outside eavesdropper [B01].

**Two traps when audio is deleted:**

1. Any temporary audio buffer may itself be a recording (inference).
2. In Washington, announcing the recording counts as consent, but **the announcement must also be recorded** [A08]. Deleting everything destroys that proof.

## 2. Recent lawsuits

| Case | Claim | Status found | Lesson |
|---|---|---|---|
| **Otter.ai**, N.D. Cal. 5:25-cv-06911 | Recorded online meetings without everyone's consent, kept voiceprints, trained on the data | **2026-08-13:** federal wiretap, California and Illinois voiceprint claims go ahead; computer-access claims dismissed with leave to amend. Otter answered 2026-09-17. No ruling on who is right [B01, B02] | Do not keep or train on customer speech |
| **Granola**, N.D. Cal. 3:26-cv-07926 | Hidden by design. The complaint says it can also capture in-person talk | Filed 2026-07-30; no ruling found [B03] | No stored audio did not prevent a lawsuit |
| **Fireflies**, N.D. Ill. 1:26-cv-02675 | Voiceprints taken without written consent | Combined complaint filed 2026-06-24; no ruling found [B05] | Avoid speaker recognition |
| **Sharp HealthCare**, San Diego | AI recorded **in-person** medical visits without consent | Filed late 2025; no ruling found [B06] | The AI note allegedly **stated that consent was given when it was not** |
| **Sutter and MemorialCare**, N.D. Cal. 4:26-cv-03012 | Clinicians' phones and tablets recorded **in-person** visits | Filed 2026-04-08; no ruling found [B07] | Suit names the **businesses using the tool**, not only the vendor |
| **Raphael v. Mantei**, Clark County, Wash. | Patient wanted the AI recording | 2026-08-07: clinic did not have to hand it over under a health-records law [B08] | Narrow. Does not decide consent or cover contractors |

**No lawsuit over in-home sales or technician recording was found.** Two searches is not a docket check, so treat this as "not found", not "none exist".

**California's SB 690 does not help.** It was reported signed on 2026-09-30, but it leaves sections 631 and 632 in place [B09].

### Voiceprints

Illinois requires written notice and a **written release** before collecting a voiceprint [B01]. Claimed damages are US$1,000 per negligent violation and US$5,000 per intentional or reckless one [B05].

In a June 2026 Meta ruling, the question was whether voice data **could** identify someone, not whether it was used that way. The judge declined to say exactly when a recording becomes a voiceprint [B10].

**Design rule (opinion):** do not recognise or remember speakers. Even labelling "Speaker 1" and "Speaker 2" may create voice features, so get advice before using it in Illinois. ServiceTitan says its product creates no voiceprints [C15].

## 3. If a firm requires its workers to use it

- **The worker is also a party.** In all-party states the firm needs the worker's consent as well as the customer's (inference from the statutes).
- **Union talk:** employers may not spy on union activity or give the impression of doing so [E01]. An app left running at lunch or between jobs could do this.
- **Unionised firms:** changes to working conditions generally must be bargained first [E02]. Required recording probably qualifies (opinion).
- **Current enforcement is softer.** The 2022 memo pushing limits on electronic monitoring was withdrawn on 2025-02-14 [E03]. The law itself did not change. No 2026 replacement was found.
- **Discipline is the flashpoint.** ServiceTitan tells firms they are responsible for employee notice and for checking AI scores before using them [C15].

**Opinion:** selling to a sole trader avoids nearly all of this. If selling to firms, let the worker start, stop and review each capture, and do not offer scoring.

## 4. UK and EU in brief

- **The household exemption does not fit.** It covers only purely personal activity [F01]. A tradesperson at work is outside it.
- **Audio needs strong justification.** The UK regulator (ICO) tells employers to keep audio off by default and use it only in exceptional circumstances. Continuous audio monitoring of workers is justified only rarely [F02]. **Whole-visit listening fits this badly; a short triggered recap fits much better.**
- **Tell customers.** ICO guidance for sole traders with vehicle cameras says to inform customers, including when audio is on [F03].
- **Legal basis:** worker consent is usually not valid because of the power imbalance [F04]. For customers, legitimate interests or contract may fit a short recap (opinion). No ICO guidance on this exact use was found.
- **Germany is stricter.** Recording someone's private speech without authority can be a crime, with up to three years in prison [F05].
- **UK paperwork still applies.** For contracts made in the home, required information must be given on paper, or another durable form if the customer agrees, before the customer is bound [F06].

## 5. How products get consent, and how often people refuse

| Product | What it does |
|---|---|
| **ServiceTitan Field Pro** | Prompt on arrival with a script to read or play. Recording starts only after the technician confirms. A firm can turn this off and can stop technicians ending a recording. Audio is kept while the account is active [C15] |
| **Rilla** | Tells representatives to state recording confidently as a benefit, rather than ask nervously. Treats carrying on as consent [C13] |
| **Granola** | The user starts it manually; notice tools are optional, according to the complaint [B03, B04] |

### Refusal rates

| Setting | Result | Why to be careful |
|---|---|---|
| **In-home sales, strict states (Rilla)** | 0.3% refused in 10,000 appointments [C13] | Vendor marketing. The sample was already **recorded** appointments, so refusals and unasked customers may be missing |
| **Medical visits, randomised trial** | 22 patients refused; 99.92% agreed [C14] | Trusted setting, one health system |
| **Medical visits, UCLA trial** | Fewer than 10% refused [C16] | Reported second-hand |
| **Medical study of consent wording** | 81.6% agreed after basic facts, **55.3%** after hearing about AI, storage and company involvement [C17] | Small study, 103 patients. Snippet and trade press only |

**No independent figure for home repair was found.** Best guess: 1–10% refuse when asked briefly, more when given full detail (estimate, low confidence). The last row matters most: people agree more readily when they are told less, so a high "yes" rate may not mean informed consent.

**Technician behaviour is the bigger unknown.** No evidence was found on how often workers skip the consent line.

### Alternatives

- **Spoken recap:** "I'll record a one-minute summary so we both have it. OK?" Everyone knows, it is brief, and errors get corrected on the spot.
- **Dictation alone:** if nobody else is speaking, there is no conversation to record. Do it in the van. Customer personal data still needs care.
- **Signed summary by text:** no recording of the customer at all, and the strongest proof of agreement.

## 6. Does the record help in a dispute?

### Contract rules come first

| State | Rule | Without a signature |
|---|---|---|
| **California** | Home improvement contracts over US$500 **and changes** must be written and signed before that work starts [D01]. A change order must state scope, price change and effect on payments or finish date [D02]. Small repair jobs up to US$750 have a separate form [D03] | Contractor may still recover to prevent unjust enrichment [D02]. An older top-court case enforced oral remodelling contracts on its facts [D04] |
| **New York** | Contract and all amendments must be written and signed by all parties [D05] | Appeal courts differ. In a 2026 case the contractor could not enforce the contract but won the value of finished work, and lost contract interest and legal fees [D06] |
| **Pennsylvania** | Must be written, signed and complete; specifications change only by signed change order. Applies above US$500 [D07] | Not enforceable against the owner under the statute |
| **Maryland** | Written and signed by each party [D08] | Not checked |
| **Massachusetts** | Written contract above US$1,000; no work before signing [D09] | Not checked |

**What this means:**

- A recorded "yes, go ahead" does not meet a signature rule.
- It can still help show what work was requested, done and worth. That matters because fallback claims turn on value and fairness.
- **The product must act before extra work starts.** An end-of-job record comes after the moment that matters most.

### Electronic signatures

- A contract or signature cannot be refused just because it is electronic [D10].
- **A recorded oral statement generally does not count as the electronic version of a notice the law requires in writing** [D10].
- Required consumer notices need specific electronic consent steps [D10]. California's own e-signature law also excludes some cancellation-notice rules [D11].
- **Whether a customer texting "yes" is a valid signature on a change order was not settled by this research.** A tap-to-sign page showing scope, price and schedule is safer.

### Can it be used as evidence?

- **Customer's own words:** usually allowed against them [D12]. But someone must show the summary is accurate, which is hard without audio.
- **Business records:** routine records made at the time can qualify, unless they look untrustworthy [D13, D14]. An AI rewrite of a conversation invites that challenge.
- **Deleted audio:** not automatically fatal. Other proof is allowed if originals were lost or destroyed without bad faith [D15, D16]. **Deleting after a dispute is expected is dangerous;** federal courts can impose remedies for lost electronic evidence [D17]. The app needs a "stop deleting" switch.
- **AI errors:** one federal court refused to consider auto-generated transcripts because they contained errors [D18]. In a 2026 Delaware case, AI transcripts were used without challenge and carried weight against the official minutes [D19].
- **New AI evidence rule:** proposed federal Rule 707 has stalled and is at least three years away [D20].
- **Illegal capture is worse than none.** California, Washington and Florida bar evidence from unlawful recording [A02, A17, A18].

### Small claims

California's guidance is simply to bring organised paperwork and copies for the judge and the other side. Businesses can claim up to US$6,250 and individuals generally up to US$12,500 [D21]. **Opinion:** dated photos and a signed one-page summary will be more use than a transcript. No data was found showing that such records raise win rates or speed up payment. One vendor's claim that 30–40% of change orders are disputed names no source [C19].

### How it can hurt the user

- The other side can demand transcripts and drafts.
- It may capture the tradesperson admitting fault, guessing a price or promising a date.
- It can show that extra work began **before** a signature.
- A wrong AI line becomes the tradesperson's own statement once sent.
- An automatic "customer consented" line, if false, is worse than silence, as alleged against Sharp [B06].

## 7. Recommended design

**"Recap and sign", triggered at each change.**

1. **Tradesperson taps to start.** No background listening. Photos and notes at any time.
2. **Dictate alone, or do a 30–60 second recap with the customer.** For the recap, the app shows and speaks a notice, then waits for a yes.
3. **Process on the phone.** No voiceprints, no speaker recognition, no training on customer data, no vendor copy.
4. **Draft in fixed fields:** agreed work, change, price difference, schedule effect, photos, next step. Uncertain items are flagged, never guessed.
5. **Tradesperson edits and approves.**
6. **Customer gets a link to correct or sign.** Extra work is marked "not approved" until signed.
7. **Keep the signed version, edit history and photo times.** Offer to keep the short recap audio with consent, because it is the best proof if the summary is challenged. Whole-visit audio should not exist.
8. **State forms:** do not claim the output is a legal contract until templates are checked state by state.

### What is lost compared with whole-visit listening?

| | Whole visit | Recap and sign |
|---|---|---|
| Details nobody thought to mention | Better | **Lost** |
| Effort | Lower in theory | One extra minute |
| People recorded by accident | Family, neighbours, children | Few |
| Proof the customer agreed | Weak unless signed | **Strong** |
| Correcting mistakes | Later, if ever | On the spot |
| Existing rivals | ServiceTitan, Rilla | Handoff, MrOddJobs |

**Estimate:** recap and sign keeps most of the dispute value, perhaps 70–90%, because disputes turn on agreed scope and price. It keeps less of the "I did not have to do anything" appeal. Neither is tested.

## Verdict

| Question | Answer | Confidence |
|---|---|---|
| Does consent block the idea? | **No.** It blocks the silent version | 90% |
| Does deleting audio solve consent? | **Probably not**, and no direct ruling was found | 75% |
| Is an unsigned AI summary worth much? | **Some.** Supporting evidence, not a contract | 75% |
| Is a signed summary worth much? | **Yes,** if signed before the extra work and it meets state rules | 85% |
| Is recap and sign the best design? | **Yes** on risk against value | 80% |
| Is that design defensible as a product? | **Doubtful.** Similar voice tools exist | 65% |

**Overall: green for recap and sign, amber for announced whole-visit listening, red for silent listening.** The legal risk can be designed away. The remaining question is commercial: will tradespeople do a one-minute recap and send it, when existing apps already offer something close?

**Cheapest next test (opinion):** ask 10 tradespeople to use an ordinary voice memo and a signable text on their next five jobs. Count how many recaps happen, how many customers sign, and how many scope changes are signed **before** work starts.

## Not found or not checked

- Any ruling on in-person, on-phone, text-only transcription by a participant.
- Any lawsuit against in-home sales or technician recording tools.
- Independent refusal rates in home services, or how often workers skip the notice.
- Any data on dispute win rates or faster payment from job records.
- Whether a "yes" by text satisfies California, New York or Pennsylvania signature rules.
- Current status of the Sharp, Sutter, Granola and Fireflies cases beyond the sources below. Dockets were not checked.
- The full *Hinerfeld-Ward v. Lipian* opinion (188 Cal.App.4th 86, 2010). A snippet says it allowed an oral home improvement contract to be enforced to avoid unjust enrichment.
- State privacy laws, licensing penalties, insurance, and home improvement rules outside the five states above.
- State limits on workplace recording, and Canada and Australia.

## Evidence

All checked 2026-12-22. "Undated" means no publication date was seen.

### A. Recording law

| Ref | Source | Date | Read? |
|---|---|---|---|
| A01 | [RCFP recording guide, introduction](https://reporterscommittee.org/introduction-to-reporters-recording-guide/) | Undated | Read. Written for journalists |
| A02 | [California Penal Code 632](https://california.public.law/codes/penal_code_section_632) | Current code copy | Read; unofficial mirror |
| A03 | Florida [934.02](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.02.html), [934.03](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.03.html) | Current code | Read |
| A04 | Maryland [10-401](https://mgaleg.maryland.gov/mgawebsite/Laws/StatuteText?article=gcj&section=10-401), [10-402](https://mgaleg.maryland.gov/mgawebsite/Laws/StatuteText?article=gcj&section=10-402) | Current code | Read |
| A05 | [Pennsylvania 18 Pa.C.S. ch. 57](https://www.legis.state.pa.us/WU01/LI/LI/CT/HTM/18/00.057..HTM) | Amended 2026-10-22, on police recordings | Read |
| A06 | [New Hampshire RSA 570-A](https://gc.nh.gov/rsa/html/LVIII/570-A/570-A-mrg.htm) | Current code | Read |
| A07 | [ORS 165.540](https://oregon.public.law/statutes/ors_165.540); upheld in [Project Veritas v. Schmidt, 9th Cir. en banc](https://cdn.ca9.uscourts.gov/datastore/opinions/2025/01/07/22-35271.pdf) | 2025-01-07 (case) | Statute read; case summary read |
| A08 | [RCW 9.73.030](https://app.leg.wa.gov/rcw/default.aspx?cite=9.73.030) | Current code | Read |
| A09 | [Massachusetts ch. 272 s. 99](https://malegislature.gov/Laws/GeneralLaws/PartIV/TitleI/Chapter272/Section99) | Current code | Read |
| A10 | Illinois [14-1](https://www.womenslaw.org/laws/il/statutes/514-1-definitions), [14-2](https://www.womenslaw.org/laws/il/statutes/514-2-elements-offense-affirmative-defense) | Undated copy | Read; mirror, because the state site did not load |
| A11 | [Montana 45-8-213](https://archive.legmt.gov/bills/mca/title_0450/chapter_0080/part_0020/section_0130/0450-0080-0020-0130.html) | Code copy | Read |
| A12 | [MCL 750.539c](https://www.legislature.mi.gov/Laws/MCL?objectName=mcl-750-539c); [RCFP Michigan](https://reporterscommittee.org/reporters-recording-guide/michigan); [Sullivan v. Gray](https://hallapproved.com/mi/cases/appeals/1982/1579962/) | 1982 (case) | Read. The case was about a phone call |
| A13 | [RCFP Delaware](https://reporterscommittee.org/reporters-recording-guide/delaware); [11 Del. C. 1335](https://delcode.delaware.gov/title11/c005/sc07/index.html) | Undated | Read |
| A14 | [RSMo 542.402](https://revisor.mo.gov/main/OneSection.aspx?section=542.402); [RCFP Missouri](https://reporterscommittee.org/reporters-recording-guide/missouri) | Current code | Read. RCFP says few cases interpret it |
| A15 | [California Penal Code 637.2](https://california.public.law/codes/penal_code_section_637.2) | Current code copy | Read |
| A16 | [Flanagan v. Flanagan, 27 Cal.4th 766](https://scocal.stanford.edu/opinion/flanagan-v-flanagan-32179) | 2002 | Read. Phone calls, not in person |
| A17 | [RCW 9.73.050](https://app.leg.wa.gov/rcw/default.aspx?cite=9.73.050) | Current code | Read |
| A18 | [Florida 934.06](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0900-0999/0934/Sections/0934.06.html) | Current code | Read |

### B. Lawsuits

| Ref | Source | Date | Read? |
|---|---|---|---|
| B01 | [Otter order, Dkt. 68](https://storage.courtlistener.com/recap/gov.uscourts.cand.454675/gov.uscourts.cand.454675.68.0.pdf) | 2026-08-13 | Most of the order read. Takes the complaint's claims as true |
| B02 | [Otter answer, Dkt. 80](https://storage.courtlistener.com/recap/gov.uscourts.cand.454675/gov.uscourts.cand.454675.80.0.pdf) | 2026-09-17 | First page read |
| B03 | [PPC Land on Granola](https://ppc.land/granola-sued-for-recording-meetings-without-consent-to-train-ai-models/); [Holland & Knight](https://www.hklaw.com/en/insights/publications/2026/08/the-wave-continues-to-build) | 2026-07 to 08 | Read. Complaint itself not opened |
| B04 | [Granola security page](https://www.granola.ai/security) | Undated | Read. On phones, audio is cached and then transcribed |
| B05 | [Fireflies combined complaint](https://storage.courtlistener.com/recap/gov.uscourts.ilnd.496785/gov.uscourts.ilnd.496785.27.0.pdf) | 2026-06-24 | Read in part. Allegations |
| B06 | [KPBS on Sharp](https://www.kpbs.org/news/health/2025/12/11/lawsuit-claims-sharp-healthcare-secretly-recorded-exam-room-conversations-without-patient-consent) | 2025-12-11 | Read. Allegations |
| B07 | [Sutter and MemorialCare complaint](https://www.alstonprivacy.com/wp-content/uploads/2026/04/US_DIS_CAND_4_26cv3012_d13525803e781_COMPLAINT_Class_against_All_Defendants_Filing_fee_-1.pdf) | 2026-04-08 | Read in part. Allegations. Search summary says Abridge, the vendor, is not a defendant |
| B08 | [Data Protection Report on Raphael v. Mantei](https://www.dataprotectionreport.com/2026/12/ai-and-health-care-clinics-ambient-audio-recordings-not-discoverable/) | 2026-12 | Read. Law-firm summary of a trial court ruling |
| B09 | [Basil on SB 690](https://basilai.app/articles/2026-10-05-sb-690-signed-cipa-ai-notetaker-wiretap-liability-intact.html) | 2026-10-05 | Read. Competing vendor; bill text not checked |
| B10 | [Delgado v. Meta order](https://www.courthousenews.com/wp-content/uploads/2026/06/delgado-v-meta-unsealed-summary-judgment-order.pdf) | 2026-06-25 | Key passages read |

### C. Products and refusal rates

| Ref | Source | Date | Read? |
|---|---|---|---|
| C13 | [Rilla, 10,000 calls](https://www.rilla.com/learn/rilla-labs/blogs/10000-sales-calls-analyze) | 2026-07-24 | Read. Vendor marketing |
| C14 | [Randomised trial of ambient AI](https://pmc.ncbi.nlm.nih.gov/articles/PMC12858090) | Trial from late 2024 | Key passages read |
| C15 | [ServiceTitan Field Pro v2 privacy](https://help.servicetitan.com/docs/recording-ai-and-privacy-in-field-pro-v2.md) | 2026-12-08 | Read. Vendor documentation |
| C16 | [Medical Economics](https://www.medicaleconomics.com/view/ai-scribes-fail-to-note-patient-experiences-u-k-review-finds) | 2026-09-04 | Read; trial itself not opened |
| C17 | [TechTarget](https://www.techtarget.com/patientengagement/news/366628054/How-to-request-patient-consent-for-using-ambient-listening) on [JAMA Network Open study](https://media.jamanetwork.com/10.1001/jamanetworkopen.2025.22400) | 2025-07 | Article passage read; study snippet only |
| C18 | [Handoff voice to documents](https://www.handoff.ai/blog/talk-it-out-handoff-now-transcribes-your-voice-into-project-docs) | Undated | Read. Vendor |
| C19 | [MrOddJobs voice change orders](https://mroddjobs-site.pages.dev/insights/change-orders-no-laptop) | 2026-02-26 | Read. Vendor; its 30–40% dispute figure has no named source |

### D. Contracts and evidence

| Ref | Source | Date | Read? |
|---|---|---|---|
| D01 | [California B&P 7159](https://california.public.law/codes/business_and_professions_code_section_7159) | Current code copy | Key passages read |
| D02 | [California B&P 7159.6](https://california.public.law/codes/business_and_professions_code_section_7159.6) | Current code copy | Read |
| D03 | [California B&P 7159.10](https://california.public.law/codes/business_and_professions_code_section_7159.10) | Current code copy | Key passages read |
| D04 | [Asdourian v. Araj](https://scocal.stanford.edu/opinion/asdourian-v-araj-30718) | 1985 | Key passages read. Fact-specific and split |
| D05 | [New York GBL 771](https://newyork.public.law/laws/n.y._general_business_law_section_771) | Current code copy | Read |
| D06 | [Amber Well Drilling v. Reed, 2026 NY Slip Op 02539](https://www.nycourts.gov/reporter/current/3dseries/2026/2026_02539.shtml) | 2026 | Read |
| D07 | [Pennsylvania Act 132 of 2008](https://www.legis.state.pa.us/WU01/LI/LI/US/HTM/2008/0/0132..HTM) | Amended 2014 | Section 7 read. Later exceptions and cases not checked |
| D08 | [Maryland Business Regulation 8-501](https://mgaleg.maryland.gov/mgawebsite/Laws/StatuteText?article=gbr&section=8-501) | Current code | Read |
| D09 | [Massachusetts ch. 142A s. 2](https://malegislature.gov/Laws/GeneralLaws/PartI/TitleXX/Chapter142A/Section2) | Current code | Key passages read |
| D10 | [Federal ESIGN Act, 15 USC 7001](https://www.law.cornell.edu/uscode/text/15/7001) | Current code | Read |
| D11 | [California Civil Code 1633.3](https://california.public.law/codes/civil_code_section_1633.3) | Current code copy | Key passages read |
| D12 | [Federal Rule of Evidence 801](https://www.law.cornell.edu/rules/fre/rule_801) | Current rule | Key passages read |
| D13 | [Federal Rule of Evidence 803(6)](https://www.law.cornell.edu/rules/fre/rule_803) | Current rule | Key passages read |
| D14 | [California Evidence Code 1271](https://california.public.law/codes/evidence_code_section_1271) | Current code copy | Read |
| D15 | [Federal Rule of Evidence 1004](https://www.law.cornell.edu/rules/fre/rule_1004) | Current rule | Read |
| D16 | [California Evidence Code 1523](https://california.public.law/codes/evidence_code_section_1523) | Current code copy | Read |
| D17 | [Federal Rule of Civil Procedure 37(e)](https://www.law.cornell.edu/rules/frcp/rule_37) | Current rule | Key passages read |
| D18 | [Bloomberg Law on Dixon v. Royal Live Oaks Academy](https://news.bloomberglaw.com/litigation/ai-notetaking-poses-wiretapping-discovery-and-ethical-pitfalls) | Case 2024 | Article passage read; opinion not opened |
| D19 | [Sidley on a Delaware Chancery opinion](https://www.sidley.com/en/insights/newsupdates/2026/09/when-the-meeting-minutes-and-the-ai-transcript-dont-match-litigation-insights-from-delaware-chancery) | Opinion 2026-08-28 | Article read; opinion not opened |
| D20 | [Bloomberg Law on Rule 707](https://news.bloomberglaw.com/bloomberg-law-analysis/analysis-proposed-fre-707-stalls-but-is-that-such-a-bad-thing) | 2026-05-15 | Opening read |
| D21 | California courts: [trial preparation](https://selfhelp.courts.ca.gov/small-claims/trial), [limits](https://courts.ca.gov/selfhelp-smallclaims.htm) | Undated | Read |

### E and F. Workers, UK and EU

| Ref | Source | Date | Read? |
|---|---|---|---|
| E01 | [NLRB on interfering with employee rights](https://www.nlrb.gov/about-nlrb/rights-we-protect/the-law/interfering-with-employee-rights-section-7-8a1) | Undated | Key passages read |
| E02 | [NLRB on bargaining in good faith](https://www.nlrb.gov/about-nlrb/rights-we-protect/the-law/bargaining-in-good-faith-with-employees-union-representative) | Undated | Key passages read |
| E03 | [NLRB on memo GC 25-05](https://www.nlrb.gov/news-outreach/news-story/gc-25-05-rescission-of-certain-general-counsel-memoranda) | 2025-02-14 | Read. Withdraws GC 23-02 |
| F01 | [GDPR Article 2](https://gdpr-info.eu/art-2-gdpr/) | Current text | Key passage read |
| F02 | [ICO on methods of monitoring workers](https://web.archive.org/web/20260923032755/https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/employment/monitoring-workers/specific-data-protection-considerations-for-different-ways-or-methods-of-monitoring-workers/) | Archived 2026-09-23 | Audio passages read |
| F03 | [ICO on dashcams for small businesses](https://web.archive.org/web/20260225032421/https://ico.org.uk/for-organisations/advice-for-small-organisations/cctv-and-dashcams/dashcams-and-uk-gdpr-what-small-businesses-need-to-know/) | Archived 2026-02-25 | Audio passages read. Vehicles, not homes |
| F04 | [ICO on data protection and monitoring workers](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/employment/monitoring-workers/data-protection-and-monitoring-workers/) | Undated | Key passages read through an archived copy |
| F05 | [German Criminal Code s. 201, English](https://www.gesetze-im-internet.de/englisch_stgb/englisch_stgb.html) | Current translation | Read |
| F06 | [UK Consumer Contracts Regulations 2013, reg. 10](https://www.legislation.gov.uk/uksi/2013/3134/regulation/10) | 2013 | Key passages read. Exceptions, including for repairs, not checked |
