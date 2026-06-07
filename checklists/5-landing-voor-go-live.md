# Checklist 5 — Landing: Vóór Go-Live

*Werkboek deelnemer · Vibe Coding met AI*

Vóór elke publieke release of brede uitrol. Niet wanneer "het werkt" — wanneer je het écht aan vreemden toevertrouwt.

Een piloot landt niet door te hopen dat het gaat. Hij doorloopt een vaste landingsprocedure, ook na duizenden vluchten. Voor jou: de Landing-checklist voorkomt dat je tweemaandelijkse Slack-melding *"de site is down, kan iemand..?"* een gewoonte wordt.

Tijdsindicatie: 2-4 uur voor een eerste release. 1 uur voor herhaalreleases.

---

## Sectie A — Functionaliteit en testen

☐ **De drie kernfeatures uit mijn PRD werken** eind-tot-eind voor een gewone gebruiker.
☐ **Voor elke feature heb ik vijf scenario's getest:**
  - Het normale geval (happy path).
  - De lege invoer.
  - De extreem lange of complexe invoer.
  - Invoer met speciale tekens of andere talen.
  - Een trage of falende externe API.

☐ **Een persoon die mij niet kent heeft het getest** zonder vooraf uitleg.
☐ **Niet-features uit mijn PRD zijn niet ingebouwd.** Discipline op scope.
☐ **Iedere bekende bug heb ik gedocumenteerd** in mijn schuld-register, met aanpakdatum.

---

## Sectie B — Security-quickcheck volledig

☐ **Geen hardgecodeerde geheimen** in mijn codebase. Gescand met AI-prompt.
☐ **Alle gevoelige routes beschermd** met authenticatie. Getest in privé-venster.
☐ **Row-Level Security aan** op tabellen met gebruiker-data. Policies gecontroleerd.
☐ **Inputvelden gevalideerd** tegen XSS en SQL-injection. Twee testpayloads geprobeerd.
☐ **Rate limits ingesteld** op login en dure API-endpoints.
☐ **HTTPS verplicht** met `https://`. Geen lekkende `http://` redirects.

---

## Sectie C — Hosting en deployment

☐ **Productieomgeving gescheiden** van development en staging.
☐ **Custom domein gekoppeld** of bewust gekozen voor het platform-domein.
☐ **Environment variables ingesteld** in mijn hosting-platform — niet in code.
☐ **Build-versie geverifieerd** — debug-modus uit, geen source maps publiek.
☐ **Een rollback-plan klaar:** ik weet hoe ik binnen 5 minuten naar de vorige versie terugkeer.

---

## Sectie D — Monitoring en zichtbaarheid

☐ **Een uptime-monitor geactiveerd** (Better Uptime, Checkly of vergelijkbaar) op de hoofdpagina.
☐ **Een basis error-tracker ingesteld** (Sentry minimaal voor frontend; ideaal ook backend).
☐ **Een alert-kanaal afgesproken:** ik krijg een melding wanneer iets stuk gaat, *vóór* mijn klanten me bellen.
☐ **De allerbelangrijkste 1-2 metrics gemonitord** (aantal gebruikers, foutpercentage of vergelijkbaar).

---

## Sectie E — Data en backups

☐ **Automatische dagelijkse backups** van mijn database ingeschakeld.
☐ **Point-in-time recovery** beschikbaar als mijn platform het biedt.
☐ **Ik heb één keer een test-restore gedaan** — niet vertrouwd dat backups "wel zullen werken".
☐ **GDPR-conformiteit** waar van toepassing: ik weet welke persoonsgegevens ik bewaar, waar ze leven en hoe ik ze kan verwijderen op verzoek.

---

## Sectie F — Communicatie en documentatie

☐ **Een korte handleiding voor de eindgebruiker** geschreven (één pagina of een korte video).
☐ **Een privacy-statement gepubliceerd** als ik persoonsgegevens verwerk.
☐ **Algemene voorwaarden of disclaimer** zichtbaar voor betalende of risicovolle use cases.
☐ **Een contact-kanaal** voor wanneer iemand een probleem heeft (mail, een formulier, niet enkel mijn LinkedIn).
☐ **Een verwachtingsbeheer-zin op de site:** dit is een nieuwe applicatie, bugs zijn welkom als feedback.

---

## Sectie G — Operationele paraatheid

☐ **Mijn schuld-register is up-to-date** en realistisch.
☐ **Mijn `briefing.md` weerspiegelt de huidige staat** van het project.
☐ **Mijn `CLAUDE.md` is opgeschoond** en niet langer dan nodig.
☐ **Ik weet wat de eerste drie dingen zijn** die ik na lancering ga doen: monitor, verzamel feedback, schakel snel bij.
☐ **Mijn buddy weet dat ik live ga** en is bereikbaar in de 48 uur na launch.

---

## Sectie H — Persoonlijke check

☐ **Ik heb dit niet onder tijdsdruk uitgerold** omdat een externe deadline knelde.
☐ **Ik heb geen "tijdelijke" workaround in de allerlaatste 72 uur** nog ingebouwd.
☐ **Ik durf dit aan mijn buddy te tonen** zonder eerst uitleg te geven over wat hij beter niet doet.
☐ **Ik heb 48 uur uitgetrokken** om beschikbaar te zijn voor problemen die opduiken.

---

## Indien je twijfelt — wacht 24 uur

Drie of meer ongeantwoorde vinkjes in secties A-D? Geen go-live. Wacht. Repareer. Test opnieuw. Eén security-incident bij launch kost je meer reputatie dan vijf uur uitstel kost vertrouwen.

Drie of meer ongeantwoorde vinkjes in secties E-H? Je mag launchen, maar wacht 24 uur en gebruik die tijd om Sectie E op orde te krijgen. Backups zonder restore-test zijn theater.

---

## Direct na de landing *(eerste 48 uur)*

☐ **Eerste 30 minuten:** zelf de happy path doorlopen alsof je een nieuwe gebruiker bent.
☐ **Eerste 4 uur:** elke 30 minuten je monitor-dashboard checken.
☐ **Eerste 24 uur:** beschikbaar voor het contact-kanaal.
☐ **Na 48 uur:** eerste mini-retrospectief — wat ging goed, wat verbaasde, wat sluip-bug verscheen?

---

## De gouden landing-regels

- **Een live applicatie is een toezegging aan je gebruikers.** Behandel hem als een belofte, niet als een experiment.
- **Geen geheim is "te klein om uit te lekken".** Eén verloren API-sleutel kost je honderden euros of je geloofwaardigheid.
- **Een onbestaande monitor is de gevaarlijkste monitor.** Beter een lichte tracker die werkt dan een geavanceerde tool die je nooit hebt ingesteld.
- **Vroege gebruikers vergeven veel — maar geen onveiligheid.** Bugs accepteren ze. Datalekken niet.

---

*"Any landing you can walk away from is a good landing."* — een geruststellende gedachte voor wanneer je eerste launch niet perfect verloopt. Het doel is niet feilloos. Het doel is veilig, herstellbaar en op tijd geleerd.
