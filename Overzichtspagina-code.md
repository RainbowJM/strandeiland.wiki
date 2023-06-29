### Code van de overzichtspagina
Hier gaan we de code van de overzichtspagina toelichten. De volledige code voor de overzichtspagina kun je in de suggestions.css en suggestions.ejs bestand vinden

<details>
<summary> <h3>Slogan<h3></summary>
<br>

![slogan](https://github.com/K3A101/meesterproef-2223/raw/main/images/slogan-onderdeel-v2.png)
Helemaal bovenaan van de pagina heb je een banner met daarin een slogan en een button die de gebruiker verwijst naar het formulier waar je een wens kan indienen. De bedoeling van dit banner was om de gebruikers een beeld kan geven dat ze op deze pagina de wensen voor Strandeiland kunnen bekijken. We hebben bij de slogan een CSS-animatie gemaakt om de aandacht van de gebruikers te trekken en om speelse sfeer te creëren.

Hieronder we de een stuk code geplaatst hoe het allemaal in elkaar zit. De volledige code kunnen in suggestions.css en s

### HTML van de slogan en de banner
```html

    <section class="slogan-container">
      <h1>
        <span>Draag bij</span>
        <span>aan</span>
        <span>Strandeiland</span>
        <span>Jouw ideeën, <br> onze toekomst!</span>
      </h1>

      <article class="slogan-call-to-action">
        <h2>Wensen voor Strandeiland</h2>
        <p>Wil jij ook bijdragen aan een sociaal, duurzaam en groen Strandeiland?</p>
        <a href="/form">Maak zelf een wens!</a>
      </article>

    </section>
```


### De CSS van de banner en de slogan
```css
/* Css voor de nieuwe versie van de slogan */
.slogan-wrapper {
  background: url("../images/intro-pic.webp");
  background-position: 25% 45%;
  width: 100%;
  padding: 0.5em;
  height: fit-content;
}

.slogan-container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  align-items: center;
  max-width: 75em;
  margin: 1.25em auto;
}

.slogan-container h1 {
  grid-column: span 2;
  position: relative;
  font-weight: 700;
  color: var(--white);
  padding: 1em 2em;
  padding-left: 0;
}

.slogan-container h1 span {
  display: block;
  width: fit-content;
  padding: .3em;
  margin: 0.7em 0;
}

.slogan-container span:nth-child(1) {
  background-color: var(--blue);
  color: var(--white);
  transform: rotate(5deg);

  animation-name: slogan-1;
  animation-duration: 0.5s;
  animation-iteration-count: infinite;
  animation-direction: alternate;
  animation-timing-function: cubic-bezier(0.125, 0.995, 1, 1);
}

.slogan-container span:nth-child(2) {
  background-color: var(--yellow);
  color: var(--black);
  transform: translateX(-20%);
}

.slogan-container span:nth-child(3) {
  background-color: var(--white);
  color: var(--black);
  animation-name: slogan-2;
  animation-duration: 0.9s;
  animation-iteration-count: infinite;
  animation-direction: alternate;
  animation-timing-function: cubic-bezier(0.125, 0.995, 1, 1);
}

.slogan-container span:nth-child(4) {
  background-color: var(--black);
  color: var(--white);
  transform: rotate(-5deg);
}

.slogan-call-to-action {
  background-color: var(--yellow);
  width: fit-content;
  padding: 1.5em;
  border-radius: 1em;
}

.slogan-call-to-action a {
  display: inline-block;
  margin-top: 0.5em;
  padding: 0.5em 1em;
  background-color: var(--black);
  color: var(--white);
  transition: all .5s ease-in-out;
}

.slogan-call-to-action a:hover {
  transform: rotate(-5deg);
  background-color: var(--blue);
}

@keyframes slogan-1 {
  0% {
    transform: translateY(0);
  }

  100% {
    transform: translateY(-1rem);
  }
}

@keyframes slogan-2 {
  0% {
    transform: rotate(0);
  }

  100% {
    transform: rotate(-8deg);
  }
}



```

![Wens aanmaak knop](https://github.com/K3A101/meesterproef-2223/raw/main/images/microinteractie-btn.png)

 Aan de rechterkant van dit component is er een vakje met daarin een subtitel en een vraag die stelt:'Wil je bijdragen aan een duurzame, groen en sociaal Strandeiland?' De bedoeling hiermee was de gebruikers aanmoedigen om een wens te gaan maken en hun bijdrage geven voor de ontwikkeling 
De bovenste onderdeel bestaat een hero afbeelding en een slogan. De bedoeling was om de gebruiker context te geven op wat de webpagina is.Dus mensen moet kunnen weten dat hier kan je wensen van anderen bekijken en kan je zelf een wens voor Strandeiland posten. In de eerste versie was het niet helemaal duidelijk wat de doel van de pagina was. Daarom heb ik een tweede versie gemaakt.

```html

```

```css

```

</details> 


<details>
<summary> <h3>De wensen<h3></summary>
<br>

```html

```

```css

```

</details> 

<details>
<summary> <h3>Laatst gemaakte wensen<h3></summary>
<br>

## Laatst gemaakte wensen met de data daarbij
![Laatst gemaakte wens](https://github.com/K3A101/meesterproef-2223/raw/main/images/laatst-gemaakte-wensen.png)

Tijdens de feedbacksessies, is naar voren gekomen om te vermijden om populaire wensen te zien. De kans wordt groot dat populaire wensen populairder worden en de nieuwe wensen blijven in de achtergrond. Wij dachten aan een oplossing om dit te vermijden. Onze oplossing was om aan de bovenkant van de overzichtspagina de drie recente gemaakte wensen te laten zien. Dan is het ook mogelijke om nieuwe en minder populaire wensen te bekijken. Hoe wordt bepaald dat een wens recent gemaakt is kan u bij de gepubliceerde datum en tijd zien. Voor meer duidelijkheid voor dit hebben we een stukje code toegevoegd waar we gaan uitleggen hoe het allemaal in elkaar zit Hieronder hebben we een stukje code gezet waar we kort gaan uitlichten hoe dit functionaliteit in elkaar zit. 

```js
// De laatst gemaakte wensen
  const { data: latestSuggestionsData, latestSuggestionsError } = await supabase
    .from("suggestion")
    .select()
    .order("created_at", { ascending: false })
    .limit(3);
```
Met dit functie hierboven hebben we gemaakt in [route.js](https://github.com/RainbowJM/strandeiland/blob/main/routes/route.js). De code zelf is geschreven met Express.js en JavaScript. Eerst worden de opgeslagen wensen vanuit de database gehaald met `.from("suggestion")` en in de `latestSuggestionData` variabel opgeslagen. Om de wensen te sorteren van nieuw naar oud wordt de `.order()` methode gebruikt. Dan wordt alle wensen geselecteerd en gesorteerd op datum met de parameter `created_at`. Om ervoor te zorgen dat er drie recente wensen per keer kan zien, hebben we de functie 
 `.limit(3)` toegevoegd. Daarna hebben we een object gemaakt waar we de data naar de HTML stuurt om dan de inhoud te tonen aan de gebruikers. 
```js
  res.render("index", {
      title: "Wensen",
      themes: themeData,
      suggestions: suggestionsData,
      totalSuggestions: count,
      latestSuggestions: latestSuggestionsData,
    });

```
Dit is de pagina waar we een for each loop hebben gemaakt waar op de array te itereren. 

```html
<!-- index.ejs -->
 <h2>Bekijk de laatst gemaakte wensen</h2>
      <section class="latest-ideas">
        <% latestSuggestions.forEach(suggestion=> { %>
          <%-include('./partials/latest-thumbnail.ejs',{suggestion: suggestion})%>
            <% }) %>
      </section>

<!-- latest-thumbnails -->
      <li>
                    <%= (new Date(suggestion.created_at)).toLocaleString("nl-NL", {
      day: "numeric",
      month: "short",
      year: "numeric",
      hour: "2-digit",
      minute: "2-digit",
     
    })%>
                </li>
```




</details>
<summary> <h3>Filter<h3></summary>
<br>

idk

</details>
