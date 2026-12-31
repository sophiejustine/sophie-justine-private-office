# Sessies en cascade

Hoe jaar, kwartaal en maand samenhangen, wanneer wat aan de beurt is en hoe een sessie verloopt.

## Instappen: jaar, kwartaal of maand

Een nieuwe gebruiker kiest bij @office-inrichten waar die begint. Er zijn drie instappunten, nooit alleen de week: een week zonder doel erboven is een takenlijst, geen planning.

- **Advies:** begin bij het jaar, minimaal bij het kwartaal. Zeg dat één keer met de reden (hoe hoger je begint, hoe beter de week klopt). Kiest de gebruiker toch de maand, dan is dat prima en zeg je het niet nog eens.
- **Instap op jaar:** de volledige route. Jaarsessie (je jaarplan, zie `references/jaar.md`), dan het eerste kwartaal, dan de eerste maand, dan de eerste week.
- **Instap op kwartaal:** het jaar is leeg, dus je rekent niet terug vanuit het jaar. Vraag kwartaalfocus, kwartaaldoelen en omzetdoel uit (zie `references/kwartaal.md`, sectie "Instap op kwartaal"), dan de eerste maand en week.
- **Instap op maand:** jaar en kwartaal zijn leeg en lees je niet. Een paar vragen (zie `references/maand.md`, sectie "Instap op maand"), het maanddoel, dan de eerste week.
- Aan het eind van een instap op kwartaal of maand: één zin dat de gebruiker later een laag hoger kan beginnen, bijvoorbeeld met de jaarsessie in december.
- Na een instap op kwartaal of maand gebruikt elke volgende sessie het hoogste niveau dat wel gevuld is. Lege hogere niveaus zijn geen signaal en geen fout.

Welke instap de gebruiker koos, staat in het profiel (Instellingen, Instap).

## Welke niveaus zijn aan de beurt?

Er zijn drie soorten werk:

- **Dag:** het dagplan (`@dagplan`, "wat doe ik vandaag", "wat staat er nog open"). Vandaag concreet maken binnen het weekplan dat er al ligt.
- **Week:** de weekafsluiting (`@weekplan`, "sluit mijn week af"): terugkijken en meteen het weekplan voor de volgende week maken. Of alleen een weekplan (`@weekplan`, "maak mijn weekplan"), zonder terugblik. Heeft de gebruiker de automatische weekrun aangezet (profiel, Instellingen), dan maakt die het weekplan zelf als de gebruiker dat niet deed.
- **Jaar, kwartaal en maand:** sessies met de gebruiker (`@jaarplan`, `@kwartaalplan`, `@maandplan`). Daar worden doelen en omzetdoelen gezet, en dat zijn keuzes van de gebruiker. Een automatische run doet hiervoor alleen het voorwerk.

Zegt de gebruiker alleen `@private-office`, kijk dan wat aan de beurt is en zeg het in één zin: geen routeregel of een leeg profiel is eerst het plannerprofiel, en daarvoor stel je zelf de vragen (zie `references/route-bepalen.md`); een gevuld profiel zonder periodes of zonder Instap in Instellingen is @office-inrichten; een periode rond vandaag die nog op Nog niet gestart staat is die sessie (van hoog naar laag); de komende week heeft nog geen weekplan en het is de dag van de weekafsluiting of later, dan de weekafsluiting; anders het dagplan.

| Niveau | Voorbereiding in de automatische run als | Sessie |
|---|---|---|
| Jaar | Eerste run van december, of er is in Jaarplanner geen pagina voor het komende jaar | `references/jaar.md` |
| Kwartaal | Het volgende kwartaal begint binnen 21 dagen en de pagina heeft nog geen 🤖-voorbereiding | `references/kwartaal.md` |
| Maand | De volgende maand begint binnen 10 dagen en de pagina heeft nog geen 🤖-voorbereiding | `references/maand.md` |
| Week | Alleen als de gebruiker niet zelf heeft gepland | `references/week.md` |
| Dag | Nooit automatisch | `references/dag.md` |

Bij een instap op maand doet de automatische run geen voorbereiding voor kwartaal en jaar, tenzij die pagina's inmiddels gevuld zijn.

**Strikt van boven naar beneden.** Vraagt de gebruiker om meerdere sessies achter elkaar, doe ze na elkaar: eerst het hogere niveau helemaal af en vastgelegd, pas dan het lagere. Begin niet alvast aan de week terwijl het kwartaal nog loopt. Staat de nieuwe maand in een kwartaal dat nog op Nog niet gestart staat (en de gebruiker is niet op maand ingestapt), stel dan eerst de kwartaalsessie voor.

**Als de maand nog niet gepland is.** Valt een weekplan in een maand zonder maandsessie, zeg dat bij het openen en stel eerst de maandsessie voor. Vaste taken klaarzetten en het Inbox-voorstel mogen al; Do-datums schrijf je pas na de maandsessie, tenzij de gebruiker zegt dat het nu mag.

## Periodes aanmaken

De databases worden leeg geleverd. De skill maakt de periodes zelf aan, met alleen de velden en met alle relaties onderling:

- **Bij @office-inrichten:** het jaar van de instap (als die op jaar is), de vier kwartalen van dat jaar, de maanden vanaf de lopende maand tot het eind van dat jaar, en de weekpagina van de lopende en de volgende week. Bij een instap op kwartaal of maand ook de jaar- en kwartaalpagina's, maar leeg, zodat de relaties kloppen en een latere sessie er meteen op kan schrijven.
- **In de jaarsessie:** het nieuwe jaar met kwartalen en maanden, als ze er nog niet zijn.
- **Bij het weekplan en in de automatische run:** de weekpagina's.
- Ontbreekt er buiten die momenten een maand- of kwartaalpagina, stel dan voor hem aan te maken (in een sessie) of meld het (automatische run).

Naamformaten, relaties en volgorde staan in `references/notion-structuur.md`. Zoek altijd eerst of de pagina al bestaat, op naam én op startdatum.

## Sessies begeleiden

Een sessie gebeurt in de chat. Notion is waar de uitkomst landt.

1. **Openen.** Kijk naar de Status van de periode en van het niveau erboven. Staat de periode al op Gepland, zeg dat de sessie al gedaan is en vraag of er iets bijgesteld moet worden. Lees de voorbereiding (of verzamel dezelfde informatie zonder te schrijven) en zet de kern in de chat: terugblik in een paar regels en de belangrijkste cijfers.
2. **Elke vraag staat in de chat**, genummerd. Een vraag die alleen op de Notion-pagina staat, telt als niet gesteld.
3. **Eén blok per keer.** Zeg welk blok het is, stel de vragen, wacht, vat in twee of drie regels samen, ga door. Vraag niet wat het profiel of Notion al weet; zeg wat je vond en vraag of het klopt.
   **Nooit blokken samenvoegen als een blok een vraag aan de gebruiker heeft**, ook niet om tempo te maken en ook niet als je het antwoord denkt te kunnen afleiden. Focus, prioriteiten, Bewust niet doen en doelen zijn keuzes van de gebruiker: stel eerst de vraag, en geef je afleiding pas daarna als voorzet. Samenvoegen mag alleen bij blokken die alleen vastleggen wat al is afgesproken.
4. **Spreektaal.** De gebruiker antwoordt vaak ingesproken: lang en van de hak op de tak. Jij structureert.
5. **Onduidelijkheden eerst.** Spreken bronnen elkaar tegen (een omzetdoel in Notion en een ander in het profiel), leg dat vóór de blokken voor, met je aanbeveling.
6. **Bestaande doelen vóór nieuwe** (zie `references/doelen.md`).
7. **Terugblik op twee plekken:** in het terugblik-blok van de pagina van de vorige periode (staat het er nog niet, zet het neer volgens "Vaste blokken op de pagina's" in `references/notion-structuur.md`; staat het er wel, aanvullen en nooit overschrijven) en in de toggle "Terugblik {vorige periode}" in de 🤖-callout van de nieuwe periode.
8. **Sparringpartner.** Benoem per blok wat opvalt: een te volle periode, een optimistische prognose, een doel dat nergens aan bijdraagt, te veel bouwen tegelijk, iets terugkerends als doel. Geef een alternatief; de keuze blijft van de gebruiker.
9. **Vastleggen per blok.** Laat precies zien wat je uit dat blok gaat schrijven (velden, doelen, omzetregels, pagina's), vraag akkoord en schrijf na een duidelijk ja meteen weg, vóór het volgende blok. Werk per niveau de 🤖-callout bij (zie `references/notion-structuur.md`) en zet de Status op Gepland (of Actief).
10. **Doorgaan.** Sluit af met de volgende stap in de cascade ("Daarna de kwartaalsessie Q1") en start die direct als de gebruiker dat wil.

Besluiten over het bedrijf die het profiel raken (nieuw aanbod, andere werkuren, een nieuwe klant), stel je voor in het profiel bij te werken. Na akkoord pas je het profiel aan.

