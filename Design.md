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

### Code
<details>
<summary>Laatst gemaakte wensen</summary>
<br>

## Laatst gemaakte wensen met de data daarbij
![Laatst gemaakte wens](images/laatst-gemaakte-wensen.png)

In een van ons gesprek met de opdrachtgever heeft hij aangegeven dat hij wil niet de populaire wensen zien want dan blijven ze populair.En andere wensen hebben geen kans om naar voren te komen.  Dus wij dachten om in plaats daarvan de laatst gemaakte wensen te laten zien. Dan hebben nieuwe wensen ook een kans om naar voren te komen.
Hoe zie je dat de wensen nieuw zijn? Dat zie je aan de datum. De datum wordt ook opgeslagen in de database. Dus ik haal de datum op vanuit de database en ik sorteer de wensen op datum. De laatst gemaakte wensen komen dan bovenaan te staan. 

```js
// De laatst gemaakte wensen
  const { data: latestSuggestionsData, latestSuggestionsError } = await supabase
    .from("suggestion")
    .select()
    .order("created_at", { ascending: false })
    .limit(3);
```
Ik heb een kopie gemaakt van de wensen thumbnails html en in een nieuwe bestand geplaatst. 
Zodat ik de rest van de wensen niet verpest. Daarna in de server heb ik een nieuwe variabele gemaakt om data van de `suggestion` op te halen. Ik selecteer alles en ik sorteer de wensen op datum `.created_at` van nieuw naar oud. En ik gebruik de `.limit(3)` methode om de alleen drie laatst gemaakte wensen te laten zien. En als laatste stuur ik de data mee naar de template engine ejs om het te renderen op de pagina.

```js
  res.render("index", {
      title: "Wensen",
      themes: themeData,
      suggestions: suggestionsData,
      totalSuggestions: count,
      latestSuggestions: latestSuggestionsData,
    });

```
Hier loop ik door de array in en stuurt een object naar de `latest-thumbnail.ejs`partial bestand.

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



idk

</details>

<details>
<summary>Voeg toe</summary>
<br>

idk

</details>

***

## Wens detailpagina
Gebruikers kunnen ook wensen bekijken op de detail pagina. Hier kom je op via de overzichtpagina. Op deze pagina worden de gebruikers en hun rollen weergegeven. Dus je hebt trekkers, helpers en delers en al deze leden hiervan zijn te vinden op deze pagina. Ook kun je op hun account klikken en zo ga je naar hun profiel (de gebruikerspagina). Ook kun je op deze pagina meer lezen over de wens, je ziet de thema's en het tijdstip dat de wens is geplaatst. Daarnaast is zijn er realtime berichten beschikbaar. Hier kan je berichten sturen naar andere leden en reageren op elkaar. Als je meer over de detailpagina wil lezen kun je in deze [productbiografie](https://github.com/Hilal-Tapan/meesterproef-2223) bekijken!

![image](https://github.com/Hilal-Tapan/meesterproef-2223/blob/main/docs/img/detailpage.png)

Hier is een link van het Figma bestand om het proces van de [detailpagina](https://www.figma.com/file/Cgge9oYL0CnzDvwFD4tWuB/Minor-Web-en-Development-Meesterproef?type=design&node-id=1-328&mode=design&t=zWdY59zNF4Ka8VDM-0) te zien!

### Features
- [x] Gebruikers kunnen meer informatie lezen over de wens
- [x] Gebruikers kunnen trekkers, helpers en delers zien
- [x] Gebruikers kunnen realtime berichten sturen naar elkaar
- [x] Gebruikers kunnen het aantal reacties per wens zien 
- [x] Gebruikers kunnen de thema's per wens zien

### Code
<details>
<summary>Fetch</summary>
<br>

idk

</details>

<details>
<summary>Voeg toe</summary>
<br>

idk

</details>

***

## Het formulier
Bij de formulier pagina, kan de gebruiker terecht komen om een wens aan te maken. De gebruiker maakt een wens aan voor veranderingen in strandeiland. De wensen worden naar de database verstuurt en die worden weer vertoond in de overzicht pagina. 
Als je meer over de gebruikerspagina wil lezen kun je in de [productbiografie](https://github.com/laibaaac/meesterproef-2223) kijken.


<img width="1300" alt="Schermafbeelding 2023-06-28 om 15 17 47" src="hhttps://github.com/RainbowJM/strandeiland/assets/94360732/7af58be7-91bd-4b42-8b6e-fc969432801d">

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
<summary>Fetch</summary>
<br>

idk

</details>

<details>
<summary>Voeg toe</summary>
<br>

idk

</details>

***

## Gebruikerspagina
Elke wens heeft 1 of meerdere trekkers, delers en helpers. Elk van deze gebruiker heeft hun eigen pagina, waar je de informatie van de gebruikers terug zien.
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
<details>
<summary>Fetch</summary>
<br>

idk

</details>

<details>
<summary>Voeg toe</summary>
<br>

idk

</details>