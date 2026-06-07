# Sjabloon — Prompt-cheatsheet (CRAFTER-raamwerk)

*Werkboek deelnemer · Vibe Coding met AI*

Eén pagina om naast je laptop te leggen. Vier veelgebruikte prompt-varianten plus het CRAFTER-raamwerk om je eigen prompts mee te bouwen.

---

## Het CRAFTER-raamwerk

```
C — Context             Waar zit ik in mijn project? Wat is relevant?
R — Role                Welke expertise vraag ik aan de AI?
A — Action              Wat moet er gebeuren? Actief werkwoord.
F — Format              Hoe moet de output eruit zien?
T — Target audience     Voor wie is deze output?
E — Examples            Eén of twee voorbeelden van wat goed is.
R — Refining rules      Wat moet de AI expliciet NIET doen?
```

**Stelregel.** Niet elke prompt heeft alle zeven blokken nodig. Voor simpele vragen volstaan C+R+A. Voor serieus werk bouw je de hele set op.

---

## Variant 1 — De Build-prompt

*Voor het bouwen van een nieuwe feature of chunk.*

```
[Context]
Ik werk aan [project] gebouwd in [platform]. Tot nu toe werkt [wat al draait].
Nu wil ik [nieuwe feature] toevoegen.

[Role]
Gedraag je als een ervaren ontwikkelaar met focus op eenvoud.

[Action]
Bouw [feature] zodanig dat [gewenst gedrag].

[Format]
Geef eerst een plan in maximaal vijf stappen. Wacht op mijn akkoord
voordat je code schrijft. Daarna: implementeer alleen stap 1.

[Target audience]
Eindgebruiker is [beschrijving]. Geen technische achtergrond.

[Examples]
Een goed voorbeeld van de gewenste output: [voorbeeld].

[Refining rules]
- Voeg geen nieuwe dependencies toe zonder eerst te vragen.
- Verander niets aan bestaande styling.
- Stel mij drie verhelderende vragen voordat je het plan schrijft.
```

---

## Variant 2 — De Debug-prompt

*Wanneer iets niet werkt en je niet weet waarom.*

```
[Context]
In [project] werkt [feature] niet zoals verwacht. Ik zie [gedrag].
Ik verwachtte [gewenst gedrag]. De laatste werkende staat was na
[commit/moment].

[Role]
Gedraag je als een rustige debugger. Geen aannames, alleen observaties.

[Action]
Analyseer eerst wat er mogelijk fout gaat. Schrijf nog geen oplossing.

[Format]
Geef drie mogelijke oorzaken, gerangschikt van meest naar minst
waarschijnlijk. Per oorzaak: wat je zou checken om het te bevestigen.

[Target audience]
Mij, een niet-technische bouwer die de logica wil begrijpen,
niet de syntax.

[Refining rules]
- Verander nog geen enkel bestand.
- Verzin geen oorzaken die je niet kunt onderbouwen.
- Vraag eerst om de relevante console-output voordat je gokt.
```

---

## Variant 3 — De Refactor-prompt

*Wanneer iets wel werkt maar je het wil opruimen.*

```
[Context]
[Feature X] werkt, maar de code voelt onoverzichtelijk en bestaat uit
[aantal] bestanden. Ik wil het opruimen zonder gedrag te veranderen.

[Role]
Gedraag je als een ervaren ontwikkelaar die voorrang geeft aan
leesbaarheid boven cleverness.

[Action]
Stel een refactor voor die deze code eenvoudiger maakt zonder
functionaliteit te veranderen.

[Format]
Geef eerst een voor-en-na overzicht in woorden. Toon pas code wanneer
ik akkoord ga met de richting.

[Target audience]
Mij, die deze code over drie maanden weer moet kunnen lezen.

[Refining rules]
- Geen nieuwe abstracties tenzij ze minstens drie plekken besparen.
- Geen wijzigingen die het bestaande gedrag raken.
- Toon mij voor elke wijziging waarom je het verandert.
```

---

## Variant 4 — De Review-prompt

*Voor een tweede paar ogen op je eigen werk.*

```
[Context]
Hier is [code/feature/document]. Ik wil een eerlijke review.

[Role]
Gedraag je als een senior peer met een vriendelijke maar scherpe blik.
Geen complimenten waar geen reden voor is.

[Action]
Review dit op drie dimensies: helderheid, eenvoud, en risico's
voor de eindgebruiker.

[Format]
Per dimensie: maximaal drie observaties. Per observatie: wat klopt
niet en wat zou je adviseren.

[Target audience]
Mij, om beter werk te leveren in de volgende iteratie.

[Refining rules]
- Geen algemene adviezen. Concreet en op deze code.
- Geen voorgestelde wijzigingen. Alleen observaties.
- Eindig met één vraag waar jij nog niet zeker over bent.
```

---

## De Serialization Prompt (save-game)

*Aan het einde van elke werksessie of bij vermoede context rot.*

```
Vat de huidige staat van dit project samen in een briefing voor een
nieuwe AI-sessie. Bevat minstens:

1. Wat we tot nu toe hebben gebouwd (max. 5 zinnen).
2. Welke tech-stack-keuzes gemaakt zijn en waarom.
3. Welke beslissingen we hebben afgewezen en waarom.
4. Wat de openstaande next steps zijn.
5. Welke valkuilen we onderweg zijn tegengekomen.

Schrijf dit zodat een nieuwe AI direct kan verdergaan zonder de hele
geschiedenis te kennen. Wees concreet. Geen filler.
```

Bewaar de output in een tekstbestand `briefing.md` naast je project. Bij een nieuwe sessie: plak dit als openingsbericht in.

---

## Andere lenzen op briefen — wanneer welke?

### De Vibe Brief (gesproken, natuurlijke taal)

Wanneer je al een helder beeld in je hoofd hebt en dat in volle nuance wil overdragen: dicteer twee tot drie minuten alsof je een collega briefing geeft. Meer tokens, meer ambiguïteit, maar ook meer rijkdom. Beste use case: brainstormsessies en doorlopende verfijning, niet je eerste sessie aan een nieuw project.

### Het AI Briefen-raamwerk (Nate B. Jones)

Voor projecten die langer dan één sessie leven, bouw je vier lagen op:

| Laag | Wat | Waar het leeft |
|---|---|---|
| Agent Instructies | Persistente regels en persona | `CLAUDE.md`, `.cursor/rules`, system prompt |
| Intent Engineering | Wat je wil bereiken op doelniveau | Je PRD en chunk-lijst |
| Context Engineering | Welke info de AI op tafel heeft | Bijgevoegde bestanden, codebase, voorbeelden |
| Prompt Crafting | De concrete vraag van het moment | Je CRAFTER-prompt |

CRAFTER bouwt **één prompt**. AI Briefen bouwt **een hele projectomgeving**. Je gebruikt beide.

## Gouden regels

- **Stel altijd om verhelderende vragen te beginnen.** Voeg toe: *"Stel mij eerst drie verhelderende vragen voordat je iets bouwt."*
- **Vraag eerst om een plan, dan om code.** Eén regel: nooit code zonder een geaccordeerd plan.
- **Schrijf je beperkingen op.** Wat de AI niet mag doen, is even sturend als wat hij wel mag doen.
- **Hergebruik je serialization briefing.** Het is je kostbaarste artefact tussen sessies door.
