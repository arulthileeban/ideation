# Working notes: vetting the customs pre-entry gate (Kev idea, Gemini opportunity 3)

- **Date:** 2026-12-20
- **Report:** [2026-12-20-vet-customs-pre-entry-gate.md](../../reports/2026-12-20-vet-customs-pre-entry-gate.md)
- **Idea source:** opportunity 3 in the [Gemini output](../2026-12-19-gemini-kev-opportunities-notes/gemini-output.md) (unverified)
- **Method:** desk research only. No brokers, importers or vendors were contacted. All pages checked 2026-12-20.

## How sources were read

- **Fetched and read:** the page or PDF text was retrieved in this run. Web pages were read through a summarising fetch tool, so quotes are as that tool returned them. Two PDFs (CBP ruling H350722 and the continuing-education rule) and two saved PDFs (Federal Register 2026-09221 and CIT Slip Op. 10-11) were converted with `pdftotext` and read directly.
- **Snippet only:** known only from a search-result summary. Marked in the report's Evidence table.
- **Blocked:** eCFR (redirects to an unblock page), sap.com (403), ajot.com (403), rulings.cbp.gov HTML page (navigation only; the PDF API worked).

## Searches run (no personal data in any query)

1. CBP licensed customs brokers count, entry summaries per year
2. AI customs brokerage startups 2026, pre-entry audit, document discrepancy
3. § 1592 penalty counts, CF-28 / CF-29 volumes
4. ATLAS benchmark, HTS classification LLM accuracy
5. Kev decision model, Jared Palmer
6. Flexport customs audit agent, pre-entry
7. Descartes / Thomson Reuters / e2open / WiseTech AI classification and entry validation
8. Customs broker software pricing per entry
9. Pre-filing validation products (KlearNow, Raft, Digicust, iCustoms, CustomsCity, Altana)
10. Amari AI product and security
11. Which model providers customs AI vendors use; training-data promises
12. Broker licence counts in Federal Register rules
13. Gaia Dynamics features, pricing, security
14. CF-28 frequency
15. United States v. UPS Customhouse Brokerage outcome
16. ACE modernisation, vague cargo description rejection
17. NCBFAA position on AI and confidentiality
18. Descartes / CargoWise / Magaya AI document agents
19. UFLPA screening vendors
20. YC customs startups
21. Broker AI adoption surveys, on-premise demand

## Raw findings

### CBP volumes and enforcement (cbp.gov/newsroom/stats/trade, page says last updated 2026-12-18)

| Metric | FY24 | FY25 | FY26 |
|---|---|---|---|
| Total entry summaries | 38,362,713 | 50,084,153 | 112,262,124 |
| Informal entry summaries | 5,164,046 | 15,404,788 | 76,296,704 |
| Duties, taxes and fees collected | $88.1B | $216.7B | $333.7B |
| Audits completed | 417 | 465 | 452 |
| Collected from audits | $117.7M | $235.5M | $276.1M |
| Trade penalties issued | 2,204 | 2,432 | 2,949 |
| Trade liquidated damages (count) | 22,399 | 53,052 | 62,276 |
| Collected, penalties + liquidated damages | $26.2M | $46.0M | $105.1M |

- The page footnotes the FY25 and FY26 enforcement rows as "updated as of July 27, 2026", which predates the end of FY26. The STR trade report of 2026-12-17 gives the same FY26 numbers and adds "shipments stopped for forced labor": 4,850 / 7,325 / 4,079.
- My arithmetic (estimates):
  - FY26 entry summaries that are not informal: 112,262,124 − 76,296,704 = 35,965,420.
  - Penalties per non-informal entry summary: 2,949 / 35.97M = 0.0082%, about 1 in 12,200. "Trade penalties" covers more than § 1592 and more than entry errors, so this overstates the rate for the idea's errors.
  - Average collected per penalty or liquidated-damage action: $105.1M / (2,949 + 62,276) = about $1,600. Mixes two very different action types.
  - CF-28s: CBP's burden estimate is 13,415 a year (FR Doc. 2026-09221, published 2026-05-08, OMB 1651-0023, 2 hours each). 13,415 / 35.97M = 0.037%, about 1 in 2,700. It is a paperwork estimate, not a count.
- No published CF-29 count found.

### Broker population

- 88 FR 41224 (2023-06-23), continuing education rule: "13,952 active individual brokers". Read from the govinfo PDF.
- A CBP page said "approximately 14,454 active licensed Customs brokers" (snippet; page and date not identified; the customs-brokers landing page fetched on 2026-12-20 gives no count).
- Number of brokerage firms / permits: not found in a primary source. A 2025 notice reportedly estimates 2,600 respondents for the broker-regulation collection (snippet; not a firm count).

### Software prices

- CustomsCity ABI plans: $49/month for 20 transactions ($2.45 each) down to $1,999/month for 10,000 ($0.20 each). A transaction is an entry number. Its "CustomsAI" HTS classification, duty calculation and Docs products are listed in navigation without prices.
- Strix: $30 self-file, $100–250 per entry full brokerage (snippet).
- Descartes, Magaya, Gaia, Zonos, Flexport: no public prices.

### CBP ruling HQ H350722 (2026-01-16), read in full

- Facts: unlicensed foreign platform; broker matching, OCR pre-fill of entry data, AI tool suggesting HTSUS subheadings with a "beta" disclaimer, Form 5106 filing.
- Holding: "The Unlicensed Company is impermissibly conducting customs business by: developing an OCR tool that identifies what data will appear on an entry; deriving HTSUS subheading suggestions beyond the six-digit level via its AI classification tool if the merchandise being classified will be entered; and, submitting and certifying CBP Form 5106".
- On tools: "A tool does not constitute a 'person' as defined by 19 C.F.R. § 111.1, such that the actual decision regarding the classification of imported merchandise, or any other information needed to make entry, must be made by a duly licensed customs broker." A licensed person "must have a role in specifying what information ... is automatically generated by the tool's decision matrix".
- On confidentiality: under 19 CFR 111.24 a broker "must not disclose" client records to others without written client authorisation; the rule "does not constrain an importer's ability to divulge its own records".
- On fees: 19 CFR 111.36(b) bars a broker from agreements where fees tied to particular customs transactions benefit an unlicensed person.
- The ruling does not say whether a "flag for review" tool that changes no entry data is customs business. NCBFAA's white paper (2026-05-22, via news summary) asks CBP to confirm that brokers may use third-party automation tools, so the question is open.

### Statutes and cases

- 19 U.S.C. § 1484(a)(1): the importer of record, "using reasonable care", makes and completes entry. No mention of brokers by name, records or software (Cornell LII).
- 19 U.S.C. § 1641(d)(2)(A): broker monetary penalty "not to exceed $30,000 in total for a violation or violations". (b)(6): up to $10,000 per transaction for unlicensed customs business.
- 19 CFR Part 171 App. B: negligence 0.5–2×, gross negligence 2.5–4×, fraud 5–8× the loss of duty; non-duty-loss 5–20% / 25–40% / 50–80% of dutiable value (Cornell LII copy).
- United States v. UPS Customhouse Brokerage, Slip Op. 10-11 (CIT 2010-01-28): on remand, "the Court will enter judgment for Defendant". The government sought $75,000 and lost. Gemini's "$75,000 upheld" is wrong.
- Not checked: 19 U.S.C. § 1509 recordkeeping penalty figures; EU ENS EUR 2,500 claim; the "27% weight mismatch" exam-trigger shares.

### Incumbents and entrants

| Company | What it ships | Source quality |
|---|---|---|
| Flexport | "Our AI audits every entry before it reaches CBP, and licensed brokers handle what it flags"; "100+ point compliance audit" on every entry; claims 99.8% accuracy. "Audit Your Customs Broker" agent reviews past entries, including other brokers'. Own brokerage; no statement that it sells the gate to other brokers. | Fetched vendor pages |
| Amari AI | Software for customs brokers that extracts and checks data from commercial invoices, bills of lading, packing lists, arrival notices; 30+ broker customers incl. GHY International; $4.5M seed (First Round, Pear). Uses off-the-shelf models now; own models trained on 1M+ documents; anonymises; some customers opt out of training. | TechCrunch fetched; NCBFAA exhibitor text snippet |
| Descartes | AI "Image Document Management" embedded in its customs and transport applications; reads invoices, bills of lading, packing lists and fills customs entries (Aug 2026). | Snippet only (ajot 403) |
| Gaia Dynamics | Classification, tariff audits, compliance monitoring for brokers, consultants, importers. Report claims 30.1% of simple entry summaries had discrepancies in 300,000+ line items. Seed about $8.6M (snippet). | Home page and press release fetched |
| Trava (YC W25) | "continuously reviews 100% of their customs entries and product catalog"; HTS copilot; team of 1 on YC page. | Fetched |
| Tarifflo (YC S26), Passage (YC S24), Alchemize (YC P26), MarkIt (YC F25), DocUnlock | AI classification, filing, entry audit, document OCR; AI-native brokerages. | Mostly snippets; Alchemize and MarkIt pages fetched |
| VAO Labs (SAP GTS add-on) | "AI-powered pre- and post-customs entry audit"; cross-checks invoices, packing lists, bills of lading, certificates of origin. | Snippet only (sap.com 403) |
| CustomsCity | CustomsAI HTS Classification, Duty Calculation, Docs alongside ABI filing. | Fetched (navigation labels only) |
| Zonos | Classify, Customs Description, Greenlight ("catches mislabeled HS codes, false origins, undervalued goods, and restricted shipments") for carriers, posts, customs agencies. | Fetched |
| Thomson Reuters ONESOURCE | Global Classification (ML HS suggestions), Global Trade Research with citations; "Customer data does not feed back into model training." | Fetched |
| Sayari, Descartes, Exiger, IntegrityNext, Kharon, Altana | UFLPA entity-list and supply-chain screening. | Snippets |
| CBP itself | ACE auto-rejects manifest and cargo-release filings with insufficient cargo descriptions (production 2025-09-27; error code 548). ACE duty-mismatch validation for lines with up to 32 HTS codes (2026-02-17, snippet). | GHY page fetched; CSMS snippet |

Not checked for lack of time: e2open, Avalara/3CE, Altana product pages, Expeditors, Tradeverifyd, Trade Ledger, Pairsoft, Ugenie, KlearNow, Raft, Digicust, iCustoms, WiseTech CargoWise.

### Model fit

- ATLAS (arXiv 2509.18400, Sept 2025; snippet of abstract-level facts): 18,731 CROSS rulings; fine-tuned LLaMA-3.3-70B gets 40% at 10 digits and 57.5% at 6 digits; GPT-5-Thinking 25%; Gemini-2.5-Pro-Thinking 13.5%; test set of 200.
- Kev README (fetched): text input only; Kev-0.8B/4B/9B validated to 8,192 tokens, at 16k the drop "can no longer" be ruled out, at 32k "measurably less accurate"; MMLU-Pro Kev-9B 0.59 against Jev 0.84; "Kev can't subtract dates reliably"; knowledge "depend[s] mostly on the base model"; option order can change answers; 4B fine-tune "about $1 on an H100"; 400 records gave a gain "inside the noise", 5,219 real labels moved 0.804 to 0.904.
- The README now also lists Kev-27B (full weights, 51 GB, validated to 65,536 tokens, MMLU-Pro 0.675), which the idea description does not mention.

### Hosted versus local

- No source found in which a broker or importer forbids hosted LLMs for entry data.
- Evidence of cloud AI in use: Amari (30+ brokers), Flexport, Descartes, Thomson Reuters, Gaia, CustomsCity.
- Evidence of concern: Altana/AAEI survey says AI use is "held back by concerns about security and confidence" (snippet); Magaya/Adelante survey of 125 forwarders and brokers: 2% adopted AI across operations, 17% no plans (snippet); StackAI markets on-premise deployment for customs brokerage (snippet).
- 19 CFR 111.24 needs written client consent before a broker shares client records with any third party. Self-hosting inside the broker would avoid the disclosure. Vendors handle it today with contract terms; no evidence it blocks sales.

## Things I could not verify

- Any real pre-entry catch rate, false-alarm rate or price for any incumbent's audit.
- Whether Flexport, Amari or Descartes checks cross-document consistency the way the idea describes; pages say "audit", "check" and "validate" without listing checks.
- The number of US brokerage firms and their software spend.
- CF-29 volume, and the share of CF-28s caused by document errors rather than valuation, origin or preference claims.
- Whether CBP would treat a flag-only gate from an unlicensed vendor as customs business.
