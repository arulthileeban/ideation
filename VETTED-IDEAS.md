# Vetted ideas

Ideas that have been through a desk-research deep dive. Each is either queued for buyer outreach or being reworked first; the Outreach column says which. The plan (2026-12-22) is to collect three or four, then run outreach for all of them together.

**"Vetted" means desk research only.** It does not mean customers have confirmed demand. Being here is not a portfolio status; shortlisting, parking and rejecting still go through [DECISIONS.md](DECISIONS.md). Numbers follow the order ideas were added here and are never reused. Earlier history, where there is any, stays in [POTENTIAL-IDEAS.md](POTENTIAL-IDEAS.md).

| # | Idea | Space | Vetted | Outreach | From |
|---|---|---|---|---|---|
| 1 | [Incident evidence record](#1-incident-evidence-record) | [Physical AI](spaces/physical-ai/) | 2026-12-22 | Not started | [Potential idea 1](POTENTIAL-IDEAS.md#1-loss-evidence-layer-for-commercial-insurers) |
| 2 | [Visit a live place](#2-visit-a-live-place) | None yet; outside the active spaces | 2026-12-22 | On hold until the open problems below are worked through | Direct proposal |
| 3 | [Evening promises list](#3-evening-promises-list) | None yet; outside the active spaces | 2026-12-22 | On hold until the two-week self-test is done | Direct proposal |
| 4 | [Drone position checker](#4-drone-position-checker) | [Physical AI](spaces/physical-ai/) | 2026-12-22 | Not started | Direct proposal, combined with [potential idea 3](POTENTIAL-IDEAS.md#3-position-trust-layer-for-drones-and-robots) |

**Scored 2026-12-26:** all four, plus the four robotics areas, are compared in the [eight-idea scoring report](research/2026-12-26-eight-idea-scoring.md). Its top three is a proposal, not a decision.

## Broad areas behind these ideas

Each vetted idea is one use of a broader capability. The areas are named after how we got to each idea (agreed 2026-12-25). They organise the ideas for ranking; they are not vetted themselves and do not change the active spaces in [DECISIONS.md](DECISIONS.md).

| # | Broad area | The capability | How we got there | Directed ideas (vetted one in bold) |
|---|---|---|---|---|
| 1 | **Local sensor data processing** | Turn raw sensor data into a judgment on site | Old gadgets that AI could now make work, then sensing gadgets, then small AI models that run locally | **[Incident evidence record](#1-incident-evidence-record)**; walk-in cooler failure warnings; night-check monitor for home care; alarm watcher for ships and remote equipment |
| 2 | **Live 360° capture** | Capture a real place, and the people in it, so someone elsewhere can look around as if they were there | Immersive video calls, then simpler hardware, then places instead of calls because Meta is close on calls | **[Visit a live place](#2-visit-a-live-place)**; immersive video calls; a phone-scanned room with the live person placed inside it; saving a family home before it is sold; remote expert visits |
| 3 | **Real-world context capture for AI** | Capture daily life without a new device, and keep only what is useful | AI pendants, then a phone instead, then a short evening recap because all-day listening is crowded | **[Evening promises list](#3-evening-promises-list)**; job records for tradespeople; personal memory that works with any AI |
| 4 | **Positioning without GPS** | Work out where a machine is from cameras and other sensors, and know when that answer is wrong | Sovereign drone report, then a trust layer because navigation is crowded, then camera positioning, then the checker | **[Drone position checker](#4-drone-position-checker)**; camera positioning for drones; positioning for robots indoors or underground (new, not researched); independent testing of these systems; signed maps |

- **Ideas not in bold are not equally alive.** Some were stopped, folded into a vetted idea or only lightly screened. Check [DISCARDED-IDEAS.md](DISCARDED-IDEAS.md) and the deep dives before reviving one.
- **Idea 1 has drifted from its area.** Its current version mostly joins records from systems a site already has, and nothing in it has to run locally.

## 1. Incident evidence record

Formerly "Loss evidence layer for commercial insurers".

- **One line:** when an incident happens at a site, save everything that proves what happened before it is overwritten, and turn it into one timeline.
- **Problem:** operators lose or overpay claims because video, sensor data, inspection logs or the failed part are gone by the time anyone asks.
- **Product (hypothesis):** works across the site's existing cameras, sensors and maintenance systems. It states facts, gaps and uncertainty, and leaves fault, cause and coverage to a human expert.
- **First buyer (hypothesis):** the claims or risk lead at a multi-site operator with a large deductible or self-insurance, such as an apartment owner, regional grocer, restaurant or hotel group. Insurers come later.
- **First claim type:** undecided between slip-and-fall and water. The calls decide.
- **Price to test:** US$500 per disputed file.
- **Best evidence for it:**
  - Timing decides cases: 28 minutes of video helped reverse Costco's win in a 2025 appeal (D05).
  - Dated water-use records helped an insurer win a leak case in 2025 (D02).
  - About 8% of retail liability claims are litigated, but they take about 70% of the dollars (2019, D06).
- **Biggest risks:**
  - It may be a feature of camera or claims software, not a company. Verkada already generates incident reports (D09).
  - No one was found paying for this kind of record.
  - The record can hurt the operator who buys it.
  - Few water claims have good enough sensor data: about 2% in apartments (rough estimate, D01).
- **Confidence:** medium that the problem is real; low that someone will pay (opinion).
- **Outreach test:** 12 calls, using the [call plan and decision rules](spaces/physical-ai/reports/2026-12-22-loss-evidence-deep-dive.md#call-plan). Stop in this form if nobody will pay about US$500 a file or name an approver and a date.
- **Evidence:** D-numbers refer to the [2026-12-22 deep dive](spaces/physical-ai/reports/2026-12-22-loss-evidence-deep-dive.md). Named organisations are in the [buyer notes](spaces/physical-ai/sources/2026-12-22-loss-evidence-deep-dive-notes/buyer-and-workflow.md).

## 2. Visit a live place

Started as "immersive 360° video calls".

**Added because the problem looks real, although the numbers do not work yet.** The desk research recommended stopping the family and events version. The next step is a slow deep dive into what must change, not outreach.

- **One line:** put one small camera in a place, and let people who cannot be there join by link and look around it live, in a headset or on a phone.
- **Problem:** people miss places and moments they care about because of illness, distance or cost. A video call shows a face, but not the feeling of being there.
- **Product (hypothesis):** a simple camera kit and a private link. No app for visitors, and no technical skill needed from the host.
- **First buyer:** undecided. Families have the strongest feeling; factories hosting customer visits have the clearest budget.
- **Best evidence for it:**
  - Ten hospitalised children tried live 360° visits home in a Dutch study. They said they would use it again, and one saw the family dog better than on WhatsApp (M01).
  - People already pay for remote attendance: funeral streams cost US$125–295 per service (P05).
  - Avatour sells live 360° visits to businesses for about US$1,800–5,700 a year (P01).
- **Confidence:** medium that the problem is real; low that the current version is a business (opinion).

### What has to change

| # | Problem today | What would fix it | Ideas to explore (not researched) |
|---|---|---|---|
| 1 | No proof that looking around beats ordinary video | People choose it again without being asked | Focus on people cut off for weeks, not one-off events |
| 2 | Family events are one-time purchases | A buyer who pays every month | Sell to hospitals, care homes, funeral homes or venues |
| 3 | Faces look soft: about 37 pixels wide at two metres, against 183 on flat 4K (estimate, P02) | Faces clear enough to read | Stereo 180° camera, or a sharp face camera combined with a wide room view |
| 4 | Few viewers own a headset | Worth having on a phone, or the headset is supplied | Lend headsets through the place that pays |
| 5 | Easy for Insta360, EventLive or Avatour to copy | Something they cannot quickly add | Installed sites, or privacy controls for sensitive places |

**The numbers to beat (arithmetic, before costs):** at EventLive's US$69 an event, US$1M a year needs about 14,500 events. At US$5,700 a site, it needs about 176 sites.

### Order of work

1. **Is the feeling real?** Try one real visit with a headset, a phone and an ordinary video call.
2. **Who needs it again and again?** Find groups that are apart for weeks and an organisation that pays for them.
3. **Can faces look good enough?** Compare stereo 180°, 360° and flat video.
4. **Do the numbers work?** Rebuild price, repeat use and reach for the group found in step 2.

**Drop it if** people do not choose it again over ordinary video, or if no organisation will pay repeatedly.

- **Evidence:** M-numbers refer to the [immersive calls deep dive](research/2026-12-22-immersive-calls-deep-dive.md). P-numbers refer to the [live-place deep dive](research/2026-12-22-live-place-deep-dive.md).

## 3. Evening promises list

Started as "a phone app that captures your day in the background and keeps only useful data for your AI".

**Added because keeping only what matters is a real, unsolved problem.** The desk research recommended stopping the all-day listening version, which others already sell. This smaller version is being tested on ourselves before any outreach.

- **One line:** talk for about a minute each evening, and get a short list of what you promised and what others promised you, ready for your AI to use.
- **Problem:** things agreed out loud are often never written down, so they get forgotten, and your AI never hears about them.
- **Product (hypothesis):** a phone app that gathers quiet signals such as places, calendar and photos, and asks for a 60–90 second recap. It suggests at most seven facts, and you approve each one. It never listens unless you tap.
- **First users (hypothesis):** self-employed consultants and founders who use ChatGPT or Claude daily. Adults with ADHD are a close second.
- **Price to test:** US$10–15 a month.
- **Best evidence for it:**
  - In a 10-day MIT study, people used a memory assistant as an end-of-day review and rated 96% of its recalls helpful (R07).
  - They skipped sensitive and high-stakes conversations because recording felt risky or awkward, which favours a design that does not listen (R07).
  - No memory system in one benchmark scored above 62% for saving accurate facts, so a better filter would stand out (R04).
- **Biggest risks:**
  - No study was found showing that this kind of context improves AI answers (R03).
  - A free voice note, or a typed page about yourself, may be enough.
  - TwinMind, Mikii and Thine could add an evening list quickly. Apple is close too (R01, R02, R06).
  - AI apps keep only about 6% of monthly subscriptions after a year (R08).
- **Confidence:** medium that the problem is real; low that people will pay (opinion).
- **Next step:** the [two-week self-test](research/2026-12-22-evening-promises-self-test.md). Drop the idea if captured facts do not beat a ten-minute typed page.
- **Evidence:** R-numbers refer to the [phone-context deep dive](research/2026-12-22-phone-context-deep-dive.md).

## 4. Drone position checker

Proposed as "a non-GPS image-processing positioning system" for drones flying where GPS is jammed or faked.

**Scope chosen on 2026-12-22: the checker, not another positioning system.** The need is real, but positioning itself is crowded and partly free. The checker proves when a position can be trusted, which is the core of potential idea 3. Navigation only; targeting and weapon guidance are out of scope.

- **One line:** when a drone flies without GPS, tell it whether the position it is being given can be trusted, whichever vendor's system supplies it.
- **Problem:** without GPS, drones drift, crash or get grounded. Camera systems help, but some are confidently wrong by kilometres (G03).
- **Product (hypothesis):** a checker that works with any vendor's positioning system and answers trusted, degraded or unknown, with evidence. Free positioning code is the first system to check.
- **First buyer (hypothesis):** a smaller maker of fixed-wing survey, mapping or cargo drones that has no camera positioning of its own.
- **Price to test:** a paid test at US$15,000–25,000, then US$1,500–5,000 per aircraft.
- **Best evidence for it:**
  - Drone crashes and a port flight ban were reported in Lithuania in 2025 (G05).
  - ESA is funding camera guidance for inspection drones under jamming (G06).
  - No independent comparison of commercial systems was found (G07).
- **Biggest risks:**
  - No buyer was found who pays for checking separately from positioning.
  - Vydar, Palantir, Vermeer and others could add a trust signal. A basic one is already free (G08).
  - Ownership, citizenship and export rules may close some funding and customers (G04).
  - No map licence was found that clearly allows storing images on customers' drones (G03).
- **Confidence:** high that the need exists in defence; low that a small team can sell a separate checker (opinion).
- **Outreach test:** 15 interviews, then a recordings-only test, using the [test plan and stop rules](spaces/physical-ai/reports/2026-12-22-camera-positioning-deep-dive.md#the-next-test). Stop if two or fewer of 15 can show a GPS failure or lost sale in the past year, or if nobody pays a deposit.
- **Evidence:** G-numbers refer to the [camera positioning deep dive](spaces/physical-ai/reports/2026-12-22-camera-positioning-deep-dive.md).
