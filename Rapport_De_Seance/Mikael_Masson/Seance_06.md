# Rapport de séance 6 : 4 décembre 2026

**Projet :** BASTARD (drone intercepteur anti-UAS) \n
**Sujet :** détection de drone par YOLO pour la carte IA RDK X5, et montage des moteurs sur le châssis
**Auteur :** Mikael Masson

---

## 1. Objectifs de la séance

1. Préparer toute la chaîne de déploiement du modèle YOLO vers la **RDK X5**, qui n'est **toujours pas livrée**.
2. Faire tourner et **tester le détecteur sur Mac**, sans la carte, avec un modèle déjà entraîné.
3. Avancer le montage du drone : **fixer les 4 moteurs sur le châssis**.

## 2. Matériel

| Élément | Détail |
|---|---|
| Ordinateur de test | MacBook Pro (Apple Silicon), webcam intégrée |
| Environnement Python | Python 3.13, environnement dédié `~/venv_yolo` |
| Paquets | numpy 2.5.5, OpenCV 5.1.0, onnxruntime 1.32.0 |
| Modèle de test | engdarwish/drone-detection-yolov5 : YOLOv5s, `best.onnx`, 27 Mo, entrée 416 × 416, 1 classe (drone) |
| Script | `embarque/detecteur_drone.py` (adapté au Mac pendant la séance) |
| Vidéos de test | `drone_test.mp4`, `demo_before.mp4`, `bird_01.mp4`, `bird_02.mp4` (dépôt kanishk083/DRONE-DETECTION) |
| Carte IA | RDK X5 : **non livrée** |
| Drone | Châssis carbone, 4 moteurs Axisflying AI2807, ESC v1 HAKRC 8B50A, contrôleur de vol Matek H743-SLIM-V4 |

## 3. Déroulé

### 3.1 Chaîne de déploiement vers la RDK X5

Toutes les étapes ont un script prêt. Il manque seulement **notre propre modèle entraîné** et **la carte**.

![Chaîne de déploiement YOLO : Mac et RDK X5](images/schema_chaine_deploiement.png)

```bash
# PC d'entraînement : export et images de calibration
python3 entrainement/exporter_onnx_rdk.py --pt runs/bastard/yolo11s_drone/weights/best.pt --sortie drone.onnx
python3 entrainement/preparer_calibration.py --jeu jeu_bastard --sortie cal_images

# PC Ubuntu 22.04 x86 : compilation pour le BPU
pip install rdkx5-yolo-mapper
git clone -b rdk_x5 https://github.com/D-Robotics/rdk_model_zoo.git
cd rdk_model_zoo/samples/vision/ultralytics_yolo/conversion
python3 mapper.py --onnx drone.onnx --cal-images cal_images --output-dir output
# → output/drone_bayese_640x640_nv12.bin

# RDK X5 : lancement
pip install hbm-runtime scipy
python3 detecteur_drone.py --modele ~/drone_bayese_640x640_nv12.bin --model-zoo ~/rdk_model_zoo
```

### 3.2 Installation sur Mac

L'environnement final tient en **3 paquets** : numpy, opencv-python et onnxruntime. Ultralytics n'est **pas nécessaire** pour un modèle `.onnx`.

| Problème rencontré | Cause | Solution retenue |
|---|---|---|
| `pip` introuvable | Sur macOS, la commande est `pip3` | `python3 -m venv ~/venv_yolo`, puis `python3 -m pip install …` |
| Échec d'Ultralytics (`metadata-generation-failed` sur matplotlib) | matplotlib ne se construit pas sous Python 3.13 | Ultralytics abandonné, inutile pour un `.onnx` |
| `No module named 'cv2'` | L'échec précédent avait tout annulé, OpenCV compris | `python3 -m pip install numpy opencv-python onnxruntime` |
| `--model-zoo` exigé au lancement | Le script était encore la version pour la carte | Script adapté au Mac (§ 3.3) |
| `Impossible d'ouvrir ta_video.mp4` | Nom de fichier donné en exemple | Indiquer le chemin d'une vraie vidéo |

**Fait :** environnement Python installé et modèle `best.onnx` téléchargé dans `embarque/`.

### 3.3 Adaptation du détecteur

Le script `detecteur_drone.py` choisit maintenant son moteur d'inférence **d'après l'extension du modèle** :

| Extension | Moteur | Usage |
|---|---|---|
| `.bin` | BPU de la RDK X5, via le RDK Model Zoo (`--model-zoo`) | Sur la carte (fonctionnement d'origine) |
| `.onnx` | onnxruntime sur le processeur ; formats YOLOv5, YOLOv8/11 et sorties RDK reconnus | Mac ou PC |
| `.pt` | Ultralytics | Tests de nos futurs entraînements sur PC |

Autres ajouts : option **`--afficher`** (fenêtre en direct, touche `q` pour quitter), `--model-zoo` demandé **seulement** pour un `.bin`, noms de classes lus dans le modèle. Le calcul de l'azimut, du site et de la distance ne change pas. L'ancienne version est gardée sous le nom `detecteur_drone_carte_seule.py`.

```bash
source ~/venv_yolo/bin/activate
python3 detecteur_drone.py --modele best.onnx --afficher                          # webcam
python3 detecteur_drone.py --modele best.onnx --source drone_test.mp4 --afficher  # vidéo
```

### 3.4 Tests et résultats

Pourcentage d'images où le drone est détecté (441 images par vidéo, 768 × 432 px) :

| Seuil de confiance | `drone_test.mp4` (drones proches) | `demo_before.mp4` (essaim lointain) |
|---|---|---|
| 0,10 | 93 % | 78 % |
| 0,25 | 88 % | 51 % |
| **0,35 (défaut)** | **85 %** | **39 %** |
| 0,45 | 82 % | 29 % |

Les boîtes tombent bien sur les drones. Le modèle travaille en 416 px : **un drone qui occupe moins d'environ 5 % de la largeur de l'image lui échappe le plus souvent.**

- **Webcam devant un écran de téléphone :** le drone n'est presque jamais détecté (drone minuscule, flou, reflets et moirés de l'écran).
- **Webcam devant le vrai châssis tenu à la main :** détection franche, **confiance 0,67**, avec une boîte qui englobe tout le drone. Le « ~0 m » affiché vient de l'arrondi au mètre : le drone est à quelques dizaines de centimètres.

![Essai webcam : châssis détecté avec une confiance de 0,67](images/essai_webcam_drone.jpg)

**Essai de découpage en tuiles** (image entière + 4 tuiles qui se chevauchent), en détections par image :

| Vidéo | Normal | Avec tuiles |
|---|---|---|
| `drone_test.mp4` (drones) | 1,1 | 3,5 |
| `demo_before.mp4` (essaim) | 0,3 | 2,3 |
| `bird_01.mp4` (oiseaux seuls) | 0,0 | 1,6 |
| `bird_02.mp4` (oiseaux seuls) | 0,2 | 0,3 |

**Décision : découpage non activé pour l'instant.** Il détecte beaucoup plus de drones, mais il crée des fausses alarmes sur les oiseaux et coûte environ 5 fois plus de calcul.

### 3.5 Montage du drone

**Fait :** les **4 moteurs sont fixés sur le châssis carbone**, et leurs câbles sont passés le long des bras.

![Châssis carbone avec les 4 moteurs fixés, câbles pas encore soudés](images/chassis_moteurs.jpg)

## 4. Points de vigilance

- **Petits drones :** au-delà d'une certaine distance, le modèle actuel ne voit plus la cible. Il faudra en tenir compte pour la portée d'interception, ou entraîner notre modèle en 640 px.
- **Distance estimée :** la focale est **déduite du champ de vision (77°)** et l'envergure est fixée à 0,30 m. Les distances restent indicatives tant que la caméra n'est pas calibrée.
- **Environnement Python :** relancer `source ~/venv_yolo/bin/activate` dans chaque nouveau Terminal, sinon `cv2` est introuvable.
- **Modèles `.pt` trouvés en ligne :** charger un `.pt` exécute du code. Il faut préférer un `.onnx`, ou ne charger que des `.pt` de source sûre.

## 5. Bilan

| Point | Résultat |
|---|---|
| Chaîne de déploiement RDK X5 préparée (export, calibration, compilation, lancement) | ✅ |
| Environnement Python sur Mac | ✅ |
| Détecteur adapté au Mac (`.onnx`, `.pt`, `--afficher`) | ✅ |
| Tests sur vidéo (85 % au seuil 0,35) et sur le vrai châssis (0,67) | ✅ |
| 4 moteurs fixés sur le châssis | ✅ |
| Entraînement de notre propre modèle YOLO11s | ⏳ À faire |
| Compilation `.bin` et essai sur la RDK X5 | ⏳ Carte non livrée |

**Conclusion :** la détection de drone est prête et testée sur Mac. Le même script servira sur la RDK X5 : il suffira de changer le fichier modèle. Le retard de livraison de la carte n'a donc pas bloqué ce travail. Côté drone, les moteurs sont en place sur le châssis, prêts à être soudés.

## 6. Reste à faire

- [ ] Souder les 4 moteurs AI2807 à l'ESC HAKRC 8B50A
- [ ] Installer et câbler le contrôleur de vol Matek H743-SLIM-V4
- [ ] Faire les premiers tests (sens de rotation des moteurs, configuration du contrôleur de vol)
- [ ] Entraîner notre propre modèle YOLO11s sur `jeu_bastard`, puis le tester sur Mac avec `--modele drone.onnx`
- [ ] À réception de la RDK X5 : compiler le `.bin` sur le PC Ubuntu, lancer le détecteur et mesurer le nombre d'images par seconde
- [ ] Tester la caméra IMX219 et calibrer sa focale (`--fx`)
- [ ] Décider si le découpage en tuiles vaut son coût sur la carte
- [ ] Brancher l'azimut, le site et la distance sur le filtre de Kalman

## Références

- Modèle engdarwish/drone-detection-yolov5 : https://huggingface.co/engdarwish/drone-detection-yolov5
- Vidéos de test, kanishk083/DRONE-DETECTION : https://github.com/kanishk083/DRONE-DETECTION
- RDK Model Zoo, branche rdk_x5 : https://github.com/D-Robotics/rdk_model_zoo/tree/rdk_x5
- Rapport de séance du 25 novembre 2026 (choix de l'ESC v1 HAKRC 8B50A)
