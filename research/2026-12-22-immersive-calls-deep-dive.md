# Immersive calls: do not build the phone-only version. The live view of home is the part people loved, and the phone scan removes it

- **Space:** none yet. This is a communication product, outside both active spaces under [D-002](../DECISIONS.md)
- **Date:** 2026-12-22
- **Type:** idea evaluation
- **Status:** draft

**Desk research only: no buyer calls, prototype or user tests. Sizes, scores and confidence levels are estimates or opinion.**

## Summary

- **Recommendation (opinion): do not add this to the vetted list yet.** The need is real, but the phone-only design weakens the experience, and no strong buyer was found.
- **The cheap setup costs us the best part.** Children who used a live 360° view of home liked being there and seeing pets live [M01]. A room scanned once is a still copy.
- **It has been tried.** VisitU did this for hospitalised children in 2017. Avatour sells live 360° calls today from US$149 a month, camera included on annual plans [M01, M03].
- **Money is thin.** About 125 care sites at US$8,000 a year make US$1M. Children's hospitals alone cannot support a company at that price [M06].
- **One cheap test could change this:** real pairs choosing between an ordinary video call and a live 360° visit, plus calls to the people who ran VisitU.

## Question

Can a VR headset user "visit" someone in their real surroundings when the other person needs only a phone? And would hospitals, care homes or consumers pay for it?

The design tested: the host scans a room once, then a phone films them live, and software places a live 3D person in the scanned room.

## Findings

### 1. Is it the person or the place?

This is the central question, and **no study found answers it directly**.

| Evidence | Points to |
|---|---|
| Hospitalised children said being "at home" was a main benefit. One saw the family dog better than on WhatsApp [M01] | **Place, when live** |
| Long-distance couples with a telepresence robot valued sharing a home and comfortable silence (7 couples) [M08] | **Place, when live** |
| Couples on video chat wanted "first and foremost" to see their partner's face (14 interviews) [M08] | **Person** |
| A life-size video cutout in the viewer's own room beat ordinary video (20 students, AR headset) [M07] | **Person** |

**Reading (opinion):** in a quick call the person is most of the value. The place matters when someone is cut off from home, or when people spend hours together. In both cases the evidence is for a *live* place.

### 2. Does immersion beat a video call?

**Not shown.**

- **Best trial:** 186 pairs of older adults and their adult children were randomised to shared VR or Zoom. VR scored higher on "same room" and lower on "like face-to-face". No significance tests are given. It tested shared VR activities, not home visits [M02].
- **141 students:** no difference in social presence between in-person, video and VR meetings. They were near-strangers negotiating, so this says little about families [M09].
- **VisitU:** all children who used it wanted to use it again, but there were only 10 in the study and no comparison with video calls [M01].

### 3. Can the phone-only version be built?

- **Seated demo:** two engineers, about 3–4 months (estimate).
- **Convincing full-body live 3D person from one phone:** still a research problem. No usable public code was found for the leading methods [M10].
- **Better phone-only layout:** show the phone's whole live picture in front, and use the scan only for what it cannot see.
- **The headset hides the viewer's face.** The host gets a worse call so the viewer can have a better one. Half of VisitU's patients or parents disliked this one-way view [M01].

### 4. Who else is there?

| Company | What it does | Meaning for us |
|---|---|---|
| **VisitU** | Live 360° home visits for hospitalised children | Closest precedent. Its site was a parked domain by December 2019; the reason is unknown [M04] |
| **Avatour** | Live 360° calls by headset or browser | Already does the camera version; sold for site visits [M03] |
| **Rendever** | Managed VR in about 800 senior communities | Holds the care-home channel [M04] |
| **Meta** | Lifelike "Hologram" callers | Shows the person with the background removed. Full-body on glasses in spring 2027; Quest 3 "eventually" [M05] |

**Platform risk: high (opinion).** Meta owns the headset, the room scanning and the calling app.

### 5. Who would pay?

| Buyer | For | Against |
|---|---|---|
| **Assisted living** (best option) | Maplewood paid US$104,000 for headsets and accessories, then US$320 a month per community, from activities budgets (2019) [M06] | Rendever is there; a tablet may be enough |
| **Children's hospitals** | Strongest need and precedent | Small market, often donor-funded, Meta's under-10 limit, nausea [M04, M06] |
| **Long-distance couples** | Longest calls | Free alternatives; viewers need a headset |

**Consumer reach (rough US estimate):** 0.36M–2.4M pairs could use it, and 7,200–240,000 might do so weekly [M08]. A phone-only host helps, but the viewer's headset sets the limit.

## Evidence

| Claim | Source | Source / checked date | Evidence type / limitations |
|-------|--------|-----------------------|-----------------------------|
| M01. VisitU: 10 hospitalised children; users unanimous they would use it again; 5 of 8 had side effects; 3 of 6 parents found setup complex; half of parents or patients disliked the one-way view; one child saw the dog better than on WhatsApp | [JMIR Pediatrics and Parenting](https://pmc.ncbi.nlm.nih.gov/articles/PMC6716480/) | 2018-12-13 / 2026-12-22 | Qualitative study; key passages re-checked in the full text. Tiny sample, 2017 hardware, no comparison group |
| M02. 186 pairs, shared VR versus Zoom; "face-to-face" favoured Zoom, "same room" favoured VR; no significance tests | [ClinicalTrials.gov NCT05150990](https://clinicaltrials.gov/study/NCT05150990) | Results 2025-07 / 2026-12-22 | Registry data, re-checked through a page summary. Rendever took part. Not live home visits |
| M03. Avatour US$149–474 a month on annual plans, camera included | [Avatour pricing](https://avatour.com/pricing) | Undated / 2026-12-22 | Vendor page, re-checked |
| M04. VisitU's domain parked by December 2019; Rendever in about 800 communities; Meta's under-10 limit; Meta ended business headset sales in February 2026 | [institutional-buyers.md](2026-12-22-immersive-calls-notes/institutional-buyers.md); [competitors-and-platforms.md](2026-12-22-immersive-calls-notes/competitors-and-platforms.md) | 2026-12-22 / 2026-12-22 | Research notes; mixed read and snippet. Business-sales claim is snippet-only |
| M05. Meta Holograms: background removed; full body on VR glasses shipping spring 2027; Quest 3 "eventually" | [UploadVR](https://uploadvr.com/meta-hologram-realistic-avatars-meta-vr-glasses-connect-2026/) | 2026-09-24 / 2026-12-22 | Trade press, re-checked |
| M06. Maplewood VR spend; budget from activities and life enrichment; site arithmetic | [Senior Housing News](https://seniorhousingnews.com/2019/05/20/25-an-hour-to-50k-a-year-what-senior-living-spends-on-virtual-reality/); [institutional-buyers.md](2026-12-22-immersive-calls-notes/institutional-buyers.md) §6 | 2019-05-20 / 2026-12-22 | Spend and budget re-checked; seven years old. US$8,000 a site is US$104,000 ÷ 13 communities, used as an annual test price (**estimate**) |
| M07. Life-size video cutout preferred to ordinary video | [Real-and-Present](https://arxiv.org/html/2401.02171v1) | 2024-01 / 2026-12-22 | 20 students; HoloLens 2; re-checked. No remote room shown |
| M08. Couples studies; reachable-pair estimate | [consumer-demand.md](2026-12-22-immersive-calls-notes/consumer-demand.md) §1, §5 | 2026-12-22 / 2026-12-22 | Small studies plus **estimate**; every market input is assumed |
| M09. 141 participants; no social-presence difference; VR more enjoyable | [Frontiers in Virtual Reality](https://www.frontiersin.org/articles/10.3389/frvir.2024.1463189/full) | 2024-12-17 / 2026-12-22 | Experiment, re-checked. Participants barely knew each other |
| M10. Build time, methods and limits | [technical-feasibility.md](2026-12-22-immersive-calls-notes/technical-feasibility.md) §3, §4, §7 | 2026-12-22 / 2026-12-22 | Papers read by the research agent; build times are **estimates** |

## Implications

### Options

- **(a) Park the phone-only idea and move to another candidate (recommended).** Reopen it if the test in (b) is ever run and passes.
- **(b) Spend about two weeks testing the feeling first.** Reasonable if a founder feels strongly about the problem.
- **(c) Pivot to live 360° visits for assisted living.** It keeps the live view, but it means competing with Avatour's technology and Rendever's sales channel.

### The test for (b)

1. **Call the past users:** VisitU's founder and the two Dutch hospitals that used it. Why did it end?
2. **Try three versions with 10 separated pairs,** using existing tools:
   - an ordinary video call;
   - a live 360° view in a headset;
   - live phone video placed inside a room scan.
3. **Leave them alone in week two** and count what they choose without a reminder.

**Parts:** about US$930 for one kit (estimate). Running pairs in parallel needs more headsets.

| Result | Meaning |
|---|---|
| 0–2 of 10 pairs return to a headset version | Stop |
| 3–5 | Unclear; run two more weeks |
| 6 or more, mostly live 360° | The need holds, but the phone-only plan does not |
| 6 or more, choosing the scan version as often as live 360° | The phone-only idea is alive; reopen it |

## Open questions

- Why did VisitU end: demand, cost, setup or something else?
- Does a live person feel better in their real room than in a plain one?
- Would hosts accept a small camera if it makes the visit live?
- Does seeing home help or upset people with dementia? No study of live home visits was found.
