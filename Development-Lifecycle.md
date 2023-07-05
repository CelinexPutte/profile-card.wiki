# Analyseren
In deze fase heb ik gekeken welke gegevens aangepast moesten worden. Ik vond dat het stukje 'Over mij' wel iets professioneler kon.

# Ontwerpen
De basis heb ik overgenomen van mijn eerdere opdracht voor school. Dit was de schets daarvoor.

**Schetsen**

Hierbij mijn eerste schetsen:

<img src="https://user-images.githubusercontent.com/112859814/219974258-83a4942f-b465-4f21-9c0f-2c3be1436368.jpg" alt="Schets desktop" height=500px>
<img src="https://user-images.githubusercontent.com/112859814/219974261-f9931e5d-efa1-4032-9fb0-2c7c7b30eb23.jpg" alt="Schets mobiel" height=500px>

**Breakdownschets**

Vervolgens heb ik een breakdownschets gemaakt:

<img src="https://user-images.githubusercontent.com/112859814/219974406-067af038-0967-4658-a09b-d516ce658a73.jpg" alt="Breakdownschets">

**Extra schets**

Als laatste heb ik nog een schets gemaakt voor de grid lay-out die ik wil gaan gebruiken op desktop:

<img src="https://user-images.githubusercontent.com/112859814/219974529-8893e1f5-3cfc-4ae5-80fe-f7ec790631f3.jpg" alt="Schets mobiel" height=500px>

# Bouwen
Ik ben begonnen met het bouwen van de mobiele versie. Ik de html verdeeld in verschillende delen. Er is 1 `<div>`, een `<h1>`, een `<p>` en 4 keer een `<section>`. In de div staat mijn foto in een `<img>`. De sections hebben allemaal een `<h2>` en vervolgens bijpassende elementen voor het soort content.

De standaard styling staat bovenaan het css bestand. Verder zijn in de `:root` de kleuren en een paar standaard waarden gedefinieerd. Voor de h1 en h2 elementen heb ik een ander lettertype ingesteld. Wel staat er nog een standaard font achter voor het geval een computer dit font niet heeft.

Vervolgens heb ik een mediaquery geschreven voor desktop. Ik heb gebruik gemaakt van `display: grid`. Hierbij heb ik gewerkt met `grid-template-areas` om de blokken te positioneren. Verder heb ik nog een paar aanpassingen gedaan aan de afstanden.

Als laatste heb ik een subtiele vergroting toegevoegd op `:hover` met behulp van `scale`.

# Integreren
De website staat live via GitHub pages.

# Testen
**Toegankelijkheid**

Als eerste heb ik gekeken naar het kleurcontrast van de `:hover` bij de contact linkjes. Deze bleek slecht te zijn. Ik heb via [deze site](https://app.contrast-finder.org/) een passende kleur gevonden.

Verder bleek met de screenreader dat de ster emoji's een beetje raar werden opgenoemd. Ik heb nu een `aria-label` toegevoegd aan de `<li>` om het iets duidelijker te maken.
