# 🌾 Crop Yield Prediction Using Machine Learning

## 📌 Project Overview

Crop Yield Prediction is a Machine Learning project that estimates agricultural crop yield using weather conditions, soil properties, and agricultural input data.

The project uses different regression algorithms to analyze agricultural factors and predict expected crop production.

## 🎯 Objectives

- Predict crop yield using Machine Learning.
- Analyze the impact of rainfall and temperature on crop production.
- Study soil properties and fertilizer usage.
- Compare different regression algorithms.
- Identify the best-performing prediction model.

## 📊 Dataset

The project uses a public agricultural dataset containing information about crop types, weather conditions, soil properties, and agricultural inputs.

### Features Used

- Rainfall
- Temperature
- Soil Properties
- Fertilizer
- Crop Type

**Target Variable:** Crop Yield

**Output Unit:** Tonnes per Hectare (t/ha), subject to the dataset's original unit.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 🤖 Machine Learning Algorithms

Four regression algorithms are implemented:

1. Random Forest Regressor
2. Decision Tree Regressor
3. K-Nearest Neighbors (KNN) Regressor
4. Support Vector Regressor (SVR)

## ⚙️ Project Workflow

1. Dataset Collection
2. Data Loading
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Data Visualization
6. Feature Selection
7. Data Preprocessing
8. Train-Test Split
9. Model Training
10. Model Evaluation
11. Algorithm Comparison
12. Crop Yield Prediction
13. Model Saving

## 📈 Model Evaluation

The models are evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## 📁 Project Structure

```text
Crop-Yield-Prediction/
│
├── Crop_Yield_Prediction.ipynb
├── crop_yield.csv
├── crop_yield_model.pkl
├── model_comparison.csv
├── README.md
└── requirements.txt
```

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/amanpal01ap/Crop-Yield-Prediction.git
```

2. Open the project notebook in Google Colab.

3. Install the required libraries.

```bash
pip install -r requirements.txt
```

4. Run the notebook cells sequentially.

## 🔮 Expected Output

The model predicts estimated crop yield based on the provided agricultural and environmental input features.

The project also compares the performance of all four regression algorithms to identify the best-performing model.

## 👨‍💻 Author

**Aman Pal**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: https://github.com/amanpal01ap

---

⭐ If you find this project useful, feel free to explore the repository!
