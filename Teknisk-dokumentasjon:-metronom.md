## Mål

Metronom-koden skal sørge for en pålitelig rytme i et gitt tempo som note-markør samt evt. avspilling kan synkroniseres etter.

## Tilnærming

JS har setInterval og setTimeout, men de er notorisk upålitelige og kan over tid forsinkes vesentlig, og i ulik grad på forskjellige maskiner. DVS at de ikke er hele løsningen.

Web Audio APIet lover høy presisjon og forutsigbarhet, men om du "planlegger" slag langt framover kan du ikke så lett pause eller stoppe dem.

Det vi gjør er følgende:

* Kjøre setInterval i en Worker-tråd (som Worker er den forhåpentligvis uavhengig av f.eks. forsinkelser fordi nettleser har det travelt med nettverk eller layout). Dette intervallet kjører 10 ganger i sekundet og sender et "tick" til metronom-koden via postMessage(). (Å kjøre så ofte som 10 ganger i sekundet skal garantere at vi ikke sakker pga at dataen har det travelt med andre ting..).

* Hver gang dette "hjerteslaget" kommer sjekker vi tempo og taktart, og sjekker om det i gitt tempo og taktart skal slås noen metronom-slag i løpet av de neste 0,3 sekundene.

* Dersom det skal slås slag i løpet av neste 0,3 sekund, bruker vi Web Audio-APIet til å "bestille" et slag på rett tidspunkt.

* Første slag i hver takt skal aksentueres

Eksempel: ved 96bpm og 4/4 skal vi altså markere 96 4.-delsnoter i minuttet. Det vil si 0,625 sekunder mellom hvert slag (60/96) og hvert 4. slag med aksent.

* Ved oppstart "bestilles" avspilling av "aksent"-lyd for slag 1, og worker-tråden starter

* Samtidig som den bestiller avspilling med WebAudio APIet bruker den også setTimeout for å sende en "beat"-hendelse til koden som styrer markøren.

## Nedtelling

Metronomen støtter også at de to første taktene er "nedtelling". Typisk skal 1. takt da bare markeres på 2. og 4., mens 2. takt får fire slag.

(Metronomen trenger vel egentlig ikke å vite at det er 4.-delsnoter, eller? Burde vi forenkle ved å ta bort "tenker i 16.-deler"-logikken? Bare BPM og nevner i taktart er nok info, kanskje??)