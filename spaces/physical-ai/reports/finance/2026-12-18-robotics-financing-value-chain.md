# Financing physical AI and robotics: from producer to customer

- **Space:** physical-ai
- **Date:** 2026-12-18
- **Type:** market scan / competitor map
- **Status:** draft — sourced desk research; opportunities have not been validated with buyers
- **Scope:** Producer capital, production and integration working capital, customer acquisition finance, robot-as-a-service (RaaS), servicing and recovery. Primarily US/Europe, with global equipment-finance groups. Consumer robotics and surgical robotics provide useful contrasts; GPU/data-center finance is adjacent, not counted as robot financing.
- **Research notes:** [Incumbents and RaaS](../../sources/2026-12-18-robotics-financing-notes/incumbents-and-raas.md), [challengers](../../sources/2026-12-18-robotics-financing-notes/challengers.md), [production and risk](../../sources/2026-12-18-robotics-financing-notes/production-and-risk.md), [method and calculations](../../sources/2026-12-18-robotics-financing-notes/finance-operations-and-method.md).

## Summary

- **Robotics is financed through a chain of different products:** equity/public support for development; corporate debt, customer advances and working capital for production; equipment loans/leases for customer purchases; and contract-backed debt or asset finance behind RaaS. Financing the manufacturer and financing its customer are separate transactions. Examples and sources: E2–E14.
- **Established finance already exists.** DLL/Universal Robots, BNP Paribas/Exotec, Mitsubishi HC Capital America/Formic and bank HaaS lending are concrete counterexamples to a broad “nobody finances robots” thesis. The harder questions are what gets funded, when cash arrives and who retains performance, cancellation and recovery risk. E3–E9.
- **The YC reference is “Wall Street for the Physical Buildout,” by Brad Flora, in the Winter 2027 Requests for Startups.** It calls for lenders, lessors, securitization and hedges around physical AI. Treat it as an investment thesis, not proof that the entire financing layer is missing. [YC request](https://www.ycombinator.com/rfs), E1.
- **Watch Cenotian, Spotlight, Avout and Formic/S2G.** They address different boundaries: pre-acceptance deployment capital; accepted fixed-payment fleets; deal packaging/capital matching; and an integrated operator with structured capital. Their disclosed maturity and risk exposure differ substantially. E9–E12.
- **Best discovery routes, in our judgment:** lender-accepted deployment/collection evidence and service-continuity/redeployment for one robot class. Integrator milestone finance is another plausible route but already faces direct competition. Generic leasing marketplaces, billing software and “AI underwriting” need a narrower advantage. This is an analytical recommendation, not a portfolio decision.

## Question

How does money reach a robot producer, integrator and actual customer; which established players and challengers participate; and where might a new business remove a financing constraint rather than simply rename an existing lease?

## Findings

### 1. Start with three separate financing questions

1. **Who pays to invent and manufacture the robot?** Capital goes to the producer before, or alongside, customer revenue.
2. **Who pays for the customer's deployment?** The factory, warehouse, hospital or household may pay cash, borrow, lease or purchase a service.
3. **Who carries the asset while the customer pays over time?** In RaaS, the producer/operator may need a second financing arrangement behind the customer subscription.

This separation follows the manufacturer-versus-end-customer distinction in [Hardfin's financing framework](https://blog.hardfin.com/financing-options-for-modern-hardware-companies) and [Stifel's HaaS lending explanation](https://bankwithstifel.com/insights/deep-tech-debt-hardware-as-a-service/) (E2, E8). A customer-facing monthly price alone does not answer any question about the supplier's capital provider.

The chain below is a synthesis of the sourced examples, not one universal transaction:

```mermaid
flowchart LR
    A[Equity / public support / corporate debt] --> B[Robot producer]
    C[Customer advances / supplier terms / working capital] --> B
    B --> D[Components and manufacturing]
    D --> E[Integrator: engineering and installation]
    E --> F[Customer acceptance]
    F --> G[Cash sale or customer loan / lease]
    F --> H[RaaS: operator retains fleet]
    I[Fleet / contract-backed finance] --> H
    H --> J[Customer service payments]
    J --> K[Operations, maintenance and debt repayment]
    H --> L[Return, recovery and redeployment]
```

| Handoff | What needs cash | Available mechanisms and verified examples | What still needs to be underwritten |
| --- | --- | --- | --- |
| Research → usable product | Engineering, prototypes, testing, runway | Equity; public venture debt. EIB signed €8m for Nomagic's RDI/commercialization; this is producer finance, not a customer lease. E13 | Whether the company can deliver a product at all; repayment source beyond an unproven prototype |
| Orders → production | Components, contract manufacturing, inventory | Customer advances/milestones, supplier terms, corporate/growth debt. Symbotic documents upfront/milestone consideration; Dexory combines equity with Bootstrap growth debt. E2, E14–E15 | Order enforceability, cancellation, supplier lead times, cash conversion, inventory and company credit |
| Production → factory acceptance | Engineering, software, installation, commissioning | Progress funding and project finance programs: DLL offers project/progress finance; Cenotian targets integrator working capital before acceptance. E4, E10 | Cost overruns, technical completion, acceptance criteria and who pays if the customer rejects the system |
| Accepted installation → customer acquisition | Purchase price or lease principal | End-customer equipment loan/lease: DLL/UR, BNP/Exotec, FANUC/First American. E3, E5–E6 | Customer credit, equipment title, contract rights, warranties and realizable collateral value |
| Installed fleet → recurring customer service | Upfront fleet cost recovered over years | OEM corporate debt, HaaS debt, fleet sale-leaseback or purchase of eligible payment streams. Stifel, Hercules/Locus, Serve/Farnam, Formic/S2G and Spotlight illustrate distinct structures. E8–E9, E11, E16, E19 | Payment minimums, utilization, support cost, collections, concentration, cancellation and operator survival |
| Returns/default → recovery | Removal, repairs, software access, recommissioning | OEM buyback/refurbishment and resale: ABB and KUKA have existing channels. E20 | Net proceeds after recovery costs; whether software, support and customer access can transfer |

**Evidence gap:** This scan did not verify a named robotics-specific purchase-order factoring deal. Inventory finance, PO finance and invoice factoring are possible structures to investigate, not interchangeable labels for the documented growth-debt examples.

### 2. How the principal customer models move money and risk

These are analytical archetypes; definitive contracts can combine them.

| Customer model | Money flow | Owner / debtor | Main retained risks to inspect |
| --- | --- | --- | --- |
| Cash purchase | Customer → OEM/integrator | Customer normally owns accepted equipment | Customer ties up cash and bears utilization; supplier still owes contractual delivery/warranty obligations |
| Customer equipment loan | Lender → vendor; customer → lender | Customer owns equipment subject to security | Customer repayment obligation can survive disappointing economics; lender examines customer credit and collateral |
| Third-party equipment lease | Lessor buys from vendor; customer pays lessor | Lessor holds title; end options vary | Hardware finance and OEM software/service may be separate. Performance support does not automatically belong to the lessor |
| RaaS with fixed commitment | Operator funds robot; customer pays recurring fee | Operator/financing vehicle holds fleet; operator may owe a separate loan | Customer commits cash over time; operator retains service delivery and financing exposure according to documents |
| Usage/output-based RaaS | Operator funds asset; customer pays for measured usage/output | Depends on fleet financing | Someone must absorb low utilization and performance shortfall. Minimums, termination payments and guarantees determine how much flexibility is real |
| Fleet sale-leaseback | Operator sells equipment to financier, leases it back, serves customers | Financier's title and accounting treatment depend on structure | Operator can still owe fixed rent, insurance and maintenance even if customer receipts stop |
| Purchase of contracted payment rights | Financier pays upfront for eligible future payments | Payment rights and equipment title may be held separately | Assignability, offsets, service obligations, holdbacks and recourse determine the actual transfer of risk |

Sources: the financing framework and bank descriptions in E2/E8; executed Serve documents in E19; Spotlight's stated eligibility in E11; and the contrasting Locus/Intuitive models in E16–E17.

Two examples make the distinction concrete:

- **Locus:** Its chief legal officer describes annual subscriptions, a minimum three-year commitment, advance payment, implementation fees and site responsibilities. The wording does not establish that all three years must be paid in one invoice. This is more committed than an unrestricted pay-only-when-used offer. [Contract explanation](https://locusrobotics.com/resources/blog/raas-warehousing-legal-considerations/), E16.
- **Intuitive Surgical:** Its Q3 2026 filing reports 53% of quarterly da Vinci placements under operating leases and 1,974 installed da Vinci systems under usage-based leases at September 30. Those usage arrangements generally have no minimum payments or financial exit penalty; the company explicitly recognizes utilization risk. This is a mature robotics precedent, not evidence that an early humanoid fleet has equivalent economics. [10-Q, pp.39–40](https://isrg.intuitive.com/static-files/42b1fa2c-4c6e-4dd7-90b9-acceda8baded), E17.

**Accounting matters:** Monthly billing does not establish off-balance-sheet treatment. IFRS 16 generally requires lessees to recognize assets/liabilities for leases over 12 months, subject to exceptions; a service contract can also require embedded-lease analysis. [IFRS overview](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-16-leases/) and [Fox/Hardfin case](https://www.hardfin.com/customer-stories/fox-robotics), E21–E22.

### 3. Established players and channels

“Key” here means strategically relevant to this financing chain, not ranked by robotics market share. Public materials do not establish comparable robot-specific portfolios.

| Player / channel | Role in the chain | Why it matters | Evidence boundary |
| --- | --- | --- | --- |
| **DLL + Universal Robots** | Global vendor-finance channel through distributors | Named cobot leasing partner since 2020; current UR FAQ still identifies DLL | Program availability, not universal approval or a guarantee of task performance. E3 |
| **DLL intralogistics / pay-per-use** | Project and equipment finance | Advertises engineering, installation, hardware/software and progress funding; also usage-linked offerings | Bundling soft costs and usage finance are already offered; exact retained risk is deal-specific. E4 |
| **BNP Paribas + Exotec** | OEM working capital/guarantees and end-buyer finance | Bank describes starting with an Exotec customer's lease request, then supporting more of the chain | Named relationship; no disclosed facility size or customer default performance. E5 |
| **First American Equipment Finance + FANUC** | OEM-linked customer finance | FANUC's Cobot & Go page names the financier | Separate from Cardinal/Ascentium's CRX+ package channel; neither is proof of output-based billing. E6 |
| **Siemens Financial Services** | Industrial vendor/customer finance | Existing manufacturing finance that can cover a broader equipment program | Relevant incumbent capability; inspected example is anonymized, not a named robot loan. E7 |
| **Mitsubishi HC Capital America** | RaaS lifecycle financier and strategic investor | Named agreement with Formic links automation delivery to external finance | Equity investment and commercial financing are distinct; amount/first-loss terms undisclosed. E9 |
| **Stifel / SVB** | HaaS lending to the hardware producer/operator | Contract-linked BOM financing bridges build cost and subscription receipts | Stifel case anonymized; SVB brochure statistics are historical, across HaaS, not robot market size. E8 |
| **Hercules / Trinity / Bootstrap Europe** | Corporate/growth or equipment credit | Hercules discloses Locus debt; Trinity explicitly includes robotics/HaaS; Bootstrap backs Dexory | These are different products. Corporate credit is not automatically a nonrecourse fleet loan. E14, E16, E25 |
| **Intuitive Surgical** | OEM-funded leasing to hospitals | Demonstrates fixed and usage-based financing inside a mature robot business | Adjacent benchmark; closed ecosystem and mature demand limit comparison to newer autonomy. E17 |
| **EIB and public/bank syndicates** | Producer R&D and industrial scaling | Nomagic RDI loan; Quantum Systems' 2026 €150m debt package includes public and commercial banks | Producer growth finance; public-policy/defence context can matter. E13 |

**Competitive implication — analysis:** An entrant needs an advantage over established finance in a defined class of transactions: previously ineligible assets, earlier cash release, less manual servicing, better loss prediction, or economical recovery. “Finance robots monthly” is already a supplied product.

### 4. Challengers, operators and enabling companies

| Player | Actual role supported by public evidence | What to watch / limitation |
| --- | --- | --- |
| **Cenotian** | Technical qualification plus deployment finance. Offers integrator loans up to 95% of project price; separately buys machines for factory trial/rental/purchase arrangements, including a six-month decision point | Direct competition for pre-acceptance finance and technical underwriting. Announced $48m combines equity/debt; public evidence does not establish repayment performance or broad US availability. E10 |
| **Spotlight Capital** | Offers equipment/payment-right financing through vehicles after formal customer acceptance; OEM generally keeps software/service economics | Explicitly excludes pilots, pre-acceptance exposure and usage-only contracts without minimums. Funded portfolio/committed capacity not established by inspected materials. E11 |
| **Avout — YC F26** | Prepares underwriting packages and matches physical-infrastructure deals to capital partners | Reports capital-provider LOIs and a data-center term sheet. These do not establish funded robotics loans. An arranger is different from a lender holding credit risk. E12 |
| **Formic + S2G** | Automation operator with external structured capital, plus the Mitsubishi relationship | Strong example of combining deployment/service with finance. $50m October 2026 growth package mixes Series B and debt; not $50m of robot loans. E9 |
| **Locus Robotics** | Warehouse RaaS operator; customer commitments plus corporate financing | Hercules held $65m principal of Locus senior secured debt at September 30, 2026. This is lender-held principal, not a newly announced fleet facility. E16 |
| **Agility + GXO** | Humanoid producer/operator and logistics customer under a multi-year RaaS agreement | Customer confirms the commercial model; inspected releases do not identify an external fleet lender or detailed economics. October 2026 expansion targets early 2027. E18 |
| **Exol — formerly GreenBox; SoftBank/Symbotic JV** | Warehouse-as-a-service business aggregates systems and customer demand | Initial $100m equity and a $7.5bn multi-year systems purchase commitment are different quantities; the commitment is not a financing facility or cash already deployed. E23 |
| **Hardfin** | Asset lifecycle, billing and finance-operations software; Fox Robotics is a named case | Direct competitor to generic robot-finance operations software. Software records support financing; they are not lending capital. E22 |
| **Koop / Autonomy Insurance Services** | Specialist insurance agency placing coverage for autonomous/robotics businesses | Coverage can enable contracts; the agency is not the risk-bearing insurer or a robot lender. E24 |
| **Munich Re / HSB** | Insurer-backed OEM repair/availability/performance offerings and data capabilities | Relevant partner and competitor for guarantees; no general autonomous-robot credit guarantee established here. E24 |

**The timing distinction is material:** Cenotian markets funding through build and acceptance; Spotlight focuses on assets already accepted and performing. Both can be called “robot financing,” but the first addresses completion risk that the second explicitly screens out. Their definitive pricing, guarantees and loss-sharing need deal documents. E10–E11.

Avout also provides a concrete connection to YC's physical-buildout theme. Its current evidence is preliminary, so this report does not repeat earlier ambiguous “live deal” text as funded volume. [YC profile](https://www.ycombinator.com/companies/avout), E12.

### 5. Four cases that show what financing really transfers

**A. Formic: finance sits behind an operating promise.** Mitsubishi's June 2024 announcement identifies lifecycle financing and an equity investment. Formic's October 2026 release describes an all-in monthly offering and $50m mixed growth capital including S2G debt. In an April 2026 S2G interview, its CEO describes a facility backed by expected robot revenue. These are credible capital relationships, but public materials do not reveal advance rates, recourse or losses. The CEO's term “asset securitization facility” does not by itself demonstrate a publicly rated/traded robot ABS issue. Older hourly billing descriptions should not be applied to every current Formic product. E9.

**B. Serve/Farnam: a lease can leave operating risk with the robot company.** A December 2022 schedule lists approximately $4.46m equipment cost and $189,262 monthly rent for 24 months, plus a deposit. The master agreement leaves maintenance, insurance/loss and software-failure exposure with Serve. Its financial disclosure treated this as a failed sale-leaseback financing—an accounting classification, not a borrower-default finding. The deal was later modified; Serve's 2026 filing says it purchased the assets in April 2025 for about $2.2m and the liability is settled. The original schedule is therefore historical, not current capacity. E19.

**Interpretation:** The capital bridge did not make the lessor responsible for delivering productive robot work. A robot company's customer receipts can vary while its financing bill remains fixed.

**C. BNP/Exotec: the same relationship can fund both sides.** A customer's leasing request in mid-2022 led BNP to arrange financing; its account later describes working capital, guarantees and buyer finance for Exotec. This is a practical example of producer and customer finance linked through a bank relationship. No facility amount or risk-transfer terms were disclosed. E5.

**D. Symbotic: the end customer can fund part of production.** Its FY2026 filing describes consideration typically due upfront or at milestones, while the investor presentation separates systems from later software/service revenue. Customer cash can support construction before operation; payment milestones and revenue recognition still need to be distinguished. A startup cannot assume customers will accept comparable advance-payment terms. E15.

### 6. The consumer endpoint is a separate financing problem

1X's current NEO order page advertises **$20,000 ownership**, **$499/month subscription** and a **$200 refundable deposit**. Its preorder terms require later acceptance and terms of sale. The deposit is neither full purchase funding nor proof of an active, financeable subscription receivable. The pages inspected do not identify a third-party consumer lender or establish delivery/profitable service economics. [Order page](https://www.1x.tech/order), [terms](https://www.1x.tech/legal), E26.

**Analysis:** A household subscription has no factory purchase order or enterprise obligor behind it. Financing would need evidence about consumer payments, returns, useful service, repair/support costs and recoverable hardware. A consumer ownership loan and an OEM-funded rental would distribute those risks differently. Consumer robot financing should be evaluated as its own segment, rather than inferred from warehouse RaaS adoption.

### 7. What makes physical AI difficult to finance?

The following is an underwriting checklist synthesized from contracts, lender materials and recovery offerings, not measured sector-wide default evidence (E4, E8, E11, E19–E25).

| Risk | Decision it affects | Evidence worth collecting |
| --- | --- | --- |
| Technical completion / acceptance | Whether money can be released before customer sign-off | Bill of materials, supplier commitments, acceptance tests, milestone sign-offs, delay/change-order history |
| Customer credit / concentration | Whether contractual cash will actually be collected | Customer financials, payment history, deposits, contract minimums, ageing and portfolio concentration |
| Utilization and task performance | Whether usage revenue covers fixed costs | Billable successful work, demand availability, failed/retried tasks, downtime causes and credits; distinguish machine uptime from paid output |
| Service / intervention cost | Whether recurring revenue leaves cash for debt | Field-service visits, remote human time, replacement parts, warranty obligations and maintenance reserves |
| Software / OEM continuity | Whether collateral remains usable after supplier failure | Transferable licenses, support rights, spare parts, access permissions, workable backup servicing and step-in arrangements |
| Residual / redeployment | Whether default recovery or lease-end return is economical | Real sale proceeds net of removal, repairs, safety assessment and recommissioning; identify actual alternative users |
| Contract / data integrity | Whether a financier can rely on reported assets and payments | Serial-number register, customer acceptance, invoice/collection reconciliation, asset swaps, insurance status and audit trail |

ABB and KUKA already demonstrate refurbishment/resale channels for established robots. That counters a blanket assumption of zero robot residual value. It does not establish residual curves for a proprietary learned system or an unconditional future buyback price. E20.

An SPV can hold equipment/payment rights, but **our analytical test** is whether cash collection and service can continue if the OEM fails. Entity structure alone does not supply missing software rights, replacement technicians or a second buyer.

### 8. Illustrative economics: cheap capital cannot repair weak deployment economics

**Invented example, not a market quote or company forecast.** One installed robot costs $100,000: $70,000 hardware/BOM plus $30,000 integration/other upfront cost. Assume a lender funds only the $70,000, amortized over 36 months, with no balloon or fees. Assume fixed operating/service cash cost of $900/month across the usage range and realized revenue of $10 per billable hour.

| Scenario | Customer receipts/month | Debt payment/month | Cash left after service and debt |
| --- | --- | --- | --- |
| 400 billable hours; 12% nominal annual interest | $4,000 | $2,325 | $775 |
| 300 billable hours; 12% interest | $3,000 | $2,325 | **−$225** |
| 400 billable hours; 8% interest | $4,000 | $2,194 | $906 |
| 300 billable hours; 8% interest | $3,000 | $2,194 | **−$94** |

Arithmetic uses monthly rate = annual rate / 12 and level month-end payments. It excludes taxes, overhead, fees, reserves, late collections, default/recovery losses and repayment of the initial $30,000 contribution. This is cash contribution after debt service, not accounting gross margin or a full lender DSCR. [Calculation notes](../../sources/2026-12-18-robotics-financing-notes/finance-operations-and-method.md).

**Implications of these assumptions:** Cutting the rate from 12% to 8% saves about $131/month; losing 100 billable hours removes $1,000. The producer still needs $30,000 beyond the loan. Two months of deployment delay while 12% amortization is running require another $4,650 in debt payments before receipts, excluding operating cost. A financing product that changes advance timing, acceptance certainty or utilization risk could matter more than a modestly lower rate.

### 9. Where opportunities could arise

These are **unvetted hypotheses and relative discovery priorities**, not viability scores. Founder access, available capital and fit are unknown. Public product claims establish competition and plausible workflows; they do not validate unmet demand.

| Discovery priority / opportunity | Buyer and concrete workflow | Possible business and advantage | Competition / difficulty | Cheapest useful test and reason to stop |
| --- | --- | --- | --- | --- |
| **First: deployment evidence that releases financing** | Equipment-finance credit/portfolio head or OEM CFO; approving a draw, acceptance or covenant report for repeated deployments | Connect signed contracts, serial numbers, acceptance, actual billable work, service cost and collections into lender-approved evidence. Setup + recurring portfolio fee | Hardfin covers asset finance operations; Cenotian and Avout build qualification/packages. Need one costly unresolved exception, not a general dashboard | Reconstruct five delayed/rejected draws with a lender and OEM. Obtain agreement that a specified evidence package changes approval, advance or turnaround. Stop if financial statements alone determine the decision or existing tools handle it cheaply |
| **First: service continuity and net recovery for one robot class** | Lessor/credit fund asset manager; funding or recovering startup-OEM equipment | Inspection, software/support transfer, backup servicing and redeployment; service fees and recovery spread | ABB/KUKA cover established equipment; new proprietary systems may depend on the OEM. High operational/legal burden | Secure rights and redeploy returned units to a real second user. Stop if rights cannot transfer or all-in recovery cost consumes the proceeds |
| **Conditional: integrator milestone funding** | Integrator CFO/project controller; paying suppliers/engineers before factory acceptance | Underwrite one repeatable cell type; staged disbursement with lender partners, origination and servicing revenue | Cenotian is direct competition; DLL already offers progress/project finance. Requires capital relationships and completion-risk expertise | Examine five real delayed projects, supplier invoices and acceptance clauses; obtain partner terms. Stop if the cause is poor delivery/customer credit rather than an economically bridgeable cash gap |
| **Conditional: embedded finance for a narrow OEM/distributor channel** | OEM sales/finance lead; quoting a deployment to a customer that cannot pay upfront | Quote-to-credit workflow, bankable contract structure and lender routing; origination/service fees | UR/DLL, FANUC channels, BNP and Avout already address distribution. Broad marketplaces have limited differentiation | Take ten actual eligible quotes to existing programs. Continue only with a repeated exclusion, meaningful execution delay or underserved ticket/geography; stop if standard programs already work |
| **Partner-led: performance-backed availability product** | OEM commercial lead, insurer/broker and lender; guaranteeing a measurable task or uptime obligation | Contract-specific measurement/claims evidence and servicing, with risk held by a carrier/capital partner | Munich Re/HSB and specialist brokers already operate nearby. Correlated failures and coverage exclusions matter | Obtain an actual insurer indication tied to a buyer contract and compare full cost. Stop if coverage fails to remove the contractual issue or premiums erase value |
| **Capital/operations intensive: vertical RaaS delivery** | Factory/warehouse operator buying a completed task | Bundle proven hardware, integration, finance and service in one narrow workflow | Formic, Locus and task-specific operators are direct alternatives. Requires deployments, field operations and funding | Reconstruct per-site contribution including intervention, maintenance, replacement, debt and idle time. Stop if usage/renewal or fully loaded economics cannot cover the commitment |

**Our interpretation:** The promising layer is where operating facts change a financial decision. A technically rich data product has weak value if it does not improve approvals, speed, losses, collections or recovery. A direct lender needs repeatable origination, risk capital and servicing capability as well as software.

For business scale, distinguish capital deployed from revenue. **Illustrative assumption:** $100m annual originations at a 2% gross fee yields $2m revenue before underwriting, sales, servicing and any losses. This is not a market fee estimate. A large “robot financing market” does not automatically imply a large software or brokerage revenue pool.

**Longer-horizon hypothesis:** Diversified robot cash-flow portfolios could support broader institutional funding as contracts, servicing and loss data mature. Formic/S2G provides a structured-capital precedent, but this research did not establish a broad public robot-ABS market or standardized robot residual-value hedges. GPU hedging examples in the YC thesis should not be treated as existing robot derivatives. E1, E9.

## Evidence

All links checked **2026-12-18**. Source dates are publication/filing dates unless stated. Facts elsewhere reference these entries; archetypes, economics and opportunity judgments are explicitly analytical. Multiple reports of one financing announcement are one underlying event. Current offers remain subject to underwriting and contract terms.

| ID / claim | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| E1 — YC physical-buildout financing thesis | [YC Requests for Startups, Brad Flora section](https://www.ycombinator.com/rfs) | Winter 2027 edition; exact post date unstated / 2026-12-18 | Primary investor thesis. Its unspecified high-earning-robot example is not a typical revenue benchmark |
| E2 — Manufacturer finance differs from end-customer leasing; cash can come from customers/suppliers/CMs | [Hardfin financing framework](https://blog.hardfin.com/financing-options-for-modern-hardware-companies) | 2024-01-31 / 2026-12-18 | Practitioner/vendor explanation, not transaction documentation or current pricing |
| E3 — DLL/UR named leasing channel; still identified in FAQ | [UR announcement](https://www.universal-robots.com/news-and-media/news-center/universal-robots-launches-financial-services-leasing-program-in-collaboration-with-dll/), [current FAQ](https://www.universal-robots.com/insights/faq/) | 2020-01-09; FAQ undated / 2026-12-18 | Primary OEM sources. No loan volume or universal credit eligibility |
| E4 — Project/soft-cost/progress and usage-linked finance already offered | [DLL intralogistics](https://www.dllgroup.com/en/industries/intralogistics), [team/project finance](https://www.dllgroup.com/en/blogs/blogsoverview/Passionate-about-intralogistics-financing-Meet-the-team-making-automation-accessible), [pay-per-use](https://www.dllgroup.com/en/solutions/pay-per-use) | Undated; team article 2026-02-25 / 2026-12-18 | Primary provider marketing retrieved through search extraction; direct open access errors. No inspected definitive agreements |
| E5 — BNP customer lease, Exotec working capital/guarantees/buyer finance | [BNP/Exotec case](https://group.bnpparibas/en/newsroom/news/how-exotecs-robots-are-transforming-the-warehouse-industry) | 2024-04-29; describes mid-2022 start / 2026-12-18 | Named bank/vendor case; customer and facility amounts not disclosed |
| E6 — FANUC/First American; distinct CRX+ channel | [FANUC Cobot & Go](https://www.fanucamerica.com/es-mx/cobot-go-financing), [CRX+ package](https://www.fanuccobotplus.com/) | Undated current pages / 2026-12-18 | OEM/channel offers, not funded volumes. Hourly payment equivalent is not evidence of metered output billing |
| E7 — Siemens industrial program capability | [SFS manufacturing case](https://www.siemens.com/en-gb/products/financial-services/industrial-manufacturing/digital-technology-use-case/) | Undated / 2026-12-18 | Anonymized provider case; not a named robot financing transaction |
| E8 — HaaS bank debt against contracted build costs | [Stifel explanation](https://bankwithstifel.com/insights/deep-tech-debt-hardware-as-a-service/), [SVB brochure](https://www.svb.com/contentassets/8e9e10975056472bb9b40dfb009aebf3/svb_haas_lending.pdf) | 2024-09-12; SVB ©2024 with 2023 statistics / 2026-12-18 | Stifel case anonymized. SVB read via indexed PDF; direct open failed. HaaS totals are not robot-only commitments |
| E9 — Formic's named capital partners and mixed growth funding | [Mitsubishi announcement](https://www.mitsubishi-hc-capital.com/english/news/assets/pdf/2024062602.pdf), [Formic growth release](https://www.businesswire.com/news/home/20261022651853/en/Formic-Raises-$50-Million-to-Scale-Physical-AI-Across-American-Manufacturing), [S2G CEO interview](https://s2g.investments/insights/podcast-saman-farid), [current pricing description](https://formic.co/lp/accounting-for-robots) | 2024-06-26; 2026-10-22; 2026-04-23; pricing undated / 2026-12-18 | Primary announcements/interview; $50m equity/debt split not disclosed in issuer release. No public facility terms or rated ABS evidence |
| E10 — Cenotian deployment products; $48m mixed equity/debt; new technical underwriting entrant | [Cenotian](https://cenotian.com/), [Plural investment thesis](https://www.pluralplatform.com/features/why-we-invested-in-cenotian), [funding/early-customer report](https://techfundingnews.com/plural-leads-48m-pre-seed-cenotian-factory-robots/) | Site undated; articles 2026-12-01 / 2026-12-18 | Company/investor claims plus secondary interview. Funding split and repayment track record unavailable. Team's historical assets are not Cenotian's portfolio |
| E11 — Spotlight post-acceptance eligibility, vehicles and retained obligations | [Spotlight](https://spotlightcapital.com/), [legal disclosures](https://spotlightcapital.com/legal) | Site undated; disclosures updated 2026-08-12 / 2026-12-18 | Offered structure; financed volume/capital commitments not established. Holdbacks and recourse depend on documents |
| E12 — Avout YC F26 deal packaging; preliminary financing traction | [YC/Avout profile and launch](https://www.ycombinator.com/companies/avout) | Undated current profile / 2026-12-18 | Founder-maintained primary description. LOIs and term sheets are not funded robotics loans |
| E13 — Public/bank producer capital | [EIB/Nomagic project](https://www.eib.org/en/projects/all/20220854), [EIB/Quantum Systems package](https://www.eib.org/en/press/all/2026-057-quantum-systems-secures-new-european-financing-package-to-scale-the-future-of-unmanned-technologies) | Nomagic signed 2023-12-22, summary 2024-03-25; Quantum 2026-02-12 / 2026-12-18 | Lender registry/announcement; signed amounts, not necessarily fully disbursed. Drone/defence context limits generalization |
| E14 — Dexory producer equity plus Bootstrap growth-debt expansion | [Dexory funding announcement](https://www.dexory.com/en-us/insights/strong-customer-demand-enables-dexory-to-secure-165m-in-funding) | 2025-10-14 / 2026-12-18 | Borrower announcement: $165m total, $100m equity plus facility expansion. Not all equity, all drawn cash or documented nonrecourse fleet debt |
| E15 — Customer advances/milestones help fund Symbotic construction | [FY2026 10-K](https://www.sec.gov/Archives/edgar/data/1837240/000183724026000049/sym-20260926.htm), [November presentation p.19](https://ir.symbotic.com/static-files/efde9036-b89a-4c71-9056-b3eb8c4bc85c#page=19) | 2026-11-23; 2026-11 / 2026-12-18 | Primary filing/presentation. Cash billing and revenue recognition differ; no universal milestone percentages inferred |
| E16 — Locus customer commitments and Hercules corporate debt | [Locus CLO explanation](https://locusrobotics.com/resources/blog/raas-warehousing-legal-considerations/), [Hercules 10-Q investment schedule](https://investor.htgc.com/sec-filings/all-sec-filings/content/0001280784-26-000054/htgc-20260930.htm) | 2025-03-28; filed 2026-10-29, balance 2026-09-30 / 2026-12-18 | Executive description + lender filing. $65m held principal is not total/new Locus financing; subscription wording does not prove three-year lump-sum prepayment |
| E17 — Intuitive lease scale and usage risk | [Q3 2026 10-Q, pp.39–40](https://isrg.intuitive.com/static-files/42b1fa2c-4c6e-4dd7-90b9-acceda8baded) | Filed 2026-10-21; period end 2026-09-30 / 2026-12-18 | Primary filing. Quarterly placement share and installed usage-lease count; not market share or a new robotics credit facility |
| E18 — GXO/Agility commercial RaaS; later expansion planned | [Initial customer agreement](https://gxo.com/news_article/gxo-signs-industry-first-multi-year-agreement-with-agility-robotics/), [2026 expansion](https://gxo.com/news_article/gxo-and-agility-robotics-expand-partnership-to-accelerate-deployment-of-humanoids-in-u-s-operations/) | 2024-06-27; 2026-10-26 / 2026-12-18 | Customer-side model confirmation. New sites target early 2027; no disclosed fleet lender or full contract economics |
| E19 — Serve/Farnam historical equipment financing and risk allocation | [Master agreement](https://www.sec.gov/Archives/edgar/data/1832483/000121390023063662/ea180762ex10-14_patriciaacq.htm), [Schedule 001R](https://www.sec.gov/Archives/edgar/data/1832483/000121390024018566/ea0200355ex10-16_serverobot.htm), [accounting disclosure](https://www.sec.gov/Archives/edgar/data/1832483/000121390024001568/ea191265-424b3_serverobo.htm), [modified schedule](https://www.sec.gov/Archives/edgar/data/1832483/000121390024018566/ea0200355ex10-17_serverobot.htm), [2026 settlement disclosure](https://www.sec.gov/Archives/edgar/data/1832483/000183248326000051/serv-20260930.htm) | Agreement 2022-06-06; schedule 2022-12-03; prospectus dated 2023-12-14; amendment 2023-12-28; 10-Q 2026-11-05 / 2026-12-18 | Primary contracts/filings; terms changed over time. No lender IRR or zero-residual assumption asserted. Historical lease is settled |
| E20 — Existing robot recovery/refurbishment channels | [ABB remanufacturing](https://www.abb.com/gb/en/areas/robotics/services/remanufacturing-and-workshop-repair), [ABB buyback](https://new.abb.com/products/robotics/nl/service/remanufacturing-and-workshop-repair/buy-back), [KUKA used robots](https://www.kuka.com/en-us/services/kuka-used-robots) | Undated current pages / 2026-12-18 | OEM offers; no model-level resale curves or unconditional future residual guarantees |
| E21 — Lease accounting qualification | [IFRS Foundation: IFRS 16](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-16-leases/) | Effective 2019-01-01; overview undated / 2026-12-18 | Primary accounting overview; individual contract/jurisdiction assessment separate |
| E22 — Finance-operations software already serves robotics | [Hardfin product](https://www.hardfin.com/), [Fox Robotics case](https://www.hardfin.com/customer-stories/fox-robotics) | Undated / 2026-12-18 | Vendor product/case study; no independent validation of claimed savings. Asset swaps, billing and embedded-lease workflow documented |
| E23 — Exol/GreenBox warehouse-service capital and commitment | [SoftBank JV announcement](https://group.softbank/en/news/press/20230724), [2026 Symbotic proxy p.61](https://ir.symbotic.com/static-files/3ab872f4-917b-4521-8ba2-10c097912611#page=61), [current WaaS page](https://www.symbotic.com/solutions/warehouse-as-a-service/) | 2023-07-24; proxy 2026-01-16; page undated / 2026-12-18 | Primary transaction/filing. December 2025 trade-name change; related-party systems commitment differs from funded capital |
| E24 — Insurance enablers and defined performance guarantees | [Koop insurance/legal status](https://www.koop.ai/insurance), [Verobotics case](https://www.koop.ai/customer-stories/verobotics), [Munich Re/HSB OEM offerings](https://www.munichre.com/en/solutions/for-industry-clients/original-equipment-manufacturers.hsb.html) | Undated; case 2025-03-13 / 2026-12-18 | Agency/insurer product claims and vendor case. No universal coverage, robot credit guarantee or policy pricing established |
| E25 — Existing equipment lender and custom-collateral issues | [Trinity equipment finance](https://trinitycapital.com/equipment-financing/), [First Citizens modern factory finance](https://www.firstcitizens.com/small-business/insights/finance/manufacturing-equipment-financing-for-modern-factories) | Undated; bank article 2026-12-14 / 2026-12-18 | Provider marketing/analysis, not empirical robotics loss statistics |
| E26 — Consumer ownership, subscription and deposit differ | [1X NEO order](https://www.1x.tech/order), [preorder terms](https://www.1x.tech/legal) | Order page undated; terms updated 2025-10-28 / 2026-12-18 | Advertised offer, not proof of delivery, financed consumer receivables or profitable subscriptions |

## Implications

**Recommended next research:** Investigate one robot class with repeat deployments—such as palletizing cells, warehouse AMRs or autonomous forklifts—and one financing decision. Compare the existing OEM/lessor program before building a new product.

Run a bounded discovery exercise, **not yet run**:

1. Obtain anonymized records for five delayed/rejected financing cases from two OEMs/integrators and two capital providers. Capture the quote, costs, milestones, contract, funding conditions and actual rejection/delay reason.
2. Separate customer-credit problems from completion, operating-performance, documentation and recovery problems. Have the capital provider identify which missing evidence would change its decision.
3. Build one evidence package manually using existing systems; compare it against Hardfin, the incumbent vendor-finance channel and Cenotian/Spotlight eligibility as applicable.
4. **Proposed support threshold:** at least three of five cases share a fixable evidence/servicing problem; one financier agrees to use the package in a live decision; and a buyer agrees to pay for the work. These are test-design choices, not universal success thresholds.
5. **Contradiction threshold:** the cases are rejected for unaffordable economics, unproven technical delivery or weak customer credit that the proposed workflow cannot change; or the existing program solves them with little extra work.

If direct lending is the intended business, the next deliverable is a real partner term sheet specifying eligible assets/contracts, capital availability, advance timing, recourse, reserves, servicing and recovery. A financing website or letter of intent is insufficient to establish the business's economics.

No portfolio status, shortlist or investment decision is changed by this report.

## Open questions

- Which exact asset class, customer size and geography show repeatable financing exclusions rather than general complaints about capital?
- How much fully deployed cost is funded, and when: order, factory acceptance, site acceptance or first collections?
- What are actual advance rates, fees, covenants, loss-sharing, defaults and recoveries for robot portfolios? Comparable public loan-level data was not found.
- Who owns the contract, equipment, software rights and customer relationship if the operator fails? Can a backup servicer actually operate the fleet?
- Do operational data improve credit outcomes enough for a lender to pay, or mainly help the OEM's billing and service team?
- Can an independent entrant access cross-OEM operating and loss data, with permission, that an OEM or existing lessor cannot assemble itself?
- What proportion of customer demand is willingness to finance an effective robot versus willingness to pay for a robot whose useful work is still uncertain?
- What founder relationships, capital, operational capacity and preferred business model can we bring? Those remain unknown.

**Coverage limits:** Representative public-source scan, principally US/Europe; not a census of Chinese/Asian domestic leasing, export-credit programs or every robot vertical. No customer interviews, negotiated quotes or independent underwriting/loss audit. Unpublished private facilities may exist. Sources with access limitations are identified above; current marketing and historical contract terms are kept distinct.
