### Code van de overzichtspagina
Hier gaan we de code van de overzichtspagina toelichten. De volledige code voor de overzichtspagina kun je in de [suggestions.css](https://github.com/RainbowJM/strandeiland/blob/main/public/css/suggestions.css) en [index.ejs](https://github.com/RainbowJM/strandeiland/blob/main/views/index.ejs) bestand vinden.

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

 Aan de rechterkant van dit component is er een vakje met daarin een subtitel en een vraag die stelt:'Wil je bijdragen aan een duurzame, groen en sociaal Strandeiland?' De bedoeling hiermee was de gebruikers aanmoedigen om een wens te gaan maken en hun bijdrage geven voor de ontwikkeling van Strandeiland.
Wanneer de gebruiker naar de `maak zelf een wens ` knop klikt, worden ze doorgestuurd naar een pagina waar je de wens kan maken.

</details> 


<details>
<summary> <h3>De wensen<h3></summary>
<br>

![Wensen](https://github.com/K3A101/meesterproef-2223/raw/main/images/thumbnails-dezelfde-height.png)
Op de wensen overzichtspagina kan de gebruiker verschillende wensen van anderen bekijken en lezen. Ze kunnen al een beeld krijgen waarover de wens gaat, want elke wens hebben een foto, een titel, de bijbehorende thema's en een preview van de wens beschrijving. Onderaan kan de gebruiker het aantal trekkers, helpers en delers zien die op de wens hebben gereageerd. Voor de lay-out hebben we CSS-grid gebruikt om de wensen in vier kolommen te verdelen. Met de grid is het handiger omdat je kan de ruimte benutten en zoveel mogelijk wensen laten zien. 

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
Dit is het structuur van de HTML pagina voor de wensen. Wij hebben vanuit de server de content vanuit de database opgehaald en op de pagina weergeeft. 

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

Tijdens de feedbacksessies, is naar voren gekomen om te vermijden om populaire wensen te zien. De kans wordt groot dat populaire wensen populairder worden en de nieuwe wensen blijven in de achtergrond. Wij dachten aan een oplossing om dit te vermijden. Onze oplossing was om aan de bovenkant van de overzichtspagina de drie recente gemaakte wensen te laten zien. Dan is het ook mogelijke om nieuwe en minder populaire wensen te bekijken. Hoe wordt bepaald dat een wens recent gemaakt is kan u bij de gepubliceerde datum en tijd zien. Voor meer duidelijkheid voor dit hebben we een stukje code toegevoegd waar we gaan uitleggen hoe het allemaal in elkaar zit Hieronder hebben we een stukje code gezet waar we kort gaan toelichten hoe dit functionaliteit in elkaar zit. 

```js
// De laatst gemaakte wensen
  const { data: latestSuggestionsData, latestSuggestionsError } = await supabase
    .from("suggestion")
    .select()
    .order("created_at", { ascending: false })
    .limit(3);
```
Met dit functie hierboven hebben we gemaakt in [route.js](https://github.com/RainbowJM/strandeiland/blob/main/routes/route.js). De code is geschreven met Express.js en JavaScript. Eerst worden de opgeslagen wensen vanuit de database gehaald met `.from("suggestion")` en in de `latestSuggestionData` variabel opgeslagen. Om de wensen te sorteren van nieuw naar oud wordt de `.order()` methode gebruikt. Dan wordt alle wensen geselecteerd en gesorteerd op datum met de parameter `created_at`. Om ervoor te zorgen dat er drie recente wensen per keer kan zien, hebben we de functie 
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

De laatste functionaliteit op de wensen overzichtspagina is de filter. De filter is momenteel niet werkend maar wij hebben wel idee bedacht hoe die zou moeten werken. Wanneer de gebruikers de wensen filteren kunnen ze op basis van thema's doen. Dus de gebruiker moet dan op de filter dropdown menu klikken en er komt een vakje met de thema's tevoorschijn. Dan kunnen de gebruiker meerder thema's kiezen en de pagina verandert naar de wensen die deze thema's hebben. Ook kunnen de gebruikers dan hun keuzes wissen en weer een andere thema kiezen of verandert de pagina terug met alle wensen.  Qua code is het momenteel alleen mogelijk om de dropdownmnu te openen en thema's selecteren. Hieronder staat de code die ik heb gebruikt voor de code. 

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
