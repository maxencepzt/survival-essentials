---
entry_id: power-transport-and-communication-outages-idf
title: Power, Transport and Phone-Network Outages in Île-de-France
type: HAZARD
domain: regional/ile-de-france/hazards
region_scope: ile-de-france
usda_zone: n/a
confidence: low
source_tier: T1
sources:
  - title: "Question écrite n° 4183 (délestage), réponse JO 18/04/2023 (opened 2026-12-18)"
    publisher: Assemblée nationale
    url: https://www.assemblee-nationale.fr/dyn/16/questions/QANR5L16QE4183
    tier: T1
  - title: "FAQ délestage (undated) (opened 2026-12-18)"
    publisher: Enedis
    url: https://www.enedis.fr/faq/delestage
    tier: T2
  - title: "Réagir en cas de coupure de courant (undated) (opened 2026-12-18)"
    publisher: Enedis
    url: https://www.enedis.fr/reagir-coupure-de-courant
    tier: T2
  - title: "Ecowatt, un service de RTE (undated) (opened 2026-12-18)"
    publisher: RTE
    url: https://www.monecowatt.fr/
    tier: T2
  - title: "Question écrite n° 4356 (réseaux mobiles et coupures), réponse JO 21/02/2023 (opened 2026-12-18)"
    publisher: Assemblée nationale
    url: https://www.assemblee-nationale.fr/dyn/16/questions/QANR5L16QE4356
    tier: T1
  - title: "Enquête technique suite au grave incident du 20 septembre 2003 en gare de Villeneuve-Triage, rapport n° 2003-0231-01 (novembre 2003) (opened 2026-12-18)"
    publisher: Conseil général des Ponts et Chaussées
    url: https://igedd.documentation.developpement-durable.gouv.fr/documents/Affaires-0004087/2003-0231-01.pdf
    tier: T1
  - title: "Dossier départemental des risques majeurs du Val-de-Marne, mai 2023 (copy hosted by the commune of Alfortville) (opened 2026-12-18)"
    publisher: Préfecture du Val-de-Marne
    url: https://www.alfortville.fr/IMG/pdf/dossier_departemental_des_risques_majeurs_2023.pdf
    tier: T1
  - title: "Fiche thématique Risques naturels et technologiques (données au 1er janvier 2020) (opened 2026-12-18)"
    publisher: Grand Paris Sud
    url: https://www.grandparissud.fr/app/uploads/2022/09/13._FICHE_RISQUES.pdf
    tier: T2
  - title: "Crue du 27 mai au 10 juin 2016 en Île-de-France : le point un an après (opened 2026-12-18)"
    publisher: DRIEE Île-de-France / Préfet de la région Île-de-France
    url: https://www.drieat.ile-de-france.developpement-durable.gouv.fr/IMG/pdf/crue_mai-juin_2016_1an_apres.pdf
    tier: T1
last_reviewed: draft
review_status: draft
edibility_status: n/a
hazard_severity: high
confusability_level: none
preparation_required: false
expert_id_required: false
field_id_not_appropriate: false
legal_status: n/a
hazard_type: environmental
---

## Identify

A city of millions runs on electricity: lifts, water pressure in tall buildings, metro and RER, traffic lights, phone
antennas, payment terminals, fridges, medical devices. **Few official Île-de-France-specific pages describe what to do
when these fail; this entry gives what was confirmed and names the gaps.** For the general method (bug-in, food,
water, light, warmth), use [power outage bug-in](../../../../substrate/09_urban_survival/entries/power-outage-bug-in.md)
and [food safety during outages](../../../../substrate/09_urban_survival/entries/food-safety-during-outages.md), reading
15/18/112 wherever they say 911.

**Electricity.** "L'Île-de-France importe 90 % de l'électricité qu'elle consomme", carried on 400 kV and 225 kV lines
(a local authority's planning sheet, citing the regional master plan) [8]. Real and planned outages:
- **Floods:** 20,000 households lost power in the May–June 2016 flood, all reconnected within 7 days [9]; a 1910-type
  flood could cut power to 1.5 million households [7] (see [river flooding](seine-and-marne-river-flooding-idf.md)).
- **Rotating cuts (délestage)** if the national grid is short in winter: local, targeted, temporary cuts of **2 hours
  at most** for some users [1]. If more is needed, zones rotate; on a critical day a zone is not cut twice, and homes cut
  in the morning are not cut again in the evening, barring force majeure [2]. RTE chooses the regions by technical need, not by city
  size, and the plan is national [2]. **Priority sites, whose list is drawn up by the préfectures, are excluded** from
  these cuts [2] (which sites are priority was not checked here). Winter 2022–23
  passed without such cuts [1].
- **Ecowatt** (RTE) signals grid stress: orange, "Le système électrique est tendu"; red, "Des coupures sont inévitables
  si nous ne baissons pas notre consommation" [4].
- **People on life-sustaining equipment** (patients à haut risque vital, for example on a ventilator more than 20 hours
  a day, or children fed intravenously) are **still cut** during délestage but get advance warning, **only if registered
  beforehand with their ARS** [2].

**Phones.** A deputy relayed Orange's statement that its antennas can run **up to 20 minutes** after a power cut, and
that 80–85 % restart automatically when power returns [5] (the operator's figure as quoted by the deputy, not an
official measurement). The government answer: emergency-call continuity relies on **112, shared between all
operators**; operators added extra batteries to more than 1,000 network nodes and core sites [5]. No official battery
life for antennas was found: in a long cut, do not count on the mobile network.

**Trains stopped between stations.** In the Villeneuve-Triage incident of 20 September 2003 (SNCF suburban line, Val-de-
Marne), "peut-être 150" passengers got out onto the tracks and some were caught between their stopped train and a
passing train still at high speed [6]. The inquiry noted that stops between stations of uncontrolled length are
frequent and that impatient passengers know the alarm handle releases the door locks [6]. **Getting down onto live
tracks is the danger, not the wait.** No RATP (metro) instruction for a stop in a tunnel could be opened.

**Lifts.** Official instructions say not to use lifts or automatic doors during a flood [7]. No official page on being
stuck in a lift during a power cut was found.

## Avoid

- **Before:** keep the 72-hour kit, cash, a battery radio and a charged power bank (France layer §5). If someone at home
  depends on powered medical equipment, **register with the ARS** for advance warning of cuts [2], and plan backup
  power and a place to go.
- **Watch Ecowatt** in winter and cut use when it is orange or red [4].
- **During a cut** (Enedis) [3]: "n'ouvrez pas la porte de votre réfrigérateur ou de votre congélateur, à moins que cela
  ne soit absolument nécessaire"; "ne jamais utiliser d'appareils fonctionnant au charbon de bois ou au gaz dans votre
  logement"; "ne jamais laisser de bougies allumées sans surveillance" and put them out before sleeping. Do not touch a
  fallen cable, a broken box, a meter without cover, or anything smelling burnt [3]. Enedis emergency repairs:
  **09 72 67 50 + your département number** (for example 75 for Paris, 91 for Essonne), 24/7 [3].
- **Never run a generator in an enclosed space** (ARS Île-de-France, cited in
  [cold spells and carbon monoxide](cold-spells-and-carbon-monoxide-idf.md)).
- **Phones:** use the mobile for emergencies only, keep calls short, prefer SMS to keep lines free (the DDRM asks people
  not to clog networks [7]; in a storm it advises the mobile over the landline in an emergency [7]).
- **On a stopped train or metro:** stay inside unless staff or rescuers tell you to get out; **do not pull the alarm to
  open the doors and walk on the tracks** (this guide's rule, from the 2003 inquiry [6]).

## If Exposed / Bitten / Stung

**This is commonly taught field response, not medical advice.**
- **Power-dependent medical device failing** (oxygen concentrator, ventilator, home dialysis, insulin that must stay
  cold): act early; see [chronic med continuity](../../../../substrate/06_first_aid/entries/chronic-med-continuity.md);
  call 15 before the reserve runs out, not after.
- **Heat or cold at home with no power:** see [heatwave](heatwave-and-urban-heat-island-idf.md) and
  [cold spells](cold-spells-and-carbon-monoxide-idf.md).
- **Stuck in a lift:** press the alarm button and wait; do not try to climb out (this guide's rule; no official source
  was found).
- **Someone on the tracks or hit by a train:** do not go onto the tracks yourself; alert staff and call 112.

## ⚠ WHEN IT'S AN EMERGENCY

- **A person on a ventilator, oxygen or other life-sustaining device whose power is failing: call 15 now.**
- **Fire, smoke, or a smell of burning from electrical equipment:** leave, call 18 (France layer §1); for a burnt smell
  at the meter or a fallen cable, Enedis emergency repairs [3].
- **No phone signal and a life-threatening emergency:** try **112** from any network; go to a fire station, police
  station, pharmacy or hospital in person (this guide's rule). The France layer §1: emergency calls work with a SIM
  even without credit; whether a phone with no SIM can reach 112 is not confirmed.

## Known gaps

- RATP / Île-de-France Mobilités official instructions for a metro or RER stopped in a tunnel, evacuation procedure,
  traction current (ratp.fr refused automated access).
- Any major Paris-wide blackout documented by RTE or Enedis.
- Official antenna battery life (ARCEP).
- Préfecture de police advice on crowd surges.
- Official advice for being stuck in a lift during a power cut.

## Sources

1. Assemblée nationale, question écrite n° 4183, ministry answer JO 18/04/2023, https://www.assemblee-nationale.fr/dyn/16/questions/QANR5L16QE4183 (T1; opened by a research sub-agent 2026-12-18)
2. Enedis, FAQ délestage, https://www.enedis.fr/faq/delestage (T2, network operator; opened by a research sub-agent)
3. Enedis, *Réagir en cas de coupure de courant*, https://www.enedis.fr/reagir-coupure-de-courant (T2; opened)
4. RTE, Ecowatt, https://www.monecowatt.fr/ (T2; opened by a research sub-agent)
5. Assemblée nationale, question écrite n° 4356, question 20/12/2022, answer JO 21/02/2023, https://www.assemblee-nationale.fr/dyn/16/questions/QANR5L16QE4356 (T1; opened)
6. Conseil général des Ponts et Chaussées, *Enquête technique suite au grave incident du 20 septembre 2003 en gare de Villeneuve-Triage*, report n° 2003-0231-01, November 2003, https://igedd.documentation.developpement-durable.gouv.fr/documents/Affaires-0004087/2003-0231-01.pdf (T1; opened by a research sub-agent)
7. Préfecture du Val-de-Marne, *Dossier départemental des risques majeurs*, May 2023, https://www.alfortville.fr/IMG/pdf/dossier_departemental_des_risques_majeurs_2023.pdf (T1; opened and text extracted)
8. Grand Paris Sud, *Fiche thématique Risques naturels et technologiques*, https://www.grandparissud.fr/app/uploads/2022/09/13._FICHE_RISQUES.pdf (T2; opened by a research sub-agent)
9. DRIEE Île-de-France / Préfet de région, *Crue du 27 mai au 10 juin 2016 : le point un an après*, https://www.drieat.ile-de-france.developpement-durable.gouv.fr/IMG/pdf/crue_mai-juin_2016_1an_apres.pdf (T1; opened)

Related: [hazards index](../_index.md), [France country layer](../../../_france/_index.md),
[power outage bug-in](../../../../substrate/09_urban_survival/entries/power-outage-bug-in.md),
[civil disruption safety](../../../../substrate/09_urban_survival/entries/civil-disruption-safety.md).
