# House Price Prediction using Linear Regression

A machine learning project that develops a Linear Regression model to predict house prices based on various features from a Kaggle dataset.

## Project Overview

This project implements a complete machine learning pipeline for house price prediction, including:

- Data loading and exploration
- Data preprocessing and feature engineering
- Linear Regression model training
- Model evaluation with multiple metrics
- Visualization of results
- Price predictions on test data

## Dataset

**Dataset Used:** [Ames Housing Dataset - House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data)

This dataset contains house sale prices and features for residential properties in Ames, Iowa.

**Alternative Datasets:**

- [Bengaluru House Price Data](https://www.kaggle.com/datasets/amitabhajoy/bengaluru-house-price-data)
- [California Housing Prices](https://www.kaggle.com/datasets/codebreaker619/california-housing-prices)

### Dataset Requirements

- CSV format
- Target column: `SalePrice`
- Mix of numeric and categorical features
- Rows: 1,460+ (Ames dataset contains 1,460 houses)

## Project Structure

```
house-price-prediction/
├── house_price_regression.ipynb    # Main Jupyter notebook with implementation
├── data/
│   └── dataset.csv                 # Kaggle dataset (Ames Housing Data)
├── models/
│   ├── linear_regression.pkl       # Trained Linear Regression model
│   ├── feature_names.pkl           # Feature column names used in model
│   └── model_evaluation_plots.png   # Evaluation visualizations (4-panel plot)
├── venv/                           # Python virtual environment (if created locally)
├── requirements.txt                # Python dependencies
├── README.md                        # This file
├── LICENSE                          # MIT License
└── .gitignore                       # Git ignore rules
```

## Installation

### Prerequisites

- Python 3.9 or higher
- pip (Python package manager)

### Setup Instructions

1. **Clone the repository:**

   ```bash
   git clone https://github.com/VipulMadavi/house-price-prediction.git
   cd house-price-prediction
   ```

2. **Create a virtual environment (optional but recommended):**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Download the dataset:**
   - Visit [Kaggle House Prices Dataset](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data)
   - Download the `train.csv` file
   - Place it in the `data/` folder and rename to `dataset.csv`

## Usage

### Running the Notebook

1. **Start Jupyter:**

   ```bash
   jupyter notebook
   ```

2. **Open the notebook:**
   - Navigate to `house_price_regression.ipynb` in your browser
   - Run all cells sequentially (Cell → Run All)

### What the Notebook Does

The notebook executes 9 main steps:

1. **Import Libraries** - Load all required packages
2. **Load Dataset** - Read CSV and display basic info
3. **Explore Data** - EDA with statistics and missing value analysis
4. **Preprocessing** - Handle missing values and drop irrelevant columns
5. **Feature Engineering** - Apply one-hot encoding to categorical variables
6. **Train-Test Split** - Split data (80% train, 20% test)
7. **Train Model** - Train Linear Regression model
8. **Evaluate Model** - Calculate MAE, MSE, RMSE, R² metrics
9. **Visualization** - Create plots and make predictions

## Model Metrics

### Performance Metrics Explained

- **MAE (Mean Absolute Error):** Average absolute difference between predicted and actual values
  - Formula: $\text{MAE} = \frac{1}{n}\sum_{i=1}^{n}|y_i - \hat{y}_i|$
- **MSE (Mean Squared Error):** Average of squared differences
  - Formula: $\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2$
- **RMSE (Root Mean Squared Error):** Square root of MSE (same units as target)
  - Formula: $\text{RMSE} = \sqrt{\text{MSE}}$
- **R² Score:** Proportion of variance explained by the model (0-1 scale)
  - Formula: $R^2 = 1 - \frac{\sum(y_i - \hat{y}_i)^2}{\sum(y_i - \bar{y})^2}$
  - R² > 0.8: Excellent
  - R² > 0.6: Good
  - R² > 0.4: Moderate
  - R² < 0.4: Poor

## Key Features

### Feature Importance

The model identifies the most influential features in predicting house prices:

- Numeric features (e.g., square footage, number of rooms)
- Categorical features (e.g., neighborhood, house style)

Top features are determined by model coefficients and visualized in the evaluation plots.

## Visualizations

The notebook generates 4 key visualizations saved to `models/model_evaluation_plots.png`:

1. **Actual vs Predicted** - Scatter plot showing prediction accuracy
2. **Residual Plot** - Shows prediction errors distribution
3. **Residual Distribution** - Histogram of prediction errors
4. **Feature Importance** - Top 10 most important features

## Key Insights

### Expected Model Performance

- A well-trained model typically achieves R² between 0.7-0.9
- RMSE is usually in the range of $20,000-$50,000 depending on dataset
- Key insight: "House size and location are among the strongest predictors of price"

### Model Interpretation

- **Positive Coefficients:** Features that increase predicted price
- **Negative Coefficients:** Features that decrease predicted price
- **Magnitude:** Larger coefficient values indicate stronger impact

## Troubleshooting

### Common Issues

**Issue: FileNotFoundError for dataset.csv**

- Solution: Ensure `data/dataset.csv` exists. Download from Kaggle and place in the correct folder.

**Issue: Module not found errors**

- Solution: Run `pip install -r requirements.txt` in your virtual environment

**Issue: Target column not found**

- Solution: Verify your dataset has a price column. Update `target_col` variable in Step 5 if needed.

**Issue: Memory error with large datasets**

- Solution: Consider sampling the data or using a machine with more RAM

## Next Steps for Enhancement

1. **Feature Scaling:** Apply StandardScaler for normalized results
2. **Regularization:** Try Ridge or Lasso regression to prevent overfitting
3. **Advanced Models:** Experiment with Random Forest, Gradient Boosting, or Neural Networks
4. **Hyperparameter Tuning:** Use GridSearchCV for optimal parameters
5. **Cross-Validation:** Implement k-fold cross-validation for robust evaluation
6. **Web Deployment:** Create a Flask/Django app to serve predictions

## Dependencies

- **pandas** >= 1.3.0 - Data manipulation
- **numpy** >= 1.20.0 - Numerical computations
- **matplotlib** >= 3.4.0 - Basic plotting
- **seaborn** >= 0.11.0 - Statistical visualizations
- **scikit-learn** >= 0.24.0 - Machine learning models
- **jupyter** >= 1.0.0 - Notebook environment

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## Author

**Vipul Madavi**

- GitHub: [@VipulMadavi](https://github.com/VipulMadavi)
- Project Repository: [house-price-prediction](https://github.com/VipulMadavi/house-price-prediction)

## Acknowledgments

- **Kaggle** - For providing quality datasets
- **scikit-learn** - For excellent machine learning library
- **Pandas & NumPy** - For data manipulation tools
- **Matplotlib & Seaborn** - For visualization capabilities

## Questions & Support

For questions or issues:

- Open an issue on [GitHub Issues](https://github.com/VipulMadavi/house-price-prediction/issues)
- Check the troubleshooting section above

### **Acknowledgments**

This project was developed as part of the internship submission for **QSkills**. Special thanks to the mentors and the QSkills team for their guidance and support.

---

**Submitted By**: Vipul Madavi  
**Date**: January 31 , 2026
