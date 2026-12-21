# What information is needed to finance robots?

- **Space:** physical-ai
- **Date:** 2026-12-18
- **Type:** technical deep dive / financing diligence
- **Status:** draft — public-source research; not a negotiated lender checklist
- **Related:** [Financing value chain, players and opportunities](2026-12-18-robotics-financing-value-chain.md); [finance report index](README.md).
- **Sources:** [Lender information requirements](../../sources/2026-12-18-robotics-financing-notes/lender-information-requirements.md), [robot-specific requirements](../../sources/2026-12-18-robotics-financing-notes/robot-data-requirements.md).

## Summary

- **There are two layers: ordinary credit information and information about the robot deployment.** The first establishes who owes money and their ability to repay; the second establishes what is being funded, when it can earn revenue and what happens if it fails. Which layer dominates depends on the financing route. F1–F8.
- **An end customer financing an equipment purchase can face a relatively short application.** A manufacturer financing a fleet or an integrator financing construction can face company financials, contracts, costs, acceptance evidence and asset reporting. A full technical data room is not a universal requirement. F1–F6.
- **One specialist publishes a concrete starting package:** Spotlight lists representative customer contracts, a deployment summary, payment schedule, product information, operating history, telemetry availability and existing financing. Detailed customer identity/financials come later. F4.
- **Approval, release of cash and ongoing monitoring are different stages.** A master facility can be agreed before a particular robot qualifies for funding; deployed assets, acceptance, invoices and eligible collateral must be evidenced under the facility's terms. F4, F6–F9.
- **A possible product opportunity is reconciling robot → contract → acceptance → invoice → cash received.** That is our hypothesis, not a lender-mandated data standard. Raw robot logs alone do not establish customer repayment or an enforceable payment obligation.

## Question

When a producer, integrator, robot operator or actual customer seeks financing, what information do they provide, who supplies it, and what must be refreshed after funding?

## Findings

### 1. Identify whose credit is being assessed

| Financing situation | Principal applicant | Information emphasis | Public evidence |
| --- | --- | --- | --- |
| Factory/warehouse borrows or leases to buy equipment | End customer | Business/owner details, credit, supplier, quote, amount and equipment location; additional financials depend on program | Ascentium's equipment-finance application and FAQ, F1–F2 |
| Producer raises corporate or venture debt | Robot company | Company finances, existing debt, investors/management, product and repayment prospects | Stifel identifies venture risk, investor/management strength, IP and valuation among considerations, F6 |
| Integrator finances build/installation | Integrator/project business | Financial position plus quote, contracts, deployment capability, engineering and acceptance evidence | First Business Bank's working-capital package and Cenotian's described technical diligence, F3/F5 |
| RaaS operator finances a fleet | OEM/operator or financing vehicle | Both operator and end-customer risk; customer contracts, asset costs, operating history, cash collection and support/recovery | Spotlight, Stifel and SVB HaaS materials, F4/F6–F7 |
| Existing fleet is refinanced or equipment/payment rights are sold | Owner of fleet/payment rights | Assets and existing obligations, remaining payment schedule, acceptance, assignability, performance and recovery route | Spotlight offering and historical Serve/Farnam documentation, F4/F8 |

**Interpretation:** A warehouse customer's strong credit may support an ordinary equipment lease without detailed autonomous-task telemetry. A startup financing cancellable, usage-based subscriptions may need substantially more evidence about contracts and operating economics. A purchase order, signed service contract, accepted installation and collected invoice are different pieces of evidence.

### 2. The practical information package

**How to read this table:** “Published request” means a named provider explicitly lists information. “Assessed” means it describes reviewing the subject but does not publish a mandatory file list. “Suggested” is our preparation guidance. It is not a claim that every lender requires every row.

| Information bundle | What to assemble | Who normally supplies it | Why it matters / evidence status |
| --- | --- | --- | --- |
| **Business and ownership** | Legal name/address, company age/type, authorized signer, owners/guarantors and applicable identifiers | Borrower and owners; some checks come from databases | Identifies obligor/signing authority. Published application fields; guarantees are program-dependent, F1–F2 |
| **Historical and current finances** | Income statement, balance sheet, current interim accounts; tax returns/bank statements where requested | Borrower finance/accounting team | Ability to repay and liquidity. Published detailed working-capital checklist; required periods vary, F3 |
| **Forecast and funding request** | Amount, intended use, timing, monthly financial projections and expected repayment source | CFO/controller/project finance lead | Connects funding need to cash generation. Projections appear in F3; deployment-specific cash model is suggested preparation |
| **Existing debt and collateral** | Current financing arrangements, equipment leases, lender/borrowing-base records and pledged assets | Borrower finance team; lender/title searches supplement | Establishes what is already financed or encumbered. Published in F3/F4; detailed lien review depends on structure |
| **Equipment and costs** | Supplier quote/invoice, make/model, price, asset location; separately identify hardware/BOM, engineering, software, installation and service | OEM, distributor and integrator | Defines the purchase and eligible cost. Application details in F1–F2; quote/cost evidence described in F5/F7–F8 |
| **Customer contract and payments** | Representative and then transaction-specific contracts; term, fixed minimum, billing schedule, cancellation/termination terms and service obligations | OEM/operator legal/finance; end customer confirms relevant terms | Establishes who pays and under what conditions. Explicit starting material in F4; contract quality assessed in F6 |
| **Build and acceptance** | Project stage, installation status, customer acceptance and applicable factory/site test records | Integrator/OEM project lead and customer's authorized acceptance owner | Determines whether completion/funding conditions are satisfied. Acceptance is a funding boundary in F4; tests/site evidence are described in F5 |
| **Operating history** | Existing deployment history and availability of supporting telemetry | OEM/operator operations team | Assessed/requested in F4/F5. Specific task-success and intervention measures below are suggestions, not universal required fields |
| **Service and continuity** | Maintenance/support commitments, service records, warranty, spare-parts access and a plan for usable software if the OEM fails | OEM/service provider; contracts establish rights | Recovery and continuing operation. F4 screens software continuity/redeployment; F5 describes service records |
| **Insurance and asset protection** | Required coverage evidence, asset identification and location/inspection information under the agreement | Borrower, insurer/broker and asset custodian | Historical Serve contract explicitly creates insurance and inspection obligations, F8; exact policies/amounts are deal-specific |
| **Receivables/inventory reporting** | Aged unpaid invoices, payables, inventory composition/location and eligible collateral certificate | Borrower finance/supply-chain team | Supports working-capital borrowing capacity. Published request in F3 and recurring ABL reporting in F9 |
| **Provenance and reconciliation** | Source system/document, period, definition, responsible person and explanation of discrepancies | Borrower finance and operations jointly | Suggested preparation; makes financial and operating evidence reviewable. Cenotian describes provenance handling; Hardfin illustrates asset/billing linkage, F5/F10 |

The number of financial years, bank-statement months, guarantees and reporting intervals should be obtained from the actual program. They cannot be inferred from the word “robotics.”

### 3. What named providers actually publish

**Ascentium: an equipment-credit application.** Its FAQ lists supplier information, legal business name/address, signer, owner/guarantor, estimated financed amount and equipment location. Credit assessment also uses business age, references and credit databases. The application authorizes credit checks; a short form does not imply the lender has no other credit information. Personal guarantees are described for closely held companies, not as a universal obligation across every financing structure. [FAQ](https://ascentiumcapital.com/resources/faqs), [application](https://myascentium.com/Applications/HouseSales.pdf), F1–F2.

**U.S. Bank: a concrete short-application counterexample.** Its equipment page lists tax ID, annual sales, establishment date and equipment description/price to get started, and advertises application-only financing up to $250,000 for existing bank customers. This is a named program with eligibility/credit conditions, not an automatic approval for any robot purchase. [Equipment finance](https://www.usbank.com/business-banking/banking-products/business-lending/business-loans/equipment-financing.html), F11.

**First Business Bank: a much deeper working-capital package.** Its published pre-proposal list asks for comparable interim accounts, the last three monthly statements, prior four fiscal year-end statements, monthly projections, receivables/payables ageing, inventory composition/locations, current borrowing-base certificate, business/product information, shareholders/management biographies, principal shareholder financial statements and applicable appraisals. That is this bank's described ABL package, not a rule that a young robot company must possess four years of history to obtain any financing. [Checklist](https://firstbusiness.bank/business-banking-services/specialty-finance-services/asset-based-lending/parameters/), F3.

**Spotlight: a robot-fleet starting package and staged disclosure.** It asks initially for representative contracts, deployment summary, payment schedule, product information, operating history, telemetry availability and current financing. It requests detailed customer identity and financials as the transaction progresses. Its contact form collects basic company/role and deployment/funding-need information and directs confidential materials to a later secure process. Its published scope is accepted deployments with durable fixed payments, rather than pilots or unrestricted usage-only contracts. [Provider FAQ](https://spotlightcapital.com/), F4.

**Cenotian: technical deployment diligence.** It describes using safety conformity, acceptance results, contracts, quote line items, deployment capability, financials, registry extracts, site evidence, service records and deal outcomes. Examples include robot/tool compatibility, control-stack interoperability and commissioning history. These are claimed underwriting inputs, not a published list of mandatory uploads or independent proof that its technical model predicts losses. [Technology description](https://cenotian.com/technology), F5.

**Stifel/SVB: contracts connected to hardware cost.** Stifel describes assessing customers, contract duration/cancellation, service history, company/investor risk and residual potential. SVB describes financing BOM associated with committed customer contracts. The key evidentiary connection is customer obligation to eligible build/deployed cost. Neither inspected source publishes a universal robot telemetry schema. [Stifel](https://bankwithstifel.com/insights/deep-tech-debt-hardware-as-a-service/), [SVB brochure](https://www.svb.com/contentassets/8e9e10975056472bb9b40dfb009aebf3/svb_haas_lending.pdf), F6–F7.

**Serve/Farnam: information actually required by an executed robot lease.** The historical master agreement requires installation acceptance certificates (§2), insurance policies/certificates before installation (§13), latest audited and current financial statements (§21), and inspection access (§20). Equipment schedules identify individual robots and costs. The agreement also requires written loss information within ten days (§12). It does not specify a fixed monthly financial-reporting or telemetry cadence in those provisions. [Master agreement](https://www.sec.gov/Archives/edgar/data/1832483/000121390023063662/ea180762ex10-14_patriciaacq.htm), F8.

### 4. What changes from application to funded operation?

This is a synthesis of the provider examples, not a universal closing checklist.

| Stage | Information for that decision | Decision supported |
| --- | --- | --- |
| **Initial fit / indicative terms** | Company, financing amount/model, product/deployment stage; representative contracts and summary economics if relevant | Is the transaction in scope, and what would full diligence require? F1/F4 |
| **Underwriting / program approval** | Detailed borrower/customer credit, contract rights, costs, operating/service history and collateral/recovery evidence appropriate to structure | Approve borrower/program, determine eligible transactions and negotiate terms. F3–F6 |
| **Each funding request** | Evidence of the agreed eligible transaction: relevant contract/order, cost/invoice, identified assets and any required installation/acceptance | Has this particular draw met the conditions? Stifel/SVB timing and Spotlight acceptance boundary differ; use the actual agreement. F4/F6–F8 |
| **After funding** | Required financial/collateral certificates, location/condition and insurance updates; operating/payment reporting where contracted | Verify continuing compliance and eligible borrowing capacity. First Financial's ABL example requires certificates at least monthly; it is not a rule for every robot lease. F8–F9 |
| **Exceptions / return / recovery** | Evidence of relevant damage, relocation, loss, disputes or changes in support; equipment condition and return documentation as required | Protect assets, manage eligibility or recover equipment. Specific notices, permissions and deadlines are contractual. F4/F8 |

For a lender, a **borrowing base** is the calculation of how much eligible collateral supports borrowing, under agreed advance rates and exclusions. It is different from a slide showing the fleet's total retail price. First Financial also describes periodic collateral examinations. [ABL explanation](https://www.bankatfirst.com/business/lending-financing/specialty-lending/asset-based-lending.html), F9.

### 5. What robot data would be useful—and what has not been shown to be mandatory?

The public evidence establishes interest in operating history and telemetry availability. It does **not** establish a universal requirement for continuous raw camera video, full training datasets, model weights, a particular fleet API, a specific success rate, or a standard number of operating hours. F4–F7.

For a lender evaluating performance-dependent receipts, we would prepare the following **suggested summaries**, with definitions and measurement periods:

| Suggested measure | Connection to financing | Interpretation to preserve |
| --- | --- | --- |
| Contracted minimum versus actual billed usage/output | Revenue floor and utilization exposure | Contracted minimum, invoiced revenue and collected cash are separate |
| Successful billable tasks / eligible tasks attempted | Reliability of revenue-producing work | Count retries, exclusions and failures consistently; define the task and environment |
| Available, used and billable hours | Demand/utilization versus mechanical availability | A powered-on robot may have no customer work |
| Intervention time, field visits and parts cost | Cost of delivering the payment-generating service | Human assistance and recurring support consume cash even when the task completes |
| Credits, disputes, cancellations and unpaid invoice ageing | Whether contract value becomes collections | Customer disputes may reduce realizable receipts even with acceptable machine uptime |
| Asset swaps, software/support entitlements and location | Which financed asset serves which contract and can be recovered | Replacement robots and transferred customer assignments need traceable histories |
| Returned-unit recovery cost and realized resale/redeployment proceeds | Actual loss severity and residual evidence | List price or an unsupported appraisal is different from net recovered cash |

These are our proposed analytical fields; their usefulness must be tested with the target lender. The prior report's [risk analysis](2026-12-18-robotics-financing-value-chain.md#7-what-makes-physical-ai-difficult-to-finance) explains the financial decisions they could inform.

### 6. A practical data-room and reporting structure

The following is a **proposed preparation structure**, not an industry standard or a request to place sensitive borrower information in this research repository:

```text
company/       entity, ownership, signer, management and company overview
financials/    historical/interim statements, projections, debt and collateral
contracts/     customer obligations, payment schedules and relevant rights
assets/        quotes, costs, serial IDs, locations and ownership/financing
deployment/    milestones, installation, acceptance and site evidence
operations/    defined performance summaries, service cost and support plans
protection/    required insurance and continuity/recovery arrangements
reporting/     certificates, invoice/collection reconciliation and exceptions
```

For repeat fleet funding, the proposed core record is:

```text
asset_id → customer_contract_id → deployment/acceptance evidence
         → payment obligation → invoice(s) → collected cash
         → existing financing, service status and exceptions
```

Use separate asset, contract, invoice and receipt records: one contract can cover many robots, an invoice can bundle hardware/service and an asset can be swapped. This is a design recommendation, informed by the asset/billing issues in [Hardfin's Fox Robotics case](https://www.hardfin.com/customer-stories/fox-robotics), F10.

For a reporting prototype, suggested fields include the reporting date and currency, asset and contract IDs, customer and site IDs, eligible cost, acceptance date/reference, fixed payment/term, invoice and cash amounts, overdue status, financing allocation, service status and evidence references. A lender-approved eligibility calculation should be separate from raw source facts. No particular advance rate or automated credit decision is assumed.

## Evidence

All sources checked **2026-12-18**. Provider/application requirements are limited to the stated program; due-diligence descriptions are distinguished from mandatory checklists. Historical executed documents demonstrate contractual obligations in that deal, not current standard terms. Suggested packages, fields and product implications above are explicitly our synthesis.

| ID / claim | Source | Source / checked date | Evidence type / limitations |
| --- | --- | --- | --- |
| F1 — Equipment-credit application fields and external credit information | [Ascentium FAQ](https://ascentiumcapital.com/resources/faqs) | Undated current page / 2026-12-18 | Provider's explicit field list and assessment factors. Not a universal robotics checklist; program/credit review applies |
| F2 — Actual application and credit authorization | [Ascentium application PDF](https://myascentium.com/Applications/HouseSales.pdf) | Form date not established / 2026-12-18 | Blank public application, not a completed borrower file. Identification/signature fields and authorizations; no guarantee all transactions use identical forms |
| F3 — Working-capital/ABL pre-proposal information | [First Business Bank parameters](https://firstbusiness.bank/business-banking-services/specialty-finance-services/asset-based-lending/parameters/) | Undated current page / 2026-12-18 | Explicit bank list. General ABL, not robot-specific; historical periods and appraisals are provider/context-dependent |
| F4 — Robot-fleet initial review, later disclosure and acceptance boundary | [Spotlight Capital FAQ/contact form](https://spotlightcapital.com/) | Undated current page / 2026-12-18 | Published offer/intake process. No evidence of universal telemetry access, committed financing or completed portfolio performance |
| F5 — Technical/financial/site evidence in deployment underwriting | [Cenotian technology](https://cenotian.com/technology) | Undated current page / 2026-12-18 | Provider-described inputs/capabilities; not a mandatory upload checklist or independent model validation |
| F6 — HaaS lender considerations, contracts and BOM-linked draw example | [Stifel HaaS debt](https://bankwithstifel.com/insights/deep-tech-debt-hardware-as-a-service/) | 2024-09-12 / 2026-12-18 | Bank practitioner explanation; anonymized example, not full application or definitive agreement |
| F7 — BOM financing tied to committed contracts/deployed robots | [SVB HaaS brochure](https://www.svb.com/contentassets/8e9e10975056472bb9b40dfb009aebf3/svb_haas_lending.pdf) | ©2024; historical statistics as of 2023-12-31 / 2026-12-18 | Bank brochure, read through indexed text; direct open previously failed. Not current eligibility approval or a full data checklist |
| F8 — Asset, insurance and inspection duties under an actual robot equipment lease | [Serve/Farnam master lease](https://www.sec.gov/Archives/edgar/data/1832483/000121390023063662/ea180762ex10-14_patriciaacq.htm), [serialized equipment schedule](https://www.sec.gov/Archives/edgar/data/1832483/000121390024018566/ea0200355ex10-16_serverobot.htm) | Agreement 2022-06-06; schedule 2022-12-03 / 2026-12-18 | Historical executed documents. Subsequently modified/settled; not a new lender product or general rule |
| F9 — Recurring borrowing-base certification and examination | [First Financial Bank ABL](https://www.bankatfirst.com/business/lending-financing/specialty-lending/asset-based-lending.html) | Undated current page / 2026-12-18 | Provider states certificates no less than monthly and third-party examinations. Applies to its ABL discussion, not all robot finance |
| F10 — Operational asset events connected to billing | [Hardfin / Fox Robotics](https://www.hardfin.com/customer-stories/fox-robotics) | Undated / 2026-12-18 | Vendor case about deployment, swaps and financial operations; not proof a lender requires this software/schema |
| F11 — Named application-only equipment program and starting information | [U.S. Bank equipment financing](https://www.usbank.com/business-banking/banking-products/business-lending/business-loans/equipment-financing.html) | Undated current page / 2026-12-18 | Provider page: up to $250,000 application-only for existing customers, subject to credit/eligibility. Not every robotics financing route |

## Implications

**The potential product is evidence assembly and reconciliation for a specific financing decision.** Ordinary financial documents already come from accounting/banking systems. The proposed robotics-specific work is connecting eligible assets, accepted deployment, contractual receipts, ongoing service and collected cash in a form a capital provider accepts.

Before building, obtain one actual lender checklist, one approval/eligibility document and a redacted example of a delayed funding request. Identify the missing item, who owns it, how often it changes and which decision it affects. Then test a manual evidence package against the existing process.

**Proposed validation, not run:** Continue only if a financier agrees that the package changes a real draw/approval/monitoring task and an OEM, integrator or financier agrees to pay for it. If ordinary customer credit and a vendor invoice suffice, a specialized robot-data layer may add little value. Cenotian, Spotlight's own diligence and Hardfin are existing alternatives to compare.

## Open questions

- Which information is required versus optional for the specific robot class, borrower and amount?
- What is the actual funding trigger: order, manufacturing milestone, shipment, customer acceptance or first payment?
- Are structured operating reports required under the agreement, or does the lender only want access if a problem occurs?
- How much history is sufficient, and what substitutes are accepted for a young OEM? Public sources do not establish a common standard.
- Can the relevant contract, asset, invoice and collection records be joined reliably, with authorized disclosure, across the customer, integrator and OEM?
- Which events require fresh approval or reporting: swaps, relocation, cancellations, performance credits, software/support changes or new financing?
- Does better evidence increase eligible funding/reduce losses, or merely reduce administrative effort? Who owns the budget for that improvement?
