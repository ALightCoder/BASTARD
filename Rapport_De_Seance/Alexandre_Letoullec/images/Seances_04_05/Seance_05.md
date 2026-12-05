# Drone suiveur de cible — Rapport de séance 05 : réplique exacte du châssis (partie 2/2) et début de la monocoque

**Projet ROB Drone** · ROB3, Polytech Nice Sophia · Séance 05 · durée : 4 h
<!-- Ajoute la date de la séance ici, ex. : · Séance du 4 décembre 2026 -->

![Monocoque V1 montée sur le châssis](images/seance_05/monocoque_v1_rendu.png)

## Objectifs de la séance

1. Terminer la **réplique exacte du Mark4 V2 7″** sur Fusion 360 : intégrer les mesures au pied à coulisse et recaler le modèle sur les photos de **mon** châssis (2 h 30).
2. Commencer la conception de la **monocoque** qui protégera l'électronique (1 h 30).

---

# Partie A — Réplique exacte du châssis

## Étape 1 — Intégrer les mesures au pied à coulisse

J'ai fait les mesures repérées sur les photos annotées en fin de séance 04 :

| Repère | Mesure | Valeur supposée avant | Valeur mesurée |
| --- | --- | --- | --- |
| A | entraxe moteurs avant-arrière | 194 mm | **193 mm** |
| B | entraxe moteurs gauche-droite | 223 mm | **231 mm** |
| C | longueur d'une entretoise | 35 mm | **35 mm** |
| D1 | épaisseur de la plaque du haut | 2 mm | **1 mm** |
| D2 | épaisseur de la plaque du bas | 3 mm | **3 mm** |
| D3 | épaisseur des bras | 6 mm | **6 mm** |
| D4 | épaisseur de la petite plaque | 3 mm | **3 mm** |

L'entraxe diagonal passe de 295 à **301 mm**, ce qui correspond mieux à mes photos. Il a suffi de changer ces valeurs en haut du script, puis de le relancer.

**Remarque :** B mesure 231 mm alors que la fiche du vendeur annonce 223 mm. J'ai gardé ma mesure, puisque c'est mon châssis qu'on modélise.

## Étape 2 — Corriger la position des bras

En comparant le modèle à mes photos, j'ai vu que **les bras n'étaient pas centrés** sur les plaques. Pour mesurer le décalage, j'ai **redressé** la photo prise de dessous :

- je repère les centres des 4 moteurs sur la photo ;
- je calcule l'**homographie** (transformation de perspective) qui envoie ces 4 points sur leurs vraies positions (231 × 193 mm) ;
- la photo devient une vue parfaitement de dessus, à l'échelle **4 pixels par mm**, sur laquelle je superpose les contours du modèle.

![Avant / après recalage](images/seance_05/avant_apres_recalage.jpg)

*Rouge : plaque du bas · vert : petite plaque · bleu : bras.*

**Constat :** sur la photo de la notice, la plaque du bas est asymétrique (85 mm devant les bras, 120 mm derrière). Sur mon châssis, elle est **centrée** : environ 101 mm de chaque côté. J'ai gardé la zone centrale où les bras sont serrés, avec ses trous alignés sur ceux de la petite plaque, et j'ai **avancé les extrémités de 17,5 mm**. Après correction, les vis du bout des plaques tombent exactement sur celles de la photo.

## Étape 3 — Reprendre les trous d'après mes photos

Les découpes de mon châssis ne sont pas toutes identiques à celles de la notice. J'ai donc relevé les trous **directement sur mes photos redressées** :

- **Plaque du bas** : visible sur la photo de dessous, autour de la petite plaque.
- **Plaque du haut** : visible sur la photo de dessus. Elle est plus proche de l'appareil photo que les bras (environ 45 mm), donc elle paraît **environ 15 % plus grande**. J'ai calculé une deuxième homographie, propre à la hauteur de cette plaque, à partir de ses 8 vis d'entretoise.
- **Petite plaque** : ses 16 trous ont été relevés et rendus symétriques. Les trous des plaques du bas et du haut qui reçoivent les mêmes vis ont été alignés dessus. Les 8 entretoises sont maintenant parfaitement symétriques.
- **Légère inclinaison corrigée** : les pièces de la photo de la notice étaient inclinées d'environ 1,5°. J'ai redressé leur axe et rendu les contours symétriques gauche-droite.

![Vérification : contours du modèle sur mes photos redressées](images/seance_05/verification_photo_vs_modele.jpg)

*À gauche : vue de dessous (plaque du bas + petite plaque). À droite : vue de dessus (plaque du haut + patch batterie). Jaune : trous et découpes du modèle.*

**Ce qui vient encore de la notice :** les découpes cachées sous la petite plaque et sous le patch batterie, invisibles sur les photos.

## Résultat : la réplique finale

![Version finale de la réplique](images/seance_05/version_finale_apercu.png)

| Pièce | Dimensions principales |
| --- | --- |
| Plaque du bas | 202 mm de long, 3 mm d'épaisseur |
| Plaque du haut | 198 mm de long, 1 mm d'épaisseur |
| Bras | 6 mm d'épaisseur, moteurs sur un rectangle de 231 × 193 mm |
| Entretoises | 8, hexagonales, 35 mm |
| Patch batterie | 66 × 27 mm, centré |

Le script Fusion 360 et le fichier STEP correspondant sont dans le dossier [`fichiers/`](fichiers/). Le flanc caméra et la pièce TPU n'ont volontairement pas été modélisés.

---

# Partie B — Début de la monocoque

## Cahier des charges

- **Deux pièces** qui s'assemblent : une coque **au-dessus** du châssis et une **en dessous**.
- Elle doit **porter les composants que le châssis ne peut pas accueillir** : le RDK X5 (89 × 60 mm, trop large pour les plaques de 33 mm), la batterie 6S et le GPS.
- Elle doit **descendre sur les bras pour cacher les fils** des moteurs.
- Elle doit avoir une **forme de goutte**, avec des **ailerons** entre les bras et la goutte pour casser l'air.

## Étape 4 — Explorer les formes possibles (3 séries de 20 schémas)

Pour ne pas partir trop vite sur une idée, j'ai fait générer **20 schémas grossiers** d'interprétations différentes du cahier des charges. Chaque schéma est dessiné à l'échelle, sur la géométrie réelle de mon châssis, avec les hélices 7″ en pointillés. Après chaque série, j'ai précisé ce que je voulais.

**Série 1 — goutte couchée** (pointe vers l'arrière) : ce n'était pas l'idée, je voulais la goutte à la verticale.

![Série 1](images/seance_05/serie1_goutte_couchee.png)

**Série 2 — goutte verticale** (gros bout en haut, pointe en bas), avec des variantes sur les proportions, la place de la batterie et la forme des ailerons :

![Série 2](images/seance_05/serie2_goutte_verticale.png)

**Série 3 — style « drone de vitesse »**, inspiré d'une photo de drone de record : corps long, bras carénés, nacelles moteurs.

![Série 3](images/seance_05/serie3_style_vitesse.png)

## Étape 5 — Choix de la forme

J'ai finalement retenu : **une goutte d'eau, avec une grande partie supérieure et une petite partie inférieure, les moteurs au tiers du bas, et les ailerons au-dessus des bras.**

## Étape 6 — Première version 3D (V1)

![Plan coté de la monocoque V1](images/seance_05/monocoque_v1_plan.png)

**Construction du modèle** (script CadQuery, exporté en STEP pour Fusion 360) :

1. **Profil de goutte** : un dôme elliptique en haut et une pointe en bas. J'en fais un volume de révolution, que j'étire ensuite pour obtenir une section ovale de 130 × 190 mm.
2. **Coque creuse** : on retire au volume plein une goutte plus petite de 1,6 mm.
3. **Jonction dans le plan des bras** (z = 6 mm) : la coque haute fait 144 mm de haut, la coque basse 66 mm. Les moteurs sont donc bien **au tiers du bas** (66 / 210).
4. **Passages** : les contours réels des bras et des plaques (+ 0,6 à 0,8 mm de jeu) sont retirés de la coque. Les bras et les plaques passent ainsi à travers.
5. **4 ailerons** de 2,5 mm d'épaisseur, posés sur les bras et fusionnés à la coque haute. Ils vont du dôme jusqu'à 30 mm des moteurs, et leur hauteur passe de 22 à 8 mm pour rester **sous le plan des hélices**.

**Vérifications calculées :**

| Vérification | Résultat |
| --- | --- |
| RDK X5, batterie 6S et GPS tiennent dans le dôme (paroi + 1 mm de marge) | ✅ |
| Distance entre la coque et le bout des pales | **5 mm** (juste) |
| Surface des hélices masquée par le dôme | environ 3 % |
| Masse en PETG (paroi 1,6 mm) | coque haute ≈ 122 g, coque basse ≈ 15 g |

---

## Bilan de la séance

- ✅ **Réplique exacte terminée** : mesures intégrées, bras recentrés, trous relevés sur mes photos, modèle vérifié en le superposant aux photos.
- ✅ **Forme de la monocoque choisie** après 3 séries de 20 concepts.
- ✅ **Monocoque V1 modélisée** : 2 coques en STEP, compatibles avec Fusion 360.

**Ce que j'ai appris :**

- une photo prise d'en haut n'est pas une vue à l'échelle : il faut la **redresser** (homographie). Les pièces plus proches de l'objectif paraissent plus grandes (+15 % pour la plaque du haut) ;
- en conception, **explorer beaucoup d'idées grossières avant d'en développer une** permet de préciser ce qu'on veut vraiment.

## Prochaine séance

- Ajouter les **fixations** de la monocoque (pattes vissées sur les vis d'entretoises).
- Ajouter une **trappe** pour changer la batterie sans retirer le dôme.
- **Alléger** : paroi plus fine ou LW-PLA (objectif : moins de 60 g).
- Augmenter la **marge avec les hélices** (au moins 10 mm), éventuellement avec un dôme plus étroit et plus haut.
- Imprimer un premier prototype et l'essayer sur le châssis.

📁 **Fichiers de la séance**

| Fichier | Contenu |
| --- | --- |
| [`fichiers/fusion360/Mark4_V2_7pouces.py`](fichiers/fusion360/Mark4_V2_7pouces.py) | script Fusion 360 de la réplique |
| [`fichiers/cao/Mark4_V2_7pouces.step`](fichiers/cao/Mark4_V2_7pouces.step) | réplique du châssis (STEP) |
| [`fichiers/cao/Coque_haute.step`](fichiers/cao/Coque_haute.step) · [`Coque_basse.step`](fichiers/cao/Coque_basse.step) | monocoque V1 |
| [`fichiers/cao/Assemblage_chassis_coques.step`](fichiers/cao/Assemblage_chassis_coques.step) | châssis et monocoque assemblés |
