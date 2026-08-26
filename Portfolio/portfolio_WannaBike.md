<style>
table { border-collapse: collapse; width: 100%; margin: 0.8em 0; }
th { background-color: #1a3590 !important; color: #ffffff !important; padding: 8px 14px; text-align: left; font-weight: 600; font-size: 0.88em; }
td { padding: 6px 14px; border: 1px solid #c0d8ca; vertical-align: top; font-size: 0.9em; }
tr:nth-child(even) td { background-color: #edf7f1; }
tr:nth-child(odd)  td { background-color: #ffffff; }
blockquote { border-left: 4px solid #2db84a; padding-left: 12px; color: #444; }
</style>

<div style="page-break-after: always; height: 880px; display: flex; flex-direction: column; justify-content: space-between; padding: 80px 70px; font-family: 'Segoe UI', Arial, sans-serif;">
  <div>
    <div style="width: 48px; height: 4px; background-color: #1a3590; margin-bottom: 32px;"></div>
    <p style="font-size: 2em; font-weight: 300; color: #1a1a1a; line-height: 1.35; margin: 0 0 16px 0;">Reizen voldoende medewerkers duurzaam naar WannaBike?</p>
    <p style="color: #1a3590; font-size: 0.95em; margin: 0;">Een analyse van de écobonus-pilot bij WannaBike (2024–2025)</p>
  </div>
  <div>
    <img src="../DM/assets/wannabike_logo.png" style="max-height: 90px; max-width: 260px;" />
  </div>
  <div style="border-top: 2px solid #1a3590; padding-top: 16px;">
    <p style="font-size: 0.82em; color: #1a3590; font-weight: 600; margin: 0;">Portfolio kernfase Business &amp; Data Analytics</p>
  </div>
</div>

---
- [1. Leeswijzer](#1-leeswijzer)
- [2. Achtergrond](#2-achtergrond)
- [3. Business Process Management](#3-business-process-management)
  - [1. Analyse huidige situatie (AS-IS)](#1-analyse-huidige-situatie-as-is)
    - [1.1 Inleiding](#11-inleiding)
    - [1.2 BPMN-schema's](#12-bpmn-schemas)
      - [1.2.1 Waarom BPMN als techniek?](#121-waarom-bpmn-als-techniek)
      - [1.2.2 BPMN 1 — Registratie \& Pilot aanmelding (AS-IS)](#122-bpmn-1--registratie--pilot-aanmelding-as-is)
      - [1.2.3 BPMN 2 — Maandelijkse écobonus controle (AS-IS)](#123-bpmn-2--maandelijkse-écobonus-controle-as-is)
    - [1.3 Lean Techniek 1 — Muda-analyse (7+1 Verspillingen)](#13-lean-techniek-1--muda-analyse-71-verspillingen)
      - [1.3.1 Waarom deze techniek?](#131-waarom-deze-techniek)
      - [1.3.2 Uitwerking — hoe is de analyse uitgevoerd?](#132-uitwerking--hoe-is-de-analyse-uitgevoerd)
      - [1.3.3 Conclusies](#133-conclusies)
    - [1.4 Lean Techniek 2 — Ishikawa-diagram](#14-lean-techniek-2--ishikawa-diagram)
      - [1.4.1 Waarom deze techniek?](#141-waarom-deze-techniek)
      - [1.4.2 Uitwerking — hoe is het diagram opgesteld?](#142-uitwerking--hoe-is-het-diagram-opgesteld)
      - [1.4.3 Conclusies](#143-conclusies)
    - [1.5 Samenvatting AS-IS](#15-samenvatting-as-is)
  - [2. Verbetervoorstellen (TO-BE)](#2-verbetervoorstellen-to-be)
    - [2.1 Verbetervoorstel 1 — ERP-koppeling kentekenregistratie](#21-verbetervoorstel-1--erp-koppeling-kentekenregistratie)
      - [2.1.1 Wat is het voorstel?](#211-wat-is-het-voorstel)
      - [2.1.2 Waarom dit voorstel? Koppeling naar AS-IS analyse](#212-waarom-dit-voorstel-koppeling-naar-as-is-analyse)
      - [2.1.3 Welke wastes worden geëlimineerd?](#213-welke-wastes-worden-geëlimineerd)
      - [2.1.4 Verwacht effect](#214-verwacht-effect)
    - [2.2 Verbetervoorstel 2 — Business Intelligence-dashboard (eerste aanzet)](#22-verbetervoorstel-2--business-intelligence-dashboard-eerste-aanzet)
      - [2.2.1 Wat is het voorstel?](#221-wat-is-het-voorstel)
      - [2.2.2 Waarom dit voorstel? Koppeling naar Lean](#222-waarom-dit-voorstel-koppeling-naar-lean)
      - [2.2.3 Wat toont het dashboard minimaal?](#223-wat-toont-het-dashboard-minimaal)
      - [2.2.4 Verwacht effect](#224-verwacht-effect)
    - [2.3 Samenvatting verbetervoorstellen](#23-samenvatting-verbetervoorstellen)
  - [Bijlagen](#bijlagen)
    - [Bijlage 1 — BPMN: Registratie \& Pilot Aanmelding (AS-IS)](#bijlage-1--bpmn-registratie--pilot-aanmelding-as-is)
    - [Bijlage 2 — BPMN: Maandelijkse écobonus controle (AS-IS)](#bijlage-2--bpmn-maandelijkse-écobonus-controle-as-is)
  - [3. Reflectie](#3-reflectie)
    - [✅ Wat liep goed bij het maken van de opdracht](#-wat-liep-goed-bij-het-maken-van-de-opdracht)
    - [⚠️ Waar liep je tegenaan](#️-waar-liep-je-tegenaan)
    - [🔄 Wat zou je een volgende keer of met meer tijd anders doen](#-wat-zou-je-een-volgende-keer-of-met-meer-tijd-anders-doen)
- [4. Informatieanalyse](#4-informatieanalyse)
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
  - [4. Conceptueel Gegevensmodel (ERD)](#4-conceptueel-gegevensmodel-erd)
    - [Entiteiten en attributen](#entiteiten-en-attributen)
      - [VESTIGING](#vestiging)
      - [MEDEWERKER](#medewerker)
      - [DEELNAME](#deelname)
      - [VOERTUIG](#voertuig)
      - [KENTEKENREGISTRATIE](#kentekenregistratie)
    - [Relaties](#relaties)
    - [Diagram](#diagram)
    - [Aandachtspunten voor het diagram](#aandachtspunten-voor-het-diagram)
  - [5. Use Case Diagram](#5-use-case-diagram)
    - [Diagram](#diagram-1)
    - [Toelichting](#toelichting)
    - [Use Case beschrijvingen](#use-case-beschrijvingen)
      - [UC1 — Deelnamepercentage inzien (PilotUS01)](#uc1--deelnamepercentage-inzien-pilotus01)
      - [UC2 — Nalevingspercentage 3-dagenregel controleren (PilotUS05)](#uc2--nalevingspercentage-3-dagenregel-controleren-pilotus05)
      - [UC3 — Deelnametrend over tijd volgen (PilotUS03)](#uc3--deelnametrend-over-tijd-volgen-pilotus03)
  - [6. Voorbeeldschermen (Wireframes)](#6-voorbeeldschermen-wireframes)
    - [Wireframe 1 — Deelnamepercentage inzien (UC1 / PilotUS01)](#wireframe-1--deelnamepercentage-inzien-uc1--pilotus01)
    - [Wireframe 2 — Deelnametrend over tijd volgen (UC3 / PilotUS03)](#wireframe-2--deelnametrend-over-tijd-volgen-uc3--pilotus03)
    - [Wireframe 3 — Nalevingspercentage 3-dagenregel controleren (UC2 / PilotUS05)](#wireframe-3--nalevingspercentage-3-dagenregel-controleren-uc2--pilotus05)
  - [7. Reflectie](#7-reflectie)
    - [✅ Wat ging goed](#-wat-ging-goed)
    - [⚠️ Wat vond ik lastig](#️-wat-vond-ik-lastig)
    - [🔄 Wat zou ik een volgende keer anders doen](#-wat-zou-ik-een-volgende-keer-anders-doen)
- [5. Dimensional Modeling](#5-dimensional-modeling)
  - [1. Inleiding](#1-inleiding-1)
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
- [6. Data Warehousing](#6-data-warehousing)
  - [1. Inleiding en ETL-architectuur](#1-inleiding-en-etl-architectuur)
    - [ETL-architectuur](#etl-architectuur)
  - [2. Brondata verkregen](#2-brondata-verkregen)
  - [3. Gerealiseerde ETL](#3-gerealiseerde-etl)
    - [3.1 Stagingfase: CSV → WannaBike\_Staging](#31-stagingfase-csv--wannabike_staging)
    - [3.2 Dimensies laden](#32-dimensies-laden)
      - [DIM\_DATUM](#dim_datum-1)
      - [DIM\_VESTIGING](#dim_vestiging-1)
      - [DIM\_MEDEWERKER — SCD Type 2 (`DIM_MEDEWERKER.dtsx`)](#dim_medewerker--scd-type-2-dim_medewerkerdtsx)
      - [DIM\_VOERTUIG — SCD Type 1 (`DIM_VOERTUIG.dtsx`)](#dim_voertuig--scd-type-1-dim_voertuigdtsx)
    - [3.3 Feittabellen laden](#33-feittabellen-laden)
      - [FEIT\_DEELNAME\_MAAND\_V2 (`DIM_FEIT_DEELNAME_MAAND_V2.dtsx`)](#feit_deelname_maand_v2-dim_feit_deelname_maand_v2dtsx)
      - [FEIT\_PARKEERREGISTRATIE (`FEIT_PARKEERREGISTRATIE.dtsx`)](#feit_parkeerregistratie-feit_parkeerregistratiedtsx)
  - [4. Sterschema gevuld — bewijs](#4-sterschema-gevuld--bewijs)
  - [5. Alternatieven en reflectie](#5-alternatieven-en-reflectie)
    - [5.1 Alternatieve ontwerpkeuzes](#51-alternatieve-ontwerpkeuzes)
      - [A — SCD Type 1 vs. Type 2 voor DIM\_MEDEWERKER](#a--scd-type-1-vs-type-2-voor-dim_medewerker)
      - [B — TRUNCATE vs. incrementeel laden voor FEIT\_DEELNAME\_MAAND](#b--truncate-vs-incrementeel-laden-voor-feit_deelname_maand)
      - [C — Incrementeel vs. volledig laden voor FEIT\_PARKEERREGISTRATIE](#c--incrementeel-vs-volledig-laden-voor-feit_parkeerregistratie)
      - [D — Hardcoded VestigingSK vs. lookup](#d--hardcoded-vestigingsk-vs-lookup)
    - [5.2 Reflectie op complexiteiten](#52-reflectie-op-complexiteiten)
      - [Input-complexiteiten](#input-complexiteiten)
      - [ETL-complexiteiten](#etl-complexiteiten)
      - [DWH-complexiteiten](#dwh-complexiteiten)



# 1. Leeswijzer

Dit portfolio documenteert het volledige analysetraject van de écobonus-pilot bij WannaBike (januari 2024 – december 2025). Het traject volgt de keten BPM → Informatieanalyse → Dimensional Modeling → Data Warehousing: elk onderdeel bouwt voort op de bevindingen van het vorige.

| Onderdeel | Inhoud |
|---|---|
| §2 Achtergrond | Aanleiding, probleem en doelstelling van het onderzoek |
| §3 Business Process Management | AS-IS analyse (BPMN, Muda, Ishikawa) en verbetervoorstellen (TO-BE) |
| §4 Informatieanalyse | KPI's, PPI's, user stories, ERD, use cases en wireframes |
| §5 Dimensional Modeling | Sterschema, feittabellen, dimensies en tabeldefinities |
| §6 Data Warehousing | ETL-architectuur, SSIS-implementatie en verificatie |

> **Onderzoeksvraag:** Is het pilotdoel — minimaal 50% duurzame deelname — daadwerkelijk behaald, en welke data-inrichting is daarvoor noodzakelijk?

---

# 2. Achtergrond

WannaBike is een producent en handelaar van fietsen en fietsaccessoires, gevestigd in de buurt van Seattle (Washington, VS). De HRM-afdeling beheert de écobonus-regeling voor woon-werkverkeer: medewerkers ontvangen $0,25 per duurzame rijmijl. De pilot loopt van januari 2024 tot december 2025. CEO Frank Oberndorff wil vóór juli 2026 een onderbouwde beslissing nemen over permanente invoering.

**Probleem:** het kentekenregistratiesysteem is niet gekoppeld aan het ERP. HRM-assistent Hao Chen controleert overtredingen via een eigen, nooit-geverifieerde applicatie. Het pilotdoel is daardoor niet aantoonbaar meetbaar.

---
# 3. Business Process Management

## 1. Analyse huidige situatie (AS-IS)

### 1.1 Inleiding
In dit onderdeel wordt de huidige situatie van het **écobonus-proces bij WannaBike** in kaart gebracht. Het doel van deze analyse is inzicht te geven in hoe het proces nu verloopt, waar normafwijkingen optreden en welke verspillingen aanwezig zijn. Deze analyse vormt de basis voor de verbetervoorstellen in hoofdstuk 2-Verbetervoorstellen.
De aanpak is gebaseerd op het VVFPP-model uit de Lean-methodologie. Dit model beschrijft vijf stappen voor het verbeteren van bedrijfsprocessen: 
- **Waarde**, **Waardestroom**, **Flow**, **Pull** en **Perfectie**. Bij elke stap horen specifieke technieken uit de Lean gereedschapskist. 
- Stap 1 (Waarde) is vastgesteld in de opdrachtafstemming. 
- In de AS-IS analyse (hoofdstuk 1) staan stap 2 (Waardestroom) en 
- stap 3 (Flow) centraal via het ***BPMN-schema*** en de ***Muda (7+1 verspillingenanalyse***). Aanvullend wordt een ***Ishikawa-diagram*** ingezet om de root causes van de geïdentificeerde verspillingen te achterhalen als onderbouwing voor de verbetervoorstellen in hoofdstuk 2.
  
Als een korte samenvatting, De volgende technieken worden toegepast:
- **BPMN-schema's** — om de processtappen, actoren en beslismomenten zichtbaar te maken
- **Muda-Analyse (7+1 Verspillingen)**— om NVA-activiteiten systematisch te identificeren
- **Ishikawa-diagram** — om de oorzaken van de onbetrouwbare data in kaart te brengen





### 1.2 BPMN-schema's
*Om de huidige situatie inzichtelijk te maken* zijn twee BPMN-schema's opgesteld. Er is bewust gekozen voor twee aparte schema's omdat het om fundamenteel verschillende processen gaat: het eerste is éénmalig en registratiegericht, het tweede is maandelijks en controlegericht. Door ze te splitsen — conform het advies van de product owner — wordt direct duidelijk waar de knelpunten zitten.


#### 1.2.1 Waarom BPMN als techniek?
Het BPMN-schema is gekozen omdat het de enige techniek is die ***processtappen***, ***actoren*** en ***beslismomenten*** *tegelijkertijd zichtbaar maakt.* Zonder dit schema was de rolverdeling tussen Werknemer, HRM en ERP-systeem niet inzichtelijk geweest. Bovendien maken de text annotations het mogelijk om NVA-activiteiten en knelpunten direct in het schema te markeren, zodat de lezer in één oogopslag ziet waar het proces afwijkt van de norm.


#### 1.2.2 BPMN 1 — Registratie & Pilot aanmelding (AS-IS)
Het eerste schema beschrijft ***het éénmalige registratieproces***: een nieuwe medewerker wordt in het ERP ingevoerd en kan zich aanmelden voor de écobonus-pilot. Het proces start zodra een werknemer in dienst treedt.

<div align="center">
  <img src="../BPM/assets/WannaBike – Registratie & Pilot Aanmelding (AS-IS).png" width="1000">

  <sub><i>Figuur 1: Registratie & Pilot Aanmelding (AS-IS)</i><br>Raadpleeg Bijlage 1 voor een vergrote weergave van dit schema.</sub>
</div>

Conclusies uit BPMN 1:
- Het intranetformulier is niet gekoppeld aan het ERP — HRM voert handmatig in (transport waste)
- De deelnemerslijst wordt bijgehouden in een aparte Excel buiten het ERP (overbewerking)
- Er is geen gestandaardiseerd werkproces vastgelegd — het proces is afhankelijk van individuele kennis





#### 1.2.3 BPMN 2 — Maandelijkse écobonus controle (AS-IS)
Het tweede schema beschrijft ***het maandelijks terugkerende controleproces***. Dit schema is apart getekend *omdat het een andere set actoren heeft en structureel anders van aard is dan de registratie*.

<div align="center">
  <img src="../BPM/assets/AS-IS proces — maandelijkse écobonus controle.png" width="1000">

  <sub><i>Figuur 2: Maandelijkse écobonus controle</i><br>Raadpleeg Bijlage 2 voor een vergrote weergave van dit schema.</sub>
</div>

Conclusies uit BPMN 2:
- Kentekenregistratie niet gekoppeld aan ERP — Excel per e-mail = transport waste + wachtverspilling (maandelijkse vertraging)
- Controle via niet-geverifieerde applicatie — geen *jidoka*: fouten zijn niet zichtbaar of stopbaar
- Eén persoon (Hao Chen) voert de gehele controle uit — gestandaardiseerd werk ontbreekt (+1 — Skills waste)
- Business rule nergens in ERP vastgelegd — overbewerking





### 1.3 Lean Techniek 1 — Muda-analyse (7+1 Verspillingen)

#### 1.3.1 Waarom deze techniek?
De 7+1 verspillingen-analyse (*TIMWOODS*) is gekozen *omdat het een systematische manier is om alle NVA-activiteiten (niet-waarde-toevoegende activiteiten) in een proces te identificeren.* Door het BPMN-schema stap voor stap langs de zeven waste-categorieën te lopen, wordt zichtbaar welke activiteiten geen waarde toevoegen voor de klant en dus geëlimineerd kunnen worden. Deze techniek sluit direct aan op het muda-principe uit het TPS-huis en op stap 3 (Flow) van het VVFPP-model: het verwijderen van NVA-activiteiten.


#### 1.3.2 Uitwerking — hoe is de analyse uitgevoerd?
De analyse is uitgevoerd door beide BPMN-schema's stap voor stap door te lopen en elke activiteit te toetsen aan de TIMWOODS-categorieën. Per gevonden verspilling is vastgesteld: uit welk BPMN het komt, welke processtap het betreft, welke muda van toepassing is en hoe het zich vertaalt naar de WannaBike-situatie.


| Waste (TIMWOODS) | BPMN | Processtap | Muda | Beschrijving voor rapport |
| --- | --- | --- | --- | --- |
| T — Transport | BPMN 2 | Kentekenlijst ontvangen per e-mail | Transportverspilling | De kentekenlijst wordt maandelijks als Excel-bestand per e-mail verstuurd. Als de kentekenregistratie direct aan het ERP was gekoppeld, zou deze stap volledig wegvallen. |
| I — Inventory | BPMN 1+2 | Deelnemerslijst in Excel + ophalen | Voorraaadverspilling | De deelnemerslijst wordt bijgehouden in een aparte Excel-lijst buiten het ERP. Dit creëert een informatievoorraaad die niet gesynchroniseerd is en foutgevoelig is. |
| M — Motion | BPMN 1 | ERP invoer + intranet + Excel | Bewegingsverspilling | HRM voert dezelfde gegevens meerdere keren in: ERP, intranetformulier, Excel-lijst. Drie afzonderlijke handelingen voor één registratie. |
| W — Wachten | BPMN 2 | Timer start — begin van de maand | Wachtverspilling | HRM wacht elke maand op de kentekenlijst. Overtredingen uit week 1 zijn pas begin volgende maand zichtbaar. Real-time inzicht ontbreekt. |
| O — Overproductie | — | — | — | — |
| O — Overbewerking | BPMN 2 | Controle via eigen applicatie | Overbewerkingsverspilling | De kentekendata is al geregistreerd door het beveiligingssysteem. Hao Chen verwerkt deze opnieuw via zijn eigen applicatie. Bij directe ERP-koppeling overbodig. |
| D — Defects | BPMN 2 | Gateway: >3x fossiel? | Foutenverspilling (geen jidoka) | De applicatie van Hao Chen is nooit geverifieerd en niet gekoppeld aan het ERP. Fouten worden niet automatisch gesignaleerd. Onjuiste inhoudingsbeslissingen zijn mogelijk. |
| +1 — Skills | BPMN 1+2 | Volledige Hao Chen lane | Onbenut talent | Het gehele controleproces is afhankelijk van de kennis van Hao Chen. Geen gestandaardiseerd werk vastgelegd. Als hij uitvalt, stopt het proces. |



#### 1.3.3 Conclusies
De analyse laat zien dat het écobonus-proces meerdere soorten verspilling bevat. *De dominante wastes zijn* **transport** (Excel per e-mail), **wachten** (maandelijkse vertraging), **overbewerking** (dubbele handmatige controle) en **fouten** (niet-geverifieerde app zonder jidoka). **De +1-waste skills** maakt zichtbaar dat de *organisatorische kwetsbaarheid direct samenhangt met het ontbreken van gestandaardiseerd werk*. De meeste verspillingen zijn terug te voeren op één root cause: 
- het kentekenregistratiesysteem is niet gekoppeld aan het ERP
 
een directe ICT-integratie zou transport waste, wachtverspilling en overbewerking in één ingreep elimineren.



### 1.4 Lean Techniek 2 — Ishikawa-diagram

#### 1.4.1 Waarom deze techniek?
Het **Ishikawa-diagram** (ook wel *visgraatdiagram of oorzaak-gevolgdiagram*) is gekozen omdat de muda-analyse weliswaar laat *wát* er mis is, maar niet *waarom*. Het Ishikawa-diagram brengt de oorzaken van een probleem systematisch in kaart door steeds de vraag *'waarom?'* te stellen totdat de diepste oorzaak (root cause) gevonden is. Zo worden niet alleen de symptomen beschreven, maar ook de onderliggende oorzaken die in de verbetervoorstellen moeten worden aangepakt.


#### 1.4.2 Uitwerking — hoe is het diagram opgesteld?

**Effect (hoofd van de vis):** Écobonus-data zijn onbetrouwbaar — *het pilotdoel (min. 50% duurzame deelname) is daardoor niet aantoonbaar.*

Voor de categorieën is gekozen voor de **logistieke indeling** (Proces / Besturing / Organisatie / Informatie), omdat het écobonus-controleproces een logistiek registratie- en controleproces is —*geen fysiek productieproces* of *dienstenproces*. Per categorie is steeds de vraag gesteld: *'welke oorzaak draagt bij aan het effect?'* en *'waarom bestaat die oorzaak?'* — totdat de root cause gevonden was.

| Categorie | Oorzaak (1e waarom) | Diepere oorzaak (2e waarom) | Root cause (3e waarom) | Root cause? | Voorstel |
| --- | --- | --- | --- | --- | --- |
| Proces | Geen gestandaardiseerd werkproces *(Paula: 1×/jaar; procesbeschrijving: 2×/jaar)* | Processtappen nooit gedocumenteerd — afspraken nergens schriftelijk vastgelegd | Geen formele proceseigenaar aangewezen binnen HRM | ✓ | VP 1 |
| Besturing | Geen jidoka in registratieproces *(Hao Chen: "nooit meer dan 3×" — geen onafh. controle)* | Applicatie Hao Chen nooit geverifieerd — geen kwaliteitsprotocol voor gebruikte tools | Controle niet ingebouwd in het systeem — alles handmatig ingericht | ✓ | VP 1 |
| Organisatie | Controle afhankelijk van één persoon *(Hao Chen sole owner van kennis en applicatie)* | Geen overdracht of documentatie vastgelegd — rolverdeling HRM / Hao Chen / beveiliging onduidelijk | Kennismonopolie bij Hao Chen — geen borging of back-up | ✓ | VP 1+2 |
| Informatie | Kentekenregistratie niet gekoppeld aan ERP *("Tot op heden bestaat er geen koppeling")* | Eigen systeem aangeschaft zonder integratieplanning — Excel per mail als tussenoplossing | Geen single source of truth — écobonus-data blijft buiten ERP en is niet verifieerbaar | ✓ | VP 1 → VP 2 |



<div align="center">
  <img src="../BPM/assets/Ishikawa Diagram.png" width="1000">

  <sub><i>Figuur 3: Ishikawa-diagram — visuele weergave oorzaak-gevolg analyse</i></sub>
</div>


#### 1.4.3 Conclusies
Uit het Ishikawa-diagram blijkt dat de onbetrouwbaarheid van de écobonus-data niet één enkele oorzaak heeft, maar voortkomt uit twee samenhangende root causes:

- **ICT-koppeling ontbreekt (technisch):** het kentekenregistratiesysteem is niet gekoppeld aan het ERP — er is geen single source of truth en jidoka is niet mogelijk. Dit wordt direct aangepakt via **Verbetervoorstel 1**.
- **Gestandaardiseerd werk ontbreekt (organisatorisch):** het controleproces is nooit gedocumenteerd, volledig afhankelijk van één persoon en heeft geen formele proceseigenaar. Dit wordt aangepakt via **Verbetervoorstel 1** (maakt proces persoonsonafhankelijk) en **Verbetervoorstel 2** (mieruka als fundament voor datagedreven sturing).

Zolang deze twee root causes niet worden aangepakt, blijven alle andere verbeteringen symptoombestrijding. De verbetervoorstellen in hoofdstuk 2 zijn dan ook direct op deze root causes gericht.



### 1.5 Samenvatting AS-IS
De analyse van de huidige situatie laat een consistent beeld zien: het écobonus-proces is nooit structureel in kaart gebracht en de dataverzameling is onbetrouwbaar. Uit de BPMN-schema's blijkt dat het proces versnipperd is over meerdere niet-gekoppelde systemen en afhankelijk is van de kennis van één persoon. De muda-analyse toont dat de dominante verspillingen transport, wachten en overbewerking zijn. Het Ishikawa-diagram legt de root causes bloot: een ontbrekende ICT-koppeling en het ontbreken van gestandaardiseerd werk.
**Het gevolg is dat WannaBike op dit moment niet kan vaststellen of het pilotdoel — minimaal 50% duurzame deelname — is behaald**. Frank Oberndorff kan daardoor vóór juli 2026 geen onderbouwde beslissing nemen over permanente invoering van de regeling.




In hoofdstuk 2 — Verbetervoorstellen (TO-BE) volgen twee voorstellen: 
- een ERP-koppeling voor de kentekenregistratie en 
- een Business Intelligence-dashboard als eerste aanzet tot datagedreven sturing.


## 2. Verbetervoorstellen (TO-BE)
Op basis van de AS-IS analyse in hoofdstuk 1 — Analyse huidige situatie worden twee verbetervoorstellen geformuleerd conform het *kaizen*-principe: *gericht op het structureel en stapsgewijs elimineren van de geïdentificeerde verspillingen.* Beide voorstellen zijn direct gericht op de root causes die het Ishikawa-diagram heeft blootgelegd: de ontbrekende ICT-koppeling en het ontbreken van gestandaardiseerd werk. De voorstellen worden beschreven op hoofdlijnen — verdere uitwerking volgt in een eventuele vervolgopdracht.


### 2.1 Verbetervoorstel 1 — ERP-koppeling kentekenregistratie

#### 2.1.1 Wat is het voorstel?
Het eerste verbetervoorstel betreft het koppelen van alle procesondersteunende systemen aan het ERP van WannaBike. Concreet gaat het om twee integraties: 
- het eigen kentekenregistratiesysteem van WannaBike, dat momenteel wordt beheerd door de externe beveiligingsdienst maar niet gekoppeld is aan het ERP, zodat geregistreerde kentekens direct en automatisch in het ERP worden verwerkt, en 
- het intranetformulier voor pilot-aanmelding, zodat HRM niet langer dezelfde gegevens in meerdere systemen hoeft in te voeren.


#### 2.1.2 Waarom dit voorstel? Koppeling naar AS-IS analyse
Dit voorstel vloeit direct voort uit de twee analysetechnieken in hoofdstuk 1:
- **Muda-analyse (7+1 Verspillingen):** *alle geïdentificeerde wastes — transport, inventory, motion, wachten, overbewerking, fouten en onbenut talent — zijn terug te voeren op de ontbrekende systeemkoppelingen.* Een directe ERP-integratie elimineert ze in één ingreep.
- **Ishikawa-diagram:** de technische root cause is expliciet vastgesteld als 'kentekenregistratiesysteem niet gekoppeld aan ERP — eigen systeem zonder ERP-integratie.' Dit voorstel pakt die root cause direct aan.

Bovendien illustreert dit voorstel een kernprincipe uit de Lean-theorie: **ICT-inrichting bepaalt direct de kwaliteit van een bedrijfsproces**. Zolang systemen niet op elkaar zijn aangesloten, ontstaan handmatige tussenlagen die foutgevoelig zijn, verspilling creëren en procesbeheersing ondermijnen.


#### 2.1.3 Welke wastes worden geëlimineerd?

| Waste (TIMWOODS) | Huidige situatie | Na ERP-koppeling |
| --- | --- | --- |
| T — Transport | Kentekenlijst per e-mail van beveiliging naar HRM | Directe registratie in ERP — e-mailstroom vervalt |
| I — Inventory | Deelnemerslijst bijgehouden in aparte Excel buiten ERP | Deelnemersdata in ERP — losse Excel vervalt |
| M — Motion | HRM voert zelfde gegevens in ERP, intranet én Excel in | Intranet-ERP koppeling — één invoer volstaat |
| W — Wachten | HRM wacht een maand op de kentekenlijst | Real-time registratie — maandelijkse vertraging vervalt |
| O — Overbewerking | Hao Chen verwerkt data opnieuw via eigen applicatie | Applicatie overbodig — ERP verwerkt automatisch |
| D — Defects | Geen jidoka — fouten onzichtbaar en onstopbaar | ERP signaleert overtredingen automatisch (jidoka gerealiseerd) |
| +1 — Skills | Hao Chens kennis en tijd gaan op aan handmatig werk | Kennis inzetbaar elders — proces wordt persoonsonafhankelijk |



#### 2.1.4 Verwacht effect
Na realisatie van de ERP-koppeling:
- ***Jidoka* wordt gerealiseerd**: overtredingen van de 3-dagenregel worden automatisch gesignaleerd zonder maandelijkse vertraging
- **Gestandaardiseerd werk wordt mogelijk**: het proces is niet meer afhankelijk van de kennis en applicatie van één persoon
- **Data wordt betrouwbaar**: de pilotevaluatie kan op basis van geverifieerde ERP-data worden uitgevoerd
- **BI-dashboard wordt mogelijk**: de ERP-koppeling is een randvoorwaarde voor voorstel 2 — zonder betrouwbare data heeft een dashboard geen waarde


De ERP-koppeling is de meest directe en impactvolle verbetering die WannaBike kan doorvoeren:*het elimineert alle zeven geïdentificeerde verspillingen en legt de technische basis voor alle verdere verbeteringen, waaronder het BI-dashboard*.



### 2.2 Verbetervoorstel 2 — Business Intelligence-dashboard (eerste aanzet)

#### 2.2.1 Wat is het voorstel?
Het tweede verbetervoorstel betreft een eerste aanzet tot een Business Intelligence-dashboard waarmee de écobonus-data inzichtelijk wordt gemaakt voor het management. 

Frank Oberndorff heeft expliciet aangegeven zelf te willen zien wat de effecten zijn van verschillende bonusbedragen en deelnamepercentages — en daarmee in staat te zijn een onderbouwde beslissing te nemen over permanente invoering.


#### 2.2.2 Waarom dit voorstel? Koppeling naar Lean
Dit voorstel is een directe toepassing van het Lean-principe *mieruka* — visueel management. *Mieruka* betekent dat informatie zo wordt gepresenteerd dat iedereen in één oogopslag de situatie begrijpt, zonder te hoeven wachten op rapporten of uitleg. In de huidige situatie duurt het soms weken voordat Frank gevraagde informatie ontvangt. Een BI-dashboard maakt deze informatie permanent en direct beschikbaar.

Frank's uitspraak in het gespreksverslag (memo p.17) sluit hier direct op aan: "Zelf kunnen spelen op een soort dashboard." Dit is precies wat mieruka beoogt: de beslisser heeft de informatie in handen, zonder afhankelijk te zijn van anderen.


#### 2.2.3 Wat toont het dashboard minimaal?
Als eerste aanzet toont het dashboard minimaal:
- het deelnamepercentage (duurzaam vs. fossiel), 
- een uitsplitsing naar vaste en flexmedewerkers, 
- de maandelijkse trend over de pilotperiode en een module waarmee Frank zelf kan spelen met bonusbedragen en deelnamepercentages — zoals hij expliciet heeft aangegeven in het gespreksverslag (memo p.17). 
- De verdere uitwerking volgt in een vervolgopdracht.



#### 2.2.4 Verwacht effect
Met het BI-dashboard beschikt Frank over actuele inzichten zonder afhankelijk te zijn van handmatige rapporten of HRM-medewerkers. ***In één oogopslag is zichtbaar of het pilotdoel — minimaal 50% duurzame deelname — is behaald***, uitgesplitst naar vaste en flexmedewerkers. 

Bovendien **kan Frank zelf scenario's doorspelen met verschillende bonusbedragen en deelnamepercentages**, zodat hij vóór juli 2026 een onderbouwde beslissing kan nemen over permanente invoering. Randvoorwaarde is dat voorstel 1 (ERP-koppeling) eerst wordt gerealiseerd.



### 2.3 Samenvatting verbetervoorstellen
De twee verbetervoorstellen vullen elkaar aan en bouwen op elkaar voort. 

Voorstel 1 (ERP-koppeling) lost de technische root cause op en legt de basis voor betrouwbare data.

 Voorstel 2 (BI-dashboard) bouwt hierop voort en geeft het management de tools om datagedreven te sturen. ***Het advies is om eerst de ERP-koppeling te realiseren — dit is de randvoorwaarde voor alle verdere verbeteringen.***



## 3. Reflectie

---

### ✅ Wat liep goed bij het maken van de opdracht

Bij het schrijven van het managementadviesrapport vond ik het opvallend hoe bevredigend de antwoorden waren die ik tegenkwam. Met name de **Ishikawa-methode** — waarbij je via een dialectisch vraagproces steeds dieper in de oorzaken van een probleem duikt — sprak mij enorm aan. In het dagelijks leven maak ik in gesprekken met vrienden over politiek of andere onderwerpen al veel gebruik van dialectisch denken, zij het niet op een systematische manier. Ik had ooit in een boek over Socrates genoten van zijn methode om mensen door middel van vragen te overtuigen van zijn eigen standpunt — maar met Ishikawa kreeg dit voor mij een meer systematische vorm: het gericht zoeken naar de grondoorzaak van een probleem.

Soms is het namelijk moeilijk om de kern van een probleem te vinden tussen alle verspreide gedachten die je hebt. **Lean-methoden** hebben mij geleerd dat systematische denkwijzen helpen om die verspreide ideeën te ordenen en met meer helderheid en inzicht naar een probleem of oplossing te kijken. Na een tijdje kunnen verspreide gedachten je zelfs zo uitputten dat je de neiging krijgt om problemen te vermijden — en juist dat voorkom je met deze methoden.

Dit was voor mij het belangrijkste dat goed ging. Sterker nog, ik wil de methoden die ik heb geleerd ook in mijn dagelijks leven toepassen. Als ik er meer tijd voor heb, wil ik boeken lezen die vergelijkbaar zijn maar minder technisch van aard. Daarnaast was ik ook tevreden over de oplossingen die ik via deze methoden heb gevonden — het gevoel iets concreets te hebben bereikt, maakte mij blij.

---

### ⚠️ Waar liep je tegenaan

De grootste uitdaging was de **opdrachtafstemming**. Omdat dit onderdeel abstracter is en meer op theoretisch niveau blijft, was het zonder enige voorafgaande ervaring moeilijk in te schatten waar en hoe te beginnen en welke technieken te kiezen. Toch was een goede structuur hier essentieel, want het managementadviesrapport zou hier volledig op worden gebouwd.

> Als in het begin een verkeerde keuze gemaakt wordt, kan dat — vergelijkbaar met een verkeerd dichtgeknoopte knoop — tegen het einde logaritmisch uitgroeien tot steeds grotere problemen waar geen touw meer aan vast te knopen valt.

Om die reden kostte dit onderdeel mij de meeste moeite.

---

### 🔄 Wat zou je een volgende keer of met meer tijd anders doen

Als ik meer tijd had gehad — en geen **staatsexamen** had hoeven voorbereiden — had ik de hoofdstukken uit het Lean Management-boek die mij aanspraken grondiger willen doorlezen om de filosofie echt te doorgronden. Daarnaast had ik die kennis willen verdiepen via YouTube of andere visuele middelen, zodat het niet bij memoriseren blijft maar werkelijk een *verworven inzicht* wordt. Tegelijkertijd denk ik dat dit vanzelf zal komen naarmate ik deze methoden blijf toepassen in de praktijk.

Hoe dan ook heeft deze opdracht mij in ieder geval een nieuwe blik gegeven. We hadden wel eens gehoord van zulke methoden, maar voelden nooit de noodzaak om er echt in te duiken. Ook al is het op een verplichte manier gegaan — ik ben blij dat ik ermee kennis heb gemaakt, want het heeft mijn manier van kijken naar problemen **blijvend veranderd**.

---

# 4. Informatieanalyse

## 1. Inleiding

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
Barreto de Mattos — vastgesteld via interviews (zie Bijlage 3 — Interviewverslag) — wordt
vertaald naar functionele eisen, informatiemodellen en voorbeeldschermen. Daarmee vormt de
informatieanalyse de brug tussen de procesanalyse (BPM) en de daadwerkelijke bouw van de
BI-oplossing in een volgende fase.


---

## 2. Selectie van KPI's en PPI's

Voor de écobonus-pilot zijn twee KPI's geselecteerd die direct aansluiten op de
informatiebehoefte van de eindgebruikers (PilotUS01, PilotUS03, PilotUS05). De indicatoren
zijn rechtstreeks af te leiden uit de geselecteerde user stories.

---

### KPI 1 — Deelnamepercentage écobonus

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

### KPI 2 — Maandelijkse groei van het deelnamepercentage

| | |
|---|---|
| **Type** | KPI (Key Performance Indicator) |
| **Toelichting** | PilotUS03 vraagt om inzicht in de trend over tijd: groeit het deelnamepercentage, stagneert het, of daalt het? Deze KPI maakt die beweging meetbaar als een maandelijkse verandering. Een positieve waarde betekent groei richting de 50%-doelstelling; een negatieve waarde is een signaal dat deelnemers uitstappen. Frank Oberndorff kan hiermee beoordelen of de pilot op koers ligt en wanneer de drempel voor het eerst bereikt werd. **Let op:** januari 2025 toont een structurele breuk doordat flexwerkers aan de noemer worden toegevoegd. De gemeten daling in dat maand weerspiegelt geen echte uitstroom, maar een vergrote noemer. Het dashboard markeert dit moment met een annotatie. |
| **Rekenformule** | Deelnamepercentage(maand m) − Deelnamepercentage(maand m−1) |
| **Streefwaarde** | > 0 (groeiend); bij ≥ 50% in enige maand: drempel bereikt |
| **Databron** | ERP (deelname start-/einddatum per medewerker) |
| **Data-update frequentie** | Maandelijks — deelname-wijzigingen worden altijd per de 1e van de maand in het ERP geregistreerd; een kortere periode levert geen zinvol verschil op |

---

### PPI 1 — Nalevingspercentage 3-dagenregel

| | |
|---|---|
| **Type** | PPI (Process Performance Indicator) |
| **Toelichting** | De 3-dagenregel is de gedragsregel die aan deelname is verbonden: een deelnemer mag maximaal drie keer per maand fossiel parkeren op het bedrijfsparkeerterrein. Overschrijding leidt tot inhouding van de écobonus die maand. Dit percentage meet of de geregistreerde deelname het werkelijke reisgedrag weerspiegelt — het geeft antwoord op het "daadwerkelijk" in de onderzoeksvraag. Een laag nalevingspercentage betekent dat de deelnamecijfers (KPI 1) de werkelijkheid overschatten. De berekening wordt uitgevoerd op de ruwe kentekendata van de beveiligingsdienst — de applicatie van Hao Chen wordt niet gebruikt omdat deze nooit extern is geverifieerd. |
| **Rekenformule** | (Aantal actieve deelnemers met ≤ 3 unieke dagen fossiel parkeren in de maand / Totaal aantal actieve deelnemers in die maand) × 100% — tel het aantal unieke registratiedatums per deelnemer per maand (`DISTINCTCOUNT` op `Registratiedatum`), niet het aantal registratierijen |
| **Streefwaarde** | Zo hoog mogelijk; maanden met nalevingspercentage < 90% worden als risico gemarkeerd |
| **Databron** | Kentekenregistratie Excel (beveiligingsdienst) gekruist met ERP-deelnamelijst |
| **Meetfrequentie** | Maandelijks |

---

### Overzicht

| # | Naam | Type | Streefwaarde | Databron | User story |
|---|---|---|---|---|---|
| KPI 1 | Deelnamepercentage écobonus | KPI | ≥ 50% | ERP | PilotUS01 |
| KPI 2 | Maandelijkse groei deelnamepercentage | KPI | > 0 | ERP | PilotUS03 |
| PPI 1 | Nalevingspercentage 3-dagenregel | PPI | Maximaliseren | Kentekenregistratie Excel + ERP | PilotUS05 |


---

## 3. User Stories, Informatiebehoeften en Afgeleide Gegevens

**Onderzoeksvraag:** Is het pilotdoel — minimaal 50% duurzame deelname — daadwerkelijk behaald?

**Geselecteerde user stories:** PilotUS01, PilotUS03, PilotUS05

---

### 3.1 User stories met informatiebehoeften en concrete gegevens

| User Story | Informatiebehoefte | Concrete Gegevens |
|---|---|---|
| **PilotUS01** — Als CEO wil ik het totale percentage duurzame deelname over de pilotperiode kunnen inzien, zodat ik direct kan beoordelen of het pilotdoel van minimaal 50% is behaald. | Een directe ja/nee-indicatie of de 50%-doelstelling is behaald, aangevuld met het exacte percentage op een gekozen moment. De nadruk ligt op de huidige stand — niet op de ontwikkeling ervan. | — Aantal actieve deelnemers per tijdperiode<br>— Aantal in aanmerking komende medewerkers (State of Washington, hoofdvestiging)<br>— Deelname start-/einddatum per medewerker<br>— Medewerkerstype (vast / flex)<br>— Vestiging / locatie<br>— Pilotperiode (jan. 2024 – dec. 2025)<br>— Doelstelling: 50% |
| **PilotUS03** — Als CEO wil ik het deelnamepercentage over de gehele pilotperiode kunnen volgen op verschillende tijdniveaus (maand, jaar en totaal), zodat ik kan beoordelen of en wanneer de 50%-doelstelling werd bereikt. | Inzicht in de beweging van het deelnamepercentage over de tijd: wanneer werd de 50%-drempel bereikt, hoe heeft het percentage zich ontwikkeld, en zijn er zichtbare trendbreuken door wijzigingen in de pilot (instroom flex, elektrisch toegestaan, verlenging)? | — Deelnamepercentage per kalendermaand (jan. 2024 – dec. 2025)<br>— Deelname start-/einddatum per medewerker<br>— Tijdgranulariteit: maand / jaar / totaal<br>— Sleutelmomenten: jan. 2025 (instroom flex), mei 2025 (elektrisch toegestaan), jul. 2025 (pilotverlenging)<br>— Medewerkerstype (vast / flex) |
| **PilotUS05** — Als HRM-manager wil ik kunnen zien hoeveel ingeschreven deelnemers de pilot-voorwaarden ook daadwerkelijk naleven (max. 3x fossiel per maand), zodat ik kan beoordelen of de geregistreerde deelname het werkelijke reisgedrag weerspiegelt. | Inzicht in het nalevingspercentage van de 3-dagenregel per maand: welk aandeel van de ingeschreven deelnemers heeft de fossiele parkeerlimiet niet overschreden, en bij hoeveel deelnemers is de vergoeding ingehouden. | — Kentekenregistraties per medewerker per maand (Excel beveiligingsdienst)<br>— Deelnamelijst uit ERP (start-/einddatum per medewerker)<br>— Aantal unieke fossiele parkeerdagen per deelnemer per maand<br>— Drempelwaarde: max. 3 unieke fossiele parkeerdagen per maand<br>— Maanden met inhouding van vergoeding (overtreding > 3 dagen)<br>— Medewerkerstype (vast / flex) |

---

### 3.2 Acceptatiecriteria per user story

#### PilotUS01

- Een KPI card toont het deelnamepercentage: (actieve duurzame deelnemers ÷ in aanmerking komende medewerkers) × 100.
- De doelstelling van 50% is als referentielijn zichtbaar.
- De card kleurt groen bij ≥ 50%; rood bij < 50%.
- De gebruiker kan filteren op tijdperiode (maand, kwartaal, jaar).
- De noemer bevat uitsluitend medewerkers in de State of Washington op de hoofdvestiging.
- De noemer is tijdsafhankelijk: vaste medewerkers tellen mee vanaf januari 2024; flexwerkers vanaf januari 2025.

#### PilotUS03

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

#### PilotUS05

- Een matrix toont per maand: ingeschreven deelnemers, aantal met ≤ 3 unieke fossiele parkeerdagen, nalevingspercentage.
- Conditionele opmaak markeert maanden met nalevingspercentage < 90% in oranje.
- De data combineert de kentekenregistratie (excel bedrijfsveiligheid) met de ERP-deelnamelijst.
- De gebruiker kan filteren op maand en medewerkerstype.
- Een card toont het aantal deelnemers bij wie de vergoeding is ingehouden wegens overtreding van de 3-dagenregel, uitgesplitst per maand.
- ⚠️ De berekening gebeurt rechtstreeks vanuit de ruwe kentekendata — niet vanuit de applicatie van Hao Chen, omdat deze nooit extern is geverifieerd.


---

## 4. Conceptueel Gegevensmodel (ERD)

> Gebaseerd op de concrete gegevens uit §3 (PilotUS01, PilotUS03, PilotUS05).
> Het model beschrijft welke gegevens nodig zijn voor het BI-dashboard en hoe ze samenhangen.

---

### Entiteiten en attributen

#### VESTIGING
| Attribuut | Type | Toelichting |
|---|---|---|
| VestigingID *(PK)* | Getal | Unieke identifier |
| Naam | Tekst | Bijv. "Hoofdvestiging" |
| Stad | Tekst | Bijv. "Seattle" |
| Staat | Tekst | Bijv. "Washington" |

---

#### MEDEWERKER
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

#### DEELNAME
| Attribuut | Type | Toelichting |
|---|---|---|
| DeelnameID *(PK)* | Getal | Unieke identifier |
| MedewerkerID *(FK)* | Getal | Verwijzing naar MEDEWERKER |
| Startdatum | Datum | Altijd de 1e van een maand (ERP-regel) |
| Einddatum | Datum | Altijd de 1e van een maand; leeg = nog actief |

> Een medewerker kan meerdere deelnameperioden hebben (max. 2 wisselingen per jaar).

---

#### VOERTUIG
| Attribuut | Type | Toelichting |
|---|---|---|
| Kenteken *(PK)* | Tekst | Kentekennummer als unieke sleutel |
| MedewerkerID *(FK)* | Getal | Verwijzing naar MEDEWERKER (eigenaar) |
| Voertuigtype | Tekst | "fossiel" of "elektrisch" (E-kenteken = elektrisch) |

> Eén medewerker kan nul of meer voertuigen hebben: nul bij OV- of fietsdeelnemers, één of meer bij deelnemers met een auto (bijv. fossiel én elektrisch).
> Het voertuigtype is een eigenschap van het voertuig, niet van de registratie.

---

#### KENTEKENREGISTRATIE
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

### Relaties

| Van | Relatie | Naar | Toelichting |
|---|---|---|---|
| VESTIGING | 1 : N | MEDEWERKER | Één vestiging heeft meerdere medewerkers |
| MEDEWERKER | 1 : 0..N | DEELNAME | Één medewerker kan nul of meer deelnameperioden hebben — niet-deelnemers hebben geen DEELNAME-record maar tellen wél mee in de noemer van KPI 1 |
| MEDEWERKER | 0..N | VOERTUIG | Één medewerker kan nul of meer voertuigen hebben (bijv. geen auto bij OV/fiets-deelnemers) |
| VOERTUIG | 0..N | KENTEKENREGISTRATIE | Één voertuig kan nul of meer parkeerregistraties hebben (de eigenaar kan ook met OV of fiets zijn gekomen) |

---

### Diagram

<div align="center">
  <img src="../BPM/IA/assets/erd.png" width="1000">

  <sub><i>Figuur 4: Conceptueel gegevensmodel (ERD) — WannaBike écobonus pilot</i><br>Geel = primaire sleutel (PK), oranje = vreemde sleutel (FK).</sub>
</div>

---

### Aandachtspunten voor het diagram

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

## 5. Use Case Diagram

> Het diagram toont de actoren en use cases voor het BI-dashboard écobonus pilot.
> Gebaseerd op: PilotUS01, PilotUS03, PilotUS05.

---

### Diagram

<div align="center">
  <img src="../BPM/IA/assets/uml_usecase.png" width="900">

  <sub><i>Figuur 5: Use case diagram — BI-Dashboard Écobonus Pilot</i><br>Blauw = Frank Oberndorff (CEO); groen = Paula Barreto de Mattos (HRM-manager).</sub>
</div>

---

### Toelichting

| Element | Keuze | Reden |
|---|---|---|
| Primary actoren | Frank (CEO), Paula (HRM-manager) | Beide eindgebruikers uit memo/interviews |
| Secondary actoren | — | Power BI gebruikt Import mode: ERP-data is al geladen vóór de use case start; geen live systeemkoppeling tijdens het gebruik |
| UC1 + UC3 | Frank | CEO wil pilotdoel beoordelen (stand + trend) |
| UC2 | Paula | HRM-manager controleert naleving gedragsregel |

---

### Use Case beschrijvingen

#### UC1 — Deelnamepercentage inzien (PilotUS01)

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

#### UC2 — Nalevingspercentage 3-dagenregel controleren (PilotUS05)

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

#### UC3 — Deelnametrend over tijd volgen (PilotUS03)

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

## 6. Voorbeeldschermen (Wireframes)

> Schematische weergave van de drie dashboardpagina's, één per use case.
> Gebaseerd op de acceptatiecriteria uit §3.2.

---

### Wireframe 1 — Deelnamepercentage inzien (UC1 / PilotUS01)

<div align="center">
  <img src="../BPM/IA/assets/Wireframe_1_Pilotdoel_v2.png" width="1000">

  <sub><i>Figuur 6a: Wireframe 1 — Pilotdoel (UC1 / PilotUS01)</i><br>KPI cards + donut chart deelnamepercentage.</sub>
</div>

**Onderbouwing ontwerpkeuzes:**

| Element | Keuze | Reden |
|---|---|---|
| KPI card (groot, groen/rood) | Directe ja/nee-indicatie | Frank wil in één oogopslag zien of doel behaald is |
| Drie KPI cards naast elkaar | Stand + context | Percentage alleen is niet genoeg — aantallen geven context |
| Donut chart (█ = duurzaam, ░ = niet-deel.) | Verhouding deelname | Visueel intuïtief voor deel/geheel; kleurvulling maakt onderscheid direct zichtbaar |
| Slicer tijdperiode + medewerkerstype | Filtergemak | Gebruiker kiest zelf het moment en de doelgroep |

---

### Wireframe 2 — Deelnametrend over tijd volgen (UC3 / PilotUS03)

<div align="center">
  <img src="../BPM/IA/assets/Wireframe_2_Trend_v3.png" width="1000">

  <sub><i>Figuur 6b: Wireframe 2 — Trend (UC3 / PilotUS03)</i><br>Line chart met doellijn en annotaties op sleutelmomenten.</sub>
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

### Wireframe 3 — Nalevingspercentage 3-dagenregel controleren (UC2 / PilotUS05)

<div align="center">
  <img src="../BPM/IA/assets/Wireframe_3_Naleving_v2.png" width="1000">

  <sub><i>Figuur 6c: Wireframe 3 — Naleving (UC2 / PilotUS05)</i><br>Matrix met conditionele opmaak (oranje &lt; 90%) en databronvermelding.</sub>
</div>

**Onderbouwing ontwerpkeuzes:**

| Element | Keuze | Reden |
|---|---|---|
| Matrix (tabel per maand) | Gedetailleerd overzicht | Paula wil per maand zien waar afwijkingen zitten |
| Oranje markering ░░░ < 90% | Conditionele opmaak | Direct zichtbaar welke maanden aandacht vereisen |
| Card "Inhoudingen" | Actie-indicator | Aantal gevallen waarbij bonus daadwerkelijk is ingehouden |
| ⚠ Toelichting databron | Transparantie | Hao Chen's app is niet geverifieerd — gebruiker moet weten waarop berekening is gebaseerd |





---


## 7. Reflectie

---

### ✅ Wat ging goed

Deze opdracht was voor mij **echt leerzaam**. Ik heb het belang van een systematische informatieanalyse begrepen op een manier die ik daarvoor niet had. Tijdens de **brainstormsessies met kunstmatige intelligentie** heb ik veel nieuwe dingen geleerd, en de inzichten die ik opdeed heb ik bewust opgeslagen in de `methode`-map zodat ze niet verloren zouden gaan. Ik merk dat ik **steeds systematischer leer te werken**.

---

### ⚠️ Wat vond ik lastig

Vanuit BPM vertrekkend, de volgorde van **user story, use case, concrete gegevens, ERD, wireframe** en hoe elk onderdeel uit het vorige voortvloeit — dat in mijn hoofd op een rij krijgen en het totaalplaatje zien was moeilijk. Hiervoor heb ik veel vraag-en-antwoordsessies als brainstorm gevoerd met AI. De uitkomsten waren erg bevredigend en hadden het karakter van een **leidraad voor toekomstig werk**. Daarom heb ik ze opgeslagen in [`leernotitie_IA_aanpak.md`](../bib_IA/02_methode/leernotitie_IA_aanpak.md), toegespitst op dit HRM-project. Daarnaast wilde ik ook een algemene handleiding voor mezelf hebben en heb ik [`handleiding_IA_aanpak.md`](../../handleiding_IA_aanpak.md) opgesteld. Uitdagend, maar leerzaam.

---

### 🔄 Wat zou ik een volgende keer anders doen

Ik had bijna **vijftien user stories** uitgewerkt, maar gaandeweg besefte ik dat niet alles haalbaar was. Ik wilde mezelf niet overbelasten en daardoor moest ik me vanwege tijdgebrek beperken tot **PilotUS01, PilotUS03 en PilotUS05**. Als ik meer tijd had gehad, had ik graag alle negen user stories uit de definitieve map willen voltooien.

---

# 5. Dimensional Modeling

## 1. Inleiding

Het BPM-rapport stelde vast dat WannaBike's kentekenregistratie niet gekoppeld is aan het ERP, waardoor het pilotdoel (minimaal 50% duurzame deelname) niet meetbaar was. De informatieanalyse vertaalde die bevinding naar KPI's, PPI's en een conceptueel gegevensmodel (ERD) voor de écobonus-pilot.

Dit document beschrijft de volgende stap: het **dimensioneel model** dat de brug vormt tussen het ERD en de technische implementatie in een Data Warehouse. Het ERD beschrijft *welke* gegevens er zijn; het dimensioneel model beschrijft *hoe* die gegevens worden gestructureerd voor snelle en correcte bevraging in Power BI.

Het document omvat drie onderdelen: **brononderzoek** (welke systemen leveren welke gegevens), **sterschema** (feittabellen en dimensietabellen die de KPI's en PPI's ondersteunen) en **tabeldefinities** (kolommen, datatypes en transformatieregels per tabel).

De scope is gelijk aan de informatieanalyse: **PilotUS01, PilotUS03 en PilotUS05**. Kostensimulatie (ScenarioUS) valt buiten scope.

---

## 2. Brononderzoek

Het brononderzoek inventariseert welke bronsystemen de gegevens leveren die nodig zijn voor het dimensioneel model. De basis hiervoor zijn de vijf entiteiten uit het conceptueel gegevensmodel (ERD) dat in de informatieanalyse is opgesteld.

---

### 2.1 Bronsystemen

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

### 2.2 Staging-structuur

<div align="center">
  <img src="../DM/assets/Staging_diagram_eerd.png" width="1000">

  <sub><i>Figuur 7: Staging-structuur WannaBike_Staging — logische tabelrelaties (EERD)</i></sub>
</div>

---

### 2.3 Beperkingen en aannames bij de brondata

#### Afwijkingen ERD vs. werkelijkheid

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

#### Bevestigde keuzes (afgestemd met de opdrachtgever)

De onderstaande keuzes zijn voorgelegd aan en bevestigd door de opdrachtgever:

- **Medewerkerstype-mapping**: `SalariedFlag = 1` → vast, `SalariedFlag = 0` → flex. De opdrachtgever bevestigde dat er tijdens de pilotperiode geen typewijzigingen hebben plaatsgevonden. SCD Type 2 is desondanks toegepast als ontwerpkeuze — het model is hiermee voorbereid op eventuele wijzigingen in toekomstige perioden.
- **Voertuigtype stabiel**: de `EV`-kolom is actueel en ongewijzigd tijdens de gehele pilotperiode 2024–2025. Historiekbeheer is niet nodig — dit onderbouwt de keuze voor SCD Type 1 in DIM_VOERTUIG.
- **Eligibility-filter**: in aanmerking komende medewerkers worden bepaald via woonadres in Washington State (`Person_Address.StateProvinceID = 79`) (bevestigd door de opdrachtgever). Filteren op `PersonType` is niet betrouwbaar — sommige SalesReps wonen wél in Washington.
- **IsActiefDeelnemer**: de boolean `EcoBonus` in `HumanResources_Employee` toont alleen de huidige deelnamestatus. Bij een medewerker die zich tussentijds heeft uitgeschreven en later opnieuw ingeschreven, is de tussenliggende periode niet zichtbaar in de boolean. Bron voor `IsActiefDeelnemer` is daarom altijd `HumanResources_EcoBonus` (StartDate / EndDate) — deze tabel legt elke in- en uitschrijving vast als een aparte rij.
- **Kentekendata**: de ruwe Excel van de beveiligingsdienst is de enige betrouwbare bron voor parkeerbewegingen. De applicatie van Hao Chen is niet als databron gebruikt — de verificatie van zijn systeem is nooit extern bevestigd.

---

---

## 3. Sterschema

Een sterschema is een model bestaande uit één of meerdere feittabellen, omringd door dimensietabellen. Elke dimensie heeft een *primary key* (surrogate key — automatisch gegenereerd) en een *business key* (de natuurlijke sleutel uit het bronsysteem). De feittabel bevat meetbare feiten en verwijst via foreign keys naar de dimensies. Voor de écobonus-pilot zijn **twee feittabellen** ontworpen, elk voor een afzonderlijk meetdomein: deelname (KPI 1 en KPI 2) en parkeerregistratie (PPI 1).

---

### 3.1 Sterschema-diagram

<div align="center">
  <img src="../DM/assets/Sterschema.png" width="1000">

  <sub><i>Figuur 8: Sterschema WannaBike écobonus-pilot</i></sub>
</div>

<div align="center">
  <img src="../DM/assets/Sterschema_ssms.png" width="1000">

  <sub><i>Figuur 9: Sterschema WannaBike OLAP — gerealiseerd in SSMS</i></sub>
</div>

---

### 3.2 Feittabellen en granulariteit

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

### 3.3 Dimensietabellen en ontwerpkeuzes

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

## 4. Tabeldefinities

De tabeldefinities beschrijven per tabel de kolommen, datatypes, omschrijving, voorbeeld en herkomst. Per rij is zichtbaar welke bronkolom wordt gebruikt, zodat de ETL-bouwer een eenduidige bron→doel-mapping heeft.

> \* PK = primary key, FK = foreign key, INT = integer, AI = auto increment, NN = not null, UQ = uniek, BIT = boolean (0/1). SCD = slowly changing dimension.

---

### 4.1 Dimensietabellen

#### DIM_DATUM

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

#### DIM_MEDEWERKER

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

#### DIM_VOERTUIG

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

#### DIM_VESTIGING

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

### 4.2 Feittabellen

Het model bevat twee afzonderlijke feittabellen omdat de te meten verschijnselen een fundamenteel verschillende granulariteit en databron hebben. `FEIT_DEELNAME_MAAND_V2` registreert de deelnamestatus per medewerker per kalendermaand op basis van ERP-gegevens en ondersteunt KPI 1 en KPI 2. `FEIT_PARKEERREGISTRATIE` registreert parkeerbewegingen per kenteken per dag op basis van de Excel van de beveiligingsdienst en ondersteunt PPI 1. Beide tabellen samenvoegen tot één feittabel zou een fanout-probleem veroorzaken: de dagelijkse parkeerregistraties worden dan vermenigvuldigd met de maandelijkse snapshot-rijen, waardoor de nalevingstelling per medewerker incorrect wordt.

#### FEIT_DEELNAME_MAAND_V2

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

#### FEIT_PARKEERREGISTRATIE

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

---

# 6. Data Warehousing

## 1. Inleiding en ETL-architectuur

Het dimensioneel model dat in het vorige rapport is ontworpen, is in deze fase technisch gerealiseerd. Dat betekent: de gegevens zijn uit de bronsystemen gehaald, bewerkt en geladen in het sterschema. Dit proces wordt Extract, Transform, Load (ETL) genoemd en is uitgevoerd met **SQL Server Integration Services (SSIS)** in Visual Studio.

### ETL-architectuur

De ETL bestaat uit **twee databases** en **tien SSIS-pakketten**:

| Database | Rol | Inhoud |
|---|---|---|
| **WannaBike_Staging** | ETL Staging Area (OLTP) | Ruwe brondata als tussenopslag vóór transformatie |
| **WannaBike_OLAP** | Data Warehouse (OLAP) | Gevuld sterschema: dimensies + feittabellen |

<div align="center">
  <sub><i>Tabel 1: ETL-architectuur — databases en rollen</i></sub>
</div>

<div align="center">
  <img src="../DWH/assets/ssms_map_structuur_oltp_olap.png" width="500">

  <sub><i>Figuur 10: Structuur van de OLTP en OLAP database in SSMS</i></sub>
</div>

De ETL verloopt in drie fasen:

```
Fase 1 — Staging:   CSV-bestanden  →  WannaBike_Staging (stg_* tabellen)
Fase 2 — Dimensies: WannaBike_Staging  →  WannaBike_OLAP (DIM_* tabellen)
Fase 3 — Feiten:    WannaBike_Staging + WannaBike_OLAP  →  WannaBike_OLAP (FEIT_* tabellen)
```

De dimensies worden altijd vóór de feittabellen geladen, omdat de feittabellen surrogate keys opzoeken in de dimensies via lookup-transformaties.

---

## 2. Brondata verkregen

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

## 3. Gerealiseerde ETL

<div align="center">
  <img src="../DWH/assets/ssis_master_cf.png" width="1000">

  <sub><i>Figuur 11: Control flow MASTER.dtsx — overzicht van alle ETL-pakketten</i></sub>
</div>

### 3.1 Stagingfase: CSV → WannaBike_Staging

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

### 3.2 Dimensies laden

#### DIM_DATUM

DIM_DATUM is statisch gegenereerd via een SQL-script. De tabel bevat één rij per kalenderdag voor de periode 1-1-2023 t/m 31-12-2026. De datumattributen (Jaar, Kwartaal, Maand, MaandNaam, DagVanMaand, KwartaalLabel) zijn berekend vanuit de Datum-kolom. Er is geen SSIS-pakket voor DIM_DATUM; de tabel wordt éénmalig aangemaakt en hoeft niet bijgewerkt te worden.

#### DIM_VESTIGING

DIM_VESTIGING bevat één rij: de hoofdvestiging WannaBike in Seattle, Washington. De gegevens zijn handmatig ingevoerd via een SQL INSERT, omdat er geen bronbestand met vestigingsgegevens beschikbaar was. De VestigingSK is 1 en is hardcoded gebruikt in de feittabelpakketten.

#### DIM_MEDEWERKER — SCD Type 2 (`DIM_MEDEWERKER.dtsx`)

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
  <img src="../DWH/assets/ssis_dim_medewerker_df.png" width="1000">

  <sub><i>Figuur 12: Data Flow DIM_MEDEWERKER.dtsx</i></sub>
</div>

#### DIM_VOERTUIG — SCD Type 1 (`DIM_VOERTUIG.dtsx`)

DIM_VOERTUIG laadt de kentekengegevens uit stg_Employee (LicensePlateNumber + EV-veld). Vóór het laden wordt via een **Conditional Split** (`Filter Kenteken`) gefilterd: alleen rijen met een niet-null en niet-leeg `LicensePlateNumber` worden doorgelaten (`!ISNULL(LicensePlateNumber) && LicensePlateNumber != ""`). Medewerkers zonder geregistreerd kenteken worden niet opgenomen in DIM_VOERTUIG, wat de ≤ 290 rijen verklaart.

De implementatie werkt als TRUNCATE + volledig herladen: vóór de dataflow wordt `DIM_VOERTUIG` leeggemaakt, waarna alle geldige rijen opnieuw worden ingevoegd. Het EV-veld (uit stg_Employee) wordt via een Derived Column omgezet naar `IsElektrisch` (BIT): `(DT_BOOL)EV`. Dit veld wordt later in FEIT_PARKEERREGISTRATIE gebruikt voor het tijdsafhankelijke fossiel/elektrisch-filter.

<div align="center">
  <img src="../DWH/assets/ssis_dim_voertuig_df.png" width="1000">

  <sub><i>Figuur 13: Data Flow DIM_VOERTUIG.dtsx</i></sub>
</div>

---

### 3.3 Feittabellen laden

#### FEIT_DEELNAME_MAAND_V2 (`DIM_FEIT_DEELNAME_MAAND_V2.dtsx`)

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
  <img src="../DWH/assets/ssis_feit_deelname_maand_v2_df_part1.png" width="1000">

  <sub><i>Figuur 14a: Data Flow DIM_FEIT_DEELNAME_MAAND_V2.dtsx — deel 1</i></sub>
</div>

<div align="center">
  <img src="../DWH/assets/ssis_feit_deelname_maand_v2_df_part2.png" width="1000">

  <sub><i>Figuur 14b: Data Flow DIM_FEIT_DEELNAME_MAAND_V2.dtsx — deel 2</i></sub>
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
  <img src="../DWH/assets/ssis_feit_deelname_maand.png" width="1000">

  <sub><i>Figuur 15: Data Flow FEIT_DEELNAME_MAAND.dtsx</i></sub>
</div>

---

#### FEIT_PARKEERREGISTRATIE (`FEIT_PARKEERREGISTRATIE.dtsx`)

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
  <img src="../DWH/assets/ssis_feit_parkeerregistratie_df.png" width="1000">

  <sub><i>Figuur 16: Data Flow FEIT_PARKEERREGISTRATIE.dtsx</i></sub>
</div>

---

## 4. Sterschema gevuld — bewijs

<div align="center">
  <img src="../DWH/assets/ssis_master_cf_groen.png" width="1000">

  <sub><i>Figuur 17: MASTER.dtsx succesvol uitgevoerd — alle pakketten groen</i></sub>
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

## 5. Alternatieven en reflectie

### 5.1 Alternatieve ontwerpkeuzes

Bij de ETL-implementatie zijn op een aantal punten keuzes gemaakt waarbij een alternatieve aanpak denkbaar was. De voornaamste worden hieronder uitgelegd.

#### A — SCD Type 1 vs. Type 2 voor DIM_MEDEWERKER

| | Gekozen: SCD Type 2 | Alternatief: SCD Type 1 |
|---|---|---|
| **Werking** | Bij typewijziging: nieuwe rij; historiek bewaard | Bij typewijziging: bestaande rij overschrijven |
| **Voordeel** | Tijdsafhankelijke noemer KPI 1 correct berekend | Eenvoudiger implementatie |
| **Nadeel** | Complexere ETL (SCD-wizard + OLE DB Command) | Historisch medewerkerstype onherstelbaar verloren |
| **Reden keuze** | Zonder historiek is KPI 1 vóór januari 2025 incorrect: flexwerkers zouden retroactief meetellen in de noemer terwijl ze pas vanaf januari 2025 in aanmerking kwamen | — |

<div align="center">
  <sub><i>Tabel 9: Alternatief A — SCD Type 1 vs. Type 2 voor DIM_MEDEWERKER</i></sub>
</div>

#### B — TRUNCATE vs. incrementeel laden voor FEIT_DEELNAME_MAAND

| | Gekozen: TRUNCATE + herlaad | Alternatief: incrementeel |
|---|---|---|
| **Werking** | Tabel leeg; alle rijen opnieuw berekend | Alleen nieuwe/gewijzigde maanden bijwerken |
| **Voordeel** | Eenvoudig; altijd consistent met brondata | Sneller bij grote datasets |
| **Nadeel** | Alle 24 maanden × medewerkers worden elke keer herberekend | Als brondata voor een al geladen maand achteraf wordt gecorrigeerd (bijv. een verkeerde EcoBonus-startdatum), blijft de onjuiste waarde in de feittabel staan; extra logica nodig om zulke historische wijzigingen te detecteren |
| **Reden keuze** | De pilotperiode is beperkt (24 maanden), dus herlaad is snel. Incrementeel laden zou vereisen dat retroactieve bronwijzigingen worden gedetecteerd, wat extra complexiteit oplevert zonder significant tijdsvoordeel | — |

<div align="center">
  <sub><i>Tabel 10: Alternatief B — TRUNCATE vs. incrementeel voor FEIT_DEELNAME_MAAND</i></sub>
</div>

#### C — Incrementeel vs. volledig laden voor FEIT_PARKEERREGISTRATIE

| | Gekozen: incrementeel (@LastLoadDate) | Alternatief: TRUNCATE + herlaad |
|---|---|---|
| **Werking** | Alleen nieuwe parkeerregistraties laden | Elke keer alle 98.614 rijen opnieuw laden |
| **Voordeel** | Efficiënt; schaalbaar bij groeiende dataset | Altijd volledig consistent |
| **Nadeel** | Bij wijziging van een ETL-regel is handmatige TRUNCATE vereist | Langere laadtijd |
| **Reden keuze** | Parkeerdata is immutable (eenmaal geregistreerd, nooit gewijzigd). Incrementeel laden volstaat voor normale situaties. Bij aanpassing van de filterregel voor elektrische voertuigen was een eenmalige handmatige TRUNCATE nodig om de nieuwe regel toe te passen op historische data | — |

<div align="center">
  <sub><i>Tabel 11: Alternatief C — incrementeel vs. TRUNCATE voor FEIT_PARKEERREGISTRATIE</i></sub>
</div>

#### D — Hardcoded VestigingSK vs. lookup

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

### 5.2 Reflectie op complexiteiten

#### Input-complexiteiten

**Twee losgekoppelde bronsystemen:** het ERP (CSV-bestanden) en de parkeerdataregistratie zijn niet gekoppeld. Dit is de root cause die in het BPM-rapport is vastgesteld. Het Data Warehouse overbrugt deze kloof, maar de ETL moet zelf de verbinding leggen via EmployeeID en LicensePlateNumber als gemeenschappelijke sleutels.

**Niet-uniforme brondata:** de CSV-bestanden gebruiken deels string-kolommen voor velden die eigenlijk booleans of datums zijn (bijv. SalariedFlag als tekst "True"/"False", ArrivalDate als string in STG_ParkingLot). Dit vereist typeconversies in de ETL.

**Ontbrekende medewerkers:** 14 van de 290 medewerkers komen nooit voor in ParkingLot. Dit is geen datafout maar normaal gedrag (duurzaam forenzen of thuiswerken). In FEIT_PARKEERREGISTRATIE verschijnen zij simpelweg niet — er zijn geen registraties om te laden. In FEIT_DEELNAME_MAAND worden alle 290 medewerkers opgenomen via de cross join met DIM_MEDEWERKER, ongeacht of zij ooit parkeren.

#### ETL-complexiteiten

**Tijdsafhankelijk EV-filter:** de business rule voor PPI 1 is niet statisch — elektrische voertuigen zijn vóór mei 2025 niet-toegestaan en erna wel. Dit vereist een Conditional Split met een datum-expressie, wat in SSIS extra aandacht vereist voor datatypes (DT_DBDATE vs. string, DT_BOOL-vergelijking).

**SCD Type 2 met SSIS-wizard:** de SSIS SCD-wizard genereert een complexe dataflow met meerdere outputs (nieuwe rijen, gewijzigde rijen, ongewijzigde rijen). Het afsluiten van de oude rij (`MedewerkerstypeGeldigTot` invullen) vereist een aparte OLE DB Command-stap naast de normale Insert Destination. Dit maakt de dataflow moeilijker te doorgronden zonder documentatie.

**SSIS package-variabelen:** de SCD Wizard vereist een pakketvariabele `@[User::ETLDatum]` (DateTime) voor het vastleggen van de geldigheidsperiode bij typewijzigingen in DIM_MEDEWERKER. Het doorgeven van een waarde vanuit de Control Flow naar de Data Flow via een pakketvariabele is een SSIS-specifiek concept dat niet intuïtief is: de variabele moet expliciet op pakketniveau worden aangemaakt en gekoppeld worden aan de SCD Wizard-configuratie.

**Cross-database query in FEIT_DEELNAME_MAAND:** de bronquery voor FEIT_DEELNAME_MAAND benadert zowel WannaBike_OLAP (voor DIM_DATUM en DIM_MEDEWERKER) als WannaBike_Staging (voor stg_EcoBonus). Dit is functioneel correct maar creëert een koppeling tussen de twee databases, wat bij een productie-omgeving op afzonderlijke servers problemen kan geven.

**DT_BOOL-vergelijking in SSIS:** boolean-waarden in SSIS (DT_BOOL) kunnen niet vergeleken worden met integers. De expressie `IsElektrisch == 0` geeft een incompatibiliteitsfout; correct is `IsElektrisch == FALSE`. Dit is een niet-intuïtief gedrag van de SSIS-expressietaal.

#### DWH-complexiteiten

**Structurele breuk januari 2025:** de instroom van flexwerkers per januari 2025 vergroot de noemer van KPI 1 structureel. Dit is geen datafout maar een beleidswijziging. De SCD Type 2-implementatie en de tijdsafhankelijke `IsInAanmerking`-logica zorgen ervoor dat deze breuk correct wordt weergegeven in de rapportages. Zonder SCD Type 2 zou de breuk niet zichtbaar zijn.

**Interpretatie niet-toegestaan parkeren:** de definitie van "niet-toegestaan" was aanvankelijk onduidelijk voor elektrische voertuigen vóór mei 2025. Op basis van de memo ("elektrische auto's toegestaan per mei 2025") en in afstemming met de opdrachtgever is gekozen voor de volgende interpretatie: elektrische voertuigen vóór mei 2025 tellen mee als niet-toegestaan. Deze keuze had directe gevolgen voor de ETL (TRUNCATE + herlaad van FEIT_PARKEERREGISTRATIE) en de PPI 1-uitkomst (februari 2024: 75%).

---

# Bijlagen

## Bijlage 1 — BPMN: Registratie & Pilot Aanmelding (AS-IS)

<div align="center" style="page-break-before: always; page-break-inside: avoid;">
  <img src="../BPM/assets/Bijlage1_BPMN_Registratie.png" style="max-height: 85vh; width: auto;">
</div>

## Bijlage 2 — BPMN: Maandelijkse écobonus controle (AS-IS)

<div align="center" style="page-break-before: always; page-break-inside: avoid;">
  <img src="../BPM/assets/Bijlage2_BPMN_Controle.png" style="max-height: 85vh; width: auto;">
</div>

## Bijlage 3 — Interviewverslag

---

### Gespreksverslag HRM — WannaBike écobonus pilot

#### Gesprek met Frank Oberndorff (CEO)

"De pilot is nog niet goed geanalyseerd. Het proces om deel te kunnen nemen aan de écobonus was nooit echt helder in kaart gebracht. Dit moeten wij wel doen voordat wij een beslissing nemen of wij de écobonus regeling willen behouden. We weten eigenlijk niet of de pilot succesvol was. Doel was dat tot einde van de pilot minimaal 50% van onze medewerkers gebruik maakt van duurzame reismethoden. Ik weet niet of dat gelukt is."

"Wat ik uiteindelijk wil bereiken is een duidelijke visie op hoe onze medewerkers reizen voor woon-werkverkeer. Het is belangrijk voor ons om inzicht te krijgen in de kosten, maar ik wil ook weten hoeveel van hen duurzaam naar de hoofdvestiging komen en hoeveel nog steeds met hun eigen auto komen."

"Duurzaamheid is een kernwaarde voor WannaBike. We willen niet alleen onze ecologische voetafdruk verkleinen, maar ook een groen imago uitstralen naar onze klanten. Door inzicht te krijgen in het reisgedrag van onze medewerkers kunnen we gericht beleid ontwikkelen en stimuleren dat ze kiezen voor milieuvriendelijkere opties. Door voor de duurzame optie een bonus te geven willen wij ook als werkgever in de regio Seattle attractief blijven."

Op navraag werd ook nog het volgende duidelijk:

- Vaste medewerkers mochten sinds de start van de pilot (januari 2024) gebruik maken van de duurzaamheidsbonus; flexmedewerkers mochten vanaf januari 2025 meedoen. De écobonus bedroeg voor de looptijd van de pilot 25 cent per mile.
- Hoeveel vaste en flex medewerkers WannaBike heeft kon Paula niet zeggen. Zij zou het fijn vinden als zij dat zo spoedig mogelijk in een oogopslag zou kunnen zien.
- Frank wil alvorens de regeling permanent te maken (vanaf juli 2026) graag inzicht verkrijgen in de te verwachten kosten. Hij zou graag een aantal opties als scenario door kunnen spelen.

---

#### Gesprek met Paula Barreto de Mattos (HRM-manager)

**Vraag:** "Kun jij iets vertellen over de huidige werkwijze binnen HRM met betrekking tot de reiskostenvergoeding woon-werkverkeer?"

**Paula:** "Momenteel voeren we de gegevens van nieuwe medewerkers in ons systeem in en berekenen we hun reiskosten op basis van de kortste route van hun woonadres naar het werk (Google Maps). Wij hebben een Excel-bestand met de afstanden."

**Vraag:** "Hoe gaat HRM om met verzoeken voor duurzame reiskosten?"

**Paula:** "Werknemers kunnen een keer per jaar hun reismodus wijzigen naar een duurzame optie, zoals openbaar vervoer of fiets of elektrisch. Als ze terug wisselen van duurzaam naar fossiele auto, moeten ze dit direct aan ons melden. We controleren ook of de medewerkers die duurzaam willen reizen, zich aan hun keuze houden door middel van kentekenplaatcontroles bij onze parkeerplaats."

**Vraag:** "Wat gebeurt er als een medewerker met de duurzaamheidsbonus met de auto naar het werk komt?"

**Paula:** "Als we merkten dat een medewerker meer dan drie keer per maand met de auto kwam, hebben we hun duurzame reiskostenvergoeding voor deze maand ingehouden bij de volgende loonbetaling."

