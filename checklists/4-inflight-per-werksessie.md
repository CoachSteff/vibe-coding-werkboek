# Checklist 4 — In-Flight: Per Werksessie

*Werkboek deelnemer · Vibe Coding met AI*

Bij elke vibe-coding-sessie. Vóór de eerste prompt, tijdens het werk, en bij het afsluiten.

Een piloot draait niet eerst een halve loop voordat hij gaat checken of de altimeter werkt. Hij doet zijn checks op vaste momenten. Voor jou: dit ritueel houdt elke sessie productief en voorkomt dat je werk in de digitale ether verdwijnt.

Tijdsindicatie: 5 min openen + 5 min sluiten. De winst zit in de discipline, niet in de doorlooptijd.

---

## Vóór de start *(5 min)*

☐ **Werkruimte vrij.** Tabs gesloten die niets met dit project te maken hebben. Telefoon op stil.
☐ **Doel van deze sessie in één zin geformuleerd.** "Vandaag krijg ik feature X werkend van Y tot Z." Schrijf het op.
☐ **`briefing.md` geopend.** Je vorige serialization-output is je vertrekpunt.
☐ **`chunk-lijst.md` geopend.** Welke twee tot drie chunks ga je vandaag aanpakken?
☐ **Timer ingesteld.** 25 minuten voor de eerste chunk. Time-boxen is geen suggestie.
☐ **Buddy ingelicht (optioneel).** "Ik werk vanmiddag aan X — laat me weten als je me kan reviewen."

---

## Bij de eerste prompt *(elke sessie)*

☐ **Sessie geopend met een briefing-inlading.** Plak je `briefing.md` als eerste bericht. Vraag: *"Vat in drie zinnen samen wat je begrijpt voordat ik mijn volgende vraag stel."*
☐ **CRAFTER-prompt klaar** voor de eerste chunk. Niet improviseren.
☐ **Verhelderende vragen gevraagd.** *"Voor je begint: stel mij drie verhelderende vragen."*
☐ **Plan vóór code.** *"Geef eerst een plan in maximaal vijf stappen voordat je code schrijft."*

---

## Tijdens elke wijziging *(elke diff)*

☐ **Diff-review-checklist doorlopen** voordat ik accepteer.
☐ **Begrijp ik wat er gebeurt** in grote lijnen, of voelt het als magie? Bij magie: uitleg vragen.
☐ **Geen nieuwe dependencies** geaccepteerd zonder bevestiging.
☐ **Geen hardgecodeerde geheimen** in de diff.
☐ **Commit gemaakt** zodra een chunk werkt. Niet later.

---

## Bij tekenen van vastlopen *(direct ingrijpen)*

Drie iteraties op hetzelfde probleem zonder vooruitgang? Drie keer dezelfde foutmelding? AI noemt iets bij een verkeerde naam?

☐ **Stop met itereren.** Open de **Recovery-besluitenboom**.
☐ **Kies een herstelstrategie** (Fresh Context Reset / Time-boxed Debug / Rubber Duck / Model Switch).
☐ **Voer hem uit.** Vasthouden in een Slot Machine-modus kost meer tijd dan een reset.

---

## Halverwege de sessie *(rond uur 1)*

☐ **Pauze van 5-10 minuten.** Niet onderhandelbaar bij sessies langer dan 90 minuten.
☐ **Snel review van de chunk-lijst.** Ben ik nog op koers voor mijn sessiedoel?
☐ **Slot Machine-check.** Heb ik mezelf de afgelopen 30 minuten betrapt op "nog één pogingetje"? Eerlijke reflectie.

---

## Aan het einde van de sessie *(5 min)*

☐ **Laatste commit gemaakt** met een duidelijk bericht.
☐ **`briefing.md` bijgewerkt** via een serialization-prompt:

```
Vat de huidige staat samen in een briefing voor de volgende sessie:
1. Wat heb ik vandaag afgewerkt?
2. Welke beslissingen heb ik vandaag gemaakt?
3. Welke valkuilen ben ik tegengekomen?
4. Wat staat er morgen open?
```

☐ **Schuld-register bijgewerkt** als ik vandaag een workaround heb geaccepteerd.
☐ **`chunk-lijst.md` bijgewerkt.** Afgevinkt wat klaar is. Nieuwe chunks toegevoegd voor wat zich heeft aangediend.
☐ **Eén observatie in mijn cursus-werkboek geschreven.** *"Vandaag leerde ik..."* Eén zin.
☐ **AI-sessie afgesloten.** Niet "voor het geval dat" openhouden — dat genereert context bleed in de volgende sessie.

---

## Wekelijks ritueel *(15 min, eenmaal per week)*

Aan het einde van elke werkweek:

☐ **Schuld-register volledig doorgelopen.** Eén punt opgepakt? Tenminste één geactualiseerd?
☐ **Security-quickcheck uitgevoerd** als er deze week veel veranderd is.
☐ **`CLAUDE.md` opgeschoond.** Niets meer in staan dat niet meer klopt of niet meer relevant is.
☐ **Buddy een snelle update gegeven.** Twee zinnen via WhatsApp of mail.

---

## Waarschuwingslampjes tijdens je sessie

Vink op het einde aan wat van toepassing was:

☐ Ik heb een prompt twee keer met kleine variatie opnieuw gestuurd.
☐ Ik heb een diff geaccepteerd zonder de checklist door te lopen.
☐ Ik heb een hardgecodeerd geheim gezien en niet meteen omgezet naar environment variables.
☐ Ik heb een chunk afgesloten zonder commit.
☐ Ik heb de sessie verlengd voorbij twee mislukte time-boxes.

Eén of meer? Geen drama, wel iets om met je buddy of bij je eerstvolgende reflectiemoment te bespreken.

---

## De gouden in-flight-regels

- **Open elke sessie met briefing, sluit elke sessie met serialization.** De grootste bron van verloren tijd is herhaalde context-opbouw.
- **Commit zodra iets werkt.** Wachten op "een logisch moment" is een fata morgana.
- **Stop op tijd.** Een doorbraak die je om 23:00u dwingt, is morgen om 9:00u een bug die je niet meer begrijpt.

---

*"Plan your flight. Fly your plan."* — luchtvaartmantra dat dwingt tot voorbereiding én tot trouw blijven aan wat je hebt opgesteld.
