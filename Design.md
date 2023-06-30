# Prototype Design

## Wensen overzichtspagina 
Wanneer de gebruiker op de Hallo strandeiland website een wens wil bekijken, moet de gebruiker eerst naar de wensen overzichtspagina komen. Op deze pagina komen alle gemaakte wensen van leden van het platform. Hier kunnen ze per wens bekijken wat het inhoudt, de bijbehorende thema's en de hoeveelheid reacties. De reacties zijn verdeeld tot drie gebruikers rollen. De rollen zijn de trekkers, helpers en delers. Elk gebruikers rol heeft een icoon. Het icoon voor de trekkers zijn de drie personen, voor de helpers zijn het de schuddende handen en delers hebben een duim omhoog icoon. Als je meer over de overzichtspagina wil lezen kun je in de [productbiografie](https://github.com/K3A101/meesterproef-2223) kijken.

![image](https://github.com/RainbowJM/strandeiland/assets/90068272/b325dac8-a259-4da0-b901-47e246542c39)
![image](https://github.com/RainbowJM/strandeiland/assets/90068272/0b3b8169-455b-49a2-8bea-b3229cb4235a)
![image](https://github.com/RainbowJM/strandeiland/assets/90068272/5bf8b796-50ff-41fe-9e28-a42755343982)

Hier is een link van het Figma bestand om het proces van de [overzichtspagina](https://www.figma.com/file/Cgge9oYL0CnzDvwFD4tWuB/Minor-Web-en-Development-Meesterproef?type=design&node-id=1%3A327&mode=design&t=8XON3wiakvqLemkV-1) te bekijken.

### Features 
- [x] Gebruikers kunnen een overzicht zien van alle gemaakte wensen
- [x] Gebruikers kunnen het aantal reacties per wens zien 
- [x] Gebruikers kunnen de thema's per wens zien
- [x] Gebruikers kunnen een nieuwe wens aanmaken bij het klikken op de knop
- [x] Gebruikers kunnen de laatst gemaakte wensen zien

### Code van de overzichtspagina
Hier gaan we de code van de overzichtspagina toelichten. De volledige code voor de overzichtspagina kun je in het[suggestions.css](https://github.com/RainbowJM/strandeiland/blob/main/public/css/suggestions.css) en [index.ejs](https://github.com/RainbowJM/strandeiland/blob/main/views/index.ejs) bestand vinden.

<details>
<summary> <h3>Slogan<h3></summary>
<br>

![slogan](https://github.com/K3A101/meesterproef-2223/raw/main/images/slogan-onderdeel-v2.png)
Helemaal bovenaan van de pagina heb je een banner met daarin een slogan en een button die de gebruiker verwijst naar het formulier waar je een wens kan indienen. De bedoeling van de banner was om de gebruikers een beeld te geven dat ze op deze pagina de wensen voor Strandeiland kunnen bekijken. We hebben bij de slogan een CSS-animatie gemaakt om de aandacht van de gebruikers te trekken en om speelse sfeer te creëren.

Hieronder hebben we de een stuk code geplaatst hoe het allemaal in elkaar zit. De volledige code kunnen in suggestions.css.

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

Aan de rechterkant van dit component is er een vakje met daarin een subtitel en een vraag die stelt:'Wil je bijdragen aan een duurzame, groen en sociaal Strandeiland?' De bedoeling hiermee was de gebruikers aanmoedigen om een wens te gaan maken en hun bijdrage geven voor de ontwikkeling van Strandeiland.
Wanneer de gebruiker naar de `maak zelf een wens ` knop klikt, worden ze doorgestuurd naar een pagina waar je de wens kan maken.

</details> 


<details>
<summary> <h3>De wensen<h3></summary>
<br>

![Wensen](https://github.com/K3A101/meesterproef-2223/raw/main/images/thumbnails-dezelfde-height.png)
Op de wensen overzichtspagina kan de gebruiker verschillende wensen van anderen bekijken en lezen. Ze kunnen al een beeld krijgen waarover de wens gaat, want elke wens heeft een foto, een titel, de bijbehorende thema's en een preview van de wens beschrijving. Onderaan kan de gebruiker het aantal trekkers, helpers en delers zien die op de wens hebben gereageerd. Voor de lay-out hebben we CSS-grid gebruikt om de wensen in vier kolommen te verdelen. Met de grid is het handiger omdat je kan de ruimte benutten en zoveel mogelijk wensen laten zien. 

#### Hoe word de dat opgehaald?
In de server hebben we een functie geschreven hoe we de data vanuit de database ophalen. We moet per tabel een variabele maken om de data op te slaan. Dus voor de wensen hebben we de wensen informatie `suggestion` opgehaald, de thema's `themes` en de gebruikers `resident`. Daarna wordt de opgehaalde data naar de HTML gestuurd om de content te tonen. 

### Data vanuit de database ophalen voor de wensen
```javascript
router.get("/", async (req, res) => {
  const { data: themeData, themeError } = await supabase.from("theme").select();
  const { data: themeSuggestions, themeSuggestionsError } = await supabase
    .from("suggestion_theme")
    .select();
  const { data: suggestionsData, error: suggestionsError } = await supabase
    .from("suggestion")
    .select();
  const { data: latestSuggestionsData, latestSuggestionsError } = await supabase
    .from("suggestion")
    .select()
    .order("created_at", { ascending: false })
    .limit(3);
  const { count, error } = await supabase
    .from("suggestion")
    .select("*", { count: "exact", head: true });
  const { data: residentSuggestionData, residentSuggestionError } =
    await supabase.from("resident_suggestion").select();
  const { data: residentData, residentError } = await supabase
    .from("resident")
    .select();

  for (const latestSuggestion of latestSuggestionsData) {
    for (const residentSuggestion of residentSuggestionData) {
      if (latestSuggestion.id === residentSuggestion.suggestion_id) {
        for (const resident of residentData) {
          if (resident.id === residentSuggestion.resident_id) {
            latestSuggestion.amb = resident;
          }
        }
      }
    }
  }

  function shuffleArray(array) {
    for (let i = array.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [array[i], array[j]] = [array[j], array[i]];
    }
  }

  const suggestionsWithThemes = [];
  for (let i = 0; i < suggestionsData.length; i++) {
    const suggestion = suggestionsData[i];
    const themeIds = [];
    for (let j = 0; j < themeSuggestions.length; j++) {
      const item = themeSuggestions[j];
      if (item.suggestionId === suggestion.id) {
        themeIds.push(item.themeId);
      }
    }
    const themes = [];
    for (let k = 0; k < themeIds.length; k++) {
      const themeId = themeIds[k];
      let theme = null;
      for (let l = 0; l < themeData.length; l++) {
        const item = themeData[l];
        if (item.id === themeId) {
          theme = item;
          break;
        }
      }
      if (theme) {
        themes.push(theme.label);
      }
    }
    suggestionsWithThemes.push({
      ...suggestion,
      themes: themes,
    });
  }

  const latestsuggestionsWithThemes = [];
  for (let i = 0; i < latestSuggestionsData.length; i++) {
    const suggestion = latestSuggestionsData[i];
    const themeIds = [];
    for (let j = 0; j < themeSuggestions.length; j++) {
      const item = themeSuggestions[j];
      if (item.suggestionId === suggestion.id) {
        themeIds.push(item.themeId);
      }
    }
    const themes = [];
    for (let k = 0; k < themeIds.length; k++) {
      const themeId = themeIds[k];
      let theme = null;
      for (let l = 0; l < themeData.length; l++) {
        const item = themeData[l];
        if (item.id === themeId) {
          theme = item;
          break;
        }
      }
      if (theme) {
        themes.push(theme.label);
      }
    }
    latestsuggestionsWithThemes.push({
      ...suggestion,
      themes: themes,
    });
  }
  

  shuffleArray(suggestionsWithThemes);

  if (
    themeError ||
    suggestionsError ||
    latestSuggestionsError ||
    themeSuggestionsError
  ) {
    console.error(
      "Error:",
      themeError ||
        suggestionsError ||
        latestSuggestionsError ||
        themeSuggestionsError
    );
  } else {
    res.render("index", {
      title: "Wensen",
      themes: themeData,
      suggestions: suggestionsWithThemes,
      latestSuggestions: latestsuggestionsWithThemes,
      totalSuggestions: count,
    });
  }
});

```
### HTML structuur voor de wensen
Dit is het structuur van de HTML pagina voor de wensen. Wij hebben vanuit de server de content vanuit de database opgehaald en op de pagina weergegeven. 

```html
<section class="thumbnail-container">
    <figure>
        <img loading="lazy" src="<%= suggestion.image %>"
            alt="Wens afbeelding"
            width="100" height="200">
            
    </figure>

    <a href="/wens/<%= suggestion.id %>">
        <article>
            <ul class="suggestion-themes">
                 <% suggestion.themes.forEach(theme => { %>          
                    <li><%=theme%></li>
                 <% }) %>
            </ul>

            <ul class="user-info">
                <li>Pieter van der baas</li>
                <li><%= suggestion.created_at%></li>
            </ul>

            <h2><%= suggestion.title%></h2>
            <p><%= suggestion.description%></p>

            <ul class="statistics">
                <li>  <img src="../../images/trekkers.svg" alt="trekkers" width="100" height="40"> <span>5</span></li>
                <li><i class="fa-regular fa-handshake fa-lg" style="color: #000000;"></i> <span>2</span></li>
                <li><i class="fa-regular fa-thumbs-up fa-lg" style="color: #000000;"></i><span><%= suggestion.amount_vote%></span></li>
            </ul>
        </article>
    </a>
</section>
```
### De css voor de wensen
```css

/***************************/
/*  SUGGESTIONS THUMBNAILS */
/***************************/

.thumbnail-container {
  background-color: var(--white);
  border-radius: var(--border-radius-medium);
}

.thumbnail-container img {
  width: 100%;
  border-radius: var(--border-radius-medium);
}

.thumbnail-container figure {
  position: relative;
  height: 15.625em;
  background-color: var(--yellow);
  border-radius: var(--border-radius-medium);
}

.thumbnail-container figcaption {
  background-color: var(--yellow);
  color: var(--black);
  position: absolute;
  top: 1em;
  left: 1em;
  padding: 0.3em;
  font-weight: bold;
}

.user-info {
  display: grid;
  grid-template-columns: 1fr 1fr;
}

.user-info li:nth-child(2) {
  text-align: right;
}

.thumbnail-container article {
  padding: 1em;
  color: var(--black);
  background-color: var(--white);
  transform: translateY(-18%);
  border-radius: var(--border-radius-medium);
}

.thumbnail-container article p {
  position: relative;
  height: 8em;
  overflow: hidden;
}

.thumbnail-container article p::before {
  content: "";
  width: 100%;
  height: 100%;
  position: absolute;
  top: 0;
  left: 0;
  background: linear-gradient(transparent 10px, var(--white));
}

.thumbnail-container article h2 {
    height: 4em;
  font-size: 1.5em;
  width: 100%;
  font-weight: 700;
  margin: 0.5em 0;
}

.statistics {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  margin-top: 1.25em;
  place-items: center;
}

.statistics li {
  text-align: center;
  display: flex;
  align-items: center;
}

.statistics img {
  width: 32%;
  border-radius: 0;
  margin-left: 1em;
}

.statistics span {
  margin-left: 0.2em;
}

.suggestion-themes {
  margin: 0.5em 0;
  display: flex;
  flex-wrap: wrap;
  width: 100%;
  gap: 0.5em;
  font-size: .9em;
  flex-direction: row;
}

.suggestion-themes li {
  background-color: var(--light-grey);
  padding: 0.5em;
  border-radius: 0.5em;
}

.suggestion-themes li::first-letter {
  text-transform: uppercase;
}

```

</details> 

<details>
<summary> <h3>Laatst gemaakte wensen<h3></summary>
<br>

## Laatst gemaakte wensen met de data daarbij
![Laatst gemaakte wens](https://github.com/K3A101/meesterproef-2223/raw/main/images/laatst-gemaakte-wensen.png)

Tijdens de feedback sessies is naar voren gekomen te vermijden om populaire wensen te zien. De kans wordt groot dat populaire wensen nog populairder worden en de nieuwe wensen blijven in de achtergrond. Wij dachten aan een oplossing om dit te vermijden. Onze oplossing was om aan de bovenkant van de overzichtspagina de drie recente gemaakte wensen te laten zien. Dan is het ook mogelijke om nieuwe en minder populaire wensen te bekijken. Hoe wordt bepaald dat een wens recent gemaakt is kan u bij de gepubliceerde datum en tijd zien. Voor meer duidelijkheid hebben we een stukje code toegevoegd waar we gaan uitleggen hoe het allemaal in elkaar zit. Hieronder hebben we een stukje code gezet waar we kort toelichten hoe deze functionaliteit in elkaar zit. 

```js
// De laatst gemaakte wensen
  const { data: latestSuggestionsData, latestSuggestionsError } = await supabase
    .from("suggestion")
    .select()
    .order("created_at", { ascending: false })
    .limit(3);
```
Deze functie hierboven hebben we gemaakt in [route.js](https://github.com/RainbowJM/strandeiland/blob/main/routes/route.js). De code is geschreven met Express.js en JavaScript. Eerst worden de opgeslagen wensen vanuit de database gehaald met `.from("suggestion")` en in de `latestSuggestionData` variabel opgeslagen. Om de wensen te sorteren van nieuw naar oud wordt de `.order()` methode gebruikt. Dan wordt alle wensen geselecteerd en gesorteerd op datum met de parameter `created_at`. Om ervoor te zorgen dat er drie recente wensen per keer kan zien, hebben we de functie 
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

<details>
<summary> <h3>Filter</h3></summary>
<br>

De laatste functionaliteit op de wensen overzichtspagina is de filter. De filter is momenteel niet werkend omdat de opdrachtgever aangaf dat zij deze techniek al beschikken en het dus niet nodig is dat wij dat werkend krijgen. Dus wij hebben wel het idee bedacht hoe die zou moeten werken. Wanneer de gebruikers de wensen filteren kunnen ze dit op basis van thema's doen. Dus de gebruiker moet dan op de filter dropdown menu klikken en er komt een vakje met de thema's tevoorschijn. Dan kunnen de gebruiker meerder thema's kiezen en de pagina verandert naar de wensen die deze thema's hebben. Ook kunnen de gebruikers dan hun keuzes wissen en weer een andere thema kiezen of verandert de pagina terug met alle wensen.  Qua code is het momenteel alleen mogelijk om de dropdown menu te openen en thema's selecteren. Hieronder staat de code die we hebben gebruikt voor de code. 

### HTML voor de filter
```html
<fieldset>
    <ul>
        <li class="theme-btn" data-filter-target="#theme">
            <span> <b>Filteren op:</b></span>
            <span>Thema <i class="fa-solid fa-angle-down"></i></span>
        </li>
        <li>
            <span>Zoek op trefwoord</span>
            <label for="search">
                <i class="fa-solid fa-magnifying-glass" style="color: #000000;"></i>
                <input type="text" name="search" id="search" placeholder="Zoek op treftwoord">
            </label>
            
        </li>
        <li class="sort-btn" data-filter-target="#sorting">
            <span>Sorteren op:</span>
            <span>Meest recente <i class="fa-solid fa-angle-down"></i></span>
           
        </li>
    </ul>

    <section class="filter-content">
        <article id="theme" data-filter-content>
            <ul class="theme-filter-items">
                <% themes.forEach(theme => { %>
                <li><label><input type="checkbox" name="theme" value="<%= theme.label%>"><span><%= theme.label%></span></label></li>
                <% }) %>
                
            </ul>
            <button class="filter-theme-results-btn" type="submit" aria-label="toon resultaten">Toon resultaten</button>
        </article>

    <article id="sorting" data-filter-content>
        <ul class="sorting-filter-items">
            <li><label><input type="radio" name="sort" value="recent"><span>Meest Recente</span></label></li>
            <li><label><input type="radio" name="sort" value="delers"><span>Meest gedeeld</span></label></li>
            <li><label><input type="radio" name="sort" value="trekkers"><span>Meeste trekkers</span></label></li>
            <li><label><input type="radio" name="sort" value="helpers"><span>Meeste helpers</span></label></li>
        </ul>
    
        <button class="filter-sort-results-btn" type="submit">Toon resultaten</button>
    </article>

    </section>
</fieldset>

```

### CSS voor de filter
```css
/**********/
/* FILTER */
/**********/
main form {
  position: relative;
  max-width: 75em;
  margin: 1.25em auto;
  display: flex;
  flex-direction: row;
  align-items: center;
}

form fieldset {
  flex-grow: 2;
  border: none;
}

form fieldset>ul {
  display: flex;
  gap: 1.25em;
}

form fieldset>ul li {
  display: flex;
  flex-direction: column;
}

form fieldset>ul li span {
  display: inline-block;
}

form fieldset>ul li span:nth-of-type(1) {
  font-weight: bold;
  margin-bottom: 0.2em;
}

form fieldset>ul li span:nth-of-type(2) {
  background-color: var(--white);
  padding: 0.5rem 1rem;
}

form fieldset>ul li span:nth-of-type(2):hover {
  cursor: pointer;
}

form fieldset>ul li:nth-of-type(2) label {
  background-color: var(--white);
  padding: 0.4rem 1rem;
  width: fit-content;
  height: fit-content;
}

.sort-btn {
  margin-left: 2em;
}

input[name="search"] {
  width: 20em;
  padding: 0.5em 1em;
  border: none;
}

form a {
  display: inline-block;
  padding: .5em 1em;
  background-color: var(--black);
  color: var(--white);
}

.filter-content button[type="submit"] {
  margin-top: 0.5em;
  background-color: var(--black);
  color: var(--white);
  border: none;
  padding: 1em;
  width: 100%;
  text-align: center;
  font-family: var(--font);
  font-weight: bold;
}

.filter-content button[type="submit"]:hover {
  background-color: var(--blue);
  cursor: pointer;
}

form a:hover {
  background-color: var(--blue);
}

#sorting,
#theme {
  position: absolute;
  z-index: 2;
  display: none;
  width: fit-content;
  padding: 1em;
  background-color: var(--white);
  grid-column: span 2;
  cursor: pointer;
}

#theme.show-filter-menu {
  display: block;
  transform-origin: top;
  animation: smooth-dropdown 0.3s ease-in-out both alternate;
}

#sorting.show-filter-menu {
  display: block;
    animation: smooth-dropdown 0.3s ease-in-out both alternate;
}
@keyframes smooth-dropdown {
  from { opacity: 0;}
  to {opacity: 1;}
}

.active[data-filter-content] {
  display: block;
}

.theme-filter-items {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 0.625em;
}

.sorting-filter-items {
  display: grid;
  gap: 0.4em;
}

.theme-filter-items li,
.sorting-filter-items li {
  display: flex;
  background-color: var(--light-grey);
  width: 100%;
  height: 100%;
}

.theme-filter-items input[type="checkbox"],
.sorting-filter-items input[type="radio"] {
  appearance: none;
  -webkit-appearance: none;
}

.theme-filter-items span,
.sorting-filter-items span {
  display: inline-block;
  padding: 0.5em;
  width: 8.625em;
}

.theme-filter-items span::first-letter,
.sorting-filter-items span::first-letter{
  text-transform: uppercase;
}

.sorting-filter-items span {
  width: 20em;
}

input:checked+span {
  background-color: var(--black);
  color: var(--white);
  padding: 0.5em;
}

#sorting {
  transform: translateX(141%);
}

.close-filter {
  background-color: none;
  border: none;
  font-family: var(--font);
  text-decoration: underline;
  line-height: 1.5;
}
```

</details>

***

## Wens detailpagina
Gebruikers kunnen ook wensen bekijken op de detail pagina. Hier kom je op via de overzichtpagina. Op deze pagina worden de gebruikers en hun rollen weergegeven. Dus je hebt trekkers, helpers en delers en al deze leden hiervan zijn te vinden op deze pagina. Ook kun je op hun account klikken en zo ga je naar hun profiel (de gebruikerspagina). Ook kun je op deze pagina meer lezen over de wens, je ziet de thema's en het tijdstip dat de wens is geplaatst. Daarnaast is zijn er realtime berichten beschikbaar. Hier kan je berichten sturen naar andere leden en reageren op elkaar. Als je meer over de detailpagina wil lezen kun je in deze [productbiografie](https://github.com/Hilal-Tapan/meesterproef-2223) bekijken!

![image](https://github.com/Hilal-Tapan/meesterproef-2223/blob/main/docs/img/goede-detail.png)

Hier is een link van het Figma bestand om het proces van de [detailpagina](https://www.figma.com/file/Cgge9oYL0CnzDvwFD4tWuB/Minor-Web-en-Development-Meesterproef?type=design&node-id=1-328&mode=design&t=zWdY59zNF4Ka8VDM-0) te bekijken!

### Features
- [x] Gebruikers kunnen meer informatie lezen over de wens
- [x] Gebruikers kunnen trekkers, helpers en delers zien
- [x] Gebruikers kunnen realtime berichten sturen naar elkaar
- [x] Gebruikers kunnen het aantal reacties per wens zien 
- [x] Gebruikers kunnen de thema's per wens zien

### Code
<details>
<summary>Data ophalen</summary>
<br>

### Data ophalen voor de detailpage
Op de detailpagina van de wensen kan de gebruiker de wens uitgebreid bekijken. Deze wensen worden opgehaald uit de database. De wensen hebben een foto, een titel en de bijbehorende thema's. Deze zijn allemaal gekoppeld aan het ID per wens die word opgeslagen tijdens het aanmaken van deze wens in de form. Vervolgens worden ze opgehaald op de detailpage.

#### Data vanuit de database ophalen voor de wensen
```js
router.get("/wens/:id", async (req, res) => {
  const suggestionId = req.params.id;
  const { data: suggestionData, error } = await supabase
    .from("suggestion")
    .select()
    .eq("id", suggestionId)
    .single();

  let defaultTime = suggestionData.created_at;
  let date = new Date(defaultTime).toLocaleDateString("nl-NL", {
    day: "numeric",
    month: "long",
    year: "numeric",
    hour: "2-digit",
    minute: "2-digit",
  });

  const { data: residentSuggestionData, residentSuggestionError } =
    await supabase.from("resident_suggestion").select();

  const { data: residentData, residentError } = await supabase
    .from("resident")
    .select();

  const { data: themeData, themeError } = await supabase.from("theme").select();

  const { data: suggestionThemeData, suggestionThemeError } = await supabase
    .from("suggestion_theme")
    .select();

  let listSuggestions = [];
  let theme = [];
  for (const residentSuggestion of residentSuggestionData) {
    for (const resident of residentData) {
      if (residentSuggestion.resident_id === resident.id) {
        if (residentSuggestion.suggestion_id === suggestionData.id) {
          suggestionData.resident = resident;
          listSuggestions.push(suggestionData);
        }
      }
    }
  }

  for (const suggestion of listSuggestions) {
    let relatedThemes = [];
    for (const ts of suggestionThemeData) {
      if (ts.suggestionId === suggestion.id) {
        relatedThemes.push(ts);
      }
    }
    for (const relatedTheme of relatedThemes) {
      for (const t of themeData) {
        if (t.id === relatedTheme.themeId) {
          theme.push(t);
        }
      }
    }
  }

  if (
    error ||
    residentSuggestionError ||
    residentError ||
    themeError ||
    suggestionThemeError
  ) {
    console.error(
      "Error fetching suggestion:",
      error ||
        residentSuggestionError ||
        residentError ||
        themeError ||
        suggestionThemeError
    );
  } else {
    res.render("suggestion", {
      title: "Wens",
      suggestion: suggestionData,
      time: date,
      themes: theme,
    });
  }
});
```

Deze code haalt gegevens op uit de database met behulp van Supabase. De code zoekt een suggestie met een specifiek ID en haalt ook gerelateerde gegevens op, zoals residenten en thema's. Vervolgens worden de gegevens samengesteld en wordt een sjabloon ("suggestion") gerenderd met de verkregen gegevens. Als er fouten optreden bij het ophalen van de gegevens, worden deze in de console weergegeven.

#### Html structuur voor detailpage fetch
Dit is het structuur van de HTML pagina voor de detailpage wens. Wij hebben vanuit de server de content vanuit de database opgehaald en op de pagina weergegeven.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <%- include('./partials/head'); %>
    <link rel="stylesheet" href="/css/suggestion.css">
    <link rel="stylesheet" href="/css/chat.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
</head>

<body>
    <header>
        <%- include('./partials/header'); %>
    </header>

    <div class="terug">
        <i class="fa fa-arrow-circle-left" aria-hidden="true"></i>
        <a href="/">Terug</a>
    </div>

    <main>
        <section class="wish">
            <div id="img-container">
                <img src="<%= suggestion.image%> " alt="Vanuit de natuur">
            </div>
            <article>
                <h2> <%= suggestion.title %> </h2>
                <section class="join" id="suggestion-label">
                    <% themes.forEach(theme => { %>
                    <h3> <%= theme.label %> </h3>
                    <% }) %>
                </section>
                <p id="time"> Geplaatst op <%= time %></p>
                <p> <%= suggestion.description %> </p>
                <section class="join">
                    <button aria-label="word trekker">Word trekker</button>
                    <button aria-label="help mee">Help mee</button>
                    <button aria-label="deel deze wens">Deel deze wens</button>
                </section>
            </article>
            <section id="chat">
                <h2>Reacties</h2>
                <ul class="chat-section"></ul>
                <p id="typing"></p>
                <form class="message-input">
                    <input type="text" id="message-input" autocomplete="off" placeholder="Type your message..">
                    <button type="submit" id="message-button" aria-label="verstuur bericht"><i
                            class="fa-regular fa-paper-plane" style="color: #000000"></i></button>
                </form>
            </section>
        </section>
    </main>

    <footer>
        <%- include('./partials/footer'); %>
    </footer>
    <script src="/socket.io/socket.io.js"></script>
    <script type="module" src="/js/script.js"></script>
</body>

</html>
```

</details>

***

<details>
<summary>Berichten met socket.io</summary>
<br>

### Berichten met socket.io
Op de detailpage hebben we een plek waar je realtime reacties kunt zetten. We hebben ervoor gekozen om realtime berichten te kunnen plaatsen zodat de gebruikers hun pagina niet te hoeven refreshen maar direct berichten zien binnenstromen. We hopen op deze manier dat de communicatie verhoogd word per wens, omdat dit nu niet heel veel gedaan wordt. De berichten zijn technisch gerealiseerd met socket.io en ik zal even de code toelichten.

#### Server side code
```js
require("dotenv").config();
const express = require("express");
const app = express();
const http = require("http").createServer(app);
const io = require("socket.io")(http);
const port = process.env.PORT || 6954;
const bodyParser = require("body-parser");
const router = require('./routes/route')
const historySize = 100;

let history = [];
let typing = [];
let options = {
  maxAge: '2y',
  etag: false
}

app.set("view engine", "ejs");
app.set("views", "./views");

app.use(express.static('public', options));
app.use(bodyParser.urlencoded({ extended: true }));
app.use(bodyParser.json());
app.use('/', router);

io.on("connection", (socket) => {
  console.log("user connected");

  socket.emit("history", history);

  socket.on("message", (message) => {
    while (history.length > historySize) {
      // Remove the oldest message.
      history.shift();
    }
    history.push(message);

    io.emit("message", {
      message: message.message,
      name: message.name,
      id: socket.id,
      time: message.time,
    });
  });

  socket.on("typing", (user) => {
    let exists = false;

    // Check if the user is already in the array.
    typing.forEach((client) => {
      if (client[1] == socket.id) {
        exists = true;
      }
    });

    if (user.typing && !exists) {
      // Add the name and connection ID to the list of typing users.
      typing.push([user.name, socket.id]);
    } else if (!user.typing) {
      // Remove the name and connection ID from the list of typing users.
      typing.forEach((client, index) => {
        if (client[1] == socket.id) {
          // Remove the user from the list of typing users.
          typing.splice(index, 1);
        }
      });
    }

    io.emit("typing", typing);
  });

  socket.on("disconnect", () => {
    console.log(`user ${socket.id} disconnected`);
  });
});

http.listen(port, () => {
  console.log(`Example app listening on  http://localhost:${port}`);
});
```

#### Client side code
```js
const socket = io();

if (submitMessage) {
  submitMessage.addEventListener("click", (event) => {
    event.preventDefault();
    const date = new Date().toLocaleString("nl-NL", {
      weekday: "short",
      day: "numeric",
      month: "short",
      year: "numeric",
      hour: "2-digit",
      minute: "2-digit",
    });

    if (input.value) {
      socket.emit("message", {
        message: input.value,
        name: "Jane Doe",
        time: date,
      });

      add(input.value, "Jane Doe", date, socket.id);
      input.value = "";
    }
  });
}

if (input) {
  input.addEventListener("input", (event) => {
    event.preventDefault();
    socket.emit("typing", {
      name: "Jane Doe",
      typing: true,
    });
    setTimeout(() => {
      socket.emit("typing", {
        name: "Jane Doe",
        typing: false,
      });
    }, 3000);
  });
}

socket.on("message", (message) => {
  if (message.id != socket.id) {
    add(message.message, message.name, message.time, message.id);
  }
});

socket.on("history", (history) => {
  history.forEach((message) => {
    add(message.message, message.name, message.time, message.id);
  });
});

socket.on("typing", (typing) => {
  let names = [];

  // Get the names of the users that are typing.
  typing.forEach((client) => {
    if (client[1] != socket.id) {
      // Add the name to the list.
      names.push(client[0]);
    }
  });

  if (names.length == 0) {
    typingElement.innerHTML = "";
  } else if (names.length == 1) {
    // Fill the typing indicator with text
    typingElement.innerHTML = `💬${names[0]} is sending a message...`;
  } else {
    // Fill the typing indicator with text
    typingElement.innerHTML = `💬${names
      .slice(0, -1)
      .join(", ")} and ${names.slice(-1)} are sending a message...`;
  }
});
```

#### Html
Dit is de structuur van de HTML sectie voor het berichten onderdeel.

```html
 <section id="chat">
                <h2>Reacties</h2>
                <ul class="chat-section"></ul>
                <p id="typing"></p>
                <form class="message-input">
                    <input type="text" id="message-input" autocomplete="off" placeholder="Type your message..">
                    <button type="submit" id="message-button" aria-label="verstuur bericht"><i
                            class="fa-regular fa-paper-plane" style="color: #000000"></i></button>
                </form>
            </section>
```

</details>

***
<details>
<summary>Trekkers, helpers en delers</summary>
<br>

### Trekkers, helpers en delers
Op de detailpage zijn de trekkers, helpers en delers te zien voor de desbetreffende wens. Je kan navigeren naar hun user profielen die uit de database zijn gelinkt. Bij de delers kun je klikken voor korte informatie en wanneer je meer wilt weten kun je ook naar hun profiel gaan. Dit hebben we gedaan omdat er soms 80 delers zijn bij een wens en als je een voor een iemands naam wilt laten zien dan wordt de pagina super lang. Hierdoor hebben we alleen profielfoto's gebruikt en bij klik zie je meer informatie.

#### Html
```html
<aside id="joiners" class="joiners">
            <div id="ambassador" class="helping-item">
                <h2>Trekkers</h2>
                <h3>Trekkers van deze wens: 1</h3>
                <ul tabindex="0">
                    <%- include('./partials/ambassador.ejs', suggestion)%>
                </ul>
            </div>
            <div id="helpers" class="helping-item">
                <h2>Helpers</h2>
                <h3>Helpers van deze wens: 5</h3>
                <ul>
                    <li>
                        <img src="/images/mia.png" alt="mia">
                        <a href="/user/Mia" id="help-link">
                            <h3>Mia Thompson</h3>
                            <h4>Modeblogger</h4>
                        </a>
                    </li>
                    <li>
                        <img src="/images/emma.png" alt="emma">
                        <a href="/user/Emma" id="help-link">
                            <h3>Emma Johnson</h3>
                            <h4>Digitale Marketing Specialist</h4>
                        </a>
                    </li>
                    <li>
                        <img src="/images/david.png" alt="david">
                        <a href="/user/David" id="help-link">
                            <h3>David Nguyen</h3>
                            <h4>Software Engineer</h4>
                        </a>
                    </li>
                    <li>
                        <img src="/images/mia.png" alt="mia">
                        <a href="/user/Mia" id="help-link">
                            <h3>Mia Thompson</h3>
                            <h4>Docent</h4>
                        </a>
                    </li>
                    <li>
                        <img src="/images/jaap.png" alt="jaap">
                        <a href="/user/Jaap" id="help-link">
                            <h3>Jaap Erts</h3>
                            <h4>Docent</h4>
                        </a>
                    </li>

                </ul>
            </div>
            <div id="sharers" class="helping-item">
                <h2>Delers</h2>
                <h3>20 personen delen deze wens</h3>
                <ul>
                    <li class="box-click">
                        <button>
                            <img src="/images/mia.png" alt="mia">
                            <div class="box" aria-label="profiel van mia thompson">
                                <h3>Mia Thomps</h3>
                                <h4>docent</h4>
                                <a href="/user/Mia">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/jaap.png" alt="jaap">
                            <div class="box" aria-label="profiel van Jaap Erts">
                                <h3>Jaap Erts</h3>
                                <h4>Docent</h4>
                                <a href="/user/Jaap">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/david.png" alt="david">
                            <div class="box" aria-label="profiel van Davind Nguyen">
                                <h3>David Nguyen</h3>
                                <h4>Docent</h4>
                                <a href="#/user/David">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/mia.png" alt="mia">
                            <div class="box" aria-label="profiel van mia thompson">
                                <h3>Mia Thomps</h3>
                                <h4>Docent</h4>
                                <a href="/user/Mia">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" aria-label="profiel van Emma Johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/david.png" alt="david">
                            <div class="box" aria-label="profiel van David Nguyen">
                                <h3>David Nguyen</h3>
                                <h4>Docent</h4>
                                <a href="/user/David">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" id="box-left" aria-label="profiel van Emma Johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/jaap.png" alt="jaap">
                            <div class="box" aria-label="profiel van jaap erts">
                                <h3>Jaap Erts</h3>
                                <h4>Docent</h4>
                                <a href="/user/Jaap">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/david.png" alt="david">
                            <div class="box" aria-label="profiel van David Nguyen">
                                <h3>David Nguyen</h3>
                                <h4>Docent</h4>
                                <a href="/user/David">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" aria-label="profiel van emma Johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" aria-label="profiel van emma johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" aria-label="profiel van emma johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/mia.png" alt="mia">
                            <div class="box" aria-label="profiel van mia thompson">
                                <h3>Mia Thomps</h3>
                                <h4>Docent</h4>
                                <a href="/user/Mia">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" id="box-left" aria-label="profiel van emma johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/mia.png" alt="mia">
                            <div class="box" aria-label="profiel van mia thompson">
                                <h3>Mia Thomps</h3>
                                <h4>Docent</h4>
                                <a href="/user/Mia">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/david.png" alt="david">
                            <div class="box" aria-label="profiel van david Nguyen">
                                <h3>David Nguyen</h3>
                                <h4>Docent</h4>
                                <a href="/user/David">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" aria-label="profiel van emma johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/david.png" alt="david">
                            <div class="box" aria-label="profiel van david Nguyen">
                                <h3>David Nguyen</h3>
                                <h4>Docent</h4>
                                <a href="/user/David">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" aria-label="profiel van emma johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/jaap.png" alt="jaap">
                            <div class="box" aria-label="profiel van jaap erts">
                                <h3>Jaap Erts</h3>
                                <h4>Docent</h4>
                                <a href="/user/Jaap">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" id="box-left" aria-label="profiel van emma johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/david.png" alt="david">
                            <div class="box" aria-label="profiel van david Nguyen">
                                <h3>David Nguyen</h3>
                                <h4>Docent</h4>
                                <a href="/user/David">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/emma.png" alt="emma">
                            <div class="box" aria-label="profiel van emma johnson">
                                <h3>Emma John</h3>
                                <h4>Docent</h4>
                                <a href="/user/Emma">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                    <li class="box-click">
                        <button>
                            <img src="/images/mia.png" alt="mia">
                            <div class="box" aria-label="profiel van mia thompson">
                                <h3>Mia Thomps</h3>
                                <h4>Docent</h4>
                                <a href="/user/Mia">Bekijk profiel</a>
                            </div>
                        </button>
                    </li>
                </ul>
            </div>
        </aside>
        </div>
```

#### CSS
```css
.joiners {
  grid-column-start: 2;
  grid-row-start: 1;
  margin: 0 0 0 2em;
  display: flex;
  display: grid;
  grid-auto-rows: max-content;
  gap: 2em;
}

.joiners>div {
  position: relative;
}

.joiners h2 {
  color: var(--white);
  background-color: var(--blue);
  padding: 0.5em;
  margin-bottom: 1em;
  font-size: 1.25em;
  position: absolute;
  text-align: center;
}

.joiners h4 {
  font-size: 0.75em;
  color: var(--dark-grey);
  font-weight: lighter;
  position: absolute;
  line-height: 1em;
  margin-top: .6em
}

.joiners div ul li {
  display: flex;
  margin: 0 0.5em 0.5em 0;
  background-color: var(--white);
}

.joiners img {
  width: 2em;
  height: 2em;
  border-radius: var(--border-radius-large);
  background-color: var(--white);
  margin-right: 0.5em;
  cursor: pointer;
}

#ambassador>h3 {
  font-size: 0.875em;
  margin-top: 4em;
  color: var(--black);
  font-weight: lighter;
}

#ambassador>div h2 {
  font-weight: lighter;
}

#ambassador ul {
  margin-top: 1em;
}

#ambassador ul li {
  padding: 1em;
  border-radius: var(--border-radius-small);
}

#ambassador ul li div h3 {
  font-weight: lighter;
}

#ambassador img {
  object-fit: cover;
  width: 4.5em;
  height: 4.5em;
}

#helpers>h3 {
  font-size: 0.875em;
  margin-top: 4em;
  color: var(--black);
  font-weight: lighter;
}

#helpers img {
  width: 4em;
  height: 4em;
}

#helpers ul {
  margin-top: 1em;
  display: flex;
  flex-direction: column;
  display: grid;
  grid-template-columns: 1fr 1fr;
}

#helpers ul li {
  display: flex;
  padding: 0.5em;
  border-radius: var(--border-radius-small);
}

#helpers ul li h3 {
  font-weight: lighter;
  color: var(--dark-grey);
  line-height: 1em;
  font-family: var(--font);
}

#sharers>h3 {
  font-size: 0.875em;
  margin-top: 4em;
  color: var(--black);
  font-weight: lighter;
}

#sharers ul {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
  background-color: var(--white);
  margin-top: 1em;
  padding: 1em;
  border-radius: var(--border-radius-medium);
}

#sharers ul li {
  display: flex;
  margin: 0.3em 0;
  justify-content: center;
  align-items: center;
  position: relative;
}

#sharers ul li img {
  height: 3em;
  width: 3em;
  cursor: pointer;
}

#sharers li img:hover {
  filter: drop-shadow(0.313em 0.313em 0.063em var(--yellow));
}

.box {
  display: none;
  position: absolute;
  background-color: var(--white);
  height: 4.5em;
  width: 6em;
  transform: translateY(-1%);
}

.box.show {
  top: 0;
  display: block;
  margin-left: 3em;
  z-index: 10000;
  border: none;
  position: absolute;
  height: 3em;
}

#box-left.show {
  position: absolute;
  right: 4.5em;
}

.box h3 {
  background-color: var(--yellow);
  font-size: 0.875em;
  width: max-content;
  position: absolute;
}

.box h4 {
  margin-top: 1em;
  margin-top: 1.5em;
}

.box a {
  color: var(--black);
  text-decoration: underline;
  font-size: 0.625em;
  position: absolute;
  left: 0;
  bottom: 0;
}

.box-click button{
  background-color: var(--white);
  border: none;
}
```
#### Client side javascript
Ook hebben we een klein stukje javascript om de boxjes bij delers open te klappen met informatie. Dit gaat met click en hierna word er een class getoggled wie we vervolgens styling meegeven.

``` js
const boxes = document.querySelectorAll(".box-click");

boxes.forEach((box) => {
  box.addEventListener("click", function () {
    const boxElement = box.querySelector(".box");
    boxElement.classList.toggle("show");
  });
});
```

</details>

***

## Het formulier
Bij de formulier pagina kan de gebruiker een wens aanmaken. De gebruiker maakt een wens aan voor veranderingen in strandeiland. De wensen worden naar de database verstuurt met post en die worden weer getoond in de overzicht pagina. 
Als je meer over de gebruikerspagina wil lezen kun je in de [productbiografie](https://github.com/laibaaac/meesterproef-2223) kijken.

![5dc2a675-4415-4bd9-adf5-a41567a9fdae](https://github.com/RainbowJM/strandeiland/assets/94360732/314a65f4-4f1f-42b3-a61d-482d599753d3)

<img width="1300" alt="Schermafbeelding 2023-06-28 om 15 17 47" src="https://github.com/RainbowJM/strandeiland/assets/94360732/a1b6dfe5-5358-482c-a2a6-27a6270c1096">

Hier is een link van het Figma bestand om het proces van de [formulier pagina](https://www.figma.com/file/Cgge9oYL0CnzDvwFD4tWuB/Minor-Web-en-Development-Meesterproef?type=design&node-id=1-329&mode=design&t=5Lk4YwvQcW79ve3S-0
) te bekijken

### Features
- [x] Wanneer de gebruiker per ongeluk zijn pagina ververst, hoeft hij d.m.v. de localstorage niet alles weer in te vullen, maar alles blijft staan
- [x] De Gebruiker kan een wens aanmaken voor veranderingen in strandeiland
- [x] De Gebruiker ziet meteen door middel van validatie of ze de content goed hebben ingevuld
- [x] De gebruiker kan vooraf al thema's kiezen (om de filter beter te kunnen toepassen)
- [x] De gebruiker kan een afbeelding uploaden vanuit een link en het ook terug zien
- [x] De gebruiker kan een afbeelding uploaden door een bestand te selecteren

### Code

<details>
<summary>Voeg toe (database post)</summary>
<br>
De data van het formulier wordt natuurlijk gepost naar de database en die vindt plaats in de router.js. 
Hier worden de thema's naar de suggestions gepost, de title, description, image link en thema's worden doorgestuurd. Het bestand zelf. nog niet. Hiervoor werd Multer aangeraden, maar ik had jammer genoeg geen tijd om het te kunnen implementeren. 

Hieronder is de code voor het versturen van data vanuit het formulier naar de database te zien 

```javascript

router.post("/form", async (req, res) => {
  {
    const { data, error } = await supabase
      .from("suggestion")
      .insert([
        {
          title: req.body.title,
          description: req.body.description,
          image: req.body.imageLink,
        },
      ])
      .select();

    const insertId = data.length > 0 ? data[0].id : null;
    if (error || !insertId) {
      throw error;
    }

    const themes = Array.isArray(req.body.theme)
      ? req.body.theme
      : [req.body.theme];

      const {data: residentData, error: residentError} = await supabase
      .from("resident")
      .select()
    if (residentError) {
      console.error("Error:", residentError);
    } else {
      let random = Math.floor(Math.random() * residentData.length);
      for (const resident of residentData) {
        if (random === resident.id) {
          const { error: residentSuggestionError } = await supabase
            .from("resident_suggestion")
            .insert([
              {
                resident_id: random,
                suggestion_id: insertId,
              },
            ]);
          if (residentSuggestionError) {
            console.error("Error:", residentSuggestionError);
          }
        }
      }
    }

    const themeInsertPromises = themes.map(async (theme) => {
      const { data: themeData, error: themeError } = await supabase
        .from("theme")
        .select("id")
        .eq("id", theme)
        .single();
      if (themeError) {
        throw themeError;
      }

      const { error: suggestionThemeError } = await supabase
        .from("suggestion_theme")
        .insert([
          {
            suggestionId: insertId,
            themeId: themeData.id,
          },
        ]);
      if (suggestionThemeError) {
        console.error("Error:", themeError || suggestionThemeError);
      }
    });

    await Promise.all(themeInsertPromises);
    res.render("sent", { title: "sent" });
  }
  });
```
</details>

<details>
<summary>Fetch</summary>
<br>
We fetchen de thema's vanuit de api, dat is hier te zien in de javascript en via ejs (templete engine) halen we het makkelijk weer terug in de html. 

```javascript
router.get("/form", async (req, res) => {
  const { data: themeData, error: themeError } = await supabase
    .from("theme")
    .select();
  res.render("form", {
    title: "Formulier",
    themes: themeData,
  });
});
```

```html
     <fieldset class="dropdown">
                    <div class="selected-option" id="selectedOption" tabindex="0">Selecteer de passende thema's
                    </div>
                    <p class="valid">Kies maximaal uit 4 thema's</p>
                    <div class="dropdown-container" id="themeDropdownMenu">
                        <ul class="dropdown-menu">
                            <% themes.forEach(theme =>{ %>
                            <li>
                                <label>
                                    <input type="checkbox" value="<%= theme.id %>" name="theme">
                                    <span>
                                        <%= theme.label %>
                                    </span>

                                </label>
                            </li>
                            <% }); %>
                        </ul>
                    </div>
                </fieldset>
```

</details>

<details>
<summary>Localstorage</summary>
<br>
De data opslaan in de localstorage is ook een feature die is geïmplementeerd. Tijdens het invullen van het formulier, als de gebruiker per ongeluk op refresh klikt, dan kan alles weg zijn. Hier hebben we aan gedacht en wordt de data opgeslagen in de localstorage. 
Dit keer neemt de code plaats in script.js. 

```javascript

if (localStorage.getItem(localStorageKey)) {
  const savedFormData = JSON.parse(localStorage.getItem(localStorageKey));

  if (titleInput) {
    titleInput.value = savedFormData.title;
  }
  if (descriptionTextarea) {
    descriptionTextarea.value = savedFormData.description;
  }
  if (themeCheckboxes) {
    themeCheckboxes.forEach((checkbox) => {
      checkbox.checked = savedFormData.themes.includes(checkbox.value);
    });
  }
  if (imageLinkInput) {
    imageLinkInput.value = savedFormData.imageLink;
    imagePreview.innerHTML = `<img src="${savedFormData.imageLink}" alt="">`;
  }
  if (fileInput) {
    selectedFileName.textContent = savedFormData.file
      ? savedFormData.file.name
      : "Geen bestand geselecteerd";
    customImagePreview.innerHTML = savedFormData.file
      ? `<img src="${URL.createObjectURL(
          savedFormData.file
        )}" alt="Selected Image">`
      : "";
  }
}

function saveFormData() {
  const formData = {
    title: titleInput.value,
    description: descriptionTextarea.value,
    themes: [],
    imageLink: imageLinkInput.value,
    file: fileInput.files[0],
  };

  if (themeCheckboxes) {
    themeCheckboxes.forEach((checkbox) => {
      if (checkbox.checked) {
        formData.themes.push(checkbox.value);
      }
    });
  }
  localStorage.setItem(localStorageKey, JSON.stringify(formData));
}
```
</details>



***

## Gebruikerspagina
Elke wens heeft een of meerdere trekkers, delers en helpers. Elk van deze gebruiker heeft hun eigen pagina, waar je de informatie van de gebruikers terug ziet.
Je krijg de foto van de gebruikers zien en hun biografie.
Verder zie je ook de wensen die de gebruiker heeft gemaakt en hun reacties bij andere wensen.
Als je meer over de gebruikerspagina wilt lezen kun je in de [productbiografie](https://github.com/RainbowJM/meesterproef-2223) kijken.

<img width="731" alt="Screenshot 2023-06-28 at 23 16 04" src="https://github.com/RainbowJM/strandeiland/assets/59873140/1df7328e-c398-4be6-987d-c1984493fa8c">

Hier is een link van het Figma bestand om het proces van de [gebruikerspagina](https://www.figma.com/file/Cgge9oYL0CnzDvwFD4tWuB/Minor-Web-en-Development-Meesterproef?type=design&node-id=1-331&mode=design&t=rJ5xft8Qu1jUvHFA-0) te bekijken.

### Features
- [x] Gebruikers kunnen gebruikers biografie lezen
- [x] Gebruikers kunnen zien welke wensen de gebruiker heeft gemaakt
- [x] Gebruikers kunnen de reacties van een gebruiker bij een wens zien

### Code
Hier vind je de toelichting van de code van gebruikerspage. 
De volledige code gebruikerspage vind je in [user.ejs](https://github.com/RainbowJM/strandeiland/blob/main/views/user.ejs), [user.css](https://github.com/RainbowJM/strandeiland/blob/main/public/css/user.css) en [route.js](https://github.com/RainbowJM/strandeiland/blob/main/routes/route.js).

<details>
<summary> <h3>Biografie<h3></summary>
<br>

<img width="693" alt="Screenshot 2023-06-29 at 22 09 31" src="https://github.com/RainbowJM/strandeiland/assets/59873140/f84b530e-9597-4f15-a5dd-6b21ae9c87cf">
Hier wordt de biografie per user getoond. Dit zijn allemaal data die uit de database komen.

### HTML van biografie
```html
  <section class="bio">
            <article>
                <div class="head">
                    <div class="image">
                        <img src="<%= user.image%>" alt="avatar" class="user-avatar" width="100">
                    </div>
                    <div class="head-name">
                        <h1 id="user-name">
                            <%= user.first_name %>
                            <%= user.last_name %>
                        </h1>
                        <p>
                            <%= user.bio %>
                        </p>
                    </div>
                </div>
                <h2>Biografie</h2>
                <p>Is lid geworden op <%= time %>
            </p>
                <p>
                    <%= user.description %>
                </p>
            </article>
        </section>
```


### CSS 
```css
.bio {
  flex-direction: column;
  width: 100%;
  margin-bottom: 1.5em;
}

.bio img {
  width: 100%;
  contain: content;
  background-position: center;
}

div.head {
  display: flex;
  margin-bottom: 1em;
}

div.head-name {
  display: flex;
  flex-direction: column;
  margin-left: 0.5em;
  margin-top: 0.9em;
}

div.image {
  height: 8em;
  width: 8em;
}

img.user-avatar {
  border-radius: 50%;
  margin-right: 0.5em;
  object-fit: cover;
  aspect-ratio: 1;
  overflow: hidden;
  object-position: center;
}

h1#user-name {
  background-color: var(--yellow);
  font-size: 1.5em;
}

.bio p:nth-of-type(2) {
  margin: 0 0 0.5em 0;
}

.bio p:nth-of-type(1) {
  color: gray;
  font-size: 0.75em;
}

.bio article {
  background-color: var(--white);
  padding: 4em 2em;
  border-radius:var(--border-radius-large);
}

.bio article h2 {
  color: var(--white);
  background-color: var(--blue);
  padding: 0.5em;
  font-size: 1.2em;
  text-align: center;
  display: flex;
  width: fit-content;
}
```
</details> 


<details>
<summary> <h3>Wensen gemaakt door een gebruiker<h3></summary>
<br>

<img width="658" alt="Screenshot 2023-06-29 at 22 14 38" src="https://github.com/RainbowJM/strandeiland/assets/59873140/f9cbcbe6-4a94-4b06-a937-e80104a7779b">

Aan de rechterkant boven in, vind je het onderdeel van alle wensen die gemaakt werden door het gebruiker. Deze worden hier weergegeven met de naam van de wens en de labels. Verder zie je ook de trekkers, delers en helpers als icoontjes.

### HTML
```html
<div id="suggestion">
                <h2>Wensen van <%= user.first_name %></h2>
                <h3>Totale wensen: <%= amount %></h3>
                <ul class="suggestion-items" tabindex="0">
                    <% suggestions.forEach(suggestion=> { %>
                    <%- include('./partials/article.ejs', {suggestion: suggestion})%>
                    <% }) %>
                </ul>
            </div>
```

### CSS
```css
#suggestion > h3 {
  font-size: 1em;
  margin-top: 3.1em;
  color: var(--black);
  font-weight: lighter;
}

#suggestion > div h2 {
  font-weight: lighter;
}

#suggestion ul {
  margin-top: 0.5em;
}

#suggestion ul li {
  padding: 0.5em;
}

#suggestion ul li div h4 {
  text-transform: capitalize;
  font-size: 0.8em;
  padding: 0.5em;
  border-radius: 0.5em;
  width: fit-content;
  background-color: var(--light-grey);
  margin-right: 1em;
}

.suggestion-items img[alt="suggestion-items"] {
  width: 4.5em;
  height: 4.5em;
  background-color: var(--yellow);
}
#suggestion .suggestion-items li div .suggestion-label {
  display: flex;
  flex-wrap: wrap;
  gap: 0.2em;
}

.statistics {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  margin-top: 1.25em;
  place-items: center;
}
.statistics li:nth-of-type(1) img {
  width: 2em;
  height: 2em;
}

.statistics img {
  width: 32%;
  border-radius: 0;
}

.statistics span {
  font-weight: bold;
  margin-right: 0.2em;
}
 img[alt="ambassador"] {
  width: 2em;
  height: 2em;
}
```
</details> 

<details>
<summary> <h3>Geplaatste reacties<h3></summary>
<br>

<img width="636" alt="Screenshot 2023-06-29 at 22 24 08" src="https://github.com/RainbowJM/strandeiland/assets/59873140/3405db64-2195-4853-bc49-7db604a7619a">

Hier zie je per gebruiker bij welke wens en wanneer ze een reactie hebben geplaatst.
Dit is een soort van validatie om een overzicht te houden van al je reacties.

### HTML
```html
<div id="reactions">
                <h2>Geplaatste reacties</h2>
                <h3>Totale reacties: 2</h3>
                <ul>
                    <li tabindex="0">
                        <div>
                            <h3>Middelbare school</h2>
                                <p>Onderwijs</p>
                                <p>Ben het ermee eens, ik heb me aangegeven als deler</p>
                                <p>Geplaatst op 5 juni 2023 om 18:23</p>
                        </div>
                    </li>
                    <li tabindex="0">
                        <div>
                            <h3>Openbare vervoer</h2>
                                <p>Verkeer</p>
                                <p> Misschien moeten we niet alleen aan trams denken, maar ook bussen en ook metro</p>
                                <p>op 5 juni 2023 om 18:23</p>
                        </div>
                    </li>
                </ul>
            </div>
```

### CSS
```css
#reactions > h3 {
  font-size: 0.9em;
  margin-top: 4em;
  color: var(--black);
  font-weight: lighter;
}

#reactions img {
  width: 4em;
  height: 4em;
}

#reactions ul {
  margin-top: 1em;
  display: flex;
  flex-direction: column;
  display: grid;
  grid-template-columns: 1fr;
}

#reactions ul li {
  display: flex;
  padding: 1em;
  border-radius: var(--border-radius-medium);
}

#reactions ul li div h3 {
  font-weight: bold;
}

#reactions ul li div p:nth-of-type(1) {
  font-size: 0.8em;
  padding: 0.5em;
  border-radius: var(--border-radius-small);
  width: fit-content;
  background-color: var(--light-grey);
}

#helpers ul li div h3 {
  font-weight: bold;
}

#reactions ul li div p:nth-of-type(2) {
  font-size: var(--font);
  margin: 0.5em 0;
  width: 100%;
  word-wrap: break-word;
}
```
</details>

<details>
<summary> <h3>Fetchen van data<h3></summary>
<br>

Deze hele pagina is een pagina die data uit een database haalt via een API.
Via de server file wordt dat gefetch en op basis van een Id gecheckt of de data klopt met de id die wordt gegeven.
Als dit allemaal klopt wordt de data dan verstuurt naar de client-side en in de html/ejs gezet.

De data wordt op gehaald door gebruik te maken van de functies die `Supabase` biedt.
In de url heb je de request parameter die dan wordt gecheckt, of het equal is aan de data die binnen komt.
Als het equal is wordt die data dan gezet in een variable en hiermee ga je aan de slag.

Verder wordt de data van datum ook formaat naar Nederlandse formaat van vertonen van datum en tijd.
Er wordt per suggestion die hoor bij die persoon, gekeken wat zijn de label die bij die wens hoort. 
Aan het eind wordt dit allemaal gestuurd naar de ejs.

### JS
```js
router.get("/user/:first_name", async (req, res) => {
  const firstName = req.params.first_name;
  const { data: userData, error: userError } = await supabase
    .from("resident")
    .select()
    .eq("first_name", firstName)
    .single();

  let defaultTime = userData.created_at;
  let date = new Date(defaultTime).toLocaleDateString("nl-NL", {
    day: "numeric",
    month: "long",
    year: "numeric",
    hour: "2-digit",
    minute: "2-digit",
  });

  const { data: residentSuggestionData, residentSuggestionError } =
    await supabase.from("resident_suggestion").select();

  const { data: suggestionData, suggestionError } = await supabase
    .from("suggestion")
    .select();

  let int = 0;
  let listSuggestions = [];
  let theme = [];
  for (const suggestion of suggestionData) {
    for (const residentSuggestion of residentSuggestionData) {
      if (suggestion.id === residentSuggestion.suggestion_id) {
        if (userData.id === residentSuggestion.resident_id) {
          int++;
          listSuggestions.push(suggestion);
        }
      }
    }
  }

  const { data: themeData, themeError } = await supabase.from("theme").select();

  const { data: suggestionThemeData, suggestionThemeError } = await supabase
    .from("suggestion_theme")
    .select();

  for (const suggestion of listSuggestions) {
    let relatedThemes = [];
    for (const ts of suggestionThemeData) {
      if (ts.suggestionId === suggestion.id) {
        relatedThemes.push(ts);
      }
    }
    label = []
    for (const relatedTheme of relatedThemes) {
      for (const theme of themeData) {
        if (relatedTheme.themeId === theme.id) {
          label.push(theme.label);
        }
      }
    }
    suggestion.theme = label;
  }
  if (
    userError ||
    residentSuggestionError ||
    suggestionError ||
    themeError ||
    suggestionThemeError
  ) {
    console.error(
      "Error:",
      userError ||
        residentSuggestionError ||
        suggestionError ||
        themeError ||
        suggestionThemeError
    );
  } else {
    res.render("user", {
      title: "Gebruiker",
      user: userData,
      time: date,
      amount: int,
      suggestions: listSuggestions,
    });
  }
});

```
</details>

