# 🔍 Détection d'anomalies dans les transactions bancaires

> Projet Data Science complet — Pipeline de détection de fraudes par apprentissage non supervisé

---

## 📌 Présentation

Ce projet implémente un pipeline de détection d'anomalies sur le dataset **Credit Card Fraud Detection** (Kaggle).  
L'objectif est d'identifier des transactions frauduleuses sans labels, en utilisant uniquement des modèles non supervisés.

**Problématique :** avec seulement 0.17% de fraudes parmi 284 807 transactions, comment détecter efficacement les anomalies sans tomber dans le piège de l'accuracy trompeuse ?

---

## 📊 Résultats

![Dashboard récapitulatif](viz_dashboard_final.png)

---

## 🗂️ Structure du projet

```
├── etape1_exploration.ipynb             # Analyse exploratoire & visualisations
├── etape2_preparation.ipynb             # Normalisation & gestion du déséquilibre
├── etape3_modelisation.ipynb  # Isolation Forest, LOF, One-Class SVM
├── etape4_evaluation.ipynb    # Évaluation, courbes ROC/PR, t-SNE
├── etape5_conclusions.ipynb             # Synthèse, coût métier, pistes d'amélioration

```

---

## 🧪 Modèles utilisés

| Modèle | Approche | ROC-AUC |
|---|---|---|
| **Isolation Forest** | Isolation via arbres aléatoires | voir notebook |
| **Local Outlier Factor** | Densité locale des voisins | voir notebook |
| **One-Class SVM** | Frontière autour des données normales | voir notebook |

---

## 🔄 Pipeline

```
Données brutes
    ↓
Exploration & visualisation (EDA)
    ↓
Normalisation (StandardScaler) + Split stratifié
    ↓
Gestion du déséquilibre (SMOTE + Undersampling)
    ↓
Modélisation non supervisée (3 modèles)
    ↓
Évaluation (ROC-AUC, Precision-Recall, F1, t-SNE)
    ↓
Analyse coût métier (FP vs FN)
```

---

## 📈 Métriques clés

- **Métrique principale :** Average Precision (plus robuste que l'accuracy sur données déséquilibrées)
- **ROC-AUC** pour la capacité de discrimination
- **Analyse coût métier** : faux négatif (fraude manquée) vs faux positif (alerte injustifiée)

---

## 🛠️ Stack technique

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-latest-orange?logo=scikit-learn)
![pandas](https://img.shields.io/badge/pandas-latest-150458?logo=pandas)
![matplotlib](https://img.shields.io/badge/matplotlib-latest-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

- `pandas`, `numpy` — manipulation des données
- `scikit-learn` — modèles & métriques
- `imbalanced-learn` — SMOTE & undersampling
- `matplotlib`, `seaborn` — visualisations
- `joblib` — sauvegarde des modèles

---

## 📥 Dataset

Le dataset n'est pas inclus dans ce repo (143 MB).  
Télécharge-le directement sur Kaggle :  
👉 [Credit Card Fraud Detection — Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Place le fichier `creditcard.csv` à la racine du projet avant de lancer les notebooks.

---


## 👤 Auteur

**Saad ELOUTATI**  
Étudiant ingénieur — Projet Data Science  


