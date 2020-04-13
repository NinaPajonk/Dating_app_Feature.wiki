# Week 1

## Article 1
### JavaScript and the Browser- chapter 13 
- Zonder web browsers, zou er geen JavaScript zijn. 
- Een netwerk protocol beschrijft een communicatiestijl via een netwerk. Het **Hyper Text Transfer Protocol (HTTP)** zorgt voor het ophalen van benoemde bronnen (stukjes informatie zoals webpagina's of afbeeldingen). 
- The **Transmission Control Protocol** zorgt ervoor dat alle devices die verbonden zijn met het internet met elkaar communiceren via ports. 
- The **World Wide Web (WWW)**, is een set van protocols en formats dat ons toe staat om webpagina's te bezoeken in de browser. Om deel uit te maken van het web, hoef je alleen maar een machine met internet te verbinden en deze via port 80 met het HTTP protocol te laten luisteren, zodat andere computers om documenten kunnen vragen. Elk document op het web wordt genoemd door een **Uniform Resource Locator (URL)**.
- Machines die verbonden zijn met het internet, krijgen een **IP adres**. Dit is een nummer dat kan worden gebruikt om berichten naar die machines te verzenden. Het zijn lijsten met min of meer willekeurige getallen. Dus moeilijk te typen en te onthouden. Dus daarom kan je een domein naam registreren voor een specifiek adres.
- Het uitvoeren van programma's gedownload van internet kan gevaarlijk zijn. Want je weet niet veel over de mensen achter de meeste sites. Hierdoor kan je virussen krijgen op je computer. Maar het handige aan het web is dat je er doorheen kunt bladeren zonder alle pagina's die je bezoekt te vertrouwen. Dit is de reden waarom browsers de dingen die een JavaScript-programma mogelijk doet, ernstig beperken: het kan niet naar de bestanden op uw computer kijken of iets wijzigen dat niet gerelateerd is aan de webpagina waarin het was ingebed. Het isoleren van een programmeeromgeving wordt **sandboxing** genoemd, met het idee dat het programma onschadelijk in een sandbox wordt afgespeeld. 
- In het begin van het internet domineerde een browser genaamd Mosaic de markt. Na een paar jaar verschoof het evenwicht naar Netscape, dat vervolgens op zijn beurt grotendeels werd vervangen door Microsoft's Internet Explorer.

## Article 2
### The Document Object Model - Chapter 14
- De gegevensstructuur die de browser gebruikt om het document weer te geven, volgt de HTML structuur. HTML- Document is een set van geneste boxen. Deze weergave wordt het **Document Object Model (DOM)** genoemd. Om door de DOM heen te navigeren kan je: firstChild, LastChild, PreviousSibling en NextSibling gebruiken. 
- **Trees** : De gegevensstructuur heeft allemaal verschillende vertakkingen vandaar de naam Tree. In de DOM dient document.documentElement als de root. In de DOM bepalen de knooppunten voor de elementen (HTML-tags ), de structuur van het document. Deze knooppunten kunnen weer verdere knooppunten (child nodes) hebben, waarvan sommige bladknopen (leaf nodes) kunnen zijn, zoals stukjes tekst of opmerkingen.


- **Finding Elements** :
* getElementsByTagName,

* getElementsById,

* getElementsByClassName.

# Week 2

## Progressive Enhancement
Progressive enhancement houdt in dat een website werkt op alle browsers. Dit houdt in ook oudere versies van browsers. Dus ook zonder JavaScript en andere functies die een browser niet ondersteund. Belangrijkste informatie en basisfunctionaliteit dient beschikbaar te zijn in alle browsers. Wanneer de belangrijkste content duidelijk is, kan je extra functionaliteiten (toeters en bellen) toevoegen zoals CSS, JavaScript etc.

## Progressive disclosure
Progressive Disclosure houdt in dat je een ​​gebruiker het absolute minimum aan informatie geeft dat ze moeten weten. Hiermee kan je de focus van de gebruiker houden op dat geen wat het belangrijkste is. 

In mijn applicatie heb je het liken van andere gebruikers. Je ziet de gebruikers 1 voor 1 in plaats van allemaal tegelijk. Ook zie je de belangrijkste elementen zoals naam en leeftijd. De rest van de informatie is pas zichtbaar als je op een profiel klikt. 

## Article 3
### Handling events - chapter 15
Sommige programma's werken met directe gebruikersinvoer, zoals muis- en toetsenbordacties. Dit soort input komt in real time, piece by piece. Om er achter te komen of een toets op het toetsenbord wordt ingedrukt, moet je de huidige status lezen. En om te reageren moet je dus te status van de toets continu lezen.

Een oplossing hiervoor is om de toetsaanslag in de wachtrij te zetten. Een programma kan dan controleren op nieuwe gebeurtenissen en hierop reageren. Maar een nog betere oplossing is: code actief op de hoogte te stellen wanneer er een gebeurtenis plaatsvindt. 

<p> Klik op dit document om de handler te activeren. </p>

<script>

  window.addEventListener ("click", () => {

    console.log ("Je klopte?");

  });

</script>

Het aanroepen van de methode **addEventListener** registreert het tweede argument dat moet worden aangeroepen wanneer de gebeurtenis die door het eerste argument wordt beschreven, plaatsvindt.

Een andere methode is ook te vinden op DOM-elementen en objecten. Eventlisteners worden alleen aangeroepen als de gebeurtenis plaatsvindt in de context van het object waarop ze zijn geregistreerd.


<button>Click me</button>

<p>No handler here.</p>

<script>

  let button = document.querySelector("button");

  button.addEventListener("click", () => {

    console.log("Button clicked.");

  });

</script>

Dit voorbeeld koppelt een handler aan het knooppunt. Klikken op de knop zorgt ervoor dat die handler wordt uitgevoerd.

**Key events**  Wanneer een toets op het toetsenbord wordt ingedrukt, activeert de browser een keydown-event. Wanneer het wordt losgelaten, krijg je een keyup-event.

## Pointer Events.
Dingen op je scherm aanwijzen kan op 2 manieren: Muizen (touchpads en trackballs) en touchscreens. Deze brengen verschillende soorten evenementen voort:
-Mouse clicks
- Mouse motion
- Touch events
- Scroll events
- Focus events
- Load event
- Events and the event loop
- Timers
- Debouncing

## Article 4
### HTTP and forms - chapter 18
**HTTP-protocol:** Een gebruiker verzendt een verzoek dat een method (meestal GET) en een path bevat waarmee een resource wordt geïdentificeerd. De server antwoordt met een statuscode en een antwoordtekst.

De interface waarmee browser JavaScript HTTP-verzoeken kan doen, wordt **fetch** genoemd. 
Een verzoek indienen ziet er als volgt uit: 

fetch("/18_http.html").then(r => r.text()).then(text => {
  console.log(`The page starts with ${text.slice(0, 15)}`);
});

Browsers doen **GET** -verzoeken om de bronnen op te halen zodat ze de webpagina kunnen laden. 


HTML kan verschillende soorten formuliervelden:
 
- Tekstvelden
- Selectievakjes
- Meerkeuzevelden
- Bestandskiezers
Deze formuliervelden kunnen met JavaScript worden geïnspecteerd en gemanipuleerd. Wanneer een formulier wordt ingediend, wordt er een "submit" gebeurtenis op geactiveerd.

De **localStorage en sessionStorage objects** worden gebruikt om informatie op te slaan zodat je de pagina opnieuw kan laden zonder bijvoorbeeld op nieuw in te loggen. Het eerste object bewaart de gegevens voor altijd (of totdat de gebruiker besluit om ze te wissen), en het tweede bewaart ze totdat de browser wordt gesloten.

# Week 3

## Looping (repeat actions)
**Looping **is een manier om meerdere malen iets te doen. Door een loop te doorlopen, kunt je een stuk code zo vaak uitvoeren. 
- **For**
![Looping](https://github.com/NinaPajonk/Dating_app_Feature/blob/master/Doc/Images/IMG_0089.jpg)

- **While**
In het voorbeeld wordt de code in de loop uitgevoerd, zolang een variabele (i) kleiner is dan 10:

while (i < 10) {
  text += "het nummer is " + i;
  i++;
}
- **Do....while**
De do...while loop is een variant van de while....loop. Deze loop voert het codeblok één keer uit en herhaalt de loop zolang de voorwaarde waar is.

- **For...in**
De JavaScript for...in loop doorloopt de properties van een object.
- **For....of**
De for....of loop doorloopt de waardes van een iterable object.

## Higher Order functions
**High order function** is een functie die een functie als argument ontvangt of de functie als uitvoer retourneert.
Een functie in een functie. Array.prototype.map, Array.prototype.filter en Array.prototype.reduce zijn voorbeelden  van de high order functions die in de taal zijn opgenomen.
De callback functie die is doorgegeven aan de ** map() en filter() ** method accepteert 3 argumenten: element, index en array.
De **reduce() method** voert de callback functie uit op elk lid van de calling array met als resultaat een single output waarde. De reduce method accepteert twee parameters: reducer function (callback) en een optionele initialValue. 
Een **method** is een functie in een object.

source: https://blog.bitsrc.io/understanding-higher-order-functions-in-javascript-75461803bad
# Week 4

## Javascript prototypes
Alles in JavaScript (arrays, functies etc.) is een object. Alle objecten hebben een prototype, Object.prototype, waarvan ze eigenschappen en functies overnemen. Als je een methode of eigenschap aanroept op een object, maar niet op het object zelf, zal het deze methode of eigenschap zoeken via de prototype.

## Scope (het bereik waar de variabele in zit)
Scope in JavaScript kijkt naar de huidige context van code en bepaald vervolgens welke variabelen, functies of objecten mogelijk zijn. Als een variabele zich niet in het huidige context bevindt, kan deze niet gebruikt worden. Je hebt 2 soorten scopes: 
**Global scope **  Wanneer een variabele is gedefined buiten alle functies en accolades {}. Dit kan je overal in je code gebruiken. bv: const name = 'nina';
**Local scope** Variabel gedefined binnen de functies en accolades. 
 bv: function greeting() { const name = 'nina'; } 
Je hebt 2 soorten local scopes: Function Scope en Block scope. 
For loop, if, else = Block scope.
En alles waar we function voor zetten = function scope.

## Execution Context (EC)
De **Execution Context** is de omgeving waarin de Javascript-code wordt uitgevoerd.
- Global Execution Context: Dit is de default context waarin de code wordt uitgevoerd wanneer het bestand in de browser wordt geladen. Alle code die niet in een functie of object zit, is globaal.
- **Functional Execution Context** is een execution context die door Javascript is gemaakt wanneer er een functie call is. Elke functie heeft dus zijn eigen Execution context. 

bron: https://medium.com/@happymishra66/execution-context-in-javascript-319dd72e8e2c

## Closure
Telkens wanneer een functie binnen een andere functie zit, maak je een sluiting. 
Een sluiting geeft je toegang tot de scope van de buitenste functie, wanneer je in de binnenste functie zit. 
Elke **closure** heeft drie scopes:

- Local scope 
- Outer function's scope
- Global scope

## Hoisting
 Hoisting betekent dat Javascript je code op volgorde leest, dus zorg ervoor dat je script in de juiste volgorde is geschreven. Variabelen staan bijvoorbeeld altijd bovenaan je Javascript-code. Om fouten te voorkomen, declareer altijd alle variabelen aan het begin.