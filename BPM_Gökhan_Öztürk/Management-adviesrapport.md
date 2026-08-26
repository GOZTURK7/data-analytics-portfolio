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

# 1. Analyse huidige situatie (AS-IS)

## 1.1 Inleiding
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





## 1.2 BPMN-schema's
*Om de huidige situatie inzichtelijk te maken* zijn twee BPMN-schema's opgesteld. Er is bewust gekozen voor twee aparte schema's omdat het om fundamenteel verschillende processen gaat: het eerste is éénmalig en registratiegericht, het tweede is maandelijks en controlegericht. Door ze te splitsen — conform het advies van de product owner — wordt direct duidelijk waar de knelpunten zitten.


### 1.2.1 Waarom BPMN als techniek?
Het BPMN-schema is gekozen omdat het de enige techniek is die ***processtappen***, ***actoren*** en ***beslismomenten*** *tegelijkertijd zichtbaar maakt.* Zonder dit schema was de rolverdeling tussen Werknemer, HRM en ERP-systeem niet inzichtelijk geweest. Bovendien maken de text annotations het mogelijk om NVA-activiteiten en knelpunten direct in het schema te markeren, zodat de lezer in één oogopslag ziet waar het proces afwijkt van de norm.


### 1.2.2 BPMN 1 — Registratie & Pilot aanmelding (AS-IS)
Het eerste schema beschrijft ***het éénmalige registratieproces***: een nieuwe medewerker wordt in het ERP ingevoerd en kan zich aanmelden voor de écobonus-pilot. Het proces start zodra een werknemer in dienst treedt.

<div align="center">
  <img src="assets/WannaBike – Registratie & Pilot Aanmelding (AS-IS).png" width="1000">

  <sub><i>Figuur 1: Registratie & Pilot Aanmelding (AS-IS)</i><br>Raadpleeg Bijlage 1 voor een vergrote weergave van dit schema.</sub>
</div>

Conclusies uit BPMN 1:
- Het intranetformulier is niet gekoppeld aan het ERP — HRM voert handmatig in (transport waste)
- De deelnemerslijst wordt bijgehouden in een aparte Excel buiten het ERP (overbewerking)
- Er is geen gestandaardiseerd werkproces vastgelegd — het proces is afhankelijk van individuele kennis





### 1.2.3 BPMN 2 — Maandelijkse écobonus controle (AS-IS)
Het tweede schema beschrijft ***het maandelijks terugkerende controleproces***. Dit schema is apart getekend *omdat het een andere set actoren heeft en structureel anders van aard is dan de registratie*.

<div align="center">
  <img src="assets/AS-IS proces — maandelijkse écobonus controle.png" width="1000">

  <sub><i>Figuur 2: Maandelijkse écobonus controle</i><br>Raadpleeg Bijlage 2 voor een vergrote weergave van dit schema.</sub>
</div>

Conclusies uit BPMN 2:
- Kentekenregistratie niet gekoppeld aan ERP — Excel per e-mail = transport waste + wachtverspilling (maandelijkse vertraging)
- Controle via niet-geverifieerde applicatie — geen *jidoka*: fouten zijn niet zichtbaar of stopbaar
- Eén persoon (Hao Chen) voert de gehele controle uit — gestandaardiseerd werk ontbreekt (+1 — Skills waste)
- Business rule nergens in ERP vastgelegd — overbewerking





## 1.3 Lean Techniek 1 — Muda-analyse (7+1 Verspillingen)

### 1.3.1 Waarom deze techniek?
De 7+1 verspillingen-analyse (*TIMWOODS*) is gekozen *omdat het een systematische manier is om alle NVA-activiteiten (niet-waarde-toevoegende activiteiten) in een proces te identificeren.* Door het BPMN-schema stap voor stap langs de zeven waste-categorieën te lopen, wordt zichtbaar welke activiteiten geen waarde toevoegen voor de klant en dus geëlimineerd kunnen worden. Deze techniek sluit direct aan op het muda-principe uit het TPS-huis en op stap 3 (Flow) van het VVFPP-model: het verwijderen van NVA-activiteiten.


### 1.3.2 Uitwerking — hoe is de analyse uitgevoerd?
De analyse is uitgevoerd door beide BPMN-schema's stap voor stap door te lopen en elke activiteit te toetsen aan de TIMWOODS-categorieën. Per gevonden verspilling is vastgesteld: uit welk BPMN het komt, welke processtap het betreft, welk Lean begrip van toepassing is en hoe het zich vertaalt naar de WannaBike-situatie.


| Waste (TIMWOODS) | BPMN | Processtap | Lean begrip | Beschrijving voor rapport |
| --- | --- | --- | --- | --- |
| T — Transport | BPMN 2 | Kentekenlijst ontvangen per e-mail | Transportverspilling | De kentekenlijst wordt maandelijks als Excel-bestand per e-mail verstuurd. Als de kentekenregistratie direct aan het ERP was gekoppeld, zou deze stap volledig wegvallen. |
| I — Inventory | BPMN 1+2 | Deelnemerslijst in Excel + ophalen | Voorraaadverspilling | De deelnemerslijst wordt bijgehouden in een aparte Excel-lijst buiten het ERP. Dit creëert een informatievoorraaad die niet gesynchroniseerd is en foutgevoelig is. |
| M — Motion | BPMN 1 | ERP invoer + intranet + Excel | Bewegingsverspilling | HRM voert dezelfde gegevens meerdere keren in: ERP, intranetformulier, Excel-lijst. Drie afzonderlijke handelingen voor één registratie. |
| W — Wachten | BPMN 2 | Timer start — begin van de maand | Wachtverspilling | HRM wacht elke maand op de kentekenlijst. Overtredingen uit week 1 zijn pas begin volgende maand zichtbaar. Real-time inzicht ontbreekt. |
| O — Overproductie | — | — | — | — |
| O — Overbewerking | BPMN 2 | Controle via eigen applicatie | Overbewerkingsverspilling | De kentekendata is al geregistreerd door het beveiligingssysteem. Hao Chen verwerkt deze opnieuw via zijn eigen applicatie. Bij directe ERP-koppeling overbodig. |
| D — Defects | BPMN 2 | Gateway: >3x fossiel? | Foutenverspilling (geen jidoka) | De applicatie van Hao Chen is nooit geverifieerd en niet gekoppeld aan het ERP. Fouten worden niet automatisch gesignaleerd. Onjuiste inhoudingsbeslissingen zijn mogelijk. |
| +1 — Skills | BPMN 1+2 | Volledige Hao Chen lane | Onbenut talent | Het gehele controleproces is afhankelijk van de kennis van Hao Chen. Geen gestandaardiseerd werk vastgelegd. Als hij uitvalt, stopt het proces. |



### 1.3.3 Conclusies
De analyse laat zien dat het écobonus-proces meerdere soorten verspilling bevat. *De dominante wastes zijn* **transport** (Excel per e-mail), **wachten** (maandelijkse vertraging), **overbewerking** (dubbele handmatige controle) en **fouten** (niet-geverifieerde app zonder jidoka). **De +1-waste skills** maakt zichtbaar dat de *organisatorische kwetsbaarheid direct samenhangt met het ontbreken van gestandaardiseerd werk*. De meeste verspillingen zijn terug te voeren op één root cause: 
- het kentekenregistratiesysteem is niet gekoppeld aan het ERP
 
een directe ICT-integratie zou transport waste, wachtverspilling en overbewerking in één ingreep elimineren.



## 1.4 Lean Techniek 2 — Ishikawa-diagram

### 1.4.1 Waarom deze techniek?
Het **Ishikawa-diagram** (ook wel *visgraatdiagram of oorzaak-gevolgdiagram*) is gekozen omdat de muda-analyse weliswaar laat *wát* er mis is, maar niet *waarom*. Het Ishikawa-diagram brengt de oorzaken van een probleem systematisch in kaart door steeds de vraag *'waarom?'* te stellen totdat de diepste oorzaak (root cause) gevonden is. Zo worden niet alleen de symptomen beschreven, maar ook de onderliggende oorzaken die in de verbetervoorstellen moeten worden aangepakt.


### 1.4.2 Uitwerking — hoe is het diagram opgesteld?

**Effect (hoofd van de vis):** Écobonus-data zijn onbetrouwbaar — *het pilotdoel (min. 50% duurzame deelname) is daardoor niet aantoonbaar.*

Voor de categorieën is gekozen voor de **logistieke indeling** (Proces / Besturing / Organisatie / Informatie), omdat het écobonus-controleproces een logistiek registratie- en controleproces is —*geen fysiek productieproces* of *dienstenproces*. Per categorie is steeds de vraag gesteld: *'welke oorzaak draagt bij aan het effect?'* en *'waarom bestaat die oorzaak?'* — totdat de root cause gevonden was.

| Categorie | Oorzaak (1e waarom) | Diepere oorzaak (2e waarom) | Root cause (3e waarom) | Root cause? | Voorstel |
| --- | --- | --- | --- | --- | --- |
| Proces | Geen gestandaardiseerd werkproces *(Paula: 1×/jaar; procesbeschrijving: 2×/jaar)* | Processtappen nooit gedocumenteerd — afspraken nergens schriftelijk vastgelegd | Geen formele proceseigenaar aangewezen binnen HRM | ✓ | VP 1 |
| Besturing | Geen jidoka in registratieproces *(Hao Chen: "nooit meer dan 3×" — geen onafh. controle)* | Applicatie Hao Chen nooit geverifieerd — geen kwaliteitsprotocol voor gebruikte tools | Controle niet ingebouwd in het systeem — alles handmatig ingericht | ✓ | VP 1 |
| Organisatie | Controle afhankelijk van één persoon *(Hao Chen sole owner van kennis en applicatie)* | Geen overdracht of documentatie vastgelegd — rolverdeling HRM / Hao Chen / beveiliging onduidelijk | Kennismonopolie bij Hao Chen — geen borging of back-up | ✓ | VP 1+2 |
| Informatie | Kentekenregistratie niet gekoppeld aan ERP *("Tot op heden bestaat er geen koppeling")* | Eigen systeem aangeschaft zonder integratieplanning — Excel per mail als tussenoplossing | Geen single source of truth — écobonus-data blijft buiten ERP en is niet verifieerbaar | ✓ | VP 1 → VP 2 |



<div align="center">
  <img src="assets/Ishikawa Diagram.png" width="1000">

  <sub><i>Figuur 3: Ishikawa-diagram — visuele weergave oorzaak-gevolg analyse</i></sub>
</div>


### 1.4.3 Conclusies
Uit het Ishikawa-diagram blijkt dat de onbetrouwbaarheid van de écobonus-data niet één enkele oorzaak heeft, maar voortkomt uit twee samenhangende root causes:

- **ICT-koppeling ontbreekt (technisch):** het kentekenregistratiesysteem is niet gekoppeld aan het ERP — er is geen single source of truth en jidoka is niet mogelijk. Dit wordt direct aangepakt via **Verbetervoorstel 1**.
- **Gestandaardiseerd werk ontbreekt (organisatorisch):** het controleproces is nooit gedocumenteerd, volledig afhankelijk van één persoon en heeft geen formele proceseigenaar. Dit wordt aangepakt via **Verbetervoorstel 1** (maakt proces persoonsonafhankelijk) en **Verbetervoorstel 2** (mieruka als fundament voor datagedreven sturing).

Zolang deze twee root causes niet worden aangepakt, blijven alle andere verbeteringen symptoombestrijding. De verbetervoorstellen in hoofdstuk 2 zijn dan ook direct op deze root causes gericht.



## 1.5 Samenvatting AS-IS
De analyse van de huidige situatie laat een consistent beeld zien: het écobonus-proces is nooit structureel in kaart gebracht en de dataverzameling is onbetrouwbaar. Uit de BPMN-schema's blijkt dat het proces versnipperd is over meerdere niet-gekoppelde systemen en afhankelijk is van de kennis van één persoon. De muda-analyse toont dat de dominante verspillingen transport, wachten en overbewerking zijn. Het Ishikawa-diagram legt de root causes bloot: een ontbrekende ICT-koppeling en het ontbreken van gestandaardiseerd werk.
**Het gevolg is dat WannaBike op dit moment niet kan vaststellen of het pilotdoel — minimaal 50% duurzame deelname — is behaald**. Frank Oberndorff kan daardoor vóór juli 2026 geen onderbouwde beslissing nemen over permanente invoering van de regeling.




In hoofdstuk 2 — Verbetervoorstellen (TO-BE) volgen twee voorstellen: 
- een ERP-koppeling voor de kentekenregistratie en 
- een Business Intelligence-dashboard als eerste aanzet tot datagedreven sturing.


# 2. Verbetervoorstellen (TO-BE)
Op basis van de AS-IS analyse in hoofdstuk 1 — Analyse huidige situatie worden twee verbetervoorstellen geformuleerd conform het *kaizen*-principe: *gericht op het structureel en stapsgewijs elimineren van de geïdentificeerde verspillingen.* Beide voorstellen zijn direct gericht op de root causes die het Ishikawa-diagram heeft blootgelegd: de ontbrekende ICT-koppeling en het ontbreken van gestandaardiseerd werk. De voorstellen worden beschreven op hoofdlijnen — verdere uitwerking volgt in een eventuele vervolgopdracht.


## 2.1 Verbetervoorstel 1 — ERP-koppeling kentekenregistratie

### 2.1.1 Wat is het voorstel?
Het eerste verbetervoorstel betreft het koppelen van alle procesondersteunende systemen aan het ERP van WannaBike. Concreet gaat het om twee integraties: 
- het eigen kentekenregistratiesysteem van WannaBike, dat momenteel wordt beheerd door de externe beveiligingsdienst maar niet gekoppeld is aan het ERP, zodat geregistreerde kentekens direct en automatisch in het ERP worden verwerkt, en 
- het intranetformulier voor pilot-aanmelding, zodat HRM niet langer dezelfde gegevens in meerdere systemen hoeft in te voeren.


### 2.1.2 Waarom dit voorstel? Koppeling naar AS-IS analyse
Dit voorstel vloeit direct voort uit de twee analysetechnieken in hoofdstuk 1:
- **Muda-analyse (7+1 Verspillingen):** *alle geïdentificeerde wastes — transport, inventory, motion, wachten, overbewerking, fouten en onbenut talent — zijn terug te voeren op de ontbrekende systeemkoppelingen.* Een directe ERP-integratie elimineert ze in één ingreep.
- **Ishikawa-diagram:** de technische root cause is expliciet vastgesteld als 'kentekenregistratiesysteem niet gekoppeld aan ERP — eigen systeem zonder ERP-integratie.' Dit voorstel pakt die root cause direct aan.

Bovendien illustreert dit voorstel een kernprincipe uit de Lean-theorie: **ICT-inrichting bepaalt direct de kwaliteit van een bedrijfsproces**. Zolang systemen niet op elkaar zijn aangesloten, ontstaan handmatige tussenlagen die foutgevoelig zijn, verspilling creëren en procesbeheersing ondermijnen.


### 2.1.3 Welke wastes worden geëlimineerd?

| Waste (TIMWOODS) | Huidige situatie | Na ERP-koppeling |
| --- | --- | --- |
| T — Transport | Kentekenlijst per e-mail van beveiliging naar HRM | Directe registratie in ERP — e-mailstroom vervalt |
| I — Inventory | Deelnemerslijst bijgehouden in aparte Excel buiten ERP | Deelnemersdata in ERP — losse Excel vervalt |
| M — Motion | HRM voert zelfde gegevens in ERP, intranet én Excel in | Intranet-ERP koppeling — één invoer volstaat |
| W — Wachten | HRM wacht een maand op de kentekenlijst | Real-time registratie — maandelijkse vertraging vervalt |
| O — Overbewerking | Hao Chen verwerkt data opnieuw via eigen applicatie | Applicatie overbodig — ERP verwerkt automatisch |
| D — Defects | Geen jidoka — fouten onzichtbaar en onstopbaar | ERP signaleert overtredingen automatisch (jidoka gerealiseerd) |
| +1 — Skills | Hao Chens kennis en tijd gaan op aan handmatig werk | Kennis inzetbaar elders — proces wordt persoonsonafhankelijk |



### 2.1.4 Verwacht effect
Na realisatie van de ERP-koppeling:
- ***Jidoka* wordt gerealiseerd**: overtredingen van de 3-dagenregel worden automatisch gesignaleerd zonder maandelijkse vertraging
- **Gestandaardiseerd werk wordt mogelijk**: het proces is niet meer afhankelijk van de kennis en applicatie van één persoon
- **Data wordt betrouwbaar**: de pilotevaluatie kan op basis van geverifieerde ERP-data worden uitgevoerd
- **BI-dashboard wordt mogelijk**: de ERP-koppeling is een randvoorwaarde voor voorstel 2 — zonder betrouwbare data heeft een dashboard geen waarde


De ERP-koppeling is de meest directe en impactvolle verbetering die WannaBike kan doorvoeren:*het elimineert alle zeven geïdentificeerde verspillingen en legt de technische basis voor alle verdere verbeteringen, waaronder het BI-dashboard*.



## 2.2 Verbetervoorstel 2 — Business Intelligence-dashboard (eerste aanzet)

### 2.2.1 Wat is het voorstel?
Het tweede verbetervoorstel betreft een eerste aanzet tot een Business Intelligence-dashboard waarmee de écobonus-data inzichtelijk wordt gemaakt voor het management. 

Frank Oberndorff heeft expliciet aangegeven zelf te willen zien wat de effecten zijn van verschillende bonusbedragen en deelnamepercentages — en daarmee in staat te zijn een onderbouwde beslissing te nemen over permanente invoering.


### 2.2.2 Waarom dit voorstel? Koppeling naar Lean
Dit voorstel is een directe toepassing van het Lean-principe *mieruka* — visueel management. *Mieruka* betekent dat informatie zo wordt gepresenteerd dat iedereen in één oogopslag de situatie begrijpt, zonder te hoeven wachten op rapporten of uitleg. In de huidige situatie duurt het soms weken voordat Frank gevraagde informatie ontvangt. Een BI-dashboard maakt deze informatie permanent en direct beschikbaar.

Frank's uitspraak in het gespreksverslag (memo p.17) sluit hier direct op aan: "Zelf kunnen spelen op een soort dashboard." Dit is precies wat mieruka beoogt: de beslisser heeft de informatie in handen, zonder afhankelijk te zijn van anderen.


### 2.2.3 Wat toont het dashboard minimaal?
Als eerste aanzet toont het dashboard minimaal:
- het deelnamepercentage (duurzaam vs. fossiel), 
- een uitsplitsing naar vaste en flexmedewerkers, 
- de maandelijkse trend over de pilotperiode en een module waarmee Frank zelf kan spelen met bonusbedragen en deelnamepercentages — zoals hij expliciet heeft aangegeven in het gespreksverslag (memo p.17). 
- De verdere uitwerking volgt in een vervolgopdracht.



### 2.2.4 Verwacht effect
Met het BI-dashboard beschikt Frank over actuele inzichten zonder afhankelijk te zijn van handmatige rapporten of HRM-medewerkers. ***In één oogopslag is zichtbaar of het pilotdoel — minimaal 50% duurzame deelname — is behaald***, uitgesplitst naar vaste en flexmedewerkers. 

Bovendien **kan Frank zelf scenario's doorspelen met verschillende bonusbedragen en deelnamepercentages**, zodat hij vóór juli 2026 een onderbouwde beslissing kan nemen over permanente invoering. Randvoorwaarde is dat voorstel 1 (ERP-koppeling) eerst wordt gerealiseerd.



## 2.3 Samenvatting verbetervoorstellen
De twee verbetervoorstellen vullen elkaar aan en bouwen op elkaar voort. 

Voorstel 1 (ERP-koppeling) lost de technische root cause op en legt de basis voor betrouwbare data.

 Voorstel 2 (BI-dashboard) bouwt hierop voort en geeft het management de tools om datagedreven te sturen. ***Het advies is om eerst de ERP-koppeling te realiseren — dit is de randvoorwaarde voor alle verdere verbeteringen.***


---

# Bijlagen

## Bijlage 1 — BPMN: Registratie & Pilot Aanmelding (AS-IS)

<div align="center" style="page-break-before: always; page-break-inside: avoid;">
  <img src="assets/Bijlage1_BPMN_Registratie.png" style="max-height: 85vh; width: auto;">
</div>

## Bijlage 2 — BPMN: Maandelijkse écobonus controle (AS-IS)

<div align="center" style="page-break-before: always; page-break-inside: avoid;">
  <img src="assets/Bijlage2_BPMN_Controle.png" style="max-height: 85vh; width: auto;">
</div>
