# Used Car Price Prediction Using XGBoost Regression

This project provides an end-to-end machine learning pipeline to predict the fair market value (selling price) of used cars in India based on the CarDekho dataset .

## Project Structure
All project components, including documentation, data analysis, feature engineering, modeling, and evaluation, are consolidated into a single Jupyter Notebook: `Used_Car_Price_Prediction.ipynb`.

## Key Features
- **Exploratory Data Analysis (EDA)**: Visualizations of price distribution, brand popularity, and feature correlations.
- **Data Preprocessing**: Handling categorical variables and cleaning data.
- **Modeling**: Training an **XGBoost Regressor** with hyperparameter tuning via `GridSearchCV` for optimal performance.
- **Evaluation**: Comprehensive metrics including MAE, RMSE, and R² score.
- **Model Persistence**: Code provided within the notebook to save and load the trained model as a `.pkl` file.

## How to Run
1. Ensure you have the required libraries installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib
   ```
2. Open `Used_Car_Price_Prediction.ipynb` in Jupyter Notebook or VS Code.
3. Run the cells sequentially to reproduce the analysis and training results.

## Repository
The code is hosted on GitHub: [Used-Car-Price-Prediction-Using-XGBoost-Regression](https://github.com/imrup9/Used-Car-Price-Prediction-Using-XGBoost-Regression)

---
*Generated with Claude Code*
