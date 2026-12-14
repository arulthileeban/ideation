# Audio AI evaluation and observability

- **Space:** audio-ai
- **Date:** 2026-12-14
- **Type:** technical deep dive
- **Status:** draft
- **Origin:** Organized from the user-provided “The Audio AI Ecosystem as of December 2026.”

## Summary

- The draft argues that WER and short listening samples are incomplete measures of product quality.
- It proposes measuring timing, recognition, tools, business results, robustness, safety and economics together.
- A cross-vendor evaluation product is an unvetted opportunity, not a validated buyer need.

## Question

How should an audio AI system be evaluated against a real workflow rather than a vendor demo?

## Findings

> **Imported source claims.** The narrative and tables below are attributed to the [supplied draft](../sources/2026-12-14-audio-ai-ecosystem.txt) (received 2026-12-14), with formatting edits and reconstructed diagrams. They have not been comprehensively fact-checked. Only the specific claims identified in Evidence have additional primary-source support. Strategic ratings are opinions; opportunity statements are hypotheses; forecast confidence is the source author’s judgment.

### Benchmarks and their limits

For ASR, word error rate (WER) remains the dominant metric. The Hugging Face Open ASR Leaderboard ranks systems by average WER while also measuring inverse realtime factor so accuracy and speed can be viewed together; its evaluation scripts are public and the project added multilingual-coverage changes as recently as December 12, 2026.

WER is incomplete. “Call Mr. Reed” transcribed as “call mister read” may have little operational impact, while a single wrong account number, drug dosage or negation can be catastrophic despite a low aggregate WER. Production evaluation therefore needs entity error, semantic error, number/alphanumeric accuracy, hallucination/omission rates, speaker-attributed WER and domain-specific task success.

For diarization, the standard family includes diarization error rate (DER) and related speaker-attributed metrics. For separation/enhancement, researchers use signal metrics such as SI-SDR/SI-SNR, intelligibility measures and perceptual-quality scores. These correlate imperfectly with human judgments, especially once generative enhancement begins replacing missing information rather than merely suppressing noise.

TTS evaluation is particularly unresolved. Human listening tests such as MOS and MUSHRA remain important but are slow, expensive and culturally subjective. Hugging Face's Open TTS Leaderboard, launched in September 2026, therefore combines objective intelligibility (WER/CER), speed/TTFA and speaker similarity, while explicitly stating that it does not replace human preference testing.

For music and general sound generation, commonly used automated metrics—including embedding similarity and distributional audio-distance measures—do a poor job of measuring what professionals actually care about: composition, musical development, memorability, production quality, prompt adherence, editability, originality and legal similarity to protected works.

For realtime agents, the evaluation gap is larger still. A realistic benchmark needs at least:

| Dimension | What should be measured |
| --- | --- |
| Recognition | semantic/entity errors under realistic noise, accents and phone codecs |
| Conversational timing | end-of-turn delay, false interruptions, failure to interrupt, overlap handling |
| Generation | time to first intelligible audio and continuity under streaming |
| Reasoning | factuality, instruction following and tool-call correctness |
| Task result | whether the actual business transaction was completed correctly |
| Robustness | packet loss, silence, cross-talk, code switching, unexpected speakers |
| Safety | fraud, impersonation, policy bypass and sensitive-data leakage |
| Economics | cost per successful completed task, not simply cost per minute |

This is why vendor benchmark claims should be treated cautiously. ElevenLabs, for example, reports sizeable relative WER improvements for Scribe v3 against its own previous models on FLEURS and other sets; those are useful engineering signals, but they are vendor-reported results rather than an independent cross-provider benchmark.

### Verification notes

The benchmark taxonomy and proposed agent dimensions are imported evaluation guidance. Specific Hugging Face launch/update dates and vendor-reported Scribe gains have not been independently checked. Production telemetry requirements also appear under MLOps in the technical report.

## Evidence

| Claim / scope | Source | Date |
| --- | --- | --- |
| All imported narrative, tables and diagrams in Findings; source claims, not independent corroboration. Source analysis, vendor claims and forecasts retain that status. | [Supplied ecosystem draft](../sources/2026-12-14-audio-ai-ecosystem.txt), original lines 213–237; [source register](../sources/README.md) | Source claims Dec. 2026; received 2026-12-14; author/publication date unknown |

## Implications

**Analysis / proposed research:** Proposed wedge experiment: replay consented representative calls across providers and score completed tasks, entity errors, interruptions, latency and cost. Customer discovery must test whether teams will buy independent evaluation.

## Open questions

- Who owns the budget for failed calls, and which failure classes cost the most?
- What consented replay corpus and human scoring process would reflect the chosen workflow?

[Space overview](../README.md) · [File plan](../PLAN.md) · [Source register](../sources/README.md)
