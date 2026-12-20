# Working notes: vetting maritime PSC pre-inspection readiness triage

- **Date:** 2026-12-20
- **Report:** [Maritime PSC readiness triage does not survive vetting](../../reports/2026-12-20-vet-maritime-psc-readiness.md)
- **Idea source:** opportunity 16 in the [Gemini output](../2026-12-19-gemini-kev-opportunities-notes/gemini-output.md) (unverified)
- **Method:** desk research, one session. About 30 web searches and about 30 page reads through a summarising fetch tool. Three PDFs were converted to text locally and read directly: Tokyo MOU Annual Report 2025, ABS Port State Control Annual Report 2025, IMO Resolution A.1185(33). No ship manager, vendor or inspector was interviewed.

## Access failures (so the gaps are visible)

| Source | Result |
|---|---|
| parismou.org (annual report PDF, press releases, news nodes, data-sharing page) | HTTP 404 to the fetch tool on every URL tried. Paris MoU 2025 figures are therefore from secondary summaries (Safety4Sea, IIMS, ABS) |
| news.uscg.mil (2025 PSC annual report post) | HTTP 403. USCG figures are from the ABS report and a search snippet |
| offshoresource.com (UniSea acquires Kaiko) | Page body not returned; headline only |
| Novaspace maritime report | Paywalled; press summaries only |

## Search queries used (no personal information)

- Paris MoU annual report 2025 detention percentage inspections detentions top deficiency categories bans
- Tokyo MOU annual report 2025 detentions most frequent detainable deficiencies
- USCG Port State Control annual report 2025 detentions detention ratio
- AI port state control detention risk prediction software ship managers 2026
- Starlink maritime merchant vessels installed 2026 penetration (three variants, including Novaspace, Clarksons)
- DNV PSC Planner Veracity detention risk checklist
- RightShip PSC detention prediction Safety Score
- port state control detention cost per day P&I club / study / academic (two variants)
- ship management software AI assistant onboard offline defect reports PSC (Kaiko, Idwal, Navatom, ShipManager, BASSnet)
- AI copilot planned maintenance system (ShipManager, Wavesight, BASSnet, Hanseaticsoft, Sertica, Mastex)
- RISK4SEA POCRA checklist price per vessel
- Kaiko Systems vessels funding customers
- ship planned maintenance software price per vessel per month
- Paris MoU detentions 2020–2024 numbers, bans (two variants)
- THETIS Paris MoU bulk data, Equasis terms of use
- PSC records satisfactory but equipment failed operational test
- report defects before arrival port state control avoid detention
- large language model port state control deficiency text classification

## Raw data read directly

### Tokyo MOU Annual Report 2025 (PDF, 66 pages)

- Foreword: 35,546 inspections in 2025, "the highest number of inspections conducted in the history of the Tokyo MOU"; "the detention rate continued the decreasing trend in 2025, however, it has not yet returned to the same level as the pre-pandemic period"; concern about "the constant high number and high percentage of ISM related detentions".
- 2025: 1,255 ships detained, 73 flags, 3.53%. 90,168 deficiencies. 19,980 individual ships.
- Figure 13, detentions by year (read from chart layout): 2015 1,153; 2016 1,090; 2017 941; 2018 934; 2019 983; 2020 493; 2021 526; 2022 725; 2023 1,334; 2024 1,189; 2025 1,255.
- Figure 14, detention percentage (read from chart layout; year assignment is my reading of label positions): 2015 3.67; 2016 3.44; 2017 3.00; 2018 2.96; 2019 3.13; 2020 2.54; 2021 2.31; 2022 2.91; 2023 4.32; 2024 3.71; 2025 3.53.
- Inspections: 2023 30,887; 2024 32,054; 2025 35,546.
- Figure 7, deficiencies by main category 2025: fire safety 18,020 (19.98%); life-saving appliances 11,818 (13.11%); working and living conditions 9,108 (10.10%); safety of navigation 8,936 (9.91%); pollution prevention 8,762 (9.72%); load lines 6,651 (7.38%); stability/structure 3,263 (3.62%); ISM 1,334 (1.48%); others 22,276 (24.70%).
- Table 15, most frequent detainable deficiencies (2023 / 2024 / 2025):
  1. Fixed fire extinguishing installation 154 / 172 / 215
  2. ISM 236 / 172 / 200
  3. Lifeboats 166 / 136 / 152
  4. Ventilators, air pipes, casings 179 / 173 / 138
  5. Fire pumps and its pipes 108 / 110 / 118
  6. Fire detection and alarm system 108 / 74 / 114
  7. Remote means of control, machinery spaces 108 / 87 / 109
  8. Fire-dampers 126 / 93 / 106
  9. Maintenance of the ship and equipment (ISM) 177 / 134 / 104
  10. Oil filtering equipment 104 / 98 / 92
- My arithmetic on the 2025 top 10: total 1,348; eight equipment-condition items 1,044 (77%); two ISM items 304 (23%).

### ABS Port State Control Annual Report 2025 (PDF)

- ABS-related: 6,812 inspections, 3,070 (45%) with no deficiencies, 1,731 deficiencies, 565 detainable deficiencies, 150 detentions, 162 distinct deficiency codes.
- Detainable by area: fire safety 149, ISM 69, lifesaving appliances 59, emergency systems 44, safety of navigation 39.
- Top individual: ISM 51, fixed fire extinguishing 25, fire doors 19, lifeboats 17, fire-dampers 14, fire-drill performance 12, ventilators/air pipes 12, maintenance 12, crew familiarization with emergency systems 11, sewage treatment plant 11.
- Quote: an ISM detention finding "reflects wider weaknesses in defect reporting, maintenance control, corrective action follow-up".
- Photo captions: "Corroded fire pipe on navigation bridge"; "Emergency generator is unable to connect to the emergency switchboard at the time of the operational test".
- Paris MoU table: 2023 16,769 / 639 / 3.81%; 2024 16,508 / 665 / 4.03%; 2025 16,483 / 692 / 4.18%. Bans 19 in 2025.
- Tokyo table matches the primary report.
- USCG table: 2023 8,278 / 101 / 1.22%; 2024 8,710 / 82 / 0.94%; 2025 8,999 / 78 / 0.86%. Fire safety 17.78% of deficiencies.

### IMO Resolution A.1185(33), Procedures for Port State Control, 2023 (PDF)

- 1.7.4 Detention: action taken "when the condition of the ship or its crew does not correspond substantially with the relevant conventions".
- 1.7.5 Initial inspection: a visit "to check the validity of the relevant certificates and other documents, the overall condition of the ship, its equipment and its crew".
- 2.2.4: after the document check the PSCO "should check the overall condition of the ship, including its equipment, navigational bridge, forecastle, cargo holds/areas, engine-room".
- 2.4.2 clear grounds include documents "not maintained or are falsely maintained" and "evidence from the PSCO's general impressions or observations that serious deficiencies exist in the safety, pollution prevention or navigational equipment".
- 2.3.7: for accidental damage, "no detention order should be issued" if flag/RO were notified, the master or company told the port State before entering port, and remedial action is under way.

## Arithmetic on the "+70% in five years" claim (mine)

| Baseline | Paris + Tokyo detentions | 2025 (688–692 + 1,255 ≈ 1,945) vs baseline |
|---|---|---|
| 2019 (534 + 983 = 1,517) | pre-pandemic | +28% |
| 2020 (369 + 493 = 862) | pandemic trough | +126% |
| 2021 (528 + 526 = 1,054) | pandemic trough | +85% |
| 2022 (723 + 725 = 1,448) | recovery | +34% |
| 2023 (639 + 1,334 = 1,973) | peak | −1% |

- Paris 2020 and 2021 counts are from search snippets of Paris MoU press releases (not read).
- So a rise of roughly 70–130% only appears from a 2020 or 2021 base. Since 2023 the combined count is flat and USCG detentions fell from 101 to 78.

## Fleet-size arithmetic for labels (estimate, mine)

- RightShip: 77,400 inspections over 32,470 ships in 2025 = about 2.4 inspections per inspected ship; 3.6% detention.
- A 30-ship manager: 30 × 2.4 × 3.6% ≈ 2.6 detentions a year. A 300-ship manager: about 26.

## Vendors not read individually

DNV ShipManager, ABS Wavesight, Kongsberg, BASS, IDEA SBA, Mastex, Danaos, OrbitMI, Hanseaticsoft, SERTICA, Shipnet, Idwal, Tero Marine. One combined search for AI features over defect reports in these products returned nothing relevant; that is "not found", not "absent".
