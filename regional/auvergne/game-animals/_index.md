# Auvergne — Game Animals (GAME-ANIMAL)

> **Disease, look-alike and legal surface first.** Every game entry carries a
> `## ⚠ DISEASE & PARASITE` block and a `## Legal & Ethical Note`. Read this table before pursuing
> game. All five entries are `review_status: draft`: AI-written from opened agency, federation and
> prefecture sources, not yet read by a human reviewer.
>
> Biome: [`../_index.md`](../_index.md). Food hub: [`../food_hub.md`](../food_hub.md). Schema:
> [`../../../SCHEMAS.md`](../../../SCHEMAS.md) §4. Hazards: [`../hazards/_index.md`](../hazards/_index.md).
> France layer (national hunting/fishing law): [`../../_france/_index.md`](../../_france/_index.md).

---

## ⚠ Disease, look-alike & legal surface (read BEFORE pursuing game)

| Animal | ☠ Disease / look-alike watch | Never eat / handling rule | Legal frame (informational, not legal advice) |
|--------|------------------------------|---------------------------|-----------------------------------------------|
| **Sanglier** (*Sus scrofa*) | **Trichinellose** (*Trichinella britovi*) — in France since 1998, human autochthonous cases come from uncontrolled wild boar meat eaten raw or undercooked; **maladie d'Aujeszky** — lethal for hunting dogs | Cook through to **71 °C** at the centre; domestic freezing, smoking and salting are not reliable for *T. britovi*; only laboratory testing can exclude *Trichinella*; keep dogs away from carcasses and raw meat | Chassable; plan de chasse/gestion; ESOD group 3 in Allier 2026-2027; seasons by department 2026-2027 |
| **Chevreuil** (*Capreolus capreolus*) | **Strongyloses** and parasites (lungworm, blood-feeding worms); battue risk; confusion with red deer hind/roe doe (both huntable) | Cook game meat through; wear gloves and keep the knife clean; cool the carcass rapidly | Chassable; **plan de chasse mandatory**; seasons by department 2026-2027 |
| **Cerf élaphe** (*Cervus elaphus*) | **Tuberculose bovine, brucellose bovine, fièvre aphteuse** (OFB); battue risk; road collisions | Cook game meat through; no French numeric target for red deer in the opened sources — use a thermometer and cook through; wear gloves; cool rapidly at 0–7 °C | Chassable; **plan de chasse mandatory**; seasons by department 2026-2027 |
| **Lièvre d'Europe** (*Lepus europaeus*) | **Tularémie** (*Francisella tularensis*) — hares and ticks are the main vectors in France; hunters exposed during dressing; **EBHS** (hare haemorrhagic syndrome) | Wear impervious gloves; avoid contact with skin and fluids; cook through; do not eat a hare found dead or that looked weak/sick | Chassable, not protected; plan de gestion cynégétique in Puy-de-Dôme (27 Sep–29 Nov 2026, quotas, declaration within 24 h); seasons by department 2026-2027 |
| **Renard roux** (*Vulpes vulpes*) | **Échinococcose alvéolaire** (*Echinococcus multilocularis*) — prevalence 10–15% in Cantal and Puy-de-Dôme (2023 survey), first detection in Haute-Loire (<5%), Allier not included; **rage** — France officially free of terrestrial rabies since 2001, last fox rabies case 1998; mange, *Toxocara* | Wear disposable gloves; keep the pelt away from the face and food; wash hands and forearms; cook meat through; domestic freezing does not inactivate *E. multilocularis* eggs | Chassable; **ESOD group 2** (arrêté du 10 août 2026): 03, 15, 63 whole department; 43 except 40 listed communes; Puy-de-Dôme campagnol zone: trapping only with prior declaration |

> **The food overlap:** wild boar and hare are the two entries where a parasite can reach the table
> through undercooked meat; fox and wild boar are the two where gloves and hand hygiene matter. Any
> game query cross-checks the matching entry's `## ⚠ DISEASE & PARASITE` and
> `## ⚠ MANDATORY PREPARATION` before anything is eaten.

> **Not yet written for this biome:** bécasse des bois (PMA 30/year), thrushes, coypu/muskrat,
> badger, pheasant/partridge, rabbit, fallow deer/chamois/mouflon. Tétras-lyre and lièvre variable are
> alpine species, absent from Auvergne. An absent entry is missing data, not a green light.

## Synthesis & load order

Auvergne game is dominated by wild boar, roe deer and red deer, with hare and fox as the small-game
and predator entries. The risks are **disease and handling**, not the animal itself: trichinellosis in
wild boar, tularemia in hare, alveolar echinococcosis in fox, and bacterial/parasitic disease in deer.
The legal frame is departmental and changes every season; the 2026-2027 dates in the entries are
informational and not legal advice.

```
1. This disease/legal surface (above)  — identify the animal and its main risk
2. The game entry                      — Legal & Ethical Note → Harvest → Field Dressing → ... → ⚠ DISEASE & PARASITE → ⚠ MANDATORY PREPARATION
3. Cross-check hazards                 — ticks, echinococcosis, France layer for national rules
4. Check the current prefectural order — dates, quotas, methods, declarations
5. CITE (OFB, Santé publique France, ministries, prefectures, federations — T1/T2)
```

## Manifest (present entries)

| entry_id | path | type | region | season | edibility_status | hazard_severity | confusability_level | expert_id_required | source_tier | source_count | review_status |
|----------|------|------|--------|--------|------------------|-----------------|---------------------|--------------------|-------------|--------------|---------------|
| sanglier-sus-scrofa-auvergne | entries/sanglier-sus-scrofa-auvergne.md | GAME-ANIMAL | auvergne | 2026-2027 by department (informational) | edible-when-prepared | high | none | false | T1 | 15 | draft |
| chevreuil-capreolus-capreolus-auvergne | entries/chevreuil-capreolus-capreolus-auvergne.md | GAME-ANIMAL | auvergne | 2026-2027 by department (informational) | edible-when-prepared | moderate | moderate | false | T1 | 13 | draft |
| cerf-elaphe-cervus-elaphus-auvergne | entries/cerf-elaphe-cervus-elaphus-auvergne.md | GAME-ANIMAL | auvergne | 2026-2027 by department (informational) | edible-when-prepared | high | moderate | false | T1 | 15 | draft |
| lievre-europe-lepus-europaeus-auvergne | entries/lievre-europe-lepus-europaeus-auvergne.md | GAME-ANIMAL | auvergne | 2026-2027 by department (informational) | edible-when-prepared | high | low | false | T1 | 14 | draft |
| renard-roux-vulpes-vulpes-auvergne | entries/renard-roux-vulpes-vulpes-auvergne.md | GAME-ANIMAL | auvergne | 2026-2027 by department (informational) | edible-when-prepared | high | none | false | T1 | 19 | draft |

All rows are `review_status: draft`, `legal_status: regulated`, `preparation_required: true`, and
`field_id_not_appropriate: false`. No protected look-alike was identified for these five species.

## `check_manifests`

- [x] Every row maps to an existing file in `entries/`.
- [x] Every entry file has a row (no orphans).
- [x] Required columns filled and matching each entry's front matter.
- [x] Each entry carries `## Legal & Ethical Note`, the full dressing chain, `## ⚠ DISEASE & PARASITE`
      and `## ⚠ MANDATORY PREPARATION`.
- [x] `hazard_severity: high|lethal` rows cite a T1 source.
- [x] Human safety read (Phase 11) not yet done: all five entries are `review_status: draft`.
