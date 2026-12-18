# Auvergne: Food Decision Hub

> **"What can I eat here, and what could kill me?"** This is the retrieval surface that composes plants,
> mushrooms, game, crops, seasonality and hazards into one season-indexed decision flow. Every food or
> consumption question for this biome resolves **through here** (retrieval recipe A in
> [`../../AGENTS.md`](../../AGENTS.md)), and **always** routes through the look-alike matrices, the mushroom
> doctrine and `hazards/` **before** any food entry.
>
> Biome profile: [`_index.md`](_index.md). Registry: [`../_index.md`](../_index.md). Calendar:
> [`seasonality.md`](seasonality.md). France layer (emergency numbers, poison centres):
> [`../_france/_index.md`](../_france/_index.md).

---

> ## ⚠ Read this before any "can I eat it" answer (answer policy)
>
> - **Positive ID or do not consume.** Nothing here is cleared on one trait, one photo, or the absence of a
>   warning. Every wild plant and mushroom entry carries a positive-ID checklist of *several concurrent*
>   traits and a list of traits that disqualify.
> - **Uncertainty first.** Lead with the gate and the checklist, **not** a verdict.
> - **Mushrooms and toxic-plant look-alikes can kill careful people.** For every mushroom, and for ail des
>   ours, gentiane, myrtille, châtaigne and sureau (`field_id_not_appropriate: true`), **refuse** to confirm
>   "yes, eat it" on a description or photo alone. Every mushroom needs an expert who has examined the
>   specimen in hand (doctrine point 1 in [`mushrooms/_index.md`](mushrooms/_index.md)); a spore print and
>   several matching sources come on top of that, never in place of it.
> - **"What can I eat?" always starts at the look-alike matrix and, for fungi, the mushroom doctrine.** No
>   list in this hub names a species as ready to eat. Each name below is a link to that entry's gate.
> - **Reproduce `## ⚠ MANDATORY PREPARATION` word for word** for anything that needs cooking, boiling or
>   other treatment: mushrooms, châtaigne, gentiane, sureau, ail des ours and myrtille (cook >60 °C against
>   *Echinococcus multilocularis*), potatoes and every wild meat.
> - **Echinococcosis is a regional risk.** Wild berries and greens picked near the ground (myrtille, ail des
>   ours) can carry *E. multilocularis* eggs. Washing reduces but does not remove the risk: cook >60 °C
>   (CNR: 1 min at 100 °C or 15 min at 70 °C; the CNR line is in its cystic-echinococcosis section). Domestic
>   freezing does not kill the eggs. See [echinococcose alvéolaire](hazards/entries/echinococcose-alveolaire-auvergne.md).
> - **If someone may already have eaten an unknown plant or mushroom:** call **15** or the **Lyon centre
>   antipoison (04 72 11 69 11)** now, even with no symptoms. Call **15 or 112** for a seizure, collapse,
>   trouble breathing or if they cannot be woken. Do not make them vomit unless the poison centre says to.
>   Keep a sample of what was eaten. This is commonly taught first aid, not medical advice.
> - The absence of a warning is **missing data, not a green light.** Most plants, mushrooms and game of this
>   region have no entry in this pack.

---

## The decision flow

```
"Can I eat X / what can I eat here right now?"
│
├─ 1. ORIENT to season  → seasonality.md  (what category is even in season now, and at what altitude?)
│
├─ 2. Pick the category and OPEN ITS INDEX; read the danger surface FIRST:
│      ├─ Wild plant?     → edible-plants/_index.md  → READ THE LOOK-ALIKE MATRIX, then the entry
│      │      ail des ours (colchique, muguet) · gentiane jaune (vératre blanc) · myrtille (belladone, chèvrefeuille noir) · châtaigne (marron d'Inde) · sureau noir (sureau yèble)
│      ├─ Mushroom?       → mushrooms/_index.md       → READ THE 9-POINT DOCTRINE + DEADLY-LOOK-ALIKE MATRIX, then the entry
│      │      cèpe (Bolet Satan) · girolle (Omphalotus illudens) · morille (Gyromitra esculenta)   (all need an expert in hand)
│      ├─ Game/meat?      → game-animals/_index.md    → legal and season note + ⚠ DISEASE block
│      │      sanglier (trichinellose, Aujeszky) · chevreuil (strongyloses) · cerf (tuberculose/brucellose) · lièvre (tularémie) · renard (échinococcose alvéolaire)
│      └─ Grown food?     → crops/_index.md           → planting windows by altitude + ⚠ MANDATORY PREPARATION
│             lentille verte du Puy · sarrasin · seigle · pomme de terre · choux et poireau d'hiver
│
├─ 3. CROSS-CHECK hazards → hazards/_index.md  (does a deadly look-alike or toxic plant share this habitat or season?)
│      amanite phalloïde/vireuse · cortinaire orellanus/rubellus · colchique/muguet · tiques (Lyme, TBE) · vipères · échinococcose alvéolaire · radon
│
├─ 4. APPLY the entry's positive-ID gate + ⚠ MANDATORY PREPARATION (word for word)
│
└─ 5. CITE the specific entries and their sources.  When in doubt → do NOT eat.
```

---

## Routing table: category → index → what leads it

| You're looking at… | Open | The danger surface it leads with | Cross-check |
|--------------------|------|----------------------------------|-------------|
| A **wild plant** (spring greens, roots, berries, nuts) | [`edible-plants/_index.md`](edible-plants/_index.md) | **Look-alike matrix** (target → deadly or toxic look-alike → discriminators → what it does) | [`hazards/_index.md`](hazards/_index.md), especially [colchique/muguet](hazards/entries/colchique-muguet-ail-des-ours-auvergne.md) and [echinococcose alvéolaire](hazards/entries/echinococcose-alveolaire-auvergne.md) |
| A **mushroom** | [`mushrooms/_index.md`](mushrooms/_index.md) | **Mushroom doctrine (9 points; expert in hand first) + deadly-look-alike matrix** | [`hazards/_index.md`](hazards/_index.md): [amanite phalloïde/vireuse](hazards/entries/amanite-phalloide-virosa-auvergne.md), [cortinaire orellanus/rubellus](hazards/entries/cortinaire-orellanus-rubellus-auvergne.md) |
| **Game / meat** | [`game-animals/_index.md`](game-animals/_index.md) | Legal and season note + **⚠ DISEASE & PARASITE** (trichinellose, tularémie, échinococcose, tuberculose/brucellose) | [ticks](hazards/entries/tiques-lyme-tbe-auvergne.md), [echinococcose](hazards/entries/echinococcose-alveolaire-auvergne.md), [`hazards/_index.md`](hazards/_index.md) |
| **Grown food** | [`crops/_index.md`](crops/_index.md) | Planting windows by altitude band, and **⚠ MANDATORY PREPARATION** (potato glycoalkaloids, cooking lentils/buckwheat/rye) | [`_index.md`](_index.md) for frost dates by altitude band |
| **Processing technique** (gut, skin, cook, preserve) | [`../../substrate/05_food/_index.md`](../../substrate/05_food/_index.md) | Cook-thoroughly and never-eat rules (universal technique) | game `⚠ DISEASE` blocks |

### Entry routing (each link opens the gate first)

| Category | Entries, each with its look-alikes and hazards as the entry states them |
|----------|-------------------------------------------------------------------------|
| **Wild plants (5)** | [ail des ours](edible-plants/entries/ail-des-ours-allium-ursinum-auvergne.md) (**colchique**, **muguet**; garlic smell from the crushed leaf is necessary but never sufficient; 28 confusion cases and 2 deaths 2020–2022; cook >60 °C against echinococcosis, but cooking does NOT neutralize colchicine; `field_id_not_appropriate: true`) · [gentiane jaune](edible-plants/entries/gentiane-jaune-gentiana-lutea-auvergne.md) (**vératre blanc**; leaves opposite vs alternate; **not a survival food — no caloric value**, digging exposes you to vératre for no nutritional gain; root digging mid-April–end November; `field_id_not_appropriate: true`) · [myrtille](edible-plants/entries/myrtille-vaccinium-myrtillus-auvergne.md) (**belladone**, **chèvrefeuille noir**; berries blue-black with bloom and single; cook >60 °C against echinococcosis; `field_id_not_appropriate: true`) · [châtaigne](edible-plants/entries/chataigne-castanea-sativa-auvergne.md) (**marron d'Inde**; flattened seed and long-spined burr; cook; `field_id_not_appropriate: true`) · [sureau noir](edible-plants/entries/sureau-noir-sambucus-nigra-auvergne.md) (**sureau yèble**, **sureau rouge**; pendant corymbs; cook; `field_id_not_appropriate: true`) |
| **Mushrooms (3)** | [cèpe de Bordeaux](mushrooms/entries/cep-boletus-edulis-auvergne.md) (**Bolet Satan** *Rubroboletus satanas*, resinoid syndrome; bitter bolete *Tylopilus felleus*; pores not bluing, fine white net, mild smell; cook 20–30 min pan or 15 min boiling; `field_id_not_appropriate: true`) · [girolle](mushrooms/entries/girolle-cantharellus-cibarius-auvergne.md) (**Omphalotus illudens**, documented Saint-Babel 63; *O. olearius* absent from Auvergne; **Cortinarius orellanus/rubellus** — orellanine, kidney failure; false chanterelle; false gills, white flesh, on the ground; `field_id_not_appropriate: true`) · [morille](mushrooms/entries/morille-morchella-esculenta-auvergne.md) (**Gyromitra esculenta** — banned from sale in France by décret 91-1039; honeycomb cap vs brain-like cap; cook 20–30 min pan or 15 min boiling with water discarded; `field_id_not_appropriate: true`) |
| **Game animals (5)** | [sanglier](game-animals/entries/sanglier-sus-scrofa-auvergne.md) (**trichinellose** *T. britovi*, **Aujeszky** for dogs, **hepatitis E**; cook to **74 °C at the core for 5 min** (DGAL floor 71 °C at every point); freezing/smoking/salting not reliable; test strongly recommended for private use, mandatory for hunt meals/local sale; positive test = carcass destroyed; plan de chasse/gestion, ESOD 03) · [chevreuil](game-animals/entries/chevreuil-capreolus-capreolus-auvergne.md) (**strongyloses**, **hepatitis E**; cook 74 °C; plan de chasse mandatory) · [cerf élaphe](game-animals/entries/cerf-elaphe-cervus-elaphus-auvergne.md) (**tuberculose bovine, brucellose, fièvre aphteuse**, **hepatitis E**; cook 74 °C; plan de chasse mandatory) · [lièvre](game-animals/entries/lievre-europe-lepus-europaeus-auvergne.md) (**tularémie**, EBHS, **hepatitis E**; gloves, cook 74 °C; plan de gestion 63) · [renard](game-animals/entries/renard-roux-vulpes-vulpes-auvergne.md) (**échinococcose alvéolaire**, prevalence 10–15% Cantal/Puy-de-Dôme; **trichinellose** *T. britovi*; **rage** free since 2001; gloves; cook 74 °C for 5 min; ESOD group 2) |
| **Crops (5)** | [lentille verte du Puy](crops/entries/lentille-verte-du-puy-auvergne.md) (AOP Haute-Loire 600–1,000 m; Anicia only; cook) · [sarrasin](crops/entries/sarrasin-auvergne.md) (400–900 m; frost-sensitive; cook) · [seigle](crops/entries/seigle-auvergne.md) (most rustic cereal; **ergot** — 0.2 g/kg from 1 July 2025 for unprocessed rye; sorting does not guarantee safety; cook/bake) · [pomme de terre](crops/entries/pomme-de-terre-auvergne.md) (Limagne/lowlands; **mildiou**, −2 °C foliage; green/sprouted tubers carry glycoalkaloids) · [choux et poireau d'hiver](crops/entries/choux-et-poireau-d-hiver-auvergne.md) (frost-hardy; field storage with protection; above 1,000 m protect) |
| **Hazards (8)** | [amanite phalloïde/vireuse](hazards/entries/amanite-phalloide-virosa-auvergne.md) · [cortinaire orellanus/rubellus](hazards/entries/cortinaire-orellanus-rubellus-auvergne.md) · [colchique/muguet](hazards/entries/colchique-muguet-ail-des-ours-auvergne.md) · [tiques (Lyme, TBE)](hazards/entries/tiques-lyme-tbe-auvergne.md) · [vipères](hazards/entries/viperes-auvergne.md) · [échinococcose alvéolaire](hazards/entries/echinococcose-alveolaire-auvergne.md) · [radon](hazards/entries/radon-auvergne.md) · [froid, brouillard, neige et foudre en montagne](hazards/entries/froid-brouillard-neige-foudre-montagne-auvergne.md) |

### Hazards to know before you eat from each category

- **Plants:** ail des ours shares spring undergrowth with colchique and muguet; a garlic smell from one leaf in your hand is necessary but never sufficient, and no smell means stop. Gentiane roots share mountain meadows with vératre blanc; gentiane is a bitter, not a survival food. Myrtille shares upland slopes with belladone (rare) and chèvrefeuille noir. Châtaigne shares autumn woods and parks with marron d'Inde. Sureau noir shares hedges with sureau yèble. Any berry or ground-level harvest cross-checks [echinococcose alvéolaire](hazards/entries/echinococcose-alveolaire-auvergne.md): cook >60 °C, washing is not enough.
- **Mushrooms:** the cèpe's look-alike, Bolet Satan, causes resinoid syndrome; the girolle's look-alikes include *Omphalotus illudens* (documented in Auvergne) and **Cortinarius orellanus/rubellus** (orellanine, kidney failure); the morille's look-alike, *Gyromitra esculenta*, causes severe poisonings and is banned from sale in France (décret 91-1039). The two deadliest fungal hazards, amanite phalloïde/vireuse and cortinaire orellanus/rubellus, are HAZARD entries. A small first portion does not clear a doubtful mushroom. See the doctrine.
- **Game:** trichinellose in wild boar and fox (cook 74 °C at the core for 5 min; DGAL floor 71 °C at every point; freezing/smoking/salting not reliable); hepatitis E in boar, deer and hare (cook through, no raw liver/offal, gloves, hand-washing; pregnant women, immunocompromised and liver patients avoid); tularémie in hare (gloves); échinococcose alvéolaire in fox (gloves; freezing does not kill eggs); tuberculosis/brucellosis in deer. Hunting seasons change every year and no cited page gives a survival exemption.
- **Crops:** green or sprouted potatoes; ergot in rye; mildiou in potato; cook lentils, buckwheat and rye.
- **Ticks:** ticks are most abundant in spring and early autumn; check yourself after any foraging or hunting day ([ticks](hazards/entries/tiques-lyme-tbe-auvergne.md)).
- **Vipers:** *V. aspis* south of the Loire, *V. berus* north and in the Massif central; April–September; no tourniquet, incision, suction or Aspivenin ([vipères](hazards/entries/viperes-auvergne.md)).

### Not yet written for this region

Forest fire as a dedicated hazard entry, tularémie as a dedicated hazard entry, processionary caterpillars, Asian hornet, livestock guardian dogs, and many wild plants, mushrooms and game species have no entry here. For mountain cold, fog, snow and lightning see [froid, brouillard, neige et foudre en montagne](hazards/entries/froid-brouillard-neige-foudre-montagne-auvergne.md); for general first aid see [`../../substrate/06_first_aid/_index.md`](../../substrate/06_first_aid/_index.md); for water treatment see [`../../substrate/02_water/_index.md`](../../substrate/02_water/_index.md). An absent entry is missing data, not a green light.

### Cook-to temperatures (internal; from the entries and [`05_food.md`](../../05_food.md#what-temperature-to-cook-to))

| Food | Cook to | Entry |
|------|---------|-------|
| Wild boar (sanglier) and fox, every cut | **74 °C at the core for 5 min** (DGAL floor: **71 °C at every point**), measured with a thermometer at the thickest part | [sanglier](game-animals/entries/sanglier-sus-scrofa-auvergne.md), [renard](game-animals/entries/renard-roux-vulpes-vulpes-auvergne.md) |
| Roe deer, red deer, hare | **74 °C at the core**, measured with a thermometer at the thickest part; never raw or pink | [chevreuil](game-animals/entries/chevreuil-capreolus-capreolus-auvergne.md), [cerf](game-animals/entries/cerf-elaphe-cervus-elaphus-auvergne.md), [lièvre](game-animals/entries/lievre-europe-lepus-europaeus-auvergne.md) |
| Mushrooms (cèpe, girolle, morille) | **20–30 min in a pan, or 15 min in boiling water with the water discarded** (ARS ARA); never raw | [mushrooms index](mushrooms/_index.md) |
| Wild berries and greens picked near the ground (myrtille, ail des ours) | **>60 °C** (Ministry); CNR: **1 min at 100 °C or 15 min at 70 °C** (CNR line is in its cystic-echinococcosis section); washing is not enough; freezing does not kill eggs | [myrtille](edible-plants/entries/myrtille-vaccinium-myrtillus-auvergne.md), [ail des ours](edible-plants/entries/ail-des-ours-allium-ursinum-auvergne.md), [echinococcose](hazards/entries/echinococcose-alveolaire-auvergne.md) |
| Lentils, buckwheat, rye | Cook before eating; the crop entries give the sourced cooking notes where available | [crops index](crops/_index.md) |
| Potatoes | Peel; discard green or sprouted tubers; do not eat sprouts, leaves, stems or flowers | [pomme de terre](crops/entries/pomme-de-terre-auvergne.md) |

Cooking does not neutralize amatoxins, gyromitrin or colchicine, and cooking does not make a poisonous mushroom edible. The mushroom entries give the ARS cooking time and say never eat the species raw.

---

## Season → what's worth pursuing here (orienting only; confirm in the indexes)

This mirrors [`seasonality.md`](seasonality.md). It tells you *what category to look at*, never *what you may
eat*. That decision always runs through the category index's positive-ID gate. Every window comes from the
linked entry; none is a promise for your valley, and **altitude changes everything**: the frost dates and
altitude bands are in [`_index.md`](_index.md).

| Season | Categories to look at | Notes |
|--------|-----------------------|-------|
| **Spring** (Mar–May) | [Ail des ours](edible-plants/entries/ail-des-ours-allium-ursinum-auvergne.md) leaves February–March, flowers April–early June; [morille](mushrooms/entries/morille-morchella-esculenta-auvergne.md) spring, AURA atlas peak April–May; [gentiane](edible-plants/entries/gentiane-jaune-gentiana-lutea-auvergne.md) root digging from mid-April; [myrtille](edible-plants/entries/myrtille-vaccinium-myrtillus-auvergne.md) flowers/early season; lentille sowing 15 February–31 May, potato planting from 21 March, choux planting from March, sarrasin from late April; [vipères](hazards/entries/viperes-auvergne.md) from April; [tiques](hazards/entries/tiques-lyme-tbe-auvergne.md) from spring | **Colchique and muguet share ail des ours weeks** (peak April; 28 cases 2020–2022, 2 deaths): matrix first. [Vératre blanc](edible-plants/entries/gentiane-jaune-gentiana-lutea-auvergne.md) shares gentiane meadows. [Amanite phalloïde](hazards/entries/amanite-phalloide-virosa-auvergne.md) starts in August, not spring. |
| **Summer** (Jun–Aug) | [Myrtille](edible-plants/entries/myrtille-vaccinium-myrtillus-auvergne.md) ripe late July–September (prefectural openings 2026: 4 July in 03 and 63, 6 July in 43); [girolle](mushrooms/entries/girolle-cantharellus-cibarius-auvergne.md) from late spring; [cèpe](mushrooms/entries/cep-boletus-edulis-auvergne.md) from late summer; [gentiane](edible-plants/entries/gentiane-jaune-gentiana-lutea-auvergne.md) flowers June–August; [sureau](edible-plants/entries/sureau-noir-sambucus-nigra-auvergne.md) flowers May–June/July; sarrasin sowing late April–mid-June; lentille harvest from 20 July; potato harvest July–August (primeurs) | [Amanite phalloïde](hazards/entries/amanite-phalloide-virosa-auvergne.md) from August; [cortinaire](hazards/entries/cortinaire-orellanus-rubellus-auvergne.md) from August; [vipères](hazards/entries/viperes-auvergne.md) active; [tiques](hazards/entries/tiques-lyme-tbe-auvergne.md) active. |
| **Fall** (Sep–Nov) | [Cèpe](mushrooms/entries/cep-boletus-edulis-auvergne.md), [girolle](mushrooms/entries/girolle-cantharellus-cibarius-auvergne.md) peak September–October; [châtaigne](edible-plants/entries/chataigne-castanea-sativa-auvergne.md) autumn (late September–mid-December); [sureau](edible-plants/entries/sureau-noir-sambucus-nigra-auvergne.md) berries September–October; [myrtille](edible-plants/entries/myrtille-vaccinium-myrtillus-auvergne.md) to September; seigle sowing from early October in mountain zones; choux harvest August–December; game seasons open by department (see [seasonality](seasonality.md)) | **Amanite phalloïde/vireuse and cortinaire orellanus/rubellus** are in season; **colchique flowers September–November**; [vipères](hazards/entries/viperes-auvergne.md) to September; [tiques](hazards/entries/tiques-lyme-tbe-auvergne.md) again in early autumn; [radon](hazards/entries/radon-auvergne.md) measurement season starts mid-September; [mountain cold, fog, snow and lightning](hazards/entries/froid-brouillard-neige-foudre-montagne-auvergne.md). |
| **Winter** (Dec–Feb) | Stored crops: lentille, seigle, pomme de terre, choux et poireau; late game seasons by department (see [seasonality](seasonality.md)); [ail des ours](edible-plants/entries/ail-des-ours-allium-ursinum-auvergne.md) leaves from February | Lean season for wild food: the wild-plant and mushroom entries give little winter window. [Radon](hazards/entries/radon-auvergne.md) concentrations higher in winter; [tiques](hazards/entries/tiques-lyme-tbe-auvergne.md) can be active on mild days; [mountain cold, fog, snow and lightning](hazards/entries/froid-brouillard-neige-foudre-montagne-auvergne.md). |

---

## Reminders pulled from the priority order

- Calories per unit effort decide survival: **stored food → passive fishing → trapping → foraging →
  gardening** (`../../substrate/05_food/_index.md`). Do not burn more calories foraging than you gain. Every
  wild plant entry here calls its food a seasonal extra, not a staple.
- All surface water here needs treatment before drinking; pair any foraging plan with
  [`../../substrate/02_water/_index.md`](../../substrate/02_water/_index.md).
- Picking is regulated by the landowner's right and by prefectural orders (myrtilles in 03/43/63,
  mushrooms in 43; see [`../_france/_index.md`](../_france/_index.md) and
  [`NOTES_FOR_FRANCE_LAYER.md`](NOTES_FOR_FRANCE_LAYER.md)). Check the landowner and the current order. No
  entry claims a survival exemption.
- Cook **all** wild meat thoroughly; never eat an animal that looks sick or was found dead.
- **Altitude changes everything:** the frost dates and growing-season figures in [`_index.md`](_index.md)
  are given by altitude band. Check your own altitude and the local station.

> **The hub never overrides an entry's gate.** It routes you *to* the gate. If an entry says
> `field_id_not_appropriate`, this hub does not authorize eating; it tells you to get expert confirmation. When
> in doubt, go without.
