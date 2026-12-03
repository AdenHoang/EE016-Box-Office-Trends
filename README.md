# EE016-Box-Office-Trends
# Analyzing Trends in Movie Box Office Success (EE016)

**Authors:** Julius Adrian Ramos, Samantha Ashelin Nepomuceno, Aden Hoang  
**Course:** EE016 — Data Science for Engineering Applications, University of California, Riverside

## Project Overview
This project analyzes how production budget and movie genre influence domestic (U.S.) and global box office earnings for U.S. films released between 2000 and 2024. Using regression analysis, we predict box office revenue and compare the performance of Linear Regression, Polynomial Regression, and Artificial Neural Networks (ANN).

## Dataset
- **Source:** [Movie Dataset for Analytics & Visualization (Kaggle)](https://www.kaggle.com/datasets/mjshubham21/movie-dataset-for-analytics-and-visualization)
- **Filtered Subset:** 378,244 U.S. movies released between 2000 and 2024 (zero missing values).
- *(Note: A sample CSV is included in this repository if the full 999,999-row file exceeds GitHub's file size limit; the full dataset can be downloaded from the Kaggle link above.)*

## Files in This Repository
- `EE016_BoxOfficeTrends_Project.ipynb` — Full Google Colab notebook covering data cleaning, exploratory visualizations, feature selection, regression modeling, and hyperparameter tuning.
- `movies_dataset_sample.csv` — Sample of the filtered dataset used in the notebook.

## Libraries & Tools Used
- **Python Libraries:** Pandas, NumPy, Matplotlib, Scikit-learn (`LabelEncoder`, `StandardScaler`, `PolynomialFeatures`, `LinearRegression`, `SelectKBest`, `chi2`), TensorFlow / Keras (`Sequential`, `Dense`)
- **Tools:** Google Colab, Kaggle, Google Workspace

## Key Results (80/20 Train/Test Split)
- **US Box Office vs. Budget:** Linear Regression (`R² = 0.7745`) and Polynomial Regression (`R² = 0.7745`) slightly outperformed ANN (`R² = 0.7695`).
- **Global Box Office vs. Budget:** Linear Regression (`R² = 0.7989`) and Polynomial Regression (`R² = 0.7989`) slightly outperformed ANN (`R² = 0.7928`).
- **Hyperparameter Tuning:** Testing Polynomial Regression across degrees 1–4 showed nearly flat test `R²` (`0.7745`), confirming that a degree-1 linear relationship captures the budget-to-revenue trend without overfitting.
