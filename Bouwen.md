# PE

Dit project kan vrij complex worden, door het gebruik van grafieken, en dat ik moet kunnen navigeren tussen verschillende datasets. Daarom is het belangrijk om een goede basis te hebben met betrekking tot semantische html. In mijn schetsen heb ik al besloten wat voor elementen ik wil gebruiken om deze basis zo goed gestructureerd mogelijk te bouwen. 

``` html 
<main>
    <section class="heading">

    </section>

    <section class="foutmeldingen">

    </section>
</main>
```

Ik geef alle verschillende onderdelen op de pagina een section, die in een main zijn omwikkeld.

Daarna ben ik deze sections headings gaan geven. De top section geef ik een h1. In de schetsen is duidelijke hierarchie te vinden tussen de kopteksten. Dus was dit makkelijk te beslissen. De tabel onder te top section had een iets minder grote titel dan de h1, maar nog steeds groter dan de overige titels. Deze heb ik dus onderverdeeld tussen h2 en h3.

Hierna heb ik gekeken naar de navigatie rechtsboven,

![image](https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/a9a463d4-59bb-40d6-9be7-14a8ca747c7c)

Ik ben nog steeds niet helemaal uit hoe ik de navigatie goed kan laten werken, zodat je van maand naar de volgende of vorige maand kan navigeren. Maar daar kom ik later op terug.

Wat ik wel alvast heb gedaan is de datum die normaal gesproken opgehaald word veranderen in alleen de maand, en uitgetypt. Zonder het stukje code dat tussen de 'p' staat zou dit er hebben gestaan:

![image](https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/1164179c-0dc3-4c4c-bdd0-cd8df4208f00)

Maar dat is lelijk en ook vrij onduidelijk 

``` html
        <div class="carousel-nav">
            <a href="?month=05"><</a>
            <p> <%= new Date(scanDetail.date).toLocaleDateString('en-US', { month: 'long' }) %> </p>
            <a href="?month=06">></a>
        </div>
```