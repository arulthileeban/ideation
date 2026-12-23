# Live place: camera, delivery and whether it feels good enough

Date: 2026-12-22. Desk research only. Nothing was built, and no camera, headset or stream was tested.

**Source labels:** [L#] refers to the Evidence table, which says whether the page was read or only seen as a search snippet. **(est.)** is my calculation or estimate. **(opinion)** is judgement. **(background)** is general knowledge not checked in this pass. [T#] points to source E# in the earlier [technical-feasibility.md](../2026-12-22-immersive-calls-notes/technical-feasibility.md).

## Verdict

| Question | Answer | Confidence |
|---|---|---|
| Can a small team build it? | Yes. A rough version takes days to weeks | High |
| Can it be cheap to run? | Yes. About US$0.18 of network cost per viewer-hour at 8 Mbps | High on arithmetic |
| Can a non-technical host set it up alone? | Doubtful with a camera, laptop and stand. In the closest precedent, 3 of 6 parents found that setup complex and slow [L1] | Medium |
| Does it give a sense of being in the place? | Probably, for a still camera and short visits | Medium |
| Are faces a few metres away good enough? | Probably not with a consumer 360 camera. A flat 4K view should show them about four to five times sharper (est.) | Medium-high |
| Is the technology ownable? | Very little. Avatour already sells a standalone 360 camera, browser joining and a headset app [L2, L3] | High |

**Recommendation (opinion): run a cheap three-week test; do not build a product yet.** Use an Insta360 X5 or X4 Air as a USB webcam on a laptop, fixed on a stand. Test it against a US$200 stereo 180 webcam and a plain phone video. If plain video wins on phones and people do not choose the headset again, stop.

## 1. Camera options

**The main trap: recording resolution is not live resolution.** Cameras sold as "8K 360" send far less when live.

| Option | Price | Live picture | Sharpness, pixels per degree (est.) | Live route | Long sessions | Fit for a non-technical host |
|---|---|---|---|---|---|---|
| **Insta360 X5** | US$440 on sale, US$550 list [L4] | USB webcam 2880×1440 [L5]; app RTMP up to 2560×1280, 30 fps, 8 Mbps [L6] | 8 (USB), 7 (app) | USB or RTMP. No HDMI [L7] | No set limit, but stops if too hot [L7] | **Best mainstream choice.** Needs a laptop or phone |
| **Insta360 X4 Air** | US$300 on sale, US$400 list [L4] | Listed as able to stream live [L7]; USB size not confirmed | Not confirmed | Same family | Same | Cheapest 360 candidate |
| **Insta360 X6** | US$700 [L8] | **No live streaming at all** at present [L7] | None | None | — | Avoid |
| **DJI Osmo 360** | About US$400 [L8] | Livestream works only in **single-lens** mode, 1080p [L9] | Not 360 | DJI app | Up to 100 min of 8K recording [L9] | Avoid |
| **Ricoh Theta X** | Not checked | 4K USB; vendor limit about 25 min at 25°C [L10, snippet]. Wireless 4K about 6 min, 2K about 14 min on early firmware [L11] | 11 | USB or RTMP | Poor | Avoid |
| **Ricoh Theta Z1** | Not checked | 4K USB. One developer reports 24 hours or more; needs roughly 0.6–0.9 A of USB power [L12] | 11 | USB or RTMP | Best evidence found, but from 2021–22 | Good backup for long sessions |
| **Ricoh Theta A1** | US$800 [L13, snippet] | Reported to support long live streams in heat [L13, snippet]; size and method not confirmed | Not confirmed | Not confirmed | Promising, untested | Watch |
| **PanoX V2 (Avatour kit)** | US$399, or free with a plan from US$149 a month [L3] | Default 5 Mbps and 15 fps, up to 10 Mbps [L2] | Not confirmed | Camera joins Wi-Fi by itself | 30–45 min alone, 2–3 h with external battery [L2] | **Simplest finished product found** |
| **Labpano Pilot Era** | About US$2,380 [L14, snippet] | 4K standalone | 11 | RTMP, RTSP | Not checked | Too expensive |
| **120 VRcam 02 (stereo 180)** | US$200 in 2024 [L15] | 3840×1920 total, 160° view, stereo, 30 fps [L15] | 12 **per eye** | USB 3 webcam | Not reported | **Best value for headsets**, but poor in low light and from a niche maker |
| **Kandao VR Cam 8K (stereo 180)** | US$3,999 [L16] | "Real 8K 3D" by RTMP or SRT [L16] | About 21 per eye | Encoder, network | Not reported | Professional only |
| **Phone, ultra-wide lens** | Already owned | Often 1080p in a browser; about 106–120° (background) | About 13 at the centre | Browser link | Heat not checked | **Easiest by far**, but no look-around |
| **Meta smart glasses** | Not checked | At most 720×1280, 30 fps; lowers quality when bandwidth drops [L17] | Low | Through a phone app | Reports low-battery and overheating states [L17] | Wrong tool: the view moves with the wearer's head |
| **Multi-camera rig** | Cameras plus computer | High | High | Custom | — | Wrong tool: setup and syncing |

**Heat and battery.** Insta360 lets the camera charge while streaming but warns about heat [L7]. When the camera is linked to its phone app, it suggests 5–10 minutes of rest about every 30 minutes [L18]. **No measured time was found for the X5 used as a USB webcam.** This decides whether a two-hour event works, so test it first.

**iPhone catch.** With an iPhone, the Insta360 app uses the phone's Wi-Fi to reach the camera, so the stream must use mobile data [L7]. That is a poor default for a home host.

**Software terms.**
- Insta360 requires an application, with a reply within three working days. The kit covers the X5, X4 Air, X4 and X3 on Windows, Linux, iOS and Android [L19]. **Mac is not listed.**
- The licence is reported as royalty-free but revocable, and Insta360 can end it at once [L20, snippet]. This is supplier risk.
- Using the camera as a plain USB webcam appears to avoid the kit altogether (opinion). Insta360 documents this only for OBS, so a browser must be tested.

**Setup steps for a host (est.)**

| Setup | Steps |
|---|---|
| Phone only | Open link, allow camera, prop the phone up: 3 |
| 360 camera and laptop | Stand, power, cable, choose webcam mode, open link, pick camera, pick speaker, check picture: about 8 |
| Pre-set mailed kit | Plug in, join Wi-Fi, press start: 3, but someone must prepare, post and support it |

## 2. Delivery

### How sharp does it need to be?

The Quest 3S shows about 20 pixels per degree [L21]. Meta's guide for 360 video aims for 30–60, and gives 7680×3840 as a realistic target with more than 50 Mbps [L22]. A live X5 delivers about 8. **It will use about 40% of the headset's sharpness (est.).**

Meta's figures describe polished recorded video. For ordinary 4K 360 at 30 fps, one older test on an HTC Vive found that 15 Mbps was the minimum for high quality, and no clip earned the top score [L23, snippet].

| Viewer | Minimum worth testing (opinion) | What the X5 gives |
|---|---|---|
| Phone, dragging or tilting the view | 2880×1440 | Meets it, though zooming looks soft |
| Quest 3S, enjoying a place | 3840×1920 | Below it |
| Quest 3S, reading faces at 2–3 m | About 8K 360, or stereo 180 at 4K per eye | Far below it |

### Bandwidth

| Link | Need |
|---|---|
| Host upload, X5 at 8 Mbps | About 12 Mbps steady, leaving headroom (est.) |
| Host upload, 4K 360 | 15 Mbps video, about 20–25 Mbps steady (est.) |
| Viewer download | About 10 Mbps for 8 Mbps video (est.) |
| Avatour's own advice | 10 Mbps up and down; 1–2 Mbps only while standing still [L2] |

**Cellular is a fallback, not a plan.** Ookla's July 2026 figure for US 5G median upload was 12.2 Mbps [L24, snippet]. So about half of tests would fall below what the X5 needs, before counting a crowded venue (est.). When upload drops: lower the picture to 2–3 Mbps, then a still image with live audio. Protect audio first.

### Servers and cost per viewer-hour

One host sends one stream to a relay server, which copies it to each viewer. No video processing is needed if every viewer gets the same picture.

**Formula:** Mbps × 3,600 seconds ÷ 8 ÷ 1,000 = GB per viewer-hour.

| Stream | GB per viewer-hour | Cloudflare at US$0.05/GB [L25] | LiveKit Ship at US$0.12/GB plus US$0.03/hour [L26] |
|---|---|---|---|
| Fallback, 3 Mbps | 1.35 | US$0.07 | US$0.19 |
| **X5, 8 Mbps** | **3.6** | **US$0.18** | **US$0.46** |
| 4K 360, 15 Mbps | 6.75 | US$0.34 | US$0.84 |
| 8K 360, 50 Mbps | 22.5 | US$1.13 | US$2.73 |

- **Example:** 10 viewers for 2 hours at 8 Mbps is 72 GB, or US$3.60 on Cloudflare.
- Cloudflare's first 1,000 GB each month is free [L25]. That is about 278 viewer-hours at 8 Mbps.
- LiveKit's plan costs US$50 a month before overage and includes 250 GB [L26].
- **Hidden cost:** feeding the Insta360 app's RTMP stream into LiveKit would probably need conversion, at US$0.02 a minute or US$1.20 per host-hour [L26]. The laptop browser route avoids this.
- Recording, staff and support are not included. **Support will cost more than servers (opinion):** one 15-minute call at an assumed US$30 an hour is US$7.50, or about 42 viewer-hours of video.

### Joining by link, with no app

| Device | State |
|---|---|
| Quest browser | Meta recommends WebXR Media Layers for immersive video. H.265 and AV1 are supported up to 8K [L27]. **The page does not cover live WebRTC video**, and a 2024 forum question about it had no Meta answer [L28] |
| Vision Pro | Safari supports immersive WebXR sessions, and Apple announced 360 video on web pages in 2025 [L29, snippet]. No proof found of a *live* 360 stream there |
| Phone | Drag to look works in any modern browser. Tilt-to-look on iPhone needs a permission tap (background) |
| Precedent | Avatour guests join from any browser, but its headset users get an app [L2] |

Putting live video on a sphere as an ordinary WebXR texture should work on Quest (opinion), but Meta warns that this route costs more and may lose image quality [L27]. Test it in the first two days.

## 3. Interaction

### Delay

- The telephone standard says most uses are unaffected below 150 ms one way. It advises planners not to exceed 400 ms, and warns that video calls can suffer at much lower delays [L30].

| Use | Acceptable one-way delay (opinion) | Route |
|---|---|---|
| Talking | Under 300 ms good, 300–500 ms tolerable | USB and WebRTC |
| Watching, sometimes waving | 1–2 seconds | WebRTC |
| Watching only | 5–10 seconds | RTMP and ordinary streaming |

**Likely total for this setup: 300–650 ms (est.).** The network should add about 100–200 ms. The camera's own stitching is the unknown: users measured 120–400 ms on one Ricoh model [T35]. No X5 figure was found. Talking may feel slightly awkward.

### Making visitors present

VisitU's one-way link was disliked by half of the parents or patients: home could only hear the child [L1]. In a small test of a 360 camera with a screen for older adults, all six ranked **audio quality** as most important [L31]. A study of remote visits by robot reported immersion from the 360 view, but also privacy problems with bystanders [L32].

**Suggested minimum (opinion):**
1. A good USB speakerphone beside the camera, with echo control.
2. A small screen under the camera showing who is there. A visitor on a phone can show their face; a headset user shows a photo.
3. A light that is on whenever anyone is watching, plus a sound when someone joins.
4. A shared arrow that lets the host see where a visitor is looking. Avatars can wait.

**Limit:** no study was found on how well hosts or guests notice a visitor through a light or small screen. In hybrid meetings, people in the room often overlook remote people [L33, snippet].

## 4. Comfort

| Question | Evidence | Rule |
|---|---|---|
| Still or moving? | In a 50-person trial, shakier 360 video caused more sickness. Three people could not finish 10 minutes of the shaky version [L34] | **Fixed camera only.** Fade out if it is moved |
| Is still video safe? | VisitU used a fixed home camera, yet 5 of 8 children had headache, nausea or dizziness, after 1–30 minutes [L1]. That was 2017 hardware | Do not promise comfort |
| Height | In a 24-person study, about 150 cm suited both sitting and standing viewers. Seated viewers preferred about 140 cm [L35] | 140–150 cm; about 120 cm at a seated table (opinion) |
| Distance | People about 1 m away lowered the rating; the authors advise more than 1 m [L35] | Keep people 1.5–3 m away |
| Session length | VisitU's median use was 15 minutes, though some lasted hours [L1] | Design for 10–20 minutes in the headset; longer on a phone |

**There is a direct conflict:** comfort favours people more than 1 m away, while sharpness favours them closer than 1.5 m.

## 5. Is 360 or 180 really better than a flat 4K view?

**No direct study was found** comparing live 360, stereo 180 and flat 4K for people a few metres away. The arithmetic below is therefore the best guide available.

**Width of a face in pixels (est., 16 cm face, before compression or lens blur)**

| View | Pixels per degree | 1 m | 2 m | 3 m |
|---|---|---|---|---|
| Insta360 X5 through app | 7 | 65 | 33 | 22 |
| **Insta360 X5 through USB** | **8** | **73** | **37** | **24** |
| 4K 360 | 11 | 98 | 49 | 33 |
| Stereo 180 webcam, each eye | 12 | 110 | 55 | 37 |
| 8K 360 | 21 | 195 | 98 | 65 |
| Flat 1080p, 80° lens | 20 | 183 | 92 | 61 |
| **Flat 4K, 80° lens** | **40** | **366** | **183** | **122** |

**What this means:**
- One paper reports that automatic expression reading became unreliable below a head size of about 36×48 pixels [L36]. That is a computer test, not a human one, but the X5 is at that edge at 2 m and below it at 3 m.
- Even flat 1080p should show faces about 2.5 times sharper than the X5.
- The flat advantage is only for faces and detail. A flat picture gives no choice of where to look and does not surround a headset user.

**Evidence for and against 360**

| For | Against |
|---|---|
| VisitU children valued "being at home", and one saw the family dog better than on WhatsApp [L1] | The same study had mixed views on sharpness and requests for better resolution [L1] |
| Immersion reported with 360 in a remote outdoor activity [L32] | The remote person still struggled to understand the surroundings [L32] |
| Older adults liked the immersive view in a small prototype test [L31] | They valued sound above picture, and it was not a comparison with a good flat view [L31] |
| Better cameras are improving | Even the X6 shows stitch lines where a subject sits at the join [L37] |

**Judgement (opinion):**
- **On a phone:** a well-placed flat view will usually win for people and faces. 360 wins only when the room itself is the point.
- **In a headset:** 360 or 180 should win on "being there", and lose on faces.
- **Stereo 180 deserves the first challenge to 360.** It has about 1.5 times the X5's sharpness, plus depth, at less than half the price. A camera against a wall loses little by not seeing behind itself.

## 6. Consent, privacy, recording and music

General information, not legal advice. Laws were checked only at a high level.

| Topic | Position | Product rule |
|---|---|---|
| US audio | Federal law generally needs one party's consent. One 2026 guide lists 13 stricter states, including California, Florida, Illinois, Pennsylvania and Washington. Connecticut and Nevada are stricter for phone calls only [L38]. Whether an unrecorded live stream is covered varies and was not settled here | **Do not record by default.** Tell everyone, everywhere |
| Oregon | Everyone must be told before an in-person or video-conference conversation is recorded [L38] | Spoken notice on join |
| Homes | Hawaii and Maine restrict recording devices in private places without consent [L38] | Never in bedrooms or bathrooms; one-touch lens cover |
| UK and EU | Purely personal use is outside GDPR. That ends if the use is commercial or the footage is made public [L39]. The company providing the service will still have its own duties (background) | Private links, expiry, named guests |
| Events | A paid organiser or venue is unlikely to count as "household" (opinion) | Signs, notice on invitations, a camera-free area |
| Children | Extra care is needed. US children's privacy rules, schools and hospitals were **not checked** | Parent controls the link; no public listing; exclude schools and care sites at first |
| Music | US funeral directors are told they need a separate streaming licence. NFDA's 2027 rate is US$71 per website on top of a US$366 performance licence. Facebook and YouTube may mute even licensed music [L40] | The organiser confirms rights. Private streaming reduces automatic muting; **it does not grant permission** |

**A 360 camera makes consent harder:** nobody can stand "behind" it. A 180 camera leaves a clear unseen side. This is a real product advantage.

## 7. Prototype plan

**Three weeks, one engineer plus one person running tests (est.).**

| Part | Cost |
|---|---|
| Insta360 X5 | US$440–550 |
| Stereo 180 webcam | About US$200, if still sold |
| Quest 3S | About US$300–350 |
| Stand, powered USB hub, cables | About US$70 (est.) |
| USB speakerphone | About US$60 (est.) |
| Servers | About US$0 within free allowance |
| **Total** | **About US$1,070–1,230**, using an owned laptop and phone |

**Week 1: bench test. Stop early if this fails.**
1. Run the X5 over USB for 3 hours at 22°C, then at 30°C.
2. Confirm that Chrome accepts the full 2880×1440 picture.
3. Film a running clock to measure delay from lens to phone and to headset.
4. Show live video in the Quest browser from a link.

**Week 2: simple web page.** One host link, one guest link, two-way audio, drag or tilt on phone, headset view, join sound and light. No accounts and no recording.

**Week 3: real places.** Ten non-technical hosts, each with two or three remote guests. Compare X5, stereo 180 and the host's own phone, in mixed order, with people at 1.5 m and 3 m. Put audio through the same speakerphone each time.

| Measure | Pass | Stop or change |
|---|---|---|
| Host setup without help | 8 of 10 in under 10 minutes | Fewer than 6 of 10 |
| Heat | 3 hours, no shutdown | Under 90 minutes |
| Delay, lens to eye | Under 500 ms | Over 800 ms |
| Upload and dropouts | Under 1% frozen time at 10 homes or venues | Over 3% |
| Faces at 3 m | 80% correctly name the expression | Under 60%, or 25 points below phone video |
| Comfort at 15 minutes | No more than 1 in 10 stops early | 3 in 10 |
| "Being there", 1–7 | 360 or 180 beats phone video by 1 point | No difference |
| **Unprompted second visit within 7 days** | **5 of 10 pairs choose the look-around version** | **2 or fewer** |
| Host comfort | 8 of 10 would invite visitors again | Under 6 |

These thresholds are opinions and the sample is small. Set them before testing and treat results as direction, not proof.

### Minimum product a team of two or three could sell

**A hosted "live visit" for one event or place (opinion):** a pre-set kit arrives by post, the host presses start, guests join by private link, and a person is available if it fails. Include consent wording, join light, sound check, automatic drop in quality and link expiry. Start with 10 guests and 2 hours. Estimated build: 3–4 months after a successful test.

**What would be proprietary?**

| Asset | Strength |
|---|---|
| Camera, streaming, web viewer | None. Off-the-shelf |
| Three-step host setup and remote monitoring | Weak to moderate. Copyable, but tedious |
| Visitor-presence device: light, screen, gaze arrow | Weak to moderate, if tests show it changes behaviour |
| Venue relationships, installed kits, booking channel | **The only plausible lasting advantage** |

## Recommended setup

| Item | Choice |
|---|---|
| Camera | Insta360 X5 as a USB webcam. Stereo 180 webcam as the challenger |
| Position | Fixed stand, 140–150 cm high, people 1.5–3 m away |
| Host device | Laptop with a browser link, wired power, home or venue Wi-Fi |
| Sound | USB speakerphone |
| Delivery | WebRTC relay, 8 Mbps, falling to 2–3 Mbps |
| Viewer | Browser on phone or Quest, no app |
| Cost | About **US$570–680** per host kit, excluding laptop (est.) |

**Weakest link: faces and fine detail.** The live camera output, not the headset or the network, sets this limit. Second is host setup, because the recommended kit has the same parts as the one half of VisitU's interviewed parents found complex. Heat over 2–3 hours is the largest untested risk.

**Verdict:** technically easy, cheap to deliver and not technically defensible. It is worth a US$1,100–1,200 test for places where the *surroundings* are the attraction. It is a poor choice where reading faces is the point. Confidence that it can be built: **high**. Confidence that people prefer it to good flat video: **low to medium in a headset, low on a phone**.

## Not found

- X5 delay, maximum run time and heat as a USB webcam.
- Confirmation that a browser accepts the X5 directly at full resolution.
- X4 Air USB resolution; current price and stock of the stereo 180 webcam; its delay and heat.
- PanoX V2 live resolution and delay.
- A tested, link-only live 360 stream on Quest 3S or Vision Pro.
- Any study comparing live 360, stereo 180 and flat 4K for people at 2–3 m.
- Evidence on hosts' reactions to a visitor light or screen.
- UK regulator guidance on home cameras: the page was blocked.
- The Insta360 licence itself: the page was blocked, so terms come from a search summary.

## Evidence

"Read" means the page was fetched and read, in full text or through an extraction tool. "Snippet" means only a search summary was seen. All accessed 2026-12-22.

| # | Used for | Source | Date | Access |
|---|---|---|---|---|
| L1 | VisitU: kit, setup, side effects, use length, sharpness, one-way link | https://pmc.ncbi.nlm.nih.gov/articles/PMC6716480/ | 2018-12-13 | Read (barriers and use sections, full-text copy). 10 patients |
| L2 | Avatour guide: bitrate, battery, joining, headset app | https://stefan-hesse.github.io/test-repository/dist/avatour-guide-embed.html | Undated | Read. Copy on a personal repository, not Avatour's own site |
| L3 | Avatour prices and PanoX V2 | https://avatour.com/pricing | Undated | Read |
| L4 | X5 and X4 Air prices | https://store.insta360.com/product/x5 ; https://store.insta360.com/product/x4-air | Undated | Read. Sale prices |
| L5 | X5 webcam mode, 2880×1440, OBS | https://onlinemanual.insta360.com/x5/en-us/camera/appuse/obs | Undated | Read |
| L6 | RTMP sizes and bitrate | https://onlinemanual.insta360.com/app/en-us/operation-tutorial/live/rtmp-publish-streaming-facebook-youtube | Undated | Read |
| L7 | X6 cannot stream; no HDMI; time limits; charging; iPhone data | https://onlinemanual.insta360.com/app/en-us/operation-tutorial/live/live-streaming | Undated | Read |
| L8 | X6 US$700; Osmo 360 about US$400 | https://www.engadget.com/2234775/insta360-x6-review/ | Updated 2026-08-12 | Read |
| L9 | Osmo 360 livestream is single-lens 1080p; run time | https://www.dji.com/360/faq ; https://www.dji.com/360/specs | Undated | Read. Osmo 360 II not checked |
| L10 | Theta X 4K live about 25 min | https://topics.theta360.com/uk/?p=1818 | Reported as 2025-01 | Snippet; link now redirects to a support index |
| L11 | Theta wireless streaming times | https://blog.ricoh360.com/en-plugin/wireless-live-streaming | Undated, old firmware | Read |
| L12 | Theta Z1 long streaming and power | https://community.theta360.guide/t/24-hour-4k-live-streaming-with-z1-how-to-and-setup-tips/6684 | 2021-04 to 2022-06 | Read. Forum |
| L13 | Theta A1 price and heat claim | https://us.ricoh-imaging.com/products/ricoh360-theta-a1 ; https://dc.watch.impress.co.jp/docs/news/2019419.html | 2025 | Snippet |
| L14 | Pilot Era price and streaming | https://store.panox.com/products/pilot-era ; https://www.adorama.com/lppe.html | Undated | Snippet |
| L15 | 120 VRcam 02 | https://deovr.com/blog/120-vrcam-02-webcam-review-a-great-budget-option-for-live-streaming-vr-in-2024 | 2024-03-01 | Read. The site serves VR video, so may favour the format |
| L16 | Kandao VR Cam 8K | https://store.kandaovr.com/america-channel/en/products/vr-cam-8k-3d-vr180-camera | Undated | Read |
| L17 | Meta glasses camera limits | https://mixed-news.com/en/meta-dat-camera-720x1280-lower-resolution-higher-quality/ | 2026-10-13 | Read |
| L18 | Heat advice for X series | https://onlinemanual.insta360.com/x5/en-us/troubleshooting/heating/over-heating | Undated | Read |
| L19 | Developer kit access and platforms | https://onlinemanual.insta360.com/developer/en-us/resource/sdk | Undated | Read |
| L20 | Developer licence terms | https://www.insta360.com/support/supportcourse?post_id=20734 | Undated | Snippet; page blocked |
| L21 | Quest 3S sharpness and price | https://www.uploadvr.com/quest-3s-specs/ | Undated | Read |
| L22 | Meta 360 video guidance | https://developers.meta.com/horizon/documentation/android-apps/media-requirements/ | Undated | Read |
| L23 | 15 Mbps minimum for 4K 360 | Search summary of 360 video quality studies; likely https://www2.mdpi.com/2076-3417/9/16/3384 | 2019 | Snippet; exact paper not confirmed, so treat as weak |
| L24 | US 5G median upload 12.2 Mbps | https://www.lightreading.com/5g/american-5g-is-not-up-to-scratch-for-ai-ookla | 2026-07 | Snippet. A related article confirmed the report but not this number: https://broadbandbreakfast.com/ookla-u-s-5g-mobile-networks-lack-ai-readiness/ |
| L25 | Cloudflare price | https://developers.cloudflare.com/realtime/sfu/platform/pricing/ | Updated 2026-09-22 | Read |
| L26 | LiveKit price | https://livekit.com/pricing.md | Undated | Read |
| L27 | Quest browser video | https://developers.meta.com/horizon/documentation/web/browser-video/ | Undated | Read |
| L28 | Quest live-video codec question | https://communityforums.atmeta.com/discussions/dev-other-dev/h265av1-hardware-decoding-support-for-webrtc-on-quest-3-using-browser-app/1230235 | 2024-08 | Read. Forum |
| L29 | Vision Pro web support | https://developer.apple.com/videos/play/wwdc2025/237/ ; https://developer.apple.com/videos/play/wwdc2024/10066 | 2024-06, 2025-06 | Snippet |
| L30 | Delay limits | https://www.cs.columbia.edu/%7Eandreaf/new/documents/other/T-REC-G.114-200305.pdf | 2003-05 | Read (relevant passages) |
| L31 | Telepresence Lantern | https://arxiv.org/pdf/2308.16052 | 2023-08 | Read (results). 6 older adults |
| L32 | 360 view on a telepresence robot | https://ricelab.github.io/papers/heshmat2018beam | 2018 | Read (abstract only; full paper unavailable) |
| L33 | Remote people overlooked in hybrid meetings | https://pmc.ncbi.nlm.nih.gov/articles/PMC7675384 | 2020 | Snippet; source inferred from search results |
| L34 | Shaky versus stable 360 | https://pmc.ncbi.nlm.nih.gov/articles/PMC6839361/ | 2019 | Read (methods, discussion, conclusion). 50 healthy adults; both versions moved |
| L35 | Camera height and distance | https://www.medien.ifi.lmu.de/pubdb/publications/pub/keskinen2019ieeevr/keskinen2019ieeevr.pdf | 2019 | Read. 24 students |
| L36 | Face size and expression recognition | https://arxiv.org/pdf/1709.03126 | 2017-09 | Read (passage citing an earlier study) |
| L37 | X6 stitch lines | https://www.engadget.com/2234775/insta360-x6-review/ | Updated 2026-08-12 | Read |
| L38 | US recording laws | https://recordinglaw.com/united-states-recording-laws/ | Law stated as of 2026-11-01 | Read (first part of a long page). Not an official source |
| L39 | GDPR household exemption | https://dataprotection.ie/en/faqs/general/what-household-exemption | Undated | Read. Irish regulator |
| L40 | Funeral streaming music licence | https://www.nfda.org/your-business/business-resources/music-webcasting/ | 2027 rates | Read |

Method: 29 web searches (the brief suggested about 25), plus page reads.
