# Technical feasibility: visiting a person in their scanned room

Date: 2026-12-22. Desk research only. Nothing was built, and no headset was tested.

**Source labels:** [E#] refers to the Evidence table, which says whether the page was read or only seen as a search snippet. **(est.)** is my calculation or estimate. **(opinion)** is judgement. **(background)** is general knowledge not checked against a source in this pass.

## Verdict

| Question | Answer | Confidence |
|---|---|---|
| Can 2–3 engineers build a seated demo in 2026-27? | Yes, in about 3–4 months, if the viewer stays in one virtual seat facing the phone | Medium-high |
| Can they build the full idea (separate live 3D host placed into a scan, viewer walks freely) at a quality people want? | No, not reliably | Medium-high |
| Can they build a narrower version people might want? | Plausible, unproven: live video with depth in front, scanned room around it | Low-medium |
| Will people prefer it to a good video call or a live 180/360 camera? | Unknown. No study found that compares them for family calls | Unknown |

**The main design finding (opinion):** do not cut the host out and paste them into the scan. Keep the phone's whole live picture, including the chair or bed, give it depth, and use the scan only for what the phone cannot see. This avoids most of the seating, lighting and occlusion problems in section 4. Its weak point is the visible join between live and scanned areas.

**Hardest unsolved problem:** a live, believable, full-body 3D person from one ordinary phone, in stereo at conversation distance, with no pre-capture, that stays solid when they turn, use their hands, sit in furniture or get partly covered. No system was found that has shown all of this, and the closest ones have released no usable code.

**Platform risk:** Meta announced photoreal, full-body "Hologram" calling in September 2026 for its US$1,300 glasses, due spring 2027, with Quest 3 "eventually" [E9, E10]. It shows the *person*, not their *room*, and full-body 3D is described only between glasses wearers. The room, and a host with only a phone, are what remains distinctive.

## 1. Scanning the room with a phone

| Item | Finding |
|---|---|
| Scaniverse | Phone app, free on-device mode. The free plan has no commercial rights; Pro (US$50/month) does [E14]. Vendor claims about a minute to process on device [E15] and roughly 25 MB for a rich scene, against 250 MB uncompressed [E16] |
| Polycam | US$30/month Basic; its Space mode needs a LiDAR iPhone or iPad Pro [E14] |
| Meta Hyperscape | Best mix of quality and smoothness in one September 2026 comparison [E13], but it scans with the **headset**, not a phone. Takes 5–10 minutes of walking plus 1–8 hours of processing [E11]; one reviewer needed about 15 minutes, a 10-minute upload and about 4 hours [E12]. No raw file is given to the user [E11] |
| Build your own | Open-source training on a rented GPU: 20–40 minutes, about US$0.30–0.60 a room (est., from [E21] prices) |
| File size after trimming to 150,000 splats | About 37 MB raw, 3–5 MB compressed (est.) |

Meta's Help Center reportedly says Hyperscape sharing and invites ended on 12 May 2026, leaving scans view-only (snippet; the page would not load) [E17]. So the closest ready-made "visit my room" product existed and its social part was withdrawn. The reason was not found.

**What goes wrong:**
- **Mirrors:** called the worst problem by one reviewer [E12]; general guidance also warns about mirrors, glass and chrome [E18]. Shiny appliances did look good in another test [E11].
- **Windows:** no direct test found. Expect outside views and daylight to be wrong later (opinion).
- **Dim areas, fast movement, plain ceilings, moved objects:** all produced visible faults [E12].
- **Under and behind furniture:** badly distorted where never scanned [E11].
- **Standing still and turning on the spot:** the natural thing for a tired person to do, and standard camera-position software fails on it. A research method improves it, tested on only five real rooms [E19].
- **Staleness:** the scan is one moment. Moved chairs, a raised hospital bed or night-time will not match.

**Can an untrained or elderly person do it?** No usability study was found. General guidance asks for 200–500+ overlapping photos for large scenes, steady movement and locked exposure [E18]. **Opinion:** a helped family member probably can; a frail person or hospital patient should be assumed unable to. A visitor or carer would do the scan, and scanning a shared ward raises consent problems.

## 2. Showing the room on a Quest 3 or 3S

| Source | Result |
|---|---|
| Meta Spatial SDK docs (updated Nov 2025) | Avoid more than 150,000 splats; only one splat object at a time [E1] |
| SplatXR, MIT licence (Oct 2026) | 72 fps at 50,000 and 100,000 splats; about 59 fps at 200,000; **36 fps in dense indoor views at 200,000** [E2] |
| vr.org (July 2026) | Practical standalone limit "closer to a few hundred thousand" [E3] |
| GSVision app | Recommends 700,000; lag noticeable near 1.2 million; visible holes from the limit [E13] |
| Hyperscape | Smooth on device, splat count not published [E13] |
| PC streaming | 5 million splats at 30–40 fps on an RTX 4070 Super [E13] |

The figures disagree because the renderers and tests differ. Plan on 100,000–200,000 splats unless you write a better renderer. Most published tests name Quest 3, not 3S. The two share a processor (background), but test on a 3S.

**Budget clash:** Gracia's high-quality moving content uses 120,000 splats per frame at 75 Mbps; its 17 Mbps mode uses 15,000 with a significant quality drop [E4]. A splat room plus a splat person would use the whole budget. This favours a seated viewer, because the room can be trimmed for one position, and a person drawn as textured depth rather than splats (opinion).

**Standalone or cloud?** Choose standalone for headset viewers. A room rendered in the cloud makes every head movement depend on the network. Use cloud rendering only for phone or tablet viewers; Hyperscape made the same split [E20].

**Cloud cost, December 2026 list prices per GPU-hour:** A5000 US$0.27, L4 US$0.69, A6000 US$0.69, RTX 4090 US$0.89, RTX 5090 US$1.39 [E21]. With one GPU per call plus idle time, allow **US$1–3 per call-hour** (est.). One hour a week is about US$4–13 a month, which matters at consumer prices.

## 3. A live 3D person from one phone camera

| System | Shown | Not shown, or a catch | Usable code? |
|---|---|---|---|
| **VoluMe** (Microsoft, ICCV 2025) | 28 fps on a laptop with an RTX 4090 Mobile; no pre-capture; views up to 40° off the camera [E5] | Face-centred region only; ordinary screen, not a headset; hands and held objects are weak; no user study [E5] | None on the project page [E6] |
| **Mon3tr** (HKUST, Jan 2026) | Paper reports full body, about 60 fps on Quest 3, about 80 ms, under 0.2 Mbps [E7] | **Needs a 1–2 minute multi-camera recording of each person**, repeated for new clothes. Live side used an RTX 5090 D. Project page showed no Quest demo: "Coming soon" [E7, E8] | Demo-code button is a placeholder [E8] |
| **PrismMirror** (Mar 2026) | 24 fps at 512 pixels on an A6000; within ±30° of the front [E22] | No headset or stereo test. Hands vanish and faces distort in large or sudden motion [E22] | Repository says "Under construction", no licence [E23] |
| **Fast SAM 3D Body** (Mar 2026) | Body pose and shape in 65 ms on an RTX 5090 [E24] | A body model, not a photoreal likeness; side-on self-occlusion causes jitter [E24] | MIT code; underlying Meta model has its own SAM licence, which I read and which has no non-commercial clause, but take legal advice [E23] |
| **FlashDepth** (2025) | Depth for live video at about 2K and 24 fps [E25] | Depth of visible surfaces only; nothing behind the person. GPU not checked | Apache-2.0 [E23] |
| **Meta Hologram** (Sep 2026) | Hands-on writers found it very realistic; full body on the glasses [E9, E10] | Generated from audio and headset sensors, not a camera view of the real person at that moment. "2.5D"; breaks if you walk around it. Meta servers; no developer access yet [E9, E10, E26] | No |

**Resolution (est.):** a seated person at 1.5 m fills about 47° of view. A 512-pixel output gives about 11 pixels per degree, roughly half of what a Quest 3S can show (about 20, background). A 1080p or 4K phone picture is sharper. This is a further reason to show the real video with added depth rather than a regenerated person.

**Viewing angle (est.):** if the viewer's virtual seat is where the phone stands, 1.5 m from the host, a 30 cm lean is only about 11°. The 30–40° limits equal about 0.9–1.3 m of sideways movement. **Seated viewing fits today's methods; walking around the host does not.**

**Is a flat cut-out good enough? (est.)** At 1.5 m, 30 cm of body depth gives about 8 pixels of difference between the eyes, so a flat figure will look like cardboard. At 3 m it is about 2 pixels, so flat is much more forgivable. Place the viewer 2–3 m away in the first test.

**iPhone depth sensors:** Record3D already streams colour plus depth from an iPhone, but only on the local network, with lossy depth [E27]. A custom app would be needed for calls, and older or Android phones would need software depth.

## 4. Putting the host into the scanned room

| Problem | State | Practical answer |
|---|---|---|
| Finding the phone in the scan | Good in research: 1.4 cm and 0.37° median on a standard indoor set, about 2 s on an RTX 4090 [E28]. Real homes with changed furniture will be worse (opinion) | Run once per call, and again if the phone is bumped |
| Scale | Photos alone do not give true size (background) | Use the phone's motion tracking or LiDAR while scanning |
| Seating | A few centimetres of error shows as floating or sinking (opinion). The live chair may have moved | Keep the live chair or bed in the picture; do not cut out the person |
| Lighting | Scan and call happen at different times. No drop-in live fix found | Match overall colour; blend the edges; offer a dimmed surround |
| Furniture in front | Works only if the scan is accurate and unchanged | Trust the live picture inside the camera's view |
| Host moves | Fine inside the frame; quality falls when turned or close | Wide lens; recentre the crop |
| Host leaves | No live data, so nothing truthful to show | Fade at the edge, keep audio, say "out of view". Never leave a frozen or invented person |
| Another person enters | A host-only system would hide them | Showing the whole live picture handles it, and is more honest |

**Recommended layout (opinion):** "live in front, scan around". A phone's ultra-wide lens covers roughly 100° or more (background), which is most of what the viewer sees when facing the host. The scan fills the sides, behind and above. Mark the scanned part subtly, for example slightly dimmed, so the viewer knows it is not live. This matters for safety: someone checking on a parent must not mistake an old scan for the present.

## 5. Delay, bandwidth, comfort and simpler alternatives

**Delay for the live host: about 200–350 ms one way (est.).** Capture and encode 50 ms, upload 30–60, GPU 40–65, re-encode 15, download 30–60, buffering 30–60, display 20–30. That is usable but slower than a good video call. Research figures such as Mon3tr's 80 ms are lab results.

This delay hurts conversation, not balance, **as long as the headset draws the room itself**. Head-movement delay is a separate matter: about 20 ms is the usual target, according to a vendor page [E29], and a 2022 study links head-pose mismatch to sickness [E30].

**Bandwidth**

| Link | Need |
|---|---|
| Host upload, 1080p | 2–5 Mbps (est.) |
| Viewer download, colour plus depth | 4–10 Mbps (est.) |
| Moving splats | 17–75 Mbps [E4] |
| Room file | One download of 3–25 MB (est., [E16]) |

Home broadband is normally enough. For hospitals, **no independent measurement of guest Wi-Fi upload was found**. A Wi-Fi vendor suggests 1–3 Mbps each way for a video call and per-device limits of 5–10 Mbps [E31]. Assume sign-in pages, blocked direct connections and variable upload. Offer mobile data as a fallback.

**Comfort:** a 12-person study found free head movement raised presence over fixed or rotation-only viewing. It "could mitigate" sickness, but the authors call the sickness effect "not clear". It used single objects and an older Quest tethered to a PC [E32]. Another study found less nausea with synthetic head movement than in plain 360 video, but no change in other sickness measures [E33]. No evidence was found on 30–60 minute calls or on frail older viewers.

**Alternatives compared (scores are opinion)**

| Option | Presence, seated | Effort | Main weakness |
|---|---|---|---|
| Phone video on a big virtual screen | Low | Days | Not "being there" |
| **Live 360 camera** | Medium | 1–3 weeks | No depth; swimming feeling when leaning; extra device. Insta360 X5 is US$550 [E34] |
| **Live stereo 180 camera** | **High** facing the host | 3–6 weeks | Extra device; nothing behind; fixed eye spacing; no off-the-shelf low-delay product found |
| **Live phone video with depth + scan around it** | Medium-high if the join works | 3–4 months for a demo | Join, stale scan, GPU cost |
| Separate 3D host inside a full scan | Highest in theory | 12+ months, may fail | Everything in sections 3 and 4 |

**Most presence per unit of effort: live stereo 180**, if the host will accept a dedicated camera. Everything shown is real, live and in true stereo, with no scan. Live 360 is the cheapest way to test "I am in their room", but watch delay: users of one Ricoh model measured about 120–400 ms at 1K–2K in 2022, with some overheating [E35]. The phone-only design wins only if removing the extra device matters a lot to buyers. That is a customer question, not a technical one.

## 6. The viewer's hidden face

| Option | How the host experiences it | Fit |
|---|---|---|
| Voice plus a recent photo | Simple and honest, a bit like a phone call | **Prototype** |
| Cartoon avatar from the headset | Shows head and hand movement; may feel odd to older relatives (opinion). Already possible for third parties [E36] | Optional |
| Photoreal avatar | Quest 3S has no face or eye tracking (background), so expressions would be guessed from voice. Meta does voice-driven versions [E9]; Google's Likeness uses the Galaxy XR's eye and face sensors [E37]. No public Meta interface yet [E26] | Wait; do not build |
| Second phone filming the viewer | Real, but shows someone wearing a headset | Honest fallback |
| Viewer uses a tablet instead | Normal two-way video; host sees a real face | **Best for emotional calls** |

This is a serious product limit. The host, perhaps the lonely or ill person, gets a *worse* call than ordinary video so that the viewer gets a better one. Start headset sessions with a few minutes of normal video, and let the viewer switch at any time. Put the viewer's picture on the host's phone so the host looks towards the viewer's virtual position.

## 7. Staged build plan

Times are for people building it; all are estimates.

**Stage 0: test the feeling, 1–2 weeks, one engineer**
- Parts: Quest 3S about US$350 list [E38], 360 camera about US$550 [E34], stand about US$30. **About US$930, or US$380 with a borrowed camera.**
- Compare three seated conditions with 8–10 real pairs: (A) ordinary video call, (B) live 360 in the headset, (C) a scan of the host's room, made with existing tools, with their live phone video placed as a flat panel 2.5–3 m away.
- C is crude but tests the core claim with no new AI. Expect about a week of Unity and video-call work.
- **Go on only if** most viewers choose B or C over A for a second call, and most hosts do not find it worse than A. Set the numbers before starting. If B beats C clearly, drop the scan and look at a camera product.

**Stage 1: seated demo, 3–4 months, two engineers**
- Add live depth, phone position matching, live-in-front layout, blended join and "out of view" handling.
- Budget: about US$2,000–4,000 for devices and GPU time, excluding pay.
- Check: 72 fps on a real 3S; under 350 ms; a 30-minute call; no floating or cardboard complaints from most testers.

**Stage 2: minimum product, a further 6–9 months, three people**
- One host app, one Quest app, tablet view, helped scanning service, consent and scan deletion, network fallback to plain video.
- Limits: one host, one seated viewer, one room, viewer within about 50 cm of the start point.
- Leave out: walking around, touch, photoreal viewer face, hospital roll-out.

**Do not start** a custom single-camera 3D person model. It is a research project that Meta, Microsoft and Google are better placed to win.

## What would change this view

- Usable, commercially licensed code for full-body live 3D from one camera, shown in stereo.
- Meta opening Hologram or Hyperscape to outside developers. This helps the build and weakens the moat.
- Stage 0 showing a flat panel in a scan already feels like a visit. The hard AI would then be unnecessary.

## Not found

- Any product or paper showing the full idea end to end: phone scan, live single-phone 3D host, correct placement, standalone Quest.
- User studies comparing scan-plus-live-person with live 360, stereo 180 or video for family calls.
- Usability of phone room scanning by older people.
- Frame rates for a room and a live person together on a Quest 3S.
- Published live person quality in stereo at 1–2 m.
- Measured hospital guest Wi-Fi upload speeds.
- A 2021 study of 21 senior-living residents using VR with distant family looks relevant, but the page was blocked, so its results are not used [E39].

## Evidence

"Read" means the page was fetched and read through an extraction tool, except where the text was read directly. "Snippet" means only a search summary was seen. All accessed 2026-12-22.

| # | Claim used for | Source | Date | Access |
|---|---|---|---|---|
| E1 | 150,000-splat guidance, one splat | https://developers.meta.com/horizon/documentation/spatial-sdk/spatial-sdk-splats/ | Updated 2025-11-10 | Read |
| E2 | SplatXR frame rates, licence | https://radiancefields.com/splatxr-brings-interactive-gaussian-splats-to-quest-3 and https://github.com/splatxr/splatxr | 2026-10-29 | Read |
| E3 | Practical standalone ceiling | https://vr.org/articles/gaussian-splatting-vr-siggraph-2026 | 2026-07-20 | Read |
| E4 | Gracia splats and bitrate | https://www.uploadvr.com/gracia-moving-volumetric-captures-now-streamable/ | 2026-05-19 | Read |
| E5 | VoluMe results and limits | https://arxiv.org/html/2507.21311v1 | 2025-07 | Read |
| E6 | VoluMe: no code listed | https://microsoft.github.io/VoluMe | Undated | Read |
| E7 | Mon3tr results and limits | https://arxiv.org/html/2601.07518v1 | 2026-01-12 | Read |
| E8 | Mon3tr: placeholder code, no VR demo | https://mon3tr3d.github.io | Undated | Read |
| E9 | Meta Hologram method, limits, Quest timing | https://uploadvr.com/meta-hologram-realistic-avatars-meta-vr-glasses-connect-2026/ ; price and date also https://www.meta.com/blog/meta-vr-glasses-announcement-meta-connect/ | 2026-09-24 | Read |
| E10 | Hologram hands-on, "2.5D" | https://roadtovr.com/hands-on-meta-hologram-avatars-vr-glasses/ | 2026-09-28 | Read |
| E11 | Hyperscape scan, faults, no raw file | https://uploadvr.com/meta-horizon-hyperscape-photorealistic-scene-capture-quest-3 | 2025-09-17 | Read |
| E12 | Hyperscape review: time, mirrors, dim areas | https://skarredghost.com/2025/09/29/meta-horizon-hyperscape-capture-review-2/ | 2025-09-29 | Read |
| E13 | Quest splat viewer comparison | https://www.uploadvr.com/the-best-ways-to-view-gaussian-splats-on-quest/ | 2026-09-17 | Read |
| E14 | Scaniverse and Polycam prices, rights (a competitor's page) | https://www.skyebrowse.com/news/posts/polycam-vs-scaniverse | Updated 2026-12-02 | Read |
| E15 | Scaniverse about one minute (vendor) | https://scaniverse.com/news/creating-splats-which-app-to-choose | Undated | Snippet; page now redirects |
| E16 | 25 MB against 250 MB (vendor) | https://scaniverse.com/news/spz-gaussian-splat-open-source-file-format | Undated | Snippet |
| E17 | Hyperscape sharing ended 2026-05-12 | https://www.meta.com/help/quest/1088536553019177/ | Undated | Snippet, seen in two searches; page would not load |
| E18 | Capture guidance, photo counts, mirrors | https://developer.playcanvas.com/user-manual/gaussian-splatting/creating/taking-photos/ | Undated | Read |
| E19 | Turning on the spot breaks standard tools | https://arxiv.org/html/2507.06109v2 | 2025 | Read |
| E20 | Hyperscape on device in VR, cloud for phones | https://uploadvr.com/horizon-hyperscape-worlds-invite-friends-visit-meta-avatars | 2025-11-20 | Read |
| E21 | GPU prices | https://www.runpod.io/pricing | Updated 2026-12-15 | Read |
| E22 | PrismMirror results and limits | https://arxiv.org/html/2603.15433v1 | 2026-03 | Read |
| E23 | Code status and licences | https://github.com/rslinfy/PrismMirror ; https://github.com/yangtiming/Fast-SAM-3D-Body ; https://github.com/facebookresearch/sam-3d-body ; https://github.com/Eyeline-Labs/FlashDepth | Checked 2026-12-22 | Read directly (metadata; PrismMirror readme; SAM licence) |
| E24 | Fast SAM 3D Body speed and limits | https://arxiv.org/html/2603.15603v1 | 2026-03-16 | Read |
| E25 | FlashDepth speed | https://arxiv.org/abs/2504.07093 | 2025-04 | Read (abstract) |
| E26 | No developer access to Hologram yet | https://vr.org/articles/meta-hologram-voice-driven-ray-ban-display-whatsapp-2026 | 2026-09-28 | Read |
| E27 | Record3D local-only, lossy streaming | https://github.com/marek-simonik/record3d-simple-wifi-streaming-demo and https://apps.apple.com/us/app/id1477716895 | Undated | Snippet |
| E28 | Phone position accuracy and speed | https://arxiv.org/html/2409.16502v3 | First posted 2024-09 | Read |
| E29 | About 20 ms target (vendor) | https://support.varjo.com/hc/en-us/latency | Undated | Read |
| E30 | Head-pose mismatch and sickness | https://link.springer.com/article/10.1007/s10055-022-00732-5 | 2022 | Snippet; login redirect |
| E31 | Hospital Wi-Fi guidance (vendor) | https://www.purple.ai/en-gb/guides/hospital-guest-wifi-patient-experience | Undated | Snippet |
| E32 | Head movement, presence, 12 people | https://people.cs.nycu.edu.tw/~chuang/pubs/pdf/2024mipr1.pdf | 2024 | Read directly (results and conclusion) |
| E33 | Less nausea than plain 360 | https://arxiv.org/abs/2103.03898 | 2021-03 | Read (abstract) |
| E34 | Insta360 X5 price | https://www.insta360.com/product/insta360-x5 | Undated | Snippet; live-streaming quality not confirmed |
| E35 | Ricoh Theta X delay, user tests | https://community.theta360.guide/t/theta-x-reducing-latency-for-livestreaming/8401 | 2022-09 to 2022-10 | Read |
| E36 | Meta avatar usable as a camera feed or through its SDK | https://vr.org/articles/mixed-reality-link-meta-avatar-camera-windows-2026 | 2026-09-21 | Snippet |
| E37 | Android XR Likeness | https://uploadvr.com/samsung-galaxy-xr-android-xr-likeness-beta-travel-mode | 2025-12-08 | Read |
| E38 | Quest 3S 128 GB, US$349.99 | https://www.meta.com/quest/quest-3s/buy-now/ | Undated | Snippet; sale prices vary |
| E39 | Senior-living VR study, not used for findings | https://pmc.ncbi.nlm.nih.gov/articles/PMC8494141/ | 2021 | Snippet; page blocked |

Method: 29 web searches (the brief suggested about 25), plus page reads and repository checks.
