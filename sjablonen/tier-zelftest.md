# Sjabloon — Tier-zelftest (Vibecoders Institute)

*Werkboek deelnemer · Vibe Coding met AI*

Eén keer per maand, vijftien minuten. Vergelijk met de vorige maand.

Stelregel bij elke vraag: vink alleen aan wanneer je dit gedrag **in minstens drie van je laatste vijf projecten consistent** vertoont. Een sporadische "ja" telt niet als ja.

---

## Level I — Certified Practitioner (Competence)

### Basismethodologie

☐ Ik schrijf voor elk serieus project een PRD (light of volwaardig) voordat er code wordt gevraagd
☐ Ik knip mijn werk in chunks van 10-15 minuten en check na elke chunk
☐ Ik schrijf prompts volgens een raamwerk (CRAFTER of vergelijkbaar) in plaats van impulsief te typen
☐ Ik vraag de AI eerst om een plan voordat ik om code vraag
☐ Ik laat de AI eerst verhelderende vragen stellen voordat hij begint

### Reviewen en versiebeheer

☐ Ik doe een Diff-review op elke AI-wijziging volgens de vijf-vragen-checklist
☐ Ik gebruik Git en commit na elke werkende chunk
☐ Ik weet hoe ik naar een vorige commit terugrol wanneer een sessie ontspoort

### Herkenning en herstel

☐ Ik herken Context Rot wanneer het optreedt
☐ Ik gebruik de Serialization Prompt om context te bewaren tussen sessies
☐ Ik time-box mijn debugging op 25 minuten
☐ Ik gebruik de Recovery-besluitenboom om de juiste herstelstrategie te kiezen

### Hygiëne

☐ Ik houd een Schuld-register bij en pak minstens één punt per maand aan
☐ Ik doe wekelijks de Security-quickcheck
☐ Ik test elke feature op minstens vijf scenario's (happy path, lege invoer, lange invoer, speciale tekens, API-failure)

### Buddy- en peer-werk

☐ Ik heb een vaste diff-review-buddy en spreek minstens maandelijks samen werk door
☐ Ik kan mijn project in drie zinnen uitleggen aan iemand die het niet kent

**Score Level I.** Zestien vinkjes mogelijk. Twaalf of meer + alle vier de categorieën gedeeltelijk afgevinkt = je bent Level I.

---

## Level II — Fluency (Optimization)

*Vinkje voor deze sectie alleen wanneer Level I-vinkjes consistent staan.*

### Token-efficiëntie en context

☐ Mijn `CLAUDE.md` of system prompt is korter dan twee A4 en wordt maandelijks opgeschoond
☐ Ik beheer expliciet de "negatieve ruimte" — wat de AI niet mag doen — in mijn projectspecificatie
☐ Ik werk structureel met de vier lagen van het AI Briefen-raamwerk (Agent Instructies, Intent Engineering, Context Engineering, Prompt Crafting)
☐ Mijn projectspecificatie schaduwt mijn werkelijke staat — geen achterhaalde secties

### Modellen en evaluatie

☐ Ik werk afwisselend met verschillende modellen en weet welk model voor welk type taak past
☐ Ik heb minstens één evaluatieroutine ingebouwd in mijn project (handmatige steekproef of LLM-as-a-judge)
☐ Ik meet minstens één van de vier sleutelmetrieken structureel (Grounding, Instruction Following, Tool Use, Trajectory)

### Proactief in plaats van reactief

☐ Ik voorkom technische schuld door bewust te kiezen wanneer een workaround echt mag blijven staan
☐ Ik schrijf evaluatiebare succescriteria in elke PRD
☐ Ik draai shadow-vergelijkingen wanneer ik majeure veranderingen doorvoer

### Mentoring

☐ Ik help andere bouwers uit Level I-valkuilen zonder hun project over te nemen
☐ Ik kan iemands prompt herschrijven en hardop uitleggen waarom mijn versie beter werkt

**Score Level II.** Elf vinkjes mogelijk. Acht of meer + Level I volledig = je bent Level II.

---

## Level III — Distinguished Architect (Vision)

*Vinkje voor deze sectie alleen wanneer Level II-vinkjes consistent staan.*

### Systemisch denken

☐ Ik ontwerp het *gebruik* van AI in een organisatie, niet alleen het bouwen *met* AI
☐ Ik definieer evaluatiestandaarden die voor meerdere projecten of teams werken
☐ Ik beoordeel nieuwe tools en frameworks op systemische fit, niet op hype
☐ Ik kan de relatie tussen mens en AI-agent verwoorden voor niet-technische stakeholders

### Governance en ethiek

☐ Ik bewaak actief welke beslissingen aan AI worden uitbesteed en welke menselijk blijven
☐ Ik heb gedocumenteerde standpunten over welke gebruikssituaties verantwoord zijn en welke niet
☐ Ik begeleid organisaties of teams in hun AI-adoptiestrategie

### Praktijk-verbondenheid

☐ Ik bouw zelf nog steeds — minstens één project per kwartaal als hands-on bouwer
☐ Mijn architectuurbeslissingen worden door werkende prototypes ondersteund, niet alleen door theorie

### Visie

☐ Ik heb een geformuleerde visie op de evolutie van Software 3.0 die ik in beslissingen toepas
☐ Ik draag bij aan de bredere community — via schrijven, spreken, mentoring of opensource

**Score Level III.** Elf vinkjes mogelijk. Acht of meer + Level I & II volledig + minstens twee jaar consistente praktijk = je bent Level III.

---

## Hoe je deze test gebruikt

**Eerlijkheid wint van elegantie.** De Tier-zelftest is een spiegel voor jezelf. Vinkjes die je halfslachtig invult bedriegen alleen jezelf.

**Buddy-kalibratie.** Geef je ingevulde test aan je buddy. Vraag: *"waar zou jij een vinkje weghalen?"* Drie keer per jaar is genoeg.

**Trends meten.** Houd elke maandelijkse score bij in een eenvoudig sheet:

| Maand | Level I | Level II | Level III | Tier-conclusie |
|---|---|---|---|---|
| Juni 2026 | 9 / 16 | 0 / 11 | 0 / 11 | Aspirant Level I |
| Juli 2026 | ... | ... | ... | ... |

**Stagnatie is een signaal.** Drie maanden lang dezelfde score = je hebt een plateau. Pak één specifiek vinkje vast en oefen het bewust de komende maand.

**Niveau is gedrag, geen titel.** Een tier wordt niet behaald in een examen. Hij wordt aangetoond in projecten. Een Level II-gedrag dat je vandaag laat zien, kan morgen niet meer waar zijn als je discipline verslapt.

---

## Voor wie groei-spurts wil

Je grootste groei zit niet in *meer vinkjes proberen aan te krijgen* maar in **één vinkje per maand bewust oefenen**.

- Maand 1: kies één gedrag uit je dichtstbijzijnde tier dat je nog niet doet.
- Maand 1: oefen dit gedrag op elk project, elke dag.
- Maand 2: voeg een tweede gedrag toe.

In zes maanden van consequente oefening verschuif je tiers. Iedere bouwer kan Level II bereiken in 12-18 maanden van serieuze praktijk. Het is geen kwestie van talent. Het is kwestie van ritme.
