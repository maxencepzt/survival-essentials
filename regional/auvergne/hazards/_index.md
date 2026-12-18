# Auvergne — Hazards (HAZARD)

> The biome's environmental and biological threats: what to identify, avoid, and respond to. HAZARD
> entries (`../../../SCHEMAS.md` §8): identify → avoid → if exposed/bitten/stung → `## ⚠ WHEN IT'S AN
> EMERGENCY`. This index is the **cross-check** every food query routes through (does a deadly
> look-alike or toxic plant share the habitat?).
>
> Biome: [`../_index.md`](../_index.md). Food hub: [`../food_hub.md`](../food_hub.md). France layer
> (emergency numbers, poison centres, national law): [`../../_france/_index.md`](../../_france/_index.md).
> All seven entries are `review_status: draft`: AI-written from opened agency and institutional
> sources, not yet read by a human reviewer.

---

## Hazard surface (this biome)

| Hazard | Type | Where/when here | Emergency threshold |
|--------|------|-----------------|---------------------|
| **Amanite phalloïde et amanite vireuse** — *Amanita phalloides*, *A. virosa* | biological (mushroom, ingestion) | *A. phalloides* August–October in mixed deciduous woods, mostly below 1,000 m; *A. virosa* late summer–autumn, especially mountains, mostly 500–1,500 m; both present in Auvergne (AURA atlas) | Any suspected ingestion → call **15** or **CAP Lyon 04 72 11 69 11** now, even without symptoms; **15** if not breathing/unconscious; do not make the person vomit; keep a sample. [`amanite-phalloide-virosa-auvergne`](entries/amanite-phalloide-virosa-auvergne.md) |
| **Cortinaire orellanus / rubellus** — *Cortinarius orellanus*, *C. rubellus* | biological (mushroom, ingestion) | *C. orellanus* peak October; *C. rubellus* peak September; mostly 500–1,500 m; both present in Auvergne (AURA atlas) | Delayed kidney failure (orellanine, 3–20 days); call **15** or **CAP Lyon 04 72 11 69 11** after any suspected ingestion. [`cortinaire-orellanus-rubellus-auvergne`](entries/cortinaire-orellanus-rubellus-auvergne.md) |
| **Colchique et muguet** — *Colchicum autumnale*, *Convallaria majalis* | plant (ingestion) | Colchique leaves March–May (peak April), flowers September–November; muguet spring; both present in Auvergne (CBNMC table: 509 and 301 meshes) | Any suspected ingestion → call **15** or **112** or **CAP Lyon 04 72 11 69 11** now; do not wait for symptoms; keep leftovers and a photo. [`colchique-muguet-ail-des-ours-auvergne`](entries/colchique-muguet-ail-des-ours-auvergne.md) |
| **Tiques, maladie de Lyme et encéphalite à tiques (TBE)** | biological | Spring and early autumn; forests, tall grass, parks and gardens; ARA is one of the most affected French regions (>4,600 estimated Lyme cases and 96 hospitalisations in 2024; 27 TBE cases) | Remove the tick with a tick remover; consult for erythema migrans or flu-like symptoms; **15 or 112** for neurological signs (confusion, drowsiness, loss of balance, paralysis). [`tiques-lyme-tbe-auvergne`](entries/tiques-lyme-tbe-auvergne.md) |
| **Vipères** — *Vipera aspis*, *V. berus* | animal | April–September; *V. aspis* south of the Loire, *V. berus* north of the Loire and in the Massif central; about 80 bites/year in ARA | Any bite or suspicion → **15** or **CAP Lyon 04 72 11 69 11**; hospital evaluation ≥6 h even for a "dry" bite; no incision, suction, tourniquet or Aspivenin. [`viperes-auvergne`](entries/viperes-auvergne.md) |
| **Échinococcose alvéolaire** — *Echinococcus multilocularis* | biological | Eggs on berries, vegetables and mushrooms at ground level, or on fox fur; Auvergne is a historical endemic zone; no acute emergency | Consult for abdominal pain, hepatomegaly or jaundice; cook food >60 °C (Ministry) or 1 min at 100 °C / 15 min at 70 °C (CNR); freezing does not kill eggs; wash hands, fence the garden, deworm dogs with praziquantel. [`echinococcose-alveolaire-auvergne`](entries/echinococcose-alveolaire-auvergne.md) |
| **Radon** | environmental | Granitic and volcanic basements; higher concentrations in winter; 173 of 317 Allier communes in zone 3; measure in the heating season (mid-September–end April) in the lowest living rooms | Not an acute emergency; reference level **300 Bq/m³** annual average; 2nd cause of lung cancer after tobacco; aerate ≥10 min/day; IAL mandatory in zone 3. [`radon-auvergne`](entries/radon-auvergne.md) |

> **The food overlaps:** ail des ours / colchique / muguet, girolle / cortinaire, and any mushroom /
> amanite. Any spring-greens or mushroom query **must** cross-check the matching hazard entry before
> anything is eaten. Any berry or ground-level harvest cross-checks the echinococcosis entry.

> **Not yet written for this biome:** forest fire as a dedicated hazard entry, tularémie as a
> dedicated hazard entry, processionary caterpillars, Asian hornet, livestock guardian dogs, cold and
> hypothermia (see [`../../../substrate/06_first_aid/_index.md`](../../../substrate/06_first_aid/_index.md)),
> water-borne disease from streams (see [`../../../substrate/02_water/_index.md`](../../../substrate/02_water/_index.md)).

## Synthesis & load order

The realistic threats here are **on your plate, on your skin and in the air of your house**: a
deadly mushroom confused with an edible, a colchique leaf in the pesto, a tick you did not find for a
day, a viper in the grass, fox eggs on the berries, radon in a poorly ventilated house. The control
for all of them is **avoidance first** (positive-ID gate, covered skin, tick checks, gloves, cooking,
ventilation), then a known response and a clear emergency threshold.

```
1. This hazard surface (above)  — identify what shares your habitat/season
2. The hazard entry             — Identify → Avoid → If Exposed/Bitten/Stung → ⚠ WHEN IT'S AN EMERGENCY
3. For toxic plants/mushrooms   — read the positive-ID gate first, then the biome's edible-plants
                                  and mushrooms look-alike matrices
4. First-aid response           → in the hazard entries themselves. General first aid in
                                  ../../../substrate/06_first_aid/ : thermal-injury-hypo-hyperthermia,
                                  anaphylaxis-and-allergic-reaction, wound-infection-management
5. CITE (ARS ARA, Santé publique France, MNHN, SFMU, CNR, Géorisques, prefectures — T1/T2)
```

## Manifest (present entries)

| entry_id | path | type | region | season | edibility_status | hazard_severity | confusability_level | expert_id_required | source_tier | source_count | review_status |
|----------|------|------|--------|--------|------------------|-----------------|---------------------|--------------------|-------------|--------------|---------------|
| amanite-phalloide-virosa-auvergne | entries/amanite-phalloide-virosa-auvergne.md | HAZARD | auvergne | Aug–Oct (*A. phalloides*); late summer–autumn (*A. virosa*) | deadly-toxic | lethal | deadly-lookalike-exists | true | T1 | 9 | draft |
| cortinaire-orellanus-rubellus-auvergne | entries/cortinaire-orellanus-rubellus-auvergne.md | HAZARD | auvergne | Aug–Nov (peak Sep–Oct) | deadly-toxic | lethal | deadly-lookalike-exists | true | T1 | 9 | draft |
| colchique-muguet-ail-des-ours-auvergne | entries/colchique-muguet-ail-des-ours-auvergne.md | HAZARD | auvergne | Mar–May (leaves, peak Apr); colchique flowers Sep–Nov; muguet spring | deadly-toxic | lethal | deadly-lookalike-exists | true | T1 | 7 | draft |
| tiques-lyme-tbe-auvergne | entries/tiques-lyme-tbe-auvergne.md | HAZARD | auvergne | spring–early autumn; any warm day | n/a | high | none | false | T1 | 4 | draft |
| viperes-auvergne | entries/viperes-auvergne.md | HAZARD | auvergne | April–September | n/a | high | moderate | false | T1 | 4 | draft |
| echinococcose-alveolaire-auvergne | entries/echinococcose-alveolaire-auvergne.md | HAZARD | auvergne | year-round (eggs resistant >1 year) | n/a | high | none | false | T1 | 5 | draft |
| radon-auvergne | entries/radon-auvergne.md | HAZARD | auvergne | winter / heating season (measure mid-Sep–end Apr) | n/a | high | none | false | T1 | 5 | draft |

`amanite-phalloide-virosa-auvergne`, `cortinaire-orellanus-rubellus-auvergne` and
`colchique-muguet-ail-des-ours-auvergne` carry `field_id_not_appropriate: true` in-entry and open with
the positive-ID safety gate. All rows are `review_status: draft`.

## `check_manifests`

- [x] Every row maps to an existing file in `entries/`.
- [x] Every entry file has a row (no orphans).
- [x] Required columns filled and matching each entry's front matter.
- [x] Each HAZARD entry carries `## ⚠ WHEN IT'S AN EMERGENCY`; the identification-based entries open
      with the positive-ID gate.
- [x] `hazard_severity: high|lethal` rows cite a T1 source.
- [x] Human safety read (Phase 11) not yet done: all seven entries are `review_status: draft`.
