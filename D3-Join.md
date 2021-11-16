## D3 join

Aangezien het een groot onderdeel is van de rubric leek het mij slim om mijn bevindingen over d3.js' `.join()` methode hier te noteren.  

Aan de .join methode kunnen drie verschillende functies worden meegegeven. Deze functies zijn op volgorde; __enter__, __update__ en __exit__. Dit ziet er als volgt uit als implicit return arrow functions:    
```js 
.join(
  enter => enter,
  update => update,
  exit => exit
)
```
De parameters hier zijn voor enter de selectie van elementen die gemaakt moeten worden. Voor update is het een selectie van elementen die bestaan (en nog niet bestaan) voor exit is het de selectie van elementen die verwijderd moeten worden.

### Enter
De enter functie voegt elementen toe aan elk element van de enter selectie. Hier kunnen ook attributen of styling aan worden toegevoegd door middel van `.style` en `.attr`. Een .join met enkel een `enter.append('rect')` is niet veel anders dan in eerdere versies de `.join('rect')`
```js
.join (
  enter => 
    enter
     .append('rect')
     .style('fill', 'white')
)
```

### Update
Update is om al bestaande elementen te updaten. 
```js
.join(
  enter => 
    enter
      .append('rect')
      .style('fill', 'white'),
  update =>
    update.style('fill', 'blue')
)
```
Elk vierkant wat hier toegevoegd word zal wit zijn. Al bestaande elementen die worden geupdated en krijgen vervolgens een blauwe kleur.

### Exit
Exit is voor het verwijderen van elementen. Hier moet net zoals bij de andere functies een selectie worden teruggegeven. Op deze selectie roep ik `.remove()` aan omdat deze anders op de pagina blijven staan. Voor de exit gebruik ik in mijn opdracht enkel:
```js
.join (
  enter => enter,
  update => update,
  exit => exit.remove()
)
```
Voornamelijk om het geheel compleet te hebben voor overzichtelijkheid maar natuurlijk ook omdat het verwijderen van elementen onderdeel is van deze opdracht. Het gebruik van de update zowel als de exit functie is volledig optioneel. Het gebruik van de update en exit functies is voornamelijk voor het toevoegen van transities aan deze selecties. Deze kunnen gebruikt worden bij de enter, update en de exit functies. Ik zelf heb op het moment van schrijven nog geen plekken waar ik dit gebruik.