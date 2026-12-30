# Notion-structuur van Private Office

Dit hoort bij de Notion-databases van Private Office en is voor iedere gebruiker gelijk. Elke gebruiker heeft eigen database-id's, dus hier staan namen, geen id's. @office-inrichten zoekt de databases één keer op en zet de links in het profiel (Instellingen, Databases). Elke run leest ze daar. Werkt een link niet meer (database verplaatst of hernoemd), zoek dan opnieuw op naam, meld het en stel voor het profiel bij te werken.

## Databases vinden

Zoek met Notion search op de naam en fetch elk resultaat voor de data source (`collection://...`) en het actuele schema. Er kan een icoon voor de naam staan (bijvoorbeeld "🟣 Taken"); zoek op het woord, niet op het icoon. De gebruiker kan databases hernoemd hebben.

| Rol | Naam in Notion | Herken je aan |
|---|---|---|
| Big Vision | Big Vision | relatie Doelen, Status Nog niet gestart/Actief/Behaald |
| Doelen | Doelen | Categorie, Target, Target unit, Hoofddoel |
| Jaar | Jaarplanner | Jaarfocus, Omzetdoel |
| Kwartaal | Kwartaalplanner | Kwartaalfocus, Vorig kwartaal, Volgend kwartaal |
| Maand | Maandplanner | Focus van de maand, Focus aanbod, Weekplanners |
| Week | Weekplanner | Doel van de week, Focus van de week, Maandplanner |
| Projecten | Projecten | Doel, Taken, Project Datum, Eerst gepland |
| Taken | Taken | Do-datum, Deadline, Afgerond op, Sjabloon, Hoofdtaak |
| Omzet | Omzet | Aanbod, Prijs aanbod, Aantal verkopen, Factuurnummer |
| Area | Area | Uitleg over deze area |
| Tijdlog | Tijdlog | Taak, Status Loopt/Gestopt, Start, Einde; het dashboard vult hem met de timer |
| Kostenregels | Kostenregels | Bedrag excl. btw, Leverancier, Betaalritme, Maandplanner; bij maandtotaal één regel per maand |
| CRM | CRM | Relatie Lead/Klant, Kans, Verwacht bedrag, Volgende actie; leads en klanten |

Een sessie-uitkomst heet naar de gebruiker "je jaarplan" of "je weekplan"; de database heet Jaarplanner of Weekplanner. De relatie naar de jaarpagina heet op Doelen, Kwartaalplanner en Maandplanner "Jaarplan".

Betrouwbaarder dan zoeken op naam: begin bij Weekplanner, fetch hem, en volg de relaties (Maandplanner, en daar Jaarplan, Kwartaalplanners, Doelen, Projecten, Omzet en Kosten; Doelen naar Big Vision, Area en Taken; Taken naar CRM via Klanten). Vind je een rol op meer dan één plek of helemaal niet: in een sessie vragen, in een onbeheerde run melden en die stap overslaan.

Wijkt het schema af van hieronder (hernoemd veld, extra optie), volg het schema.

## Velden die de skill gebruikt

- **Big Vision:** Naam, Beschrijving, Status (Nog niet gestart, Actief, Behaald), Doelen, Area.
- **Doelen:** Naam, Status (Nog niet gestart, Actief, Behaald, Gestopt), Categorie (💸 Omzet, 📈 Zichtbaarheid, 🎯 Aanbod, ⚙️ Operations), Target, Huidig, Target unit, Target date, Jaarplan, Kwartaal, Maand (elk één), Big Vision, Hoofddoel, Subdoelen, Projecten, Taken, Area, Archiveren, Reflectie.
- **Jaarplanner:** Naam, Datum, Status, Jaarfocus, Visie voor dit jaar (alleen lezen), Bewust niet doen dit jaar, Winstdoel (getal in euro, winst voor belasting), Omzetdoel, Doelen, Kwartaalplanners, Maandplanners, Omzet. Rollups Omzet gepland en Omzet binnen.
- **Kwartaalplanner:** Naam, Datum, Status, Kwartaalfocus, Vrije weken (tekst, zoals "wk 18 en 19, mei-reis"), Bewust niet doen, Omzetdoel, Jaarplan, Maanden, Doelen dit kwartaal, Omzet, Vorig kwartaal, Volgend kwartaal. Dezelfde rollups.
- **Maandplanner:** Naam, Datum, Status, Focus van de maand, Focus aanbod, Prioriteiten, Bewust niet doen, Omzetdoel, Jaarplan, Kwartaalplanners, Weekplanners, Doelen, Projecten, Omzet, Kosten (relatie naar Kostenregels). De geldvelden staan in `references/geld.md`.
- **Weekplanner:** Naam, Datum, Status, Doel van de week, Focus van de week (👀 Zichtbaarheid, 💵 Verkoop, 📈 Groei), Bewust niet doen, Maandplanner.
- **Projecten:** Naam, Beschrijving, Status (Nog niet gestart, Actief, Doorlopend, Gepauzeerd, Klaar, Gearchiveerd), Project Datum, Eerst gepland (de eerste planning, die laat je staan als Project Datum verschuift), Lancering (datum), Doel, Taken, Area, Maand, Laatst beoordeeld, Archiveren, Aangemaakt, Claude-project (tekst: naam van het Claude-project met de link erachter, vult de skill `project`; het dashboard toont de naam op de projectkaart). Een project heeft geen klantveld: de klant staat op de taken.
- **Taken:** Naam, Status (Inbox, Gepland, Actief, Wacht, Klaar, Vervallen), Do-datum, Deadline, Duur (minuten), Energie (Laag, Hoog), Project, Doel, Area, Klanten (relatie naar CRM; leeg = eigen bedrijf), Wie pakt dit op (keuzelijst met namen; leeg = de gebruiker zelf), Notities, Wacht op, Soort (Los, Terugkerend), Sjabloon (relatie naar de vaste taak waar deze taak uit komt), Eenheid, Interval, Dagen, Loopt automatisch, Hoofdtaak, Afgerond op (datum, vullen de skills en het dashboard zelf bij het afvinken), Later bekeken op (datum, vult het dashboard als ze een taak op Later zet), Klaar (vinkje: Status is leidend, het vinkje schrijf je mee, zie "Afvinken" in `references/plannen.md`), Archiveren, Bron (url), Aangemaakt.
- **Omzet:** Naam, Aanbod (select), Soort (Uren, Product, Abonnement), Prijs aanbod, Aantal verkopen (leeg = 1), Status (Gepland, Binnen, Vervallen), Datum, Factuurnummer, Openstaand (vinkje: gefactureerd, nog niet betaald), Jaar, Kwartaal, Maand (elk één). Formules Bedrag prognose (alles behalve Vervallen) en Bedrag binnen (alleen Binnen); die zet je niet zelf.
- **Area:** Naam, Status (Non-actief, Actief, Gestopt), Uitleg over deze area, Big Vision, Doelen, Projecten, Taken.
- **Tijdlog:** Naam (titel), Taak (relatie naar Taken, één kant), Status (select Loopt, Gestopt), Start (created time), Einde (datum met tijd), Duur (min) (formule Einde min Start). Start moet created time zijn en Einde een datum met tijd: het dashboard schrijft bij Start alleen Naam, Taak en Status Loopt, en bij Stop Einde en Status Gestopt. De skills schrijven hier niet in.
- **CRM** (leads en klanten, ook voor het blad CRM in het dashboard): Naam, Bedrijf, Email (e-mail), Telefoonnummer (telefoon), Instagram (url), Relatie (select Lead, Klant), Status (Nieuwe lead, In gesprek, Voorstel gedaan, Deal binnen, Verloren), Kans (select Warm, Lauw, Niet nu), Aanbod (select, dezelfde opties als Aanbod in Omzet), Verwacht bedrag (getal, excl. btw), Laatste contactdatum (datum), Volgende afspraak (datum met tijd), Volgende actie (tekst), Wat (tekst, kort), Volgende actie datum (datum), Actie gedaan (vinkje), Kanaal (select Mail, DM, Appje, Bellen), Waarom niet (select Te duur, Geen tijd, Stil geworden, Geen voorstel gestuurd, Koos iemand anders, Geen match), Bron/kanaal (select, opties per ondernemer), Doorgestuurd door (tekst: wie deze lead stuurde, alleen als Bron/kanaal op Referral staat, die optie moet er dus zijn; het dashboard telt daarmee per persoon wat het opleverde), Fase (select Actief, Terugkerend, Afgerond, alleen voor klanten), Type samenwerking, Notities (tekst), Taken. Een open kans telt niet mee in de prognose.
- **Ideeën & Beslissingen** (hoort bij Out of Office, optioneel): alleen voor het tabblad Ideeën. De velden staan in `references/dashboard.md`, Tabblad Ideeën.
- **Geld:** de velden op Maandplanner en Kostenregels staan in `references/geld.md`. Wat er nog niet is, komt erbij in stap 6 van de inrichting, afhankelijk van de keuzes van de gebruiker. Een leeg geldveld is nooit € 0.
- **Automations:** de databases hebben er geen nodig en de planner maakt of vraagt er nooit een. Alles wat een automation zou doen, schrijft de skill of het dashboard zelf.

Ontbreekt Winstdoel of Vrije weken, dan maakt de jaarsessie het veld aan na akkoord. Zegt de gebruiker nee, dan komt het in de toggle Uitkomst van de jaarpagina.

Planningspagina's (jaar, kwartaal, maand, week) hebben allemaal Status: Nog niet gestart, Gepland, Actief, Afgelopen.

## Nieuwe pagina's

De databases hebben geen paginasjablonen. Maak elke pagina gewoon aan met de velden, zonder inhoud. Zoek niet naar een sjabloon, pas er geen toe en vraag er niet om. (Het veld Sjabloon op Taken is iets anders: dat wijst naar een vaste taak.)

- Een vast blok zet je op de pagina op het moment dat je het nodig hebt en het er nog niet staat. Staat het er al, dan vul je dat blok aan en maak je geen tweede. Welke blokken dat zijn en hoe ze eruitzien, staat onder "Vaste blokken op de pagina's".
- Een klaargezette taak krijgt bij het aanmaken het icoon ✅ en een omzetregel het icoon 💵, zodat elke regel er hetzelfde uitziet.
- Heeft de gebruiker zelf een standaardsjabloon op een database gezet, dan mag Notion dat gewoon toepassen. Wacht dan tot de inhoud er staat (zie `references/techniek.md`) en gebruik de blokken die erin zitten.

## Periodes aanmaken

Maak altijd van groot naar klein, zodat je bij elke pagina de relatie naar boven meteen kunt meegeven.

| Niveau | Naam | Datum | Relaties |
|---|---|---|---|
| Jaar | `2027` | 1 jan t/m 31 dec | geen (de rest volgt via de lagere niveaus) |
| Kwartaal | `Q1 2027` | eerste t/m laatste dag van het kwartaal | Jaarplan, Vorig kwartaal, Volgend kwartaal |
| Maand | `Januari 2027` | eerste t/m laatste dag | Jaarplan, Kwartaalplanners |
| Week | `Week 2 (5 – 11 jan 2027)` | maandag t/m zondag | Maandplanner (beide maanden als de week over een maandgrens loopt) |

- **Vorige en volgende periode.** Jaar, maand en week hebben daar geen relatie voor: zoek de periode ervoor of erna altijd op Datum. Alleen Kwartaalplanner heeft Vorig kwartaal en Volgend kwartaal: vul ze bij beide kwartalen in, ook over een jaargrens, en check na het aanmaken of Volgend kwartaal op het vorige kwartaal gevuld is. Bestaat de vorige periode niet (de eerste pagina na de inrichting), laat de relatie leeg.
- Weeknaam: ISO-weeknummer, Nederlandse maandafkortingen in kleine letters (jan, feb, mrt, apr, mei, jun, jul, aug, sep, okt, nov, dec), en een en-dash tussen de dagen. Over twee maanden: `Week 40 (28 sep – 4 okt 2026)`. Over een jaargrens: `Week 1 (29 dec 2026 – 4 jan 2027)`.
- Heeft de gebruiker al pagina's met een ander naamformaat, volg dat.
- Status bij aanmaken: Nog niet gestart (de default). De sessie zet Gepland.

## Vaste blokken op de pagina's

Fetch de pagina voordat je er iets op zet en zoek het blok op zijn kop. Staat het er, vul het dan aan. Staat het er niet, zet het dan neer in deze vorm: het dashboard leest de terugblik aan de kop en de vetgedrukte vragen.

- **🤖-callout:** bovenaan elke planningspagina, grijs (`gray_bg`), icoon 🤖. Vorm hieronder.
- **Terugblik:** op de jaar-, kwartaal-, maand- en weekpagina waar je op terugkijkt, onder de 🤖-callout. Een grijze callout met icoon 🔁, een kop die begint met "Terugblik op", elke vraag vet op een eigen regel en het antwoord eronder. Zet de vragen erin die je in de sessie stelde. Een antwoord dat er al staat, vul je aan en overschrijf je niet.

```
<callout icon="🔁" color="gray_bg">
	## Terugblik op week 2.
	**Waar ben je tevreden over?**
	Het antwoord, in haar eigen woorden.
	**Wat liep stroef of liep niet?**
	...
</callout>
```

- **Kwartaalprioriteiten:** op de kwartaalpagina, onder de 🤖-callout. Een grijze callout met icoon 🎯, de vette regel "Kwartaal prioriteiten." en daaronder de prioriteiten als genummerde lijst.
- **Geplande taken voor de week:** dit blok maak je nooit aan. Het dashboard laat de week zien. Staat het al op een weekpagina, met een lijst van Taken erin, dan zet je alleen het filter goed (stap 6 van "Automatische weekrun" in `references/week.md`).

## De 🤖-callout

Eén grijze callout met icoon 🤖. In beeld alleen de eerste regel, de rest in toggles.

- **Eerste regel:**
  - Voorbereiding: "**Voorbereiding {periode} ({datum}).**" met het belangrijkste signaal.
  - Na een sessie: "**{Niveau}sessie gedaan op {datum}.**" met de kernkeuzes (omzetdoel, focus).
  - Week, automatische run: "**Voorstel weekplan.**" met de kern van de week.
  - Week, na een weekafsluiting of weekplan: "**Weekafsluiting gedaan op {datum}.**" of "**Weekplan gemaakt op {datum}.**" met het weekdoel.
- **Toggles**, in deze volgorde:
  - **Terugblik {vorige periode}** (na een sessie): de antwoorden op de terugkijkvragen, kort.
  - **Uitkomst** (na een sessie): doelen (nieuw, doorgeschoven, gestopt), omzetdoel en prognose, zwakste aanname. Trefwoorden in de summary.
  - **Sessie: vragen en antwoorden** (na een sessie): per blok elke vraag uit de chat met het antwoord, kort samengevat zonder de betekenis te veranderen.
  - **Voorbereiding:** terugblik, cijfers, signalen en vragen. Blijft na de sessie staan.

```
<callout icon="🤖" color="gray_bg">
	**Maandsessie gedaan op 30-11-2026.** Omzetdoel €2.000, focus aanbod Online training.
	<details><summary>**Terugblik november** wat werkte, wat niet</summary>
	...
	</details>
	<details><summary>**Uitkomst** 2 maanddoelen, prognose €1.850</summary>
	...
	</details>
	<details><summary>**Sessie: vragen en antwoorden**</summary>
	...
	</details>
</callout>
```

## Opgeslagen weergaven

Deze weergaven zijn alleen de bron voor het dashboard en de skills. Wil de gebruiker iets anders zien, dan verander je het dashboard, niet een weergave: zie "Iets veranderen aan het dashboard" in `references/dashboard.md`.

Alles lees je via weergaven (zie `references/techniek.md`). Een weergave mag meer regels tonen dan je nodig hebt, nooit minder.

| Database | Weergave (tabel) | Filter | Sortering | Wie leest hem |
|---|---|---|---|---|
| Taken | **Open taken** | Status niet Klaar, Status niet Vervallen, en Archiveren niet aan (als dat veld bestaat) | Aangemaakt, nieuwste eerst | dashboard en alle skills |
| Taken | **Afgerond** | Status is Klaar, Afgerond op is niet leeg | Afgerond op, nieuwste eerst | dashboard, terugblikken |
| Taken | **Klaar zonder datum** | Status is Klaar, Afgerond op is leeg, Soort niet Terugkerend | Aangemaakt, nieuwste eerst | het vangnet in `references/plannen.md` |
| Taken | **Vervallen** | Status is Vervallen | Aangemaakt, nieuwste eerst | dashboard: telling per project en doel, en de lijst in Instellingen |
| Taken | Te sorteren, Mijn week, Vaste taken | als ze er zijn; anders haal je hetzelfde uit Open taken | | dagplan, weekplan |
| Kostenregels | een tabel zonder filter | geen | Datum, nieuwste eerst | dashboard, geld |
| Tijdlog | een tabel zonder filter | geen | Start, nieuwste eerst | dashboard |
| Doelen | een tabel zonder filter (alleen Archiveren niet aan mag) | | | dashboard, sessies |
| Alle andere (periodes, Projecten, Big Vision, Omzet, Area, CRM) | een tabel zonder filter | geen | | dashboard, sessies, leads |

De vier vetgedrukte namen zijn vast: het dashboard zoekt Open taken, Afgerond en Vervallen op naam. Ontbreekt Vervallen, dan komt er geen melding, maar tellen vervallen taken mee als klaar: maak hem dus altijd aan. Bij de andere databases pakt het de eerste tabel of lijst zonder filter, hoe die ook heet.

## Weergaven nakijken en herstellen

Bij de inrichting (stap 2), bij het neerzetten of bijwerken van het dashboard, en als de gebruiker zegt "herstel de weergaven van mijn dashboard" (die zin staat in de melding van het dashboard).

1. Fetch elke database uit Instellingen, Databases en leg de weergaven naast de tabel hierboven. Een half ingevuld filter zonder gekozen waarde telt niet als filter.
2. Kijk ook of Projecten een veld **Aangemaakt** heeft (type aanmaaktijd, created time). Dat gebruikt het dashboard voor hoelang een project loopt.
3. Klopt alles, zeg dat in één zin. Mist er iets, laat dan in een korte lijst zien wat je toevoegt en doe het na één akkoord voor de hele lijst.
4. Maak een ontbrekende weergave aan met `create_view` (type table), of zet het filter van een vaste weergave terug met `update_view`, bijvoorbeeld `FILTER "Status" != "Klaar"; FILTER "Status" != "Vervallen"; SORT BY "Aangemaakt" DESC` (de hele schrijfwijze, ook voor leeg en niet leeg, staat in `notion://docs/view-dsl-spec`). Heeft een andere database alleen gefilterde weergaven, maak er dan een tabel zonder filter bij, met de naam "Alles". Een weergave van de gebruiker zelf verander of verwijder je nooit.
5. Fetch de database daarna opnieuw en controleer of het filter er echt staat. Lees van elke nieuwe weergave de eerste regels. Zeg dat ze in het dashboard op Ververs kan klikken.
