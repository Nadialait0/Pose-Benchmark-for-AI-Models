# 🤖 PoseBench-AI

## 📘 Description du projet

### 🧩 Problématique
La **détection de pose humaine** est une tâche essentielle en vision par ordinateur : elle permet d’extraire les **positions des articulations du corps** à partir d’images ou de séquences vidéo.  
Cependant, plusieurs modèles coexistent — chacun avec ses avantages (vitesse, précision, légèreté, stabilité).  
Ce projet vise à **évaluer expérimentalement** les principaux modèles open-source afin d’identifier le **meilleur compromis performance/latence** selon les besoins (temps réel, embarqué, analyse vidéo…).

---

### 🎯 Objectif
Comparer différents modèles de détection de pose sur **image fixe** et **séquence vidéo**, en mesurant :

- Temps d’inférence moyen (latence en ms)  
- FPS (images par seconde)  
- Consommation mémoire (RAM)  
- Taille du modèle  
- Stabilité temporelle (jitter %)  
- Utilisation GPU  

---

### 🧪 Modèles testés
| Framework / Modèle | Type | Particularité principale |
|--------------------|------|--------------------------|
| MoveNet Lightning (TensorFlow Hub) | Single Pose | Très rapide (≈ 32 FPS) |
| MoveNet Thunder | Single Pose | Plus stable, mais 3× plus lent |
| BlazePose (MediaPipe) | Full Body 3D | Robuste et multiplateforme |
| YOLOv8-Pose (Ultralytics) | Multi-personne | Léger, facile à déployer |
| DeepLabV3-ResNet101 | Segmentation | Précis mais lent sur CPU |
| OpenPose COCO (Caffe) | Multi-personne | Référence historique |

---

### ⚙️ Méthodologie des tests
- **Environnement** : Google Colab (CPU/GPU)  
- **Nombre d’itérations** : 50 inférences par modèle  
- **Images utilisées** : échantillon statique (pose complète)  
- **Métriques collectées** : latence, FPS, RAM, taille modèle, stabilité  
- **Sortie visuelle** : images annotées (squelette / keypoints)

---

### 📊 Résumé des résultats
- **MoveNet Lightning** → meilleur ratio vitesse / précision  
- **BlazePose** → plus riche en landmarks (33 points 3D)  
- **YOLOv8-Pose** → très compact mais plus lent  
- **OpenPose / DeepLab** → puissants mais inadaptés au temps réel sur CPU  

---

### 💬 Conclusion
> - MoveNet Lightning est le plus adapté pour les applications **temps réel** (caméra, VR, web interactif).  
> - BlazePose reste excellent pour des analyses **multimodales** (corps + visage + mains).  
> - YOLOv8-Pose est intéressant pour des cas **légers embarqués**.  
> - Les modèles lourds comme DeepLab et OpenPose sont réservés à des traitements **offline**.
