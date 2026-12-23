# Phone context app, demand: people reuse promises and names, not a record of the day

- **Date:** 2026-12-22
- **Type:** research notes for an idea evaluation
- **Status:** draft
- **Method:** desk research, 25 searches (the limit). No interviews, no product tests

**How to read the sources.** "Read" means the page was opened, usually through a tool that summarises it. "Raw" means I read the text itself. "Snippet" means I saw only a search summary, so treat it as a lead. Opinions and estimates are labelled.

## Summary

- **Verdict (opinion): nobody was shown to need the all-day version enough.** Confidence about 70%. The need for a small part of it, remembering spoken promises, looks real.
- **What people reuse:** reminders of things they said they would do, who they met, and short summaries. **What they ignore or complain about:** transcripts, "insights" about themselves, chat assistants, and to-dos picked up from the TV.
- **No company retention figures were found** for Limitless, Bee, Omi, Plaud, Rewind, Thine or Looki.
- **The best study is encouraging but short.** Ten older adults used an always-on memory aid for 10 days with no decline in use. They were paid, and they switched it off in the situations that mattered most [N01].
- **The idea as described is already on sale.** Thine records all day on an iPhone, free. For US$14.99 a month it lets ChatGPT and Claude read the notes [N02, N03].
- **Best first user (opinion):** self-employed consultants and founders who already use ChatGPT or Claude daily and have many unplanned, in-person work conversations.
- **One narrow job:** each evening, show the promises made today, by me and to me, for a one-minute check.
- **All-day capture may not be needed.** A 60-second spoken recap each evening is the rival to beat, and it needs no recording of other people.

## 0. What this repo already ruled out

From `DISCARDED-IDEAS.md`:

| Earlier idea | Outcome | Reason recorded |
|---|---|---|
| Conversation and lifelog capture | Not pursued | Crowded: Plaud, Amazon with Bee, Meta with Limitless |
| Ambient, proactive AI with memory and personal context | Not pursued | Memory and personal context "belong to platforms" |
| General-purpose consumer AI device | Judged not viable | Humane and Rabbit failed; pendants were absorbed |
| Consent-aware capture for client-facing professionals | Downgraded | Plaud is moving there; state consent laws |
| Physician note-taking | Downgraded | Microsoft and Epic lead; record systems have built-in scribes |
| Friend and Limitless pendants | Not pursued | Poor pickup, surveillance backlash, absorbed by a platform |

**What is different here:** no hardware, only useful facts kept, and the user's own AI as the outlet. Those answer the hardware objection. They do not answer the crowding or platform objections. My suggested first user also overlaps the downgraded "client-facing professionals" idea.

## 1. What people actually use

### The strongest evidence: a 10-day field study

MIT researchers gave 10 adults aged 60 to 86 a headset and phone app that listened all day [N01, raw].

| Finding | Figure |
|---|---|
| Speech captured | 144 hours, about 1.4 hours per person per day (my arithmetic) |
| Questions asked of the memory | 235, or about 2.4 per person per day (my arithmetic) |
| Reminders delivered | 229, or about 2.3 per person per day (my arithmetic) |
| Top topic for questions | Tasks and chores 26%; names and relationships 17% |
| Top topic for reminders | Tasks and chores 48%; appointments 24% |
| Rated helpful by users | 96% of rated answers, 92% of rated reminders |
| Correct in a separate accuracy test | 72% of the answers it gave |
| Change in use over 10 days | No steady decline |

**Why it does not prove demand:**

- Participants got US$150 to finish and US$50 more for rating outputs.
- Eight of 10 were men, all were volunteers, and 10 days is short.
- **They skipped it where stakes were highest**, such as legal or sensitive talks, because recording was risky or awkward.
- People rated answers helpful more often than a separate test found them correct. The authors say users may approve answers they cannot check.
- Participants said recording everything was overwhelming. They wanted to choose what was kept.

**A survey of 100 people over 60 in the same paper** ranked planning and appointments first, then tasks and social commitments. Help in the middle of a conversation came last.

### User and reviewer reports

| Product | What they returned to | What they ignored or disliked | Kept using it? |
|---|---|---|---|
| **Bee** (Engadget, December 2026) [N04] | Themes across conversations, some to-dos | Stopped using the chat assistant. Fact cards were repetitive and often wrong. TV was treated as conversation | 7.2 out of 10; long-term use not stated |
| **Bee** (TechCrunch, May 2026) [N05] | Business-call summary | Messy transcripts | Sees work value; would not want it in personal life |
| **Bee** (BBC, via a republisher, December 2026) [N06] | Nothing reported | Recorded a therapy session; people nearby were uncomfortable | Deleted everything after a few weeks |
| **Bee and Omi** (NBC, March 2026) [N07] | Conversation summaries | Asking them questions was no faster than a phone chatbot | Too rarely useful to justify asking for consent |
| **Limitless and Omi** (developer blog, August 2025) [N08] | Wanted a running to-do list | Limitless had none and picked up TV. Omi's completed to-dos came back | Stopped Limitless within days; expected to drop Omi |
| **Omi** (conference user, 2026) [N09] | Forgotten remarks, found later | Dropouts; not knowing who spoke or where | Would probably not buy again |
| **Omi** (nine-month owner) [N10, snippet] | Not stated | Quit several times out of frustration | Still wears it most days |
| **Fieldy** (reviewer with ADHD) [N11] | Reminders, to-dos, day highlights | Took on other people's tasks and podcast content | Wanted to wear it daily after one week. Given a free subscription |
| **Looki** camera (30 days, July 2026) [N12] | Weather and school alerts, cartoons for family | Unwanted advice after a private money talk; dull on desk days | Weekends and outings only. Device was a gift |

**App store and review sites:**

- **Bee, Trustpilot:** 34 reviews, average 2.4. Most complaints are about dead devices and silent support, not lack of need. A few long-term users praise summaries, tasks and searchable memory [N13].
- **Omi, Trustpilot:** 74 reviews, score 3.7. One reviewer called it useless after the first week. Many reviews share one date, which suggests they were requested (my inference) [N14].
- **Thine, App Store:** about 225 US ratings since July 2026, average 4.6. Users mention meeting notes, reminders, ADHD, sales follow-up and connecting it to an AI agent. One could not delete notes; another disliked features moving behind a paywall [N02, N15].

### Older lifelogging

- **SenseCam:** in a trial of 51 people with mild Alzheimer's, reviewing camera images eased depressive symptoms compared with a diary. The gains were gone at six months, and pen-and-paper training did as well [N16].
- **The main academic critique (2010):** design for specific memory needs, not total capture [N17, snippet]. I could not open the full paper, so I do not cite its usage findings.
- **Narrative Clip:** no study of how often owners looked at their photos was found. One paper puts the volume at about 1,200 photos a day [N18, snippet].

### Retention and abandonment

| Measure | Finding |
|---|---|
| Retention for any all-day capture product | **Not found** |
| Plaud | Over 2 million devices; nearly 50% of device users upgrade to a paid plan; over US$100M a year. Company claims, with no retention figure [N19]. It is mainly a press-to-record meeting tool, not all-day capture |
| Limitless | Over 20,000 pendants sold, by company claim [N20]. Bought by Meta and withdrawn from sale |
| Friend | About 5,000 users, of whom a couple of hundred own the pendant. The founder says many have worn it over a year [N21] |
| AI apps in general | After 12 months, 21.1% of annual and 6.1% of monthly subscriptions remain. Non-AI apps keep about 30.7% and 9.5% [N22] |

**Reasons for stopping, most common first (my reading of a small, uneven sample):** device or sync failure, noise from irrelevant speech, no clear job, the burden of asking others, and discomfort about what was stored. A phone app fixes only the first, and only partly.

## 2. Does real-world context make an AI assistant better?

**Not shown.** No study was found that compared an assistant with chat history, calendar and email against the same assistant plus all-day real-world context. That is the central claim of this idea.

| Evidence | What it shows | Why it falls short |
|---|---|---|
| Memoro lab study, 20 people [N23] | Memory help raised confidence; 16 of 20 preferred some version of it to none | One hour in a lab, using supplied fictional material |
| Memoro 2 field study [N01] | People asked about their own days, mostly at night | No comparison with calendar or notes |
| VisionClaw glasses agent [N24] | 13–37% faster on lab tasks | The gain came from seeing and acting. Looking up stored memory was 3% of tool actions in daily use by its four creators |
| Lifelog question-answering datasets [N25, snippet] | Systems can answer questions from lifelogs | No test against ordinary context found |

**Opinion:** real-world context probably helps with one class of question, "what did we say?", when nothing was written down. It is unlikely to improve most requests to ChatGPT or Claude.

## 3. First users compared

Sizes are US figures. **Frequency, workaround and comfort are my opinions unless a source is cited.** No survey of comfort with recording others was found for any group.

| Group | Size | How often needed | Workaround today | Who pays, and price anchor | Comfort recording others |
|---|---|---|---|---|---|
| **Consultants** | 1,077,100 jobs; 14% self-employed, about 151,000 [N26] | Several times a week | Notebook, calendar, meeting apps | Self or firm; Granola US$14 a month [N27] | Medium: clients expect notes, but confidentiality applies |
| **Founders** | No reliable count found | Daily for some | Same, plus an assistant | Self; same anchors | Medium |
| **Field salespeople** | 1,571,400 wholesale and manufacturing reps [N28] | Daily | Typing visits into the sales system: 65% of teams that answered say 5 or more hours a week [N29, vendor survey] | Employer; quote-only tools | Low to medium: employer and customer must agree |
| **People with ADHD** | 15.5M adults diagnosed [N30] | Daily | Alarms, lists, partner, voice notes | Self; Plaud US$179 plus US$99.99 a year; Legend US$499 a year [N31, N32] | Medium at home, low at work |
| **Memory difficulty** | Size not researched | Daily | Paper, family | Self or family | Low: stigma, and skipped in sensitive settings [N01] |
| **Family carers** | 63M [N33, snippet] | Around appointments | Notebook, group chat | Self; no paid anchor found | Low: medical privacy |
| **Clinicians** | 862,800 physician jobs [N34] | Constant | Built-in scribes | Employer | Very low outside approved tools |
| **Journalists** | 47,100 jobs, shrinking [N35] | Per interview | Recorder, Otter | Self or employer; Otter from US$8.33 a month [N03] | High for interviews, low for everything else |
| **Students** | About 18.6M, fall 2021 [N36] | Per lecture | Slides, recordings | Self; low budget | Medium; school rules |
| **Frequent travellers** | Not found | Occasional | Photos, email, maps | Self; no anchor found | Low need to record at all |
| **Developers using AI agents** | 1,717,800 software developers; share using agents not found [N37] | Daily, but mostly on screen | Notes files, screen capture | Self; screenpipe about US$17–25 a month, sources conflict [N38, snippet] | Medium |

**What the comparison suggests (opinion):**

- **ADHD has the strongest felt need** and the largest number. It is also the riskiest retention bet: another inbox to review can become another abandoned tool. Test it as a sub-group.
- **Developers are the easiest to reach**, but their useful context is on a screen, not in the room.
- **Field sales has the clearest payer.** It becomes a sales-system product, which this repo has already downgraded.
- **Consultants and founders** combine money, need and an existing AI habit. The self-employed can also buy without approval.

## 4. The ten most useful facts, ranked

Value and difficulty are my judgement, informed by sections 1 and 3.

| # | Fact | Value | Hard to get another way? | Is all-day capture needed? |
|---|---|---|---|---|
| 1 | **Promises I made aloud** | Very high | Yes, if nobody wrote it down | **Partly.** It helps when the talk was unplanned; an evening recap may do |
| 2 | **Promises made to me** | Very high | Yes | Partly, as above |
| 3 | **Dates, amounts and decisions agreed in person** | High | Medium: often confirmed by email | No. Tap to record |
| 4 | **Who I met and what we discussed** | High | Medium: calendars miss chance meetings | Partly |
| 5 | **Instructions from a doctor, teacher or adviser** | High but rare | Medium: often on paper or a portal | No. Tap, with permission |
| 6 | **Ideas and reminders I say to myself** | Medium to high | No: any voice note | No. One button |
| 7 | **Open items from last time, before I meet someone again** | Medium to high | Medium | No. Built from facts 1–4 |
| 8 | **Personal details others mention**, such as a child's name | Medium | Yes | Partly, but the most sensitive to store |
| 9 | **Where I was and for how long**, for billing or mileage | Medium | No: phones and mileage apps do it | Yes, but location only, no sound |
| 10 | **Photos linked to a place and purpose**, such as a receipt or whiteboard | Medium | No: the photo already exists | No. The photo is the trigger |

**Not on the list:** full transcripts, mood or "life insight" reports, background sound, and movement.

**What this means:** only facts 1, 2, 4 and 8 gain from all-day listening. They gain because the moment was unplanned. A calendar event, arrival at a place, or one tap covers most of the rest.

## 5. Price anchors and arithmetic

| Product | Price | Source |
|---|---|---|
| Thine | Recording free; US$14.99 a month or US$119.99 a year for AI features and the ChatGPT/Claude connection | [N03] |
| Granola | Free for 30 days of history; US$14 a user a month | [N27] |
| Bee | US$74.99 device; US$11.99 a month or US$99.99 a year | [N03] |
| Omi | US$129 device; US$29.99 a month | [N39] |
| Plaud NotePin S | US$179 device; US$99.99 or US$239.99 a year | [N31] |
| Legend | US$499, then US$499 a year | [N32, snippet] |

**Realistic anchor: US$10–15 a month, or US$100–120 a year.** The capture itself is worth close to US$0, because Thine gives it away.

**Subscribers needed.** Sales before app store fees, tax and AI costs. A store fee of 15–30% would raise every number.

| Plan and 12-month retention | Paying for US$1M a year | New payers a year to stand still | Paying for US$10M a year | New payers a year to stand still |
|---|---|---|---|---|
| US$120 a year, 21.1% kept (AI average) | 8,333 | 6,575 | 83,333 | 65,750 |
| US$120 a year, 30.7% kept (best AI group) | 8,333 | 5,775 | 83,333 | 57,750 |
| US$14.99 a month, 6.1% kept (AI average) | 5,559 | about 13,900 | 55,593 | about 138,700 |
| US$30 a month, 70% kept (**my assumption**, professional tool) | 2,778 | 833 | 27,778 | 8,333 |

- The monthly row assumes even churn of about 21% a month. Real churn is heavier early on.
- **Downloads:** if 3% of downloads pay (my assumption), the first row needs about 219,000 downloads a year for US$1M and 2.2 million for US$10M.
- **Self-employed consultants alone:** US$1M at US$120 a year needs 5.5% of them. US$10M needs 55%, which is not realistic. This first user can prove the job but cannot carry a large company.

## 6. Best first user, first job and test

**First user:** a self-employed consultant or founder who

- has at least five in-person work conversations a week that are not on a calendar,
- uses ChatGPT or Claude most days, and
- can name a promise they dropped in the past month.

**First job:** "Before I finish work, show me what I promised and what I was promised today. Let me fix it in a minute, then let my AI use it."

### Four-week test, no app to build

Recruit 20 people, including at least six who say they have ADHD. Use an existing capture app for the listening and prepare the evening list by hand, with written permission to read their notes. **Participants must tell people they are recording, and must not record medical, legal, therapy or client-confidential talks.**

| Week | What happens | What it tests |
|---|---|---|
| 1 | A 60-second spoken recap each evening. No recording of others | The cheap rival |
| 2–3 | All-day capture, then the evening list. Reminders in week 2 only | Whether capture finds more |
| 4 | Both available, no messages from us. Charge US$15 for the next month at the start of the week | Unprompted use and payment |

| Measure | Continue | Stop |
|---|---|---|
| Open the list unprompted on 4 or more working days in week 4 | 10 or more of 20 | 5 or fewer |
| Pay US$15 for the next month | 8 or more of 20 | 3 or fewer |
| Useful promises per week that **only** all-day capture found, and that were acted on | 2 or more for the typical person | Under 1 |
| Choose all-day capture over the recap in week 4 | 12 or more of 20 | 7 or fewer |
| Days capture was left on, weeks 2–3 | 7 or more of 10 working days | 4 or fewer |

- Anything in between is unclear, not a pass.
- **If people use the list but prefer the recap, drop all-day capture.** The product is then a voice note with a good evening list.
- **Twenty people give a rough answer only.** Eight paying out of 20 is consistent with a true rate anywhere from 22% to 61%.
- Contact payers again after 30 and 60 days. Four weeks cannot show retention.

### Interview guide: ask about the past first

Do not mention the idea until question 9.

1. Walk me through yesterday. Which conversations mattered, and which were not on your calendar?
2. When did you last forget something you had said you would do? What happened next?
3. What did it cost you: money, time, or a relationship?
4. How did you find out? Could you have found it in email, texts or your calendar?
5. When did you last need to know what someone had said in person? What did you do?
6. Show me where you keep these things now. When did you last open it?
7. Which note, recorder or memory apps have you paid for? Which did you stop using, and why?
8. When did you last record a conversation? Whom did you tell, and how did they react?
9. *Now describe the idea in one sentence.* What would you have used it for in the past week?
10. When in the past week would you have turned it off?
11. Would you pay US$15 today to start on Monday?

**Strong signal:** a recent, costly example that was in no other system. **Weak signal:** "that would be handy".

## 7. Ranking and verdict

| Rank | First user | Score out of 10 (opinion) | Why |
|---|---|---|---|
| 1 | Self-employed consultants and founders | 6 | Pay for tools, use AI daily, feel dropped promises |
| 2 | Adults with ADHD | 5.5 | Strongest need; uncertain retention; many rivals aim here |
| 3 | Field salespeople | 5 | Clear payer; crowded, and consent is hard |
| 4 | Developers using AI agents | 4.5 | Easy to reach; context is mostly on screen |
| 5 | Memory difficulty | 4 | Real use in one study; stigma and care duties |
| 6 | Family carers | 3.5 | Large group; need is tied to appointments |
| 7 | Students | 3 | Lecture tools exist; low budgets |
| 8 | Journalists | 2.5 | Tiny group; press-to-record is enough |
| 9 | Frequent travellers | 2 | Photos and maps cover it |
| 10 | Clinicians | 1 | Served by scribes; strict rules |

**Verdict (opinion):**

| Version | View | Confidence |
|---|---|---|
| All-day capture as a general product | **Do not build.** Free rivals exist, no retention proof, and people turn it off when it matters | About 70% |
| Evening promise list, trigger or recap first | **Worth the four-week test** | About 60% that testing is worthwhile; about 20% that it passes |
| Reaching US$10M a year from this first user | Unlikely | About 85% |

**Main reason it may fail:** useful moments are rare, about two questions a day in the best study, while the cost of listening to everyone is constant.

**What would change my mind:** 60-day retention above 40% from any all-day app, or test users choosing all-day capture over the evening recap.

## Evidence

All sources checked 2026-12-22.

| ID | Claim | Source | Source date | How seen and limits |
|---|---|---|---|---|
| N01 | Field study of 10 older adults; survey of 100 | [Always-On, But Worth It?](https://arxiv.org/abs/2611.41402) | 2026-11-30, revised 2026-12-11 | Raw. Small, paid, short; ratings are self-reported |
| N02 | Thine background capture; App Store release date, rating and count | [Thine](https://www.thine.com/); [store data](https://itunes.apple.com/search?term=thine+ai&entity=software&country=us&limit=5) | Undated; app released 2026-07-05 | Read. The website and store differ slightly on ratings |
| N03 | Thine price and ChatGPT/Claude connection on the paid plan; Bee, Otter and Granola prices | [Memory apps](https://www.thine.com/blog/best-ai-memory-apps); [in-person note takers](https://www.thine.com/blog/best-ai-note-takers-in-person-meetings) | 2026-12-17; December 2026 | Read. Rival prices come from Thine. Its homepage also shows US$9.99 a month on yearly billing |
| N04 | Bee Eclipse review | [Engadget](https://engadget.com/2340613/bee-eclipse-review-ai-note-taker-with-room-to-improve/) | 2026-12-09 | Read |
| N05 | Bee trial, about a week | [TechCrunch](https://techcrunch.com/2026/05/24/i-tried-amazons-bee-wearable-and-am-both-intrigued-and-slightly-creeped-out/) | 2026-05-24 | Read |
| N06 | BBC journalist deleted Bee data | [The Outpost](https://theoutpost.ai/news-story/a-journalist-wore-amazon-s-always-listening-wristband-for-weeks-it-learned-his-salary-36081/) | 2026-12-19; BBC 2026-12-17 | Read. Second-hand; BBC original not opened |
| N07 | Four devices worn at once | [NBC News](https://www.nbcnews.com/tech/tech-news/wore-bunch-ai-devices-was-probably-overkill-rcna263705) | 2026-03-16 | Read. A few days' use |
| N08 | Limitless dropped within days; Omi faults | [Mike Cann](https://mikecann.blog/posts/i-tried-the-limitless-ai-and-omi-ai-so-you-dont-have-to) | 2025-08-19 | Read. One person |
| N09 | Omi at a conference | [Good Code](https://goodcode.us/blog/i-wore-an-ai-wearable-to-a-conference-here-s-what-actually-happened) | 2026-04-13 | Read. One person |
| N10 | Nine-month Omi owner | Quoted in a search result; the exact page was not identified | Unknown | Snippet. Weak |
| N11 | Fieldy review by a person with ADHD | [Product Hunt forum](https://www.producthunt.com/p/fieldy-ai/fieldy-hands-on-review-can-this-ai-wearable-help-my-adhd-brain-remember-tasks-and-save-my-marriage) | About 2025 | Read. Free subscription given |
| N12 | Looki after 30 days | [Dapper and Groomed](https://www.dapperandgroomed.com/blog/looki-l1-ai-device-review) | 2026-07-11 | Read. Free device; affiliate links |
| N13 | Bee reviews | [Trustpilot](https://www.trustpilot.com/review/www.bee.computer) | To 2026-12-21 | Read, 21 of 34 visible. Self-selected |
| N14 | Omi reviews | [Trustpilot](https://www.trustpilot.com/review/omi.me) | To 2026-12-22 | Read, 22 of 74 visible. Self-selected |
| N15 | Thine user reviews | [App Store](https://apps.apple.com/us/app/thine-ai/id6757556695?see-all=reviews&platform=iphone) | September–December 2026 | Read. Ten reviews |
| N16 | SenseCam trial, 51 people | [International Psychogeriatrics](https://cambridge.org/core/journals/international-psychogeriatrics/article/it-is-not-only-memory-effects-of-sensecam-on-improving-wellbeing-in-patients-with-mild-alzheimer-disease/9331B9F67DE921F0D4027A85BFE30A73) | Date not captured | Read, web page only. Measured wellbeing, not daily usefulness |
| N17 | Critique of total capture | [Microsoft Research](https://www.microsoft.com/en-us/research/?p=647886) | May 2010 | Opening read; the argument is from a snippet |
| N18 | About 1,200 photos a day | [Manchester paper](https://pure.manchester.ac.uk/ws/portalfiles/portal/48504626/Paper_WS_WAHM_16_Camera_ready.pdf) | About 2016 | Snippet |
| N19 | Plaud devices, upgrades and revenue | [TechCrunch](https://techcrunch.com/2026/06/16/plaud-says-its-software-business-topped-100m-in-arr-after-shipping-over-2m-ai-notetakers/) | 2026-06-16 | Read. Company claims |
| N20 | Limitless sold over 20,000 units | [36Kr](https://eu.36kr.com/en/p/3586631314996100) | About December 2025 | Read. Repeats a company claim |
| N21 | Friend users and owners | [TechCrunch](https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/) | 2026-12-22 | Read. Founder claims |
| N22 | AI app retention | [RevenueCat](https://www.revenuecat.com/blog/growth/ai-app-retention-study.md) | 2026-08-18 | Read. Apps on its platform; counts subscriptions, not people |
| N23 | Memoro lab study | [Memoro](https://ar5iv.labs.arxiv.org/html/2403.02135) | March 2024 | Read. Young, local sample |
| N24 | VisionClaw results | [arXiv](https://arxiv.org/html/2604.03486) | April 2026 | Read. Daily users were the authors |
| N25 | Lifelog question datasets | [OpenLifelogQA](https://arxiv.org/html/2508.03583) | August 2025 | Snippet |
| N26 | Consultant jobs and self-employed share | [US Bureau of Labor Statistics (BLS)](https://www.bls.gov/ooh/business-and-financial/management-analysts.htm) | 2025 data | Read. Covers "management analysts" only |
| N27 | Granola price and AI connections | [Granola](https://www.granola.ai/pricing) | Undated | Read |
| N28 | Sales rep jobs | [BLS](https://www.bls.gov/ooh/sales/wholesale-and-manufacturing-sales-representatives.htm) | 2025 data | Read. Not all are field reps |
| N29 | Hours on sales-system entry | [SPOTIO](https://spotio.com/blog/state-of-field-sales-2026/) | 2026-03-06 | Read. Vendor survey, 213 answers; its own figures conflict. A trade article puts it nearer 2–4 hours (snippet) |
| N30 | Adults with ADHD | [CDC](https://www.cdc.gov/mmwr/volumes/73/wr/mm7340a1.htm) | 2024-10-10 | Read. Self-reported diagnosis, 2023 survey |
| N31 | Plaud NotePin S price | [Psychreg](https://www.psychreg.org/plaud-notepin-s-review-2026-wearable-ai-note-taker-adhd/) | Updated 2026-10-29 | Read. Possible referral links |
| N32 | Legend price | [Dirty Static](https://dirtystatic.com/articles/legend-pendant-adhd-memory-review/) | 2026 | Snippet |
| N33 | 63 million family carers | [AARP](https://www.aarp.org/press/releases/2025-07-24-new-report-reveals-crisis-point-for-americas-63-million-family-caregivers) | 2025-07-24 | Snippet; page blocked |
| N34 | Physician jobs | [BLS](https://www.bls.gov/ooh/healthcare/physicians-and-surgeons.htm) | 2025 data | Read |
| N35 | Journalist jobs | [BLS](https://www.bls.gov/ooh/media-and-communication/reporters-correspondents-and-broadcast-news-analysts.htm) | 2025 data | Read |
| N36 | College students | [NCES](https://nces.ed.gov/fastfacts/display.asp?id=98) | Fall 2021 | Read. Old |
| N37 | Software developer jobs | [BLS](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm) | 2025 data | Read |
| N38 | screenpipe price | [Inite](https://inite.ai/en/atlas/screenpipe.com); [Shlexball](https://shlexball.com/blog/screenpipe-review.html) | November 2026; 2026 | Snippets that conflict |
| N39 | Omi price | [Thine comparison](https://www.thine.com/blog/ai-wearable-vs-app) | December 2026 | Read. From a rival |

## Gaps

- **Retention:** no figures for any all-day capture product. This is the most important missing number.
- **Benefit to the AI:** no test against chat history, calendar and email.
- **Reddit and Hacker News threads** did not surface, so user reports lean on reviewers and review sites.
- **Rewind and Microsoft Recall:** no usage or abandonment data found.
- **Comfort with being recorded:** no poll found.
- **Sizes not found:** founders, frequent travellers, and developers who feed context to agents. Memory difficulty was not researched.
- **ChatGPT's own plans:** a similar history feature for Mac computers was reported in August 2026 ([Windows Central](https://www.windowscentral.com/artificial-intelligence/openai-chatgpt/chatgpt-computer-history-recall-hated-windows-11), headline only read). Its current status is unclear.
- **Consent law** was not researched here. Announced recording is assumed throughout.
