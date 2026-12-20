# Working notes: vetting the room-violation evidence verdict

- **Date:** 2026-12-19
- **Feeds:** [vetting report](../../reports/2026-12-19-vet-room-violation-verdict.md)
- **Method:** web search plus direct page fetches. "Opened" means the page was fetched and read through a summarising fetch tool; "snippet" means seen only in a search summary. The Visa rules PDF was downloaded and read as text locally.
- **Not done:** no buyer calls, no vendor quotes, no hands-on sensor test.

## Queries run (all 2026-12-19)

1. FreshAir Sensor hotel smoking detection fee collection chargeback evidence pricing per room
2. Rest hotel smoking sensor false charges lawsuit class action 2026
3. Airbnb policy security cameras, recording devices, noise decibel monitors, smart home devices
4. Rest smoking detection revenue share / no upfront cost / chargeback win rate
5. NoiseAware Minut Roomonitor pricing 2026 smoke detection occupancy AirCover
6. Visa dispute rules lodging damage / smoking fee charge without consent
7. Mastercard Chargeback Guide "Charges for Loss, Theft, or Damages"
8. Wynd Sentry hotel pricing, 99% accuracy, chargeback
9. Hotel smoking sensor fees attorney general / legislation / FTC 2026 (extended search)
10. Airbnb AirCover smoking odor claim evidence, noise sensor data
11. Low-cost sensor smoke vs vape vs cooking vs steam vs hairspray classification studies
12. Vrbo surveillance device policy
13. NoiseAware rebrands as Rest
14. Hotel technology purchasing: owner / brand / management company, sales cycle
15. Smoking incident cost study US$1,157 / US$145
16. Visa Core Rules loss, theft or damage delayed charge
17. GDPR hotel room sensors, DPA rulings
18. HALO Smart Sensor price; Alertify price
19. FreshAir polymer sensor, "court" evidence
20. Rest "84x" revenue claim
21. Short-term rental party statistics, Airbnb party ban
22. Smoking sensor key-card / lock / PMS / autobilling integration
23. Number of US hotels using smoking sensors; brand-approved vendors
24. FTC Rule on Unfair or Deceptive Fees and contingent fees

## Raw findings

### Incumbents

- **FreshAir Sensor** — [freshairsensor.com](https://www.freshairsensor.com/) (opened).
  - "Molecular" sensors on a tamper-proof outlet plate; markets hotels, casinos, multi-family housing.
  - Claims "scientific proof of smoking", "eliminate chargebacks with scientific evidence", "court-proven", "100% scientific certainty". No test data.
  - Integrations listed: PMS, ticketing, autobilling, messaging and **lock systems** (Oracle Opera, Amadeus, Agilysys, Actabl/Alice, Dormakaba, Assa Abloy and others).
  - No pricing. No privacy statement on the home page.
  - Treasure Bay Casino case ([ISHN, 2023-10-18](https://www.ishn.com/articles/113905-treasure-bay-casino-and-hotel-increases-profit-improves-guest-satisfaction-with-smoking-detection-system), opened): "Without evidence, we lost chargebacks all the time." "As a result of this system, we have won all of our chargebacks." Paid for itself "for the next two years". Vendor-placed case study.
  - [CSE Magazine product page, 2023-11-15](https://www.csemag.com/products/freshair-smoking-sensors/) (opened): Hyatt Place Miami Airport GM quote; **says nothing about card companies accepting charts**. That claim appears only in a FacilitiesNet case-study search snippet.
  - "Court" claims: search found out-of-court settlements described by the vendor's customers; no court ruling found (snippet).
- **Rest (formerly NoiseAware)** — [restsensor.com](https://www.restsensor.com/) (opened); [Hospitality Net supplier page](https://www.hospitalitynet.org/supplier/17024210/rest) (opened).
  - Dallas. Wi-Fi air-quality sensors, dashboard with time-stamped events, "hotel-led process". Says it "does not record audio, capture video, or track personal activity"; "no cameras or microphones".
  - On Oracle Cloud Marketplace, integrates with OPERA Cloud via OHIP (2024-02-07 item on Hospitality Net).
  - NoiseAware rebranded as Rest in early 2024; claims 2M room nights at rebrand, "11M+ stays" on LinkedIn (snippets: Dallas Innovates, ShortTermRentalz, LinkedIn).
  - A blog ([bhumish.github.io, 2025-07-28](https://bhumish.github.io/posts/hotel-privacy-sensor), opened) says the devices use PM2.5 laser particle sensing plus ML. Not a teardown.
  - Statement to press: Rest "does not issue charges to hotel guests or make enforcement decisions" and "strongly encourage[s]" discretion ([The Points Guy, 2026-02-15](https://thepointsguy.com/hotel/incorrect-hotel-room-smoking-fees-rest-sensor), opened).
  - "84x" fee revenue and "US$1,200 per room" claims: seen only in a search summary; could not be located on any opened page. Unverified.
- **Wynd Sentry** — Checkbook (opened) reports Wynd claims ">99% accuracy" and US$2,500–5,000 extra revenue per room per year. Public price US$180 per sensor per year, one-year minimum (snippet, strhub / yespress).
- **Minut** — [pricing](https://www.minut.com/pricing) (opened); [budget hotels](https://minut.com/solutions/budget-hotels) (opened); [enterprise hotels](https://www.minut.com/enterprise/hotels) (opened); [GDPR blog, 2020-06-09](https://www.minut.com/blog/how-minut-works-with-gdpr) (opened).
  - Short stays: US$5 / 10 / 15 per home per month; sensor is a separate one-time cost (price not shown). Hotels: per building, quote only.
  - One sensor does noise (dB), Bluetooth-based crowd detection, cigarette and marijuana smoke "elevated risk", temperature, humidity. "No cameras, nothing recorded."
  - Hotel page headline: "Timestamped evidence to back every fee"; "Reports for fair, documented fees". Logos: MGM Resorts, Airbnb, Kasa, Greystar. Opera, Mews, Cloudbeds, Apaleo integrations "coming soon". REST API and MCP server.
  - GDPR blog: "the large majority of it is never stored nor leaves the device"; one reading per minute stored; "no audio recordings ever leave (or are stored) on the device".
  - An "87% vs 43%" accuracy claim appeared in a search summary but not on the opened page. Unverified.
- **Alertify** — named with FreshAir, Rest and WYND in Hospitality Upgrade; US$180 per year including device (snippet, Safewise, promotional).
- **NoiseAware (STR product still listed)** — Starter plan US$15 per month for 1–9 properties (snippet, noiseaware.com).
- **HALO Smart Sensor** — retail US$713.99 (3C) to US$1,483 (3C-PC) per unit (snippet, Staples / CDW). School and commercial pricing; too expensive per hotel room.
- **Roomonitor** — noise plus occupancy; Minut's blog says it added cigarette detection (snippet, competitor source).
- **Trade overview** — [Hospitality Upgrade, 2024-06-21](https://hospitalityupgrade.com/techtalk/definitely-doug-6-21-24-whats-that-smell) (opened):
  - Two approaches: particulate/VOC pattern analytics ("sometimes AI-enhanced and self-adapting"; prone to false positives from cooking, aerosols, incense, wildfire smoke) and chemical detection of specific molecules.
  - Business models: device plus SaaS, or **revenue share** on collected fees.
  - Vendor estimates: smoking in 0.6–1% of occupied room nights (up to 2%); housekeeping catches about 1 in 8.
  - FreshAir-supplied study: US$1,157 total cost per incident; US$145 average fee collected; luxury US$1,570 cost and US$594 fee.
  - "It can be very difficult to prove that a particular guest was responsible"; hotels should ask whether reports have been tested in court; some hotels report fewer challenges after installing.
  - "The only way to really know which is lowest would be to do side-by-side tests" (on false positives).

### Disputes and press

- [Checkbook, 2026-06-01](https://www.checkbook.org/national/consumers-notebook/articles/Hotels-In-Room-Smoking-Sensors-Falsely-Charge-Some-Guests-Hundreds-in-Fees-7990) (opened): fees US$250 to US$566.90; Venetian, Pell Hotel, M Social; complaints also at Marriott, Sheraton, Hilton, Hyatt properties. No data on adoption, dispute rate or false-positive rate. No regulator action mentioned. Does not mention FreshAir.
- [The Points Guy, 2026-02-15](https://thepointsguy.com/hotel/incorrect-hotel-room-smoking-fees-rest-sensor) (opened): in nearly all reviewed cases that reached a card dispute, the hotel sent the air-quality report and **the consumer lost**. Refunds came from escalation to management or the journalist. A new GM said sensors should be used with other indicators, not as stand-alone proof.
- [WHDH, 2025-08-26](https://whdh.com/7-investigates/7-investigates-hotel-guests-billed-500-for-smoking-they-say-never-happened/) (opened): US$500 and US$1,000 fees; refunds after a viral video; one bank accepted the dispute; the Boston Seaport hotel "is no longer using the sensors". Curator Hotel & Resort Collection: "We didn't see it as a revenue driver."
- [Your Mileage May Vary, 2025-10-23](https://yourmileagemayvary.com/2025/10/23/hotel-smoking-sensor-fees/) (opened): M Social case; first graph probably from the wrong room (author's guess); manager declined to check lock records.
- No class action or AG action found (searches 2 and 9). Absence of evidence only.
- One industry speaker: "Over half the time the guest will contest it and there will be a chargeback" (snippet; source page not opened; anecdote).

### Card rules

- **Visa Core Rules and Visa Product and Service Rules, 24 October 2026**, section 5.8.8.3, Table 5-18 ([PDF](https://usa.visa.com/dam/VCOM/download/about-visa/visa-rules-public.pdf), downloaded and read as text; rule ID 0007398):
  - Lodging merchants are eligible for "Delayed Charges for Loss, Theft or Damages".
  - The charge must "be the actual cost for replacement/repair of damage to the Merchant's property or for an insurance deductible, whichever is less".
  - Within 10 business days of check-out and before processing, the merchant must give the cardholder documentation that "explains the charge and connects the charge to the Cardholder's use of the merchandise or services".
  - Outside Chile, the merchant may process without express consent, but the cardholder can send an alternative written estimate within 10 business days, may dispute if no agreement, and "the Merchant must wait 20 business days".
  - Must be processed within 90 calendar days of check-out.
  - My reading (opinion): the test is notice, link to the stay and actual cost. Nothing asks for signed or tamper-evident records. A flat US$500 fee posted at checkout fits awkwardly with "actual cost"; hotels may instead post it on the folio under the signed registration-card terms. Not confirmed with an acquirer.
- **Mastercard**: primary PDFs returned 403. Secondary sources:
  - [Chargebacks911, 2021-04-29](https://chargebacks911.com/chargeback-reason-codes/mastercard/4834-charges-for-loss-theft-or-damages/) (opened): reason 4834; damage charges must be a separate transaction, itemised, and authorised by the cardholder.
  - [Teya policies page, © 2026](https://www.teya.com/legal/hotels-and-accommodation-policies) (opened): for Mastercard and Amex "an authorization from the cardholder must be obtained, either by signature or a PIN".
  - [Chargeflow, 2026-10-20](https://www.chargeflow.io/blog/hotel-damage-incidental-chargebacks) (opened): cites Mastercard Chargeback Guide, Merchant Edition 13 May 2025; "a photo alone does not prove who caused damage". Vendor blog.

### Platform rules

- [Airbnb help article 3061](https://www.airbnb.com/help/article/3061) (opened; rules effective 2024-04-30):
  - No "security cameras or recording devices that monitor indoor spaces"; a recording device is "any device that records or transmits video, images, or audio".
  - Noise decibel monitors "assess sound levels and their duration but do not record audio"; allowed indoors if disclosed; not in bedrooms, bathrooms or sleeping areas.
  - Smart home devices allowed; disclosure encouraged.
  - Nothing about smoke, air-quality or occupancy sensors.
- Vrbo / Expedia surveillance policy (snippet): no cameras or audio recorders inside; noise monitors allowed if disclosed on the listing.
- [Airbnb newsroom, 2023-08-31](https://news.airbnb.com/an-update-on-our-work-to-crack-down-on-parties-and-disruptive-behavior) (opened): 0.039% of 2022 reservations had a party allegation; about 0.02% led to damage reimbursement of US$1,000 or more; free Minut sensor in 60+ countries. A later Airbnb post gives about 0.06% of 2025 US reservations with a party report (snippet).
- AirCover claims: host forums and third-party guides say smoking claims based on odour alone are hard to win and Airbnb wants proof the guest caused damage (snippets). **Nothing found on sensor data winning or losing AirCover claims.**
- Average party damage US$1,560 from a Lodgify survey of 170+ hosts (snippet on an aggregator page; unverified).

### Privacy and legal

- [Connecticut Public, 2026-09-02](https://www.ctpublic.org/2026-09-02/concord-housing-authority-lawsuit-aclu-surveillance-minut-monitoring-renters-tenants) (opened): ACLU class action against the Concord (NH) housing authority over about 300 Minut sensors (about US$46,060): smoke, noise every 60 s, count of Bluetooth devices. Claims under the NH constitution (informational privacy, warrantless search). Public housing, so a state actor; not directly a hotel precedent.
- GDPR: no DPA ruling found on dB or smoke sensors in guest rooms. CMS tracker says about two thirds of hospitality fines concern video (snippet).
- FTC fee rule (effective 2025-05-12) covers mandatory fees in advertised lodging prices; nothing found on conduct-triggered fees (snippet; inference).

### Model versus rules

- No independent accuracy test of any hotel smoking sensor found.
- Academic and patent results (snippets): household-level smoking detection with low-cost sensors (XGBoost, AUC 0.96 external); lab e-nose cigarette vs vape 96.55%; vehicle-cabin patent about 90%. None tests vape vs hairspray vs steam vs cooking in real rooms.
- Source report itself: no decision model takes raw sensor time series [D14]; fixed labelled tasks favour small classifiers [D34]; Kev-0.8B "near chance" as a general judge [D25].

### Buying

- Hospitality Upgrade: buyers are hotels already charging or considering smoking fees; multi-property operators want one dashboard.
- General hotel-tech sources (snippets): brands gatekeep PMS and CRS; other systems are at the owner's or management company's discretion; GMs decide current needs, asset managers fund ROI projects. No sales-cycle length found.
- Quoted buyer titles in case studies: hotel GM (Hyatt Place Miami Airport), hotel and player services manager (Treasure Bay).

## Rough sizing (estimate, mine)

- 200 rooms × 70% occupancy × 365 ≈ 51,000 room nights. At 0.6–1% incidence (vendor estimate): about 300–500 incidents a year. At US$250–500 per fee, the fee pool is roughly US$75K–250K a year per hotel if every incident were charged and collected. This is the incumbents' revenue pitch, not a gap.
- Price anchors: US$60–180 per room or unit per year (Minut, Wynd, Alertify, NoiseAware public prices).

## Failed or blocked

- Mastercard Chargeback Guide PDFs (mastercard.com, mastercard.de): HTTP 403.
- san.com article: redirected to the home page.
