# Sjabloon — Diff-review-checklist

*Werkboek deelnemer · Vibe Coding met AI*

Te gebruiken bij élke wijziging die een AI-agent op je project doet. Geen uitzonderingen.

Een **diff** is het verschil tussen twee versies van je project. De AI maakt een diff. Jij bepaalt of die diff wordt geaccepteerd.

Print dit blad uit. Leg het naast je laptop. Loop het door bij élke AI-wijziging.

---

## De vijf vragen

### 1. Heeft de AI iets gewijzigd buiten wat ik had gevraagd?

- Welke bestanden zijn aangepast?
- Klopt dat met mijn prompt?
- Zit er iets bij dat ik niet had verwacht?

**Bij twijfel:** vraag de AI om uit te leggen waarom hij dat bestand heeft aangeraakt.

☐ Ja, alles wat veranderd is hoort bij mijn vraag
☐ Nee, ik zie iets onverwachts — *uitleg vragen voor accepteren*

---

### 2. Zijn er nieuwe bestanden toegevoegd? Begrijp ik waarom?

- Welke nieuwe bestanden staan er?
- Wat is hun rol in het geheel?
- Hadden we deze nodig of had bestaand werk volstaan?

**Bij twijfel:** vraag de AI om een alternatief zonder nieuwe bestanden.

☐ Geen nieuwe bestanden, of nieuwe bestanden zijn duidelijk noodzakelijk
☐ Nieuwe bestanden waarvan ik de noodzaak niet zie — *uitleg vragen*

---

### 3. Zijn er nieuwe dependencies (externe bibliotheken) geïnstalleerd?

Dependencies zijn externe stukjes code die je project gebruikt. Ze maken werk lichter, maar elke dependency is een belofte om hem te onderhouden. En een nieuwe veiligheidsrisico.

- Staat er een nieuwe dependency in package.json of een vergelijkbaar bestand?
- Is deze van een bekende, gerespecteerde maker?
- Hadden we hem écht nodig?

**Bij twijfel:** vraag de AI of het kan zonder deze dependency.

☐ Geen nieuwe dependencies, of nieuwe dependency is duidelijk gerechtvaardigd
☐ Nieuwe dependency die ik niet ken — *eerst checken voor accepteren*

---

### 4. Bevat de code hardgecodeerde geheimen (API-sleutels, wachtwoorden)?

Dit is een veiligheidskritische check. AI-agenten plakken soms uit gemak echte API-sleutels of wachtwoorden direct in code. Vervolgens komt die code op GitHub te staan en is je sleutel publiek leesbaar.

Zoek in de gewijzigde bestanden naar:
- Iets dat begint met `sk_`, `pk_`, `Bearer `, `eyJ`
- Strings die op wachtwoorden lijken
- E-mailadressen + wachtwoord-combinaties
- Database-URLs met inloggegevens erin

**Bij twijfel:** vraag de AI om alle geheimen in environment variables te zetten.

☐ Geen geheimen in de code zichtbaar
☐ Mogelijke geheimen gevonden — *direct vragen om naar env vars te verplaatsen*

---

### 5. Begrijp ik in grote lijnen wat hier gebeurt — niet de syntax, wel de logica?

Dit is geen check op of je elke regel kunt lezen. Dat hoeft niet. Je moet wel de *logica* kunnen vertellen aan iemand anders.

- Kan ik in drie zinnen uitleggen wat deze wijziging doet?
- Snap ik waarom de AI deze aanpak heeft gekozen boven andere?
- Voelt het als "ja, dat klopt met wat ik wilde" of als "magie"?

**Bij twijfel:** vraag de AI om uitleg in mensentaal voor een niet-technische gebruiker.

☐ Ja, ik kan dit in drie zinnen aan mijn buddy uitleggen
☐ Nee, dit voelt nog als magie — *eerst uitleg vragen*

---

## De beslissing

**Vijf keer ja?** Accepteer de wijziging. Maak een commit met een duidelijke boodschap. Ga door.

**Eén keer nee of "ik weet het niet"?** Niet accepteren. Eerst vragen, eerst begrijpen. Pas dan beslissen.

**Twee of meer keer nee?** Pauzeer. Schrijf in twee zinnen op wat je écht wilde. Overweeg een nieuwe sessie met een verse CRAFTER-prompt.

---

## Diff-buddy ritueel

Aan het begin van elke sessie met je buddy: pak één diff van de afgelopen week samen door. Loop deze checklist samen door. Eén persoon stelt de vragen, de andere antwoordt. Ruil halverwege.

Twee minuten per diff is genoeg. Het doel is niet alle diffs reviewen. Het doel is de gewoonte trainen.

---

## Wat je niét doet

- **Niet alles regel-voor-regel lezen.** Je bent geen reviewer van syntax. Je bent reviewer van intentie.
- **Niet accepteren omdat het werkt.** "Het werkt" is *één* van de criteria. Niet alle.
- **Niet uitstellen.** De review hoort bij het werk. Niet later, niet morgen. Nu.
