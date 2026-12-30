# Omzet: doel, prognose en wat er binnenkwam

Gedeeld onderdeel van de jaar-, kwartaal- en maandsessie. Een omzetdoel is pas een plan als je kunt zeggen welk aanbod het oplevert, hoeveel stuks en tegen welke prijs. Anders is het een wens.

## De Omzet-database

Eén regel per verwachte of binnengekomen inkomstenstroom. Velden in `references/notion-structuur.md`. Belangrijk:
- **Status** Gepland, Binnen of Vervallen. Bedrag prognose telt alles behalve Vervallen; Bedrag binnen telt alleen Binnen. Die twee zijn formules, je zet ze niet zelf.
- **Prijs aanbod × Aantal verkopen** is het bedrag (leeg aantal = 1). Bij uren: uurprijs als prijs, aantal uren als aantal. Bij een eenmalige deal zonder uren: het hele bedrag als prijs. Bij een abonnement (een vast bedrag per maand, zoals een pakket of retainer): Soort Abonnement, het maandbedrag als prijs, aantal 1, één regel per klant per maand.
- **Jaar, Kwartaal, Maand**: relaties naar de planningspagina's. Daar tellen de rollups Omzet gepland en Omzet binnen op. Vul Jaar altijd in (als er een jaarpagina is), plus Kwartaal en Maand waar dat hoort.
- **Factuurnummer**: gevuld bij regels op Binnen. Zo telt niets dubbel.
- **Openstaand** (vinkje): de factuur is verstuurd maar nog niet betaald. De regel staat dan al op Binnen, want het is omzet van die maand; het vinkje zegt dat het geld er nog niet is. Ontbreekt het vinkje, werk dan alleen met betaalde facturen.
- Fetch altijd eerst het schema: de gebruiker kan veldnamen of aanbodopties hebben aangepast.

## Hoe grof of fijn per niveau

- **Omzetdoel van het jaar.** Komt uit de jaarsessie: winstdoel plus verwachte kosten (blok 5 in `references/jaar.md`). Verandert een van die twee later, reken het omzetdoel dan opnieuw uit en leg het voor.
- **Jaar: één regel per aanbod voor het hele jaar.** Aanbod, Soort, prijs per stuk, aantal, Status Gepland, Datum = de periode waarin het verkocht wordt (heel het jaar, of vanaf livegang), relatie Jaar, Kwartaal en Maand leeg. Klantwerk ook één regel per aanbod, maar reken met de echte bedragen per klant (uren × uurprijs per klant, zoals afgesproken bij de inrichting of in de sessie), nooit met een gemiddelde. Zet "(nog in te plannen)" in de naam ("Online training 2027 (nog in te plannen)").
- **Kwartaal: het kwartaaldeel kiezen.** Stel per aanbod voor welk deel van de jaarregel in dit kwartaal valt, met wat vorig kwartaal binnenkwam. Na akkoord maak je per aanbod een kwartaalregel (relaties Jaar en Kwartaal, ook "(nog in te plannen)" in de naam) en verlaag je het aantal op de jaarregel met hetzelfde, zodat het jaartotaal gelijk blijft. Schuif de startdatum van de jaarregel op naar het begin van het volgende kwartaal. Jaarregel op nul: Vervallen.
- **Maand: specifiek.** Stel per aanbod het maanddeel van de kwartaalregel voor. Na akkoord gaat dat deel naar maandregels (relaties Jaar, Kwartaal en Maand) en schuift de startdatum van de kwartaalregel op naar de volgende maand. Maandregels zijn specifiek, zodat de gebruiker per regel ziet wat binnen is:
  - klantwerk: één regel per klant, uren als aantal en de uurprijs als prijs ("Coaching januari · Klant A (4 u)");
  - abonnementen: één regel per klant met Soort Abonnement, het maandbedrag als prijs en het aantal maanden als aantal; per maand één regel met aantal 1;
  - producten: met aantallen (10 × €97), geen losse bedragen;
  - uren op een half uur, producten in hele stuks. Blijft er bij het verdelen een los stuk over, dan gaat dat naar het laatste kwartaal of de laatste maand.
- **Instap op kwartaal:** er is geen jaarregel. Maak direct kwartaalregels per aanbod (zonder Jaar als er geen jaarpagina is met doelen; wel Jaar als de lege jaarpagina bestaat, zodat de rollup klopt).
- **Instap op maand:** er zijn geen jaar- en kwartaalregels. Maak direct maandregels.
- **Wat niet gehaald is, gaat terug.** Blijft een kwartaal- of maandregel achter, vraag dan in de volgende sessie: terug naar de regel erboven, doorschuiven naar de volgende periode, of Vervallen.
- **Omzetdoel in het veld.** Elke sessie zet het afgesproken omzetdoel in het veld Omzetdoel van de eigen pagina, en op de pagina's eronder die al bestaan (kwartaalsessie: de drie maanden). Alleen in de callout noemen is niet genoeg: de voortgang rekent met het veld.
- Aanbod dat nog niet als optie in Aanbod staat, voeg je pas na akkoord toe.
- Aanbod in ontwikkeling tel je pas mee vanaf de maand waarin het live gaat, en je zegt erbij dat het van de bouw afhangt.

## Werkwijze in een sessie

1. **Wat staat er al?** Tel per aanbod de regels in de periode: gepland, binnen, vervallen. Zet ernaast het omzetdoel. Het verschil is het gat.
   **Wijkt de prijs af** van de regel erboven (een lanceerprijs, actie, korting of nieuwe prijs), meld dat meteen, vóór je regels voorstelt: de prijs op de bovenliggende regel, de nieuwe prijs, en wat dat in euro's scheelt voor de maand, het kwartaal en het jaar. Laat kiezen: het aantal verkopen verhogen zodat het doel blijft staan, het doel bijstellen, of het verschil bewust accepteren. Schuif deze keuze nooit door naar een volgende sessie, ook niet als hij een hoger niveau raakt: dan pas je na akkoord de regel erboven en het Omzetdoel op die pagina hier al aan.
2. **Vaste basis eerst.** Terugkerende omzet (vaste klanten, abonnementen, retainers) is het meest voorspelbaar. Loop die per klant na: loopt het door, verandert het aantal uren?
3. **Dan het schaalbare aanbod.** Per product: prijs × realistisch aantal. Is Moneybird of een verkoopplatform gekoppeld, haal dan zelf op hoeveel er per aanbod verkocht is in dezelfde periode vorig jaar en in de vorige periode (verkoopfacturen, gekoppeld aan aanbod zoals bij "Verwerken" hieronder), en zet dat naast elk aanbod voordat je een aantal voorstelt. Zonder koppeling: vraag het. Vraag daarna wat er nu anders is (een lancering, een actie, een nieuwe salespagina). Een verkoopdoel zonder activiteit erachter is geen prognose.
4. **Het gat benoemen.** Past de prognose niet op het doel, laat drie opties zien: doel bijstellen, een extra verkoopactie plannen, of bewust accepteren dat deze periode lager uitvalt en waarom.
5. **Toetsen aan tijd.** Uren-omzet kost agenda. Tel de verkochte uren per week op en leg ze naast de werkuren en grenzen uit het profiel. Blijft er te weinig over voor het eigen aanbod dat de prognose moet dragen, zeg dat met het getal.
6. **Vastleggen na akkoord.** Tabel met de regels die je aanmaakt of wijzigt (naam, aanbod, soort, prijs, aantal, datum, status Gepland) en het omzetdoel. Schrijf pas na een duidelijk ja. Reken elk totaal na op de regels uit de weergave van Omzet voordat je het in een callout zet.

Regels op Binnen of Vervallen pas je nooit meer aan: dat is administratie van wat al gebeurd is. Eén uitzondering: het vinkje Openstaand gaat eraf zodra de factuur betaald is.

## Wat er binnenkwam

Twee varianten, de keuze staat in het profiel (Instellingen, Omzetbron). Standaard in de maandsessie (blok terugkijken), en ook als de gebruiker vraagt "wat is er binnengekomen?".

**Handmatig.** Vraag wat er de afgelopen maand binnenkwam: noemen, of een overzicht uit de boekhouding plakken. Ga dan verder met "Verwerken".

**Gekoppelde boekhouding** (Moneybird via de officiële connector in Claude, zie "Moneybird lezen" in `references/geld.md`). Haal de verstuurde facturen van de periode op (factuurnummer, datum, klant, bedrag exclusief btw, omschrijving, betaald of niet). Kijk ook of regels die nog op Openstaand staan intussen betaald zijn. Alleen lezen; in de boekhouding schrijf je nooit iets. Lukt het niet, zeg dat en val terug op handmatig.

**Verkoopplatform erbij** (Plug&Pay of kennis.shop via hun eigen Claude-connector, zie "Plug&Pay lezen" en "kennis.shop lezen" in `references/geld.md`). Wie digitale producten via zo'n platform verkoopt, ziet die verkopen per product uit het platform, en de losse facturen (klantwerk, abonnementen die ze zelf factureert) uit de boekhouding. Haal uit het platform de betaalde orders van de periode op (ordernummer, datum, product, bedrag exclusief btw). Alleen lezen.
- **Nooit dubbel.** Plug&Pay en kennis.shop zetten hun orders vaak ook als factuur in de boekhouding. Is het platform gekoppeld, dan tel je in de boekhouding alleen facturen die niet uit het platform komen. Een factuur komt uit het platform als hij hoort bij een order met dezelfde klant, hetzelfde bedrag en dezelfde of de volgende dag, of als het ordernummer in de factuur staat. Twijfel: voorleggen, niet meetellen.
- Als ordernummer gebruik je "PP-{ordernummer}" (Plug&Pay) of "KS-{ordernummer}" (kennis.shop) in het veld Factuurnummer, zodat het controleren op dubbel ook voor orders werkt.
- Werkt het platform niet (geen toegang, klantgegevens niet gedeeld), zeg dat in één zin en lees die maand alles uit de boekhouding.
- Een ander verkoopplatform met een eigen Claude-connector werkt op dezelfde manier. Zonder connector komen de verkopen via de boekhouding binnen.

**Verwerken.** Altijd in deze volgorde:
1. **Al verwerkt?** Zoek of het factuurnummer al bij een omzetregel staat (ook in een lijst in het veld). Zo ja: overslaan, behalve als Openstaand nog aan staat en de factuur betaald is: dan gaat alleen het vinkje eraf.
2. **Bij welk aanbod?** Koppel de factuur aan een aanbod op omschrijving, klant en bedrag. Duidelijk: invullen. Twijfel: voorleggen.
3. **Bestaande geplande regel eerst.** Zoek de geplande regel van dat aanbod in die maand.
   - Klantwerk (één regel per klant per maand): zet die regel op Binnen, met het echte aantal uren en het factuurnummer. Wijkt het bedrag af, pas aantal of prijs aan zodat het klopt, en noem het verschil.
   - Producten (één regel met een aantal): zet de verkopen op één regel "{aanbod} {maand} · binnen" (aanmaken als hij er nog niet is: Status Binnen, zelfde prijs, relaties Jaar, Kwartaal en Maand) en verhoog daar het aantal; zet de factuurnummers erbij, gescheiden door komma's. Verlaag het aantal op de geplande regel met hetzelfde, zodat de prognose gelijk blijft en niets dubbel telt. Wordt de geplande regel nul, zet hem op Vervallen.
   - Nog niet betaald: zet bij die regel ook het vinkje Openstaand aan. Zou de factuur op een gedeelde regel met andere verkopen komen, geef hem dan een eigen regel, want het vinkje geldt voor de hele regel.
   - Geen geplande regel voor dit aanbod in deze maand: maak een nieuwe regel op Binnen en zeg dat het ongepland binnenkwam.
4. **Voorleggen.** Eén tabel: factuur, aanbod, welke regel je bijwerkt of aanmaakt, en wat er verandert. Na akkoord schrijven.
5. **Aan het eind van de maand:** wat nog op Gepland staat voor een maand die voorbij is, is niet binnengekomen. Vraag per regel: Vervallen, of doorschuiven naar de nieuwe maand (nieuwe datum en relatie Maand). Stilletjes laten staan telt als niet gekozen.

## Toon

Rekenen is feitelijk, de keuze is van de gebruiker. Wees eerlijk als een prognose optimistisch is ("je verkocht er vorig kwartaal twee, nu staan er tien gepland: wat maakt het verschil?"), maar maak de keuze niet zelf.
