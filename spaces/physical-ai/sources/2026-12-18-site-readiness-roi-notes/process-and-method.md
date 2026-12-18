# Site readiness and ROI: process, counterevidence and method

- **Checked:** 2026-12-18.
- **Destination:** `spaces/physical-ai/reports/2026-12-18-site-readiness-and-roi.md`.
- **Scope interpretation:** The user's “side readiness” is interpreted as **site readiness**, including producer and customer deployment readiness. This is an explicit working assumption, not a confirmed correction.
- **Method:** Parallel public-web research of supplier documentation, customer publications, industry sources and financial filings. Primary sources preferred. Company case studies demonstrate reported outcomes, not independent causal estimates. Missing prices, baseline methods, intervention labor and financial returns remain missing. Historic cases are dated; planned installations are not counted as completed installations.
- **Repository:** Follow `CLAUDE.md`, `FRAMEWORK.md` and `templates/report.md`. Preserve earlier reports and unrelated financing research. Link the new report in both README indexes. No portfolio decisions or idea approvals are made.

## Sources read by the report author

| Source | Supported observation | Source date and limits |
| --- | --- | --- |
| [MiR: Your AMR Journey](https://mobile-industrial-robots.com/your-amr-journey) | OEM journey includes pilot, deployment, scaling and an ROI calculator. | Undated; checked 2026-12-18. A calculator is a planning tool, not observed financial ROI. |
| [OTTO Fleet Manager](https://ottomotors.com/fleet-manager/) | Vendor offers deployment simulation, operational dashboards and fleet configuration reuse. | Undated; checked 2026-12-18. Capability claims, not independently verified commissioning savings. |
| [ProLogLab](https://prologlab.com/) | Buyer-side AGV/AMR advisory offers requirements, supplier comparison, simulation, readiness checklist and acceptance/handover plans. | Undated; checked 2026-12-18. Self-described service scope; no market share or independence audit established. Do not use homepage's anonymous financial case as verified realized savings. |
| [Rigorous: Automation Readiness Self Assessment](https://www.rigorous.co/automation-readiness-self-assessment) | Integrator offers self-guided opportunity/readiness/ROI assessment for manufacturers. | Undated; checked 2026-12-18. Lead-generation/assessment offer, not validation of its predictive accuracy. |
| [OSHA Technical Manual: Industrial Robot Systems and Industrial Robot System Safety](https://www.osha.gov/otm/section-4-safety-hazards/chapter-4) | Application-level assessment covers design, integration, operation and maintenance, with employer/worker participation and training. | Undated live manual; checked 2026-12-18. Manual includes older standards references. Use for process principles, not a declaration of the latest standard edition or site-specific legal compliance. |
| [Kroger FY2025 annual filing: fulfillment network charges, note 19](https://www.sec.gov/Archives/edgar/data/56873/000110465926037723/R28.htm) | Three sites closed in January 2026; Charlotte canceled; facilities missed operational/financial expectations. Company recognized $2,497m impairment and related charges including ~$350m Ocado termination payment. | Fiscal year ended 2026-01-31, filed 2026; checked 2026-12-18. Filing table uses millions. Charges include real estate, equipment, leases and other liabilities; not solely robot hardware, and not proof of robot malfunction. |
| [Ocado FY2025 annual report](https://data.fca.org.uk/artefacts/NSM/DirectUpload/NI-000140192/NI-000140192.pdf) | Describes underutilized sites and ongoing work on remaining network. | Published 2026; checked 2026-12-18 through indexed passages. Supplier account corroborates closure/utilization issue, not a customer ROI calculation. |

## Illustrative arithmetic checked with Python

All inputs below are invented analytical assumptions, not a vendor quote, market average or forecast. One robot productive hour is assumed to equal one baseline worker-hour of accepted work. This conversion must be measured for a real task.

| Input / output | Base | Downside |
| --- | ---: | ---: |
| Fully deployed upfront investment | $150,000 | $150,000 |
| Scheduled hours/year | 4,000 | 4,000 |
| Eligible task share | 75% | 55% |
| Availability during eligible demand | 85% | 75% |
| Autonomous completion share | 95% | 90% |
| Quality acceptance share | 98% | 97% |
| Accepted equivalent baseline hours | 2,374.05 | 1,440.45 |
| Loaded baseline labor/hour | $35 | $35 |
| Share of equivalent hours converted to cash saving | 60% | 35% |
| Cash labor saving/year | $49,855.05 | $17,645.5125 |
| Additional quality saving/year | $5,000 | $2,000 |
| Software/service/year | $12,000 | $12,000 |
| Incremental human operating/recovery labor/year | $9,000 | $9,000 |
| Maintenance/consumables/year | $4,000 | $4,000 |
| Annual steady-state net cash benefit | $29,855.05 | -$5,354.4875 |
| Simple payback | 5.0243 years | None at assumed steady state |

`equivalent_hours = scheduled_hours * eligible_share * availability * autonomous_completion * quality_acceptance`

`annual_net = equivalent_hours * labor_rate * cash_realization + quality_saving - software_service - incremental_human_labor - maintenance_consumables`

Naive full-hours labor calculation: `$150,000 / (4,000 * $35) = 1.0714 years`. Base simple payback excludes ramp, taxes, financing, discounting and residual value. Productive hours are attributed to autonomous accepted work; routine loading/recovery labor remains a separate incremental expense. No incremental throughput margin is assumed, avoiding double counting the same work as both labor saving and extra sales.
