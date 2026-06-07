# Sjabloon — Metrics-werkblad

*Werkboek deelnemer · Vibe Coding met AI*

Eén keer per kwartaal, één uur. Per actief project één werkblad.

De vier sleutelmetrieken voor professionele vibe coding zijn geen abstracte concepten. Ze zijn meetbare gedragingen van je AI-output. Dit werkblad helpt je ze concreet vast te leggen en trends bij te houden.

---

## Projectnaam:
## Meetperiode:
## Vorige meting:

---

## Metriek 1 — Grounding & Safety

*In welke mate berust de output van mijn AI-agent op echte, controleerbare informatie?*

### Methode 1 — Bronsteekproef

Pak tien recente outputs uit je MVP. Voor elke output:

| # | Output (kort) | Bron beschikbaar? | Feitelijk correct? |
|---|---|---|---|
| 1 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 2 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 3 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 4 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 5 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 6 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 7 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 8 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 9 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |
| 10 | | ☐ ja  ☐ nee | ☐ ja  ☐ nee  ☐ deels |

**Score:** ___ / 10 volledig correct met bron.

**Norm:**
- 9-10 → groen (klaar voor echte gebruikers)
- 7-8 → geel (verbeterpunt)
- 0-6 → rood (niet klaar voor publiek)

**Belangrijkste falen:**

---

## Metriek 2 — Instruction Following

*In welke mate doet de AI wat ik vraag — niet meer, niet minder?*

### Methode 1 — Diff-review-score (één week meten)

Loop één werkweek lang elke AI-diff door. Noteer:

| Datum | Diff-omschrijving | Ongevraagde wijziging? |
|---|---|---|
| | | ☐ nee  ☐ ja, klein  ☐ ja, ernstig |
| | | ☐ nee  ☐ ja, klein  ☐ ja, ernstig |
| | | ☐ nee  ☐ ja, klein  ☐ ja, ernstig |
| | | ☐ nee  ☐ ja, klein  ☐ ja, ernstig |
| | | ☐ nee  ☐ ja, klein  ☐ ja, ernstig |
| | | ☐ nee  ☐ ja, klein  ☐ ja, ernstig |
| | | ☐ nee  ☐ ja, klein  ☐ ja, ernstig |
| | | ☐ nee  ☐ ja, klein  ☐ ja, ernstig |

**Score:** ___ % diffs zonder ongevraagde wijziging.

**Norm:**
- 80% of hoger → groen
- 60-79% → geel — bekijk je prompts kritisch
- onder 60% → rood — prompts te vaag of model-mismatch

**Belangrijkste patroon van ongevraagde wijzigingen:**

---

## Metriek 3 — Tool Use Quality

*Wanneer de AI externe tools en API's aanroept, hoe efficiënt en correct gebeurt dat?*

### Methode 1 — API-calls per gebruikersactie

Kies één representatieve gebruikersactie uit je MVP. Voer hem 10 keer uit. Meet via logging:

- Aantal API-calls per actie (gemiddeld): ___
- Verwacht aantal: ___
- Cost per actie (€): ___
- Geschatte cost per maand bij 1000 acties: € ___

**Cache-effectiviteit:**
- Bij twee identieke acties op rij: 2 calls of 1? ___

**Fout-herstel:**
- Wanneer de externe API een 500-error geeft: crasht de tool of vangt hij het op? ☐ herstelt zelf ☐ crasht

**Norm:**
- API-calls maximaal 1.5x het verwachte aantal → groen
- 1.5-3x → geel — optimaliseren
- meer dan 3x → rood — herontwerp tool-aanroepen

**Belangrijkste inefficiëntie:**

---

## Metriek 4 — Trajectory Precision

*In welke mate werken mijn AI-sessies in een rechte lijn naar het doel?*

### Methode 1 — Iteraties per feature (laatste 3 features)

| Feature | Verwachte iteraties | Werkelijke iteraties | Backtracks |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

### Methode 2 — Tijd per chunk vs. schatting

Pak je laatste 10 chunks uit je chunk-lijst. Vergelijk geschatte tijd met werkelijke tijd:

- Gemiddelde overschrijding: + ___ %
- Aantal chunks dat 2x of meer overschreed: ___ van 10

**Norm:**
- Gemiddelde overschrijding onder 30% en minder dan 3 ernstige overschrijdingen → groen
- 30-80% overschrijding of 3-5 ernstige → geel
- Boven 80% of meer dan 5 ernstige → rood — chunks zijn te groot of planning te zwak

**Belangrijkste oorzaak van slingerend traject:**

---

## Eindbeoordeling

| Metriek | Score | Norm | Actie |
|---|---|---|---|
| Grounding & Safety | __ / 10 | 9+ | |
| Instruction Following | __ % | 80%+ | |
| Tool Use Quality | __ x verwacht | <1.5x | |
| Trajectory Precision | __ % overschrijding | <30% | |

**Top-één prioriteit voor de komende drie maanden:**

> Schrijf hier in één zin welke metriek je in deze ronde wil verbeteren en wat de eerste concrete actie is.

---

## Diff-buddy-check

Aan het einde van elke kwartaalmeting: deel je werkblad met je buddy. Vraag drie dingen:

1. Welke score lijkt jou te optimistisch?
2. Welke actie zou jij eerst aanpakken in mijn plaats?
3. Wat zou jij toevoegen aan mijn metingen wat ik over het hoofd zie?

Twee uur per kwartaal voor metingen + buddy-review levert je in een jaar meer kwaliteitsgroei op dan twintig willekeurige tutorial-uren.
