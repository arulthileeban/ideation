# Audio AI domain evaluation: where a startup can still enter (December 2026)

- **Space:** audio-ai
- **Date:** 2026-12-16
- **Type:** domain evaluation
- **Status:** draft
- **Builds on:** [Ecosystem and players](2026-12-14-ecosystem-and-players.md) · [Technical primitives and value chain](2026-12-14-technical-primitives-and-value-chain.md) · [Products, models and datasets](2026-12-14-products-models-and-datasets.md) · [Evaluation and observability](2026-12-14-evaluation-and-observability.md) · [Economics and distribution](2026-12-14-economics-and-distribution.md) · [Rights, consent and authenticity](2026-12-14-rights-consent-and-authenticity.md) · [Opportunities and forecasts](2026-12-14-opportunities-and-forecasts.md)
- **Objective / constraints:** Unknown. No business ambition (venture-scale or independent), time, capital, geography, skills or customer access has been recorded.

## Summary

- **Answer:** Audio AI is worth searching, but only in a narrow band: checking, verifying and proving things about voice agents and synthetic voices. Avoid the model, agent-platform and transport layers. Large, well-funded vendors own them, bundle features and cut prices. One example is ElevenLabs: a $11B valuation, more than $500M in annual recurring revenue (ARR), batch speech-to-text at $0.20 an hour and voice agents at $0.08 a minute.
- **Strongest opportunities. None is validated with customers.**
  1. Regression and compliance testing for regulated companies that run voice agents.
  2. Caller verification for contact centers that lost Amazon Connect Voice ID on 20 May 2026.
  3. Records for EU synthetic-voice marking, labelling and consent, for content producers who use several voice vendors.
  4. The weakest of the four: consented conversational audio for one language or domain.
- **Validation:** I checked 30 load-bearing claims. 20 verified, 3 corrected, 7 unverifiable (5 of them forecasts), 0 contradicted. The imported 2026 events did happen. The draft's errors were in timing and limits: when a price cut happened, a speaker-count limit, and an acquisition that is announced but not closed.
- **New facts that matter most:**
  - EU synthetic-audio marking now applies to all in-scope generators. It started on 2 Aug 2026, and systems already on the market before then had until 2 Dec 2026.
  - Microsoft and AWS have both left voice biometrics.
  - Vendors tell customers to measure voice-agent quality themselves, and they retire models quickly. GPT-Realtime-2 shuts down on 1 Jun 2027.
  - Testing startups are funded, and agent platforms now ship testing that works only on their own platform.
- **Ratings:**
  - Potential: medium (medium confidence).
  - Entry difficulty: high (medium confidence).
  - Founder fit: unknown.

  Next step: about 10–12 problem interviews across opportunities 1 and 2, before building anything.

## Validation log

Claims are those the opportunities and ratings below depend on. "Draft" means the [supplied ecosystem draft](../sources/2026-12-14-audio-ai-ecosystem.txt) as split into the 2026-12-14 reports. All checks were made on 2026-12-16 unless noted. WER means word error rate, the share of words transcribed wrongly. STT means speech-to-text.

| Claim (as originally stated) | Result | Primary source (link) | Source date / checked date | Note |
| --- | --- | --- | --- | --- |
| ElevenLabs cut Scribe self-serve STT to $0.20/hour for batch and $0.22/hour for realtime in November 2026. | Corrected | [ElevenLabs API pricing](https://elevenlabs.io/pricing/api); [ElevenLabs price-cut post](https://elevenlabs.io/blog/weve-lowered-api-agents-pricing-and-introduced-pay-as-you-go) | Live page / 2026-12-16; post 2026-05-07 (updated 2026-10-19) | Current list prices match: $0.20/h batch (Scribe v3, v2) and $0.22/h live (Scribe v3 Live, v2 Realtime). Add-ons cost extra ($0.05/h key terms, $0.066/h editing). The November timing is not supported: ElevenLabs' own May 2026 post already shows Scribe v2 falling from $0.40 to $0.22 on the Starter plan. |
| Earlier in 2026 ElevenLabs cut ElevenAgents' base call rate to $0.08/minute before LLM and telephony costs. | Verified | [Price-cut post](https://elevenlabs.io/blog/weve-lowered-api-agents-pricing-and-introduced-pay-as-you-go); [ElevenAgents cost help page](https://elevenlabs.io/docs/help-center/product/eleven-agents/how-much-does-eleven-agents-cost) | 2026-05-07; help page undated / 2026-12-16 | $0.10 to $0.08 on Starter, $0.08 across plans. LLM costs are "passed through separately." How telephony is billed was not confirmed. The API page also lists a $0.16/min burst rate above concurrency limits. |
| Deepgram announced the acquisition of Daily/Pipecat in October 2026 to combine models, orchestration and transport; its Real-Time Context Standard addresses loss of tone, speaker identity and background context. | Verified (announcement); closing not established | [Deepgram announcement](https://deepgram.com/blog/daily-pipecat-deepgram) | 2026-10-29 / 2026-12-16 | The post says Deepgram "is acquiring" Daily. No closing notice found. Price undisclosed. Pipecat stays BSD-licensed under a new independent foundation. The same post launches the Real-Time Context Standard (RCS), which passes tone, speaker identity and background sounds between models. |
| SoundHound completed its acquisition of LivePerson in September 2026. | Verified | [SoundHound press release (GlobeNewswire copy)](https://finviz.com/news/389109/soundhound-ai-completes-acquisition-of-liveperson-creating-a-world-leading-omnichannel-conversational-ai-powerhouse) | 2026-09-04 / 2026-12-16 | The company says customers include 25 of the Fortune 100. Reported prices differ in press coverage ($43M vs ~$250M enterprise value) and were not confirmed. |
| Sanas acquired Tomato.ai (April 2026). | Verified | [Sanas announcement](https://www.sanas.ai/blog/sanas-acquires-tomato) | 2026-04-14 / 2026-12-16 | Terms undisclosed. Adds real-time voice transformation and VoIP/carrier integrations. |
| ElevenLabs announced a pending acquisition of Japanese voice-AI lab Kotoba (November 2026). | Verified | [ElevenLabs announcement](https://elevenlabs.io/blog/kotoba) | 2026-11-16 (updated 11-18) / 2026-12-16 | Expected to close in Q4 2026, subject to approvals. ElevenLabs gives no price; a ~$100M figure in Japanese press is unverified. |
| Udio licensed with Universal and Warner, including training future models on licensed data and opt-in artist experiences; the Warner deal resolved litigation (2025). | Verified | [Udio–UMG](https://www.udio.com/blog/a-new-era); [Udio–WMG](https://www.udio.com/blog/udio-warner) | 2025-10-29; 2025-11-19 / 2026-12-16 | The Warner post says it resolves the litigation. The UMG post does not mention a settlement, though press reported one. Udio switched off downloads during the transition. No launch date found for the licensed platform. |
| Suno says v6 was developed with Warner Music Group, BMG and Believe, and plans opt-in artist experiences. | Verified | [Suno: Introducing v6](https://suno.com/blog/introducing-v6) | 2026-09-09 / 2026-12-16 | The opt-in artist product is described as upcoming. UMG and Sony are still suing Suno ([Music Business Worldwide](https://musicbusinessworldwide.com/suno-v6-ai-music-models-launch-in-partnership-with-wmg-bmg-and-believe), trade press). |
| Stable Audio 3.0 has open-weight Small/Medium models and an enterprise Large model, is trained on fully licensed data, offers enterprise indemnification, and Small targets devices. | Verified (company statements) | [Stability AI: Stable Audio](https://stability.ai/stable-audio) | Undated product page / 2026-12-16 | "Fully licensed" is a company claim, not an audit. Indemnification applies under the Enterprise license only. |
| OpenAI's GPT-Realtime-2 launched in May 2026; OpenAI later lists GPT-Realtime-2.1. | Verified | [OpenAI announcement](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/); [GPT-Realtime-2 docs](https://developers.openai.com/api/docs/models/gpt-realtime-2) | 2026-05-07; docs live / 2026-12-16 | GPT-Realtime-2 is already deprecated, with shutdown on 2027-06-01. The same launch priced streaming STT at $0.017/min and live translation at $0.034/min. |
| Gemini 4 Live takes audio, image, video and text; Live Translate covers 70+ languages and ships in Google Translate and eligible Meet. | Verified | [Gemini 4 Audio model card](https://deepmind.google/models/model-cards/gemini-4-audio/) | 2026-12-02 / 2026-12-16 | The card does not mention watermarking. |
| AWS Nova 2.5 Sonic is a native realtime speech-to-speech model with reasoning, tools, turn-taking and seven languages, available through Bedrock. | Verified | [Bedrock model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-5-sonic.md); [AWS service card](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-5-sonic/overview.html) | Launched 2026-10-05 / 2026-12-16 | Seven languages confirmed. The default quota is 20 concurrent sessions per account per Region. The service card says the model reasons by producing a text response before it synthesizes speech, so "native" does not mean text-free. AWS watermarks all generated audio. |
| ElevenLabs Realtime Mini/Max bundle recognition, turn-taking, LLM and voice, and support 90+ languages. | Verified | [ElevenLabs models docs](https://elevenlabs.io/docs/overview/models) | Live docs / 2026-12-16 | Company documentation. It does not show quality per language. |
| Google's Gemini Transcribe 1 handles prerecorded audio up to eight hours, 93 languages and up to eight speakers. | Corrected | [Google: Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) | 2026-12-10 / 2026-12-16 | 8 hours and 93 languages confirmed. Separating up to 8 speakers (diarization) applies only to recordings under 15 minutes. |
| ElevenLabs reports sizeable relative WER gains for Scribe v3 over its own earlier models on FLEURS (vendor-reported). | Verified (vendor claim) | [ElevenLabs models docs](https://elevenlabs.io/docs/overview/models) | Live docs / 2026-12-16 | 27% fewer word errors than Scribe v2 (16.94% to 12.38%, FLEURS, 102 languages). ElevenLabs averages per clip, so the figures are not comparable with other published WER. |
| The Hugging Face Open ASR Leaderboard ranks by average WER plus inverse realtime factor; scripts are public; it added multilingual changes as recently as 12 Dec 2026. | Corrected | [Repository](https://github.com/huggingface/open_asr_leaderboard); [commit history](https://github.com/huggingface/open_asr_leaderboard/commits/main) | Commits to 2026-12-15 / 2026-12-16 | WER, inverse realtime factor (RTFx, a speed measure) and Apache-2.0 scripts confirmed. The multilingual commits seen are dated 7 and 13 Dec 2026; none is dated 12 Dec. Gemini Transcribe 1 was added on 15 Dec. |
| The Hugging Face Open TTS Leaderboard launched in September 2026. It uses WER/CER, speed/time-to-first-audio and speaker similarity, and says it does not replace human preference testing. The Hub held more than 8,000 TTS models. | Verified | [Hugging Face blog](https://huggingface.co/blog/open-tts-leaderboard) | 2026-09-30 / 2026-12-16 | TTS means text-to-speech. The 8,000 is the number of models on the Hub, not the number ranked. |
| EU AI Act Article 50 requires machine-readable marking of synthetic audio where technically feasible, deepfake disclosure by deployers, and disclosure of AI interaction unless obvious. | Verified, with dates added | [AI Act Service Desk: Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50); [Regulation (EU) 2026/1744, Official Journal (Spanish PDF)](https://www.boe.es/doue/2026/1744/L00001-00041.pdf) ([ELI](http://data.europa.eu/eli/reg/2026/1744/oj)) | AI Act 2024-06-13; amending act 2026-07-08, published 2026-07-24 / 2026-12-16 | Duties apply from 2 Aug 2026. The amending act adds Art. 111(4): generators already on the market before 2 Aug 2026 had to meet Art. 50(2) marking by 2 Dec 2026. Exceptions include assistive editing and law enforcement. Creative works get a lighter disclosure. I read the official Spanish text because the English rendering failed. |
| The FCC ruled in Feb 2024 that AI-generated voices are "artificial or prerecorded voice" under the TCPA, so calls generally need prior express consent, and telemarketing needs written consent. | Verified | [FCC 24-17 declaratory ruling](https://docs.fcc.gov/public/attachments/FCC-24-17A1.txt) | Adopted 2024-02-02, released 2024-02-08 / 2026-12-16 | The TCPA is the US Telephone Consumer Protection Act. Calls must also identify the caller. An FCC order of 1 Oct 2026 changed the rules on withdrawing consent; according to a law-firm summary, it did not touch the AI-voice holding. |
| The U.S. Copyright Office recommended a federal digital-replica law. | Verified | [Copyright Office AI page](https://www.copyright.gov/ai/) | Part 1 published 2024-07-31 / 2026-12-16 | A recommendation, not law. |
| Federal digital-replica legislation is "evolving." | Verified (still pending) | [NO FAKES Act of 2026, S.4591, reported text](https://www.govinfo.gov/content/pkg/BILLS-119s4591rs/html/BILLS-119s4591rs.htm) | Reported 2026-06-24 / 2026-12-16 | The bill would create a licensable federal right in voice and likeness, with notice-and-takedown. It is on the Senate calendar (No. 446). No evidence of a floor vote was found, but congress.gov blocked access and the search coverage seen ended in June 2026. |
| C2PA provides cryptographically verifiable provenance; it does not establish that content is true. | Verified | [C2PA 2.5 specification](https://spec.c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html) | Version 2.5, Oct 2026 / 2026-12-16 | C2PA is the main content-provenance standard. It covers audio containers (e.g. RIFF, BMFF, ID3) and says it makes no value judgements about provenance data. |
| LibriSpeech is a ~1,000-hour English corpus under CC BY 4.0. | Verified | [OpenSLR: LibriSpeech](https://www.openslr.org/12/) | Undated / 2026-12-16 | A free substitute for some purchased data. |
| Mozilla Common Voice scripted releases are CC0 1.0. | Unverifiable | [Common Voice datasets](https://commonvoice.mozilla.org/en/datasets); [Hugging Face notice](https://huggingface.co/datasets/mozilla-foundation/common_voice_17_0) | Checked 2026-12-16 | Neither page showed the license. Since Oct 2025, Common Voice datasets are only available through Mozilla Data Collective, so check its terms there. |
| No audited global dataset measures an "audio AI market," so share charts would be false precision. | Unverifiable | None | n/a | An absence claim. This pass found no audited share data but was not exhaustive. We agree with not using market-share figures. |
| Forecast (draft: high confidence): native speech-to-speech becomes standard for premium agents but does not eliminate cascaded systems. | Unverifiable (forecast) | Rows above for OpenAI, Google, AWS and ElevenLabs | Forecast for 2027–2029 | Direction is consistent. Four major vendors ship speech-to-speech, ElevenLabs keeps cascaded agents, and AWS's model reasons through text internally. |
| Forecast (draft: high): generic ASR and baseline TTS prices keep compressing. | Unverifiable (forecast) | Rows above for ElevenLabs and OpenAI pricing | Forecast | ElevenLabs' 2026 cuts support it. Counter-evidence: list prices still differ about 5× (OpenAI streaming STT $0.017/min ≈ $1.02/h vs ElevenLabs $0.22/h). ASR means automatic speech recognition. |
| Forecast (draft: high): turn-taking, tool reliability and task success replace WER and naturalness as the main differentiators. | Unverifiable (forecast) | [OpenAI announcement](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/); [AWS service card](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-5-sonic/overview.html) | Forecast | Support: OpenAI cites a customer's call-success rate rising from 69% to 95%, and AWS defines quality by human judgement of whole turns. Counter: vendors still market WER (Google 2.2%, ElevenLabs −27%). |
| Forecast (draft: medium–high): realtime transport and orchestration consolidate with model vendors. | Unverifiable (forecast) | Deepgram, SoundHound and Sanas rows above | Forecast | Support: three 2026 deals. Counter: Pipecat stays open source under a foundation, so modular stacks remain possible. |
| Forecast (draft: high): provenance becomes infrastructure, while detector-only approaches fail. | Unverifiable (forecast) | EU, AWS and C2PA rows above; [Biometric Update](https://www.biometricupdate.com/202609/deepfake-defense-draws-new-capital-as-voice-detection-checks-near-5-5b-by-2028) | Forecast | Support: EU marking duties are in force, and AWS watermarks all output. Counter: the Gemini 4 card is silent on watermarking, the EU Code of Practice is voluntary, and detection keeps attracting capital and forecast demand. |

**Counts:** 20 verified · 3 corrected · 7 unverifiable (5 forecasts) · 0 contradicted. Four other draft forecasts were not logged separately: rights-cleared data as a premium asset, hybrid edge/cloud growth, licensed music ecosystems, and winners owning distribution. They are also unverifiable. The evidence below bears on each.

## Question

Is Audio AI a good place for us to search for a startup? If so, which buyer and problem should we study first? Do the imported claims behind the most promising angles hold up against primary sources?

## Findings

### 1. The model and platform layer is crowded and getting cheaper

- **Incumbents are large.**
  - ElevenLabs raised $500M at an $11B valuation in February 2026.
  - It says it ended 2025 with $350M in ARR and passed $500M within the first four months of 2026.
  - Its later investors include BlackRock, NVIDIA, Deutsche Telekom and Santander.
- **Prices are low, but they vary.**
  - ElevenLabs lists batch STT at $0.20 an hour, live STT at $0.22 an hour and voice agents at $0.08 a minute, with LLM costs on top.
  - OpenAI lists streaming STT at $0.017 a minute (about $1.02 an hour).
  - Raw speech processing is cheap, but there is no single market price.
- **Every major vendor now ships speech-to-speech.** Speech-to-speech means a model that hears and talks without a separate transcription and voice step.
  - OpenAI: GPT-Realtime-2.
  - Google: Gemini 4 Live, plus Live Translate inside Translate and Meet.
  - AWS: Nova 2.5 Sonic.
  - ElevenLabs: Realtime Mini/Max, which bundles recognition, turn-taking, an LLM and a voice in one model.
- **Vendors are buying up the rest of the stack.**
  - Deepgram announced it is buying Daily, a realtime network, and Pipecat, the open-source agent framework Daily makes.
  - SoundHound closed LivePerson, bringing messaging and contact-center distribution.
  - Sanas bought Tomato.ai for carrier integrations.
  - ElevenLabs agreed to buy Kotoba for Japanese.
- **Implication (opinion):** A new entrant should not compete on models, generic agents, live translation or transport. The vendors above have the capital and the distribution.

### 2. Vendors push quality measurement onto buyers

- **AWS:** its service card says customers must define and measure "effectiveness" themselves, and must retest each new version.
- **OpenAI:**
  - It has already deprecated GPT-Realtime-2. Shutdown is on 1 Jun 2027, about 13 months after launch.
  - Every deployer on that model must migrate and revalidate.
  - OpenAI's launch post cites a customer that used its own adversarial benchmark.
- **Testing vendors are funded:**
  - Coval raised a $28M Series A led by Norwest (June 2026).
  - Norwest's thesis is that LLM updates silently break call flows. This is an investor's opinion.
- **Agent platforms have built testing in:**
  - Vapi offers evals, simulated callers and replay of recorded calls.
  - Retell sells a Simulation Testing Suite. Its December 2026 buyers' guide says built-in testing only covers agents built on Retell. It names Hamming and Cekura as cross-platform partners.
- **Counter-evidence on demand.** Voice agents are being adopted more slowly than the hype suggests. Gartner (all four are Gartner press releases):
  - Mar 2025: by 2029, AI agents will resolve 80% of common customer-service issues.
  - Jun 2025: over 40% of agentic AI projects will be cancelled by the end of 2027.
  - Dec 2025: only 20% of 321 service leaders had cut staff because of AI.
  - Repeated in Dec 2025: half of the organizations planning big cuts will drop those plans by 2027.
  - Aug 2022 (older): conversational AI would save $80B in contact-center labor in 2026, with only 1 in 10 interactions automated. No outcome data confirms that saving.
- **Implication (opinion):** The need to test voice agents is real and growing. Generic testing is already crowded and partly bundled. A new entrant needs a narrower buyer, such as regulated deployers. It also needs checks those buyers must pass, such as identity steps, required disclosures and the outcomes of tool calls, across vendors.

### 3. Voice-channel identity is in flux

- **The cloud giants have exited voice biometrics:**
  - Microsoft retired Azure Speaker Recognition on 30 Sep 2025.
  - AWS ended Amazon Connect Voice ID on 20 May 2026. It stopped taking new customers a year earlier.
  - AWS's migration page points customers to Pindrop, or to do-it-yourself one-time codes sent by SMS (OTP).
  - Any company that relied on Voice ID had to replace caller verification this year.
- **Regulators report more fraud attempts:**
  - FinCEN's alert of Nov 2024 reports a rise in suspicious-activity reports describing deepfake media.
  - Most of those involve fake identity documents. The alert page does not single out audio.
- **Capital and forecast demand are rising:**
  - Modulate raised $25M in Sept 2026 for deepfake detection and policy checks on voice agents.
  - KPMG took a minority stake in Reality Defender.
  - Goode Intelligence forecasts that voice deepfake checks will grow from ~2.89B in 2026 to ~5.46B in 2028, with ~$2.73B in voice-detection revenue by 2028. This is a forecast.
- **Counter-evidence:**
  - Pindrop is the alternative AWS names.
  - Detection-accuracy claims come from vendors and conflict with each other. They were not checked here.
  - False positives cost service time.
  - Banks buy slowly.

### 4. Synthetic voice now carries legal duties

- **EU:**
  - Article 50 duties apply from 2 Aug 2026: disclose AI interaction, mark synthetic audio, and label deepfakes.
  - The July 2026 amending act gave systems already on the market until 2 Dec 2026 to comply with marking.
  - The Commission's final Code of Practice (10 Jun 2026) is voluntary.
- **Vendors handle marking differently:**
  - AWS watermarks all Nova 2.5 Sonic audio.
  - The Gemini 4 Audio card does not mention watermarking.
  - Deployers who mix vendors therefore inherit uneven marking.
- **US:**
  - The FCC treats AI voices as "artificial" voices, so consent rules apply to outbound agent calls.
  - The NO FAKES Act of 2026 is pending in the Senate.
  - The Copyright Office's 2024 recommendation is not law.
  - State laws were not checked in this pass.
- **Labor contracts:** SAG-AFTRA ratified a four-year film and TV contract in June 2026. Producers must show that an AI performer adds "significant additional value."
- **The largest vendor already brokers consent:** ElevenLabs' Iconic Marketplace sends each licensing request to the rights holder for approval.
- **Implication (opinion):** A general "voice-rights operating system" competes with the vendors' own consent flows. A narrower need may remain for EU producers who use several vendors and must show marking, labelling and consent for each asset.

### 5. Why the other angles rank lower

- **Domain audio data foundry:**
  - David AI already sells consented multi-speaker conversational datasets to labs.
  - Contrary Research reports $80.5M raised, a $50M Series B in Oct 2025 at a reported $500M valuation, about 40K contributors, and contributor pay of $24–28 an hour.
  - Defined.ai, Scale and Protege compete.
  - The Neon app paid users for call recordings, exposed other users' data and went offline (Sept 2025). Privacy failure is a real risk.
  - Free corpora (LibriSpeech) cap prices for generic English.
  - What may remain is one language or domain that the big suppliers serve poorly.
- **Realtime conversation infrastructure:**
  - Deepgram is folding transport and Pipecat into its platform.
  - Pipecat itself stays free under a foundation.
  - A vendor-neutral router competes with both.
- **Enterprise audio retrieval:**
  - Deepgram's RCS already carries tone and speaker context between models.
  - Long-form transcription is a commodity: Gemini Transcribe 1 handles 8 hours in 93 languages.
  - The draft's own risk stands: value beyond transcript search is unproven.
- **Licensed generative-music infrastructure:**
  - The labels negotiate directly with Suno and Udio.
  - UMG and Sony are still suing Suno.
  - Buyers are few and powerful, and catalog access needs relationships we do not have.
- **Edge acoustic intelligence:**
  - Stable Audio 3.0 Small runs on phones.
  - This pass found no buyer or spend evidence.
  - Device makers' sales cycles are long. Not assessed in depth.
- **Initial angles not in the eight-idea list:**
  - Phone-heavy voice agents and real-time translation or dubbing are where the platforms compete directly. Examples: SoundHound plus LivePerson, ElevenAgents, OpenAI translation at $0.034 a minute, and Live Translate inside Google Translate and Meet.
  - Health signals in voice were not assessed.

### 6. Comparison of the eight candidate angles

| Angle | Buyer and budget signal | What changed in 2026 | Competition / bundling | Main counter-evidence | Rank |
| --- | --- | --- | --- | --- | --- |
| Voice-agent evaluation and observability | Funded vendors (Coval $28M); vendors push measurement onto buyers | Fast model deprecation; AWS tells customers to measure effectiveness themselves | Coval, Hamming, Cekura; Vapi and Retell built-ins | Crowded; slower agent adoption (Gartner) | 1 (narrowed to regulated deployers) |
| Realtime anti-spoof / transaction gateway | Banks and insurers already pay for fraud controls; FinCEN alert | AWS Voice ID and Azure Speaker Recognition retired | Pindrop (named by AWS), Reality Defender, Modulate | False positives; vendor accuracy claims conflict | 2 (narrowed to ex-Voice ID contact centers) |
| Voice-rights operating system | Producers bear Article 50 and consent duties | EU marking in force; SAG-AFTRA 2026 terms; NO FAKES pending | ElevenLabs Iconic Marketplace; vendor watermarking | Vendors bundle consent; unclear willingness to pay | 3 (narrowed to EU multi-vendor producers) |
| Domain/language audio data foundry | Labs pay for data (David AI's raise) | Multilingual race (Kotoba deal; leaderboard adding Urdu and Hindi) | David AI, Defined.ai, Scale, Protege | Well-funded incumbent; privacy risk (Neon) | 4 (one language or domain only) |
| Realtime conversation infrastructure | Developers pay usage fees | Deepgram–Daily; RCS | Deepgram, Pipecat (free), platforms | Vertical integration plus a free framework | Lower |
| Enterprise audio retrieval | Not evidenced | Cheap long-form transcription | Platforms add acoustic context | Value over transcripts unproven | Lower |
| Licensed generative-music infrastructure | Labels and platforms pay each other | Suno v6, Udio deals | Labels deal directly | Few buyers; litigation | Lower |
| Edge acoustic intelligence | Not evidenced in this pass | On-device generation exists | Chip vendors and OEMs | Long OEM sales cycles | Lower (not assessed in depth) |

### 7. The strongest buyer/problem opportunities (hypotheses)

1. **Regulated voice-agent regression testing.** For the CX engineering or QA lead at a bank, insurer or health system that runs a production voice agent, changing the model, prompt or a tool can break identity checks, required disclosures or tool calls. These regressions cause failed transactions, repeat calls and compliance exposure; the cost per incident is unknown. Today they use their platform's own test tools, manual listening to calls, or horizontal testing vendors.
2. **Caller verification after Voice ID.** For the fraud or contact-center operations lead at a mid-size bank, credit union or insurer on Amazon Connect, callers ask for high-risk changes such as a new payee or address. Since Voice ID ended on 20 May 2026, these calls fall back to slower one-time-code or knowledge-question checks, and agents are left to spot cloned voices. The effect on call handling time and fraud loss is unknown. Today they use SMS codes, knowledge questions or Pindrop.
3. **EU synthetic-voice compliance records.** For the production or localization lead at an EU dubbing studio, audiobook publisher or game studio that uses several voice vendors, each delivery of AI-voiced content must show marking, labelling and performer consent per asset. This causes manual compliance work and contract risk; the hours per project are unknown. Today they rely on each vendor's watermark where one exists, plus contracts and spreadsheets.
4. **Single-language conversational data (weakest).** For the data lead at an audio-model lab targeting one language or domain, the work needs full-duplex conversational audio for training and testing. Full-duplex means both people can talk at once, as on a phone call. A shortage of consented, separately recorded conversations slows releases; the cost is unknown. Today they buy from David AI, Defined.ai or Scale, or use open corpora.

**Reachable-market estimates.** These are placeholders built only from assumptions, not evidence. Replace them with interview data.

| Opportunity | Assumed buyers | Assumed annual spend per buyer | Range |
| --- | --- | --- | --- |
| 1 | 200–1,000 regulated organizations in the US/EU running production voice agents by 2027 | $20k–$150k on testing and monitoring | ~$4M–$150M a year |
| 2 | 50–500 ex-Voice ID institutions (AWS does not disclose a customer count) | $25k–$200k | ~$1M–$100M |
| 3 | 200–2,000 EU producers | $5k–$50k | ~$1M–$100M |

Total industry figures, such as Goode's detection-revenue forecast, are not addressable revenue.

### 8. Open questions from earlier reports that desk research answered

- **Which vendor capabilities and transactions are current?** See the validation log. All the named 2026 deals happened. Deepgram–Daily and ElevenLabs–Kotoba have not closed.
- **Which rules apply to a voice workflow?**
  - EU: Article 50 applies from 2 Aug 2026, and to older generators from 2 Dec 2026.
  - US: outbound AI-voice calls need TCPA consent.
  - Federal digital-replica law is still pending.
  - State laws and sector rules still need checking for any chosen workflow.
- **Which open resources permit commercial use?**
  - LibriSpeech: CC BY 4.0.
  - AudioCraft weights: non-commercial, per the 2026-12-14 check.
  - Common Voice: check the terms on Mozilla Data Collective.
- **Will vendors bundle evaluation?** Partly. Vapi and Retell ship testing, but for their own agents only.
- **Cost per successful task, buyer budgets and failure costs:** desk research cannot answer these. See Open questions.

## Verdict

Audio AI is a reasonable place to search, but not broadly. Search in the trust and verification layer around voice agents and synthetic voice. That layer has the clearest 2026 forcing events:

- model deprecations;
- AWS and Microsoft leaving voice biometrics;
- EU marking and disclosure duties.

Avoid models, generic agents, translation, transport and music. There the incumbents have the capital, the distribution and the rights.

Within the trust layer, start with opportunities 1 and 2. Their buyers are identifiable, already spend on quality or fraud controls, and had a concrete change this year. Opportunity 3 depends on whether EU producers will pay for proof rather than rely on vendors. Opportunity 4 faces a well-funded incumbent. This is a recommendation on where to learn next, not a shortlist decision.

## Assessment

| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Potential | Medium | Real spend exists: one vendor has >$500M in ARR, and fraud and contact-center budgets exist. 2026 created new jobs to do: model migrations, the Voice ID shutdown, and EU Art. 50 duties. But the largest money sits in the model and platform layer, out of reach for an entrant. Wedge budgets are not measured. Gartner's evidence suggests slower agent adoption than forecast. | Medium. Primary sources confirm the changes, but there is no buyer spend data. |
| Entry difficulty | High | Well-funded incumbents bundle features: ElevenLabs ($11B) brokers voice licensing, platforms ship testing, AWS names Pindrop, and David AI leads data. Regulated buyers buy slowly. Access to call recordings needs consent and security review, as the Neon failure shows. Fast model churn raises maintenance cost. A neutral buyer-side tool may face less competition where buyers use several vendors. | Medium. Competitor positions are verified, but sales-cycle and access difficulty are inferred, not observed. |
| Founder fit | Unknown | No founder experience, relationships or constraints were provided. | n/a |

## Buyer/problem opportunities

| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
| --- | --- | --- | --- | --- |
| CX engineering or QA lead at a bank, insurer or health system running a production voice agent; shipping a model, prompt or tool change | Regressions in identity steps, disclosures and tool calls reach customers. Today: platform test tools (own platform only), manual call listening, horizontal testing vendors | A pre-release regression suite. It replays consented calls, scores pass/fail on disclosures, identity steps and tool outcomes, and works across vendors | GPT-Realtime-2 shuts down 2027-06-01; AWS tells customers to measure effectiveness themselves; EU Art. 50(1) disclosure since 2 Aug 2026 | Crowded field. Buyers may not share recordings. The cost of failure is unmeasured. |
| Fraud or contact-center operations lead at a mid-size bank, credit union or insurer on Amazon Connect; caller requests a high-risk change | Voice biometrics gone since 20 May 2026. Today: SMS one-time codes, knowledge questions, Pindrop | A step-up verification step for high-risk voice actions. It combines a device or one-time code, a liveness challenge and risk rules, inside Amazon Connect | Voice ID end of support; Azure Speaker Recognition retired; FinCEN deepfake alert | Pindrop is incumbent and AWS-named. False positives. Slow regulated procurement. |
| Production or localization lead at an EU dubbing studio, audiobook publisher or game studio using several voice vendors; delivering AI-voiced content | Must show marking, labelling and consent per asset. Today: vendor watermarks where offered, contracts, spreadsheets | A per-asset record of consent scope, vendor, watermark or C2PA manifest, and label, with an exportable audit trail | Art. 50 in force (2 Aug 2026; older systems by 2 Dec 2026); voluntary Code of Practice; SAG-AFTRA 2026 terms | Vendors bundle the record. Buyers may absorb the work rather than pay. Legal interpretation is unsettled. |
| Data lead at an audio-model lab targeting one language or domain; training or testing full-duplex conversational models | Shortage of consented, separately recorded conversations. Today: David AI, Defined.ai, Scale, open corpora | A small consented dataset plus a test set for one language or domain, with consent provenance for each recording | Multilingual race: Kotoba deal, OpenAI's Indic tests, leaderboard adding languages | A well-funded incumbent. Collection cost. Privacy failure. Few buyers. |

## Evidence

All sources were checked on 2026-12-16 unless noted. Company statements are not independent audits. Forecasts are labelled.

| Claim | Source (link) | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| The imported narrative, ratings, opportunity table and forecasts are the draft author's claims | [Supplied ecosystem draft](../sources/2026-12-14-audio-ai-ecosystem.txt); [source register](../sources/README.md) | Received 2026-12-14 | User-supplied; author and publication unknown |
| ElevenLabs list prices: $0.20/h batch STT, $0.22/h live STT, add-ons extra, $0.08/min Speech Engine, $0.16/min burst | [ElevenLabs API pricing](https://elevenlabs.io/pricing/api) | Live page / 2026-12-16 | Company pricing page; may change |
| ElevenLabs cut Starter agent calls from $0.10 to $0.08/min and Scribe v2 from $0.40 to $0.22 (May 2026) | [ElevenLabs price-cut post](https://elevenlabs.io/blog/weve-lowered-api-agents-pricing-and-introduced-pay-as-you-go) | 2026-05-07 (updated 2026-10-19) | Company post; its chart and text give different percentages |
| ElevenAgents LLM costs are passed through separately | [ElevenAgents cost help page](https://elevenlabs.io/docs/help-center/product/eleven-agents/how-much-does-eleven-agents-cost) | Undated / 2026-12-16 | Company help page; telephony billing not stated |
| ElevenLabs raised a $500M Series D at an $11B valuation, led by Sequoia; >$330M ARR at end-2025 | [ElevenLabs Series D](https://elevenlabs.io/blog/series-d) | 2026-02-04 | Company-reported ARR |
| ElevenLabs reported $350M ARR at end-2025 and >$500M within the first four months of 2026; BlackRock, NVIDIA and Deutsche Telekom among investors | [ElevenLabs: $500M ARR](https://elevenlabs.io/blog/500m-arr-and-new-investors) | 2026-05-05 (updated 2026-11-03) | Company-reported; differs from the February figure |
| Eleven Realtime Mini/Max bundle ASR, turn-taking, LLM and TTS in 90+ languages; Scribe v3 has 27% fewer errors than v2 on FLEURS | [ElevenLabs models docs](https://elevenlabs.io/docs/overview/models) | Live docs / 2026-12-16 | Vendor benchmark; per-clip averaging |
| ElevenLabs' Iconic Marketplace routes each voice-licensing request to the rights holder for approval | [ElevenLabs Iconic Marketplace](https://elevenlabs.io/iconic-marketplace) | Live page / 2026-12-16 | Company page; no pricing shown |
| ElevenLabs agreed to acquire Kotoba; close expected in Q4 2026 | [ElevenLabs: Kotoba](https://elevenlabs.io/blog/kotoba) | 2026-11-16 | Announcement; closing not confirmed |
| OpenAI launched GPT-Realtime-2, Realtime-Translate ($0.034/min) and Realtime-Whisper ($0.017/min); a customer's call success rose from 69% to 95% | [OpenAI announcement](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/) | 2026-05-07 | Company post; customer figure self-reported; prices may have changed |
| GPT-Realtime-2 is deprecated, shuts down 2027-06-01, and should migrate to GPT-Realtime-2.1 | [OpenAI model docs](https://developers.openai.com/api/docs/models/gpt-realtime-2) | Live docs / 2026-12-16 | Company documentation |
| Gemini 4 Live and Live Translate: inputs, 70+ languages, distribution in Translate and Meet; no watermarking mentioned | [Gemini 4 Audio model card](https://deepmind.google/models/model-cards/gemini-4-audio/) | 2026-12-02 | Company model card |
| Gemini Transcribe 1: 8 hours, 93 languages, 8 speakers only under 15 minutes, 2.2% WER | [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) | 2026-12-10 | Company post; WER cites third-party leaderboards |
| Nova 2.5 Sonic launched 2026-10-05; default quota of 20 concurrent sessions per Region | [Bedrock model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-5-sonic.md) | Live docs / 2026-12-16 | Company documentation |
| Nova 2.5 Sonic: seven languages; customers must define and measure effectiveness and retest new versions; text-mediated reasoning; all audio watermarked | [AWS service card](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-5-sonic/overview.html) | Applies to 2026-10-05 release | Company service card |
| Deepgram is acquiring Daily; Pipecat stays BSD under a foundation; RCS carries tone, speaker and background context | [Deepgram announcement](https://deepgram.com/blog/daily-pipecat-deepgram) | 2026-10-29 | Announcement only |
| SoundHound completed the LivePerson acquisition; customers include 25 of the Fortune 100 | [SoundHound press release copy](https://finviz.com/news/389109/soundhound-ai-completes-acquisition-of-liveperson-creating-a-world-leading-omnichannel-conversational-ai-powerhouse) | 2026-09-04 | Company press release via a republisher |
| Sanas acquired Tomato.ai for voice transformation and carrier integrations | [Sanas](https://www.sanas.ai/blog/sanas-acquires-tomato) | 2026-04-14 | Company post; terms undisclosed |
| Udio deals with UMG and WMG; the WMG deal resolves litigation and covers training on licensed data and opt-in artist voices | [Udio–UMG](https://www.udio.com/blog/a-new-era); [Udio–WMG](https://www.udio.com/blog/udio-warner) | 2025-10-29; 2025-11-19 | Company posts |
| Suno v6 developed with WMG, BMG and Believe; opt-in artist experiences planned | [Suno v6](https://suno.com/blog/introducing-v6) | 2026-09-09 | Company post |
| UMG and Sony litigation against Suno continues; v6 training excludes UMG and Sony data | [Music Business Worldwide](https://musicbusinessworldwide.com/suno-v6-ai-music-models-launch-in-partnership-with-wmg-bmg-and-believe) | 2026-09-09 | Trade press; court filings not opened |
| Stable Audio 3.0: licensed-data claim, open-weight Small/Medium, enterprise indemnification, Small on mobile | [Stability AI](https://stability.ai/stable-audio) | Undated / 2026-12-16 | Company page; not an audit |
| The Open ASR Leaderboard reports WER and RTFx, has Apache-2.0 scripts, and added multilingual commits on 7 and 13 Dec 2026 | [Repository](https://github.com/huggingface/open_asr_leaderboard); [commits](https://github.com/huggingface/open_asr_leaderboard/commits/main) | To 2026-12-15 | Public repository |
| The Open TTS Leaderboard launched with >8,000 TTS models on the Hub and does not replace human preference | [Hugging Face blog](https://huggingface.co/blog/open-tts-leaderboard) | 2026-09-30 | Official blog |
| Coval raised a $28M Series A led by Norwest for simulation, monitoring and human review of voice agents | [Norwest](https://www.norwest.com/blog/voice-ai-with-coval/) | 2026-06-24 | Investor post; the thesis is opinion |
| Vapi offers evals, simulations and replay of recorded calls | [Vapi docs](https://docs.vapi.ai/test/voice-testing.mdx) | Live docs / 2026-12-16 | Company docs; cross-platform use not stated |
| Retell sells a Simulation Testing Suite for Retell agents and names Hamming and Cekura as partners | [Retell buyers' guide](https://www.retellai.com/blog/voice-agent-testing-buyers-guide) | 2026-12-03 | Vendor content; biased |
| Forecast: agentic AI resolves 80% of common service issues by 2029, cutting operating costs 30% | [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-03-05-gartner-predicts-agentic-ai-will-autonomously-resolve-80-percent-of-common-customer-service-issues-without-human-intervention-by-20290) | 2025-03-05 | Analyst forecast; read via Gartner's mirror host because gartner.com returned 403 |
| Forecast: over 40% of agentic AI projects cancelled by end-2027 | [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) | 2025-06-25 | Analyst forecast; same access note |
| Only 20% of 321 service leaders cut staff due to AI (Oct 2025 survey); forecast that half of planned cuts are abandoned by 2027 | [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-12-02-gartner-survey-finds-only-20-percent-of-customer-service-leaders-report-ai-driven-headcount-reduction) | 2025-12-02 | Analyst survey and forecast; same access note |
| Forecast (2022): $80B contact-center labor savings in 2026; 1 in 10 interactions automated | [Gartner](https://www.gartner.com/en/newsroom/press-releases/2022-08-31-gartner-predicts-conversational-ai-will-reduce-contac) | 2022-08-31 | Old forecast; no outcome data found |
| Amazon Connect Voice ID support ended 2026-05-20; no new customers from 2025-05-20; AWS points to Pindrop or SMS one-time codes | [AWS docs](https://docs.aws.amazon.com/connect/latest/adminguide/amazonconnect-voiceid-end-of-support.html) | Live docs / 2026-12-16 | Official documentation |
| Azure Speaker Recognition retired 2025-09-30 | [Microsoft Learn (former page)](https://learn.microsoft.com/en-us/azure/cognitive-services/speaker-recognition/home) | Seen in search-indexed text 2026-12-16 | The page now redirects to the Azure Speech overview, which no longer lists speaker recognition |
| FinCEN observed more suspicious-activity reports describing deepfake media, mostly fake identity documents | [FinCEN news release](https://fincen.gov/news/news-releases/fincen-issues-alert-fraud-schemes-involving-deepfake-media-targeting-financial) | 2024-11-13 | Regulator alert; audio not singled out |
| Forecast: voice deepfake checks ~2.89B (2026) to ~5.46B (2028); ~$2.73B voice-detection revenue by 2028. KPMG took a stake in Reality Defender | [Biometric Update](https://www.biometricupdate.com/202609/deepfake-defense-draws-new-capital-as-voice-detection-checks-near-5-5b-by-2028) | 2026-09-29 | Trade publisher's own market report; forecast |
| Modulate raised $25M (Future Ventures) for voice analysis, deepfake detection and voice-agent policy checks | [TechCrunch](https://techcrunch.com/2026/09/28/modulate-raises-25m-for-its-voice-models-and-analysis-suite/) | 2026-09-28 | News report of a company announcement |
| Article 50 duties and exceptions | [AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50) | Regulation 2024-06-13 | Official Commission service |
| Art. 111(4): pre-August-2026 generators must meet Art. 50(2) by 2 Dec 2026; the amending act entered into force 3 days after publication | [Regulation (EU) 2026/1744, OJ L, 24.7.2026 (Spanish)](https://www.boe.es/doue/2026/1744/L00001-00041.pdf) | 2026-07-08 | Official Journal text, read in Spanish |
| The final Code of Practice on AI-generated content is voluntary; obligations apply from 2 Aug 2026 | [European Commission](https://digital-strategy.ec.europa.eu/en/news/commission-publishes-code-practice-marking-and-labelling-ai-generated-content) | 2026-06-10 | Official; the page does not detail audio |
| AI voices count as artificial voices under the TCPA; consent and written-consent rules apply | [FCC 24-17](https://docs.fcc.gov/public/attachments/FCC-24-17A1.txt) | 2024-02-08 | Primary legal text |
| An FCC order of 1 Oct 2026 changed consent-revocation rules | [Latham & Watkins](https://www.lw.com/en/insights/fcc-revamps-rules-on-consent-to-calls-and-texts-under-the-tcpa) | Undated / 2026-12-16 | Law-firm summary; order not opened |
| Copyright Office Part 1 (2024-07-31) recommends a federal digital-replica law | [Copyright Office](https://www.copyright.gov/ai/) | 2024-07-31 | Official; a recommendation only |
| NO FAKES Act of 2026 reported to the Senate calendar with a federal voice/likeness right and notice-and-takedown | [govinfo, S.4591 RS](https://www.govinfo.gov/content/pkg/BILLS-119s4591rs/html/BILLS-119s4591rs.htm) | 2026-06-24 | Bill text; later floor action not confirmed |
| SAG-AFTRA members ratified a four-year contract that limits synthetic performers | [Fortune](https://fortune.com/2026/06/05/sag-aftra-approves-four-year-contract-studios-streamers/) | 2026-06-05 | News report; contract text not opened |
| C2PA 2.5 covers audio containers and makes no value judgements about provenance data | [C2PA 2.5 spec](https://spec.c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html) | Oct 2026 | Standard text |
| David AI: consented multi-channel conversational datasets; $80.5M raised; $50M Series B (Oct 2025, reported $500M valuation); 40K contributors; $24–28/h pay | [Contrary Research](https://research.contrary.com/company/david-ai) | Profile as of Sept 2026 | Secondary research profile; customers unnamed |
| Neon paid users for call recordings to sell to AI firms, then went offline after a data-exposure flaw | [Malwarebytes](https://www.malwarebytes.com/blog/news/2025/09/neon-app-pays-users-to-record-their-phone-calls-sells-data-for-ai-training) | 2025-09-26 | Security-vendor news |
| LibriSpeech: ~1,000 hours, CC BY 4.0 | [OpenSLR](https://www.openslr.org/12/) | Undated | Official dataset page |
| Common Voice is distributed only via Mozilla Data Collective since Oct 2025 | [Hugging Face dataset notice](https://huggingface.co/datasets/mozilla-foundation/common_voice_17_0) | Checked 2026-12-16 | License not shown |

## Implications

- Narrow the space from "Audio AI" to **trust and verification around voice agents and synthetic voice**. Keep the other angles as context, not search targets. This is a recommendation; park or reject decisions are the user's.
- Do not create `ideas/` records yet. Opportunities 1 and 2 have a concrete buyer and workflow, but no buyer evidence. Create records after interviews confirm a costly, recent incident and current spend.
- Treat the five logged forecasts as context, not evidence. The model deprecation dates and the EU deadlines are facts, and they matter more for timing.
- Possible `DECISIONS.md` entry, for the user to approve or reject: "Focus Audio AI research on voice-agent testing and voice-channel verification; set other angles aside. Revisit if interviews in both segments fail to show recent costly incidents and current spend."

## Open questions

These need customer conversations, not desk research.

- How often do model, prompt or tool changes break a production voice agent? What did the last incident cost in failed transactions, repeat calls or remediation?
- Who owns the budget for voice-agent quality: CX operations, engineering, compliance or risk? What do they spend today?
- Will regulated buyers let a third party replay or store call recordings? Under what consent and security terms?
- What did Amazon Connect Voice ID customers switch to? Did call handling time or fraud change, and are they satisfied?
- Are EU clients or platforms asking producers for proof of AI-audio marking and consent? Would producers pay for that proof, or rely on vendors?
- Do audio labs pay for single-language conversational data, at what price per hour, and with what exclusivity?

## Next step

Run 10–12 problem interviews, split between two segments:

- **CX/QA engineering leads at regulated companies running production voice agents.**
- **Fraud or contact-center leads at mid-size financial institutions that used Amazon Connect Voice ID.**

Ask about past incidents, their cost, current workarounds and spend, not hypothetical interest. A suggested threshold for creating an idea record: at least 3 of about 6 interviewees in a segment describe a costly incident in the last six months and name current spend on the problem. This is the cheapest test of whether either wedge has a paying buyer. Opportunity 3 can wait for a short desk check on whether EU producers are being asked for Art. 50 evidence.

**Limits of this pass:**
- The shared web-search budget ran out partway through. Several items could not be checked:
  - funding for LiveKit, Vapi, Hamming and Cekura;
  - primary Pindrop fraud statistics;
  - contact-center cost-per-call benchmarks;
  - state voice-likeness statutes;
  - edge-audio buyers.
- Gartner and congress.gov blocked direct access.

[Space overview](../README.md) · [Source register](../sources/README.md)
