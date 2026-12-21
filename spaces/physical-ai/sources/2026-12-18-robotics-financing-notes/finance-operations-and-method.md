# Finance operations, consumer endpoint and method

- Checked: **2026-12-18**.
- Purpose: support the [financing value-chain report](../../reports/finance/2026-12-18-robotics-financing-value-chain.md).
- Method: current public-web searches; primary product pages, bank materials, company filings and named financing announcements preferred. Announced facilities are not treated as drawn balances. Commercial offers are not treated as proof of funded volume. Interest rates in old articles are not current quotes. Geography is principally US/Europe; this is a representative map, not a global market-share census.
- Report-writing format follows `CLAUDE.md` and `templates/report.md`; this repository is the established destination for these reports.

## Primary sources

| Claim supported | Source | Source date | Limit |
| --- | --- | --- | --- |
| YC asks for financial businesses serving physical AI | [Winter 2027 Requests for Startups](https://www.ycombinator.com/rfs), Brad Flora, “Wall Street for the Physical Buildout” | Winter 2027 edition, live at check; exact posting date not supplied | Investment thesis, not evidence that robotics financing is absent. Its $500k/year robot example is unspecified; do not use as a revenue assumption. |
| Suppliers, customers, contract manufacturers and lenders can fund different portions of the cash gap | [Hardfin: financing options](https://blog.hardfin.com/financing-options-for-modern-hardware-companies) | 2024-01-31 | Practitioner/vendor framework; not transaction documentation. Distinguishes end-customer equipment leasing from manufacturer corporate/HaaS debt and sale-leaseback. |
| Bank HaaS debt can finance production against contracts | [Stifel: HaaS financing](https://bankwithstifel.com/insights/deep-tech-debt-hardware-as-a-service/) | 2024-09-12 | Bank-authored explanation; robotics case is anonymized. Describes BOM-linked draws, contract cancellation constraints and a blanket lien excluding IP. No named borrower or verifiable current quote. |
| SVB already markets contract-linked HaaS lending | [SVB HaaS lending brochure](https://www.svb.com/contentassets/8e9e10975056472bb9b40dfb009aebf3/svb_haas_lending.pdf) | Copyright 2024; statistics as of 2023-12-31 | Search-indexed PDF text read; direct web open failed. It reports 70 HaaS deals and $557m commitments across HaaS, not a robotics-only portfolio. Keep out of any current robot market-size estimate. |
| Hardfin handles the asset-to-billing connection for a robotics company | [Fox Robotics customer story](https://www.hardfin.com/customer-stories/fox-robotics) and [product FAQ](https://www.hardfin.com/) | Undated | Vendor case study, not independent measurement. Describes deployment-based billing, asset swaps, revenue schedules and embedded lease assessment. Hardfin is finance-operations software; do not label it a robot lender. |
| Insurers already offer data-driven OEM performance risk products | [Munich Re / HSB OEM Risk Solutions](https://www.munichre.com/en/solutions/for-industry-clients/original-equipment-manufacturers.hsb.html) | Undated | Repair warranties and availability guarantees are offered categories. No named robotics facility, accepted underwriting price or universal AI coverage established. |
| Consumer price, deposit and subscription are different propositions | [1X order page](https://www.1x.tech/order) and [preorder terms](https://www.1x.tech/legal) | Order page undated; legal terms updated 2025-10-28 | Page offers NEO ownership at $20,000 or $499/month subscription, with $200 refundable deposit. Terms require further purchase acceptance and terms of sale. This does not demonstrate delivered subscriptions, profitable economics or a named third-party finance provider. |
| Monthly payments do not imply off-balance-sheet accounting | [IFRS Foundation: IFRS 16](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-16-leases/) | Standard effective 2019-01-01; overview undated | Under IFRS 16 most lessee leases over 12 months require asset/liability recognition, subject to exceptions. Specific contract and jurisdiction assessment remains separate. |

## Illustrative calculation

These are invented analytical inputs, not a market quote, company case or forecast: $100,000 fully deployed cost, comprising $70,000 hardware/BOM and $30,000 integration/other startup cost. A lender funds the $70,000 with a 36-month fully amortizing loan, level month-end payments, nominal annual rate divided by 12, no fees or residual balloon. Service and operating cash cost is assumed fixed at $900/month across 300–400 billable hours; realized revenue is $10/hour. Taxes, overhead, reserves, downtime beyond the hours change, collections delays, default and recovery losses are excluded.

`payment = principal * monthly_rate / (1 - (1 + monthly_rate)^(-36))`

| Assumed nominal annual rate | Debt service/month | Contribution at 400 billable hours | Contribution at 300 hours | Cash break-even hours |
| --- | --- | --- | --- | --- |
| 12% | $2,325.00 | $775.00 | -$225.00 | 322.50 |
| 8% | $2,193.55 | $906.45 | -$93.55 | 309.35 |

Arithmetic checked with Python. This is debt-service-adjusted cash contribution, not accounting gross margin or a full lender DSCR. The $30,000 deployment gap needs another funding source. At 12%, a two-month deployment delay while amortization is running adds $4,650 of debt payments before customer receipts, excluding operating cash costs. The calculation illustrates why performance, contract obligations and funding timing can matter more than a four-point change in the interest rate.
