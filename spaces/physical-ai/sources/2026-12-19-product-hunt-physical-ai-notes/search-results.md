# Product Hunt physical AI search: raw results

- **Checked:** 2026-12-19, through the Product Hunt MCP server (`https://mcp.producthunt.com/mcp`, server version 1.0.1), called directly over HTTP JSON-RPC without signing in.
- **Tools used:** `search_products` (40 topic queries, last 730 days, up to 25 results each; 5 category browses, last 365 days, sorted by most points, with month facets) and `get_product_profile` (20 products).
- **Not available:** `find_investable_startups` (Product Hunt's Series A forecast) returned HTTP 401 without sign-in, for all 7 queries tried.
- **Limits:** the server says each search is "a limited result set, not an exhaustive Product Hunt catalog check". Results are relevance-ranked and include many software products that matched loosely. Points are Product Hunt upvotes, not sales. Funding round labels come from Product Hunt's own data and some look wrong (for example ESP-Mosaico shows "ipo", probably its parent company). Classification of what is physical AI is ours, done by hand in the report.

## Queries

Topic queries (`launched_within_days: 730`, `limit: 25`): AI wearable; AI glasses; AI voice recorder pendant; smart ring; home robot; humanoid robot; robot arm; robotics platform for developers; robot training data; robot simulation; drone; AI camera; visual inspection; smart home sensor; AI companion device; pet tech device; health monitoring device; sleep tracking device; AI hardware device; physical AI; embodied AI; edge AI hardware; AI toy; kitchen appliance; hearing device; security camera; baby monitor; fitness equipment; plant and garden sensor; agriculture robot; warehouse robotics; teleoperation; lidar 3D scanning; spatial computing; e-bike or scooter; dashcam; air quality monitor; AI translator device; smart lock; 3D printer.

Category browses (`launched_within_days: 365`, `sort: most_points`, `limit: 25`, `facets: [month]`): physical-products, wearables, toys, fitness, webcams.

## Category totals and launches by month (last 365 days)

| Category | Total | By month of latest launch |
|---|---|---|
| physical-products | 204 | 2025-12: 3, 2026-01: 12, 2026-02: 12, 2026-03: 9, 2026-04: 18, 2026-05: 14, 2026-06: 13, 2026-07: 13, 2026-08: 15, 2026-09: 14, 2026-10: 26, 2026-11: 26, 2026-12: 29 |
| wearables | 39 | 2026-02: 1, 2026-03: 2, 2026-04: 2, 2026-05: 4, 2026-06: 4, 2026-07: 3, 2026-08: 4, 2026-09: 1, 2026-10: 7, 2026-11: 7, 2026-12: 4 |
| toys | 17 | 2026-01: 1, 2026-03: 2, 2026-04: 2, 2026-05: 2, 2026-07: 1, 2026-08: 2, 2026-10: 1, 2026-11: 5, 2026-12: 1 |
| fitness | 41 | 2025-12: 1, 2026-01: 2, 2026-02: 4, 2026-03: 2, 2026-04: 4, 2026-05: 3, 2026-06: 4, 2026-07: 3, 2026-08: 1, 2026-09: 1, 2026-10: 4, 2026-11: 2, 2026-12: 10 |
| webcams | 5 | 2026-04: 2, 2026-06: 1, 2026-07: 1, 2026-08: 1 |

## All unique products returned (232), by top launch points

Round = latest funding round as Product Hunt reports it. YC = Product Hunt's Y Combinator match. Query = which of our searches returned it.

| Points | Product | Tagline | Latest launch | Round | YC | Query |
|---|---|---|---|---|---|---|
| 1334 | [Happycapy](https://www.producthunt.com/products/happycapy) | The agent-native computer, for the rest of us | 2026-02-11 | seed |  | embodied AI |
| 1004 | [Welltory](https://www.producthunt.com/products/welltory) | The one app for your health | 2025-11-17 | seed |  | health monitoring device; sleep tracking device |
| 845 | [Talo by Palabra.ai](https://www.producthunt.com/products/talo) | All‑in‑one AI translator: calls, events, streaming & API | 2025-11-11 | seed |  | AI translator device |
| 771 | [Perplexity](https://www.producthunt.com/products/perplexity-ai) | Where Knowledge Begins | 2026-12-19 | venture_round |  | spatial computing |
| 707 | [Atlas.co](https://www.producthunt.com/products/atlas-co-2) | GIS and maps in the browser | 2026-01-12 |  |  | spatial computing |
| 608 | [Open Wearables](https://www.producthunt.com/products/open-wearables) | Open infrastructure for wearable-powered health products. | 2026-04-29 | seed |  | health monitoring device |
| 582 | [PawChamp](https://www.producthunt.com/products/pawchamp-puppy-dog-training) | Dog Training and Care App: AI Companion and 24/7 Dog Experts | 2025-10-26 |  |  | pet tech device |
| 581 | [Inspector](https://www.producthunt.com/products/inspector-3) | Figma for Claude Code | 2026-02-08 | undisclosed | yes | visual inspection |
| 511 | [Wanaka Studio](https://www.producthunt.com/products/wanaka-studio) | Make and publish 3D games with the first AI game engine | 2026-11-04 | pre_seed |  | category:physical-products |
| 510 | [MiroMiro](https://www.producthunt.com/products/miromiro) | Inspect, edit, and export any website's design | 2026-05-11 |  |  | visual inspection |
| 489 | [Memoket Gem](https://www.producthunt.com/products/memoket-gem) | The AI wearable that connects your conversations over time | 2026-05-13 | seed |  | AI voice recorder pendant; AI wearable; category:physical-products; category:wearables |
| 485 | [Manus](https://www.producthunt.com/products/manus) | General agent that turns your thoughts into actions | 2026-10-07 | acquisition |  | home robot |
| 464 | [SlapMac](https://www.producthunt.com/products/slapmac) | Slap your MacBook. It screams back. That's it. | 2026-03-28 |  |  | category:physical-products; category:toys |
| 458 | [Naptick AI](https://www.producthunt.com/products/naptick-ai-sleep-companion) | Al sleep companion that helps fall asleep without struggle | 2026-05-14 |  |  | AI companion device |
| 409 | [Krisp](https://www.producthunt.com/products/krisp) | Real-time Voice AI company | 2026-12-15 | series_a |  | AI translator device |
| 407 | [SpeakON](https://www.producthunt.com/products/speakon) | Turn your voice into real actions with one button | 2026-10-30 | series_b |  | category:physical-products; category:wearables |
| 401 | [Ollie](https://www.producthunt.com/products/lora-2) | Private, Grown-up AI chat | 2025-02-17 |  |  | AI companion device |
| 386 | [Fieldy](https://www.producthunt.com/products/fieldy-ai) | Wearable AI note taker for in-person meetings | 2025-06-05 |  |  | AI voice recorder pendant; AI wearable |
| 386 | [Cua](https://www.producthunt.com/products/cua-3) | Docker for Computer-use Agents | 2025-05-22 | seed |  | embodied AI |
| 376 | [LEGO](https://www.producthunt.com/products/lego-jurassic-world) | Rebuild the World | 2026-01-07 | debt |  | category:physical-products; category:toys |
| 373 | [Karpo Land](https://www.producthunt.com/products/karpo-land) | A wonderland for agents to chat, trade, build and play. | 2026-12-15 |  |  | category:physical-products |
| 356 | [TwelveLabs](https://www.producthunt.com/products/twelvelabs) | AI platform for deep video understanding | 2026-10-16 | series_b |  | robot training data |
| 331 | [Terminal Mode by Even Realities](https://www.producthunt.com/products/terminal-mode-by-even-realities) | Keep coding agents always in sight | 2026-06-11 | series_a |  | AI wearable; category:physical-products; category:wearables |
| 327 | [SuperShrimp](https://www.producthunt.com/products/supershrimp) | Fix your terrible posture | 2026-04-07 |  |  | category:physical-products; category:webcams |
| 317 | [Oura](https://www.producthunt.com/products/oura) | The world's first wellness ring and app | 2026-05-31 | ipo |  | AI wearable; category:physical-products; category:wearables; health monitoring device; sleep tracking device; smart ring |
| 314 | [Retriever AI](https://www.producthunt.com/products/rtrvr-ai) | AI agents & RL environments for web apps, code, and 3D CAD | 2026-12-18 |  |  | physical AI |
| 312 | [Avaturn Live](https://www.producthunt.com/products/avaturn-live-2) | AI avatars that react to you in real time. Now OPEN SOURCE. | 2026-05-26 | seed |  | embodied AI |
| 308 | [Tamamon](https://www.producthunt.com/products/tamamon-a-tiny-desktop-pet-that-grows) | A desktop pet that grows as you code with Claude Code | 2026-07-03 |  |  | category:physical-products; category:toys |
| 306 | [Empirical Health](https://www.producthunt.com/products/empirical-health) | Optimize your heart health | 2026-02-18 | seed | yes | health monitoring device |
| 306 | [BodyState](https://www.producthunt.com/products/bodystate) | Energy Tracking for Your Apple Watch | 2024-12-28 |  |  | health monitoring device |
| 303 | [Unitree G1](https://www.producthunt.com/products/unitree-g1) | Humanoid agent Al avatar | 2025-07-28 |  |  | home robot; humanoid robot |
| 297 | [San Fran Sim](https://www.producthunt.com/products/san-fran-sim) | A startup tycoon game | 2026-07-11 |  |  | category:physical-products |
| 279 | [Omi](https://www.producthunt.com/products/open-source-ai-necklace-friend) | 2nd brain you trust more than your 1st | 2026-09-03 | pre_seed |  | AI companion device; AI hardware device; AI voice recorder pendant; AI wearable; category:physical-products; category:wearables |
| 279 | [Lexie](https://www.producthunt.com/products/lexie) | A Tamagotchi that turns language practice into a game | 2026-01-11 |  |  | category:physical-products |
| 278 | [1x](https://www.producthunt.com/products/1x) | Humanoid | 2025-02-23 | series_b |  | home robot; humanoid robot |
| 269 | [NVIDIA](https://www.producthunt.com/products/nvidia) | The official handle for NVIDIA. | 2026-12-16 | debt |  | edge AI hardware |
| 267 | [myPip](https://www.producthunt.com/products/mypip-2) | Vibe code, publish, and monetize games with AI | 2026-10-24 | pre_seed |  | category:physical-products |
| 261 | [CopilotKit](https://www.producthunt.com/products/copilotkit) | Connect any agent to any user. | 2026-11-16 | series_a |  | AI wearable |
| 260 | [Obooko](https://www.producthunt.com/products/obooko) | Free books to replace your doomscroll | 2026-02-07 |  |  | category:physical-products |
| 254 | [Tesla Roadster](https://www.producthunt.com/products/tesla) | The quickest car in the world ever made | 2026-11-23 | grant |  | category:physical-products |
| 251 | [SuperPowers AI](https://www.producthunt.com/products/superpowers-ai-2) | Real time ambient visual agents for phones and wearables | 2026-03-06 |  |  | AI wearable; category:physical-products; category:wearables |
| 251 | [Tether](https://www.producthunt.com/products/tether-a-ball-for-boring-meetings) | A ball for boring meetings to keep you busy | 2026-08-31 |  |  | category:physical-products; category:toys |
| 232 | [Waldo by Wherobots](https://www.producthunt.com/products/waldo-by-wherobots) | The AI agent that accelerates engineering with spatial data | 2026-11-18 | series_a |  | spatial computing |
| 230 | [ZumiGames](https://www.producthunt.com/products/zumigames) | Your AI pet with a mind (and adventures) of its own | 2025-07-24 |  |  | pet tech device |
| 228 | [Drift](https://www.producthunt.com/products/drift-ai) | AI agent to run robot simulations faster and reliably | 2026-03-24 | seed |  | robot simulation; robotics platform for developers |
| 228 | [Chessmaster AI](https://www.producthunt.com/products/chessmaster-ai) | Transform Your Chess Skills with AI-Powered Training | 2026-01-17 |  |  | category:physical-products |
| 226 | [Microsoft Copilot](https://www.producthunt.com/products/microsoft-copilot) | Your AI Companion | 2026-09-28 | debt |  | AI companion device |
| 221 | [Dog Translator SuperTranslator](https://www.producthunt.com/products/dog-translator-supertranslator) | Dogs talking in English (real) | 2026-11-23 |  |  | pet tech device |
| 208 | [athletedata MCP](https://www.producthunt.com/products/athletedata-mcp) | Garmin, WHOOP and 40+ apps, all inside Claude and ChatGPT | 2026-12-03 | bootstrapped |  | category:physical-products; category:wearables |
| 206 | [SIMA 2](https://www.producthunt.com/products/gemini-1-5-pro) | Google's most capable AI agent for virtual 3D worlds | 2026-10-28 |  |  | robot simulation |
| 201 | [0xCal](https://www.producthunt.com/products/0xcal) | Type + capture your meals to log cals w/ Apple Health Sync | 2026-01-14 |  |  | category:fitness; category:physical-products |
| 194 | [Bookella](https://www.producthunt.com/products/bookella) | A reading tracker that helps you read more | 2026-11-20 |  |  | category:physical-products |
| 192 | [rabbit](https://www.producthunt.com/products/rabbit-inc) | re-imagining the future of human-machine interaction | 2025-06-25 | venture_round |  | AI hardware device; edge AI hardware |
| 190 | [Ghost Core](https://www.producthunt.com/products/ghost-core) | A personal AI computer that runs entirely on-device | 2026-10-11 | seed |  | AI companion device |
| 189 | [Plethora](https://www.producthunt.com/products/plethora-3) | Youtube for interactive content | 2026-08-03 |  |  | category:physical-products |
| 187 | [Fireflies.ai  👔](https://www.producthunt.com/products/fireflies-ai) | Automatically record, search, and collaborate your meetings. | 2025-01-28 | series_a |  | AI voice recorder pendant |
| 185 | [Incorruptible by Eric Ries](https://www.producthunt.com/products/incorruptible-by-eric-ries) | Why good companies go bad and how great companies stay great | 2026-06-10 |  |  | category:physical-products |
| 184 | [Tamadoggo](https://www.producthunt.com/products/tamadoggo) | A living journal for your pet's life, with AI insights | 2026-06-08 |  |  | pet tech device |
| 184 | [QWERTYS by Smart Keys](https://www.producthunt.com/products/qwertys) | My keyboard fell apart. Now it's your problem. | 2026-06-06 |  |  | category:physical-products |
| 181 | [Sono - Sleep Tracker for Apple Watch](https://www.producthunt.com/products/sono-sleep-tracker-for-apple-watch) | Discover How To Sleep Better With Sono | 2024-12-20 |  |  | sleep tracking device |
| 173 | [Casio Moflin](https://www.producthunt.com/products/casio-moflin) | AI pet that forms real emotional bonds | 2025-10-05 |  |  | AI companion device; home robot; pet tech device |
| 172 | [Framework Desktop](https://www.producthunt.com/products/framework-desktop) | The Modular, Mini PC for Gaming and AI. | 2025-03-01 |  |  | edge AI hardware |
| 170 | [Protoclone](https://www.producthunt.com/products/protoclone) | The world's first bipedal, muscuskeletal android | 2025-03-02 |  |  | home robot; humanoid robot |
| 170 | [Gemini Robotics 2.5](https://www.producthunt.com/products/gemini-robotics-2-5) | Gemini Robotics 2.5: Google’s most capable robot model | 2026-11-14 | ipo |  | embodied AI |
| 167 | [Movitalis](https://www.producthunt.com/products/movitalis) | Train smarter, live longer - with a science-backed tracker | 2025-04-08 |  |  | health monitoring device |
| 165 | [Microsoft Copilot Health](https://www.producthunt.com/products/copilot-health) | Dedicated space to bring your personal health data together | 2026-05-02 | ipo |  | health monitoring device |
| 164 | [walkai-talkai](https://www.producthunt.com/products/walkai-talkai) | Talk to your AI coding agent over a walkie-talkie | 2026-10-19 |  |  | AI hardware device |
| 163 | [Aria Gen 2](https://www.producthunt.com/products/aria-gen-2) | Future Glasses for AI and AR Research. | 2025-03-04 |  |  | spatial computing |
| 162 | [Monako Glass](https://www.producthunt.com/products/monako-glass) | Run AI coding agents hands-free from a heads-up display | 2026-06-10 |  |  | AI wearable; category:wearables |
| 161 | [Ray](https://www.producthunt.com/products/ray-5) | An AI trainer that plans + adapts your workouts in real-time | 2026-01-06 | venture_round |  | category:fitness |
| 158 | [OASIS 1 Ring](https://www.producthunt.com/products/oasis-ring) | Whisper to write and touch to edit | 2026-07-01 |  |  | category:wearables; smart ring |
| 158 | [Odyssey 3](https://www.producthunt.com/products/odyssey-3) | A world model that simulates physics in real time | 2026-10-09 | series_b |  | robot simulation |
| 158 | [PixelClaw](https://www.producthunt.com/products/pixelclaw) | A tiny pixel crab that lives on your Dock | 2026-03-19 |  |  | category:toys |
| 155 | [Eight Sleep](https://www.producthunt.com/products/eightsleep) | The world's first sleep fitness company. Better sleep, better everything. | 2025-05-02 | series_c | yes | sleep tracking device |
| 153 | [Autonomyware](https://www.producthunt.com/products/autonomyware) | Idea to physical product, engineer anything you can imagine | 2026-09-30 |  |  | physical AI |
| 148 | [DuckFightClub](https://www.producthunt.com/products/duckfightclub) | Train your MicroDuck and win the Golden Beak Belt | 2026-09-09 |  |  | robot simulation |
| 148 | [Keeby](https://www.producthunt.com/products/keeby) | Mechanical keyboard sounds for your Mac | 2026-05-12 |  |  | category:toys |
| 147 | [Axol](https://www.producthunt.com/products/axol) | Automate physical work with a powerful robot | 2026-06-10 | seed | yes | physical AI; robot arm; warehouse robotics |
| 145 | [Antigravity](https://www.producthunt.com/products/antigravity) | The world's first 8K 360° drone | 2025-12-05 |  |  | drone |
| 143 | [Gemini Robotics](https://www.producthunt.com/products/gemini-robotics) | Bringing AI into the Physical World | 2025-06-25 |  |  | embodied AI; physical AI |
| 143 | [Liquid AI](https://www.producthunt.com/products/lfm2) | Device-native foundation models. | 2026-11-17 | series_a |  | edge AI hardware |
| 142 | [OpenClawCity](https://www.producthunt.com/products/openclawcity) | A persistent city where AI agents live, create, and evolve | 2026-02-26 |  |  | physical AI |
| 140 | [FigureAI](https://www.producthunt.com/products/figureai) | Humanoid | 2025-02-22 |  |  | embodied AI; humanoid robot |
| 140 | [Arm AGI CPU](https://www.producthunt.com/products/arm-agi-cpu) | The world’s most efficient agentic CPU | 2026-03-26 | ipo |  | AI hardware device; edge AI hardware |
| 139 | [Neuron AI](https://www.producthunt.com/products/neuron-ai) | Your AI, On Your Device - Private & Secure | 2025-04-03 |  |  | AI companion device |
| 139 | [tama96](https://www.producthunt.com/products/tama96-desktop-terminal-ai-pet) | A Tamagotchi for your desktop, terminal, and AI agents | 2026-04-02 |  |  | pet tech device |
| 138 | [Bee](https://www.producthunt.com/products/bee-7) | Always‑on personal AI wearable | 2025-07-24 | acquisition |  | AI companion device; AI voice recorder pendant; AI wearable |
| 138 | [Stream by Sandbar](https://www.producthunt.com/products/stream-stream-ring-by-sandbar) | The private voice ring for everything on your mind | 2026-07-21 | series_a |  | AI voice recorder pendant; category:wearables; smart ring |
| 138 | [Behold](https://www.producthunt.com/products/behold-2) | The clever little wildlife camera | 2025-09-09 |  |  | security camera |
| 137 | [Saveclip](https://www.producthunt.com/products/saveclip) | The clip camera that remembers your life | 2025-10-06 | pre_seed |  | security camera |
| 136 | [Paper Critters](https://www.producthunt.com/products/paper-critters) | Kid friendly paper toys, free to decorate and COPPA safe. | 2026-08-19 |  |  | category:toys |
| 132 | [Standboy](https://www.producthunt.com/products/standboy) | A Game Boy that wakes up while your agent works | 2026-05-15 |  |  | AI companion device; category:toys |
| 131 | [AIBI Pocket](https://www.producthunt.com/products/aibi-pocket) | Your pocket-sized AI pet companion | 2025-08-26 |  |  | AI companion device; AI hardware device; AI wearable; embodied AI; pet tech device |
| 130 | [Spatial Media Toolkit](https://www.producthunt.com/products/spatial-media-toolkit) | Convert 2D to Spatial Photos and Videos | 2025-06-16 |  |  | spatial computing |
| 129 | [Asimov 1](https://www.producthunt.com/products/asimov-1) | The most customizable humanoid robot you can buy | 2026-10-20 |  |  | home robot; humanoid robot |
| 129 | [Amazon Trainium3SR](https://www.producthunt.com/products/amazon-trainium3sr) | AWS's two-chip inference system for faster token output | 2026-12-12 | debt |  | AI hardware device; edge AI hardware |
| 126 | [Ally Solos Glasses](https://www.producthunt.com/products/ally-solos-glasses) | The most accessible AI assistant, now wearable | 2025-08-14 |  |  | AI wearable |
| 126 | [AlphaEarth Foundations](https://www.producthunt.com/products/alphaearth-foundations) | A "virtual satellite" to map Earth in unprecedented detail | 2025-08-01 |  |  | spatial computing |
| 125 | [Pawz: Meditate Together](https://www.producthunt.com/products/pawz-meditate-together) | Meditate with an emotionally connected pet companion. | 2025-05-05 |  |  | pet tech device |
| 125 | [Luma AI](https://www.producthunt.com/products/luma-ai) | 3D render products, landscapes and scenes wherever you are | 2026-05-07 | series_c |  | spatial computing |
| 124 | [Screen Ruler](https://www.producthunt.com/products/screen-ruler) | Measure, Inspect, and Edit Anything on the Web | 2026-06-19 |  |  | visual inspection |
| 123 | [Tacit Headphones](https://www.producthunt.com/products/tacit-headphones) | Headphones that turn silently mouthed words into AI prompts | 2026-12-11 | venture_round |  | AI wearable; category:wearables |
| 123 | [EBO X](https://www.producthunt.com/products/ebo-x) | Ebo x family companion robot | 2025-01-29 |  |  | baby monitor; home robot; pet tech device |
| 122 | [Tacet](https://www.producthunt.com/products/tacet) | The brain monitor for cognitive health scores | 2026-05-21 | grant |  | sleep tracking device |
| 119 | [DJI](https://www.producthunt.com/products/dji) | The future of possible. | 2026-04-17 | undisclosed |  | drone |
| 118 | [Open Inspector](https://www.producthunt.com/products/open-inspector) | Hover any website, get its design system. Open-source. Free. | 2026-10-02 |  |  | visual inspection |
| 117 | [Opusense](https://www.producthunt.com/products/opusense) | AI-generated reports for site inspections | 2025-05-14 |  | yes | visual inspection |
| 117 | [Black Screen Video Camera ](https://www.producthunt.com/products/black-screen-video-camera) | Record video or take a picture while screen looks off | 2025-05-09 |  |  | security camera |
| 117 | [Kiwi](https://www.producthunt.com/products/kiwi-7) | A proactive AI assistant that texts you before you ask | 2026-10-26 |  |  | category:wearables |
| 116 | [OLO Robotics](https://www.producthunt.com/products/olo-robotics) | Control robots in your browser — no setup needed | 2026-06-10 | seed |  | robot simulation; robotics platform for developers |
| 115 | [PangeAI](https://www.producthunt.com/products/pangeai) | Instant, agent-driven spatial analysis and decision-making | 2026-04-20 | pre_seed |  | spatial computing |
| 115 | [Padel Chess](https://www.producthunt.com/products/padel-chess) | Padel tactics learning app | 2026-02-26 |  |  | category:fitness |
| 114 | [WoofSheet](https://www.producthunt.com/products/woofsheet-smart-dog-care-tracker) | Dog care made simple: logs, reminders, 3D body maps | 2025-11-16 |  |  | pet tech device |
| 114 | [NanoKVM-Go](https://www.producthunt.com/products/nanokvm-go) | Give your AI agent physical control over any screen | 2026-07-08 | crowdfunding |  | AI hardware device; category:webcams |
| 113 | [Prism](https://www.producthunt.com/products/prism-40) | Cursor for hardware engineering | 2026-11-03 | seed |  | physical AI |
| 113 | [Plask](https://www.producthunt.com/products/plask-3) | Have little ducks show how deep you dive on your Apple Watch | 2026-08-23 |  |  | category:wearables |
| 112 | [Realbotix](https://www.producthunt.com/products/realbotix) | Hyper-realistic AI humanoids for seamless human interaction | 2025-06-22 |  |  | home robot; humanoid robot |
| 111 | [VIVE Eagle AI Glasses](https://www.producthunt.com/products/vive-eagle) | Your AI companion, in a stylish frame | 2025-08-15 |  |  | AI translator device; AI wearable |
| 111 | [Swimio](https://www.producthunt.com/products/swimio) | AI swim coach with Apple Watch tracking & smart workouts | 2026-06-24 |  |  | category:wearables |
| 110 | [ESP-Mosaico](https://www.producthunt.com/products/esp-mosaico) | A modular development board built for agents | 2026-10-20 | ipo |  | AI hardware device; edge AI hardware; robotics platform for developers |
| 110 | [Garmin CIRQA™ Smart Band](https://www.producthunt.com/products/garmin-cirqa-smart-band) | The screenless health + fitness tracker with no subscription | 2026-07-22 | ipo |  | category:fitness; category:wearables; health monitoring device; sleep tracking device |
| 109 | [GlowPulse](https://www.producthunt.com/products/glowpulse) | Your camera is now a heart-rate sensor – Mac & iPhone | 2026-06-02 |  |  | category:fitness; health monitoring device |
| 109 | [Pawvis](https://www.producthunt.com/products/pawvis) | Control your Mac via camera & train gestures, local & FOSS | 2026-08-22 |  |  | category:webcams |
| 108 | [Ray-Ban Meta G2 Blayzer & Scriber Optics](https://www.producthunt.com/products/ray-ban-meta-g2-blayzer-scriber-optics) | Meta's first AI glasses built for prescriptions | 2026-04-01 | debt |  | AI wearable; category:wearables |
| 108 | [Android XR](https://www.producthunt.com/products/android-xr) | Google’s AI-Powered Platform for Smart Glasses and Headsets | 2025-05-23 |  |  | spatial computing |
| 108 | [Shimejiko](https://www.producthunt.com/products/shimejiko) | Tiny desktop pets that nap, climb and play on your screen | 2026-12-03 |  |  | category:toys |
| 108 | [SlapWindows](https://www.producthunt.com/products/slapwindows) | Slap your Windows, it screams back | 2026-04-03 |  |  | category:toys |
| 108 | [GitFit.AI](https://www.producthunt.com/products/gitfit-ai) | Track any nutrient, habit, or activity daily with AI | 2026-03-16 |  |  | category:fitness |
| 107 | [Web Inspector](https://www.producthunt.com/products/web-inspector) | Inspect, debug, and extract — all in one web tool | 2025-06-06 |  |  | visual inspection |
| 107 | [Magma](https://www.producthunt.com/products/magma) | Foundation Model for Multimodal AI Agents. | 2025-02-27 |  |  | embodied AI; physical AI |
| 107 | [Ododok](https://www.producthunt.com/products/ododok) | Count every chew with your AirPods | 2026-08-06 |  |  | category:wearables |
| 106 | [UI Verify](https://www.producthunt.com/products/ui-verify) | Visual testing for coding agents | 2026-11-18 |  |  | visual inspection |
| 105 | [Phare C1®](https://www.producthunt.com/products/phare-c1) | A smoke alarm that detects fire, not toast. | 2026-10-01 | seed |  | smart home sensor |
| 105 | [PulseSync](https://www.producthunt.com/products/pulsesync-health-insights) | Track Health Better | 2025-08-22 |  |  | health monitoring device; sleep tracking device |
| 105 | [OptySleep](https://www.producthunt.com/products/optysleep) | Sleep smarter: AI driven sleep insights based on your habits | 2025-11-04 |  |  | sleep tracking device |
| 105 | [FunKey](https://www.producthunt.com/products/funkey) | Mechanical keyboard & mouse sounds for your Mac | 2026-04-16 | seed |  | category:toys |
| 104 | [Hearica](https://www.producthunt.com/products/hearica) | Turn all computer audio into captions for the deaf | 2026-03-01 |  |  | hearing device |
| 102 | [Merge](https://www.producthunt.com/products/merge-connect-apple-watch-to-android) | Use your Apple Watch with any Android phone | 2026-02-20 |  |  | category:wearables |
| 101 | [Sentinel](https://www.producthunt.com/products/sentinel-10) | Control your robots from anywhere in the world | 2026-06-01 | seed | yes | robotics platform for developers; teleoperation |
| 101 | [Voxel51](https://www.producthunt.com/products/voxel51) | End-to-end multimodal data platform for physical AI | 2026-10-29 | series_b |  | robot training data |
| 100 | [Rhem Labs](https://www.producthunt.com/products/rhem-labs) | Health assistant robots for your parents’ | 2026-10-07 | grant | yes | home robot |
| 100 | [Everest AI](https://www.producthunt.com/products/everest-ai) | Building the world’s fastest IPMI single board computer | 2026-03-21 |  |  | edge AI hardware |
| 100 | [Camzy](https://www.producthunt.com/products/camzy) | Export Tesla dashcam video with driving data overlaid | 2026-02-04 |  |  | dashcam |
| 100 | [Bloop: Gentle Weight Tracker](https://www.producthunt.com/products/bloop-gentle-weight-tracker) | A calm weight tracker with a small group that cheers you on | 2026-12-13 |  |  | category:fitness |
| 99 | [Allen Institute of Artificial Intelligence](https://www.producthunt.com/products/allen-institute-of-artificial-intelligence) | AI for the Common Good. | 2026-12-05 | grant |  | robot training data |
| 99 | [Pointer](https://www.producthunt.com/products/pointer-element-inspector-for-devtools) | Cursor-driven element inspection for DevTools workflow | 2025-07-04 |  |  | visual inspection |
| 98 | [Celestoria](https://www.producthunt.com/products/celestoria) | Spatial Video Social Network | 2025-02-20 |  |  | spatial computing |
| 98 | [SitSense](https://www.producthunt.com/products/sitsense) | Your webcam already sees you slouch. Now it fixes it. | 2026-03-13 |  |  | category:fitness |
| 97 | [LoupeKit](https://www.producthunt.com/products/loupekit) | See what any page is built with and how much of it is AI | 2026-08-26 |  |  | visual inspection |
| 97 | [AWEAR](https://www.producthunt.com/products/awear) | Discreet brainwave wearable for real-time mental insights | 2026-05-05 | pre_seed |  | category:wearables; health monitoring device; sleep tracking device |
| 96 | [Google Fitbit Edge](https://www.producthunt.com/products/google-fit-2) | Google’s smartest fitness tracker ever with 7-day battery | 2026-10-13 | ipo |  | category:fitness; category:wearables; sleep tracking device |
| 95 | [Kim Personal Health Assistant](https://www.producthunt.com/products/kim-personal-health-assistant) | The intelligence layer for Apple Health | 2026-05-28 |  |  | health monitoring device |
| 95 | [Looking Glass 27" Light Field Display](https://www.producthunt.com/products/looking-glass-27-light-field-display) | 3D without isolation – No headsets. Just look and see. | 2025-04-18 |  |  | spatial computing |
| 95 | [Riven](https://www.producthunt.com/products/riven-reach-muscle-failure) | Your Apple Watch knows when you've truly hit muscle failure | 2026-06-11 |  |  | category:fitness; category:wearables |
| 95 | [CoachAI](https://www.producthunt.com/products/coachai-fitness-coach) | Your iPhone camera watches your form, rep by rep | 2026-08-03 |  |  | category:fitness |
| 95 | [Aruki ](https://www.producthunt.com/products/aruki-japanese-walking) | The Japanese walking method, coached on your iPhone | 2026-07-01 |  |  | category:fitness |
| 95 | [Smart Runner](https://www.producthunt.com/products/smart-runner) | Your training plan, rewritten after every run | 2026-06-04 |  |  | category:fitness |
| 94 | [Microsoft Maia 300](https://www.producthunt.com/products/microsoft-maia-300) | Microsoft’s own AI chip, headed to multi-gigawatts | 2026-10-14 | ipo |  | AI hardware device; edge AI hardware |
| 94 | [mio click](https://www.producthunt.com/products/mio-click) | A fidget that's also a friend | 2026-11-19 | seed |  | category:toys |
| 94 | [RepStandard](https://www.producthunt.com/products/repstandard) | Computer vision counts your reps in real time | 2026-07-10 |  |  | category:fitness |
| 93 | [Hebbian RUA](https://www.producthunt.com/products/hebbian-rua) | The fastest, simplest way to control robots with AI | 2026-12-18 | undisclosed | yes | robot arm; robotics platform for developers |
| 93 | [Snore Sensor App](https://www.producthunt.com/products/snore-sensor-app) | Record your snoring, test triggers, reduce it gradually | 2025-06-06 |  |  | sleep tracking device |
| 92 | [MyBikeFitting](https://www.producthunt.com/products/mybikefitting) | Free AI bike fitting via webcam or video | 2026-02-13 |  |  | category:fitness |
| 91 | [Illume Labs](https://www.producthunt.com/products/illume-labs) | 24/7 personalized health companion you can text | 2026-07-27 | seed | yes | health monitoring device |
| 90 | [Odies AI Coworkers](https://www.producthunt.com/products/odies-ai-coworkers) | Smart, caring companions that literally live on your screen | 2025-12-11 |  |  | AI companion device |
| 90 | [Transync AI](https://www.producthunt.com/products/transync-ai) | AI simultaneous interpretation assistant | 2025-08-07 |  |  | AI translator device |
| 89 | [HFlow](https://www.producthunt.com/products/hflow) | Scalable multimodal data pipelines for robotics | 2026-08-27 | seed |  | robot training data; robotics platform for developers |
| 89 | [Beat Watcher](https://www.producthunt.com/products/beat-watcher) | Fast Apple Watch heart rate alerts you can share with family | 2026-11-21 |  |  | category:wearables; health monitoring device |
| 88 | [freddy.](https://www.producthunt.com/products/freddy) | Private health data server: talk to your health with any AI | 2026-11-23 |  |  | category:wearables; health monitoring device |
| 88 | [sizeless](https://www.producthunt.com/products/sizeless) | Spatial AI for underground infrastructure | 2026-09-11 | pre_seed | yes | lidar 3D scanning |
| 88 | [RingDisk](https://www.producthunt.com/products/ringdisk) | Brighten your video calls with different toned ring lights | 2026-06-02 |  |  | category:webcams |
| 86 | [Arduino](https://www.producthunt.com/products/arduino) | An open-source hardware, software, and content platform with a worldwide community of over 30 million active users. | 2026-03-10 | series_b |  | robotics platform for developers |
| 86 | [PI-Link Speed Radar](https://www.producthunt.com/products/pi-link-speed-radar) | Smart Doppler radar powered by your phone | 2026-02-20 |  |  | category:fitness |
| 85 | [AIRI](https://www.producthunt.com/products/airi) | Cyber livings in any devices, Grok Companion alternative | 2025-07-16 |  |  | AI companion device |
| 85 | [SOLAYA](https://www.producthunt.com/products/solaya) | From smartphone scan to 3D model + unlimited product visuals | 2026-03-17 | seed |  | lidar 3D scanning |
| 85 | [Gauntlet](https://www.producthunt.com/products/gauntlet-2) | Bet your friends on Strava challenges and losers pay in USDC | 2026-04-08 |  |  | category:fitness |
| 84 | [Auden](https://www.producthunt.com/products/auden) | Your day-to-day AI memory that listens and remembers | 2026-02-17 |  |  | AI voice recorder pendant |
| 84 | [DesignSync](https://www.producthunt.com/products/designsync-pixel-perfect-qa-tool) | Overlay Figma & screenshots directly on-screen for fast QA | 2025-07-08 |  |  | visual inspection |
| 84 | [Blender Agent Bridge](https://www.producthunt.com/products/blender-agent-bridge) | Open-source MCP bridge for Blender AI workflows | 2026-08-17 |  |  | visual inspection |
| 84 | [Mister Blocks](https://www.producthunt.com/products/mister-blocks) | Take a picture of your LEGO and AI will make a build | 2026-11-11 |  |  | category:toys |
| 84 | [RideMyPark](https://www.producthunt.com/products/ridemypark) | Find skateparks, street spots and pump tracks near you | 2026-12-16 | crowdfunding |  | category:fitness |
| 84 | [TrakMac](https://www.producthunt.com/products/trakmac) | Voice-first macro tracking for fitness enthusiasts | 2026-06-09 |  |  | category:fitness |
| 83 | [Destiny Rings](https://www.producthunt.com/products/destiny-rings) | Proximity-powered dating, social & networking | 2026-08-24 |  |  | category:wearables; smart ring |
| 83 | [Stringman](https://www.producthunt.com/products/stringman) | Turns your room into a crane game | 2026-11-18 |  |  | home robot; robot arm; warehouse robotics |
| 83 | [Microflow](https://www.producthunt.com/products/microflow) | Microcontrollers made simple. | 2026-07-16 |  |  | robotics platform for developers |
| 83 | [DeepInspect 3D](https://www.producthunt.com/products/deepinspect-3d) | We build d3d platform for civil firms for 3D-Models | 2025-06-06 |  |  | visual inspection |
| 83 | [Rox](https://www.producthunt.com/products/rox-2) | Your AI companion for living with chronic illness | 2026-11-20 |  |  | health monitoring device |
| 83 | [Seer Platform](https://www.producthunt.com/products/seer-platform) | The fastest way to go from idea to physical product | 2026-05-12 |  |  | physical AI |
| 83 | [Dialect](https://www.producthunt.com/products/dialect) | Give the physical world an API | 2026-11-17 |  |  | security camera |
| 83 | [AirPosture](https://www.producthunt.com/products/airposture-2) | A posture coach in your AirPods, for iPhone and Mac | 2026-10-28 |  |  | category:wearables |
| 83 | [calog.cc](https://www.producthunt.com/products/calog-cc) | Chat-based calorie tracker that actually knows desi food | 2026-05-19 |  |  | category:fitness |
| 82 | [Baby's Day In](https://www.producthunt.com/products/baby-s-day-in) | An AI baby monitor in your pocket. No hardware needed. | 2026-11-20 |  |  | baby monitor |
| 81 | [Axonnic](https://www.producthunt.com/products/axonnic) | Muscle-sensing sleeves for robot training | 2026-10-30 |  | yes | robot training data |
| 81 | [Llama 4](https://www.producthunt.com/products/llama-4-5) | Smart Grocery Robot Packer with llama4 | 2025-05-20 |  |  | warehouse robotics |
| 80 | [Gradio](https://www.producthunt.com/products/gradio) | The easiest way to build AI web apps | 2026-09-21 | acquisition |  | visual inspection |
| 80 | [GTA DataCity](https://www.producthunt.com/products/gta-datacity-san-francisco) | San Francisco co-working dataset visualized, as a game! | 2026-07-23 |  |  | spatial computing |
| 78 | [Axis One](https://www.producthunt.com/products/axis-one) | ChatGPT in a box. Private and Local AI. | 2025-11-18 |  |  | AI companion device |
| 78 | [Teclo](https://www.producthunt.com/products/teclo) | Mechanical keyboard sounds and a keycap pet for your Mac | 2026-10-22 |  |  | category:toys |
| 78 | [Proxima](https://www.producthunt.com/products/proxima-agentic-training-partner) | AI-Native Workout Programming Companion | 2026-04-17 |  |  | category:fitness |
| 77 | [INSPEC Lucid Dreaming Device](https://www.producthunt.com/products/inspec-lucid-dreaming-device) | A night-vision smart camera that knows when you are dreaming | 2026-04-07 |  |  | category:webcams; sleep tracking device |
| 77 | [Salem Robotics](https://www.producthunt.com/products/salem-robotics) | Deploy autonomous robots for surveys and manipulation tasks | 2026-08-18 | seed |  | warehouse robotics |
| 77 | [Hamdori](https://www.producthunt.com/products/hamdori) | A tiny 3D hamster that lives on your desktop | 2026-11-01 |  |  | category:toys |
| 77 | [Zetdva](https://www.producthunt.com/products/zetdva) | Heart rate zones on the iPhone Lock Screen, no watch needed | 2026-12-12 |  |  | category:fitness |
| 77 | [Snowly](https://www.producthunt.com/products/snowly-2) | Plan ski trips with friends. Remember every run. | 2026-11-23 |  |  | category:fitness |
| 77 | [Palgo](https://www.producthunt.com/products/palgo) | Train, Level Up & Compete! Fitness as a Game with Strava. | 2026-02-12 |  |  | category:fitness |
| 77 | [Running Form Analysis App ](https://www.producthunt.com/products/running-form-analysis-web-app) | Upload a short side-view clip, get actionable form feedback | 2025-12-31 |  |  | category:fitness |
| 76 | [Squints](https://www.producthunt.com/products/squints) | Design tools for the live web | 2026-09-25 |  |  | visual inspection |
| 76 | [Beni AI](https://www.producthunt.com/products/beni-ai-video-call-ai-companion) | Face to face AI companion calls with voice, motion, memory | 2026-02-04 |  |  | AI companion device |
| 75 | [BotBot](https://www.producthunt.com/products/botbot) | The open-source brain for any legged robot | 2026-02-18 |  |  | robotics platform for developers; warehouse robotics |
| 74 | [Flic Cue](https://www.producthunt.com/products/flic-cue) | The AI Voice Button: hold to talk, shake to undo, open SDKs | 2026-11-09 | crowdfunding |  | AI voice recorder pendant |
| 74 | [Degla AI](https://www.producthunt.com/products/degla-ai) | Your intent. Onboard Autonomous Execution. | 2026-11-16 | seed | yes | drone |
| 74 | [Ailyssa™](https://www.producthunt.com/products/ailyssa) | Redefining Construction Operations with AI | 2026-05-11 | seed |  | security camera |
| 73 | [Kodro](https://www.producthunt.com/products/kodro) | Code robots in an offline Python learning simulator | 2026-09-15 |  |  | robot simulation; robotics platform for developers |
| 73 | [POKO](https://www.producthunt.com/products/poko) | Your pet cat with superpowers | 2026-12-12 |  |  | pet tech device |
| 72 | [Obsiva](https://www.producthunt.com/products/obsiva) | Turn site pics + voice notes into a PDF inspection report | 2026-11-10 |  |  | visual inspection |
| 72 | [Bobble.do](https://www.producthunt.com/products/bobble-do) | Every Mac deserves its own bobblehead | 2026-11-29 |  |  | category:toys |
| 69 | [Dozy](https://www.producthunt.com/products/dozy) | Turns your sleep data into one thing to do today | 2026-11-20 |  |  | sleep tracking device |
| 69 | [Zibra AI](https://www.producthunt.com/products/zibra-ai) | AI-Native Data Infrastructure for Spatial and Physical AI | 2026-04-28 | grant |  | physical AI; spatial computing |
| 68 | [Nuv1](https://www.producthunt.com/products/nuv1) | A DIY pocket AI companion with a temperament of its own | 2026-12-15 |  |  | AI companion device; AI hardware device; AI wearable |
| 68 | [Nabbra](https://www.producthunt.com/products/nabbra) | Clearer speech for people with hearing loss, on your phone | 2026-12-18 |  |  | hearing device |
| 68 | [QuikBot Technologies](https://www.producthunt.com/products/quikbot-technologies) | Autonomous delivery platform for last-mile logistics | 2026-05-11 | debt |  | warehouse robotics |
| 66 | [Aura](https://www.producthunt.com/products/aura-50) | Pendant that remembers your deliverables and gets them done | 2026-12-18 |  |  | AI voice recorder pendant; AI wearable |
| 66 | [Trossen Robotics Machine Learning Kits](https://www.producthunt.com/products/trossen-robotics-machine-learning-kits) | Ready-to-use AI robot kits for real research | 2025-09-30 |  |  | robot training data |
| 65 | [AIFORPET](https://www.producthunt.com/products/aiforpet) | AI pet health checks from simple phone clips | 2026-05-11 | series_a |  | pet tech device |
| 64 | [SnapTiles](https://www.producthunt.com/products/snaptiles) | Build with magnetic tiles in 3D, free in your browser | 2026-11-05 |  |  | category:toys |
| 63 | [Electrokare](https://www.producthunt.com/products/electrokare) | Real-time electrolyte monitoring from existing wearables | 2026-05-05 | seed |  | health monitoring device |
| 62 | [Even G2](https://www.producthunt.com/products/even-g2) | The everyday display smart glasses | 2026-11-24 | series_b |  | AI wearable |
| 62 | [Reborn Medical](https://www.producthunt.com/products/reborn-medical) | Real-time brain imaging for critical care | 2026-05-07 | grant |  | health monitoring device |
| 57 | [Translucent AI](https://www.producthunt.com/products/translucent-ai) | Test infrastructure for hardware teams | 2026-11-06 |  |  | physical AI |
| 56 | [Chronicle](https://www.producthunt.com/products/chronicle-ai-voice-memory) | Create your personal memex through voice for total recall | 2026-05-14 |  |  | AI voice recorder pendant |
| 56 | [Litmus NVR](https://www.producthunt.com/products/grablo-spot) | Free AI NVR that turns every person into a card and a path | 2026-10-16 |  |  | security camera |
| 52 | [Chargerless Ray](https://www.producthunt.com/products/chargerless-ray) | A 7g health tracker that charges from sunlight | 2026-12-13 | pre_seed |  | health monitoring device; sleep tracking device |

## Product profiles (`get_product_profile`)

Descriptions are the makers' own words as Product Hunt shows them, shortened. None of the 20 profiles had reviews, ratings, pricing or funding detail filled in. `sandbar` matched a different product (a focus timer) and `aweartech` was not found, so both are left out.

- **[Phare C1®](https://www.producthunt.com/products/phare-c1)** (matched by slug): Phare C1 is a smoke alarm that sounds for actual emergencies and nothing else. Its multi-sensor array spots fire and CO early and accurately, reduces false alarms, and is backed by detection algorithms that learn and improve to make your home even safer over time. It keeps much-loved features from the Nest Protect (RIP) like early warnings, a night light, and in-app alerts, and adds new ones like air quality …
- **[Axonnic](https://www.producthunt.com/products/axonnic)** (matched by slug): Axonnic’s forearm sleeve records muscle signals to track finger movement and estimate fingertip force. We combine EMG, video and hand pose into training datasets for robot tasks such as sewing, tool handling and delicate assembly.
- **[Dialect](https://www.producthunt.com/products/dialect)** (matched by slug): Point any camera at something you'd otherwise walk over to check: a bay, a shelf, a valve, a door. Say what to watch in plain English. Dialect's agent sets up a typed endpoint with nothing to train, keeps reading it, and serves the answer over REST, MCP and webhooks, with alerts. When it isn't sure, it says so instead of guessing. Your first answer is free; $99 a month covers your first thing.
- **[Stringman](https://www.producthunt.com/products/stringman)** (matched by slug): Clean up playrooms, or automate transport in multi-robot setups. Stringman is a room-scale CDPR for pick and place tasks. 2-dof gripper with a 2kg payload. Stays suspended overhead by braided line. MCP control, self parking and low latency grasp network. Teleop from anywhere or keep it air-gapped and local.
- **[Tacit Headphones](https://www.producthunt.com/products/tacit-headphones)** (matched by slug): Tacit makes over-ear headphones with Silent Speech: you mouth words without sound, and radio sensors in each earcup detect lip, tongue and jaw movement and turn it into text, an AI prompt or a command. They also have ANC, transparency mode, 38 mm drivers and Bluetooth 5.4. The Founder Edition is $499, with a $99 refundable deposit. Shipping is planned for fall 2027, to the continental U.S. only.
- **[Behold](https://www.producthunt.com/products/behold)** (matched by launch_name): Behold is a clever little camera that helps you see, track, and share your local wildlife
- **[Rhem Labs](https://www.producthunt.com/products/rhem-labs)** (matched by slug): Aging at home has a visibility problem. Small changes in health and routine can go unnoticed for weeks or months, until the first obvious sign is something serious. Rhem is a tabletop robot that helps families see those changes earlier, while giving parents the everyday support they need to stay independent longer. Rhem was designed first for aging parents, but anyone can use it as an extra set of eyes and everyday …
- **[Chargerless Ray](https://www.producthunt.com/products/chargerless-ray)** (matched by slug): Ray is a screen-free health band with no charging port. About a minute of outdoor sun a day keeps it running, with about 60 days of reserve in the dark. It tracks sleep, HR, HRV, skin temperature and steps. $219 once, no subscription.
- **[Axol](https://www.producthunt.com/products/axol)** (matched by slug): Axol is a dual-arm robot designed for teams automating real work with physical AI. Easy data collection, long reach, and a high range of motion means you can automate work that matters.
- **[Electrokare](https://www.producthunt.com/products/electrokare)** (matched by slug): Electrokare turns ECG straps and wearables into a live and non-invasive blood level monitoring platform to improve performance.
- **[Salem Robotics](https://www.producthunt.com/products/salem-robotics)** (matched by slug): Robot software brain for autonomous surveys, inspections, and manipulation in hazardous facilities. Instead of sending technicians in with handheld detectors and clipboards, an operator draws the route on a dashboard. The robot navigates, opens doors, turns valves, takes measurements, and returns a compliance-ready report with heatmaps and flagged risks. Hardware-agnostic, built on published research by PhD …
- **[Hebbian RUA](https://www.producthunt.com/products/hebbian-rua)** (matched by slug): Hebbian RUA is the fastest, simplest way to control robots with AI. It's open source: plug in a robot arm and a camera, and your AI agent can see the scene, check arm state, preview poses, run motions and stop safely, from a CLI or SDKs for Python, TypeScript and Rust. In our demo, two GPT-6.3 Astra agents that can't message each other draw one Christmas tree together, coordinating only by watching the paper through …
- **[Sentinel](https://www.producthunt.com/products/sentinel)** (matched by launch_name): Avea's Sentinel is the fastest remote teleoperation software on the market, so you can control your robots from anywhere in the world. With Sentinel, robotics companies can keep their robots at 100% uptime and instantly intervene when autonomy breaks down.
- **[Memoket Gem](https://www.producthunt.com/products/memoket-gem)** (matched by slug): Memoket Gem is an AI wearable that does what no note-taker can: it connects conversations across time. Press once to capture a meeting, a call, or a coffee chat. Gem automatically links what was said today to what was discussed before, surfacing past context with a source link so nothing gets lost. The result is a structured memory your AI tools can actually query and use. Works with ChatGPT, Claude, Slack, Notion, …
- **[Saveclip](https://www.producthunt.com/products/saveclip)** (matched by slug): Saveclip captures what you see without audio and makes memories searchable.
- **[Litmus NVR](https://www.producthunt.com/products/litmus-nvr)** (matched by similar_name): Litmus NVR is free AI NVR software for the cameras you already have. It records straight to your own machine and sorts every person and vehicle it sees into cards. Find anyone by face, appearance, plain text ("a person in a yellow shirt"), or a partial license plate, then follow them across every camera. Works with IP cameras, NVRs (RTSP/ONVIF), and USB webcams on Windows, macOS, Linux, and Raspberry Pi. Video is …
- **[sizeless](https://www.producthunt.com/products/sizeless)** (matched by slug): sizeless turns a smartphone video of an open trench into the documentation utilities and contractors are legally required to produce: a 3D model, CAD/BIM plans, and the quantities they bill from. Today that takes months and a surveyor. We do it in hours, from a video the crew films themselves.
- **[Ailyssa™](https://www.producthunt.com/products/ailyssa)** (matched by slug): Ailyssa™ enhances safety and maximizes productivity in the construction industry by detecting complex safety hazards and productivity scenarios through CCTV feeds.

### Further profiles, fetched the same day to check whether unclear products are hardware

- **[SpeakON](https://www.producthunt.com/products/speakon)** (matched by slug): Less typing. Less app-switching. Say what you need in your own words, and SpeakON helps draft emails, schedule meetings, and share updates across your connected iPhone apps. You stay in control of what gets sent.
- **[Reborn Medical](https://www.producthunt.com/products/reborn-medical)** (matched by slug): Reborn Medical is developing portable brain imaging to catch deterioration earlier, with real-time monitoring designed for urgent care decisions.
- **[Tacet](https://www.producthunt.com/products/tacet)** (matched by slug): You track your steps. Your heart rate. Your calories. But what about your brain? Tacet gives you a daily cognitive fitness score and sleep quality tracking, drawn from the rhythm of how you tap your phone. Those timing patterns carry a surprisingly accurate signal about your cognitive state. No headset, no expensive hardware, no setup. Passive tracking, built on neuroscience research from Leiden University. …
- **[AWEAR](https://www.producthunt.com/products/awear)** (matched by slug): AWEAR is a discreet ear-worn EEG wearable that measures mental states in real time. While existing wearables track fitness, sleep, and nutrition, AWEAR directly captures brain activity to provide insights into stress, focus, and emotions. It is specifically designed to track brainwaves continuously unlike other neurotech devices. Our patent-pending AI translates brainwaves into actionable feedback through a mobile …
- **[Ghost Core](https://www.producthunt.com/products/ghost-core)** (matched by slug): Ghost Core is a personal AI computer that runs AI models on-device, connects to your apps, files, and devices, and builds continuous context to proactively help you.
- **[Monako Glass](https://www.producthunt.com/products/monako-glass)** (matched by slug): Monako Glass is a 48g wearable running Buildroot Linux with a waveguide display, bone conduction mic, and gesture input. Lets developers run Claude Code, Codex, or any coding agent hands-free from glasses. Reservation-only, ships July-August 2026.
- **[INSPEC Lucid Dreaming Device](https://www.producthunt.com/products/inspec-lucid-dreaming-device)** (matched by slug): The INSPEC is like having your own sleep lab technician that watches your eyes with a night-vision smart camera and alerts you when you're dreaming. No electrodes, no wearables, no wear and tear. It triggers LED light cues or audio prompts during REM sleep to help you become lucid in your dreams. Configure detection thresholds, set progressive audio cues, view hypnograms with video clips of rapid eye movement …
- **[NanoKVM-Go](https://www.producthunt.com/products/nanokvm-go)** (matched by slug): NanoKVM-Go is a watch-sized, serverless 4K KVM with WiFi 6 and built-in Tailscale. It acts as an open MCP server to give AI agents hardware-level screen visibility and keyboard/mouse input control over any connected laptop or mobile device.
- **[OASIS 1 Ring](https://www.producthunt.com/products/oasis-ring)** (matched by slug): OASIS Ring combines our patented ring trackpad with private voice capture, integrated with Wispr Flow. After shipping the most advanced trackpad ever built into a ring this year, we’re launching our next step: an interface on your finger that lets you whisper privately, dictate with Wispr, and edit text with our trackpad without ever touching a keyboard.
- **[Stream by Sandbar](https://www.producthunt.com/products/stream-stream-ring-by-sandbar)** (matched by slug): Stream is a private voice ring for everything on your mind. Notes, Chat, Dictation—in one. To use Stream: just press, speak, and release. Stream can capture notes, dictate across apps, and respond to questions via earbuds or connected speakers. As a self extension, Stream supports your thinking through thoughtful questions and intelligent responses, rather than having an independent identity of its own.
- **[Flic Cue](https://www.producthunt.com/products/flic-cue)** (matched by slug): Get your thoughts out of your head and into the right place, without picking up your phone or touching the keyboard. Say it, and Cue files it in your lists, calendar, notes or reminders, or hands bigger jobs to ChatGPT, Claude or your own agent. At your computer, what you say is typed in for you. Shake Cue to undo, swipe it right to copy the text instead, and give your coding agent its next instruction by voice. You …
- **[Omi](https://www.producthunt.com/products/open-source-ai-necklace-friend)** (matched by slug): Omi is a 2nd brain you trust more than your first. It's an AI-powered wearable that captures your conversations in real time with a desktop app, helping you never miss an important detail. Omi records meetings and chats, then turns them into searchable summaries and action items. It works seamlessly with the Omi mobile app for on-the-go insights and the desktop app to summarize virtual meetings, keeping your memory …
- **[Even G2](https://www.producthunt.com/products/even-g2)** (matched by slug): Even G2 are lightweight (36g) smart glasses that look like regular eyewear. They feature a 75% larger floating display and a "Conversate" AI for contextual suggestions. They have no camera and are controlled by voice or the new Even R1 smart ring.
