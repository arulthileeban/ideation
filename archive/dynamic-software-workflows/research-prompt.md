I'm exploring startup opportunities in software that reshapes itself per user and improves itself from how it's used. Research this deeply and write a sourced report.

## Context and starting hypothesis

Most people use software they can't change. They want features the vendor will never prioritize: a missing button, a shortcut, a view that fits how they work, a link between two apps. Most of these small features never justify a vendor's or an engineer's time, so people work around them by hand. Coding agents can now generate small features quickly, so software could in principle reshape itself for each user and improve itself from how it's used.

My hypothesis: the blocker is no longer building the feature, it's the platforms. Operating systems and closed apps don't let anyone but the vendor change software, and that lock is tightest on mobile (iOS and Android). The opening is either an **overlay** that adds features to existing apps without the vendor's permission, or a **new AI-native platform** where apps are generated or reshaped per user.

Treat this as something to test, not a given. Probe the weak spots in particular:
- Most users historically never change defaults or customize anything; demand may be limited to power users.
- Overlays break when the underlying app updates, and platform owners can ban them.
- Software that changes itself is unpredictable and a security risk.
- Apple, Google, Microsoft and the AI labs may build this into their platforms themselves.

If the evidence says the real blocker is somewhere else, say so plainly.

## Questions

1. **Is the demand real?** What evidence is there of unmet feature demand in software people already use: public feature-request boards and how much of what's requested gets built, how many users change settings or install extensions, userscripts, Shortcuts or Tasker automations, and who those users are. What have people actually paid for customization (plugins, extensions, no-code tools, automation apps)? Separate what people did from what they say they want.
2. **How locked is each platform, and is it loosening?** For mobile (sandboxing, app-store rules, accessibility APIs, Shortcuts and App Intents, Android intents and automation, sideloading and alternative app stores under the EU Digital Markets Act or other regulation), desktop (accessibility APIs, scripting, plugins) and web/SaaS (browser extensions, Manifest V3, userscripts, public APIs): where is the lock tightest, where is it loosening, and what do platform rules say about apps that modify or automate other apps?
3. **The overlay approach.** What exists (browser extensions and userscripts, browser features that restyle or extend sites, accessibility-based automation, computer-use agents, mobile automation apps, RPA), and why do these products live or die? Find evidence on breakage when apps update, platform bans and terms-of-service enforcement, security and privacy problems, and distribution. How reliably can computer-use agents operate mobile and desktop apps today?
4. **The AI-native platform approach.** What has launched since 2023 in generated apps, generated UI and AI-native operating systems or devices, with traction and failures? What are Apple, Google, Microsoft, OpenAI, Anthropic and Meta doing about software generated or reshaped per user, and about agents that act inside apps? What gap is left for a startup once the platforms move?
5. **Software that improves itself.** What is the track record of adaptive interfaces and software that changes itself based on usage (HCI research and shipped products)? What goes wrong with trust, predictability, testing, support and security when every user's software is different?
6. **Prior art: why hasn't this happened already?** Malleable software and end-user programming (HyperCard, spreadsheets, Smalltalk, Ink & Switch's malleable-software work), no-code and low-code tools, and AI app builders. What did each show about who customizes software and what they will pay? Does AI change the outcome this time, and why or why not?
7. **Market map and buyers.** Who is here: funding, acquisitions and failures since 2023. Compare possible payers: consumers, prosumers and power users, small businesses, enterprise IT that wants staff to customize tools safely. Compare a horizontal platform with a vertical start (one app ecosystem or one industry) and say where the evidence points. Estimate reachable market as buyers × plausible annual spend, with ranges and stated assumptions; total industry spend is not addressable revenue.
8. **Where's the opening?** Propose 3–5 buyer/problem opportunities, each written as: "For [specific buyer], when [workflow], [problem] causes [measurable cost]; today they use [alternative]." For each, give a possible first product, why now, competition, how to reach first customers, and what would kill it (e.g. a platform policy change, vendor bans, a platform shipping it natively).

Focus on the overlay and AI-native platform approaches. Selling an SDK to app vendors so their own users can generate features is out of focus; mention it only if the evidence strongly favors it over both.

## Sources

- Prefer primary, dated sources: platform policies (App Store Review Guidelines, Google Play and Chrome Web Store policies), developer documentation, regulatory texts and compliance reports (e.g. the EU Digital Markets Act), HCI research (CHI, UIST and similar venues on customization, adaptive interfaces and end-user programming), company announcements, funding announcements, app-store and usage data with stated methodology.
- Use user communities (r/shortcuts, r/tasker, r/androidapps, r/ios, userscript and extension communities, Hacker News, public feature-request boards) for real requests and the words people use.
- Separate documented usage and traction from launch announcements and demos, and count several articles repeating one announcement as one source.
- Prioritize 2024–2026 data. Date every claim, flag data that is old or estimated, and separate facts from opinion.
- Do not assess founder fit; leave it Unknown. Do not add up scores or rank ideas by total.

## Output format

Markdown, in exactly this structure:

```
# <Report title>

- **Space:** dynamic-software-workflows
- **Date:** <today, YYYY-MM-DD>
- **Type:** domain evaluation
- **Status:** draft

## Summary
<≤5 bullets. The first bullet answers: is the platform lock, rather than building the feature, what stops software from reshaping itself per user, and where is there an opening?>

## Question

## Findings
<one subsection per question 1–7>

## Hypothesis verdict
<Confirmed / partly / rejected, with the evidence. Say separately how the overlay and the AI-native platform approaches hold up.>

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
