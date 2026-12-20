# Working notes: vetting the warranty supplier-responsibility verdict

- **Date:** 2026-12-20
- **Report:** [Vetting report](../../reports/2026-12-20-vet-warranty-responsibility-verdict.md)
- **Idea source:** item 2 in [round 3 hunter notes](../2026-12-20-decision-hunt-notes/round-3-neutral-verdicts.md) (table row 13 and the "Supplier-responsibility verdict" section).
- **Method:** desk research only. About 50 web searches and 35 page or file opens. No buyer interviews, no vendor demos, no model run. Model accuracy was out of scope by instruction.
- **Source marks:** `[F]` page or file opened and read; `[S]` search-result snippet or search summary only; `[I]` internal repo file; `[E]` my estimate.
- **Access limits:** Ford Authority, Wards, SupplyChainBrain, the GM data portal, J.D. Power and Warner Norcross refused automated fetches (403, 404 or 429). McKinsey timed out. Ford's terms microsite returned no body text. Five PDFs came back as binary and were converted locally with `pdftotext` before reading: MEMA best practices, CLEPA warranty principles, Stellantis Global Warranty Terms, Mercedes-Benz U.S. International Buyer Warranty Process, and two ZVEI field-failure documents. Catena-X semantic models were read from the public GitHub repository through the GitHub API.
- **Privacy:** no personal information went into any search. One supplier PDF carries an author name in its metadata; it is not reproduced here.

## Searches run (no personal information used)

1. Warranty Week supplier recovery, share recovered from suppliers
2. Warranty Week 2026 automaker claims and accruals (GM, Ford, Stellantis, Toyota)
3. Ford supplier warranty chargeback terms 2025, MEMA
4. GM supplier terms and conditions warranty recovery 2025–2026
5. Stellantis supplier warranty chargeback 2025
6. Ford warranty, Farley, suppliers, chargeback
7. Tavant supplier recovery and Warranty.AI
8. Warranty analytics for suppliers disputing OEM chargebacks
9. GM SupplyPower / Global Warranty Management / technician comments
10. Ford supplier portal warranty, technician comments
11. VDA Schadteilanalyse Feld, NTF process, technical factor (German)
12. "technischer Faktor" Gewährleistung Zulieferer Regress (German)
13. Axion Ray supplier recovery chargeback
14. AIAG CQI-14 warranty guideline, NTF
15. MEMA OE Suppliers comparative analysis of OEM warranty programs
16. Predii repair intelligence, technician notes
17. Axion customers DENSO, Cummins
18. Detering Consulting / 40–60% recovery figure (no confirmation found)
19. Syncron/Mize supplier recovery
20. SAP warranty supplier recovery, causal part
21. Bosch, Continental, ZF warranty analytics
22. Referenzmarktverfahren / Anerkennungsquote (German; nothing found)
23. "Reference market" procedure for supplier acceptance rate
24. Warranty Week worldwide automotive warranty 2025
25. Annual reports 2025: reimbursement claims against suppliers (VW, BMW, Mercedes)
26. OEM lawsuits against suppliers over warranty costs 2025
27. Supplier lawsuits against OEM chargebacks, set-off (Michigan)
28. Stellantis eSupplierConnect warranty cost recovery
29. GM supplier warranty data access, verbatims
30. Volkswagen supplier platform warranty data, KPM
31. Continental 2025 warranty provisions
32. Aptiv, BorgWarner, Lear warranty payments (then SEC XBRL API)
33. Warranty Week automotive suppliers 2025
34. Magna 2025 warranty
35. ZF 2025 warranty provisions
36. Catena-X quality use case, warranty claims
37. Supplier-side AI warranty tools for Tier 1s, 2025–2026 (extended search)
38. AIAG global warranty survey, NTF rates
39. NTF rate studies, automotive electronics
40. Warranty Week "$30.37 billion"
41. Ford Global Terms warranty chargeback programs
42. Toyota supplier warranty cost sharing
43. FCA SAWRP supplier associated warranty reduction program
44. PTC warranty / Pega supplier recovery chargeback
45. WarrantyHub supplier recovery
46. Wipro, Tech Mahindra, LTIMindtree warranty supplier recovery
47. Caterpillar, John Deere, Whirlpool supplier warranty terms (nothing company-specific found)
48. Instrumental, Sight Machine, Elementary warranty attribution (nothing found)
49. After Inc. warranty supplier recovery (nothing found)

## Pages and files opened, and what they said

### Money

- **Warranty Week 2026-03-12 `[F]`.** 2025: Ford claims US$5.73B, accruals US$6.71B; GM claims US$5.32B, accruals US$5.07B; Tesla US$1.72B claims. No supplier data. Inflation and tariffs cited.
- **Warranty Week 2025-10-30 `[F]`.** Worldwide passenger-car OEMs 2024: claims US$57.9B (+18%), accruals US$72.5B, reserves US$154.19B. VW US$12.02B, Stellantis US$6.53B, Ford US$5.83B, GM US$4.47B, Toyota US$4.18B claims. No supplier share.
- **Warranty Week 2026-07-02 `[F]`.** Europe 2025: VW €12.59B claims, €14.90B accruals; Stellantis €6.26B claims, €11.65B accruals (+84%, including €4.56B change of estimate); Mercedes €3.09B; BMW €3.07B.
- **Warranty Week 2026-04-16 `[F]`.** US-based manufacturers 2025, all industries: claims US$30.37B, accruals US$33.41B, reserves US$71.89B. Vehicle sector 69% of claims (US$20.81B). Cars and cycles US$13.35B claims; truck and bus US$3.94B; auto parts US$2.18B; appliances and HVAC US$1.18B.
- **Warranty Week 2026-06-04 `[F]`.** US-based auto parts makers 2025: claims US$2.18B (+6%), accruals US$2.09B, reserves US$4.94B. 136 identified, 55 report warranty. Cummins US$730M claims; BorgWarner US$86M; Dana US$68M; Aptiv US$62M; Allison US$38M; Visteon US$30M. GM recovered US$2.7B from LG on the Bolt recall (about 90%).
- **SEC XBRL `ProductWarrantyAccrualPayments` `[F]`.** BorgWarner: US$96M (2022, restated as US$48M in a later filing), US$84M, US$71M, US$86M (2025). Aptiv: US$43M, US$47M, US$57M, US$62M (2025). Lear tag not found.
- **Warranty Week 2013-04-11 `[F]`.** OEMs recovered about 50% of what they could have in 2011 (US$1.44B of US$2.9B) and 51% in 2012; electronics 76% and 73%. Over the decade suppliers paid 15.5% of automotive claims.
- **Warranty Week 2017-06-22 `[F]`.** Suppliers about 14% of industry claims long-term; supplier claims US$1.762B in 2016.
- **Warranty Week 2023-12-14 `[F]`.** Supplier share of claims 12% at start of 2023; peaks of 17% (2011–12, late 2021). Recovery rises in hard times. Suppliers dispute via NTF findings. System described as zero-sum.
- **Warranty Week 2019-04-18 `[F]`.** The "recovery gap" averaged US$2.5B (22% of accruals) in 2003–2018, measured against suppliers' 37% share of sales. The author calls the 37% "fair share" unrealistic because of NTF, goodwill and fraud.
- **Tech Mahindra white paper `[S]`.** Typical supplier recovery 16–18% of warranty cost; many OEMs below.
- **Reuters, 2020-11-24, via Investing.com `[F]`.** Ford charges suppliers upfront for half the cost of a warranty problem, with partial refunds for faster fixes. Ford's COO: bad supplier parts are about one-third of Ford's warranty cost. A supplier attorney said OEMs increasingly treat recovery as a revenue source.
- **Detroit Free Press, April 2022, via Yahoo `[F]`.** Ford's quality chief says the company spent too much time deciding who to blame (supplier, manufacturing or design) and now holds functions to a shared target.

### How recovery is decided

- **Stellantis Global Warranty Terms, December 2021 `[F]`** (public PDF on eSupplierConnect, PDF converted).
  - Technical Factor (TF) = percentage of Claimable Costs the seller reimburses. Types: Initial, Calculated, Carryover.
  - Buyer returns a Representative Sample through its parts return centres; the **seller** analyses each part under the agreed Investigation Procedure and assigns a category.
  - Categories and weights: Non-conforming Supply 0.5; NTF/TNF 0.25; Consequential Damage 0.25. Worked example: 15 + 3 + 7 parts of 25 gives TF 40%.
  - Seller reimburses at most 50% of Claimable Costs; Initial TF is 50% until a calculated TF exists.
  - Seller late with analysis: parts count as non-conforming. Buyer has 30 days to reclassify parts as Disputed; otherwise the seller's categories stand.
  - Invoice disputes must be raised within 30 days and may not reopen the TF or the agreed liability.
  - Campaigns: joint technical meetings; if no agreement, buyer may invoice a 50% advance payment.
  - The categories do not separate dealer misdiagnosis, customer misuse or OEM system fault; consequential damage covers damage caused by another part or system.
- **Mercedes-Benz U.S. International / ExTra LLC, Buyer Warranty Process rev. 3.0, 2025-04-03 `[F]`** (PDF converted).
  - Presumptive obligation on the supplier to pay warranty costs related to a defect in its part.
  - Data comes through the buyer's Supplier Recovery System (SRS) and QEC-Tool; the supplier is not entitled to further claim or cost data beyond those systems.
  - Default reference market is the United States. Other-market parts need QEC approval and are shipped at the supplier's cost.
  - Supplier analyses each returned part within 28 days (10 for priority parts) per MBN 10448 and the VDA Field Failure Analysis volume, then categorises: Accepted (supplier fault), NTF, CAF (customer at fault: plant, dealer, end customer).
  - QEC may overrule the supplier's category. Supplier has 14 days to object; otherwise the QEC determination becomes final and binding.
  - Monthly preliminary withholding of 50% of worldwide warranty costs per part family (or last year's acceptance rate if higher); 100% if compliance standards are missed (analysis time, overruled parts under 20%, logistics delays under 10%, analysis concept, KPIs). Parts not assigned to a part family withheld at 100%.
  - Annual acceptance rate and true-up. NTF/CAF parts count at 50% share unless the NTF trigger is reached without a project (then 100%); an NTF/CAF project can reduce to 0%.
  - NTF trigger: 10 or more parts with the same complaint cluster in a part family in six months, or any priority part.
  - Audit of the supplier's analysis compliance can add 3 or 10 points to the acceptance rate, or set it to 100% below 70% compliance.
  - Part family assignment is proposed by the supplier but implemented only by the QEC.
- **Foley & Lardner, 2010-06-14, GM 50/50 warranty share `[F]`.** Supplier reimburses 50% of ordinary warranty cost related to its part. Related if the part is replaced, identified by the dealer, or the repair is under a labour code linked to the part. Applies regardless of whether the part was the root cause. No dispute mechanism.
- **Foley & Lardner, 2022-03-22, via Legal500 `[F]`.** OEMs expand supplier responsibility for ordinary warranty: flat percentage split or a sample-based fault share applied to all failures; no need to show a defect; NTF claims chargeable unless excluded; dealer codes trigger charges.
- **Foley & Lardner, 2023-02-22 `[F]`.** Ordinary warranty assessed by a preset formula regardless of fault; ordinary costs are small next to recalls, which can reach nine figures; litigation rising since 2022.
- **Stout, 2012-03-01 `[F]`.** Contract warranties are fault-based, but cost allocation programmes often impose a fixed percentage regardless of causation; carmaker keeps the right to finally determine the amount; suing a customer is an extraordinary event.
- **Plante Moran, 2014-04-02 `[F]`.** Many OEMs simplify cost sharing to 50/50 even when supplier responsibility is unclear.
- **MAPconnected benchmark via MOTOR, 2026-07-07 `[F]`.** Participants: Ford, GM, Stellantis, VW, Cummins, Kia, Logisnext Americas. Models: default-rate then technical factor; predetermined share-rate; delayed recovery. Monthly automated or quarterly manual billing. Largest disputes: cheap components causing expensive secondary damage. Suppliers challenge test methods and results. No figures; AI not mentioned.
- **MAPconnected via MOTOR, 2026-07-06 `[F]`.** OEM warranty leaders list automating claim adjudication and supplier recovery as an AI opportunity; experienced judgement still needed for complex decisions. No vendors named.
- **MEMA OE Suppliers, Automotive Warranty Management Best Practices `[F]`** (content December 2019, rebranded June 2023; PDF converted).
  - Written by supplier members (Magna, Nexteer, Yazaki and others). It says it is a reference, not a standard.
  - Best practice: dealer data includes complaint, cause and correction; verbatims mandatory; DTCs and scan reports when possible; data downloadable, not PDF; Tier 2s get direct access because Tier 1s sometimes filter data.
  - Technical factors from a truly random sample chosen jointly; avoid pre-screening parts; example of a 60% default factor later set at 25%, with refund.
  - Suppliers should be able to dispute erroneous charges before debiting.
  - Says cost recovery often leads to tense negotiations, escalation and sometimes legal proceedings.
  - Data analysis of repair records is cheaper than physical analysis for many NTFs.
- **CLEPA, warranty principles and warranty handling papers (uploaded 2025-04) `[F]`** (PDF converted).
  - Avoid third parties who manage the warranty process and are paid on financial recovery.
  - Defect coding should be supported by the verbatim; harmonise data formats; suppliers need DTC and surrounding information.
  - Joint dealer access with the OEM is described as unusual.
  - Customer to forward a statistically relevant quantity of parts representing the claimed population.
  - Debits subject to agreement; no cost-sharing before a joint NTF exercise; agree the analysis process (VDA or CQI-14).
  - CLEPA represents over 3,000 companies and over 120 global suppliers.
- **ZVEI training deck, VDA field failure analysis, revision 6, 2016-07-01 `[F]`** and **ZVEI guideline, 2015-09 `[F]`** (PDFs converted).
  - VDA recommendation 2009, audit standard 2011, "also used for contractual agreements".
  - Standard tests, then jointly specified load tests; NTF process starts on agreed triggering criteria.
  - Typical customer data: diagnostics protocols for each dealer repair; worldwide complaints and dealer analysis comments.
  - Sample rate for part return 0–100% depending on reference-market rules.
  - A "not in order" result does not by itself assign responsibility.
- **TÜV SÜD training pages `[S]`.** VDA volume substantially revised in 2018.
- **AIAG CQI-14 `[S]`.** Developed with OESA; 4th edition; NTF decision tree tool.
- **AIAG blog, 2016-08-17 `[F]`.** Mining technician narratives traced blown fuses to windshield leaks; data analysis cheaper than shipping parts.
- **Butzel/Foley summaries of Ford's 2021 terms `[S]`.** Named programmes: Global Warranty Chargeback; Error State Free Warranty Recovery; Warranty Program Agreement.
- **Warranty Week 2006-06-13 survey `[S]`.** OEM respondents' NFF rate below 50%; just under a third of supplier respondents above 50%.

### Disputes and litigation

- **Warner Norcross via JD Supra, 2025-12-18 `[F]`.** Six OEM suits against suppliers in Michigan courts in six months, including FCA US v. Plastic Omnium (customer satisfaction campaign costs). OEMs traditionally use chargebacks and set-off instead of suing; supplier pushback on chargebacks may be a driver.
- **Law360 `[S]`.** FCA sued a parts supplier over a Ram air heater grid relay, October 2024.
- **Crain's via Auto Body News, 2025-07-10 `[F]`.** Ford removed suppliers' annual opt-out clause; Stellantis new term sheets on enforceability. No warranty clause mentioned.
- **No 2024–2026 warranty-specific term change** was found for GM, Ford or Stellantis. The Mercedes-Benz U.S. process revision (April 2025) is the only dated 2025 warranty-process document found.

### Incumbents

- **Tavant Warranty.AI `[F]`.** AI agents flag every claim tied to a supplier-responsible failure and route it for chargeback; AI predicts symptom, remedy and QA codes from technician comments. Named customers: GAF, Cincinnati Inc., Kubota North America, Daimler Truck North America; news items: Mitsubishi Logisnext Americas, Daimler Trucks Asia. Claims 10–20% more supplier recovery.
- **Tavant Supplier Recovery `[F]`.** Contract-driven automated recovery claims; supplier portal to view and action claims and manage returned parts.
- **Axion (formerly Axion Ray) quality-leaders page `[F]`.** Markets an auditable record of supplier failures to support chargebacks and disputes; traceable fault attribution; US$2.2M supplier cost recovery identified at an outdoor equipment OEM; reads technician notes and supplier narratives.
- **Axion customers page `[F]`.** Logos include DENSO, Cummins, Harley-Davidson, Winnebago, Husqvarna, Boeing, RTX, Schneider Electric. DENSO appears only as a logo.
- **Syncron Warranty (Mize merged 2022) `[S]`.** Automatically generates supplier claims and starts parts inspections; vendor cites 30% of warranty cost covered by supplier recovery.
- **SAP S/4HANA warranty supplier recovery (scope item 5HR) `[S]`.** One part flagged as causing damage; reimburser determined from material vendor data. Rule-based.
- **Pega Warranty `[F]` case study, `[S]` docs.** Supplier claim with dispute stage; if supplier denies liability and part is dealer's fault, a chargeback to the dealer. Case study (unnamed commercial vehicle and engine maker): US$12M a year more recovery; 150,000 missed supplier codes had derailed recovery.
- **PTC Warranty, WarrantyHub, Wipro Warranty Cloud, LTIMindtree `[S]`.** All list supplier recovery as a module or service; none found offering a shared verdict.
- **Bosch Software Technologies, warranty and diagnostics `[F]`.** Establishes causal relationship between warranty claims and diagnostic information; reduces NTF claims; 7–10% savings for an automaker. OEM-facing.
- **PrimaSolv, Tier-1 page `[F]`.** Field data positioned as evidence for defending disputed chargebacks; decodes DTCs and freeze-frames; AI pattern analysis across OEMs. No named customers.
- **Deloitte case study `[F]`.** Proprietary Warranty Analytics for a large manufacturer, including supplier chargeback management.
- **iFactory `[F]`.** Monitors NTF rates against agreed thresholds; marketing-heavy, no named customers.
- **J.D. Power Repair Analytics `[S]`.** Industry repair records, subscription for OEM quality teams and Tier 1 suppliers.
- **Predii `[S]`.** Complaint/cause/correction notes are hard to mine; no warranty-allocation product found.
- **GM data portal `[S]`.** Internal tool that analyses and classifies warranty claim verbatims; access via privacy review.
- **Nothing found** for After Inc., Sight Machine, Elementary or Instrumental in the allocation workflow (one search each). "Sentient" was not searched (ambiguous name).

### Data access and shared standards

- **Catena-X CX-0123 Field Quality Standard v4.0.0 `[F]`.** Providers must use models including `fleet.claim_data 3.0.0` and `fleet.diagnostic_data 3.0.0`; warranty models `warranty_claim_request 1.0.0` and `warranty_claim_request_verification 1.0.0` are optional. Analysis methods and algorithms are not standardised.
- **Catena-X `WarrantyClaimRequest` 1.0.0, released 2025-07-01 `[F]`** (GitHub API). Purpose: suppliers that get no quality data from OEMs receive claims at intervals and derive quality analysis from them. 26 named elements, all billing: claim ID, billing ID and date, recovery type, warranty type, recovery group (part family) code, billed amount, billed technical factor, material, labour and other costs, hourly rate, global labour code and description, labour times. No VIN, mileage, complaint text, technician comment or DTC.
- **Catena-X `WarrantyClaimRequestVerification` 1.0.0, 2025-07-01 `[F]`.** Supplier's reply: agreed technical factor, plausibility check between billed and agreed factor, approved or disputed, statement reason.
- **Catena-X `FleetClaim` 3.0.0, released 2025-07-07 `[F]`.** Claim ID, repair date and mileage, customer comment, technician comment, damage code and description, diagnostic sessions, claimed parts with "is part causal", months in service, breakdown, repeated repair. Used for quality tasks.
- **Ford NHTSA response RQ24-003 `[S]`.** Ford's warranty claims data includes technician comments; some claims lack them.
- **Stellantis SAWRP user guide `[S]`.** Reached through eSupplierConnect "Warranty Recovery Programs"; claims behind a debit exportable to Excel. Fields not confirmed.
- **MEMA comparative analysis of North American OEM warranty programs, page dated 2024-05-29 `[S]`.** Covers BMW, Ford, GM, Honda, Hyundai, Mercedes-Benz, Nissan, Stellantis, Subaru, Toyota, VW. Member access; not read.
- **McKinsey `[S]`** (via hunter notes and search). About seven weeks to confirmed root cause; 18% use AI/ML in production for quality prediction; supplier quality a top OEM pain point.

## Market arithmetic (my estimates, labelled)

- Supplier-borne automotive warranty, global: 12–17% supplier share (US data) × US$57.9B global OEM claims (2024) ≈ **US$7–10B a year `[E]`**. Mixes a US share with a global total; double counting possible if OEM figures are net of recoveries.
- Value in play per year: if true-ups and factor disputes move 5–10% of that, **US$0.35–1B `[E]`**. No source measures the contested slice. Anchors only: Mercedes tolerates up to 20% overruled parts; MEMA's example factor moved from 60% to 25%.
- Buyers: 55 US-based suppliers report warranty; CLEPA has 120+ global suppliers. **150–300 suppliers worldwide with at least US$10M a year in OEM warranty charges `[E]`.**
- Revenue ceiling, supplier-side tool: 150–300 × US$100–300K a year ≈ **US$15–90M `[E]`**; a realistic share is far lower. The hunter's US$50–200M assumes per-claim fees on 50–100M claims a year, which requires OEMs to adopt and pay.
- Claim count sanity check: US$57.9B ÷ an assumed US$500 average claim ≈ 115M claims a year `[E]`; the average is my assumption, not sourced.

## Limitations

- Only two OEMs' warranty terms were read in full (Stellantis 2021 global; Mercedes-Benz U.S. 2025 plant-level). GM's evidence is from 2010; Ford's is from 2020–2021 summaries. Toyota, Honda, Hyundai, VW and BMW terms were not found.
- Whether supplier claim exports include technician verbatims and DTCs was not confirmed for any OEM, except that the Catena-X field model has the fields.
- No supplier was interviewed, so budget, willingness to pay and current tools are unknown.
- Vendor capability statements are marketing claims; none was seen working.
- Non-auto generalisation rests on Warranty Week sector totals and vendor customer logos; no non-auto supplier terms were found.
