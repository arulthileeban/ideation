# Job record app: do not listen to the whole visit. The moment worth owning is a price change the client signs before work starts

- **Space:** none yet. Outside both active spaces under [D-002](../DECISIONS.md)
- **Date:** 2026-12-22
- **Type:** idea evaluation
- **Status:** draft

**Desk research only: no contractor interviews, prototype or product tests. Estimates and opinions are labelled. The legal findings are research, not legal advice.**

## Summary

- **Recommendation (opinion): change it.** Drop background listening. If the idea continues, build around one moment: a client asks for something extra, and signs the price before work starts.
- **The original version is taken.** Handoff, Hardline and ServiceTitan each sell large parts of it [Q01, Q02, Q03].
- **An end-of-job record comes too late.** California requires home-improvement changes to be written and signed before that extra work begins [Q04].
- **The phone may mishear what matters.** On real meetings recorded with headsets, Apple's speech-to-text got about 21% of words wrong. A pocket on a noisy job should be worse [Q05].
- **The narrow version is safer and more useful, but easy to copy.** The estimated chance of it passing a paid test is about 25%.

## Question

Would tradespeople pay for an iPhone app that listens during a job, keeps only what matters, and produces a record of what was agreed, with photos and prices? Can Apple's on-device tools do it?

**Scope note:** this tests the tradesperson version only. The original idea, a phone that captures useful context for a person's own AI, was not researched in depth.

## Findings

### 1. Is the problem real?

**Probably, but the proof is thin.**

- 66% of subcontractors in a 2026 survey wrote off change-order income in the past year [Q06]. A software vendor ran the survey with Dodge, no sample size was shown, and it is not about home remodelers.
- **Forgetting may not be the main cause.** In one forum thread of 12 people, about five gave work away or struggled to ask for money, and about three forgot [Q07].
- No independent figure was found for what home remodelers lose.

### 2. Who already does it?

| Product | What it does | Price | What we did not find |
|---|---|---|---|
| **Handoff** | Records a client conversation and produces a scope, draft estimate, change-order notes and transcript [Q01] | US$239 a month, billed annually | Client signature, consent or audio rules for this feature |
| **Hardline** | Captures calls and site walks, and ties photos to what was said [Q02] | US$29–59 per user a month | Which plan includes site capture |
| **ServiceTitan Field Pro** | Starts on arrival, records in the background, writes a summary [Q03] | Quote only | Change orders; its purpose is coaching |
| **MrOddJobs** | Turns a voice note into a change order, then sends it to the office for pricing and signature [Q08] | Not found | Proof of customers |
| **Apple Notes** | Records, transcribes and summarises [Q07] | Free | Prices, approval, or photos linked to speech |

**What is left:** on-phone processing, deleted audio, linked photos and a signed change in one product. No product checked claims all of it. It looks like a feature rather than a company (opinion).

### 3. Can an iPhone do it?

| Part | Finding |
|---|---|
| **Listening with the phone locked** | Allowed. Phone calls interrupt it [Q05] |
| **Speech to text** | Works on the phone, but does not separate speakers [Q05] |
| **Writing the record** | Do it with the app open. Apple limits its model in the background [Q05] |
| **How much it can read at once** | 4K or 8K tokens, depending on the phone and iOS version [Q05] |
| **Prices** | The user must confirm every one |
| **Cost per two-hour visit** | US$0 on Apple's models; about US$0.68 with full cloud backup (estimates) [Q05] |

**Weakest link:** hearing a few sentences about money, from a pocket, in noise. No test of that was found.

### 4. Does consent block it?

**No, if everyone is told first.** Secret listening is out. Deleting the audio probably does not remove the duty, although no direct ruling was found [Q09].

| Design | Rating | Why |
|---|---|---|
| Silent listening | **Red** | Breaks the law in several states |
| Announced whole-visit listening | **Amber** | Awkward in a home; may record family or neighbours |
| **Short recap, then signature** | **Green** | Brief, open, corrected on the spot |

### 5. The better design: recap and sign

1. The client asks for something extra.
2. The tradesperson says it back in 30 seconds: what, how much, any delay. Photos are optional.
3. The app writes it up on the phone, and the tradesperson checks the price.
4. The client signs from a text link.
5. Work starts.

**Why it is better:** it helps with the awkward money conversation as well as forgetting. It also avoids most of the noise, battery and privacy problems.

**What it loses:** anything nobody thought to say, and the "no effort" appeal.

### 6. Do the numbers work?

- **First buyer:** US remodeling firms with 5–19 staff. There are 21,447 [Q07].
- **At US$99 a month:** US$1M a year needs about 842 firms, or 4% of them. US$10M needs about 8,400, or 39%, which is not realistic from this group alone (estimate).

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| Q01. Handoff records client conversations and produces scope, estimate, change-order notes and transcript; Pro plan at US$239 a month | [Handoff announcement](https://handoff.ai/blog/record-every-conversation-and-leave-with-your-documentation-done); [pricing](https://handoff.ai/pricing) | 2026-05-18; undated / 2026-12-22 | Vendor pages, re-checked. Output is "ready to formalize", not signed |
| Q02. Hardline ties photos to conversation; site audio is uploaded and may be kept; US$29 and US$59 plans | [FAQ](https://www.hardlineapp.com/faq); [pricing](https://www.hardlineapp.com/pricing) | Undated / 2026-12-22 | Vendor pages, re-checked. Its FAQ does not list change orders as an output; other vendor text says it "captures verbal change orders" |
| Q03. ServiceTitan starts on arrival, records in the background, summarises; optional consent step | [ServiceTitan help](https://help.servicetitan.com/docs/record-a-job-with-field-pro-v2) | 2026-12-04 / 2026-12-22 | Vendor documentation, re-checked |
| Q04. California home-improvement contract changes must be in writing and signed before the changed work starts | [Business and Professions Code §7159](https://california.public.law/codes/business_and_professions_code_section_7159); [§7159.6](https://california.public.law/codes/business_and_professions_code_section_7159.6) | Current copy / 2026-12-22 | Statute text re-checked on an unofficial copy. A contractor may still recover some payment for unsigned work |
| Q05. iPhone recording, speech accuracy, Apple model limits, cost per visit | [iphone-feasibility.md](2026-12-22-job-record-notes/iphone-feasibility.md) §1–5 | 2026-12-22 / 2026-12-22 | Apple documents and vendor tests read by the research agent; not re-checked. The 21% result comes from one app maker's test on Macs. Background limits are from forum snippets. Costs are **estimates** |
| Q06. 66% of subcontractors wrote off change-order income in 12 months | [Clearstory and Dodge](https://www.clearstory.build/sc-industry-report) | 2026 / 2026-12-22 | Vendor survey, re-checked; no sample size or method shown |
| Q07. Forum reasons; number of firms; Apple Notes comparison | [demand-and-buyers.md](2026-12-22-job-record-notes/demand-and-buyers.md) §2, §3, §5; [rivals-and-gap.md](2026-12-22-job-record-notes/rivals-and-gap.md) | 2026-12-22 / 2026-12-22 | Research notes. The forum sample is tiny and self-selected |
| Q08. MrOddJobs turns voice into a change order and routes it for pricing and signature | [MrOddJobs](https://mroddjobs-site.pages.dev/insights/change-orders-no-laptop) | 2026-02-26 / 2026-12-22 | Vendor article, re-checked; no evidence of use |
| Q09. Consent rules, lawsuits and design ratings | [consent-and-record-value.md](2026-12-22-job-record-notes/consent-and-record-value.md) | 2026-12-22 / 2026-12-22 | Statutes and press read by the research agent. Ratings are **opinion**; no direct ruling on transcribe-and-delete was found |

## Implications

### Options

- **(a) Narrow to recap and sign, and test it by hand (recommended if the trades interest you).**
- **(b) Go back to the original idea:** useful personal context for your own AI, for everyone. Not researched in depth. Thine already offers all-day phone capture, and Amazon and Meta bought pendant makers.
- **(c) Stop here.**

### The test for (a): four weeks, no app

1. Interview 15 remodeling-firm owners. Open their last five jobs together and look for extras that were never billed.
2. Offer 40 owners a done-for-you service at **US$99, paid up front**. They send a 30-second voice note, and we return a priced change for the client to sign within an hour.
3. Ask each to pay again after four weeks.

| Measure | Continue | Stop |
|---|---|---|
| Owners who find an unbilled extra over US$250 | 8 or more of 15 | 4 or fewer |
| Owners who pay up front | 8 or more of 40 | 3 or fewer |
| Share of customers who pay again | At least 5 in 8 | 2 in 8 or fewer |

Anything in between is unclear, not a pass.

**The key question in each interview:** "When you last did extra work for free, did you forget, or decide not to charge?" If most decided, better records will not fix it.

## Open questions

- Do remodelers lose money because they forget, or because asking is awkward?
- Will clients sign from a text while standing in the room?
- Does Handoff plan to add client signatures to recorded changes?
- Can an iPhone in a chest pocket catch prices reliably on a noisy job?
