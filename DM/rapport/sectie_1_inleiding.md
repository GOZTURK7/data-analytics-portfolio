# 1. Inleiding

In de vorige fasen van dit project is de écobonus-pilot van WannaBike vanuit twee invalshoeken geanalyseerd. Het **BPM Management Adviesrapport** bracht het huidige proces in kaart via BPMN-schema's, muda-analyse en een Ishikawa-diagram. Hieruit kwamen twee root causes naar voren: de ontbrekende ERP-koppeling voor de kentekenregistratie en het ontbreken van gestandaardiseerd werk. Als directe reactie hierop werd een Business Intelligence-dashboard voorgesteld. De **Informatieanalyse** werkte dat voorstel uit door de informatiebehoefte van Frank Oberndorff (CEO) en Paula Barreto de Mattos (HRM-manager) te vertalen naar user stories, KPI's/PPI's, een conceptueel gegevensmodel (ERD) en voorbeeldschermen.

De huidige fase — **Dimensional Modeling** — vormt de brug tussen het conceptuele gegevensmodel (ERD) en de technische implementatie in een Data Warehouse. Waar het ERD beschrijft *welke* gegevens er zijn en hoe ze inhoudelijk samenhangen, beschrijft het dimensioneel model *hoe* die gegevens worden gestructureerd zodat ze snel en correct te bevragen zijn voor BI-rapportages in Power BI.

Het doel van dit document is drieledig:

1. **Brononderzoek** — vastleggen welke bronsystemen de benodigde gegevens leveren, in welk formaat en met welke update-frequentie.
2. **Sterschema** — ontwerpen van de feittabellen en dimensietabellen die de KPI's en PPI's uit de informatieanalyse ondersteunen.
3. **Tabeldefinities** — per tabel de kolommen, datatypes en transformatieregels beschrijven, zodat de ETL-bouwer een eenduidige mapping heeft van bron naar doel.

De scope van dit dimensioneel model is gelijk aan de scope van de informatieanalyse: **PilotUS01, PilotUS03 en PilotUS05** — de drie user stories die samen de onderzoeksvraag beantwoorden (*Is het pilotdoel — minimaal 50% duurzame deelname — daadwerkelijk behaald?*). Kostensimulatie (ScenarioUS) valt buiten scope.
