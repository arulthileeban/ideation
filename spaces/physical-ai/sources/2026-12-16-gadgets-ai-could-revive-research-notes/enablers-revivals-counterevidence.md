# When does modern AI (2022–2026) revive an "ahead of its time" gadget, and when is AI not the missing piece?

Research notes. Status as of 2026-12-16. Window 1996–2026. Each finding gives the source's publication date (or says it is unknown) and is tagged **[fact]**, **[estimate]**, **[claim]** (a vendor's or company's own claim) or **[opinion]**. Searches used: 25 (budget shared with five other researchers). Secondary summaries that could not be checked against a primary source are flagged.

---

## 1. Which AI capabilities changed between 2022 and 2026 in ways that matter for physical gadgets?

### Takeaway
Three things moved a long way between 2022 and 2026, with numbers to show it. Language-model inference got about 280× cheaper at a fixed quality level (Nov 2022 → Oct 2024). Robot manipulation went from about 32% to about 62% success on unseen objects and settings (RT-1 → RT-2, 2023), then to about 94% subtask success in unseen homes (π0.5, 2025) and a 96% pick-and-pack factory pilot (Gemini Robotics 2.5, Nov 2026). Small on-glass and on-robot models also arrived: a 1B-parameter LLM on a glasses chip, and a 7B VLM on robot-embedded GPUs. Speech recognition improved by a smaller, measurable step. I found no quantitative data on real-time translation quality.

### Cited Findings
**Inference cost**
- [fact] The cost of querying a model at GPT-3.5 level (64.8% on MMLU) fell from $20 per million tokens in November 2022 to $0.07 by October 2024, using Gemini-1.5-Flash-8B. That is a drop of more than 280×. The main driver was more capable small models. — [Stanford HAI, AI Index 2025: State of AI in 10 Charts (Apr 2025)](https://hai.stanford.edu/news/ai-index-2025-state-of-ai-in-10-charts); also [Tom's Hardware coverage (Apr 2025)](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-costs-drop-280-fold-but-harmful-incidents-rise-56-percent-in-last-year-stanford-2025-ai-report-highlights-china-us-competition)
- [fact/estimate] The AI Index 2025 reports that LLM inference prices fell between 9× and 900× per year depending on the task. It also reports ML hardware costs falling about 30% a year and energy efficiency improving about 40% a year. — [Stanford HAI, 2025 AI Index Report (Apr 2025)](https://hai.stanford.edu/ai-index/2025-ai-index-report/research-and-development)

**On-device inference (wearables and phones)**
- [claim] Qualcomm Snapdragon AR1+ Gen 1 (announced at AWE in June 2025) runs small language models on the glasses themselves, with no phone, using its 3rd-gen Hexagon NPU. The demo ran Llama 1B. Qualcomm claims it is 7% more energy-efficient and 26% smaller than AR1 Gen 1 (Engadget says 28%). Qualcomm published **no TOPS or wattage figures**. Meta's then-current glasses still used AR1 Gen 1. — [Qualcomm product page](https://www.qualcomm.com/products/mobile/snapdragon/xr-vr-ar/snapdragon-ar1-plus-gen-1-platform); [Engadget (Jun 2025)](https://www.engadget.com/wearables/qualcomm-says-its-new-ar1-gen-1-chip-can-handle-ai-directly-on-smart-glasses-163002410.html); [9to5Google (10 Jun 2025)](https://9to5google.com/2025/06/10/snapdragon-ar1-gen-1/)
- [fact, vendor-reported] Apple Neural Engine ratings: 0.6 TOPS in the A11 (2017, which shipped with iPhone X and Face ID), 35 TOPS in the A17 Pro (2023), and 38 TOPS in the M4 (May 2024; the M3 is rated 18 TOPS). Caveat: Apple's figures appear to have switched from FP16 to INT8 counting around the A17 Pro, which overstates the jump. — [Wikipedia, Neural Engine (accessed 2026-12-16)](https://en.wikipedia.org/wiki/Neural_Engine); [Apple Newsroom, M4 (May 2024)](https://www.apple.com/kw/newsroom/2024/05/apple-introduces-m4-chip/)
- [claim] Gemini Robotics On-Device runs a VLA model entirely on the robot and shows "strong generalization performance". — [Google DeepMind (24 Jun 2025)](https://deepmind.google/blog/gemini-robotics-on-device-brings-ai-to-local-robotic-devices/)

**Speech recognition**
- [claim] OpenAI's gpt-4o-transcribe "consistently outperform[s]" Whisper v2 and v3 across all languages on FLEURS (100+ languages). The retrieved text did not include the WER figures. — [OpenAI, next-generation audio models (Mar 2025)](https://openai.com/blog/introducing-our-next-generation-audio-models)
- [anecdotal] One community reproduction on the FLEURS en_us split got 2.93% WER (gpt-4o-transcribe) against 4.00% (Whisper). The same poster found Whisper-1 did better on multi-speaker meetings and noisy audio. — [OpenAI Community forum (Mar 2025)](https://community.openai.com/t/reproducing-gpt-4o-transcribe-fleurs-results/1151187)

**Robot foundation models (VLA): success rates**
- [fact, lab eval] RT-2 (Google DeepMind, arXiv 28 Jul 2023) reached 62% average success on unseen objects, backgrounds and environments, against 32% for RT-1. By category, RT-2-PaLI-X-55B against RT-1: unseen objects 70/62 vs 31/43; backgrounds 96/48 vs 71/9; environments 63/35 vs 26/14 (easy/hard). On emergent skills it scored 60% against 17%. On seen tasks it was flat (91–93 vs 92). The results come from about 6,000 evaluation trials. — [RT-2 paper, arXiv 2307.15818 (Jul 2023)](https://arxiv.org/html/2307.15818)
- [claim, lab eval] π0.5 (Physical Intelligence, arXiv 22 Apr 2025) was tested in three unseen homes in San Francisco (drawers, laundry, dishes). It reached about 94% success and 94% language-following, versus 83% in-distribution. Success is **averaged over subtasks, not whole episodes**, and the in-distribution numbers differ between the blog and the paper (83% vs 86%). — [Physical Intelligence blog (Apr 2025)](https://www.pi.website/blog/pi05); [arXiv 2504.16054 (22 Apr 2025)](https://arxiv.org/abs/2504.16054)
- [claim] Gemini Robotics (12 Mar 2025, built on Gemini 2.0) "more than doubles performance on a comprehensive generalization benchmark" against other state-of-the-art VLAs. — [Google DeepMind (Mar 2025)](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/); [tech report arXiv 2503.20020](https://arxiv.org/html/2503.20020v1)
- [claim] Gemini Robotics 1.5 (Sep 2025) generalization scores: in-distribution 0.83, instruction 0.76, action 0.54, visual 0.81, task 0.70. — [DeepMind model page](https://deepmind.google/models/gemini-robotics/gemini-robotics/)
- [claim, newest as of this date] Gemini Robotics 2.5 (10 Nov 2026) was evaluated on more than 200 tasks. Success rates are 30–100% higher than prior baselines and tasks finish 20–30% faster. Examples, Gemini Robotics 2 → 2.5: close toolbox lid 0% → 93%; fold pants 0% → 40%; hang cardigan 0% → 62%; pack rice cooker 0% → 40%; sweep trash 0% → 52%. In a Mercedes-Benz production-line proof of concept (Kecskemét and Sindelfingen), an Apptronik Apollo 2 picked and packed automotive parts with **96% success**. — [Google DeepMind (10 Nov 2026)](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/)
- [claim] Figure Helix (20 Feb 2025): a 7B VLM ("System 2") runs at 7–9 Hz and an 80M-parameter policy ("System 1") runs at 200 Hz, with a 35-DoF action space, on dual low-power embedded GPUs on the robot. It was trained on about 500 hours of teleoperation. Figure says it generalizes zero-shot to "thousands of novel test objects". **Figure gave no success rates.** — [Figure AI (Feb 2025)](https://www.figure.ai/news/helix)

### Inferences
- [opinion] For gadgets, the 2022–2026 change that matters most is not raw model IQ. It is that "good-enough" understanding (scene description, OCR, conversation) became cheap enough to give away inside a hardware price. Spread over a device's life, $0.07 per million tokens is close to zero for text. That removes the subscription pressure that hurt Humane ($24/month) and Aibo (a required subscription).
- [opinion] Robotics moved from "works in the lab on seen objects" (RT-1, 2022) to "works most of the time in unseen homes on simple tasks" (π0.5, 2025) and "96% in one factory pilot" (2026). Even so, 40–62% on deformable-object tasks (folding, hanging clothes) in Nov 2026 is far from consumer-grade reliability. Home manipulation gadgets that need >95% per-episode reliability are probably not ready yet. Gadgets that tolerate failure (toys, companions, assistive aids with a human in the loop) are closer.
- [inference] Face ID (2017) is an early example of "AI + sensor" together. It shipped in the same phone as Apple's first Neural Engine (A11). The depth hardware alone (Kinect) had not made a mass-market product.
- [opinion] On-device capability for glasses is now about a 1B-parameter model. That supports wake word, simple commands and some vision, but rich multimodal answers still go to the phone or cloud. Cloud dependency therefore remains a design risk (see Q4).

### Gaps
- I found no vendor TOPS or milliwatt figures for Qualcomm AR1 / AR1+ Gen 1, so I cannot give TOPS-per-watt for wearables.
- No quantitative real-time speech-translation quality (BLEU/COMET, latency) for 2022 vs 2026 consumer devices was retrieved (e.g. Meta SeamlessStreaming, Google or Apple live translation). This is a real gap for translation-gadget candidates.
- No vision-language benchmark figures (OCR or scene-description accuracy) were retrieved. Search budget was spent elsewhere.
- NVIDIA GR00T N1/N1.5 and π0 success rates were not retrieved. The Figure Helix success rate is not published.
- No inference-cost trend specific to multimodal or real-time audio APIs was retrieved. The 280× figure is for text LLM queries at fixed MMLU quality.

---

## 2. Which non-AI cost curves moved in the same period, and which did not?

### Takeaway
LiDAR and depth sensing fell dramatically: from roughly $75–80k (around 2016) to under $200 per automotive unit (2025). Li-ion pack prices kept falling: $108/kWh in 2025, down 8% year on year. Humanoid bill-of-materials (BOM) estimates fell, from $50–250k to $30–150k per Goldman's 2024 framing, and to about $35k for a China-built unit in 2025 per BofA. Actuators look like the slow curve: one report says they fell about 8% a year, against an 18% assumption. I found no data showing small wearable batteries improving at the same pace.

### Cited Findings
- [fact] Hesai's ATX ADAS lidar sells for **under $200**, and Hesai planned to halve AT128 prices in 2025. — [Reuters via The Star (28 Nov 2024)](https://www.thestar.com.my/business/business-news/2024/11/28/chinas-hesai-to-halve-lidar-prices-next-year-sees-wide-adoption-of-electric-cars); [KrASIA/Nikkei](https://kr-asia.com/china-lidar-maker-hesai-looks-to-prove-musk-wrong-with-usd-200-model)
- [estimate] Average lidar selling price was about $80,000 in 2016 and about $200 in 2025 (SCMP; exact date not confirmed). Another outlet cites "$75,000 units a decade ago". — [SCMP](https://www.scmp.com/business/china-evs/article/3350948/chinas-low-cost-evs-be-fitted-lidar-systems-usually-reserved-luxury-models); [Automotive World](https://www.automotiveworld.com/news/hesai-brings-lidar-to-e-scooters-as-per-unit-costs-plummet/)
- [claim] Hesai says it cut lidar costs by 99.5% in eight years. Ouster acquired Velodyne in 2023. Hesai is now putting lidar on e-scooters. — [TechCrunch (5 Jan 2026)](https://techcrunch.com/2026/01/05/chinas-hesai-will-double-production-as-lidar-sensor-industry-shakes-out/); [Automotive World](https://www.automotiveworld.com/news/hesai-brings-lidar-to-e-scooters-as-per-unit-costs-plummet/)
- [fact] BNEF 2025 survey (published 9 Dec 2025): average Li-ion pack price $108/kWh, down 8% from 2024 even though metals prices rose. LFP packs averaged $81/kWh and NMC $128/kWh. Stationary storage was $70/kWh, down 45%. China averaged $84/kWh. BNEF forecasts about $105/kWh in 2026 (−3%). — [BNEF press release (Dec 2025)](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour); [Energy-Storage.news](https://www.energy-storage.news/li-ion-battery-pack-prices-fell-8-since-last-year-despite-metals-prices-rising-bloombergnef-says/)
- [estimate] Goldman Sachs (humanoid report, Jan 2024) raised its forecast to 1.4M units, citing a **40% reduction in BOM**. Secondary coverage reports per-unit humanoid cost of $30k (low spec) to $150k (high spec), against $50k–$250k the year before, and a 40% decline against Goldman's expected 15–20% a year. Goldman's primary page returned HTTP 403, so the wording is unverified. — [Goldman Sachs report PDF (Jan 2024)](https://www.goldmansachs.com/intelligence/pages/gs-research/global-automation-humanoid-robot-the-ai-accelerant/report.pdf); [Goldman Sachs Insights](https://goldmansachs.com/insights/articles/the-global-market-for-robots-could-reach-38-billion-by-2035)
- [estimate] Bank of America Institute: a China-built humanoid had a BOM of about **$35,000 in 2025**, expected to fall below $17,000 by 2030. — [BofA Institute, Physical AI Part 2 (date not confirmed, c. 2025–26)](https://institute.bankofamerica.com/content/dam/transformation/physical-ai-part-2.pdf)
- [estimate, secondary] A Goldman forward path reported in the Argentine press: average component BOM of $27,744 (2025), $19,668 (2030) and $13,505 (2035). — [El Cronista (date not confirmed)](https://www.cronista.com/finanzas-mercados/el-negocio-de-us-138000-millones-que-ya-eligio-a-sus-acciones-ganadoras-en-wall-street/)
- [estimate, secondary, unverified] UBS Evidence Lab reportedly found actuator costs fell only about 8% a year in 2024–2025, against the 18% a year Goldman's base case assumes. This came from a search summary and was not verified at a primary UBS source. — [xenospectrum, humanoid BOM/actuator cost](https://xenospectrum.com/en/humanoid-robot-bom-actuator-cost/)
- [fact] Counterpoint: the average retail price of AI smart glasses was about $360 in H2 2025, up from $347 in H1 2025. Basic smart glasses fell to about $63. — [Counterpoint Research (27 Feb 2026)](https://www.counterpointresearch.com/en/insights/Global-Smart-Glasses-Shipments-Grew-139-Percent-YoY-in-H2-2025)
- [claim] Counterpoint expects memory price increases to have limited effect on AI-glasses prices for now, because gross margins are high. — [Counterpoint (27 Feb 2026)](https://www.counterpointresearch.com/en/insights/Global-Smart-Glasses-Shipments-Grew-139-Percent-YoY-in-H2-2025)

### Inferences
- [opinion] Sensors have done the most, and AI piggybacks on them. Depth and LiDAR going from five figures to $200, plus cheap camera modules, enabled vision gadgets as much as VLMs did. A revival that needs a sensor that was once exotic (depth, LiDAR, mmWave) gains from both curves at once.
- [opinion] Batteries are a slow curve for wearables. The BNEF fall is driven by EV and stationary packs (LFP). Wearable battery life is limited by energy density and thermals, not $/kWh. That matches Humane's heat and battery complaints (Q4).
- [opinion] Actuators and dexterous hands are the binding constraint for home robots, not compute. If the UBS 8%-a-year figure holds, humanoid BOM falls slowly. Revivals that need few actuators (desk companions, toy robots, single-arm devices) avoid the slowest curve.
- [opinion] AI-glasses prices *rose* slightly in 2025 (ASP $347 → $360). Value is being captured in features, not falling price, which suggests demand is not mainly price-limited at this point.

### Gaps
- No small-cell or wearable battery energy-density trend (Wh/L) for 2022–2026 was retrieved.
- No time series for depth-camera module costs (ToF or structured light in phones) was retrieved. The figures above are automotive LiDAR only.
- No verified primary-source data on servo or actuator $/unit, or on dexterous-hand costs.
- No camera-module or MCU cost trend data was retrieved.

---

## 3. Documented revival precedents and their outcomes: what made the second attempt work or fail?

### Takeaway
Second attempts **worked** when a non-AI factor changed: a cheaper or miniaturized sensor (Kinect → Face ID), a different business model and buyer (Segway → Ninebot supplying shared scooters), an incumbent with distribution (Google Glass → EssilorLuxottica/Meta), or open-sourced software plus small-batch economics (Pebble). AI was decisive in one case, Ray-Ban Meta, and even there it rode on fashion distribution and a socially accepted form. Revivals by **buying the IP** of a dead social robot (Jibo → NTT Disruption, Anki Vector → Digital Dream Labs) largely fizzled, because the buyer inherited the cloud costs and the weak use case. Sony's Aibo relaunch was a niche success that Sony itself stopped selling in Japan in June 2026.

### Cited Findings
**Sony Aibo (original line → ERS-1000 relaunch, Jan 2018, after a 12-year gap per Japan Times)**
- [fact] The ERS-1000 sold 11,111 units in Japan in its first three months (Jan–Apr 2018). One report puts about 20,000 cumulative units in Japan by late 2018. — [Robotics & Automation News (8 May 2018)](https://roboticsandautomationnews.com/2018/05/08/sony-sells-11000-units-of-robot-dog-aibo/17153); [Japan Times (7 May 2018)](https://japantimes.co.jp/news/2018/05/07/business/tech/sales-sonys-new-aibo-robot-dog-off-solid-start)
- [fact] Aibo required a three-year cloud subscription at ¥2,980 a month (about $26), or about $790 paid up front. A Sony executive said it is not a product "we're going mass market with". — [Japan Times (11 Jan 2018)](https://www.japantimes.co.jp/news/2018/01/11/business/tech/12-year-wait-sony-relaunches-robot-dog-aibo-much-fanfare); [IEEE Spectrum (Aibo US launch)](https://spectrum.ieee.org/automaton/robotics/home-robots/sony-aibo-robot-dog-is-coming-to-america)
- [fact] Sony stopped Japan sales of the aibo ERS-1000, selling until stock runs out. Sony declined to give total sales for the 2018 model. US sales were to continue. The page I fetched showed only the headline and byline; the details come from the search summary of the same article. — [AFP via CTV News (26 Jun 2026)](https://www.ctvnews.ca/sci-tech/article/sony-discontinues-japan-sales-of-robot-puppy-aibo/)

**Jibo (company shut down Nov 2018 per The Robot Report → NTT Disruption, 2020)**
- [opinion, contemporaneous] By the time Jibo reached homes, Siri, Alexa and Google Home duplicated much of its function. Its marketing sold a vision, not the product it was. — [Evan Ackerman, IEEE Spectrum (3 Dec 2018)](https://spectrum.ieee.org/jibo-is-probably-totally-dead-now)
- [fact] NTT Disruption bought Jibo's patents, assets and spare units in 2020. Its plans were healthcare and education uses (monitoring children and the elderly), and it said it would likely not restart consumer manufacturing. — [The Robot Report (2020)](https://www.therobotreport.com/jibo-social-robot-assets-acquired-ntt-disruption/); [IPS/Verge syndication (24 Jul 2020)](https://ipsnews.net/business/2020/07/24/jibo-the-social-robot-that-was-supposed-to-die-is-getting-a-second-life/)
- [unverified] A secondary source says NTT Disruption closed in 2023. I found no primary confirmation. Reporting since 2020 describes things as "pretty quiet". — [The Robot Report](https://www.therobotreport.com/cynthia-breazeal-named-dean-of-digital-learning-at-mit/)

**Anki Vector (2018 → Digital Dream Labs, Dec 2019)**
- [fact] DDL bought Anki's IP but not its physical inventory. It was contractually required to keep Anki's AWS servers running until 30 Sep 2020, switched off some non-critical cloud functions, and floated a tiered subscription to pay for servers. — [PR Newswire (Dec 2019)](https://prnewswire.com/news-releases/digital-dream-labs-acquires-anki-robotics--artificial-intelligence-assets-300987766.html); [IEEE Spectrum](https://spectrum.ieee.org/anki-robots-may-have-a-future); [VentureBeat (5 Jan 2020)](https://venturebeat.com/2020/01/05/digital-dream-labs-will-revive-shuttered-startup-ankis-vector-robot/)
- [fact, conflicting] iFixit says that as of January 2024 Vector would not respond to voice commands because the servers were down, and points owners to the community WirePod software. An undated source says the servers are running for subscribers. — [iFixit, Anki Vector](https://ifixit.com/Device/Edit/Anki_Vector); [Science Insights (undated)](https://scienceinsights.org/what-happened-to-vector-from-anki-to-now/)

**Google Glass (2013) → Ray-Ban Meta / AI glasses (2023–2026)**
- [fact] Glass Explorer cost $1,500 and shipped to developers from April 2013. Consumer Explorer sales ended 19 Jan 2015. Enterprise Edition sales ended 15 Mar 2023, with support until 15 Sep 2023. — [CNBC (15 Mar 2023)](https://www.cnbc.com/2023/03/15/google-discontinues-google-glass-enterprise-end-to-early-ar-project.html); [Dezeen (16 Jan 2015)](https://www.dezeen.com/2015/01/16/google-ceases-glass-sales-reorganise-headset-development-augmented-reality/)
- [opinion/fact mix] Reported causes: the $1,500 price and privacy concerns. A hands-on reviewer found the touch interface awkward and unpredictable and said battery limits made it sleep too readily. — [CNBC (Mar 2023)](https://www.cnbc.com/2023/03/15/google-discontinues-google-glass-enterprise-end-to-early-ar-project.html); [IEEE Spectrum](https://spectrum.ieee.org/google-glass-not-dead-just-resting)
- [fact] EssilorLuxottica sold 2M Ray-Ban Meta units between the Oct 2023 launch and Feb 2025. In 2025 it sold **over 7M** Ray-Ban and Oakley Meta units, more than triple 2024. Annual capacity target: 10M units by end of 2026. Reports (Bloomberg via secondary sources) say 20–30M is being considered. Smart glasses are called a "new core business". — [UploadVR (Q4 2025 results, ~Feb 2026)](https://uploadvr.com/meta-essilorluxottica-sold-7-million-smart-glasses-in-2025/); [Road to VR](https://roadtovr.com/meta-ray-ban-smart-glasses-sales-tripled-2025/); [heise](https://heise.de/-11173680)
- [fact] Counterpoint: global smart-glasses shipments grew 139% year on year in H2 2025. Meta held 82% share and AI glasses were 88% of shipments. — [Counterpoint (27 Feb 2026)](https://www.counterpointresearch.com/en/insights/Global-Smart-Glasses-Shipments-Grew-139-Percent-YoY-in-H2-2025)
- [fact] IDC: global XR shipments (headsets plus glasses) grew 44.4% in 2025, with Meta at 72.2%. Secondary reports citing Counterpoint say Meta had 94% of display-less AI-glasses shipments in H1 2026. Secondary reports citing Omdia say Meta shipped 7.4M of 8.7M AI and smart glasses in 2025. Neither secondary figure was verified at the primary source. — [IDC](https://www.idc.com/promo/arvr/); [heise](https://heise.de/-11197067); [Android Authority](https://androidauthority.com/smart-glasses-shipments-statistics-3713810)

**Kinect (2010) → PrimeSense → Face ID (2017); Azure Kinect (2019–2023)**
- [fact] Apple bought PrimeSense, whose structured-light sensor was used in the original Kinect, in Nov 2013 for about $345–360M (reports differ). The technology was miniaturized into TrueDepth and Face ID. Microsoft stopped making Kinect in Oct 2017, as Face ID launched. — [AppleInsider (25 Oct 2017)](https://appleinsider.com/articles/17/10/25/microsoft-kills-kinect-just-as-apple-dives-into-facial-recognition-with-iphone-x-face-id); [Wikipedia, PrimeSense](https://wikipedia.com/wiki/PrimeSense)
- [fact] Microsoft ended production of the Azure Kinect DK (time-of-flight) and pointed customers to Orbbec's Femto Bolt, which uses the same depth module. — [Hackaday (26 Aug 2023)](https://hackaday.com/2023/08/26/microsoft-discontinues-kinect-again)

**Segway PT (2001) → Ninebot → shared e-scooters (2017–)**
- [fact] Segway launched in Dec 2001 with a 40,000-units-a-year target and an expected 50–100k in the first 13 months. Cumulative sales were about 6,000 by 2003, about 23,500 by Sep 2006 (all recalled for a software glitch), 30,000 by 2007, and over 50,000 shipped by Mar 2009. Development cost about $100M. Ninebot (backed by $80M from Xiaomi and Sequoia) acquired Segway on 1 Apr 2015, and the PT ended on 15 Jul 2020. — [Wikipedia, Segway Inc. (last edited 11 Dec 2026; cites CNN, ZDNet, USA Today, Forbes)](https://en.wikipedia.org/wiki/Segway_Inc.)
- [fact] Lime, Bird and Spin all relied on Ninebot scooters. Lime partnered with Segway in May 2018 and later split from Ninebot after a disputed 2018 recall. — [Axios (26 Jun 2018)](https://www.axios.com/2018/06/26/how-segway-ninebot-is-capitalizing-on-the-scooter-boom); [TechCrunch (1 May 2018)](https://techcrunch.com/2018/05/01/lime-partners-with-segway-to-build-electric-scooters)
- [claim] Segway-Ninebot says global eKickScooter sales passed 13M units (press release; date not confirmed). — [PR Newswire](https://prnewswire.com/news-releases/record-breaking-segway-ninebots-global-sales-of-smart-ekickscooter-exceed-13-million-units-302285907.html)

**Original Pebble (assets later held by Google via Fitbit) → Core Devices / "Pebble" (2025)**
- [fact] Google, which owned Pebble's remains through Fitbit, open-sourced PebbleOS in January 2025. That "opened the door" for founder Eric Migicovsky to restart the hardware. Preorders opened 18 Mar 2025: Core 2 Duo at $149 (10,000 units, more "only based on customer demand", 30-day battery against 7 days for the Pebble 2) and Core Time 2 at $229 (other outlets say $225). The Duo added a speaker that Migicovsky teased for "talking with AI assistants". — [9to5Google (18 Mar 2025)](https://9to5google.com/2025/03/18/pebble-smartwatch-core-reboot-price-battery-pre-order/); [Tom's Guide](https://www.tomsguide.com/wellness/smartwatches/pebble-is-back-with-two-new-smartwatches-starting-at-usd149-how-to-preorder)
- [fact] The watches were renamed Pebble 2 Duo and Pebble Time 2. Shipping slipped: the Duo from July to late Aug 2025, the Time 2 from Dec 2025 into spring 2026. Reports on the Time 2 timeline conflict. Round 2 was delayed more than six months, with preorders due to ship by end of Dec. — [Notebookcheck](https://www.notebookcheck.net/Pebble-Time-2-and-Round-2-delayed-as-smartwatch-maker-reveals-production-timeline.1231088.0.html); [TechRadar](https://www.techradar.com/health-fitness/smartwatches/the-all-new-pebble-watches-just-got-a-new-name-and-release-date-heres-how-to-get-one)

### Inferences
- [opinion] What the second attempt changed in each precedent (my synthesis of the sources above):

| Precedent | First-attempt failure (per sources) | What changed in the second attempt | Was AI the missing piece? |
|---|---|---|---|
| Glass → Ray-Ban Meta | $1,500 price, privacy stigma, awkward UI, battery | Fashion brand + optical retail distribution (EssilorLuxottica); ~$360 ASP; camera/audio first, multimodal assistant | **Partly.** AI gives a reason to wear them, but distribution and form were prerequisites |
| Kinect → Face ID | Depth sensor in search of a use (gaming gestures) | Miniaturization + a must-have job (unlock/payments) + on-device NN (A11 ANE) | **Partly** (on-device NN plus sensor) |
| Segway → shared scooters | $100M development; about 6,000 units by 2003 against 50–100k expected in the first 13 months | Cheap Chinese hardware (Ninebot) + new buyer (sharing operators) + app/GPS/payments | **No.** Business model and cost |
| Pebble 2025 | Original company's assets ended up with Google via Fitbit (failure causes not researched here) | Open-sourced OS, tiny run (10k), no-frills positioning | **No.** AI is an add-on (speaker) |
| Aibo 2018 | Original line discontinued; 12-year gap (causes not researched here) | Cloud subscription model; niche demand (~11k units in 3 months) | **Partly.** Niche success, then Japan sales halted (2026) |
| Jibo → NTT | Duplicated by Alexa/Google Home; overpromised | IP bought for B2B healthcare/education; no consumer relaunch | **Not tested.** Revival fizzled |
| Vector → DDL | Anki ran out of money | IP purchase, subscription to fund servers; servers reported down (Jan 2024) | **No.** Cloud cost and operations were the problem |

- [opinion] Pattern: an acquirer buying only IP of a cloud-dependent companion robot inherits the cost structure that killed it, without the team or scale. Revivals worked when the reviver brought a **complementary asset** (distribution, manufacturing scale, an existing customer, an open-source community).
- [opinion] Ray-Ban Meta is the one strong "AI revival" case. But it succeeded as a camera-and-audio fashion accessory sold through an optical channel, with AI layered on. Candidates should be asked: "is there an incumbent channel and accepted form factor to ride?"

### Gaps
- No sales or revenue figures were found for Ray-Ban Stories (2021, before Meta AI) to isolate how much demand AI added versus price, design and the Gen-2 camera. Attribution to AI is my inference, not measured.
- Aibo cumulative 2018–2026 sales were never disclosed. Sony declined (Jun 2026).
- Jibo's original price, funding and unit sales were not verified in this session. NTT Disruption's 2023 closure is unverified.
- The current status of Vector's servers is conflicting (iFixit vs an undated article).
- I found no Pebble/Core Devices total unit sales or financials.
- No primary Segway-Ninebot filing data on the share of revenue from sharing operators was retrieved. A LinkedIn figure was found but excluded as unreliable.

---

## 4. Counter-evidence: gadgets built with modern AI that still failed in 2023–2026, and the recurring failure modes

### Takeaway
2023–2026 AI-first gadgets failed mostly for **non-model** reasons. They did less than the phone already in the pocket. They depended on cloud services that stopped when the company died (Moxie, Humane). Thermals and battery let them down. Price plus subscription put buyers off. New body-worn forms met social resistance. And they launched before the software was finished. AI quality (latency, misrecognition) contributed but was rarely the only cause.

### Cited Findings
**Humane AI Pin (about $700 + $24/month per Engadget; $499 at shutdown per TechCrunch; dead Feb 2025)**
- [fact] HP bought most of Humane's assets (CosmOS, more than 300 patents and applications, staff, forming "HP IQ") for a reported $116M (Bloomberg; Humane did not confirm). Humane had sought $750M–$1B. Pins stopped connecting to Humane's servers on 28 Feb 2025, which disabled voice and AI. Refunds were only offered within 90 days of shipment. — [TechCrunch (18 Feb 2025)](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m); [Tom's Hardware](https://www.tomshardware.com/peripherals/hp-buys-humane-ai-start-up-for-us-usd116-million-halts-sales-discontinues-ai-pin-support-offers-refunds)
- [fact, per The Verge internal data] Lifetime Ai Pin sales were about $9M, with about $1M returned. — [TechCrunch citing The Verge (Feb 2025)](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead/)
- [fact/opinion] About 10,000 Pins were sold against a planned 100,000. Stated failure causes: high price, poor battery life, slow performance, excessive heat (it shut down after camera and projector use), a projector display that was hard to see outdoors, a camera that "rarely worked as intended", a battery case recalled as a fire hazard, poor speech recognition and answers, and no existing software platform to fall back on. The device was positioned as a phone replacement. Engadget's verdict: "AI alone doesn't make a compelling product". — [Nathan Ingraham, Engadget (19 Feb 2025)](https://www.engadget.com/ai/the-humane-ai-pin-debacle-is-a-reminder-that-ai-alone-doesnt-make-a-compelling-product-190119112.html)

**Rabbit R1 (2024)**
- [fact] About 5,000 daily active users as of Sep 2024 (founder Jesse Lyu to Fast Company). Coverage frames this as about 5% of owners. Reported unit sales vary between 100,000 preorders and 130,000 (Forbes, via a secondary source); no primary figure was found. Lyu said the R1 launched prematurely, and promised features (Teach mode) had not yet arrived. — [9to5Google (26 Sep 2024)](https://9to5google.com/2024/09/26/rabbit-5000-people-use-the-r1-daily/); [9to5Mac (26 Sep 2024)](https://9to5mac.com/2024/09/26/rabbit-r1-has-just-5000-active-users-as-we-wait-to-see-jony-ives-attempt-at-ai-hardware/); [Mezha (28 Sep 2024)](https://mezha.ua/en/2024/09/28/less-than-5-of-rabbit-r1-owners-still-use-the-device-on-a-daily-basis/)

**Embodied Moxie ($799 children's companion robot; shut down Dec 2024)**
- [fact] Embodied blamed its closure on a failed "critical funding round": a lead investor withdrew at the last minute. Moxie depended on cloud AI, so it stopped working within days. No refunds were offered. — [Axios (10 Dec 2024)](https://www.axios.com/2024/12/10/moxie-kids-robot-shuts-down); [Gizmodo](https://gizmodo.com/moxies-799-robot-companion-for-children-is-going-to-die-2000536581); [heise](https://heise.de/-10194797)
- [opinion] Commentators argued the case shows the value of on-device AI. — [AppleInsider (10 Dec 2024)](https://appleinsider.com/articles/24/12/10/the-death-of-a-robot-designed-for-autistic-children-proves-apples-on-device-ai-is-the-right-path)

**Friend pendant (2025) and the wider category**
- [opinion] Fortune's review called the Friend pendant invasive, annoying and unhelpful. Other reviewers noted it has no speaker, so you still need your phone to read replies. Friend claimed more than 200K users (Oct 2025). Reports say it later shifted toward software after modest hardware sales. — [Fortune (3 Oct 2025)](https://dc.fortune.com/2025/10/03/friend-ai-necklace-review-avi-schiffmann); [eMarketer](https://www.emarketer.com/content/friend-delays-flagship-wearable--shifts-focus-away-web-chatbots); [Boing Boing (8 Sep 2025)](https://boingboing.net/2025/09/08/ai-powered-eavesdropping-gadgets-reviewed.html)
- [opinion, secondary] Industry analysis says standalone AI pendants and pins struggle, and that always-on AI tends to work better inside earbuds, glasses, watches and phones. It cites Meta acquiring Limitless (Dec 2025) and stopping its pendant sales. It cites Plaud (a recorder aimed at specific in-person jobs) as a narrower hardware win. The Limitless detail came via a search summary and was not verified at the primary source. — [Contrary Research, Cutting Edges 2025](https://research.contrary.com/cutting-edges/2025/dedicated-ai-wearables-have-met-criticism-mixed-results); [Gizmodo](https://gizmodo.com/the-first-successful-ai-wearable-wont-be-your-friend-2000764657)

### Inferences
- [opinion] Recurring failure modes (my taxonomy, from the cases above and in Q3):
  1. **Phone substitution.** The device does a subset of what the phone or an existing assistant already does (Humane, Rabbit, Jibo vs Alexa, Friend needing the phone).
  2. **Cloud tether / bricking.** Core function lives on servers. When funding stops, the device dies (Moxie, Humane, Jibo, Vector). AI makes this worse, because LLM calls are a running cost.
  3. **Thermals and battery in small bodies** (Humane, Glass). These curves did not move as fast as AI.
  4. **Price plus subscription** before value is proven (Humane $24/month; Aibo's required plan worked only in a niche).
  5. **Socially awkward form factor and privacy** (Glass, Friend; always-on recording).
  6. **Premature launch / overpromise** (Rabbit "launched prematurely", Jibo "sold its vision").
  7. **Hardware funding cliff.** One failed round kills a cloud-dependent product (Moxie).
- [opinion] Only one of these, AI reliability (speech misrecognition, bad answers), is directly fixed by better models. Inference cost falling about 280× eases #2 and #4, but does not remove the bricking risk unless inference moves on-device or the software is open-sourced (as with Pebble).
- [opinion] Counter-signal: successful AI hardware in this period (Ray-Ban Meta, Plaud-style recorders) attached AI to a form and job people already had: eyewear, recording meetings.

### Gaps
- No primary sales figure for Rabbit R1. No Friend sales figure was verified. A Sacra number was excluded as an AI-generated summary.
- The Fast Company "Great AI gadget debacle of 2024" piece returned HTTP 403 and was not read.
- No systematic post-mortem dataset of AI hardware failures exists that I found. The taxonomy above is assembled case by case.

---

## 5. Existing frameworks on timing and "too early" products: which give testable criteria?

### Takeaway
The best-known timing evidence (Bill Gross/Idealab, 2015) says timing explains the most variance (42%) but is a talk-level analysis with an unclear sample, and it gives no test. Adner's *Wide Lens* (2012) is the most testable: list every co-innovation and adoption-chain dependency and check whether each is ready. Gartner's hype cycle is a weak predictor: few technologies actually follow it. None of these frameworks says directly when AI specifically is the missing piece, so the rubric in Q6 combines them.

### Cited Findings
- [claim/estimate] Bill Gross (Idealab, TED2015): across Idealab and outside companies, timing accounted for 42% of the difference between successes and failures, followed by team/execution 32%, idea 28%, business model 24% and funding 14%. Sample sizes are reported inconsistently (100, 125+125, 130, or 200 companies), and no published study was found. — [tech.co (Jun 2015)](https://tech.co/news/bill-gross-ted-2015-06); [Singju Post transcript](https://singjupost.com/idealab-ceo-bill-gross-on-the-single-biggest-reason-why-startups-succeed-transcript/); [e27 (4 Jun 2015)](https://e27.co/idealabs-bill-gross-reveals-the-single-biggest-reason-why-startups-succeed-20150604/)
- [framework] Ron Adner, *The Wide Lens* (2012). **Co-innovation risk** is the extent to which success depends on other innovations being commercialized. **Adoption-chain risk** is the extent to which partners must adopt before end users can judge the value. Adner favors patience and watching the whole ecosystem over chasing first-mover advantage. That last point is a reviewer's characterization, not Adner's wording. — [Psychology Today (Mar 2013)](https://www.psychologytoday.com/us/blog/eye-on-innovation/201303/the-innovators-blind-spot); [Tom Tunguz, Adoption chain risk](https://tomtunguz.com/adoption-chain-risk/); [YourStory review (Oct 2013)](https://yourstory.com/2013/10/the-wide-lens-book-review); [Penguin Random House](https://www.penguinrandomhouse.com/books/310258/the-wide-lens-by-ron-adner/9781591846291)
- [fact/critique] An analysis of Gartner Hype Cycles since 2000 found that few technologies travel an identifiable hype cycle, and most important technologies adopted since 2000 were not identified early. An Economist analysis (2024, as cited by Wikipedia) called the cycle a rarity. Michael Mullany's analysis found about 20% of tracked technologies became obsolete before mainstream success. Pew notes the cycle is not data-based. — [Wikipedia, Gartner hype cycle (accessed 2026-12-16)](https://www.wikipedia.org/wiki/Hype_Cycle); [Analytics India Magazine](https://analyticsindiamag.com/ai-origins-evolution/gartners-hype-cycle-is-a-waste-of-time/); [Pew Research (15 Aug 2014)](https://www.pewresearch.org/short-reads/2014/08/15/chart-of-the-week-the-hype-cycle-of-emerging-technologies/)
- [framework, background; not fetched this session] Teece (1986), "Profiting from technological innovation", *Research Policy* 15(6): innovators often lose to holders of **complementary assets** (manufacturing, distribution, service). — [DOI 10.1016/0048-7333(86)90027-2](https://doi.org/10.1016/0048-7333(86)90027-2)

### Inferences
- [opinion] Testable criteria for "AI is the missing piece", combining Gross (timing), Adner (dependencies) and Teece (complementary assets):
  1. **Named capability gap.** The original post-mortem names a perception, language or manipulation shortfall as a *primary* cause (e.g. "it couldn't understand me", "it couldn't recognize objects"). Price, distribution or stigma must not be the primary cause.
  2. **Measured crossing.** A public benchmark or field result shows that capability crossed a usable threshold between 2022 and 2026, at the reliability the use case needs (e.g. RT-2 → π0.5 → 96% factory pilot for manipulation; 280× cheaper LLM queries for conversation).
  3. **Complements ready (Adner).** Every non-AI dependency (sensor cost, battery and thermals, connectivity, app ecosystem, regulatory approval, retail channel) is also ready. If any is still "red", AI is necessary but not sufficient.
  4. **No easy absorption.** The phone, watch, earbuds or smart speaker cannot simply add the capability as a software update. This is what killed Jibo and the Humane/Rabbit pitch.
  5. **Complementary-asset holder (Teece).** The reviver owns or partners for distribution and manufacturing. Ray-Ban Meta/EssilorLuxottica is the positive case; Jibo/NTT and Vector/DDL are the negative cases.
- [opinion] The Gartner critique argues against using "hype stage" as a timing signal for candidates. Measured capability and cost thresholds are better.

### Gaps
- I found no academic paper that tests technology timing quantitatively for consumer hardware revivals. Candidates not retrieved this session: first-mover literature (Lieberman & Montgomery 1988; Suárez & Lanzolla 2007) and NASA Technology Readiness Levels.
- No a16z or Sequoia "why now" essay was retrieved and quoted. Sequoia's business-plan template includes a "Why now" section, but I did not verify that this session.
- The original Idealab dataset is not public. The 42% cannot be checked independently.

---

## 6. Proposed scoring rubric for revival candidates (opinion)

### Takeaway
**[opinion]** Score each candidate on eight criteria, 0–3 each, for 24 points in total. Apply two **gates** first: (a) if the top documented failure cause was not AI-fixable, AI is "not the missing piece" whatever the total; (b) if the core function depends on a cloud with no offline or open-source fallback, cap the result at "watch". Evidence from Q1–Q5 anchors each score.

### Cited Findings
The rubric is opinion. These are the evidence anchors it relies on, already cited above:
- Capability thresholds: RT-2 62% vs RT-1 32% on unseen settings (Jul 2023); π0.5 about 94% subtask-averaged in unseen homes (Apr 2025); Gemini Robotics 2.5 at 96% in a factory pilot and 40–62% on cloth tasks (Nov 2026). — [RT-2](https://arxiv.org/html/2307.15818); [π0.5](https://www.pi.website/blog/pi05); [Gemini Robotics 2.5](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/)
- Cost anchors: LLM queries at $0.07 per million tokens (Oct 2024); LiDAR under $200 (2025); Li-ion pack $108/kWh (2025); humanoid BOM about $35k (2025, China). — [AI Index 2025](https://hai.stanford.edu/news/ai-index-2025-state-of-ai-in-10-charts); [Reuters/The Star](https://www.thestar.com.my/business/business-news/2024/11/28/chinas-hesai-to-halve-lidar-prices-next-year-sees-wide-adoption-of-electric-cars); [BNEF](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour); [BofA Institute](https://institute.bankofamerica.com/content/dam/transformation/physical-ai-part-2.pdf)
- Crowding anchor: Meta held 82% of smart-glasses shipments in H2 2025. — [Counterpoint](https://www.counterpointresearch.com/en/insights/Global-Smart-Glasses-Shipments-Grew-139-Percent-YoY-in-H2-2025)
- Bricking anchor: Moxie and Humane stopped working when their servers shut down. — [Axios](https://www.axios.com/2024/12/10/moxie-kids-robot-shuts-down); [TechCrunch](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m)

### Inferences
**[opinion] AI-revival rubric (0–3 per criterion; 24 points total)**

| # | Criterion | 0 | 3 | Evidence to collect |
|---|---|---|---|---|
| 1 | **AI-fixable share of original failure causes** | <25% of documented causes are perception/language/manipulation gaps | >75% are, *and* the top cause is one of them | Contemporaneous post-mortems and reviews; rank causes |
| 2 | **Capability proven at required reliability** | Demo only, or lab success far below what the use case needs | Field or third-party result at or above the needed rate (e.g. ≥95% per episode for unattended home tasks; lower for toys and companions) | Benchmarks, pilots, published success rates (not vendor videos) |
| 3 | **Problem still exists and is not absorbed** | The phone, watch, earbuds or speaker already does the job | Documented, unmet job today that general devices can't easily add | Current user complaints, search and forum demand, the absence of a phone feature |
| 4 | **Cost-curve readiness** | BOM + inference cost per user exceeds what the buyer pays | BOM at target price with today's parts; inference on-device or under ~5% of price over the life | BOM teardown/estimate; sensor, battery and actuator prices; tokens per day × price |
| 5 | **Form factor & social acceptance** | New body-worn or always-recording form with no precedent (pin, pendant) | Rides an accepted form (eyewear, watch, earbud, toy, appliance) | Category adoption data; privacy backlash coverage |
| 6 | **Regulatory / safety path** | Needs unclear approval (medical claims, children's data, robots near people) with no precedent | Clear path or none needed | FDA/CE pathways, COPPA/GDPR exposure, recording-consent law |
| 7 | **Crowding (inverted)** | Incumbent with distribution owns the category (e.g. Meta 82% of glasses) or several revivals already funded | Open niche, or incumbents ignore it | Market share data; funding databases |
| 8 | **Buyer who pays** | Consumer with no willingness to pay a subscription; unclear purchaser | Named buyer with budget (enterprise, clinic, school, insurer) or proven consumer price point | Pricing pages, pilots, LOIs, comparable sales |

**Gates (apply before totalling):**
- **G1, the AI gate.** If criterion 1 scores 0–1, label the candidate "AI not the missing piece". It may still be a revival opportunity for other reasons, such as Segway → scooters (cost and business model) or Pebble (open source and community).
- **G2, the durability gate.** If core function needs a vendor cloud with no offline mode or open-sourcing commitment, cap at "watch" (Moxie, Humane, Jibo, Vector all bricked or degraded).

**Suggested bands:** ≥18 is a **candidate**; 12–17 is **watch** (name the red criterion and the test that would move it); <12 or failing G1 is **not an AI revival**.

**Worked calibration examples (opinion, rough scores to test the rubric):**
- *Google Glass → AI glasses (2023–26):* AI-fixable share moderate (price and stigma also mattered) = 2; capability = 2; problem persists = 2; cost = 3; form (eyewear via EssilorLuxottica) = 3; regulatory = 2; crowding = 0 for new entrants (Meta 82%); buyer = 3. Total **17** for an entrant today, though it would have been about 20 for Meta in 2023. The rubric correctly flags that the revival happened and the window for newcomers has narrowed.
- *Humane-style AI pin:* the first attempt is itself the failure, so score it as a would-be "revival" of the earlier wearable-assistant idea. Problem absorbed by the phone = 0; form = 0; durability gate failed. Result: **not an AI revival**, matching the outcome.
- *Jibo-style countertop social robot:* AI-fixable share is moderate. LLM conversation fixes the "not smart enough" complaint, but the Alexa/phone absorption and price remain. Problem absorbed = 1; crowding = 1; buyer = 1 (consumer). Likely **watch at best** unless repositioned to a paying B2B buyer (elder care), which is what NTT attempted.

**Additional heuristics (opinion):**
- Prefer candidates where **both** an AI curve and a sensor or cost curve moved (Face ID pattern). AI alone rarely revived anything in the precedents.
- Prefer **failure-tolerant** use cases for robotics while cloth and deformable-object success is still 40–62% (Nov 2026).
- Check that a 2026 revival would not inherit the original's **cloud cost structure**. On-device models (1B on glasses; 7B on robot GPUs) make offline-first designs feasible.

### Gaps
- The thresholds ("≥95%", "<5% of price") are my judgment, not empirically derived. They should be calibrated against the candidate list the other researchers produce.
- The rubric weights all criteria equally. I found no data to justify weights, and Gross's 42% timing figure is too weakly documented to use as one.
- The calibration examples use rough scores from limited evidence. The Ray-Ban Meta AI-attribution in particular is not measured (see Q3 gaps).
