# Task 3: Linear Regression

## Objective
Implement Simple and Multiple Linear Regression using Scikit-learn to predict house prices.

## Dataset
USA Housing Dataset (`Housing.csv`), containing 545 records and 13 original columns.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Tasks Performed
1. Loaded and explored the housing dataset.
2. Checked for missing values.
3. Encoded categorical variables using Pandas `get_dummies()`.
4. Implemented Simple Linear Regression using area as the input feature.
5. Split the data into training and testing sets.
6. Implemented Multiple Linear Regression using all available predictor features.
7. Evaluated both models using MAE, MSE, and R².
8. Visualized regression results.
9. Analyzed model coefficients.

## Model Performance

| Metric | Simple Regression | Multiple Regression |
|---|---:|---:|
| MAE | 1,474,748.13 | 970,043.40 |
| MSE | 3,675,286,604,768.19 | 1,754,318,687,330.66 |
| R² Score | 0.273 | 0.653 |

## Key Findings
- Multiple Linear Regression performed better than Simple Linear Regression.
- Using multiple house features improved prediction accuracy.
- The multiple regression model achieved an R² score of approximately 0.653.
- Bathrooms, air conditioning, and hot water heating had large positive coefficients.
- Unfurnished status had a negative coefficient relative to the reference category.

## Conclusion
Multiple Linear Regression performed better on the test dataset because it considered several factors affecting house prices instead of relying only on area.

## Project Files
- `linear_regression.ipynb` – Jupyter Notebook containing the analysis and models.
- `dataset/Housing.csv` – Original housing dataset.
- `screenshots/` – Project screenshots.