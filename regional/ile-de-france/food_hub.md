# Île-de-France: Food Decision Hub

> **"What can I eat here, and what could kill me?"** This is the retrieval surface that composes plants,
> mushrooms, game, fish, crops, seasonality and hazards into one season-indexed decision flow. Every food or
> consumption question for this region resolves **through here** (retrieval recipe A in
> [`../../AGENTS.md`](../../AGENTS.md)), and **always** routes through the look-alike matrices, the mushroom
> doctrine and `hazards/` **before** any food entry.
>
> Biome profile: [`_index.md`](_index.md). Registry: [`../_index.md`](../_index.md). Calendar:
> [`seasonality.md`](seasonality.md). **France country layer (numbers, poison centre, law): [`../_france/_index.md`](../_france/_index.md). Read it first.**
> Every entry linked below is `review_status: draft`: written by an AI from opened sources, not yet read by a human
> reviewer. Say so when you cite one.

---

> ## ⚠ Read this before any "can I eat it" answer (answer policy)
>
> - **Positive ID or do not consume.** Nothing here is cleared on one trait, one photo, one smell, or the absence
>   of a warning. Every wild plant and mushroom entry carries a positive-ID gate of *several concurrent* traits and
>   a list of traits that disqualify.
> - **Uncertainty first.** Lead with the gate and the checklist, **not** a verdict.
> - **Mushrooms and ail des ours can kill careful people.** Every mushroom entry here is `expert_id_required: true`
>   and `field_id_not_appropriate: true`, and so is [ail des ours](edible-plants/entries/ail-des-ours-allium-ursinum-idf.md)
>   (colchique has killed in France). **Refuse** to confirm "yes, eat it" on a description or photo alone. Every
>   mushroom needs an expert who has examined the specimen in hand (doctrine point 1 in
>   [`mushrooms/_index.md`](mushrooms/_index.md)): a trained pharmacist or a mycological association (France layer
>   §2a). **Never a phone app or an AI.**
> - **"What can I eat?" always starts at the look-alike matrix and, for fungi, the mushroom doctrine.** No list in
>   this hub names a species as ready to eat. Each name below is a link to that entry's gate.
> - **Reproduce `## ⚠ MANDATORY PREPARATION` word for word** for anything that needs cooking, leaching or other
>   treatment: every mushroom, every wild plant, every game animal and fish, dry beans, potatoes
>   and squash. For wild greens and low fruit also reproduce the one in
>   [foraging-borne parasites](hazards/entries/foraging-borne-parasites-idf.md).
> - **If someone may already have eaten an unknown plant or mushroom:** call the **centre antipoison de Paris,
>   01 40 05 48 48** (24/7, the only one in Île-de-France) now, before any symptom. Call **15** (SAMU) or **112**
>   for collapse, convulsions, loss of consciousness or trouble breathing. Do not make the person vomit unless the
>   centre says to. Keep the leftovers and any photo of the harvest; write down the time of the meal. Mushroom
>   symptoms can start more than 12 hours later; feeling fine is not a reason to wait (France layer §2a). This is
>   commonly taught first aid, not medical advice. **Never give a U.S. number.**
> - The absence of a warning is **missing data, not a green light.** Most plants, mushrooms and animals of this
>   region have no entry in this pack.

---

## The decision flow

```
"Can I eat X / what can I eat here right now?"
│
├─ 0. FRANCE LAYER  → ../_france/_index.md  (15 / 112, centre antipoison 01 40 05 48 48, picking/hunting/fishing law §7)
│
├─ 1. ORIENT to season  → seasonality.md  (what category is even in season now?)
│
├─ 2. WHERE are you?  Paris park or bois → fruit and nuts only, never leaves/flowers/roots · forest → 10 L / 5 L caps
│      city or roadside soil → hazards/entries/urban-garden-soil-contamination-idf.md first
│
├─ 3. Pick the category and OPEN ITS INDEX; read the danger surface FIRST:
│      ├─ Wild plant?     → edible-plants/_index.md  → READ THE LOOK-ALIKE MATRIX, then the entry
│      │      ail des ours (colchique, muguet, arum) · châtaigne (marron d'Inde) · sureau (hièble) · pissenlit (séneçon)
│      │      mûre (belladone) · gland (raw tannins) · noisette (allergy) · ortie · NO wild white umbel · NO wild watercress
│      ├─ Mushroom?       → mushrooms/_index.md       → READ THE 9-POINT DOCTRINE (French point 9) + DEADLY-LOOK-ALIKE MATRIX
│      │      coulemelle (small lépiotes, death cap) · rosé des prés (white amanites) · morille (gyromitre)
│      │      girolle (orellanine Cortinarius, Omphalotus) · cèpe (amanite "egg", bolet de Satan) · trompette · pied-de-mouton
│      ├─ Game or fish?   → game-animals/_index.md    → disease, look-alike & legal surface
│      │      sanglier (trichinella, hepatitis E) · chevreuil (hepatitis E) · lièvre, lapin (tularaemia, hepatitis E) · river fish (PCB)
│      └─ Grown food?     → crops/_index.md           → frost-day table + ⚠ MANDATORY PREPARATION
│             squash (bitter = cucurbitacins) · dry bean (PHA lectin) · potato (solanine) · cabbage, leek, garlic
│
├─ 4. CROSS-CHECK hazards → hazards/_index.md  (deadly mushrooms, hemlocks, toxic plants, parasites, soil, water)
│
├─ 5. APPLY the entry's positive-ID gate + ⚠ MANDATORY PREPARATION (word for word)
│
└─ 6. CITE the specific entries and their sources (all draft).  When in doubt → do NOT eat.
```

---

## Routing table: category → index → what leads it

| You're looking at… | Open | The danger surface it leads with | Cross-check |
|--------------------|------|----------------------------------|-------------|
| A **wild plant** (spring greens, berries, nuts) | [`edible-plants/_index.md`](edible-plants/_index.md) | **Look-alike matrix** (target → toxic look-alike or neighbour → discriminators → what it does) | [toxic plants](hazards/entries/toxic-plants-gardens-woods-idf.md), [hemlocks](hazards/entries/deadly-apiaceae-hemlocks-idf.md), [parasites](hazards/entries/foraging-borne-parasites-idf.md) |
| A **mushroom** | [`mushrooms/_index.md`](mushrooms/_index.md) | **Mushroom doctrine (9 points, French point 9; expert in hand first) + deadly-look-alike matrix** | [deadly mushrooms](hazards/entries/deadly-mushrooms-idf.md) (death cap, white amanites, small lépiotes, galerina, orellanine *Cortinarius*, panther cap, gyromitre) |
| **Game / river fish** | [`game-animals/_index.md`](game-animals/_index.md) | Disease, look-alike & legal surface: trichinella, hepatitis E, tularaemia, PCB; permis de chasser and the prefectoral arrêté | [ticks](hazards/entries/ticks-idf.md), [urban pollution](hazards/entries/urban-pollution-exposures-idf.md) (PCB in fish) |
| **Grown food** | [`crops/_index.md`](crops/_index.md) | Frost-day table (no official frost date exists) and **⚠ MANDATORY PREPARATION** (squash, beans, potato) | [urban garden soil](hazards/entries/urban-garden-soil-contamination-idf.md) **before** planting on city ground |
| **Processing technique** (gut, skin, cook, preserve) | [`../../substrate/05_food/_index.md`](../../substrate/05_food/_index.md) | Universal craft; its cook temperatures and agencies are U.S., so **the French entries' numbers win** (game index) | game `⚠ DISEASE & PARASITE` blocks |
| **Drinking or washing water** | [`../../substrate/02_water/_index.md`](../../substrate/02_water/_index.md) | `⚠ CONTAMINATION` blocks | [water in the city](hazards/entries/water-in-the-city-idf.md) |

### Entry routing (each link opens the gate first)

| Category | Entries, each with its look-alikes and hazards as the entry states them |
|----------|-------------------------------------------------------------------------|
| **Wild plants (8)** | [ail des ours](edible-plants/entries/ail-des-ours-allium-ursinum-idf.md) (**colchique**, no antidote, 2 deaths in France 2020–2022; **muguet**; **arum**; all more common here than ail des ours, which is rare in Île-de-France; garlic smell from the single leaf in hand is necessary, never sufficient; `field_id_not_appropriate: true`) · [châtaigne](edible-plants/entries/chataigne-castanea-sativa-idf.md) (**marron d'Inde**, about 24,000 in the Paris tree inventory against about 200 *Castanea*: identify the tree by its leaf; shell and cook) · [sureau noir](edible-plants/entries/sureau-noir-sambucus-nigra-idf.md) (**hièble**, herbaceous, same flowers and black fruit; green berries, leaves, bark; never raw) · [pissenlit](edible-plants/entries/pissenlit-taraxacum-idf.md) (**séneçon commun**, delayed liver toxicity; protected *Taraxacum palustre*; no dandelions from wet ground) · [mûre / ronce](edible-plants/entries/ronce-mure-rubus-idf.md) (**belladone**, one berry gives symptoms in a small child; morelles, lierre, troène; fox tapeworm on low fruit) · [gland](edible-plants/entries/gland-chene-quercus-idf.md) (the raw acorn itself, tannins; marron d'Inde in parks; `confidence: low`) · [noisette](edible-plants/entries/noisette-corylus-avellana-idf.md) (no toxic look-alike named; nut allergy, anaphylaxis → 15/112; fox tapeworm on fallen nuts) · [ortie](edible-plants/entries/ortie-urtica-dioica-idf.md) (no toxic look-alike named; other plants mixed into the handful; polluted soils; never raw) |
| **Mushrooms (7)** | [coulemelle](mushrooms/entries/coulemelle-macrolepiota-procera-idf.md) (**small deadly lépiotes**, recorded in Essonne suburbs, reject anything with a stem under 10 cm; **death cap**; **panther cap**; lépiote des jardins in Paris; white gills + ring = doctrine point 3) · [rosé des prés](mushrooms/entries/rose-des-pres-agaricus-campestris-idf.md) (**death cap**, **white deadly amanites**; agaric jaunissant, the toxic species most found by poison-centre experts in 2024, recorded in Paris; never a closed white button) · [morille](mushrooms/entries/morel-morchella-idf.md) (**gyromitre**, recorded at Larchant, Le Vaudoué, Arbonne and Saint-Léger-en-Yvelines in the morel's own weeks; toxic cooking vapour; morel itself toxic raw) · [girolle](mushrooms/entries/girolle-cantharellus-idf.md) (**orange *Cortinarius*** such as *C. orellanus* and *C. rubellus*, orellanine, kidney failure 2–20 days later; **death cap**; *Omphalotus*; fausse girolle) · [cèpe](mushrooms/entries/cep-boletus-edulis-group-idf.md) (**closed white amanite "egg"**, death cap recorded in 7 of the 8 départements (no GBIF record in 93, not proof of absence); bolet de Satan; bolet amer; never a closed button) · [trompette de la mort](mushrooms/entries/trompette-de-la-mort-craterellus-idf.md) and [pied-de-mouton](mushrooms/entries/pied-de-mouton-hydnum-idf.md) (no deadly look-alike named by the sources opened; the documented danger is the **mixed basket**, a 2024 basket held *Inocybe*). All seven `expert_id_required: true` |
| **Game and fish (5)** | [sanglier](game-animals/entries/sanglier-wild-boar-idf.md) (**trichinella**: invisible, no sign in the boar; freezing, salting, smoking do not kill it; **hepatitis E**; brucellosis; positive carcass destroyed) · [chevreuil](game-animals/entries/chevreuil-roe-deer-idf.md) (**hepatitis E**; daim and cerf need different bracelets; CWD in France not sourced either way) · [lièvre](game-animals/entries/lievre-europe-brown-hare-idf.md) (**tularaemia**, waterproof gloves, eyes; **hepatitis E**; a clean-looking liver is never proof) · [lapin de garenne](game-animals/entries/lapin-de-garenne-wild-rabbit-idf.md) (tularaemia advice for all game; **hepatitis E**; no rabbit with swollen eyes or head; myxomatosis and VHD not sourced) · [river fish](game-animals/entries/freshwater-fish-idf.md) (**PCB**: Orge, Marne from the Thérouanne to Paris, Seine below Paris, Thérouanne, Esches; eel only exceptionally; mercury, parasites, cyanobacteria not sourced) |
| **Crops (6)** | [winter squash](crops/entries/courge-hiver-winter-squash-idf.md) (**bitter hybrid or coloquinte looks identical**; cucurbitacins survive cooking; 55.8 % of toxic squash in the French series were shop-bought) · [dry bean](crops/entries/haricot-sec-dry-bean-idf.md) (phytohaemagglutinin in raw or undercooked beans; slow cooker not enough) · [potato](crops/entries/pomme-de-terre-potato-idf.md) (green, sprouted, bitter, old tubers: solanine and chaconine; cooking does not reliably remove them) · [cabbage](crops/entries/chou-pomme-cabbage-idf.md), [leek](crops/entries/poireau-leek-idf.md), [garlic](crops/entries/ail-garlic-idf.md) (no mandatory preparation; leek and potato are among crops an ARS sheet advises against on metal-contaminated soil) |
| **Hazards (17)** | Food overlap: [deadly mushrooms](hazards/entries/deadly-mushrooms-idf.md) · [hemlocks](hazards/entries/deadly-apiaceae-hemlocks-idf.md) (grande and petite ciguë, œnanthe safranée) · [toxic garden, park and wood plants](hazards/entries/toxic-plants-gardens-woods-idf.md) (colchique, muguet, arum, if, belladone…) · [foraging-borne parasites](hazards/entries/foraging-borne-parasites-idf.md) (liver fluke, fox tapeworm) · [phototoxic hogweeds](hazards/entries/phototoxic-hogweeds-idf.md) · [urban garden soil](hazards/entries/urban-garden-soil-contamination-idf.md) · [water in the city](hazards/entries/water-in-the-city-idf.md) · [urban pollution](hazards/entries/urban-pollution-exposures-idf.md). In the field: [ticks](hazards/entries/ticks-idf.md) · [vipers](hazards/entries/vipers-and-snakes-idf.md) · [stinging insects](hazards/entries/stinging-insects-hornets-wasps-bees-idf.md) · [processionary caterpillars](hazards/entries/processionary-caterpillars-idf.md). The city: [floods](hazards/entries/seine-and-marne-river-flooding-idf.md) · [heatwave](hazards/entries/heatwave-and-urban-heat-island-idf.md) · [cold and carbon monoxide](hazards/entries/cold-spells-and-carbon-monoxide-idf.md) · [industrial risks](hazards/entries/industrial-and-technological-risks-idf.md) · [outages](hazards/entries/power-transport-and-communication-outages-idf.md) |

### Hazards to know before you eat from each category

- **Plants:** ail des ours is rare here and its look-alikes are not; colchique poisonings run March to May, peak in April. Vomiting or diarrhoea after eating "ail des ours" is the colchique pattern: call the centre antipoison at once ([toxic plants](hazards/entries/toxic-plants-gardens-woods-idf.md)). **No wild white umbel, ever**: the hemlock entry can help you recognise a suspect, never clear a plant; petite ciguë can cause convulsions within an hour ([hemlocks](hazards/entries/deadly-apiaceae-hemlocks-idf.md)). **No wild watercress, ever**: it is the main French source of liver fluke (an estimated 300–350 cases a year) and no opened source gives a cooking method that makes it acceptable ([parasites](hazards/entries/foraging-borne-parasites-idf.md)). Red berries of the if and the drupes of laurier-cerise in parks are toxic and have no entry ([edible-plants matrix](edible-plants/_index.md)).
- **Fox tapeworm (échinococcose alvéolaire):** found in foxes of Seine-et-Marne, Essonne and Seine-Saint-Denis. The Ministry of Agriculture: "Seule une cuisson supérieure à 60°C des fruits et légumes permet d'éliminer le risque de contamination"; intensive washing and home freezing do not. It applies to every wild green and every fruit picked near the ground ([parasites](hazards/entries/foraging-borne-parasites-idf.md)).
- **Mushrooms:** ANSES 2024: 44 % of the poisoning meals experts could identify held at least one toxic species, and more than 75 % had been cooked under 20 minutes. *Amanita phalloides* causes about 90 % of phalloid cases; amatoxins survive cooking, freezing and drying; 10–15 % of phalloid poisonings are fatal. The sudorian syndrome (white *Clitocybe*, *Inocybe*) starts within minutes to 2 h and caused about a third of French mushroom deaths 2010–2017: an early onset is not a reason to relax ([mushrooms index](mushrooms/_index.md), [deadly mushrooms](hazards/entries/deadly-mushrooms-idf.md), France layer §2a).
- **Game:** trichinella in boar (only a negative lab test or full cooking protects); hepatitis E rides on boar, deer, hare and rabbit meat, liver and hands; tularaemia in hare (waterproof gloves). Keep boar and deer meat and offal from pregnant women, immunocompromised people and people with liver disease. **Animal found dead or sick:** do not touch, do not eat; report it to the OFB **Sagir** network (sagir@ofb.gouv.fr) through the fédération des chasseurs. African swine fever: no official page was opened; the entries say nothing about it ([game index](game-animals/_index.md)).
- **Fish:** cooking does not remove PCB; the control is which fish, from where, how often ([river fish](game-animals/entries/freshwater-fish-idf.md)).
- **Crops:** bitter squash, undercooked beans, green or bitter potatoes; on city soil, lead and metals ([crops index](crops/_index.md)).
- **Ticks:** March to November in France; check yourself after any foraging or hunting day ([ticks](hazards/entries/ticks-idf.md)). **Leptospirosis:** river, canal and flood water; tell the doctor about any contact ([water in the city](hazards/entries/water-in-the-city-idf.md)).

### Not yet written for this region

No entry exists for: any wild umbellifer, wild watercress, if and laurier-cerise (matrix rows only, all **not
cleared**); pleurote (dropped: the deadly *Galerina marginata* grows on the same kind of dead wood); wood pigeon,
feral pigeon, red deer, fallow deer, pheasant, partridge, waterfowl, woodcock. For game, use the survey guide
[`../../05_food.md`](../../05_food.md) and the arrêté of the département, and infer nothing from the entries
above. Rabies and bats are national: France layer §3 (any bat contact → centre antirabique). General first aid:
[`../../substrate/06_first_aid/_index.md`](../../substrate/06_first_aid/_index.md) (written for the U.S.: wherever it gives
a U.S. number, call 15 or 112). Say plainly that this region has no entry of its own.

### Cook-to temperatures (internal, °C; from the entries)

| Food | Cook to | Entry |
|------|---------|-------|
| Wild boar, every cut | **74 °C at the core, held 5 minutes, grey through** (DGAL 2024 floor: 71 °C at every point); untested boar never raw, rare, dried, salted or smoked; a positive test means the carcass is destroyed | [sanglier](game-animals/entries/sanglier-wild-boar-idf.md) |
| Roe deer, every cut | **74 °C at the core**; never raw or rare (no carpaccio, tartare, sashimi) | [chevreuil](game-animals/entries/chevreuil-roe-deer-idf.md) |
| Brown hare / wild rabbit | **74 °C at the core**, never pink | [lièvre](game-animals/entries/lievre-europe-brown-hare-idf.md), [lapin](game-animals/entries/lapin-de-garenne-wild-rabbit-idf.md) |
| Liver and offal of boar, deer, hare, rabbit | **Do not eat** (pack rule, hepatitis E; Santé.fr: foods with raw boar or roe deer liver must be "cuits à cœur") | game entries |
| River fish | **63 °C at the core**, or until the flesh is opaque and flakes; never raw; cooking does not remove PCB | [river fish](game-animals/entries/freshwater-fish-idf.md) |
| Every wild mushroom | ANSES: **never raw; 20 to 30 minutes in a pan, or 15 minutes in boiling water and throw the water away**; each species separately; at most 4 °C, eat within 2 days; 150–200 g per adult per week; never for young children. Dried morels: cook after soaking | [mushrooms index](mushrooms/_index.md), each entry |
| Sureau noir berries | Not a meat temperature: never raw; source says above 80 °C; **pack rule: full boil until the berries burst and soften** | [sureau](edible-plants/entries/sureau-noir-sambucus-nigra-idf.md) |
| Ortie | **Boil 5 minutes**; never raw; drying alone not accepted | [ortie](edible-plants/entries/ortie-urtica-dioica-idf.md) |
| Ail des ours; pissenlit; mûres near the ground; fallen nuts | **Above 60 °C** (fox tapeworm; washing and freezing do not remove the eggs): ail des ours cooked, never as raw pesto or salad, and only after the gate (cooking does not fix a wrong plant); pissenlit leaves boiled or simmered until fully wilted, roots scrubbed then boiled or roasted through; low blackberries as jam or compote brought to the boil; hazelnuts picked up from the ground: kernels roasted above 60 °C, never raw; nuts taken from the branch may be eaten raw, a residual risk, not a clearance. Blackberries high on the cane eaten raw are a residual risk you accept | [ail des ours](edible-plants/entries/ail-des-ours-allium-ursinum-idf.md), [pissenlit](edible-plants/entries/pissenlit-taraxacum-idf.md), [mûre](edible-plants/entries/ronce-mure-rubus-idf.md), [noisette](edible-plants/entries/noisette-corylus-avellana-idf.md) |
| Gland | **Leach in hot water** until no longer bitter (one U.S. thesis gives 10× volume at 80 °C, 30 min, 6 changes; unverified, confidence low), dry, **then cook**; start small | [gland](edible-plants/entries/gland-chene-quercus-idf.md) |
| Châtaigne | Shell and **cook** (roast or boil until soft); very bitter = spit, discard that tree's batch | [châtaigne](edible-plants/entries/chataigne-castanea-sativa-idf.md) |
| Dry beans | **Soak 6–12 h, discard the water, boil hard (100 °C) at least 30 minutes until soft**; no slow cooker; green pods boil at least 10 min | [dry bean](crops/entries/haricot-sec-dry-bean-idf.md) |
| Potato, squash | No temperature fixes them. Potato: cut out green parts, sprouts and eyes, peel, discard bitter, old, shrivelled or heavily sprouted, throw away the boiling water. Squash: **taste a small raw piece and spit it out; bitter = throw the whole squash away** | [potato](crops/entries/pomme-de-terre-potato-idf.md), [squash](crops/entries/courge-hiver-winter-squash-idf.md) |

Cooking does not make a poisonous mushroom edible, does not remove cucurbitacins, and does not remove PCB or
metals. Freezing does not kill trichinella or fox-tapeworm eggs.

---

## Île-de-France: where you are decides what you may take (not legal advice)

- **Paris parks, gardens, bois de Boulogne and de Vincennes:** the Ville de Paris rules allow "le ramassage des fruits … en quantité limitée à un usage personnel" and forbid cutting or pulling up plants and flowers, picking seeds or young plants, climbing trees and breaking branches. **Fruit and nuts: yes, for personal use. Leaves, flowers, roots (ail des ours, ortie, pissenlit, sureau flowers): no.** Taking or killing animals and any weapon are forbidden there ([edible-plants index](edible-plants/_index.md), [game index](game-animals/_index.md)).
- **Woods and forests:** wild produce belongs to the owner. Over **10 litres** of mushrooms, fruits or seeds without permission is a délit punished as theft; under 10 litres a contravention (max €750); in ONF-managed public forests permission is presumed up to **5 litres** per person per day, family use, unless a local rule says otherwise. Prefects may regulate mushroom picking by arrêté (France layer §7a–7b).
- **Protected plants:** the **arrêté du 11 mars 1991** protects 167 taxa in Île-de-France on top of the national list, at any time and anywhere in the region; several look like food plants (*Taraxacum palustre*, *Rumex scutatus*, *Allium angulosum*, *A. flavum*…). Penalty up to 3 years and €150,000 (France layer §7c, [biome profile](_index.md)).
- **Hunting:** a **permis de chasser** validated every year with insurance, the right to hunt the land, and the dates of the **prefectoral arrêté** of each département; day only. Trapping needs prefectoral approval (piégeur agréé), so the universal snare technique is illegal for an unapproved person. No hunting arrêté was found for Paris (France layer §7d, [game index](game-animals/_index.md)).
- **Fishing:** membership of an **AAPPMA** (the carte de pêche) and the right-holder's permission; **prefectoral PCB bans** on eating fish from some rivers (status not checked in this session) (France layer §7e, [river fish](game-animals/entries/freshwater-fish-idf.md)).
- **No survival exception.** Code pénal art. 122-7, the *état de nécessité*, is a **defence a court weighs afterwards, not a permission**; it never covers protected species casually, waste, sale, or a danger the person created (France layer §7f).

## Île-de-France: city specifics

- **Polluted soil before any city harvest or garden.** Urban and former industrial land, fill, ground within 30 m of roads, the sewage-spreading plains (78, 95) and Bagneaux-sur-Loing (77) can hold lead and metals; check Géorisques and have the soil tested before growing in the ground ([urban garden soil](hazards/entries/urban-garden-soil-contamination-idf.md)). Pick away from roads and dog areas ([ortie](edible-plants/entries/ortie-urtica-dioica-idf.md), [pissenlit](edible-plants/entries/pissenlit-taraxacum-idf.md)).
- **Paris's non-potable network is raw Seine and Ourcq water**, only screened, not disinfected: the water in the gutters, ornamental fountains, park lakes, the Seine, the Marne and the canals is not drinking water. Do not wash food in it. Boiling kills microbes but does not remove chemical pollution; Paris's reservoirs hold about two days of use, so keep 6 litres per person ([water in the city](hazards/entries/water-in-the-city-idf.md), [boil disinfection](../../substrate/02_water/entries/boil-disinfection.md)).
- **No wild watercress, no wild white umbel**, whatever the hunger (above).
- **12.5 million people on 2 % of France:** foraging pressure is high, most land is owned, and the woods take about 100 million visits a year ([biome profile](_index.md)).

---

## Season → what's worth pursuing here (orienting only; confirm in the indexes)

This mirrors [`seasonality.md`](seasonality.md) and the manifests. It tells you *what category to look at*, never
*what you may eat*. Windows come from the linked entries; mushroom windows are Île-de-France occurrence records,
not promises. Hunting dates are the 2026-2027 arrêtés and change every year.

| Season | Categories to look at | Notes |
|--------|-----------------------|-------|
| **Spring** (Mar–May) | [Ail des ours](edible-plants/entries/ail-des-ours-allium-ursinum-idf.md) (leaves February–March to May); [ortie](edible-plants/entries/ortie-urtica-dioica-idf.md) (early spring, before flowering); [pissenlit](edible-plants/entries/pissenlit-taraxacum-idf.md) (early leaves, spring flowers); [morille](mushrooms/entries/morel-morchella-idf.md) (March–April); potatoes from late March (Paris) or April, cabbage set out late March–April; beans and squash sown from mid-May; boar shooting on authorisation only, 1 April to 31 May 2027 | **Colchique poisonings March to May, peak April**: matrix first. **Gyromitres fruit in the morel's weeks.** Ticks and vipers from March; pine processionary processions late March to early May. Frost possible to April in Paris, into May on the plateaus. |
| **Summer** (Jun–Aug) | [Sureau](edible-plants/entries/sureau-noir-sambucus-nigra-idf.md) flowers June–July; [noisette](edible-plants/entries/noisette-corylus-avellana-idf.md) from late summer; [girolle](mushrooms/entries/girolle-cantharellus-idf.md) and [cèpe](mushrooms/entries/cep-boletus-edulis-group-idf.md) from June, [coulemelle](mushrooms/entries/coulemelle-macrolepiota-procera-idf.md) from July; boar and roe deer stalking from 1 June only with an individual authorisation; boar drives open 15 August; dry beans harvested from mid-August | **Death cap from August.** Hemlocks and hogweeds in flower June to September. Heatwave watch 1 June–15 September. |
| **Autumn** (Sep–Nov) | [Châtaigne](edible-plants/entries/chataigne-castanea-sativa-idf.md) (October); [gland](edible-plants/entries/gland-chene-quercus-idf.md), [mûre](edible-plants/entries/ronce-mure-rubus-idf.md), ripe sureau berries; cèpe (*B. edulis* peak September–November), coulemelle, [rosé des prés](mushrooms/entries/rose-des-pres-agaricus-campestris-idf.md) and girolle (records peak October), [trompette](mushrooms/entries/trompette-de-la-mort-craterellus-idf.md) and [pied-de-mouton](mushrooms/entries/pied-de-mouton-hydnum-idf.md) (October–November); **general hunting season opens 20 September 2026**, hare to 29 November (77: 6 December); squash harvested before heavy frost; garlic planted October to early November | **Marron d'Inde falls in the same weeks as châtaigne.** **Deadly-mushroom peak**: death-cap records peak October, galerina November. Ticks to November. Flood season starts in November. |
| **Winter** (Dec–Feb) | Stored potatoes, squash and garlic; leeks dug as needed; cabbage stands through autumn frosts; general hunting season to 28 February 2027, boar to 31 March 2027 | Lean season: no wild-plant or mushroom window in the entries. Floods (November to March), cold and carbon monoxide from heaters during power cuts ([cold spells](hazards/entries/cold-spells-and-carbon-monoxide-idf.md)). |

---

## Reminders pulled from the priority order

- Food comes after water and shelter. Eat the food you have first, then (only where the law allows) hook and line,
  with trapping last ([`../../substrate/05_food/_index.md`](../../substrate/05_food/_index.md)); in France trapping
  needs prefectoral approval and fishing an AAPPMA card (France layer §7d–7e). Of the wild plants here, only the
  **acorn** and the **chestnut** are starchy staples, and both need long preparation; nuts are fat-rich; the rest are
  seasonal greens and fruit ([edible-plants index](edible-plants/_index.md)). The main calorie crop is the potato;
  dry beans are the protein store ([crops index](crops/_index.md)).
- All surface water needs treatment before drinking; pair any foraging plan with
  [`../../substrate/02_water/_index.md`](../../substrate/02_water/_index.md) and
  [water in the city](hazards/entries/water-in-the-city-idf.md).
- Cook **all** wild meat to 74 °C at the core (fish 63 °C); never eat offal of boar, deer, hare or rabbit, or any
  animal that looked sick or was found dead. Gloves for every carcass.
- Check the land, the protected-plant list and the arrêté of your département before taking anything. No text
  gives a survival exemption.

> **The hub never overrides an entry's gate.** It routes you *to* the gate. If an entry says
> `field_id_not_appropriate`, this hub does not authorize eating; it tells you to get expert confirmation. When
> in doubt, go without. Poisoning: centre antipoison de Paris **01 40 05 48 48**; **15** or **112** for collapse.
