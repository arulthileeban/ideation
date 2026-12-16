# Obscure, non-US and lab gadgets that AI could now make work: ideation notes

- Date: 2026-12-16
- Lens: the long tail a US tech-press scan misses, meaning Japanese, Korean, Chinese and European consumer gadgets; crowdfunded hardware that failed or never shipped; and lab prototypes (MIT Media Lab, CMU, Georgia Tech, Goldsmiths, Sony CSL, ATR, Disney Research and others), 1996–2026.
- Mode: creative ideation, not verification. These are raw notes, not a report under FRAMEWORK.md. Nothing here is a shortlist call.
- Method and limits: 12 web searches, read from search-result summaries. Pages were not opened, so treat checked items as lightly checked. Everything else is tagged *(from memory, unverified)*. Speculation is labeled **Speculative**. Precise figures appear only where a checked source gave them; elsewhere I use "?" or a rough range.
- Excluded, as the first scan covered them: Laundroid, FoldiMate, Lighthouse AI, Moley, Jibo, Cozmo/Vector, Kuri, Astro, Aibo, Pleo, Moxie, Ballie, Glass, Kinect, Clips, Echo Look, Myo, Leap, Pocketalk, SenseCam, Narrative Clip, Humane, Rabbit, Friend, Limitless, Lily, OrCam, Segway and robot mowers.

Source IDs such as [S3] point to the table at the end.

---

## A. Overlooked gadgets and prototypes (18)

| # | Gadget (origin, years) | What it did | Why it never took off | What AI changes now | Status / crowding |
|---|---|---|---|---|---|
| 1 | **Toshiba ApriPoko** (Japan; project from 2006, prototype shown March 2008; lineage from ApriAlpha, 2003) [S1] | A tabletop robot that watched for infrared remote signals, asked "What are you doing?", and learned to replay that action on a voice command [S1] | Stayed a prototype. Speech recognition of the era; smart TVs and universal remotes took the job *(inferred)* | Learning device semantics by observation is now an LLM agent with a camera and an IR blaster. Combined with SwitchBot-style finger robots, it becomes "computer use" for legacy appliances | **Partly revived by SwitchBot.** The SwitchBot AI Hub (IFA 2025, about $259.99 in the US) runs a local vision-language model over home cameras and triggers automations from what it sees [S5] |
| 2 | **Sen.se Mother and Motion Cookies** (France, about 2013–2014); also **Twine** (US Kickstarter, about 2011) *(from memory, unverified)* | Generic motion "cookies" stuck on anything (toothbrush, door, pill box, fridge), each mapped to an app by the user; Twine had plain-language WHEN/THEN rules | Configuring each object was a tax; each sensor delivered little value; faded quietly *(from memory, unverified; my search for its fate failed)* | Zero-configuration semantic inference: "this vibration pattern is the pill box opening" without per-object setup. An LLM answers questions about the logs instead of showing dashboards | No direct revival found *(not searched beyond one failed query)* |
| 3 | **CMU Zensors** (about 2015) and **Synthetic Sensors** (CHI 2017), from the CMU Future Interfaces Group *(from memory, unverified)* | Zensors let you ask a camera a natural-language question ("Is the sink full of dishes?"), answered by crowd workers and then by trained classifiers. Synthetic Sensors used one plug-in board of many raw sensors to infer room events such as a faucet running or a microwave finishing | Lab only. Each event needed labeled training; crowd answers cost money and time | Zero-shot audio and vision event models plus LLMs make "ask any question of a room" work without training per event. This is exactly what Zensors had to fake with humans | Camera version partly absorbed (SwitchBot AI Hub [S5]; big-tech camera search, see the first scan). A camera-free version looks open *(Speculative)* |
| 4 | **Pechat** (Japan, Hakuhodo's monom team, 2016) [S9] | A button speaker pinned or sewn onto any plush toy. A parent spoke or typed through a phone app, with voice conversion and automatic back-channel replies; it detected crying and notified the phone [S9]. A bilingual English-Japanese edition followed [S9] | Every line needed a parent puppeteer; mostly a Japan-only product *(inferred)* | The plush can talk by itself. This **format** (a clip-on soul for any toy) became a mass product in China | **Revived as a format, in China.** BubblePal is a clip-on that makes any soft toy talk, with about 300,000 units reported. FoloToy lets parents train a plush to speak in their own voice [S6, S10]. Crowded |
| 5 | **Family relay robots: Yukai BOCCO** (Japan, 2015; BOCCO emo about 2021) and **Sony Xperia Hello!** (Japan, 2017) *(from memory, unverified)* | BOCCO relayed voice messages between parents' phones and a latchkey child at home, with door and room sensors. Xperia Hello! recognized family members, passed on messages and watched the house | Xperia Hello!'s high price and thin utility led to its discontinuation; BOCCO stayed a niche Japanese product *(from memory, unverified)* | Robots that **mediate** rather than merely relay: summarizing a child's day for a parent, changing tone, translating, choosing when to interrupt | Moderate. No Western equivalent found *(not searched)* |
| 6 | **"Weak robots": Keepon** (Japan, research robot about 2003; My Keepon toy about 2011) and **Panasonic Nicobo** (Japan, crowdfunded on Makuake about 2021; from Michio Okada's "weak robot" research at Toyohashi Tech, which also produced a trash-box robot that needs children to pick up the trash) *(from memory, unverified)* | Deliberately limited robots. Keepon only bobbed and danced and was used in autism research; Nicobo mumbles a babble language and is designed to elicit care | Toy economics and Japan-only distribution; Keepon was cheap enough but had no depth *(inferred)* | Insight: use the LLM as a **hidden** memory and personality engine that produces consistent, evolving non-verbal behavior and a slowly learned private babble, not as a voice | China's 2025 AI-companion boom (item 4) is the mass-market version; Fuzozo sold about 300,000 units at 399 yuan (about $55) [S6] |
| 7 | **Hugvie** (Japan, Hiroshi Ishiguro's lab, ATR and Osaka University, about 2012–2013) *(from memory, unverified)* | A human-shaped cushion with a phone pocket in its head, so you hug it while talking; the lab reported reduced stress markers *(from memory, unverified)* | Novelty item; the person calling had to be available | The voice in the pillow can be asynchronous, such as a grandparent's recorded or relayed messages (concept B2), or a companion. Haptics plus voice rather than a screen | Open *(Speculative)* |
| 8 | **Takara Bowlingual** (Japan, 2002; widely reported as an Ig Nobel winner) and **Meowlingual** (2003) *(from memory, unverified)* | Classified a dog's bark into a few "emotions" and showed a phrase | Gimmick; little science behind the categories | Multimodal models can read pain, anxiety and boredom from video, audio and collar motion. The honest product is a **pet-state diary**, not a translator | Partly absorbed by pet cameras with AI bark and behavior alerts, e.g., Furbo from Taiwan *(from memory, unverified)*. Moderate |
| 9 | **Doppler Labs Here One** (US, 2016–2017) and **Panasonic Wear Space** (Japan, crowdfunded about 2018, blinder-style focus headset) *(from memory, unverified)* | "Layered listening": turn down a baby crying or turn up voices in the real world. Wear Space narrowed your field of view and noise for focus | Doppler ran out of money *(from memory, unverified)*. Its DSP could only shape frequency bands, not separate sound sources | Neural target-sound separation. Research systems now selectively attenuate named, overlapping sounds in real time (Sona, arXiv April 2026), and tested this for neurodivergent users (arXiv September 2025) [S7] | **No consumer earbud found** that deletes named trigger sounds [S7]. Loop markets passive earplugs for misophonia [S7]. Open, see B1 |
| 10 | **MIT FingerReader** (Fluid Interfaces Group, about 2014) *(from memory, unverified)*; **C-Pen Reader / ExamReader** (Sweden); **Youdao Dictionary Pen** (China, about 2018 on) | A ring camera that read text aloud as a blind user traced a line. Scanning pens that read text aloud (C-Pen) or translate it (Youdao). C-Pen ExamReader 2 is built to the UK JCQ spec for exam reading pens, with no dictionary, translation, storage or Wi-Fi [S8] | FingerReader stayed a lab project. The pens survive as niche assistive or language-learning devices [S8] | Robust OCR, explanation at the child's level and comprehension checks, all on-device. Phones are banned in many classrooms and exams, which leaves room for a single-purpose device | Youdao uses neural translation, with no LLM "explain" feature found; generic "Pen GPT" listings exist [S8]. Moderate, see B4 |
| 11 | **BERG Little Printer** (UK, about 2012–2014) *(from memory, unverified)* | A smiling thermal printer that printed a small personal newspaper from your feeds | BERG closed about 2014 and the printer was cloud-dependent *(from memory, unverified)* | Generated, personalized printouts: screen-free AI output | **Revived as kids' AI sticker printers.** Stickerbox (Hapiko, 2025): say an idea and it prints a black-and-white sticker, COPPA-certified [S11]; Munbyn copied the idea in 2026 [S11]. Crowding |
| 12 | **Ludic and ambient lab devices:** Georgia Tech's **Digital Family Portrait** (about 2001), and Bill Gaver's Interaction Research Studio at Goldsmiths: **Drift Table** (about 2004) and **Home Health Monitor** (about 2008), which turned home sensor data into "horoscopes" *(from memory, unverified)* | Ambient displays for an aging parent's activity, shown as icons around a photo for a remote adult child; oracle-like texts generated from household sensors | Research artifacts. Hand-written text templates; sensing needed instrumentation | **The LLM-native output form was invented in 2008:** narrative and interpretation instead of charts. LLMs now write the "horoscope" | Open as a design language, used in B3 and C *(Speculative)* |
| 13 | **Nabaztag** (France, Violet, 2005 on; later servers lost after a sale), **Availabot** (UK, Schulze & Webb, about 2006: a USB puppet that stood up when your chat buddy came online), **Good Night Lamp** (UK, about 2012: paired lamps showing presence) *(from memory, unverified)* | Ambient presence and message objects | Manual input; cloud shutdowns; novelty decay | Presence and mood inferred automatically, and generated content keeps objects fresh | Friendship lamps and Lovebox (France) persist as niche *(from memory, unverified)*. Low to moderate |
| 14 | **Nintendo Wii Vitality Sensor** (announced 2009, shelved about 2013) and **Nintendo "Quality of Life" sleep sensor** (announced about 2014, a non-contact radar unit with ResMed; reportedly dropped about 2016) *(from memory, unverified)* | Pulse biofeedback for relaxation games; a bedside sleep sensor meant to make health "fun" | Nintendo said the pulse sensor did not work reliably for enough players; QOL did not meet its bar *(from memory, unverified)* | Camera pulse measurement and radar-based sleep ML are mature | Absorbed: Google Nest Hub sleep sensing and Pokémon Sleep on phones *(from memory, unverified)*. The "make health a game" insight is used |
| 15 | **Zikto Arki** (Korea, Kickstarter late 2014; Zikto Walk followed in 2016) [S3] | A wristband that scored *how* you walk (posture and balance from arm swing and body rotation), not step counts [S3] | Funded at roughly $150,000–164,000 (sources differ) [S3]. Gait inference from the wrist alone was weak; small company *(inferred)* | Gait models from a wrist IMU plus occasional phone video. A stronger consumer angle is **fall-risk trend tracking for aging parents** *(Speculative)* | Low as a consumer gadget *(not searched)* |
| 16 | **Toyota Kirobo Mini** (Japan, 2016, a cup-holder companion for drivers) vs **NIO NOMI** (China, about 2017–2018, a dashboard robot head built into every NIO car) *(from memory, unverified)* | In-car emotional companions | Kirobo Mini was a standalone gadget with weak sales *(from memory)*; NOMI survived because the car maker owned the dashboard | LLM conversation in the cabin | **Lesson, not an opportunity:** companions that win are built into a platform the maker owns. Car makers hold this |
| 17 | **Sony CSL / Jun Rekimoto: JackIn** (about 2014) and **ChameleonMask** (about 2015: a person wears a screen showing a remote person's face and acts as their body) *(from memory, unverified)*; **Ory Lab OriHime-D** avatar café (Japan, 2018 trials; permanent café DAWN opened in Tokyo in June 2021) [S12] | Remote presence through another person, or through a robot piloted by people with ALS and other disabilities. Pilots use a mouse or eye tracking [S12] | Pilot workload and latency. The café's robots are explicitly **not** AI-controlled [S12] | Shared autonomy: AI handles low-level motion and safety, and the human supplies presence and judgment. One pilot could run several bodies | Open and outlandish, see C |
| 18 | **Crowdfunded "magic sensor" graveyard:** Vessyl (US, 2014; claimed to identify any drink, later shipped as a water-tracking cup); Healbe GoBe (2014; calorie intake "through the skin", widely disputed); TellSpec (about 2013) and SCiO (about 2014) pocket food spectrometers; Skarp laser razor (2015; Kickstarter suspended the campaign, reportedly for lacking a working prototype, then it moved to Indiegogo); Cicret (2014; a viral render of a screen projected onto the arm, never a product); Ritot projection watch (about 2014, Indiegogo); Zano nano-drone (UK, 2014–2015; collapsed after a large Kickstarter, which commissioned an outside investigation) *(all from memory, unverified)* | Promised sensing or projection that physics or prototypes did not support | **Flags:** treat Healbe, Skarp and Cicret as misrepresented or vaporware; Vessyl as over-promised; Zano as a delivery failure | AI does not fix physics. **It changes which sensor you need**: a cheap camera plus world knowledge (read the label, recognize the glass) can replace exotic chemistry *(Speculative)* | Mostly absorbed by phone-camera apps *(inferred)* |

**Seeds considered and set aside:**
- Projector-on-everything lab demos are physics-bound (brightness, battery), and Humane's laser projector already failed: Pranav Mistry's SixthSense (2009), OmniTouch (2011) and LightSpace (2010), and Sony Xperia Touch (2017).
- Some have no AI lever: inFORM (actuators), Disney's Ishin-Den-Shin (2013; sound passed through touch, charming) and Sony Rolly.
- Several Japanese gadgets are still sold, so they are not failures: LOVOT, Qoobo and Moflin. ili and Vinci were absorbed by phones. Lumos helmets reportedly shipped and survive *(from memory)*.

---

## B. AI-era product concepts (5)

### B1. Hush: earbuds that delete the sounds you name — strongest gap found

- **Pitch:** Earbuds that remove only the sounds you can't stand (chewing, sniffing, keyboard tapping, a neighbor's dog) in real time, keeping voices and safety sounds.
- **Lineage:** Doppler Labs Here One (2016–2017) → Panasonic Wear Space (2018) → University of Washington "semantic hearing" research (about 2023, *from memory*) → Sona (arXiv 2026) and neurodivergent audio-enhancement research (2025) [S7].
- **Insight from this lens:** Doppler sold augmented hearing to everyone as a lifestyle want, using DSP that could only shape frequency bands. The long tail points to a buyer for whom one specific sound is disabling, and to source-conditioned neural separation as the missing piece. It is a **subtraction** product, which phones and glasses don't do.
- **First buyer and price:** adults with misophonia or sensory over-responsivity (autistic and ADHD adults), and parents of autistic teens. **Speculative:** $249–349 one-time, plus an optional ~$3 a month for new trigger profiles. Open-plan office workers come second.
- **Why now:**
  - Research systems now attenuate multiple overlapping named sounds in real time [S7].
  - Earbud NPUs exist.
  - Loop shows sensory-sensitive people already buy passive filters and markets to misophonia directly [S7].
  - No consumer product found doing this [S7].
- **Why big tech won't simply do it:**
  - Apple and Google tune for speech clarity and regulated hearing-aid features.
  - Deleting a specific *human* sound (your partner chewing) is socially awkward to market.
  - Misclassifying a safety sound is a liability.
  - Platform earbuds don't expose a low-latency audio path to third-party apps *(from memory, unverified)*, so a specialist needs its own hardware or an OEM deal.
  - Honest risk: Apple adds "sound filters" one day.
- **Cheapest 2-week test:**
  - Build a laptop and wired-headset rig running an open target-sound-extraction model (check whether research code is public).
  - Recruit 10–15 people from misophonia communities and run blinded on/off sessions at meals and desks; measure self-reported distress (0–10) and acceptable latency.
  - In parallel, run a landing page with a $20 refundable deposit.
- **What would kill it:**
  - End-to-end latency users can't tolerate.
  - Separation fails when the trigger and speech come from the same person (talking while chewing).
  - Medical-device claims pull in FDA review.
  - Clinicians argue avoidance tools worsen misophonia *(to check; unverified)*.

### B2. Two-Tongue Bear: a heritage-language bridge between grandchildren and grandparents

- **Pitch:** A plush toy on the child's side and a WhatsApp bot or cheap speaker on the grandparent's side. It relays voice messages across languages, re-spoken in the **sender's own voice**, and tells bedtime stories in the heritage language in a voice the grandparent has approved.
- **Lineage:**
  - Earlier objects: Pechat (Japan, 2016) [S9], BOCCO (2015), Xperia Hello! (2017), Nabaztag (2005), the ili wearable translator (2016) and Hugvie (about 2013).
  - Today's formats: BubblePal's clip-on and FoloToy's plush that speaks in a parent's voice [S6, S10].
- **Insight from this lens:**
  - Translators were sold to travelers and absorbed by phones; Pixel Live Translate already translates calls in the caller's own voice, for select language pairs, on Pixel phones [S4].
  - Family-messaging robots were monolingual and needed a parent to operate them.
  - The unsolved case is asynchronous, cross-language and cross-generation: a 6-year-old with no phone and a 75-year-old abroad.
  - A quick search found no toy marketed for this [S10] (absence, not proof).
- **First buyer and price:** first-generation immigrant parents in the US, Canada, the UK and Australia with children aged 3–9. **Speculative:** $129 plush, free grandparent bot, $6 a month.
- **Why now:**
  - Voice cloning and speech translation run cheaply.
  - The clip-on AI voice box is now a proven mass format, with BubblePal at about 300,000 units reported [S6].
- **Why big tech won't simply do it:**
  - COPPA, plus voice cloning of minors.
  - Two households across borders: support, shipping and WhatsApp dependence.
  - Emotional brand risk.
  - Live Translate covers live calls on Pixel, not asynchronous child-grandparent rituals [S4].
- **Cheapest 2-week test:**
  - A concierge service on WhatsApp for 10–15 families across 3–5 language pairs (for example Korean, Tagalog, Tamil, Spanish, Mandarin), with written consent.
  - Parents forward a child's voice note; we return a translated, voice-cloned note to the grandparent, and the reverse.
  - Grandparent replies play from a $15 Bluetooth button speaker sewn into a plush, Pechat-style.
  - Measure exchanges per week against the family's baseline, and week-2 retention.
- **What would kill it:**
  - Families say video calls with a parent interpreting are enough.
  - Grandparents dislike hearing a "fake" version of the grandchild.
  - Consent and legal limits on cloning children's voices.
  - Children's speech recognition errors; parents already complain that BubblePal misunderstands kids [S6].
  - BubblePal or FoloToy ships a "grandma mode" quickly.

### B3. Did-I?: a camera-free household memory puck

- **Pitch:** A plug-in puck with no camera that remembers household actions and answers "Did I lock the door / turn off the stove / feed the dog / take my pill?"
- **Lineage:** Sen.se Mother and Twine (items 2 and 3), CMU Synthetic Sensors and Zensors, Toshiba ApriPoko's learning by observation [S1], the Kapture retroactive-audio wristband (about 2015, *from memory*), and Gaver's narrative sensor outputs.
- **Insight from this lens:** these all failed on per-object setup and on dashboards nobody read. The product is a **retrospective answer to one anxious question**. Foundation models for audio, vibration and power signatures remove the setup.
- **First buyer and price:** adults with ADHD, and busy parents. **Speculative:** $79 per puck, no subscription, processed locally.
- **Why now:** on-device audio-event models, small LLMs to answer, and cheap mmWave and electrical-signature sensing.
- **Why big tech won't simply do it:**
  - Amazon and Google prefer cameras plus cloud subscriptions.
  - The nearest product, SwitchBot AI Hub, needs cameras and costs about $259.99 plus a plan [S5].
  - A camera-free, local, single-question product earns little per user for them.
  - Honest risk: SwitchBot or Alexa adds event memory from audio.
- **Cheapest 2-week test:**
  - A Wizard-of-Oz kit for 10 adults with ADHD: an off-the-shelf door contact sensor, an energy-monitoring plug on the kettle or stove, and a vibration sensor on the pill bottle, logged to a sheet.
  - People text a bot "did I…?".
  - Count questions per day, answer accuracy and willingness to pay.
- **What would kill it:**
  - Fewer than about one question a day.
  - People just buy a smart lock.
  - Clinicians object that it feeds OCD-style reassurance-seeking.
  - A false "yes, it's off" creates liability.

### B4. Finger Tutor: an exam-safe AI reading companion for dyslexic children

- **Pitch:** A ring or pen that reads printed text aloud as a child traces it and explains hard words at their level, and that switches into a locked mode meeting exam rules.
- **Lineage:** MIT FingerReader (about 2014, *from memory*), C-Pen ExamReader 2 (Sweden, built to the JCQ spec) [S8], Youdao Dictionary Pen (China) [S8], Livescribe (US, 2008) and Neo smartpen (Korea) *(from memory)*.
- **Insight from this lens:** China and Sweden built dedicated reading hardware because the job happens on paper, in rooms where phones are not allowed. The revival lens assumed phones absorb everything; schools and exams deliberately exclude them.
- **First buyer and price:** parents of dyslexic children aged about 8–14 in the US and UK. **Speculative:** $129–179. Special-education departments come second.
- **Why now:**
  - On-device OCR, text-to-speech and a small LLM for explanations.
  - School phone restrictions have spread *(from memory, unverified; scale unknown)*.
- **Why big tech won't simply do it:**
  - Niche education hardware.
  - Their phone is the thing being banned.
  - Exam certification is slow and requires stripping features [S8].
- **Cheapest 2-week test:**
  - Buy a C-Pen and a Youdao pen, and prototype "explain" with a clip-on phone camera plus an LLM.
  - 8 dyslexia tutors run sessions with about 15 children; measure time on text and the children's preference.
  - Ask 5 special-education coordinators whether they would allow it in class, outside exams.
- **What would kill it:**
  - Exam boards and teachers ban generative features, so the stripped C-Pen remains the only allowed device.
  - Schools move to digital text, where built-in read-aloud is free.
  - A Chinese maker adds LLM "explain" at about $40; generic "Pen GPT" listings already exist [S8].

### B5. Desk creature for adults: a language-light companion (lower confidence)

- **Pitch:** A palm-size creature for $59–99 that never speaks words. It remembers you, reacts, and grows a private babble language with you. Sold to adults, not children.
- **Lineage:** Tamagotchi (1996), Keepon, Qoobo (2018), Nicobo, Moflin and Fuzozo (China, 2025) [S6].
- **Insight from this lens:**
  - Western revivals went verbal and child-facing (Jibo, Moxie).
  - Japan's weak-robot lineage and China's 2025 hits suggest the durable form is cheap, language-light and adult.
  - The LLM belongs inside, as memory and personality, not in the speaker.
  - Child-facing AI toys carry safety backlash [S10]; adult-only avoids COPPA.
- **First buyer and price:** Gen Z and millennial adults living alone or working at a desk. **Speculative:** $59–99, no subscription, sold direct through short-video channels.
- **Why now:** Fuzozo sold about 300,000 units at about $55 [S6]; JD.com reported about 7 million AI-toy units in a year [S6]; chips are cheap.
- **Why big tech won't simply do it:** low-margin emotional products and brand risk. Toy majors aim at children.
- **Crowding:** high in China; moderate in the US (Moflin, Ropet; *from memory*).
- **Cheapest 2-week test:**
  - Post three short videos of a mock creature and open a $20-deposit preorder page.
  - Give 10 adults a Wizard-of-Oz creature for 2 weeks and compare daily interactions in week 2 with week 1.
- **What would kill it:** Chinese makers ship to the US at half the price; the novelty fades within weeks.

---

## C. Wild card (deliberately outlandish): Borrowed Body

**Speculative.** Hire a local person to be your body at your grandmother's 90th birthday.

- **How it works:**
  - The surrogate wears a light face-display mask (Rekimoto's ChameleonMask, about 2015), an earpiece and a chest camera.
  - The remote person sees through them and speaks with their own face on the surrogate's head. That could be a relative abroad, or a homebound or ALS user like the OriHime pilots [S12].
  - An AI translates both ways, whispers stage directions to the surrogate ("she's asking about your job; lean in"), and blocks unsafe or degrading requests.
- **Step two:** shared autonomy lets one homebound pilot run several surrogates or robots. That turns OriHime-style avatar work, which today is entirely human-piloted [S12], into a real job market for people who cannot leave home.
- **Lineage:** JackIn, ChameleonMask, OriHime-D, Hugvie and Pechat (a body or object borrowed for someone else's voice).
- **Cheapest test:** one real event. A tablet on a pole carried by a hired helper with an earpiece, the remote relative on a video call, live AI translation. Then ask whether the family would book it again, at "?" price.
- **Kill:** consent of everyone present, impersonation law, the surrogate's dignity, and the uncanny factor.

---

## D. What the "revive the gadget" framing missed, seen through this lens

- **It scored utility gadgets against AI as an assistant. The long tail is mostly relationship and mood objects.**
  - Examples: Pechat, BOCCO, Nabaztag, Availabot, Hugvie and the weak robots.
  - They failed on manual input and thin content, which are exactly what AI fixes.
  - That category quietly became a mass market in China in 2025 (Fuzozo and BubblePal at about 300,000 each; JD.com about 7 million AI-toy units) [S6], while US press logged Jibo and Moxie as failures.
  - So "already revived" is true, but often in China and not by US incumbents. The Western adult and cross-border family segments look under-served.
- **Labs and crowdfunders died of an instrumentation tax more than an intelligence gap.**
  - Examples: fiducials, per-object training, WHEN/THEN rules, crowd workers, special surfaces.
  - AI's biggest unlock is deleting setup, and it rewards a new **format** more than the original gadget:
    - Pechat became the BubblePal clip-on.
    - ApriPoko became the SwitchBot AI Hub.
    - Little Printer became Stickerbox.
  - Ask "what died of configuration?", not "what died of dumbness?".
- **Open slots sit where the general-purpose phone or glasses is structurally disallowed or unwanted.**
  - Disallowed or unwanted: classrooms and exams, under-13s, sensory-disability accommodations, camera-refusing homes, two-household cross-border families, and subtracting sound rather than adding information.
  - Japan, Korea, China and Sweden kept building single-purpose devices for exactly these places, which a US scan reads as "absorbed by the phone".

---

## Sources checked (2026-12-16, via search-result summaries; pages not opened)

| ID | Claim used | Source | Date |
|---|---|---|---|
| S1 | ApriPoko: prototype shown March 2008, project from 2006, ApriAlpha lineage from 2003; learns IR remote actions by asking the user | [Engadget](https://www.engadget.com/2008/03/26/meet-apripoko-toshibas-channel-surfing-helper-bot/); [Computerworld](https://www.computerworld.com/article/1591426/toshiba-shows-prototype-home-control-robot.html) | 2008-03 / checked 2026-12-16 |
| S3 | Zikto Arki: Korean walking-posture band, Kickstarter late 2014, about $150,000–164,000 raised (sources differ); Zikto Walk followed in 2016 | [VentureBeat](https://venturebeat.com/business/zikto-a-hardware-start-up-from-seoul-secures-50k-on-kickstarter-in-first-24-hours); [Reviewed](https://reviewed.com/health/features/zikto-arki-forget-steps-this-wearable-wants-to-fix-how-you-walk); [Gadgets & Wearables](https://gadgetsandwearables.com/2016/04/11/zikto-walk-fitness-and-activity-tracker/) | 2014–2016 / checked 2026-12-16 |
| S4 | Pixel Live Translate translates calls in the speaker's own voice for select language pairs, on Pixel 6 and later | [Google Store](https://store.google.com/us/magazine/pixel-live-translate?hl=en-US) | Undated page / checked 2026-12-16 |
| S5 | SwitchBot AI Hub: local vision-language model over home cameras, automations from recognized events, about $259.99 in the US, plan pricing varies | [SwitchBot](https://www.switch-bot.com/products/switchbot-ai-hub); [Notebookcheck](https://www.notebookcheck.net/SwitchBot-AI-Hub-offers-local-AI-power-for-fast-and-complex-smart-home-automation.1207729.0.html); [Irish Examiner review](https://www.irishexaminer.com/business/technology/arid-41885281.html) | 2025 / checked 2026-12-16 |
| S6 | China AI toys: Fuzozo about 300,000 units at 399 yuan since July 2025; BubblePal clip-on about 300,000 (scope disputed); JD.com about 700M yuan and about 7M units; ministry put the 2024 market at about 24.6B yuan; parents report misrecognition. Company-reported, via state and trade media | [People's Daily (Dec 2025)](https://en.people.cn/n3/2025/1215/c90000-20402366.html); [People's Daily (Apr 2026)](https://en.people.cn/n3/2026/0428/c90000-20451290.html); [China Daily](https://global.chinadaily.com.cn/a/202512/15/WS693f4c1fa310d6866eb2e8cb.html); [Caixin](https://www.caixinglobal.com/2026-01-08/in-depth-chinas-ai-toy-story-102401645.html) | 2025-12 to 2026-04 / checked 2026-12-16 |
| S7 | Neural selective attenuation of trigger sounds exists in research only (Sona; neurodivergent audio enhancement); a related patent; Loop markets passive earplugs for misophonia; no consumer product found | [arXiv 2604.00447](https://arxiv.org/html/2604.00447v1); [arXiv 2509.10202](https://arxiv.org/html/2509.10202v1); [Patent 12495241](https://patents.justia.com/patent/12495241); [Loop](https://www.loopearplugs.com/pages/earplugs-for-misophonia) | 2025-09 / 2026-04 / checked 2026-12-16 |
| S8 | C-Pen ExamReader 2 is built to the JCQ exam spec (no dictionary, translation, storage or Wi-Fi); Youdao Dictionary Pen uses neural translation and is marketed for reading difficulties; "Pen GPT" listings exist | [The Dyslexia Shop](https://www.thedyslexiashop.co.uk/products/c-pen-exam-reader-2); [C-Pen datasheet](https://cpen.com/hubfs/Cpen/product%20page/C-Pen-ExamReader2-Data-Sheet-v2-Mar-25.pdf); [PR Newswire (Youdao)](https://prnewswire.com/news-releases/a-magic-scanning-pen-that-is-revolutionizing-language-learning-youdao-dictionary-pen-3-global-version-301527914.html); [AliExpress listing](https://www.aliexpress.com/s/wiki-ssr/article/price-pen-gpt) | 2022–2025 / checked 2026-12-16 |
| S9 | Pechat: Hakuhodo/monom, launched 2016; button speaker for plush toys; voice conversion, typed speech, back-channel replies, cry detection; bilingual edition; Japan Media Arts Festival award | [Japan Times](https://japantimes.co.jp/life/2016/04/16/digital/pre-summer-nights-dream-talking-teddies-fresh-indoor-air-3-d-holograms-palm-hand); [Hakuhodo](https://www.hakuhodo-global.com/news/hakuhodo-seminar-at-adfest-2018-the-power-of-ideas-the-power-of-believing-2-pechat.html); [ASCII](https://ascii.jp/elem/000/001/133/1133827/); [Agency for Cultural Affairs](https://www.bunka.go.jp/j-mediaarts-festival/en/award/single/pechat/index-2.html) | 2016–2018 / checked 2026-12-16 |
| S10 | FoloToy lets parents train a plush to speak in their own voice (company-reported sales); PIRG warns of AI-toy risks; Curio sells AI plush in the US; no heritage-language or grandparent toy found | [MIT Technology Review](https://www.technologyreview.com/2025/10/07/1125191/); [PIRG](https://pirg.org/maryland/resources/ai-toys/); [Tom's Guide (Curio)](https://www.tomsguide.com/ai/i-tested-this-adorable-ai-voice-toy-with-my-4-year-old-heres-what-happened-after-a-week-with-grok-by-curio) | 2025 / checked 2026-12-16 |
| S11 | Stickerbox (Hapiko): kids speak an idea and it prints an AI sticker, kidSAFE COPPA-certified; Munbyn launched a similar printer | [TechCrunch](https://techcrunch.com/2025/11/24/hands-on-with-stickerbox-the-ai-powered-sticker-maker-for-kids/); [Yanko Design](https://yankodesign.com/2026/11/19/munbyns-adorable-ai-printer-turns-your-kids-weirdest-ideas-into-quirky-stickers) | 2025-11 / 2026-11 / checked 2026-12-16 |
| S12 | OriHime-D café: robots piloted remotely by people with disabilities (mouse or eye tracking), explicitly not AI-controlled; permanent café DAWN opened in Nihonbashi, June 2021 | [WEF](https://www.weforum.org/stories/2018/12/tokyo-cafe-waiters-robots-disabilities/); [Tokyo Updates](https://www.tokyoupdates.metro.tokyo.lg.jp/en/post-785); [Quartz](https://qz.com/work/2082476/a-robot-cafe-staffed-by-remote-disabled-workers-wins-japans-top-design-prize) | 2018–2021 / checked 2026-12-16 |

Not checked (failed or skipped): Sen.se Mother's fate (search returned nothing relevant, so S2 is unused); every item tagged *(from memory, unverified)*.
