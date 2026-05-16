# DevelopersHub AI/ML Engineering Internship Tasks

Completed tasks for the **DevelopersHub Corporation AI/ML Engineering Internship**.

---

## ✅ Tasks Completed (3/6)

---

### Task 1: Exploring and Visualizing the Iris Dataset

**Objective:** Load, inspect, and visualize the Iris dataset to understand data trends and distributions.

**Dataset:** Iris Dataset (loaded via seaborn)

**Key Steps:**
- Loaded dataset using pandas; printed shape, columns, `.head()`, `.info()`, `.describe()`
- Created scatter plots showing feature relationships (sepal & petal dimensions)
- Generated histograms per species to show value distributions
- Built box plots and violin plots to detect outliers per class
- Drew a correlation heatmap across all 4 numeric features

**Key Findings:**
- No missing values in the dataset
- Iris Setosa is clearly separable from other species based on petal dimensions
- Petal length and petal width are highly correlated (r ≈ 0.96)
- Versicolor and Virginica show partial overlap in feature space

**Libraries:** pandas, numpy, matplotlib, seaborn

---

### Task 3: Heart Disease Prediction

**Objective:** Build a classification model to predict whether a patient is at risk of heart disease.

**Dataset:** Heart Disease UCI Dataset (Cleveland) — fetched via UCI ML Repository URL

**Models Applied:**
- Logistic Regression
- Decision Tree Classifier (max_depth=5)

**Key Steps:**
- Handled missing values in `ca` and `thal` using median imputation
- Performed EDA: age distribution, gender breakdown, chest pain types, feature correlations
- Scaled features with StandardScaler before Logistic Regression
- Evaluated using Accuracy, ROC-AUC, Confusion Matrix, and Classification Report
- Analyzed feature importances (Decision Tree) and coefficients (Logistic Regression)

**Key Results:**

| Model | Accuracy | ROC-AUC |
|---|---|---|
| Logistic Regression | ~85% | ~0.92 |
| Decision Tree | ~80% | ~0.85 |

**Top Predictors:** Chest pain type (`cp`), max heart rate (`thalach`), vessels colored by flourosopy (`ca`), thal, oldpeak

**Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn

---

### Task 6: House Price Prediction

**Objective:** Predict median house prices using property features like income, location, and size.

**Dataset:** California Housing Dataset (built into scikit-learn — ~20,640 samples)

**Models Applied:**
- Linear Regression
- Gradient Boosting Regressor (n_estimators=200, learning_rate=0.1)

**Key Steps:**
- Feature engineering: added `bedrooms_per_room` and `population_per_house` ratios
- EDA: price distribution, geographic scatter plot, income vs price scatter, feature correlations
- Scaled features for Linear Regression; tree model used raw features
- Evaluated using MAE, RMSE, and R² Score
- Visualized actual vs predicted prices and residual plots

**Key Results:**

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | ~$53,000 | ~$72,000 | ~0.60 |
| Gradient Boosting | ~$38,000 | ~$53,000 | ~0.81 |

**Top Predictors:** Median income (`MedInc`), Latitude, Longitude, average occupants per house

**Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn

---

## 🗂️ Repository Structure

```
├── Task1_Iris_EDA.ipynb
├── Task3_Heart_Disease_Prediction.ipynb
├── Task6_House_Price_Prediction.ipynb
└── README.md
```

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/developershub-aiml-internship.git
   cd developershub-aiml-internship
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

3. Open any notebook:
   ```bash
   jupyter notebook Task1_Iris_EDA.ipynb
   ```

> **Note for Task 3:** The dataset is fetched automatically from the UCI ML Repository — no manual download needed.

---

## 📦 Dependencies

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

*Submitted for DevelopersHub Corporation AI/ML Engineering Internship | Due: 5th June 2026*
