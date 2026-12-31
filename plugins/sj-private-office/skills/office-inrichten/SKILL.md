---
name: office-inrichten
description: Zet Private Office klaar in Notion en houdt het bij. Plannerprofiel neerzetten (Notion of mappen), bijwerken of verhuizen; databases, werkgebieden, aanbod, klanten, samenwerken, vaste taken, geld (Moneybird, btw, kosten), agenda en periodes; dashboard neerzetten of aanpassen. Gebruik bij "zet mijn plannerprofiel neer", "vul mijn plannerprofiel", "werk mijn plannerprofiel bij", "ik wil mijn profiel naar Notion" of "naar mijn mappen", "mijn profiel is verplaatst", "richt mijn planner in", "maak mijn periodes aan", "nieuw werkgebied", "nieuwe klant", "ik werk samen met", "nieuw aanbod in mijn planning", "nieuwe vaste taak", "richt mijn geld in", "koppel Moneybird", "zet mijn dashboard neer", "werk mijn dashboard bij", "zet dit erbij op mijn dashboard", "herstel de weergaven van mijn dashboard", "zet mijn kostendatabase in mijn dashboard", "zet mijn sfeerbeelden op mijn dashboard". Snelkoppelingen: @office-inrichten, @plannerprofiel (oude namen @cockpit-start, @cockpit-profiel).
---

# Private Office inrichten

Deze skill doet twee dingen. Eerst het plannerprofiel: de opbouw neerzetten, hem samen vullen, en later bijwerken of verhuizen. Daarna, als het profiel gevuld is, de inrichting: Notion klaarzetten zodat de planner kan terugrekenen. Werkgebieden, aanbod, klanten en vaste taken vraag je hier zelf en zet je direct in Notion.

## Welk onderdeel

Kijk eerst bovenaan de pagina Mijn plannerprofiel in Notion of er een routeregel staat, en kies dan de eerste die past:

1. Notion is niet bereikbaar of geeft een fout → zeg dat en stop. Dat is iets anders dan geen profiel.
2. Er staat een routeregel en ze wil haar profiel vullen of aanvullen → volg `references/route-bepalen.md` om het te lezen en daarna `references/profiel-vragen.md`.
3. De gebruiker vraagt iets anders over haar profiel zelf (neerzetten, waar het staat, bijwerken, verhuizen, van route wisselen, verplaatst) of zegt @plannerprofiel → volg alleen `references/profiel-neerzetten.md`.
4. Er is nog geen pagina of geen routeregel, wat ze ook vroeg → zeg in één zin dat haar profiel eerst komt, en volg `references/profiel-neerzetten.md`. Uitzondering: vraagt ze alleen om haar leads bij te houden, dan is de plek kiezen (stap 1 tot en met 3 daar) genoeg en ga je daarna door met `references/leadwerkwijze.md`.
5. Anders → de inrichting, hieronder.

## Altijd eerst bij de inrichting

1. `references/route-bepalen.md`: waar het profiel staat, lezen en controleren. Zijn Zo werk ik of Mijn week nog leeg, stel dan eerst de vragen uit `references/profiel-vragen.md` (niet nodig als ze alleen haar leads wil laten bijhouden of alleen haar dashboard wil).
2. `references/principes.md`: modus, vaste principes, schrijfgrenzen, leren van correcties en het rapport.
3. `references/profiel-gebruik.md`: wat elke sectie van het profiel betekent.
4. `references/techniek.md` en `references/notion-structuur.md` zodra je in Notion leest of schrijft.

Zeggen deze SKILL.md en een referentiebestand iets anders, dan gaat deze SKILL.md voor.

Daarna: `references/start.md` (de stappen), `references/geld.md` (je geld, stap 6), `references/sessies.md` (instappen en periodes aanmaken), `references/dashboard.md` (het dashboard neerzetten, stap 11).

## Werkwijze

Volg `references/start.md`, stap voor stap, met de gebruiker erbij. Nooit in een geplande run. Per stap eerst laten zien wat je schrijft, na akkoord meteen wegschrijven.

Vraagt de gebruiker alleen om haar geld ("richt mijn geld in", Moneybird koppelen), doe dan alleen stap 6 van `references/start.md`.

Zegt de gebruiker alleen dat ze met iemand samenwerkt, doe dan alleen het onderdeel Samenwerken uit stap 4 van `references/start.md`.

Vraagt de gebruiker alleen om haar leads bij te houden, volg dan alleen `references/leadwerkwijze.md`.

Vraagt de gebruiker alleen om het dashboard (neerzetten, bijwerken naar een nieuwe versie, iets toevoegen of anders laten zien, weergaven herstellen, leefregels of sfeerbeelden, een module, boekhouding of kostenbron koppelen), volg dan alleen `references/dashboard.md`. Het dashboard zelf staat in `assets/planning-dashboard.html`, naast deze SKILL.md. Werk in een kopie en pas daarin alleen het blok INSTELLINGEN aan.

## Schrijven

- Het profiel neerzetten, bijwerken of verhuizen: zie Schrijven in `references/profiel-neerzetten.md`. De regels hieronder gelden voor de inrichting.
- Notion: de databaselinks, ontbrekende weergaven en het veld Aangemaakt in Projecten, werkgebieden in Area, opties in Aanbod en Wie pakt dit op, klanten in CRM, vaste taken, de geldvelden, Kostenregels en de pagina Mijn geld (stap 6) en periodes. Elk na akkoord.
- Leads: de leadwerkwijze, naast het profiel, na akkoord. De leads zelf schrijft de skill `leads`.
- Moneybird: alleen lezen, nooit schrijven.
- Profiel: Instellingen, en Mijn agenda's als er een agenda bij komt. Werkgebieden, aanbod, klanten en vaste taken gaan naar Notion, niet naar het profiel. De rest van het profiel vul je alleen met de profielvragen, per ronde na akkoord.
- Route mappen: na akkoord één regel in de CLAUDE.md van de afdeling (zie stap 10 van `references/start.md`).
- Dashboard: het ingevulde blok INSTELLINGEN en het artifact van de gebruiker, na akkoord. De werkgebieden komen uit stap 3 en de geldvelden uit stap 6, niet uit het dashboard.
- Geen doelen, omzetregels of weekplannen: dat doen de sessies.

Sluit de inrichting af met het rapport en de volgende stap: eerst een bestaande planning overzetten als die er is (stap 12 van `references/start.md`), daarna de eerste sessie. Start zelf geen sessie.
