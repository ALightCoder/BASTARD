# Rapport de séance 5 : oral d'avancement et soudure de l'ESC

**Projet :** BASTARD (drone intercepteur anti-UAS)
**Sujet :** présentation orale du projet, puis soudure propre de l'ESC HK8B20I
**Auteur :** Mikael Masson
**Binôme :** Mikael Masson, Alexandre Le Toullec-Castany

---

## 1. Objectifs de la séance

1. Présenter oralement l'avancement du projet BASTARD (8 slides, présentation à deux voix).
2. Souder proprement l'alimentation de l'ESC 4-en-1 **HK8B20I V1.2**, avec l'aide de **M. Christian Peter**.

## 2. L'oral de présentation

La présentation compte **8 slides**. Mikael et Alexandre ont pris la parole à tour de rôle. Chaque partie ci-dessous résume la slide et ce qui a été dit à l'oral.

| N° | Slide | Orateur |
|---|---|---|
| 1 | BASTARD, drone autonome de suivi de cible | Mikael |
| 2 | Les intercepteurs ukrainiens, notre modèle | Alexandre |
| 3 | Six exigences, faute de données publiques | Alexandre |
| 4 | Un 7 pouces : compact, robuste, assez puissant | Mikael |
| 5 | L'IA voit, le contrôleur de vol pilote | Mikael |
| 6 | Mesuré, modélisé, puis monté | Alexandre |
| 7 | Contrôleur de vol et ESC prêts à câbler | Mikael |
| 8 | Du banc d'essai au suivi autonome | Alexandre |

### 2.1 Slide 1 : présentation du projet (Mikael)

![Slide 1 : titre du projet BASTARD](images/seance_05/slide_01_titre.jpg)

**Ce qu'on a dit :** BASTARD est un drone autonome de suivi de cible. Quand un drone ennemi entre dans une zone, notre drone le repère avec sa caméra puis le prend en chasse seul. Sur le terrain, ce type de drone sert à détruire la cible. Nous nous arrêtons volontairement au **suivi** : le drone se place derrière la cible et la suit à distance constante, car la neutralisation est réservée à l'État. Le vrai défi est de détecter et suivre une cible de façon autonome avec **une seule caméra et un petit calculateur embarqué**.

### 2.2 Slide 2 : l'inspiration (Alexandre)

**Ce qu'on a dit :** le projet s'inspire des drones intercepteurs ukrainiens. La guerre en a fait exploser la production, avec environ **100 000 intercepteurs** en 2025. Le modèle le plus proche du nôtre est l'**OSIRIS UEB-1** : un quadricoptère d'environ 3 kg guidé par caméra et IA. Ce sont des engins de guerre, donc il n'existe ni plan ni liste de composants publics. Nous avons donc écrit notre propre cahier des charges.

### 2.3 Slide 3 : le cahier des charges (Alexandre)

![Slide 3 : les six exigences du cahier des charges](images/seance_05/slide_03_cahier_des_charges.jpg)

**Ce qu'on a dit :** la cible est un quadricoptère de moins de 2 kg qui vole à moins de 36 km/h. Notre drone doit :

| Exigence | Valeur |
|---|---|
| Vitesse | ≥ 72 km/h (au moins deux fois la cible) |
| Portée de détection | 30 m, à 15 images/s au moins |
| Latence image → commande | < 100 ms |
| Autonomie en poursuite | ≥ 10 min |
| Distance de suivi | 2 à 10 m, maintenue constante |

### 2.4 Slide 4 : le choix des matériaux (Mikael)

![Slide 4 : choix d'un drone 7 pouces](images/seance_05/slide_04_choix_materiaux.jpg)

**Ce qu'on a dit :** nous avons choisi un **drone de 7 pouces**, compact et robuste, capable de porter un calculateur et une caméra. Châssis carbone en X, 4 moteurs Axisflying AI2807 (1 300 KV), hélices HQProp 7 × 5,5 et batterie LiPo 6S 3 300 mAh. Le drone pèse environ **1,2 kg** et chaque moteur pousse plus de 2 kg : le rapport poussée/poids est d'environ **7**. Les hélices permettent en théorie 190 km/h. Avec la traînée, nous visons environ **100 km/h** en réel, pour environ **16 min** d'autonomie estimée en suivi.

### 2.5 Slide 5 : l'architecture (Mikael)

![Slide 5 : architecture du drone](images/seance_05/slide_05_architecture.jpg)

**Ce qu'on a dit :** le drone a **deux cerveaux**.
- Le **contrôleur de vol Matek H743**, sous ArduPilot, stabilise le drone.
- La **carte d'IA RDK X5** analyse l'image de la caméra IMX219 avec le détecteur **YOLOv8n** (et un filtre de Kalman), puis envoie des consignes de vitesse au contrôleur de vol (mode Guided).

Le GPS Micro M10 sert à la navigation et au retour automatique. La radiocommande ELRS permet de **reprendre la main à tout moment**.

### 2.6 Slide 6 : châssis et modélisation 3D (Alexandre)

**Ce qu'on a dit :** chaque composant reçu a été mesuré au pied à coulisse et comparé aux fiches fabricant. L'écart est de quelques dixièmes de millimètre, sauf pour l'UBEC, plus long de **12 mm** que prévu. Les pièces ont été modélisées dans Fusion 360 en paramétrique, avec des scripts Python : le moteur compte à lui seul **26 paramètres**, et le châssis complet **18 pièces**. Le châssis est monté : carbone, **185 g**, 278 × 230 mm, avec des perçages en 30,5 mm pour le contrôleur de vol et l'ESC.

### 2.7 Slide 7 : l'électronique (Mikael)

![Slide 7 : contrôleur de vol et ESC](images/seance_05/slide_07_electronique.jpg)

**Ce qu'on a dit :**
1. **Matek vérifié :** des contrefaçons circulent, donc la carte a été inspectée, testée au multimètre (court-circuit) et son processeur identifié. ArduCopter est installé : les deux centrales inertielles et le baromètre répondent.
2. **Soudures de l'ESC :** l'ESC commandé avait du retard. Nous nous sommes entraînés sur un ESC équivalent (fils de puissance, condensateur, prise batterie, moteur de test).
3. **Une erreur évitée :** la nappe ESC–contrôleur n'a pas le même ordre de broches des deux côtés. Branchée telle quelle, elle aurait inversé l'alimentation et grillé le contrôleur. Le problème a été repéré au multimètre, **avant toute mise sous tension**.

La radiocommande est aussi équipée de ses batteries.

### 2.8 Slide 8 : la suite du projet (Alexandre)

![Slide 8 : suite du projet](images/seance_05/slide_08_suite_du_projet.jpg)

**Ce qu'on a dit :** la prochaine étape est de souder les 4 moteurs sur l'ESC, recâbler la nappe et faire tourner les moteurs au banc. L'architecture a été vérifiée liaison par liaison, et deux réglages indispensables ont été repérés : un **firmware ArduPilot compatible ROS 2** et le **récepteur radio sur un vrai port série**. Viendront ensuite la coque imprimée en 3D, l'entraînement du détecteur sur des images de drones, les premiers vols manuels, puis le suivi autonome.

## 3. Soudure de l'ESC HK8B20I avec M. Christian Peter

### 3.1 Contexte

L'ESC **HK8B20I V1.2**, reçu le 24 novembre, était encore neuf et sans aucun câble. Les soudures de puissance faites jusqu'ici l'avaient été en entraînement sur le HAKRC 8B50A. Cette séance a permis de souder proprement l'alimentation de cet ESC, avec l'aide et les conseils de **M. Christian Peter**.

### 3.2 Ce qui a été soudé

| Élément | Détail |
|---|---|
| ESC | HK8B20I V1.2, 4-en-1, 8 bits |
| Fil rouge | Soudé sur la pastille **+** |
| Fil noir | Soudé sur la pastille **−** |
| Condensateur | Soudé sur l'entrée de puissance, au plus près de la carte, et protégé par une **gaine thermorétractable** |
| Connecteur batterie | **XT60** au bout des deux fils |

Sur cet ESC, les pastilles batterie sont **inversées** par rapport au HAKRC 8B50A. La polarité a donc été suivie d'après la sérigraphie de la carte, et non de mémoire.

### 3.3 Résultat

![ESC HK8B20I, face connecteur : fils de puissance, condensateur sous gaine et XT60](images/seance_05/esc_HK8B20I_face_connecteur.jpg)

*Face connecteur : le condensateur est gainé avec les fils, juste à la sortie des pastilles.*

![ESC HK8B20I, face puissance : fil noir sur −, fil rouge sur +](images/seance_05/esc_HK8B20I_face_puissance.jpg)

*Face puissance : fil noir sur la pastille −, fil rouge sur la pastille +.*

Par rapport aux soudures d'entraînement, le montage est plus propre :
- soudures nettes, qui couvrent bien les pastilles + et − ;
- condensateur maintenu et isolé par la gaine, au lieu de pattes libres ;
- câble court et rangé jusqu'à la prise XT60.

## 4. Points de vigilance

- **Contrôle avant mise sous tension :** vérifier au multimètre l'absence de court-circuit entre + et − sur la prise XT60.
- **Polarité du condensateur :** contrôler que la patte − du condensateur est bien sur le fil noir, puisqu'elle est maintenant cachée sous la gaine.
- **Fixation :** le Matek H743-SLIM-V4 se fixe en 30,5 × 30,5 mm. L'entraxe du HK8B20I reste à mesurer pour savoir s'il peut se monter sous le contrôleur de vol, ou s'il faut garder le HAKRC 8B50A comme ESC v1.
- **Nappe :** le problème d'ordre de broches vu sur la nappe du HAKRC peut se reproduire. Il faut relever le brochage du HK8B20I au multimètre avant de brancher le contrôleur de vol.

## 5. Bilan

| Point | Résultat |
|---|---|
| Oral d'avancement présenté (8 slides, à deux voix) | ✅ |
| Alimentation du HK8B20I soudée proprement (fils, condensateur, XT60) | ✅ |
| Contrôle au multimètre de l'ESC soudé | ⏳ À faire |
| Entraxe et brochage du HK8B20I relevés | ⏳ À faire |

**Conclusion :** l'oral a permis de présenter tout le projet, du cahier des charges aux premières réalisations électroniques. Grâce aux conseils de M. Christian Peter, l'ESC HK8B20I a maintenant une alimentation soudée proprement, avec son condensateur isolé et sa prise XT60.

## 6. Reste à faire

- [ ] Contrôler l'ESC soudé au multimètre (court-circuit + / −, polarité du condensateur)
- [ ] Mesurer l'entraxe du HK8B20I et décider de l'ESC monté sous le Matek
- [ ] Relever le brochage du connecteur du HK8B20I et préparer la nappe
- [ ] Souder les 4 moteurs AI2807 et faire les essais au banc
- [ ] Installer un firmware ArduPilot compatible ROS 2
- [ ] Brancher le récepteur ELRS sur un vrai port série du Matek
- [ ] Mettre à jour `Cotes_composants_STEP.md` avec les cotes du HK8B20I

## Références

- Présentation orale : `BASTARD — Drone tracker autonome.pptx`
- Rapport de séance 4 (25 novembre 2026) : `2026-11-25_rapport_seance_4_radio_ESC_v1.md`
- Rapport de séance 3 (17 novembre 2026) : `2026-11-17_rapport_seance_3_banc_ESC_HAKRC.md`
