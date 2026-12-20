# Adoption and builders: who builds on small decision models (Kev, Jev, d1, Laya, OpenJev and similar), with a focus on physical and edge uses, as of 2026-12-19

Scope notes, written by the researcher:
- "Checked" dates are 2026-12-19 unless stated.
- GitHub star, fork and date figures come from the GitHub API (`gh api`), read on 2026-12-19.
- Hugging Face download figures are the 30-day counts from the HF models API (`huggingface.co/api/models`), read on 2026-12-19.
- HN points and comment counts come from the hn.algolia.com API, read on 2026-12-19.
- Repo-name searches cover names and descriptions only, so code hidden inside larger repos can be missed. Code-search hit counts are noisy.
- Pages that look AI-generated, templated or self-promotional are flagged inline as **[low-quality]**.
- This file does not repeat findings from `reports/2026-12-19-kev-edge-decision-models.md`, except where they are corrected or updated.

## 1. Which startups and companies use Jev or open decision models in products, and which involve physical-world inputs?

### Takeaway
Named commercial use is almost all software: safety classifiers, routing, moderation, evaluation and identity resolution. TypeSafe's headline claims ("25% of the Fortune 500") come with no named customers. The only companies with a physical-world decision-model product are robot-data graders (Nua's Artificer, and the RoboJev project). Neither runs on-device, and I found no shipping commercial device that uses Kev.

### Cited Findings
**TypeSafe and Jev: claimed adoption (vendor or investor claims, unnamed)**
- TypeSafe CEO Diogo Almeida told the WSJ that Jev is used by about 25% of Fortune 500 companies. "In use" is not defined, and no customers are named. — [AI News Weekly, 2026-10-02](https://aiweekly.co/alerts/typesafe-says-jev-reaches-25-of-fortune-500-trillion-tokens-daily)
- a16z's investment post says "25% of Fortune 500 enterprises have integrated Jev". It names no customers; its use-case examples are generative UI, interactive gaming and data analysis (linking MotherDuck). — [a16z, 2026-10-09](https://a16z.com/announcement/investing-in-typesafe-ai/)
- One outlet says the adoption claims "face scrutiny". I saw only the headline. — [Magica headline, ~2026-10](https://magica.com/news/a16z-leads-870m-typesafe-ai-funding-round)
- Sacra lists no named paying customers, only target segments: routing, moderation, extraction, scoring, fraud screening, trust and safety, support routing, document triage and lead scoring. — [Sacra, checked 2026-12-19](https://sacra.com/c/typesafe-ai/)
- Searches for a TypeSafe customer-case-study page found none. The Modal case study is about TypeSafe as Modal's customer. — [Modal, 2026-10-05](https://modal.com/blog/typesafeai-case-study)

**Named software users and integrators (verified on their own pages unless noted)**
- **Vercel** replaced a command-safety classifier that ran on OpenAI "Luna 5.6" with Jev, making that step 5–18× faster. — [The Next Web, 2026-09-22](https://thenextweb.com/news/typesafe-jev-decision-model-vercel-fastest-adopted)
- **Hightouch** tested Jev as an evaluator that audits identity-resolution output for over-merging. This is not a production merge step.
  - Jev alone: 95.7% / 89.1% accuracy at $0.05–0.06 per 1,000.
  - Jev plus escalation of the 30–90% confidence band to Opus: 98.8% / 95.3% at $0.88–2.94 per 1,000.
  - Synthetic data. — [Hightouch, 2026-11-04](https://hightouch.com/blog/llm-judges-identity-resolution); HN 603 points / 156 comments ([HN](https://news.ycombinator.com/item?id=50397429))
- **Dataiku** wrapped Jev as an agent block and tested it on 200 supplier requests. Jev let 26% of requests that needed a person through without review, against 6% for LLM agents. — [Dataiku tech blog (via search snippet), ~2026-10](https://www.dataiku.com/tech-blog/jev-inside-a-dataiku-agent)
- **Cloudflare (internal)**:
  - The Threat Intelligence team classifies website domains with Clef plus Browser Run.
  - Proposed internal uses: Trust & Safety, support triage, good/bad bot decisions.
  - No external customers are named; Cloudflare invites "design partners". — [Cloudflare blog, 2026-10-01](https://blog.cloudflare.com/clef-decision-models/)
- **EmDash** uses Clef to moderate its plugin registry. — [EmDash blog via HN, 2026-10-07](https://emdashcms.com/blog/how-emdash-uses-clef-to-moderate-the-plugin-registry)
- **Arcjet** uses Clef for AI-agent behaviour-drift analysis. — [Arcjet blog via HN, 2026-10-14](https://arcjet.com/blog/how-we-built-ai-agent-behavior-drift-analysis-with-cloudflare-clef)
- **Integrations listed by awesome-jev**: LangChain (`@langchain/typesafe`), Composio, Airflow LLMBranchOperator, AgentScope, the Cua driver, Datadog Labs `reflex` (Rust SDK, 38★) and TypeSafe's own n8n node (19★, created 2026-09-23). — [awesome-jev (126★), checked 2026-12-19](https://github.com/kydlikebtc/awesome-jev); [n8n node](https://github.com/typesafe-ai/n8n-nodes-typesafe-ai); [datadog-labs/reflex](https://github.com/datadog-labs/reflex)

**Product Hunt and YC**
- **Product Hunt launches built on Jev are all software**:
  - **SelfJev**: a self-hosted open 4B, Jev-compatible model.
  - **Jevtown**: audience-reaction simulation.
  - **Fit Receipt**: photos stay in the browser, and Jev sees only typed fields. This is the closest to a physical input.
  - No hardware or device launches found. — [SelfJev PH](https://www.producthunt.com/products/selfjev-intelligence-decided); [Fit Receipt PH](https://www.producthunt.com/products/fit-receipt/built-with); [Jevtown coverage, 2026-09-22](https://aitoolly.com/ai-news/article/2026-09-22-jevtown-launches-on-product-hunt-simulating-10000-ai-audience-reactions-before-content-goes-live)
- **Nua (YC-backed; "Data annotation for robotics")** released **Artificer**, "our first robotics decision model for evaluating robot task progress and success".
  - Benchmarks: ArmNet268 balanced accuracy 92.84% (second of 10, 0.45 points behind GPT-6 Astra); RoboReward MAE 0.4308.
  - The page labels the model both 4B and 14B (inconsistent).
  - No typed-API or `/v1/systemone` compatibility is stated, and no customers are named. — [Nua blog, 2026-10-29](https://usenua.com/blog/artificer)
- **RoboJev** ("Jev, but to grade robot data") is an individual project by Josef Chen.
  - It is a LoRA of JEV-27B-VL trained on 52,598 robot episodes.
  - Results: 95.2% balanced accuracy on 268 SO-101 runs; 0.26 s median on one H100; about $0.19 per 1,000 answers.
  - Self-reported; the frontier-model comparisons use different input protocols. — [robo-jev.com, undated, checked 2026-12-19](https://robo-jev.com/)
- **Mireye (YC S26)** sells "physical world" context to agents (an API plus MCP server with location data). It is **not** a decision-model product. I list it only to rule it out. — [YC](https://www.ycombinator.com/companies/mireye); [HN Launch, 2026-09-03](https://news.ycombinator.com/item?id=49552616)
- **Sqwish** (UK) raised a $3M pre-seed for its decision model "kettei fat", differentiated by customer post-training on production data. No physical angle is mentioned. — [TechCrunch, 2026-11-17](https://techcrunch.com/2026/11/17/as-decision-model-use-skyrockets-is-customization-is-the-next-frontier/)

**Companies with on-device or physical-adjacent decision models**
- **Neuphonic NeuDecide** is a 43 MB (~55.5M-parameter) speech-to-tool-call "voice-action" model.
  - Apache-2.0, running on ONNX on CPU.
  - Its main example is a robot vacuum (`cleanRoom`, `goToBase`).
  - Time to call: 46 ms on an M3, 82 ms on an S24+, 206 ms on a Raspberry Pi 5; 146–174 MB peak RAM.
  - 642 downloads in the last month.
  - It is a tool-calling model, not `/v1/systemone`. — [HF model card, checked 2026-12-19](https://huggingface.co/neuphonic/neudecide); HN title "Tiny (43mb) voice-first decision model for robotics" ([HN, 2026-10-09](https://news.ycombinator.com/item?id=50019294))
- **EstateDrawer** ships an on-device "decision model" in its desktop app.
  - Built on EmbeddingGemma 2 (439M) plus a 0.6M-parameter multi-task head.
  - Inputs are scanned or photographed estate documents.
  - It runs locally because uploading drives or email to a cloud API was ruled out for privacy.
  - Runtimes: MLX 8-bit on Mac, INT8 ONNX on Windows, cold load under 1 s.
  - No customer counts given. — [EstateDrawer blog, 2026-12-10](https://estatedrawer.com/blog/on-device-gemma-decision-model/)
- **Microsoft** packaged and optimised **Kev-0.8B for Foundry Local**: CPU, CUDA and WebGPU variants in mixed FP16/INT4 ONNX, "Optimized by: Microsoft". — [Azure/azureml-assets description.md](https://github.com/Azure/azureml-assets/blob/main/assets/models/foundrylocal/kev-0.8b/description.md); commit "Add CLM and KEV Foundry Local models (#5442)" dated **2026-11-11** (GitHub API)
- **Liquid AI**:
  - Its d1 positioning is "edge" and "industrial automation", but no d1 customers or deployments are named.
  - The Mercedes-Benz partnership covers LFM speech and reasoning, not d1.
  - The AMD/Robotec.ai robotics demo used LFM2-VL-3B, not d1. — [Liquid open d1 blog](https://www.liquid.ai/blog/d1-open); [Liquid × Mercedes-Benz press release](https://www.liquid.ai/press/liquid-ai-and-mercedes-benz-partner-to-scale-embedded-in-car-intelligence); [Liquid robotics demo](https://www.liquid.ai/blog/agentic-robotics-at-the-edge-liquid-ai-amd-and-robotec-ai-demonstrate-lfm2-vl-3b-in-embedded-autonomy)
  - d1.2 / d1.2-ultra (2026-11-16) take audio, images and text but are offered **via the Liquid API only**. The post names no edge targets or partners. — [Liquid d1.2 blog, 2026-11-16](https://www.liquid.ai/blog/d1-2)
- **Proq** (construction): Trinay Hari's plan-set classifier ("26-sheet plan set in 2.9 seconds"). Its inputs are drawings, not site sensors. — [madewithjev build page, updated 2026-11-13](https://madewithjev.com/jev-images) **[low-quality: unaffiliated directory with sponsors; metrics from authors' own X posts]**

### Inferences
- Commercial traction is concentrated in invisible software plumbing: safety gates, routers, moderation and eval graders. In each named case, the buyer replaces a slower or costlier LLM step.
- The physical-world companies (Nua, RoboJev) sit **offline**: they grade recorded robot episodes in a data pipeline rather than running on the robot.
- The only on-device commercial deployment found (EstateDrawer) is driven by privacy, and its inputs are documents, not sensors.
- Microsoft's Foundry Local packaging of Kev-0.8B (2026-11-11) is the strongest sign that a platform vendor treats Kev as an on-device building block. No downstream product using it was found.

### Gaps
- No TypeSafe customer list or logo wall could be retrieved; typesafe.ai's own blog did not surface in searches.
- No named enterprise for the "25% of Fortune 500" claim.
- The Snowflake blog ([link](https://www.snowflake.com/en/developers/blog/decisions-are-all-you-need-run-jev-class-decision-models-on-snowflake/)) returned 403. Its content is known only from a search snippet: it runs an open-weight Jev-class model inside Snowflake.
- The YC directory was not searched directly for "decision model". Only Nua surfaced via HN.
- No source names a hardware maker (camera, robot, appliance or vehicle OEM) shipping Kev, d1, Clef or Laya.

## 2. Which open-source projects on GitHub and Hugging Face build on Kev, Jev or d1, including fine-tunes, integrations and hardware ports?

### Takeaway
The open ecosystem is large but skewed toward routing, agents and demos. A systematic study of 2,170 public Jev projects found **Robotics & Control = 25 projects (1.2%) and 0.1% of stars**. Physical integrations exist, but almost all have 0–100 stars:
- Home Assistant, Frigate, ROS 2, ESP32, and RK3588 NPU.
- Exception: one ROS 2 framework (EmbodiedAgents) added a first-class decision component.
- Exception: one real robot repo runs Kev-0.8B natively on a Rockchip NPU as a ROS 2 service.

Kev fine-tunes on Hugging Face are few (~25) and nearly unused, and none targets a sensor domain.

### Cited Findings
**Ecosystem size and mix**
- **Study of 2,170 public Jev GitHub projects (snapshot 2026-09-22)**:
  - Growth: 1,865 new repos in the first week, plus 305 existing repos integrating Jev; 43,750 stars.
  - Categories by stars: Model & Tool Routing has 6.1% of projects but **32.6% of stars**. Games & Simulation has 227 projects (10.5%) but 0.8% of stars. **Robotics & Control has 25 projects (1.2%) and 264 stars (0.1%)**.
  - Decision purposes: attribute judgment 77%, scoring/ranking 52%, action selection 31%.
  - Interfaces: Choice in 81.0% of projects, Noul in 72.2%, Score in 45.4%.
  - Routing plus Interface Agents make up 19.6% of projects but 63.0% of stars.
  - Caveats: projects were verified and annotated by a GPT-6 Luna Max agent; the study covers only public repos and only one week. — [Ling, Xue, Ye (Sun Yat-sen U. / CUHK), arXiv 2609.30216, 2026-09-24](https://arxiv.org/pdf/2609.30216)
- GitHub code search for `"v1/systemone"` returns 187,904 code hits. This is noisy: it includes docs, llms.txt files and vendored catalogues. — [GitHub code search via API, 2026-12-19](https://github.com/search?q=%22v1%2Fsystemone%22&type=code)

**Kev itself (updates the deep dive's E31 conflict)**
- `jaredpalmer/kev` has **10,906★, 768 forks, 50 open issues and 19 contributors**, with the last push on 2026-12-18. This settles the deep dive's 4.5k-vs-10.9k conflict in favour of the higher figure.
- GitHub release objects: v0.1.0 (kev-0.5b) 2026-09-17; kev-family 2026-09-20; **kev-1.0 published 2026-10-01**. The deep dive says 2026-09-24 from the model card, so there is a date conflict. No release after 2026-10-01. — [GitHub API: jaredpalmer/kev](https://github.com/jaredpalmer/kev/releases)
- **Kev HN launch**: 463 points / 209 comments (2026-09-21). — [HN 49783999](https://news.ycombinator.com/item?id=49783999)
- **Kev downloads (HF, 30 days)**:
  - kev-0.8b: 8,778 (70 likes)
  - kev-4b: 8,446 (216 likes)
  - kev-27b: 4,476
  - kev-9b: 2,247
  - ggml-org/Kev-4B-GGUF: 24,267
  - ggml-org/Kev-9B-GGUF: 13,237
  - ggml-org/Kev-0.8B-GGUF: 5,837
  - litert-community Kev-0.8B-LiteRT: 559; Kev-4B-LiteRT: 505
  - turintech Kev-*-Artemis GGUFs: 548–1,599
  - FluidInference kev-0.8b-coreml: 28
  - mlboydaisuke Kev-0.8B-CoreAI: 33
  - hutubros-lab/Kev-4B-XDNA2 (AMD NPU): created 2026-12-17
  - — [HF API search "kev"](https://huggingface.co/models?search=kev); [jaredpalmer/kev-0.8b](https://huggingface.co/jaredpalmer/kev-0.8b); [ggml-org/Kev-4B-GGUF](https://huggingface.co/ggml-org/Kev-4B-GGUF)

**Comparators: other open decision models (HF 30-day downloads, likes)**
- **Laya**:
  - convaiinnovations/laya: 20,681 downloads / **5,925 likes**; laya-multilingual: 12,973 / 431; ggml-org/Laya-GGUF: 15,364.
  - GitHub NandhaKishorM/laya: **36,435★**.
  - Laya's HN launch ("I built non-autoregressive decision models with RL a year ago"): 1,363 points / 319 comments, 2026-09-19.
  - litert-community/MediaPipe-DecisionMaker-Laya: 4,396 downloads (an on-device MediaPipe package). — [HF convaiinnovations/laya](https://huggingface.co/convaiinnovations/laya); [GitHub NandhaKishorM/laya](https://github.com/NandhaKishorM/laya); [HN 49765348](https://news.ycombinator.com/item?id=49765348); [litert-community/MediaPipe-DecisionMaker-Laya](https://huggingface.co/litert-community/MediaPipe-DecisionMaker-Laya)
- **Cloudflare Clef**: Cloudflare/clef 27,467 / 2,358 likes; clef-flash 29,860 / 917; ggml Clef-Flash-GGUF 55,373; clef-omni 13,435; ggml Clef-2-GGUF 26,388 (Clef 2 released 2026-12-11). Apache-2.0. — [HF Cloudflare/clef](https://huggingface.co/Cloudflare/clef); [Clef 2 changelog, 2026-12-11](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/)
- **Liquid d1** (LFM Open License): LiquidAI/d1-Omni-2B-GGUF **134,809**; d1-Omni-2B 6,517; d1-omni-600M-GGUF 14,802; d1-omni-600M 3,503. The only third-party d1 fine-tune found is WasamiKirua/liquid-d1-3b-memory-gate (84 / 18). — [HF LiquidAI/d1-Omni-2B-GGUF](https://huggingface.co/LiquidAI/d1-Omni-2B-GGUF)
- **OpenJev family**: ggml-org/OpenJev-GGUF 17,113; openjev/openjev 907 / 228 likes; the openjev.com HN post 722 points / 296 comments. — [HF openjev](https://huggingface.co/openjev/openjev); [HN 49752041](https://news.ycombinator.com/item?id=49752041)
- **StartLux-Decision** (0.8B–27B GGUFs): 1k–6.7k downloads each. Also chaoliangUNSW Jev-Style-0.8B/2B (up to 4,400). — [HF startlux-models](https://huggingface.co/startlux-models)
- **Large open GitHub repos**:
  - TheoLeeCJ/SemIf-OpenJev: 5,045★ (last push 2026-09-23, now dormant)
  - firelex/jeff ("Jev-compatible 0.8B … ~30 ms"): 1,625★; HN 576 points
  - ollaya-dev/ollaya ("Ollama for decision models", 29 model families): 1,531★, active 2026-12-18; HN 618 points
  - razorback16/openjev: 817★
  - undrgrnd-labs/hunch: 553★
  - — [GitHub API, 2026-12-19](https://github.com/ollaya-dev/ollaya)

**Kev fine-tunes and adapters (HF base_model filters; all low use)**
- About 25 adapters or fine-tunes on Kev-0.8B/4B/9B in total. The most-used is eltokh7/lory-4b-v2 at 234 downloads.
- Domain-specific examples:
  - davanstrien/kev-banking77 (38)
  - arhansuba/kev-0.8b-cfpb-lora (24; consumer complaints)
  - **Datchthana/kev-thai-pdpa-guard** (11; Thai data-protection guard)
  - Flolep2607/kev-4b-guard and kev-4b-actions (0)
  - jtatman/kev-*-code-verify
  - Synth-NLP pt-BR intent adapters (0)
  - orucexe/kev-az (63; Azerbaijani)
  - Lucasgitguy-co/Fly-Kev-System-One (17; purpose unclear)
  - yqiao0602/CalibBind (47)
  - sm079/nepkev (GitHub; Nepali support-message router)
- **None targets a sensor, robot or physical domain.** — [HF adapters of kev-4b](https://huggingface.co/models?other=base_model:adapter:jaredpalmer/kev-4b); [adapters of kev-0.8b](https://huggingface.co/models?other=base_model:adapter:jaredpalmer/kev-0.8b); [GitHub sm079/nepkev](https://github.com/sm079/nepkev)

**Runtimes and ports relevant to edge**
- ONNX/CPU server `aleskxyz/kev-onnx` (9★): "CPU-only ONNX inference via FastAPI, no GPU required".
- Browser WebGPU/WASM `ai-ecoverse/kev.js` (1★).
- tinygrad Metal `Cyberistic/tinykev` (1★).
- Go harness `taigrr/gojev` (3★; in-process Kev via llama.cpp).
- `BioInfo/dendrite` (5★; shared cached state for question branches).
- Unsloth Studio has a `systemone` catalogue that includes kev-0.8b; SGLang has a Kev cookbook page.
- — [GitHub search, 2026-12-19](https://github.com/aleskxyz/kev-onnx); [unsloth systemone catalog](https://github.com/unslothai/unsloth/blob/main/studio/backend/core/systemone/catalog.py); [SGLang Kev cookbook](https://github.com/sgl-project/sglang/blob/main/docs/cookbook/autoregressive/Kev/kev.mdx)

**Physical and edge integrations (stars, dates)**
- **ROS 2: Automatika Robotics EmbodiedAgents** (83★; ROS 2 framework for physical agents):
  - v0.8.0 (2026-10-20) added "a decision component for calling decision models", a `Decision` ROS message for "one answer of the /v1/systemone API", a "DECISION mode in semantic router", and decision-model support in its Ollama client.
  - Inputs can include Image, RGBD and Detections topics. — [CHANGELOG.rst](https://github.com/automatika-robotics/embodied-agents/blob/main/CHANGELOG.rst); [agents/ros.py](https://github.com/automatika-robotics/embodied-agents/blob/main/agents/ros.py)
- **ROS 2 + Rockchip NPU, on a real robot: ShiWarai/RDS-2P-software** (0★, 1 fork, last push 2026-12-19):
  - `system_one_native.py` is a "native ROS 2 server system-one: Kev-0.8B on RKLLM/NPU, without HTTP and Docker".
  - It exposes the same JSON as POST /v1/systemone via a ROS service.
  - Companion repo: `ShiWarai/system-one-rknn`. — [system_one_native.py](https://github.com/ShiWarai/RDS-2P-software/blob/main/ros_packages/src/system_one_ros/scripts/system_one_native.py); [system-one-rknn](https://github.com/ShiWarai/system-one-rknn)
- **ROS 2 diagnostics: YueBit/robodiag-harness** (23★; created 2026-09-14, active 2026-12-13):
  - Telemetry → deterministic tests → diagnosis on Mini Pupper 2 and QYRO Q1 robots.
  - Calls hosted Jev to choose which topics to sample; "The Safety Gate decides what is allowed".
  - Site robodiag.cn. — [README](https://github.com/YueBit/robodiag-harness); [robodiag_ros2.py](https://github.com/YueBit/robodiag-harness/blob/main/robodiag_ros2.py)
- **AWS DeepRacer: Vivek0712/strands-robots-deepracer** (0★, 2026-10-22). It "judges every move with Strands Decider 2B before the wheels turn … Physics stops the car; the decider explains." — [GitHub](https://github.com/Vivek0712/strands-robots-deepracer)
- **Home Assistant**:
  - **AboveColin/HA-Jev** (93★, created 2026-09-17, last push 2026-11-12): hosted Jev only. — [forum thread, 2026-09-19](https://community.home-assistant.io/t/jev-a-decision-model-for-home-assistant-sensors-automation-actions-and-an-assist-agent/1025669); [GitHub](https://github.com/AboveColin/HA-Jev)
  - **skye-harris/hass_local_openai_llm** (329★): this local-LLM integration has `/v1/systemone` code paths for local servers (llama.cpp, vLLM). — [GitHub](https://github.com/skye-harris/hass_local_openai_llm)
  - **2389-research/camera-sensors** (0★, 2026-09-26): RTSP frames → yes/no questions → HA binary sensors via a hosted judge. — [GitHub](https://github.com/2389-research/camera-sensors)
- **Homey**: the "Jev for Homey" app (2026-09-21, hosted API only, no replies). — [Homey forum](https://community.homey.app/t/app-pro-jev-ai-decisions-in-your-homey-flows/159835)
- **Frigate NVR**:
  - **imo-the-godfather/frigate-decide** (0★, 2026-10-26): a sidecar where each detection goes to local Ollama `/v1/systemone` (e.g. `d1`), then rules, then MQTT/HA. It is "fail open by design". It notes that "every Frigate + LLM blueprint we could find makes the model write a caption and then notifies anyway". — [README](https://github.com/imo-the-godfather/frigate-decide)
  - **andrewmagness/frigate-decisions** (0★, 2026-11-12): MQTT sidecar; Gemini Decisions by default, Jev/OpenRouter optional. — [GitHub](https://github.com/andrewmagness/frigate-decisions)
- **ESP32**:
  - `david-cermak/jevlike-esp32` (3★, 2026-09-18): a jevlike text scorer running as ESP-IDF firmware. — [GitHub](https://github.com/david-cermak/jevlike-esp32)
  - `muhandis525/jev-esp32s3-gateway` (1★): Jev turns text into bounded commands; "Jev never writes a pin directly". — [GitHub](https://github.com/muhandis525/jev-esp32s3-gateway)
- **Drones and arms (mostly simulated)**:
  - **RomanSlack/jev-drone** (307★, 43 forks, 2026-09-16; dormant since 2026-09-24): MuJoCo Skydio X2, camera-only. Jev runs at ~2.5 Hz as an "advisory only" tactical layer over a 50 Hz reflex that "ALWAYS owns safety". About 110 calls per 65 s flight. — [GitHub](https://github.com/RomanSlack/jev-drone)
  - **openroboto-ai/jev-robot-control** (71★): xArm7 in MuJoCo, one seed. Jev 1.13 placed the apple for $0.0188 in API cost against $5.93 for GPT-6 Astra. — [GitHub](https://github.com/openroboto-ai/jev-robot-control)
  - raghavpillai/jev-drone (10★; PX4/Gazebo; "No physical drone has been tested"). — [GitHub](https://github.com/raghavpillai/jev-drone)
  - khordoo/jev-reflex-autonomy-lab (26★; 15-drone swarm sim). — [GitHub](https://github.com/khordoo/jev-reflex-autonomy-lab)
  - arterialist/jev-robot (Unitree G1 in MuJoCo). — [GitHub](https://github.com/arterialist/jev-robot)
  - SO-101 repos: AliUraish/Jev_SO101 (3★); Sumitarou/jevlite-so101 (0★, Gazebo safety gate). — [GitHub](https://github.com/Sumitarou/jevlite-so101)
  - The "laya robot" repos are all MuJoCo or simulation, with 0★. — [ramb5144/laya-robot-arm](https://github.com/ramb5144/laya-robot-arm)
- **Traffic**: several SUMO or synthetic traffic-control demos (e.g. jan-barg/jev-traffic-control, 0★), and a Korean ITS vehicle-type classifier (kh20134/jev-vehicle-classifier, 0★). — [GitHub](https://github.com/jan-barg/jev-traffic-control)
- **IoT showcase**: pjmenon45/Jev-IOT (1★) is a "10M+ smart meter" anomaly dashboard. **[low-quality: README marketing with no deployment; likely an AI-generated showcase]** — [GitHub](https://github.com/pjmenon45/Jev-IOT)
- **Not found** (searched repo names and descriptions created after 2026-09-01): "jev/kev/systemone" combined with ros2, node-red, mqtt, raspberry, jetson, agriculture or farm, elderly, fall detection, retail, inventory, inspection, warehouse. — [GitHub search API, 2026-12-19](https://github.com/search?q=jev+node-red&type=repositories)
- **Code search** for `"v1/systemone"` plus `rclpy` gives 19 hits; plus `paho` (MQTT) 10 hits; plus `gpio` 47 hits. The hits include a Raspberry Pi port plan in netlabtoolkit/ntk and an `agentculture/embodiment` perceive–decide–act loop. — [GitHub code search, 2026-12-19](https://github.com/search?q=%22v1%2Fsystemone%22+rclpy&type=code)

### Inferences
- Physical builders mostly wrap **hosted** Jev, Gemini Decisions or OpenRouter. Truly local physical stacks are the minority: frigate-decide via Ollama, EmbodiedAgents via Ollama, RDS-2P via an RK3588 NPU, and NeuDecide.
- **The integration surface is in place:** ROS 2 messages, HA sensors, an MQTT sidecar, ESP32 command gates and NPU ports all exist. **The products are not:** nearly every physical repo has 0–100 stars, and the 300★ drone is a dormant simulation.
- The repeated design pattern (independently) is: **the model advises, deterministic code holds the veto, and the system fails open**. Examples: jev-drone reflex, ESP32 pin policy, robodiag "Safety Gate", DeepRacer "Physics stops the car", frigate-decide fail-open.
- Kev's fine-tune ecosystem is thin. Nobody has published a Kev adapter for sensor-derived states, which matches the deep dive's point that Kev needs your own labels to be trustworthy.

### Gaps
- The arXiv ecosystem study is a single one-week snapshot (to 2026-09-22). No later census was found.
- Hugging Face "Spaces" and Kaggle/hackathon galleries were not searched.
- RDS-2P's robot type, and whether it is deployed beyond a lab, could not be determined (Russian-language repo, 0★).
- Activity metrics beyond stars and last-push date (contributors, issues) were not pulled for most physical repos.

## 3. How do developers feel about decision models? What do they solve better than LLMs or classifiers, what are the complaints, and what is missing?

### Takeaway
Developers like decision models as a "general, fast and cheap" middle ground between LLM judges and bespoke classifiers, and as a prototyping tool.

The main complaints:
- Open Jev-likes (including Kev) are noticeably worse than Jev on subtle language and on calibration.
- A cheap embeddings-plus-logistic classifier often wins once you have 50–100 labels.
- Confidence is not trustworthy out of domain.
- There is no knowledge refresh, no explanations, and (for Kev) no vision.

### Cited Findings
**Kev HN thread** (463 points / 209 comments, 2026-09-21; [HN 49783999](https://news.ycombinator.com/item?id=49783999)):
- prodigycorp: "already burnt out on all this jev talk", and Jev-shaped releases "feel driven mostly by opportunism".
- nico: an embeddings + logistic classifier gives "95% accuracy with only 50-100 examples", "<1MB", "sub 100ms", and can be retrained on-device.
- andy12_: open Jev-likes "are so bad compared to Jev" on linguistic tasks; "What makes Jev special is the training data".
- raahelb: no tool calling means knowledge-cutoff problems for local models.
- aetherspawn: wants local Jev-likes for game NPCs. jwr: spam filtering.

**Red Hat benchmark thread** "Decision models like Jev don't beat LLM-as-a-judge or traditional classifiers" (168 points / 75 comments, 2026-10-02; [HN 49933476](https://news.ycombinator.com/item?id=49933476); [Red Hat article](https://developers.redhat.com/articles/2026/10/02/benchmarking-ai-decision-models-against-traditional-guardrails)). Replies:
- segmondy: before decision models you could pick only two of "general, fast and cheap".
- mellosouls: decision models are "ideally placed for prototyping", after which you move to local or other options.
- Havoc: "somewhere between classifier and fat LLM".
- dominotw: the test prompts were "too trivial".

**Measured comparisons**
- **Opper, Jev vs Kev-4B** (362 fresh items):
  - Accuracy within about 2 points.
  - Kev's calibration error was 0.125 and 0.137, against Jev's 0.027 and 0.049, on Stack Exchange and GitHub.
  - Kev was trained on inputs of 384 tokens or fewer and "misses details buried in long documents".
  - Kev cost about half per 1,000 calls on short inputs.
  - Kev was weaker on paraphrase (74.5% vs 87.0%). — [Opper blog, 2026-09-25](https://opper.ai/blog/jev-vs-kev-open-decision-model)
- **Hightouch**: "Jev alone trails Opus by about 6 points on harder cases". Calibrated confidence makes escalation work. — [Hightouch, 2026-11-04](https://hightouch.com/blog/llm-judges-identity-resolution)

**Practitioner quotes and limits**
- Armin Ronacher on Jev: "it delegates the hallucination problem a little bit to the user". — [TNW, 2026-09-22](https://thenextweb.com/news/typesafe-jev-decision-model-vercel-fastest-adopted)
- **Home Assistant forum** reactions to HA-Jev:
  - "sounds like an AI replacing a Bayesian sensor" (vajdum); "categorizers" (NathanCu).
  - Laya's base checkpoint scores poorly without fine-tuning.
  - The author's own limits: confidence is uncalibrated, and the integration should not control locks or heaters.
  - Questions about local llama.cpp use and CPU performance went unanswered. — [HA forum, 2026-09-19](https://community.home-assistant.io/t/jev-a-decision-model-for-home-assistant-sensors-automation-actions-and-an-assist-agent/1025669)
- Microsoft's Achint Srivastava: "'benchmaxed' models fall flat under real enterprise usage very quickly". — [TechCrunch, 2026-11-17](https://techcrunch.com/2026/11/17/as-decision-model-use-skyrockets-is-customization-is-the-next-frontier/)

**Skepticism about bias and moat**
- "Perplexity and Cloudflare decision models carry China bias": 114 points / 97 comments. — [Hirundo via HN 50688934, 2026-11-29](https://news.ycombinator.com/item?id=50688934)
- "Jev is probably Qwen3.5-35B-A3B": 349 points / 94 comments. — [modaic.dev via HN 50648823, 2026-11-25](https://news.ycombinator.com/item?id=50648823)

**Most popular community uses by HN attention**
- Games and simulations: "Jev Plays Pokémon Red" 282 points; "Jev meets the Trolley Problem" 656 points; "Jevman" Pac-Man benchmark 82 points.
- Developer tooling: "Jev in 25 Lines of Python" 692 points; "Build your own decision model" 480 points.
- Distillation: "Jevstiller – distill Jev into a local model, with a disagreement bound" 67 points.
- No physical or device Show HN post scored above 10 points. — [HN Algolia search, 2026-12-19](https://hn.algolia.com/?q=jev)
- Physical items found on HN: "I used Jev to control a swarm of 15 simulated drones" (3 points); "Jev for Home Assistant" (1 point); "RoboJev" (4 points); NeuDecide (2 points); "Show HN: Vyne, a 205MB on-device decision model" (2 points). — [HN 49759706](https://news.ycombinator.com/item?id=49759706); [HN 49741371](https://news.ycombinator.com/item?id=49741371); [HN 50226125](https://news.ycombinator.com/item?id=50226125); [HN 49773767](https://news.ycombinator.com/item?id=49773767)

**Second-hand reports, not verified**
- The top HN comment on the Jev launch says it "can't emit an invalid type, but it can still emit a wrong valid value". — Secondary summary via search ([HN 49717558](https://news.ycombinator.com/item?id=49717558)); not verified in-thread.
- An Amplitude analysis found that Jev agreed with a frontier model 6–8 points more often than with the ground-truth labels. — [Amplitude (snippet only)](https://amplitude.com/blog/jev-analysis.md)

### Inferences
- What decision models do better than LLMs: cost, latency, parse-free typed output, and usable confidence for routing to humans.
- What they do better than classifiers: zero-shot use and label spaces that change without retraining.
- Where they lose:
  - against a cheap trained classifier, once labels exist;
  - against frontier LLMs, on hard or long-context cases.
- For edge and physical uses, the recurring "missing" list is:
  - small open models that take vision and audio (Kev is text-only; d1-omni and Clef-omni exist but have licence or size caveats);
  - calibration that survives quantisation and fine-tuning;
  - explanations for audit;
  - a way to refresh knowledge without retraining.
- Community energy peaked in the launch weeks (Sept–Oct 2026). Later physical projects are mostly single-author, low-star repos (opinion).

### Gaps
- Reddit (r/LocalLLaMA, r/homeassistant, r/robotics) could not be reached: site-restricted searches returned no Reddit pages, so Reddit sentiment is **unknown**.
- X/Twitter sentiment was not sampled directly.
- The Jev launch HN thread (1,989 points / 520 comments) was not read in full.

## 4. Are enterprises or industries adopting decision models for audit, compliance, triage or moderation? Is anyone running them on-premises for data residency?

### Takeaway
Moderation, triage and guardrails are where real (mostly software) adoption is documented. Documented examples are Vercel, Cloudflare, EmDash, Arcjet, Dataiku tests and contact-center studies, plus many moderation and security-triage repos.

Data-residency demand is real but is mostly being met by:
- hosted alternatives (EU-hosted Kev at Opper; Privatemode's EU confidential-computing judge; Microsoft-Decision-1.1 on Azure);
- in-platform runs (Snowflake);
- on-device packaging (Foundry Local Kev).

I found no named regulated enterprise publicly running Kev on-premises.

### Cited Findings
**Moderation, triage and guardrails**
- Vercel's command-safety classifier moved to Jev. — [TNW, 2026-09-22](https://thenextweb.com/news/typesafe-jev-decision-model-vercel-fastest-adopted)
- Cloudflare uses Clef internally for domain classification and proposes T&S, support-triage and bot uses. — [Cloudflare, 2026-10-01](https://blog.cloudflare.com/clef-decision-models/)
- EmDash moderates its plugin registry with Clef. — [EmDash, 2026-10-07](https://emdashcms.com/blog/how-emdash-uses-clef-to-moderate-the-plugin-registry)
- A contact-center study gives deployment guidance: calibrate routing thresholds, measure no-answer recall. It reports JEV as the cheapest measured judge at $0.10 per 1,000 judgments. — [arXiv 2611.22949, ~2026-11](https://arxiv.org/pdf/2611.22949)
- Moderation and security-triage repos:
  - brainstormity/Jev-Moderation-Bot (52★, Discord)
  - phoenix1331/laravel-jev-moderation and filament-jev-moderation (review queues with pass/flag/block)
  - CodeAlive-AI/mastra-jev-moderation (7★)
  - JevForge/jev-security-sentinel (SAST/SCA/IaC gate returning PASS/WARN/BLOCK/REVIEW; active 2026-12-19)
  - win4r/jev-security-scan (11★)
  - jeremymungai/jev-security-playground (SOC triage, phishing, BEC)
  - bhaskarpraveen/jev-healthcare-support-router (healthcare support urgency demo)
  - JuneYaooo/jev-healthcare-lab (16★; Jev vs DeepSeek on 96 healthcare tasks)
  - — [GitHub search, 2026-12-19](https://github.com/brainstormity/Jev-Moderation-Bot); [JevForge/jev-security-sentinel](https://github.com/JevForge/jev-security-sentinel); [JuneYaooo/jev-healthcare-lab](https://github.com/JuneYaooo/jev-healthcare-lab)
- A LevelUp article (opinion) argues enterprises should limit JEV to low-risk uses until TypeSafe obtains compliance certifications. — [LevelUp/gitconnected](https://levelup.gitconnected.com/the-risks-of-using-jev-ai-in-enterprise-software-5d39ffc72842)

**Data residency, on-premises and on-device**
- Opper hosts Kev-4B **in the EU** behind its gateway. — [Opper, 2026-09-25](https://opper.ai/blog/jev-vs-kev-open-decision-model)
- Privatemode serves a Jev-like judge (GLM-5.3-Flash, prefilled choice index) "hosted in the EU" with confidential computing and attestation. Price: about €62 per million text decisions, against about €16 for Jev. No customers named. — [Privatemode, 2026-09-24](https://www.privatemode.ai/blog/system-one-from-glm-flash)
- Microsoft is rolling out Microsoft-Decision-1.1 on Azure. — [TechCrunch, 2026-11-17](https://techcrunch.com/2026/11/17/as-decision-model-use-skyrockets-is-customization-is-the-next-frontier/)
- Microsoft's Foundry Local Kev-0.8B (CPU/CUDA/WebGPU) was added 2026-11-11. — [Azure/azureml-assets](https://github.com/Azure/azureml-assets/blob/main/assets/models/foundrylocal/kev-0.8b/description.md)
- Snowflake shows an open-weight Jev-class model run inside Snowflake "which avoids sending data to a separate API" (search snippet only; the page returned 403). — [Snowflake developers blog](https://www.snowflake.com/en/developers/blog/decisions-are-all-you-need-run-jev-class-decision-models-on-snowflake/)
- Cloudflare says it "doesn't read, store, or train on requests or responses" unless customers opt into fine-tuning. — [Cloudflare, 2026-10-01](https://blog.cloudflare.com/clef-decision-models/)
- A community Kev adapter for Thai PDPA (data-protection) guarding exists (11 downloads). — [HF Datchthana/kev-thai-pdpa-guard](https://huggingface.co/Datchthana/kev-thai-pdpa-guard)
- EstateDrawer runs its decision model on-device because of data sensitivity. — [EstateDrawer, 2026-12-10](https://estatedrawer.com/blog/on-device-gemma-decision-model/)

### Inferences
- The residency buyer is real (EU hosting, confidential computing, on-device packaging), but vendors and platforms are satisfying it first. A startup selling "on-prem decision models" as such would compete with Microsoft (Foundry Local, Azure), Cloudflare and Snowflake (opinion).
- An on-prem **physical-site** product (verdicts at the device, signed at event time) is a different offer, and no one was found doing it.
- Audit use appears mainly as "grade or audit sampled outputs" (Hightouch, RoboJev, Nua) rather than regulated compliance sign-off.

### Gaps
- No named bank, insurer, hospital or government agency was found running Kev, Clef, d1 or Laya on-premises.
- TypeSafe's enterprise terms (BAA, US-only, ZDR) are covered in the deep dive (E23) and not re-checked here.
- Contact-center paper authors and affiliations were not checked.

## 5. Which physical or edge use cases are discussed but not yet built? (white space)

### Takeaway
People talk about and demo physical decision uses, but almost nothing physical is deployed. Uses fall into three tiers by maturity:
- **Discussed only:** sensor-fusion verdicts for care, retail and inventory, agriculture, industrial inspection, utilities and meters, Node-RED/MQTT-native flows, Jetson products, and anything with a liability-grade evidence record.
- **Thin hobby builds:**
  - home camera alert gating (Frigate sidecars, HA binary sensors);
  - ROS 2 decision components;
  - ESP32 command gates;
  - simulated drones and arms.
- **First companies appearing:** offline robot-episode grading (Nua, RoboJev) and robot health diagnostics (robodiag).

### Cited Findings
- Robotics & Control is 1.2% of public Jev projects and 0.1% of stars (n = 2,170). — [arXiv 2609.30216, 2026-09-24](https://arxiv.org/pdf/2609.30216)
- **Simulation dominates**:
  - jev-drone: MuJoCo.
  - raghavpillai/jev-drone: "No physical drone has been tested".
  - openroboto-ai: MuJoCo xArm7.
  - arterialist: "simulation only" badge.
  - SO-101 projects: Gazebo.
  - — [RomanSlack/jev-drone](https://github.com/RomanSlack/jev-drone); [raghavpillai/jev-drone](https://github.com/raghavpillai/jev-drone); [arterialist/jev-robot](https://github.com/arterialist/jev-robot)
- **Real-hardware exceptions**:
  - RDS-2P: Kev-0.8B on an RK3588 NPU via ROS 2. — [GitHub](https://github.com/ShiWarai/RDS-2P-software)
  - robodiag: Mini Pupper 2, QYRO Q1. — [GitHub](https://github.com/YueBit/robodiag-harness)
  - ESP32-S3 gateway. — [GitHub](https://github.com/muhandis525/jev-esp32s3-gateway)
  - DeepRacer + Strands Decider. — [GitHub](https://github.com/Vivek0712/strands-robots-deepracer)
  - RoboJev's 268 real SO-101 runs. — [robo-jev.com](https://robo-jev.com/)
- **Home cameras**: frigate-decide says existing "Frigate + LLM" blueprints caption and still notify. Its own pitch is typed gating of hundreds of daily `car` events. — [frigate-decide README, 2026-10-26](https://github.com/imo-the-godfather/frigate-decide)
- **Home Assistant**: the HA-Jev author excludes safety decisions (locks, heaters). Community questions about running locally and on CPU went unanswered. — [HA forum, 2026-09-19](https://community.home-assistant.io/t/jev-a-decision-model-for-home-assistant-sensors-automation-actions-and-an-assist-agent/1025669)
- **madewithjev's 12 image builds** include only one physical input, a doorbell camera feeding Discord alerts. Its warehouse-inventory example is hypothetical. — [madewithjev, updated 2026-11-13](https://madewithjev.com/jev-images) **[low-quality directory]**
- **Liquid** markets d1 for "industrial automation" and the edge, but names no deployments. d1.2 is API-only. — [hyper.ai summary](https://hyper.ai/en/stories/567ec19b402cbefae0ca1fd55492649f); [Liquid d1.2, 2026-11-16](https://www.liquid.ai/blog/d1-2)
- **Edge orchestration exists only as preprints**: "Fast intent-driven service orchestration with jev for 6g edge networks" (arXiv 2609.23136) and "Replacing large language models with jev decision models for low-latency edge service orchestration" (arXiv 2609.22753). — cited in [arXiv 2609.30216](https://arxiv.org/pdf/2609.30216)
- **Repo-name searches with zero hits** (after 2026-09-01) for Jev/Kev/systemone combined with: ROS 2, Node-RED, MQTT, Raspberry Pi, Jetson, agriculture or farm, elderly care, fall detection, retail, inventory, inspection, warehouse. — [GitHub search API, 2026-12-19](https://github.com/search?q=jev+fall+detection&type=repositories)
- **Concept-only IoT**: a smart-meter anomaly dashboard. — [pjmenon45/Jev-IOT](https://github.com/pjmenon45/Jev-IOT) **[low-quality showcase]**
- **Robot voice control**: on-device robot-vacuum voice actions are addressed by NeuDecide (Pi 5, 206 ms). — [HF neuphonic/neudecide](https://huggingface.co/neuphonic/neudecide)
- **Game NPCs** as a desired local use (HN comment). — [HN 49783999](https://news.ycombinator.com/item?id=49783999)

**Adoption map (researcher's synthesis; tiers are opinion based on the findings above)**

| Use | Who builds today | Traction signal | Local / edge? | Status |
|---|---|---|---|---|
| Model and tool routing, agent gates | Vercel, OpenRouter users, many SDKs | 32.6% of ecosystem stars; >25% of Vercel router requests (Oct) | No (hosted) | **Crowded** |
| Moderation, T&S, security triage | Cloudflare, EmDash, Arcjet, repos | Named users, many repos | Mostly hosted | **Crowded** |
| Eval / LLM-judge replacement | Hightouch, openlayer jevals, Dataiku | Named tests | Hosted | Active |
| Robot episode grading (offline) | Nua (YC), RoboJev | 2 entrants, benchmarks | Server GPU | **Early** |
| Robot health / diagnostics | robodiag (23★) | 1 open project | Hosted Jev | Early |
| ROS 2 decision component | EmbodiedAgents (83★), RDS-2P | 2 projects | Ollama / NPU | Thin |
| Home camera alert gating | frigate-decide, frigate-decisions, camera-sensors, doorbell build | 0★ repos | Mixed (Ollama local; Gemini/Jev hosted) | **Thin, hobby** |
| Smart-home sensors / automations | HA-Jev (93★), Homey app, hass_local_openai_llm | Forum interest | Mostly hosted | Thin |
| Microcontroller command gates | ESP32 repos (1–3★) | Minimal | Gateway hosted | Thin |
| Drones, arms, humanoids | jev-drone (307★), xArm7, G1, swarms | Stars, but simulated and dormant | Hosted | Demo only |
| On-device voice → action | NeuDecide | 642 downloads/month | Yes (Pi 5) | Early |
| On-device private docs | EstateDrawer, Foundry Local Kev | 1 shipping app | Yes | Early |
| Care, elderly, fall/night checks | — | none found | — | **Empty** |
| Retail / counter / inventory verdicts | — | none found (Fit Receipt is browser-only) | — | **Empty** |
| Industrial inspection, utilities, meters | — | concept repo only | — | **Empty** |
| Insurance loss evidence, signed event records | — | none found | — | **Empty** |
| Agriculture, vessels, remote assets | — | none found | — | **Empty** |
| Vehicles / traffic | SUMO demos, ITS classifier | 0★ | Hosted | Demo only |

### Inferences
- The empty rows match where the deep dive found a "local + calibrated verdict" buying reason: care, loss evidence, remote assets and counter verdicts. No adoption evidence contradicts treating them as open (opinion).
- The thin-hobby rows (camera gating, HA sensors) show that **demand for "fewer false alerts" is real**, but each builder rebuilds the same sidecar with 0 stars. A packaged, local, fail-open "alert verdict" layer for NVRs is unclaimed (opinion; consumer willingness to pay unknown).
- Robot data grading is becoming a category with startup entrants (Nua). It runs offline on GPUs, so it is not a low-memory edge play.

### Gaps
- No interviews or forum polls quantifying demand in the empty rows.
- The Home Assistant forum thread "What should power the intelligence in a home that behaves well?" and the HN "Ask HN: System One models for autonomous agents" (2026-10-18) were found but not read.
- Commercial NVR and camera vendors (Reolink, Ubiquiti, Verkada) were not checked for decision-model features.

## 6. Funding and market signals: money raised, pricing and usage

### Takeaway
TypeSafe raised a $40M seed (2026-09-15) and then an $870M Series A at a $7.5B valuation led by a16z (2026-10-09). There are reports, unverified, of talks above $1B at more than $10B.

Usage claims are very large but self-reported, and their definitions are loose: a trillion tokens per day, a quarter of Vercel router requests, 1.5B OpenRouter queries a week.

Every major platform has now entered: OpenAI, Google, Microsoft, AWS, Cloudflare and Liquid. That makes general decision models a commodity layer. Small-model startup funding is tiny by comparison (Sqwish $3M).

### Cited Findings
**TypeSafe funding**
- **Seed: $40M led by DCVC**, announced 2026-09-15/16. — [SiliconANGLE, 2026-09-16](https://siliconangle.com/2026/09/16/typesafe-ai-exits-stealth-with-40m-to-build-ai-for-use-by-software/); [HPCwire, 2026-09-16](https://www.hpcwire.com/aiwire/2026/09/16/typesafe-ai-emerges-from-stealth-with-40m-in-funding-with-new-model-for-composable-ai/)
  - Sacra estimates the seed post-money at about $200M (labelled an estimate). — [Sacra](https://sacra.com/c/typesafe-ai/)
- **Series A: $870M at a $7.5B valuation**, led by a16z, with Sequoia, DCVC and angels; announced 2026-10-09; Martin Casado joins the board. — [Pulse 2.0](https://pulse2.com/typesafe-raises-870-million-series-a-at-7-5-billion-valuation/); [Dealroom](https://dealroom.co/news/x-2108956624966844866-typesafe-ai-raises-870m-series-a-at-a-7-5bn-valuation-three-weeks-after/)
  - a16z's own post confirms that a16z leads but gives no amount. — [a16z, 2026-10-09](https://a16z.com/announcement/investing-in-typesafe-ai/)
- **Revenue**: a "$100M annualized run rate within seven days", attributed to Sequoia's Pat Grady. Third-party and unaudited. — [Sacra](https://sacra.com/c/typesafe-ai/)
- **Further raise**: reported talks to raise more than $1B at more than $10B. **Unverified**; the page returned 403 and only the headline/snippet was seen. — [Crypto Briefing](https://cryptobriefing.com/typesafe-ai-billion-dollar-funding-jev-model/)

**Usage**
- **Token volume**: 1 trillion tokens per day about a week after launch (CEO to WSJ). An editor asks whether gateway or synthetic traffic is included. — [AI News Weekly, 2026-10-02](https://aiweekly.co/alerts/typesafe-says-jev-reaches-25-of-fortune-500-trillion-tokens-daily)
- **Cumulative tokens**: "over one trillion tokens within three days of launch". — [Modal, 2026-10-05](https://modal.com/blog/typesafeai-case-study)
  - a16z calls them "1 trillion generated tokens", which is odd for a non-generative model. — [a16z](https://a16z.com/announcement/investing-in-typesafe-ai/)
- **OpenRouter**:
  - Jev led the 1K–10K-token context leaderboard with 15.1% of requests one week after launch. — [Modal](https://modal.com/blog/typesafeai-case-study)
  - More than 1.5 billion queries to TypeSafe models in the week before 2026-11-17. — [TechCrunch, 2026-11-17](https://techcrunch.com/2026/11/17/as-decision-model-use-skyrockets-is-customization-is-the-next-frontier/)
- **Vercel AI Gateway**:
  - Nearly 13% of Vercel's paid teams within 24 hours (fastest in the gateway's history). — [TNW, 2026-09-22](https://thenextweb.com/news/typesafe-jev-decision-model-vercel-fastest-adopted)
  - In October, "more than one in four requests on Vercel's AI model router went to decision models". — [TechCrunch, 2026-11-17](https://techcrunch.com/2026/11/17/as-decision-model-use-skyrockets-is-customization-is-the-next-frontier/)
- **Launch reach**: 150,000+ waitlist signups in 24 hours and 40M launch-post impressions (unattributed). — [Sacra](https://sacra.com/c/typesafe-ai/)
  - TypeSafe's Framer story claims 4.8M unique visitors in three days. — [Framer, via search snippet](https://www.framer.com/stories/typesafe/)
- **HN**: the Jev launch had 1,989 points / 520 comments. — [HN 49717558](https://news.ycombinator.com/item?id=49717558)

**Competitive entry (market-structure signal)**
- OpenAI Decisions API (`gpt-6-luna`, takes image input), 2026-10-06. — [Simon Willison](https://simonwillison.net/tags/decision-models)
- Google "Gemini Decision 1" (text, images, audio, video, PDF), 2026-11-11. — [Simon Willison](https://simonwillison.net/tags/decision-models)
- Microsoft-Decision-1.1 on Azure. — [TechCrunch](https://techcrunch.com/2026/11/17/as-decision-model-use-skyrockets-is-customization-is-the-next-frontier/)
- AWS Strands Decider 2B (open source), 2026-10-07, HN 286 points. — [Strands blog](https://strandsagents.com/blog/introducing-strands-decider/)
- Cloudflare Clef / Clef-flash (Apache-2.0, 2026-10-01), Clef-Omni (2026-10-09), Clef 2 (2026-12-11). — [Cloudflare](https://blog.cloudflare.com/clef-decision-models/)
- Liquid d1 (Sept–Oct), D1-Ultra (2026-10-15), d1.2 (2026-11-16). — [Liquid d1.2](https://www.liquid.ai/blog/d1-2)
- Cloudflare's "Clairic" System One extraction models (2026-10-19). — [Cloudflare](https://blog.cloudflare.com/clairic-extraction-model/)

**Startups and market sizing**
- Sqwish (UK) raised a $3M pre-seed. Its CEO estimates the "System One" market at $10–50B (opinion). — [TechCrunch, 2026-11-17](https://techcrunch.com/2026/11/17/as-decision-model-use-skyrockets-is-customization-is-the-next-frontier/)
- Nua is YC-backed; no round size was disclosed. — [Nua, 2026-10-29](https://usenua.com/blog/artificer)
- No edge- or robotics-specific decision-model funding round was found. — [search, 2026-12-19](https://techcrunch.com/2026/11/17/as-decision-model-use-skyrockets-is-customization-is-the-next-frontier/)

**Pricing data points (beyond Jev's $0.042 per million input tokens in the deep dive)**
- Privatemode: about €62 per million text decisions vs about €16 for Jev; about €270 per million image decisions. — [Privatemode](https://www.privatemode.ai/blog/system-one-from-glm-flash)
- Contact-center study: JEV at $0.10 per 1,000 judgments. — [arXiv 2611.22949](https://arxiv.org/pdf/2611.22949)
- RoboJev: about $0.19 per 1,000 answers on an H100. — [robo-jev.com](https://robo-jev.com/)
- Clef: no price stated in the launch post. — [Cloudflare](https://blog.cloudflare.com/clef-decision-models/)

**Open-model download scale (HF 30-day, 2026-12-19)**
- Largest: d1-Omni-2B-GGUF 134,809; Clef-Flash-GGUF 55,373; Kev-4B-GGUF 24,267; Laya 20,681.
- Kev base checkpoints: 2–9k each. — [HF API](https://huggingface.co/models?search=kev)

### Inferences
- TypeSafe's capital ($910M) and the entry of OpenAI, Google, Microsoft, AWS and Cloudflare make a **general** decision-model API a poor startup wedge (opinion).
- The money is in the hosted, connected-software tier. Edge and physical is unfunded and unclaimed, which is either white space or a sign of weak demand. No evidence found decides which (opinion).
- Among open models, d1-Omni and Clef see more downloads than Kev, probably because they take images and audio. For physical uses that need perception in the decision, Kev's text-only design is a competitive disadvantage (inference).

### Gaps
- No primary press release for the $870M Series A was read; amounts come from secondary outlets. a16z confirms the lead only.
- No TypeSafe revenue figure from the company itself.
- No usage numbers (API volume or deployment counts) for Liquid d1, Clef, Laya or Kev beyond Hugging Face downloads.
- OpenAI, Google and Microsoft decision-API pricing was not collected.
