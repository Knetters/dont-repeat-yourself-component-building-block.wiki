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