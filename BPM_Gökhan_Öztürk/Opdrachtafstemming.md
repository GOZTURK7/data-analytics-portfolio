- [Opdrachtafstemming](#opdrachtafstemming)
- [1. Aanleiding](#1-aanleiding)
- [2. Probleem](#2-probleem)
- [3. Doel](#3-doel)
  - [3.1 Hoofdvraag](#31-hoofdvraag)
  - [3.2 Deelvragen](#32-deelvragen)
- [4. Aanpak](#4-aanpak)
  - [4.1 Deelvraag a — AS-IS proces (BPMN, Muda-Analyse(7+1 verspillingen))](#41-deelvraag-a--as-is-proces-bpmn-muda-analyse71-verspillingen)
  - [4.2 Deelvraag b — Databronnen beoordelen (Ishikawa)](#42-deelvraag-b--databronnen-beoordelen-ishikawa)
  - [4.3 Deelvraag c — Verbetervoorstellen (TO-BE: ERP-koppeling \& BI-dashboard)](#43-deelvraag-c--verbetervoorstellen-to-be-erp-koppeling--bi-dashboard)
- [5. Resultaat](#5-resultaat)

# Opdrachtafstemming

# 1. Aanleiding
WannaBike is een producent en handelaar van fietsen en fietsaccessoires, opgericht in de buurt van Seattle (Washington, VS). Het bedrijf is actief in Noord-Amerika (thuismarkt), Europa en Australië. De distributie verloopt B2B via fietsenwinkels (resellers) en, sinds de fietshype tijdens de Covid-pandemie, ook rechtstreeks online aan particuliere klanten (B2C). In totaal werken er circa 300 mensen bij WannaBike.

Het bedrijf is ingedeeld in de volgende afdelingen: Executive, General & Finance, Procurement, Manufacturing, Sales, Marketing en HRM. Dit onderzoek richt zich op de afdeling HRM. Deze afdeling bestaat uit 4 medewerkers onder leiding van Paula Barreto de Mattos. De afdeling is verantwoordelijk voor het registreren van nieuwe medewerkers in het ERP-systeem, het vaststellen van reiskostenvergoedingen en het beheren van de écobonus-pilot voor woon-werkverkeer.

Enkele maanden geleden is Frank Oberndorff aangetreden als nieuwe CEO van WannaBike. Frank heeft nauwelijks overdrachtsdocumentatie ontvangen. De interne processen zijn nooit structureel doorgelicht. Frank wil WannaBike transformeren tot een datagedreven organisatie en ziet duurzaamheid en de mens als kernwaarden voor het voortbestaan van het bedrijf.

WannaBike voert sinds 1 januari 2024 een pilot uit met een écobonus-regeling voor woon-werkverkeer. De pilot is inmiddels verlengd tot en met 31 december 2025. Frank wil vóór de beslissing over permanente invoering (gepland per juli 2026) weten of de pilot succesvol was en wat de te verwachten kosten zijn. De HRM-afdeling beschikt momenteel niet over betrouwbare data om deze vraag te beantwoorden.

# 2. Probleem
Het pilotproces is nooit helder in kaart gebracht en de dataverzameling is onbetrouwbaar. WannaBike beschikt over een eigen kentekenregistratiesysteem dat wordt beheerd door een externe beveiligingsdienst, maar niet gekoppeld is aan de interne systemen van WannaBike. 

Aan het begin van elke maand stuurt de beveiligingsdienst een Excel-lijst met geregistreerde kentekens naar HRM. HRM-assistent Hao Chen gebruikt een zelf gebouwde applicatie om te controleren of deelnemers de 3-dagenregel hebben overschreden. Deze applicatie is niet geverifieerd en niet gekoppeld aan het ERP-systeem. Als gevolg hiervan is onbekend of het pilotdoel — minimaal 50% duurzame deelname — daadwerkelijk is behaald.

Daarnaast beschikt Frank over onvoldoende cijfermatig inzicht. Soms duurt het weken voordat hij opgevraagde informatie ontvangt, terwijl WannaBike beschikt over systemen waarin deze gegevens worden bijgehouden. 

Ook is er een tegenstrijdigheid aangetroffen: de procesbeschrijving vermeldt dat werknemers twee keer per jaar van reismodus mogen wisselen, terwijl Paula aangeeft dat dit slechts éénmaal per jaar is.

Bovendien ontbreekt inzicht in de aantallen vaste en flex medewerkers en hun deelname per categorie, waardoor noch het pilotdoel te meten is, noch een kostenscenario te berekenen.

Probleemeigenaar: Paula Barreto de Mattos (HRM Manager)

| Probleem | Norm | Ernst | Groei | Urgentie |
| --- | --- | --- | --- | --- |
| Geen betrouwbaar inzicht of pilotdoel (min. 50% duurzaam) is behaald | Min. 50% deelname duurzame reismethoden einde pilot (dec. 2025) | Hoog — pilotdoel aantoonbaar niet gemeten | Stabiel — het probleem (ontbrekende meting) groeit niet, het staat vast | Hoog — beslissing permanente invoering per juli 2026 |
| Kentekenregistratie niet gekoppeld aan ERP; controle via niet-geverifieerde app | Betrouwbare registratie parkeergedrag deelnemers | Hoog — enige controle via niet-geverifieerde app | Stabiel | Hoog — data moet nu beschikbaar zijn |
| Geen inzicht in aantallen vaste vs. flex medewerkers en deelname per categorie | Inzicht in medewerkerssamenstelling en deelname per categorie | Hoog — meting pilotdoel én kostenscenario beide onmogelijk | Geen groei verwacht | Hoog — zonder dit gegeven is noch het pilotdoel te meten, noch een kostenscenario te berekenen |
| Geen inzicht in te verwachten kosten bij permanente invoering | Frank wil kostenscenario's kunnen doorspelen | Hoog — CEO kan vóór juli 2026 geen onderbouwde beslissing nemen | Groeit bij permanente regeling | Hoog — beslissing vóór juli 2026 |


# 3. Doel
Het doel van dit onderzoek is de directie van WannaBike ***inzicht geven in hoeverre de écobonus-pilot erin is geslaagd minimaal 50% van de medewerkers duurzaam te laten reizen***, en welke variabelen de te ***verwachten kosten bepalen als de regeling per juli 2026 permanent wordt ingevoerd*** — zodat WannaBike haar doelstelling om duurzaamheid meetbaar te maken kan realiseren. De volgende vraag wordt hiertoe beantwoord:

## 3.1 Hoofdvraag
Hoe verloopt het huidige écobonus-proces bij WannaBike, welke verspillingen zijn daarin aanwezig, en welke verbetervoorstellen — waaronder een eerste aanzet tot een BI-oplossing — vloeien voort uit deze analyse, zodat de opdrachtgever vóór juli 2026 een onderbouwde beslissing kan nemen?

Deze hoofdvraag wordt onderzocht omdat Frank Oberndorff vóór juli 2026 een beslissing moet nemen over permanente invoering van de écobonus, en de huidige informatiepositie van de HRM-afdeling onvoldoende is om die beslissing op te baseren.

## 3.2 Deelvragen
De hoofdvraag valt uiteen in de volgende deelvragen. De antwoorden op a t/m c tellen op tot het antwoord op de hoofdvraag: a brengt het huidige proces en de verspillingen in kaart, b legt de root causes van de dataproblemen bloot, en c formuleert verbetervoorstellen inclusief een eerste aanzet tot een BI-oplossing.

a. Hoe verloopt het huidige HRM-proces rondom de écobonus-pilot (AS-IS) en in hoeverre wijkt dit af van de gestelde normen?
b. In hoeverre zijn de beschikbare data betrouwbaar en wat zijn de oorzaken van de onbetrouwbare dataverzameling?
c. Welke aanpassingen in het proces en de dataverzameling zijn nodig voor een betrouwbare permanente invoering, en hoe ziet een eerste aanzet tot een BI-dashboard eruit?

# 4. Aanpak
Om de hoofdvraag te beantwoorden worden de huidige situatie (AS-IS) en de gewenste situatie (TO-BE) van het écobonus-proces in kaart gebracht.
Per deelvraag is een specifieke mix van onderzoeksmethoden en informatiebronnen gekozen.
De aanpak is gebaseerd op het VVFPP-model uit de Lean-methodologie, waarbij het elimineren van muda (verspilling) en het realiseren van gestandaardiseerd werk centraal staan.

## 4.1 Deelvraag a — AS-IS proces (BPMN, Muda-Analyse (7+1 Verspillingen))
Het huidige écobonus-proces wordt in kaart gebracht met een BPMN-schema. Dit maakt alle processtappen, betrokken partijen en beslismomenten zichtbaar en toont direct waar normafwijkingen optreden.

Tot slot worden de Muda-Analyse (7+1 Verspillingen) geanalyseerd. Het huidige proces bevat meerdere NVA-activiteiten (niet-waarde-toevoegende activiteiten): de maandelijkse Excel-lijst per e-mail is een vorm van transportverspilling, de handmatige invoer in het ERP is foutgevoelig en overbodig zodra systemen gekoppeld zijn, en de dubbele controle via een aparte applicatie is overbewerking. Het ontbreken van gestandaardiseerd werk maakt het proces bovendien afhankelijk van de kennis van één persoon. De informatiebronnen zijn de procesbeschrijving HRM (memo p.16) en de gespreksverslagen van Paula Barreto de Mattos (memo p.18) en Frank Oberndorff (memo p.17).

## 4.2 Deelvraag b — Databronnen beoordelen (Ishikawa)
Omdat de betrouwbaarheid van de beschikbare registratiedata twijfelachtig is — er ontbreekt jidoka (het principe dat fouten direct zichtbaar en stopbaar zijn) in het huidige registratieproces — wordt een Ishikawa-diagram opgesteld om de oorzaken van de onbetrouwbare dataverzameling kwalitatief in kaart te brengen. De informatiebronnen zijn de procesbeschrijving HRM (memo p.16) en de gespreksverslagen van Paula Barreto de Mattos (memo p.18).

## 4.3 Deelvraag c — Verbetervoorstellen (TO-BE: ERP-koppeling & BI-dashboard)
Op basis van de bevindingen uit deelvragen a en b worden twee verbetervoorstellen geformuleerd. Het eerste voorstel betreft de koppeling van het kentekenregistratiesysteem aan het ERP — een directe aanpak van de technische root cause. Het tweede voorstel betreft een eerste aanzet tot een BI-dashboard als toepassing van mieruka (visueel management). De informatiebronnen zijn het gespreksverslag van Frank Oberndorff (memo p.17–18) en de bevindingen uit de AS-IS analyse.

| Deelvraag | HOE (methoden & technieken + informatiebronnen) | WAAROM deze aanpak | Leeswijzer |
| --- | --- | --- | --- |
| a) Hoe verloopt het AS-IS proces en wijkt dit af van de normen? | BPMN-schema, Muda-Analyse (7+1 Verspillingen). Bronnen: procesbeschrijving HRM (memo p.16), gespreksverslagen Paula + Frank. | BPMN maakt processtappen en normafwijkingen zichtbaar. Muda-Analyse (7+1 Verspillingen) identificeert NVA-activiteiten en ontbrekende standaardisatie. | 1.2 BPMN-schema's + 1.3 Lean Techniek 1 — Muda-Analyse (7+1 Verspillingen) |
| b) Hoe betrouwbaar zijn de beschikbare data en wat zijn de root causes van de onbetrouwbare dataverzameling? | Ishikawa-diagram. Bronnen: procesbeschrijving HRM (memo p.16), gespreksverslagen Paula + Frank. | Ishikawa brengt de oorzaken van ontbrekende jidoka in het registratieproces kwalitatief in kaart. | 1.4 Lean Techniek 2 — Ishikawa-diagram |
| c) Welke verbetervoorstellen vloeien voort uit de AS-IS analyse en hoe ziet een eerste aanzet tot een BI-oplossing eruit? | Lean verbetervoorstellen op hoofdlijnen (kaizen). Eerste aanzet BI-dashboard (mieruka). Bronnen: bevindingen AS-IS analyse, gespreksverslag Frank (memo p.17-18). | Kaizen en mieruka pakken de root causes direct aan en geven de opdrachtgever direct stuurinformatie. | 2. Verbetervoorstellen (TO-BE) |

# 5. Resultaat
De opdrachtgever ontvangt het managementadviesrapport als resultaat van dit onderzoek. Met dit rapport beschikt WannaBike over voldoende informatie om vóór juli 2026 een weloverwogen beslissing te nemen over de permanente invoering van de écobonus-regeling.
