# Open Source Frontiers — Whitepaper Series

> **LF Decentralized Trust · Stage 0 Research Candidate Series**  
> *Release Candidate Edition: `v0.8.0-rc.1` · Master Architecture Whitepapers & PDF Documents*

---

## Executive Overview

The **Open Source Frontiers (OSF) Whitepaper Series** establishes the theoretical, legal, economic, and operational foundations for open-source software sustainability in decentralized ecosystems.

## Series position

The three v1.1 PDFs are dated December 4, 2026 (Version 1.1). Each says it is meant to be read alongside the other two: the dOSPO covers who decides, the OMF how resources go out, and the ORF how they come back. The dOSPO is the first paper in the series and the ORF is the third and final installment. Each framework can also be used on its own. The OMF v1.1 Framework Summary says the OMF and the dOSPO together constitute an institutional model for governing and sustaining open source infrastructure, and that the ORF completes it by covering how the treasury that funds OMF programs is replenished. The ORF Author's Note says the three together describe a complete closed loop.

## Which text controls

The three v1.1 PDFs are the papers. Everything else in this directory points at them or was written against v1.0.

- **ORF.** [`orf-v1.1.pdf`](./orf-v1.1.pdf) (66 pp., December 4, 2026) is the paper. The v1.0 PDF it replaces is in git history. The errata-applied markdown manuscript, [`orf-whitepaper-v1.1-errata-applied.md`](./orf-whitepaper-v1.1-errata-applied.md), is superseded by the v1.1 PDF. It is kept as a record of the v1.0-era text. [`ORF_ERRATA.md`](./ORF_ERRATA.md) was written against v1.0; review against v1.1 pending. The CI workflow `whitepaper-pdf.yml` still builds a PDF from the superseded manuscript and uploads it as an artifact. It is not committed.
- **dOSPO.** [`dospo-whitepaper-v1.1.pdf`](./dospo-whitepaper-v1.1.pdf) (26 pp., December 4, 2026) is the paper. The v1.0 PDF it replaces is in git history. [`DOSPO_WHITEPAPER.md`](./DOSPO_WHITEPAPER.md) is a pointer.
- **OMF.** [`open-maintenance-framework-omf-v1.1.pdf`](./open-maintenance-framework-omf-v1.1.pdf) (68 pp., December 4, 2026) is the paper. The v1.0 PDF it replaces is in git history. [`OMF_WHITEPAPER.md`](./OMF_WHITEPAPER.md) is a pointer. [`OMF_ERRATA.md`](./OMF_ERRATA.md) was written against v1.0; review against v1.1 pending.

No hard gate is marked passed. Specifications under `orf/` remain Stage 0.

## What the v1.1 papers say

This section summarizes the PDFs. It does not replace them. Page numbers are the PDFs' own.

**dOSPO v1.1** (Christian Taylor and Terence "Tex" McCutcheon; contributors Diane Mueller, Georg Link, Heather Meeker, Andrew Aitken). *Sustaining Open Source in Web3 Ecosystems.* A dOSPO is a community-mandated coordination layer that separates policy authority from operational execution. Sections: Executive Summary; 1. The Problem: Open Source as Web3 Infrastructure; 2. The Governance Landscape: Four Models and Their Limits; 3. What a dOSPO Is (and Is Not); 4. Why a dOSPO Is Not a Traditional Foundation; 5. Governance Architecture and Enforcement; 6. Security Coordination; 7. Funding and Cost Models; 8. Patterns from Practice: Ecosystem Evidence; 9. Risks, Anti-Patterns, and When Not to Use a dOSPO; 10. Adversarial Review: Critiques and Rebuttals; Conclusion.

**OMF v1.1** (Christian Taylor; ten contributors). *Operational Architecture for Sustaining Open Source in Web3.* Sections: Executive Overview; Framework Summary; The Web3 Maintainer Crisis; The Landscape of Existing Solutions; What the Landscape Is Missing; Introducing the Open Maintenance Framework; Architectural Principles; Institutional Legitimacy; Ecosystem Architecture; Program Architecture; Maintainer Sustainment Mechanisms; Contributor Pathways; Infrastructure Lifecycle Support; Funding Architecture for Web3; Operational Governance; Portfolio Stewardship; Implementation Models; Measuring Ecosystem Health; Risks, Precedents & The Road Ahead; Appendices A–G (Dependency Audit Methodology; OMF Program Operations Specification; Cross-Chain Interoperability and Shared Dependency Standards; Web3 Contributor Pathway Adaptations; Portfolio Allocation Model; Ecosystem Health Dashboard Specification; Risk Mitigation Protocols). Programs: Maintainer Retainers, Code Bounties, Contributor Pathways, Operational Support, Incubation, Resilience Programs. Funding instruments: Delivery-Oriented, Continuity-Oriented, Shared Infrastructure Support. Legitimacy safeguards: Governance Authorization, Operator Replaceability, Maintainer Autonomy, Public Transparency.

**ORF v1.1** (Christian Taylor; contributors Terence "Tex" McCutcheon, Diane Mueller, Georg Link, Hart Montgomery, Heather Meeker, Andrew Aitken, Serkan Holat). *Closing the Loop on Open Source Sustainability in Web3.* Twenty sections: 1 The Problem: One-Way Funding and the Depletion Cycle; 2 The Replenishment Landscape; 3 What the Landscape Is Missing; 4 Introducing the Open Replenishment Framework; 5 Core Economic Principles; 6 Closed-Loop Architecture; 7 The Two-Dimensional Instrument Taxonomy; 8 The Five Revenue Families; 9 Governance and Institutional Separation; 10 The Service Capacity Test; 11 Measuring Replenishment: The Six Ratios; 12 The Eight Hard Gates for Self-Sustainability; 13 Revenue Correlation Classes; 14 Deployment Evidence: The D0–D5 Scale; 15 Feasibility: The Tier 1 Scenario Model; 16 Implementation Roadmap; 17 The Reporting Standard; 18 Failure Modes; 19 Research Status and the Road Ahead; 20 Adversarial Review: Critiques and Rebuttals; Conclusion, Evidence Summary and Bibliography.

- Five revenue families: Structural Network Revenue; Enterprise Earned Revenue; Ecosystem Membership, Certification, and Training; Voluntary and Incentivized Contributions; Capital Income.
- Six ratios: IECR, SPCR, PCR, SCR, RCR, MCR. Six correlation classes. A twelve-field reporting standard.
- Eight hard gates: Measurement, Cash Evidence, Net Coverage, Multi-Class Diversity, Concentration Limit, Stress Runway, Liability Coverage, Independent Audit. No gate compensates for the failure of another.
- D0–D5 deployment evidence scale: Hypothesis, Buyer Validated, Paid Pilot, Renewable, Scaled, Resilient.
- Terms added or defined in the v1.1 glossary include ORF Measurement (the entry level), ORF Operating Cost (indicatively $450K–$1.2M in the first year, reported separately from the cost floor), Austerity Floor, Exit Risk Score, Service Capacity Test and Neutral Legal Entity.
- Tier 1 scenario (Section 15): $3.0M cost floor; defensible commercial pilot net $920,000 a year (IECR 30.7% before ORF's operating cost; between −9% and +16% counting it); full multi-family scenario $3,102,500 net, Portfolio Coverage Ratio 103.4%, and 88.4% net of the $450K low-end ORF operating cost, so Gate 3 fails; stress coverage 1.019 before and 0.77 after the low-end operating cost.
- Real-data checks (Section 15): ENS against the eight gates (2025 operating expenses $17.54M, revenue $18.22M, endowment $113.86M at year-end 2025, fails Gate 4, no published independent audit) and Cardano (about ₳264M of 2025 spending approved; fee share about 0.25% of it; treasury inflow 281.7M ADA against 532.4M ADA paid out over twelve months).

The figure below is the series:

```text
               ┌──────────────────────────────────────────┐
               │    OSF MASTER ARCHITECTURAL WHITEPAPERS   │
               └────────────────────┬─────────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         ▼                          ▼                          ▼
┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
│ dOSPO Whitepaper│        │  OMF Whitepaper │        │  ORF Whitepaper │
│ (Governance)    │        │  (Deployment)   │        │ (Replenishment) │
└─────────────────┘        └─────────────────┘        └─────────────────┘
```

---

## 1. Files

- **dOSPO v1.1 PDF**: [`dospo-whitepaper-v1.1.pdf`](./dospo-whitepaper-v1.1.pdf). Pointer: [`DOSPO_WHITEPAPER.md`](./DOSPO_WHITEPAPER.md).
- **OMF v1.1 PDF**: [`open-maintenance-framework-omf-v1.1.pdf`](./open-maintenance-framework-omf-v1.1.pdf). Pointer: [`OMF_WHITEPAPER.md`](./OMF_WHITEPAPER.md). Errata: [`OMF_ERRATA.md`](./OMF_ERRATA.md).
- **ORF v1.1 PDF**: [`orf-v1.1.pdf`](./orf-v1.1.pdf). Pointer: [`ORF_WHITEPAPER.md`](./ORF_WHITEPAPER.md). Superseded manuscript: [`orf-whitepaper-v1.1-errata-applied.md`](./orf-whitepaper-v1.1-errata-applied.md). Errata, written against v1.0: [`ORF_ERRATA.md`](./ORF_ERRATA.md). The v1.0 PDF is in git history.

---

## Primary Specifications Directory

- **dOSPO Specification**: [`../dospo/START_HERE.md`](../dospo/START_HERE.md)
- **OMF Portfolio Specification**: [`../omf/PROGRAM_PORTFOLIO.md`](../omf/PROGRAM_PORTFOLIO.md)
- **ORF Instrument Catalog**: [`../orf/INSTRUMENT_CATALOG.md`](../orf/INSTRUMENT_CATALOG.md)
- **Primary-Source Evidence Register**: [`../docs/EVIDENCE_REGISTER.md`](../docs/EVIDENCE_REGISTER.md)
- **Prior Art & Ecosystem Analysis**: [`../docs/PRIOR_ART_AND_COMPETITIVE_ANALYSIS.md`](../docs/PRIOR_ART_AND_COMPETITIVE_ANALYSIS.md)
