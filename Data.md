Naast de geojson die ik gebruik, wat ik gedeeltelijk uitleg in: [Topojson](https://github.com/DanielvandeVelde/frontend-data/wiki/Topojson) gebruik ik ook nog data uit een API.   

Deze API data is van de ISS, het internationale ruimtestation.   
Voornamelijk gebruik ik van deze data de positie van de ISS, de lengte- en breedtegraad.  
Verder heb ik voor schermen groter dan 1000px ook nog meer van de data die ik terug krijg naast de kaart geplaatst. 

Je kan [hier de documentatie van de API vinden](https://wheretheiss.at/w/developer).  
Er bestaat een ratelimit van ongeveer 1 aanvraag per seconde, dit is niet heel precies maar toch vraag ik data op elke 1200ms om er voor te zorgen dat ik binnen het limiet blijf en de kaart zo soepel mogelijk geupdated word.  

Met verschillende endpoints om de sattelieten te krijgen die de API heeft (wat op het moment van schrijven een enkele sateliet is) krijg je ook de positie van deze sateliet mee, TLE data en bestaan er ook endpoints om het land, huidige tijd en tijdzone te krijgen als je deze de lengte- en breedtegraad meegeeft.  

Ik gebruik enkel het `/sattelites/[id]` endpoint.   
Voor het opvragen van data van de ISS ziet de link er zo uit: `https://api.wheretheiss.at/v1/satellites/25544`  

Een voorbeeld van de response die ik krijg is: 

```json
{
  "name": "iss",
  "id": 25544,
  "latitude": 50.11496269845,
  "longitude": 118.07900427317,
  "altitude": 408.05526028199,
  "velocity": 27635.971970874,
  "visibility": "daylight",
  "footprint": 4446.1877699772,
  "timestamp": 1364069476,
  "daynum": 2456375.3411574,
  "solar_lat": 1.3327003598631,
  "solar_lon": 238.78610691196,
  "units": "kilometers"
}
```
