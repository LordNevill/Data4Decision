# Data4Decision — EY AI & Data Challenge 2026

Team: Hermann & Neville

Water quality prediction of **total alkalinity (TA)**, **electrical conductivity (EC)** and **dissolved reactive phosphorus (DRP)** from Landsat satellite data and TerraClimate climate data.

**Leaderboard score: 0.3629** (mean R² across TA, EC and DRP)

## Approach

- **Features**: 13 variables (Landsat, TerraClimate, temporal and geographic)
- **TA and EC**: Random Forest
- **DRP**: best model among Random Forest, XGBoost and LightGBM, selected on an 80/20 split
- **Validation**: 80/20 `train_test_split` (`random_state=42`)

## Repository contents

| File | Description |
|---|---|
| `solution_finale.py` | Full pipeline: data preparation, training, prediction and charts |
| `water_quality_training_dataset.csv` | Water quality measurements (training targets) |
| `landsat_features_training.csv` / `landsat_features_validation.csv` | Landsat features |
| `terraclimate_features_training.csv` / `terraclimate_features_validation.csv` | TerraClimate features |
| `submission_template.csv` | Submission template (200 locations) |
| `Data4Decision_10minutes.pdf` | 10-minute presentation (in French) |
| `FICHE_SYNTHÉTIQUE.pdf` | Project summary sheet (in French) |
| `IMAGE PITCH_180secondes.jpg` | 180-second pitch visual |

## Usage

```bash
pip install -r requirements.txt
python solution_finale.py
```

XGBoost and LightGBM are optional: without them, the script uses Random Forest only.

The script produces:

- `submission_finale.csv`: TA, EC and DRP predictions for the 200 validation locations
- `stats_descriptives.png`: descriptive statistics of the training data
- `pred_vs_obs.png`: predicted vs. observed values on the 80/20 split
