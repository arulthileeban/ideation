# Beyond Chat and Screens: Where AI Interfaces and AI Devices Can Support a Startup (December 2026)

- **Space:** ai-interfaces
- **Date:** 2026-12-16
- **Type:** domain evaluation
- **Status:** draft

## Summary
- Chat is not being replaced. People will keep using it to ask questions, while new kinds of AI interface are added alongside it. Two kinds earn real money. The first is AI embedded in existing tools: GitHub Copilot had 50M users (July 2026), and Bloomberg reported on 21 May 2026 that Cursor's annualized revenue hit $3B in late April. The second is ambient capture that turns talk into a finished artifact: Plaud has sold more than 2M recorders and has more than $100M in subscription ARR, and Abridge is in more than 300 health systems. Among new devices, camera/audio glasses sold as phone accessories are the one form factor that sells: Meta and EssilorLuxottica sold more than 7M pairs in 2025. Standalone "AI-first" devices have failed. A startup can win with vertical software. It should capture spoken and visual context from hands-busy work and write the result into the buyer's system of record. It should run on phones and platform-owned glasses, earbuds and recorders rather than on its own hardware.
- The hypotheses partly hold, but they point at the wrong blocker. Chat fits "asking" (49% of ChatGPT messages) and fails at capture and long multi-step work. Screens are not the limit for most people; the phone absorbs most new features, and successful wearables are phone accessories. Agent access is improving fast: the official MCP Registry listed 64,935 servers in November 2026, and agents now beat the human baseline on OSWorld-Verified. Reliability on long workflows is still poor: the best result on OSWorld 2.0 is 20.6–44% full completion, depending on the source. The binding constraints are now different. Long multi-step tasks are unreliable. Recording bystanders runs into legal and social limits (EU regulators and Dutch courts are acting now). And distribution is controlled by Apple, Google, Meta and Amazon.
- Best-evidenced buyers, in order of evidence strength:
  - Clinical and nursing documentation (paying, measured, crowded at the physician end).
  - Field service and warehouse frontline work (paying for hands-free tools for years, with weak AI tooling).
  - Professionals who record in-person conversations (proven willingness to pay, weak write-back into work systems).

  Consumers paying for new AI devices is the weakest buyer case, and companies needing bystander-privacy and consent infrastructure is an emerging but small one.

## Question
Should a startup build new ways for people to use AI, either interfaces beyond chat or new AI-centred devices? If so, which buyer and problem should it start with? Three hypotheses were tested:
1. Chat is the wrong interface for most work.
2. Screens (phones and laptops) are the wrong form factor for AI that is always available and aware of context.
3. Software isn't agent-ready, and that caps what any new interface or device can deliver.

Out of scope: tools for supervising agents, apps generated per user and overlays that modify existing apps, and the speech-technology stack itself.

## Findings

### 1. Is chat actually the wrong interface?

**Chat's usage is enormous and still growing. It is "good enough" for asking, not for doing.**
- OpenAI reported more than 900M weekly active users on 27 Feb 2026. Several trackers report a figure of 1.2B weekly users, shown at DevDay on 29 Sep 2026.\[1\] I could only verify the 1.2B through secondary reporting (Engadget's live blog, as cited by trackers), so treat it as company-stated and secondhand.
- OpenAI's figure of more than 50M consumer subscribers (Feb 2026) implies roughly 4–6% of weekly users pay.\[2\]
- Pew (survey of 5,119 US adults, 17–23 Feb 2026, published 17 Jun 2026, as reported by Unite.AI) found that 49% of US adults had ever used AI chatbots and 24% use them daily.\[3\] So even at peak hype, about half of US adults do not use chat at all.

**What people use chat for.** The best data is the NBER working paper 34255 by OpenAI and Harvard researchers (Sept 2025; about 1.1M sampled conversations, May 2024–June 2025):
- Practical Guidance (~29%), Seeking Information (~24%) and Writing (~24%) together make up about 77–80% of messages.\[4\]\[5\]
- 49% of messages are "Asking", 40% are "Doing" and the rest are "Expressing".\[6\]
- Non-work use grew from 53% to more than 70% of messages.\[7\]
- Coding is only about 4% of consumer messages.\[8\]\[9\]
- About two-thirds of Writing messages ask the chatbot to edit, critique or translate existing text (OpenAI/NBER, as reported by CNBC, Sept 2025).

Interpretation: chat's strongest role is that of an advisor. The "Doing" share is where chat is a poor container. The output (a document, code, a booking) lives somewhere else, and the user has to copy it across or re-prompt.

**Where chat fails.** This is supported by product data rather than by survey:
- **Capture.** Chat assumes the user will write down their context. Plaud's growth is evidence that people pay to skip that step: it sold more than 2M devices by June 2026 and nearly half of owners upgrade to paid plans (Plaud, via TechCrunch).\[10\]\[11\]
- **Long multi-step and visual tasks.** On OSWorld 2.0 (108 professional workflows, median human time about 1.6 hours), the best configuration reported by the benchmark authors fully completes 20.6% of tasks (partial score 54.8%).\[12\] A tracker reports a best official full completion of 44% as of 1 Oct 2026.\[13\] The sources conflict and both are low.
- **Discoverability.** Amazon says Alexa+ engagement rises week by week as users "learn and discover more of what it can do."\[14\] Even a successful voice assistant still teaches users what it can do one feature at a time.

**Which interfaces other than chat have real usage. Measured usage, not demos:**

| Interface pattern | Measured usage (dated) | Note |
| --- | --- | --- |
| AI inside existing tools (code) | GitHub Copilot: 50M users (Microsoft FY26 Q4 call, 29 Jul 2026); 4.7M paid subscribers (Jan 2026). Cursor: ~$1B ARR (Nov 2025) → $2B (Feb 2026) → $3B annualized revenue in late April 2026 (Bloomberg, 21 May 2026, anonymous source; Forbes later reported >$4B) | Cursor figures come from press reports, not filings. Strongest evidence in the whole space that task-shaped interfaces monetize |
| Ambient capture → artifact (clinical) | Abridge: 300+ health systems (company, Sept 2026); reported >$100M ARR; ambient-scribe market reached $600M in 2025, up 2.4x year on year (Menlo Ventures, Dec 2025) | ARR is an estimate. Time savings are modest (see §2) |
| Ambient capture → artifact (consumer/prosumer) | Plaud: 2M+ devices, >$100M subscription ARR (June 2026); Bloomberg reported $250M ARR and a $500M 2026 sales target\[15\]\[16\] | Two figures conflict: $100M is software ARR, $250M probably includes hardware. Company-reported, not audited\[17\] |
| Voice assistant rebuilt on LLMs | Alexa+: "tens of millions" of users (Feb 2026); 2–3× more conversations than the old Alexa; Amazon later cited "hundreds of millions of customers now using new Alexa experiences" (Q2 2026 results, includes shopping)\[14\]\[18\] | Amazon does not disclose paid Alexa+ subscribers.\[18\] The metrics are engagement and shopping lift |
| Smart glasses (voice + camera) | 7M+ Meta/EssilorLuxottica units sold in 2025 (EssilorLuxottica FY2025 results, 11 Feb 2026)\[19\]\[20\] | Sales, not usage. Meta's CTO claims strong retention but gave no figure\[21\] |
| Canvases/artifacts, generated UI | No credible public usage data found | Not tested by my searches. Treat as demo-stage evidence |

### 2. Interaction patterns beyond chat

| Pattern | Adoption evidence | Problem solved | Who builds it | Unsolved |
| --- | --- | --- | --- | --- |
| AI embedded in existing tools | Strongest of all: Copilot 50M users, Cursor $3B annualized revenue (Bloomberg, May 2026), Microsoft Dynamics 365 Field Service now bundles Copilot at $105/user/month | No context switch, and the output lands where the work happens | Microsoft/GitHub, Anysphere, Anthropic (Claude Code), every SaaS incumbent | The incumbent owns the tool, so startups need a new workflow surface (Cursor forked an editor) or a vertical the incumbent neglects |
| Ambient / proactive capture | Abridge 300+ systems; Plaud 2M devices; JAMA 2026 study of 8,581 clinicians put marginal E/M revenue at $167.37 per adopting clinician per month (reported via secondary summary)\[22\] | Removes typing and note-taking, and creates billable documentation | Abridge, Microsoft DAX, Ambience, Plaud, voize (nursing), Meta (bought Limitless), Amazon (bought Bee)\[23\]\[24\] | Measured time savings are small: Abridge pre-post study 0.95 min per note (−18.6%); RCT 23–41 s per visit (as cited by a vendor).\[25\]\[26\] Consent; hallucinated notes |
| Real-time voice and multimodal | Alexa+ engagement 2–3× old Alexa; glasses sales; Gemini now powers Siri (Apple–Google deal announced Jan 2026)\[27\]\[28\] | Hands-busy and eyes-busy situations | OpenAI, Google, Amazon, Apple, Meta | Latency, and errors in noisy places. Personalized Siri slipped from iOS 26.4 (Feb 2026 reports).\[29\] I could not confirm that it had fully shipped by Dec 2026 |
| Memory and personal context | Alexa+ asks users for docs, email and calendar;\[30\] Siri's new version promises personal context;\[31\] ChatGPT has memory | Less re-explaining | Platforms | Trust. This layer belongs to platforms, which hold the data |
| Generated / dynamic UI, canvases | MCP is now the plumbing (64,935 registry servers, Nov 2026); no usage figures for generated UI found | Fixes chat's poor fit for visual and structured output | OpenAI (apps in ChatGPT, renamed "plugins" July 2026 per Wikipedia), Anthropic, Google\[32\] | No adoption data. Treat it as promising but unproven |

### 3. New devices

**AI-first devices launched since 2023:**

| Device | Price | Outcome (dated) | Why |
| --- | --- | --- | --- |
| Humane AI Pin | $699 + $24/mo\[33\] | ~10,000 shipped against a 100,000 first-year target, more than $1M in returns, and only ~7,000 still with customers (The Verge, 7 Aug 2024, citing internal data that Humane said contained "inaccuracies"). HP bought assets for $116M (18 Feb 2025); servers off 28 Feb 2025; devices bricked | Replaced the phone instead of complementing it; heat, latency, projector UI; subscription; could act in very few services |
| Rabbit r1 | $199 | ~100,000–130,000 sold; ~5,000 daily users by Sept 2024 (founder; later disputed as ~20,000 DAU); no r2; by Sept 2026 Rabbit had pivoted to OS3 desktop agent software\[34\]\[35\] | The "large action model" could only transact with about seven services.\[36\] A clear case of software not being agent-ready |
| Limitless Pendant | $99 | Meta acquired Limitless on 5 Dec 2025; sales stopped the same day; Limitless's site did not resolve on 14 Dec 2026 (reported)\[37\] | Acqui-hire. The pendant form factor is being absorbed into glasses\[38\] |
| Bee (pendant) | — | Acquired by Amazon in July 2025 (reported)\[24\] | Same pattern of absorption |
| Plaud Note / NotePin | ~$159–189 + $100–240/yr | 2M+ units, >$100M subscription ARR, profitable without VC (Forbes and company, 2025–26)\[15\]\[17\] | One job (recording meetings), attaches to the phone, buyers are professionals, revenue from subscriptions |
| Ray-Ban/Oakley Meta | $299–499 | 2M sold Oct 2023–Feb 2025; 7M+ in 2025\[20\] | Desirable as eyewear first; camera, audio and AI as bonus features; retail through EssilorLuxottica |
| Meta Ray-Ban Display | $799 ($999 Rx)\[39\] | Waitlists "well into 2026"; international rollout paused 6 Jan 2026; reviews mixed (The Verge 5/10, Engadget 76/100, per aggregator)\[40\]\[41\] | Monocular 600×600 display, ~6 h battery, 69 g, narrow prescription range\[40\] |
| Google/Samsung "Intelligent Eyewear" | from $395 (Warby Parker), $449–489 (Gentle Monster)\[42\] | On sale 10 Dec 2026; no display; Gemini; demos in 350+ Warby Parker stores\[43\]\[44\] | Too new for any sales data |

**Are smart glasses different? Yes, for three reasons the evidence supports:**
1. They replace something people already wear (eyewear) rather than adding a new object.
2. They are sold through optical retail with fashion brands. EssilorLuxottica is the moat, not the chip.
3. They complement the phone instead of trying to replace it.

Market size:
- IDC: Q1 2026 display-less shipments of ~2.25M units, up 167% year on year.\[45\]
- IDC forecasts 13.6M smart glasses in 2026, a $5.1B market, with ASP ~$376 falling to ~$229 by 2030.\[45\]\[46\]
- Meta held 69–84% share in Q1 2026 (IDC vs Counterpoint, measured on different bases).\[47\]

The caveats: the evidence is sales, not daily use; privacy enforcement is rising (§5); and display glasses are still early adopter products.

**What the big platforms are doing:**
- **Meta:**
  - Ray-Ban/Oakley Meta glasses, the Display model with the Neural Band, and the Limitless acquisition.\[38\]\[41\]
  - Talks reported in January 2026 on raising production capacity to 20M+ units.\[48\]
- **Google and Samsung:**
  - Android XR glasses (audio and camera now, display glasses later).\[49\]
  - Gemini also powers Siri. Bloomberg's Mark Gurman reported in Nov 2025 that Apple pays roughly $1B per year for a custom 1.2-trillion-parameter Gemini model (Apple declined to comment on terms).
- **Apple:**
  - LLM-based Siri on top of the App Intents framework.\[50\]\[51\]
  - Apps that don't declare intents are invisible to Siri.\[31\]\[50\]
  - Apple's own glasses plans were not verified here.
- **Amazon:**
  - Alexa+ is free with Prime (or $19.99/mo without it), available to all US users since 4 Feb 2026, plus Alexa.com.\[18\]\[30\]\[52\]
  - It has signalled "personal mobile devices"\[53\] and bought Bee.
- **OpenAI:**
  - Bought Jony Ive's io for ~$6.4–6.5B in stock (May 2025).\[54\]\[55\]
  - On 11–12 Dec 2026 it confirmed to Fortune that the first device will not be unveiled in 2026; the first look moves to 2027. The design reportedly froze by July 2026.\[56\]\[57\]
  - Bloomberg reports a screenless, speaker-like device built around the "Dots" agent. This is unconfirmed.\[57\]
  - The "io" name was dropped after a trademark dispute, and Apple is suing over trade secrets.\[57\]\[58\]

**Does the phone absorb these features?** Mostly yes:
- Every winning device is a phone accessory: glasses pair to the phone, and Plaud's card sticks to the back of it.
- Every failure tried to replace the phone (Humane) or duplicate it (Rabbit).
- Apple and Google are putting agent features into the OS (Siri with App Intents, Gemini). That leaves standalone devices only jobs the phone cannot do while it is in a pocket: capture that is always available, a camera at eye level, or hands-free use.

**What the stall of smart speakers teaches.** Amazon has sold 600M+ Alexa devices, yet it does not disclose Alexa revenue, and Alexa+ is given away to drive Prime and shopping: Amazon says Alexa+ users sign up for Prime at a ~25% higher rate and spend more than 40% more per order.\[18\]\[59\] Lessons:
1. Voice-only interfaces are hard to discover.
2. Ambient devices earn money indirectly, through commerce or ecosystem lock-in, rather than as products.
3. A good model fixes conversation quality but not the business model.

A startup cannot afford the indirect model that Amazon uses.

### 4. Is "software isn't agent-ready" the hidden blocker?

**It was the main blocker for 2024's devices; it is fading for the integration layer and still binding for reliability.**
- **Evidence it mattered:**
  - Rabbit's LAM could transact with about seven services at six months.\[36\]
  - Humane's pin could do little beyond answering questions.
  - Both failures were partly about this.
- **Tool protocols:**
  - Anthropic donated MCP to the Linux Foundation's Agentic AI Foundation on 9 Dec 2025, when SDK downloads were at 97M+ per month.\[60\]
  - The official MCP Registry listed 64,935 servers on 15 Nov 2026, up from "close to two thousand" in Nov 2025 (as compiled by a tracker from the registry API).\[61\]
  - Other registries report 11,000–23,000 depending on how strictly they curate.\[62\]
  - Fewer than 5% of servers earn revenue (secondary estimate).\[63\] Quantity is not the same as quality.
- **OS hooks:**
  - Apple is pushing developers from SiriKit to App Intents.\[51\]
  - Apps without declared intents cannot be driven by the new Siri.\[31\]\[50\]
  - This makes the phone OS, not a startup device, the natural agent surface for consumer apps.
- **Computer-use agents:**
  - Best on the original OSWorld was 12.24% in April 2024. Agent S scored 72.6% by Dec 2025, passing the 72.36% human baseline.\[64\]
  - The top OSWorld-Verified leaderboard entry is 90.19% (July 2026).\[13\]
  - On the longer OSWorld 2.0, full completion is 20.6% (authors) to 44% (best official entry per a tracker).\[12\]\[13\]
  - Agents also take longer than humans (OSWorld-Human).\[65\]
  - Translation: short GUI tasks work, while hour-long professional workflows fail most of the time.

**What would have to be true for a screenless interface to complete real tasks?**
1. The target services expose agent-callable actions (MCP, App Intents or APIs) with authentication handled once.
2. The task is short or has a clear check.
3. There is a cheap confirmation step. A voice "yes" works for low-stakes tasks; anything costly needs a glance at a screen.
4. Errors can be reversed.

Booking and shopping meet 1–3 only partly: Amazon has 400M+ Alexa for Shopping customers\[59\] because Amazon owns the store. Work tools meet them best when the agent writes into a system of record (EHR, field-service platform, CRM) that a human reviews later.

**Verdict on whether this is the hidden blocker:** Partly. The categories that have succeeded (scribes, recorders, glasses) mostly do not need to act in third-party apps. They produce an artifact or capture media. So agent-readiness is not why consumer AI devices are stalling now. The bigger constraints are reliability on long tasks, bystander privacy, and the fact that platforms own both the phone OS and the glasses.

### 5. Constraints

- **Privacy and social acceptance:**
  - The EDPB adopted Statement 1/2026 on smart glasses on 13 Oct 2026.\[66\]\[67\] It is non-binding but sets out these positions:\[68\]
    - Recording indicators should be on by default and hard to disable.\[68\]\[69\]
    - Manufacturers cannot shift GDPR duties onto wearers.\[70\]\[71\]
    - Bystander consent is hard to obtain, and AI training on footage is hard to justify.\[69\]
    - Facial or voice recognition in public is high risk.\[68\]
  - The Dutch Data Protection Authority found recording lights easy to manipulate (Nov 2026).\[72\]\[73\]
  - Optician chain Hans Anders suspended sales in October 2026.\[73\]
  - Dutch consumer and rights groups asked an Amsterdam court on 26 Nov 2026 to halt sales; a ruling is due by 24 Dec 2026.\[74\]\[75\]
  - Germany's consumer federation vzbv sued on 24 Nov 2026.\[76\]\[77\]
  - Norway said it would propose a temporary ban in selected public places (Oct 2026, reported).\[68\]
  - Meta faces proposed US class actions.\[78\]
- **Recording-consent law in the US:**
  - The Reporters Committee for Freedom of the Press counts about 11 states requiring all-party consent: CA, DE, FL, IL, MD, MA, MI, MT, NH, PA, WA.\[79\]\[80\]
  - Four more are split (MO, OR, CT, NV), and Hawaii and Maine are partial cases.\[79\]\[81\]
  - Other counts give 13–15 states.\[82\]\[83\]
  - Always-on audio capture has to handle consent by state.
- **Battery, heat, latency:**
  - Meta Ray-Ban Display gets about 6 hours of mixed use at 69 g.\[40\]
  - Reviewers flag gesture and navigation flakiness.\[84\]
  - Humane's heat and latency problems were central to its reviews.\[85\]
  - The FT reported in Oct 2025 that compute, always-listening privacy and the assistant's personality were problems for OpenAI's device.\[86\]
- **Inference cost:**
  - Abridge and Plaud charge recurring fees that cover cloud transcription and LLM costs: Plaud Pro $99.99/yr, Unlimited $239.99/yr.\[87\]
  - Rabbit's one-time $199 with no subscription is a cautionary contrast.\[34\]
  - OpenAI's device delay is reportedly tied in part to compute allocation, with Pro subscribers likely to get it first.\[56\]
- **Hardware economics:**
  - The industry ASP of $376 (2026) is falling toward $229 (IDC), so margins will tighten.\[45\]
  - Distribution through optical retail is a moat: EssilorLuxottica for Meta, and Warby Parker's 350+ stores for Google.\[44\]
  - Plaud shows the profitable route: a cheap capture device with subscription attach. The ARR figures are company-reported.\[11\]\[17\]
  - Humane, by contrast, sold its assets for $116M after an expensive build.\[88\]

### 6. Market map and buyers

**Software:**
- Coding: GitHub Copilot, Cursor, Claude Code.
- Ambient clinical: Abridge ($5.3B valuation, ~$830M raised by June 2026; VA multi-award ambient contract with a $775.72M ceiling across all vendors), Microsoft DAX/Dragon Copilot (more than 600 health systems and 100,000+ clinicians over 18 months, per Microsoft VP Joe Petro, Feb 2026), Ambience, Heidi ($340M in Sept 2026, $900M valuation), Suki.
- Nursing: voize.
- Agent protocols: MCP (Linux Foundation).
- Frontline: TeamViewer Frontline, Augmentir, Microsoft Dynamics 365 Field Service ($105/user/month with Copilot, Remote Assist and Guides; $50 contractor licence).\[89\]\[90\]

**Hardware:**
- Meta/EssilorLuxottica; Google/Samsung/Warby Parker/Gentle Monster; Plaud; RealWear (reported 70,000+ units and 5,000+ customers, secondary; Arc 3 ~$2,950);\[91\]\[92\] Vuzix (warehouse orders: ~$1M in Q4 2025 from an unnamed online retailer, $500K reorder from Augmex).\[93\]\[94\]
- Exits since 2023: Humane→HP ($116M), Limitless→Meta, Bee→Amazon, io→OpenAI (~$6.5B).\[55\]\[88\]
- Wind-downs and pivots: Rabbit (to software).

**Comparing payers** (reachable market = buyers × plausible annual spend; these are my estimates and the assumptions are stated):

| Payer | Evidence they pay | Reachable-market estimate | Assumptions |
| --- | --- | --- | --- |
| Consumers (new AI device) | Weak. Humane and Rabbit failed; glasses sell but Meta and Google own the category | Not addressable for a startup device; software add-ons only | Platform-controlled app stores and assistants |
| Professionals recording in-person conversations | Strong. Plaud 2M devices, about half on paid plans\[10\] | US+EU: 5–15M target professionals × $100–300/yr ≈ $0.5–4.5B | Sales, advisory, legal, real estate, consulting roles. Price anchored to Plaud's tiers |
| Clinicians (physicians) | Strong, but saturated by Abridge, Microsoft and others | Scribe market reached $600M in 2025, up 2.4x year on year (Menlo Ventures, Dec 2025) | Health-system contracts dominate |
| Nurses / long-term and home care | Emerging (JMIR 2026 voize study; UW Health nursing trial underway)\[95\]\[96\] | US: 1–3M nursing documenters × $300–900/yr ≈ $0.3–2.7B | Assumes facility-paid seats priced below physician scribes |
| Field service / warehouse frontline | Long-standing: DHL ~1,500 users at 25 sites; Coca-Cola HBC 1,000+ pickers; D365 at $105/user/month\[89\]\[97\] | 1–3M field technicians in US/EU × $600–1,300/yr ≈ $0.6–3.9B (software only) | Technician count is my assumption, not sourced. Price anchored below the D365 full licence |
| Companies building AI products (consent and privacy SDK) | Emerging; driven by regulation (EDPB, Dutch case) | 500–5,000 device and app makers × $20–200K/yr ≈ $10M–1B | Highly uncertain. Platforms may ship this natively |

**Horizontal or vertical?** The evidence points to vertical. Every non-chat product earning nine figures is tied to one workflow and one system of record: code (Cursor), clinical notes (Abridge), meeting notes (Plaud). Horizontal assistants and devices belong to platforms with distribution, and even they monetize indirectly (Alexa). Start vertical, own the write-back into the system of record, and stay agnostic about hardware.

## Hypothesis verdicts

1. **"Chat is the wrong interface for most work": partly confirmed.**
   - Against: chat dominates asking. It has 0.9–1.2B weekly users, and 49% of messages are advice-seeking.
   - For: for "doing" work, the products making money are task-shaped. AI is embedded in editors (Copilot at 50M users, Cursor at $3B annualized revenue per Bloomberg) or captures context without prompts (Abridge, Plaud).
   - Refinement: chat is a fine default for questions. It is the wrong container for work whose output lives in another system.
2. **"Screens are the limit": mostly rejected as stated.**
   - Standalone screenless devices failed: Humane was bricked after ~10K units shipped (only ~7K still with customers, per The Verge), and Rabbit had ~5% daily use.
   - The device that worked, glasses (7M+ in 2025), succeeds as a phone accessory and as eyewear.
   - Phone OSes are absorbing agent features: Siri with App Intents and Gemini, and Alexa+.
   - Screens are a limit only in hands-busy or eyes-busy work and for capture that is always available. That is a vertical niche, not a general replacement.
3. **"Software isn't agent-ready": partly confirmed, but not the hidden blocker today.**
   - It helped kill 2024 devices: Rabbit could reach about seven services.
   - Agent access has grown quickly: 64,935 MCP Registry servers, App Intents, and OSWorld-Verified scores above the human baseline.
   - Long workflows still mostly fail: 20.6–44% on OSWorld 2.0.
   - The categories that succeeded mainly produce artifacts rather than taking actions.
   - The real blockers are three: reliability on long tasks, bystander privacy and consent, and platform control of distribution.

## Assessment
| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Potential | Medium (high for vertical capture-to-system-of-record software; low for a new consumer AI device) | Proven payers: Plaud >$100M subscription ARR, Abridge 300+ systems, frontline vision-picking deployments with measured 15–30% productivity gains.\[98\]\[99\] Device revenue concentrates with Meta (69–84% share) and the platforms | Medium |
| Entry difficulty | High for hardware; medium for vertical software | Hardware means competing with Meta, Google, Samsung and OpenAI and their retail channels, against falling ASPs. Software faces incumbents (Microsoft D365 Copilot, Abridge, Epic), but nurse, field and prosumer workflow write-back is less served | Medium |
| Founder fit | Unknown | Not assessed: no founder information provided | — |

## Buyer/problem opportunities
| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
| --- | --- | --- | --- | --- |
| For field-service technicians at mid-market equipment OEMs and service contractors, when diagnosing and closing a job on site | Looking up manuals and history, calling experts and writing the job report keep hands off the work and cause repeat visits and unbilled time. Today they use phone + PDF manuals, Teams calls, RealWear + Remote Assist, or D365 Field Service at $105/user/month | A hardware-agnostic voice and camera copilot that runs on the phone, earbuds or $395–499 consumer glasses. It retrieves OEM manuals and asset history and writes the work order and parts list into the field-service platform (ServiceTitan, D365, Salesforce) via API/MCP | Consumer glasses at $299–499 with cameras now ship in volume (13.6M forecast for 2026). MCP makes FSM integration cheaper. Agents are reliable on short, verifiable tasks | Microsoft or ServiceTitan bundling the copilot natively. Glasses platforms limiting third-party camera access. Proving fewer repeat visits |
| For nurses and aides in long-term, home and post-acute care, when documenting care during a shift | Charting takes time away from residents and patients; about 70% of voize users self-report saving 16–30 minutes per shift.\[96\] Today they use typing at stations, paper and end-of-shift charting | A voice-first documentation assistant that writes structured entries into long-term-care and home-health EHRs (PointClickCare, WellSky, etc.), with German/EU voize-style evidence replicated in the US | Physician scribes have proved the model and payers are paying attention. The nursing segment is underserved. A JMIR 2026 time-motion study and a UW Health nursing trial (2026) show demand\[96\]\[100\] | Abridge, Microsoft or Epic extending to nursing. Thin facility budgets. Bystander and patient consent |
| For field sales reps, financial advisors and real-estate agents, when holding in-person client conversations | Notes, CRM updates and compliance records get typed up afterwards or skipped, leaving incomplete CRM records and compliance exposure. Today they use Plaud/Otter recordings plus manual CRM entry | A consent-aware capture app (phone-first, compatible with Plaud and glasses) that extracts actions and writes to the CRM and compliance archive (Salesforce, Wealthbox, Redtail) with an approval step | Plaud has shown willingness to pay (2M devices, ~half paid). Capture is commoditizing, so the value moves to write-back | Plaud adding vertical workflows (it already has an API and AutoFlow). State all-party consent laws. Platform assistants doing CRM write-back |
| For companies building camera or microphone wearables and apps, when shipping in the EU and in US all-party-consent states | Regulators want default-on, tamper-resistant indicators and limits on processing bystander data.\[71\] Non-compliance risks sales bans (Dutch case) and lost retail partners (Hans Anders). Today each builds this in-house or ignores it | An on-device bystander-privacy SDK: face and voice redaction, consent-state logic by jurisdiction, audit logs for regulators | EDPB Statement 1/2026 (Oct 2026); Dutch ruling due by 24 Dec 2026; vzbv suit; Norway's proposed ban\[68\]\[101\] | Meta and Google building it natively. The market may be too small. Rules are still preliminary |

## Evidence
| Claim | Source (link) | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| ChatGPT >900M WAU and >50M consumer subscribers | OpenAI via fruitpunch.ai (https://fruitpunch.ai/chatgpt-statistics) \[2\] | Feb 2026 / 2026-12-16 | Company statement, quoted secondhand |
| ChatGPT 1.2B weekly users | whizi.io citing OpenAI DevDay and Engadget (https://whizi.io/resources/chatgpt-statistics/) \[1\] | 29 Sep 2026 / 2026-12-16 | Company slide; secondary |
| Pew: 49% of US adults have used chatbots, 24% daily | Unite.AI citing Pew (https://www.unite.ai/amazon-plans-mobile-ai-devices-with-a-more-proactive-alexa/) | Survey Feb 2026, pub. 17 Jun 2026 / 2026-12-16 | Survey, n=5,119; via secondary |
| ~77–80% of ChatGPT messages are guidance, info or writing; 49% Asking; >70% non-work | OpenAI (https://openai.com/index/how-people-are-using-chatgpt/); NBER w34255 (https://econpapers.repec.org/RePEc:nbr:nberwo:34255) | Sept 2025 / 2026-12-16 | Privacy-preserving classifier on ~1.1M conversations; consumer plans only; OpenAI-authored |
| GitHub Copilot 50M users | axis-intelligence citing Microsoft FY26 Q4 call (https://axis-intelligence.com/github-copilot-vs-cursor-statistics/) | 29 Jul 2026 / 2026-12-16 | Earnings call, quoted secondhand |
| Cursor $3B annualized revenue in late April 2026 | andrew.ooo citing Bloomberg (https://andrew.ooo/answers/ai-coding-agent-market-share-cursor-claude-code-copilot-july-2026/) | 21 May 2026 / 2026-12-16 | Press report from an anonymous source; not audited |
| Plaud 2M+ devices, >$100M subscription ARR, ~half upgrade | chatai.com summarizing TechCrunch (https://www.chatai.com/posts/plaud-reaches-100-million-revenue-run-rate-as-ai-notetaker-demand-grows); Sacra (https://sacra.com/c/plaud/) | 16 Jun 2026 / 2026-12-16 | Company-reported; conflicts with Bloomberg's $250M figure (https://startupfortune.com/plaud-reached-250-million-in-recurring-revenue-without-a-single-venture-dollar-and-is-now-targeting-500-million-in-2026-sales/) |
| Meta/EssilorLuxottica 7M+ glasses sold in 2025; 2M by Feb 2025 | UploadVR (https://www.uploadvr.com/meta-essilorluxottica-sold-7-million-smart-glasses-in-2025/) \[20\] | 11 Feb 2026 / 2026-12-16 | Company results; sell-in units, not usage |
| IDC: 2.25M display-less units in Q1 2026 (+167%); 13.6M in 2026; ASP $376→$229 | IDC (https://www.idc.com/resource-center/blog/smart-glasses-surge-the-xr-market-is-rewriting-its-own-rules/) \[45\] | 2026 / 2026-12-16 | Analyst forecast |
| Humane: HP bought assets for $116M; service ended 28 Feb 2025; ~10K shipped, ~7K still with customers | Fortune (https://www.fortune.com/2025/02/19/hp-humane-deal-ai-pin-shutting-down); Wareable (https://www.wareable.com/news/humane-ai-pin-discontinued-hp-acquisition-deal) \[102\]\[103\] | Feb 2025 / 2026-12-16 | News; unit figures from The Verge's report of internal data (Aug 2024), which Humane disputed |
| Rabbit r1 ~5,000 DAU of ~100K buyers; later pivot to OS3 software | Boing Boing citing Fast Company (https://boingboing.net/2024/09/26/rabbit-r1-has-5000-active-users.html); progressiverobot (https://www.progressiverobot.com/2026/09/23/desktop-ai-agent-rabbit-os3-no-r1-needed/) \[35\]\[104\] | Sept 2024; Sept 2026 / 2026-12-16 | Founder statement (old, 2024); company later disputed it |
| Meta acquired Limitless; pendant sales halted | CNBC (https://www.cnbc.com/2025/12/05/meta-limitless-ai-wearable.html); TechCrunch (https://www.techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/) | 5 Dec 2025 / 2026-12-16 | Company announcement |
| Meta Ray-Ban Display international rollout paused due to demand | TechCrunch (https://techcrunch.com/?p=3080212) | 6 Jan 2026 / 2026-12-16 | Company statement; no unit figures |
| OpenAI device not unveiled in 2026; moved to 2027 | dailyaibrief citing Fortune (https://dailyaibrief.com/news/openai-will-not-unveil-jony-ive-device-2026-5EUbh9jc) \[57\] | 11–12 Dec 2026 / 2026-12-16 | Company confirmation; device details are Bloomberg leaks |
| Google/Samsung Intelligent Eyewear on sale 10 Dec 2026 from $395 | vr.org (https://vr.org/samsung-android-xr-glasses); Tech Times (https://www.techtimes.com/articles/330132/20261105/samsungs-android-xr-glasses-open-pre-orders-november-12-what-you-need-know-before-you-buy.htm) | Nov–Dec 2026 / 2026-12-16 | Retail launch; no sales data |
| Alexa+ "tens of millions" of users; 2–3× conversations | CNBC (https://www.cnbc.com/2026/02/04/amazon-alexa-plus-us-releas.html) | 4 Feb 2026 / 2026-12-16 | Company exec interview; no MAU |
| Alexa+ Prime sign-up ~25% higher; >40% more spend per order | progressiverobot citing Amazon Q2 2026 results (https://www.progressiverobot.com/2026/10/10/alexa-leadership-amazon-shuffles-high-end-tablet-release/) | 30 Jul 2026 / 2026-12-16 | Company-reported; secondary |
| Personalized Siri depends on App Intents; slipped from iOS 26.4 | MacRumors (https://www.macrumors.com/2026/01/25/siri-google-gemini-release-date/); \[28\] PhoneArena (https://www.phonearena.com/news/ios-beta-users-might-be-close-to-finally-using-personal-siri_id178764) | Jan–Mar 2026 / 2026-12-16 | Reporting (Gurman); final ship status not verified |
| MCP Registry 64,935 servers (Nov 2026); donated to Linux Foundation Dec 2025 | guptadeepak.com (https://guptadeepak.com/the-complete-guide-to-model-context-protocol-mcp-enterprise-adoption-market-trends-and-implementation-strategies/); agentscamp (https://agentscamp.com/guides/mcp/mcp-ecosystem-statistics) \[61\]\[62\] | 15 Nov 2026 / 2026-12-16 | Tracker of the registry API; counts vary by registry |
| OSWorld: human 72.36%; frontier >85% Verified; OSWorld 2.0 best 20.6% binary | arXiv 2607.26041 (https://arxiv.org/pdf/2607.26041) \[12\] | July 2026 / 2026-12-16 | Preprint; benchmarks may mis-score\[105\] |
| OSWorld-Verified top 90.19%; OSWorld 2.0 best official ~44% | presenc.ai (https://presenc.ai/research/osworld-computer-use-leaderboard-2026) \[13\] | 1 Oct 2026 / 2026-12-16 | Third-party compilation; conflicts with the 20.6% figure |
| Abridge 300+ health systems; $5.3B; reported >$100M ARR; VA contract | valueaddvc (https://valueaddvc.com/blog/abridge-valuation-2026-5-3b-100m-arr-and-how-the-ai-scribe-beat-nuance-and-ambience) | Jun–Oct 2026 / 2026-12-16 | Company and Fortune; ARR estimated |
| Abridge pre-post: 0.95 min saved per note (−18.6%) | PMC (https://pmc.ncbi.nlm.nih.gov/articles/PMC12657781/) \[25\] | 2025 / 2026-12-16 | Peer-reviewed observational study |
| voize: nursing documentation time lower; ~70% self-report 16–30 min saved per shift | JMIR 2026;28:e86078 (https://www.jmir.org/2026/1/e86078/) \[96\] | 8 Apr 2026 / 2026-12-16 | Pre-post time-motion study, 14 facilities; savings figure is self-reported |
| DHL ~1,500 users at 25 sites, +15% productivity; Coca-Cola HBC 99.99% accuracy | TeamViewer (https://www.teamviewer.com/en/products/frontline/) \[97\] | Undated / 2026-12-16 | Vendor-reported case studies |
| D365 Field Service $105/user/month incl. Copilot | Microsoft (https://www.microsoft.com/en-us/dynamics-365/products/field-service) \[89\] | 2026 / 2026-12-16 | Official list price |
| Vuzix ~$1M Q4 2025 warehouse follow-on orders | Vuzix IR (https://ir.vuzix.com/news-events/press-releases/detail/2156/vuzix-4q25-shipments-of-ai-powered-smart-glasses-to) \[94\]\[106\] | 28 Nov 2025 / 2026-12-16 | Company press release; customer unnamed |
| ~11 all-party-consent states plus 4 split | RCFP (https://reporterscommittee.org/introduction-to-reporters-recording-guide) \[79\] | Undated / 2026-12-16 | Legal guide; counts differ across sources (13–15) |
| EDPB Statement 1/2026 on smart glasses | EDPB (https://www.edpb.europa.eu/news/edpb-publishes-statement-on-the-data-protection-challenges-of-smart-glasses_en) \[101\] | 13 Oct 2026 / 2026-12-16 | Regulator; non-binding guidance\[68\] |
| Dutch court asked to halt Meta glasses sales; ruling by 24 Dec 2026 | Reuters via The Star (https://www.thestar.com.my/tech/tech-news/2026/11/26/dutch-groups-ask-court-to-halt-meta-smart-glasses-sales-over-privacy-concerns); ppc.land (https://ppc.land/meta-faces-dutch-sales-ban-if-it-says-camera-glasses-cant-meet-privacy-law/) | 26 Nov 2026 / 2026-12-16 | News; ruling pending |

## Implications
- **Do not build a general-purpose consumer AI device.** The evidence is unusually consistent. Phone replacements die (Humane, Rabbit). Pendants get absorbed (Limitless→Meta, Bee→Amazon). The one category that sells (glasses) belongs to Meta and Google, which control optical retail. OpenAI, with roughly $6.5B invested in hardware, has still not shown a device.
- **Treat devices as sensors you rent, not products you build.** Run on the phone, on Plaud-class recorders and on Meta or Android XR glasses wherever their SDKs allow camera and audio access. The defensible asset is the vertical workflow and the write-back into the system of record.
- **Design for verifiable, short agent actions.** Writing a work order, chart entry or CRM update that a human approves is within today's reliability. Autonomous hour-long workflows are not (20.6–44% on OSWorld 2.0).
- **Build consent and privacy in from day one.** The EU is actively moving on camera glasses, and about 11–15 US states require all-party consent. Enterprise settings, where the employer sets the rules and the people recorded are colleagues or consenting clients, are a structurally safer place to start than consumer public spaces.
- **Expect platform encroachment on horizontal features.** Memory, personal context, voice and generic agent actions are being built into Siri/Gemini, Alexa+ and ChatGPT. Pick workflows that need domain data, integrations and compliance that platforms won't build.

## Open questions
- For field-service and nursing buyers: what does a repeat visit or a lost documentation hour actually cost them? Who owns the budget (operations, IT, nursing leadership)? Will they let workers use consumer glasses, or require rugged hardware?
- Will frontline workers wear camera glasses all shift, given battery life (~6 h on display models), prescription limits and union or worker-privacy concerns?
- For professionals who record in-person conversations: is CRM and compliance write-back worth more than Plaud's ~$100–240/yr, and will compliance teams (e.g., FINRA-regulated firms) approve recording?
- How open are the Meta and Android XR SDKs to third-party camera and audio access in enterprise settings, and on what terms?
- How will the Dutch ruling (due by 24 Dec 2026) and EDPB follow-up change what features can ship in the EU?
- Do buyers trust an agent to write into the system of record without line-by-line review, and what error rate would they accept?

## Next step
Run 10–15 structured interviews with field-service operations leaders at mid-market equipment service companies and 5–10 directors of nursing in long-term or home care. Ask for the cost of repeat visits and documentation time, their current tools and spend, and whether they would allow phone- or glasses-based capture. This is the cheapest next step because desk research has already established that these buyers pay for hands-free and ambient tools and that the technology works for short, verifiable tasks. What desk research cannot show is which segment has the larger measurable cost and the shorter buying cycle, and that decides the first product.

## Sources

1. [ChatGPT Statistics: 1.2 Billion Weekly Active Users, Sourced](https://whizi.io/resources/chatgpt-statistics/)
2. [ChatGPT Statistics 2026: 900M Weekly Users, 44% of US Adults](https://fruitpunch.ai/chatgpt-statistics)
3. [Amazon Plans Mobile AI Devices with a More Proactive Alexa](https://www.unite.ai/amazon-plans-mobile-ai-devices-with-a-more-proactive-alexa/)
4. [What Do People Actually Ask AI Chatbots?](https://mediamorpheuspress.com/blog/what-do-people-actually-ask-ai-chatbots)
5. [ChatGPT Uses](https://aiwiki.ai/wiki/chatgpt_uses)
6. [How people are using ChatGPT](https://openai.com/index/how-people-are-using-chatgpt/)
7. [EconPapers: How People Use ChatGPT](https://econpapers.repec.org/RePEc:nbr:nberwo:34255)
8. [How People Use AI - Report AI](https://report-ai.org/indexes/enterprise-ai/ai-use-patterns-statistics-2026/)
9. [ChatGPT Statistics (2026): 1.2B Weekly Users, Revenue and Usage](https://tools8020.com/blog/chatgpt-statistics/)
10. [Plaud Reaches \$100 Million Revenue Run Rate as AI Notetaker Demand Grows](https://www.chatai.com/posts/plaud-reaches-100-million-revenue-run-rate-as-ai-notetaker-demand-grows)
11. [Plaud crosses \$100M ARR after shipping 2M AI notetakers — AI Chat Daily](https://www.aichatdaily.com/ai-business/plaud-crosses-100m-arr-after-shipping-2m-ai)
12. [Desktop-Delta Bench: Do Computer-Use Models Understand Desktop GUI Transitions?](https://arxiv.org/pdf/2607.26041)
13. [OSWorld Leaderboard 2026: Computer-Use Scores, 2.0 and Verified](https://presenc.ai/research/osworld-computer-use-leaderboard-2026)
14. [Amazon makes Alexa+ AI assistant available to everyone in the U.S. nearly a year after launch](https://www.cnbc.com/2026/02/04/amazon-alexa-plus-us-releas.html)
15. [Plaud reached \$250 million in recurring revenue without a single venture dollar and is now targeting \$500 million in 2026 sales - Startup Fortune](https://startupfortune.com/plaud-reached-250-million-in-recurring-revenue-without-a-single-venture-dollar-and-is-now-targeting-500-million-in-2026-sales/)
16. [Plaud Reaches \$100M ARR After Shipping 2 Million AI Notetakers, Proving Hardware-SaaS Model](https://345tool.com/news/plaud-reaches-100m-arr-after-shipping-2-million-ai-notetakers-proving-hardware-s)
17. [A \$5,000 Kickstarter Goal Became Plaud, an AI Recorder With \$100M in Subscriptions](https://medium.com/@donlee_68109/a-5-000-kickstarter-goal-became-plaud-an-ai-recorder-with-100m-in-subscriptions-61be56dd8894)
18. [Alexa Leadership Shuffle: Amazon's Surprising Tablet Risk](https://www.progressiverobot.com/2026/10/10/alexa-leadership-amazon-shuffles-high-end-tablet-release/)
19. [Meta Ray-Ban Display Review (2026)](https://www.visiblecompute.com/blog/meta-ray-ban-display-review-2026/)
20. [Meta & EssilorLuxottica Sold 7 Million Smart Glasses In 2025](https://www.uploadvr.com/meta-essilorluxottica-sold-7-million-smart-glasses-in-2025/)
21. [The XR Week Peek (2026.02.17): Meta smartglasses sold 7M units, Boz says glasses are having retention, and more! - The Ghost Howls](https://skarredghost.com/2026/02/17/meta-smartglasses-sales/)
22. [Abridge (ABRIDGE) - Ambient clinical AI / clinical… - QAI Finance](https://qai.io/finance/companies/abridge)
23. [Meta acquiring AI wearable company Limitless](https://www.cnbc.com/2025/12/05/meta-limitless-ai-wearable.html)
24. [Meta Acquires Limitless, Halts Sales Of AI Pendant Wearable](https://techcrawlr.com/meta-acquires-limitless-halts-sales-of-ai-pendant-wearable/)
25. [Ambient listening implementation in primary care and changes in electronic health record documentation metrics: Pre–post study of an ambient listening tool - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12657781/)
26. [Why Ambient AI Will Transform Home Health More than the Rest of Healthcare](https://www.nestmed.com/resources/why-ambient-ai-will-transform-home-health)
27. [Apple Launches Gemini‑Powered Siri in Two Phases](https://seczine.com/technology/2026/01/apple-launches-geminipowered-siri-in-two-phases/)
28. [Here's When Apple Plans to Unveil a New Siri Powered by Google Gemini - MacRumors](https://www.macrumors.com/2026/01/25/siri-google-gemini-release-date/)
29. [Once again, iOS beta users are close to getting their first look at Siri 2.0](https://www.phonearena.com/news/ios-beta-users-might-be-close-to-finally-using-personal-siri_id178764)
30. [Amazon Takes Alexa To The Web With Launch Of Alexa.com At CES 2026 - Dataconomy](https://dataconomy.com/2026/01/06/amazon-takes-alexa-to-the-web-with-launch-of-alexa-com-at-ces-2026/)
31. [Apple Is Paying Google \$1B/Year to Power Siri with Gemini — What Developers Need to Know](https://abhs.in/blog/apple-siri-google-gemini-ios-26-privacy-developer-impact-2026)
32. [ChatGPT](https://en.wikipedia.org/wiki/ChatGPT)
33. [What Happened to Humane? The AI Pin's Fall, the HP Deal and Who Got Refunds](https://legendmemory.ai/blogs/the-archive/what-happened-to-humane)
34. [Anatomy of a Failure: The Humane AI Pin and the Misfit Future of Wearable AI](https://medium.com/@bossaresearch/anatomy-of-a-failure-the-humane-ai-pin-and-the-misfit-future-of-wearable-ai-04feedd82903)
35. [Desktop AI Agent: Rabbit Smart, Proven Escape From the R1](https://www.progressiverobot.com/2026/09/23/desktop-ai-agent-rabbit-os3-no-r1-needed/)
36. [Only 5,000 Users Left Daily! Why Was the Once-Popular Rabbit R1 Abandoned?](https://test-news.aibase.com/news/12017)
37. [Limitless Pendant After Meta: Status and 7 Alternatives](https://ucstrategies.com/news/limitless-pendant-alternatives/)
38. [Why Meta bought Limitless](https://sacra.com/research/why-meta-bought-limitless/)
39. [Ray-Ban Meta smartglasses sales exceed 7 million](https://mezha.ua/en/news/essilorluxottica-prodala-ponad-7-mln-smartokulyariv-meta-308538/)
40. [Meta Ray-Ban Display Review 2026: Worth \$799 a Year Later?](https://www.hinty.eu/blog/meta-ray-ban-display-review)
41. [Man seated wearing Meta Ray-Ban Display glasses](https://techcrunch.com/?p=3080212)
42. [Samsung Android XR Glasses: Release Date, Price, Specs](https://vr.org/samsung-android-xr-glasses)
43. [Google, Samsung Release Intelligent Eyewear](https://wisevoter.com/world/us/2026/12/05/google-samsung-intelligent-eyewear-consumer-launch)
44. [Samsung's Android XR Glasses Open Pre-Orders November 12 — What You Need to Know Before You Buy](https://www.techtimes.com/articles/330132/20261105/samsungs-android-xr-glasses-open-pre-orders-november-12-what-you-need-know-before-you-buy.htm)
45. [IDC - Smart Glasses Market 2026: XR Is Rewriting the Rules](https://www.idc.com/resource-center/blog/smart-glasses-surge-the-xr-market-is-rewriting-its-own-rules/)
46. [Smart Glasses Market 2026: 167% Growth, 13.6M Shipments, Data](https://dymesty.com/blogs/articles/smart-glasses-market-2026-growth-shipments-data)
47. [Smart Glasses Statistics 2026: Shipments, Sales & Share](https://axis-intelligence.com/smart-glasses-statistics/)
48. [Ray-Ban maker EssilorLuxottica says it more than tripled Meta AI glasses sales in 2025](https://longbridge.com/en/news/275652726)
49. [warby parker google to launch ai powered smart glasses in 2026 ce7d51d2d889f025](https://uk.marketscreener.com/news/warby-parker-google-to-launch-ai-powered-smart-glasses-in-2026-ce7d51d2d889f025)
50. [Apple rebuilds Siri from scratch with LLM power in iOS 26.4…](https://udit.co/blog/apple-siri-ai-reimagined-ios-march-release)
51. [Apple's Siri Is Getting Google Gemini AI in iOS 26.4 — CODERCOPS](https://blog.codercops.com/blog/apple-siri-google-gemini-partnership-2026)
52. [Amazon Alexa Statistics 2026: Devices, Users & Market Share - Axis Intelligence](https://axis-intelligence.com/amazon-alexa-statistics)
53. [Amazon’s AI on the web, wrist, and phone: Tech giant chases consumer rivals with latest moves](https://www.geekwire.com/2026/amazons-ai-on-the-web-wrist-and-phone-tech-giant-chases-consumer-rivals-with-latest-moves/)
54. [Io (company)](<https://en.wikipedia.org/wiki/Io_(company)>)
55. [OpenAI to acquire Jony Ive’s AI hardware startup for \$6.5B](https://m.gsmarena.com/openai_to_acquire_jony_ives_ai_hardware_startup_for_65b-amp-67914.php)
56. [OpenAI delays first look at its Jony Ive hardware device to 2027](https://mlq.ai/news/openai-delays-first-look-at-jony-ive-hardware-device-to-2027-fortune-reports/)
57. [OpenAI will not unveil its Jony Ive-designed device in 2026 - AI Brief](https://dailyaibrief.com/news/openai-will-not-unveil-jony-ive-device-2026-5EUbh9jc)
58. [OpenAI won’t show off its Jony Ive AI gadget in 2026 after all, and Sam Altman is already bracing for leaks - Digital Trends](https://www.digitaltrends.com/home/jony-ive-designed-openais-ai-hardware-device-wont-launch-until-2027/)
59. [How Many People Use Alexa? Device and User Counts for 2026](https://www.quantumrun.com/consulting/how-many-people-use-alexa/)
60. [MCP Adoption Statistics 2026: 435M Monthly Downloads, 10,000+ Servers, and Why the Control Layer Is Now Urgent — Shatale](https://shatale.com/blog/mcp-adoption-statistics-2026)
61. [MCP Enterprise Guide 2026: Adoption Tracker, Spec, Security](https://guptadeepak.com/the-complete-guide-to-model-context-protocol-mcp-enterprise-adoption-market-trends-and-implementation-strategies/)
62. [MCP Ecosystem Statistics 2026 — AgentsCamp](https://agentscamp.com/guides/mcp/mcp-ecosystem-statistics)
63. [The state of MCP servers in 2026 — VibeDNA](https://vibedna.ai/blog/state-of-mcp-servers-2026)
64. [OSWorld Benchmark: What the 72% Baseline Means](https://www.buildmvpfast.com/blog/osworld-benchmark-ai-agents-passed-human-baseline-2026)
65. [cua-speedrun: Standardized Benchmarking of the Speed of Computer-Use Agents](https://arxiv.org/pdf/2609.40284)
66. [1](https://www.edpb.europa.eu/system/files/2026-10/20261013_edpb_statement_smart-glasses_en.pdf)
67. [Smart glasses and data protection: EDPB Statement 1/2026](https://lawandtechnology.eu/en/smart-glasses-data-protection-edpb-statement-en/)
68. [EDPB Adopts Statement on Smart Glasses Under GDPR - Lexology](https://www.lexology.com/library/detail.aspx?g=7bb1bdbf-83ad-4e49-a047-0b47ba660642)
69. [EDPB issues data protection guidance on smart glasses](https://www.aoshearman.com/en/insights/ao-shearman-on-data/edpb-releases-smart-glasses-statement)
70. [EDPB smart glasses statement: what it means](https://lawgent.se/edpb-smart-glasses-statement-bystanders/)
71. [EDPB: Smart Glasses Must Make Recording Obvious — Practical Tools. Trusted Intelligence.](https://recatools.com/news/edpb-smart-glasses-statement-recording-signals-manufacturers-gdpr-2026/)
72. [Meta faces Dutch sales ban if it says camera glasses can't meet privacy law](https://ppc.land/meta-faces-dutch-sales-ban-if-it-says-camera-glasses-cant-meet-privacy-law/)
73. [Amsterdam court weighs ban on Meta camera glasses · Pollar](https://pollar.news/en/event/amsterdam-court-meta-glasses-ban)
74. [Dutch groups ask court to halt Meta smart glasses sales over privacy concerns](https://whtc.com/2026/11/26/dutch-groups-ask-court-to-halt-meta-smart-glasses-sales-over-privacy-concerns/)
75. [Dutch court asked to ban Ray-Ban Meta glasses over secret filming](https://madrobot.blog/2026/11/27/dutch-court-ban-ray-ban-meta-glasses/)
76. [Dutch and German Groups Move to Pull Meta’s Smart Glasses](https://openclassactions.com/news/meta-smart-glasses-dutch-german-privacy-cases.php)
77. [Meta Sold 7M AI Glasses in 2025; Europe Pushed Back 5 Times - FourWeekMBA](https://fourweekmba.com/ai-meta-sold-7m-ai-glasses-in-2025-europe-pushed-back-5-times/)
78. [Dutch groups ask court to halt Meta smart glasses sales over privacy concerns](https://www.thestar.com.my/tech/tech-news/2026/11/26/dutch-groups-ask-court-to-halt-meta-smart-glasses-sales-over-privacy-concerns)
79. [Introduction to the Reporter's Recording Guide](https://reporterscommittee.org/introduction-to-reporters-recording-guide)
80. [One-Party Consent States vs All-Party: Recording Laws by State](https://legaldesire.com/one-party-consent-states/)
81. [Journalists: recording consent for US interviews and checking quotes](https://meetonbridge.com/solutions/professions/journalists)
82. [US Recording Laws by State (2026): All 50 States Explained](https://www.recordinglaw.com/united-states-recording-laws/)
83. [Is It Legal to Record a Meeting? One-Party vs All-Party Consent for Zoom, Teams and AI Notetakers (2026)](https://www.peposmart.com/blog/is-it-legal-to-record-a-meeting)
84. [Meta Ray-Ban Display Review & Prices](https://buyary.com/reviews/smart-glasses/meta-ray-ban-display)
85. [HP acquires Humane AI assets and the AI pin will suffer a humane death](https://www.techradar.com/computing/artificial-intelligence/hp-acquires-human-ai-and-gives-the-ai-pin-a-humane-death)
86. [OpenAI's Jony Ive device won't be unveiled in 2026 and slips to 2027, Altman says](https://insertfuture.com/en/article/openai-jony-ive-device-delayed-2027)
87. [Plaud revenue, funding & growth rate](https://sacra.com/c/plaud/)
88. [Humane's AI Pin Ceases Operations Following HP Acquisition - gHacks Tech News](https://www.ghacks.net/2025/02/19/humanes-ai-pin-ceases-operations-following-hp-acquisition/)
89. [Field Service Management Software](https://www.microsoft.com/en-us/dynamics-365/products/field-service)
90. [The Total Economic Impact™ Of Microsoft Dynamics 365 Field Service](https://tei.forrester.com/go/microsoft/dynamics365fieldservice/?lang=en-us)
91. [Best Augmented Reality Companies 2026](https://treeview.studio/blog/best-augmented-reality-ar-companies)
92. [RealWear’s 179-Gram Headset Brings AI to Frontline Workers](https://sovereignmagazine.com/science-tech/artificial-intelligence/realwear-179g-headset-ai-frontline-workers)
93. [Vuzix Receives \$500K Smart Glasses Reorder from Augmex to Support Increasing Customer Deployments :: Vuzix Corporation (VUZI)](https://ir.vuzix.com/news-events/press-releases/detail/2121/vuzix-receives-500k-smart-glasses-reorder-from-augmex-to)
94. [\- Current quarter follow-on orders and shipments of Vuzix M400 kits expand and enhance customer's warehouse operations](https://www.barchart.com/story/news/36356925/vuzix-4q25-shipments-of-ai-powered-smart-glasses-to-leading-global-online-retailer-approach-1-million)
95. [Ambient AI for Reducing Nursing Staff Documentation Time](https://cdn.clinicaltrials.gov/large-docs/41/NCT07456241/ICF_000.pdf)
96. [Journal of Medical Internet Research - Time Savings Through an AI Speech Assistant for Nursing Documentation: Pre-Post Time-Motion Study in German Long-Term Care](https://www.jmir.org/2026/1/e86078/)
97. [TeamViewer Frontline](https://www.teamviewer.com/en/products/frontline/)
98. [Customer Success Story: DHL](https://www.teamviewer.com/ams/success-stories/dhl/)
99. [Customer Success story: Samsung SDS](https://www.teamviewer.com/en/success-stories/samsung-sds/)
100. [Ambient AI for Reducing Nursing Staff Documentation Time](https://clinicaltrials.gov/study/NCT07456241)
101. [EDPB publishes statement on the data protection challenges of smart glasses](https://www.edpb.europa.eu/news/edpb-publishes-statement-on-the-data-protection-challenges-of-smart-glasses_en)
102. [Humane AI Pin discontinued as HP swoops in for the software](https://www.wareable.com/news/humane-ai-pin-discontinued-hp-acquisition-deal)
103. [hp humane deal ai pin shutting down](https://www.fortune.com/2025/02/19/hp-humane-deal-ai-pin-shutting-down)
104. [Rabbit R1 has 5,000 people using it daily - Boing Boing](https://boingboing.net/2024/09/26/rabbit-r1-has-5000-active-users.html)
105. [How Benchmarks Mis-Score Computer-Use Agents](https://arxiv.org/pdf/2607.28367)
106. [Vuzix' 4Q25 Shipments of AI-Powered Smart Glasses to Leading Global Online Retailer Approach \$1 Million :: Vuzix Corporation (VUZI)](https://ir.vuzix.com/news-events/press-releases/detail/2156/vuzix-4q25-shipments-of-ai-powered-smart-glasses-to)
