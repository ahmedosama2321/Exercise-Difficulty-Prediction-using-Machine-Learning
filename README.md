# 🏋️ Exercise Difficulty Prediction using Machine Learning

## 📌 Project Overview
This project is a complete **Machine Learning Classification System** designed to predict the **difficulty level of exercises** based on different workout features such as:

- Body Part
- Equipment
- Target Muscle
- Exercise Type

The project follows the full **Data Science Workflow**:
1. Data Cleaning  
2. Exploratory Data Analysis (EDA)  
3. Feature Engineering  
4. Data Preprocessing  
5. Model Training  
6. Model Evaluation  
7. Hyperparameter Tuning  
8. Clustering & PCA Visualization  

The goal is to compare multiple machine learning algorithms and determine the best model for exercise difficulty classification.

---

# 📂 Dataset Features

The dataset contains information about exercises including:

| Feature | Description |
|---|---|
| bodyPart | Targeted body part |
| equipment | Equipment used |
| target | Target muscle |
| exercise type | Type/category of exercise |
| difficulty | Difficulty level (Target Variable) |

---

# 🎯 Project Objectives

- Clean and preprocess workout data
- Analyze exercise distributions visually
- Encode categorical features
- Train multiple classification models
- Compare model performances
- Improve accuracy using GridSearchCV
- Visualize data using PCA
- Apply clustering techniques using KMeans

---

# 🛠 Technologies Used

## 📚 Libraries
```python
pandas
numpy
matplotlib
seaborn
scikit-learn
```

---

# ⚙️ Machine Learning Models Used

## 1️⃣ Logistic Regression
A simple and fast classification algorithm used as a baseline model.

## 2️⃣ Decision Tree Classifier
A tree-based model that learns decision rules from the data.

## 3️⃣ Random Forest Classifier
An ensemble learning model that combines multiple decision trees for better accuracy and stability.

---

# 🔍 Project Workflow

## 1️⃣ Data Loading
```python
pd.read_csv()
```

The dataset is loaded into a pandas DataFrame.

---

## 2️⃣ Data Cleaning
The project removes:
- Missing values
- Extra spaces
- Inconsistent text formatting

Example:
```python
.str.strip()
.str.lower()
```

---

## 3️⃣ Exploratory Data Analysis (EDA)

Several visualizations were created to understand the dataset:

### 📊 Difficulty Distribution
Shows the number of:
- Beginner exercises
- Intermediate exercises
- Advanced exercises

### 📊 Body Part Distribution
Shows the most common targeted body parts.

### 📊 Target Muscle Analysis
Analyzes the most trained muscle groups.

### 📊 Correlation Heatmap
Visualizes relationships between encoded features.

---

# 🔄 Feature Encoding

Machine learning models cannot process text directly.

Therefore:
```python
LabelEncoder()
```

was used to convert categorical values into numerical values.

Example:
```python
beginner → 0
intermediate → 1
advanced → 2
```

---

# ✂️ Data Splitting

The dataset was divided into:
- Training Set → 80%
- Testing Set → 20%

Using:
```python
train_test_split()
```

---

# 📏 Feature Scaling

Standardization was applied using:
```python
StandardScaler()
```

This helps models perform better by normalizing feature values.

---

# 🤖 Model Training

Each model was trained separately and evaluated using:
- Accuracy Score
- Classification Report
- Confusion Matrix

---

# 📈 Model Evaluation Metrics

## ✅ Accuracy Score
Measures overall prediction accuracy.

## ✅ Classification Report
Includes:
- Precision
- Recall
- F1-Score

## ✅ Confusion Matrix
Shows prediction errors between classes.

---

# 🔥 Feature Importance

Using Random Forest:
```python
feature_importances_
```

The project identifies which features most influence exercise difficulty prediction.

---

# 🔁 Cross Validation

```python
cross_val_score()
```

Used to ensure model stability and avoid overfitting.

---

# ⚡ Hyperparameter Tuning

## GridSearchCV
Used to search for the best model parameters automatically.

Example:
- Best tree depth
- Best number of estimators

This improves overall model performance.

---

# 🧠 PCA Visualization

```python
PCA(n_components=2)
```

Used for dimensionality reduction and visualization of exercise clusters in 2D space.

---

# 📌 KMeans Clustering

```python
KMeans()
```

Applied as an unsupervised learning technique to group exercises into clusters based on similarities.

---

# 📊 Results

The project compares all trained models visually using bar charts.

The best-performing model is selected based on:
- Highest Accuracy
- Better Generalization
- Cross Validation Performance

---

# 🚀 Future Improvements

Possible future enhancements:
- Deploy the model using Flask or Streamlit
- Add Deep Learning models
- Use larger fitness datasets
- Create a workout recommendation system
- Build a web application for predictions

---

# ▶️ How to Run the Project

## 1️⃣ Install Required Libraries
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 2️⃣ Run the Notebook

Open:
```bash
exercises_final.ipynb
```

Using:
- Jupyter Notebook
- VS Code
- Google Colab

---

# 📷 Sample Visualizations

The notebook includes:
- Distribution Charts
- Heatmaps
- Confusion Matrices
- PCA Scatter Plots
- Model Comparison Graphs

---

# 👨‍💻 Author

Ahmed Osama

Machine Learning & Data Science Enthusiast 🚀

---

# ⭐ Project Highlights

✅ Complete ML Workflow  
✅ Data Cleaning & EDA  
✅ Multiple Classification Models  
✅ Hyperparameter Tuning  
✅ PCA Visualization  
✅ KMeans Clustering  
✅ Professional Data Science Project Structure
