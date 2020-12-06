# Loggføring
## 6. desember
Noen prosjekt-API skal faktisk virke. 
Du skal nå kunne laste opp fil til `/api/projects/new` med `<input type=file name=file>`-element. Pass på å legge inn en hidden med korpsnavn også, f.eks. `<input type="hidden" name="band" value="Korsvoll skoles musikkorps">`

Når en gjør det opprettes prosjekt + relevante musikanter i Sanity. Du får tilbake en datastruktur som må legges inn i store og da selvfølgelig (forhåpentligvis) automatisk dukker opp i UI

I tillegg til GET `/api/projects` har du nå også muligheten til å laste `/api/projects/ID` der ID er _id - verdien. Planen her er at GET `/api/projects` skal gi bare navn og ID, den med ID i skal gi flere detaljer som med liste over musikanter. 
