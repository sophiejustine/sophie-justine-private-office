---
name: project
description: "Koppelt het Claude-project waarin je werkt aan een project in de database Projecten van Private Office in Notion, zodat het op het dashboard staat en nieuwe taken er vanzelf onder komen. Zoekt of het project al in Notion staat en maakt het anders aan, na een ja. Gebruik bij \"koppel dit project\", \"zet dit project in Notion\", \"dit project moet op mijn dashboard\", \"maak hier een project van in mijn planning\", \"aan welk project hangt dit\", \"ontkoppel dit project\", of als een andere skill net een Claude-project met een einde heeft opgezet. Alleen voor werk dat een keer af is. Niet voor een Claude-project inrichten met rollen en instructies, een losse taak (taak), een vast werkgebied (office-inrichten) of een plan dat verandert (bijsturen). Snelkoppeling: @project."
---

# Project koppelen

De gebruiker werkt in Claude aan iets dat een keer af is. Jij zorgt dat hetzelfde project in Notion staat en dat de twee elkaar kennen:

- in Notion staat bij het project in welk Claude-project eraan gewerkt wordt, en dat laat het dashboard zien;
- in de projectinstructie in Claude staat de link naar het Notion-project, zodat de losse skill `taak`, als de gebruiker die heeft, nieuwe taken eraan hangt.

Je hebt geen ingevuld plannerprofiel nodig. Lees alleen wat hieronder genoemd wordt. Begin er niet uit jezelf over: alleen als de gebruiker het vraagt, of als een andere skill of een eigen afspraak van de gebruiker het voorschrijft.

## 1. Hoort dit in Projecten?

Kan de gebruiker in één zin zeggen wanneer het af is, dan is het een project. Zo niet:

| Wat het is | Wat je zegt |
|---|---|
| Doorlopend werk (marketing, administratie, een vaste rol) | Dat is een werkgebied, geen project. Het zou op het dashboard nooit af zijn. Niet koppelen |
| Een Claude-project voor één klant | Niet koppelen, tenzij de gebruiker haar klantwerk zelf in Projecten bijhoudt en erom vraagt |
| Een gesprek buiten een Claude-project | Er is niets om te koppelen. Bied aan het project alleen in Notion te zetten |

Twijfel je, stel dan één vraag: "Wanneer is dit af?"

Staat er in de projectinstructie al een regel die met "Notion-project:" begint, dan is het al gekoppeld. Lees dat Notion-project, zeg waar het aan hangt en controleer of het veld Claude-project daar ook gevuld is. Ontbreekt een van de twee kanten, maak dan alleen die in orde.

## 2. Zoeken in Notion

Zoek de database Projecten via Taken, in deze volgorde:

1. De pagina "Mijn plannerprofiel" in Notion. Bij `Route: Notion` staan de links op die pagina (Instellingen, Databases). Bij `Route: mappen` staan ze in het profielbestand op het genoemde pad; lees dat als de map gekoppeld is, en ga anders door met 2.
2. Zoek in Notion op "Taken" en fetch de treffer die precies zo heet, eventueel met een icoon ervoor. Controleer hem aan de velden Do-datum, Deadline en Hoofdtaak. Een takenlijst uit een klantportaal is niet de goede. Passen er twee, vraag dan één keer welke het is.

Projecten vind je via de relatie Project in het schema van Taken. Fetch het schema: het schema gaat voor op deze skill. Maak nooit zelf een database aan.

Lees Projecten via een opgeslagen weergave (zie `references/techniek.md`) en vergelijk op naam en beschrijving, ook als de naam net anders is: "Website (nieuw)" en "Build - Website" kunnen hetzelfde zijn. Gearchiveerde projecten tellen niet mee.

- **Eén duidelijke treffer:** stel die voor.
- **Meer mogelijke:** noem ze, hooguit drie, en vraag welke.
- **Geen:** stel een nieuw project voor.
- **De treffer is al aan een ander Claude-project gekoppeld:** zeg dat en vraag wat klopt. Overschrijf het niet stil.

## 3. Voorstellen, één keer

Laat in een paar regels zien wat je gaat doen en vraag één ja. Bij een bestaand project: de naam met link. Bij een nieuw project:

| Veld | Waarde |
|---|---|
| Naam | De naam van het Claude-project, tenzij de gebruiker iets anders wil |
| Beschrijving | Eén of twee zinnen, met wanneer het af is |
| Status | Actief als eraan gewerkt wordt, anders Nog niet gestart |
| Area | Op het soort werk, niet op het onderwerp. Lees de actieve areas; "Uitleg over deze area" gaat voor op de naam. Zegt de uitleg dat een area niets nieuws krijgt, sla die over. Past er geen, neem de area die volgens de uitleg bij twijfel geldt, en laat het anders leeg |
| Doel | Alleen als het duidelijk bij een actief doel hoort |
| Project Datum | Begin en eind, alleen wat de gebruiker noemde. Lancering ook alleen dan |

Weet je iets niet, laat het leeg en noem het in het voorstel. Verzin geen datums. Lopen er al drie of meer projecten op Actief, zeg dat dan in één zin; de gebruiker kiest.

**De naam en de link van het Claude-project.** Staan ze in je context, neem ze dan letterlijk over. Zie je ze niet, vraag er dan één keer om: in de browser op claude.ai staat de link in de adresbalk als het project open is. Heeft de gebruiker de link niet bij de hand, ga dan door met alleen de naam. Stel een link nooit zelf samen.

## 4. Vastleggen

Na de ja, in deze volgorde:

1. **Het Notion-project.** Bestaat het nog niet, maak het aan met alleen de velden, zonder inhoud op de pagina. Vul je Project Datum, vul dan ook Eerst gepland met dezelfde datums, als dat veld er is.
2. **Het veld Claude-project** (tekst) in Projecten: `[naam van het Claude-project](link)`, of alleen de naam als er geen link is. Bestaat het veld niet, voeg het toe met `ADD COLUMN "Claude-project" RICH_TEXT` en noem dat in je voorstel. Verander niets aan andere velden.
3. **De projectinstructie in Claude.** Er komt één regel bij, onderaan, de rest blijft precies zoals het is:

   `Notion-project: [link] ([naam]). Taken die bij dit project horen, hang je hieraan.`

   Heb je een tool waarmee je de instructie van dit project kunt aanpassen, haal dan eerst de huidige tekst op, schrijf die in zijn geheel terug met alleen deze regel erbij, en lees hem daarna terug. Gesprekken die al liepen, kunnen de regel nog een tijd missen; nieuwe hebben hem meteen. Werk je in een thread van een project met een coordinator, vraag het dan aan de coordinator. Kan het niet, geef de regel in een codeblok en zeg waar hij komt: open het project, ga naar de instructies en plak hem onderaan. Zeg nooit dat de regel erin staat als je hem niet hebt teruggelezen of als de gebruiker het niet heeft bevestigd.

Lees het Notion-project daarna terug.

## 5. Bevestigen

Twee regels: het project met de link en waar het nu aan hangt, en wat de gebruiker zelf nog moet doen, als er iets is. Staat haar dashboard er al, zeg dan dat ze het onder Projecten ziet na Ververs.

Staan er open taken die duidelijk bij dit project horen maar nergens aan hangen, noem dan het aantal en vraag of je ze eronder mag zetten. Laat eerst de namen zien.

## Ontkoppelen en afronden

- **Ontkoppelen:** maak na een ja het veld Claude-project leeg en haal de regel uit de instructie, of zeg welke regel eruit moet. Het Notion-project en de taken blijven staan.
- **Het project is af:** stel voor de status op Klaar te zetten. Staan er nog open taken onder, dan gaat dat via `bijsturen`. De koppeling mag blijven staan.
- **Het Claude-project heet nu anders:** werk alleen de naam in het veld bij. De koppeling loopt via de link.

In een geplande run koppel je niets.
