# Drone suiveur de cible — Rapport de séance 08 : monocoque « drone de vitesse », mesures du châssis et capot amovible

**Projet ROB Drone** · ROB3, Polytech Nice Sophia · Séance 08 · Séance du 11 décembre 2026 · durée : 4 h

![Monocoque V3 : capot amovible, ailerons et 4 vis](images/seance_08/monocoque_v3_rendu.jpg)

## Objectifs de la séance

1. Refaire la monocoque dans le style d'un **drone de vitesse** : un long fuselage, des bras carénés jusqu'au bout et des nacelles sous les moteurs (**V2**).
2. Remplacer les cotes estimées par de **vraies mesures** de mon châssis et les valeurs des fiches techniques des composants.
3. Revoir la forme avant de remodéliser : **ailerons** entre les bras et le dôme, **capot amovible vissé** (**V3**).

## Outils

| Outil | Utilisation |
| --- | --- |
| CadQuery (Python) | modélisation de la monocoque par script, export STEP |
| Matplotlib, Pillow | rendus de contrôle, schémas et photos annotées |
| Pied à coulisse, réglet | mesures du châssis, des moteurs et des hélices |
| Fiches techniques (iFlight, D-Robotics, Holybro, RadioMaster, Axisflying, Waveshare) | dimensions des composants |
| Fusion 360 | ouverture et assemblage des fichiers STEP |
| Assistant IA (Claude) | aide à l'écriture des scripts et à la recherche des fiches |

---

# Partie A — Monocoque V2 « drone de vitesse »

## Étape 1 — Nouvelle forme

La V1 (séance 05) était une goutte posée sur le châssis, avec de petits ailerons. Je me suis inspiré d'une photo de drone de vitesse : **un long fuselage, des bras entièrement carénés et une nacelle au bout de chaque bras**.

Différence importante : sur le drone de la photo, les moteurs sont sous les bras. Sur le mien, ils sont **au-dessus** (« inversés »). Les nacelles vont donc **sous les moteurs**, du côté opposé aux hélices. J'ai aussi demandé que **les deux bouts du châssis** (avant et arrière) soient carénés de la même façon que les bras.

## Étape 2 — Construction du modèle

1. **Fuselage** : un profil de goutte verticale (gros bout en haut, pointe en bas) tourné autour de l'axe vertical, puis étiré de 25 % vers l'avant pour obtenir une section ovale.
2. **Carénages des bras** : chaque bras est entouré d'une suite de sections en **profil d'aile symétrique** (type NACA 00xx), bord d'attaque en haut. Elles sont reliées par un lissage (*loft*) avec des courbes lisses (splines).
3. **Nacelles** : un volume de révolution sous chaque moteur, qui prolonge le carénage du bras.
4. **Carénages des bouts** : des sections en **superellipse** (une forme entre l'ellipse et le rectangle), qui s'affinent jusqu'au bout des plaques. Une **fenêtre** est ouverte à l'avant pour la caméra.
5. **Coque creuse** : on retire au volume plein le même volume rétréci de **1,6 mm** (épaisseur de paroi).
6. **Passages** : les contours des bras et des plaques (+ 0,6 à 0,8 mm de jeu) sont retirés. La coque est coupée en deux au **plan des bras** (z = 6 mm) pour pouvoir l'enfiler autour du châssis.

![Monocoque V2](images/seance_08/monocoque_v2_rendu.jpg)

*Bleu : coque haute · orange : coque basse · gris clair : cônes d'hélice (option) · jaune (coupe) : batterie, RDK X5, GPS.*

**Problème rencontré :** la coque basse sortait en **5 morceaux séparés**. Les nacelles touchaient le bout des carénages en un seul point (contact tangent) au lieu de s'y fondre. J'ai ajouté deux sections au bout de chaque carénage pour qu'il entre dans la nacelle. Chaque coque est redevenue un seul solide valide.

**Vérifications de la V2 :**

| Vérification | Résultat |
| --- | --- |
| Écart fuselage – bout des pales | 9,8 mm |
| Écart carénage de bras – dessous des pales | 5,0 mm |
| Écart carénage avant – pales | **3,1 mm** (trop juste) |
| Masse en PETG (paroi 1,6 mm) | coque haute ≈ 238 g, coque basse ≈ 137 g : **trop lourd** |

Plusieurs cotes étaient encore estimées sur photo. Avant d'aller plus loin, il fallait **mesurer**.

---

# Partie B — Mesures du châssis et des composants

## Étape 3 — Tableau de mesures avec photos annotées

J'ai fait un tableau de toutes les cotes dont la monocoque a besoin. Chaque cote est repérée par une flèche sur une photo de mon châssis. Les cotes importantes déjà connues ont été remesurées pour vérification.

![Mesures repérées sur la vue de dessus](images/seance_08/mesures_dessus.jpg)

![Mesures repérées sur la vue de côté](images/seance_08/mesures_cote.jpg)

![Schéma moteur et hélice](images/seance_08/mesures_moteur_helice.jpg)

**Nouvelles mesures :**

| Repère | Mesure | Estimation avant | Mesuré |
| --- | --- | --- | --- |
| G1 / G2 | jour entre le bout d'une pale et la plaque du haut (avant / arrière) | ≈ 5 / ≈ 9 mm | **11 / 11 mm** |
| M1 | hauteur du moteur, du dessus du bras au haut de la cloche | 35,7 mm (fiche, axe compris) | **21 mm** |
| M2 | diamètre de la cloche | 33,6 mm (fiche) | **34 mm** |
| M3 | du dessus du bras au milieu de l'hélice | 32 mm | **32 mm** |
| M4 | hauteur de l'écrou au-dessus de l'hélice | 7 mm | **11 mm** |
| W1 / W2 | largeur d'un bras (à la sortie des plaques / à mi-longueur) | 26 / 19 mm | **12 / 11 mm** |
| W3 | largeur du bout de bras, sous le moteur | 34 mm | **22 mm** |
| E1 / E2 | largeur du bout avant / arrière de la plaque du haut | 42 / 31 mm | **41,5 / 25 mm** |
| E3 / E4 | largeur du bout avant / arrière de la plaque du bas | 41 / 30 mm | **41 / 31 mm** |
| V1 / V2 | têtes de vis sous la petite plaque / au-dessus de la plaque du haut | 3 / 3 mm | **2 / 2 mm** |
| F1 / F2 | largeur extérieure des flancs caméra / hauteur au-dessus de la plaque du bas | inconnues | **29 / 35 mm** |
| Caméra | carte + objectif | 25 × 24 mm | **25 × 24 × 19 mm** |

**Cotes revérifiées :**

| Repère | Mesure | Valeur de la séance 05 | Mesuré |
| --- | --- | --- | --- |
| A | entraxe des moteurs avant-arrière | 193 mm | **196 mm** |
| B | entraxe des moteurs gauche-droite | 231 mm | **230 mm** |
| C | longueur d'une entretoise | 35 mm | **35 mm** |
| D1 | épaisseur de la plaque du haut | 1 mm | **2 mm** |
| D2 / D3 / D4 | plaque du bas / bras / petite plaque | 3 / 6 / 3 mm | **3 / 6 / 3 mm** |
| L1 | longueur de la plaque du bas | 202 mm | **207 mm** |
| L2 | longueur de la plaque du haut | 198 mm | **202 mm** |
| H | diamètre des hélices | 177,8 mm (7″) | **177 mm** |

**Remarque :** les bras sont beaucoup plus fins que prévu (12 mm au lieu de 26). Les carénages de bras peuvent donc être plus fins. Il n'y aura **pas de patins** sous les bras : je les ai retirés du tableau.

## Étape 4 — Dimensions des composants (fiches techniques)

Pour les composants, je n'ai pas eu besoin de mesurer : les valeurs viennent des fiches des fabricants.

| Composant | Dimensions retenues | Source |
| --- | --- | --- |
| Batterie iFlight Fullsend 6S 3300 | 141 × 44 × 37 mm, 442 g | fiche iFlight |
| Câble XT60 de la batterie | ≈ 110 mm + prise ≈ 24 mm | **estimé sur photo** |
| RDK X5 (avec dissipateur) | 85 × 56 × 20 mm | fiche D-Robotics |
| GPS Holybro Micro M10 (avec boîtier) | 34 × 28 × 11 mm, 16 g | fiche Holybro |
| Récepteur RadioMaster RP3 | 22 × 13 × 4 mm, 2 antennes en T de 65 mm | fiche RadioMaster |
| Moteur Axisflying Ai2807 | Ø33,6 × 35,7 mm | fiche Axisflying |
| Caméra IMX219 | carte 25 × 24 mm, objectif 6,5 × 6,5 mm | fiche Waveshare |

---

# Partie C — Revue de la forme avant de remodéliser

## Étape 5 — Ajouter des arêtes entre les bras et le dôme

Sur un rendu de la V2, j'ai dessiné ce que je voulais : des **arêtes (ailerons)** qui montent des bras jusqu'au haut du dôme, et d'autres entre les bouts du châssis et le dôme.

![Mon croquis sur le rendu de la V2](images/seance_08/croquis_aretes.jpg)

**Problème : les hélices.** Les pales tournent dans une bande de 37 à 45 mm de haut, sur un rayon de 88,5 mm autour de chaque moteur. Dans l'axe d'un bras, seuls les **63 premiers millimètres** depuis le centre sont hors de portée des pales. Une arête qui monte en diagonale vers le dôme serait donc **coupée par les pales**.

Deux solutions ont été comparées :

- **Variante A** : arête continue, avec un **passage étroit au ras du fuselage** à la hauteur des pales. En dessous, une arête basse sur le bras ; au-dessus, un grand aileron sur le dôme.
- **Variante B** : un aileron fin collé au dôme, qui ne dépasse jamais au-dessus des pales, et la même arête basse sur le bras.

Dans l'axe avant-arrière du drone, les hélices passent à **26 mm de chaque côté** : les **quilles** avant et arrière peuvent suivre mon croquis sans problème.

![Revue des arêtes : mon croquis, variantes A et B, quilles, vue de dessus](images/seance_08/revue_aretes.jpg)

*Bande rouge : plan balayé par les hélices. Vert : arêtes.*

**Choix : variante A.**

## Étape 6 — Capot amovible vissé dans les arêtes

Je voulais aussi pouvoir **ouvrir le haut de la monocoque** (pour la batterie) et utiliser les arêtes pour fixer le capot avec des vis. Sur le schéma de la variante A, j'ai tracé la ligne de coupe et les vis :

![Mon croquis : coupe du capot et vis dans les arêtes](images/seance_08/croquis_capot_variante_A.jpg)

La monocoque passe donc à **3 pièces** :

1. le **capot** (au-dessus de z ≈ 105 mm), amovible ;
2. la **coque haute** (entre le plan des bras et la coupe du capot) ;
3. la **coque basse** (sous le plan des bras). La coupe au plan des bras reste obligatoire pour enfiler la coque autour du châssis.

![Principe : 3 pièces (première idée de vis, verticale)](images/seance_08/capot_principe.jpg)

*Première idée : une vis verticale dans l'arête. Je ne l'ai pas gardée.*

**Choix final de la fixation :**

- **4 vis M3**, une par aileron de bras ;
- vis **horizontale, en travers de l'aileron** : la tête est sur le côté, on serre à la clé Allen sans avoir à passer par le dessus ;
- de l'autre côté, un **insert laiton M3** posé à chaud dans la coque haute.

---

# Partie D — Monocoque V3

## Étape 7 — Mise à jour avec les mesures

- Moteurs placés sur un rectangle de **230 × 196 mm**.
- Hélices de **177 mm**, plan des pales entre 37 et 45 mm.
- Carénages de bras amincis (bras de 11–12 mm).
- Plaques de 207 et 202 mm ; plaque du haut de 2 mm.
- Moteurs de Ø34 × 21 mm.
- Composants : batterie 141 × 44 × 37, RDK X5 85 × 56 × 20, GPS 34 × 28 × 11.
- Le carénage avant est **pincé légèrement** à la hauteur des pales pour gagner de la marge.

## Étape 8 — Ailerons, quilles et fixation du capot

1. **Ailerons (variante A)** : une plaque de 3 mm d'épaisseur dans l'axe de chaque bras. Son profil passe à **moins de 59,6 mm** du centre dans la bande des pales (qui commencent à 62,6 mm). Les parties à l'intérieur de la coque sont retirées en même temps que l'intérieur du fuselage.
2. **Quilles** : la même plaque de 3 mm, dans l'axe avant-arrière, devant et derrière le fuselage.
3. **Coupe en 3 pièces** à z = 6 mm et z = 105 mm.
4. **Languette** : sur chaque aileron, le capot descend de 19 mm le long d'un côté de l'aileron (3 mm d'épaisseur), avec un trou de Ø3,4 mm.
5. **Bossage** : de l'autre côté, la coque haute porte un renfort de Ø11 mm avec un trou de Ø4 × 6 mm pour l'**insert laiton**. Une vis **M3 × 8** suffit.
6. **Lèvre de centrage** : un anneau de 6 mm dépasse du haut de la coque haute et entre dans le capot avec **0,2 mm de jeu**.

![Zoom sur une fixation : montée et capot soulevé](images/seance_08/zoom_fixation.jpg)

## Problèmes rencontrés

| Problème | Cause | Solution |
| --- | --- | --- |
| La fusion d'une quille avec le fuselage donnait un volume **nul** | la surface du fuselage, déformée par l'étirement non uniforme (+25 %), faisait échouer le calcul booléen | fuselage refait en **lissage d’une vingtaine d’ellipses** empilées, sans déformation |
| Le pied des quilles touchait le haut des carénages avant et arrière sans s'y fondre | contact tangent, comme pour les nacelles de la V2 | pied de la quille descendu de 6 mm **dans** le carénage |
| Après l'ajout du jeu de 0,2 mm, la lèvre de centrage n'était plus reliée à la coque | elle ne touchait plus la paroi | lèvre en deux bandes : soudée à la paroi en dessous de la coupe, avec du jeu au-dessus |

## Résultat et vérifications

| Vérification | Résultat |
| --- | --- |
| Pièces | capot, coque haute, coque basse : **chacune un seul solide valide** |
| Batterie, RDK X5, GPS dans le fuselage | ✅ |
| Écart fuselage – bout des pales | **10,8 mm** |
| Écart carénage de bras – dessous des pales | **6,0 mm** |
| Écart carénage avant / arrière – pales | **5,0 / 6,6 mm** (3,1 / 6,5 en V2) |
| Masse en PETG (paroi 1,6 mm) | capot ≈ 126 g, coque haute ≈ 174 g, coque basse ≈ 145 g : **≈ 445 g** |
| Masse en LW-PLA | **≈ 210 g** |

La V3 est encore plus lourde que la V2 (ailerons, quilles, languettes). Il faudra alléger.

**Ouverture dans Fusion 360 :** les trois pièces sont dans le même repère que le châssis. Insérées dans la même conception sans les déplacer, elles se placent directement au bon endroit, sans liaison à créer.

## Point découvert en fin de séance : les flancs caméra

En vérifiant le modèle, je me suis aperçu que **les flancs caméra ne sont pas dans le châssis simplifié** utilisé pour les vérifications. Ils n'avaient déjà pas été modélisés dans la réplique de la séance 04. Les largeurs mesurées des bouts de plaques (E1 à E4) n'ont pas non plus été reprises : l'avant et l'arrière des plaques sont modélisés identiques.

Or les flancs **dépassent devant la plaque du haut**. Sur la photo de dessus, j'estime ce dépassement à environ 6 mm :

![Dépassement des flancs caméra devant la plaque du haut](images/seance_08/flancs_camera_depassement.jpg)

Conséquence : à l'avant, il ne resterait qu'environ **1 mm** entre les flancs et l'intérieur du carénage. Les coins de la plaque du bas (41 mm de large) risquent de **toucher**. **La V3 ne doit pas être imprimée telle quelle.**

---

## Bilan de la séance

- ✅ **Monocoque V2** « drone de vitesse » modélisée : fuselage, bras carénés, nacelles sous les moteurs, bouts du châssis carénés.
- ✅ **Toutes les cotes mesurées** sur mon châssis, et dimensions des composants récupérées sur les fiches.
- ✅ **Forme revue** : ailerons variante A, quilles, capot amovible fixé par 4 vis M3 en travers des ailerons.
- ✅ **Monocoque V3** modélisée en 3 pièces STEP.
- ⚠️ Flancs caméra et largeurs des bouts de plaques à intégrer avant l'impression.
- ⚠️ Masse trop élevée (≈ 445 g en PETG).

**Ce que j'ai appris :**

- **mesurer avant de modéliser** : plusieurs cotes estimées sur photo étaient fausses du simple au double (largeur des bras : 26 mm estimés, 12 mm réels) ;
- en CAO par booléens, un **contact tangent** entre deux volumes (deux surfaces qui se touchent sans se croiser) fait souvent échouer la fusion : il faut que les pièces **s'interpénètrent franchement** ;
- une forme **déformée par une mise à l'échelle non uniforme** peut donner des surfaces difficiles à calculer ; mieux vaut construire directement la bonne forme ;
- les hélices imposent une **zone interdite** : toute forme qui monte vers le dôme doit passer au ras du fuselage dans la bande des pales.

## Prochaine séance

- **Mesurer le dépassement des flancs caméra** devant la plaque du haut (≈ 6 mm estimés) et les ajouter au châssis simplifié.
- Reprendre les **largeurs réelles des bouts de plaques** (E1 à E4) : nez un peu plus large, arrière plus fin.
- **Alléger** : paroi de 1,2 mm et/ou LW-PLA (objectif : moins de 200 g).
- Ajouter les **fixations** de la coque sur les entretoises et des **congés** entre carénages et fuselage.
- Imprimer un **morceau test** (nez + une fixation de capot) pour vérifier les jeux et la vis avant d'imprimer toute la coque.

📁 **Fichiers de la séance**

| Fichier | Contenu |
| --- | --- |
| [`fichiers/cadquery/coque_v2.py`](fichiers/cadquery/coque_v2.py) | script de la monocoque V2 |
| [`fichiers/cadquery/coque_v3.py`](fichiers/cadquery/coque_v3.py) | script de la monocoque V3 (ailerons, quilles, capot, vis) |
| [`fichiers/cadquery/rendu_v3.py`](fichiers/cadquery/rendu_v3.py) | rendus de contrôle de la V3 |
| [`fichiers/cadquery/revue_aretes.py`](fichiers/cadquery/revue_aretes.py) | planche de comparaison des variantes d'arêtes |
| [`fichiers/cao/monocoque_v3/Capot_V3.step`](fichiers/cao/monocoque_v3/Capot_V3.step) | capot amovible |
| [`fichiers/cao/monocoque_v3/Coque_haute_V3.step`](fichiers/cao/monocoque_v3/Coque_haute_V3.step) | coque haute |
| [`fichiers/cao/monocoque_v3/Coque_basse_V3.step`](fichiers/cao/monocoque_v3/Coque_basse_V3.step) | coque basse |
| [`fichiers/cao/monocoque_v3/Vis_M3_x4_apercu.step`](fichiers/cao/monocoque_v3/Vis_M3_x4_apercu.step) | les 4 vis M3, pour l'aperçu |
