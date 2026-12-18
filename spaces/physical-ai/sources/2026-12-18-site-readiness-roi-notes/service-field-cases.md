# Service and field robotics: site readiness and ROI evidence

Researched 2026-12-18. Scope: primary company/customer sources, with a clearly attributed retrospective counterexample. These are examples of how readiness and value are established, not a representative statistical sample. Quantities below are historical observations or company claims as identified; none should be treated as current prices or guaranteed payback. Source-derived summaries are intentionally short.

## 1. Commercial cleaning: Tennant + Brain Corp → facilities operator → building users

### Readiness/deployment workflow

[Tennant's 2025 robotic cleaning implementation guide](https://www.tennantco.com/content/dam/tennant/tennantco/products/Innovations/amr/robotics-implementation-guide-en-noam.pdf), especially PDF pp.6–7, describes identifying labor gaps and cleaning windows; selecting machines against floor area, aisle width, floor type, charging/maintenance access and shift needs; onsite demonstrations, route programming and training through sales/distributor partners; and continuing usage reviews, route refinements and training with customer success. Brain Ops tools provide cleaning results.

This is evidence of an incumbent OEM embedding readiness and ROI work in its equipment distribution and customer-success process, rather than requiring a separate readiness software purchase.

### Concrete customer

[Tennant Denver Public Schools case study](https://www.tennantco.com/content/dam/resources/case-studies/dps-casestudy-en-noam.pdf), ©2025, results through March 2025: 23 robotic scrubbers (20 T380AMR, three X4 ROVR) average approximately 90 autonomous minutes and 21,000 square feet per unit daily; the vendor calls that nearly 35 labor hours/day. Initial deployment was 14 units in late 2021, followed by six in 2022 and three in 2024. Nontechnical route management, serviceability and proof-of-work metrics influenced selection. The customer describes staff redeployment and maintaining operating costs. **Evidence class:** OEM case with named customer quotations. **Missing:** purchase cost, residual robot-tending time, audited cash savings and net financial ROI.

### Value verification implication — analysis

Measure verified square footage cleaned to the required quality in the available window, then subtract water handling, debris preparation, route interventions and maintenance time from the manual baseline. Count redeployed capacity separately from a reduction in payroll. A robot's runtime is a proxy for work, not sufficient evidence of saved labor or cleanliness.

## 2. Hospital logistics: Diligent Robotics → hospital implementation/IT/nursing teams → clinical staff and patients

### Commercial model and promises

[Diligent's Moxi FAQ](https://www.diligentrobots.com/faq) says the robots are supplied as RaaS, implementations take weeks, and existing secure doors/elevators can be used without costly building alterations. It describes locked compartments and automatic docking. This is the vendor's general capability description, not proof that every hospital needs no adaptation.

### Customer success and readiness ownership

[ChristianaCare's own 2022 annual report](https://christianacare.org/content/dam/ccorg/us/en/about-us/we-serve-together/about-us-pdf-we-serve-together-2022.pdf#page=13), printed pp.22–23, table “Moxi Benefits Apr–Nov 2022,” reports **9,321 deliveries, 4,914 active caregiver hours saved and 48 tasks/day on average**. **Evidence class:** customer-reported operational outcomes, not independently audited cash ROI. The PDF open endpoint failed in the browser research tool, but web search indexed the table in full.

[American Nurses Foundation ChristianaCare pilot logic model](https://anaprodsite2.nursingworld.org/globalassets/foundation/rni/logic-models/christianacare-logic-model.pdf) specifies input from 100+ nurses on delegable tasks, feedback from 400+ nurses across 11 units, and partnerships involving Cerner EHR, Vocera and nurse-call technology. Proposed measures include task completion, request-to-completion time, usability, acceptability, nursing satisfaction and cost outcomes. **This is a pilot design, not a results paper.**

[ASHP's November 14, 2023 report](https://news.ashp.org/news/ashp-news/2023/11/14/robots-speed-delivery-of-meds-in-hospitals) quotes Christiana Hospital's inpatient pharmacy director: three robots had made roughly 7,000 pharmacy deliveries; staff request a robot through an iPad, authenticate with a badge, load medications and collect at a designated unit location. The target is within 30 minutes. The workflow focuses on non-tubeable, non-stat medications. This matters: the service-level requirement defines which tasks fit.

### Counterexample: adoption and elevator integration can reverse the case

[Washington State Nurses Association, March 13, 2026](https://www.wsna.org/news/2026/saying-goodbye-to-moxi-the-ai-powered-robot), reports that MultiCare stopped using Moxi in 2025 after less than two years, and relays members' complaints that elevator escorts prevented meaningful time savings. **Evidence class:** direct worker/union account; it is a stakeholder's account, not an independent performance audit.

[Proof News, June 9, 2026](https://www.proofnews.org/moxi/), identifies discontinuation at Good Samaritan in July 2024 and Tacoma General in August 2025. Nurses describe navigation, elevator and charging-access problems. The article includes Diligent CEO Andrea Thomaz's response that MultiCare helped refine elevator integration and other deployment issues, and MultiCare's statement that the pilot generated lessons about needed adjustments. It also cites an August 2025 management email saying utilization was limited. **Interpretation:** this is evidence that site/workflow acceptance must be tested; it does not establish that all Moxi deployments fail.

### Value verification implication — analysis

The hospital's nursing, pharmacy, facilities, security and IT teams jointly define readiness. Measure clinician time actually displaced, loading/unloading time, escort interventions, failed deliveries and delivery deadline compliance. Separate bedside-care capacity from cash savings, and separate clinical urgency from transport convenience. A RaaS contract transfers asset financing; it does not automatically transfer workflow or adoption risk.

## 3. Restaurant service: manufacturer → local deployment partner → restaurant staff → diner

[Pudu's El Portón case study](https://www.pudurobotics.com/en/case-studies/el-porton-restaurant-service-robotics-success) describes ToDo Robotics assessing operations and deploying one KettyBot and two BellaBots in May 2023. Over 24 months the BellaBots reportedly performed **69,535 trips, served 47,462 tables and logged 1,805 hours**. The owner's **over-25% ROI estimate was explicitly made without formal tracking**; the source supplies no investment denominator or reproducible calculation. **Evidence class:** manufacturer-hosted customer/partner story and telemetry, with an informal ROI claim. The search index exposes more of the article than the tool's rendered HTML.

For a more demanding readiness example, [Pudu's Food Bayana case, October 10, 2024](https://www.pudurobotics.com/uk/about/news/6705f7643d9093004330df68), describes 30 FlashBots, 20 charging stations and **nine dedicated elevators**. Implementation ran May–July 2024. Dedicated paths, custom trays, additional cameras, elevator logic and scheduling were needed. Staff still load trays and move orders into warming cabinets; the case acknowledges delays when manual retrieval is slow. It reports operational improvements without disclosed project cost or numeric net ROI. This directly rebuts a universal assumption that service robots need no building or process changes.

### Value verification implication — analysis

The robot often automates carrying rather than cooking, order taking, guest care or plate handling. Readiness therefore includes aisle paths during peak traffic, kitchen dispatch, receiving responsibilities, charging, queueing and table mapping. Measure food-ready-to-table time and total shift labor per cover. More trips or social-media novelty alone do not prove more contribution margin.

## 4. Industrial inspection: Boston Dynamics → DroneDeploy/integration team → Woodside asset operators

[Boston Dynamics' Woodside Pluto LNG case](https://bostondynamics.com/case-studies/woodside-energy-integrates-spot-for-enhanced-safety-at-lng-facility/) describes Spot capturing visual/thermal inspection data, with DroneDeploy linking it to Woodside's FUSE digital twin. A custom gas-safety payload electrically isolates the battery when gas is detected. Before deployment, finding equipment and completing a visual inspection could take **up to 90 minutes**; the robot enables advance image review and preparation. The case gives **no matched post-deployment inspection time, project cost or net ROI**. **Evidence class:** manufacturer-hosted named customer story. Do not present “90 minutes” as time saved on every inspection, or imply that stock Spot is universally certified for hazardous sites.

[Boston Dynamics Integration Services](https://bostondynamics.com/customer-success/integration-services/) explicitly offers facility evaluation, tailored installations, pre-/post-deployment work, onsite competency and change management. This is an example of the producer retaining deployment and adoption services.

### Value verification implication — analysis

Useful data must identify an asset and feed a maintenance decision. Verify required images/readings, visibility, repeatability, route coverage and alert-to-work-order action. Value can include reduced exposure and earlier fault detection, but “avoided breakdown” savings need a defensible baseline and attribution rather than assigning the full value of a hypothetical shutdown to the robot.

## 5. Construction layout: Dusty Robotics → general contractor/VDC + trade models → installers → project owner

[DPR's customer-authored case, November 2, 2021, updated August 23, 2022](https://www.dpr.com/media/blog/dpr-and-dusty-robotics-collaborate-to-set-up-success-for-craft?collectionId=191965), says pilot deployments with a robot and operator were **five times faster at layout than a typical two-person crew**. It describes schedule savings and prefabrication fit, not project-wide financial ROI. The robot depends on virtual design/construction inputs and skilled operators; the economic unit is a coordinated layout workflow, not an unattended machine.

[Dusty's current DPR data-center story](https://www.dustyrobotics.com/customers/dpr-construction) explains the operational handoff: each trade provides layout from a coordinated model; DPR combines files in Dusty Portal, prints, and returns the floor; trades check prints against their digital layout before installation. It also describes scheduling layout before heavier crews/equipment mobilize. The page reports a very large campus's overall productivity metrics; **do not attribute that entire project's speed to Dusty** because prefab and broader coordination contribute.

### Value verification implication — analysis

Readiness is model coordination, survey/control quality, drawing revision ownership, clear floor access, crew training and a usable printing window. Measure accepted layout output, reprint/rework rate, operator hours and downstream installation impact. A faster isolated layout task cannot automatically be monetized as an equally large project schedule reduction.

## 6. Agriculture: Carbon Robotics → grower/support team → trained tractor operators → farm output

[Western Growers' March 2024 case study](https://wga.s3.us-west-1.amazonaws.com/cit/2024/cit_case-study_carbon-robotics.pdf), pp.4–10, analyzes grower-provided 2022–23 costs. Braga Fresh's manual baseline was **$900/acre**; laser plus residual hand work cost **$550/acre**, including five-year depreciation: **39% savings**, or **$822,500/year** at 2,350 acres/machine. Implement purchase: **$1.2 million**. It retained operators, tractor, fuel, OTA/service, transport and hand labor. Readiness required planting/irrigation changes, firm soil and a 7–10-day post-germination window; crop-model adjustment was necessary. Triangle's all-crop savings were 40%, but direct-seeded romaine cost **$88.73/acre more** than manual weeding in that comparison. A custom transport trailer addressed fragmented fields. **Evidence class:** grower-association case using customer data, not an independent randomized trial or guaranteed payback. These are historical implement economics, not current G2 quotes. Accounting savings including depreciation are not identical to cash payback.

### Value verification implication — analysis

Independent review note: Triangle's $88.73/acre higher romaine cost included thinning as well as weeding; the source attributes the difference to thinning. This is not a like-for-like comparison of weeding alone.

Measure cost per acre by crop and weed pressure, timely acres completed per season, crop damage, residual hand work, and service recovery during narrow agronomic windows. Match machine utilization to the actual season and field logistics. An average across crops can hide an uneconomic crop/task combination.

## Cross-sector synthesis — analysis

Readiness work is commonly embedded in an OEM's applications/implementation/customer-success teams, integrator or dealer services, and a customer's operations/IT/facilities staff. A separate software category does not own the entire process. The concrete seams are requirements capture, documented environmental constraints, workflow integration, operator adoption, acceptance evidence and ongoing value realization.

The same metric problem recurs: hours of autonomous operation, deliveries, steps avoided and square feet covered are useful operating measures but do not independently establish financial ROI. Financial verification needs a local baseline, fully loaded implementation and support costs, task exceptions, realized labor disposition and evidence that output quality/service levels are maintained.
