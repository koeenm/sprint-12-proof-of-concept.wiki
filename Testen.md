# User test

## Testplan

1. [Maak een lijst met taken die je wilt testen](https://github.com/koeenm/sprint-12-proof-of-concept/wiki/Testen#lijst-met-taken)
2. [Verander de taken in scenario's](https://github.com/koeenm/sprint-12-proof-of-concept/wiki/Testen#scenarios)
3. [Test met gebruikers](https://github.com/koeenm/sprint-12-proof-of-concept/wiki/Testen#test-met-gebruikers)
4. [Bespreek de testresultaten](https://github.com/koeenm/sprint-12-proof-of-concept/wiki/Testen#testresultaten)

### Lijst met taken

1. Kom achter de score van de testresultaat van je website.
2. Kom er achter hoeveel contrastfouten er op je website zijn gevonden. 

### Scenario's

1. Je hebt je website laten testen bij Future Ready Design en bent benieuwd naar de score van je testresultaat van je website.
1. Je hebt je website laten testen bij Future Ready Design en bent benieuwd hoeveel contrastfouten er op je website zijn gevonden.

## Test met gebruikers



### Testresultaten

Ik heb met Ryan gekeken naar mijn website en heb hem zijn bevindingen laten vertellen aan mij. Als eerste was het de bedoeling om de score van de resultaten te vinden. Dit lukte hem, maar niet zo heel gemakkelijk. Ik vroeg aan hem hoe ik dit beter kon tonen op de site, en hij vertelde dat hij verwachte de score in de donut grafiek te vinden. Omdat die grafiek nu ook een beetje los staat en niet zoveel context heeft. 

Hierna keek hij naar scenario 2, waar hij moest zoeken hoeveel contrastfouten er waren gevonden. Dit kon hij heel erg makkelijk vinden en hier was niks op aan te merken. 

Ook keken we nog extra naar de de grafiek daaronder. Dit is een bar graph en ik had deze een max aantal van 50 op de y-as meegegeven. Hierdoor zijn er maar hele kleine bars te zien wanneer er een goede score is behaald. Hij vond dit niet zo handig. Ik vroeg waarom niet en Ryan zei dat het nu bijna niet te zien is als je een paar fouten hebt. Ik veranderde dit dus snel in de code en liet de max aantal fouten op de y-as leeg zodat deze waarde veranderd op basis van de hoeveelheid fouten uit de test. Ryan vond dit een stuk duidelijker en makkelijker om te zien hoeveel fouten er waren.

### Wat heb ik hiermee gedaan?

Hier onder zijn de before en after van de verandering van de feedback op de grafiek te zien. De bovenste twee afbeeldingen zijn twee verschillende test resultaten, en daaronder zijn dezelfde resultaten, maar dan zonder een maximale value voor y. Ik heb twee verschillende testresultaten gebruikt, zodat het verschil goed te zien is

Before:

<img width=400 src="https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/bd6dcfb3-6f86-49ea-8171-98e8320fbe3b">
<img width=400 src="https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/2306b2bc-f9d8-41f2-bbb6-187df6e3e5dc">

``` js
                scales: {
                  y: {
                    beginAtZero: true,
                    max: 50
                  }
```

After:

<img width=400 src="https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/d6db98ac-59ca-49b1-bc89-8aa615c00d33">
<img width=400 src="https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/f7f3671e-aed4-44a0-b88c-94361a255970">

``` js
                scales: {
                  y: {
                    beginAtZero: true,
                  }
```
Alleen wil ik nog even zoeken hoe ik kan veranderen dat er geen halve fouten worden weergeven en Ryan vond het beter als de bar niet tot de top van de grafiek reikt. Omdat het nu lijkt alsof de grafiek niet groot genoeg is voor de bars. 

### Feedback op de aanpassing 

Ik ben gelijk na deze verandering weer gaan kijken met Ryan of dit beter was. Ik vroeg dit aan hem en hij zei dat dit al een stuk duidelijker is, omdat de bars nu niet zo klein zijn. Al reiken de bars nu soms de top van de grafiek, waardoor het de indruk geeft dat de grafiek niet groot genoeg is.

Dat is alweer nieuwe feedback op de aanpassing uit de test waarmee ik weer aan de slag kan.

# Lighthouse Test

## Toegankelijkheidstest

Deze website is natuurlijk gemaakt om een pijling te verkrijgen van de toegankelijkheid van de klant zijn of haar website. Dan is het natuurlijk ook van groot belang om zelf een toegankelijke website hiervoor te hebben. Via de Lighthouse test op Google Chrome ben ik op een score van 100 gekregen:

<img width=600 src="https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/56e89994-5cf6-499d-8e47-b60ef67262e5">

## Performancetest

En op de performancetest heb ik een score van 99 gekregen:

<img width=600 src="https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/332da94c-081d-45e2-aecf-b4415860ae7a">

## Tab test

Ik heb elk belangrijk onderdeel van de site een tabindex gegeven. Dan kan je alle essentiele resultaten van de test vinden. Nu werkt het alleen niet meer? Fix?

# Html validator

![image](https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/dfdde77e-c22a-41e9-86c1-2fd79ddf853a)

Ik heb twee resultaten gekregen uit de html validator.

Ze zijn allebei makkelijk te fixen: in plaats van `<` te schrijven moet ik dit in code omzetten naar `&lt`. 

En ik moet een heading geven aan de section voor `blocks` 

