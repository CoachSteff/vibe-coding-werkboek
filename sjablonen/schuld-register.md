# Sjabloon — Schuld-register

*Werkboek deelnemer · Vibe Coding met AI*

Eén pagina. Vier kolommen. Open elke week, sluit elke week.

Technische schuld op zichzelf is niet erg. *Onzichtbare* technische schuld wordt fataal. Het schuld-register maakt zichtbaar wat je weet maar niet hebt opgelost.

---

## Het register

| Datum | Wat is het? | Waarom heb ik het laten staan? | Wanneer pak ik het aan? |
|---|---|---|---|
| 2026-06-07 | Hardcoded API-limit van 100 calls per dag in `searchService.js` regel 42 | Snelle bescherming tegen kosten tijdens MVP-test | Voor publieke release — uiterlijk 2026-06-21 |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

---

## Werkregels

**Eén regel per stuk schuld.** Geen samenvattingen, geen "diverse fixes". Eén concrete plek, één concreet probleem.

**Verplicht een datum.** "Ooit nog eens" is geen datum. Geef jezelf een echte deadline. Mag verschoven worden, maar er moet er één staan.

**Schrap zodra opgelost.** Streep door, schrijf een afsluitende datum erbij. Dit register is een levend werkblad, geen archief.

**Eén regel per week pakken.** Niet meer, niet minder. Vibe Coding zonder onderhoud-discipline wordt in zes maanden een puinhoop.

---

## Wat telt als technische schuld?

- **Workarounds.** "Tijdelijke" fixes die nog steeds draaien. Tijdelijk wordt permanent zonder discipline.
- **Hardgecodeerde waardes** waar variabelen of config-bestanden hadden gemoeten.
- **Dubbele code** die je liever zou willen samenvoegen.
- **Code zonder validatie** waar je dat eigenlijk wil.
- **Code zonder error handling** waar dat strikt nodig is.
- **Functionaliteit die uit elkaar is gegroeid** en die je weet dat eigenlijk anders moet.
- **Afhankelijkheden die je onnodig blijft meeslepen** sinds je hun functionaliteit niet meer gebruikt.

---

## Wat *geen* technische schuld is

- Werk dat nog niet af is. Dat is open scope, geen schuld.
- Code die niet perfect is naar academische standaarden maar wel werkt en duidelijk is. Vibe coding accepteert imperfectie als ze niet schaadt.
- Beslissingen waar je achteraf niet meer gelukkig mee bent maar die nog steeds werken. Dat is product-evolutie, geen schuld.

---

## Diff-buddy-check elke maand

Loop het register samen door met je buddy. Twee vragen per regel:

1. *Is dit nog steeds waar?*
2. *Is de aanpakdatum nog realistisch?*

Schuld die over zijn deadline gaat heeft een betekenis: óf je hebt te veel scope, óf je hebt te weinig discipline. Beide vragen om aanpassing.
