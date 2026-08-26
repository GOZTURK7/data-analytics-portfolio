# DWH — Data Warehousing

**Project:** WannaBike écobonus pilot · **Auteur:** Gökhan Öztürk

---

## Inhoud

Volledig werkende ETL-pipeline gebouwd in SSIS (SQL Server Integration Services). Brondata (CSV-bestanden) wordt via een staginglaag getransformeerd en geladen in het OLAP-sterschema. Eindproduct: een Power BI-dashboard dat de drie KPI's/PPI's uit de informatieanalyse visualiseert.

---

## ETL-architectuur

```
CSV (ERP + Excel beveiliging)
        ↓
  WannaBike_Staging        ← ruwe data, ongetransformeerd
        ↓
  OLAP (WannaBike_DW)
    ├── DIM_DATUM           ← statisch gegenereerd
    ├── DIM_VESTIGING       ← SCD Type 1
    ├── DIM_MEDEWERKER      ← SCD Type 2 (historiek medewerkerstype)
    ├── DIM_VOERTUIG        ← SCD Type 1
    ├── FEIT_DEELNAME_MAAND_V2
    └── FEIT_PARKEERREGISTRATIE
```

---

## SSIS Master Control Flow

Alle packages worden aangestuurd vanuit één master package. Groen = succesvol uitgevoerd.

![SSIS Master Control Flow — succesvol](assets/ssis_master_cf_groen.png)

---

## ETL per tabel

### DIM_MEDEWERKER — SCD Type 2

![SSIS Data Flow — DIM_MEDEWERKER](assets/ssis_dim_medewerker_df.png)

Historische wijzigingen in het medewerkerstype (vast/flex) worden bijgehouden via `GeldigVanaf`, `GeldigTot` en `IsActueel`. Zo blijft de tijdsafhankelijke noemer van KPI 1 correct berekend, ook over historische periodes.

### DIM_VOERTUIG — SCD Type 1

![SSIS Data Flow — DIM_VOERTUIG](assets/ssis_dim_voertuig_df.png)

Voertuigtype overschrijft de bestaande waarde. Geen historiek nodig: het type is stabiel en wordt niet gebruikt in historische vergelijkingen.

### FEIT_DEELNAME_MAAND_V2 — Incrementeel laden

![SSIS Data Flow — FEIT_DEELNAME_MAAND_V2 (deel 1)](assets/ssis_feit_deelname_maand_v2_df_part1.png)
![SSIS Data Flow — FEIT_DEELNAME_MAAND_V2 (deel 2)](assets/ssis_feit_deelname_maand_v2_df_part2.png)

**Ontwerpkeuze: incrementeel laden in plaats van TRUNCATE + reload.**  
Reden: de feittabel bevat historische maandwaarden die niet opnieuw berekend hoeven te worden als alleen nieuwe maanden worden toegevoegd. Incrementeel laden is stabieler en efficiënter voor een groeiende pilotperiode.

### FEIT_PARKEERREGISTRATIE — Incrementeel laden

![SSIS Data Flow — FEIT_PARKEERREGISTRATIE](assets/ssis_feit_parkeerregistratie_df.png)

Maandelijkse Excel van de beveiligingsdienst wordt ingeladen. Fossiele voertuigen zijn altijd niet-toegestaan; elektrische voertuigen zijn pas niet-toegestaan vóór mei 2025 (beleidswijziging écobonus-regeling).

---

## OLTP / OLAP mapstructuur in SSMS

![SSMS mapstructuur — OLTP en OLAP](assets/ssms_map_structuur_oltp_olap.png)

---

## Power BI dashboard

Eindproduct van de volledige pipeline: drie dashboardpagina's die de KPI's en PPI uit de IA-fase visualiseren.

![Power BI dashboard — interactieve demo](assets/powerbi_demo.gif)

| Pagina | Visualisatie | KPI / PPI |
|---|---|---|
| **Pilotdoel** | KPI card (groen/rood) + donut chart + context-cards | KPI 1 |
| **Deelnametrend** | Line chart + annotaties sleutelmomenten + slicer granulariteit | KPI 2 |
| **Naleving** | Matrix per maand + conditionele opmaak (< 90% = oranje) | PPI 1 |

---

## Alternatieven en ontwerpkeuzes

| Keuze | Gekozen | Alternatief | Reden keuze |
|---|---|---|---|
| DIM_MEDEWERKER load | SCD Type 2 | SCD Type 1 | Medewerkerstype wijzigt tijdens pilot; historiek nodig voor KPI 1 |
| FEIT_DEELNAME_MAAND laadstrategie | Incrementeel | TRUNCATE + reload | Historische maandwaarden blijven intact; efficiënter bij groeiende pilot |
| FEIT_PARKEERREGISTRATIE | Incrementeel | Volledig laden | Zelfde redenering; Excel maandelijks aangeleverd |
| VestigingSK | Hardcoded | Lookup | Slechts één vestiging (hoofdvestiging Seattle); lookup overbodig |

---

*Onderdeel van het volledige WannaBike portfolio — zie [hoofdpagina](../README.md)*
