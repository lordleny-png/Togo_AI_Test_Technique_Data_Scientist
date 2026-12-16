# Togo_AI_Test_Technique_Data_Scientist
# Test pratique – Data Scientist / AI Engineer 2026

## Contenu du projet

- `Togo_AI_Test_conforme_enonce.ipynb` : notebook d'analyse, de modélisation et de prédiction.
- `data/train.csv` : données d'entraînement 2025.
- `data/test.csv` : données de test 2026.
- `data/data_descriptions.csv` : dictionnaire des variables.
- `requirements.txt` : dépendances Python.
- `predictions.csv` : probabilités prédites pour les 6 000 clients du jeu de test.
- `note_synthese.md` : synthèse des résultats obtenus.

## Installation

Python 3.10 ou plus récent est recommandé.

Créer un environnement virtuel :

```bash
python -m venv .venv
```

Activer l'environnement sous Windows :

```bash
.venv\\Scripts\\activate
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Lancer Jupyter :

```bash
jupyter notebook
```

Ouvrir `Togo_AI_Test_Technique.ipynb`.
   ## Structure du projet

```text
customer-churn-prediction/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── data_descriptions.csv
│
├── customer_churn_prediction.ipynb
├── predictions.csv
├── requirements.txt
└── README.md
```

## Exécution

1. Conserver le dossier `data/` à côté du notebook.
2. Ouvrir le notebook dans Jupyter.
3. Exécuter toutes les cellules dans l'ordre (`Kernel` > `Restart & Run All`).
4. Le notebook produit `predictions.csv` dans le dossier courant.

## Méthodologie en bref

- Analyse de qualité et traitement documenté des anomalies.
- Analyse de la campagne sur le dernier snapshot de chaque client.
- Test de Mann–Whitney sur le dernier snapshot de chaque client pour éviter de traiter les snapshots répétés comme indépendants.
- Découpage temporel : apprentissage (janvier-août), réglage du seuil (septembre-octobre), évaluation finale (novembre-décembre).
- Régression logistique comme modèle de référence, puis Random Forest.
- Calibration des probabilités et choix du seuil sur la période de réglage.
- Évaluation finale sur une période non utilisée pour l'entraînement ou le choix du seuil.

## Reproductibilité

Les graines aléatoires sont fixées à `42`. Le prétraitement est inclus dans les pipelines pour que les imputations et encodages soient appris sur les seules données d'apprentissage.
