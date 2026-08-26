<style>
table { border-collapse: collapse; width: 100%; margin: 0.8em 0; }
th { background-color: #1a3590 !important; color: #ffffff !important; padding: 8px 14px; text-align: left; font-weight: 600; font-size: 0.88em; letter-spacing: 0.02em; }
td { padding: 6px 14px; border: 1px solid #c0d8ca; vertical-align: top; font-size: 0.9em; }
tr:nth-child(even) td { background-color: #edf7f1; }
tr:nth-child(odd) td { background-color: #ffffff; }
blockquote { border-left: 4px solid #2db84a; padding-left: 12px; color: #444; }
</style>

<div style="page-break-after: always; height: 880px; display: flex; flex-direction: column; justify-content: space-between; padding: 80px 70px; font-family: 'Segoe UI', Arial, sans-serif;">
  <div>
    <p style="font-size: 2em; font-weight: 300; color: #1a1a1a; line-height: 1.35; margin: 0 0 16px 0;">Reizen voldoende medewerkers duurzaam naar WannaBike?</p>
    <p style="color: #888; font-size: 0.95em; margin: 0;">Een analyse van de écobonus-pilot bij WannaBike (2024–2025)</p>
  </div>
  <div>
    <img src="../assets/wannabike_logo.png" style="max-height: 90px; max-width: 260px;" />
  </div>
  <div style="border-top: 1px solid #e0e0e0; padding-top: 16px;">
    <p style="font-size: 0.82em; color: #444; font-weight: 600; margin: 0;">Portfolio kernfase Business &amp; Data Analytics</p>
  </div>
</div>

---

- [Dimensional Modeling — WannaBike Écobonus Pilot](#dimensional-modeling--wannabike-écobonus-pilot)
- [1. Inleiding](#1-inleiding)
- [2. Brononderzoek](#2-brononderzoek)
  - [2.1 Bronsystemen](#21-bronsystemen)
  - [2.2 Staging-structuur](#22-staging-structuur)
  - [2.3 Beperkingen en aannames bij de brondata](#23-beperkingen-en-aannames-bij-de-brondata)
    - [Afwijkingen ERD vs. werkelijkheid](#afwijkingen-erd-vs-werkelijkheid)
    - [Bevestigde keuzes (afgestemd met de opdrachtgever)](#bevestigde-keuzes-afgestemd-met-de-opdrachtgever)
- [3. Sterschema](#3-sterschema)
  - [3.1 Sterschema-diagram](#31-sterschema-diagram)
  - [3.2 Feittabellen en granulariteit](#32-feittabellen-en-granulariteit)
  - [3.3 Dimensietabellen en ontwerpkeuzes](#33-dimensietabellen-en-ontwerpkeuzes)
- [4. Tabeldefinities](#4-tabeldefinities)
  - [4.1 Dimensietabellen](#41-dimensietabellen)
    - [DIM\_DATUM](#dim_datum)
    - [DIM\_MEDEWERKER](#dim_medewerker)
    - [DIM\_VOERTUIG](#dim_voertuig)
    - [DIM\_VESTIGING](#dim_vestiging)
  - [4.2 Feittabellen](#42-feittabellen)
    - [FEIT\_DEELNAME\_MAAND\_V2](#feit_deelname_maand_v2)
    - [FEIT\_PARKEERREGISTRATIE](#feit_parkeerregistratie)


---

# 1. Inleiding

Het BPM-rapport stelde vast dat WannaBike's kentekenregistratie niet gekoppeld is aan het ERP, waardoor het pilotdoel (minimaal 50% duurzame deelname) niet meetbaar was. De informatieanalyse vertaalde die bevinding naar KPI's, PPI's en een conceptueel gegevensmodel (ERD) voor de écobonus-pilot.

Dit document beschrijft de volgende stap: het **dimensioneel model** dat de brug vormt tussen het ERD en de technische implementatie in een Data Warehouse. Het ERD beschrijft *welke* gegevens er zijn; het dimensioneel model beschrijft *hoe* die gegevens worden gestructureerd voor snelle en correcte bevraging in Power BI.

Het document omvat drie onderdelen: **brononderzoek** (welke systemen leveren welke gegevens), **sterschema** (feittabellen en dimensietabellen die de KPI's en PPI's ondersteunen) en **tabeldefinities** (kolommen, datatypes en transformatieregels per tabel).

De scope is gelijk aan de informatieanalyse: **PilotUS01, PilotUS03 en PilotUS05**. Kostensimulatie (ScenarioUS) valt buiten scope.

---

# 2. Brononderzoek

Het brononderzoek inventariseert welke bronsystemen de gegevens leveren die nodig zijn voor het dimensioneel model. De basis hiervoor zijn de vijf entiteiten uit het conceptueel gegevensmodel (ERD) dat in de informatieanalyse is opgesteld.

---

## 2.1 Bronsystemen

Het écobonus-proces maakt gebruik van twee afzonderlijke bronsystemen die momenteel **niet aan elkaar zijn gekoppeld** — de technische root cause vastgesteld in het BPM-rapport. Beide bronnen worden via de ETL (Extract, Transform, Load) afzonderlijk ingelezen in de staging-database (`WannaBike_Staging`). De staging-laag fungeert als tijdelijke opslagplaats waar brondata wordt klaargezet voordat deze getransformeerd naar het Data Warehouse wordt geladen.

| Brontabel | Bronsysteem | Formaat | Primaire sleutel | Update-frequentie |
|---|---|---|---|---|
| `HumanResources_Employee` | ERP | CSV / database | BusinessEntityID | Bij wijziging dienstverband of medewerkerstype |
| `Person_Person` | ERP | CSV / database | BusinessEntityID | Bij wijziging persoonsgegevens |
| `Person_Address` | ERP | CSV / database | AddressID | Zelden |
| `Person_BusinessEntityAddress` | ERP | CSV / database | (BusinessEntityID, AddressID) | Zelden |
| `HumanResources_EcoBonus` | ERP | CSV / database | (EmployeeID, StartDate) | Maandelijks (altijd 1e van de maand) |
| `HumanResources_ParkingLot` | Excel beveiligingsdienst | .xlsx (maandelijks) | (LicensePlateNumber, ArrivalDate, ArrivalTime) | Maandelijks |

<div align="center">
  <sub><i>Tabel 1: Bronsystemen van het dimensioneel model</i></sub>
</div>

---

## 2.2 Staging-structuur

<div align="center">
  <img src="../assets/Staging_diagram_eerd.png" width="1000">

  <sub><i>Figuur 1: Staging-structuur WannaBike_Staging — logische tabelrelaties (EERD)</i></sub>
</div>

---

## 2.3 Beperkingen en aannames bij de brondata

### Afwijkingen ERD vs. werkelijkheid

Bij het brononderzoek bleek de werkelijke structuur van de brondata op een aantal punten af te wijken van het conceptueel gegevensmodel (ERD) uit de informatieanalyse:

| # | IA ERD (ontwerp) | Werkelijkheid (brondata) | Impact op DM |
|---|---|---|---|
| A1 | VOERTUIG = aparte entiteit (Kenteken PK, Voertuigtype) | Kenteken + EV zitten in `HumanResources_Employee` | Bron voor DIM_VOERTUIG = Employee, niet aparte tabel |
| A2 | 1 medewerker → N voertuigen (1:N) | 1 medewerker = max. 1 kenteken in Employee (bevestigd door de opdrachtgever) | DIM_VOERTUIG heeft in praktijk 1 rij per medewerker |
| A3 | KENTEKENREGISTRATIE: Kenteken FK → VOERTUIG → MEDEWERKER | `HumanResources_ParkingLot` bevat `EmployeeID` direct | ETL kan MedewerkerSK direct opzoeken zonder omweg via VOERTUIG |
| A4 | Registratiedatum = één datumveld | `ArrivalDate` + `ArrivalTime` + `DepartureDate` + `DepartureTime` = vier velden | ETL gebruikt `ArrivalDate` als parkeerdag |
| A5 | DEELNAME entiteit in ERP | `HumanResources_EcoBonus` (StartDate, EndDate) | Kolomnamen wijken af van ERD; logica ongewijzigd |

<div align="center">
  <sub><i>Tabel 2: Afwijkingen ERD vs. werkelijkheid in de brondata</i></sub>
</div>

### Bevestigde keuzes (afgestemd met de opdrachtgever)

De onderstaande keuzes zijn voorgelegd aan en bevestigd door de opdrachtgever:

- **Medewerkerstype-mapping**: `SalariedFlag = 1` → vast, `SalariedFlag = 0` → flex. De opdrachtgever bevestigde dat er tijdens de pilotperiode geen typewijzigingen hebben plaatsgevonden. SCD Type 2 is desondanks toegepast als ontwerpkeuze — het model is hiermee voorbereid op eventuele wijzigingen in toekomstige perioden.
- **Voertuigtype stabiel**: de `EV`-kolom is actueel en ongewijzigd tijdens de gehele pilotperiode 2024–2025. Historiekbeheer is niet nodig — dit onderbouwt de keuze voor SCD Type 1 in DIM_VOERTUIG.
- **Eligibility-filter**: in aanmerking komende medewerkers worden bepaald via woonadres in Washington State (`Person_Address.StateProvinceID = 79`) (bevestigd door de opdrachtgever). Filteren op `PersonType` is niet betrouwbaar — sommige SalesReps wonen wél in Washington.
- **IsActiefDeelnemer**: de boolean `EcoBonus` in `HumanResources_Employee` toont alleen de huidige deelnamestatus. Bij een medewerker die zich tussentijds heeft uitgeschreven en later opnieuw ingeschreven, is de tussenliggende periode niet zichtbaar in de boolean. Bron voor `IsActiefDeelnemer` is daarom altijd `HumanResources_EcoBonus` (StartDate / EndDate) — deze tabel legt elke in- en uitschrijving vast als een aparte rij.
- **Kentekendata**: de ruwe Excel van de beveiligingsdienst is de enige betrouwbare bron voor parkeerbewegingen. De applicatie van Hao Chen is niet als databron gebruikt — de verificatie van zijn systeem is nooit extern bevestigd.

---

---

# 3. Sterschema

Een sterschema is een model bestaande uit één of meerdere feittabellen, omringd door dimensietabellen. Elke dimensie heeft een *primary key* (surrogate key — automatisch gegenereerd) en een *business key* (de natuurlijke sleutel uit het bronsysteem). De feittabel bevat meetbare feiten en verwijst via foreign keys naar de dimensies. Voor de écobonus-pilot zijn **twee feittabellen** ontworpen, elk voor een afzonderlijk meetdomein: deelname (KPI 1 en KPI 2) en parkeerregistratie (PPI 1).

---

## 3.1 Sterschema-diagram

<div align="center">
  <img src="../assets/Sterschema.png" width="1000">

  <sub><i>Figuur 2: Sterschema WannaBike écobonus-pilot</i></sub>
</div>

<div align="center">
  <img src="../assets/Sterschema_ssms.png" width="1000">

  <sub><i>Figuur 3: Sterschema WannaBike OLAP — gerealiseerd in SSMS</i></sub>
</div>

---

## 3.2 Feittabellen en granulariteit

De **granulariteit** van een feittabel bepaalt wat één rij precies vertegenwoordigt — het is het meest gedetailleerde niveau waarop feiten worden vastgelegd. Voor elke feittabel is de granulariteit hieronder expliciet benoemd.

De samengestelde primaire sleutel van een feittabel bestaat uit de foreign keys die samen de granulariteit bepalen — dus de combinatie die één rij uniek identificeert. Niet elke dimensie-FK hoeft daarbij in de primaire sleutel opgenomen te worden. `VestigingSK` is in beide feittabellen aanwezig als FK maar maakt geen deel uit van de primaire sleutel: er is slechts één vestiging, waardoor deze kolom in elke rij dezelfde waarde heeft en niets toevoegt aan de uniciteit. In `FEIT_PARKEERREGISTRATIE` geldt hetzelfde voor `MedewerkerSK`: elk voertuig is gekoppeld aan precies één medewerker, waardoor `VoertuigSK` al voldoende is om de medewerker impliciet te identificeren — `MedewerkerSK` toevoegen aan de primaire sleutel zou redundant zijn.

**FEIT_DEELNAME_MAAND_V2** — voor KPI 1 (deelnamepercentage) en KPI 2 (maandelijkse groei):
Elke rij staat voor één medewerker in één kalendermaand. Per rij wordt bijgehouden of de medewerker in die maand actief deelneemt aan de écobonus-pilot (`IsActiefDeelnemer`) en of hij/zij in aanmerking komt (`IsInAanmerking`). Het onderscheid is noodzakelijk: een medewerker kan in aanmerking komen zonder actief te deelnemen. Vaste medewerkers komen in aanmerking vanaf januari 2024, flexwerkers pas vanaf januari 2025. Alleen de maanden januari 2024 t/m december 2025 worden opgenomen (pilotperiode).

> **Twee implementaties van FEIT_DEELNAME_MAAND:** de deelname-feittabel is op twee manieren gerealiseerd. `FEIT_DEELNAME_MAAND` gebruikt één SQL-query als OLE DB Source die beide databases in één query benadert — de volledige logica (SCD2 range join, tijdsafhankelijke `IsInAanmerking`, EcoBonus-koppeling) zit geconcentreerd in de SQL. `FEIT_DEELNAME_MAAND_V2` is als leeroefening opgebouwd uit afzonderlijke SSIS-componenten (Lookups, Derived Columns, Conditional Splits) zonder cross-database SQL.
>
> | | `FEIT_DEELNAME_MAAND` (SQL) | `FEIT_DEELNAME_MAAND_V2` (SSIS-componenten) |
> |---|---|---|
> | **Aanpak** | Volledige logica in één SQL-query | Logica verdeeld over afzonderlijke componenten |
> | **Performance** | SQL Server optimaliseert de query; schaalt beter bij grotere datasets | SSIS laadt referentiedata in geheugen; minder efficiënt bij grote datasets |
> | **Cross-db afhankelijkheid** | Ja — beide databases in één query | Nee — afzonderlijke lookups per database |
> | **Foutopsporing** | SQL apart uitvoeren in SSMS | Data Viewer per stap in de Data Flow |
> | **Onderhoud** | Één SQL aanpassen | Meerdere componenten bijwerken |

**FEIT_PARKEERREGISTRATIE** — voor PPI 1 (nalevingspercentage 3-dagenregel):
Elke rij staat voor één kenteken op één unieke parkeerdatum. Meerdere scans op dezelfde dag worden in de ETL geneutraliseerd via deduplicatie — de feittabel bevat maximaal één rij per kenteken per dag. Alleen niet-toegestane parkeerbewegingen worden geladen: fossiele voertuigen altijd; elektrische voertuigen uitsluitend vóór mei 2025.

De twee feittabellen zijn bewust gescheiden: de granulariteit verschilt fundamenteel (per medewerker per maand vs. per kenteken per dag). Samenvoegen zou betekenen dat de dagelijkse parkeerregistraties voor elke maandelijkse snapshot-rij herhaald worden — een medewerker met tien parkeerregistraties in januari zou tien keer in de gecombineerde tabel verschijnen in plaats van één keer. Hierdoor worden aantallen bij aggregatie onbedoeld vermenigvuldigd en worden de KPI- en PPI-berekeningen incorrect (het **fanout-probleem**).

---

## 3.3 Dimensietabellen en ontwerpkeuzes

| Dimensietabel | SCD Type | Reden |
|---|---|---|
| `DIM_DATUM` | — (statisch gegenereerd) | Standaard datumtabel; bevat alle datums van 1-1-2023 t/m 31-12-2026 |
| `DIM_MEDEWERKER` | **Type 2** | `Medewerkerstype` (vast/flex) kan wijzigen; historiek noodzakelijk voor tijdsafhankelijke noemer KPI 1 |
| `DIM_VOERTUIG` | Type 1 | Voertuigtype is stabiel tijdens de pilot (bevestigd door de opdrachtgever); bij correctie volstaat overschrijving |
| `DIM_VESTIGING` | Type 1 | Vestigingsgegevens veranderen zelden; geen historiekbeheer nodig |

<div align="center">
  <sub><i>Tabel 3: Dimensietabellen en SCD-keuzes</i></sub>
</div>

**DIM_MEDEWERKER SCD Type 2** is de kritische ontwerpkeuze in dit model. Een medewerker kan gedurende de pilot van medewerkerstype wijzigen (bijv. flex → vast). Omdat de noemer van KPI 1 tijdsafhankelijk is, moet het Data Warehouse per maand het correcte historische type kennen. SCD Type 2 realiseert dit door bij elke typewijziging een nieuwe rij toe te voegen met `MedewerkerstypeGeldigVanaf`, `MedewerkerstypeGeldigTot` en `MedewerkerstypeIsActueel`. De surrogate key (`MedewerkerSK`) verbindt alle historische versies met de feittabellen. `MedewerkerstypeIsActueel` is een computed column die automatisch door SQL Server wordt berekend: 1 als `GeldigTot IS NULL` (actuele rij), anders 0.

`DIM_DATUM`, `DIM_MEDEWERKER` en `DIM_VESTIGING` zijn conformed dimensions: ze worden gedeeld door beide feittabellen, wat gecombineerde rapportage in Power BI mogelijk maakt. `DIM_VOERTUIG` is uitsluitend gekoppeld aan `FEIT_PARKEERREGISTRATIE`.

---

# 4. Tabeldefinities

De tabeldefinities beschrijven per tabel de kolommen, datatypes, omschrijving, voorbeeld en herkomst. Per rij is zichtbaar welke bronkolom wordt gebruikt, zodat de ETL-bouwer een eenduidige bron→doel-mapping heeft.

> \* PK = primary key, FK = foreign key, INT = integer, AI = auto increment, NN = not null, UQ = uniek, BIT = boolean (0/1). SCD = slowly changing dimension.

---

## 4.1 Dimensietabellen

### DIM_DATUM

*Statisch gegenereerd via SQL — geen SSIS-pipeline. Bevat alle datums van 1-1-2023 t/m 31-12-2026.*

| Attribuut | Datatype\* | Omschrijving | Voorbeeld | SCD\* | Brontabel | Bronkolom |
|---|---|---|---|---|---|---|
| DatumSK | PK, INT, NN | Surrogate key; datumwaarde als integer (YYYYMMDD) | 20240101 | - | - | Gegenereerd |
| Datum | DATE, UQ | Volledige datum | 2024-01-01 | - | - | Gegenereerd |
| Jaar | INT | Kalenderjaar | 2024 | - | - | YEAR(Datum) |
| Kwartaal | INT | Kwartaal (1–4) | 1 | - | - | DATEPART(q, Datum) |
| Maand | INT | Maandnummer (1–12) | 1 | - | - | MONTH(Datum) |
| MaandNaam | VARCHAR(20) | Naam van de maand | "januari" | - | - | Lookup op Maand |
| DagVanMaand | INT | Dag in de maand (1–31) | 1 | - | - | DAY(Datum) |
| KwartaalLabel | VARCHAR(10) | Leesbaar kwartaallabel | "Q1-2024" | - | - | 'Q' + Kwartaal + '-' + Jaar |

<div align="center">
  <sub><i>Tabel 4: Attribuutdefinities DIM_DATUM</i></sub>
</div>

### DIM_MEDEWERKER

*SCD Type 2 — elke wijziging van Medewerkerstype genereert een nieuwe rij.*

<div style="font-size: 0.8em">

| Attribuut | Datatype\* | Omschrijving | Voorbeeld | SCD\* | Brontabel | Bronkolom |
|---|---|---|---|---|---|---|
| MedewerkerSK | PK, INT, AI, NN | Surrogate key voor deze dimensie | 1, 2, 3 | - | - | Gegenereerd |
| MedewerkerID | INT, NN | Natuurlijke sleutel uit ERP | 42 | - | HumanResources_Employee | BusinessEntityID |
| Voornaam | VARCHAR(100), NN | Voornaam van de medewerker | "Maria" | - | Person_Person | FirstName |
| Tussenvoegsel | VARCHAR(50) | Tussenvoegsel; mag leeg zijn | "de", NULL | - | Person_Person | MiddleName |
| Achternaam | VARCHAR(100), NN | Achternaam van de medewerker | "Vries" | - | Person_Person | LastName |
| Woonplaats | VARCHAR(100) | Woonplaats op basis van woonadres | "Seattle" | - | Person_Address | City |
| DatumInDienst | DATE | Startdatum dienstverband | 2022-03-15 | - | HumanResources_Employee | HireDate |
| Medewerkerstype | VARCHAR(10), NN | Contracttype: "vast" of "flex" | "vast", "flex" | 2 | HumanResources_Employee | SalariedFlag → "vast"(1) / "flex"(0) |
| MedewerkerstypeGeldigVanaf | DATE, NN | Startdatum geldigheid van deze rij | 2024-01-01 | 2 | - | `User::ETLDatum` bij insert |
| MedewerkerstypeGeldigTot | DATE | Einddatum geldigheid; NULL = actuele rij | 2025-01-01, NULL | 2 | - | `User::ETLDatum` bij typewijziging |
| MedewerkerstypeIsActueel | BIT | 1 als actuele rij, 0 als historische rij; berekende kolom — automatisch bijgewerkt door SQL Server op basis van MedewerkerstypeGeldigTot | 1, 0 | 2 | - | Berekende kolom: `CONVERT(bit, CASE WHEN MedewerkerstypeGeldigTot IS NULL THEN 1 ELSE 0 END)` |

</div>

<div align="center">
  <sub><i>Tabel 5: Attribuutdefinities DIM_MEDEWERKER (SCD Type 2)</i></sub>
</div>

### DIM_VOERTUIG

*SCD Type 1 — voertuigtype is stabiel tijdens de pilot (bevestigd door de opdrachtgever).*

| Attribuut | Datatype\* | Omschrijving | Voorbeeld | SCD\* | Brontabel | Bronkolom |
|---|---|---|---|---|---|---|
| VoertuigSK | PK, INT, AI, NN | Surrogate key voor deze dimensie | 7 | - | - | Gegenereerd |
| Kenteken | VARCHAR(20), NN | Kentekenplaat; natuurlijke sleutel | "ABC-123" | - | HumanResources_Employee | LicensePlateNumber |
| IsElektrisch | BIT, NN | 0 = fossiel, 1 = elektrisch | 0, 1 | 1 | HumanResources_Employee | EV → (DT_BOOL)EV |

<div align="center">
  <sub><i>Tabel 6: Attribuutdefinities DIM_VOERTUIG (SCD Type 1)</i></sub>
</div>

> `EV` komt uit de bron als `ui1` (tinyint). In SSIS converteert een Derived Column dit via `(DT_BOOL)EV` naar `DT_BOOL`; SQL Server ontvangt dit automatisch als `BIT`.

### DIM_VESTIGING

*SCD Type 1 — één vaste vestiging (WannaBike HQ, Seattle). Rij is direct ingevoegd via SQL; geen SSIS-pipeline.*

| Attribuut | Datatype\* | Omschrijving | Voorbeeld | SCD\* | Brontabel | Bronkolom |
|---|---|---|---|---|---|---|
| VestigingSK | PK, INT, AI, NN | Surrogate key; altijd 1 | 1 | - | - | Gegenereerd |
| VestigingID | INT, NN | Natuurlijke sleutel | 1 | - | - | Hardcoded |
| Naam | VARCHAR(100), NN | Naam van de vestiging | "Hoofdvestiging" | 1 | - | Hardcoded |
| Stad | VARCHAR(100), NN | Stad van de vestiging | "Seattle" | 1 | Person_Address | City (AddressID 32522) |
| Staat | VARCHAR(100), NN | Staat van de vestiging | "Washington" | 1 | Person_Address | StateProvinceID = 79 |

<div align="center">
  <sub><i>Tabel 7: Attribuutdefinities DIM_VESTIGING (SCD Type 1)</i></sub>
</div>

---

## 4.2 Feittabellen

Het model bevat twee afzonderlijke feittabellen omdat de te meten verschijnselen een fundamenteel verschillende granulariteit en databron hebben. `FEIT_DEELNAME_MAAND_V2` registreert de deelnamestatus per medewerker per kalendermaand op basis van ERP-gegevens en ondersteunt KPI 1 en KPI 2. `FEIT_PARKEERREGISTRATIE` registreert parkeerbewegingen per kenteken per dag op basis van de Excel van de beveiligingsdienst en ondersteunt PPI 1. Beide tabellen samenvoegen tot één feittabel zou een fanout-probleem veroorzaken: de dagelijkse parkeerregistraties worden dan vermenigvuldigd met de maandelijkse snapshot-rijen, waardoor de nalevingstelling per medewerker incorrect wordt.

### FEIT_DEELNAME_MAAND_V2

*Granulariteit: één rij per medewerker per kalendermaand (pilotperiode jan 2024 – dec 2025).*

| Attribuut | Datatype\* | Omschrijving | Voorbeeld | Brontabel | Bronkolom |
|---|---|---|---|---|---|
| DatumSK | PK, FK, INT, NN | Verwijzing naar DIM_DATUM; eerste dag van de maand | 20240101 | DIM_DATUM | DatumSK (join op Datum) |
| MedewerkerSK | PK, FK, INT, NN | Verwijzing naar DIM_MEDEWERKER; historisch correct via SCD2 | 3 | DIM_MEDEWERKER | MedewerkerSK (range join: Datum BETWEEN GeldigVanaf AND ISNULL(GeldigTot,'9999-12-31')) |
| VestigingSK | FK, INT, NN | Verwijzing naar DIM_VESTIGING | 1 | - | Hardcoded = 1 |
| IsActiefDeelnemer | BIT, NN | 1 als medewerker actief deelneemt in die maand | 1, 0 | HumanResources_EcoBonus | EmployeeID (match op StartDate / EndDate) |
| IsInAanmerking | BIT, NN | 1 als medewerker in aanmerking komt in die maand | 1, 0 | HumanResources_Employee | SalariedFlag + HireDate (vast ≥ jan 2024, flex ≥ jan 2025) |

<div align="center">
  <sub><i>Tabel 8: Attribuutdefinities FEIT_DEELNAME_MAAND_V2</i></sub>
</div>

> **Versie-opmerking:** Er bestaat ook een `FEIT_DEELNAME_MAAND` (zonder `_V2`-suffix) met dezelfde structuur en inhoud. Deze tabel is aangemaakt via een T-SQL-query in plaats van een SSIS-pakket. Daarnaast is er een aanvullend SSIS-pakket voor de deelnametabel aanwezig als leerervaring; dit pakket is niet productief ingezet.

### FEIT_PARKEERREGISTRATIE

*Granulariteit: één rij per kenteken per unieke parkeerdatum (na deduplicatie). Alleen niet-toegestane parkeerbewegingen worden geladen.*

| Attribuut | Datatype\* | Omschrijving | Voorbeeld | Brontabel | Bronkolom |
|---|---|---|---|---|---|
| DatumSK | PK, FK, INT, NN | Verwijzing naar DIM_DATUM | 20240305 | DIM_DATUM | DatumSK (lookup via ArrivalDate) |
| VoertuigSK | PK, FK, INT, NN | Verwijzing naar DIM_VOERTUIG | 7 | DIM_VOERTUIG | VoertuigSK (lookup via LicensePlateNumber) |
| MedewerkerSK | FK, INT, NN | Verwijzing naar DIM_MEDEWERKER | 3 | DIM_MEDEWERKER | MedewerkerSK (lookup via EmployeeID) |
| VestigingSK | FK, INT, NN | Verwijzing naar DIM_VESTIGING | 1 | - | Hardcoded = 1 |
| AantalParkeerdag | INT | Aantal parkeerregistraties; altijd 1 (DEFAULT constraint) | 1 | - | DEFAULT 1; niet door ETL gezet |

<div align="center">
  <sub><i>Tabel 9: Attribuutdefinities FEIT_PARKEERREGISTRATIE</i></sub>
</div>
