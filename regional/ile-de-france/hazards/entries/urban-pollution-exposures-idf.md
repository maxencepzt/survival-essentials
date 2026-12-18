---
entry_id: urban-pollution-exposures-idf
title: Urban Pollution Exposures — Air Episodes, Lead in Soil and Dust, PCB in River Fish (Île-de-France)
type: HAZARD
domain: regional/ile-de-france/hazards
region_scope: ile-de-france
usda_zone: n/a
confidence: medium
source_tier: T1
sources:
  - title: "Seuils réglementaires de pollution de l'air (jeu de données, fournisseur Airparif, mise à jour 11/03/2026) (opened 2026-12-18)"
    publisher: Ville de Paris / data.gouv.fr
    url: https://www.data.gouv.fr/datasets/648bdebce3b1ee74943a42ee
    tier: T1
  - title: "Mesures prises en cas de pic de pollution (07/12/2026) (opened 2026-12-18)"
    publisher: Ville de Paris
    url: https://www.paris.fr/pages/mesures-prises-en-cas-de-pic-de-pollution-2720
    tier: T1
  - title: "Recommandations sanitaires en cas de pollution de l'air (21/05/2026) (opened 2026-12-18)"
    publisher: ARS Île-de-France
    url: https://www.iledefrance.ars.sante.fr/recommandations-sanitaires-en-cas-de-pollution-de-lair
    tier: T1
  - title: "Mortalité attribuable à la pollution atmosphérique en Île-de-France : quelle évolution depuis 10 ans (11/10/2022, mis à jour 23/06/2023) (opened 2026-12-18)"
    publisher: Santé publique France
    url: https://www.santepubliquefrance.fr/regions-et-territoires/ile-de-france/article/mortalite-attribuable-a-la-pollution-atmospherique-en-ile-de-france-quelle-evolution-depuis-10-ans
    tier: T1
  - title: "Bilan de la qualité de l'air en Île-de-France 2024, résumé (avril 2025) (opened 2026-12-18)"
    publisher: Airparif
    url: https://airparif.fr/sites/default/files/document_publication/Bilan%20QA%20IDF%202024%20-%20résumé%20v1.1.pdf
    tier: T1
  - title: "Surveillance post-incendie de la cathédrale Notre-Dame : pas d'augmentation significative des plombémies (20/07/2021) (opened 2026-12-18)"
    publisher: Santé publique France
    url: https://www.santepubliquefrance.fr/presse/surveillance-post-incendie-de-la-cathedrale-notre-dame-pas-daugmentation-significative-des
    tier: T1
  - title: "Incendie Notre-Dame de Paris (11/12/2026) (opened 2026-12-18)"
    publisher: ARS Île-de-France
    url: https://www.iledefrance.ars.sante.fr/incendie-notre-dame-de-paris
    tier: T1
  - title: "Les plaines d'épandage : contrôle et suivi sanitaire par l'Agence (10/03/2025) (opened 2026-12-18)"
    publisher: ARS Île-de-France
    url: https://www.iledefrance.ars.sante.fr/les-plaines-depandage-controle-et-suivi-sanitaire-par-lagence
    tier: T1
  - title: "Pollution aux PCB : interdiction de la consommation des poissons pêchés (publié 22/07/2013, mis à jour 25/07/2013) (opened 2026-12-18)"
    publisher: Préfecture de Seine-et-Marne
    url: http://www.seine-et-marne.gouv.fr/actions-de-letat/environnement-et-cadre-de-vie/peche/reglementation/pollution-aux-pcb-interdiction-de-la-consommation-des-poissons-peches
    tier: T1
  - title: "Question écrite n° 54004, réponse JO 11/10/2016 (recommandations ANSES poissons d'eau douce) (opened 2026-12-18)"
    publisher: Assemblée nationale
    url: https://questions.assemblee-nationale.fr/dyn/14/questions/QANR5L14QE54004.pdf
    tier: T1
  - title: "Les vagues de chaleur et leurs effets sur la santé (29/07/2026) (opened 2026-12-18)"
    publisher: sante.fr (ministère chargé de la santé)
    url: https://www.sante.fr/les-vagues-de-chaleur-et-leurs-effets-sur-la-sante
    tier: T1
last_reviewed: draft
review_status: draft
edibility_status: n/a
hazard_severity: moderate
confusability_level: none
preparation_required: false
expert_id_required: false
field_id_not_appropriate: false
legal_status: n/a
hazard_type: environmental
---

## Identify

A survivor in Île-de-France is exposed to three kinds of pollution that a wilderness guide ignores: **air pollution
episodes**, **lead and heavy metals in soil and dust**, and **PCB in river fish**. None usually kills in days; all
matter if you stay weeks, grow food in city soil or eat what you catch.

**1. Air pollution.** A study by ORS Île-de-France and Airparif (relayed by Santé publique France) estimated deaths
attributable to fine particles (PM2.5) in the region fell from 10,350 in 2010 to **6,220 in 2019** (−40 %), and that
more than **7,900 deaths a year** could be avoided if PM2.5 and ozone levels were brought below the WHO guideline
values (2019 figures) [4]. Airparif words the
same order of figure as "la pollution de l'air cause chaque année 7 900 décès prématurés dans la région" [5]. (The two
sources frame the 7,900 differently: avoidable vs caused.) In 2024, 800 people were still exposed above the regulatory
limit for nitrogen dioxide, whose levels stay well above that limit on the busiest roads, notably the Boulevard
périphérique; every resident was exposed to ozone and PM2.5
above WHO guideline levels [5]. Peaks (épisodes de pollution) are now rare: 3 information-threshold exceedances in
2024, the lowest on record [5].

Regulatory thresholds (Airparif data) [1]:

| Pollutant | Information-recommendation | Alert |
|-----------|----------------------------|-------|
| NO₂ (hourly) | 200 µg/m³ | 400 µg/m³ (or 200 if triggered the day before and the same day) |
| O₃ ozone (hourly) | 180 µg/m³ | 240 / 300 (3 h in a row) / 360 µg/m³ |
| PM10 (24 h mean) | 50 µg/m³ | 80 µg/m³ |

In Paris the measures during a peak are taken by the **Préfet de police** (for example speed limits lowered by
20 km/h); a peak "ne justifie pas de mesures de confinement" [2]. Heat makes ozone worse (see
[heatwave](heatwave-and-urban-heat-island-idf.md)) [11].

**2. Lead and heavy metals.**
- **Notre-Dame fire (15 April 2019).** Of 1,222 children screened in the 1st, 4th, 5th, 6th and 7th arrondissements
  between 15 April and 31 December 2019, 13 (1.5 %) had blood lead at or above 50 µg/L; the fire "n'est pas associé à
  une augmentation des niveaux de plombémie chez les enfants", and no source directly linked to the fire was found; 10
  of the 13 cases were linked to rolled-lead coverings on balconies or terraces of old Paris buildings [6]. The ARS
  still monitors lead dust around the cathedral, with a benchmark of 5,000 µg/m² that is "ni un seuil sanitaire, ni un
  seuil réglementaire : c'est un repère", and advises wet cleaning and handwashing [7].
- **Old buildings** in Paris are themselves a lead source (lead coverings above) [6]. Treat old paint dust, debris
  and ash from a burned building as lead-bearing (this guide's reading of [6]).
- **Sewage-spreading plains** (plaines d'épandage) in the Yvelines (Achères, Carrières-sous-Poissy, Triel) and the
  Val-d'Oise (Méry-sur-Oise, Pierrelaye), 19 communes in all, received raw then partly treated Paris sewage from
  1890. Lead in surface soil is above Île-de-France reference values and the soils carry diffuse heavy-metal pollution;
  prefectoral orders in the early 2000s **banned some commercial crops** there [8].

**3. PCB in river fish.** PCB accumulate in fatty, bottom-feeding fish. The **Seine-et-Marne** prefecture (2011 order,
page dated 2013) bans eating: **eels caught anywhere in the département**; **all fish** from the Thérouanne, the
Beuvronne, the Voulzie and the downstream Marne; and **"espèces fortement bioaccumulatrices" caught in the Seine and
the Essonne** — until further analyses show the ban is no longer needed [9]. ANSES's national advice (relayed in a 2016
government answer): eat highly bioaccumulating freshwater fish (**eel, barbel, bream, carp, wels catfish**) no more
than **once every two months** for women of child-bearing age, pregnant or breastfeeding women, children under 3, girls
and teenage girls, and **twice a month** for everyone else; eat eel only exceptionally, whatever the river [10]. About
60 départements had bans on selling or eating river fish [10].

## Avoid

**Air (ARS Île-de-France) [3]:**
- Everyone: shorter outings that take less effort; with NO₂ or particles, "réduisez, voire reportez, les activités
  physiques et sportives intenses".
- Vulnerable people (elderly, sick, pregnant women, children under 5): avoid busy roads at rush hour; with ozone,
  avoid going out in the afternoon when the sun is strongest.
- Keep your usual habits of airing and ventilating the home [3]; a peak does not call for sheltering indoors [2].
- Avoid major roads where you can [2].
- Smoke from a large fire is a different hazard: follow the instructions for an industrial accident in
  [technological risks](industrial-and-technological-risks-idf.md).

**Soil and dust:**
- Wash hands before eating; keep nails short; wet-clean floors instead of sweeping [7][8].
- **Wash and peel fruit and vegetables grown in garden soil**; vary where your food comes from; eat food rich in
  iron and calcium [8].
- Do not grow food on sewage-spreading land or on unknown urban soil (this guide's rule, from [8]).

**Fish:**
- In Seine-et-Marne: no eels at all; nothing from the Thérouanne, Beuvronne, Voulzie or lower Marne; no
  bioaccumulating species from the Seine or Essonne [9].
- Elsewhere in the region: **no opened page confirmed whether a ban covers Paris, the inner ring, Essonne, Yvelines
  or Val-d'Oise.** Apply the ANSES limits [10] as a minimum and avoid eel, carp, bream, barbel and catfish from the
  Seine, Marne and Oise. Fishing also needs a carte de pêche (see the game and fishing entries of this pack).

## If Exposed / Bitten / Stung

**This is commonly taught field response, not medical advice.**
- **Breathing or heart trouble ("gêne respiratoire ou cardiaque") during a pollution episode:** stop effort and seek
  advice from a health professional [3].
- **Possible lead exposure of a child** (eating paint flakes, playing in fire debris, living near lead works): ask a
  doctor for a **blood lead test (plombémie)** [8]. The poison centre answers on **01 40 05 48 48** [8].
- **Ate contaminated fish once:** PCB harm is long-term accumulation, not acute poisoning; stop eating it and tell a
  doctor if pregnant (this guide's reading of [10]).

## ⚠ WHEN IT'S AN EMERGENCY

- **Severe breathlessness, chest pain or blue lips** during a pollution episode or near smoke: **call 15** (this
  guide's rule; the ARS page [3] only says to seek a health professional's advice for breathing or heart trouble).
- **A child who swallowed paint flakes, ash or debris and is vomiting, drowsy or convulsing:** 15; for advice,
  centre antipoison 01 40 05 48 48.

## Known gaps

- No current PCB order was confirmed for départements other than Seine-et-Marne, and the 2026 status of the
  Seine-et-Marne order is not confirmed.
- No Ville de Paris or ARS guidance on growing vegetables in shared urban gardens was found; no BASOL/SIS site list
  was opened.
- No tonnage of lead released by the Notre-Dame fire was found on an official page.
- No official measurement of chemical contaminants (PFAS, metals) relevant to drinking untreated Seine water.

## Sources

1. Ville de Paris / data.gouv.fr, regulatory air-pollution thresholds (provider Airparif), updated 11/03/2026, https://www.data.gouv.fr/datasets/648bdebce3b1ee74943a42ee (T1; opened by a research sub-agent 2026-12-18)
2. Ville de Paris, *Mesures prises en cas de pic de pollution*, 07/12/2026, https://www.paris.fr/pages/mesures-prises-en-cas-de-pic-de-pollution-2720 (T1; opened by a research sub-agent)
3. ARS Île-de-France, *Recommandations sanitaires en cas de pollution de l'air*, 21/05/2026, https://www.iledefrance.ars.sante.fr/recommandations-sanitaires-en-cas-de-pollution-de-lair (T1; opened by a research sub-agent)
4. Santé publique France, *Mortalité attribuable à la pollution atmosphérique en Île-de-France*, 11/10/2022 (updated 23/06/2023), https://www.santepubliquefrance.fr/regions-et-territoires/ile-de-france/article/mortalite-attribuable-a-la-pollution-atmospherique-en-ile-de-france-quelle-evolution-depuis-10-ans (T1; opened by a research sub-agent)
5. Airparif, *Bilan de la qualité de l'air en Île-de-France 2024*, résumé, April 2025, https://airparif.fr/sites/default/files/document_publication/Bilan%20QA%20IDF%202024%20-%20résumé%20v1.1.pdf (T1; opened by a research sub-agent)
6. Santé publique France, *Surveillance post-incendie de la cathédrale Notre-Dame*, 20/07/2021, https://www.santepubliquefrance.fr/presse/surveillance-post-incendie-de-la-cathedrale-notre-dame-pas-daugmentation-significative-des (T1; opened)
7. ARS Île-de-France, *Incendie Notre-Dame de Paris*, 11/12/2026, https://www.iledefrance.ars.sante.fr/incendie-notre-dame-de-paris (T1; opened by a research sub-agent)
8. ARS Île-de-France, *Les plaines d'épandage : contrôle et suivi sanitaire par l'Agence*, 10/03/2025, https://www.iledefrance.ars.sante.fr/les-plaines-depandage-controle-et-suivi-sanitaire-par-lagence (T1; opened by a research sub-agent)
9. Préfecture de Seine-et-Marne, *Pollution aux PCB : interdiction de la consommation des poissons pêchés*, 22/07/2013 (updated 25/07/2013), http://www.seine-et-marne.gouv.fr/actions-de-letat/environnement-et-cadre-de-vie/peche/reglementation/pollution-aux-pcb-interdiction-de-la-consommation-des-poissons-peches (T1; opened)
10. Assemblée nationale, question écrite n° 54004, answer JO 11/10/2016, https://questions.assemblee-nationale.fr/dyn/14/questions/QANR5L14QE54004.pdf (T1; opened by a research sub-agent)
11. sante.fr, *Les vagues de chaleur et leurs effets sur la santé*, 29/07/2026, https://www.sante.fr/les-vagues-de-chaleur-et-leurs-effets-sur-la-sante (T1; opened by a research sub-agent)

Related: [hazards index](../_index.md), [France country layer](../../../_france/_index.md),
[water in the city](water-in-the-city-idf.md), [heatwave](heatwave-and-urban-heat-island-idf.md).
