# Je geld: velden en de geldstap

Gedeeld onderdeel van office-inrichten (inrichten), weekplan (de geldstap in de weekafsluiting) en het dashboard. Elke koper heeft dit: het geld staat in vaste velden en databases in Notion, en het Financebord van het dashboard leest die velden. Eén uitzondering: met Moneybird kan het dashboard de omzet die binnen is rechtstreeks uit Moneybird lezen (`omzetBron` in `references/dashboard.md`). Hoe ze gevuld worden, kiest de gebruiker: Moneybird, een getal noemen, of een screenshot.

Wat je hier doet is rekenen en bijhouden, geen advies. Zeg het zo als het ter sprake komt: het is geen belastingadvies en geen berekening van wat je echt moet betalen.

Profit First, potjes en een kostenpotje zitten niet in Private Office. Wie haar geld over potjes verdeelt, doet dat in haar eigen systeem (een budgetapp, haar bank). De skill vraagt er niet naar, rekent ze niet uit en schrijft er niets over in Notion.

## Instellingen in het profiel

Onder Instellingen, regel Geld (office-inrichten vult hem in stap 6):

`Geld: btw ja 21%, kosten maandtotaal`

- **Btw:** ja met het tarief (standaard 21%), of nee (kleineondernemersregeling, vrijgesteld, of niet in Nederland). Bij nee bestaat Btw af te dragen niet.
- **Kosten:** `maandtotaal` (standaard: één kostenregel per maand) of `kostenregels` (losse regels). Allebei in de database Kostenregels; het verschil is alleen hoe fijn.
- De boekhouding staat in Instellingen, Omzetbron: handmatig of Moneybird.
- Een oudere regel Geld met Profit First, potjes of een kostenpotje: lees alleen btw en kosten en negeer de rest. Stel na akkoord voor om die delen uit de regel te halen.

Ontbreekt de regel Geld (profiel van vóór 0.13.0), dan is het geld nog niet ingericht: zeg dat "richt mijn geld in" (office-inrichten, stap 6) het in een paar minuten doet, en sla de geldstap over.

## Velden in Notion

Geen van deze velden staat standaard ingevuld. Een leeg veld is nooit € 0: het betekent "nog niet bijgehouden", en zo lees en toon je het ook.

| Database | Veld | Soort | Wanneer |
|---|---|---|---|
| Maandplanner | Kosten totaal | rollup (som van Bedrag excl. btw van de gekoppelde Kostenregels) | altijd; je schrijft er nooit in, je vult Kostenregels |
| Maandplanner | Geld bijgewerkt | datum | altijd: wanneer omzet, kosten en btw het laatst zijn bijgewerkt |
| Maandplanner | Btw af te dragen | getal (euro) | alleen bij btw ja: btw van de maand (Moneybird of schatting) |
| Omzet | Openstaand | vinkje | alleen met Moneybird: gefactureerd, nog niet betaald. Staat op de omzetregel zelf |
| Maandplanner | Openstaand | formule | telt de omzetregels van de maand op met het vinkje Openstaand; je schrijft er nooit in |

Staan er nog andere geldvelden op Maandplanner (zoals IB betaald, of percentages en saldo's van potjes): die zijn van de gebruiker zelf, lees en schrijf ze niet.

Btw per kwartaal is de som van de drie maanden. Is een van deze velden bij de gebruiker al een rollup of formule, lees het dan zoals het is en schrijf er niet in. Is Openstaand op Maandplanner bij haar een getalveld in plaats van een formule, zet daar dan het totaal in.

De formule Resultaat op Maandplanner rekent met die velden.

**Kostenregels** (naast de andere databases): Omschrijving (titel), Datum, Bedrag excl. btw, Bedrag incl. btw, Leverancier, Categorie, Betaalritme (Maandelijks, Per kwartaal, Jaarlijks, Termijnbetaling, Eenmalig), Gestopt (selectievakje), Status (Nieuw = nog te verwerken in Moneybird), Soort (Inkoopfactuur, Bon, Boeking zonder document), Moneybird-ID, Open in Moneybird, Maandplanner (relatie). Elke regel hangt aan zijn maand via Maandplanner; daardoor telt Kosten totaal vanzelf op.
- **Bij `maandtotaal`:** één regel per maand, Omschrijving "Kosten [maand]", Categorie "Maandtotaal", Betaalritme "Eenmalig", Soort leeg, gekoppeld aan de maand. Staat "Maandtotaal" nog niet in de keuzelijst Categorie, voeg het dan na akkoord toe met alle bestaande opties erbij. Categorie en Betaalritme vullen voorkomt dat het dashboard hem onder Nog uitzoeken zet. Je werkt het bedrag van die ene regel bij en maakt geen tweede.
- **Bij `kostenregels`:** losse regels, uit Moneybird, een screenshot of wat de gebruiker noemt. Met Moneybird één regel per grootboekrekening per maand (Categorie = de grootboekrekening; ontbreekt die in de keuzelijst, dan voeg je hem na akkoord toe); een bestaande regel met dezelfde maand en categorie werk je bij in plaats van een nieuwe te maken. Regels per inkoopfactuur en bon (met Moneybird-ID en Open in Moneybird) zitten niet in versie 1.
Ontbreekt Kostenregels, dan maakt stap 6 hem aan na akkoord.

Velden en databases maak je alleen na akkoord, met `update_data_source` (zie `references/techniek.md`). Bestaat een veld al onder dezelfde naam, gebruik het en maak geen tweede.

## Rekenen

Omzet is altijd excl. btw, uit de Omzet-database (Bedrag binnen) van de periode.

- **Resultaat:** omzet min Kosten totaal. Ontbreekt Kosten totaal voor een maand, dan is er voor die maand geen resultaat (niet: resultaat = omzet).
- **Btw af te dragen** (alleen btw ja): zonder Moneybird een schatting (btw-tarief × omzet van de maand); zeg dan dat het een schatting is.

## De geldstap in de weekafsluiting

Onderdeel van de weekafsluiting (blok 4 in `references/week.md`), nooit in de automatische run: alles vraagt akkoord. Mag overgeslagen worden; zegt de gebruiker "sla over", dan schrijf je niets en noem je het niet meer tot volgende week. Los te doen met "werk mijn geld bij". Reken op vijf minuten. Vraag de dingen een voor een.

1. **Omzet.** Moneybird: haal de verkoopfacturen van de week op en verwerk ze volgens "Wat er binnenkwam" in `references/omzet.md`. Leest het dashboard de omzet zelf uit Moneybird, dan doe je dit nog steeds: de planning in Notion moet kloppen voor de prognose en de volgende sessie, en het dashboard telt niets dubbel. Handmatig: vraag of er deze week iets binnenkwam dat nog niet in Omzet staat, en verwerk dat zo.
2. **Kosten.** Moneybird: lees de kosten van de lopende maand (zie "Moneybird lezen"). Zonder Moneybird: vraag naar het kostentotaal van de maand tot nu, of een screenshot uit de bank of boekhouding, en reken excl. btw. Zet het in Kostenregels, gekoppeld aan de maand: bij `maandtotaal` als de ene regel van die maand, bij `kostenregels` als losse regels. Kosten totaal telt dan vanzelf op; daar schrijf je nooit in. Geen antwoord: geen regel maken, niet op 0.
3. **Btw en openstaand.** Btw ja: Btw af te dragen op de maand, uit Moneybird of als schatting. Alleen Moneybird: het vinkje Openstaand op de omzetregels waarvan de factuur nog niet betaald is, en eraf bij wat intussen betaald is. De maand telt dat zelf op.
4. **Zo staan je cijfers ervoor.** Maak het inzicht dat in het dashboard komt (via de pagina Mijn geld), kort en in gewone taal, bedragen excl. btw:
   - **Stand:** omzet tegenover het maanddoel en het jaardoel, en of dat op koers is.
   - **Kosten en resultaat:** kosten en resultaat van de maand tot nu. Alleen als er kostenregels voor de maand zijn; anders laat je dit stuk weg.
   - **Aandacht:** hooguit drie punten waar ze deze week iets mee moet, zoals een factuur die te laat is of een aangifte die eraan komt. Niets? Dan schrijf je "Niets bijzonders deze week."
   Verzin niets: wat je niet weet, laat je weg. Geen belastingadvies.
5. **Laten zien en vastleggen.** Eén tabel met alles wat je invult (veld of kostenregel, pagina, bedrag), met het inzicht eronder. Schrijf pas na een duidelijk ja: de velden en kostenregels, Geld bijgewerkt op vandaag, en het inzicht in de callout op Mijn geld (zie "Het inzicht op Mijn geld"). In de weekafsluiting komt dat ja in blok 7 (Vastleggen), samen met de rest; los ("werk mijn geld bij") meteen na deze tabel. Zeg na het schrijven de stand in de chat in drie regels.

## Het inzicht op Mijn geld

De pagina **Mijn geld** is alleen de plek waar het inzicht staat, zodat het dashboard het kan lezen (het blok "Zo staan je cijfers ervoor"). De gebruiker hoeft er nooit te kijken. Er staan geen cijfers, tabellen of weergaven op.

**Bestaat de pagina nog niet,** maak hem dan na akkoord aan naast de databases, onder dezelfde bovenliggende pagina: titel "Mijn geld", icoon 💶, met alleen de toggle "💬 Inzicht van je Office Manager". Doe dat in stap 6 van de inrichting, of in de geldstap als hij dan nog ontbreekt. Zoek eerst goed of hij er al is, ook via de link onder Instellingen, Databases, en maak nooit een tweede. Zet de link in Instellingen, Databases ("Mijn geld"), en staat het dashboard er al, zet hem dan ook in `links.finance` (zie `references/dashboard.md`).

Het inzicht staat in die toggle, als één callout in deze vorm:

```
Claude · financieel inzicht        (vet, eerste regel)
13-12-2026                         (datum van vandaag, dd-mm-jjjj)
Stand: ...
Kosten en resultaat: ...
Aandacht: ...
```

Elke regel hierboven is een eigen blok in de callout (een lege regel ertussen), niet een regeleinde binnen één blok; anders kan het dashboard de alinea's niet uit elkaar halen. Elke alinea begint met de kop en een dubbele punt; een kop zonder inhoud laat je weg. Staat de callout er al, vervang dan alleen de tekst ervan; de rest van de pagina raak je nooit aan. Staat hij er niet, zet dan de toggle "💬 Inzicht van je Office Manager" met de callout erin onderaan de pagina. Werkt de gebruiker zelf met een geplande run die dezelfde callout vult en is die vandaag al bijgewerkt, laat hem dan staan. Slaat ze de geldstap over, dan blijft het oude inzicht staan met zijn datum. In de automatische run schrijf je het inzicht nooit.

## Moneybird lezen

Alleen via de officiële Moneybird-connector in Claude, en alleen lezen: in Moneybird schrijf, verwijder of verstuur je nooit iets, ook niet als de connector het toestaat. Werkt een aanroep niet (geen toegang, verkeerde administratie), zeg dat in één zin en val terug op handmatig. Andere boekhoudpakketten leg je niet uit. Is er ook een verkoopplatform gekoppeld, dan tel je in Moneybird alleen de facturen die niet uit dat platform komen (zie "Wat er binnenkwam" in `references/omzet.md`).

- **Administratie:** bij meer dan één administratie (`list_administrations`) vraag je welke, en zet je die achter Omzetbron ("Moneybird, administratie Mijn bedrijf").
- **Omzet:** `list_invoices` met een periode; per factuur `invoice_id`, `invoice_date`, `total_price_excl_tax` en de omschrijving van de regels. Betaald is `state` paid.
- **Kosten:** `profit_loss_report` van de maand (bijvoorbeeld `202612..202612`): de kosten zijn de som van `direct_costs_by_ledger_account` en `expenses_by_ledger_account`. Bij `kostenregels`: per item van die secties één kostenregel, met de naam van de grootboekrekening als Categorie. Bij `maandtotaal`: het totaal als de ene regel van de maand. Inkoopfacturen met `state` new zijn nog niet verwerkt: noem ze als "nog te verwerken in Moneybird" en tel ze niet mee.
- **Btw per maand:** de som van `tax_totals[].tax_amount` van de verkoopfacturen in de maand (`list_invoices`, `period` de maand) min die van de inkoopfacturen en bonnen in die maand. Noem het een benadering van de aangifte; de aangifte zelf blijft in Moneybird. De balans (`balance_sheet_report`) vraagt een bankrecht dat veel mensen niet geven, dus gebruik die niet.
- **Openstaand:** verkoopfacturen met `state` open, late of reminded zijn verstuurd en nog niet (helemaal) betaald. Die krijgen op hun omzetregel het vinkje Openstaand (zie "Verwerken" in `references/omzet.md`). Zoek de omzetregel op factuurnummer. Concepten (`draft`) tellen nergens in mee.

## Plug&Pay lezen

Alleen via de eigen Plug&Pay-connector in Claude (custom connector, adres `https://mcp.plugandpay.com/mcp`), en alleen lezen: gebruik nooit de tools die pagina's, producten, funnels of orders maken, wijzigen of verwijderen, ook niet als de connector het toestaat. Orders zijn alleen te lezen als in Plug&Pay onder Instellingen, MCP "Share customer data with MCP tools" aan staat; zie je geen orders, zeg dan dat dat waarschijnlijk uit staat.
- **Site:** bij meer dan één Plug&Pay-site vraag je welke, en zet je die achter Omzetbron.
- **Omzet:** zoek de orders van de periode; tel alleen betaalde orders, geen terugbetaalde of geannuleerde. Per order: ordernummer, datum, product, bedrag exclusief btw. Termijnbetalingen tellen in de maand waarin de termijn betaald is.
- **Kosten en btw** lees je niet uit Plug&Pay; die blijven uit de boekhouding of handmatig.

## kennis.shop lezen

Alleen via de kennis.shop-connector in Claude (Kennis MCP, custom connector `https://app.kennis.shop/mcp/school`), en alleen lezen: gebruik nooit de tools die betaalpagina's, producten, cursussen, kortingscodes of studenten maken, wijzigen, publiceren of verwijderen, ook niet als de connector het toestaat.
- **Account:** heeft ze meer dan één kennis.shop-account (`list_my_accounts`), vraag welk, en zet het achter Omzetbron.
- **Omzet:** `list_orders` met `from` en `to` van de periode en status completed (50 per keer, doorbladeren met `before_order_id`). Per order: id, datum, `product_lines` per product met `excl_tax_cents` (in centen, deel door 100). Geannuleerde en terugbetaalde orders tellen niet. Abonnementen en termijnen tellen in de maand van de betaling.
- **Kosten en btw** lees je niet uit kennis.shop; die blijven uit de boekhouding of handmatig.

