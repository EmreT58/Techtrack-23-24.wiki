# Maandag
Deze werkgroep heb ik samen met meneer Vincent de de de kleuren swap tussen de geselecteerde fighters opgelost. De probleem ontstond doordat de de vechter die eerder voorkwam in de array de kleur kreeg van de eerste dropdown, ookal is die gekozen in de 2de dropdown. Dit kwam door de array id (array[0]).

Verder heb ik een store aangemaakt voor die de geselecteerde figters van de dropdowns in de Radarchart component door kan geven aan andere componenten. Om vervolgens de visualisaties daarin ook te updaten. Echter werkte dit niet meteen doordat de de data werdt doorgegeven voordat de chart uberhaupt getekend werd. Hiervoor is er een svelte check toegevoegd (var d3Active = false) en vervolgens in de functie (d3Active = true).

De store update ik in de event listener van de dropdown en roep ik vervolgens en roep ik vervolgens weer aan in de andere scatterplot component met een if functie om de eerste fighter in blauw te highlighten en de tweede fighter in rood te highlighten.

Tot slot heb ik na de les nog highlight probleem opgelost van de scatterplot waarbij maar 1 van de highlights tegelijkertijd zichtbaar was doordat de andere weer veranderd werd naar grijs. Nu heb ik dat opgelost maar is er een nieuwe probleem waardoor de als je 2 vechters highlight en vervolgens 2 andere wil proberen, de vorige 2 niet weg gaan.

# Dinsdag

To-do list
- Zizzag toeveogen aan scatterplot
- Tooltip toeveoegen aan radarchart
- Highlight reset toevoegen voor scatterplot
- Kleuren selectie duidelijk maken (blue corner / red corner)
- Ranking, Wins losses barchart toevoegen?

Ik zou ook nog meer optimalisatie en splitsing in componenten maken ; bijvoorbeeld een fighter selector component ; maar deze vallen nu buiten de scope door gebrek aan tijd.

ik heb de scatterplot hihglighting gefixt, een werkende tooltip toegevoegd aan de radarchart en de kleuren selectie iets duidelijker gemaakt bij de dropdown.

Verder heb ik kleine optimalisaties en opschoning gedaan van functies en onnodige bestanden.

Tot slot heb ik een header toegevoegd en de site beter vormgegeven / layout gemaakt voor een duidelijkere storytelling.
Hiervoor heb ik ook een images map aangemaakt en foto's (mugshots) van de fighters toegevoegd die dynamisch veranderen aan de hand van de gekozen fighters. Deze wil ik vervolgens in de header weergeven samen met naam, ranking, kleur en etc.

Aantal dingen die me niet lukt:
- zizag toevoegen aan de scatterplot tussen de zero point en de starting value
- Legenda toevoegen die duidelijk maakt dat de grootte van de cirkels de weight van de fighters aangeeft.
- Foto's toevoegen in de site, ze worden niet gedetecteerd, het moet in een public folder maar ik snap het niet.

# Woensdag
**Werkgroep om zelfstandig te werken aan de opdrachten:**
Met hulp van mevrouw Laura is het me uiteindelijk gelukt om de foto's in svelte te krijgen. Het probleem lag bij dat de images folder niet in de src folder moest maar in de static folder.

Verder heb ik samen met meneer vincent een kleine aanpassing gemaakt aan de X en Y axis van de scatterplot door .nice() toetevoegen ; waardoor er voor de laatste ticks op de axis ook labels zijn toegevoegd.

Ook heb ik met hulp van meneer vincent ook nog eens een functie gemaakt in de header component om dynamisch mugshots van de geselecteerde fighters te weergeven. Dit geeft een beter beeld bij de keuzes en de geselecteerde fighters door de persoon te visualiseren. 

Hiernaast heb ik in de les ook nog geprobeerd om de naam, bijnaam, ranking, fighting stance en wins & losses van de vechter dynamisch te weergeven als tekst naast de mugshot maar dit zorgde voor veel errors dus ben ik terug gegaan naar de werkende versie en heb ik de work-in-progress in een bachkup file gezet om eraan door te werken als ik er tijd voor heb.

Tot slot heb ik een static build gemaakt van me gegevens met de werkende versie en deze online gezet op :https://[timely-gumdrop-23dfc5.netlify.app](https://timely-gumdrop-23dfc5.netlify.app/)/ om te kijken of het uberhaupt werkt. 

***

**Thuis sessie: **
Thuis ga ik verder nog puntjes op de i zetten voor en vervolgens de final version nog eens online proberen te zetten.

To do:
- Workspace opschonen files en code die niet worden gebruikt
- Verder vormgeven van de website
- Eventuele optimalisaties
- Github wiki volledig langs gaan en exporten
- Website live zetten en zip export maken van het project
- (als ik tijd heb nog de dynamische text in de header component toevoegen)

***
**Einde sessie:**
- Onnodige bestanden en code verwijderd
- Mugshots verplaatst met high quality images
- Nieuwe mugshot images zorgde voor problemen door verschillende groottes, opgelost door static height.
- Mugshot placeholder gefixt door een 0 value toe te voegen aan de placeholder selection
- Site enigzins responsive gemaakt voor bruikbaarheid op kleine schermen
- Radarchart labels altijd zichtbaar gemaakt
- Radarchart axis labels toegevoegd die subtiel de percentage van de cirkel axis aangeeft
- Vormgeving aangepast

Final deployment: https://[tranquil-cascaron-0738ad.netlify.app](https://tranquil-cascaron-0738ad.netlify.app/)/
Ik ga nog tot slot snel mijn gehele wiki na ter controle en vervolgens alles exporteren en inleveren.

# Donderdag
_**Deadline 13:00 - oplevering**_

# Vrijdag
_**Mondelinge toets**_
