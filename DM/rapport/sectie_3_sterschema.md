# 3. Sterschema

Het sterschema (star schema) is de kern van het dimensioneel model. Het structureert de gegevens uit het conceptueel ERD zodanig dat Power BI de KPI's en PPI's snel en correct kan berekenen. Een sterschema bestaat uit **feittabellen** die meetbare feiten bevatten, omringd door **dimensietabellen** die de context (wie, wat, wanneer, waar) beschrijven.

---

## 3.1 Ontwerpkeuze: twee feittabellen

Voor de écobonus-pilot zijn **twee feittabellen** ontworpen, elk gericht op een afzonderlijk meetdomein:

| Feittabel | Meetdomein | KPI / PPI |
|---|---|---|
| `FEIT_DEELNAME_MAAND` | Deelname aan de pilot per medewerker per maand | KPI 1 (deelnamepercentage), KPI 2 (maandelijkse groei) |
| `FEIT_PARKEERREGISTRATIE` | Fossiele parkeerbewegingen op het bedrijfsterrein | PPI 1 (nalevingspercentage 3-dagenregel) |

**Reden voor twee feittabellen in plaats van één:**
De twee meetdomeinen hebben een fundamenteel verschillende granulariteit: deelname wordt per medewerker per maand geregistreerd (ERP), parkeerregistraties per voertuig per dag (Excel). Samenvoegen in één feittabel zou een fanout-probleem veroorzaken en de nalevingsberekening incorrect maken.

---

## 3.2 Dimensietabellen

| Dimensietabel | SCD Type | Sleutelveld bron | Reden voor SCD-keuze |
|---|---|---|---|
| `DIM_DATUM` | — (statisch gegenereerd) | Datum | Standaard datumtabel; bevat alle datums van 1-1-2024 t/m 31-12-2025 plus opslagbuffer |
| `DIM_MEDEWERKER` | **Type 2** | MedewerkerID (ERP) | `Medewerkerstype` (vast/flex) kan wijzigen tijdens de pilotperiode; historiek is noodzakelijk voor de tijdsafhankelijke noemer van KPI 1 |
| `DIM_VOERTUIG` | Type 1 | Kenteken (ERP) | Voertuigtype (fossiel/elektrisch) is een vaste eigenschap van het voertuig; bij correctie volstaat overschrijving |
| `DIM_VESTIGING` | Type 1 | VestigingID (ERP) | Vestigingsgegevens veranderen zelden; geen historiekbeheer nodig |

### Toelichting SCD Type 2 voor DIM_MEDEWERKER

Een medewerker kan gedurende de pilot van medewerkerstype wijzigen (bijv. flex → vast) of van vestiging veranderen. Beide wijzigingen beïnvloeden de in-aanmerking-komingsstatus voor de écobonus. Omdat de noemer van KPI 1 tijdsafhankelijk is (vast telt mee vanaf jan 2024, flex pas vanaf jan 2025, en alleen medewerkers met woonadres in Washington komen in aanmerking), moet het Data Warehouse per maand het *correcte historische type* van de medewerker kennen. SCD Type 2 wordt getriggerd bij wijziging van `Medewerkerstype` **of** `VestigingID`. Bij elke trigger wordt een nieuwe rij toegevoegd met de velden `MedewerkerstypeGeldigVanaf`, `MedewerkerstypeGeldigTot` en `MedewerkerstypeIsActueel`. De surrogate key (`MedewerkerSK`) verbindt de historische rijen met de feittabellen.

---

## 3.3 Sterschema-diagram

```mermaid
erDiagram
    DIM_DATUM {
        int DatumSK PK
        date Datum
        int Jaar
        int Kwartaal
        int Maand
        int DagVanMaand
        string MaandNaam
        string KwartaalLabel
    }

    DIM_MEDEWERKER {
        int MedewerkerSK PK
        int MedewerkerID
        string Voornaam
        string Tussenvoegsel
        string Achternaam
        string Medewerkerstype
        string Woonplaats
        %% StateProvinceNaam: niet opgenomen — alle medewerkers zijn Washington-resident (filter), constante waarde biedt geen analytische meerwaarde
        date DatumInDienst
        date MedewerkerstypeGeldigVanaf
        date MedewerkerstypeGeldigTot
        bit MedewerkerstypeIsActueel
    }

    DIM_VOERTUIG {
        int VoertuigSK PK
        string Kenteken
        bit IsElektrisch
    }

    DIM_VESTIGING {
        int VestigingSK PK
        string VestigingNaam
        string Stad
        string Staat
    }

    FEIT_DEELNAME_MAAND {
        int DatumSK FK
        int MedewerkerSK FK
        int VestigingSK FK
        bit IsActiefDeelnemer
        bit IsInAanmerking
    }

    FEIT_PARKEERREGISTRATIE {
        int DatumSK FK
        int MedewerkerSK FK
        int VoertuigSK FK
        int VestigingSK FK
        int AantalParkeerdag
    }

    DIM_DATUM ||--o{ FEIT_DEELNAME_MAAND : "DatumSK"
    DIM_MEDEWERKER ||--o{ FEIT_DEELNAME_MAAND : "MedewerkerSK"
    DIM_VESTIGING ||--o{ FEIT_DEELNAME_MAAND : "VestigingSK"

    DIM_DATUM ||--o{ FEIT_PARKEERREGISTRATIE : "DatumSK"
    DIM_MEDEWERKER ||--o{ FEIT_PARKEERREGISTRATIE : "MedewerkerSK"
    DIM_VOERTUIG ||--o{ FEIT_PARKEERREGISTRATIE : "VoertuigSK"
    DIM_VESTIGING ||--o{ FEIT_PARKEERREGISTRATIE : "VestigingSK"

```

---

## 3.4 KPI/PPI-traceerbaarheid

Elke KPI en PPI uit de informatieanalyse is traceerbaar naar het sterschema:

| KPI / PPI | Feittabel | Gebruikte dimensies | Berekeningslogica in Power BI |
|---|---|---|---|
| **KPI 1** — Deelnamepercentage | `FEIT_DEELNAME_MAAND` | DIM_DATUM, DIM_MEDEWERKER, DIM_VESTIGING | `SUM(IsActiefDeelnemer) / SUM(IsInAanmerking) × 100` — filter op periode via DIM_DATUM |
| **KPI 2** — Maandelijkse groei | `FEIT_DEELNAME_MAAND` | DIM_DATUM, DIM_MEDEWERKER | `KPI1(maand m) − KPI1(maand m−1)` via DAX time-intelligence |
| **PPI 1** — Nalevingspercentage | `FEIT_PARKEERREGISTRATIE` | DIM_DATUM, DIM_MEDEWERKER, DIM_VOERTUIG | `DISTINCTCOUNT(DatumSK)` per medewerker per maand → vergelijk met drempel van 3 |

> **Toelichting PPI 1:** de nalevingsberekening telt het aantal *unieke parkeerdata* per deelnemer per maand, niet het aantal registratierijen. Dit wordt afgedwongen via `DISTINCTCOUNT` in de DAX-maatstaf — de feittabel bevat al één rij per kenteken per registratiedatum (granulariteit), waardoor dubbele scans op dezelfde dag in de ETL worden gefilterd.

---

## 3.5 Conformed dimensions

`DIM_DATUM`, `DIM_MEDEWERKER` en `DIM_VESTIGING` zijn **conformed dimensions**: ze worden gedeeld door beide feittabellen. Dit maakt het mogelijk om in Power BI rapporten te bouwen die KPI's en PPI's naast elkaar tonen en die gefilterd kunnen worden op dezelfde tijdperiode, medewerker of vestiging.

`DIM_VOERTUIG` is uitsluitend gekoppeld aan `FEIT_PARKEERREGISTRATIE` en is daarom geen conformed dimension in strikte zin.
