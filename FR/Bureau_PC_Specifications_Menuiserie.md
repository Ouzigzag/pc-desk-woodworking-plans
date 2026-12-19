# Bureau PC 1500 mm avec Surmeuble 3 Cases, Niche Tour PC & Tiroir sur Coulisses Métalliques — Dossier Technique Complet de Menuiserie

**Version du document :** 2.0 *(Largeur hors-tout `1500 mm`, 3 cases supérieures égales, tiroir suspendu sous plateau sur coulisses métalliques à billes)*  
**Spécification principale :** Panneau de particules mélaminé (PPM) `15 mm`, décor Chêne Sonoma  
**Alternative robuste recommandée :** Panneau `18 mm` (PPM, MDF plaqué chêne ou contreplaqué bouleau — *Annexe A, vivement conseillée pour la portée de `1230 mm`*)  
**Plans techniques d'atelier (vectoriels à l'échelle) :**
- [Planche 1 — Élévations orthogonales & vue de dessus (1500 mm)](plans/01_elevations_orthogonales.svg)
- [Planche 2 — Repérage des 26 pièces, assemblages & détails du tiroir métallique](plans/02_nomenclature_et_assemblages.svg)
- [Planche 3 — Plan de découpe optimisé sur 2 panneaux (2440 × 1220 mm)](plans/03_plan_de_decoupe_panneaux.svg)
- [Dossier d'atelier imprimable tout-en-un (HTML / PDF)](Bureau_PC_Plan_Atelier_Imprimable.html)

---

## 1. Présentation du Projet & Cotes Clés (Rév. 2.0)

Ce dossier technique fournit l'ensemble des plans, nomenclatures de débit, schémas de perçage sans collision, listes de quincaillerie et gammes de montage permettant à un menuisier ou agenceur de fabriquer un bureau informatique **`1500 mm`** de large comprenant :
- Un **plan de travail double-écran** de `1260 × 450 mm` (espace écrans libre de `1230 × 400 mm`)
- Un **surmeuble supérieur à 3 cases égales fermées en fond** (`480 × 220 mm` en panneau `15 mm` ; `476 × 220 mm` en panneau `18 mm`)
- Un **tiroir suspendu centré sous la zone de travail** (façade en applique `680 × 102 mm`) monté sur **coulisses métalliques à billes à sortie totale de `350 mm`**, dont les joues de suspension rigidifient également le plateau contre le fléchissement
- La colonne de rangement droite complète : **niche ventilée pour tour PC (`225 × 415 mm`)**, niche ouverte intermédiaire (`225 × 295 mm`) et deux tablettes hautes (`225 × 185 mm`)

### 1.1 Encombrement & Cotes Utiles Intérieures (Spécification `15 mm`)

| Zone / Élément | Cotes (mm) | Remarques |
|---|---:|---|
| **Largeur hors-tout (L)** | `1500 mm` | Alignement vertical affleurant (`X = 0..1500`) |
| **Profondeur hors-tout (P)** | `450 mm` | Profondeur complète du caisson bas et du plateau (`P = 0..450`) |
| **Hauteur hors-tout (H)** | `1400 mm` | Du sol au dessus du surmeuble `B1` (`Z = 0..1400`) |
| **Hauteur du plan de travail** | `750 mm` | Hauteur ergonomique standard (face supérieure de `A1`) |
| **Surface du plateau (`A1`)** | `1260 × 450 mm` | Zone de travail dégagée devant le surmeuble : **`1260 × 300 mm`** |
| **Passage de jambes & genoux** | `1230 L × 630 H mm` | `630 mm` libres sous le tiroir (`735 mm` sur les côtés de `275 mm`) |
| **Façade du tiroir (`D1`)** | `680 L × 102 H mm` | Centrée (`X = 290..970`), affleurante à l'avant de `A1`, jeu d'ombre haut `3 mm` |
| **Volume utile du tiroir** | `594 L × 320 P × 68 H mm` | Accueille clavier complet, souris, cahiers A4, chargeurs ; coulisses `350 mm` |
| **Cases supérieures (×3 égales)** | `480,0 L × 220 H × 146 P mm` | Fond fermé par panneau HDF `4 mm` en feuillure (`476 mm` de large en `18 mm`) |
| **Espace écrans (baie centrale)** | `1230 L × 400 H mm` | Compatible double écran `24"` ou écran ultra-large sur pied bas |
| **Niche tour PC / UC (bas droite)** | `225 L × 415 H × 450 P mm` | Ouverte avant/arrière (ventilation) ; fond `A8` surélevé de `10 mm` du sol |
| **Niche ouverte intermédiaire** | `225 L × 295 H × 450 P mm` | Entre dessus UC `A7` et tablette `B8` |
| **Petites cases droites (×2)** | `225 L × 185 H × 150 P mm` | Deux cases hautes superposées identiques |
| **Profondeur du surmeuble** | `150 mm` | Affleurant au plan arrière (`P = 0..150`) |

### 1.2 Vérification Mathématique & Notes de Rigidité (À Lire Avant Débit)

1. **Répartition exacte des 3 cases supérieures dans `1500 mm` (`480,0 mm` vs `477,5 mm`) :**
   - En maintenant une largeur hors-tout exacte de **`1500,0 mm`** avec 4 panneaux verticaux de `15 mm` (`B2`, `B6a`, `B6b`, `B3` = `60 mm`), l'espace intérieur disponible est de `1500 - 60 = 1440 mm`, soit `1440 ÷ 3 =` **`480,0 mm`** par case (`+2,5 mm` par rapport à `477,5 mm`, visuellement indiscernable tout en fermant `1500,0 mm` au millimètre près).
   - En panneau standard d'atelier **`18 mm`** (`4 × 18 = 72 mm`), chaque case mesure `1428 ÷ 3 =` **`476,0 mm`** (`−1,5 mm` par rapport à `477,5 mm`).
   - *(Note : si la cote exacte de `477,5 mm` par case est impérative en `15 mm`, la largeur hors-tout devient `3 × 477,5 + 60 = 1492,5 mm` : il suffit de raccourcir `A1, A4, A5, B1, B5, B9` de `7,5 mm`.)*
2. **Maîtrise du fléchissement sur la portée libre de `1230 mm` :**
   - **Plateau (`A1`) :** Les deux joues de suspension du tiroir (`D6G`, `D6D` — `385 × 105 mm`) sont tourillonnées sous le plateau `A1` ET vissées par l'arrière dans le bandeau `A4`. Elles jouent le rôle de **goussets raidisseurs** qui réduisent la portée libre du bord avant de `1230 mm` à seulement **`650 mm`**. De plus, le **couloir libre de `35 mm`** derrière le dos du tiroir (`P = 50..85 mm`) permet d'ajouter un fer plat / cornière acier `1200 × 20 × 20 × 2 mm` totalement invisible si un bras double-écran lourd est pincé sur du `15 mm`.
   - **Tablette supérieure (`B5`) :** Les séparations `B6a` et `B6b` doivent être **collées et serrées fermement** entre `B1` et `B5` (suspentes de traction), et le panneau de fond `B9` (`4 mm`) doit être **collé et pointé/vissé** sur tout le pourtour ET dans les chants arrière de `B6a` et `B6b`. L'ensemble forme une **poutre-caisson fermée de `250 mm` de haut** éliminant le fluage. Pour un rangement lourd (classeurs, gros livres), le passage en **`18 mm` (Annexe A)** offre **`+73 %` de rigidité en flexion**.

---

## 2. Matériaux & Approvisionnement Panneaux

| Option Matériau | Format de panneau | Qté requise | Surface nette / Rendement | Poids fini estimé |
|---|---|---:|---:|---:|
| **Principal (`15 mm` Mélaminé Chêne Sonoma)** *(ex. Egger H1399 ST10 / Kronospan 3025 SN, PPM E1)* | `2440 × 1220 mm` | **2 panneaux** *(ou 1 entier + 1 demi-panneau `2440×610`)* | `3,178 m²` *(P1 : 84,2 %, P2 : 22,5 %)* | `~33,9 kg` |
| **Format négoce européen (`15 mm` ou `18 mm` PPM)** | `2800 × 2070 mm` | **1 seul panneau !** | `3,178 m²` (`54,8 %`) | `33,9–40,2 kg` |
| **Recommandé robuste (`18 mm` PPM, MDF plaqué chêne ou CP bouleau)** *(Annexe A)* | `2440 × 1220 mm` | **2 panneaux** *(ou 1,5 panneau)* | `3,167 m²` *(P1 : 84,1 %, P2 : 22,3 %)* | `40,2–44,4 kg` |
| **Panneau mince `4 mm` (`B9` fond haut + `D5` fond tiroir) :** HDF stratifié Chêne Sonoma ou CP `4 mm` | `2440 × 610 mm` | **1 demi-panneau** | `0,552 m²` | Inclus ci-dessus |

> **Finition (uniquement en bois brut / MDF plaqué / contreplaqué) :** Ponçage grain `180` (arêtes cassées au `220`), puis huile-cire effet bois brut pigmentée blanc *(type Osmo 3051 Effet Brut ou Rubio Monocoat Pure / Nordic White)* ou 2 à 3 couches de vernis polyuréthane acrylique mat profond (`5–10 %` de brillance) pour retrouver la teinte froide et mate du Chêne Sonoma. Aucune finition n'est nécessaire sur panneau mélaminé.

---

## 3. Nomenclature Complète de Débit — Spécification `15 mm` (26 Pièces)

Toutes les 26 pièces (24 panneaux structuraux `15 mm` + 2 panneaux minces `4 mm`) sont vérifiées en 3D sans aucune collision ni jeu parasite sur l'encombrement `1500 × 450 × 1400 mm`.

> **Convention :** La **Longueur (`L`)** suit toujours le **sens du fil du bois** (axe `2440 mm` du panneau). **Gras** = chants visibles obligatoires ; *(italique)* = chants arrière / sol recommandés pour l'étanchéité à l'humidité.

### Sous-ensemble A : Caisson Bas & Niche Tour PC (8 Pièces)

| Repère | Désignation | Qté | Longueur `L` (Fil) | Largeur `l` | Ép. `E` | Plaquage de chants | Usinages & Repérage |
|:---:|---|:---:|---:|---:|---:|---|---|
| **`A1`** | Plateau de bureau | 1 | `1260 mm` | `450 mm` | `15 mm` | **Avant, Gauche, Droite** ; *(Arrière)* | `Z = 735..750` ; perçages décalés (Dét. A) ; passe-câbles `Ø60` opt. (`X=1175, P=195`) |
| **`A2`** | Montant latéral gauche | 1 | `735 mm` | `450 mm` | `15 mm` | **Avant** ; *(Arrière, Bas)* | `X = 0..15` ; protéger impérativement le chant bas contre le lavage du sol |
| **`A3`** | Montant intermédiaire | 1 | `735 mm` | `450 mm` | `15 mm` | **Avant** ; *(Arrière, Bas)* | `X = 1245..1260` ; `A4/A5` face gauche ; `A7/A8` face droite |
| **`A4`** | Bandeau arrière supérieur | 1 | `1230 mm` | `150 mm` | `15 mm` | **Bas** ; *(Haut)* | `Z = 585..735` ; retrait `35 mm` (`P = 35..50`) ; reçoit vis arrière `J28` dans `D6G/D6D` |
| **`A5`** | Traverse basse arrière | 1 | `1230 mm` | `150 mm` | `15 mm` | **Haut, Bas** | `Z = 60..210` ; retrait `35 mm` (`P = 35..50`) |
| **`A6`** | Côté bas droit (niche UC) | 1 | `440 mm` | `450 mm` | `15 mm` | **Avant** ; *(Arrière, Bas)* | `X = 1485..1500` ; coiffé par `A7` |
| **`A7`** | Dessus de niche UC | 1 | `240 mm` | `450 mm` | `15 mm` | **Avant, Droite** ; *(Arrière)* | `Z = 440..455` ; coiffe `A6`, vient en butée contre `A3` ; perçages décalés |
| **`A8`** | Fond de niche UC | 1 | `225 mm` | `450 mm` | `15 mm` | **Avant** ; *(Arrière)* | `Z = 10..25` ; surélevé de `10 mm` du sol (`415 mm` hauteur utile UC) |

### Sous-ensemble B : Surmeuble 3 Cases & Étagères Droites (10 Pièces)

| Repère | Désignation | Qté | Longueur `L` (Fil) | Largeur `l` | Ép. `E` | Plaquage de chants | Usinages & Repérage |
|:---:|---|:---:|---:|---:|---:|---|---|
| **`B1`** | Dessus de surmeuble | 1 | `1500 mm` | `150 mm` | `15 mm` | **Avant, Gauche, Droite** ; *(Arrière)* | `Z = 1385..1400` ; feuillure arrière `4 × 8 mm` (arrêtée à `7 mm` des bouts) |
| **`B2`** | Montant haut gauche | 1 | `635 mm` | `150 mm` | `15 mm` | **Avant** ; *(Arrière)* | `X = 0..15` ; **feuillure ARRÊTÉE** `4 × 8 mm` (`Z = 1157..1385` UNIQUEMENT) |
| **`B3`** | Montant haut droit | 1 | `930 mm` | `150 mm` | `15 mm` | **Avant** ; *(Arrière)* | `X = 1485..1500` ; **feuillure ARRÊTÉE** `4 × 8 mm` (`Z = 1157..1385` UNIQUEMENT) |
| **`B4`** | Montant intérieur haut | 1 | `400 mm` | `150 mm` | `15 mm` | **Avant** ; *(Arrière)* | `X = 1245..1260` ; perçages décalés `J14/J22` (Détail B) |
| **`B5`** | Tablette principale sup. | 1 | `1470 mm` | `150 mm` | `15 mm` | **Avant** ; *(Arrière)* | `Z = 1150..1165` ; feuillure débouchante `4 × 8 mm` sur arête haute arrière |
| **`B6a`** | Séparation sup. gauche | 1 | `220 mm` | `146 mm` | `15 mm` | **Avant** | `X = 495..510` ; **recoupée de `4 mm` (`146 mm`)** pour laisser passer le fond `B9` |
| **`B6b`** | Séparation sup. droite | 1 | `220 mm` | `146 mm` | `15 mm` | **Avant** | `X = 990..1005` ; **recoupée de `4 mm` (`146 mm`)** pour laisser passer le fond `B9` |
| **`B7`** | Tablette médiane droite | 1 | `225 mm` | `150 mm` | `15 mm` | **Avant** ; *(Arrière)* | `Z = 950..965` ; `185 mm` utiles au-dessus et au-dessous |
| **`B8`** | Tablette basse droite | 1 | `225 mm` | `150 mm` | `15 mm` | **Avant** ; *(Arrière)* | `Z = 750..765` ; dessous affleurant au plateau `A1` ; `J22` décalé à `P = 55, 95` |
| **`B9`** | Fond des cases supérieures | 1 | `1485 mm` | `235 mm` | `4 mm` | Aucun (en feuillure) | HDF stratifié / CP `4 mm` ; fil horizontal ; collé + cloué sur `B1, B2, B3, B5, B6a, B6b` |

### Sous-ensemble D : Tiroir Suspendu sur Coulisses Métalliques (8 Pièces)

| Repère | Désignation | Qté | Longueur `L` (Fil) | Largeur `l` | Ép. `E` | Plaquage de chants | Usinages & Repérage |
|:---:|---|:---:|---:|---:|---:|---|---|
| **`D1`** | Façade tiroir en applique | 1 | `680 mm` | `102 mm` | `15 mm` | **4 chants** *(H, B, G, D)* | `X = 290..970`, `Z = 630..732`, `P = 435..450` (affleurante à `A1`, jeu haut `3 mm`) |
| **`D2`** | Contre-façade de tiroir | 1 | `594 mm` | `80 mm` | `15 mm` | **Haut** ; *(Bas)* | Rainure intérieure `4 × 8 mm` à `8 mm` du bas ; 4 trous `Ø6 mm` de réglage façade |
| **`D3G`** | Côté gauche de caisson | 1 | `350 mm` | `80 mm` | `15 mm` | **Haut** ; *(Bas)* | `P = 85..435` ; rainure `4 × 8 mm` à `8 mm` du bas ; reçoit la coulisse gauche `350 mm` |
| **`D3D`** | Côté droit de caisson | 1 | `350 mm` | `80 mm` | `15 mm` | **Haut** ; *(Bas)* | `P = 85..435` ; rainure `4 × 8 mm` à `8 mm` du bas ; reçoit la coulisse droite `350 mm` |
| **`D4`** | Dos de caisson de tiroir | 1 | `594 mm` | `80 mm` | `15 mm` | **Haut** ; *(Bas)* | `P = 85..100` (jeu `35 mm` devant le bandeau `A4`) ; rainure `4 × 8 mm` à `8 mm` du bas |
| **`D5`** | Fond de tiroir | 1 | `608 mm` | `334 mm` | `4 mm` | Aucun (en rainure) | HDF / CP `4 mm` dans rainures `4 × 8 mm` (jeu `1 mm`/côté) ; hauteur utile int. = `68 mm` |
| **`D6G`** | Joue de suspension gauche | 1 | `385 mm` | `105 mm` | `15 mm` | **Bas** ; *(Avant)* | `X = 290..305`, `P = 50..435`, `Z = 630..735` ; lie `A1` → `A4` ; porte coulisse gauche |
| **`D6D`** | Joue de suspension droite | 1 | `385 mm` | `105 mm` | `15 mm` | **Bas** ; *(Avant)* | `X = 955..970`, `P = 50..435`, `Z = 630..735` ; lie `A1` → `A4` ; porte coulisse droite |

---

## 4. Métrage de Plaquage de Chants & Règle de Pré-Fraisage

- **Chants visibles obligatoires (traits bleus sur la Planche 3) :** **`19,02 ml`** nets → **Prévoir 1 rouleau de `25 m`** (marge de coupe ~25 %).
- **Plaquage intégral anti-humidité (tous chants visibles + arrière + bas au sol + bas de tiroir) :** **`32,72 ml`** nets → **Prévoir `40 m`** (2× `20 m` ou 1× `50 m`).
- **Largeur de bande :** `19 mm` ou `22 mm` décor Chêne Sonoma, affleurée après collage.
- **Règle impérative de pré-fraisage :**
  - Avec un chant mince **`0,4–0,5 mm`** (mélaminé / PVC fin) : débiter aux cotes exactes du tableau ci-dessus.
  - Avec un chant épais **`2,0 mm` ABS** (conseillé pour le chant avant du plateau `A1` et les 4 chants de la façade `D1`) : **déduire `2,0 mm` par chant plaqué au débit** (pré-fraisage sur plaqueuse) afin que `D1` finisse bien à `680 × 102 mm` et que les tablettes captives (`A4, A5, A8, B5, B7, B8`) s'assemblent sans contrainte.

---

## 5. Plan de Découpe Optimisé (`2440 × 1220 mm`)

Se référer à la [Planche 3 — Plan de découpe](plans/03_plan_de_decoupe_panneaux.svg). Toutes les pièces respectent strictement le sens du fil sur `2440 mm` avec un **trait de scie de `3,2 mm`**.

### Panneau 1 (`2440 × 1220 mm` — 15 Pièces, **Rendement 84,2 %**)
1. **Bande 1 (`450 mm` — `DÉL. 1`) :** Tronçonner **`A1` (`1260`)**, **`A2` (`735`)**, **`A7` (`240`)**. *(Longueur utilisée : `2241,4 mm`)*
2. **Bande 2 (`450 mm` — `DÉL. 2`) :**
   - Bloc gauche : tronçonner **`A3` (`735`)**, **`A6` (`440`)**, **`A8` (`225`)**. *(Utilisé : `1406,4 mm`)*
   - Bloc droit restant (`~1030 × 450 mm`) : déligner deux sous-bandes de `150 mm` :
     - *Sous-bande 2a (`150 mm`) :* **`B3` (`930`)**
     - *Sous-bande 2b (`150 mm`) :* **`B4` (`400`)**, **`B7` (`225`)**, **`B8` (`225`)**
3. **Bande 3 (`150 mm` — `DÉL. 3`) :** Tronçonner **`B1` (`1500`)**, **`B2` (`635`)**, **`B6a` (`220`)** → déligner `B6a` à **`146 mm`** de large.
4. **Bande 4 (`150 mm` — `DÉL. 4`) :** Tronçonner **`B5` (`1470`)**, **`B6b` (`220`)** → déligner `B6b` à **`146 mm`** de large.

### Panneau 2 (`2440 × 1220 mm` ou demi-panneau `2440 × 610 mm` — 9 Pièces)
5. **Bande 5 (`150 mm` — `DÉL. 5`) :** Tronçonner **`A4` (`1230`)**.
6. **Bande 6 (`150 mm` — `DÉL. 6`) :** Tronçonner **`A5` (`1230`)**.
7. **Bande 7 (`105 mm` — `DÉL. 7`) :** Tronçonner **`D1` (`680`)**, **`D6G` (`385`)**, **`D6D` (`385`)** → déligner **`D1`** de `105 mm` à **`102 mm`**.
8. **Bande 8 (`80 mm` — `DÉL. 8`) :** Tronçonner **`D2` (`594`)**, **`D4` (`594`)**, **`D3G` (`350`)**, **`D3D` (`350`)**. *(Utilisé : `1897,6 mm`)*
- *(Chute intacte restante sous `DÉL. 8` sur un panneau entier : **`2440 × 722 mm`** en un seul morceau.)*

### Demi-panneau mince `4 mm` (`2440 × 610 mm` HDF / CP)
- Débiter **`B9` (`1485 × 235 mm`, fil horizontal)** et **`D5` (`608 × 334 mm`)**.

---

## 6. Quincaillerie, Coulisses Métalliques & Consommables

### 6.1 Quincaillerie du Tiroir sur Coulisses Métalliques

| Article | Spécification exacte | Qté | Exigence impérative de pose |
|---|---|---:|---|
| **Coulisses métalliques à billes** | **Paire de coulisses à billes sortie totale `350 mm`**, montage latéral, hauteur `45 mm`, **épaisseur `12,7 mm`**, charge `30–45 kg` *(ex. Accuride 3832E, Hettich KA 4532, Häfele, amortisseur fin de course en option)* | **1 paire** | Lumière entre joues = `650 mm` (`15 mm`) ; largeur ext. caisson = `624 mm` → **jeu de `13,0 mm`/côté** (`12,7 mm` + `0,3 mm` d'aisance anti-point dur) |
| **Vis de fixation coulisses** | **`Ø4 × 12 mm`** tête plate / bombée bois *(ou vis Euro `Ø6,3 × 11 mm` dans pré-perçage `Ø5 mm`)* | **16 pcs** | **Ne JAMAIS dépasser `12 mm` en panneau `15 mm`** sous peine de traverser les faces externes des joues `D6G/D6D` ou l'intérieur du tiroir ! |
| **Vis de réglage façade (`D1`)** | **`Ø4 × 25 mm`** tête cylindrique large / rondelle intégrée | **4 pcs** | Traversent `D2` (`15 mm`, trous `Ø6 mm`) + prise de `10 mm` dans `D1` (garde `5 mm` de sécurité en parement) |
| **Vis arrière joues → bandeau** | **`Ø4 × 40 mm`** tête fraisée bois | **4 pcs** | Vissées depuis la face ARRIÈRE de `A4` dans les chants arrière de `D6G` & `D6D` (invisibles ; raidissent `A1`) |
| **Poignée de tiroir** | **Poignée barre noire mat ou nickel brossé entraxe `128 mm` (ou `160 mm`)** + vis `M4 × 35 mm` | **1 pc** | Centrée sur `D1` (`X = 630`, `Z = 681 mm`) — *ou prise de main sans poignée par chanfrein à `45°` sur le chant haut arrière de `D1`* |

### 6.2 Assemblage Structural, Sécurité & Finitions

| Article | Spécification | Qté exacte | À commander | Notes |
|---|---|---:|---:|---|
| **Tourillons bois (Méthode A — Recommandée)** | Hêtre cannelé `Ø8 × 30 mm` | `81` | **100 pcs** | `10 mm` en face, `20,5 mm` en chant *(ou Dominos `5 × 30 mm`)* |
| **Colle à bois (Méthode A)** | Colle vinylique PVA D3 *(ou colle spéciale mélaminé)* | `~300 ml` | **1 flacon (500 ml)** | Pour alésages tourillons, feuillure `B9` et rainure `D5` |
| *Alt. Démontable (Méthode B)* | *Excentriques `Ø15×12` Minifix + goujons M6 + 55 tourillons + caches Ø20* | *`44 jeux`* | ***48 jeux*** | *Pour transport à plat ; coller tout de même le caisson tiroir `D2–D5`* |
| **Pointes / Vis de fond (`B9`)** | Pointes tête homme `Ø1,2 × 16 mm` *(ou vis `Ø3 × 16 mm`)* | `~36` | **50 pcs** | Tous les `~100 mm` sur le pourtour + 3 dans chaque séparation `B6a`/`B6b` |
| **Équerres anti-basculement (OBLIGATOIRE)** | Équerres acier `40 × 40 × 20 mm` (ép. `2 mm`) + chevilles murales | **3 pcs** | **3 kits** | Fixées sur le dessus de `B1` (`Z = 1400 mm`) à `X = 180, 750, 1320 mm` |
| **Patins de sol** | Patins feutre ou PTFE à clouer `Ø18–20 mm` (`3–5 mm`) | **6 pcs** | **6 pcs** | 2 sous chaque appui `A2, A3, A6` (`P = 50` & `P = 400 mm`) |
| **Chants plaqués** | Bande `19–22 mm` décor Chêne Sonoma PVC/mélaminé | `19,02 m` vis. | **25 m** *(ou **40 m**)* | Voir Section 4 |
| *Option : Renfort acier plateau* | *Cornière acier `1200 × 20 × 20 × 2 mm` + 8 vis `Ø4×12 mm`* | *`1 pc`* | *Optionnel* | *Se loge dans le couloir caché `P = 55..75 mm` derrière le tiroir si bras écran lourd sur `15 mm`* |
| *Option : Passe-câbles* | *Passe-câbles encastrable `Ø60 mm` noir mat ou Chêne Sonoma* | *`1 pc`* | *Optionnel* | *Sur `A1` à `X = 1175 mm, P = 195 mm` (hors surmeuble et tiroir, juste au-dessus de l'UC)* |

---

## 7. Tableau des Assemblages & Coordonnées de Perçage Sans Collision (`15 mm`)

Installer impérativement une **bague de butée de profondeur** sur le foret bois à pointe centrée `Ø8 mm` : **`10,0 mm` maximum** dans les faces (conserve `5 mm` de peau en panneau `15 mm`) et **`20,5 mm`** dans les chants (centrés à `7,5 mm`).

| Liaison | Pièces assemblées | Fixations | Coordonnées exactes des axes (mm : `X` gauche, `P` arrière, `Z` sol) | Notes |
|:---:|---|:---:|---|---|
| **`J1`** | Haut `A2` → dessous `A1` | 3 tourillons | `X = 7,5` ; **`P = 65, 225, 390`** | Décalé de `35 mm` / `J12` |
| **`J2`** | Haut `A3` → dessous `A1` | 3 tourillons | `X = 1252,5` ; **`P = 65, 225, 390`** | Décalé de `35 mm` / `J14` |
| **`J3, J4`** | Bouts `A4` → `A2/A3` | 2 tourillons/côté | `P = 42,5` ; `Z = 620, 700` | Retrait arrière `35 mm` |
| **`J5`** | Haut `A4` → dessous `A1` | **5 tourillons** | `P = 42,5` ; `X = 150, 410, 630, 850, 1110` | Évite `D6G` (`297,5`) et `D6D` (`962,5`) |
| **`J6, J7`** | Bouts `A5` → `A2/A3` | 2 tourillons/côté | `P = 42,5` ; `Z = 95, 175` | Bas de `A5` à `Z = 60` |
| **`J8`** | Haut `A6` → dessous `A7` | 3 tourillons | `X = 1492,5` ; **`P = 65, 225, 390`** | Décalé de `35 mm` / `J13` |
| **`J9`** | Gauche `A7` → droite `A3` | 3 tourillons | `Z = 447,5` ; `P = 65, 225, 390` | Face haute `A7` à `Z = 455` |
| **`J10, J11`** | Bouts `A8` → `A3/A6` | 3 tourillons/côté | `Z = 17,5` ; `P = 65, 225, 390` | `A8` surélevé de `10 mm` |
| **`J12–J14`** | Bas `B2/B3/B4` → dessus `A1/A7` | 2 tourillons/pièce | `X = 7,5 / 1492,5 / 1252,5` ; **`P = 30, 120`** | `35 mm` d'écart avec `J1, J8, J2` |
| **`J15, J16`** | Haut `B2/B3` → dessous `B1` | 2 tourillons/pièce | `X = 7,5 / 1492,5` ; `P = 35, 115` | Évite la feuillure arrière |
| **`J17, J18`** | Bouts `B5` → `B2/B3` | 2 tourillons/côté | `Z = 1157,5` ; `P = 35, 115` | Évite la feuillure arrière |
| **`J19`** | Haut `B4` → dessous `B5` | 2 tourillons | `X = 1252,5` ; `P = 35, 115` | Soutient la droite de `B5` |
| **`J20a, J21a`** | `B6a` → `B5` & `B1` | 2 tourillons/bout | **`X = 502,5`** ; `P = 35, 115` | Bien coller & serrer (suspente !) |
| **`J20b, J21b`** | `B6b` → `B5` & `B1` | 2 tourillons/bout | **`X = 997,5`** ; `P = 35, 115` | Bien coller & serrer (suspente !) |
| **`J22`** | Gauche `B8` → droite `B4` | 2 tourillons | `Z = 757,5` ; **`P = 55, 95`** | **Décalé de `25 mm` / `J14` (`P=30,120`) !** |
| **`J23–J25`** | `B8→B3`, `B7→B4/B3` | 2 tourillons/bout | `Z = 757,5 / 957,5` ; `P = 35, 115` | Petites cases droites (`185 mm`) |
| **`J26`** | Fond `B9` → `B1,B2,B3,B5,B6a/b` | Feuillure + Colle + Pointes | Feuillure arrière `4 mm` prof. × `8 mm` larg. | **ARRÊTÉE** sur `B2/B3` (`Z=1157..1385`) ; débouchante sur `B1/B5` |
| **`J27G, J27D`** | Haut `D6G/D6D` → dessous `A1` | 3 tourillons/joue | **`X = 297,5` / `962,5`** ; `P = 100, 240, 385` | Fixe les joues de tiroir sous `A1` |
| **`J28G, J28D`** | Arrière `D6G/D6D` → face `A4` | 2 vis/joue | `X = 297,5` / `962,5` ; `Z = 655, 710` | Vis `Ø4 × 40 mm` par l'ARRIÈRE de `A4` |
| **`J29–J32`** | `D2, D4` → `D3G, D3D` | 2 tourillons/angle | `Z = 662, 702` | Caisson tiroir (`624 × 350 × 80 mm`) |
| **`J33`** | Fond `D5` → `D2, D3G, D3D, D4` | Rainure + Colle | Rainure `4 mm` larg. × `8 mm` prof. à `8 mm` du bas | `Z = 648..652 mm` |
| **`J34`** | Coulisses `350 mm` → `D6G/D` & `D3G/D` | 16 vis `Ø4×12` | Axe **`Z = 680 mm`** (`50 mm` du bas sur joues ; `40 mm` du bas sur tiroir) ; retrait **`2 mm`** du bord avant des joues | **Vis `12 mm` maximum !** |
| **`J35`** | Façade `D1` → Contre-façade `D2` | 4 vis `Ø4×25` | `X = 370, 890` ; `Z = 660, 700` (via trous `Ø6 mm` dans `D2`) | Réglage fin du jeu haut de `3 mm` sous `A1` |

---

## 8. Gamme de Fabrication & Procédure de Pose du Tiroir

### Étape 1 : Débit, Feuillures & Rainures
1. Débiter les Panneaux 1 et 2 ainsi que le demi-panneau `4 mm` conformément à la Section 5 et à la Planche 3 (utiliser une lame `80` dents trapézoïdale / inciseur pour éviter tout éclat de mélaminé). Étiqueter immédiatement chaque pièce (`A1`–`D6D`) avec sens de parement et flèche AVANT.
2. Contrôler l'égalité des paires : `A2 == A3` (`735 mm`), `A4 == A5` (`1230 mm`), `B6a == B6b` (`220 × 146 mm`), `D6G == D6D` (`385 × 105 mm`), `D2 == D4` (`594 × 80 mm`), `D3G == D3D` (`350 × 80 mm`).
3. Usiner à la défonceuse / toupie les feuillures arrière `4 × 8 mm` sur `B1` (arrêtée à `7 mm` des extrémités), `B5` (débouchante) et les **feuillures arrêtées** sur `B2`/`B3` (`Z = 1157..1385` uniquement — équarrir l'arrêt bas au ciseau de `6 mm`).
4. Usiner la **rainure `4 × 8 mm`** du fond de tiroir à `8 mm` du bord inférieur intérieur de **`D2, D3G, D3D, D4`**.

### Étape 2 : Plaquage des Chants & Perçages
1. Plaquer et affleurer tous les chants **avant** de percer les tourillons (soigner particulièrement les 4 chants de la façade `D1`, le chant avant du plateau `A1` et l'étanchéité du bas de `A2, A3, A6`).
2. Percer les 32 liaisons tourillonnées (`J1–J25, J27, J29–J32`) au gabarit à tourillonner avec bague de butée (`10,0 mm` en face / `20,5 mm` en chant). Percer les 4 avant-trous fraisés `Ø4,5 mm` à l'arrière de `A4` (`J28`) et les 4 trous de réglage `Ø6 mm` traversants dans `D2` (`J35`).
3. **Montage à blanc obligatoire :** Présenter à sec les sous-ensembles A, B et le caisson tiroir `D2–D5` avant encollage.

### Étape 3 : Montage du Caisson Bas (`A1–A8`) & des Joues de Tiroir (`D6G/D6D`)
1. Coller d'abord le sous-caisson tour PC (`A3 + A6 + A7 + A8`) et contrôler l'équerrage par les diagonales (`±0,5 mm`).
2. Assembler `A4`, `A5` et le montant gauche `A2` (`J3, J4, J6, J7`).
3. **Pré-monter les parties fixes des coulisses métalliques sur `D6G` et `D6D` à plat sur l'établi !** *(Beaucoup plus précis et rapide que sous le bureau)*
   - Déclipser la partie mobile (côté tiroir) de chaque coulisse `350 mm` grâce au levier plastique.
   - Tracer un axe parfaitement parallèle à **`50 mm` du chant inférieur** sur la face interne de `D6G` et `D6D` (`Z = 680 mm`).
   - Positionner l'avant de la coulisse fixe en **retrait de `2 mm`** derrière le chant avant de la joue (garantit la fermeture complète de `D1` contre les joues sans buter en fond de coulisse). Fixer par 4 vis `Ø4 × 12 mm` par côté.
4. Coller les joues `D6G` et `D6D` sous le plateau `A1` (`J27G/J27D`) en serrant impérativement une **cale entretoise rigide de `650,0 mm`** (`644,0 mm` en `18 mm`) entre les deux joues à l'avant ET à l'arrière pour assurer un parallélisme parfait (`±0,5 mm`).
5. Coiffer le caisson bas avec le plateau `A1` (`J1, J2, J5`), visser les 4 vis `Ø4 × 40 mm` depuis l'arrière de `A4` dans les joues `D6G/D6D` (`J28G/J28D`), vérifier les diagonales (`±1,0 mm`) et laisser prendre sous serre-joints en gardant la cale de `650 mm` en place.

### Étape 4 : Montage du Tiroir (`D2–D5`) & Réglage de la Façade (`D1`)
1. Coller `D2` et `D4` entre `D3G` et `D3D` (`J29–J32`) en emprisonnant le fond `D5` dans sa rainure `4 × 8 mm` (`J33`). Vérifier que la largeur extérieure finie est exactement de **`624 mm`** (`618 mm` en `18 mm`) et les diagonales égales à `±0,5 mm`.
2. Fixer les rails mobiles des coulisses centrés à **`40 mm` du bas** sur les faces externes de `D3G` et `D3D`, affleurants à l'avant du caisson, à l'aide de 4 vis `Ø4 × 12 mm` par côté.
3. Engager le caisson sur les coulisses des joues `D6G/D6D` et tester le coulissement sur toute la course (`350 mm`) sans aucun point dur.
4. **Pose et réglage de la façade en applique (`D1`) :**
   - Positionner 2 cales d'épaisseur de **`3,0 mm`** sur le haut de `D1` (maintien provisoire au ruban double-face sur `D2`).
   - Aligner les bords gauche/droit de `D1` parfaitement affleurants aux faces externes de `D6G/D6D` et à `3,0 mm` sous le plateau `A1`, ouvrir délicatement le tiroir et brider `D1` contre `D2` avec 2 serre-joints.
   - Visser les 4 vis `Ø4 × 25 mm` à rondelle depuis l'intérieur de `D2` à travers les trous `Ø6 mm` (`J35`), affiner le parallélisme du jeu de `3 mm`, puis percer `D1 + D2` pour installer la poignée (`M4 × 35 mm`).

### Étape 5 : Montage du Surmeuble 3 Cases (`B1–B9`) & Assemblage Final
1. Assembler l'empilage droit (`B4 + B7 + B8 + B5`), puis raccorder `B3`, `B2`, **les deux séparations `B6a` et `B6b`** (`J20a/b, J21a/b`) et coiffer avec `B1`.
2. Contrôler les diagonales du caisson supérieur `1500 × 250 mm` (`±0,5 mm`), encoller la feuillure `4 × 8 mm` ainsi que les chants arrière de `B6a/B6b`, poser le fond **`B9` (`1485 × 235 × 4 mm`, décor vers l'avant)** et pointer/visser tous les `~100 mm` + 3 fixations dans chaque séparation.
3. Assembler le surmeuble B sur le meuble bas A via `J12, J13, J14` (arrière affleurant sur toute la largeur de `1500 mm`).
4. Poser les 6 patins de sol sous `A2, A3, A6` et fixer les **3 équerres anti-basculement `40 × 40 mm`** sur le dessus de `B1` (`X = 180, 750, 1320 mm`).

---

## 9. Ergonomie, Charges Admissibles & Liste de Contrôle Qualité (CQ)

- **Compatibilité matériel informatique :** L'espace écrans de `1230 × 400 mm` accueille aisément deux écrans `24"` ou un écran ultra-large `34"` (vérifier la hauteur des pieds d'écrans `27"+` qui dépassent parfois `420 mm`). La niche UC (`225 × 415 mm`) convient aux boîtiers Mini-ITX, Micro-ATX et moyen-tour compacts (vérifier avant débit si la tour ATX dépasse `415 mm` de haut).
- **Charges statiques recommandées (`15 mm` / `18 mm`) :** Plateau `A1` : `40 kg / 55 kg` ; Tiroir (`350 mm` billes) : `15–20 kg` répartis ; Niche UC `A8` : `25 kg` ; Tablette sup. `B5` : `15 kg / 25 kg` répartis sur les 3 cases ; Petites tablettes `B7/B8` : `5 kg` chacune.
- **Sécurité :** Ancrer impérativement les **3 équerres murales** de `B1` dans le mur (chevilles adaptées au support) avant de charger le surmeuble.

### Fiche de Contrôle Qualité (CQ) Fin de Chantier
- [ ] Toutes les 26 pièces débitées à `±0,5 mm` ; `B6a/B6b` recoupées à `146 mm` ; `D1` à `102 mm`.
- [ ] Feuillures arrière de `B2`/`B3` proprement arrêtées à `Z = 1157 mm` ; rainures tiroir `4 × 8 mm` à `8 mm` du bas.
- [ ] Parements sans éclats de mélaminé ; chants visibles plaqués/affleurés ; chants bas au sol étanchéifiés.
- [ ] Zéro traversée ni cloquage de tourillons ou de vis (vis `12 mm` max sur coulisses en `15 mm`).
- [ ] Joues `D6G/D6D` parallèles à `±0,5 mm` (`650 mm` en `15 mm` / `644 mm` en `18 mm`) ; coulissement fluide sur `350 mm`.
- [ ] Façade `D1` affleurante au plateau `A1` avec jeu d'ombre régulier de `3,0 mm` sur `680 mm`.
- [ ] Fond `B9` collé et fixé sur le pourtour + `B6a/B6b` ; 6 patins posés ; 3 équerres murales + chevilles fournies.

---

## Annexe A : Liste de Débit Alternative en `18 mm` (Recommandée pour Largeur `1500 mm`)

Construire ce bureau de `1500 mm` en panneau **`18 mm`** (PPM, MDF plaqué chêne ou CP bouleau) augmente la rigidité en flexion de **`+73 %`** (`(18/15)³ = 1,728×`) tout en conservant **strictement le même encombrement `1500 × 450 × 1400 mm`**, la hauteur bureau `750 mm`, la niche UC `225 × 415 mm` et le **même plan de découpe sur 1,5 à 2 panneaux** (Planche 3) !

### Cotes Intérieures Ajustées (Construction `18 mm`)
- **3 Cases supérieures :** `476,0 L × 220 H × 146 P mm` (×3) | **Passage jambes / Écrans :** `1221 L × 394 H mm`
- **Niche tour PC :** `225 L × 415 H mm` *(inchangée)* | **Niche ouverte intermédiaire :** `289 H mm` | **Petites cases (×2) :** `225 L × 179 H mm`
- **Tiroir :** Façade `D1` = `680 × 102 mm` (`X = 288,5..968,5`, hauteur genoux = `627 mm`) ; Lumière entre joues = **`644 mm`** ; Caisson ext. = **`618 × 350 × 80 mm`** ; Intérieur utile = `582 L × 314 P × 68 H mm`.

### Débit Ajusté `18 mm` (Modifications par rapport au `15 mm` en **Gras**)

| Repère | Désignation | Qté | Longueur `L` (Fil) | Largeur `l` | Ép. `E` | Note d'usinage / montage (`18 mm`) |
|:---:|---|:---:|---:|---:|---:|---|
| `A1` | Plateau de bureau | 1 | **`1257 mm`** | `450 mm` | `18 mm` | Perçage face `12 mm` / chant `18,5 mm` |
| `A2` | Montant latéral gauche | 1 | **`732 mm`** | `450 mm` | `18 mm` | Axe `X = 9 mm` |
| `A3` | Montant intermédiaire | 1 | **`732 mm`** | `450 mm` | `18 mm` | `X = 1239..1257` |
| `A4` | Bandeau arrière sup. | 1 | **`1221 mm`** | `150 mm` | `18 mm` | Retrait `35 mm` (`P = 35..53`) |
| `A5` | Traverse basse arrière | 1 | **`1221 mm`** | `150 mm` | `18 mm` | Bas à `Z = 60 mm` |
| `A6` | Côté bas droit | 1 | **`443 mm`** | `450 mm` | `18 mm` | Conserve `415 mm` de hauteur UC |
| `A7` | Dessus de niche UC | 1 | **`243 mm`** | `450 mm` | `18 mm` | Face haute à `Z = 461 mm` |
| `A8` | Fond de niche UC | 1 | `225 mm` | `450 mm` | `18 mm` | `Z = 10..28 mm` |
| `B1` | Dessus de surmeuble | 1 | `1500 mm` | `150 mm` | `18 mm` | Feuillure arrière `4 × 8 mm` |
| `B2` | Montant haut gauche | 1 | **`632 mm`** | `150 mm` | `18 mm` | Feuillure arrêtée `Z = 1153..1382` |
| `B3` | Montant haut droit | 1 | **`921 mm`** | `150 mm` | `18 mm` | Feuillure arrêtée `Z = 1153..1382` |
| `B4` | Montant intérieur haut | 1 | **`394 mm`** | `150 mm` | `18 mm` | Conserver le décalage `J14`/`J22` |
| `B5` | Tablette principale sup. | 1 | **`1464 mm`** | `150 mm` | `18 mm` | `Z = 1144..1162` ; feuillure arrière `4 × 8 mm` |
| `B6a, B6b` | Séparations sup. (×2) | 2 | `220 mm` | `146 mm` | `18 mm` | `X = 494..512` & `X = 988..1006` |
| `B7, B8` | Petites tablettes (×2) | 2 | `225 mm` | `150 mm` | `18 mm` | `B8` `Z = 750..768` ; `B7` `Z = 947..965` |
| `B9` | Fond cases supérieures | 1 | **`1479 mm`** | `235 mm` | `4 mm` | HDF / CP `4 mm` en feuillure `4 × 8 mm` |
| `D1` | Façade tiroir applique | 1 | `680 mm` | `102 mm` | `18 mm` | `Z = 627..729` ; vis de réglage `Ø4 × 30 mm` (`J35`) |
| `D2, D4` | Contre-façade & Dos (×2) | 2 | **`582 mm`** | `80 mm` | `18 mm` | Rainure `4 × 8 mm` à `8 mm` du bas |
| `D3G, D3D` | Côtés caisson tiroir (×2) | 2 | `350 mm` | `80 mm` | `18 mm` | Larg. ext. caisson = **`618 mm`** (`644 − 26 mm`) |
| `D5` | Fond de tiroir | 1 | **`596 mm`** | **`328 mm`** | `4 mm` | HDF / CP `4 mm` en rainures |
| `D6G, D6D` | Joues suspension (×2) | 2 | **`379 mm`** | `105 mm` | `18 mm` | `P = 53..432` ; vis coulisses jusqu'à `Ø4 × 15 mm` OK ! |
