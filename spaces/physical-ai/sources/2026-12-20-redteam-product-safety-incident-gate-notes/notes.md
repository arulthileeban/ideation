# Working notes: red team of the product-safety incident register

- **Date:** 2026-12-20
- **Report:** [Red-team report](../../reports/2026-12-20-redteam-product-safety-incident-gate.md)
- **Extends:** [vetting report](../../reports/2026-12-20-vet-product-safety-incident-gate.md) and its [notes](../2026-12-20-vet-product-safety-incident-gate-notes/notes.md)
- **Method:** desk research only. Web search plus page fetches. "Read" means the page was fetched and summarised by the fetch tool. "Search summary" means only the search tool's summary was seen. No personal information was used in any query.

## Pages read

- Federal Register 2023-24900 (HSN settlement): online-review complaint counts in paragraph 10; compliance programme in paragraph 27; US$16M.
- axion.com: industries, data sources, customer logos; no safety, recall or regulator wording.
- moderaigent.com MoCRA page: Instagram and Facebook only; no customers; no price on the page.
- Gorgias listing for Probata Beauty: prices, features, publish date.
- Shopify listing for Supplement SafetyOps: prices, launch date, 0 reviews.
- Sellers Ask Sellers forum post quoting a Walmart seller notice (2026-08-12).
- stethy.co: no consumer-product page; Roche only. One testimonial block contains what looks like a leftover editing note.

## Blocked or unreadable

- Federal Register 2026-25812 (Section 15(b) portal): redirect to an unblock page; Justia mirror 403; Lexfed summary page had no figures. The 600-respondent and 1,126-report figures are from a search summary only.
- Registrar Corp press release: 403.
- CPSC Inspector General challenges report (PDF): fetched as binary, no readable text.

## Searches run (27)

1. AI product-safety signal detection vendors for consumer brands (extended). Stethy poster and academic papers only.
2. UL, Intertek, SGS, Bureau Veritas complaint monitoring. Nothing; UL sells AI certification.
3. Amazon product-safety tooling for brand owners. Policy pages only.
4. CPSC 2026 staffing, quorum, HHS proposal (extended).
5. MoCRA adverse-event enforcement 2026.
6. Axion and NHTSA early warning reporting. Funding and customers; no regulatory link.
7. Yogi, Revuze, Bazaarvoice, PowerReviews, Yotpo safety alerts. Nothing.
8. Stethy product safety, customers, pricing. Nothing.
9. Axion consumer products and CPSC. Nothing.
10. CPSC Section 15(b) report counts and penalty totals (extended). Fiscal 2025 collections.
11. MoCRA registration counts.
12. Cosmetics adverse-event intake software (extended). Registrar Corp, Moderaigent, Worldover, Cosmetica, Ennov, AdverseEvent.ai.
13. GPSR enforcement 2026.
14. Help-desk AI safety intents (Gorgias, Zendesk, Salesforce).
15. Medallia, Qualtrics, Sprinklr, Brandwatch product safety. Academic results only.
16. FDA supplement warning letters on adverse-event reporting (two searches). ProSupps 2017, Market America 2020.
17. Amazon listing removal on customer safety complaints.
18. Funded 2026 start-ups in product-safety monitoring (extended). None.
19. Retailer and insurer requirements. Surfaced the Walmart notice.
20. NHTSA early warning reporting vendors and filer counts (two searches). None.
21. CPSC penalties tied to consumer complaints or reviews. Surfaced HSN.
22. Zendesk custom intents availability and pricing.
23. Review-analytics pricing (Yogi, Revuze).
24. Sedgwick, RQA, Recall InfoLink monitoring. Sedgwick recall index only.
25. CPSC fiscal 2026 penalties and the CAP Act.
26. SafetyCall; Emplifi consumer affairs.
27. Health Canada mandatory-reporting enforcement; Walmart policy confirmation; privilege of AI flags; Shopify and Gorgias apps; Amazon Voice of the Customer; returns platforms (Loop, Narvar); FDA cosmetics adverse-event counts.

## Reasoning notes

- HSN is the most useful find for the idea. It answers the vetter's open question ("has any firm been penalised where the knowledge was in customer contacts?") with a qualified yes. The settlement counts reviews as information received; it does not say nobody read them.
- Axion is the most useful find against. It was searched by the vetter only in connection with consumer-product safety and returned nothing; its customer list is what matters. It sells quality, not compliance, and its site is silent on safety. Treat as an absorption threat, not a current rival.
- The app-store tools are tiny (no reviews, no named customers) but they fix the price of "flag plus deadline plus audit trail" at under US$12,000 a year in cosmetics and supplements. That is why widening regimes hurts.
- The Walmart notice cuts both ways and rests on a forum repost. If confirmed, it is the best wedge: a dated incident notice the seller is told to monitor is exactly a register entry.
- The supplement statute attaches the reporting duty to reports received through the label address or phone. Reviews and social sit outside the mandatory duty there.
- Market ceiling of US$6M–24M is my arithmetic: 300–600 customers at US$20K–40K. Both inputs are estimates.
- Likeliest kill, untested: per-brand volume of true safety items is too low to need a model.
- Not checked: Salesforce Einstein classification by name; RQA Group and Recall InfoLink individually; Bazaarvoice and Yotpo product pages; Axion product documentation; any CPSC consent agreement naming software; openFDA cosmetics report counts; Canada penalty records.
