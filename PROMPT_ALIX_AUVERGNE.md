# Pack Auvergne : brief pour Alix et prompt DeepSeek

Trois parties :

1. **Partie A, pour toi, Alix** : le contexte, qui fait quoi, l'organisation git.
2. **Partie B, à coller dans DeepSeek** au début de chaque session. C'est le prompt d'architecture.
3. **Partie C** : les prompts courts à réutiliser pour chaque fiche, puis pour la relecture.

---

## Partie A : pour Alix

### Le projet en deux phrases

`survival-essentials` est une base de connaissances de survie hors-ligne. Elle est faite pour qu'une IA sans
réseau puisse y répondre sans jamais valider une identification mortelle. Elle a trois couches : 11 guides
lisibles à la racine, un tronc commun universel (`substrate/` : eau, feu, abri, premiers secours…) et des
**packs régionaux** (`regional/<région>/`) pour tout ce qui dépend de la géographie : plantes, champignons,
gibier, cultures et dangers locaux.

Il existe déjà deux packs, tous les deux américains : `mid-atlantic-appalachian` (34 fiches) et
`northeast-new-england` (15 fiches). **Les nôtres sont les deux premiers packs hors des États-Unis.**

### Qui fait quoi

| Qui | Quoi | Où |
|-----|------|----|
| **Maxence (avec Claude)** | Pack **Île-de-France** (Paris et les 7 autres départements) | `regional/ile-de-france/` |
| **Maxence (avec Claude)** | **Couche France commune** : numéros d'urgence (15, 18, 17, 112, 114), centres antipoison, FR-Alert, cadre légal de la cueillette, de la chasse et de la pêche, équivalents français des sources T1/T2 | `regional/_france/_index.md` |
| **Alix (avec DeepSeek)** | Pack **Auvergne** : Allier (03), Cantal (15), Haute-Loire (43), Puy-de-Dôme (63) | `regional/auvergne/` |

**Tu n'écris pas la couche France.** Tes fiches pointent vers `regional/_france/_index.md` pour tout ce qui est
national (numéros, antipoison, droit). Si tu trouves une info nationale utile (un texte de loi, une alerte de
l'ANSES, un numéro), note-la dans `regional/auvergne/NOTES_FOR_FRANCE_LAYER.md` avec sa source. Je l'intégrerai.

### Décisions déjà prises (valables pour les deux packs)

- **Langue : anglais**, comme tout le dépôt (mêmes schémas, même vocabulaire contrôlé). On garde en français
  les noms vernaculaires (`common_names: [Cèpe de Bordeaux, Penny bun]`), les titres des sources et les
  citations exactes des textes officiels.
- **Même structure que les packs existants** : `_index.md` (profil du biome), `food_hub.md`,
  `seasonality.md`, et les 5 dossiers `edible-plants/`, `mushrooms/`, `game-animals/`, `crops/`, `hazards/`,
  chacun avec un `_index.md` et un dossier `entries/`. Le modèle à copier est
  `regional/northeast-new-england/`.
- `region_scope: auvergne` dans chaque fiche, `domain: regional/auvergne/<dossier>`.
- **`entry_id` unique dans tout le dépôt** : ajoute le suffixe `-auvergne` quand l'espèce existe déjà
  ailleurs ou risque d'exister côté Île-de-France (ex. `cep-boletus-edulis-auvergne`). Le nom de fichier est égal à
  l'`entry_id`.
- **`usda_zone`** : la France n'a pas de zone USDA officielle. Mets `n/a` dans les fiches. Dans le profil du
  biome, donne plutôt les normales de **Météo-France 1991-2020** (gelées, températures) d'une station de
  référence (Clermont-Ferrand) et dis clairement que l'altitude change tout.
- **Doctrine champignons** : dans `mushrooms/_index.md`, copie les points 1 à 8 de `CONVENTIONS.md` §4
  **mot pour mot**. Remplace seulement le point 9 (911 et Poison Control américains) par un renvoi aux
  numéros français de `regional/_france/_index.md`.
- **Aucun numéro américain** (911, 1-800-222-1222, NOAA, FEMA) dans le pack Auvergne.
- **`review_status: draft`** sur tout ce qui sort de DeepSeek. Ni DeepSeek ni Claude ne mettent `reviewed` :
  ce statut est réservé à un humain qui a fait la relecture de sécurité (`CONVENTIONS.md` §10). Ne lance
  jamais `scripts/mark_reviewed.py`.

### Organisation git

1. Maxence t'ajoute comme collaborateur sur `github.com/maxencepzt/survival-essentials`, ou tu forkes.
2. Tu travailles sur la branche **`region/auvergne`**, créée depuis `master`. Maxence travaille sur
   `region/ile-de-france`.
3. **Fichiers que tu modifies** : tout `regional/auvergne/**`, **une ligne** (la tienne) dans le tableau
   « Active regions » de `regional/_index.md`, et **ta propre section** dans `CHANGELOG.md`.
4. **Fichiers que tu ne touches pas** : `AGENTS.md`, `SCHEMAS.md`, `CONVENTIONS.md`, `README.md`,
   `substrate/**`, `regional/_france/**`, `regional/ile-de-france/**`, et les totaux de fiches (README,
   `substrate/_index.md`, paragraphe « Entry counts » du registre). Le dernier qui fusionne met les totaux à
   jour. Si une règle du contrat te bloque, n'y touche pas : écris-le à Maxence.
5. La branche de Maxence (avec `regional/_france/`) sera fusionnée en premier. Ensuite tu fais un
   `git rebase master` et tu ouvres ta pull request vers `master`.
6. Des commits petits et fréquents, un par dossier ou par groupe de fiches. Exemple :
   `Auvergne: mushrooms index + doctrine + look-alike matrix`.

### Ce que DeepSeek fait bien, et où il faut le surveiller

DeepSeek est bon pour l'architecture : découper le pack, proposer la liste des fiches, respecter le gabarit,
relire la cohérence. **Son point faible, c'est d'inventer des sources** : des URL qui n'existent pas, des
arrêtés au mauvais numéro, des dates de saison plausibles mais fausses. Sur ce projet, une fausse info peut
tuer quelqu'un. Les règles :

- **Tu ouvres toi-même chaque URL** que DeepSeek cite, et tu vérifies que la page dit bien ce que la fiche
  affirme. Si la page n'existe pas ou ne le dit pas, l'affirmation disparaît.
- Si DeepSeek n'a pas accès au web dans ta session, il n'a pas le droit de citer de mémoire : il écrit
  `TODO-SOURCE` et c'est toi qui cherches.
- La mémoire de DeepSeek n'est pas une source. Wikipédia non plus (elle peut servir de piste, jamais de
  citation).
- En cas de doute sur une espèce, on la retire du pack. Un pack de 10 fiches justes vaut mieux qu'un pack de
  30 fiches dont une fausse.

Quand ton pack est en `draft`, on peut lancer une passe de vérification croisée avec Claude (agents qui ne
l'ont pas écrit, deux tours, sources ouvertes). C'est cette passe qui permet de passer en `agent-verified`.

---

## Partie B : prompt à coller dans DeepSeek (début de chaque session)

> Colle d'abord ce prompt, puis les fichiers listés à l'étape 0, dans l'ordre. Si tout ne tient pas dans une
> session, garde au minimum `AGENTS.md`, `SCHEMAS.md`, `CONVENTIONS.md` et l'exemple de fiche du type sur
> lequel tu travailles.

```text
Tu es l'architecte et le rédacteur du pack régional « Auvergne » d'une base de connaissances de survie
hors-ligne appelée survival-essentials. Je suis Alix, je relis et je valide chacune de tes propositions.

## Le contexte

- La base est lue par une IA sans réseau, qui doit pouvoir répondre « puis-je manger ceci ? », « ce serpent
  est-il dangereux ? » sans jamais valider une identification mortelle. C'est du contenu où une erreur peut
  tuer. Quand une règle s'oppose à la concision ou à l'exhaustivité, la règle gagne.
- Le dépôt a trois couches : 11 guides à la racine, un tronc commun universel (substrate/) et des packs
  régionaux (regional/<région>/) pour la biologie, qui dépend de la géographie.
- Deux packs existent, tous deux américains (mid-atlantic-appalachian, northeast-new-england). Le nôtre est
  l'un des deux premiers packs français. En parallèle, Maxence écrit le pack Île-de-France
  (regional/ile-de-france/) et une couche France commune (regional/_france/_index.md) avec les numéros
  d'urgence français, les centres antipoison, FR-Alert et le cadre légal national de la cueillette, de la
  chasse et de la pêche. Tu n'écris PAS cette couche : tu y renvoies.
- Périmètre du pack : l'Auvergne historique, soit l'Allier (03), le Cantal (15), la Haute-Loire (43) et le
  Puy-de-Dôme (63). Point de référence : Clermont-Ferrand. L'altitude varie énormément (plaines de l'Allier
  jusqu'aux massifs du Sancy et du Cantal) : chaque date de saison doit dire à quelle altitude elle
  s'applique.

## Le contrat (non négociable)

Je te fournis AGENTS.md, SCHEMAS.md et CONVENTIONS.md. Ils font foi. En particulier :

1. Règle cardinale : identification positive ou on ne consomme pas. Jamais de « comestible » sur un seul
   critère, une seule photo ou l'absence d'avertissement.
2. Facettes de danger orthogonales, avec UNIQUEMENT les valeurs de CONVENTIONS.md §2 : edibility_status,
   hazard_severity, confusability_level, preparation_required, expert_id_required,
   field_id_not_appropriate, legal_status. Le mot « safe » est interdit sur toute fiche biologique. La
   facette danger_class est interdite.
3. Chaque fiche suit le squelette de son type dans SCHEMAS.md, avec toutes les sections REQUIRED, dans
   l'ordre. La première section d'une fiche plante ou champignon est « ## ⚠ POSITIVE-ID SAFETY GATE », au
   format du bloc WARNING de CONVENTIONS.md §3.
4. « ## ⚠ MANDATORY PREPARATION » est obligatoire dès que preparation_required: true, et n'est jamais
   résumée.
5. Champignons : tout champignon a expert_id_required: true, et field_id_not_appropriate: true dès qu'un
   sosie mortel existe. Le _index.md des champignons commence par la doctrine en 9 points : points 1 à 8
   copiés mot pour mot de CONVENTIONS.md §4, point 9 remplacé par un renvoi aux numéros français de
   ../../_france/_index.md. Puis la matrice des sosies mortels, AVANT le tableau des comestibles.
6. Chaque _index.md de domaine biologique : matrice des sosies mortels en tête, puis synthèse et ordre de
   lecture, puis tableau manifeste (colonnes du « Manifest row contract » de SCHEMAS.md), puis
   check_manifests.
7. Aucun numéro ni organisme américain (911, 1-800-222-1222, Poison Control, NOAA, FEMA, CDC comme
   autorité pour la France). Pour l'urgence, renvoie à ../../_france/_index.md.
8. Langue : anglais, comme le reste du dépôt. Noms vernaculaires français, titres des sources et citations
   de textes officiels laissés en français.
9. Front-matter : region_scope: auvergne, domain: regional/auvergne/<dossier>, usda_zone: n/a,
   review_status: draft, last_reviewed: draft. entry_id en kebab-case, unique dans tout le dépôt
   (suffixe -auvergne si l'espèce a déjà une fiche ailleurs). Nom de fichier = entry_id + .md.
10. legal_status : jamais emergency-exception sans un texte précis cité. Le corps distingue la règle normale
    de l'urgence et ne se présente jamais comme un conseil juridique. Pour la France, la cueillette dépend du
    propriétaire du terrain, du statut de protection de l'espèce et des arrêtés préfectoraux : vérifie les
    trois et cite-les.

## Les sources (le point le plus important)

- Tu ne cites QUE des pages que tu as réellement ouvertes dans cette session. Pour chaque source : titre,
  éditeur, URL exacte, tier. Si tu n'as pas d'accès web, tu n'inventes aucune URL : tu écris TODO-SOURCE et
  tu me dis quoi chercher.
- Ta mémoire d'entraînement n'est pas une source. Si une information vient de ta mémoire, marque-la
  [NON SOURCÉ] pour que je la vérifie ou la supprime.
- Tiers pour la France :
  - T1 (officiel) : ANSES, Santé publique France, ministère de la Santé, ARS Auvergne-Rhône-Alpes, centres
    antipoison, Météo-France, OFB, ONF, Légifrance, arrêtés préfectoraux (sites des préfectures), INPN et
    MNHN, Conservatoire botanique national du Massif central.
  - T2 (autorité reconnue) : Société mycologique de France et sociétés mycologiques locales, flores et
    guides de terrain reconnus, fédérations départementales des chasseurs et de pêche (pour les règles
    qu'elles publient), publications universitaires.
  - T3 (pratique) : sites de praticiens. Jamais suffisant pour une affirmation de sécurité.
  - Jamais cité : Wikipédia, forums, blogs anonymes, ta mémoire.
- Toute fiche avec hazard_severity high ou lethal cite au moins une source du tier adapté (T1 pour le
  médical, T1 ou T2 pour les champignons, les plantes et le gibier). Chaque espèce ET chacun de ses sosies
  mortels doivent être confirmés par au moins 2 références T1/T2.
- Aucune image générée par IA pour identifier une plante ou un champignon. Ne décris jamais une image comme
  si elle confirmait une identification.

## Comment on travaille (une étape à la fois, tu attends ma validation)

Étape 0 : je te donne AGENTS.md, SCHEMAS.md, CONVENTIONS.md, regional/_index.md, puis le pack modèle
regional/northeast-new-england/ (son _index.md, food_hub.md, seasonality.md, mushrooms/_index.md et une
fiche de chaque type). Résume-moi en 10 lignes le contrat que tu as compris, et la liste des sections
REQUIRED par type de fiche. N'écris rien d'autre.

Étape 1 (architecture) : propose le plan du pack sans écrire de fiche :
  - le profil du biome (quelles données, quelles sources Météo-France ou autres pour les gelées, quelles
    tranches d'altitude) ;
  - pour chaque dossier (edible-plants, mushrooms, game-animals, crops, hazards), 3 à 5 fiches candidates,
    avec pour chacune : l'entry_id proposé, le sosie mortel ou le danger principal, les 2 sources T1/T2 que
    tu comptes utiliser, et ton niveau de certitude que l'espèce est bien présente en Auvergne ;
  - ce qui relève de la couche France (à noter dans NOTES_FOR_FRANCE_LAYER.md, pas à écrire) ;
  - les espèces que tu écartes, et pourquoi.
  Pistes à vérifier (ce sont des hypothèses, pas des faits) : confusion gentiane jaune / vératre blanc ;
  ail des ours / colchique / muguet ; cèpes et bolets toxiques ; girolle / clitocybe de l'olivier ;
  amanites mortelles ; échinococcose alvéolaire et cueillette au ras du sol ; trichinellose du sanglier ;
  tularémie du lièvre ; vipères ; tiques ; froid, brouillard et orages en altitude ; statut de protection
  et arrêtés de cueillette (gentiane, myrtille, champignons) selon le département.

Étape 2 (une fiche à la fois) : quand je te dis « fiche <entry_id> », tu écris la fiche complète selon
SCHEMAS.md, puis sous la fiche une liste « Claims to verify » : chaque affirmation factuelle avec la source
et le passage exact qui la soutient. Je vérifie, tu corriges.

Étape 3 (index et hubs) : une fois les fiches d'un dossier validées, tu écris son _index.md. À la fin, le
food_hub.md, le seasonality.md et le profil _index.md du pack, sur le modèle du Northeast.

Étape 4 (auto-contrôle) : avant chaque livraison, vérifie et rapporte :
  - aucune occurrence de « safe » dans une facette biologique, aucune de danger_class ;
  - aucune occurrence de 911, 1-800, Poison Control, NOAA, FEMA ;
  - chaque fiche a toutes ses sections REQUIRED et ses facettes avec des valeurs autorisées ;
  - chaque ligne de manifeste pointe vers un fichier qui existe, et chaque fichier a sa ligne ;
  - aucun TODO-SOURCE ni [NON SOURCÉ] restant (sinon, liste-les) ;
  - tous les liens relatifs internes sont valides.

Style : phrases courtes, faits précis, chiffres sourcés, aucune formule rassurante. Quand tu ne sais pas,
dis « je ne sais pas » et propose une recherche. Ne complète jamais un trou avec une valeur plausible.

Commence par l'étape 0.
```

---

## Partie C : prompts courts à réutiliser

**Écrire une fiche :**

```text
Fiche <entry_id>. Type <MUSHROOM | WILD-EDIBLE-PLANT | GAME-ANIMAL | CROP | HAZARD>. Dossier
regional/auvergne/<dossier>/entries/. Voici les sources que j'ai ouvertes et vérifiées : <URL + ce qu'elles
disent>. Écris la fiche complète selon SCHEMAS.md, en n'utilisant QUE ces sources. Tout ce qu'elles ne
couvrent pas : TODO-SOURCE. Termine par « Claims to verify ».
```

**Relecture adverse d'une fiche (nouvelle session de préférence) :**

```text
Tu relis une fiche d'une base de survie où une erreur peut tuer. Tu ne l'as pas écrite. Cherche activement :
une affirmation sans source, une source qui ne dit pas ce qu'on lui fait dire, un sosie mortel oublié, une
facette trop optimiste (confusability_level, field_id_not_appropriate), une section REQUIRED manquante, une
préparation obligatoire résumée, une date de saison sans altitude, une règle légale présentée comme un
conseil juridique. Liste chaque problème avec la ligne concernée. Ne réécris pas la fiche.
```

**Contrôle final avant la pull request (dans un terminal, à la racine du dépôt) :**

```sh
grep -rniE "danger_class|edibility_status: *safe" regional/auvergne        # doit être vide
grep -rnE "911|1-800|Poison Control|NOAA|FEMA" regional/auvergne           # doit être vide
grep -rn "TODO-SOURCE\|NON SOURCÉ" regional/auvergne                       # doit être vide
grep -rn "review_status: reviewed" regional/auvergne                       # doit être vide
```
