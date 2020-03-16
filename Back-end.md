# Week 1

## Command lines
- Git status
- Git add . 
Of
- Git add naam iets
- Git status ( om te checken of het ready is )
- Git commit  -m “ message”

- Git push

- Ls (om te kijken wat in het mapje zit )
- Cd ( switchen van map)
- Cd ../ (om terug te gaan)
- Mkdir naamMapje (om een nieuwe map te maken)
- Ls 
- Cd naamMapje/
- Touch index.html (nu staat er een index.html in het mapje)

## Aantekeningen les
- **NODE** zorgt ervoor dat je Javascript kan gebruiken zonder browser. De reden om met NODE te werken is dat het dezelfde taal is als Javascript.
- NODE.js is open source. (server-side scripting)
- Er is geen DOM in NODE.js, dus document.by.query selector werkt alleen in de browser.
### Node principes:
- Callback
- Events (Disconnect, Onmessage, Onconnect)
- Modules (HTML niet meerdere Javascript bestanden, bij NODE.js kan dit wel)
## Package
**NPM** is een package manager voor Javascript en is altijd open source. "NPM install express"
Om een package.json aan te maken, gebruik je de terminal "NPM init".
**Package.json** hiermee ga je dating applicatie maken. In je **dependencies** zie je al je geïnstalleerde pakketjes en welke versie er is geïnstalleerd. 

**npm camelcase** is de eerste package die ik heb geïnstalleerd. NPM install camelcase. In mijn server.js bestand schrijf ik: const camelCase = require('camelcase');
Dit paketje zorgt ervoor wanneer je foo-bar schrijft, het automatisch fooBar wordt. 

**Express NPM package** maakt het makkelijker om je server te schrijven. 
Server serveert jouw bestanden bv. HTML. Server stuurt wat terug: Response. 
**Client = Request**
**Server= Response**
Localhost: Alleen op jouw computer, zowel clientside als server.
## Serve
Om bepaalde **static pagina's** zoals index.html weer te geven, moet er een juiste route worden aangegeven. 
Doorvoor gebruik je de volgende functie:
 
app.get('/', function (req, res) {

  res.send('Hello World!')

})

Door nu in je browser te gaan naar **localhost:3000** (const port = 3000;), komt er te staan: 'Hello World!'. 
Maar nu wil je dat de html pagina wordt geladen. Dus veranderd je **res.send** naar **res.sendfile** en vervolgens het pad naar je static pagina. 

app.get('/index', (req, res) => res.sendfile(path.join(__dirname + '/static/index.html')))

Om dit voor elkaar te krijgen heb ik de volgende source gebruikt: https://expressjs.com/en/starter/basic-routing.html

# Week 2
## Templating
Het doel van templating is HTML opslaan buiten Javascript. ![Templating](https://github.com/NinaPajonk/Dating_app_Feature/blob/master/Doc/Images/IMG_0087.jpg)
Ik heb gekeken naar **EJS** en ** handlebars.** Uiteindelijk gekozen om EJS te installeren omdat deze het meest lijkt om HTML.  Hiervoor heb ik de map View aangemaakt. En het bestand detail.ejs aangemaakt. Om iets te renderen in HTML gebruik je **<%=** data.persoon **&>**, om iets niet te renderen in HTML gebruik je **<% %>**, dit kan je gebruiken voor bijvoorbeeld een loop. 
Om de route naar dit EJS te renderen gebruik je:

  app.get('/', (req, res) => res.render('detail.ejs', { data }));
Om dit werkend te maken, heb ik een object aangemaakt die const = data heet. 

De source die ik hiervoor heb gebruikt: https://expressjs.com/en/guide/using-template-engines.html

# Week 3
## .gitignore
Vertelt Git welke bestanden genegeerd kunnen worden. Dit kunnen bijvoorbeeld wachtwoorden zijn etc. 
Hierin komt te staan: 
* DS_store
* DS.store
* /node_modules

## Nodemon 
Door ** Nodemon** te installeren, hoef je niet meer handmatig de server opnieuw te starten en gaat het automatisch.
Deze installeer je niet in de dependencies maar de ** "devDependencies"**.
NPM i nodemon --dev 
--dev noem je een **flex**, opties die je meegeeft aan de commando. 

Om dit te laten werken moet je in de package.json nog je "script" aanpassen. 
{ "dev" : "nodemon server.js" }
Nu kan je in de terminal : nam run dev.

## Input
**Bodyparser**

**Multer** is een package die je kan installeren via NPM. Multer is een node.js-middleware die handig te gebruiken is bij het uploaden van bestanden. Na installatie neem je hem op in je server door te een const aan te maken met: const multer  = require('multer').

# Week 4
## Connect
Je hebt **SQL** en **NoSQL**. De grootste verschillen hier tussen zijn dat bij SQL je werkt met tabellen en hierin relatie gaan aangeven. Elke row heeft een ID. Bij NoSQL zijn er geen tabellen en non-relation. Het is een json achtige structuur en ze kunnen goed omgaan met Big data.
MongoDB valt onder NoSQL. Het is een opensource en zelfde taal als Javascript. 
Wanneer je NPM install mongodb hebt gedaan in het belangrijk om een **dotfile** te maken. Dit is een privé mapje. (.env) en moet in jet git ignore.

**MongoDB Compass** is een visuele interface voor je Database. 

## Session
NPM install express-session
(tijdelijke opslag)
Door dit te installeren kan je de gebruikers ervaring verbeteren, door bijvoorbeeld ingelogd te blijven of dat je filter settings hetzelfde blijven wanneer je de pagina refreshed. 

Bij mijn feature liken/ matchen:
Dat je likes/matches blijven staan, en niet bij het refreshen van de pagina automatisch weer weg gaan. Maar ook dat je bijvoorbeeld kan zien wie je laatste match is. Dat deze persoon boven aan blijft staan. 

source: https://flaviocopes.com/express-sessions/

# Week 5



