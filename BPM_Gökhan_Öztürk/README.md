# BPM — Business Process Management

**Project:** WannaBike écobonus pilot · **Auteur:** Gökhan Öztürk

---

## Inhoud

Dit onderdeel bevat de volledige procesanalyse van de écobonus-regeling bij WannaBike. Het traject bestaat uit een AS-IS analyse (hoe werkt het nu?) en twee concrete verbetervoorstellen (hoe moet het worden?).

---

## AS-IS analyse

### BPMN-schema's

Twee aparte schema's omdat het om fundamenteel verschillende processen gaat.

**BPMN 1 — Registratie & Pilot aanmelding (AS-IS)**  
Éénmalig proces: nieuwe medewerker wordt in ERP ingevoerd en meldt zich aan voor de pilot.

![BPMN 1 — Registratie & Pilot Aanmelding](assets/WannaBike%20–%20Registratie%20&%20Pilot%20Aanmelding%20(AS-IS).png)

**BPMN 2 — Maandelijkse écobonus controle (AS-IS)**  
Maandelijks terugkerend controleproces: kentekendata per e-mail, handmatige controle door Hao Chen.

![BPMN 2 — Maandelijkse controle](assets/AS-IS%20proces%20—%20maandelijkse%20écobonus%20controle.png)

> **Ontwerpkeuze:** Gekozen voor twee aparte schema's omdat de processen een ander type actoren en een andere cadans hebben. Samensmelten zou de knelpunten verhullen.

---

### Muda-analyse (7+1 Verspillingen)

Elk processtap uit beide BPMN-schema's getoetst aan de TIMWOODS-categorieën.

| Waste | Processtap | Beschrijving |
|---|---|---|
| **T** — Transport | Kentekenlijst per e-mail | Maandelijkse Excel-stroom vervalt bij directe ERP-koppeling |
| **I** — Inventory | Deelnemerslijst in Excel buiten ERP | Informatievoorraaad buiten het bronsysteem |
| **M** — Motion | Drievoudige invoer HRM | ERP + intranet + Excel voor één registratie |
| **W** — Wachten | Timer begin van de maand | Overtredingen pas volgende maand zichtbaar |
| **O** — Overbewerking | Hao Chen herverwerkt data | Kentekendata al geregistreerd door beveiliging |
| **D** — Defects | Gateway "3x fossiel?" | App nooit geverifieerd, geen jidoka |
| **+1** — Skills | Volledige Hao Chen lane | Kennismonopolie, geen gestandaardiseerd werk |

---

### Ishikawa-diagram

Root-cause analyse: waarom zijn de écobonus-data onbetrouwbaar?

![Ishikawa-diagram](assets/Ishikawa%20Diagram.png)

**Twee root causes:**
1. **ICT-koppeling ontbreekt (technisch)** — kentekenregistratie niet aan ERP gekoppeld
2. **Gestandaardiseerd werk ontbreekt (organisatorisch)** — proces afhankelijk van één persoon, nooit gedocumenteerd

> **Ontwerpkeuze:** Gekozen voor de logistieke Ishikawa-indeling (Proces / Besturing / Organisatie / Informatie) in plaats van de klassieke 6M, omdat het écobonus-controleproces een logistiek registratie- en controleproces is — geen productieproces.

---

## TO-BE verbetervoorstellen

| Voorstel | Beschrijving | Root cause die het aanpakt |
|---|---|---|
| **VP 1** — ERP-koppeling kentekenregistratie | Directe integratie beveiligingssysteem ↔ ERP; intranet-koppeling voor aanmelding | Technisch: ICT-koppeling ontbreekt |
| **VP 2** — BI-dashboard (eerste aanzet) | Mieruka: management heeft real-time inzicht zonder handmatige rapporten | Organisatorisch: persoonsonafhankelijk maken + datagedreven sturing |

> De ERP-koppeling (VP 1) is randvoorwaarde voor het BI-dashboard (VP 2): zonder betrouwbare brondata heeft een dashboard geen waarde.

---

## Bijlagen

![Bijlage 1 — BPMN Registratie (vergroot)](assets/Bijlage1_BPMN_Registratie.png)

![Bijlage 2 — BPMN Controle (vergroot)](assets/Bijlage2_BPMN_Controle.png)

---

*Onderdeel van het volledige WannaBike portfolio — zie [hoofdpagina](../README.md)*
