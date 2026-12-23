# Job record app: real problem, but Handoff already sells it and buyers do few jobs a year

- **Date:** 2026-12-22
- **Type:** demand and buyer notes for an idea evaluation
- **Status:** draft

**Desk research only: 25 searches, no buyer calls, no prototype. Estimates and opinions are labelled. Codes such as [J01] point to the Evidence table. "Snippet" means I saw only a search summary, not the page.**

## Summary

- **Verdict (opinion): not worth building as described.** About 75% confidence. A cheap paid test of a narrower version is reasonable.
- **The problem is real.** Trade press and forums over 25 years describe unpaid verbal extras. No independent figure for how much US remodelers lose was found.
- **The product already exists.** Handoff announced in May 2026 that contractors can tap record and get a scope, estimate draft, change order notes, summary and transcript [J01]. The feature needs its Pro plan, US$239 a month billed annually [J01, J02].
- **Usage may be too rare to form a habit.** Remodeling-first members of the home builders' association did a median of 12 jobs of US$10,000 or more in 2025 [J03].
- **Listening may solve the wrong step.** In one forum thread, more contractors described giving extras away or struggling to ask for money than forgetting to bill [J04].
- **Best first segment:** remodelers with 5–19 employees, where the owner pays and someone else runs the site.
- **Best first job:** turn an on-site "could you also…" into a priced change the client approves by text before work starts.

## What this repo already ruled out

| Earlier idea | Outcome | What it means here |
|---|---|---|
| Field-service voice and camera assistant | Recommended, then archived under D-002, a focus call and not an evidence verdict | **Closest match.** Its stated risk was field software vendors bundling it. That is now visible [J01, J05, J06] |
| Enterprise audio retrieval, including ambient capture | Ranked, not pursued | Long-form transcription was judged a commodity |
| Ambient, proactive AI | Ranked, not pursued | Expected platforms to take over general features |
| Physician ambient documentation | Downgraded | Large record vendors bundled it, a warning for this idea |
| Pendants (Friend, Limitless) | Not pursued | Poor pickup, surveillance backlash, absorbed by platforms |
| Trade-task video for robot labs | Ranked #7 of 14, not chosen | Consent and labour relations judged hard |

Source: `DISCARDED-IDEAS.md`. This idea also sits outside both active spaces. D-002 says to revisit only if both active spaces are parked or rejected, or the owners decide to widen the search.

## 1. What does lost agreement cost?

**The evidence shows pain, not a reliable amount.**

| Evidence | Figure | How far to trust it |
|---|---|---|
| US subcontractors, 2026 | 66% wrote off change order revenue in the last 12 months; 92% are not always paid in full [J07] | **Vendor survey.** Commercial subcontractors billing general contractors. Sample size not found |
| US subcontractors, 2025 | 60% write off at least occasionally; 6–10 hours a week preparing change orders [J08] | **Vendor survey**, "more than 100" firms. Not homeowners |
| "32% of project revenue lost" | Repeated by Procore [J09] | **Do not use.** Snippet only; the page I opened did not contain it |
| Remodelers, 2002 | Three remodelers each lost US$40,000 over a few years when clients refused to pay for requested changes [J10] | Anecdote in trade press, old |
| One Massachusetts contractor, 2009 | About US$14,000 at stake after handshake extras [J11] | One forum post |
| UK tradespeople, June 2026 | 5 h 20 min a week on admin; £5,901 owed on average; 67% had a customer deliberately delay or dispute payment [J12] | **Vendor-commissioned**, 140 people, outside fieldwork firm |
| UK small businesses, March 2026 | 8 hours a week on admin; 77% of trades respondents do it in the evening [J13] | **Vendor survey**, 167 people, only 13% in trades |

**How big are changes on a home project?**

- A 2002 trade article used 10% of the project budget as a benchmark [J14]. A 2015 one said 10% or more is common [J15].
- One vendor's data covers nearly 30,000 US residential projects. Changes on projects under US$250,000 averaged US$16,793 per project in 2020 [J16].
- Those small projects had a 22.8% margin with change orders and 25.8% without [J16]. This does not show that change orders cause the loss.
- Homeowner side: 37% of 2025 renovations went over budget. Among people who set a budget and missed it, 31% had changed the scope mid-project [J17].

**What a firm might recover (estimate).** A remodeler with 5–9 employees averages about US$1.84 million in receipts [J18]. At the 10% benchmark, that is about US$184,000 a year in changes.

- At US$99 a month, the app must recover about 0.65% of those changes in extra revenue to cover its price.
- If 5% of changes went unbilled, the firm would lose about US$9,200 a year. **The 5% is my assumption; no source supports it.**

So the price is easy to justify if leakage exists. Whether it does, and whether listening fixes it, is unproven.

**Law adds some pressure.** Connecticut requires a written contract and written changes for home improvement work [J19]. An app's summary without a client signature would probably not be enough (opinion). Some courts still allow payment without a written change order [J20].

## 2. Which segment?

Firms and workers are 2022 Census counts of **employers only** [J18]. Job counts are 2025 federal estimates [J21]. Solo operators are missing: construction had about 2.88 million businesses without employees in 2022 [J22]. No split by trade was found.

| Segment | US employer firms / workers | Verbal scope or price talk (opinion) | Who pays | Current habit and software |
|---|---|---|---|---|
| **Remodelers** | 132,711 / 462,690 | **High per job**, few jobs | Owner | Paper, texts, memory; Handoff US$119–719 a month [J02]; CompanyCam US$63–199 [J05] |
| **General contractors, new homes** | 59,293 / 238,333 | High, more formal paperwork | Owner or project manager | Written change orders; construction software |
| **Plumbers** | 107,004 / 1,176,759 **with HVAC**; 510,600 jobs | Medium: short visits | Owner | Jobber US$29–149, or from US$399 with field-worker voice [J06] |
| **HVAC** | Counted with plumbers; 440,900 jobs | Medium; replacement sales are high value | Owner or sales manager | ServiceTitan and Rilla already record visits [J23, J24] |
| **Electricians** | 79,611 / 951,773; 821,000 jobs | Medium to high on renovations | Owner or general contractor | Similar to plumbers |
| **Roofers** | 24,044 / 204,998; 166,900 jobs | Medium: one sale, then supplements | Owner or sales manager | Photo apps, sales recorders |
| **Landscapers** | 114,842 / 774,028 | High on design and build, low on mowing | Owner | Texts, Jobber |
| **Handymen** | Not counted separately | **High and frequent**, small sums | The same person | Texts; low budget (opinion) |
| **Home inspectors** | 7,623 / 27,326, all building inspection | Low: scope is fixed | Owner | Spectora about US$99–109 a month; dictation tools exist [J25] |
| **Estimators** | 226,400 jobs, 48% in construction | High at the walkthrough | Employer | Handoff and Feldy target this step [J01, J26] |
| **Property managers** | 40,091 residential firms / 507,375; 460,400 jobs | Medium: vendor instructions | Company | Property software, email |
| **Insurance adjusters** | 3,882 firms / 39,562; 389,700 jobs | Low on price: carrier rules decide | Carrier or adjusting firm | Carrier systems; slow approval (opinion) |

**No data was found on how often verbal scope or price talk happens in any segment.**

**iPhone share: no current figure found.** A 2015 survey put superintendents at 76% iPhone. A 2018 survey put iOS use at 72%, with multiple answers allowed [J27]. Both are old snippets, and neither covers small remodelers. An iPhone-only app would also miss mixed crews.

### Why frequency matters

- Association members whose main work is remodeling did a **median of 12 jobs** of US$10,000 or more in 2025, and an average of 31 [J03].
- Projects of US$250,000–500,000 averaged 6.3 change orders, more than double smaller projects [J16]. So smaller projects averaged roughly three or fewer.
- **Estimate:** 12 jobs with up to three recorded changes is 36 a year, **less than one a week** for the median firm. Unrecorded changes would add to that.
- Members are probably larger than typical firms. Smaller jobs and sales visits also add use.

## 3. What tradespeople say

The forum evidence is thin and old. Reddit and ContractorTalk threads did not surface, and Jobber's community page and Handoff's Capterra reviews blocked reading.

| What they said, paraphrased | Source |
|---|---|
| Written policy exists, but most small changes get written up afterwards. Changes approved verbally in August were disputed at final payment | Fine Homebuilding, date shown 1999 [J28] |
| Forgot to bill a helper's drywall time and some trim: a couple of hundred dollars on one job | Fine Homebuilding, undated in my reading [J04] |
| Often leaves materials off invoices; his wife now helps track stock | Same thread [J04] |
| Small "could you" favours add up over a year | Same thread [J04] |
| Fixed the problem with a payment schedule and a change-order fee, **not better notes** | Same thread [J04] |
| Extras outside a verbal scope were disputed as already included | Electrical contractor forum, 2011 [J29] |
| Verbal and phone information is hard to file; written changes are hard to track | Fine Homebuilding, 2003 [J30] |

**What the weakness thread suggests (my count of 12 posters):**

- About five give work away, or struggle to say no or collect money.
- About four simply dislike paperwork, and some hand it to a bookkeeper or spouse.
- About three forget or lose track of items.

This is a tiny, self-selected sample. Still, a transcript helps the last two groups far more than the first.

**Workarounds that already work:** a text to the client, a signed form, a change fee, a bookkeeper, or a voice memo in the truck. Recording clients is not new either: a Florida builder was doing it with a pocket recorder in 2005 [J31].

**Why they reject note or voice apps:** little direct evidence was found. In the UK survey, 25% said AI saved time on the wrong tasks and 16% found the output too generic [J13]. One Handoff reviewer said pricing was not accurate enough [J32].

## 4. Would they keep it running?

**No independent retention data was found.** What exists points both ways.

| Question | For | Against |
|---|---|---|
| **Habit** | Rilla's estimated revenue reached about US$70M by April 2026, so firms do pay for recorded visits [J24] | Rilla sells coaching to managers of sales teams. That is not a solo owner remembering to press start |
| **Noise** | A vendor claims recording works in basements and crawlspaces [J33] | The same vendor says running equipment reduces quality [J33]. Another claims jobsite error rates above 50% [J34] |
| **Gloves** | One tap at the start of a job is simple | Nothing found. Forgetting to start is the bigger risk (opinion) |
| **Clients** | Rilla claims over 99% of homeowners react well [J35] | Vendor claim. A trade editor warns trust breaks if clients find out later [J23]. Clients who know "say less" [J31] |
| **Staff** | ServiceTitan says recording protects technicians in disputes [J23] | Rilla itself says top performers resist at first [J23] |
| **Consent** | Asking once at booking is workable | Lists differ, but 9–11 states need everyone's consent, including California and Florida [J23, J36] |

**Deleting the audio does not clearly remove the legal problem.** The article I read does not address it, and advises getting everyone's agreement [J36]. Get a lawyer's view before any test.

**Deleting the audio also weakens the product in a dispute (opinion).** The user keeps an AI summary with nothing to check it against. A client's text reply saying "yes, US$450" is stronger evidence.

## 5. Price and arithmetic

| Product | Price | Overlap |
|---|---|---|
| Handoff | US$119, US$239 or US$719 a month, billed annually [J02] | **Nearly complete.** Site walkthrough is on Pro and up |
| CompanyCam | US$63, US$129 or US$199 a month, billed annually [J05] | Photos, AI walkthrough, proposals from voice notes |
| Jobber | US$29–149 after year one; from US$399 for field-worker voice [J06] | Voice notes and job updates |
| Kvota | US$29.99 a month [J37] | Voice quotes and change orders; six ratings |
| Voice2Paid | US$29 a month [J38] | Voice change orders; listed December 2026, no likes |
| FieldScribe | US$12.99 a month [J39] | Field voice summaries; too few ratings to show |
| Workvoice | Free [J40] | Continuous walkthrough recording with photos; one rating |

**The low end is crowded with apps that show little traction.** Handoff has about 2,000 US App Store ratings averaging 4.8 [J41].

**Price anchor (opinion): US$99 a month per firm.** Above the US$13–30 voice apps, below Handoff Pro.

| Price a month | Firms for US$1M a year | Firms for US$10M a year |
|---|---:|---:|
| US$29 | 2,874 | 28,736 |
| US$49 | 1,701 | 17,007 |
| **US$99** | **842** | **8,418** |
| US$239 | 349 | 3,487 |

These are estimates before app store fees, refunds and lost customers.

- There are **21,447** remodelers with 5–19 employees [J18]. US$1M needs about 4% of them. US$10M needs about **39%**, which is not realistic from this segment alone.
- If 4% of customers left each month (assumption), holding 842 firms means replacing about 34 a month.

## 6. First segment, first job, and test

- **Segment:** residential remodelers with 5–19 employees, working in occupied homes, with a lead carpenter or project manager on site.
- **Why:** changes are large, the owner feels the loss, and the owner is not always present. One firm that limits who can write change orders sends managers to site every other day to keep up [J15].
- **Job:** catch one verbal change, price it, and get the client's text approval **before** the work is done.
- **Leave out:** all-day listening, full job records, invoicing and scheduling.

### Four-week paid test

Run it by hand, with no app. Get legal advice on consent first, and get everyone's agreement in every state.

| Week | What to do |
|---|---|
| **1** | Interview 15 owners about past jobs. Ask each to open their last five finished jobs and mark extras that were never billed |
| **2** | Offer 40 qualified owners a four-week service for **US$99 paid up front** |
| **2–4** | Half use a recording of the client talk. Half send a 30-second voice note afterwards. Return a priced change for client approval within an hour |
| **End** | Ask for a second US$99 payment, without a discount |

| Measure | Pass | Stop |
|---|---|---|
| Paid up front, of 40 offers | 8 or more | 3 or fewer |
| Owners in week 1 who can show an unbilled extra over US$250 in their last five jobs | 8 of 15 | 4 or fewer of 15 |
| Still using it on most client visits in the final week | 6 of 8 | Fewer than half |
| Clients who agree to recording | 80% or more | Under 60% |
| Pay for a second month | 5 of 8 | 2 or fewer |
| Recording compared with voice note | Clearly finds more billable changes | No clear difference: **drop the listening idea** |

Anything between pass and stop means inconclusive, not a pass. These thresholds are my judgement. The groups are too small for statistical proof.

### Interview guide (20 minutes)

Do not mention the idea until question 9.

1. Tell me about the last job you finished. What changed after the price was agreed?
2. Who heard the client ask for it? What happened in the next hour?
3. How did it get written down, and when?
4. Was it billed? Could you show me the invoice or the text?
5. When did you last do extra work and not charge? Did you forget, or decide not to?
6. When did a client last dispute something you believed was agreed? What did it cost you?
7. What did you do about paperwork last night, or on the last evening you did any?
8. What have you tried to fix this? What did you pay, and why did you stop?
9. *Now describe the service.* What would stop you using it on your next site visit?
10. It costs US$99 for four weeks, paid today. Do you want to start with your next job?

Question 5 matters most. "I decided not to" means software that listens will not help.

## Ranking (opinion)

| Rank | Segment | Reason |
|---:|---|---|
| **1** | Remodelers, 5–19 employees | Largest verbal changes and a clear payer; Handoff is already there |
| 2 | Landscapers, design and build only | Similar changes; less evidence found |
| 3 | Electricians on renovation work | Frequent extras, often paid through a general contractor |
| 4 | General contractors, new homes | Large sums, more formal process |
| 5 | Handymen | Frequent verbal deals, little money per job |
| 6 | Plumbers and HVAC | Many visits, but strong field software and recorders |
| 7 | Estimators | Real need, already targeted by Handoff and Feldy |
| 8 | Roofers | Sales recording and photo tools already fit |
| 9 | Property managers | Different job: vendor instructions, not client price talk |
| 10 | Home inspectors | Small market, existing dictation tools |
| 11 | Insurance adjusters | Company buyer, carrier rules |

## Verdict

**Do not build the background-listening job record app.** About 75% confidence (opinion). A funded rival sells nearly the same thing, larger tools have parts of it, and nothing found shows that private on-device processing makes contractors pay.

**The narrower change-approval test is optional.** I put the chance of passing at about 25%. If it passes, the product may be a fast approval tool that needs no listening.

**What would change my mind:** most owners can show forgotten, not forgiven, extras over US$250, and recording clearly beats a 30-second voice note.

## Not found

- An independent US estimate of unbilled work or verbal-agreement losses for remodelers.
- How often verbal scope or price talk happens, by trade.
- Current iPhone share among tradespeople.
- Firsthand technician or homeowner views on in-home recording.
- Retention for Handoff's recording feature or any similar app.
- Evidence that contractors care whether audio is processed on the phone.
- Whether Handoff keeps audio, works in the background, or handles consent. Its pages do not say.

## Evidence

All pages checked 2026-12-22. Page text was read through an automated extraction tool, so check wording before quoting.

| Code | Claim | Source and date | Read? / limits |
|---|---|---|---|
| J01 | Handoff records conversations and drafts scope, estimate, change notes, summary, transcript; needs Pro | [Handoff blog](https://handoff.ai/blog/record-every-conversation-and-leave-with-your-documentation-done), 2026-05-18 | Page read; vendor |
| J02 | Handoff prices; site walkthroughs on Pro and Scale | [Handoff pricing](https://handoff.ai/pricing), undated | Page read. Lists AI Meeting Recording without clearly naming the plan |
| J03 | Median 12 and average 31 jobs of US$10,000+; all-member median revenue US$2.1M, five employees | [NAHB](https://eyeonhousing.org/2026/09/nahb-remodelers-what-the-data-says/), 2026-09-28 | Page read; association members only |
| J04 | Contractors' admitted weaknesses | [Fine Homebuilding forum](https://www.finehomebuilding.com/forum/whats-your-weakness), date not captured | Page read; small, self-selected; grouping is mine |
| J05 | CompanyCam prices and AI features | [CompanyCam pricing](https://companycam.com/pricing), undated | Page read; AI limits by plan are inconsistent on the page |
| J06 | Jobber prices; field-worker voice on Plus | [Jobber pricing](https://www.getjobber.com/pricing/), undated | Page read. A third-party snippet said Grow instead |
| J07 | 66% wrote off revenue; 92% not always paid in full | [Clearstory with Dodge](https://www.clearstory.build/sc-industry-report), 2026 | Page read; vendor survey; sample size not found |
| J08 | 60% write off at least occasionally; 6–10 hours a week | [Clearstory](https://www.clearstory.build/construction-blog/2025-specialty-contractor-change-order-report), 2025-10-27 | Page read; vendor survey |
| J09 | 32% of project revenue lost | [Procore](https://www.procore.com/jobsite/unbilled-and-unpaid-change-orders-are-hurting-your-revenue), undated | Snippet; opened page did not contain it |
| J10 | Three remodelers lost US$40,000 each | [JLC](https://www.jlconline.com/remodeling/be-ready-for-change-orders/), 2002-01-20 | Page read; anecdote |
| J11 | About US$14,000 dispute over handshake extras | [Fine Homebuilding forum](https://finehomebuilding.com/forum/customer-not-paying-on-oral-contract), 2009-11-18 | Page read; one side's account |
| J12 | UK admin time, money owed, disputed payments | [Electrical Times](https://www.electricaltimes.co.uk/?p=36067), 2026-07-22 | Page read; commissioned by Powered Now and Installer |
| J13 | UK admin time, evening work, AI complaints | [Electrical Times](https://www.electricaltimes.co.uk/uk-tradespeople-losing-ten-working-weeks-a-year-to-admin-they-could-automate-survey-finds/), 2026-03-23 | Page read; survey by HeyBRB, an automation consultancy |
| J14 | 10% benchmark for changes | [JLC](https://www.jlconline.com/remodeling/handling-change-orders/), 2002-06-27 | Page read; rule of thumb |
| J15 | Changes often add 10% or more; who writes them | [Pro Remodeler](https://proremodeler.com/10-rules-change-orders), 2015-09-09 | Page read; interviews |
| J16 | Change order counts, amounts and margins | [CoConstruct](https://www.coconstruct.com/blog/volume-of-change-orders-in-construction-declined-in-2020), 2021-09-24 | Page read; vendor's own customers, 2019–2021 |
| J17 | 37% over budget; 31% of a subset changed scope | [Stacker on the Houzz study](https://stacker.com/stories/home-garden/new-data-shows-early-planning-reshaping-home-remodeling-outcomes), 2026-07-20 | Page read; secondary; sample size not given |
| J18 | Firms, workers and receipts by trade and size | [Census SUSB 2022](https://www2.census.gov/programs-surveys/susb/tables/2022/us_state_naics_detailedsizes_2022.txt), 2022 data | US rows read directly. Codes 236118, 236115, 238220, 238210, 238160, 561730, 541350, 531311, 524291. Averages are my division |
| J19 | Connecticut requires written contracts and changes | [CT Consumer Protection](https://portal.ct.gov/dcp/news-releases-from-the-department-of-consumer-protection/2025-news-releases/home-improvement-projects-require-a-contract-registered-contractor), 2025-05-07 | Page read; one state |
| J20 | Courts sometimes allow undocumented changes | [JLC](https://www.jlconline.com/business/no-written-change-order_o/), 2014-09-10 | Page read; general legal commentary |
| J21 | 2025 job counts | BLS: [plumbers](https://www.bls.gov/ooh/construction-and-extraction/plumbers-pipefitters-and-steamfitters.htm), [HVAC](https://www.bls.gov/ooh/installation-maintenance-and-repair/heating-air-conditioning-and-refrigeration-mechanics-and-installers.htm), [electricians](https://www.bls.gov/ooh/construction-and-extraction/electricians.htm), [roofers](https://www.bls.gov/ooh/construction-and-extraction/roofers.htm), [estimators](https://www.bls.gov/ooh/business-and-financial/cost-estimators.htm), [property managers](https://www.bls.gov/ooh/management/property-real-estate-and-community-association-managers.htm), [adjusters](https://www.bls.gov/ooh/business-and-financial/claims-adjusters-appraisers-examiners-and-investigators.htm) | Pages read; occupations, not firms |
| J22 | 2,875,590 construction businesses without employees | [Census](https://www.census.gov/library/stories/2025/05/smallest-businesses.html), 2025-05; 2022 data | Snippet; exact page among several Census results not confirmed |
| J23 | 11 consent states; staff reactions; ServiceTitan records visits | [ACHR News](https://achrnews.com/blogs/17-opinions/post/163621-a-way-to-listen-to-every-interaction-your-tech-has-with-a-customer), 2024-10-30 | Page read; opinion piece quoting vendors |
| J24 | Rilla about US$70M estimated revenue; larger operators | [Sacra](https://sacra.com/chat/h/7ac922eb-dbb7-428b-860b-27da47d2802c/), as of 2026-04-30 | Page read; third-party estimate |
| J25 | Spectora price; dictation tools for inspectors | [Capterra](https://www.capterra.com/p/157144/Spectora/pricing/), 2026 | Snippet; page blocked; sources differ |
| J26 | Feldy captures sites for estimates; over 200 paying customers | [Y Combinator](https://www.ycombinator.com/companies/feldy), undated | Page read; company claim |
| J27 | iPhone and iOS share | [FieldLens](https://prnewswire.com/news-releases/fieldlens-survey-finds-superintendents-have-the-hardest-job-in-construction-300042161.html), 2015; [JBKnowledge](https://equipmentworld.com/technology/article/14970692/jb-knowledge-releases-2018-construction-technology-report), 2018 | Snippets; old |
| J28 | Changes written up afterwards, then disputed | [Fine Homebuilding forum](https://finehomebuilding.com/forum/change-orders), shown as 1999-02-17 | Page read; date may be a display error |
| J29 | Disputed extras after a verbal scope | [Electrical-contractor.net](https://www.electrical-contractor.net/forums/ubbthreads.php/topics/202610/jay8.html), 2011-08-13 | Page read; Canadian poster |
| J30 | Note-taking methods and complaints | [Fine Homebuilding forum](https://finehomebuilding.com/forum/organization-information-methods), 2003-06-06 | Page read; old |
| J31 | Builder records client meetings; clients "say less" | [JLC](https://www.jlconline.com/products-tools/using-a-digital-recorder/), 2005-02-07 | Page read; one contractor |
| J32 | Handoff pricing accuracy complaint | [Software Advice](https://www.softwareadvice.com/product/525070-Handoff/reviews/), undated | Snippet; page blocked |
| J33 | Noise, basements, consent advice | [Speakwise](https://speakwiseapp.com/blog/best-app-contractors-client-walkthroughs-estimates-2026), 2026-10-29 | Page read; vendor |
| J34 | Jobsite error rates above 50% | One of the vendor pages in a search on contractor note-taking; exact page not identified | **Snippet; weak, do not reuse without tracing** |
| J35 | Over 99% positive homeowner reaction | [Rilla FAQ](https://rilla.com/faq), undated | Snippet; page returned an error; vendor claim |
| J36 | Nine all-party consent states; get everyone's agreement | [Bloomberg Law](https://news.bloomberglaw.com/litigation/ai-notetaking-poses-wiretapping-discovery-and-ethical-pitfalls), 2026-01-28 | Page read; does not cover deleted audio |
| J37 | Kvota price and features | [App Store](https://apps.apple.com/app/id6760705693), version dated April 10 | Page read |
| J38 | Voice2Paid price | [AlternativeTo](https://alternativeto.net/software/voice2paid/about/), 2026-12-15 | Page read; change order feature from snippet |
| J39 | FieldScribe price | [App Store](https://apps.apple.com/ca/app/fieldscribe/id6757596209), version dated April 4 | Page read; Canadian listing, currency not stated |
| J40 | Workvoice features | [App Store](https://apps.apple.com/pl/app/workvoice/id6760565702), version dated October 20 | Page read; Polish listing |
| J41 | Handoff about 2,000 ratings, 4.8 average | [App Store](https://apps.apple.com/us/app/handoff-construction-estimator/id6470666320), undated | Page read |
