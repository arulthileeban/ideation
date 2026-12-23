# All-day phone capture and the filter: can it be built, and is it acceptable to run?

- **Date:** 2026-12-22
- **Type:** research note. Desk research, 25 searches. Nothing was built and no phone was tested.
- **Builds on:** [iphone-feasibility.md](../2026-12-22-job-record-notes/iphone-feasibility.md) ("IF") and [consent-and-record-value.md](../2026-12-22-job-record-notes/consent-and-record-value.md) ("CR"). Their evidence is cited as IF-J# and CR-A#, and was not re-checked.

**Labels:** [F#] = Evidence table, which says if the page was read or only seen as a search snippet. **(est.)** = my calculation or estimate. **(opinion)** = judgement. **(background)** = general knowledge, not checked here. This is research, not legal advice.

## Verdict

| Question | Answer | Confidence |
|---|---|---|
| Can a phone app listen for 12 hours? | **Yes on some days, not dependably.** Calls and other apps take the microphone, and the user may have to restart it | 75% |
| Can a phone film in the background all day? | **No legitimate route on iPhone. On Android it is technically possible but useless from a pocket** | 90% |
| Can a filter be trusted to keep facts without checking? | **No.** Published systems miss many facts, and the best all-day device still confuses speakers | 85% |
| Is silent all-day listening acceptable? | **No.** Apple has just delayed its own version | 85% |
| Does keeping only the user's voice fix consent? | **It helps, but does not settle it.** The app must hear everyone first | 70% |
| Is all-day sound needed for the idea? | **Probably not.** Place, calendar, photos and a one-minute evening recap should be tested first | 70% |

**Best design (opinion):** quiet signals all day with no microphone, then a 60–90 second evening recap in the user's own voice, with one tap for a voice note during the day. The user approves every fact.

**Three findings that matter most**

1. **Apple built almost this product, then held it back.** Siri Recap listens all day on Apple Watch, deletes the audio and keeps summaries. On 2026-12-14 Apple shipped watchOS 27.3 without it, to "refine" it and "address feedback" [F1, F2]. New Hampshire's Department of Justice had been reported as looking at it [F2].
2. **A phone-only version is already on sale.** Omi's iPhone app can record with the phone microphone and no pendant [F3]. Its server lets ChatGPT and Claude read the memories [F4]. The idea's basic form is not new.
3. **The filter is the hard part, and nobody has shown it works.** A December 2026 review of Amazon's Bee found "countless" cases of words credited to the wrong person, TV saved as conversations, and fact cards that were often wrong [F5].

## 1. Running all day

### iPhone

| Topic | Finding |
|---|---|
| Microphone while locked | Allowed with the `audio` background mode (IF-J1). No Apple time limit was found, and no Apple promise that 12 hours will work |
| Starting | The user must start it. If started by button or Siri using `AudioRecordingIntent`, a Live Activity must show throughout (IF-J3). Live Activities last up to **eight hours** (IF-J4), so **that route does not cover 12 hours without a restart (inference)** |
| Accepted calls | The microphone is lost (IF-J6). A developer reports that restarting in the background after a call fails (IF-J8, snippet) |
| Other apps | Alarms, and some apps that play or record sound, can interrupt (IF-J1). An Omi report describes recording getting stuck on iPad after other audio played [F6, snippet; page is now private] |
| Being killed | One report of a kill after about 50 seconds, cause disputed (IF-J10, snippet). Omi says its recording now "resumes on its own after the app is restarted in the background" [F3], a vendor claim that conflicts with IF-J8. **Test it** |
| Indicator | Orange indicator all day (IF-J2). Only the phone's owner is likely to see it |
| Voice detection and text | Apple's speech tools run on the phone and include speech detection (IF-J11, J14). No Apple statement on 12-hour use was found |
| Writing facts | Apple limits its on-device model in the background (IF-J45, snippet). Do it when the app is open or the phone is charging |
| App Store | Needs explicit consent and a clear recording sign (2.5.14), a proper purpose for background use (2.5.4), and no rapid battery drain (2.4.2) (IF-J5). **Omi's listing shows Apple does approve this kind of app** [F3] |

### Android

| Topic | Finding |
|---|---|
| Microphone while locked | Allowed through a "microphone" foreground service, meant for "voice recorders or communication apps" [F7]. Google lists time limits for some service types, but **none for microphone** [F7] |
| Starting | Must start while the app is visible, with few exceptions. It **cannot** start itself after a reboot [F7, F8]. Tapping a notification or widget is allowed, so restarting costs one tap [F8] |
| Other apps | Two ordinary apps can never record at once. The loser **receives silence, not an error** [F9]. During calls an ordinary app gets nothing [F9] |
| Knowing about gaps | Better than iPhone: Android can tell the app it is being silenced [F9] |
| Being killed | Android 17 adds memory limits per app [F10]. Some phone makers also stop background apps (background) |
| Indicator | Status-bar icon whenever the microphone is used, plus a system switch that cuts off all apps [F11] |
| Google Play | The service must be declared with a video, and the user must start it or see a notification [F12]. Background collection needs a clear in-app notice and an active yes **before** it starts [F13] |

**Android is the easier platform for all-day sound (opinion):** clearer rules, one-tap restart and visible gaps.

### Battery and heat

**No measured 12-hour test of a third-party phone app was found.** What exists:

| Evidence | Result | Why it does not settle it |
|---|---|---|
| Phone-chip study, 2014 [F14] | Processor kept awake plus microphone: **342 mW**. Same sensing on a low-power chip: 2–4 mW for the microphone. Battery life 14.4 hours against about 60 | Old test hardware. Ordinary apps generally cannot use the low-power route (background) |
| Siri Recap on Apple Watch, one reviewer [F1] | About 1.5 days a charge with it on all day; no significant drain | Apple's own hardware and system access |
| Bee Eclipse, one reviewer [F5] | 82% left after about four days | A dedicated device |
| Omi help page [F15] | On-phone transcription "uses much more battery" | No number |

**My estimate for 12 hours on a current phone (low confidence):**

| Design | Share of battery (est.) |
|---|---|
| Place, motion, calendar, photos only | 1–5% |
| Record and detect speech; transcribe later on charge | **20–40%** |
| Transcribe continuously | **40% to more than a full charge** |

Method: 342 mW × 12 h = 4.1 Wh, or about 28% of a 14.5 Wh battery. The last row uses the 0.5–1.5 W range from IF. Compressed sound for 12 hours is about 170 MB (est.). No heat data was found.

### Background camera: clear answer

- **iPhone: no.** Apple blocks the camera in the background (IF-J57). The exception is multitasking such as picture-in-picture, for apps that declare internet calling or hold a special entitlement [F16]. Using that for life logging would misuse a call feature, and rule 2.5.4 covers this (opinion).
- **Android: technically yes, practically no.** A camera foreground service exists, but the user must start it while the app is visible [F7]. Google's stated purpose is background camera streaming, such as video chat [F12].
- **Neither helps from a pocket.** Use photos the user already takes.

## 2. Signals that record nobody

| Signal | iPhone, third-party apps | Android | Useful facts | Main limit |
|---|---|---|---|---|
| **Place visits** | Yes. Apple sends arrival and departure times, and **relaunches the app if it was closed** [F17] | Yes, with background permission. Google Play demands a core need and a declaration [F18] | Home, work, gym days, "at the dentist 3:10–4:00", trips | Place names need a lookup. Location is highly sensitive |
| **Motion** | Yes: walking, running, vehicle, still, including **past** changes [F19] | Yes (background) | Commute, exercise, travel day | No meaning alone |
| **Calendar** | Yes, but reading needs **full** access; there is no read-only choice [F20] | Yes (background) | Who, what, when; upcoming plans | Plans are not proof of what happened |
| **Photos** | Yes, with permission; the app is told of changes [F21] | Google Play restricts broad access when a picker would do [F18] | Receipts, menus, whiteboards, labels, places | Screenshots and faces contain other people's data |
| **Health** | Yes, with permission. Can wake the app; steps at most hourly [F22] | Health Connect (background) | Sleep, workouts, routine | Sensitive, with extra store rules |
| **Apple's Journaling Suggestions** | **Only what the user picks.** The app sees nothing before a choice [F23] | None found | Photos, places, workouts, contacts, songs, podcasts, mood [F23] | Good for an evening screen, useless for automatic capture |
| **Focus state** | Yes, but little more than on or off (background). Apple intends it for messaging apps [F24] | Similar (background) | Hint of sleep or work | Weak |
| **Bluetooth** | Limited in background (background) | Broader, with permissions | In the car, headphones on | Weak |
| **Notifications from other apps** | **No** (background) | **Yes,** if the user grants notification access [F25] | Deliveries, bookings, payments, messages | Contains other people's messages and security codes. **High risk; leave out of version one (opinion)** |

**What this gives (opinion):** good answers to where, when and with whom something was planned. It misses what was **said, decided, liked or promised**. A short recap fills that gap.

## 3. The filter

### Published results

| Test | Result | What it means here |
|---|---|---|
| **HaluMem** (3,467 questions, 14,948 facts), long version [F26] | Best system found 82% of facts. Mem0, a popular tool, fell from 43% to **3%** as irrelevant chat was added. Only **26–46%** of everything saved was judged correct. Facts updated correctly: 1–65% | Noise is the enemy, and all-day capture is mostly noise. Clean generated text, not speech. The benchmark's team also makes the top system, MemOS (background) |
| **LifeDialBench,** built for always-on devices [F27] | Best open-answer score **about 50%** on a simulated year. Simple search matched or beat complex memory tools. More compression did worse | Directly questions "keep only useful facts" |
| Same study | Authors avoided real speech because it was sparse, noisy and overlapping. Their scores are an **upper bound** | No test covers the real task end to end |
| **Service calls,** 6,387 real conversations, 16 AI models [F28] | Best model 70% on names, numbers and dates. Good models reach 75–79% on stable values, **30–50%** when someone changes their mind | "Let's say Tuesday… no, Thursday" is the hard case |
| **General User Models** (18 people's email; 5 people's screens) [F29] | 76% of guesses right; **88% when the system was over 80% confident** | Confidence can be a useful filter. Small samples, text not sound |
| Bee, reviewer, Dec 2026 [F5] | Wrong names, wrong people, tasks already done, repetitive fact cards that were ignored | **Review fatigue is a product risk** |
| Bee, reviewer, Mar 2025 [F30] | A bus strike in a TV episode was saved as a fact about the reviewer | By Dec 2026 TV labelling had improved but still failed [F5] |

**No published figure was found for precision on commitments or preferences from everyday overheard speech.** This is a real gap and could be an advantage for whoever measures it (opinion).

### Whose words are they?

- **Research models:** detecting one enrolled person's speech scored about **89 out of 100 in clean sound and 85 in noise** [F31]. That was clear read speech with noise added, not a phone in a pocket. The score is average precision, not "85% correct".
- **A small error rate becomes large over a day.** Say other people and TV talk three times as long as the user. A filter that keeps 90% of the user's speech and wrongly lets in 10% of the rest gives a store that is **25% not the user (est.).**
- **A pocket removes useful clues.** A device worn near the mouth hears its wearer loudest. A phone in a bag does not (opinion).
- **Quoted speech defeats voice matching.** "Dana says she's moving to Leeds" is the user's voice but Dana's fact. "I'd kill for a cigarette" is not a preference.

### Benchmarks to distrust

- **LoCoMo:** an audit found 6.4% of answers wrong, and that the automatic judge accepted **about 63% of deliberately vague wrong answers** [F32]. The auditor builds in this field (snippet), so treat it with care.
- **LongMemEval-S:** its text fits inside a modern model's memory, so it tests reading more than remembering [F32].

### More facts can make answers worse

- Adding memory cut scores by **26–61%** on a test built to catch over-personalising [F33].
- On another, the middle result across 18 models was a **53%** failure rate from using facts in the wrong context, and about **98%** from agreeing with the user's stored beliefs [F34]. Both tests look for failure, so they do not show average harm.

**So the filter has two jobs: what to save, and when not to use it.** The second sits partly inside ChatGPT or Claude, outside our control.

### Rules for a trustworthy filter (opinion)

1. Save few: a target of **three to seven facts a day**, not every possible one.
2. Each fact holds: the text, type, whose fact it is, source (said, calendar, place, photo), date, confidence and **expiry**.
3. Never save from TV, strangers or guesses. "Not sure" goes to a question, not to the store.
4. Set life spans: plans expire after the date; preferences are re-asked after 90 days; allergies and family facts stay until changed.
5. A new fact replaces an old one but keeps the history.
6. The user approves new facts in one screen, in under a minute.
7. Keep the source sentence until approval, then delete it. IF found that deleting evidence early makes errors impossible to repair.

## 4. Capture designs compared

Ratings are opinions. Battery is estimated for 12 hours.

| Design | Useful facts | Wrong facts | Battery | Consent | Effort | Result |
|---|---|---|---|---|---|---|
| **A. All-day sound** | Highest possible, most noise | High | 20–40% | **Red** | Low, plus heavy review | Reject for now |
| **B. Only when the user speaks** | Medium. Half a conversation often lacks meaning | Medium | 20–40%, because it must listen to decide | **Amber-red** | Low | Research only |
| **C. Triggered by place, calendar or tap** | Medium-high in chosen moments | Medium | 2–10% | **Amber,** green if announced | Low-medium | Later, for agreed meetings. Automatic microphone start is blocked or limited; prompt for a tap |
| **D. Rolling buffer, erased unless saved** | High for "what did they just say?" | Low-medium | 20–40% | **Red-amber** | One tap | Reject. The buffer may itself be a recording (CR). Apple's 15-second version was delayed too [F1, F2] |
| **E. Evening spoken recap** | Medium-high. Captures what the user thinks matters | **Lowest** | Under 2% | **Green** | 60–90 seconds a day | Core |
| **F. Quiet signals + E + tap for a voice note** | **High per minute** | Low | 2–7% | **Green** | About 1–2 minutes | **Best** |

**Evidence on recaps is indirect.** Same-day recall of pain matched in-the-moment reports fairly well, at about 0.70 correlation. Phone diary use fell an estimated 2–9% a week [F35, snippets]. Neither tests promises or preferences. **People stopping is the main risk of design F.** A prompt such as "You were at Mill Street for 50 minutes and took two photos. Anything to remember?" is the idea to test.

## 5. Consent for all-day capture

CR covers state recording laws. This section covers what **all day** adds.

| Situation | Position |
|---|---|
| **Strangers talking nearby** | Worse than recording your own conversation. One-party consent works because the user is **a party** (CR-A01). In a queue or office they are not. Openly audible talk may fall outside federal law, which protects speech uttered with a justified expectation of no interception [F36]. **Fact-specific and unsettled** |
| **Phone left in a room** | Possibly the most dangerous case. If the user walks out, nobody present may have agreed. Under federal law that could be illegal interception (inference). An all-day app will do this by accident |
| **All-party states** | One user meets dozens of people a day. Asking each is unrealistic: a reviewer who did ask said it would be burdensome over a full day [F37] |
| **Workplaces** | Confidential talk, staff discussions and union activity (CR-E01). Many employers ban recording (background). A French regulator reports complaints from businesses about smart glasses [F38, snippet] |
| **Homes** | Greatest expectation of privacy (CR-A01). Partners, guests and carers never agreed |
| **Children** | Apple bars under-18 **users** [F39]. That does not protect children nearby. Amazon's Bee puts responsibility for minors' data on the user [F40] |
| **EU** | Personal use can be exempt, but regulators say this must be read narrowly, case by case, and that providers cannot rely on users to inform bystanders. They call for clear signals, and warn that microphones catch talk the user is not part of [F41]. The statement concerns smart glasses, so applying it to phones is an inference. **Siri Recap was not to launch in the EU at first** [F39] |
| **Germany** | Recording private speech without authority can be a crime (CR-F05) |
| **UK** | No ICO guidance on personal AI wearables was found. A law firm says a September 2026 ICO blog post touches the area [F42, snippet] |

### Does keeping only the user's voice change this?

**It improves the position. It does not make it safe (about 70% confidence).**

- **For:** nobody else's words are stored. A person dictating alone has no conversation to protect (CR).
- **Against:** the app must first hear and sort everyone. Federal law defines interception as the "acquisition" of contents by a device [F36], and several states use the same word (CR). Whether a second in memory counts is **unsettled**; no ruling was found.
- **Against:** "contents" includes any information about the **substance or meaning** of a conversation [F36]. A fact taken from the user's reply can still reveal what the other person said.
- **Against:** matching voices means creating voice features. The user can agree for themselves. Comparing everyone else's voice may raise Illinois voiceprint risk (CR; unsettled).
- **Against:** a fact about Dana is still Dana's personal data in the EU and UK (inference).

**Real-world signal:** Apple had strong privacy engineering: no stored audio, no speaker names, filters and encryption [F39]. It was still criticised because **people nearby get no sign** [F1, F43]. A lawyer quoted at launch said capture without notice could create legal risk even if no recording is kept [F43]. One tester's Recap also summarised a confidential talk with a lawyer despite the filters [F1].

## 6. Security

| Who | What they could get | Evidence |
|---|---|---|
| **Attacker** | Routines, home address, absences, family, health and plans in one small file. **A tidy fact list is easier to abuse than 12 hours of sound (opinion)** | No breach of such a store was searched for |
| **Court or police** | Phone, cloud copy and AI chats. A US judge held that 31 documents a defendant made with a public AI tool were **not privileged**, partly because of the provider's privacy terms [F44]. Another court protected a self-represented person's AI use [F45, snippet] | No ruling on AI wearables or life-fact stores was found |
| **Abusive partner** | Where someone was, who they saw, what they plan. Often knows the passcode or shares an account | UK charity Refuge says technology-abuse referrals rose **over 62% in 2025**. One survivor was traced through a smartwatch linked to cloud accounts [F46] |
| **Someone nearby or on TV** | Could **plant** a false fact | See below |

### Planted facts

- **Text attack, shown:** hidden text in a document made AI assistants save false memories. Success ranged from about **64% to 99.8%** by model in one setup. Strong instructions nearly removed it for some models, not others [F47].
- **Sound attack:** **no research on overheard speech planting memories was found.** The risk is a reasonable inference: Bee saved TV plots as life facts without anyone attacking it [F30].
- **Worst case:** the fact feeds an AI that can send email or pay. "She always approves invoices from Northgate" is a fact and an attack.

### Sensible controls (opinion)

1. Facts are **data, never instructions.** Give the AI read-only access.
2. Only the user's direct recap can create a trusted fact. Everything else waits for approval.
3. Block categories by default: passwords, payment details, health, sex, legal advice, children, other people's secrets. Apple's filter shows blocking will leak [F1, F39].
4. Encrypt on the phone, with a key we cannot use. Require Face ID to open it, separate from the phone passcode where possible.
5. Show which AI read which fact, and when. Offer "pause" and "delete last hour".
6. Safety design with domestic-abuse experts: no shared accounts, a new-device alert, no hidden mode, and a quick delete.
7. Delete raw notes by default. Pause deletion if a legal dispute is expected (CR).

**Is security a selling point? Mostly an entry ticket (opinion, 70% confidence).** People may refuse without it, but few buy a tool for its encryption. Apple's privacy work did not prevent the backlash. **"It never listens" is a much stronger and simpler promise than "it listens safely"**, and only designs E and F can make it.

## 7. Handing facts to ChatGPT, Claude and Gemini

| | Live link to our server (MCP) | On a phone | Paste or import today |
|---|---|---|---|
| **Claude** | Yes on all plans; **Free users get one custom connector** [F48] | Remote connectors work across Claude apps, including mobile [F48]. The page does not clearly say one can be **added** on mobile | Memory import on all plans. Listed for web and desktop, marked experimental, and **may not keep personal details** [F49] |
| **ChatGPT** | OpenAI's help page: custom servers for Business, Enterprise and Edu, **web only** [F50]. A third-party guide says Plus and Pro get read-only access that then appears on mobile [F51, snippet]. **Conflict, not resolved** | A plugin published in OpenAI's directory is the likely route for ordinary users. Mobile support varies by plugin [F52] | Paste into a chat, project or custom instructions (background) |
| **Gemini** | **No consumer route for a custom server was found.** Android's AppFunctions link to Gemini was in private preview in May 2026 [F53, snippet] | Not for us yet | Paste-in memory import exists, on the **web**, and **not in the EEA, UK or Switzerland** [F54] |

**What works for ordinary people today (opinion)**

1. **Copy one "About me now" page and paste it.** Ugly, universal, works on every phone. Goes stale.
2. **Claude connector,** set up once on the web. Best live option.
3. **ChatGPT plugin,** after OpenAI's review. Biggest audience, least control.

**Strategic problem:** each AI company already has memory, and Google and Anthropic offer imports. A neutral fact store is useful mainly to people who use two or more AIs. Omi already offers this link, with tools to read, add, edit and delete memories [F4].

## 8. Two-week prototype

**Question:** do captured facts make AI answers better, and does all-day sound add enough over a recap to justify its cost?

### Setup: five or six people, one day to prepare

1. **Consent.** Each person signs a one-page note. Record sound only when everyone present has agreed in writing. **Do not run all-day sound in public, at clients, with children, or in unagreed homes.** Get legal advice first if the all-day arm runs anywhere else.
2. **Baseline.** Each person writes a typed "About me" page in ten minutes. This is the rival to beat.
3. **Quiet signals.** iPhone: use Shortcuts to add today's calendar events, photo count and arrive/leave times for five chosen places to a dated note. Android: Tasker or a similar tool. (Tool abilities are background; test on day zero.)
4. **Evening recap.** At 21:00 a reminder opens the day's note. Speak for 60–90 seconds into the phone's voice recorder or dictation: *what happened, what did I promise, what did I decide, what did I like or dislike, what changed?*
5. **Extraction.** Send the note and recap to one fixed AI model with one fixed instruction: return at most seven facts, each with type, whose fact, exact source words, confidence and expiry. Return "none" when unsure.
6. **Review.** Tick keep, fix, wrong or not useful. Time it. Kept facts go to one encrypted file per person.
7. **Sound arm, days 8–14 only.** In agreed settings, two or three people also run Omi's phone-microphone mode [F3], or a plain recorder with later transcription. Read Omi's data terms first; its default processing was not checked. Aim for 12 hours at least twice, for example alone at home or in an agreed team office.
8. **Plant 40 test facts** in the sound arm: 10 promises, 10 changes of mind, 10 TV or podcast lines, 10 statements by someone else.

### Schedule

| Days | Work |
|---|---|
| 0 | Set up, consent, typed baseline, test Shortcuts |
| 1–7 | Quiet signals and recap |
| 8–14 | Same, plus the sound arm for two or three people |
| 15–16 | Blind comparison and write-up |

### Blind comparison

- Each person logs **three real questions a day** they would ask an AI. Choose 40 per person **before** looking at the facts.
- Answer each with the same model four ways: **(1)** no facts, **(2)** typed page, **(3)** typed page plus recap facts, **(4)** as 3 plus sound facts, where available.
- Another team member removes labels and shuffles. The owner picks the better answer or "same", and marks any answer that is wrong or creepy.
- Five people × 40 questions = 200 pairs. The margin is about ±7 points at best, and wider because answers from one person are alike (est.). It gives a direction, not proof. The sound arm is smaller and only shows large effects.

### Measures and thresholds (opinion)

| Measure | Pass | Stop or change |
|---|---|---|
| Facts kept per person per day | 2–7 | <1, or >15 with low usefulness |
| Kept facts still judged useful a week later | ≥60% | <35% |
| Proposed facts that are wrong, before review | ≤10% | >20% |
| Wrong facts left after review | ≤2% | >5% |
| Planted TV or other-person lines saved as the user's | ≤1 of 20 | ≥4 of 20 |
| Planted promises found | ≥8 of 10 | ≤5 of 10 |
| Changes of mind recorded correctly | ≥8 of 10 | ≤5 of 10 |
| Facts beat **no facts,** share of decided pairs | ≥65% | <55% |
| Facts beat the **typed page** | **≥60%** | **<52%: a typed page is enough** |
| Answers made worse by facts | ≤10% | >20% |
| Evening recap done | ≥11 of 14 days | <8 of 14 |
| Daily effort including review | ≤2 minutes | >4 minutes |
| Battery, quiet signals | ≤5% | >10% |
| Battery, 12 hours of sound | ≤25% | >40% |
| Sound actually captured, excluding calls | ≥95%, gaps shown | <85%, or silent gaps |
| Would be upset to lose it (day 14) | ≥3 of 5 | ≤1 of 5 |

### Reading the result

- **Recap does not beat the typed page:** stop. The filter has no product value here.
- **Recap wins, sound adds under 5 points:** drop all-day sound for good.
- **Sound adds 10 points or more and wrong facts stay low:** consider sound only for announced moments (design C), then take legal advice.
- **People stop recapping by day 10:** the habit fails. Try three-tap prompts before considering a microphone.

Teammates know the goal and are kinder than real users. A pass earns a test with 15–20 strangers, not a build.

## 9. Conclusion

**Best design: F.** Quiet signals, a prompted evening recap and tap-to-note, with a strict fact store the user approves. It can honestly say **"It never listens unless you tap."**

**Weakest link: deciding what is true, whose it is and worth keeping, from messy life.** Published tests are weak even on clean text, and products still mix up speakers and TV. Consent is a close second: engineering cannot make strangers agree.

**Second worry: little is ownable (opinion).** Omi has the phone app and AI link. Amazon and Apple have the devices. ChatGPT, Claude and Gemini have memory. A better filter must be **proved** better, and the assistants could copy it.

| Claim | Confidence |
|---|---|
| All-day sound as the main product: **no** | 85% |
| Design F can be built with public tools in 6–10 weeks by two engineers (est.) | 80% |
| Design F beats a ten-minute typed page in blind tests | **45%** |
| People keep up the recap for two months | 25–30% |
| An unreviewed filter reaches 95% correct facts from all-day sound in 2027 | 5–10% |

**Overall: run the two-week prototype; do not build all-day listening.** If facts do not beat a typed page, park it.

**What would change this view:** Apple releasing Siri Recap widely without legal trouble, a court ruling that brief on-phone processing is not interception, or independent tests showing over 95% correct facts from everyday speech.

## Not found

- Any measured 12-hour battery or heat test of a third-party phone listening app.
- Precision for promises or preferences from real everyday speech, or own-voice accuracy from a pocket.
- Any blind test showing that captured life facts improve AI answers.
- Research on overheard speech planting false memories.
- Any ruling on own-voice-only or text-only all-day capture, or on court access to a life-fact store.
- A clear OpenAI statement on custom servers for Free, Plus and Pro users.
- Any consumer route for custom servers in Gemini.
- Omi's user numbers, retention, or how reliably phone-only capture runs.

## Evidence

All accessed 2026-12-22. "Undated" means no date was seen. "Read" often means the relevant parts, sometimes through a page-reading tool's summary.

| # | Source | Date | Read or snippet |
|---|---|---|---|
| F1 | [Macworld: Siri Recap tested](https://www.macworld.com/article/3291267/siri-recap-tested-audio-intelligence-apple-watch.html) | 2026-12-15 | Read |
| F2 | [iDrop News: Apple pulls Siri Recap and Live Rewind](https://www.idropnews.com/news/apple-pulls-siri-recap-live-rewind-watchos-27-3/272501/); also [404 Media](https://404media.co/state-attorneys-general-are-looking-into-apple-watchs-always-listening-ai-features) | 2026-12-14; 2026-12-07 | Both read. The 404 text retrieved said "at least one" state; iDrop names New Hampshire. No official document seen. Apple did not say the state inquiry caused the delay |
| F3 | [Omi on the App Store](https://apps.apple.com/us/app/id6502156163) | Version notes, Dec 2026 | Read; vendor. 4.6 stars, 376 ratings on this listing |
| F4 | [Omi MCP documentation](https://docs.omi.me/doc/developer/MCP) | Undated | Read; vendor |
| F5 | [Engadget: Bee Eclipse review](https://engadget.com/2340613/bee-eclipse-review-ai-note-taker-with-room-to-improve/) | 2026-12-09 | Read; one reviewer |
| F6 | [Omi feedback: recording stops when other audio plays](https://omi.featurebase.app/p/recording-stops-stuck-when-other-audio-plays-omi-does-not) | Date not seen | Snippet only |
| F7 | [Android: foreground service types](https://developer.android.com/develop/background-work/services/fgs/service-types) | Undated | Read |
| F8 | [Android: background start restrictions](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start) | Undated | Read |
| F9 | [Android: sharing audio input](https://developer.android.com/media/platform/sharing-audio-input) | Undated | Read |
| F10 | [Android 17 behaviour changes](https://developer.android.com/about/versions/17/behavior-changes-all) | 2026 | Read |
| F11 | [Android 12 behaviour changes](https://developer.android.com/about/versions/12/behavior-changes-all) | 2021 | Read |
| F12 | [Google Play: foreground service requirements](https://support.google.com/googleplay/android-developer/answer/13392821) | Undated | Read |
| F13 | [Google Play: User Data policy](https://support.google.com/googleplay/android-developer/answer/10144311) | Undated | Read |
| F14 | [DSP.Ear: continuous audio sensing on phones](https://arxiv.org/pdf/1409.3206) | 2014 | Read in part. Power measured; battery life modelled |
| F15 | [Omi help: app issues](https://help.omi.me/en/articles/13154273-omi-app-issues) | Updated about early Dec 2026 | Read; vendor |
| F16 | Apple: [multitasking camera access supported](https://developer.apple.com/documentation/avfoundation/avcapturesession/ismultitaskingcameraaccesssupported); [entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.avfoundation.multitasking-camera-access); [video-call picture in picture](https://developer.apple.com/documentation/avkit/adopting-picture-in-picture-for-video-calls) | Undated | Read |
| F17 | Apple: [startMonitoringVisits](https://developer.apple.com/documentation/corelocation/cllocationmanager/startmonitoringvisits()); [CLVisit](https://developer.apple.com/documentation/corelocation/clvisit) | Undated | Read |
| F18 | [Google Play: permissions policy](https://support.google.com/googleplay/android-developer/answer/16558241) | Undated | Read |
| F19 | [Apple: motion activity manager](https://developer.apple.com/documentation/coremotion/cmmotionactivitymanager) | Undated | Read |
| F20 | [Apple: accessing the event store](https://developer.apple.com/documentation/eventkit/accessing-the-event-store) | Undated | Read |
| F21 | [Apple: photo library](https://developer.apple.com/documentation/photos/phphotolibrary) | Undated | Read |
| F22 | [Apple: Health background delivery](https://developer.apple.com/documentation/healthkit/hkhealthstore/enablebackgrounddelivery(for:frequency:withcompletion:)) | Undated | Read |
| F23 | Apple: [Journaling Suggestions](https://developer.apple.com/documentation/journalingsuggestions); [suggestion types](https://developer.apple.com/documentation/journalingsuggestions/journalingsuggestion) | Undated | Read |
| F24 | [Apple: Focus status](https://developer.apple.com/documentation/intents/infocusstatus) | Undated | Read |
| F25 | [Android: NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService) | Undated | Read in part. User grant step is background |
| F26 | [HaluMem](https://arxiv.org/html/2511.03506v3) | Nov 2025, version 3 | Read in part; preprint, generated data |
| F27 | [LifeDialBench](https://arxiv.org/html/2604.11182v2) | April 2026 | Read in part; listed as ACL 2026 Findings (snippet) |
| F28 | [Entity Exchange in the Wild](https://aclanthology.org/2026.acl-industry.132.pdf) | July 2026 | Read in part; company authors, private data |
| F29 | [General User Models](https://arxiv.org/html/2505.10831v3) | May 2025 | Read in part |
| F30 | [Vice on The Verge's Bee review](https://vice.com/en/article/this-ai-memory-device-records-your-life-and-gets-most-of-it-wrong) | 2025-03-18 | Read; second-hand |
| F31 | [HyWA personal voice detection](https://arxiv.org/pdf/2510.12947v2) | Oct 2025 | Read in part; preprint |
| F32 | [Penfield: LoCoMo audit](https://penfieldlabs.substack.com/p/we-audited-locomo-64-of-the-answer) | 2026-04-08 | Read; interested party, according to a search summary |
| F33 | [OP-Bench](https://arxiv.org/html/2601.13722v1) | Jan 2026 | Read in part; preprint |
| F34 | [PersistBench](https://arxiv.org/html/2602.01146) | Feb 2026 | Read in part; preprint. A case fails if any of three tries fails |
| F35 | [End-of-day pain recall](https://pmc.ncbi.nlm.nih.gov/articles/PMC2617790); [phone diary compliance](https://pmc.ncbi.nlm.nih.gov/articles/PMC7919385) | Not seen | **Snippets only.** Pages blocked reading, and the match between each figure and link was not confirmed |
| F36 | [18 USC 2510](https://www.law.cornell.edu/uscode/text/18/2510) | Current code | Definitions read |
| F37 | [NBC News: wearing several AI devices](https://www.nbcnews.com/tech/tech-news/wore-bunch-ai-devices-was-probably-overkill-rcna263705) | 2026-03-16 | Read; one reviewer |
| F38 | [CNIL on smart glasses](https://www.cnil.fr/en/smart-glasses-cnil-calls-vigilance) | May 2026 | Snippet |
| F39 | [Apple Support: Audio Intelligence privacy](https://support.apple.com/en-us/148354) | Undated, 2026 | Read |
| F40 | [TechCrunch on always-listening features](https://techcrunch.com/2026/09/09/apple-watchs-new-ai-features-are-normalizing-the-idea-that-technology-is-always-listening/) | 2026-09-09 | Read |
| F41 | [EDPB Statement 1/2026 on smart glasses](https://www.edpb.europa.eu/documents/statement/statement-of-the-edpb-on-smart-glasses_en) | 2026-10-13 | Read; preliminary guidance |
| F42 | [Stephenson Harwood on smart glasses](https://www.stephensonharwood.com/insights/smart-glasses-sighting-the-risks/) | 2026 | Snippet |
| F43 | [PCWorld: privacy experts on Siri Recap](https://www.pcworld.com/article/3232402/will-siri-recap-make-the-apple-watch-creepy-privacy-experts-weigh-in.html) | 2026-09-11 | Read |
| F44 | [DLA Piper on United States v. Heppner](https://www.dlapiper.com/en-us/insights/publications/2026/02/are-ai-generated-documents-privileged-key-takeaways-from-heppner) | Decision 2026-02-17 | Article read; ruling not opened |
| F45 | [Morgan Lewis on early AI privilege decisions](https://www.morganlewis.com/fr/pubs/2026/02/when-ai-meets-privilege-early-court-decisions) | Feb 2026 | Snippet |
| F46 | [Refuge on wearable technology abuse](https://refuge.org.uk/news/refuge-exposes-alarming-new-patterns-of-abuse-involving-wearable-technology/) | Undated, about early 2026 | Read; the 62% covers all technology abuse, not wearables alone |
| F47 | [Sleeper memory poisoning](https://arxiv.org/html/2605.15338) | May 2026 | Read in part; preprint |
| F48 | [Claude: custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) | Undated | Read |
| F49 | [Claude: import and export memory](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude) | Updated Dec 2026 | Read |
| F50 | [OpenAI: developer mode and MCP apps](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt) | Updated Dec 2026 | Read |
| F51 | [Boomi: connect ChatGPT](https://help.boomi.com/docs/Atomsphere/Platform/Connect_chatgpt_setup) | Date not seen | Snippet; third party, may be old |
| F52 | [OpenAI: apps in ChatGPT](https://help.openai.com/en/articles/11487775-apps-in-chatgpt) | Undated, covers July 2026 onward | Read. No full plan or device list given |
| F53 | [Android: AppFunctions](https://developer.android.com/ai/appfunctions) | May 2026 status | Snippet |
| F54 | [Google: import to Gemini](https://support.google.com/gemini/answer/16868299?hl=en) | Undated | Read |

## Method and limits

25 web searches, the full allowance. Vendor pages and single reviewers carry much of the product evidence. Several academic papers are preprints and use generated conversations. The Omi app, Shortcuts steps and Android tools were not tried. State recording laws were taken from CR, not re-read.
