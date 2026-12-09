# Open Source Frontiers — Whitepaper Series

> **LF Decentralized Trust · Stage 0 Research Candidate Series**  
> *Release Candidate Edition: `v0.8.0-rc.1` · Master Architecture Whitepapers & PDF Documents*

---

## Executive Overview

The **Open Source Frontiers (OSF) Whitepaper Series** establishes the theoretical, legal, economic, and operational foundations for open-source software sustainability in decentralized ecosystems.

## Series position

The v1.1 PDFs of dOSPO and OMF (December 4, 2026) say each paper is meant to be read alongside the other two: the dOSPO covers who decides, the OMF how resources go out, and the ORF how they come back. The ORF is the third installment. The return path is part of the loop. Each framework can still be used alone.

## Which text controls

- **ORF.** The current edition is the author's v1.1 PDF, [`orf-v1.1.pdf`](./orf-v1.1.pdf) (December 4, 2026). The v1.0 PDF it replaces is no longer in the tree; it is in git history. The PDF controls. The errata-applied markdown manuscript, [`orf-whitepaper-v1.1-errata-applied.md`](./orf-whitepaper-v1.1-errata-applied.md), and the errata record [`ORF_ERRATA.md`](./ORF_ERRATA.md) were written against the v1.0 PDF. On 9 December 2026 the errata were checked against v1.1 and the PDF was corrected; `ORF_ERRATA.md` now records each entry's status and the few items still open. The manuscript is kept for history and no longer controls. The CI workflow `whitepaper-pdf.yml` still builds a PDF from the manuscript and uploads it as an artifact. It is not committed.
- **dOSPO.** The v1.1 PDF, [`dospo-whitepaper-v1.1.pdf`](./dospo-whitepaper-v1.1.pdf) (December 4, 2026), is the paper. The v1.0 PDF it replaces is in git history. [`DOSPO_WHITEPAPER.md`](./DOSPO_WHITEPAPER.md) is a pointer. There is no v1.1 manuscript in this tree.
- **OMF.** The v1.1 PDF, [`open-maintenance-framework-omf-v1.1.pdf`](./open-maintenance-framework-omf-v1.1.pdf) (December 4, 2026), is the paper. The v1.0 PDF it replaces is in git history. [`OMF_WHITEPAPER.md`](./OMF_WHITEPAPER.md) is a pointer. [`OMF_ERRATA.md`](./OMF_ERRATA.md) was written against v1.0; all of its entries are in the v1.1 PDF as of 9 December 2026. There is no v1.1 OMF manuscript in this tree.

The three v1.1 PDFs in this tree were exported on 9 December 2026 from the author's Google Docs after the fixes listed in the errata files, with the tables of contents regenerated. They were rendered from the Docs' .docx export, so line breaks can differ slightly from a direct Google Docs PDF export.

No hard gate is marked passed. Specifications under `orf/` remain Stage 0.

The figure below is the series, not a claim that every box has a v1.1 markdown edition:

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
- **ORF v1.1 PDF (current)**: [`orf-v1.1.pdf`](./orf-v1.1.pdf). Errata-applied markdown manuscript: [`orf-whitepaper-v1.1-errata-applied.md`](./orf-whitepaper-v1.1-errata-applied.md). Errata record: [`ORF_ERRATA.md`](./ORF_ERRATA.md). The v1.0 PDF is in git history.

---

## Primary Specifications Directory

- **dOSPO Specification**: [`../dospo/START_HERE.md`](../dospo/START_HERE.md)
- **OMF Portfolio Specification**: [`../omf/PROGRAM_PORTFOLIO.md`](../omf/PROGRAM_PORTFOLIO.md)
- **ORF Instrument Catalog**: [`../orf/INSTRUMENT_CATALOG.md`](../orf/INSTRUMENT_CATALOG.md)
- **Primary-Source Evidence Register**: [`../docs/EVIDENCE_REGISTER.md`](../docs/EVIDENCE_REGISTER.md)
- **Prior Art & Ecosystem Analysis**: [`../docs/PRIOR_ART_AND_COMPETITIVE_ANALYSIS.md`](../docs/PRIOR_ART_AND_COMPETITIVE_ANALYSIS.md)
