# Navigeer Kaart 🗺️
## Navigeer door deze wiki heen.
- [1. Analyse 🔎]()
- [2. Ontwerpen ✏️]()
- [3. Bouwen 🛠️]()
- [4. Testen 🧪]()
- [5. Integreren 📈]()
- [Werklog 📅]()

## Navigeer door deze repository heen.
- [Bekijk code die ik heb gebruikt]()
- [Bekijk alle issues]()
- [Bekijk alle afgronde issues]()



# 1. Analyse 🔎

## Opdrachtomschrijving

### Briefing
Informatie hierover

### Doel van deze opdracht
> Je leert met een team een website ontwerpen en bouwen op basis van een bestaande API.

### Werkwijze

### Aanpak inrichten ontwikkelomgeving
- [x] Lees de instructies van deze leertaak zorgvuldig door.
- [x] Onderzoek wat je allemaal kan doen met de [WHOIS API](https://whois.fdnd.nl/).
- [x] Bespreek met jouw team wat je aan werk verwacht, en vul een [teamvanvas](https://github.com/fdnd-task/your-tribe-team-canvas) in
- [x] Bedenk hoe jullie gaan samenwerken en plan de belangrijke momenten in. Gebruik Github Projectboard om dit te organiseren


# 2. Ontwerpen ✏️

## Schetsen
### Desktop
![Screenshot 2024-03-08 at 13 01 50](https://github.com/driezie/server-side-rendering-server-side-website/assets/80174866/7d2d13e0-7754-4f26-9972-09f8727a0a40)

### ULM-diagram
![Screenshot 2024-03-08 at 13 01 10](https://github.com/driezie/server-side-rendering-server-side-website/assets/80174866/81c6b6da-ce75-4d4c-859d-4745636291ea)


## Wireflow interactie schetsen

### wireflow / breakdown schets

# 3. Bouwen 🛠️
## Mijn aanpak bouwfase

- [x] Fork deze leertaak en clone deze op jouw computer.
- [x] Open deze leertaak in jouw editor (bijv. Visual Studio Code).
- [x] Open de terminal en voer het commando npm install in. Je gebruikt NPM om Express inclusief alle afhankelijkheden te installeren.
- [x] Start je server met npm start, en onderzoek wat de code op dit moment doet.
- [x] Pas alles aan naar eigen wens.

Materiaal bouwfase
- [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
- [EJS - Embedded JavaScript templating](https://ejs.co/)
- [Control Flow in JavaScript: Loops](https://dev.to/pszponder/control-flow-in-javascript-loops-26bd)

## Mobile-first
Ik wil in dit project mobile-first maken. Deze wordt full screen op mobiel en krijgt wit-spacing als het device groter is

## Code
Hier laat ik een paar verschillende codes zien en de keuzes die ik heb gemaakt om dit te programeren.


# 4. Testen 🧪


# 5. Integreren 📈
## Gebruiken van branches
Bij dit project maar ook net zoals de profile-card geen gebruik van branches. Want omdat we allemaal werken in verschillende repo's vind ik dit niet nodig om te gebruiken

## Merge
Tot nu toe heb ik nog geen gebruik gemaakt van merge requests

## Live zetten op Github
Hier is de live link naar mijn website [driezie-sprint-7-squad.cyclic.app/](https://driezie-sprint-7-squad.cyclic.app/)


# Definition of done (DOD)
- [x] Je hebt een website voor je squad ontworpen en gemaakt met Node en de WHOIS API
- [x] Je website is online gepubliceerd
- [x] Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je iteratieve werkwijze is gedocumenteerd in de Wiki
- [x] Je hebt comments in je Node-code waarmee de code is uitgelegd
- [x] Je hebt comments in de EJS bestanden waarmee een loop en/of andere code is uitgelegd
- [ ] Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Node is, wat Express is en wat EJS doet

# Mijn Werklog 📅

Bij deze werklog heb ik een dagelijkse bericht vermeld op welke dag wat ik heb ik heb gemaakt.

### Quick navigate

- [Dag 4 t/m 8 | Datum 04-03-24 t/m 08-02-24]()
- [Dag 11 | Datum 11-03-24]()

# Logs

## Dag 4 t/m 8 | Datum 04-03-24 t/m 08-02-24
> Schetsen gemaakt en uitgewerkt, hosting laten werken, issue gefixed

In deze hebben ik, mijn groepje en de opdrachtgever een gesprek gehouden over waar de website
over gaat en wat de belangrijke dingen zijn om onthouden. Hierbij hebben we een briefing gemaakt en
een debriefing. Deze debriefing hebben we opgestuurd naar de opdrachtgever zodat zij deze
debriefing in kan kijken en kan bevestigen of wij de briefing goed hebben ingevuld. Zo wordt voor
iedereen duidelijk wat er uiteindelijk gemaakt moet worden.

Hierna zijn wij begonnen met schetsen. Ik heb er zelf voor gekozen om het ontwerp van de app te
herbouwen in Figma. Het bouwen in Figma is voor mij makkelijker zo kan ik namelijk sneller mijn
ontwerp aanpassen en bewerken. Ik heb een schets gemaakt, een breakdownschets, een ULM-
diagram en een sitemap met alle API calls.

Hierna ben ik aan de slag gegaan met het programmeren van de applicatie. Ik heb in deze paar dagen
verschillende fouten gevonden in het data model. Hierbij heb ik samen met de opdrachtgever (Suus)
een fix uitgevoerd.

### Wat heb je allemaal gedaan vandaag?
- [x] [Schetsen, breakdownschetsen, ULM-diagram,](https://github.com/driezie/server-side-rendering-server-side-website/wiki#2-ontwerpen-%EF%B8%8F).
- [x] Schetsen uitgewerkt in Figma.
- [x] [Repositorie](https://github.com/driezie/server-side-rendering-server-side-website) geforked vanuit [server-side-rendering-server-side-website](https://github.com/fdnd-task/server-side-rendering-server-side-website).
- [x] Begin gemaakt aan API calls.
- [x] Hosting gefixed via [Vercel](https://vercel.com/) zodat ik in 1 click kan hosten op mijn [mijn domain](https://tumi-mundo.driezie.studio/).
- [x] Issue met gebruikers gefixed in de database samen met Suus. (**Issue 1:** Language inside [story](https://fdnd-agency.directus.app/admin/content/tm_story) instead of in [playlist](https://fdnd-agency.directus.app/admin/content/tm_playlist). **Issue 2:** Audio voice settings instead of inside the profile of the audio speaker)

## Dag 11 | Datum 11-03-24
> Issue opgekost, Fetch probleem fix, styling aangepast, componenten gemaakt

Vandaag heb ik een nieuw probleem gevonden in het datamodel. Ik kon de verbanden tussen de verhalen en de afspeellijsten niet zien. Ik ging ervan uit dat dit te maken had met rechtenproblemen, en dat bleek uiteindelijk ook zo te zijn. Samen met [Justus](https://github.com/ju5tu5) heb ik naar het probleem gekeken en het opgelost. Het verbaasde me wel dat de rest van mijn team met dezelfde database werkte, maar niemand had gemeld dat dit niet werkte, terwijl het een cruciaal probleem was.

Nadat ik dit had opgelost, heb ik op school wat functies toegevoegd voor de URL-structuur, zodat je nu vanuit de afspeellijsten naar het verhaal kunt gaan door de afspeellijst-slug en vervolgens de verhaal-slug toe te voegen. Dit zorgt ervoor dat de URL van de pagina er beter uitziet en overzichtelijker is. Dit was ook een van de belangrijke punten die ik wilde afronden.

Thuis heb ik verder gewerkt aan de vormgeving van de pagina, zodat alles er goed uitzag. Ik heb CSS-code hergebruikt om mijn verhalen en afspeellijsten te stylen door CSS-eigenschappen te hergebruiken en hiervan componenten te maken.

Uiteindelijk heb ik met slechts een simpele klik de pagina/repo gehost op mijn domein [tumi-mundo.driezie.studio](https://tumi-mundo.driezie.studio/). Deze bevindt zich nu in een repo op mijn subdomein. Verder heb ik nog wat kleine optimalisaties in de code aangebracht door overbodige spaties en regelafbrekingen te verwijderen.

### Wat heb je allemaal gedaan vandaag?
- [x] Nieuw probleem in de database gevonden en gemeld bij [Justus](https://github.com/ju5tu5) om toegang te krijgen tot informatie waar we nog geen toegang toe hadden.
- [x] Fetch-probleem opgelost waardoor ik geen normale fetch-methode kon gebruiken voor de API-verbinding. [Stackoverflow | node-fetch by Alex Stroescu](https://stackoverflow.com/questions/69087292/requirenode-fetch-gives-err-require-esm).
- [x] [Styling aangepast in style.css](https://github.com/driezie/server-side-rendering-server-side-website/blob/main/public/style/style.css).
- [x] Componenten gemaakt voor de [afspeellijstkaart](https://github.com/driezie/server-side-rendering-server-side-website/blob/main/views/components/playlist-card.ejs) en [verhaalkaart](https://github.com/driezie/server-side-rendering-server-side-website/blob/main/views/components/story-card.ejs).

# Criteria
_Definitions of done_

Deze opdracht is done als:

- [x] Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API
- [x] Je website is online gepubliceerd
- [ ] Je hebt je proces bijgehouden in de Wiki
- [ ] Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren
- [ ] Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen
- [ ] Je toont aan dat je in de bouwfase verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren





