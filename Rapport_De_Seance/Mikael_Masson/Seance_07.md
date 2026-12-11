# Rapport de séance 7 : 10 et 11 décembre 2026

**Projet :** BASTARD (drone intercepteur anti-UAS)
**Sujet :** détection de drones en temps réel sur le RDK X5, liaison sans fil et soudure des moteurs sur l'ESC
**Auteur :** Mikael Masson

---

## 1. Objectifs de la séance

1. Convertir le modèle de détection drone/oiseau `illimax/yolo26s-drone` au format `.bin` pour le BPU du RDK X5 (architecture `bayes-e`).
2. Brancher la caméra MIPI IMX219 et valider la détection en temps réel sur la carte.
3. Rendre la carte accessible **sans fil** (point d'accès iPhone), avec un retour vidéo en streaming HTTP.
4. Côté mécanique : souder les moteurs sur l'ESC.

## 2. Matériel et logiciels

| Élément | Détail |
|---|---|
| Carte IA | D-Robotics RDK X5, RDKOS 3.5.0 (Ubuntu 22.04.5, noyau 6.1.83 aarch64), microSD 128 Go, **sans dissipateur pour l'instant** |
| Runtime BPU | BPU Platform 1.3.6, DNN Runtime 1.24.5 (HBRT 3.15.55) |
| Caméra | MIPI IMX219, 77°, détectée en `imx219-1920x1080-30fps` sur CSI 0 |
| Contrôleur de vol | Matek H743-SLIM-V4, ArduPilot (UART `/dev/ttyS1` déjà activé sur le RDK X5) |
| Poste de conversion | PC Windows (i7-9700K, 32 Go, RTX 2080 Super) + WSL2 Ubuntu 22.04 |
| Poste de contrôle | MacBook Pro (SSH, VLC) |
| Modèle | `illimax/yolo26s-drone` (YOLO26s, classes `drone`, `bird`, `airplane`, `helicopter`, entraîné en 1280) |

## 3. Mécanique : soudure des moteurs sur l'ESC

![Châssis avec les 4 moteurs soudés sur l'ESC](images/seance_07/chassis_moteurs_soudes_esc.jpg)

- Les **4 moteurs AI2807** sont soudés directement sur les pastilles de l'**ESC 4-en-1**. Les câbles passent le long des bras, maintenus par du ruban adhésif.
- L'ESC est fixé au centre du châssis. Son câble d'alimentation **XT60** et son **condensateur de filtrage**, soudés à la séance 5, sont en place.
- Reste à faire : monter le contrôleur de vol Matek sur le stack, vérifier le sens de rotation de chaque moteur dans ArduPilot, puis fixer le RDK X5 et la caméra.

## 4. Choix du modèle de détection

Modèle retenu : **`illimax/yolo26s-drone`**.

- Les classes `bird`, `airplane` et `helicopter` servent de « leurres » pour limiter les fausses alertes. En vol, seule la classe `drone` (id 0) est gardée.
- Seuil de confiance conseillé par l'auteur du modèle : **0,40**.
- Limites connues : les drones de moins de 16 px ne sont pas détectés, les performances sont faibles entre 16 et 32 px, et le rappel est moyen sur fond chargé en vue air-air (Det-Fly : précision 0,87, rappel 0,55).
- Résolution d'entrée choisie : **960 × 960**. C'est un compromis entre la détection des petits objets et la vitesse (le modèle a été entraîné en 1280).

## 5. Conversion du modèle (PC Windows + WSL2)

### 5.1 Installation de WSL2 : problèmes rencontrés

| Problème | Cause | Solution |
|---|---|---|
| Commandes Linux refusées (`&&` invalide) | Commandes tapées dans PowerShell | Les lancer dans le terminal Ubuntu (`wsl -d Ubuntu-22.04`) |
| Écrans noirs après le redémarrage | Carte graphique RTX 2080 Super non détectée (seul l'iGPU Intel UHD apparaissait) | Retour à la normale après un nouveau redémarrage |
| `wsl --install` redemande sans cesse un redémarrage | `hypervisorlaunchtype` absent de la configuration de démarrage, fonctionnalité WSL désactivée | `bcdedit /set hypervisorlaunchtype auto` + `dism /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart` + `shutdown /r /t 0` |
| Copier-coller impossible dans le terminal Ubuntu | Console Windows | Scripts collés dans le Bloc-notes (`notepad.exe script.sh`), puis `tr -d '\r' < script.sh > s.sh && bash s.sh` |

### 5.2 Environnements

- `y26` (Python 3.11) : `ultralytics>=8.4`, `onnx`, `onnxslim`, `huggingface_hub`, pour l'export ONNX.
- `rdk_env` (Python 3.10) : `rdkx5-yolo-mapper` (`hb_mapper` 1.24.3), pour la conversion en `.bin`.
- Dépôt : `rdk_model_zoo`, branche `rdk_x5`, exemple `samples/vision/ultralytics_yolo26`.

### 5.3 Export ONNX adapté au BPU

```bash
hf download illimax/yolo26s-drone --local-dir ~/drone
python ~/rdk_model_zoo/samples/vision/ultralytics_yolo26/conversion/onnx_export/export_yolo26_detect_bpu.py \
  --weights yolo26s-drone-1280.pt --output yolo26s_drone.onnx --imgsz 960
```

Résultat : 6 sorties au format NHWC (3 échelles × [classes, boîtes]), sur des grilles de 120 × 120, 60 × 60 et 30 × 30.

### 5.4 Calibration et quantification INT8

- **100 images de calibration** tirées du jeu de données `pathikg/drone-detection-dataset` (Hugging Face, licence MIT).
- Conversion :

```bash
python3 ~/rdk_model_zoo/samples/vision/ultralytics_yolo26/conversion/mapper.py \
  --onnx yolo26s_drone.onnx --cal-images ./cal_images --cal-sample-num 100 --jobs 8
```

- Les erreurs `Reshape {8,512,30,30}` pendant la calibration sont normales : le bloc d'attention est figé sur un lot de 1, et `hb_mapper` repasse automatiquement en `batch_size=1`.
- Fichier obtenu : **`yolo26s_drone_bayese_960x960_nv12.bin`** (12,4 Mo).

Similarité cosinus entre le modèle quantifié et le modèle flottant :

| Sortie | Similarité cosinus |
|---|---|
| output0 | 0,9972 |
| 580 | 0,9781 |
| 594 | 0,9808 |
| 602 | 0,9892 |
| 616 | 0,9935 |
| 624 | 0,9966 |

Ces valeurs sont acceptables pour de l'INT8. Pour les améliorer, on peut utiliser plus d'images de calibration (environ 300, avec des oiseaux et du ciel vide) ou passer les couches sensibles en INT16.

## 6. Validation sur le RDK X5

### 6.1 Inférence sur des images fixes

```bash
python3 main.py --task detect --model-path ~/yolo26s_drone_bayese_960x960_nv12.bin \
  --classes-num 4 --label-file ~/drone.names --score-thres 0.40 \
  --test-img ~/drone_000.jpg --img-save-path ~/result_000.jpg
```

| Étape | Temps |
|---|---|
| Pré-traitement | 13,4 ms |
| Inférence BPU (960 × 960) | 57,9 ms |
| Post-traitement | 6,2 ms |

Les détections sont correctes sur les deux images de test : drone détecté avec un score de 0,76, boîtes bien placées, aucune fausse détection.

### 6.2 Réduction de la chauffe

- Bureau graphique désactivé (`srpi-config` → démarrage en console, `multi-user.target`).
- Température au repos : **environ 65 °C → 56 °C**.

### 6.3 Caméra IMX219 et détection en temps réel

Le script `cam_drone.py` enchaîne la capture MIPI (1280 × 720), l'inférence YOLO26, l'annotation de l'image (drone en rouge, oiseau en vert) et le streaming MJPEG sur le port 8080. Il s'arrête automatiquement à 80 °C ou au bout de la durée choisie.

```bash
cd ~/rdk_model_zoo/samples/vision/ultralytics_yolo26/runtime/python
python3 cam_drone.py 300
```

| Mesure | Valeur |
|---|---|
| Débit | **≈ 12 FPS** stables |
| Température (sans dissipateur, avec un ventilateur de bureau) | 49 °C → 72 °C en quelques minutes |
| Détection | `drones 1` dès qu'un drone apparaît à l'écran |

Corrections apportées au streaming :
- page HTML ajoutée autour du flux (`<img src="/stream">`) ;
- en-tête `Content-Length` ajouté sur chaque image : sans lui, l'image restait figée dans VLC et dans le navigateur ;
- lecture sur Mac avec peu de latence :

```bash
/Applications/VLC.app/Contents/MacOS/VLC --network-caching=50 --no-audio http://172.20.10.2:8080/stream
```

![Image capturée par le RDK X5 et sa caméra IMX219 : drone détecté en temps réel avec un score de 0,48](images/seance_07/detection_drone_temps_reel.jpg)

*Image capturée par le RDK X5 avec sa caméra IMX219, puis annotée en direct par le modèle YOLO26 : le drone est détecté avec un score de 0,48.*

## 7. Liaison sans fil (point d'accès iPhone)

![RDK X5 alimenté, avec la liaison USB-C](images/seance_07/rdk_x5_alimentation_usb.jpg)

- **Liaison filaire de secours :** Ethernet sur USB-C (`usb0`/`usb1`, 192.168.128.10/24, `ssh sunrise@ubuntu.local`).
- **Liaison sans fil :** point d'accès « iPhone de Mikael » (2,4 GHz, « Maximiser la compatibilité » activé, WPA2, sous-réseau 172.20.10.0/28). La carte y obtient l'adresse **172.20.10.2**.

| Problème | Solution |
|---|---|
| `Secrets were required, but not provided` (nmcli sans interface graphique) | Mot de passe enregistré dans le profil système : `wifi-sec.psk-flags 0` |
| `Authentication timed out` après l'association | Profil dédié sur `wlan0` : PMF désactivé (`wifi-sec.pmf`\*), économie d'énergie Wi-Fi désactivée (`802-11-wireless.powersave 2`), IPv6 désactivé, `connection.autoconnect yes`, priorité 10 |
| Puce Wi-Fi bloquée après plusieurs échecs | `nmcli radio wifi off` puis `on`, puis un nouveau scan |
| `Network is unreachable` depuis le Mac | Connecter aussi le Mac au Wi-Fi « iPhone de Mikael » |
| VLC ne se connecte pas | Vérifier que `cam_drone.py` tourne (il s'arrête au bout de la durée choisie), sinon passer par un tunnel SSH : `ssh -L 8080:localhost:8080 sunrise@172.20.10.2` |

\* Dans nmcli, `wifi-sec.pmf` vaut `1` pour désactiver et `0` pour la valeur par défaut. La valeur réellement appliquée se vérifie avec `nmcli -f wifi-sec.pmf con show "iPhone de Mikael"`.

Contraintes :
- après un `sudo poweroff`, il faut débrancher puis rebrancher l'alimentation de la carte (ce n'est pas le cas après un `sudo reboot`) ;
- l'iPhone arrête de diffuser son point d'accès dès que l'écran se verrouille : il faut garder l'écran *Réglages → Partage de connexion* ouvert pendant que la carte se connecte ;
- sans accès NTP, la carte affiche la date du 1er janvier 2000 : `sudo timedatectl set-ntp true`.

### Procédure d'utilisation sans fil

1. Activer le partage de connexion sur l'iPhone (écran allumé) et connecter le Mac au Wi-Fi « iPhone de Mikael ».
2. Débrancher le câble USB-C, puis `ssh sunrise@172.20.10.2`.
3. `cd ~/rdk_model_zoo/samples/vision/ultralytics_yolo26/runtime/python && python3 cam_drone.py 300`.
4. Ouvrir VLC sur `http://172.20.10.2:8080/stream` (avec `--network-caching=50`).

## 8. Bilan

| Objectif | État |
|---|---|
| Conversion du modèle drone/oiseau en `.bin` (960 × 960, INT8) | ✅ |
| Inférence BPU validée sur des images | ✅ |
| Caméra IMX219 + détection en temps réel (≈ 12 FPS) | ✅ |
| Streaming vidéo sans fil (point d'accès iPhone) | ✅ |
| Moteurs soudés sur l'ESC | ✅ |
| Dissipateur et ventilateur du RDK X5 | ❌ À commander |
| Liaison UART/MAVLink avec la Matek H743 | ⏳ Prochaine séance |

**Conclusion :** la chaîne de détection fonctionne de bout en bout sur la carte. La caméra filme, le BPU détecte les drones à environ 12 images par seconde, et le résultat est visible sans fil sur le Mac. Côté mécanique, les 4 moteurs sont soudés sur l'ESC. Le principal point bloquant est la chauffe du RDK X5, qui dépasse 72 °C en quelques minutes sans refroidissement.

## 9. Prochaines étapes

1. **Dissipateur et ventilateur** sur le RDK X5 avant les tests longs : le BPU dépasse 72 °C en quelques minutes sans refroidissement.
2. **MAVLink :** câbler `/dev/ttyS1` (RDK X5) sur un UART libre de la Matek H743-SLIM-V4 (TX↔RX, RX↔TX, GND commun), régler `SERIALx_PROTOCOL = 2` (MAVLink2) et le débit, puis tester avec `pymavlink`.
3. **Suivi de cible :** ajouter un tracker (ByteTrack) et exiger une confirmation sur plusieurs images (par exemple 3 sur 5) avant de suivre une cible.
4. **Optimiser les FPS :** passer l'image NV12 de la caméra directement au modèle, sans conversion en BGR, et répartir le travail sur plusieurs threads. Objectif : 15 à 20 FPS, pour atteindre les 15 images/s du cahier des charges.
5. **Réentraînement air-air :** réentraîner le modèle sur la RTX 2080 Super avec Det-Fly et des vidéos du drone, en ajoutant des oiseaux comme exemples négatifs.
6. **Montage mécanique :** contrôleur de vol, vérification du sens de rotation des moteurs, fixation du RDK X5 et de la caméra.

## Références

- Modèle de détection : https://huggingface.co/illimax/yolo26s-drone
- Images de calibration : https://huggingface.co/datasets/pathikg/drone-detection-dataset
- Dépôt RDK Model Zoo (branche `rdk_x5`) : https://github.com/D-Robotics/rdk_model_zoo
- Rapport de séance 5 : `rapport_seance_5_oral_soudure_ESC.md`
