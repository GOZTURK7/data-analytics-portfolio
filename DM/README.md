# DM — Dimensional Modeling

**Project:** WannaBike écobonus pilot · **Auteur:** Gökhan Öztürk

---

## Inhoud

Het dimensional model vertaalt het conceptuele ERD (IA-fase) naar een sterschema dat direct laadbaar is in een SQL Server datawarehouse. Methodologie: Kimball.

---

## Sterschema

Twee feittabellen, vier dimensies.

![Sterschema — SSMS weergave](assets/Sterschema_ssms.png)

---

## Feittabellen

| Feittabel | Granulariteit | KPI / PPI |
|---|---|---|
| **FEIT_DEELNAME_MAAND_V2** | 1 rij per medewerker per kalendermaand | KPI 1, KPI 2 |
| **FEIT_PARKEERREGISTRATIE** | 1 rij per kenteken per registratiedatum | PPI 1 |

> **AantalParkeerdag DEFAULT 1** in FEIT_PARKEERREGISTRATIE: elke rij vertegenwoordigt één parkeerdag. De 3-dagenregel wordt berekend via `DISTINCTCOUNT` in Power BI, niet via sommering van deze kolom.

---

## Dimensietabellen en SCD-keuzes

| Dimensie | SCD Type | Onderbouwing |
|---|---|---|
| **DIM_DATUM** | — (statisch gegenereerd) | Standaard datumtabel, verandert nooit |
| **DIM_MEDEWERKER** | **Type 2** | Medewerkerstype (vast/flex) kan wijzigen tijdens de pilotperiode; historische waarde is nodig voor correcte berekening van de tijdsafhankelijke noemer van KPI 1 |
| **DIM_VOERTUIG** | Type 1 | Voertuigtype (fossiel/elektrisch) is stabiel; geen historische vergelijking nodig |
| **DIM_VESTIGING** | Type 1 | Vestigingsgegevens veranderen zelden en zijn niet relevant voor historische analyse |

> **Waarom SCD Type 2 voor DIM_MEDEWERKER?**  
> Een medewerker die in 2024 als "vast" begint en in 2025 "flex" wordt, moet in rapporten over 2024 als "vast" verschijnen. Zonder Type 2 zou de huidige waarde met terugwerkende kracht worden ingevuld, wat de noemer van KPI 1 incorrect maakt.

---

## Staging-structuur

De staging-laag buffert de brondata (CSV uit ERP + Excel van beveiligingsdienst) voordat deze naar de OLAP-tabellen wordt getransformeerd.

![Staging diagram — EERD](assets/Staging_diagram_eerd.png)

---

## Volledige tabeldefinities

Zie [`rapport/rapport_dm.md`](rapport/rapport_dm.md) voor de volledige tabeldefinities per dimensie en feittabel, inclusief datatypes, voorbeeldwaarden en bronkolommen.

---

*Onderdeel van het volledige WannaBike portfolio — zie [hoofdpagina](../README.md)*
