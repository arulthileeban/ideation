# Local decision models (Kev-class) in consumer, home, health, retail, hospitality, logistics, mobility, public-safety and accessibility settings — researcher notes, 2026-12-19

Scope note for the report writer:
- These notes widen the existing deep dive (`spaces/physical-ai/reports/2026-12-19-kev-edge-decision-models.md`), which already covers a night-check care monitor, a counter verdict station and a pet/room monitor. They do not repeat Kev benchmarks.
- Kev facts used below come from that report: Kev-0.8B uses ~1–4 GB RAM and takes ~0.2–3 s per request. It is text/JSON only. Out of domain it scores 0.652 and covers only 23% of decisions at ≤5% error before fine-tuning. Cloud Jev costs $0.042 per million input tokens, so per-call cloud cost is almost never a reason to go local.
- Searches ran 2026-12-19. Most sources were found by web search and read only as search summaries. Pages I opened directly: Checkbook (hotel smoking fees), Skilled Nursing News (Utah elopement), Irish Times (cloud shutdowns) and Faegre Drinker (FDA guidance). Two other fetches failed: ECRI's executive brief is members-only, and TechSpot returned 403.
- "Inference" and "opinion" are marked. Vendor claims are flagged.

## 1. Which cloud-dependence and privacy failures signal demand for local verdicts?

### Takeaway
2024–2026 has a steady run of cloud shutdowns, outages and camera-privacy incidents. Vendors fixed some of them by adding local fallbacks: Eight Sleep added a Bluetooth outage mode, and Wemo devices paired with HomeKit kept working. This is evidence that "works when the cloud doesn't" and "video never leaves the house" are real purchase concerns. Few of these failures involved a *judgement* function, though. Most involved basic control or video storage.

### Cited Findings
- **Belkin Wemo:** remote access ended 2026-01-31. HomeKit-compatible models keep working without Belkin's cloud — [Irish Times, 2026-01-29](https://www.irishtimes.com/technology/2026/01/29/smart-home-becomes-a-harder-sell-when-device-makers-arbitrarily-pull-the-plug). A later piece gives 2026-05-31 for some functions, an unresolved date conflict — [TechYorker](https://techyorker.com/belkin-shows-tech-firms-getting-too-comfortable-with-bricking-customers-stuff).
- **Other cloud cutoffs in the same Irish Times article (2026-01-29):**
  - Google Nest 1st/2nd-gen learning thermostats lost remote control, home/away assist and Assistant integration in 2025. Manual heating control still works.
  - An unnamed EV charger lost remote start/stop, scheduling and solar integration in November 2025, because the app was "no longer commercially viable".
  - The author's view: "all the risk is being borne by the consumer" — [Irish Times](https://www.irishtimes.com/technology/2026/01/29/smart-home-becomes-a-harder-sell-when-device-makers-arbitrarily-pull-the-plug).
- **Eight Sleep (AWS outage, 2025-10-20):** Pod beds needed the cloud for any command. Owners reported overheating (one side reportedly reached 110°F) or bases stuck at an incline. Eight Sleep shipped a Bluetooth "outage mode" within one to two days — [PCWorld](https://www.pcworld.com/article/2948826/these-smart-beds-began-roasting-their-owners-during-aws-outage.html); [404 Media](https://www.404media.co/the-aws-outage-bricked-peoples-2-700-smartbeds/); [PCWorld follow-up](https://www.pcworld.com/article/2951333/more-smart-home-makers-should-do-what-this-one-just-did.html) (Oct 2025).
- **Sleep Number:** cloud-dependent smart beds reportedly got stuck in flat mode until the cloud came back — [Fight to Repair](https://fighttorepair.substack.com/p/death-by-cloud-smart-products-go) (date not shown; advocacy source).
- **Neato:** cloud shutdown cited as the latest failed company bricking smart products — [9to5Mac, 2025-10-27](https://9to5mac.com/2025/10/27/neato-cloud-shutdown-is-the-latest-example-of-a-failed-company-bricking-smart-products/).
- **Humane AI Pin:** servers cut off at noon PT on 2025-02-28. Cloud functions (voice, AI responses) stopped. Refunds were limited to the 90-day return window. HP paid ~$116M for the platform and patents, not the pin business — [MacRumors, 2025-02-18](https://www.macrumors.com/2025/02/18/humane-ai-pin-discontinued/); [Tom's Hardware](https://www.tomshardware.com/peripherals/hp-buys-humane-ai-start-up-for-us-usd116-million-halts-sales-discontinues-ai-pin-support-offers-refunds) (Feb 2025).
- **iRobot:** filed Chapter 11 in December 2025 under a pre-packaged plan giving Picea Robotics 100% of the equity. It said app and cloud would continue. Commentators flagged the risk that Roombas keep working "just without an app or cloud connectivity" — [9to5Mac, 2025-12-15](https://9to5mac.com/2025/12/15/irobot-has-filed-for-bankruptcy-heres-what-that-means-for-roomba-owners/); [Hackster](https://www.hackster.io/news/roomba-maker-irobot-enters-bankruptcy-says-a-chapter-11-deal-means-business-as-normal-685a9fa74f75). I found no confirmation of how the process closed.
- **Wyze camera exposures:**
  - February 2024: ~13,000 users received thumbnails from other people's cameras and 1,504 tapped on them. Wyze blamed a third-party caching library — [CBS News, Feb 2024](https://www.cbsnews.com/news/wyze-camera-breach-let-13000-customers-peek-into-others-homes).
  - September 2023: up to 2,300 web-viewer users may have seen 10 strangers' feeds — [Malwarebytes, Feb 2024](https://www.malwarebytes.com/blog/news/2024/02/wyze-cameras-show-the-wrong-feeds-to-customers-again).
- **Ring "Familiar Faces" (cloud facial recognition):**
  - Rolled out to doorbells in December 2025 — [TechCrunch, 2025-12-09](https://techcrunch.com/2025/12/09/amazons-ring-rolls-out-controversial-ai-powered-facial-recognition-feature-to-video-doorbells).
  - Senator Markey and the EFF objected on bystander consent and state biometric law — [EFF, Nov 2025](https://www.eff.org/deeplinks/2025/11/legal-case-against-rings-face-recognition-feature).
  - A class action was filed in Seattle. Ring says it will not operate the feature in Illinois, Texas or Portland, Oregon — [The Register, 2026-06-03](https://www.theregister.com/personal-tech/2026/06/03/ring-faces-class-action-over-facial-recognition-feature/5250661).
  - "Search Party" is on by default — [EFF, Feb 2026](https://www.eff.org/deeplinks/2026/02/no-one-including-our-furry-friends-will-be-safer-rings-surveillance-nightmare-0?language=th).
- **Subscription backlash:**
  - Arlo's cheapest Secure plan went from $2.99 to $4.99, then to $7.99 a month. Users in Arlo forums say they are moving to local-storage systems — [Tom's Guide](https://tomsguide.com/home/smart-home/arlo-just-raised-the-price-of-its-secure-camera-subscription-service-again) (date not confirmed, ~2025); [Arlo community](https://community.arlo.com/t5/Arlo-Secure/Subscription-Price-Increase-2025/m-p/2434409).
  - Wyze Cam Plus Annual reportedly went from $19.99 to $29.99 per camera in March 2026 — [DEV Community post](https://dev.to/superfunicular/did-my-wyze-arlo-or-eufy-plan-just-get-worse-in-2026-heres-what-changed-and-what-to-do-if-332a) (secondary; unverified against Wyze).
  - Nest users are switching to Ubiquiti/Reolink for "local control without subscription fees" — [Android Authority](https://www.androidauthority.com/nest-aware-service-quality-issues-3579987) (2025).
- **Hospitals:** ECRI's 2026 hazards list ranks unpreparedness for a "digital darkness" event (sudden loss of electronic systems) as #2 — [ECRI news, 2026-01-21](https://home.ecri.org/blogs/ecri-news/misuse-of-ai-chatbots-tops-annual-list-of-health-technology-hazards); [Betsy Lehman Center](https://betsylehmancenterma.gov/news/normalization-of-ai-chatbots-presents-risks-and-benefits-in-health-care-or-ai-chatbots-top-ecris-list-of-technology-hazards-for-2026).

### Inferences
- **Inference:** The demand signal is for *graceful degradation and data minimisation*, not for local AI as such. The fixes that worked (Bluetooth fallback, HomeKit/Matter local control, SD-card storage) were not AI. A local verdict model is valuable only where the product's core is a *judgement* that must keep working, or must not leak, during an outage.
- **Inference:** Ring's state carve-outs (IL, TX, Portland) are a concrete case of a cloud biometric feature being *geo-disabled by law*. A local, non-biometric verdict (no faceprint stored or sent) could ship everywhere. That is a design-for-law argument for local judgement in cameras.
- **Opinion:** Cloud bricking is mostly a *consumer trust* signal with low willingness to pay. Outage tolerance sells better to B2B buyers with operational continuity duties (hospitals, care homes, CPOs).

### Gaps
- No survey found that quantifies how many buyers choose devices *because* they run locally, or what premium they pay.
- The iRobot outcome after February 2026 and the Belkin date conflict (Jan 31 vs May 31, 2026) are unresolved.

## 2. Home safety and smart-home automation: where does a local typed verdict add value?

### Takeaway
- **Smoke and CO alarms:** life-safety and standards-bound. A Kev-class model should not decide whether an alarm sounds. Nuisance alarms are a real problem (the top reason people disable smoke alarms), but the fix sits in regulated sensor design.
- **Smart-home judgement:** the best near-term fit is a local "judgement node" for Home Assistant's 2M+ installs. Example verdict: "is this door-open/leak/heating state a problem given the household's written rules?" WTP is low (opinion).
- **Hot cars and e-bike battery fires:** real, recurring harms, but better served by sensors and rules than by a verdict model.

### Cited Findings
- **Smoke alarms (older data):**
  - Per NFPA, cooking nuisance alarms are the most commonly reported reason occupants disable a smoke alarm.
  - In 2005–2009, no smoke alarm was present in 38% of home-fire deaths, and alarms were present but did not sound in 24% — [NFPA "Smoke Alarms in U.S. Home Fires" via Maine FMO](https://www1.maine.gov/dps/fmo/sites/maine.gov.dps.fmo/files/inline-files/nfpa_smoke_alarms_in_u.s._home_fires.pdf).
  - A CPSC pilot found nuisance alarms were most frequent with alarms ~5 ft from the stove, and placing them 10–15 ft away reduced them considerably — [CPSC](https://www.cpsc.gov/s3fs-public/pdfs/smokealarm.pdf) (undated, older).
- **Home Assistant scale:**
  - More than 2 million active installations, up 28% year on year — [Open Home Foundation 2025 Annual Report, published 2026-06-11](https://www.openhomefoundation.org/assets/documents/annual-report-2025-11-jun-2026.pdf).
  - Opt-in analytics show ~661k; the foundation estimates under a quarter of users opt in — [HA analytics](https://analytics.home-assistant.io/).
- **Home Assistant AI direction:**
  - The project's "AI-powered local smart home" post — [Home Assistant blog, 2025-09-11](https://www.home-assistant.io/blog/2025/09/11/ai-in-home-assistant).
  - A secondary source says release 2026.8 integrated llama.cpp for local LLMs plus LiteLLM — [Forkast](https://forkast.news/?p=128735) (single secondary source; not verified against release notes).
  - Community projects show demand for local "house brains": "Hestia — local LLM house brain… no cloud" — [HA community](https://community.home-assistant.io/t/hestia-a-local-llm-house-brain-that-treats-home-assistant-as-its-hands-no-cloud-agpl/1016481); "Assist on a local LLM in 8 GB VRAM" — [HA community](https://community.home-assistant.io/t/integration-tuned-for-running-assist-on-a-local-llm-in-8-gb-vram/1025725).
- **Hot cars:**
  - 35 child deaths in 2025 per NoHeatStroke.org and the NSC (NHTSA says 31). 2026 stood at 27 as of 2026-12-07 (NSC: 25).
  - About 53% of 1998–2025 cases involved a child forgotten by a caregiver — [NoHeatStroke.org](https://www.noheatstroke.org); [NSC Injury Facts](https://injuryfacts.nsc.org/motor-vehicle/motor-vehicle-safety-issues/hotcars/).
- **E-bike/lithium-ion battery fires (NYC):**
  - Deaths fell from 18 (2023) to 6 (2024) to 1 (2025) — [FDNY](https://www.nyc.gov/site/fdny/news/03-25/fdny-commissioner-robert-s-tucker-significant-progress-the-battle-against-lithium-ion-battery-fires).
  - They then rose to about 8–9 in 2026, including four in one Bronx fire — [ABC7 NY, 2026](https://abc7ny.com/post/battery-deaths-injuries-rise-sharply-nyc-2026/20018407/) (preliminary).
- **Water and leak:** covered in the existing deep dive (insurer programmes such as Amica/Flume and LeakBot).

### Inferences
- **Workflow: "house-rules verdict" (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | HA power users; installers serving privacy-conscious households |
  | Decision | `noul` "notify now?" and `choice` "which household member / which action" over a JSON state (doors, presence, temperatures, leak sensors, calendar), applying a plain-English rules file |
  | Frequency | Event-driven, tens per day |
  | Cost of wrong call | Alert fatigue, or missed garage door / freezer / child gate |
  | Why local | HA users choose local by design; outages; no subscription |
  | Incumbents | HA rules/blueprints, local LLM agents (generative, slower, parse errors) |
  | Kev advantage | Calibrated P(yes) gives a tunable notify threshold; no JSON parse failures (per the existing report) |

  Weakness: hobbyist WTP; HA itself may ship equivalent features.
- **Inference:** Smoke/CO, hot-car presence and battery thermal runaway are single-signal or physics-threshold detections. The existing report's rule applies: TinyML or rules are the default for single-signal events. A verdict model could at most write the *post-event explanation* (for a landlord or insurer). Suppressing life-safety alarms would be a liability trap (opinion).

### Gaps
- I did not confirm which HA release (if any) officially ships llama.cpp, or whether HA exposes a typed-decision API.
- No data on what HA users pay for add-on hardware or software.
- No current (2020s) NFPA breakdown found for deaths linked to *disabled* alarms specifically.

## 3. Health and wellness wearables: what does the FDA boundary allow a local verdict to do?

### Takeaway
FDA's 6 January 2026 guidance widened what non-invasive wearables can do as "general wellness". Disease-specific alerts and continuous-signal clinical alerting remain device territory. WHOOP's warning letter shows that the *wording and framing* of a notification decides the regulatory status. An auditable, policy-bound local verdict could act as a compliance gate on wellness notifications (opinion).

### Cited Findings
- **What the guidance did:** FDA issued revised final General Wellness and Clinical Decision Support (CDS) guidances on 2026-01-06, superseding the 2019 and 2022 versions — [Faegre Drinker, Jan 2026](https://faegredrinker.com/en/insights/publications/2026/1/key-updates-in-fdas-2026-general-wellness-and-clinical-decision-support-software-guidance); [RAPS](https://www.raps.org/resource/fda-relaxes-oversight-of-general-wellness-devices.html).
- **Wellness wearables (per Faegre Drinker):**
  - Non-invasive wearables estimating metrics such as heart rate or blood glucose may qualify as general wellness if "intended solely for wellness purposes".
  - Notifications suggesting professional evaluation are allowed only if they "do not reference specific diseases or diagnostic thresholds".
  - Disease-specific alerts are not permitted.
  - Other summaries add that products are not general wellness when intended for "screening, diagnosis, monitoring, alerting, or management of a disease" — [King & Spalding](https://www.kslaw.com/Insights/Articles/fda-updates-general-wellness-and-clinical-decision-support-guidance-documents); [Jones Day](https://www.jonesday.com/de/insights/2026/01/a-relaxing-2026-fda-updates-general-wellness-and-clinical-decision-support-software-guidance).
- **CDS (per Faegre Drinker):**
  - Criterion 1 excludes software that processes "a pattern or signal from a signal acquisition system".
  - Software relying on "continuous or near-continuous measurements", "real-time or near-term predictions" or "emergent clinical scenarios" generally stays under FDA oversight.
  - Episodic vital signs are not treated as a "pattern".
  - New enforcement discretion applies where software gives a single clinically appropriate recommendation.
- **WHOOP:**
  - FDA's warning letter (2025-07-14) said WHOOP's Blood Pressure Insights was an uncleared device, and that BP estimation is not low-risk enough for the wellness policy — [FDA warning letter](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/whoop-inc-709755-07142025).
  - A follow-up FDA letter dated 2026-06-17 references WHOOP's changes to the feature and its labelling, consistent with the updated guidance — [FDA letter](https://fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/whoop-inc-709755-06172026) (contents read only via search summary).
  - A JMIR commentary says "medical-grade" marketing language likely sealed the outcome — [JMIR 2026](https://www.jmir.org/2026/1/e90882).
- **Medication adherence (spend context, older data):**
  - Non-optimised medication therapy cost an estimated $528.4B in 2016 dollars. The authors stress this is broader than non-adherence — [Watanabe et al., Ann Pharmacother 2018](https://pubmed.ncbi.nlm.nih.gov/29577766/).
  - Older non-adherence estimates run $100–289B a year — [review, 2012](https://pmc.ncbi.nlm.nih.gov/articles/3934668).
  - Better diabetes-drug adherence could avert 341,000 hospitalisations and save $4.7B a year — [Health Affairs, 2012](https://pubmed.ncbi.nlm.nih.gov/22869663/).

### Inferences
- **Workflow: "wellness notification gate" (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | Wearable and ring makers, sleep-tech firms |
  | Decision | On phone: `choice` among pre-approved, disease-free notification templates (or "suppress"), plus `noul` "does this output drift into disease monitoring?" |
  | Frequency | Per notification candidate; many per user per day |
  | Cost of wrong call | Warning letter / misbranding (WHOOP), or user alert fatigue |
  | Why local | Battery-friendly once per event; data stays on phone (health-data privacy); verdict is logged with the policy version for audit |
  | Incumbents | Hard-coded rules in each app |

  Kev's edge is that the policy is editable as questions. Risk: a regulator may view any algorithmic gate on physiological signals as part of the device function.
- **Inference:** Continuous bedside or wearable clinical alerting (arrhythmia, SpO2 desaturation) is a **device** use under Criterion 1. A Kev-based alert triager there means a 510(k)/De Novo path. Not a quick startup test.
- **Inference:** Medication adherence has huge aggregate cost, but the decision ("did they take it / should we nudge a caregiver?") is mostly a sensor event (pill-bottle opening), not a multi-signal judgement. Weak Kev fit.

### Gaps
- The FDA guidance texts were not opened directly; findings come from law-firm summaries.
- No source on whether FDA treats an algorithmic *notification filter* as part of a device.

## 4. Home care, assisted living and memory care: falls and wandering

### Takeaway
- **Spend:** falls and elopement are expensive, litigated harms with documented buying (radar fall systems, WanderGuard). Independent false-alarm data for radar and fall systems is essentially absent: vendor claims dominate and care homes still report false alarms.
- **Fit:** memory-care exit-risk verdicts and caregiver-paging triage fit a local, camera-free, auditable verdict. This extends the existing night-check idea from homes to facilities.

### Cited Findings
- **Cost of falls:**
  - CDC: more than $50B a year in older-adult fall medical costs, 75% paid by Medicare and Medicaid (2015 data) — [CDC At a Glance](https://CDC.gov/falls/pdf/CDC-DIP_At-a-Glance_Falls_508.pdf).
  - A later study put 2020 spending on non-fatal falls at $80.0B — reported via search summary, linked from [CDC stacks](https://stacks.cdc.gov/view/cdc/264309) / [PMC11705232](https://pmc.ncbi.nlm.nih.gov/articles/PMC11705232). I did not open either to confirm which holds the figure.
  - About 3 million older-adult fall ED visits a year and 38,000+ deaths in 2021 (same CDC sources).
- **Senior-living fall technology:**
  - A WTW guide (April 2026) lists accuracy and false positives as the main downside of optical and radar sensors — [WTW](https://edge.sitecorecloud.io/willistower8735-wtw7458-prode832-66e2/media/project/wtw-sites/wtwco/insights/2026/04/resident-fall-prevention-technologies-for-senior-living.pdf).
  - A UK care home using Vayyar radar "still experience some false alarms" — [Vayyar case study, 2026-04-02](https://vayyar.com/blog/elderly-care/how-sambrook-house-improved-resident-safety-with-vayyar-cares-falldetection-system/) (vendor).
  - Helpany radar claims 62–72% monthly fall reduction in Arizona communities — [KJZZ, 2026-12-15](https://www.kjzz.org/text/the-show/2026-12-15/founder-says-ai-powered-system-has-reduced-falls-up-to-72-in-arizona-assisted-living-facilities) (founder claim).
  - A University of Manchester briefing (November 2026) says detection tech should report PPV, false-alarm and missed-event rates — [Manchester](https://documents.manchester.ac.uk/display.aspx?DocID=81460).
  - A UC Davis-linked protocol notes practical evaluation protocols "remain scarce" — [eScholarship](https://escholarship.org/content/qt4x40q2pb/qt4x40q2pb.pdf).
- **Elopement:**
  - More than 1,100 of ~15,000 US nursing homes have been cited for serious elopement violations, 138 of them more than once — [ProPublica](https://www.propublica.org/article/maine-health-department-care-facilities-elopement) (date not confirmed).
  - In Utah, nearly 230 elopement incidents since 2019 across nursing homes and assisted living, including a death by drowning and a negligent-supervision lawsuit. A gerontologist says WanderGuard devices help but should not replace staffing — [Skilled Nursing News, 2026-01-26](https://skillednursingnews.com/2026/01/state-data-reveals-230-cases-of-older-adults-wandering-away-from-care-facilities-including-nursing-homes/).
  - A North Carolina memory-care elopement death settled for $1M — [NC Lawyers Weekly, 2024-02-15](https://nclawyersweekly.com/2024/02/15/resident-dies-after-leaving-memory-care-facility-1-million-settlement/).

### Inferences
- **Workflow: "exit-risk verdict" for memory care (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | Assisted-living / memory-care operator (director of nursing, risk manager); their liability insurer |
  | Decision | `score` 0–3 "needs a staff check now" and `choice` likely situation (resident near exit / door ajar / unusual hour / visitor-accompanied) over door contacts, BLE/UWB tags, mmWave presence, time and the resident's care-plan notes |
  | Frequency | Continuous; scoring on each door/zone event (dozens to hundreds per night per facility) |
  | Cost of wrong call | Missed: death, $1M-class settlements, CMS citations. False: alarm fatigue at already-understaffed night shifts |
  | Why local | HIPAA and resident dignity (no cameras in rooms); must work during Wi-Fi/WAN outages; a timestamped verdict with reasons is evidence of "adequate supervision" in litigation |
  | Incumbents | WanderGuard-type tag-and-door systems (rules), radar fall vendors (Vayyar, Helpany), virtual-sitting video |

  Weakness: incumbents could add rules; Kev needs fine-tuning on facility logs.
- **Inference:** The lack of independent false-alarm data is itself an opening. A product that *publishes* PPV and false-alarm rates per site, using calibrated probabilities, matches what the Manchester briefing asks for.

### Gaps
- No independent false-alarm rate found for any commercial radar fall product.
- No national count of elopement lawsuits or average settlement.
- No pricing found for WanderGuard-class systems or radar fall subscriptions.

## 5. Hospitals, clinics and pharmacy: alarm fatigue, virtual sitting, infection control, dispensing

### Takeaway
- **Alarm fatigue:** the pain is huge (72–99% of physiologic alarms are false; 88.8% in a landmark UCSF ICU study), but continuous-signal alarm triage is a regulated device function.
- **Virtual sitting:** a cheaper, faster-to-sell adjacency. The 1:1 sitter is replaced by video plus AI motion detection at roughly 1/8th the hourly cost. An on-premise verdict layer for "escalate this bed now?" plays to video privacy and "digital darkness" resilience.
- **Infection control and pharmacy:** measurable but with weak outcome evidence (hand hygiene) or very low baseline error rates (hospital dispensing).

### Cited Findings
- **Alarm fatigue (older data):**
  - In five adult ICUs over 31 days, 88.8% of 12,671 annotated arrhythmia alarms were false positives, among ~2.56M total alarms from 77 monitors — [Drew et al., PLoS One 2014](https://pmc.ncbi.nlm.nih.gov/articles/PMC4206416); [UCSF, Oct 2014](https://www.ucsf.edu/news/2014/10/119601/hospital-logs-staggering-25-million-alarms-just-month).
  - Reviews report false-alarm shares of 72–99% across studies — [StatPearls/NCBI](https://www.ncbi.nlm.nih.gov/books/NBK555522/) (undated edition).
- **ECRI 2026:** #1 is misuse of AI chatbots, #2 is "digital darkness" unpreparedness. Ranks 4–7 could not be confirmed because the brief is members-only — [ECRI, 2026-01-21](https://home.ecri.org/blogs/ecri-news/misuse-of-ai-chatbots-tops-annual-list-of-health-technology-hazards); [Fierce Healthcare](https://www.fiercehealthcare.com/health-tech/ecri-flags-misuse-ai-chatbots-top-health-tech-hazard-2026).
- **Virtual sitting:**
  - VA North Texas: $3.05 per virtual-sitting hour vs ~$26 per hour for 1:1 sitters — [HMP Global](https://www.hmpgloballearningnetwork.com/site/vht/commentary/how-north-texas-va-improved-patient-safety-and-reduced-costs-virtual-sitters) (date not shown).
  - St. Luke's: more than $1.5M saved in 2023, and some units cut 1:1 sitters by 73% — [Healthcare IT News, 2024](https://www.healthcareitnews.com/news/how-virtual-sitter-services-saved-st-lukes-15m-2023).
  - A fall with injury is associated with +$36,776 in cost (JAMA analysis of 8 hospitals, cited by HMP Global; original not opened).
  - Teladoc launched AI motion detection for bed safety, claiming staff can monitor ~25% more patients — [Fierce Healthcare](https://www.fiercehealthcare.com/telehealth/teladoc-launches-ai-motion-detection-solution-improve-patient-safety-hospital-beds) (vendor claim; date not shown).
  - AvaSure runs its AI virtual-care platform on Oracle Cloud and claims $20–30/hr costs cut to $2–3/hr — [Oracle blog](https://blogs.oracle.com/cloud-infrastructure/post/avasure-ai-virtual-care-platform-on-oci) (vendor).
- **Hand hygiene:**
  - A 2026 Markov model estimates each 10% rise in compliance averts ~7.5 HAIs per year per 100 beds (~$100k) — [PMC12892139](https://pmc.ncbi.nlm.nih.gov/articles/PMC12892139) (model, not trial).
  - A 2024 Chinese study found electronic monitoring cost-effective but HAI rates unchanged (1.39% vs 1.34%, p=0.562) — [BMC HSR, 2024](https://link.springer.com/article/10.1186/s12913-024-11591-y).
  - Critics say evidence linking electronic systems to HAI outcomes "remain[s] limited" — [ICHE commentary via Cambridge](https://www.cambridge.org/core/product/8134B2C71C8D752E57CD1B4E6820887C/core-reader) (date not shown).
- **Pharmacy:**
  - APhA (2024) cites a 1.5% overall dispensing error estimate (2018 meta-analysis), implying ~67.5M errors on ~4.5B prescriptions in 2022. Three-quarters of pharmacists rate their workload high or extremely high — [APhA policy paper, 2024](https://apha.org/-/media/Files/PDF/Policy/2024/20247PharmacyErrorsfinal125.pdf).
  - A Taiwanese hospital cut its dispensing error rate from 0.0063% to 0.0014% across three technology stages — [JMIR 2025](https://www.jmir.org/2025/1/e59220).

### Inferences
- **Workflow: on-prem virtual-sitter escalation triage (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | Hospital nursing operations / patient-safety lead |
  | Decision | `score` urgency and `choice` (bed exit imminent / patient pulling lines / visitor present / staff present / false trigger) over a vision front end's JSON (pose keypoints, bed-rail state, people count), the patient's fall-risk score and orders |
  | Frequency | Every motion event across 12–40 feeds per monitor tech |
  | Cost of wrong call | Missed: injurious fall, ~$36.8k (cited). False: monitor-tech overload |
  | Why local | Video never leaves the unit (HIPAA, staff unions); keeps working in a "digital darkness" event (ECRI #2) |
  | Incumbents | AvaSure (cloud on OCI), Teladoc, Care.ai-type ambient vendors |

  Regulatory status of such triage is unclear (see Gaps).
- **Inference:** Bedside physiologic alarm triage is a strong pain but fails Criterion 1 (continuous signals), so it would need clearance. Better left to monitor OEMs.
- **Inference:** Hand-hygiene and dispensing verification are mostly perception tasks (did a pump dispense / does the pill image match the NDC). A verdict model adds little over a classifier unless policy-heavy exceptions dominate.

### Gaps
- Whether AI virtual-sitter triage is FDA-regulated: no source found.
- ECRI 2026 hazards 4–7 unconfirmed.
- No retail-pharmacy error data from 2025–2026.

## 6. Retail stores: self-checkout, age verification, biometric law

### Takeaway
- **Self-checkout:** the best-evidenced retail pain. Losses run ~33% higher in stores with self-checkout and missed scans occur in 1–4.8% of transactions. Retailers cannot tell theft from error (estimates range 6–80%).
- **Fit:** a per-lane, policy-editable "intervene now / let pass / audit at exit" verdict fits Kev's typed output. Biometric law (BIPA settlements, Ring's state carve-outs) argues for keeping face-derived data out of the cloud.
- **Age verification:** UK alcohol law now allows certified digital IDs at self-checkout but **excludes facial age estimation**, which limits vision-based age verdicts.

### Cited Findings
- **ECR Retail Loss "Self-Checkout Loss Report 2026"** (University of Leicester, 39 retailers) — [University of Leicester, June 2026](https://le.ac.uk/news/2026/june/retail-loss-self-checkout); [Retail Customer Experience](https://www.retailcustomerexperience.com/news/self-checkout-shrink-problem-ongoing/):
  - shrink rises ~22% in the first year after self-checkout;
  - stores with self-checkout lose ~33% more than comparable stores;
  - missed scans occur in 1–4.8% of transactions, at ~€2.50 each;
  - walkaways have the highest loss per incident;
  - 54% of transactions go through self-checkout where it is available;
  - the theft share of non-scans is estimated anywhere from 6% to 80%.
- **NRF 2026 study** (66 companies, 143 brands): shoplifting incidents fell in 2025 while fraud and scams rose; gift-card and return fraud are top concerns. NRF no longer publishes an annual shrink dollar figure — [NRF press release](https://nrf.com/media-center/press-releases/retailers-see-fraud-schemes-evolve-as-shoplifting-declines-nrf-study-finds); [Retail Dive](https://www.retaildive.com/news/nrf-shoplifting-stabilizing-online-fraud-grows/826710/) (2026).
- **Self-checkout retreat:** a Toast survey of 340 SMB operators found self-checkout use fell from 43% (2025) to ~36% (2026) — [TechSpot](https://www.techspot.com/news/114106-retailers-pulling-back-self-checkout-after-years-theft.html?type=News) (via search summary).
- **Vendors entering self-checkout loss prevention:** Scandit — [Retail Times](https://retailtimes.co.uk/scandit-enters-loss-prevention-market-with-self-checkout-sco-solution/); Everseen — [Everseen blog](https://everseen.com/blog/retail-shrink-statistics) (vendor).
- **UK age verification:**
  - A Licensing Act 2003 amendment order lets retailers in England and Wales accept digital proofs of age from DVS-registered providers. Age estimation is excluded for alcohol. Self-service checkouts "must not be completely unsupervised" — [UK Gov digital identity blog, 2026-08-17](https://enablingdigitalidentity.blog.gov.uk/2026/08/17/how-digital-verification-services-can-be-used-to-support-alcohol-purchases/).
  - An earlier Home Office sandbox trialled facial age estimation at self-checkout — [Euronews, 2023-01-09](https://www.euronews.com/2023/01/09/trial-of-a-face-scanner-that-estimates-your-age-may-spell-the-end-of-being-idd-buying-alco).
- **Illinois BIPA activity in 2026:**
  - Charlotte Tilbury: $2.92M over virtual try-on face scans — [ClassAction.org, updated 2026-02-09](https://www.classaction.org/news/charlotte-tilbury-settles-bipa-class-action-for-2.92-million).
  - Seafood City Supermarket: $300K — [ClaimDepot](https://www.claimdepot.com/settlements/sfc-bipa-settlement) (final approval hearing 2026-06-17).
  - Neutrogena app: $4.7M — [Law360, Feb 2026](https://www.law360.co.uk/healthcare-authority/articles/2442949).
- **Ring:** opts out of Illinois, Texas and Portland for Familiar Faces (Section 1).

### Inferences
- **Workflow: self-checkout intervention arbiter (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | Grocery / big-box loss-prevention director, or self-checkout OEMs (Toshiba, NCR Voyix, Diebold) as an embedded module |
  | Decision | Per suspicious event: `choice` {interrupt now, silent flag for exit audit, let pass, call attendant for age check} and `noul` "likely deliberate?" over the vision/scale front end's JSON (item class seen vs scanned, weight delta, basket value, attendant availability, store policy) |
  | Frequency | Thousands of events per store per day |
  | Cost of wrong call | False interrupt: customer friction, abandoned baskets, accusation risk. Miss: €2.50+ per missed scan, more on walkaways |
  | Why local | Latency inside the scan flow; keeps camera-derived data on the lane (BIPA, GDPR); works during WAN loss. Per-call cloud cost is *not* the reason (existing report) |
  | Incumbents | Everseen, Scandit, Diebold/Toshiba vision add-ons |
  | Kev edge | Store-specific policy is editable as questions ("never interrupt under £5 unless repeat"), and calibrated probabilities let LP set intervention rates explicitly |

- **Inference:** Returns and return fraud (NRF's top concern) are a counter-verdict problem already covered by idea 2 in the existing report. Same shape, different buyer.
- **Inference:** Age verdicts from faces face legal exclusion in the UK (alcohol) and BIPA exposure in Illinois. A text verdict over a *digital ID token* plus attendant availability is legal but needs little ML.

### Gaps
- No public price per lane for vision self-checkout loss-prevention systems.
- No published false-interrupt rates from incumbents.
- The ECR report itself was not opened; figures come from press coverage. Authorship conflict: Hopkins vs Beck.

## 7. Restaurants and food prep

### Takeaway
Evidence is thin and vendor-dominated. Temperature and HACCP monitoring is mostly a sensor-plus-threshold problem. A verdict model's possible role is corrective-action judgement ("discard, re-heat, or log?") against the food code, which is low-frequency and low-WTP for small operators (opinion).

### Cited Findings
- Vendors assert that a cooler failing unnoticed for eight hours can cost more in lost stock than a year of monitoring — [SafetyCulture](https://safetyculture.com/topics/food-safety/restaurant-temperature-monitoring) (unsourced vendor claim).
- A failed inspection can cost "tens of thousands" with reinspection and closure — [Glacier Grid](https://www.glaciergrid.com/resources/research-and-impact/real-time-temperature-monitoring-restaurant-food-safety) (vendor).
- Automated monitoring may lower insurance rates on spoilage liabilities — [Fast Casual](https://www.fastcasual.com/articles/wrong-food-temps-whats-the-worst-that-could-happen) (trade press; date not shown).
- Toast's guide describes paper logs as the low-cost default — [Toast](https://pos.toasttab.com/vi-us/blog/on-the-line/temperature-log-sheet).
- A vendor whitepaper models the cost of an illness outbreak — [ComplianceMate, 2025](https://compliancemate.com/wp-content/uploads/2025/04/CM-Cost-of-Illness-Outbreak-Food-Safety-v1.0.pdf) (vendor).

### Inferences
- **Inference:** Chains already buy cloud HACCP platforms (Emerson, ComplianceMate, SafetyCulture). Kitchens are online, and the data is not sensitive. There is no strong local reason. **Deprioritise** (opinion).

### Gaps
- No independent cost comparison of digital vs paper HACCP.
- No food-safety incident cost data from 2025–2026.

## 8. Hotels and short-term rentals: noise, parties, smoking fees

### Takeaway
Probably the clearest "auditable verdict" pain in this sweep:
- **Smoking fees:** hotels charge $250–$567 on the strength of in-room sensors. Guests dispute them with timestamps showing empty rooms. Consumer press now advises chargebacks.
- **Noise and parties:** Airbnb banned indoor cameras (April 2024) but permits noise monitors in common areas, and distributes Minut sensors free.

A local verdict that fuses sensor, occupancy and HVAC/shower context into a defensible, timestamped record — without recording audio — fits Kev's strengths (inference).

### Cited Findings
- **Smoking fees** — [Checkbook, 2026-06-01, updated 2026-06-05](https://www.checkbook.org/national/consumers-notebook/articles/Hotels-In-Room-Smoking-Sensors-Falsely-Charge-Some-Guests-Hundreds-in-Fees-7990); [KOMO](https://komonews.com/news/consumer/why-hotels-in-room-smoking-sensors-falsely-charge-some-guests-hundreds-in-fees-travel-tips-las-vegas-consumer-protection-summer-travel-checkbook):
  - Fees of $250 to more than $560; the Venetian charged $566.90, the Pell Hotel (Hyatt) $500, M Social Times Square $500.
  - At M Social, the first sensor report showed smoking when no one was in the room, and a second report gave a different time. The hotel did not check key-card or camera records.
  - One guest suspects a hair dryer set off the alarm. Another guest's bank refunded the charge after a fraud report.
  - Vendors named: Rest ("field-tested algorithm") and Wynd (claims ">99% accuracy").
  - Checkbook says disputing is worthwhile.
- **Other coverage of disputed fees:**
  - [The Points Guy](https://thepointsguy.com/hotel/incorrect-hotel-room-smoking-fees-rest-sensor/?utm_section=ts) (Rest sensor; date not shown).
  - [WHDH 7 Investigates](https://whdh.com/7-investigates/7-investigates-hotel-guests-billed-500-for-smoking-they-say-never-happened/) (date not shown).
  - [AZ Big Media](https://azbigmedia.com/lifestyle/travel/the-machine-in-your-hotel-room-thinks-your-hairspray-is-a-vape/).
  - FreshAir case studies say credit-card companies accept its charts as evidence — [CSE Magazine](https://www.csemag.com/products/freshair-smoking-sensors/) (vendor).
- **Airbnb device rules and programmes:**
  - Indoor cameras banned under the April 2024 device policy; noise monitors permitted in common areas — [Hostfully, 2026](https://www.hostfully.com/blog/airbnb-noise-monitor/) (vendor blog; policy text not opened).
  - Airbnb and Minut give hosts in 60+ countries a free noise sensor plus three months' subscription, integrated with Airbnb messaging — [Airbnb newsroom](https://news.airbnb.com/airbnb-and-minut-collaborate-on-noise-prevention-support-for-hosts/) (date not shown).
  - Airbnb runs "anti-party technology" for New Year's Eve stays — [Airbnb newsroom](https://news.airbnb.com/airbnb-anti-party-technology-for-nye/).
  - Minut recommends thresholds of 75 dB by day and 70 dB at night — [Minut](https://www.minut.com/blog/airbnb-noise-monitor) (vendor).
  - Other products: Roomonitor (noise plus occupancy), NoiseAware, and Party Squasher (counts devices rather than listening) — [Hostfully](https://www.hostfully.com/blog/airbnb-noise-monitor/).

### Inferences
- **Workflow: "room-violation verdict with evidence" (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | Hotel GM / rooms division (brand-managed or independent), STR property managers (100+ units), and possibly card-dispute teams |
  | Decision | Per sensor trigger: `choice` cause {tobacco/cannabis smoke, vape, aerosol/hairspray, steam/shower, sensor fault} and `noul` "chargeable under policy given occupancy?" over the particulate/VOC time series, key-card/occupancy state, bathroom humidity, HVAC state and the posted policy. For STR: `score` party likelihood from dB envelope, Wi-Fi device count and booking size, without audio content |
  | Frequency | Per trigger: several per property per week; event-driven |
  | Cost of wrong call | False charge: chargeback, bad review, press. Miss: $250–$567 cleaning and room downtime, or party damage and neighbour complaints |
  | Why local | No audio or video can leave a guest room (Airbnb camera ban; wiretap and GDPR exposure); a verdict computed and signed at event time is stronger dispute evidence than a cloud chart |
  | Incumbents | FreshAir, Rest, Wynd (hotels); Minut, NoiseAware, Roomonitor (STR) — all cloud dashboards |

- **Inference:** This is the clearest case where *auditable reasoning* is itself the product. Hotels need to win disputes, and incumbents' single-sensor alerts are what lose them.

### Gaps
- No data on chargeback win/loss rates for smoking fees.
- No data on the share of guests disputing.
- No pricing for Rest/Wynd/FreshAir hotel contracts.
- No independent accuracy test of any smoking sensor.

## 9. Logistics, parcels and warehouses

### Takeaway
Package loss and damage is large in aggregate, but evidence quality is low (surveys and vendor estimates). Carriers do not publish damage rates. Delivery drivers' handhelds are online and the data is not sensitive. Local verdicts have weak reasons here except in no-signal locations and battery-limited devices (inference).

### Cited Findings
- **Package theft:**
  - Security.org (2026, 3,494 US adults): an estimated 47.7M victims in the past year and $7.7B in stolen goods. The average value of the most recent stolen package was $161, and fewer than 1 in 4 victims told the police — [Security.org 2026](https://security.org/package-theft/annual-report/).
  - Omnisend (2025): $12.8B lost on ~228M stolen packages. 62% of victims got a refund or replacement, costing retailers ~$7.9B — [Omnisend](https://www.omnisend.com/porch-pirates/); [Chain Store Age](https://chainstoreage.com/survey-package-theft-totaled-128-billion-2025). The two surveys use different methods.
- **Damage rates:**
  - No major US carrier publishes a loss or damage rate.
  - Vendor planning ranges: 2–4% of parcels damaged, 5–11% in rough handling, about 1% lost or damaged — [nShift, 2026-09-17](https://nshift.com/blog/parcel-damage-what-it-means-and-how-to-prevent-it); [Transportation Insight](https://transportationinsight.com/resources/lost-damaged-shipments-how-to-recover-the-1-that-erodes-profit/); [ShipAid](https://www.shipaid.com/blogs/ecommerce-shipping/what-percentage-of-ups-packages-are-lost-in-2026) (vendor estimates).

### Inferences
- **Inference:** The likely verdict is "proof-of-delivery/condition verdict": `choice` {left safe, at-risk location, visibly damaged, wrong address} from a photo classifier plus GPS plus delivery notes. Retailers need it for refund decisions (62% refunded). But it is easily done in the cloud, and the buyer (carrier or retailer) is online. Weak local reason (opinion).
- **Inference:** The warehouse "exception" verdict (damaged inbound, mislabel) is a better fit for a classifier with a rules engine. Kev's added value is policy-shaped exception routing. Medium-low.

### Gaps
- No primary carrier data on damage claims.
- No data on proof-of-delivery dispute volumes.
- I did not research warehouse exception handling costs.

## 10. Fleets, EV charging and micromobility

### Takeaway
- **Fleets:** the strongest *market-validated* signal. LightMetrics launched a cloud second-stage AI in April 2026 specifically to filter false dashcam alerts (claimed 94% → 99.1% precision). The privacy and labour backlash against driver-facing cameras is documented, as is a BIPA settlement against Lytx. An on-device second opinion is a plausible variant that cuts video upload and keeps driver video in the cab (inference).
- **EV charging:** 12% of public charging visits still fail, and most failures are out-of-service chargers. An on-charger fault verdict fits "works when offline".
- **Micromobility:** sidewalk detection is a perception task with modest evidence (22% less sidewalk time with feedback).

### Cited Findings
- **Fleet false alerts:**
  - LightMetrics ΦFP (announced 2026-04-21) is a cloud model that re-examines each edge-flagged event before managers see it. The vendor claims edge AI precision of ~94%, rising to 99.1% in early deployments. It sells via white-label telematics partners — [AAP/Cision release, 2026-04-21](https://www.aap.com.au/aapreleases/cision20260421ae39108/); [Automotive Fleet](https://www.automotive-fleet.com/10257223/lightmetrics-launches-cloud-ai-layer-to-reduce-false-driver-safety-alerts) (vendor claim, sample size unstated).
  - Geotab says too many low-value or false alerts make drivers tune them out — [Geotab](https://www.geotab.com/blog/dash-cam-program-guide/).
  - Motive says false positives waste review time and erode driver trust, and offers a Driver Privacy Mode — [Motive](https://gomotive.com/blog/motive-ai-dashcam-accuracy/) (vendor).
  - Unions frame driver-facing cameras as surveillance — [Automotive Fleet](https://www.automotive-fleet.com/articles/overcoming-driver-resistance-to-in-cab-cameras) (date not shown).
  - Lytx settled an Illinois BIPA class action over in-cab cameras, paying each driver about $650–$850 — [FreightWaves](https://www.freightwaves.com/news/drivers-settle-class-action-with-lytx-over-in-cab-surveillance-data-gathering) (date not confirmed).
- **EV charging:**
  - J.D. Power's 2026 EVX Public Charging Study (2026-08-12): failed ("non-charge") visits fell to 12% from 14%, a record low. Reliability is the top reason shoppers reject EVs — [via GCN](https://gcn.com/public-fast-chargers-hit-percent-failure/); [ECM](https://www.ecmweb.com/electric-vehicles/news/55398458/public-ev-charging-reliability-improves-as-newer-fast-charging-networks-raise-the-bar) (J.D. Power primary release not opened).
  - In 2025, J.D. Power said 60% of failed visits were caused by a charger out of service or malfunctioning — [J.D. Power 2025 release](https://www.jdpower.com/business/press-releases/2025-us-electric-vehicle-experience-evx-public-charging-study).
  - Plug In America's 2026 survey: 52.4% of non-Tesla owners hit a broken charger in the past year (different method).
  - A UK EV charger lost its smart features after its app was discontinued in November 2025 — [Irish Times, 2026-01-29](https://www.irishtimes.com/technology/2026/01/29/smart-home-becomes-a-harder-sell-when-device-makers-arbitrarily-pull-the-plug).
- **Micromobility:**
  - Santa Monica study (100 Spin scooters): camera-based audio feedback cut sidewalk riding time by 22% and distance by 20% — [UW / USDOT ROSAP](https://rosap.ntl.bts.gov/view/dot/67553) (date not confirmed; likely 2022–2023).
  - Lime built camera-based sidewalk detection; Voi, Spin and Zipp piloted Drover AI and Luna. GPS-based operators say CV is "just not there yet" — [TechCrunch, 2022-07-13](https://techcrunch.com/2022/07/13/lime-has-built-its-own-camera-based-sidewalk-detection-technology/); [TechCrunch, 2021-09-10](https://techcrunch.com/2021/09/10/advanced-rider-assistance-systems-tech-spawned-by-the-politics-of-micromobility) (older data).
  - No city mandate found.

### Inferences
- **Workflow: in-cab "second-opinion" verdict before upload (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | Video-telematics OEMs/white-labellers (LightMetrics's channel is the model); mid-size fleets via their telematics provider |
  | Decision | Per edge-flagged event: `noul` "coachable/real risk?" and `choice` event type {phone use, drowsiness, tailgating, harsh brake justified by cut-in, false trigger} over DMS/ADAS detector outputs, IMU, speed, road type, weather, HOS state and fleet policy text |
  | Frequency | Dozens to hundreds of events per vehicle per week (estimate) |
  | Cost of wrong call | False: driver distrust, union grievances, wasted manager review. Miss: crash liability |
  | Why local | Avoids uploading driver-facing video for events that are dismissed (BIPA/GDPR; the Lytx settlement); works in dead zones; filters *before* cellular upload. Bandwidth saving is an unquantified estimate |
  | Incumbents | LightMetrics ΦFP (cloud), Motive/Samsara/Lytx/Netradyne in-house models |

  Kev-0.8B (~0.6 s on a phone GPU) is fast enough post-event, but dashcam SoCs may lack 2–4 GB of spare RAM (inference).
- **Workflow: on-charger fault verdict (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | Charge-point operators (CPOs), O&M contractors |
  | Decision | `choice` fault class {payment terminal, connector/cable, power module, comms, vehicle-side} and `noul` "truck roll needed vs remote reset?" over OCPP error codes, temperatures, session history and firmware state |
  | Frequency | Per failed session or error burst |
  | Cost of wrong call | Wasted truck rolls; downtime (12% failed visits; 60% out of service) |
  | Why local | Chargers often *lose connectivity when failing*, so diagnosis that must reach the cloud is least available when needed (inference) |
  | Incumbents | CPO NOC dashboards, ChargerHelp-type O&M (not researched) |

  The chargers' embedded hardware may not fit Kev, so a site gateway may be needed.
- **Inference:** Micromobility sidewalk and parking compliance is perception-dominated, and operators are financially weak. Low priority.

### Gaps
- No data on cellular upload cost per dashcam event, or the share of events dismissed by managers.
- No CPO truck-roll cost or share of remote-resolvable faults.
- No RAM/NPU headroom data for current dashcam SoCs.

## 11. Schools, public safety and venues

### Takeaway
AI weapons detection is a cautionary market: FTC action against Evolv (2024), lawsuits over Omnilert's chip-bag false alarm (filed 2026-11-17), and a missed gun at Antioch (2025). Yet states are pushing mandates. In the EU, emotion inference in workplaces and schools has been banned since February 2025. For a small text-only verdict model this is high liability with little edge. **Avoid as a lead market** (opinion).

### Cited Findings
- **Omnilert (Baltimore County):**
  - In October 2025, an Omnilert alert at Kenwood High mistook a chip bag for a gun, and police detained and searched students — [CBS Baltimore](https://www.cbsnews.com/amp/baltimore/news/false-alarm-gun-detection-kenwood-maryland-artificial-intelligence-review).
  - Students sued Omnilert, the county, the school board and officers on 2026-11-17 — [TechRepublic](https://www.techrepublic.com/article/news-omnilert-false-ai-gun-alert-lawsuit/).
- **Pattern and policy:**
  - Districts report repeated false alarms on notebooks, instrument cases and water bottles. Lawmakers in at least three states are weighing entrance-scanner mandates, and no federal agency tracks use — [Education Week, March 2026](https://www.edweek.org/leadership/states-push-ai-weapons-detection-as-part-of-school-safety/2026/03); [AZFamily, 2026-08-27](https://www.azfamily.com/2026/08/27/can-ai-keep-schools-safe-false-alarms-blind-spots-raise-doubts/).
  - At Antioch High (Nashville, January 2025), the system missed the gun because the shooter was too far from the cameras — [Yahoo/News](https://www.yahoo.com/news/ai-technology-supposed-detect-guns-170047632.html).
- **Evolv:** the FTC (November 2024) alleged deceptive claims and barred unsupported detection claims. Some K-12 customers on multi-year contracts may cancel; 800+ schools in 40 states use Evolv — [FTC press release, Nov 2024](https://www.ftc.gov/news-events/news/press-releases/2024/11/ftc-takes-action-against-evolv-technologies-deceiving-users-about-its-ai-powered-security-screening).
- **EU AI Act Article 5(1)(f):**
  - Bans AI inferring emotions in workplaces and education institutions from 2025-02-02, except for medical or safety reasons. Fines reach €35M or 7% of turnover — [artificialintelligenceact.eu](https://artificialintelligenceact.eu/prohibited-ai-practices-under-the-ai-act/).
  - Text-based (non-biometric) emotion inference falls outside the ban, per FPF's analysis — [FPF](https://fpf.org/blog/red-lines-under-eu-ai-act-unpacking-the-prohibition-of-emotion-recognition-in-the-workplace-and-education-institutions/).

### Inferences
- **Inference:** The only defensible verdict role here is a *human-review prioritiser with explanation*, ordering alerts for an operator, and incumbents already claim "human in the loop". Liability is asymmetric and lawsuits now name vendors.
- **Inference:** Crowd-density and venue triage were not researched in depth. They are also perception-led and safety-critical.

### Gaps
- Crowd safety, venue emergency triage and 911/dispatch decisions were not researched (time budget).
- No quantitative false-alarm rate published by any school weapons-detection vendor was found.

## 12. Accessibility devices and personal "judge, don't chat" assistants

### Takeaway
Offline, on-device visual assistance for blind and low-vision users moved from research to product in 2026: Envision + Arm + Google run scene description offline with Gemma. Open-source local-first glasses (OpenGlass, ACL 2026) and Raspberry Pi offline glasses exist. A typed verdict ("is this my 8 am pill?", "is this the right bus?", "is this expired?") is a narrower, more reliable product than free-form description. Funding comes via assistive-tech budgets rather than consumers (inference).

### Cited Findings
- Envision, Arm and Google: scene description runs on-device without internet, using a Gemma model, for "low-connectivity or no-connectivity environments" — [Envision blog, April 2026](https://www.letsenvision.com/blog/envision-arm-and-google-are-bringing-powerful-visual-ai-on-device).
- OpenGlass: an open-source, privacy-oriented, local-first system for blind and low-vision users. The glasses capture video and a nearby consumer device runs the VLM; it is an ACL 2026 system demo — [ACL Anthology 2026](https://aclanthology.org/2026.acl-demo.82/).
- Offline smart glasses on a Raspberry Pi (object detection, text recognition, currency identification); the source describes offline low-cost solutions as rare — [STIAS](https://www.stias.ac.za/public-lectures-seminars/ai-powered-smart-glasses-for-the-visually-impaired/) (date not shown).
- A review of 2023–2026 assistive tech calls Envision Glasses strong because they work offline ("instant, private"), with premium price as a drawback — [Disability World](https://disabilityworld.org/articles/assistive-tech-for-blind-people-2026).

### Inferences
- **Workflow: offline "right item?" verifier (opinion)**

  | Element | Detail |
  |---|---|
  | Buyer | Blind/low-vision users via assistive-tech funding (VA, vocational rehab, NHS/insurers); OEMs (Envision, Aira) as a licensed module |
  | Decision | `noul` "is this the item I asked for / the dose due now?" and `choice` among candidates, over OCR text, barcode/NDC, colour and shape labels, plus the user's medication schedule or shopping list |
  | Frequency | Several times per day per user |
  | Cost of wrong call | Wrong medication; wrong product. Calibrated "unsure → ask a human" is the safety feature |
  | Why local | No connectivity in stores and transit; medication lists are health data; latency |
  | Incumbents | Envision, Seeing AI, Be My Eyes (human volunteers, cloud AI), Aira (paid human agents) |

- **Inference:** "Judge, don't chat" personal assistants generalise this. Typed verdicts with confidence suit voice-first and limited-attention contexts (glasses, cars, kitchens), where a yes/no/unsure answer beats a paragraph.

### Gaps
- No market sizing or reimbursement data for assistive-tech purchases.
- No accuracy data for offline medication identification.
- Be My Eyes / Aira 2026 offline capabilities not researched.

## 13. Which idea seeds look strongest? (all opinion)

### Takeaway
**Opinion:** Rank 1 is the hotel/STR room-violation verdict: an auditable-evidence pain, a privacy law that forces local processing, and live disputes. Rank 2 is the fleet in-cab second opinion: a vendor launched a cloud version in 2026, which proves demand. Rank 3 is the memory-care exit-risk verdict, which extends the existing care idea to a facility buyer. Avoid lead positions in school/public-safety detection, smoke/CO alarm logic and continuous clinical alarm triage.

### Cited Findings
- Hotel smoking-fee disputes and sensor timestamp errors — [Checkbook, 2026-06-01](https://www.checkbook.org/national/consumers-notebook/articles/Hotels-In-Room-Smoking-Sensors-Falsely-Charge-Some-Guests-Hundreds-in-Fees-7990).
- Cloud second-stage false-alert filter for fleets — [LightMetrics, 2026-04-21](https://www.aap.com.au/aapreleases/cision20260421ae39108/).
- Elopement incidents and litigation — [Skilled Nursing News, 2026-01-26](https://skillednursingnews.com/2026/01/state-data-reveals-230-cases-of-older-adults-wandering-away-from-care-facilities-including-nursing-homes/).
- Self-checkout loss data — [University of Leicester / ECR, June 2026](https://le.ac.uk/news/2026/june/retail-loss-self-checkout).
- EV charging failures — [J.D. Power 2025](https://www.jdpower.com/business/press-releases/2025-us-electric-vehicle-experience-evx-public-charging-study); 2026 figures via [GCN](https://gcn.com/public-fast-chargers-hit-percent-failure/).
- FDA wellness notification boundary — [Faegre Drinker, Jan 2026](https://faegredrinker.com/en/insights/publications/2026/1/key-updates-in-fdas-2026-general-wellness-and-clinical-decision-support-software-guidance).
- Home Assistant scale — [OHF annual report, 2026-06-11](https://www.openhomefoundation.org/assets/documents/annual-report-2025-11-jun-2026.pdf).
- Offline visual assistance — [Envision, April 2026](https://www.letsenvision.com/blog/envision-arm-and-google-are-bringing-powerful-visual-ai-on-device).
- Virtual sitter economics — [HMP Global](https://www.hmpgloballearningnetwork.com/site/vht/commentary/how-north-texas-va-improved-patient-safety-and-reduced-costs-virtual-sitters).

### Inferences
**Idea seeds — OPINION. Format: product | buyer | decision | why local | incumbents | cheapest test.**

1. **Room-violation evidence verdict (hotels / STR)**
   - **Product:** a sensor hub or firmware module that issues a signed, timestamped verdict on smoke/vape/party events, with occupancy and HVAC context and no audio kept.
   - **Buyer:** hotel GMs and rooms directors, STR managers with 100+ units.
   - **Decision:** `choice` cause (tobacco / vape / aerosol / steam / fault); `noul` "chargeable under posted policy given occupancy?"; `score` party likelihood.
   - **Why local:** no audio or video may leave guest rooms (Airbnb camera ban); evidence is computed at event time for card disputes.
   - **Incumbents:** FreshAir, Rest, Wynd, Minut, NoiseAware, Roomonitor.
   - **Cheapest test:** interview 10 hotel GMs and 5 STR managers on fee-dispute volume and losses, then replay 100 exported sensor logs plus key-card data through Kev-4B against the vendor's own alert.
2. **In-cab second-opinion verdict (fleets)**
   - **Product:** an on-device filter that re-scores dashcam AI events before upload or manager review.
   - **Buyer:** video-telematics white-labellers and OEMs, and mid-size fleets through them.
   - **Decision:** `noul` "coachable risk?"; `choice` event type incl. "false trigger".
   - **Why local:** dismissed driver-facing video never leaves the cab (BIPA/GDPR; Lytx); works in dead zones; saves upload (unquantified).
   - **Incumbents:** LightMetrics ΦFP (cloud), Motive, Samsara, Lytx, Netradyne in-house.
   - **Cheapest test:** get 1,000 labelled events from a small fleet or open dataset and compare Kev-4B on event metadata alone against raw edge alerts on precision/recall; ask 3 telematics resellers whether an on-device filter is licensable.
3. **Memory-care exit-risk verdict**
   - **Product:** a camera-free facility hub scoring door, zone and presence events against each resident's care plan.
   - **Buyer:** assisted-living / memory-care operators and their liability insurers.
   - **Decision:** `score` "needs staff check now" (0–3); `choice` situation.
   - **Why local:** HIPAA and dignity (no cameras); WAN outages; litigation-grade supervision log.
   - **Incumbents:** WanderGuard-type tag/door systems, Vayyar, Helpany, virtual-sitting video.
   - **Cheapest test:** shadow-run on one facility's existing door/tag logs for 2 weeks and compare pages against the night-shift incident log; ask the operator's insurer whether a verdict log affects premiums.
4. **Self-checkout intervention arbiter**
   - **Product:** a lane-side policy engine on top of existing vision/scale detectors.
   - **Buyer:** grocery loss-prevention directors, or self-checkout OEMs as an embedded module.
   - **Decision:** `choice` {interrupt, flag for exit audit, let pass, attendant age check}; `noul` "likely deliberate?".
   - **Why local:** in-flow latency; camera-derived data stays on the lane (BIPA/GDPR); works during WAN loss. Not cost.
   - **Incumbents:** Everseen, Scandit, Toshiba/NCR Voyix/Diebold add-ons.
   - **Cheapest test:** with one independent grocer, log 2 weeks of self-checkout exceptions and attendant actions, then show LP staff Kev's calibrated verdicts against their own calls.
5. **On-charger fault verdict**
   - **Product:** a gateway or firmware module that classifies charger faults and decides "remote reset vs truck roll".
   - **Buyer:** charge-point operators and O&M contractors.
   - **Decision:** `choice` fault class; `noul` "truck roll needed?".
   - **Why local:** chargers often lose connectivity when failing; site-level autonomy.
   - **Incumbents:** CPO NOC dashboards, O&M service firms (not researched).
   - **Cheapest test:** obtain 3 months of OCPP logs and work orders from one small CPO, then measure how many truck rolls Kev would have avoided at a fixed miss rate.
6. **Wellness-notification compliance gate**
   - **Product:** an on-phone verdict layer that selects or suppresses wellness notifications against a written FDA-aligned policy and logs the policy version.
   - **Buyer:** wearable, ring and sleep-tech makers.
   - **Decision:** `choice` among pre-approved disease-free templates or suppress; `noul` "drifts into disease monitoring?".
   - **Why local:** health data stays on the phone; per-notification audit trail.
   - **Incumbents:** hard-coded rules per app; regulatory consultants.
   - **Cheapest test:** interview 5 wearable product/regulatory leads about the WHOOP letters, and prototype on 200 sample notifications reviewed by a regulatory lawyer.
7. **Virtual-sitter escalation triage (on-prem)**
   - **Product:** a unit-level server that scores bed-exit and line-pull events from existing camera feeds, keeping video on-prem.
   - **Buyer:** hospital nursing operations and patient safety.
   - **Decision:** `score` urgency; `choice` situation incl. "staff present / false trigger".
   - **Why local:** HIPAA and staff-privacy concerns; resilience in a "digital darkness" event (ECRI #2).
   - **Incumbents:** AvaSure (cloud on OCI), Teladoc, ambient-AI vendors.
   - **Cheapest test:** confirm the FDA status with a regulatory adviser first, then interview 5 virtual-sitting programme managers about monitor-tech alert load.
8. **Offline "right item?" verifier for blind/low-vision users**
   - **Product:** an app or glasses module that answers yes/no/unsure from OCR/barcode against the user's medication schedule or list.
   - **Buyer:** assistive-tech funders (VA, vocational rehab) and OEMs such as Envision/Aira.
   - **Decision:** `noul` "this is the item/dose due now?"; `choice` among candidates.
   - **Why local:** offline in stores and transit; medication data is private; latency.
   - **Incumbents:** Envision (now on-device), Seeing AI, Be My Eyes, Aira.
   - **Cheapest test:** a phone prototype using an existing OCR plus Kev-0.8B on 50 household medications, tested with 5 users recruited through a blindness organisation.
9. **Home Assistant "house-rules" judgement add-on**
   - **Product:** an open-source HA integration that serves Kev locally, plus an optional paid preconfigured hub.
   - **Buyer:** HA prosumers and privacy-focused installers.
   - **Decision:** `noul` "notify now?"; `choice` whom to notify / which action, against a plain-English rules file.
   - **Why local:** HA's local-first user base; outages; no subscription.
   - **Incumbents:** HA rules and blueprints; local LLM agents (Ollama / llama.cpp).
   - **Cheapest test:** publish the integration on GitHub/HACS and measure installs and retained users over 30 days. A low-cost distribution and learning channel, not a revenue test.

**Anti-seeds (opinion):**
- Do not lead with school/venue weapons triage: FTC and litigation exposure.
- Do not let Kev gate smoke/CO alarms: UL-listed life safety.
- Do not lead with continuous bedside alarm triage: FDA device under CDS Criterion 1.
- Do not build biometric emotion inference for EU schools or workplaces: banned since 2025-02-02.

### Gaps
- None of the seeds has a confirmed WTP figure. Each "cheapest test" exists to get one.
- For all seeds, Kev's out-of-domain accuracy (0.652 for 0.8B) means fine-tuning on the buyer's own labelled events is a prerequisite (existing report). No domain-specific Kev results exist.
- Not researched for time: crowd/venue safety, 911 triage, child-safety wearables, CO detectors, hospitality housekeeping, warehouse exception costs, pharmacy will-call workflows.
