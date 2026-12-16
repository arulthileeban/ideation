# Audio AI

> Original prompt: "Audio AI"

**Status:** parked (archived 2026-12-16)

**Research baseline (2026-12-14):** [Source register](sources/README.md) · [Original supplied text](sources/2026-12-14-audio-ai-ecosystem.txt)

The supplied ecosystem draft is organized into seven dated reports. Reports remain drafts: imported statements are attributed, checked primary evidence has explicit dates and limits, and forecasts and candidate ideas remain judgments and hypotheses.

## Assessments

- **Method:** [Shared evaluation framework](../../FRAMEWORK.md)
- **Latest domain assessment:** [2026-12-16 — Audio AI domain evaluation](reports/2026-12-16-audio-ai-domain-evaluation.md) (draft: Potential medium, Entry difficulty high, Founder fit unknown)
- **Idea records:** none yet; the eight angles below remain unvetted

## Thesis

**Working hypothesis:** As audio becomes an interface for agents, perception and creation, startup opportunities may center on reliable workflows, evaluation, scarce data, rights and distribution. The imported research provides a map for customer discovery; it does not yet validate a buyer or product wedge.

## Scope

- **In:** Speech recognition and synthesis; realtime agents and translation; audio understanding and enhancement; music and sound generation; models, datasets and deployment; evaluation, rights, consent and authenticity.
- **Out:** Building a general audio foundation model before identifying a buyer problem; market-share estimates without comparable evidence; selecting or scoring ideas before customer discovery.
- **Overlaps with:** [Data protection against AI-based cyber attacks](../ai-attack-data-protection/) (voice deepfakes), [Interfaces for AI](../ai-interfaces/) (voice as interface), [IoT + smart homes](../iot-smart-homes/) (voice control and ambient sensing), [Physical AI](../../spaces/physical-ai/) (speech interfaces for robots)

## Initial angles (unvetted)

- Voice agents for phone-heavy work (support, scheduling, intake)
- Real-time speech translation and dubbing
- Audio understanding: meetings, ambient capture, health signals in voice
- Detecting synthetic or cloned voices
- Independent evaluation and observability for voice-agent outcomes
- Consent, licensing and provenance workflows for voice identities and music
- Rights-cleared language/domain data and edge acoustic intelligence

These are unvetted research angles. The reports expand them into hypotheses; no candidate has been selected.

## Key questions

- Who has the pain, how bad is it, and what do they pay to deal with it today?
- Why now — what changed (tech, cost, regulation, behaviour) that makes this possible or urgent?
- Who is already here (incumbents, funded startups, open source), and where are the gaps?
- What is the narrowest wedge we could win first, and how do we reach those buyers?
- What would make this space a "no"?
- Which audio failures create a measurable cost, and who owns that budget?
- When does acoustic context beyond a transcript materially improve the outcome?
- What data, rights, integrations or distribution could we accumulate that vendors cannot easily bundle?
- How do native speech and modular ASR → LLM → TTS compare on completed tasks, latency, control and cost?

## Candidate ideas

| Idea | Proposed product |
|------|------------------|
| Voice-agent evaluation and observability | Replay calls and measure recognition, interruptions, tools, latency and completed tasks across providers. |
| Voice-rights operating system | Manage identity, consent scopes, licensing, logs, revocation and provenance. |
| Domain/language audio data foundry | Collect consented, rights-cleared recordings and expert annotations for a narrow domain. |
| Realtime anti-spoof / transaction gateway | Add identity, liveness and risk checks before valuable voice actions. |
| Edge acoustic intelligence | Run compact event detection, recognition and enhancement on constrained devices. |
| Enterprise audio retrieval | Search recordings while retaining speakers, timing, tone and non-speech events. |
| Realtime conversation infrastructure | Route between providers with shared context, cost/latency controls and failover. |
| Licensed generative-music infrastructure | Manage catalog/stem permissions and royalty allocation for AI transformations. |

Buyer, defensibility and risk hypotheses are preserved in the [opportunities report](reports/2026-12-14-opportunities-and-forecasts.md). Use the [idea scorecard](../../templates/idea-scorecard.md) after collecting evidence.

## Reports

Suggested reading order follows the table. The domain evaluation is dated **2026-12-16**; the seven topic reports are dated **2026-12-14**. All have **draft** status.

| Report | Contents |
| --- | --- |
| [Domain evaluation (2026-12-16)](reports/2026-12-16-audio-ai-domain-evaluation.md) | Validation of 30 load-bearing claims, comparison of the eight angles, four strongest buyer/problem opportunities, and Potential / Entry-difficulty ratings |
| [Ecosystem and players](reports/2026-12-14-ecosystem-and-players.md) | Executive summary, stack map, player inventory and capability/distribution assessment |
| [Technical primitives and value chain](reports/2026-12-14-technical-primitives-and-value-chain.md) | Representations, codecs, training, serving, transport, orchestration and MLOps |
| [Products, models and datasets](reports/2026-12-14-products-models-and-datasets.md) | Product areas, open resources and licensing distinctions |
| [Evaluation and observability](reports/2026-12-14-evaluation-and-observability.md) | Benchmark limits and end-to-end agent evaluation dimensions |
| [Economics and distribution](reports/2026-12-14-economics-and-distribution.md) | Pricing claims, business models, proposed moats and consolidation |
| [Rights, consent and authenticity](reports/2026-12-14-rights-consent-and-authenticity.md) | Legal references, identity consent, provenance and deepfake defenses |
| [Opportunities and forecasts](reports/2026-12-14-opportunities-and-forecasts.md) | Unsolved problems, eight startup hypotheses and 2027–2029 forecasts |

## Next action

Run 10–12 problem interviews split between (a) CX/QA engineering leads at regulated companies running production voice agents and (b) fraud or contact-center leads at mid-size financial institutions that used Amazon Connect Voice ID. Ask about recent incidents, their cost, current workarounds and spend. Create `ideas/` records only if at least 3 of about 6 interviewees in a segment describe a costly incident in the last six months and name current spend. See the [domain evaluation](reports/2026-12-16-audio-ai-domain-evaluation.md).
