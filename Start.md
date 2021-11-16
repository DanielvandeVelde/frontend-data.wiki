Het eerste wat mij opviel bij het gebruik van v7.1.1, deze (voor mij nieuwe) versie van D3 was bij het inladen van data.  
Voor de eerste test die ik wilde doen om mijn project op te zetten en een SVG te creeeren koos ik voor een .csv-bestand met alle namen van kleuren en de hexidecimale code.
het stukje code waar ik mee aan het spelen was zag er zo uit:   

```js
d3.csv("wiki-colors.csv", d => {
  return {
    name: d.color,
    hex: d["Hex code"]
  }
}).then(data => {
  console.log(data)
});
```

Er zijn een aantal interessante dingen aan de hand bij deze code.  
Het eerste wat ik wil aanwijzen is de `d3.csv` deze methode is een manier om van een .csv bestand een array met objecten te maken. Deze zit ingebouwd in d3 samen met soortgelijken als .json, dsv, tsv, je snapt 'm wel.  
Dit is echter een asynchrone functie en wanneer je dit zou loggen:  
```js 
const foo = d3.csv("wiki-colors.csv") 
console.log(foo)
```
Zou je terug krijgen dat dit een promise is. 
Dit was voor mij totaal nieuw en geeft voor mij meer het idee dat je echt data aan het fetchen bent. Die je vervolgens kan chainen of met behulp van `.then` weer verder kan gebruiken. Dit maakte het gebruik hiervan een stuk makkelijker omdat dit een bekend iets is voor het ophalen van data.

In deze `d3.csv` methode kan ook een accessor functie aan worden meegegeven. 
```js
d3.csv("wiki-colors.csv", d => {
  return {
    name: d.color,
    hex: d["Hex code"]
  }
});
```
In het voorbeeld hierboven zie je dat ik deze (arrow-)functie gebruik om de data te manipuleren. Dit was erg handig voor het voorbereiden van mij document en het spelen met het beetje data wat ik wilde laten zien. Voor mijn eindproduct ga ik dit waarschijnlijk niet gebruiken en in een andere functie of document pas de data manipuleren. 


