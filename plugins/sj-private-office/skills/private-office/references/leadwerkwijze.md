# De leadwerkwijze

De leadwerkwijze is van de gebruiker. Er staat in waar haar leads vandaan komen en wie voor haar een lead is. De skill `leads` leest hem bij elke run. Een update van de plugin raakt hem niet aan.

Gebruikt door `leads` (lezen, maken, aanpassen) en `office-inrichten` (maken, en meeverhuizen met het profiel).

## Waar hij staat

Altijd naast het plannerprofiel, op één plek:

| Route in Mijn plannerprofiel | Leadwerkwijze |
|---|---|
| `Route: Notion` | de pagina `Mijn leadwerkwijze`, direct onder Mijn plannerprofiel |
| `Route: mappen` | het bestand `leadwerkwijze.md`, in dezelfde map als het profielbestand |

Wanneer de map bereikbaar is, ook via Google Drive, en hoe je daar schrijft, staat in `references/route-bepalen.md` (stap 2 en stap 4). Kun je er niet bij, schrijf dan niets en meld het. Kun je in de cloud wel lezen maar niet bijwerken, stop dan ook: zonder Bijgewerkt tot raakt de run zijn plek kwijt. Staat hij per ongeluk op beide plekken, volg dan de route en zeg dat de andere er ook nog staat.

## De vragen

Zeg vooraf dat dit een minuut of vijf duurt, en een kwartier als Instagram erbij komt. Stel de vragen één voor één, met een voorbeeld. "Weet ik niet" is een goed antwoord: neem dan de standaard.

1. **Waar komen je leads vandaan?** Laat de tabel "Koppelingen" zien als keuzelijst. Vraag bij een formulier of platform hoe de meldingsmail eruitziet (afzender of onderwerp), en bij de agenda hoe een kennismaking heet.
2. **Wanneer is iemand voor jou een lead?** Standaard: iemand die vraagt naar een prijs, een aanbod, een gesprek of hulp bij iets wat jij aanbiedt.
3. **Wie of wat is het niet?** Bijvoorbeeld collega's, leveranciers, mensen die alleen een compliment geven.
4. **Wie sla ik altijd over?** Namen, mailadressen of Instagram-namen.
5. **Hoe lang wacht je op antwoord voordat iemand weer aan de beurt is?** Standaard drie werkdagen.
6. **Wil je met sommige mensen om de zoveel tijd contact houden?** Per persoon of per groep. Standaard geen.

Laat daarna de hele leadwerkwijze zien en zet hem na één ja neer volgens het sjabloon. Doe per gekozen bron één testlezing (alleen het aantal van de laatste week) en zeg of het werkt. Een bron die niet werkt, zet je op uit met de reden erbij.

## Koppelingen

| Bron | Wat er nodig is |
|---|---|
| Mail | De connector van Gmail of Microsoft 365, aan in Claude onder Instellingen, Connectors |
| Boekingen en gesprekken | De connector van haar agenda. Een boekingstool hoeft niet apart, zolang die zijn boekingen in de agenda zet |
| Formulier, LinkedIn, ander platform | Niets extra, als er een melding per mail komt |
| Instagram | Composio, zie hieronder |
| WhatsApp, telefoon, live | Niets. Ze zegt het: "Nieuwe lead: Lisa, wil hulp met haar website" |

### Instagram

Een keuze, geen moeten. Doe het als laatste. Zeg eerst twee dingen, en ga pas door na een ja:

- Haar DM's lopen dan via Composio, een dienst van een ander bedrijf. Of dat in haar privacyverklaring moet, is aan haar om na te kijken.
- De koppeling kan technisch ook berichten sturen. Deze skill doet dat nooit, maar een slot zit er niet op.

Daarna, stap voor stap, telkens wachten tot het gelukt is:

1. Haar Instagram is een zakelijk account of een creator-account. Overstappen kan gratis in de Instagram-instellingen.
2. In de Instagram-app onder Instellingen zoeken op "verbonden tools" (Engels: "connected tools") en toegang tot berichten aanzetten. Zonder dit ziet Claude geen DM's. De naam kan per versie van de app verschillen.
3. In Claude onder Instellingen, Connectors een eigen connector toevoegen met `https://connect.composio.dev/mcp`, een gratis Composio-account maken en toestemming geven.
4. Terug in het gesprek start jij de koppeling van Instagram in Composio. Zij opent de link, logt zelf in en komt terug. Vraag nooit om haar wachtwoord.
5. Test: haal vijf gesprekken op en noem alleen het aantal. Komt er niets terug terwijl ze wel DM's heeft, dan is het bijna altijd stap 2.

Composio is gratis tot een aantal acties per maand; één run per werkdag blijft daar ruim onder. Prijzen kunnen veranderen, dus noem geen bedrag als vast gegeven. DM's in Verzoeken die langer dan 30 dagen stil liggen, geeft Instagram niet door.

## De dagelijkse run

Bied na het neerzetten aan om eerst samen één keer te draaien. Is dat goed gegaan, bied dan één geplande taak aan, op werkdagen op een tijd die zij kiest, met de opdracht `Draai leads (automatische run).` Maak hem alleen na een ja.

- Route mappen, map op de computer: koppel de hoofdmap aan de taak en zet hem op "Deze computer vereisen". De computer moet dan aan staan met de Claude-app open.
- Route mappen, map ook in Google Drive: laat "Deze computer vereisen" uit. Het kan alleen als een koppeling het bestand ook kan bijwerken. Controleer dat met de proefrun.
- Route Notion: de taak heeft alleen connectors nodig en geen map.
- Een volgende run haalt altijd in wat is gemist. Kan een run niet bij de leadwerkwijze, dan meldt hij dat ("Geplande run zonder profiel" in `references/route-bepalen.md`).

## Aanpassen

De gebruiker zegt gewoon wat er anders moet. Laat de oude en de nieuwe regel zien en schrijf na een ja. Zet elke afspraak op één plek: iets over leads hoort hier, niet ook bij de Leerpunten. Ze mag de pagina of het bestand ook zelf aanpassen; lees hem daarom elke run opnieuw.

Vraagt ze iets wat de skill niet mag (berichten versturen, zelf Deal binnen zetten), zeg dan dat dat niet kan en schrijf het niet op.

## Meeverhuizen

Wisselt de gebruiker van route of verhuist haar profiel, dan gaat de leadwerkwijze mee in dezelfde stap en onder hetzelfde akkoord. Neem hem letterlijk over, met de momenten bij Bijgewerkt tot, lees de nieuwe terug en zet boven de oude: `Verhuisd op [datum] naar [plek]. Deze versie wordt niet meer gelezen.` Zelf weggooien doe je niet. Bij een geplande taak: controleer of de map nog gekoppeld moet zijn.

## Sjabloon

Route mappen: precies zo. Route Notion: dezelfde koppen, met de tabel als Notion-tabel.

```
# Mijn leadwerkwijze

Zo houdt mijn Sales Manager mijn leads bij. Aanpassen kan door het tegen Claude te zeggen.

## Waar mijn leads vandaan komen

| Bron | Aan | Herkennen aan | Bijgewerkt tot |
|---|---|---|---|
| Mail | ja | | |
| Agenda | ja | titel met "Kennismaking" | |
| Formulier op mijn site | nee | | |
| Instagram-DM's | nee | | |
| Instagram-reacties | nee | | |

## Wie een lead is

- Vraagt naar een prijs, een aanbod, een gesprek of hulp bij iets wat ik aanbied.

## Wie geen lead is

- Wil mij iets verkopen, of is een leverancier.

## Altijd overslaan

- (nog niemand)

## Opvolgen

- Weer aan de beurt als er na drie werkdagen geen antwoord is.
- Contact houden: (nog niemand)
```
