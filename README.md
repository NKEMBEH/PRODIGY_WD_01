# PRODIGY_WD_01

Implement a linear Regression Model to predict the prices of houses based on their square footage and the number of bedrooms and bathrooms

## Data

The [Kaggle House Prices dataset](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques).

- `train.csv` – the training data used in the notebook
- `house-prices-advanced-regression-techniques.zip` – the full original download (also has `test.csv` and `data_description.txt`)

## What the notebook does

1. Loads `train.csv` and looks at the data with scatter and box plots.
2. Removes two outliers (house `Id` 636 and 1299).
3. Uses three features to predict `SalePrice`:
   - `1stFlrSF` – first-floor area (square feet)
   - `FullBath` – number of full bathrooms
   - `BedroomAbvGr` – number of bedrooms
4. Splits the data 70% train / 30% test and trains a `LinearRegression` model.
5. Checks the results with error plots and an actual-vs-predicted plot.

## Results (test set)

| Metric | Value |
|---|---|
| R² | 0.50 |
| Mean squared error | ≈ 2.59 × 10⁹ |

Model coefficients:

| Feature | Coefficient |
|---|---|
| 1stFlrSF | +103.5 per square foot |
| FullBath | +57,229 per bathroom |
| BedroomAbvGr | −3,484 per bedroom |

With only three features, the model explains about half of the price changes. Adding more features (for example overall quality or year built) would likely improve it.

## How to run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn notebook
jupyter notebook PRODIGY_WD_01.ipynb
```

Run the notebook from this folder so it can find `train.csv`.
