- [Informatieanalyse -- Écobonus Pilot WannaBike](#informatieanalyse----écobonus-pilot-wannabike)
- [1. Inleiding](#1-inleiding)
- [2. Selectie van KPI's en PPI's](#2-selectie-van-kpis-en-ppis)
  - [KPI 1 — Deelnamepercentage écobonus](#kpi-1--deelnamepercentage-écobonus)
  - [KPI 2 — Maandelijkse groei van het deelnamepercentage](#kpi-2--maandelijkse-groei-van-het-deelnamepercentage)
  - [PPI 1 — Nalevingspercentage 3-dagenregel](#ppi-1--nalevingspercentage-3-dagenregel)
  - [Overzicht](#overzicht)
- [3. User Stories, Informatiebehoeften en Afgeleide Gegevens](#3-user-stories-informatiebehoeften-en-afgeleide-gegevens)
  - [3.1 User stories met informatiebehoeften en concrete gegevens](#31-user-stories-met-informatiebehoeften-en-concrete-gegevens)
  - [3.2 Acceptatiecriteria per user story](#32-acceptatiecriteria-per-user-story)
    - [PilotUS01](#pilotus01)
    - [PilotUS03](#pilotus03)
    - [PilotUS05](#pilotus05)
- [3.3 Conceptueel Gegevensmodel (ERD)](#33-conceptueel-gegevensmodel-erd)
  - [Entiteiten en attributen](#entiteiten-en-attributen)
    - [VESTIGING](#vestiging)
    - [MEDEWERKER](#medewerker)
    - [DEELNAME](#deelname)
    - [VOERTUIG](#voertuig)
    - [KENTEKENREGISTRATIE](#kentekenregistratie)
  - [Relaties](#relaties)
  - [Diagram](#diagram)
  - [Aandachtspunten voor het diagram](#aandachtspunten-voor-het-diagram)
- [4. Use Case Diagram](#4-use-case-diagram)
  - [Diagram](#diagram-1)
  - [Toelichting](#toelichting)
  - [Use Case beschrijvingen](#use-case-beschrijvingen)
    - [UC1 — Deelnamepercentage inzien (PilotUS01)](#uc1--deelnamepercentage-inzien-pilotus01)
    - [UC2 — Nalevingspercentage 3-dagenregel controleren (PilotUS05)](#uc2--nalevingspercentage-3-dagenregel-controleren-pilotus05)
    - [UC3 — Deelnametrend over tijd volgen (PilotUS03)](#uc3--deelnametrend-over-tijd-volgen-pilotus03)
- [5. Voorbeeldschermen (Mockups)](#5-voorbeeldschermen-mockups)
  - [Mockup 1 — Deelnamepercentage inzien (UC1 / PilotUS01)](#mockup-1--deelnamepercentage-inzien-uc1--pilotus01)
  - [Mockup 2 — Deelnametrend over tijd volgen (UC3 / PilotUS03)](#mockup-2--deelnametrend-over-tijd-volgen-uc3--pilotus03)
  - [Mockup 3 — Nalevingspercentage 3-dagenregel controleren (UC2 / PilotUS05)](#mockup-3--nalevingspercentage-3-dagenregel-controleren-uc2--pilotus05)
- [Bijlage — Interviewverslag](#bijlage--interviewverslag)
  - [Gespreksverslag HRM — WannaBike écobonus pilot](#gespreksverslag-hrm--wannabike-écobonus-pilot)
    - [Gesprek met Frank Oberndorff (CEO)](#gesprek-met-frank-oberndorff-ceo)
    - [Gesprek met Paula Barreto de Mattos (HRM-manager)](#gesprek-met-paula-barreto-de-mattos-hrm-manager)


# Informatieanalyse -- Écobonus Pilot WannaBike

> Deelproject: HRM | Onderzoeksvraag: Is het pilotdoel (minimaal 50% duurzame deelname) daadwerkelijk behaald?

---

# 1. Inleiding

WannaBike voert een écobonus-pilot (januari 2024 – december 2025) waarbij medewerkers op
de hoofdvestiging in de staat Washington een vergoeding van $0,25 per duurzame rijmijl
ontvangen voor duurzaam woon-werkverkeer. Het centrale doel is dat minimaal 50% van de in
aanmerking komende medewerkers duurzaam reist. Uit het BPM Management Adviesrapport is
gebleken dat dit doel momenteel **niet aantoonbaar** is: het écobonus-proces is versnipperd
over niet-gekoppelde systemen, de nalevingscontrole werd uitgevoerd via een niet-geverifieerde
applicatie (Hao Chen), en de muda-analyse identificeerde transport, wachten en fouten als
dominante verspillingen. De root causes — ontbrekende ERP-koppeling en ontbrekend
gestandaardiseerd werk — maken betrouwbare pilotevaluatie onmogelijk.

Als verbetervoorstel stelt het BPM-rapport een BI-dashboard voor waarmee het management de
pilotresultaten kan inzien en beoordelen. Deze informatieanalyse
werkt dat voorstel uit: de informatiebehoefte van CEO Frank Oberndorff en HRM-manager Paula
Barreto de Mattos wordt vertaald naar functionele eisen, informatiemodellen en
voorbeeldschermen. Daarmee vormt de informatieanalyse de brug tussen de procesanalyse
(BPM) en de daadwerkelijke bouw van de BI-oplossing in een volgende fase.


---

# 2. Selectie van KPI's en PPI's

Voor de écobonus-pilot zijn twee KPI's geselecteerd die direct aansluiten op de
informatiebehoefte van de eindgebruikers (PilotUS01, PilotUS03, PilotUS05). De indicatoren
zijn rechtstreeks af te leiden uit de geselecteerde user stories.

---

## KPI 1 — Deelnamepercentage écobonus

| | |
|---|---|
| **Type** | KPI (Key Performance Indicator) |
| **Toelichting** | Dit is de centrale succesmaatstaf van de pilot. Het percentage geeft aan welk deel van de in aanmerking komende medewerkers actief deelneemt aan de écobonus-regeling. De doelstelling van de pilot is ≥ 50%. Frank Oberndorff geeft expliciet aan dit percentage te willen volgen. |
| **Rekenformule** | (Aantal actieve deelnemers / Aantal in aanmerking komende medewerkers) × 100% |
| **Streefwaarde** | ≥ 50% |
| **Databron** | ERP (deelname start-/einddatum per medewerker, medewerkerstype, vestiging) |
| **Data-update frequentie** | Maandelijks — deelname-wijzigingen worden altijd per de 1e van de maand in het ERP geregistreerd; er zijn dus geen tussentijdse mutaties binnen een maand |
| **Dashboard tijdfilters** | Week / maand / kwartaal / jaar — gebruiker kiest gewenste tijdsperiode via slicer; de onderliggende deelnamestatus per dag is af te leiden uit start-/einddatum in ERP |

> **Toelichting in aanmerking komend:** vaste medewerkers in de staat Washington op de
> hoofdvestiging (vanaf jan 2024) + flexwerkers dezelfde locatie (vanaf jan 2025).
> De noemer is daarmee tijdsafhankelijk: vóór januari 2025 telt alleen de vaste populatie mee;
> vanaf januari 2025 worden flexwerkers toegevoegd. Een Power BI-maatstaf moet dit onderscheid
> handhaven — anders wordt het percentage in 2024 kunstmatig verlaagd door een te grote noemer.

---

## KPI 2 — Maandelijkse groei van het deelnamepercentage

| | |
|---|---|
| **Type** | KPI (Key Performance Indicator) |
| **Toelichting** | PilotUS03 vraagt om inzicht in de trend over tijd: groeit het deelnamepercentage, stagneert het, of daalt het? Deze KPI maakt die beweging meetbaar als een maandelijkse verandering. Een positieve waarde betekent groei richting de 50%-doelstelling; een negatieve waarde is een signaal dat deelnemers uitstappen. Frank Oberndorff kan hiermee beoordelen of de pilot op koers ligt en wanneer de drempel voor het eerst bereikt werd. **Let op:** januari 2025 toont een structurele breuk doordat flexwerkers aan de noemer worden toegevoegd. De gemeten daling in dat maand weerspiegelt geen echte uitstroom, maar een vergrote noemer. Het dashboard markeert dit moment met een annotatie. |
| **Rekenformule** | Deelnamepercentage(maand m) − Deelnamepercentage(maand m−1) |
| **Streefwaarde** | > 0 (groeiend); bij ≥ 50% in enige maand: drempel bereikt |
| **Databron** | ERP (deelname start-/einddatum per medewerker) |
| **Data-update frequentie** | Maandelijks — deelname-wijzigingen worden altijd per de 1e van de maand in het ERP geregistreerd; een kortere periode levert geen zinvol verschil op |

---

## PPI 1 — Nalevingspercentage 3-dagenregel

| | |
|---|---|
| **Type** | PPI (Process Performance Indicator) |
| **Toelichting** | De 3-dagenregel is de gedragsregel die aan deelname is verbonden: een deelnemer mag maximaal drie keer per maand fossiel parkeren op het bedrijfsparkeerterrein. Overschrijding leidt tot inhouding van de écobonus die maand. Dit percentage meet of de geregistreerde deelname het werkelijke reisgedrag weerspiegelt — het geeft antwoord op het "daadwerkelijk" in de onderzoeksvraag. Een laag nalevingspercentage betekent dat de deelnamecijfers (KPI 1) de werkelijkheid overschatten. De berekening wordt uitgevoerd op de ruwe kentekendata van de beveiligingsdienst — de applicatie van Hao Chen wordt niet gebruikt omdat deze nooit extern is geverifieerd. |
| **Rekenformule** | (Aantal actieve deelnemers met ≤ 3 unieke dagen fossiel parkeren in de maand / Totaal aantal actieve deelnemers in die maand) × 100% — tel het aantal unieke registratiedatums per deelnemer per maand (`DISTINCTCOUNT` op `Registratiedatum`), niet het aantal registratierijen |
| **Streefwaarde** | Zo hoog mogelijk; maanden met nalevingspercentage < 90% worden als risico gemarkeerd |
| **Databron** | Kentekenregistratie Excel (beveiligingsdienst) gekruist met ERP-deelnamelijst |
| **Meetfrequentie** | Maandelijks |

---

## Overzicht

| # | Naam | Type | Streefwaarde | Databron | User story |
|---|---|---|---|---|---|
| KPI 1 | Deelnamepercentage écobonus | KPI | ≥ 50% | ERP | PilotUS01 |
| KPI 2 | Maandelijkse groei deelnamepercentage | KPI | > 0 | ERP | PilotUS03 |
| PPI 1 | Nalevingspercentage 3-dagenregel | PPI | Maximaliseren | Kentekenregistratie Excel + ERP | PilotUS05 |


---

# 3. User Stories, Informatiebehoeften en Afgeleide Gegevens

**Onderzoeksvraag:** Is het pilotdoel — minimaal 50% duurzame deelname — daadwerkelijk behaald?

**Geselecteerde user stories:** PilotUS01, PilotUS03, PilotUS05

---

## 3.1 User stories met informatiebehoeften en concrete gegevens

| User Story | Informatiebehoefte | Concrete Gegevens |
|---|---|---|
| **PilotUS01** — Als CEO wil ik het totale percentage duurzame deelname over de pilotperiode kunnen inzien, zodat ik direct kan beoordelen of het pilotdoel van minimaal 50% is behaald. | Een directe ja/nee-indicatie of de 50%-doelstelling is behaald, aangevuld met het exacte percentage op een gekozen moment. De nadruk ligt op de huidige stand — niet op de ontwikkeling ervan. | — Aantal actieve deelnemers per tijdperiode<br>— Aantal in aanmerking komende medewerkers (State of Washington, hoofdvestiging)<br>— Deelname start-/einddatum per medewerker<br>— Medewerkerstype (vast / flex)<br>— Vestiging / locatie<br>— Pilotperiode (jan. 2024 – dec. 2025)<br>— Doelstelling: 50% |
| **PilotUS03** — Als CEO wil ik het deelnamepercentage over de gehele pilotperiode kunnen volgen op verschillende tijdniveaus (maand, jaar en totaal), zodat ik kan beoordelen of en wanneer de 50%-doelstelling werd bereikt. | Inzicht in de beweging van het deelnamepercentage over de tijd: wanneer werd de 50%-drempel bereikt, hoe heeft het percentage zich ontwikkeld, en zijn er zichtbare trendbreuken door wijzigingen in de pilot (instroom flex, elektrisch toegestaan, verlenging)? | — Deelnamepercentage per kalendermaand (jan. 2024 – dec. 2025)<br>— Deelname start-/einddatum per medewerker<br>— Tijdgranulariteit: maand / jaar / totaal<br>— Sleutelmomenten: jan. 2025 (instroom flex), mei 2025 (elektrisch toegestaan), jul. 2025 (pilotverlenging)<br>— Medewerkerstype (vast / flex) |
| **PilotUS05** — Als HRM-manager wil ik kunnen zien hoeveel ingeschreven deelnemers de pilot-voorwaarden ook daadwerkelijk naleven (max. 3x fossiel per maand), zodat ik kan beoordelen of de geregistreerde deelname het werkelijke reisgedrag weerspiegelt. | Inzicht in het nalevingspercentage van de 3-dagenregel per maand: welk aandeel van de ingeschreven deelnemers heeft de fossiele parkeerlimiet niet overschreden, en bij hoeveel deelnemers is de vergoeding ingehouden. | — Kentekenregistraties per medewerker per maand (Excel beveiligingsdienst)<br>— Deelnamelijst uit ERP (start-/einddatum per medewerker)<br>— Aantal unieke fossiele parkeerdagen per deelnemer per maand<br>— Drempelwaarde: max. 3 unieke fossiele parkeerdagen per maand<br>— Maanden met inhouding van vergoeding (overtreding > 3 dagen)<br>— Medewerkerstype (vast / flex) |

---

## 3.2 Acceptatiecriteria per user story

### PilotUS01

- Een KPI card toont het deelnamepercentage: (actieve duurzame deelnemers ÷ in aanmerking komende medewerkers) × 100.
- De doelstelling van 50% is als referentielijn zichtbaar.
- De card kleurt groen bij ≥ 50%; rood bij < 50%.
- De gebruiker kan filteren op tijdperiode (maand, kwartaal, jaar).
- De noemer bevat uitsluitend medewerkers in de State of Washington op de hoofdvestiging.
- De noemer is tijdsafhankelijk: vaste medewerkers tellen mee vanaf januari 2024; flexwerkers vanaf januari 2025.

### PilotUS03

- Een line chart toont het deelnamepercentage per maand van jan. 2024 t/m dec. 2025.
- Een horizontale doellijn van 50% is zichtbaar als referentie.
- Annotaties markeren sleutelmomenten: jan. 2025 (toevoeging flex), mei 2025 (elektrisch toegestaan), jul. 2025 (pilotverlenging).
- Een slicer laat de gebruiker schakelen tussen granulariteit: maand / jaar / gehele pilotperiode.
- Op jaarniveau: KPI cards tonen het gemiddeld deelnamepercentage voor 2024 en 2025 afzonderlijk.
- Op totaalniveau: één KPI card toont het gemiddeld deelnamepercentage over de gehele pilotperiode.
- De gebruiker kan filteren op medewerkerstype (vast / flex / alle).

> **Toelichting sleutelmomenten — effect op het deelnamepercentage**
>
> De drie annotaties in de grafiek zijn niet gelijkwaardig: elk moment heeft een ander type effect op het percentage.
>
> **Januari 2025 — instroom flexwerkers:** de noemer (in aanmerking komende medewerkers) wordt groter doordat flexwerkers aan de pilot worden toegevoegd. Dit veroorzaakt een *structurele daling* van het percentage, ook als de feitelijke participatie niet afneemt. De daling weerspiegelt een rekenkundige breuk, geen uitstroom. De annotatie maakt dit zichtbaar; de KPI-maatstaf houdt hier expliciet rekening mee door de noemer tijdsafhankelijk te berekenen.
>
> **Mei 2025 — elektrische auto's toegestaan:** de noemer verandert niet. Medewerkers die al per elektrische auto kwamen, kunnen zich nu wél inschrijven — de teller kan daardoor stijgen. Dit is een *echte toename* van de duurzame deelname, veroorzaakt door een beleidsverruiming. Een stijging in mei 2025 moet dan ook worden gelezen als beleidsgedreven groei, niet als autonome gedragsverandering.
>
> **Juli 2025 — pilotverlenging:** geen structurele wijziging in noemer of teller. Het effect is gedragsmatig: deelnemers die wilden stoppen blijven mogelijk langer actief. Elke verandering in het percentage na dit moment is echte participatie.

### PilotUS05

- Een matrix toont per maand: ingeschreven deelnemers, aantal met ≤ 3 unieke fossiele parkeerdagen, nalevingspercentage.
- Conditionele opmaak markeert maanden met nalevingspercentage < 90% in oranje.
- De data combineert de kentekenregistratie (excel bedrijfsveiligheid) met de ERP-deelnamelijst.
- De gebruiker kan filteren op maand en medewerkerstype.
- Een card toont het aantal deelnemers bij wie de vergoeding is ingehouden wegens overtreding van de 3-dagenregel, uitgesplitst per maand.
- ⚠️ De berekening gebeurt rechtstreeks vanuit de ruwe kentekendata — niet vanuit de applicatie van Hao Chen, omdat deze nooit extern is geverifieerd.


---

# 3.3 Conceptueel Gegevensmodel (ERD)

> Gebaseerd op de concrete gegevens uit §3 (PilotUS01, PilotUS03, PilotUS05).
> Het model beschrijft welke gegevens nodig zijn voor het BI-dashboard en hoe ze samenhangen.

---

## Entiteiten en attributen

### VESTIGING
| Attribuut | Type | Toelichting |
|---|---|---|
| VestigingID *(PK)* | Getal | Unieke identifier |
| Naam | Tekst | Bijv. "Hoofdvestiging" |
| Stad | Tekst | Bijv. "Seattle" |
| Staat | Tekst | Bijv. "Washington" |

---

### MEDEWERKER
| Attribuut | Type | Toelichting |
|---|---|---|
| MedewerkerID *(PK)* | Getal | Unieke identifier uit ERP |
| VestigingID *(FK)* | Getal | Verwijzing naar VESTIGING |
| Voornaam | Tekst | Voornaam medewerker |
| Tussenvoegsel | Tekst | Tussenvoegsel (bijv. "van", "de"); mag leeg zijn |
| Achternaam | Tekst | Achternaam medewerker |
| Medewerkerstype | Tekst | "vast" of "flex" |
| Ingangsdatum type | Datum | Datum waarop huidig medewerkerstype inging |
| Datum in dienst | Datum | Startdatum dienstverband — bepaalt vanaf wanneer iemand meetelt in de noemer van KPI 1 |
| Datum uit dienst | Datum | Einddatum dienstverband; leeg = nog in dienst |

---

### DEELNAME
| Attribuut | Type | Toelichting |
|---|---|---|
| DeelnameID *(PK)* | Getal | Unieke identifier |
| MedewerkerID *(FK)* | Getal | Verwijzing naar MEDEWERKER |
| Startdatum | Datum | Altijd de 1e van een maand (ERP-regel) |
| Einddatum | Datum | Altijd de 1e van een maand; leeg = nog actief |

> Een medewerker kan meerdere deelnameperioden hebben (max. 2 wisselingen per jaar).

---

### VOERTUIG
| Attribuut | Type | Toelichting |
|---|---|---|
| Kenteken *(PK)* | Tekst | Kentekennummer als unieke sleutel |
| MedewerkerID *(FK)* | Getal | Verwijzing naar MEDEWERKER (eigenaar) |
| Voertuigtype | Tekst | "fossiel" of "elektrisch" (E-kenteken = elektrisch) |

> Eén medewerker kan nul of meer voertuigen hebben: nul bij OV- of fietsdeelnemers, één of meer bij deelnemers met een auto (bijv. fossiel én elektrisch).
> Het voertuigtype is een eigenschap van het voertuig, niet van de registratie.

---

### KENTEKENREGISTRATIE
| Attribuut | Type | Toelichting |
|---|---|---|
| RegistratieID *(PK)* | Getal | Unieke identifier |
| Kenteken *(FK)* | Tekst | Verwijzing naar VOERTUIG |
| Registratiedatum | Datum | Datum van parkeerregistratie |
| Maand | Getal | Afgeleid van Registratiedatum (1–12) — voor filtergemak in Power BI |
| Jaar | Getal | Afgeleid van Registratiedatum (bijv. 2024) — voor filtergemak in Power BI |

> Databron: maandelijkse Excel van de beveiligingsdienst — niet het ERP.
> OV en fiets zijn niet registreerbaar; wie niet parkeert is niet zichtbaar.

---

## Relaties

| Van | Relatie | Naar | Toelichting |
|---|---|---|---|
| VESTIGING | 1 : N | MEDEWERKER | Één vestiging heeft meerdere medewerkers |
| MEDEWERKER | 1 : 0..N | DEELNAME | Één medewerker kan nul of meer deelnameperioden hebben — niet-deelnemers hebben geen DEELNAME-record maar tellen wél mee in de noemer van KPI 1 |
| MEDEWERKER | 0..N | VOERTUIG | Één medewerker kan nul of meer voertuigen hebben (bijv. geen auto bij OV/fiets-deelnemers) |
| VOERTUIG | 0..N | KENTEKENREGISTRATIE | Één voertuig kan nul of meer parkeerregistraties hebben (de eigenaar kan ook met OV of fiets zijn gekomen) |

---

## Diagram

<div align="center">
  <img src="assets/erd.png" width="1000">

  <sub><i>Figuur 3: Conceptueel gegevensmodel (ERD) — WannaBike écobonus pilot</i><br>Geel = primaire sleutel (PK), oranje = vreemde sleutel (FK).</sub>
</div>

---

## Aandachtspunten voor het diagram

- **VESTIGING** is aparte tabel zodat vestigingsnaam niet herhaald wordt bij elke medewerker.
- **VOERTUIG** is aparte tabel zodat één medewerker meerdere kentekens kan hebben (bijv. een fossiele en een elektrische auto) — het voertuigtype zit op het voertuig, niet op de registratie.
- Via de keten KENTEKENREGISTRATIE → VOERTUIG → MEDEWERKER → DEELNAME kan Power BI bepalen of een parkeerregistratie toebehoort aan een actieve deelnemer in die maand.
- **KPI 1 + KPI 2** (US01, US03): alleen MEDEWERKER + DEELNAME + VESTIGING nodig.
  De noemer van KPI 1 is tijdsafhankelijk: `Medewerkerstype` bepaalt welke pilotperiode van
  toepassing is (vast → vanaf jan 2024; flex → vanaf jan 2025). `Ingangsdatum type` is nodig
  om het juiste type te bepalen voor medewerkers wiens type tijdens de pilotperiode is gewijzigd.
  Een Power BI-maatstaf moet dit onderscheid per maand handhaven.
- **PPI 1** (US05): alle vijf tabellen nodig voor de nalevingsberekening.
  De 3-dagenregel telt het aantal *unieke dagen* waarop een deelnemer fossiel heeft geparkeerd,
  niet het aantal registratierijen. De Power BI-maatstaf gebruikt daarom
  `DISTINCTCOUNT(Registratiedatum)` per deelnemer per maand — niet `COUNT(RegistratieID)`.
- **Aannames bij dit model:**
  - *A1 — Woonlocatie:* medewerkers op de Washington hoofdvestiging worden verondersteld in
    de State of Washington te wonen. `Woonlocatie` is niet als attribuut opgenomen.
  - *A2 — Typegeschiedenis:* `Medewerkerstype` + `Ingangsdatum type` slaan alleen de meest
    recente typewijziging op. Bij meer dan één wisseling tijdens de pilot is de eerdere geschiedenis
    niet reconstrueerbaar. Voor deze pilotscope (contracttype wijzigt zelden) is dit aanvaardbaar.
  - *A3 — Één scan per dag:* één `KENTEKENREGISTRATIE`-rij wordt gelijkgesteld aan één dag
    fossiel parkeren. Bij meerdere scans per dag per voertuig lost `DISTINCTCOUNT` op
    `Registratiedatum` dit op zonder modelwijziging.
  - *Beperking — onbekende voertuigen:* alleen kentekens die in de VOERTUIG-tabel zijn
    geregistreerd worden herkend. Fossiele parkeerregistraties van een voertuig dat niet op naam
    van de deelnemer staat (bijv. auto van partner of huurvoertuig) zijn niet traceerbaar. Dit is
    een beperking van de beschikbare brondata, niet van het datamodel.


---

# 4. Use Case Diagram

> Het diagram toont de actoren en use cases voor het BI-dashboard écobonus pilot.
> Gebaseerd op: PilotUS01, PilotUS03, PilotUS05.

---

## Diagram

<div align="center">
  <img src="assets/uml_usecase.png" width="900">

  <sub><i>Figuur 4: Use case diagram — BI-Dashboard Écobonus Pilot</i><br>Blauw = Frank Oberndorff (CEO); groen = Paula Barreto de Mattos (HRM-manager).</sub>
</div>

---

## Toelichting

| Element | Keuze | Reden |
|---|---|---|
| Primary actoren | Frank (CEO), Paula (HRM-manager) | Beide eindgebruikers uit memo/interviews |
| Secondary actoren | — | Power BI gebruikt Import mode: ERP-data is al geladen vóór de use case start; geen live systeemkoppeling tijdens het gebruik |
| UC1 + UC3 | Frank | CEO wil pilotdoel beoordelen (stand + trend) |
| UC2 | Paula | HRM-manager controleert naleving gedragsregel |

---

## Use Case beschrijvingen

### UC1 — Deelnamepercentage inzien (PilotUS01)

| Onderdeel | Inhoud |
|---|---|
| **Naam usecase** | Deelnamepercentage inzien |
| **Korte omschrijving** | Frank bekijkt het totale percentage duurzame deelname over de pilotperiode om te beoordelen of het pilotdoel (≥ 50%) is behaald. |
| **Preconditions** | Dashboard is toegankelijk voor Frank; ERP-data (deelnamelijst met start-/einddatum, in aanmerking komende medewerkers in State of Washington op de hoofdvestiging) is geladen in Power BI. |
| **Postconditions** | Frank heeft het actuele deelnamepercentage gezien, inclusief een directe visuele indicatie of de 50%-doelstelling is behaald. |
| **Actoren** | Primary: Frank Oberndorff (CEO). Secondary: — |

**Success scenario**

1. Frank navigeert naar de dashboardpagina "Pilotdoel".
2. Systeem berekent het deelnamepercentage: (actieve duurzame deelnemers ÷ in aanmerking komende medewerkers) × 100.
3. Systeem toont de KPI card met dit percentage en de 50%-referentielijn.
4. Systeem kleurt de card groen (≥ 50%) of rood (< 50%).
5. Frank selecteert optioneel een tijdperiode (maand, kwartaal, jaar) via de filter.
6. Systeem herberekent het percentage voor de gekozen periode en toont de bijgewerkte KPI card.

**Afwijking van het succes scenario**

- 5a. Geen data beschikbaar voor de gekozen periode → Systeem toont de melding "geen gegevens beschikbaar voor deze periode".

---

### UC2 — Nalevingspercentage 3-dagenregel controleren (PilotUS05)

| Onderdeel | Inhoud |
|---|---|
| **Naam usecase** | Nalevingspercentage 3-dagenregel controleren |
| **Korte omschrijving** | Paula controleert per maand welk percentage van de ingeschreven deelnemers de 3-dagenregel daadwerkelijk naleeft, zodat zij kan beoordelen of de geregistreerde deelname het werkelijke reisgedrag weerspiegelt. |
| **Preconditions** | Dashboard is toegankelijk voor Paula; kentekenregistratie Excel (beveiligingsdienst) en ERP-deelnamelijst zijn geladen in Power BI. |
| **Postconditions** | Paula heeft gezien welk percentage van de ingeschreven deelnemers de 3-dagenregel naleefde per maand, en bij welke deelnemers de vergoeding is ingehouden wegens overtreding. |
| **Actoren** | Primary: Paula Barreto de Mattos (HRM-manager). Secondary: — |

**Success scenario**

1. Paula navigeert naar de dashboardpagina "Naleving".
2. Systeem kruist de kentekenregistratie (fossiele parkeerregistraties per medewerker per maand) met de ERP-deelnamelijst.
3. Systeem berekent het nalevingspercentage: (actieve deelnemers met ≤ 3 unieke fossiele parkeerdagen in de maand / totaal actieve deelnemers in de maand) × 100.
4. Systeem toont een matrix met per maand: ingeschreven deelnemers, deelnemers die naleven, nalevingspercentage.
5. Systeem markeert in oranje de maanden met nalevingspercentage < 90%.
6. Systeem toont een card met het aantal deelnemers bij wie de vergoeding is ingehouden wegens overtreding van de 3-dagenregel, uitgesplitst per maand.
7. Paula filtert optioneel op maand of medewerkerstype (vast / flex).
8. Systeem herberekent en toont de bijgewerkte matrix en card.

**Afwijking van het succes scenario**

- 2a. Kentekendata ontbreekt voor een bepaalde maand → Systeem toont de melding "geen kentekendata beschikbaar" voor die maand in plaats van een nalevingspercentage.
- 7a. Filtering op flex vóór jan. 2025 → Systeem toont geen waarden voor die periode, met de melding dat flexmedewerkers pas vanaf jan. 2025 deelnemen.

---

### UC3 — Deelnametrend over tijd volgen (PilotUS03)

| Onderdeel | Inhoud |
|---|---|
| **Naam usecase** | Deelnametrend over tijd volgen |
| **Korte omschrijving** | Frank volgt het deelnamepercentage over de gehele pilotperiode op verschillende tijdniveaus (maand, jaar, totaal) om te zien of en wanneer de 50%-doelstelling werd bereikt. |
| **Preconditions** | Dashboard is toegankelijk voor Frank; ERP-data met volledige deelnamegeschiedenis (start-/einddatum per medewerker) over jan. 2024 – dec. 2025 is geladen in Power BI. |
| **Postconditions** | Frank heeft gezien op welk moment (indien van toepassing) het deelnamepercentage de 50%-doelstelling bereikte, op het door hem gekozen tijdniveau. |
| **Actoren** | Primary: Frank Oberndorff (CEO). Secondary: — |

**Success scenario**

1. Frank navigeert naar de dashboardpagina "Deelnametrend".
2. Systeem toont standaard de line chart met het deelnamepercentage per maand (jan. 2024 – dec. 2025), inclusief de 50%-referentielijn.
3. Systeem toont annotaties op de sleutelmomenten (jan. 2025 — instroom flex, mei 2025 — elektrisch toegestaan, jul. 2025 — pilotverlenging).
4. Frank schakelt via de slicer naar de granulariteit "jaar".
5. Systeem toont KPI cards met het gemiddeld deelnamepercentage voor 2024 en 2025 afzonderlijk.
6. Frank schakelt via de slicer naar de granulariteit "totaal".
7. Systeem toont één KPI card met het gemiddeld deelnamepercentage over de gehele pilotperiode.
8. Frank filtert optioneel op medewerkerstype (vast / flex / alle).

**Afwijking van het succes scenario**

- 4a. Bij filtering op "flex" en granulariteit "maand" vóór jan. 2025 → Systeem toont geen lijn/waarde voor die maanden, met de melding dat flexmedewerkers pas vanaf jan. 2025 deelnemen.

---

> **Toelichting bij de keuzes**
> - **Secondary actor is overal "—"**: Power BI gebruikt Import mode — ERP-data is al geladen vóór de use case start en speelt geen actieve rol tijdens de scenario-stappen.
> - **Preconditions zijn bewust sober gehouden**: toegang + data geladen. De inhoud van de acceptatiecriteria is verwerkt in Success scenario en Postconditions.
> - **Afwijkingen zijn afgeleid uit de pilot-tijdlijn**: flex pas vanaf jan. 2025, elektrisch pas vanaf mei 2025 — realistische randgevallen.


---

# 5. Voorbeeldschermen (Mockups)

> Schematische weergave van de drie dashboardpagina's, één per use case.
> Gebaseerd op de acceptatiecriteria uit §3.2.

---

## Mockup 1 — Deelnamepercentage inzien (UC1 / PilotUS01)

<div align="center">
  <img src="assets/Mockup_1_Pilotdoel_v2.png" width="1000">

  <sub><i>Figuur 5a: Mockup 1 — Pilotdoel (UC1 / PilotUS01)</i><br>KPI cards + donut chart deelnamepercentage.</sub>
</div>

**Onderbouwing ontwerpkeuzes:**

| Element | Keuze | Reden |
|---|---|---|
| KPI card (groot, groen/rood) | Directe ja/nee-indicatie | Frank wil in één oogopslag zien of doel behaald is |
| Drie KPI cards naast elkaar | Stand + context | Percentage alleen is niet genoeg — aantallen geven context |
| Donut chart (█ = duurzaam, ░ = niet-deel.) | Verhouding deelname | Visueel intuïtief voor deel/geheel; kleurvulling maakt onderscheid direct zichtbaar |
| Slicer tijdperiode + medewerkerstype | Filtergemak | Gebruiker kiest zelf het moment en de doelgroep |

---

## Mockup 2 — Deelnametrend over tijd volgen (UC3 / PilotUS03)

<div align="center">
  <img src="assets/Mockup_2_Trend_v3.png" width="1000">

  <sub><i>Figuur 5b: Mockup 2 — Trend (UC3 / PilotUS03)</i><br>Line chart met doellijn en annotaties op sleutelmomenten.</sub>
</div>

**Onderbouwing ontwerpkeuzes:**

| Element | Keuze | Reden |
|---|---|---|
| Line chart | Trend over tijd | Meest geschikte visualisatie voor continue tijdreeks |
| Horizontale doellijn (─ ─ 50%) | Drempelreferentie | Frank wil zien wanneer het doel bereikt werd |
| Annotaties ┊ op sleutelmomenten | Contextverklaring | Trendbreuken zijn verklaarbaar door pilotwijzigingen; zonder annotatie lijkt daling bij jan. 2025 een terugval |
| KPI cards per jaar | Jaarsamenvatting | Snelle vergelijking 2024 vs 2025 zonder grafiek te lezen |
| Slicer granulariteit | Maand/jaar/totaal | Acceptatiecriterium vereist schakelbaar tijdniveau |

---

## Mockup 3 — Nalevingspercentage 3-dagenregel controleren (UC2 / PilotUS05)

<div align="center">
  <img src="assets/Mockup_3_Naleving_v2.png" width="1000">

  <sub><i>Figuur 5c: Mockup 3 — Naleving (UC2 / PilotUS05)</i><br>Matrix met conditionele opmaak (oranje &lt; 90%) en databronvermelding.</sub>
</div>

**Onderbouwing ontwerpkeuzes:**

| Element | Keuze | Reden |
|---|---|---|
| Matrix (tabel per maand) | Gedetailleerd overzicht | Paula wil per maand zien waar afwijkingen zitten |
| Oranje markering ░░░ < 90% | Conditionele opmaak | Direct zichtbaar welke maanden aandacht vereisen |
| Card "Inhoudingen" | Actie-indicator | Aantal gevallen waarbij bonus daadwerkelijk is ingehouden |
| ⚠ Toelichting databron | Transparantie | Hao Chen's app is niet geverifieerd — gebruiker moet weten waarop berekening is gebaseerd |


---

# Bijlage — Interviewverslag

---

## Gespreksverslag HRM — WannaBike écobonus pilot

### Gesprek met Frank Oberndorff (CEO)

"De pilot is nog niet goed geanalyseerd. Het proces om deel te kunnen nemen aan de écobonus was nooit echt helder in kaart gebracht. Dit moeten wij wel doen voordat wij een beslissing nemen of wij de écobonus regeling willen behouden. We weten eigenlijk niet of de pilot succesvol was. Doel was dat tot einde van de pilot minimaal 50% van onze medewerkers gebruik maakt van duurzame reismethoden. Ik weet niet of dat gelukt is."

"Wat ik uiteindelijk wil bereiken is een duidelijke visie op hoe onze medewerkers reizen voor woon-werkverkeer. Het is belangrijk voor ons om inzicht te krijgen in de kosten, maar ik wil ook weten hoeveel van hen duurzaam naar de hoofdvestiging komen en hoeveel nog steeds met hun eigen auto komen."

"Duurzaamheid is een kernwaarde voor WannaBike. We willen niet alleen onze ecologische voetafdruk verkleinen, maar ook een groen imago uitstralen naar onze klanten. Door inzicht te krijgen in het reisgedrag van onze medewerkers kunnen we gericht beleid ontwikkelen en stimuleren dat ze kiezen voor milieuvriendelijkere opties. Door voor de duurzame optie een bonus te geven willen wij ook als werkgever in de regio Seattle attractief blijven."

Op navraag werd ook nog het volgende duidelijk:

- Vaste medewerkers mochten sinds de start van de pilot (januari 2024) gebruik maken van de duurzaamheidsbonus; flexmedewerkers mochten vanaf januari 2025 meedoen. De écobonus bedroeg voor de looptijd van de pilot 25 cent per mile.
- Hoeveel vaste en flex medewerkers WannaBike heeft kon Paula niet zeggen. Zij zou het fijn vinden als zij dat zo spoedig mogelijk in een oogopslag zou kunnen zien.
- Frank wil alvorens de regeling permanent te maken (vanaf juli 2026) graag inzicht verkrijgen in de te verwachten kosten. Hij zou graag een aantal opties als scenario door kunnen spelen.

---

### Gesprek met Paula Barreto de Mattos (HRM-manager)

**Vraag:** "Kun jij iets vertellen over de huidige werkwijze binnen HRM met betrekking tot de reiskostenvergoeding woon-werkverkeer?"

**Paula:** "Momenteel voeren we de gegevens van nieuwe medewerkers in ons systeem in en berekenen we hun reiskosten op basis van de kortste route van hun woonadres naar het werk (Google Maps). Wij hebben een Excel-bestand met de afstanden."

**Vraag:** "Hoe gaat HRM om met verzoeken voor duurzame reiskosten?"

**Paula:** "Werknemers kunnen een keer per jaar hun reismodus wijzigen naar een duurzame optie, zoals openbaar vervoer of fiets of elektrisch. Als ze terug wisselen van duurzaam naar fossiele auto, moeten ze dit direct aan ons melden. We controleren ook of de medewerkers die duurzaam willen reizen, zich aan hun keuze houden door middel van kentekenplaatcontroles bij onze parkeerplaats."

**Vraag:** "Wat gebeurt er als een medewerker met de duurzaamheidsbonus met de auto naar het werk komt?"

**Paula:** "Als we merkten dat een medewerker meer dan drie keer per maand met de auto kwam, hebben we hun duurzame reiskostenvergoeding voor deze maand ingehouden bij de volgende loonbetaling."



---

