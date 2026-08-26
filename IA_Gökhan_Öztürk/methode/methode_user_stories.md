# Methode: User Stories voor IA-opdracht

> Dit document is een samenvatting van de methode die is ontwikkeld tijdens het werken aan de onderzoeksvraag "Is het pilotdoel — minimaal 50% duurzame deelname — daadwerkelijk behaald?"
> Volg deze stappen in plaats van opnieuw te beginnen voor een nieuwe onderzoeksvraag.

---

## Stap 1 — Onderzoeksvraag ontleden

Lees de onderzoeksvraag woord voor woord. Stel jezelf de volgende vragen:

| Vraag | Voorbeeld (pilot onderzoeksvraag) |
|---|---|
| Wat is het sleutelwoord? | **"daadwerkelijk"** → niet alleen geregistreerd, maar werkelijk gedrag |
| Wat is het succescriterium? | **≥ 50%** |
| Wat is het tijdsbestek? | **Gehele pilotperiode (jan 2024 – dec 2025)** |
| Wie is de doelgroep? | **State of Washington, hoofdvestiging** |

Het vinden van sleutelwoorden is cruciaal — zij bepalen welke user stories binnen de scope vallen.

---

## Stap 2 — Actoren bepalen

Lees de memo en interviewverslagen. **Benoem elke actor bij naam** — schrijf nooit "als manager".

| ❌ Fout | ✅ Correct |
|---|---|
| Als manager | Als CEO (Frank Oberndorff) |
| Als manager | Als HRM-manager (Paula Barreto de Mattos) |

**Regel:** Verschillende personen hebben verschillende behoeften. De CEO wil een strategisch overzicht; de HRM-manager wil operationele controle.

---

## Stap 3 — Dashboard perspectief: 5 lenzen

Als je vastloopt, stel jezelf de vraag: *"Wat wil deze persoon ZIEN in het dashboard?"*

Controleer voor elke onderzoeksvraag deze 5 lenzen — alle moeten gedekt zijn:

| Lens | Vraag | Voorbeeldstory |
|---|---|---|
| 📊 **Stand** (actueel) | Hoeveel is het nu? | Totaal deelnamepercentage |
| 📈 **Trend** (tijd) | Hoe verandert het? Wanneer is het doel bereikt? | Maandelijkse trend |
| 🔍 **Samenstelling** (uitsplitsing) | Uit welke groepen bestaat het? | Vast vs. flex, reismethode |
| ✅ **Validatie** (verificatie) | Klopt het geregistreerde met de werkelijkheid? | Feitelijke naleving |
| 🔄 **Dynamiek** (beweging) | Hoeveel in-/uitstroom? Waarom verandert het? | In-/uitstroom per maand |

**Waarschuwing:** De meeste eerste drafts bevatten alleen "Stand" en "Samenstelling". De lenzen "Validatie" en "Dynamiek" worden gemakkelijk over het hoofd gezien — zoek hier specifiek naar.

---

## Stap 4 — INVEST quick-check (voor elke story)

| Criterium | Controlevraag | Veelgemaakte fout |
|---|---|---|
| **I**ndependent | Heeft deze story zelfstandig waarde? | Mag niet afhankelijk zijn van een andere story |
| **N**egotiable | Beschrijft de storytekst al een oplossing? | "in de vorm van een grafiek", "per week, maand en jaar" → verwijderen |
| **V**aluable | Draagt hij direct bij aan de onderzoeksvraag? | Verwijder als de bijdrage onduidelijk is |
| **E**stimable | Is duidelijk wat er gedaan moet worden? | Als het onduidelijk blijft, schrijf acceptatiecriteria |
| **S**mall | Één actor, één zodat? | "zodat X **en** Y" → splits in tweeën |
| **T**estable | Kunnen acceptatiecriteria worden geschreven? | Als dat niet lukt, is de story niet concreet genoeg |

**Kritieke regel:** De "zodat" mag maar **één** doel bevatten. Splits op als je "en" ziet.

---

## Stap 5 — Acceptatiecriteria schrijven

Elk acceptatiecriterium moet één van het volgende specificeren:

```
✔ Type visualisatie    → KPI card / line chart / stacked bar / matrix / donut
✔ Drempelwaarde        → ≥ 50% → groen, < 50% → rood
✔ Filter / slicer      → medewerkerstype / tijdperiode
✔ Databron             → ERP / kentekenregistratie excel / intranetformulier
✔ Indien datarisco     → ⚠️ Opmerking: afhankelijk van beschikbaarheid...
```

**Regel:** Het type visualisatie en de drempelwaarde horen **niet in de storytekst**, maar hier.

---

## Stap 6 — Databeschikbaarheid check

Voor elke story:

1. Welk systeem bewaart deze data? (ERP / kentekenregistratie / excel)
2. Wordt dit veld daadwerkelijk geregistreerd? Wordt het vermeld in de memo?
3. Als je het niet zeker weet → voeg een `⚠️ Opmerking` toe aan de acceptatiecriteria + stel een vraag in `vragen_voor_jullian.md`

**Regel:** Verwijder de story niet omdat de data onduidelijk is — maar documenteer het risico.

---

## Stap 7 — Dekkingscheck

Vul na het schrijven van alle stories de volgende tabel in:

| Lens | Gedekt? | Welke story? |
|---|---|---|
| Stand | ✅ / ❌ | |
| Trend | ✅ / ❌ | |
| Samenstelling | ✅ / ❌ | |
| Validatie | ✅ / ❌ | |
| Dynamiek | ✅ / ❌ | |

Als er een lens ontbreekt → schrijf een story voor die lens.

---

## Valkuilen (geleerde lessen in dit project)

| ❌ Gemaakte fout | ✅ Correct |
|---|---|
| "Als manager" schrijven | Specifieke actor: CEO Frank / HRM-manager Paula |
| "in de vorm van een grafiek" in de story schrijven | Verplaats het type visualisatie naar de acceptatiecriteria |
| "Zodat X en Y" schrijven | Elk zodat heeft één doel — splits bij "en" |
| De naleving-story verwijderen omdat "er geen data is" | Het woord "daadwerkelijk" haalt hem binnen de scope — niet verwijderen, documenteer het risico |
| Alleen snapshots schrijven | Vergeet de dynamiek-lens niet: instroom/uitstroom is ook nodig |
| Story verwijderen als data onduidelijk is | Documenteer met ⚠️ Opmerking + vraag het aan de docent |
| Beginnen met "Welke taken staan in de BPMN?" | Begin vanuit het dashboard-perspectief: "Wie wil WAT ZIEN?" |

---

## Kant-en-klare promptsjabloon voor Claude

Schrijf het volgende naar Claude voor een nieuwe onderzoeksvraag:

```
Lees eerst de volgende bestanden:
- c:\Users\gokha\Desktop\BPM\IA\bib_IA\01_bronnen\memo_HRM.md
- c:\Users\gokha\Desktop\BPM\IA\bib_IA\02_methode\methode_user_stories.md
- c:\Users\gokha\Desktop\BPM\Management-adviesrapport.md
- c:\Users\gokha\Desktop\BPM\Opdrachtafstemming.md

Doe vervolgens het volgende:
Onderzoeksvraag: [SCHRIJF HIER DE VRAAG]

Volg de 7 stappen uit methode_user_stories.md om voor deze onderzoeksvraag
user stories te schrijven. Formaat: tabel (ID | User Story | Acceptatiecriteria).
Actoren: Frank (CEO) en Paula (HRM-manager) — schrijf geen "als manager".
Scope: schrijf alleen stories die bijdragen aan deze onderzoeksvraag.
Sla de uitvoer op als een nieuw .md-bestand in de map bib_IA\03_user_stories.
```

---

## Referentie bestandsstructuur

```
bib_IA/
├── 01_bronnen/                  ← ruwe bronnen (memo, collegeslaatjes, pdf's)
│   └── memo_HRM.md              ← bron: interviews + procesbeschrijving
├── 02_methode/                  ← herbruikbare methode/referentie
│   ├── methode_user_stories.md  ← dit bestand
│   ├── leernotitie_Use_Cases.md
│   └── handige_prompten.md
├── 03_user_stories/             ← deliverable: user stories
│   ├── user_stories.md          ← werkdocument + notities
│   └── user_stories_definitief.md ← definitieve versie (tabel formaat)
├── 04_use_cases/                ← deliverable: use cases
│   └── use_cases_pilotdoel.md
└── vragen_voor_jullian.md       ← open vragen voor docent/product owner
```
