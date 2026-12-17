# Halfjaarlijkse norm-update — Intake-Rapportage-Tool

Deze gids is voor de beheerder (en/of AI-assistent) die de financiële normen
moet controleren en bijwerken als de bedragen wijzigen. Normen veranderen in
Nederland tweemaal per jaar: **per 1 januari** en **per 1 juli**. Sommige
normen wijzigen alleen per kalenderjaar (dus per 1 januari).

Zelf controleren en bijwerken gaat volgens deze gids. De **cron '2027-normen
herinnering'** draait op 20 juni en 20 december op dezelfde checklist en meldt
zijn voorstel eerst aan Annika vóórdat er iets verandert.

---

## 1. Waar zitten de normen?

Het merendeel staat op één plek:

```
src/constants.ts  →  const NORM_PERIODES: NormPeriode[]
```

Dit is de bron van waarheid voor bijstandsnormen, vermogensgrenzen,
vrijstelling overwaarde, NIBUD en de maximale beslagvrije voet. Nergens anders
in de code staan hardgecodeerde bedragen daarvoor. De tool kiest automatisch
de periode die op de huidige datum van kracht is.

Maar niet álle te controleren normen staan in `constants.ts`. Zie de
volledige checklist in sectie 2.

---

## 2. De volledige checklist — wat je elk half jaar controleert

Loop ál deze punten na en noteer per onderdeel: **gewijzigd** / **bevestigd**
/ **nog niet officieel**.

| # | Norm | Bron | Waar het terechtkomt |
|---|------|------|----------------------|
| 1 | Netto bijstandsnormen (excl. vakantietoeslag) | Staatscourant via overheid.nl ("wijziging bijstandsnormen [jaar]") of SZW | `NORM_PERIODES.bijstand` |
| 2 | Vermogensgrenzen (Participatiewet) | Gemeente-beleidsregels (Meppel) | `NORM_PERIODES.vermogen` |
| 3 | Vrijstelling overwaarde eigen woning | Gemeente-beleidsregels (art. 34) | `NORM_PERIODES.vrijstellingOverwaarde` |
| 4 | NIBUD besteedbaar budget | nibud.nl (verschijnt soms ná 20 dec) | `NORM_PERIODES.nibud` |
| 5 | Wettelijk maximum beslagvrije voet | uwbeslagvrijevoet.nl | `NORM_PERIODES.bvvMax` |
| 6 | Toeslaggrenzen (zorg / huur / kindgebonden budget) | Belastingdienst, per kalenderjaar | `TOESLAG_GRENZEN_2026` hernoemen naar jaargang (import in `Page5Toeslagen.tsx`) |
| 7 | Eigen risico zorg | Belastingdienst, per kalenderjaar | `EIGEN_RISICO_JAAR` in `constants.ts` (alleen per 1 jan; in de juni-run meestal een bevestiging) |
| 8 | Gemeentelijke drempels IIT / FDMA / kwijtschelding (Meppel) | meppel.nl regelingspagina's | **niet** in de tool-code — percentages, meld alleen als ze wijzigen |
| 9 | Voedselbank-norm | voedselbankzuidwestdrenthe.nl | regelingen-logica (vb-norm: €400 voor 1 persoon + €120 per extra persoon), indien gewijzigd |

Let op bij de bijstandsnormen: de bedragen in `NORM_PERIODES` zijn **netto per
maand, exclusief vakantietoeslag**. De vakantietoeslag (5%) telt de tool zelf
niet mee.

**Gemeentelijke drempels (punt 8)** zijn procenten van de norm, geen losse
bedragen: IIT ≤105% van de norm, FDMA <110%, kwijtschelding GBLT en
gemeentelijke belastingen <120%. Die staan niet in de tool; als Meppel ze
bijstelt, hoef je alleen te melden dat ze wijzigen, niet de tool aan te
passen.

---

## 3. De nieuwe bedragen invullen (na controle)

Je voegt één nieuw object toe aan `NORM_PERIODES`. Je wijzigt verder niets.

```ts
const NORM_PERIODES: NormPeriode[] = [
  // ... bestaande periodes ...

  {
    vanaf: '2027-01-01',          // ingangsdatum (YYYY-MM-DD)
    model: '2027-1',              // unieke model-code: "JAAR-1" (1e helft) of "JAAR-2" (2e helft)
    label: '1e helft 2027 (per 1 jan 2027)',
    bijstand: {
      alleenstaand: 0,            // <- invullen uit Staatscourant
      alleenstaande_ouder: 0,
      samenwonend: 0,
      pensioen_alleen: 0,
      pensioen_paar: 0,
      pensioen_gemengd: 0,
    },
    vermogen: {
      alleenstaand: 0,
      alleenstaande_ouder: 16000, // meestal gelijk aan samenwonend
      samenwonend: 16000,
      pensioen_alleen: 0,
      pensioen_paar: 16000,
      pensioen_gemengd: 16000,
    },
    vrijstellingOverwaarde: 67500, // controleer gemeente-beleid
    nibud: {
      // besteedbaar budget per type — uit NIBUD
    },
    bvvMax: {
      // wettelijk maximum beslagvrije voet — uit uwbeslagvrijevoet.nl
    },
  },
]
```

Belangrijk:
- De `vanaf`-datum bepaalt wanneer de nieuwe set actief wordt. Zodra de
  systeemdatum `>= vanaf` is, kiest de tool die periode automatisch.
- Geen overlap nodig: de nieuwe periode vervangt de oude zodra `vanaf` is
  bereikt.
- De `model`-code (bv. "2027-1") identificeert eenduidig welke normenset actief
  is. Die code verschijnt in de TopBar, het rapport en de bestandsnaam.
- Veel extra werk is niet nodig: is er in een half jaar niets gewijzigd, noteer
  dan "bevestigd" en laat de huidige periode staan.

Losse jaarlijkse constantes (niet in `NORM_PERIODES`):
- `EIGEN_RISICO_JAAR` in `constants.ts` (zorg-eigen risico, per kalenderjaar).
- `TOESLAG_GRENZEN_2026` — hernoem naar het juiste jaartal en werk de grenzen
  bij (en pas de import in `Page5Toeslagen.tsx` aan).
- Voedselbank-vb-norm in de regelingen-logica, indien gewijzigd.

---

## 4. Controleren na de wijziging

1. `npx tsc -b` — moet zonder fouten lukken.
2. `npx vitest run` — alle tests groen.
3. Open de tool lokaal (`npm run dev`) en check de TopBar: de model-code bij de
   huidige datum moet kloppen.
4. Voor een toekomstige periode: gebruik de **Model Preview** (knop rechtsboven
   in de tool, `ModelPreviewSwitch.tsx`). Kies de nieuwe model-code om te zien
   hoe tabellen/rapport eruitzien vóór de ingangsdatum. `clearNormPreview()`
   zet de live datum terug.

---

## 5. Deploy

- **Actieve werkversie = de Netlify-demo** (privé): `https://intake-b129b8a7.netlify.app`.
  Publiceer via: `npm run build` (VITE_BASE_URL=root) en vervolgens
  `netlify deploy --prod --dir dist` (of `--site intake-b129b8a7`).
- De code met de wijzigingen commit en push je naar de **privé GitHub-repo**
  `awessels-creator/Intake-Rapportage-Tool`, branch `juli-2026`, los van de
  deploy.
- **Niet aankomen:** de publieke GitHub Pages-site
  `https://awessels-creator.github.io/Intake-Rapportage-Tool/juli-2026/` is een
  bewust bevroren oude ontwerpversie. De GitHub Actions-deploy die hem bouwt is
  uitgezet (`if: false`). Laat die koppeling met rust en check alleen dat deze
  publieke site niet verandert.

---

## 6. Veelgemaakte fouten

- Bedragen als **strings** invullen i.p.v. getallen → gebruik altijd `number`.
- De `vanaf`-datum in verkeerd formaat → moet `YYYY-MM-DD` zijn.
- Een bestaande periode wijzigen i.p.v. een nieuwe toevoegen → NIET doen; voeg
  altijd een periode toe zodat historische rapporten hun eigen normen houden.
- De vakantietoeslag (5%) meerekenen in de bijstandsbedragen → de tool werkt
  met netto maandbedragen exclusief vakantietoeslag.
- Bedragen verzinnen als de officiële cijfers nog niet gepubliceerd zijn →
  NIET doen; meld eerlijk "nog niet officieel" en laat de tool op de juiste
  (huidige) periode staan.
- De publieke GitHub Pages-site wijzigen of erop deployen → verboden, die is
  bevroren. Deploy altijd naar de Netlify-demo, en commit naar `juli-2026`.

---

## 7. Overzicht bestanden

| Bestand | Inhoud |
|---------|--------|
| `src/constants.ts` | `NORM_PERIODES` (alle normen) + `getNormPeriode()`, `NORMPERIODE`, `MODEL`, `EIGEN_RISICO_JAAR`, `TOESLAG_GRENZEN_*` |
| `src/types.ts` | `NormPeriode` interface (velden die je invult) |
| `src/components/ModelPreviewSwitch.tsx` | UI om toekomstige normen te previewen |
| Regelingen-logica (voedselbank-norm) | `src/utils.ts` en `src/hooks/useRegelingen.ts` |
