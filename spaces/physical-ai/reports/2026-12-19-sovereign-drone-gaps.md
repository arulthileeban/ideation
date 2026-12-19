# Allied drone programmes have localised assembly, not supply; civil counter-UAS, thermal modules and China-free cells look most open to a small entrant

- **Space:** physical-ai
- **Date:** 2026-12-19
- **Type:** market scan
- **Status:** draft

**This is imported desk research. The user added the original document on 2026-12-19. Its author and research dates are not recorded. It is kept unchanged in [sources](../sources/2026-12-19-sovereign-drone-gaps-notes/original-report.md). Nothing was rechecked on import. Many figures come from Ukrainian officials, company claims or aggregators, and several key claims have no link in the original. The gap ranking is the original author's opinion. There was no customer contact. Shortlist, park and reject calls belong to the repo owner.**

**Scope note:** The user filed this under Physical AI. Navigation and thermal sensing fit the space's [stated scope](../README.md#scope). Defence supply-chain layers such as cells, magnets and energetics do not. This report implies no scope change.

## Summary

- **Answer:** Allied "sovereign" drone programmes have localised final assembly. Magnets, motors, cells and thermal cores still come mostly from China; compute and satellite links come from the US [D04, D05, D06, D12, D15]. The original ranks the open middle layers as best for a small entrant. It calls airframes, FPV assembly, strike autonomy and energetics crowded or capital-heavy [D20].
- **Top five entry gaps (opinion; the original's Part 4 ranking):**
  1. Counter-UAS for civil and critical infrastructure: detection, sensor-fusion software, integration and managed service [D09, D10, D11].
  2. Non-Chinese thermal camera modules and IR optics [D04].
  3. China-free drone battery cells and packs [D06, D07, D08].
  4. GNSS-denied navigation modules and anti-jam (CRPA) antennas [D13, D14].
  5. Multi-bearer datalinks that fail over between satellite, mesh and cellular [D15, D16].
- **Demand:** NATO's 5%-of-GDP pledge, the fully subscribed EU SAFE loans and "no Chinese parts" rules in US, Taiwanese and Korean drone procurement create pull [D01, D02, D06, D07, D08]. The original attributes the push as much to Russia and Ukraine's battlefield lessons as to US burden-shifting.
- **Main risks:** A durable Ukraine ceasefire would cut volume demand and release cheap Ukrainian products into export markets [D18]. Non-Chinese parts cost 30–100%+ more, while buyers pay at most about 30% extra, so mandates rather than price protect an entrant [D17]. Product lifecycles run in months.
- **Order conflict:** The original's TL;DR lists a different order (thermal, cells, motors, counter-UAS, navigation). This report uses the explicit Part 4 ranking.

## Question

Allied countries are pushing to build sovereign drone industries. Where do they still depend on others, and which of those gaps could a new or small private entrant help close?

## Findings

### Entry gaps ranked for a new or small entrant (opinion)

From the original's Part 4 [D20]. Supporting claims are linked where the original gives a source.

| Rank | Gap | Why it is attractive | Main barrier |
|---|---|---|---|
| 1 | Counter-UAS for civil and critical infrastructure | Repeated airport disruptions show demand; peacetime and dual-use; airports and utilities buy directly [D09, D10, D11] | Only state actors may jam or use kinetic effectors; integration with authorities |
| 2 | Thermal camera modules and IR optics | Europe makes about 0.6M sensors a year against Ukraine's estimated 4M need [D04] | Detector supply until 2027+; germanium |
| 3 | China-free battery packs and cells | US, Taiwan and Korea procurement rules exclude Chinese cells or packs [D06, D07, D08] | Cell supply; 40–50% materials premium [D06] |
| 4 | GNSS-denied navigation and anti-jam antennas | Jamming affects civil aviation as well as the front [D13]; no clear European CRPA supplier found, on thin evidence [D14] | Export controls on anti-jam tech; growing funded competition |
| 5 | Resilient multi-bearer datalinks | Starlink access rules changed twice in 2026; IRIS² launches no earlier than 2029 [D15, D16] | Spectrum rules; incumbent radio makers |
| 6 | Test, evaluation, certification and supply-chain verification | Buyers need proof of NDAA, "non-red" or ITAR-free content; low capex | Credibility and security clearances |
| 7 | Production engineering and traceable contract manufacturing | Scale depends on suppliers, not assembly lines [D19] | Thin margins; customer concentration |
| 8 | Motors, including magnet-light designs | Deepest material dependency [D05]; China's Announcement No. 49 covers high-power motors [D03] | Magnet supply; Shenzhen price competition |
| 9 | Training and simulation | Large operator pipelines (Korea, NATO) | Fragmented, often in-house buyers |
| Avoid | Airframes, FPV assembly, strike autonomy, energetics, small turbojets | — | Crowded, or capital- and regulation-heavy |

### Context

- **Scale:** Ukraine targets more than 7M drones in 2026, and Russia builds about 10,000 strike drones and decoys a month, per Ukrainian military intelligence [D21]. Both sides draw on the same Chinese component base.
- **Export controls:** China's Announcement No. 49 (effective 18 November 2026) licenses high-power motors and ESCs, autopilots, onboard radios, long-range drones and small engines. Typical small FPV motors fall below its thresholds [D03].
- **Compute:** Western drone autonomy runs largely on Nvidia Jetson. EU funding favours ITAR-free content, but European alternatives are still fabless or TSMC-dependent [D12].
- **Location:** EU/UK incorporation fits SAFE, EDF and EDIP. US incorporation fits Drone Dominance but meets ITAR friction and EU content caps [D02]. Allied Asia is a natural non-Chinese component supplier.
- **Capital (original's rule of thumb):** under €5m points to services, software and integration; €20–50m opens modules and packs; €100m+ is needed for fabs, magnets or energetics.

## Evidence

All claims below are taken from the [original document](../sources/2026-12-19-sovereign-drone-gaps-notes/original-report.md). None was rechecked on import (2026-12-19). "No link in original" means the original names a source in the text but gives no URL.

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| D01 — NATO allies agreed at the June 2025 Hague summit to invest 5% of GDP by 2035 (3.5% core defence, 1.5% defence-related) | No link in original | Not rechecked | Public commitment; link needed |
| D02 — EU SAFE is fully subscribed: 21 member states, over €141bn after the €12.7bn second-call allocation on 17 December 2026; non-EU components capped at 35% | No link in original | Not rechecked | Official figures as reported; link needed |
| D03 — China's Announcement No. 49 (issued 19 October, effective 18 November 2026) covers 13 categories, including high-power brushless motors (≥3 kW) and ESCs, autopilots, onboard radios, drones with ≥300 km range and engines above 16 kW | No link in original | Not rechecked | Regulation as summarised; thresholds should be checked against the text |
| D04 — Europe makes about 600,000 thermal sensors a year against Ukraine's estimated 4M need; another founder puts European output below 500,000 | Taganskyi via AP; Odd Systems' Azhnyuk; no link in original | Not rechecked | Industry statements; need estimate unverified |
| D05 — China controls about 90% of rare-earth supply and about 98% of finished-magnet manufacturing; Motor-G (~100,000 motors a month) draws all its magnets from Chinese supply | Goldman Sachs analysis; company statement; no link in original | Not rechecked | Analyst estimate; company claim |
| D06 — Non-Chinese critical battery materials cost about 40–50% more; Taiwan requires non-Chinese battery modules in public tenders from 2027 and Taiwan-made cells by 2028 | [DSET](https://dset.tw/en/research/492-2/) | Undated in original; not rechecked | Think-tank research |
| D07 — The US Supply Chain Framework v2 (23 July 2026) bars Chinese battery packs, with some exemptions to 1 January 2028 | [Transparency Market Research](https://www.transparencymarketresearch.com/uav-battery-market.html); [drone-warfare.com](https://drone-warfare.com/research/drone-dominance-program/); [GovConDash](https://govcondash.ai/blog/35_drone-dominance-program-industry-insight) | Undated in original; not rechecked | Market-research and aggregator summaries of a government rule; primary text needed |
| D08 — More than 70% of Korea's ~600 drone firms use Chinese parts and about 21% of drone batteries are made domestically, despite a no-Chinese-components rule | [Taiwan Drones](https://www.taiwandrones.com/news/taiwan-drone-demand-beyond-ukraine-us-india-japan-korea); [Seoul Economic Daily](https://en.sedaily.com/politics/2026/11/14/chinese-parts-slow-koreas-push-to-train-500000-drone) | Seoul Economic Daily 2026-11-14 (in URL); not rechecked | News reporting |
| D09 — Drone sightings disrupted Copenhagen (22 September 2025), Munich (2–3 October 2025) and Brussels, Liège and Luxembourg (September 2026); at Leipzig/Halle (August 2026) an explosive-laden drone reached the apron, reportedly missed by the airport's anti-drone system | [Drosonic OSINT](https://osint.drosonic.com/assessments/airport-drone-detection-gap.html); [CIJ.World](https://cij.world/drone-incursions-force-europe-to-rethink-the-security-of-critical-infrastructure/) | Undated in original; not rechecked | OSINT and news; Copenhagen presence later unproven by police |
| D10 — NATO's Secretary General said in July 2026 that "over 40 billion dollars will be invested in counter-drone capabilities over the next five years" | No link in original | Not rechecked | Official statement as quoted; link needed |
| D11 — European Defence Fund counter-UAS calls carried €90m and €80m as of August 2026 | [Defence Finance Monitor](https://platform.defencefinancemonitor.com/briefings/counter-uas-europe) | 2026 (in title); not rechecked | Industry briefing |
| D12 — Western drone autonomy runs largely on Nvidia Jetson (Auterion, Skydio X10, a BAE Bofors ALMA demo); European alternatives are fabless or TSMC-dependent | No link in original | Not rechecked | Examples, not a market share; link needed |
| D13 — Lithuania's regulator RRT reported more than 1,000 aircraft a month affected by signal interference in H1 2025 | No link in original | Not rechecked | Regulator figure as quoted; link needed |
| D14 — Russia's Geran drones carry 32-element CRPAs mainly from China's Harxon; no solid 2026 data on European CRPA suppliers was found | No link in original | Not rechecked | Original flags this as thinly evidenced |
| D15 — Starlink imposed a terminal whitelist in February 2026 and a speed cap from 14 October 2026; who imposed the cap is disputed | CSIS, as cited; no link in original | Not rechecked | Disputed account |
| D16 — IRIS² (€15.6bn, ~348 satellites) will not see first launches until 2029 | No link in original | Not rechecked | Programme plan; first launch, not service |
| D17 — Non-Chinese parts cost 30–100%+ more; customers pay at most about a 30% premium | [CommonWealth Magazine](https://english.cw.com.tw/article/article.action?id=4971) | 2026-08-31 (in title); not rechecked | Single researcher's estimate |
| D18 — Russia and Ukraine agreed holiday ceasefires for late December 2026 to January 2027; Zelensky is pushing to extend them | [Türkiye Today](https://www.turkiyetoday.com/world/russia-ukraine-agree-to-3-holiday-ceasefires-covering-christmas-and-new-year-3234552); [Interfax-Ukraine](https://en.interfax.com.ua/news/general/1254786.html) | Undated in original; not rechecked | News reporting |
| D19 — Component shortages slowed deliveries from US Drone Dominance Gauntlet I winners | [drone-warfare.com](https://drone-warfare.com/research/drone-dominance-program/), citing Inside Unmanned Systems (August 2026) | Undated in original; not rechecked | Aggregator citing trade press |
| D20 — Ranking of nine entry gaps and the "avoid" list | Original document, Part 4 | — | Opinion of the original's author |
| D21 — Ukraine's MoD targets more than 7M drones in 2026; Russia builds about 10,000 strike drones and decoys a month | Ukrainian MoD; HUR via NV (20 October 2026); no link in original | Not rechecked | Official claims from one side of the war; directional |

## Implications

_Opinion._

- This is a new direction for the space. It is a supply-chain and defence-procurement question rather than a robotics-deployment one. Gaps 1, 2 and 4 (counter-UAS sensing, thermal modules, GNSS-denied navigation) sit closest to the Physical AI scope because they are perception problems. Gaps 3 and 5 sit outside it.
- The original's own screening questions decide which gap fits: where the team is incorporated, what it can build, how much capital it can deploy, its stance on lethal end uses, and whether the business survives a 2027 ceasefire. All are unknown here.
- Before any idea record, the unlinked load-bearing claims (D01–D05, D10, D12–D16, D21) need primary sources.

## Open questions

- Should defence and dual-use drone supply chains formally join the Physical AI scope? That is the user's call and would need a DECISIONS.md entry.
- Which of the top five survive a durable Ukraine ceasefire? The original suggests civil counter-UAS, sensors and navigation.
- Who are reachable buyers for civil counter-UAS (airport operators, utilities, port authorities), and what do they buy today?
- Coverage is thin for Turkey, the Gulf, Australia, Canada, France, Italy and Spain.
