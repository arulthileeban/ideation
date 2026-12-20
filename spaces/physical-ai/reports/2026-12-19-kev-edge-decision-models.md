# Kev is real and runs on 4–8 GB edge boards, but its edge is privacy, offline operation and auditable verdicts, not cost or speed: build evidence products, not control loops

- **Space:** physical-ai
- **Date:** 2026-12-19
- **Type:** technical deep dive
- **Status:** draft

**Imported desk research, added 2026-12-19 and filed without re-verification. Many measurements are community or self-reported and the Evidence table marks them. Rankings and recommendations are opinion. Shortlist, park and reject calls belong to the repo owner.**

Kev exists roughly as described, and Kev-0.8B runs in about 1–4 GB on CPU-class hardware at roughly 0.2–3 s per request. That fits verdicts on the scale of seconds to minutes (loss evidence, care check-ins, handover verdicts). It does not fit near-real-time position integrity. Out of domain it is too weak to trust without fine-tuning on your own labels.

## Summary

- **Kev exists, and most of your background holds, with five corrections.**
  - Repo, author, Apache-2.0 licence, September 2026 release, sizes, Qwen3.5 bases and `/v1/systemone` compatibility are all confirmed (E01, E03, E04).\[1\]\[2\]\[3\]
  - **"Yes/no" is called `noul`.** It returns only P(yes). `confidence` is a rescaled max-probability, not an accuracy (E03, E06).\[4\]\[5\]
  - **The 27B is built on Qwen3.8-27B, not Qwen3.5** (E04).\[1\]\[6\]\[7\]
  - **The 4B's memory figure varies by source.** The card says a 24 GB GPU (about 16 GB free, 14.3 GB resident) or a 32 GB Mac. A 12 GB figure appears only in a release table (E03, E07).\[3\]\[6\]\[8\]
  - **GGUF no longer needs a fork.** Upstream llama.cpp merged native `/v1/systemone` support for Kev on 2026-10-02 (E09).\[9\]\[10\]\[11\]\[12\]
  - **Kev is text/JSON only.** Hosted Jev takes images in preview (E03, E25).\[3\]\[13\]
- **Capability: workable on edge hardware, but only with your own labels.** Palmer's launch post reports that one pass over 5,219 labelled consumer complaints lifted held-out accuracy from 80% to 90%, while "a few hundred examples can produce a gain too small to distinguish from noise" (E42).
  - Measured Kev-0.8B: about 2.1 GB footprint and 45–206 ms on an M4 Pro (MLX) (E07). About 0.6–2 s per single question on M1 CPU in Docker, needing 4 GB (E06). About 0.63 s per question on a Galaxy S26 GPU, throttling under sustained load (E13).\[4\]\[5\]\[14\]
  - Raspberry Pi 5, Jetson Orin Nano, RK3588 and QCS6490 numbers for Kev are **unknown**. Proxies suggest about 0.6–3 s per request (E14, E16, E18).
  - Out of domain, Kev-0.8B scores 0.652, against 0.817 for Kev-4B and 0.857 for Jev. It is near chance on knowledge and date arithmetic. Its probabilities are "advisory" outside the training distribution (E02, E03).\[2\]
- **Strategy: the moat is the local, timestamped verdict, not the model.**
  - Per-call cloud cost is not a reason to go local. Jev costs $0.042 per million input tokens, about $0.013 per 1,000 typical 300-token decisions (E23).\[15\]\[16\]\[17\]
  - Local wins only where data cannot leave the site (care, homes), there is no link (vessels, basements, remote sites), or you need a verdict computed at the moment of the event for evidence.
  - Decision models are already a commodity layer: llama.cpp, Liquid AI's d1 (with vision and audio) and phone libraries all speak the same API (E09, E20, E21, E22).\[12\]\[18\]
  - Rank 1 (opinion): an escape-of-water loss-evidence box for builders' risk and commercial property.
  - Do not use Kev for idea 3's real-time spoof detection. Use it only as a 1 Hz-or-slower annunciator layered over classical estimators (E40).

## Question

Does a small local judgement model like Kev create physical-AI product opportunities that cloud models or plain classifiers cannot serve? Specifically:

- what Kev 0.8B/4B can do on edge hardware;
- how mature and risky the project is;
- when it beats the alternatives;
- where "local + low memory + calibrated verdict" is a real buying reason;
- who already ships this;
- how it fits the three candidate ideas (loss evidence layer, counter verdict station, position trust layer);
- which concrete products to test first.

## Findings

### 0. Background check (claim by claim)

| # | Your claim | Verdict | What the sources say |
|---|---|---|---|
| 1 | github.com/jaredpalmer/kev, Apache-2.0, Sept 2026, Jared Palmer; decision model, no text; `state` + typed questions; JSON with calibrated probabilities and confidence | **Confirmed, with corrections** | 0.5B prototype trained 2026-09-17 (E43); Kev 1.0 published 2026-09-24 (E01); 27B v2 on 2026-09-30 (E04). Types are `choice`, `score` and `noul` (P(yes) only). `confidence` = (p_max − 1/K)/(1 − 1/K) (E06). The adapter and head are Apache-2.0; datasets carry their own licences (E01).\[2\]\[5\]\[7\]\[19\] |
| 2 | Same POST /v1/systemone API as Jev; SDK works by changing the endpoint | **Confirmed (author claim)** | Cards say the TypeSafe SDK works "unchanged" with `base_url` pointed at the local server (E01, E03).\[2\]\[3\] Third parties recommend conformance-testing before claiming equivalence (E27).\[6\]\[20\] |
| 3 | 0.8B/4B/9B = LoRA + pointer head on frozen Qwen3.5; 27B full fine-tune | **Partly confirmed** | Small sizes confirmed (LoRA r=16 + pointer head) (E01, E03).\[2\]\[3\] The 27B fine-tunes every weight of **Qwen3.8-27B** (post-trained), 51 GB of bf16 weights; its v1 was an adapter (E04).\[7\]\[21\]\[22\] |
| 4 | 0.8B: GGUF Q8_0 814 MB, F16 1.52 GB, ~4 GB RAM in Docker; M1 CPU 0.6–2 s; 4B needs 12 GB GPU or 32 GB Mac | **Partly confirmed** | Q8_0 is 812 MB (ggml-org) or 814 MB (espetro); BF16 is 1.52 GB (E08, E10).\[11\]\[23\] Docker: 4 GB limit works (3.516 GiB used), 3.5 GB is OOM-killed (E06). M1 timings (Asahi Linux, not macOS): 591–624 ms for one question at 4 threads; 1.76–2.07 s at default threads; 2.07–3.73 s for 5 questions (E06).\[5\] 4B: see the Summary; the 12 GB figure is not the card's (E03, E07).\[3\]\[8\] |
| 5 | Official Python server (CUDA, ROCm, MLX, CPU) and Docker; GGUF needs a community fork; no official Ollama tag | **Partly contradicted** | The server supports CUDA/ROCm/MLX/CPU (E29).\[22\]\[24\] Docker images are community-built (E06, E30).\[5\]\[25\] Since llama.cpp PR #29818 (merged 2026-10-02), stock llama-server serves Kev GGUFs at `/v1/systemone` (E09);\[11\]\[12\] the fork (espetro) predates that (E10).\[26\] No Ollama library tag was found; Ollama can pull the GGUF, but no source shows Ollama serving `/v1/systemone` (E08, E33).\[8\]\[11\] "Ollaya" is a different runtime (E44).\[27\] |
| 6 | Dev accuracy 0.8B 0.648, 4B 0.817, Jev 0.857, 27B 0.851; not controlled | **Confirmed, minor drift** | The README at commit f153596 gives 0.648 / 0.817 / 0.857 and a "not controlled" caveat (E06).\[5\] The current 0.8B card gives 0.652 (E02).\[2\] For the 27B, a README-derived table shows 0.851 dev, while the release page shows 0.848 dev / 0.896 locked test (E05).\[6\]\[28\] |

### 1. Capability reality check

**What it does.**
- One forward pass over the state plus each question row. No tokens are generated (E01, E12).\[2\]\[29\]\[30\]
- English only. Validated context is 8,192 tokens for 0.8B/4B/9B (E03).\[3\]
- In llama.cpp the state prefix is shared across questions within one request, up to the slot count. Nothing is reused across requests for Qwen3.5. A sensor loop that re-sends the same state therefore pays full prefill every time (E12).\[30\]

**Measured Kev numbers (all community unless noted):**

| Platform | Kev result | Source type |
|---|---|---|
| Apple M4 Pro, MLX | 0.8B: 2.1 GB footprint (3.1 GB peak), 205.7 ms first / 45 ms repeat; 4B: 8.6 GB (15.6 GB peak), 1,200.9 / 262.1 ms (E07)\[14\] | Single community test |
| Apple M5, bf16 | 0.8B: ~0.33 s for a five-question request in bf16 on the torch path, where DeltaNet has no MPS kernels (E02); Palmer's launch post gives 149 ms for new text on a 32 GB M5 via MLX, and 721 ms (136 ms cached) for five questions on Kev-4B (E42) | Author |
| Apple M1, Linux CPU, Docker | 0.6–2 s per question; 4 GB RAM; bf16 is 7.6× slower than fp32 on M1 (E06)\[5\] | Single community test |
| Samsung Galaxy S26, LiteRT | 0.8B GPU (fp32 precision): 630 ms per ~130-token row; 3.15 s for 5 questions; CPU: 1.84 s per row; throttles within ~10 s; 4B killed by the low-memory killer (E13)\[4\] | Single community port |
| Contended 16-core x86 CPU, llama.cpp Q8_0 | 70 → 437 tokens took 431 ms → 3,246 ms (absolute numbers inflated by load; ratios meaningful) (E12) | Community\[30\] |
| Laptop, Python MLX | 0.8B "fast (≤0.2 s)" but "too weak" on the tester's data (E33) | Community\[31\] |
| Raspberry Pi 5 8 GB, Jetson Orin Nano, RK3588, QCS6490 | **Unknown.** RKNN ports for RK3588/RK1828 exist (RK1828 NPU memory 802 MB) with no published latency (E15).\[32\]\[33\] ZETIC's Jetson bench lists Kev-4B but has no robot-frame result (E19). | —\[34\] |
| Power (any board) | **Unknown** for Kev | — |

**Proxy estimates (not Kev; comparable ~0.6–1B Qwen-class prefill):**

| Board | Published proxy | Implied Kev-0.8B request (≈150–400 tokens) — *estimate* |
|---|---|---|
| Raspberry Pi 5 8 GB (CPU) | Qwen3.5-0.8B prefill 83.7 tok/s at pp512 (E16); llama.cpp reads ~96 tok/s using 1.7 GB (E17) | ~1.5–5 s; 1.5–2 GB RAM\[35\]\[36\] |
| RK3588 (NPU, RKLLM) | Qwen3.5-0.8B w8a8: TTFT 587.74 ms for 128 tokens, 1,039.66 MB (vendor) (E14); NPU prefill energy example 15.9 J → 2.4 J for 100 tokens (E34) | ~0.6–1.5 s if the pointer head is ported (the RKNN port runs it on CPU) (E15)\[32\]\[37\]\[38\] |
| QCS6490 (Hexagon) | Qwen3-0.6B w4a16 1,555 tok/s prefill; Llama 3.2 1B 1,024 tok/s, TTFT 125 ms per 128 tokens; per-graph profile, not end-to-end (E18) | ~0.15–0.5 s, but no Kev QNN export exists\[39\]\[40\] |
| Jetson Orin Nano 8 GB | No Kev data. Liquid's d1-3B: 384px image question 202 ms, 3.4k-token state 1,640 ms (vendor via secondary) (E20) | ~0.2–1 s GPU (assumption)\[41\] |
| Phones | Kev-0.8B 0.63 s per row on GPU (E13);\[4\] d1-2B Q4_K_M 464 ms on a Pixel 8a (E21) | 0.5–3 s; throttling\[18\] |

**Quantisation.** No source publishes full-suite accuracy or ECE for Kev at Q4/Q8. Agreement data:

- **Kev, Q8_0 (fork):** max probability delta 0.011 against the Python reference, 0 argmax flips; F16 0.0005 (E10).\[26\]
- **Kev, Q4_K_M imatrix:** 0 flips on 17 probes, mean |Δp| 0.022, max 0.091 (E10).\[23\]
- **Kev, Q4 vs Q8:** agreed on 232/240 requests (96.7%) (E11).\[42\]
- **Kev, served bf16 (4B):** within 0.017 of fp32 (E03).\[3\]
- **Kev, LiteRT fp16 (0.8B):** max Δ 0.0104; fp16 GPU precision gives NaN on 18/393 rows (E13).\[4\]
- **Proxy, Jev-style Qwen3.5-2B:** Q8_0 99.4% same decision; Q4_K_M 94.4% agreement at unchanged accuracy (E35).\[43\]\[44\]
- **Proxy, Clef-head Qwen3.5-2B:** Q4 costs 1.4 pp with slightly better ECE (E36).\[45\]

Reading: Q8_0 is effectively lossless; Q4_K_M flips about 3–6% of decisions. Re-fit the temperature after quantising (opinion).

**Calibration on new domains.**
- Kev-0.8B raw out-of-domain: confident errors (p ≥ 0.9 and wrong) 9.9%, Brier 0.499. The shipped temperature T = 2.41 cuts confident errors to 0.3% and ECE to 0.054 without changing any answer (E02).\[2\]
- Coverage at ≤5% error is only 0.23 for 0.8B, against 0.54 for 4B and 0.70 for Jev. On the test split, with the 5%-error threshold set on dev data, Palmer's launch post reports Kev-0.8B automating 15% of decisions at 5.4% error, against 31% at 3.5% for Kev-4B and 54% at 5.5% for Kev-27B (E42).
- The author says to refit the temperature on your own labelled sample (`kev.calibrate`) before setting thresholds (E03).\[3\]
- Independent preprints on Jev-like models report lenient judging and ordinal-scale bias. Titles only were checked (E41).\[46\]\[47\]

**Text-only pipeline.** Kev takes text or JSON (E03), so perception must produce the `state`:\[3\]
- Vision: detector or classifier. ResNet18 runs in 4.09 ms on the RK3588 NPU (E45).\[48\]
- Audio events, vibration features, gas and flow thresholds: classical DSP or TinyML.
- Pipeline estimate: Kev-0.8B Q8 (~1–1.7 GB) plus one small vision model (~0.1–0.5 GB, assumption) plus OS fits a 4 GB board. Latency is dominated by Kev prefill (seconds), not perception (milliseconds).
- If you need images in the decision itself, the alternatives are Liquid d1-3B (text+image; ~6.2 GB bf16) or d1-omni-600M (text+image or text+audio, experimental). Both are under the LFM Open License, which has a US$10M revenue threshold (E20).\[41\]

### 2. Maturity and risk

- **Activity.**
  - Repo counts conflict between two same-day fetches: 4.5k stars / 242 forks / 7 issues / 8 PRs in one, 10.9k / 768 / 28 / 22 in the other (E31).\[2\]\[21\]
  - The contributor count could not be retrieved (unknown).
  - Kev-4B: 7,735 downloads last month, 14 quantisations, 12 adapters (E03).\[3\]
  - Cadence: Kev 1.0 shipped 1–2 weeks after Jev's 2026-09-15 launch (E01, E04, E26).\[2\]\[7\]\[49\] No 2026-11/12 release was found (unknown whether one exists).
- **Single-maintainer risk.** High. Everything is authored by one person, and the full 27B corpus is private (E04, E42).\[50\]
- **Fork dependence.** Now low: upstream llama.cpp covers Kev, as do phone bindings (llama.rn) and a C library (kneejerk) (E09, E21, E22).\[12\] Qwen3.5's DeltaNet layers still lack fast MPS kernels (E02), and NPU paths need custom ports (E15).\[2\]\[18\]\[32\]\[51\]\[52\]
- **Licence.**
  - Kev adapters: Apache-2.0 (E01).\[2\]
  - Qwen3.5 bases: Apache-2.0, confirmed on the Kev cards and the Qwen3.5-4B LICENSE file (E32).\[2\]\[53\] I did not open the Base repo pages directly.
  - Training datasets carry their own licences (E01).\[2\]
- **TypeSafe's posture.**
  - No public TypeSafe statement endorsing or opposing Kev was found (E27).
  - TypeSafe's SDKs are MIT and the API is publicly documented.\[54\]\[55\] Third parties treat "Jev"/"TypeSafe" as trademarks and use nominative-use disclaimers (E27).\[56\]\[57\]
  - Risk (opinion): TypeSafe could change the API in later versions, but cannot revoke a local server. Pin SDK versions and avoid "Jev" in product names.
- **Intended use.**
  - The 4B card excludes fully automated legal, medical or financial decisions about people without human review (E03).\[3\]
  - The 0.5B prototype card excludes production decisions affecting people (E43).\[19\]

### 3. Alternatives: when a local decision model wins

| Option | Cost per decision | Latency | Privacy / offline | Wins when |
|---|---|---|---|---|
| TinyML / fine-tuned small classifier | ≈$0 marginal; MCU-class BOM | ms | Full | Fixed label set, lots of labels, battery. **Default for single-signal events** (leak yes/no, glass break). |
| Rules engine | ≈$0 | µs–ms | Full | Thresholds plus explicit policy; auditors want determinism. |
| Kev-0.8B/4B local | ≈$0 marginal; needs a 4–8 GB board; L4 GPU serving cost $3.54 per 1M requests (author) (E42)\[50\] | 0.2–3 s on edge (E06, E07, E13)\[4\]\[5\]\[14\] | Full; works offline | Multi-signal, policy-shaped judgements over text/JSON with changing rubrics; you need probabilities to route to humans; data cannot leave. |
| Small LLM + constrained JSON (Qwen3.5-0.8B, Gemma, Phi, LFM2, SmolLM) | ≈$0 | Prefill + generation (Pi 5 Qwen3.5-0.8B gen ~10.5 tok/s (E17)) | Full | You need free-text notes as well. Decision models skip generation and parse errors (E12). |
| Liquid d1-3B / d1-omni-600M local | ≈$0; LFM licence threshold | 202 ms per image question on Orin Nano (vendor) (E20) | Full | You want image/audio in the decision; revenue under the licence threshold.\[41\] |
| Cloud Jev | $0.042 per million input tokens (≈$0.0000126 per 300-token call); 50% off 1.16 until 2026-12-31 (E23)\[16\] | 70–500 ms (vendor) (E24) + network\[16\]\[49\] | Data leaves the site; needs a link | Connected sites, highest accuracy (0.857 out-of-domain) (E02), images (E25).\[2\]\[15\]\[49\] |

Bottom line (opinion): Kev never wins on cost against Jev. It wins on **no link**, **no data egress** and **evidence integrity**, and only once fine-tuned. Jared Palmer's "Introducing Kev" post says "a small Kev-4B fine-tuning run costs about $1 in GPU time, excluding data generation and evaluation" (E42).

### 4. Where "local + low memory + calibrated verdict" is a real buying reason

| Driver | Buyer | Decision | Frequency | Cost of a wrong call | Today |
|---|---|---|---|---|---|
| Battery / cost | — | — | — | — | Per-call cloud cost is negligible (E23). Kev on a Pi draws watts (power unknown), so battery favours TinyML. **Not a Kev reason.** |
| Regulation / residency | EU property insurers, care operators | Same as the care and insurance rows | — | — | EU-hosted decision APIs already exist (E27), and TypeSafe's pricing page offers "Zero data retention", a "BAA for HIPAA workloads" and US-only processing at api.us.typesafe.ai at 1.1× the model rate (E23), so residency alone is a weak reason. Local adds "never transmitted". |
| No connectivity | Builders'-risk insurers, contractors (basements, risers) | "Is this a real escape-of-water event, and is the evidence complete?" | Continuous; events rare | Large: Shepherd CEO Justin Levine told ENR (2026-06-25) that Brickeye projects "can see water-damage deductibles reduced by 50% or more", and Zurich NA's Matt Wagner called such controls "the difference between a $2 million water-damage deductible and a $1 million deductible" (E39) | Flow sensors, shut-off valves, Brickeye-type platforms (E39) |
| Privacy | Home-care agencies, families | "Does this night pattern need a check now?" (score) | Every 5–15 min, overnight | Missed fall vs alarm fatigue | Radar and camera monitors (incumbents not researched here) |
| Evidence integrity | Commercial property insurers | "Loss type, onset time, mitigation done?" | Per event | Claims leakage; Amica (Insurance Journal, 2026-10-09) says "1 in 60 policyholders has a non-weather water loss every year, with the average claim exceeding $21,000", and gives Flume monitors free in CA, CT and RI (E37) | LeakBot, Flume, Ting (E37, E38, E47) |
| No connectivity / cost of satellite link | Vessel operators, remote sites | "Bilge or engine-room anomaly: escalate?" | Minutes | Flooding | Alarm panels (not researched) |
| Latency | Drones/robots | "Trust this position source?" | 1–50 Hz | Flyaway | Classical estimators; GNSS interference probes (E40). Kev too slow for the inner loop. |

### 5. Who already ships this

- **No physical product publicly using Kev or Jev was found (unknown).**
- **Kev ports:** LiteRT (Android), RKNN (RK3588/RK1828), llama.rn, kneejerk (E13, E15, E21, E22).\[4\]\[33\]\[58\]
- **Decision-model infrastructure:**
  - llama.cpp `/v1/systemone` (E09);\[10\]\[12\]
  - ZETIC's ixian-bench measuring decision models on Jetson for "safety judgment" and "success detection" (vendor-run; d1-omni-600M at 271 ms / 4.7 GB on AGX Orin) (E19);\[34\]
  - Liquid AI's d1 marketed "from Jetson to the data center", with an NVIDIA Jetson AI Lab page (E20).\[41\]
- **Chip vendors:** Rockchip RKLLM lists Qwen3.5-0.8B (E14); Qualcomm AI Hub paths exist for small Qwen models (E18). Neither ships a decision head.\[37\]
- **Insurance sensing incumbents:**
  - LeakBot: $5/month; vendor claims about 60% fewer pressurised-side claims, which a critique recomputes as about 36% overall (E38);\[59\]\[60\]
  - Flume via Amica (E37);\[61\]
  - Nationwide's LeakBot + Ting programme (E47).\[62\]
  - None sells a judged evidence record (opinion: this is the gap).

### 6. Fit to the three ideas

- **(1) Loss evidence layer — good fit.**
  - On-device decisions: event class (`choice`: pressurised leak / drainage / condensation / sensor fault); "evidence sufficient for FNOL?" (`noul`); severity (`score`).
  - Latency of 1–5 s is fine.
  - Needs the cloud or a human: coverage determination, payment, and anything adjudicating a person's claim (E03).\[3\]
- **(2) Counter verdict — partial fit.**
  - Kev can apply a store's acceptance policy to measured attributes (`choice`: accept/refer/decline; `score`: grade). Latency is fine.
  - Weak "must be local" reason: stores are online and Jev is cheap (E23).
  - Human final say on value and fraud. Price lookups need the cloud.
- **(3) Position trust — poor fit for the core.**
  - Classical detection already runs on RK3588-class companions: over 96% detection at 0.5 m/s drift, about 3% false alarms, with a 10–15 s window (E40).\[63\]
  - Kev's 0.6–3 s is acceptable only for a ≤1 Hz annunciator (`choice`: trusted / degraded / suspected spoof) and for post-flight evidence.
  - No flight-control authority without certification.

### 7. Product concepts (ranked, opinion)

| Rank | Product | Buyer and workflow | Decision and typed questions | Sensors and upstream models | Hardware and BOM (*estimate*) | Latency budget | Why local | Incumbents | Liability limits | Cheapest first test |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **Escape-of-water evidence box** | Builders'-risk / commercial property insurer; contractor installs; insurer gets a signed event record | `choice` cause; `noul` "evidence complete"; `score` severity; `noul` "mitigation observed" | Ultrasonic flow, acoustic leak, temperature/humidity, optional still camera → DSP/TinyML → JSON state | Pi 5 4–8 GB or RK3588 + sensors + LTE-M; ~$180–320 | ≤10 s | Basements lack a link; verdict signed at event time | Brickeye-type platforms, LeakBot, Flume (E37–E39) | Advisory record only; no auto shut-off decisions by Kev; valves stay on rules | Replay 200 labelled historical leak logs through Kev-4B Q4 vs a rules baseline; measure agreement with adjusters |
| 2 | **Night-check care monitor** | Home-care agency; caregiver paged only on high scores | `score` "needs check" (0–3); `choice` event type | mmWave presence/respiration, door contacts, audio-event classifier (no raw audio kept) | RK3588 or Pi 5 + radar; ~$150–250 | ≤30 s | No audio or video leaves the home | Radar and camera monitors (not researched) | Not a medical device; no diagnosis; human responds | 2-week pilot with 5 homes; compare pages against caregiver logs |
| 3 | **Vessel / remote-asset watchkeeper** | Small-fleet operator; satellite link is costly or intermittent | `noul` escalate; `choice` subsystem; `score` urgency | Bilge float/level, vibration RMS, temperature, gas → thresholds | Pi 5 + I/O HAT; ~$200–350 | ≤60 s | Offline at sea | Alarm panels | Advisory; class rules govern alarms | Bench test with recorded engine-room logs |
| 4 | **Counter verdict station** | Pawn / trade-in clerk; tablet shows the verdict and reasons | `choice` accept/refer/decline; `score` condition grade; `noul` "policy exception" | Scale, camera + defect detector, serial/IMEI lookup → JSON | Phone/tablet or RK3588 kiosk; ~$300–600 | ≤3 s | Customer PII stays in store; works during outages | Manual grading guides | Human sets price; no automated fraud accusation | Shadow 300 trade-ins with Jev (cloud) first; port to Kev if it agrees |
| 5 | **Position-trust annunciator** | Drone operator / robot fleet; flags and logs, no control | `choice` trusted / degraded / spoof-suspected | GNSS raw, IMU, baro, visual odometry → factor-graph residuals (E40) | RK3588 companion; ~$120–200 incremental | 1 s | No link in the field; forensic log | GNSS interference probes (E40) | No flight-control authority without certification | Replay public spoofing datasets; compare against residual thresholds |
| 6 | **Pet / room monitor** | Consumer | `score` distress | Audio event + camera | Phone/hub; ~$60–120 | ≤10 s | Privacy | Many cameras | Low stakes | Low willingness to pay (opinion); deprioritise |

Why this order (opinion):
- #1 has a buyer who already pays for sensors and gives discounts (E39), a measurable claims outcome (E37, E38), and a real no-link reason.
- #2 has the strongest privacy reason, but sales cycles are slow.
- #4 and #5 are better served by Jev or classical estimators today.

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| E01. Kev-0.8B: LoRA r=16 (11.3M) + pointer head on Qwen3.5-0.8B-Base; serves /v1/systemone; Apache-2.0 adapter/head; Kev 1.0 published 2026-09-24\[2\] | https://github.com/jaredpalmer/kev/blob/main/docs/model-cards/kev-0.8b.md | 2026-09-24 / 2026-12-19 | Primary, author |
| E02. 0.8B in-distribution 0.825, out-of-domain 0.652, Brier 0.499, confident errors 9.9% → 0.3% at T = 2.41, coverage 0.23, MMLU 0.42, deadline 0.38; ~0.33 s on M5; no MPS DeltaNet kernels\[2\] | Same as E01 | 2026-09-24 / 2026-12-19 | Primary, self-reported; Jev comparison not controlled |
| E03. Kev-4B: 24 GB GPU or 32 GB Mac; ~16 GB free; 14.3 GB resident; types choice/score/noul; English; 8,192 validated; out-of-domain 0.817 vs Jev 0.857; locked 0.838; refit temperature; out-of-scope uses; no Jev outputs used; 7,735 monthly downloads\[3\] | https://huggingface.co/jaredpalmer/kev-4b | 2026-09-24 / 2026-12-19 | Primary, self-reported |
| E04. Kev-27B v2: full fine-tune of Qwen3.8-27B, 51 GB, 80 GB GPU, released 2026-09-30\[7\]\[21\]\[64\] | https://github.com/jaredpalmer/kev/blob/main/docs/model-cards/kev-27b.md ; https://github.com/jaredpalmer/kev/releases | 2026-09-30 / 2026-12-19 | Primary |
| E05. 27B out-of-domain 0.848 dev / 0.896 test (release page) vs 0.851 / 0.889 (README-derived review)\[6\]\[28\] | https://github.com/jaredpalmer/kev/releases/tag/kev-family ; https://andrew.ooo/posts/kev-review-open-source-jev-decision-models-qwen/ | 2026 (date not shown) / 2026-12-19 | Primary vs secondary; conflict unresolved |
| E06. README f153596: 0.648 / 0.817 / 0.857, "not controlled"; Docker 4 GB OK (3.516 GiB), 3.5 GB OOM; M1 CPU 591–624 ms (4 threads), 1.76–2.07 s default, 5 questions 2.07–3.73 s; confidence formula\[5\] | https://dev.classmethod.jp/en/articles/kev-oss-jev-compatible-docker/ | 2026-09-27 / 2026-12-19 | Single community test; Asahi Linux |
| E07. M4 Pro MLX: 0.8B 2.1 GB, 205.7 / 45 ms; 4B 8.6 GB, 1,200.9 / 262.1 ms; 9B 17.4 GB; "release table says 12 GB" for 4B\[8\]\[14\] | https://dev.classmethod.jp/en/articles/kev-oss-jev-compatible-mlx-mac/ ; https://modelfit.io/blog/kev-open-decision-models-mac-memory-requirements/ | 2026 / 2026-12-19 | Community; single machine |
| E08. ggml-org Kev-0.8B GGUF: Q8_0 812 MB, BF16 1.52 GB; `ollama run hf.co/...` snippet\[11\] | https://huggingface.co/ggml-org/Kev-0.8B-GGUF | 2026-10 / 2026-12-19 | Primary (converter) |
| E09. llama.cpp PR #29818 adds /v1/systemone (Kev, Laya, Julia-1, lev, OpenJev); merged 2026-10-02\[12\] | https://github.com/ggml-org/llama.cpp/pull/29818 ; https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp | 2026-10-02 / 2026-12-19 | Primary\[10\] |
| E10. Fork builds: Q8_0 814 MB; Q8_0 max Δ 0.011, F16 0.0005, 0 flips; demo Q4_K_M 466 MB, 0 flips / 17 probes, mean 0.022, max 0.091\[23\]\[26\] | https://github.com/romerox3/llama.cpp ; https://huggingface.co/espetro/kev-0.8b-demo-gguf | 2026 / 2026-12-19 | Community; tiny probe sets |
| E11. Kev-0.8B Q4 vs Q8 agreed on 232/240 requests\[42\] | https://huggingface.co/strangelab/Kev-0.8B-Q4_K_M-GGUF | 2026 / 2026-12-19 | Community, single source |
| E12. llama.cpp Kev-0.8B CPU: prefix shared within a request up to slots; no cross-request reuse; 70 → 437 tokens = 431 → 3,246 ms on a loaded CPU | https://ai.thesatyajit.com/articles/llamacpp-decision-models | 2026-10-06 / 2026-12-19 | Community; contended host |
| E13. Galaxy S26 LiteRT Kev-0.8B: GPU 630 ms per row, 3.15 s for 5 questions; CPU 1.84 s; throttling; Δ 0.0104; fp16 NaN 18/393; 4B killed by the low-memory killer\[4\] | https://huggingface.co/litert-community/Kev-0.8B-LiteRT | 2026-10-03 / 2026-12-19 | Single community port (via research subagent) |
| E14. RK3588 RKLLM Qwen3.5-0.8B w8a8: TTFT 587.74 ms at seqlen 128, 1,039.66 MB | https://github.com/airockchip/rknn-llm/blob/main/benchmark.md | 2026 / 2026-12-19 | Vendor; proxy (not Kev) |
| E15. Kev RKNN ports (RK3588, head on CPU; RK1828 NPU memory 802 MB); no latency published\[32\]\[33\]\[58\] | https://huggingface.co/jj90/Kev-0.8B-RKNN3-RK1828 ; https://github.com/ShiWarai/system-one-rknn | ~2026-12 / 2026-12-19 | Community; partial read |
| E16. Pi 5: Qwen3.5-0.8B pp512 83.7 tok/s (Q8_K_XL, 1.20 GB) | https://mjrovai.com/articles/slm-edge-boards-compared/ | 2026 / 2026-12-19 | Community proxy |
| E17. Pi 5 8 GB: Qwen3.5-0.8B llama.cpp reads ~96 tok/s, writes 10.5 tok/s, 1.7 GB | https://harpomaxx.github.io/post/2026-11-23-slips-summaries-rpi-part-1-inference/ | 2026-11-23 / 2026-12-19 | Community proxy |
| E18. QCS6490: Qwen3-0.6B 1,555 tok/s prefill; Llama 3.2 1B 1,024 tok/s, TTFT 125 ms; per-graph profiles | https://github.com/anguoyang/qcs-bench ; https://huggingface.co/anguoyang/llama-3.2-1b-qcs6490 | 2026-11 / 2026-12-19 | Community; not end-to-end |
| E19. ixian-bench on Jetson: d1-omni-600M 271 ms / 4.7 GB (AGX Orin); JEV-9B 31.4 GB; Kev-4B no robot-frame result | https://forums.developer.nvidia.com/t/decision-models-d1-jev-perplexity-flash-d3-mini-kev-measured-on-jetson-answer-accuracy-latency-memory-per-request/388154 | 2026-11-06 / 2026-12-19 | Vendor-run (ZETIC, disclosed) |
| E20. Liquid d1-3B (text+image) and d1-omni-600M (text+image or audio); Orin Nano 202 ms per 384px question; 1,640 ms for a 3.4k-token state; LFM licence US$10M threshold | https://note.com/ai_driven/n/nee956778d06b?hl=en | 2026-10-08 / 2026-12-19 | Secondary summary of vendor claims |
| E21. kneejerk: decision models as a C library; Pixel 8a d1-2B Q4_K_M 464 ms (44 tokens), 1,100 ms (87 tokens) | https://github.com/moudrkat/kneejerk | 2026-11-09 / 2026-12-19 | Community, single device |
| E22. llama.rn PR adds Kev 0.8B and Kev 4B to the on-phone decision model list | https://github.com/mybigday/llama.rn/pull/408 | 2026 / 2026-12-19 | Community PR |
| E23. Jev $0.042 per million input tokens, output free; 50% off jev-1.16.0 to 2026-12-31; images same price\[16\]\[17\] | https://typesafe.ai/pricing | 2026-12 / 2026-12-19 | Vendor primary\[15\] |
| E24. Jev 70–500 ms end-to-end\[49\] | https://jevapi.dev/ | 2026 / 2026-12-19 | Vendor claim via third party\[49\] |
| E25. Jev images in preview (header), PNG/JPEG; ~$0.00008 per event example | https://madewithjev.com/jev-images | 2026 / 2026-12-19 | Third party |
| E26. Jev released 2026-09-15; early access; Vercel AI Gateway route\[16\]\[65\] | https://www.marktechpost.com/2026/09/19/typesafe-ai-releases-jev/ | 2026-09-19 / 2026-12-19 | Secondary |
| E27. Jev/TypeSafe treated as trademarks (nominative use); EU-tier decision API; verify equivalence; no TypeSafe statement on Kev found | https://decisionmodels.io/jev-alternatives ; https://befailproof.ai/jev/research/open-jev-models/ | 2026-09-28 – 11-03 / 2026-12-19 | Third party; absence of evidence |
| E28. (merged into E03) | — | — | — |
| E29. Kev server: CUDA/ROCm/MLX/CPU; CPU fp32 default; 9B ~17 GB\[22\]\[66\] | https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md | 2026 / 2026-12-19 | Primary |
| E30. Community Docker: Kev-0.8B min VRAM 4 GB\[25\] | https://github.com/thomashaertel/kev-docker | 2026 / 2026-12-19 | Community |
| E31. Repo stats conflict: 4.5k stars / 242 forks / 7 issues / 8 PRs vs 10.9k / 768 / 28 / 22\[2\]\[21\] | https://github.com/jaredpalmer/kev | 2026-12-19 (two fetches) | Conflicting snapshots |
| E32. Qwen3.5 bases Apache-2.0\[53\] | https://huggingface.co/Qwen/Qwen3.5-4B/blob/851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a/LICENSE ; E01 | 2026 / 2026-12-19 | Primary for 4B (non-Base); Base pages not opened |
| E33. Kev-0.8B ≤0.2 s but too weak on the tester's data; Kev-4B Q4_K_M GGUF 3 GB; Ollama cloud doesn't serve System One | https://github.com/mrmans0n/alas/issues/1775 | 2026-10 / 2026-12-19 | Community |
| E34. RK3588 NPU prefill energy 15.9 J → 2.4 J for a 100-token prompt (0.28 s) | https://arxiv.org/html/2612.05714 | 2026-12 / 2026-12-19 | Preprint; different model |
| E35. Jev-style Qwen3.5-2B: Q8_0 99.4% same decision; Q4_K_M 94.4% agreement, 82.4% accuracy | https://huggingface.co/chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-MLX-bf16 | 2026 / 2026-12-19 | Community proxy |
| E36. Clef-head Qwen3.5-2B: Q4 −1.4 pp, slightly better ECE; Q8/Q4 agreement 96.3% | https://huggingface.co/nerozx/qwen3.5-2b-decision-browser-q4 | 2026 / 2026-12-19 | Community proxy |
| E37. Amica: 1 in 60 policyholders with a non-weather water loss per year; average claim above $21,000; Flume claims 60% / 24% | https://www.insurancejournal.com/news/east/2026/10/09/888585.htm | 2026-10-09 / 2026-12-19 | Insurer + vendor claim |
| E38. LeakBot $5/month, ~60% fewer pressurised-side claims (vendor); recomputed as ~36% overall | https://www.insurancethoughtleadership.com/iot/water-loss-prevention-program-truly-works ; https://www.connectedinsurancehub.com/what-escape-of-water-proves-about-proof/ | 2026-09-18 / 2026-12-19 | Vendor vs critique |
| E39. Shepherd CEO Justin Levine: Brickeye projects "can see water-damage deductibles reduced by 50% or more"; Zurich NA's Matt Wagner on $2M vs $1M water-damage deductibles | https://www.enr.com/articles/63217-insurers-offer-discounts-for-using-site-monitoring-tech-to-reduce-risk | 2026-06-25 / 2026-12-19 | Trade press; insurer CEO claim |
| E40. Factor-graph spoof detection on OrangePi 5B (RK3588S): over 96% detection at 0.5 m/s drift, ~3% false alarms, 10–15 s window; GPSPATRON probes | https://pmc.ncbi.nlm.nih.gov/articles/PMC13765871 ; https://gpspatron.com/resource-center/drone-show-security-comprehensive-gnss-interference-monitoring-and-logging/ | 2026 / 2026-12-19 | Peer-reviewed; vendor page |
| E41. Preprints: "Decision Models Are Fast but Lenient Judges"; ordinal-scale bias in JEV-like models\[46\]\[47\] | https://arxiv.org/pdf/2612.12159 ; https://arxiv.org/pdf/2609.38827 | 2026 / 2026-12-19 | Titles and snippets only |
| E42. Training ~$650 for the 27B ("about 16 hours on eight H200s… not the whole research effort"), ~$1 small Kev-4B fine-tunes; L4 $3.54 per 1M requests; 27B corpus private | https://jaredpalmer.com/blog/introducing-kev ; https://daily.dev/posts/kev-is-a-family-of-four-open-source-decision-models-ranging-from-0-8b-to-27b-parameters-it-uses-the-se77r60oa | 2026-10-02 / 2026-12-19 | Author (L4 figure via subagent) |
| E43. Kev-0.5B prototype trained 2026-09-17; not for decisions affecting people\[19\] | https://huggingface.co/jaredpalmer/kev-0.5b | 2026-09-17 / 2026-12-19 | Primary |
| E44. Ollaya (not Ollama) ships kev:4b tags\[27\] | https://ollaya.dev/library/kev:4b-fp16 | 2026-09-24 / 2026-12-19 | Third-party runtime |
| E45. ResNet18 on RK3588 NPU 4.09 ms | https://tinycomputers.io/posts/rockchip-rk3588-npu-benchmarks.html | 2025–26 / 2026-12-19 | Community |
| E46. Orin Nano 8 GB LPDDR5, 68 GB/s, 40 TOPS | https://arxiv.org/pdf/2507.12344 | 2025 / 2026-12-19 | Preprint citing spec\[67\] |
| E47. Nationwide programme: free LeakBot + Ting fire sensor | https://rapideyeinspections.com/research/water-leak-detection-insurance-statistics/ | 2026-07-25 / 2026-12-19 | Compilation |

## Implications

- **Idea 1 (loss evidence): proceed, narrowed to escape-of-water on builders' risk and commercial property.**
  - Kev is a replaceable component. The product is the signed, time-stamped verdict plus raw-signal bundle.
  - Prototype on Jev first, which is cheaper and more accurate (E02, E23).
  - Move to Kev-4B Q4 locally only for sites without a link.
  - Fine-tune and refit the temperature on adjuster-labelled events (E03).\[3\]
- **Idea 2 (counter verdict): validate demand with cloud Jev.** Go local only if store-PII or outage requirements appear in interviews.
- **Idea 3 (position trust): drop Kev from the detection path.** Keep it, at most, for a ≤1 Hz annunciator and forensic log (E40).
- **Test first, in this order:**
  1. Run Kev-0.8B Q8 and Kev-4B Q4 on a Raspberry Pi 5 8 GB via stock llama-server, with 150/400/1,000-token states. Measure latency, RSS and wall power. This fills the "unknown" cells.
  2. Replay 200 labelled leak events through Kev, Jev and a rules baseline, measuring accuracy, ECE and coverage at ≤5% error.
  3. Run five insurer or contractor interviews on whether a judged evidence record changes deductibles or claims handling.

## Open questions

- Kev's measured latency and power on Pi 5, Orin Nano, RK3588 NPU (with the head ported) and QCS6490.
- Full-suite accuracy and ECE for Kev at Q4_K_M and Q8_0, and after fine-tuning on sensor-derived states.
- Whether TypeSafe will publish terms on third-party `/v1/systemone` servers or the "Jev" mark.
- The true contributor count and maintenance cadence after October 2026 (E31 conflict).
- Whether insurers credit on-device judged evidence differently from raw sensor alerts. No source found.
- Whether d1-omni-600M's audio path, which has no published audio benchmarks (E20), removes the need for a separate perception stage.

## Sources

1. [Kev - Kev is a family of open-weight decision models you](https://faun.dev/toolbox/kev/)
2. [kev/docs/model-cards/kev-0.8b.md at main · jaredpalmer/kev · GitHub](https://github.com/jaredpalmer/kev/blob/main/docs/model-cards/kev-0.8b.md)
3. [jaredpalmer/kev-4b · Hugging Face](https://huggingface.co/jaredpalmer/kev-4b)
4. [litert-community/Kev-0.8B-LiteRT · Hugging Face](https://huggingface.co/litert-community/Kev-0.8B-LiteRT)
5. [Tried running "Kev", an OSS implementation of a compatible API for the judgment-specialized AI "Jev", on Docker | DevelopersIO](https://dev.classmethod.jp/en/articles/kev-oss-jev-compatible-docker/)
6. [Kev Review: Open-Source Jev Decision Models You Can Run — andrew.ooo](https://andrew.ooo/posts/kev-review-open-source-jev-decision-models-qwen/)
7. [kev/docs/model-cards/kev-27b.md at main · jaredpalmer/kev · GitHub](https://github.com/jaredpalmer/kev/blob/main/docs/model-cards/kev-27b.md)
8. [Kev Gives Your Mac a Jev-Style Decision Model: Kev-0.8B Fits Any Apple Silicon, Kev-27B Wants 96 GB](https://modelfit.io/blog/kev-open-decision-models-mac-memory-requirements/)
9. [llama.cpp ships Decision Models: /v1/systemone scores options in one forward pass (Julia-1, Laya, Kev-4B, lev, OpenJev) — AICoder](https://aicoder.com/news/news-20261003-llamacpp-systemone-decision-models)
10. [llama.cpp adds a native /v1/systemone endpoint for open decision models — ModelSystem.One](https://modelsystem.one/news/llama-cpp-systemone-endpoint/)
11. [ggml-org/Kev-0.8B-GGUF · Hugging Face](https://huggingface.co/ggml-org/Kev-0.8B-GGUF)
12. [llama, server: add /v1/systemone API (models: laya, julia-1, lev, openjev, kev) by ngxson · Pull Request #29818 · ggml-org/llama.cpp · GitHub](https://github.com/ggml-org/llama.cpp/pull/29818)
13. [Can Jev read images? Yes, in preview: limits, Box and 12 builds](https://madewithjev.com/jev-images)
14. [Ran the OSS model "Kev", a judgment-specialized AI Jev-compatible model, on MLX with an M4 Mac, and tested the judgment accuracy of the 4B version](https://dev.classmethod.jp/en/articles/kev-oss-jev-compatible-mlx-mac/)
15. [Pricing - TypeSafe AI](https://typesafe.ai/pricing)
16. [TypeSafe AI Releases Jev: A System One Model That Returns Typed, Calibrated Decisions Instead of Text - MarkTechPost](https://www.marktechpost.com/2026/09/19/typesafe-ai-releases-jev/)
17. [Jev API: TypeSafe's System One Model, Pricing, and Use Cases](https://apimaster.ai/blog/jev-api)
18. [GitHub - moudrkat/kneejerk: Decision models (TypeSafe /v1/systemone: d1, OpenJev and friends) as a library on llama.cpp. No server, no generation, one forward pass. Made to run on a phone. · GitHub](https://github.com/moudrkat/kneejerk)
19. [jaredpalmer/kev-0.5b · Hugging Face](https://huggingface.co/jaredpalmer/kev-0.5b)
20. [Open Source Clones of TypeSafe's Jev Arrive in a Week, Free on an RTX 3090](https://pasqualepillitteri.it/en/news/17263/typesafe-jev-open-source-clones-free-rtx-3090)
21. [GitHub - jaredpalmer/kev: Jev-like family of decision models built on top of Qwen3.5/3.8 you can train and run on your own · GitHub](https://github.com/jaredpalmer/kev)
22. [Kev Small Jev-like decision models you can train and run yourself. \<p\>](https://raw.githubusercontent.com/jaredpalmer/kev/main/README.md)
23. [espetro/kev-0.8b-demo-gguf · Hugging Face](https://huggingface.co/espetro/kev-0.8b-demo-gguf)
24. [Kev Model by Jared Palmer: Setup, Sizes & Benchmarks vs Jev](https://laya-ai.com/system-one-models/kev)
25. [GitHub - thomashaertel/kev-docker: Docker container for Kev decision models · GitHub](https://github.com/thomashaertel/kev-docker)
26. [GitHub - romerox3/llama.cpp: LLM & Kev inference in C/C++ · GitHub](https://github.com/romerox3/llama.cpp)
27. [kev:4b-fp16 · Ollaya](https://ollaya.dev/library/kev:4b-fp16)
28. [Release Kev-27B, Kev-9B, Kev-4B, Kev-0.8B · jaredpalmer/kev · GitHub](https://github.com/jaredpalmer/kev/releases/tag/kev-family)
29. [kev: open AI decision model by Jared Palmer — download & benchmarks](https://systemonemodels.ai/jared-palmer/kev)
30. [Decision models in llama.cpp: what /v1/systemone actually evaluates](https://ai.thesatyajit.com/articles/llamacpp-decision-models)
31. [Research: typed-decision models (clef, Kev, Laya) for on-device classification · Issue #1775 · mrmans0n/alas · GitHub](https://github.com/mrmans0n/alas/issues/1775)
32. [mlboydaisuke/Kev-0.8B-CoreAI · Hugging Face](https://huggingface.co/mlboydaisuke/Kev-0.8B-CoreAI)
33. [jj90/Kev-0.8B-RKNN3-RK1828 · Hugging Face](https://huggingface.co/jj90/Kev-0.8B-RKNN3-RK1828)
34. [Decision models (d1, JEV, Perplexity Flash, d3-mini, Kev) measured on Jetson – answer accuracy, latency, memory per request](https://forums.developer.nvidia.com/t/decision-models-d1-jev-perplexity-flash-d3-mini-kev-measured-on-jetson-answer-accuracy-latency-memory-per-request/388154)
35. [Summarizing Security Alerts on a Raspberry Pi, Part 1: Inference](https://harpomaxx.github.io/post/2026-11-23-slips-summaries-rpi-part-1-inference/)
36. [Three Boards, One Question: Where Should a Small Language Model Run? — Marcelo Rovai](https://mjrovai.com/articles/slm-edge-boards-compared/)
37. [rknn-llm/benchmark.md at main · airockchip/rknn-llm · GitHub](https://github.com/airockchip/rknn-llm/blob/main/benchmark.md)
38. [Optimizing LLM Inference on Heterogeneous Edge SoCs with Operator-Level Controls](https://arxiv.org/html/2612.05714)
39. [The workaround generalizes: Llama 3.2 1B on QCS6490 — 1,024 tok/s prefill, 16.4 tok/s decode - DEV Community](https://dev.to/anguoyang/the-workaround-generalizes-llama-32-1b-on-qcs6490-1024-toks-prefill-164-toks-decode-576b)
40. [anguoyang/llama-3.2-1b-qcs6490 · Hugging Face](https://huggingface.co/anguoyang/llama-3.2-1b-qcs6490)
41. [A 3B model that makes decisions in 50ms on a Jetson Orin Nano: Reading Liquid AI's 'Open d1' from primary sources｜アイドリ](https://note.com/ai_driven/n/nee956778d06b?hl=en)
42. [strangelab/Kev-0.8B-Q4\_K\_M-GGUF · Hugging Face](https://huggingface.co/strangelab/Kev-0.8B-Q4_K_M-GGUF)
43. [chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-MLX-bf16 · Hugging Face](https://huggingface.co/chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-MLX-bf16)
44. [chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-GGUF - Hugging F...](https://socket.dev/huggingface/package/chaoliangunsw/jev-style-qwen3.5-2b-decision-gguf?type=model)
45. [nerozx/qwen3.5-2b-decision-browser-q4 · Hugging Face](https://huggingface.co/nerozx/qwen3.5-2b-decision-browser-q4)
46. [Decision Models Are Fast but Lenient Judges](https://arxiv.org/pdf/2612.12159)
47. [More Choices, Fewer Decisions: Ordinal-Scale Bias in JEV-like Direct-Decision Models](https://arxiv.org/pdf/2609.38827)
48. [Rockchip RK3588 NPU Deep Dive: Real-World AI Performance Across Multiple Platforms](https://tinycomputers.io/posts/rockchip-rk3588-npu-benchmarks.html)
49. [Jev API — Fast, Type-Safe Structured Decisions — JevAPI.dev](https://jevapi.dev/)
50. [Introducing Kev](https://jaredpalmer.com/blog/introducing-kev)
51. [Kev Explained: Open-Source Jev Clone, 0.8B-9B (2026)](https://explainx.ai/blog/kev-open-source-jev-clone-qwen35-family-2026)
52. [feat: typed decision models (System One) by hans00 · Pull Request #408 · mybigday/llama.rn · GitHub](https://github.com/mybigday/llama.rn/pull/408)
53. [LICENSE · Qwen/Qwen3.5-4B at 851bf6e](https://huggingface.co/Qwen/Qwen3.5-4B/blob/851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a/LICENSE)
54. [Is Jev open source? No, but 54 open alternatives are](https://madewithjev.com/open-source-jev)
55. [How to build typed decisions with Jev](https://flaviocopes.com/jev/)
56. [Open Jev models and compatible APIs: how to verify equivalence claims · Failproof AI](https://befailproof.ai/jev/research/open-jev-models/)
57. [Jev alternatives — Decision Models](https://decisionmodels.io/jev-alternatives)
58. [GitHub - ShiWarai/system-one-rknn: Сервис для запуска system-one моделей (например, Laya или Kev) на нейроускорителях Rockchip · GitHub](https://github.com/ShiWarai/system-one-rknn)
59. [A Water Loss Prevention Program That Truly Works](https://www.insurancethoughtleadership.com/iot/water-loss-prevention-program-truly-works)
60. [What Escape of Water Proves About Proof](https://www.connectedinsurancehub.com/what-escape-of-water-proves-about-proof/)
61. [Markets/Coverages: Amica Offers Free Flume Water Leak Monitoring to Insureds](https://www.insurancejournal.com/news/east/2026/10/09/888585.htm)
62. [Water Leak Detection and Property Insurance Statistics (2026)](https://rapideyeinspections.com/research/water-leak-detection-insurance-statistics/)
63. [Detection-Aware Delayed Multi-Sensor Fusion for UAV GNSS Spoofing Mitigation: A Factor-Graph-Based Framework - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13765871)
64. [Releases · jaredpalmer/kev · GitHub](https://github.com/jaredpalmer/kev/releases)
65. [What is Jev? TypeSafe AI's System One decision model](https://www.sanity.io/glossary/jev-typesafe-ai-model)
66. [kev/README.md at main · jaredpalmer/kev · GitHub](https://github.com/jaredpalmer/kev/blob/main/README.md)
67. [Improving Lightweight Weed Detection via Knowledge Distillation](https://arxiv.org/pdf/2507.12344)
