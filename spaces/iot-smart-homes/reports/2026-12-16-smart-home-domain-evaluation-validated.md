# Smart homes and physical AI: validated domain evaluation

- **Space:** physical-ai-iot
- **Date:** 2026-12-16
- **Type:** domain evaluation
- **Status:** draft
- **Supersedes:** [Smart Homes After LLMs: Why There Was No Comeback, and Where a Startup Can Still Win](2026-12-14-why-no-smart-home-comeback.md)

## Summary

- **The original's main finding holds.** Smart homes stalled mainly because of weak economics and unreliable plumbing, not because the assistant was poor. But "no comeback" was too strong. In 2026 there are early signs of a hardware rebound that lines up with LLM assistants. US smart-speaker ownership rose 4 points to 39%. Omdia counted global shipments up 13.4% in the first half of 2026. Apple's $299 HomeView hub, delayed about 18 months for its new Siri, was backordered into February within weeks of launch. Other analysts (TechInsights, IDC) still forecast a decline in 2026, so the rebound is real but contested.
- **The rebound goes to incumbents, not startups.** Amazon, Google and Apple pay for the AI through Prime, Google Home Premium ($10–$20 a month) and Apple's own hardware. Apple is now also shipping its own cameras, thermostats and lock. This strengthens the original advice: don't build a consumer assistant or hub.
- **Validation:** of 47 claims checked, 23 were verified, 11 corrected, 12 unverifiable and 1 contradicted. The main corrections:
  - Sensi.AI's $45M Series C was in October 2025, not December 2026.
  - The average homeowners water claim is now $17,240 (2020–2024 data), up from the $13,954 the original cited.
  - LLM use among Home Assistant installs is higher than "single digits": the Google Gemini integration alone is in 6.7% of installs.
  - SmartRent returned to growth in 2026.
- **Assessment:**
  - *Potential:* medium overall, low confidence. It is low for consumer assistants and medium–high for B2B "loss-avoidance" buyers (insurers, rental operators, utilities, home-care agencies).
  - *Entry difficulty:* high, medium confidence.
  - *Founder fit:* unknown.
- **Next step (recommendation, not a decision):** start customer discovery with mid-size rental operators and their insurance brokers on water-loss prevention. Before that, spend one day of desk research on whether commercial multifamily insurers give credits for leak devices.

## What changed from the original

- **Format.** The market scan is now a domain evaluation with Assessment ratings, a validation log and a dated Evidence table. The original had no ratings, so every rating here is new.
- **Verdict on the market.** It changes from "no comeback" to "an early, contested hardware rebound captured by incumbents." New evidence: Edison 2026 (39%, confirmed by the publisher), Omdia shipment growth in 2H25 and 1H26, Apple HomeView demand, and Amazon's October 2026 Echo launch.
- **Verdict on the user's hypothesis.** It stays "partly rejected," but gives AI quality more weight. Apple held back hardware until Siri was ready, and demand followed launch. That is the clearest evidence so far that assistant quality limited demand.
- **Apple.** The original listed the hub as "reported, not verified." It is now confirmed: HomeView was announced October 13, 2026 and went on sale November 13. Apple also announced its own cameras, thermostats and a lock with LG and Schneider Electric. This raises the bar for any "local-first consumer controller" idea.
- **Corrected figures:**
  - Sensi.AI round date (October 2025).
  - Water-claim frequency and severity (2020–2024 data).
  - Home Assistant installs (2.28M+, up from "2M+").
  - Home Assistant LLM and Matter shares.
  - Wemo shutdown scope: devices set up in HomeKit keep working locally.
  - Matter 1.5 contents: the alliance's release does not name doorbells or intercoms.
  - Pew survey dates.
  - Genworth/CareScout costs: the 2025 survey replaces the 2024 one.
- **Multifamily looks healthier than stated.** SmartRent's Q3 2026 revenue rose 15% and hardware revenue 61%. I found no "challenging market" wording in its release.
- **Dropped or downgraded** where I could not reach a primary source:
  - State Farm's "2 million free sensors"
  - the LexisNexis "96% fewer water claims" study
  - Samsung Ballie being shelved
  - Google Home Speaker price and date
  - Sunday Robotics' round
  - 1X's 10,000 bookings
  - Base Power's "17,000 homes"
  - SmartRent's hardware units shipped
- **Opportunities rewritten** as concrete buyer/problem statements with measurable costs where data exists. The short-term rental idea stays unvalidated.

## Validation log

Checked on 2026-12-16 unless noted. "Secondary only" means I could not open a primary source. Where several articles repeat one announcement, they count as one source.

| Claim (as originally stated) | Result | Primary source (link) | Source date / checked date | Note |
|---|---|---|---|---|
| Edison Infinite Dial 2026: 39% of Americans 12+ own a smart speaker (~112M); "provisional" | Verified | [Edison deck](https://www.edisonresearch.com/wp-content/uploads/2026/03/The-Infinite-Dial-2026-Presentation.pdf); [SSRS summary](https://ssrs.com/insights/the-infinite-dial-2026/) | Mar 12–13, 2026 / 2026-12-16 | Publisher text, seen through the search index, says 39%, up 4 points from 35% in 2025, the biggest gain since 2021. Opening the deck directly was blocked by a bot check, which I did not bypass. No longer provisional. |
| Ownership held at 33–36% from 2021 to 2025 (34% in 2024, 35% in 2025) | Verified | [SSRS summary](https://ssrs.com/insights/the-infinite-dial-2026/); [QuestionPro table](https://www.questionpro.com/blog/smart-speaker-statistics/) | 2026 / 2026-12-16 | The 2025 figure is confirmed by Edison's "up from 35%". Earlier years come from secondary tables only. |
| Pew: 35% of US adults have an AI smart speaker, "June 2026 survey" | Corrected | [Pew chart](https://www.pewresearch.org/chart/roughly-1-in-3-u-s-adults-have-a-smart-speaker-fewer-have-other-smart-home-devices/) | Fielded Feb 17–23, 2026; published Jun 17, 2026 | The figure is right but the survey dates were wrong. The question asks about devices "that use AI". |
| UK ownership 45% (16+) in 2025 | Unverifiable | — | — | Only a secondary compilation; the Edison page was not reachable. |
| Bloomberg 2021: most Alexa queries are music, lights or timers | Verified | [TechCrunch citing Bloomberg](https://techcrunch.com/2024/08/10/as-alexa-turns-10-amazon-looks-to-generative-ai/) | Aug 10, 2024 | Secondary only; the data is from 2021. |
| WSJ: Amazon devices lost >$25B in 2017–2021; "smart timer" quote | Verified | [WSJ (paywalled)](https://www.wsj.com/tech/amazon-alexa-devices-echo-losses-strategy-25f2581a); [TechCrunch](https://techcrunch.com/2024/08/10/as-alexa-turns-10-amazon-looks-to-generative-ai/) | Jul 2024 | One underlying source (WSJ, based on leaked internal documents), repeated by many outlets. Covers all devices (Kindle, Fire TV, doorbells), not just Alexa. |
| Alexa+ is free with Prime, otherwise $19.99/month | Verified | [Amazon](https://www.aboutamazon.com/news/devices/alexa-plus-available-free-prime-members-us) | Feb 4, 2026 | Non-Prime users also get a limited free text chat at Alexa.com. |
| Alexa+ general availability "around February 2026, per secondary reporting" | Verified | [Amazon](https://www.aboutamazon.com/news/devices/alexa-plus-available-free-prime-members-us) | Feb 4, 2026 | US-wide availability on February 4, 2026, now primary-sourced. |
| Google Home Premium $10 (Standard) / $20 (Advanced), replaces Nest Aware, bundled into Google AI Pro/Ultra | Verified | [Google blog](https://blog.google/products-and-platforms/devices/google-nest/googe-home-premium-google-ai-pro-subscription/) | Oct 1, 2025 | Also $100/$200 a year. AI Pro includes Standard only; Ultra includes Advanced. |
| Q1 2026 call: Alexa+ users talk 2x, buy 3x, stream 25% more and use smart home 50% more | Verified | [Q1 transcript](https://www.fool.com/earnings/call-transcripts/2026/04/29/amazon-amzn-q1-2026-earnings-call-transcript/) | Apr 29, 2026 | Amazon's own claim, with no method or baseline given. |
| Q2 2026: Alexa+ triers join Prime at ~25% higher rates; 350M Alexa for Shopping users | Verified | [Q2 transcript](https://www.fool.com/earnings/call-transcripts/2026/08/07/amazon-amzn-q2-2026-earnings-call-transcript/); [Amazon](https://www.aboutamazon.com/news/company-news/amazon-ceo-andy-jassy-stores-growth-ai-shopping-q2-2026-earnings) | Jul 30, 2026 | Company claim. |
| Q3 2026: >400M Alexa for Shopping users, interactions +570%; Rufus rebranded May 2026 | Verified | [Modern Retail on the call](https://www.modernretail.co/operations/amazon-says-more-than-400m-customers-have-used-alexa-for-shopping-in-the-last-12-months/) | Oct 29, 2026 | 400M and the rebrand are confirmed. The 570% figure appears only in secondary coverage of the release. Mostly app and web shopping, not home voice. |
| Reviews: Wired "Why Is Alexa+ So Bad?", Engadget "incompetent enough to be annoying", repetition-loop bug | Unverifiable | — | — | The original relied on a wiki compilation. Not reached in this pass. Engadget (Mar 2025) confirms only that demoed features were missing at the early-access launch. |
| Google Home Speaker $99.99, on sale June 25, 2026 | Unverifiable | — | — | The Google Store page did not render. Dropped from the findings. |
| Apple "HomePad" reported for Oct 13, 2026; "launch not verified" | Corrected | [Apple newsroom](https://www.apple.com/newsroom/2026/10/meet-apple-homeview-a-new-way-to-enjoy-entertainment-and-manage-the-home/) | Oct 13, 2026 | Launched as **HomeView**, $299, on sale Nov 13, 2026, not sold in the EU. Backordered 8–10 weeks by Dec 2 ([MacRumors](https://macrumors.com/2026/12/02/apples-homeview-is-backordered-into-february)). |
| SmartThings API now paid; Home Assistant integration stops after Dec 15, 2026 without a $4.99/month plan | Verified | [SmartThings announcement](https://community.smartthings.com/t/changes-to-the-smartthings-integration-for-home-assistant-what-s-happening-and-what-you-need-to-do/311942); [HA docs](https://www.home-assistant.io/integrations/smartthings) | Nov 4, 2026 | Dates and the paid requirement are confirmed. The $4.99 price appears only in secondary sources. The integration is in 9.8% of HA installs. |
| Samsung shelved Ballie (Bloomberg, Jan 2026) | Unverifiable | — | — | The original cited Baidu Baike and Yahoo; the Yahoo page returned 403. |
| Home Assistant >2M active installs (Apr 2025) | Corrected | [Open Home Foundation factsheet](https://www.openhomefoundation.org/media-room/annual-report-factsheet/) | 2025 annual report (PDF dated Jun 11, 2026) | Now 2.28M+, up 28% year on year. Estimated from opt-in analytics. |
| HA LLM integrations: OpenAI 4%, Ollama 2.5%, MCP 9.4%, so LLM agents are in "a single-digit percentage of homes" | Corrected | HA pages: [OpenAI](https://www.home-assistant.io/integrations/openai_conversation/), [Gemini](https://www.home-assistant.io/integrations/google_generative_ai_conversation/), [Ollama](https://www.home-assistant.io/integrations/ollama/), [Anthropic](https://www.home-assistant.io/integrations/anthropic/), [MCP](https://www.home-assistant.io/integrations/mcp/) | Live counters, checked 2026-12-16 | OpenAI 4% and Ollama 2.5% are confirmed. The original left out Gemini (6.7%) and Anthropic (1.7%); MCP is now 9.6%. My estimate of the combined share is roughly 7–15% (overlap unknown). Installed is not the same as used for voice. |
| HA Matter integration in 40.8% of installs | Corrected | [HA Matter page](https://www.home-assistant.io/integrations/matter/) | Checked 2026-12-16 | Now 42.8%. |
| Matter-over-Thread has "the lowest first-time setup success rate" (Jan 2025) | Verified | [frenck.dev](https://frenck.dev/ces-2025-my-take-aways-for-the-connected-smart-home/) | Post dated Feb 13, 2025 (about CES, Jan 2025) | The quote is accurate, but it is unnamed manufacturers' anecdotes relayed by an interested party. No data. |
| From Jan 1, 2026 only Thread 1.4 border routers can be certified | Verified | [Silicon Labs docs](https://docs.silabs.com/openthread/3.1.1/configuring-openthread-apps-for-thread-1-4) | 2025 / 2026-12-16 | Vendor documentation (seen through the search index) says the 1.3 border-router program ended at the end of 2025. The Thread Group's own 1.4 post does not state the date. |
| Thread Group: >1,000 certified products, >230 members | Verified | [Thread Group](https://threadgroup.org/newsroom/blog/thread-group-surpasses-its-1000-thread-certified-products-milestone) | Nov 18, 2025 | — |
| Matter 1.5 (Nov 20, 2025) adds cameras, doorbells, intercoms, tariffs, forecasts and bidirectional EV charging | Corrected | [CSA release](https://csa-iot.org/newsroom/matter-1-5-introduces-cameras-closures-and-enhanced-energy-management-capabilities/) | Nov 20, 2025 | Cameras, closures, soil sensors, tariff/price/carbon data and bidirectional EV charging are confirmed. The release does not name doorbells or intercoms. |
| 13,606 certified Matter models from 508 companies (Dec 10, 2026) | Unverifiable | — | — | A third-party count (MatterCatalog). The alliance publishes no headline count. Other aggregators give 13,201 (Nov 2026) and about 7,100 (early 2026). |
| Wemo cloud off Jan 31, 2026; "only 4 Thread models survive" | Corrected | [Belkin](https://www.belkin.com/support/wemo) | Jan 2026 | The date is right. Eleven models set up in HomeKit before the cutoff keep working locally. Four Thread models are unaffected. Everything else loses its smart features. |
| Logitech POP shut down Oct 15, 2025 | Verified | [PCWorld](https://www.pcworld.com/article/2936545/logitechs-smart-home-graveyard-claims-another-victim.html) | Oct 2025 | Secondary only: consistent reports of Logitech's email to owners, about two weeks' notice. No Logitech page found. |
| Google cut Nest Learning Thermostat gen 1/2 from its apps on Oct 25, 2025 | Verified | [Google support](https://support.google.com/googlenest/answer/16233096?hl=en) | Oct 25, 2025 | Local schedules still run. Remote control, updates and Nest Protect links stop. |
| iRobot filed Chapter 11 on Dec 14, 2025; Picea acquires it | Verified | [SEC 8-K Ex. 99.1](https://www.sec.gov/Archives/edgar/data/1159167/000119312525318337/d97115dex991.htm) | Dec 14, 2025 | Picea takes 100% of the equity and shareholders are wiped out. The release cites debt, not tariffs or competition. |
| iRobot owed Picea $158.3M (Oct 31, 2025) | Unverifiable | — | — | Not in the 8-K exhibit; secondary only (The Register). |
| 1X NEO $20,000 or $499/month, $200 refundable deposit | Verified | [1X order page](https://www.1x.tech/order) | Checked 2026-12-16 | The page says "US deliveries start in 2026". |
| 1X booked 10,000 units in five days; no paying-home deliveries by late Nov 2026 | Unverifiable | — | — | Secondary source returned 403. Delivery status unknown. |
| Sunday Robotics $165M Series B at $1.15B (Mar 2026) | Unverifiable | — | — | Only secondary (Dealroom); no primary reached. |
| Matic raised $60M (Jan 2026) | Verified | [Matic blog](https://maticrobots.com/blog/the-usd60-million-bet-that-what-comes-after-roomba-is-matic) | Jan 29, 2026 | Company also says 6,000+ robots shipped. |
| Base Power $1B Series D at $13B post-money (Aug 3, 2026) | Verified | [TechCrunch](https://techcrunch.com/2026/08/03/base-power-raises-another-1b-to-save-the-grid-using-backyard-batteries/); [Business Wire release](https://www.businesswire.com/news/home/20260803203117/en/Base-Power-Announces-$1B-Series-D-and-Launches-Base-Core-First-of-its-Kind-Home-Battery-Built-in-the-United-States) | Aug 3, 2026 | Business Wire blocked automated fetching. TechCrunch confirms >500 MWh installed, about 100 batteries a day, in Texas and Illinois. |
| Base Power has batteries in ~17,000 homes | Unverifiable | — | — | Not in TechCrunch; secondary only. |
| Sensi.AI $45M Series C "(December 2026)" | Corrected | [Sensi.AI release](https://www.newswire.com/news/sensi-ai-raises-45m-series-c-extending-its-dominance-of-care-22653210) | Oct 9, 2025 | Announced Oct 9, 2025, led by Qumra Capital. |
| Sensi.AI: ~$100M raised; used by 80% of the largest North American home-care networks | Verified | [Sensi.AI release](https://www.newswire.com/news/sensi-ai-raises-45m-series-c-extending-its-dominance-of-care-22653210) | Oct 9, 2025 | Over $98M raised. The 80% is a company claim with "largest" undefined. The 90% accuracy claim was not found in the release. |
| State Farm offers >2M free Ting sensors; ~700,000 homes enrolled (Apr 2024) | Unverifiable | — | — | The State Farm newsroom was not reachable. Ting does list State Farm as a partner. |
| Ting works with >30 insurers; Nationwide bundles it | Verified | [Ting insurer page](https://www.tingfire.com/free-through-insurance) | Checked 2026-12-16 | Names 19 insurers (State Farm, Nationwide, Chubb, PURE and others) and says "over 30". |
| III/ISO: water and freeze claims 1.61 per 100 house-years, average $13,954 (2018–2022) | Corrected | [Insurance Information Institute](https://www.iii.org/fact-statistic/facts-statistics-homeowners-and-renters-insurance) | 2020–2024 data / 2026-12-16 | Now 1.42 claims per 100 house-years, averaging $17,240. Frequency is down and cost per claim is up. |
| LexisNexis 2020: shutoff valves linked to 96% fewer water claims | Unverifiable | — | — | Secondary only. Correlational in any case. |
| SmartRent: 890,870 units deployed at Dec 31, 2025 | Verified | [SmartRent FY2025 release](https://www.stocktitan.net/news/SMRT/smart-rent-reports-fourth-quarter-and-full-year-2025-financial-jcs6knaou3ea.html) | Mar 4, 2026 | Up 10% year on year. |
| SmartRent 2025 core revenue $136.9M vs $153.3M | Verified | Same | Mar 4, 2026 | Total revenue $152.3M, down 13%. Net loss $60.6M, including a $24.9M goodwill impairment. |
| SmartRent hardware units shipped fell 35% to 110,011 | Unverifiable | — | — | Not in the release; the 10-K was not reached. |
| SmartRent ~942k units by Q3 2026; called the multifamily market "challenging" | Corrected | [SmartRent Q3 2026 release](https://finviz.com/news/415371/smartrent-reports-third-quarter-2026-financial-results) | Nov 4, 2026 | 941,977 units. Revenue up 15% and hardware revenue up 61%. The release has no "challenging" wording. |
| Genworth/CareScout 2024: nursing home $111,325 (semi-private) / $127,750 (private) | Corrected | [CareScout Cost of Care](https://www.carescout.com/cost-of-care) | 2025 survey / 2026-12-16 | The 2025 survey gives $114,975 / $129,575. Non-medical home care is $80,080 a year ($35/hour). |
| Summary claim: no smart-home comeback; ownership rose "only modestly" | Contradicted (in part) | [Omdia](https://omdia.tech.informa.com/om148441/amazon-pushes-alexa-beyond-voice-with-new-echo-launch); [Apple](https://www.apple.com/newsroom/2026/10/meet-apple-homeview-a-new-way-to-enjoy-entertainment-and-manage-the-home/) | Sep–Nov 2026 | Omdia: shipments up 4.6% in 2H25 and 13.4% in 1H26. Edison shows the biggest gain since 2021. HomeView is backordered. TechInsights and IDC forecast declines, so the evidence conflicts. |

**Tally:** 23 verified, 11 corrected, 12 unverifiable, 1 contradicted (47 claims). The original relied only on secondary sources for: Edison 2026, Pew, Alexa+ availability date, Base Power, Sensi.AI, the State Farm/Ting figures, water-claim data, LexisNexis, Ballie, SmartThings, Google Home Speaker, robotics funding and 1X bookings.

## Question

Is smart home / IoT / physical AI worth searching for a startup, and where? The starting hypothesis was that smart speakers stalled because the AI was poor and that LLMs (large language models) have fixed it. This report re-tests the original scan's answer against primary sources and adds 2026 developments. It then rates the domain's potential and entry difficulty, and names concrete buyer/problem segments to investigate.

## Findings

### 1. Adoption: a small, contested rebound in 2025–2026

- **US ownership.** Edison's Infinite Dial is a long-running US survey of people aged 12 and over. It shows smart-speaker ownership climbing from 7% (2017) to 33% (2021), holding at 34–36% through 2025, then rising to 39% in January 2026. Edison calls this the largest one-year gain since 2021.
- **Pew.** Pew's February 2026 survey of US adults found 35% have a smart speaker that uses AI. The figures for other AI devices were lower: smart doorbells 18%, robot vacuums 13%, smart thermostats 11%. Speakers remain the most common smart-home device, but beyond them adoption is thin.
- **Global shipments: analysts disagree.**
  - Omdia counted shipments up 4.6% year on year in the second half of 2025 (27.2M units) and up 13.4% in the first half of 2026 (27.5M units). It called this the strongest growth since 2021. Average price rose from $98 (1H25) to $119.
  - TechInsights (May 2026) forecast a 6% fall in 2026. It cites tight consumer budgets, little hardware innovation, longer replacement cycles, and competition from phones and TVs.
  - IDC, as reported by Engadget in July 2026, estimated a 9.6% fall in 2026.
- **My reading (opinion).** Unit demand is roughly flat to slightly up. Value is moving to pricier smart displays and AI-capable devices. That fits an AI-linked upgrade cycle among existing users more than a new wave of adopters.
- **Usage was narrow (old data).** A 2021 Bloomberg analysis found most Alexa requests were music, lights or timers. A former Amazon executive told the WSJ in 2024 that the company feared it had built a "smart timer". No 2026 usage-mix data was found. Amazon's Q1 2026 claim that Alexa+ users use smart-home features 50% more is the only recent signal, and Amazon gave no method or baseline.

### 2. Why it stalled: causes ranked by strength of evidence (revised)

| Rank | Cause | Evidence strength | Change from original |
|---|---|---|---|
| 1 | **Weak economics:** hardware sold near cost, and voice shopping never paid for it, so too little was invested in making Alexa useful | Strong but single-sourced (the WSJ leak covers all Amazon devices, not just Alexa) | Unchanged, with the single-source caveat added |
| 2 | **Little everyday value** beyond music, timers and weather | Strong, but the data is from 2021 | Unchanged; now noted as hard to separate from cause 4 |
| 3 | **Cloud dependence, shutdowns and new paywalls** | Strong: many documented events (Wemo, Nest gen 1/2, Logitech POP, SmartThings API fees from Dec 15, 2026) | Strengthened by the SmartThings paywall now in effect |
| 4 | **Assistant quality** | Moderate–strong as a ceiling on value. Apple delayed its hub about 18 months for Siri, and demand appeared once it shipped. Amazon reports Alexa+ users engage about twice as much (company claim). | Moved up from 5th |
| 5 | **Fragmentation and setup difficulty** (Matter/Thread) | Moderate: real standards gaps, but setup-failure evidence is anecdotal | Moved down from 4th. The key quote is unnamed manufacturers' anecdotes, not data. |
| 6 | **Privacy** | Moderate, mostly qualitative | Unchanged |
| 7 | **Price, long replacement cycles, renters who can't install, the installer channel** | Weak–moderate. TechInsights now names replacement cycles and budget pressure as drags in 2026. | Slightly strengthened |

### 3. What LLM-era assistants changed in 2026

- **Amazon Alexa+.** Generally available in the US from February 4, 2026. It is free with Prime and $19.99 a month otherwise, and non-Prime users get a limited free text chat. Early access expanded to Mexico, the UK, Italy and Spain (Q1 2026), and Alexa+ later launched in Germany, Austria, France and Brazil (Q2 2026). Amazon's metrics are its own and unaudited:
  - Alexa+ users talk to Alexa about twice as much and complete about three times as many purchases on devices (Q1).
  - People who try Alexa+ join Prime at nearly 25% higher rates (Q2).
  - "Alexa for Shopping" reached more than 400M users over 12 months (Q3). That product is the rebranded Rufus shopping assistant, used mostly in the app and on the web, not by voice at home.
  - On October 28, 2026 Amazon launched new Echo devices. Omdia describes this as extending Alexa+ from voice into ambient sensing, meaning devices that notice presence and activity in the home.
  - Independent reviews were not re-verified in this pass. Engadget did confirm that demoed features were missing at the early-access launch in March 2025.
- **Google Gemini for Home and Google Home Premium.** Premium replaced the Nest Aware camera subscription on October 1, 2025.
  - *Standard ($10 a month):* Gemini Live conversations and "Ask Home" help with automations.
  - *Advanced ($20 a month):* adds AI camera-event descriptions, daily "Home Brief" summaries and searchable video history.
  - Google AI Pro subscribers get Standard; Ultra subscribers get Advanced.
  - The best AI features sit behind a subscription. I did not re-verify the review complaints or the Google Home Speaker's price and date.
- **Apple HomeView (new).** Announced October 13, 2026 and on sale November 13. It costs $299 and has a 7-inch screen. Its new "Siri AI" runs on the device or in Apple's Private Cloud Compute (Apple-run servers it says do not keep request data). It recognizes household members by face, can show up to nine camera feeds, and alerts users when it hears a smoke or CO alarm.
  - It is not sold in the EU.
  - Apple also announced an "Apple Home Collection" of cameras, thermostats and a lock, made with LG Electronics and Schneider Electric, shipping from December 2026 into early 2027.
  - By December 2 it was backordered 8–10 weeks. Owners reported bugs that Apple patched in two updates.
  - Backorders show demand relative to supply, not sales volume. Apple has not released sales figures.
- **OpenAI (new, reported).** Bloomberg reported in July 2026 that OpenAI's first device would be a "humanlike" smart speaker with a camera and moving parts. No price or date. This is a report, not an announcement.
- **Samsung SmartThings.** Cloud API access is now paid. From December 15, 2026, the Home Assistant integration needs a paid SmartThings Developer Plan (100,000 calls a month, sold in only a few countries at launch). This integration is in 9.8% of Home Assistant installs. I could not confirm the Ballie robot status.
- **Home Assistant.** This is the open-source, local-first home hub. Its non-profit, the Open Home Foundation, reports 2.28M+ active installs (up 28% year on year) and CHF 8.84M revenue in 2025. Shares of installs with each AI integration:
  - Google Gemini 6.7%
  - OpenAI 4%
  - Ollama (local models) 2.5%
  - Anthropic 1.7%
  - Model Context Protocol (MCP) client 9.6%

  These overlap, so the combined share with any LLM integration is unknown. My estimate is roughly 7–15%. Installing an integration is not the same as using it daily. Even among enthusiasts, LLM control is a minority behavior, though larger than the original said.

**What better AI fixes, and what it doesn't (analysis, unchanged in substance).** It improves understanding and makes camera search, summaries and automations written in plain language possible. It does not fix cloud shutdowns, Thread setup, renters, price or replacement cycles. Cloud LLMs make dependence on vendors' servers worse. The 2026 evidence adds one point: when AI quality improved, demand moved to the incumbent that controls the hardware, operating system and subscription.

### 4. What's still broken below the AI

- **Thread is still being unified.**
  - *Terms:* Matter is the cross-brand device standard. Thread is a low-power mesh network many Matter devices use. A "border router" connects a Thread network to home Wi-Fi.
  - Before Thread 1.4, border routers from different brands often formed separate networks.
  - Since January 1, 2026, only Thread 1.4 border routers can be certified. Version 1.4 makes new routers join the existing network instead of starting a new one.
  - Platforms are adopting it at different speeds. In June 2025 Apple announced Thread 1.4 for tvOS 26. I did not confirm Amazon's or Google's status in this pass.
- **Matter is broad, but adds features slowly.** Matter 1.5 (November 20, 2025) added cameras, closures (blinds, garage doors), soil sensors, energy tariff and carbon data, and bidirectional EV charging. The Thread Group counted more than 1,000 Thread-certified products (November 2025). Matter product counts come only from third parties and disagree.
- **Setup reliability.** The only specific evidence is a Home Assistant lead's account of manufacturers at CES 2025 saying Matter-over-Thread had "by far the lowest first-time setup success rate." No survey or vendor data was found. Treat it as a hypothesis to test with installers.
- **Shutdowns and paywalls keep happening:**
  - Logitech POP: October 15, 2025, with about two weeks' notice.
  - Nest Learning Thermostat gen 1/2: dropped from Google's apps on October 25, 2025. Schedules still run, but remote control and updates stop.
  - Belkin Wemo cloud: January 31, 2026. Eleven models keep working locally only if they were set up in HomeKit beforehand.
  - SmartThings API: paid from December 15, 2026.
- **Who pays for inference.** No vendor discloses per-household inference cost. The 2026 pattern holds: subscriptions bundled into bigger relationships (Prime, Google AI plans, Apple hardware margin). My unverified reasoning is that a startup cannot carry always-on cloud inference for consumers. It needs local inference or a B2B payer.

### 5. Who is attacking the space

- **Home robots.**
  - *1X NEO:* $20,000 or $499 a month with a $200 refundable deposit. The company says US deliveries start in 2026. Whether paying homes have received units is unverified.
  - *Matic:* raised $60M in January 2026 and says it has shipped 6,000+ floor-cleaning robots. It is the clearest home robot already in homes.
  - *iRobot:* filed a prepackaged Chapter 11 on December 14, 2025. Its contract manufacturer and lender, Picea, takes all the equity.
  - Sunday Robotics' raise and Samsung's Ballie were not verified.
- **Ambient sensing for elder care.** Sensi.AI raised a $45M Series C on October 9, 2025 (over $98M in total). It sells audio-based monitoring to home-care agencies. It claims 80% of the largest North American home-care networks and 400% revenue growth; both are company claims.
- **Home energy.** Base Power raised a $1B Series D at a $13B post-money valuation on August 3, 2026. It has more than 500 MWh installed in Texas and Illinois and installs about 100 batteries a day. In Houston the offer is $695 to install, $19 a month and 13.1¢/kWh; the company owns the battery. The valuation is investor opinion, not proof of unit economics.
- **Local-first.** Home Assistant (2.28M+ installs). Apple now also markets on-device processing and privacy as HomeView features, which narrows the "private, local" gap a startup could fill for consumers.
- **Incumbents moving into devices.** Amazon (new Echo sensing devices, October 2026), Apple (HomeView and the Home Collection), Google (Home Premium) and reportedly OpenAI.

### 6. Where the budget is

- **Insurance (strongest evidence of payment).**
  - Ting, an electrical-fire sensor, names 19 insurers that give it free to eligible policyholders, including State Farm, Nationwide, Chubb and PURE. It says it works with more than 30.
  - Ting claims 1.5M+ families and 35,000+ fires prevented. Both are company claims.
  - Water and freeze claims ran at 1.42 per 100 insured homes a year in 2020–2024, averaging $17,240 per claim (ISO data via the Insurance Information Institute). That is about 1 in 70 homes a year, at rising cost per claim.
  - These are personal homeowners policies. Whether commercial multifamily carriers fund devices or give credits is unknown.
- **Multifamily rentals (working market, recovering).** SmartRent had 941,977 units deployed at September 30, 2026. Q3 2026 revenue was $41.6M (+15%) and hardware revenue $18.5M (+61%). Its 2025 recurring software revenue (SaaS ARPU) was $5.67 per unit per month, a useful anchor for what operators pay per unit. It still lost $60.6M in 2025, including a $24.9M impairment.
- **Aging in place.** CareScout's 2025 survey puts non-medical home care at a $35/hour national median ($80,080 a year at 44 hours a week). A semi-private nursing-home room costs $114,975 a year. Avoiding or delaying a move, or reducing caregiver hours, therefore has a large dollar value. Who pays (family, Medicaid waiver, agency) varies and was not researched here.
- **Energy.** Base Power and Matter 1.5's tariff and EV features show investor and standards momentum. Payments per kW enrolled outside Texas were not researched in this pass.
- **Short-term rentals and home builders.** No primary data gathered. Unchanged from the original.

### 7. Weak steps in the original's reasoning

1. **"Ownership flat, so AI wasn't the cause."** Ownership jumped in the January 2026 survey, after a year of Alexa+ early access (from March 2025) and Gemini for Home's launch (October 2025). Apple's AI-gated hub then sold out. The timing fits AI mattering, though it does not prove cause. The original treated a 4-point gain as noise.
2. **Treating the $25B loss as an Alexa loss.** The WSJ figure covers all Amazon devices. It supports "devices were loss-leaders," not "voice lost $25B."
3. **Ranking fragmentation above assistant quality.** The fragmentation evidence rests largely on one anecdotal quote. The assistant-quality evidence includes Apple's delays and post-launch demand.
4. **Understating LLM adoption in Home Assistant** by leaving out the most-installed LLM integration (Gemini, 6.7%).
5. **Treating funding and valuations as proof of demand.** Base Power's $13B and Sensi.AI's round show investor belief and some revenue. They do not prove unit economics. Sensi.AI's round was also 14 months older than stated.
6. **Insurer funding.** Insurer-funded devices are proven for personal homeowners policies. The leading wedge (rental portfolios) depends on commercial carriers, for which no evidence was found.

## Verdict

**On the user's hypothesis: still partly rejected, but AI gets more weight.** Poor assistant AI was a real ceiling on value. It was not the main reason the category stalled: weak economics, low everyday value and fragile cloud plumbing were. 2026 shows that better AI can move hardware demand: Edison +4 points, Omdia growth, HomeView backorders. That demand goes to whoever owns the device, operating system and subscription. The evidence is early and conflicting; TechInsights and IDC forecast declines.

**On the domain for a startup (recommendation, not a decision):** keep exploring, but only B2B loss-avoidance segments. In those, a payer already loses measurable money to water, fire, peak electricity or caregiver time, and LLMs act as the operations layer (triage, summaries, work orders), not the voice interface. Avoid consumer assistants, consumer hubs and home humanoids as first products. No `DECISIONS.md` entry is proposed yet; that is the user's call after customer discovery.

## Assessment

**Objective / constraints:** unknown. Business ambition (venture-scale vs profitable independent business), time, capital, geography and customer access have not been provided.

| Lens | Assessment | Reason / evidence | Confidence |
|---|---|---|---|
| Potential | **Medium** overall. Low for consumer assistants and hubs; medium–high (unproven) for B2B loss-avoidance. | Existing spend: insurers fund fire sensors (19+ named carriers); water claims average $17,240; rental operators pay about $5.67 per unit per month for smart-home software (SmartRent); home care costs $35/hour; investors value home batteries at $13B (Base Power). Consumer upside is captured by bundlers (Prime, Google AI plans, Apple). No addressable-market estimate yet: the number of mid-size operators, and commercial insurers' willingness to fund devices, are unknown. | **Low–medium.** Willingness to pay is proven for personal homeowners insurance and for SmartRent's segment, not for the specific wedges proposed. Several key figures are company claims. |
| Entry difficulty | **High** | Installed hardware plus integration. Incumbents bundle the AI and now make first-party devices (Apple Home Collection, Amazon sensing Echos). SmartRent has about 942k units installed; Sensi.AI has a distribution lead in home care; utility procurement is slow. Proving fewer claims needs insurer data and 12–24 months (estimate). Matter/Thread reduce, but do not remove, integration cost. | **Medium.** Competitive facts are verified; sales-cycle lengths are estimates. |
| Founder fit | **Unknown** | No founder information provided. | — |

**What changed from the original:** the original had no Assessment table, so these ratings are new. Compared with the original's narrative, potential is held at medium rather than implied high: the commercial-insurer funding behind idea 1 is unproven, and Sensi.AI's "why now" is 14 months older. Entry difficulty is raised because Apple and Amazon moved into first-party sensing and home devices in Q4 2026.

## Buyer/problem opportunities

All are unvetted hypotheses. Costs are cited where data exists. "Unknown" marks costs that need customer conversations.

| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
|---|---|---|---|---|
| **1. Mid-size rental operators (about 2k–20k units), with their insurance broker.** For risk or operations managers, when a leak or freeze happens in an occupied or vacant unit overnight or between turns. | Late detection turns small leaks into claims. Homeowners water claims average $17,240 (ISO 2020–2024); multifamily severity, deductibles and downtime are unknown. Today they rely on resident reports, inspections, or leak sensors inside SmartRent-type platforms. | Leak and freeze sensing plus automatic shutoff. An LLM triage agent filters false alarms, dispatches a vendor, and writes up the incident for the claim. Priced per unit per month. | Insurers already fund devices for homeowners (Ting partners); cost per claim is rising; SmartRent's hardware sales are recovering (+61% in Q3 2026), showing operators are buying devices again. | SmartRent or similar platforms bundle it. Commercial carriers may not give credits or share claims data. The proof cycle is long. |
| **2. Home-care agency operations leads.** When clients are alone between caregiver visits. | Undetected falls or decline lead to ER visits, emergency call-outs and lost clients. Caregiver time costs about $35/hour. Today they use phone check-ins, emergency pendants (PERS) and, increasingly, Sensi.AI audio pods. | Sensing without microphones (radar, door, power-use) plus LLM-written daily notes and escalation, sold per client per month. | Agencies have shown they will buy monitoring (Sensi.AI: $45M, Oct 2025, claims 80% of the largest networks). Audio monitoring draws privacy objections. | Sensi.AI's lead, or it adds a no-audio version. Unclear billing or reimbursement. Clinical liability. |
| **3. Build-to-rent developers and AV/low-voltage integrators.** When choosing and commissioning a smart-home package that must work for 10+ years. | Vendor shutdowns and paywalls (Wemo, Nest gen 1/2, SmartThings API) strand devices and create support tickets. The cost per incident is unknown. Today they use SmartRent, Control4/Josh.ai, vendor hubs, or Home Assistant set up by hand. | A local-first controller (Thread 1.4 border router, local intent engine, optional LLM) with a contractual "works if we die" guarantee, sold as a support contract. | Thread 1.4 is mandatory for new border routers; the SmartThings paywall took effect Dec 15, 2026. | **Weakened since the original:** Apple HomeView and the Home Collection now offer local processing and first-party devices; Home Assistant is free; hardware margins are thin. |
| **4. Utilities and virtual-power-plant (VPP) aggregators outside Texas, recruited through HVAC/solar installers.** A VPP pools home batteries and appliances so they can be dispatched like a power plant. The workflow is enrolling homes and dispatching flexible load at peak times. | Too few controllable kW per program; OEM clouds block third-party control. Payments per kW-year were not researched. Today they use thermostat OEM programs, demand-response platforms, or battery-as-a-service in Texas (Base Power). | Software that enrolls and controls heat pumps, batteries and EV chargers through Matter 1.5 energy features, paid per enrolled kW. | Matter 1.5 adds tariff, forecast and bidirectional-EV support; Base Power's raise shows capital is available. | Utility procurement is slow; OEM lock-out; Base Power and Tesla expanding. |
| **5. Short-term-rental managers (10–500 units).** For guest turnover and nighttime incidents. | Lockouts, parties, leaks and HVAC misuse cause night calls and truck rolls. The cost is unknown. Today they use STR operations software, smart locks and noise sensors with manual handling. | An LLM operations agent over existing locks, thermostats and sensors. | LLMs can handle both guest messages and device actions. | **Unvalidated:** no data gathered. Incumbent STR software; small operators churn. |

## Evidence

Checked date is 2026-12-16 for all rows.

| Claim | Source (link) | Source / checked date | Evidence type / limitations |
|---|---|---|---|
| US smart-speaker ownership 39% of 12+ (~112M), up from 35% in 2025; biggest gain since 2021; Jan 2026 online survey | [Edison Infinite Dial 2026 deck](https://www.edisonresearch.com/wp-content/uploads/2026/03/The-Infinite-Dial-2026-Presentation.pdf); [SSRS summary](https://ssrs.com/insights/the-infinite-dial-2026/) | Mar 12–13, 2026 | Survey. Publisher text seen through the search index; opening it directly was blocked by a bot check. |
| Ownership trend 7% (2017), 33% (2021), 36% (2023), 34% (2024) | [QuestionPro table citing Edison](https://www.questionpro.com/blog/smart-speaker-statistics/) | 2026 | Secondary compilation of Edison data. |
| 35% of US adults have a smart speaker that uses AI; doorbell 18%, robot vacuum 13%, thermostat 11% | [Pew Research Center](https://www.pewresearch.org/chart/roughly-1-in-3-u-s-adults-have-a-smart-speaker-fewer-have-other-smart-home-devices/) | Fielded Feb 17–23, 2026; published Jun 17, 2026 | Survey of US adults; question asks about devices "that use AI". |
| Global smart-speaker shipments +4.6% to 27.2M (2H25), ASP $108 | [Omdia teaser](https://omdia.tech.informa.com/om145483/smart-speaker-model-level-shipment-estimates-1h26) | Apr 13, 2026 report | Analyst estimate; paywalled, teaser only. |
| Global shipments +13.4% to 27.5M (1H26), strongest since 2H21, ASP $119 | [Omdia brief](https://omdia.tech.informa.com/om148441/amazon-pushes-alexa-beyond-voice-with-new-echo-launch) | Nov 16, 2026 (citing Sep 16, 2026 report) | Analyst estimate; teaser only. |
| Amazon's Oct 28, 2026 Echo launch extends Alexa+ into ambient sensing | Same Omdia brief | Nov 16, 2026 | Analyst opinion; device list paywalled. |
| TechInsights forecasts 6% decline in 2026 shipments (spending pressure, little innovation, longer replacement cycles, phones/TVs) | [TechInsights](https://www.techinsights.com/blog/global-smart-speaker-market-decline-continues) | May 15, 2026 | Analyst forecast. |
| IDC estimates about 9.6% shipment decline in 2026; OpenAI reportedly planning a humanlike smart speaker | [Engadget](https://engadget.com/2216556/smart-speakers-could-help-openai-lose-even-more-money) | Jul 16, 2026 | Secondary report of IDC and of Bloomberg; unconfirmed by OpenAI. |
| Most Alexa queries were music, lights, timers (Bloomberg 2021); "smart timer" quote; Amazon devices lost about $25B 2017–2021 | [TechCrunch](https://techcrunch.com/2024/08/10/as-alexa-turns-10-amazon-looks-to-generative-ai/); [WSJ (paywalled)](https://www.wsj.com/tech/amazon-alexa-devices-echo-losses-strategy-25f2581a) | Aug 10, 2024; Jul 2024 | Secondary; leaked internal documents; one underlying source; old usage data. |
| Alexa+ available to everyone in the US, free with Prime, $19.99/month otherwise, limited free text chat | [Amazon](https://www.aboutamazon.com/news/devices/alexa-plus-available-free-prime-members-us) | Feb 4, 2026 | Company announcement. |
| Alexa+ users talk 2x, buy 3x on devices, +25% music, +50% smart home; early access to MX, UK, IT, ES | [Q1 2026 call transcript](https://www.fool.com/earnings/call-transcripts/2026/04/29/amazon-amzn-q1-2026-earnings-call-transcript/) | Apr 29, 2026 | Company claim; no method or baseline. |
| Alexa+ triers join Prime at ~25% higher rates; Alexa+ to DE, AT, FR, BR; 350M Alexa for Shopping users | [Q2 2026 call transcript](https://www.fool.com/earnings/call-transcripts/2026/08/07/amazon-amzn-q2-2026-earnings-call-transcript/); [Amazon](https://www.aboutamazon.com/news/company-news/amazon-ceo-andy-jassy-stores-growth-ai-shopping-q2-2026-earnings) | Jul 30, 2026 | Company claim. |
| >400M Alexa for Shopping users in 12 months; Rufus rebranded as Alexa for Shopping May 2026 | [Modern Retail](https://www.modernretail.co/operations/amazon-says-more-than-400m-customers-have-used-alexa-for-shopping-in-the-last-12-months/) | Oct 29, 2026 | Secondary report of earnings call; mostly app and web shopping. |
| Alexa+ early-access launch lacked several demoed features | [Engadget](https://www.engadget.com/ai/alexa-is-out-but-missing-a-lot-of-features-amazon-demoed-last-month-180741504.html) | Mar 31, 2025 | Press report; early-access period. |
| Google Home Premium Standard $10/mo ($100/yr), Advanced $20/mo ($200/yr); replaces Nest Aware; AI Pro gets Standard, Ultra gets Advanced | [Google blog](https://blog.google/products-and-platforms/devices/google-nest/googe-home-premium-google-ai-pro-subscription/) | Oct 1, 2025 | Company announcement; US pricing. |
| Apple HomeView: $299, 7-inch, Siri AI on-device or Private Cloud Compute, up to nine camera feeds, smoke/CO alarm detection, not in EU; Apple Home Collection (cameras, thermostats, lock with LG and Schneider) from Dec 2026 | [Apple newsroom](https://www.apple.com/newsroom/2026/10/meet-apple-homeview-a-new-way-to-enjoy-entertainment-and-manage-the-home/) | Oct 13, 2026 | Company announcement. |
| HomeView backordered 8–10 weeks; bug-fix updates 27.2.1 and 27.2.2 | [MacRumors](https://macrumors.com/2026/12/02/apples-homeview-is-backordered-into-february); [9to5Mac](https://9to5mac.com/2026/12/01/the-homeview-already-looks-like-a-huge-surprise-hit-for-apple/) | Dec 1–2, 2026 | Press reports; backorders reflect supply as well as demand; no sales data. |
| Apple postponed its home hub in March 2025 and held it until an LLM-based Siri was ready ("about 18 months" is my count from March 2025 to November 2026) | [MacRumors, Mar 2025 (citing Bloomberg)](https://www.macrumors.com/2025/03/09/apple-smart-home-hub-postponed/); [MacRumors, Nov 2025](https://www.macrumors.com/2025/11/05/apple-smart-home-hub-2026-rumors/) | Mar 9, 2025; Nov 5, 2025 | Reported, not confirmed by Apple. The March 2025 item was seen only through the search index. |
| SmartThings paid API plans from Nov 4, 2026; HA integration needs paid Developer Plan after Dec 15, 2026; 100,000 calls/month; limited countries | [SmartThings community announcement](https://community.smartthings.com/t/changes-to-the-smartthings-integration-for-home-assistant-what-s-happening-and-what-you-need-to-do/311942) | Nov 4, 2026 | Official SmartThings account post. |
| SmartThings integration needs paid plan; used by 9.8% of HA installs | [Home Assistant docs](https://www.home-assistant.io/integrations/smartthings) | Checked 2026-12-16 | Official docs; share of installs that report analytics (opt-in). |
| Home Assistant 2.28M+ installs, +28% YoY; CHF 8.84M 2025 revenue | [Open Home Foundation factsheet](https://www.openhomefoundation.org/media-room/annual-report-factsheet/) | 2025 annual report (PDF dated Jun 11, 2026) | Non-profit's own report; estimated from opt-in analytics. |
| HA integration shares: Gemini 6.7%, OpenAI 4%, Ollama 2.5%, Anthropic 1.7%, MCP 9.6%, Matter 42.8% | [Gemini](https://www.home-assistant.io/integrations/google_generative_ai_conversation/); [OpenAI](https://www.home-assistant.io/integrations/openai_conversation/); [Ollama](https://www.home-assistant.io/integrations/ollama/); [Anthropic](https://www.home-assistant.io/integrations/anthropic/); [MCP](https://www.home-assistant.io/integrations/mcp/); [Matter](https://www.home-assistant.io/integrations/matter/) | Live counters, checked 2026-12-16 | Opt-in analytics; shares overlap; installed is not daily use. Combined LLM share is my estimate. |
| Manufacturers told a HA lead that Matter-over-Thread had the lowest first-time setup success; ecosystems' border routers incompatible | [frenck.dev](https://frenck.dev/ces-2025-my-take-aways-for-the-connected-smart-home/) | Feb 13, 2025 | Anecdote from an interested party; no data; companies unnamed. |
| Thread 1.3 border-router certification ended at end of 2025; only 1.4 thereafter | [Silicon Labs docs](https://docs.silabs.com/openthread/3.1.1/configuring-openthread-apps-for-thread-1-4) | 2025 | Chip-vendor documentation seen through the search index; Thread Group page does not state the date. |
| Thread 1.4 makes new border routers join an existing network rather than create a new one | [Thread Group](https://threadgroup.org/Newsroom/Blog/thread-14-paves-the-path-for-smart-devices-to-work-together-regardless-of-their-ecosystem-or-manufacturer) | Sep 4, 2024 | Standards body. |
| >1,000 Thread-certified products; >230 members | [Thread Group](https://threadgroup.org/newsroom/blog/thread-group-surpasses-its-1000-thread-certified-products-milestone) | Nov 18, 2025 | Standards body. |
| Apple announced Thread 1.4 for tvOS 26 | [MacRumors](https://www.macrumors.com/2025/06/13/tvos-26-beta-thread-1-4-support/) | Jun 13, 2025 | Press report from beta; shipping status for HomePod not confirmed. |
| Matter 1.5 adds cameras (WebRTC), closures, soil sensors, tariff/price/carbon data, bidirectional EV charging | [CSA release](https://csa-iot.org/newsroom/matter-1-5-introduces-cameras-closures-and-enhanced-energy-management-capabilities/) | Nov 20, 2025 | Standards body. |
| Wemo cloud, app, remote access and voice integrations ended Jan 31, 2026; 11 HomeKit-configured models keep working locally | [Belkin](https://www.belkin.com/support/wemo) | Jan 2026 | Company support page. |
| Nest Learning Thermostat gen 1/2 removed from apps Oct 25, 2025; schedules still run | [Google support](https://support.google.com/googlenest/answer/16233096?hl=en) | Oct 25, 2025 | Company support page. |
| Logitech POP buttons and hub stopped working Oct 15, 2025, about two weeks' notice | [PCWorld](https://www.pcworld.com/article/2936545/logitechs-smart-home-graveyard-claims-another-victim.html) | Oct 2025 | Secondary, seen through the search index; reports of Logitech's customer email. |
| iRobot prepackaged Chapter 11; Picea to own 100% of equity; shareholders wiped out | [SEC 8-K Ex. 99.1](https://www.sec.gov/Archives/edgar/data/1159167/000119312525318337/d97115dex991.htm) | Dec 14, 2025 | Regulatory filing. |
| 1X NEO $20,000 or $499/month; $200 fully refundable deposit; US deliveries start 2026 | [1X order page](https://www.1x.tech/order) | Checked 2026-12-16 | Company page; delivery status unverified. |
| Matic raised $60M; 6,000+ robots shipped | [Matic blog](https://maticrobots.com/blog/the-usd60-million-bet-that-what-comes-after-roomba-is-matic) | Jan 29, 2026 | Company claim. |
| Base Power $1B Series D, $13B post-money; >500 MWh; about 100 batteries/day; Texas and Illinois; Houston $695 install, $19/mo, 13.1¢/kWh | [TechCrunch](https://techcrunch.com/2026/08/03/base-power-raises-another-1b-to-save-the-grid-using-backyard-batteries/) | Aug 3, 2026 | Press report of company announcement; valuation is investor opinion. |
| Sensi.AI $45M Series C (Qumra lead), >$98M total; claims 80% of largest NA home-care networks, 400% revenue growth | [Sensi.AI release](https://www.newswire.com/news/sensi-ai-raises-45m-series-c-extending-its-dominance-of-care-22653210) | Oct 9, 2025 | Company press release; claims undefined and unaudited. |
| Ting free through 19 named insurers (State Farm, Nationwide, Chubb, PURE, others); "over 30" | [Ting](https://www.tingfire.com/free-through-insurance) | Checked 2026-12-16 | Company page; eligibility varies. |
| Ting: 1.5M+ families; 35,000+ fires prevented | [Ting](https://www.tingfire.com/) | Checked 2026-12-16 | Company claim. |
| Homeowners water/freeze claims 1.42 per 100 house-years, average $17,240 (2020–2024) | [Insurance Information Institute (ISO/Verisk data)](https://www.iii.org/fact-statistic/facts-statistics-homeowners-and-renters-insurance) | 2020–2024 data | Industry statistics; personal homeowners lines, not commercial multifamily. |
| SmartRent: 890,870 units (Dec 31, 2025, +10%); FY2025 revenue $152.3M (−13%); core revenue $136.9M vs $153.3M; SaaS ARPU $5.67/unit/month; net loss $60.6M incl. $24.9M impairment | [SmartRent FY2025 release](https://www.stocktitan.net/news/SMRT/smart-rent-reports-fourth-quarter-and-full-year-2025-financial-jcs6knaou3ea.html) | Mar 4, 2026 | Company earnings release (copy). ARPU seen in the release excerpt through search. |
| SmartRent: 941,977 units (Sep 30, 2026, +8%); Q3 revenue $41.6M (+15%); hardware $18.5M (+61%); ARR $62.9M | [SmartRent Q3 2026 release](https://finviz.com/news/415371/smartrent-reports-third-quarter-2026-financial-results) | Nov 4, 2026 | Company earnings release (copy). |
| Non-medical home care $35/hour ($80,080/yr); nursing home $114,975 semi-private, $129,575 private; assisted living $74,400 (2025) | [CareScout Cost of Care Survey](https://www.carescout.com/cost-of-care) | 2025 survey (fielded Jul–Nov 2025) | National medians; regional spread large. |

## Implications

1. **Don't build a general home assistant, hub or speaker.** The 2026 rebound is real but goes to bundlers that own hardware, operating system and subscription. Apple has now entered with first-party devices and privacy-by-design messaging.
2. **Sell an outcome to whoever pays for the failure:** insurers and operators for water and fire, utilities for peak kW, agencies for caregiver time. These buyers already spend, and their losses can be measured.
3. **Use LLMs as the back office, not the front door.** Triage, summaries, work orders and claims documentation tolerate a few seconds of latency and some error. Real-time voice control does not.
4. **"Local-first, can't be bricked" is now a weaker standalone pitch for consumers** because Apple claims it, but it remains a credible contract term for B2B buyers who need a 10-year installed base.
5. **The biggest unknown for the lead wedge is commercial insurance.** Insurer-funded devices are proven for homeowners policies. For rental portfolios this must be checked before building.
6. **Robots stay an option, not a wedge.** Matic ships floor robots; humanoid deliveries are unverified; iRobot went bankrupt.

## Open questions

These need customer conversations, not desk research:

- **Rental operators:** Which budget pays for leak prevention (capital spending, maintenance, or the insurance program), and who signs? How many false alarms a month will maintenance staff accept? What did their last 12 months of water incidents cost, counting deductibles, downtime and staff time?
- **Commercial insurers and brokers:** Will carriers give premium credits or co-fund devices on multifamily policies? What claims data would they share, and what reduction in losses over what period would they need to see?
- **Home-care agencies:** Can monitoring be billed (Medicaid waiver, private-pay add-on), or does it only save cost? How often do clients or families refuse audio monitoring?
- **Utilities and VPP aggregators:** How long does procurement take, and will thermostat and inverter makers allow third-party control?
- **Builders and integrators:** Now that Apple ships HomeView and its own devices, would they still pay for a guaranteed local-first system, and how much?
- **Consumers:** Do Alexa+ and Google Home Premium subscribers keep paying after trials or bundles? Only vendors have this data.
- **STR managers:** Are night incidents and truck rolls painful enough to pay per unit?

Desk research still open (not done in this pass because the shared web-search budget ran out):

- Gemini for Home reviews in 2026.
- Google Home Speaker price and date.
- Amazon and Google Thread 1.4 status.
- VPP payments per kW-year outside Texas.
- Commercial multifamily insurer device programs.
- Per-household inference cost.
- Primary sources for the 12 unverifiable claims.

## Next step

1. **Desk research, one day:** find out whether commercial multifamily carriers or their brokers offer credits or device funding for leak detection and shutoff valves. Also find a multifamily water-claim severity figure. This is the cheapest test of the lead wedge's main assumption.
2. **Then customer discovery:** 8–10 conversations with risk or operations leads at rental operators with 2k–20k units, plus 2–3 insurance brokers who place their coverage. Ask about past water incidents, their costs, current tools and who paid. Don't ask about hypothetical interest. If commercial carriers won't fund or credit devices, move discovery to the home-care agency segment (opportunity 2).
