# Documentation du projet — Application de calcul de ventilation

Ce document retrace l'intégralité du processus de création de l'application,
explique les choix techniques retenus et les raisons de chaque décision, afin
qu'une future IA ou un humain puisse reprendre le projet en comprenant la
logique interne et l'historique des évolutions.

---

## 1. Contexte et besoin

L'utilisateur souhaite une application Windows de calcul automatique des
diamètres de ventilation, avec deux volets :

- **Volet 1 — Tableur** : calcul de diamètres commerciaux et pertes de charge
  à partir de débits et vitesses max.
- **Volet 2 — Dessin de réseau** : schéma graphique d'un réseau de ventilation
  (caissons, bouches, jonctions, gaines) avec calcul automatique des débits,
  diamètres, pertes de charge, vérifications de cohérence et exports
  (PDF, DXF, CSV, JSON).

**Contrainte forte** : l'application doit fonctionner sur un PC professionnel
verrouillé, **sans installation possible**. Elle doit tenir sur clé USB et
s'ouvrir par un simple double-clic.

---

## 2. Choix technologique principal

### Décision retenue : fichier HTML unique autonome (vanilla JS)

L'application est un **fichier `ventilation.html` unique** contenant HTML,
CSS et JavaScript, sans aucune dépendance externe ni build.

**Pourquoi ce choix plutôt qu'Electron (suggéré dans le cahier des charges) :**

| Critère | Electron | HTML unique (retenu) |
|---|---|---|
| Installation | Nécessite un .exe ou un dossier | Aucune, double-clic |
| Taille | ~80-150 Mo | ~50 Ko |
| Dépendances | npm, node_modules | Aucune |
| Portabilité clé USB | Possible mais lourd | Idéal |
| PC verrouillé | Peut être bloqué par politique | S'ouvre dans tout navigateur |
| Mises à jour | Rebuild complet | Édition du fichier |

Le cahier des charges proposait Electron avec Handsontable, Fabric.js, jsPDF,
dxf-writer. Ces bibliothèques auraient nécessité un build npm et un exécutable
lourd — en contradiction avec la contrainte « sans installation ». Le fichier
HTML unique respecte strictement cette contrainte tout en couvrant toutes les
fonctionnalités demandées.

**Compromis assumés :**
- L'export PDF passe par la fenêtre d'impression du navigateur (Ctrl+P →
  « Enregistrer en PDF ») plutôt que par jsPDF. C'est la méthode la plus fiable
  sans dépendance, et le rendu est de qualité professionnelle.
- Le tableur est un `<table>` HTML natif plutôt que Handsontable. Suffisant
  pour le besoin, zéro dépendance.
- Le dessin utilise le SVG natif du navigateur plutôt que Fabric.js. Plus
  léger, parfaitement adapté à un schéma de réseau.

### Fichier de configuration

`diametres_nf.json` contient les données de référence (NF DTU 65.14) :
diamètres commerciaux, vitesses max, λ, ρ, coefficients K et la table
`nr_vitesse_max` (NR → vitesse max en gaine). Importable dans
l'application via le bouton « Importer config ». La configuration est aussi
persistée dans le `localStorage` du navigateur.

---

## 3. Spécifications techniques implémentées

### 3.1 Formules de calcul (NF DTU 65.14)

Toutes les formules du cahier des charges sont implémentées telles quelles :

1. **Débit en m³/s** : `Q = débit_m3h / 3600`
2. **Diamètre théorique** : `D = √(4·Q / (π·Vmax))` (en m, puis ×1000 pour mm)
3. **Diamètre commercial** : premier diamètre de la liste NF ≥ D théorique
4. **Vitesse réelle** : `V = 4·Q / (π·D²)`
5. **Pertes de charge linéaires** : `ΔP/L = λ·(1/D)·(ρ·V²)/2` (Pa/m)
6. **Pertes de singularité** : `ΔP_sing = K·(ρ·V²)/2` (Pa)

Paramètres par défaut :
- λ = 0,02 (acier galvanisé)
- ρ = 1,2 kg/m³ (air à 20°C)
- K coude 90° = 0,25, K T = 0,5, K Y = 0,3
- Vitesses max : habitation 4 m/s, combles 6 m/s
- Diamètres commerciaux : 80, 100, 125, 160, 200, 250, 315, 400, 500, 630, 800, 1000 mm
- **Correspondance NR → vitesse max admissible en gaine** (ordres de grandeur usuels,
  paramétrables) : NR 15→2,5 ; 20→3 ; 25→4 ; 30→5 ; 35→6 ; 40→8 ; 45→10 m/s.
  Le diamètre des gaines du volet dessin se calcule avec la vitesse correspondant
  au **NR choisi** (voir version 9).

### 3.2 Conduites rectangulaires (ajouté version 6)

Le tableur gère deux formes de conduites, sélectionnables par ligne via un
menu déroulant **Forme** (Auto / Rond / Rectangle) :

**Formules rectangulaires** :
- Section : `S = A × B` (A, B en m)
- Vitesse réelle : `V = Q / S` (Q en m³/s)
- Diamètre hydraulique : `Dh = 2AB / (A + B)` (en m)
- Pertes de charge linéaires : `ΔP/L = λ × (1/Dh) × (ρ × V²)/2`

Le diamètre hydraulique Dh remplace le diamètre D dans la formule des pertes
de charge. Pour une section carrée (A = B), Dh = A.

**Logique de sélection Auto** :
- Si le diamètre théorique rond `Dth = √(4Q/(π·Vmax))` est ≤ au plus grand
  diamètre commercial rond (1000 mm par défaut) → **rond**.
- Sinon → **rectangle** (bascule automatique quand le débit est trop grand
  pour le plus grand Ø rond disponible à la vitesse max).

**Suggestion rectangulaire automatique** : section carrée
`A = B = √(Q/Vmax)`, arrondie au 10 mm supérieur, pour rester juste sous Vmax.
L'utilisateur peut ensuite ajuster A et B à la main ; la vitesse réelle et
les pertes se recalculent en direct (sans perte de focus).

**Marquage visuel** : la vitesse réelle s'affiche en rouge si elle dépasse Vmax.

### 3.3 Note importante sur l'exemple du cahier des charges

Le cahier des charges donne cet exemple :

> | Débit | Vmax | Diamètre | Vitesse réelle | Pertes |
> | 500   | 4    | 200      | 3,54           | 0,82   |

**Cet exemple est incohérent avec les formules énoncées dans le même cahier.**
À 500 m³/h et 4 m/s, le diamètre théorique est 210 mm, donc le premier
diamètre commercial ≥ est **250 mm** (pas 200). Avec 200 mm, la vitesse
réelle serait 4,42 m/s — au-dessus de la vitesse max de 4 m/s.

L'application applique fidèlement les **formules** (donc 250 mm), pas
l'exemple chiffré approximatif. Ce point a été explicité à l'utilisateur.

---

## 4. Architecture du code

Le fichier `ventilation.html` est structuré en sections claires :

```
ventilation.html
├── <style>        CSS (variables, layout, tableur, dessin, config)
├── <header>       Onglets + boutons sauvegarde/import projet
├── <details>      Configuration (NF DTU 65.14, modifiable)
├── <main>
│   ├── volet-tableur   Grille Excel-like + toolbar
│   └── volet-dessin    SVG + panneau propriétés + barre de statut
└── <script>       Toute la logique
    ├── CONFIG          Chargement/sauvegarde config (localStorage)
    ├── CALCULS          Formules (diamètre, vitesse, pertes)
    ├── TABLEUR          Rendu, ajout/suppression, CSV, PDF
    ├── RESEAU           Graphe, BFS, foisonnement, cohérence
    ├── RENDU SVG        Tronçons, éléments, flèches sens d'air
    ├── PROPRIETES       Panneau d'édition, renommage
    ├── EXPORTS          PDF (impression), DXF (ASCII), CSV, JSON
    └── INIT             Réseau d'exemple au démarrage
```

### 4.1 Modèle de données

```javascript
CFG = {
  norme, vitesse_max_defaut:{habitation, combles},
  diametres_commerciaux:[...],
  coefficient_frottement, masse_volumique_air,
  k:{coude, tee, y},
  nr_vitesse_max:{15:2.5, 20:3, ...}   // NR -> vitesse max gaine (m/s)
}

VDIM_SRC = "habitation" | "combles" | "nrXX"  // profil de dimensionnement choisi
VDIM     = vitesse max courante (m/s) utilisée pour calculer les Ø des tronçons

TABLEUR = [{id, debit, vitesse_max, forme:"auto"|"rond"|"rect", diametre, coteA, coteB, dia_manuel, rect_manuel, vitesse_reelle, pertes_charge_lineaire}]

RESEAU = {
  elements:   [{id, type:"caisson"|"bouche", x, y, debit, diametre}],
  troncons:  [{id, de, a, debit, diametre, longueur, vitesse, pertes_charge, singularites:[{type,k}],
               debit_manuel, diametre_manuel, longueur_manuel,   // true = valeur saisie conservée par le recalcul
               sing_list:[{type,k,auto}], dp_lin, dp_sing, _auto:[{type,k,auto:true}]}]  // _auto = singularités détectées sur le tracé
  jonctions: [{id, type:"jonction", x, y, subtype:"T"|"Y"}]
}
```

Le format JSON de sauvegarde suit la structure demandée dans le cahier des
charges (sections `metadata`, `tableur`, `reseau`).

---

## 5. Calcul du réseau (logique clé)

### 5.1 Orientation du réseau par BFS

Le réseau est un graphe non orienté. Pour calculer les débits, il faut
l'orienter depuis le caisson (source) vers les bouches (puits).

1. **BFS depuis le(s) caisson(s)** : construit un arbre couvrant. Chaque nœud
   (sauf le caisson) reçoit un `parent` = le tronçon par lequel il a été
   atteint.
2. **Orientation des tronçons** : pour chaque tronçon, `_up` = côté caisson,
   `_down` = côté bouches. Un tronçon est `_intree=true` s'il appartient à
   l'arbre BFS.
3. **Détection de boucle** : un tronçon `_intree=false` crée un chemin
   redondant (cycle). Il est signalé comme incohérent et son débit est nul.

### 5.2 Foisonnement (somme des bouches en aval)

Pour chaque tronçon, le débit = somme des débits des bouches situées en aval
(côté `_down`), calculée par DFS récursive dans l'arbre uniquement.

```javascript
function sumBouches(nodeId, fromTroncon){
  // somme les bouches du sous-arbre descendant de nodeId
  // ne suit que les tronçons _intree (évite le double-comptage des boucles)
}
```

### 5.3 Débit du caisson

Le débit du caisson est **calculé automatiquement** (non modifiable par
l'utilisateur) : c'est la somme des bouches de son sous-arbre, chaque bouche
comptée une seule fois.

```javascript
e.debit = Math.round(sumBouches(e.id, null));
```

### 5.4 Vérifications de cohérence

La barre de statut affiche en temps réel :
- **Boucles** : tronçons hors-arbre (chemin redondant).
- **Éléments non connectés** : nœuds sans tronçon.
- **Jonctions déséquilibrées** : somme des débits entrants ≠ sortants.

---

## 6. Historique des évolutions et corrections

### Version 1 — Création initiale

Application complète en un fichier HTML : tableur, dessin réseau, exports
PDF/DXF/CSV/JSON, configuration modifiable, réseau d'exemple au démarrage.

### Version 2 — Correction saisie tableur

**Problème** : impossible de taper un nombre dans les cellules du tableur,
seuls les boutons fléchés du spinner fonctionnaient.

**Cause** : le gestionnaire `click` sur la ligne reconstruisait tout le
tableau (`tblRender()`) à chaque clic, détruisant le focus de l'input avant
la frappe.

**Correction** :
- La sélection de ligne ne reconstruit plus le tableau, elle bascule juste
  la classe `.sel` en place via `tblSelectOnly()`.
- Les inputs bloquent la propagation du `mousedown` pour que le clic de
  placement du curseur ne déclenche pas la sélection/reconstruction.

### Version 3 — Améliorations du volet dessin

Cinq points corrigés suite aux retours utilisateur :

1. **Déplacement du canevas** : ajout du panoramique par clic-molette+glisser
   ou Espace+glisser. Le zoom se fait par molette (voir version 4).

2. **Touche Suppr** : la touche Suppr/Retour supprime l'élément sélectionné.
   La frappe est ignorée quand un champ de saisie a le focus.

3. **Saisie des nombres dans le panneau propriétés** : même bug que le
   tableur — le panneau était reconstruit à chaque chiffre (`renderProps()`
   dans le handler `input`), détruisant le focus. Correction : la frappe
   met à jour les données et le schéma seulement ; le panneau ne se
   rafraîchit qu'à la perte de focus (`change`).

4. **Renommage** : ajout d'un champ « Nom » dans le panneau propriétés pour
   chaque caisson, bouche, jonction et tronçon. Vérification d'unicité,
   mise à jour automatique des références des tronçons.

5. **Sens de l'air** : sélecteur « Sens d'air » dans la barre d'outils :
   - Extraction (VMC) : flèches vers le caisson.
   - Insufflation (double flux) : flèches vers les bouches.
   Une flèche bleue est dessinée au milieu de chaque gaine, orientée selon
   le sens choisi et la topologie (calculée depuis `_up`/`_down`).

### Version 4 — Zoom et débit caisson

1. **Zoom** : la molette simple zoome/dézoome (plus de défilement), centré sur
   la souris, entre 0,3× et 3×. Le déplacement reste par clic-molette ou
   Espace. (Version 3 utilisait Ctrl+molette, peu intuitif.)

2. **Débit caisson calculé** : le débit du caisson n'est plus modifiable. Il
   est calculé automatiquement comme la somme des bouches de son sous-arbre.
   Le champ s'affiche en gris (disabled). Suppression de l'alerte de
   cohérence « caisson ≠ somme bouches » devenue sans objet.

### Version 5 — Correction du double-comptage (boucle)

**Problème** : avec deux bouches (650 + 200 m³/h), le caisson affichait
1500 m³/h au lieu de 850.

**Cause** : le réseau contenait un chemin redondant vers une bouche (par
exemple caisson→jonction→bouche1 ET caisson→bouche1 direct). L'ancien calcul
sommaient tous les tronçons sortant du caisson, donc la bouche était comptée
deux fois (850 + 650 = 1500).

**Correction** :
- Chaque tronçon est marqué `_intree` (appartient à l'arbre BFS) ou non.
- Le calcul des débits ne suit que l'arbre, donc chaque bouche est comptée
  **une seule fois**.
- Le débit du caisson est la somme des bouches de son sous-arbre via
  `sumBouches(caisson)`, pas la somme brute des tronçons sortants.
- Les tronçons hors-arbre ont un débit nul et déclenchent l'avertissement
  « Boucle détectée : tronçon T4 crée un chemin redondant (supprimez-le). »

### Version 6 — Conduites rectangulaires dans le tableur

**Demande** : pouvoir utiliser des conduites rectangulaires (côtés A et B) en
plus des rondes, avec calcul de la vitesse résultante et des pertes de charge.

**Ajouts** :
- Nouvelles colonnes dans le tableur : **Forme** (Auto/Rond/Rectangle),
  **Diamètre** (rond), **Côté A** et **Côté B** (rectangle).
- Calcul rectangulaire : section A×B, diamètre hydraulique Dh = 2AB/(A+B),
  V = Q/(A·B), pertes via Dh.
- **Bascule automatique** : le mode Auto passe en rectangle quand le diamètre
  rond théorique dépasse le plus grand Ø commercial (1000 mm), c'est-à-dire
  quand le débit est trop grand pour respecter Vmax en rond.
- **Suggestion automatique** : section carrée A=B=√(Q/Vmax) arrondie au
  10 mm supérieur. L'utilisateur peut ensuite ajuster A et B à la main.
- **Vitesse en direct** : mise à jour live via `updateRowOutputs()` sans
  reconstruire la ligne (préserve le focus). Vitesse en rouge si > Vmax.
- Mise à jour des exports CSV, PDF et JSON pour inclure forme et dimensions.
- Import JSON rétro-compatible (les anciens projets sans champs rectangulaires
  sont complétés par défaut).

**Fonction clé** : `computeRow(r, forceForm)` centralise le calcul d'une ligne
(rond ou rectangulaire) et renvoie `{forme_res, Dth, dim1, dim2, V, dp}`.

### Version 7 — Correction du déplacement et de la propagation

**Problème 1 — Déplacement qui décroche** : quand on déplace un élément
(bouche, caisson, jonction), il allait plus vite que le pointeur et le décalage
s'agrandissait progressivement.

**Cause** : le calcul du déplacement ne tenait pas compte du zoom. À zoom
1,5×, déplacer la souris de 100 px déplaçait le nœud de 100 px en coordonnées
SVG, soit 150 px à l'écran.

**Correction** : le déplacement est divisé par `SVG_SCALE` :
```javascript
n.x = Math.round(drag.ox + (ev.clientX-drag.sx)/SVG_SCALE);
n.y = Math.round(drag.oy + (ev.clientY-drag.sy)/SVG_SCALE);
```
La variable `SVG_SCALE` est déclarée en haut de la section RESEAU pour éviter
tout problème de zone morte temporelle (TDZ).

**Problème 2 — Débit qui ne se propage pas aux tronçons** : modifier le débit
d'une bouche ne mettait pas à jour le débit affiché des tronçons.

**Cause** : le calcul `recompute()` propageait correctement, mais le panneau
propriétés n'était pas rafraîchi pendant la saisie. Une tentative de
`refreshPropsKeepFocus()` (rafraîchir le panneau en préservant le focus) a
échoué et causait l'écriture à l'envers (voir version 8).

**Correction finale (version 8)** : pendant la frappe, on met à jour le
modèle et le schéma (`recompute(); render();`) seulement. Les labels des
tronçons sur le schéma se mettent à jour en direct. Le panneau propriétés
se rafraîchit à la perte de focus (`change`).

### Version 8 — Correction de l'écriture à l'envers

**Problème** : en tapant un débit (ex: « 850 »), le texte s'affichait à
l'envers (« 058 »).

**Cause** : la fonction `refreshPropsKeepFocus()` (ajoutée en version 7)
recréait l'input HTML à chaque chiffre tapé. La restauration du curseur
échouait et chaque caractère s'insérait au début de la chaîne.

**Correction** : suppression de `refreshPropsKeepFocus()`. Le handler `input`
de la bouche appelle seulement `recompute(); render();` — le schéma se
met à jour en direct (labels des tronçons), le panneau propriétés ne se
rafraîchit qu'à la perte de focus. La saisie n'est plus perturbée.

**Règle définitive** (confirmée par trois itérations) : **ne jamais
reconstruire le DOM pendant la saisie**. Le handler `input` met à jour le
modèle + le schéma ; le handler `change` (perte de focus) rafraîchit le
panneau. Voir section 7.1.

### Version 9 — Sélection des gaines selon le NR + corrections du volet dessin

**Sélection des gaines suivant le NR (niveau de bruit) voulu** :

- Nouvelle table de correspondance **NR → vitesse max admissible en gaine**
  (`CFG.nr_vitesse_max`, aussi dans `diametres_nf.json` et éditable dans le
  panneau Configuration au format `25=4;30=5`). Valeurs par défaut :
  NR 15→2,5 ; 20→3 ; 25→4 ; 30→5 ; 35→6 ; 40→8 ; 45→10 m/s (ordres de grandeur
  usuels, ajustables selon le projet).
- Sélecteur **« Dimensionnement gaines »** dans la barre d'outils du dessin :
  Habitation / Combles / NR xx. La vitesse retenue (`VDIM`) sert à calculer
  le diamètre commercial de chaque tronçon. Le même préréglage est proposé
  dans le tableur (« Préréglage… » applique la vitesse à toutes les lignes).
- Le choix est persisté dans le projet JSON (`vdim_src`) et restauré à l'import.
- La barre de statut rappelle le dimensionnement en cours
  (ex. « Ø dimensionnés à 4 m/s (NR 25) »).

**Corrections du volet dessin** :

1. **Plantage au démarrage (cause racine du « dessin qui marche mal »)** :
   `uid()` utilisait un compteur global partagé, donc le réseau de démo
   recevait les IDs `caisson1, bouche2, bouche3, jonction4, T5…` tandis que
   le code d'initialisation référençait `bouche1`, `jonction1`, `T1` →
   `TypeError` à la fin du script, réseau de démo incohérent et tronçons
   non tracés. `uid()` utilise désormais un compteur **par préfixe** avec
   boucle d'unicité : `caisson1, bouche1, jonction1, T1…`.
2. **Zoom tronqué** : le zoom se faisait par `transform: scale()`, qui ne
   modifie pas la zone scrollable — à fort zoom, une partie du schéma
   devenait inaccessible. Le zoom passe désormais par la **taille CSS du
   SVG** (viewBox `0 0 2000 1400`) : tout le contenu reste atteignable au
   défilement. L'export PDF nettoie ces styles inline sur le clone.
3. **Mode Déplacement** : cliquer un élément pour le déplacer repassait
   systématiquement en mode « Sélection » (`selectNode` forçait le mode) ;
   il fallait re-cliquer « Déplacement » à chaque fois. Le mode est
   maintenant conservé.
4. **Champs tronçon sans effet** : débit, diamètre et longueur saisis à la
   main étaient écrasés par le recalcul automatique. Chaque champ a désormais
   une case **« manuel »** (cochée automatiquement dès la saisie) ; le
   recalcul respecte les valeurs manuelles. Drapeaux `debit_manuel` /
   `diametre_manuel` / `longueur_manuel` exportés dans le JSON du projet
   (rétro-compatibles à l'import).
5. **Divers** : clic sur le canevas vide = désélection ; Échap annule aussi
   une connexion en cours ; l'export DXF respecte le mode « Angles droits »
   (gaines en deux segments H/V au lieu d'une diagonale).

### Version 10 — Tableau des tronçons éditable + singularités détectées automatiquement

**Tableau des tronçons dans le volet dessin** :

- Nouveau tableau sous le schéma listant chaque tronçon : débit, Ø, longueur,
  vitesse, singularités, ΔP singulières, ΔP linéaires, **ΔP totale**.
- Les cellules **débit / Ø / longueur sont éditables** : la saisie marque le
  tronçon comme « manuel » et est répercutée sur le schéma ; les pertes de
  charge sont recalculées en direct. Règle du focus respectée : pendant la
  saisie, seule la ligne courante est mise à jour (`updateResRow`) ; le tableau
  complet n'est reconstruit qu'à la perte de focus ou hors saisie
  (`renderResTable` appelé depuis `render()` avec garde sur le focus).
- Exports CSV/PDF enrichis : singularités auto, ΔP linéaires / singulières /
  totales.

**Détection automatique des singularités depuis le tracé** :

- Le dessin est **en angles droits X/Y par défaut** (case « Angles droits »
  cochée) : chaque tronçon tracé en L compte automatiquement **1 coude**.
- **Jonction de degré 2 non alignée** (angle ≠ 180°) = **1 coude** ajouté au
  tronçon aval.
- **Jonction de degré ≥ 3** : la paire de tronçons la plus alignée (produit
  scalaire ≈ −1) forme le passage direct ; chaque autre tronçon est une
  **branche** qui reçoit automatiquement un **T** (K=0,5) ou un **Y** (K=0,3)
  selon le sous-type de la jonction.
- **Connexion sur une gaine** (mode Connexion : clic sur le nœud de départ,
  puis clic sur une gaine) : une **jonction T est créée automatiquement** au
  point cliqué (projeté sur le tracé), la gaine est coupée en deux et les
  singularités manuelles sont conservées sur le tronçon amont. Un clic au ras
  d'un nœud reste une connexion directe sans jonction.
- Les singularités auto sont stockées dans `t._auto`, affichées « (auto) » dans
  le panneau propriétés, et prises en compte dans ΔP, le chemin critique et
  les exports ; seules les singularités manuelles (`t.singularites`) sont
  supprimables.

---

## 7. Points d'attention pour la reprise

### 7.1 Le bug de focus (récurent — confirmé par 3 itérations)

Le piège principal de cette application : **reconstruire le DOM pendant la
saisie détruit le focus**. Ce bug est revenu trois fois (tableur v2, panneau
propriétés v3, écriture à l'envers v8). La règle est désormais absolue :

- **Handler `input`** (pendant la frappe) : met à jour le modèle + le schéma
  (`recompute(); render();`) mais **jamais** `renderProps()` ni `tblRender()`.
- **Handler `change`** (perte de focus) : rafraîchit le panneau complet
  (`renderProps()` ou `tblRender()`).

Une tentative de « rafraîchir en préservant le focus » (`refreshPropsKeepFocus`)
a échoué : la restauration du curseur échoue et les caractères s'insèrent au
début (écriture à l'envers). Ne pas retenter cette approche.

Pour le tableur, `updateRowOutputs(tr, r)` met à jour en direct les cellules
de sortie (vitesse, pertes) sans reconstruire la ligne — c'est la méthode
correcte pour le feedback live.

### 7.2 Le double-comptage des boucles

Le réseau doit rester un **arbre** (un seul chemin du caisson à chaque
bouche). Tout cycle crée un double-comptage. La détection se fait par BFS :
un tronçon non atteint par l'arbre est une boucle. Ne pas assouplir cette
règle sans revoir la logique de foisonnement.

### 7.3 Échelle du dessin et zoom

50 px = 1 mètre. La longueur des tronçons est calculée par
`Math.hypot(A.x-B.x, A.y-B.y)/50`. Si vous changez l'échelle, mettez à jour
ce coefficient partout (recompute, DXF).

Le zoom du canevas est géré par la variable `SVG_SCALE` (déclarée en haut de
la section RESEAU). Le déplacement des éléments doit diviser le delta souris
par `SVG_SCALE` pour suivre correctement le pointeur à n'importe quel zoom.

### 7.4 Export PDF

Passe par `window.open()` + `document.write()` + `window.print()`. L'utilisateur
doit autoriser les pop-ups pour le fichier local. Le PDF est généré par le
moteur d'impression du navigateur (Ctrl+P → Enregistrer en PDF). Pas de
jsPDF, pas de dépendance.

### 7.5 Export DXF

DXF ASCII minimal (AutoCAD R12 / AC1009). Calques : GAINES (LINE), BOUCHES
(CIRCLE), CAISSONS (LWPOLYLINE), TEXTES (TEXT). Échelle 1/50 (px → m). Pas de
cotation avancée. Compatible AutoCAD/BricsCAD.

### 7.6 Persistance

- `localStorage` : configuration (clé `vent_cfg`).
- Fichiers téléchargés : projet JSON, config JSON, CSV, DXF.
- Pas de sauvegarde automatique du projet — l'utilisateur doit cliquer
  « Sauver projet (JSON) ».

---

## 8. Améliorations possibles (non implémentées)

- Sauvegarde automatique du projet dans localStorage.
- Plusieurs caissons / réseaux multi-sources.
- Cotation automatique sur le DXF (longueurs, diamètres).
- Export PDF avec mise en page A4 paginée.
- Bibliothèque de tronçons types (longueurs, singularités prédéfinies).
- Import de plans de fond (image ou DXF) pour caler le dessin.
- Calcul de la perte de charge totale du réseau (somme du chemin le plus
  défavorable, pour le dimensionnement du caisson).
- Prise en compte de la rugosité réelle selon le matériau (PVC, acier,
  souple) via un coefficient λ variable.

---

## 9. Fichiers du projet

```
App ventilation/
├── ventilation.html      Application complète (HTML + CSS + JS)
├── diametres_nf.json     Configuration de référence (NF DTU 65.14)
├── intrsuctions.txt     Cahier des charges original de l'utilisateur
└── DOCUMENTATION.md     Ce fichier
```

---

## 10. Pour démarrer l'application

Double-cliquez sur `ventilation.html`. Il s'ouvre dans le navigateur par
défaut. Aucune installation, aucune connexion internet, fonctionne hors-ligne.

Pour recharger après une modification : Ctrl+F5 (ignore le cache).

---

*Document généré le 24 août 2026, mis à jour à chaque évolution (versions 1 à 10).
L'application a été développée itérativement à partir du cahier des charges
`intrsuctions.txt`, en suivant les retours utilisateur à chaque version.*
