# Skiftschema

Skiftschema för 5-skiftet med alla fem skiftlagen, publicerat via GitHub Pages.
Man väljer sitt lag överst på sidan, och valet sparas i telefonen.

Gjord av J. Stork.

## Struktur

```
index.html                      Sidans innehåll
style.css                       Utseendet
script.js                       Logiken: ritar upp schemat och byter lag
data.js                         Schemadatan som script.js använder
skiftlag1.ics – skiftlag5.ics   Kalenderfilerna bakom knapparna på sidan
sw.js                           Offline-stödet: sparar sidan i telefonen
manifest.webmanifest            Namn, färger och ikoner för hemskärmen
typsnitt/                       IBM Plex Sans i fem snitt, med licens
favicon.png, apple-touch-icon.png, icon-*.png   Ikoner

build/
  bygg.py                       Bygger index.html, data.js och kalenderfilerna
  ikoner.py                     Ritar ikonerna (behövs bara om ikonen ändras)
  demo.py                       Bygger en demo med påhittat schema, till jstork.se
```

`style.css`, `script.js`, `sw.js` och `manifest.webmanifest` skrivs för hand.

`index.html`, `data.js` och kalenderfilerna skapas av `build/bygg.py` och ska inte ändras
direkt, eftersom ändringen skrivs över vid nästa bygge.

## Uppdatera schemat

Rotationen, tiderna och de röda dagarna står överst i `build/bygg.py`, under rubriken
"Schemadata". Ändra där och bygg om:

    python3 build/bygg.py

Skriptet behöver bara Python 3, inga extra paket.

Ange den sista avstämda söndagen i `CONFIRMED`. Vid förlängning av `END`
märks senare veckor som preliminära tills underlaget för dem är klart.
Uppdatera semestertexten i `footer_html` när semesterperioden är fastställd.

## Ändra utseende eller beteende

Ändra direkt i `style.css` eller `script.js`. Det behövs inget bygge.

Utseendet bygger på fem textstorlekar och två hörnradier, som står som variabler överst
i `style.css`. Använd dem i stället för nya värden.

## Vilket lag som visas

1. Laget man själv valde senast på sidan.
2. Annars laget i adressen, till exempel `#lag4`.
3. Annars inget: sidan ber besökaren välja.

Det egna valet går före adressen. Annars fastnar en app på hemskärmen på laget som stod
i länken man fick. Vill man ha ett förvalt lag i stället för frågan sätter man
`STANDARDLAG` överst i `script.js`.

## Hålla sidan aktuell

Sidan ritas om när datumet eller passet ändras, även om den ligger öppen över natten
som app på hemskärmen.

## Prova en annan tidpunkt

Lägg till `?nu=` och en tidpunkt i adressen för att se hur sidan ser ut då:

    index.html?nu=2026-12-30T02:00#lag2

## Utan nät

`sw.js` sparar sidan i telefonen vid första besöket. Sidan hämtas från nätet när det går
och från den sparade kopian annars. Svarar nätet inte inom fyra sekunder (`VANTA_PA_NATET`)
visas den sparade kopian direkt, och den nya versionen sparas till nästa gång.
Även serverfel använder den sparade kopian. Appen rensar bara sina egna äldre cachelagringar. Byt namn på `CACHE` överst i `sw.js` om gamla sparade
filer ska rensas bort.

## Kalendern

Sidan erbjuder en prenumeration (uppdateras av sig själv) och en fil att ladda ner.

Prenumerationen har två knappar. Apple Kalender (iPhone, Mac) får en `webcal://`-länk.
Google Kalender (Android) förstår inte sådana länkar, så den knappen går till
`calendar.google.com/calendar/r?cid=` med kalenderns adress. På Android hamnar
Google-knappen först. Under knapparna finns adressen med en kopieringsknapp och hur man
lägger in den för hand, om knapparna inte fungerar.
Pass efter `CONFIRMED` märks som preliminära i nästa-pass-kortet, veckoremsorna och kalenderfilerna.

Varje pass har ett fast id i kalenderfilen. Ändra inte hur id:t byggs upp i `bygg.py`,
då blir det dubbletter hos dem som redan har lagt in passen.

## Demo

`build/demo.py` bygger en kopia av appen med ett påhittat schema, för att visa upp den
utan att visa arbetsplatsens schema:

    python3 build/demo.py

Demon hamnar i `build/ut/demo/` och använder samma `style.css` och `script.js` som den
riktiga appen. Perioden räknas ut från dagens datum, så demon blir aldrig gammal.
På jstork.se ligger den i `demo/skiftschema/`. Bygg om och kopiera dit när appen har ändrats.

## Sökmotorer

Sidan är till för kollegorna och ber sökmotorer att inte visa den (`NOINDEX` i `bygg.py`).

## Varifrån datan kommer

Schemat är avläst från utdelade schemablad till och med 27 december 2026.
Därefter används den ordinarie femveckorscykeln till och med 27 juni 2027.
Det är schemats slutdatum. Semesterns startvecka är ännu öppen.

## Historik

Fram till oktober 2026 visade sidan bara skiftlag 2, med start i september.
Den versionen finns kvar i repots historik.

## Besöksstatistik

Den riktiga appen använder Cloudflare Web Analytics med manuell installation.
Skriptet finns i dokumentmallen i `build/bygg.py`, så det följer med vid ombygge.
Förhandsvisningen och demon har ingen analyskod. Cloudflare-skriptet hämtas från
`static.cloudflareinsights.com` och skickar besöksmätningar till Cloudflare.
Det är fristående från schemat och ingår inte i offline-cachen.

I Cloudflare ska webbplatsens värdnamn vara `jockebolero.github.io`.
Token i HTML är en offentlig webbplatsidentifierare, inte en kontonyckel.
Statistik börjar samlas efter publicering; tidigare besök kan inte återskapas.
Verifiera efter publicering att skriptet laddas, att en mätning skickas när
fliken lämnas och att besöket visas i Cloudflare. Blockerare och offlinebruk
kan innebära att besök inte registreras.

Separat statistik för lag är inte implementerad: Cloudflare stöder inte egna
händelser och den aktuella beacon-koden tar bort fragment och frågeparametrar
från rapporterade adresser. Appens sparade lagval kan dessutom gå före `#lag1`
eller `#lag2`. Separat lagmätning kräver ett nytt beslut om en annan lösning.

Källor, kontrollerade 2026-10-13:
- https://developers.cloudflare.com/web-analytics/faq/
- https://developers.cloudflare.com/web-analytics/get-started/web-analytics-spa/
- https://static.cloudflareinsights.com/beacon.min.js
