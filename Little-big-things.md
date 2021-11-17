### Opgeslagen data  
Omdat ik meer dan 1 datapunt wil hebben sla ik tijdelijk data op. 
In het bestand `data.js` heb ik een globale veriabele genaamd dataArray, wat zoals de naam al zegt een array is met de opgehaalde data. Wanneer ik data binnen krijg `.push` ik deze direct in deze array. Wanneer ik meer dan 2 van deze datapunten heb verwijder ik de eerste met behulp van `.shift` wat de eerste waarde uit een array verwijderd.  
Op deze manier is mijn array nooit langer dan twee, blijft elk stuk opgehaalde data ook maximaal twee iteraties en heb ik altijd de twee nieuwste datapunten in deze array zitten. 
Hier gebruik ik ook een ternary operator, ```js dataArray.length >= 3 ? dataArray.shift() : null``` als een meer fancy manier van een IF-statement.     
  
  
### Hoek
Met behulp van de dataArray in `data.js` waar ik de data in opsla die ik ontvang van de API bereken ik welke richting de ISS op gaat. De lengte- en breedtegraad van het eerste datapunt en die van de tweede is er een richting uit te rekenen. Dankzij mijn zoekkunsten en [goede antwoorden op StackOverflow](https://stackoverflow.com/a/59906056) was dit prima te doen. Er is nog een kleine aanpassing die ik heb gedaan namelijk van de waarde 45 afhalen omdat de emoji die ik als tekst gebruik zelf al een 45 graden hoek heeft.

### Zoom   
Met behulp van voorbeelden op [Observable](https://observablehq.com/) kwam ik al snel op een makkelijke manier om in te zoomen en te slepen. Aan de hand hiervan kon in naast enkel de kaart ook meegeven dat ik een transitie op de raket wilde hebben. Deze sleepte dan mee door dezelfde transform waardes mee te krijgen. Om dit mooi te maken was echter nog wel een groot probleem. Omdat het attribuut transform word aangepast was het hier nodig om niet alleen de `translate` en `scale` mee te geven die overschreven konden worden maar ook nieuwe waardes. Zo werd het roteren bijvoorbeeld niet meegegeven wat er voor zorgde dat wanneer er gezoomd of gesleept werd de rotatie terug ging naar 0. Dit heb ik uiteindelijk kunnen oplossen door een globale variabele te creeeren die de transformatie en rotatie waardes opslaat in een object en deze voor het updaten van de raket zowel als de zoom gebruikt konden worden. 

### Mouseover   
Bij het spelen met de verschillende dingen die D3 kon doen kwam ik al snel op mouseover en mouseout uit. Naast het idee dat ik met CSS de cursor kon veranderen zodat je met de muis de kaart kan pakken en kan slepen. 
```js
.on("mouseover", function () {
  d3.select(this).text("🐱")
})
```
Kwam ik ook op het idee om het raketje te veranderen naar een kat. Geen idee waarom, maar het laat wel iets leuks zien van D3 en ik had er plezier aan. Reden genoeg dus. Dit is de enige plek waar ik ook gebruik maak van een normale functie ipv een arrow-functie omdat ik ook gebruik maak van `this`. 

### Impliciete return   
Ik gebruik al tijden arrowfunctions omdat ik deze een stuk praktischer en leesbaarder vind. Ook met het maken van verschillende attributen in D3.js vind ik de leesbaarheid enorm verbeterd door het gebruik van arrow-functions zoals:
```js
.attr("x", d => projection([d.longitude, d.latitude])[0])
```
Hoewel dit een van de eerste keren is dat ik bewust een arrowfunctie gebruik met een implicit return. Vandaar dat ik daar graag een stukje over wilde vertellen met een slecht voorbeeld van een functie die direct zijn parameter weer terug geeft.      
Een traditionele anonieme functie zou is:
```js
function (d){ return d }
``` 
Als een arrowfunctie zou dat dit worden:
```js
(d) => { return d }
```
Nu is het ook mogelijk om de haakjes weg te halen, dan is de return geimpliceerd en omdat er maar 1 parameter is kunnen die haakjes ook weg.
```js
d => d;
```

### Informatie   
Ik wilde nog meer toevoegen qua datavisualisatie maar kwam er achter dat ik niet veel meer kon met de data die ik nog had. Wanneer ik deze in de svg plaatste zag ik dat de enige waardes die interessant waren al had weegegeven. Dat het opnieuw weergeven van de lengte- en breedtegraad meer toevoeging had in tekstuele vorm dan weer een visualisatie. Hetzelfde bij de snelheid en de hoogte van de ISS. 

### IIFE    
Een immediately invoked function expression is een functie die direct word uitgevoerd wanneer deze gedeclareerd word. Vaak declareer je een functie eerst:
```js
function foo() {
console.log('foo');
}
foo()
```
Door het eerst te declareren en dan aan te roepen krijg je een `foo` in je console te zien. Echter heb je nu ook in je globale scope een functie met de naam foo staan. Voor de arrow functions die ik gebruik zou je daarmee een heleboel variabele hebben die in de global scope terechtkomen. Ik maak daarom sneller gebruik van een anonieme IFFE als dit kan. Zoals bij het creeeren van de kaart wanneer de pagina is geladen.
```js
(function() {
console.log('foo');
})();
```
Doet dus precies hetzelfde als eerst maar dan zonder een functie foo aan te maken. Dit kan ook handig zijn om modules te maken met een IIFE als een implicit return.
Ik zelf heb als liefhebber van arrowfuncties:
```js 
;(() => {
console.log('foo');
})
```
Bij het opslaan van deze functie kwam ik er achter dat mijn IDE automatisch een `;` voor de functie zette. Na wat zoeken op StackOverflow kwam ik er achter dat dit wordt gedaan zodat alle declaraties die hiervoor gedaan worden worden afgesloten. Helemaal bij het minimizen van verschillende bestanden in elkaar kan dit erg handig zijn. Ik las ook een voorbeeld van een usecase waarbij iemand een `!` voor de anonieme functie plaatste in plaats van de semi-colon. Omdat de IFFE undefined is en `!undefined == true` kon hij dit gebruiken om een positieve waarde uit de IFFE te halen wanneer deze was afgevuurd. Vreemd verhaal, wel leuk!

### Modules    
Tot slot heb ik mijn javascript bestand uiteengezet tot modules die ieder te doen hebben met hun eigen gedeelte in de applicatie. Zo zet main de basis neer, api haalt enkel de data op, data manipuleert de opgehaalde data en tot slot is er update die logischerwijze de nodige data update. 