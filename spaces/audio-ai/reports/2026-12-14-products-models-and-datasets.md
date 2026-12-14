# Audio AI products, open models and datasets

- **Space:** audio-ai
- **Date:** 2026-12-14
- **Type:** market scan
- **Status:** draft
- **Origin:** Organized from the user-provided “The Audio AI Ecosystem as of December 2026.”

## Summary

- The draft covers ASR, TTS/cloning, voice agents, audio understanding, music/SFX, and enhancement.
- Models, code, weights and data require separate license checks.
- Exact versions, feature limits and most dataset-license statements remain imported claims.

## Question

Which product categories, models and datasets should future experiments consider?

## Findings

> **Imported source claims.** The narrative and tables below are attributed to the [supplied draft](../sources/2026-12-14-audio-ai-ecosystem.txt) (received 2026-12-14), with formatting edits and reconstructed diagrams. They have not been comprehensively fact-checked. Only the specific claims identified in Evidence have additional primary-source support. Strategic ratings are opinions; opportunity statements are hypotheses; forecast confidence is the source author’s judgment.

### Product landscape

#### Product areas

**Automatic speech recognition (ASR).** This is the most mature audio-AI category. The frontier has shifted from clean English transcription toward multilingual, code-switched, far-field, accented, telephone-quality, long-form and domain-specific speech; speaker attribution and low latency increasingly come bundled. Google's Gemini Transcribe 1 advertises prerecorded transcription up to eight hours, 93 languages and up to eight speakers; ElevenLabs Scribe v3 includes diarization, mixed-language support and vocabulary prompting; open leaderboards now jointly emphasize accuracy and inference speed.

**TTS and voice cloning/design.** TTS has progressed from intelligible synthetic speech to highly expressive, multilingual and controllable voices. The competitive axes are now emotional/prosodic control, identity preservation, cross-lingual cloning, streaming time-to-first-audio, cost and safety. The commercial problem is inseparable from rights: the better systems become at reproducing identity, the more consent, revocation and provenance matter.

**Realtime voice agents.** This is the fastest-expanding integration layer. There are two competing architectures: modular pipelines, where ASR, reasoning and TTS can be independently selected, and native/realtime models that reason directly over or alongside acoustic representations. OpenAI GPT‑Realtime‑2, Gemini 4 Live, AWS Nova 2.5 Sonic and Eleven Realtime provide examples of the latter trend; Deepgram and ElevenAgents also retain modular pathways.

**Audio understanding.** This includes sound-event detection, acoustic-scene classification, speaker identification, diarization, emotion/paralinguistic estimation, keyword detection, source separation and audio-language reasoning. Compared with ASR, this area has fewer universal product interfaces because customers care about highly domain-specific events: a glass breaking, a machine bearing failing, coughs, gunshots, applause, speaker overlap or a particular acoustic anomaly.

**Music and sound generation.** Music has evolved from short texture generation toward full tracks, editing, stems, remixing and multimodal control. Suno's December 14, 2026 v6.1 update emphasizes longer-song fidelity, vocals, MIDI conditioning and cleaner stems; Stable Audio 3.0 supports long-form composition and editing; Udio's announced next generation is being structured around licensed catalogs and opt-in artist voices/styles.

**Enhancement and restoration.** Denoising, dereverberation, echo cancellation, bandwidth extension, voice isolation, source separation and neural compression are often invisible infrastructure rather than standalone products. They are strategically important because every downstream speech model benefits from better inputs. Enhancement also has unusually strong edge-device potential because it can run before sensitive audio leaves the device.

### Representative open models and datasets

“Open source” is an overloaded term in AI. Code, weights and training data can each have different licenses; open weights do not imply open training data or unrestricted commercial use.

| Resource | Type | Why it matters | Availability / licensing |
| --- | --- | --- | --- |
| Whisper | Multilingual ASR / speech translation | Landmark large weakly supervised speech model; trained on 680k hours. | Publicly released model family/code; verify the exact repository license for derivative commercial use. |
| Moshi / Mimi | Full-duplex speech LM + codec | Demonstrated speech-native continuous listening/speaking without an explicit ASR→TTS loop. | Kyutai open-science release; code/weights released under repository/model-specific terms. |
| AudioCraft / MusicGen / AudioGen / EnCodec | Music, SFX, codec | Canonical codec-token generative-audio stack. | Open code; model/data licenses differ by component. |
| Stable Audio 3.0 Small / Medium | Music / SFX generation | Open-weight long-form audio; Small targets device-class inference. | Open weights under Stability's Community/enterprise licensing structure; commercial conditions depend on organization size/use. |
| LibriSpeech | English read speech | ~1,000-hour benchmark/training corpus. | CC BY 4.0. |
| Mozilla Common Voice | Community multilingual speech | One of the broadest community-driven speech-data projects. | Current scripted releases listed as CC0 1.0. |
| AudioSet | General sound events | Widely used ontology/benchmark family for environmental audio. | Dataset artifacts and underlying source-media rights should be checked independently before commercial training. |
| FLEURS | Multilingual speech | 100+ language benchmark widely used for multilingual ASR comparisons. | Check the current dataset card for precise downstream terms. |

The open ecosystem matters strategically because it creates price anchors and portability. Proprietary systems must therefore justify premiums through quality, latency, uptime, security, managed deployment, language/domain coverage or application-layer functionality rather than mere access to speech synthesis or transcription.

### Verification notes

AudioCraft’s checked repository lists MIT code and CC-BY-NC 4.0 model weights. Preserve that distinction when choosing commercial dependencies. Moshi’s code terms do not establish identical terms for all weights or training data. Verify each artifact version, dataset card and use condition before reuse; the resource table above is the draft’s inventory.

## Evidence

| Claim / scope | Source | Date |
| --- | --- | --- |
| All imported narrative, tables and diagrams in Findings; source claims, not independent corroboration. Source analysis, vendor claims and forecasts retain that status. | [Supplied ecosystem draft](../sources/2026-12-14-audio-ai-ecosystem.txt), original lines 178–212; [source register](../sources/README.md) | Source claims Dec. 2026; received 2026-12-14; author/publication date unknown |
| Whisper reports 680,000 hours of multilingual and multitask supervision. | [Whisper paper](https://arxiv.org/abs/2212.04356) | Published 2022-12-06; checked 2026-12-14 |
| AudioCraft models generate EnCodec token streams autoregressively. | [Meta AudioCraft announcement](https://ai.meta.com/blog/audiocraft-musicgen-audiogen-encodec-generative-ai-audio/) | Published 2023-08-02; checked 2026-12-14 |
| AudioCraft repository distinguishes MIT code from CC-BY-NC 4.0 model weights; this is not blanket commercial permission. | [Official AudioCraft license section](https://github.com/facebookresearch/audiocraft#license) | Repository checked 2026-12-14 |
| Moshi describes full-duplex speech dialogue using separate user/model audio streams and neural-codec tokens. | [Moshi paper](https://arxiv.org/abs/2410.00037) | Submitted 2024-09-17; revised 2024-10-02; checked 2026-12-14 |
| OpenAI documents GPT-Realtime-2 speech-to-speech and tool use; the checked page marks it deprecated and points to GPT-Realtime-2.1. This does not verify every launch/date claim in the draft. | [GPT-Realtime-2 model documentation](https://developers.openai.com/api/docs/models/gpt-realtime-2) | Live documentation checked 2026-12-14 |
| Google documents Gemini 4 Live audio/image/video/text inputs and audio/text outputs, and Live Translate in more than 70 languages. | [Gemini 4 Audio model card](https://deepmind.google/models/model-cards/gemini-4-audio/) | Published 2026-12-02; checked 2026-12-14 |
| AWS describes Nova 2.5 Sonic as unifying speech understanding and generation, with tools and streaming through Bedrock. | [AWS Nova 2.5 Sonic service card](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-5-sonic/overview.html) | Card applies to 2026-10-05 release; checked 2026-12-14 |

## Implications

**Analysis / proposed research:** Use the inventory to choose baselines after defining a buyer problem. Record code, checkpoint and data permissions separately during any implementation experiment.

## Open questions

- Which available resources permit the intended commercial workflow?
- Do local-language, noisy or domain-specific recordings change model rankings?

[Space overview](../README.md) · [File plan](../PLAN.md) · [Source register](../sources/README.md)
