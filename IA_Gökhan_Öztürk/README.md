# IA — Informatieanalyse

**Project:** WannaBike écobonus pilot · **Auteur:** Gökhan Öztürk

---

## Inhoud

De informatieanalyse vertaalt de procesknelpunten uit het BPM-rapport naar concrete informatiebehoeften, gegevensmodellen en voorbeeldschermen. Uitkomst: een volledig uitgewerkte basis voor het BI-dashboard dat in de DWH-fase wordt gebouwd.

---

## KPI's en PPI's

Drie indicatoren geselecteerd op basis van de user stories van CEO Frank Oberndorff en HRM-manager Paula Barreto de Mattos.

| # | Naam | Type | Formule | Streefwaarde |
|---|---|---|---|---|
| **KPI 1** | Deelnamepercentage écobonus | KPI | (Actieve deelnemers / In aanmerking komende medewerkers) × 100% | ≥ 50% |
| **KPI 2** | Maandelijkse groei deelnamepercentage | KPI | Deelnamepercentage(m) − Deelnamepercentage(m−1) | > 0 |
| **PPI 1** | Nalevingspercentage 3-dagenregel | PPI | (Deelnemers ≤ 3 unieke fossiele parkeerdagen / Totaal actieve deelnemers) × 100% | Maximaliseren; < 90% = risico |

> **Kritische telregel PPI 1:** `DISTINCTCOUNT(Registratiedatum)` per deelnemer per maand — niet `COUNT(RegistratieID)`. Meerdere scans op één dag tellen als één dag.

> **Tijdsafhankelijke noemer KPI 1:** vaste medewerkers tellen mee vanaf januari 2024; flexwerkers pas vanaf januari 2025. Een Power BI-maatstaf moet dit per maand handhaven.

---

## Conceptueel Gegevensmodel (ERD)

5 entiteiten, 4 relaties. Ontworpen op basis van de concrete gegevensbehoeften per user story.

![ERD — WannaBike écobonus pilot](assets/erd.png)

| Entiteit | Sleutel | Toelichting |
|---|---|---|
| VESTIGING | VestigingID (PK) | Locatie van de medewerker |
| MEDEWERKER | MedewerkerID (PK) | Vast of flex; type kan wijzigen → SCD Type 2 in DM |
| DEELNAME | DeelnameID (PK) | Altijd per 1e van de maand; max. 2 wisselingen/jaar |
| VOERTUIG | Kenteken (PK) | Fossiel of elektrisch; één medewerker kan meerdere voertuigen hebben |
| KENTEKENREGISTRATIE | RegistratieID (PK) | Bron: maandelijkse Excel van beveiligingsdienst |

---

## UML Use Case Diagram

Actoren: Frank Oberndorff (CEO) en Paula Barreto de Mattos (HRM-manager).

![UML Use Case Diagram](assets/uml_usecase.png)

| Use Case | Actor | User Story |
|---|---|---|
| UC1 — Deelnamepercentage inzien | Frank (CEO) | PilotUS01 |
| UC2 — Nalevingspercentage 3-dagenregel controleren | Paula (HRM) | PilotUS05 |
| UC3 — Deelnametrend over tijd volgen | Frank (CEO) | PilotUS03 |

> **Geen secondary actor:** Power BI werkt in Import mode — ERP-data is al geladen vóór de use case start en speelt geen actieve rol tijdens het scenario.

---

## Voorbeeldschermen (Wireframes)

**Wireframe 1 — Pilotdoel (UC1 / PilotUS01)**

![Wireframe 1 — Pilotdoel](assets/Mockup_1_Pilotdoel_v2.png)

Grote KPI card (groen ≥ 50% / rood < 50%) + donut chart + drie context-cards. Slicer voor tijdperiode en medewerkerstype.

---

**Wireframe 2 — Deelnametrend (UC3 / PilotUS03)**

![Wireframe 2 — Trend](assets/Mockup_2_Trend_v3.png)

Line chart met 50%-referentielijn + annotaties op sleutelmomenten (jan. 2025 instroom flex · mei 2025 elektrisch toegestaan · jul. 2025 pilotverlenging).

---

**Wireframe 3 — Naleving 3-dagenregel (UC2 / PilotUS05)**

![Wireframe 3 — Naleving](assets/Mockup_3_Naleving_v2.png)

Matrix per maand: ingeschreven deelnemers · nalevingspercentage · conditionele opmaak (< 90% = oranje). Data rechtstreeks uit ruwe kentekendata — niet via de applicatie van Hao Chen.

---

*Onderdeel van het volledige WannaBike portfolio — zie [hoofdpagina](../README.md)*
