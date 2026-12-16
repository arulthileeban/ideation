# Health, assistive and care gadgets (1996–2026) that were ahead of their time: could modern AI revive them?

*Research notes compiled 2026-12-16 (status cut-off 2026-12-16). Budget used: 25 web searches plus 14 page fetches (2 returned 404). Pages with no visible publish date are marked "undated, accessed 2026-12-16". Where a fact comes only from a search-result snippet and not a fetched page, it says "(per search snippet)". Buyer tags: **CONSUMER** (patient or family pays or chooses) and **BUSINESS** (hospital, care home, insurer, employer, government agency), with the buyer role named. Cause tags: **[AI-fixable: …]** or **[Not AI-fixable: …]**. Every AI-fit and crowding rating below is **my opinion**, and labeled that way.*

## Key Question 1: Which assistive or care devices were limited mainly by perception or conversation quality that modern AI now handles?

### Takeaway
The clearest perception- or conversation-limited cases are:
- visual interpreters for blind and low-vision people (OrCam MyEye, Aira)
- hearing aids in noisy rooms (rule-based sound classifiers, now deep neural networks)
- companion robots (PARO and Pepper, now ElliQ running on an LLM)
- fall detection (wearable alert buttons, now AI video in memory care)
- the voice quality of speech-generating devices

The strongest piece of evidence cuts against reviving the old devices. OrCam said itself in July 2024 that language-model image processing made further low-vision device development "unnecessary", and it shut its glasses unit. In most of these cases AI is reviving the *function* on general-purpose hardware (phones, $299–$699 glasses) or inside incumbents (Phonak), not reviving the dedicated gadget.

### Cited Findings

#### A. Candidate inventory (21 entries: 20 devices or device families, plus Be My Eyes as the AI-era reference)

**1. OrCam MyEye (OrCam Technologies, Israel). CONSUMER (blind and low-vision individuals); BUSINESS/government (state vocational-rehab agency as distributor)**
- Years: OrCam MyEye launched in 2013 and went on commercial sale in 2015. MyEye 2.0 debuted in December 2017. — [Wikipedia: OrCam device, undated, accessed 2026-12-16](https://en.wikipedia.org/wiki/OrCam_device)
- Status: In July 2024 OrCam closed its "glasses department" in its third round of layoffs that year, leaving "several dozen employees" from a peak of about 400, and moved its focus to its hearing product, OrCam Hear. — [Calcalist, 2024-07-28](https://www.calcalistech.com/ctechnews/article/hy0rv6qya)
- Status, continued: Later reporting describes OrCam selling off its remaining vision inventory while finishing a hearing-aid product, amid more layoffs (article date not shown). — [Calcalist, undated](https://calcalistech.com/ctechnews/article/rkp8w111nyg)
- Status, continued: An investor dispute involving co-founders Shashua and Aviram reportedly blocked a recovery plan (dated March 2025 per search snippet). — [Globes, ~2025-03](https://en.globes.co.il/en/article-1001504646)
- I found no official OrCam status statement for 2026.
- Price and who paid: "$4000 and $6000 (USD)" retail as of July 2023. A 2016 marketing deal with the California Department of Rehabilitation qualified blind and visually impaired state residents. — [Wikipedia, accessed 2026-12-16](https://en.wikipedia.org/wiki/OrCam_device)
- Demand was real: before its IPO plans stalled, OrCam had approached a revenue run rate of "$100 million". — [Calcalist, 2024-07-28](https://www.calcalistech.com/ctechnews/article/hy0rv6qya)
- Why it failed:
  - Company statement: "The technological progress in image processing by language models makes the need for further development of the Low Vision products unnecessary". Generative AI tools on smartphones that do similar jobs to its reader "harmed its bottom line". **[AI made it obsolete. It did not revive it.]** — [Calcalist, 2024-07-28](https://www.calcalistech.com/ctechnews/article/hy0rv6qya)
  - **[Not AI-fixable: price; business model; execution (layoffs end-2022, ~50 in early 2024, 100 in June 2024)]** — [Calcalist, 2024-07-28](https://www.calcalistech.com/ctechnews/article/hy0rv6qya)

**2. Aira (visual-interpreter service, originally device-plus-service). CONSUMER (subscription); business model not verified in this pass**
- Google DeepMind says it partnered with Aira to "develop and refine" Project Astra for blind and low-vision users. — [Google DeepMind Project Astra page, undated, accessed 2026-12-16](https://deepmind.google/models/project-astra/)
- Aira added Astra to its Aira Explorer app as the "Aira AI Visual Interpreter". Access is through a Trusted Testers waitlist, every Aira AI session is monitored by a human visual interpreter, users can ask for human review through "Aira Verify", and the service keeps no session memory. — [Aira Project Astra page, undated, accessed 2026-12-16](https://aira.io/projectastra)
- Google I/O 2025 coverage showed Astra helping low-vision users (per search snippet). — [Yahoo Tech, 2025](https://tech.yahoo.com/ai/articles/everything-know-project-astra-202010713.html)
- **[AI-fixable: scene description; cost of human interpreter minutes]**. The human-in-the-loop safety layer is still kept.

**3. Be My Eyes / Be My AI (2015 volunteer app; GPT-4-based "Be My AI" from 2023). CONSUMER (free). This is the AI-era reference point**
- OpenAI case study on Be My Eyes. — [OpenAI, undated](https://openai.com/index/be-my-eyes)
- University of Maryland "Say It My Way" study:
  - Design: 11 blind participants, lab session plus 10 days of daily use.
  - Answers ran more than 10 times longer than users' questions, and more than half of participants found the default full-image description a significant problem.
  - Limits: judging distance, tracking change over time, framing images without sight, and guidance on camera position.
  - [Digital Trends, date not captured](https://digitaltrends.com/cool-tech/ai-apps-blind-users-umd-study)
- A 14-participant study found Be My AI enriches visual interpretation but "occasionally produces AI hallucinations", and users made up for this with their own memory and inference. — [arXiv 2407.08882, Jul 2024](https://arxiv.org/html/2407.08882v1)
- Further work covers how blind users verify and contest AI errors ([arXiv 2408.06546, Aug 2024](https://arxiv.org/pdf/2408.06546)) and interviews with 14 visually impaired users of large multimodal models ([arXiv 2502.16098, Feb 2025](https://arxiv.org/html/2502.16098v1)).
- Be My Eyes volunteers can now describe scenes captured by smart-glasses cameras. — [AFP via Philstar, 2026-01-06](https://www.philstar.com/gadgets/2026/01/06/2499119/smart-glasses-find-purpose-among-blind-users)

**4. eSight electronic low-vision glasses (eSight, Toronto; site branding now "eSight by Gentex"). CONSUMER; payer often the VA (government), occasionally an employer group plan**
- Price and who paid:
  - An older article put eSight at $9,995, not covered by insurance. — [Fox News, date not captured](https://www.foxnews.com/health/smart-eyeglasses-bring-sight-to-visually-impaired)
  - Coverage expanded at VA hospitals in 2022. — [Military Times, 2022-09-02](https://www.militarytimes.com/news/2022/09/02/vision-enhancing-eyewear-soon-to-be-readily-available-at-va-hospitals/)
  - eSight says "Many Department of Veterans Affairs (VA) offices cover eSight Go—and cover it at 100% of the cost". — [eSight Go page, undated, accessed 2026-12-16](https://esighteyewear.com/esight-go/)
  - One AT&T CarePlus/UnitedHealthcare group plan reimburses assistive smart glasses up to $6,000 per lifetime. — [NE Low Vision, undated](https://nelowvision.com/insurance-coverage-for-smart-glasses/)
  - Original Medicare generally excludes electronic low-vision aids (low-quality retailer blog; treat as indicative). — [Florida Reading blog, undated](https://floridareading.com/blogs/news/best-low-vision-device-insurance-coverage-options-top-recommendations-for-medicare-medicaid-and-private-plans)
- Current product: eSight Go offers up to 24x magnification, a 45° field of view and up to 3 hours of use. Its page lists no AI features such as OCR or object recognition. Gentex appears only in the footer logo. — [eSight Go page, accessed 2026-12-16](https://esighteyewear.com/esight-go/)
- Why it stayed niche: **[Not AI-fixable: price; reimbursement (outside VA); battery and form factor; sensor physics (magnification only helps people with residual vision)]**. **[AI-fixable but secondary: OCR and scene description could be bolted on]**.

**5. Smart canes: UltraCane (UK) and WeWALK (Turkey). CONSUMER (blind individuals; also sold through RNIB, a UK charity retailer)**
- WeWALK Smart Cane 2 (CES 2025):
  - TechCrunch: Smartcane 2 costs $850; Smartcane+ 2 costs $1,150 and adds a "voice-controlled assistant". Both detect ground-level and overhead obstacles and pair with a phone. — [TechCrunch, 2025-01-10](https://techcrunch.com/2025/01/10/these-startups-are-making-smarter-canes-for-people-with-visual-impairments)
  - Alternative launch pricing was $850 plus $4.99 a month for the assistant, or a one-time $1,150 (per search snippet). — [NewsBytes, Jan 2025](https://www.newsbytesapp.com/news/science/wewalk-unveils-smart-cane-2-with-ai-features-at-ces/story)
  - WeWALK lists "ChatGPT Integration" as a feature. — [wewalk.io, undated](https://wewalk.io/en/product)
  - UK price is £1,018.80 (£849 ex VAT). — [RNIB shop, accessed 2026-12-16](https://shop.rnib.org.uk/products/wewalk-smart-cane-2-ai)
  - A May 2026 AppleVis post says the AI add-on costs £50 a year (per search snippet). — [AppleVis forum, ~2026-05](https://applevis.com/forum/assistive-technology/wewalk-smart-cane-2-comprehensive-upgrade-enhanced-mobility-independence)
- TechCrunch notes that canes "haven't benefited much from" tech-industry accessibility advances. — [TechCrunch, 2025-01-10](https://techcrunch.com/2025/01/10/these-startups-are-making-smarter-canes-for-people-with-visual-impairments)
- UltraCane: no source retrieved; see Gaps.

**6. PARO therapeutic robot seal (Takanori Shibata / AIST, Japan). BUSINESS (care homes, hospitals); some CONSUMER**
- Regulatory: FDA certified PARO as a "biofeedback medical device" in 2009 ([IEEE Xplore paper, date not captured](https://ieeexplore.ieee.org/document/6218158)). It is described as an FDA Class II device ([UCF, 2023](https://www.ucf.edu/news/social-work-researchers-to-study-how-animal-robots-can-help-older-adults/)).
- Reimbursement: PARO's inventor says it can be prescribed for biofeedback therapy in the US and that insurers such as Medicare "can" reimburse it. — [MIT AgeLab blog, undated](https://agelab.mit.edu/caregiving-and-well-being/blog/takanori-shibata-paro-inventor-presents-agelab). I found no CMS coverage decision or billing code (see Gaps).
- Evidence the problem is real:
  - A 2017 cluster-RCT in long-term care compared PARO with a look-alike plush toy and with usual care for dementia symptoms. — [PubMed 28780395, 2017](https://pubmed.ncbi.nlm.nih.gov/28780395/)
  - A cost-effectiveness analysis looked at reduced agitation and medication. — [PALTC, undated](https://paltc.org/news-media/cost-effectiveness-using-paro-therapeutic-robotic-seal-reduce-agitation-and-medication)
  - A French cost-utility RCT is registered. — [NCT04941222](https://clinicaltrials.gov/study/NCT04941222)
- Field ethnography in Japan:
  - PARO was well received at first. Then one resident tried to remove its fur, another became so attached she refused meals and bed without it, and it did not reduce repetitive behavior in severe dementia. — [MIT Technology Review (James Wright), 2023-01-09](https://www.technologyreview.com/2023/01/09/1065135/japan-automating-eldercare-robots)
  - **[Not AI-fixable: clinical validation; reimbursement; staff workload]**
  - PARO's value is non-verbal and tactile, so adding conversation is of uncertain value (my inference).

**7. ElliQ (Intuition Robotics, Israel/US). CONSUMER subscription; BUSINESS/government (state aging agencies)**
- Years: ElliQ went on sale in March 2022, five years after its crowdfunding round. — [Voicebot, 2022-03-15](https://voicebot.ai/2022/03/15/intuition-robotics-releases-elliq-robot-for-sale-five-years-after-6m-crowdfunding-campaign/)
- ElliQ 3.0 at CES 2024 uses LLMs for conversation. — [TechCrunch, 2024-01-09](https://techcrunch.com/2024/01/09/elliq-ces/)
- A "Health Agent" upgrade (monitoring, medication adherence, risk assessment) was announced at CES 2026 (Hebrew-language report, per search snippet). — [Israel Hayom, ~2026-01](https://www.israelhayom.co.il/tech/tech-news/article/19632263)
- Price:
  - At launch: $250 upfront plus $30 a month on an annual plan (per search snippet). — [IEEE Spectrum, ~2022](https://spectrum.ieee.org/elliq-a-social-home-robot-for-older-adults-now-available-for-preorder)
  - Now: a one-time enrollment fee of $249.99 plus a monthly subscription (amount not shown). — [ElliQ FAQ, accessed 2026-12-16](https://elliq.com/pages/faqs)
- Funding: $36M Series B (Feb 2020). In August 2023, $25M ($20M VC plus $5M venture debt), led by Woven Capital (Toyota), to build conversation features and meet demand from "aging agencies and healthcare organizations". — [TechCrunch, 2023-08-29](https://techcrunch.com/2023/08/29/eldercare-robot-elliq-nabs-another-25-million-in-funding/)
- Evidence of demand from a business buyer (New York State Office for the Aging, NYSOFA):
  - NYSOFA gave ElliQ to more than 800 older New Yorkers and claimed a "95% reduction in loneliness". — [NYSOFA, 2023-08-01](https://aging.ny.gov/news/nysofas-rollout-ai-companion-robot-elliq-shows-95-reduction-loneliness)
  - A 2024 joint report found 94% of surveyed users felt less lonely. — [NYSOFA program page, undated](https://aging.ny.gov/elliq-proactive-care-companion-initiative)
  - NYSOFA holds a $2.1M three-year contract. In 2025 more than 3,500 New Yorkers applied, and there is a waitlist (per search snippets). — [Boston Globe op-ed, 2026-06-28](https://www.bostonglobe.com/2026/06/28/opinion/seniors-loneliness-robots-relationship-elliq/); [AOL, date not captured](https://www.aol.com/articles/ai-robots-moving-lonely-elderly-115800155.html)
  - **Caveat:** these are surveys co-released with the vendor, not a controlled trial.

**8. Japanese care robots, including RIKEN/Sumitomo Riko Robear (2015 prototype). BUSINESS (care homes, subsidised by the national government)**
- Robear "was never used in a care home" because it was too impractical and expensive. It was retired, and its inventor said migrant labor was a better answer. — [MIT Technology Review, 2023-01-09](https://www.technologyreview.com/2023/01/09/1065135/japan-automating-eldercare-robots)
- Japan spent "well in excess of $300 million" on care-robot R&D by 2018. — [MIT Technology Review, 2023-01-09](https://www.technologyreview.com/2023/01/09/1065135/japan-automating-eldercare-robots)
- In a 2019 survey of more than 9,000 institutions, "only about 10%" had introduced any care robot. In a 2021 study of 444 home-care providers, "only 2%" had experience with one. — [MIT Technology Review, 2023-01-09](https://www.technologyreview.com/2023/01/09/1065135/japan-automating-eldercare-robots)
- Other robots in Wright's fieldwork:
  - Staff stopped using the Hug lifting robot after a few days.
  - With Pepper, boredom set in after a few weeks because it had only a small set of songs and routines.
  - Overall, robots "tend to end up creating *more* work for caregivers".
  - [MIT Technology Review, 2023-01-09](https://www.technologyreview.com/2023/01/09/1065135/japan-automating-eldercare-robots)
- Counter-evidence from about 860 Japanese nursing homes (2017 survey): robot adoption was associated with a 28% rise in care workers, a 39% rise in nurses, and better staff retention. Subsidies began in 2015. — [Stanford News, 2026-08](https://news.stanford.edu/stories/2026/08/care-robots-japan-employment-labor-shortage-research); [NBER w28322, 2021](https://www.nber.org/papers/w28322.pdf)
- Tags:
  - Lifting robots: **[Not AI-fixable: cost, workflow, form factor]**
  - Pepper-style communication robots: **[AI-fixable: conversation and content variety]**

**9. Toyota HSR, with Hello Robot Stretch as the revival of the idea of a home assistive manipulator for disabled users. CONSUMER (disabled individuals); research buyers today**
- Henry Evans, a quadriplegic, non-speaking advocate, used Stretch to brush his hair, eat and play with his granddaughter. — [IEEE Spectrum, date not captured](https://spectrum.ieee.org/stretch-assistive-robot)
- Evans and his wife sit on Hello Robot's board (per search snippet). — [Automate.org, undated](https://www.automate.org/robotics/industry-insights/hello-robots-ceo-on-the-pragmatism-of-the-home/aph)
- Hello Robot unveiled Stretch 4 in May 2026. — [Business Wire, 2026-05-12](https://secure.businesswire.com/news/home/20260512873486/en/Hello-Robot-Unveils-Stretch-4-A-Simply-Useful-Robot-that-Puts-People-First)
- Its technical sheet says it is "intended for research, development and laboratory use" (per search snippet). — [Robotics 24/7, 2026](https://www.robotics247.com/article/hello-robot-unveils-stretch-4-robot-that-can-actively-assist-people-at-home-and-on-the-job)
- I retrieved no Toyota HSR source (see Gaps).

**10. ReWalk Personal Exoskeleton (ReWalk, now Lifeward) and Ekso Indego Personal. CONSUMER (people with spinal cord injury); payer Medicare (from 2024) and the VA; BUSINESS (rehab hospitals, for clinical models)**
- CMS moved exoskeletons into the brace benefit category with a rule released 2023-11-01, effective 2024-01-01. — [Exoskeleton Report, 2024-04](https://exoskeletonreport.com/2024/04/medicare-sets-reimbursement-rates-for-personal-exoskeletons-a-milestone-for-accessibility/)
- Medicare payment:
  - Preliminary determination: $94,617. — [Medical Device Network, 2024](https://www.medicaldevice-network.com/news/medicare-sets-preliminary-payment-for-rewalks-personal-exoskeleton/)
  - Final, April 2024 fee schedule: $91,032 established rate, with a ceiling-to-floor range of $109,238 to $81,929, for dates of service from 2024-04-01. Set by "gap filling". The Ekso Indego Personal was also affected. — [Exoskeleton Report, 2024-04](https://exoskeletonreport.com/2024/04/medicare-sets-reimbursement-rates-for-personal-exoskeletons-a-milestone-for-accessibility/)
- **[Not AI-fixable: price; reimbursement (now partly solved by policy, not AI); weight, battery and need for crutches]**

**11. Scanadu Scout ("tricorder" vital-signs monitor). CONSUMER (crowdfunding backers)**
- Indiegogo raised "more than $1.6 million in less than a month", at $149 to $199 a unit. Scout measured heart rate, blood pressure and temperature. — [TechCrunch, 2016-12-13](https://techcrunch.com/2016/12/13/fda-orders-scanadu-to-shut-down-support-for-its-scout-device-and-customers-are-mad)
- Shutdown: Scout was an investigational device under a Scripps IRB-approved protocol. Data collection ended in November 2016 and devices were deactivated from 2017-05-15. Scanadu said "FDA regulations require that all investigational studies be brought to closure". The FDA declined to comment. — [TechCrunch, 2016-12-13](https://techcrunch.com/2016/12/13/fda-orders-scanadu-to-shut-down-support-for-its-scout-device-and-customers-are-mad)
- Scanadu raised $6.5M days later. — [MassDevice, Dec 2016](https://www.massdevice.com/scanadu-raises-6-5m-days-pulling-scout-support/)
- The company later relaunched as inui Health, doing smartphone urine testing (per search snippet). — [Wikipedia: Scanadu](https://en.wikipedia.org/wiki/Scanadu)
- **[Not AI-fixable: regulatory clearance; sensor physics of cuffless blood pressure; business model]**

**12. Proteus Discover ingestible sensor and Abilify MyCite (Proteus Digital Health, with Otsuka). BUSINESS (pharma partner, health systems, payers)**
- Proteus filed for Chapter 11 on 2020-06-15. It was "once valued at $1.5 billion". — [STAT, 2020-06-16](https://www.statnews.com/2020/06/16/proteus-files-bankruptcy-otsuka/)
- It had raised close to $500M. Otsuka bought its IT, IP and sensor-manufacturing assets for about $15M. — [Fierce Healthcare, 2020](https://www.fiercehealthcare.com/special-reports/list-most-interesting-health-tech-m-a-deals-2020/otsuka-pharmaceutical-pulls-proteus-digital-health)
- The court approved the sale on 2020-08-19, over the objection of preferred equity holders including Novartis. — [STAT, 2020-08-19](https://www.statnews.com/2020/08/19/otsuka-approved-proteus-sale-abilify-mycite/)
- The sale closed on 2020-08-20 according to DLA Piper, or 2020-08-25 according to Fierce. — [DLA Piper, 2020-08-25](https://www.dlapiper.com/en/news/2020/08/dla-piper-advises-otsuka-america-pharmaceutical-in-its-purchase-of-proteus-digital-health)
- **[Not AI-fixable: business model and payer value; clinical validation]**

**13. Pillo and Pria (Pillo Health with Stanley Black & Decker). CONSUMER (family caregivers)**
- Pillo raised an $11M Series A led by Stanley Ventures. — [Voicebot, 2019-06-08](https://voicebot.ai/2019/06/08/pillo-health-closes-11-million-funding-round-led-by-stanley-ventures-will-launch-pria-solution-by-blackdecker-in-2019/)
- Pria sold for $749.99, including a one-year subscription. — [Fierce Healthcare, 2019](https://www.fiercehealthcare.com/tech/new-robot-offers-home-monitoring-and-medication-dispensing)
- I found no shutdown notice and no news after 2019–2020 (see Gaps).

**14. Hero smart pill dispenser (Hero Health). CONSUMER (families); AARP member channel**
- Launched in 2016. — [TechCrunch, 2016-03-07](https://techcrunch.com/2016/03/07/hero-launch/)
- Currently $44.99 a month on a 12-month commitment (page date unclear). — [herohealth.com, accessed 2026-12-16](https://herohealth.com/our-product)
- Recalls: an FDA Class 2 recall of the Hero H-100 for firmware, and a 2021 recall of 12,039 units that was terminated 2023-11-02. — [FDA recall database](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfRES/res.cfm?id=188593); [RegDataLab Z-2443-2021](https://www.regdatalab.com/recall/Z-2443-2021)
- Still marketed in late 2026.
- **[Not AI-fixable: mechanical dispensing reliability; subscription economics]**

**15. Google/Verily Smart Contact Lens for glucose (Verily with Novartis/Alcon). CONSUMER (people with diabetes), via a future payer**
- Paused in November 2018 after about four years of work. Verily's CTO cited too little consistency between tear glucose and blood glucose to meet medical-device standards, and said the on-eye environment made reliable tear readings hard to get. — [STAT, 2018-11-16](https://www.statnews.com/2018/11/16/verily-glucose-sensing-contact-lens/); [MobiHealthNews, 2018-11](https://www.mobihealthnews.com/news/alphabets-verily-shelves-glucose-sensing-contact-lens-project-novartis)
- I found no revival after 2018.
- **[Not AI-fixable: sensor physics and biology]**

**16. Cue Health home molecular test (COVID-19). CONSUMER, and employers (not verified)**
- FDA warning letter on 2024-05-09 for unauthorized changes to the test and a risk of false results. — [FDA, 2024-05-09](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/cue-health-inc-675673-05092024)
- The FDA then told consumers to stop using the tests. — [STAT, 2024-05-13](https://www.statnews.com/2024/05/13/cue-health-covid-19-test-fda-warning-false-positives/)
- Cue laid off all employees and shut down on 2024-05-24. — [STAT, 2024-05-22](https://www.statnews.com/2024/05/22/cue-health-covid-19-test-maker-layoffs); [MedTech Dive, 2024-05](https://www.medtechdive.com/news/cue-health-layoff-shut-down/716929/)
- It later filed for bankruptcy, and the FDA revoked its emergency use authorizations. — [GenomeWeb, 2024](https://www.genomeweb.com/business-news/update-cue-health-shutting-down-operations)
- **[Not AI-fixable: quality and regulatory compliance; business model]**

**17. Owlet Smart Sock, later Dream Sock and BabySat (Owlet, Utah). CONSUMER (parents, out of pocket); BabySat by prescription**
- The FDA warned Owlet about the Smart Sock in 2021, and Owlet pulled it from the market. — [Contemporary Pediatrics, 2023](https://www.contemporarypediatrics.com/view/fda-grants-de-novo-clearance-to-owlet-s-dream-sock)
- The FDA received the De Novo request on 2022-12-14. — [Federal Register notice 2026-20726, 2026](https://public-inspection.federalregister.gov/2026-20726.pdf)
- De Novo was granted on 2023-11-09: an over-the-counter infant pulse oximeter for healthy infants aged about 1 to 18 months and 6 to 30 lb. The prescription BabySat had been cleared earlier in 2023. — [AASM, 2023-11](https://aasm.org/fda-clears-owlet-dream-sock-for-infant-pulse-oximetry/); [Fierce Biotech, 2023-11](https://www.fiercebiotech.com/medtech/dream-come-true-owlet-soars-de-novo-nod-otc-infant-pulse-oximeter)
- **[Not AI-fixable: regulatory clearance (fixed by an FDA filing, not by AI)]**. **[AI-fixable in part: false-alarm reduction through anomaly detection]**

**18. Lively/GreatCall fall detection and personal emergency response (Best Buy Health). CONSUMER (older adults and families); some health-plan channels (not verified)**
- In June 2025 Best Buy's health unit "still includes its Lively senior support brand and emergency response devices". — [Healthcare Dive, 2025-06-26](https://www.healthcaredive.com/news/best-buy-sells-current-health-home-care-christopher-mcghee/751645/)
- In the same period Best Buy sold Current Health (bought for about $400M in 2021) back to its co-founder and took a $475M goodwill impairment on the health segment. — [Healthcare Dive, 2025-06-26](https://www.healthcaredive.com/news/best-buy-sells-current-health-home-care-christopher-mcghee/751645/)
- 161 layoffs. — [Healthcare Dive, 2025](https://www.healthcaredive.com/news/best-buy-health-lay-off-161/752784/)
- AI-era revival with a business buyer (see Profile 4): SafelyYou AI video fall detection in memory care.

**19. Hearing-aid automatic sound classification, now deep-neural-network noise reduction (Phonak Audéo Sphere Infinio; OrCam Hear). CONSUMER (mostly out of pocket, sold through audiologists)**
- Directional microphones with conventional noise reduction can "work against the listening goals of the user" when there are several talkers or "a waiter in a restaurant". — [Hearing Review (Phonak authors), 2024-09-18](https://hearingreview.com/hearing-products/hearing-aids/speech-in-noise/leveraging-deep-neural-networks-in-hearing-aids)
- The DeepSonic chip "has overcome the hardware limitations (e.g., power consumption, computational complexity)" that used to block DNN noise reduction. — [Hearing Review, 2024-09-18](https://hearingreview.com/hearing-products/hearing-aids/speech-in-noise/leveraging-deep-neural-networks-in-hearing-aids)
- The DNN has 4.5M parameters. — [Phonak technical paper, undated](https://phonak.com/content/dam/phonak/fr/evidence-library/technical-paper/PH_Insight_SphericSpeechClarity_210x297_EN_028-2684-02_V1.00.pdf)
- OrCam launched OrCam Hear to isolate chosen speakers in noise. — [PR Newswire, ~2024-01](https://www.prnewswire.com/news-releases/orcam-unveils-groundbreaking-orcam-hear---enhances-hearing-in-noisy-environments-by-isolating-selected-speakers-302028764.html)
- Study results are in Profile 2.

**20. Speech-generating devices (SGDs) for ALS and other severe speech impairment (makers not individually researched). CONSUMER; payer Medicare and insurers (durable medical equipment)**
- Medicare covers SGDs for severe speech impairment. — [CMS MLN, undated](https://cms.gov/training-education/medicare-learning-networkr-mln/compliance/medicare-provider-compliance-tips/speech-generating-devices); [CMS LCD L33739](https://www.cms.gov/medicare-coverage-database/view/lcd.aspx?LCDid=33739)
- Limits: one device every five years, and no payment while the patient is in a skilled nursing facility or hospice. Devices "typically cost around $15,000" (per search snippet). — [ALS Network, undated](https://alsnetwork.org/navigating-als/living-with-als/resource-guides-for-daily-living/als-communication-devices/)
- AI voice: ElevenLabs makes digital voice replicas for ALS and motor neurone disease patients and builds them into SGDs free of charge. — [AZFamily, 2026-10-23](https://www.azfamily.com/2026/10/23/how-ai-technology-is-giving-als-patients-their-voice-back/)
- Boston Children's Hospital issued AI voice-cloning guiding principles. — [WBUR-hosted PDF, 2026-08](https://media.wbur.org/wp/2026/08/BCH-AI-voice-cloning-guiding-principles-statement.pdf)

**21. Robotic feeding aids: Obi (DESIN, founded 2010 by Jon and Tom Dekar) and Secom My Spoon. CONSUMER (people with upper-limb disability); BUSINESS (schools, care facilities)**
- Obi launched in 2016. — [Robotics Tomorrow, 2016-07-13](https://roboticstomorrow.com/news/2016/07/13/new-obi-robotic-dining-device-a-breakthrough-for-people-living-with-physical-challenges/8456)
- A caregiver "teaches" Obi the delivery location once. — [The Robot Report, date not captured](https://www.therobotreport.com/obi-dining-robot-helps-disabled-people-feed-themselves/)
- Price: $4,500 in 2016 ([Global Sources](https://www.globalsources.com/knowledge/4-500-robotic-arm-helps-feed-disabled-people/)); "from £6,105" in the UK ([Living Made Easy, accessed 2026-12-16](https://livingmadeeasy.org.uk/product/obi-robotic-eating-device)).
- Obi3 is a "Class I durable medical equipment (DME)" robot. — [JMIR preprint 86338, ~2025–26](https://preprints.jmir.org/preprint/86338)
- **[AI-fixable: perception of food and mouth position (it currently needs a fixed taught pose)]**. **[Not AI-fixable: small market; price; reimbursement]**

#### B. Deep profiles: the six strongest "AI was the missing piece" cases

**Profile 1: Wearable visual interpreter for blind and low-vision users (OrCam MyEye 2013–2024, Aira; revived by Be My AI, Aira AI and AI glasses). CONSUMER, plus government (VA, state rehab agencies)**
- What was missing:
  - OrCam could read text and recognise known faces and products.
  - It could not answer open questions about a scene. Aira needed paid human interpreters to do that.
  - **[AI-fixable: scene description, object and face recognition, speech understanding]**
- 2022–2026 AI capabilities:
  - GPT-4-class vision-language models in Be My AI (2023).
  - Google Project Astra inside Aira ([Aira](https://aira.io/projectastra)).
  - Envision Ally on Solos glasses uses several models, including GPT-5, and costs $699 with one year of Ally. — [AFP via Philstar, 2026-01-06](https://www.philstar.com/gadgets/2026/01/06/2499119/smart-glasses-find-purpose-among-blind-users)
- Evidence the AI works for these users (mixed):
  - It is useful enough that OrCam called its own development "unnecessary" ([Calcalist, 2024-07-28](https://www.calcalistech.com/ctechnews/article/hy0rv6qya)).
  - Answers are too long, distance estimation is weak, and blind users have trouble framing images ([Digital Trends / UMD](https://digitaltrends.com/cool-tech/ai-apps-blind-users-umd-study)).
  - Hallucinations happen and users work around them ([arXiv 2407.08882, Jul 2024](https://arxiv.org/html/2407.08882v1)).
  - Envision concedes "it's still AI and it may not always be 100 percent right" ([AFP, 2026-01-06](https://www.philstar.com/gadgets/2026/01/06/2499119/smart-glasses-find-purpose-among-blind-users)).
  - Aira keeps a human monitoring every AI session for safety ([Aira](https://aira.io/projectastra)).
- Who is reviving it (2023–2026):
  - Be My Eyes (free app), Aira AI with Google, Envision with Solos ($699).
  - Agiga EchoVision ($599 plus AI subscription, planned for Q1 2026).
  - Meta Ray-Ban/Oakley AI glasses (from $299), used by blind people to check things like clothing colors.
  - [AFP via Philstar, 2026-01-06](https://www.philstar.com/gadgets/2026/01/06/2499119/smart-glasses-find-purpose-among-blind-users)
- Remaining blockers:
  - Reliability in safety-critical tasks. Agiga's CEO says glasses should not be the primary navigation tool ([AFP, 2026-01-06](https://www.philstar.com/gadgets/2026/01/06/2499119/smart-glasses-find-purpose-among-blind-users)).
  - Privacy: glasses capture bystanders' faces and private conversations ([AFP, 2026-01-06](https://www.philstar.com/gadgets/2026/01/06/2499119/smart-glasses-find-purpose-among-blind-users)).
  - No FDA pathway is needed for general-purpose glasses (none of these sources mention FDA). Reimbursement exists only through VA-type channels for dedicated devices ([eSight](https://esighteyewear.com/esight-go/)).
- **Opinion:** AI-fit HIGH. Revival VERY CROWDED: free apps plus Meta, Google, OpenAI-backed partners, Envision and others. The incumbent device maker died *because* AI commoditized the function.

**Profile 2: Hearing aids in noise (rule-based sound classification, now DNN speech separation). CONSUMER, through the audiologist channel**
- What was missing: classic directional microphones and noise reduction fail with several talkers or an off-axis speaker. — [Hearing Review, 2024-09-18](https://hearingreview.com/hearing-products/hearing-aids/speech-in-noise/leveraging-deep-neural-networks-in-hearing-aids)
  - **[AI-fixable: speech/noise separation, given on-device NPU power]**
- 2022–2026 AI capability: an on-device DNN chip (Phonak DeepSonic) running alongside the classic processor, with a 4.5M-parameter network. — [Hearing Review, 2024-09-18](https://hearingreview.com/hearing-products/hearing-aids/speech-in-noise/leveraging-deep-neural-networks-in-hearing-aids); [Phonak paper](https://phonak.com/content/dam/phonak/fr/evidence-library/technical-paper/PH_Insight_SphericSpeechClarity_210x297_EN_028-2684-02_V1.00.pdf)
- Evidence it works (manufacturer-run):
  - 5.9 dB SNR benefit on the bench.
  - 27 participants with moderate-to-severe loss were twice as likely to understand speech at −3 dB SNR (OR 2.01, 95% CI 1.6–2.52), and 3.41 and 2.86 times as likely versus two competitor brands.
  - In a 26-person field trial, 77% preferred it in a café over Phonak's prior StereoZoom 2.0.
  - [Hearing Review, 2024-09-18](https://hearingreview.com/hearing-products/hearing-aids/speech-in-noise/leveraging-deep-neural-networks-in-hearing-aids)
  - A 2025 fNIRS study in *Scientific Reports* (vol. 15, 41815) reports lower listening effort (per search snippet; Sonova-linked coverage). — [Hearing Review](https://hearingreview.com/hearing-products/hearing-aids/study-phonak-infinio-spheres-help-ease-cognitive-demands-in-noise)
- Who is reviving it: Phonak/Sonova (Infinio Sphere); OrCam pivoted its whole company to OrCam Hear ([PR Newswire](https://www.prnewswire.com/news-releases/orcam-unveils-groundbreaking-orcam-hear---enhances-hearing-in-noisy-environments-by-isolating-selected-speakers-302028764.html); [Calcalist, 2024-07-28](https://www.calcalistech.com/ctechnews/article/hy0rv6qya)).
- Remaining blockers: battery and power (named as the historic limit), audiologist distribution, and price. Reimbursement was not researched (see Gaps).
- **Opinion:** AI-fit HIGH. Revival CROWDED, and incumbent-controlled. Hearing-aid makers own the channel, so a startup gadget play looks weak. OrCam's struggle after pivoting is a cautionary data point.

**Profile 3: Companion and social robots for older adults (PARO 2000s, Pepper in care homes; revived by ElliQ with LLMs). BUSINESS (state aging agencies, care homes) and CONSUMER subscription**
- What was missing: scripted robots bored residents within weeks; Pepper had "a small set of songs and routines". — [MIT Technology Review, 2023-01-09](https://www.technologyreview.com/2023/01/09/1065135/japan-automating-eldercare-robots)
  - **[AI-fixable: conversation and companionship, personalization]**
  - **[Not AI-fixable: staff workload, robots needing "care" themselves]**
- 2022–2026 AI capability: ElliQ uses generative AI and LLMs for open conversation (ElliQ 3.0, CES 2024) and added a "Health Agent" at CES 2026. — [TechCrunch, 2024-01-09](https://techcrunch.com/2024/01/09/elliq-ces/); [Israel Hayom, ~2026-01](https://www.israelhayom.co.il/tech/tech-news/article/19632263)
- Evidence it works for older adults: NYSOFA surveys report a 95% (2023) or 94% (2024) loneliness reduction among more than 800 users, and there is a 2025 waitlist with more than 3,500 applicants. All of this is self-reported and vendor-co-issued. — [NYSOFA, 2023-08-01](https://aging.ny.gov/news/nysofas-rollout-ai-companion-robot-elliq-shows-95-reduction-loneliness); [Boston Globe, 2026-06-28](https://www.bostonglobe.com/2026/06/28/opinion/seniors-loneliness-robots-relationship-elliq/)
- Who is reviving it: Intuition Robotics ($25M in August 2023 led by Toyota's Woven Capital, aimed at "aging agencies and healthcare organizations"). — [TechCrunch, 2023-08-29](https://techcrunch.com/2023/08/29/eldercare-robot-elliq-nabs-another-25-million-in-funding/)
- Remaining blockers:
  - No independent RCT found.
  - Revenue depends on public contracts (a $2.1M, three-year NYSOFA deal).
  - Ethical concerns about attachment (a PARO resident refused meals without it).
  - PARO's Medicare reimbursement claim is unverified.
- **Opinion:** AI-fit MEDIUM-HIGH, because conversation was the binding limit for Pepper-type robots. For tactile PARO-type therapy it is LOW. Revival MODERATELY CROWDED: ElliQ is established with government buyers, and voice-assistant and app competitors exist (not researched here).

**Profile 4: Fall detection and remote monitoring (wearable alert buttons such as Lively/GreatCall; revived by AI video in memory care, e.g. SafelyYou). BUSINESS (memory-care and assisted-living operators) and CONSUMER (families buying alert devices)**
- What was missing: consumer alert devices depend on the person wearing and triggering them. Video can show what actually happened (my inference; I found no source on wearable fall-detection accuracy).
  - **[AI-fixable: anomaly and fall detection, triage of serious versus non-serious falls]**
- 2022–2026 AI capability and evidence:
  - SafelyYou's AI cameras activate "only... when a fall is detected", and staff review the video straight after.
  - 2018 pilot: 147 falls in the control group versus 83 in the intervention group. ED visits 24.5% versus 8.3%, and EMT visits 35.4% versus 15.7%. That is a 75% relative reduction in EMT visits and 80% in ED visits. NIH/NIA SBIR-funded.
  - [AJMC press release, 2019-07-17](https://www.ajmc.com/press-release/safelyyou-new-research-reveals-safelyyous-aienabled-fall-detection-reduces-need-for-emergency-service-care-in-dementia-care-facilities)
  - A later NIH-sponsored study in 11 communities reported 41% fewer falls and 69% fewer ER visits from falls (company-issued; one author advises SafelyYou). — [AJMC](https://www.ajmc.com/press-release/safelyyou-new-research-reveals-safelyyous-aienabled-fall-detection-reduces-need-for-emergency-service-care-in-dementia-care-facilities)
  - Registered RCT NCT03685240: 460 participants planned across 19 facilities; status "unknown", last verified 2022. — [ClinicalTrials.gov](https://clinicaltrials.gov/study/NCT03685240)
  - SafelyYou has raised $43M (date not shown). — [NSF Seed Fund, undated](https://seedfund.nsf.gov/news/safelyyou)
- Incumbent consumer business: Best Buy took a $475M goodwill impairment on its health segment and sold off Current Health, while keeping Lively. — [Healthcare Dive, 2025-06-26](https://www.healthcaredive.com/news/best-buy-sells-current-health-home-care-christopher-mcghee/751645/)
- Remaining blockers: privacy of cameras in residents' rooms, consent for people with dementia, proof from the stalled RCT, and who pays. Operators are implied as payers; reimbursement is not confirmed.
- **Opinion:** AI-fit HIGH for facility settings with a business buyer, MEDIUM for consumer homes. Revival MODERATELY CROWDED (SafelyYou is ahead; radar and other sensor competitors were not researched).

**Profile 5: Speech-generating devices and the AI voice (SGDs; revived with AI voice cloning). CONSUMER; payer Medicare and insurers**
- What was missing: synthetic voices did not sound like the user, and voice banking needed lengthy recordings before speech was lost (the voice-banking requirement is from [ALS Network](https://alsnetwork.org/navigating-als/living-with-als/resource-guides-for-daily-living/als-communication-devices/); the "did not sound like the user" point is my inference).
  - **[AI-fixable: speech synthesis and personalization; possibly LLM word prediction (unverified)]**
- 2022–2026 AI capability: ElevenLabs builds digital voice replicas into SGDs free for people with ALS and motor neurone disease. — [AZFamily, 2026-10-23](https://www.azfamily.com/2026/10/23/how-ai-technology-is-giving-als-patients-their-voice-back/)
- Ethics: Boston Children's Hospital set out AI voice-cloning guiding principles in August 2026. — [WBUR PDF, 2026-08](https://media.wbur.org/wp/2026/08/BCH-AI-voice-cloning-guiding-principles-statement.pdf)
- Reimbursement already exists: Medicare covers SGDs as durable medical equipment (one every five years; not in SNF or hospice). — [CMS MLN](https://cms.gov/training-education/medicare-learning-networkr-mln/compliance/medicare-provider-compliance-tips/speech-generating-devices); [ALS Network](https://alsnetwork.org/navigating-als/living-with-als/resource-guides-for-daily-living/als-communication-devices/)
- Past coverage fight: a CMS rule change was reversed after pushback from ALS patients and lawmakers. — [KFF Health News, date not captured](https://kffhealthnews.org/news/als-patients-win-fight-over-medicare-reimbursement-for-speech-devices/view/republish)
- Remaining blockers: Medicare rules (five-year replacement, SNF and hospice exclusions), the slow speed of eye-gaze input (not quantified; see Gaps), and voice-cloning consent and misuse.
- **Opinion:** AI-fit MEDIUM-HIGH. Voice quality is solved; communication *rate* is the bigger unmet need and I found no evidence for it. Revival CROWDED on voice, since ElevenLabs gives it away free; rate enhancement for this population looks less crowded.

**Profile 6: Smart canes and mobility aids for blind users (UltraCane, WeWALK v1; revived by WeWALK Smart Cane 2 with ChatGPT and the Glidance Glide). CONSUMER (out of pocket; charity-retailer channel)**
- What was missing: ultrasonic obstacle canes only told users *that* something was there. Users wanted *what* and *where to go* (my inference; I retrieved no UltraCane source).
  - **[AI-fixable: speech understanding for navigation queries, scene description]**
  - **[Not AI-fixable: sensor reliability for safety; price]**
- 2022–2026 AI capability:
  - WeWALK Smart Cane 2 offers ChatGPT integration ([wewalk.io](https://wewalk.io/en/product)) at $850, or $1,150 with the voice assistant ([TechCrunch, 2025-01-10](https://techcrunch.com/2025/01/10/these-startups-are-making-smarter-canes-for-people-with-visual-impairments)).
  - Glidance Glide uses stereo depth cameras, warns of doors, elevators, stairs and curbs, and locks at intersections. It costs $1,500, or $1,799 with a subscription. Funding: $1.5M pre-seed plus a $5M seed closing. Shipping was "about a year away" as of January 2025. — [TechCrunch, 2025-01-10](https://techcrunch.com/2025/01/10/these-startups-are-making-smarter-canes-for-people-with-visual-impairments)
- Evidence it works for target users: I found no outcome studies, only launch coverage and forum discussion.
- Remaining blockers: safety-critical error tolerance (Agiga's CEO: "even a small margin of error can have serious consequences" for obstacle detection, per [AFP, 2026-01-06](https://www.philstar.com/gadgets/2026/01/06/2499119/smart-glasses-find-purpose-among-blind-users)), price ($850–$1,799), and no reimbursement found.
- **Opinion:** AI-fit MEDIUM. AI helps with wayfinding conversation but not with the physical obstacle-sensing problem. Revival MODERATELY CROWDED (WeWALK, Glidance, plus phones and glasses that also navigate).

### Inferences
- **Opinion: AI-fit and crowding summary.**

  | Device / family | Buyer | AI-fit (opinion) | Revival crowding (opinion) | Main non-AI blocker |
  |---|---|---|---|---|
  | OrCam MyEye / Aira (visual interpreter) | Consumer; VA/state | High | Very crowded (free apps, Meta, Google) | Safety reliability, privacy |
  | Hearing aids in noise | Consumer via audiologist | High | Crowded (incumbents) | Channel, battery |
  | Fall detection (Lively to SafelyYou) | Business (memory care); consumer | High (facility) / Medium (home) | Moderate | Privacy, RCT proof, payer |
  | Companion robots (Pepper/PARO to ElliQ) | Business (aging agencies); consumer | Medium-high (Pepper-type) / Low (PARO-type) | Moderate | Independent evidence, public budgets |
  | SGD voice/AAC | Consumer; Medicare payer | Medium-high | Crowded on voice; open on rate | Medicare rules |
  | Smart canes / mobility aids | Consumer | Medium | Moderate | Safety, price |
  | Assistive manipulator (HSR to Stretch) / feeding robots (Obi) | Consumer; research | Medium (perception) | Low | Price, safety, research-only status |
  | Japanese lifting robots (Robear, Hug) | Business (care homes) | Low | Low | Cost, workflow, form factor |
  | eSight | Consumer; VA | Low-medium | Crowded (AI glasses) | Price, sensor physics |
  | Pill dispensers (Pillo/Pria, Hero) | Consumer | Low-medium | Low-moderate | Mechanics, economics |
  | ReWalk/Ekso | Consumer; Medicare/VA | Low | Low | Price, weight, physics |
  | Scanadu, Proteus, Verily lens, Cue, Owlet | Consumer / business | Low | n/a | Regulation, sensor physics, business model |

- Of all the devices, only the visual-interpreter case clearly shows that AI was the *binding* limit. OrCam's own statement says so, and the function now runs on commodity hardware. For a startup this argues against a dedicated device unless it adds something phones and Meta glasses can't: hands-free reliability, human-verification workflows, or payer-billable packaging. (Opinion.)
- The revivals with a **business buyer** (NYSOFA buying ElliQ, memory-care operators buying SafelyYou, the VA buying eSight) look sturdier than consumer gadget revivals, which repeat the OrCam and Best Buy Lively pattern of expensive hardware and weak consumer economics. (Opinion, based on the NYSOFA contract, the Best Buy impairment and the OrCam collapse cited above.)
- On-device NPUs matter most where latency, power and privacy bind: hearing aids (proven) and, plausibly, glasses and canes. Cloud VLMs were enough to disrupt OrCam's reading-and-description function. (Inference.)
- The AI-era evidence base is thin and mostly vendor-run: Phonak's studies, NYSOFA/Intuition surveys, SafelyYou press releases. Independent RCTs of LLM-based companions or VLM aids for disabled users were not found in this pass.

### Gaps
- **UltraCane** (launch year, price, status) and **Toyota HSR** (years, disabled-user trials, status): not searched, for budget reasons.
- **RIKEN Robear** details beyond the MIT Technology Review account: none retrieved.
- **Aira's** hardware history (Horizon glasses), subscription prices, business access-partner model and any restructuring: the Wikipedia fetch returned 404.
- **PARO**: price, any CMS billing code or coverage decision, and the original Japan launch year were not verified. The Medicare claim rests on an MIT AgeLab summary of the inventor's talk.
- **OrCam**: no 2026 status statement; the MyEye 3 / "Just Ask" AI features were not verified; VA coverage was not verified.
- **eSight**: launch years by model, the Gentex acquisition date and terms, and current price were not verified (the pricing page renders as an image).
- **ElliQ**: current monthly price, user count outside New York, and any peer-reviewed outcome study were not found.
- **SafelyYou**: results of RCT NCT03685240, number of communities served in 2026, who pays, and funding date were not found.
- **Hearing aids**: when automatic sound classifiers were first introduced (pre-DNN), Infinio Sphere's launch date and price, and the effect of the OTC hearing-aid rule were not researched.
- **SGDs**: no evidence found on LLM-based rate enhancement, eye-gaze typing rates, or the year of the Medicare SGD reversal (KFF fetch 404).
- **Obi / My Spoon**: Obi company status in 2025–2026 and current US price are unconfirmed (one snippet cited a retailer at $11,493.99 but I could not confirm the retailer). Nothing retrieved on Secom My Spoon.
- **Lively/GreatCall**: Best Buy's 2018 acquisition price and any 2025–2026 sale of Lively were not confirmed. The prompt's "Connect America" lead was not supported by search results.
- **Pillo/Pria**: current status unknown; no news after 2019–2020 found.

## Key Question 2: Which failed on reimbursement, regulation, price or sensor limits that AI does not change?

### Takeaway
Sensor physics and biology (the Verily glucose lens), regulatory status (Scanadu, Owlet's first sock, Cue), business model and payer value (Proteus, Best Buy's health unit), and price plus weight (ReWalk at about $91K, Robear) are the dominant failure causes that AI does not touch. Where these devices recovered, it came through *policy or regulatory work*: the Medicare brace category for exoskeletons, and Owlet's De Novo. Neither came from better algorithms.

### Cited Findings
- **Sensor physics and biology (not AI-fixable): Verily/Alcon glucose contact lens.** It was halted in November 2018 because tear glucose did not track blood glucose consistently enough for a medical device, and the on-eye environment made reliable readings hard to get. — [STAT, 2018-11-16](https://www.statnews.com/2018/11/16/verily-glucose-sensing-contact-lens/); [MobiHealthNews, 2018-11](https://www.mobihealthnews.com/news/alphabets-verily-shelves-glucose-sensing-contact-lens-project-novartis)
- **Regulatory clearance (not AI-fixable): Scanadu Scout.** It was sold to more than $1.6M worth of backers as an investigational device, then deactivated from 2017-05-15 when the Scripps IRB study closed. Backers said the company "took our money, took our data". — [TechCrunch, 2016-12-13](https://techcrunch.com/2016/12/13/fda-orders-scanadu-to-shut-down-support-for-its-scout-device-and-customers-are-mad)
- **Regulatory clearance, solved by regulatory work and not AI: Owlet.** The Smart Sock was pulled after a 2021 FDA warning. The Dream Sock De Novo request was filed 2022-12-14 and granted 2023-11-09 as an over-the-counter infant pulse oximeter. — [Contemporary Pediatrics](https://www.contemporarypediatrics.com/view/fda-grants-de-novo-clearance-to-owlet-s-dream-sock); [Federal Register 2026-20726](https://public-inspection.federalregister.gov/2026-20726.pdf); [AASM, 2023-11](https://aasm.org/fda-clears-owlet-dream-sock-for-infant-pulse-oximetry/)
- **Quality and regulatory compliance plus business model (not AI-fixable): Cue Health.** FDA warning letter on 2024-05-09 over unauthorized test changes and false-result risk, a consumer warning, shutdown on 2024-05-24, bankruptcy, and EUA revocation. — [FDA, 2024-05-09](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/cue-health-inc-675673-05092024); [STAT, 2024-05-22](https://www.statnews.com/2024/05/22/cue-health-covid-19-test-maker-layoffs); [GenomeWeb, 2024](https://www.genomeweb.com/business-news/update-cue-health-shutting-down-operations)
- **Business model and payer value (not AI-fixable): Proteus Digital Health.** Valued at $1.5B and having raised about $500M, it filed Chapter 11 on 2020-06-15 and sold its assets to Otsuka for about $15M. — [STAT, 2020-06-16](https://www.statnews.com/2020/06/16/proteus-files-bankruptcy-otsuka/); [Fierce Healthcare, 2020](https://www.fiercehealthcare.com/special-reports/list-most-interesting-health-tech-m-a-deals-2020/otsuka-pharmaceutical-pulls-proteus-digital-health)
- **Price and reimbursement, partly solved by policy: ReWalk/Ekso personal exoskeletons.** Medicare added a brace benefit category effective 2024-01-01 and set a $91,032 rate (ceiling-to-floor range $109,238 to $81,929) from 2024-04-01. — [Exoskeleton Report, 2024-04](https://exoskeletonreport.com/2024/04/medicare-sets-reimbursement-rates-for-personal-exoskeletons-a-milestone-for-accessibility/)
- **Price, form factor and workflow (not AI-fixable): Japanese lifting robots.** Robear was never used in a care home because it was too impractical and expensive. The Hug lift was abandoned after days. Only about 10% of 9,000-plus institutions had adopted any care robot by 2019, despite more than $300M in R&D. — [MIT Technology Review, 2023-01-09](https://www.technologyreview.com/2023/01/09/1065135/japan-automating-eldercare-robots)
- **Price and reimbursement (not AI-fixable): eSight.** About $9,995 out of pocket in older reporting ([Fox News](https://www.foxnews.com/health/smart-eyeglasses-bring-sight-to-visually-impaired)). Coverage comes mainly through the VA ([eSight](https://esighteyewear.com/esight-go/); [Military Times, 2022-09-02](https://www.militarytimes.com/news/2022/09/02/vision-enhancing-eyewear-soon-to-be-readily-available-at-va-hospitals/)). Original Medicare generally excludes it (low-quality source: [Florida Reading](https://floridareading.com/blogs/news/best-low-vision-device-insurance-coverage-options-top-recommendations-for-medicare-medicaid-and-private-plans)).
- **Consumer economics (not AI-fixable): Best Buy Health (Lively).** A $475M goodwill impairment on the health segment and the sale of Current Health, while Lively was retained. — [Healthcare Dive, 2025-06-26](https://www.healthcaredive.com/news/best-buy-sells-current-health-home-care-christopher-mcghee/751645/)
- **Staff workload and clinical-effect limits (not AI-fixable): PARO and other care robots.** Robots "required care" (moving, cleaning, booting up). PARO did not reduce repetitive behaviors in severe dementia. — [MIT Technology Review, 2023-01-09](https://www.technologyreview.com/2023/01/09/1065135/japan-automating-eldercare-robots)
- **Mechanical reliability (not AI-fixable): Hero dispenser.** Firmware-related FDA Class 2 recall, and a 2021 recall of 12,039 units terminated 2023-11-02. — [FDA recall database](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfRES/res.cfm?id=188593); [RegDataLab](https://www.regdatalab.com/recall/Z-2443-2021)
- **Medicare coverage rules constrain even AI-improved SGDs.** One device every five years, no coverage in SNF or hospice, and devices around $15,000. — [ALS Network](https://alsnetwork.org/navigating-als/living-with-als/resource-guides-for-daily-living/als-communication-devices/); [CMS MLN](https://cms.gov/training-education/medicare-learning-networkr-mln/compliance/medicare-provider-compliance-tips/speech-generating-devices)

### Inferences
- The not-AI-fixable failures split two ways (my inference):
  - **Physics and biology**: the glucose lens, cuffless blood pressure in Scout, exoskeleton weight and battery. Here AI can at most clean up signals.
  - **Institutional**: FDA status (Scanadu, Owlet, Cue), payer value (Proteus), consumer economics (Best Buy Lively, OrCam's price), and care-home workflow (Robear, Hug). Here the remedy is regulatory filings, reimbursement codes or service design.
- The two biggest "un-sticking" events in the dataset were regulatory and coverage decisions: CMS's 2024 exoskeleton fee schedule and Owlet's 2023 De Novo. That suggests a revival's critical path is often FDA/CMS work rather than model quality. (Opinion.)
- Several AI-era revivals still carry old non-AI blockers:
  - AI glasses inherit the privacy and stigma issues of camera wearables.
  - ElliQ depends on public budgets and survey-grade evidence.
  - SafelyYou's randomized trial status is unknown.
  - SGD voice cloning sits inside Medicare's DME rules.
  (Opinion, based on the citations above.)
- Proteus is a cautionary case for "add AI" pitches. Its sensor reached the market inside Abilify MyCite (named in [STAT, 2020-08-19](https://www.statnews.com/2020/08/19/otsuka-approved-proteus-sale-abilify-mycite/); FDA approval date not re-verified in this pass), and Otsuka still wanted the sensor-manufacturing assets. Yet the company failed. That suggests payer value, not sensing or perception, was the binding limit. (Inference. The fetched STAT article gives no explicit cause; see Gaps.)

### Gaps
- **Proteus**: no primary source retrieved on *why* it failed (payer uptake of Abilify MyCite, pricing, clinical outcomes). STAT's bankruptcy story gives no cause. The FDA approval dates for the ingestible sensor and Abilify MyCite were not re-verified.
- **Cue Health**: retail price, employer and enterprise testing contracts, and launch/EUA date were not retrieved.
- **Owlet**: device price and whether the Dream Sock rollout completed were not retrieved. The 2026 Federal Register notice was cited only for the De Novo receipt date.
- **ReWalk/Ekso**: original FDA clearance years, how many Medicare claims have actually been paid since 2024, and Lifeward's 2025–2026 financial status were not retrieved.
- **Scanadu Scout**: Indiegogo campaign year and backer count not confirmed (TechCrunch gives the amount only).
- **Verily lens**: original announcement date (2014) not re-verified; no evidence of any 2023–2026 revival of tear-glucose sensing.
- **Japan**: the Stanford/NBER and Wright findings conflict on whether robots add or relieve work. They measure different things (staffing levels versus ethnographic workload), and I did not reconcile them further.
