# 4. Tabeldefinities

De tabeldefinities beschrijven per tabel de kolommen, datatypes, transformatieregels en business rules. Kolomnamen in §4.1 zijn de **werkelijke veldnamen** in de aangeleverde CSV-bestanden (`WannaBikeRaw_tm12-2025/`). §4.2 beschrijft de doeltabellen van het sterschema, inclusief de bron→doel-mapping per kolom.

---

## 4.1 Brontabellen

### HumanResources_Employee.csv

Medewerkersstamdata inclusief voertuig- en pilotregistratie.

| Bronkolom | Datatype (CSV) | Verplicht | Gebruik in DM |
|---|---|---|---|
| BusinessEntityID | INT | Ja | Primaire sleutel; = MedewerkerID in DIM_MEDEWERKER. Koppeling naar Person_Person via zelfde ID |
| SalariedFlag | VARCHAR (`True`/`False`) | Ja | `True` = vast, `False` = flex → DIM_MEDEWERKER.Medewerkerstype (**bevestigd Julian**) |
| HireDate | DATE | Ja | DIM_MEDEWERKER.DatumInDienst |
| CurrentFlag | VARCHAR (`True`/`False`) | Ja | ETL-filter: alleen `True` laden (actieve medewerkers) |
| LicensePlateNumber | VARCHAR | Nee | DIM_VOERTUIG.Kenteken; **14 medewerkers hebben NULL** |
| EV | INT (0/1) | Nee | `1` = elektrisch, `0` = fossiel → DIM_VOERTUIG.IsElektrisch (**bevestigd Julian: geen wijzigingen tijdens pilot**) |
| EcoBonus | VARCHAR (`True`/`False`) | Nee | Onbetrouwbaar voor historiek (bij herinstap soms verouderd); **niet gebruiken als primaire deelnamebron** |

> **Niet gebruikt:** NationalIDNumber, LoginID, OrganizationNode, OrganizationLevel, JobTitle, BirthDate, MaritalStatus, Gender, VacationHours, SickLeaveHours.

> **Let op:** naamvelden (Voornaam, Achternaam) zijn **niet aanwezig** in dit bestand. Zie Person_Person.csv.

---

### Person_Person.csv

Persoonsgegevens inclusief naam en personeelstype.

| Bronkolom | Datatype (CSV) | Verplicht | Gebruik in DM |
|---|---|---|---|
| BusinessEntityID | INT | Ja | Join-sleutel naar HumanResources_Employee |
| PersonType | VARCHAR | Ja | `EM` = vaste medewerker (273×), `SP` = SalesRep (17×). **Geen eligibility-filter** — zie bevinding B16 |
| FirstName | VARCHAR | Ja | DIM_MEDEWERKER.Voornaam |
| MiddleName | VARCHAR | Nee | DIM_MEDEWERKER.Tussenvoegsel; NULL omzetten naar lege string |
| LastName | VARCHAR | Ja | DIM_MEDEWERKER.Achternaam |

> **Niet gebruikt:** NameStyle, Title, Suffix, EmailPromotion, AdditionalContactInfo.

---

### HumanResources_EcoBonus.csv

Deelnamegeschiedenis per medewerker aan het écobonus-programma.

| Bronkolom | Datatype (CSV) | Verplicht | Gebruik in DM |
|---|---|---|---|
| EmployeeID | INT | Ja | FK → HumanResources_Employee.BusinessEntityID |
| StartDate | DATE | Ja | Begin deelname; altijd 1e van de maand → `IsActiefDeelnemer` in FEIT_DEELNAME_MAAND |
| EndDate | DATE | Nee | Einde deelname; NULL = nog actief. Altijd 1e van de maand |

> **Composite PK in bron:** EmployeeID + StartDate (medewerker kan herinstappen na uitschrijving). Gebruik uitsluitend deze tabel — niet de EcoBonus-kolom in Employee — als primaire bron voor deelnamestatus.

---

### Person_Address.csv + Person_BusinessEntityAddress.csv

Woonadressen per medewerker; gebruikt voor Washington-eligibility-filter.

| Tabel | Bronkolom | Gebruik in DM |
|---|---|---|
| Person_BusinessEntityAddress | BusinessEntityID | Join-sleutel naar medewerker |
| Person_BusinessEntityAddress | AddressID | Join-sleutel naar Person_Address |
| Person_Address | StateProvinceID | **Eligibility-filter: StateProvinceID = 79 (Washington)**. Alleen medewerkers met dit woonadres worden geladen |
| Person_Address | City | DIM_MEDEWERKER.Woonplaats (bijv. "Seattle", "Bellevue") |

> **Kritisch:** PersonType ('EM' vs 'SP') is geen betrouwbaar filter. BusinessEntityID 285 (PersonType='SP') woont in Bellevue, WA en is wél in aanmerking. ETL filtert uitsluitend op StateProvinceID = 79 (bevinding B15/B16).

---

### HumanResources_ParkingLot.csv

Kentekenregistraties op het WannaBike-terrein; bron voor FEIT_PARKEERREGISTRATIE.

| Bronkolom | Datatype (CSV) | Verplicht | Gebruik in DM |
|---|---|---|---|
| EmployeeID | INT | Ja | FK → BusinessEntityID; via lookup → MedewerkerSK |
| LicensePlateNumber | VARCHAR | Ja | FK → DIM_VOERTUIG.Kenteken |
| ArrivalDate | DATE | Ja | Parkeerdag → DatumSK in FEIT_PARKEERREGISTRATIE |
| ArrivalTime | TIME | Nee | Niet gebruikt (granulariteit = dag) |
| DepartureDate | DATE | Nee | Niet gebruikt |
| DepartureTime | TIME | Nee | Niet gebruikt |

> **Datumbereik:** 2024-01-02 t/m 2025-12-30 — volledig pilotbereik beschikbaar (99.746 rijen vóór filtering en deduplicatie).

> **Verplichte ETL-filters:**
> 1. **Niet-toegestane voertuigen (tijdsafhankelijk):** `EV = 0` (fossiel, altijd meenemen) + `EV = 1 EN ArrivalDate < '2025-05-01'` (elektrisch vóór mei 2025 — nog niet toegestaan binnen écobonus). Elektrische voertuigen vanaf mei 2025 worden **niet** geladen (erkend als duurzaam vervoer).
> 2. `StateProvinceID = 79` → medewerker woont in Washington (via JOIN met Person_BusinessEntityAddress + Person_Address)
> 3. Deduplicatie: `DISTINCT(EmployeeID, LicensePlateNumber, ArrivalDate)` → maximaal 1 rij per kenteken per dag

---

## 4.2 Doeltabellen (sterschema)

### DIM_DATUM

Statisch gegenereerde datumtabel; geen ETL-afhankelijkheid van bronsystemen.

| Doelkolom | Datatype | Bron / Berekening | Toelichting |
|---|---|---|---|
| DatumSK | INT | YYYYMMDD als integer (bijv. 20240101) | Surrogate key, PK |
| Datum | DATE | Statisch gegenereerd (1-1-2023 t/m 31-12-2026) | Volledige datum |
| Jaar | INT | YEAR(Datum) | Bijv. 2024 |
| Kwartaal | INT | DATEPART(QUARTER, Datum) | Waarden 1–4 |
| Maand | INT | MONTH(Datum) | Waarden 1–12 |
| DagVanMaand | INT | DAY(Datum) | Waarden 1–31 |
| MaandNaam | VARCHAR(20) | Lookup op Maand | Bijv. "januari" |
| KwartaalLabel | VARCHAR(10) | CONCAT('Q', Kwartaal, '-', Jaar) | Bijv. "Q1-2024" |

---

### DIM_MEDEWERKER (SCD Type 2)

**ETL-bronnen:** Person_Person JOIN HumanResources_Employee ON BusinessEntityID, gefilterd op StateProvinceID=79 via Person_BusinessEntityAddress + Person_Address.

| Doelkolom | Datatype | Bronkolom / Transformatieregel | Toelichting |
|---|---|---|---|
| MedewerkerSK | INT IDENTITY | Gegenereerd | Surrogate key, PK |
| MedewerkerID | INT | HumanResources_Employee.BusinessEntityID | Natuurlijke sleutel uit ERP |
| Voornaam | VARCHAR(100) | Person_Person.FirstName | |
| Tussenvoegsel | VARCHAR(20) | Person_Person.MiddleName; NULL → `''` | |
| Achternaam | VARCHAR(100) | Person_Person.LastName | |
| Medewerkerstype | VARCHAR(10) | SalariedFlag=`True` → `'vast'`, `False` → `'flex'` | **SCD2-triggerveld** |
| Woonplaats | VARCHAR(100) | Person_Address.City | Bijv. "Seattle", "Bellevue" |
| ~~StateProvinceNaam~~ | ~~VARCHAR(50)~~ | **Niet opgenomen** — ETL-filter garandeert dat alle medewerkers in DIM_MEDEWERKER woonachtig zijn in Washington (StateProvinceID=79). De waarde zou voor elke rij identiek zijn (`'Washington'`), wat geen analytische meerwaarde biedt in Power BI. | |
| DatumInDienst | DATE | HumanResources_Employee.HireDate | |
| MedewerkerstypeGeldigVanaf | DATE | HireDate bij initiële rij; datum_wijziging bij nieuwe SCD2-rij | Startdatum geldigheid van deze historische versie |
| MedewerkerstypeGeldigTot | DATE | NULL = huidige versie; datum_wijziging − 1 dag = afgesloten versie | |
| MedewerkerstypeIsActueel | BIT | 1 = huidige versie, 0 = historische versie | |

> **SCD Type 2 trigger:** nieuwe rij bij wijziging van `Medewerkerstype` (SalariedFlag). De bestaande rij wordt afgesloten (MedewerkerstypeGeldigTot = datum_wijziging − 1 dag, MedewerkerstypeIsActueel = 0); nieuwe rij wordt ingevoegd (MedewerkerstypeGeldigVanaf = datum_wijziging, MedewerkerstypeIsActueel = 1).

> **Huidige situatie:** Julian bevestigde dat er geen typewijzigingen hebben plaatsgevonden tijdens de pilot 2024–2025. Elke medewerker heeft daarom één rij in DIM_MEDEWERKER (MedewerkerstypeIsActueel = 1). Het SCD2-mechanisme is echter wél ingebouwd voor toekomstige mutaties.

---

### DIM_VESTIGING (SCD Type 1)

**ETL-bron:** geen apart CSV — vaste waarde op basis van projectcontext (WannaBike HQ, Seattle).

| Doelkolom | Datatype | Bron / Waarde | Toelichting |
|---|---|---|---|
| VestigingSK | INT IDENTITY | Gegenereerd (waarde: 1) | Surrogate key, PK |
| VestigingNaam | VARCHAR(100) | `'WannaBike Hoofdvestiging'` | Vaste waarde |
| Stad | VARCHAR(100) | `'Seattle'` | Vaste waarde (uit BPM-projectcontext) |
| Staat | VARCHAR(100) | `'Washington'` | Vaste waarde |

> DIM_VESTIGING bevat één rij. Alle FK-referenties in de feittabellen verwijzen naar VestigingSK = 1.

---

### DIM_VOERTUIG (SCD Type 1)

**ETL-bron:** HumanResources_Employee.csv (LicensePlateNumber, EV, BusinessEntityID), gefilterd op Washington-medewerkers.

| Doelkolom | Datatype | Bronkolom / Transformatieregel | Toelichting |
|---|---|---|---|
| VoertuigSK | INT IDENTITY | Gegenereerd | Surrogate key, PK |
| Kenteken | VARCHAR(20) | HumanResources_Employee.LicensePlateNumber | Natuurlijke sleutel; uniek per medewerker |
| IsElektrisch | BIT | HumanResources_Employee.EV; `1` → 1, `0` → 0 | 1 = elektrisch, 0 = fossiel |

> **NULL-kentekens:** 14 medewerkers hebben LicensePlateNumber = NULL → geen rij in DIM_VOERTUIG. Omdat deze medewerkers niet voorkomen in HumanResources_ParkingLot, tellen ze automatisch niet mee voor de 3-dagenregel.

> **SCD Type 1:** bij correctie van kenteken of EV-waarde wordt de bestaande rij overschreven (geen historiek bewaard). Julian bevestigde: EV-veld is stabiel gedurende de gehele pilot.

---

### FEIT_DEELNAME_MAAND

**ETL-bronnen:** HumanResources_EcoBonus.csv + HumanResources_Employee.csv + Person_Address.csv (Washington-filter)

**Granulariteit:** één rij per Washington-medewerker per kalendermaand (jan 2024 – dec 2025)

| Doelkolom | Datatype | Bronkolom / Transformatieregel | Toelichting |
|---|---|---|---|
| DatumSK | INT | Lookup op DIM_DATUM via eerste dag van maand (YYYYMM01) | FK, PK-component |
| MedewerkerSK | INT | Lookup op DIM_MEDEWERKER (MedewerkerID = BusinessEntityID, MedewerkerstypeIsActueel = 1) | FK, PK-component |
| VestigingSK | INT | Vaste waarde: 1 (WannaBike HQ) | FK naar DIM_VESTIGING |
| IsActiefDeelnemer | BIT | `1` als medewerker in HumanResources_EcoBonus actief is in die maand: StartDate ≤ 1e dag maand AND (EndDate > 1e dag maand OR EndDate IS NULL) | Teller KPI 1 |
| IsInAanmerking | BIT | `1` als: (a) vast (SalariedFlag=True) AND HireDate ≤ 1e dag maand AND maand ≥ 2024-01; of (b) flex (SalariedFlag=False) AND HireDate ≤ 1e dag maand AND maand ≥ 2025-01 | Noemer KPI 1 |

> **Composite PK:** (DatumSK, MedewerkerSK) — geen afzonderlijke surrogate PK nodig.

> **Structurele breuk jan 2025:** flexwerkers tellen mee in IsInAanmerking vanaf 2025-01-01. Dit vergroot de noemer structureel → schijnbare daling van KPI 1. Annoteren in alle tijdreeksvisualisaties.

> **Bereik:** 24 maanden × aantal in aanmerking komende medewerkers (tijdsafhankelijk: 273 vaste t/m dec 2024, daarna uitgebreid met flexwerkers in Washington).

---

### FEIT_PARKEERREGISTRATIE

**ETL-bron:** HumanResources_ParkingLot.csv (na ETL-filters en deduplicatie)

**Granulariteit:** één rij per kenteken per unieke ArrivalDate (na deduplicatie op meerdere aankomsten per dag)

| Doelkolom | Datatype | Bronkolom / Transformatieregel | Toelichting |
|---|---|---|---|
| DatumSK | INT | Lookup op DIM_DATUM via ArrivalDate | FK, PK-component |
| VoertuigSK | INT | Lookup op DIM_VOERTUIG via LicensePlateNumber | FK, PK-component |
| MedewerkerSK | INT | Lookup op DIM_MEDEWERKER via EmployeeID (= BusinessEntityID, MedewerkerstypeIsActueel = 1) | FK |
| VestigingSK | INT | Vaste waarde: 1 (WannaBike HQ) | FK naar DIM_VESTIGING |
| AantalParkeerdag | INT | Vaste waarde: `1` | Meetwaarde (factless feittabel); vergemakkelijkt `SUM` in Power BI DAX |

> **Composite PK:** (DatumSK, VoertuigSK) — na deduplicatie maximaal 1 rij per kenteken per dag.

> **ETL-deduplicatie:** `GROUP BY EmployeeID, LicensePlateNumber, ArrivalDate` → 1 rij per combinatie. Medewerkers die meerdere keren per dag het terrein oprijden (bijv. lunchpauze) worden samengevat tot één niet-toegestane parkeerdag.

> **ETL-filters vóór laden (in staging-fase):**
> 1. **Niet-toegestane voertuigen (tijdsafhankelijk):** `EV = 0` (fossiel, altijd) OF (`EV = 1` EN `ArrivalDate < '2025-05-01'`) (elektrisch vóór mei 2025). Elektrische voertuigen met `ArrivalDate >= '2025-05-01'` worden uitgesloten.
> 2. `StateProvinceID = 79` → medewerker woont in Washington (via JOIN Person_BusinessEntityAddress + Person_Address)

---

## 4.3 Bron→Doel-mapping overzicht

```mermaid
flowchart LR
    subgraph Bronbestanden
        EMP["HumanResources_Employee\n(BusinessEntityID, SalariedFlag,\nHireDate, LicensePlateNumber, EV)"]
        PP["Person_Person\n(BusinessEntityID, FirstName,\nMiddleName, LastName)"]
        ECO["HumanResources_EcoBonus\n(EmployeeID, StartDate, EndDate)"]
        ADR["Person_Address +\nPerson_BusinessEntityAddress\n(StateProvinceID = 79 filter + City)"]
        PKL["HumanResources_ParkingLot\n(EmployeeID, LicensePlateNumber,\nArrivalDate)"]
    end

    subgraph Dimensies
        DIM_MED["DIM_MEDEWERKER\n(SCD Type 2)"]
        DIM_VES["DIM_VESTIGING\n(SCD Type 1 — 1 rij)"]
        DIM_VOE["DIM_VOERTUIG\n(SCD Type 1)"]
        DIM_DAT["DIM_DATUM\n(statisch gegenereerd)"]
    end

    subgraph Feiten
        FEIT_DEE["FEIT_DEELNAME_MAAND\n(KPI 1 + KPI 2)"]
        FEIT_PAR["FEIT_PARKEERREGISTRATIE\n(PPI 1)"]
    end

    EMP --> DIM_MED
    PP --> DIM_MED
    ADR --> DIM_MED
    EMP --> DIM_VOE
    ECO --> FEIT_DEE
    PKL --> FEIT_PAR

    DIM_MED --> FEIT_DEE
    DIM_VES --> FEIT_DEE
    DIM_DAT --> FEIT_DEE
    DIM_MED --> FEIT_PAR
    DIM_VES --> FEIT_PAR
    DIM_VOE --> FEIT_PAR
    DIM_DAT --> FEIT_PAR
```
