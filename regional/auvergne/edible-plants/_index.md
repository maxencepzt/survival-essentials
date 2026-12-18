# Auvergne — Edible Plants (WILD-EDIBLE-PLANT)

> **Look-alike matrix first.** Every entry in this folder has a deadly or toxic confusable. Read the
> matrix before the manifest, and the entry's `## ⚠ POSITIVE-ID SAFETY GATE` before any "can I eat
> it" answer. The plants of this folder are `review_status: draft`: AI-written from opened agency and
> institutional sources, not yet read by a human reviewer.
>
> Biome: [`../_index.md`](../_index.md). Food hub: [`../food_hub.md`](../food_hub.md). Schema:
> [`../../../SCHEMAS.md`](../../../SCHEMAS.md) §1. Hazards: [`../hazards/_index.md`](../hazards/_index.md).
> France layer: [`../../_france/_index.md`](../../_france/_index.md).

---

## ☠ Look-alike matrix (read BEFORE the edible exemplars)

"What could kill me" before "what can I eat." The discriminators are necessary but **not sufficient**:
confirmation still requires the full gate and, for `field_id_not_appropriate` species, expert
confirmation.

| Edible target | ☠ Deadly / toxic look-alike | Key discriminators (necessary, not sufficient) | What the toxin does |
|---------------|----------------------------|------------------------------------------------|---------------------|
| **Ail des ours** (*Allium ursinum*) | **Colchique** (*Colchicum autumnale*); **muguet** (*Convallaria majalis*) | Ail des ours: **strong garlic smell from the crushed leaf**, leaves oval-pointed on a petiole, elongated white bulb, white star flowers April–early June; leaves February–March [entry](entries/ail-des-ours-allium-ursinum-auvergne.md). Colchique: leaves **rigid, fleshy, rounded at the tip, no petiole**, seeming to emerge from the soil; mauve flowers in autumn (Sep–Nov); round dark bulb. Muguet: **two (sometimes three) rigid leaves on one stem**, white bell flowers, red berries. | Colchique: **colchicine** in all parts, thermostable; digestive and haematological toxicity, can be fatal; cooking does not destroy it. 28 confirmed confusion cases 2020–2022, **2 deaths**, peak April, mainly Grand Est and Auvergne-Rhône-Alpes (53% of confirmed colchique meals in ARA). Muguet: cardiotonic heterosides; 3–5 berries in an adult or 1–2 in a child can cause cardiotoxic effects. In Auvergne (alveolar echinococcosis endemic), cook the leaves **> 60 °C**; washing/freezing do not eliminate the eggs. [`ail-des-ours-allium-ursinum-auvergne`](entries/ail-des-ours-allium-ursinum-auvergne.md), hazard entry [`colchique-muguet-ail-des-ours-auvergne`](../hazards/entries/colchique-muguet-ail-des-ours-auvergne.md) |
| **Gentiane jaune** (*Gentiana lutea*) | **Vératre blanc** (*Veratrum album*) | Gentiane: leaves **opposite**, yellow flowers June–August; root used for drinks; 600–1,850 m in Auvergne [entry](entries/gentiane-jaune-gentiana-lutea-auvergne.md). Vératre: leaves **alternate**, white-greenish flowers; rhizome highly toxic. **Aerial parts withered/absent, or leaf arrangement not checked on the living plant → do not dig**; mark the plant in summer. **Not a survival food: no caloric value; digging it exposes you to Veratrum for no nutritional gain.** | Vératre: steroidal alkaloids; digestive, cardiac and neurological symptoms, 30 min–3 h, life-threatening; 15 symptomatic cases 2012–2018 (confusion of roots for artisanal liqueurs). [`gentiane-jaune-gentiana-lutea-auvergne`](entries/gentiane-jaune-gentiana-lutea-auvergne.md) |
| **Myrtille** (*Vaccinium myrtillus*) | **Belladone** (*Atropa belladonna*); **chèvrefeuille noir** (*Lonicera nigra*) | Myrtille: berries **blue-black with a whitish bloom, single**, leaves ovate and toothed; ripe late July–September [entry](entries/myrtille-vaccinium-myrtillus-auvergne.md). Belladone: **shiny black berries**, star-shaped calyx with 5 teeth, whole plant toxic (hyoscyamine/scopolamine); 2–5 berries dangerous for a child, 10–15 can kill an adult. *Lonicera nigra*: black berries **fused in pairs**, toxic saponins. | Belladone: anticholinergic poisoning. *L. nigra*: toxic saponins, digestive troubles. Belladone is rare in the Auvergne table (11 meshes, VU) but present. In Auvergne (alveolar echinococcosis endemic), cook the berries **> 60 °C**; washing/freezing do not eliminate the eggs. [`myrtille-vaccinium-myrtillus-auvergne`](entries/myrtille-vaccinium-myrtillus-auvergne.md) |
| **Châtaigne** (*Castanea sativa*) | **Marron d'Inde** (*Aesculus hippocastanum*) | Châtaigne: **flattened seed**, burr with **long, numerous spines** [entry](entries/chataigne-castanea-sativa-auvergne.md). Marron d'Inde: **round seed**, burr with **short, spaced prickles**; naturalized in Puy-de-Dôme at rather low altitude. | Marron d'Inde: saponines (aescine) et glucosides (aesculine, fraxine); 80 symptomatic cases 2012–2018 (digestive troubles, oro-pharyngeal irritation); not usually fatal but frequent confusion. [`chataigne-castanea-sativa-auvergne`](entries/chataigne-castanea-sativa-auvergne.md) |
| **Sureau noir** (*Sambucus nigra*) | **Sureau yèble** (*Sambucus ebulus*); **sureau rouge** (*S. racemosa*) | Sureau noir: **shrub 2–5 m**, corymbs **pendant**, ripe black berries September–October (or August–September), edible **cooked**, laxative raw [entry](entries/sureau-noir-sambucus-nigra-auvergne.md). Yèble: **herbaceous perennial with a rhizome, 0.7–1.3 m**, corymbs and black berries **upright**, toxic, severe digestive troubles. *S. racemosa*: red berries, raw vomitive, cyanogenic seeds. | Yèble: toxic berries, severe diarrhoea. *S. racemosa*: raw vomitive, cyanogenic seeds. Sureau noir raw: laxative; cook before eating. [`sureau-noir-sambucus-nigra-auvergne`](entries/sureau-noir-sambucus-nigra-auvergne.md) |

---

## Synthesis & load order

The Auvergne table of the CBN Massif central shows all five edibles and all their confusables present
in the region: ail des ours (213 meshes) with colchique (509) and muguet (301); gentiane (290) with
vératre (266); myrtille (577) with belladone (11, very rare) and chèvrefeuille noir (217); châtaignier
(639) with marronnier d'Inde (1,540 AURA observations); sureau noir (1,110) with yèble (202) and sureau
rouge (598). The load order is strict:

```
1. LOOK-ALIKE MATRIX (above)   — "what could kill me" first
2. This manifest               — find the entry + read its facets
3. The species entry           — positive-ID gate + identification + ⚠ MANDATORY PREPARATION
4. Cross-check hazards          — colchique/muguet hazard entry, France layer for picking rules
5. CITE (ANSES, CBN Massif central, MNHN, regional theses — T1/T2)
For field_id_not_appropriate species: refuse a field-ID-only "eat it." Expert confirmation required.
```

## Manifest (present entries)

| entry_id | path | type | region | season | edibility_status | hazard_severity | confusability_level | expert_id_required | field_id_not_appropriate | source_tier | source_count | review_status |
|----------|------|------|--------|--------|------------------|-----------------|---------------------|--------------------|--------------------------|-------------|--------------|---------------|
| ail-des-ours-allium-ursinum-auvergne | entries/ail-des-ours-allium-ursinum-auvergne.md | WILD-EDIBLE-PLANT | auvergne | leaves Feb–Mar; flowers Apr–early Jun | conditionally-edible | lethal | deadly-lookalike-exists | true | true | T1 | 11 | draft |
| gentiane-jaune-gentiana-lutea-auvergne | entries/gentiane-jaune-gentiana-lutea-auvergne.md | WILD-EDIBLE-PLANT | auvergne | flowers Jun–Aug; root digging mid-Apr–end Nov | conditionally-edible | lethal | deadly-lookalike-exists | true | true | T1 | 8 | draft |
| myrtille-vaccinium-myrtillus-auvergne | entries/myrtille-vaccinium-myrtillus-auvergne.md | WILD-EDIBLE-PLANT | auvergne | ripe berries late Jul–Sep | conditionally-edible | lethal | deadly-lookalike-exists | true | true | T1 | 15 | draft |
| chataigne-castanea-sativa-auvergne | entries/chataigne-castanea-sativa-auvergne.md | WILD-EDIBLE-PLANT | auvergne | autumn (late Sep–mid-Dec) | edible-when-prepared | high | deadly-lookalike-exists | true | true | T1 | 12 | draft |
| sureau-noir-sambucus-nigra-auvergne | entries/sureau-noir-sambucus-nigra-auvergne.md | WILD-EDIBLE-PLANT | auvergne | flowers May–Jun/Jul; ripe berries Sep–Oct (or Aug–Sep) | edible-when-prepared | high | deadly-lookalike-exists | true | true | T1 | 7 | draft |

**Facet rationale:** all five rows are `confusability_level: deadly-lookalike-exists`,
`expert_id_required: true`, `field_id_not_appropriate: true`, `preparation_required: true` and
`legal_status: regulated` because each edible has a deadly or seriously toxic confusable, each needs
preparation (cooking > 60 °C in the Auvergne alveolar-echinococcosis endemic zone for ail des ours
and myrtille; identification and drying/extraction for gentiane; cooking for châtaigne and sureau),
and wild produce belongs to the landowner under Code civil art. 547 and the Code forestier
(R163-5/L163-11). Ail des ours, gentiane and myrtille are `conditionally-edible` (identification,
harvest and preparation conditions; gentiane is not a survival food); châtaigne and sureau are
`edible-when-prepared`. All rows are `review_status: draft`.

## `check_manifests`

- [x] Every row maps to an existing file in `entries/`.
- [x] Every entry file has a row (no orphans).
- [x] Required columns filled and matching each entry's front matter.
- [x] **Look-alike matrix leads this index** (above the manifest).
- [x] Every row is `expert_id_required: true` and `field_id_not_appropriate: true`.
- [x] Each entry opens with `## ⚠ POSITIVE-ID SAFETY GATE`, carries `## Deadly / Toxic Look-Alikes`,
      and carries `## ⚠ MANDATORY PREPARATION` when `preparation_required: true` (all five now
      `preparation_required: true`, each with the block).
- [x] All five entries carry `legal_status: regulated` (Code civil art. 547; Code forestier
      R163-5/L163-11, France layer §7a–7b).
- [x] Human safety read (Phase 11) not yet done: all five entries are `review_status: draft`.
