# rca_act1-new-
# CIE 2 – Activity 1: Multiple Linear Regression

## Student Details

- **Name:** Parth Ashok Bhadale
- **Roll Number:** AD3115
- **Subject:** Regression and Classification Algorithms
- **Unit:** Unit I – Regression Foundations & Linear Regression
- **Activity:** Activity 1 – Multiple Linear Regression
- **Marks:** 5

## 1. Objective

To understand how multiple independent numerical variables influence a continuous target variable using Multiple Linear Regression.

This activity involves performing manual least squares calculations, implementing regression models using Python libraries, comparing single-feature and multiple-feature models, interpreting coefficients, checking assumptions, detecting multicollinearity and evaluating model performance.

## 2. Dataset Information

**Dataset Name:** California Housing Dataset

**Dataset Source:** Scikit-learn

**Dataset Link:** https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset

- Total Records: 20,640
- Total Columns: 9
- Input Features: 8
- Target Variable: MedHouseVal

### Input Features

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average rooms per household |
| AveBedrms | Average bedrooms per household |
| Population | Block group population |
| AveOccup | Average household occupancy |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

**Target Variable:** MedHouseVal – Median house value (in units of $100,000).

## 3. Technologies and Libraries Used

- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## 4. Implementation Steps

The following steps are performed in this activity:

1. Dataset selection and loading.
2. Data inspection and cleaning.
3. Data visualization using scatter plots.
4. Correlation matrix and heatmap.
5. Manual Multiple Linear Regression calculation using the normal equation.
6. Model implementation using Scikit-learn.
7. Comparison between single-feature and multiple-feature regression.
8. Coefficient and intercept interpretation.
9. Prediction and model evaluation.
10. Residual analysis and multicollinearity detection using VIF.
11. Prediction for a new house record.
12. Final conclusion and limitations.

## 5. Manual Calculation

Manual calculations are performed using 8 observations and two independent features:

- X1 = MedInc
- X2 = HouseAge
- Y = MedHouseVal

The normal equation is:

**b = (XᵀX)⁻¹ Xᵀy**

The regression equation is:

**Y = b0 + b1X1 + b2X2**

The manually calculated coefficients are verified using the Scikit-learn LinearRegression library.

## 6. Model Evaluation Metrics

The models are evaluated using the following metrics:

- **MAE:** Mean Absolute Error.
- **MSE:** Mean Squared Error.
- **RMSE:** Root Mean Squared Error.
- **R² Score:** Measures the model's explanatory performance compared with a mean-based baseline.
- **Adjusted R²:** Measures model performance while penalizing unnecessary features.

Both single-feature and multiple-feature models are compared using test data.

## 7. Visualization and Analysis

The notebook includes:

- Feature-wise scatter plots.
- Correlation heatmap.
- Residual plot.
- Residual distribution histogram.
- Actual vs Predicted plot.
- Variance Inflation Factor (VIF) analysis.

These visualizations help understand relationships between variables, model errors and possible multicollinearity.

## 8. Conclusion

Multiple Linear Regression is used to predict house values based on several numerical input features.

The activity demonstrates how multiple variables jointly influence a continuous target. Manual calculations are verified using Python libraries, and the single-feature model is compared with the multiple-feature model using regression evaluation metrics.

Residual analysis and VIF are used to examine model assumptions and multicollinearity.

The activity also highlights that adding more features does not always improve model performance. Linear Regression may not capture complex non-linear relationships, and predictions outside the training data range may be unreliable.

## 9. GitHub Profile

**GitHub:** https://github.com/complexiota.

---

**Submitted By:** Parth Ashok Bhadale  
**Roll Number:** AD3115  
**Activity:** CIE 2 – Activity 1  
**Topic:** Multiple Linear Regression
