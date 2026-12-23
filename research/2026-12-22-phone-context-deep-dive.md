# Phone context for your AI: all-day listening is already sold, and nobody has shown it makes AI answers better

- **Space:** none yet. Outside both active spaces under [D-002](../DECISIONS.md)
- **Date:** 2026-12-22
- **Type:** idea evaluation
- **Status:** draft

**Desk research only: no user interviews, prototype or product tests. Estimates and opinions are labelled. The legal findings are research, not legal advice.**

## Summary

- **Recommendation (opinion): stop the all-day listening version.** TwinMind and Mikii already sell almost exactly this for US$8–12 a month [R01, R02].
- **The central promise is unproven.** No study was found showing that all-day real-world context improves an AI's answers beyond chat history, calendar and email [R03].
- **"Only useful data" is the right problem, and it is unsolved.** In one benchmark, every memory system tested scored below 62% for saving accurate facts [R04].
- **The strongest smaller version is an evening list of promises:** what you said you would do, and what others said they would do for you.
- **Test it on ourselves first.** Two weeks will show whether captured facts beat a ten-minute typed "About me" page. If they do not, drop the idea.

## Question

Can a phone replace AI pendants and wearable cameras: gather context in the background all day, keep only what is useful, and pass it to the person's own AI?

## Findings

### 1. What can a phone gather?

| Signal | All day in the background? | Records other people? |
|---|---|---|
| **Sound** | Yes, with a visible indicator; calls interrupt it | **Yes** |
| **Places, movement, calendar** | Yes, with permission | No |
| **Photos the user takes** | Yes, after they are taken | Sometimes |
| **Video** | **No on iPhone.** Android allows it in limited ways, but a pocket sees nothing | Yes |

Source: [R05]. **So a phone cannot replace a camera pendant.** It can replace an audio one.

### 2. Who already does it?

| Product | What it does | Price |
|---|---|---|
| **TwinMind** | Transcribes all day from the phone, deletes audio by default, connects to ChatGPT and Claude. Uses outside companies to transcribe [R01] | US$11.99 a month, billed yearly |
| **Mikii** | Always-on iPhone capture, deletes audio, connects to ChatGPT and Claude [R02] | US$8 a month |
| **Thine** | All-day iPhone recording; connecting your AI is paid [R03] | Free; paid from US$14.99 a month |
| **Omi** | Works from the phone microphone; links to ChatGPT and Claude [R05] | Not re-checked |
| **Apple Siri Recap** | Notes from daily conversations on the newest Apple Watches; no audio saved [R06] | Built in |

**Apple is the largest threat, and also a warning.** It held Siri Recap back from the December release, citing customer and community feedback. New Hampshire's Department of Justice is reviewing the feature because it may capture people without their consent [R06].

### 3. What do people actually use?

The best evidence is an MIT study: 10 adults aged 60 to 86 used an always-on audio assistant for 10 days [R07].

- **It was useful when used.** Participants rated 96% of recalls helpful, and used them as an end-of-day review.
- **They left it off when it mattered most.** High-stakes and sensitive conversations were skipped because recording felt risky or awkward.
- **It is weak proof of demand.** The group was small, older and paid.

**Most valuable facts (opinion):** promises I made, promises made to me, agreed dates and amounts, and who I met. Only about four of the ten facts ranked in the notes gain from all-day listening [R03].

### 4. Can the filter be trusted?

**Not yet.**

- **Accuracy:** every system in the HaluMem benchmark scored below 62%. In its longer version, 26–46% of everything saved was judged correct. That was clean generated text, not real speech [R04].
- **Mix-ups:** a reviewer of Amazon's Bee found wrong names, words credited to the wrong people, and TV saved as conversation [R05].
- **More facts can hurt.** Two studies found that memory can make AI answers worse when used in the wrong context [R05].

**This is the one opening for a small team (opinion):** a filter that is measurably more accurate. No published accuracy figure was found for promises picked out of everyday speech.

### 5. Is all-day listening needed?

**Probably not (70% confidence, opinion).**

| Design | Catches | Cost to the user |
|---|---|---|
| All-day sound | Most, including noise | Consent, battery and mistakes |
| Only my voice | My promises, not theirs | Still legally unsettled |
| Tap to record | Important conversations I notice in time | Must remember to tap |
| **Quiet signals plus a 60–90 second evening recap** | Most promises I remember | One minute a day |

The last design can say honestly: **"It never listens unless you tap."**

### 6. Do the numbers work?

- At US$120 a year, US$1M needs about **8,300** paying users, and US$10M about **83,000** (arithmetic).
- **Keeping them is the problem.** AI apps in general keep 6.1% of monthly subscriptions and 21.1% of annual ones after a year [R08].
- **First users (opinion):** self-employed consultants and founders who use ChatGPT or Claude daily. Adults with ADHD are a close second.

### 7. Would security be a selling point?

**Partly (opinion).** A store of life facts is a serious target, and overheard speech could plant false facts or instructions for an AI that can act. But "works with any AI" is already common, and privacy ends once the chosen AI reads the data. A permission gate that controls what each AI may see fits a security team best. Demand for it was not tested.

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| R01. TwinMind: all-day background capture, audio deleted by default, outside transcription providers, connection to ChatGPT and Claude, US$11.99 a month | [Pricing](https://twinmind.com/pricing); [privacy policy](https://twinmind.com/privacy); [App Store](https://apps.apple.com/us/app/twinmind-ai-notes-memory/id6504585781) | 2026-11-25 to 2026-12-22 / 2026-12-22 | Vendor pages and store data, re-checked. 1,002 US ratings, average 4.7 |
| R02. Mikii: always-on iPhone capture, audio deleted, connection to ChatGPT and Claude, US$8 a month | [Mikii](https://mikii.ai/limitless-alternative) | 2026-12-13 / 2026-12-22 | Vendor page, re-checked |
| R03. No comparison found of AI with and without real-world context; ranking of facts; Thine; first users | [demand-and-usefulness.md](2026-12-22-phone-context-notes/demand-and-usefulness.md) §2–5 | 2026-12-22 / 2026-12-22 | Research notes. Rankings are **opinion**. Not finding a study does not prove none exists |
| R04. All systems below 62% accuracy for saved memories; 26–46% in the longer version | [HaluMem](https://arxiv.org/html/2511.03506v3) | 2025-11 / 2026-12-22 | Preprint on generated text. The 62% statement was re-checked; the 26–46% range comes from the research agent. The authors say accuracy on target memories was relatively good |
| R05. Phone signals, Omi, Bee review, harm from extra memory, design comparison | [capture-and-filter.md](2026-12-22-phone-context-notes/capture-and-filter.md) §1–6 | 2026-12-22 / 2026-12-22 | Platform documents, reviews and papers read by the research agent; not re-checked. Design ratings are **opinion** |
| R06. Siri Recap: no audio saved, summaries kept up to 7 days unless saved; postponed; New Hampshire review | [Apple](https://support.apple.com/148354); [MacRumors](https://www.macrumors.com/2026/12/08/apple-watch-siri-recap-live-rewind-privacy-review/); [iDrop News](https://www.idropnews.com/news/apple-pulls-siri-recap-live-rewind-watchos-27-3/272501/) | 2026-11-03; 2026-12-08; 2026-12-14 / 2026-12-22 | Pages re-checked. Apple did not link the delay to the state review |
| R07. MIT study: 10 people, 10 days, 144 hours, 96% of recalls rated helpful, sensitive situations skipped | [Always-On, But Worth It?](https://arxiv.org/abs/2611.41402) | 2026-11-30 / 2026-12-22 | Preprint; abstract re-checked. Self-reported ratings; paid volunteers |
| R08. AI apps keep 6.1% of monthly and 21.1% of annual subscriptions after a year | [RevenueCat](https://www.revenuecat.com/blog/growth/ai-app-retention-study.md) | 2026-08-18 / 2026-12-22 | Platform data, re-checked. Covers AI apps in general, not this category |
| R09. Rival count, platform plans and the permission-gate idea | [rivals-and-platforms.md](2026-12-22-phone-context-notes/rivals-and-platforms.md) | 2026-12-22 / 2026-12-22 | Research notes; mostly vendor pages |

## Implications

### Options

- **(a) Test the evening promises list on ourselves for two weeks (recommended).** Nothing to build.
- **(b) Work on the filter itself:** a measurably better way to pick out promises and drop noise, offered to apps that already capture. More technical and harder to copy, but the buyer is unproven.
- **(c) Stop here.**

### The test for (a)

1. Five people each write a ten-minute "About me" page for their AI.
2. For 14 days, each speaks a 60–90 second recap every evening. An AI pulls out at most seven facts, and the person approves them.
3. Each person logs three real questions a day.
4. Answer those questions with no context, with the typed page, and with the page plus captured facts. Hide which is which, and pick the best.

| Measure | Continue | Stop |
|---|---|---|
| Captured facts beat the typed page | 60% or more of decided pairs | Under 52% |
| Evening recaps done | 11 or more of 14 | Fewer than 8 |
| Proposed facts that are wrong | 10% or fewer | More than 20% |
| People who would be upset to lose it | 3 or more of 5 | 1 or fewer |

Anything in between is unclear, not a pass. We would be kinder to it than strangers, so a pass earns a test with 15–20 other people, not a build.

**No all-day recording in this test.** Add it later only if the recap works and people say it missed important things.

## Open questions

- Do captured facts beat a typed page at all?
- How many TwinMind, Mikii and Thine users are still active after three months?
- Would anyone pay for a better filter, rather than a complete app?
- Will Apple release Siri Recap widely and let Siri use it?
