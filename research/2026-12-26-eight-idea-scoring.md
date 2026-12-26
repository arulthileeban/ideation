# Scoring all eight ideas: robot data leads, with the drone checker and incident record close behind

- **Space:** cross-space. Six ideas sit in [Physical AI](../spaces/physical-ai/); two are outside the active spaces under [D-002](../DECISIONS.md)
- **Date:** 2026-12-26
- **Type:** idea evaluation
- **Status:** draft; scores and top three are proposals, not portfolio decisions

**Desk research only. No buyer has been interviewed for any idea, and every score is opinion.**

## Summary

- **Proposed top three:** robot data (23 of 35), drone position checker (21) and incident evidence record (21). Confidence that this is the right set is about 60% (opinion).
- **Robot data has the clearest spending and the weakest edge.** Suppliers report real revenue, but they are well funded and a small team has little they cannot copy.
- **Nobody was found paying for the drone checker or the incident record.** Both can be tested with calls before anything is built.
- **Gaps of one or two points mean nothing.** Changing one judgement closes them.
- **Fit is the least certain column.** It assumes a small software and security team. The founders have not filled it in.

## Question

How do our four vetted ideas and the four robotics areas compare on the same seven criteria, and which should go to buyer calls first?

## Method

- **Criteria, 1 to 5 each:** 1 is unfavourable, 3 is credible but mixed, 5 is strongly favourable.
  - **Pain:** how costly and frequent the problem is
  - **Buyer:** a reachable buyer with a budget, and signs of spending
  - **Edge:** what rivals cannot quickly copy
  - **Repeat:** whether the same customer pays again
  - **Money:** margin and possible size
  - **Fit:** whether it suits the team
  - **Timing:** why now
- **One offer per area.** The robotics areas each hold several offers, so the strongest was scored.
- **Three desk reviews.** Reviews B and C scored before seeing review A, then checked claims online. The final score is the middle of the three on each criterion.
- **They are not three independent votes.** All three used the same evidence base, so agreement does not prove demand.
- **Totals are an exception to the usual method.** [FRAMEWORK.md](../FRAMEWORK.md) says not to add scores up, because a fatal weakness can hide in a good total. They were requested here to start the ranking discussion.

## Findings

### 1. Scores

| Idea (offer scored) | Pain | Buyer | Edge | Repeat | Money | Fit | Timing | Total /35 | Without Fit /30 |
|---|---|---|---|---|---|---|---|---|---|
| **Robot data** (targeted collection) | 4 | 4 | 1 | 4 | 3 | 2 | 5 | **23** | 21 |
| **[Drone position checker](../VETTED-IDEAS.md#4-drone-position-checker)** | 4 | 2 | 2 | 3 | 3 | 3 | 4 | **21** | 18 |
| **[Incident evidence record](../VETTED-IDEAS.md#1-incident-evidence-record)** | 4 | 2 | 2 | 3 | 3 | 4 | 3 | **21** | 17 |
| **Robot maintenance** (cleaning-robot repair) | 3 | 4 | 1 | 4 | 2 | 1 | 3 | **18** | 17 |
| **Robotics finance** (invoice and equipment brokerage) | 3 | 3 | 1 | 3 | 2 | 1 | 3 | **16** | 15 |
| **[Evening promises list](../VETTED-IDEAS.md#3-evening-promises-list)** | 2 | 2 | 1 | 2 | 2 | 4 | 3 | **16** | 12 |
| **Perception** (vision setup and re-testing) | 3 | 2 | 1–2 | 2–3 | 2 | 2 | 2 | **15** | 13 |
| **[Visit a live place](../VETTED-IDEAS.md#2-visit-a-live-place)** | 2 | 2 | 1 | 2 | 2 | 2 | 2 | **13** | 11 |

- **Robot data QA**, the other data offer, scored 20–21 in reviews B and C. The problem is real [S06] and it fits the team better, but no outside purchase was found.
- **Perception** rests on two reviews that split Edge and Repeat differently and both reached 15. Review A scored a different offer, a ready-made sensor kit, at 17. The other two put that kit at 14.

### 2. Where the reviews differed

| Idea | Review A | Review B | Review C |
|---|---|---|---|
| Robot data: collection | 24 | 24 | 22 |
| Drone position checker | 22 | 21 | 21 |
| Incident evidence record | 23 | 21 | 18 |
| Cleaning-robot repair | 19 | 18 | 17 |
| Finance brokerage | 17 | 16 | 16 |
| Evening promises list | 18 | 15 | 15 |
| Perception | 17 (sensor kit) | 15 | 15 |
| Visit a live place | 14 | 14 | 12 |

**The incident record is the biggest disagreement.** Review C marked Money and Timing down: US$500 a file is small, and nothing forces a purchase now. Review C still kept it in the top three because it is cheap to test.

### 3. Why each idea landed there

| Idea | Best sign | Most likely to kill it | Cheapest next test |
|---|---|---|---|
| **Robot data** | Mind Robotics is hiring someone to run RFPs and paid pilots [S01]. FS Studio runs an active collection programme for a lab [S02]. XDOF's chief executive claims 20 customers [S03] | Funded suppliers win the work and push it down to staffing margins [S03–S05] | 10 calls covering collection and QA together. Continue if two would order a paid pilot |
| **Drone position checker** | The need is real in defence, and no independent comparison was found (G05, G07 in the [deep dive](../spaces/physical-ai/reports/2026-12-22-camera-positioning-deep-dive.md)) | Drone makers treat it as a built-in feature. An ESA-funded project already covers position integrity for drones [S07]. Ownership or export rules could also block it | The 15 planned interviews. Build nothing until someone pays a deposit |
| **Incident evidence record** | A few litigated claims take most of the money (D06 in the [deep dive](../spaces/physical-ai/reports/2026-12-22-loss-evidence-deep-dive.md)) | Camera software already does enough. Verkada exports one incident record as a PDF for insurers [S08] | The 12 planned calls |
| **Cleaning-robot repair** | Mobotics is signing up service partners [S09] | Burroughs already serves Pudu and Avidbots with 500 or more technicians [S10, S11]. Gausium says about 70% of faults are fixed remotely [S12] | Ask Mobotics and distributors for rates and call volume |
| **Finance brokerage** | Gateway pays brokers for the life of an account [S13] | General brokers already do this. The standard commission is 5%, and the page does not say of what [S13] | Ask lenders for the broker agreement and the commission base |
| **Evening promises list** | Nearly free to test on ourselves | A free note is enough, and a free app already tracks promises both ways [S14] | The [two-week self-test](2026-12-22-evening-promises-self-test.md) |
| **Perception** | Integrators need vision skills they may lack (hypothesis) | Suppliers give design help away or sell packaged kits [S15, S16] | Review five past proposals with one integrator |
| **Visit a live place** | Avatour sells a business version (P01 in the [deep dive](2026-12-22-live-place-deep-dive.md)) | People do not choose it over ordinary video | One real visit compared by headset, phone and video call |

## Evidence

G, D and P numbers refer to the linked deep dives. "Checked" means the page was opened for this report on 2026-12-26.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| S01. Mind Robotics role covers RFPs, supplier evaluation and paid pilot collections | [Job posting](https://jobs.a16z.com/jobs/mind-robotics/fdd6389a-cf43-449c-8ebf-a2279449d6ab--head-of-robotics-data-acquisition-strategy) | 2026-11-13 / 2026-12-26 | Checked. Shows intent to buy, not a purchase |
| S02. FS Studio runs data collection on a lab's own robots; time and materials; 10+ robots at peak | [Case study](https://fsstudio.com/case-study/running-a-teleoperation-data-floor-for-a-frontier-ai-lab/) | Undated / 2026-12-26 | Checked. Vendor account; client unnamed; no price |
| S03. XDOF: US$70M raised; chief executive says 20 customers | [TechCrunch](https://techcrunch.com/2026/06/17/collecting-robot-training-data-is-dirty-unglamorous-work-some-ai-labs-are-already-paying-xdof-to-do-it/) | 2026-06-17 / 2026-12-26 | Checked. Customer count is a company claim |
| S04. XDOF: annualised revenue approaching US$50M | [TechCrunch](https://techcrunch.com/2026/09/04/xdof-just-three-months-out-of-stealth-is-in-talks-for-a-series-b-at-a-1-2b-valuation/) | 2026-09-04 / 2026-12-26 | Checked. No source named for the figure; the company did not comment |
| S05. Mecka: US$126M Series C led by Lightspeed; began with video of people doing tasks | [Lightspeed](https://www.lsvp.com/stories/unlocking-the-robotics-data-bottleneck-our-series-c-investment-in-mecka); [amount](https://theaiinsider.tech/2026/12/09/mecka-raises-126m-in-series-c-funding-at-1-4b-valuation-to-expand-robotics-data-business/) | 2026-12-08 and 2026-12-09 / 2026-12-26 | Investor post checked; it does not state the amount, which comes from search results |
| S06. Scale: 292 of 4,088 robot demonstrations failed quality checks (7.1%) | [Scale Labs](https://labs.scale.com/blog/from-video-review-to-measurement) | 2026-07-13 / 2026-12-26 | Checked. One vendor sample. Supports the QA problem, not demand for an outside checker |
| S07. Thales Alenia Space presented a position-integrity concept for drones, funded by ESA | [ESA NAVISP](https://navisp.esa.int/news/article/final-presentation-navisp-el1-073-trusted-pnt-for-unmanned-aerial-systems) | Presented 2026-05-13 / 2026-12-26 | Checked. A funded concept, not evidence of a product on sale |
| S08. Verkada: automatic slip-and-fall archiving, single incident record, PDF with timestamps and audit logs | [Verkada sheet](https://docs.verkada.com/docs/slip-and-fall.pdf) | Undated / 2026-12-26 | Checked in full. Vendor claims. It lists only Verkada cameras and does not mention other brands or maintenance records |
| S09. Mobotics is signing up service partners for cleaning and delivery robots | [Mobotics](https://www.moboticsusa.com/blog/nationwide-service-partners) | 2026-02-23 / 2026-12-26 | Checked. Partner recruitment; no rates or volume |
| S10. Burroughs supports Pudu robots in North America; 500 technicians | [CleanLink](https://www.cleanlink.com/news/article/Pudu-Robotics-Partners-with-Burroughs---31535) | 2025-01-09 / 2026-12-26 | Checked. May have changed since |
| S11. Burroughs services Avidbots robots | [Avidbots](https://avidbots.com/news/avidbots-partners-with-burroughs-service-network-for-unmatched-onsite-support) | 2023-11-08 / 2026-12-26 | Read in review B only. Vendor announcement |
| S12. About 70% of faults resolved remotely | [Gausium](https://gausium.com/2026/08/10/commercial-cleaning-robot-service-support-guide/) | 2026-08-10 / 2026-12-26 | Checked. Vendor's own figure, no method given |
| S13. Gateway pays brokers 5% as standard and 20% at high volume, for the life of the account | [Gateway](https://gatewaycfs.com/company/factoring-brokers/) | 2024-06-29 / 2026-12-26 | Checked. Base of the percentage not stated |
| S14. PromiseKeeper tracks promises given and received; free, with adverts | [App Store](https://apps.apple.com/us/app/-/id6761784067) | Version dated 20 April, no year / 2026-12-26 | Checked. Says nothing about use |
| S15. Basler offers a free early-access vision simulator | [Press release](https://assets-ctf.baslerweb.com/dg51pdwahxgw/7pDL8aJ0v5EGvZc2syk3rO/d8da5361960b974e3ab88cd1e4405e7a/BAS_2606_Basler_Vision_Simulation_EN.docx) | 2026-06-09 / 2026-12-26 | Read in review B only. Vendor claim |
| S16. Pickit sells packaged 3D vision systems | [Pickit](https://www.pickit3d.com/en/products) | Undated / 2026-12-26 | Checked. No public price |

## Implications

1. **Start with robot data calls.** Ask the same people about collection and QA, since collection has the money and QA suits the team.
2. **Run the drone interviews without building.** Settle ownership and export limits first, because they could end the idea.
3. **Make the 12 incident-record calls.** Ask whether their camera or claims system already saves the evidence automatically.
4. **Run the evening self-test alongside.** It costs almost nothing.

Shortlisting, parking or rejecting any of these still needs an approved entry in [DECISIONS.md](../DECISIONS.md).

## Open questions

- What should the Fit scores be, once the founders fill them in?
- Would any robot-learning team buy from a new, small supplier, and for which task?
- Does anyone pay an outside company to check robot data?
- Would a drone maker buy a checker separately, or build it?
- Does Verkada's incident record work with other camera brands?
- Two job postings behind the QA case could not be opened, so that evidence is unconfirmed.
