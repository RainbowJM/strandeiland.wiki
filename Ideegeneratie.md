# Ideegeneratie

## Opdracht
Wij gaan een HTML, CSS en JavaScript prototype maken waar toekomstige bewoners van strandeiland een voorstel kunnen sturen. Op die voorstellen kunnen zij ook reageren. Tijdens de briefing had de opdrachtgever deze wens functionaliteit al toegepast bij zijn community platform Hallo IJburg. De opdrachtgever heeft hetzelfde platform voor de nieuwe wijk Strandeiland opgezet. Het is aan ons de taak om ook een voorstel functionaliteit te implementeren voor het community platform.
 
We hebben al een beeld gekregen hoe deze opdracht eruit gaat zien. We kunnen het idee van Hallo IJburg implementeren en onze eigen ideeën toevoegen. Na de debriefing zijn we aan de slag gegaan met het idee-generatie fase. In deze fase hebben we verschillende ontwerpmethodes gebruikt om nieuwe ideeën te genereren. Een van de methodes die we hebben gebruikt is de Moscow methode om prioriteiten te stellen en een andere methode die we hebben gebruikt is een brainstorm sessie met extra functionaliteiten voor ons prototype.
 
## Eisenlijst
![requirements](https://github.com/RainbowJM/strandeiland/assets/90068272/1735f40f-f1f8-4440-b1fc-8ea38ac3d848)

Dit zijn onze eisen aan wat het product zal moeten voldoen. Omdat de eisen te veel zijn hebben we de Moscow methode gebruikt om te bepalen welke eisen belangrijker zijn om te implementeren. 

### Samenvatting
Ons prototype wordt gebaseerd op de huisstijl van Hallo Strandeiland gemaakt door gemeente Amsterdam. Gebruikers kunnen de wens/voorstel pagina benaderen door op de link te klikken bij het navigatiemenu. Verder word de overzichtspagina geladen met de top drie meest recente wensen en daaronder alle resterende wensen. Gebruikers kunnen de wensen filteren op bepaalde thema's en sorteren op oudheid, populariteit etc. Als je meer informatie wil weten kunnen je op de wens klikken en kom je bij de detailpagina terecht. In de detailpagina's kunnen gebruikers reageren en een rol kiezen. De rollen die ze kunnen kiezen zijn: 
- trekkers
- helpers
- delers

Ze kunnen zien hoeveel mensen de wens ondersteunen en kunnen ervoor kiezen om zelf ook mee te helpen. Verder word een reactie functionaliteit opgesteld waar bewoners realtime reactie kunnen plaatsen op een wens. 


## Brainstom sessie
![brainstorming](https://github.com/RainbowJM/strandeiland/assets/90068272/ef212918-becc-4520-9a14-97c778d7043a)
In de brainstormsessie hebben we samen gedacht aan nieuwe functionaliteiten die we kunnen toevoegen en hoe we dit project gaat aanpakken.  

### Nieuwe functionaliteiten
- Realtime reacties kunnen sturen
- Applicatie installeerbaar maken
- Overzichtspagina van alle wensen
- Een gebruikerspagina met daarop de wensen die de gebruikers hebben gemaakt en de reacties die ze hebben gestuurd
- Detailpagina van een wens
- Een overzicht van de recent gemaakte wensen in de overzichtspagina
- Filteren op basis van thema's,
- Gebruikers kunnen sorteren op oudheid, meeste delers, meeste trekkers en meeste helpers.
- Formulier pagina waar gebruikers een wens kan indienen. 
- Gegevens worden automatisch opgeslagen terwijl de  gebruiker de wens aan het maken is
- Vernieuwd design


### Vakken 
- Progressive Web App, om de applicatie installeerbaar en offline beschikbaar te maken
- Web App from scratch: Data uit de API (database) halen, code in modules schrijven
- HCD: Wekelijkst testen met de klant en ithereren
- Css to the rescue: Animaties, nieuwe dev tools, clean css
- Real time web: de chat/berichten functie die we willen toevoegen op elke detailpage 
- Bowser Tech: localstorage op het form en testen op verschillende devices en browsers

### API
Voor onze API gaan we een database gebruikers om de dynamische content te bewaren. Wanneer de gebruiker een nieuwe wens publiceert, wordt die ook opgeslagen in de database.