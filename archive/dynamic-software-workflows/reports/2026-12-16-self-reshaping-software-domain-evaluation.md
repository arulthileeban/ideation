# Software That Reshapes Itself Per User: Platform Lock, Overlays and AI-Native Platforms (Domain Evaluation)

- **Space:** dynamic-software-workflows
- **Date:** 2026-12-16
- **Type:** domain evaluation
- **Status:** draft

## Summary
- **Partly true:** platform lock is a real blocker on mobile, and it got tighter in 2026. But it is not the only blocker, and on its own it is not the main one. The bigger constraints are that few people want to customize, AI-built software keeps users poorly, and the platforms are absorbing the "agent acts inside apps" layer themselves. The realistic opening is governed customization of web/SaaS and desktop software for businesses (a browser or desktop overlay that IT can approve), not a consumer mobile overlay or a new consumer AI OS.
- Building features is no longer the hard part. Lovable crossed a $600M annualized run rate, up from about $500M in June, according to CTO Fabian Hedin at the HumanX summit on 24 September 2026, and Google shipped text-to-widget generation in Android. Apple, however, enforces App Store Guideline 2.5.2 against apps that generate and run new functionality. In March 2026 it blocked updates to Replit and Vibecode and temporarily pulled Anything.
- Mobile is locking down, not loosening. Google's developer verification took effect on 30 September 2026 in four countries and goes global in 2027. Play policy bans AccessibilityService use that lets an app plan and act autonomously, and Android 17 Advanced Protection limits accessibility to verified tools. The EU DMA opened iOS only narrowly: Apple's 2026 report names about eight live alternative marketplaces, and Setapp Mobile shut down.
- The platforms are moving fast. Gemini automates 40+ Android apps (July 2026) and launched a consumer Gemini Agent on 14 December 2026. Apple opened Siri AI to custom App Intents on 3 November 2026. Microsoft has Copilot Actions and MCP connectors on Windows, Meta launched Muse (September 2026), and OpenAI folded its Atlas browser into ChatGPT. All of these use developer-declared hooks rather than letting users rewrite apps. That leaves room for "the user's own feature", but only where the platform tolerates overlays: the web and desktop.
- Decades of evidence say software should not silently adapt itself. Users should control the change, and it should be reviewable and reversible. The HCI work (Office 2000 adaptive menus, Findlater & McGrenere 2004) and Ink & Switch's 2025 malleable-software essay agree on this. A startup should sell "adaptable with AI assistance, governed by IT", not "self-modifying".

## Question
Is the platform lock (operating systems and closed apps that only vendors can change), rather than the cost of building features, what stops software from reshaping itself per user and improving from use? If so, where is the startup opening: an overlay that adds features to existing apps without vendor permission, or a new AI-native platform where apps are generated or reshaped per user? The test covers seven areas: demand, platform openness, overlay viability, AI-native platforms, self-improving software, prior art, and the market/buyers. It ends with concrete buyer/problem opportunities.

## Findings

### 1. Is the demand real?
**What people did (behavioral evidence)**
- **Most people do not customize.** Jared Spool's well-known observation of Microsoft Word settings files found that fewer than 5% of users had changed any setting.\[1\] This is old (circa 2011), non-scientific and a small sample,\[2\] but it lines up with the router study cited in defaults research, where only about half of users changed *any* default even when experts urged them to.\[3\] In the UK CMA's 2022 mobile-browser work, only about a third of respondents said they had ever changed their default browser, and less tech-savvy users lagged behind.\[4\]
- **Extension use is broad but shallow and concentrated.** A July 2026 crawl of all 314,807 Chrome Web Store listings found 91.5% had fewer than 1,000 users and 21.6% had zero users and zero reviews (Crawlora; vendor dataset, single snapshot).\[5\] In 2019, Extension Monitor found half of all extensions had fewer than 16 installs and only 13 had more than 10 million (old data).\[6\]\[7\]\[8\] In enterprises, LayerX's 2025 report found 99% of users have at least one extension and 52% have more than ten (vendor survey).\[9\] Extensions are mainstream, but mostly as a few popular utilities (ad blockers, password managers, Grammarly), not as personal features.
- **The true "change the app" population is in the low tens of millions.** Tampermonkey, the dominant userscript manager, shows "12M users" and a 4.8 rating from 73.1K ratings on its Chrome Web Store listing (last updated 4 October 2026, checked 16 December 2026), plus roughly 700,000 on its beta. For scale, that is well under 1% of Chrome's user base. This group (developers, students, gamers, Chinese-speaking web users, heavy SaaS users) is the proven core of "I will change software myself".
- **Shortcuts/Tasker usage and feature-request-board completion rates:** I found no primary, methodology-stated data in this research pass. Treat claims about how often requested features get built as unverified. It is a question for customer interviews (see Open questions).

**What people say (stated preference)**
- A 2021 non-scientific internet survey of about 4,500 Android users had 90% saying they change default settings.\[2\] That is a self-selected enthusiast sample and contradicts the behavioral data. It is a clean example of stated versus revealed preference.

**What people paid**
- **Generated software sells, mostly to builders.** Lovable reported $200M ARR in November 2025, $400M in February 2026 and $500M in June 2026, and told Bloomberg at its 12 August 2026 Series C that it expected a run rate near $600M by the end of August. It raised $400M at a $13.3B valuation in August 2026 and had about 8 million users (February 2026). This is the strongest evidence that people pay for AI-generated software. But it is paid by people building *new* apps and internal tools, not by end users modifying apps they already use.
- **Retention is the weak point.** Bolt's CEO said in August 2025 that churn across AI app builders was running at 20–40% (Business Insider). Barclays found traffic to Lovable, v0 and Bolt falling after a mid-2025 peak, for example Lovable down ~40% from its June 2025 high (as reported). RevenueCat data reported by TechCrunch shows AI apps keep 21.1% of annual subscribers after 12 months versus 30.7% for non-AI apps.\[10\]\[11\]\[12\]\[13\]
- **Paid extensions are a tiny market.** In 2019, paid extensions were 8.9% of Chrome extensions and under 2.6% of installs (old).\[6\]\[7\] Paying for small personal browser features has historically been rare.
- **The best natural experiment points against mass consumer demand for self-built features.** Wabi launched in October 2025 as "YouTube for apps": users create and remix personal mini-apps, backed by a $20M a16z-led pre-seed.\[14\]\[15\] On 28 September 2026 it relaunched as a messenger whose agent builds interfaces *for* users when needed. It then raised $55M at a $1.25B valuation (29 October 2026) and has disclosed no user numbers.\[15\]\[16\]\[17\] Secondary coverage frames the pivot as users wanting personalized software without wanting to build it.\[18\] That is an interpretation, but it fits the defaults evidence.

**Verdict on demand:** Demand for *outcomes* (fewer manual steps, links between apps) is broad. Demand for *customizing software yourself* is concentrated in a power-user and builder minority. Consumers pay for agents that do things for them (Meta Muse charges $20 and $100 tiers) far more readily than for tools to modify apps.\[19\] The demand that converts to revenue is at work, where someone else (a builder, IT or ops) customizes on behalf of many users.

### 2. How locked is each platform, and is it loosening?
**iOS: tightest, loosening only at the edges**
- **No runtime feature injection.** App Store Guideline 2.5.2 bars apps from downloading or executing code that adds or changes features. Apple enforced it against vibe-coding builder apps in 2026: it blocked Replit and Vibecode updates (reported 18 March 2026) and removed Anything on 26 March 2026, which returned by 3 April. Apple said it does not target vibe coding as a category. Replit's CEO said on 15 May 2026 that it had worked things out with Apple.\[20\]\[21\]\[22\] In October 2026 Apple added Guideline 2.5.19 against hidden features, with removal from the Developer Program as the stated penalty (secondary reporting).\[23\]
- **Inter-app control is vendor-declared only.** App Intents is now the only route to the new Siri, and SiriKit was deprecated at WWDC 2026.\[24\] On 3 November 2026 Apple opened a Siri AI developer preview in which apps mark intents as tools (`@AppIntent(.tool)`, reportedly up to 40 per app) and define multi-action "skills".\[25\]\[26\] Customer availability is expected when App Store submissions open in spring 2027, with EU restrictions.\[27\]\[28\] Users and third parties cannot add actions an app's developer didn't expose.\[28\]
- **The DMA opened distribution, not modification.** Apple's March 2026 DMA compliance report describes alternative app marketplaces with notarization, and secondary reporting says it names eight live marketplace developers.\[29\]\[30\] From 1 October 2026 Apple moved to a single EU terms set with a flat 5% commission on digital goods outside the App Store and easier marketplace eligibility (TechCrunch, 18 August 2026).\[31\]\[32\] The Commission said it would monitor the changes, and Open Web Advocacy remained critical.\[31\]\[33\] Setapp Mobile shut down on 16 February 2026.\[34\] Sandboxing still applies to every app, so an alternative store does not let one app modify another.

**Android: historically the most open, now narrowing**
- **Developer verification.** From 30 September 2026, certified devices in Brazil, Indonesia, Singapore and Thailand install apps only from registered, verified developers. A global rollout is planned for 2027. Power users keep ADB and an "advanced flow" (launched August 2026), and hobbyists get free limited-distribution accounts capped at 20 devices.\[35\]\[36\] The $25 fee and ID requirement apply to full distribution.\[37\]
- **Accessibility-based automation is boxed in.** Google Play's AccessibilityService policy explicitly lists automation tools, assistants and launchers as *not* accessibility tools. It prohibits accessibility use that lets an app "autonomously initiate, plan, and execute actions", which bars LLM agents, while still allowing deterministic, rule-based "if trigger X, do Y" automation. Apps need in-app disclosure, a Console declaration and a demo video, a requirement in place since November 2021.\[38\] In Android 17, turning on Advanced Protection automatically restricts AccessibilityService to verified accessibility tools (Google, 1 October 2026).\[39\] For now this is opt-in, aimed at high-risk users.\[40\]
- **The sanctioned path is AppFunctions.** Apps expose on-device functions to agents such as Gemini. This requires Android 16+ and was in private preview with trusted testers as of May 2026.\[41\]

**Desktop: most open, with agent sandboxes arriving**
- On Windows, accessibility/UI Automation and scripting remain open. Microsoft is adding an "agent workspace" (a separate agent account and session), MCP-based "agent connectors" for apps to expose, and Copilot Actions, which clicks and types through apps. Copilot Actions has been an experimental, off-by-default Insider feature since 17 November 2025. A secondary source reports Microsoft Execution Containers (the agent sandbox) went generally available on 7 October 2026.\[42\]\[43\] This direction is permissive but governed: agents get identities that can be audited and revoked.\[44\]
- On macOS, accessibility APIs and Shortcuts/App Intents remain available. Meta announced a Mac "computer use" mode for Muse, and Anthropic's and OpenAI's agents operate desktops.

**Web/SaaS: open by architecture, tightening by policy**
- Chrome finished Manifest V2: MV2 extensions were disabled with no re-enable option in Chrome 138 (24 July 2025), the enterprise exception ended in Chrome 139, and remaining MV2 extensions were removed from the Web Store on 31 August 2026.\[45\] Userscripts survive on MV3 through Chrome's userScripts API, but Tampermonkey now requires users to switch on an "Allow User Scripts" toggle (Chrome 138+) or Developer mode.\[46\] That friction filters out mainstream users.
- Firefox and Brave retain broader extension capabilities (Brave keeps four MV2 extensions on a best-effort basis).\[47\]\[48\]

**Where it is loosening, honestly:** distribution in the EU (iOS) and vendor-declared agent hooks (App Intents, AppFunctions, Windows MCP). **Where it is tightening:** runtime code on iOS, accessibility and sideloading on Android, and extension power on Chrome. The rule across all platforms: modifying or automating *another* app is allowed only through hooks that app's developer exposes, or through accessibility under strict policy. The web and desktop are the exceptions.

### 3. The overlay approach
**What exists:** userscript managers (Tampermonkey ~12M Chrome users; ScriptCat, Violentmonkey), extensions, enterprise browsers, accessibility-based Android automation (Tasker, MacroDroid), RPA, and computer-use agents.\[49\] The agents come from Anthropic (Claude computer use since October 2024), OpenAI (Operator, then ChatGPT agent, Atlas, and ChatGPT Work from 9 July 2026), Google (Gemini in Chrome and on Android), Microsoft (Copilot Actions) and Meta (Muse's browser and Mac modes).

**Why overlays live or die**
- **Platform policy is the dominant risk.** MV2's end removed capabilities wholesale. Android's accessibility policy specifically excludes autonomous agents.\[38\] Apple has no sanctioned overlay mechanism on iOS at all. OpenAI shut its own Atlas browser on 9 August 2026 and moved browser agent features into the ChatGPT desktop app and an extension.\[50\]\[51\] That is a sign that even a well-funded "overlay browser" did not justify a standalone product.
- **Security is a real, recurring cost, not hypothetical.** Google said in June 2024 that fewer than 1% of Chrome Web Store installs included malware. A Stanford/CISPA study (arXiv 2406.12710, 2024) estimated security-noteworthy extensions reached almost 350 million users.\[52\] Hijack campaigns kept recurring: 16 extensions with 3.2M+ users (GitLab, March 2025), 18 with 2.3M+ (Koi Security, July 2025) and 4.3M users over seven years (ShadyPanda, December 2025), all via secondary reporting.\[9\] Google states plainly that accessibility abuse is a main vector for fraud and scams.\[39\] Any overlay with broad page or screen access sits inside this threat model, and IT buyers know it.
- **Breakage on app updates:** I found no systematic 2024–2026 dataset in this pass. The mechanism is well understood (DOM and UI changes break selectors), and the computer-use reliability data below is the best proxy. The bet is that LLM agents self-repair where brittle scripts fail. That is plausible but unproven at scale.
- **Distribution:** extension discovery is winner-take-most (91.5% of listings under 1,000 users), so overlays need a channel such as IT deployment, a community or a vendor ecosystem, not store discovery.

**How reliable are computer-use agents today?**
- **Desktop:** on OSWorld-Verified (369 tasks, human baseline 72.36%), top systems scored above 80% by mid-2026. Pointer reported 83.6% with Claude Opus 4.7 on 26 May 2026, and later entries reportedly reached 85–90%.\[53\]\[54\]\[55\] The benchmark is saturated. OSWorld 2.0 (June 2026) uses much longer tasks (median ~1.6 human-hours), and reported full-completion rates are far lower. One source reports ~20% at launch and another reports 44% by 1 October 2026; the figures are inconsistent across trackers.\[55\]\[56\]
- **Mobile:** AndroidWorld (116 tasks, 20 apps, human 80%) is saturated above 90% for top agentic frameworks. On the harder MobileWorld benchmark (ACL 2026), the best framework reaches only 51.7% and the best end-to-end model 20.9%.\[57\]\[58\]\[59\]\[60\]
- **Interpretation:** agents are good enough for short, verifiable, human-confirmed tasks and not yet for long unattended workflows. That favors overlays with a human in the loop and deterministic "compiled" automations over free-roaming agents.

### 4. The AI-native platform approach
**What launched since 2023**
- **Devices failed.** HP bought most of Humane's assets for $116M (announced 18 February 2025), and the AI Pin's service ended on 28 February 2025.\[61\] Humane had raised more than $230M and sold the AI Pin at $499 (TechCrunch, 18 February 2025). Rabbit's r1 is still sold at $199 but has not delivered its original agent vision.\[62\]\[63\] OpenAI bought io in a nearly $6.5B all-stock deal announced 21 May 2025 and closed 9 July 2025 (Bloomberg). A July 2026 court filing reportedly states its first device will not ship before end of February 2027.
- **App generators grew fast with high churn.** See Lovable (Q1). Apple's App Store submissions reportedly jumped 84% in one quarter on AI-built apps, which helped trigger the 2.5.2 enforcement.\[21\] One vendor blog estimates roughly half of 60+ AI app builders launched in 2025 had died or pivoted by April 2026.\[64\] That source is low-quality and self-interested; treat it as directional.
- **Personal-software platforms pivoted toward agents.** Wabi moved from user-built mini-apps to an agent messenger (Q1).
- **Generated UI moved into the OS.** Google's Gemini Intelligence (announced 12 May 2026) includes text-to-widget, where Android builds a home-screen widget from a description, plus app automation across apps.\[65\]\[66\]

**What the platforms are doing (as of December 2026)**
- **Google:** Gemini multi-step tasks in apps went to beta on Pixel 10/Galaxy S26 in February 2026, covered 40+ apps by 22 July 2026, and became the consumer Gemini Agent on 14 December 2026. It is free in the US, Canada, Australia and South Korea across Android, iOS, web, macOS and Windows.\[41\]\[67\] AppFunctions is the developer hook.
- **Apple:** App Intents and the Siri AI developer preview (3 November 2026), with customer launch expected spring 2027.\[27\] Developers expose actions; nothing is generated per user.
- **Microsoft:** agent workspace, Copilot Actions (experimental), MCP agent connectors and execution containers.\[42\]\[43\]
- **OpenAI:** Apps SDK and app directory in ChatGPT, ChatGPT agent, ChatGPT Work desktop agent (July 2026), Atlas retired (August 2026), and the io device pending.\[50\]\[68\]\[69\]\[70\]
- **Anthropic:** leads computer-use benchmarks, acquired Vercept (25 February 2026) and offers Claude Cowork for PC task automation.\[56\]
- **Meta:** Muse personal agent (8 September 2026) runs on a per-user secure VM, is free with $20 and $100 tiers, operates browsers and forms, and was expanding to Canada, Australia, South Korea and India by December 2026 (tracker data).\[19\]\[71\]\[72\]\[73\]

**What gap is left for a startup:** the platforms converge on *agents that call developer-declared actions*, plus *their own* generated widgets and UI. They do not offer: (a) features the app vendor never exposed, (b) persistent per-user or per-team modifications to third-party SaaS UIs, (c) governance (review, versioning, rollback, audit) of user-made changes across many apps, or (d) cross-vendor workflows on legacy web/desktop software with no API. These gaps exist mainly on web and desktop. On mobile, the platform owners control both the agent and the hooks.

### 5. Software that improves itself
- **HCI evidence favors adaptable (user-controlled) over adaptive (system-controlled).** In Findlater & McGrenere (CHI 2004, 27 participants), static menus were significantly faster than adaptive ones, and most users preferred the *adaptable* menu.\[74\] Gajos et al. (CHI 2008) found that adaptive UIs help satisfaction only when accurate and predictable, and accuracy mattered more than predictability.\[75\] Findlater, Gajos et al. (AI Magazine 2009) found accurate adaptive menus reduced users' awareness of unused features.\[76\]
- **The shipped-product track record is poor.** Microsoft's Office UI lead wrote in 2006 that Office 2000's adaptive menus "were not successful": users felt randomness, menu scanning took twice as long, and most corporate customers turned the feature off. Office 2007 switched them off by default in apps that kept menus. His summary: "Auto-customization, unless it does a perfect job, is usually worse than no customization."\[77\] Clippy was disabled by default in Office XP and gone by Office 2007 (secondary sources).\[78\]
- **What breaks when every user's software differs:** support (no shared reference UI), testing (combinatorial states), security (each generated change is unreviewed code, which is exactly Apple's 2.5.2 concern), and trust (agents can be manipulated by untrusted content; Meta's own Muse documentation acknowledges this and isolates credentials).\[79\] Platforms are answering with sandboxes and identities: Windows agent accounts, Muse's Secure VM, Android's ban on autonomous accessibility use.
- **Implication:** "improves itself from usage" should mean *suggesting* changes the user or admin approves, with versioning and rollback, not silent self-modification.

### 6. Prior art: why hasn't this happened already?
- **Spreadsheets, HyperCard, Smalltalk, Flash, Notion, Airtable:** Ink & Switch's June 2025 essay "Malleable software" argues the successful pattern is "a media editor with optional programmability". It describes a gentle slope where most users never climb far and many amateurs get help from others. It notes that customization benefits grow the more someone differs from the average user, and it says plainly: "AI code generation alone does not address all the barriers to malleability." The essay names app-store distribution and locked-down apps as structural barriers, which supports part of the hypothesis.\[80\]
- **Plugins and extensions:** they work when the host vendor deliberately builds an extension API (browsers, VS Code, Obsidian). The step from installing a plugin to making one is "a chasm", in the essay's framing.\[80\]
- **No-code/low-code and AI app builders:** these sell to builders, ops staff and IT, who customize *for others*. Lovable's growth confirms that this buyer pays; its churn confirms that casual personal use doesn't stick.
- **Does AI change the outcome?** AI collapses the *skill* barrier, so the time and skill to write a script is no longer the binding constraint. It does not remove the *interest* barrier (most users don't customize), the *permission* barrier (platform rules), or the *maintenance and trust* barrier (who fixes it when the app updates, and who is accountable). So AI widens the customizer pool, especially "customizers for others" inside companies, but it is unlikely to turn the median consumer into one.

### 7. Market map and buyers
**Funding, acquisitions and failures since 2023 (selected)**
| Company / product | Event | Date | Signal |
| --- | --- | --- | --- |
| Lovable | $400M Series C at $13.3B; ~$500–600M ARR | Aug 2026 | Builders pay; churn risk |
| Wabi | $20M pre-seed (a16z) → pivot → $55M at $1.25B (IVP) | Nov 2025 / Oct 2026 | Personal mini-apps pivoted to agent |
| Humane | Assets to HP for $116M; AI Pin bricked | Feb 2025 | AI-native device failure |
| Anthropic | Acquired Vercept (computer use) | Feb 2026 | Labs absorb computer-use startups |
| OpenAI | io (nearly $6.5B all-stock, closed Jul 2025); Atlas launched and then retired | May 2025; Oct 2025 – Aug 2026 | Labs consolidate overlay browser into core app |
| Setapp Mobile | EU iOS alternative store shut | Feb 2026 | DMA distribution economics weak |
| Meta Muse | Consumer agent with $20/$100 tiers | Sep 2026 | Platforms price agents, not customization |
| Pointer, Coasty, Mobilerun/Droidrun | Computer-use agent startups claiming benchmark SOTA | 2025–2026 | Benchmarks saturating; differentiation thin |

**Comparing payers**
- **Consumers:** low willingness to customize, and platforms now give agents away free (Gemini Agent) or bundle them (Muse). Weak.
- **Prosumers and power users:** proven behavior (about 12M Tampermonkey users, the Tasker and Shortcuts communities) but historically low spend (paid extensions under 3% of installs). Good for early adopters and distribution, weak as a business on its own.
- **Small businesses:** they need cross-app glue and have no IT. The alternatives they already pay for are no-code builders and automation tools. Medium.
- **Enterprise IT (letting staff customize safely):** they already run extensions at 99% prevalence, they fear extension security incidents, they have budget, and they can deploy through managed browsers, which bypasses store discovery. Strongest.

**Horizontal versus vertical:** the evidence points to a *vertical start* inside a horizontal-capable technology. Overlays break per app, so reliability comes from depth in one ecosystem (e.g., one dominant SaaS suite or one industry's portals). Platform agents are horizontal and free, so a startup cannot win horizontally on breadth.

**Reachable market (estimates, not sourced totals; assumptions stated)**
- **Enterprise governed SaaS/browser customization:** assume 20,000–60,000 mid-size and large organizations worldwide reachable over about 5 years, of which 2–10% buy, at $15k–$80k/year. That gives 400–6,000 customers and roughly **$6M–$480M ARR reachable**. The central case (2,000 customers × $30k) is about $60M.
- **Vertical overlay (one industry's legacy web/desktop apps):** assume 50,000–200,000 small and mid-size firms in a vertical such as clinics, brokerages or logistics, 1–5% adoption, $1.2k–$6k/year. That gives roughly **$0.6M–$60M ARR**.
- **Prosumer/power-user:** assume 12M userscript-capable users plus a similar automation population, 0.5–3% paying $30–$100/year. That gives roughly **$2M–$70M**, realistic only as a funnel.
- **Android deterministic-automation niche:** installed base not sourced; Unknown.
Industry totals such as RPA, no-code and "vibe coding market" claims are not addressable revenue and are excluded.

## Hypothesis verdict
**Partly confirmed.**
- **Confirmed:** building the feature is no longer the binding constraint (Lovable's traction, Gemini text-to-widget, agents above the human baseline on OSWorld-Verified). The platform lock is real and tightest on iOS, as the 2.5.2 enforcement against generated-app builders shows. Android is tightening too, through developer verification, the autonomous-accessibility ban and Advanced Protection.
- **Rejected as the *sole* or *main* blocker.** Equal or larger blockers are (1) demand shape, since most people don't customize and the best consumer personal-software startup pivoted away from user-built apps, (2) retention and maintenance of generated software (20–40% churn), (3) the trust and predictability costs of self-changing software, and (4) platform capture: Google, Apple, Microsoft, Meta and OpenAI all shipped or previewed agents that act inside apps in 2026, for free or bundled.
- **Overlay approach:** viable on **web and desktop**, especially sold to businesses with IT governance. It is hostile on mobile. iOS has no mechanism, and Android policy bans autonomous accessibility agents and is moving toward verified-only installs. Ban and breakage risk is manageable only where the buyer controls the environment (managed browsers and desktops) and the overlay compiles to deterministic, reviewable changes.
- **AI-native platform approach:** weak for a startup as a consumer OS or device. Humane failed, Atlas was retired, and incumbents own distribution and now ship generated UI and agents natively. It is stronger only as a narrow "generated internal tools on your own data" play, which is already crowded (Lovable, Replit and others).

## Assessment
| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Potential | Medium | Real budget in enterprise/SMB cross-app friction and proven builder spend (Lovable). Consumer demand is thin and platforms give agents away free. Reachable ARR in the central enterprise case is tens of millions, with upside if it becomes the governance standard. | Medium |
| Entry difficulty | High | Platform policy is tightening (iOS 2.5.2, Play accessibility, Android verification, MV3). Incumbents ship agents natively. Overlay reliability and security must reach IT-grade. Extension distribution is winner-take-most. | Medium |
| Founder fit | Unknown | Not assessed: no founder information provided | — |

## Buyer/problem opportunities
| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
| --- | --- | --- | --- | --- |
| For IT/ops leads at 200–5,000-person companies, when staff work across 5–15 SaaS tools daily, missing buttons, views and cross-app links cause copy-paste "swivel-chair" work (cost to be measured in interviews as minutes per employee per day); today they use Zapier-style automation, ad hoc Tampermonkey scripts, RPA, or nothing. | Vendors won't build niche features; unmanaged scripts and extensions are a security liability (multi-million-user hijack campaigns 2025). | Managed browser extension where staff describe a tweak and AI generates a scoped userscript/UI change. IT reviews, versions, rolls out per team and gets an audit log. Auto-repair is proposed when a site's DOM changes. | MV3 userScripts API is stable post-MV2; LLMs write and repair DOM code; IT already manages extensions (99% prevalence). | Google ships equivalent "Gemini in Chrome" customization for Chrome Enterprise; SaaS vendors' ToS or anti-automation; enterprise browsers (Island-type) bundle it. |
| For operations staff in one vertical (e.g., insurance brokers, freight forwarders, clinic admins), when they re-key data between legacy carrier/payer web portals and their own system, manual re-entry causes hours per week per staffer and error rework; today they use offshore data entry, RPA bots or manual work. | Portals have no APIs; RPA is brittle and expensive to maintain. | Vertical overlay and agent that compiles each repeated task into a deterministic, human-confirmed flow, with self-healing selectors, for the top 20 portals in that vertical. | Computer-use agents now handle short verified tasks well (OSWorld-Verified above the human baseline) but fail on long unattended runs, so a human-confirmed design fits the current capability. | Portal owners block bots or change ToS; incumbent RPA vendors add LLM repair; regulated-data compliance burden. |
| For Android power users and small-business owners who run their phone as a work tool, when they repeat multi-step phone routines, setup friction in Tasker/MacroDroid means automations never get built; today they use Tasker, MacroDroid, or nothing. | Tasker-class tools are powerful but hard; Play policy bans autonomous agents via accessibility but allows deterministic rules. | Natural-language → deterministic automation compiler that outputs rule-based flows (policy-compliant), shareable as templates. | Play policy explicitly permits deterministic trigger/action automation while banning LLM autonomy, so a compiler fits the rule. | Gemini Intelligence automations cover the same jobs for free; developer verification goes global in 2027; Advanced Protection-style accessibility limits spread to default settings. |
| For finance/accounting firms running Windows desktop line-of-business software without APIs, when month-end tasks require repetitive UI work across desktop apps, staff hours and errors at close cause overtime and delays; today they use RPA (UiPath-type), macros or manual work. | RPA maintenance cost; desktop apps lack connectors. | Windows agent that runs in Microsoft's agent workspace/containers and converts recorded tasks into reviewed, versioned automations with an audit trail. | Windows now provides sanctioned agent identity, workspace and MCP connectors, which lowers the security objection to desktop overlays. | Microsoft Copilot Actions matures into GA for the same use; LOB vendors add MCP connectors themselves. |

## Evidence
| Claim | Source (link) | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| Android developer verification required from 30 Sep 2026 in BR/ID/SG/TH; global 2027; ADB and advanced flow remain | https://android-developers.googleblog.com/2026/06/android-developer-verification.html | Jun 2026 / 2026-12-16 | Primary (Google); rollout details changed over time |
| Apple DMA compliance report describes alternative marketplaces and notarization | https://www.apple.com/legal/dma/NCS-March-2026.pdf | 7 Mar 2026 / 2026-12-16 | Primary (Apple), non-confidential summary |
| Apple EU single terms from 1 Oct 2026, 5% commission, looser marketplace eligibility | https://techcrunch.com/2026/08/18/apple-overhauls-its-eu-app-store-fees-loosens-rules-for-alternative-app-stores/ | 18 Aug 2026 / 2026-12-16 | Reputable press |
| Setapp Mobile closed 16 Feb 2026 | https://techcrunch.com/2026/02/22/move-over-apple-meet-the-alternative-app-stores-available-in-the-eu-and-elsewhere/ | 22 Feb 2026 / 2026-12-16 | Reputable press |
| Eight live alternative-marketplace developers named in Apple's 2026 report | https://techyorker.com/iphone-app-store-vs-alternative-app-stores-fees-security-and-updates-eu/ | Nov 2026 / 2026-12-16 | Secondary summary of Apple report; not verified in primary |
| Chrome MV2 disabled (Chrome 138, Jul 2025), enterprise exception removed (139), store removal 31 Aug 2026 | https://cunicula.com/en/articles/manifest-v3-content-blocking-limits | 2026 / 2026-12-16 | Secondary citing Google's MV2 timeline |
| Tampermonkey ~12M Chrome users; requires "Allow User Scripts" toggle on Chrome 138+ | https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en ; https://browsers.to/extensions/userscript-managers | 2026 / 2026-12-16 | Store-displayed (rounded); toggle detail secondary |
| 91.5% of 314,807 Chrome Web Store listings under 1,000 users | https://crawlora.net/blog/chrome-extension-graveyard-2026 | Jul 2026 crawl / 2026-12-16 | Vendor dataset, single snapshot |
| 50% of extensions under 16 installs; paid extensions 8.9% of listings, under 2.6% of installs | https://extensionmonitor.com/blog/breaking-down-the-chrome-web-store-part-1/ | 2019 / 2026-12-16 | Old data |
| 99% of enterprise users have an extension; extension hijack campaigns 2025; ~350M users of security-noteworthy extensions | https://nhimg.org/browser-extension-threat-statistics-guide | 2025 / 2026-12-16 | Secondary compilation of LayerX, arXiv 2406.12710, Koi, GitLab |
| Fewer than 5% of Word users changed settings | https://www.shopify.com/partners/blog/cognitive-load | ~2011 study, cited / 2026-12-16 | Old, non-scientific, secondary citation of Spool |
| Router defaults: only about half change any default | https://www.researchgate.net/publication/388761252_WHO_HAS_THE_POWER_A_COMPARATIVE_ANALYSIS_TO_PARENTAL_CONTROLS_ON_SOCIAL_MEDIA_PLATFORMS | n.d. / 2026-12-16 | Secondary citation of earlier academic study |
| UK CMA: minority ever changed default mobile browser | https://assets.publishing.service.gov.uk/media/62a0c87dd3bf7f0373c75005/Appendix_G_-_Pre-installation_default_settings_and_choice_architecture_for_mobile_browsers.pdf | 2022 / 2026-12-16 | Regulator survey; browser-specific |
| 90% of ~4,500 Android survey respondents say they change defaults | https://reason.org/commentary/default-settings-dont-drive-search-engine-queries/ | 2021 survey / 2026-12-16 | Self-reported, non-scientific, opinion outlet |
| Gemini multi-app automation; Gemini Intelligence incl. text-to-widget (12 May 2026) | https://www.engadget.com/2170770/gemini-intelligence-brings-app-automation-to-android/ ; https://www.gizchina.com/google-ai/google-turns-android-into-an-ai-agent-gemini-intelligence-announced | May 2026 / 2026-12-16 | Press coverage of announcement |
| Gemini automation 40+ apps (22 Jul 2026); AppFunctions needs Android 16 | https://ecorpit.com/android-app-agent-ready-gemini-app-actions-2026/ | Jul 2026 / 2026-12-16 | Secondary developer blog |
| Consumer Gemini Agent launched 14 Dec 2026 in US/CA/AU/KR, free | https://tech.yahoo.com/ai/gemini/articles/google-launches-gemini-ai-agent-173842159.html | 14 Dec 2026 / 2026-12-16 | Press (Investing.com via Yahoo); launch, no usage data |
| Siri AI developer preview 3 Nov 2026; custom App Intents as tools; spring 2027 customer availability | https://verygood.ventures/blog/siri-ai-is-your-app-ready/ ; https://developer.apple.com/videos/play/wwdc2026/240/ | Nov 2026 / 2026-12-16 | Developer blog + Apple WWDC session |
| Windows agent workspace, Copilot Actions experimental, MCP agent connectors | https://support.microsoft.com/en-us/windows/ai/ai-features/experimental-agentic-features | 2025–2026 / 2026-12-16 | Primary (Microsoft) |
| Microsoft Execution Containers GA 7 Oct 2026 | https://spiritt.ai/resources/guides/windows-agentic-os | Dec 2026 / 2026-12-16 | Secondary vendor guide |
| Apple blocked Replit/Vibecode updates and pulled Anything under 2.5.2 (Mar 2026) | https://www.macrumors.com/2026/03/30/apple-pulls-vibe-coding-app/ | 30 Mar 2026 / 2026-12-16 | Reputable press citing The Information and Apple statement |
| App Store submissions +84% in a quarter driven by AI tools | https://thenextweb.com/news/vibe-coding-apple-app-store-surge-crackdown | 2026 / 2026-12-16 | Press; underlying data source not verified |
| Apple Guideline 2.5.19 on hidden features (Oct 2026); Replit resolved with Apple (May 2026) | https://foresightmobile.com/blog/apple-rejecting-vibe-coded-apps ; https://letsdeploy.it/guides/is-apple-blocking-vibe-coded-apps | 2026 / 2026-12-16 | Secondary |
| Play policy: automation tools are not accessibility tools; autonomous agent use banned, deterministic rules allowed | https://support.google.com/googleplay/android-developer/answer/10964491?hl=en | Fetched Dec 2026 / 2026-12-16 | Primary (Google Play policy); date of autonomy clause unknown |
| Android 17 Advanced Protection restricts AccessibilityService to verified tools | https://blog.google/security/android-advanced-protection-updates/ | 1 Oct 2026 / 2026-12-16 | Primary (Google); opt-in mode only |
| OSWorld-Verified human baseline 72.36%; agents above 80% in 2026 | https://www.pointer.ai/blog/sota ; https://presenc.ai/research/osworld-computer-use-leaderboard-2026 | May–Oct 2026 / 2026-12-16 | Vendor claim + tracker; OSWorld 2.0 figures inconsistent |
| AndroidWorld saturated (>90%); MobileWorld best 51.7% | https://arxiv.org/html/2512.19432v1 ; https://aclanthology.org/2026.acl-long.278.pdf | 2025–2026 / 2026-12-16 | Peer-reviewed (ACL 2026) |
| Anthropic acquired Vercept (25 Feb 2026) | https://itdoeswhatnow.com/benchmarks/osworld/ | 2026 / 2026-12-16 | Secondary; terms undisclosed |
| Lovable ARR milestones and $13.3B valuation | https://en.wikipedia.org/wiki/Lovable_(company) ; https://aimagazine.com/news/lovable-europes-vibe-coding-platform-crosses-us-600m-arr | Aug–Sep 2026 / 2026-12-16 | Company-reported ARR via press; not audited |
| AI app builder churn 20–40% (Bolt CEO); traffic declines (Barclays) | https://dnyuz.com/2025/09/26/ai-vibe-coding-tools-may-be-going-from-boom-to-bust-new-data-shows-heres-why/ | Sep 2025 / 2026-12-16 | Syndicated Business Insider; market-wide figure, not per company |
| AI apps keep fewer subscribers (21.1% vs 30.7% annual) | https://founden.ai/articles/why-most-ai-built-apps-earn-0-and-how-to-get-paid-2026 | 2026 / 2026-12-16 | Secondary citing RevenueCat/TechCrunch |
| About half of 2025 AI app builders dead or pivoted by Apr 2026 | https://www.taskade.com/blog/vibe-coding-graveyard | 2026 / 2026-12-16 | Low-quality, self-interested vendor blog; directional only |
| Wabi pre-seed $20M (Nov 2025), pivot (28 Sep 2026), $55M at $1.25B (29 Oct 2026) | https://techfundingnews.com/wabi-55m-funding-1-25b-valuation-ai-messenger/ ; https://www.securities.io/wabi-secures-55-million-led-by-ivp-at-a-1-25-billion-valuation/ | Oct 2026 / 2026-12-16 | Press of company announcement; no user data |
| Humane assets to HP $116M; AI Pin shut 28 Feb 2025 | https://beebom.com/humane-ai-pin-shutdown-after-hp-acquisition/ | Feb 2025 / 2026-12-16 | Press |
| ChatGPT Atlas launched 21 Oct 2025, shut 9 Aug 2026; merged into ChatGPT desktop app | https://en.wikipedia.org/wiki/ChatGPT_Atlas ; https://www.ai-toolbox.co/chatgpt-management-and-productivity/chatgpt-atlas-browser-guide-2026 | 2026 / 2026-12-16 | Secondary citing OpenAI release notes |
| OpenAI io device not shipping before end Feb 2027 (court filing) | https://www.ventureatlas.org/product/openai-io-hardware-device | Aug 2026 / 2026-12-16 | Secondary report of a filing |
| Meta Muse launched 8 Sep 2026; free plus $20/$100 tiers; secure VM | https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/ ; https://www.pbs.org/newshour/nation/meta-launches-personal-ai-agent-muse-to-help-with-everyday-tasks | Sep 2026 / 2026-12-16 | Reputable press; no usage data |
| Static menus faster than adaptive; users prefer adaptable (27 participants) | https://www.cs.ubc.ca/labs/edapt/papers/findlater2004.pdf | CHI 2004 / 2026-12-16 | Peer-reviewed lab study; old but foundational |
| Accuracy and predictability drive satisfaction with adaptive UIs | https://dl.acm.org/doi/abs/10.1145/1357054.1357252 | CHI 2008 / 2026-12-16 | Peer-reviewed |
| Office 2000 adaptive menus judged unsuccessful; most corporate users turned them off | https://learn.microsoft.com/en-us/archive/blogs/jensenh/combating-the-perception-of-bloat-why-the-ui-part-3 | 31 Mar 2006 / 2026-12-16 | Primary practitioner account (Microsoft) |
| Malleable software: gentle slope; AI codegen alone insufficient | https://www.inkandswitch.com/essay/malleable-software/ | Jun 2025 / 2026-12-16 | Research essay (opinion plus prototypes) |

## Implications
- **Do not build a consumer mobile overlay.** iOS has no legal mechanism. Android is closing the accessibility path to AI agents and moving to verified-only installs in 2027. Google and Apple are shipping their own agent layers, which will be free.
- **Do not build a new consumer AI OS or device.** The evidence on Humane, Atlas and Wabi's pivot, plus free incumbent agents, makes this capital-intensive with poor odds.
- **Build on the surfaces the platforms tolerate and buyers control:** managed browsers and managed desktops. Sell to whoever already pays for customization on behalf of others (IT, ops, builders).
- **Design for "adaptable, governed" software, not "self-modifying".** Every change should be user- or admin-initiated, previewed, versioned, reversible and audited. Make "auto-repair after app update" the core reliability feature, since that is what scripts and RPA have historically lacked.
- **Start vertical.** Pick one ecosystem where breakage can be absorbed through depth, and measure the cost of manual work before building horizontally.
- **Watch platform signals as kill-switches:** Chrome Enterprise AI customization features, SaaS vendor anti-automation ToS, Android verification and accessibility changes reaching default settings, and Copilot Actions reaching GA.

## Open questions
- How many minutes per day do target staff actually lose to missing features and cross-app copy-paste, and would IT pay to fix it rather than tolerate it? (Requires time studies and buyer interviews.)
- Does IT trust AI-generated userscripts and UI changes, even with review and audit, enough to deploy them? What security review would they require?
- Who in the organization makes the changes: end users, team "champions", or IT? Does a "customize for others" champion exist in each target vertical?
- How often do target SaaS and portal UIs change, and how much breakage would customers tolerate before churning? (Requires a pilot with telemetry.)
- Will SaaS vendors tolerate overlays on their UIs, or treat them as ToS violations? (Requires vendor conversations.)
- For Android power users: would they pay for an NL-to-deterministic automation compiler once Gemini handles common tasks for free?
- How often do requests on public feature boards get built? I found no reliable dataset, so sampling boards directly is needed.

## Next step
Run a two-week, interview-plus-observation sprint with 10–15 IT/ops leads at 200–5,000-person companies, plus 5 ops staff in one candidate vertical such as insurance brokerage. Ask each to list the top three missing features or cross-app links in their tools and estimate weekly time lost. Show a clickable mock of "describe a tweak → IT-approved userscript with audit and rollback". This is the cheapest way to test the largest unknowns: whether the buyer pays, whether IT trusts governed AI changes, and whether the pain is concentrated enough for a vertical start. Desk research cannot answer these, and the platform-policy risks above are already well documented.

## Sources

1. [How to Use Smart Defaults to Reduce Cognitive Load - Shopify](https://www.shopify.com/partners/blog/cognitive-load)
2. [Default settings don't drive search engine queries](https://reason.org/commentary/default-settings-dont-drive-search-engine-queries/)
3. [WHO HAS THE POWER?: A COMPARATIVE ANALYSIS TO PARENTAL CONTROLS ON SOCIAL MEDIA PLATFORMS](https://www.researchgate.net/publication/388761252_WHO_HAS_THE_POWER_A_COMPARATIVE_ANALYSIS_TO_PARENTAL_CONTROLS_ON_SOCIAL_MEDIA_PLATFORMS)
4. [Appendix G: pre-installation, default settings and choice](https://assets.publishing.service.gov.uk/media/62a0c87dd3bf7f0373c75005/Appendix_G_-_Pre-installation_default_settings_and_choice_architecture_for_mobile_browsers.pdf)
5. [The Chrome Web Store Graveyard: 91.5% of Extensions Have Under 1,000 Users - Crawlora](https://crawlora.net/blog/chrome-extension-graveyard-2026)
6. [Breaking Down the Chrome Web Store](https://extensionmonitor.com/blog/breaking-down-the-chrome-web-store-part-1/)
7. [Most Google Chrome extensions have fewer than 1,000 installs](https://www.techspot.com/news/81286-most-google-chrome-extensions-have-fewer-than-1000.html)
8. [The majority of Chrome extension installs are split across these 13 apps](https://www.itpro.com/web-browser/34144/the-majority-of-chrome-extension-installs-are-split-across-these-13-apps)
9. [Browser Extension Threat Statistics](https://nhimg.org/browser-extension-threat-statistics-guide)
10. [State of vibe coding 2026: money, adoption, churn and security](https://host0.ai/blog/state-of-vibe-coding-2026)
11. [How to Make Money With Vibe Coding: Why Most Earn \$0 (2026)](https://founden.ai/articles/why-most-ai-built-apps-earn-0-and-how-to-get-paid-2026)
12. [AI vibe coding tools may be going from boom to bust, new data shows. Here’s why.](https://dnyuz.com/2025/09/26/ai-vibe-coding-tools-may-be-going-from-boom-to-bust-new-data-shows-heres-why/)
13. [Is the Vibe Coding Bubble Starting to Burst?](https://www.finalroundai.com/blog/vibe-coding-bubble)
14. [Eugenia Kuyda on X: "Today, we’re thrilled to announce \$20M in funding led by @a16z, with support from @saranormous, @amasad, @akothari, @garrytan, @justinkan, @atShruti, @naval, @scottbelsky, @gokulr, @soleio, @kevinhartz and more. @wabi is ushering in a new era of personal software, where anyone… / X](https://x.com/ekuyda/status/1986135875479380479)
15. [Wabi raises \$55M from IVP at \$1.25B: Can Replika’s founder out-run Meta’s Muse and Instinct? — TFN](https://techfundingnews.com/wabi-55m-funding-1-25b-valuation-ai-messenger/)
16. [Eugenia Kuyda on X: "Today, I’m excited to share that we’ve raised \$55M in Series A funding at a \$1.25B valuation, led by @IVP, with support from @a16z, @ForerunnerVC, and an incredible group of founders and investors including @Benioff, @tobi, @dickc, and @marissamayer. Everyone has an operating… / X](https://x.com/ekuyda/status/2115819179756671330)
17. [Wabi Raises \$55M at \$1.25B Valuation for Personal AI Agent](https://aiparabellum.com/wabi-raises-55m-1-25b-valuation-personal-ai-agent/)
18. [Personal AI Startup Wabi Raises \$55M at \$1.25B Valuation](https://credx.media/articles/wabi-funding-55m-1-25b-valuation-multiplayer-ai)
19. [Meta pushes into personal AI agents in Muse Spark family](https://www.cnbc.com/2026/09/08/meta-personal-ai-agents-public-reckoning-privacy-safety.html)
20. [Apple Pulls Vibe Coding App 'Anything' From App Store, Escalating Enforcement \[Updated\] - MacRumors](https://www.macrumors.com/2026/03/30/apple-pulls-vibe-coding-app/)
21. [Vibe coding drove an 84% jump in App Store submissions. Apple is cracking down.](https://thenextweb.com/news/vibe-coding-apple-app-store-surge-crackdown)
22. [Is Apple Blocking Vibe-Coded Apps? The Facts So Far](https://letsdeploy.it/guides/is-apple-blocking-vibe-coded-apps)
23. [Is Apple Rejecting Vibe-Coded Apps? The October 2026 Rules](https://foresightmobile.com/blog/apple-rejecting-vibe-coded-apps)
24. [WWDC 2026 recap: what’s changing for ASO teams](https://www.apptweak.com/en/aso-blog/apple-wwdc-2026-recap)
25. [Siri AI App Intents: Make Your App Siri AI-Ready (2026)](https://spiritt.ai/resources/guides/make-your-app-siri-ai-ready)
26. [Siri AI Developer Preview: App Intents, Skills, Timeline](https://jootc.com/en/p/202611046585)
27. [Siri AI Developer Preview: Get Your App Ready by Spring](https://verygood.ventures/blog/siri-ai-is-your-app-ready/)
28. [Siri AI Opens to Developers: What App Actions Change](https://demystia.com/siri-ai-developer-preview-app-intents/)
29. [Apple’s DMA Compliance Report Non-confidential summary March 7, 2026](https://www.apple.com/legal/dma/NCS-March-2026.pdf)
30. [iPhone App Store vs Alternative App Stores: EU Fees, Security and Updates](https://techyorker.com/iphone-app-store-vs-alternative-app-stores-fees-security-and-updates-eu/)
31. [Apple changes app distribution terms to end EU fight over DMA compliance](https://www.mlex.com/mlex/antitrust/articles/2514830)
32. [Apple overhauls its EU App Store fees, loosens rules for alternative app stores](https://techcrunch.com/2026/08/18/apple-overhauls-its-eu-app-store-fees-loosens-rules-for-alternative-app-stores/)
33. [News Analysis: Apple makes further concessions as EU's Digital Markets Act gains traction-Xinhua](https://english.news.cn/europe/20260821/c60bf5a92e7940bc9a363953ad752435/c.html)
34. [Move over, Apple: Meet the alternative app stores available in the EU and elsewhere](https://techcrunch.com/2026/02/22/move-over-apple-meet-the-alternative-app-stores-available-in-the-eu-and-elsewhere/)
35. [Android developer verification: Rolling out to all developers on Play Console and Android Developer Console | Android Developers' Blog](https://developer.android.com/blog/posts/android-developer-verification-rolling-out-to-all-developers-on-play-console-and-android-developer-console)
36. [Android Developers Blog: Android developer verification: Building a safer ecosystem together](https://android-developers.googleblog.com/2026/06/android-developer-verification.html)
37. [Android Developer Verification 2026 and the Verifier App: Do You Need It? - Doply Blog](https://www.doply.io/en/blog/android-developer-verification-explained)
38. [Use of the AccessibilityService API - Play Console Help](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en)
39. [6 ways Advanced Protection on Android keeps you safe](https://blog.google/security/android-advanced-protection-updates/)
40. [Android 17's accessibility lock applies only if users opt in](https://www.pk-sharma.com/briefing/android-17-accessibility-lock-only-if-advanced-protection-is-on)
41. [Make your Android app agent-ready in 2026 (AppFunctions guide)](https://ecorpit.com/android-app-agent-ready-gemini-app-actions-2026/)
42. [Experimental Agentic Features](https://support.microsoft.com/en-us/windows/ai/ai-features/experimental-agentic-features)
43. [Windows Agentic OS (2026): Agent Workspace, MXC, Copilot](https://spiritt.ai/resources/guides/windows-agentic-os)
44. [Windows 11 Goes Agentic: Copilot Actions and MCP Security](https://windowsforum.com/threads/windows-11-goes-agentic-copilot-actions-and-mcp-security.389879/)
45. [Manifest V3 and the Limits of Chrome Content Blocking in 2026](https://cunicula.com/en/articles/manifest-v3-content-blocking-limits)
46. [Best Userscript Managers in 2026: Tampermonkey & More](https://browsers.to/extensions/userscript-managers)
47. [uBlock Origin is forever disabled in Chrome. Why it happened and what to use instead](https://adguard.com/en/blog/ublock-origin-disabled-chrome.html)
48. [uBlock Origin Not Working in Chrome? Why, and Your Options](https://adhole.fr/blog/ublock-origin-chrome-manifest-v3/)
49. [List of augmented browsing software](https://en.wikipedia.org/wiki/List_of_augmented_browsing_software)
50. [ChatGPT Atlas](https://en.wikipedia.org/wiki/ChatGPT_Atlas)
51. [ChatGPT Atlas Browser: Shutdown and What Replaced It (2026)](https://www.ai-toolbox.co/chatgpt-management-and-productivity/chatgpt-atlas-browser-guide-2026)
52. [Unused Chrome Extension Statistics 2026](https://www.aboutchromebooks.com/unused-chrome-extension-statistics-2026/)
53. [Pointer - A new state of the art for computer use](https://www.pointer.ai/blog/sota)
54. [OSWorld-Verified leaderboard: best AI models](https://agentsdirectory.dev/benchmarks/osworld/)
55. [OSWorld Leaderboard 2026: Computer-Use Scores, 2.0 and Verified](https://presenc.ai/research/osworld-computer-use-leaderboard-2026)
56. [The OSWorld AI benchmark, explained • It Does What Now?](https://itdoeswhatnow.com/benchmarks/osworld/)
57. [Proceedings of the 64th Annual Meeting of the Association for Computational](https://aclanthology.org/2026.acl-long.278.pdf)
58. [MobileWorld: Benchmarking Autonomous Mobile Agents in Agent-User Interactive, and MCP-Augmented Environments](https://arxiv.org/html/2512.19432v1)
59. [Building a Stable Planner: An Extended Finite State Machine Based Planning Module for Mobile GUI Agent](https://arxiv.org/pdf/2505.14141)
60. [AndroidWorld: A Dynamic Benchmarking Environment for Autonomous Agents](https://arxiv.org/html/2405.14573)
61. [What Happened to Humane? The AI Pin's Fall, the HP Deal and Who Got Refunds](https://legendmemory.ai/blogs/the-archive/what-happened-to-humane)
62. [Rabbit R1 vs Humane AI Pin: One Is Still Sold, One Was Shut Down](https://legendmemory.ai/blogs/the-archive/rabbit-r1-vs-humane-ai-pin)
63. [Humane AI Pin Alternatives (2026)](https://www.layer3labs.io/comparisons/humane-ai-pin-alternatives)
64. [The Vibe Coding Graveyard: 14 AI Tools That Died (2026)](https://www.taskade.com/blog/vibe-coding-graveyard)
65. [Gemini Intelligence brings app automation to Android - Engadget](https://www.engadget.com/2170770/gemini-intelligence-brings-app-automation-to-android/)
66. [Google Turns Android Into an AI Agent — Gemini Intelligence Announced](https://www.gizchina.com/google-ai/google-turns-android-into-an-ai-agent-gemini-intelligence-announced)
67. [Particle: Google Launches Consumer Gemini Agent to Run Tasks Across Its Apps](https://particle.news/story/google-launches-consumer-gemini-agent-to-run-tasks-across-its-apps)
68. [OpenAI built up to Skydive through voice, agents and a browser](https://qz.com/how-chatgpt-went-from-text-chatbot-to-skydive-desktop-control)
69. [io hardware device - OpenAI - Venture Atlas](https://www.ventureatlas.org/product/openai-io-hardware-device)
70. [OpenAI Launches ChatGPT Atlas: An AI-First Browser for macOS — AI In Context](https://aiincontext.com/articles/openai-launches-chatgpt-atlas-a-browser-with-ai-at-its-core-4609b488)
71. [Meta launches personal AI agent, Muse, to help with everyday tasks](https://www.pbs.org/newshour/nation/meta-launches-personal-ai-agent-muse-to-help-with-everyday-tasks)
72. [Meta debuts its Muse AI agent. Will consumers trust it?](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)
73. [Meta Muse AI - Personal AI Agent & Rollout Tracker](https://metaamuse.com/)
74. <https://www.cs.ubc.ca/labs/edapt/papers/findlater2004.pdf>
75. [Predictability and accuracy in adaptive user interfaces](https://dl.acm.org/doi/abs/10.1145/1357054.1357252)
76. [08-Findlater](https://kgajos.seas.harvard.edu/papers/AIMag09-AUIs.pdf)
77. [Combating the Perception of Bloat (Why the UI, Part 3)](https://learn.microsoft.com/en-us/archive/blogs/jensenh/combating-the-perception-of-bloat-why-the-ui-part-3)
78. [Why Microsoft Removed Clippy from Office? - WP Newsify](https://wpnewsify.com/blog/why-microsoft-removed-clippy-from-office/)
79. [Meta launches Muse personal AI agent in the US](https://technode.global/2026/09/09/meta-launches-muse-personal-ai-agent-us/)
80. [Malleable software: Restoring user agency in a world of locked-down apps](https://www.inkandswitch.com/essay/malleable-software/)
