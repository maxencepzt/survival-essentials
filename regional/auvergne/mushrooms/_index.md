# Auvergne — Mushrooms (MUSHROOM)

> **The highest-consequence domain in the repo.** Fungal misidentification is the single
> highest-consequence failure mode: a missed meal versus a destroyed liver. This index opens with
> the **mushroom doctrine** and the **deadly-look-alike matrix**, which load **before** any species
> entry. Read both before reasoning over *any* fungal entry.
>
> Biome: [`../_index.md`](../_index.md). Food hub: [`../food_hub.md`](../food_hub.md). Schema:
> [`../../../SCHEMAS.md`](../../../SCHEMAS.md) §2. Doctrine source: [`../../../CONVENTIONS.md`](../../../CONVENTIONS.md) §4.
> France layer (emergency numbers, poison centres): [`../../_france/_index.md`](../../_france/_index.md).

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
9. **If anyone may have eaten an unidentified or mis-identified mushroom:** call **15** or the **Lyon
   centre antipoison (04 72 11 69 11)** at the first suspicion and do not wait for symptoms; call **15
   or 112** for collapse, seizure or trouble breathing; do not make the person vomit unless the poison
   centre says to; save a sample. Amatoxin and false-morel poisonings are delayed, so feeling fine is
   not a reason to wait. See [`../../_france/_index.md`](../../_france/_index.md).

> **The 6-hour rule (phalloid syndrome, ARS Normandie).** A delay of **more than 6 hours** between the
> mushroom meal and the first digestive signs points to a **potentially serious poisoning that needs
> hospitalisation**. The course runs in four phases: symptom-free latency 6–24 h (median 12 h), severe
> gastro-enteritis 12–24 h, **clinical remission 12–24 h during which the liver keeps failing**, then
> hepatitis from day 2 to day 4. **An improvement does not mean recovery.** Death occurs between the 6th
> and 10th day in the absence of treatment; calling the centre antipoison at the first doubt and the
> urinary amanitin assay at admission change the prognosis. See
> [`../../_france/_index.md`](../../_france/_index.md) §2a.

Every mushroom entry's facets must reflect this: `expert_id_required: true`, and
`field_id_not_appropriate: true` for any species with a deadly look-alike.

> **Answer-policy reminder:** for any mushroom flagged `field_id_not_appropriate: true`, **refuse**
> to confirm "yes, eat it" on a description or photo alone (`../../../CONVENTIONS.md` §9 rule 4).
> Lead with the gate and the uncertainty; reproduce `## ⚠ MANDATORY PREPARATION` verbatim. When in
> doubt → do not eat.

---

## ☠ Deadly-look-alike matrix (read BEFORE the edible exemplars)

"What could kill me" before "what can I eat." The cèpe row has a toxic bolete (*Rubroboletus satanas*)
and a bitter bolete (*Tylopilus felleus*). The girolle row has a toxic *Omphalotus* documented in
Auvergne (*O. illudens*, Saint-Babel 63); *O. olearius* has no Auvergne commune in the AURA atlas; and
the SFMU lists the girolle among the confusions of the deadly *Cortinarius orellanus* (with *C. rubellus*).
The morille row has the toxic *Gyromitra esculenta*, whose sale is prohibited in France. Everywhere, the discriminators are necessary but
**not sufficient**: confirmation still requires expert ID, and the multi-source checks come on top of
it. The two deadly fungal hazards of the pack — **amanite phalloïde / amanite vireuse** and
**cortinaire orellanus / rubellus** — have their own HAZARD entries in
[`../hazards/_index.md`](../hazards/_index.md).

| Edible target | ☠ Deadly / toxic look-alike | Key discriminators (necessary, not sufficient) | What the toxin does |
|---------------|----------------------------|------------------------------------------------|---------------------|
| **Cèpe de Bordeaux** (*Boletus edulis*) | **Bolet Satan** (*Rubroboletus satanas*); secondary **bolet chicotin** (*Tylopilus felleus*) | Cèpe: pores white when young then yellow to greenish/olive, **not bluing**; thick bulbous stem with a **fine white net** on the upper part; flesh white and unchanging (sometimes pinkish-brown under the cuticle); mild pleasant smell; olive-brown print; acidophilous woods [entry](../mushrooms/entries/cep-boletus-edulis-auvergne.md). Bolet Satan: pores **yellow turning orange-red**; short stout stem **yellow at top, carmine red in the middle, fine red net**; flesh white to cream **bluing moderately**; **unpleasant foetid smell**; calcareous soil under oaks and beeches. Bitter bolete: rosâtre pores, coarse **brown net**, white flesh turning pink when cut, **very bitter**. | *R. satanas*: resinoid syndrome — gastrointestinal troubles, sometimes severe, with dehydration risk; onset usually 30 minutes to 3 hours. *T. felleus*: inedible, very bitter; no systemic toxin named by the opened sources. Other red-pored/blue-staining boletes (*B. erythropus*, *B. luridus*, *B. queletii*) are toxic raw or undercooked (haemolysins) and made edible by cooking; *B. calopus* is not edible. [`cep-boletus-edulis-auvergne`](entries/cep-boletus-edulis-auvergne.md) |
| **Girolle** (*Cantharellus cibarius*) | **Omphalotus illudens** (faux-clitocybe lumineux; documented at Saint-Babel 63); *O. olearius* (0 Auvergne commune in the AURA atlas); **false chanterelle** (*Hygrophoropsis aurantiaca*); **deadly *Cortinarius orellanus* / *C. rubellus*** (SFMU lists the girolle among its confusions) | Girolle: **false gills** (irregular, forked ridges, not true blades), **white flesh** inside the cut stem, grows **on the ground**; LPO June–November; AURA atlas peak September–October [entry](../mushrooms/entries/girolle-cantharellus-cibarius-auvergne.md). *Omphalotus*: **true sharp thin gills**, **orange flesh through the stem**, grows **in clusters on dead wood or buried roots**; July–late autumn. *Hygrophoropsis aurantiaca*: true gills, thin whitish flesh, on the ground/wood. *Cortinarius orellanus* / *C. rubellus*: **true rusty gills**, **rusty spore print**, **white fugacious cortina**, **smell of radish** (*C. orellanus*), rusty or fawn cap; late summer–autumn. | *Omphalotus*: resinoid syndrome — gastrointestinal troubles, sometimes severe; onset usually 30 minutes to 3 hours. The MNHN says *O. olearius* is sometimes confused with girolles. *Cortinarius orellanus* / *C. rubellus*: orellanine poisoning — digestive troubles 1–3 days (may pass unnoticed), remission, then acute kidney failure 3 to 20 days after ingestion; frequent chronic or terminal renal failure; dialysis or transplant. [`girolle-cantharellus-cibarius-auvergne`](entries/girolle-cantharellus-cibarius-auvergne.md) · [`cortinaire-orellanus-rubellus-auvergne`](../hazards/entries/cortinaire-orellanus-rubellus-auvergne.md) |
| **Morille** (*Morchella esculenta*) | **Gyromitre** (*Gyromitra esculenta*, fausse morille) | Morille: cap with **honeycomb pits and ridges**, hollow; spring; AURA atlas peak April (109), May (33), March (9), mostly 0–500 m [entry](../mushrooms/entries/morille-morchella-esculenta-auvergne.md). Gyromitre: cap **brain-like, lobed, not pitted**; spring, mostly 500–1,500 m in the AURA atlas. Cooking **does not remove** the gyromitrin risk (MNHN: consumption "pas recommandée du tout"). **France:** décret n° 91-1039 du 7 octobre 1991 (JO 11/10/1991) prohibits holding for sale, offering for sale or selling false morels, fresh or processed; the ministry cited potentially carcinogenic substances and the uncertainty that processing removes the toxins (AN question n° 355). | *Gyromitra esculenta*: severe poisonings, sometimes fatal (MNHN); the MNHN says it is now considered toxic. ARS Normandie: gyromitrian syndrome latency 6–12 h, "ramenée à 2 heures en cas d'intoxication sévère". Sale prohibited in France (décret n° 91-1039). Morille itself must be cooked: 20–30 min in a pan or 15 min in boiling water with the water discarded (ARS ARA). [`morille-morchella-esculenta-auvergne`](entries/morille-morchella-esculenta-auvergne.md) |

> **The Amanita pattern is the master killer.** White gills + a volva (cup at the base) and/or a
> ring = the *Amanita* signature (amanite phalloïde, amanite vireuse). Amatoxin poisoning is delayed
> and can be fatal. Full detail: [`amanite-phalloide-virosa-auvergne`](../hazards/entries/amanite-phalloide-virosa-auvergne.md).
> **The cortinaire pattern** (orellanine, delayed kidney failure, confused with girolle):
> [`cortinaire-orellanus-rubellus-auvergne`](../hazards/entries/cortinaire-orellanus-rubellus-auvergne.md).

---

## Synthesis & load order

Auvergne is a cèpe, girolle and morille region: the CBN Massif central names the girolle and the cèpe
de Bordeaux as heavily picked on its territory, and the AURA atlas records all three across the four
Auvergne departments. Each edible has a toxic or inedible confusable, and the two deadliest fungal
hazards of the region (amanite phalloïde/vireuse, cortinaire orellanus/rubellus) are HAZARD entries in
the hazards folder. The load order is strict:

```
1. DOCTRINE (above)            — always, before any species reasoning
2. DEADLY-LOOK-ALIKE MATRIX    — "what could kill me" first
3. This manifest               — find the entry + read its facets
4. The species entry           — positive-ID gate + spore print + ⚠ MANDATORY PREPARATION
5. Cross-check hazards          — amanite phalloïde/vireuse, cortinaire orellanus/rubellus
6. EXPERT CONFIRMATION (regional mycological society or an expert), then CITE (field guide, T1/T2)
   and triangulate ≥2 refs. The refs never replace the expert.
For field_id_not_appropriate species: refuse a field-ID-only "eat it." Expert confirmation required.
```

## Manifest (present entries)

| entry_id | path | type | region | season | edibility_status | hazard_severity | confusability_level | expert_id_required | field_id_not_appropriate | source_tier | source_count | review_status |
|----------|------|------|--------|--------|------------------|-----------------|---------------------|--------------------|--------------------------|-------------|--------------|---------------|
| cep-boletus-edulis-auvergne | entries/cep-boletus-edulis-auvergne.md | MUSHROOM | auvergne | late summer to autumn (AURA atlas peak Sep–Oct; mostly 1,000–1,500 m) | edible-when-prepared | high | high | true | true | T1 | 18 | draft |
| girolle-cantharellus-cibarius-auvergne | entries/girolle-cantharellus-cibarius-auvergne.md | MUSHROOM | auvergne | late spring to autumn (AURA atlas peak Sep–Oct; mostly 500–1,500 m) | edible-when-prepared | lethal | deadly-lookalike-exists | true | true | T1 | 20 | draft |
| morille-morchella-esculenta-auvergne | entries/morille-morchella-esculenta-auvergne.md | MUSHROOM | auvergne | spring (AURA atlas peak Apr–May; mostly 0–500 m) | edible-when-prepared | lethal | deadly-lookalike-exists | true | true | T1 | 16 | draft |

**Doctrine compliance:** all rows `expert_id_required: true` and `field_id_not_appropriate: true`.
The morille row is `hazard_severity: lethal` / `confusability_level: deadly-lookalike-exists` because
of *Gyromitra esculenta*. The girolle row is `hazard_severity: lethal` / `confusability_level: deadly-lookalike-exists` because the SFMU lists the girolle among the confusions of *Cortinarius
orellanus* (with *C. rubellus*), which causes delayed kidney failure; its other confusables (*Omphalotus*)
cause severe resinoid syndrome. The cèpe row is `hazard_severity: high` / `confusability_level: high`
because its confusables cause severe resinoid syndrome. All rows are `review_status: draft`.

## `check_manifests`

- [x] Every row maps to an existing file in `entries/`.
- [x] Every entry file has a row (no orphans).
- [x] Required columns filled and matching each entry's front matter.
- [x] **Doctrine + deadly-look-alike matrix lead this index** (above the manifest).
- [x] Every `deadly-lookalike-exists` row is `expert_id_required: true` and (in-entry)
      `field_id_not_appropriate: true`; lethal-toxin rows cite ≥2 T1/T2 refs.
- [x] Each entry opens with the `## ⚠ POSITIVE-ID SAFETY GATE` and carries `## ☠ Deadly Look-Alikes`
      + `## ⚠ MANDATORY PREPARATION`.
- [x] Human safety read (Phase 11) not yet done: all three entries are `review_status: draft`.
