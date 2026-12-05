# Rapport de séance 6 – Détection de drone YOLO pour la RDK X5

5 décembre 2026 · Mikael

## Objectif de la séance

La détection de drone par YOLO est prête et testée sur Mac. Il ne reste qu'à la compiler et à la lancer sur la carte RDK X5, qui n'est toujours pas livrée.

L'objectif était de ne pas attendre la carte : préparer toute la chaîne de déploiement, puis valider le détecteur sur ordinateur avec un modèle déjà entraîné. Ainsi, le jour où la carte arrive, seules la compilation et la mise en route restent à faire.

## Chaîne de déploiement vers la RDK X5

Toutes les étapes de déploiement ont un script prêt. Il manque deux choses : notre propre modèle entraîné, et la carte elle-même.

![Chaîne de déploiement YOLO : Mac et RDK X5](images/schema_chaine_deploiement.png)

En haut, la chaîne qui mènera à la carte. En bas, le test fait cette séance sur Mac avec un modèle public, que nous referons avec notre propre `.onnx` une fois l'entraînement terminé.

Commandes prévues, dans l'ordre :

```bash
# PC d'entraînement : export et images de calibration
python3 entrainement/exporter_onnx_rdk.py --pt runs/bastard/yolo11s_drone/weights/best.pt --sortie drone.onnx
python3 entrainement/preparer_calibration.py --jeu jeu_bastard --sortie cal_images

# PC Ubuntu 22.04 x86 : compilation pour le BPU
pip install rdkx5-yolo-mapper
git clone -b rdk_x5 https://github.com/D-Robotics/rdk_model_zoo.git
cd rdk_model_zoo/samples/vision/ultralytics_yolo/conversion
python3 mapper.py --onnx drone.onnx --cal-images cal_images --output-dir output

# RDK X5 : lancement
pip install hbm-runtime scipy
python3 detecteur_drone.py --modele ~/drone_bayese_640x640_nv12.bin --model-zoo ~/rdk_model_zoo
```

## Installation sur Mac

L'environnement Python final tient en trois paquets : numpy, opencv-python et onnxruntime. Ultralytics n'est pas nécessaire pour un modèle au format ONNX.

| Problème rencontré | Cause | Solution retenue |
| --- | --- | --- |
| `pip` introuvable | Sur macOS, la commande est `pip3` | Environnement dédié : `python3 -m venv ~/venv_yolo`, puis `python3 -m pip install …` |
| Échec de l'installation d'Ultralytics (`metadata-generation-failed` sur matplotlib) | matplotlib ne se construit pas sous Python 3.13 | Ne plus installer Ultralytics : il ne sert pas pour un modèle `.onnx` |
| `ModuleNotFoundError: No module named 'cv2'` | L'échec précédent avait tout annulé, OpenCV compris | `pip install numpy opencv-python onnxruntime` : numpy 2.5.5, OpenCV 5.1.0, onnxruntime 1.32.0 |
| `--model-zoo` exigé au lancement | Le script était encore la version pour la carte | Script adapté au Mac (voir plus bas) |
| `Impossible d'ouvrir ta_video.mp4` | Le nom de fichier donné en exemple n'existait pas | Indiquer le chemin d'une vraie vidéo |

À chaque nouveau Terminal, il faut réactiver l'environnement avec `source ~/venv_yolo/bin/activate`.

## Modèle utilisé et adaptation du détecteur

En attendant d'avoir entraîné notre propre modèle, nous utilisons le modèle public [engdarwish/drone-detection-yolov5](https://huggingface.co/engdarwish/drone-detection-yolov5). Il est fourni au format ONNX (fichier `best.onnx`, 27 Mo).

| Caractéristique | Valeur |
| --- | --- |
| Architecture | YOLOv5s |
| Entrée | 416 × 416 px, RGB |
| Sortie | [1, 10647, 6], au format YOLOv5 |
| Classes | 1 : drone |
| Données d'entraînement | 40 529 images (trois jeux Roboflow, plus des images négatives COCO) |
| Scores annoncés par l'auteur | précision 94,8 %, rappel 96,2 %, mAP@0.5 de 99,0 % |

Le script `embarque/detecteur_drone.py` a été modifié pour tourner aussi sans la carte. Le moteur d'inférence est choisi d'après l'extension du modèle :

- `.bin` : inférence sur le BPU de la RDK X5 via le RDK Model Zoo (fonctionnement d'origine, avec `--model-zoo`).
- `.onnx` : inférence sur le processeur avec onnxruntime. Les formats YOLOv5, YOLOv8/11 et les 6 sorties brutes RDK sont reconnus.
- `.pt` : modèle Ultralytics, pour tester nos futurs entraînements sur PC.

Trois autres changements : l'option `--afficher` ouvre une fenêtre en direct (touche q pour quitter), `--model-zoo` n'est demandé que pour un `.bin`, et les noms de classes sont lus dans le modèle. Le calcul de l'azimut, du site et de la distance approchée reste identique. L'ancienne version est conservée sous le nom `detecteur_drone_carte_seule.py`.

Commande de test sur Mac :

```bash
python3 detecteur_drone.py --modele best.onnx --source drone_test.mp4 --afficher
```

## Tests et résultats

Le détecteur fonctionne : avec le seuil par défaut de 0,35, il trouve le drone sur 85 % des images d'une vidéo de test réelle, et ses boîtes tombent bien sur les drones. Il est en revanche nettement moins bon sur les petits drones lointains.

Les essais ont été faits sur deux vidéos du dépôt [kanishk083/DRONE-DETECTION](https://github.com/kanishk083/DRONE-DETECTION) (441 images chacune, 768 × 432 px). `drone_test.mp4` montre des drones assez proches. `demo_before.mp4` montre un essaim avec beaucoup de petits drones lointains.

| Seuil de confiance | drone_test.mp4 : images avec drone détecté | demo_before.mp4 : images avec drone détecté |
| --- | --- | --- |
| 0,10 | 93 % | 78 % |
| 0,25 | 88 % | 51 % |
| 0,35 (défaut) | 85 % | 39 % |
| 0,45 | 82 % | 29 % |

Un premier essai à la webcam, en filmant une vidéo de drone affichée sur un téléphone, n'a presque jamais détecté le drone. Ce cas cumule les difficultés : le drone est minuscule dans l'image, et l'écran ajoute flou, reflets et moirés. Or le modèle travaille en 416 px : un drone qui occupe moins d'environ 5 % de la largeur de l'image lui échappe le plus souvent.

Avec un vrai châssis de drone (moteurs montés, sans hélices) tenu à la main devant la webcam, la détection est franche : confiance de 0,67, et la boîte englobe tout le drone. La distance affichée, « ~0 m », est arrondie au mètre. Le drone se trouve ici à quelques dizaines de centimètres, et la focale n'est encore qu'estimée.

![Essai webcam : châssis de drone détecté avec une confiance de 0,67](images/essai_webcam_drone.jpg)

Une piste a été essayée pour les petits drones : découper l'image en quatre tuiles qui se chevauchent et analyser chacune en plus de l'image entière.

| Vidéo | Détections par image, normal | Détections par image, avec tuiles |
| --- | --- | --- |
| drone_test.mp4 (drones) | 1,1 | 3,5 |
| demo_before.mp4 (essaim) | 0,3 | 2,3 |
| bird_01.mp4 (oiseaux seuls) | 0,0 | 1,6 |
| bird_02.mp4 (oiseaux seuls) | 0,2 | 0,3 |

Le découpage voit beaucoup plus de drones, mais il crée des fausses alarmes sur les oiseaux et demande environ cinq fois plus de calcul. Il n'est donc pas activé pour l'instant.

## Montage du drone

Les quatre moteurs sont fixés sur le châssis en carbone, et leurs câbles sont passés le long des bras.

![Châssis en carbone avec les quatre moteurs fixés, câbles pas encore soudés](images/chassis_moteurs.jpg)

La prochaine étape consiste à souder les moteurs à l'ESC, puis à installer et câbler le contrôleur de vol Matek H743. Viendront ensuite les premiers tests.

## Bilan et prochaines étapes

La partie logicielle est prête : le même script servira sur Mac et sur la RDK X5, il suffira de changer le fichier modèle. Le retard de livraison de la carte n'a donc pas bloqué le travail sur la détection.

- [ ] Refaire l'essai webcam avec un vrai drone, ou un écran tenu près de la caméra, en essayant `--seuil 0.2`.
- [ ] Entraîner notre propre modèle YOLO11s sur notre jeu de données, puis le tester sur Mac avec `--modele drone.onnx`.
- [ ] Dès réception de la carte : compiler le modèle en `.bin` sur le PC Ubuntu, le lancer sur la RDK X5 et mesurer le nombre d'images par seconde.
- [ ] Tester la caméra IMX219 et calibrer sa focale (`--fx`), aujourd'hui seulement estimée à partir du champ de vision.
- [ ] Décider si le découpage en tuiles vaut son coût une fois sur la carte.
- [ ] Brancher les mesures d'azimut, de site et de distance sur le filtre de Kalman.

## Sources

- [engdarwish/drone-detection-yolov5 sur Hugging Face](https://huggingface.co/engdarwish/drone-detection-yolov5)
- [kanishk083/DRONE-DETECTION sur GitHub](https://github.com/kanishk083/DRONE-DETECTION) (vidéos de test)
- [D-Robotics/rdk_model_zoo, branche rdk_x5](https://github.com/D-Robotics/rdk_model_zoo/tree/rdk_x5)

