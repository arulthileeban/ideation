# IoT + smart homes — primitives and architecture

- **Space:** iot-smart-homes
- **Date:** 2026-12-15
- **Type:** technical deep dive
- **Status:** draft; desk research, no implementation or customer validation
- **Companion:** [Competitive landscape](2026-12-15-competitive-landscape.md)
- **Scope:** Connected devices, homes, buildings and equipment operations; embodied robotics is in [Physical AI](../../../spaces/physical-ai/). Founder constraints remain unknown.

## Summary

- **A useful IoT product closes an operational loop:** trustworthy measurement → usable state → authorized decision → completed action → verified result. Connectivity and a fluent explanation are intermediate capabilities.
- The primitives span the entire device lifecycle, from manufacturing identity and installation through updates, ownership changes and retirement. The initial domain report covered only a subset; this report makes the dependencies explicit.
- **Network access, application semantics and service authority are different assets.** Thread, Matter, MQTT, building protocols and a manufacturer's service API solve different parts of the stack. A standard does not guarantee a target device exposes the required data. [P01–P10]
- Build on existing firmware, messaging and fleet capabilities where they fit. nRF Cloud, AWS, Azure and edge tooling already cover substantial infrastructure; ServiceMax and OvrC extend into diagnosis and installer work. [P11–P17]
- **Recommended design investigation:** one equipment family's support evidence and service workflow, with measured data completeness and resolution cost. This is conditional on finding a gap beyond existing products, not a claim that generic diagnosis is unserved.

## Question

What are the reusable technical and operational building blocks of IoT and smart homes, how do they fit together, where do they fail, and which could support a defensible startup?

## Findings

### 1. Reference architecture and state model

The diagram is our reference design, not an assertion that every vendor implements these layers.

~~~mermaid
flowchart LR
  A[Physical condition] --> B[Sensor and firmware]
  B --> C[Radio or wired link]
  C --> D[Gateway and local rules]
  D --> E[Ingestion and identity]
  E --> F[Observed state and history]
  F --> G[Rules or AI interpretation]
  H[Manuals and asset entitlement] --> G
  G --> I[Policy and human approval]
  I --> J[Command or work order]
  J --> K[Actuator or technician]
  K --> A
  K --> L[Result verification]
  L --> F
  M[Provisioning updates ownership retirement] -.-> B
  M -.-> E
~~~

Keep **observed**, **inferred**, **commanded** and **verified** state distinct. For example, an old valve position reading is observed historical evidence; “the valve probably closed” is an inference; “close valve” is a command; a fresh position reading plus the relevant flow check is a proposed verification. The exact evidence needed depends on the asset. A broker acknowledgment is not that evidence. These are engineering design requirements to test, not measured performance claims.

Recommended event fields include device and tenant identifiers, sensor/source identity, source and receipt times, units, firmware/schema version, quality flags, sequence or deduplication ID, authorization context and retention scope. Store inference version/confidence separately from the source. Link a proposed action to its precondition, expiry, idempotency key, approver, execution receipt and outcome. Without this separation, a polished incident narrative can hide stale data, an unexecuted command or the wrong property.

### 2. Primitive inventory

The acceptance metrics and failure tests below are **proposed engineering evaluations**. Sources establish example capabilities and protocol roles, not universal maturity or target thresholds.

| Primitive and function | Input → output / interface | Control or data owner to identify | Acceptance measure and characteristic failure | Build, buy and recurring cost implication |
| --- | --- | --- | --- | --- |
| **I01 — Physical sensing and actuation** | Temperature, pressure, occupancy, current or contact → calibrated readings; command → physical change | Equipment owner, installer and sensor/actuator OEM | Compare against a reference; measure coverage, missing events and false alarms. Test misplacement, drift, dead batteries and a stuck actuator. Moen documents installation-dependent behavior and inability to locate the exact leak. [P18] | Buy qualified hardware initially. Calibration, battery visits, installation and replacements belong in cost of delivery. Novel sensors only help if the present evidence is insufficient. |
| **I02 — Embedded runtime and drivers** | Electrical signals and interrupts → sampled events and deterministic device behavior | Firmware owner and hardware supplier | Deadline misses, memory/power use, watchdog resets and error recovery under representative workload | Zephyr and MCUboot provide implementation building blocks. Their existence does not supply tested drivers or a finished product. Maintain firmware and dependencies. [P11] |
| **I03 — Identity and provisioning** | Manufactured identity, credentials and enrollment approval → authenticated device/account binding | Manufacturer, fleet administrator and customer | Successful first enrollment; wrong-tenant binding, cloned credentials, expired certificates and revoked-device rejection | NIST's baseline distinguishes identification, configuration, data protection, interface access, updating and state awareness. Managed provisioning can be bought, but customer/account ownership remains product work. [P12, P14] |
| **I04 — Radio and network connectivity** | Local packets → reachable endpoints via mesh, LAN or carrier | Resident/IT owner, gateway operator, carrier | On-time delivery and recovery across actual placement, outages and roaming. Advertised range is insufficient. | Choose by power, payload, latency, coverage and install constraints. Connectivity plans and gateway support recur. [P01, P03–P06] |
| **I05 — Device/application semantics** | Protocol attributes or registers → typed device capabilities, state and commands | OEM or standards implementation; controller administrator | Can the required device/controller/firmware combination express the workflow? Test optional attributes, units and version mismatch. | Matter, BACnet, KNX, Modbus and OPC UA have different scopes. Use an existing bridge when possible; verify the mapping. [P02, P07–P10] |
| **I06 — Gateway and local execution** | Local events/rules → local action, buffering and normalized upstream events | Site administrator and gateway supplier | Behavior during WAN failure, reboot, clock changes and full storage; order preservation after reconnection | Home Assistant and Azure IoT Operations illustrate local/edge options. Gateway hardware, OS updates and recovery support are recurring obligations. [P13, P15] |
| **I07 — Transport and ingestion** | Authenticated messages → accepted, routed and retained events | Device-cloud operator and account owner | Loss, duplicates, burst/backlog handling and authorization across tenants; measure message age as well as throughput | MQTT is lightweight publish/subscribe transport. Payload semantics and business completion remain application responsibilities. [P07] |
| **I08 — Registry, semantic context and digital state** | Identity, typed points/relationships, observations and desired configuration → queryable asset context | Equipment OEM and customer system of record | Correct asset/site/user joins; stale state and conflicting writers; distinguish a missing device from a quiet device | AWS/Azure supply registry substrates; Project Haystack and Brick supply existing semantic models. Correct point/asset mapping remains implementation work. [P14–P15, P26] |
| **I09 — History and stream processing** | Timestamped telemetry → windows, trends, anomaly candidates and alarm state | Fleet operator; business/customer data permissions | Ordering, unit consistency, late arrivals, replayability and explainable alarm transitions | Buy storage/stream services or use a suitable self-managed stack. Sampling, retention, egress and investigator access drive cost; do not retain everything without a use case. [P14–P15] |
| **I10 — Firmware/model distribution** | Signed release, compatible target cohort and rollout policy → versioned installed software | Manufacturer or delegated fleet owner | Installation success and recovery, not download success; test interruption, incompatible version and failed health checks | MCUboot, Golioth and nRF Cloud cover parts of this. Rollout verification, rollback eligibility and the support window need explicit ownership. [P11, P16–P17] |
| **I11 — Fleet health and diagnostics** | Crash traces, logs, firmware and health metrics → grouped incidents and affected cohort | Firmware/support team; permitted customer scope | Diagnostic data coverage, time to establish cause and correct cohort identification | nRF Cloud already offers observability and read-only MCP access. Instrumentation and transport must exist before an agent can use them. [P16] |
| **I12 — Edge inference** | Audio, vibration, image or sensor window → event/classification/score | Model owner and deployment operator; recording permissions | On-target latency, memory/energy, false positives/negatives, drift and version rollback | Edge Impulse offers development/deployment tooling. Run on the chosen hardware and compare with simple thresholds before assuming a larger model helps. [P19] |
| **I13 — AI context and reasoning** | Ticket + evidence + manuals + entitlement → sourced hypothesis or proposed next step | Service process owner and authorized data users | Correct evidence retrieval, explicit unknowns, abstention and materially correct diagnosis on held-out cases | ServiceMax already advertises manuals, asset history, troubleshooting and linked answers. Generic retrieval plus a chat box is not an established differentiation. [P20] |
| **I14 — Policy and execution adapter** | Proposed action + permissions/preconditions → approved command or rejected request | Resident, operator, OEM or utility, depending on action | Reject stale/unauthorized actions; preserve manual override; avoid duplicate physical action | Start with advisory output and existing controllers. Home Assistant distinguishes exposed device control from read-only automation/configuration tools. Interface presence is not permission for every user/action. [P13] |
| **I15 — Commissioning and handover** | Install design, identifiers, credentials and functional tests → accepted configuration and responsible owner | Installer, building operator and resident/customer | First-time completion; reproducible test evidence; successful transfer/revocation and recovery | Matter 1.6 adds NFC commissioning and Joint Fabric; OvrC already covers customer handoff and site resources. Product opportunity requires a specific remaining failure. [P02, P21] |
| **I16 — Response, maintenance and closeout** | Alert + entitlement + asset history → triage, appointment, completed repair and evidence | Support director, property maintenance team or service contractor | Acknowledgment and response times; repeat visit/incident; distinguish a closed work-order record from physical repair verified by the relevant evidence | Existing service/property systems may already own these records. Integrate into that workflow; dispatch labor and no-show/escalation costs can dominate software. [P20–P22] |
| **I17 — Energy coordination** | Device constraints, program permission and dispatch request → scheduled/delivered flexibility and settlement evidence | Customer, installer, aggregator and utility | Enrolled vs connected vs available vs dispatched vs delivered vs paid assets | EnergyHub offers cross-DER orchestration and program services. Do not infer dispatch rights or settlement access from a device integration. [P23] |
| **I18 — Ambient care interpretation** | Permissioned in-home sensing → reviewed event/insight and care response | Care agency, resident/guardian and responsible care team | Actionable-event precision, missed events, response completion and staff burden under agreed scope | Sensi's terms distinguish information/analytics from diagnosis and allocate care decisions to the customer. Procurement and response workflow need separate study. [P24] |

A primitive can be technically mature and commercially unattractive for a newcomer. For example, reliable message routing may be essential but difficult to sell separately when included in a buyer's existing device platform. Conversely, an apparently simple owner-transfer process can be expensive if it requires visits or leaves the wrong party with access. Those are hypotheses to investigate, not claims about measured market pain.

### Readiness, commoditization and possible value capture

These are **our assessments of inspected implementation options**, not scores for field reliability or proof of whitespace. “Established component” means concrete existing implementations are documented; “integration-constrained” means the product outcome depends on the target site/data/stack; “workflow unvalidated” means customer benefit and buying behavior remain unknown. A primitive can have more than one classification.

| Primitive IDs | Readiness / build-buy assessment | Where a newcomer might earn value — hypothesis, not demonstrated gap |
| --- | --- | --- |
| I01 | Established sensors/actuators; task/site performance integration-constrained | Installation, calibration or a genuinely missing measurement; budget for physical service |
| I02–I03 | Established runtime/boot/provisioning components; product configuration remains engineering work | Hardware-specific integration and lifecycle support; generic runtime is a weak default differentiation |
| I04 | Established network families; actual coverage/power/recovery site-constrained | Repeatable deployment/diagnostic service, conditional on an unresolved measured failure |
| I05/I08 | Established protocols and semantic tools; mappings/identity joins integration-constrained | Validated equipment/point models, maintained adapters and permissioned relationships |
| I06–I07/I09 | Established local/cloud plumbing; deployment and cost constrained | A measured workflow improvement using existing infrastructure, rather than another generic ingestion layer |
| I10–I11 | Existing rollout/observability products; substantial direct competition | A product-specific release or service handoff existing tools do not complete |
| I12 | Established model-development tools; target model accuracy/power field-unvalidated | Representative labeled data and verified task outcome, if simpler detection is inadequate |
| I13–I14 | Existing AI and control interfaces; decision quality/authorization field-unvalidated | Source-grounded workflow, policy and action verification; no assumed generic-agent gap |
| I15–I16 | Existing installer/service systems; incremental buyer value unvalidated | A documented callback/response failure beyond the incumbent workflow |
| I17–I18 | Existing vertical orchestration/care providers; task performance and buying path unvalidated | Authorized program/care workflow with an accountable operator and measurable retained benefit |

The closest sources are mapped in the primitive table and the companion competition report. No category is deemed unattractive solely because components exist; existing components change the baseline a new product must beat.

### 3. Protocol choices: do not collapse layers

| Family | What the inspected source establishes | Product consequence / test |
| --- | --- | --- |
| **Thread** | IPv6 low-power mesh networking; 1.4 adds credential sharing and diagnostics. [P01] | A border router/network path does not define a thermostat command. Inspect credentials, topology and implemented versions on the target devices. |
| **Matter** | Cross-ecosystem application capabilities; 1.6 specifically adds NFC commissioning and Joint Fabric. [P02] | Do not equate specification release with controller support, certification or an installed feature. Test the exact endpoint and permissions. |
| **Zigbee and Z-Wave** | Silicon Labs documents Zigbee's distinct addressing and gateway relationship to IP; Z-Wave is a low-power sub-GHz family. [P03] | Existing installed devices require compatible radios/controllers or bridges. Matter does not automatically make every legacy device's full features available. |
| **Wi-Fi/Ethernet** | Wi-Fi is among the home connectivity options in the manufacturer comparison; wired Ethernet is an available gateway/LAN option. [P03, P13] | Evaluate site access, configuration, power and upstream dependency. These are deployment choices, not a device model or service workflow. |
| **Bluetooth LE** | Bluetooth SIG describes low-power operation and multiple topologies. [P04] | Useful capabilities vary by implementation. A phone commissioning path is different from a persistent managed fleet network. |
| **LTE-M/NB-IoT** | GSMA identifies licensed-spectrum LPWA technologies and operator-specific deployments/features. [P05] | Check the target geography, carrier, roaming and firmware. A SIM plan does not by itself prove indoor availability or update economics. |
| **LoRaWAN** | Alliance describes low-power wide-area architecture for battery-operated devices. [P06] | Validate payload/update/downlink requirements and network ownership. It is not interchangeable with high-bandwidth streaming or an immediate-control requirement. |
| **MQTT** | Messaging transport with publish/subscribe topology. [P07] | Define schema, entity identity, expiry, duplication and application acknowledgment. “Delivered to subscriber” does not prove a repair or physical change. |
| **BACnet / KNX** | Standards for building/home control and interoperability. [P08–P09] | Building workflows need their existing points, addressing, configuration and installer tooling considered; a consumer smart-home integration is not sufficient evidence of support. |
| **Modbus / OPC UA** | Modbus provides application-layer client/server messaging; OPC UA includes information modeling and service architecture. [P10] | Register data may need asset-specific interpretation; modeled data still requires authorized access and correct implementation. MQTT can carry industrial information without defining that information by itself. [P07, P10] |

This is a design comparison, not a performance ranking. We did not benchmark radios, certify interoperability or estimate protocol market share. Bluetooth, Thread and LoRaWAN documentation cannot determine which has the lowest delivered cost at a customer's site; that requires a measured site trial.

### 4. Lifecycle is part of the architecture

Recommended lifecycle acceptance checks:

1. **Manufacture and enroll:** Bind identity to the correct hardware and product. Record who can issue, rotate and revoke credentials. Test a failed/duplicate registration and wrong-account claim.
2. **Install and accept:** Map physical location to asset identity and functional role. Preserve network/controller/firmware versions and verify the installed behavior before handover.
3. **Operate and recover:** Agree the stale-state window, offline behavior, alarms and response owner. Test WAN loss, power loss, clock drift and reconnection rather than only normal conditions.
4. **Update and rollback/recover:** Establish signed-release responsibility, compatible cohorts, staged health gates and a recovery path. Rollback may be constrained by version/security policy; do not assume arbitrary downgrades.
5. **Transfer ownership or tenancy:** Separate equipment ownership, occupancy, installer administration and service authorization. Test that the outgoing party loses access and the incoming party obtains the right history/control scope.
6. **Export and retire:** Export permitted identifiers, configuration and needed service records; revoke credentials and permissions; remove physical hardware when necessary; establish retention and deletion responsibilities.

These checks extend the NIST baseline and inspected device-management capabilities into a proposed operational acceptance plan. They are not a compliance certification. [P11–P12, P14–P17] Lifecycle changes also affect dependencies: AWS retired Fleet Hub's UI while preserving underlying resources; Microsoft now publishes IoT Central migration dates. Treat the exact product boundary and migration work as procurement inputs, rather than saying an entire cloud's IoT platform has disappeared. [P25]

### 5. Worked support incident: an intentionally narrow loop

**Illustrative case, not an observed customer:** A connected refrigeration logger reports repeated high-temperature alerts after a firmware update. The support team must decide whether the unit is faulty, installed incorrectly, disconnected, or reporting a real physical problem.

| Stage | Required evidence or action | Failure exposed / proposed measurement |
| --- | --- | --- |
| Identify | Join ticket, serial number, site, equipment model, entitlement and customer permission | Wrong-device/tenant join; fraction of tickets with complete identity |
| Establish freshness | Read source times, clock quality, upload backlog and last contact | Old buffered readings mistaken for current temperature; evidence age distribution |
| Compare versions | Firmware/configuration history and similar-device cohort | Correlation confused with cause; reproduce or explicitly retain uncertainty |
| Ground the explanation | Applicable service manual, fault guidance and relevant incident history | Wrong-model instructions; blinded reviewer checks source applicability |
| Propose a next step | Evidence-backed question, permitted diagnostic or escalation; no invented fresh readings | Unsupported diagnosis; materially correct/abstaining packet share |
| Execute through owner | Support engineer approves; existing authorized control or service process acts | The product cannot bypass permissions or create unsupported device access |
| Verify and learn | Fresh relevant measurement or technician result; recorded resolution and repeat incidence | A closed ticket mistaken for a fixed asset; recurrence and time-to-resolution |

The potential product is the evidence-to-service handoff, not every box in the architecture. It must beat the current process **including** available platform AI, manuals and service systems. If most tickets lack usable telemetry, first solve instrumentation/access or choose a different segment. If existing tools already generate an adequate packet, a new standalone application may not be justified.

### 6. Build/buy and unit-cost evaluation

**Recommended initial architecture:** Use the buyer's identity/device-cloud and ticket system, read data through authorized APIs, normalize only the fields needed for one equipment family, retain source provenance and produce a reviewed packet. Avoid replacing a proven ingestion, OTA or service system simply to own more infrastructure.

| Entry architecture | Access/control and delivery tradeoff | Proposed gate before committing |
| --- | --- | --- |
| **Read-only integration** into existing device/service systems | Avoids installing new hardware/firmware, but depends on existing telemetry, API scopes, stable identifiers and export rights. Historical data may be incomplete; the product cannot guarantee new sensing or actuation. | Sample representative incidents; quantify usable evidence, adapter upkeep and incremental value against the current tools. |
| **Add a firmware SDK** to the OEM's product | Can expose missing diagnostics under OEM control, but requires firmware engineering, release/QA, rollout coverage and long-term version support. It is not equivalent to a quick cloud connector. | OEM accepts ownership of the release; measure integration hours, resource/power overhead and instrumented-fleet coverage. |
| **Insert a gateway** at customer sites | Can bridge local devices and preserve some execution/buffering locally, but creates installation, credential, update, hardware-replacement and site-support obligations. | A site pilot proves required access and outage recovery; full per-site service cost fits the price and a responsible owner exists. |

Treat **adapter maintenance as an acceptance gate**: asset identifiers, manual revisions, entitlement/warranty mapping, firmware/schema changes and API changes must preserve correct joins. Maintain versioned mapping tests and record repair hours per connector/customer. If maintaining context grows roughly one-for-one with every deployment, the business may be a custom integration service rather than repeatable software. That can still be useful, but it changes the model.

Assess each dependency against six questions: can we export the necessary data; can access be scoped per customer; are identifiers stable; can we test with recorded cases; does pricing fit the message/retention profile; and who supports a failure? “Open protocol,” “source available,” “local execution” and “open source” are separate claims. For example, current ThingsBoard licensing is version-sensitive, as the [competitive report](2026-12-15-competitive-landscape.md) documents.

Illustrative cost identity, not a measured budget:

**Cost per resolved incident = allocated telemetry/connectivity + storage/retrieval/inference + integration amortization + human review + remote support + expected field-service/replacement cost.**

Add acquisition, channel fees and product maintenance at the company level. Measure cost per completed outcome and paid renewal; token cost or device count alone can hide a labor-heavy service. A hypothetical $2 of model cost is irrelevant if an unbudgeted $150 visit follows every tenth case. The numbers are a teaching example, not market prices.

## Evidence

All sources checked **2026-12-15**. Sources below support the factual product/standard descriptions; acceptance metrics, architecture and economics examples are our synthesis. No hardware test or customer outcome study was conducted.

| ID / claim supported | Source | Source date / evidence limit |
| --- | --- | --- |
| P01 — Thread network role, 1.4 credential sharing and diagnostics | [Thread 1.4 white paper](https://www.threadgroup.org/Portals/0/Documents/Thread_1.4_Features_White_Paper_September_2024.pdf), [Thread resources](https://www.threadgroup.org/resources) | September 2024 / living FAQ; standard description, not rollout evidence |
| P02 — Matter 1.6 NFC and Joint Fabric | [CSA release](https://csa-iot.org/newsroom/matter-1-6-enables-more-intuitive-setup-multi-ecosystem-experiences-and-context-driven-control/) | 2026-06-17; no claim this is the latest maintenance revision or universal support |
| P03 — Zigbee/Thread/IP relationship and home network choices | [Silicon Labs comparison](https://www.silabs.com/applications/smart-home/smart-home-protocols-comparison), [Thread/IP explanation](https://www.silabs.com/wireless/thread/thread-networking-protocol-is-the-future-of-ip-based-iot), [Z-Wave](https://www.silabs.com/wireless/z-wave) | Undated manufacturer documentation; no independent comparative site test |
| P04 — Bluetooth LE role/topologies | [Bluetooth SIG overview](https://www.bluetooth.com/learn-about-bluetooth/tech-overview/) | Undated; technology overview, not fleet reliability |
| P05 — Cellular LPWA and operator variation | [GSMA deployment guide](https://www.gsma.com/solutions-and-impact/technologies/internet-of-things/wp-content/uploads/2026/02/Mobile-IoT-Deployment-Guide-digital-1.pdf) | February 2026; source describes deployments/features, not every site's coverage |
| P06 — LoRaWAN low-power wide-area architecture | [LoRa Alliance developer overview](https://lora-alliance.org/lorawan-for-developers/) | Undated; no application-specific latency or capacity guarantee |
| P07 — MQTT messaging role | [MQTT overview](https://mqtt.org/), [OPC Foundation MQTT explanation](https://www.youtube.com/watch?v=QrddT-s4W88) | Undated / 2025-10-02; transport/semantics distinction, no product benchmark |
| P08 — BACnet building control role | [BACnet Committee overview](https://bacnet.org/about-/) | Undated; standard overview, not integration audit |
| P09 — KNX home/building scope | [KNX overview](https://www.knx.org/explore-knx/what-is-knx), [specification scope](https://support.knx.org/hc/en-us/articles/360000040999-KNX-Specifications) | Undated; certification/licensing and implementation need separate examination |
| P10 — Industrial application messaging and modeling | [Modbus specifications](https://www.modbus.org/modbus-specifications), [OPC UA overview](https://opcfoundation.org/about/opc-technologies/opc-ua/) | Undated public documentation; full implementation behavior not tested |
| P11 — Embedded runtime/update building blocks | [Zephyr overview](https://www.zephyrproject.org/wp-content/uploads/2025/06/Zephyr-Overview-20250626.pdf), [MCUboot documentation](https://docs.mcuboot.com/) | 2025-06-26 / living v2.4.0 documentation; components, not a finished secure product |
| P12 — Device cybersecurity capability categories | [NISTIR 8259A](https://nvlpubs.nist.gov/nistpubs/ir/2020/NIST.IR.8259A.pdf) | 2020-05-29; baseline technical guidance, not a compliance finding |
| P13 — Local automation and bounded LLM tools | [Home Assistant](https://www.home-assistant.io/), [LLM integration](https://www.home-assistant.io/integrations/llm), [LLM API](https://contributors.home-assistant.io/core/internals/llm-api/) | Living docs; selected tool scopes, not every integration's offline operation |
| P14 — Cloud registry/indexing/provisioning substrates | [AWS fleet indexing](https://docs.aws.amazon.com/en_en/iot/latest/developerguide/iot-indexing.html), [Microsoft IoT overview](https://learn.microsoft.com/en-us/azure/iot/) | Living docs; services require integration, permissions and cost modeling |
| P15 — Edge MQTT, asset schemas and data flows | [Azure IoT Operations overview](https://learn.microsoft.com/en-us/azure/iot-operations/process-data/overview-data-processor) | Living docs; Kubernetes/Arc deployment, no independent operational ROI |
| P16 — Observability, update and read-only MCP capabilities | [nRF Cloud announcement](https://nrfcloud.nordicsemi.com/blog/memfault-is-now-nrf-cloud/) | 2026-12-09; vendor capabilities, not comparative diagnosis performance |
| P17 — OTA deployment functionality | [Golioth OTA](https://docs.golioth.io/device-management/ota/) | Living docs; no application-specific rollout success measured |
| P18 — Water device limitations/installation conditions | [Moen Flo FAQ](https://flo.moen.com/pages/flo-smart-water-monitor-support) | Living support; manufacturer description, not loss-reduction study |
| P19 — Edge model development/deployment | [Edge Impulse product](https://www.edgeimpulse.com/product) | Undated vendor product page; no on-target benchmark |
| P20 — Service knowledge, troubleshooting and actions | [ServiceMax AI](https://www.ptc.com/en/products/servicemax/ai-service) | Living product page; vendor feature claims, no independent cost savings |
| P21 — Installer site context and customer handoff | [OvrC Customer Locations](https://help.snapone.com/ovrc-ug/Content/OvrC-specific%20Topics/Customer%20Locations.htm) | Living guide; some capabilities depend on Pro devices/subscriptions |
| P22 — Leak-triggered alerts and maintenance workflow | [SmartRent sensor workflow](https://smartrent.com/hardware/sensors/), [maintenance product](https://smartrent.com/products/maintenance/) | Undated official product pages; work-order integration is not proof of completed repair or measured effectiveness |
| P23 — Existing DER orchestration/program services | [EnergyHub platform](https://www.energyhub.com/edge-derms-platform/platform-overview) | Undated; vendor capability descriptions, permissions/economics unverified |
| P24 — Care sensing, analytics and customer decisions | [Sensi terms](https://www.sensi.ai/terms-and-conditions/), [privacy](https://www.sensi.ai/privacy/) | Living terms / privacy amended 2026-12-01; contract descriptions, no clinical efficacy conclusion |
| P25 — Exact lifecycle boundaries of cloud changes | [AWS Fleet Hub retirement](https://aws.amazon.com/blogs/iot/announcing-end-of-life-for-aws-iot-device-management-fleet-hub-effective-october-18th-2025/), [Azure IoT Central evolution](https://learn.microsoft.com/en-us/azure/iot-central/core/iot-central-evolution) | AWS announcement 2024-10-17, effective 2025-10-18; Microsoft guidance 2026-09-23, existing apps through 2029-09-20; not whole-platform shutdowns |

| P26 — Existing semantic models for IoT/building assets | [Project Haystack](https://project-haystack.org/), [Brick](https://brickschema.org/) | Undated project documentation; model/tool availability, no adoption or savings claim |

## Implications

The primitive map weakens a generic “AI over devices” thesis. Existing systems cover many individual boxes, while installing sensors, defining permissions and completing service remain real delivery dependencies. Whether a paid gap exists between those boxes is a customer-specific question.

For OEM support diagnosis, the first technical gate is evidence completeness: can a representative incident be joined to the correct asset, firmware, manual and service outcome without a new firmware program? The second is incremental value against current platform/service AI. For commissioning, compare with the actual installer stack, including OvrC and protocol-specific tools. For leak and energy workflows, identify who already owns response and dispatch/settlement respectively.

No portfolio status changes follow from this report. The [earlier domain assessment](2026-12-15-domain-evaluation.md) remains a dated baseline; the deeper competition and lifecycle findings should inform the next discovery, not be read as completed validation.

## Open questions

- Which equipment family has enough usable support evidence and a recurring costly workflow to justify integration?
- Which parts of device, resident, technician and incident data can the buyer authorize us to process, retain and export?
- What are the exact implemented controller/protocol/firmware combinations and offline behavior?
- Can an incumbent configuration or service contract solve the same problem more economically?
- What share of incidents require physical repair or an installer, and who pays?
- Where do onboarding, ownership transfer, API change and end-of-support costs appear in the buyer's budget?
