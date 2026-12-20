# Gemini's top 10 from our 899 discarded ideas: half sit in spaces parked by D-002, five are open in active spaces, and seven were never killed on evidence

- **Space:** physical-ai (cross-space: picks also come from AI AppSec and from archived spaces)
- **Date:** 2026-12-20
- **Type:** idea evaluation (outside-model second opinion)
- **Status:** draft

**This report relays one outside model's ranking. The rankings, reshapes and competitor claims are Gemini's opinion. We have not checked them. Stages and discard reasons come from our catalogue. Shortlist, park and reject calls belong to the repo owner. Raw output: [gemini-output.md](../sources/2026-12-20-gemini-top10-discarded-notes/gemini-output.md).**

## Summary

- **What Gemini picked:** we gave it our whole [discarded-ideas catalogue](../../../DISCARDED-IDEAS.md) and asked for the 10 discards that most deserve a second look as venture-scale startups. It called the discard reason "fixable" for all 10 [T01].
- **Five picks are in spaces parked by D-002** (IoT, Interfaces, Dynamic software, Audio AI):
  - water and leak loss prevention;
  - field-service voice and camera assistant;
  - vertical portal overlay;
  - regulated voice-agent regression testing;
  - caller verification after Amazon Connect Voice ID.

  D-002 reopens them only if both active spaces are parked or rejected, or the founders decide to widen the search [T02, T03].
- **Five are open in active spaces:** the verified dependency upgrade agent (AI AppSec), install capture for heat pumps, Canary Defects, counter-UAS for civil infrastructure, and the custody or condition record (Physical AI). None has been vetted [T04–T08].
- **Overlaps with live ideas:**
  - the custody record pairs with idea 2 (counter verdict);
  - water and leak loss prevention overlaps idea 1's water-damage module [T06, T09].
- **Gemini's pattern:** seven of the ten were never killed on evidence. Five were archived in the D-002 focus sweep and two were ranked and then left untested. The strongest reshapes attach to a budget owned by whoever eats the loss: warranty teams, insurers, compliance and infrastructure operators [T01]. Our catalogue agrees on the stages [T02–T08].

## Question

Which of the ideas we discarded most deserve a second look, according to an outside model given the full catalogue and asked to take each discard reason seriously?

## Findings

### 1. Method

- **Input:** a condensed copy of the catalogue (every discarded row, the stage legend, no links or names), about 222 KB.
- **Model:** Gemini web app in "Deeper analysis" mode. It searched the web for about 14 minutes before we pressed "Answer now".
- **Records:** the prompt and full answer are in the [raw output](../sources/2026-12-20-gemini-top10-discarded-notes/gemini-output.md).

### 2. The ten picks

Columns 1–6 come from Gemini (opinion). The last column checks each pick against our catalogue and DECISIONS.md.

| # | Idea | From | Gemini's reshape | Gemini's biggest risk | Gemini's first test | Status in our records |
|---|---|---|---|---|---|---|
| 1 | Verified dependency and framework upgrade agent | AI AppSec | Own major-version migrations with runtime-verified replay; patched-build suppliers only backport security fixes | Flaky replay across messy environments; drift into services | Concierge major-version upgrade for 3–5 orgs, paid only on a zero-regression merge | Ranked, not pursued; rated high potential, no follow-up [T04]. **Open (active space)** |
| 2 | Water and leak loss prevention for rental operators | IoT + smart homes (archived) | Sell to the operator's loss and deductible budget first; carrier rebates later | Install friction; false shutoffs | 50-unit paid pilot at one 1,000+ unit operator with recent water claims | Recommended, then archived with space [T09]. **Parked by D-002**; overlaps idea 1 |
| 3 | Field-service voice and camera assistant | Interfaces (archived) | One fragmented trade (commercial refrigeration) where horizontal copilots stay shallow | ServiceTitan or Dynamics bundles it | Shadow 5 technicians; measure minutes saved per ticket | Recommended, then archived [T03]. **Parked by D-002** |
| 4 | Vertical portal overlay | Dynamic software (archived) | Human-in-the-loop, browser-local flows for one vertical (freight forwarders, specialty brokers) | Selector maintenance | One flow for 3 firms; check monthly willingness to pay | Recommended, then archived [T03]. **Parked by D-002** |
| 5 | Custody or condition record (X1; NE K2) | Physical AI cross-model round | Wedge into AV and camera or high-value tool rentals | Free photo capture in rental POS (Record360, Texada) | Capture link plus shock and tilt tag at 2 rental houses for 30 days | Ranked, not pursued; proposed as an idea-1 module; pairs with idea 2 [T06]. **Open**, overlapping |
| 6 | Regulated voice-agent regression testing | Audio AI (archived) | Independent, auditable compliance evidence that vendors' built-in tests cannot give | Slow procurement; eval start-ups move upmarket | One-time pre-launch audit for 3 fintechs or credit unions | Recommended, then archived [T03]. **Parked by D-002** |
| 7 | Caller verification after Amazon Connect Voice ID | Audio AI (archived) | API-first step-up check for mid-size buyers priced out of Pindrop | False positives; slow security reviews | Interview 10 Amazon Connect admins; sandbox plug-in | Recommended, then archived [T03]. **Parked by D-002** |
| 8 | Install capture for heat pumps (seed 1) | Physical AI YC scan | Sell to manufacturer and distributor warranty teams, not installers | Contractor pushback unless tied to warranty | 5 calls with distributor warranty managers; 20-install pilot | Ranked #1 of 14 seeds, untested [T05]. **Open** |
| 9 | Canary Defects (GF04) | Physical AI cross-model round | Automate the challenge tests packagers already run by hand | Jam or contamination fears | 2-week logged canary schedule at one co-packer | Watchlist, no reason recorded [T07]. **Open** |
| 10 | Counter-UAS for civil and critical infrastructure | Physical AI drone gaps | Detection, forensics and law-enforcement handoff; no jamming | Long procurement; defence primes | Detection pilot on an integrator's radar and RF feed at one airport or substation | Ranked #1 of 9 gaps, not chosen [T08]. **Open**; adjacent to idea 3 |

### 3. How to read this against our rules (opinion)

- **D-002 is binding.** Gemini's five archived-space picks cannot be pursued under D-002 as it stands. One exception: the leak-sensing and loss-evidence half of pick 2 arguably fits Physical AI under D-003 ("AI-interpreted sensing gadgets"), because idea 1 already has a water module. Automatic shutoff and building automation stay with the archived IoT space. [Water-loss expansion research](2026-12-20-water-loss-expansion.md) tests this.
- **Gemini ignored the vetted kills.** None of the 23 vetted ideas or the D-004 register made its list. That fits our view that the vetted kills were sound. It may also reflect Gemini preferring ideas with thin recorded reasons.
- **Gemini's reshapes are untested.** Its competitor statements, for example that "GitHub's native tools still stop at PR generation", were not checked.

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| T01. Gemini's top 10, its fixable verdicts, reshapes, risks, tests and pattern note | [Raw Gemini output](../sources/2026-12-20-gemini-top10-discarded-notes/gemini-output.md) | 2026-12-20 / 2026-12-20 | Model output; unverified; web search cut short with "Answer now" |
| T02. D-002 parks Dynamic software workflows, Data protection, Interfaces, IoT + smart homes and Audio AI; revisit only if both active spaces are parked or rejected, or the founders widen the search | [DECISIONS.md](../../../DECISIONS.md) | 2026-12-16 / 2026-12-20 | Binding decision record |
| T03. Field-service assistant, vertical portal overlay, regulated voice-agent regression testing and caller verification are each "Recommended, then archived with space", with no recorded reason beyond D-002 | [DISCARDED-IDEAS.md](../../../DISCARDED-IDEAS.md), rows for each; sources in [Interfaces validated](../../../archive/ai-interfaces/reports/2026-12-16-beyond-chat-and-screens-domain-evaluation-validated.md), [Dynamic software validated](../../../archive/dynamic-software-workflows/reports/2026-12-16-self-reshaping-software-domain-evaluation-validated.md), [Audio AI evaluation](../../../archive/audio-ai/reports/2026-12-16-audio-ai-domain-evaluation.md) | 2026-12-16 / 2026-12-20 | Our catalogue, built by agent sweeps; spot-checked |
| T04. Verified dependency upgrade agent: rated high potential, no recorded follow-up; stated risks are patched-build suppliers and GitHub or labs adding proof-gated auto-merge | [AI AppSec validated evaluation](../../ai-appsec/reports/2026-12-16-post-ai-appsec-domain-evaluation-validated.md), via DISCARDED-IDEAS | 2026-12-16 / 2026-12-20 | Our domain evaluation |
| T05. Install capture for heat pumps ranked #1 of 14 YC seeds, untested with buyers | [YC scan](2026-12-17-yc-physical-ai-scan.md) | 2026-12-17 / 2026-12-20 | Our scan; opinion ranking |
| T06. Custody or condition record: three-model unseeded convergence; proposed as an idea-1 module, not added; POTENTIAL-IDEAS says it pairs with idea 2 | [Cross-model round](2026-12-18-cross-model-idea-round.md); [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md) | 2026-12-18 / 2026-12-20 | Our idea round |
| T07. Canary Defects on the watchlist, no reason recorded | [Cross-model round](2026-12-18-cross-model-idea-round.md) | 2026-12-18 / 2026-12-20 | Our idea round |
| T08. Counter-UAS ranked #1 of 9 sovereign drone gaps; barrier: only state actors may jam or use kinetic effectors | [Sovereign drone gaps](2026-12-19-sovereign-drone-gaps.md) | 2026-12-19 / 2026-12-20 | Imported report; author's opinion ranking |
| T09. Water and leak loss prevention for rental operators: recommended, then archived with space; stated risks are SmartRent bundling, carriers not crediting devices or sharing claims data, and a long proof cycle | [IoT validated evaluation](../../../archive/iot-smart-homes/reports/2026-12-16-smart-home-domain-evaluation-validated.md), via DISCARDED-IDEAS | 2026-12-16 / 2026-12-20 | Our domain evaluation |

## Implications

- **What is open now:** five picks in active spaces (1, 5, 8, 9, 10). Any of them could be vetted in the usual way. Picks 5 and 10 should be checked against ideas 2 and 3 first, so they don't duplicate live ideas.
- **What needs a decision first:** the five D-002 picks need the owner to decide to widen the search (D-002's trigger) before any work.
- **Done:** pick 2's sensing and evidence half was researched as an expansion of idea 1's water module ([water-loss expansion](2026-12-20-water-loss-expansion.md)) and folded into idea 1 in [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md) on 2026-12-20. The operator prevention company stays parked under D-002.

## Open questions

- Did cutting Gemini's web search short change its picks?
- Would a second model, given the same file, converge on any of the same ten?
