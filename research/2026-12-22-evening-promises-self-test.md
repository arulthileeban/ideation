# Evening promises list — two-week self-test

- **Date:** 2026-12-22 (written; not started)
- **Idea record:** [Vetted idea 3](../VETTED-IDEAS.md#3-evening-promises-list)

## Hypothesis

Facts from a 60–90 second evening recap make an AI's answers better than a ten-minute typed "About me" page does, and people will keep doing the recap for two weeks.

## Test

- **Participants:** five people. Arul, Krizhan and Shan if they agree, plus two others who use an AI most days.
- **Length:** 14 days, then one scoring session.
- **Effort per person (estimate):** 20 minutes to set up, 2–4 minutes a day, about an hour to score.
- **Cost limit:** US$0 beyond AI subscriptions people already have.
- **Suggested start:** Monday 2027-01-04. Holiday weeks are not normal weeks.
- **Coordinator:** one person who makes the answers and hides which is which.

### Ground rules

- **No recording of other people.** The recap is your own voice, alone.
- Use initials for other people. Leave out health, legal, client-confidential and children's details.
- **Keep recaps, facts and answers out of this repo.** Only totals go in the results below.
- Use an AI account whose data settings you are happy with, and **turn off its memory and past-chat features**. Otherwise the comparison is spoiled.
- Anyone can stop or delete their notes at any time.

### Day 0: set up

1. Write an "About me" page for your AI. Stop at ten minutes and do not change it during the test.
2. Create one private note called "Facts" and one called "Questions".
3. Set a daily reminder for the evening.

### Days 1–14

**During the day:** write down three real questions you would ask an AI, when they come up. Do this before the evening recap.

**In the evening:** dictate for 60–90 seconds:

1. What did I promise anyone today?
2. What did anyone promise me?
3. What did I decide or agree, including dates and amounts?
4. Who did I meet, and what matters for next time?
5. What changed from before?

**Then:** start a new AI chat, paste the text with the prompt below, and mark each fact **keep**, **fix**, **wrong** or **not useful**. Copy kept and fixed facts into "Facts" with the date.

```text
Below is my spoken recap of today. List at most seven facts worth remembering.

For each fact give:
- type: promise by me, promise to me, decision, person, or change
- the fact in one short sentence
- who it is about
- due date, if I said one
- the exact words of mine it came from
- when it stops being useful

Rules:
- Use only what I said. Do not guess names, dates or amounts.
- If I corrected myself, keep only the final version.
- If something is unclear, mark it "unsure".
- If nothing is worth keeping, say "none".

Recap:
[paste here]
```

**Daily log, one line:** recap done (yes or no), facts suggested, kept, fixed, wrong, not useful, minutes spent.

### Day 15: compare the answers

1. Each person picks **30** of their questions **without looking at their facts**.
2. The coordinator answers each question three ways, in new chats with the same model:
   - **A:** the question only
   - **B:** the question and the typed page
   - **C:** the question, the typed page, and the facts saved **before** that question was asked
3. The coordinator removes the labels and shuffles the order.
4. The person picks the best answer, or a tie, for **B against C** and for **A against C**. They also mark any answer that is wrong or uncomfortable.

```text
Answer my question. Use the background only if it helps, and do not mention it otherwise.

Background:
[nothing, or the typed page, or the typed page plus facts]

Question:
[paste here]
```

**Privacy note:** the coordinator sees people's notes. Anyone who prefers can make their own answers and have the coordinator only shuffle them.

## Metric and thresholds

- **Main measure:** share of B-against-C pairs won by C, leaving out ties, across everyone's 30 questions.

| Measure | Supported if | Contradicted if |
|---|---|---|
| **Captured facts beat the typed page** | 60% or more | Under 52% |
| **Recaps done** | 11 or more of 14 days, for the typical person | Fewer than 8 |
| Suggested facts that were wrong | 10% or fewer | More than 20% |
| Would be upset to lose it | 3 or more of 5 | 1 or fewer |

- **Supported if:** all four reach the "supported" column.
- **Contradicted if:** either of the two measures in bold falls in the "contradicted" column.
- **Otherwise:** inconclusive.

Also report the share of ties. If most pairs tie, the facts rarely matter, even if C wins the rest.

**Limits:** five friendly people give a direction, not proof. With 150 pairs the margin is about ±8 points at best, and ties make it wider.

### Day 15 questions

1. Did the list catch a promise you would have forgotten? Which one?
2. What important thing did the recap miss, and would listening have caught it?
3. On which days did you skip it, and why?
4. Would you be upset to lose it? Would you pay US$12 a month from today?

## Results and evidence

- **Outcome:** not run

| Observation / limitations | Evidence link | Date |
| --- | --- | --- |
| | | |

## Next action

- **Supported:** repeat with 15–20 people who do not know us, and ask for payment.
- **Contradicted:** drop the idea, or propose parking it in [DECISIONS.md](../DECISIONS.md).
- **Inconclusive:** change one thing and repeat once.
- **Question 2 shows many missed promises:** consider tap-to-record for conversations where everyone agrees. Do not go back to all-day listening on this evidence alone.
