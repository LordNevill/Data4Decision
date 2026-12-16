# Data4Decision — EY AI & Data Challenge 2026

Équipe : Hermann & Neville

Prédiction de la qualité de l'eau (alcalinité totale **TA**, conductivité électrique **EC** et phosphore réactif dissous **DRP**) à partir de données satellitaires Landsat et climatiques TerraClimate.

**Score leaderboard : 0.3629** (R² moyen sur TA, EC et DRP)

## Approche

- **Variables** : 13 variables (Landsat, TerraClimate, temporelles et géographiques)
- **TA et EC** : Random Forest
- **DRP** : meilleur modèle parmi Random Forest, XGBoost et LightGBM, choisi sur un découpage 80/20
- **Validation** : `train_test_split` 80/20 (`random_state=42`)

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `solution_finale.py` | Script complet : préparation des données, entraînement, prédiction et graphiques |
| `water_quality_training_dataset.csv` | Mesures de qualité de l'eau (cibles d'entraînement) |
| `landsat_features_training.csv` / `landsat_features_validation.csv` | Variables Landsat |
| `terraclimate_features_training.csv` / `terraclimate_features_validation.csv` | Variables TerraClimate |
| `submission_template.csv` | Modèle de fichier de soumission (200 points) |
| `Data4Decision_10minutes.pdf` | Présentation (10 minutes) |
| `FICHE_SYNTHÉTIQUE.pdf` | Fiche synthétique du projet |
| `IMAGE PITCH_180secondes.jpg` | Visuel du pitch de 180 secondes |

## Exécution

```bash
pip install -r requirements.txt
python solution_finale.py
```

XGBoost et LightGBM sont facultatifs : sans eux, le script utilise seulement Random Forest.

Le script produit :

- `submission_finale.csv` : prédictions TA, EC et DRP pour les 200 points de validation
- `stats_descriptives.png` : statistiques descriptives des données d'entraînement
- `pred_vs_obs.png` : valeurs prédites et observées sur le découpage 80/20
