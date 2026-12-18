# Auvergne — Survival Crops (CROP)

> Crops for Auvergne altitudes: what earns space, when to plant by altitude band, and how to keep
> the line going. All five entries are `review_status: draft`: AI-written from opened French
> agricultural sources, not yet read by a human reviewer.
>
> Biome: [`../_index.md`](../_index.md). Food hub: [`../food_hub.md`](../food_hub.md). Schema:
> [`../../../SCHEMAS.md`](../../../SCHEMAS.md) §3. France layer: [`../../_france/_index.md`](../../_france/_index.md).

---

## Synthesis

- **Lentille verte du Puy** (*Lens culinaris*, variety Anicia): AOP strictly Haute-Loire, 600–800 m in
  the Puy basin and 900–1,000 m on the volcanic Velay; dry summer, volcanic soils that drain quickly;
  sowing 15 February–31 May (early advice up to 10 April, late after 20 April; >1,000 m 300–320
  grains/m²); harvest 20 July–15 September. Anicia is the only variety allowed under the AOP.
- **Sarrasin** (*Fagopyrum esculentum*): short cycle 100–120 days, poor acid soils, low nitrogen need;
  frost-sensitive; sow after frost on soil warmed to 10 °C (late April–mid-June; ideal 20 May–20 June;
  in altitude sow early); harvest September–October (up to 15 November); dry to 11–12%. Good at
  400–900 m, medium above 1,000 m.
- **Seigle** (*Secale cereale*): the most rustic cereal, tolerates acid and poor soils, resists winter
  and spring frosts, lower nitrogen need; limits are lodging with excess nitrogen and **ergot**
  (ergot alkaloids can cause convulsions, paralyses and death after respiratory or cardiac arrest;
  for unprocessed rye, sclerotia ≤ 0.5 g/kg until 30 June 2025 and ≤ 0.2 g/kg from 1 July 2025 for
  human food, 1 g/kg for animals; cleaning does not guarantee removal and cooking does not make
  contaminated grain edible). Autumn sowing; in mountain zones (Haute-Loire plateaus, Cantal) sow
  from early October; AURA trials at 600 m and 850 m.
- **Pomme de terre** (*Solanum tuberosum*): calorie base and storable; Limagne and lowlands, medium
  above 1,000 m; planting 21 March–1 June (soil at 10 cm > 8 °C); foliage damaged around −2 °C;
  **mildiou** favoured by humidity, fog and 12–25 °C; Colorado beetle from week 19; harvest primeurs
  July–August, storage August–September; defoliation July–September.
- **Choux et poireau d'hiver** (*Brassica oleracea*, *Allium ampeloprasum* var. *porrum*): leek very
  frost-resistant (young plants sensitive), Brussels sprouts and kale tolerant or little sensitive,
  cabbage and cauliflower sensitive to −3/−5 °C depending on stage; zero vegetation for cabbages
  3–5 °C; field storage possible with protection; above 1,000 m protect or store. Calendar: cabbages
  planted March–July, harvested August–December; leeks sown April–May, planted May–July, harvested
  August–February.

## Load order (this domain)

```
1. This synthesis             — which crop fits which altitude band and why
2. The crop entry             — Zone Fit → Planting Windows (Auvergne) → Growing → Harvest & Storage → Seed Saving → ⚠ MANDATORY PREPARATION
3. Frost and altitude         — ../_index.md (Météo-France 1991-2020 normals, AP3C frost dates)
4. CITE (Météo-France, DRAAF, Chambres d'agriculture, INRAE, INAO — T1/T2)
```

## Manifest (present entries)

| entry_id | path | type | region | season | edibility_status | hazard_severity | confusability_level | expert_id_required | source_tier | source_count | review_status |
|----------|------|------|--------|--------|------------------|-----------------|---------------------|--------------------|-------------|--------------|---------------|
| lentille-verte-du-puy-auvergne | entries/lentille-verte-du-puy-auvergne.md | CROP | auvergne | sow 15 Feb–31 May; harvest 20 Jul–15 Sep | edible-when-prepared | none | none | false | T1 | 8 | draft |
| sarrasin-auvergne | entries/sarrasin-auvergne.md | CROP | auvergne | sow late Apr–mid-Jun; harvest Sep–Oct | edible-when-prepared | none | none | false | T1 | 9 | draft |
| seigle-auvergne | entries/seigle-auvergne.md | CROP | auvergne | autumn sowing (from early Oct in mountain zones); harvest Jul–Aug | edible-when-prepared | high | low | false | T1 | 13 | draft |
| pomme-de-terre-auvergne | entries/pomme-de-terre-auvergne.md | CROP | auvergne | plant 21 Mar–1 Jun; harvest Jul–Sep | edible-when-prepared | low | none | false | T1 | 15 | draft |
| choux-et-poireau-d-hiver-auvergne | entries/choux-et-poireau-d-hiver-auvergne.md | CROP | auvergne | cabbages planted Mar–Jul, harvested Aug–Dec; leeks sown Apr–May, harvested Aug–Feb | edible-raw | none | none | false | T1 | 11 | draft |

All rows are `review_status: draft`, `legal_status: n/a`, `expert_id_required: false` and
`field_id_not_appropriate: false`.

## `check_manifests`

- [x] Every row maps to an existing file in `entries/`.
- [x] Every entry file has a row (no orphans).
- [x] Required columns filled and matching each entry's front matter.
- [x] Each entry carries `## Planting Windows (Auvergne)` (adaptation of the Zone 7a heading, since
      `usda_zone: n/a`), `## Seed Saving`, and `## ⚠ MANDATORY PREPARATION` where `preparation_required: true`.
- [x] Human safety read (Phase 11) not yet done: all five entries are `review_status: draft`.
