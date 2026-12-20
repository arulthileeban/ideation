# Decisions

Binding record of calls on spaces and ideas. Newest first. A Rejected or Parked option is not reopened unless its **Revisit only if** trigger is met.

## Entry format

```
### D-NNN — <title> (YYYY-MM-DD)
- **Status:** Accepted | Rejected | Parked | Superseded by D-NNN
- **Decision:**
- **Why:**
- **Evidence:** <links to reports>
- **Revisit only if:**
```

## Log

### D-004 — Park the consumer product-safety incident register (2026-12-20)
- **Status:** Parked
- **Decision:** Record the consumer product-safety incident register as found but parked. This is the only survivor of the three-round decision-model hunt. It would score own-site reviews and retailer-forwarded incident notices for US durable-goods brands of about US$50M–1B, and keep a reviewed register against the CPSA §15(b) clocks. Do not add it to POTENTIAL-IDEAS, and do not widen scope for it.
- **Why:**
  - It is text-only, so it sits outside Physical AI as defined in D-003.
  - The red team estimates a US ceiling of US$6M–24M a year, and CPSC plans for about 600 firms filing Section 15(b) reports a year.
  - It is squeezed from both ends: Axion at large brands, and US$49–999-a-month register apps in cosmetics and supplements.
- **Evidence:** [Decision-model hunt](spaces/physical-ai/reports/2026-12-20-decision-hunt.md); [vetting](spaces/physical-ai/reports/2026-12-20-vet-product-safety-incident-gate.md); [red team](spaces/physical-ai/reports/2026-12-20-redteam-product-safety-incident-gate.md)
- **Revisit only if:** a paid back-test passes. The test is five brands in that segment at US$5,000 each, on 12 months of own-site reviews and retailer-forwarded incidents. It passes if all three hold:
  - at least 2 of the 5 pay;
  - counsel at both paying brands approves a dated register;
  - each back-test surfaces at least one item the safety team says it should have reviewed and did not.

### D-003 — Widen Physical AI to AI-interpreted sensing gadgets (2026-12-16)
- **Status:** Accepted
- **Decision:** Physical AI now includes gadgets and retrofits that perceive and interpret the physical world for a consumer or business buyer, even if they never act physically. Connectivity, hubs, commissioning and home/building automation stay with the archived IoT + smart homes space, which remains parked under D-002.
- **Why:** The 2026-12-16 ideation found most promising consumer concepts sense and interpret rather than act; keeping them out would drop the strongest payer-backed openings.
- **Evidence:** [What the gadget scan missed](spaces/physical-ai/reports/2026-12-16-what-the-gadget-scan-missed.md); [Gadgets ahead of their time](spaces/physical-ai/reports/2026-12-16-gadgets-ahead-of-their-time.md)
- **Revisit only if:** sensing concepts crowd out physical-action work, or Krizhan and Arul reopen IoT + smart homes.

### D-002 — Archive five spaces; keep App security and Physical AI active (2026-12-16)
- **Status:** Parked
- **Decision:** Park Dynamic software workflows, Data protection against AI-based cyber attacks, Interfaces for AI, IoT + smart homes and Audio AI; move them to `archive/`. Keep AI-based security for applications and Physical AI active.
- **Why:** Krizhan and Arul want to narrow the search and focus effort on these two spaces.
- **Evidence:** Focus call, not an evidence verdict. Domain evaluations stay in [archive/](archive/) for reference.
- **Revisit only if:** both active spaces are parked or rejected, or Krizhan and Arul decide to widen the search again.

### D-001 — Park the AI-open Android fork for managed frontline devices (2026-12-16)
- **Status:** Parked
- **Decision:** Do not build an AI-open Android fork (custom AOSP build with our agent as the privileged system assistant) for managed frontline devices. Pursue a privileged agent app deployed through MDM with device-maker tools (Zebra MX first, then Samsung Knox), with a certified build that a device maker preloads as the upgrade path.
- **Why:** What only a fork adds is narrow next to what Zebra MX already grants: background automation on a hidden display, an always-on wake word, an IT-locked assistant, a continuous screen feed, and calling other apps' AppFunctions. A fork loses Play Integrity, Android Enterprise, Intune's normal compliance path and the Android Enterprise Recommended badge. It still needs a device maker to sign its images, and it needs an estimated 10–25 engineers.
- **Evidence:** [Frontline Android agents need OEM deals, not a fork](archive/dynamic-software-workflows/reports/2026-12-16-managed-android-fork-vs-agent-app.md); [research notes](archive/dynamic-software-workflows/sources/2026-12-16-managed-android-fork-research-notes/)
- **Revisit only if:** a device maker or customer funds a line without Google services, or pilots show buyers pay for background automation or the wake word while Google keeps its agent allowlists closed in Android 17 or 18.
