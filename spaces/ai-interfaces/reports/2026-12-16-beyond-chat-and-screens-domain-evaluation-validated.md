# Beyond Chat and Screens, Validated: Where AI Interfaces and AI Devices Can Support a Startup (December 2026)

- **Space:** ai-interfaces
- **Date:** 2026-12-16
- **Type:** domain evaluation
- **Status:** draft
- **Supersedes:** [Beyond Chat and Screens: Where AI Interfaces and AI Devices Can Support a Startup (December 2026)](2026-12-16-beyond-chat-and-screens-domain-evaluation.md)

## Summary
- **Answer (same direction, narrower target).** Chat is not being replaced. It is still growing: ChatGPT reached 1.2B weekly users (Sep 2026) and the Gemini app passed 1B monthly users (Oct 2026). It is also spreading into other products. Two kinds of non-chat interface earn money. The first is AI inside existing work tools: GitHub Copilot has 50M users and Microsoft 365 Copilot has more than 30M paid seats (Jul 2026). The second is capture that turns talk into a finished record: Plaud has more than $100M in subscription ARR, and US clinical scribing reached $950M in 2026. A startup's best opening is vertical software for hands-busy frontline work, starting with field service and then logistics and long-term-care nursing. It should capture the work and write the result into the buyer's system of record. It should run on phones and on glasses made by the platforms, not on its own hardware.
- **What changed in the opportunities.** Physician documentation is now an incumbent market: Microsoft and Epic took 68% of new scribing dollars in 2026 (Menlo Ventures). A bystander-privacy SDK has less room, because Google, Amazon and Meta now ship face redaction, blurring or camera-free models themselves. A logistics opportunity is added: Amazon is deploying its own delivery-driver glasses (5,000 units in 2026, more than 20,000 by end-2027).
- **Hypothesis 3 is reframed.** Software is quickly becoming technically agent-ready. The official MCP Registry held 86,956 server names on 9 Dec 2026, and Microsoft exposes more than 650,000 MCP actions in Dynamics 365. Apple's Siri AI shipped as a beta in Sep 2026. The best full-completion score on the long-task benchmark OSWorld 2.0 rose from 20.6% to 44.3% within months. The tighter limit is now permission. Platforms block outside agents (Amazon is suing Perplexity), and consumer agent checkout has stalled. Agents work where the owner of the system of record lets them in.
- **Validation.** I checked 42 load-bearing claims against primary sources: 27 verified, 9 corrected, 6 unverifiable, 0 contradicted. The main fixes:
  - The OSWorld 2.0 "conflict" was two different dates, and the original cited the wrong paper.
  - IDC's 13.6M forecast covers glasses without displays only, and IDC reported glasses-and-headset shipment growth cooling to 35% in Q2 2026.
  - Amazon's "40% more per order" figure is for users of Alexa for Shopping, not of Alexa+.
  - Siri AI did ship, as a beta.
  - Heidi's $340M is $100M of equity plus $240M of growth financing.
- **Next step.** Interview 10–15 field-service operations leaders and 5–10 logistics or long-term-care operations leaders. Measure the cost of repeat visits, slow stops and documentation time, and ask whether they would allow phone- or glasses-based capture.

## What changed from the original
- **Hypothesis 1 (chat):** The verdict is unchanged: partly confirmed. New retention data shows a split. Heavy chatbot users stay heavy (about 68% month to month), while light users churn at about 50% a month (Apptopia, US panel). Some of the largest AI surfaces are conversational interfaces embedded in products, such as Google AI Mode with 1B+ monthly users. So "chat versus not chat" separates products less cleanly than the original implied.
- **Hypothesis 2 (screens):** The verdict is unchanged: mostly rejected. Smart-glasses momentum is less one-way than the original said:
  - Glasses-and-headset shipment growth slowed to 35% in Q2 2026 (IDC).
  - Lawsuits are under way in the Netherlands and Germany.
  - Meta launched a camera-free model.
  - Apple's glasses exist only in reports (2027).
- **Hypothesis 3 (agent-readiness):** The verdict changed. The original said this was partly confirmed but not the blocker. It is now partly confirmed, with the blocker named as permission and platform control rather than technical readiness.
- **Potential:** I removed the original's "high" sub-rating for vertical capture, because no segment has a measured buyer cost yet. I moved physician documentation and the bystander-privacy SDK down to low, and added logistics frontline glasses.
- **Entry difficulty for vertical software:** Raised from medium to medium-high, for four reasons:
  - Incumbents are capturing new healthcare spend.
  - Healthcare procurement now takes 10–11 months.
  - Microsoft bundles Copilot into Field Service.
  - Platforms review third-party glasses apps.
- **Sourcing:** The original used secondary blogs for Copilot, Pew, ChatGPT's 1.2B figure, OSWorld and MCP. This version uses primary sources where they opened. It also labels as reports, not facts, five claims the original treated as firmer:
  - Apple paying about $1B a year for Gemini.
  - The form factor of OpenAI's device.
  - Meta's 20–30M capacity talks.
  - Plaud's $250M ARR.
  - Amazon's consumer glasses.
- **Open questions answered by desk research:**
  - Third-party apps can access Meta's glasses cameras: the Wearables Device Access Toolkit 1.0 started rolling out on 30 Sep 2026, with app review.
  - Siri AI's status: shipped as a beta on 14 Sep 2026.
  - Ray-Ban Display has launched outside the US, in five more countries from Sep–Oct 2026.
- **Market sizes cross-checked:**
  - Plaud's subscription revenue works out to about $50 of ARR per user (my arithmetic).
  - All US clinical scribing was $950M in 2026.
  - So the original's upper estimates are unlikely in the near term.

## Validation log
Checked 2026-12-16 unless stated. "Secondary only" means the original cited a blog or aggregator rather than the issuer.

| Claim (as originally stated) | Result | Primary source (link) | Source date / checked date | Note |
| --- | --- | --- | --- | --- |
| ChatGPT >900M weekly active users and >50M consumer subscribers (27 Feb 2026) | Verified | [TechCrunch reporting OpenAI's announcement](https://techcrunch.com/2026/02/27/chatgpt-reaches-900m-weekly-active-users) | 27 Feb 2026 / 2026-12-16 | Original was secondary only (stats blog). Company-stated. OpenAI's own post not opened. |
| ChatGPT 1.2B weekly users at DevDay (29 Sep 2026), "only secondhand" | Verified | [OpenAI DevDay 2026 recap](https://openai.com/index/devday-2026-recap/) | 29 Sep 2026 / 2026-12-16 | Now confirmed on OpenAI's own page. Still company-stated. |
| Pew: 49% of US adults use AI chatbots, 24% daily (n=5,119, Feb 2026) | Verified | [Pew Research Center](https://www.pewresearch.org/internet/2026/06/17/americans-and-ai-2026-chatbots-smart-devices-and-views-on-impact/) | 17 Jun 2026 / 2026-12-16 | Original was secondary only (Unite.AI). |
| ChatGPT messages: 49% Asking, 40% Doing; >70% non-work; ~77–80% guidance, information or writing | Verified | [OpenAI summary of NBER w34255](https://openai.com/index/how-people-are-using-chatgpt/) | 15 Sep 2025 / 2026-12-16 | OpenAI gives about 70% non-work and "three-quarters" for the top three topics. It cites 1.5M conversations, not 1.1M. The ~4% coding and two-thirds-editing figures were not confirmed (NBER page returned 403). Consumer plans only; data to mid-2025. |
| GitHub Copilot 50M users (Microsoft FY26 Q4 call, 29 Jul 2026) | Verified | [Microsoft FY26 Q4 transcript](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/TranscriptFY26Q4.docx) | 29 Jul 2026 / 2026-12-16 | Original was secondary only. The same call reports >30M paid Microsoft 365 Copilot seats. |
| Cursor $3B annualized revenue in late April 2026 (Bloomberg, 21 May 2026); Forbes later >$4B | Verified (press report) | [Bloomberg, $2B (2 Mar 2026)](https://www.bloomberg.com/news/articles/2026-03-02/cursor-recurring-revenue-doubles-in-three-months-to-2-billion); [eWeek, $3B](https://www.eweek.com/news/cursor-is-one-of-the-fastest-growing-software-companies-ever/) | Mar–May 2026 / 2026-12-16 | Anonymous-source reporting, not company disclosure. Bloomberg's $3B article is paywalled; its headline was seen via an aggregator. |
| Plaud: 2M+ devices, >$100M subscription ARR, about half of owners upgrade (Jun 2026) | Verified (company-reported) | [TechCrunch](https://techcrunch.com/2026/06/16/plaud-says-its-software-business-topped-100m-in-arr-after-shipping-over-2m-ai-notetakers/); [Plaud release](https://www.plaud.ai/blogs/news/plaud-scales-from-1m-to-100m-arr) | 16 Jun 2026 / 2026-12-16 | Plaud's release says 2M *users*; TechCrunch says 2M *devices*. "Nearly 50%" upgrade is a CEO quote. Unaudited. |
| Plaud $250M ARR and $500M 2026 sales target (Bloomberg); "profitable without VC" | Unverifiable | [Startup Fortune citing Bloomberg](https://startupfortune.com/plaud-reached-250-million-in-recurring-revenue-without-a-single-venture-dollar-and-is-now-targeting-500-million-in-2026-sales/) | Jun–Jul 2026 / 2026-12-16 | Bloomberg original not accessible. Plaud discloses neither profitability nor funding. |
| Abridge: 300+ health systems, $5.3B valuation, ~$830M raised, >$100M ARR | Verified (ARR unverifiable) | [Fortune](https://fortune.com/2026/06/11/abridge-operating-system-medicine-nvidia-eli-lilly-artsight/) | 11 Jun 2026 / 2026-12-16 | The $5.3B valuation was set in Jun 2025. A $316M extension (Apr 2026) used the same valuation. Another Fortune version says ~$1.1B raised. ARR not disclosed. |
| Ambient-scribe market $600M in 2025 (Menlo Ventures) | Verified, now superseded | [Menlo Ventures, State of AI in Healthcare 2026](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_healthcare_ai_report-2026-113026.pdf) | 16 Nov 2026 / 2026-12-16 | The 2026 figure is $950M. Incumbents hold 46% and took 68% of new dollars. "2.4x" growth not checked. Menlo is an investor in some vendors it names. |
| Microsoft DAX/Dragon Copilot: 600+ health systems, 100,000+ clinicians (Feb 2026) | Unverifiable | — | — / 2026-12-16 | Not found in sources opened. Microsoft's own Jul 2026 figure: on pace for 100M+ automated patient encounters in 2026. |
| Abridge pre-post study: 0.95 min saved per note (−18.6%) | Verified | [Digital Health (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12657781/) | 26 Nov 2025 / 2026-12-16 | Mayo Clinic primary care; 332 matched physicians; observational. |
| JAMA 2026: 8,581 clinicians; $167.37 more revenue per adopting clinician per month | Verified | [EurekAlert release](https://www.eurekalert.org/news-releases/1122192); [HIT Consultant](https://hitconsultant.net/2026/04/01/jama-ai-scribe-study-ehr-time-savings-burnout-reality-check/) | 1 Apr 2026 / 2026-12-16 | Original was secondary only (a finance site). Paper (DOI 10.1001/jama.2026.2253) not opened. Also about 16 fewer documentation minutes per 8 scheduled hours. |
| voize: ~70% of nurses self-report 16–30 min saved per shift | Corrected | [JMIR 2026;28:e86078](https://www.jmir.org/2026/1/e86078/) | 2026 / 2026-12-16 | Use the measured outcome instead: documentation time per morning shift fell 14.8 min (−27%). 52 nurses, 14 facilities, single-group pre-post, co-authored by voize. Read via preprint abstract; the JMIR page did not load. |
| Alexa+ "tens of millions" of users, 2–3× more conversations, free with Prime or $19.99/mo, US-wide 4 Feb 2026 | Verified (company-stated) | [CNBC interview with Amazon exec](https://www.cnbc.com/2026/02/04/amazon-alexa-plus-us-releas.html) | 4 Feb 2026 / 2026-12-16 | No monthly-user or paid-subscriber figure. |
| Alexa+ users join Prime at ~25% higher rate and spend >40% more per order; 400M+ Alexa for Shopping customers | Corrected | [Amazon Q2 2026 results](https://ir.aboutamazon.com/news-release/news-release-details/2026/Amazon-com-Announces-Second-Quarter-Results/); [Retail Dive](https://www.retaildive.com/news/amazon-customers-are-embracing-alexa-for-shopping-agentic-ai-adoption/826806/) | 30 Jul 2026 / 2026-12-16 | The 25% applies to customers who *tried Alexa+*. The 40% applies to users of *Alexa for Shopping*, which merged Rufus and Alexa+ in May 2026. Jassy said 350M+ shoppers used it over 12 months. Both figures are correlations, not causal lifts. |
| Meta/EssilorLuxottica sold 7M+ AI glasses in 2025; 2M from Oct 2023 to Feb 2025 | Verified | [EssilorLuxottica FY2025 results](https://www.essilorluxottica.com/en/newsroom/press-releases/q4-full-year-2025-results), as reported by [UploadVR](https://www.uploadvr.com/meta-essilorluxottica-sold-7-million-smart-glasses-in-2025/) | 11 Feb 2026 / 2026-12-16 | Sell-in units, not use. Talks on 20–30M capacity are a Bloomberg report (rumour). |
| IDC: 2.25M display-less glasses in Q1 2026 (+167%); 13.6M smart glasses and $5.1B in 2026; ASP $376→$229; Meta 69–84% (IDC vs Counterpoint) | Corrected | [IDC, 15 Jun 2026](https://www.idc.com/resource-center/blog/smart-glasses-surge-the-xr-market-is-rewriting-its-own-rules/); [IDC, 16 Sep 2026](https://www.idc.com/resource-center/blog/smart-glasses-growth-cools-to-35-as-meta-doubles-down-on-distribution/) | Jun–Sep 2026 / 2026-12-16 | The 13.6M and $5.1B cover display-less glasses only. Q2 2026 growth cooled to 35.3% (from 130.2%). IDC puts Meta at 69.2% (Q1) and 68.7% (Q2); the Counterpoint figure was not checked. |
| Humane: ~10K shipped vs 100K target, >$1M returns, ~7K still with customers (The Verge, Aug 2024) | Unverifiable | [Engadget summarizing The Verge](https://www.engadget.com/ai/people-are-returning-humane-ai-pins-faster-than-the-company-can-sell-them-191523105.html) | 7 Aug 2024 / 2026-12-16 | The Verge could not be fetched. Figures are consistent across secondary coverage. Humane disputed them. |
| HP bought Humane assets for $116M (18 Feb 2025); servers off 28 Feb 2025 | Verified | [HP press release](https://hp.com/us-en/newsroom/press-releases/2025/hp-accelerates-ai-software-investments-to-transform-the-future-of-work.html); [TechCrunch](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m) | 18 Feb 2025 / 2026-12-16 | HP bought the platform, patents and staff; the pin business was wound down. |
| Rabbit r1 ~5,000 daily users of ~100K sold (Sep 2024); pivot to OS3 software (Sep 2026) | Verified | [9to5Google (founder statement)](https://9to5google.com/2024/09/26/rabbit-5000-people-use-the-r1-daily/); [Help Net Security](https://www.helpnetsecurity.com/2026/09/23/rabbit-os3-ai-agent-now-available/) | Sep 2024; 23 Sep 2026 / 2026-12-16 | Daily-user figure is founder-stated and old. Reports that r1 production stopped are unconfirmed. |
| Meta acquired Limitless (5 Dec 2025) and halted sales; Amazon bought Bee, a "pendant" (Jul 2025) | Corrected | [TechCrunch (Limitless)](https://www.techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/); [TechCrunch (Bee)](https://techcrunch.com/2025/07/22/amazon-acquires-bee-the-ai-wearable-that-records-everything-you-say/) | Jul and Dec 2025 / 2026-12-16 | Both deals are confirmed. Bee is a ~$50 wristband, not a pendant. Terms undisclosed. |
| Meta Ray-Ban Display $799; international rollout paused 6 Jan 2026 | Verified, now superseded | [TechCrunch](https://techcrunch.com/?p=3080212); [Engadget, Connect 2026](https://engadget.com/2267230/everything-announced-at-meta-connect-2026) | 6 Jan and 23 Sep 2026 / 2026-12-16 | Launched in the UK, Canada, France, Italy and Germany from Sep–Oct 2026. |
| Google/Samsung Intelligent Eyewear on sale 10 Dec 2026, from $395 (Warby Parker) and $449–489 (Gentle Monster), no display | Verified | [9to5Google](https://9to5google.com/2026/11/12/google-intelligent-eyewear-glasses/); [Road to VR](https://roadtovr.com/android-xr-warby-parker-gentle-monster-release-date-price/) | 12 Nov 2026 / 2026-12-16 | US and Korea only. No sales data yet. |
| OpenAI bought io for ~$6.4–6.5B in stock (May 2025) | Verified | [TechCrunch](https://techcrunch.com/2025/05/21/jony-ive-to-lead-openais-design-work-following-6-5b-acquisition-of-his-company); [Bloomberg (close)](https://www.bloomberg.com/news/articles/2025-07-09/openai-closes-6-5-billion-deal-to-buy-jony-ive-s-device-startup) | May–Jul 2025 / 2026-12-16 | Value includes OpenAI's prior stake. |
| OpenAI device: no unveil in 2026; design frozen by Jul 2026; Apple suing over trade secrets; screenless "Dots" device | Verified (form factor is rumour) | [Fortune](https://fortune.com/2026/12/11/openai-will-not-reveal-hardware-device-in-2026-as-planned-ceo-sam-altman-says-leaks-could-start-to-happen/); [TechCrunch on Apple suit](https://techcrunch.com/2026/07/10/apple-sues-openai-over-alleged-trade-secret-theft/) | 10 Jul and 11 Dec 2026 / 2026-12-16 | OpenAI confirmed the delay. Form factor and "Pro users first" come from Bloomberg and anonymous sources. |
| Gemini powers Siri (deal announced Jan 2026); Apple pays ~$1B a year | Verified (deal); price unverifiable | [Google–Apple joint statement](https://blog.google/company-news/inside-google/company-announcements/joint-statement-google-apple/) | 12 Jan 2026 / 2026-12-16 | Terms undisclosed. The $1B is a Bloomberg estimate the original stated as fact. |
| Personalized Siri slipped from iOS 26.4; not confirmed shipped by Dec 2026 | Corrected | [Apple Newsroom](https://www.apple.com/newsroom/2026/09/major-updates-for-apples-software-platforms-are-now-available/); [MacStories review](https://www.macstories.net/stories/ios-and-ipados-27-review/6/) | 14 Sep 2026 / 2026-12-16 | Siri AI shipped with iOS 27 on 14 Sep 2026 as an English beta, with daily usage limits. It is not initially available in the EU. |
| MCP donated to the Linux Foundation's Agentic AI Foundation on 9 Dec 2025; 97M+ monthly SDK downloads | Verified | [Anthropic](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) | 9 Dec 2025 / 2026-12-16 | Original was secondary only. |
| MCP Registry listed 64,935 servers (15 Nov 2026), up from ~2,000 | Unverifiable (exact figure) | [Stingrai registry census](https://www.stingrai.io/blog/mcp-server-registry-census-2026) | 9 Dec 2026 / 2026-12-16 | No official count exists. A full read of the registry API found 86,956 server names on 9 Dec 2026, so the order of magnitude holds. 25,345 were added in Nov 2026 alone. |
| OSWorld human baseline 72.36%; Agent S passed it with 72.6% (Dec 2025) | Verified | [OSWorld](https://os-world.github.io/); [Agent S3 paper](https://arxiv.org/pdf/2510.02250v2) | Dec 2025 / 2026-12-16 | Vendor-reported. 0.24-point margin, using best-of-N runs. |
| OSWorld-Verified top entry 90.19% (Jul 2026) | Unverifiable | [Yutori tracker](https://yutori.com/leaderboards/osworld-verified.md) | Aug 2026 / 2026-12-16 | The official leaderboard did not load. Trackers disagree (86–90%). |
| OSWorld 2.0 best full completion 20.6% (authors) vs 44% (tracker), "sources conflict"; cited arXiv 2607.26041 | Corrected | [OSWorld 2.0 paper, arXiv 2606.29537](https://arxiv.org/abs/2606.29537); [Snorkel leaderboard](https://snorkel.ai/leaderboard/os-world-2-0/) | 28 Jun 2026 and later / 2026-12-16 | There is no conflict. 20.6% was the best score at launch (Claude Opus 4.8). 44.33% is a later entry (Claude Opus 5). The original cited a different paper (Desktop-Delta Bench). |
| EDPB Statement 1/2026 (13 Oct 2026): recording indicators on by default and hard to disable; non-binding | Verified | [EDPB statement (PDF)](https://www.edpb.europa.eu/system/files/2026-11/20261013_edpb_012026_statement_smart-glasses_en.pdf) | 13 Oct 2026 / 2026-12-16 | — |
| Dutch DPA found recording lights easy to manipulate (Nov 2026); Hans Anders suspended sales (Oct 2026); Amsterdam ruling due by 24 Dec 2026 | Corrected | [PPC Land](https://ppc.land/meta-faces-dutch-sales-ban-if-it-says-camera-glasses-cant-meet-privacy-law/); [NL Times](https://nltimes.nl/2026/10/15/dutch-consumers-org-also-sues-meta-ai-glasses-hearing-set-november-26) | Sep–Nov 2026 / 2026-12-16 | The light-covering test was by Consumentenbond (Sep 2026). The DPA (19 Nov 2026) tested six models and advised against buying them. Hans Anders suspension is reported only by Dutch trade press. No ruling as of 16 Dec. |
| Germany's vzbv sued (Meta) on 24 Nov 2026 | Corrected | [vzbv press release](https://www.vzbv.de/pressemitteilungen/smart-glasses-verbraucherzentrale-verklagt-meta-und-ray-ban) | 24 Nov 2026 / 2026-12-16 | The suit was filed against Ray-Ban (Luxottica) at the Berlin Kammergericht. Action against Meta was decided, but a filing is not confirmed. |
| Norway said it would propose a temporary ban in some public places (Oct 2026) | Unverifiable | — | — / 2026-12-16 | Not found in sources opened (search budget ran out). |
| About 11 US states require all-party consent, plus split states | Verified | [RCFP](https://reporterscommittee.org/introduction-to-reporters-recording-guide) | Undated / 2026-12-16 | Missouri and Oregon (in person) and Connecticut and Nevada (phone) are split; Hawaii and Maine cover private places. |
| Dynamics 365 Field Service $105/user/month including Copilot; $50 contractor licence | Verified | [Microsoft pricing](https://www.microsoft.com/en-us/dynamics-365/products/field-service/pricing) | 2026 / 2026-12-16 | Copilot not included in the contractor licence. |
| DHL: ~1,500 vision-picking users at 25 sites, +15% productivity | Verified (vendor-reported) | [TeamViewer DHL story](https://www.teamviewer.com/ams/success-stories/dhl/) | Undated (deployed 2017) / 2026-12-16 | US sites. Pre-LLM deployment; method not stated. |
| Vuzix ~$1M of Q4 2025 warehouse follow-on orders | Verified | [Vuzix IR](https://ir.vuzix.com/news-events/press-releases/detail/2156/vuzix-4q25-shipments-of-ai-powered-smart-glasses-to) | 28 Nov 2025 / 2026-12-16 | Use is remote-expert equipment maintenance in fulfilment centres, not picking. Customer unnamed. |
| Heidi raised $340M (Sep 2026) at a $900M valuation | Corrected | [SiliconANGLE](https://siliconangle.com/2026/09/22/heidi-health-nabs-340m-to-deepen-adoption-of-ai-agents-within-health-systems-globally/); [MobiHealthNews](https://www.mobihealthnews.com/news/heidi-health-garnered-340m-reaches-900m-valuation) | 22 Sep 2026 / 2026-12-16 | $100M Series C equity (at a reported $900M valuation) plus $240M growth financing from General Catalyst. |

**Totals:** 27 verified, 9 corrected, 6 unverifiable, 0 contradicted (42 claims).

## Question
Should a startup build new ways for people to use AI, either interfaces beyond chat or new AI devices? If so, which buyer and problem should it start with? This report tests three hypotheses:
1. Chat is the wrong interface for most work.
2. Screens (phones and laptops) are the wrong form factor for AI that is always available and aware of context.
3. Software isn't agent-ready, and that caps what any new interface or device can do.

Out of scope: tools for supervising agents, apps generated per user and overlays on existing apps (another space), and the speech-technology stack (another space).

Terms used:
- **ARR** is annual recurring revenue.
- A **system of record** is the software a business treats as the official record, such as an electronic health record (EHR) or field-service management (FSM) software.
- **MCP** (Model Context Protocol) is an open standard that lets AI agents call tools and data sources.
- **OSWorld** is a benchmark that measures how often an AI agent completes tasks on a real computer.

## Findings

### 1. Is chat the wrong interface?

**Usage is huge and still growing.**
- ChatGPT had 900M weekly users in Feb 2026 and 1.2B in Sep 2026 (OpenAI).
- It had more than 50M consumer subscribers in Feb 2026. That means roughly 5–6% of weekly users pay (my arithmetic).
- The Gemini app had 950M monthly users in Jul 2026 and passed 1B in Oct 2026 (Alphabet).
- In a Feb 2026 Pew survey, 49% of US adults said they use AI chatbots and 24% use them daily. So about half of US adults still do not use chatbots at all.

**Retention is split (new evidence).** Apptopia's US mobile-app panel (May 2026) shows:
- High-frequency users are 8.5% of the base, and about 68% of them stay high-frequency the next month.
- Low-frequency users churn at about 50% a month.
- 40.3% of the panel never use AI apps.
- ChatGPT's share of US chatbot daily users fell from 45.3% to 38.1% between Jan and Apr 2026, while Claude rose to 13.1%.

Apptopia does not publish its method, so treat these as indicative. My reading (opinion): chat retains a heavy minority strongly and holds casual users poorly.

**What people use chat for.** OpenAI's study covers consumer plans only, with data to mid-2025:
- 49% of messages are asking, 40% doing and 11% expressing.
- About 70% are not about work.
- About three-quarters fall into practical guidance, seeking information or writing.

This still supports the original's point that chat works well as an advisor. It is a poor container when the output has to land in another system.

**Where chat fails.**
- **Capture.** People pay to avoid typing up context. Plaud's paid plans are the evidence (below).
- **Discoverability.** An Amazon executive said Alexa+ users keep using it as they learn what it can do.
- **Long multi-step work.** The original cited OSWorld 2.0 as evidence here. That benchmark measures computer-use agents, not chat as an interface, so it belongs under agent reliability (§4).

**Measured use of interfaces other than chat (verified figures):**

| Pattern | Measured usage (dated) | Note |
| --- | --- | --- |
| AI inside work tools | GitHub Copilot 50M users. Microsoft 365 Copilot >30M paid seats, with weekly engagement Microsoft compares to Outlook and Teams (29 Jul 2026). Cursor ~$3B annualized revenue in late Apr 2026 (press). | Strongest evidence that task-shaped interfaces make money. Microsoft's figures are company-stated. |
| AI inside search | Google AI Mode passed 1B monthly users (Jul 2026). One in five AI Mode searches use voice, images or documents. Visual searches exceed 50B a month (Oct 2026). | Conversational, but embedded in an existing product. Multimodal input is growing inside the phone. |
| Capture → clinical record | US scribing spend $950M in 2026 (Menlo). Abridge live at 300+ health systems. Microsoft on pace for 100M+ automated patient encounters in 2026. | Spend is real; the startup share is shrinking (§2). |
| Capture → personal record | Plaud: >$100M subscription ARR; 2M+ devices or users; nearly half of device owners upgrade (Jun 2026). | Company-reported. |
| Voice assistant rebuilt on LLMs | Alexa+: "tens of millions" of users and 2–3× more conversations (Feb 2026). "Hundreds of millions" use new Alexa experiences, including shopping (Jul 2026). | No paid-subscriber count. |
| Smart glasses | 7M+ Meta/EssilorLuxottica units sold in 2025. | Sales into retail, not usage. |
| Generated UI and canvases | No public usage data found. OpenAI's in-ChatGPT app platform is now called "plugins" (DevDay 2026). | Still demo-stage evidence. |

### 2. Interaction patterns beyond chat
| Pattern | Adoption evidence | Who builds it | What's unsolved |
| --- | --- | --- | --- |
| AI inside existing tools | As above. Dynamics 365 Field Service includes Copilot at $105/user/month. | Microsoft/GitHub, Anysphere (Cursor), Anthropic, every SaaS incumbent | The incumbent owns the tool, so a startup needs a new workflow surface or a neglected vertical. |
| Ambient capture | Abridge's Mayo study: 0.95 min saved per note (−18.6%). JAMA multisite study (8,581 clinicians): about 16 fewer documentation minutes per 8 scheduled hours and $167 more revenue per clinician per month. voize nursing study: −14.8 min per morning shift (−27%). | Abridge, Microsoft Dragon Copilot, Epic Art, Heidi, Knowtex, Ambience, voize, Plaud | Time savings are modest. Scribing is commoditizing: Menlo reports that every major EHR now has a built-in scribe (2026). Startups are moving to prior authorization, coding and "supervised action" (Abridge, Heidi). |
| Real-time voice and multimodal | Siri AI shipped as an English beta (14 Sep 2026) with daily limits. Alexa+ expanded to Germany, Austria, France and Brazil (Jul 2026). AI Mode multimodal share is one in five. | Apple, Google, Amazon, OpenAI, Meta | Latency, noisy places, and access that varies by region (Siri AI is not initially in the EU). |
| Memory and personal context | MacStories found Siri AI's personal context inconsistent, with delays in indexing (Sep 2026). | Platforms | Trust. The data sits with platforms. |
| Generated UI and canvases | No usage data. | OpenAI, Anthropic, Google | Adoption is unproven. |

### 3. New devices

**Device outcomes:**

| Device | Outcome (dated, verified unless noted) | Why |
| --- | --- | --- |
| Humane AI Pin ($699 + subscription) | HP bought the platform, patents and staff for $116M (18 Feb 2025); the pin was shut down. The ~10K units shipped figure is unverifiable. | Tried to replace the phone; heat, latency; few services it could act in |
| Rabbit r1 ($199) | Founder said ~5,000 daily users in Sep 2024. Relaunched as OS3, a cloud agent that drives the user's own computers (Sep 2026). | Could act in few services. The pivot sidesteps missing APIs by operating logged-in desktops. |
| Limitless Pendant | Bought by Meta on 5 Dec 2025; sales stopped. | Absorbed by a platform |
| Bee (wristband, ~$50) | Amazon acquisition announced 22 Jul 2025. | Absorbed by a platform |
| Plaud Note / NotePin | >$100M subscription ARR; 2M+ devices or users (Jun 2026). Now adds a desktop app, Teams and MCP integrations. | One job; attaches to the phone; professional buyers; subscription revenue |
| Ray-Ban / Oakley Meta | 7M+ sold in 2025. Gen 3 from $449 (camera); camera-free Audio from $349 (Sep 2026). | Eyewear first; optical retail |
| Meta Ray-Ban Display ($799) | Waitlists in early 2026; now sold in 6 countries (Oct 2026). No unit figures. | — |
| Google/Samsung Intelligent Eyewear | On sale 10 Dec 2026 from $395. No display; Gemini; redacts bystander faces before processing; 9 h battery. | Too new for sales data |
| Snap Specs ($2,195, standalone AR) | Pre-orders opened Jun 2026. Shipping reportedly from 3 Dec 2026 (single source). | Tests whether a standalone device can sell |
| Amazon delivery-driver glasses (internal) | 300+ delivery partners have used them. 5,000 units planned in 2026 and 20,000+ by end-2027. Still images only; faces and plates blurred; compute in a vest. | Hands-busy work with a clear job |
| Meta Muse Charm (pocket device) | Announced Sep 2026; no price or date. | A platform entering the pocket AI-device category |

**Smart-glasses market (corrected):**
- IDC counted about 2.25M display-less glasses in Q1 2026, up 167%. It forecasts 13.6M display-less units and $5.1B for 2026, with the average price falling from about $376 to about $229 by 2030.
- Growth then cooled. Shipments of all XR headsets and glasses rose 35.3% year on year in Q2 2026, down from 130.2% in Q1. IDC forecasts 26.3% unit growth for 2026.
- Meta held 68.7% share in Q2 2026. RayNeo, Alibaba, XREAL and Xiaomi each held 2–4%.
- Meta's Reality Labs revenue was $443M in Q3 2026 (−6%), as Quest headset sales fell. Meta's CFO said AI-glasses revenue kept growing strongly (as reported by Road to VR).
- The evidence is still sales, not daily use.

**What the big platforms are doing.** "Announced" means confirmed or shipping. "Reported" means rumour or anonymous sourcing.

| Company | Announced | Reported only (rumour) |
| --- | --- | --- |
| Meta | Ray-Ban/Oakley Meta; Display in 6 countries; camera-free Audio ($349); Meta-branded frames ($249); Muse Charm; VR Glasses ($1,300, spring 2027); Wearables Device Access Toolkit 1.0 opens camera, mic and audio to approved third-party apps (from 30 Sep 2026); Limitless acquisition | Production capacity of 20–30M units (Bloomberg) |
| Google + Samsung | Intelligent Eyewear (Dec 2026); Gemini built into Apple's next foundation models and Siri (Jan 2026); Samsung Galaxy XR headset (Oct 2025) | Display glasses later |
| Apple | Siri AI beta in iOS 27 (14 Sep 2026), built on App Intents; trade-secret suit against OpenAI (Jul 2026) | Glasses unveiled at WWDC in Jun 2027 and shipped late 2027 (Gurman, Bloomberg); ~$1B a year to Google |
| Amazon | Alexa+ (US, Feb 2026; four more countries by Jul 2026); Alexa for Shopping; Bee; delivery-driver glasses | Consumer display glasses ("Jayhawk", The Information and Reuters); not announced |
| OpenAI | io acquisition (~$6.5B, 2025); no device unveil in 2026 (confirmed to Fortune); "Dots" always-on agents (DevDay 2026) | Screenless, speaker-like device built around Dots, released to Pro users first (Bloomberg and anonymous sources) |

**Does the phone absorb these features?** Mostly yes:
- Siri AI and the 1B-user Gemini app put assistants into the phone OS.
- Google's glasses need a recent Pixel, Galaxy or iPhone.
- Plaud attaches to the phone.

There are two live exceptions. Snap is testing a standalone device, and Amazon's own work glasses run on a vest-worn computer, not a phone. Sales data cannot yet tell us whether either works.

**The smart-speaker lesson still holds.** Alexa+ makes money indirectly, through Prime and shopping. Amazon's "25% higher Prime sign-up" and "40% more per order" figures are correlations, and they refer to two different products (see the validation log).

### 4. Is "software isn't agent-ready" the hidden blocker?

**Technical readiness is improving fast.**
- MCP moved to the Linux Foundation in Dec 2025, with 97M+ monthly SDK downloads at the time.
- The official MCP Registry held 86,956 server names on 9 Dec 2026, and 70% of active servers offer a remote endpoint. But 25,345 entries were added in Nov 2026 alone, so the count measures publishing, not useful coverage.
- Microsoft exposes more than 650,000 MCP actions in Dynamics 365 and reports nearly 40M agents registered in Agent 365 (Jul 2026).
- Apple's Siri AI uses App Intents. Reviewers say apps that have not adopted modern App Intents miss out.
- Meta's glasses toolkit is now at version 1.0.

**Reliability is improving but still poor on long tasks.**
- On OSWorld, the human baseline is 72.36%. Simular's agent reported 72.6% in Dec 2025, using best-of-N runs.
- Trackers report OSWorld-Verified scores of 86–90%. These are unverified.
- On OSWorld 2.0 (108 workflows; median human time about 1.6 hours), the best full completion was 20.6% at launch in Jun 2026. A later entry on the leaderboard reached 44.33%.
- The OSWorld 2.0 authors say agents lose track of constraints, miss information that arrives mid-task, and guess rather than ask.

**Permission is now the binding limit for consumer tasks (new evidence).**
- **Amazon v. Perplexity.** Amazon sued Perplexity in Nov 2025 over Comet's shopping agent. It won a preliminary injunction in Mar 2026, which an appeals court reversed in Aug 2026. In Nov 2026 a judge let Amazon's computer-access claim over Comet for iOS proceed. Perplexity switched off Comet's agent features on iOS. These come from news reports; the orders themselves were not opened.
- **Agent checkout.** OpenAI scaled back Instant Checkout in Mar 2026. One report said fewer than 30 Shopify merchants went live. This is secondary reporting only.
- **Owners build their own agents.** Amazon blocks outside agents while building its own (Alexa for Shopping). Microsoft opens Dynamics to agents under its own identity and audit controls.

**What would have to be true for an interface without a screen to complete real tasks?** The original's four conditions still hold:
1. The services expose callable actions.
2. Tasks are short or easy to check.
3. Confirmation is cheap.
4. Errors can be reversed.

A fifth condition is needed: the service owner must allow third-party agents, or the agent must operate the user's own logged-in device and accept the legal risk.

**Verdict:** Technical readiness no longer caps enterprise systems of record whose owners invite agents. Consumer services remain gated by their owners' incentives. The successful categories (scribes, recorders, glasses) still mostly produce artifacts rather than take actions.

### 5. Constraints
- **Privacy and social acceptance in Europe:**
  - The EDPB's non-binding Statement 1/2026 (13 Oct 2026) says recording indicators should be on by default and "impossible or difficult to disable". It says consent is hard to obtain from bystanders, and that functions such as AI training should be off by default.
  - In the Netherlands, Consumentenbond asked an Amsterdam court to force changes or ban sales. The hearing was on 26 Nov 2026 and a ruling is due by 24 Dec 2026.
  - The Dutch data protection authority tested six models and advised against buying them (19 Nov 2026). Consumentenbond's own test showed the recording light can be covered without the glasses noticing.
  - Hans Anders suspended sales (Oct 2026; trade press). The Dutch government rejected a general ban (Sep 2026; reported).
  - In Germany, vzbv sued Ray-Ban at the Berlin Kammergericht and has decided to act against Meta (24 Nov 2026).
- **Platforms are responding themselves (new):**
  - Meta launched a camera-free model.
  - Google redacts bystander faces before Gemini processes images.
  - Amazon's driver glasses take only still images and blur faces and licence plates.
  - Meta's toolkit review requires apps to respect bystanders.
  - IDC flags weak notice and consent as a growing concern.
- **US recording law:** The RCFP lists 11 all-party-consent states, plus split rules in Missouri, Oregon, Connecticut, Nevada, Hawaii and Maine.
- **Battery and form factor:**
  - Google's eyewear lasts 9 hours, plus 7 recharges from its case.
  - Ray-Ban Meta Gen 3 lasts 9 hours, and the camera-free Audio model 12 hours.
  - Amazon puts the battery and compute for its driver glasses in a vest.
  - The original's figure of about 6 hours for Ray-Ban Display came from a review aggregator and was not re-verified.
- **Inference cost:**
  - Plaud includes 300 free minutes, then charges for plans.
  - Siri AI has daily limits, and Apple says expanded access will cost a fee later.
  - OpenAI's consumer lead said Dots need a lot of compute.
  - Recurring revenue is needed to cover cloud inference.
- **Hardware economics:**
  - IDC expects prices to fall and says smaller vendors may need subscriptions or advertising.
  - Meta now sells $249 frames under its own brand.
  - Optical retail (EssilorLuxottica, Warby Parker) remains a distribution moat.

### 6. Market map and buyers
**Software:**
- **Coding:** Copilot, Cursor, Claude Code.
- **Clinical:**
  - Abridge: $5.3B valuation, ~$830M raised.
  - Microsoft Dragon Copilot and Epic Art.
  - Heidi: $100M Series C plus $240M growth financing.
  - Knowtex and Abridge won the VA's $776M ambient-scribe contract (per Menlo).
  - Ambience and Suki.
- **Nursing:** voize.
- **Frontline:** TeamViewer Frontline; Dynamics 365 Field Service.
- **Personal capture:** Plaud, plus rivals named by TechCrunch: Anker, Viaim, Vibe and Pocket.
- **Agent protocols:** MCP under the Linux Foundation.

**Hardware:**
- Meta/EssilorLuxottica, Google/Samsung with Warby Parker and Gentle Monster, Snap, RayNeo, XREAL, Alibaba, Xiaomi.
- Vuzix and RealWear for enterprise. RealWear's figures were not re-verified.
- Amazon (internal use).
- **Exits since 2023:** Humane to HP ($116M), Limitless to Meta, Bee to Amazon, io to OpenAI (~$6.5B). Rabbit pivoted to software.

**Comparing payers.** Reachable market = buyers × plausible annual spend. All figures are my estimates. Buyer counts are unsourced assumptions.

| Payer | Evidence they pay | Reachable-market estimate | Cross-check and assumptions |
| --- | --- | --- | --- |
| Consumers buying a new AI device | Weak. Humane and Rabbit failed; platforms own glasses | Not addressable for a startup device | Meta 68.7% share; Apple, Amazon and OpenAI arriving 2027 |
| Professionals recording in-person meetings | Proven (Plaud) | 5–15M professionals in the US and EU × $50–300 a year ≈ $0.25–4.5B | Plaud realizes about $50 of subscription ARR per user ($100M / 2M, my arithmetic). Its whole global business is the realized benchmark. |
| Physicians | Proven, but incumbents are winning | US scribing was $950M in 2026, of which incumbents held 46% | Not a startup entry point now |
| Nurses in long-term, home and post-acute care | Emerging (vendor-authored study) | 1–3M US documenters × $150–600 a year ≈ $0.15–1.8B | Upper end exceeds all US scribing spend in 2026, so near-term spend is likely far lower |
| Field-service technicians | Long-standing spend on field-service software and remote assist | 1–3M technicians in the US and EU × $300–900 a year ≈ $0.3–2.7B | Priced below Dynamics 365's $1,260 a year at list |
| Logistics drivers and pickers | Amazon deploying its own glasses; vendor case studies (DHL +15%) | Unknown; needs counts of non-Amazon delivery drivers and pickers | Hardware cost per worker is the key unknown |
| Wearable makers needing a consent SDK | Weak now | Small. Vendors other than Meta held about 31% of XR glasses and headset shipments in Q2 2026 (IDC), and part of that belongs to platform partners such as Google's | Platforms are shipping privacy features natively |

**Horizontal or vertical?** Still vertical. But incumbents capture the verticals where they own the system of record: Menlo argues that AI does not weaken the pull of incumbent systems of record. So pick a vertical whose system-of-record vendors are slow to ship their own AI but open to integrations. Which verticals those are must be tested; it is not yet known.

### Weak steps in the original's reasoning
1. It used OSWorld 2.0, a computer-use agent benchmark, as evidence that chat is a poor interface for multi-step work.
2. It treated MCP server counts as evidence of agent-readiness. It ignored bulk publishing and, more importantly, whether service owners permit agents.
3. "Every winning device is a phone accessory" rests on sales, with no retention data for glasses. Two counter-tests are now under way (Snap Specs; Amazon's vest-computer glasses).
4. It read Amazon's Prime and spending lifts as Alexa+ effects. They are correlations, and one belongs to a different product.
5. It called the clinical segment "paying, measured" without noting that incumbents were taking most new spend.
6. Its market estimates used unsourced buyer counts and prices above what Plaud actually earns per user. One upper bound exceeded the entire 2026 US scribing market.
7. Its consent-SDK opportunity assumed platforms would not ship privacy features. Google, Amazon and Meta now have.

## Hypothesis verdicts
1. **"Chat is the wrong interface for most work": partly confirmed (unchanged).**
   - Against:
     - Chat keeps growing (1.2B weekly ChatGPT users; Gemini app 1B+ monthly).
     - Heavy users are sticky.
     - Search is becoming conversational (AI Mode 1B+ monthly users).
   - For:
     - The products earning the most outside chat sit inside work tools (Copilot 50M users; 30M+ paid Microsoft 365 Copilot seats; Cursor ~$3B) or capture context without prompts (Plaud, scribes).
     - About half of US adults do not use chatbots.
     - Light users churn at about 50% a month.
   - Refinement: chat is a good default for asking. It is the wrong container for work whose output belongs in another system. The future is chat embedded in tools, not chat replaced.
2. **"Screens are the limit": mostly rejected as stated (unchanged).**
   - The phone keeps absorbing assistants (Siri AI, Gemini).
   - Glasses sell as eyewear that pairs with a phone.
   - Standalone devices failed, or have no sales data yet.
   - Glasses growth slowed in Q2 2026, and European legal pressure is rising.
   - Screens are a real limit only in hands-busy work. There, Amazon's own driver-glasses rollout is the strongest new evidence. That is a vertical niche, and platforms are building for it too.
3. **"Software isn't agent-ready": partly confirmed, reframed (changed).**
   - The original said this was not the blocker. Technical readiness is indeed improving fast: MCP registry growth, 650K+ MCP actions in Dynamics 365, Siri AI on App Intents, and long-task scores roughly doubling within months (20.6% to 44.3%).
   - The tighter limit is permission and incentive:
     - Amazon is litigating against a third-party shopping agent.
     - Consumer agent checkout stalled.
     - Siri AI's reach depends on developers adopting App Intents.
   - Revised statement: software is becoming agent-ready for agents its owner controls or invites. That caps independent consumer interfaces and devices more than enterprise write-back.

## Assessment
| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Potential | Medium overall (unchanged). By segment: medium for field-service and logistics frontline software; medium-low for long-term-care nursing; low for physician documentation, a new consumer device, and a bystander-privacy SDK. The original's "high" sub-rating is removed. | Proven payers exist: Plaud >$100M subscription ARR; $950M of US scribing; Microsoft's Field Service at $105/user/month with Copilot; Amazon investing in driver glasses. But incumbents took 68% of new scribing dollars, platforms ship privacy natively, and no target segment has a measured cost of the problem yet. | Medium. Usage and sales figures are now mostly primary-verified. Buyer-level costs are still unknown. |
| Entry difficulty | High for hardware (unchanged). Medium-high for vertical software (raised from medium). | Hardware: Meta holds 68.7% share, and Google/Samsung, Snap, Apple (2027), OpenAI (2027) and Amazon are entering against falling prices. Software: healthcare procurement now takes 10–11 months versus 5–7 (Menlo); Microsoft bundles Copilot and exposes MCP in Dynamics; Meta reviews third-party glasses apps. Field service and long-term care look less captured, but this is untested. | Medium |
| Founder fit | Unknown | Not assessed: no founder information provided | — |

## Buyer/problem opportunities
Order reflects current evidence strength, not a score. Costs marked "unmeasured" must come from interviews.

| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
| --- | --- | --- | --- | --- |
| **For** service managers at mid-market equipment-service companies and OEM service arms, **when** a technician diagnoses and closes a job on site | Looking up manuals and asset history, calling senior techs and writing the job report afterwards **cause** repeat visits and unbilled time (cost per repeat visit unmeasured). **Today they use** phones and PDF manuals, calls, and manual entry into FSM software (Dynamics 365 Field Service at $105/user/month includes Copilot). | A phone-first voice and camera assistant that also runs on Meta glasses (toolkit 1.0) and Android XR. It retrieves manuals and history, drafts the work order and parts list for the technician to approve, and writes them to the FSM system via API or MCP. | Meta opened glasses cameras to approved apps (Sep 2026). Glasses cost $249–449. FSM vendors are exposing agent actions. Short, checkable tasks are within agent reliability. | Microsoft or FSM vendors bundling the same feature (Dynamics already does). Employers rejecting consumer glasses. Proving fewer repeat visits. |
| **For** operations leaders at regional parcel carriers, delivery contractors outside Amazon's network, and third-party warehouses, **when** drivers or pickers find items and record proof of delivery (new) | Handheld scanning and navigation keep hands busy at every stop or pick (cost per stop unmeasured; DHL reports +15% productivity from vision picking, vendor-reported). **Today they use** handheld scanners and phones, or vendor vision-picking kits (TeamViewer Frontline, Vuzix). | Software on commodity glasses: find the package, confirm the scan, capture proof of delivery with on-device blurring, connected to the carrier's or warehouse's system. | Amazon is rolling out its own driver glasses (5,000 in 2026, 20,000+ by end-2027), showing that a sophisticated operator sees value. Cheaper glasses and third-party camera access. | Battery and ruggedness (Amazon uses a vest computer). Hardware cost per worker. Worker-privacy and union objections. Vendors already serving warehouses. |
| **For** directors of nursing in US long-term, home and post-acute care, **when** nurses and aides document care during a shift | Charting time takes nurses away from residents. A vendor-authored German study measured 14.8 fewer documentation minutes per morning shift (−27%) with voice entry; the US cost is unmeasured. **Today they use** typing at stations and end-of-shift charting in long-term-care EHRs. | A voice documentation assistant that writes structured entries into long-term-care and home-health EHRs, phone-first. | Physician scribing proved the model. Scribing for physicians is now incumbent-led (Menlo), and long-term care may be less served (opinion, untested). | EHR vendors, Microsoft or Abridge extending to nursing (Abridge already works on hospital nursing workflows with Artisight). Thin facility budgets. 10–11-month procurement. Resident consent. |
| **For** compliance leads at firms whose advisers or sales staff hold in-person client meetings, **when** those meetings must be recorded in the CRM and compliance archive (downgraded) | Notes typed up afterwards or skipped **cause** incomplete CRM records and compliance exposure (unmeasured). **Today they use** Plaud or Otter-style recorders plus manual CRM entry. | A consent-aware capture app that drafts CRM and archive entries, with an approval step. | People already pay for capture, and capture is commoditizing. | Plaud is moving here itself (Teams, MCP integrations, desktop app). Several hardware rivals. State consent laws. Compliance approval. |
| **For** product teams at camera or microphone wearable makers outside the big platforms, **when** shipping in the EU and in all-party-consent states (downgraded to weak) | Regulators want obvious, hard-to-disable indicators and limits on bystander data. Non-compliance risks sales bans and lost retailers (Hans Anders). The cost is legal and withdrawal risk, unmeasured. **Today they** build it in-house. | An on-device redaction, consent-logic and audit-log SDK. | EDPB statement; Dutch and German cases. | Already partly realized: Google, Amazon and Meta ship redaction, blurring or camera-free models. The remaining buyers are vendors other than Meta, Google and Amazon, a minority of a market in which Meta alone held 68.7% of shipments (IDC, Q2 2026). |

## Evidence
All links checked 2026-12-16. Company figures are self-reported unless noted.

| Claim | Source (link) | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| ChatGPT 900M weekly users; >50M consumer subscribers | [TechCrunch](https://techcrunch.com/2026/02/27/chatgpt-reaches-900m-weekly-active-users) | 27 Feb 2026 / 2026-12-16 | News report of a company statement |
| ChatGPT 1.2B weekly users | [OpenAI DevDay 2026 recap](https://openai.com/index/devday-2026-recap/) | 29 Sep 2026 / 2026-12-16 | Company statement |
| OpenAI's in-ChatGPT platform called "plugins"; Dots described as always-on agents | [OpenAI DevDay 2026 recap](https://openai.com/index/devday-2026-recap/) | 29 Sep 2026 / 2026-12-16 | Company statement; no usage figures |
| 49% of US adults use chatbots, 24% daily, 44% use ChatGPT; 35% own a smart speaker | [Pew](https://www.pewresearch.org/internet/2026/06/17/americans-and-ai-2026-chatbots-smart-devices-and-views-on-impact/) | Fieldwork 17–23 Feb 2026; published 17 Jun 2026 / 2026-12-16 | Survey, n=5,119, US only |
| ChatGPT message mix: 49% asking, 40% doing, 11% expressing; ~70% non-work; ~75% in three topics | [OpenAI](https://openai.com/index/how-people-are-using-chatgpt/) | 15 Sep 2025 / 2026-12-16 | Classifier study of consumer plans; OpenAI-authored; data to mid-2025 |
| Chatbot retention by frequency tier; ChatGPT US daily-user share 45.3%→38.1%; Claude 13.1% | [Apptopia](https://apptopia.com/en/insights/gen-ai-chatbots-may-2026-apptopia-data-brief-daus-fall-but-high-frequency-usage-is-sticky/) | 5 May 2026 / 2026-12-16 | US mobile panel; method not published |
| Gemini app 950M monthly users; AI Mode 1B+ monthly users | [Alphabet Q2 2026 remarks](https://blog.google/company-news/inside-google/message-ceo/alphabet-earnings-q2-2026/) | 22 Jul 2026 / 2026-12-16 | Company statement |
| Gemini app 1B+ monthly users; 1 in 5 AI Mode searches multimodal; 50B+ visual searches a month | [Alphabet Q3 2026 remarks](https://blog.google/company-news/inside-google/message-ceo/alphabet-earnings-q3-2026/) | 28 Oct 2026 / 2026-12-16 | Company statement |
| GitHub Copilot 50M users; >30M paid Microsoft 365 Copilot seats; 650K+ Dynamics MCP actions; ~40M agents in Agent 365; 100M+ patient encounters on pace for 2026 | [Microsoft FY26 Q4 transcript](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/TranscriptFY26Q4.docx) | 29 Jul 2026 / 2026-12-16 | Earnings call; company statements |
| Cursor ~$2B annualized (Feb 2026), ~$3B (late Apr 2026) | [Bloomberg](https://www.bloomberg.com/news/articles/2026-03-02/cursor-recurring-revenue-doubles-in-three-months-to-2-billion); [eWeek](https://www.eweek.com/news/cursor-is-one-of-the-fastest-growing-software-companies-ever/) | Mar–May 2026 / 2026-12-16 | Press reports from anonymous sources |
| Plaud >$100M subscription ARR, 2M+ devices, nearly half upgrade, 300 free minutes, rivals named | [TechCrunch](https://techcrunch.com/2026/06/16/plaud-says-its-software-business-topped-100m-in-arr-after-shipping-over-2m-ai-notetakers/) | 16 Jun 2026 / 2026-12-16 | Company-reported; unaudited |
| Plaud "2M users"; Teams and MCP integrations | [Plaud](https://www.plaud.ai/blogs/news/plaud-scales-from-1m-to-100m-arr) | Jun 2026 / 2026-12-16 | Company release; no figures for integrations |
| Abridge 300+ health systems, $5.3B, ~$830M raised, $316M extension (Apr 2026), Artisight nursing partnership | [Fortune](https://fortune.com/2026/06/11/abridge-operating-system-medicine-nvidia-eli-lilly-artsight/) | 11 Jun 2026 / 2026-12-16 | Company interview; no revenue disclosed |
| US scribing $600M (2025) → $950M (2026); incumbents 46% share, 68% of new dollars; procurement 10–11 months; VA $776M award to Knowtex and Abridge | [Menlo Ventures](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_healthcare_ai_report-2026-113026.pdf) | 16 Nov 2026 / 2026-12-16 | VC survey and estimates; Menlo invests in some named vendors |
| Abridge saves 0.95 min per note (−18.6%) | [Digital Health (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12657781/) | 26 Nov 2025 / 2026-12-16 | Peer-reviewed observational study, one health system |
| Scribes: ~16 fewer documentation minutes per 8 h; $167.37 per clinician per month; 8,581 clinicians | [EurekAlert](https://www.eurekalert.org/news-releases/1122192); [HIT Consultant](https://hitconsultant.net/2026/04/01/jama-ai-scribe-study-ehr-time-savings-burnout-reality-check/) | 1 Apr 2026 / 2026-12-16 | Peer-reviewed (JAMA); read via coverage |
| voize: −14.8 min documentation per morning shift (−27%), 52 nurses, 14 facilities | [JMIR](https://www.jmir.org/2026/1/e86078/) | 2026 / 2026-12-16 | Single-group pre-post; vendor co-authored; figure from preprint abstract |
| Heidi $100M Series C plus $240M growth financing | [SiliconANGLE](https://siliconangle.com/2026/09/22/heidi-health-nabs-340m-to-deepen-adoption-of-ai-agents-within-health-systems-globally/) | 22 Sep 2026 / 2026-12-16 | News report of company announcement |
| Alexa+ "tens of millions" of users; 2–3× conversations; $19.99 or free with Prime | [CNBC](https://www.cnbc.com/2026/02/04/amazon-alexa-plus-us-releas.html) | 4 Feb 2026 / 2026-12-16 | Executive interview |
| Alexa+ in four more countries; Prime sign-up +25% for Alexa+ triers; +40% per order for Alexa for Shopping users | [Amazon Q2 2026](https://ir.aboutamazon.com/news-release/news-release-details/2026/Amazon-com-Announces-Second-Quarter-Results/) | 30 Jul 2026 / 2026-12-16 | Company results; correlations |
| 350M+ shoppers used Alexa for Shopping over 12 months | [Retail Dive](https://www.retaildive.com/news/amazon-customers-are-embracing-alexa-for-shopping-agentic-ai-adoption/826806/) | 3 Aug 2026 / 2026-12-16 | News report of earnings call |
| 7M+ AI glasses sold in 2025 | [EssilorLuxottica](https://www.essilorluxottica.com/en/newsroom/press-releases/q4-full-year-2025-results); [UploadVR](https://www.uploadvr.com/meta-essilorluxottica-sold-7-million-smart-glasses-in-2025/) | 11 Feb 2026 / 2026-12-16 | Company results; sell-in units |
| IDC Q1 2026 display-less 2.25M (+167%); 2026 forecast 13.6M display-less, $5.1B; price $376→$229 | [IDC](https://www.idc.com/resource-center/blog/smart-glasses-surge-the-xr-market-is-rewriting-its-own-rules/) | 15 Jun 2026 / 2026-12-16 | Analyst estimate and forecast |
| IDC Q2 2026 growth 35.3%; Meta 68.7%; 2026 growth forecast 26.3%; privacy concern | [IDC](https://www.idc.com/resource-center/blog/smart-glasses-growth-cools-to-35-as-meta-doubles-down-on-distribution/) | 16 Sep 2026 / 2026-12-16 | Analyst estimate |
| Reality Labs Q3 2026 revenue $443M (−6%); AI-glasses revenue growing | [Road to VR](https://roadtovr.com/meta-declining-quest-sales-major-breakthroughs/) | Oct 2026 / 2026-12-16 | Secondary report quoting Meta's CFO; Meta filing not opened |
| Connect 2026 products and prices (Gen 3 $449, Audio $349 camera-free, Display markets, Muse Charm) | [Engadget](https://engadget.com/2267230/everything-announced-at-meta-connect-2026); [Meta](https://about.fb.com/newsroom/2026/09/the-biggest-news-from-connect-2026/) | 23–24 Sep 2026 / 2026-12-16 | Company announcement; prices via Engadget |
| Ray-Ban Display international pause | [TechCrunch](https://techcrunch.com/?p=3080212) | 6 Jan 2026 / 2026-12-16 | Company statement; no unit figures |
| Meta Wearables Device Access Toolkit 1.0: camera, mic and audio for approved apps; review; bystander rules | [Meta developer FAQ](https://developers.meta.com/wearables/faq/) | Rollout from 30 Sep 2026 / 2026-12-16 | Official documentation |
| Google/Samsung Intelligent Eyewear: price, date, 9 h battery, face redaction | [9to5Google](https://9to5google.com/2026/11/12/google-intelligent-eyewear-glasses/) | 12 Nov 2026 / 2026-12-16 | News report of launch details |
| Snap Specs $2,195, standalone | [The Next Web](https://thenextweb.com/news/snap-specs-ar-glasses-2195-consumer-launch-augmented-reality) | Jun 2026 / 2026-12-16 | Launch reporting; shipping date from a single source |
| Amazon delivery glasses: 300+ partners, 5,000 units in 2026, 20,000+ by 2027, stills only, blurring | [Amazon](https://www.aboutamazon.com/news/transportation/smart-glasses-amazon-delivery-drivers) | Updated 23 Oct 2026 / 2026-12-16 | Company page |
| Amazon consumer glasses ("Jayhawk") | Reported by The Information and Reuters, via [TechSpot](https://www.techspot.com/news/109420-amazon-plans-smart-glasses-delivery-drivers-2026-consumer.html) | Oct 2025 / 2026-12-16 | Rumour; not announced |
| Humane assets to HP for $116M; pin discontinued | [HP](https://hp.com/us-en/newsroom/press-releases/2025/hp-accelerates-ai-software-investments-to-transform-the-future-of-work.html); [TechCrunch](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m) | 18 Feb 2025 / 2026-12-16 | Company release; news |
| Humane ~10K shipped, returns outpacing sales | [Engadget](https://www.engadget.com/ai/people-are-returning-humane-ai-pins-faster-than-the-company-can-sell-them-191523105.html) | 7 Aug 2024 / 2026-12-16 | Secondary report of leaked internal data; disputed |
| Rabbit ~5,000 daily users | [9to5Google](https://9to5google.com/2024/09/26/rabbit-5000-people-use-the-r1-daily/) | 26 Sep 2024 / 2026-12-16 | Founder statement; old |
| Rabbit OS3 cloud agent operating users' computers | [Help Net Security](https://www.helpnetsecurity.com/2026/09/23/rabbit-os3-ai-agent-now-available/) | 23 Sep 2026 / 2026-12-16 | News report of launch |
| Meta acquired Limitless; sales stopped | [TechCrunch](https://www.techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/) | 5 Dec 2025 / 2026-12-16 | Company announcement |
| Amazon acquiring Bee (~$50 wristband) | [TechCrunch](https://techcrunch.com/2025/07/22/amazon-acquires-bee-the-ai-wearable-that-records-everything-you-say/) | 22 Jul 2025 / 2026-12-16 | Company confirmation; terms undisclosed |
| OpenAI–io deal ~$6.5B | [TechCrunch](https://techcrunch.com/2025/05/21/jony-ive-to-lead-openais-design-work-following-6-5b-acquisition-of-his-company) | 21 May 2025 / 2026-12-16 | Company announcement |
| OpenAI device not unveiled in 2026; form-factor reports; Dots need heavy compute | [Fortune](https://fortune.com/2026/12/11/openai-will-not-reveal-hardware-device-in-2026-as-planned-ceo-sam-altman-says-leaks-could-start-to-happen/) | 11 Dec 2026 / 2026-12-16 | Company confirmation plus Bloomberg and anonymous reports |
| Apple sued OpenAI over hardware trade secrets | [TechCrunch](https://techcrunch.com/2026/07/10/apple-sues-openai-over-alleged-trade-secret-theft/) | 10 Jul 2026 / 2026-12-16 | Court filing as reported; allegations unproven |
| Apple glasses: WWDC 2027 unveiling, late-2027 shipping | [MacRumors citing Gurman](https://macrumors.com/2026/07/26/apple-smart-glasses-wwdc-2027-report) | 26 Jul 2026 / 2026-12-16 | Rumour |
| Gemini to power Apple's foundation models and Siri | [Google–Apple joint statement](https://blog.google/company-news/inside-google/company-announcements/joint-statement-google-apple/) | 12 Jan 2026 / 2026-12-16 | Company statement; terms undisclosed |
| Siri AI beta in iOS 27: English, daily limits, not initially in EU | [Apple Newsroom](https://www.apple.com/newsroom/2026/09/major-updates-for-apples-software-platforms-are-now-available/) | 14 Sep 2026 / 2026-12-16 | Company statement |
| Siri AI personal context inconsistent; depends on app adoption | [MacStories](https://www.macstories.net/stories/ios-and-ipados-27-review/6/) | Sep 2026 / 2026-12-16 | Expert review; opinion |
| MCP to Linux Foundation; 97M+ monthly SDK downloads | [Anthropic](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) | 9 Dec 2025 / 2026-12-16 | Company statement |
| MCP Registry 86,956 server names; 70% remote; 25,345 added in Nov 2026 | [Stingrai](https://www.stingrai.io/blog/mcp-server-registry-census-2026) | 9 Dec 2026 / 2026-12-16 | Third-party read of the public registry API; publisher metadata only |
| OSWorld human 72.36% | [OSWorld](https://os-world.github.io/) | Ongoing / 2026-12-16 | Benchmark authors |
| Agent S3 72.6% on OSWorld | [arXiv 2510.02250](https://arxiv.org/pdf/2510.02250v2); [Simular](https://simular.ai/articles/simulars-computer-use-agent-outperforms-humans) | Dec 2025 / 2026-12-16 | Vendor preprint; best-of-N |
| OSWorld 2.0: 108 tasks, ~1.6 h median, best 20.6% at launch | [arXiv 2606.29537](https://arxiv.org/abs/2606.29537) | 28 Jun 2026 / 2026-12-16 | Preprint |
| OSWorld 2.0 leaderboard top 44.33% | [Snorkel](https://snorkel.ai/leaderboard/os-world-2-0/) | Undated entries / 2026-12-16 | Leaderboard; posting dates not shown |
| Amazon v. Perplexity: injunction (Mar 2026), reversal (Aug 2026), claim proceeds (Nov 2026) | [GeekWire](https://www.geekwire.com/2026/03/10/judge-blocks-perplexitys-ai-bot-from-shopping-on-amazon-in-early-test-of-agentic-commerce/); [Engadget](https://www.engadget.com/2230471/); [eWeek](https://www.eweek.com/news/amazon-perplexity-comet-ios-cfaa-ruling/) | Mar–Nov 2026 / 2026-12-16 | News reports of court orders; orders not opened |
| OpenAI scaled back Instant Checkout | [Digital Commerce 360](https://www.digitalcommerce360.com/2026/03/06/openai-shifts-checkout-plans-agentic-commerce-strategy/); [Forrester](https://www.forrester.com/blogs/agentic-payments-in-b2c-commerce-where-we-are-now) | Mar 2026 / 2026-12-16 | Secondary reporting; merchant count from a single outlet |
| EDPB Statement 1/2026 positions | [EDPB](https://www.edpb.europa.eu/system/files/2026-11/20261013_edpb_012026_statement_smart-glasses_en.pdf) | 13 Oct 2026 / 2026-12-16 | Regulator; non-binding |
| Dutch case, DPA advice, Consumentenbond test, Hans Anders, government stance | [PPC Land](https://ppc.land/meta-faces-dutch-sales-ban-if-it-says-camera-glasses-cant-meet-privacy-law/); [NL Times](https://nltimes.nl/2026/10/15/dutch-consumers-org-also-sues-meta-ai-glasses-hearing-set-november-26) | Sep–Nov 2026 / 2026-12-16 | News citing court papers and Dutch press; ruling pending |
| vzbv suit against Ray-Ban; action against Meta decided | [vzbv](https://www.vzbv.de/pressemitteilungen/smart-glasses-verbraucherzentrale-verklagt-meta-und-ray-ban) | 24 Nov 2026 / 2026-12-16 | Plaintiff's statement |
| All-party-consent states | [RCFP](https://reporterscommittee.org/introduction-to-reporters-recording-guide) | Undated / 2026-12-16 | Legal guide |
| Dynamics 365 Field Service $105 (Copilot included), contractor $50 | [Microsoft](https://www.microsoft.com/en-us/dynamics-365/products/field-service/pricing) | 2026 / 2026-12-16 | Official list price |
| DHL vision picking: 1,500 users, 25 sites, +15% | [TeamViewer](https://www.teamviewer.com/ams/success-stories/dhl/) | Undated / 2026-12-16 | Vendor case study |
| Vuzix ~$1M follow-on orders for fulfilment-centre maintenance | [Vuzix IR](https://ir.vuzix.com/news-events/press-releases/detail/2156/vuzix-4q25-shipments-of-ai-powered-smart-glasses-to) | 28 Nov 2025 / 2026-12-16 | Company release; customer unnamed |

## Implications
- **Do not build a general-purpose consumer AI device.** This is stronger than before. Meta, Google/Samsung and Snap ship now, Apple and OpenAI are expected in 2027, and Amazon builds its own.
- **Rent sensors; own the workflow.** Meta's toolkit 1.0 makes third-party camera and microphone access practical for the first time. Plan for app review and bystander rules. The defensible asset is the vertical workflow and the write-back.
- **Choose verticals by who owns the system of record.** Avoid physician documentation. Prefer field service, logistics and long-term care only if interviews show that system-of-record vendors are open to integrations and slow to ship their own AI.
- **Design for short, verifiable, approved actions.** Long autonomous workflows still fail more often than they succeed (best 44% on OSWorld 2.0).
- **Build privacy in from day one, and start in enterprise settings.** Employers set the rules there, and platforms already enforce stills-only capture, blurring and redaction. Expect EU feature lag: Siri AI is not initially in the EU, and the Dutch ruling is due by 24 Dec 2026.
- **Watch list:**
  - Dutch ruling (by 24 Dec 2026).
  - Amazon v. Perplexity.
  - Apple WWDC (Jun 2027).
  - OpenAI device reveal (2027).
  - IDC's Q3 2026 glasses data.

## Open questions
These need customer conversations:
- **Field service:**
  - What share of jobs needs a repeat visit, and what does one cost?
  - Who owns the budget: service operations or IT?
  - Which FSM system do they use, and does it allow write access?
  - Will they let technicians wear consumer glasses, or require rugged hardware?
- **Logistics:**
  - How many seconds per stop or pick would hands-free scanning save?
  - What hardware budget per worker is acceptable?
  - How would drivers, pickers and unions react to camera glasses?
  - Do buyers want software only or a full kit?
- **Long-term-care nursing:**
  - How many documentation minutes per shift do US nurses and aides spend?
  - Who pays, and how long does procurement take?
  - Will EHR vendors grant write access?
- **Across segments:** What error rate will buyers accept for agent-drafted entries, and do they require line-by-line review?
- **Client-facing professionals:** Will compliance teams approve recording, and will firms pay for write-back above what Plaud charges?

These remain open for desk research:
- How open Android XR glasses are to third-party camera access.
- The Dutch ruling outcome.
- Counterpoint's glasses share.
- Meta's Q3 2026 filing figures.
- Norway's proposal.

## Next step
Run 10–15 structured interviews with field-service operations leaders at mid-market equipment-service companies. Run 5–10 more with operations leaders at regional carriers or third-party warehouses and directors of nursing in long-term care. In each, collect:
- The cost of repeat visits, slow stops or documentation time.
- Current tools and spend.
- The system of record and its integration access.
- Whether workers would be allowed to use phone or glasses capture.

This is the cheapest useful step. Desk research has now verified that these buyers pay for hands-free and capture tools, and that agents handle short, checkable tasks. It cannot show which segment has the larger measurable cost, the shorter buying cycle, and a system-of-record vendor that leaves room. Before the interviews, spend an hour checking the Dutch ruling (after 24 Dec) and Android XR's developer access terms.
