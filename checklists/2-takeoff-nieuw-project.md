# Checklist 2 — Take-Off: Nieuw Project Starten

*Werkboek deelnemer · Vibe Coding met AI*

Bij elk nieuw project. Vóór je één prompt naar de AI stuurt.

Een piloot doorloopt vóór elke start een vaste reeks van controles. Geen uitzonderingen, ook niet voor een korte vlucht. Voor jou: deze checklist voorkomt dat je voor de derde keer dezelfde fout maakt aan het begin van een project.

Tijdsindicatie: 60-90 minuten voor een serieus project. 15 minuten voor een prototype.

---

## Sectie A — Projectdefinitie

☐ **Projectnaam gekozen.** Kort, herkenbaar, zonder spaties of speciale tekens. Voorbeeld: `lead-research-tool`, niet `Mijn Geweldig Project (V2)`.
☐ **PRD-light ingevuld** volgens het sjabloon. Drie zinnen, drie features, drie niet-features.
☐ **Eén concrete persona benoemd** in plaats van "iedereen". Je weet zijn rol, zijn frustratie en zijn typische use case.
☐ **Succescriterium in één meetbare zin** geformuleerd. "Persona X gebruikt het minstens Y keer per Z."

---

## Sectie B — Mappenstructuur en bestanden

☐ **Een nieuwe map** voor het project in je `~/Vibe-coding/`-structuur.
☐ **`prd.md`** aangemaakt en gevuld.
☐ **`briefing.md`** aangemaakt (start leeg — wordt gevuld na je eerste denkpartner-sessie).
☐ **`chunk-lijst.md`** aangemaakt (start leeg — wordt gevuld na je eerste plan-prompt).
☐ **`besluiten-archief.md`** aangemaakt (hierin gaan afgewezen alternatieven en oude beslissingen).
☐ **`schuld-register.md`** aangemaakt op basis van het sjabloon.

---

## Sectie C — Repository en versiebeheer

☐ **Een nieuwe repository aangemaakt op GitHub** met dezelfde projectnaam.
☐ **Repository ingesteld als privé** (kan altijd later openbaar gezet worden, andersom is moeilijker).
☐ **README.md** met één paragraaf wat het project is en voor wie.
☐ **`.gitignore`-bestand** aangemaakt dat in elk geval `.env`, `node_modules/`, `dist/`, `.DS_Store` uitsluit.
☐ **Je Full-Stack Builder gekoppeld** aan deze repo. *(In Lovable: Connect to GitHub vanuit project settings.)*

---

## Sectie D — Agent-context (CLAUDE.md / AGENTS.md)

Dit is **Laag "Agent Instructies"** uit het AI Briefen-raamwerk. Persistente regels die elke AI-sessie automatisch leest. Voor Claude Code: `CLAUDE.md`. Voor Codex/OpenAI agents: `AGENTS.md`. Voor de meeste Full-Stack Builders: een vergelijkbaar bestand of een setting in het project.

☐ **`CLAUDE.md` (of equivalent) aangemaakt** in de root van je project.
☐ **Project-pitch in één paragraaf** bovenaan het bestand.
☐ **Tech-stack opgesomd** — welk platform, welke database, welke externe API's.
☐ **Coderingsconventies vastgelegd.** Bijvoorbeeld: "geen comments tenzij de bedoeling niet duidelijk is uit de naamgeving."
☐ **Negatieve ruimte expliciet** — wat de AI niet mag doen zonder bevestiging (bijvoorbeeld: "geen nieuwe dependencies installeren zonder eerst te vragen").
☐ **Lengte gecheckt — onder twee A4.** Te lang werkgeheugen kost tokens en versmurft focus.

### Mini-template voor `CLAUDE.md`

```markdown
# [Projectnaam] — Agent-instructies

## Wat is dit project?
[Eén paragraaf. Wat bouwen we, voor wie, wat is het kernprobleem?]

## Tech-stack
- Platform: [Lovable / Bolt / Cursor / ...]
- Database: [Supabase / Neon / ...]
- Externe API's: [Perplexity / Stripe / ...]
- Hosting: [intern / Vercel / ...]

## Werkwijze
- Voordat je code schrijft: geef een plan in maximaal vijf stappen.
- Voordat je dependencies toevoegt: vraag eerst om bevestiging.
- Voordat je bestanden buiten je opdracht aanraakt: vraag eerst om bevestiging.

## Conventies
- [Naamgeving, taal van comments, error handling, ...]

## Negatieve ruimte
- Geen hardgecodeerde geheimen.
- Geen handmatige database-wijzigingen — alles via migrations.
- Geen "tijdelijke oplossingen" zonder ze in `schuld-register.md` te noteren.

## Status & openstaande beslissingen
[Wat is er klaar? Wat staat open? Welke richting hebben we expliciet niet gekozen?]
```

---

## Sectie E — Sources, MCPs en context-bronnen

Dit is **Laag "Context Engineering"**. Welke externe informatie heeft de AI op tafel?

☐ **Externe API's** die je nodig hebt geïdentificeerd. Per API: ben je geregistreerd? Heb je een sleutel? Staat hij in je wachtwoordmanager?
☐ **MCP-servers of integraties** (voor wie geavanceerder werkt) geconfigureerd in je IDE of agent-omgeving.
☐ **Een `sources.md` of vergelijkbaar bestand** dat opsomt: welke bronnen mag de AI raadplegen, welke niet?
☐ **Voorbeeld-data** voorbereid voor wanneer de AI begint zonder echte API-calls.

---

## Sectie F — Memory en project-geheugen

☐ **Een vaste plek voor `briefing.md`** afgesproken waar je serialization-output bewaart.
☐ **Een vaste plek voor `besluiten-archief.md`** waar je verworpen alternatieven heen verhuist.
☐ **(Optioneel) Een persistent geheugen geactiveerd** als je IDE of agent dit ondersteunt — bijvoorbeeld het ingebouwde geheugen van Claude Code of een MCP-memory-server.

---

## Sectie G — Skills, sjablonen en herbruikbaar werk

Wie meerdere projecten doet, ontwikkelt patronen. Skills zijn herbruikbare instructiesets die je per project niet hoeft over te doen.

☐ **Je drie sleutelsjablonen** uit het werkboek (PRD, Prompt-cheatsheet, Diff-review-checklist) opgehaald in je `03-templates/`-map.
☐ **(Optioneel) Een eigen *skill-folder*** waarin je herbruikbare prompts bewaart: jouw favoriete CRAFTER-varianten, jouw favoriete code-stijl-instructie, jouw favoriete commit-bericht-format.
☐ **Een eerste reflex om elke nieuwe nuttige instructie** te bewaren in plaats van te hertypen.

---

## Sectie H — Eerste werksessie voorbereid

☐ **Een denkpartner-sessie ingepland** als eerste echte sessie (zie sjabloon Brainstormen vóór Briefen).
☐ **Een tijdsblok van minstens 90 minuten** gereserveerd zonder onderbrekingen.
☐ **Buddy ingelicht** dat je een nieuw project bent gestart, met een korte pitch.
☐ **Je werkbladen klaar:** schuld-register, security-quickcheck, recovery-besluitenboom, prompt-cheatsheet.

---

## Eindbeoordeling

Alle vinkjes uit secties A-D + tenminste E en H ingericht = **clear for take-off**. Je eerste werksessie kan beginnen.

Eén of meerdere ontbrekend? Doe ze nu af. Vibe coding zonder Take-Off-discipline is hetzelfde als opstijgen zonder vluchtplan: het lijkt op tijdwinst tot je twee uur later de richting kwijt bent.
