# Verantwoording gebruik van Kunstmatige Intelligentie — IA

---

**Tool:** Claude (Anthropic) — model Claude Sonnet 4.6, via Claude Code (VS Code-extensie)

---

## Waarvoor is AI gebruikt?

### 1. Systematische ERD-review
Het conceptueel gegevensmodel is gecontroleerd via een zelf opgezette vijf-sprint aanpak (gedocumenteerd in `bib_IA/02_methode/leernotitie_IA_aanpak.md`):
- Sprint 1: volledigheid van entiteiten
- Sprint 2: attributen per entiteit
- Sprint 3: relaties en kardinaliteiten
- Sprint 4: traceerbaarheid van KPI/PPI-formules
- Sprint 5: business rules uit het memo

Tijdens deze review werd een fout ontdekt en gecorrigeerd: de kardinaliteit MEDEWERKER → DEELNAME was `1:N` maar moest `1:0..N` zijn, omdat niet-deelnemers wél in de noemer van KPI 1 meegeteld moeten worden maar geen DEELNAME-record hebben.

### 2. Brainstormen over de IA-structuur
De samenhang tussen de onderdelen van de informatieanalyse (user stories → KPI/PPI → concrete gegevens → ERD → use cases → wireframes) was aanvankelijk niet duidelijk. Via uitgebreide vraag-en-antwoordsessies is deze keten stap voor stap opgebouwd. De inzichten zijn zelfstandig gedocumenteerd in `bib_IA/02_methode/leernotitie_IA_aanpak.md` en `handleiding_IA_aanpak.md`.

### 3. Genereren van technische bestanden
AI heeft op basis van mijn specificaties de draw.io XML-bestanden gegenereerd voor het ERD, het UML use case diagram en de wireframes. De inhoud (welke entiteiten, welke actoren, welk dashboardontwerp) is door mij bepaald.

### 4. Schrijfhulp — Nederlandse formulering
De communicatietaal was Turks. AI is gebruikt om mijn analyses om te zetten naar correct Nederlands voor alle secties van het rapport.

### 5. Automatische consistentiecontrole
Via een `CLAUDE.md`-configuratiebestand met werkregels controleerde AI na elke wijziging automatisch of andere secties nog consistent waren (bijv. of een ERD-wijziging doorwerkte in de KPI-formules en wireframe-onderbouwing).

---

## Voorbeelden van gebruikte prompts

> *"şimdi ERD yi Tabloları ve tablo attributelerini ilişkileri gözden geçirmek için detaylı bir scrum planı yapalım çünkü burası çok önemli burada bir hata yapmak istemiyiz"*
> (Laten we een gedetailleerd scrum-plan opstellen om de ERD-tabellen, attributen en relaties te reviewen — dit is te belangrijk om fouten te maken)

> *"yani ilk defa yaptığım için user storyler bu kadar yeter mi kapsamı iyi mi soruların"*
> (Omdat ik dit voor het eerst doe, zijn deze user stories voldoende qua scope?)

> *"wf1 de donut içinde %63 temsil edilmiş ama niet deelnemend yok komple mavi donut bu bir hata mı tekrar bir kontrol et"*
> (In WF1 is 63% weergegeven maar het 'niet-deelnemend' segment ontbreekt — is dit een fout? Controleer het opnieuw)

> *"ekstra kendinden birşey kattıysan geri al benim sana yazdıklarım yeter"*
> (Als je iets extra's hebt toegevoegd, haal dat weg — wat ik je heb gezegd is voldoende)

---

## Hoe is de output verwerkt?

- Alle output is door mij beoordeeld, geselecteerd en waar nodig gecorrigeerd of verworpen (zie ook het laatste voorbeeld hierboven).
- Scopebeslissingen — welke user stories te selecteren (PilotUS01/03/05), welke buiten scope te laten — zijn door mij genomen.
- Feitelijke juistheid is steeds getoetst aan `memo_HRM.md` en de antwoorden van de docent (`vragen_voor_jullian.md`).
- Verkregen inzichten zijn zelfstandig gedocumenteerd als leermateriaal voor toekomstig gebruik.
- AI heeft geen externe bronnen geraadpleegd — alle inhoud is gebaseerd op door mij aangeleverde projectdocumenten.

---

## Tijdsinvestering — actieve werksessies

Om inzicht te geven in de omvang van het AI-gebruik is de tijdsinvestering gemeten via de gesprekslogbestanden van Claude Code. De volgende prompt is hiervoor gebruikt:

> *"IA projesine aktif ne kadar saat harcadığımızı söyleyebilir misin"*
> (Kun je zeggen hoeveel actieve uren we aan het IA-project hebben besteed?)

Claude heeft op basis van de tijdstempels in het gesprekslogbestand de actieve werksessies berekend. Pauzes van meer dan 60 minuten zijn als sessiegrens beschouwd.

| Datum | Sessie | Duur |
|---|---|---|
| 12/06 | 21:59 – 23:51 | 112 min |
| 13/06 | 12:36 – 12:38 | 2 min |
| 13/06 | 13:41 – 15:53 | 132 min |
| 13/06 | 19:42 – 00:35 | 292 min |
| 14/06 | 11:59 – 15:39 | 221 min |
| 15/06 | 13:59 – 17:14 | 194 min |
| 15/06 | 18:43 – 19:43 | 59 min |
| 15/06 | 21:58 – 23:30 | 92 min |
| 16/06 | 10:51 – 11:03 | 12 min |
| 16/06 | 13:40 – 15:10 | 91 min |
| 16/06 | 22:35 – 02:03 | 208 min |
| 17/06 | 11:16 – 15:35 | 260 min |
| 17/06 | 16:59 – 17:01 | 2 min |
| 17/06 | 18:15 – 18:24 | 9 min |
| 17/06 | 20:07 – 00:42 | 275 min |
| 18/06 | 09:27 – 10:04 | 37 min |
| **Totaal** | **16 sessies (12–18 juni 2026)** | **≈ 33 uur** |
