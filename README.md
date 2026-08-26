# Data & Business Analytics Portfolio — Gökhan Öztürk

HBO-ICT · Business & Data Analytics · Kernfase 2024–2026 · Hogeschool Rotterdam

---

## Projecten

### 1. WannaBike — Écobonus Pilotanalyse

> **Onderzoeksvraag:** Reist minimaal 50% van de in aanmerking komende medewerkers duurzaam naar WannaBike?

Volledig analytisch traject voor de écobonus-pilot van WannaBike (jan. 2024 – dec. 2025, hoofdvestiging Seattle).

![Pipeline](DM/assets/pipeline_wannabike.png)

| Fase | Inhoud | Deliverables |
|---|---|---|
| **BPM** | AS-IS procesanalyse via Lean | BPMN-schema's · Muda-analyse · Ishikawa-diagram · TO-BE verbetervoorstellen |
| **IA** | Informatiebehoeften in kaart gebracht | KPI's & PPI's · User stories · ERD · UML use cases · Wireframes |
| **DM** | Sterschema op basis van Kimball | 2 feittabellen · 4 dimensies · SCD Type 2 voor DIM_MEDEWERKER · Tabeldefinities |
| **DWH** | Volledig werkende ETL-pipeline | SSIS packages · Staging → DIM → FEIT · Incrementeel laden · Cross-DB SQL |
| **BI** | Power BI dashboard voor het management | KPI 1: deelnamepercentage · KPI 2: groeitrend · PPI 1: 3-dagenregel naleving |

**Tech stack:**

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-0078D4?style=flat&logo=microsoft&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat&logo=visualstudio&logoColor=white)

**Power BI dashboard — interactieve demo:**

![Power BI dashboard demo](DWH/assets/powerbi_demo.gif)

> *GIF toont: slicer Medewerkerstype wisselen · KPI card update · Trend pagina*

📁 Bekijk per fase: [BPM](BPM_Gökhan_Öztürk/) · [IA](IA_Gökhan_Öztürk/) · [DM](DM/) · [DWH](DWH/)  
📄 Volledig portfolio (BPM t/m DWH): [`Portfolio/portfolio_WannaBike.md`](Portfolio/portfolio_WannaBike.md)

---

### 2. BMO — Bedrijfsanalyse Jumbo

> **Centrale vraag:** Hoe is Jumbo als organisatie ingericht en hoe presteert het in zijn bedrijfsomgeving?

Organisatieanalyse op basis van uitsluitend openbaar beschikbare bronnen (jaarverslagen, persberichten).

| Component | Inhoud |
|---|---|
| **Primair proces** | Waardeketen op basis van Jumbo jaarverslag 2025 |
| **Bedrijfsomgeving** | DESTEP-analyse · Porter's Five Forces |
| **Organisatiestructuur** | Organogram · Managementniveaus · Span of control |
| **Prestatiemeting** | Balanced Scorecard (generiek + Jumbo-specifiek) |

> *Academische casestudy in opdracht van Hogeschool Rotterdam. Gebaseerd op openbare bronnen. Geen banden met Jumbo Supermarkten.*

📁 Bekijk: [BMO — Jumbo analyse](BMO_gökhan_öztürk/)

---

## Contactgegevens

**Gökhan Öztürk**  
HBO-ICT — Business & Data Analytics  
gokhan.89.ozturk@gmail.com
