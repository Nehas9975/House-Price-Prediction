# 🏡 House Price Prediction Machine Learning Pipeline

A complete end-to-end machine learning pipeline built to predict residential house prices using Python, Scikit-Learn, Pandas, and Seaborn, developed as part of the Oasis Infobyte Data Analytics Internship.

---

## 📌 Project Overview
Predicting house prices accurately requires a structured data science workflow ranging from exploratory data analysis (EDA) and feature engineering to model building and rigorous evaluation. This project implements a **Linear Regression** pipeline (along with a regularized model comparison) to analyze key housing attributes like area, bathrooms, stories, and amenities to estimate market property values.

---

## 🎯 Objectives
* Perform comprehensive Exploratory Data Analysis (EDA) including null value checks, descriptive statistics, and target variable distribution.
* Justify feature selection and explain how characteristics like living area and infrastructure influence market pricing.
* Handle categorical variables using **One-Hot Encoding** (`pd.get_dummies()`).
* Build a **Correlation Heatmap** to identify features most strongly correlated with house prices.
* Split the dataset using an 80/20 train-test ratio for unbiased model validation.
* Train a multiple **Linear Regression** model using Scikit-Learn.
* Evaluate performance using industry-standard metrics: **Mean Squared Error (MSE)**, **Root Mean Squared Error (RMSE)**, and **$R^2$ Score**.
* Visualize results through **Actual vs. Predicted** scatter plots and **Residual plots** to check for error randomness.
* Analyze model **Coefficients** to determine which features have the highest positive or negative impact on property prices.

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **Python** | Core Programming Language |
| **Pandas & NumPy** | Data Manipulation & Numerical Calculations |
| **Matplotlib & Seaborn** | Data Visualization & Statistical Plots |
| **Scikit-Learn** | Machine Learning Pipeline (`LinearRegression`, Metrics, Splitting) |
| **Jupyter Notebook** | Development & Execution Environment |

---

## 📂 Project Structure

```text
TASK 3 (House Price Prediction)/
│
├── dataset/
│   └── Housing.csv
│
├── notebooks/
│   └── House_Price_Prediction.ipynb
│
├── project_screenshots/
│   ├── price_distribution.png
│   ├── correlation_heatmap.png
│   ├── actual_vs_predicted.png
│   └── residual_plot.png
│
├── README.md
└── requirements.txt

```

---

## 🔄 Project Workflow

```text
Raw Housing Dataset (Housing.csv)
                    │
                    ▼
Exploratory Data Analysis (EDA) & Null Check
                    │
                    ▼
Categorical Encoding (One-Hot Encoding)
                    │
                    ▼
Correlation Heatmap Analysis
                    │
                    ▼
Train/Test Split (80% Training, 20% Testing)
                    │
                    ▼
Model Training (Multiple Linear Regression)
                    │
                    ▼
Model Evaluation (MSE, RMSE, R² Score)
                    │
                    ▼
Visualizations (Actual vs. Predicted & Residual Analysis)
                    │
                    ▼
Coefficient Impact & Feature Interpretation

```

---

## 📊 Visualisations & Screenshots

### 1. Target Variable Distribution (House Prices)

### 2. Correlation Heatmap

### 3. Actual vs. Predicted Prices

### 4. Residual Plot

---

## 💡 Key Insights & Technical Findings

* **Primary Price Drivers:** Features such as total living `area`, number of `bathrooms`, `stories`, and amenities like `airconditioning` exhibit the strongest positive correlation with house prices.
* **Model Performance:** The baseline Linear Regression model achieves a solid **$R^2$ Score** (around 0.65+), indicating that a significant portion of variance in house prices is effectively captured by the selected structural and locational features.
* **Residual Analysis:** The residual scatter plot demonstrates a relatively random distribution around the zero error line, confirming that the linear assumptions hold reasonably well for the dataset.
* **Coefficient Impact:** Positive coefficients confirm that expansions in property dimensions and modern amenities substantially inflate market value, whereas specific baseline categorical states dictate lower base pricing.

---

## 📁 Project Files Description

| Folder / File | Description |
| --- | --- |
| `dataset/` | Contains the source `Housing.csv` dataset |
| `notebooks/` | Jupyter Notebook containing the full Python implementation and code outputs |
| `project_screenshots/` | Visual outputs including price distribution, correlation matrix, and evaluation plots |
| `requirements.txt` | Python dependencies required to run the project |
| `README.md` | Comprehensive documentation of the house price prediction pipeline |

---

## 🚀 Future Improvements

* Implementing **Polynomial Regression** to capture non-linear relationships between property area and price.
* Testing regularized models like **Ridge** and **Lasso Regression** to handle potential multicollinearity among features.
* Applying advanced tree-based algorithms such as **Random Forest Regressor** or **XGBoost Regressor** to improve prediction accuracy.
* Deploying the trained regression model using a web framework like **Flask** or **Streamlit** for real-time house price estimation.

---

## 👩‍💻 Author

**Neha Arun Sadar**

B.Tech Computer Science & Engineering Student

Data Analytics & AI Intern at Oasis Infobyte

⭐ *If you found this project useful, please consider giving it a Star!*
