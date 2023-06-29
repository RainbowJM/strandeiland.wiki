
## Wens detailpagina
Gebruikers kunnen ook wensen bekijken op de detail pagina. Hier kom je op via de overzichtpagina. Op deze pagina worden de gebruikers en hun rollen weergegeven. Dus je hebt trekkers, helpers en delers en al deze leden hiervan zijn te vinden op deze pagina. Ook kun je op hun account klikken en zo ga je naar hun profiel (de gebruikerspagina). Ook kun je op deze pagina meer lezen over de wens, je ziet de thema's en het tijdstip dat de wens is geplaatst. Daarnaast is zijn er realtime berichten beschikbaar. Hier kan je berichten sturen naar andere leden en reageren op elkaar. Als je meer over de detailpagina wil lezen kun je in deze [productbiografie](https://github.com/Hilal-Tapan/meesterproef-2223) bekijken!

![image]()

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
Op de detailpagina van de wensen kan de gebruiker de wens uitgebreid bekijken. De wens heeft een foto, een titel en de bijbehorende thema's. 

### Data vanuit de database ophalen voor de wensen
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

#### Html structuur voor detailpage fetch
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


</details>

***
<details>
<summary>Trekkers, helpers en delers</summary>
<br>

idk

</details>