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
    <img src="../DM/assets/wannabike_logo.png" style="max-height: 90px; max-width: 260px;" />
  </div>
  <div style="border-top: 1px solid #e0e0e0; padding-top: 16px;">
    <p style="font-size: 0.82em; color: #444; font-weight: 600; margin: 0;">Portfolio kernfase Business &amp; Data Analytics</p>
  </div>
</div>

---

# Inhoudsopgave

| Nr. | Onderdeel |
|---|---|
| 1 | Inleiding en ETL-architectuur |
| 2 | Brondata verkregen |
| 3 | Gerealiseerde ETL |
| 3.1 | Stagingfase: CSV → WannaBike_Staging |
| 3.2 | Dimensies laden |
| 3.3 | Feittabellen laden |
| 4 | Sterschema gevuld — bewijs |
| 5 | Alternatieven en reflectie |
| 5.1 | Alternatieve ontwerpkeuzes |
| 5.2 | Reflectie op complexiteiten |

---

# 1. Inleiding en ETL-architectuur

Het dimensioneel model dat in het vorige rapport is ontworpen, is in deze fase technisch gerealiseerd. Dat betekent: de gegevens zijn uit de bronsystemen gehaald, bewerkt en geladen in het sterschema. Dit proces wordt Extract, Transform, Load (ETL) genoemd en is uitgevoerd met **SQL Server Integration Services (SSIS)** in Visual Studio.

## ETL-architectuur

De ETL bestaat uit **twee databases** en **tien SSIS-pakketten**:

| Database | Rol | Inhoud |
|---|---|---|
| **WannaBike_Staging** | ETL Staging Area (OLTP) | Ruwe brondata als tussenopslag vóór transformatie |
| **WannaBike_OLAP** | Data Warehouse (OLAP) | Gevuld sterschema: dimensies + feittabellen |

<div align="center">
  <sub><i>Tabel 1: ETL-architectuur — databases en rollen</i></sub>
</div>

<div align="center">
  <img src="assets/ssms_map_structuur_oltp_olap.png" width="500">

  <sub><i>Figuur 1: Structuur van de OLTP en OLAP database in SSMS</i></sub>
</div>

De ETL verloopt in drie fasen:

```
Fase 1 — Staging:   CSV-bestanden  →  WannaBike_Staging (stg_* tabellen)
Fase 2 — Dimensies: WannaBike_Staging  →  WannaBike_OLAP (DIM_* tabellen)
Fase 3 — Feiten:    WannaBike_Staging + WannaBike_OLAP  →  WannaBike_OLAP (FEIT_* tabellen)
```

De dimensies worden altijd vóór de feittabellen geladen, omdat de feittabellen surrogate keys opzoeken in de dimensies via lookup-transformaties.

---

# 2. Brondata verkregen

De brondata bestaat uit CSV-bestanden uit de **WannaBikeRaw**-dataset, aangeleverd door de opdrachtgever. De volgende bestanden zijn gebruikt:

| Bestand | Inhoud | Gebruik in ETL |
|---|---|---|
| `HumanResources_Employee.csv` | Medewerkersstamdata: EmployeeID, SalariedFlag, HireDate, LicensePlateNumber | DIM_MEDEWERKER, DIM_VOERTUIG |
| `HumanResources_EcoBonus.csv` | Deelnamestatus écobonus per medewerker: EmployeeID, StartDate, EndDate | FEIT_DEELNAME_MAAND, FEIT_DEELNAME_MAAND_V2 |
| `HumanResources_ParkingLot.csv` | Parkeerbewegingen: EmployeeID, LicensePlateNumber, ArrivalDate, ArrivalTime, DepartureDate, DepartureTime | FEIT_PARKEERREGISTRATIE |
| `Person_Person.csv` | Persoonsgegevens: BusinessEntityID, PersonType, Voornaam, Achternaam | DIM_MEDEWERKER |
| `Person_Address_Filtered.csv` | Adresgegevens: AddressID, City, StateProvinceID — gefilterde versie van `Person_Address.csv`; binaire `SpatialLocation`-kolom vooraf verwijderd omdat SSIS deze niet kan inlezen | DIM_MEDEWERKER (locatiefilter) |
| `Person_BusinessEntityAddress.csv` | Koppeling medewerker ↔ adres | DIM_MEDEWERKER |

<div align="center">
  <sub><i>Tabel 2: Bronbestanden en gebruik in ETL</i></sub>
</div>

**Datumbereik brondata:** januari 2024 – december 2025 (volledige pilotperiode)

> **Databronverificatie:** De applicatie van Hao Chen is niet gebruikt als databron. Uitsluitend de ruwe CSV-bestanden zijn ingelezen, conform de bevinding uit het BPM-rapport dat de applicatie van Hao Chen nooit extern geverifieerd is.

---

# 3. Gerealiseerde ETL

<div align="center">
  <img src="assets/ssis_master_cf.png" width="1000">

  <sub><i>Figuur 2: Control flow MASTER.dtsx — overzicht van alle ETL-pakketten</i></sub>
</div>

## 3.1 Stagingfase: CSV → WannaBike_Staging

De stagingfase laadt de ruwe CSV-bestanden onbewerkt in de staging-database. Per CSV-bestand is één SSIS-pakket aangemaakt:

| Pakket | Bron (CSV) | Doel (staging) |
|---|---|---|
| `STG_Employee.dtsx` | HumanResources_Employee.csv | stg_Employee |
| `STG_EcoBonus.dtsx` | HumanResources_EcoBonus.csv | stg_EcoBonus |
| `STG_ParkingLot.dtsx` | HumanResources_ParkingLot.csv | stg_ParkingLot |
| `STG_Person.dtsx` | Person_Person.csv | stg_Person |
| `STG_Address.dtsx` | Person_Address_Filtered.csv | stg_Address |
| `STG_BusinessEntityAddress.dtsx` | Person_BusinessEntityAddress.csv | stg_BusinessEntityAddress |

<div align="center">
  <sub><i>Tabel 3: Staging-pakketten en CSV-bronbestanden</i></sub>
</div>

Elk stagingpakket bevat één Data Flow Task met een **Flat File Source** (CSV-inlezen) en een **OLE DB Destination** (wegschrijven naar WannaBike_Staging). Zo blijft elke stap afzonderlijk controleerbaar en — indien nodig — opnieuw uitvoerbaar. Uitzondering: `STG_EcoBonus.dtsx` bevat een **Derived Column** die lege strings in de `EndDate`-kolom omzet naar NULL (`DT_DBDATE`), zodat de waarde correct als datum-NULL wordt opgeslagen in stg_EcoBonus in plaats van als lege tekst. `STG_Address.dtsx` leest `Person_Address_Filtered.csv` — een gefilterd bestand waarbij de binaire `SpatialLocation`-kolom is verwijderd omdat SSIS deze niet kan inlezen.

---

## 3.2 Dimensies laden

### DIM_DATUM

DIM_DATUM is statisch gegenereerd via een SQL-script. De tabel bevat één rij per kalenderdag voor de periode 1-1-2023 t/m 31-12-2026. De datumattributen (Jaar, Kwartaal, Maand, MaandNaam, DagVanMaand, KwartaalLabel) zijn berekend vanuit de Datum-kolom. Er is geen SSIS-pakket voor DIM_DATUM; de tabel wordt éénmalig aangemaakt en hoeft niet bijgewerkt te worden.

### DIM_VESTIGING

DIM_VESTIGING bevat één rij: de hoofdvestiging WannaBike in Seattle, Washington. De gegevens zijn handmatig ingevoerd via een SQL INSERT, omdat er geen bronbestand met vestigingsgegevens beschikbaar was. De VestigingSK is 1 en is hardcoded gebruikt in de feittabelpakketten.

### DIM_MEDEWERKER — SCD Type 2 (`DIM_MEDEWERKER.dtsx`)

DIM_MEDEWERKER is het meest complexe pakket omdat het `Medewerkerstype` (vast/flex) een **Slowly Changing Dimension Type 2** attribuut is. Bij een typewijziging wordt de oude rij afgesloten en een nieuwe rij ingevoegd, zodat historische correctheid behouden blijft voor de tijdsafhankelijke noemer van KPI 1.

**Data Flow:**

| Stap | Component | Functie |
|---|---|---|
| 1 | `SRC_STG_Employee` | Brondata uit stg_Employee (EmployeeID, SalariedFlag, HireDate) |
| 2 | `LKP_stg_Person` | Voornaam, Achternaam, Tussenvoegsel opzoeken via BusinessEntityID |
| 3 | `LKP_stg_BusinessEntityAddress` | AddressID van medewerker opzoeken |
| 4 | `LKP_stg_Address` | City en **StateProvinceID** opzoeken → Washington-filter (StateProvinceID = 79) |
| 5 | `SCD_DIM_MEDEWERKER` | SSIS SCD-wizard: vergelijkt inkomende data met bestaande DIM_MEDEWERKER rijen |
| 6 | `OLE DB Command` | UPDATE bestaande rij: `SET MedewerkerstypeGeldigTot = ?` bij typewijziging |
| 7 | `Insert Destination` | INSERT nieuwe rij met nieuwe MedewerkerstypeGeldigVanaf |

<div align="center">
  <sub><i>Tabel 4: Data Flow stappen DIM_MEDEWERKER.dtsx</i></sub>
</div>

**SCD-velden in DIM_MEDEWERKER:**

| Veld | Type | Functie |
|---|---|---|
| `MedewerkerstypeGeldigVanaf` | DATE | Startdatum geldigheid medewerkerstype (= SCD startdatum) |
| `MedewerkerstypeGeldigTot` | DATE | Einddatum geldigheid; NULL = huidige versie |
| `MedewerkerstypeIsActueel` | BIT | Berekende kolom — automatisch bijgewerkt door SQL Server: `CONVERT(bit, CASE WHEN MedewerkerstypeGeldigTot IS NULL THEN 1 ELSE 0 END)`; niet door ETL beheerd |

<div align="center">
  <sub><i>Tabel 5: SCD Type 2 velden DIM_MEDEWERKER</i></sub>
</div>

**SalariedFlag → Medewerkerstype transformatie:**
De ERP-bronkolom `SalariedFlag` bevat "True"/"False" (tekst). De ETL transformeert dit naar "vast" (SalariedFlag = True) of "flex" (SalariedFlag = False).

**Washington State filter:**
Niet alle 290 medewerkers zijn in aanmerking voor de écobonus-pilot. Via een lookup op stg_Address wordt het woonadres van elke medewerker opgehaald. Alleen medewerkers met StateProvinceID = 79 (Washington State) worden geladen in DIM_MEDEWERKER.

<div align="center">
  <img src="assets/ssis_dim_medewerker_df.png" width="1000">

  <sub><i>Figuur 3: Data Flow DIM_MEDEWERKER.dtsx</i></sub>
</div>

### DIM_VOERTUIG — SCD Type 1 (`DIM_VOERTUIG.dtsx`)

DIM_VOERTUIG laadt de kentekengegevens uit stg_Employee (LicensePlateNumber + EV-veld). Vóór het laden wordt via een **Conditional Split** (`Filter Kenteken`) gefilterd: alleen rijen met een niet-null en niet-leeg `LicensePlateNumber` worden doorgelaten (`!ISNULL(LicensePlateNumber) && LicensePlateNumber != ""`). Medewerkers zonder geregistreerd kenteken worden niet opgenomen in DIM_VOERTUIG, wat de ≤ 290 rijen verklaart.

De implementatie werkt als TRUNCATE + volledig herladen: vóór de dataflow wordt `DIM_VOERTUIG` leeggemaakt, waarna alle geldige rijen opnieuw worden ingevoegd. Het EV-veld (uit stg_Employee) wordt via een Derived Column omgezet naar `IsElektrisch` (BIT): `(DT_BOOL)EV`. Dit veld wordt later in FEIT_PARKEERREGISTRATIE gebruikt voor het tijdsafhankelijke fossiel/elektrisch-filter.

<div align="center">
  <img src="assets/ssis_dim_voertuig_df.png" width="1000">

  <sub><i>Figuur 4: Data Flow DIM_VOERTUIG.dtsx</i></sub>
</div>

---

## 3.3 Feittabellen laden

### FEIT_DEELNAME_MAAND_V2 (`DIM_FEIT_DEELNAME_MAAND_V2.dtsx`)

**Laadstrategie:** volledige herlaad (TRUNCATE + reload). Vóór elke laadronde wordt de tabel leeggemaakt via een **SQL TRUNCATE**-taak, waarna alle rijen opnieuw worden berekend. Incrementeel laden is voor deze feittabel niet noodzakelijk: de pilotperiode beslaat maximaal 24 maanden met circa 290 medewerkers (~7.000 rijen), waardoor een volledige herlaad in seconden verloopt.

**Data Flow:**

De logica is opgebouwd uit afzonderlijke SSIS-componenten — elke stap is visueel zichtbaar en individueel testbaar in de Data Flow.

| Stap | Component | Functie |
|---|---|---|
| 1 | `SRC_DIM_DATUM` | Leest alle datums uit DIM_DATUM (WannaBike_OLAP) |
| 2 | `SPL_FilterMaandStart` | Filtert op eerste dag van de maand én pilotperiode: `DATEPART("day", Datum) == 1 && Datum >= "2024-01-01" && Datum <= "2025-12-31"` |
| 3 | `DRV_JoinKey_DATUM` | Voegt constante JoinKey = 1 toe — nodig voor de cross join in stap 6 |
| 4 | `SRC_DIM_MEDEWERKER` | Leest alle medewerkerversies uit DIM_MEDEWERKER, inclusief historische SCD2-rijen |
| 5 | `DRV_JoinKey_Medewerker` | Voegt constante JoinKey = 1 toe — zelfde sleutel als stap 3 voor cross join |
| 6 | `MRG_CrossJoin` | Cross join op JoinKey: koppelt elke kalendermaand aan elke medewerkerversie — genereert alle combinaties |
| 7 | `SPL_SCD2Range_GeldigeVersie` | Filtert: alleen rijen waarbij `Datum >= MedewerkerstypeGeldigVanaf` én `Datum <= MedewerkerstypeGeldigTot` (of NULL) — selecteert de juiste SCD2-versie per maand |
| 8 | `DRV_IsInAanmerking` | Berekent `IsInAanmerking`: vast ≥ 2024-01-01 → 1; flex ≥ 2025-01-01 → 1; anders 0 |
| 9 | `SRC_STG_EcoBonus` | Leest deelnamestatus uit stg_EcoBonus (WannaBike_Staging) — rechterinvoer voor Merge Join in stap 10 |
| 10 | `Merge Join` | LEFT JOIN op MedewerkerID: koppelt EcoBonus-deelnameperioden aan medewerker-maandcombinaties |
| 11 | `DRV_RangeMatch` | Berekent `RangeMatch`: 0 als EmployeeID NULL is; anders 1 als Datum binnen de EcoBonus-deelnameperiode valt (range = `StartDate → EndDate` uit stg_EcoBonus) |
| 12 | `AGG_BepaalActieveDeelname` | Aggregeert per MedewerkerSK + DatumSK: `MAX(RangeMatch)` = IsActiefDeelnemer; group by voor MedewerkerSK, DatumSK en IsInAanmerking |
| 13 | `DRV_VestigingSK` | VestigingSK = 1 (hardcoded — één vestiging) |
| 14 | `DES_FEIT_DEELNAME_MAAND_V2` | Schrijft naar FEIT_DEELNAME_MAAND_V2 |

**SCD2 selectie als SSIS-component:** stap 7 (`SPL_SCD2Range_GeldigeVersie`) implementeert de SCD2 range check die in de T-SQL versie via een `BETWEEN`-join wordt gedaan. De cross join in stap 6 genereert alle maand-medewerkerversiecombinaties; stap 7 filtert hieruit alleen de combinaties waarbij de maanddatum valt binnen de geldigheidsperiode van de betreffende dimensierij. Zo verwijst de MedewerkerSK in de feittabel altijd naar het medewerkerstype dat in die specifieke maand van toepassing was.

<div align="center">
  <img src="assets/ssis_feit_deelname_maand_v2_df_part1.png" width="1000">

  <sub><i>Figuur 5a: Data Flow DIM_FEIT_DEELNAME_MAAND_V2.dtsx — deel 1</i></sub>
</div>

<div align="center">
  <img src="assets/ssis_feit_deelname_maand_v2_df_part2.png" width="1000">

  <sub><i>Figuur 5b: Data Flow DIM_FEIT_DEELNAME_MAAND_V2.dtsx — deel 2</i></sub>
</div>

> **Aanvullende implementatie — FEIT_DEELNAME_MAAND (`FEIT_DEELNAME_MAAND.dtsx`):** dezelfde logica is eerder ook gerealiseerd als één SQL-query via een OLE DB Source. De volledige transformatielogica — cross-database JOIN op DIM_DATUM en DIM_MEDEWERKER, SCD2 range join en EcoBonus-koppeling — zit geconcentreerd in één query die beide databases benadert (`WannaBike_OLAP` en `WannaBike_Staging`).
>
> ```sql
> SELECT
>     D.DatumSK,
>     DM.MedewerkerSK,
>     CASE
>         WHEN DM.Medewerkerstype = 'vast' AND D.Datum >= '2024-01-01' THEN 1
>         WHEN DM.Medewerkerstype = 'flex' AND D.Datum >= '2025-01-01' THEN 1
>         ELSE 0
>     END AS IsInAanmerking,
>     CASE
>         WHEN EB.EmployeeID IS NOT NULL THEN 1
>         ELSE 0
>     END AS IsActiefDeelnemer
> FROM WannaBike_OLAP.dbo.DIM_DATUM D
> JOIN WannaBike_OLAP.dbo.DIM_MEDEWERKER DM
>     ON D.Datum BETWEEN DM.MedewerkerstypeGeldigVanaf
>                    AND ISNULL(DM.MedewerkerstypeGeldigTot, '9999-12-31')
> LEFT JOIN WannaBike_Staging.dbo.stg_EcoBonus EB
>     ON EB.EmployeeID = DM.MedewerkerID
>     AND D.Datum >= EB.StartDate
>     AND (EB.EndDate IS NULL OR D.Datum < EB.EndDate)
> WHERE DAY(D.Datum) = 1
>   AND D.Datum BETWEEN '2024-01-01' AND '2025-12-31'
> ```

<div align="center">
  <img src="assets/ssis_feit_deelname_maand.png" width="1000">

  <sub><i>Figuur 6: Data Flow FEIT_DEELNAME_MAAND.dtsx</i></sub>
</div>

---

### FEIT_PARKEERREGISTRATIE (`FEIT_PARKEERREGISTRATIE.dtsx`)

**Laadstrategie:** incrementeel laden via `@LastLoadDate`. Bij elke laadronde bepaalt een `SQL_GetLastLoadDate`-taak de meest recente al geladen datum:

```sql
SELECT ISNULL(MAX(D.Datum), '2000-01-01')
FROM FEIT_PARKEERREGISTRATIE F
JOIN DIM_DATUM D ON F.DatumSK = D.DatumSK
```

Alleen parkeerregistraties na deze datum worden vervolgens ingelezen uit stg_ParkingLot.

**Data Flow (stap voor stap):**

| Stap | Component | Functie |
|---|---|---|
| 1 | `SRC_ParkingLot` | `SELECT EmployeeID, LicensePlateNumber, ArrivalDate FROM stg_ParkingLot WHERE ArrivalDate > @LastLoadDate` |
| 2 | `SRT_Deduplicatie` | Sort op (LicensePlateNumber, ArrivalDate) met **EliminateDuplicates = True** → één rij per kenteken per dag |
| 3 | `LKP_DIM_VOERTUIG` | Lookup Kenteken → VoertuigSK + **IsElektrisch** |
| 4 | `SPL_fossiel` | Conditional Split: scheidt niet-toegestane van toegestane registraties |
| 5 | `LKP_DIM_DATUM` | Lookup ArrivalDate → DatumSK |
| 6 | `LKP_DIM_MEDEWERKER` | Lookup EmployeeID → MedewerkerSK |
| 7 | `DRV_VestigingSK` | VestigingSK = 1 (hardcoded) |
| 8 | `DST_FEIT_PARKEERREGISTRATIE` | INSERT in FEIT_PARKEERREGISTRATIE |

<div align="center">
  <sub><i>Tabel 6: Data Flow stappen FEIT_PARKEERREGISTRATIE.dtsx</i></sub>
</div>

**SPL_fossiel — Tijdsafhankelijk niet-toegestaan filter:**

De Conditional Split `SPL_fossiel` implementeert de business rule voor PPI 1. Niet-toegestaan parkeren is tijdsafhankelijk:
- Fossiele voertuigen: altijd niet-toegestaan
- Elektrische voertuigen: niet-toegestaan **vóór mei 2025** (elektrische auto's werden pas per mei 2025 als duurzaam erkend in de écobonus-regeling)

De SSIS-expressie:

```
IsElektrisch == FALSE || (IsElektrisch == TRUE && ArrivalDate < (DT_DBDATE)"2025-05-01")
```

Registraties die aan deze conditie voldoen, gaan via output **"Fosiel"** naar de volgende stap. Elektrische voertuigen vanaf mei 2025 gaan via de default output **"Elektrisch"** en worden genegeerd (niet geladen).

> **Aandachtspunt implementatie:** In SSIS moeten boolean-waarden worden vergeleken met `== TRUE` / `== FALSE`, niet met `== 1` / `== 0`. Het gebruik van integer-vergelijking veroorzaakt een incompatibiliteitsfout (DT_BOOL ≠ DT_I4).

<div align="center">
  <img src="assets/ssis_feit_parkeerregistratie_df.png" width="1000">

  <sub><i>Figuur 7: Data Flow FEIT_PARKEERREGISTRATIE.dtsx</i></sub>
</div>

---

# 4. Sterschema gevuld — bewijs

<div align="center">
  <img src="assets/ssis_master_cf_groen.png" width="1000">

  <sub><i>Figuur 8: MASTER.dtsx succesvol uitgevoerd — alle pakketten groen</i></sub>
</div>

Na uitvoering van alle ETL-pakketten is het sterschema in WannaBike_OLAP gevuld:

| Tabel | Aantal rijen | Toelichting |
|---|---|---|
| `DIM_DATUM` | 1.461 | Alle dagen 1-1-2023 t/m 31-12-2026 |
| `DIM_VESTIGING` | 1 | Één hoofdvestiging Seattle, Washington |
| `DIM_MEDEWERKER` | ≥ 1 rij per medewerker | SCD Type 2: medewerkers met typewijziging hebben meerdere rijen |
| `DIM_VOERTUIG` | ≤ 290 | Één voertuig per medewerker (conform brondata) |
| `FEIT_DEELNAME_MAAND` | 24 maanden × in aanmerking komende medewerkers | Pilotperiode jan 2024 – dec 2025 |
| `FEIT_PARKEERREGISTRATIE` | **98.614** | Na deduplicatie en tijdsafhankelijk EV-filter |

<div align="center">
  <sub><i>Tabel 7: Rijen per tabel na ETL-uitvoering</i></sub>
</div>

**Verificatie FEIT_PARKEERREGISTRATIE:** van de 99.746 bronrijen worden:
- 95.352 fossiele registraties altijd geladen
- 4.394 elektrische registraties: vóór mei 2025 geladen, vanaf mei 2025 uitgesloten
- Na deduplicatie (meerdere scans per dag → één rij per kenteken per dag): **98.614 rijen**

**Verificatie PPI 1 — nalevingspercentage 3-dagenregel:**

| Maand | Nalevings­percentage | Status |
|---|---|---|
| Februari 2024 | **75,0%** | Risico (< 90%) |
| Januari 2025 | 97,0% | Voldoende |
| Februari 2025 | 98,8% | Voldoende |
| Overige maanden | ≥ 99% | Voldoende |

<div align="center">
  <sub><i>Tabel 8: Verificatie PPI 1 — nalevingspercentage per maand</i></sub>
</div>

> Februari 2024 toont een afwijking van 75% — dit is het gevolg van het meenemen van elektrische voertuigen vóór mei 2025 als niet-toegestaan.
---

# 5. Alternatieven en reflectie

## 5.1 Alternatieve ontwerpkeuzes

Bij de ETL-implementatie zijn op een aantal punten keuzes gemaakt waarbij een alternatieve aanpak denkbaar was. De voornaamste worden hieronder uitgelegd.

### A — SCD Type 1 vs. Type 2 voor DIM_MEDEWERKER

| | Gekozen: SCD Type 2 | Alternatief: SCD Type 1 |
|---|---|---|
| **Werking** | Bij typewijziging: nieuwe rij; historiek bewaard | Bij typewijziging: bestaande rij overschrijven |
| **Voordeel** | Tijdsafhankelijke noemer KPI 1 correct berekend | Eenvoudiger implementatie |
| **Nadeel** | Complexere ETL (SCD-wizard + OLE DB Command) | Historisch medewerkerstype onherstelbaar verloren |
| **Reden keuze** | Zonder historiek is KPI 1 vóór januari 2025 incorrect: flexwerkers zouden retroactief meetellen in de noemer terwijl ze pas vanaf januari 2025 in aanmerking kwamen | — |

<div align="center">
  <sub><i>Tabel 9: Alternatief A — SCD Type 1 vs. Type 2 voor DIM_MEDEWERKER</i></sub>
</div>

### B — TRUNCATE vs. incrementeel laden voor FEIT_DEELNAME_MAAND

| | Gekozen: TRUNCATE + herlaad | Alternatief: incrementeel |
|---|---|---|
| **Werking** | Tabel leeg; alle rijen opnieuw berekend | Alleen nieuwe/gewijzigde maanden bijwerken |
| **Voordeel** | Eenvoudig; altijd consistent met brondata | Sneller bij grote datasets |
| **Nadeel** | Alle 24 maanden × medewerkers worden elke keer herberekend | Als brondata voor een al geladen maand achteraf wordt gecorrigeerd (bijv. een verkeerde EcoBonus-startdatum), blijft de onjuiste waarde in de feittabel staan; extra logica nodig om zulke historische wijzigingen te detecteren |
| **Reden keuze** | De pilotperiode is beperkt (24 maanden), dus herlaad is snel. Incrementeel laden zou vereisen dat retroactieve bronwijzigingen worden gedetecteerd, wat extra complexiteit oplevert zonder significant tijdsvoordeel | — |

<div align="center">
  <sub><i>Tabel 10: Alternatief B — TRUNCATE vs. incrementeel voor FEIT_DEELNAME_MAAND</i></sub>
</div>

### C — Incrementeel vs. volledig laden voor FEIT_PARKEERREGISTRATIE

| | Gekozen: incrementeel (@LastLoadDate) | Alternatief: TRUNCATE + herlaad |
|---|---|---|
| **Werking** | Alleen nieuwe parkeerregistraties laden | Elke keer alle 98.614 rijen opnieuw laden |
| **Voordeel** | Efficiënt; schaalbaar bij groeiende dataset | Altijd volledig consistent |
| **Nadeel** | Bij wijziging van een ETL-regel is handmatige TRUNCATE vereist | Langere laadtijd |
| **Reden keuze** | Parkeerdata is immutable (eenmaal geregistreerd, nooit gewijzigd). Incrementeel laden volstaat voor normale situaties. Bij aanpassing van de filterregel voor elektrische voertuigen was een eenmalige handmatige TRUNCATE nodig om de nieuwe regel toe te passen op historische data | — |

<div align="center">
  <sub><i>Tabel 11: Alternatief C — incrementeel vs. TRUNCATE voor FEIT_PARKEERREGISTRATIE</i></sub>
</div>

### D — Hardcoded VestigingSK vs. lookup

| | Gekozen: hardcoded VestigingSK = 1 | Alternatief: lookup op DIM_VESTIGING |
|---|---|---|
| **Werking** | Derived Column `(DT_I4)1` in beide feittabelpakketten | Lookup AddressID → VestigingSK |
| **Voordeel** | Eenvoudig; geen foutgevoelig lookup-pad | Flexibeler bij uitbreiding naar meerdere vestigingen |
| **Nadeel** | Bij uitbreiding naar meerdere vestigingen: aanpassing ETL vereist | Extra lookup-stap |
| **Reden keuze** | De pilot is uitsluitend voor de hoofdvestiging Washington. Er is geen bronkolom beschikbaar die per parkeerregistratie of deelname de vestiging aangeeft | — |

<div align="center">
  <sub><i>Tabel 12: Alternatief D — hardcoded VestigingSK vs. lookup</i></sub>
</div>

---

## 5.2 Reflectie op complexiteiten

### Input-complexiteiten

**Twee losgekoppelde bronsystemen:** het ERP (CSV-bestanden) en de parkeerdataregistratie zijn niet gekoppeld. Dit is de root cause die in het BPM-rapport is vastgesteld. Het Data Warehouse overbrugt deze kloof, maar de ETL moet zelf de verbinding leggen via EmployeeID en LicensePlateNumber als gemeenschappelijke sleutels.

**Niet-uniforme brondata:** de CSV-bestanden gebruiken deels string-kolommen voor velden die eigenlijk booleans of datums zijn (bijv. SalariedFlag als tekst "True"/"False", ArrivalDate als string in STG_ParkingLot). Dit vereist typeconversies in de ETL.

**Ontbrekende medewerkers:** 14 van de 290 medewerkers komen nooit voor in ParkingLot. Dit is geen datafout maar normaal gedrag (duurzaam forenzen of thuiswerken). In FEIT_PARKEERREGISTRATIE verschijnen zij simpelweg niet — er zijn geen registraties om te laden. In FEIT_DEELNAME_MAAND worden alle 290 medewerkers opgenomen via de cross join met DIM_MEDEWERKER, ongeacht of zij ooit parkeren.

### ETL-complexiteiten

**Tijdsafhankelijk EV-filter:** de business rule voor PPI 1 is niet statisch — elektrische voertuigen zijn vóór mei 2025 niet-toegestaan en erna wel. Dit vereist een Conditional Split met een datum-expressie, wat in SSIS extra aandacht vereist voor datatypes (DT_DBDATE vs. string, DT_BOOL-vergelijking).

**SCD Type 2 met SSIS-wizard:** de SSIS SCD-wizard genereert een complexe dataflow met meerdere outputs (nieuwe rijen, gewijzigde rijen, ongewijzigde rijen). Het afsluiten van de oude rij (`MedewerkerstypeGeldigTot` invullen) vereist een aparte OLE DB Command-stap naast de normale Insert Destination. Dit maakt de dataflow moeilijker te doorgronden zonder documentatie.

**SSIS package-variabelen:** de SCD Wizard vereist een pakketvariabele `@[User::ETLDatum]` (DateTime) voor het vastleggen van de geldigheidsperiode bij typewijzigingen in DIM_MEDEWERKER. Het doorgeven van een waarde vanuit de Control Flow naar de Data Flow via een pakketvariabele is een SSIS-specifiek concept dat niet intuïtief is: de variabele moet expliciet op pakketniveau worden aangemaakt en gekoppeld worden aan de SCD Wizard-configuratie.

**Cross-database query in FEIT_DEELNAME_MAAND:** de bronquery voor FEIT_DEELNAME_MAAND benadert zowel WannaBike_OLAP (voor DIM_DATUM en DIM_MEDEWERKER) als WannaBike_Staging (voor stg_EcoBonus). Dit is functioneel correct maar creëert een koppeling tussen de twee databases, wat bij een productie-omgeving op afzonderlijke servers problemen kan geven.

**DT_BOOL-vergelijking in SSIS:** boolean-waarden in SSIS (DT_BOOL) kunnen niet vergeleken worden met integers. De expressie `IsElektrisch == 0` geeft een incompatibiliteitsfout; correct is `IsElektrisch == FALSE`. Dit is een niet-intuïtief gedrag van de SSIS-expressietaal.

### DWH-complexiteiten

**Structurele breuk januari 2025:** de instroom van flexwerkers per januari 2025 vergroot de noemer van KPI 1 structureel. Dit is geen datafout maar een beleidswijziging. De SCD Type 2-implementatie en de tijdsafhankelijke `IsInAanmerking`-logica zorgen ervoor dat deze breuk correct wordt weergegeven in de rapportages. Zonder SCD Type 2 zou de breuk niet zichtbaar zijn.

**Interpretatie niet-toegestaan parkeren:** de definitie van "niet-toegestaan" was aanvankelijk onduidelijk voor elektrische voertuigen vóór mei 2025. Op basis van de memo ("elektrische auto's toegestaan per mei 2025") en in afstemming met de opdrachtgever is gekozen voor de volgende interpretatie: elektrische voertuigen vóór mei 2025 tellen mee als niet-toegestaan. Deze keuze had directe gevolgen voor de ETL (TRUNCATE + herlaad van FEIT_PARKEERREGISTRATIE) en de PPI 1-uitkomst (februari 2024: 75%).

