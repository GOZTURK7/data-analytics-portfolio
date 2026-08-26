# Data & Business Analytics Portfolio — Gökhan Öztürk

HBO-ICT · Business & Data Analytics · Kernfase 2024–2026

This repository contains two end-to-end analytical projects completed as part of the HBO-ICT programme at Hogeschool Rotterdam. Each project covers the full pipeline from business analysis to a working data product.

---

## Projects

### 1. WannaBike — Écobonus Pilot Analysis

> *Does at least 50% of eligible staff commute sustainably?*

A complete BPM → Information Analysis → Dimensional Modeling → Data Warehousing pipeline for WannaBike's 2-year sustainable commuting pilot (Jan 2024 – Dec 2025, Seattle HQ).

| Phase | Key deliverables |
|---|---|
| **BPM** | AS-IS BPMN diagrams · Muda analysis (TIMWOODS) · Ishikawa root-cause diagram · TO-BE improvement proposals |
| **IA** | KPI/PPI definitions · User stories · ERD (5 entities) · UML use case diagram · Dashboard wireframes |
| **DM** | Star schema (2 fact tables, 4 dimensions) · SCD Type 2 for DIM_MEDEWERKER · Full table definitions |
| **DWH** | SSIS ETL pipeline · Staging → Dimensions → Facts · Incremental load · Cross-DB SQL · SSMS verification |

**Tech stack:** SQL Server · SSIS (Visual Studio) · SSMS · Power BI · draw.io

📁 See [`BPM_Gökhan_Öztürk/`](BPM_Gökhan_Öztürk/), [`IA_Gökhan_Öztürk/`](IA_Gökhan_Öztürk/), [`DM/`](DM/), [`DWH/`](DWH/)  
📄 Full portfolio: [`Portfolio/portfolio_WannaBike.md`](Portfolio/portfolio_WannaBike.md)

---

### 2. BMO — Jumbo Bedrijfsanalyse

> *Business environment and organisational analysis of Jumbo Supermarkten.*

An organisation analysis using publicly available sources (annual reports, press releases).

| Component | Content |
|---|---|
| **Primary process** | Value chain mapping based on Jumbo annual report 2025 |
| **Business environment** | DESTEP + Porter's Five Forces |
| **Organisation structure** | Organogram · Management levels · Span of control |
| **Performance** | Balanced Scorecard (generic + Jumbo-specific) |

> *Academic case study. Based on public sources only. No affiliation with Jumbo Supermarkten.*

📁 See [`BMO_gökhan_öztürk/`](BMO_gökhan_öztürk/)

---

## Repository structure

```
.
├── BPM_Gökhan_Öztürk/          # BPM report + BPMN diagrams
│   └── assets/                 # BPMN, Ishikawa PNG exports
├── IA_Gökhan_Öztürk/           # Information Analysis report
│   └── assets/                 # ERD, UML use case, wireframes
├── DM/
│   ├── rapport/                # Dimensional Modeling report (Markdown)
│   └── assets/                 # Star schema, staging diagram (SSMS screenshots)
├── DWH/
│   ├── rapport_dwh.md          # Data Warehousing report
│   └── assets/                 # SSIS Data Flow screenshots (green = success)
├── BMO_gökhan_öztürk/          # Jumbo organisation analysis
│   └── assets/                 # Porter, BSC, organogram
└── Portfolio/
    └── portfolio_WannaBike.md  # Complete integrated portfolio (BPM→DWH)
```

---

## Contact

**Gökhan Öztürk**  
HBO-ICT — Business & Data Analytics  
gokhan.89.ozturk@gmail.com
