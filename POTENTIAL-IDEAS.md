# Potential ideas

Running list of ideas we think have real potential, across all spaces. Add an idea when the team agrees it is worth more work. Newest ideas go at the bottom, and numbers are never reused.

Being on this list is not a portfolio status. Shortlisting, parking and rejecting still go through [DECISIONS.md](DECISIONS.md). When an idea has a concrete buyer and workflow, create its record from the [idea scorecard](templates/idea-scorecard.md) and link it in the index below.

| # | Idea | Space | Added | Idea record |
|---|---|---|---|---|
| 1 | [Loss evidence layer for commercial insurers](#1-loss-evidence-layer-for-commercial-insurers) | [Physical AI](spaces/physical-ai/) | 2026-12-17 | Not yet |

## 1. Loss evidence layer for commercial insurers

- **Added:** 2026-12-17
- **Space:** [Physical AI](spaces/physical-ai/)
- **Pitch:** One system that turns cheap sensors and the cameras a commercial site already has into the loss record insurers and claims firms need. Each module covers one peril:
  - drying logs for water damage;
  - spill-notice logs for slip-and-fall claims;
  - battery-charging guards for fire;
  - walk-in cooler failure warnings for spoilage;
  - dock condition records for freight claims.
- **Buyer (hypothesis):** [B] commercial property and casualty insurers, managing general agents and claims firms, who pay for the system. Insured sites (restorers, grocers, restaurants, shippers) are where it is installed.
- **Why it has potential:**
  - Five of our top 20 produce evidence of a loss for the same kind of payer: Damp Log (#1), Equipment Ears (#2), Slip Log (#3), Dock Witness (#5) and Charge Guard (#19) ([viability and cap ranking](spaces/physical-ai/reports/2026-12-17-viability-and-cap-ranking.md)). As separate gadgets each was estimated at $100M–1B a year (estimate). One buyer paying for several modules could reach a bigger market (opinion, not sized).
  - YC companies Synara and Verdun already sell AI-plus-human monitoring of existing cameras with loss guarantees of $20–25K. That shows the guarantee model sells ([YC scan](spaces/physical-ai/reports/2026-12-17-yc-physical-ai-scan.md), Y70, Y71).
  - In the six YC batches covered, no company sells sensor-based loss evidence to insurers. Ageospatial sells building data for underwriting and Hesper sells claims-investigation software (YC scan, Y82).
  - Detection is becoming a platform feature (OpenVector, OnDeck, Conntour; YC scan, Y20, Y38, Y51), so the value is in the record and the payer, not the model (opinion).
- **Main risks:**
  - Insurer sales cycles are slow, and insurers have treated devices as perks rather than paying for them (ranking report).
  - Each peril already has single-product vendors, for example SeeChange, icetana and Dragonfruit for spills (ranking report, V14).
  - Evidence cuts both ways: a spill log can prove the store knew about the hazard.
  - A first peril is needed to get in; the bundle cannot be the opening offer.
- **Unknowns:**
  - Whether the insurer or the insured site pays.
  - Whether evidence changes claim outcomes or premiums enough to fund the product.
  - Market size (not estimated).
- **Next test (proposed):**
  - Five calls with commercial loss-control or claims managers at insurers and claims firms: which peril's evidence would they pay for, and how do they pay for loss prevention today.
  - A sized deep dive on the payers, what they already buy, and non-YC competitors.
