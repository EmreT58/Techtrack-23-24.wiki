# Maandag
Ik heb geprobeerd verschillende datavisualisaties te maken maar loop erg vast in het proces.
Ik heb een beginnetje gemaakt aan een radarchart en een scatterplot.

# Dinsdag
Werkgroep waarin we met mvr. Laura sync en async hebben behandeld. We hebben ook gekeken naar hoe tijd wordt behandeld door Javascript.
Verder heb ik in deze werkgroep een nieuwe dataset aangemaakt door de huidge top 10 pound for pound fighters te halen uit mijn vorige dataset en daar een nieuwe dataset van te maken. Hier heb ik ook een kleine aanpassing voor gemaakt door de pound for pound ranking toe tevoegen in de array van de desbetreffende fighters.

# Woensdag
Ik heb thuis geprobeerd de radarchart waar ik eerder aan begonnen was aan te praat te krijgen maar dat is me uiteindelijk niet helemaal gelukt. Ik heb een veel nettere radarchart setup met 2 dropdown menu's waarin ik 2 fighters kan kiezen. Deze keuze update vervolgens de datapunten in de radarcharts maar weergeeft alleen de punten en creëert geen vlakken en strokes.

# Donderdag
Vandaag heb ik weer thuisgewerkt een geprobeerd alvast 1 fighter uit te werken. Terwijl ik hiermee bezig was heb ik ook besloten om mijn concept een beetje aan te passen. Me concept was eerst om de site te splitsen door de helft met een fighter links en rechts die allebei hun eigen datavisualisaties hebben voor comparison. Nu ben ik van plan om 2 dropdown menu's te hebben waarmee je 2 fighters kan selecteren. Dit zorgt er vervolgens voor dat alleen die fighters worden gehighlight of weergeven in de enkele charts onder.
![image](https://github.com/EmreT58/Techtrack-23-24/assets/45204376/b2f81a8f-58c9-4e2e-9765-32bc769d303d)

# Vrijdag
Ik heb samen met de meneer Vincent grotendeels de errors van mijn radarchart opgelost en grotendeels werkend gekregen.

Notities gastspreker: Daniel
Aantal interresante voorbeelden van "data art". Datavisualisaties die tegelijkertijd ook "kunst" zijn door hoe creatief het is vormgegeven.

Waarom Datavisualisatie met Svelte en D3?
- Veel vrijheid om alles te maken wat je kan bedenken
- interdisciplinair: Creativiteit, code design, data ,storytelling
Nadelen:
- Kost veel tijd

Hij heeft verteld over de implementatie en inkijk gegeven op de D3 en Sveltekit.

# Zaterdag
Vandaag heb ik helaas geen tijd gehad om eraan te werken.

# Zondag
Ik ben de heledag bezig geweest met het debuggen van de fighter selector en de radarchart visualisatie. 
- Ik heb ervoor gezorgd dat de beide fighters op 1 radarchart worden gevisualiseerd met de kleuren blauw en rood. 
- Ik heb ervoor gezorgd dat de visualisaties correct worden afgesloten door de laatste stroke door te trekken naar de eerste datapunt.
- Ik heb een aantal dropdown problemen opgelost een een placeholder toegevoegd.
- Ik heb ID's toegevoegd aan de dataset zodat ik simpeler een fighter kan selecteren in mijn functies.
- Ik heb de dropdown en fighterselectie functies ge refactored aan de hand van de toegevoegde ID's in de dataset.
- Ik heb een beginnetje gemaakt aan een fighterselector componenent, waar de bedoeling van is om een herbruikbare fighterselector component te hebben die de datavisualisaties van alle charts kan updaten.
- Ik heb een minimalistische en simpele opmaak toegevoegd aan de page.svelte zodat de site er wat netter uit ziet.

Problemen die ik nog heb:
- Wanneer ik in de eerste dropdown een fighter selecteer die later voorkomt in de lijst dan de fighter die is geselecteerd in de 2de dropdown wisselen de dropdowns van kleur. Dropdown 1; de blauwe fighter ;wordt dan gevisualiseerd door de gekozen fighter in dropdown 2, en dropdown 2 ; de rode fighter ; wordt gevisualiseerd door de fighter die is gekozen in dropdown 1.
- Ik weet nog niet hoe storing werkt en hoe ik een re usable component kan aanmaken.




