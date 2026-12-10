# 🚦 Radar intelligent de sécurité routière : plaques tunisiennes

Système de vision par ordinateur qui analyse une vidéo de circulation : il **détecte et suit les véhicules**, **lit les plaques tunisiennes** (chiffres + mot تونس) avec un **CNN entraîné from scratch**, et vérifie le **port de la ceinture**.
Sortie : une vidéo annotée (plaques floutées) + un fichier CSV des événements.

<!-- Ajouter ici un GIF anonymisé de la vidéo annotée : ![démo](results/demo.gif) -->

## Pipeline
```
Vidéo → détection + suivi des véhicules (YOLOv8s + ByteTrack)
      → détection de la plaque (YOLOv8n)
      → découpage des caractères (OpenCV, 36 réglages)
      → lecture des caractères (CNN from scratch, PyTorch)
      → vote sur plusieurs images → vidéo annotée + CSV
      (+ ceinture : EfficientNet-B0, si la caméra voit le pare-brise)
```

## Résultats (GPU T4 Kaggle)
| Tâche | Modèle | Résultat (test) |
|---|---|---|
| Détection des véhicules (CAVI-14, 14 classes) | YOLOv8s fine-tuné | mAP@0.5 = **0,95** · mAP@0.5:0.95 = 0,69 |
| Détection des plaques (Zindi) | YOLOv8n fine-tuné | voir le notebook |
| Lecture des caractères (11 classes) | CNN from scratch | exactitude ≈ **98 %** |
| Ceinture de sécurité | EfficientNet-B0 fine-tuné | F1 macro = **0,99** (même source d'images) |
| Radar vidéo complet | tous les modèles | **13,4 fps** |

**Limite connue :** le modèle ceinture est excellent sur des images de caméra de surveillance comme celles de son entraînement, mais se trompe sur des photos prises à l'intérieur de la voiture (changement de domaine).

## Contenu du dépôt
| Fichier | Rôle |
|---|---|
| `notebooks/radar_securite_routiere.ipynb` | Projet complet : préparation → entraînement → évaluation de chaque modèle, puis radar vidéo |
| `notebooks/ceinture_entrainement_test.ipynb` | Modèle ceinture seul : entraînement, test sur d'autres datasets, Grad-CAM |

## Lancer le projet
1. Ouvrir le notebook sur **Kaggle**, activer **GPU T4** et **Internet**.
2. Ajouter les datasets avec *Add Input* (chemins dans la cellule 1).
3. *Save Version → Save & Run All* (≈ 2 h).

## Données (non incluses)
- **CAVI-14** : détection d'objets routiers
- **Zindi, Tunisian licence plates** : détection et reconnaissance des plaques (données soumises à la licence Zindi, non redistribuées)
- **Driver seat belt detection** (Kaggle, lavdeep1234) : ceinture

## Vie privée
Les plaques sont **floutées** dans la vidéo et **masquées** dans les CSV (`*** TN **47`), conformément à la loi organique n° 2004-63 sur la protection des données personnelles.

## Technologies
Python · PyTorch · Ultralytics YOLOv8 · ByteTrack · OpenCV · scikit-learn · Kaggle

## Auteur
**Mohamed Amine Mhirsi**, ingénieur Data Science & IA, Tunis
