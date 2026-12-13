# Climate-Resilient Crop Yield Prediction (Data Mining Project)

Predicts crop yield (tons/hectare) from environmental and farming features, and compares three models.

## Team
- Khadija Tul Kubra (BAI-23F-013)
- Moazzam Ali (BAI-23F-015)
- Anas Khan (BAI-23F-049)

BS Artificial Intelligence and Mathematical Sciences, SMIU

## Dataset
Kaggle crop yield dataset: https://www.kaggle.com/datasets/majidiqbalvhr/crop-yield-dataset
(1,000,000 rows, 9 features, target: Yield_tons_per_hectare). The file is not included here because of its size. Download `crop_yield.csv` and place it next to the notebook. 200,000 rows are used for modelling by default.

## What the notebook covers
- Preprocessing: missing values, duplicates, one-hot encoding, train/test split (80/20), Min-Max scaling fitted on training data only
- EDA: yield distribution, correlation heatmap, scatter plots, category averages, outlier check
- Models: Linear Regression, Random Forest, CNN (Conv1D)
- Metrics: RMSE, MAE, R² (in tons/hectare)

## Results

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Baseline (mean) | 1.6989 | 1.3890 | 0.0000 |
| Linear Regression | 0.5006 | 0.3990 | 0.9132 |
| Random Forest | 0.5090 | 0.4059 | 0.9102 |
| CNN (Conv1D) | 0.5041 | 0.4018 | 0.9120 |

Linear Regression performed best, but all three models are very close. Rainfall is the most important feature, followed by fertilizer and irrigation.

## How to run
1. Download the dataset from the Kaggle link above.
2. Install the requirements: `pip install -r requirements.txt`
3. Open `Data_Mining_Project.ipynb` in Google Colab or Jupyter and run all cells.
