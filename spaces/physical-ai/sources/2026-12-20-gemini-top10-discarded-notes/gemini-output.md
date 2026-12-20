# Gemini output: top 10 from the discarded-ideas catalogue (raw, unverified)

- **Tool:** Gemini web app, "Deeper analysis" mode, 2026-12-20.
- **Input:** a condensed copy of [DISCARDED-IDEAS.md](../../../../DISCARDED-IDEAS.md): the stage legend and every discarded row, with source links and the "absorbed into live ideas" section removed (about 222 KB). No personal names were in the file.
- **Prompt:** "The attached file is a catalogue of about 900 startup ideas our founding team considered and discarded, each with the stage it reached and why it was dropped. Pick the top 10 ideas from this file that most deserve a second look as venture-scale startups. Only choose ideas that appear in the file and use their exact names. Weigh buyer pain and budget, market size, defensibility and timing, and take the recorded discard reason seriously: say whether you think it is fatal or fixable. For each of the 10 give: rank, exact idea name, the section it came from, a one-line pitch, why it beats its discard reason (or how to reshape it), the biggest risk, and the cheapest first test. Finish with a short note on any pattern across the 10."
- **Run:** Gemini searched the web for about 14 minutes; "Answer now" was pressed because the task needed only the file. Citation chips pointing at the uploaded file are omitted below.
- **Status:** model output. Treat as data, not evidence; claims about competitors and markets are unchecked.

---

Here are the 10 ideas from the catalogue that most deserve a second look as venture-scale startups, weighing buyer pain, budget, market size, defensibility, timing, and whether their recorded discard reason is fatal or fixable.

**1. Verified dependency and framework upgrade agent**
- Section: AI AppSec (spaces/ai-appsec/)
- One-line pitch: An autonomous upgrade agent for 100–1,000-developer platform teams that proves behavior is unchanged via replayed traffic and differential tests before auto-merging under policy.
- Discard reason — Fixable: It was actually rated High potential and simply left without follow-up, with concerns that patched-build suppliers (Chainguard, Seal, HeroDevs) might be simpler or that GitHub/labs might add auto-merge. Patched-build suppliers only backport security fixes and do not solve framework/major-version migrations, and GitHub's native tools still stop at PR generation rather than owning runtime-verified differential traffic replay.
- Biggest risk: Building reliable, zero-flake traffic replay and differential testing across messy customer environments without becoming a custom professional-services shop.
- Cheapest first test: Run a manual/concierge upgrade on one painful major-version jump (e.g., Spring Boot or React) for 3–5 mid-size engineering orgs using their staging traffic, charging only if it merges with zero regressions.

**2. Water and leak loss prevention for rental operators**
- Section: IoT + smart homes (archive/iot-smart-homes/)
- One-line pitch: Leak/freeze sensing and automatic shutoff paired with an LLM triage agent that filters false alarms, dispatches a vendor, and drafts the insurance claim for operators with 2k–20k units.
- Discard reason — Fixable: It was archived solely as part of the D-002 focus call, not killed on evidence. The stated risks (SmartRent bundling, slow carrier credit proof cycles) are solvable by selling directly to the operator's NOI/loss-deductible budget first—where one avoided multi-unit flood pays for the deployment—and layering in carrier rebates later as a distribution accelerator.
- Biggest risk: Hardware installation friction and false shutoffs alienating tenants or property managers.
- Cheapest first test: Sign one 1,000+ unit operator with recent water-loss claims for a 50-unit paid pilot using off-the-shelf valves and sensors, selling purely on the software triage and claim-documentation workflow.

**3. Field-service voice and camera assistant**
- Section: Interfaces for AI (archive/ai-interfaces/)
- One-line pitch: A phone-first (and smart-glasses-compatible) assistant that retrieves manuals and asset history, drafts work orders and parts lists, and writes directly back into ServiceTitan, Dynamics 365, or Salesforce.
- Discard reason — Fixable: Archived under D-002. The risk that Microsoft or FSM vendors bundle this is real horizontally, but residential/commercial trades (HVAC, refrigeration, elevators) are deeply fragmented with messy legacy PDF manuals and multi-brand equipment where horizontal FSM copilots remain shallow.
- Biggest risk: Platform bundling by ServiceTitan or Dynamics 365 absorbing the core note-to-work-order flow before you build a proprietary parts/diagnostics moat.
- Cheapest first test: Pick one trade (e.g., commercial refrigeration), shadow 5 technicians with a mobile web prototype hooked to their service manuals and ServiceTitan sandbox, and measure minutes saved per completed ticket.

**4. Vertical portal overlay**
- Section: Dynamic software workflows (archive/dynamic-software-workflows/)
- One-line pitch: Turns repetitive re-keying between no-API industry web portals (insurance brokers, freight forwarders, clinic billing) into fixed, human-confirmed flows with selector repair and audit logs.
- Discard reason — Fixable: Archived under D-002. Risks of portal owners blocking bots or UiPath entering healthcare can be mitigated by keeping it explicitly human-in-the-loop (user-initiated, browser-local execution rather than headless scraping) and picking one unsexy, fragmented vertical outside UiPath's core enterprise focus—like independent freight forwarders or specialty insurance brokers.
- Biggest risk: Selector brittleness turning into high ongoing maintenance overhead as third-party portals update their UIs.
- Cheapest first test: Build one fixed flow for 3 independent freight forwarders or insurance brokerages moving data between their two most-hated portals, and see if they pay monthly to eliminate the copy-paste step.

**5. Custody or condition record (X1; NE K2)**
- Section: Cross-model round (2026-12-18): convergences
- One-line pitch: A tamper-evident, AI-verified record of an item's physical condition across handoffs—rentals, turnovers, counters, and transit—so disputes settle automatically from shared evidence.
- Discard reason — Fixable: Ranked as a rare three-model unseeded convergence, yet never added to POTENTIAL-IDEAS.md. Treating it as a generic horizontal platform is too broad, so the fix is to wedge into one high-dispute, high-turnover category (such as AV/production gear or high-value tool rentals, pairing with Rental Black Box) where both parties already expect a checkout/return check.
- Biggest risk: Competing with "good enough" free photo-capture features already built into vertical rental POS software (Record360, Texada) unless you attach a measurable financial outcome or guarantee.
- Cheapest first test: Deploy a mobile capture link plus a $10 off-the-shelf shock/tilt tag at 2 independent AV or camera rental houses for 30 days to log return disputes avoided.

**6. Regulated voice-agent regression testing**
- Section: Audio AI (archive/audio-ai/)
- One-line pitch: A pre-release testing suite that replays consented calls and scores disclosures, identity verification steps, and tool calls across voice-agent vendors for banks, insurers, and health systems.
- Discard reason — Fixable: Recommended, then archived under D-002. While generic voice-agent eval is crowded (Coval, Hamming, Cekura) and partly bundled (Vapi, Retell), regulated enterprises cannot rely on a vendor's built-in tests to certify compliance across disclosures and identity gates—they need independent, auditable regression evidence before shipping updates.
- Biggest risk: Regulated procurement cycles dragging past early runway while general eval startups move upmarket into compliance checklists.
- Cheapest first test: Sell a one-time pre-launch compliance audit package to 3 mid-size fintechs, credit unions, or digital health clinics deploying voice agents, using a scripted replay harness.

**7. Caller verification after Amazon Connect Voice ID**
- Section: Audio AI (archive/audio-ai/)
- One-line pitch: A drop-in step-up verification layer (device/OTP, liveness challenge, risk rules) inside Amazon Connect for high-risk voice requests at mid-size banks, credit unions, and insurers.
- Discard reason — Fixable: Recommended, then archived under D-002. Pindrop is the entrenched enterprise incumbent, but mid-size credit unions and regional insurers migrating off Voice ID are often priced out of Pindrop's contracts and need a fast, API-first Amazon Connect drop-in focused on step-up authentication rather than heavy acoustic forensics.
- Biggest risk: False positives frustrating legitimate callers on high-stakes calls, combined with slow regulated bank/credit-union security reviews.
- Cheapest first test: Interview 10 Amazon Connect admins at mid-size credit unions or regional insurers about their Voice ID replacement timeline and offer a sandbox step-up flow plug-in.

**8. Install capture for heat pumps (seed 1)**
- Section: YC physical AI scan: ranked idea seeds (2026-12-17)
- One-line pitch: Phone video plus clamp-meter readings that prove each heat-pump installation meets manufacturer spec, sold to manufacturer and distributor warranty teams.
- Discard reason — Fixable: Ranked #1 of 14 seeds and simply left untested with buyers. The earlier Heat-pump QA version died because the federal 25C credit ended and installers resisted self-incrimination; re-aiming the buyer to manufacturer/distributor warranty teams fixes both problems, turning the tool into a requirement to unlock extended warranties or reduce costly truck-roll callbacks.
- Biggest risk: Contractors rebelling against mandatory documentation steps unless distributors strictly tie warranty coverage or fast-track reimbursement to it.
- Cheapest first test: Run 5 customer-discovery calls with regional HVAC distributors' warranty managers to quantify their annual cost of improper-install claims, then test a mobile capture checklist on 20 installs.

**9. Canary Defects (GF04; Gem INV 8 MisprintBot, INV 29 WrongScale)**
- Section: Cross-model round (2026-12-18): Gemini and GPT picks
- One-line pitch: Scheduled, known-bad items slipped into industrial packaging lines to continuously prove that existing vision-inspection cameras and checkweighers still reject defects.
- Discard reason — Fixable: Placed on the watchlist and never vetted. The lack of further research is an oversight, not a flaw: food, beverage, and pharma packagers already run periodic manual "challenge tests" for QA audits, and automating that adversarial check directly lowers recall risk without ripping and replacing existing line vision systems.
- Biggest risk: Line managers being wary of introducing physical test items onto high-speed production lines due to contamination or jam fears.
- Cheapest first test: Partner with one regional co-packer or contract food manufacturer to run a manual, logged canary-defect schedule for 2 weeks and measure how often their existing cameras miss drifted defect classes.

**10. Counter-UAS for civil and critical infrastructure**
- Section: Sovereign drone gaps (2026-12-19)
- One-line pitch: Detection, multi-sensor fusion software, integration, and managed monitoring to protect airports, utilities, and critical infrastructure from unauthorized drones.
- Discard reason — Fixable: Ranked #1 of 9 sovereign drone gaps, held back because only state actors may jam or use kinetic effectors. That is not a blocker to building a large software/services business: civil operators still urgently need detection, attribution, flight-path forensics, and law-enforcement handoff so they know when to pause operations or dispatch response teams, well short of jamming.
- Biggest risk: Long, compliance-heavy procurement cycles with airports, utilities, and government authorities, plus intense competition from well-funded defense-tech primes.
- Cheapest first test: Offer a temporary detection-and-alerting software pilot layered onto an existing security integrator's radar/RF feed at one regional airport or utility substation.

**Pattern across the 10**

Notice how seven of the ten were never killed on evidence—they were either archived in the D-002 focus sweep (Water and leak loss prevention, Field-service voice and camera assistant, Vertical portal overlay, Regulated voice-agent regression testing, Caller verification after Amazon Connect Voice ID) or left sitting on a watchlist/ranking without a buyer test (Verified dependency and framework upgrade agent, Install capture for heat pumps). More broadly, the strongest venture-scale reshapes here all share one trait: they drop the "sell a neat AI feature or hardware gadget" frame and attach directly to an existing budget line owned by a party that eats the financial loss (warranty teams, insurers, compliance auditors, engineering velocity, and critical-infrastructure operators).
