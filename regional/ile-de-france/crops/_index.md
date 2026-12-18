# Île-de-France: Survival Crops (CROP)

> Storable, calorie- or winter-oriented crops for **Île-de-France** (Paris, Hauts-de-Seine, Seine-Saint-Denis,
> Val-de-Marne, and the outer départements: Seine-et-Marne, Yvelines, Essonne, Val-d'Oise). CROP entries
> (`../../../SCHEMAS.md` §3): fit to the regional climate, planting windows, growing, harvest and storage,
> **seed saving**, and `## ⚠ MANDATORY PREPARATION` where any part needs processing to be edible.
>
> France has no USDA zone: `usda_zone: n/a` everywhere, and "Planting Windows (Île-de-France)" replaces the
> schema's "Zone 7a" heading. Emergency numbers, poison centre and alerts: [`../../_france/_index.md`](../../_france/_index.md)
> (Île-de-France centre antipoison **01 40 05 48 48**; **15** / **112**). Biome profile: [`../_index.md`](../_index.md).
> Food hub: [`../food_hub.md`](../food_hub.md). (Both written by the biome pass.)

All six entries are `review_status: draft`: written by an AI from sources opened on 2026-12-18, not yet checked
by a second agent round or a human.

---

## Synthesis

**The calendar.** Météo-France does **not** publish a "last spring frost" or "first autumn frost" date on its
station climate sheets. It publishes, for 1991-2020, the mean number of nights at or below 0, -5 and -10 °C per
month, the mean minimum, and the record lows. Three stations frame the region:

| Station (département, altitude) | Frost nights per year (Tn ≤ 0 °C) | March / April / May | October / November | Nights ≤ -10 °C per year | Record lows: May / September / absolute |
|---|---|---|---|---|---|
| Paris-Montsouris (75, 75 m) | 20.8 | 1.4 / 0.1 / 0 | 0.1 / 1.6 | 0.1 | -0.1 °C (7 May 1874) / 1.8 °C / -23.9 °C (10 Dec 1879) |
| Trappes (78, 167 m) | 39.0 | 4.2 / 1.2 / 0.0 | 0.6 / 3.4 | 0.4 | -1.2 °C (7 May 1957) / -0.5 °C (20 Sept 1952) / -15.8 °C (17 Jan 1985) |
| Melun (77, 91 m) | 46.5 | 5.9 / 2.2 / 0.0 | 1.0 / 4.3 | 0.5 | -2.1 °C (7 May 1957) / 0.4 °C / -19.8 °C (17 Jan 1985) |

Sources: Météo-France fiches climatologiques Paris-Montsouris (75114001), Trappes (78621001), Melun (77306001),
statistiques 1991-2020 et records, opened 2026-12-18 (URLs in each entry). Values are air minima "sous abri";
no opened source quantifies how much colder the ground or a low plot gets.

What it means: **central Paris has about half the frost nights of the outer départements.** Frost-tender crops
(beans, squash) go out from mid-May, a little later on the Yvelines plateau and in Seine-et-Marne; air frost
comes back in October outside Paris and in November in the city. Météo-France's national study of 130 plain
stations (1951-2023) found frost somewhere in France between 14 May and 30 June in 49 of 73 years, so the
Saints de glace (11-13 May) are not a guarantee. Nights at or below -5 °C number 1.6 to 5.5 a year and
nights at or below -10 °C 0.1 to 0.5. Cabbage tolerances found: about -7 to -9 °C (UMD), -9 to -12 °C for a night or
two in young plants (UNH), so most winters are within them, not all; no opened source gives a cold limit for leek or
garlic. The records (-15.8 to -23.9 °C) are below every tolerance found. **No Essonne (91) or Val-d'Oise (95) station sheet was opened**; Trappes is the nearest plateau
reference for western Essonne, Melun for the south-east.

**The crops.**
- **Potato** is the bulk-calorie crop. Plant from late March (Paris) to April (outer départements) in soil at
  least 7 °C; store cool and dark (sources disagree on humidity). Light, sprouts and damage make solanine and chaconine, which cooking
  does not reliably remove: cut out green parts, sprouts and eyes, peel, discard bitter potatoes.
- **Dry bean** is the protein and seed store. Sow from mid-May in warm soil. Raw or undercooked beans contain
  phytohaemagglutinin: **soak 6-12 h, discard the water, boil hard ≥30 min until soft** (EFSA 2026). Steaming,
  microwaving and roasting are less effective (EFSA); a slow cooker is not enough (Health Canada). The bean weevil survives cold.
- **Winter squash** stores for months at about 10-13 °C. The danger is **bitter squash (cucurbitacins)**: a
  hybrid from saved seed looks identical to the edible one, and cooking does not remove the toxin. Taste a
  small raw piece of every squash, bought or grown, and spit it out; bitter means throw it away (most squash
  in the French poison-centre series had been bought in a shop). Buy new seed each year.
- **Cabbage, leek and garlic** carry the winter: cabbage stands in the garden through autumn frosts and keeps
  up to 5 months at 0 °C and 95 % humidity; leeks are dug from the ground all winter under mulch; garlic is
  planted in October and needs about two months of 0-10 °C cold to form bulbs.

**Urban soil comes before the calendar.** In Paris and the inner suburbs, garden soil can hold lead and other
metals; the reference values, sources and exposure routes are in the urban-soil hazard entry (this domain did not
verify them). An ARS Pays de la Loire sheet on metal-contaminated soil (written for residents near the former La Lucette mine,
Le Genest-Saint-Isle, June 2023) advises avoiding **leek** (with chard and celery), **carrot** and **potato** on such soil and prefers fruit
vegetables (tomato, pepper, **squash**, cucumber). Read the urban-soil hazard entry before growing on city ground:
`../hazards/entries/urban-garden-soil-contamination-idf.md` (HAZARD, owned by the hazards domain).

**Seed saving** is where these crops differ most. Potato and garlic are clones: replant tubers or cloves, and
renew from certified stock when yields fall. Dry bean is the easy one: self-pollinating, 3-6 m isolation for home
seed. Squash seed saving is a **poisoning risk** where ornamental gourds grow nearby (coloquinte is the same
species as courgette and citrouille, *Cucurbita pepo*); buy seed. Cabbage and leek are biennials that need a
winter and wide isolation (cabbage: 1000 m between populations in French seed production).

## Load order (this domain)

```
Planning what to grow?          → this Synthesis + the manifest (storability; days to maturity vs the frost table)
Growing on city or unknown soil? → ../hazards/entries/urban-garden-soil-contamination-idf.md FIRST
                                   (reference values, raised beds, wash/peel, which crops to avoid)
Squash or pumpkin to eat?       → entries/courge-hiver-winter-squash-idf.md: ⚠ Look-Alikes + ⚠ MANDATORY PREPARATION FIRST
                                   (bought seed only; raw taste test, spit; bitter = discard; cooking does not help)
Dry beans to cook?              → entries/haricot-sec-dry-bean-idf.md ⚠ MANDATORY PREPARATION FIRST
                                   (soak 6-12 h, discard water, boil ≥30 min at a full boil until soft)
Green, sprouted or bitter potatoes? → entries/pomme-de-terre-potato-idf.md ⚠ MANDATORY PREPARATION FIRST
                                   (cut out green, sprouts, eyes; peel; discard bitter, old, shrivelled, heavily sprouted)
Winter vegetables?              → entries/chou-pomme-cabbage-idf.md, entries/poireau-leek-idf.md, entries/ail-garlic-idf.md
Someone ill after eating?       → ../../_france/_index.md §1-2 (centre antipoison 01 40 05 48 48; 15 / 112)
Putting food by?                → ../../../05_food.md (universal food guide)
```

## Manifest

Sorted with the highest `hazard_severity` / `confusability_level` first.

| entry_id | path | type | region | season | edibility_status | hazard_severity | confusability_level | expert_id_required | source_tier | source_count | review_status |
|----------|------|------|--------|--------|------------------|-----------------|---------------------|--------------------|-------------|--------------|---------------|
| courge-hiver-winter-squash-idf | entries/courge-hiver-winter-squash-idf.md | CROP | ile-de-france | sow/set out from mid-to-late May (soil ~18 °C, after frost); harvest Sept-Oct before heavy frost; store at 10-13 °C | edible-when-prepared | moderate | high | false | T1 | 10 | draft |
| haricot-sec-dry-bean-idf | entries/haricot-sec-dry-bean-idf.md | CROP | ile-de-france | sow from mid-May (soil 15-20 °C, after frost); harvest mid-Aug to mid-Sept when >80 % of pods are dry | edible-when-prepared | moderate | none | false | T1 | 10 | draft |
| pomme-de-terre-potato-idf | entries/pomme-de-terre-potato-idf.md | CROP | ile-de-france | plant late March (Paris) to April (outer départements), soil ≥7 °C; new potatoes 6-8 weeks; storage crop 90-120 days | edible-when-prepared | moderate | none | false | T1 | 11 | draft |
| chou-pomme-cabbage-idf | entries/chou-pomme-cabbage-idf.md | CROP | ile-de-france | spring transplants late March-April; fall crop sown in early summer; harvest into winter; 60-90 days from transplant | edible-raw | none | none | false | T1 | 9 | draft |
| poireau-leek-idf | entries/poireau-leek-idf.md | CROP | ile-de-france | sow in spring, transplant May-summer, dig autumn through winter under mulch | edible-raw | none | none | false | T1 | 7 | draft |
| ail-garlic-idf | entries/ail-garlic-idf.md | CROP | ile-de-france | plant October to early November; lift when about half the foliage is brown (250-270 days) | edible-raw | none | none | false | T1 | 6 | draft |

**Facet notes.**
- `courge-hiver-winter-squash-idf`: `confusability_level: high` because a bitter, toxic hybrid (or an ornamental
  coloquinte) can look exactly like an edible squash (ANSES via Santé.fr). Not `deadly-lookalike-exists`: the
  French poison-centre series of 353 cases (2012-2016) had no deaths and no severe cases, 4 % moderate.
  `expert_id_required: false` because no expert can tell by eye; the discriminator is the raw taste test.
  `field_id_not_appropriate: true` because appearance alone can never clear a squash: the taste test is required.
  `hazard_severity: moderate` (vomiting, bloody diarrhoea, dehydration that can need hospital).
- `haricot-sec-dry-bean-idf`: `hazard_severity: moderate` (EFSA 2026: undercooked beans are a health concern
  for all age groups; symptoms usually short, children more vulnerable).
- `pomme-de-terre-potato-idf`: `hazard_severity: moderate` because Health Canada reports neurological effects
  in serious cases and a few deaths from potato glycoalkaloids. (The Northeast potato entry uses `low`; this pack
  takes the worst documented outcome.)
- Cabbage, leek and garlic need no mandatory preparation and carry no look-alike. **On contaminated soil**, leek
  and potato are among the crops an ARS sheet advises against; see the urban-soil hazard entry.
- `legal_status: n/a` for all: these are garden crops on land you own, rent or are allowed to use. Land and
  harvest rights are in `../../_france/_index.md` §7; nothing here is legal advice.

**Sources.** French T1: Météo-France (climate), ANSES via Santé.fr (squash), the health ministry's
self-consumption guide, ARS Pays de la Loire (crops to avoid on metal-contaminated soil), DRAAF/Chambre régionale
d'agriculture d'Occitanie (garlic storage). EU and foreign T1: EFSA (lectins 2026, glycoalkaloids 2020),
Luxembourg food-safety bodies (ALVA, Division de la sécurité alimentaire), Health Canada. T2: FNAMS/ITAB
seed-production sheets (bean, courgette, cabbage), a French poison-centre case series (Clinical Toxicology 2018),
a CIVAM calendar for Auvergne-Rhône-Alpes. U.S. extension (UMD, UNH, Illinois) is used for climate-independent
growing and storage facts that no opened French page gave. French chambre d'agriculture technical sheets could not
be opened (sites in maintenance or 404 on 2026-12-18): this is the pack's largest source gap for growing practice.

## `check_manifests`

- [ ] Every row maps to an existing file in `entries/`.
- [ ] Every entry file has a row (no orphans).
- [ ] Required columns filled.
- [ ] Each CROP entry carries "Planting Windows (Île-de-France)" + "Seed Saving"; `preparation_required: true`
      crops (squash, dry bean, potato) carry `## ⚠ MANDATORY PREPARATION`; squash (`confusability_level: high`)
      carries a look-alike section.
- [ ] No U.S. emergency number or agency is given as an action (France layer numbers only).
- [ ] The urban-soil hazard entry exists at `../hazards/entries/urban-garden-soil-contamination-idf.md`
      ([`urban-garden-soil-contamination-idf`](../hazards/entries/urban-garden-soil-contamination-idf.md)).
- [ ] Frost figures match the biome profile `../_index.md` once it exists (three Météo-France stations, 1991-2020).
