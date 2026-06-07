# Sjabloon — Brainstormen vóór Briefen

*Werkboek deelnemer · Vibe Coding met AI*

De werkwijze waarbij je eerst de AI inzet als **denkpartner** voordat je hem laat bouwen. Gebaseerd op de inzichten van Prof. Dr. Michaël Gerlich (MDPI Societies, 2025) dat AI-output sterker is wanneer de mens eerst kritisch meedenkt.

Tijdsindicatie: 30-45 minuten voor een nieuw project, 10-15 minuten bij een nieuwe feature.

---

## Stap 1 — Open Brainstorm *(10-15 min)*

Open een verse AI-sessie. Geen structuur. Geen format. Praat (typ of dicteer) over je idee.

**Openingsprompt:**

```
Ik wil met jou brainstormen over een idee dat ik wil bouwen. Geen
output, geen plan, alleen meedenken. Stel mij scherpe vragen, daag
mijn aannames uit, stel alternatieve invalshoeken voor.

Het idee:
[twee tot vijf zinnen — wat het is, voor wie, waarom]

Stel mij om te beginnen drie vragen waar je het meest nieuwsgierig
naar bent.
```

**Wat je doet tijdens deze stap:**
- Antwoord eerlijk op de vragen, ook waar je geen antwoord hebt.
- Ga in op tegenwerpingen — niet defensief, wel onderzoekend.
- Schrijf in je werkboek de drie meest verrassende inzichten op.

---

## Stap 2 — Context Downloaden *(5 min)*

**Prompt:**

```
We hebben nu zo'n 10-15 minuten gebrainstormd. Doe het volgende:

1. Vat samen wat je nu over dit project weet (max. 10 zinnen).
2. Stel mij vijf vragen die je nog niet kunt beantwoorden en die
   nodig zijn voor een goede PRD.
3. Vraag mij ook welk soort gebruiker je het meest mist in je beeld.

Schrijf de samenvatting zodat ik hem in een nieuwe sessie kan
inladen zonder dat we deze brainstorm opnieuw moeten doen.
```

Beantwoord de vragen. Bewaar de samenvatting in een tekstbestand `briefing.md`. Dit is je context-baseline voor de rest van het project.

---

## Stap 3 — Eerste PRD Genereren *(10 min)*

**Prompt:**

```
Op basis van wat we besproken hebben: schrijf een eerste PRD volgens
deze structuur:

1. Probleem en context
2. Doelgroep en use cases
3. Functionele scope (must-have / nice-to-have)
4. Niet-doel-scope
5. Tech-stack en integraties
6. Succescriteria
7. Risico's en open vragen

Wees concreet. Markeer met [???] wat onzeker is of waar je een aanname
hebt gemaakt. Eén pagina maximaal.
```

Lees de PRD. Markeer twee dingen:
- **Wat klopt** — laat staan.
- **Wat klopt niet** — pas aan in je tekstbestand.

Doe niet de moeite om de AI te vragen om aanpassingen — schrijf ze zelf. Sneller en eerlijker.

---

## Stap 4 — CRAFTER-prompt voor je eerste chunk *(5 min)*

**Prompt:**

```
Op basis van de PRD: schrijf de CRAFTER-prompt waarmee een ontwikkel-AI
de eerste chunk kan bouwen. Het format:

[Context]
[Role]
[Action]
[Format]
[Target audience]
[Examples]
[Refining rules]

Maak hem zo concreet dat een AI er direct mee aan de slag kan zonder
nieuwe verhelderende vragen.
```

Lees de prompt. Pas aan waar nodig. Dit is je startblok voor de bouwsessie.

---

## Stap 5 — Pas Aan, Voer Uit, Itereer

Open nu de Full-Stack Builder van je keuze (Lovable, Bolt.new of een andere). Plak de CRAFTER-prompt erin. Bouw.

Voor elke volgende chunk: terug naar Stap 4 in de denkpartner-sessie of een vergelijkbare *intent engineering*-stap. De bouw-sessie laat je puur bouwen. De denk-sessie blijft de plek waar beslissingen worden gemaakt.

---

## Waarom dit werkt

Drie redenen:

**1. Twee soorten cognitief werk worden gescheiden.** Brainstormen en bouwen zijn fundamenteel verschillende activiteiten. Je hersenen werken anders. Je AI-sessies kunnen dat onderscheid ook respecteren.

**2. De PRD is een dialoog-product, geen monoloog.** Een PRD die je in je eentje schrijft mist altijd iets. Een PRD die uit een goede brainstorm rolt, draagt sporen van scherpe tegenwerpingen.

**3. Je traint kritisch denken in plaats van uit te besteden.** Het onderzoek van Gerlich (2025) waarschuwt expliciet voor het uitbesteden van het denken zelf. Door de AI als sparrings-partner te gebruiken — niet als orakel — blijf je de manager van intelligentie die je wil zijn.

---

## Variant: 5-minuten micro-brainstorm

Wanneer je tussen sessies door snel een nieuwe feature wil afpellen:

```
Snelle brainstorm. Twee minuten. Ik denk hardop:
[één paragraaf wat je wil]

Geef mij meteen:
- Eén goede vraag die ik over het hoofd zie.
- Eén risico dat ik niet zie.
- Eén alternatief dat eenvoudiger is dan wat ik beschreef.

Geen verdere uitleg. Drie bullets.
```

Werkt verrassend goed als micro-pauze voor een Slot Machine-moment.
