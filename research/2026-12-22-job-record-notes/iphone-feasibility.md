# Job record app: can it be built reliably on iPhone?

Date: 2026-12-22. Desk research only. Nothing was built and no phone was tested.

**Source labels:** [J#] refers to the Evidence table, which says whether the page was read or only seen as a search snippet. **(est.)** is my calculation or estimate. **(opinion)** is judgement. **(background)** is general knowledge not checked in this pass.

## Verdict

| Question | Answer | Confidence |
|---|---|---|
| Can an iPhone app record for two hours with the screen locked? | Yes, Apple documents it. Phone calls and silent failures are the risk | Medium-high |
| Can Apple's own speech-to-text run on the phone? | Yes. Whether it keeps running for two hours while locked is not documented | Medium |
| Can Apple's own model write the record? | Yes, in pieces, when the app is open. It cannot read a whole visit at once | Medium |
| Is the text accurate enough from a pocket, in noise, with several people? | **Probably not for prices and "not included" without checking** | Medium. No pocket or jobsite test was found |
| Can it say who agreed to what? | Not with Apple's tools. Open tools can separate voices, but need the audio kept until the end | Medium-high |
| Does cloud cost matter? | No. About US$0.01 to US$0.70 per visit (est.) | High on arithmetic |

**Recommendation (opinion): build the two-week test, not the product.** Aim for a *draft the tradesperson confirms*, never an automatic record of what was agreed. Test it against a cheaper rival: a 60-second spoken recap at the end of the job.

**Three design changes the evidence forces:**

1. **Do not delete audio straight away.** Keep it encrypted on the phone until the record is approved. Otherwise a failed transcript cannot be repaired, voices cannot be separated well, and a disputed price cannot be replayed.
2. **Record while locked; write the record when the app is opened.** Apple limits its on-device model in the background.
3. **The user must confirm every price and change.** Show the words and time behind each one.

## 1. Background microphone

**What Apple permits**

| Topic | Finding |
|---|---|
| Recording while locked | Allowed. The app declares the `audio` background mode and the user grants microphone permission [J1] |
| Indicator | iOS shows an orange indicator while any app uses the microphone [J2] |
| Start from a button or Siri | `AudioRecordingIntent` supports this, but the app **must** show a Live Activity throughout, or recording stops [J3] |
| Length | A Live Activity lasts up to eight hours [J4]. Two hours fits |
| App Review | Needs explicit consent and a clear visual or audible sign when recording (2.5.14). Background modes only for their intended purpose (2.5.4). Avoid rapid battery drain and excess heat (2.4.2) [J5] |
| Cloud use | Sharing personal data with third-party AI must be disclosed and explicitly permitted (5.1.2(i)) [J5] |

Apple's consent rule covers the app's user. **Consent from the customer is a separate legal question, not researched here.**

**Where it breaks**

| Event | What happens | Response |
|---|---|---|
| Incoming call, banner style | Recording can continue until the call is **accepted**, if the app asks for this [J6] | Set the preference |
| Incoming call, full-screen style | Interrupts recording. The preference has no effect [J6] | Ask the user to choose banners |
| Accepted call | The microphone is lost, leaving a gap [J6] | Mark the gap in the record |
| After the call | iOS 27 adds clearer "inactive" and "you may resume" notices. The old system could miss the end signal [J7] | Use the new notices, then alert the user if recording is not back |
| Resuming while locked | A developer reports that restarting after a call always fails in the background [J8, snippet] | Assume a tap may be needed |
| Siri, alarms, other audio apps | Alarms and non-mixing audio sessions can interrupt [J1]. No Siri-specific Apple statement was found | Test each |
| Silent failure | Reports of microphone input turning to zeros with no error, including on iPhone 18 Pro [J9, snippet] | Check the sound level every few seconds |
| App killed | One developer reports a kill after about 50 seconds in the background on iOS 26.5. A reply disputes the cause [J10, snippet] | Save audio in short files. Test early |
| User force-quits the app | Recording ends (background) | Save as you go |

**Tradespeople take calls during jobs, so interruptions are normal use, not an edge case (opinion).** The app must show recorded minutes and gaps, and never imply it heard everything.

## 2. Speech to text

### Apple's SpeechAnalyzer and SpeechTranscriber

| Topic | iOS 26 and 27 |
|---|---|
| Design | Runs on the device, and is meant for long and distant audio such as meetings [J11] |
| Change in iOS 27 | Only new ways to feed in audio [J12]. An independent test on Macs found **the same accuracy as version 26** [J13] |
| Speaker separation | **None.** The modules are transcription, dictation and speech detection [J14] |
| Custom words | Apple documents word lists for `DictationTranscriber`, **not** `SpeechTranscriber` [J15] |
| Cost of using the dictation module instead | On clean read speech it made 4.3 times as many errors: 7.13% against 1.64% [J13] |
| Useful extras | Time and confidence for each piece of text [J16]. These can link photos and flag doubtful prices |
| Languages | About 30 locales, by one developer's count [J17]. Language files download separately [J11] |
| Devices | Apps must check support. Some older devices are unsupported [J18, page and snippet] |
| Background and two-hour sessions | **No Apple statement found**, either way |

Apple's transcriber runs outside the app's own process, according to a developer [J19]. It may therefore escape the limit below, but this is an inference. Test it on day one.

### Open options

**New iOS 27 obstacle:** apps now need a special entitlement to use the Neural Engine in the background, for Core ML and similar tools [J20, J21]. The entitlement page does not say whether approval is needed. Without it, an open model must use the main processor or wait until the app is open.

| Option | Role | Licence | Notes |
|---|---|---|---|
| **Parakeet v2 / Ultra** | English / 25 European languages | CC BY 4.0 [J22, J23] | Best evidence here. Ultra is about 600 MB [J24] |
| **FluidAudio** | Runs Parakeet and speaker separation on iPhone | Apache 2.0 code [J25]; converted speaker models carry a "scoped CC BY 4.0" notice [J26] | Active project. Check notices before shipping |
| **WhisperKit / SpeakerKit** | Whisper, plus pyannote speaker separation | Vendor lists WhisperKit as MIT [J27]; check each model | SpeakerKit is in the open package [J28] |
| **pyannote community-1** | Speaker separation | **Not confirmed:** page needs a login | Used by SpeakerKit [J28] |

**Speaker separation:** one app maker measured 6.8% error on 16 meetings when processing the finished file, and 10.9% live [J29]. That is optimistic: it ignored overlapping speech, and the live model was trained on the same type of meeting. FluidAudio's own sample gives 17.7% on one meeting [J30].

Separation gives "Speaker 1" and "Speaker 2", not names. The app must still learn which voice is the tradesperson.

**Memory:** separation peaked at 494 MB on an iPhone 13 for a 36-minute meeting, a stated risk of being killed in the background [J31]. Run it at the end, in the open app.

## 3. Accuracy: the main problem

Word error rate (WER) is the share of words wrong, missing or invented. **Rows use different data and scoring, so compare within a row, not between rows.**

| Test | Result | Source |
|---|---|---|
| Clean audiobooks | Apple 2.1%, Parakeet v2 2.0% | [J17, J32] |
| Six real meetings, headset microphones mixed | **Apple 20.9%, Parakeet Ultra 17.1%** | [J24] |
| Same meeting set, headset against one distant microphone (Whisper large-v2, 2022) | 16.9% against **36.4%** | [J33] |
| Parakeet v2, meetings with added noise | 11.2% clean; 25.4% when noise equals speech; 36.6% when noise is louder | [J22] |
| One distant microphone, real offices, 2024 challenge | Winner 17.7%, baseline 35.5%. With speaker labels counted: 22.2% and 41.4% | [J34] |
| Phone microphone covered by a T-shirt (2019 study) | A T-shirt had little effect, but WER was already about 30% uncovered. Thicker covers made it worse | [J35] |

**Planning range for a pocket on a noisy job: 25–45% WER (est.).** It rests on the distant-microphone rows above. **No study of a phone in a pocket, moving, on a jobsite was found.**

At 30% WER, a visit with 10,800 spoken words has about 3,240 word errors (est.). Most are harmless. The costly ones are few and look normal.

### Where errors cost money

| Type | Evidence | Example of harm |
|---|---|---|
| **Prices, clear speech** | Good. In a workplace benchmark, exact currency amounts were recovered 85–100% of the time across 20 systems [J36] | Apple's engine was not tested |
| **Prices, noisy speech** | **No published figure found** | "Fifteen hundred" heard as "fifty hundred" |
| **All details in one clip right** | Best system 67.7%, with about five details per clip. These include web and email addresses, which are harder than prices [J36] | One wrong item spoils the record |
| **Negation** | No dropped-"not" rate for this setting was found. In a study of AI clinical notes, 30% of invented statements were negations [J37] | "That's **not** included" becomes "included" |
| **Withdrawn statements** | An audit of three medical note products found a treatment the clinician withdrew recorded as given [J38, preprint] | "Actually, leave the tap" stays on the bill |

**How errors stack up (est.):** if the speech step gets a price right 90% of the time and the writing step 90%, one price is right 81% of the time. Five independent prices are all right only 35% of the time (0.81⁵). At 97% for each step, five are right 74% of the time.

So the product needs confirmation even with good components.

## 4. Apple Foundation Models in iOS 27

### Context size, resolved

Apple's documentation says the limit **depends on the phone and iOS version** [J39]:

| iPhone | Model | iOS 27.0–27.1 | iOS 27.2 and later |
|---|---|---|---|
| 17 Pro, 17 Pro Max, Air, 18 Pro, 18 Pro Max, Duo | AFM 3 Core Advanced, 20 billion parameters | 8K | 8K |
| 15 Pro, 16 family, 17, 17e | AFM 3 Core, 3 billion parameters | 4K | **8K** |
| Older iPhones | None | — | — |
| Any supported phone, through Apple's servers | AFM 3 Cloud | 32K | 32K |

**Both earlier figures are explained.** Older Apple pages still say 4,096 [J40]. An Apple video shows 8,192 in sample code [J41]. iOS 27.2 is listed at 26 October 2026 [J42]. Apple advises checking the size while the app runs. Input and output share the limit.

### Other limits

| Topic | Finding |
|---|---|
| Photos | Both on-device models understand images [J39]. Larger images use more of the limit [J41] |
| Structured output | Supported, with strong guarantees on **form**, not truth [J43] |
| Arithmetic and logic | Apple lists basic maths and logical reasoning as things to **avoid** [J44]. Add up totals in ordinary code |
| Background use | Limited when on battery **and** in the background, according to an Apple engineer. No number was found. One developer hit it after four requests [J45, snippets] |
| Foreground use | Apple's table says "Unlimited" on the device [J46] |
| Languages | 16 listed, including English and Spanish [J47] |
| Storage | Up to 8 GB, or 14 GB on phones with the larger model [J47] |
| Acceptable use | Bars inaccurate output, or unsupervised decisions with material impact, in high-risk areas including legal, finance and employment [J48]. Keep human approval, and do not market it as legal proof (opinion) |
| Quality on noisy job talk | **No independent test found** |

### Private Cloud Compute (Apple's servers)

- **Cost:** no cloud API charge. The developer must be in the Small Business Program, have under 2 million first-time downloads, and hold an entitlement [J49].
- **If the firm outgrows this:** it has six months to move [J49].
- **Quota:** a daily limit per user, higher with paid iCloud+. **Apple's pages give no number** [J41, J46].
- **Needs:** a connection and a phone that supports Apple Intelligence. It does **not** rescue older phones [J46].
- **Reliability:** one developer reports instant refusals while quota remained [J50, snippet].

## 5. A two-hour visit

### Size (est.)

| Case | Share of time with speech | Words at 150 a minute | Tokens with times and speaker labels |
|---|---|---|---|
| Quiet | 35% | 6,300 | About 12,000 |
| **Typical** | **60%** | **10,800** | **About 20,000** |
| Constant talk | 90% | 16,200 | About 30,000 |

Method: 0.75 words per token, plus about 40% for times and labels.

| Model | Room for transcript per pass (est.) | Passes for a typical visit |
|---|---|---|
| 4K on the phone | About 1,200 tokens | 17 |
| 8K on the phone | About 3,600 tokens | 6 |
| 32K Apple server | Whole typical visit. Constant talk is too close to the limit | 1, or 2 when long |
| Large cloud model | Whole visit | 1 |

### Splitting without losing a late correction

**Do not summarise each part and then summarise the summaries.** That can keep an early price and lose "actually, call it 450". Use a running list instead:

1. Split at pauses, with about 10% overlap.
2. From each part, extract **events**, not a summary: item, amount, status, exact words, time. Status is one of: proposed, agreed, changed, withdrawn, excluded.
3. Give each part the current list of open items, so "make it 450" can attach to the right item.
4. **Never overwrite.** Store the change as a new event. Ordinary code picks the latest agreed amount and does the sums.
5. For each price, search the whole transcript again for the item name and any number. Check those passages together.
6. Show "Was 380, changed to 450 at 1:42" and ask the user to confirm.
7. If an item has two amounts and no clear agreement, show a question, not an answer.

**This remains weak.** In a 2026 study of short restaurant bookings, the final details were fully right in 85% of dialogues where the user changed their mind. The authors expected harder targets to do worse [J51]. Vague references such as "that other one" may defeat step 3.

### Cost per visit

Assumptions (est.): 22,000 input tokens including instructions, and 5,000 output tokens including reasoning. Prices read on 2026-12-22.

| Route | Arithmetic | Cost |
|---|---|---|
| On the phone | No usage charge | **US$0** |
| Apple server | No API charge if eligible [J49] | **US$0** |
| Cloud text, Claude Haiku 5.5 (US$0.10 / US$0.50 per million) [J52] | 0.0022 + 0.0025 | **US$0.005** |
| Cloud text, Claude Sonnet 5.6 (US$2 / US$10) [J52] | 0.044 + 0.050 | **US$0.09** |
| Cloud text, Claude Opus 5.6 (US$4 / US$20) [J52] | 0.088 + 0.100 | **US$0.19** |
| Second checking pass | Doubles the text cost | US$0.01 / 0.19 / 0.38 |
| Cloud speech, AssemblyAI with speakers (US$0.21 + US$0.02 an hour) [J53] | 2 × 0.23 | **US$0.46** |
| Cloud speech, Deepgram streaming with speakers (US$0.0048 + US$0.0020 a minute) [J54] | 120 × 0.0068 | **US$0.82** |
| Ten photos through Sonnet 5.6, at about 1,600 tokens each | 16,000 × US$2 per million | US$0.03 |

**Full cloud backup:** 0.46 + 0.19 + 0.03 = **about US$0.68 a visit**. At 40 visits a month that is about US$27. Text-only backup with two Sonnet passes is about US$7.50 a month.

**Cost should not decide this.** Privacy and accuracy should. Sending audio out breaks a "never leaves your phone" promise.

## 6. Battery, heat and storage

**No trustworthy measurement of two hours of locked-screen recording plus transcription on a current iPhone was found.**

| Item | Evidence or estimate |
|---|---|
| Battery, bad case | One App Store reviewer lost just over half the battery in almost two hours. That app needed the screen awake [J55, snippet] |
| Battery, recording only | One vendor claims 24 hours for about 50% on an iPhone SE [J55, snippet]. Unverified |
| Battery, this app | **7–20% for two hours, screen off (est.).** Assumes 0.5–1.5 W and a battery of about 14–15 Wh. Low confidence |
| Heat | No data found. Sun, a pocket and charging add risk (opinion) |
| Speed at the end | A small Parakeet model ran at about 92 times real time on an iPhone 16, in one developer's 27-second test [J19]. Two hours would be under two minutes, if speed held (est.) |
| First load | Parakeet Ultra took about 105 seconds to load on an iPhone 18 Pro Max after an app update, against 12 on a 16 Pro Max [J56] |
| Audio | 230 MB uncompressed, or about 29 MB compressed at 32 kbps (est.) |
| Text | Under 1 MB (est.) |
| Photos | 20 at 2–3 MB each: 40–60 MB (est.) |

**Lowest-risk design (opinion):** record compressed audio while locked, then transcribe when the app is opened. This avoids most background limits. The cost is a wait of a few minutes and no live transcript.

## 7. Quick photo while listening

| Route | Works? | Catch |
|---|---|---|
| **Camera inside the app** | Best first choice | The app must be on screen: Apple bars camera use in the background [J57] |
| **Action button, Lock Screen or Control Center** | Yes, through a locked-camera extension [J58] | It cannot use the network or the app's shared storage. Photos are handed over afterwards [J58] |
| **Camera Control** | Can launch the app if it adopts the same framework [J59] | The user must choose the app in Settings (background) |
| **Normal Camera app** | Simplest habit | Import later by time taken. Needs photo library permission |

**Does opening the camera stop recording? No clear Apple answer was found.**

- By default a camera session can change the app's audio settings, and does not restore them [J60]. Switch this off and add no microphone input to the camera.
- A developer reports the audio engine stopping when a camera session was set up [J61, snippet].
- **Video is riskier than photos,** because it also needs the microphone (opinion). Offer photos only at first.
- Test the locked-camera extension while the main app records. Nothing found confirms this works.

**Linking photos to speech:** save the time of each photo and attach speech from 30 seconds before to 60 seconds after (est.). Transcript pieces carry times [J16]. Let the user move a photo, because people often describe a problem well before or after taking its picture.

## 8. Two-week prototype

### Build

| Days | Work |
|---|---|
| 1–2 | Locked recording on three phones: one 15 Pro or 16, one 17 Pro or 18 Pro, one older phone. Two hours, with calls, Siri, alarms, camera and music. **Stop here if this fails** |
| 3–5 | Apple speech-to-text and Parakeet on the same audio, live and at the end |
| 6–8 | Event extraction on the phone, Apple's server and one cloud model. Running list and review screen |
| 9–10 | Score everything and write up |

No accounts, invoices, sharing or design polish.

### Sixteen recordings

- **Eight staged jobs** with a script of planted facts. Across the eight, include 40 agreed prices, 25 changes, 20 exclusions ("not included"), 15 withdrawn items and 15 near-miss numbers, such as 15 and 50.
- **Eight real jobs**, with everyone's written consent. Two people agree the correct record from the audio.
- At least four last two hours. Include a van, a drill or vacuum, an outdoor job, strong accents and three or more people.
- **Record each job four ways at once:** trouser pocket, chest pocket, phone on a surface, and a clip-on microphone as reference.
- **Control:** the tradesperson also speaks a 60-second recap at the end.

If the real jobs contain as many, there are about 130 prices and changes in total (est.). At 90% success the margin is about ±5 points (est.), and wider for each measure alone. That is enough to choose a direction, not to advertise accuracy.

### Measures and thresholds (opinion)

| Measure, before user edits | Pass | Stop or change design |
|---|---|---|
| Minutes captured, excluding accepted calls | ≥99%, no silent gaps | <95%, or any unreported loss over 1 minute |
| Agreed prices with right item **and** amount, chest pocket | ≥90% | <75% |
| Scope changes captured | ≥85% | <70% |
| Final price right after a correction | ≥90% | <75% |
| Exclusions kept as exclusions | ≥95% | <85% |
| **False agreed prices or changes** | ≤1 in every 4 jobs | >1 per job |
| User time to check and fix | ≤3 minutes | >7 minutes |
| Battery for two hours | ≤20% | >35% |
| Ready after opening the app | ≤5 minutes | >15 minutes |

**How to read a failure**

- The clip-on microphone passes and the pocket fails: the problem is sound capture. Change where the phone goes, or sell a microphone.
- Cloud passes and the phone fails: the problem is Apple's models. Use cloud with permission.
- **The 60-second recap matches or beats two hours of listening:** drop continuous listening. The recap is simpler and avoids most consent, battery and noise problems.

### Minimum product

Start and stop, locked recording with visible gaps, in-app photos, transcription at the end, a draft with evidence for each price, a confirm step, PDF export and automatic audio deletion after approval. English only, on Apple Intelligence iPhones running iOS 27.2 or later.

**Time: 8–10 weeks for two engineers after a passed prototype (est.),** or 16–20 engineer-weeks. Add three to four weeks for cloud backup, older iPhones or named speakers (est.).

## Weakest link

**Getting the right words from a pocketed phone in a noisy place, for the few sentences that carry money.** The best comparable tests put distant single-microphone error at roughly 18–36%, and a wrong price looks like a right one. A better writing model cannot recover a word the microphone missed.

The second weakest link is trust: a call or silent microphone fault leaves a gap that the user may not notice.

## Overall verdict

**Build the prototype; do not commit to the product.**

- **A confirmed draft is buildable on iPhone today:** about 75% confidence.
- **An unattended, reliable record of agreed prices is buildable today:** about 10% confidence.
- **Apple-only processing meets the thresholds above from a pocket:** about 20–25% confidence.
- **Little of the technology is ownable (opinion).** Apple's tools are open to every rival. Value would come from trade-specific checks, job software links and trust.

## Not found

- WER for a phone in a moving pocket on a jobsite.
- Apple's accuracy figures, or any Apple statement on two-hour or locked-screen speech-to-text.
- Error rates for prices or negation in noisy speech.
- An independent test of Apple's iOS 27 models on extracting agreements.
- A number for the background limit or the daily Apple server quota.
- Measured battery and heat for this workload.
- Proof that photos, or the locked-camera extension, leave a recording untouched.
- Whether the background Neural Engine entitlement needs Apple's approval.

## Method and limits

24 web searches were used. Apple's documentation was read directly. **Apple's developer forum blocked automated reading**, so every forum claim comes from a search snippet and should be opened before anyone relies on it. The strongest accuracy comparisons [J13, J17, J24, J29, J32] come from one app maker with a commercial interest. It publishes its transcripts, but tested on Macs.

## Evidence

All pages accessed 2026-12-22. "Undated" means no date was seen on the page.

| # | Source | Date | Read or snippet |
|---|---|---|---|
| J1 | [Apple: record audio category](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/record) | Undated | Read |
| J2 | [Apple Support: orange and green indicators](https://support.apple.com/en-us/108331) | Undated | Read |
| J3 | [Apple: AudioRecordingIntent](https://developer.apple.com/documentation/appintents/audiorecordingintent) | Undated | Read |
| J4 | [Apple: Live Activities](https://developer.apple.com/documentation/activitykit/displaying-live-data-with-live-activities) | Undated | Read in part |
| J5 | [Apple: App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) | Undated | Read in part |
| J6 | [Apple: preference for no interruptions from alerts](https://developer.apple.com/documentation/avfaudio/avaudiosession/setprefersnointerruptionsfromsystemalerts(_:)) | Undated | Read |
| J7 | [Apple: handling audio interruptions](https://developer.apple.com/documentation/avfaudio/handling-audio-interruptions) | Undated, covers iOS 27 | Read |
| J8 | [Developer forum: reactivation fails after a call](https://developer.apple.com/forums/thread/813278) | Date not seen | Snippet |
| J9 | [Developer forum: iPhone 18 Pro input all zeros](https://developer.apple.com/forums/thread/859006); [intermittent zero buffers](https://developer.apple.com/forums/thread/836713) | Dates not seen | Snippet |
| J10 | [Developer forum: killed after about 50 seconds](https://developer.apple.com/forums/thread/826462) | Date not seen, iOS 26.5 | Snippet |
| J11 | [Apple WWDC25 session 277](https://developer.apple.com/videos/play/wwdc2025/277/) | June 2025 | Read in part |
| J12 | [Apple: Speech updates](https://developer.apple.com/documentation/updates/speech) | June 2026 | Read |
| J13 | [Lyonesse: macOS 27 speech API test](https://get-inscribe.com/blog/macos-27-speech-api-accuracy.html) | 2026-10-12 | Read; vendor |
| J14 | [Apple: Speech framework](https://developer.apple.com/documentation/speech) | Undated, covers iOS 27 | Read |
| J15 | [Apple: contextualStrings](https://developer.apple.com/documentation/speech/analysiscontext/contextualstrings); [DictationTranscriber](https://developer.apple.com/documentation/speech/dictationtranscriber) | Undated | Read |
| J16 | [Apple: SpeechTranscriber result attributes](https://developer.apple.com/documentation/speech/speechtranscriber/resultattributeoption) | Undated | Read |
| J17 | [Lyonesse: Apple speech against Whisper](https://get-inscribe.com/blog/apple-speech-api-benchmark.html) | 2026-07-13 | Read; vendor |
| J18 | [Apple: SpeechTranscriber](https://developer.apple.com/documentation/speech/speechtranscriber); [forum: not supported](https://developer.apple.com/forums/thread/806765) | Undated | Read; forum is snippet |
| J19 | [FluidAudio issue 1179: iPhone 16 test](https://github.com/FluidInference/FluidAudio/issues/1179) | 2026-11-20 | Read; one developer |
| J20 | [Apple: iOS 27 release notes, Core AI](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27-release-notes) | 2026 | Read in part |
| J21 | [Apple: Background Inference entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.background-tasks.continued-processing.inference) | Undated | Read |
| J22 | [NVIDIA: Parakeet TDT 0.6B v2 model card](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) | Undated | Read in part |
| J23 | [FluidInference: Parakeet Ultra Core ML](https://huggingface.co/FluidInference/parakeet-ultra-coreml) | Undated | Read in part |
| J24 | [Lyonesse: real meetings test](https://get-inscribe.com/blog/parakeet-apple-speech-real-meetings.html) | 2026-11-20 | Read; vendor |
| J25 | [FluidAudio repository and licence](https://github.com/FluidInference/FluidAudio) | Undated | Read in part |
| J26 | [FluidInference: speaker diarization Core ML](https://huggingface.co/FluidInference/speaker-diarization-coreml) | Undated | Licence line read |
| J27 | [Argmax: Apple and Argmax comparison](https://www.argmaxinc.com/blog/apple-and-argmax) | 2025-06-20 | Read; vendor |
| J28 | [Argmax open-source README](https://github.com/argmaxinc/WhisperKit) | Undated | Read in part |
| J29 | [Lyonesse: speaker separation test](https://get-inscribe.com/blog/speaker-diarization-benchmark.html) | 2026-08-26 | Read; vendor |
| J30 | [FluidAudio: diarization guide](https://github.com/FluidInference/FluidAudio/blob/main/Documentation/Diarization/GettingStarted.md) | Undated | Read in part |
| J31 | [FluidAudio 1014: memory use](https://github.com/FluidInference/FluidAudio/issues/1014) | 2026-10-12 | Read in part |
| J32 | [Lyonesse: Parakeet, MOSS and Apple](https://get-inscribe.com/blog/parakeet-moss-apple-speech-benchmark.html) | 2026-07-15 | Read in part; vendor |
| J33 | [Whisper paper](https://arxiv.org/abs/2212.04356) | Dec 2022 | Read in part (results table in the PDF) |
| J34 | [NOTSOFAR-1 challenge summary](https://arxiv.org/html/2501.17304v2) | Jan 2025 | Read in part |
| J35 | [Microphone jammer study](https://arxiv.org/abs/1904.08490) | April 2019 | Read in part; T-shirt value is from its text and chart |
| J36 | [Vals AI: VoiceCodeBench](https://vals.ai/benchmarks/voice-code-bench) | 2026-09-24 | Read; synthetic values, English |
| J37 | [Clinical note hallucination study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12075489/) | 2025 | Read in part |
| J38 | [One note in three: AI scribe audit](https://arxiv.org/abs/2608.31017) | 2026-08-31 | Abstract read; preprint |
| J39 | [Apple: detecting available foundation models](https://developer.apple.com/documentation/foundationmodels/detecting-available-apple-foundation-models) | Undated, covers iOS 27.2 | Read |
| J40 | [Apple TN3193](https://developer.apple.com/documentation/technotes/tn3193-managing-the-on-device-foundation-model-s-context-window) | Undated | Read in part |
| J41 | [Apple WWDC26 session 241](https://developer.apple.com/videos/play/wwdc2026/241/) | June 2026 | Read through a page summary |
| J42 | [Apple security releases](https://support.apple.com/en-us/100100) | iOS 27.2: 2026-10-26 | Read in part |
| J43 | [Apple: Foundation Models](https://developer.apple.com/documentation/foundationmodels) | Undated | Read |
| J44 | [Apple: generating content](https://developer.apple.com/documentation/foundationmodels/generating-content-and-performing-tasks-with-foundation-models) | Undated | Read in part |
| J45 | [Forum: background inference](https://developer.apple.com/forums/thread/798113); [strict limit in extension](https://developer.apple.com/forums/thread/789788); [WWDC25 lab summary](https://developer.apple.com/forums/thread/791086) | 2025, exact dates not seen | Snippet |
| J46 | [Apple: using Private Cloud Compute](https://developer.apple.com/documentation/foundationmodels/adding-server-side-intelligence-with-private-cloud-compute) | Undated | Read |
| J47 | [Apple Support: Apple Intelligence requirements](https://support.apple.com/en-us/121115) | Undated, covers iOS 27.3 | Read in part |
| J48 | [Apple: acceptable use requirements](https://developer.apple.com/apple-intelligence/acceptable-use-requirements-for-the-foundation-models-framework/) | Undated | Read |
| J49 | [Apple: accessing Private Cloud Compute](https://developer.apple.com/private-cloud-compute/) | Undated | Read in part |
| J50 | [Forum: server model refuses at once](https://developer.apple.com/forums/thread/852651) | Date not seen | Snippet |
| J51 | [Conversational reliability study](https://arxiv.org/abs/2603.01423) | 2026-03-02 | Read in part; preprint |
| J52 | [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing) | Read 2026-12-22 | Read in part |
| J53 | [AssemblyAI pricing](https://www.assemblyai.com/pricing) | Read 2026-12-22 | Read in part |
| J54 | [Deepgram pricing](https://deepgram.com/pricing) | Read 2026-12-22; shown as reduced from US$0.0077 | Read in part |
| J55 | App Store reviews and listings, such as [this recorder](https://apps.apple.com/ca/app/id6760857073) | Dates not seen | Snippet. The exact listing for each claim was not confirmed |
| J56 | [FluidAudio issue 1022: slow loading](https://github.com/FluidInference/FluidAudio/issues/1022) | 2026-10-13 | Title and opening read |
| J57 | [Apple: camera not available in background](https://developer.apple.com/documentation/avfoundation/avcapturesession/interruptionreason/videodevicenotavailableinbackground) | Undated | Read |
| J58 | [Apple: Lock Screen camera experience](https://developer.apple.com/documentation/lockedcameracapture/creating-a-camera-experience-for-the-lock-screen) | Undated | Read in part |
| J59 | [Apple: Camera Control](https://developer.apple.com/documentation/avfoundation/enhancing-your-app-experience-with-the-camera-control) | Undated | Read in part |
| J60 | [Apple: automatic audio session configuration](https://developer.apple.com/documentation/avfoundation/avcapturesession/automaticallyconfiguresapplicationaudiosession) | Undated | Read |
| J61 | [Forum: ShazamKit with camera session](https://developer.apple.com/forums/thread/684445) | Date not seen | Snippet; thread match not confirmed |
