# Drone suiveur de cible — Rapport de séance 04 : réplique du châssis sur Fusion 360 (partie 1/2)

**Projet ROB Drone** · ROB3, Polytech Nice Sophia · Séance 04 · durée : 4 h
<!-- Ajoute la date de la séance ici, ex. : · Séance du 3 décembre 2026 -->

![Première version du châssis Mark4 V2 7″ modélisé](images/seance_04/version1_apercu.png)

## Objectif de la séance

Le châssis **Mark4 V2 7″** est assemblé (séance 03). Pour concevoir les pièces qui viendront dessus (supports, carénage, monocoque), il me faut une **réplique exacte du châssis dans Fusion 360**, à la bonne échelle et avec les bons trous.

Le fabricant ne fournit pas de fichier CAO. J'ai donc reconstruit la géométrie à partir de la notice et de photos de mon châssis. Au lieu de tout dessiner à la main, j'ai écrit un **script Python pour Fusion 360** qui construit le modèle automatiquement. Comme ça, si une cote change, il suffit de modifier un nombre et de relancer le script.

## Outils

| Outil | Utilisation |
| --- | --- |
| Fusion 360 (API Python) | construction du modèle par script |
| Python : PyMuPDF, OpenCV, Shapely | extraction des contours et des trous depuis la notice |
| CadQuery | export STEP et rendus de contrôle, sans ouvrir Fusion |
| Notice Mark 4-7 V2 (PDF) | photo de toutes les pièces à plat |
| Photos du châssis monté | dessus, dessous, côté, face |
| Réglet | longueur de la plaque du bas : **205 mm** |
| Assistant IA (Claude) | aide à l'écriture des scripts Python |

---

## Démarche générale

![Démarche](images/seance_04/demarche.png)

Le principe : **une photo à plat + une dimension connue = toutes les dimensions**. La notice contient une photo où toutes les pièces sont posées à plat, vues de dessus. Si je connais la vraie longueur d'une pièce, je connais l'échelle de la photo, donc la taille de toutes les autres pièces.

## Étape 1 — Récupérer la photo des pièces dans la notice

La notice est un PDF d'une seule longue page avec 60 images. J'ai extrait l'image qui montre toutes les pièces à plat (2382 × 1588 pixels) avec la bibliothèque **PyMuPDF**. Cette image possède un **masque de transparence** : le fond est transparent et les pièces sont opaques. Le masque permet de séparer proprement chaque pièce du fond.

J'ai ensuite identifié les 13 pièces : petite plaque, plaque du bas, plaque du haut, 4 bras, patch batterie, flancs caméra, pièce TPU et sangles.

## Étape 2 — Extraire les contours et les trous

Pour chaque pièce, avec **OpenCV** :

1. **Contour extérieur** : le contour du masque, simplifié en polygone (algorithme de Douglas-Peucker).
2. **Trous** : sur la photo, les trous apparaissent soit noirs (on voit à travers), soit blancs (reflets). Je détecte les zones très sombres **ou** très claires et peu saturées à l'intérieur de la pièce. Ensuite :
   - une zone ronde et petite (moins de 9 mm) devient un **trou rond** ;
   - les autres zones deviennent des **découpes** (polygones).

## Étape 3 — Mettre à l'échelle

J'ai mesuré la plaque du bas au réglet : **205 mm**. Sa longueur sur la photo donne l'échelle : **0,1905 mm par pixel**.

Pour vérifier cette échelle, j'ai contrôlé des motifs de trous standard du FPV, dont je connais les vraies valeurs :

| Motif | Valeur standard | Mesure sur la photo |
| --- | --- | --- |
| Pile électronique (FC + ESC) | carré de 30,5 mm | 30,5 mm ± 2 % |
| Petite pile / VTX | 20 mm et 25,5 mm | ± 4 % |
| Fixation moteur 2807 | 4 trous M3 sur un cercle Ø19 | carré de 13,3 mm ≈ Ø19 ✔ |

L'échelle est bonne. J'ai ensuite **recalé ces motifs sur leurs valeurs exactes**, et arrondi les trous aux diamètres normalisés : M2 → 2,2 mm, M3 → 3,2 mm, inserts → 4 mm.

## Étape 4 — Recaler les plaques entre elles

Sur la photo, chaque pièce est posée n'importe où. Pour les assembler, il faut savoir comment elles se superposent. Les plaques sont vissées ensemble, donc **leurs trous doivent tomber les uns sur les autres**.

Mon programme essaie toutes les positions (et la plaque retournée à 180°). Il garde celle où le plus de trous coïncident :

| Paire de pièces | Trous qui coïncident | Écart moyen |
| --- | --- | --- |
| petite plaque → plaque du bas | 12 | 0,8 mm |
| plaque du haut → plaque du bas | 8 (les entretoises) | 0,5 mm |

Le **repère** du modèle est placé au centre de la pile électronique de 30,5 mm : X vers la droite, Y vers l'avant, Z vers le haut.

## Étape 5 — L'ordre d'empilement

![Ordre d'empilement](images/seance_04/empilement.png)

Au départ, je pensais que la grande plaque était sous les bras. En regardant le châssis de côté, j'ai corrigé : de bas en haut, c'est **petite plaque → bras → plaque du bas → entretoises → plaque du haut**. Les bras sont pris en sandwich entre la petite plaque et la plaque du bas.

## Étape 6 — Placer les bras

Chaque bras est posé sur ses trous de racine (ceux de la petite plaque). Pour savoir s'il faut le retourner (bras gauche ou droit), le programme choisit le sens qui recouvre le mieux la petite plaque.

Les moteurs sont placés sur le rectangle de la fiche technique : **223 × 194 mm**, soit **295 mm** de diagonale. Les bras de la photo étant un peu trop longs pour ce rectangle, j'ai raccourci uniquement leur partie droite. La racine et le support moteur gardent leur forme exacte.

## Étape 7 — Écrire le script Fusion 360

Le script `Mark4_V2_7pouces.py` utilise l'**API Python de Fusion 360**. Il :

1. crée un nouveau document ;
2. crée des **paramètres utilisateur** pour toutes les épaisseurs (`ep_bras`, `ep_plaque_bas`, `h_entretoises`…), modifiables ensuite dans *Modifier > Changer les paramètres* ;
3. crée un **composant par pièce** : petite plaque, 4 bras, plaque du bas, plaque du haut, patch batterie, entretoises ;
4. pour chaque pièce, dessine une **esquisse** (contour + découpes + trous), puis l'**extrude** à la bonne hauteur.

Extrait du script :

```python
# Paramètres modifiables (en mm) — valeurs mesurées en séance 05
EP_PETITE_PLAQUE = 3.0
EP_BRAS          = 6.0
EP_PLAQUE_BAS    = 3.0
EP_PLAQUE_HAUT   = 1.0
H_ENTRETOISES    = 35.0

def polyligne(sketch, pts):
    """Trace un contour fermé point par point dans l'esquisse."""
    lines = sketch.sketchCurves.sketchLines
    first = lines.addByTwoPoints(pt(*pts[0]), pt(*pts[1])); prev = first
    for p in pts[2:]:
        prev = lines.addByTwoPoints(prev.endSketchPoint, pt(*p))
    lines.addByTwoPoints(prev.endSketchPoint, first.startSketchPoint)
```

**Point d'attention :** l'API de Fusion travaille en **centimètres**. Toutes les cotes en mm sont donc divisées par 10 dans le script.

**Pour lancer le script :** dans Fusion, *Utilitaires > Compléments > Scripts et compléments*, puis **+**, choisir le fichier, puis **Exécuter**.

## Étape 8 — Contrôler le résultat

Pour vérifier le modèle sans ouvrir Fusion, j'ai reconstruit exactement la même géométrie avec **CadQuery**, puis exporté un fichier STEP et quatre rendus (image en haut du rapport). Contrôles effectués :

- toutes les esquisses sont valides : contours fermés, trous à l'intérieur des pièces, sans chevauchement ;
- la vue de dessus et la vue de dessous correspondent à mes photos ;
- la masse calculée (carbone + entretoises) est d'environ **165 g**, dans la fourchette annoncée par les vendeurs (140 à 185 g).

## Étape 9 — Lister les mesures manquantes

Certaines valeurs étaient encore supposées. Pour les vérifier, j'ai annoté mes photos aux endroits où il fallait mesurer :

| Photo | Mesure |
| --- | --- |
| ![Entraxes moteurs](images/seance_04/1_entraxes_moteurs.jpg) | **A** : entraxe avant-arrière · **B** : entraxe gauche-droite (centre à centre des moteurs) |
| ![Entretoise et épaisseurs](images/seance_04/2_entretoise_epaisseurs.jpg) | **C** : longueur d'une entretoise · **D1 à D4** : épaisseurs des plaques et des bras |
| ![Flanc caméra](images/seance_04/3_flanc_camera.jpg) | **E** : flanc caméra (finalement non modélisé) |

---

## Bilan de la séance

- ✅ Les pièces ont été extraites de la notice et mises à l'échelle à partir d'une seule mesure (205 mm).
- ✅ Les plaques sont recalées entre elles par leurs trous, et l'ordre d'empilement est corrigé.
- ✅ Le script Fusion 360 est écrit : un composant par pièce, épaisseurs paramétrables.
- ⏳ Il reste à intégrer les mesures au pied à coulisse et à comparer le modèle à mes photos dans le détail (séance 05).

**Ce que j'ai appris :** on peut reconstruire une pièce plate précisément à partir d'une photo et d'une seule cote, à condition de **vérifier l'échelle sur des dimensions connues**. Un modèle généré par script se corrige beaucoup plus vite qu'un modèle dessiné à la main.

📁 Fichiers : [`fichiers/fusion360/Mark4_V2_7pouces.py`](fichiers/fusion360/Mark4_V2_7pouces.py) (version finale, issue de la séance 05)
