# Working notes: vetting claim notes → underwriting hazard referral

- **Date:** 2026-12-20
- **Report:** [Claim-notes underwriting referral vetting](../../reports/2026-12-20-vet-claim-notes-underwriting-referral.md)
- **Idea source:** candidate 13 and top-5 pick 2 in the [round-2 physical-hazard-text hunt](../2026-12-20-decision-hunt-notes/round-2-physical-hazard-text.md)
- **Method:** desk research only. Web search plus page fetches. "Read" means the page was fetched and summarised by the fetch tool, or a PDF was downloaded and converted to text locally with `pdftotext`. "Search summary" means only the search tool's summary of the page was seen. No buyer was interviewed, no vendor demo was taken, no model was run. Model accuracy was out of scope by instruction.
- **Search budget:** about 45 searches were run. The session's shared web-search budget then ran out, so the last checks were done by fetching known pages, and a few items stay unverified (listed at the end).

## Pages read

- **NCOIL Claims History Model** (PDF, converted locally). Readopted 2024-07-20. Sections 4D and 5C: an insurer "may deny, cancel or non-renew ... based on the known condition or use of the premises". Section 5A bars use of inquiries "in whole or in part". Section 5B bars use of claims closed without payment unless more than one in three years or the claim "affects the nature of the risk and is predictive of future loss". Section 3C defines claims history reports as C.L.U.E. and A-PLUS reports on "claims history or loss experience". Drafting note: the model "does not address or restrict the manner in which an insurer may respond to the claims of existing policyholders".
- **Maryland COMAR 31.15.10.02** (Cornell LII). Weather claims can support cancellation or nonrenewal only after a repair notice; D(1)(b) allows the notice to follow "the filing of a claim by the insured where the insurer's adjuster recognized the need for the repair" after inspecting the premises. D(3): notice mailed at least 60 days before the later weather event. Currency of the text not confirmed.
- **West Virginia Code §33-17A** (PDF, converted locally; page footer dated 2026-12-20). §33-17A-4(c)(1)(A): a policy in force four years or more may not be nonrenewed solely for a single wind, hail, lightning, wildfire, snow or ice claim in 36 months "unless the insurer has evidence that the insured unreasonably failed to maintain the property and that failure to maintain the property contributed to the loss".
- **Connecticut Insurance Department consumer advisory, 2026-02-06.** Insurers "must have evidence of material degradation or damage to a roof that increases the risk of a claim"; cosmetic issues in aerial images are not enough; imagery is "typically used as a screening tool"; 60 days' notice with reason.
- **Texas Department of Insurance release, 2026-09-29.** Insurers "can't decline or not renew a home insurance policy based on the age of a house or its roof" but "may base decisions on the physical conditions of the home or its components, such as roofing". Linked file is named as a proposal; status not confirmed.
- **Merlin Law Group blog, 2026-05-31** (policyholder-side). Describes proposed California AB 1559: notice of aerial-imagery use, a right to dispute, a chance to show remediation, and a 180-day limit on images unless independently verified. Says more than half of states have adopted the NAIC bulletin or similar guidance.
- **NAIC adoption map for the AI Model Bulletin** (PDF, converted locally), status as of 2026-12-03. 30 jurisdictions listed as adopted (28 states plus DC and Puerto Rico); California, Colorado and New York have insurance-specific AI rules or guidance. Florida and Georgia are not listed.
- **NCLC press release, 2026-12-03**, on the report *Locked Out* (NCLC, Hope Policy Institute, CFA). LexisNexis C.L.U.E. and Verisk A-PLUS cover about 90% of the market; insurers paid about US$3 billion in 2025 for "this and other customer and market information"; errors include coding inquiries as claims; recommends limits on database use. The page does not mention adjuster observations.
- **Insurance Journal, 2026-09-29**, on an AM Best homeowners report. Combined ratio 99.5 (2023), 90.7 (2024), 84.5 (2025); US$16.5 billion underwriting profit in 2025, the first since 2019. Drivers: rate matched to risk, a calm hurricane season, US$4.1 billion of favourable reserve development, Florida tort reform, analytics. The article's 99.5 for 2023 conflicts with AM Best's other figure of a US$15.2 billion 2023 underwriting loss (search summary, Insurance Journal 2024-08-19); the bases differ.
- **Verisk "Personal Property Solutions" brochure** (PDF, converted locally; footer "z230079 (4/23)"; PDF created 2023-04-12). Verisk estimates: "90% of most carrier's book of business are renewals but only 10% are inspected"; US$1.31B annual premium leakage from underestimated roof age; 27.2% of roofs misclassified as under 15 years old; 14% of properties have had a "coverage-impacting event since policy inception"; one in 100 properties on insurers' books is vacant; 63% of vacant properties are on traditional homeowners forms; 22% of rental listings are on homeowners forms; "About 70% of homeowners policies have no past claims". Capabilities listed: detect pools and trampolines; health of building, mechanical, electrical and plumbing systems; occupancy and use; "inspection trigger" at reunderwriting; OneXperience "confirm claim work has been completed" and "detect property change events at renewal". Inputs named: imagery, permits, nontraditional data, "regulated claims and credit data". Claim notes are not named.
- **ZestyAI renewals page** (undated, © 2026). Detects roof damage, debris, trampolines, overhanging vegetation, new pools and solar before renewal from "imagery, building permits, and AI". Vendor claims: 93% underwriter agreement, 60%+ increase in action rate on renewals, 3–5% loss-ratio reduction. Testimonials from Farmers & Mechanics and Standard Casualty.
- **Federato, "Introducing Federato Claims", 2026-08-04.** Claims system on the same platform as underwriting; "Claims data feeds back into pricing and appetite while a claim is still open". Examples are class-code mismatches, reserve trends affecting renewal rates, appetite tightening. Does not say AI reads adjuster notes for underwriting; does not name property conditions or hazards; no customers named.
- **Guidewire PolicyCenter Cloud API docs, release 202511, "Referral reasons".** "While a policy is in force, an insurer may become aware of information that has implications for the policy's renewal." Created with POST `/policy/v1/policies/{policyId}/uw-referral-reasons`; "The next time a job is created for the policy, the referral reason may trigger the creation of an underwriting issue." The only example is potential fraud. Does not say what system creates them.
- **Shift Technology, "Shift Underwriting Risk" product sheet** (PDF, converted locally; file modified 2025-06-17). Detects misrepresentation and policy fraud; "scheduled analysis during mid-term and pre-renewal reviews"; "unify any form of data"; cites a US$50B US premium-leakage estimate from Aite Novarica (2021). No mention of claim notes or physical hazards.
- **Claims Journal, 2005-11-04** (Jonathan Kost, Marshall & Swift/Boeckh). Adjusters' "risk reports" alert the company to condition issues; argues that is "not enough"; recommends capturing roof type, insurance-to-value, dog breed, wood stove, hydrant distance.
- **Insurance Journal, 2005-04-04** (Maribeth Danko, independent adjuster). Adjusters comment on valuation; "is the information getting passed along to the underwriting department?"; "There remains a persistent disconnect between the underwriting and claims departments at some carriers."
- **Claims Journal, 2012-04-15** (Brewer and Jagannathan). "approximately 30 percent of inspection dollars yield an actionable underwriting outcome" (Marshall & Swift/Boeckh research, 2011); cause of loss "was not captured on every transaction".
- **Carrier Management, 2021-07-28** (hunter's E16). NLP on claim notes is described for claim similarity, triage and reserves; underwriting text examples are underwriting reports and loss-control surveys. Nothing on claim notes feeding underwriting.
- **Risk & Insurance, 2026-10-22** (hunter's E16). Nationwide litigation and severity alerts using adjuster notes and other text; CLARA Analytics moderated. No underwriting link; line of business not named.
- **YC insurance industry page.** 50 of 66 companies loaded. None reads claim files for underwriting referral. Nearest: Qlo (S2026, underwriting workbench incl. renewals), Florin (S2026, model-underwritten carrier using imagery and permits), Ageospatial (F2026, geospatial risk), Hesper AI (F2026, claim investigation files), Verdex (W2026, satellite claims verification).
- **United Policyholders, 2017-03-08**, on the Rutgers "Use It and Lose It" project: 18 states have no explicit protection.
- **NAIC homeowners market report page** (MCAS data 2018–2024). Regional counts of homeowners writers in 2024: Southeast 365, Midwest 328, Northeast 319, West 316 (overlapping). No national total on the page itself.

## Blocked or unreadable

- BusinessWire Federato release: 403 (company's own article read instead).
- LexisNexis case study and PDFs: redirect to the corporate home page. LexisNexis findings are search summaries.
- Verisk "How old is that roof?", Roof Age product page, roof-risk press release, Property History Solutions page: title only.
- Guidewire 10.x integration doc on large-loss notification: 403.
- Insurance & Technology article on mining adjuster notes for water losses: host did not resolve.
- CAS "Mining for Gold" PDF (hunter's E16): redirected to the CAS home page.
- Colorado DOI SB21-169 page: 403.

## Searches run (no personal information used)

1. Claim notes → underwriting referral, claims-to-underwriting feedback loop (extended).
2. Guidewire claim notes, underwriting insights, renewal AI 2026.
3. LexisNexis Risk Classifier, inquiries, nonrenewal state laws.
4. "Underwriting concerns" section in IA report guidelines.
5. "Underwriting referral" / "refer to underwriting" in homeowners claims.
6. Verisk ClaimSearch for underwriting at renewal.
7. AI reading adjuster notes for property-condition flags at renewal (extended).
8. Gradient AI claim notes, property.
9. Shift Technology underwriting risk detection, renewal.
10. Premium leakage, homeowners, Verisk.
11. Homeowners combined ratios 2023–2025.
12. Roof-age underwriting trends 2025–2026.
13. Verisk roof age data sources.
14. Cotality roof age, claims workspace.
15. LexisNexis home renewal solutions.
16. "Unstructured claims data" for underwriting.
17. Hi Marley AI insights.
18. Five Sigma Clive.
19. Federato RiskOps and claims.
20. Sixfold renewal, loss runs.
21. Kalepa loss runs, renewal.
22. "Federato Claims" launch.
23. Guidewire ClaimCenter → PolicyCenter referral.
24. Guidewire 2026 agentic AI release.
25. Duck Creek 2026 agentic AI.
26. Verisk Xactimate / XactAnalysis data for underwriting.
27. LexisNexis Home Inspection Index.
28. Start-ups and YC: claims → underwriting (extended).
29. YC insurance companies.
30. Sapiens, Majesco, Insurity.
31. Snapsheet, CLARA Analytics, EvolutionIQ.
32. Cytora 2026.
33. Claim notes + knob-and-tube / polybutylene / aluminium wiring.
34. Unrepaired prior damage, paid twice.
35. NAIC AI bulletin adoption count.
36. Colorado SB21-169 and homeowners.
37. State nonrenewal limits on weather claims unless failure to repair.
38. Number of homeowners insurers.
39. Number of US MGAs, premium.
40. Homeowners claim frequency.
41. Insurer cost per underwriting inspection.
42. Share of renewal book inspected, findings rate.
43. Adjuster job descriptions mentioning underwriting referrals.
44. Carrier programs where adjusters flag hazards ("risk report").
45. Claims and underwriting silos surveys.
46. Nearmap/Betterview renewal; Moody's/CAPE; ZestyAI (three searches).
47. NAIC bulletin "Adverse Consumer Outcome"; Colorado Regulation 10-1-1 scope.
48. Last search (XactAnalysis network share) refused: budget used up.

## Raw findings by question

### Incumbents

| Vendor | Reads claim notes for a per-policy underwriting referral? | What it does instead | Evidence level |
|---|---|---|---|
| Guidewire | No product found | PolicyCenter referral reasons API for in-force information (read); ClaimCenter large-loss notification (search summary); Qusar Agentic Framework with Claim Summarization and Underwriting agents, Aug 2026 (search summary); HazardHub and Predict for hazard data (search summary) | Read + search summary |
| Duck Creek | No | Agentic Underwriting Workbench and Agentic FNOL (2026); Loss Control Survey AI session (hunter E22) | Search summary |
| Majesco, Sapiens, Insurity | No | Generic agentic AI across underwriting and claims; Insurity loss-control AI (hunter E22) | Search summary |
| Federato | No per-hazard referral; **closest in intent** | Federato Claims (2026-08-04) feeds claims data to pricing and appetite in real time | Read |
| Shift Technology | Not stated | Misrepresentation and premium-leakage detection incl. pre-renewal reviews | Read (PDF) |
| Hi Marley | No | Claims texting analytics; AI assistants for claims triage (fall 2026) | Search summary |
| Five Sigma | No | Clive AI claims adjuster; Clive Blueprint (2026-12-16) | Search summary |
| Snapsheet, CLARA, EvolutionIQ, Gradient AI | No | Claims severity, litigation and guidance; mostly casualty, WC, disability | Search summary |
| Sixfold, Kalepa, Cytora | No | New-business submission and loss-run digitisation | Search summary |
| Verisk | No claim-note reading found | Renewal reunderwriting from imagery, permits, nontraditional data; vacancy, rental, pools, trampolines, major systems; inspection trigger; OneXperience confirms claim repairs; A-PLUS loss history; Xactware handles 400,000+ estimates a day | Read (brochure) + search summary |
| LexisNexis | No | C.L.U.E.; Home Inspection Index (which homes to inspect at renewal, from loss history and public records); Rooftop (imagery + claims history) | Search summary |
| ZestyAI, Moody's/CAPE, Nearmap/Betterview, Cotality | No | Imagery and permit change detection at renewal | Read (Zesty) + search summary |
| Planck, Decerto | Not checked (no results) | — | — |
| YC 2024–2026 | No | See list above | Read |

### Gap left by C.L.U.E. and ClaimSearch

- Claims history reports carry claims history or loss experience (NCOIL definition; NCLC). No source read says they carry adjuster observations of conditions. Utah's regulator says denied claims can be reported to C.L.U.E. (search summary).
- So the gap is real in kind: a condition seen during a claim, paid or not, is not in the shared databases. But for the carrier's own renewal, the carrier already holds the full claim file; C.L.U.E. matters for other carriers. The question is internal routing, not data access.
- For denied claims, NCOIL 5B limits use of the claim itself; 5C allows acting on the known condition. Routing to an inspection or a repair notice is the legally clean path.

### Money

- No figure found for losses from conditions known in claims but not acted on. Adjacent figures (all Verisk estimates unless noted): roof-age leakage US$1.31B a year (brochure) or US$1.14B (blog search summary); 90% of the book is renewals, 10% inspected; 14% of properties had a coverage-impacting event since inception; 30% of inspection dollars actionable (MS/B 2011, via Claims Journal 2012); auto leakage US$29B, commercial property US$4.5B over four years (search summaries); Shift cites US$50B total US premium leakage (Aite Novarica 2021).
- Homeowners was profitable in 2025 (AM Best, 84.5 combined ratio).

### Estimates (my arithmetic; assumptions labelled)

- **Reach.** Claim frequency 5.33 per 100 house-years in 2023 (ISO via Triple-I, search summary). A claim file exists for about 5% of a homeowners book each year; Verisk says about 70% of policies have no past claims. Imagery tools cover the whole book.
- **Per-carrier volume (example, assumptions).** A regional carrier with 250,000 homeowners policies sees about 13,000 claims a year (250,000 × 5.3%). If 1–5% of claim files reveal a condition underwriting did not know and other tools did not catch (assumption, no source), that is 130–650 referrals a year. If about 30% lead to an action (borrowing the MS/B inspection figure, which is a different population), that is 40–200 actions a year.
- **Per-carrier value (wide, assumption).** If each action removes or reprices US$500–2,000 of expected annual loss (assumption; average paid homeowners claim was US$19,740 in 2022 per ISO via Triple-I, search summary), value is roughly US$20K–400K a year. A price of US$25K–75K a year would need the upper half of that range.
- **Buyers (estimate).** 715 companies wrote homeowners in 2024 (NAIC, search summary); company counts overstate groups. The top five hold 45.72% of US$151.95B premium (search summary) and are likeliest to build. My guess is 100–200 carrier groups and property MGAs with enough volume and no in-house build. At US$25K–75K, the US ceiling is roughly US$2.5M–15M a year. Unsourced; treat as an order of magnitude.

### Legal and fairness

- Using the claim: restricted (NCOIL 5A/5B; 22 states bar inquiries per a search summary of UP pages; 18 states have no explicit protection per UP 2017; MD and WV weather-claim limits; NJ bars nonrenewal solely for weather or third-party-crime claims, search summary).
- Using the condition: allowed (NCOIL 4D/5C; TX "physical conditions"; CT "evidence of material degradation"; WV "evidence that the insured unreasonably failed to maintain"; MD repair notice after an adjuster recognised the need).
- Regulators are raising the evidence bar for imagery-only actions (CT, TX, proposed CA AB 1559). An adjuster's in-person observation is stronger evidence than an aerial image (opinion).
- AI governance: NAIC bulletin in 30 jurisdictions (as of 2026-12-03); Colorado Regulation 10-1-1 now covers life, private auto and health, not homeowners (search summary).
- Advocacy pressure: NCLC report (2026-12-03) on claims databases; UP "Use It and Lose It". A product framed as "claims trigger nonrenewal" invites this criticism even when legal (opinion).
- Discoverability: a referral record in the claim file is discoverable in bad-faith litigation (own knowledge, not researched).

### Buyer

- Signers (opinion): head of personal-lines underwriting or product at a regional carrier, with claims leadership agreeing to share data and compliance signing off under the NAIC bulletin. Zesty's testimonials name a COO and an underwriting manager (read).
- Budget evidence: about US$3B spent by insurers in 2025 on customer and market information (NCLC); CAPE used by nearly half of the top 50 property insurers (vendor claim, search summary); inspection vendors price 4-point inspections at US$75–150 to consumers (vendor guide, search summary); no carrier-paid figure found.
- MGAs: property MGAs often do not hold the claim file; claims may sit with the carrier or a TPA (own knowledge, not verified).

### Inputs and labels

- Claim notes and IA reports sit in the carrier's own claim system; IA estimates and reports often move through Verisk's XactAnalysis (search summary: "largest full-cycle claims management network", 400,000+ estimates a day). Carriers receive them into the claim file (own knowledge).
- Contractor and adjuster estimates in Xactimate are line-item codes; some hazards (wiring or plumbing replacement) may appear as line items and be rule-detectable (own knowledge, unverified).
- Output target: PolicyCenter referral reasons API (read).
- Labels: underwriting issues and referral reasons with closure status; nonrenewal notices, which must state reasons in CT and WV; inspection orders and results. They are biased toward what someone already noticed; inspection-confirmed findings are the better label (opinion). No public labelled data found.

## Not verified

- XactAnalysis share of IA reports and contractor estimates; whether carriers can export notes and reports in bulk from it.
- Verisk Roof Age data sources (pages returned titles only).
- LexisNexis Home Inspection Index inputs and case figures (redirects).
- Planck and Decerto (no results or not searched).
- Whether Xactimate line items encode wiring or plumbing type.
- Colorado homeowners coverage under SB21-169 (search summary only).
- The 22-state inquiry figure (search summary of UP pages).
- Count of carrier groups and property MGAs; carrier-paid inspection prices.
- Any measured rate of hazards found in claim files.
