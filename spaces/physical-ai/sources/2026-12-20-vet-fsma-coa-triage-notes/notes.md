# Working notes: vetting FSMA 204 and supplier COA triage

- **Date:** 2026-12-20
- **Feeds:** [vetting report](../../reports/2026-12-20-vet-fsma-coa-triage.md)
- **Idea source:** opportunity 2 in the [Gemini output](../2026-12-19-gemini-kev-opportunities-notes/gemini-output.md)
- **Method:** web search plus direct page fetches. "Opened" means the page was fetched and read through a summarising fetch tool, so quotes are as that tool returned them. "Snippet" means seen only in a search summary.
- **Not done:** no buyer calls, no vendor demos, no model run, no direct search of FDA's warning-letter database or its inspection-observation spreadsheets.

## Queries run (all 2026-12-20)

1. FDA warning letter October 28 2026 supplier certificate of analysis not verified reliance
2. FSMA 204 food traceability rule compliance date July 20 2028 final rule extension
3. TraceGains AI COA extraction, compare to specification, Intelligent Document Processing
4. AI certificate of analysis verification, food manufacturers, startup, 2026
5. gmp-compliance.org FDA warning letter supplier COA reliability, 28 October 2026
6. FDA warning letter food 117.410 / 117.415 supplier verification certificate of analysis 2026
7. Practitioner forums: reviewing supplier COAs, how long, every lot (two searches, one extended)
8. SafetyChain / Trustwell / ReposiTrak / Redzone AI COA extraction spec check
9. FDA food inspection observations FY2025 supply-chain program counts
10. FSMA 204 2026 appropriations rider, lot-level flexibilities, November 2026 meeting
11. FSMA 204 vendors with inbox AI extraction: Ioni, FoodReady, Certivo, iTradeNetwork
12. FDA warning letter dietary supplement 111.75 certificate of analysis 2026
13. Undeclared allergen share of recalls 2024–2025; root-cause studies (two searches)
14. site:fda.gov warning-letters "10282026"
15. SafetyChain, Icicle, iTradeNetwork, FoodReady, Ioni, Certivo AI COA (extended)
16. Food manufacturers generative AI survey 2026, data privacy, on-premise
17. FDA warning letter human food supply-chain program 117.405
18. Waystation funding and product
19. TraceGains "AI Auto-Processing", customers, pricing
20. Automated COA review, false pass, liability, human in the loop, 117.165

## Pages opened

| Page | Result |
|---|---|
| TraceGains press release (PR Newswire, 2025-03-25) | Opened. OpenAI base model; automatic review against specs; 1,500 clients; 90,000 supplier locations; "12-minute per-page manual setup" of the older OCR removed; no accuracy numbers |
| TraceGains IDP landing page | Opened. Multi-lot, format adaptation, "enable full automation"; no numbers; no pricing; no hosting statement |
| Food Dive sponsored article (TraceGains, 2025-06-09) | Opened. 1,000-COA proof of concept, no figures |
| Trustwell blog (2026-04-10) | Opened. COA document type, out-of-spec colour flags, LinkedIn poll (80%), no AI extraction |
| Ioni Ingredients Intelligence | Opened. Extraction plus spec match; US$199 a month; 10–100 employees; cloud; upload link, not email |
| FoodReady home page | Opened. Auto request and "verify" COAs; FSMA 204 features; quote pricing; logos include Dole and Trader Joe's (vendor claim, not used in the report) |
| Waystation FSMA 204 blog | Opened. Inbox ingestion of COAs, POs, BOLs; "no portal rollout" |
| Waystation subprocessors page | HTTP 404 |
| Y Combinator launch page for Cognitio Labs | Opened. CoAsync; 8 hours a week to under 1 hour at one unnamed manufacturer; "a single COA can take hours" |
| Food compliance software directory | Opened (first 100,000 characters). 38 vendors; FSMA 204 claims per vendor; ReposiTrak US$59 a month; data checked 2026-11-27; operator not named |
| eCFR 21 CFR 1 Subpart S | Opened through the renderer API (`/api/renderer/v1/content/enhanced/current/title-21?part=1&subpart=S`). §§1.1300, 1.1305, 1.1345, 1.1350, 1.1455 |
| eCFR 21 CFR 117 Subpart G | Opened through the renderer API. §§117.405, 117.410(b), 117.430, 117.475; "certificate of analysis" absent |
| eCFR 21 CFR 117 Subpart C | Opened through the renderer API. §§117.165(a)(4), 117.180(a) |
| eCFR 21 CFR 111 Subpart E | Opened through the renderer API. §111.75(a)(1) and (a)(2) |
| FDA Food Traceability Rule page | Opened. Current as of 2026-11-04; extension "proposed"; meetings 2026-06-15 and 2026-11-06 |
| Federal Register 2025-14967 | Blocked (redirect to an unblock page) |
| CRS report R48925 (mirror) | Opened (first 100,000 characters). 90 Fed. Reg. 38084; Section 780 of P.L. 119-37; GAO findings |
| Food Safety News, 2026-10-23 column | Opened. Timeline; extension not finalised; H.R. 8646; 2026-11-06 meeting topics; written comments due 2026-12-06 on docket FDA-2014-N-0053 |
| ECA Academy news index | Opened; article list did not load |
| ECA news feed (XML) | Opened; held only items dated 2026-12-16 and 2026-12-17 |
| ECA article on Guangdong Bangze Medicine | Opened. Letter dated 2026-10-26; drug; 21 CFR 211 |
| ECA article on TCI Co. | Opened. Article 2026-10-21; letter 2026-09-02; drug |
| FDA letter to LiquidCapsule Manufacturing (2025-12-19) | Opened. Drug letter, 21 CFR 211.84(d); COA reliance; "seizure and injunction" |
| FDA letter to MCACO (2022-04-21) | Opened. Supplement letter, 21 CFR 111.75(a)(2)(ii)(A) |
| Food Safety News, 2026-11-30, ten importer letters | Opened. Mostly no verification program at all; COAs not mentioned |
| ConsumerLab FY2025 supplement inspection results | Opened; figures behind a paywall |
| PubMed 36940660 | Did not load (cookie notice only) |
| IFSQN threads 50260 and 40428 | HTTP 403 |

## Raw observations not carried into the report

- The search for the 2026-10-28 letter also surfaced drug letters to Spa De Soleil (2026-07-08), Sante Manufacturing (2026-06-05), Suretec Innovations (2026-08-13) and Stream2Sea with the same COA wording. All are 21 CFR 211 letters (snippets).
- RAPS reported on 2026-12-10 that CDER warning letters hit a decade high (snippet; title only). That is a drug-side trend.
- Zifo launched an AI COA service on 2026-04-28 for science organisations, and Tenthpin sells an SAP add-on that compares COAs to specs with LLMs (snippets). Both show that the technique is generic.
- Sedgwick counted 571 FDA recalls in 2025, with undeclared allergens leading by event count; first-half 2026 had 105 allergen events against 112 a year earlier (snippets).
- Rockwell's 2026 survey: nearly 90% of food and beverage manufacturers use or plan to use AI; only about 10% have scaled it (snippets).
- TraceGains is listed in the directory as "partial" on FSMA 204, through an iFoodDS alliance and without its own event capture. So the COA leader and the traceability leaders are different vendors. A product joining the two is conceivable, but Waystation and FoodReady already claim both.
- Gemini's kill test (300 COAs, 1% allergen false-negative ceiling) assumes COAs carry allergen results. That assumption was not verified, and I doubt it holds for most ingredients (opinion).

## Reasoning notes

- **Why the warning-letter claim matters.** Gemini marked it "verified" and used it as the only 2026 enforcement evidence for food. The source site covers drug GMP. The underlying duty, in drugs and supplements alike, is to confirm the supplier's results by testing. Reading the PDF better does not meet that duty.
- **Why FSMA 204 is not a present pain.** Three layers push it out: a proposed extension, a funding rider through 2028-07-20 that the House has voted to repeat, and an open FDA process on lot-code flexibilities. The rule also lets firms keep paper records in more than one place.
- **Why local is unsupported.** The only evidence either way is what vendors ship, and they ship cloud products on hosted models to large food companies.
- **Labour estimate.** 8 hours a week × 50 weeks × US$35 an hour (assumed loaded cost for a QA technician) ≈ US$14,000 a year. The hours come from one vendor anecdote.
- **Scope.** A document workflow has no physical sensing, so D-003 does not cover it, and D-002 keeps other spaces parked.
