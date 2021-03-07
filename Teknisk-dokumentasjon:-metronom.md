## Mål

Metronom-koden skal sørge for en pålitelig rytme i et gitt tempo som note-markør samt evt. avspilling kan synkroniseres etter.

## Tilnærming

JS har setInterval og setTimeout, men de er notorisk upålitelige og kan over tid forsinkes vesentlig, og i ulik grad på forskjellige maskiner. DVS at de ikke er hele løsningen.

Web Audio APIet lover høy presisjon og forutsigbarhet, men om du "planlegger" slag langt framover kan du ikke så lett pause eller stoppe dem.

Det vi gjør er følgende:

* Kjøre setInterval i en Worker-tråd (som Worker er den forhåpentligvis uavhengig av f.eks. forsinkelser fordi nettleser har det travelt med nettverk eller layout). Dette intervallet kjører 10 ganger i sekundet og sender et "tick" til metronom-koden via postMessage().

* Hver gang dette "hjerteslaget" kommer sjekker vi tempo og taktart, og sjekker om det i gitt tempo og taktart skal slås noen metronom-slag i løpet av de neste 0,3 sekundene.

* Dersom det skal slås slag i løpet av neste 1/5-dels sekund, bruker vi Web Audio-APIet til å "bestille" et slag på rett tidspunkt.

* Først slag i hver takt skal aksentueres