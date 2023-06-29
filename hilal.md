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