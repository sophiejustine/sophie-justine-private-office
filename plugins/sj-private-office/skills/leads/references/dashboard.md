# Dashboard neerzetten

Gebruikt door office-inrichten, stap 11, en los bij deze zinnen (dezelfde zinnen staan in het dashboard zelf en in de description van office-inrichten; verander je er een, verander hem dan op alle drie de plekken):

| Zin | Wat je doet |
|---|---|
| "zet mijn dashboard neer" | stap 1 en 2 hieronder |
| "werk mijn dashboard bij" | Een nieuwe versie van het dashboard |
| "ik wil iets anders op mijn dashboard", of elke wens over wat ze wil zien, filteren, sorteren of toevoegen | Iets veranderen aan het dashboard |
| "herstel de weergaven van mijn dashboard" | "Weergaven nakijken en herstellen" in `references/notion-structuur.md` |
| "zet mijn kostendatabase in mijn dashboard" | Financebord, vaste lasten |
| "richt mijn geld in", "werk mijn geld bij" | niet hier: stap 6 van `references/start.md` en de geldstap in `references/geld.md`; het dashboard toont deze zinnen alleen |
| "zet mijn Finance-pagina in mijn dashboard" | Financebord, inzicht |
| "zet mijn leefregels op mijn dashboard" | Overzicht, leefregels |
| "zet mijn sfeerbeelden op mijn dashboard" | Overzicht, sfeerbeelden |

Het dashboard hoort bij Private Office en heet naar de gebruiker gewoon "je dashboard": elke koper heeft het. Het is één HTML-bestand en zit in de plugin: `assets/planning-dashboard.html` in de map van office-inrichten, naast SKILL.md. Pas dat bestand zelf nooit aan; wat de gebruiker anders wil, maak je in haar eigen artifact (zie Iets veranderen aan het dashboard). Het leest haar planning live uit Notion en de agenda. Jij vult het blok INSTELLINGEN (de `CONFIG`) met de gegevens van de gebruiker en zet het neer als haar eigen artifact. Alleen met de gebruiker erbij, nooit in een geplande run.

## Wat er al moet staan

- Het bestand. Neem `assets/planning-dashboard.html` uit de map van office-inrichten en maak er een kopie van op een werkplek; je vult alleen de kopie in. Controleer dat het het dashboard is: de titel "Je dashboard · Private Office" en het blok INSTELLINGEN. Werk nooit met een ander bestand en bouw het dashboard nooit zelf na. Kun je het bestand niet openen, dan heeft ze een oudere versie van de plugin: laat haar Private Office bijwerken bij Plugins in Claude en het daarna opnieuw vragen.

- De inrichting is gedaan: de links in Instellingen, Databases van het profiel bestaan (stap 2 van `references/start.md`). Zonder die links: doe eerst stap 2.
- De weergaven kloppen: loop "Weergaven nakijken en herstellen" in `references/notion-structuur.md` na, ook bij het bijwerken naar een nieuwe versie. Het dashboard leest alleen weergaven, zodat het niet meetelt voor de limiet van Notion.
- Taken heeft een datumveld **Later bekeken op**. Daarin onthoudt het dashboard dat ze een taak op Later zette. Ontbreekt het, voeg het na akkoord toe; zonder dat veld onthoudt alleen haar eigen browser het.
- De Notion-connector staat aan. De agendaconnector alleen als er agenda's in Mijn agenda's staan.

## Stap 1: CONFIG invullen

Lees het HTML-bestand en zoek het blok tussen `// ===================== INSTELLINGEN` en `// =================== EINDE INSTELLINGEN`. Verander alleen wat daartussen staat, en alleen de waarden. Laat de opmerkingen staan.

| Sleutel | Waar het vandaan komt |
|---|---|
| `naam` | voornaam uit het profiel; geen naam bekend: vragen, of leeg laten |
| `merk`, `kop` | standaard laten ("Private Office" linksboven, leeg = "Planning dashboard" boven de titel). Alleen op verzoek van de gebruiker haar eigen naam |
| `woord`, `waarden`, `kompasUrl` | leeg laten: het dashboard toont ze niet of heeft ze niet nodig |
| `koers` | leeg laten, of als ze een kern heeft (`BRAND.md`) met de kop Mijn koers: die twee of drie zinnen voorstellen. Ze staan bovenaan Overzicht. In Instellingen op het dashboard kan ze de tekst zelf aanpassen; die keuze geldt in die browser en gaat voor |
| `leefregels`, `sfeer` | bij het neerzetten leeg laten en na het neerzetten aanbieden, zie Overzicht hieronder |
| `logo`, `zijbalkLabel` | standaard laten (geen logo, label "Planning"). Alleen op verzoek: `logo` is een url of data:-uri van een wit logo voor de donkere zijbalk |
| `notion`, `agendaConnector` | de weergavenaam van de connectors zoals ze in Claude heten (meestal "Notion" en "Google Calendar") |
| `agendas` | Mijn agenda's uit het profiel: per agenda `{ id, naam, soort }`. Een agenda met werkblokken krijgt soort "blok", de rest "afspraak". Geen agenda's: `[]` |
| `db.*` | de data source (`collection://...`) van de negen databases uit Instellingen, Databases: jaar, kwartaal, maand, week, doelen, projecten, bigVision, omzet, taken. Alleen een link naar de pagina: fetch hem voor de data source. `kosten` en `tijdlog` zie hieronder; `potjes` en `gewoontes` blijven leeg |
| `links.*` | de Notion-links van dezelfde databases, om de weergaven te vinden |
| `weergaven` | alleen als Open taken, Afgerond of Vervallen bij haar echt anders moet heten: `{ open: "...", klaar: "...", vervallen: "..." }`. Anders weglaten |
| `velden` | standaard laten: `anker` "Hoofdtaak", `klant` "Klanten" (relatie naar CRM), `eigenBedrijf` leeg (geen klant = eigen bedrijf), `wie` "Wie pakt dit op". Kijk in het schema van Taken en Projecten: heeft Taken een vinkje Klaar, zet dan `klaarVinkje` op "Klaar" (anders leeg); heeft Projecten het datumveld Lancering, zet dan `lancering` op true (anders false). Taken moet een datumveld Afgerond op hebben, anders lukt afvinken niet: ontbreekt het, voeg het na akkoord toe. Wijkt het schema af (hernoemd veld), volg het schema |
| `belastingPct` | standaard laten (30): een vuistregel voor wat ze van haar omzet opzij zet, geen berekening van haar belasting. Noemt ze een ander percentage, neem dat over |
| `profitFirst` | leeg laten. Profit First en potjes zitten niet in Private Office |
| `omzetBron` | alleen als Omzetbron in Instellingen Moneybird is en haar verkopen allemaal in Moneybird staan. Zie "Omzet rechtstreeks uit Moneybird". Anders `soort` leeg laten: dan komt alle omzet uit de database Omzet |
| `areas` | haar werkgebieden: elke pagina in Area met Status Actief als `{ id, naam, woorden }`. `id` is het id van de pagina. Bedenk per werkgebied drie tot tien woorden waaraan je een taak herkent, uit de Uitleg van die area (het begin van een woord is genoeg, kleine letters). De volgorde telt: het eerste werkgebied dat past wint, dus zet het meest specifieke bovenaan. Leeg = geen werkgebied op haar taken |
| `areaStandaard` | het id van het werkgebied voor taken waar niets bij past. Leeg = dan blijft het veld leeg |
| `klantenArea` | het id van het werkgebied waar klantwerk onder valt (afgesproken in stap 3 van `references/start.md`). Heeft een taak een werkgebied, dan beslist dat of het een klanttaak is; zonder werkgebied telt een gekoppelde klant. Werkt ze niet voor klanten: leeg |
| `geld` | uit de regel Geld: `btw` (true/false), `btwPct`, `kosten` (maandtotaal of kostenregels). `potjes` en `kostenpotje` leeg laten. Geen regel Geld: `geld` leeg laten; het bord zegt dan "richt mijn geld in" |
| `db.potjes` | leeg laten |
| `db.crm` | de data source van CRM. Leeg = geen blad CRM en geen tegel. Verkoopt ze alleen losse producten zonder gesprekken vooraf, dan mag hij leeg blijven. Velden: zie `references/notion-structuur.md` |
| `crm` | standaard laten: `naam` "CRM" (hoe het blad heet), `stilDagen` 14, `minRedenen` 5, `gedaanViaSkill` false, `velden.profiel` "Instagram", `velden.doorwie` "Doorgestuurd door". Heet een veld bij haar anders, zet dan de echte naam bij `velden` (bron, profiel); `doorwie` is het veld Doorgestuurd door. Heeft ze Wat, Kanaal of Doorgestuurd door niet, zet die op "" |
| `db.tijdlog` | de data source van Tijdlog. Daarmee heeft elke taak op het dag- en weekbord een knop Start/Stop en staat er een balk "Timer loopt"; afvinken stopt een lopende timer. Ontbreekt de database, leeg laten: de timer verdwijnt dan vanzelf |
| `db.ideeen` | alleen als ze de database Ideeën & Beslissingen heeft (uit Out of Office): de data source. Dan verschijnt het tabblad Ideeën. Zie "Tabblad Ideeën". Heeft ze hem niet: leeg |
| `db.content` | alleen als ze een contentdatabase heeft met een datumveld Publicatie en een veld Status: de data source. Dan staat op Overzicht de tegel Posts deze week. De tegel telt op de statussen Published, Scheduled, Inbox en Klaar om in te plannen (Discarded telt niet mee). Heeft ze hem niet of heten de statussen anders: leeg |
| `db.gewoontes` | leeg laten: het doelenbord werkt zonder gewoontes |
| `db.kosten`, `links.kosten` | de data source en link van Kostenregels (altijd, als de database er is). Vaste lasten verschijnen vanzelf zodra er regels met Betaalritme zijn |
| `links.finance` | de link van de pagina Mijn geld (Instellingen, Databases), voor het blok Zo staan je cijfers ervoor. Bestaat de pagina nog niet, dan maakt stap 6 van de inrichting of de geldstap hem aan; zet de link er dan alsnog in |
| `aanbodKleuren`, `omslagen` | leeg laten: elk aanbod krijgt vanzelf een vaste kleur en elk doel een band met een icoon. Kleuren alleen invullen als ze dezelfde wil als in Notion, per aanbod `"Naam": "blue"` |
| `agent`, `agents` | standaard laten: zo heten de AI-agents in de uitleg bij lege blokken |
| `werkweek` | uit Mijn week in het profiel: `dagen` zijn de dagen waarop ze werkt (`"ma"` t/m `"zo"`), `einde` is het hele uur waarop ze meestal stopt. Daarmee rekent Week uit of haar taken passen. Staat het er niet: standaard laten (maandag t/m vrijdag, tot 17 uur) |
| `uren` | standaard true: tijd bij taken en in Week. Wil ze geen uren zien, zet dan false: ze ziet alleen aantallen taken, de timer blijft werken |
| `takenTab`, `menuKort` | standaard true laten: het tabblad Taken, en onder Planning de twee pagina's Dag en week en Maand tot jaar. Op verzoek false: geen tabblad Taken, of vijf losse pagina's |
| `start` | standaard leeg: het dashboard opent op Overzicht. Wil ze met iets anders beginnen: "taken", "dag" of "week" |
| `ligt` | standaard laten: een taak zonder dag komt na 14 dagen terug, na Later 28 dagen rust, drie per week |
| `eigen` | altijd leeg laten (`{}`). Dit is voor de maker van het dashboard; de koperversie heeft die onderdelen niet |
| `omzetSplitsing` | staat op Finance, zoom Jaar. Standaard uit. Alleen aanzetten als de gebruiker zowel klantwerk als eigen producten verkoopt en dat wil zien: vul dan de Aanbod-opties per groep |

Nooit gegevens van iemand anders invullen, ook niet als voorbeeld. Laat de gebruiker in een korte tabel zien wat je invult (sleutel, waarde in gewone taal) en schrijf het pas na akkoord.

## Stap 2: neerzetten als artifact

1. Maak met de artifact-tool een nieuw artifact van het ingevulde bestand, titel "Je dashboard · Private Office". Het artifact is privé van de gebruiker.
2. Geef het artifact daarna toegang tot de connectors (declare capabilities, `mcp`), zo klein mogelijk:
   - `Notion`: notion-query-data-sources, notion-fetch, notion-update-page, notion-create-pages
   - de agendaconnector: list_events (alleen met agenda's)
   - `Moneybird`: profit_loss_report, list_ledger_accounts, list_invoices (alleen met `omzetBron.soort` op "moneybird"; meer mag het dashboard daar niet)
   - `sample` (voor het voorstel bij het plannen van de week en voor voorstellen voor een volgende taak)
   Gebruik als servernaam precies de weergavenaam uit `notion`, `agendaConnector` en `omzetBron.connector`.
3. Schrijf de link van het artifact in het profiel onder Instellingen, regel Dashboard (staat die regel er niet, voeg hem toe). Zo vind je het dashboard later terug.
4. Geef de link. Bij het eerste openen vraagt Claude of het dashboard Notion (en de agenda en Moneybird) mag gebruiken: dat moet ze toestaan.
5. Is de artifact-tool hier niet beschikbaar, dan kun je geen werkend dashboard neerzetten: een los HTML-bestand krijgt geen toegang tot Notion en toont alleen "Koppel je Notion en agenda". Zeg dat eerlijk, en vraag haar het opnieuw te proberen in de Claude-app of op claude.ai, met de plugin aan. Geef geen bestand als download.

Vraag na het openen of ze haar periodes en taken ziet. Ziet ze "Je dashboard is nog niet gekoppeld", dan ontbreekt `db.taken` of `db.jaar`. Ziet ze bovenaan een melding over een weergave, kijk de weergaven dan na. Ziet ze een andere foutmelding over Notion, dan heeft het artifact geen toestemming of klopt de connectornaam niet.

## Overzicht

Het dashboard opent op het blad Overzicht (of op het blad uit `start`), bewust rustig: haar koers, het omzetdoel en het doel van dit kwartaal bovenaan, een paar tegels (omzet van deze maand, CRM of de pijplijn, wat nog binnen te halen is, afspraken van vandaag, werk zonder doel), de lopende en stilgevallen projecten, de komende zeven dagen, en daaronder de leefregels en de sfeerbeelden. De tegels vullen zich na de jaarsessie en de maandsessies. Zonder jaarplan staat er alleen dat het jaar aan de beurt is.

**Instellingen in het dashboard.** Met het tandwiel past ze zelf haar koers aan, kiest ze de achtergrond van haar banners (een sfeerfoto, een kleur of een eigen foto), en vindt ze de vervallen taken terug, met de reden en een knop om ze terug te zetten. Die keuzes blijven in die browser; op een ander apparaat kiest ze opnieuw. Thema's en lettertypes zijn er niet.

Leefregels en sfeerbeelden staan niet in Notion maar in CONFIG. Bied ze na het neerzetten één keer aan, en los bij de zinnen in de tabel bovenaan. Daarna altijd als nieuwe versie van hetzelfde artifact (zie Een nieuwe versie van het dashboard: CONFIG uit het artifact lezen, alleen deze sleutel veranderen, publiceren).

**Leefregels.** Lees Zo werk ik in het profiel, vooral Mijn planningsregels en Vrij en rustig. Stel er drie tot vijf voor, elk één korte zin in haar eigen woorden, zo dicht mogelijk bij wat er staat. Verzin geen regels die er niet staan. Staat er niets bruikbaars, vraag haar dan welke regels ze elke dag wil zien. Laat de lijst zien, schrijf na akkoord in `leefregels` (een lijst van zinnen). Verandert ze later Zo werk ik, dan verandert het dashboard niet vanzelf: dan zegt ze de zin opnieuw.

**Sfeerbeelden.** Vraag haar drie tot zes eigen foto's in de chat te zetten (waar ze het voor doet: vrije tijd, een plek, de mensen om wie het gaat), met per foto een kort label van een paar woorden. Alleen foto's van haarzelf of waar ze de rechten van heeft; zoek of maak er geen. Een artifact laadt geen losse links, dus elke foto gaat als data:-uri in `sfeer`: `{ src: "data:image/jpeg;base64,...", label: "..." }`. Maak elke foto eerst klein (liggend, ongeveer 800 pixels breed, jpeg, zo dat hij onder 150 kB blijft), anders wordt het dashboard traag. Kun je niet verkleinen, neem dan alleen foto's die al onder 300 kB zijn en zeg welke je overslaat. Laat de labels zien en schrijf na akkoord.

## Taken

Alles wat openstaat in één lijst: te laat, gepland, zonder dag en op Wacht. Bij elke taak staat het project, of zonder project het doel. Met Vervallen haalt ze een taak weg die niet meer hoeft; hij blijft terug te zetten bij Instellingen. Werkt ze met anderen (Wie pakt dit op), dan kiest ze hier per persoon.

**Deze liggen al even.** Per week drie taken die langer dan twee weken geen dag hebben, of op Wacht staan. Ze geeft een dag, kiest Later (vier weken rust, in Later bekeken op) of laat de taak vervallen. Er wordt niets vanzelf ingepland of weggehaald.

## De week plannen in het dashboard

**Klopt je week?** Op Week staat of haar taken passen in de tijd die overblijft na haar afspraken, en hoe dat zich verhoudt tot wat ze de laatste weken afkreeg. Dat werkt ook zonder weekplan. Het dashboard rekent met een vast deel van de werkdag uit `werkweek`; het weekplan in de chat rekent met de buffer uit haar profiel. De uitkomsten kunnen dus iets verschillen. Doel van de week en Bewust niet doen staan niet als blok op Week.


Op het weekbord staat Plan week. Daarmee doet ze de week in vijf stappen: terugblik op de vorige week, een paar vragen, een voorstel per dag en vastleggen. Het dashboard zet de weekpagina, de Do-datums, de vaste taken van die week en de terugblik in Notion, in dezelfde vorm als het weekplan in de chat. Taken van een ander plant het niet in; een vaste taak van een ander zet het wel klaar, met de naam erbij. Er staat niets in Notion voordat ze op vastleggen klikt.

Jaar, kwartaal en maand doet ze in een chat; het dashboard geeft de zin om mee te beginnen. Is er nog geen maandplan, dan zegt het dat eerst.

Op Jaar staan de vier kwartalen naast elkaar: waar elk kwartaal om draait (Kwartaalfocus), de vrije weken (Vrije weken) en de winst tot nu naast het Winstdoel. Dat blok verschijnt zodra een van die velden gevuld is; de jaarsessie vult ze. De winst tot nu staat er alleen als er kosten in Kostenregels staan.

Op Kwartaal staan bovenaan de omzet, het resultaat (omzet min kosten, alleen met `db.kosten`) en hoeveel kwartaaldoelen behaald zijn. Daaronder één regel die openklapt, met de drie prioriteiten (uit de callout "Kwartaal prioriteiten." op de kwartaalpagina), Bewust niet doen en Vrije weken. De kwartaaldoelen zijn regels die openklappen, met eronder bij welk hoofddoel ze horen ("Hoort bij ...") als dat er is. Maand heeft dezelfde strook met Prioriteiten en Bewust niet doen, Jaar met Bewust niet doen dit jaar. Is alles leeg, dan staat de strook er niet. Ververs haalt op wat net is vastgelegd.

Op Doelen staan subdoelen dichtgeklapt onder hun hoofddoel, achter een knopje met het aantal. Werkt de gebruiker in het dashboard de stand van een subdoel bij, dan telt het hoofddoel vanzelf mee als ze hetzelfde tellen. In een gesprek doe jij dat volgens `references/doelen.md`, "Stand bijwerken".

## Projecten

Projecten staan standaard per doel bij elkaar, met een ring voor wat er al klaar is. Een project zonder doel staat onderaan; daar kiest ze zelf het doel. Per project ziet ze hoelang het loopt, of het uitloopt (Project Datum tegenover Eerst gepland) en of het stilligt. Ze kiest zelf tussen per doel, kaarten en een lijst. Doelen en het jaar staan op kaarten. Links naar Notion staan er niet op: alles is in het dashboard aan te passen.

## Timer

Met `db.tijdlog` heeft elke taak een groene knop Start. Zolang de timer loopt, zweeft er een balk in beeld met de tijd en Stop, op elk blad en ook op haar telefoon.

## CRM: leads en klanten

Alleen met `db.crm`. De database bewaart feiten, het dashboard rekent uit wie vandaag aan de beurt is, wie warm is en wat blijft liggen.

- **Tabbladen:** een overzicht, de kansen, de klanten en de cijfers. Bovenaan staat wie op haar wacht.
- **Aan de beurt:** iedereen, ook klanten, met een volgende actie voor vandaag of eerder. Gedaan zet het contact op vandaag en vraagt meteen naar de volgende stap. **Kies actie** geeft de rest: opvolgen of verzetten, later weer laten terugkomen, verkocht of wordt niks.
- **Blijft liggen:** een warme of lauwe kans zonder afspraak, waarvan de actiedatum voorbij is, of zonder geplande actie en langer dan 14 dagen stil (zelf aan te passen op het blad).
- **Verkocht:** vraagt bedrag, datum en aanbod, maakt een omzetregel met status Gepland en zet de lead op Klant. Staat het bedrag al in Omzet, dan vinkt ze dat aan en komt er geen dubbele regel.
- **Wordt niks:** vraagt met één klik waarom. Een lead gaat naar Verloren, een klant blijft klant met Kans op Niet nu. Ze vindt ze terug onder Wordt niks en kan ze terugzetten.
- **Waar ze vandaan komen:** per bron hoeveel leads en klanten. Kiest ze bij Bron/kanaal de optie Referral (die naam ligt vast), dan vraagt het dashboard door wie; dat komt in Doorgestuurd door, en ze ziet per persoon wat het opleverde.
- **Prognose:** een open kans telt nooit mee in de prognose. Het verwachte bedrag staat er los onder als "kan erbij komen", tot het verkocht is.

## Tabblad Ideeën

Alleen als `db.ideeen` gevuld is. Ze vangt er ideeën en besluiten, en maakt van een idee een project of een taak. Er wordt nooit iets verwijderd.

- **Velden die nodig zijn:** Naam, Type (Idee, Besluit), Status (Inbox, Onderzoeken, Opgepakt, Doorgevoerd, Afgewezen, Someday), Categorie, Topic (meerkeuze), Notities, Bron URL, Mail link, Aangemaakt (created time), Opgepakt in (url) en Later bekeken op (datum). Een emoji voor een keuze mag.
- **Controleer het schema vóór het neerzetten.** Ontbreken Opgepakt in, Later bekeken op of Aangemaakt, leg uit waar ze voor zijn (de link naar het project of de taak, en wanneer ze een idee voor later terugzag) en voeg ze na akkoord toe. Verander verder niets aan die database, want de skills van Out of Office gebruiken hem ook.
- Er moet één tabel of lijst zonder filter zijn, anders leest het dashboard niets. Ontbreekt die, maak hem na akkoord. Hetzelfde geldt voor de contentdatabase.
- `sample` geeft op dit tabblad advies: project of taak. Zonder die toestemming kiest ze zelf.

## Bij je team

Alleen als er in Wie pakt dit op een naam staat die niet haar eigen naam is (`naam` in CONFIG). Er is niets aan te zetten: zonder namen ziet ze er niets van.

- Taken van een ander staan niet in de lijsten, uren en tellingen van het dag- en weekbord en worden nooit de hoofdtaak.
- Ze staan in het dichtgeklapte blok **Bij je team**, onderaan het dag- en weekbord, met de naam op elke taak en een filter per persoon zodra er meer dan één naam is. Afvinken en verplaatsen kan daar gewoon.
- Onder een project staan ze tussen de andere taken, met de naam erbij. Bij de voortgang van een project of doel tellen ze mee: het werk is af, wie het ook deed.
- `naam` moet kloppen: staat haar eigen naam als keuze in Wie pakt dit op, dan herkent het dashboard die taken daaraan als van haarzelf.
- Op het tabblad Taken staat iedereen, met een keuze per persoon.
- Er is geen eigen dashboard per teamlid.

## Financebord

Het Financebord heeft drie tabbladen (Overzicht, Omzet, Kosten) en laat een jaar, een kwartaal of een maand zien. Kosten, btw en wat gepland staat komen uit Notion (zie `references/geld.md`). Wat binnen is komt uit de database Omzet, of rechtstreeks uit Moneybird als ze dat gebruikt. Een leeg veld toont het bord nooit als € 0: dan verbergt het een bedrag of zegt het in één regel wat er nodig is.

- **Altijd:** omzet tegenover het doel per maand, kwartaal en jaar, kosten en resultaat uit Kostenregels (Kosten totaal telt ze op).
- **Btw en nog te ontvangen:** uit Btw af te dragen op de maandpagina's en het vinkje Openstaand op de omzetregels. Alleen zichtbaar als die gevuld zijn (bij btw nee nooit).
- **Waar je geld heen ging, vaste lasten en nog uitzoeken:** uit Kostenregels. Bij maandtotaal staat er per maand één regel; dan zijn die blokken klein, en dat is goed.
- **Zo staan je cijfers ervoor:** de callout "Claude · financieel inzicht" op Mijn geld, die de geldstap in de weekafsluiting schrijft (zie "Het inzicht op Mijn geld" in `references/geld.md`). Zet bij het neerzetten `links.finance` op die pagina. Geen callout of geen link: dan staat het blok er niet.

Er zijn geen moduleschakelaars voor Finance: elk onderdeel verschijnt zodra de velden gevuld zijn, en zegt anders in één regel wat er nodig is of blijft weg.

**Omzet rechtstreeks uit Moneybird.** Zonder Moneybird blijft `omzetBron.soort` leeg en werkt alles uit de database Omzet. Met Moneybird:

1. Aanzetten kan alleen als al haar omzet als factuur in Moneybird staat. Heeft ze een verkoopplatform waarvan de orders daar niet in komen, laat `soort` dan leeg: anders mist ze die omzet.
2. Heeft ze meer dan één administratie in Moneybird, controleer dan bij de eerste keer of de cijfers van de goede zijn. Zo niet: `soort` leeg laten.
3. Zet `soort` op "moneybird" en `connector` op de weergavenaam van de connector.
4. Moneybird telt per omzetcategorie, haar planning per aanbod. Lees de categorieën (`list_ledger_accounts`, soort omzet), leg ze naast de opties van Aanbod en stel de koppeling voor in `aanbod`, bijvoorbeeld `{ "Coaching": "Diensten" }`. Wat dezelfde naam heeft, hoeft er niet in.
5. `eigenProducten` alleen vullen als `omzetSplitsing` aan staat: de categorieën die eigen product zijn.
6. Vergelijk na het neerzetten de omzet van vorige maand met Moneybird. Klopt het niet, zet `soort` terug op leeg en zeg waarom.

Het dashboard leest dan ook wat er nog openstaat. Een geplande regel krimpt met wat er in die maand en categorie gefactureerd is, dus niets telt dubbel. Geeft Moneybird geen antwoord, dan zegt het dashboard dat en rekent het zolang met Notion. Het schrijft nooit in Moneybird.

Kiest de gebruiker later een andere omzetbron, werk dan `omzetBron` bij en geef het artifact ook de rechten op Moneybird uit stap 2. Kiest de gebruiker later een andere kostenbron (stap 6 van `references/start.md`), werk dan ook `geld` en `db.kosten` in het artifact bij, als nieuwe versie van hetzelfde artifact.

## Iets veranderen aan het dashboard

De gebruiker werkt in het dashboard en hoeft Notion nooit te openen. Vraagt ze om iets nieuws of iets anders (een blok, een lijst, een filter, een volgorde, een knop), dan maak je dat in het dashboard, ook als ze "weergave" of "view" zegt. Maak er nooit een weergave, pagina of dashboard in Notion voor en verwijs haar er niet naartoe.

1. **Kijk of het er al is.** Veel zit er al in, met een filter, een tegel of het tandwiel. Dan wijs je dat aan en verander je niets.
2. **Kijk of de gegevens er zijn.** Het dashboard heeft alle regels uit de weergaven in `references/notion-structuur.md` en filtert en sorteert zelf. Meestal hoeft er in Notion dus niets bij.
3. **Alleen als de gegevens ontbreken** (een nieuw veld, een soort regels die geen weergave ophaalt) komt er in Notion iets bij: het kleinste wat nodig is, na akkoord, en in dezelfde beurt zichtbaar en te bewerken in het dashboard. Het is een bron voor het dashboard, geen plek waar ze moet kijken. Het filter van Open taken en Afgerond verander je hiervoor nooit: maak een aparte weergave. Lees ook die weergave in view mode, nooit met een losse query.
4. **Leg het voor.** Zeg in één of twee zinnen wat ze straks ziet en waar. Bouw het na akkoord in haar eigen artifact: lees het hele bestand, verander alleen wat nodig is en publiceer een nieuwe versie van hetzelfde artifact, zodat de link blijft werken.
5. **Zet het tussen merktekens**, in elke taal van het bestand: `EIGEN AANPASSING: [korte naam]` erboven en `EINDE EIGEN AANPASSING` eronder, als commentaar.
6. **Schrijf het op.** Eén regel in het profiel onder Instellingen, Eigen aanpassingen dashboard (staat die regel er niet, voeg hem toe): de datum, de korte naam, wat ze wilde in haar eigen woorden, en welk veld of welke weergave erbij kwam. Zonder die regel is de aanpassing weg bij de volgende versie.
7. Vraag haar te kijken of het klopt.

Kan het echt niet in het dashboard, zeg dat dan en waarom. Bied geen omweg via Notion aan.

## Een nieuwe versie van het dashboard

De gebruiker zegt "werk mijn dashboard bij", meestal na een nieuwe versie van de plugin. Zoek eerst haar bestaande artifact: de link onder Instellingen, regel Dashboard in het profiel. Staat die er niet, zoek dan in haar artifacts op de titel "Je dashboard · Private Office". Vind je er meer dan één of geen, vraag haar de link (rechtsboven in het dashboard, delen of kopiëren). Zet nooit een tweede dashboard neer als er al een is.

Het nieuwe bestand is `assets/planning-dashboard.html` uit de plugin, nadat ze de plugin heeft bijgewerkt (Update). Maak er een kopie van, lees eerst de CONFIG uit het artifact van de gebruiker, zet die waarden over in de kopie en publiceer het als nieuwe versie van hetzelfde artifact, zodat de link blijft werken.

**Sleutels die nieuw of weg zijn.** Een nieuwe sleutel krijgt zijn standaard. Komt ze van 0.35.0 of ouder, vul dan ook in, na akkoord: `areas`, `areaStandaard`, `klantenArea` en, met Moneybird, `omzetBron`. Komt ze van 0.38.0 of ouder, vul dan ook `werkweek` in vanuit Mijn week, vraag of ze uren wil zien (`uren`), en kijk of Taken het veld Later bekeken op heeft. Heeft haar CRM nog geen veld Doorgestuurd door, stel dan voor het toe te voegen (tekst), of zet `crm.velden.doorwie` op "". `stijl` bestaat niet meer: niet overzetten. Kijk ook of het artifact alle rechten uit stap 2 heeft.

**Eigen aanpassingen gaan mee.** Zoek vóór het publiceren in haar artifact op `EIGEN AANPASSING` en lees de regel Eigen aanpassingen dashboard in het profiel. Zet elke aanpassing over in de kopie. Zit het intussen standaard in het dashboard, laat haar eigen versie dan weg. Past de code niet meer, bouw hem dan opnieuw vanuit haar wens in het profiel. Vertel vóór het publiceren in een korte lijst wat meegaat, wat nu standaard is en wat niet lukte, en publiceer pas na akkoord als er iets wegvalt.
