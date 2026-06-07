# Sjabloon — Recovery-besluitenboom

*Werkboek deelnemer · Vibe Coding met AI*

Wanneer een sessie vastloopt: doorloop deze besluitenboom in maximaal 60 seconden. Print uit. Leg naast je laptop.

---

## Stap 1 — Wat is het signaal?

Beantwoord welke beschrijving het best past bij wat er gebeurt:

**A.** De AI noemt dingen bij verkeerde namen, herhaalt verworpen ideeën, of spreekt zichzelf tegen.
**B.** Ik draai al meer dan drie iteraties rond hetzelfde probleem zonder fundamentele vooruitgang.
**C.** Iets klopt niet maar ik weet niet of het in de code zit of in mijn begrip van het probleem.
**D.** Het model lijkt deze specifieke taak gewoon niet aan te kunnen.
**E.** De code "werkt" maar voelt onveilig of brokkelig.
**F.** Geen idee. Alles loopt vast en ik weet niet waar te beginnen.

---

## Stap 2 — De juiste strategie

| Signaal | Faalmodus | Strategie |
|---|---|---|
| A | Context Rot | **Fresh Context Reset** |
| B | Dead Loop | **Time-boxed debugging** (max. 25 min) — geen vooruitgang? Dan Fresh Context Reset |
| C | Onduidelijk probleem | **Rubber Duck Debugging** |
| D | Model-mismatch | **Model Switching** |
| E | Technische schuld / Security | **Stop nieuwe features.** Vul Schuld-register + Security-quickcheck in. |
| F | Overweldigd | **Stap weg. 10 minuten pauze.** Dan: Rubber Duck met je buddy. |

---

## Stap 3 — Voer uit

### Bij Fresh Context Reset

```
1. Voer de Serialization Prompt uit op je huidige sessie.
2. Bewaar de output in briefing.md.
3. Open een nieuwe sessie.
4. Plak de briefing in als opening.
5. Vraag: "Vat in drie zinnen samen wat je begrijpt over dit
   project. Daarna stel ik mijn volgende vraag."
6. Ga door met de specifieke vraag die je had.
```

### Bij Time-boxed Debugging

```
1. Zet een timer op 25 minuten.
2. Werk geconcentreerd. Geen pauzes, geen sociale media.
3. Timer klaar? Stop. Sta op. Drink water.
4. Beoordeel binnen 5 minuten:
   - Probleem opgelost? Ga door met je werk.
   - Nog niet? Maximaal één tweede timebox.
   - Daarna verplicht naar Fresh Context Reset of Rubber Duck.
```

### Bij Rubber Duck Debugging

```
1. Open een nieuwe AI-sessie OF roep je buddy.
2. Plak deze prompt OF zeg dit hardop:

   "Ik wil iets aan jou uitleggen om mijn eigen denken te ordenen.
    Vraag niet om verduidelijking. Stel geen oplossing voor.
    Luister alleen en vat aan het einde in drie zinnen samen
    wat ik je heb verteld.
    Hier komt het probleem: [...]"

3. Vertel het probleem in maximaal tien zinnen.
4. Lees of luister naar de samenvatting.
5. Vaak heb je het antwoord voor de samenvatting klaar is.
```

### Bij Model Switching

```
1. Bewaar je huidige sessie-context.
2. Schakel over naar een ander model:
   - Claude → GPT
   - GPT → Claude
   - Beide → Gemini
3. Plak je serialization briefing in.
4. Stel exact dezelfde vraag.
5. Vergelijk aanpak en oplossing.
```

### Bij Stop nieuwe features (technische schuld / security)

```
1. Open je Schuld-register. Voeg het probleem toe.
2. Open de Security-quickcheck. Loop hem volledig door.
3. Repareer minstens één rode vlag voordat je nieuwe features bouwt.
4. Documenteer wat je hebt gedaan.
```

---

## Tweede-orde-regel

Wanneer je twee strategieën hebt geprobeerd en je zit nog vast: **stop voor vandaag**. Maak een notitie in je werkboek over wat je hebt geprobeerd. Slaap erop. In acht van de tien gevallen heb je morgenochtend een nieuw idee.

Vasthouden in de hoop op een doorbraak is een Slot Machine-symptoom. Vibe Coding rust ook op het herkennen wanneer rust meer waarde heeft dan een extra prompt.
