# 🚢 Titanic Survival Prediction

This project aims to **predict the survival of passengers on the Titanic** using machine learning techniques. The dataset is sourced from the Kaggle Titanic competition and contains demographic, socio-economic, and travel information about passengers.

---

### 📂 **Dataset**

The project uses the following datasets:

- `train.csv` → Training dataset (891 rows, 12 columns) containing the target variable `Survived`  
- `test.csv` → Test dataset (418 rows, 11 columns) where the `Survived` values need to be predicted  
- `gender_submission.csv` → Sample submission file format

**Target Variable:**
- `Survived`:  
  - `0` → Did not survive  
  - `1` → Survived

---

### 🧰 **Libraries Used**

- `NumPy`, `Pandas` → Data manipulation and numerical operations  
- `Matplotlib`, `Seaborn` → Data visualization  
- `Scikit-learn` → Machine learning modeling, preprocessing, evaluation  
- `Warnings` → Suppress unnecessary warnings

---

### 🔍 **Data Exploration**

- Load datasets using `pandas.read_csv()`  
- Inspect structure with `.info()` and `.describe()`  
- Identify missing values in `Age`, `Cabin`, and `Embarked`  
- Visualize survival distribution with `countplot`  
- Display missing data heatmap with `sns.heatmap()`

---

### 🛠 **Data Preprocessing**

#### ✅ **1. Handling Missing Values**
- Create `Has_Cabin` feature to indicate presence of cabin info  
- Fill missing `Age` and `Fare` with median values  
- Fill missing `Embarked` with mode

#### 🧪 **2. Feature Engineering**
- Create `FamilySize` and `IsAlone` features  
- Extract `Title` from passenger names  
- Bin `Age` and `Fare` into categorical ranges (`AgeBin`, `FareBin`)

#### 🔄 **3. Encoding Categorical Variables**
- Encode `Sex`, `Embarked`, and `Title` using `LabelEncoder`

#### 📌 **4. Feature Selection**
Selected features:
- `Pclass`, `Sex`, `Age`, `Fare`, `FamilySize`, `IsAlone`, `Has_Cabin`, `Title`, `AgeBin`, `FareBin`

---

### 🤖 **Model Training**

- Split data into training and validation sets using `train_test_split()`  
- Train a `RandomForestClassifier` with `class_weight='balanced'`  
- Evaluate model using `accuracy_score`, `confusion_matrix`, and `classification_report`  
- Visualize feature importance with `sns.barplot()`

---

### 🔧 **Hyperparameter Tuning (Optional)**

- Use `GridSearchCV` to optimize parameters:  
  - `n_estimators`, `max_depth`, `min_samples_split`, `min_samples_leaf`  
- Select best model based on cross-validation accuracy

---

### 📊 **Predictions**

- Predict survival on test dataset using best model  
- Generate submission file: `submission.csv`

---

### 📈 **Conclusion**

- Random Forest performs well for Titanic survival prediction  
- Feature engineering (e.g., `Title`, `FamilySize`, `IsAlone`) improves performance  
- Visualizations help uncover patterns and guide preprocessing  
- Future improvements: ensemble models (XGBoost, LightGBM), advanced imputation

---

### 🔗 **References**

- [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic)  
- [Scikit-learn Documentation](https://scikit-learn.org/stable/documentation.html)
