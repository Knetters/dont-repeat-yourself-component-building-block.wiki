## Kopieren van SPAT

Ik heb het component gecopieerd van de oude spatwater code. Eenmaal in het nieuwe project geplakt heb ik de code nog eens bekeken. Ik heb onnodige divs en classes weg gehaald en de CSS beter geschreven. Dit is het resultaat van de HTML:

```javascript
<div class="filter-row">
    <ul class="filter-item-list" id="filterList">
        <li class="active">Alles</li>
        <li>Klimaatadaptatie</li>
        <li>Waterkwaliteit</li>
        <li>B-RAIN</li>
    </ul>
    <div class="search-container">
        <input class="searchbar" type="search" id="search" name="search" autocomplete="off" placeholder="Zoek een project"/>
    </div>
</div>
```

## Filter logica

### Zoekbalk

Ik had in de vorige sprint van SPATwater de zoekbalk al gemaakt alleen werkte deze niet. Ik wilde dit client side maken omdat dat de JavaScript is die ik begrijp. Ik wilde er ook voor zorgen dat je opnieuw zoekt wanneer je een toets indukt op je toetsenbord. Dit zorgt voor fijne user experience. Dit is hoe mijn logica voor de zoekbalk er uit ziet:

```javascript
        document.getElementById('search').addEventListener('input', function() {
            const searchValue = this.value.toLowerCase();
            let noResults = true;

            for (let i = 0; i < listItems.length; i++) {
                const currentItem = listItems[i].textContent.toLowerCase();
                if (currentItem.includes(searchValue)) {
                    listItems[i].style.display = 'block';
                    noResults = false;
                } else {
                    listItems[i].style.display = 'none';
                }
            }

            for (let j = 0; j < filterItems.length; j++) {
                filterItems[j].classList.remove('active');
            }
            filterItems[0].classList.add('active'); // Adding 'active' class to the first filter item

            const noResultItem = document.getElementById('noResult');
            if (noResults) {
                if (!noResultItem) {
                    const noResultLi = document.createElement('li');
                    noResultLi.textContent = 'Er zijn (nog) geen projecten met die naam.';
                    noResultLi.id = 'noResult';
                    document.getElementById('filterMe').appendChild(noResultLi);
                } else {
                    noResultItem.style.display = 'block';
                }
            } else {
                if (noResultItem) {
                    noResultItem.style.display = 'none';
                }
            }
        });
```

Zo werkt het:

Elementen ophalen: De code haalt twee lijsten met items op van een HTML-document met specifieke ID's: filterList en filterMe.

Event Listeners toevoegen: Er wordt een klikgebeurtenis (event listener) toegevoegd aan elk item in de filterList. Wanneer er op een item wordt geklikt, wordt een functie uitgevoerd.

Filteren: Als er op een item in de filterList wordt geklikt, wordt het filter toegepast op de items in filterMe op basis van de tekst van het geklikte item.

Het geklikte item krijgt de class 'active' en de andere items in de filterList verliezen deze class.

Als de tekst van het geklikte item 'alles' is, worden alle items in filterMe getoond door hun display-stijl in te stellen op 'block'.

Als de tekst niet 'alles' is, worden alleen de items in filterMe getoond waarvan de id gelijk is aan de tekst van het geklikte item. De andere items worden verborgen door hun display-stijl in te stellen op 'none'.

Het doel is om een filterfunctionaliteit te bieden, waarbij wanneer je op een item in de filterList klikt, de overeenkomstige items in de filterMe-lijst worden getoond en de rest verborgen blijft.

### Filter boxes

De filterboxen werkte ook niet in de vorige versie. Ik wilde ze ook een mooie active state geven. Dit betekend dat je de active state moet meesturen elke keer als je klikt. Hier is de logica van de filterboxen:

```javascript
        const filterItems = document.getElementById('filterList').getElementsByTagName('li');
        const listItems = document.getElementById('filterMe').getElementsByTagName('li');

        for (let i = 0; i < filterItems.length; i++) {
            filterItems[i].addEventListener('click', function() {
                const filterId = this.textContent.trim();

                for (let j = 0; j < filterItems.length; j++) {
                    filterItems[j].classList.remove('active');
                }
                this.classList.add('active');

                if (filterId.toLowerCase() === 'alles') {
                    for (let j = 0; j < listItems.length; j++) {
                        listItems[j].style.display = 'block';
                    }
                } else {
                    for (let j = 0; j < listItems.length; j++) {
                        const listItem = listItems[j];
                        if (listItem.id === filterId) {
                            listItem.style.display = 'block';
                        } else {
                            listItem.style.display = 'none';
                        }
                    }
                }
            });
```

Deze code is een event listener die reageert op veranderingen in een invoerveld met de ID 'search'. Telkens wanneer er iets in dat zoekveld wordt ingevoerd, wordt deze code uitgevoerd.

Het doel is om te zoeken naar overeenkomende items in een lijst (waarschijnlijk DOM-elementen met de class 'listItems') met wat er is ingevoerd in het zoekveld. Het zoekt naar overeenkomsten tussen de ingevoerde tekst en de tekst in de lijstitems. Als een overeenkomst wordt gevonden, laat het dat item zien door de style.display eigenschap op 'block' in te stellen. Als er geen overeenkomst is, verbergt het het item door de style.display op 'none' in te stellen.

Verder worden er ook filteritems beheerd. Alle filteritems verliezen hun 'active' class, behalve het eerste filteritem dat die class krijgt.

Daarna controleert het of er geen resultaten zijn gevonden. Als dat zo is, toont het een bericht ('Er zijn (nog) geen projecten met die naam.') onder de lijst. Als er wel resultaten zijn, verbergt het dit bericht als het eerder was weergegeven.

Kort samengevat: deze code zorgt ervoor dat, terwijl je iets in het zoekveld typt, de lijst wordt gefilterd op basis van de invoer en toont het een bericht als er geen overeenkomsten worden gevonden.

### filterMe

Elke list met het id filterMe kan door de filter optie gefilterd worden. Zo ziet de lijst er uit:
```javascript
<ul id="filterMe">
    <li id="Klimaatadaptatie">Rood</li>
    <li id="Klimaatadaptatie">Blauw</li>
    <li id="Waterkwaliteit">Groen</li>
    <li id="Klimaatadaptatie">Geel</li>
    <li id="B-RAIN">Grijs</li>
    <li id="Klimaatadaptatie">Bruin</li>
    <li id="Waterkwaliteit">Paars</li>
    <li id="B-RAIN">Zwart</li>
</ul>
```