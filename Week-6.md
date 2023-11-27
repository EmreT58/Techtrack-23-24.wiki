# Maandag
Deze werkgroep heb ik samen met meneer Vincent de de de kleuren swap tussen de geselecteerde fighters opgelost. De probleem ontstond doordat de de vechter die eerder voorkwam in de array de kleur kreeg van de eerste dropdown, ookal is die gekozen in de 2de dropdown. Dit kwam door de array id (array[0]).

Verder heb ik een store aangemaakt voor die de geselecteerde figters van de dropdowns in de Radarchart component door kan geven aan andere componenten. Om vervolgens de visualisaties daarin ook te updaten. Echter werkte dit niet meteen doordat de de data werdt doorgegeven voordat de chart uberhaupt getekend werd. Hiervoor is er een svelte check toegevoegd (var d3Active = false) en vervolgens in de functie (d3Active = true).

De store update ik in de event listener van de dropdown en roep ik vervolgens en roep ik vervolgens weer aan in de andere scatterplot component met een if functie om de eerste fighter in blauw te highlighten en de tweede fighter in rood te highlihgten.

# Dinsdag


# Woensdag


# Donderdag


# Vrijdag
Mondelinge toets - oplevering
