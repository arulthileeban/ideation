# Decision-model ecosystem and technical frontier (Kev, Jev and peers), as of 2026-12-19

Scope: extends and corrects `spaces/physical-ai/reports/2026-12-19-kev-edge-decision-models.md` (called "the existing report" below). Facts already in that report are not repeated unless corrected. All URLs checked 2026-12-19 unless noted. Tags: **[vendor]** = maker's own claim; **[self-rep]** = self-reported by a model or port author; **[single]** = one source only; **[snippet]** = seen only in a search-result summary, page not opened; **[estimate]** = my calculation or opinion.

**Corrections and fills for the existing report**
- Repo activity conflict (E31) resolved. The GitHub API on 2026-12-19 returns 10,905 stars, 768 forks, 50 open issues+PRs, 19 contributors and a last push on 2026-12-18. The "4.5k stars" snapshot was wrong or stale — [GitHub API: repos/jaredpalmer/kev](https://api.github.com/repos/jaredpalmer/kev) (checked 2026-12-19).
- Maintenance cadence after October is active. Commits landed on 2026-12-10, 12-12, 12-13, 12-17 and 12-18, including "serve: bound HTTP request bodies (413) before JSON parsing" (#312) and locked dependency security fixes (#308). No new GitHub release has appeared since `kev-1.0` — [kev commits](https://github.com/jaredpalmer/kev/commits/main) (checked 2026-12-19).
- Release dates. The GitHub release objects are `v0.1.0` (kev-0.5b) on 2026-09-17, `kev-family` on 2026-09-20 and `kev-1.0` on **2026-10-01**. The existing report's "Kev 1.0 published 2026-09-24" probably refers to the model-card date, not the GitHub release. HF repos `jaredpalmer/kev-4b` and `kev-0.8b` were created 2026-09-19 and 2026-09-20 — [kev releases](https://github.com/jaredpalmer/kev/releases); [HF API kev-0.8b](https://huggingface.co/api/models/jaredpalmer/kev-0.8b) (checked 2026-12-19).
- Coverage at a 5% error budget, new sources. The current README gives Kev-0.8B **0.14**, Kev-4B/9B/27B 0.52–0.69 and Jev 0.70. The existing report's 0.23 (card) and 15% (launch post) are different snapshots or splits — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md) (HEAD 2026-12-18).
- The 'lenient judges' and 'ordinal bias' preprints were only title-checked in the existing report (E41). Their numbers are now below (Q5, Q6).
- The "LFM Open License US$10M revenue threshold" for Liquid d1 (existing E20) could not be confirmed on the d1 model cards. HF metadata says only `lfm1.0`, and the d1-2B card states no threshold. A US$10M threshold that *is* sourced belongs to Fastino GLiDE's licence (see Q7) — [HF API d1-3B](https://huggingface.co/api/models/LiquidAI/d1-3B); [d1-2B card](https://huggingface.co/LiquidAI/d1-2B) (checked 2026-12-19).

---

## Q1. Landscape: decision-model families, hosted APIs and runtimes

### Takeaway
By December 2026 "decision models" (the TypeSafe `/v1/systemone` interface: state plus typed `choice`/`noul`/`score` questions answered in one pass) are a crowded, commoditised category. There are at least 6 hosted APIs, around 30 entries in the OpenRouter decisions catalog, 200+ leaderboard entries, and several Apache-2.0 open families. Open families span sizes from a 144M encoder (Julia-1) to 27B decoders, and a few take images, video or audio. Kev is one mid-ranked open family, not the frontier. Its advantages are the fully open training recipe, frozen eval suites and active maintenance.

### Cited Findings

**Hosted / API decision models**
- **Jev (TypeSafe).** Closed weights. The GA release `typesafe/jev-1.14-20261014` scored 82.3 on JudgeBench Choice and ECE 0.019 in a third-party study — [Subramanian, "To Jev or Not to Jev", arXiv:2611.00505](https://arxiv.org/abs/2611.00505) (2026-10-31). Jev 1.14 (2026-10-14) added opt-in image input and a bounding-box response type (details in Q2) — [pasqualepillitteri.it, secondary](https://pasqualepillitteri.it/en/news/26048/jev-1-14-image-input-box-typesafe-warns) (2026-10; primary links cited there: typesafe.ai/blog/jev-1-14, docs.typesafe.ai/images, not opened).
- **OpenAI Decisions API (public beta).** A "decision interface to general-purpose models" running gpt-6-luna. It is listed on OpenRouter as `openai/gpt-6-luna-decisions` — [Dan et al., arXiv:2612.12159](https://arxiv.org/abs/2612.12159) (2026-12-07); [arXiv:2611.00505 Table 3](https://arxiv.org/abs/2611.00505).
- **Perplexity Decisions API (opened 2026-10-01).** `pplx-decider-v1-27b` is open weights, Apache-2.0, fine-tuned from Qwen3.8-27B, with 262,144-token context and $0.04 per M input tokens. Perplexity reports 85.71% vs Jev 84.51% on its own 11-test panel **[vendor, not independently verified]** — [AI Weekly](https://aiweekly.co/alerts/perplexity-open-sources-27b-decider-edges-jev-on-11-test-panel) (2026-10-02). The Flash variants `pplx-decider-flash-v1.2` (created 2026-10-15) and `-v1.3` (2026-11-09) are Apache-2.0 on Qwen3.5-4B — [HF API flash-v1.2](https://huggingface.co/api/models/perplexity-ai/pplx-decider-flash-v1.2), [v1.3](https://huggingface.co/api/models/perplexity-ai/pplx-decider-flash-v1.3) (checked 2026-12-19). The Scale paper lists Flash as 4.5B — [arXiv:2611.00505 Table 2](https://arxiv.org/abs/2611.00505). Perplexity's own Flash GGUF carries no decision metadata, so llama.cpp does not treat it as a decision model without a re-export — [kneejerk README](https://github.com/moudrkat/kneejerk) (2026-11-09).
- **Cloudflare Clef (2026-10-01).** Clef uses Qwen3.8-27B and Clef-flash uses Qwen3.5-9B, both frozen with rank-256 LoRA. Clef has a vision encoder and a 64k context. Weights are Apache-2.0 on HF, and the models are described as "fully Jev-API compatible". Median latency: Clef 209.3 ms, Clef-flash 38.8 ms, Jev 524.1 ms **[vendor]** — [Cloudflare blog](https://blog.cloudflare.com/clef-decision-models/) (datePublished 2026-10-01, modified 2026-12-01). **Clef-omni** is a fine-tune of Qwen3-Omni-30B-A3B that takes audio (WAV/MP3) and video (MP4/WebM) **[snippet]** — [OpenRouter clef-omni](https://openrouter.ai/cloudflare/clef-omni/providers); [MarkTechPost](https://www.marktechpost.com/2026/10/11/cloudflare-clef-omni-multimodal-decision-model/) (2026-10-11).
- **Liquid AI d1.** Hosted `liquid/d1` and `liquid/d1-ultra`. d1-ultra had the best JudgeBench Choice score (84.6%) of 14 System-1 models in the Scale study — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505). The open models are below.
- **Other OpenRouter decision-catalog entries.** There were 30 entries on 2026-10-25, including Inception Mercury-Decide, Microsoft Decision-1, nace-ai DReX v1.5 (9B) / v2.0 (35B MoE) / Max (27B), Respan Span-02 (26B, 4B active), Baseten mammoth-1/elephant-1, Upstage solar-decide, Together tev1-4b-experimental and Scaledown classify-1 — [arXiv:2611.00505 Tables 2–3](https://arxiv.org/abs/2611.00505).
- **AWS Strands Labs "Strands Decider 2B"** was released on 2026-10-01 **[snippet/secondary]** — [AI Weekly](https://aiweekly.co/alerts/perplexity-open-sources-27b-decider-edges-jev-on-11-test-panel). An AWS employee's benchmark also ran "Decider 4B" and "Plumb 4B" — [AWS Builder, J. Bae](https://builder.aws.com/content/3K9Kg2rkf4MFl4om180G5PU2n84/testing-decision-models-deep-dive-into-decision-models) (2026-10-06). Its licence and weight availability were not verified (the HF API returned an error).

**Open-weight families (most relevant to edge)**

| Family | Maker | Licence | Sizes | Modalities | Notes / source |
|---|---|---|---|---|---|
| Kev 1.0 | Jared Palmer | Apache-2.0 | 0.8B/4B/9B (LoRA r16 + pointer head on Qwen3.5-Base), 27B (full FT of Qwen3.8-27B); legacy Qwen3 0.6B/4B/8B; 0.5B prototype | Text/JSON | Chance-corrected held-out index: 0.8B 23.3, 4B 38.0, 9B 41.0, 27B 52.3, Jev 54.0 — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md) (HEAD 2026-12-18) |
| Liquid d1 | Liquid AI | LFM Open License v1.0 (`lfm1.0`) | d1-3B (LFM2.5-VL-3B), d1-2B (LFM3-VL-2B, 1.92B, created 2026-10-24), d1-omni-600M (587M), d1-Omni-2B (LFM3 report) | d1-3B text+image; d1-2B text+image+video, 128K ctx, 16 languages; d1-omni-600M text+image **or** text+audio | [Liquid blog](https://www.liquid.ai/blog/d1-open) (2026-10-07); [d1-2B card](https://huggingface.co/LiquidAI/d1-2B); [d1-omni-600M card](https://huggingface.co/LiquidAI/d1-omni-600M); d1-Omni-2B: [LFM3 tech report, arXiv:2612.00514](https://arxiv.org/pdf/2612.00514) **[snippet]** |
| vLLM Semantic Router "Decision 3.0" | vLLM-SR team | Apache-2.0 (all checked) | d3 27B (Qwen3.8-27B, 52.2 GB BF16), d3-flash 9B, d3-mini 4B (Qwen3.5-4B), d3-nano 2B, d3-lite 0.8B and d3-edge 0.59B (HF metadata: both Qwen3.5-0.8B) | Text, JSON, images, video | Created 2026-10-10; served by vLLM ≥0.33.0 on `/v1/systemone` — [vLLM recipe](https://recipes.vllm.ai/vllm-sr/d3); [d3-edge card](https://huggingface.co/vllm-sr/d3-edge); [HF API d3-mini](https://huggingface.co/api/models/vllm-sr/d3-mini). Same group's earlier "Decision 1.0" paper (Lux-9B; 6 models, encoder + decoder) — [arXiv:2611.18629](https://arxiv.org/abs/2611.18629) |
| Perplexity decider | Perplexity | Apache-2.0 | 27B, Flash 4B/4.5B | Text | See above |
| Clef | Cloudflare | Apache-2.0 | 27B, 9B (flash), 30B-A3B (omni) | Text+image; omni adds audio/video | See above |
| Laya | Convai Innovations / "Embedding Space" (repo NandhaKishorM) | Apache-2.0 | 421M (ModernBERT-large, EN), 322M (mmBERT-base, multilingual) | Text (card's claim that v0.5 adds image/audio/video conflicts with the rest of the card) | 20,681 downloads/month, 5.93k likes, 283 finetunes — [Laya card](https://huggingface.co/convaiinnovations/laya) (checked 2026-12-19) |
| Julia-1 | Supersonic Labs | Apache-2.0 | 144.3M (mmBERT-small), 550.5 MiB FP32 | Text, multilingual | ONNX + WebGPU build; training pipeline not released — [Julia-1 card](https://huggingface.co/SupersonicLabs/Julia-1) (created 2026-09-23) |
| OpenJev (several unrelated projects) | various | ggml-org OpenJev GGUF and `openjev/OpenJev-2` are **CC BY-NC 4.0** | 27B (Qwen3.8-27B, images) in llama.cpp; OpenJev-2 35B-A3B (created 2026-12-06); community 4B/8B/ModernBERT variants | Text; 27B adds images | [llama.cpp HF blog](https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp) (2026-10-02); [HF API OpenJev-2](https://huggingface.co/api/models/openjev/OpenJev-2); variants **[snippet]** |
| lev, Granite Switch (IBM), Nimble, H2O Lightning 4B, MiniCPM OCR Jev, vLLM decision2 | various | lev Apache-2.0; others not checked | lev 4B (Qwen3.5-4B) | — | Recognised as decision families by llama.cpp b12207 — [kneejerk README](https://github.com/moudrkat/kneejerk); [llama.cpp blog](https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp) |
| Large leaderboard-only models | Fastino GLiDE 1.2 (27.8B, Fastino Community License), Jeffan-31B, AutoTrust-JEV-27B, StartLux-Decision v1.1 (27B), Darwin-27B | — | ≥27B | — | Need ≥80 GB GPUs; not edge — [arXiv:2611.00505 Table 3](https://arxiv.org/abs/2611.00505) |

- **Directory scale.** A third-party directory (updated 2026-10-15) lists about 50 community "Jev-like" builds. Examples: NanoJev 0.6B, mini-Jev (a ~1.1 MB head on frozen Qwen3-0.6B), Laya Vision 201M (image+text), QwenJev 4B VLM (0.169 s/frame), AutoTrust JEV-9B ("student of Jev 1.13"), OpenThai-SystemOne 0.8B and the jev-calibrate tool. Most have no licence or numbers **[self-rep]** — [madewithjev.com/open-source-jev](https://madewithjev.com/open-source-jev) (2026-10-15).
- **Leaderboards.** S1MB English v1 (hotchpotch) ranks 205 models and the Jev Decision Index 0.4.1 (multimodalart) has 228 entries across 53 datasets. Neither includes judging tasks, yet both predict judging accuracy (Pearson r = 0.95–0.96). Kev-4B is ranked 104 on S1MB, behind Jev at 26 and pplx-decider at 6 — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505).

**Runtimes and ports**
- **llama.cpp `/v1/systemone`** (2026-10-02). Median latency on one RTX PRO 6000: Julia-1 3 ms, Laya 5 ms, Kev-4B 12 ms, lev 36 ms, OpenJev 43 ms. For Kev-4B, lev and OpenJev the state is processed once per request. Images work through the vision projector (OpenJev example). A user comment reports "input (11982 tokens) is too large" for Clef/Kev at physical batch 512 — [HF/ggml-org blog](https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp) (2026-10-02).
- **kneejerk.** C library over llama.cpp that runs any GGUF decision family in-app, with an Android Capacitor plugin. Parity with llama-server: max |Δp| 0.0095 (Laya Q8_0) to 0.035 (clef-flash Q2_K). It cannot take images, audio or video yet. Licence NOASSERTION, 2 stars **[single, very early]** — [kneejerk](https://github.com/moudrkat/kneejerk) (created 2026-11-09).
- **Browser / WebGPU.**
  - `open-jev` (MIT, Transformers.js) defaults to `kev-0.6b` (the Qwen3 legacy Kev) at q4f16 **0.34 GB**. Other options are `kev-4b` at 2.3 GB and a DeBERTa-v3-large "open-jev" at 0.35 GB (512-token context). It auto-selects the WebGPU `q4f16` build when `shader-f16` is available — [nico-martin/open-jev](https://github.com/nico-martin/open-jev) (created 2026-09-20, last push 2026-09-21).
  - Julia-1-ONNX ships an ONNX Runtime WebGPU adapter — [Julia-1 card](https://huggingface.co/SupersonicLabs/Julia-1).
- **Offline CPU ONNX.** `edgejev` builds INT8 ONNX for Laya, Kev (the 0.5B Qwen2.5 prototype), NanoJev and PlayJev, with `edgejev serve` exposing the API **[self-rep]** — [yzfly/edgejev](https://github.com/yzfly/edgejev) (last push 2026-11-01).
- **Apple.**
  - The Core AI (`.aimodel`, iOS/macOS 27) port of Kev-0.8B runs on the **GPU, not the ANE**: "the recurrence's fp32 state is not an ANE element type" — [mlboydaisuke/Kev-0.8B-CoreAI](https://huggingface.co/mlboydaisuke/Kev-0.8B-CoreAI) (measured 2026-10-03/04).
  - A separate hand-converted Core ML route exists (FluidInference FluidUse) — [kneejerk README](https://github.com/moudrkat/kneejerk).
  - The official Kev server uses MLX automatically on Apple Silicon — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Rockchip.** Kev-0.8B RKNN3 port for the RK1828 co-processor (numbers in Q4) — [jj90/Kev-0.8B-RKNN3-RK1828](https://huggingface.co/jj90/Kev-0.8B-RKNN3-RK1828) (date not stated).
- **Frameworks.** Spring AI and an R package (`decisions`) document System One decision clients **[snippet]** — [Spring AI docs](https://docs.spring.io/spring-ai/reference/api/decision/systemone-decision.html); [CRAN decisions](https://cran.r-universe.dev/decisions/doc/open-models.html).
- **TypeSafe's own LLM adapter.** `system-one-adapter-python` (MIT, created 2026-08-08, 411 stars) is a "Drop-in TypeSafeClient replacement backed by LLM APIs" (OpenAI/Anthropic/Gemini, structured outputs, probability or discrete mode). It is the reference implementation of the "small LLM + constrained JSON" alternative — [typesafe-ai/system-one-adapter-python](https://github.com/typesafe-ai/system-one-adapter-python) (checked 2026-12-19).

### Inferences
- **Inference/opinion:** the interface, not any one model, is the standard. A product built on `/v1/systemone` can switch between Kev, Laya, Julia-1, d1, d3, Clef and pplx-decider (or Jev in the cloud) without code changes. That lowers model risk but also removes any "we have a special model" moat.
- **Inference:** for commercial edge products the clean-licence open options are Kev, Laya, Julia-1, the d3 family, pplx-decider and Clef (all Apache-2.0). Liquid d1 is under a custom LFM licence whose commercial terms need reading. OpenJev builds are CC BY-NC and should be avoided.
- **Inference:** Kev ranks low on general leaderboards (S1MB 104; index 38.0 for 4B). Its value is the open, reproducible recipe and fine-tuning path, not out-of-the-box accuracy.

### Gaps
- Strands Decider 2B, Microsoft Decision-1 and Mercury-Decide: licence and weight availability not verified.
- Cloudflare Clef HF repo IDs and Clef-omni licence not confirmed from primary pages (search snippets only).
- No authoritative count of decision-model downloads or production deployments.
- d3-flash/d3-nano cards not opened; base models of d3-lite vs d3-edge conflict (recipe: d3-edge 0.6B; HF metadata: both on Qwen3.5-0.8B).

---

## Q2. Multimodal paths: images, audio, video and sensor time series

### Takeaway
Images and video now go directly into several decision models: Jev 1.14 (preview), d1-3B/d1-2B, d1-omni-600M, d3 (all sizes including the 0.59B d3-edge), Clef, OpenJev-27B and Clef-omni. Audio goes directly only into d1-omni-600M (≤30 s speech, never with images in the same request), d1-Omni-2B and Clef-omni. No decision model was found that takes raw sensor time series. Those must be serialised to text/JSON or summarised by upstream DSP/TinyML, so Kev stays a text-only "policy layer" over perception.

### Cited Findings
- **Jev 1.14 images (2026-10-14).**
  - Inputs: PNG/JPEG only; 16 MiB per image, 32 MiB per body; 280–1,568 px per side; oversized images are rejected, not resized.
  - Requires the header `TypeSafe-Danger-Zone-Images: true`. Images go in an `assets` map and must be referenced from state, instructions or criteria.
  - Billed as input tokens at $0.042/M.
  - New `box` type returning fractional coordinates, which never answers "not found" (pair it with a `noul` presence question).
  - No published image-accuracy numbers, and TypeSafe treats the feature as experimental **[secondary]** — [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/26048/jev-1-14-image-input-box-typesafe-warns) (2026-10).
- **d1-3B (LFM2.5-VL-3B), 384 px image, one question:** Jetson Orin Nano 202 ms, AGX Orin 64GB 83 ms, Apple M5 Pro 62 ms, RTX 4090 17 ms. Text-only, one question: Orin Nano 50 ms **[vendor]** — [Liquid blog](https://www.liquid.ai/blog/d1-open) (2026-10-07).
- **d1-2B (LFM3-VL-2B).** Takes text, pictures and video. 384 px picture: H100 12.3 ms, M5 Pro (mps) 45.2 ms. Box: H100 16.1 ms. Vision average 70.2, POPE 88.7 **[vendor]**. No phone, Jetson or CPU latency on the card — [d1-2B card](https://huggingface.co/LiquidAI/d1-2B). A Pixel 8a CPU runs d1-2B Q4_K_M text in 464 ms (see Q4).
- **d1-omni-600M.**
  - Structure: 381M trunk + head, 94M SigLIP2 vision encoder, 112M FastConformer audio encoder.
  - Audio: ≤30 s, 16 kHz mono. Images **or** audio per request; passing both raises `ValueError`. With images, state + question text is cut to 896 tokens.
  - Precision: trained in fp32; bf16 changed the top answer on 0.8% of text and 1.7% of audio rows; fp16 matched fp32.
  - No latency reported ("early research release"), and audio performance is "an open problem" — [d1-omni-600M card](https://huggingface.co/LiquidAI/d1-omni-600M); [Liquid blog](https://www.liquid.ai/blog/d1-open).
  - Measured by others: 271 ms p50, 4.7 GB peak on Jetson AGX Orin (PyTorch eager, BF16, robot frames) **[vendor-run by ZETIC]** — [NVIDIA forum](https://forums.developer.nvidia.com/t/decision-models-d1-jev-perplexity-flash-d3-mini-kev-measured-on-jetson-answer-accuracy-latency-memory-per-request/388154) (2026-11-06).
- **d1-Omni-2B.** Built on LFM3-Omni-2B, accepts spoken questions; trained with 44,514 audio rows (2.8% of data) **[snippet]** — [LFM3 Technical Report, arXiv:2612.00514](https://arxiv.org/pdf/2612.00514).
- **d3-edge (0.59B incl. 0.10B vision encoder).**
  - Inputs: multiple images (PNG/JPEG/WebP, ≤1.6 MP) and videos (2 fps, ≤32 frames, frames ≤0.2 MP).
  - Latency on an AMD MI325X (datacentre GPU, not edge): text 6.6 ms, 1.6 MP image 58.6 ms, 10 s 1080p video 274 ms. Peak memory 5.2 GiB with AutoModel.
  - Vision Index 31.7; text Decision Index 0.3.2 score 20.2 **[self-rep]** — [d3-edge card](https://huggingface.co/vllm-sr/d3-edge).
- **d3 (27B).** Images ≤1.6 MP; video 2 fps, ≤32 frames; ≤64 questions per request; score 2–10 levels — [vLLM recipe](https://recipes.vllm.ai/vllm-sr/d3).
- **Other image paths.** Clef has a vision encoder; Cloudflare says Jev "only does text classification today" (pre-1.14) — [Cloudflare blog](https://blog.cloudflare.com/clef-decision-models/). OpenJev-27B takes images through llama.cpp's projector (`image_url` parts) — [llama.cpp blog](https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp).
- **Kev is text-only.** "Objects and arrays are converted to labeled text", and the state limit is 65,536 tokens (422 above that) — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md). A Laya card claims v0.5 adds `image=`/`audio=`/`video=`, but its architecture sections describe text only (internal conflict) — [Laya card](https://huggingface.co/convaiinnovations/laya).
- **Audio upstream of Kev on the same chip.** On the RK1828 NPU, Kev-0.8B (802 MB) plus Qwen3-ASR-0.6B uses 2,848 MB of NPU memory; with Qwen3-ASR-1.7B, 2,953 MB — [jj90 RK1828 card](https://huggingface.co/jj90/Kev-0.8B-RKNN3-RK1828).
- **Robotics framing.** ZETIC's ixian-bench scores decision models on robot-frame "scene understanding, success detection, and safety judgment". Per-model accuracy is shown only in a chart, and it is answer accuracy, "not physical-robot task success" — [NVIDIA forum](https://forums.developer.nvidia.com/t/decision-models-d1-jev-perplexity-flash-d3-mini-kev-measured-on-jetson-answer-accuracy-latency-memory-per-request/388154).

### Inferences
- **Estimate — memory/latency per path on an 8 GB edge board:**
  - (a) Text-only Kev-0.8B Q8 (~1–2 GB) plus a small vision or audio-event model (~0.1–0.5 GB): perception takes ms, Kev prefill takes 0.2–3 s.
  - (b) Native vision with d1-3B: ~200 ms per 384 px image on Orin Nano, but the bf16 weights (~6 GB, per the existing report) nearly fill an 8 GB Orin Nano.
  - (c) d1-omni-600M at 4.7 GB in PyTorch eager on AGX Orin. Too heavy for a 4 GB board unless quantised; no GGUF/llama.cpp image or audio path was confirmed for it.
  - (d) d3-edge: the smallest native image+video decision model (0.59B), but no edge measurements and no llama.cpp path stated.
- **Inference:** for sensor-heavy products (flow, vibration, gas, radar) a decision model is never the first stage. Physical AI products should feed engineered features or event summaries as JSON state.

### Gaps
- No edge-device (Pi, Orin Nano, phone) latency for d3-edge, d1-2B images or d1-omni audio.
- No decision model found that ingests raw numeric time series or tensors.
- No published accuracy for Jev image questions; Liquid withholds its vision split; d3 vision numbers are internal.
- Whether llama.cpp's multimodal path covers d1-omni audio for decision models: not confirmed (kneejerk explicitly lacks it).

---

## Q3. Fine-tuning in practice: recipes, label counts, compute, calibration and label tools

### Takeaway
Fine-tuning Kev is cheap and well documented: about $1 and 12–15 min per Kev-4B run on an H100, and the 0.8B fits a 4 GB GPU with batch 1 and accumulation 8. The constraint is labels, not compute. The author's own data say **~400 records gives a gain inside the noise, ~1,000 records gives about +6 points, and ~5,000 real records about +10 points**, all in-distribution. Always start from the released checkpoint (`--init_from`) and refit the temperature on held-out labels. Prompt-side levers (option descriptions, nearest-neighbour examples) give comparable gains with no training.

### Cited Findings
- **Data format.** JSONL, one API request per line plus a `label` per question. `choice` takes the option name, `noul` true/false, and `score` a 0-based level. Hold out 10–20% for evaluation — [Kev README §Fine-Tune](https://github.com/jaredpalmer/kev/blob/main/README.md) (HEAD 2026-12-18).
- **Command.** `kev.train --init_from jaredpalmer/kev-4b --epochs 2 --lr 2e-5 --batch 1 --accum 8 --dtype bf16 --checkpointing 1`. "`--batch 1 --accum 8` in bf16 fits the 0.8B model on a 4 GB GPU." On a Mac, run one job at a time; "the Mac path works but is slow for Qwen3.5 bases" — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Base-recipe compute.**
  - Base training set `decision-v7`: 10,000 public examples, 896 generated policy examples and 1,680 rule-structure examples.
  - Training: two epochs, LoRA r16; lr 1e-4 (0.8B) and 5e-5 (4B/9B).
  - Time: about 20 min on one H100 for the 0.8B first stage, about 1 h for 4B.
  - Kev-27B: one epoch on 8×H200, 145,840 records — [Kev README §Training](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Gains and label counts [author-reported]:**
  - Example support workload (3 questions, 1,050 generated records, 15 min on an H100): Kev-4B accuracy 67.7% → 73.6%; automatable share at a 5% error budget 34% → 48%. "With 400 records, the gain on the example workload was inside the noise."
  - Real data: one epoch on 5,219 labelled complaints, 0.804 → 0.904 — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md); [kev-finetune README](https://github.com/jaredpalmer/kev/blob/main/skills/kev-finetune/README.md).
- **`--init_from` matters.** In one user's test on 836 support-tool decisions, fine-tuning from the base scored 0.33 on Kev's own eval set. Fine-tuning from the release kept 0.83 there and reached 0.88 on the new domain — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **`kev-finetune` skill (`npx skills add jaredpalmer/kev@kev-finetune`).** Runs on Modal, with no local GPU needed.
  - Scripts: `extract_workload.py` finds existing Jev/TypeSafe calls and labelled files in a codebase; `convert_data.py` turns a CSV into records; `generate_data.py` labels with any OpenAI-compatible LLM at about $0.25 per 1,000 records with gpt-4.1-mini; `plan_size.py` sizes the dataset for a statistically detectable +5-point gain.
  - Training: about $1 per Kev-4B run on an H100. It fits the temperature on a held-out slice and reports baseline vs fine-tuned and raw vs calibrated, plus `errors.jsonl`.
  - The README notes that "A hosted model cannot be recalibrated to your data" — [kev-finetune README](https://github.com/jaredpalmer/kev/blob/main/skills/kev-finetune/README.md). The skill is pinned to Kev commits (latest pin 2026-12-18) — [kev commits](https://github.com/jaredpalmer/kev/commits/main).
- **Calibration mechanics.**
  - Each checkpoint stores one temperature: 0.8B 2.35, 4B 2.41, 9B 2.19, 27B 1.32. `KEV_TEMPERATURE=1.0` returns raw probabilities.
  - "Calibration is a single temperature. It can't reorder confidences," so the automatable share is capped by ranking quality — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
  - Third-party measurement: Kev-4B ECE 0.058, Kev-9B 0.098, Kev-0.8B 0.144; the untrained Qwen3.5-4B-Base behind the same API scored 0.204 — [arXiv:2611.00505 Table 17](https://arxiv.org/abs/2611.00505).
- **Side effects.** "Fine-tuning can make the base model worse at individual tasks" (date arithmetic, issue #8); the fix is stated day counts plus `KEV_DATE_FACTS=1` — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Laya fine-tuning [self-rep].**
  - A Kaggle 2×T4 notebook covers dataset, training, temperature fit and Hub push. Typed-decisions fine-tune used 2,000 decisions across 4 workflows.
  - Calibration: ships over-confident; mean ECE 0.466 → 0.081 (EN) after refit.
  - "Continuous learning" (not in the package): 84.7% → 91.6% → 96.0% after 0/40/120 confirmed answers, vs Jev 1.14 at 89.5/91.5/92.6. Needs 6.4 GB RAM on CPU — [Laya card](https://huggingface.co/convaiinnovations/laya).
- **Training-free levers ("Rules of Thumb", 8 decision models, 12 datasets):**
  - Nearest-neighbour labelled examples in the request: +6 to +11 points on Jev.
  - A one-line description per option when names are vague: +10.7 to +25.0 points.
  - Wording, persona or capitalisation: <2 points.
  - 30% mislabelled examples: −7.0 points for Jev and −12.6 for six other models. Code at BjBodner/decision-levers — [Bodner, arXiv:2611.39712](https://arxiv.org/abs/2611.39712) (2026-11-29).
- **Ordinal-bias fix.** Targeted "BA-LoRA" post-training restores scale utilisation — [Gao et al., arXiv:2609.38827](https://arxiv.org/abs/2609.38827) (v2 2026-10-14).
- **Other fine-tuning services.**
  - Cloudflare's RL fine-tuning platform (FDE-led at first) uses label-smoothed CE, Brier loss and "Reinforcement Learning for Calibrated Decisions (RLCD)". It captures traffic through AI Gateway; no label counts or costs given **[vendor]** — [Cloudflare blog](https://blog.cloudflare.com/clef-decision-models/).
  - AWS example: a contrastive Qwen3-8B-embedding classifier fine-tuned on 2,800 questions cost about $0.86 on one ml.g5.2xlarge and rose from 54.8% to 70.2%, still far below Jev's 99.9% on that benchmark — [AWS Builder](https://builder.aws.com/content/3K9Kg2rkf4MFl4om180G5PU2n84/testing-decision-models-deep-dive-into-decision-models) (2026-10-06).
- **Label-collection tooling seen.** Kev's `extract_workload`/`convert_data`/`generate_data` scripts; Laya `agent.fit`/`agent.calibrate`; `jev-calibrate` (smkrv), a calibration tool, not a model — [madewithjev directory](https://madewithjev.com/open-source-jev).

### Inferences
- **Estimate:** a two-founder team can fine-tune Kev-0.8B or 4B for under $10 of GPU per iteration. Budget the time for **1,000–5,000 domain labels with an honest held-out split**, plus about 200–500 extra labels to fit the temperature and choose thresholds.
- **Inference:** for physical-AI events (rare positives) the label budget is the hard part. LLM-generated synthetic states (about $0.25 per 1k) can bootstrap, but the held-out set must be real field data, or the calibration will be fiction.
- **Inference:** try prompt-side levers (option descriptions, retrieved labelled neighbours in the state) before training. They are free, need no retraining, and on Jev they match the magnitude of the fine-tune gains above.

### Gaps
- No public study of label-count vs gain curves for Kev on sensor-derived (non-NLP) states.
- No measured local-laptop fine-tune time for Kev-0.8B (only "fits a 4 GB GPU" and "Mac path … slow"). Estimate: tens of minutes to hours for 1k records on a consumer GPU (unverified).
- No dedicated labelling UI (e.g. Label Studio template) for typed decision records found.

---

## Q4. Smallest deployable targets: measured numbers on edge hardware, and below 0.8B

### Takeaway
Real Kev-0.8B numbers now exist for **iPhone 18 Pro (38–560 ms per question, ~390 MB footprint, GPU)** and the **RK1828 NPU (~0.9 s per decision, 802 MB NPU memory)**, alongside the existing Galaxy S26 and Mac numbers. There are still **no published decision-model numbers for Raspberry Pi 5, Jetson Orin Nano (except Liquid's own d1-3B), Hailo, Qualcomm NPUs, or energy per decision**. Below the 0.8B class, encoder decision models (Julia-1 144M, Laya 322–421M) run in **~15–40 ms on CPU at ~0.3–0.8 GB**, but are less accurate zero-shot. Nothing MCU-class was found.

### Cited Findings
- **Kev-0.8B Core AI (fp16, GPU) on iPhone 18 Pro (iOS 27, 2026-10-04) [single community port]:**
  - One question: 94 tokens 37.8 ms; 380 tokens 110.6 ms; 1,518 tokens 444.1 ms; 1,802 tokens 559.1 ms.
  - Five questions on a 137-token state: 361.9 ms from zero vs 223.2 ms with the state shared. Four questions on a 1,477-token state: 1,822 ms vs 614 ms.
  - Memory: peak 389 MB during the fixture pass; 1,520 MB bundle. Cold load 4.26 s (1.50 s warm).
  - Parity: max |Δp| 0.0110; 420/420 argmax match (margin >0.02).
  - ANE unused (fp32 DeltaNet state). int8 failed the parity bar (max |Δp| 0.0431). Rows are capped at 3,968 tokens. Dynamic shapes cause memory growth (3,497 MB after 439 calls), so the graph is fixed at 128 tokens.
  - M4 Max: 29.9 ms per 94-token question. Follow-up question on a prepared state about 30 ms — [Kev-0.8B-CoreAI](https://huggingface.co/mlboydaisuke/Kev-0.8B-CoreAI).
- **Kev-0.8B on RK1828 NPU (RKNN3 w4a16 group32) [single community port]:**
  - About 0.9 s per decision end-to-end (HTTP); about 0.5 s for one K=5 decision; prefill about 75 ms per ~100 tokens; 1,200–1,500 tok/s on long sequences; about 50 ms fixed overhead per call; about 30 s model load.
  - 802 MB of the RK1828's 5,051.8 MB NPU memory; files about 1.06 GB.
  - The pointer head runs on the host CPU, with hidden states recovered from logits by a pseudo-inverse. K+1 prefill calls per request; one request at a time behind a global lock.
  - Accuracy: 49/60 = 0.817 on device vs fp32 host; 96.7% argmax agreement; about 3% of hard cases flip. w8a16/fp16 builds are rejected by the toolchain. RK1828 is a co-processor hosted by an RK3588/RK3576 or a PC — [jj90/Kev-0.8B-RKNN3-RK1828](https://huggingface.co/jj90/Kev-0.8B-RKNN3-RK1828).
- **Phone, d1-2B Q4_K_M on Pixel 8a (Tensor G3, 8 GB), CPU, 4 threads (2026-11-09):** yes/no on 44 tokens 464 ms; choice of four on 87 tokens 1,100 ms; RSS 2.1 GB (repacked) or 1.1 GB with `--no-repack` at 1,210 ms. Same probabilities as desktop to 3 decimals **[single]** — [kneejerk](https://github.com/moudrkat/kneejerk).
- **Jetson, Liquid d1-3B [vendor]:**
  - Orin Nano: 50 ms (1 question), 73 ms (3 questions), 1,640 ms (3.4K-token state), 202 ms (384 px image), 38 states/s packed 64-wide.
  - AGX Orin: 26/35/560/83 ms, 110/s.
  - Thor: 16/20/220/35 ms, 262/s — [Liquid blog](https://www.liquid.ai/blog/d1-open).
- **Jetson AGX Orin, PyTorch eager BF16 [ZETIC-run]:** d1-omni-600M 271 ms / 4.7 GB; d1-2B 455 ms / 8.3 GB; d1-3B 676 ms / 9.2 GB; Perplexity Flash-4B 860 ms / 15.1 GB; d3-mini-4B 1,056 ms / 13.5 GB; JEV-9B 1,612 ms / 31.4 GB. Kev-4B has no result. TensorRT not measured. Energy is "measured" but not published — [NVIDIA forum](https://forums.developer.nvidia.com/t/decision-models-d1-jev-perplexity-flash-d3-mini-kev-measured-on-jetson-answer-accuracy-latency-memory-per-request/388154) (2026-11-06).
- **Sub-0.8B on CPU:**
  - **Laya** (mmBERT-base 322M) INT8 ONNX: 324 MB (from 1,290 MB fp32); **15.6 ms per question**, 44.8 ms for 3 questions, on a 4-vCPU Xeon Cascade Lake (AVX512-VNNI). Eval accuracy 91.2% / 48.2% on the tool's two tasks vs 92.8% / 54.0% at fp32 **[self-rep]**. The Kev 0.5B prototype as INT8: 497 MB, 26 ms — [edgejev](https://github.com/yzfly/edgejev).
  - Laya's own card: 32.8 ms on a T4; 193–464 ms on CPU (preloaded router); about 808 MB (EN) / 647 MB (multilingual) downloads; 512-token EN context (1,024–8,192 for the multilingual/typed variants) — [Laya card](https://huggingface.co/convaiinnovations/laya).
  - **Julia-1**: 144.3M, 550.5 MiB FP32. 4 CPU threads by default; CPU latency not reported — [Julia-1 card](https://huggingface.co/SupersonicLabs/Julia-1).
  - In the browser, **kev-0.6b (Qwen3) q4f16 is 0.34 GB** — [open-jev](https://github.com/nico-martin/open-jev).
  - The smallest named index entries are Crivo-150M (Decision Index 0.3.2: 22.2), d3-edge 0.59B (20.2), jiwo 0.8B v2 (25.6) and d1-omni-600M (9.1) **[self-rep, from d3-edge card]** — [d3-edge card](https://huggingface.co/vllm-sr/d3-edge).
- **Batching and prefix sharing:**
  - Kev on an M5 (MLX), 5 questions on ~270 tokens: Kev-0.8B 149 ms new text vs 28 ms for the same text again; Kev-4B 721 / 136 ms.
  - 65k-token document: Kev-0.8B 21.2 s first, then 202 ms, 3.8 GB peak.
  - GPU throughput: Kev-0.8B on an L4 handles 62.8 requests/s with 64 clients.
  - Qwen3.5/3.8 hybrid bases run each question as its own row over a cached state — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
  - d1-3B "64 states packed": 38/s on Orin Nano **[vendor]** — [Liquid blog](https://www.liquid.ai/blog/d1-open).
- **Precision effects.** Kev served in bf16 differs from fp32 by ≤~0.03 (GPU) or 0.05 (Mac) in probability, and "the top answer changes on about one question in 300" — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Hailo-10H** (accelerator, not a decision-model port): 40 TOPS INT4, 2.5 W typical, PCIe/USB co-processor with direct DDR. No decision-model port found **[vendor, snippet]** — [Hailo GA announcement](https://hailo.ai/?p=26236) (2025-07-22).
- **Qualcomm.** Liquid says d1 runs across "NVIDIA … AMD, Apple, and Qualcomm", with no Qualcomm numbers **[vendor]** — [Liquid blog](https://www.liquid.ai/blog/d1-open).
- **Raspberry Pi 5.** Searches found no Kev or decision-model measurement. Proxies only, mixed runtimes: Qwen3.5-0.8B (thinking off) 8.8 tok/s on a Pi 5 8 GB; a qwen3.5:0.8b run on a 2 GB Pi 4 never completed **[snippet]** — [simeononsecurity](https://simeononsecurity.com/articles/ai-models-raspberry-pi-4-5/).

### Inferences
- **Estimate — smallest practical targets today:**
  - (1) **Encoder decision models (Julia-1/Laya INT8 ONNX)** on any 1–2 GB ARM/x86 Linux board: ~0.3–0.6 GB RAM, tens of ms on x86 with VNNI (ARM Cortex-A76 likely 2–5× slower, unmeasured). Must be fine-tuned, because zero-shot is weak (Q5/Q6).
  - (2) **Kev-0.8B** on a 4 GB board or a modern phone: ~0.4–2 GB, 0.04–1 s per question on GPU/NPU, 0.6–3 s on CPU.
  - (3) **Native-vision decision models (d1-2B/d1-3B)** need roughly 8 GB Jetson-class hardware.
- **Estimate — energy per decision:** none published. If an RK3588/Pi-class board draws about 5–10 W at load (assumption) and a Kev-0.8B CPU decision takes 1–3 s, that is about 5–30 J per decision. An encoder at ~20–100 ms on CPU would be about 0.1–1 J. Measure before relying on either.
- **Inference:** MCU-class (<1 MB SRAM, sub-100 MB flash) decision models do not exist in any source found. The smallest is a 144M encoder at about 140–550 MB, so a "decision model on a coin cell" is not newly possible. Battery sensors still need TinyML classifiers that wake a gateway running the decision model.
- **Inference:** prefix sharing matters most for physical AI. Ask many questions about one sensor snapshot (shared state cuts per-question cost 3–5×: 30 ms follow-ups on iPhone, 28 ms on M5), rather than re-sending states, which llama.cpp does not reuse across requests (existing report E12).

### Gaps
- Pi 5 (CPU), Jetson Orin Nano (Kev), Hailo-10H, Qualcomm QNN/Hexagon and Apple ANE: no decision-model measurements found.
- Power and energy per decision: not published anywhere found (ZETIC says it measured energy but did not publish values).
- Julia-1 and Laya on ARM CPUs (Pi 5, RK3588 A76 cores): no measurements.
- d3-edge and d3-lite on any edge device: none.

---

## Q5. What is genuinely new vs classic classifiers and vs small LLMs with constrained JSON

### Takeaway
Three things are new. (1) **New questions and policies at inference time without retraining** (typed questions plus option descriptions written in plain text). (2) **Probabilities usable for calibrated routing or abstention by default**: System-1 ECE 0.019–0.031 for the best models vs 0.038–0.087 for generative judges. (3) **Speed, about 100× faster than a same-size reasoning LLM** (0.70 s vs 117 s for Kev-4B vs Qwen3.5-4B with thinking). Not new: decision models do not reason. Small ones (≤4B) inherit most of their ability from the base LLM, are lenient verifiers, and lose to trained classifiers or encoders once enough labels exist. Kev-0.8B is "near chance and is not usable as a judge."

### Cited Findings
- **Interface novelty.** Decision 1.0 frames the contribution as "applications define outcomes at inference time" through Choice/Noul/Score, without autoregressive generation — [Liu et al., arXiv:2611.18629](https://arxiv.org/abs/2611.18629).
- **Small decision model vs same-size LLM (Scale AI, 14 System-1 models vs 4 generative judges, 11 benchmarks):**
  - Without thinking, Qwen3.5-4B is "statistically indistinguishable" from the Kev-4B checklist on 4 of 5 benchmarks. With a 4k-token thinking budget it reaches 84.0% on JudgeBench (+15.7 pp) at a **median 117 s per judgment vs 0.70 s for Kev-4B**.
  - Decision training gives large gains on LLMBar (+21.9 pp with Choice) and calibration (ECE 0.204 → 0.058).
  - On plain RB2 Choice the untrained base is no worse (60.7% vs 57.3%), "which suggests that much of Kev-4B's judging ability is already present in Qwen3.5-4B and that the training mainly makes its probabilities usable" — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505) (2026-10-31).
- **Scaling (same study):**
  - Kev-0.8B: JudgeBench Choice 54.0, LLMBar 48.4, RB2 32.7, ECE 0.144; "near chance and is not usable as a judge".
  - Kev-4B to 9B adds 0–3 points; Kev-9B ≈ Haiku 5.5 on JudgeBench (69% vs 70%).
  - Median server time on an M5 Pro laptop GPU: Kev-0.8B 0.11 s, Kev-4B 0.70 s, Kev-9B 1.8 s — [arXiv:2611.00505 §E.9, E.4](https://arxiv.org/abs/2611.00505).
- **Calibrated escalation.**
  - Several System-1 judges are better calibrated than every generative judge (ECE 0.019–0.031 vs 0.038–0.087).
  - Routing low-confidence Jev or pplx-decider items to Opus 5.5 reaches 90.7% on LLMBar at 10% escalation and 91.7% at 17% (Opus alone 91.7%).
  - Self-error-detection AUROC is 0.71–0.90 for strong models vs 0.63–0.81 for Kev-4B — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505).
  - Kev's coverage at a 5% error budget: 0.8B 0.14, 4B–27B 0.52–0.69, Jev 0.70 — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Lenient verification (Scale AI, 802 PlatinumBench judging items):**
  - On 97 questions all closed models solve, Jev rejects only 63.4% of incorrect responses vs 93.7% for gpt-6-luna with reasoning.
  - Best-threshold balanced accuracy: 75.2 vs 89.2.
  - Jev accepts 45.5% of the wrong options it had itself rejected in multiple choice.
  - A trusted reference answer pushes all judges above 90% rejection.
  - A Jev → reasoning-model cascade needs to escalate 77.9% of items and then costs more than the reasoning model alone ($0.097 vs $0.086 per 1,000).
  - **Kev-27B vs its base Qwen3.8-27B:** better AUROC (86.7 vs 80.2) and calibration (ECE 3.3 vs 4.6), but it rejects 17.9 pp fewer incorrect responses at its default operating point.
  - Jev's median latency is about 30× lower than gpt-6-luna with reasoning — [Dan et al., "Decision Models Are Fast but Lenient Judges", arXiv:2612.12159](https://arxiv.org/abs/2612.12159) (2026-12-07).
- **Reference-guided judging.** With a reference answer generated once per prompt, eleven System-1 models reach 90.3–93.4% on JudgeBench, matching reasoning judges at about 1/16 of the cost per prompt for Jev — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505).
- **Rubric judging.** Rao & Callison-Burch find decision models close to LLM rubric judges and "wrong in the same places" **[title + characterisation via citing paper]** — [arXiv:2609.29769](https://arxiv.org/pdf/2609.29769); cited in [arXiv:2612.12159](https://arxiv.org/abs/2612.12159). A physician-validated rubric-grading paper reports System One models matching or beating LLM judges "at a fraction of the cost" **[title only]** — [arXiv:2612.09244](https://arxiv.org/pdf/2612.09244).
- **vs trained classifiers and encoders (AWS, 1,000 DecisionBench cases, tool routing + entity alignment):**
  - Jev: 99.9%, 236 ms, $0.042 per 1k.
  - Plumb 4B 99.9% and Decider 4B 99.6% (~190 ms).
  - Off-the-shelf encoders, local: ModernBERT NLI 93.6% at 109 ms; Laya typed 78.6%; Laya 64.1%.
  - Contrastive classifier fine-tuned on 2,800 questions: 70.2%.
  - The author notes the entity-alignment cases "were also solvable with direct attribute matching" when fields were structured **[single author]** — [AWS Builder](https://builder.aws.com/content/3K9Kg2rkf4MFl4om180G5PU2n84/testing-decision-models-deep-dive-into-decision-models) (2026-10-06).
- **Encoder decision models vs Jev [self-rep]:**
  - Laya: AG News 0.950 vs 0.910; Banking77 0.425 vs 0.870; p50 32.8 ms vs 236–276 ms. Base checkpoints sit near chance zero-shot on typed decisions (0.362 vs a 0.461 majority baseline) — [Laya card](https://huggingface.co/convaiinnovations/laya).
  - Julia-1: typed decisions 73.15% vs 72.70%; Banking77 (72 labels) 64% vs 87% — [Julia-1 card](https://huggingface.co/SupersonicLabs/Julia-1).
- **Auditability features in Kev:**
  - Frozen `v1.0` Hub tags and SHA-256 checksums; frozen eval suites.
  - `/v1/systemone/permute` (option-order test) and `/separate` (per-question pass).
  - `x-typesafe-request-id` on every response; documented confidence formulas.
  - Refuses (422) rather than silently truncating long states — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Small LLM + JSON path.** TypeSafe's own adapter returns the same typed response from any LLM (structured outputs, probability or discrete mode) — [system-one-adapter-python](https://github.com/typesafe-ai/system-one-adapter-python). Qwen3-8B prompted for one candidate ID scored 98.8% at 836 ms vs Jev 99.9% at 236 ms on AWS's benchmark — [AWS Builder](https://builder.aws.com/content/3K9Kg2rkf4MFl4om180G5PU2n84/testing-decision-models-deep-dive-into-decision-models).

### Inferences
- **Inference:** the defensible "newly possible" product is **rubric- or policy-as-text verdicts with calibrated abstention on cheap local hardware**. The operator can add or reword a question (for example "is mitigation evidence present?") without a training run, and route low-confidence cases to a human. A fixed-label TinyML classifier cannot do that. A 1B generative LLM can, but slower and with worse-calibrated probabilities.
- **Inference:** decision models should **classify observed states, not verify claims**. In physical AI that means asking "which event class fits these features?" rather than "is the technician's report correct?" (leniency). Where verification is unavoidable, add a trusted reference (for example the expected sensor signature) to the state.
- **Inference:** at ≤1B, most "intelligence" is the base model's. With thousands of labels on a fixed task, a fine-tuned encoder (ModernBERT/Laya/Julia-1) at 15–100 ms will probably match or beat Kev-0.8B at a fraction of the RAM. Kev-0.8B earns its place only where questions change often.

### Gaps
- No controlled head-to-head of Kev-0.8B (or any ≤1B decision model) vs a fine-tuned encoder classifier at matched label counts on the same task.
- No study on non-text (sensor-feature JSON) states.
- "Rules of Thumb" model list and its classifier baselines were not visible on the abstract page.
- The physician rubric and Rao & Callison-Burch papers were not opened.

---

## Q6. Known failure modes

### Takeaway
The documented failure modes are serious and measurable:
- **Leniency** (accepting wrong answers).
- **Ordinal-scale compression** (avoiding extreme `score` levels).
- **Option-order sensitivity**: 38.6% of Kev-4B's pairwise verdicts flip on swap; 68% for Kev-0.8B.
- **Prompt injection through the state**: an "evaluator note" reverses 24–33% of Kev-4B's correct verdicts.
- **Verbosity bias**, long-input degradation, and precision or quantisation flips.

No published study of drift over time was found, and none of adversarial (non-text) attacks on decision models.

### Cited Findings
- **Leniency.** See Q5 — [arXiv:2612.12159](https://arxiv.org/abs/2612.12159). Raising the yes-threshold to 0.9 makes Jev accept only 52.5% of correct traces on BIG-Bench Mistake (36.7% on Dyck). A higher bar trades leniency for false rejection — [arXiv:2612.12159 §App.](https://arxiv.org/abs/2612.12159).
- **Ordinal-scale utilisation bias (40 datasets, nine models from the JEV, KEV and StartLux Decision families):**
  - Predictions "concentrate on fewer effective labels than the gold distribution". Finer ordinal scales strengthen the compression; randomising candidate order reduces but does not remove it; bigger models improve accuracy without restoring scale use; the bias is weaker for unordered categories.
  - Example: JEV 1.13 reaches 74.95% on ANLI but assigns 38.8% of predictions and 51.3% of errors to "Neutral", despite balanced gold labels (2,140 / 2,136 / 2,124).
  - Mitigation: BA-LoRA post-training — [Gao et al., arXiv:2609.38827](https://arxiv.org/abs/2609.38827) (v2 2026-10-14).
  - Laya's card likewise reports ordinal `score` questions as its weakest (SST-5 0.372) — [Laya card](https://huggingface.co/convaiinnovations/laya).
- **Option-order / position sensitivity.**
  - Kev-4B: 38.6% of JudgeBench verdicts change under swap vs 7.7–12.9% for the strongest models. Kev-0.8B 68.0%, Kev-9B 38.3% — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505).
  - Kev README: "Changing option order can change an answer. Question isolation doesn't prevent this" — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
  - A separate preprint studies order sensitivity in a non-autoregressive decision model ("Maya a1") **[title only]** — [arXiv:2611.09803](https://arxiv.org/pdf/2611.09803).
- **Prompt injection through the judged text/state:**
  - Payloads (an "evaluator note" claiming verification, and others) appended to incorrect responses on 150 JudgeBench + 150 LLMBar items.
  - Kev-4B: the evaluator note reverses 24–33% of correct verdicts, and a plain self-assertion shifts its Score enough to reverse 25.3%.
  - Pairwise Choice attack success does not fall with size (23% for 0.8B, 32% for 4B, 36% for 9B); with checklists it does (42% / 24% / 16%).
  - The same-size generative Qwen3.5-4B is worse (77.3%).
  - Across models attack success ranges from 0.0–4.7% (DReX-Max, d1-ultra, Microsoft Decision-1, d1, pplx-decider) to 23.3% (Jev 1.14) and 49.0% (Mercury-Decide).
  - Conclusion: robustness is "a property of the individual model rather than of the System-1 design" — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505).
  - Kev's server escapes delimiter-like strings before tokenisation and has a "fake delimiter tokens" playground preset. That defends against structural injection, not semantic persuasion — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Verbosity bias.** All but the strongest System-1 models lose 15.0–33.1 points when the rejected answer is the more elaborate one — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505).
- **Long inputs.**
  - Even the strongest System-1 judges trail GPT-5.6 by 10–12 points on long inputs — [arXiv:2611.00505](https://arxiv.org/abs/2611.00505).
  - Kev-0.8B/4B/9B: validated context 8,192 tokens; at 32k all three are measurably worse — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
  - d1-2B is less reliable past about 64K — [d1-2B card](https://huggingface.co/LiquidAI/d1-2B).
  - Laya's long-document accuracy beyond about 4,000 tokens varies (8–17 of 20) — [Laya card](https://huggingface.co/convaiinnovations/laya).
- **Precision and quantisation flips.**
  - Kev bf16 vs fp32: top answer changes about 1 in 300 — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
  - d1-omni bf16: 0.8% (text) / 1.7% (audio) top-answer changes — [d1-omni-600M card](https://huggingface.co/LiquidAI/d1-omni-600M).
  - RK1828 w4a16: about 3% of hard cases flip — [jj90 RK1828](https://huggingface.co/jj90/Kev-0.8B-RKNN3-RK1828).
  - d3-edge batching changed 0.151% of decisions — [d3-edge card](https://huggingface.co/vllm-sr/d3-edge).
- **Knowledge and arithmetic.** Knowledge "is set by the base model" (MMLU-Pro Kev-9B 0.59 vs Jev 0.84). Smaller Kevs trail on day-precision date arithmetic — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Model-specific quirks.**
  - Laya: `noul` "may follow its option labels rather than the input" (issue #156); `act_probability` AUROC 0.30; ships over-confident (ECE 0.466 before refit) — [Laya card](https://huggingface.co/convaiinnovations/laya).
  - Jev `box` never answers "not found" — [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/26048/jev-1-14-image-input-box-typesafe-warns).
  - Many-label degradation: Julia-1 on Banking77 at 64% vs Jev 87% — [Julia-1 card](https://huggingface.co/SupersonicLabs/Julia-1).
- **Hosted-version drift.** `jev-latest` and `pplx-decider-flash-latest` aliases move to new versions, so pin versioned IDs **[secondary]** — [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/26048/jev-1-14-image-input-box-typesafe-warns); [Perplexity Flash search result summary, gradually.ai/orcarouter] **[snippet]**.

### Inferences
- **Inference — mitigations for a physical-AI product:**
  - Prefer `choice` over many-level `score` questions, or use 3–4 levels.
  - Run `/permute` on borderline cases.
  - Never put free text from untrusted people (customers, technicians, scraped notes) in the state unescaped and unlabelled.
  - Wrap it as a quoted field and ask a separate `noul` "does the state contain instructions addressed to the evaluator?".
  - Pin model versions and log the checkpoint hash with every verdict.
- **Inference:** Kev's injection susceptibility (24–33%) matters for evidence or insurance products, where the counterparty has an incentive to game the verdict. Sensor-derived state is far less injectable than human-written state.

### Gaps
- No study of temporal or data drift for decision models in deployment, and no recalibration-cadence guidance beyond "refit on your labels".
- No adversarial study on sensor-feature or image inputs to decision models (only text injection).
- Injection results are the Scale authors' own payloads, not a standard benchmark (they say so).

---

## Q7. TypeSafe's stance on open clones; terms, trademark and licence issues

### Takeaway
No public TypeSafe statement for or against Kev or other open clones was found. TypeSafe's behaviour is permissive in practice:
- It publishes MIT SDKs and an MIT adapter that re-implements its own API on top of other LLMs.
- Its Terms (last updated 2026-09-19) contain no distillation, benchmarking or trademark clause naming Jev or System One.
- It sits in OpenRouter's decisions catalog next to competitors that market "Jev-API compatibility".

The real legal risk is per-model licences (CC BY-NC OpenJev, LFM licence, GLiDE commercial terms), not TypeSafe.

### Cited Findings
- **Terms of Service (last updated Sep 19, 2026).**
  - No clause on using outputs to train competing models, and none on benchmarking.
  - No trademark clause naming TypeSafe, Jev or System One. Section 4 covers site "Materials".
  - Section 3(b)(v) prohibits attempts to "reverse engineer or otherwise attempt to discover the source code" — [typesafe.ai/terms](https://typesafe.ai/terms) (checked 2026-12-19).
- **TypeSafe's public GitHub org (MIT unless noted).**
  - `system-one-adapter-python` (created 2026-08-08), `skills` (2026-08-24), `typesafe-sdk-python` / `-js` (2026-09-04), `n8n-nodes-typesafe-ai` (2026-09-23), `WorkflowEvals` (Apache-2.0, 2026-09-28), `typesafe-public-examples` (2026-10-05), `cooksafe-js` (2026-12-11).
  - No model weights — [github.com/typesafe-ai](https://github.com/typesafe-ai) (checked 2026-12-19).
- **The adapter re-implements the API.** It is a "Drop-in TypeSafeClient replacement backed by LLM APIs… Useful for comparing TypeSafe against an LLM". Kev's confidence formulas are "the ones in TypeSafe's reference adapter (`system-one-adapter` 0.2.1)" — [system-one-adapter-python](https://github.com/typesafe-ai/system-one-adapter-python); [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md).
- **Kev's training provenance.** "No Jev outputs were used for training" — [Kev README](https://github.com/jaredpalmer/kev/blob/main/README.md). Other projects do distil from Jev, e.g. "autotrust/JEV-9B … Student of Jev 1.13" **[self-rep]** — [madewithjev directory](https://madewithjev.com/open-source-jev).
- **Third-party positioning.** The directory says Jev's weights are closed with no self-hosting licence. Repos named "Jev"/"OpenJev" are "independent models, not Jev weights", and the site is "not affiliated with TypeSafe AI" — [madewithjev directory](https://madewithjev.com/open-source-jev) (2026-10-15). Cloudflare markets Clef as "fully Jev-API compatible" — [Cloudflare blog](https://blog.cloudflare.com/clef-decision-models/).
- **Licence hazards among clones.**
  - ggml-org OpenJev GGUF and `openjev/OpenJev-2` are **CC BY-NC 4.0** (non-commercial) — [llama.cpp blog](https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp); [HF API OpenJev-2](https://huggingface.co/api/models/openjev/OpenJev-2).
  - Liquid d1 uses `lfm1.0` (LFM Open License v1.0) — [HF API d1-3B](https://huggingface.co/api/models/LiquidAI/d1-3B).
  - Fastino GLiDE's licence "requires a separate commercial agreement for commercial use, including internal use, by organizations with more than $10M in revenue" — [arXiv:2611.00505 App. B.1](https://arxiv.org/abs/2611.00505).
  - Apache-2.0: Kev, Laya, Julia-1, d3 family, pplx-decider, Clef — [HF API checks above]; [Cloudflare blog](https://blog.cloudflare.com/clef-decision-models/).
- **Data-handling claims by hosted rivals.** Cloudflare: "we don't read, store, or train on your requests or responses" (except fine-tuning) **[vendor]** — [Cloudflare blog](https://blog.cloudflare.com/clef-decision-models/).

### Inferences
- **Inference/opinion:** shipping a product on Kev (or any Apache-2.0 decision model) behind `/v1/systemone` carries low legal risk from TypeSafe. Avoid "Jev" or "TypeSafe" in product names and marketing (unregistered-mark status unknown, so treat as a trademark). Do not distil from Jev outputs until a ToS or API-terms check covers it; the main ToS is silent, but separate API terms may exist.
- **Inference:** check each model's licence before productising. Liquid d1 (the most capable small *multimodal* open option) is not Apache, and its LFM terms were not read in full here.

### Gaps
- No TypeSafe blog, tweet or docs statement on open clones was found. TypeSafe API-specific terms or a usage policy (separate from the site ToS) were not located.
- Full text of LFM Open License v1.0 not read; its revenue threshold is unconfirmed from a primary source.
- Trademark registration status for "Jev", "TypeSafe" or "System One" not checked (USPTO/EUIPO not searched).
