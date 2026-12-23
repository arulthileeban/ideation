# Will a third-party machine record be trusted, paid for and shared? (idea 1)

- **Date:** 2026-12-22
- **Scope:** US first, UK second. Desk research, not legal advice. No interviews.
- **Method:** 28 web searches plus page reads. "Read" means the page or PDF text was opened. Web pages came through a fetch tool that summarises them; the court PDFs, the federal rules agenda book and the NAIC documents were read as extracted text (in parts, not cover to cover). "Snippet" means only a search result was seen.
- IDs such as [A03] point to the evidence table at the end.

## Verdicts

| Risk | Verdict | Confidence |
|---|---|---|
| 1a. Insurers and courts will not **trust** the record | **Not fatal for the time-stamped data. Close to fatal for an automated verdict sold on its own.** A court has already decided a leak claim on dated water-use records [A01]. An automated report whose method was secret was thrown out [A03]. | Medium-high on the data; medium on the verdict |
| 1b. Insurers will not **pay** for it | **Unproven.** Insurers do buy third-party reports, but published prices are low: about US$10–40 automated, about US$300–509 for a written narrative [A06–A09]. No one was found paying per claim for a water onset record. | Low-medium |
| 2. Insureds will not **share** logs that can hurt them | **Fatal if sharing is requested after a loss. Survivable if agreed before the loss in return for money or better cover.** Every working precedent found is of the second kind. | Medium-high on the first half; medium on the second |

**The finding that matters most (opinion).** Dashcams are the usual comparison, and they mislead. A dashcam mostly protects the insured and the insurer *together* against an outside claimant. A water onset record sits *between* the insured and the insurer. The water use that matches the dashcam pattern is **subrogation**: insurer and insured against the plumber, part maker or subcontractor. Lead with that, not with "sudden or gradual".

## 1. Precedents

| Precedent | Who pays, and price | How it became accepted, and how long | Who it helps |
|---|---|---|---|
| **Hail and wind reports** | Insurers, adjusters, roofers. US$9.95 (Hail Point) [A06]; US$40 automated or US$509 for a written single-day forensic report (AnythingWeather) [A07]. Cotality and Verisk publish no price [A08] | On sale to claims adjusters since at least 2001, built on public radar data [A10]. Now sold inside claims software [A08]. "Trusted by most major carriers" is a vendor claim | Both. Either side can buy one |
| **Lightning (STRIKEnet)** | Carriers, fire investigators, adjusters. Base price not found | Launched 1992. Trade press called it the standard by 2014, about 22 years later [A11] | Mainly insurers screening claims; also honest insureds |
| **Vehicle event data recorders** | Insurers, reconstruction firms. CrashScan: US$150 device plus about US$300 per narrative report. The vendor's CEO said a conventional download costs insurers thousands per vehicle [A09] | Bosch says its tool has been in use since 2000 [A12]. A 2015 federal law gave the data to the owner or lessee, with access by consent or court order [A13]. In 2021 a defence lawyer still doubted courts would accept the new low-cost reports [A09] | Either side |
| **UK car telematics** | The insurer, as part of the policy | First reported use to defend a policyholder at trial was 2016. An insurer employee explained the data and was cross-examined; the insurer avoided £22,250 [A14]. In 2023 a judge ranked it the most reliable evidence of impact and found the claimants dishonest [A15] | Insurer, and its own policyholder against outsiders |
| **Commercial dashcams** | The insurer subsidises: Northland up to US$300 per vehicle a year **or** 10% off [A16]; RLI free cameras plus up to 5% off [A17] | Survey of legal and insurance experts: footage cleared the driver in more than half of claims [A18]. About 30% of fleets still resisted in 2019 [A19] | Mostly both, against third parties |
| **Reefer temperature logs** | Shipper or carrier, as an operating cost | Normal evidence in produce disputes, but contested. The carrier's log does not override an independent recorder, and a missing recorder report counts against whoever lost it [A20] | Whoever holds the better log |
| **Electrical-fire sensor (Ting)** | Insurers, as prevention | Sold on fewer claims, not on evidence. No claims-evidence product found [A21] | Not a precedent for evidence |
| **Flood sensor (FloodFlash)** | Insured rents the insurer's sensor for US$200 a year [A22] | The policy makes the reading itself the trigger. Payouts reported in about 10 hours or less [A23] | Both, because the rule is agreed in advance |

**What the working cases share (opinion)**
- The data describes a **physical fact** (hail size, speed, water depth), not a coverage conclusion.
- It is collected **before anyone knows there will be a dispute**.
- Either the source is outside the insured's control (radar), or the insured agreed to it up front for a benefit.
- Acceptance took roughly 10–20 years for weather data. Policy wording is the fast route: FloodFlash needed no court to accept its sensor.

**Failures and warnings**
- **Secret method, evidence excluded.** *Hernandez v. Citizens* (Miami-Dade Circuit Court, 2021-03-24). The policyholder's engineer relied on a CoreLogic wind report. He could not state its method, error rate or peer review because it was proprietary, so his wind-speed testimony was barred [A03]. This is one trial-court order and not binding elsewhere. A competitor's blog says different automated reports often disagree for the same address and date [A04].
- **Contrast: same kind of report, admitted.** *PMJ Bleu Terre v. AmTrust* (W.D. Tex., 2023-04-05). The policyholder's engineer used a Stormersite hail history plus his own roof inspection and other sources. The insurer's motion to strike was denied; its objections went to cross-examination [A05].
- **Vendor captured by the payer.** After Hurricane Sandy, a federal magistrate judge found that an engineering firm's revision of a report was baseless and ordered insurers to disclose drafts in related cases [A24]. FEMA was later negotiating to settle more than 2,000 claims [A25].
- **Programmes can be withdrawn.** Progressive stopped new enrolments in its Motive dashcam programme on 2026-07-01, apparently to change technology provider [A26].

## 2. Admissibility and weight

### Real cases on water data

- **For the insurer: *Croxdale v. Travelers* (S.D. Iowa, 2025-06-23) [A01].** This is the closest precedent found.
  - Travelers obtained utility records for an empty house: no use to mid-December, then 1,000 gallons, then 28,000 gallons in the next month.
  - Its engineer used those and other utility records to date the leak to 2022-01-12, about a month before the water was shut off.
  - The insureds offered no evidence against the date. The insurer won summary judgment, and the bad-faith claim failed too.
  - **It also cuts against the idea:** monthly utility bills plus one engineer were enough. The insurer did not need a new vendor.
- **Against the insurer: *Nargizyan v. State Farm* (Cal. Court of Appeal, 2026-05-14) [A02].** State Farm denied a kitchen-pipe leak as continuous seepage. Its engineer had not estimated when the leak began. The court reversed judgment for State Farm and revived the bad-faith claim. It also noted the engineering firm had been hired by State Farm more than 3,000 times. Read through a policyholder law firm's blog, not the opinion.
- **Why an exact date is worth money.** *Croxdale* discusses two earlier cases, *Wheeler v. Allstate* (10th Cir. 2017) and *Hicks v. American Integrity* (Fla. App. 2018), where insureds with expert proof of first-13-day damage defeated summary judgment. *Croxdale* itself refused to split the damage [A01]. So the value of onset dating depends on the state.
- **Not found:** any reported decision admitting or excluding data from a leak sensor, smart water meter or smart-home device in a property claim. In 2022 the device insurer Hartford Steam Boiler said it had not yet seen its devices used in claims litigation [A27].

### US rules

- **Authentication is easy.** Rule 902(13) lets a qualified person certify a record made by a process that gives accurate results. Rule 902(14) does the same for copied data verified by digital identification, such as a hash. Neither settles reliability; the official note keeps that objection open [A28].
- **Signing is therefore worth little by itself (opinion).** It proves the file was not changed. It does not prove the sensor was right, placed well or working.
- **Reliability is the real test.** Courts ask whether the method was tested, its error rate, peer review, standards and general acceptance. *Hernandez* failed on all of them [A03].
- **Records made for a dispute are weaker.** Under Rule 803(6), an opponent can argue that a record was prepared in anticipation of litigation and favours its maker. The notes cite *Palmer v. Hoffman*, where an accident report was excluded for that reason [A29]. A log running all year is stronger than a report ordered after the loss (opinion).
- **AI rule: proposed Rule 707 is not in force** [A30].
  - It was published in 2025. Of 59 comments, 3 gave unqualified support, 27 wanted changes and 27 opposed it.
  - In May 2026 the committee did not adopt it. It carried a narrower draft to a 2026-10-15 conference.
  - The draft covers "artificial intelligence" only. It would ordinarily require an expert, with other proof allowed in exceptional circumstances.
  - Its draft note asks for validation in similar conditions, audit records, independent evaluation and access for the opponent. It says Rule 902(13) certification is not enough for expert-like output.
  - The result of the October meeting was not found.
- **Limit:** these are federal rules. State courts use their own, though Florida's test in *Hernandez* closely tracks the federal one.

### UK

- **Getting records in is easier.** Under the Civil Evidence Act 1995, a business record certified by an officer is admissible without further proof, subject to the court's discretion [A31]. Weight depends on factors such as how soon it was made, motive to misrepresent, and whether it was made for a particular purpose [A32].
- **Computer evidence is under review, but for criminal cases.** The Ministry of Justice consulted from January to April 2025 on the presumption that computers work correctly. No outcome was found. One commentary says civil courts never adopted that presumption [A33].
- **A gradual-damage finding does not end a UK claim.** The insurer must prove the exclusion. The Financial Ombudsman is likely to side with a customer who could not reasonably have known about hidden damage [A34]. So the record must show **when the customer could have known**, not only when the leak began. An ignored alert would then be strong evidence against the insured (opinion).

## 3. Will insureds share?

### Levers an insurer has after a loss

- **Duty to cooperate: real but limited.** Policies require records and examinations under oath, and an unexcused refusal can forfeit cover. Many states also need a wilful breach or harm to the insurer. Requests for electronic data must be relevant and specific [A35] (snippets). No case on sensor data was found.
- **Discovery is broader.** A defence lawyer says fleets should treat all stored footage as discoverable; not reviewing it is no protection [A36].
- **Utility records are a way round the insured** [A01].
- **Deletion usually beats all of these.**
  - Nest thermostat data could be deleted after ten days [A37]. Unflagged fleet video is typically kept 30 days at most [A36].
  - Federal Rule 37(e) applies only once litigation should have been anticipated. The harshest penalties need intent to deprive the other side [A38].
  - Routine deletion before a claim is therefore usually safe for the insured (opinion).

### Who controls the data

| Holder | Position |
|---|---|
| Building owner or insured | Usually able to agree by contract. No US law giving owners title to leak data, like the 2015 vehicle-data law, was found |
| Device vendor | Its terms may let it keep the data in its own cloud; a subpoena may be needed [A37]. LeakBot tells the insurer whether and how quickly a leak was found, and the repair details [A39] |
| Tenant | New York City bars owners of smart-access buildings from disclosing data they collect, with narrow exceptions [A40]. Law-firm summaries say utility data is capped at monthly totals [A41]. **That could block fine-grained water data from individual flats in covered buildings** (opinion) |
| Utility | Customer consent rules were not researched. *Naperville* (7th Cir. 2018) held that a public utility's 15-minute **electricity** readings are a search, but a reasonable one. It concerns government, not insurers [A42] |

Common-area, riser and plant-room sensors avoid most tenant issues (opinion).

### Exposure for the insurer

- **An automated denial is dangerous; a documented one is protective.** Compare *Nargizyan* (no duration evidence, bad faith revived) with *Croxdale* (dated records, bad faith dismissed) [A01, A02].
- **The regulator treats vendor output as the insurer's own decision.** The NAIC AI bulletin covers claims. It tells insurers to vet third-party data and AI, and to seek audit rights and vendor cooperation with regulators [A43]. The NAIC list dated 2026-12-03 shows 30 adopting jurisdictions: 28 states, DC and Puerto Rico. California, Colorado and New York are listed with their own rules or guidance [A44].
- **Human-review laws are coming close.** Florida HB 527 would have barred denials based only on AI. It passed the House 108–0 and died in the Senate on 2026-03-13 [A45]. Other states' bills were not surveyed.

### How telematics and dashcam sellers got consent

1. **Money or free hardware first** [A16, A17].
2. **A story about being cleared**, backed by numbers [A18].
3. **Claims use written into the terms.** Consumer Reports found nearly all car telematics programmes allow it [A46] (snippet). RLI says openly that it uses the data in claims decisions [A17].
4. **Not found:** any insurer promising *not* to use sensor data to deny a claim. One 2022 trade article says Chubb-style sensors could be used to refute claims [A27], and a UK ethics consultant calls leak devices a possible Trojan horse [A47].

**Why this may not transfer to water**
- The insured's upside is smaller: there is often no outside claimant to be cleared of.
- Some fleets still resisted even with that upside [A19].
- **Bad selection:** owners with old pipes and slow leaks have most reason to refuse. Those who agree may be the ones who rarely need the record (opinion).

## 4. Neutrality

**Yes, who pays matters, but structure matters more.** *Nargizyan* and the Sandy cases show courts looking at repeat-hire vendors and edited drafts [A02, A24]. Hail reports survive because either side can buy the same data.

| Structure | Solves sharing? | Solves neutrality? | Judgement (opinion) |
|---|---|---|---|
| Insurer buys a report after the loss | No | No | Weakest. This is an ordinary retained expert |
| Insured buys and chooses whether to show it | Partly; only good news appears | No | Expect selective disclosure |
| Both sides get the same record at the same time | Partly | Mostly | Needed, but not enough alone |
| Record collected continuously, terms fixed before loss | Yes, if capture is automatic | Mostly | Strong |
| Condition of cover, with a deductible cut or credit | **Yes** | Partly | **Best route to sharing.** Insight Risk already halves a US$250k water deductible for timely alert response (prior report L25) |
| Sensor reading is the agreed trigger | Yes | Yes | Cleanest, but a different product: FloodFlash-style cover [A22] |
| Subrogation only | Yes; interests align | Less important | **Best first use** |

**Limits of the condition-of-cover route**
- Some courts will not forfeit cover for a breached condition unless the insurer was harmed [A48] (snippet).
- A harsh condition punishes the insured for an offline sensor and may put brokers off (opinion). A credit is safer than a forfeiture.
- It needs a carrier or MGA to change policy terms, so the first sale is slower.

## 5. Strongest reasons it fails

1. **Free substitutes.** Utility bills and one engineer won *Croxdale* [A01].
2. **Low price anchors.** Automated reports sell for US$10–40 [A06, A07]. At US$40, 100,000 reports a year is only US$4M (arithmetic, not a forecast).
3. **No proven buyer.** No per-claim purchase of a water onset record was found, and no litigation use of leak devices by 2022 [A27].
4. **Insurers pay for prevention, not proof.** Ting, Northland and RLI fund devices or discounts, not records.
5. **Automated verdicts attract the most legal attack** and will usually need a human expert, which adds cost.
6. **Coverage gaps.** A puck dates when water reached the puck, not when the leak began (opinion). An offline sensor gives nothing.
7. **More truth is not always welcome.** A clear record can force an insurer to pay, or show an owner ignored alerts.

**Strongest reasons it works**
1. Dated water records have already decided a claim and defeated a bad-faith allegation [A01].
2. Denying without duration evidence is now visibly risky in California [A02].
3. Short data retention makes early capture valuable [A36, A37].
4. In some states a day-level date changes how much is owed [A01].

## 6. Design choices the evidence supports

1. **Sell a record, not a verdict.** State facts: first water contact, flow, alerts, response, gaps. Leave cause and coverage to a named human expert.
2. **Lead with subrogation and responded-in-time credits.** Interests align there. Offer sudden-or-gradual dating later.
3. **Get consent at bind or install**, in the policy or programme terms, with a credit attached. Say plainly that the record may be used in claims, for or against.
4. **Give both sides the same record at the same time.** Keep every version and draft.
5. **Capture automatically when an alert fires**, before vendor deletion.
6. **Publish the method, error rates and validation tests**, and let opponents test it. A secret model is the *Hernandez* mistake.
7. **Show uncertainty.** Give an onset *range*, plus sensor health, placement, clock accuracy and missing periods.
8. **Charge a flat fee, never one tied to the outcome**, and avoid depending on one insurer.
9. **Add certification, an expert witness option and insurer audit rights** from the start.
10. **Price in two tiers (hypothesis):** a low-cost automated record inside a programme fee, and an expert-signed report from about US$300–500 up. The comparators do not support a high price for an automated record alone.
11. **Start with common-area and builders'-risk sensors**, not sensors inside tenants' homes.

## 7. What would change these verdicts

- **Risk 1b falls** if two or more claims managers or subrogation lawyers agree a price per file, or show what they now pay to date a leak.
- **Risk 1b becomes fatal** if they say utility records and their current engineer are enough.
- **Risk 2 falls** if a broker or MGA will add a data clause in exchange for a credit.
- **Risk 2 becomes fatal** if brokers advise owners to refuse such a clause.

**Questions for the planned calls**
- In your last ten disputed water files, how many turned on the start date?
- Did you ask for sensor or meter data? Was it still there?
- Would you accept a record that the insured receives at the same moment?

## 8. Not found or not checked

- A reported ruling on leak-sensor or smart-water-meter data in a property claim. Westlaw and Lexis were not available, so one may exist.
- The result of the 2026-10-15 rules meeting, and of the UK consultation.
- Current prices for STRIKEnet, Cotality, Verisk and HailTrace.
- State privacy or insurance-data laws beyond New York City, and UK GDPR limits on insurer use of sensor data.
- Court decisions on reefer logs under US cargo law. The evidence here is trade guidance only.
- Whether any insurer has promised not to use sensor data against the insured.
- Phyn and Flume data-sharing terms. Moen Flo's were seen only as a snippet.

## Evidence

All checked 2026-12-22.

| ID | Claim | Source and date | Access and limits |
|---|---|---|---|
| A01 | *Croxdale v. Travelers*, No. 4:24-cv-00048: utility records dated the leak; insurer won; bad faith failed; discusses *Wheeler* and *Hicks* | [Opinion PDF](https://www.propertyinsurancecoveragelaw.com/wp-content/uploads/2026/11/Croxdale-v.-Travelers.pdf), 2025-06-23 | Read, most of the text. Any appeal not checked. *Wheeler* and *Hicks* known only through this opinion |
| A02 | *Nargizyan v. State Farm*, B342340: reversal, no start-date estimate, 3,000+ retentions | [Merlin Law blog](https://www.propertyinsurancecoveragelaw.com/blog/state-farm-water-damage-denial-reversed-as-court-limits-genuine-dispute-defense/), 2026-05-23 | Read. Policyholder-side source; opinion not read; later history not checked |
| A03 | *Hernandez v. Citizens*, 2016-015721-CA-01: testimony based on CoreLogic wind report barred | [Order PDF](https://www.propertyinsurancecoveragelaw.com/wp-content/uploads/2023/11/ivette-hernandez-v-citizens.pdf), 2021-03-24 | Read. Trial court, not binding |
| A04 | Automated weather reports often disagree | [Guest blog, Forensic Weather Consultants](https://www.propertyinsurancecoveragelaw.com/?p=37965), 2023-11-18 | Read. Author sells competing manual reports |
| A05 | *PMJ Bleu Terre v. AmTrust*, 5:22-cv-00166: motion to strike denied; expert used Stormersite | [Order PDF](https://cases.justia.com/federal/district-courts/texas/txwdce/5:2022cv00166/1163294/31/0.pdf), 2023-04-05 | Read in part (relevant passages) |
| A06 | Hail Point report US$9.95 | [Hail Point](https://www.hailpoint.com/report.php), undated | Read. Vendor page |
| A07 | HailFACTS US$40; single-day forensic report US$509 | [AnythingWeather](https://store.anythingweather.com/hailfacts), undated | Read. Vendor page |
| A08 | Cotality weather reports connect to claims software, no list price; Verisk reports delivered inside Xactimate | [Cotality](https://www.cotality.com/platforms/weather-verify), undated; [Verisk/Xactware](https://www.xactware.com/products/benchmark.html), undated | Cotality read; Verisk snippet |
| A09 | CrashScan US$150 device, about US$300 per report; conventional access costs thousands (CEO); lawyer's doubts | [Claims Journal](https://www.claimsjournal.com/news/national/2021/09/27/306163.htm), 2021-09-27 | Read. Prices five years old |
| A10 | HailTrax hail verification launched for adjusters | [Insurance Journal](https://insurancejournal.com/news/national/2001/08/28/14240.htm), 2001-08-28 | Read. Based on vendor announcement |
| A11 | STRIKEnet launched 1992; described as the standard for carriers | [Claims Journal](https://amp.claimsjournal.com/news/national/2014/01/15/242973.htm), 2014-01-15 | Read. Promotional tone |
| A12 | Bosch crash-data tool in use since 2000 | [Bosch leaflet](https://www.boschaftermarket.com/xrm/media/images/country_specific/jp/equipment_20/solutions_9/cdr/bosch-crash-data-retrieval-cdr-leaflet-01-01-1.pdf), undated | Snippet. Vendor claim |
| A13 | Driver Privacy Act of 2015: owner or lessee owns the data; exceptions | [National Law Review](https://natlawreview.com/article/driver-privacy-act-2015-addresses-privacy-concerns-data-collected-event-data), 2016-03-02 | Read. Statute text not read |
| A14 | Wandsworth County Court: telematics used to defend a policyholder | [Insurance Journal](https://amp.insurancejournal.com/news/international/2016/07/28/421492.htm), 2016-07-28 | Read. Insurer's own account; "first" claim from [Pinsent Masons](https://www.pinsentmasons.com/out-law/news/telematics-data-used-to-defend-against-claims-of-liability-in-uk-first-says-insurer) headline, snippet |
| A15 | Pontypridd County Court, judgment 2023-03-31: telematics most reliable evidence; dishonesty finding | [DWF](https://dwfgroup.com/en/news-and-insights/insights/2023/4/successful-deployment-of-telematics-evidence-leads-to-fundamental-dishonesty-finding), 2023-04-26 | Read. Written by the winning side's lawyers |
| A16 | Northland: up to US$300 per vehicle a year or 10% off | [Transport Topics](https://ttnews.com/articles/samsara-northland-telematics), 2024-11-25 | Read. Current terms not checked |
| A17 | RLI: free cameras, up to 5% off, data used in claims decisions | [Samsara](https://www.samsara.com/blog/rli-partners-with-samsara), 2020-02-10 | Read. Vendor page; may be out of date |
| A18 | ATRI survey: footage cleared drivers in over half of claims, almost half of litigation | [Trucking Dive](https://www.truckingdive.com/news/driver-facing-cameras-survey-ATRI/647463/), 2023-04-12 | Read. Expert survey, not claim data |
| A19 | About 30% of fleets resisted dashcams | [FreightWaves](https://www.freightwaves.com/?p=234003), 2019-10-24 | Read. Old survey |
| A20 | Reefer downloads: useful, but do not override portable recorders | [Blue Book Services](https://www.bluebookservices.com/the-problem-with-reefer-downloads/), 2021-02-22 | Read. Trade guidance on produce |
| A21 | Ting programme sold on fewer fire claims | [Business Wire](https://www.businesswire.com/news/home/20250724056532/en/Triple-IWhisker-Labs-Study-Shows-Ting-IoT-Fire-Safety-Solution-Reduces-Annual-Fire-Damage-Claims-by-81-Per-Home), 2025-07-24 | Snippet. Vendor co-authored |
| A22 | FloodFlash: insurer owns sensor, US$200 a year rental, tamper rules | [PropertyCasualty360](https://www.propertycasualty360.com/fcs/2023/03/20/floodflash-parametric-insurance-policy-analysis-insuring-agreement-sensor-premium-1-4/), 2023-03-20 | Read. Current trading status not confirmed |
| A23 | FloodFlash payout in just over 10 hours after Storm Bert | [Artemis](https://www.artemis.bm/news/floodflash-pays-parametric-uk-storm-bert-flood-claim-in-just-over-10-hours/), 2024-12 | Snippet. Company claim |
| A24 | Sandy: court criticised altered engineering report; drafts ordered disclosed | [CBS/AP](https://www.cbsnews.com/philadelphia/news/insurers-dogged-by-claims-of-slanted-sandy-reports), 2014-12-27 | Read. The firm defended its changes |
| A25 | FEMA negotiating over 2,000 Sandy claims | [CBS 60 Minutes](https://www.cbsnews.com/news/hurricane-sandy-60-minutes-fraud-investigation-2/), 2015-03-01 | Read |
| A26 | Progressive ended new Motive enrolments | [FreightWaves](https://www.freightwaves.com/?p=575239), 2026-07-09 | Read. Official reason not given |
| A27 | HSB had not seen its devices in claims litigation; sensors could be used to refute claims | [Insurance Journal](https://www.insurancejournal.com/news/national/2022/01/31/651005.htm), 2022-01-31 | Read. The second point is the journalist's, not Chubb's |
| A28 | Rules 902(13) and 902(14), and 2017 note | [Cornell LII](https://www.law.cornell.edu/rules/fre/rule_902), current | Read |
| A29 | Rule 803(6) notes; *Palmer v. Hoffman* | [Cornell LII](https://www.law.cornell.edu/rules/fre/rule_803), current | Read in part |
| A30 | Rule 707: history, working draft and note | [Evidence Rules agenda book](https://www.uscourts.gov/sites/default/files/document/2026-10_evidence_rules_agenda_book_9-23_final.pdf), 2026-09-23, for the 2026-10-15 meeting, pp. 25 and 173–175; [CDT](https://cdt.org/?p=114951), 2026-08-06 | Read in part; CDT read. Later action not found |
| A31 | Civil Evidence Act 1995 s.9 | [legislation.gov.uk](https://www.legislation.gov.uk/ukpga/1995/38/section/9), current | Read. England and Wales |
| A32 | Civil Evidence Act 1995 s.4 | [legislation.gov.uk](https://www.legislation.gov.uk/ukpga/1995/38/section/4), current | Read |
| A33 | UK review of computer evidence in criminal cases | [GOV.UK](https://www.gov.uk/government/calls-for-evidence/use-of-evidence-generated-by-software-in-criminal-proceedings), 2025-01 to 2025-04 | Snippet. The civil-court point comes from an unidentified commentary in the same results; low confidence |
| A34 | Gradual damage: insurer must prove; customer awareness matters | [Financial Ombudsman Service](https://www.financial-ombudsman.org.uk/gradual-damage), undated | Read |
| A35 | Limits of the duty to cooperate | [ABA, The Brief](https://www.americanbar.org/groups/tort_trial_insurance_practice/publications/the_brief/2019-20/spring/dealing-demands-phone-inspections-and-social-media-account-data-during-claim-investigations/), Spring 2020; [Merlin Law blog](https://www.propertyinsurancecoveragelaw.com/2021/12/articles/insurance/california-policyholders-need-to-cooperate-with-their-insurers-following-a-property-loss-what-does-that-mean/), 2021-12 | Snippets. ABA page blocked |
| A36 | Unreviewed footage is discoverable; unflagged video kept 30 days at most | [FreightWaves](https://www.freightwaves.com/?p=585833), 2026-11-13 | Read. Views of one lawyer and one vendor |
| A37 | Nest deletion after ten days; manufacturer may hold data; subpoena may be needed | [USLAW Magazine (S-E-A)](https://uslaw.org/pdf-resources/hey-google-where-did-the-fire-start), Winter 2021/22 | Read. Retention may have changed |
| A38 | Federal Rule 37(e) | [Cornell LII](https://www.law.cornell.edu/rules/frcp/rule_37), current | Read |
| A39 | LeakBot shares leak and repair details with the introducing insurer | [LeakBot privacy policy](https://leakbot.io/privacy-policy), v7.0, 2026-11 | Read. Policy does not mention claims |
| A40 | NYC Tenant Data Privacy Law: disclosure limits | [NYC HPD](https://www.nyc.gov/site/hpd/services-and-information/tenant-data-privacy-law.page), undated | Read. Applies to smart-access buildings |
| A41 | Utility data limited to monthly totals | [Orrick](https://www.orrick.com/en/Insights/2021/05/Home-Alone-New-York-City-Enacts-Tenant-Data-Privacy-Act), 2021-05 | Snippet. Whether water is covered needs a lawyer |
| A42 | *Naperville Smart Meter Awareness v. City of Naperville* | [Justia](https://law.justia.com/cases/federal/appellate-courts/ca7/16-3766/16-3766-2018-08-16.html), 2018-08-16 | Snippet |
| A43 | NAIC AI bulletin: claims, vendor diligence, audit rights | [NAIC bulletin](https://content.naic.org/sites/default/files/inline-files/2023-12-4%20Model%20Bulletin_Adopted_0.pdf), 2023-12-04 | Read in part. Guidance; states may vary it |
| A44 | Adoption list | [NAIC map](https://content.naic.org/sites/default/files/legal-adoption-map-ai-model-bulletin.pdf), 2026-12-03 | Read. Total is our count of the list |
| A45 | Florida HB 527 passed House, died in Senate | [Florida Senate](https://www.flsenate.gov/Session/Bill/2026/527), 2026-03-13 | Read for status; content from a snippet of the staff analysis |
| A46 | Most car telematics terms allow claims use | [Consumer Federation / Consumer Reports](https://consumerfed.org/press_release/consumer-reports-investigates-auto-insurance-telematics-programs-highlighting-whats-known-and-unknown-about-consumer-data-collected-and-used-by-insurers/), 2021-10-07 | Snippet |
| A47 | Leak devices as a possible Trojan horse | [Insurance Thought Leadership (Minty)](https://www.insurancethoughtleadership.com/iot/loss-prevention-or-trojan-horse), 2020-06-16 | Read. Opinion piece |
| A48 | Protective-device conditions and the need to show harm | [Anderson Kill](https://andersonkill.com/?p=835), 2021 | Snippet. Policyholder-side firm |

Insight Risk's credit is carried from the [2026-12-20 water report](../../reports/2026-12-20-water-loss-expansion.md), row L25, and was not re-checked.
