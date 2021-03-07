# Loggføring

## Status per 24. februar:
Ny markør-kode! Men har fortsatt bugs..

Vi lager nå SVG av notene ved opplasting, men hard-koder en bredde på 800px. Vi kan vurdere å generere 2-3 forskjellige bredder, eventuelt bruke en logikk som henter 800px-versjonen om vinduet har en bredde som passer sånn _noenlunde_, ellers genererer en bedre tilpassa on-demand note.

Vi har "send meg innloggingslenke" for admin.
Og vi har nå HTTPS også for .no - domenet!

Pseudo-samspill fungerer noenlunde, men det tar lang tid å laste inn og slå sammen musikk. Burde vi bruke MP3 heller enn wav som standard format?

Til sist: vi bør få API-testene til å kjøre igjen

## 6. desember
Noen prosjekt-API skal faktisk virke. 
Du skal nå kunne laste opp fil til `/api/projects/new` med `<input type=file name=file>`-element. Pass på å legge inn en hidden med korpsnavn også, f.eks. `<input type="hidden" name="band" value="Korsvoll skoles musikkorps">`

Når en gjør det opprettes prosjekt + relevante musikanter i Sanity. Du får tilbake en datastruktur som må legges inn i store og da selvfølgelig (forhåpentligvis) automatisk dukker opp i UI

I tillegg til GET `/api/projects` har du nå også muligheten til å laste `/api/projects/ID` der ID er _id - verdien. Planen her er at GET `/api/projects` skal gi bare navn og ID, den med ID i skal gi flere detaljer som med liste over musikanter. 
