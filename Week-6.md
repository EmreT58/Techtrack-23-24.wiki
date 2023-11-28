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

# Woensdag
Werkgroep met mevrouw laura:


# Donderdag

**Deadline 13:00 / 23:00**

# Vrijdag
Mondelinge toets - oplevering
