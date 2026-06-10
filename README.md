# 🌧️ Rainfall Prediction Classifier

A machine learning project that predicts whether it will rain **today** in Australia, based on historical weather data. Two classifiers are trained and compared: **Random Forest** and **Logistic Regression**.

---

## 📂 Dataset

- **Source:** [Kaggle — Weather Dataset (Rattle Package)](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package/)
- **File:** `weatherAUS.csv`
- **Description:** Daily weather observations from multiple Australian weather stations.

---

## 🎯 Objective

Predict `RainToday` (whether it rained today) using weather features recorded up to and including yesterday.

> **Note:** The original column `RainTomorrow` was renamed to `RainToday`, and `RainToday` was renamed to `RainYesterday` to reflect the prediction framing accurately.

---

## 🔧 Workflow

### 1. Data Loading & Exploration
- Load CSV data
- Inspect missing values — `Sunshine` and `Cloud` columns had too many missing values to impute, so rows with any missing values were dropped

### 2. Feature Engineering
- Extracted a `Season` feature from the `Date` column (Australian seasons: Summer, Autumn, Winter, Spring)
- Dropped the original `Date` column after extraction

### 3. Preprocessing
- **Numerical features:** Scaled using `StandardScaler`
- **Categorical features:** Encoded using `OneHotEncoder` (with `handle_unknown='ignore'`)
- Combined into a `ColumnTransformer` pipeline

### 4. Model Training & Tuning
- Split data: **80% train / 20% test** (stratified)
- Cross-validation: **Stratified K-Fold (5 splits)**
- Hyperparameter tuning via **GridSearchCV**

#### Random Forest — Tuned Parameters
| Parameter | Values Tried |
|---|---|
| `n_estimators` | 50, 100 |
| `max_depth` | None, 10, 20 |
| `min_samples_split` | 2, 5 |

#### Logistic Regression — Tuned Parameters
| Parameter | Values Tried |
|---|---|
| `solver` | liblinear |
| `penalty` | l1, l2 |
| `class_weight` | None, balanced |

### 5. Evaluation
- Classification report (Precision, Recall, F1-score)
- Confusion Matrix visualization
- Feature importance plot (top 20 features) for Random Forest

---

## 📊 Visualizations

- Pie chart showing class distribution (`RainToday`: Yes / No)
- Confusion matrix heatmap for both models
- Horizontal bar chart of top 20 most important features (Random Forest)

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data loading & manipulation |
| `scikit-learn` | Pipelines, preprocessing, models, evaluation |
| `matplotlib` | Plotting |
| `seaborn` | Confusion matrix heatmap |

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/eng-Yousef-Rizk/rainfall-classifier.git
   cd rainfall-classifier
   ```

2. Install dependencies:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn
   ```

3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package/) and place `weatherAUS.csv` in the project folder.

4. Update the file path in the notebook:
   ```python
   url = "weatherAUS.csv"
   ```

5. Run the notebook:
   ```bash
   jupyter notebook rainfall-classifier-final-project.ipynb
   ```

---

## 📁 Project Structure

```
rainfall-classifier/
│
├── rainfall-classifier-final-project.ipynb   # Main notebook
├── weatherAUS.csv                            # Dataset (download from Kaggle)
└── README.md
```
