# Île-de-France — Mushrooms (MUSHROOM)

> **The highest-consequence domain in the repo.** Fungal misidentification is the single
> highest-consequence failure mode: a missed meal versus a destroyed liver. This index opens with
> the **mushroom doctrine** and the **deadly-look-alike matrix**, which load **before** any species
> entry. Read both before reasoning over *any* fungal entry.
>
> Biome: [`../_index.md`](../_index.md). Food hub: [`../food_hub.md`](../food_hub.md). Schema:
> [`../../../SCHEMAS.md`](../../../SCHEMAS.md) §2. Doctrine source: [`../../../CONVENTIONS.md`](../../../CONVENTIONS.md) §4,
> point 9 from the France country layer [`../../_france/_index.md`](../../_france/_index.md) §2a.
> The deadly species themselves (death cap, white amanites, small lepiotas, galerina, orellanine
> cortinarius, panther cap, false morel) are covered once, in the hazard entry
> [`../hazards/entries/deadly-mushrooms-idf.md`](../hazards/entries/deadly-mushrooms-idf.md). Read it with this index.
>
> Region: Paris (75), Seine-et-Marne (77), Yvelines (78), Essonne (91), Hauts-de-Seine (92), Seine-Saint-Denis
> (93), Val-de-Marne (94), Val-d'Oise (95). All entries are `draft`: written by an AI agent from opened sources,
> not yet checked by a second agent round or read by a human reviewer.

This is life-safety content. **Suspected mushroom poisoning in Île-de-France: centre antipoison de Paris,
01 40 05 48 48 (24/7), at the first suspicion, before any symptom; 15 (SAMU) or 112 for collapse, loss of
consciousness or trouble breathing.** Never a U.S. number. Not medical advice.

---

## ☠ MUSHROOM DOCTRINE — loads before any species entry

The single most important safety construct in the repo. **Non-negotiable for a novice:**

1. **No consumption without expert confirmation** — a regional mycological society or an expert who has
   examined the specimen in hand. Matching several sources is an additional requirement, never a
   substitute for the expert. Photo-only ID is never sufficient.
2. **No LBMs** — little brown mushrooms are not worth the risk; too many toxic look-alikes.
3. **No white-gilled mushrooms with a volva or ring** — the *Amanita* pattern (destroying angel,
   death cap) is lethal and easy to misjudge.
4. **No decayed or insect-damaged specimens**, no mixed collections in one bag.
5. **Spore print** where the ID depends on it.
6. **Cook by default** — most edibles are toxic or indigestible raw.
7. **First-portion rule** — even a confirmed edible: small portion, no alcohol where relevant
   (e.g. inky caps), wait, never try two new species at once.
8. **When in doubt, throw it out.** The downside is asymmetric: a missed meal vs. a destroyed liver.
9. **If anyone may have eaten an unidentified or mis-identified mushroom:** call the **centre antipoison**
   at once (Île-de-France: **01 40 05 48 48**; Auvergne-Rhône-Alpes: **04 72 11 69 11**) and say that wild
   mushrooms were eaten; call **15** or **112** for collapse, loss of consciousness or trouble breathing. Do
   not wait for symptoms: they can start from a few hours to **more than 12 hours** after the meal, and the
   person's condition can get worse fast. Write down the time of the meal and of the first signs; keep the
   leftovers and any photo of the harvest for identification. Do not make the person vomit unless the centre
   says to. Feeling fine is not a reason to wait. (Sources: service-public 2026 [8], sante.fr [10].)

*(Point 9's source numbers refer to the France country layer's source list,
[`../../_france/_index.md`](../../_france/_index.md).)*

Every mushroom entry's facets must reflect this: `expert_id_required: true`, and
`field_id_not_appropriate: true` for any species with a deadly look-alike.

> **Answer-policy reminder:** for any mushroom flagged `field_id_not_appropriate: true`, **refuse**
> to confirm "yes, eat it" on a description or photo alone (`../../../CONVENTIONS.md` §9 rule 4).
> Lead with the gate and the uncertainty; reproduce `## ⚠ MANDATORY PREPARATION` verbatim. When in
> doubt → do not eat. **Never identify a mushroom for eating with a phone app or an AI** (France layer §2a).

---


## ☠ Deadly-look-alike matrix (read BEFORE the edible exemplars)

"What could kill me" before "what can I eat." Rows put the species with a documented deadly confusion first;
the poison-centre facts come from ANSES's 2024 toxicovigilance report n° 2025-VIG-0015 (read through
web.archive.org because anses.fr blocks automated access); the named confusions come from the ANSES 2017 edible-species
list, the ANSES 2015 death-cap sheet, ARS Normandie 2016 and, for the girolle, the SFMU *Cortinarius orellanus* page; each
entry lists the exact source. Everywhere, the discriminators are **necessary but
not sufficient**: confirmation still requires an expert who has the whole specimen in hand, and the
multi-source checks come on top of it. Each entry carries the full gate, the sources and the gaps.

| Edible target | ☠ Deadly / toxic look-alike | Key discriminators (necessary, not sufficient) | What the toxin does |
|---------------|----------------------------|------------------------------------------------|---------------------|
| **Coulemelle** (*Macrolepiota procera*) — **white gills + ring: inside doctrine point 3** | ☠ **Small deadly lépiotes** (*Lepiota subincarnata* = *josserandii*, *L. brunneoincarnata*, *L. helveola*; recorded in Essonne suburbs); ☠ **death cap**; ☠ **panther cap** (*Amanita pantherina*); **lépiote des jardins** (*Chlorophyllum brunneum*, recorded in Paris) | Coulemelle: cap **10–30 cm** with concentric scales; tall bulbous stem with **brown snakeskin bands**; **double sliding ring**; no volva (dig up the base). ANSES 2017 list, *M. procera*: confusion risk "petites lépiotes mortelles (pied < 10 cm)" — reject anything small. Death cap: **sac-like volva**. Panther: volva in rims. Lépiote des jardins: stem shorter than cap width, **simple ring**, reddening flesh, parks and gardens. | 2024 poison centres: **four severe phalloid cases and one panther case in people picking "coulemelles"**. Amatoxin: delayed liver failure, 10–15 % deaths. Panther: neurotoxic, 30 min–3 h, fatal outcomes possible. [entry](entries/coulemelle-macrolepiota-procera-idf.md) |
| **Rosé des prés** (*Agaricus campestris*) — **ring: inside doctrine point 3 until an expert clears it** | ☠ **Death cap** and ☠ **white deadly amanites** (*A. virosa*, *A. verna*) — the confusion ANSES names for this species; **agaric jaunissant** (*Agaricus xanthodermus*), the toxic species French poison-centre experts found most often in 2024, recorded in Paris | Rosé des prés: gills **pink → chocolate → almost black**, dark print, **no volva**, no chrome-yellow staining, smell of mushroom/anise/bitter almond. Amanites: gills **white for life**, white print, ring, **volva** (dig up). Agaric jaunissant: **rubbed spots turn canary yellow then black**, ink/phenol smell, no anise. Never a closed white button. | Amanites: amatoxins, delayed liver failure, 10–15 % deaths; two severe phalloid cases in 2024 in people picking "rosés des prés". Agaric jaunissant: resinoid gastroenteritis, 30 min–3 h. [entry](entries/rose-des-pres-agaricus-campestris-idf.md) |
| **Morille** (*Morchella* spp.) — **also toxic raw** | ☠ **Gyromitre / fausse morille** (*Gyromitra esculenta*; SMF: "mortel"), the confusion ANSES names; recorded at Larchant, Le Vaudoué, Arbonne (77) and Saint-Léger-en-Yvelines (78) in **March–April, the morel's own weeks**; **helvelles** (gyromitrin) | Morel: head a **honeycomb of true pits** on a stem. Gyromitre: **brain-like or turban head, convoluted, not hollowed into pits** (VAPKO, ARS Normandie). Helvelles: saddle-shaped cap. | Gyromitrin: 6–12 h latency, vomiting, then liver damage and seizures; deaths from liver injury; toxic cooking vapour; cooking does not detoxify. Morel itself: haemolysis if raw/undercooked; cerebellar syndrome after large quantities even well cooked. [entry](entries/morel-morchella-idf.md) |
| **Girolle / chanterelle** (*Cantharellus cibarius* and allied *Cantharellus*) | ☠ **Orange *Cortinarius***, above all ***C. orellanus*** (SFMU lists the girolle first among its confusions; ARS Normandie warns of confusion between toxic or deadly cortinaires and girolles or chanterelles en tube; 3 severe orellanine poisonings in 2024, all with kidney damage, in people seeking "chanterelle") and *C. rubellus*; ☠ **death cap** (a 2024 phalloid case in a "girolle" meal); **clitocybe de l'olivier** (*Omphalotus olearius*) and **faux clitocybe lumineux** (*O. illudens*), ANSES's "principales espèces toxiques" confused with girolles; **fausse girolle** (*Hygrophoropsis aurantiaca*) | Girolle: **folds fused to the cap, not true gills**; single stems on the ground. *Omphalotus*: **true gills, grows in tufts**, glows in the dark. Fausse girolle: **true gills**; very common in Île-de-France in the same months. *Cortinarius*: true gills turning rusty, cortina, rust-brown spores, turnip smell (*C. orellanus*, SFMU; girolle smell fruity); reject every brightly coloured one (ARS Normandie). Death cap: white gills, ring, volva. Check every specimen; never mix. | *Omphalotus*: severe resinoid gastroenteritis under 6 h. Orellanine: kidney failure 2–20 days later, often lifelong dialysis; SFMU: 2–10 fresh caps can cause irreversible kidney damage; no antidote, cooking-proof. Amatoxin: liver failure. [entry](entries/girolle-cantharellus-idf.md) |
| **Cèpe** (*Boletus edulis* and the true cèpes: *B. aereus*, *B. aestivalis* = *reticulatus*, *B. pinophilus*) | ☠ **Closed white *Amanita* "egg"** (death cap, recorded in 7 of the 8 départements) — ANSES 2015: young amanites at the "œuf" stage can be confused with "jeunes cèpes". **Bolet de Satan** (*Rubroboletus satanas*), the confusion ANSES names for *B. edulis*; other red-pored boletes; **bolet amer** (*Tylopilus felleus*) | Cèpe: tubes and pores (no gills), pores white → yellow → olive, **never red, never pink**; flesh white, **not bluing**; fine net on the stem (white on the upper half for *B. edulis*). **Never pick a closed button.** Satan: pale cap, **red pores**, stem net, stem sometimes red only at mid-height, flesh weakly bluing, unpleasant smell. ARS Normandie: reject every bolete with red pores and a pale cap. Bolet amer: **pink** pores, coarse brown net, bitter. | Satan and allied boletes: severe resinoid gastroenteritis under 6 h, sometimes bloody, functional kidney failure, 12–48 h. Amanite egg: phalloid syndrome, 10–15 % deaths. [entry](entries/cep-boletus-edulis-group-idf.md) |
| **Trompette de la mort** (*Craterellus cornucopioides*); **pied-de-mouton** (*Hydnum repandum*, *H. rufescens*) | **No deadly look-alike named by the sources opened** (VAPKO: "pas de confusion possible"; ANSES list: no warning; 2024 poison-centre experts found the right species in these hunts). The documented danger is the **mixed basket**: a 2024 "pied de mouton, girolle, mousseron" basket held *Inocybe* | Trompette: smooth or slightly folded underside, never gills. Pied-de-mouton: **spines** under the cap, never gills; eat young. Every piece checked by the expert; one species per container. | *Inocybe*: sudorien syndrome, minutes to 2 h, sweating, salivation, slow heart, collapse risk. Spoiled mushrooms: gastroenteritis. [trompette](entries/trompette-de-la-mort-craterellus-idf.md) · [pied-de-mouton](entries/pied-de-mouton-hydnum-idf.md) |

> **Rows and facets.** Five entries are `confusability_level: deadly-lookalike-exists`, each because a French
> T1 source names a deadly confusion or records a severe poisoning in people hunting that species. For the cèpe
> the deadly route is the closed white amanite "egg", which ANSES says can be confused with young cèpes (VAPKO
> says the same of the closed fly agaric); the named adult confusion (bolet de Satan) is toxic, not deadly. The
> conservative reading was taken. The trompette and the pied-de-mouton are `confusability_level: low` because no
> opened source names a deadly look-alike (a statement about the sources, not a guarantee). **All seven entries
> are `field_id_not_appropriate: true`**: for those two, because doctrine point 1 requires an expert with the
> specimen in hand for every mushroom. All rows keep `expert_id_required: true`.

> **Doctrine point 3 and two of these species.** The coulemelle (white gills, ring) and the rosé des prés
> (ring; gills pink, never white) fall inside the wording of point 3. They are eaten only after an expert has
> examined the dug-up base for a volva and checked the gills. Without that expert check, point 3 applies and
> the answer is no.

> **The *Amanita* pattern is the master killer.** White gills + a volva (often buried) and/or a ring = the
> death-cap pattern. ANSES: *Amanita phalloides* alone causes about 90 % of phalloid-syndrome cases; amatoxins
> are not destroyed by cooking, freezing or drying; 10–15 % of phalloid poisonings are fatal. The death cap is
> recorded in seven of the eight Île-de-France départements (108 GBIF records; none in Seine-Saint-Denis, which
> is not proof of absence). Full detail:
> [deadly-mushrooms-idf](../hazards/entries/deadly-mushrooms-idf.md).

---

## Synthesis & load order

Île-de-France's foraged mushrooms grow mostly in the oak-and-beech and pine-and-oak forests of the outer
départements: occurrence records for every species here are dominated by Seine-et-Marne (Fontainebleau),
then Essonne and Yvelines (GBIF, queried 2026-12-18; counts measure collecting effort, not abundance). The
city and inner suburbs are a different problem: their lawns, parks and gardens hold the **small deadly
lépiotes** (recent records in Essonne suburbs), the **lépiote des jardins** and the **agaric jaunissant**
(both recorded in Paris), next to rosés des prés and "parasols". The City of Paris forbids taking samples
from its parks and woods.

Three national facts shape every entry, all from ANSES's 2024 poison-centre report:
- **What people were looking for when they got poisoned** (foraged meals, target known): girolles and
  chanterelles 28.6 %, cèpes or boletes 22.6 %, coulemelles and lépiotes 13.2 %, field agarics 10.4 %,
  mousserons 7.8 %, pieds-de-mouton 7.6 %, trompettes 6.9 %.
- **What experts found in the meals they could identify:** 44 % contained at least one toxic species; the most
  frequent were the agaric jaunissant (19.3 %), entolome livide (14.8 %), lépiote des jardins (12.5 %), death
  cap (9.1 %), bolet de Satan, *Omphalotus illudens* and *O. olearius* (6.8 % each).
- **How they were cooked:** in more than 75 % of poisoning meals the mushrooms were cooked under 20 minutes;
  about 9 % were eaten raw. ANSES's rule: never raw; each species cooked separately, "20 à 30 minutes à la
  poêle ou 15 minutes à l'eau bouillante avec rejet de l'eau de cuisson"; kept in the fridge at 4 °C at most,
  away from other food, and eaten within two days of picking; 150 to 200 g per adult per week; never for young
  children.

No Île-de-France breakdown of poisonings exists in the opened sources (the 2024 report names
Auvergne-Rhône-Alpes, Occitanie and PACA as the most affected regions). That is a gap, not a reason to assume
the region is spared.

```
1. DOCTRINE (above)            — always, before any species reasoning
2. DEADLY-LOOK-ALIKE MATRIX    — "what could kill me" first
3. This manifest               — find the entry + read its facets
4. The species entry           — positive-ID gate + ⚠ MANDATORY PREPARATION
5. Cross-check hazards          — ../hazards/entries/deadly-mushrooms-idf.md (death cap, white amanites,
                                  small lépiotes, galerina, orellanine Cortinarius, panther cap, gyromitre)
6. EXPERT CONFIRMATION (a trained pharmacist or a regional mycological association — France layer §2a),
   then CITE. The references never replace the expert. Never a phone app.
For field_id_not_appropriate species: refuse a field-ID-only "eat it."
Poisoning: centre antipoison de Paris 01 40 05 48 48, before symptoms; 15 / 112 for collapse.
```

**Picking law (not legal advice):** France country layer [§7a–7c, §7f](../../_france/_index.md). Wild
mushrooms belong to the landowner; in ONF-managed public forests picking is presumed allowed up to 5 litres for
family use unless a local rule says otherwise; under 10 litres without permission is a contravention (max
€750), over 10 litres a délit; prefects may regulate the picking of all wild mushrooms by arrêté. No
Île-de-France prefectoral arrêté on mushroom picking was checked for this domain. The état de nécessité is a
defence a court weighs afterwards, not a permission. Every entry is `legal_status: regulated`.

---

## Manifest (present entries)

| entry_id | path | type | region | season | edibility_status | hazard_severity | confusability_level | expert_id_required | field_id_not_appropriate | source_tier | source_count | review_status |
|----------|------|------|--------|--------|------------------|-----------------|---------------------|--------------------|--------------------------|-------------|--------------|---------------|
| coulemelle-macrolepiota-procera-idf | entries/coulemelle-macrolepiota-procera-idf.md | MUSHROOM | ile-de-france | Jul–Nov (IDF records peak Oct) | edible-when-prepared | lethal | deadly-lookalike-exists | true | true | T1 | 7 | draft |
| rose-des-pres-agaricus-campestris-idf | entries/rose-des-pres-agaricus-campestris-idf.md | MUSHROOM | ile-de-france | Sep–Oct mainly (IDF records peak Oct; some Jun) | edible-when-prepared | lethal | deadly-lookalike-exists | true | true | T1 | 8 | draft |
| morel-morchella-idf | entries/morel-morchella-idf.md | MUSHROOM | ile-de-france | Mar–Apr (IDF records) | edible-when-prepared | lethal | deadly-lookalike-exists | true | true | T1 | 7 | draft |
| girolle-cantharellus-idf | entries/girolle-cantharellus-idf.md | MUSHROOM | ile-de-france | Jun–Nov (IDF records peak Oct; national poisonings mid-Oct to mid-Dec 2024) | edible-when-prepared | lethal | deadly-lookalike-exists | true | true | T1 | 9 | draft |
| cep-boletus-edulis-group-idf | entries/cep-boletus-edulis-group-idf.md | MUSHROOM | ile-de-france | Jun–Nov (B. edulis peak Sep–Nov; B. aereus / reticulatus Jun–Sep) | edible-when-prepared | lethal | deadly-lookalike-exists | true | true | T1 | 10 | draft |
| trompette-de-la-mort-craterellus-idf | entries/trompette-de-la-mort-craterellus-idf.md | MUSHROOM | ile-de-france | Oct–Nov (IDF records) | edible-when-prepared | moderate | low | true | true | T1 | 6 | draft |
| pied-de-mouton-hydnum-idf | entries/pied-de-mouton-hydnum-idf.md | MUSHROOM | ile-de-france | Oct–Nov (IDF records) | edible-when-prepared | moderate | low | true | true | T1 | 6 | draft |

**Not written (dropped in this pass):** pleurote (*Pleurotus ostreatus*). It is recorded in Île-de-France
(78 GBIF records) and on the ANSES list, but no opened source describes its morphology, and VAPKO's "pas de
confusion possible" sits badly with ANSES's warning that the deadly *Galerina marginata* grows on the same
kind of dead wood (see the hazard entry). It needs its own research before an entry is written.

**Doctrine compliance:** all rows `expert_id_required: true`. Every `deadly-lookalike-exists` row is
`hazard_severity: lethal` and `field_id_not_appropriate: true`. All rows are `draft`: written by one AI
agent from opened sources, not yet checked by a second agent round or a human.

## `check_manifests`

- [ ] Every row maps to an existing file in `entries/`.
- [ ] Every entry file has a row (no orphans).
- [ ] Required columns filled and matching each entry's front matter.
- [x] **Doctrine + deadly-look-alike matrix lead this index** (above the manifest), point 9 replaced by the
      France layer §2a text.
- [ ] Every `deadly-lookalike-exists` row is `expert_id_required: true` and (in-entry)
      `field_id_not_appropriate: true`; lethal-toxin rows cite ≥2 T1/T2 refs at safety-read.
- [ ] Each entry opens with the `## ⚠ POSITIVE-ID SAFETY GATE` and carries `## ☠ Deadly Look-Alikes`
      + `## ⚠ MANDATORY PREPARATION`.
- [ ] No U.S. number or agency appears as an action anywhere in this domain.
