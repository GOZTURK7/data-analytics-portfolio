# 2. Brononderzoek

Het brononderzoek inventariseert welke bronsystemen de gegevens leveren die nodig zijn voor het dimensioneel model, en hoe de bronkolommen koppelen aan de entiteiten uit het conceptueel gegevensmodel (ERD). De bevindingen zijn gebaseerd op directe analyse van de aangeleverde bronbestanden (map `WannaBikeRaw_tm12-2025`) en op schriftelijke verificatie met de bronhouder (Julian, WannaBike IT).

---

## 2.1 Bronsystemen

Het écobonus-proces maakt gebruik van twee afzonderlijke bronsystemen die **niet aan elkaar zijn gekoppeld**. Dit is de technische root cause die in het BPM-rapport is vastgesteld (Ishikawa-diagram). Voor het Data Warehouse worden beide bronnen afzonderlijk ingelezen via de ETL-pipeline.

| Bronsysteem | Type | Beheerder | Inhoud |
|---|---|---|---|
| **ERP (AdventureWorks)** | Relationele database — aangeleverd als .csv-exports | WannaBike IT | Medewerkersstamdata, vestigingen, deelnamestatus, voertuigregistratie, aanwezigheidsregistratie, afstandsgegevens |
| **Beveiligingsdienst** | Geconsolideerd .csv-bestand (jaarlijks) | Externe beveiligingsdienst | Dagelijkse kentekenregistraties op het bedrijfsparkeerterrein |

> **Opmerking:** De beveiligingsdienst leverde voorheen maandelijkse bestanden (`WB_ParkingReg*.csv`). Vanaf de definitieve aanlevering (`WannaBikeRaw_tm12-2025`) is dit één geconsolideerd bestand: `HumanResources_ParkingLot.csv`, met datumbereik januari 2024 – december 2025.

---

## 2.2 Bronbestanden en kolommen

### ERP-bestanden

#### HumanResources_Employee.csv
Bevat medewerkersstamdata inclusief voertuigregistratie voor de pilot.

| Kolom | Type | Gebruik in DM |
|---|---|---|
| BusinessEntityID | Getal | Primaire sleutel; = MedewerkerID in DIM_MEDEWERKER. Koppelt ook naar Person_Person.BusinessEntityID (namen) |
| NationalIDNumber | Tekst | Niet gebruikt |
| SalariedFlag | VARCHAR (`True`/`False`) | `True` = vast, `False` = flex → Medewerkerstype in DIM_MEDEWERKER (**bevestigd Julian**) |
| HireDate | Datum | DIM_MEDEWERKER (DatumInDienst) |
| CurrentFlag | VARCHAR (`True`/`False`) | ETL-filter: alleen `True` laden (actieve medewerkers) |
| LicensePlateNumber | Tekst | Kenteken → DIM_VOERTUIG. **14 medewerkers hebben geen kenteken (NULL)** |
| EV | INT (0/1) | `1` = elektrisch, `0` = fossiel → DIM_VOERTUIG.IsElektrisch. **Actueel veld — geen wijzigingen tijdens pilot** (**bevestigd Julian**) |
| EcoBonus | VARCHAR (`True`/`False`) | Onbetrouwbaar voor historiek (zie §2.4). Niet gebruiken als primaire bron. |

> **Let op:** naamvelden (Voornaam, Achternaam) zijn **niet aanwezig** in HumanResources_Employee — zie Person_Person.csv hieronder.

> **Afwijking van IA ERD:** Het IA ERD modelleerde VOERTUIG als aparte entiteit met 1:N-relatie (medewerker → voertuigen). In de brondata bevat HumanResources_Employee één kenteken per medewerker. Julian heeft bevestigd: **1 medewerker = maximaal 1 voertuig**. DIM_VOERTUIG wordt dan ook gevuld vanuit deze tabel, niet vanuit een aparte voertuigtabel.

---

#### Person_Person.csv
Bevat persoonsgegevens inclusief naamvelden en personeelstype.

| Kolom | Type | Gebruik in DM |
|---|---|---|
| BusinessEntityID | Getal | Join-sleutel naar HumanResources_Employee |
| PersonType | Tekst | `EM` = vaste medewerker (273×), `SP` = SalesRep (17×). **Geen eligibility-filter** (zie §2.4 bevinding B16) |
| FirstName | Tekst | DIM_MEDEWERKER.Voornaam |
| MiddleName | Tekst | DIM_MEDEWERKER.Tussenvoegsel (NULL → lege string) |
| LastName | Tekst | DIM_MEDEWERKER.Achternaam |

---

#### HumanResources_EcoBonus.csv
Bevat de deelnamegeschiedenis per medewerker aan het écobonus-programma.

| Kolom | Type | Gebruik in DM |
|---|---|---|
| EmployeeID | Getal | FK → DIM_MEDEWERKER |
| StartDate | Datum | Altijd de 1e van de maand — begin deelname |
| EndDate | Datum | Altijd de 1e van de maand; leeg = nog actief deelnemer |

> Bron voor `IsActiefDeelnemer` in FEIT_DEELNAME_MAAND. Samen met HumanResources_Employee en HumanResources_ParkingLot de drie leidende bestanden voor KPI/PPI (bevestigd Julian).

---

#### Person_Address.csv + Person_BusinessEntityAddress.csv
Bevatten de woonadressen van medewerkers, inclusief staat (State).

| Gebruik | Toelichting |
|---|---|
| **Eligibility-filter** | Medewerkers met woonadres in **Washington State** zijn in aanmerking komend voor de pilot. SalesReps en andere medewerkers buiten Washington (ook Europa) zijn uitgesloten. **Bevestigd door Julian: gebruik `Person_Address` als locatiefilter.** |
| Koppeling | `Person_BusinessEntityAddress` koppelt EmployeeID aan AddressID |

> **Kritisch voor ETL:** ParkingLot registreert alle voertuigen op het terrein, inclusief niet-in aanmerking komende medewerkers (bijv. SalesReps die tijdelijk in Seattle zijn). De ETL moet filteren op Washington-woonadres.

---

#### Person_Distances.csv
Bevat de afstand van elk woonadres tot WannaBike HQ.

| Kolom | Toelichting |
|---|---|
| AddressID | FK → Person_Address |
| Beeline | Vogelvluchtafstand (km) |
| Road | Wegafstand (km) |

> Buiten de scope van KPI 1, KPI 2 en PPI 1. Relevant voor toekomstige DW-uitbreiding: bonusberekening ($0,25 per duurzame rijmijl).

---

#### HumanResources_AttendanceRegistration.csv
Registreert dagelijkse aanwezigheid per medewerker (AtWork 0/1) en afwezigheidsreden.

| Kolom | Toelichting |
|---|---|
| EmployeeID | FK → medewerker |
| Date | Datum van aanwezigheid |
| AtWork | 1 = aanwezig, 0 = afwezig |
| Reason | 1 = Sick, 2 = Vacation, 3 = BusinessTrip (bron: HumanResources_AbsenceReason.csv) |

> **Niet nodig voor KPI 1, KPI 2 of PPI 1** (bevestigd Julian). Afwezige medewerkers parkeren niet → tellen automatisch niet mee voor de 3-dagenregel. Aanvullende bron, buiten scope van dit DM.

---

#### HumanResources_AbsenceReason.csv
Opzoektabel voor Reason-codes in AttendanceRegistration.

| ReasonID | Betekenis |
|---|---|
| 1 | Sick (ziek) |
| 2 | Vacation (vakantie) |
| 3 | BusinessTrip (zakenreis) |

---

### Beveiligingsdienst-bestand

#### HumanResources_ParkingLot.csv
Bevat alle parkeerregistraties op het WannaBike-terrein voor de volledige pilotperiode.

| Kolom | Type | Gebruik in DM |
|---|---|---|
| EmployeeID | Getal | FK → DIM_MEDEWERKER (direct beschikbaar) |
| LicensePlateNumber | Tekst | FK → DIM_VOERTUIG |
| ArrivalDate | Datum | **Gebruikte parkeerdag** → DIM_DATUM |
| ArrivalTime | Tijd | Niet gebruikt in DM (granulariteit = dag) |
| DepartureDate | Datum | Niet gebruikt |
| DepartureTime | Tijd | Niet gebruikt |

> **Datumbereik:** 2024-01-02 t/m 2025-12-30 — volledig pilotbereik beschikbaar (99.746 rijen).

> **Kritisch — dubbele ETL-filters verplicht:**
> 1. `EV = FALSE` → alleen fossiele voertuigen (4.394 EV-rijen aanwezig in bestand)
> 2. Medewerker woont in Washington State → via `Person_Address` join

---

## 2.3 Koppeling bronkolommen → ERD-entiteiten

| ERD-entiteit | Bronbestand(en) | Sleutelkolom(men) | Afwijking t.o.v. IA ERD |
|---|---|---|---|
| VESTIGING | Person_Address (AddressID 32522) | AddressID | Geen aparte VESTIGING-tabel in bron; WannaBike HQ is één vaste locatie |
| MEDEWERKER | HumanResources_Employee | EmployeeID | SalariedFlag vervangt tekstueel medewerkerstype |
| DEELNAME | HumanResources_EcoBonus | EmployeeID + StartDate | Kolomnamen StartDate/EndDate i.p.v. Startdatum/Einddatum |
| VOERTUIG | HumanResources_Employee | LicensePlateNumber | Geen aparte tabel; kenteken + EV-vlag zitten in Employee |
| KENTEKENREGISTRATIE | HumanResources_ParkingLot | EmployeeID + ArrivalDate | MovementID vervallen; datum gesplitst in ArrivalDate + ArrivalTime |

---

## 2.4 Beperkingen en aannames bij de brondata

| # | Beperking / Aanname | Implicatie voor ETL |
|---|---|---|
| B1 | **Eligibility via woonadres** — in aanmerking komend = woonadres in Washington State (`Person_Address`) | ETL filtert medewerkers op State = 'Washington' vóór laden in DIM_MEDEWERKER |
| B2 | **Geen personeelsmutaties tijdens pilot** — aanname: geen in/uit dienst in 2024–2025; `CurrentFlag=1` is leidend (bevestigd Julian; `EmployeeDepartmentHistory` bestaat maar is niet nodig) | CurrentFlag-filter volstaat; geen SCD Type 2 trigger op dienstverbanddatum |
| B3 | **1 voertuig per medewerker** — bevestigd Julian; IA ERD-relatie 1:N niet van toepassing | DIM_VOERTUIG krijgt maximaal 1 rij per medewerker; NULL-kentekens worden als aparte rij opgenomen (geen voertuig) |
| B4 | **EV-status actueel en stabiel** — geen wijzigingen in EV-veld tijdens pilotperiode (bevestigd Julian) | DIM_VOERTUIG SCD Type 1 volstaat; geen historiek van voertuigtype nodig |
| B5 | **ParkingLot bevat alle voertuigen** — ook EV en niet-Washington medewerkers | ETL-filters: `EV=FALSE` EN `woonadres Washington` beide verplicht |
| B6 | **Meerdere parkeerrijen per dag mogelijk** — één medewerker kan meerdere keren per dag het terrein op/af rijden | ETL dedupliceert naar 1 rij per kenteken per `ArrivalDate` via `DISTINCT(ArrivalDate)` per medewerker |
| B7 | **EcoBonus.EcoBonus-kolom (Employee) onbetrouwbaar** — medewerkers met EndDate tonen soms nog EcoBonus=True door herinstap | Gebruik uitsluitend `HumanResources_EcoBonus` (StartDate/EndDate) voor `IsActiefDeelnemer` |
| B8 | **Structurele breuk januari 2025** — instroom flexwerkers vergroot de noemer van KPI 1 | FEIT_DEELNAME_MAAND berekent `IsInAanmerking` per maand op basis van medewerkerstype én startdatum type |

---

## 2.5 Gegevenskwaliteit en verificatie

De applicatie die Hao Chen gebruikte voor de nalevingscontrole is **nooit extern geverifieerd** en wordt in dit project niet als databron gebruikt (conform BPM-rapport §1.3 en IA §PPI 1). Als primaire bronnen gelden uitsluitend:

1. `HumanResources_ParkingLot.csv` — parkeerregistraties (beveiligingsdienst)
2. `HumanResources_Employee.csv` — medewerkersstamdata inclusief voertuigtype
3. `HumanResources_EcoBonus.csv` — deelnamehistoriek (bevestigd Julian als leidende bron)

**Kwaliteitscontroles die in de ETL-staging moeten worden uitgevoerd:**

| Controle | Verwachte uitkomst |
|---|---|
| Dubbele EmployeeID per maand in ParkingLot na deduplicatie | 0 duplicaten per kenteken per dag |
| LicensePlateNumber in ParkingLot niet aanwezig in Employee | Loggen als onbekend kenteken, niet laden |
| EcoBonus StartDate vóór eerste in aanmerking komende maand | Afkappen op jan 2024 (vast) of jan 2025 (flex) |
| Washington-filter: medewerkers zonder Person_Address-koppeling | Loggen, niet laden in DIM_MEDEWERKER |
