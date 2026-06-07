# Checklist 3 — Flight Plan: Projectfasering via de 13 Lagen

*Werkboek deelnemer · Vibe Coding met AI*

Bij elk nieuw project, na de Take-Off. Eén pagina per project.

Een piloot vliegt nooit zonder vluchtplan. Hij weet zijn route, zijn alternatieve velden en zijn brandstofverdeling vóór hij opstijgt. Voor jou: dit vluchtplan beslist welke lagen uit de 13-lagen-stack je in welke fase van je project aanpakt.

Verwijst naar het **Addendum *De 13 Lagen van Vibe Coding***.

---

## Sectie A — Projectinformatie

**Projectnaam:**
**Vertrekdatum:**
**Beoogde MVP-datum:**
**Beoogde live-met-echte-gebruikers-datum:**

**Drie woorden die dit project typeren:**
1.
2.
3.

---

## Sectie B — Fase 1: Take-off (Lagen 1-3)

*Eerste vier weken. Je doel is een werkende demo die de happy path doorloopt op je laptop of in de browser.*

| Laag | Wat je doet | Status |
|---|---|---|
| 1 — Frontend | Eerste klikbare versie via Lovable/Bolt | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 2 — Backend & API's | Endpoints + serverside validatie | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 3 — Database & Storage | Schema, één tabel, basis-storage | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |

**Klaar voor Fase 2 wanneer:** de drie features uit je PRD eind-tot-eind werken voor *jou als enige gebruiker*.

---

## Sectie C — Fase 2: Eerste echte gebruikers (Lagen 4, 5, 7, 8)

*Vier tot acht weken. Eerste externe gebruikers — meestal een handvol vrienden of pilotklanten.*

| Laag | Wat je doet | Status |
|---|---|---|
| 4 — Auth & Permissies | Login via Supabase Auth of Clerk, RBAC voor één of twee rollen | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 5 — Hosting & Deployment | Custom domein + HTTPS + dev/prod scheiding | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 7 — CI/CD & Versiebeheer | GitHub repo + Git-commits per chunk, basis-rollback | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 8 — Security & RLS | Security-quickcheck volledig + RLS-policies op gevoelige tabellen | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |

**Klaar voor Fase 3 wanneer:** je je app aan een vreemde durft te geven zonder eerst uitleg te geven over "wat je beter niet doet."

---

## Sectie D — Fase 3: Live in de wereld (Lagen 9, 12)

*Acht tot zestien weken. Eerste betalende klanten of bredere publieke uitrol.*

| Laag | Wat je doet | Status |
|---|---|---|
| 9 — Rate Limiting | Rate limits op login + dure API-endpoints | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 12 — Error Tracking & Logs | Sentry voor frontend én backend + gestructureerde logging | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |

**Klaar voor Fase 4 wanneer:** je een storing al weet *voordat* een klant je belt.

---

## Sectie E — Fase 4: Schaal en betrouwbaarheid (Lagen 6, 10, 11, 13)

*Vanaf vier maanden live. Honderden gelijktijdige gebruikers, of bedrijfskritische toepassing.*

| Laag | Wat je doet | Status |
|---|---|---|
| 6 — Cloud & Compute | Secrets manager, scoped credentials, serverless waar zinvol | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 10 — Caching & CDN | CDN voor statische assets, Redis voor query-cache | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 11 — Load Balancing & Schaling | Health checks, auto-scaling, connection pooling | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |
| 13 — Beschikbaarheid & Recovery | RTO/RPO gedefinieerd, PITR aan, runbooks per faalmodus | ☐ niet gestart  ☐ in uitvoering  ☐ klaar |

**Klaar voor "echt product" wanneer:** je drie weken op vakantie kunt zonder dat de business stopt.

---

## Sectie F — Waarschuwingslampjes

Vink aan wat van toepassing is:

☐ Ik bouw Fase 3-features terwijl ik Fase 2-lagen nog niet af heb.
☐ Ik heb in vier weken alleen aan Laag 1 gewerkt en al meer dan vijftien iteraties op de UI gehad.
☐ Ik probeer Lagen 9-13 in de eerste maand van mijn project te bouwen.
☐ Ik heb gebruikers ingelogd terwijl Laag 8 nog niet op orde is.

**Eén van deze vinkjes betekent: stop. Pauzeer. Heroverweeg je vluchtplan voordat je doorvliegt.**

---

## Sectie G — Buddy-validatie

Aan het einde van elke fase: bespreek met je buddy welke lagen klaar zijn. Twee vragen:

1. *Geloof je dat ik echt klaar ben met deze fase?*
2. *Welke laag uit de volgende fase zou jij als eerste oppakken?*

Schrijf de antwoorden in dit document. Buddy-bevestiging is niet voor het ego — het is voor de eerlijkheid.

---

## Sectie H — Drie kalenderafspraken

☐ **Maandelijkse review** in mijn agenda: open dit vluchtplan, update statussen, herzie deadlines.
☐ **Kwartaal-metrics-meeting** in mijn agenda: vul het Metrics-werkblad in.
☐ **Tier-zelftest** in mijn agenda (maandelijks 15 minuten): vergelijk groei.

---

## De gouden vluchtregels

- **Geen Fase 3-bouwsel boven een Fase 2-fundament.** Verleidelijk, maar fataal voor langetermijn-stabiliteit.
- **Eén laag per fase, niet allemaal tegelijk.** Vooruitgang is meetbaar wanneer je één ding tegelijk aanpakt.
- **Sla nooit Laag 8 over.** Security is geen optie. Niet voor MVP, niet voor schaal.
- **Pas op voor de "Build Trap".** Op een gegeven moment moet je stoppen met bouwen en beginnen met onderhouden, polijsten, evalueren. Het vluchtplan helpt je dat moment te herkennen.

---

*"De vlucht is niet voorbij als je opstijgt. Hij is voorbij als je veilig op de grond staat."* — een metafoor die ook geldt voor vibe coding: een werkende MVP is niet hetzelfde als een gelande applicatie.
