# Smart Homes After LLMs: Why There Was No Comeback, and Where a Startup Can Still Win

- **Space:** physical-ai-iot
- **Date:** 2026-12-14
- **Type:** market scan
- **Status:** draft

## Summary
- **Better AI hasn't brought smart homes back because the assistant was not the main thing holding them back.** What held them back was the economics and the infrastructure around it. Voice ended up as a "smart timer" with no business model behind it. Devices depend on vendor clouds that keep shutting down. Matter/Thread setup is still fragmented. LLM assistants (Alexa+, Gemini for Home) shipped in 2025–2026 and drew new complaints about reliability, latency and paywalls, and US smart-speaker ownership rose only modestly.
- Amazon's devices unit lost more than $25B from 2017 to 2021, according to internal documents reported by the WSJ in July 2024.\[1\] Voice shopping never worked as a business. Amazon's 2026 Alexa metrics are about shopping engagement and Prime sign-ups, which tells you where Amazon now sees the value.
- Under the AI layer, the problems are plumbing problems. A Home Assistant lead developer reported in January 2025 that manufacturers told him Matter-over-Thread had "the lowest first-time setup success rate."\[2\] Thread border routers from different vendors still form isolated "islands" while platforms roll out Thread 1.4 at different speeds.\[3\] In 2025–2026, Belkin Wemo, Logitech POP and the first- and second-generation Nest thermostats all lost cloud features.\[4\]\[5\]
- The money is in B2B and "loss-avoidance" buyers more than in consumer gadgets. Examples: insurers giving away Ting and leak sensors; home-battery operators such as Base Power ($1B Series D at a $13B post-money valuation, August 2026); home-care agencies buying ambient monitoring (Sensi.AI, $45M Series C, December 2026); and multifamily operators (SmartRent, 890,870 units deployed at the end of 2025).\[6\]
- The best wedges sell an outcome rather than a device: prevented water damage, kW of flexible load, fewer caregiver hours or truck rolls, a home that cannot be bricked. Each should be paid for by an operator, insurer, utility or agency, with LLMs used as the operations layer rather than as a talking speaker.

## Question
Smart speakers and assistants boomed around 2016–2020 and then stalled. The user's hypothesis is that they stalled mainly because the assistant AI was poor, and that LLMs have now fixed this. Yet smart homes have not come back. This scan tests that hypothesis. It covers what happened, ranks the causes of the stall by strength of evidence, checks what LLM-era assistants have actually changed, identifies what is still broken below the AI layer, maps who is attacking the space, finds where budgets exist, and proposes 3–5 startup wedges.

## Findings

### 1. What happened: adoption, usage and the economics of the incumbents

**Adoption grew quickly and then flattened (fact).** Edison Research's Infinite Dial is a long-running US survey; the 2025 wave had 5,020 respondents and was fielded in January 2025.\[7\] It shows smart-speaker ownership among Americans 12+ rising from 7% (2017) to 33% (2021), then holding at 35% (2022), 36% (2023), 34% (2024) and 35% (2025), about 101M people.\[8\]\[9\] Secondary summaries of the Infinite Dial 2026 chart put 2026 at 39%, roughly 112M people.\[9\]\[10\] That is the first visible uptick, but I could not open Edison's 2026 deck directly, so treat it as provisional. In a June 2026 survey, Pew found that 35% of US adults say they have a smart speaker that uses AI. The UK is higher: 45% of people aged 16+ in 2025, up from 25% in 2021.\[7\] Meanwhile, by Edison's 2025 count, 75% of Americans own a smart TV.\[11\] The speaker became a niche peripheral, not a platform.

**Usage stayed narrow (fact, older data).** A 2021 Bloomberg report, cited by TechCrunch in August 2024, found that most Alexa queries involve one of three things: playing music, controlling lights, or setting timers.\[12\] A former senior Amazon employee told the WSJ in 2024: "We worried we've hired 10,000 people and we've built a smart timer."\[13\] Infinite Dial 2025 shows that 69% of smart-speaker owners use the device to listen to audio. Secondary summaries of eMarketer say 88.1% of US voice-assistant users reach the assistant through a phone, not a speaker.\[11\]

**The economics were bad (fact, from leaked internal documents).** The WSJ reported in July 2024 that Amazon's devices business lost more than $25B between 2017 and 2021. That unit also includes Kindle, Fire TV and other hardware, so this is not an Alexa-only figure.\[1\] Echo hardware was generally sold at or below cost.\[14\] The WSJ reported that internal "downstream impact" accounting made Alexa look better than it was, and that the voice-shopping thesis failed: most users stuck to free features such as weather and alarms.\[15\]\[16\] Amazon's public line in 2024 was: "we're focused on the value we create when customers use our services, not just when they buy our devices."\[14\] In a November 17, 2023 memo obtained by GeekWire, Daniel Rausch, Amazon's VP of Alexa and Fire TV, said the company would "discontinue some initiatives, which is resulting in several hundred roles being eliminated"; Amazon never gave an exact headcount.

**The reset was to charge for AI and tie it to commerce (fact).** Alexa+ is free with Prime and $19.99/month otherwise. It reached general availability in February 2026 (per secondary reporting) and Prime members were auto-upgraded.\[17\]\[18\] Google split its offering the same way. Gemini for Home is free. Google Home Premium, which replaced Nest Aware, costs $10/month for Standard and $20/month for Advanced, and is bundled into Google AI Pro/Ultra.\[19\]\[20\] Neither company has published device-unit profitability. I found no primary statement from Google explaining a pullback. Its visible moves were to replace Assistant with Gemini and to put the most compelling features behind Home Premium.

### 2. Why they stalled: causes ranked by strength of evidence

| Rank | Cause | Evidence strength | Key evidence |
|---|---|---|---|
| 1 | **Little everyday value beyond timers, music, weather** | Strong | Bloomberg 2021 query mix; WSJ 2024 "smart timer"; flat ownership 2021–2025 |
| 2 | **Failed monetization (voice shopping) → loss-leader hardware → under-investment** | Strong | WSJ: >$25B devices losses 2017–2021; layoffs late 2023; shopping "huge fail" per employees |
| 3 | **Cloud dependence and vendor shutdowns (bricking)** | Strong (many documented events) | Insteon 2022 (no warning); Logitech POP shutdown Oct 15, 2025; Google cut Nest Learning Thermostat gen 1/2 from apps Oct 25, 2025; Belkin Wemo cloud off Jan 31, 2026 (only 4 Thread models survive); Bose SoundTouch\[21\] |
| 4 | **Fragmentation and setup complexity** | Strong–moderate | Thread "islands" until Thread 1.4; Matter version lag across platforms; manufacturers report Matter-over-Thread has the lowest first-time setup success (Jan 2025) |
| 5 | **Assistant quality** | Moderate | Real, but LLM assistants have not fixed reliability (see Q3). Bad NLU was a ceiling on value, not the root cause |
| 6 | **Privacy** | Moderate (mostly qualitative here) | Recurring user backlash; audio-monitoring debate in elder care (Wired, June 2026); iRobot home maps passing to a Chinese owner via bankruptcy (2025–2026) |
| 7 | **Price, renters who can't install, long replacement cycles, installer channel** | Weak in consumer data gathered; indirect | SmartRent's B2B installed base (~890k units) shows renters adopt when the landlord installs; the consumer DIY channel has no installer economics. No quantitative 2024–2026 survey was found in this scan |

**My interpretation.** Causes 1 and 2 are two sides of the same failure. The assistant could not make money, so neither Amazon nor Google could justify the integration work needed to make it useful. Cause 3 is the one most specific to the smart home and the one AI does nothing for. It also teaches buyers not to invest. Cause 5 was real, but it acted as a cap on how much value voice could deliver, not as the reason the category stalled.

### 3. Has LLM-era AI changed anything yet?

**Alexa+ (Amazon).** It was announced in February 2025 and reached general availability around February 2026, per secondary reporting. Through 2026 it expanded to the UK, Mexico, Italy, Spain (Q1 2026 call), Germany, Austria, France and Brazil (Q2 2026 call).\[22\]\[23\] These usage claims are Amazon's own, unaudited and with no stated method:
- Alexa+ users talk to Alexa twice as much, complete purchases three times as often, stream music 25% more and use smart home functions 50% more than with classic Alexa (Jassy, Q1 2026 call, April 29, 2026).\[23\]
- Customers who try Alexa+ sign up for Prime at nearly 25% higher rates (Q2 call, July 30, 2026).\[24\]
- "Alexa for Shopping" had more than 400M users over 12 months, with interactions up 570% (Q3 call, October 29, 2026). This product merged Rufus and Alexa+ for shopping in May 2026,\[25\] so the figure mostly reflects app and web shopping-assistant use, not voice in the home.

Reviews and community reaction are mixed to negative. Wired ("Why Is Alexa+ So Bad?", March 2026) and Engadget ("just incompetent enough to be annoying") were critical.\[18\]\[26\] Users report slower responses, broken routines, more ads and forced upgrades.\[17\]\[27\] In October 2026 Amazon acknowledged a bug that caused repetition loops.\[26\] Business Insider reported beta testers calling it "unbearably erratic."\[28\] Consumer Reports was more positive about natural language and about understanding children's speech.\[18\] Amazon staff said in January 2026 that Alexa+ did not support Astro.\[29\]

**Gemini for Home (Google).** It replaces Assistant on Nest speakers and displays.\[30\] The $99.99 Google Home Speaker went on sale June 25, 2026.\[31\] Basic voice control and Ask Home are free. Gemini Live, "Help me create" automations and camera AI need Home Premium at $10 or $20 a month.\[20\]\[32\] On December 9, 2026 Google added memory ("Saved info") for Premium subscribers.\[33\] Early reviews (TechRadar, PCWorld) reported tasks done "absolutely wrong," basic commands falling back to Assistant, and Continued Conversation moving behind the paywall.\[34\] Switching is one-way.\[35\]

**Apple Home/Siri.** The screen-based "HomePad" hub (J490) slipped from 2025 to spring 2026 and then to fall 2026, waiting on a Siri rebuilt partly on Google Gemini models.\[36\]\[37\] Bloomberg's Mark Gurman reported an October 13, 2026 launch together with a new HomePod mini and Apple TV.\[38\]\[39\] This scan did not verify whether it launched or how it was reviewed. Treat Apple's current status as reported, not confirmed. Apple's delays are themselves strong evidence that assistant quality gates hardware.\[40\] They also show that even Apple cannot ship an LLM home assistant on schedule.

**Samsung SmartThings.** It was the first major controller to ship Matter 1.5 camera support (as of June 2026).\[41\] Its Ballie home robot, first shown in 2020, was shelved indefinitely and reclassified as an "active innovation platform" (Bloomberg, January 2026).\[42\] Samsung announced in 2026 that cloud API access would no longer be free. Per secondary reporting, the Home Assistant SmartThings integration stops working after December 15, 2026 unless the user pays for a $4.99/month developer plan.\[5\]

**Home Assistant + local LLMs.** Home Assistant passed 2M active installations (April 2025; an estimate from opt-in analytics).\[43\]\[44\] Its official integration pages, read around December 2026, show these shares of analytics-reporting installs: OpenAI conversation 4%, Ollama 2.5%, MCP client 9.4%.\[45\]\[46\]\[47\] Matter is at 40.8% and Thread at 38.4%; the Thread figure is inflated because the integration auto-appears when a border router is detected.\[48\]\[49\] Version 2026.8 (August 5, 2026) added a native llama.cpp/OpenAI-compatible integration.\[50\] The recommended pattern is "local-first": the built-in intent engine handles "turn off the kitchen lights" in a few hundred milliseconds without the LLM, and the LLM handles open-ended requests in roughly 0.5–4 seconds (practitioner guides).\[51\] The upshot is that even the enthusiast community, where adopters should be most motivated, uses LLM agents in a single-digit percentage of homes.

**What better AI fixes, and what it doesn't (analysis).**

| Cause | Does better AI fix it? |
|---|---|
| Assistant quality / natural language | **Mostly yes**, but trades determinism for flexibility; regressions in routines are the #1 complaint |
| Low everyday value | **Partly**: memory, camera search, summaries add value, but mostly behind subscriptions |
| Monetization | **Partly**: subscriptions and shopping now attached; unproven at household level |
| Setup complexity | **Slightly**: "Help me create" automations; does not fix pairing/Thread |
| Fragmentation, cloud dependence, bricking | **No**; cloud LLMs *increase* cloud dependence |
| Privacy | **No / worse** for cloud LLMs; better only with local inference |
| Price, renters, replacement cycles, installer channel | **No** |

### 4. What's still broken below the AI

- **Matter breadth looks better than Matter depth.** According to a third-party read of the CSA ledger, 13,606 certified Matter product models from 508 companies were listed as of December 10, 2026. Among about 720 US-purchasable certified products, 511 use Wi-Fi and only 148 use Thread. Lighting, switches and plugs dominate.\[52\] Matter 1.5 (November 20, 2025) finally added cameras, doorbells and intercoms, plus energy features: tariffs, forecasts and bidirectional EV charging.\[41\]\[53\] The first certified cameras shipped in 2026 (Aqara, TP-Link Tapo).\[41\]
- **Thread is still fragmented.** The Thread Group reported on November 18, 2025 that there were "over 1,000 Thread certified products and components available in the market" and more than 230 member companies. Through Thread 1.3, networks effectively "worked only with devices from the same brand" (IEEE Spectrum).\[54\] From January 1, 2026, only Thread 1.4 border routers can be certified, and Matter 1.4.2 (August 2025) requires Thread 1.4 for network infrastructure managers.\[55\]\[56\] Platform rollout is uneven. The Verge headline in June 2025 was "It could be 2026 before all your Thread border routers work together."\[57\] Secondary sources disagree on whether Apple shipped Thread 1.4 in tvOS 26 or the tvOS 27 beta, and Amazon and Google timelines run into 2027.\[3\]\[58\] In June 2026 The Verge reviewed the first diagnostic app for Thread networks, a sign of how opaque the networks still are to users.\[59\]
- **Setup success.** "Matter over Thread products have by far the lowest first-time setup success rate for consumers for every single company I spoke to… Many manufacturers avoid Thread right now for that reason." (Franck Nijhof, Home Assistant lead developer, reporting what manufacturers told him at CES, January 2025.\[2\] This is an interested party relaying anecdotes, not a survey.)
- **Multi-admin costs.** When several ecosystems control the same Matter device, each one polls it, which drains batteries (matter-smarthome.de, 2026).\[55\]
- **Sensors and actuators.** Most homes have few sensors, so an LLM has little home state to reason over. Actuation is concentrated in lights and plugs. Robots that can physically act are not yet in paying customers' homes (see Q5). This is an inference from the device-mix data above.
- **Latency and where inference runs.** Deterministic local intents take under 200 ms. LLM round trips take 0.5–4 s locally, and cloud LLMs are similar or slower; users notice.\[60\] Local LLMs that control devices need models that support tool calling and roughly 8–16 GB of RAM or 8 GB+ of VRAM.\[61\]\[62\] Home Assistant recommends exposing fewer than 25 entities to an Ollama agent.\[63\] That rules out the $35–$100 hub class.
- **Who pays for inference.** The answer emerging in 2026 is subscriptions bundled into larger relationships. Alexa+ is cross-subsidized by Prime and shopping, Gemini for Home by Home Premium and Google AI plans. No vendor discloses per-household inference cost. My unverified reasoning is that always-on, multi-user, proactive agents in the home are expensive enough that only a bundler (Prime, Google One/AI) or a B2B payer can absorb them. That favors local-first designs for startups.

### 5. Who's attacking this now (2023–2026)

**Home robotics**
- **1X (NEO):** Preorders opened October 28, 2025 at $20,000 or $499/month with a $200 refundable deposit. 1X says it booked 10,000 units in five days; this is a company claim backed only by refundable deposits.\[64\] The Hayward factory began full-scale production April 30, 2026.\[65\] As of late November 2026 there was no public record of delivery to a paying home.\[64\] Complex chores rely on remote teleoperators.\[66\]
- **Sunday Robotics (Memo):** $165M Series B at a $1.15B valuation (March 2026, led by Coatue). It targeted a household beta by Thanksgiving 2026 and trains on data from people wearing gloves.\[67\]\[68\]\[69\]
- **Matic:** $60M round (January 2026). Floor-cleaning robots already in homes.\[70\]\[71\]
- **Notable failures:** iRobot filed Chapter 11 on December 14, 2025 and was acquired by its contract manufacturer and lender, Picea. The company cited competition, debt and tariffs, and owed Picea $158.3M as of October 31, 2025.\[72\]\[73\]\[74\]\[75\] Amazon killed Astro for Business in 2024, seven months after launch.\[76\]\[77\] Samsung shelved Ballie in January 2026.\[78\]

**Ambient sensing and elder care**
- **Sensi.AI:** Audio pods sold to home-care agencies. $45M Series C (December 2026), about $100M raised in total.\[79\]\[80\] The company claims it is used by 80% of the largest North American home-care networks and detects falls and distress with 90% accuracy. These are company claims, profiled by Wired in June 2026, and privacy is contested.\[81\]\[82\]

**Local-first home AI**
- **Home Assistant / Open Home Foundation:** Non-profit, more than 2M installs,\[83\] $59–$69 Voice Preview Edition hardware.\[51\]\[84\]
- **Homey (Athom):** Matter 1.5 certified (July 2026). Launched a Self-Hosted Server in December 2025.\[85\]\[86\]

**Home energy**
- **Base Power:** $1B Series C at $4B (October 2025), then $1B Series D at $13B post-money (August 3, 2026). It has raised more than $2.5B in total\[87\]\[88\] and installed batteries in about 17,000 homes (>500 MWh) in Texas and Illinois. It acts as a retail electricity provider in ERCOT and partners with utilities elsewhere (a 100 MW agreement with CoServ).\[88\]\[89\] Walmart made a strategic investment and a distribution deal in October 2026 (secondary sources).\[90\] It is the clearest proof that a home device sells when it is bundled into an energy bill.

**Incumbents** are covered in Q3: Amazon, Google, Apple, Samsung.

### 6. Where's the budget

- **Insurance (strong willingness to pay, proven).** State Farm gives eligible homeowners free Ting electrical-fire sensors: its newsroom announced on April 2, 2024 that it was "offering eligible customers more than 2 million smart sensors for free," with nearly 700,000 State Farm-insured homes already having received one. Ting says it works with more than 30 insurers. Nationwide bundles Ting and LeakBot, and partnered with Phyn on shutoff valves (December 2024). USAA discounts require at least two connected leak sensors.\[91\]\[92\] Per Insurance Information Institute figures based on ISO/Verisk data for 2018–2022, there are 1.61 water or freezing claims per 100 house-years (about 1 in 60), with an average claim of $13,954; I read this via secondary compilations, not at iii.org. A May 2020 LexisNexis Risk Solutions study compared 2,306 homes with Flo by Moen shutoffs against a control group in the same locations and found shutoffs "correlate with a decrease in water claims events by 96%," with claim severity down 72%; it is a correlation study, not a trial. The buyer is the carrier's loss-control budget; the consumer pays nothing.
- **Home energy (strongest capital formation).** Base Power's valuation and Matter 1.5's energy features suggest that utilities, retail electricity providers and VPP programs will pay for controllable kW. Heat pumps, batteries and EV chargers are the high-value actuators.
- **Aging in place (real pain, B2B2C payer).** Home-care agencies are adopting monitoring to stretch scarce caregiver labor (Wired, June 2026).\[81\] Genworth/CareScout's 2024 Cost of Care Survey (released March 4, 2025) puts the national median for a nursing home at $111,325 a year for a semi-private room and $127,750 for a private room. Amazon's consumer caregiving push (Alexa Together, Astro's eldercare pitch) has faded.\[93\] My reading is that the consumer channel failed and the agency channel works.
- **Multifamily and property management (works, but slow and cyclical).** SmartRent had 890,870 units deployed and about 600 customers controlling about 6.6M rental units (December 31, 2025).\[94\] Its 2025 core revenue was $136.9M, down from $153.3M, and hardware units shipped fell 35% to 110,011.\[94\]\[95\] It reported about 942k units by Q3 2026 and called the multifamily market "challenging."\[96\] Operators pay for access control, self-guided tours, leak detection and maintenance efficiency, not for voice.
- **Short-term rentals and home builders.** This scan did not gather primary data on these. They are plausible (noise, occupancy, access and leak monitoring for STR; pre-wired Matter/Thread and energy for builders) but unverified. See Open questions.

## Hypothesis verdict
**Partly rejected.** Poor assistant AI was a real limit, but it was not the main reason smart homes stalled, and fixing it has not brought them back.

Evidence against AI being the main cause:
1. The usage problem was value and economics. Amazon lost more than $25B on devices (2017–2021) because voice could not be monetized, and usage collapsed onto music, timers and lights. Those are tasks the old NLU handled well enough.
2. LLM assistants are now widely deployed (Alexa+ GA early 2026 across multiple countries, Gemini for Home, Siri rebuilt on Gemini). The dominant complaints are now reliability, latency, broken routines, ads and paywalls, not comprehension.
3. Ownership responded only modestly. It was flat at 34–36% from 2022 to 2025, and a provisional 39% in 2026.
4. Problems that AI cannot touch are worsening or persisting: bricking (Wemo, Nest, Logitech, all 2025–2026), Thread fragmentation, and new cloud paywalls (SmartThings API).
5. Amazon's own success metrics for Alexa+ are commerce metrics.

Evidence for: Apple delayed hardware for two years explicitly over Siri quality. Amazon reports Alexa+ users interact twice as much. Better language understanding does make voice-created automations and camera search possible. AI was **necessary but not sufficient**.

## Candidate ideas

| Idea | Buyer | Pain | Why now | Main risk |
|---|---|---|---|---|
| **1. Water and fire loss-prevention service for rental portfolios** (shutoff valves + leak/electrical sensors + an LLM "triage agent" that dispatches vendors and documents incidents for claims) | Multifamily/SFR operators; co-funded by their property insurers | Water claims are frequent and costly; deductibles and premiums are rising; maintenance teams drown in false alarms | Insurers already fund devices (State Farm/Ting, Nationwide/Phyn); LLMs make alert triage and work-order generation cheap; Matter 1.5 and Thread 1.4 lower the cost of hardware heterogeneity | SmartRent and others bundle leak detection; slow multifamily capex cycle; proving claims reduction takes 12–24 months |
| **2. Privacy-preserving aging-in-place sensing for home-care agencies** (radar/door/power sensors, no microphones, LLM-written daily summaries and escalation) | Home-care agencies, Medicaid waiver programs, senior-living operators | Caregiver shortage; agencies need to justify fewer in-person hours and catch decline early | Sensi.AI proved agencies will pay (Series C Dec 2026); audio surveillance draws privacy objections, which opens a niche; LLMs turn raw sensor data into caregiver-ready notes | Sensi.AI's distribution lead (claims 80% of large networks); clinical liability; reimbursement unclear |
| **3. "Unbrickable" local-first home controller sold through builders and integrators** (Matter/Thread 1.4 border router + local intent engine + optional local/cloud LLM; written guarantee that it works if the company dies) | Production home builders, custom integrators, build-to-rent developers | Buyers and builders burned by vendor shutdowns and cloud paywalls; integrators need a supportable platform | Wemo/Nest/Logitech/SmartThings events in 2025–2026; Thread 1.4 mandatory since Jan 2026; Home Assistant proves the tech but is not installer-friendly at scale | Home Assistant Green, Homey and Apple/Google hubs are cheap; thin hardware margins; builder sales cycles |
| **4. Home energy orchestration for heat pumps, batteries and EVs outside ERCOT** (software + Matter 1.5 energy features; earns from utility VPP/demand-response payments per enrolled kW) | Utilities and VPP aggregators; regional HVAC/solar installers as channel | Peak load growth; installers want recurring revenue; homeowners face rising bills | Base Power ($13B) proves the value; Matter 1.5 adds tariff/forecast/bidirectional EV clusters; grid demand from data centers | Base Power, Tesla and sonnen expanding; utility procurement is slow; regulation varies state by state |
| **5. AI "operations agent" for short-term rental and small landlord fleets** over existing locks, thermostats and noise/leak sensors | STR managers (10–500 units), small landlords | Guest turnover, lockouts, parties, leaks and HVAC misuse generate night-time calls and truck rolls | LLMs can handle guest messages + device actions; Matter makes mixed-brand fleets controllable | Unvalidated in this scan; incumbents in STR ops software; churn of small operators |

**Competition and go-to-market notes**
- **Idea 1:** Competitors are SmartRent, insurer-device vendors (Whisker Labs/Ting, Phyn, LeakBot) and in-house maintenance software. First customers: start with 3–5 mid-size operators (2k–20k units) whose insurers already offer loss-control credits. Pitch them together with the operator's broker. Price per unit per month, with a shared-savings kicker tied to claims. It dies if carriers won't share claims data or credit the program, or if SmartRent bundles it free.
- **Idea 2:** Competitors are Sensi.AI (audio), radar fall detection (e.g. Cherish Health), and personal emergency response (PERS) incumbents. First customers: regional home-care franchises whose clients or families refuse microphones. Pilot on 50 clients with measured ER visits and hours saved. It dies if Sensi adds a no-audio SKU, or if agencies can't bill for it.
- **Idea 3:** Competitors are Home Assistant (free), Homey, Control4/Josh.ai (high-end), and Apple/Google hubs. First customers: one build-to-rent developer plus a handful of AV/low-voltage integrators. Sell a support contract, not a box. It dies if Apple/Google/Amazon ship reliable Thread 1.4 interoperability and builders see no reason to differentiate.
- **Idea 4:** Competitors are Base Power, Tesla Electric, sonnen, EnergyHub and Renew Home. First customers: a single utility or cooperative demand-response program, recruited through two or three HVAC installers. It dies on utility procurement timelines, or if OEM clouds (thermostat and inverter makers) lock out third-party control.
- **Idea 5:** It dies if guest-messaging platforms add device control themselves. Needs validation before building.

## Evidence

| Claim | Source (link) | Date |
|---|---|---|
| Amazon devices unit lost >$25B 2017–2021 (internal documents; broader than Alexa) | GeekWire on WSJ — https://www.geekwire.com/2024/report-details-financial-pressure-on-amazon-alexa-confirms-plans-for-paid-tier-and-ai-revamp/ | Jul 2024 |
| "We've built a smart timer"; most queries are music, lights, timers (Bloomberg 2021, old data) | TechCrunch — https://techcrunch.com/2024/08/10/as-alexa-turns-10-amazon-looks-to-generative-ai/ | Aug 10, 2024 |
| US smart speaker ownership 35% (101M) of 12+, flat ~one-third for four years; n=5,020 | Inside Radio on Edison Infinite Dial 2025 — https://www.insideradio.com/free/smart-speaker-ownership-growth-slows-while-smart-tvs-become-a-household-standard/article_be876951-16c7-4749-9013-7f3469aefc88.html | Mar 2025 |
| 2026 ownership 39% (~112M); series 7%→39% 2017–2026 (secondary read of Edison chart; provisional) | tom-riley.co.uk — https://tom-riley.co.uk/blog/voice-search-statistics/ | 2026 |
| Pew: 35% of US adults have an AI smart speaker; UK 45% (16+) in 2025 (secondary compilation) | Digital Applied — https://www.digitalapplied.com/blog/voice-search-statistics-2026-data-points | Jun 2026 (Pew) |
| Alexa+ users talk 2x, purchase 3x, smart home use +50% (company claim) | Amazon Q1 2026 call via Motley Fool — https://www.fool.com/earnings/call-transcripts/2026/04/29/amazon-amzn-q1-2026-earnings-call-transcript/ | Apr 29, 2026 |
| Alexa+ triers sign up for Prime at ~25% higher rates; 350M Alexa for Shopping users | Amazon Q2 2026 call via Globe and Mail — https://www.theglobeandmail.com/investing/markets/stocks/AMZN/pressreleases/3730734/amazon-amzn-q2-2026-earnings-call-transcript/ | Jul 30, 2026 |
| >400M Alexa for Shopping users, interactions +570%; merged with Rufus May 2026 | PPC Land — https://ppc.land/us-alexa-for-shopping-users-spend-50-more-per-order-amazon-says/ | Oct 29, 2026 |
| Alexa+ $19.99/mo non-Prime; forced upgrades; complaints on speed, ads | TechRadar — https://www.techradar.com/ai-platforms-assistants/amazon-is-pushing-alexa-upgrades-on-prime-members-and-users-arent-happy-about-it | 2026 |
| Alexa+ GA Feb 2026; Engadget "incompetent enough to be annoying"; CR more positive (wiki compilation) | Consumer Rights Wiki — https://consumerrights.wiki/w/Amazon_to_charge_non-Prime_consumers_to_use_Alexa | 2026 |
| Google Home Premium $10/$20; Gemini Live etc. paywalled | Android Authority — https://www.androidauthority.com/google-home-premium-3602475/ | Oct 2025 |
| Gemini for Home bugs, tasks "absolutely wrong," Continued Conversation paywalled | TechRadar — https://www.techradar.com/home/smart-home/think-twice-about-upgrading-to-gemini-for-home-its-getting-some-tasks-absolutely-wrong-and-is-full-of-bugs | 2025 |
| Apple HomePad delayed to fall 2026 awaiting Siri | MacRumors — https://www.macrumors.com/2026/03/06/homepad-now-rumored-to-launch-even-later/ | Mar 6, 2026 |
| HomePad reported launch Oct 13, 2026 (Gurman report; launch not verified here) | Forbes — https://www.forbes.com/sites/paullamkin/2026/10/01/apple-smart-home-homepad-set-to-launch-october-13/ | Oct 1, 2026 |
| Samsung Ballie shelved indefinitely (Bloomberg) | Yahoo Tech — https://tech.yahoo.com/home/articles/samsungs-ballie-ai-robot-just-175935030.html | Jan 2026 |
| SmartThings HA integration ends Dec 15, 2026 without $4.99/mo plan (secondary) | xeazy — https://xeazy.com/the-bricked-home-why-your-smart-gadgets-might-die-before-their-time/ | Nov 13, 2026 |
| Wemo cloud shutdown Jan 31, 2026; only 4 Thread models survive | Consumer Rights Wiki — https://consumerrights.wiki/w/Wemo_discontinuation_of_service | 2026 |
| Logitech POP shutdown Oct 15, 2025; Neato cloud off 2025; Insteon 2022 | How-To Geek — https://www.howtogeek.com/smart-home-brands-that-bricked-products/ | 2025 |
| Home Assistant >2M active installs (estimate from opt-in analytics) | HA community post — https://community.home-assistant.io/t/2-million-homes-strong-state-of-the-open-home-2025/878546 | Apr 16, 2025 |
| HA integration shares: Ollama 2.5%, OpenAI 4%, MCP 9.4%, Thread 38.4% (of analytics-reporting installs) | home-assistant.io — https://www.home-assistant.io/integrations/ollama/ ; https://www.home-assistant.io/integrations/openai_conversation/ ; https://www.home-assistant.io/integrations/thread/ | ~Dec 2026 snapshot |
| HA Matter integration used by 40.8% of installs | rc.home-assistant.io — https://rc.home-assistant.io/integrations/matter | ~Dec 2026 snapshot |
| Matter-over-Thread lowest first-time setup success (manufacturer anecdotes) | frenck.dev — https://frenck.dev/ces-2025-my-take-aways-for-the-connected-smart-home/ | Jan 2025 |
| Thread 1.4 only certifiable standard from Jan 1, 2026; pre-1.4 networks brand-siloed | IEEE Spectrum — https://spectrum.ieee.org/mesh-network-interoperable-thread | 2026 |
| Thread border-router credential sharing still fragmented; platform timelines differ (secondary, conflicting) | Gadget Hacks — https://apple.gadgethacks.com/news/matter-apple-home-problems-what-buyers-actually-encounter-in-2026/ | 2026 |
| Multi-admin polling drains batteries | matter-smarthome.de — https://matter-smarthome.de/en/development/the-matter-standard-in-2026-a-status-review/ | 2026 |
| 13,606 certified Matter models from 508 companies; US mix 511 Wi-Fi vs 148 Thread | MatterCatalog — https://mattercatalog.com/what-is-matter | Dec 10, 2026 |
| Matter 1.5 adds cameras (Nov 20, 2025); first certified cameras 2026 | The Gadgeteer — https://the-gadgeteer.com/2026/06/03/matter-1-5-cameras-doorbells-home-security-2026/ | Jun 3, 2026 |
| Local-first intents <200 ms vs LLM 0.5–4 s; 8–16 GB RAM for LLM (practitioner guide) | Privacy Smart Home — https://www.privacysmarthome.com/guides/home-assistant-2026-8-local-ai-voice-ready-replace-cloud-2026/ | Aug 2026 |
| iRobot Chapter 11; Picea to acquire 100% equity | SEC 8-K Ex. 99.1 — https://www.sec.gov/Archives/edgar/data/1159167/000119312525318337/d97115dex991.htm | Dec 14, 2025 |
| iRobot owed Picea $158.3M as of Oct 31, 2025 | The Register — https://www.theregister.com/2025/12/15/irobot_chapter_11/ | Dec 15, 2025 |
| Astro for Business discontinued, bricked Sept 25, 2024 | GeekWire — https://www.geekwire.com/2024/amazon-discontinues-astro-for-business-robot-security-guard-to-focus-on-astro-home-robot/ | Jul 3, 2024 |
| 1X NEO $20k/$499 mo; 10k bookings claim; no public paying-home deliveries | Technology.org — https://www.technology.org/2026/11/21/1x-neo-home-robot-what-it-can-do-2026/ | Nov 21, 2026 |
| Sunday Robotics $165M Series B at $1.15B | Dealroom — https://dealroom.co/news/126763-sunday-raises-165m-at-1-15b-valuation-to-put-household-robots-in-real-ho/ | Mar 12, 2026 |
| Matic $60M new funding | Matic blog — https://maticrobots.com/blog/the-usd60-million-bet-that-what-comes-after-roomba-is-matic | Jan 29, 2026 |
| Base Power $1B Series D at $13B post; >$2.5B raised | Business Wire — https∶//www·businesswire.com/news/home/20260803203117/en/Base-Power-Announces-$1B-Series-D-and-Launches-Base-Core-First-of-its-Kind-Home-Battery-Built-in-the-United-States | Aug 3, 2026 |
| Base Power ~17,000 homes, >500 MWh | Yahoo/Canary Media — https://finance.yahoo.com/energy/articles/power-raises-another-1-billion-055500006.html | 2026 |
| Base Power lease $695–$995 upfront; >100 MWh by Oct 2025 | TechCrunch — https://techcrunch.com/2025/10/08/base-power-raises-1b-to-deploy-home-batteries-everywhere | Oct 8, 2025 |
| State Farm >2M free Ting sensors (State Farm Newsroom, Apr 2, 2024; nearly 700,000 homes already enrolled); Ting 30+ insurers; LexisNexis 2020 study: 96% fewer water claims events with in-line shutoffs (correlational) | Rapid Eye Inspections — https://rapideyeinspections.com/blog/telematics-for-property-insurance/ | 2025–2026 |
| ~1 in 60 insured homes has water/freeze claim (III, ISO/Verisk 2018–2022: 1.61 per 100 house-years; avg claim $13,954) | Experian — https://www.experian.com/blogs/ask-experian/smart-home-devices-that-could-lower-insurance/ | n.d. (III data) |
| SmartRent 890,870 units deployed, ~600 customers, ~6.6M units; HW units shipped −35% | SmartRent 2025 Annual Report — https://materials.proxyvote.com/Approved/83193G/20260318/AR_628262.PDF | Mar 2026 |
| SmartRent 2025 core revenue $136.9M vs $153.3M | Business Wire — https://www.businesswire.com/news/home/20260304435601/en | Mar 4, 2026 |
| SmartRent ~942k units; "challenging" multifamily market (secondary) | TipRanks — https://www.tipranks.com/news/company-announcements/smartrent-earnings-call-highlights-growth-and-profitability | Nov 2026 |
| Sensi.AI $45M Series C | Infor Capital — https://inforcapital.com/news/sensiai-secures-45-million-series-c-to-revolutionize-senior-care-with-ai/ | Dec 4, 2026 |
| Sensi.AI ~$100M raised; claims 80% of large NA home-care networks, 90% accuracy (company claims, via Wired) | AI Chat Daily — https://www.aichatdaily.com/ai-business/sensi-ai-s-always-on-microphones-spread-80-north | Jun 16, 2026 |

## Implications
1. **Don't build another general-purpose home assistant or speaker.** Amazon and Google are cross-subsidizing LLM assistants with Prime, Google AI plans and shopping, and they still get poor reviews. A startup can't outspend that, and the bundlers own the distribution.
2. **Sell outcomes to whoever pays for the failure.** Insurers pay for water and fire losses. Utilities pay for peak kW. Agencies pay for caregiver hours. Operators pay for truck rolls and vacancies. Each has a budget line, a measurable baseline, and a reason to fund the hardware.
3. **Use LLMs as the operations and triage layer, not as the voice UI.** The high-ROI uses are turning noisy sensor streams into decisions: work orders, caregiver notes, claims documentation, dispatch. Reliability needs are lower there than in real-time voice control, and the costs can be absorbed in B2B pricing.
4. **Make "local-first, no bricking" a product feature, a contract term and a sales argument.** Buyers' fear of shutdowns is now documented every year (Wemo, Nest, Logitech, SmartThings API pricing). Matter/Thread 1.4 plus a local intent engine, with cloud LLMs optional, is technically feasible today.
5. **Bet on Matter for breadth, but plan for Thread pain through 2027.** Design installs that a professional commissions, rather than consumer self-pairing. Budget for heterogeneous border routers.
6. **Treat robotics as an option, not the wedge.** Through late 2026 there are no verified paying-home humanoid deliveries, iRobot has gone bankrupt and Ballie is shelved. Sensing plus existing actuators (valves, thermostats, locks, batteries) is where revenue is available now.

**Recommended first move (opinion):** Ideas 1 and 4 have the clearest payers and the most evidence of willingness to pay. Idea 2 has the strongest pain but a well-funded incumbent. Start customer discovery on Idea 1 (rental portfolios plus their insurers), because it can reuse the local-first controller from Idea 3 as its technical base.

## Open questions
These need customer conversations, not desk research:
- **Insurers:** Will carriers give a premium credit or co-fund devices for *commercial* multifamily policies, as they do for personal homeowners policies? What claims-data sharing would they accept, and what reduction in loss ratio do they need to see, over what period?
- **Property operators:** Which budget line pays for this (capex, opex/maintenance, or the insurance program)? Who signs: asset manager, operations, or risk? How many false alarms per month will maintenance staff tolerate?
- **Home-care agencies:** Can monitoring be billed (Medicaid waivers, private pay add-on), or does it only save cost? Do clients and families actually refuse audio monitoring often enough to support a no-microphone product?
- **Utilities and VPPs:** What do $/kW-year enrollment payments look like outside ERCOT, and how long is procurement? Will thermostat and inverter OEMs allow third-party control?
- **Builders and integrators:** Will production builders pay $500–$1,500 per home for a guaranteed local-first system? Do buyers value "won't be bricked" at the point of sale?
- **Consumers:** Do Alexa+ and Gemini for Home subscribers renew after the bundled or trial period? Public data shows engagement, not retention.
- **Short-term rentals:** Are night-time incidents and truck rolls painful enough that managers of 10–500 units will pay per unit for an AI operations agent? No primary data was gathered for this scan.
- **Inference cost:** What does an always-on household agent cost per month at realistic usage, and how much can run on a $150–$300 local box?

## Sources

1. [Daniel Rausch and Amazon's Alexa+ Business Reset](https://digidai.github.io/2025/11/20/daniel-rausch-amazon-alexa-25-billion-loss-ai-transformation-deep-analysis/)
2. [CES 2025: My takeaways for the connected smart home.](https://frenck.dev/ces-2025-my-take-aways-for-the-connected-smart-home/)
3. [Matter Apple Home Problems: What Buyers Actually Encounter in 2026 \<\< Apple :: Gadget Hacks](https://apple.gadgethacks.com/news/matter-apple-home-problems-what-buyers-actually-encounter-in-2026/)
4. [7 smart home brands that bricked their own products, proving you can't trust the cloud](https://www.howtogeek.com/smart-home-brands-that-bricked-products/)
5. [The “Bricked” Home: Why Your Smart Gadgets Might Die Before Their Time - The Thinking Home](https://xeazy.com/the-bricked-home-why-your-smart-gadgets-might-die-before-their-time/)
6. [Home Battery Startup Base Power Raises \$1 Billion at \$13 Billion Valuation - ESG Today](https://www.esgtoday.com/home-battery-startup-base-power-raises-1-billion-at-13-billion-valuation/)
7. [Voice Search Statistics 2026: Smart Speaker and AI Data](https://www.digitalapplied.com/blog/voice-search-statistics-2026-data-points)
8. [Smart Speaker Statistics 2026 (Ownership & Usage)](https://16best.net/smart-speaker-statistics/)
9. [Voice Search Statistics 2026: The Numbers That Are Real and the Ones That Are Not](https://tom-riley.co.uk/blog/voice-search-statistics/)
10. [Voice Assistant and Voice Search Usage Statistics](https://yapapp.cc/data/voice-tech-adoption)
11. [40+ Voice Search Statistics & Trends for 2026](https://blog.99coupons.ai/voice-search-statistics)
12. [As Alexa turns 10, Amazon looks to generative AI](https://finance.yahoo.com/news/alexa-turns-10-amazon-looks-210000809.html)
13. [alexa echo amazon 9250064](https://www.techcrunch.com/2024/08/10/as-alexa-turns-10-amazon-looks-to-generative-ai)
14. [Will Alexa's paid tier make up for Amazon's \$25B loss?](https://www.newsbytesapp.com/news/business/alexa-loses-amazon-25b-over-4-years/story)
15. [It turns out that Amazon's device business has lost at least 4 trillion yen, and plans to make money from Alexa collapse - GIGAZINE](https://gigazine.net/gsc_news/en/20240723-amazon-alexa-devices-echo/)
16. [Report details financial pressure on Amazon Alexa, confirms plans for paid tier and AI revamp](https://www.geekwire.com/2024/report-details-financial-pressure-on-amazon-alexa-confirms-plans-for-paid-tier-and-ai-revamp/)
17. [Amazon is pushing Alexa+ upgrades on Prime members](https://www.techradar.com/ai-platforms-assistants/amazon-is-pushing-alexa-upgrades-on-prime-members-and-users-arent-happy-about-it)
18. [Amazon to charge non-Prime consumers to use Alexa - Consumer Rights Wiki](https://consumerrights.wiki/w/Amazon_to_charge_non-Prime_consumers_to_use_Alexa)
19. [Gemini for Google Home is free, but it's best features aren't - Android Authority](https://www.androidauthority.com/google-home-premium-3602475/)
20. [Google Home Premium: Plans, Prices & Gemini Features](https://universaldigitalassistant.com/guides/google-home-premium/)
21. [Wemo discontinuation of service - Consumer Rights Wiki](https://consumerrights.wiki/w/Wemo_discontinuation_of_service)
22. [Amazon (AMZN) Q2 2026 Earnings Call Transcript - The Globe and Mail](https://www.theglobeandmail.com/investing/markets/stocks/AMZN/pressreleases/3730734/amazon-amzn-q2-2026-earnings-call-transcript/)
23. [Amazon (AMZN) Q1 2026 Earnings Call Transcript](https://finance.yahoo.com/markets/stocks/articles/amazon-amzn-q1-2026-earnings-231035986.html)
24. [Amazon.com, Inc. (AMZN) Q2 FY2026 earnings call transcript](https://finance.yahoo.com/quote/AMZN/earnings/AMZN-Q2-2026-earnings_call-657334.html)
25. [US Alexa for Shopping users spend 50% more per order, Amazon says](https://ppc.land/us-alexa-for-shopping-users-spend-50-more-per-order-amazon-says/)
26. [Alexa + is the upgrade… Really an upgrade?](https://theanthonycorona.substack.com/p/alexa-is-the-upgrade-really-an-upgrade)
27. [Prime members are getting Alexa+ whether they like it or not](https://www.trustedreviews.com/news/prime-members-are-getting-alexa-whether-they-like-it-or-not)
28. [Amazon Alexa+ Beta Problems Raise Concerns After ‘Unbearably Erratic’ Tests - Men's Journal](https://www.mensjournal.com/news/amazon-alexa-beta-testers-warned-service-felt-unbearably-erratic-ahead-of-launch)
29. [Amazon Astro Review (2026): Price, Features & Verdict](https://antonrobots.com/amazon-astro-review/)
30. [Gemini for Home adds personal memory and pet-finding capabilities](https://www.online-tech-tips.com/gemini-for-home-personal-memory-pet-finding/)
31. [Google Gemini Unveiled: Top 5 Breakthroughs Reshaping AI Voice and Smart Home Ecosystems - Applying AI](https://applyingai.com/2026/06/google-gemini-unveiled-top-5-breakthroughs-reshaping-ai-voice-and-smart-home-ecosystems/)
32. [Gemini for Home review: grade and verdict](https://botgrades.com/gemini-for-home-review/)
33. [Gemini for Home US monthly plans: \$10 for voice memory, \$20 to search camera history with it on speakers and displays](https://runtimewire.com/article/gemini-for-home-us-monthly-plans-10-for-voice-memory-20-to-search-camera-history)
34. [Think twice about upgrading to Gemini for Home – it’s getting some tasks ‘absolutely wrong’ and is full of bugs](https://www.techradar.com/home/smart-home/think-twice-about-upgrading-to-gemini-for-home-its-getting-some-tasks-absolutely-wrong-and-is-full-of-bugs)
35. [How to get Gemini for Home: the free steps, the Premium catch](https://talkwithtech.com/how-to-get-gemini-for-home/)
36. [Apple's 'HomePad' Now Rumored to Launch Even Later Than Expected - MacRumors](https://www.macrumors.com/2026/03/06/homepad-now-rumored-to-launch-even-later/)
37. [Apple Delays HomePad Again As New Siri Isn't Ready Yet - Smartprix](https://www.smartprix.com/bytes/apple-delays-homepad-again-as-new-siri-isnt-ready-yet/)
38. [Apple reportedly launching HomePad smart home hub on October 13](https://www.theapplepost.com/2026/09/30/72830/apple-reportedly-launching-homepad-smart-home-hub-on-october-13/)
39. [Apple Smart Home “HomePad” Set To Launch October 13](https://www.forbes.com/sites/paullamkin/2026/10/01/apple-smart-home-homepad-set-to-launch-october-13/)
40. [Apple Delays Smart Home Display to Fall, Waiting on Siri AI](https://www.techbuzz.ai/articles/apple-delays-smart-home-display-to-fall-waiting-on-siri-ai)
41. [Matter 1.5 Cameras and Doorbells: Smart Home Security in 2026](https://the-gadgeteer.com/2026/06/03/matter-1-5-cameras-doorbells-home-security-2026/)
42. [Ballie - Samsung AI companion robot](https://baike.baidu.com/en/item/Ballie/4157176)
43. [There are now over 250,000 Active Home Assistant Installations (Home Assistant Analytics) - Social - Home Assistant Community](https://community.home-assistant.io/t/there-are-now-over-250-000-active-home-assistant-installations-home-assistant-analytics/610387)
44. [2 million homes strong - State of the Open Home 2025 - Blogs - Home Assistant Community](https://community.home-assistant.io/t/2-million-homes-strong-state-of-the-open-home-2025/878546)
45. [Ollama - Home Assistant](https://www.home-assistant.io/integrations/ollama/)
46. [OpenAI - Home Assistant](https://www.home-assistant.io/integrations/openai_conversation/)
47. [Model Context Protocol Client - Home Assistant](https://www.home-assistant.io/integrations/mcp/)
48. [Matter - Home Assistant](https://rc.home-assistant.io/integrations/matter)
49. [Thread - Home Assistant](https://www.home-assistant.io/integrations/thread/)
50. [Home Assistant + llama.cpp: Fully Local LLM Voice, Measured (2026)](https://techfuelhq.com/tutorials/home-assistant-local-llm-voice-2026/)
51. [Home Assistant AI voice with a local LLM: what works in 2026](https://botmonster.com/smart-home/build-private-local-ai-voice-assistant-2026/)
52. [What Is Matter? The Matter Smart Home Standard Explained](https://mattercatalog.com/what-is-matter)
53. [Matter 1.5 Arrives](https://matter-smarthome.de/en/development/matter-1-5-arrives-bringing-long-awaited-cameras/)
54. [Wi-Fi 7 and Thread: A Mesh Network Harmony - IEEE Spectrum](https://spectrum.ieee.org/mesh-network-interoperable-thread)
55. [The Matter Standard in 2026](https://matter-smarthome.de/en/development/the-matter-standard-in-2026-a-status-review/)
56. [Thread (network protocol)](<https://en.wikipedia.org/wiki/Thread_(network_protocol)>)
57. [The Verge on X: "It could be 2026 before all your Thread border routers work together https://t.co/ibuHIsY0ZL" / X](https://x.com/verge/status/1933296643539153187)
58. [Matter over Thread Problems in 2026: What Actually Works - Mrs. Technology](https://mrs.technology/matter-over-thread-problems-2026/)
59. [Articles by Jennifer Pattison Tuohy's Profile](https://muckrack.com/jp2e/articles)
60. [Home Assistant 2026.8: Is Local AI Voice Ready to Replace Cloud?](https://www.privacysmarthome.com/guides/home-assistant-2026-8-local-ai-voice-ready-replace-cloud-2026/)
61. [Best Local LLM for Home Assistant (2026): Model Picks](https://vdf.ai/blog/best-local-llm-for-home-assistant/)
62. [Home Assistant Local LLM: Ollama Setup Guide (2027)](https://www.aitooldiscovery.com/how-to/home-assistant-local-llm)
63. [Local LLM for Home Assistant 2026: Ollama & Home-LLM](https://www.promptquorum.com/smart-home/local-llm-smart-home-complete-guide)
64. [1X NEO Home Robot: What \$20,000 Buys Before Deliveries - Technology Org](https://www.technology.org/2026/11/21/1x-neo-home-robot-what-it-can-do-2026/)
65. [1X NEO Delivery Date (2026), \$20,000 Price + Buy vs Subscribe](https://physicalailab.io/en/1x-neo-price-preorder-delivery-status/)
66. [1X Technologies NEO: specs, price and status · ShinyMetal](https://shinymetal.bot/robots/1x-neo)
67. [Sunday raises \$165M at \$1.15B valuation to put household robots in real homes](https://dealroom.co/news/126763-sunday-raises-165m-at-1-15b-valuation-to-put-household-robots-in-real-ho/)
68. [Sunday Robotics Hits \$1.15B Valuation on \$165M Series B](https://www.founderland.ai/articles/sunday-robotics-hits-115b-valuation-on-165m-series-b-mnbjux3f)
69. [Sunday Robotics Raises \$165M, Hits \$1.15B Valuation](https://biped.news/article/sunday-robotics-165m-series-b-unicorn)
70. [The \$60 Million Bet That What Comes After Roomba…](https://maticrobots.com/blog/the-usd60-million-bet-that-what-comes-after-roomba-is-matic)
71. [Home robots funding tracker (90+ deals)](https://newmarketpitch.com/blogs/news/home-robotics-list-deals)
72. [IROBOT CORP - Form 8-K - FY2025](https://www.sec.gov/Archives/edgar/data/1159167/000119312525318337/d97115dex991.htm)
73. [iRobot Bankruptcy: Chapter 11, Picea Acquisition, and the Strategic Failure Behind Roomba's Collapse](https://theroboticlife.com/irobot-bankruptcy/)
74. [Roomba maker iRobot gets cleaned out in Chapter 11](https://www.theregister.com/2025/12/15/irobot_chapter_11/)
75. [Roomba maker files for bankruptcy, weighed down by debt and tariffs](https://npr.org/2025/12/15/nx-s1-5644772/tariffs-roomba-irobot-bankruptcy)
76. [Amazon discontinues Astro for Business robot security guard to focus on Astro home robot](https://www.geekwire.com/2024/amazon-discontinues-astro-for-business-robot-security-guard-to-focus-on-astro-home-robot/)
77. [Amazon ends its corporate security robot service 'Astro for Business' after just seven months, revealing its intention to focus on home monitoring robot business - GIGAZINE](https://gigazine.net/gsc_news/en/20240704-amazon-astro-security/)
78. [Samsung Ballie](https://therobotshq.com/products/samsung-ballie/)
79. [Sensi.AI Raises \$45M Series C for AI Senior Care Solutions](https://inforcapital.com/news/sensiai-secures-45-million-series-c-to-revolutionize-senior-care-with-ai/)
80. [Sensi.AI Raises \$31M Series B from Insight and Zeev to Monitor Seniors 24/7 - TechBrunch](https://techbrunch.co/sensi-ai-raises-31m-series-b-from-insight-and-zeev-to-monitor-seniors-24-7/)
81. [Sensi AI Expands Senior Home Monitoring as Aging-in-place Demand Surges In - Business 2.0 News](https://business20channel.tv/sensi-ai-expands-senior-home-monitoring-as-aging-in-place-demand-surges-in-16-06-2026)
82. [Sensi.ai's always-on microphones spread to 80% of North American home care networks — AI Chat Daily](https://www.aichatdaily.com/ai-business/sensi-ai-s-always-on-microphones-spread-80-north)
83. [Home Assistant（An open source, community-driven home automation platform）\_Baiduwiki](https://baike.baidu.com/en/item/Home%20Assistant/8286064)
84. [Home Assistant](https://en.wikipedia.org/wiki/Home_Assistant)
85. [Homey is now Matter 1.5 certified](https://homey.app/en-se/news/homey-matter-1-5-certified/)
86. [Homey (smart hub)](<https://en.wikipedia.org/wiki/Homey_(smart_hub)>)
87. [Base Power Announces \$1B Series D and Launches Base Core, First-of-its-Kind Home Battery Built in the United States](https://www.businesswire.com/news/home/20260803203117/en/Base-Power-Announces-$1B-Series-D-and-Launches-Base-Core-First-of-its-Kind-Home-Battery-Built-in-the-United-States)
88. [Base Power - The Infinite Unknown](https://www.jaredwatkins.com/research/energy/batteries/base-power/)
89. [Base Power raises another \$1 billion as home batteries spread across Texas and Illinois](https://finance.yahoo.com/energy/articles/power-raises-another-1-billion-055500006.html)
90. [Base Power Stock, Valuation & IPO Outlook 2026 — IPO CLUB](https://www.ipo.club/deals/base-power)
91. [How Smart Sensors Are Changing Insurance in 2025](https://www.bitcornpro.com/2025/08/how-smart-sensors-are-changing.html)
92. [Smart Home Insurance - Best Proven Guide (2026)](https://homeinsureguide.com/smart-home-insurance/)
93. [What happened to the Amazon Astro home robot. Offbrand Human](https://www.offbrandhuman.com/blog/amazon-astro-home-robot-what-happened)
94. [SMARTRENT ANNUAL REPORT SMARTRENT, INC. 6811 E. Mayo Blvd, Fourth Floor](https://materials.proxyvote.com/Approved/83193G/20260318/AR_628262.PDF)
95. [www.businesswire.com](https://www.businesswire.com/news/home/20260304435601/en)
96. [SmartRent Earnings Call Highlights Growth and Profitability - TipRanks.com](https://www.tipranks.com/news/company-announcements/smartrent-earnings-call-highlights-growth-and-profitability)
