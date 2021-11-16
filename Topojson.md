Toen ik eenmaal wist dat ik iets wilde doen met data waar ik een kaart voor nodig had kwam ik al snel uit bij topojson.  
Hiermee kon ik makkelijk geojson vertalen naar een visualisatie van een kaart en punten op deze wereldkaart plaatsen.  
Met behulp van de methode `d3.json` kan in een GeoJSON bestand inladen. Dit is een verzameling van alle geometrie van de wereld in bolvormige coordinaten en decimale graden. 
```js
d3.json("data/topo.json").then(function (topology) {
    g.selectAll("path")
      .data(topojson.feature(topology, topology.objects.countries).features)
      .enter()
      .append("path")
      .attr(
        "d",
        d3.geoPath().projection(d3.geoMercator().center([0, 5]).scale(150))
      )
  })
```
Wanneer ik deze data inlaad om hiermee de landkaart te tekenen gebruik ik methodes van topojson v3 om hier landen van te maken. Deze data word aan de dom gebonden en is ook updatebaar. Met behulp van `d3.geoPath` en de methodes voor de meractor projectie komt hier uiteindelijk een wereldkaart uit door de paths te tekenen binnen de svg. 