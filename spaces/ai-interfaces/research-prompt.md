I'm exploring startup opportunities in how people interact with AI: interfaces beyond chat, and new devices built around AI. Research this deeply and write a sourced report.

## Context and starting hypotheses

Chat became the default interface for AI because it was easy to ship, not because it fits most tasks. I have three hypotheses:

1. **Chat is the wrong interface** for most work; people need richer, task-shaped interfaces.
2. **Screens are the limit.** Phones and laptops are the wrong form factor for AI that is always available and aware of context.
3. **Software isn't agent-ready.** AI can't do much on people's behalf because the apps and services they use weren't built for agents, and that caps what any new interface or device can deliver.

Treat these as things to test, not givens. Probe the weak spots in particular:
- Chat has enormous usage, and may be good enough for most people.
- AI-first devices have mostly flopped, while smart glasses may be an exception.
- Phone makers can absorb new AI features into the phone.
- Smart speakers already tried voice-first and stalled.
- Hardware is capital-intensive, and always-on cameras and microphones meet privacy and social resistance.

If the evidence says the real blocker is somewhere else, say so plainly.

## Questions

1. **Is chat actually the wrong interface?** What do people use AI chat for, how well does it retain them, and where does it fail (the burden of writing prompts, discoverability, multi-step and visual tasks)? Which non-chat interfaces have real usage: AI inside existing tools (inline completion, copilots in editors and documents), canvases and artifacts, generated UI, voice modes? Separate usage data from demos.
2. **Interaction patterns beyond chat.** Generated or dynamic UI, canvases and shared documents, AI embedded in existing tools, real-time voice and multimodal, ambient and proactive AI that acts without being asked, memory and personal context. For each: adoption evidence, the problem it solves, who is building it, and what is unsolved (latency, reliability, cost per interaction, privacy).
3. **New devices.** AI-first devices launched since 2023 (pins, pocket devices, smart glasses, pendants and recorders, earbuds, rings): sales, retention, returns, shutdowns, and why each worked or failed. Are smart glasses different, and why? What are Apple, Google, Meta, Samsung, Amazon and OpenAI doing in AI hardware? Does the phone absorb these features? What does the stall of smart speakers teach?
4. **Is "software isn't agent-ready" the hidden blocker?** How much of the failure of new interfaces and devices comes from AI being unable to act in the apps and services people use (booking, messaging, shopping, work tools)? What is the state of agent access: app integrations, public APIs, tool protocols such as MCP, OS-level hooks (App Intents, Android intents), computer-use agents, with reliability figures where they exist? What would have to be true for an interface without a screen to complete real tasks?
5. **Constraints.** Privacy and social acceptance of always-on cameras and microphones, recording-consent law, battery, heat and latency, on-device vs cloud inference cost, and hardware economics (bill of materials, margins, capital needs, distribution and retail).
6. **Market map and buyers.** Who is here, in software and hardware: funding, acquisitions and failures since 2023, and pricing. Compare possible payers: consumers, professionals (e.g. meeting capture), frontline and hands-busy workers (field service, warehouses, healthcare), and companies building AI products that need interface components or infrastructure. Compare a horizontal product with a vertical start and say where the evidence points. Estimate reachable market as buyers × plausible annual spend, with ranges and stated assumptions; total industry spend is not addressable revenue.
7. **Where's the opening?** Propose 3–5 buyer/problem opportunities, each written as: "For [specific buyer], when [workflow], [problem] causes [measurable cost]; today they use [alternative]." For each, give a possible first product, why now, competition, how to reach first customers, and what would kill it (e.g. a platform shipping it natively, hardware costs, privacy backlash).

Out of scope, researched separately: tools for supervising and approving what agents do; apps generated per user and overlays that modify existing apps; the speech-technology stack itself (treat voice here only as a way of interacting).

## Sources

- Prefer primary, dated sources: company announcements and filings, usage and retention data with stated methodology, device sales and shipment data from named analysts, product teardowns and reviews, HCI research (CHI, UIST and similar venues on conversational, multimodal, proactive and wearable interfaces), platform developer documentation, privacy regulation, funding announcements.
- Use user communities (r/singularity, r/ChatGPT, r/smartglasses, r/wearables, device-specific subreddits and forums, Hacker News, app-store reviews) for real pain points and the words people use.
- Separate measured usage and sales from launch hype and demos, and count several articles repeating one announcement as one source.
- Prioritize 2024–2026 data. Date every claim, flag data that is old or estimated, and separate facts from opinion.
- Do not assess founder fit; leave it Unknown. Do not add up scores or rank ideas by total.

## Output format

Markdown, in exactly this structure:

```
# <Report title>

- **Space:** ai-interfaces
- **Date:** <today, YYYY-MM-DD>
- **Type:** domain evaluation
- **Status:** draft

## Summary
<≤5 bullets. The first bullet answers: what will replace or supplement chat and screens as the way people use AI, and where can a startup win?>

## Question

## Findings
<one subsection per question 1–6>

## Hypothesis verdicts
<For each of the three hypotheses: confirmed / partly / rejected, with the evidence.>

## Assessment
| Lens | Assessment | Reason / evidence | Confidence |
| --- | --- | --- | --- |
| Potential | Low / medium / high / unknown | | Low / medium / high |
| Entry difficulty | Low / medium / high / unknown (high = harder) | | Low / medium / high |
| Founder fit | Unknown | Not assessed: no founder information provided | — |

## Buyer/problem opportunities
| Buyer / workflow | Problem / current alternative | Possible first product | Why now | Main risk |
| --- | --- | --- | --- | --- |

## Evidence
| Claim | Source (link) | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |

## Implications

## Open questions
<What needs user or customer conversations rather than desk research to answer?>

## Next step
<The cheapest useful next research step, and why.>
```
