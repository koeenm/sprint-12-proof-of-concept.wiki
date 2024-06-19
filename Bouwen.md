# PE

## Opbouw html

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

## Navigatie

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

# Partials

Om overzichtelijker te kunnen werken maak ik nadat ik klaar ben met een stuk, of een section, een partial aan. Dan heb ik een minder lang bestand waar ik mee werk en kan ik alles opdelen in aparte bestanden. Ik maak er pas een partial van wanneer het hele stuk af is.

``` html
<%- include('./partials/autoscanresult') %>

<%- include('./partials/blocks') %>

        <section class="foutmeldingen">
        <h3>Soorten foutmeldingen</h3>
        <div>
```

Hier is te zien dat ik al twee partials heb. Een partial voor de automatische scan resultaat en eentje voor de blokken met de foutmeldingen. Ik ben op het moment nog niet klaar met de foutmeldingen section dus heb ik er nog geen partial van gemaakt.

# Grafieken

## Soorten grafieken

Op de pagina moeten verschillende grafieken komen. Een donut grafiek, een bar grafiek en een lijnen grafiek of hoe je dat ook noemt. Ik heb nog nooit eerder met grafieken gewerkt in html dus dit is allemaal nieuwe. Afgelopen maandag heeft Dorien tijdens de college live laten zien hoe je een grafiek kan implementeren in je website. 

## College uitleg van Dorien

Ze maakte gebruik van [chartjs](chartjs.org). Het werkt heel simpel. Op de site staat een stuk code:

``` html
<div>
  <canvas id="myChart"></canvas>
</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<script>
  const ctx = document.getElementById('myChart');

  new Chart(ctx, {
    type: 'bar',
    data: {
      labels: ['Red', 'Blue', 'Yellow', 'Green', 'Purple', 'Orange'],
      datasets: [{
        label: '# of Votes',
        data: [12, 19, 3, 5, 2, 3],
        borderWidth: 1
      }]
    },
    options: {
      scales: {
        y: {
          beginAtZero: true
        }
      }
    }
  });
</script>
```

En de code staat daar ook uitgelegd. Ik vind de code sowieso niet zo heel moeilijk te begrijpen maar de uitleg staat er alsnog. 

Met dit stuk code kan je dus nu aan de gang.

Mijn aller eerste doel is nu om deze donut grafiek na te maken:

![image](https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/e03486fa-22b7-44d1-a4fb-ed2c206b0a52)

## Dynamische data toevoegen

Het belangrijkste is om de score te weergeven. Dit is dynamische data dus schrijf ik hier de volgende code voor: 

``` js
const score = <%= scanDetail.score %>;
```

Als eerste schrijf ik een const voor de dynamische data code. Dit scheelt mij later schrijf werk.

``` js
data: [score, 100 - score],
```

Hierna schrijf ik bij 'data' de score. Dus eigenlijk schrijf ik daar <%= scanDetail.score %>, wat dus data is dat uit de database komt.

Hierna komt er nog 100 - score. Omdat ik wil dat de cirkel word rond gemaakt. 

## Styling

Hierna heb ik de grafiek nog wat extra styling mee gegeven om de kleur en de look van de grafiek te proberen te repliceren:

``` js
backgroundColor: ['#FF9800', '#FFE0B3'],
                    borderWidth: 0.25,
                    borderRadius: [10, 0],
                }]
            },
            options: {
                cutout: '70%',
```

Nu heb ik dit:

![image](https://github.com/koeenm/sprint-12-proof-of-concept/assets/144009715/ef09570a-a479-4902-8da4-654f176b4455)

Ik moet er alleen nog even achter komen hoe ik de score % nog in de grafiek krijg maar daar ga ik mij later op focussen.

## Andere soorten grafieken

Tijdens het college kreeg ik uitleg over de 'bar graph'. Ik had alleen niet alleen een bar graph nodig, maar ook een donut graph en een line graph. Ik moest zelf even onderzoek doen hoe ik dit voor elkaar kon krijgen. Maar op de site van graph.js staat een duidelijke uitleg en ik kon daardoor met een makkelijke aanpassing de grafiek al veranderen: 

``` html
  new Chart(barChart, {
	          type: 'bar',
```

``` html
  new Chart(lineGraph, {
	       type: 'line',
```

### Meerdere grafieken in een project

Eerst werkte een tweede grafiek in mijn project niet. En ik kon er even niet achter komen waardoor dat kwam. Maar dit komt doordat ik elke grafiek een eigen id moet meegeven. Dat is best wel logisch. Dit heb ik als volgt opgelost:

``` html
	        <canvas id="bar-chart"></canvas>
	        const barChart = document.getElementById('bar-chart');
```

``` html
                <canvas id="line-chart"></canvas>
                const lineGraph = document.getElementById('line-chart');
```

Hier laat ik dus zien dat de de bijbehorende id van het canvas anders moet zijn bij elke nieuwe grafiek.

# Error state

Het is de bedoeling dat de website niet werkt wanneer de breedte van je scherm kleiner is dan 900px. Er is een voorbeeld gegeven als error state wanneer je scherm wel kleiner is dan 900px. 

## Media query

Door middel van een media query heb ik de error state laten tonen. 

``` css
.error-message {
    display: none;
  }

.main-content {
    display: block;
}

@media only screen and (max-width: 900px) {
    .error-message {
        display: flex;
    }

    .main-content {
        display: none;
    }
```

## Error en zero state

In mijn ejs heb ik alle content in de 'main-content' div gedaan. Zodat de grafieken en andere content op mijn pagina in een class weg kunnen worden gestopt. Mijn error state heb ik in een andere div gezet 'error-message'

``` html
  <div class="error-message">
    <img src="images/screensize.png" alt="screen is not big enough">
    <h2>Je scherm is te klein</h2>
    <p>AccessDash vereist een minimale schermbreedte van 900px</p>
  </div>
```

``` html
  <div class="main-content">
    <section class="heading">

    </section>
  </div>
```