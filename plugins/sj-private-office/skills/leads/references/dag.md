# Niveau: dag (het dagplan)

Het dagplan maakt van het weekplan één overzichtelijke dag. Het weekplan ligt er al; het dagplan kijkt wat er vandaag staat, wat er van eerder nog open staat en wat er nieuw binnenkwam, en geeft dat een plek. Start met `@dagplan`, "wat doe ik vandaag" of "wat staat er nog open". Mag op elk moment, ook een tweede keer op dezelfde dag.

Twee vormen, volgens Mijn dagplan in het profiel: het dagplan in de ochtend voor vandaag (de standaard, hieronder), of de dagafsluiting aan het eind van de dag voor morgen (zie "Dagafsluiting" onderaan). Vraagt de gebruiker om de andere vorm, doe die dan.

Is er voor deze week nog geen weekplan (geen weekpagina, of op Nog niet gestart), zeg dat en stel het weekplan voor. Staat Automatische weekrun aan en had die al moeten draaien, zeg er dan bij dat hij niet is gelukt. Wil de gebruiker toch alleen vandaag, maak dan het dagplan met het kader van de maand.

## 1. Wat je leest

Eerst het vangnet: "Klaar zonder datum" in `references/plannen.md`. Daarna:
- Het kader kort (maand, en kwartaal als dat gevuld is) plus het Doel van de week.
- Taken met Do-datum vandaag en status Gepland of Actief (weergave Open taken; daar komen ook Nog open en Nieuw binnen uit, dus lees hem één keer; vaste taken, Soort Terugkerend, sla je over). Taken van een ander (zie "Samenwerken" in `references/principes.md`) zet je apart voor de regel "Bij je team"; ze tellen nergens anders in mee.
- **Nog open:** open taken met een Do-datum vóór vandaag, niet op Klaar of Vervallen.
- **Nieuw binnen:** Inbox-taken aangemaakt sinds de vorige werkdag (veld Aangemaakt). Oudere Inbox-taken wachten op het weekplan. Noemt een leerpunt een extra takenbron voor de dag (zie "Extra takenbronnen" in `references/profiel-gebruik.md`), lees die ook en zet wat het leerpunt vraagt onder Nieuw binnen, met een link naar de bron.
- De beschikbare tijd van vandaag (zie "Tijd en ruimte in de week" in `references/week.md`). Later op de dag telt alleen wat nog komt.

## 2. Wat je laat zien

Eén bericht, in deze volgorde:

1. **De hoofdtaak.** De ene taak die vandaag het verschil maakt. Kies eerst op wat het weekdoel of een maanddoel verder brengt, tenzij er een deadline van vandaag of morgen ligt: dan gaat die voor, een klant voor eigen werk. Eén zin waarom. De gebruiker mag een andere kiezen.
2. **Vandaag.** De taken van vandaag in een logische volgorde (Duur en waar ze bij horen), met de afspraken eromheen en hoeveel van de planbare tijd gebruikt is. Geconcentreerd werk op het moment uit de voorkeuren, snelle taken bij elkaar. Werkt de gebruiker met blokken of gemengd (profiel, Zo deel ik mijn dag in), zet de taken dan per blok onder de naam van het blok, en de rest in de vrije tijd. Niets na de eindtijd. Past het niet binnen de buffer, zeg dat en stel voor wat naar later kan (eerst wat los is).
3. **Nog open.** Per taak één voorstel met de reden: vandaag als er ruimte is, een andere dag deze week, of terug naar de Inbox als er deze week geen plek is, er geen deadline dringt en hij nergens bij hoort. Een taak met een deadline van vandaag of gisteren staat bovenaan, met alleen de vraag wat de gebruiker ermee wil. Noem niet hoe vaak iets al geschoven is; kijk vooruit naar waar het past.
4. **Nieuw binnen.** Per taak één voorstel: vandaag, morgen, later deze week, of laten wachten tot het weekplan. Zijn het er meer dan tien, stel dan voor ze samen kort door te lopen of het weekplan eerder te maken.
5. **Bij je team.** Alleen als er iets is: één regel met wat anderen vandaag doen of wat bij hen te laat is, met de naam erbij ("Bij je team: Noor, nieuwsbrief klaarzetten"). Nooit als hoofdtaak, niet in de uren, en zonder voorstel voor een andere dag.
6. **De rest.** Eén regel: "{n} oudere taken in de Inbox, die komen bij het weekplan aan bod."

Noem taken bij hun naam. Zet onder het bericht één keer de link naar het dashboard, blad Dag. Geef een Notion-link alleen als er geen dashboard is of als de gebruiker erom vraagt.

Sluit af met één regel: "Weinig energie vandaag? Zeg het, dan schuif ik het zware werk door en maak ik je hoofdtaak kleiner." Vraag het niet vooraf; het dagplan komt altijd eerst.

**Bij weinig energie.** Zegt de gebruiker dat de energie laag is (ook zonder die vraag, bijvoorbeeld "ik ben moe" of "slechte nacht"):
- Lees in het profiel wat de gebruiker volhoudt en de planningsregels voor een dag met weinig energie, en houd je daaraan.
- Zet geen lange focustaken meer op vandaag. Stel per taak een andere dag deze week voor, met de reden.
- De hoofdtaak blijft, maar wordt een kleine eerste stap van hooguit een half uur. Stel die stap voor; de gebruiker mag hem aanpassen. Is de hoofdtaak al klein, dan blijft hij zoals hij is.
- Vul de rest van de dag met korte taken die weinig denkwerk vragen, en geef hooguit twee tips om die toch af te krijgen, gebaseerd op het profiel. Geen algemene productiviteitstips.
- Een deadline van vandaag of morgen schuif je niet zelf: noem hem en vraag wat de gebruiker ermee wil.

## 3. Wat je schrijft na akkoord

- **Hoofdtaak:** zet het vinkje Hoofdtaak uit bij elke taak waar het aan staat, behalve de hoofdtaak van vandaag, en zet het daarna aan bij de gekozen taak. Er staat altijd maar één vinkje aan.
- Do-datum en status Gepland voor wat vandaag of later deze week wordt ingepland; Do-datum leeg en status Inbox voor wat terug gaat.
- De deadline raak je nooit aan. Waar de gebruiker niets over zegt, laat je ongemoeid: morgen staat het weer onder Nog open.
- Agenda-items maak of verplaats je alleen in een agenda waarin de planner volgens het profiel mag schrijven (zie Mijn agenda's in `references/profiel-gebruik.md`), in hetzelfde akkoord. Anders nooit.

## Dagafsluiting

Voor wie aan het eind van de dag de volgende dag plant ("sluit mijn dag af", "plan morgen"). Eén bericht, in deze volgorde:

1. **Vandaag.** Wat er voor vandaag gepland stond, met per taak de status zoals hij in Notion staat: af (Klaar), nog open, of verschoven. Vraag of dat klopt. Afvinken doet de gebruiker zelf in het dashboard; zegt ze in de chat dat iets af is, dan vink jij af zoals bij "Afvinken" in `references/plannen.md` (Status Klaar en Afgerond op).
2. **Wat open bleef.** Per taak één voorstel: morgen, een andere dag deze week, of terug naar de Inbox, met de reden. Een deadline van vandaag of morgen staat bovenaan, met alleen de vraag wat ze ermee wil.
3. **Morgen.** Het dagplan voor morgen zoals hierboven (hoofdtaak, de taken met afspraken en blokken, nieuw binnen), met de beschikbare tijd van morgen.

Na akkoord schrijf je zoals bij "Wat je schrijft na akkoord", voor morgen. Is morgen geen werkdag, plan dan de eerstvolgende werkdag en zeg dat.

## 4. Zonder gebruiker erbij

Laat de gebruiker het dagplan als geplande taak draaien, zet het hele voorstel klaar als bericht. Zeg bovenaan dat het een voorstel is en dat "akkoord" in de chat het laat wegschrijven. Schrijf dan niets, ook het vinkje Hoofdtaak en Afgerond op niet. Is het profiel niet bereikbaar, volg dan "Geplande run zonder profiel" in `references/route-bepalen.md`: nooit stil stoppen.
