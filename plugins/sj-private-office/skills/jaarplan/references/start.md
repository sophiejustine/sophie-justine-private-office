# Inrichten: Notion klaarzetten

Gebruikt door office-inrichten, nadat het profiel is neergezet (`references/profiel-neerzetten.md`). Het profiel is dan al gevuld met de profielvragen. Hier zet je Notion klaar zodat de planner kan terugrekenen: werkgebieden, aanbod, klanten, met wie je samenwerkt, vaste taken, je geld en periodes. Wat je hier vraagt, gaat naar Notion, niet naar het profiel. Altijd met de gebruiker erbij, nooit in een geplande run. Reken op drie kwartier. Zeg dat aan het begin, en dat stoppen halverwege kan: wat is vastgelegd blijft staan, en de volgende keer ga je verder waar het was.

Per stap: zeggen welke stap het is, een voorstel doen, na akkoord meteen wegschrijven.

## Stap 1: wat er al staat

1. Route bepalen volgens `references/route-bepalen.md`. Zijn Zo werk ik of Mijn week leeg, stel dan eerst de vragen uit `references/profiel-vragen.md` (volledig) en ga daarna door met stap 2. Wil ze nu alleen iets klaarzetten waar haar profiel niet voor nodig is (de databaselinks, de periodes of het dashboard) en het profiel later vullen, dan mag dat: doe alleen dat deel.
2. Staat Instap al in Instellingen en bestaan er periodes, dan is de inrichting al gedaan. Vraag of er iets bij moet (een werkgebied, een klant, een aanbod, iemand met wie ze samenwerkt, een vaste taak, je geld, je leads). Doe dan alleen die stap. Ontbreekt de regel Geld in Instellingen (inrichting van vóór 0.13.0), bied dan stap 6 aan. Ontbreekt de regel Samenwerken, stel dan die ene vraag uit stap 4.

## Stap 2: de databases vinden

1. Zoek de databases volgens `references/notion-structuur.md`: vanuit Weekplanner via de relaties, plus Kostenregels, Tijdlog en CRM. Controleer dat ze bij elkaar horen (via de relaties, meestal onder de pagina Private Office) en dat je niet in een andere set of een oude kopie zit. Ontbreekt Kostenregels, dan maakt stap 6 hem aan. Ontbreekt Tijdlog, dan werkt het dashboard zonder timer. Ontbreekt CRM, dan is er geen blad CRM en staat een klant in de naam van de taak.
2. Laat in een korte tabel zien wat je vond (rol, naam, link). Een rol dubbel of niet gevonden: vraag het.
3. Staan er al periodes, doelen of taken in, dan is de gebruiker al begonnen: vraag of je daarop doorbouwt.
4. Controleer of Taken een datumveld **Afgerond op** heeft. Daarin zetten het dashboard en de planner wanneer iets af is; zonder dat veld lukt afvinken niet. Ontbreekt het, voeg het na akkoord toe als gewoon datumveld, zonder automation.
5. Kijk de weergaven en het veld Aangemaakt in Projecten na volgens "Weergaven nakijken en herstellen" in `references/notion-structuur.md`. Zonder die weergaven kan het dashboard niets lezen.
6. Zet na akkoord de links in Instellingen, Databases. In route Notion is dat ook de test of de koppeling kan schrijven. In route mappen is de eerste area in stap 3 de test. Lukt schrijven niet, leg uit dat de pagina met de koppeling gedeeld moet worden en stop tot dat gelukt is.

## Stap 3: werkgebieden

Werkgebieden zijn de vaste gebieden van het bedrijf. Ze staan in de database Area. Elk doel, project en taak kan eraan hangen.
1. Voorstel: een standaardset (Marketing, Sales, Klanten en levering, Finance, Systemen en operatie, eventueel Persoonlijk), aangepast op wat je in het profiel leest. Route mappen: noem de afdelingen in Areas van de hoofdmap, zodat de namen gelijk kunnen zijn.
2. Hooguit zes tot acht. Een side hustle is één eigen area.
3. Per werkgebied samen één of twee zinnen voor "Uitleg over deze area": wat valt eronder en wat niet. Daarmee koppelt de planner later taken en doelen.
4. Na akkoord: per werkgebied een pagina in Area (Naam, Status Actief, Uitleg ingevuld).
5. Werkt ze voor klanten, spreek dan af welk werkgebied klantwerk is. In het dashboard telt een taak in dat werkgebied als klanttaak. Bij het neerzetten van het dashboard (stap 11) gaan deze werkgebieden mee; komt er later een bij en staat het dashboard er al, werk het daar dan ook bij (`areas` in `references/dashboard.md`).

## Stap 4: aanbod, klanten en samenwerken

1. **Aanbod.** Haal eerst op wat er al is: route mappen met Fundament de aanbodkaarten, anders vraag je wat ze verkoopt. Laat de lijst zien en vraag wat er nu verkocht wordt en wat in aanbouw is (met verwachte livegang). Zet de namen na akkoord als opties in het veld Aanbod van Omzet, met alle bestaande opties erbij (zie `references/techniek.md`). Prijzen en aantallen komen in de eerste sessie op de omzetregels.
2. **Klanten.** Werkt de gebruiker voor klanten (vraag het): zet elke klant als pagina in CRM, met Naam en Relatie op Klant. Kijk eerst of ze er al in staan. Taken voor een klant krijgen de relatie Klanten; leeg is eigen bedrijf. Heeft ze geen CRM en werkt ze voor klanten, zeg dan dat de klant in de naam van de taak komt. Vraag per klant de vaste uren en uurprijs; die gebruik je in de eerste sessie voor de omzetregels. Zet ze niet in het profiel.
3. **Samenwerken.** Vraag één keer: "Werk je met iemand samen die taken van je overneemt, en zo ja, met wie?"
   - **Ja:** zet de namen na akkoord als opties in **Wie pakt dit op** op Taken, met alle bestaande opties erbij. Alleen voornamen, tenzij er twee hetzelfde heten. Haar eigen naam hoeft er niet in: leeg is zijzelf. Ontbreekt het veld, voeg het na akkoord toe (keuzelijst, omschrijving "Alleen als je samenwerkt. Leeg = jijzelf."). Leg in twee zinnen uit wat het doet: taken met een andere naam tellen niet mee in haar uren en worden nooit haar hoofdtaak, en ze ziet ze apart als "bij je team". Zeg erbij dat die persoon er geen bericht van krijgt.
   - **Nee:** laat het veld leeg. Dan staat het niet in beeld op haar taken en ook niet in het dashboard. Verwijder het niet, dan kan ze er later alsnog mee beginnen.
   - Zet het antwoord in Instellingen, Samenwerken (ja of nee). De namen staan alleen in Notion. Vraag het daarna niet opnieuw; "ik werk nu samen met ..." zet het later aan.

## Stap 5: wat terugkomt

Vraag welke taken elke dag, week, maand of jaar terugkomen: hoe vaak, op welke dag, hoe lang, en of het voor een klant is. Werkt ze samen, vraag dan ook of een ander het doet. Een paar voorbeelden helpen (facturen versturen, btw-aangifte, nieuwsbrief, administratie). Maak per taak na akkoord een vaste taak in Taken: Soort Terugkerend, Eenheid, Interval, Dagen, Duur, Area, zo nodig Klanten en Wie pakt dit op, en in Notities een regel als de timing bijzonder is ("in de week van de 1e"). Geen Do-datum; de status blijft de standaard. Iets wat vanzelf loopt en alleen gecontroleerd hoeft te worden krijgt Loopt automatisch. Is een taak niet eenduidig, vraag het. Niets: overslaan, later kan altijd.

## Stap 6: omzetbron en je geld

Elke ondernemer heeft omzetdoelen, dus geld hoort bij de planning. Volg `references/geld.md`. Reken op tien minuten. Zeg vooraf in één zin dat het rekenen en bijhouden is, geen belastingadvies. Profit First en potjes horen er niet bij (zie `references/geld.md`).

1. **Boekhouding.** Vraag of ze Moneybird gebruikt. Zo ja: laat haar de officiële Moneybird-connector in Claude aanzetten (Instellingen, Connectors), en doe één testlezing: de omzet van vorige maand (verkoopfacturen, excl. btw). Laat het bedrag zien en vraag of het klopt. Vraag daarna of ze digitale producten verkoopt via een platform. Plug&Pay: laat haar de Plug&Pay-connector toevoegen (Instellingen, Connectors, custom connector `https://mcp.plugandpay.com/mcp`) en in Plug&Pay onder Instellingen, MCP "Share customer data with MCP tools" aanzetten; doe één testlezing (de verkopen van vorige maand per product) en vraag of het klopt. Dan zie je die verkopen per product uit Plug&Pay en de losse facturen uit de boekhouding, zonder dubbeltelling (zie "Wat er binnenkwam" in `references/omzet.md`). kennis.shop: laat haar de kennis.shop-connector toevoegen (Instellingen, Connectors, custom connector `https://app.kennis.shop/mcp/school`, daarna inloggen met haar kennis.shop-account) en doe dezelfde testlezing. Een ander platform zonder connector: de verkopen komen via de boekhouding binnen als het platform facturen doorzet; zo niet, raad aan dat aan te zetten. Lukt het niet, of gebruikt ze iets anders: handmatig, koppelen kan later. Andere pakketten leg je niet uit. Zet de keuze in Instellingen, Omzetbron ("handmatig" of "Moneybird", met de administratie als er meer zijn, plus het verkoopplatform als dat gekoppeld is: "Moneybird + Plug&Pay" of "Moneybird + kennis.shop"). In Moneybird en het platform schrijf je nooit iets. Met Moneybird kan het dashboard de omzet ook zelf live lezen: dat zet je aan bij het neerzetten (`omzetBron` in `references/dashboard.md`), of meteen als het dashboard er al staat.
2. **Btw.** Draagt ze btw af? Nee bij de kleineondernemersregeling, vrijgesteld werk of een bedrijf buiten Nederland. Bij ja: het tarief, standaard 21%.
3. **Kosten.** Kosten staan altijd in Kostenregels en tellen op in Kosten totaal. Standaard één regel per maand (maandtotaal). Wil ze zien waar het geld heen ging, vaste lasten en wat nog uitgezocht moet worden, dan losse regels (kostenregels).
4. **Vastleggen na akkoord.** Eén overzicht: de regel Geld voor Instellingen, en de velden en databases uit "Velden in Notion" in `references/geld.md` die ze met deze keuzes nodig heeft en die er nog niet zijn. Na een ja: de velden toevoegen, Kostenregels gebruiken (alleen aanmaken als hij ontbreekt, met relatie Maandplanner, en Kosten totaal als rollup), en de regel Geld in Instellingen zetten.
5. **De plek voor het inzicht.** Het dashboard toont elke week in een paar zinnen hoe haar cijfers ervoor staan. Die tekst staat op de pagina Mijn geld. Bestaat die nog niet, maak hem dan in hetzelfde akkoord aan, volgens "Het inzicht op Mijn geld" in `references/geld.md`. Zeg dat ze er zelf nooit hoeft te kijken: ze leest het in haar dashboard.

Alles wat ze nu niet weet: overslaan. "Richt mijn geld in" doet deze stap later opnieuw.

## Stap 7: agenda

Check of de agendakoppeling er is en of de agenda's uit Mijn agenda's te zien zijn. Een agenda die er wel is maar niet in het profiel staat: vraag de rol en zet hem na akkoord in Mijn agenda's. Staat er in het profiel een agenda waarin de planner mag schrijven, leg dan in één zin uit wat dat betekent (bij elk weekplan komen je taken als afspraak met een tijd in die agenda; standaard staan ze alleen in Notion met een dag) en vraag of ze dat echt wil. Zo nee, zet die agenda na akkoord op nee. Zo ja, vraag of je één keer mag testen of schrijven lukt (een afspraak van vijf minuten vandaag na de eindtijd, titel "Test planner", die ze daarna zelf weghaalt). Zet nooit zonder die vraag iets in een agenda. Lukt het niet, zet die agenda op nee (na akkoord) en zeg waarom. Geen agenda: zeg dat de planner met Mijn week rekent en in elke sessie vraagt wat er afwijkt.

## Stap 8: instap

Leg de drie instappunten uit (zie "Instappen" in `references/sessies.md`), met het advies: jaar, minimaal kwartaal. Zit de gebruiker in het laatste kwartaal, dan is het advies: eerst de jaarsessie voor het komende jaar, daarna een korte maandsessie voor de rest van deze maand, die dan al weet waar het nieuwe jaar heen gaat. Wil ze liever eerst de lopende maand plannen, dan mag dat. Zet de keuze in Instellingen, Instap, met de datum en de volgorde.

## Stap 9: periodes

Volgens "Periodes aanmaken" in `references/sessies.md` en de tabel in `references/notion-structuur.md`. Eerst de lijst (namen en datums), na akkoord aanmaken van groot naar klein. De pagina's blijven leeg: alleen de velden. Controleer aan het eind met een fetch of de relaties kloppen.

## Stap 10: ritme en de vaste regel

1. Bevestig de weekafsluiting uit Instellingen (ontbreekt hij: vraag hem en zet hem erin). Leg het ritme in drie regels uit: elke dag even kijken wat je vandaag doet, elke week de weekafsluiting, elke maand de maandsessie (en kwartaal en jaar als die aan de beurt zijn). Ze hoeft geen namen te onthouden: "wat doe ik vandaag" of "plan mijn week" is genoeg. Schiet haar tussendoor iets te binnen, dan zegt ze "zet op mijn lijst: ..." en staat het in Taken. Dat doet de losse skill `taak`, die ze apart toevoegt; staat hij nog niet bij haar skills, zeg dat dan.
2. **De vaste regel.** Zodat Claude in elke chat weet dat plannen via Private Office gaat:
   - Route mappen: stel voor deze regel toe te voegen aan de CLAUDE.md van de afdeling waar het profiel staat (maak die aan als hij er niet is), na akkoord: `Plannen, doelen, taken inplannen en omzet lopen via Private Office. Bij twijfel: begin met private-office. Waar mijn profiel en leerpunten staan, lees je bovenaan Mijn plannerprofiel in Notion.` Zet er geen paden in: die staan alleen in Notion.
   - Route Notion: geef dezelfde zin als tip om in haar eigen instructies voor Claude te zetten (Instellingen in de Claude-app). Daar schrijf je zelf niet.
   - **De regel voor veranderingen.** Geef bij beide routes ook deze zin om in haar eigen instructies voor Claude te zetten (Instellingen in de Claude-app), zodat het in elk gesprek werkt: `Verandert er iets in een project of doel, kijk dan met bijsturen (Private Office) wat dat betekent voor mijn open taken. Geef me één lijst en voer niets door zonder mijn ja.` Leg in één zin uit waarom: zo stapelen oude taken zich niet op als haar plan verandert. Zeg er eerlijk bij dat het alleen werkt in gesprekken waar Private Office en Notion aan staan; de weekafsluiting is het vangnet. Daar schrijf je zelf niet; vraag of het gelukt is en ga door.
3. **Automatische weekrun (optioneel).** Bied één geplande taak aan op de ochtend na de weekafsluiting, met de opdracht "Draai weekplan (automatische run)." Maak hem pas na akkoord en stel voor de eerste run als proefdraai te doen. Route Notion: de run kan altijd draaien. Route mappen: de run moet bij de hoofdmap kunnen.
   - Map op de computer: koppel de hoofdmap aan de taak en zet hem op "Deze computer vereisen". De computer moet dan aan staan met de Claude-app open. Staat hij uit, dan draait de run niet; zeg haar dat geen melding op dat moment betekent dat hij niet is gedraaid.
   - Map ook in Google Drive, met de Drive-koppeling aan en in haar instructies waar de hoofdmap staat: dan hoeft de computer niet aan en laat je "Deze computer vereisen" uit. Controleer het met de proefdraai.
   - Kan de run niet bij het profiel, dan schrijft hij niets en stuurt hij een melding dat hij niet is gelukt (zie "Geplande run zonder profiel" in `references/route-bepalen.md`).

   Zet aan of uit in Instellingen.
4. **Leads (optioneel).** Alleen als er een CRM is. Vraag: "Zal ik je leads voor je bijhouden, uit je mail, je agenda en als je wilt je Instagram?" Ja: volg `references/leadwerkwijze.md`. Het kan ook later, met "richt mijn leads in". Een losse lead doorgeven ("nieuwe lead: Lisa, wil hulp met haar website") werkt altijd, ook zonder dit in te richten.

## Stap 11: dashboard (optioneel)

Bied aan haar dashboard neer te zetten: het laat haar planning uit Notion zien, van vandaag tot het jaar, met het Financebord erbij. Elke koper heeft het; het zit in de plugin. Wil ze het nu, volg dan `references/dashboard.md` (CONFIG invullen, met de werkgebieden uit stap 3 en de omzetbron uit stap 6, neerzetten als haar eigen artifact, daarna leefregels en sfeerbeelden aanbieden). Wil ze het nu niet: overslaan, "zet mijn dashboard neer" kan altijd later. Haar geld hoort ze ook in de weekafsluiting.

## Stap 12: door naar de eerste sessie

Rapport volgens `references/principes.md`. Start daarna geen sessie. Vraag of ze al een planning ergens anders heeft (een andere Notion-database of een andere tool). Zo ja, zet die dan eerst over, zodat de eerste sessie al haar open werk ziet: lees hem, laat zien wat er nog open staat, vraag wat mee moet en zet dat na haar ja in Taken, op Inbox en met alleen een deadline die er al stond. Zoek eerst of een taak er al in staat. De oude lijst blijft staan. Kun je er niet bij, vraag haar dan de lijst in de chat te plakken. Daarna, of als er niets over te zetten is, noem je de eerste sessie van haar instap ("plan mijn jaar", "plan mijn kwartaal" of "plan mijn maand").
