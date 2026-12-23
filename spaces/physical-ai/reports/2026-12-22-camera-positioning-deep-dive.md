# Camera-based drone positioning: the need is real, but the product is taken. The opening is proving when a position can be trusted

- **Space:** physical-ai
- **Date:** 2026-12-22
- **Type:** idea evaluation
- **Status:** draft

**Desk research only: no vendor or buyer calls, no test flights and no software run. Estimates and opinions are labelled. The export and legal points are research, not legal advice. Scope is navigation only; targeting and weapon guidance are excluded.**

## Summary

- **Recommendation (opinion): change it.** Do not build another camera positioning system. Test a checker that tells the drone whether a position is **trusted, degraded or unknown**, whichever vendor supplies it.
- **Positioning is crowded and partly free.** Vydar sells a 40 g plug-in module. Open code called NGPS reports 2.94 m error in its authors' own flights [G01, G02].
- **Being confidently wrong is the unsolved part.** In one study, a stronger matching model was wrong by about 6 km on average on one flight, and still answered on 95% of frames [G03].
- **No buyer is confirmed.** No civilian buyer with a budget was found. A smaller drone maker without its own system is the best first call [G04].
- **Cheapest next step:** 15 interviews, plus a two- to three-week test on recorded flights.

## Question

Drones lose their way where GPS is jammed or faked. Can a camera system that works out position from images be a business for a team of two or three, and what should it do first?

This builds on the [2026-12-19 navigation notes](../sources/2026-12-19-gnss-denied-navigation-notes/) and on idea 3, the position trust layer, in [POTENTIAL-IDEAS.md](../../../POTENTIAL-IDEAS.md#3-position-trust-layer-for-drones-and-robots).

## Findings

### 1. Is the problem real?

**Yes for defence, and only partly shown for civilian work.**

- In June 2025, a Lithuanian pilot said two colleagues had crashed drones because of interference. Commercial flights were banned in the Klaipėda port area [G05].
- ESA is funding a project that lets inspection drones switch to camera guidance when GPS fails [G06].
- **Missing:** a costed loss for inspection, mapping or delivery, and any insurer that requires a GPS backup [G04].

### 2. How crowded is it?

| Group | Examples | What it means |
|---|---|---|
| **Large companies** | Palantir, Vantor, Honeywell, Auterion | Already sell to defence |
| **Funded startups** | Tera AI, Vermeer, Theseus, Sightec | Years of flight tests ahead of us |
| **European specialists** | Vydar, Spectacular AI, and others; 12 profiled | None publishes a price or an independent accuracy test |
| **Low-cost hardware** | MicoVIO at €102; UNIBIRD at US$399 | They track movement, so error grows with distance |
| **Free code** | NGPS, GeoAnchor | Good daytime results on familiar land |

Sources: [G01, G02, G07].

### 3. What works and what does not?

| Condition | State |
|---|---|
| **Daytime, textured land, current map** | Mostly works |
| **Plain farmland, forest** | Weak; some flights fail completely |
| **Old maps or changed ground** | Weak, and hard for the system to notice |
| **Night over plain or changed land** | Hardest. One study found trustworthy fixes on only 6% of frames; an easier test claims 97% |
| **Snow, fog, smoke** | No reliable results in metres found |

Sources: [G02, G03].

**Map rights are a hidden problem.** NGPS used Google Earth imagery, and the notes say Google's terms prohibit this kind of use. No licence was found that clearly allows map images to be stored on customers' drones [G02, G03].

### 4. Where is the opening?

**In knowing when the position is wrong.**

- A drone that knows it is lost can slow down, climb, turn back or land. One that is confidently wrong flies away.
- GeoAnchor already has a free warning flag. It caught 94.8% of large errors, so about one in 20 got through. It gives no false-alarm rate and has not been flown [G08].
- Projecting a video onto a scene made one camera navigation system wrong by up to 252 m [G09].
- **No independent comparison of commercial products was found.** Vendors cannot credibly grade themselves (opinion).

**What a small security team could own (opinion):** a rights-cleared library of failures, and independent evidence across vendors. The checking method itself is easy to copy.

### 5. Who would pay?

| Rank | Buyer | Main doubt |
|---|---|---|
| 1 | **Smaller makers of fixed-wing survey, mapping or cargo drones** without their own system | May prefer to buy a finished module |
| 2 | **Autopilot makers** | Several are already rivals |
| 3 | **Inspection operators near jammed borders** | No proof of loss or budget |
| 4 | **Defence ministries** | Slow, and too large for this team |

**Chance of two paid tests in six weeks: about 15%** (estimate) [G04].

**Prices found:** US$399 for a simple module, and roughly US$20,000 per aircraft for Vermeer's hardware, by its chief executive's account [G10]. At US$1,500–5,000 per aircraft, US$1M a year needs 200–667 aircraft (arithmetic).

### 6. What could block a small team?

- **Ownership rules:** many US and NATO programmes require majority citizen, permanent-resident or member-country ownership.
- **Export rules:** showing or sharing the software abroad may need permission. US defence money can turn a civilian product into a controlled one.
- **US drone rule:** the FAA missed its 7 December deadline for the long-distance flight rule, so it cannot be relied on to create demand yet [G11].

Source for the first two: [G04].

### 7. Corrections to earlier notes

- Idea 3 says no vendor publicly addresses tampering. **That is too strong:** Vydar advertises encrypted hardware that will not start if tampered with [G01].
- Idea 3 places the 252 m projected-video error in a drone simulation. The abstract mentions both simulations and real camera experiments, and **does not say which produced that figure** [G09].

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| G01. Vydar Forge: 40 g, for ArduPilot and PX4, encrypted, tamper protection, "available now" | [Vydar](https://vydar.eu/) | Undated / 2026-12-22 | Vendor page, re-checked. No price or accuracy shown |
| G02. NGPS: 2.94 m error (root mean square) over five flight sequences at 60–150 m; Google Earth imagery; weak on plain farmland and outdated maps | [arXiv 2607.18936](https://arxiv.org/html/2607.18936) | 2026-07-21 / 2026-12-22 | Preprint, listed as accepted at IROS 2026; re-checked. Authors' own flights |
| G03. Wrong matches of about 6 km; night results; map licences | [technology-and-prototype.md](../sources/2026-12-22-camera-positioning-notes/technology-and-prototype.md) §2, §3, §5 | 2026-12-22 / 2026-12-22 | Papers and terms read by the research agent; not re-checked. Many are 2026 preprints |
| G04. Buyers, funding routes, ownership and export rules; chance of paid tests | [buyers-and-rules.md](../sources/2026-12-22-camera-positioning-notes/buyers-and-rules.md) | 2026-12-22 / 2026-12-22 | Research notes; some claims are snippets. Rankings and odds are **opinion** |
| G05. Reported drone crashes and Klaipėda port flight ban | [LRT](https://www.lrt.lt/en/news-in-english/19/2586184/drone-chaos-on-lithuania-s-coast-gps-jamming-near-kaliningrad-increased-sevenfold) | 2025-06-10 / 2026-12-22 | Independent news, re-checked; 18 months old. One pilot's account of the crashes |
| G06. Inspection drones switching to camera guidance under jamming; started 5 November 2026 for 24 months | [ESA NAVISP](https://navisp.esa.int/project/details/444/show) | 2026-08-31 / 2026-12-22 | Official project page, re-checked |
| G07. Rival profiles and low-cost modules | [europe-ukraine-rivals.md](../sources/2026-12-22-camera-positioning-notes/europe-ukraine-rivals.md); [startup notes](../sources/2026-12-19-gnss-denied-navigation-notes/us-israel-apac-startups.md); [incumbent notes](../sources/2026-12-19-gnss-denied-navigation-notes/incumbents-and-in-house.md) | 2026-12-19 to 2026-12-22 / 2026-12-22 | Research notes; mostly vendor claims |
| G08. GeoAnchor: warning flag catches 94.8% of errors over 50 m; three of ten recorded flights fail; not flown; free code | [GeoAnchor](https://github.com/YusufGUNEL/GeoAnchor) | Undated / 2026-12-22 | Developer's own figures, re-checked; not peer-reviewed |
| G09. Projected video caused errors up to 252 m | [USENIX VehicleSec](https://www.usenix.org/node/309171) | 2025-08 / 2026-12-22 | Abstract re-checked; work in progress; one open-source system |
| G10. Vermeer hardware at roughly US$20,000 per aircraft | [DroneXL](https://dronexl.co/2026/05/29/vermeer-gps-free-drone-navigation-ukraine/) | 2026-05-29 / 2026-12-22 | Chief executive's figure, second-hand; re-checked |
| G11. FAA missed the 7 December deadline for its final rule | [UAV Coach](https://uavcoach.com/faa-misses-part-108-deadline/) | 2026-12-07 / 2026-12-22 | Trade press, re-checked |

## Implications

### Options

- **(a) Build toward the checker (recommended).** Join this idea with idea 3. Use free positioning code as the first system to check.
- **(b) Keep the original positioning product, but only for one hard condition,** such as night over plain land. Harder science, more expensive cameras and funded rivals.
- **(c) Independent testing service.** Compare vendors on the same recorded flights. Useful and neutral, but likely to stay a small services business.

### The next test

**Step 1: 15 interviews** with eight drone makers, two autopilot makers and five civilian operators near jammed areas. Ask: "Tell me about the last flight where the position went wrong. Can we look at the log?"

**Step 2: a recordings-only test,** two to three weeks and about US$1,000–1,500 before pay (estimate). Run the free code on recorded flights, add old and altered maps, and see whether our checker beats the free warning flag. **Do not transmit jamming or fake GPS signals;** that is generally illegal without permission.

**Step 3: offer a paid test** at US$15,000–25,000, half up front.

| Measure | Continue | Stop |
|---|---|---|
| Can show a GPS failure or lost sale in the past year | 6 or more of 15 | 2 or fewer |
| Share usable flight recordings | 4 or more | 1 or none |
| Paid tests with a deposit | 2 or more | None |
| Large errors (over 50 m) still marked "trusted" | 1% or fewer | More than 5% |

Anything in between is unclear, not a pass. Always report how often the checker says "unknown": one that never trusts anything is useless.

**Before showing it to anyone abroad:** settle where the company is registered, who owns it, and get export advice.

## Open questions

- Would a drone maker pay for a separate checker, or expect it inside the positioning system?
- Do vendors want independent proof, or would they refuse to be compared?
- Which map images can legally be stored on a customer's drone?
- Do the founders' citizenships and locations rule out any funding route?
