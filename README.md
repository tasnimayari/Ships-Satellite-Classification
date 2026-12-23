# Ships Satellite Classification 🚢

## Présentation

Projet pédagogique de Deep Learning consacré à la classification binaire de navires dans des images satellitaires RGB à l'aide d'un réseau de neurones convolutif (CNN) léger.

L'objectif est de reconnaître la présence ou l'absence d'un navire dans une image de **80 × 80 pixels**, tout en étudiant les performances et les limites du modèle.

## Dataset

- **Dataset :** Ships in Satellite Imagery (ShipsNet)
- **Images utilisées :** 1 600
- **Classes :** Navire / Sans navire
- **Format :** RGB, 80 × 80 pixels
- **Répartition :** 400 images positives et 1 200 images négatives.

Source : [ShipsNet – Hugging Face](https://huggingface.co/datasets/jonathan-roberts1/Ships-In-Satellite-Imagery)

## Méthodologie

1. Chargement et préparation des images.
2. Normalisation des données.
3. Séparation en ensembles d'entraînement, validation et test.
4. Construction d'un CNN léger à trois couches convolutives.
5. Entraînement et suivi des courbes de perte.
6. Évaluation et analyse des erreurs.

## Technologies utilisées

- Python
- PyTorch
- NumPy
- Matplotlib
- Scikit-learn
- Hugging Face Datasets
- Jupyter Notebook / Google Colab

## Évaluation

Les performances sont étudiées à travers :

- Accuracy
- Precision
- Recall
- F1-score
- Matrice de confusion

Une comparaison avec un classifieur de référence est également réalisée afin d'évaluer l'intérêt réel du CNN.

## Environnement

Le projet est conçu pour fonctionner sur un ordinateur standard, sans GPU dédié. Google Colab peut également être utilisé.

## Objectifs pédagogiques

- Comprendre le fonctionnement d'un CNN.
- Appliquer le Deep Learning à des images satellitaires.
- Évaluer un modèle de classification binaire.
- Analyser les erreurs et les limites d'un modèle.

## Licence du dataset

Le dataset ShipsNet est distribué sous licence **CC BY-SA 4.0**. Consulter les conditions de réutilisation de la source originale.

---
