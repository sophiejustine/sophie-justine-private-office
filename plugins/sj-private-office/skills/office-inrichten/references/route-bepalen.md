# Route bepalen

Elke skill van Private Office begint hiermee, vóór hij iets anders leest of voorstelt. Twee uitzonderingen: `project` en één lead vastleggen met `leads` werken ook zonder profiel en volgen hun eigen SKILL.md. De losse skill `taak` hoort niet bij deze plugin en heeft ook geen profiel nodig.

## 1. Lees de profielpagina in Notion

Zoek in Notion de pagina `Mijn plannerprofiel` (icoon ⚙️), naast de databases van Private Office (meestal onder de pagina Private Office). Een pagina in de prullenbak telt niet. Vind je er meer dan één, vraag dan welke bij haar Private Office hoort. Lees de eerste regel.

- `Route: Notion` → het profiel staat op deze pagina. Lees hem helemaal, ook het blok Leerpunten onderaan.
- `Route: mappen. Mijn profiel staat in [pad] in mijn hoofdmap.`, met daaronder `Leerpunten: [pad] in mijn hoofdmap.` → profiel en leerpunten staan in de hoofdmap van de gebruiker, op die paden. Ga naar stap 2.
- Geen routeregel, of de pagina is leeg → het profiel staat nog niet. Zeg dat in één zin en vraag of je het nu neerzet. Bij een ja volg je `references/profiel-neerzetten.md` en daarna de vragen uit `references/profiel-vragen.md`. Plan niets zolang het er niet staat, ook niet als de gebruiker om iets anders vroeg: zonder profiel rekent de planner terug naar niets. Wil ze het later doen, dan zegt ze "zet mijn plannerprofiel neer". Alleen een losse taak vastleggen (met de losse skill `taak`, als zij die heeft), één lead vastleggen (`leads`) en een Claude-project koppelen (`project`) kunnen dan al wel.
- De pagina bestaat niet → zoek dan de databases Weekplanner en Taken (zie `references/notion-structuur.md`).
  - Gevonden: alleen het profiel ontbreekt nog. Doe hetzelfde als bij "geen routeregel": het neerzetten maakt de pagina zelf aan.
  - Niet gevonden: de databases van Private Office staan nog niet in haar Notion, of Claude mag er niet bij. Zeg dat en help haar verder volgens "De databases ontbreken" in `references/profiel-neerzetten.md`.
- Notion geeft een fout of er is geen koppeling → dat is iets anders dan "bestaat niet". Zeg dat Notion niet bereikbaar is en maak geen nieuwe pagina.

## 2. Alleen bij route mappen: lees de map

**Wanneer is de map bereikbaar?** Op twee manieren:
- **De map is aan deze chat gekoppeld.** Lees en schrijf direct in de bestanden.
- **De map staat in de cloud** (bijvoorbeeld Google Drive), de koppeling daarmee staat aan, en de instructies van de gebruiker zeggen waar de hoofdmap staat (een link of een plek). Zo werkt het ook op haar telefoon of een andere computer. Die map telt dan als gekoppeld. Open hem eerst echt: pas als je de inhoud ziet, is hij bereikbaar. Volg het pad uit de routeregel daarbinnen map voor map. Staan er twee bestanden met dezelfde naam, vraag dan welke de goede is. Hoe je er schrijft, staat in stap 4.

Zeggen haar instructies niet waar de hoofdmap staat, ga er dan niet zelf in de cloud naar zoeken.

De routeregel noemt het pad van het profiel, vanaf de hoofdmap. Standaard is dat `Areas/Office/Planning/plannerprofiel.md`; een gebruiker met een eigen mappenstructuur kan een ander pad hebben. Volg altijd het pad uit de routeregel. De hoofdmap heeft geen vaste naam.

De leerpunten staan in de MEMORY.md uit de regel `Leerpunten:` op de profielpagina in Notion. Volg altijd dat pad; leid het nooit zelf af uit het pad van het profiel. Standaard is dat `Areas/Office/MEMORY.md`.

Ontbreekt de regel `Leerpunten:` (profiel van vóór deze versie), stel dan een pad voor: een MEMORY.md in de map van het profiel of de map erboven, als die er al is. Zet de regel pas na akkoord onder de routeregel in Notion. Tot die tijd schrijf je geen leerpunten.

- Gevonden → lees het profiel helemaal, en de leerpunten (regels die met "Planner:" beginnen).
- Niet gevonden, en er is geen map bereikbaar → stop. Vraag de gebruiker de hoofdmap aan deze chat te koppelen. Zit ze niet achter die computer en staat haar hoofdmap ook in Google Drive, dan kan het met de Drive-koppeling en één regel in haar eigen instructies voor Claude waar de hoofdmap staat. Plan nooit verder vanuit Notion alleen: de routeregel zegt mappen, dus daar staat het profiel.
- Niet gevonden, terwijl de hoofdmap wel bereikbaar is → het bestand ontbreekt of is verplaatst. Zeg dat. Heeft de gebruiker het verplaatst, pas dan na akkoord het pad in Notion aan; anders vraag je of je het opnieuw neerzet (`references/profiel-neerzetten.md`).
- In een geplande run zonder bereikbare map: zie "Geplande run zonder profiel" hieronder.

Staat er een Fundament in de hoofdmap, dan lees je `Fundament/BRAND.md` als achtergrond. Alleen lezen. Het profiel gaat voor waar het over plannen gaat.

## 3. Controleer of het profiel compleet genoeg is

**Eigen profielbestand (route mappen).** Volgt het bestand uit de routeregel niet de koppen uit `plannerprofiel-sjabloon.md` (iemand die al een eigen planbestand had), lees het dan zoals het is en zoek de inhoud op betekenis: werkdagen en werktijden, agenda's en wat je erin mag, grenzen, voorkeuren per dag, blokken, hoe de gebruiker werkt. Dat telt als het profiel. Vind je werkdagen en werktijden nergens, vraag ze dan voordat je plant en zet het antwoord na haar ja in dat bestand, op de plek die past. Stel niet voor het bestand om te bouwen en noem geen profielversie; wat ontbreekt vraag je pas als je het nodig hebt. Het Leerpunten-pad mag ook een ander bestand zijn dan een MEMORY.md, zoals een CLAUDE.md: lees daar alle regels die met "Planner:" beginnen (ook met een opsommingsteken ervoor) en zet nieuwe leerpunten onderaan dat bestand.

Verplicht voor elke skill behalve private-office en leads: 1 Zo werk ik (in oudere profielen Mijn Dagkompas) en 2 Mijn week. Leeg is een sectie waar alleen koppen, uitlegregels en labels zonder waarde staan, of labels met alleen de uitleg tussen rechte haken.

- **Een van die twee is leeg, en de gebruiker is erbij** → stel zelf de vragen, volgens `references/profiel-vragen.md`, en ga daarna door met wat ze vroeg. Stuur haar nooit weg om het ergens anders te doen. Plan niets voordat de antwoorden erin staan: zonder die twee plant de planner op aannames.
- **Een van die twee is leeg in een geplande run** → niet plannen, zie "Geplande run zonder profiel" hieronder.
- **Een andere sectie is leeg** → werk met wat er wel staat, en zeg hooguit één keer dat "vul mijn plannerprofiel" de rest aanvult.

Verzin nooit een waarde die ontbreekt. Noemt een uitlegregel in een ouder profiel nog een les, sla dat dan over en noem de les niet.

Staat er bovenaan een oudere profielversie dan deze plugin verwacht (zie de versieregel in `plannerprofiel-sjabloon.md`), noem dan in één zin welke secties nieuw zijn en dat "werk mijn plannerprofiel bij" (office-inrichten) ze toevoegt.

## 4. Schrijven in het profiel

Altijd op de plek van de route, nooit op beide plekken.

**In een map in de cloud.** Lees het hele bestand vlak voor het schrijven en schrijf het hele bestand terug, nooit alleen het nieuwe stukje. Lees het daarna terug. De gewone Google Drive-koppeling kan een bestaand bestand vaak niet bijwerken; gebruik dan een koppeling die dat wel kan, zoals Composio. Kan geen enkele koppeling het bijwerken, zet er dan geen tweede bestand naast: geef de regel in de chat en zeg waar hij moet komen. Een nieuw bestand maak je als .md, nooit als Google Doc.

- Leerpunten (correcties en afspraken over deze gebruiker) voeg je zelf toe: één regel met datum, beginnend met "Planner:". Mappen: onderaan de MEMORY.md uit de regel `Leerpunten:` (zie stap 2). Notion: onderaan het blok Leerpunten.
- Al het andere in het profiel pas je alleen aan na akkoord, en je laat eerst oud en nieuw zien.
- De beheerdersregel van de afdeling en de andere bestanden daar raak je niet aan.

## Geplande run zonder profiel

Kan een geplande run het profiel niet lezen (computer uit, map niet aan de taak gekoppeld, Drive of Notion niet bereikbaar), dan plant hij niet en schrijft hij nergens iets. Hij stopt ook nooit stil. Stuur altijd een pushmelding en zet hetzelfde in het eindbericht, met als eerste zin dat de run niet is gelukt:

"Je weekplan is niet gemaakt: ik kon je hoofdmap niet openen. Zet je computer aan en zeg 'plan mijn week', dan doen we het alsnog."

Bij de leadrun: "Je leads zijn niet bijgewerkt: ik kon je hoofdmap niet openen. De volgende run haalt het in, of zeg nu 'werk mijn leads bij'."

Is het profiel wel te lezen maar is Zo werk ik of Mijn week leeg: "Je weekplan is niet gemaakt: ik weet nog niet hoe jouw week eruitziet. Zeg 'plan mijn week', dan stel ik je eerst een paar vragen."

Noem de echte oorzaak en één ding dat ze kan doen. Maak geen half plan vanuit Notion alleen. Gebeurt het een tweede keer, zeg dan dat een profiel in Notion altijd bereikbaar is en dat "ik wil mijn profiel naar Notion" het verhuist.
