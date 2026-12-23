# Immersive home-visit calls: competitors, platforms and past failures

Date: 2026-12-22. Status: research notes, not a decision.

**Idea tested:** a headset user "visits" another person in their real home. The host scans the room once with a phone, then the phone films the host and software places a live 3D host in the scan. A phone or tablet can also be the viewer. First buyers considered: children's hospitals and care homes.

**How to read the sources.** Each fact carries a tag.
- **[Full]**: I read the full text of the paper.
- **[Page]**: I opened the page through a fetch tool that returns extracted answers, not raw text.
- **[Snippet]**: I saw only a search summary. Treat as unconfirmed.
- **Opinion** and **Estimate** are mine.

## 1. Short answer

1. **The need is real, and the experience has been built before.** VisitU, a Dutch product, put hospitalised children in a headset showing their own home, live, in 2017. Avatour sells the general-purpose version today, and a Japanese hospital used it to take a dying patient to his daughter's new home.
2. **I found no product that does the exact version proposed:** one-time phone scan, plus a live 3D person from one phone, viewed in a headset. That gap may exist because it is hard and because a 360 camera already does the job.
3. **Platform risk is high.** Meta already owns every part and briefly shipped the closest shared-room feature. It then withdrew that feature and its business headset programme.
4. **Verdict: do not build the phone-scan version as a company yet (about 75% confidence, my judgement).** A cheap test with an existing 360 camera would settle the main demand question first.

## 2. Direct and near competitors

### 2.1 VisitU (Netherlands): the closest match to the hospital idea

What it was: a 360° camera and laptop at home, and a Samsung phone in Gear VR goggles in hospital. The child looked around the home live and talked to family. [Full, S1]

Study at Radboudumc Amalia Children's Hospital, June to August 2017, 10 children aged 9 to 15 [Full, S1]:

| Finding | Figure |
|---|---|
| Used the live VR stream | 7 of 10 (one other used only a 2D stream) |
| Typical session | Median 15 minutes; range 1 minute to several hours |
| Would use it again and recommend it | All, when asked |
| Physical side effects (headache, nausea, dizziness) | 5 of 8 |
| Parents who found setup complex and slow | 3 of 6 |
| Disliked that the family could not see the child | Half of parents or patients |

- Staff effort was also a problem: arranging handover on a ward with unplanned care was difficult. [Full, S1]
- Some families also used WhatsApp or ordinary video calls to meet the same need. [Full, S1]
- The study had no comparison with a normal video call. It thanks VisitU's founder for initiating the project, while the authors declare no conflicts. [Full, S1]
- Maxima Medisch Centrum reportedly used VisitU from 2015. [Snippet, S2] The founder was still presenting it in February 2016. [Page, S3]
- **Not found:** price, funding, number of hospitals, current status, or why it faded. I found no evidence of activity after the 2018 paper. That is absence of evidence, not proof it closed.

### 2.2 Avatour (US): the closest live product on sale

- Live 360° video from a site into a browser or headset. Use cases listed are inspections, tours, training and safety. Customers shown include Procter & Gamble, Bayer and LG. Hospitals and care homes are not listed among its industries. [Page, S4]
- Price with a 360 camera included: Personal $149 a month, Team $289, Business $474, billed yearly. [Page, S5]
- Funding: $2.9M seed in May 2021. [Snippet, S6] CB Insights shows $3.05M in total, with a convertible note in March 2023. [Snippet, S7]
- Status: site articles dated February 2026 suggest it is operating. [Page, S4]
- **It can already do live calls from a family's real home.** In a case report published 9 May 2024, a man in his early 70s with cancer used a Quest 2 in hospital to visit his daughter's home 550 km away for about 30 minutes. His mood and tiredness scores improved, with no side effects seen. It was one patient, and researchers supported both ends. [Full, S8]
- **The host's comment cuts against the phone-only plan.** The son-in-law said a phone camera made him keep checking the picture while talking, whereas he could simply hold the 360 camera and concentrate on the conversation. [Full, S8]
- The paper credits the "AVATOUR" platform to NTT Communications. I infer this is the same product sold through a partner.

**Opinion:** Avatour's choice of industrial customers is a warning. A team with this exact technology, eight years in, does not advertise the family use case.

### 2.3 VR sellers to senior living

| Company | Scale | Funding and price | Live call in the family's real home? |
|---|---|---|---|
| **Rendever** (US) | About 800 communities in US and Canada, December 2025 [Page, S9] | NIH grant of nearly $4.5M [Page, S9]. Upfront hardware fee plus monthly fee, amounts not public [Page, S10] | **Not found.** Closest rival feature: remote family joins the resident in shared VR, with live voice and uploaded family photos and videos [Full, S11] |
| **Mynd Immersive / MyndVR** (US) | Rollout announced to 500+ communities and over 150,000 residents, December 2025 [Page, S12] | $4.4M raised, old figure; CB Insights says $170K, so unclear [Snippet, S13] | Not described [Page, S12] |
| **Viva Vita** | Not found | Not found | Not found (one guessed address returned an error) |

Rendever matters most here. It holds the care-home channel and has published evidence for remote family VR.
- 21 residents with cognitive impairment did three weekly VR sessions with a distant relative. They were more engaged than in a baseline phone call, and nausea was very low (1.21 on a 10-point scale). [Full, S11]
- A second paper from the 21-pair study reported better mood and less caregiver burden. [Abstract only, S14]
- Limits: small, no separate control group, compared with a phone call and not video, and one author worked at Rendever. [Full for S11]

### 2.4 Hospital family-connection products

- **No Isolation AV1** (Norway): a small robot that sits in class for a sick child. The company claims over 5,000 devices in more than 20 countries, with Great Ormond Street Hospital Charity among its customers. [Page, S15] It connects to school, not home, and uses no headset. Price not found.
- **AngelEye Health** (US): cameras that let families watch a baby in intensive care. Its own pages give two counts, 250+ hospitals and 375+ units. At Cook Children's, private donors funded 106 cameras. [Snippet, S16] It runs in the opposite direction, but shows that hospitals and donors do pay for family video.

I found no current hospital programme offering routine live 360° visits home.

### 2.5 Technology that could close the gap

- **Microsoft VoluMe** (research, 2025) turns one ordinary webcam feed into live 3D. It covers only head and face, handles hands and held objects poorly, was shown up to about 40° off-centre, and ran on a laptop with an Nvidia 4090. No product plan is stated. [Page, S17]
- **SpAItial** turns phone captures of whole houses into 3D models, announced December 2026. It is not live. [Snippet, S18]

**Opinion:** room scanning is becoming a commodity. Live full-body 3D from one phone is not ready, and that is the part this idea depends on.

## 3. Platform risk

| Platform | What it has (December 2026) | Gap to this exact product | Closeness |
|---|---|---|---|
| **Meta** | Hyperscape room scans, phone-made Hologram avatars, WhatsApp | Shared scans withdrawn. Holograms do not show the caller's real room. The live person is synthetic, not filmed | **Closest** |
| **Apple** | Spatial Personas for up to five participants, Vision Pro only [Page, S19]. visionOS 27 turns iPhone panoramas into surroundings [Page, S20] | Both people need a Vision Pro for the spatial version. No shared live home found | Medium |
| **Google** | Likeness avatars from a phone scan, shown in 2D [Page, S21]. Meet on Android XR shows people on a virtual screen [Page, S22]. Beam costs $25,000 plus $500 a month [Page, S23] | No spatial meetings yet, but Google said it is working on them [Page, S21] | Medium |
| **Microsoft** | Mesh retired on 1 December 2025, replaced by immersive events in Teams [Page, S24]. VoluMe is research only | Work events, not family calls | Low |

### 3.1 Meta in detail

**Hyperscape sharing came and went within six months.**
- 20 November 2025: up to 8 people could visit a scanned room together as cartoon avatars. A phone could join in flat view. Scanning needed a Quest 3 or 3S and 5 to 10 minutes, then 1 to 8 hours of processing. [Page, S25]
- 17 March 2026: Meta announced that sharing, inviting and visiting together would end. [Page, S26]
- 12 May 2026: Meta's help page gives this as the date the features stopped. [Snippet, S27; the page would not load in full]
- **Why:** Meta's only stated reason is the wider split of Horizon Worlds (now mobile only) from Quest. Sharing ran through Worlds, so it went too. [Page, S26, for the split; Snippet, S28, for the dependency] I found no statement about low use, cost or privacy. Solo scanning continues. [Page, S26]

**Holograms are the bigger long-term threat.**
- Meta VR Glasses: $1,299.99, about 100 grams, spring 2027. Hologram setup is a quick phone self-capture. [Page, S29]
- Launch holograms are a flat-ish 3D video that turns to face the viewer, not a true 3D person. The caller's real surroundings are not sent. Meta plans a true 3D version and developer access, with no date. [Page, S30]
- The VR version is driven by headset tracking, so a relative with only a phone could not appear this way. [Page, S30] That is a real but possibly temporary gap.
- The current glasses version is limited to adults, in English, in the US. [Page, S31] The age limit weakens it for children's hospitals.

**Meta is also an unreliable supplier.** It stopped selling business Quest units and new device-management subscriptions on 20 February 2026. Support ends on 4 January 2030. [Page, S32] A hospital seller would lose the standard route for buying and managing Quest headsets.

### 3.2 Rating: HIGH (opinion, about 80% confidence)

- **Consumer version: very high.** Meta could rejoin parts it already owns, inside WhatsApp.
- **Hospital and care-home version: medium.** Platforms rarely handle consent, cleaning, ward support or procurement. The larger danger there is a supplier dropping the hardware.

## 4. Failures and lessons

Causes marked "stated" come from the company or reporting. "Inferred" is my reading.

| Product | What happened | Cost | Usage or habit | Distribution | Quality |
|---|---|---|---|---|---|
| **Meta Portal** | Consumer sales dropped, then ended November 2022 | Enterprise needed too much time and investment (stated) [Page, S33] | Rose in the pandemic, then no lasting case (inferred) | Under 1% of the market [Page, S33] | Not cited |
| **Facebook Spaces** | Closed 25 October 2019 for Horizon [Page, S34] | Not found | Not found | Never reached Quest [Page, S34] | Not cited |
| **Spatial** | Left VR meetings for NFT galleries | Not cited | Users did not want endless VR meetings and preferred a web link [Snippet, S35] | 80% of users came from web and mobile [Snippet, S35] | Not cited |
| **AltspaceVR** | Closed 10 March 2023 | Ran out of money before Microsoft bought it; closed amid Microsoft layoffs [Page, S36] | No figures found | Resources moved to Mesh [Page, S36] | Not cited |
| **Microsoft Mesh** | Retired 1 December 2025 | Extra licence for hosts | Widespread demand did not appear [Page, S24] | Folded into Teams | Not cited |
| **VisitU** | No trace found after 2018 | Not found | Median 15 minutes [Full, S1] | Loaned kit, staff handover hard [Full, S1] | Side effects, one-way video, complex setup [Full, S1] |
| **AV1 robot** | Still operating | Families can borrow free through a foundation [Page, S37] | Almost half "very satisfied"; some returned it unused [Page, S37] | Sold through councils, schools and charities [Page, S15] | Unstable internet, uneven sound and picture [Page, S37] |

I searched once for closures of live-360 camera startups and found nothing usable, so I draw no conclusion about them.

### What worked, and why

- **AV1 lasted.** The child needs little equipment, there is no headset, and an institution or charity pays. Even so, privacy worries, school reluctance and very ill children stopped some families using it. [Page, S37]
- **Rendever grew** by selling shared, staff-run activities to communities, not calls to families. Families pay nothing. [Page, S10]
- **Portal's rise** came when people could not meet. It did not last.

### Best lesson (opinion)

**The person paying, the person setting it up and the person enjoying it are different people, and setup is where these products die.** VisitU's children loved it, but half the interviewed parents found setup hard. AV1 families gave robots back unused. A phone-only host helps with this problem, but a room scan adds a new step.

## 5. Headset market

### Trackers disagree

| Measure | IDC | Counterpoint |
|---|---|---|
| Q3 2026, year on year | Mixed-reality headsets −53.5%; VR −18.8% [Page, S38] | VR headsets −5% [Page, S39] |
| Q2 2026, year on year | All AR/VR +5.1% [Snippet, S40] | VR headsets −18% [Page, S39] |
| Meta share, Q3 2026 | 40.5%, from 69.3% a year earlier [Page, S38] | 52%, from 58% [Page, S39] |
| Reasons for the fall | Demand shifting to display glasses (page headline) | Higher prices, few launches, no hardware refresh [Page, S39] |

The categories differ. IDC puts Quest under "mixed reality", and Counterpoint uses one VR group. Both agree that headsets are shrinking and glasses are growing. The IDC page was updated 18 December 2026, and the Counterpoint page is dated 27 November 2026.

### Size, price and direction

- **Installed base:** no reliable figure. Meta says 2025 had its most unique Quest users ever but gave no number. [Page, S41] A "10 million active" claim could not be traced to a source. [Snippet, S42]
- **Unit forecast:** in June 2026 IDC forecast 3.2M mixed-reality headsets for 2026 and 10.4M for 2030. [Page, S43] **Estimate:** a smooth path gives about 5.8M in 2028. Q3 results make even the 2026 base look optimistic.
- **IDC's December view:** mixed reality falls 26.1% in 2026. The total market, including glasses, grows 79.3% in 2027. [Page, S38]
- **Price is rising.** Since 19 April 2026 a Quest 3S costs $349.99 or $449.99 and a Quest 3 $599.99. Meta blames memory costs. [Page, S44]
- **New devices are slow.** Quest 4 is not announced and is reported as no earlier than late 2027. [Page, S45] Kuo says Apple has dropped its Vision Pro successors, while Gurman says one is still in testing. [Page, S46]

### Is the shift to glasses good or bad?

**Bad for this idea through 2028, on balance (opinion).**
- Bad: most glasses sold have no display. IDC expects 13.6M of those in 2026, against 3M display glasses. [Page, S43] They cannot surround someone with another room.
- Bad: display glasses suit "bring them to me", placing the caller in your room. This idea is the reverse, "take me there".
- Good: 100-gram devices could suit frail users better than a Quest. At $1,300 they are not a low-cost option.
- Good: institutions can share a few headsets, so consumer ownership matters less for the first buyers.

## 6. Is there a defensible gap?

**A narrow gap exists. It is in delivery, not technology.**

What a platform could copy in a release: room scanning, phone-made avatars, joining from a phone, and shared visits. Meta has shipped each of these in some form.

What a small team could own that a platform would not add quickly (opinion):
1. **Hospital approval and trust:** consent for children, bystanders and home privacy, plus infection control and ward procedures.
2. **Setup that works for a tired parent**, measured by completed visits without help.
3. **Independence from one headset maker**, now more useful because Meta has left business sales.
4. **Evidence against a normal video call.** I did not find such a comparison. Whoever runs it owns the best sales argument.
5. **Charity and grant funding routes**, which AV1 and AngelEye suggest are how this gets paid for.

These are service advantages. They take time to copy, but they point to a small, slow, contract-based business.

### Reasons to stop

- **A 360 camera removes the main technical claim.** It shows the true live room, including the dog and siblings walking past. A child in the VisitU study singled out seeing the pets. A one-time scan shows a frozen room, and one fixed phone sees only what is in front of it. The saving is roughly a $399 camera [list price, Page, S5].
- **The 360 camera may also be easier for the host.** The one host quoted in the Japanese case preferred it to a phone. [Full, S8] A phone on a stand would avoid part of this problem but limits where the host can move.
- **A reconstructed parent may look wrong** to a sick child or someone with dementia. I found no testing of this.
- **The headset hides the viewer's face.** Half of VisitU families or patients already disliked one-way video.
- **Earlier products had willing users and still faded** or moved to other customers.
- **Buyers have cheaper options**, starting with a tablet and an ordinary video call.

### Reasons to continue

- Children wanted it, and all said they would use it again.
- A headset now has far better tracking than a 2017 phone-in-goggles kit, so side effects may be lower. This is an assumption to test.
- Rendever's 800 communities show that care homes will buy managed VR.
- No large company is clearly serving this need today.

## 7. Competitor table

| Name | Product | Price | Funding | Scale | Status | Live call in family's real home? | Threat |
|---|---|---|---|---|---|---|---|
| VisitU | 360 camera to hospital headset | Not found | Not found | 10-child study; count unknown | No trace after 2018 | **Yes** | Low now; strong precedent |
| Avatour | Live 360 to browser or headset | $149 to $474 a month | About $3M | Not found | Operating, early 2026 | **Yes, possible;** not marketed for it | **High** |
| Rendever | Managed VR for seniors | Not public | $4.5M NIH grant; equity not checked | About 800 communities | Operating | No evidence; shared VR with family instead | **High** in care homes |
| Mynd Immersive | VR therapy for seniors | Not found | Unclear | 500+ planned | Operating | Not described | Medium |
| No Isolation AV1 | Classroom robot | Not found | Not checked | 5,000+ devices | Operating | No, school | Medium, same budget |
| AngelEye Health | Hospital baby cameras | Not found | Not checked | 250+ or 375+, sources differ | Operating | No, reverse direction | Low to medium |
| Meta | Scans, Holograms, WhatsApp | Quest from $349.99; glasses $1,299.99 | n/a | Largest headset maker | Shared scans ended May 2026 | No | **High** |
| Apple | Spatial Personas | $3,699 headset [Page, S46] | n/a | Small | Line in doubt | No | Medium |
| Google Beam | 3D call display | $25,000 plus $500 a month | n/a | Enterprise pilots | Expanding to 2D meetings | No | Low |
| Google Android XR | Likeness avatars | Not checked | n/a | Not checked | Beta | No; spatial meetings planned | Medium |

## 8. Verdict

**Stop on the idea as worded. Keep the need alive with one cheap test.** Confidence: about 75%. Shortlisting, parking or rejecting it is the user's call.

| Judgement | Confidence |
|---|---|
| The experience is not new | 95% |
| Nobody sells the exact phone-scan version | 65%, based on limited searching |
| Platform risk is high | 80% |
| A 360 camera beats scan-plus-phone for a first product | 80% |
| A hospital or care-home service could survive as a small business | 40% |

**The test:** borrow a 360 camera and headsets, and run live home visits with about 10 families through one hospital or care home. Compare them with a tablet video call. Ethics approval and consent would be needed.

**Continue only if** families choose the headset over the tablet after the first week, most set it up without help, and a buyer names a budget.

**What would change the verdict:** VisitU's founder saying it ended for reasons unrelated to demand or cost, or a phone-only 3D person that viewers accept as real.

## 9. Not found or not confirmed

- Why VisitU ended, its price and its hospital count. **Asking the founder, Stefan van Rooijen, is the most valuable next call.**
- Any study comparing a live VR home visit with an ordinary video call.
- Any reason from Meta for ending shared scans beyond the Worlds split.
- Prices for Rendever, Mynd, AV1 and AngelEye; anything on Viva Vita.
- Quest installed base, and VR-only forecasts by year for 2027 and 2028.
- Use of Portal in care homes, and closures of live-360 startups.
- About 32 searches were used, above the budget of 25. Coverage of non-English products is thin.

## 10. Evidence

| ID | Source | Date | Read |
|---|---|---|---|
| S1 | VisitU study, JMIR Pediatrics and Parenting: https://pediatrics.jmir.org/2018/2/e10 (read through Europe PMC, PMC6716480) | 2018 | Full |
| S2 | Fontys: https://fontys.nl/Over-Fontys/Nieuws-tonen-op/De-waarde-van-virtual-reality-in-de-zorg.htm | Date not seen | Snippet |
| S3 | ioplus: https://ioplus.nl/archive/nl/high-tech-coffee-stefan-van-rooijen-over-de-vr-bril-voor-zieke-kinderen/ | 2016-02-17 | Page |
| S4 | Avatour: https://avatour.com/ | Seen 2026-12-22 | Page |
| S5 | Avatour pricing: https://avatour.com/pricing | Seen 2026-12-22 | Page |
| S6 | SiliconANGLE: https://siliconangle.com/2021/05/19/virtual-reality-collaboration-platform-avatour-raises-2-9m-seed-funding/ | 2021-05-19 | Snippet |
| S7 | CB Insights: https://www.cbinsights.com/company/avatour/financials | Seen 2026-12-22 | Snippet |
| S8 | Real-time virtual outing case report: https://www.frontiersin.org/journals/virtual-reality/articles/10.3389/frvir.2024.1269707/full | 2024-05-09 | Full text retrieved; abstract through results read |
| S9 | Fortune: https://fortune.com/2025/12/26/seniors-virtual-reality-vr-headsets-rendever-3d-programs/ | 2025-12-26 | Page |
| S10 | Rendever FAQ: https://www.rendever.com/faqs | Seen 2026-12-22 | Page |
| S11 | VR with distant family, feasibility: https://doi.org/10.1093/geroni/igab014 (PMC8494141) | 2021 | Full text retrieved; abstract and key passages read |
| S12 | Dallas Innovates: https://dallasinnovates.com/dallas-mynd-immersive-to-expand-its-vr-powered-great-american-elderverse-across-texas/ | 2025-12-18 | Page |
| S13 | CB Insights, MyndVR: https://www.cbinsights.com/company/myndvr ; the $4.4M figure is from a search summary citing Texas Monthly via LeadingAge | Date not seen | Snippet |
| S14 | Quality-of-life paper, same programme: https://doi.org/10.1080/10410236.2022.2040170 | 2023 | Abstract |
| S15 | No Isolation: https://www.noisolation.com/av1 | Seen 2026-12-22 | Page (company claims) |
| S16 | AngelEye: https://angeleyehealth.com/better_nicucamera , https://www.angeleyehealth.com/?p=9679 ; Cook Children's: https://cookchildrens.org/about/promise-report/seeing-the-world-through-your-eyes/angeleye-keeps-nicu-families-connected | Seen 2026-12-22 | Snippet |
| S17 | VoluMe: https://arxiv.org/html/2507.21311v1 | 2025-07 | Page |
| S18 | SpAItial, from a search summary: https://digg.com/ai/hktpqs84 is the likely source | 2026-12-01 | Snippet |
| S19 | Apple guide: https://support.apple.com/guide/apple-vision-pro/use-spatial-persona-tana1ea03f18/visionos | Seen 2026-12-22 | Page |
| S20 | UploadVR, visionOS 27: https://uploadvr.com/visionos-27-announced-apple-vision-pro-wwdc-26 | 2026-06-14 | Page |
| S21 | Road to VR, Likeness: https://roadtovr.com/google-android-xr-likeness-avatars-photorealistic/ | 2025-12-11 | Page |
| S22 | Google Meet help: https://support.google.com/meet/answer/16671503 | Seen 2026-12-22 | Page |
| S23 | Moor Insights: https://moorinsightsstrategy.com/research-notes/google-i-o-2026-more-details-on-ai-and-ar-glasses-including-project-aura/ | 2026-06-11 | Page |
| S24 | Computerworld, Mesh: https://www.computerworld.com/article/4100319/microsoft-retires-mesh-app-launches-immersive-spaces-for-teams.html | 2025-12-03 | Page |
| S25 | UploadVR, shared Hyperscape: https://uploadvr.com/horizon-hyperscape-worlds-invite-friends-visit-meta-avatars | 2025-11-20 | Page |
| S26 | Meta forum: https://communityforums.atmeta.com/blog/announcementsblog/updates-to-your-meta-quest-experience-in-2026/1369435 | 2026-03-17 | Page |
| S27 | Meta help: https://www.meta.com/help/quest/1088536553019177/ | Seen 2026-12-22 | Snippet; page did not load |
| S28 | UploadVR: https://uploadvr.com/meta-horizon-worlds-dropping-vr-support/ | 2026-03 | Snippet |
| S29 | Meta Connect 2026: https://www.meta.com/blog/meta-connect-2026-everything-we-announced/ | 2026-09-23 | Page |
| S30 | UploadVR, Holograms: https://uploadvr.com/meta-hologram-realistic-avatars-meta-vr-glasses-connect-2026/ | 2026-09-24 | Page |
| S31 | VR.org, Hologram limits: https://vr.org/articles/meta-hologram-ray-ban-display-h100-call-delay-2026 | 2026-12-19 | Page |
| S32 | UploadVR, business programme: https://www.uploadvr.com/meta-is-shutting-down-its-quest-for-business-program/ | 2026-01-16 | Page |
| S33 | Engadget, Portal: https://www.engadget.com/meta-discontinues-portal-smart-displays-165917491.html | 2022-11-12 | Page |
| S34 | UploadVR, Spaces: https://uploadvr.com/facebook-spaces-shuts-down/ | 2019-10-27 | Page |
| S35 | WIRED mirror: https://wirednews.pages.dev/story/spatial-airbnb-for-nfts ; TweakTown: https://www.tweaktown.com/news/83429/spatial-abandons-vr-meetings-dives-headfirst-into-nfts/ | 2021 (approximate) | Snippet |
| S36 | UploadVR, Altspace: https://uploadvr.com/microsoft-kills-altspace/ | 2023-01-20 | Page |
| S37 | OsloMet, AV1 study of 37 young people: https://oslomet.no/en/research/featured-research/robot-isolation | 2021-03-15 | Page |
| S38 | IDC: https://www.idc.com/promo/arvr | 2026-12-18 | Page |
| S39 | Counterpoint: https://www.counterpointresearch.com/en/insights/global-xr-ar-vr-headsets-market-share-quarterly | 2026-11-27 | Page |
| S40 | IDC Q2 2026, from a search summary: https://www.idc.com/promo/arvr (earlier edition). Another summary gave a 23.3% fall in VR/MR for the same quarter | 2026 | Snippet |
| S41 | UploadVR, Quest users: https://www.uploadvr.com/meta-says-2025-saw-record-quest-users-more-than-100-apps-made-over-1-million/ | 2026-03-17 | Page |
| S42 | Yelzkizi: https://yelzkizi.org/?p=64744 | Date not seen | Snippet; weak source |
| S43 | IDC blog: https://www.idc.com/resource-center/blog/smart-glasses-surge-the-xr-market-is-rewriting-its-own-rules/ | 2026-06-15 | Page |
| S44 | Meta pricing: https://www.meta.com/blog/update-meta-quest-pricing/ | 2026-04-16 | Page |
| S45 | VR.org, Connect 2026: https://vr.org/meta-connect-2026 | Checked 2026-12-17 | Page |
| S46 | MacRumors: https://www.macrumors.com/2026/06/03/kuo-vision-pro-successors-nixed/ | 2026-06-03 | Page |
