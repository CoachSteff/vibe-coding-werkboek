# Sjabloon — Security-quickcheck

*Werkboek deelnemer · Vibe Coding met AI*

Eén keer per week vijftien minuten. Vóór elke release of publieke deel.

Loop alle zes vragen door. Per vraag: ja / nee / twijfel. Bij twijfel of nee: vraag de AI om te helpen oplossen vóór je doorgaat met nieuwe features.

---

## De zes vragen

### 1. Zitten er hardgecodeerde geheimen in mijn code?

Geheimen zijn: API-sleutels, wachtwoorden, database-URLs met inloggegevens, OAuth tokens.

**Hoe controleren.**
- Zoek in je code naar strings die beginnen met `sk_`, `pk_`, `Bearer `, `eyJ`.
- Zoek naar variabelen genaamd `password`, `apiKey`, `secret`, `token` met een ingevulde waarde.
- Vraag aan de AI: *"Scan deze code op hardgecodeerde geheimen. Lijst elke verdachte string met regelnummer."*

**Bij positief resultaat.** Verplaats alles naar environment variables (`.env`-bestand). Voeg `.env` toe aan `.gitignore`. Roteer eventuele al gelekte sleutels.

☐ Geen geheimen in code  ☐ Twijfel  ☐ Gevonden — actie ondernomen

---

### 2. Heeft elke gevoelige pagina een authenticatie-check?

Gevoelige pagina's: admin-secties, dashboards met klantdata, instellingenpagina's, betaalpagina's.

**Hoe controleren.**
- Open elke pagina in een privé-venster zonder ingelogd te zijn.
- Komt je inhoud zichtbaar? Dan ontbreekt auth.
- Vraag aan de AI: *"Welke routes in deze applicatie zijn beschermd door een auth-check en welke niet? Geef een lijst."*

**Bij positief resultaat.** Voeg auth-middleware toe per route. Test elke route opnieuw zonder ingelogd te zijn.

☐ Alle gevoelige routes beschermd  ☐ Twijfel  ☐ Lek gevonden — actie ondernomen

---

### 3. Heeft mijn database row-level security (RLS) ingesteld?

Bij Supabase en vergelijkbare databases: zonder RLS is elke ingelogde gebruiker in staat om de data van *andere* gebruikers op te halen.

**Hoe controleren.**
- Open je database-paneel (bv. Supabase studio).
- Per tabel: staat RLS aan? Zijn er policies die zinvol zijn (bv. *users can only read their own rows*)?
- Vraag aan de AI: *"Welke tabellen in mijn Supabase-database hebben RLS aan en welke beleidsregels staan ingesteld?"*

**Bij positief resultaat.** Zet RLS aan voor alle gebruiker-data-tabellen. Schrijf policies die alleen eigen rijen tonen.

☐ RLS aan + policies correct  ☐ Twijfel  ☐ Open tabellen gevonden — actie ondernomen

---

### 4. Worden gebruikersinvoer-velden gevalideerd en gesaneerd?

Een gebruiker die JavaScript in een formulier plakt, kan je site overnemen (cross-site scripting). Een gebruiker die rare karakters in een database-veld stopt, kan je queries kapen (SQL injection).

**Hoe controleren.**
- Test elk inputveld met: `<script>alert('test')</script>`. Verschijnt er een popup? XSS-lek.
- Test elk inputveld met: `'; DROP TABLE users; --`. Crasht je app of verwijdert hij data? SQL-injection-lek.
- Vraag aan de AI: *"Welke gebruikersinvoer-velden in deze applicatie worden gevalideerd en welke niet? Welke risico's zie je?"*

**Bij positief resultaat.** Voeg input-validatie toe. Voor moderne stacks (React + Supabase) wordt veel dit automatisch afgevangen — toch zelf checken.

☐ Alle inputs gevalideerd  ☐ Twijfel  ☐ Lek gevonden — actie ondernomen

---

### 5. Heeft mijn applicatie een rate limit op gevoelige endpoints?

Rate limiting is hoe je voorkomt dat iemand 100 keer per seconde je login-pagina probeert (brute force) of je dure API duizenden keren aanroept.

**Hoe controleren.**
- Probeer zelf je login-formulier 50 keer met fout wachtwoord. Word je geblokkeerd?
- Vraag aan de AI: *"Welke endpoints in deze applicatie hebben rate limiting en welke niet?"*

**Bij positief resultaat.** Voor MVP: minstens een rate limit op login en op endpoints die externe API's aanroepen (kostenrisico).

☐ Rate limits op login + dure endpoints  ☐ Twijfel  ☐ Niet ingesteld — actie ondernomen

---

### 6. Wordt er waar nodig HTTPS gebruikt en zijn cookies veilig ingesteld?

Voor Full-Stack Builders is HTTPS standaard aan. Cookies-configuratie is dat vaak niet.

**Hoe controleren.**
- Begint je URL met `https://`? Goed. Begint hij met `http://`? Niet goed.
- Open de developer tools, tab "Application" of "Storage", subtab "Cookies". Staan je session cookies op `Secure` en `HttpOnly`?

**Bij positief resultaat.** Praat met je platform of je AI over hoe je cookie-flags correct instelt.

☐ HTTPS + Secure/HttpOnly cookies  ☐ Twijfel  ☐ Niet correct — actie ondernomen

---

## Eindbeoordeling

**Zes keer ja.** Je MVP heeft een redelijke security-basis. Niet onfeilbaar, wel verantwoord.

**Een of twee twijfels.** Pak ze deze week aan voordat je nieuwe features bouwt.

**Drie of meer twijfels of een actieve "lek gevonden".** Stop met feature-ontwikkeling tot je ze hebt opgelost. Eén security-incident kost je meer reputatie dan vijf nieuwe features je opleveren.

---

## Voor wie meer wil

Voor projecten die echt gebruikers gaan dragen (betalend of met persoonsgegevens), is deze quickcheck het *minimum*. Niet de maximum. Laat één keer per kwartaal een security-professional naar je project kijken. Dat hoeft geen ontwikkelaar te zijn die de code heeft geschreven.

De **OWASP Top 10** is de canonieke lijst van veelvoorkomende web-kwetsbaarheden. Toegankelijk geschreven, ook voor niet-technische bouwers.
