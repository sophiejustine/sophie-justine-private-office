# Techniek

Notion-details voor elke skill van Private Office.

## Techniek

- **Lees databases altijd via een opgeslagen weergave**, nooit met een losse query (rows of SQL). Losse queries delen op elk Notion-abonnement onder Business één limiet per uur met alles wat de gebruiker met Notion doet, weergaven niet. Zo doe je het: `notion-query-data-sources` met `mode: "view"`, `view_url` = de link van de database met `?v=` en het id van de weergave, en `page_size` 100. Staat er `has_more` in het antwoord, ga dan door met `start_cursor` = `next_cursor` tot je hebt wat je nodig hebt. Filteren, tellen en optellen op wat de weergave niet zelf doet, doe je op de regels die je terugkrijgt.
- **Welke weergave:** de tabel in "Opgeslagen weergaven" in `references/notion-structuur.md`. De id's vind je door de database zelf te fetchen (niet de `collection://`): onder Views staat per weergave `view://<id>`, met het filter en de sortering erbij. Doe dat één keer per sessie.
- **Ontbreekt een weergave of klopt het filter niet**, herstel hem dan volgens "Weergaven nakijken en herstellen" in `references/notion-structuur.md`. Mag of kan dat nu niet (geplande run), lees dan een ruimere weergave van dezelfde database en meld het in één regel. Een losse query is de laatste uitweg: één keer, op één database, nooit twee databases in één SQL-query.
- **Limiet of storing.** Bij `usage_limit_reached`: niet opnieuw proberen, verder via een weergave of een fetch van de pagina, en in één regel zeggen wat je niet kon lezen en vanaf wanneer het weer kan (`retry_after_seconds`). Bij een 429: wacht 30 seconden, maximaal twee keer opnieuw, val daarna terug op fetch.
- Een datum leegmaken doe je met `date:<veld>:start` = null.
- Relaties geef je mee als array van page-URL's. Datums als `date:<veld>:start`, `date:<veld>:end` en `date:<veld>:is_datetime` = 0. Een maand aan een doel toevoegen doe je door de bestaande Maand-relaties plus de nieuwe mee te geven. Jaar, Kwartaal en Maand op een omzetregel kunnen maar één pagina bevatten.
- Vinkjes zet je met `"Hoofdtaak": "__YES__"` of `"__NO__"`. Bij welke taken het vinkje aan staat, zie je in de regels van de weergave Open taken; staat het nog aan bij een taak die al klaar is, dan vind je die in Afgerond.
- Een nieuwe optie in een select (Aanbod, Wie pakt dit op, Target unit, Categorie in Kostenregels) voeg je toe met `update-data-source` en `ALTER COLUMN "<veld>" SET SELECT(...)`, met álle bestaande opties en kleuren plus de nieuwe; anders verdwijnen de bestaande. Een pagina aanmaken met een onbekende optie geeft een fout.
- Pagina's maak je aan zonder paginasjabloon, met alleen de velden (zie "Nieuwe pagina's" in `references/notion-structuur.md`). Je kunt er meteen op schrijven. Staat er na het aanmaken toch een `copy_indicator` in de fetch, dan heeft de gebruiker zelf een standaardsjabloon ingesteld: fetch opnieuw (pauze van 20 tot 45 seconden) tot hij weg is en schrijf dan pas.
- Toggles in de callout schrijf je als `<details><summary>**Titel** trefwoorden</summary> ... </details>` binnen de `<callout>`. Vervang een callout in één keer met `update_content` en fetch daarna om te controleren.
- Formules (Bedrag prognose, Bedrag binnen) komen niet als bedrag terug, ook niet uit een weergave. Reken totalen na met `Prijs aanbod * Aantal verkopen` (leeg aantal = 1) en de Status.
- Lees vlak voor het schrijven de actuele waarden opnieuw uit (Do-datum, deadline, status), en check of een pagina die je eerder in de sessie maakte nog bestaat.
- Filters die als knopje bovenaan een view staan (quick filters) haal je weg met `CLEAR QUICK FILTER` in `update_view`. Filters op een formule kan de koppeling niet zetten: die laat hij zonder melding weg. Toont een view daardoor niet wat hij moet tonen, meld het en vraag de gebruiker het filter met de hand te zetten.
- Notion-AI-omslagen kan de skill niet maken. Noem in het rapport welke nieuwe pagina's er nog een nodig hebben als de bestaande er een hebben.

